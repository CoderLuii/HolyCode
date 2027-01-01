# Changelog

All notable changes to HolyCode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.3.4] - 01/01/2027

### Changed

- Update Claude Code to 2.1.358, pnpm to 12.31.0, ESLint to 10.17.0, Prettier to 3.10.3 and tsx to 4.23.18.
- Update Vite to 8.4.6, Lighthouse to 13.9.1, Wrangler to 4.177.0 with Miniflare 5.20261217.1 and workerd 1.20261217.1, GitHub CLI to 2.108.0, fzf to 0.77.0, lazygit to 0.69.0 and delta to 0.26.3.
- Refresh the Cursor SDK resolved by Paperclip within its existing dependency ranges to 1.7.0.
- Keep Paperclip 2026.831.1, TypeScript 6.0.3, Prisma 7.10.1 and the Node 24.24.0 base for a separate migration check.

## [1.3.3] - 12/10/2026

### Changed

- Update Node to 24.24.0, Claude Code to 2.1.341 and pnpm to 12.28.0.
- Update Vite to 8.4.2, Prettier to 3.10.2 and GitHub CLI to 2.106.1.
- Refresh the Cursor SDK and Undici versions resolved by Paperclip within its existing dependency ranges.

## [1.3.2] - 12/02/2026

### Changed

- Refresh Node, OpenCode, Claude Code, npm, pnpm, Vite, ESLint, and OpenSpec within their current major versions.
- Update GitHub CLI, delta, Wrangler and its declared runtime dependencies, plus Trivy and Docker Scout.
- Refresh Python 3.13 hash locks, including pandas, FastAPI, Uvicorn, HTTPX and lxml.
- Update the Cursor SDK and Undici versions resolved by the existing Paperclip dependency ranges.

### Fixed

- Document the existing Drizzle Kit manifest customization and esbuild substitution.

## [1.3.1] - 11/16/2026

### Changed

- Refresh the official Node 24.22.3 base, Claude Code 2.1.325, GitHub CLI 2.104.0, fzf 0.75.0 and lazygit 0.66.3
- Update compatible pnpm, Vite, Prettier, ESLint, dotenv-cli and Wrangler owner graphs without third-party patches
- Refresh Python 3.13 hash locks for Playwright 1.65.2, pandas 3.1.1, NumPy 2.5.5, Click 8.5.1, Markdown 3.11.3 and FastAPI 0.163.1
- Update the pinned Docker login action and Trivy scanner while keeping native security and rollback gates
- Document verified release failure causes and native timings; separate initial waiting from execution in timing reports
- Separate AMD64 and ARM64 Trivy caches while retaining complete scans and evidence
- Cache source-check npm downloads using tracked toolchain/configuration inputs without skipping checks
- Use one manual native qualification workflow with validation-only mode by default, release-only promotion and recorded job timings; remove duplicate pre-tag image builds

### Fixed

- Accept Paperclip's compatible official Cursor SDK 1.4.0 resolution with updated integrity and consumer checks; preserve Paperclip 2026.831.1 and its jsdom/Undici graph

## [1.3.0] - 11/06/2026

### Changed

- Run release qualification on maintainer-controlled native AMD64 and ARM64 hosts and report the actual results through local commit statuses
- Keep hosted build and validation workflows manual-only, with explicit authorization and existing-release guards
- Build explicitly requested hosted releases on parallel native AMD64 and ARM64 runners instead of emulating ARM64
- Retain the v1.2.9 top-level tool versions, persistent data paths and compatibility holds

### Fixed

- Prevent normal releases from starting a duplicate hosted publisher that later needs cancellation
- Bind local status results to exact source, command receipts and artifacts; reject stale or incomplete evidence
- Refuse published-version overwrites and remove release-asset clobbering from the manual fallback
- Follow Paperclip's supported Undici 8.12.4 patch resolution with exact version and integrity checks, without a dependency replacement

## [1.2.9] - 11/04/2026

### Changed

- Update Node.js LTS to 24.22.2 and require official Debian Chromium, common and sandbox packages 156.0.8078.79-1~deb13u1 or newer on AMD64 and ARM64
- Update OpenCode to 1.19.5, Claude Code to 2.1.318, npm to 12.2.2, pnpm to 12.16.1 and GitHub CLI to 2.103.3
- Update Wrangler to 4.157.0 with its published Miniflare 5.20261103.0-beta and workerd 1.20261103.1 graph; update Lighthouse to 13.6.0
- Update Python Playwright to 1.64.1, Certifi to 2026.10.23 and pip to 26.3
- Follow Paperclip's official Cursor SDK 1.3.1 resolution without changing Paperclip 2026.831.1 or its jsdom/Undici graph
- Update Docker Scout to 1.29.0 and retain complete finding records, package provenance and result-to-PURL matching
- Keep Paperclip 2026.831.1, Claude Auth 2.2.1, TypeScript 6 and the existing service/data compatibility holds

### Fixed

- Use npm 12.2.2's official node-gyp and Undici bundle without replacing its dependency subtree
- Use PM2 7.1.2's official js-yaml 4.3.2 graph and remove the obsolete js-yaml and get-uri/basic-ftp replacements
- Use pip 26.3's unmodified official wheel and offline seed, retaining RECORD, metadata and HTTP/TLS/proxy consumer checks
- Follow Lighthouse's current trace-engine graph without the removed legacy-javascript dependency
- Validate pip's TLS/proxy consumers over IPv4 loopback with explicit invalid-hostname rejection

### Security

- Known upstream vulnerabilities remain advisory with full scanner evidence; acceptance does not fix them or prove they are safe
- Keep the non-root user, Chromium sandbox, supplied seccomp policy and closed browser port; avoid untrusted browser content and automation while known findings remain
- Make no Claude Auth token-refresh fix claim; issue #14 remains closed against its verified v1.2.8 release evidence

## [1.2.8] - 10/26/2026

### Changed

- Update the Node.js LTS base to security release 24.22.1 and require official Debian Chromium, common, and sandbox packages 155.0.8059.79-1~deb13u1 or newer on AMD64 and ARM64
- Refresh selected tools and libraries: GitHub CLI 2.103.0, lazygit 0.66.2, OpenCode 1.19.3, Claude Code 2.1.307, OpenSpec 1.14.3, npm 12.2.1, pnpm 12.15.0, Vite 8.3.5, ESLint 10.13.0, FastAPI 0.143.5, Markdown 3.11.2, setuptools 84.2.1, Pillow 13.0.0 and certifi 2026.10.19
- Move Wrangler to 4.151.3 with its Miniflare 5.20261019.1-beta and workerd 1.20261019.1 graph, and Prisma to 7.10.1 with its published dependency graph
- Follow Paperclip's normal Cursor SDK 1.0.40 resolution and refresh its jsdom/Undici owner graph to 30.1.3/8.12.3; keep Paperclip 2026.831.1 unchanged
- Regenerate the hash-locked Python requirements under Linux Python 3.13 with pip-tools 7.6.2
- Update Trivy to 0.76.1 and Docker Scout to 1.27.0, which includes Go toolchain security fixes; keep the existing user data, provider settings, Paperclip behavior, browser sandbox, and compatibility holds
- Record issue #14's Chromium scanner findings as pending fresh published-image evidence; accepted upstream findings remain visible and do not count as fixed
- Keep the website synchronization and deployment in the separate `holycode-site` follow-up

### Fixed

- Use npm 12.2.1's published dependency graph and remove the prior brace-expansion, tar, and ip-address replacement blocks
- Use Prisma 7.10.1's published `deepmerge-ts` and `mysql2` graph without local package overlays or materialized type peers
- Follow Lighthouse 13.5.0's normal trace-engine resolution to `legacy-javascript` 0.0.4 while `third-party-web` remains 0.30.0
- Match each Scout result to its reported package so shared vulnerability rules do not multiply the accepted counts
- Update npm's existing node-gyp Undici replacement to 8.12.3 and use pnpm 12.15.0's fixed Undici 6.29.1 bundle
- Update pip to 26.2.2 for its fixed Certifi bundle while preserving the existing vendor repairs, licenses, RECORD and offline seed
- Keep the native AMD64 and ARM64 release checks, full Trivy and Docker Scout reports, and pinned rollback image in the release workflow

## [1.2.7] - 10/14/2026

### Changed

- Update Node LTS to 24.22.0, fzf to 0.74.5, lazygit to 0.66.1, OpenCode to 1.19.0, Claude Code to 2.1.300 and OpenSpec to 1.14.2
- Update pnpm to 12.11.2, Prettier to 3.9.10 and Wrangler to 4.151.0 with its Miniflare 5.20261012.0-beta and workerd 1.20261012.1 graph
- Update Playwright to 1.64.0, NumPy to 2.5.4, Markdown to 3.11.1 and FastAPI to 0.143.1 using Python 3.13 hash locks
- Follow Paperclip's normal jsdom resolution to official Undici 8.12.1 and report expected/actual dependency version mismatches
- Update setup-node to 7.1.0, upload-artifact to 7.0.2 and checksum-verified Trivy to 0.76.0; use v1.2.6 for upgrade and untouched-volume rollback checks
- Keep Paperclip 2026.831.1, the compatibility holds, user data and plugin settings; Claude Auth issue #11 remains open
- Keep full scanner reports and accepted upstream vulnerability records; secrets, HolyCode-owned findings, unknown provenance, malformed reports and scanner failures remain blocking

### Fixed

- Require official Debian Chromium, common and sandbox 155.0.8059.39-1~deb13u1 or newer on both native platforms; issue #13 closes only after fresh published-image and scanner verification
- Correct the runtime table to npm 12.2.0

## [1.2.6] - 10/10/2026

### Changed

- Update OpenCode to 1.18.35, Claude Code to 2.1.296, pnpm to 12.10.1 and Vite to 8.3.4
- Update Wrangler to 4.149.0 with Miniflare 5.20261006.1-alpha and workerd 1.20261006.1; refresh the Drizzle ORM smoke fixture to 0.45.4
- Follow Paperclip's normal Cursor SDK 1.0.37 resolution without changing Paperclip, jsdom or Undici
- Follow Lighthouse 13.5.0's normal trace-engine resolution to legacy-javascript 0.0.3 while third-party-web remains 0.30.0, with exact expected and actual npm-tree diagnostics
- Update python-dotenv to 1.2.4, Markdown to 3.11, FastAPI to 0.143.0 and Uvicorn to 0.54.0 with official pip-tools 7.6.2 lock generation
- Pin the remaining Ubuntu workflow jobs to 24.04 and move the release predecessor and untouched-volume rollback image to v1.2.5
- Preserve the compatibility holds and full scanner reports; third-party findings remain accepted upstream vulnerabilities, while secrets, HolyCode-owned findings, invalid reports and scanner failures remain blocking
- Keep Chromium issue #13 and Claude Auth issue #11 open; this release does not establish a fix for either report

## [1.2.5] - 10/05/2026

### Changed

- Refresh Claude Code to 2.1.290, OpenSpec to 1.14.1, pnpm to 12.9.1, ESLint to 10.12.0, and Wrangler to 4.147.0 with Miniflare 5.20261001.0-alpha and workerd 1.20261001.1
- Refresh the Paperclip-resolved Cursor SDK and jsdom packages to 1.0.36 and 30.1.2 without changing Paperclip 2026.831.1 or its user settings
- Use official checksum-verified GitHub CLI 2.102.0, fzf 0.74.4, lazygit 0.66.0, and delta 0.20.1 release binaries; remove the custom Go build stages
- Keep full scanner reports and record validated third-party package findings as accepted upstream vulnerabilities; secrets, project-owned findings, unknown package provenance, invalid reports, and scanner errors still block delivery
- Move the protected release predecessor and rollback image to v1.2.4; keep Claude Auth issue #11 open and preserve the documented compatibility holds

### Fixed

- Require Debian Chromium 154.0.8037.92-1~deb13u1 or newer on both native platforms and remove the active ARM64-only .57 exception
- Point the security policy at the current dependency audit and correct the contribution guide for disabled Discussions
- Add the missing v1.2.4 npm, PM2, and pip fixes to the changelog

## [1.2.4] - 10/01/2026

### Added

- Add a v1.2.4 dependency audit with selected package graphs, compatibility holds, the unresolved Claude Auth issue, and pending native release gates

### Changed

- Disclose and gate a temporary ARM64-only Chromium exception for `chromium`, `chromium-common`, and `chromium-sandbox` `154.0.8037.57-1~deb13u1`, expiring `2026-10-08`. Debian's published fix is `154.0.8037.92-1~deb13u1`, but the compatible ARM64 binary is not available yet. Avoid untrusted web content and browser automation on ARM64 until the corrected package ships. The required sandbox, seccomp profile, unprivileged user, and closed browser port remain required, but this mitigation does not make the known vulnerabilities safe or unreachable; rebuild and remove the exception when Debian publishes the corrected ARM64 packages
- Refresh OpenCode to 1.18.34, Claude Code to 2.1.286, OpenSpec to 1.14.0, npm to 12.2.0, pnpm to 12.8.1, Vite to 8.3.2, and Wrangler to 4.145.0 with its Miniflare 5.20260930.0-alpha and workerd 1.20260930.2 graph
- Refresh GitHub CLI to 2.102.0 from its signed release commit, the Go 1.27.1 builder index, Prisma-owned mysql2 to 3.24.5, and CI validation pins for Renovate 44.129.0, Trivy 0.75.0, and Docker Scout 1.26.0
- Keep Paperclip 2026.831.1, TypeScript 6.0.3, Prisma 7.10.0, json-server 0.17.4, the Python locks, and `opencode-claude-auth` 2.2.1 on their compatibility boundaries; issue #11 remains open
- Move the protected release predecessor and rollback image to v1.2.3

### Fixed

- Remove Paperclip's obsolete Undici 6 overlay after its current Cursor SDK stopped installing Connect's Node transport; guard the resolved SDK 1.0.35 and jsdom/Undici 30.1.1/8.11.2 graph with package and loopback checks
- Update npm-owned node-gyp and Undici, PM2-owned basic-ftp, and pip-vendored urllib3 in both the installed pip and offline seed; this entry records the fixes already published in the v1.2.4 release notes

## [1.2.3] - 09/24/2026

### Added

- Add a v1.2.3 dependency audit covering the selected runtime, CI, owner-scoped, fixture, compatibility-hold, and pending native release gates

### Changed

- Refresh OpenCode to 1.18.32, Claude Code to 2.1.281, OpenSpec to 1.13.2, `opencode-claude-auth` to 2.2.1, npm to 12.1.0, tsx to 4.23.15, pnpm to 12.6.0, Vite to 8.3.1, Prettier to 3.9.9, Lighthouse to 13.5.0, ESLint to 10.11.0, and drizzle-kit to 0.31.11
- Refresh Wrangler to 4.138.0 with its Miniflare 5.20260921.1-alpha and workerd 1.20260921.1 graph, and refresh the Drizzle ORM smoke fixture to 0.45.3
- Refresh the immutable Node 24.21.0 and Go 1.27.1 base-image digests and the protected Renovate validator to 44.112.3
- Keep Paperclip at 2026.831.1 to preserve the self-hosted native-runner default, TypeScript at 6.0.3 for the current API and tsserver contract, Prisma at 7.10.0, json-server at 0.17.4, and the Python lock graph pending the unreleased pip-tools header fix
- Keep issue #11 open: `opencode-claude-auth` 2.2.1 does not establish a fix for the reported proactive credential-refresh failure
- Move the protected release predecessor and rollback image from v1.2.1 to v1.2.2

### Fixed

- Discover models from an enabled external CLIProxyAPI endpoint when no explicit `CLIPROXYAPI_MODELS` allowlist is configured, while keeping explicit lists authoritative and bounding discovery failures

## [1.2.2] - 09/18/2026

### Added

- Add a v1.2.2 dependency audit covering the selected runtime, Python, CI, owner-scoped overrides, compatibility holds, and pending native release gates

### Changed

- Refresh GitHub CLI to 2.101.0, OpenCode to 1.18.31, Claude Code to 2.1.276, OpenSpec to 1.13.1, pnpm to 12.4.2, Prettier to 3.9.8, and Wrangler to 4.134.0 with its Miniflare 5.20260917.0-alpha and workerd 1.20260917.1 graph
- Refresh Playwright to 1.63.0 and pandas to 3.0.6, with compatible clean-resolved updates to contourpy 1.4.0, greenlet 3.5.6, idna 3.20, and urllib3 2.8.0
- Refresh the Node 24.21.0 base image digest, npm-owned brace-expansion to 5.0.12 and ip-address to 10.7.2, and the protected Renovate validator to 44.97.6
- Keep Paperclip at 2026.831.1 because 2026.916.0 enables the native runner by default without a narrow supported self-hosted control that preserves explicit user settings
- Move the protected release predecessor and rollback image from v1.2.0 to v1.2.1

### Fixed

- Reject malformed or cross-scanner Trivy and Docker Scout reports instead of accepting them as empty findings

## [1.2.1] - 09/14/2026

### Added

- Add a v1.2.1 dependency audit with the frozen runtime pins, Python lock-generator boundary, and required native release gates

### Changed

- Refresh Claude Code to 2.1.270, pnpm to 12.4.1, Wrangler to 4.131.2 with its owned Miniflare/workerd pair, fzf to 0.74.4, and lazygit to 0.65.1
- Refresh Matplotlib to 3.11.2, tqdm to 4.70.1, Uvicorn to 0.53.0, and Renovate validation to 44.87.1
- Update the protected release baseline to `v1.2.0` and refresh Debian package resolution for the release preparation date

### Fixed

- Keep OpenSpec's non-root project initialization portable through Git Bash bind mounts and force stubborn Uvicorn smoke processes to stop cleanly

## [1.2.0] - 09/10/2026

### Added

- Add a v1.2.0 dependency audit that records the frozen upgrades, compatibility holds, and required release gates

### Changed

- Refresh Node.js to 24.21.0, OpenCode to 1.18.30, Claude Code to 2.1.268, OpenSpec to 1.13.0, Vite to 8.3.0, and Wrangler to 4.131.0
- Keep pnpm 12.4.0 as a provenance-reviewed hold despite npm's `latest` and `latest-12` tags resolving to 12.3.4
- Update the protected release baseline to `v1.1.9` and Renovate validation to 44.79.2
- Refresh the Python dependency lock with FontTools 4.65.0 for Matplotlib

### Fixed

- Replace pip's vendored msgpack copy with the hash-verified 1.2.2 source while keeping it inside pip's vendored namespace

## [1.1.9] - 09/08/2026

### Added

- Copy `THIRD-PARTY-NOTICES` into the image at `/usr/local/share/holycode/THIRD-PARTY-NOTICES`
- Validate Paperclip migrations `0223` through `0230`, including account issuer backfills, retired company fields, transient login-session resets, restart persistence, and backup-based rollback

### Changed

- Refresh Go, GitHub CLI, lazygit, OpenCode, Claude Code, Paperclip, OpenSpec, Claude Auth, pnpm, ESLint, Wrangler, NumPy, lxml, and the compatible Python package set
- Keep TypeScript 6.0.3 for its `tsserver` and stable API contract, Prisma 7.10.0 and json-server 0.17.4 on stable releases, and Paperclip's Undici replacement on compatible 6.28.1
- Update the protected release baseline to `v1.1.8` and Renovate to 44.69.12

### Fixed

- Replace PM2's nested `js-yaml` with 4.3.2 and Miniflare's nested Sharp stack with Sharp 0.35.4 plus libvips 1.3.3 using exact owner and integrity guards
- Make suspended Hermes and HolyCode-managed oh-my-openagent startup errors version-neutral while preserving the historical v1.1.4 migration marker

## [1.1.8] - 09/01/2026

### Added

- Add OpenSpec 1.11.0 for explicit, offline spec-driven project initialization with OpenCode

### Changed

- Refresh Node.js, Go, GitHub CLI, fzf, lazygit, OpenCode, Claude Code, Paperclip, pnpm, tsx, Vite, Wrangler, Prisma, ESLint, PM2, Trivy, GitHub Actions, and the compatible Python package set
- Replace pip's vulnerable vendored pkg_resources source with checksum-bound setuptools 78.1.1 while retaining pip's supported importlib metadata backend

### Security

- Rebuild GitHub CLI with `golang.org/x/mod` 0.40.0, replace Prisma's vulnerable nested `deepmerge-ts` and `mysql2` packages with 8.0.0 and 3.22.0, and avoid Debian's superseded `python3-setuptools` bootstrap package before native scanner validation

## [1.1.7] - 08/12/2026

### Fixed

- Replace npm's nested `ip-address` 10.2.0 with integrity-verified 10.3.1 and validate the compatible `socks` declaration, installed tree, and npm runtime
- Replace PM2's nested `js-yaml` 4.3.0 with integrity-verified 4.3.1, align PM2's exact dependency declaration, and validate the installed tree and PM2 runtime

### Security

- Run Docker Scout 1.24.0 and Trivy 0.73.0 on both native architectures during manual main-branch validation, then upload commit-bound SBOM and scanner evidence before a release tag is created

## [1.1.6] - 08/11/2026

### Changed

- Refresh Node.js to 24.19.0, GitHub CLI to 2.97.0, fzf to 0.74.2, lazygit to 0.64.0, OpenCode to 1.18.16, Claude Code to 2.1.228, and Claude Auth to 2.1.6
- Refresh pnpm to 11.21.0, tsx to 4.23.12, Vite to 8.2.1, Wrangler to 4.121.0, ESLint to 10.8.1, and the protected Renovate validator to 44.24.2
- Refresh the hash-locked Python set with Playwright 1.62.0, NumPy 2.5.2, Packaging 26.3, setuptools 84.0.0, Markdown 3.10.3, Uvicorn 0.52.1, and pip 26.2.1

### Security

- Run pull-request image builds and smoke tests natively on both AMD64 and ARM64
- Refresh Docker Scout to 1.24.0 and Trivy to 0.73.0 while keeping fixable critical and high findings fail-closed

## [1.1.5] - 08/02/2026

### Changed

- Correct the HolyCode Cloud README copy, move the live hosted link beneath the product headline, and remove internal release-policy text from public documentation
- Rebuild the image with current Debian Trixie security packages

### Fixed

- Download only the named release-evidence artifacts so BuildKit's `.dockerbuild` record cannot break release attachment uploads

### Security

- Upgrade Chromium to Debian Trixie's available 151.0.7922.71 security package and retire the four Chromium exceptions used by v1.1.4
- Require every fixable critical or high scanner finding to fail the release without active exceptions

## [1.1.4] - 07/30/2026

### Added

- Add hash-locked Python requirements and a separately hash-locked offline pip, setuptools, Packaging, and wheel seed for new virtual environments
- Add exact, expiring security-exception records for Chromium fixes that Debian Trixie has not published yet

### Changed

- Refresh OpenCode to 1.18.9, Claude Code to 2.1.220, Paperclip to 2026.722.0, npm to 12.0.2, pnpm to 11.18.0, ESLint to 10.8.0, Wrangler to 4.115.0, Prisma to 7.9.1, and the protected Renovate validator to 44.2.3
- Refresh pip to 26.2, pandas to 3.0.5, tqdm to 4.70.0, FastAPI to 0.141.1, and Uvicorn to 0.52.0
- Upgrade Paperclip's reviewed nested Undici replacement to 6.28.0 and validate its installed dependency tree
- Rebuild GitHub CLI 2.96.0, fzf 0.74.1, and lazygit 0.63.1 from exact upstream commits with reviewed Go module security updates
- Install `opencode-claude-auth@2.1.5` from an integrity-verified payload included in the image instead of downloading it at container startup

### Removed

- Remove Netlify CLI and `serve` from the image
- Suspend HolyCode-managed oh-my-openagent installation while its current release tree retains unresolved security findings; stop without changes when the legacy flag is enabled, then disable the old active entry once the flag is removed while preserving settings, skills, and cached package data

### Fixed

- Test Paperclip migrations `0136` through `0183`, user membership, agent runtime state, plugin configuration, post-migration connections, restart persistence, and snapshot-only rollback from `v1.1.3`
- Replace npm's bundled `brace-expansion` and `tar` copies with 5.0.8 and 7.5.22 after verifying registry integrity
- Replace pip's vulnerable vendored msgpack and pkg_resources copies with hash-verified msgpack 1.2.1 and pkg_resources from setuptools 80.9.0
- Remove the root npm cache after reviewed lifecycle scripts run so package tarballs and stale dependency metadata do not remain in the final image
- Run protected release validation against the exact `v1.1.3` predecessor image and require the same candidate digest for publication

### Security

- Install Debian Chromium 150.0.7871.181 with its setuid sandbox enabled and record four unavailable `.186` fixes as exact 30-day exceptions
- Require zero unexcepted fixable critical and high findings from Docker Scout and Trivy on AMD64 and ARM64
- Pin `actions/setup-node` v7.0.0 and `docker/login-action` v4.6.0 by commit, bind protected validation to the exact `origin/main` commit, and validate exact scanner exceptions, plugin modes, release evidence, seccomp, workflows, Compose, and Renovate

## [1.1.3] - 07/21/2026

### Changed

- Refresh OpenCode to 1.18.4, Claude Code to 2.1.216, s6-overlay to 3.2.3.2, fzf to 0.74.1, pnpm to 11.15.1, Vite to 8.1.5, Prettier to 3.9.6, Wrangler to 4.112.0, Prisma to 7.9.0, Lighthouse to 13.4.1, and the default `oh-my-openagent` pin to 4.19.0
- Refresh pip to 26.1.2, Requests to 2.34.2, Pillow to 12.3.0, matplotlib to 3.11.1, tqdm to 4.69.0, FastAPI to 0.139.2, Packaging to 26.2, wheel to 0.47.0, and Rich to 15.0.0
- Keep Paperclip at 2026.707.0 while the 2026.720.0 migration chain receives separate persistence testing
- Run Chromium as `opencode` with its sandbox enabled through the shipped constrained seccomp profile
- Install the versioned PostgreSQL 17 client directly so vulnerability scanners do not attribute obsolete APT findings to its empty compatibility metapackage
- Rebuild GitHub CLI 2.96.0 from its exact upstream tag with digest-pinned Go 1.26.5 while the official package still embeds the vulnerable Go 1.26.4 standard library

### Removed

- Temporarily remove bundled Hermes while its release line requires vulnerable dependency pins; preserve existing `/home/opencode/.hermes` data and stop with a migration message when the legacy flag remains enabled
- Remove Vercel CLI, sharp-cli, concurrently, and LHCI because their current dependency trees contain fixable critical or high findings

### Fixed

- Replace Paperclip's vulnerable nested Undici 5.29.0 with Undici 6.27.0, align the installed Connect dependency declaration, and validate the Cursor adapter until Paperclip updates Connect upstream
- Install npm packages with lifecycle scripts disabled, then validate exact version, integrity, architecture, and script bodies before approved scripts run
- Define rollback as restoring untouched pre-upgrade volumes with image `1.1.2` instead of attempting an in-place database downgrade
- Restore the missing historical v1.0.3 changelog entry
- Promote the exact multi-architecture image digest built and scanned by protected validation instead of rebuilding mutable APT layers during publication

### Security

- Block protected releases on every fixable critical or high scanner finding
- Remove duplicate Debian pip/wheel package metadata after installing the fixed Python packages under `/usr/local`
- Remove the fixable `CVE-2026-39822` path from GitHub CLI and verify its source commit, embedded Go toolchain, and runtime version during the image build
- Update GitHub Actions pins and the Renovate validation pin, and add Chromium sandbox and nonblank Playwright screenshot gates
- Read Docker Scout's fixable-finding SARIF directly so scanner terminal-renderer failures cannot mask or manufacture a release-gate result

## [1.1.2] - 07/15/2026

### Added

- Add a deny-by-default npm 12 lifecycle policy that validates each installed package's exact version, script body, architecture, and allow/block decision

### Changed

- Migrate the image to the digest-pinned Node.js 24.18.0 Trixie base with Debian 13.6, Python 3.13.5, npm 12.0.1, and NumPy 2.5.1
- Refresh OpenCode to 1.18.2, Wrangler to 4.111.0, and lazygit to 0.63.1 while retaining Claude Code 2.1.210, Paperclip 2026.707.0, Hermes v2026.7.7.2, TypeScript 6.0.3, and Vercel 54.21.0
- Document that Wrangler's removed `legacy_env` mode is unsupported and that Netlify remains limited to remote build/deploy commands
- Move protected upgrade and rollback validation from `v1.1.0` to the published `v1.1.1` image and immutable manifest digest

### Fixed

- Run Paperclip's architecture-specific embedded PostgreSQL hydration script during the image build so its packaged library symlinks are ready before the service drops privileges
- Install Hermes' exact Packaging 26.0 requirement in `/usr/local` without trying to remove Trixie's dpkg-owned package
- Reclaim BuildKit's duplicate build cache before protected validation pulls the previous release image, preventing GitHub-hosted runners from exhausting disk space during upgrade and rollback checks

### Security

- Verify both architectures with Trivy 0.72.0 and Docker Scout 1.23.1: no fixable critical finding and no detected secret; record all residual high and unfixed critical findings in the release audit
- Confirm the Trixie image does not contain the fixable ImageMagick issue `CVE-2026-56367`; the newer unfixed `CVE-2026-56372` remains recorded in the audit

## [1.1.1] - 07/15/2026

### Changed

- Refresh OpenCode to 1.18.1, Claude Code to 2.1.210, s6-overlay to 3.2.3.1, pnpm to 11.13.0, tsx to 4.23.1, and the default `oh-my-openagent` pin to 4.18.1
- Refresh the immutable Node 24.18.0 Bookworm image digest and rebuild against current Bookworm repositories, including ImageMagick `deb12u12`
- Align Requests 2.33.0, Pillow 12.2.0, and Rich 14.3.3 with the exact dependency set required by Hermes v2026.7.7.2, then enforce `pip check` in the image build and smoke test
- Install Netlify CLI 26.2.0 without its platform-specific local functions binary and support remote build/deploy commands only
- Replace hard-coded upgrade assertions with release inputs and image metadata so validation compares the actual current and rollback images
- Validate Renovate configuration in pull requests and keep dependency updates behind maintainer review

### Removed

- Remove the bundled CLIProxyAPI sidecar and Compose profile while `v7.2.77` contains fixable high-severity Go dependencies; externally managed `CLIPROXYAPI_*` endpoints remain supported
- Remove the Netlify vulnerability exceptions because the affected binaries are no longer shipped

### Security

- Block releases on fixable critical findings and keep per-architecture Trivy, Docker Scout, SBOM, provenance, and secret checks in protected validation

### Fixed

- Register OpenCode, Xvfb, Paperclip, and Hermes through the `user-bundles.d` path required by s6-overlay 3.2.3.1

## [1.1.0] - 07/12/2026

### Changed

- Refresh the Docker runtime to Node.js 24.18.0 LTS with npm 11.16.0 after the full service matrix passed on Node 24
- Refresh OpenCode to 1.17.18, Paperclip to 2026.707.0, Hermes to v2026.7.7.2, CLIProxyAPI to v7.2.71, and the bundled release pins for eza, fzf, pnpm, Vite, ESLint, Prettier, Wrangler, Netlify CLI, tqdm, uvicorn, and Claude Code
- Retain Vercel 54.21.0 until authenticated scope/team behavior is proven, TypeScript 6.0.3 for stable toolchain APIs, NumPy 2.4.6 for Bookworm Python 3.11, and stable json-server 0.17.4 instead of its 1.0 beta
- Pin the default plugin packages to `opencode-claude-auth` 2.0.0 and `oh-my-openagent` 4.17.0, with `auto` syncing declared pins and `manual` preserving user versions
- Enforce one-digit release segments: `v1.0.9` rolls to `v1.1.0`, `v1.1.9` to `v1.2.0`, and `v1.9.9` to `v2.0.0`; published `v1.0.10` through `v1.0.13` remain immutable history
- Document Docker tags without the `v` prefix, digest/checksum/action-SHA hardening, per-platform SBOM and provenance attestations, and per-platform vulnerability scans without claiming byte-for-byte reproducibility, zero vulnerabilities, or universal freshness
- Clarify rollback guidance for copied bind mounts when a migration is not backward compatible, including the `1.0.13` Docker image (`v1.0.13` release) as the rollback target

### Fixed

- Run Hermes with the `opencode` user home and XDG paths instead of inheriting `/root`, preventing future dependency-level permission failures
- Keep OpenCode plugin installs on their exact declared versions across fresh, automatic, manual, and disabled startup modes
- Remove root npm download caches from build layers so package examples that resemble credentials are not shipped or scanned as runtime secrets
- Remove unsupported Hermes key-enforcement and reproducibility claims from the public docs

## [1.0.13] - 07/07/2026

### Changed

- Refresh the Docker runtime to Node.js 22.23.1 LTS while keeping npm 10.9.8
- Refresh pinned OpenCode, Paperclip, npm CLI, PyPI utility, GitHub-release, git-tag, and GitHub Actions versions in the Docker image and workflows
- Move Paperclip to its published Skills catalog package path and remove HolyCode's temporary catalog compatibility shim
- Update README, Docker Hub, Podman, translation, and third-party notice text for the current Paperclip catalog packaging

### Fixed

- Keep pull-request validation pointed at Paperclip's current Skills catalog manifest path

## [1.0.12] - 06/21/2026

### Changed

- Include Paperclip's published Skills catalog package in the Docker image until stable Paperclip carries the upstream package-layout fix
- Document the temporary Paperclip Skills catalog compatibility shim across the README, Docker Hub description, Podman guide, translations, and third-party notices

### Fixed

- Stop Paperclip's Skills page from failing on `GET /api/skills/catalog` by providing the catalog manifest at the path stable Paperclip expects
- Add pull-request validation that checks the Paperclip Skills catalog manifest and verifies a non-empty catalog can load from the built image

## [1.0.11] - 06/20/2026

### Changed

- Refresh Paperclip to 2026.618.0
- Document Paperclip's OpenCode home/config paths and the supported Docker update path across the README, Docker Hub description, Podman guide, examples, security notes, and translations

### Fixed

- Start Paperclip with the same `/home/opencode` HOME and XDG paths used by OpenCode so the OpenCode adapter no longer falls back to `/root/.config/opencode`
- Add pull-request validation that starts Paperclip and checks its runtime HOME/XDG environment

## [1.0.10] - 06/18/2026

### Changed

- Refresh the Docker runtime to Node.js 22.23.0 LTS with npm 10.9.8
- Refresh pinned npm, PyPI, GitHub-release, and git-tag tool versions in the Docker image
- Update GitHub Actions checkout/QEMU pins and add read-only permissions to read-only workflow jobs
- Migrate Renovate custom managers from `fileMatch` to `managerFilePatterns`
- Document the supported Docker update path, Hermes API key requirement, and the remaining third-party CLI audit caveat

### Fixed

- Remove the critical npm audit findings produced by the previous Dockerfile npm pin set
- Keep shell and s6 service files on LF endings so Docker images built from Windows checkouts start correctly
- Start Hermes in foreground mode under HolyCode's own s6 supervision
- Start Paperclip with a Docker-reachable bind preset and pre-create embedded Postgres compatibility symlinks

## [1.0.9] - 05/27/2026

### Added

- Add a dedicated Podman guide covering env-file setup, SELinux bind mounts, rootless permissions, updates, and minimal web UI usage

## [1.0.8] - 05/27/2026

### Fixed

- Allow Paperclip remote LAN/private hostnames to be configured with `PAPERCLIP_ALLOWED_HOSTNAMES`

## [1.0.7] - 05/27/2026

### Added

- Add optional CLIProxyAPI sidecar support in the full Docker Compose reference
- Add runtime OpenCode `cliproxyapi` provider wiring behind `CLIPROXYAPI_ENABLED`

### Changed

- Document CLIProxyAPI setup, environment variables, and isolated local-cache state paths in English docs

### Fixed

- Keep CLIProxyAPI configuration isolated from `ENABLE_CLAUDE_AUTH`, `opencode-claude-auth`, and Claude credential paths

## [1.0.6] - 05/27/2026

### Added

- Add Renovate-only dependency automation for GitHub Actions, Dockerfile pins, Docker ARGs, npm packages, and PyPI packages with automerge disabled

### Changed

- Pin Docker and runtime dependency versions for repeatable builds
- Refresh workflow action versions to current stable tags

### Fixed

- Preserve user-owned `oh-my-openagent-setup` skill folders while cleaning up HolyCode-managed copies when the plugin is disabled
- Document local `local-cache/` guidance for quick-start setups
- Repair translated README contributing links so they resolve to the source repo contribution guide

## [1.0.5] - 04/10/2026

### Added

- Add Hermes Agent as an optional bundled service with `ENABLE_HERMES`, persistent `~/.hermes` state, and an API surface on port `8642`
- Add Paperclip as an optional bundled service with `ENABLE_PAPERCLIP`, persistent `~/.paperclip` state, and a local dashboard on port `3100`
- Install Claude Code CLI in the image so the Claude Auth flow has the binary it expects
- Expand the shipped toolset with TypeScript, pnpm, Prisma, Lighthouse, database CLIs, media tools, and Python utility packages
- Add a pull-request validation workflow that builds the image and smoke-checks the OpenCode binary

### Changed

- Refresh the docs, translations, Docker Hub description, and landing page to reflect the new bundled services and the larger 50+ toolset
- Extend the default compose and env examples with Hermes and Paperclip toggles

### Fixed

- Resolve the `python-dotenv` and `dotenv-cli` binary collision so the image builds cleanly
- Switch Hermes to its foreground gateway runner and bootstrap Paperclip in a Docker-safe authenticated mode so both bundled services start correctly under s6-overlay
- Remove shell-expanded Python config edits from `entrypoint.sh` by passing data into Python safely
- Repair broken asset and LICENSE paths in the affected translated READMEs
- Remove stale Slim-variant references from the package request issue template

## [1.0.4] - 04/04/2026

### Added

- Ship a built-in `/oh-my-openagent-setup` skill for first-time setup and reruns after provider changes (only visible when `ENABLE_OH_MY_OPENAGENT=true`)
- Copy HolyCode-managed OpenCode skills into `~/.config/opencode/skills` on boot without overwriting existing user skill folders
- Ensure enabled plugin packages are installed on boot if they are missing from the OpenCode cache
- Add `HOLYCODE_PLUGIN_UPDATE` environment variable with two modes: `manual` (install if missing only) and `auto` (install if missing and update on boot)

### Changed

- Document `/oh-my-openagent-setup` as the supported path for writing `oh-my-openagent.jsonc`
- Document the default picker policy so only Sisyphus, Hephaestus, Prometheus, and Atlas are visible by default
- Clarify that `OPENCODE_DISABLE_AUTOUPDATE` only affects OpenCode itself, not plugins
- Clarify that `/oh-my-openagent-setup` skill only appears when the plugin is enabled

### Fixed

- Add an explicit rerun + doctor + model-capability refresh path for stale visible default-model behavior after provider changes

## [1.0.3] - 04/04/2026

### Added

- Ship a built-in `/oh-my-openagent-setup` skill for first-time setup and reruns after provider changes
- Copy HolyCode-managed OpenCode skills into `~/.config/opencode/skills` on boot without overwriting existing user skill folders
- Ensure enabled plugin packages are installed on boot if they are missing from the OpenCode cache

### Changed

- Document `/oh-my-openagent-setup` as the supported path for writing `oh-my-openagent.jsonc`
- Document the default picker policy so only Sisyphus, Hephaestus, Prometheus, and Atlas are visible by default

### Fixed

- Add an explicit rerun + doctor + model-capability refresh path for stale visible default-model behavior after provider changes

## [1.0.2] - 04/03/2026

### Changed

- Clarify that `/home/opencode` is the fixed container path while the host data path depends on the bind mount the user chooses
- Clarify that main data can live on remote storage while the cache path should remain local
- Clarify that `ENABLE_OH_MY_OPENAGENT=true` enables the plugin through `opencode.json` without promising a separate plugin-specific config file on the host

## [1.0.1] - 04/02/2026

### Fixed

- Detect CIFS/SMB network mounts and warn about SQLite WAL incompatibility
- Add `nobrl,mfsymlinks` mount option documentation for README Troubleshooting section

### Changed

- Expand SQLite WAL note with network storage guidance
- Add startup check in entrypoint.sh for CIFS/SMB detection
- Replace the `holycode-cache` named volume guidance with an explicit local-path cache bind mount for CIFS/SMB setups

## [1.0.0] - 03/30/2026

### Added
- OpenCode AI coding agent (v1.3.6) with built-in web UI on port 4096
- s6-overlay v3 for process supervision with auto-restart and clean shutdown
- Headless browser: Chromium + Xvfb + Playwright for browser automation
- Single bind mount persistence (all state under ./data/opencode)
- UID/GID remapping via PUID/PGID environment variables
- First-boot bootstrap with default config and git identity setup
- Claude Auth plugin toggle (ENABLE_CLAUDE_AUTH) for Claude subscription users
- oh-my-openagent plugin toggle (ENABLE_OH_MY_OPENAGENT) for multi-agent orchestration
- Web UI basic auth support (OPENCODE_SERVER_PASSWORD)
- 30+ dev tools: git, ripgrep, fd, fzf, bat, eza, lazygit, delta, gh CLI, htop, tmux, and more
- Language runtimes: Node.js 22, Python 3
- 10+ AI provider support: Anthropic, OpenAI, Gemini, Groq, AWS Bedrock, Azure OpenAI, Vertex AI, GitHub Models, Ollama
- CI/CD pipeline for Docker Hub + GHCR (amd64 + arm64)
- Docker Compose quick-start and full reference configurations
- Comprehensive README with quick start, troubleshooting, and architecture docs
- Landing page at holycode.coderluii.dev
