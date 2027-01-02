# AGENTS.md

Better AliExpress is a Manifest V3 browser extension (Chromium and Firefox) built with TypeScript, Vite and
`webextension-polyfill`. It only runs on `https://*.aliexpress.com`.

## Layout

- `src/manifest.ts`: manifest source. The version comes from `package.json`.
- `src/content`, `src/background`, `src/popup`: extension entry points.
- `src/lib/features`: one file per feature, registered in `features.ts` with a key from `feature-key.ts`.
  `activate` and `disable` must be safe to call repeatedly, and `disable` must undo the DOM changes.
- `e2e`: Playwright tests.
- `dist`: build output. Don't edit or commit it.

## Commands

- `pnpm install`
- `pnpm lint` (`pnpm lint:write` to fix)
- `pnpm build` (type check and build)
- `pnpm test`: loads `dist/` into a headed Chromium and uses the live aliexpress.com. CI does not run it.

CI (`.github/workflows/build.yml`) runs lint and build, but only on pushes to `main` and on manual dispatch. Run both
before opening a PR.

Use Conventional Commits.

## CodeRabbit

Configured in `.coderabbit.yaml`. It reviews a PR once when it opens or is marked ready, not on later pushes, and posts
no status check. Reviews are rate limited per hour.

- After opening a PR or marking it ready, check that CodeRabbit started a review. If it has not within 5 minutes,
  comment `@coderabbitai review` once.
- On a rate limit, don't retry right away. Tell the user.
- Verify each finding before changing code. If you reject one, reply with the reason.
- After fixes, push the whole batch first, then comment `@coderabbitai review` if another review is needed.
- Don't call a PR reviewed unless CodeRabbit posted a review.
