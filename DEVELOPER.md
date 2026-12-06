# Developer Guide

This guide covers local setup, codebase architecture, environment configuration, build/test commands, and debugging tips for **FormFilla**.

---

## Prerequisites

- **Node.js** `20+` (matches `.github/workflows/ci.yml`)
- **npm** `10+`
- **Google Chrome** or a Chromium-based browser (Manifest V3 extension loading)

---

## Local Setup

```bash
git clone https://github.com/AhmadHassan-BTed/FormFilla.git
cd FormFilla
npm ci
npm run build
```

### Load the Extension Locally

1. Open `chrome://extensions` in Chrome.
2. Enable **Developer mode** (top right).
3. Click **Load unpacked** and select the generated `dist/` directory.
4. After making edits, re-run `npm run build` (or run `npm run watch`) and click the **Reload** icon on the FormFilla card in `chrome://extensions`.

---

## Folder Structure

```text
FormFilla/
├── manifest.json              # Chrome Extension Manifest V3 definition
├── scripts/
│   ├── build.js               # esbuild bundler + asset copy to dist/
│   ├── pack-for-store.js      # Packages dist/ for Chrome Web Store upload
│   ├── evaluate-formfactory.js# Benchmark harness against form fixtures
│   └── evaluate-mind2web.js   # Benchmark harness against Mind2Web samples
├── src/
│   ├── background/            # Extension service worker
│   ├── content/
│   │   ├── adapters/          # ATS platform adapters (Workday, Greenhouse, Lever, generic)
│   │   ├── core/              # Fill orchestrator and profile value-path lookup
│   │   ├── dom/               # Field scanner, signal extractor, repeated-block & mutation watcher
│   │   ├── fill/              # Native setters, select/combobox/date/file/radio/checkbox fillers
│   │   ├── matching/          # Normalization, fuzzy matching, scoring, Kuhn-Munkres assignment
│   │   └── ui/                # Review highlighter and interactive target mapper
│   ├── options/               # Options page UI and profile section HTML fragments
│   ├── popup/                 # Browser action popup UI
│   ├── shared/
│   │   ├── config/            # Runtime configuration loader
│   │   ├── constants/         # Abbreviations, degree rankings, shared constants
│   │   ├── dictionary/        # rules.json & profile-template.json
│   │   ├── messaging/         # Background <-> content message contracts
│   │   ├── storage/           # Local storage, IndexedDB files, learned rules & feedback
│   │   └── types/             # Shared TypeScript types
│   └── themes/                # Light, dark, brutalist-light, and brutalist-dark CSS themes
└── tests/                     # Vitest unit & fixture integration suites
```

For deep guidance on extending field-recognition rules and adapters, also see [MAINTENANCE_GUIDE.md](./MAINTENANCE_GUIDE.md).

---

## Environment Variables

Copy `.env.example` to `.env` if you need custom local overrides (`.env` is git-ignored):

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `DEBUG_MODE` | `false` | Enables verbose console diagnostics during field scanning and matching. |
| `MOCK_STORAGE` | `false` | Uses in-memory storage instead of `chrome.storage` during local testing. |
| `BYPASS_CONFIRMATIONS` | `false` | Auto-approves critical fields in local dev only (never enable in production). |
| `FIREBASE_API_KEY` ... `FIREBASE_APP_ID` | — | Optional Firebase Web App credentials if developing cloud rules sync locally. |

---

## Build, Test & Typecheck Commands

| Command | Description |
| :--- | :--- |
| `npm run build` | Compiles TypeScript bundles via `scripts/build.js` into `dist/`. |
| `npm run watch` | Rebuilds `dist/` automatically on file changes. |
| `npm run test` | Runs the Vitest test suite once (`vitest run`). |
| `npm run test:watch` | Runs Vitest in interactive watch mode. |
| `npx tsc --noEmit` | Runs strict TypeScript static type-checking without emitting files. |
| `npm run pack` | Packages the production build for Chrome Web Store submission (`scripts/pack-for-store.js`). |

---

## Debugging Tips

- **Content Script & Matching Logs:** Open DevTools on the target application page (`F12`), switch the Console context selector to **FormFilla**, and inspect scanner/scorer output with `DEBUG_MODE=true`.
- **Service Worker Logs:** Go to `chrome://extensions`, click **Inspect views: service worker** under FormFilla to view background logs and errors.
- **Options & Popup UI:** Right-click inside the popup or options page and choose **Inspect** to debug DOM state, CSS themes, and `chrome.storage.local` data under the **Application** tab.
- **Reproducing Portal Bugs:** Save a minimal sanitized HTML snippet under `tests/fixtures/` and add a Vitest test in `tests/` (see `tests/scorer.test.ts` and `tests/phone_fill.test.ts` for examples).
