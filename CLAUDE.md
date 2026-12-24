# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Native GPUI (Rust) desktop client for the zhconvert.org (繁化姬) API: a WebView-free port of
[fanhuaji-tauri](https://github.com/fanhuaji-desktop/fanhuaji-tauri). Single binary crate.

## Commands

```bash
cargo run                                   # debug build
cargo test                                  # all unit tests
cargo test queue::                          # tests in one module (diff, files, i18n, queue, settings, updater, main)
cargo test <test_name>                      # single test
cargo fmt --check                           # CI runs fmt, clippy, test — all must pass
cargo clippy --all-targets -- -D warnings
./scripts/bundle-macos.sh                   # target/release/bundle/Fanhuaji.app (unsigned)
```

Full Xcode is not needed (Metal shaders compile at launch via `runtime_shaders`). Linux
system deps are listed in `.github/workflows/ci.yml`.

## Dependencies to be careful with

- `gpui`, `gpui_platform`, `gpui-component` and `gpui-kit-assets` are pinned exactly and must
  move together: gpui-component pins the gpui version. Its 1.x API is stable, but gpui is
  still 0.x and can change in any gpui-component minor release.
- The `font-kit` feature on `gpui_platform` is required on macOS or no text renders.
- `fanhuaji-core` is a git dependency on the Tauri repo's `main` branch. It owns the API
  client, chunking, encoding detection, EPUB handling and backups — backend changes belong
  there, not here. For local work, patch it via an uncommitted `.cargo/config.toml`
  (snippet in README.md and Cargo.toml).

## Architecture

- `main.rs` holds the single `Fanhuaji` entity (app state + all behavior, GPUI `actions!`);
  `view.rs` is its `impl Render` (pure rendering split across `render_*` methods). Keep
  behavior in `main.rs` and layout in `view.rs`.
- Async: fanhuaji-core uses reqwest + tokio, but GPUI has its own executor. A global tokio
  runtime `RT` runs network/blocking work (`RT.spawn` / `RT.spawn_blocking`), and the
  result is awaited inside `cx.spawn` / `cx.spawn_in(window, …)` to update the entity.
  Follow this pattern for any new I/O.
- Pure modules (`queue`, `diff`, `i18n`, `files`, `settings`) are ports of the Tauri app's
  TypeScript (`queue.ts`, `diff.ts`, `i18n.ts`) and were ported test-first from its vitest
  suites; keep behavior in sync with the Tauri originals and keep them unit-tested.
- i18n: `locales/{en,zh-CN,zh-TW}.json` are embedded with `include_str!`; look up strings
  with `i18n::t(key)`. Add new keys to all three files.
- `updater.rs`: checks GitHub Releases, downloads the platform zip, verifies its minisign
  signature against `PUBLIC_KEY`, and replaces the running `.app`/executable in place.
  Never change `PUBLIC_KEY` — that strands every installed copy. Asset names
  (`Fanhuaji-<os>-<arch>.zip`) must match what `release.yml` produces.

## Release

Bump `version` in `Cargo.toml`, push tag `v<version>`. `release.yml` builds macOS
(arm64/x86_64), Windows x86_64 and Linux (x86_64/arm64) zips, signs them with minisign
(`MINISIGN_SECRET_KEY` secret) and publishes the GitHub Release.
