# AGENTS.md

Guidance for agents working in this repository. This is the Slack API client for
Deno Run on Slack projects, published as `@slack/api` on JSR and
`deno_slack_api` on deno.land/x.

`README.md` and `.github/` already cover usage, contributing, releases, and the
PR and issue templates. Link to them instead of duplicating them here.

## Writing style

- Do not use em dashes anywhere: prose, code, comments, commit messages, or PR
  text. Use a regular hyphen, "i.e."/"e.g.", or parentheses instead. Neither
  `deno fmt` nor `deno lint` checks for them, so hold the line manually.
- Write self-explanatory code. Do not add comments that restate what the code
  does. Comment only to explain a non-obvious edge case or the reason behind a
  decision.
- JSDoc on exported helpers is consumer-facing API documentation, not inline
  how-it-works commentary, so it stays.

## Code conventions

- `SlackAPI()` in `src/mod.ts` wraps a `BaseSlackAPIClient` in a proxy
  (`src/api-proxy.ts`) so a `client.<group>.<method>()` call maps to an API
  method name.
- Generated method types live in `src/generated/method-types/`. Hand-written
  types for specific methods live in `src/typed-method-types/` and are listed in
  `methodsWithCustomTypes` in `src/typed-method-types/mod.ts`.
- Use `import type` for type-only imports and keep explicit `.ts` extensions on
  relative imports. Add external dependencies to the import map in `deno.jsonc`
  (`@std/assert`, `@std/testing/mock`, and so on). `src/deps.ts` is the one file
  that imports a `jsr:` URL directly.

## Verifying changes

- Run `deno task test` before finishing. This is the gate CI enforces. It chains
  `deno fmt --check`, `deno lint`, and `deno test`. CI runs it on Deno `v1.x`,
  `v1.46.2` (the Run on Slack version), and `v2.x`, so avoid APIs that only one
  of them has.
- Run a single test file with `deno test <file> [--filter "<name>"]`. Collect
  coverage with `deno task test:coverage`.
- CI also builds the npm package (`deno run -A scripts/build_npm.ts`) and
  type-checks the Deno sample apps against this branch
  (`.github/workflows/samples.yml`). Run the npm build when changing exports or
  `deno.jsonc`.

## Test mechanics

- Name test files `<name>_test.ts` so `deno test` picks them up. Most sit next
  to the file they test. Trigger tests live in
  `src/typed-method-types/workflows/triggers/tests/`, with their fixtures.
- Most tests use `Deno.test` and group related cases with `t.step`. A few use
  `describe`/`it` from `@std/testing/bdd`. Match the file you are editing.
- Stub HTTP calls with `stubFetch` from `testing/http.ts` and the `using`
  keyword, so the stub is restored at the end of the block. Spy and stub
  anything else with `@std/testing/mock`.

## Repo-specific traps

- Files under `src/generated/` are generated from the method list in
  `scripts/src/public-api-methods.ts`. Never hand-edit them: change the list or
  the generator, then run `./scripts/generate` from the repo root (see
  `scripts/README.md`). It also regenerates
  `src/generated/method-types/api_method_types_test.ts`.
- The proxy only wraps properties a function doesn't already have. A method
  whose last name part is `apply`, `call`, or `bind` (like
  `enterprise.auth.idpconfig.apply`) resolves to the `Function.prototype` method
  instead of an API call. Use `client.apiCall("<method>", args)` for those.
- Adding a method to `methodsWithCustomTypes` needs a `./scripts/generate` run,
  so the generated type for that method is removed.
- The public API is the top-level exports of `src/mod.ts` and `src/types.ts`
  only. Everything else is internal and unstable. Adding to those files is a
  semver-relevant change (see the "Versioning" section of `README.md`).

## Commits and PRs

- Maintainers' commits and PR titles follow Conventional Commits (`feat:`,
  `fix:`, `chore:`, `test:`, `docs:`).
- Apply the appropriate `semver:major|minor|patch` label to each PR.
- Open PRs using `.github/PULL_REQUEST_TEMPLATE.md`. For the full contribution
  and release process, see `.github/CONTRIBUTING.md` and
  `.github/maintainers_guide.md`.
