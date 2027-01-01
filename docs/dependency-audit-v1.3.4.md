# v1.3.4 dependency audit

This release updates Claude Code 2.1.358, pnpm 12.31.0, ESLint 10.17.0, Prettier 3.10.3, tsx 4.23.18, Vite 8.4.6, Lighthouse 13.9.1, Wrangler 4.177.0 with its declared Miniflare 5.20261217.1 and workerd 1.20261217.1, GitHub CLI 2.108.0, fzf 0.77.0, lazygit 0.69.0 and delta 0.26.3. Lighthouse 13.9.1 declares trace-engine 0.0.72. pnpm ships its own Undici 7.30.5. The smoke check reads the bundled manifest. The lifecycle policy binds the official Claude Code and pnpm tarballs to their integrity hashes and checks the script bodies.

Keep OpenCode 1 and Claude Auth 2 together. Keep TypeScript 6 for tsserver and Prisma 7 for its current client and database graph. Keep Paperclip 2026.831.1 itself until a separate migration verifies persistent data and rollback. Its existing ranges now resolve Cursor SDK 1.7.0, so the expectation, official integrity and selected-manifest fixture were refreshed after disposable-prefix verification under Node 24.22.2 and npm 12.2.3: resolved graph, integrity-verified tarball payload, SDK API/type checks and the adapter missing-key diagnostic. Paperclip, jsdom 30.1.3 and Undici 8.14.1 remain unchanged. Keep the Node 24.24.0 base. Roll back to v1.3.3 using untouched copies of the pre-upgrade volumes. Drizzle Kit retains its existing manifest substitution and uses the global esbuild.

## Security delivery policy

Promotion requires native AMD64 and ARM64 qualification of the same image graph. Keep the full Critical/High, fixable and secret reports with the release. Scanner execution errors, missing evidence and project-owned findings block publication. Accepted third-party findings remain visible in the reports.

Keep the non-root user, Chromium sandbox, supplied seccomp profile and closed browser port. Chromium issue #14 tracks an earlier set of findings and was closed with v1.2.8 evidence.
