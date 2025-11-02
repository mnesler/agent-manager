# Deployment & CI/CD Configuration

## Deployment Strategy

### Overview

```
┌──────────────────────────────────────────────────────────┐
│                  Deployment Pipeline                      │
└──────────────────────────────────────────────────────────┘

Developer Push
       ↓
GitHub Repository
       ↓
GitHub Actions (CI)
   ├── Lint & Format Check
   ├── Type Check
   ├── Unit Tests
   ├── Integration Tests
   └── Build
       ↓
   All Checks Pass?
       ↓ Yes
GitHub Actions (CD)
   ├── Build Production
   ├── E2E Tests
   └── Deploy to Vercel
       ↓
Vercel Edge Network
   ├── Automatic HTTPS
   ├── CDN Distribution
   └── Preview Deployments
```

## Environment Configuration

### Environment Variables

```bash
# .env.example
# Copy this to .env.local for local development

# Supabase Configuration
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key

# Application Configuration
VITE_APP_NAME=AI Agent SaaS
VITE_APP_URL=http://localhost:5173

# Analytics (Optional)
VITE_POSTHOG_KEY=your-posthog-key
VITE_POSTHOG_HOST=https://app.posthog.com

# Error Tracking (Optional)
VITE_SENTRY_DSN=your-sentry-dsn
```

### Environment-Specific Variables

```typescript
// src/lib/constants/config.ts
export const config = {
  app: {
    name: import.meta.env.VITE_APP_NAME || 'AI Agent SaaS',
    url: import.meta.env.VITE_APP_URL || 'http://localhost:5173',
    environment: import.meta.env.MODE // 'development' | 'production' | 'test'
  },
  supabase: {
    url: import.meta.env.VITE_SUPABASE_URL,
    anonKey: import.meta.env.VITE_SUPABASE_ANON_KEY
  },
  analytics: {
    posthogKey: import.meta.env.VITE_POSTHOG_KEY,
    posthogHost: import.meta.env.VITE_POSTHOG_HOST
  },
  sentry: {
    dsn: import.meta.env.VITE_SENTRY_DSN,
    enabled: import.meta.env.PROD // Only in production
  }
} as const;

// Type-safe environment variables
if (!config.supabase.url || !config.supabase.anonKey) {
  throw new Error('Missing required Supabase environment variables');
}
```

## GitHub Actions CI/CD

### Main Workflow

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

env:
  NODE_VERSION: '20'

jobs:
  # Job 1: Code Quality Checks
  quality:
    name: Code Quality
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run ESLint
        run: npm run lint
      
      - name: Run Prettier check
        run: npm run format:check
      
      - name: TypeScript type check
        run: npm run type-check

  # Job 2: Unit and Integration Tests
  test:
    name: Unit & Integration Tests
    runs-on: ubuntu-latest
    needs: quality
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests with coverage
        run: npm run test:coverage
      
      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/coverage-final.json
          flags: unittests
          name: codecov-umbrella
          fail_ci_if_error: false
      
      - name: Check coverage threshold
        run: |
          COVERAGE=$(cat coverage/coverage-summary.json | jq '.total.lines.pct')
          if (( $(echo "$COVERAGE < 80" | bc -l) )); then
            echo "Coverage $COVERAGE% is below 80% threshold"
            exit 1
          fi

  # Job 3: Build
  build:
    name: Build Application
    runs-on: ubuntu-latest
    needs: test
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Build application
        run: npm run build
        env:
          VITE_SUPABASE_URL: ${{ secrets.VITE_SUPABASE_URL }}
          VITE_SUPABASE_ANON_KEY: ${{ secrets.VITE_SUPABASE_ANON_KEY }}
      
      - name: Upload build artifacts
        uses: actions/upload-artifact@v3
        with:
          name: dist
          path: dist/
          retention-days: 1

  # Job 4: E2E Tests
  e2e:
    name: E2E Tests
    runs-on: ubuntu-latest
    needs: build
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Install Playwright browsers
        run: npx playwright install --with-deps
      
      - name: Run Playwright tests
        run: npm run test:e2e
        env:
          VITE_SUPABASE_URL: ${{ secrets.VITE_SUPABASE_URL }}
          VITE_SUPABASE_ANON_KEY: ${{ secrets.VITE_SUPABASE_ANON_KEY }}
      
      - name: Upload Playwright report
        uses: actions/upload-artifact@v3
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 7

  # Job 5: Deploy to Vercel (only on main branch)
  deploy:
    name: Deploy to Production
    runs-on: ubuntu-latest
    needs: [quality, test, build, e2e]
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
```

### Preview Deployments Workflow

```yaml
# .github/workflows/preview.yml
name: Preview Deployment

on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  deploy-preview:
    name: Deploy Preview
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Deploy to Vercel Preview
        uses: amondnet/vercel-action@v25
        id: vercel-deploy
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          github-comment: true
      
      - name: Comment Preview URL
        uses: actions/github-script@v6
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: `🚀 Preview deployment ready!\n\n📝 Preview URL: ${{ steps.vercel-deploy.outputs.preview-url }}`
            })
```

## Vercel Configuration

### vercel.json

```json
{
  "version": 2,
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "framework": "vite",
  "regions": ["iad1"],
  "installCommand": "npm ci",
  "devCommand": "npm run dev",
  "env": {
    "VITE_SUPABASE_URL": "@supabase-url",
    "VITE_SUPABASE_ANON_KEY": "@supabase-anon-key"
  },
  "build": {
    "env": {
      "VITE_SUPABASE_URL": "@supabase-url",
      "VITE_SUPABASE_ANON_KEY": "@supabase-anon-key"
    }
  },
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
        },
        {
          "key": "Permissions-Policy",
          "value": "camera=(), microphone=(), geolocation=()"
        }
      ]
    },
    {
      "source": "/assets/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=31536000, immutable"
        }
      ]
    }
  ],
  "redirects": [
    {
      "source": "/login",
      "destination": "/auth/login",
      "permanent": false
    },
    {
      "source": "/register",
      "destination": "/auth/register",
      "permanent": false
    }
  ],
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

### Vercel Deployment Steps

```bash
# 1. Install Vercel CLI (optional, for manual deploys)
npm install -g vercel

# 2. Login to Vercel
vercel login

# 3. Link project
vercel link

# 4. Add environment variables in Vercel dashboard
# Settings > Environment Variables
# - VITE_SUPABASE_URL
# - VITE_SUPABASE_ANON_KEY

# 5. Deploy manually (if needed)
vercel --prod
```

## Supabase Deployment

### Database Migrations

```bash
# Install Supabase CLI
npm install -g supabase

# Login to Supabase
supabase login

# Link to your project
supabase link --project-ref your-project-ref

# Create a migration
supabase migration new create_agents_table

# Edit the migration file in supabase/migrations/
# Then apply migrations
supabase db push

# Or use Supabase dashboard for initial setup
```

### Supabase CI/CD Integration

```yaml
# .github/workflows/supabase.yml
name: Supabase Migrations

on:
  push:
    branches: [main]
    paths:
      - 'supabase/migrations/**'

jobs:
  migrate:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Supabase CLI
        uses: supabase/setup-cli@v1
      
      - name: Run migrations
        env:
          SUPABASE_ACCESS_TOKEN: ${{ secrets.SUPABASE_ACCESS_TOKEN }}
          SUPABASE_DB_PASSWORD: ${{ secrets.SUPABASE_DB_PASSWORD }}
        run: |
          supabase link --project-ref ${{ secrets.SUPABASE_PROJECT_REF }}
          supabase db push
```

## Monitoring & Alerts

### Vercel Analytics

```typescript
// src/lib/analytics/vercel.ts
import { inject } from '@vercel/analytics';

if (import.meta.env.PROD) {
  inject();
}
```

### Error Tracking with Sentry

```typescript
// src/lib/monitoring/sentry.ts
import * as Sentry from '@sentry/react';
import { BrowserTracing } from '@sentry/tracing';
import { config } from '@/lib/constants/config';

if (config.sentry.enabled && config.sentry.dsn) {
  Sentry.init({
    dsn: config.sentry.dsn,
    integrations: [new BrowserTracing()],
    tracesSampleRate: 0.1,
    environment: config.app.environment,
    beforeSend(event) {
      // Don't send errors in development
      if (config.app.environment === 'development') {
        return null;
      }
      return event;
    }
  });
}

// Usage in error boundary
export const logError = (error: Error, errorInfo?: any) => {
  if (config.sentry.enabled) {
    Sentry.captureException(error, { extra: errorInfo });
  } else {
    console.error('Error:', error, errorInfo);
  }
};
```

### Health Check Endpoint

```typescript
// src/pages/api/health.ts (if using serverless functions)
export default function handler(req, res) {
  res.status(200).json({
    status: 'healthy',
    timestamp: new Date().toISOString(),
    version: process.env.npm_package_version
  });
}
```

## Rollback Strategy

### Vercel Rollback

```bash
# Via Vercel CLI
vercel rollback

# Or via Vercel Dashboard
# Deployments > Previous Deployment > Promote to Production
```

### Database Rollback

```bash
# Rollback last migration
supabase db reset

# Create rollback migration
supabase migration new rollback_agents_table

# Manually write the rollback SQL
DROP TABLE IF EXISTS public.agents CASCADE;
```

## Deployment Checklist

### Pre-Deployment

- [ ] All tests passing locally
- [ ] Code reviewed and approved
- [ ] Environment variables configured
- [ ] Database migrations ready
- [ ] Documentation updated
- [ ] Change log updated

### Deployment

- [ ] Create release branch
- [ ] Merge to main
- [ ] Monitor CI/CD pipeline
- [ ] Verify deployment success
- [ ] Check error logs
- [ ] Test critical paths

### Post-Deployment

- [ ] Verify application is accessible
- [ ] Test key user flows
- [ ] Monitor error rates
- [ ] Check performance metrics
- [ ] Update status page (if any)
- [ ] Notify team of deployment

## Performance Optimization

### Build Optimization

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { visualizer } from 'rollup-plugin-visualizer';

export default defineConfig({
  plugins: [
    react(),
    visualizer({
      open: true,
      gzipSize: true,
      brotliSize: true
    })
  ],
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          'vendor-react': ['react', 'react-dom', 'react-router-dom'],
          'vendor-ui': ['@radix-ui/react-dialog', '@radix-ui/react-dropdown-menu'],
          'vendor-query': ['@tanstack/react-query'],
          'vendor-supabase': ['@supabase/supabase-js']
        }
      }
    },
    chunkSizeWarningLimit: 1000,
    sourcemap: true
  }
});
```

### Image Optimization

```typescript
// Use Vercel's image optimization
import Image from 'next/image'; // if using Next.js
// Or implement lazy loading with intersection observer

const optimizeImage = (url: string, width: number) => {
  return `${url}?w=${width}&q=75`;
};
```

## Cost Monitoring

### Monthly Budget Tracker

```yaml
Infrastructure Costs:
  Supabase: $0-25/month
  Vercel: $0-20/month
  Domain: $10/year
  Sentry: $0-29/month
  
Total: $0-75/month (starting at $0)

Triggers for Upgrade:
  - Supabase: 500MB database limit reached
  - Vercel: 100GB bandwidth exceeded
  - Sentry: 5k errors/month exceeded
```

### Cost Alerts

```bash
# Set up billing alerts in each platform:
# 1. Supabase: Settings > Billing > Set spending limit
# 2. Vercel: Settings > Billing > Usage alerts
# 3. Sentry: Settings > Billing > Spending cap
```

## Disaster Recovery

### Backup Strategy

```yaml
Database:
  Automatic: Supabase daily backups (7 days)
  Manual: Weekly pg_dump exports to S3
  
Code:
  Repository: GitHub (primary)
  Mirrors: GitLab (secondary)
  
Environment Variables:
  Storage: 1Password / HashiCorp Vault
  Backups: Encrypted local copies
```

### Recovery Procedures

```bash
# 1. Database Recovery
# Download backup from Supabase dashboard
# Restore using:
psql -h db.project.supabase.co -U postgres -d postgres < backup.sql

# 2. Code Recovery
git clone https://github.com/org/repo.git
npm install
npm run build

# 3. Redeploy
vercel --prod
```

---

**Document Version**: 1.0  
**Last Updated**: 2025-11-01  
**Owner**: Development Team
