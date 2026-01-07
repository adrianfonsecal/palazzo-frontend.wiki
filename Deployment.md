## 🚀 Deployment

### Production Build

```bash
# Build application
npm run build

# Test production build locally
npm start
```

### Environment Variables

Set production environment variables:

```env
NEXT_PUBLIC_API_URL=https://api.palazzoinvites.com/api
NEXT_PUBLIC_SITE_URL=https://palazzoinvites.com
```

### Hosting Options

**Vercel (Recommended):**
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

**Docker:**
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

**Static Export (if applicable):**
```javascript
// next.config.mjs
const nextConfig = {
  output: 'export',
};
```

```bash
npm run build
# Static files in ./out directory
```
