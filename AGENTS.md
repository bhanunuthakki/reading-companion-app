# Reading Companion — Project Rulebook

Ambient research partner for readers: tap glasses, capture the current page, run research, and answer by audio (`v0` = manual-capture only).

## Owners and working map

- Product and design: `staged-roadmap.md` (canonical framing), `architecture.md`, `DEFINITIONS.md` (use terms verbatim), `docs/UI_CONTRACT.md`.
- Surface owners: `core/README.md` (`core/AGENTS.md`), `clients/web/README.md`, `clients/meta-rbd/README.md`, `clients/meta-rbd/web-app/README.md`, `clients/meta-rbd/dat-android/README.md`, `clients/android-xr/README.md`, `v0-web/README.md`.

## Data, privacy, and device boundaries

- Persistence is file-based (`core/src/sessionStore.ts`, `threadStore.ts`, `jobStore.ts`); Core state is authoritative over client views. Secrets live in `core/.env`; route outbound errors through `core/src/redact.ts`.
- Capture occurs only after an explicit user gesture in `v0`, with perceptible capture/recording state. Do not retain raw images or audio by default—persist derived extracts only. A passive watcher requires a separate consent/privacy review.
- Never present simulator, mock, or browser behavior as physical-device proof. Report Core tests, browser smoke, emulator build/test, physical-device evidence, and deployment verification separately.

## Validation

- Core gate: `cd core && npm run typecheck && npm test` (render: `cd core && npm start`).
