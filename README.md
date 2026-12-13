# Netcrawler Darkmode · Rust

Darkmode keeps FreeHand’s bash-first tool surface with native Rust startup and convenient named provider configuration.

This workspace builds one console executable, `darkmode`. It is a standalone source export from the
[FreeHand](https://github.com/microsoft/FreeHand) fork, not a desktop app.

## Install or update from a release

Use the [latest stable release](https://github.com/spflw/darkmode-rust/releases/latest) on
Apple Silicon (macOS 11+) or x86_64 Linux (glibc 2.39+). To install, you need
curl and Python 3.9+; the installed CLI does not need system Python.

```sh
curl -q -fsS --proto '=https' --tlsv1.2 'https://raw.githubusercontent.com/spflw/darkmode-rust/afda2dc61f4d3d313d856e0d9f30a838ebabac89/install.sh' | sh
```

This runs the [pinned installer](https://github.com/spflw/darkmode-rust/blob/afda2dc61f4d3d313d856e0d9f30a838ebabac89/install.sh) directly. A saved copy can be verified
against SHA-256 `eb9b1102c8bf2dc5557f97fbc3ac5e506bc818a0e402c2d8c3d6413431a0d423` and used to uninstall.

Rerun the same command to update darkmode-rust. It installs the latest stable standalone
executable and its verified license/notices without changing other tools, shell settings,
or your app data. On success it prints commands to check the version, start and uninstall;
it does not launch the app. In the app, use /connect for a non-default provider, then /models
to choose its model.

Prefer your browser? Download the platform executable from the Release and keep the matching version's [repository notices](release-notices/). Compare the executable's size and SHA-256 with its exact asset fields in the [GitHub Releases API](https://docs.github.com/en/rest/releases/assets). No ZIP or TAR file is needed. macOS builds are not notarized. See
[manual install, repair, rollback, and uninstall](INSTALL-UNIX.md) or the
[native Windows notes](WINDOWS.md).

## Build and run

From this checkout, using stable Rust and [Cargo](https://doc.rust-lang.org/cargo/):

```sh
cargo build --manifest-path rust/Cargo.toml --release --locked
./rust/target/release/darkmode --version
./rust/target/release/darkmode
```

Open `/connect` to configure a provider or `/models` (Alt+P) to choose one of its models. Alt+D saves that
pair for new chats. Changing providers in a current chat requires an explicit history-sharing decision; a
cross-protocol switch shares only the visible conversation text on the next prompt. Shell commands run with
your permissions. Use trusted workspaces.

## macOS (Apple Silicon) and Linux (x86_64)

The manual [macOS and Linux workflow](.github/workflows/build-unix-native.yml) builds this edition
with locked Rust dependencies, archives the actual license and copyright notices, and exercises the
extracted CLI with a loopback model, Bash command, and session resume before retaining an artifact.
The workflow does not create GitHub Releases. macOS binaries are ad-hoc signed, not notarized. The
Linux build is for glibc-based distros, not for Alpine Linux. The artifact includes observed platform
requirements, its source commit, and a SHA-256 checksum.

## Windows x64

The manual [Windows build workflow](.github/workflows/build-windows-x64.yml) targets native PE32+ x64.
Its offline gate checks the intended console executable, mock model exchange, a Git Bash command, and resuming
the same temporary session. It does not publish releases or certify the terminal UI or live provider sign-in.
See [WINDOWS.md](WINDOWS.md) for the current validation status and known platform limits.

## Attribution

Derived from Microsoft’s [FreeHand](https://github.com/microsoft/FreeHand). See [LICENSE](LICENSE) and
[third-party notices](licenses/third-party.md).
