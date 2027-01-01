# My BESTIE

My BESTIE is a privacy-first student mental health platform. Students can record a 1–10 check-in score and write a private journal entry. The app assesses entries in English and Malay on the device and assigns a sentiment flag. An `Alert` opens a case for a school counselor to review and follow up in person.

## Project structure

| Folder | Purpose |
| --- | --- |
| `backend/` | Build the vinext API, school admin console, and counselor dashboard on Cloudflare Workers. Use one D1 database per school and R2 for school uploads and other assets. |
| `mobile/` | Build the iOS and Android app with Expo, React Native, and TypeScript. Handle journal entry, on-device sentiment analysis, and journal encryption. |
| `legacy/` | Keep the old project files for reference when mapping features, data, and assets. |

## Privacy and first milestone

Journal text is encrypted before it leaves the device, with a key only the student holds. For a follow-up, authorized counselors can see who needs a check-in, recent scores, and flag history.

The first milestone is a complete check-in on iOS and Android, from writing and saving an encrypted entry to counselor review and resolution of an alert.

See [PROJECT_PLAN.md](PROJECT_PLAN.md) for the architecture, privacy requirements, and build order.
