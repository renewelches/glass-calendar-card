# AGENTS.md

Guidance for coding agents working in this repository.

## What this is

**Glass Calendar Card** — a custom Home Assistant dashboard card (visual card + visual editor) in the
"liquid glass" style. It shows a weekly calendar agenda (next 1–14 days, grouped by day) from Home
Assistant's `calendars` API, with per-calendar names/colors, event-type matching, and a full visual
editor. It ships as a single self-contained JavaScript file.

## Critical facts

- **Zero dependencies, no build step.** There is deliberately no `package.json` and no bundler.
  The file you edit is `dist/glass-calendar-card.js` itself — it *is* the source of truth, not a
  build artifact. Do not add a build pipeline or npm dependencies.
- **No external resources** beyond the allowlist enforced by CI (see below). The only optional
  third-party resource is the Space Grotesk font from Google Fonts; `font: theme` avoids it. The
  demo page additionally loads the MDI webfont from jsDelivr. All other code paths must stay
  self-contained.
- The repo is **HACS-distributed** (`hacs.json`, category `plugin`). Keep `dist/glass-calendar-card.js`
  working as a plain browser module (no imports, no transpile).
- MIT license. Keep `LICENSE` in sync with the repo.

## Layout

```
dist/glass-calendar-card.js   the entire card + editor (source of truth, ~1100 lines, plain browser JS)
test/smoke.js                 Node smoke test (mocked DOM/HA) — run before committing
demo/index.html               standalone demo page (no HA needed)
scripts/external-urls.mjs     supply-chain scan: fails CI on any non-allowlisted external origin
docs/                         screenshots used in the README
.github/workflows/            validate.yml, security.yml, gitleaks.yml, release.yml
.github/                      dependabot.yml, pull_request_template.md
CONTRIBUTING.md, SECURITY.md  contributor and vulnerability-reporting docs
hacs.json                     HACS metadata (name, filename, min HA version)
README.md                     user docs (options table, config, releases)
```

## Common commands

```sh
# run the smoke test (mocked DOM, no browser needed)
node test/smoke.js

# syntax check (same as CI)
node --check dist/glass-calendar-card.js

# external-origin scan (same as Security workflow)
node scripts/external-urls.mjs

# serve the demo page
python3 -m http.server -d . 8080   # → http://localhost:8080/demo/?theme=light or ?lang=de / ?lang=it
```

There is no `npm install` and nothing to compile. Do not introduce a `package.json` unless the
project owner explicitly asks — the zero-dependency design is a deliberate security/supply-chain
decision documented in the README.

## Conventions

- **Edit `dist/glass-calendar-card.js` directly.** Never edit a copy elsewhere. The version
  constant is at the top (`var VERSION = 'x.y.z'`) and appears in the editor footer and console banner.
- Keep the code **dependency-free and browser-native**: plain script that runs without
  transpiling. ES2015 `class` for the custom elements, `var` and `function` everywhere else;
  no `let`/`const`, arrow functions or imports.
- **Escape everything** that lands in `innerHTML` (use the existing `esc()` helper). The smoke test
  and CodeQL guard against DOM XSS; keep this invariant.
- Colors can be `[r,g,b]`, `"#rrggbb"`, `"r,g,b"` etc. — normalize through the existing `rgb()` helper.
- Locale support: the card ships translations (en/de/it, keyed by `hass.locale.language`).
  Keep new UI strings in every locale table and in the smoke test's expectations if it asserts on them.
- The visual editor follows the standard HA card-editor contract (`config-changed` event,
  `setConfig`, the `config` accessor, `static getConfigElement` / `getStubConfig`) — keep those intact.
- New UI strings must be translated; the editor footer and console banner carry the version.

## Testing

`test/smoke.js` is a plain-Node script with hand-rolled DOM/HA mocks (no jsdom). It loads the real
`dist/glass-calendar-card.js`, renders the card, exercises the editor's calendar add/search/validation
flow, and asserts ~20 checks. Run it and keep it green; extend it when you change rendering or the editor.

The smoke test prints `PASS`/`FAIL` per check and exits non-zero on failure. A green run is the
minimum bar; do not commit with failing checks.

## Releases

Releases are **tag-driven**, not manual, and only the maintainer makes them:

1. Bump `VERSION` in `dist/glass-calendar-card.js` through a pull request.
2. After the merge, the maintainer pushes the tag: `git tag vX.Y.Z && git push origin vX.Y.Z`.
3. The `Release` workflow runs the checks (syntax, smoke test, HACS validation) and publishes a
   GitHub release with `dist/glass-calendar-card.js` + `LICENSE`. HACS picks up the new tag.

`main` is release-ready at all times.

## Security / supply chain (do not bypass)

- CI enforces an **allowlist of external origins** via `scripts/external-urls.mjs`. Adding a new
  external resource (new CDN, new font, new script) fails CI by design — only add one if the owner
  explicitly approves, and extend `ALLOWED` in `scripts/external-urls.mjs` in the same change.
- Never load remote code (no `<script src>`, no remote modules). All data comes from the user's own
  Home Assistant instance.
- Do not weaken or delete the `security.yml` / `validate.yml` / `release.yml` workflows.

## CI

- `Validate`: HACS validation, JavaScript syntax, Smoke test.
- `Security`: Third-party URL scan, CodeQL.
- `gitleaks`: secret scan on pull requests and `main`.
- `Release`: tag-triggered checks and publish.
- Actions are locked to commit SHAs in `.github/workflows/actions.lock`; `uses:` lines carry version tags. After changing a workflow, run `gh actions-lock` and commit the result. Never edit the lockfile by hand. Dependabot updates it weekly.
  All workflows use the same Node LTS version.

## Git workflow

- Never push to `main`. Work on a branch and open a pull request.
- Agents never merge, tag or release; the maintainer does.
- Commit messages: short imperative summary; release-related commits use `v1.1.x: summary`.
- Update the README (options table, config examples, release notes) when behavior changes.
- Keep `hacs.json` and the README install instructions accurate — this is a HACS-distributed card.
