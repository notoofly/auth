# Security Best Practices

Implement secure authentication practices to protect your application and users.

## Token Security

### JWT Token Handling

#### Use Secure Token Storage

```typescript
// ✅ Good: HTTP-only cookies for server-side
app.use(session({
  name: 'session',
  secret: process.env.SESSION_SECRET,
  cookie: {
    secure: true,        // HTTPS only
    httpOnly: true,      // Not accessible via JavaScript
    sameSite: 'strict',  // CSRF protection
    maxAge: 15 * 60 * 1000, // 15 minutes
  }
}));

// ❌ Bad: localStorage for sensitive tokens
localStorage.setItem('token', jwtToken); // Vulnerable to XSS
```

#### Token Rotation

```typescript
// Implement short-lived access tokens with refresh tokens
const tokenConfig = {
  accessTokenExpiry: 15 * 60, // 15 minutes
  refreshTokenExpiry: 7 * 24 * 60 * 60, // 7 days
  rotationEnabled: true,
};

// Rotate refresh tokens on each use
app.post('/token/refresh', async (req, res) => {
  const { refreshToken } = req.body;
  
  // Validate and consume old refresh token
  const user = await validateRefreshToken(refreshToken);
  
  // Issue new tokens
  const newTokens = await generateTokens(user);
  
  // Invalidate old refresh token
  await invalidateRefreshToken(refreshToken);
  
  res.json(newTokens);
});
```

#### Token Expiration

```typescript
// Configure appropriate token lifetimes
const tokenConfig = {
  // Access tokens: Short-lived for security
  accessTokenExpiry: 15 * 60, // 15 minutes
  
  // Refresh tokens: Longer-lived but with limits
  refreshTokenExpiry: 7 * 24 * 60 * 60, // 7 days
  
  // Reset tokens: Very short-lived
  resetTokenExpiry: 15 * 60, // 15 minutes
  
  // Email verification: Short-lived
  verificationTokenExpiry: 24 * 60 * 60, // 24 hours
};
```

### Secure Headers

```typescript
import helmet from 'helmet';

app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'", "'unsafe-inline'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      imgSrc: ["'self'", "data:", "https:"],
    },
  },
  hsts: {
    maxAge: 31536000, // 1 year
    includeSubDomains: true,
    preload: true,
  },
}));

// Custom security headers
app.use((req, res, next) => {
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('X-XSS-Protection', '1; mode=block');
  res.setHeader('Referrer-Policy', 'strict-origin-when-cross-origin');
  next();
});
```

## JWKS Management

### Key Rotation Strategy

```typescript
// Implement key rotation without downtime
class KeyRotationManager {
  private currentKeys: JsonWebKey[] = [];
  private previousKeys: JsonWebKey[] = [];
  
  async rotateKeys() {
    // Generate new keys
    const newKeys = await this.generateNewKeys();
    
    // Keep old keys for validation of existing tokens
    this.previousKeys = [...this.currentKeys];
    this.currentKeys = newKeys;
    
    // Update JWKS endpoint
    await this.updateJwksEndpoint(this.currentKeys);
    
    // Schedule removal of old keys after token expiry
    setTimeout(() => {
      this.previousKeys = [];
    }, 7 * 24 * 60 * 60 * 1000); // 7 days
  }
  
  async validateToken(token: string) {
    // Try current keys first
    try {
      return await this.verifyWithKeys(token, this.currentKeys);
    } catch (error) {
      // Fall back to previous keys for token rotation
      return await this.verifyWithKeys(token, this.previousKeys);
    }
  }
}
```

### JWKS Endpoint Security

```typescript
// Secure JWKS endpoint with rate limiting
app.get('/.well-known/jwks.json', rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // Limit to 100 requests per window
  message: 'Too many requests to JWKS endpoint',
}), (req, res) => {
  res.setHeader('Cache-Control', 'public, max-age=300'); // 5 minutes
  res.json(jwksKeys);
});

// Use CDN for JWKS in production
const jwksUri = process.env.NODE_ENV === 'production' 
  ? 'https://cdn.example.com/jwks.json'
  : 'https://auth.example.com/.well-known/jwks.json';
```

### JWKS Caching Best Practices

```typescript
// Optimize JWKS caching for performance
const jwksCache = new Map<string, { keys: JsonWebKey[], expires: number }>();

async function getJwksWithCache(uri: string): Promise<JsonWebKey[]> {
  const cached = jwksCache.get(uri);
  const now = Date.now();
  
  if (cached && cached.expires > now) {
    return cached.keys;
  }
  
  // Fetch fresh JWKS
  const response = await fetch(uri);
  const jwks = await response.json();
  
  // Cache with TTL
  jwksCache.set(uri, {
    keys: jwks.keys,
    expires: now + (5 * 60 * 1000), // 5 minutes
  });
  
  return jwks.keys;
}
```

## Environment Security

### Environment Variables

```bash
# ✅ Use environment variables for secrets
AUTH_JWKS_URI=https://auth.example.com/.well-known/jwks.json
AUTH_ISSUER=https://auth.example.com
AUTH_AUDIENCE=my-api
SESSION_SECRET=your-super-secret-key-here
JWT_SECRET=your-jwt-signing-secret

# ❌ Never commit secrets to code
const config = {
  jwtSecret: 'super-secret-key', // BAD!
};
```

### Configuration Validation

```typescript
import Joi from 'joi';

const configSchema = Joi.object({
  AUTH_JWKS_URI: Joi.string().uri().required(),
  AUTH_ISSUER: Joi.string().uri().required(),
  AUTH_AUDIENCE: Joi.string().required(),
  SESSION_SECRET: Joi.string().min(32).required(),
  JWT_SECRET: Joi.string().min(32).required(),
  NODE_ENV: Joi.string().valid('development', 'production', 'test').default('development'),
});

const { error, value: config } = configSchema.validate(process.env);

if (error) {
  throw new Error(`Configuration error: ${error.message}`);
}

export default config;
```

## Input Validation

### Request Validation

```typescript
import { body, validationResult } from 'express-validator';

// Validate authentication requests
app.post('/auth/signin', [
  body('email').isEmail().normalizeEmail(),
  body('password').isLength({ min: 8 }).matches(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/),
], (req, res) => {
  const errors = validationResult(req);
  if (!errors.isEmpty()) {
    return res.status(400).json({
      success: false,
      error: {
        code: 'VALIDATION_ERROR',
        message: 'Invalid input',
        details: errors.array(),
      },
    });
  }
  
  // Process authentication
});
```

### SQL Injection Prevention

```typescript
// ✅ Use parameterized queries
const user = await db.query(
  'SELECT * FROM users WHERE email = $1 AND password_hash = $2',
  [email, passwordHash]
);

// ❌ Never concatenate user input
const query = `SELECT * FROM users WHERE email = '${email}'`; // DANGEROUS!
```

### XSS Prevention

```typescript
import DOMPurify from 'dompurify';

// Sanitize user input
function sanitizeUserInput(input: string): string {
  return DOMPurify.sanitize(input, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong'],
    ALLOWED_ATTR: [],
  });
}

// Escape output in templates
function escapeHtml(unsafe: string): string {
  return unsafe
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#039;');
}
```

## Rate Limiting

### Authentication Rate Limiting

```typescript
import rateLimit from 'express-rate-limit';

// Strict rate limiting for auth endpoints
const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5, // 5 attempts per window
  message: {
    success: false,
    error: {
      code: 'RATE_LIMIT_EXCEEDED',
      message: 'Too many authentication attempts, please try again later',
    },
  },
  standardHeaders: true,
  legacyHeaders: false,
});

// Apply to sensitive endpoints
app.post('/auth/signin', authLimiter);
app.post('/auth/signup', authLimiter);
app.post('/auth/forgot-password', authLimiter);
```

### IP-Based Blocking

```typescript
const suspiciousIPs = new Set<string>();

app.use((req, res, next) => {
  const clientIP = req.ip || req.connection.remoteAddress;
  
  if (suspiciousIPs.has(clientIP)) {
    return res.status(429).json({
      success: false,
      error: {
        code: 'IP_BLOCKED',
        message: 'Access denied',
      },
    });
  }
  
  // Monitor for suspicious activity
  if (isSuspiciousActivity(req)) {
    suspiciousIPs.add(clientIP);
    
    // Auto-unblock after 1 hour
    setTimeout(() => {
      suspiciousIPs.delete(clientIP);
    }, 60 * 60 * 1000);
  }
  
  next();
});
```

## Monitoring and Logging

### Security Event Logging

```typescript
import winston from 'winston';

const securityLogger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()
  ),
  transports: [
    new winston.transports.File({ filename: 'security.log' }),
    new winston.transports.Console(),
  ],
});

// Log security events
function logSecurityEvent(event: string, details: any) {
  securityLogger.info('SECURITY_EVENT', {
    event,
    timestamp: new Date().toISOString(),
    ip: details.ip,
    userAgent: details.userAgent,
    userId: details.userId,
    severity: details.severity || 'medium',
  });
}

// Usage examples
logSecurityEvent('LOGIN_SUCCESS', {
  ip: req.ip,
  userAgent: req.get('User-Agent'),
  userId: user.id,
});

logSecurityEvent('FAILED_LOGIN_ATTEMPT', {
  ip: req.ip,
  userAgent: req.get('User-Agent'),
  email: req.body.email,
  severity: 'high',
});
```

### Anomaly Detection

```typescript
class SecurityMonitor {
  private failedAttempts = new Map<string, number>();
  private suspiciousPatterns = new Map<string, number>();
  
  recordFailedAttempt(identifier: string) {
    const count = this.failedAttempts.get(identifier) || 0;
    this.failedAttempts.set(identifier, count + 1);
    
    // Alert on multiple failed attempts
    if (count >= 5) {
      this.alertSuspiciousActivity('MULTIPLE_FAILED_ATTEMPTS', {
        identifier,
        count: count + 1,
      });
    }
  }
  
  detectAnomalies(req: Request) {
    const patterns = [
      this.detectBruteForce(req),
      this.detectUnusualUserAgent(req),
      this.detectRapidRequests(req),
    ];
    
    return patterns.some(Boolean);
  }
  
  private detectBruteForce(req: Request): boolean {
    const ip = req.ip;
    const attempts = this.failedAttempts.get(ip) || 0;
    return attempts > 10;
  }
  
  private detectUnusualUserAgent(req: Request): boolean {
    const userAgent = req.get('User-Agent') || '';
    return userAgent.length < 10 || userAgent.includes('bot');
  }
  
  private detectRapidRequests(req: Request): boolean {
    // Implement rate detection logic
    return false;
  }
}
```

## HTTPS and Transport Security

### HTTPS Enforcement

```typescript
import enforceHTTPS from 'express-sslify';

// Force HTTPS in production
if (process.env.NODE_ENV === 'production') {
  app.use(enforceHTTPS({
    trustProtoHeader: true,
  }));
}

// HSTS for additional security
app.use(helmet.hsts({
  maxAge: 31536000, // 1 year
  includeSubDomains: true,
  preload: true,
}));
```

### Certificate Management

```typescript
// Automatic certificate renewal
import { createServer } from 'https';
import { readFileSync } from 'fs';

function createSecureServer(app: Express) {
  if (process.env.NODE_ENV === 'production') {
    // Use Let's Encrypt certificates
    const options = {
      key: readFileSync('/etc/letsencrypt/live/example.com/privkey.pem'),
      cert: readFileSync('/etc/letsencrypt/live/example.com/fullchain.pem'),
    };
    
    return createServer(options, app);
  } else {
    // Development with self-signed certs
    return require('https').createServer({
      key: readFileSync('localhost-key.pem'),
      cert: readFileSync('localhost.pem'),
    }, app);
  }
}
```

## Database Security

### Password Hashing

```typescript
import bcrypt from 'bcrypt';

async function hashPassword(password: string): Promise<string> {
  const saltRounds = 12;
  return await bcrypt.hash(password, saltRounds);
}

async function verifyPassword(password: string, hash: string): Promise<boolean> {
  return await bcrypt.compare(password, hash);
}

// Usage
const hashedPassword = await hashPassword(userPassword);
const isValid = await verifyPassword(inputPassword, hashedPassword);
```

### Sensitive Data Encryption

```typescript
import crypto from 'crypto';

class DataEncryption {
  private readonly algorithm = 'aes-256-gcm';
  private readonly secretKey = crypto.scryptSync(process.env.ENCRYPTION_KEY!, 'salt', 32);
  
  encrypt(text: string): { encrypted: string; iv: string; tag: string } {
    const iv = crypto.randomBytes(16);
    const cipher = crypto.createCipher(this.algorithm, this.secretKey);
    cipher.setAAD(Buffer.from('additional-data'));
    
    let encrypted = cipher.update(text, 'utf8', 'hex');
    encrypted += cipher.final('hex');
    
    const tag = cipher.getAuthTag();
    
    return {
      encrypted,
      iv: iv.toString('hex'),
      tag: tag.toString('hex'),
    };
  }
  
  decrypt(encryptedData: { encrypted: string; iv: string; tag: string }): string {
    const decipher = crypto.createDecipher(this.algorithm, this.secretKey);
    decipher.setAAD(Buffer.from('additional-data'));
    decipher.setAuthTag(Buffer.from(encryptedData.tag, 'hex'));
    
    let decrypted = decipher.update(encryptedData.encrypted, 'hex', 'utf8');
    decrypted += decipher.final('utf8');
    
    return decrypted;
  }
}
```

## Common Security Pitfalls

### What to Avoid

```typescript
// ❌ Don't store sensitive data in JWT payload
const token = jwt.sign({
  userId: user.id,
  email: user.email,
  password: user.password, // NEVER include passwords
  ssn: user.ssn,          // NEVER include PII
}, secret);

// ❌ Don't use weak secrets
const weakSecret = 'password123'; // BAD!
const strongSecret = crypto.randomBytes(32).toString('hex'); // GOOD!

// ❌ Don't ignore certificate validation in development
process.env.NODE_TLS_REJECT_UNAUTHORIZED = '0'; // DANGEROUS!

// ❌ Don't disable security features for convenience
app.disable('etag'); // Don't disable security features
```

### Security Checklist

- [ ] HTTPS enforced in production
- [ ] Secure cookie settings configured
- [ ] Rate limiting implemented
- [ ] Input validation on all endpoints
- [ ] SQL injection protection
- [ ] XSS prevention measures
- [ ] CSRF protection enabled
- [ ] Security headers configured
- [ ] Password hashing with proper salt
- [ ] JWT tokens have appropriate expiration
- [ ] JWKS endpoint secured and cached
- [ ] Security event logging implemented
- [ ] Regular security audits scheduled
- [ ] Dependencies kept up to date
- [ ] Environment variables properly secured
