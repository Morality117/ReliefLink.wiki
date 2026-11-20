# User Roles and Workflows

ReliefLink enforces strict role-based access control across **Citizens (`resident`)**, **Volunteers (`volunteer`)**, and **Administrators (`admin`)**.

## 1. Citizen (`resident`)
* **Registration & Login:** Sign up via email/password (`signup.html`) or Google OAuth (`login.html`), with full **Forgot Password** recovery.
* **Request Emergency Aid (`Dashboards/request.html`):**
  * Choose from 5 structured categories (**Rescue**, **Food**, **Water**, **Medical**, **Other**) with specific emergency sub-types.
  * **Medical Safeguard:** Selecting Medical Aid displays a verification policy requiring confirmation that the request is a genuine emergency/essential need and that a valid prescription will be shown for prescription medicines.
  * Pin exact coordinates via GPS or interactive Google Maps (with OpenStreetMap Nominatim reverse-geocoding).
* **Dashboard & Tracking (`Dashboards/citizen-dashboard.html`):**
  * Auto-refreshes every 12 seconds when visible to show assigned volunteer names dynamically.
  * Cancel `Pending` requests, open real-time chat once assigned, view **My Profile & Activity** (with photo upload), or permanently delete their account.

## 2. Volunteer (`volunteer`)
* **Onboarding:** Prospective volunteers apply via **Apply to volunteer** on the Homepage (stored in `volunteer_applications` or sent via direct email fallback). Admins review applications and create volunteer accounts.
* **Admin-Only Dispatch (`Dashboards/volunteer-dashboard.html`):**
  * Volunteers cannot browse or self-accept open `Pending` requests (`403 Forbidden` on API). They only see tasks assigned to them by an admin.
  * View assigned citizen names, inspect task pins on Google Maps, update status (`Assigned` → `In Progress` → `Resolved`), and chat with the citizen.
* **Profile & Availability:** View task stats, upload a profile photo, update skills/phone, toggle availability, or delete their account.

## 3. Administrator (`admin`)
* **Verification & Dispatch (`Dashboards/admin-dashboard.html`):**
  * View all requests, filter by status tabs, and search by citizen, volunteer, category, or description.
  * Verify `Pending` requests, assign available volunteers (with immediate visibility of the assigned volunteer's name), mark requests `Resolved`, or **Cancel** invalid/unfeasible requests.
* **Volunteer Management:** Create volunteer accounts directly or review pending **Volunteer Applications** (Approve & Create Account pre-fills the creation modal).
