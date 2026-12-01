# avatarsniff rules

- Detectors are purely structural: never match specific palette colours. Every threshold is an overridable `DetectOptions` field with its default in `DEFAULTS`; tune there, never hardcode.
- Detection is tested against real images only (`test/fixtures/`), not synthesized ones. Decoder tests may synthesize bytes via `test/image-helpers.ts`.
- The lib has zero install dependencies: all decoders are bundled into `dist` (devDeps inlined by tsup). The site never reaches npm consumers (`files: ["dist"]`).
- When adding a `.wasm`-importing module, the build's esbuild `binary` loader and the test env's `wasm-as-bytes` Vite plugin (`vitest.config.ts`) must agree so wasm resolves to bytes identically in `dist` and in tests.
- `local-default/` and `local-real/` fixture folders are git-ignored (faces, PII). Never commit images into them.
- The global `pnpm` binary fails to run scripts locally (corepack disabled, deps-check spawn error). Run binaries directly from `lib/` (see DOCS.md); CI and Docker use `pnpm` scripts normally.
