# To-Do List App - Implementation Guide

**Document Type**: Developer Guide  
**Audience**: Engineers and Technical Leads  
**Date**: April 2026  
**Status**: Ready for Phase 1 Development

---

## Part 1: Architecture & Design

### System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Layer                             │
│  (Next.js/React + TypeScript + Tailwind CSS)                │
│  - Pages: /dashboard, /tasks, /projects, /settings          │
│  - Components: TaskList, TaskForm, ProjectSelector          │
│  - Hooks: useAuth, useTasks, useProjects                    │
└─────────────────────┬───────────────────────────────────────┘
                      │ HTTP/WebSocket
┌─────────────────────▼───────────────────────────────────────┐
│                     API Layer                                │
│  (Next.js API Routes or Fastify)                            │
│  - /api/auth/* (signup, login, logout)                      │
│  - /api/tasks/* (CRUD operations)                           │
│  - /api/projects/* (CRUD operations)                        │
│  - /api/sync/* (WebSocket events)                           │
└─────────────────────┬───────────────────────────────────────┘
                      │ SQL Queries / Cache Hits
┌─────────────────────▼───────────────────────────────────────┐
│               Business Logic Layer                           │
│  (Services/Repositories)                                     │
│  - TaskService: createTask, completeTask, deleteTask        │
│  - ProjectService: createProject, listProjects              │
│  - AuthService: signup, login, validateToken                │
│  - NotificationService: sendNotification, queueNotification │
└─────────────────────┬───────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────┐
│               Data Access Layer                              │
│  (Prisma ORM)                                                │
│  - Database abstractions for all entities                    │
│  - Type-safe queries                                         │
│  - Automatic migrations                                      │
└─────────────────────┬───────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────┐
│             Persistence Layer                                │
│  (PostgreSQL Database)                                       │
│  - Users, Projects, Tasks tables                            │
│  - Proper indexing for performance                           │
│  - Backup and recovery procedures                            │
└─────────────────────────────────────────────────────────────┘
```

### Database Schema (Phase 1)

```sql
-- Users Table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  full_name VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  preferences JSONB DEFAULT '{"notifications": true, "theme": "light"}'::jsonb
);

CREATE INDEX idx_users_email ON users(email);

-- Projects Table
CREATE TABLE projects (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  color VARCHAR(7) DEFAULT '#3B82F6',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_projects_user_id ON projects(user_id);

-- Tasks Table
CREATE TABLE tasks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  project_id UUID REFERENCES projects(id) ON DELETE SET NULL,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  completed_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_tasks_user_id ON tasks(user_id);
CREATE INDEX idx_tasks_project_id ON tasks(project_id);
CREATE INDEX idx_tasks_completed_at ON tasks(completed_at);
```

### Data Flow

**Task Creation Flow:**
```
User Input → React Component
  → useTasksStore (optimistic update)
  → POST /api/tasks
    → TaskService.createTask()
    → Database INSERT
    → Return task with ID
  → Store update with server response
  → UI reflects change
```

**Task Completion Flow:**
```
User clicks checkbox
  → React Component updates state (optimistic)
  → PATCH /api/tasks/:id/complete
    → TaskService.completeTask()
    → Database UPDATE (completed_at = now)
    → Trigger notification service (Phase 2)
    → Return updated task
  → UI shows strikethrough + animation
```

---

## Part 2: Frontend Development

### Project Structure

```
app/
├── public/
│   ├── favicon.ico
│   └── logo.png
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   │   ├── login/
│   │   │   │   └── page.tsx
│   │   │   └── signup/
│   │   │       └── page.tsx
│   │   ├── dashboard/
│   │   │   └── page.tsx
│   │   ├── layout.tsx
│   │   └── page.tsx (landing)
│   ├── components/
│   │   ├── TaskList.tsx
│   │   ├── TaskItem.tsx
│   │   ├── TaskForm.tsx
│   │   ├── ProjectSelector.tsx
│   │   ├── Header.tsx
│   │   └── Sidebar.tsx
│   ├── hooks/
│   │   ├── useAuth.ts
│   │   ├── useTasks.ts
│   │   └── useProjects.ts
│   ├── store/
│   │   ├── authStore.ts (Zustand)
│   │   ├── tasksStore.ts (TanStack Query)
│   │   └── projectsStore.ts
│   ├── lib/
│   │   ├── api.ts (API client)
│   │   ├── auth.ts (NextAuth config)
│   │   └── utils.ts
│   └── styles/
│       └── globals.css
├── .env.local
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

### Key Frontend Patterns

**Authentication Hook (useAuth.ts):**
```typescript
export function useAuth() {
  const router = useRouter();
  const [session, setSession] = useState(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    // Check session on mount
    fetch('/api/auth/session').then(res => {
      if (!res.ok) router.push('/login');
      return res.json();
    }).then(data => {
      setSession(data);
      setIsLoading(false);
    });
  }, [router]);

  return { session, isLoading };
}
```

**Tasks Query Hook (useTasks.ts):**
```typescript
import { useQuery } from '@tanstack/react-query';

export function useTasks() {
  return useQuery({
    queryKey: ['tasks'],
    queryFn: async () => {
      const res = await fetch('/api/tasks');
      return res.json();
    },
    refetchInterval: 30000, // Poll every 30s (Phase 1)
  });
}
```

**Task Form Component:**
```typescript
export function TaskForm({ onSubmit }: { onSubmit: (title: string) => void }) {
  const [title, setTitle] = useState('');
  
  const handleSubmit = (e: FormEvent) => {
    e.preventDefault();
    if (title.trim()) {
      onSubmit(title);
      setTitle('');
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        value={title}
        onChange={(e) => setTitle(e.target.value)}
        placeholder="Add a task..."
        autoFocus
        className="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
      />
    </form>
  );
}
```

### UI/UX Implementation Checklist

**Phase 1 Components:**
- [ ] Login page (email/password form)
- [ ] Signup page (email/password/confirmation)
- [ ] Dashboard layout (header + sidebar + main)
- [ ] Task list view (all tasks)
- [ ] Task item component (title + checkbox + delete)
- [ ] Task form component (input field)
- [ ] Empty state view (when no tasks)
- [ ] Loading states (spinners, skeletons)
- [ ] Error states (toast notifications)
- [ ] Navigation (logout button)

**Styling with Tailwind:**
- Use consistent color palette (blue primary, red danger, gray neutral)
- Spacing system: 4px, 8px, 12px, 16px, 24px, 32px
- Typography: 3 sizes (sm: 14px, base: 16px, lg: 18px)
- Shadows for depth: shadow-sm, shadow-md, shadow-lg
- Dark mode via tailwind's dark mode classes (Phase 3)

---

## Part 3: Backend Development

### Node.js + Express/Fastify Setup

**Project Structure:**
```
backend/
├── src/
│   ├── index.ts (server entry point)
│   ├── middleware/
│   │   ├── auth.ts (authentication middleware)
│   │   └── errorHandler.ts
│   ├── routes/
│   │   ├── auth.routes.ts
│   │   ├── tasks.routes.ts
│   │   └── projects.routes.ts
│   ├── services/
│   │   ├── TaskService.ts
│   │   ├── AuthService.ts
│   │   └── ProjectService.ts
│   ├── models/ (Prisma schema)
│   └── utils/
│       ├── jwt.ts
│       └── validators.ts
├── .env
├── docker-compose.yml (PostgreSQL)
└── package.json
```

**Express Server Setup:**
```typescript
import express from 'express';
import cors from 'cors';
import { PrismaClient } from '@prisma/client';
import { authMiddleware } from './middleware/auth';
import authRoutes from './routes/auth.routes';
import tasksRoutes from './routes/tasks.routes';

const app = express();
const prisma = new PrismaClient();

app.use(cors());
app.use(express.json());

// Public routes
app.use('/api/auth', authRoutes);

// Protected routes
app.use('/api/tasks', authMiddleware, tasksRoutes);
app.use('/api/projects', authMiddleware);

app.listen(3001, () => console.log('Server running on port 3001'));
```

**Authentication Middleware:**
```typescript
export async function authMiddleware(req, res, next) {
  const token = req.headers.authorization?.split(' ')[1];
  
  if (!token) {
    return res.status(401).json({ error: 'No token provided' });
  }

  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.userId = decoded.userId;
    next();
  } catch (error) {
    return res.status(401).json({ error: 'Invalid token' });
  }
}
```

**Task Service (Business Logic):**
```typescript
export class TaskService {
  async createTask(userId: string, title: string, projectId?: string) {
    const task = await prisma.task.create({
      data: {
        userId,
        title,
        projectId,
      },
    });
    return task;
  }

  async getTasks(userId: string) {
    return await prisma.task.findMany({
      where: { userId, completedAt: null },
      orderBy: { createdAt: 'desc' },
    });
  }

  async completeTask(userId: string, taskId: string) {
    return await prisma.task.update({
      where: { id: taskId, userId }, // Verify ownership
      data: { completedAt: new Date() },
    });
  }

  async deleteTask(userId: string, taskId: string) {
    return await prisma.task.delete({
      where: { id: taskId, userId }, // Verify ownership
    });
  }
}
```

**API Route Handler:**
```typescript
import { Router } from 'express';
import { TaskService } from '../services/TaskService';

const router = Router();
const taskService = new TaskService();

router.post('/', async (req, res) => {
  try {
    const { title, projectId } = req.body;
    const task = await taskService.createTask(req.userId, title, projectId);
    res.json(task);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

router.get('/', async (req, res) => {
  try {
    const tasks = await taskService.getTasks(req.userId);
    res.json(tasks);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

router.patch('/:id/complete', async (req, res) => {
  try {
    const task = await taskService.completeTask(req.userId, req.params.id);
    res.json(task);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

export default router;
```

### API Specification

**Authentication Endpoints:**
```
POST /api/auth/signup
  Request: { email: string, password: string, name?: string }
  Response: { userId: string, token: string, user: User }
  Status: 201 Created or 400 Bad Request

POST /api/auth/login
  Request: { email: string, password: string }
  Response: { userId: string, token: string, user: User }
  Status: 200 OK or 401 Unauthorized

GET /api/auth/session
  Request: Authorization: Bearer <token>
  Response: { user: User } or {}
  Status: 200 OK

POST /api/auth/logout
  Request: Authorization: Bearer <token>
  Response: { success: true }
  Status: 200 OK
```

**Task Endpoints:**
```
GET /api/tasks
  Response: Task[]
  Status: 200 OK

POST /api/tasks
  Request: { title: string, projectId?: string }
  Response: Task (with id, createdAt, etc.)
  Status: 201 Created

GET /api/tasks/:id
  Response: Task
  Status: 200 OK or 404 Not Found

PATCH /api/tasks/:id
  Request: { title?: string, projectId?: string }
  Response: Task
  Status: 200 OK

PATCH /api/tasks/:id/complete
  Response: Task (with completedAt set)
  Status: 200 OK

DELETE /api/tasks/:id
  Response: { success: true }
  Status: 204 No Content
```

---

## Part 4: Database & DevOps

### PostgreSQL Setup

**Local Development:**
```bash
# Docker compose for PostgreSQL
version: '3.8'
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_USER: todo_user
      POSTGRES_PASSWORD: todo_password
      POSTGRES_DB: todo_db
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

**Connection String:**
```
DATABASE_URL=postgresql://todo_user:todo_password@localhost:5432/todo_db
```

**Migrations with Prisma:**
```bash
# Generate migration
npx prisma migrate dev --name add_tasks_table

# Apply migration to database
npx prisma migrate deploy

# Seed database (optional)
npx prisma db seed
```

### Deployment

**Frontend (Vercel):**
1. Push code to GitHub
2. Connect repo to Vercel
3. Set environment variables (`NEXT_PUBLIC_API_URL=https://api.example.com`)
4. Automatic deployments on push to main

**Backend (Render or Railway):**
1. Push code to GitHub
2. Create new service on Render/Railway
3. Set environment variables (DATABASE_URL, JWT_SECRET)
4. Configure PostgreSQL instance
5. Deploy from GitHub

**Database (Managed PostgreSQL):**
- Use Render's managed PostgreSQL or AWS RDS
- Enable automated backups
- Set up monitoring and alerts
- Connection pooling with PgBouncer

### Environment Variables

**Frontend (.env.local):**
```
NEXT_PUBLIC_API_URL=http://localhost:3001 # Dev
# or
NEXT_PUBLIC_API_URL=https://api-prod.example.com # Prod
```

**Backend (.env):**
```
NODE_ENV=development
PORT=3001
DATABASE_URL=postgresql://user:password@localhost:5432/todo_db
JWT_SECRET=your-secret-key-min-32-chars-long
CORS_ORIGIN=http://localhost:3000
```

### CI/CD Pipeline (GitHub Actions)

**Workflow File (.github/workflows/deploy.yml):**
```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  test-and-deploy:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
      
      - run: npm install
      - run: npm run lint
      - run: npm run test
      
      - name: Deploy to Vercel (Frontend)
        run: npx vercel --prod
        env:
          VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}
      
      - name: Deploy to Render (Backend)
        run: curl -X POST ${{ secrets.RENDER_DEPLOY_HOOK }}
```

---

## Part 5: Testing & Quality

### Testing Strategy

**Unit Tests (Services):**
```typescript
import { TaskService } from '../services/TaskService';
import { prismaMock } from '../__mocks__/prisma';

describe('TaskService', () => {
  it('should create a task with title', async () => {
    const service = new TaskService();
    const result = await service.createTask('user-1', 'Buy milk');
    
    expect(result.title).toBe('Buy milk');
    expect(result.userId).toBe('user-1');
  });

  it('should mark task as complete', async () => {
    const service = new TaskService();
    const result = await service.completeTask('user-1', 'task-1');
    
    expect(result.completedAt).toBeDefined();
  });
});
```

**Integration Tests (API):**
```typescript
import request from 'supertest';
import app from '../index';

describe('Task API', () => {
  it('POST /api/tasks should create task', async () => {
    const res = await request(app)
      .post('/api/tasks')
      .set('Authorization', `Bearer ${token}`)
      .send({ title: 'Buy milk' });
    
    expect(res.status).toBe(201);
    expect(res.body.title).toBe('Buy milk');
  });
});
```

**E2E Tests (Playwright):**
```typescript
import { test, expect } from '@playwright/test';

test('user can create and complete task', async ({ page }) => {
  // Sign up
  await page.goto('http://localhost:3000/signup');
  await page.fill('input[name="email"]', 'test@example.com');
  await page.fill('input[name="password"]', 'password123');
  await page.click('button[type="submit"]');
  
  // Create task
  await page.fill('input[placeholder="Add a task..."]', 'Buy milk');
  await page.press('input[placeholder="Add a task..."]', 'Enter');
  
  // Verify task appears
  await expect(page.locator('text=Buy milk')).toBeVisible();
  
  // Complete task
  await page.click('[data-testid="task-checkbox"]');
  
  // Verify strikethrough
  await expect(page.locator('text=Buy milk')).toHaveClass(/line-through/);
});
```

### Code Quality

**ESLint Configuration:**
```json
{
  "extends": ["next/core-web-vitals", "prettier"],
  "rules": {
    "react/react-in-jsx-scope": "off",
    "@typescript-eslint/no-unused-vars": "warn"
  }
}
```

**Prettier Configuration:**
```json
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "es5",
  "printWidth": 80
}
```

**Test Coverage Goal:**
- Services: >80% coverage
- API routes: >70% coverage
- Components: >60% coverage
- Integration: Critical paths covered

---

## Part 6: Performance & Monitoring

### Performance Targets

| Metric | Target | Tool |
|--------|--------|------|
| First Contentful Paint (FCP) | <1.5s | Google Lighthouse |
| Largest Contentful Paint (LCP) | <2.5s | Google Lighthouse |
| Cumulative Layout Shift (CLS) | <0.1 | Google Lighthouse |
| API Response Time | <200ms | Server logs |
| Database Query Time | <100ms | Query logs |
| Task List Load (500 tasks) | <1s | E2E tests |

### Monitoring & Logging

**Error Tracking (Sentry):**
```typescript
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  tracesSampleRate: 0.1,
  environment: process.env.NODE_ENV,
});
```

**Analytics (PostHog):**
```typescript
import posthog from 'posthog-js';

posthog.init(process.env.NEXT_PUBLIC_POSTHOG_KEY, {
  api_host: 'https://app.posthog.com',
});

// Track events
posthog.capture('task_created', { project_id: projectId });
posthog.capture('task_completed');
```

**Database Monitoring:**
```sql
-- Track slow queries
CREATE EXTENSION pg_stat_statements;

SELECT query, mean_time
FROM pg_stat_statements
WHERE mean_time > 100
ORDER BY mean_time DESC;
```

---

## Part 7: Deployment Checklist

### Pre-Production Checklist

Frontend:
- [ ] All TypeScript types are correct
- [ ] ESLint passes without warnings
- [ ] No console.log statements
- [ ] All environment variables set correctly
- [ ] Responsive design tested on mobile
- [ ] Lighthouse score >80 for Performance

Backend:
- [ ] All TypeScript types are correct
- [ ] ESLint passes without warnings
- [ ] All API endpoints tested
- [ ] Database migrations tested
- [ ] Error handling comprehensive
- [ ] Security headers set (CORS, CSP, etc.)

DevOps:
- [ ] Database backups automated
- [ ] CI/CD pipeline working
- [ ] Environment variables secured (not in code)
- [ ] HTTPS enabled
- [ ] Rate limiting configured
- [ ] Monitoring alerts set up

### Production Deployment

1. **Code Review**: Full team review of all changes
2. **Testing**: All tests passing (unit, integration, E2E)
3. **Database Backup**: Create backup before deployment
4. **Stage Deployment**: Deploy to staging environment
5. **Smoke Tests**: Run critical path tests on staging
6. **Production Deployment**: Deploy to production during low traffic
7. **Monitoring**: Watch error rates and performance metrics
8. **Rollback Plan**: Be ready to rollback if critical issues

### Post-Deployment

- [ ] Check error tracking (Sentry) for new errors
- [ ] Monitor database performance
- [ ] Verify API response times
- [ ] Check user feedback channels (Twitter, email, in-app)
- [ ] Review analytics for usage patterns
- [ ] Prepare release notes for users

---

## Part 8: Development Workflow

### Git Branching Strategy

```
main (production)
  ├── feature/user-signup (→ PR → Code Review → Merge)
  ├── feature/task-crud
  ├── bugfix/auth-error
  └── develop (staging)
      ├── [merges from main PRs]
      └── Deployed to staging before main
```

### Definition of Done

A feature is "done" when:
- [ ] Code is written and peer-reviewed
- [ ] All tests pass (unit, integration, E2E)
- [ ] Code quality checks pass (lint, type checking)
- [ ] Performance is verified (no regressions)
- [ ] Security is reviewed (no vulnerabilities)
- [ ] Documentation is updated
- [ ] Deployed to staging and tested
- [ ] Product owner has signed off
- [ ] Ready to merge to main

### Daily Developer Workflow

**Morning (30 min):**
1. Pull latest from develop
2. Review overnight changes
3. Check Slack for blockers
4. Plan day's work

**During Day (8 hours):**
1. Implement feature/fix
2. Write tests as you go
3. Run local linting/tests
4. Push to feature branch
5. Create pull request with description
6. Request code review
7. Address feedback
8. Merge after approval

**End of Day (15 min):**
1. Commit any WIP with clear message
2. Push to branch
3. Update task tracker
4. Share progress in standup

---

## Part 9: Troubleshooting & FAQ

### Common Issues

**Issue: TypeScript compilation errors**
```bash
# Clean node_modules and reinstall
rm -rf node_modules
npm install
npm run build
```

**Issue: Database connection refused**
```bash
# Check PostgreSQL is running
docker-compose up -d

# Verify connection string
echo $DATABASE_URL

# Reset database
npx prisma db push --skip-generate
```

**Issue: CORS errors in browser**
```bash
# Frontend and backend must be on same domain or CORS configured
# Backend: Enable CORS for frontend URL
app.use(cors({ origin: process.env.CORS_ORIGIN }));

# Frontend: Set correct API URL
NEXT_PUBLIC_API_URL=https://api.example.com
```

**Issue: Tests failing locally**
```bash
# Clear test cache
npm test -- --clearCache

# Run single test file
npm test -- src/services/TaskService.test.ts

# Run with debugging
node --inspect-brk node_modules/.bin/jest --runInBand
```

### FAQ

**Q: How do I debug the backend?**
A: Use Chrome DevTools with `node --inspect index.ts` and visit chrome://inspect

**Q: How do I test API endpoints?**
A: Use Postman, Insomnia, or curl for manual testing. Use Playwright for E2E.

**Q: How do I optimize database queries?**
A: Use EXPLAIN ANALYZE to see query plans. Add indexes on frequently queried columns.

**Q: How do I handle database migrations?**
A: Use Prisma migrations. Never modify migrations after they're deployed.

**Q: What's the rollback procedure?**
A: If critical bug: Revert commit, test locally, redeploy. Always have database backup.

---

## Quick Start Commands

```bash
# Setup frontend
cd frontend
npm install
npm run dev  # localhost:3000

# Setup backend
cd backend
npm install
docker-compose up  # PostgreSQL
npm run dev  # localhost:3001

# Database
npx prisma studio  # Visual database editor
npx prisma db push  # Apply schema changes
npx prisma db seed  # Add sample data

# Testing
npm test  # Run all tests
npm run test:watch  # Watch mode
npm run test:coverage  # Coverage report

# Deployment
npm run build  # Compile production code
npm start  # Start production server

# Linting
npm run lint  # Check code
npm run lint:fix  # Auto-fix issues
```

---

**This guide will be updated as implementation progresses. For questions, refer to the main ROADMAP.md or discuss in the team Slack channel.**
