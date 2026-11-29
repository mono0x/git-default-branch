# git-default-branch

Get the default branch of a Git repository.

## Development

Install the tools and Git hook with `mise install` and `hk install`. Run
`hk check --all` to check the repository, or `hk fix` to format changed files.
Run `cargo clippy --all-targets --all-features -- -D warnings` separately.

## Releasing

Configure the `RELEASE_APP_CLIENT_ID` variable and the `RELEASE_APP_PRIVATE_KEY`
secret in the `release` environment for a GitHub App installed on this
repository. The App needs Contents write permission and must be allowed to push
to `main` under the repository's branch rules. Only the `push` job of the
Release workflow uses this environment, and it runs no third-party tool after
creating the App token.

Wait for the latest push CI run on `main` to succeed, then run the Release
workflow manually on `main`. Its `push` job updates `Cargo.toml` and
`Cargo.lock` with `sed` and `awk`, commits the version change, and pushes it
to `main` atomically with a `v0.YYYYMMDD.N` tag.
The date is the workflow run's creation date in Asia/Tokyo, and `N` is the
workflow run number.

The build job uses GoReleaser to create archives for Linux x86_64 and macOS
x86_64/ARM64, with checksums and attestations. The publish job verifies the
checksums, uploads the archives to a draft release, and publishes it with
GitHub-generated release notes.

If a run fails, rerun its failed jobs to reuse the same version and tag.
An already published release is skipped. If preparation fails because `main`
has advanced, wait for CI to succeed and start a new workflow run.

To build release artifacts locally without publishing (requires macOS and Xcode
Command Line Tools):

```sh
mise install
mise exec -- goreleaser release --snapshot --clean
```

Artifacts are written to `dist/` using GoReleaser's default file names.
