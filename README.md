# Produk-Grovia

GROVIA Social Media Growth OS.

- `/` — premium login entry
- `/user/` — User V2 workspace
- `/admin/` — Admin V5 control center

## Production architecture
The frontend is separated by route. Authentication, social OAuth, publishing, analytics, subscriptions, payments, webhooks, and secrets should be connected through Supabase/server-side services before public launch.

## Security
Never commit `.env`, service-role keys, OAuth client secrets, payment secrets, or social access tokens. Use hosting environment variables and server-side functions for privileged operations.

## Current commit
This commit establishes a clean, deployable route structure. Third-party integrations are intentionally not faked as live credentials.
