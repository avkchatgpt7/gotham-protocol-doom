# Gotham Protocol — Atomic 10-Day Campaign

## Scope
- Preserves the existing Batman/Gotham visual system, artwork, layout, components, typography, colours, animations, sounds, navigation, manifest and home-screen icon.
- Replaces campaign task data and updates task identity/cloud-save versioning only.
- Uses the supplied Part 1 plans for 1–10 December 2026 as the content source.

## Independent task catalogue
- Neuroanatomy: 129 tasks
- Anatomy: 208 tasks
- Microbiology: 115 tasks (60 theory topics and all 30 numbered practicals individually)
- Bulgarian Language: 112 tasks
- Organs & Histology: 63 tasks (16 unique syllabus theory topics, peritoneum split into its three planned sessions, 23 slide identifications plus the final mock)

**Total: 627 independently checkable tasks.** Every task has a unique stable ID. Explicit syllabus identifiers and task names are retained in task titles wherever the plan provides them. Combined practical-number ranges and semester-unit ranges are split into individual entries.

## Sync
- GitHub remains the version-controlled application source.
- Supabase remains the authenticated cloud save store.
- All devices must use the same deployed build and sign into the same Supabase account.
- Task completions use stable task IDs. Same-version saves merge by those IDs.
- The save schema is versioned to v3. During migration, only unambiguous syllabus-reference checkmarks are carried over; old positional checkmarks are not blindly copied onto different tasks. Historical score records and notes are retained.
- Existing periodic sync remains in place (remote checks every 12 seconds; local changes upload after a short debounce).

## Build
`npm ci && npm run build`

No deployment has been performed. Dependency installation timed out in this build environment, so a full Vite production build could not be verified here. Static plan-data validation and TypeScript syntax checks (excluding the declaration-only `src/vite-env.d.ts`) passed.
