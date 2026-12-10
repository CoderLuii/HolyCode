# v1.3.3 dependency audit

This release updates the digest-pinned Node 24.24.0 base, Claude Code 2.1.341, pnpm 12.28.0, Vite 8.4.2, Prettier 3.10.2, GitHub CLI 2.106.1 and the SHA-pinned setup-node action. pnpm ships its own Undici 7.30.5. The smoke check reads the bundled manifest. The lifecycle policy binds the official Claude Code and pnpm tarballs to their integrity hashes and checks the script bodies.

Keep OpenCode 1 and Claude Auth 2 together. Keep TypeScript 6 for tsserver and Prisma 7 for its current client and database graph. Keep Paperclip 2026.831.1 until a separate migration verifies persistent data and rollback. Its published ranges resolve Cursor SDK 1.5.7 and jsdom-owned Undici 8.14.1. The image checks the resolved manifests, Cursor adapter API and jsdom HTTP loading. Roll back to v1.3.2 using untouched copies of the pre-upgrade volumes. Drizzle Kit retains its existing manifest substitution and uses the global esbuild.

## Security delivery policy

Promotion requires native AMD64 and ARM64 qualification of the same image graph. Keep the full Critical/High, fixable and secret reports with the release. Scanner execution errors, missing evidence and project-owned findings block publication. Accepted third-party findings remain visible in the reports.

Keep the non-root user, Chromium sandbox, supplied seccomp profile and closed browser port. Chromium issue #14 tracks an earlier set of findings and was closed with v1.2.8 evidence.
