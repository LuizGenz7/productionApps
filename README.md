# DevSphere production API — Next.js 16

This project is the server-side API implementation foundation for the DevSphere Android app. It uses Next.js 16.5.0 App Router, TypeScript strict mode, Turbopack, Tailwind CSS 4.3.5, Firebase Admin/Firestore, Cloudinary signed uploads, Gemini and Lipila. It uses `proxy.ts` (Next.js 16 naming) rather than `middleware.ts`.

## Important deployment boundary

The source is an implementation baseline, not a verified complete production release. It has not been connected to your Firebase project or provider merchant accounts, and the integration tests against real provider sandboxes have not been run. Configure the existing environment variables in Netlify before deploying. Do not paste secrets into source control or chat.

## Install and run

```bash
cp .env.example .env.local
# Fill the existing variables with your production values
npm install
npm run audit
npm run typecheck
npm run dev
```

Production build:

```bash
npm run build
npm start
```

Netlify deploys using `netlify.toml` and `@netlify/plugin-nextjs`. The API uses Node.js runtime because Firebase Admin requires Node APIs. The Android base URL remains `https://devsphereio.netlify.app/api/v1/`.

## Authentication contract

- Android Firebase Authentication SDK performs email/password registration, login, verification and password reset.
- Android sends `Authorization: Bearer <Firebase ID token>` to protected endpoints.
- The API verifies the ID token with Firebase Admin (`verifyIdToken(token, true)`) and uses the verified Firebase UID as the account ID.
- `/auth/register` and `/auth/login` synchronize the Firebase identity with `accounts/{uid}` and `profiles/{uid}`. They never issue JWT or refresh tokens.
- `/auth/logout-all` calls Firebase Admin `revokeRefreshTokens(uid)`. Per-device logout deactivates that app device record; it does not claim to revoke a single Firebase refresh token.
- Password reset and email verification remain Firebase client SDK operations. There is no `/auth/refresh` implementation.

## Firebase project setup

`firebase.json` and `.firebaserc` wire this repo to the Firebase project `devsphere-7d5c7` (taken from `FIREBASE_STORAGE_BUCKET`) for Firestore rules and indexes. Change the project ID in `.firebaserc` if that is not the right project.

```bash
npx firebase-tools login
npm run firebase:deploy          # rules + indexes
npm run firebase:deploy:rules    # rules only
npm run firebase:deploy:indexes  # indexes only
```

Runtime Admin SDK initialization stays in `lib/firebase.ts` and reads `FIREBASE_SERVICE_ACCOUNT_JSON`. `firebase-tools` is run through `npx`, so it is not added as a dependency.

## Caching policy

Only stable public catalogues and legal definitions receive a 30-day shared CDN cache (`s-maxage=2592000`) with stale-while-revalidate. Account data, feeds, posts, messages, notifications, payments and all authenticated responses are `private, no-store`. Do not set a global 30-day cache on API responses: that would expose stale/private data. Catalogue mutations must be paired with cache invalidation when an admin catalogue editor is introduced.

## Existing environment variables

`.env.example` contains only the approved variable names. No additional service, database, cache product, queue, email provider or secret variable has been added. Firebase service account JSON is server-only. Cloudinary and Gemini/Lipila credentials never enter the Android APK.

## Data model

Firestore collection names and core fields follow the Android server build specification: `accounts`, `profiles`, `relationships`, `uploaded_assets`, `posts`, `comments`, `communities`, `community_members`, `projects`, `project_members`, `project_applications`, `project_invitations`, `project_discussions`, `project_resources`, `conversations`, `messages`, `notifications`, `notification_preferences`, `devices`, `ai_conversations`, `ai_messages`, `ai_usage`, `support_contributions`, `supporters`, `reports`, and idempotency/supporting collections.

## Known production gates — must pass before release

1. Configure Firebase service account, Firestore rules/indexes, and verify UID sync against the actual Firebase project.
2. Confirm all 169 Retrofit method declarations in `docs/android-endpoints.txt` against the current APK DTOs and finish exact route-by-route contract coverage.
3. Add/verify every composite Firestore index required by the query patterns; Firestore returns an index-required error until these are created.
4. Run Cloudinary signed upload/complete/delete tests against the configured cloud, including expiry, checksum, MIME, size and ownership.
5. The server now uses the payer mobile-money number explicitly supplied by the owner: `260768184646`. Lipila mobile-money collection charges the `accountNumber` in the request, so this is the wallet that receives the collection prompt. Confirm that this is the intended payer wallet before enabling contributions.
6. Confirm Lipila production webhook signature headers/algorithm with the merchant dashboard. The app API contract requires `X-Lipila-Signature`; do not enable live callbacks until the exact provider signature format has been confirmed.
7. Test Gemini usage quotas and SSE/JSON behavior; test FCM delivery on physical Android devices. FCM currently sends immediately and records failures; a durable scheduled retry worker is not included.
8. Add authorization tests for every resource action, private community/project visibility, blocks, message requests and moderation. Review every generic route operation before release.
9. Run load, dependency audit, secret scan, backup/restore and production readiness checks.

Run `npm run audit` for the static Android endpoint/environment/version checks. See `docs/KNOWN-LIMITATIONS.md` and `docs/release-test-matrix.md` for the remaining live verification gates. A successful deployment/build is not the same as verified provider integration. The API intentionally does not fake successful payment, email, upload or push results.
