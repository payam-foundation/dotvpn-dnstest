# Contributing

Thanks for helping. dotvpn-dnstest is source-available under the PolyForm Noncommercial License 1.0.0 (see `LICENSE`).

## Ground rules

- Open an issue before a large change. Small fixes can go straight to a pull request.
- Keep changes minimal: standard library first, no new dependency for what a few lines do, no placeholder code.
- The server stays authoritative for one zone, never recursive, and keeps no query log.
- Never commit secrets, real hostnames or real IP addresses. Use documentation values (`example.com`, `203.0.113.0/24`).
- Security issues: follow `SECURITY.md`, not a public issue.

## Development

See the "Development" section of `README.md` for build and test commands.

## Workflow

`main` is protected: no direct pushes. Every change is a pull request.

1. Branch from `main` as `type/short-slug` (`feat/`, `fix/`, `docs/`, `ci/`, `chore/`). External contributors fork.
2. Commit with sign-off: `git commit -s`.
3. Open a PR. The title must be a Conventional Commit (`feat: add X`, `fix(plugin): Y`); it becomes the squash commit on `main`.
4. Required checks must pass. Merges are squash-only with a linear history.
5. Releases are automated: release-please opens a release PR from the Conventional Commits on `main`. Merging it creates the tag `vX.Y.Z` and the release; the tag triggers the GHCR image publish. Never tag by hand.

## Release notes

Feature and fix PRs must include a `## Release notes` section (or `none`).
When release-please opens `chore(main): release X.Y.Z`, edit `CHANGELOG.md` on
that PR before merge: rewrite squash titles into clear Added/Changed/Fixed
bullets and Upgrade notes (Stalwart-style). Do not hand-create tags; do not
open many parallel micro-PRs on the same files just to inflate the changelog.

### CI

Required checks (exact names; renaming one needs a ruleset edit): `test`, `security`, `shellcheck`, `smoke`, `pr-title`, `dco`.

`main` is also tested on push; still treat the PR run as the merge gate. Run `go vet ./... && go test -race -count=1 ./...` and `scripts/smoke.sh` locally first and let CI confirm it.

## Licence of contributions

By submitting a contribution you agree that it is licensed under the same terms as the repository (PolyForm Noncommercial 1.0.0), and that you have the right to submit it. Sign off commits with `git commit -s` (Developer Certificate of Origin).
