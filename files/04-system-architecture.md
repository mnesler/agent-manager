# System Architecture

## Architecture Overview

### Pattern: Jamstack + Serverless Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     End Users                            │
│              (Mobile & Desktop Browsers)                 │
└────────────────────┬────────────────────────────────────┘
                     │
                     │ HTTPS
                     ▼
┌─────────────────────────────────────────────────────────┐
│                  CDN / Edge Network                      │
│                    (Vercel Edge)                         │
│  - Static assets (HTML, CSS, JS)                        │
│  - Image optimization                                    │
│  - Edge caching                                          │
└────────────────────┬────────────────────────────────────┘
                     │
                     │
        ┌────────────┴────────────┐
        │                         │
        ▼                         ▼
┌──────────────┐          ┌──────────────┐
│   React SPA  │          │   Service    │
│   (Browser)  │◄────────►│   Worker     │
│              │          │   (PWA)      │
└──────┬───────┘          └──────────────┘
       │
       │ REST / GraphQL
       │
       ▼
┌─────────────────────────────────────────────────────────┐
│                  Supabase Platform                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │  PostgreSQL  │  │   Auth       │  │   Storage    │ │
│  │  Database    │  │   (JWT)      │  │   (S3-like)  │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │  PostgREST   │  │   Realtime   │  │    Edge      │ │
│  │  (Auto API)  │  │   (WebSocket)│  │   Functions  │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
└────────────────────┬────────────────────────────────────┘
                     │
                     │ External APIs
                     ▼
┌─────────────────────────────────────────────────────────┐
│              Third-party Services                        │
│  - OpenAI API (AI agents)                               │
│  - Stripe (payments - future)                           │
│  - SendGrid (emails - future)                           │
└─────────────────────────────────────────────────────────┘
```

## Frontend Architecture

### Component Structure (Atomic Design Pattern)

```
src/
├── components/
│   ├── atoms/              # Basic building blocks
│   │   ├── Button/
│   │   │   ├── Button.tsx
│   │   │   ├── Button.test.tsx
│   │   │   └── Button.stories.tsx (optional)
│   │   ├── Input/
│   │   ├── Badge/
│   │   └── Avatar/
│   │
│   ├── molecules/          # Simple component combinations
│   │   ├── FormField/
│   │   ├── SearchBar/
│   │   ├── AgentCard/
│   │   └── StatCard/
│   │
│   ├── organisms/          # Complex components
│   │   ├── Header/
│   │   ├── Sidebar/
│   │   ├── AgentList/
│   │   ├── ConversationPanel/
│   │   └── DashboardMetrics/
│   │
│   └── templates/          # Page-level layouts
│       ├── DashboardLayout/
│       ├── AuthLayout/
│       └── AgentDetailLayout/
│
├── pages/                  # Route components
│   ├── auth/
│   │   ├── Login.tsx
│   │   ├── Login.test.tsx
│   │   ├── Register.tsx
│   │   └── ForgotPassword.tsx
│   │
│   ├── dashboard/
│   │   ├── Dashboard.tsx
│   │   └── Dashboard.test.tsx
│   │
│   ├── agents/
│   │   ├── AgentList.tsx
│   │   ├── AgentDetail.tsx
│   │   ├── AgentCreate.tsx
│   │   └── AgentEdit.tsx
│   │
│   └── settings/
│       ├── Profile.tsx
│       └── Organization.tsx
│
├── features/               # Feature-based modules
│   ├── auth/
│   │   ├── hooks/
│   │   │   ├── useAuth.ts
│   │   │   └── useAuth.test.ts
│   │   ├── stores/
│   │   │   ├── authStore.ts
│   │   │   └── authStore.test.ts
│   │   └── api/
│   │       ├── authApi.ts
│   │       └── authApi.test.ts
│   │
│   ├── agents/
│   │   ├── hooks/
│   │   │   ├── useAgents.ts
│   │   │   ├── useAgentDetail.ts
│   │   │   └── useCreateAgent.ts
│   │   ├── stores/
│   │   │   └── agentStore.ts
│   │   └── api/
│   │       └── agentsApi.ts
│   │
│   └── conversations/
│       ├── hooks/
│       ├── stores/
│       └── api/
│
├── lib/                    # Utilities and helpers
│   ├── supabase/
│   │   ├── client.ts       # Supabase client initialization
│   │   └── types.ts        # Generated database types
│   │
│   ├── utils/
│   │   ├── validation.ts
│   │   ├── formatting.ts
│   │   └── date.ts
│   │
│   └── constants/
│       ├── routes.ts
│       └── config.ts
│
├── hooks/                  # Shared custom hooks
│   ├── useMediaQuery.ts
│   ├── useDebounce.ts
│   └── useLocalStorage.ts
│
├── types/                  # TypeScript type definitions
│   ├── agent.types.ts
│   ├── user.types.ts
│   └── api.types.ts
│
├── styles/                 # Global styles
│   ├── globals.css
│   └── tailwind.css
│
├── __tests__/             # Integration tests
│   ├── e2e/
│   │   ├── auth.spec.ts
│   │   └── agents.spec.ts
│   └── integration/
│
└── App.tsx                # Root component
```

### State Management Architecture

```typescript
/**
 * State Management Layers
 * 
 * 1. Server State (React Query)
 *    - API data caching
 *    - Background refetching
 *    - Optimistic updates
 * 
 * 2. Client State (Zustand)
 *    - UI state (modals, sidebar open/close)
 *    - User preferences
 *    - Temporary form data
 * 
 * 3. URL State (React Router)
 *    - Current page
 *    - Filters and search params
 */

// Example: Agent Store (Zustand)
interface AgentStore {
  selectedAgentId: string | null;
  setSelectedAgentId: (id: string | null) => void;
  
  isCreatingAgent: boolean;
  setIsCreatingAgent: (value: boolean) => void;
}

// Example: Agent Query (React Query)
const useAgents = () => {
  return useQuery({
    queryKey: ['agents'],
    queryFn: fetchAgents,
    staleTime: 5 * 60 * 1000, // 5 minutes
  });
};
```

### Routing Structure

```typescript
// Route configuration
const routes = [
  {
    path: '/',
    element: <ProtectedRoute><DashboardLayout /></ProtectedRoute>,
    children: [
      { index: true, element: <Dashboard /> },
      { path: 'agents', element: <AgentList /> },
      { path: 'agents/:id', element: <AgentDetail /> },
      { path: 'agents/new', element: <AgentCreate /> },
      { path: 'conversations', element: <ConversationList /> },
      { path: 'settings', element: <Settings /> },
    ]
  },
  {
    path: '/auth',
    element: <AuthLayout />,
    children: [
      { path: 'login', element: <Login /> },
      { path: 'register', element: <Register /> },
      { path: 'forgot-password', element: <ForgotPassword /> },
    ]
  },
  {
    path: '*',
    element: <NotFound />
  }
];
```

## Backend Architecture (Supabase)

### Data Flow

```
┌─────────────┐
│   Client    │
│  (React)    │
└──────┬──────┘
       │
       │ 1. Request with JWT
       ▼
┌─────────────────────────────────┐
│     Supabase Client Library     │
│  - Handles auth automatically   │
│  - Constructs API requests      │
└──────┬──────────────────────────┘
       │
       │ 2. HTTP Request
       ▼
┌─────────────────────────────────┐
│        Supabase API             │
│     (PostgREST / Realtime)      │
└──────┬──────────────────────────┘
       │
       │ 3. Verify JWT
       ▼
┌─────────────────────────────────┐
│      Row Level Security         │
│   - Check user permissions      │
│   - Filter data by policy       │
└──────┬──────────────────────────┘
       │
       │ 4. Execute Query
       ▼
┌─────────────────────────────────┐
│      PostgreSQL Database        │
│   - Return filtered results     │
└──────┬──────────────────────────┘
       │
       │ 5. Response
       ▼
┌─────────────┐
│   Client    │
└─────────────┘
```

### API Layer Strategy

#### Direct Database Access (Primary)
```typescript
// For simple CRUD operations
const { data, error } = await supabase
  .from('agents')
  .select('*')
  .eq('organization_id', orgId)
  .order('created_at', { ascending: false });
```

#### Edge Functions (Complex Logic)
```typescript
// For business logic, external API calls, or complex operations
// Example: Creating an agent with AI model initialization

// Edge Function: /functions/create-agent/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts';
import { createClient } from '@supabase/supabase-js';

serve(async (req) => {
  const { name, config } = await req.json();
  
  // Initialize Supabase client with service role
  const supabase = createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
  );
  
  // Complex business logic
  // 1. Validate agent configuration
  // 2. Initialize AI model connection
  // 3. Create database record
  // 4. Set up webhooks/integrations
  
  const { data, error } = await supabase
    .from('agents')
    .insert({ name, config })
    .select()
    .single();
  
  return new Response(JSON.stringify(data), {
    headers: { 'Content-Type': 'application/json' },
  });
});
```

### Authentication Flow

```
┌──────────────────────────────────────────────────────────┐
│                    Authentication Flow                    │
└──────────────────────────────────────────────────────────┘

1. Sign Up
   User Input → Supabase Auth → Create auth.users record
                              → Trigger: Create profiles record
                              → Send verification email

2. Email Verification
   Click link → Supabase confirms → Update user.confirmed_at

3. Sign In
   Credentials → Supabase Auth → Verify password
                               → Generate JWT + Refresh Token
                               → Return tokens to client

4. Authenticated Requests
   Request + JWT → Supabase API → Verify JWT signature
                                → Extract user.id
                                → Apply RLS policies
                                → Return filtered data

5. Token Refresh
   Refresh Token → Supabase Auth → Validate refresh token
                                 → Generate new JWT
                                 → Return new token

6. Sign Out
   Client → Clear tokens → Revoke refresh token (optional)
```

## Mobile-First Responsive Design

### Breakpoint Strategy

```css
/* Mobile First Approach */
/* Base styles: Mobile (< 640px) */
.container {
  padding: 1rem;
}

/* sm: Small tablets (≥ 640px) */
@media (min-width: 640px) {
  .container {
    padding: 1.5rem;
  }
}

/* md: Tablets (≥ 768px) */
@media (min-width: 768px) {
  .container {
    padding: 2rem;
  }
}

/* lg: Desktop (≥ 1024px) */
@media (min-width: 1024px) {
  .container {
    padding: 3rem;
  }
}
```

### Component Adaptation Pattern

```typescript
// Mobile-first component design
const AgentCard = ({ agent }: AgentCardProps) => {
  const isMobile = useMediaQuery('(max-width: 768px)');
  
  return (
    <div className="
      flex flex-col           /* Mobile: Stack vertically */
      md:flex-row            /* Desktop: Horizontal layout */
      gap-4
      p-4 md:p-6             /* More padding on desktop */
    ">
      {/* Mobile: Full width buttons */}
      {/* Desktop: Inline buttons */}
      <div className="flex flex-col md:flex-row gap-2">
        <Button className="w-full md:w-auto">Edit</Button>
        <Button className="w-full md:w-auto">Delete</Button>
      </div>
    </div>
  );
};
```

## Progressive Web App (PWA) Architecture

### Service Worker Strategy

```typescript
// Service Worker: Cache-First with Network Fallback
// Good for static assets and API responses

const CACHE_NAME = 'ai-agent-saas-v1';
const urlsToCache = [
  '/',
  '/static/css/main.css',
  '/static/js/main.js',
  '/manifest.json'
];

// Install: Cache static assets
self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then(cache => cache.addAll(urlsToCache))
  );
});

// Fetch: Cache-first strategy
self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request)
      .then(response => {
        // Cache hit - return response
        if (response) return response;
        
        // Clone the request
        return fetch(event.request.clone())
          .then(response => {
            // Check if valid response
            if (!response || response.status !== 200) {
              return response;
            }
            
            // Cache the response
            const responseToCache = response.clone();
            caches.open(CACHE_NAME)
              .then(cache => {
                cache.put(event.request, responseToCache);
              });
            
            return response;
          });
      })
  );
});
```

### Offline Support

```typescript
// Offline detection and UI adaptation
const useOnlineStatus = () => {
  const [isOnline, setIsOnline] = useState(navigator.onLine);
  
  useEffect(() => {
    const handleOnline = () => setIsOnline(true);
    const handleOffline = () => setIsOnline(false);
    
    window.addEventListener('online', handleOnline);
    window.addEventListener('offline', handleOffline);
    
    return () => {
      window.removeEventListener('online', handleOnline);
      window.removeEventListener('offline', handleOffline);
    };
  }, []);
  
  return isOnline;
};

// Usage in components
const Dashboard = () => {
  const isOnline = useOnlineStatus();
  
  return (
    <div>
      {!isOnline && (
        <Banner type="warning">
          You're offline. Some features may be limited.
        </Banner>
      )}
      {/* Rest of dashboard */}
    </div>
  );
};
```

## Performance Optimization

### Code Splitting Strategy

```typescript
// Route-based code splitting
import { lazy, Suspense } from 'react';

const Dashboard = lazy(() => import('./pages/dashboard/Dashboard'));
const AgentList = lazy(() => import('./pages/agents/AgentList'));
const Settings = lazy(() => import('./pages/settings/Settings'));

function App() {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <Routes>
        <Route path="/" element={<Dashboard />} />
        <Route path="/agents" element={<AgentList />} />
        <Route path="/settings" element={<Settings />} />
      </Routes>
    </Suspense>
  );
}
```

### Image Optimization

```typescript
// Lazy load images with placeholder
import { useState, useEffect } from 'react';

const LazyImage = ({ src, alt, placeholder }) => {
  const [imageSrc, setImageSrc] = useState(placeholder);
  const [imageRef, setImageRef] = useState<HTMLImageElement | null>(null);
  
  useEffect(() => {
    if (!imageRef || !src) return;
    
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach(entry => {
          if (entry.isIntersecting) {
            setImageSrc(src);
            observer.unobserve(imageRef);
          }
        });
      },
      { threshold: 0.01 }
    );
    
    observer.observe(imageRef);
    
    return () => {
      if (imageRef) observer.unobserve(imageRef);
    };
  }, [imageRef, src]);
  
  return <img ref={setImageRef} src={imageSrc} alt={alt} />;
};
```

## Security Architecture

### Authentication Security

```typescript
// Secure token storage
// 1. Access token: Memory only (never localStorage)
// 2. Refresh token: httpOnly cookie (Supabase handles this)

// Auth context implementation
const AuthProvider = ({ children }) => {
  const [session, setSession] = useState<Session | null>(null);
  
  useEffect(() => {
    // Get initial session
    supabase.auth.getSession().then(({ data: { session } }) => {
      setSession(session);
    });
    
    // Listen for auth changes
    const { data: { subscription } } = supabase.auth.onAuthStateChange(
      (_event, session) => {
        setSession(session);
      }
    );
    
    return () => subscription.unsubscribe();
  }, []);
  
  return (
    <AuthContext.Provider value={{ session }}>
      {children}
    </AuthContext.Provider>
  );
};
```

### API Security

```typescript
// Rate limiting and security headers (via Vercel/Supabase)
// vercel.json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-XSS-Protection",
          "value": "1; mode=block"
        },
        {
          "key": "Referrer-Policy",
          "value": "strict-origin-when-cross-origin"
        }
      ]
    }
  ]
}
```

## Error Handling & Monitoring

### Error Boundary Implementation

```typescript
class ErrorBoundary extends React.Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false, error: null };
  }
  
  static getDerivedStateFromError(error: Error) {
    return { hasError: true, error };
  }
  
  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    // Log to Sentry
    console.error('Error caught by boundary:', error, errorInfo);
    // Sentry.captureException(error, { extra: errorInfo });
  }
  
  render() {
    if (this.state.hasError) {
      return <ErrorFallback error={this.state.error} />;
    }
    
    return this.props.children;
  }
}
```

## Deployment Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Git Repository                        │
│                      (GitHub)                            │
└────────────────────┬────────────────────────────────────┘
                     │
                     │ git push
                     ▼
┌─────────────────────────────────────────────────────────┐
│                  GitHub Actions CI/CD                    │
│  1. Run linters (ESLint, Prettier)                      │
│  2. Type check (TypeScript)                             │
│  3. Run unit tests (Vitest)                             │
│  4. Build application                                    │
│  5. Run E2E tests (Playwright)                          │
└────────────────────┬────────────────────────────────────┘
                     │
                     │ Deploy (if tests pass)
                     ▼
┌─────────────────────────────────────────────────────────┐
│                    Vercel Platform                       │
│  - Build optimization                                    │
│  - Deploy to edge network                               │
│  - Automatic HTTPS                                       │
│  - Preview deployments for PRs                          │
└─────────────────────────────────────────────────────────┘
```

---

**Document Version**: 1.0  
**Last Updated**: 2025-11-01  
**Owner**: Development Team
