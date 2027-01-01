# My Prism Launcher

My personal fork of [Prism Launcher](https://github.com/PrismLauncher/PrismLauncher), kept up to date with the latest Prism Launcher release, with changes to suit my own preferences. It is not Prism Launcher, and it is unofficial and not affiliated with or endorsed by the Prism Launcher project.

It isn't meant to replace or compete with the original. Others are welcome to use or borrow from it, with no guarantees.

## Changes

Each change lives on its own branch so it's easy to review, and is merged into the default branch.

- **Offline accounts** (`feature/offline-accounts`): offline accounts can be added and used without a Microsoft account.
- **No updater** (`feature/disable-updater`): the built-in updater is disabled, so a build never replaces itself with an official Prism Launcher release.
- **Platform label** (`feature/platform-label`): builds identify themselves as `no-ms` instead of `official`.

## Building

Build it from source like Prism Launcher itself. See the [build instructions](https://prismlauncher.org/wiki/development/build-instructions) for the steps and dependencies. No prebuilt binaries are provided.

On macOS, [MACOS-BUILD.md](MACOS-BUILD.md) has the steps to build it and create the `.dmg` the same way Prism Launcher's CI does.

## About Prism Launcher

For the real project, documentation, downloads and support, go to the original:

- Repository: https://github.com/PrismLauncher/PrismLauncher
- Website: https://prismlauncher.org
