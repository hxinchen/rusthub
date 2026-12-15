<p align="center">
  <img src="assets/rusthub.png" width="112" height="112" alt="RustHub">
</p>

<h1 align="center">RustHub</h1>

<p align="center">Discover open-source Rust projects through the software you already know.</p>

<p align="center"><a href="README.md">简体中文</a> &nbsp;·&nbsp; <b>English</b> &nbsp; · &nbsp; <a href="https://github.com/hxinchen/rusthub/issues/new?template=recommend.yml">Suggest a project</a> &nbsp;·&nbsp; <a href="https://github.com/hxinchen/rusthub/discussions">Discussions</a></p>

<p align="center"><a href="#dev-tools">Developer and data tools</a> &nbsp;·&nbsp; <a href="#system">System commands</a> &nbsp;·&nbsp; <a href="#media">Media and games</a> &nbsp;·&nbsp; <a href="#graphics">Graphics and typography</a> &nbsp;·&nbsp; <a href="#libraries">Compression and math</a> &nbsp;·&nbsp; <a href="#migrations">Upstream migrations</a></p>

<a name="dev-tools"></a>

## Developer and data tools

<table>
  <tr><th width="420">Original software</th><th width="420">Rust project</th></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/git.png" width="30" alt="" align="absmiddle">&nbsp; <strong>Git</strong><br><a href="https://github.com/git/git">git/git</a></td>
    <td width="420" align="center"><img src="assets/icons/gitoxide.png" width="30" alt="" align="absmiddle">&nbsp; <strong>gitoxide</strong><br><a href="https://github.com/GitoxideLabs/gitoxide">GitoxideLabs/gitoxide</a></td>
  </tr>
  <tr><td colspan="2">Use the <code>gix</code> library to work with Git repositories. The <code>gix</code> and <code>ein</code> command-line interfaces may change, so upstream advises against scripting them.</td></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/sqlite.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>SQLite</strong><br><a href="https://github.com/sqlite/sqlite">sqlite/sqlite</a></td>
    <td width="420" align="center"><img src="assets/icons/turso.png" width="30" alt="" align="absmiddle">&nbsp; <strong>Turso Database</strong><br><a href="https://github.com/tursodatabase/turso">tursodatabase/turso</a></td>
  </tr>
  <tr><td colspan="2">Targets SQLite’s SQL, file format and C API. Casting invalid UTF-8 to text produces <a href="https://github.com/tursodatabase/turso/blob/main/COMPAT.md#limitations">different results</a>.</td></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/jq.png" width="30" alt="" align="absmiddle">&nbsp; <strong>jq</strong><br><a href="https://github.com/jqlang/jq">jqlang/jq</a></td>
    <td width="420" align="center"><img src="assets/icons/jaq.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>jaq</strong><br><a href="https://github.com/01mf02/jaq">01mf02/jaq</a></td>
  </tr>
  <tr><td colspan="2">Run jq filters in a terminal or a Rust program. Alongside JSON, jaq supports YAML, TOML and other formats.</td></tr>
</table>

<a name="system"></a>

## System commands

<table>
  <tr><th width="420">Original software</th><th width="420">Rust project</th></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/gnu.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>GNU coreutils</strong><br><a href="https://github.com/coreutils/coreutils">coreutils/coreutils</a></td>
    <td width="420" align="center"><img src="assets/icons/uutils.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>uutils coreutils</strong><br><a href="https://github.com/uutils/coreutils">uutils/coreutils</a></td>
  </tr>
  <tr><td colspan="2">Cross-platform implementations of <code>ls</code>, <code>cp</code>, <code>mv</code> and more. Check the flags your scripts use, as some options and behaviors differ.</td></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/gnu.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>GNU findutils</strong><br><a href="https://git.savannah.gnu.org/git/findutils.git">Savannah / findutils</a></td>
    <td width="420" align="center"><img src="assets/icons/uutils.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>uutils findutils</strong><br><a href="https://github.com/uutils/findutils">uutils/findutils</a></td>
  </tr>
  <tr><td colspan="2">Covers <code>find</code>, <code>xargs</code>, <code>locate</code> and <code>updatedb</code>. The project publishes results from the GNU test suite.</td></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/gnu.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>GNU diffutils</strong><br><a href="https://git.savannah.gnu.org/git/diffutils.git">Savannah / diffutils</a></td>
    <td width="420" align="center"><img src="assets/icons/uutils.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>uutils diffutils</strong><br><a href="https://github.com/uutils/diffutils">uutils/diffutils</a></td>
  </tr>
  <tr><td colspan="2">Targets <code>diff</code>, <code>cmp</code>, <code>diff3</code> and <code>sdiff</code> compatibility. The <code>diff -u</code> example shows the patch format.</td></tr>
  <tr>
    <td width="420" align="center"><strong>procps</strong><br><a href="https://gitlab.com/procps-ng/procps">procps-ng/procps</a></td>
    <td width="420" align="center"><img src="assets/icons/uutils.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>uutils procps</strong><br><a href="https://github.com/uutils/procps">uutils/procps</a></td>
  </tr>
  <tr><td colspan="2">Reads Linux <code>/proc</code> data for tools such as <code>ps</code>, <code>free</code> and <code>pgrep</code>. The project tracks each command separately.</td></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/sudo.png" width="30" alt="" align="absmiddle">&nbsp; <strong>sudo</strong><br><a href="https://github.com/sudo-project/sudo">sudo-project/sudo</a></td>
    <td width="420" align="center"><strong>sudo-rs</strong><br><a href="https://github.com/trifectatechfoundation/sudo-rs">trifectatech&#8203;foundation/sudo-rs</a></td>
  </tr>
  <tr><td colspan="2">Covers <code>sudo</code> and <code>su</code>. Check the <a href="https://github.com/trifectatechfoundation/sudo-rs#differences-from-original-sudo">configuration differences</a> before switching.</td></tr>
</table>

<a name="media"></a>

## Media and games

<table>
  <tr><th width="420">Original software</th><th width="420">Rust project</th></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/flash.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>Adobe Flash Player</strong></td>
    <td width="420" align="center"><img src="assets/icons/ruffle.png" width="30" alt="" align="absmiddle">&nbsp; <strong>Ruffle</strong><br><a href="https://github.com/ruffle-rs/ruffle">ruffle-rs/ruffle</a></td>
  </tr>
  <tr><td colspan="2">Emulates Flash Player on desktop and web. ActionScript support is incomplete. Try a SWF file in the <a href="https://ruffle.rs/demo/">web demo</a>.</td></tr>
  <tr>
    <td width="420" align="center"><strong>Cave Story</strong></td>
    <td width="420" align="center"><img src="assets/icons/doukutsu.png" width="30" alt="" align="absmiddle">&nbsp; <strong>doukutsu-rs</strong><br><a href="https://github.com/doukutsu-rs/doukutsu-rs">doukutsu-rs/doukutsu-rs</a></td>
  </tr>
  <tr><td colspan="2">An engine for Cave Story. You need compatible game data files, which the repository does not include.</td></tr>
  <tr>
    <td width="420" align="center"><strong>OptiPNG</strong></td>
    <td width="420" align="center"><strong>Oxipng</strong><br><a href="https://github.com/oxipng/oxipng">oxipng/oxipng</a></td>
  </tr>
  <tr><td colspan="2">Optimizes PNG and APNG files using multiple threads. Some options differ from OptiPNG. See the <a href="https://github.com/oxipng/oxipng#history">project history</a>.</td></tr>
</table>

<a name="graphics"></a>

## Graphics and typography

<table>
  <tr><th width="420">Original software</th><th width="420">Rust project</th></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/harfbuzz.png" width="30" alt="" align="absmiddle">&nbsp; <strong>HarfBuzz</strong><br><a href="https://github.com/harfbuzz/harfbuzz">harfbuzz/harfbuzz</a></td>
    <td width="420" align="center"><img src="assets/icons/harfrust.png" width="30" alt="" align="absmiddle">&nbsp; <strong>HarfRust</strong><br><a href="https://github.com/harfbuzz/harfrust">harfbuzz/harfrust</a></td>
  </tr>
  <tr><td colspan="2">Shapes text into positioned glyphs. Callers handle scaling, and some font library integrations <a href="https://github.com/harfbuzz/harfrust#major-changes">differ</a>.</td></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/skia.png" width="50" alt="" align="absmiddle">&nbsp; <strong>Skia</strong><br><a href="https://skia.googlesource.com/skia/">Google / skia</a></td>
    <td width="420" align="center"><strong>tiny-skia</strong><br><a href="https://github.com/linebender/tiny-skia">linebender/tiny-skia</a></td>
  </tr>
  <tr><td colspan="2">Ports a subset of CPU drawing operations, including path fills, strokes and clipping. Text rendering needs another library.</td></tr>
</table>

<a name="libraries"></a>

## Compression and math

<table>
  <tr><th width="420">Original software</th><th width="420">Rust project</th></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/zlib.png" width="50" alt="" align="absmiddle">&nbsp; <strong>zlib</strong><br><a href="https://github.com/madler/zlib">madler/zlib</a></td>
    <td width="420" align="center"><strong>zlib-rs</strong><br><a href="https://github.com/trifectatechfoundation/zlib-rs">trifectatech&#8203;foundation/zlib-rs</a></td>
  </tr>
  <tr><td colspan="2">Use <code>zlib-rs</code> for compression in Rust or <code>libz-rs-sys</code> for a zlib-compatible C API.</td></tr>
  <tr>
    <td width="420" align="center"><strong>libbzip2</strong><br><a href="https://sourceware.org/git/?p=bzip2.git;a=summary">Sourceware / bzip2</a></td>
    <td width="420" align="center"><strong>libbzip2-rs</strong><br><a href="https://github.com/trifectatechfoundation/libbzip2-rs">trifectatech&#8203;foundation/libbzip2-rs</a></td>
  </tr>
  <tr><td colspan="2">Provides a libbzip2-compatible C API. Rust programs can also use this backend through the <code>bzip2</code> crate.</td></tr>
  <tr>
    <td width="420" align="center"><strong>miniz</strong><br><a href="https://github.com/richgel999/miniz">richgel999/miniz</a></td>
    <td width="420" align="center"><strong>miniz_oxide</strong><br><a href="https://github.com/Frommi/miniz_oxide">Frommi/miniz_oxide</a></td>
  </tr>
  <tr><td colspan="2">The <a href="https://github.com/Frommi/miniz_oxide/blob/master/miniz_oxide/src/lib.rs">Rust core</a> handles DEFLATE and zlib streams. The experimental C API has different data layouts.</td></tr>
  <tr>
    <td width="420" align="center"><strong>musl · libm</strong><br><a href="https://github.com/ifduyue/musl/tree/master/src/math">ifduyue/musl (unofficial mirror)</a></td>
    <td width="420" align="center"><strong>libm</strong><br><a href="https://github.com/rust-lang/compiler-builtins/tree/main/libm">rust-lang/compiler-builtins</a></td>
  </tr>
  <tr><td colspan="2">Ports floating-point math functions from musl. Development moved from the <a href="https://github.com/rust-lang/libm">original repository</a> to <code>compiler-builtins</code>.</td></tr>
</table>

<a name="migrations"></a>

## Upstream migrations

These projects adopted Rust in place. Each repository covers both versions.

<table>
  <tr><th width="420">Project and repository</th><th width="420">Language change</th></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/fish.png" width="30" alt="" align="absmiddle">&nbsp; <strong>fish</strong><br><a href="https://github.com/fish-shell/fish-shell">fish-shell/fish-shell</a></td>
    <td width="420" align="center">C++ → Rust</td>
  </tr>
  <tr><td colspan="2">The shell core switched to Rust in <a href="https://github.com/fish-shell/fish-shell/releases/tag/4.0.0">4.0.0</a>. Building from source needs a new toolchain. Everyday usage changed little.</td></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/codex.png" width="30" alt="" align="absmiddle">&nbsp; <strong>Codex CLI</strong><br><a href="https://github.com/openai/codex">openai/codex</a></td>
    <td width="420" align="center">TypeScript → Rust</td>
  </tr>
  <tr><td colspan="2">The CLI now ships as a native executable. See the <a href="https://github.com/openai/codex/discussions/1174">migration rationale</a> and <a href="https://github.com/openai/codex/blob/rust-v0.20.0/codex-rs/README.md">early differences</a>.</td></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/turbo.png" width="30" alt="" align="absmiddle">&nbsp; <strong>Turborepo</strong><br><a href="https://github.com/vercel/turborepo">vercel/turborepo</a></td>
    <td width="420" align="center">Go → Rust</td>
  </tr>
  <tr><td colspan="2">Separating the CLI entry point from execution let the team build Rust code independently. See the <a href="https://github.com/vercel/turborepo/blob/main/crates/turborepo/README.md">architecture notes</a>.</td></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/librsvg.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>librsvg</strong><br><a href="https://github.com/GNOME/librsvg">GNOME/librsvg</a></td>
    <td width="420" align="center">C → Rust</td>
  </tr>
  <tr><td colspan="2">GNOME ported its SVG renderer between 2016 and 2020 while retaining the C API. <a href="https://github.com/GNOME/librsvg#presentations-on-librsvg">Migration talks</a></td></tr>
</table>

## About the catalog

Entries are paired by use case. They include compatible implementations, partial ports and tools for similar tasks. A pairing implies neither affiliation nor drop-in compatibility. Unverified icons and repository links are left blank.

Compatibility notes summarize upstream documentation. RustHub has not independently tested each entry. [Add a project or suggest a correction](CONTRIBUTING.md#english).

Original catalog content is available under [CC0 1.0](LICENSE). [Third-party marks](assets/CREDITS.md) belong to their respective owners.
