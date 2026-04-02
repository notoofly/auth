# Configuration

Configure Notoofly Auth for your specific use case with these comprehensive options.

## Server Configuration

### JWT Verification Config

```typescript
interface JwtVerificationConfig {
  readonly jwksUri: string;        // JWKS endpoint URL
  readonly issuer: string;         // Expected token issuer
  readonly audience: string;       // Expected token audience
  readonly cacheTtl?: number;      // Cache TTL in milliseconds (default: 300000)
}
```

### Express Configuration

```typescript
import { createAuthMiddleware } from '@notoofly/auth-server/express';

const authMiddleware = createAuthMiddleware({
  jwksUri: 'https://auth.example.com/.well-known/jwks.json',
  issuer: 'https://auth.example.com',
  audience: 'my-api',
  cacheTtl: 300000,              // 5 minutes
  extractFrom: 'header',          // 'header' | 'cookie' | 'both'
  cookieName: 'access_token',    // Default cookie name
});

app.use(authMiddleware);
```

### Elysia Configuration

```typescript
import { createAuthPlugin } from '@notoofly/auth-server/elysia';

const authPlugin = createAuthPlugin({
  jwksUri: 'https://auth.example.com/.well-known/jwks.json',
  issuer: 'https://auth.example.com',
  audience: 'my-api',
  cacheTtl: 300000,
  extractFrom: 'header',
  cookieName: 'access_token',
});

app.use(authPlugin);
```

## Client Configuration

### AuthClient Configuration

```typescript
import { NotooflyAuthClient } from '@notoofly/auth-client';

const authClient = new NotooflyAuthClient({
  authApiUrl: 'https://api.example.com',
  language: 'en',
  authApiHeaders: {
    'Content-Type': 'application/json',
    'X-API-Version': 'v1',
  },
  authApiRoutes: {
    auth: {
      signin: '/custom/signin',
      signup: '/custom/signup',
    },
  },
  preAuthToken: {
    onExpired: (sub, type) => {
      console.log(`Pre-auth token expired for ${sub}`);
    },
  },
  accessToken: {
    onExpired: (sub, type) => {
      console.log(`Access token expired for ${sub}`);
    },
  },
});
```

## Environment Variables

### Server Environment

```bash
# Authentication configuration
AUTH_JWKS_URI=https://auth.example.com/.well-known/jwks.json
AUTH_ISSUER=https://auth.example.com
AUTH_AUDIENCE=my-api

# Cache configuration
AUTH_CACHE_TTL=300000

# Token extraction
AUTH_EXTRACT_FROM=header
AUTH_COOKIE_NAME=access_token
```

### Client Environment

```bash
# API configuration
AUTH_API_URL=https://api.example.com
AUTH_API_LANGUAGE=en

# Custom headers
AUTH_API_VERSION=v1
```

## Configuration Examples

### Production Setup

```typescript
// config/auth.ts
export const authConfig = {
  jwksUri: process.env.AUTH_JWKS_URI!,
  issuer: process.env.AUTH_ISSUER!,
  audience: process.env.AUTH_AUDIENCE!,
  cacheTtl: Number(process.env.AUTH_CACHE_TTL) || 300000,
  extractFrom: (process.env.AUTH_EXTRACT_FROM as 'header' | 'cookie' | 'both') || 'header',
  cookieName: process.env.AUTH_COOKIE_NAME || 'access_token',
};
```

### Development Setup

```typescript
// config/auth.dev.ts
export const devAuthConfig = {
  jwksUri: 'http://localhost:3000/.well-known/jwks.json',
  issuer: 'http://localhost:3000',
  audience: 'dev-api',
  cacheTtl: 60000, // 1 minute for development
  extractFrom: 'both',
  cookieName: 'dev_access_token',
};
```

### Multi-Environment Setup

```typescript
// config/auth.ts
const isProduction = process.env.NODE_ENV === 'production';

export const authConfig = {
  jwksUri: isProduction 
    ? 'https://auth.example.com/.well-known/jwks.json'
    : 'http://localhost:3000/.well-known/jwks.json',
  issuer: isProduction 
    ? 'https://auth.example.com'
    : 'http://localhost:3000',
  audience: isProduction ? 'prod-api' : 'dev-api',
  cacheTtl: isProduction ? 300000 : 60000,
  extractFrom: isProduction ? 'header' : 'both',
  cookieName: 'access_token',
};
```

## Security Considerations

### HTTPS Requirements

- **Production**: Always use HTTPS for all authentication endpoints
- **Development**: HTTP is acceptable, but ensure proper CORS setup

### JWKS Caching

- **TTL**: Set appropriate cache TTL (5 minutes recommended for production)
- **Invalidation**: Manual cache invalidation available for key rotation

### Token Extraction

- **Headers**: Use `Authorization: Bearer <token>` header
- **Cookies**: Use HTTP-only, secure cookies for sensitive tokens
- **Both**: Combine both methods for maximum compatibility

## Custom Configuration

### Custom Token Validation

```typescript
import { JwtVerifier } from '@notoofly/auth-server';

const verifier = new JwtVerifier({
  jwksUri: 'https://auth.example.com/.well-known/jwks.json',
  issuer: 'https://auth.example.com',
  audience: 'my-api',
});

// Custom validation logic
async function customValidation(token: string) {
  try {
    const user = await verifier.verifyAccessToken(token);
    
    // Add custom validation
    if (user.email?.endsWith('@company.com')) {
      return user;
    }
    
    throw new Error('Invalid email domain');
  } catch (error) {
    throw new Error(`Custom validation failed: ${error.message}`);
  }
}
```

### Custom Guards

```typescript
import { checkGuard } from '@notoofly/auth-server';

function customGuard(user: AuthUser, options: CustomGuardOptions): boolean {
  // Check standard guard conditions
  if (!checkGuard(user, options)) {
    return false;
  }
  
  // Add custom logic
  if (options.department && !user.department?.includes(options.department)) {
    return false;
  }
  
  return true;
}

interface CustomGuardOptions extends GuardOptions {
  readonly department?: string;
  readonly location?: string;
}
```
