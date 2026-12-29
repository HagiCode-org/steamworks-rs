# steamworks-rs

## Overview

- Rust bindings to the Steamworks SDK. Crate `steamworks` 0.12.2 wraps the raw FFI crate `steamworks-sys` 0.12.0. README: SDK 1.62, MSRV 1.80.0.
- License: MIT / Apache-2.0 (`LICENSE-MIT`, `LICENSE-APACHE`). The SDK files under `steamworks-sys/lib/steam/` are excluded from that license.
- This is the `HagiCode-org` personal fork of `Noxime/steamworks-rs` (the `repository` field in both `Cargo.toml` files points upstream; no `upstream` remote is configured here), shaped for agent use and the maintainer's own projects. The README's "About this fork" section lists the fork's additions: `UpdateHandle::language`, additional Workshop previews, item and app dependencies, known game versions, preview videos, user item actions and serde callback payloads (in `src/ugc.rs` and the callback types), plus wider wrappers for Friends, Apps, Utils, User, RemoteStorage, Inventory, HTTP, NetworkingUtils, Timeline and UserStats in their own modules. Keep upstream structure so changes can be contributed back.
- Main consumer: `HagiCode-org/steamworks.js`, which vendors this repo as `vendor/steamworks-rs` with features `serde` and `raw-bindings`. Push changes here before bumping that submodule pointer there.

## Layout

- `src/`: safe API, one module per Steam interface (`app.rs`, `friends.rs`, `ugc.rs`, `user.rs`, `user_stats/`, `matchmaking.rs`, `networking_*.rs`, `remote_storage.rs`, `screenshots.rs`, `server.rs`, `utils.rs`, ...). `Client` is in `src/lib.rs`; `Server` is in `src/server.rs`.
- `steamworks-sys/`: raw bindings. `src/{linux,macos,windows}_bindings.rs` are generated and committed. Also `build.rs`, `Makefile`, and `lib/steam/` (SDK headers in `public/steam/`, prebuilt `redistributable_bin/`; both tracked in git).
- `examples/`: `chat-example`, `workshop`, `lobby`, `networking-messages`, `game-server` are workspace members. `achievements` contains only a Readme.
- `steam_appid.txt` contains `480` (Spacewar), used when running examples. `rustfmt.toml` excludes `steamworks-sys`.
- `updating-steamworks-sdk-version.md`: maintainer steps for SDK upgrades.
- `.hagicode/project.yaml` declares the `local-hub-source` workflow form for the `hagicode-extend` skill kit.
- `.github/workflows/ci.yml` is the CI. `.gitea/workflows/sync-main.yml` is a Gitea Actions workflow on the local hub: it fast-forwards GitHub's `main` to the hub's `main` on push to `main` and every 30 minutes.

## Build, test, run

- Root `Cargo.toml` defines the workspace (`steamworks-sys` plus the examples).
- Features of `steamworks`: `raw-bindings` (re-exports `steamworks_sys` as `steamworks::sys`), `image`, `serde`. `steamworks-sys` has `rebuild-bindings`, which needs `bindgen`.
- CI (`.github/workflows/ci.yml`, Windows and Ubuntu, stable, nightly and 1.80.0; macOS was removed from the matrix and is paused): `cargo fmt --all -- --check` (Linux), `cargo build --lib`, then `cargo build --examples`. The examples step's `if:` is malformed, and root `cargo build --examples` compiles no example crate: they are workspace members but not default members (`cargo metadata` lists only `steamworks` as default), so build one with `cargo build -p <name>` (`chat-example`, `workshop`, `lobby`, `networking-messages`, `game-server`). Ubuntu installs libudev, X11, GL and ALSA dev packages first.
- CI does not run `cargo test`. Unit tests with `#[test]` exist in several `src/` modules (for example `error.rs`, `networking_types.rs`, `matchmaking.rs`); run them locally. Examples need a running Steam client.
- Regenerate bindings with `cargo build --features rebuild-bindings` in `steamworks-sys` with `STEAM_SDK_LOCATION=./lib/steam`, or the `Makefile` targets (`windows`, `linux`, `macos`, `local`). The `.github/workflows/rebuild-bindings.yml` workflow is no longer in this repo. The full SDK upgrade is in `updating-steamworks-sdk-version.md`.
- `steamworks-sys/build.rs` links the Steam library from `$STEAM_SDK_LOCATION/redistributable_bin/<win64|linux64|linux32|osx>` (32-bit Windows uses `redistributable_bin/` itself) (default `steamworks-sys/lib/steam`). At runtime the redistributable (`steam_api64.dll`, `libsteam_api.so`, `libsteam_api.dylib`) must be next to the executable.

## Conventions

- Format with `cargo fmt`. CI enforces `--check` on Linux.
- Safe wrappers call `sys::SteamAPI_*` inside `unsafe` and expose builder-style `#[must_use]` setters on handles such as `UpdateHandle`. Copy the style of neighbouring functions.
- Do not hand-edit `*_bindings.rs`, SDK headers or SDK binaries. Regenerate them through the SDK upgrade or `rebuild-bindings` flow.
- Keep `rust-version = "1.80.0"` compatible; CI builds on 1.80.0.
- The repo has no contribution or commit-message guide.

## Gotchas

- `.gitignore` ignores `Cargo.lock` and `steamworks-sys/lib/steam/*`, except `public/` and `redistributable_bin/`. A repository-wide `git add` will not pick up other SDK files.
- The SDK headers and binaries are committed. Check their license terms before redistributing.
- The README install snippet uses a git dependency on this fork, because the crates.io `steamworks` crate is upstream. Keep it that way if you edit the README.
- `updating-steamworks-sdk-version.md` links to the upstream `Noxime/steamworks-rs` Actions page, not this fork's.
- Remotes: `origin` is the local Gitea hub and `github` is the public GitHub repository. `sync-main` fails instead of overwriting when GitHub's `main` has diverged, so a commit made only on GitHub's `main` breaks that sync.
