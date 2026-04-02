# API Reference

Complete API documentation for Notoofly Auth packages.

## REST API

Authentication and authorization REST API endpoints based on OpenAPI 3.0 specification.

### Base URL

```
https://your-auth-domain.com
```

### Authentication

The API uses multiple authentication schemes:

- **Bearer Auth**: JWT access token for authenticated endpoints
- **Pre Auth**: JWT token from pre-authentication flows (OTP/TOTP)
- **Refresh Auth**: UUID refresh token for token rotation

### Headers

Common headers used across endpoints:

| Header | Description | Required |
|--------|-------------|----------|
| `Authorization` | Bearer token for authentication | Varies |
| `Content-Type` | `application/json` | POST/PATCH requests |
| `cf-connection-ip` | Real IP from Cloudflare | Optional |
| `x-forwarded-for` | IP list from proxy/load balancer | Optional |
| `x-real-ip` | Real IP from reverse proxy | Optional |
| `user-agent` | Client user agent | Optional |

### Cookies

| Cookie | Description | Required |
|--------|-------------|----------|
| `deviceId` | Device identifier UUID | Token refresh |
| `refreshToken` | Refresh token UUID | Token refresh |

## Endpoints

### Authentication Endpoints

#### POST /v1/auth/signup

Register new user account with email and password credentials.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123",
  "confirmPassword": "securePassword123"
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "verified": false
    },
    "tokens": {
      "accessToken": "jwt-token",
      "refreshToken": "uuid-token"
    }
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

#### POST /v1/auth/signin

Authenticate user with email and password.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "roles": ["user"]
    },
    "tokens": {
      "accessToken": "jwt-token",
      "refreshToken": "uuid-token"
    }
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

#### POST /v1/auth/verify

Verify access token and return user information.

**Authentication:** Bearer token required

**Response (200):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "roles": ["user"],
      "permissions": ["read:own"]
    }
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

#### POST /v1/auth/signout

Terminate current user session and revoke refresh token.

**Authentication:** Bearer token required

**Response (200):**
```json
{
  "success": true,
  "data": null,
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

### Token Management

#### POST /v1/token/refresh

Rotate refresh token and issue new access token.

**Authentication:** Bearer token required  
**Cookies:** `deviceId`, `refreshToken` required

**Response (200):**
```json
{
  "success": true,
  "data": {
    "accessToken": "new-jwt-token",
    "refreshToken": "new-uuid-token"
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

#### POST /v1/token/refresh-token

Issue new access token using refresh token.

**Authentication:** Refresh token required

**Response (200):**
```json
{
  "success": true,
  "data": {
    "accessToken": "new-jwt-token"
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

#### POST /v1/token/introspection

Verify access token and return complete payload.

**Request Body:**
```json
{
  "token": "jwt-access-token"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "payload": {
      "sub": "user-id",
      "email": "user@example.com",
      "roles": ["user"],
      "permissions": ["read:own"],
      "iat": 1640995200,
      "exp": 1640998800,
      "iss": "https://your-auth-domain.com",
      "aud": "your-client-id"
    }
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

### Multi-Factor Authentication

#### POST /v1/mfa/otp/send

Generate and send one-time password to user email.

**Request Body:**
```json
{
  "email": "user@example.com",
  "purpose": "signin|signup|password_reset"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "otpId": "uuid",
    "expiresIn": 300
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

#### POST /v1/mfa/otp/verify

Validate one-time password code.

**Request Body:**
```json
{
  "otpId": "uuid",
  "code": "123456",
  "email": "user@example.com"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "verified": true,
    "tokens": {
      "accessToken": "jwt-token",
      "refreshToken": "uuid-token"
    }
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

#### GET /v1/mfa/otp/status

Check OTP status for authenticated user.

**Authentication:** Bearer token required

**Response (200):**
```json
{
  "success": true,
  "data": {
    "enabled": true,
    "lastUsed": "2024-01-01T00:00:00Z"
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

#### PATCH /v1/mfa/otp/enable

Enable OTP authentication for user.

**Authentication:** Bearer token required

**Request Body:**
```json
{
  "code": "123456"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "enabled": true
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

#### POST /v1/mfa/totp/verify

Verify TOTP code for authenticated user.

**Authentication:** Bearer token required

**Request Body:**
```json
{
  "code": "123456"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "verified": true
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

### User Management

#### GET /v1/user/me

Get current user profile.

**Authentication:** Bearer token required

**Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "email": "user@example.com",
    "roles": ["user"],
    "permissions": ["read:own"],
    "verified": true,
    "createdAt": "2024-01-01T00:00:00Z",
    "updatedAt": "2024-01-01T00:00:00Z"
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

#### GET /v1/user/device

Get user device list.

**Authentication:** Bearer token required

**Response (200):**
```json
{
  "success": true,
  "data": {
    "devices": [
      {
        "id": "uuid",
        "name": "Chrome on Windows",
        "lastUsed": "2024-01-01T00:00:00Z",
        "active": true
      }
    ]
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

#### DELETE /v1/user/device

Remove user device.

**Authentication:** Bearer token required

**Request Body:**
```json
{
  "deviceId": "uuid"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": null,
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

#### PATCH /v1/user/change-password

Change user password.

**Authentication:** Bearer token required

**Request Body:**
```json
{
  "currentPassword": "oldPassword123",
  "newPassword": "newPassword123",
  "confirmPassword": "newPassword123"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": null,
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

### Password Reset

#### POST /v1/auth/password-reset/request

Request password reset email.

**Request Body:**
```json
{
  "email": "user@example.com"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "resetToken": "uuid",
    "expiresIn": 3600
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

#### POST /v1/auth/password-reset/verify-token

Verify password reset token.

**Request Body:**
```json
{
  "token": "uuid-token"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "valid": true,
    "email": "user@example.com"
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

#### POST /v1/auth/password-reset/complete

Complete password reset with new password.

**Request Body:**
```json
{
  "token": "uuid-token",
  "newPassword": "newPassword123",
  "confirmPassword": "newPassword123"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": null,
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

### Security

#### GET /v1/csrf

Get CSRF token for authenticated session.

**Authentication:** Bearer token required

**Response (200):**
```json
{
  "success": true,
  "data": {
    "csrfToken": "random-string",
    "expiresIn": 3600
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

### Admin

#### GET /v1/admin/audit

Get audit log entries.

**Authentication:** Bearer token required  
**Permissions:** `audit:read`

**Query Parameters:**
- `page` (number): Page number (default: 1)
- `limit` (number): Items per page (default: 50)
- `userId` (string, optional): Filter by user ID
- `action` (string, optional): Filter by action type

**Response (200):**
```json
{
  "success": true,
  "data": {
    "entries": [
      {
        "id": "uuid",
        "userId": "uuid",
        "action": "login",
        "ip": "192.168.1.1",
        "userAgent": "Mozilla/5.0...",
        "timestamp": "2024-01-01T00:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 50,
      "total": 100,
      "pages": 2
    }
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

### Health Check

#### GET /v1/health

Check system health status.

**Response (200):**
```json
{
  "success": true,
  "data": {
    "status": "healthy",
    "checks": {
      "database": "healthy",
      "cache": "healthy",
      "worker": "healthy"
    },
    "uptime": 86400
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

## Response Format

All API responses follow a consistent format:

```json
{
  "success": boolean,
  "message": "string (optional)",
  "data": object | array | null,
  "meta": {
    "timestamp": "ISO8601 string"
  }
}
```

### Error Responses

Error responses include additional error information:

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable error message",
    "details": "Additional error details (optional)"
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

## Rate Limiting

API endpoints are rate-limited to prevent abuse:

| Endpoint | Limit | Window |
|----------|-------|--------|
| Auth endpoints | 5 requests | 1 minute |
| OTP send | 3 requests | 5 minutes |
| Password reset | 3 requests | 1 hour |
| Other endpoints | 100 requests | 1 minute |

Rate limit headers are included in responses:
- `X-RateLimit-Limit`: Request limit
- `X-RateLimit-Remaining`: Remaining requests
- `X-RateLimit-Reset`: Reset timestamp

## SDK API

### JwtVerifier

Core JWT verification class with JWKS support.

#### Constructor

```typescript
new JwtVerifier(config: JwtVerificationConfig)
```

**Parameters:**
- `config` - JWT verification configuration

**Example:**
```typescript
const verifier = new JwtVerifier({
  jwksUri: 'https://auth.example.com/.well-known/jwks.json',
  issuer: 'https://auth.example.com',
  audience: 'my-api',
  cacheTtl: 300000,
});
```

#### Methods

##### verifyAccessToken(token: string)

Verifies a JWT access token and returns user information.

**Signature:**
```typescript
verifyAccessToken(token: string): Promise<AuthUser>
```

**Parameters:**
- `token` - JWT access token string

**Returns:** `Promise<AuthUser>`

**Example:**
```typescript
const user = await verifier.verifyAccessToken(token);
console.log(user.email); // user@example.com
```

##### getUserFromToken(token: string)

Alias for `verifyAccessToken()` - extracts user from token.

**Signature:**
```typescript
getUserFromToken(token: string): Promise<AuthUser>
```

### Express Middleware

#### createAuthMiddleware(options)

Creates authentication middleware for Express.

**Signature:**
```typescript
createAuthMiddleware(options: ExpressAuthOptions): (req: AuthenticatedRequest, res: Response, next: NextFunction) => void
```

**Parameters:**
- `options` - Middleware configuration options

**Returns:** Express middleware function

**Example:**
```typescript
const authMiddleware = createAuthMiddleware({
  jwksUri: 'https://auth.example.com/.well-known/jwks.json',
  issuer: 'https://auth.example.com',
  audience: 'my-api',
  extractFrom: 'header',
});

app.use(authMiddleware);
```

#### createRoleGuard(role)

Creates a role-based guard for Express routes.

**Signature:**
```typescript
createRoleGuard(role: string): (req: AuthenticatedRequest, res: Response, next: NextFunction) => void
```

**Parameters:**
- `role` - Required role name

**Returns:** Express middleware function

**Example:**
```typescript
app.get('/admin', createRoleGuard('admin'), (req, res) => {
  res.json({ message: 'Admin access' });
});
```

#### createPermissionGuard(permission)

Creates a permission-based guard for Express routes.

**Signature:**
```typescript
createPermissionGuard(permission: string): (req: AuthenticatedRequest, res: Response, next: NextFunction) => void
```

**Parameters:**
- `permission` - Required permission name

**Returns:** Express middleware function

**Example:**
```typescript
app.post('/content', createPermissionGuard('content:create'), (req, res) => {
  res.json({ message: 'Content created' });
});
```

#### createGuard(options)

Creates a custom guard with roles and/or permissions.

**Signature:**
```typescript
createGuard(options: GuardOptions): (req: AuthenticatedRequest, res: Response, next: NextFunction) => void
```

**Parameters:**
- `options` - Guard configuration

**Returns:** Express middleware function

**Example:**
```typescript
const guard = createGuard({
  roles: ['admin', 'editor'],
  permissions: ['content:manage']
});

app.put('/content/:id', guard, (req, res) => {
  res.json({ message: 'Content updated' });
});
```

### Elysia Plugin

#### createAuthPlugin(options)

Creates authentication plugin for Elysia.

**Signature:**
```typescript
createAuthPlugin(options: ElysiaAuthOptions): Elysia
```

**Parameters:**
- `options` - Plugin configuration options

**Returns:** Elysia plugin instance

**Example:**
```typescript
const authPlugin = createAuthPlugin({
  jwksUri: 'https://auth.example.com/.well-known/jwks.json',
  issuer: 'https://auth.example.com',
  audience: 'my-api',
});

app.use(authPlugin);
```

#### createRoleGuard(role)

Creates a role-based guard for Elysia routes.

**Signature:**
```typescript
createRoleGuard(role: string): Elysia
```

**Parameters:**
- `role` - Required role name

**Returns:** Elysia plugin instance

**Example:**
```typescript
app.get('/admin', createRoleGuard('admin'), () => {
  return { message: 'Admin access' };
});
```

#### createPermissionGuard(permission)

Creates a permission-based guard for Elysia routes.

**Signature:**
```typescript
createPermissionGuard(permission: string): Elysia
```

**Parameters:**
- `permission` - Required permission name

**Returns:** Elysia plugin instance

**Example:**
```typescript
app.post('/content', createPermissionGuard('content:create'), () => {
  return { message: 'Content created' };
});
```

### Authorization Utilities

#### hasRole(user, role)

Checks if a user has a specific role.

**Signature:**
```typescript
hasRole(user: AuthUser, role: string): boolean
```

**Parameters:**
- `user` - User object
- `role` - Role to check

**Returns:** `boolean`

**Example:**
```typescript
if (hasRole(user, 'admin')) {
  // Admin logic
}
```

#### hasPermission(user, permission)

Checks if a user has a specific permission.

**Signature:**
```typescript
hasPermission(user: AuthUser, permission: string): boolean
```

**Parameters:**
- `user` - User object
- `permission` - Permission to check

**Returns:** `boolean`

**Example:**
```typescript
if (hasPermission(user, 'content:write')) {
  // Write permission logic
}
```

#### checkGuard(user, options)

Checks if a user meets guard requirements.

**Signature:**
```typescript
checkGuard(user: AuthUser, options: GuardOptions): boolean
```

**Parameters:**
- `user` - User object
- `options` - Guard options

**Returns:** `boolean`

**Example:**
```typescript
const canAccess = checkGuard(user, {
  roles: ['admin', 'editor'],
  permissions: ['content:manage']
});
```

## Client API

### React Components

#### AuthGuard

Authentication wrapper component for React.

**Props:**
```typescript
interface AuthGuardProps {
  client: NotooflyAuthClient;
  roles?: readonly string[];
  permissions?: readonly string[];
  fallback?: ReactNode;
  children: ReactNode;
}
```

**Example:**
```tsx
<AuthGuard client={authClient} roles={['admin']}>
  <AdminPanel />
</AuthGuard>
```

#### useGuard

Hook for accessing authentication state.

**Signature:**
```typescript
useGuard(options?: GuardOptions): GuardContextValue
```

**Returns:**
```typescript
interface GuardContextValue {
  user: any | null;
  isLoading: boolean;
  isAuthenticated: boolean;
  hasRole: (role: string) => boolean;
  hasPermission: (permission: string) => boolean;
  checkGuard: (options: GuardOptions) => boolean;
}
```

**Example:**
```tsx
const { user, isLoading, hasRole } = useGuard();
```

### Next.js Integration

#### createAuthMiddleware(config)

Creates Next.js middleware for route protection.

**Signature:**
```typescript
createAuthMiddleware(config: AuthMiddlewareConfig): (request: NextRequest) => NextResponse
```

**Parameters:**
- `config` - Middleware configuration

**Returns:** Next.js middleware function

**Example:**
```typescript
export const middleware = createAuthMiddleware({
  jwksUri: 'https://auth.example.com/.well-known/jwks.json',
  issuer: 'https://auth.example.com',
  audience: 'my-api',
});

export const config = {
  matcher: ['/api/:path*', '/dashboard/:path*'],
};
```

#### ServerGuard

Server-side authentication component for Next.js.

**Props:**
```typescript
interface ServerGuardProps {
  client: NotooflyAuthClient;
  roles?: readonly string[];
  permissions?: readonly string[];
  redirectTo?: string;
  fallback?: React.ReactNode;
  children: React.ReactNode;
}
```

**Example:**
```tsx
<ServerGuard client={authClient} roles={['admin']}>
  <AdminDashboard />
</ServerGuard>
```

#### withAuthGuard

HOC for wrapping components with authentication.

**Signature:**
```typescript
withAuthGuard<P extends object>(
  WrappedComponent: React.ComponentType<P>,
  options: GuardOptions & { client: NotooflyAuthClient }
): React.ComponentType<P>
```

**Example:**
```tsx
const ProtectedPage = withAuthGuard(DashboardPage, {
  client: authClient,
  roles: ['user']
});
```

## Types

### Common Types

#### AuthUser

User information extracted from JWT token.

```typescript
interface AuthUser {
  readonly sub: string;                    // Subject (user ID)
  readonly email?: string;                 // User email
  readonly roles: readonly string[];       // User roles
  readonly permissions: readonly string[]; // User permissions
  readonly iat: number;                    // Issued at timestamp
  readonly exp: number;                    // Expiration timestamp
  readonly iss: string;                    // Issuer
  readonly aud: string;                    // Audience
}
```

#### GuardOptions

Configuration for authorization guards.

```typescript
interface GuardOptions {
  readonly roles?: readonly string[];      // Required roles
  readonly permissions?: readonly string[]; // Required permissions
}
```

#### AuthContext

Authentication context attached to requests.

```typescript
interface AuthContext {
  readonly user: AuthUser;  // Authenticated user
  readonly token: string;   // JWT token
}
```

### Server Types

#### JwtVerificationConfig

Configuration for JWT verification.

```typescript
interface JwtVerificationConfig {
  readonly jwksUri: string;    // JWKS endpoint URL
  readonly issuer: string;     // Expected token issuer
  readonly audience: string;   // Expected token audience
  readonly cacheTtl?: number;  // Cache TTL in milliseconds
}
```

#### ExpressAuthOptions

Options for Express auth middleware.

```typescript
interface ExpressAuthOptions extends JwtVerificationConfig {
  readonly extractFrom?: 'header' | 'cookie' | 'both';
  readonly cookieName?: string;
}
```

#### ElysiaAuthOptions

Options for Elysia auth plugin.

```typescript
interface ElysiaAuthOptions extends JwtVerificationConfig {
  readonly extractFrom?: 'header' | 'cookie' | 'both';
  readonly cookieName?: string;
}
```

### Client Types

#### GuardContextValue

Value provided by React authentication context.

```typescript
interface GuardContextValue {
  readonly user: any | null;
  readonly isLoading: boolean;
  readonly isAuthenticated: boolean;
  readonly hasRole: (role: string) => boolean;
  readonly hasPermission: (permission: string) => boolean;
  readonly checkGuard: (options: GuardOptions) => boolean;
}
```

#### AuthMiddlewareConfig

Configuration for Next.js auth middleware.

```typescript
interface AuthMiddlewareConfig {
  readonly jwksUri: string;
  readonly issuer: string;
  readonly audience: string;
  readonly extractFrom?: 'header' | 'cookie' | 'both';
  readonly cookieName?: string;
}
```

## Error Codes

### Authentication Errors

| Code | Description | HTTP Status |
|------|-------------|-------------|
| `AUTH.TOKEN.MISSING` | No authentication token provided | 401 |
| `AUTH.TOKEN.INVALID` | Token is invalid or expired | 401 |
| `AUTH.REQUIRED` | Authentication required | 401 |
| `AUTH.INVALID` | Invalid authentication | 401 |

### Authorization Errors

| Code | Description | HTTP Status |
|------|-------------|-------------|
| `AUTH.ROLE.REQUIRED` | Specific role required | 403 |
| `AUTH.PERMISSION.REQUIRED` | Specific permission required | 403 |
| `AUTH.GUARD.FAILED` | Authorization guard failed | 403 |

### Validation Errors

| Code | Description | HTTP Status |
|------|-------------|-------------|
| `VALIDATION_ERROR` | Input validation failed | 400 |
| `INVALID_USER_CONTEXT` | Invalid user context | 401 |

## Configuration Examples

### Development Configuration

```typescript
const devConfig = {
  jwksUri: 'http://localhost:3000/.well-known/jwks.json',
  issuer: 'http://localhost:3000',
  audience: 'dev-api',
  cacheTtl: 60000, // 1 minute for development
  extractFrom: 'both',
};
```

### Production Configuration

```typescript
const prodConfig = {
  jwksUri: 'https://auth.example.com/.well-known/jwks.json',
  issuer: 'https://auth.example.com',
  audience: 'prod-api',
  cacheTtl: 300000, // 5 minutes for production
  extractFrom: 'header',
};
```

### Multi-Environment Configuration

```typescript
const config = {
  jwksUri: process.env.AUTH_JWKS_URI!,
  issuer: process.env.AUTH_ISSUER!,
  audience: process.env.AUTH_AUDIENCE!,
  cacheTtl: Number(process.env.AUTH_CACHE_TTL) || 300000,
  extractFrom: (process.env.AUTH_EXTRACT_FROM as 'header' | 'cookie' | 'both') || 'header',
};
```
