# JWT Verification

Core JWT verification functionality with JWKS caching and automatic key rotation.

## JwtVerifier Class

The `JwtVerifier` class provides secure JWT token verification with JWKS (JSON Web Key Set) support.

### Constructor

```typescript
import { JwtVerifier } from '@notoofly/auth-server';

const verifier = new JwtVerifier({
  jwksUri: 'https://auth.example.com/.well-known/jwks.json',
  issuer: 'https://auth.example.com',
  audience: 'my-api',
  cacheTtl: 300000, // Optional: 5 minutes default
});
```

### Configuration Options

| Option | Type | Required | Default | Description |
|--------|------|----------|---------|-------------|
| `jwksUri` | `string` | ✅ | - | JWKS endpoint URL |
| `issuer` | `string` | ✅ | - | Expected token issuer |
| `audience` | `string` | ✅ | - | Expected token audience |
| `cacheTtl` | `number` | ❌ | `300000` | Cache TTL in milliseconds |

### Methods

#### verifyAccessToken(token: string)

Verify a JWT access token and return the authenticated user.

```typescript
try {
  const user = await verifier.verifyAccessToken(token);
  console.log('Authenticated user:', user);
} catch (error) {
  console.error('Invalid token:', error.message);
}
```

**Returns:** `Promise<AuthUser>`

**Throws:** `Error` if token is invalid, expired, or verification fails.

#### getUserFromToken(token: string)

Alias for `verifyAccessToken()` - extracts user information from token.

```typescript
const user = await verifier.getUserFromToken(token);
```

## AuthUser Interface

The user object returned by verification methods:

```typescript
interface AuthUser {
  readonly sub: string;           // Subject (user ID)
  readonly email?: string;        // User email
  readonly roles: readonly string[];     // User roles
  readonly permissions: readonly string[]; // User permissions
  readonly iat: number;           // Issued at timestamp
  readonly exp: number;           // Expiration timestamp
  readonly iss: string;           // Issuer
  readonly aud: string;           // Audience
}
```

## JWKS Caching

The verifier implements intelligent caching to improve performance:

### Automatic Caching

- **In-memory storage** of JWKS keys
- **Configurable TTL** for cache expiration
- **Race-safe fetching** prevents duplicate requests
- **Automatic refresh** when cache expires

### Cache Management

```typescript
// Cache is automatically managed
const verifier = new JwtVerifier({
  jwksUri: 'https://auth.example.com/.well-known/jwks.json',
  issuer: 'https://auth.example.com',
  audience: 'my-api',
  cacheTtl: 600000, // 10 minutes
});

// First call fetches from JWKS endpoint
const user1 = await verifier.verifyAccessToken(token1);

// Subsequent calls use cached keys
const user2 = await verifier.verifyAccessToken(token2);
```

## Supported Algorithms

The verifier supports the following JWT algorithms:

- **RS256** - RSA PKCS#1 signature with SHA-256
- **ES256** - ECDSA using P-256 and SHA-256

## Token Validation

The verifier performs comprehensive token validation:

### Standard Claims

- **`exp`** - Expiration time (must be in the future)
- **`iat`** - Issued at time (must be in the past)
- **`iss`** - Issuer (must match configured issuer)
- **`aud`** - Audience (must match configured audience)
- **`nbf`** - Not before (if present, must be in the past)

### Custom Claims

The verifier extracts and maps custom claims:

```typescript
// JWT payload
{
  "sub": "user-123",
  "email": "user@example.com",
  "roles": ["user", "admin"],
  "permissions": ["read:posts", "write:posts"],
  "department": "engineering"
}

// Mapped to AuthUser
{
  sub: "user-123",
  email: "user@example.com",
  roles: ["user", "admin"],
  permissions: ["read:posts", "write:posts"],
  // ... standard claims
}
```

## Error Handling

The verifier provides detailed error messages for debugging:

```typescript
try {
  const user = await verifier.verifyAccessToken(token);
} catch (error) {
  if (error.message.includes('expired')) {
    // Handle expired token
  } else if (error.message.includes('invalid signature')) {
    // Handle invalid signature
  } else if (error.message.includes('not found')) {
    // Handle missing key in JWKS
  }
}
```

### Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `Token missing key ID (kid)` | JWT header missing `kid` claim | Ensure tokens include `kid` in header |
| `Key with ID {kid} not found` | Key not in JWKS | Check JWKS endpoint or key rotation |
| `JWT verification failed` | Invalid signature or claims | Verify token integrity and claims |
| `HTTP {status}` error | JWKS endpoint unavailable | Check network and endpoint availability |

## Performance Considerations

### Cache Optimization

- **Set appropriate TTL** based on key rotation frequency
- **Monitor cache hit rates** in production
- **Consider CDN** for JWKS endpoint in high-traffic scenarios

### Memory Usage

- **Cache size** is proportional to number of keys in JWKS
- **Automatic cleanup** when cache expires
- **Minimal memory footprint** for typical use cases

## Advanced Usage

### Custom Validation

```typescript
class CustomVerifier extends JwtVerifier {
  async verifyAccessToken(token: string): Promise<AuthUser> {
    const user = await super.verifyAccessToken(token);
    
    // Add custom validation
    if (!user.email?.endsWith('@company.com')) {
      throw new Error('Invalid email domain');
    }
    
    return user;
  }
}
```

### Multiple Issuers

```typescript
const verifiers = {
  api1: new JwtVerifier({
    jwksUri: 'https://api1.example.com/.well-known/jwks.json',
    issuer: 'https://api1.example.com',
    audience: 'api1',
  }),
  api2: new JwtVerifier({
    jwksUri: 'https://api2.example.com/.well-known/jwks.json',
    issuer: 'https://api2.example.com',
    audience: 'api2',
  }),
};

async function verifyToken(token: string, api: 'api1' | 'api2') {
  return await verifiers[api].verifyAccessToken(token);
}
```
