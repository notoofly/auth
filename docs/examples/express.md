# Express Server Example

Complete example of a secure Express server using Notoofly Auth.

## Setup

```bash
npm install @notoofly/auth-server express
npm install -D @types/express
```

## Basic Server

```typescript
// server.ts
import express from 'express';
import { createAuthMiddleware, createRoleGuard, createPermissionGuard } from '@notoofly/auth-server/express';

const app = express();
const PORT = process.env.PORT || 3000;

// Auth middleware configuration
const authMiddleware = createAuthMiddleware({
  jwksUri: 'https://auth.example.com/.well-known/jwks.json',
  issuer: 'https://auth.example.com',
  audience: 'my-api',
  extractFrom: 'header',
});

// Apply auth middleware to all routes
app.use(authMiddleware);

// Public routes (before auth middleware)
app.get('/health', (req, res) => {
  res.json({ status: 'ok', timestamp: new Date().toISOString() });
});

// Protected routes
app.get('/api/user/profile', (req, res) => {
  // User is available in req.auth
  const user = req.auth?.user;
  res.json({ user });
});

// Role-based protection
app.get('/api/admin', createRoleGuard('admin'), (req, res) => {
  res.json({ message: 'Admin area', user: req.auth?.user });
});

// Permission-based protection
app.get('/api/content/write', createPermissionGuard('content:write'), (req, res) => {
  res.json({ message: 'Write access granted' });
});

// Custom guard protection
app.post('/api/sensitive', createGuard({
  roles: ['admin', 'moderator'],
  permissions: ['sensitive:access']
}), (req, res) => {
  res.json({ message: 'Sensitive operation allowed' });
});

// Error handling
app.use((err: any, req: express.Request, res: express.Response, next: express.NextFunction) => {
  console.error(err);
  res.status(err.status || 500).json({
    success: false,
    error: {
      code: err.code || 'INTERNAL_ERROR',
      message: err.message || 'Internal server error',
    },
    meta: {
      timestamp: new Date().toISOString(),
    },
  });
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

## Advanced Example

```typescript
// advanced-server.ts
import express from 'express';
import cors from 'cors';
import helmet from 'helmet';
import { createAuthMiddleware, createRoleGuard, createPermissionGuard } from '@notoofly/auth-server/express';

const app = express();

// Security middleware
app.use(helmet());
app.use(cors({
  origin: process.env.FRONTEND_URL,
  credentials: true,
}));

// Body parsing
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Request logging
app.use((req, res, next) => {
  console.log(`${req.method} ${req.path} - ${new Date().toISOString()}`);
  next();
});

// Auth middleware
const authMiddleware = createAuthMiddleware({
  jwksUri: process.env.AUTH_JWKS_URI!,
  issuer: process.env.AUTH_ISSUER!,
  audience: process.env.AUTH_AUDIENCE!,
  cacheTtl: 300000, // 5 minutes
  extractFrom: 'both', // Check both header and cookie
  cookieName: 'access_token',
});

// Apply auth middleware
app.use('/api', authMiddleware);

// API Routes
const apiRouter = express.Router();

// User routes
apiRouter.get('/me', (req, res) => {
  res.json({
    success: true,
    data: {
      user: req.auth?.user,
      token: req.auth?.token,
    },
  });
});

// Admin routes
const adminRouter = express.Router();
adminRouter.use(createRoleGuard('admin'));

adminRouter.get('/users', (req, res) => {
  // Admin logic here
  res.json({
    success: true,
    data: { users: [] }, // Mock data
  });
});

adminRouter.get('/audit', (req, res) => {
  // Audit log logic
  res.json({
    success: true,
    data: { logs: [] }, // Mock data
  });
});

// Content management routes
const contentRouter = express.Router();

contentRouter.get('/', (req, res) => {
  // Public content
  res.json({ success: true, data: { content: [] } });
});

contentRouter.post('/', createPermissionGuard('content:create'), (req, res) => {
  // Create content
  res.json({
    success: true,
    data: { id: 'new-content-id', ...req.body },
  });
});

contentRouter.put('/:id', createPermissionGuard('content:update'), (req, res) => {
  // Update content
  res.json({
    success: true,
    data: { id: req.params.id, ...req.body },
  });
});

// Mount routers
app.use('/api', apiRouter);
app.use('/api/admin', adminRouter);
app.use('/api/content', contentRouter);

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

// Global error handler
app.use((err: any, req: express.Request, res: express.Response, next: express.NextFunction) => {
  console.error('Global error handler:', err);

  // Handle auth errors specifically
  if (err.code === 'AUTH.TOKEN.MISSING') {
    return res.status(401).json({
      success: false,
      error: {
        code: 'AUTH.REQUIRED',
        message: 'Authentication required',
      },
    });
  }

  if (err.code === 'AUTH.TOKEN.INVALID') {
    return res.status(401).json({
      success: false,
      error: {
        code: 'AUTH.INVALID',
        message: 'Invalid or expired token',
      },
    });
  }

  // Default error response
  res.status(err.status || 500).json({
    success: false,
    error: {
      code: err.code || 'INTERNAL_ERROR',
      message: err.message || 'Internal server error',
    },
    meta: {
      timestamp: new Date().toISOString(),
      requestId: res.locals.requestId,
    },
  });
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`🚀 Server running on port ${PORT}`);
  console.log(`📍 Environment: ${process.env.NODE_ENV || 'development'}`);
});
```

## Environment Configuration

```bash
# .env
AUTH_JWKS_URI=https://auth.example.com/.well-known/jwks.json
AUTH_ISSUER=https://auth.example.com
AUTH_AUDIENCE=my-api
PORT=3000
NODE_ENV=production
FRONTEND_URL=https://app.example.com
```

## Package.json Scripts

```json
{
  "scripts": {
    "dev": "tsx watch server.ts",
    "build": "tsc",
    "start": "node dist/server.js",
    "lint": "eslint src --ext .ts",
    "test": "jest"
  }
}
```

## TypeScript Configuration

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "lib": ["ES2022"],
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

## Testing the Server

```bash
# Start the server
npm run dev

# Test protected endpoint (without token)
curl http://localhost:3000/api/me

# Test protected endpoint (with token)
curl -H "Authorization: Bearer YOUR_JWT_TOKEN" http://localhost:3000/api/me

# Test admin endpoint
curl -H "Authorization: Bearer ADMIN_JWT_TOKEN" http://localhost:3000/api/admin/users
```

## Key Features Demonstrated

- **JWT Verification**: Automatic token validation with JWKS
- **Role-Based Access**: Admin-only routes
- **Permission-Based Access**: Fine-grained permissions
- **Error Handling**: Comprehensive error responses
- **Security**: Helmet, CORS, secure headers
- **Logging**: Request tracking and error logging
- **Environment Config**: Production-ready configuration
