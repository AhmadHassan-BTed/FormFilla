# Contributing to FormFilla

Thank you for considering contributing to **FormFilla**! We welcome bug reports, dictionary/rule improvements, new ATS adapters, documentation updates, and feature PRs.

Please read and follow our [Code of Conduct](./CODE_OF_CONDUCT.md) in all interactions.

---

## Getting Started

1. **Fork** the repository on GitHub (`AhmadHassan-BTed/FormFilla`).
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/<your-username>/FormFilla.git
   cd FormFilla
   git remote add upstream https://github.com/AhmadHassan-BTed/FormFilla.git
   ```
3. **Install dependencies** and verify your environment:
   ```bash
   npm ci
   npm run build
   npm run test
   ```

See [DEVELOPER.md](./DEVELOPER.md) for full architecture and debugging notes, and [MAINTENANCE_GUIDE.md](./MAINTENANCE_GUIDE.md) for extending field-recognition rules.

---

## Branch Naming Conventions

Create a descriptive branch from the latest `main`:

- `feat/<short-description>` — new features, platform adapters, or rule sets
- `fix/<short-description>` — bug fixes and matching accuracy fixes
- `docs/<short-description>` — documentation updates
- `chore/<short-description>` — tooling, CI, or dependency maintenance

---

## Commit Message Style

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<optional-scope>): <imperative summary>
```

Examples:
- `feat(adapters): add Workday multi-select combobox support`
- `fix(matching): avoid false positives on phone extension fields`
- `docs: document local debugging workflow`
- `chore(release): bump version to v0.1.3`

---

## Pull Request Process

1. Keep PRs focused on a single bug, adapter, rule update, or enhancement.
2. Add or update unit/fixture tests under `tests/` for matching, filling, or parser changes.
3. Never commit personal profile data, real API keys, or `.env` files.
4. Run the full verification checks before opening your PR:
   ```bash
   npx tsc --noEmit
   npm run build
   npm run test
   ```
5. Open a Pull Request against `main` with a clear summary of **what changed**, **why**, and **how you tested it** (linking any related issue, e.g., `Fixes #12`).
