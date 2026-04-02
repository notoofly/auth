# Notoofly Auth

A comprehensive authentication ecosystem for modern web applications, providing secure JWT verification, authorization guards, and seamless integration with popular frameworks.

## 🚀 Features

- **JWT Verification**: Secure token validation with JWKS caching and race-safe fetching
- **Multi-Framework Support**: Native adapters for Express, Elysia, React, and Next.js
- **Authorization Guards**: Role-based and permission-based access control
- **Type Safety**: Full TypeScript support with strict typing
- **Performance Optimized**: In-memory caching with configurable TTL
- **Security Best Practices**: HTTP-only cookies, secure headers, and token rotation

## 📦 Packages

### @notoofly/auth-server

Server-side JWT verification and authorization middleware.

```bash
npm install @notoofly/auth-server
```

### @notoofly/auth-client

Client-side authentication with React and Next.js components.

```bash
npm install @notoofly/auth-client
```

## 🏗️ Architecture

```
notoofly-auth/
├── notoofly-auth-server/     # JWT verification & middleware
├── notoofly-auth-client/     # Client components & guards
├── notoofly-auth-docs/       # Documentation
└── openapi.yaml             # API specification
```

## 🚀 Quick Start

### Server Setup

```typescript
import { createAuthMiddleware, createRoleGuard } from '@notoofly/auth-server/express';
import express from 'express';

const app = express();

// Configure auth middleware
const authMiddleware = createAuthMiddleware({
  jwksUri: 'https://your-auth-server.com/.well-known/jwks.json',
  issuer: 'https://your-auth-server.com',
  audience: 'your-api',
});

// Apply auth middleware
app.use(authMiddleware);

// Protect routes with role guards
app.get('/admin', createRoleGuard('admin'), (req, res) => {
  res.json({ message: 'Admin area' });
});
```

### Client Setup (React)

```tsx
import { AuthGuard, useGuard } from '@notoofly/auth-client/react';
import { NotooflyAuthClient } from '@notoofly/auth-client';

const authClient = new NotooflyAuthClient({
  authApiUrl: 'https://your-api.com',
  language: 'en',
});

function AdminPanel() {
  const { user, isLoading } = useGuard({ roles: ['admin'] });

  if (isLoading) return <div>Loading...</div>;
  if (!user) return <div>Access denied</div>;

  return <div>Welcome, {user.email}!</div>;
}

function App() {
  return (
    <AuthGuard client={authClient} roles={['admin']}>
      <AdminPanel />
    </AuthGuard>
  );
}
```

## 📚 Documentation

- [Getting Started](./guide/getting-started.md)
- [Server Implementation](./guide/server/)
- [Client Implementation](./guide/client/)
- [Security Best Practices](./guide/security/)
- [API Reference](./api/)
- [Examples](./examples/)

## 🔧 Configuration

### Server Configuration

```typescript
const config = {
  jwksUri: 'https://auth.example.com/.well-known/jwks.json',
  issuer: 'https://auth.example.com',
  audience: 'my-api',
  cacheTtl: 300000, // 5 minutes
};
```

### Client Configuration

```typescript
const clientConfig = {
  authApiUrl: 'https://api.example.com',
  language: 'en',
  authApiHeaders: {
    'Content-Type': 'application/json',
  },
};
```

## 🛡️ Security Features

- **JWKS Caching**: Automatic caching with configurable TTL
- **Race-Safe Fetching**: Deduplicate concurrent JWKS requests
- **Token Validation**: Comprehensive JWT validation (iss, aud, exp, nbf)
- **Algorithm Support**: RS256 and ES256 algorithms
- **Secure Defaults**: HTTP-only cookies, secure headers

## 🎯 Use Cases

- **Microservices**: Secure service-to-service communication
- **Web Applications**: SPAs and SSR applications
- **API Gateway**: Centralized authentication for APIs
- **Multi-Tenant**: Role-based access control
- **Enterprise**: SSO integration and audit logging

## 🤝 Contributing

We welcome contributions! Please read our [Contributing Guide](./CONTRIBUTING.md) for details.

## 📄 License

Proprietary – Read Only. See [LICENSE](./LICENSE) for details.
