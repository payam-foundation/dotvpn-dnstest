# dotvpn-dnstest

DNS leak test server for a connection check. CoreDNS with one small plugin (`plugin/dnstest`), Caddy for HTTPS, Docker Compose on its own VPS. Module `github.com/payam-foundation/dotvpn-dnstest`.

## Commands

```sh
test -z "$(gofmt -l .)" && go vet ./...
go test -race -count=1 ./...
scripts/smoke.sh                       # builds the image, digs a probe name, reads /r/ID
shellcheck deploy/update.sh scripts/smoke.sh
```

If a parent directory has a `go.work`, set `GOWORK=off`.

## Invariants

- Authoritative for one delegated zone and never recursive: every other name gets `REFUSED`. It is not an open resolver.
- No query log: no `log` plugin, no Caddy access log.
- Results live 60 seconds in memory and vanish on restart.

## Docs

`README.md`.

## Flow

Pull requests only, never push to `main`. PR title is a Conventional Commit, commits are signed off (`git commit -s`), merges are squash-only. Releases come from release-please. See `CONTRIBUTING.md`.

## Release notes

PRs include a `## Release notes` section (or `none`). Before merging a release-please PR, curate `CHANGELOG.md` into Added/Changed/Fixed and Upgrade notes. Never hand-tag. 

## CI

- pull_request: `test`, `security`, `shellcheck`, `smoke`, `pr-title`, `dco`. tag `v*`: release.
- Required checks (exact names; renaming one needs a ruleset edit): `test`, `security`, `shellcheck`, `smoke`, `pr-title`, `dco`.
- `main` is not re-tested on push; strict up-to-date merges make the PR run authoritative.
