# Gotham Protocol — Atomic 10-Day Campaign

A local-first Batman-themed study campaign for **Tuesday 1 December through Thursday 10 December 2026**, across five subjects: Neuroanatomy, Anatomy, Microbiology, Bulgarian Language, and Internal Organs & Histology.

## Run and deploy

```sh
npm ci
npm run dev
npm run build
node scripts/package-site.mjs
```

Upload `dist/` to Netlify, or unzip `dist/downloads/gotham-protocol.zip` and upload that folder. The built `index.html` embeds the application, fonts, and illustrations. Keep the manifest, service worker, and `icons/` beside it for offline and home-screen support. Use **Home screen setup** in the command center for phone instructions and a downloadable package.

## Study model

- The existing Gotham/Dark Knight interface, artwork, animations, audio, controls, PWA manifest, home-screen icon and visual design are retained. The campaign data and task identity/sync logic are updated; the design system is not redesigned.
- The five supplied subject plans are mapped to 10 days, 1–10 December 2026.
- Each numbered theory topic, numbered practical, histology slide, and separately assigned practical/revision activity is an independent checkable task. No numbered Microbiology practicals are combined: P1–P30 each have their own checkbox.
- Anatomy preserves all 54 numbered theory topics and separates practical lab activities, palpation, specimen work, dissection actions, pin drills and anchor drawings.
- Neuroanatomy preserves the numbered theory topics, separates slide identification/revision, specimen work, diagrams and pathway tasks.
- Internal Organs & Histology preserves the 16 syllabus theory topics (46–60 and 87), the 23 individual slide identifications, spatial tasks and the final mock.
- Bulgarian grammar, vocabulary and semester-unit activities are split into individually checkable objectives wherever the plan gives separate section or unit identifiers.
- Every task has a unique stable ID. This is what allows the same completion state to be recognised on iPhone, MacBook and iPad.
- Nightly triage remains separate from the subject tasks, so review does not inflate the syllabus task count. The current campaign contains 627 individually checkable objectives across the five subjects.

## Controls and storage

Enter deploys from the start screen. Keys 1–5 switch subjects, left/right change day, F toggles focus, M toggles sound and P pauses. Escape closes a dialog or pauses the current session. Shortcuts do not intercept typing in notes.

Progress is stored locally under `gotham-protocol-atomic-20261201-v3`. The previous campaign is migrated only where a completion maps unambiguously to one task in the new catalogue. Historical score records, focus time, sound preference and notes are retained; old positional checkmarks are not blindly copied to unrelated tasks. Reset clears the current run while preserving local records.

## Cross-device cloud backup

GitHub remains the version-controlled source of the application. Supabase stores the authenticated cloud save. See [CLOUD-BACKUP-SETUP.md](./CLOUD-BACKUP-SETUP.md) for setup. After the site is deployed with `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`, sign into the same Supabase account on all three devices. Updates are uploaded after a short debounce and remote changes are checked every 12 seconds. This is periodic sync, not instant realtime.

## Checks

```sh
npx tsc --noEmit
./node_modules/.bin/esbuild scripts/logic-test.ts --bundle --platform=node --format=cjs --outfile=/tmp/gotham-test.cjs
node /tmp/gotham-test.cjs
npm run build
```
