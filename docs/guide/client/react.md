# React Components

Client-side authentication components and hooks for React applications.

## Installation

```bash
npm install @notoofly/auth-client react
```

## AuthGuard Component

The `AuthGuard` component provides authentication context and role/permission-based protection.

### Basic Usage

```tsx
import { AuthGuard } from '@notoofly/auth-client/react';
import { NotooflyAuthClient } from '@notoofly/auth-client';

const authClient = new NotooflyAuthClient({
  authApiUrl: 'https://api.example.com',
  language: 'en',
});

function App() {
  return (
    <AuthGuard client={authClient}>
      <MyProtectedComponent />
    </AuthGuard>
  );
}
```

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `client` | `NotooflyAuthClient` | ✅ | Auth client instance |
| `roles` | `readonly string[]` | ❌ | Required roles for access |
| `permissions` | `readonly string[]` | ❌ | Required permissions for access |
| `fallback` | `ReactNode` | ❌ | Fallback UI when unauthorized |
| `children` | `ReactNode` | ✅ | Protected content |

### Role-Based Protection

```tsx
function AdminPanel() {
  return (
    <AuthGuard 
      client={authClient} 
      roles={['admin']}
      fallback={<div>Access denied - Admin only</div>}
    >
      <div>Admin Dashboard</div>
    </AuthGuard>
  );
}
```

### Permission-Based Protection

```tsx
function ContentEditor() {
  return (
    <AuthGuard 
      client={authClient} 
      permissions={['content:write']}
      fallback={<div>You need write permissions</div>}
    >
      <div>Content Editor</div>
    </AuthGuard>
  );
}
```

### Combined Protection

```tsx
function SensitiveArea() {
  return (
    <AuthGuard 
      client={authClient}
      roles={['admin', 'editor']}
      permissions={['sensitive:access']}
      fallback={<div>Insufficient permissions</div>}
    >
      <div>Sensitive Operations</div>
    </AuthGuard>
  );
}
```

## useGuard Hook

The `useGuard` hook provides authentication state and guard functions within an `AuthGuard`.

### Basic Usage

```tsx
import { useGuard } from '@notoofly/auth-client/react';

function UserProfile() {
  const { user, isLoading, isAuthenticated } = useGuard();

  if (isLoading) return <div>Loading...</div>;
  if (!isAuthenticated) return <div>Please sign in</div>;

  return <div>Welcome, {user.email}!</div>;
}
```

### Hook Return Value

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

### Advanced Usage

```tsx
function DynamicContent() {
  const { 
    user, 
    isLoading, 
    hasRole, 
    hasPermission, 
    checkGuard 
  } = useGuard();

  if (isLoading) return <div>Loading...</div>;

  const canEdit = hasPermission('content:edit');
  const isAdmin = hasRole('admin');
  const canManage = checkGuard({ 
    roles: ['editor', 'admin'], 
    permissions: ['content:manage'] 
  });

  return (
    <div>
      {user && <p>Welcome, {user.email}</p>}
      
      {canEdit && <button>Edit Content</button>}
      {isAdmin && <button>Admin Panel</button>}
      {canManage && <button>Manage Settings</button>}
    </div>
  );
}
```

## Authentication Context

The `AuthGuard` creates a React context that provides authentication state to child components.

### Context Value

```typescript
interface GuardContextValue {
  user: AuthUser | null;           // Current user data
  isLoading: boolean;              // Loading state
  isAuthenticated: boolean;        // Authentication status
  hasRole: (role: string) => boolean;
  hasPermission: (permission: string) => boolean;
  checkGuard: (options: GuardOptions) => boolean;
}
```

### Direct Context Access

```tsx
import { useContext } from 'react';
import { GuardContext } from '@notoofly/auth-client/react';

function MyComponent() {
  const authContext = useContext(GuardContext);
  
  if (!authContext) {
    throw new Error('useGuard must be used within an AuthGuard');
  }

  const { user, isAuthenticated } = authContext;
  // ... component logic
}
```

## Error Handling

### Authentication Errors

The `AuthGuard` handles authentication errors gracefully:

```tsx
function SecureApp() {
  return (
    <AuthGuard 
      client={authClient}
      fallback={
        <div>
          <h2>Authentication Required</h2>
          <p>Please sign in to access this content.</p>
          <button onClick={() => authClient.signIn()}>
            Sign In
          </button>
        </div>
      }
    >
      <ProtectedContent />
    </AuthGuard>
  );
}
```

### Loading States

```tsx
function AppWithLoading() {
  return (
    <AuthGuard 
      client={authClient}
      fallback={
        <div className="loading-spinner">
          <div>Checking authentication...</div>
        </div>
      }
    >
      <MainApp />
    </AuthGuard>
  );
}
```

## Integration Examples

### With React Router

```tsx
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom';
import { AuthGuard, useGuard } from '@notoofly/auth-client/react';

function ProtectedRoute({ children, roles, permissions }: any) {
  return (
    <AuthGuard 
      client={authClient}
      roles={roles}
      permissions={permissions}
      fallback={<Navigate to="/login" replace />}
    >
      {children}
    </AuthGuard>
  );
}

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/login" element={<LoginPage />} />
        <Route path="/" element={<PublicPage />} />
        
        <Route 
          path="/dashboard" 
          element={
            <ProtectedRoute>
              <Dashboard />
            </ProtectedRoute>
          } 
        />
        
        <Route 
          path="/admin" 
          element={
            <ProtectedRoute roles={['admin']}>
              <AdminPanel />
            </ProtectedRoute>
          } 
        />
      </Routes>
    </BrowserRouter>
  );
}
```

### With State Management

```tsx
import { useGuard } from '@notoofly/auth-client/react';
import { useStore } from './store';

function UserStore() {
  const { user, isAuthenticated } = useGuard();
  const setUser = useStore((state) => state.setUser);

  React.useEffect(() => {
    setUser(user);
  }, [user, setUser]);

  return null;
}

function App() {
  return (
    <AuthGuard client={authClient}>
      <UserStore />
      <MainApplication />
    </AuthGuard>
  );
}
```

### Custom Hooks

```tsx
function useAdminAccess() {
  const { hasRole, isLoading } = useGuard();
  
  return {
    isAdmin: hasRole('admin'),
    isLoading,
  };
}

function usePermissions(requiredPermissions: string[]) {
  const { hasPermission, checkGuard, isLoading } = useGuard();
  
  const hasAllPermissions = requiredPermissions.every(hasPermission);
  const hasAnyPermission = requiredPermissions.some(hasPermission);
  
  return {
    hasAllPermissions,
    hasAnyPermission,
    isLoading,
  };
}

function AdminComponent() {
  const { isAdmin, isLoading } = useAdminAccess();
  
  if (isLoading) return <div>Loading...</div>;
  if (!isAdmin) return <div>Admin access required</div>;
  
  return <div>Admin Content</div>;
}
```

## Performance Considerations

### Memoization

```tsx
import { useMemo } from 'react';

function ExpensiveComponent({ data }: { data: any[] }) {
  const { hasPermission } = useGuard();
  
  const canEdit = useMemo(() => 
    hasPermission('content:edit'), 
    [hasPermission]
  );
  
  const filteredData = useMemo(() => 
    data.filter(item => canEdit || item.public), 
    [data, canEdit]
  );

  return (
    <div>
      {filteredData.map(item => (
        <div key={item.id}>{item.title}</div>
      ))}
    </div>
  );
}
```

### Lazy Loading

```tsx
import { lazy, Suspense } from 'react';

const AdminPanel = lazy(() => import('./AdminPanel'));
const Editor = lazy(() => import('./Editor'));

function App() {
  const { hasRole, hasPermission } = useGuard();
  
  return (
    <div>
      <Suspense fallback={<div>Loading...</div>}>
        {hasRole('admin') && <AdminPanel />}
        {hasPermission('content:edit') && <Editor />}
      </Suspense>
    </div>
  );
}
```

## Testing

### Component Testing

```tsx
import { render, screen } from '@testing-library/react';
import { AuthGuard } from '@notoofly/auth-client/react';
import { NotooflyAuthClient } from '@notoofly/auth-client';

// Mock auth client
const mockAuthClient = {
  isAuthenticated: jest.fn(() => true),
  getProfile: jest.fn(() => Promise.resolve({
    data: { email: 'test@example.com', roles: ['user'] }
  })),
} as any;

describe('AuthGuard', () => {
  it('renders children when authenticated', async () => {
    render(
      <AuthGuard client={mockAuthClient}>
        <div>Protected Content</div>
      </AuthGuard>
    );

    expect(await screen.findByText('Protected Content')).toBeInTheDocument();
  });

  it('renders fallback when not authenticated', () => {
    mockAuthClient.isAuthenticated = jest.fn(() => false);
    
    render(
      <AuthGuard 
        client={mockAuthClient}
        fallback={<div>Access Denied</div>}
      >
        <div>Protected Content</div>
      </AuthGuard>
    );

    expect(screen.getByText('Access Denied')).toBeInTheDocument();
  });
});
```

### Hook Testing

```tsx
import { renderHook } from '@testing-library/react';
import { AuthGuard, useGuard } from '@notoofly/auth-client/react';

function TestComponent() {
  const guard = useGuard();
  return <div data-testid="guard-result">{JSON.stringify(guard)}</div>;
}

describe('useGuard', () => {
  it('provides authentication state', async () => {
    const { result } = renderHook(() => useGuard(), {
      wrapper: ({ children }) => (
        <AuthGuard client={mockAuthClient}>
          {children}
        </AuthGuard>
      ),
    });

    expect(result.current.isAuthenticated).toBe(true);
    expect(result.current.user).toBeDefined();
  });
});
```
