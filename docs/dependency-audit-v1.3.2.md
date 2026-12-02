# v1.3.2 dependency audit

Node 24.23.0, OpenCode 1.19.6, Claude Code 2.1.333, npm 12.2.3, pnpm 12.25.1, Vite 8.4.0, ESLint 10.16.0 and OpenSpec 1.17.0 keep their existing major versions. Wrangler 4.170.0 uses the published Miniflare 5.20261129.0-beta and workerd 1.20261129.1 graph. The Python 3.13 runtime and bootstrap lockfiles bind the selected Python packages to published hashes. Native CLI archives and scanners are pinned by digest.

npm keeps its bundled node-gyp and Undici. pnpm keeps its bundled Undici 7.30.2. Drizzle Kit retains the existing local manifest customization that replaces the legacy loader and nested esbuild with the global esbuild pin.

Paperclip stays at 2026.831.1 with Cursor SDK 1.5.3 and jsdom-owned Undici 8.14.0, as resolved by the upstream manifests. The adapter API and missing-key checks pass locally. Keep Claude Auth 2, TypeScript 6, Prisma 7, json-server 0.17, and Apprise 1 until separate upgrade checks cover the migration, owner graph, or feature compatibility. Paperclip rollback uses v1.3.1 with untouched pre-upgrade copies of all persistent volumes.

## Security delivery policy

The release requires native AMD64 and native ARM64 qualification against the exact promoted graph. Retain complete Critical/High, fixable and secret reports. Known third-party dependency findings are advisory. Project-owned findings, missing evidence and scanner execution failures remain blocking.

Chromium issue #14 was closed with prior release evidence. Preserve the non-root user, Chromium sandbox, seccomp profile and closed browser port. Review the release assets for current image-bound reports.
