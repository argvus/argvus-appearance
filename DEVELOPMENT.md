# Development

Argvus Appearance contains shared themes and appearance integration for Argvus.

## Requirements

This repository is config-only. Local validation requires `make`, a POSIX
shell and standard POSIX install tools.

On Arch Linux, the package recipes live at `packaging/arch/remote/PKGBUILD` and
`packaging/arch/local/PKGBUILD`.

## Commands

Validate the expected asset layout:

```sh
make validate
python tools/test-theme-switch.py
```

Build the local package:

```sh
make build
```

## Package Contents

The Arch package installs:

```text
/usr/share/argvus/appearance/{config,sh,docs}/
/usr/share/licenses/argvus-appearance/LICENSE
```

Wallpapers and fonts live in the `argvus-wallpapers` and `argvus-fonts`
packages.

The package is architecture-independent, so `makepkg` produces a file named
`argvus-appearance-X.Y.Z-1-any.pkg.tar.zst`. The release publishes it to the OrbitBits
pacman repository (`https://packages.orbitbits.com/arch/$arch`) through `orbitbits/packaging`.

## Release Flow

1. Tag `vX.Y.Z` and push the tag.
2. Confirm the `package` job builds `argvus-appearance-X.Y.Z-1-any.pkg.tar.zst`, lints it with namcap, and uploads the package and `SHA256SUMS` as a workflow artifact. The package job also creates a GitHub Release for the tag with generated release notes; GitHub attaches only the source archives, and no package file and no `SHA256SUMS` is attached to it.
3. Confirm the `publish` job sends the publish request to `orbitbits/packaging`, which publishes the package to the OrbitBits pacman repository.

The workflow artifact is kept for one day and is discarded after that; it is only a transport to `orbitbits/packaging`. Published repository files are
immutable, so a rebuild with different content needs a higher `pkgrel`.

## GitLab CI

`.gitlab-ci.yml` includes `ci/gitlab/arch-package.yml` from the GitLab project `orbitbits/packaging` (branch `main`). It sets only the inputs that differ from the defaults, such as `pkgbuild_dir` and `validate_command`.

- Merge request: `validate` runs `validate_command` as an unprivileged user, and `spellcheck` runs cspell on the changed files.
- Push to the default branch: the same two jobs are manual, to save GitLab compute minutes.
- Tag `v*`: `package` runs `make validate`, builds the Arch package, writes `SHA256SUMS` and keeps the artifact for one day. `release` creates the GitLab release. `publish` asks `orbitbits/packaging` to publish the package.

If the PKGBUILD names ARGVUS sources as GitHub archives, `package` creates them from the GitLab clones with `git archive`, so the PKGBUILD does not change. No secret is needed: `publish` uses `CI_JOB_TOKEN`.

GitLab and GitHub are independent. Push a tag to each platform to release there. Each platform builds its own copy, so the files of one version can differ. Configure only one of the two repositories as a package source.
