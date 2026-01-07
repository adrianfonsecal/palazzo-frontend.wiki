## 🔌 API Integration

### API Client (`lib/api.js`)

Axios instance with JWT token interceptors:

```javascript
import axios from 'axios';
import Cookies from 'js-cookie';

const api = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL || 'http://localhost:8000/api',
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request interceptor - Add JWT token
api.interceptors.request.use((config) => {
  const token = Cookies.get('access_token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Response interceptor - Handle token refresh
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    const originalRequest = error.config;
    
    // If 401 and haven't retried yet, try to refresh
    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;
      
      const refreshToken = Cookies.get('refresh_token');
      if (refreshToken) {
        try {
          const { data } = await axios.post(
            `${process.env.NEXT_PUBLIC_API_URL}/token/refresh/`,
            { refresh: refreshToken }
          );
          
          Cookies.set('access_token', data.access);
          api.defaults.headers.Authorization = `Bearer ${data.access}`;
          originalRequest.headers.Authorization = `Bearer ${data.access}`;
          
          return api(originalRequest);
        } catch (refreshError) {
          // Refresh failed, redirect to login
          Cookies.remove('access_token');
          Cookies.remove('refresh_token');
          window.location.href = '/login';
          return Promise.reject(refreshError);
        }
      }
    }
    
    return Promise.reject(error);
  }
);

export default api;
```

### Example API Calls

```javascript
import api from '@/lib/api';

// Get invitation by UUID (public)
const invitation = await api.get(`/invitation/${uuid}/`);

// Update RSVP (public)
await api.patch(`/invitation/${uuid}/`, {
  guests: [
    { id: 1, attendance: 'ACCEPTED', dietary_restrictions: 'Vegetariano' }
  ]
});

// Get all invitations (admin, requires JWT)
const invitations = await api.get('/admin/invitations/');

// Create invitation (admin)
await api.post('/admin/invitations/', {
  family_name: 'Familia García',
  phone_number: '+5215559876543',
  guests: [
    { full_name: 'Pedro García', is_child: false }
  ]
});

// Import CSV (admin)
const formData = new FormData();
formData.append('file', file);
await api.post('/admin/invitations/import_csv/', formData, {
  headers: { 'Content-Type': 'multipart/form-data' }
});

// Send WhatsApp blast (admin)
await api.post('/admin/invitations/send_blast/', {
  invitation_ids: [uuid1, uuid2, uuid3]
});
```
