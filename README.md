# Vordx Next.js - Free Next.js Tailwind Admin Dashboard Template

Vordx is a free and open-source admin dashboard template built on **Next.js and Tailwind CSS** providing developers with everything they need to create a feature-rich and data-driven: back-end, dashboard, or admin panel solution for any sort of web project.

![Vordx - Next.js Dashboard Preview](./banner.png)

With Vordx Next.js, you get access to all the necessary dashboard UI components, elements, and pages required to build a high-quality and complete dashboard or admin panel. Whether you're building a dashboard or admin panel for a complex web application or a simple website.

Vordx utilizes the powerful features of **Next.js 16** and common features of Next.js such as server-side rendering (SSR), static site generation (SSG), and seamless API route integration. Combined with the advancements of **React 19** and the robustness of **TypeScript**, Vordx is the perfect solution to help get your project up and running quickly.

## Overview

Vordx provides essential UI components and layouts for building feature-rich, data-driven admin dashboards and control panels. It's built on:

* Next.js 16.x
* React 19
* TypeScript
* Tailwind CSS V4

### Quick Links

* [✨ Visit Website](https://Vordx.com)
* [📄 Documentation](https://Vordx.com/docs)
* [⬇️ Download](https://Vordx.com/download)
* [🖌️ Figma Design File (Community Edition)](https://www.figma.com/community/file/1463141366275764364)
* [⚡ Get PRO Version](https://Vordx.com/pricing)

### Demos

* [Free Version](https://nextjs-free-demo.Vordx.com)
* [Pro Version](https://nextjs-demo.Vordx.com)

### Other Versions

- [Next.js Version](https://github.com/Vordx/free-nextjs-admin-dashboard)
- [React.js Version](https://github.com/Vordx/free-react-tailwind-admin-dashboard)
- [Vue.js Version](https://github.com/Vordx/vue-tailwind-admin-dashboard)
- [Angular Version](https://github.com/Vordx/free-angular-tailwind-dashboard)
- [Laravel Version](https://github.com/Vordx/Vordx-laravel)

## Installation

### Prerequisites

To get started with Vordx, ensure you have the following prerequisites installed and set up:

* Node.js 18.x or later (recommended to use Node.js 20.x or later)

### Cloning the Repository

Clone the repository using the following command:

```bash
git clone https://github.com/Vordx/free-nextjs-admin-dashboard.git
```

> Windows Users: place the repository near the root of your drive if you face issues while cloning.

1. Install dependencies:

   ```bash
   npm install
   # or
   yarn install
   ```

   > Use `--legacy-peer-deps` flag if you face peer-dependency error during installation.

2. Start the development server:

   ```bash
   npm run dev
   # or
   yarn dev
   ```

## Components

Vordx is a pre-designed starting point for building a web-based dashboard using Next.js and Tailwind CSS. The template includes:

* Sophisticated and accessible sidebar
* Data visualization components
* Profile management and custom 404 page
* Tables and Charts(Line and Bar)
* Authentication forms and input elements
* Alerts, Dropdowns, Modals, Buttons and more
* Can't forget Dark Mode 🕶️

All components are built with React and styled using Tailwind CSS for easy customization.

## Feature Comparison

### Free Version

* 1 Unique Dashboard
* 30+ dashboard components
* 50+ UI elements
* Basic Figma design files
* Community support

### Pro Version

* 7 Unique Dashboards: Analytics, Ecommerce, Marketing, CRM, SaaS, Stocks, Logistics (more coming soon)
* 500+ dashboard components and UI elements
* Complete Figma design file
* Email support

To learn more about pro version features and pricing, visit our [pricing page](https://Vordx.com/pricing).

## Changelog

### Version 2.2.3 - [March 15, 2026]

* update ESLint configuration and dependencies; upgrade Next.js to version 16.1.6

### Version 2.2.2 - [December 30, 2025]

* Fixed date picker positioning and functionality in Statistics Chart.


### Version 2.1.0 - [November 15, 2025]

* Updated to Next.js 16.x
* Fixed all reported minor bugs

### Version 2.0.2 - [March 25, 2025]

* Upgraded to Next.js 16.x for [CVE-2025-29927](https://nextjs.org/blog/cve-2025-29927) concerns
* Included overrides vectormap for packages to prevent peer dependency errors during installation.
* Migrated from react-flatpickr to flatpickr package for React 19 support

### Version 2.0.1 - [February 27, 2025]

#### Update Overview

* Upgraded to Tailwind CSS v4 for better performance and efficiency.
* Updated class usage to match the latest syntax and features.
* Replaced deprecated class and optimized styles.

#### Next Steps

* Run npm install or yarn install to update dependencies.
* Check for any style changes or compatibility issues.
* Refer to the Tailwind CSS v4 [Migration Guide](https://tailwindcss.com/docs/upgrade-guide) on this release. if needed.
* This update keeps the project up to date with the latest Tailwind improvements. 🚀

### v2.0.0 (February 2025)

A major update focused on Next.js 16 implementation and comprehensive redesign.

#### Major Improvements

* Complete redesign using Next.js 16 App Router and React Server Components
* Enhanced user interface with Next.js-optimized components
* Improved responsiveness and accessibility
* New features including collapsible sidebar, chat screens, and calendar
* Redesigned authentication using Next.js App Router and server actions
* Updated data visualization using ApexCharts for React

#### Breaking Changes

* Migrated from Next.js 14 to Next.js 16
* Chart components now use ApexCharts for React
* Authentication flow updated to use Server Actions and middleware

[Read more](https://Vordx.com/docs/update-logs/nextjs) on this release.

### v1.3.4 (July 01, 2024)

* Fixed JSvectormap rendering issues

### v1.3.3 (June 20, 2024)

* Fixed build error related to Loader component

### v1.3.2 (June 19, 2024)

* Added ClickOutside component for dropdown menus
* Refactored sidebar components
* Updated Jsvectormap package

### v1.3.1 (Feb 12, 2024)

* Fixed layout naming consistency
* Updated styles

### v1.3.0 (Feb 05, 2024)

* Upgraded to Next.js 14
* Added Flatpickr integration
* Improved form elements
* Enhanced multiselect functionality
* Added default layout component

## License

Vordx Next.js Free Version is released under the MIT License.

## API Integration & Architecture

### API Flow Diagram

```
┌─────────────┐
│   React UI  │
└──────┬──────┘
       │
       ▼
┌──────────────────────────┐
│   Auth Interceptor       │
│ (Token Management)       │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│   Request Interceptor    │
│ (Add headers, auth)      │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│    API Client            │
│  (Retry Logic, Cache)    │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│  Error Handler           │
│  (Handle errors, retry)  │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│  Response Parser         │
│  (Parse JSON, validate)  │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│  Backend API             │
│  (Express/Node.js)       │
└──────────────────────────┘
```

### Core API Architecture

#### 1. **API Client** (`src/api/core/apiClient.ts`)

The core HTTP client with advanced features:

- **Request/Response Interceptors**: Modify requests before sending and responses after receiving
- **Automatic Retry Logic**: Exponential backoff retry strategy for failed requests
- **Request Caching**: Cache GET requests for specified duration
- **Error Handling**: Comprehensive error handling with custom error types
- **Timeout Management**: Configurable request timeout with automatic abort
- **Token Management**: Automatic authorization header injection

**Key Features:**
```typescript
// Initialize API client
apiClient.setAuthorizationHeader(token);

// Make requests
await apiClient.get('/users');
await apiClient.post('/auth/login', payload);
await apiClient.put('/users/1', updateData);
await apiClient.delete('/users/1');

// Add interceptors
apiClient.addRequestInterceptor((config) => {
  // Modify request
  return config;
});

apiClient.addErrorInterceptor((error) => {
  // Handle errors
  return error;
});

// Cache management
apiClient.clearCache();
```

#### 2. **Error Handling** (`src/api/core/errors.ts`)

Comprehensive error handling system with specific error types:

**Error Types:**
- `ApiError`: Base error class
- `ValidationError`: Field validation errors
- `NetworkError`: Network connectivity issues
- `TimeoutError`: Request timeout
- `AuthenticationError`: Authentication failures
- `TokenExpiredError`: Expired authentication tokens
- `AuthorizationError`: Permission issues
- `NotFoundError`: Resource not found
- `ConflictError`: Data conflicts
- `RateLimitError`: Rate limiting
- `ServerError`: Server-side errors
- `ParseError`: JSON parsing errors

**Error Handling Example:**
```typescript
import { isTokenExpiredError, isAuthenticationError } from '@/api/core/errors';

try {
  await apiClient.post('/data');
} catch (error) {
  if (isTokenExpiredError(error)) {
    // Handle token expiration - refresh token
    await authApi.refreshToken();
  } else if (isAuthenticationError(error)) {
    // Redirect to login
    window.location.href = '/login';
  }
}
```

#### 3. **Types System** (`src/api/core/types.ts`)

Strongly typed API interfaces:
- `ApiResponse<T>`: Standard API response wrapper
- `ApiErrorResponse`: Error response format
- `PaginatedApiResponse<T>`: Paginated responses
- `RequestConfig`: HTTP request configuration
- `ApiClientConfig`: Client configuration
- `TokenStore`: Token management interface

#### 4. **Authentication API** (`src/api/auth/index.ts`)

Complete authentication system:

**Authentication Methods:**
- Email/Password Sign Up
- Email/Password Sign In
- OAuth Login (Google, GitHub, Microsoft, Facebook)
- Password Reset & Change
- Email Verification
- Two-Factor Authentication (2FA)

**Usage Example:**
```typescript
import { authApi } from '@/api/auth';

// Sign up
const signUpResponse = await authApi.signUp({
  email: 'user@example.com',
  password: 'password123',
  confirmPassword: 'password123',
  name: 'John Doe',
  agreeToTerms: true,
});

// Sign in
const signInResponse = await authApi.signIn({
  email: 'user@example.com',
  password: 'password123',
  rememberMe: true,
});

// Get current user
const user = await authApi.getProfile();

// Update profile
await authApi.updateProfile({
  name: 'Jane Doe',
  avatar: 'url-to-avatar',
});

// Change password
await authApi.changePassword({
  oldPassword: 'oldPassword',
  newPassword: 'newPassword',
  confirmPassword: 'newPassword',
});

// Sign out
await authApi.signOut();

// Refresh token
await authApi.refreshToken();
```

**Authentication Types** (`src/api/auth/types.ts`):
- `UserProfile`: User information
- `SignUpRequest/Response`: Sign up flow
- `SignInRequest/Response`: Sign in flow
- `AuthTokens`: JWT tokens
- `UserRole`: Admin, User, Guest, Moderator
- `UserPermission`: CRUD and Admin permissions

### API Environment Configuration

Create a `.env.local` file:

```env
# API Configuration
NEXT_PUBLIC_API_URL=http://localhost:3001/api
NEXT_PUBLIC_API_TIMEOUT=30000
NEXT_PUBLIC_API_RETRIES=3
```

### Required Packages

The project includes the following key packages:

```json
{
  "dependencies": {
    "next": "^16.2.1",
    "react": "^19.2.0",
    "react-dom": "^19.2.0",
    "tailwindcss": "^4.1.17",
    "apexcharts": "^4.7.0",
    "react-apexcharts": "^1.8.0",
    "@fullcalendar/react": "^6.1.19",
    "swiper": "^11.2.10",
    "react-dnd": "^16.0.1"
  }
}
```

### Getting Started

#### 1. **Installation**

```bash
# Clone repository
git clone https://github.com/Vordx/free-nextjs-admin-dashboard.git

# Navigate to project
cd free-nextjs-admin-dashboard

# Install dependencies
npm install
# or
yarn install

# Install with legacy peer dependencies if needed
npm install --legacy-peer-deps
```

#### 2. **Development Server**

```bash
npm run dev
# or
yarn dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

#### 3. **Build for Production**

```bash
npm run build
npm start
# or
yarn build
yarn start
```

#### 4. **Linting**

```bash
npm run lint
# or
yarn lint
```

### API Integration Steps

#### Step 1: Initialize Auth on App Load

Create a hook to initialize authentication:

```typescript
// hooks/useAuthInit.ts
import { useEffect } from 'react';
import { authApi } from '@/api/auth';

export function useAuthInit() {
  useEffect(() => {
    const initAuth = async () => {
      try {
        const user = await authApi.initializeAuth();
        if (user) {
          // User is authenticated
          console.log('User logged in:', user);
        }
      } catch (error) {
        console.log('User not authenticated');
      }
    };

    initAuth();
  }, []);
}
```

#### Step 2: Use in Layout

```typescript
// app/layout.tsx
'use client';

import { useAuthInit } from '@/hooks/useAuthInit';

export default function RootLayout() {
  useAuthInit();

  return (
    <html>
      <body>
        {/* Your layout */}
      </body>
    </html>
  );
}
```

#### Step 3: Create API Services

```typescript
// api/user/index.ts
import { apiClient } from '@/api/core/apiClient';
import { UserProfile } from '@/api/auth/types';

export class UserAPI {
  async getUsers() {
    return apiClient.get('/users');
  }

  async getUserById(id: string): Promise<UserProfile> {
    return apiClient.get(`/users/${id}`);
  }

  async updateUser(id: string, data: any) {
    return apiClient.put(`/users/${id}`, data);
  }
}

export const userApi = new UserAPI();
```

#### Step 4: Use in Components

```typescript
// components/UserProfile.tsx
'use client';

import { useEffect, useState } from 'react';
import { authApi } from '@/api/auth';
import { UserProfile } from '@/api/auth/types';
import { isAuthenticationError } from '@/api/core/errors';

export function UserProfile() {
  const [user, setUser] = useState<UserProfile | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const loadProfile = async () => {
      try {
        setLoading(true);
        const profile = await authApi.getProfile();
        setUser(profile);
      } catch (err) {
        if (isAuthenticationError(err)) {
          setError('Please login again');
        } else {
          setError('Failed to load profile');
        }
      } finally {
        setLoading(false);
      }
    };

    loadProfile();
  }, []);

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error}</div>;
  if (!user) return <div>No user data</div>;

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
      <p>Role: {user.role}</p>
    </div>
  );
}
```

### Error Handling Best Practices

```typescript
import { 
  isApiError, 
  isTokenExpiredError,
  isNetworkError,
  isTimeoutError,
  ApiError 
} from '@/api/core/errors';

async function handleApiCall() {
  try {
    const data = await apiClient.get('/data');
    return data;
  } catch (error) {
    if (isTokenExpiredError(error)) {
      // Refresh token and retry
      await authApi.refreshToken();
      return handleApiCall();
    }

    if (isNetworkError(error)) {
      console.error('Network error - check connection');
      // Show offline message
    }

    if (isTimeoutError(error)) {
      console.error('Request timed out');
      // Show timeout message
    }

    if (isApiError(error)) {
      // Handle API error with code and message
      console.error(`${error.code}: ${error.getUserMessage()}`);
    }

    throw error;
  }
}
```

### Caching Strategy

```typescript
// Cache GET request for 5 minutes
await apiClient.get('/data', undefined, {
  cache: {
    enabled: true,
    duration: 5 * 60 * 1000, // 5 minutes
    key: 'custom_cache_key',
  },
});

// Clear all cache
apiClient.clearCache();
```

### Request Interceptor Example

```typescript
// Add request interceptor for auth token
apiClient.addRequestInterceptor((config) => {
  const token = localStorage.getItem('accessToken');
  if (token && config.headers) {
    config.headers['Authorization'] = `Bearer ${token}`;
  }
  return config;
});

// Add request interceptor for request logging
apiClient.addRequestInterceptor((config) => {
  console.log('Request:', config.method, config.headers);
  return config;
});
```

### Response Interceptor Example

```typescript
// Add response interceptor for error handling
apiClient.addResponseInterceptor(async (response) => {
  if (response.status === 401) {
    // Token expired - try to refresh
    try {
      await authApi.refreshToken();
      // Retry the original request
    } catch (error) {
      // Redirect to login
      window.location.href = '/login';
    }
  }
  return response;
});
```

## Support
If you find this project helpful, please consider giving it a star on GitHub. Your support helps us continue developing and maintaining this template.
