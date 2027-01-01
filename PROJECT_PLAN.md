# My BESTIE project plan

My BESTIE gives students a private space to write about how they feel and gives school counselors a way to follow up in person when a check-in is flagged. Students submit an integer score from 1 to 10 and a journal paragraph. The mobile app analyzes the paragraph in English or Malay and returns `Good`, `Concern`, or `Alert`. Counselors use those flags as review signals and decide how to follow up.

## Repository structure

| Folder | Responsibilities |
| --- | --- |
| `backend/` | vinext API routes under `app/api/v1/`, school admin console, counselor dashboard, authentication, tenant provisioning, SQL migrations, and Cloudflare configuration. |
| `mobile/` | Expo, React Native, and TypeScript app for iOS and Android. Use Expo Router for navigation and a shared API client. Set the backend URL per environment with `EXPO_PUBLIC_API_URL`. |
| `legacy/` | Reference copy of the old project, including any available schema, migrations, and notes. Preserve its directory layout so screens can be traced to their underlying code. |

## Backend and hosting

- **Cloudflare Workers.** Host the vinext API and authenticated web console and dashboard on Workers. Cloudflare Pages remains an option for a separate static site. [vinext deployment guide](https://vinext.dev/docs/deploying/cloudflare) · [Cloudflare Pages guide](https://developers.cloudflare.com/pages/framework-guides/nextjs/)
- **D1.** Use a separate D1 database per school. Resolve the database from the authenticated user's school membership and scope requests to that school and the user's role. Provision each school database with the same migrations. [D1 with vinext](https://developers.cloudflare.com/d1/examples/d1-and-vinext/) · [D1 limits](https://developers.cloudflare.com/d1/platform/limits/)
- **R2.** Store assets and roster files in private R2 storage. School admins can upload rosters containing student names, emails, and school-issued student IDs. Validate imports, write encrypted profiles to the school's database, and define when to remove the original upload. [R2 from Workers](https://developers.cloudflare.com/r2/api/workers/workers-api-usage/)
- **Authentication.** Start by evaluating Better Auth for app-level email/password sign-in and school OAuth or SSO through Google or Microsoft. Keep Clerk and Auth0 as alternatives. Verify how the chosen provider stores login email addresses and how accounts map to school memberships. Students use the mobile app, school admins manage their roster, and authorized counselors access their school's cases.
- **Email.** Use Cloudflare Email Service's `send_email` binding for password resets and optional counselor alert notifications. Configure a verified sending domain and its DNS records. The counselor email contains only a link to the authenticated dashboard. [Cloudflare Email Service](https://developers.cloudflare.com/email-service/get-started/send-emails/)

The hosted deployment targets Workers Paid, which starts at USD 5 per month with usage-based charges. Cloudflare lists 100,000 included D1 databases per account and a 10 GB limit per database on that plan. Check the separate account storage and usage limits before sizing a rollout. [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/) · [D1 pricing](https://developers.cloudflare.com/d1/platform/pricing/) · [D1 limits](https://developers.cloudflare.com/d1/platform/limits/)

## Check-in data and privacy

1. **Classify on the device.** The student enters a 1–10 score and a journal paragraph. The mobile app evaluates the paragraph locally and assigns a sentiment flag before sending the check-in.
2. **Encrypt the journal on the device.** The student holds the decryption key. Evaluate Expo SecureStore for local key storage and decide how recovery and device changes should work. The API receives journal ciphertext over HTTPS and stores it in the school's D1 database. The backend and school staff have no journal decryption key. [Expo SecureStore](https://docs.expo.dev/versions/latest/sdk/securestore/)
3. **Encrypt student identifiers on the backend.** Protect the name, email, and school-issued student ID in D1 with a backend-managed key scoped to the school. Decrypt the identity shown in a case only for a counselor authorized to access it.
4. **Query scores and flags.** The score and flag are the plaintext check-in content used for trends and the case queue. Use opaque record identifiers and timestamps to link and order check-ins, and apply school and role access checks to those records.

### Sentiment analysis in English and Malay

| Option | Role in the plan |
| --- | --- |
| Quantized on-device classifier | Evaluate ONNX Runtime for React Native with an INT8 multilingual model, such as a small DistilBERT or DeBERTa variant fine-tuned for English and Malay. Measure model size and performance on iOS and Android. |
| Local rules plus a small model | Compare a lightweight English and Malay phrase detector paired with a small quantized model. Evaluate both local approaches on English, Malay, and mixed-language samples. |
| Ephemeral Cloudflare Workers AI | Keep as a separate design option. It would send plaintext over TLS to a stateless endpoint, return only the flag, and require controls against logging or retention before the mobile app encrypts the entry. Adopting it would require revising the privacy commitment that raw journal text stays on the device. |

The first release uses on-device analysis. The choice between the local classifier and the local rules-plus-model approach depends on the prototype results.

## Counselor workflow and student experience

| Case stage | What happens |
| --- | --- |
| Unreviewed | A saved `Alert` creates a case in the school's counselor queue. If email is enabled, send the dashboard link. |
| Action required / called in | An authorized counselor acknowledges the case and arranges an in-person check-in. |
| Checked in / resolved | The counselor records completion and can add private case notes stored separately from the student's journal. |

The proposed counselor case view shows the student's identity, recent 1–10 scores, and recent `Concern` and `Alert` counts. Use a 7–14 day window as a starting point for discussion. The dashboard metrics and role permissions are open decisions below.

During onboarding, explain who can see the journal, which check-in details the school can see, and that an `Alert` can prompt a counselor to check in. After an alert case is created, show a calm in-app message explaining that the school counselor will follow up.

## Build order

1. **Review the legacy project.** Map existing screens, records, and integrations to this plan. Identify reusable assets and any data that needs to carry over.
2. **Connect the two apps.** Scaffold vinext and Expo. Add `GET /api/v1/health`, check that both mobile platforms can reach it, and verify local D1 and R2 with sample data.
3. **Establish school access.** Set up authentication, create school databases, and use synthetic rosters to test tenant routing and role permissions. Verify that a user from one school cannot access records or files from another.
4. **Build the first check-in end to end.** Let a student enter a score and paragraph, classify it locally, and save it as ciphertext with score and flag. Verify on both mobile platforms that the student can reopen the entry and that plaintext stays off the backend. Confirm that an `Alert` reaches the correct school's counselor queue, that the counselor sees the intended context, and that the case can be resolved.
5. **Complete onboarding and prepare a pilot.** Add roster import, school SSO, password reset and optional alert emails, and the student onboarding and alert messages. Use a separate staging Worker, school databases, and R2 storage. Rehearse any required legacy import, review the alert workflow with school counselors, and test iOS and Android release builds.

## Decisions to confirm before the pilot

### What should the dashboard track?

| View | Candidates to evaluate |
| --- | --- |
| Counselor case queue | Open alerts by status, time waiting for review, assigned counselor, and the next follow-up action. Decide how to sort the queue and handle repeated alerts for the same student. |
| Counselor student view | Recent 1–10 check-in scores, the timing and frequency of `Concern` and `Alert` flags, and prior follow-ups. Decide the default time window, how to show days without check-ins, and which staff can open identifiable records. Journal text stays encrypted with the student's key. |
| School admin console | Roster import status, student account activation, and possible school-level counts of check-ins and case outcomes. Decide whether aggregates belong in the pilot and how to handle groups small enough to identify an individual. |

For each metric we keep, record what decision it supports, how it is counted, its time window, and which roles can see it.

### What use cases and modules should the app include?

| Module | Candidate use cases |
| --- | --- |
| Student mobile app | Link a school account, read the privacy explanation, submit a scored journal entry, reopen past entries, and receive a message after an alert case opens. |
| Counselor dashboard | Review an alert, see permitted student context, arrange a check-in, record the outcome, and add private case notes. Decide who takes ownership of a case and when it can be reassigned or reopened. |
| School admin console | Set up a school, import or correct the student roster, invite staff, and manage staff roles. Decide who can perform each action. |
| Shared backend services | Authenticate users, route requests to the correct school database, and send password resets and optional alert emails. Decide which functions need their own module as the app grows. |

Use the legacy review to confirm which flows already exist. For each candidate, identify who starts it, what counts as success, and what should happen when it fails. Then agree which flows belong in the pilot.

### How should we structure `console_users`, `users`, and `students`?

| Candidate table | Proposed responsibility and open questions |
| --- | --- |
| `console_users` | Staff access to the web console. Decide whether this holds a separate staff identity or a staff role linked to a shared sign-in identity. Define how counselor and admin roles are assigned and whether a staff member can belong to more than one school. |
| `users` | Application sign-in identities. Decide whether it covers only mobile users or everyone who signs in, and which fields belong in the authentication provider. Define how an account links to a school and to its app roles. |
| `students` | The school's roster record for each student, including the encrypted name, email, and school-issued student ID. Define how an imported record exists before sign-up, how it is linked to a verified account, and what happens when a student leaves or transfers. |

Work through two examples before writing migrations. Trace a rostered student from import to first sign-in and check-in, then trace a counselor from invitation to case resolution. For each, decide where the records live, which stable IDs connect them, what must be unique within a school, and how check-ins and alerts reference the student record. Confirm which records belong in a shared identity store and which stay in each school's D1 database.

### Other pilot decisions

- Choose the local classifier and agree how counselors will review flag behavior in English, Malay, and mixed-language entries.
- Decide how students recover journal access after changing or losing a device, and confirm retention for check-ins, roster uploads, and counselor notes.
- Confirm the authentication provider, school SSO requirements, and school database provisioning process.
- Agree with pilot schools on who handles incoming alerts and how in-person follow-up is staffed.
