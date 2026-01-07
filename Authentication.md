## 🔐 Authentication

### Auth Utilities (`lib/auth.js`)

```javascript
import Cookies from 'js-cookie';
import api from './api';

export const login = async (username, password) => {
  try {
    const response = await api.post('/token/', { username, password });
    const { access, refresh } = response.data;
    
    // Store tokens in cookies
    Cookies.set('access_token', access, { expires: 1/24 }); // 1 hour
    Cookies.set('refresh_token', refresh, { expires: 7 }); // 7 days
    
    return { success: true };
  } catch (error) {
    return { success: false, error: error.response?.data };
  }
};

export const logout = () => {
  Cookies.remove('access_token');
  Cookies.remove('refresh_token');
  window.location.href = '/login';
};

export const isAuthenticated = () => {
  return !!Cookies.get('access_token');
};

export const register = async (username, password, email, wedding_name) => {
  try {
    const response = await api.post('/register/', {
      username,
      password,
      email,
      wedding_name
    });
    return { success: true, data: response.data };
  } catch (error) {
    return { success: false, error: error.response?.data };
  }
};
```

### Middleware (`middleware.js`)

Protects admin routes:

```javascript
import { NextResponse } from 'next/server';

export function middleware(request) {
  const token = request.cookies.get('access_token');
  
  // Check if route is protected
  if (request.nextUrl.pathname.startsWith('/dashboard') ||
      request.nextUrl.pathname.startsWith('/guests')) {
    
    if (!token) {
      return NextResponse.redirect(new URL('/login', request.url));
    }
  }
  
  return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*', '/guests/:path*']
};
```
