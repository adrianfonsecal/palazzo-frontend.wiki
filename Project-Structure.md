## 📁 Project Structure

```
frontend/
├── package.json
├── next.config.mjs           # Next.js configuration
├── postcss.config.mjs        # PostCSS configuration
├── tailwind.config.js        # Tailwind CSS configuration
├── eslint.config.mjs         # ESLint configuration
├── jsconfig.json             # JavaScript configuration
│
├── public/                   # Static assets
│   └── [images, favicons]
│
└── src/
    ├── middleware.js         # Next.js middleware for auth
    │
    ├── app/                  # App Router directory
    │   ├── globals.css       # Global styles
    │   ├── layout.js         # Root layout
    │   ├── page.js           # Home page
    │   │
    │   ├── (admin)/          # Protected admin routes
    │   │   ├── layout.jsx    # Admin shell with navigation
    │   │   ├── dashboard/
    │   │   │   └── page.jsx  # Wedding dashboard
    │   │   └── guests/
    │   │       ├── page.jsx  # Guest list with data table
    │   │       └── columns.jsx  # Table column definitions
    │   │
    │   ├── (auth)/           # Authentication routes
    │   │   ├── login/
    │   │   │   └── page.jsx  # Login page
    │   │   └── register/
    │   │       └── page.jsx  # Registration page
    │   │
    │   └── (guest)/          # Public guest routes
    │       └── invitacion/
    │           └── [uuid]/
    │               ├── page.jsx     # Invitation viewer
    │               ├── layout.jsx   # Invitation layout
    │               └── components/  # Invitation-specific components
    │
    ├── components/
    │   ├── invite-card.jsx
    │   │
    │   ├── forms/
    │   │   └── create-invitation-form.jsx
    │   │
    │   ├── modals/
    │   │   └── manage-guests-modal.jsx
    │   │
    │   ├── sections/
    │   │   ├── footer.jsx
    │   │   └── nav-bar.jsx
    │   │
    │   ├── templates/
    │   │   └── index.jsx     # Template selector
    │   │
    │   └── ui/
    │       ├── ClassicElegant.jsx       # Classic template
    │       ├── ModernMinimal.jsx        # Modern template
    │       ├── data-table.jsx           # Reusable data table
    │       ├── modal.jsx                # Modal component
    │       └── indeterminate-checkbox.jsx
    │
    ├── lib/
    │   ├── api.js            # Axios API client
    │   ├── auth.js           # Authentication utilities
    │   └── utils.js          # Helper functions
    │
    └── assets/
        └── images/           # Image assets
```
