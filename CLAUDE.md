# GridRace

Sudoku solver, generator and solver race: four instrumented solvers (brute force,
bitmask, MRV + propagation, Dancing Links) in Rust, compiled to WebAssembly and run in a
Web Worker; a React + TypeScript + Vite + Tailwind front end; a static site on Cloudflare
Pages at gridrace.dhruvgoyal.tech. No backend.

This file is the project's constitution. It binds every change, human or AI. To weaken
a rule, change this file in its own commit and say why.

| Milestone | Scope | State |
|---|---|---|
| M1 | Rust core: four solvers, counters, traces, generator, tests, fuzzing, benchmarks | done |
| M2 | Human-style solver, hints that explain why, difficulty grading, graded corpus | done |
| M3 | Web app: DESIGN.md first, play, race with replay, hints, generator, paste, bench | done |
| M4 | PWA, SEO, Lighthouse, Cloudflare Pages, e2e on the live site | done |

Docs: [README.md](README.md) (for interviewers), [docs/BENCHMARKS.md](docs/BENCHMARKS.md)
(method and numbers), [docs/DEPENDENCY_EXCEPTIONS.md](docs/DEPENDENCY_EXCEPTIONS.md),
[PRODUCT.md](PRODUCT.md) (users, purpose, principles), [DESIGN.md](DESIGN.md) (the UI's
visual contract; `scripts/contrast.mjs` checks its colours), `.impeccable/surfaces/`
(per-route direction contracts, development only: never shipped in the bundle).

## How we work

- **Verify, never guess.** Every version, API and claim is checked against an official
  doc, a registry or a run. A number in a doc comes from a command someone can rerun.
- **Direct to main, one commit per logical piece.** No branches, no pull requests.
  `bash scripts/gate.sh` passes before every commit. Then push. If CI goes red, the next
  commit fixes it. Never force-push main.
- **Identity.** Every commit is authored and committed by the owner only, set in the
  repo's local git config. No co-author trailer, no generated-by line, and no mention of
  any AI tool in a commit message, tag, release or other GitHub-visible metadata.
  Attribution is off in the git-ignored `.claude/settings.local.json`. After each commit,
  `git log -1 --format='%an <%ae> | %cn <%ce>%n%B'` must show only the owner. If that
  can't be guaranteed, don't commit: give the owner the commands.
- **A red gate stops the line.** No `--no-verify`, no disabling a test to get green.
- **Say what's unfinished.** Open risks stay visible in the doc that owns them.

## Dependencies

- **14-day rule.** Adopt only a release published at least 14 days ago (crates, npm, the
  Rust toolchain, dated nightlies, GitHub Actions). If the newest is younger, take the
  newest that is older. `scripts/check-deps.mjs` enforces it for lockfiles and toolchains.
- **Exact pins.** Crates as `=x.y.z`, npm without `^` or `~`. Lockfiles committed.
  `--locked` / `npm ci` in CI. A too-new transitive crate is held back with
  `cargo update -p <crate> --precise <version>` (fuzz/: `cc` at 1.10.0; root: `itoa` 1.0.18,
  `syn` 3.0.9). npm `overrides` (web/ forces fixed minimatch and cross-spawn releases, deploy/
  fixed minimatch, glob and ws) are recorded in docs/DEPENDENCY_EXCEPTIONS.md,
  "Overrides", and expire 2027-03-31; check-deps fails on an unrecorded, mismatched or expired one.
- **Clean audits.** `cargo deny check` (advisories, licences, sources) and `npm audit`.
- **Security exception:** a fix for a published advisory may be younger than 14 days.
  Record it in docs/DEPENDENCY_EXCEPTIONS.md with the advisory, the date and an expiry.
- **The solver core has no dependencies.** Keep it that way; add one only if the
  alternative is clearly worse.
- Actions pinned by commit SHA, images by digest (`scripts/check-workflows.mjs`).

## Solver invariants (never weaken without explicit approval)

- Counters mean the same in every solver (definitions in `crates/core/src/search.rs`):
  nodes = placements tried (guessed or forced), backtracks = guesses undone,
  checks = legality queries. Brute force and bitmask visit identical trees; a test
  asserts it.
- Traces record placements and undos only, stop at the caller's cap, and say when they
  were capped. Never send an unbounded trace across the WASM boundary.
- Every search honours `node_limit` and reports `aborted`; the browser always sets one.
- The core never uses `std::time`, threads or I/O: it must build for
  `wasm32-unknown-unknown` (CI checks). Callers time the solve.
- Givens are validated before any search; conflicts are returned, never panicked on.
  Nothing reachable from untrusted input panics (the fuzzer checks).
- A generated puzzle has exactly one solution (counted to 2), and difficulty is graded
  by the hardest technique needed, not by the number of empty cells.
- Human techniques are deductions: no placement or elimination may contradict the
  solution (property tests and the fuzzer check). The order follows Sudoku Explainer's
  ratings as cited in `human.rs`; a new technique gets its rating from the same source.
- Unique rectangle assumes exactly one solution: anything that runs the human solver on
  a puzzle that might have several (pasted input) checks uniqueness first, as `hint` does.
- Explanations state only what is true at that step (after eliminations, "already in
  its row" can be false). A hint chain keeps only the steps its placement needs.
- The benchmark corpus is generated by this repo (`examples/corpus.rs`, MIT, about a
  minute) and CI checks it matches the committed `data/`. No third-party puzzle set
  without a recorded licence (docs/BENCHMARKS.md, "Corpus").

## Testing and CI

- Web: Vitest units, Playwright e2e against the production build on desktop and a
  390 px phone, axe (WCAG 2.1 AA) in both themes, and any console error fails a test.
  `node web/scripts/shots.mjs` captures review screenshots into `.review/` (ignored).
- CI (`.github/workflows/ci.yml`): policy scripts, gitleaks, fmt, clippy pedantic
  `-D warnings`, tests, wasm32 build, bench compile, corpus check, cargo-deny, and
  2 minutes of fuzzing on nightly-2026-10-28.
- Property tests use the crate's own seeded PRNG: a failure prints a seed that
  reproduces it.
- Piped CI steps use `set -o pipefail`.
- `exceptions.yml` runs the dependency check daily. GitHub disables scheduled
  workflows after 60 days without activity: check `gh workflow list` after a quiet spell.

## Deployment

Live at https://gridrace.dhruvgoyal.tech (fallback https://gridrace.pages.dev): static
files on Cloudflare Pages (free tier), project `gridrace`, DNS on Cloudflare. CI deploys
every push to `main` once all its other jobs are green. Nothing bills while idle, so
there are no up/down scripts; the README says so. Cloudflare Web Analytics is off for the
dhruvgoyal.tech zone (it injected a third-party script the CSP blocks; the footer
promises no tracking).

- CI's last job deploys `web/dist` with wrangler pinned in `deploy/` (its own lockfile,
  checked by the dependency policy), after every other job passes on `main`. It needs the
  repo secrets `CLOUDFLARE_API_TOKEN` (a custom token: Account / Cloudflare Pages / Edit
  on this one account, nothing else) and `CLOUDFLARE_ACCOUNT_ID`; without them it skips.
  No Cloudflare GitHub app has repo access.
- Headers live in `web/public/_headers`: strict CSP (`script-src 'self'
  'wasm-unsafe-eval'`, `style-src 'self'`, no inline anything), COOP/COEP for precise
  timers, HSTS. `web/scripts/serve.mjs` serves `dist` with the same file, and the e2e
  suite runs on it, so a CSP regression fails locally before it ships.
- Offline: `vite.config.ts` emits `sw.js` precaching every built file; the e2e suite
  reloads offline and plays.
- Routes: the build writes `play.html`, `bench.html` (own title and canonical) and
  `404.html` (`noindex`). With a top-level 404.html, Pages serves unknown paths with
  status 404 instead of falling back to the app; `serve.mjs` matches this and an e2e test
  checks the status. Adding a route means adding it to `ROUTES` and `routePages()`.
- `web/scripts/assets.mjs` renders the icons and the OG image from HTML; rerun it when
  the brand or the quoted medians change.
- After each deploy, CI's report-only Lighthouse job runs `deploy/lighthouse.mjs`: three
  runs per preset against the live site, median and range in the job summary. Targets:
  SEO, Accessibility, Best Practices 100; Performance >= 95 on the landing page. Local
  mobile runs on the dev laptop swing widely with its load; trust the CI median.
- deploy/'s glob, minimatch and ws overrides keep Lighthouse's error reporter and
  wrangler off known advisories; they hold only while the Lighthouse job keeps passing (see the overrides
  table for their expiry).

## Environment

Windows 11, Git Bash. Rust through rustup (`~/.cargo/bin`, not on the default PATH of
every shell: `export PATH="$HOME/.cargo/bin:$PATH"`). Node through nvm-windows
(`.nvmrc`). MSVC Build Tools for the native target.

- rust-analyzer can lock files under `target/debug/incremental`; the gate sets
  `CARGO_INCREMENTAL=0`.
- The laptop CPU is hybrid (P and E cores): benchmark numbers come only from `scripts/bench.ps1`, which pins
  the run to CPU 0 at high priority. Compare builds only within one session (thermal drift).
