# Database and Security

## Authentication & Authorization
* **JWT Verification:** `backend/middleware/auth.middleware.js` validates every Bearer token via Supabase `auth.getUser(token)` and loads the user's `profiles` row.
* **RBAC (`allowRoles`):** Route groups enforce role checks (`resident`, `volunteer`, `admin`).
* **Secrets Isolation:** `SUPABASE_SERVICE_ROLE_KEY`, `NEXCONN_APP_KEY`, and `NEXCONN_APP_SECRET` are strictly server-side and never exposed in frontend code.
* **Session Refresh:** `js/api.js` automatically attempts `sb().auth.refreshSession()` once on a `401` before logging out.

## Required SQL Additions (Beyond Base Schema)
Run these in **Supabase Dashboard → SQL Editor**:

### 1. Profile Avatars
```sql
ALTER TABLE public.profiles ADD COLUMN IF NOT EXISTS avatar_url text;
```

### 2. Volunteer Applications Table & RLS
```sql
CREATE TABLE IF NOT EXISTS public.volunteer_applications (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  full_name text NOT NULL,
  email text NOT NULL,
  phone text NOT NULL,
  skills text[] DEFAULT '{}',
  message text DEFAULT '',
  status text NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'approved', 'rejected')),
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

ALTER TABLE public.volunteer_applications ENABLE ROW LEVEL SECURITY;

GRANT ALL ON TABLE public.volunteer_applications TO service_role;
GRANT INSERT ON TABLE public.volunteer_applications TO anon, authenticated;

CREATE POLICY "Allow public insert on volunteer_applications"
  ON public.volunteer_applications FOR INSERT TO anon, authenticated WITH CHECK (true);

CREATE POLICY "Allow service_role full access on volunteer_applications"
  ON public.volunteer_applications FOR ALL TO service_role USING (true) WITH CHECK (true);
```

### 3. Service Role Table Grants
```sql
GRANT ALL ON TABLE public.volunteer_profiles TO service_role;
GRANT ALL ON TABLE public.profiles TO service_role;
GRANT ALL ON TABLE public.help_requests TO service_role;
GRANT ALL ON TABLE public.assignments TO service_role;
```
