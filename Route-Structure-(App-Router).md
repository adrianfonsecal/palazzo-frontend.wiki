## 🗂️ Route Structure (App Router)

### Route Groups

Next.js 16 uses route groups (parentheses) to organize routes without affecting URLs:

- **(admin)** - Protected routes requiring authentication
- **(auth)** - Public authentication pages
- **(guest)** - Public invitation pages

### Routes

| Route | File | Description | Auth Required |
|-------|------|-------------|---------------|
| `/` | `app/page.js` | Home page | No |
| `/login` | `app/(auth)/login/page.jsx` | Login form | No |
| `/register` | `app/(auth)/register/page.jsx` | Registration form | No |
| `/dashboard` | `app/(admin)/dashboard/page.jsx` | Wedding overview | Yes (JWT) |
| `/guests` | `app/(admin)/guests/page.jsx` | Guest management | Yes (JWT) |
| `/invitacion/[uuid]` | `app/(guest)/invitacion/[uuid]/page.jsx` | Guest invitation view | No (UUID) |
