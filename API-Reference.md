# API Reference

All `/api/*` endpoints (except `/api/health`, `/api/volunteer-applications`, and `/api/auth/ensure-profile`) require `Authorization: Bearer <supabase_access_token>`.

## Public & Account Endpoints
| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/api/health` | Public | Service health + Supabase/Nexconn config status |
| `POST` | `/api/volunteer-applications` | Public | Submit a volunteer application (`full_name`, `email`, `phone`, `skills`, `message`) |
| `POST` | `/api/auth/ensure-profile` | Bearer JWT | Ensures a `resident` profile exists after Google OAuth |
| `GET` | `/api/me` | Authenticated | Fetch current user profile & `avatar_url` |
| `DELETE` | `/api/me` | Citizen / Volunteer | Self-service account deletion (unassigns active tasks if volunteer) |

## Citizen / Request Endpoints
| Method | Path | Role | Description |
| --- | --- | --- | --- |
| `POST` | `/api/requests` | `resident` | Create a new help request |
| `GET` | `/api/requests/my` | `resident` | List own requests enriched with assigned volunteer name |
| `GET` | `/api/requests/:id` | Any role | Fetch single request (residents restricted to own requests) |
| `PATCH` | `/api/requests/:id/status` | Role-scoped | Update status (residents may only cancel `Pending` requests) |
| `GET` | `/api/resident/profile` | `resident` | Fetch citizen profile, avatar, and request activity stats |
| `PATCH` | `/api/resident/profile` | `resident` | Update `full_name`, `phone`, and `avatar_url` |

## Volunteer Endpoints
| Method | Path | Role | Description |
| --- | --- | --- | --- |
| `GET` | `/api/volunteer/profile` | `volunteer` | Fetch volunteer profile, skills, availability, avatar & stats |
| `PATCH` | `/api/volunteer/profile` | `volunteer` | Update `full_name`, `phone`, `skills`, `available`, `avatar_url` |
| `GET` | `/api/volunteer/assignments/my` | `volunteer` | List assigned tasks enriched with `resident_name` |
| `PATCH` | `/api/volunteer/assignments/:assignmentId/status` | `volunteer` | Update assigned task status (`In Progress` / `Resolved`) |
| `GET` | `/api/volunteer/requests/available` | `volunteer` | Returns `403` (admin-only dispatch enforced) |
| `POST` | `/api/volunteer/requests/:requestId/accept` | `volunteer` | Returns `403` (admin-only dispatch enforced) |

## Admin Endpoints
| Method | Path | Role | Description |
| --- | --- | --- | --- |
| `GET` | `/api/admin/requests` | `admin` | List all requests enriched with `resident_name` & `volunteer_name` |
| `PATCH` | `/api/admin/requests/:requestId/status` | `admin` | Update request status (`Verified`, `Resolved`, `Cancelled`, etc.) |
| `POST` | `/api/admin/requests/:requestId/assign` | `admin` | Assign a volunteer (`{ volunteerId }`) |
| `GET` | `/api/admin/users` | `admin` | List all user profiles merged with Auth emails & availability |
| `POST` | `/api/admin/volunteers` | `admin` | Create a pre-confirmed volunteer account |
| `GET` | `/api/admin/volunteer-applications` | `admin` | List submitted volunteer applications |
| `PATCH` | `/api/admin/volunteer-applications/:id` | `admin` | Update application status (`pending`, `approved`, `rejected`) |

## Chat Endpoints
| Method | Path | Role | Description |
| --- | --- | --- | --- |
| `POST` | `/api/token` | Authenticated | Issue Nexconn token + verified `user` & optional `partner` profile |
| `POST` | `/api/chat/profiles` | Authenticated | Resolve `name` and `avatarUrl` for authorized conversation partners |
