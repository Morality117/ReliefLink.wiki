# Nexconn Chat and Notifications

## User Identification
* Supabase UUIDs are deterministically mapped to Nexconn alphanumeric IDs via `toNexconnUserId(uuid)` (`"rl" + uuid.replace(/-/g, "")`).
* On `Dashboards/chat.html`, `NCChatUIApplication` uses a `reqUserProfiles` hook backed by `userProfileCache` and `POST /api/chat/profiles`.
* The backend only returns `name` and `avatarUrl` for users who share an active or historical `help_requests` / `assignments` relationship with the caller.
* The top navigation bar and `#chat-partner-banner` display each user's real name and uploaded profile photo.

## Location Sharing
* `Dashboards/chat.js` registers a custom `custom:location` input menu button inside Nexconn ChatUI that reads `navigator.geolocation` and sends a clickable Google Maps link.

## Real-Time Message Notifications (`Dashboards/notifications.js`)
* Loaded on `citizen-dashboard.html`, `volunteer-dashboard.html`, `request.html`, and `chat.html`.
* Connects `NCEngine` in the background using `POST /api/token` and listens via `MessageHandler.onMessageReceived`.
* Updates the **Messages** `#chat-unread-badge` using `BaseChannel.getTotalUnreadCount()`.
* Displays a clickable toast notification with the sender's name, avatar, and message preview while suppressing toasts for the currently open conversation and deduplicating message IDs in `sessionStorage`.
