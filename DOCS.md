# avatarsniff docs

- Overview and usage: [README.md](README.md). Fixtures: `lib/test/fixtures/README.md`.
- Architecture is in FACTS.md; the code is under `lib/src`.

## How to verify

From `lib/`, run the binaries directly:

```bash
./node_modules/.bin/vitest run                        # full test suite
./node_modules/.bin/vitest run test/analyze.test.ts   # single file
./node_modules/.bin/vitest run -t "name of test"      # single test by name
./node_modules/.bin/vitest run --coverage             # coverage (gate in vitest.config.ts)
./node_modules/.bin/tsc --noEmit                      # typecheck
./node_modules/.bin/tsup                              # build dist/ (esm + cjs + dts)
```

From `site/` (needs `lib/dist` built first): `./node_modules/.bin/next dev`, `./node_modules/.bin/next build`. Refresh the fixture corpus with `node test/fixtures/fetch.mjs`. CI (`.github/workflows/ci.yml`, Node 24) runs typecheck, coverage and build for the lib, then builds the site.
