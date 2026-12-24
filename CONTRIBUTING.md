# Contributing to igan

Thanks for helping. igan is a set of libraries for calendars and scheduling: [yugajs](https://github.com/igan-project/yuga), [@igan/vitest-report](https://github.com/igan-project/vitest-report) and the shared design in [atmospherics](https://github.com/igan-project/atmospherics). [pora](https://github.com/igan-project/pora) and [hidori](https://github.com/igan-project/hidori) are still being planned and have no code yet, so ideas about the plans for [pora](https://pora.igan.dev/plan/) and [hidori](https://hidori.igan.dev/plan/) help more than pull requests.

## Before you start

- **Questions and ideas** go to [Discussions](https://github.com/igan-project/yuga/discussions), not issues.
- **Bugs and feature requests** use the issue forms of the repository. Search first, an issue may already cover it.
- **Security issues** never go in public issues, see [SECURITY.md](SECURITY.md).
- For anything bigger than a small fix, open an issue first so the approach can be agreed before you write it.

## Setup

The repositories use Node.js 26 (see `.nvmrc`) and pnpm (the version in `packageManager`, run `corepack enable` once).

```sh
pnpm install
pnpm check # tests, spelling, lint, unused code, formatting, types and the build
```

`pnpm check` is what CI runs, it must pass. `pnpm format` fixes formatting, and new words go in `.words.txt`.

## Pull requests

- One change per pull request, with tests. In yugajs, behavior is tested against Day.js (and Moment.js or Temporal where Day.js has no answer); a difference from Day.js is documented on [the parity page](https://yuga.igan.dev/about/dayjs-parity/) as intentional.
- Add a changeset for anything users see: `pnpm changeset`, then pick the version bump. Breaking changes say so and how to migrate.
- Size and speed matter. Say what your change costs in bytes (`pnpm size`) and, for hot paths, show a before/after benchmark (`pnpm bench`).
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org) (`fix:`, `feat:`, `perf:`, `docs:`, `test:`, `ci:`, `chore:`).

## Code of conduct

Everyone taking part follows the [code of conduct](CODE_OF_CONDUCT.md).
