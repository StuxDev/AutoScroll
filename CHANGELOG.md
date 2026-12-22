# Changelog

All notable changes to AutoScroll are documented here. Each release's sections come in this order: Added, Changed,
Fixed, Removed, Security, Deprecated.

The repo-root version in `VERSION.md` follows [Date Versioning](https://datevers.ing) (earlier releases used Semantic Versioning).
Note this root version tracks the *repository* (docs, scripts, both apps
together) — it's separate from the independent `frontend/package.json` and
`backend/package.json` versions described in the README's Versioning section.

Since v26.10.23 this project uses [Date Versioning](https://datevers.ing) (`YY.MM.DD`, the UTC release date, with `-1`, `-2`… for later releases the same day); earlier releases used Semantic Versioning.

## v26.12.22

### Changed

- The README's footer is the standard Stux.Dev one, the same in every Stux.Dev repository: built and maintained by Stux.Dev, hosted by Stuxedo, part of the Stux.Group brand of businesses.

## v26.11.15-2

### Changed

- Dependabot's update pull requests (frontend and backend) now target `test` instead of `main`, so dependency updates go `test` → `staging` → `main` like any other change. Dependabot reads this from `main`, so it takes effect once this release is live.

## v26.11.15-1

### Changed

- Releases go live through a `staging` branch: `test` → `staging` → `main`, each step a pull request reviewed and merged by Leo. Nothing is pushed to `staging` or `main` directly. `commit.sh` / `commit.bat` now refuse to run on `staging` or `main`, and after tagging they print the push command and both `gh pr create` commands. CONTRIBUTING has a "Branches and going live" section, the README's Versioning section says so, and CI also runs on `staging` (deploys stay on `main`).

## v26.11.15

### Added

- `dev-server.sh`/`.bat` take `--lan`, so the frontend can be opened from a phone or another device on the local network: it listens on all interfaces (`0.0.0.0`) instead of `127.0.0.1` only, and prints the addresses to open, one per IPv4 address (usually the `192.168.x.x` one). Without it the server stays on `127.0.0.1`. The README and CONTRIBUTING describe it. With `--lan`, Vite listens on all interfaces and the frontend calls the Functions emulator through Vite (`/__emulator/...`, forwarded to `127.0.0.1:5001` with a localhost origin), because a phone can't reach the emulator on `127.0.0.1`; the emulator itself stays local.

### Changed

- `VITE_PROXY_BASE_URL` may be a path on the frontend's own address as well as a full URL; the frontend resolves it against the page's address.

## v26.11.13-1

### Fixed

- `commit.sh` and `commit.bat` now end by suggesting a push to the `test` branch and a pull request into `main`, instead
  of a push straight to `main`, which skipped the review flow.

## v26.11.13

### Changed

- The Imprint page gives Stux Group Ltd's new registered office: 124 City Road, London, EC1V 2NX, England, United Kingdom (the company
  number and registration are unchanged), and its "Last updated" date is now November 2026.

## v26.11.07

### Added

- A `frontend` CI job that installs from the lockfile, runs ESLint (without `--fix`) and builds the frontend, so lint
  can't quietly break again.

### Fixed

- The frontend's ESLint couldn't start: `eslint.config.js` imports `@eslint/js` and `globals`, which weren't in
  `frontend/package.json`. Both are now dev dependencies (at the versions already in the tree).
- With it running, ESLint was also linting the build output in `dist/` (its `ignores` sat in a block with `files`,
  so they didn't apply globally), couldn't parse TypeScript in `.vue` files, and didn't know Vite's `__APP_VERSION__`.
  The config now has a global ignores block, the TypeScript parser for `.vue` scripts, and that global.
- The lint errors that left in the source: an unused catch variable and an untyped catch in `stores/gallery.ts`, a
  ternary used as a statement, and the `contain` prop on the media overlay's image, which Vuetify 3 no longer has
  (it already shows the whole image by default). The three places that describe Reddit's raw, untyped JSON keep `any`,
  each with a one-line ESLint exception saying why. Lint now reports no errors; 176 formatting warnings remain.

## v26.11.06-2

### Added

- A `test` branch. Work happens on `test`, and changes reach `main` only through a pull request from `test`, which needs CI to pass and is reviewed and merged by Leo; release commits and tags are made on `test` and go live when it's merged. CONTRIBUTING has a Branches section, its release steps end by pushing `test` and opening that pull request, and the README's Versioning section says so.
- `.github/workflows/ci.yml`, which runs `tests/version.sh` and `tests/discord-embed.mjs` on pushes to `main` and `test` and on pull requests.

### Changed

- CodeQL also runs on pushes to `test`.

## v26.11.06-1

### Fixed

- The footer said no personal data is collected or stored, and the README said no IP addresses are stored. Both now say
  what actually happens: your IP address is kept briefly, base64-encoded, to enforce per-IP rate limits, and an hourly
  cleanup deletes it. The Privacy Policy already said so; it now also says base64 is an encoding, not encryption, and is
  dated November 2026.

## v26.11.06

### Changed

- The README documents `VITE_PROXY_BASE_URL` and `ADMIN_UPLOAD_SECRET`, lists `tests/` and the dev server in the project
  structure, says the root version is separate from the two apps' `package.json` versions, and gives the pre-release
  tests. Its footer's Stux.Dev icon follows GitHub's light or dark theme instead of using the GitHub avatar.
- CONTRIBUTING's release steps run `tests/discord-embed.mjs` too, and it no longer says there are no automated tests.
- `docs/install-frontend.md` asks for Node.js 20.19+ or 22.12+ (Vite 7's minimum; it said 18+), creates `.env.local`
  without copying a `.env.example` that doesn't exist, and documents `VITE_PROXY_BASE_URL`.
- This changelog's intro gives the house section order instead of citing Keep a Changelog, and no longer calls itself the
  project's first entry. An empty `[Unreleased]` heading left between old releases is gone.

### Removed

- A macOS `.DS_Store` file that had been committed by mistake. `.gitignore` now keeps it out.

## v26.10.23

### Added

- A Discord component embed (`discord:component-embed` JSON in the page head) so links to AutoScroll show a rich preview in Discord, plus `tests/discord-embed.mjs` to validate it
- A full favicon set: `favicon.ico`, `apple-touch-icon.png`, `site.webmanifest` (192, 512 and maskable 512 icons), linked from `index.html`, and served as `application/manifest+json` on Netlify
- `tests/version.sh`, which checks that `VERSION.md` is a valid Date Version, a real calendar date not in the future, and the same as the newest entry in this changelog

### Changed

- Switched from Semantic Versioning to [Date Versioning](https://datevers.ing): releases are numbered by their UTC release date as `YY.MM.DD`, with `-1`, `-2`… for later releases the same day. This release follows v2.3.9
- The footer and side-panel version now read the repo-root `VERSION.md` instead of `frontend/package.json`
- Replaced the unused `manifest.json` with `site.webmanifest`
- `commit.sh` and `commit.bat` refuse a `VERSION.md` that isn't a valid Date Version or is dated in the future (UTC), and warn when it's dated before today
- `README.md` and `CONTRIBUTING.md` describe Date Versioning and the release steps

## [2.3.9] - 2026-10-09

### Changed

- The logos and icons in the Markdown docs (README and the like) follow GitHub's light or dark theme, using each brand's `logo-light`/`logo-dark` and `icon-light`/`icon-dark` files

## [2.3.8] - 2026-10-09

### Changed

- The logos and icons in the Markdown docs (README and the like) follow GitHub's light or dark theme, using each brand's `logo-light`/`logo-dark` and `icon-light`/`icon-dark` files

## [2.3.7] - 2026-09-26

### Fixed
- The grouped `/frontend` ESLint update tried to take ESLint itself to v10, which several plugins don't support yet (they peer-depend on `eslint ^8 || ^9`), so that part still failed. Dependabot now skips ESLint major versions for `/frontend` until the plugins catch up; minor and patch updates still come through

## [2.3.6] - 2026-09-26

### Fixed
- One `/frontend` Dependabot update still failed: bumping `eslint-plugin-vuetify` alone pulled in an `eslint-plugin-vue` needing a newer `vue-eslint-parser` than the rest of the ESLint tooling allowed, which `strict-peer-dependencies` rejects. `/frontend` ESLint packages (`eslint*`, `@eslint/*`, `@vue/eslint-config-*`, `vue-eslint-parser`, `typescript-eslint`, `@typescript-eslint/*`) are now grouped so Dependabot updates them together in one PR

## [2.3.5] - 2026-09-26

### Changed
- `vite-plugin-vue-layouts` (0.11.0, which only supports Vite 4–5) replaced with its maintained drop-in fork `vite-plugin-vue-layouts-next` (3.0.0, Vite 7 support), updated in `vite.config.mts`, `tsconfig.json` and the layouts README
- Frontend version bumped to 2.3.2 (`frontend/package.json`)

### Fixed
- Dependabot's weekly `/frontend` updates had failed every week since 7 September:
  - `frontend/.npmrc` enforces `strict-peer-dependencies`, but the lockfile already had unmet peers from the unused `eslint-config-standard` (an ESLint 8 config; the project's flat config on ESLint 9 never loaded it) and the layouts plugin above. `eslint-config-standard` is removed
  - Dependabot proposed releases younger than `.npmrc`'s 7-day `minimum-release-age`, which pnpm refuses to install. `/frontend` now has a matching 7-day Dependabot `cooldown`

## [2.3.4] - 2026-09-26

### Changed
- The in-app changelog page (`frontend/src/pages/changelog.vue`) now sorts each release's `###` sections into a fixed order — Added, Changed, Fixed, Removed, Security, Deprecated — at render time, rather than trusting the order `CHANGELOG.md` lists them in; unknown section types go last
- Changelog type badges now use the fixed family palette — Added `#2ecc71`, Changed `#3ba7ff`, Fixed `#ffa64d`, Removed `#ff4d4d`, Security `#b06bff`, Deprecated `#8a8a94` — as tinted badges (coloured text on a light tint of the same hue), with darker variants of each for the light (`redditLight`) theme
- CHANGELOG sections reordered to Added, Changed, Fixed, Removed, Security, Deprecated
- Frontend version bumped to 2.3.1 (`frontend/package.json`)

## [2.3.3] - 2026-09-16

### Changed
- `README.md`'s tagline was wrapped in `**bold**` — changed to the `### *italic*` heading style used for taglines elsewhere in the family.

## [2.3.2] - 2026-09-16

### Fixed
- The Imprint page's Operator section had a muddled ownership chain ("built and maintained by Stux.Dev Labs, a personal project of Stux.Dev... part of the Stux.Group brand") — corrected to the same clean chain used across the other Stux.Dev products: AutoScroll is operated by Stux.Dev, which is operated by Stux Group Ltd (company no. 13160574).
- The Imprint's Contact section only listed `legal@stux.dev` for every inquiry type — split into `legal@stux.dev` (legal/privacy/copyright) and `hello@stux.dev` (general), matching the address already used for general contact in `layouts/default.vue`.
- The app footer's copyright line credited "Stux.Dev Labs" directly (`components/AppFooter.vue`) — split into `&copy; ... Stux.Dev` and a separate "A Stux.Dev Labs Project" link to `https://labs.stux.dev`.

## [2.3.1] - 2026-09-15

### Fixed
- `README.md` and `frontend/src/pages/legal/imprint.vue`'s Stux.Group brand icon URL had a leftover duplicated `/global/` path segment (`global.media.stux.group/global/icon.png`) — corrected to `https://global.media.stux.group/icon.png`

## [2.3.0] - 2026-09-10

### Changed
- Replaced Material Design Icons (`@mdi/font`) with self-hosted Font Awesome 6.7.2 as the app's icon set: `plugins/vuetify.ts` now imports `src/assets/fontawesome/` (solid, regular, and brands styles vendored locally, not a CDN) and configures Vuetify's built-in `fa` iconset/aliases as the default icon set instead of `mdi`. All 50 `mdi-*` icon references across 10 components/pages were remapped to their closest Font Awesome equivalent (e.g. `mdi-weather-sunny` → `fa-solid fa-sun`, `mdi-comment-outline` → `fa-regular fa-comment`, `mdi-youtube` → `fa-brands fa-youtube`)
- Frontend version bumped to 2.3.0 (`frontend/package.json`)

### Removed
- `@mdi/font` dependency, no longer used by anything in the frontend

## [2.2.0] - 2026-09-10

### Added
- The changelog page's `### Added`/`### Changed`/`### Fixed`/`### Removed`/`### Deprecated`/`### Security` headings now render as colored pill badges instead of plain bold text — `changelog.vue` overrides `marked`'s heading renderer and colors each category via the app's own Vuetify theme tokens (success/info/warning/error/secondary), matching the badge treatment on TIGHC's changelog page. Version headers (`## [x.y.z] - date`) now render in monospace to match.

### Changed
- Frontend version bumped to 2.2.0 (`frontend/package.json`)

## [2.1.2] - 2026-09-09

### Fixed
- `codeql-analysis.yml` used `actions/checkout@v2` and `github/codeql-action/init@v1`/`autobuild@v1`/`analyze@v1` (years past end of support, now failing outright on the current runner image) and targeted `branches: [master]` when the repo's default branch is `main`. Bumped to `actions/checkout@v4` and `codeql-action@v3`, added the `security-events: write` permission it now requires, and fixed the branch name.

## [2.1.1] - 2026-09-08

### Added
- `LegalPage.vue` gained an optional `titleOverride` prop, so a page can set its own exact `document.title` instead of the default `${title} | ${titleSuffix} - AutoScroll` template — used by the legal hub so its tab title stays `Legal - AutoScroll` (matching its pre-fix title) instead of becoming `Boring Legal Stuff | Legal - AutoScroll`

### Changed
- Frontend version bumped to 2.1.1 (`frontend/package.json`)

### Fixed
- `/legal` (the legal hub page) had no padding and rendered flush against the viewport edge — it built its own template instead of using the shared `LegalPage.vue` wrapper every other legal page uses, so Vite's per-component CSS chunking never bundled `LegalPage`'s `.legal-page` container styles (max-width, centering, padding) into that route. Now uses `<LegalPage>` like its siblings, passing the grid and contact line as its slot content.

## [2.1.0] - 2026-09-08

### Added
- A `/changelog` page rendering this file, styled to match the legal pages — linked from the footer's version tag
- `LegalPage.vue` now supports a configurable eyebrow label/link and page-title suffix (previously hardcoded to "Legal"), so the changelog page can reuse the same header/body chrome as the legal pages

### Changed
- Legal page formatting improved: section headings now have a bottom divider and more breathing room, list bullets are colored with the theme's primary color, and inline `code`/`pre` blocks are now styled (previously unstyled, needed for the changelog's Markdown content)
- Contact emails split by purpose: all seven legal pages now point to `legal@stux.dev`, while general inquiries (`CONTRIBUTING.md`, the About dialog) point to `hello@stux.dev` — previously everything used `contact@stux.dev`
- Frontend version bumped to 2.1.0 (`frontend/package.json`)

## [2.0.2] - 2026-09-08

### Added
- `CONTRIBUTING.md` header logo now uses the same light/dark `<picture>` swap as the README (it was still the old single-image version)

### Changed
- `LICENSE` renamed to `LICENSE.md`, with references in `README.md`/`CONTRIBUTING.md` updated to match
- "Stux.Dev" is now used consistently as the visible/prose name everywhere — "StuxDev" (no dot) only appears where it's the literal `github.com/StuxDev` URL itself, not as link text (`CONTRIBUTING.md`, `imprint.vue`)
- Frontend version bumped to 2.0.2 (`frontend/package.json`)

## [2.0.1] - 2026-09-08

### Changed
- About dialog's description no longer credits Imagoid as inspiration — replaced with the same tagline used in the README
- Frontend version bumped to 2.0.1 (`frontend/package.json`)

## [2.0.0] - 2026-09-08

A full visual redesign — the app no longer looks like a stock Vuetify scaffold.

### Added
- Full light/dark theme support (`redditLight` alongside the existing `redditDark`), defaulting to the OS/browser's `prefers-color-scheme` with a manual sun/moon toggle in the header that overrides it. The choice persists and is also exposed as a System/Light/Dark control in Settings
- `frontend/src/composables/useAppTheme.ts` applies the resolved theme and keeps it in sync with OS-level changes while in "system" mode
- Rounded corners and shadow-lift hover/focus states on the image grid tiles, plus proper keyboard accessibility (tiles are now focusable with visible focus rings and respond to Enter/Space)
- A theme-aware custom scrollbar

### Changed
- Replaced Roboto with Plus Jakarta Sans everywhere, including Vuetify's own component typography (via a `settings.scss` SASS override, previously inert)
- Increased the app-wide corner radius (`$border-radius-root`) for a softer, less "default Material" look
- Consolidated five duplicated `.dialog-header` styles (SettingsDialog, NSFWAlert, ProxyPromptDialog, LegalDisclaimer, the About dialog) into one shared global style
- Frontend version bumped to 2.0.0 (`frontend/package.json`) — a major version to match the scope of this redesign

### Fixed
- `NSFWAlert.vue`'s dialog header was hardcoded to the literal `#FF4500` instead of the theme's primary color token — same bug pattern already fixed in this app's NSFW badge, now fixed at the source and never reintroduced thanks to the shared dialog-header style
- `ImageGrid.vue`'s resting-state card background and broken-image fallback were hardcoded dark colors that would have been unreadable under a light theme — now theme-aware (the hover scrim over photos intentionally stays dark-on-image in both themes, matching the media lightbox, which also intentionally stays black-always)
- The brand logo in the app header now swaps between `logo.png`/`logo-white.png` to match the active theme, instead of always showing the dark-theme variant

### Removed
- The unused `roboto-fontface` dependency

## [1.2.9] - 2026-09-08

### Changed
- App header now uses the full `logo-white.png` lockup (icon + "AutoScroll" + "for Reddit") instead of a small icon plus separate CSS text spans, matching the README branding. The app bar grew from the Vuetify default height to 80px so the subtitle stays legible — a single raster image can't scale the wordmark and subtitle independently the way separate text elements could
- README logo's "for Reddit" subtitle enlarged again — still too small at the README's display width in the previous pass
- Frontend version bumped to 1.2.3 (`frontend/package.json`)

### Fixed
- The header logo briefly rendered centered instead of left-aligned after switching to a `v-img`, because Vuetify's `v-img` wrapper stretches to fill available width and centers its content inside that box regardless of the `width` prop — switched to a plain `<img>` with explicit CSS height, which sizes predictably

## [1.2.8] - 2026-09-08

### Added
- "for Reddit" subtitle under the "AutoScroll" wordmark in the README logo, matching the app header's own brand/subtitle layout — reintroduces `logo-white.png` and the `<picture>` dark/light swap, since the subtitle (unlike the now-orange wordmark) still needs a different color per theme to stay legible

## [1.2.7] - 2026-09-08

### Removed
- `logo-white.png` and the README's dark/light `<picture>` swap — now that the wordmark is orange instead of black/white, `logo.png` alone reads fine in both GitHub themes, so the separate variant and swap logic were redundant

## [1.2.6] - 2026-09-08

### Changed
- `logo.png` and `logo-white.png`'s "AutoScroll" wordmark recolored from black/white to the site's brand orange (`#FF4500`), matching the icon circle and the app's primary color

## [1.2.5] - 2026-09-08

### Added
- README logo now swaps between light/dark variants (`logo.png` / `logo-white.png`) via `<picture>` + `prefers-color-scheme`, so it stays legible in both GitHub themes (made directly on github.com)

### Changed
- README intro rewritten with a bolded one-line summary, a live link to the app, and a "Built and maintained by Stux.Dev, hosted by Netlify" credit (made directly on github.com)
- README credit line at the bottom expanded to "Built & Maintained by StuxDev, Hosted by Netlify" with a Netlify icon/link, and the Stux.Group line split onto its own line (made directly on github.com)
- Logo width in the README bumped from 120px to 300px for better legibility (made directly on github.com)

### Fixed
- `logo.png` and `logo-white.png` had the eye graphic pasted 40px too high inside the icon circle (the circle itself was centered, but the eye inside it wasn't) — re-composited both from the already-correct master `icon.png` so the eye is centered in the circle

## [1.2.4] - 2026-09-08

### Changed
- Frontend version bumped to 1.2.2 (`frontend/package.json`)

### Fixed
- `favicon-16x16.png` (both the standalone file and the 16×16 frame baked into `favicon.ico`/`icon.ico`) was a stale single-chevron design left over from before the eye-and-double-chevron rebrand, while every other size was already correct — regenerated all of them from the same master `icon.png` so every size matches

## [1.2.3] - 2026-09-08

### Added
- `uploadGeoIPDatabase` admin endpoint (secret-protected via `ADMIN_UPLOAD_SECRET`) to (re)upload the MaxMind GeoLite2 country database to Firebase Storage — see the GeoIP database setup section in `docs/install-backend.md`

### Changed
- Backend version bumped to 1.2.2 (`backend/package.json`)

### Fixed
- Country-level analytics were silently falling back to `XX` for every request — the default Firebase Storage bucket had never actually been provisioned for this project (a one-time manual step in the Firebase Console), so the GeoLite2 database could never be uploaded or downloaded. Storage is now enabled and the database uploaded

### Removed
- `backend/scripts/upload-geolite2.js` — never actually worked (empty `storageBucket` config, and required a service account key that was never set up); replaced by the `uploadGeoIPDatabase` endpoint, which needs no local Google Cloud credentials

## [1.2.2] - 2026-09-07

### Changed
- `frontend/package.json` and `backend/package.json` renamed to `autoscroll_frontend` / `autoscroll_backend`
- Frontend and backend versions live in `frontend/package.json` / `backend/package.json` again, not a separate `VERSION.md` per app — one root-level versioning scheme, not three
- Backend's Firebase codebase renamed from `default` to `autoscroll_backend` — deploy commands now use `firebase deploy --only functions:autoscroll_backend` instead of the unscoped `--only functions`

### Fixed
- `.github/dependabot.yml` pointed at a nonexistent `/app_vue3` directory (the real path is `/frontend`), so Dependabot was never actually scanning frontend dependencies — fixed, and added a `/backend` entry too

## [1.2.1] - 2026-09-07

### Fixed
- `backend/README.md` still described `searchSubredditsProxy` as calling Reddit's public search endpoint directly — updated to match the Arctic Shift switch (see 1.2.0 below)

## [1.2.0] - 2026-09-07

### Added
- `netlify.toml` checking the frontend's Netlify build settings (base directory, build command, publish directory) into the repo so they survive a repo relink

### Changed
- The backend proxy is now the only content path — removed the "use proxy" toggle and all direct-from-browser code paths, since Reddit's public `.json` API shutdown (May 2026) meant direct mode never actually worked anymore. The app now checks backend status automatically on load instead of only after a fetch already failed
- Rebranded `StuxieDev`/`stuxie.dev` references to `StuxDev`/`stux.dev` throughout (README, CONTRIBUTING, legal pages, contact links, GitHub remote)
- Updated the Privacy Policy, Cookies Policy, and Opt-Out Preferences pages, plus the dev install docs, to reflect there's only one content path now

### Fixed
- `searchSubredditsProxy` called Reddit's `search_reddit_names.json`, part of the public API Reddit shut down in May 2026, and got back a 403 block page — switched to Arctic Shift's subreddit-prefix search, reshaped to match the frontend's expected `{names: [...]}` response
- The frontend's default proxy base URL pointed at `us-central1`, but the backend functions are deployed to `europe-west4` — every proxy request silently hit a nonexistent endpoint whenever `VITE_PROXY_BASE_URL` wasn't set, which was always true in production
- `backend/package.json` was missing an `engines.node` field, which Firebase's deploy now requires to determine the Cloud Functions runtime

## [1.1.0] - 2026-09-07

### Added
- Standard project scaffolding: `CHANGELOG.md`, `VERSION.md`, `CONTRIBUTING.md`, `commit.sh`/`commit.bat`, `dev-server.sh`/`dev-server.bat`, and `LICENSE`
- `/legal` hub page ("Boring Legal Stuff") plus Privacy Policy, Terms and Ethics, Cookies Policy, Imprint, Disclaimer, and Opt-Out Preferences sub-pages, linked from the app footer
- `VITE_PROXY_BASE_URL` frontend env var so `dev-server.sh`/`.bat` can point the app at the local Firebase Functions emulator instead of production by default
- `redditProxy` now tries [pullpush.io](https://pullpush.io/) and then [Arctic Shift](https://arctic-shift.photon-reddit.com/) — two free Reddit archives that return the original Reddit submission JSON — before falling back to Apify, reducing reliance on the paid Apify actor for most requests
- AutoScroll's own icon and logo — a stylized eye with a downward double-chevron ("auto-scroll"), replacing the generic Stux.Group mark previously used as a placeholder across the favicon, app icons, app bar, and README/CONTRIBUTING headers

### Changed
- Replaced the Apify actor `spry_wholemeal/reddit-scraper` (removed from the Apify Store) with [`automation-lab/reddit-scraper`](https://apify.com/automation-lab/reddit-scraper), now used only as the final fallback tier. It scrapes Reddit's HTML rather than the public `.json` API Reddit shut down in May 2026, so its output no longer includes a raw-JSON passthrough — `reshapeApifyPost()` in `backend/src/proxy.ts` reconstructs the fields the frontend needs, with Reddit-hosted video and multi-image galleries falling back to a static thumbnail/first image where a direct video URL isn't available
- `frontend/public/img/icons/*` were all mislabeled 512×512 copies of the same file regardless of filename (e.g. `favicon-16x16.png` was actually 512×512) — regenerated at their correct declared sizes along with `favicon.ico`/`icon.ico` as proper multi-resolution files
- `manifest.json`'s `theme_color`/`background_color` now match the app's actual Reddit-orangered/dark-surface theme colors instead of close-but-not-quite placeholders

## [1.0.0] - 2026-09-07

Initial documented release, capturing the app as it stood before this changelog existed.

### Added
- Auto-scrolling image/video gallery for any Reddit subreddit, with hover overlays showing title, score, and author
- Fullscreen slideshow view with keyboard navigation (arrows to move, Space to play/pause, Esc to close)
- Support for albums, Reddit-hosted video, YouTube embeds, and GIFs
- NSFW filtering, hidden by default behind a separate age-gate prompt
- Sort options (hot, new, top, rising) and subreddit search with autocomplete
- Direct-to-Reddit mode and a Firebase Functions proxy mode (with per-IP rate limiting) for when direct access is restricted
- Anonymous, country-level usage analytics (GeoIP, no IP storage)
- Reddit-style dark theme
