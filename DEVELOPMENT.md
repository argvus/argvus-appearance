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
