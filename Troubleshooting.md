## 🐛 Troubleshooting

**API Connection Issues:**
```javascript
// Check API URL
console.log(process.env.NEXT_PUBLIC_API_URL);

// Test API connection
fetch(`${process.env.NEXT_PUBLIC_API_URL}/wedding/test-slug/`)
  .then(res => res.json())
  .then(data => console.log(data))
  .catch(err => console.error(err));
```

**CORS Errors:**
- Ensure backend `CORS_ALLOWED_ORIGINS` includes frontend URL
- Check that credentials are enabled on backend

**Token Issues:**
```javascript
// Check token in cookies
import Cookies from 'js-cookie';
console.log(Cookies.get('access_token'));

// Force refresh token
Cookies.remove('access_token');
// Login again
```

**Build Errors:**
```bash
# Clear Next.js cache
rm -rf .next

# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install

# Rebuild
npm run build
```
