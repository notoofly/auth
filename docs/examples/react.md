# React SPA Example

Complete example of a React Single Page Application using Notoofly Auth.

## Setup

```bash
npm create react-app my-app --template typescript
cd my-app
npm install @notoofly/auth-client react-router-dom
```

## Project Structure

```
src/
├── components/
│   ├── AuthGuard.tsx
│   ├── Layout.tsx
│   ├── Navigation.tsx
│   └── ProtectedRoute.tsx
├── pages/
│   ├── HomePage.tsx
│   ├── LoginPage.tsx
│   ├── DashboardPage.tsx
│   ├── AdminPage.tsx
│   └── ProfilePage.tsx
├── hooks/
│   ├── useAuth.ts
│   └── usePermissions.ts
├── services/
│   └── auth.ts
├── types/
│   └── auth.ts
└── App.tsx
```

## Authentication Service

```typescript
// src/services/auth.ts
import { NotooflyAuthClient } from '@notoofly/auth-client';

export const authClient = new NotooflyAuthClient({
  authApiUrl: process.env.REACT_APP_API_URL || 'http://localhost:3001',
  language: 'en',
  authApiHeaders: {
    'Content-Type': 'application/json',
  },
  preAuthToken: {
    onExpired: (sub, type) => {
      console.log(`Pre-auth token expired for user ${sub}`);
      // Redirect to login or refresh token
    },
  },
  accessToken: {
    onExpired: (sub, type) => {
      console.log(`Access token expired for user ${sub}`);
      // Handle token refresh
    },
  },
});

export interface LoginCredentials {
  email: string;
  password: string;
}

export interface RegisterCredentials {
  email: string;
  password: string;
  confirmPassword: string;
}

export class AuthService {
  async signIn(credentials: LoginCredentials) {
    try {
      const response = await authClient.signIn(credentials);
      return response;
    } catch (error) {
      throw new Error('Login failed');
    }
  }

  async signUp(credentials: RegisterCredentials) {
    try {
      const response = await authClient.signUp(credentials);
      return response;
    } catch (error) {
      throw new Error('Registration failed');
    }
  }

  async signOut() {
    try {
      await authClient.logout();
    } catch (error) {
      console.error('Logout error:', error);
    }
  }

  async refreshToken() {
    try {
      return await authClient.refreshToken();
    } catch (error) {
      throw new Error('Token refresh failed');
    }
  }

  isAuthenticated() {
    return authClient.isAuthenticated();
  }

  getCurrentUser() {
    return authClient.getCurrentUser();
  }

  getAccessToken() {
    return authClient.getAccessToken();
  }
}

export const authService = new AuthService();
```

## Custom Hooks

```typescript
// src/hooks/useAuth.ts
import { useState, useEffect } from 'react';
import { authService } from '../services/auth';

export function useAuth() {
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  const [isLoading, setIsLoading] = useState(true);
  const [user, setUser] = useState<any>(null);

  useEffect(() => {
    const checkAuth = async () => {
      try {
        if (authService.isAuthenticated()) {
          const profile = await authClient.getProfile();
          setUser(profile.data);
          setIsAuthenticated(true);
        } else {
          setUser(null);
          setIsAuthenticated(false);
        }
      } catch (error) {
        console.error('Auth check failed:', error);
        setUser(null);
        setIsAuthenticated(false);
      } finally {
        setIsLoading(false);
      }
    };

    checkAuth();
  }, []);

  const login = async (credentials: { email: string; password: string }) => {
    try {
      const response = await authService.signIn(credentials);
      if (response.success) {
        const profile = await authClient.getProfile();
        setUser(profile.data);
        setIsAuthenticated(true);
        return response;
      }
      throw new Error(response.error?.message || 'Login failed');
    } catch (error) {
      throw error;
    }
  };

  const logout = async () => {
    try {
      await authService.signOut();
      setUser(null);
      setIsAuthenticated(false);
    } catch (error) {
      console.error('Logout error:', error);
    }
  };

  return {
    isAuthenticated,
    isLoading,
    user,
    login,
    logout,
  };
}
```

```typescript
// src/hooks/usePermissions.ts
import { useGuard } from '@notoofly/auth-client/react';

export function usePermissions(requiredPermissions?: string[]) {
  const { 
    user, 
    isLoading, 
    hasPermission, 
    checkGuard 
  } = useGuard();

  const hasAllPermissions = requiredPermissions 
    ? requiredPermissions.every(hasPermission)
    : true;

  const hasAnyPermission = requiredPermissions 
    ? requiredPermissions.some(hasPermission)
    : true;

  const canAccess = requiredPermissions
    ? checkGuard({ permissions: requiredPermissions })
    : true;

  return {
    user,
    isLoading,
    hasPermission,
    hasAllPermissions,
    hasAnyPermission,
    canAccess,
  };
}

export function useRoles(requiredRoles?: string[]) {
  const { 
    user, 
    isLoading, 
    hasRole, 
    checkGuard 
  } = useGuard();

  const hasAllRoles = requiredRoles 
    ? requiredRoles.every(hasRole)
    : true;

  const hasAnyRole = requiredRoles 
    ? requiredRoles.some(hasRole)
    : true;

  const canAccess = requiredRoles
    ? checkGuard({ roles: requiredRoles })
    : true;

  return {
    user,
    isLoading,
    hasRole,
    hasAllRoles,
    hasAnyRole,
    canAccess,
  };
}
```

## Authentication Components

```typescript
// src/components/AuthGuard.tsx
import React from 'react';
import { AuthGuard as BaseAuthGuard, useGuard } from '@notoofly/auth-client/react';
import { authService } from '../services/auth';
import { LoadingSpinner } from './LoadingSpinner';

interface AuthGuardProps {
  children: React.ReactNode;
  roles?: string[];
  permissions?: string[];
  fallback?: React.ReactNode;
}

export function AuthGuard({ children, roles, permissions, fallback }: AuthGuardProps) {
  return (
    <BaseAuthGuard 
      client={authService.client}
      roles={roles}
      permissions={permissions}
      fallback={fallback || <DefaultFallback />}
    >
      {children}
    </BaseAuthGuard>
  );
}

function DefaultFallback() {
  return (
    <div className="flex items-center justify-center min-h-screen">
      <div className="text-center">
        <LoadingSpinner />
        <p className="mt-4 text-gray-600">Checking authentication...</p>
      </div>
    </div>
  );
}
```

```typescript
// src/components/ProtectedRoute.tsx
import React from 'react';
import { Navigate } from 'react-router-dom';
import { AuthGuard } from './AuthGuard';

interface ProtectedRouteProps {
  children: React.ReactNode;
  roles?: string[];
  permissions?: string[];
  redirectTo?: string;
}

export function ProtectedRoute({ 
  children, 
  roles, 
  permissions, 
  redirectTo = '/login' 
}: ProtectedRouteProps) {
  return (
    <AuthGuard 
      roles={roles}
      permissions={permissions}
      fallback={<Navigate to={redirectTo} replace />}
    >
      {children}
    </AuthGuard>
  );
}
```

```typescript
// src/components/Navigation.tsx
import React from 'react';
import { Link, useLocation } from 'react-router-dom';
import { useAuth } from '../hooks/useAuth';
import { useRoles } from '../hooks/usePermissions';

export function Navigation() {
  const { isAuthenticated, user, logout } = useAuth();
  const { hasRole } = useRoles(['admin']);
  const location = useLocation();

  if (!isAuthenticated) {
    return (
      <nav className="bg-white shadow">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="flex justify-between h-16">
            <div className="flex items-center">
              <Link to="/" className="text-xl font-bold text-gray-900">
                MyApp
              </Link>
            </div>
            <div className="flex items-center space-x-4">
              <Link 
                to="/login" 
                className={`px-3 py-2 rounded-md text-sm font-medium ${
                  location.pathname === '/login'
                    ? 'bg-blue-500 text-white'
                    : 'text-gray-700 hover:bg-gray-100'
                }`}
              >
                Login
              </Link>
              <Link 
                to="/register"
                className="px-3 py-2 rounded-md text-sm font-medium text-gray-700 hover:bg-gray-100"
              >
                Register
              </Link>
            </div>
          </div>
        </div>
      </nav>
    );
  }

  return (
    <nav className="bg-white shadow">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="flex justify-between h-16">
          <div className="flex items-center">
            <Link to="/" className="text-xl font-bold text-gray-900">
              MyApp
            </Link>
            <div className="hidden md:flex ml-10 space-x-4">
              <Link 
                to="/dashboard"
                className={`px-3 py-2 rounded-md text-sm font-medium ${
                  location.pathname === '/dashboard'
                    ? 'bg-blue-500 text-white'
                    : 'text-gray-700 hover:bg-gray-100'
                }`}
              >
                Dashboard
              </Link>
              <Link 
                to="/profile"
                className={`px-3 py-2 rounded-md text-sm font-medium ${
                  location.pathname === '/profile'
                    ? 'bg-blue-500 text-white'
                    : 'text-gray-700 hover:bg-gray-100'
                }`}
              >
                Profile
              </Link>
              {hasRole && (
                <Link 
                  to="/admin"
                  className={`px-3 py-2 rounded-md text-sm font-medium ${
                    location.pathname === '/admin'
                      ? 'bg-red-500 text-white'
                      : 'text-gray-700 hover:bg-gray-100'
                  }`}
                >
                  Admin
                </Link>
              )}
            </div>
          </div>
          <div className="flex items-center space-x-4">
            <span className="text-sm text-gray-700">
              {user?.email}
            </span>
            <button
              onClick={logout}
              className="px-3 py-2 rounded-md text-sm font-medium text-gray-700 hover:bg-gray-100"
            >
              Logout
            </button>
          </div>
        </div>
      </div>
    </nav>
  );
}
```

## Page Components

```typescript
// src/pages/LoginPage.tsx
import React, { useState } from 'react';
import { Link, Navigate } from 'react-router-dom';
import { useAuth } from '../hooks/useAuth';

export function LoginPage() {
  const { isAuthenticated, login } = useAuth();
  const [formData, setFormData] = useState({
    email: '',
    password: '',
  });
  const [error, setError] = useState('');
  const [isLoading, setIsLoading] = useState(false);

  if (isAuthenticated) {
    return <Navigate to="/dashboard" replace />;
  }

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setError('');
    setIsLoading(true);

    try {
      await login(formData);
    } catch (error) {
      setError(error instanceof Error ? error.message : 'Login failed');
    } finally {
      setIsLoading(false);
    }
  };

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setFormData(prev => ({
      ...prev,
      [e.target.name]: e.target.value,
    }));
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50 py-12 px-4 sm:px-6 lg:px-8">
      <div className="max-w-md w-full space-y-8">
        <div>
          <h2 className="mt-6 text-center text-3xl font-extrabold text-gray-900">
            Sign in to your account
          </h2>
        </div>
        <form className="mt-8 space-y-6" onSubmit={handleSubmit}>
          {error && (
            <div className="bg-red-100 border border-red-400 text-red-700 px-4 py-3 rounded">
              {error}
            </div>
          )}
          <div className="rounded-md shadow-sm -space-y-px">
            <div>
              <label htmlFor="email" className="sr-only">
                Email address
              </label>
              <input
                id="email"
                name="email"
                type="email"
                autoComplete="email"
                required
                className="appearance-none rounded-none relative block w-full px-3 py-2 border border-gray-300 placeholder-gray-500 text-gray-900 rounded-t-md focus:outline-none focus:ring-blue-500 focus:border-blue-500 focus:z-10 sm:text-sm"
                placeholder="Email address"
                value={formData.email}
                onChange={handleChange}
              />
            </div>
            <div>
              <label htmlFor="password" className="sr-only">
                Password
              </label>
              <input
                id="password"
                name="password"
                type="password"
                autoComplete="current-password"
                required
                className="appearance-none rounded-none relative block w-full px-3 py-2 border border-gray-300 placeholder-gray-500 text-gray-900 rounded-b-md focus:outline-none focus:ring-blue-500 focus:border-blue-500 focus:z-10 sm:text-sm"
                placeholder="Password"
                value={formData.password}
                onChange={handleChange}
              />
            </div>
          </div>

          <div>
            <button
              type="submit"
              disabled={isLoading}
              className="group relative w-full flex justify-center py-2 px-4 border border-transparent text-sm font-medium rounded-md text-white bg-blue-600 hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500 disabled:opacity-50"
            >
              {isLoading ? 'Signing in...' : 'Sign in'}
            </button>
          </div>

          <div className="text-center">
            <Link 
              to="/register"
              className="font-medium text-blue-600 hover:text-blue-500"
            >
              Don't have an account? Sign up
            </Link>
          </div>
        </form>
      </div>
    </div>
  );
}
```

```typescript
// src/pages/DashboardPage.tsx
import React from 'react';
import { useGuard } from '@notoofly/auth-client/react';

export function DashboardPage() {
  const { user, isLoading, hasPermission } = useGuard();

  if (isLoading) {
    return <div>Loading...</div>;
  }

  return (
    <div className="max-w-7xl mx-auto py-6 sm:px-6 lg:px-8">
      <div className="px-4 py-6 sm:px-0">
        <h1 className="text-2xl font-bold text-gray-900">Dashboard</h1>
        <p className="mt-2 text-gray-600">
          Welcome back, {user?.email}!
        </p>

        <div className="mt-8 grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3">
          <div className="bg-white overflow-hidden shadow rounded-lg">
            <div className="p-5">
              <div className="flex items-center">
                <div className="flex-shrink-0">
                  <div className="h-6 w-6 bg-blue-500 rounded-full"></div>
                </div>
                <div className="ml-5 w-0 flex-1">
                  <dl>
                    <dt className="text-sm font-medium text-gray-500 truncate">
                      Your Role
                    </dt>
                    <dd className="text-lg font-medium text-gray-900">
                      {user?.roles?.join(', ') || 'No roles'}
                    </dd>
                  </dl>
                </div>
              </div>
            </div>
          </div>

          <div className="bg-white overflow-hidden shadow rounded-lg">
            <div className="p-5">
              <div className="flex items-center">
                <div className="flex-shrink-0">
                  <div className="h-6 w-6 bg-green-500 rounded-full"></div>
                </div>
                <div className="ml-5 w-0 flex-1">
                  <dl>
                    <dt className="text-sm font-medium text-gray-500 truncate">
                      Permissions
                    </dt>
                    <dd className="text-lg font-medium text-gray-900">
                      {user?.permissions?.length || 0} permissions
                    </dd>
                  </dl>
                </div>
              </div>
            </div>
          </div>

          {hasPermission('content:read') && (
            <div className="bg-white overflow-hidden shadow rounded-lg">
              <div className="p-5">
                <div className="flex items-center">
                  <div className="flex-shrink-0">
                    <div className="h-6 w-6 bg-purple-500 rounded-full"></div>
                  </div>
                  <div className="ml-5 w-0 flex-1">
                    <dl>
                      <dt className="text-sm font-medium text-gray-500 truncate">
                        Content Access
                      </dt>
                      <dd className="text-lg font-medium text-gray-900">
                        Granted
                      </dd>
                    </dl>
                  </div>
                </div>
              </div>
            </div>
          )}
        </div>

        <div className="mt-8">
          <h2 className="text-lg font-medium text-gray-900">Quick Actions</h2>
          <div className="mt-4 grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">
            {hasPermission('content:create') && (
              <button className="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700">
                Create Content
              </button>
            )}
            {hasPermission('user:read') && (
              <button className="bg-green-600 text-white px-4 py-2 rounded hover:bg-green-700">
                View Users
              </button>
            )}
            <button className="bg-gray-600 text-white px-4 py-2 rounded hover:bg-gray-700">
              View Profile
            </button>
          </div>
        </div>
      </div>
    </div>
  );
}
```

```typescript
// src/pages/AdminPage.tsx
import React from 'react';
import { useGuard } from '@notoofly/auth-client/react';

export function AdminPage() {
  const { user, isLoading, hasPermission } = useGuard();

  if (isLoading) {
    return <div>Loading...</div>;
  }

  return (
    <div className="max-w-7xl mx-auto py-6 sm:px-6 lg:px-8">
      <div className="px-4 py-6 sm:px-0">
        <h1 className="text-2xl font-bold text-gray-900">Admin Panel</h1>
        <p className="mt-2 text-gray-600">
          Admin dashboard for {user?.email}
        </p>

        <div className="mt-8">
          <h2 className="text-lg font-medium text-gray-900 mb-4">Administrative Actions</h2>
          <div className="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">
            {hasPermission('user:manage') && (
              <button className="bg-red-600 text-white px-4 py-2 rounded hover:bg-red-700">
                Manage Users
              </button>
            )}
            {hasPermission('system:config') && (
              <button className="bg-yellow-600 text-white px-4 py-2 rounded hover:bg-yellow-700">
                System Configuration
              </button>
            )}
            {hasPermission('audit:read') && (
              <button className="bg-purple-600 text-white px-4 py-2 rounded hover:bg-purple-700">
                View Audit Logs
              </button>
            )}
          </div>
        </div>

        <div className="mt-8">
          <h2 className="text-lg font-medium text-gray-900 mb-4">User Information</h2>
          <div className="bg-white shadow overflow-hidden sm:rounded-lg">
            <table className="min-w-full divide-y divide-gray-200">
              <tbody className="bg-white divide-y divide-gray-200">
                <tr>
                  <td className="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-900">
                    User ID
                  </td>
                  <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                    {user?.sub}
                  </td>
                </tr>
                <tr>
                  <td className="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-900">
                    Email
                  </td>
                  <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                    {user?.email}
                  </td>
                </tr>
                <tr>
                  <td className="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-900">
                    Roles
                  </td>
                  <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                    {user?.roles?.join(', ') || 'None'}
                  </td>
                </tr>
                <tr>
                  <td className="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-900">
                    Permissions
                  </td>
                  <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                    <div className="flex flex-wrap gap-1">
                      {user?.permissions?.map((permission: string) => (
                        <span 
                          key={permission}
                          className="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-blue-100 text-blue-800"
                        >
                          {permission}
                        </span>
                      ))}
                    </div>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </div>
  );
}
```

## Main App Component

```typescript
// src/App.tsx
import React from 'react';
import { BrowserRouter as Router, Routes, Route, Navigate } from 'react-router-dom';
import { AuthGuard } from './components/AuthGuard';
import { ProtectedRoute } from './components/ProtectedRoute';
import { Navigation } from './components/Navigation';
import { LoginPage } from './pages/LoginPage';
import { DashboardPage } from './pages/DashboardPage';
import { AdminPage } from './pages/AdminPage';
import { ProfilePage } from './pages/ProfilePage';
import { HomePage } from './pages/HomePage';

function App() {
  return (
    <Router>
      <div className="min-h-screen bg-gray-50">
        <Navigation />
        <Routes>
          <Route path="/" element={<HomePage />} />
          <Route path="/login" element={<LoginPage />} />
          
          <Route 
            path="/dashboard" 
            element={
              <ProtectedRoute>
                <DashboardPage />
              </ProtectedRoute>
            } 
          />
          
          <Route 
            path="/profile" 
            element={
              <ProtectedRoute permissions={['profile:read']}>
                <ProfilePage />
              </ProtectedRoute>
            } 
          />
          
          <Route 
            path="/admin" 
            element={
              <ProtectedRoute roles={['admin']}>
                <AdminPage />
              </ProtectedRoute>
            } 
          />
          
          <Route path="*" element={<Navigate to="/" replace />} />
        </Routes>
      </div>
    </Router>
  );
}

export default App;
```

## Environment Configuration

```bash
# .env
REACT_APP_API_URL=http://localhost:3001
REACT_APP_ENVIRONMENT=development
```

## Package.json Scripts

```json
{
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject",
    "lint": "eslint src --ext .ts,.tsx",
    "type-check": "tsc --noEmit"
  }
}
```

## Testing

```typescript
// src/components/__tests__/AuthGuard.test.tsx
import { render, screen } from '@testing-library/react';
import { AuthGuard } from '../AuthGuard';
import { authService } from '../../services/auth';

// Mock the auth service
jest.mock('../../services/auth', () => ({
  authService: {
    client: {
      isAuthenticated: jest.fn(),
      getProfile: jest.fn(),
    },
  },
}));

describe('AuthGuard', () => {
  it('renders children when authenticated', async () => {
    (authService.client.isAuthenticated as jest.Mock).mockReturnValue(true);
    (authService.client.getProfile as jest.Mock).mockResolvedValue({
      data: { email: 'test@example.com', roles: ['user'] }
    });

    render(
      <AuthGuard client={authService.client}>
        <div>Protected Content</div>
      </AuthGuard>
    );

    expect(await screen.findByText('Protected Content')).toBeInTheDocument();
  });

  it('renders fallback when not authenticated', () => {
    (authService.client.isAuthenticated as jest.Mock).mockReturnValue(false);
    
    render(
      <AuthGuard 
        client={authService.client}
        fallback={<div>Access Denied</div>}
      >
        <div>Protected Content</div>
      </AuthGuard>
    );

    expect(screen.getByText('Access Denied')).toBeInTheDocument();
  });
});
```

## Key Features Demonstrated

- **Authentication**: Login/logout functionality with token management
- **Route Protection**: Protected routes with role and permission checks
- **Role-Based Access**: Admin-only components and routes
- **Permission-Based Access**: Fine-grained permission checking
- **Custom Hooks**: Reusable authentication and permission hooks
- **Error Handling**: User-friendly error messages and loading states
- **Navigation**: Dynamic navigation based on authentication state
- **Type Safety**: Full TypeScript support with proper typing
- **Testing**: Component testing with Jest and React Testing Library
