# Contributing

Use the Node.js version in `.nvmrc` (Node.js 26): the unit tests use its built-in `Temporal`. Install [pnpm](https://pnpm.io/installation), then run `pnpm install`.

## Checks

Run `pnpm check` before you open a PR. It runs the same checks as CI, in this order:

```sh
pnpm lint             # oxlint; pnpm lint:fix fixes what it can
pnpm pretty           # oxfmt; pnpm pretty:fix formats every file
pnpm type-check
pnpm build
pnpm test:coverage    # unit tests; coverage of lib/ must stay at 100%
pnpm test:functional  # type checks and runs the test against dist/
pnpm test:smoke       # runs dist/ with plain node
```

To run some of the unit tests, use `pnpm test`, which skips coverage: `pnpm test lib/index.test.ts`.

CI runs the smoke test on Node.js 18 (the minimum in `engines`) and 22 (the minimum from the next major version). `tsconfig.build.json` targets ES2022 so that `dist/` runs there.

## Design rules

- Follow [RFC 2425][rfc2425] and [RFC 2426][rfc2426]: accept every form they allow, and throw a `VCardException` only for what they forbid. Where the library departs from them on purpose, `docs/REFERENCE.md` says so.
- Give a function an options object when 2 or more of its parameters could be swapped, such as 2 strings.
- Semantic versioning:
  - patch: a bug fix, including a fix that makes the output or the input checks follow the RFCs;
  - minor: new API, or a deprecation;
  - major: a removal. Deprecate first, and add the removal to the next-major tracking issue.
- Code, comments and commit messages use American English. Docs, PRs and issues use British English, short sentences and digits for quantities.
- A comment says only what the code cannot show. Leave ticket IDs, dates and history out of comments and test names, except in `TODO(#123)`. Put the reason for leaving something out in the commit or PR.
- Test names start with "should".
- A new dependency needs a reason that a few lines of code cannot cover, and a healthy project: recent releases, active maintenance and wide use on GitHub and npm. `pnpm-workspace.yaml` makes pnpm reject a version that is less than 1 day old, or that has weaker proof of origin than an earlier version.
- GitHub Actions use a full version tag, such as `uses: actions/checkout@v7.0.1`. `.github/workflows/actions.lock` pins each action to a commit. After you change a `uses:` line, run [`gh actions-lock`][gh-actions-lock] and commit the lockfile.

## Release

The release tag is the only source of the version. On `main`, `package.json` and `LIB_VERSION` stay at `0.0.0-development`.

1. Create a GitHub release on `main` with tag `vX.Y.Z` and publish it. A tag on another branch fails the workflow. A pre-release gets the npm dist-tag `next`, a release gets `latest`.
2. The `Publish` workflow runs all checks on the tagged commit. Then 2 jobs run:
   - `build` writes the version from the tag into `package.json` and `LIB_VERSION`, builds, removes the `prepare` script (it sets up Git hooks) and packs the package.
   - `publish` stages that package on npm, where nobody can install it yet. It uses the `npm` environment, which only `v*` tags can use, and runs no code from the repository.
3. Open the **Staged Packages** tab on npmjs.com, check the version and approve it with two-factor authentication (2FA). npm publishes it then. A workflow can't approve a version, so a stolen GitHub token can't publish one.
4. Check the version on npm. If the publish step fails for an external reason, use "Re-run failed jobs". If a check fails, fix it on `main` and release a new version.

## Documentation

Each fact lives in 1 place:

- JSDoc and the option types in `lib/types/VCard.ts`: what a method writes and the rules for its options. Editors show them.
- `docs/REFERENCE.md`: rules that apply to more than 1 method, such as escaping, parameters and errors.
- `docs/MIGRATION.md`: breaking changes and deprecated members, with what to use instead.
- `README.md`: what the library does, installation, a quick start and the method list.

Markdown files keep link references at the end, after a `<!-- References -->` comment, and use no em dashes.

A new deprecation needs:

- a `@deprecated` tag that says what to use instead and that the next major version removes it;
- a row in `docs/MIGRATION.md`;
- an entry in the next-major tracking issue.

[ARCHITECTURE.md](ARCHITECTURE.md) describes the source layout and how a property is added.

<!-- References -->

[gh-actions-lock]: https://github.com/github/gh-actions-lock
[rfc2425]: https://tools.ietf.org/html/rfc2425
[rfc2426]: https://tools.ietf.org/html/rfc2426
