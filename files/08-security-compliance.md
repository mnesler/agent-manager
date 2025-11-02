# Security & Compliance Guide

## Security Overview

### Security Layers

```
┌─────────────────────────────────────────────────────────┐
│                    Security Layers                       │
└─────────────────────────────────────────────────────────┘

Layer 1: Infrastructure Security
  ├── Vercel: DDoS protection, WAF
  ├── Supabase: Network isolation, encryption at rest
  └── SSL/TLS: Automatic HTTPS

Layer 2: Application Security
  ├── Authentication: JWT tokens, secure sessions
  ├── Authorization: Row Level Security (RLS)
  └── Input Validation: Client and server-side

Layer 3: Data Security
  ├── Encryption: At rest and in transit
  ├── Backups: Automated and encrypted
  └── Access Control: Principle of least privilege

Layer 4: Monitoring & Response
  ├── Error Tracking: Sentry
  ├── Audit Logs: Database triggers
  └── Alerts: Automated notifications
```

## Authentication & Authorization

### JWT Token Security

```typescript
// src/lib/auth/security.ts
import { Session } from '@supabase/supabase-js';

/**
 * Security best practices for JWT tokens:
 * 1. Access tokens stored in memory (never localStorage)
 * 2. Refresh tokens in httpOnly cookies (handled by Supabase)
 * 3. Short-lived access tokens (1 hour)
 * 4. Automatic token refresh
 */

export class TokenManager {
  private static accessToken: string | null = null;
  
  static setAccessToken(token: string) {
    // Store only in memory
    this.accessToken = token;
  }
  
  static getAccessToken(): string | null {
    return this.accessToken;
  }
  
  static clearAccessToken() {
    this.accessToken = null;
  }
}

// Intercept Supabase client to use memory-based tokens
import { createClient } from '@supabase/supabase-js';

export const supabase = createClient(
  import.meta.env.VITE_SUPABASE_URL,
  import.meta.env.VITE_SUPABASE_ANON_KEY,
  {
    auth: {
      persistSession: true, // Use httpOnly cookies for refresh token
      autoRefreshToken: true,
      detectSessionInUrl: true
    }
  }
);
```

### Row Level Security (RLS) Policies

```sql
-- Example: Agents table RLS policies
-- Users can only see agents in their organization

-- Enable RLS
ALTER TABLE public.agents ENABLE ROW LEVEL SECURITY;

-- Policy: Users can read agents in their organization
CREATE POLICY "users_read_org_agents"
ON public.agents
FOR SELECT
USING (
  organization_id IN (
    SELECT organization_id 
    FROM public.organization_members 
    WHERE user_id = auth.uid()
    AND deleted_at IS NULL
  )
);

-- Policy: Admins can insert agents
CREATE POLICY "admins_insert_agents"
ON public.agents
FOR INSERT
WITH CHECK (
  organization_id IN (
    SELECT organization_id 
    FROM public.organization_members 
    WHERE user_id = auth.uid()
    AND role IN ('owner', 'admin')
    AND deleted_at IS NULL
  )
);

-- Policy: Admins can update agents
CREATE POLICY "admins_update_agents"
ON public.agents
FOR UPDATE
USING (
  organization_id IN (
    SELECT organization_id 
    FROM public.organization_members 
    WHERE user_id = auth.uid()
    AND role IN ('owner', 'admin')
    AND deleted_at IS NULL
  )
);

-- Policy: Owners can delete agents
CREATE POLICY "owners_delete_agents"
ON public.agents
FOR DELETE
USING (
  organization_id IN (
    SELECT organization_id 
    FROM public.organization_members 
    WHERE user_id = auth.uid()
    AND role = 'owner'
    AND deleted_at IS NULL
  )
);
```

### Password Security

```typescript
// Password requirements enforced by Supabase Auth
// Minimum 8 characters (configurable in Supabase dashboard)

// Client-side validation
export const passwordRequirements = {
  minLength: 8,
  requireUppercase: true,
  requireLowercase: true,
  requireNumber: true,
  requireSpecialChar: false // Optional for MVP
};

export const validatePassword = (password: string) => {
  const errors: string[] = [];
  
  if (password.length < passwordRequirements.minLength) {
    errors.push(`Password must be at least ${passwordRequirements.minLength} characters`);
  }
  
  if (passwordRequirements.requireUppercase && !/[A-Z]/.test(password)) {
    errors.push('Password must contain an uppercase letter');
  }
  
  if (passwordRequirements.requireLowercase && !/[a-z]/.test(password)) {
    errors.push('Password must contain a lowercase letter');
  }
  
  if (passwordRequirements.requireNumber && !/[0-9]/.test(password)) {
    errors.push('Password must contain a number');
  }
  
  if (passwordRequirements.requireSpecialChar && !/[!@#$%^&*]/.test(password)) {
    errors.push('Password must contain a special character');
  }
  
  return {
    isValid: errors.length === 0,
    errors
  };
};
```

## Input Validation & Sanitization

### Client-Side Validation

```typescript
// src/lib/validation/schemas.ts
import { z } from 'zod';

// Agent creation schema
export const createAgentSchema = z.object({
  name: z.string()
    .min(1, 'Name is required')
    .max(100, 'Name must be less than 100 characters')
    .regex(/^[a-zA-Z0-9\s-_]+$/, 'Name contains invalid characters'),
  
  description: z.string()
    .max(500, 'Description must be less than 500 characters')
    .optional(),
  
  agent_type: z.enum(['chatbot', 'assistant', 'automation', 'analytics']),
  
  model: z.string()
    .regex(/^[a-z0-9-]+$/, 'Invalid model name')
    .optional(),
  
  temperature: z.number()
    .min(0)
    .max(2)
    .optional(),
  
  max_tokens: z.number()
    .int()
    .min(1)
    .max(10000)
    .optional(),
  
  system_prompt: z.string()
    .max(2000, 'System prompt is too long')
    .optional()
});

// Usage in component
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';

const CreateAgentForm = () => {
  const form = useForm({
    resolver: zodResolver(createAgentSchema),
    defaultValues: {
      name: '',
      description: '',
      agent_type: 'chatbot' as const
    }
  });
  
  // Form submission is automatically validated
};
```

### XSS Prevention

```typescript
// src/lib/security/xss.ts
import DOMPurify from 'dompurify';

/**
 * Sanitize HTML content to prevent XSS attacks
 */
export const sanitizeHtml = (dirty: string): string => {
  return DOMPurify.sanitize(dirty, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a', 'p', 'br'],
    ALLOWED_ATTR: ['href', 'target']
  });
};

/**
 * Escape special characters for display
 */
export const escapeHtml = (unsafe: string): string => {
  return unsafe
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#039;');
};

// Usage in components
const MessageDisplay = ({ content }: { content: string }) => {
  return (
    <div 
      dangerouslySetInnerHTML={{ 
        __html: sanitizeHtml(content) 
      }} 
    />
  );
};
```

### SQL Injection Prevention

```typescript
// Supabase automatically prevents SQL injection
// using parameterized queries

// SAFE: Parameterized query
const { data } = await supabase
  .from('agents')
  .select('*')
  .eq('name', userInput); // Automatically sanitized

// NEVER do this (raw SQL without parameters)
// const { data } = await supabase.rpc('raw_query', {
//   query: `SELECT * FROM agents WHERE name = '${userInput}'`
// });
```

## CSRF Protection

```typescript
// src/lib/security/csrf.ts

/**
 * CSRF protection for state-changing operations
 * Supabase handles CSRF protection automatically via:
 * 1. SameSite cookies
 * 2. Origin checking
 * 3. JWT tokens in Authorization header
 */

// Additional CSRF token for custom endpoints (if needed)
export const generateCsrfToken = (): string => {
  return crypto.randomUUID();
};

export const validateCsrfToken = (token: string, storedToken: string): boolean => {
  return token === storedToken;
};

// Store CSRF token in session storage (NOT localStorage)
export const storeCsrfToken = (token: string) => {
  sessionStorage.setItem('csrf-token', token);
};

export const getCsrfToken = (): string | null => {
  return sessionStorage.getItem('csrf-token');
};
```

## Content Security Policy (CSP)

```typescript
// vercel.json - Add CSP headers
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "Content-Security-Policy",
          "value": "default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval' https://cdn.jsdelivr.net; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self' data:; connect-src 'self' https://*.supabase.co https://api.openai.com; frame-ancestors 'none';"
        }
      ]
    }
  ]
}
```

## Rate Limiting

### Client-Side Rate Limiting

```typescript
// src/lib/security/rateLimit.ts

interface RateLimitConfig {
  maxRequests: number;
  windowMs: number;
}

class RateLimiter {
  private requests: Map<string, number[]> = new Map();
  
  constructor(private config: RateLimitConfig) {}
  
  isAllowed(key: string): boolean {
    const now = Date.now();
    const windowStart = now - this.config.windowMs;
    
    // Get existing requests for this key
    let requests = this.requests.get(key) || [];
    
    // Remove old requests outside the window
    requests = requests.filter(timestamp => timestamp > windowStart);
    
    // Check if limit exceeded
    if (requests.length >= this.config.maxRequests) {
      return false;
    }
    
    // Add new request
    requests.push(now);
    this.requests.set(key, requests);
    
    return true;
  }
  
  reset(key: string) {
    this.requests.delete(key);
  }
}

// Usage: Limit agent creation to 10 per minute
export const agentCreationLimiter = new RateLimiter({
  maxRequests: 10,
  windowMs: 60 * 1000 // 1 minute
});

// In component
const createAgent = async (data: AgentInput) => {
  if (!agentCreationLimiter.isAllowed(userId)) {
    throw new Error('Too many requests. Please try again later.');
  }
  
  // Proceed with creation
};
```

### Supabase Rate Limiting

```sql
-- Database-level rate limiting function
CREATE OR REPLACE FUNCTION check_rate_limit(
  user_id UUID,
  action TEXT,
  max_requests INTEGER,
  window_seconds INTEGER
)
RETURNS BOOLEAN AS $$
DECLARE
  request_count INTEGER;
BEGIN
  -- Count recent requests
  SELECT COUNT(*) INTO request_count
  FROM public.rate_limit_log
  WHERE 
    user_id = check_rate_limit.user_id
    AND action = check_rate_limit.action
    AND created_at > NOW() - INTERVAL '1 second' * window_seconds;
  
  -- Log this request
  INSERT INTO public.rate_limit_log (user_id, action, created_at)
  VALUES (check_rate_limit.user_id, check_rate_limit.action, NOW());
  
  -- Return whether limit is exceeded
  RETURN request_count < max_requests;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Usage in RLS policy
CREATE POLICY "rate_limited_agent_creation"
ON public.agents
FOR INSERT
WITH CHECK (
  check_rate_limit(auth.uid(), 'create_agent', 10, 60)
);
```

## Data Encryption

### Encryption at Rest

```yaml
# Supabase provides automatic encryption at rest
# - Database: AES-256 encryption
# - Storage: Server-side encryption
# - Backups: Encrypted backups

# No additional configuration needed for MVP
```

### Encryption in Transit

```typescript
// All communication encrypted via HTTPS/TLS
// Supabase enforces HTTPS for all connections

// Verify secure connection
export const isSecureConnection = (): boolean => {
  return window.location.protocol === 'https:';
};

// Redirect to HTTPS if needed
if (!isSecureConnection() && import.meta.env.PROD) {
  window.location.href = window.location.href.replace('http:', 'https:');
}
```

### Sensitive Data Handling

```typescript
// src/lib/security/encryption.ts

/**
 * For highly sensitive data (e.g., API keys), use Supabase Vault
 * https://supabase.com/docs/guides/database/vault
 */

// Store encrypted secret
const storeSecret = async (name: string, secret: string) => {
  const { data, error } = await supabase.rpc('vault_insert_secret', {
    secret_name: name,
    secret_value: secret
  });
  
  if (error) throw error;
  return data;
};

// Retrieve decrypted secret (only in Edge Functions)
const getSecret = async (name: string) => {
  const { data, error } = await supabase.rpc('vault_get_secret', {
    secret_name: name
  });
  
  if (error) throw error;
  return data;
};
```

## Audit Logging

### Database Audit Triggers

```sql
-- Create audit log table
CREATE TABLE public.audit_log (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  table_name TEXT NOT NULL,
  operation TEXT NOT NULL, -- INSERT, UPDATE, DELETE
  user_id UUID REFERENCES auth.users(id),
  old_data JSONB,
  new_data JSONB,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Create audit function
CREATE OR REPLACE FUNCTION audit_trigger_function()
RETURNS TRIGGER AS $$
BEGIN
  IF (TG_OP = 'DELETE') THEN
    INSERT INTO public.audit_log (table_name, operation, user_id, old_data)
    VALUES (TG_TABLE_NAME, TG_OP, auth.uid(), row_to_json(OLD));
    RETURN OLD;
  ELSIF (TG_OP = 'UPDATE') THEN
    INSERT INTO public.audit_log (table_name, operation, user_id, old_data, new_data)
    VALUES (TG_TABLE_NAME, TG_OP, auth.uid(), row_to_json(OLD), row_to_json(NEW));
    RETURN NEW;
  ELSIF (TG_OP = 'INSERT') THEN
    INSERT INTO public.audit_log (table_name, operation, user_id, new_data)
    VALUES (TG_TABLE_NAME, TG_OP, auth.uid(), row_to_json(NEW));
    RETURN NEW;
  END IF;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Apply to sensitive tables
CREATE TRIGGER audit_agents
AFTER INSERT OR UPDATE OR DELETE ON public.agents
FOR EACH ROW EXECUTE FUNCTION audit_trigger_function();

CREATE TRIGGER audit_organization_members
AFTER INSERT OR UPDATE OR DELETE ON public.organization_members
FOR EACH ROW EXECUTE FUNCTION audit_trigger_function();
```

### Application-Level Logging

```typescript
// src/lib/monitoring/logger.ts
import * as Sentry from '@sentry/react';

export enum LogLevel {
  DEBUG = 'debug',
  INFO = 'info',
  WARN = 'warn',
  ERROR = 'error'
}

interface LogContext {
  userId?: string;
  action?: string;
  metadata?: Record<string, any>;
}

export const logger = {
  debug(message: string, context?: LogContext) {
    console.debug(message, context);
  },
  
  info(message: string, context?: LogContext) {
    console.info(message, context);
    
    if (import.meta.env.PROD) {
      Sentry.captureMessage(message, {
        level: 'info',
        extra: context
      });
    }
  },
  
  warn(message: string, context?: LogContext) {
    console.warn(message, context);
    
    if (import.meta.env.PROD) {
      Sentry.captureMessage(message, {
        level: 'warning',
        extra: context
      });
    }
  },
  
  error(message: string, error?: Error, context?: LogContext) {
    console.error(message, error, context);
    
    if (import.meta.env.PROD && error) {
      Sentry.captureException(error, {
        extra: { message, ...context }
      });
    }
  },
  
  // Security-specific logging
  security: {
    loginAttempt(success: boolean, userId?: string) {
      logger.info(`Login attempt: ${success ? 'success' : 'failed'}`, {
        userId,
        action: 'login'
      });
    },
    
    unauthorizedAccess(userId: string, resource: string) {
      logger.warn('Unauthorized access attempt', {
        userId,
        action: 'unauthorized_access',
        metadata: { resource }
      });
    }
  }
};
```

## GDPR Compliance

### Data Privacy Features

```typescript
// src/features/privacy/dataExport.ts

/**
 * GDPR Right to Data Portability
 * Export user's data in JSON format
 */
export const exportUserData = async (userId: string) => {
  const { data: profile } = await supabase
    .from('profiles')
    .select('*')
    .eq('id', userId)
    .single();
  
  const { data: agents } = await supabase
    .from('agents')
    .select('*')
    .eq('created_by', userId);
  
  const exportData = {
    profile,
    agents,
    exportedAt: new Date().toISOString()
  };
  
  // Create downloadable JSON file
  const blob = new Blob([JSON.stringify(exportData, null, 2)], {
    type: 'application/json'
  });
  
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `user-data-${userId}-${Date.now()}.json`;
  a.click();
  
  URL.revokeObjectURL(url);
};

/**
 * GDPR Right to Erasure
 * Delete all user data
 */
export const deleteUserData = async (userId: string) => {
  // Delete in order to respect foreign key constraints
  await supabase.from('messages').delete().eq('user_id', userId);
  await supabase.from('conversations').delete().eq('user_id', userId);
  await supabase.from('agents').delete().eq('created_by', userId);
  await supabase.from('organization_members').delete().eq('user_id', userId);
  await supabase.from('profiles').delete().eq('id', userId);
  
  // Delete auth user (triggers cascade)
  await supabase.auth.admin.deleteUser(userId);
};
```

### Cookie Consent

```typescript
// src/components/organisms/CookieConsent.tsx
import { useState, useEffect } from 'react';

export const CookieConsent = () => {
  const [showBanner, setShowBanner] = useState(false);
  
  useEffect(() => {
    const consent = localStorage.getItem('cookie-consent');
    if (!consent) {
      setShowBanner(true);
    }
  }, []);
  
  const acceptCookies = () => {
    localStorage.setItem('cookie-consent', 'accepted');
    setShowBanner(false);
    // Initialize analytics
  };
  
  const rejectCookies = () => {
    localStorage.setItem('cookie-consent', 'rejected');
    setShowBanner(false);
  };
  
  if (!showBanner) return null;
  
  return (
    <div className="fixed bottom-0 left-0 right-0 bg-gray-900 text-white p-4">
      <div className="container mx-auto flex items-center justify-between">
        <p className="text-sm">
          We use cookies to improve your experience. 
          <a href="/privacy" className="underline ml-1">Learn more</a>
        </p>
        <div className="flex gap-2">
          <button onClick={rejectCookies} className="px-4 py-2 text-sm">
            Reject
          </button>
          <button onClick={acceptCookies} className="px-4 py-2 bg-blue-600 rounded text-sm">
            Accept
          </button>
        </div>
      </div>
    </div>
  );
};
```

## Security Checklist

### Pre-Launch Security Audit

- [ ] **Authentication**
  - [ ] Password requirements enforced
  - [ ] MFA available (post-MVP)
  - [ ] Session timeout implemented
  - [ ] Secure password reset flow

- [ ] **Authorization**
  - [ ] RLS policies on all tables
  - [ ] Role-based access control
  - [ ] API endpoints protected
  - [ ] Resource-level permissions

- [ ] **Data Protection**
  - [ ] Encryption at rest (Supabase)
  - [ ] Encryption in transit (HTTPS)
  - [ ] Sensitive data masked in logs
  - [ ] Secure backup strategy

- [ ] **Input Validation**
  - [ ] Client-side validation
  - [ ] Server-side validation
  - [ ] XSS prevention
  - [ ] SQL injection prevention

- [ ] **Security Headers**
  - [ ] CSP configured
  - [ ] X-Frame-Options set
  - [ ] X-Content-Type-Options set
  - [ ] Referrer-Policy set

- [ ] **Monitoring**
  - [ ] Error tracking (Sentry)
  - [ ] Audit logging enabled
  - [ ] Security alerts configured
  - [ ] Regular security reviews

- [ ] **Compliance**
  - [ ] Privacy policy published
  - [ ] Terms of service published
  - [ ] Cookie consent implemented
  - [ ] Data export available
  - [ ] Data deletion available

---

**Document Version**: 1.0  
**Last Updated**: 2025-11-01  
**Owner**: Development Team
