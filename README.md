# Bestie

Bestie is an iOS and Android app built with Expo, with a vinext API running on Cloudflare Workers.

## Project structure

| Folder | Purpose |
| --- | --- |
| `backend/` | Build the API with vinext. Use Cloudflare D1 for application data and R2 for files and assets. |
| `mobile/` | Build the iOS and Android app from one Expo codebase. The app calls the backend API. |
| `legacy/` | Keep the old project files for reference so we can map its features, data, and assets. |

## What we’ll build first

1. Review the legacy project and choose the first user flow to rebuild.
2. Set up vinext and Expo, then confirm the mobile app can reach the API.
3. Build the first flow end to end and test it on iOS and Android.

See [PROJECT_PLAN.md](PROJECT_PLAN.md) for architecture decisions and milestones.
