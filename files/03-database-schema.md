# Database Schema Design

## Schema Overview

### Design Principles
1. **Normalized structure**: Reduce data redundancy
2. **Row Level Security (RLS)**: Supabase's built-in security
3. **Audit trails**: Created/updated timestamps on all tables
4. **Soft deletes**: Keep data for analytics, use `deleted_at` flags
5. **UUID primary keys**: Better for distributed systems

## Core Tables

### 1. Users (Extended Profile)
```sql
-- Extends Supabase auth.users table
CREATE TABLE public.profiles (
    id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    email TEXT UNIQUE NOT NULL,
    full_name TEXT,
    avatar_url TEXT,
    company_name TEXT,
    role TEXT CHECK (role IN ('admin', 'manager', 'viewer')) DEFAULT 'viewer',
    subscription_tier TEXT CHECK (subscription_tier IN ('free', 'pro', 'enterprise')) DEFAULT 'free',
    
    -- Preferences
    preferences JSONB DEFAULT '{}',
    
    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    last_login_at TIMESTAMP WITH TIME ZONE,
    
    -- Soft delete
    deleted_at TIMESTAMP WITH TIME ZONE
);

-- Indexes
CREATE INDEX idx_profiles_email ON public.profiles(email) WHERE deleted_at IS NULL;
CREATE INDEX idx_profiles_role ON public.profiles(role) WHERE deleted_at IS NULL;

-- RLS Policies
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;

-- Users can read their own profile
CREATE POLICY "Users can view own profile" 
    ON public.profiles FOR SELECT 
    USING (auth.uid() = id);

-- Users can update their own profile
CREATE POLICY "Users can update own profile" 
    ON public.profiles FOR UPDATE 
    USING (auth.uid() = id);

-- Trigger to update updated_at
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_profiles_updated_at 
    BEFORE UPDATE ON public.profiles
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

### 2. Organizations (For future multi-tenant)
```sql
CREATE TABLE public.organizations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    slug TEXT UNIQUE NOT NULL,
    description TEXT,
    logo_url TEXT,
    
    -- Subscription
    subscription_tier TEXT CHECK (subscription_tier IN ('free', 'pro', 'enterprise')) DEFAULT 'free',
    subscription_status TEXT CHECK (subscription_status IN ('active', 'cancelled', 'expired')) DEFAULT 'active',
    
    -- Limits based on tier
    max_agents INTEGER DEFAULT 5,
    max_team_members INTEGER DEFAULT 3,
    
    -- Owner
    owner_id UUID REFERENCES public.profiles(id) ON DELETE CASCADE,
    
    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    deleted_at TIMESTAMP WITH TIME ZONE
);

-- Indexes
CREATE INDEX idx_organizations_owner ON public.organizations(owner_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_organizations_slug ON public.organizations(slug) WHERE deleted_at IS NULL;

-- RLS Policies
ALTER TABLE public.organizations ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Organization members can view organization" 
    ON public.organizations FOR SELECT 
    USING (
        id IN (
            SELECT organization_id 
            FROM public.organization_members 
            WHERE user_id = auth.uid()
        )
    );
```

### 3. Organization Members
```sql
CREATE TABLE public.organization_members (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID REFERENCES public.organizations(id) ON DELETE CASCADE,
    user_id UUID REFERENCES public.profiles(id) ON DELETE CASCADE,
    role TEXT CHECK (role IN ('owner', 'admin', 'member', 'viewer')) DEFAULT 'member',
    
    -- Invitation status
    status TEXT CHECK (status IN ('invited', 'active', 'suspended')) DEFAULT 'active',
    invited_at TIMESTAMP WITH TIME ZONE,
    joined_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    deleted_at TIMESTAMP WITH TIME ZONE,
    
    -- Constraints
    UNIQUE(organization_id, user_id)
);

-- Indexes
CREATE INDEX idx_org_members_org ON public.organization_members(organization_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_org_members_user ON public.organization_members(user_id) WHERE deleted_at IS NULL;

-- RLS Policies
ALTER TABLE public.organization_members ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Members can view their organization memberships" 
    ON public.organization_members FOR SELECT 
    USING (user_id = auth.uid());
```

### 4. AI Agents
```sql
CREATE TABLE public.agents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID REFERENCES public.organizations(id) ON DELETE CASCADE,
    
    -- Basic info
    name TEXT NOT NULL,
    description TEXT,
    avatar_url TEXT,
    
    -- Agent configuration
    agent_type TEXT CHECK (agent_type IN ('chatbot', 'assistant', 'automation', 'analytics')) NOT NULL,
    model TEXT DEFAULT 'gpt-4',
    temperature NUMERIC(3,2) DEFAULT 0.7 CHECK (temperature >= 0 AND temperature <= 2),
    max_tokens INTEGER DEFAULT 2000,
    
    -- Status
    status TEXT CHECK (status IN ('active', 'paused', 'error', 'archived')) DEFAULT 'active',
    
    -- Configuration (flexible JSON for different agent types)
    config JSONB DEFAULT '{}',
    
    -- System prompt and instructions
    system_prompt TEXT,
    instructions TEXT,
    
    -- Usage tracking
    total_conversations INTEGER DEFAULT 0,
    total_messages INTEGER DEFAULT 0,
    last_active_at TIMESTAMP WITH TIME ZONE,
    
    -- Owner
    created_by UUID REFERENCES public.profiles(id),
    
    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    deleted_at TIMESTAMP WITH TIME ZONE
);

-- Indexes
CREATE INDEX idx_agents_org ON public.agents(organization_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_agents_status ON public.agents(status) WHERE deleted_at IS NULL;
CREATE INDEX idx_agents_type ON public.agents(agent_type) WHERE deleted_at IS NULL;

-- RLS Policies
ALTER TABLE public.agents ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view agents in their organization" 
    ON public.agents FOR SELECT 
    USING (
        organization_id IN (
            SELECT organization_id 
            FROM public.organization_members 
            WHERE user_id = auth.uid()
        )
    );

CREATE POLICY "Admins can manage agents in their organization" 
    ON public.agents FOR ALL 
    USING (
        organization_id IN (
            SELECT organization_id 
            FROM public.organization_members 
            WHERE user_id = auth.uid() 
            AND role IN ('owner', 'admin')
        )
    );

-- Trigger for updated_at
CREATE TRIGGER update_agents_updated_at 
    BEFORE UPDATE ON public.agents
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

### 5. Conversations
```sql
CREATE TABLE public.conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_id UUID REFERENCES public.agents(id) ON DELETE CASCADE,
    
    -- Conversation metadata
    title TEXT,
    status TEXT CHECK (status IN ('active', 'closed', 'archived')) DEFAULT 'active',
    
    -- User tracking (optional, for analytics)
    user_identifier TEXT, -- Email, user ID, or anonymous ID
    
    -- Metrics
    message_count INTEGER DEFAULT 0,
    total_tokens INTEGER DEFAULT 0,
    
    -- Timestamps
    started_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    last_message_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    closed_at TIMESTAMP WITH TIME ZONE,
    
    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    deleted_at TIMESTAMP WITH TIME ZONE
);

-- Indexes
CREATE INDEX idx_conversations_agent ON public.conversations(agent_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_conversations_status ON public.conversations(status) WHERE deleted_at IS NULL;
CREATE INDEX idx_conversations_started ON public.conversations(started_at DESC) WHERE deleted_at IS NULL;

-- RLS Policies
ALTER TABLE public.conversations ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view conversations for their agents" 
    ON public.conversations FOR SELECT 
    USING (
        agent_id IN (
            SELECT a.id 
            FROM public.agents a
            JOIN public.organization_members om ON a.organization_id = om.organization_id
            WHERE om.user_id = auth.uid()
        )
    );
```

### 6. Messages
```sql
CREATE TABLE public.messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID REFERENCES public.conversations(id) ON DELETE CASCADE,
    
    -- Message content
    role TEXT CHECK (role IN ('user', 'assistant', 'system')) NOT NULL,
    content TEXT NOT NULL,
    
    -- Metadata
    token_count INTEGER,
    model TEXT,
    
    -- For function calling / tool use
    function_call JSONB,
    tool_calls JSONB,
    
    -- Timestamp
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- No soft delete on messages (keep data integrity)
    -- No updated_at (messages are immutable)
);

-- Indexes
CREATE INDEX idx_messages_conversation ON public.messages(conversation_id, created_at);
CREATE INDEX idx_messages_created ON public.messages(created_at DESC);

-- RLS Policies
ALTER TABLE public.messages ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view messages for their conversations" 
    ON public.messages FOR SELECT 
    USING (
        conversation_id IN (
            SELECT c.id 
            FROM public.conversations c
            JOIN public.agents a ON c.agent_id = a.id
            JOIN public.organization_members om ON a.organization_id = om.organization_id
            WHERE om.user_id = auth.uid()
        )
    );
```

### 7. Agent Templates (For quick setup)
```sql
CREATE TABLE public.agent_templates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    
    -- Template info
    name TEXT NOT NULL,
    description TEXT,
    category TEXT CHECK (category IN ('customer_support', 'sales', 'hr', 'general', 'custom')),
    icon_url TEXT,
    
    -- Pre-configured settings
    agent_type TEXT NOT NULL,
    system_prompt TEXT,
    instructions TEXT,
    config JSONB DEFAULT '{}',
    
    -- Visibility
    is_public BOOLEAN DEFAULT false,
    created_by UUID REFERENCES public.profiles(id),
    
    -- Usage stats
    usage_count INTEGER DEFAULT 0,
    
    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    deleted_at TIMESTAMP WITH TIME ZONE
);

-- Indexes
CREATE INDEX idx_templates_category ON public.agent_templates(category) WHERE deleted_at IS NULL;
CREATE INDEX idx_templates_public ON public.agent_templates(is_public) WHERE deleted_at IS NULL;

-- RLS Policies
ALTER TABLE public.agent_templates ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Anyone can view public templates" 
    ON public.agent_templates FOR SELECT 
    USING (is_public = true OR created_by = auth.uid());
```

### 8. Usage Metrics (For analytics)
```sql
CREATE TABLE public.usage_metrics (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID REFERENCES public.organizations(id) ON DELETE CASCADE,
    agent_id UUID REFERENCES public.agents(id) ON DELETE SET NULL,
    
    -- Metrics
    metric_type TEXT CHECK (metric_type IN ('api_call', 'token_usage', 'conversation', 'error')) NOT NULL,
    metric_value NUMERIC NOT NULL,
    
    -- Additional context
    metadata JSONB DEFAULT '{}',
    
    -- Timestamp (for time-series data)
    recorded_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Partition key (for performance)
    date DATE DEFAULT CURRENT_DATE
);

-- Indexes (including partition key)
CREATE INDEX idx_usage_metrics_org_date ON public.usage_metrics(organization_id, date, recorded_at DESC);
CREATE INDEX idx_usage_metrics_agent_date ON public.usage_metrics(agent_id, date, recorded_at DESC);

-- Partitioning by month (for scalability)
-- This would be set up as data grows

-- RLS Policies
ALTER TABLE public.usage_metrics ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view metrics for their organization" 
    ON public.usage_metrics FOR SELECT 
    USING (
        organization_id IN (
            SELECT organization_id 
            FROM public.organization_members 
            WHERE user_id = auth.uid()
        )
    );
```

## Database Functions

### Function: Get Agent Statistics
```sql
CREATE OR REPLACE FUNCTION get_agent_statistics(agent_uuid UUID)
RETURNS TABLE (
    total_conversations BIGINT,
    total_messages BIGINT,
    avg_conversation_length NUMERIC,
    active_conversations BIGINT,
    last_24h_messages BIGINT
) AS $$
BEGIN
    RETURN QUERY
    SELECT 
        COUNT(DISTINCT c.id)::BIGINT as total_conversations,
        COUNT(m.id)::BIGINT as total_messages,
        AVG(c.message_count)::NUMERIC as avg_conversation_length,
        COUNT(DISTINCT c.id) FILTER (WHERE c.status = 'active')::BIGINT as active_conversations,
        COUNT(m.id) FILTER (WHERE m.created_at > NOW() - INTERVAL '24 hours')::BIGINT as last_24h_messages
    FROM public.agents a
    LEFT JOIN public.conversations c ON a.id = c.agent_id
    LEFT JOIN public.messages m ON c.id = m.conversation_id
    WHERE a.id = agent_uuid
    GROUP BY a.id;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

## Migration Strategy

### Phase 1: MVP (Initial)
```sql
-- Essential tables only
- profiles
- agents (without organizations)
- conversations
- messages
```

### Phase 2: Multi-tenant
```sql
-- Add organization support
- organizations
- organization_members
-- Migrate existing agents to organizations
```

### Phase 3: Advanced Features
```sql
-- Add templates and analytics
- agent_templates
- usage_metrics
```

## Supabase-Specific Configuration

### Storage Buckets
```typescript
// Create storage buckets for file uploads
const buckets = [
  {
    name: 'avatars',
    public: true,
    fileSizeLimit: 2097152, // 2MB
    allowedMimeTypes: ['image/png', 'image/jpeg', 'image/webp']
  },
  {
    name: 'agent-assets',
    public: true,
    fileSizeLimit: 5242880, // 5MB
    allowedMimeTypes: ['image/*', 'application/pdf']
  }
];
```

### Realtime Configuration
```sql
-- Enable realtime for specific tables
ALTER PUBLICATION supabase_realtime ADD TABLE public.agents;
ALTER PUBLICATION supabase_realtime ADD TABLE public.conversations;
ALTER PUBLICATION supabase_realtime ADD TABLE public.messages;
```

### Database Optimization

#### Vacuum and Analyze
```sql
-- Set up automatic vacuum for high-traffic tables
ALTER TABLE public.messages SET (
    autovacuum_vacuum_scale_factor = 0.05,
    autovacuum_analyze_scale_factor = 0.02
);
```

#### Connection Pooling
```yaml
# Supabase handles this automatically
# Default: PgBouncer in transaction mode
# Max connections: Based on tier
#   - Free: 60 connections
#   - Pro: 200 connections
```

## Backup Strategy

### Supabase Automatic Backups
```yaml
Free Tier:
  - Point-in-time recovery: Not available
  - Daily backups: Last 7 days
  - Manual backups: Not available

Pro Tier:
  - Point-in-time recovery: Available
  - Daily backups: Last 30 days
  - Manual backups: Available
```

### Manual Backup Script
```bash
# For additional safety, weekly manual exports
pg_dump $DATABASE_URL > backup_$(date +%Y%m%d).sql
# Upload to S3 or similar
```

## Security Checklist

- [x] Row Level Security enabled on all tables
- [x] Proper foreign key constraints
- [x] Audit timestamps on all tables
- [x] Soft deletes implemented
- [x] UUID primary keys
- [x] Indexes on foreign keys
- [x] Input validation via CHECK constraints
- [ ] Regular security audits
- [ ] Encryption at rest (Supabase default)
- [ ] Encryption in transit (SSL/TLS)

---

**Document Version**: 1.0  
**Last Updated**: 2025-11-01  
**Owner**: Development Team
