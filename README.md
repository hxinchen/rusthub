<p align="center">
  <img src="assets/rusthub.png" width="112" height="112" alt="RustHub">
</p>

<h1 align="center">RustHub</h1>

<p align="center">从熟悉的软件出发，发现 Rust 开源项目。</p>

<p align="center"><b>简体中文</b> &nbsp;·&nbsp; <a href="README.en.md">English</a> &nbsp; · &nbsp; <a href="https://github.com/hxinchen/rusthub/issues/new?template=recommend.yml">推荐项目</a> &nbsp;·&nbsp; <a href="https://github.com/hxinchen/rusthub/discussions">参与讨论</a></p>

<p align="center"><a href="#dev-tools">开发与数据工具</a> &nbsp;·&nbsp; <a href="#system">系统命令</a> &nbsp;·&nbsp; <a href="#media">多媒体与游戏</a> &nbsp;·&nbsp; <a href="#graphics">图形与排版</a> &nbsp;·&nbsp; <a href="#libraries">压缩与数学库</a> &nbsp;·&nbsp; <a href="#migrations">原项目迁移</a></p>

<a name="dev-tools"></a>

## 开发与数据工具

<table>
  <tr><th width="420">原产品</th><th width="420">Rust 项目</th></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/git.png" width="30" alt="" align="absmiddle">&nbsp; <strong>Git</strong><br><a href="https://github.com/git/git">git/git</a></td>
    <td width="420" align="center"><img src="assets/icons/gitoxide.png" width="30" alt="" align="absmiddle">&nbsp; <strong>gitoxide</strong><br><a href="https://github.com/GitoxideLabs/gitoxide">GitoxideLabs/gitoxide</a></td>
  </tr>
  <tr><td colspan="2">用 <code>gix</code> 库读写 Git 仓库。<code>gix</code> 和 <code>ein</code> 的命令行接口可能变化，脚本应避免依赖它们。</td></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/sqlite.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>SQLite</strong><br><a href="https://github.com/sqlite/sqlite">sqlite/sqlite</a></td>
    <td width="420" align="center"><img src="assets/icons/turso.png" width="30" alt="" align="absmiddle">&nbsp; <strong>Turso Database</strong><br><a href="https://github.com/tursodatabase/turso">tursodatabase/turso</a></td>
  </tr>
  <tr><td colspan="2">兼容范围包括 SQL、文件格式和 C 接口。两者把无效 UTF-8 字节转成文本时结果不同，详见<a href="https://github.com/tursodatabase/turso/blob/main/COMPAT.md#limitations">兼容性清单</a>。</td></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/jq.png" width="30" alt="" align="absmiddle">&nbsp; <strong>jq</strong><br><a href="https://github.com/jqlang/jq">jqlang/jq</a></td>
    <td width="420" align="center"><img src="assets/icons/jaq.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>jaq</strong><br><a href="https://github.com/01mf02/jaq">01mf02/jaq</a></td>
  </tr>
  <tr><td colspan="2">在命令行或 Rust 程序里运行 jq 查询。除 JSON 外，还支持 YAML 和 TOML 等格式。</td></tr>
</table>

<a name="system"></a>

## 系统命令

<table>
  <tr><th width="420">原产品</th><th width="420">Rust 项目</th></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/gnu.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>GNU coreutils</strong><br><a href="https://github.com/coreutils/coreutils">coreutils/coreutils</a></td>
    <td width="420" align="center"><img src="assets/icons/uutils.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>uutils coreutils</strong><br><a href="https://github.com/uutils/coreutils">uutils/coreutils</a></td>
  </tr>
  <tr><td colspan="2">跨平台实现 <code>ls</code>、<code>cp</code>、<code>mv</code> 等命令。部分选项与行为有差异，迁移脚本前请核对参数。</td></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/gnu.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>GNU findutils</strong><br><a href="https://git.savannah.gnu.org/git/findutils.git">Savannah / findutils</a></td>
    <td width="420" align="center"><img src="assets/icons/uutils.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>uutils findutils</strong><br><a href="https://github.com/uutils/findutils">uutils/findutils</a></td>
  </tr>
  <tr><td colspan="2">提供 <code>find</code>、<code>xargs</code>、<code>locate</code> 和 <code>updatedb</code>。项目公开了 GNU 测试集的运行结果。</td></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/gnu.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>GNU diffutils</strong><br><a href="https://git.savannah.gnu.org/git/diffutils.git">Savannah / diffutils</a></td>
    <td width="420" align="center"><img src="assets/icons/uutils.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>uutils diffutils</strong><br><a href="https://github.com/uutils/diffutils">uutils/diffutils</a></td>
  </tr>
  <tr><td colspan="2">以兼容 <code>diff</code>、<code>cmp</code>、<code>diff3</code>、<code>sdiff</code> 为目标。仓库的 <code>diff -u</code> 示例展示了补丁格式。</td></tr>
  <tr>
    <td width="420" align="center"><strong>procps</strong><br><a href="https://gitlab.com/procps-ng/procps">procps-ng/procps</a></td>
    <td width="420" align="center"><img src="assets/icons/uutils.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>uutils procps</strong><br><a href="https://github.com/uutils/procps">uutils/procps</a></td>
  </tr>
  <tr><td colspan="2">通过 Linux 的 <code>/proc</code> 提供 <code>ps</code>、<code>free</code>、<code>pgrep</code> 等功能。各命令的进度见项目清单。</td></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/sudo.png" width="30" alt="" align="absmiddle">&nbsp; <strong>sudo</strong><br><a href="https://github.com/sudo-project/sudo">sudo-project/sudo</a></td>
    <td width="420" align="center"><strong>sudo-rs</strong><br><a href="https://github.com/trifectatechfoundation/sudo-rs">trifectatech&#8203;foundation/sudo-rs</a></td>
  </tr>
  <tr><td colspan="2">涵盖 <code>sudo</code> 和 <code>su</code>。部分配置项的行为有变化，迁移前请核对<a href="https://github.com/trifectatechfoundation/sudo-rs#differences-from-original-sudo">与原版的差异</a>。</td></tr>
</table>

<a name="media"></a>

## 多媒体与游戏

<table>
  <tr><th width="420">原产品</th><th width="420">Rust 项目</th></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/flash.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>Adobe Flash Player</strong></td>
    <td width="420" align="center"><img src="assets/icons/ruffle.png" width="30" alt="" align="absmiddle">&nbsp; <strong>Ruffle</strong><br><a href="https://github.com/ruffle-rs/ruffle">ruffle-rs/ruffle</a></td>
  </tr>
  <tr><td colspan="2">在桌面和浏览器里模拟 Flash 播放器。ActionScript 支持尚不完整，可用<a href="https://ruffle.rs/demo/">在线演示</a>试播 SWF 文件。</td></tr>
  <tr>
    <td width="420" align="center"><strong>洞窟物语</strong></td>
    <td width="420" align="center"><img src="assets/icons/doukutsu.png" width="30" alt="" align="absmiddle">&nbsp; <strong>doukutsu-rs</strong><br><a href="https://github.com/doukutsu-rs/doukutsu-rs">doukutsu-rs/doukutsu-rs</a></td>
  </tr>
  <tr><td colspan="2">提供兼容《洞窟物语》的游戏引擎。运行时需自备对应版本的游戏数据，仓库不含原作素材。</td></tr>
  <tr>
    <td width="420" align="center"><strong>OptiPNG</strong></td>
    <td width="420" align="center"><strong>Oxipng</strong><br><a href="https://github.com/oxipng/oxipng">oxipng/oxipng</a></td>
  </tr>
  <tr><td colspan="2">支持多线程无损压缩 PNG 和 APNG。命令行参数已与 OptiPNG 有所不同。详见<a href="https://github.com/oxipng/oxipng#history">项目历史</a>。</td></tr>
</table>

<a name="graphics"></a>

## 图形与排版

<table>
  <tr><th width="420">原产品</th><th width="420">Rust 项目</th></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/harfbuzz.png" width="30" alt="" align="absmiddle">&nbsp; <strong>HarfBuzz</strong><br><a href="https://github.com/harfbuzz/harfbuzz">harfbuzz/harfbuzz</a></td>
    <td width="420" align="center"><img src="assets/icons/harfrust.png" width="30" alt="" align="absmiddle">&nbsp; <strong>HarfRust</strong><br><a href="https://github.com/harfbuzz/harfrust">harfbuzz/harfrust</a></td>
  </tr>
  <tr><td colspan="2">把字符转换为排好位置的字形。调用方需要自行缩放结果，部分字体库的集成方式也有<a href="https://github.com/harfbuzz/harfrust#major-changes">变化</a>。</td></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/skia.png" width="50" alt="" align="absmiddle">&nbsp; <strong>Skia</strong><br><a href="https://skia.googlesource.com/skia/">Google / skia</a></td>
    <td width="420" align="center"><strong>tiny-skia</strong><br><a href="https://github.com/linebender/tiny-skia">linebender/tiny-skia</a></td>
  </tr>
  <tr><td colspan="2">移植部分 CPU 二维绘图功能，支持路径填充、描边和裁剪。文字渲染需搭配其他库。</td></tr>
</table>

<a name="libraries"></a>

## 压缩与数学库

<table>
  <tr><th width="420">原产品</th><th width="420">Rust 项目</th></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/zlib.png" width="50" alt="" align="absmiddle">&nbsp; <strong>zlib</strong><br><a href="https://github.com/madler/zlib">madler/zlib</a></td>
    <td width="420" align="center"><strong>zlib-rs</strong><br><a href="https://github.com/trifectatechfoundation/zlib-rs">trifectatech&#8203;foundation/zlib-rs</a></td>
  </tr>
  <tr><td colspan="2">Rust 程序可用 <code>zlib-rs</code> 压缩和解压。需要兼容 zlib 的 C 接口时可用 <code>libz-rs-sys</code>。</td></tr>
  <tr>
    <td width="420" align="center"><strong>libbzip2</strong><br><a href="https://sourceware.org/git/?p=bzip2.git;a=summary">Sourceware / bzip2</a></td>
    <td width="420" align="center"><strong>libbzip2-rs</strong><br><a href="https://github.com/trifectatechfoundation/libbzip2-rs">trifectatech&#8203;foundation/libbzip2-rs</a></td>
  </tr>
  <tr><td colspan="2">提供兼容 libbzip2 的 C 接口。Rust 程序也可通过 <code>bzip2</code> 库使用该后端。</td></tr>
  <tr>
    <td width="420" align="center"><strong>miniz</strong><br><a href="https://github.com/richgel999/miniz">richgel999/miniz</a></td>
    <td width="420" align="center"><strong>miniz_oxide</strong><br><a href="https://github.com/Frommi/miniz_oxide">Frommi/miniz_oxide</a></td>
  </tr>
  <tr><td colspan="2"><a href="https://github.com/Frommi/miniz_oxide/blob/master/miniz_oxide/src/lib.rs">Rust 核心</a>负责 DEFLATE 和 zlib 编解码。实验性 C 接口的数据结构布局与原版有差异。</td></tr>
  <tr>
    <td width="420" align="center"><strong>musl · libm</strong><br><a href="https://github.com/ifduyue/musl/tree/master/src/math">ifduyue/musl（非官方镜像）</a></td>
    <td width="420" align="center"><strong>libm</strong><br><a href="https://github.com/rust-lang/compiler-builtins/tree/main/libm">rust-lang/compiler-builtins</a></td>
  </tr>
  <tr><td colspan="2">仅移植 musl 的浮点数学函数。开发工作已从<a href="https://github.com/rust-lang/libm">原仓库</a>转到 <code>compiler-builtins</code>。</td></tr>
</table>

<a name="migrations"></a>

## 原项目迁移

以下项目在原仓库内采用了 Rust，新旧版本共用同一项目地址。

<table>
  <tr><th width="420">项目与仓库</th><th width="420">语言变化</th></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/fish.png" width="30" alt="" align="absmiddle">&nbsp; <strong>fish</strong><br><a href="https://github.com/fish-shell/fish-shell">fish-shell/fish-shell</a></td>
    <td width="420" align="center">C++ → Rust</td>
  </tr>
  <tr><td colspan="2">从 <a href="https://github.com/fish-shell/fish-shell/releases/tag/4.0.0">4.0.0</a> 起，Shell 核心改用 Rust。自行编译需更新工具链，日常命令用法基本不变。</td></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/codex.png" width="30" alt="" align="absmiddle">&nbsp; <strong>Codex CLI</strong><br><a href="https://github.com/openai/codex">openai/codex</a></td>
    <td width="420" align="center">TypeScript → Rust</td>
  </tr>
  <tr><td colspan="2">终端编程助手改用原生可执行文件。可查看<a href="https://github.com/openai/codex/discussions/1174">迁移原因</a>和<a href="https://github.com/openai/codex/blob/rust-v0.20.0/codex-rs/README.md">早期版本差异</a>。</td></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/turbo.png" width="30" alt="" align="absmiddle">&nbsp; <strong>Turborepo</strong><br><a href="https://github.com/vercel/turborepo">vercel/turborepo</a></td>
    <td width="420" align="center">Go → Rust</td>
  </tr>
  <tr><td colspan="2">团队分离了命令行入口与执行逻辑，迁移时可单独编译 Rust 部分。详见<a href="https://github.com/vercel/turborepo/blob/main/crates/turborepo/README.md">架构说明</a>。</td></tr>
  <tr>
    <td width="420" align="center"><img src="assets/icons/librsvg.svg" width="30" alt="" align="absmiddle">&nbsp; <strong>librsvg</strong><br><a href="https://github.com/GNOME/librsvg">GNOME/librsvg</a></td>
    <td width="420" align="center">C → Rust</td>
  </tr>
  <tr><td colspan="2">GNOME 在 2016 至 2020 年间逐步迁移 SVG 渲染库，保留了 C 接口。<a href="https://github.com/GNOME/librsvg#presentations-on-librsvg">迁移经验</a></td></tr>
</table>

## 关于目录

这里按用途整理兼容实现、局部移植和同类工具。并列展示不代表双方有官方关联，也不保证可以直接替换。未核实的图标和仓库地址留空。

兼容性说明来自上游资料，RustHub 尚未逐项实测。欢迎[补充或纠正条目](CONTRIBUTING.md)。

原创目录内容采用 [CC0 1.0](LICENSE)。第三方图标归各自权利人所有，详见[图标来源](assets/CREDITS.md)。
