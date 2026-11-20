## Local Development
1. Install **Node.js 22+**.
2. Create `backend/.env` from `backend/.env.example` with your Supabase and Nexconn credentials.
3. Install dependencies in both the project root (`npm install`) and `backend/` (`cd backend && npm install`).
4. Run `npm start` inside `backend/` (port `3000`) and `npm run dev` in the root (port `5173`).

## Vercel Production Deployment
1. Import the GitHub repository into Vercel (Root Directory: `./`, Framework Preset: **Vite**).
2. `vercel.json` builds all 8 HTML entry points (`npm run build` → `dist/`) and routes `/api/*` to `api/index.js`.
3. Add the following **Environment Variables** in Vercel:
   * `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SERVICE_ROLE_KEY`
   * `NEXCONN_APP_KEY`, `NEXCONN_APP_SECRET`, `NEXCONN_PRIMARY_API_DOMAIN`, `NEXCONN_SECONDARY_API_DOMAIN`
   * `ALLOW_VERCEL_ORIGINS=true`
   * `ADMIN_CONTACT_EMAIL` (optional, e.g. `relieflink.support@gmail.com`)
4. In **Supabase → Authentication → URL Configuration**, set **Site URL** to your Vercel URL and add `https://your-app.vercel.app/**` to **Redirect URLs**.
5. *(Recommended)* Configure **Custom SMTP** in Supabase to avoid the default 2 emails/hour limit, and publish your **Google Auth Platform** app under **Audience**.
