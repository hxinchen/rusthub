# RustHub · Software rewritten in Rust

[简体中文](README.md) · **English**

**Does your favorite tool have a Rust version?** Look up the original software to see who rewrote it, which parts they tackled, and what might change if you switch.

[Upstream migrations](#migrations) · [Developer and data tools](#dev-tools) · [System commands](#system) · [Media and games](#media) · [Graphics and typography](#graphics) · [Compression and math](#libraries) · [Contribute](CONTRIBUTING.md#english)

> Looking for `find` in Rust? [uutils findutils](https://github.com/uutils/findutils) aims for compatibility with GNU `find`. [fd](https://github.com/sharkdp/fd) also finds files, but has its own options and defaults. RustHub lists uutils so readers can trace an implementation back to a specific tool.

<a name="migrations"></a>

## Upstream migrations

These teams kept the original project name. If you already use one of these tools, you might be running Rust today.

| Project | Migration | What changed |
| --- | --- | --- |
| [fish](https://github.com/fish-shell/fish-shell) | C++ → Rust | The interactive shell switched its core to Rust in [4.0.0](https://github.com/fish-shell/fish-shell/releases/tag/4.0.0). Building from source requires a new toolchain, with little impact on everyday shell use. |
| [Codex CLI](https://github.com/openai/codex) | TypeScript → Rust | The team rebuilt the terminal coding assistant as a native executable. The [announcement](https://github.com/openai/codex/discussions/1174) explains why, and an [early release](https://github.com/openai/codex/blob/rust-v0.20.0/codex-rs/README.md) documents differences between the two implementations. |
| [Turborepo](https://github.com/vercel/turborepo) | Go → Rust | Separating the CLI entry point from the execution logic let the team build the Rust code independently during the migration. The [architecture notes](https://github.com/vercel/turborepo/blob/main/crates/turborepo/README.md) explain the split. |
| [librsvg](https://github.com/GNOME/librsvg) | C → Rust | GNOME gradually ported its SVG renderer between 2016 and 2020 while keeping a C API. The project collects [talks on the migration](https://github.com/GNOME/librsvg#presentations-on-librsvg). |

<a name="dev-tools"></a>

## Developer and data tools

| Original | Rust project | Scope and compatibility |
| --- | --- | --- |
| Git | [gitoxide](https://github.com/GitoxideLabs/gitoxide) | Use the `gix` library to work with Git repositories from Rust. The project advises against depending on the `gix` and `ein` command-line interfaces in scripts because they may change. |
| SQLite | [Turso Database](https://github.com/tursodatabase/turso) | Reimplements the database engine, covering SQL, file formats and the C API. Casting invalid UTF-8 bytes to text is one case where results differ. See the [compatibility notes](https://github.com/tursodatabase/turso/blob/main/COMPAT.md#limitations). |
| jq | [jaq](https://github.com/01mf02/jaq) | Runs jq filters from the command line or inside a Rust program. It also handles formats beyond JSON, including YAML and TOML. |

<a name="system"></a>

## System commands

| Original | Rust project | Scope and compatibility |
| --- | --- | --- |
| GNU coreutils | [uutils coreutils](https://github.com/uutils/coreutils) | Provides cross-platform implementations of `ls`, `cp`, `mv` and other commands. Check the flags your scripts use, as some options and behaviors differ. |
| GNU findutils | [uutils findutils](https://github.com/uutils/findutils) | Covers `find`, `xargs`, `locate` and `updatedb`. The project tracks compatibility by running the GNU test suite and publishing results. |
| GNU diffutils | [uutils diffutils](https://github.com/uutils/diffutils) | Targets compatibility with `diff`, `cmp`, `diff3` and `sdiff`. The project's `diff -u` example shows the patch format. |
| procps | [uutils procps](https://github.com/uutils/procps) | Reads Linux `/proc` data for tools such as `ps`, `free` and `pgrep`. The upstream checklist tracks progress by command. |
| sudo and su | [sudo-rs](https://github.com/trifectatechfoundation/sudo-rs) | Reimplements both commands. Some configuration options behave differently. Check the [upstream comparison](https://github.com/trifectatechfoundation/sudo-rs#differences-from-original-sudo) before migrating. |

<a name="media"></a>

## Media and games

| Original | Rust project | Scope and compatibility |
| --- | --- | --- |
| Adobe Flash Player | [Ruffle](https://github.com/ruffle-rs/ruffle) | Emulates Flash Player on the desktop and in browsers. ActionScript support is incomplete. Try your SWF file in the [web demo](https://ruffle.rs/demo/). |
| Cave Story | [doukutsu-rs](https://github.com/doukutsu-rs/doukutsu-rs) | Reimplements the game engine. You need compatible game data files, which the repository does not include. |
| OptiPNG | [Oxipng](https://github.com/oxipng/oxipng) | Began as a multithreaded rewrite of the lossless PNG optimizer. It now supports APNG and has its own command-line options. The [project history](https://github.com/oxipng/oxipng#history) explains how the two diverged. |

<a name="graphics"></a>

## Graphics and typography

| Original | Rust project | Scope and compatibility |
| --- | --- | --- |
| HarfBuzz | [HarfRust](https://github.com/harfbuzz/harfrust) | Ports the text shaping engine that turns characters into positioned glyphs. Callers scale the results themselves, and some font library integrations [differ](https://github.com/harfbuzz/harfrust#major-changes). |
| Skia | [tiny-skia](https://github.com/linebender/tiny-skia) | Ports a subset of Skia's CPU drawing operations, including path fills, strokes and clipping. Text rendering requires another library. |

<a name="libraries"></a>

## Compression and math

| Original | Rust project | Scope and compatibility |
| --- | --- | --- |
| zlib | [zlib-rs](https://github.com/trifectatechfoundation/zlib-rs) | Reimplements compression and decompression. Use `zlib-rs` for the Rust API or `libz-rs-sys` for a zlib-compatible C API. |
| libbzip2 | [libbzip2-rs](https://github.com/trifectatechfoundation/libbzip2-rs) | Implements a libbzip2-compatible C API. Rust programs can also use this backend through the `bzip2` crate. |
| miniz | [miniz_oxide](https://github.com/Frommi/miniz_oxide) | The [Rust core](https://github.com/Frommi/miniz_oxide/blob/master/miniz_oxide/src/lib.rs) encodes and decodes DEFLATE and zlib streams. The experimental C API uses different data structure layouts from the original. |
| musl math library | [libm](https://github.com/rust-lang/compiler-builtins/tree/main/libm) | Ports floating-point math functions from musl. Development moved from the [original repository](https://github.com/rust-lang/libm) to `compiler-builtins`. The port covers the math library only. |

## Inclusion criteria

Each entry names the original software and links to project documentation, release notes or a maintainer's account of the rewrite. We include upstream migrations, independent reimplementations, emulators and clearly scoped partial ports. We exclude bindings alone, similar tools without a documented rewrite relationship, and plans without an implementation.

Project names link to upstream repositories. Compatibility notes summarize upstream documentation. RustHub has not independently tested each implementation. [Suggest a project](https://github.com/hxinchen/rusthub/issues/new?template=recommend.yml), [correct an entry](CONTRIBUTING.md#english) or [share your migration experience](https://github.com/hxinchen/rusthub/discussions).

RustHub's original catalog content is available under [CC0 1.0](LICENSE). The listed projects retain their respective rights to code, names and assets.
