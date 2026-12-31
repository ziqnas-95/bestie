# Bestie project plan

Build one Expo app for iOS and Android and one vinext API on Cloudflare Workers. The folder layout is in place. The first product milestone will come from reviewing the old project.

## Folder responsibilities

| Folder | What belongs here |
| --- | --- |
| `backend/` | vinext API route handlers under `app/api/v1/`, business rules, access checks, SQL migrations, and Worker configuration for D1 and R2. |
| `mobile/` | One Expo TypeScript project with Expo Router for navigation and a small API client shared by iOS and Android. Configure the backend address per environment with `EXPO_PUBLIC_API_URL`. |
| `legacy/` | A reference copy of the old source, schema or migrations, and available project notes. Keep its original directory structure so screens can be traced to their underlying code. |

## Data and assets

The mobile app calls the API over HTTPS. The Worker validates each request, applies the relevant access rules, and reads or writes through its D1 and R2 bindings. Cloudflare credentials stay on the backend.

Use D1 for structured application data. For a stored asset, keep its stable ID, R2 object key, content type, and relationship to the owning record in D1. Keep the file bytes in R2. Return an asset URL appropriate to its access rules. Decide which files can be public after reviewing how the old app uses them.

## Implementation order

1. **Map the old project.** Trace the main user journeys from screen to action to stored data. Record which journeys belong in the first release, which integrations they need, and whether existing records or assets need importing. Use this inventory to choose one complete journey.
2. **Connect the mobile app to the backend.** Initialize vinext in `backend/` and Expo in `mobile/`. Add `GET /api/v1/health` and verify that the app can reach it on both platforms. Use an address reachable from the test device. Verify the local D1 and R2 bindings separately with a sample row and file before provisioning staging resources.
3. **Deliver the first journey end to end.** Define its request, response, and error cases. Add the D1 migration, API handler, and Expo screen together. Include R2 access if the journey uses a file. The milestone is complete when a user can perform the action on both platforms and see the saved result after reopening the app.
4. **Expand and release.** Repeat for the remaining first-release journeys. Exercise them against a staging Worker with its own D1 database and R2 bucket. If existing data must carry over, rehearse the import there and verify record counts and asset links before production. Test release builds on iOS and Android before store submission.

## Inputs for the legacy review

Start with the old source and any schema or migrations. Screenshots or a short walkthrough are helpful when the old app is hard to run. Example configuration with placeholder values is sufficient. The review should establish the first-release feature list, proposed tables and relationships, endpoint list, asset access rules, and any data migration needs.

## Technical references

- [Cloudflare's vinext and D1 route handler example](https://developers.cloudflare.com/d1/examples/d1-and-vinext/)
- [Accessing R2 from a Worker](https://developers.cloudflare.com/r2/api/workers/workers-api-usage/)
- [Creating an Expo app for Android and iOS](https://docs.expo.dev/tutorial/create-your-first-app/)
- [Configuring the API URL in Expo](https://docs.expo.dev/guides/environment-variables/)
