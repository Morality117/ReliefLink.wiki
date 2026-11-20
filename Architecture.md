# Architecture

ReliefLink is structured as a multi-page Vite frontend paired with a stateless Express 5 REST API that runs locally via `node server.js` and in production as a Vercel Serverless Function (`api/index.js`).

## Folder Structure
```text
├── api/
│   └── index.js                # Vercel serverless wrapper exporting backend/server.js
├── backend/
│   ├── controllers/            # Request handlers (admin, chat, request, resident, volunteer)
│   ├── middleware/             # JWT auth, role-based access control, error handler
│   ├── route/                  # Express route definitions
│   ├── services/               # Business logic (admin, assignment, nexconn, request, volunteer)
│   ├── utils/                  # Avatar validation, response helpers, input validators
│   ├── server.js               # Express app, dynamic CORS, public & /api routes
│   └── supabase.js             # Supabase client bootstrap
├── Dashboards/
│   ├── admin-dashboard.html    # Admin verification, assignment, cancellation & applications
│   ├── citizen-dashboard.html  # Citizen request tracking, profile & activity summary
│   ├── volunteer-dashboard.html# Assigned tasks map, status updates & volunteer profile
│   ├── request.html            # Structured emergency aid request form with map pin
│   ├── chat.html / chat.js     # Nexconn ChatUI with real user names, avatars & location pin
│   ├── notifications.js        # Real-time incoming message toasts & unread badge
│   └── dashboard.css           # Shared dashboard, modal & toast styles
├── Homepage/
│   ├── index.html / home.css   # Landing page, Volunteer Application modal, Privacy & Terms
│   └── assets/                 # Homepage vector illustrations
├── LoginSignupPage/
│   ├── login.html              # Email/password login, Google OAuth & password recovery modal
│   ├── signup.html             # Citizen registration
│   └── style.css               # Auth card & modal styles
├── js/
│   └── api.js                  # Unified frontend API client (supports real backend & mock mode)
├── vite.config.js              # Multi-page Rollup inputs + dist/js/api.js copy plugin
└── vercel.json                 # Build config, /api/* serverless rewrite & security headers
```
