# Contributing

## Setup

Requires Node 22.18+ and pnpm (the version is pinned by `packageManager`; install it with `npm i -g pnpm`).

```bash
pnpm install
pnpm build        # the demo and typecheck read the library's built types
pnpm check        # lint + format check + typecheck + tests
pnpm dev          # run the demo app
pnpm docs:dev     # run the docs site
```

Run `pnpm format` to fix formatting and `pnpm lint:fix` for lint fixes.

## Commits and pull requests

PRs are **squash-merged**, so the **PR title** becomes the commit on `main`. It must follow
[Conventional Commits](https://www.conventionalcommits.org); a CI check enforces this.

| Title prefix                                      | Release effect                    | Changelog     |
| ------------------------------------------------- | --------------------------------- | ------------- |
| `fix:`                                            | patch                             | Bug Fixes     |
| `feat:`                                           | minor                             | Features      |
| `feat!:` / `fix!:` or a `BREAKING CHANGE:` footer | minor while `0.x`, major from 1.0 | with a banner |
| `perf:`, `refactor:`, `docs:`, `revert:`          | none on their own                 | listed        |
| `chore:`, `ci:`, `build:`, `test:`, `style:`      | none                              | hidden        |

Use a scope when it helps, e.g. `fix(middleware): ...`.

## Releases

Releases are automated with [release-please](https://github.com/googleapis/release-please); nothing is
versioned by hand.

1. Merge PRs to `main` with Conventional Commit titles.
2. release-please opens (and keeps updating) a **`chore: release x.y.z`** PR with the version bump and
   `CHANGELOG.md` entry.
3. Merge that PR when you want to ship. A tag and GitHub Release are created and the
   **Release** workflow publishes `@anil-labs/vue-routing` to npm with provenance.

If a publish fails, fix the cause and re-run it from **Actions → Release → Run workflow** with the
existing tag (e.g. `v0.2.0`).

### One-time repository setup

- **npm**: package → Settings → Trusted Publisher → GitHub Actions: owner `anilkumarthakur60`, repo
  `vue-routing`, workflow `release.yml`, environment `npm`.
- **GitHub**: Settings → Actions → General → Workflow permissions → tick **Allow GitHub Actions to
  create and approve pull requests** (release-please needs it).
- **GitHub**: create an environment named `npm` (add required reviewers if you want a manual gate on
  publishing).
