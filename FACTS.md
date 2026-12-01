# avatarsniff facts

- Tracker: none (no backlog folder, no ticket tool named in the repo).
- Release flow: main only. Work lands on `main` (CI on every push to `main` and on pull requests). The npm package is published by `.github/workflows/release.yml` when a `v*` tag is pushed (OIDC trusted publishing, no NPM_TOKEN).
- Repo: `tunctn/avatarsniff` (personal account), a pnpm workspace with two packages:
  - `lib/`: `avatarsniff`, the published npm package. Nearly all work happens here.
  - `site/`: `avatarsniff-site` (private, never published), a Next.js 15 / React 19 demo at https://avatarsniff.tunc.co, deployed to Coolify. Depends on the lib via `workspace:*`; the lib must be built (`lib/dist/`) before the site builds.
- Deploy: root `Dockerfile` builds the whole workspace (install, build lib, build site, run Next's standalone server `node site/server.js`). Build context must be the repo root. In Coolify: Build Pack = Dockerfile, Base Directory = `/`, Dockerfile = `/Dockerfile`. Standalone output is set in `site/next.config.mjs`.
- Publishing the lib: bump `version` in `lib/package.json`, then tag `v*`. By hand: build with `./node_modules/.bin/tsup` and `npm publish --ignore-scripts` (`prepublishOnly` runs `pnpm build`, which fails locally).
- Pipeline: encoded bytes → `decode.ts` (RGBA) → `analyze.ts` (verdict). Public entry point is `sniff` in `sniff.ts`; `index.ts` only re-exports. Detectors in priority order, first match wins: `initials`, `solidColor`, `personIcon`, `identicon`. Opt-in decoders: `avatarsniff/webp`, `avatarsniff/svg`.
