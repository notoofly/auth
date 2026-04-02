# Getting Started

Get started with Notoofly Auth using the starter repository or individual packages.

## Option 1: Quick Start with Starter Repository

The fastest way to get started is using the `notoofly-auth-starter` repository.

### Clone Starter Repository

```bash
git clone https://github.com/notoofly/auth-starter.git my-auth-app
cd my-auth-app
```

### Start with Docker Compose

The starter repository includes a complete development environment with Docker Compose:

```bash
# Start all services (auth server, database, etc.)
docker-compose up -d

# View logs
docker-compose logs -f

# Stop all services
docker-compose down
```

### What's Included

The starter repository provides:
- **Auth Server**: Pre-configured authentication server
- **Database**: PostgreSQL with migrations
- **Redis**: For caching and sessions
- **Admin Panel**: Web interface for user management
- **API Documentation**: OpenAPI/Swagger documentation
- **Development Tools**: Hot reload, debugging, etc.

### Access Points

After starting with Docker Compose, you can access:

- **Auth API**: http://localhost:3000
- **Admin Panel**: http://localhost:3001
- **API Documentation**: http://localhost:3000/docs
- **Database**: localhost:5432
- **Redis**: localhost:6379

## Option 2: Manual Setup with Individual Packages

For more control, install packages individually in your existing project.

### Server Installation

For server-side JWT verification and middleware:

::: code-group

```bash [npm]
npm install @notoofly/auth-server
```

```bash [yarn]
yarn add @notoofly/auth-server
```

```bash [pnpm]
pnpm add @notoofly/auth-server
```

```bash [bun]
bun add @notoofly/auth-server
```

:::

### Client Installation

For client-side components and guards:

::: code-group

```bash [npm]
npm install @notoofly/auth-client
```

```bash [yarn]
yarn add @notoofly/auth-client
```

```bash [pnpm]
pnpm add @notoofly/auth-client
```

```bash [bun]
bun add @notoofly/auth-client
```

:::

## Peer Dependencies

### Server Package

The server package has optional peer dependencies for framework integration:

::: code-group

```bash [Express]
npm install express
```

```bash [Elysia]
npm install elysia
```

:::

### Client Package

The client package requires React for component usage:

::: code-group

```bash [npm]
npm install react
```

```bash [yarn]
yarn add react
```

:::

## Development Setup

### Using Starter Repository

```bash
# Clone and start
git clone https://github.com/notoofly/auth-starter.git my-app
cd my-app
docker-compose up -d

# Your development environment is ready!
# The auth server runs on http://localhost:3000
# Your client app can connect to this server
```

### Manual Development

For development or contribution:

```bash
# Clone repositories
git clone https://github.com/notoofly/auth.git
git clone https://github.com/notoofly/auth-server.git
git clone https://github.com/notoofly/auth-client.git

# Install dependencies
npm install

# Build packages
npm run build

# Run tests
npm test
```

## Environment Configuration

### Starter Repository Environment

The starter repository includes a `.env.example` file:

```bash
# Copy the example file
cp .env.example .env

# Edit with your configuration
nano .env
```

Key environment variables:

```bash
# Server Configuration
SERVER_PORT=3000
SERVER_HOST=localhost

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/auth_db

# Redis
REDIS_URL=redis://localhost:6379

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key
JWT_EXPIRES_IN=15m
REFRESH_TOKEN_EXPIRES_IN=7d

# CORS
FRONTEND_URL=http://localhost:3001
```

### Manual Package Configuration

For manual setup, see [Configuration](./configuration.md) for detailed options.

## Next Steps

- **[Quick Start](./quick-start.md)** - Build your first authenticated app
- **[Configuration](./configuration.md)** - Learn about advanced configuration options  
- **[Server Implementation](./server/)** - Explore server-side integration
- **[Client Implementation](./client/)** - Learn about client-side integration
- **[Examples](../examples/)** - View complete implementation examples

## Architecture Overview

### Starter Repository Architecture

```
notoofly-auth-starter/
├── docker-compose.yml          # Development environment
├── server/                    # Auth server (notoofly-auth)
├── database/                  # Database migrations and seeds
├── docker/                    # Docker configurations
├── docs/                      # API documentation
└── scripts/                   # Development scripts
```

### Manual Setup Architecture

```
your-project/
├── server/                    # Your backend application
│   └── src/
│       ├── middleware/          # Auth middleware
│       ├── routes/              # Protected routes
│       └── app.ts               # Main application
├── client/                    # Your frontend application
│   ├── src/
│   │   ├── components/         # React components
│   │   ├── hooks/             # Custom hooks
│   │   └── App.tsx            # Main application
│   └── package.json
└── package.json               # Root dependencies
```

## Need Help?

- 📖 [Documentation](../)
- 🐛 [Report Issues](https://github.com/notoofly/auth/issues)
- 💬 [Discussions](https://github.com/notoofly/auth/discussions)
- 🚀 [Starter Repository](https://github.com/notoofly/auth-starter)
