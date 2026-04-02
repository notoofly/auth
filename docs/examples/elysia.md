# Elysia Server Example

Complete example of a secure Elysia server using Notoofly Auth.

## Setup

```bash
npm install @notoofly/auth-server elysia
npm install -D @types/node
```

## Basic Server

```typescript
// server.ts
import { Elysia } from 'elysia';
import { createAuthPlugin, createRoleGuard, createPermissionGuard } from '@notoofly/auth-server/elysia';

const app = new Elysia();

// Add auth plugin
const authPlugin = createAuthPlugin({
  jwksUri: 'https://auth.example.com/.well-known/jwks.json',
  issuer: 'https://auth.example.com',
  audience: 'my-api',
  extractFrom: 'header',
});

app.use(authPlugin);

// Protected route
app.get('/api/user', ({ getAuth }) => {
  const auth = getAuth();
  return { user: auth?.user };
});

// Admin-only route
app.get('/api/admin', createRoleGuard('admin'), () => {
  return { message: 'Admin area' };
});

// Permission-based route
app.post('/api/content', createPermissionGuard('content:write'), () => {
  return { message: 'Content created' };
});

app.listen(3000, () => console.log('Server running on port 3000'));
```

## Advanced Example

```typescript
// advanced-server.ts
import { Elysia } from 'elysia';
import { cookie } from '@elysiajs/cookie';
import { cors } from '@elysiajs/cors';
import { 
  createAuthPlugin, 
  createRoleGuard, 
  createPermissionGuard,
  createGuard 
} from '@notoofly/auth-server/elysia';

const app = new Elysia()
  .use(cors({
    origin: process.env.FRONTEND_URL,
    credentials: true,
  }))
  .use(cookie())
  .derive(({ set, request }) => {
    return {
      requestId: request.headers.get('x-request-id') || 
        `req-${Date.now()}-${Math.random().toString(36).substr(2, 9)}`,
    };
  });

// Auth plugin configuration
const authPlugin = createAuthPlugin({
  jwksUri: process.env.AUTH_JWKS_URI!,
  issuer: process.env.AUTH_ISSUER!,
  audience: process.env.AUTH_AUDIENCE!,
  cacheTtl: 300000, // 5 minutes
  extractFrom: 'both',
  cookieName: 'access_token',
});

app.use(authPlugin);

// API routes group
const api = new Elysia({ prefix: '/api' })
  .use(authPlugin)
  .derive(({ getAuth }) => ({
    getCurrentUser: async () => {
      const auth = await getAuth();
      return auth?.user;
    },
  }));

// User routes
api.get('/me', async ({ getCurrentUser }) => {
  const user = await getCurrentUser();
  if (!user) {
    return {
      success: false,
      error: {
        code: 'AUTH.REQUIRED',
        message: 'Authentication required',
      },
    };
  }
  
  return {
    success: true,
    data: { user },
  };
});

// Admin routes group
const admin = new Elysia({ prefix: '/admin' })
  .use(createRoleGuard('admin'));

admin.get('/users', async ({ getCurrentUser }) => {
  const currentUser = await getCurrentUser();
  // Admin logic here
  return {
    success: true,
    data: { 
      users: [],
      requestedBy: currentUser?.email,
    },
  };
});

admin.get('/audit', async ({ getCurrentUser }) => {
  const currentUser = await getCurrentUser();
  // Audit log logic
  return {
    success: true,
    data: { 
      logs: [],
      requestedBy: currentUser?.email,
    },
  };
});

// Content management routes
const content = new Elysia({ prefix: '/content' });

// Public content
content.get('/', () => {
  return {
    success: true,
    data: { content: [] },
  };
});

// Protected content operations
const protectedContent = new Elysia()
  .use(createPermissionGuard('content:read'));

protectedContent.get('/drafts', async ({ getCurrentUser }) => {
  const currentUser = await getCurrentUser();
  return {
    success: true,
    data: { 
      drafts: [],
      requestedBy: currentUser?.email,
    },
  };
});

// Content creation
const contentWrite = new Elysia()
  .use(createPermissionGuard('content:create'));

contentWrite.post('/', async ({ body, getCurrentUser }) => {
  const currentUser = await getCurrentUser();
  return {
    success: true,
    data: { 
      id: 'new-content-id',
      ...body,
      author: currentUser?.email,
    },
  };
});

// Content editing with combined guard
const contentManage = new Elysia()
  .use(createGuard({
    roles: ['admin', 'editor'],
    permissions: ['content:manage']
  }));

contentManage.put('/:id', async ({ params, body, getCurrentUser }) => {
  const currentUser = await getCurrentUser();
  return {
    success: true,
    data: { 
      id: params.id,
      ...body,
      updatedBy: currentUser?.email,
    },
  };
});

// Mount all route groups
app.use(api);
app.use(admin);
app.use(content);
app.use(protectedContent);
app.use(contentWrite);
app.use(contentManage);

// Error handling
app.onError(({ code, error, set }) => {
  console.error('Error:', error);
  
  set.status = 500;
  
  return {
    success: false,
    error: {
      code: code || 'INTERNAL_ERROR',
      message: error?.message || 'Internal server error',
    },
    meta: {
      timestamp: new Date().toISOString(),
    },
  };
});

// 404 handler
app.all('*', ({ set }) => {
  set.status = 404;
  return {
    success: false,
    error: {
      code: 'NOT_FOUND',
      message: 'Route not found',
    },
  };
});

app.listen(3000, () => {
  console.log(`🚀 Elysia server running on port 3000`);
  console.log(`📍 Environment: ${process.env.NODE_ENV || 'development'}`);
});
```

## Schema Validation

```typescript
// schemas.ts
import { t } from 'elysia';

export const CreateUserSchema = t.Object({
  email: t.String({
    format: 'email',
    error: 'Invalid email format',
  }),
  name: t.String({
    minLength: 2,
    maxLength: 100,
    error: 'Name must be between 2 and 100 characters',
  }),
  role: t.Union([
    t.Literal('user'),
    t.Literal('admin'),
    t.Literal('editor'),
  ]),
});

export const CreateContentSchema = t.Object({
  title: t.String({
    minLength: 1,
    maxLength: 200,
    error: 'Title is required',
  }),
  content: t.String({
    minLength: 10,
    error: 'Content must be at least 10 characters',
  }),
  tags: t.Array(t.String()),
  published: t.Optional(t.Boolean()),
});
```

## Using Schemas with Auth

```typescript
// content-routes.ts
import { Elysia } from 'elysia';
import { createPermissionGuard } from '@notoofly/auth-server/elysia';
import { CreateContentSchema } from './schemas';

const contentRoutes = new Elysia({ prefix: '/content' })
  .use(createPermissionGuard('content:write'))
  .post('/', 
    ({ body, getCurrentUser }) => {
      return {
        success: true,
        data: {
          ...body,
          createdAt: new Date().toISOString(),
        },
      };
    },
    {
      body: CreateContentSchema,
      response: {
        200: t.Object({
          success: t.Literal(true),
          data: t.Any(),
        }),
        400: t.Object({
          success: t.Literal(false),
          error: t.Object({
            code: t.String(),
            message: t.String(),
            details: t.Optional(t.Any()),
          }),
        }),
      },
    }
  );

export default contentRoutes;
```

## Custom Plugins

```typescript
// plugins/auth-logger.ts
import { Elysia } from 'elysia';

export const authLogger = new Elysia({ name: 'auth-logger' })
  .derive(({ getAuth, requestId }) => {
    return {
      logAuth: async (action: string) => {
        const auth = await getAuth();
        console.log({
          action,
          requestId,
          userId: auth?.user?.sub,
          email: auth?.user?.email,
          timestamp: new Date().toISOString(),
        });
      },
    };
  });

// Usage
app.use(authLogger);

app.post('/sensitive-action', 
  createPermissionGuard('sensitive:action'),
  async ({ logAuth }) => {
    await logAuth('sensitive-action-attempted');
    // ... action logic
    await logAuth('sensitive-action-completed');
    return { success: true };
  }
);
```

## Testing

### Unit Testing

```typescript
// test/auth.test.ts
import { Elysia } from 'elysia';
import { createAuthPlugin } from '@notoofly/auth-server/elysia';

describe('Auth Plugin', () => {
  let app: Elysia;

  beforeEach(() => {
    app = new Elysia()
      .use(createAuthPlugin({
        jwksUri: 'https://auth.example.com/.well-known/jwks.json',
        issuer: 'https://auth.example.com',
        audience: 'test-api',
      }))
      .get('/test', ({ getAuth }) => {
        return getAuth();
      });
  });

  it('should require authentication', async () => {
    const response = await app
      .handle(new Request('http://localhost/test'))
      .then(res => res.json());

    expect(response.error.code).toBe('AUTH.TOKEN.MISSING');
  });

  it('should accept valid token', async () => {
    const validToken = 'eyJ...'; // Valid JWT
    
    const response = await app
      .handle(new Request('http://localhost/test', {
        headers: {
          'Authorization': `Bearer ${validToken}`,
        },
      }))
      .then(res => res.json());

    expect(response.user).toBeDefined();
  });
});
```

### Integration Testing

```typescript
// test/integration.test.ts
import { Elysia } from 'elysia';
import { createAuthPlugin, createRoleGuard } from '@notoofly/auth-server/elysia';

const app = new Elysia()
  .use(createAuthPlugin({
    jwksUri: process.env.TEST_JWKS_URI!,
    issuer: process.env.TEST_ISSUER!,
    audience: 'test-api',
  }))
  .get('/public', () => ({ message: 'Public content' }))
  .get('/protected', ({ getAuth }) => ({ user: getAuth()?.user }))
  .get('/admin', createRoleGuard('admin'), () => ({ message: 'Admin only' }));

describe('Integration Tests', () => {
  it('should access public route without auth', async () => {
    const response = await app.handle(new Request('http://localhost/public'));
    const data = await response.json();
    
    expect(data.message).toBe('Public content');
  });

  it('should require auth for protected route', async () => {
    const response = await app.handle(new Request('http://localhost/protected'));
    const data = await response.json();
    
    expect(response.status).toBe(401);
    expect(data.error.code).toBe('AUTH.TOKEN.MISSING');
  });

  it('should allow admin access with valid token', async () => {
    const adminToken = await getAdminToken(); // Helper function
    
    const response = await app.handle(new Request('http://localhost/admin', {
      headers: {
        'Authorization': `Bearer ${adminToken}`,
      },
    }));
    
    expect(response.status).toBe(200);
  });
});
```

## Performance Optimization

### Request Caching

```typescript
// plugins/cache.ts
import { Elysia } from 'elysia';

const cache = new Map<string, { data: any; expires: number }>();

export const requestCache = new Elysia({ name: 'cache' })
  .derive(({ set }) => {
    return {
      cache: (key: string, ttl: number) => (data: any) => {
        cache.set(key, { data, expires: Date.now() + ttl });
        return data;
      },
      getCached: (key: string) => {
        const cached = cache.get(key);
        if (cached && cached.expires > Date.now()) {
          return cached.data;
        }
        cache.delete(key);
        return null;
      },
    };
  });

// Usage
app.use(requestCache);

app.get('/api/cached-user', 
  async ({ getCached, cache, getAuth }) => {
    const cacheKey = 'user-profile';
    let data = getCached(cacheKey);
    
    if (!data) {
      const auth = await getAuth();
      data = { user: auth?.user };
      cache(cacheKey, 60000); // Cache for 1 minute
    }
    
    return data;
  }
);
```

### Database Connection Pooling

```typescript
// database.ts
import { Database } from 'bun:sqlite';

const db = new Database('auth.db');

// Prepare statements for performance
const getUserStmt = db.prepare('SELECT * FROM users WHERE id = ?');
const logAccessStmt = db.prepare('INSERT INTO access_logs (user_id, action, timestamp) VALUES (?, ?, ?)');

export { db, getUserStmt, logAccessStmt };

// Usage in routes
app.get('/api/user/:id', 
  async ({ params, getAuth }) => {
    const auth = await getAuth();
    const user = getUserStmt.get(params.id);
    
    // Log access
    logAccessStmt.run(auth?.user?.sub, 'user_access', Date.now());
    
    return { user };
  }
);
```

## Environment Configuration

```typescript
// config.ts
interface Config {
  auth: {
    jwksUri: string;
    issuer: string;
    audience: string;
    cacheTtl: number;
  };
  server: {
    port: number;
    host: string;
  };
  database: {
    url: string;
  };
}

const config: Config = {
  auth: {
    jwksUri: process.env.AUTH_JWKS_URI!,
    issuer: process.env.AUTH_ISSUER!,
    audience: process.env.AUTH_AUDIENCE!,
    cacheTtl: Number(process.env.AUTH_CACHE_TTL) || 300000,
  },
  server: {
    port: Number(process.env.PORT) || 3000,
    host: process.env.HOST || '0.0.0.0',
  },
  database: {
    url: process.env.DATABASE_URL!,
  },
};

export default config;
```

## Deployment

### Docker Configuration

```dockerfile
# Dockerfile
FROM oven/bun:latest

WORKDIR /app

COPY package.json bun.lockb ./
RUN bun install --production

COPY . .

RUN bun build ./server.ts --outdir ./dist

EXPOSE 3000

CMD ["bun", "run", "dist/server.js"]
```

### Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - AUTH_JWKS_URI=https://auth.example.com/.well-known/jwks.json
      - AUTH_ISSUER=https://auth.example.com
      - AUTH_AUDIENCE=my-api
      - NODE_ENV=production
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl:/etc/nginx/ssl
    depends_on:
      - app
    restart: unless-stopped
```

## Key Features Demonstrated

- **JWT Verification**: Automatic token validation with JWKS
- **Role-Based Access**: Admin-only routes and guards
- **Permission-Based Access**: Fine-grained permissions
- **Schema Validation**: Input validation with Elysia schemas
- **Error Handling**: Comprehensive error responses
- **Performance**: Caching and connection pooling
- **Testing**: Unit and integration test examples
- **Deployment**: Docker configuration for production
