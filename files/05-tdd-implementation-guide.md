# Test-Driven Development (TDD) Guide

## TDD Philosophy & Principles

### The TDD Cycle: Red-Green-Refactor

```
┌─────────────────────────────────────────────────────────┐
│                    TDD Cycle                             │
└─────────────────────────────────────────────────────────┘

1. RED: Write a failing test
   ↓
   - Write the simplest test that defines desired behavior
   - Test should fail (no implementation yet)
   - Verify test fails for the right reason
   
2. GREEN: Make the test pass
   ↓
   - Write minimal code to pass the test
   - Don't worry about perfection
   - Focus on making it work
   
3. REFACTOR: Improve the code
   ↓
   - Clean up code while keeping tests green
   - Remove duplication
   - Improve design
   - Run tests frequently
   
4. REPEAT
   ↓
   (Back to step 1 for next feature)
```

### TDD Benefits for This Project

1. **Confidence in changes**: Refactor without fear
2. **Living documentation**: Tests describe system behavior
3. **Better design**: TDD forces modular, testable code
4. **Fewer bugs**: Catch issues early in development
5. **Faster debugging**: Pinpoint failures quickly

## Testing Pyramid

```
        ┌──────────────┐
        │     E2E      │  ← 10% (Slow, expensive)
        │  (Playwright)│
        └──────────────┘
       ┌────────────────┐
       │  Integration   │  ← 20% (Moderate speed)
       │    (Vitest)    │
       └────────────────┘
     ┌──────────────────┐
     │   Unit Tests     │  ← 70% (Fast, cheap)
     │    (Vitest)      │
     └──────────────────┘
```

### Test Distribution Strategy

- **Unit Tests (70%)**: Individual functions, hooks, utilities
- **Integration Tests (20%)**: Component + API interactions
- **E2E Tests (10%)**: Critical user journeys

## Testing Stack Setup

### Vitest Configuration

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./src/__tests__/setup.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      exclude: [
        'node_modules/',
        'src/__tests__/',
        '**/*.d.ts',
        '**/*.config.*',
        '**/mockData/',
        'dist/'
      ],
      statements: 80,
      branches: 80,
      functions: 80,
      lines: 80
    },
    // Run tests in parallel for speed
    pool: 'threads',
    poolOptions: {
      threads: {
        singleThread: false
      }
    }
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src')
    }
  }
});
```

### Test Setup File

```typescript
// src/__tests__/setup.ts
import { expect, afterEach, vi } from 'vitest';
import { cleanup } from '@testing-library/react';
import * as matchers from '@testing-library/jest-dom/matchers';

// Extend Vitest's expect with jest-dom matchers
expect.extend(matchers);

// Cleanup after each test
afterEach(() => {
  cleanup();
});

// Mock window.matchMedia (for responsive design tests)
Object.defineProperty(window, 'matchMedia', {
  writable: true,
  value: vi.fn().mockImplementation(query => ({
    matches: false,
    media: query,
    onchange: null,
    addListener: vi.fn(),
    removeListener: vi.fn(),
    addEventListener: vi.fn(),
    removeEventListener: vi.fn(),
    dispatchEvent: vi.fn(),
  })),
});

// Mock IntersectionObserver (for lazy loading tests)
global.IntersectionObserver = class IntersectionObserver {
  constructor() {}
  disconnect() {}
  observe() {}
  takeRecords() {
    return [];
  }
  unobserve() {}
} as any;
```

## Unit Testing Patterns

### 1. Testing Pure Functions (Utilities)

```typescript
// src/lib/utils/validation.ts
export const validateEmail = (email: string): boolean => {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return emailRegex.test(email);
};

export const validatePassword = (password: string): {
  isValid: boolean;
  errors: string[];
} => {
  const errors: string[] = [];
  
  if (password.length < 8) {
    errors.push('Password must be at least 8 characters');
  }
  if (!/[A-Z]/.test(password)) {
    errors.push('Password must contain an uppercase letter');
  }
  if (!/[a-z]/.test(password)) {
    errors.push('Password must contain a lowercase letter');
  }
  if (!/[0-9]/.test(password)) {
    errors.push('Password must contain a number');
  }
  
  return {
    isValid: errors.length === 0,
    errors
  };
};
```

```typescript
// src/lib/utils/validation.test.ts
import { describe, it, expect } from 'vitest';
import { validateEmail, validatePassword } from './validation';

describe('validateEmail', () => {
  it('should return true for valid email addresses', () => {
    expect(validateEmail('user@example.com')).toBe(true);
    expect(validateEmail('test.user@company.co.uk')).toBe(true);
  });
  
  it('should return false for invalid email addresses', () => {
    expect(validateEmail('invalid')).toBe(false);
    expect(validateEmail('user@')).toBe(false);
    expect(validateEmail('@example.com')).toBe(false);
    expect(validateEmail('user @example.com')).toBe(false);
  });
});

describe('validatePassword', () => {
  it('should validate a strong password', () => {
    const result = validatePassword('StrongP@ss123');
    expect(result.isValid).toBe(true);
    expect(result.errors).toHaveLength(0);
  });
  
  it('should reject passwords that are too short', () => {
    const result = validatePassword('Short1');
    expect(result.isValid).toBe(false);
    expect(result.errors).toContain('Password must be at least 8 characters');
  });
  
  it('should reject passwords without uppercase letters', () => {
    const result = validatePassword('lowercase123');
    expect(result.isValid).toBe(false);
    expect(result.errors).toContain('Password must contain an uppercase letter');
  });
  
  it('should accumulate multiple validation errors', () => {
    const result = validatePassword('weak');
    expect(result.isValid).toBe(false);
    expect(result.errors.length).toBeGreaterThan(1);
  });
});
```

### 2. Testing React Components

```typescript
// src/components/atoms/Button/Button.tsx
import { ButtonHTMLAttributes, ReactNode } from 'react';

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  isLoading?: boolean;
  children: ReactNode;
}

export const Button = ({
  variant = 'primary',
  size = 'md',
  isLoading = false,
  children,
  disabled,
  ...props
}: ButtonProps) => {
  const baseClasses = 'rounded font-medium transition-colors';
  
  const variantClasses = {
    primary: 'bg-blue-600 hover:bg-blue-700 text-white',
    secondary: 'bg-gray-200 hover:bg-gray-300 text-gray-800',
    danger: 'bg-red-600 hover:bg-red-700 text-white'
  };
  
  const sizeClasses = {
    sm: 'px-3 py-1 text-sm',
    md: 'px-4 py-2 text-base',
    lg: 'px-6 py-3 text-lg'
  };
  
  return (
    <button
      className={`${baseClasses} ${variantClasses[variant]} ${sizeClasses[size]}`}
      disabled={disabled || isLoading}
      {...props}
    >
      {isLoading ? 'Loading...' : children}
    </button>
  );
};
```

```typescript
// src/components/atoms/Button/Button.test.tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen, fireEvent } from '@testing-library/react';
import { Button } from './Button';

describe('Button', () => {
  it('should render with children text', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByRole('button', { name: 'Click me' })).toBeInTheDocument();
  });
  
  it('should apply primary variant by default', () => {
    render(<Button>Primary</Button>);
    const button = screen.getByRole('button');
    expect(button).toHaveClass('bg-blue-600');
  });
  
  it('should apply secondary variant when specified', () => {
    render(<Button variant="secondary">Secondary</Button>);
    const button = screen.getByRole('button');
    expect(button).toHaveClass('bg-gray-200');
  });
  
  it('should apply danger variant when specified', () => {
    render(<Button variant="danger">Delete</Button>);
    const button = screen.getByRole('button');
    expect(button).toHaveClass('bg-red-600');
  });
  
  it('should handle click events', () => {
    const handleClick = vi.fn();
    render(<Button onClick={handleClick}>Click</Button>);
    
    fireEvent.click(screen.getByRole('button'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
  
  it('should show loading state', () => {
    render(<Button isLoading>Submit</Button>);
    expect(screen.getByText('Loading...')).toBeInTheDocument();
  });
  
  it('should be disabled when loading', () => {
    render(<Button isLoading>Submit</Button>);
    expect(screen.getByRole('button')).toBeDisabled();
  });
  
  it('should be disabled when disabled prop is true', () => {
    render(<Button disabled>Disabled</Button>);
    expect(screen.getByRole('button')).toBeDisabled();
  });
});
```

### 3. Testing Custom Hooks

```typescript
// src/features/auth/hooks/useAuth.ts
import { useState, useEffect } from 'react';
import { Session } from '@supabase/supabase-js';
import { supabase } from '@/lib/supabase/client';

export const useAuth = () => {
  const [session, setSession] = useState<Session | null>(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    // Get initial session
    supabase.auth.getSession().then(({ data: { session } }) => {
      setSession(session);
      setLoading(false);
    });
    
    // Listen for changes
    const { data: { subscription } } = supabase.auth.onAuthStateChange(
      (_event, session) => {
        setSession(session);
      }
    );
    
    return () => subscription.unsubscribe();
  }, []);
  
  const signIn = async (email: string, password: string) => {
    const { data, error } = await supabase.auth.signInWithPassword({
      email,
      password
    });
    return { data, error };
  };
  
  const signOut = async () => {
    const { error } = await supabase.auth.signOut();
    return { error };
  };
  
  return {
    session,
    loading,
    user: session?.user ?? null,
    signIn,
    signOut
  };
};
```

```typescript
// src/features/auth/hooks/useAuth.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { renderHook, waitFor } from '@testing-library/react';
import { useAuth } from './useAuth';
import { supabase } from '@/lib/supabase/client';

// Mock Supabase client
vi.mock('@/lib/supabase/client', () => ({
  supabase: {
    auth: {
      getSession: vi.fn(),
      onAuthStateChange: vi.fn(),
      signInWithPassword: vi.fn(),
      signOut: vi.fn()
    }
  }
}));

describe('useAuth', () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });
  
  it('should initialize with loading state', () => {
    const mockSubscription = { unsubscribe: vi.fn() };
    vi.mocked(supabase.auth.getSession).mockResolvedValue({
      data: { session: null },
      error: null
    });
    vi.mocked(supabase.auth.onAuthStateChange).mockReturnValue({
      data: { subscription: mockSubscription }
    } as any);
    
    const { result } = renderHook(() => useAuth());
    
    expect(result.current.loading).toBe(true);
    expect(result.current.session).toBe(null);
  });
  
  it('should load session on mount', async () => {
    const mockSession = {
      user: { id: '123', email: 'test@example.com' }
    };
    
    const mockSubscription = { unsubscribe: vi.fn() };
    vi.mocked(supabase.auth.getSession).mockResolvedValue({
      data: { session: mockSession as any },
      error: null
    });
    vi.mocked(supabase.auth.onAuthStateChange).mockReturnValue({
      data: { subscription: mockSubscription }
    } as any);
    
    const { result } = renderHook(() => useAuth());
    
    await waitFor(() => {
      expect(result.current.loading).toBe(false);
    });
    
    expect(result.current.session).toEqual(mockSession);
    expect(result.current.user).toEqual(mockSession.user);
  });
  
  it('should call signIn with correct credentials', async () => {
    const mockSubscription = { unsubscribe: vi.fn() };
    vi.mocked(supabase.auth.getSession).mockResolvedValue({
      data: { session: null },
      error: null
    });
    vi.mocked(supabase.auth.onAuthStateChange).mockReturnValue({
      data: { subscription: mockSubscription }
    } as any);
    vi.mocked(supabase.auth.signInWithPassword).mockResolvedValue({
      data: { session: null, user: null },
      error: null
    });
    
    const { result } = renderHook(() => useAuth());
    
    await waitFor(() => {
      expect(result.current.loading).toBe(false);
    });
    
    await result.current.signIn('test@example.com', 'password123');
    
    expect(supabase.auth.signInWithPassword).toHaveBeenCalledWith({
      email: 'test@example.com',
      password: 'password123'
    });
  });
});
```

### 4. Testing API Functions

```typescript
// src/features/agents/api/agentsApi.ts
import { supabase } from '@/lib/supabase/client';
import { Agent, CreateAgentInput } from '@/types/agent.types';

export const fetchAgents = async (organizationId: string): Promise<Agent[]> => {
  const { data, error } = await supabase
    .from('agents')
    .select('*')
    .eq('organization_id', organizationId)
    .is('deleted_at', null)
    .order('created_at', { ascending: false });
  
  if (error) throw error;
  return data;
};

export const createAgent = async (input: CreateAgentInput): Promise<Agent> => {
  const { data, error } = await supabase
    .from('agents')
    .insert(input)
    .select()
    .single();
  
  if (error) throw error;
  return data;
};
```

```typescript
// src/features/agents/api/agentsApi.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { fetchAgents, createAgent } from './agentsApi';
import { supabase } from '@/lib/supabase/client';

vi.mock('@/lib/supabase/client');

describe('agentsApi', () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });
  
  describe('fetchAgents', () => {
    it('should fetch agents for an organization', async () => {
      const mockAgents = [
        { id: '1', name: 'Agent 1', organization_id: 'org-1' },
        { id: '2', name: 'Agent 2', organization_id: 'org-1' }
      ];
      
      const mockQuery = {
        select: vi.fn().mockReturnThis(),
        eq: vi.fn().mockReturnThis(),
        is: vi.fn().mockReturnThis(),
        order: vi.fn().mockResolvedValue({ data: mockAgents, error: null })
      };
      
      vi.mocked(supabase.from).mockReturnValue(mockQuery as any);
      
      const result = await fetchAgents('org-1');
      
      expect(result).toEqual(mockAgents);
      expect(mockQuery.eq).toHaveBeenCalledWith('organization_id', 'org-1');
      expect(mockQuery.is).toHaveBeenCalledWith('deleted_at', null);
    });
    
    it('should throw error when fetch fails', async () => {
      const mockError = new Error('Database error');
      
      const mockQuery = {
        select: vi.fn().mockReturnThis(),
        eq: vi.fn().mockReturnThis(),
        is: vi.fn().mockReturnThis(),
        order: vi.fn().mockResolvedValue({ data: null, error: mockError })
      };
      
      vi.mocked(supabase.from).mockReturnValue(mockQuery as any);
      
      await expect(fetchAgents('org-1')).rejects.toThrow('Database error');
    });
  });
  
  describe('createAgent', () => {
    it('should create a new agent', async () => {
      const input = {
        name: 'New Agent',
        organization_id: 'org-1',
        agent_type: 'chatbot' as const
      };
      
      const mockAgent = { id: '123', ...input };
      
      const mockQuery = {
        insert: vi.fn().mockReturnThis(),
        select: vi.fn().mockReturnThis(),
        single: vi.fn().mockResolvedValue({ data: mockAgent, error: null })
      };
      
      vi.mocked(supabase.from).mockReturnValue(mockQuery as any);
      
      const result = await createAgent(input);
      
      expect(result).toEqual(mockAgent);
      expect(mockQuery.insert).toHaveBeenCalledWith(input);
    });
  });
});
```

## Integration Testing Patterns

### Testing Components with API Integration

```typescript
// src/pages/agents/AgentList.test.tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen, waitFor } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { AgentList } from './AgentList';
import * as agentsApi from '@/features/agents/api/agentsApi';

vi.mock('@/features/agents/api/agentsApi');

const createWrapper = () => {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: { retry: false },
      mutations: { retry: false }
    }
  });
  
  return ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
};

describe('AgentList Integration', () => {
  it('should display loading state initially', () => {
    vi.mocked(agentsApi.fetchAgents).mockImplementation(
      () => new Promise(() => {}) // Never resolves
    );
    
    render(<AgentList />, { wrapper: createWrapper() });
    
    expect(screen.getByText(/loading/i)).toBeInTheDocument();
  });
  
  it('should display agents after loading', async () => {
    const mockAgents = [
      { id: '1', name: 'Agent 1', status: 'active' },
      { id: '2', name: 'Agent 2', status: 'active' }
    ];
    
    vi.mocked(agentsApi.fetchAgents).mockResolvedValue(mockAgents as any);
    
    render(<AgentList />, { wrapper: createWrapper() });
    
    await waitFor(() => {
      expect(screen.getByText('Agent 1')).toBeInTheDocument();
      expect(screen.getByText('Agent 2')).toBeInTheDocument();
    });
  });
  
  it('should display error message when fetch fails', async () => {
    vi.mocked(agentsApi.fetchAgents).mockRejectedValue(
      new Error('Failed to fetch')
    );
    
    render(<AgentList />, { wrapper: createWrapper() });
    
    await waitFor(() => {
      expect(screen.getByText(/error/i)).toBeInTheDocument();
    });
  });
});
```

## E2E Testing with Playwright

### Playwright Configuration

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './src/__tests__/e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  
  use: {
    baseURL: 'http://localhost:5173',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure'
  },
  
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] }
    },
    {
      name: 'Mobile Chrome',
      use: { ...devices['Pixel 5'] }
    },
    {
      name: 'Mobile Safari',
      use: { ...devices['iPhone 12'] }
    }
  ],
  
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:5173',
    reuseExistingServer: !process.env.CI
  }
});
```

### E2E Test Example

```typescript
// src/__tests__/e2e/auth.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Authentication Flow', () => {
  test('should allow user to sign up', async ({ page }) => {
    await page.goto('/auth/register');
    
    // Fill in registration form
    await page.fill('input[name="email"]', 'newuser@example.com');
    await page.fill('input[name="password"]', 'SecurePass123!');
    await page.fill('input[name="confirmPassword"]', 'SecurePass123!');
    
    // Submit form
    await page.click('button[type="submit"]');
    
    // Should redirect to verification page
    await expect(page).toHaveURL(/verify-email/);
    await expect(page.locator('text=Check your email')).toBeVisible();
  });
  
  test('should allow user to sign in', async ({ page }) => {
    await page.goto('/auth/login');
    
    // Fill in login form
    await page.fill('input[name="email"]', 'test@example.com');
    await page.fill('input[name="password"]', 'password123');
    
    // Submit form
    await page.click('button[type="submit"]');
    
    // Should redirect to dashboard
    await expect(page).toHaveURL('/dashboard');
    await expect(page.locator('text=Welcome back')).toBeVisible();
  });
  
  test('should show error for invalid credentials', async ({ page }) => {
    await page.goto('/auth/login');
    
    await page.fill('input[name="email"]', 'wrong@example.com');
    await page.fill('input[name="password"]', 'wrongpassword');
    await page.click('button[type="submit"]');
    
    // Should show error message
    await expect(page.locator('text=Invalid credentials')).toBeVisible();
    // Should stay on login page
    await expect(page).toHaveURL(/login/);
  });
});

test.describe('Agent Management', () => {
  test.beforeEach(async ({ page }) => {
    // Login before each test
    await page.goto('/auth/login');
    await page.fill('input[name="email"]', 'test@example.com');
    await page.fill('input[name="password"]', 'password123');
    await page.click('button[type="submit"]');
    await page.waitForURL('/dashboard');
  });
  
  test('should create a new agent', async ({ page }) => {
    await page.goto('/agents');
    await page.click('text=Create Agent');
    
    // Fill in agent form
    await page.fill('input[name="name"]', 'Test Agent');
    await page.fill('textarea[name="description"]', 'A test agent');
    await page.selectOption('select[name="agent_type"]', 'chatbot');
    
    // Submit
    await page.click('button:has-text("Create")');
    
    // Should redirect to agent detail
    await expect(page).toHaveURL(/agents\/[a-z0-9-]+/);
    await expect(page.locator('h1:has-text("Test Agent")')).toBeVisible();
  });
  
  test('should list all agents', async ({ page }) => {
    await page.goto('/agents');
    
    // Should show agents list
    await expect(page.locator('[data-testid="agent-card"]')).toHaveCount(
      await page.locator('[data-testid="agent-card"]').count()
    );
  });
});
```

## Test Coverage Strategy

### Coverage Goals

```yaml
Overall: 80%+
  - Statements: 80%
  - Branches: 80%
  - Functions: 80%
  - Lines: 80%

Critical Paths: 100%
  - Authentication
  - Payment processing (future)
  - Data mutations

UI Components: 70%+
  - Focus on logic and interactions
  - Less focus on styling

Utilities: 100%
  - Pure functions should be fully tested
```

### Running Tests

```json
// package.json scripts
{
  "scripts": {
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:coverage": "vitest --coverage",
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui",
    "test:ci": "vitest run && playwright test"
  }
}
```

## CI/CD Integration

### GitHub Actions Workflow

```yaml
# .github/workflows/test.yml
name: Test Suite

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run linters
        run: npm run lint
      
      - name: Type check
        run: npm run type-check
      
      - name: Run unit tests
        run: npm run test:coverage
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/coverage-final.json
      
      - name: Install Playwright
        run: npx playwright install --with-deps
      
      - name: Run E2E tests
        run: npm run test:e2e
        env:
          VITE_SUPABASE_URL: ${{ secrets.SUPABASE_URL }}
          VITE_SUPABASE_ANON_KEY: ${{ secrets.SUPABASE_ANON_KEY }}
      
      - name: Upload Playwright report
        uses: actions/upload-artifact@v3
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
```

## Testing Best Practices

### DO's

✅ Write tests before implementation (true TDD)  
✅ Test behavior, not implementation details  
✅ Use descriptive test names  
✅ Keep tests simple and focused  
✅ Mock external dependencies  
✅ Test edge cases and error states  
✅ Maintain tests like production code  
✅ Run tests frequently during development  

### DON'Ts

❌ Test implementation details (internal state)  
❌ Write tests that depend on each other  
❌ Ignore failing tests  
❌ Over-mock (mock only what's necessary)  
❌ Test third-party libraries  
❌ Write tests just for coverage  
❌ Skip tests in CI/CD  

---

**Document Version**: 1.0  
**Last Updated**: 2025-11-01  
**Owner**: Development Team
