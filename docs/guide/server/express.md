# Express Middleware

Complete Express integration with authentication middleware and authorization guards.

## Installation

```bash
npm install @notoofly/auth-server express
npm install -D @types/express
```

## Auth Middleware

The authentication middleware verifies JWT tokens and attaches user information to the request.

### Basic Usage

```typescript
import express from 'express';
import { createAuthMiddleware } from '@notoofly/auth-server/express';

const app = express();

const authMiddleware = createAuthMiddleware({
  jwksUri: 'https://auth.example.com/.well-known/jwks.json',
  issuer: 'https://auth.example.com',
  audience: 'my-api',
});

// Apply to all routes
app.use(authMiddleware);

// User is available in req.auth
app.get('/api/user', (req, res) => {
  res.json({ user: req.auth?.user });
});
```

### Configuration Options

```typescript
interface ExpressAuthOptions extends JwtVerificationConfig {
  readonly extractFrom?: 'header' | 'cookie' | 'both';
  readonly cookieName?: string;
}
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `jwksUri` | `string` | - | JWKS endpoint URL |
| `issuer` | `string` | - | Expected token issuer |
| `audience` | `string` | - | Expected token audience |
| `cacheTtl` | `number` | `300000` | Cache TTL in milliseconds |
| `extractFrom` | `string` | `'header'` | Token extraction method |
| `cookieName` | `string` | `'access_token'` | Cookie name for extraction |

### Token Extraction

#### Header Extraction (Default)

```typescript
// Authorization: Bearer <token>
const authMiddleware = createAuthMiddleware({
  jwksUri: 'https://auth.example.com/.well-known/jwks.json',
  issuer: 'https://auth.example.com',
  audience: 'my-api',
  extractFrom: 'header',
});
```

#### Cookie Extraction

```typescript
// access_token=<token>
const authMiddleware = createAuthMiddleware({
  jwksUri: 'https://auth.example.com/.well-known/jwks.json',
  issuer: 'https://auth.example.com',
  audience: 'my-api',
  extractFrom: 'cookie',
  cookieName: 'access_token',
});
```

#### Both Header and Cookie

```typescript
// Tries header first, then cookie
const authMiddleware = createAuthMiddleware({
  jwksUri: 'https://auth.example.com/.well-known/jwks.json',
  issuer: 'https://auth.example.com',
  audience: 'my-api',
  extractFrom: 'both',
});
```

## Request Interface

The middleware extends the Express request with authentication context:

```typescript
interface AuthenticatedRequest extends Request {
  auth?: AuthContext;
}

interface AuthContext {
  readonly user: AuthUser;
  readonly token: string;
}
```

### Usage in Routes

```typescript
app.get('/api/profile', (req: AuthenticatedRequest, res) => {
  const { user, token } = req.auth || {};
  
  if (!user) {
    return res.status(401).json({ error: 'Authentication required' });
  }
  
  res.json({
    user: {
      id: user.sub,
      email: user.email,
      roles: user.roles,
    },
    tokenPreview: token.substring(0, 20) + '...',
  });
});
```

## Authorization Guards

Create role-based and permission-based route protection.

### Role Guard

```typescript
import { createRoleGuard } from '@notoofly/auth-server/express';

// Single role
const adminGuard = createRoleGuard('admin');
app.get('/api/admin', adminGuard, (req, res) => {
  res.json({ message: 'Admin access granted' });
});

// Multiple roles (custom guard)
import { createGuard } from '@notoofly/auth-server/express';
const multiRoleGuard = createGuard({ roles: ['admin', 'moderator'] });
app.get('/api/moderation', multiRoleGuard, (req, res) => {
  res.json({ message: 'Moderator access granted' });
});
```

### Permission Guard

```typescript
import { createPermissionGuard } from '@notoofly/auth-server/express';

// Single permission
const writeGuard = createPermissionGuard('content:write');
app.post('/api/content', writeGuard, (req, res) => {
  res.json({ message: 'Write access granted' });
});

// Multiple permissions
const multiPermissionGuard = createGuard({ 
  permissions: ['content:read', 'content:write'] 
});
app.get('/api/content/drafts', multiPermissionGuard, (req, res) => {
  res.json({ message: 'Content access granted' });
});
```

### Combined Guard

```typescript
import { createGuard } from '@notoofly/auth-server/express';

const adminContentGuard = createGuard({
  roles: ['admin', 'editor'],
  permissions: ['content:manage']
});

app.put('/api/content/:id', adminContentGuard, (req, res) => {
  res.json({ message: 'Content management access granted' });
});
```

## Error Handling

The middleware provides standardized error responses:

### Authentication Errors

```typescript
// Missing token
{
  "success": false,
  "error": {
    "code": "AUTH.TOKEN.MISSING",
    "message": "Authentication token is required"
  },
  "meta": {
    "requestId": "req-123",
    "timestamp": "2024-01-01T00:00:00Z"
  }
}

// Invalid token
{
  "success": false,
  "error": {
    "code": "AUTH.TOKEN.INVALID",
    "message": "JWT verification failed: Token expired"
  },
  "meta": {
    "requestId": "req-123",
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

### Authorization Errors

```typescript
// Role required
{
  "success": false,
  "error": {
    "code": "AUTH.ROLE.REQUIRED",
    "message": "Role 'admin' is required"
  },
  "meta": {
    "requestId": "req-123",
    "timestamp": "2024-01-01T00:00:00Z"
  }
}

// Permission required
{
  "success": false,
  "error": {
    "code": "AUTH.PERMISSION.REQUIRED",
    "message": "Permission 'content:write' is required"
  },
  "meta": {
    "requestId": "req-123",
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

## Complete Example

```typescript
import express from 'express';
import cors from 'cors';
import helmet from 'helmet';
import { 
  createAuthMiddleware, 
  createRoleGuard, 
  createPermissionGuard,
  createGuard 
} from '@notoofly/auth-server/express';

const app = express();

// Security middleware
app.use(helmet());
app.use(cors({
  origin: process.env.FRONTEND_URL,
  credentials: true,
}));

// Body parsing
app.use(express.json());

// Request ID middleware
app.use((req, res, next) => {
  req.headers['x-request-id'] = req.headers['x-request-id'] || 
    `req-${Date.now()}-${Math.random().toString(36).substr(2, 9)}`;
  next();
});

// Authentication middleware
const authMiddleware = createAuthMiddleware({
  jwksUri: process.env.AUTH_JWKS_URI!,
  issuer: process.env.AUTH_ISSUER!,
  audience: process.env.AUTH_AUDIENCE!,
  extractFrom: 'both',
  cookieName: 'access_token',
});

// Apply auth to API routes
app.use('/api', authMiddleware);

// Public routes
app.get('/health', (req, res) => {
  res.json({ 
    status: 'ok', 
    timestamp: new Date().toISOString(),
    version: '1.0.0'
  });
});

// User routes
app.get('/api/user/profile', (req, res) => {
  res.json({
    success: true,
    data: {
      user: req.auth?.user,
      permissions: req.auth?.user.permissions,
    },
  });
});

// Admin routes
const adminGuard = createRoleGuard('admin');
app.get('/api/admin/users', adminGuard, (req, res) => {
  // Admin logic here
  res.json({
    success: true,
    data: { users: [] },
  });
});

// Content management
const contentGuard = createGuard({
  roles: ['admin', 'editor'],
  permissions: ['content:manage']
});

app.get('/api/content', (req, res) => {
  // Public content
  res.json({ success: true, data: { content: [] } });
});

app.post('/api/content', createPermissionGuard('content:create'), (req, res) => {
  res.json({
    success: true,
    data: { id: 'new-id', ...req.body },
  });
});

app.put('/api/content/:id', contentGuard, (req, res) => {
  res.json({
    success: true,
    data: { id: req.params.id, ...req.body },
  });
});

// Error handling
app.use((err: any, req: express.Request, res: express.Response, next: express.NextFunction) => {
  console.error('Error:', err);
  
  // If response already sent, delegate to default error handler
  if (res.headersSent) {
    return next(err);
  }

  res.status(err.status || 500).json({
    success: false,
    error: {
      code: err.code || 'INTERNAL_ERROR',
      message: err.message || 'Internal server error',
    },
    meta: {
      timestamp: new Date().toISOString(),
      requestId: req.headers['x-request-id'],
    },
  });
});

// 404 handler
app.use('*', (req, res) => {
  res.status(404).json({
    success: false,
    error: {
      code: 'NOT_FOUND',
      message: 'Route not found',
    },
  });
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`🚀 Server running on port ${PORT}`);
});
```

## Testing

### Unit Testing

```typescript
import request from 'supertest';
import { createAuthMiddleware } from '@notoofly/auth-server/express';

describe('Auth Middleware', () => {
  let app: express.Application;

  beforeEach(() => {
    app = express();
    app.use(createAuthMiddleware({
      jwksUri: 'https://auth.example.com/.well-known/jwks.json',
      issuer: 'https://auth.example.com',
      audience: 'test-api',
    }));
    
    app.get('/test', (req, res) => {
      res.json({ user: req.auth?.user });
    });
  });

  it('should require authentication', async () => {
    const response = await request(app)
      .get('/test')
      .expect(401);

    expect(response.body.error.code).toBe('AUTH.TOKEN.MISSING');
  });

  it('should accept valid token', async () => {
    const validToken = 'eyJ...'; // Valid JWT
    
    const response = await request(app)
      .get('/test')
      .set('Authorization', `Bearer ${validToken}`)
      .expect(200);

    expect(response.body.user).toBeDefined();
  });
});
```

### Integration Testing

```bash
# Test with curl
curl http://localhost:3000/api/user/profile
# Returns 401 - No token

curl -H "Authorization: Bearer VALID_TOKEN" http://localhost:3000/api/user/profile
# Returns 200 - User data

curl -H "Authorization: Bearer USER_TOKEN" http://localhost:3000/api/admin/users
# Returns 403 - Insufficient role
```
