# Quick Start

Get your first authenticated application running in minutes with Notoofly Auth.

## Option 1: Quick Start with Starter Repository (Recommended)

The fastest way to get started is using the pre-configured starter repository.

### Step 1: Clone and Start

```bash
# Clone the starter repository
git clone https://github.com/notoofly/auth-starter.git my-auth-app
cd my-auth-app

# Start all services with Docker Compose
docker-compose up -d

# Your auth server is now running!
# Auth API: http://localhost:3000
# Admin Panel: http://localhost:3001
```

### Step 2: Test Authentication

```bash
# Test the auth server
curl http://localhost:3000/health

# Register a new user
curl -X POST http://localhost:3000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123"
  }'

# Sign in
curl -X POST http://localhost:3000/api/auth/signin \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123"
  }'
```

### Step 3: Connect Your Application

Now you can connect your client application to the running auth server:

```typescript
// In your client application
import { NotooflyAuthClient } from '@notoofly/auth-client';

const authClient = new NotooflyAuthClient({
  authApiUrl: 'http://localhost:3000',
  language: 'en',
});

// Sign in
const response = await authClient.signIn({
  email: 'test@example.com',
  password: 'password123'
});
```

## Option 2: Manual Setup

For more control, set up individual packages in your existing project.

### Prerequisites

- Node.js 18+ 
- TypeScript knowledge
- Basic understanding of JWT

### Step 1: Installation

Install packages you need for your stack:

::: code-group

```bash [Server]
npm install @notoofly/auth-server
```

```bash [Client]
npm install @notoofly/auth-client
```

```bash [Both]
npm install @notoofly/auth-server @notoofly/auth-client
```

:::

### Step 2: Server Setup

Create a simple server with authentication:

```typescript
// server.ts
import express from 'express';
import { createAuthMiddleware, createRoleGuard } from '@notoofly/auth-server/express';

const app = express();

// Configure auth middleware
const authMiddleware = createAuthMiddleware({
  jwksUri: 'http://localhost:3000/.well-known/jwks.json',
  issuer: 'http://localhost:3000',
  audience: 'your-api',
});

// Apply authentication
app.use('/api', authMiddleware);

// Protected route
app.get('/api/user', (req, res) => {
  res.json({ user: req.auth?.user });
});

// Admin-only route
app.get('/api/admin', createRoleGuard('admin'), (req, res) => {
  res.json({ message: 'Admin access granted' });
});

app.listen(3001, () => console.log('Server running on port 3001'));
```

### Step 3: Client Setup

Create a React component with authentication:

```tsx
// App.tsx
import { AuthGuard, useGuard } from '@notoofly/auth-client/react';
import { NotooflyAuthClient } from '@notoofly/auth-client';

const authClient = new NotooflyAuthClient({
  authApiUrl: 'http://localhost:3000',
  language: 'en',
});

function UserProfile() {
  const { user, isLoading } = useGuard();

  if (isLoading) return <div>Loading...</div>;
  if (!user) return <div>Please sign in</div>;

  return <div>Welcome, {user.email}!</div>;
}

function AdminPanel() {
  const { user, isLoading } = useGuard({ roles: ['admin'] });

  if (isLoading) return <div>Loading...</div>;
  if (!user) return <div>Access denied</div>;

  return <div>Admin Dashboard</div>;
}

export default function App() {
  return (
    <AuthGuard client={authClient}>
      <UserProfile />
      <AdminPanel />
    </AuthGuard>
  );
}
```

### Step 4: Test Your Setup

1. **Start your server**:
   ```bash
   npm run dev
   ```

2. **Test protected endpoints**:
   ```bash
   # Without token (should fail)
   curl http://localhost:3001/api/user
   
   # With valid JWT token
   curl -H "Authorization: Bearer YOUR_JWT_TOKEN" http://localhost:3001/api/user
   ```

3. **Test client authentication**:
   - Open your React app
   - Sign in to get a JWT token
   - Access protected components

## Development Workflow

### Using Starter Repository

```bash
# 1. Clone and start
git clone https://github.com/notoofly/auth-starter.git my-app
cd my-app

# 2. Configure environment
cp .env.example .env
# Edit .env with your settings

# 3. Start development environment
docker-compose up -d

# 4. Start your client application
cd ../your-client-app
npm install
npm run dev
```

### Manual Development

```bash
# 1. Set up auth server
git clone https://github.com/notoofly/auth.git
cd auth
npm install
npm run dev

# 2. In another terminal, set up your client
cd ../your-app
npm install @notoofly/auth-client
npm run dev
```

## Next Steps

- **[Configuration](./configuration.md)** - Learn about advanced configuration options
- **[Server Implementation](./server/)** - Explore server-side features
- **[Client Implementation](./client/)** - Learn about client-side components
- **[Examples](../examples/)** - View complete implementation examples

## Need Help?

- 📖 [Documentation](../)
- 🐛 [Report Issues](https://github.com/notoofly/auth/issues)
- 💬 [Discussions](https://github.com/notoofly/auth/discussions)
- 🚀 [Starter Repository](https://github.com/notoofly/auth-starter)

## Quick Reference

### Starter Repository URLs

| Service | URL | Description |
|---------|-----|-------------|
| Auth API | http://localhost:3000 | Authentication endpoints |
| Admin Panel | http://localhost:3001 | User management interface |
| API Docs | http://localhost:3000/docs | OpenAPI documentation |
| Database | localhost:5432 | PostgreSQL database |
| Redis | localhost:6379 | Caching and sessions |

### Common Commands

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f auth

# Stop all services
docker-compose down

# Rebuild services
docker-compose up -d --build

# Access auth server container
docker-compose exec auth bash

# Access database
docker-compose exec db psql -U postgres -d auth_db
