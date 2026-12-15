# RustHub · 用 Rust 重写的软件

**简体中文** · [English](README.en.md)

**你熟悉的软件，有 Rust 版吗？** 从原软件名出发，找到对应的开源项目，看看谁在重写、改了哪部分、迁移时要注意什么。

[原项目迁移](#migrations) · [开发与数据工具](#dev-tools) · [系统命令](#system) · [多媒体与游戏](#media) · [图形与排版](#graphics) · [压缩与数学库](#libraries) · [推荐项目](CONTRIBUTING.md)

> 想找 `find` 的 Rust 版？[uutils findutils](https://github.com/uutils/findutils) 以兼容 GNU `find` 为目标。[fd](https://github.com/sharkdp/fd) 也能找文件，但它有自己的参数和默认行为。RustHub 收录前者，方便你沿着原软件找到对应实现。

<a name="migrations"></a>

## 原项目迁移

这些项目沿用原来的名字。如果你已经在使用它们，可能早就用上了 Rust。

| 项目 | 迁移路径 | 重写了什么 |
| --- | --- | --- |
| [fish](https://github.com/fish-shell/fish-shell) | C++ → Rust | 从 [4.0.0](https://github.com/fish-shell/fish-shell/releases/tag/4.0.0) 起，交互式 Shell 的核心改用 Rust。自行编译时需要新的工具链，日常命令用法基本不受这次迁移影响。 |
| [Codex CLI](https://github.com/openai/codex) | TypeScript → Rust | 团队将终端里的编程助手重写为原生可执行程序。[迁移说明](https://github.com/openai/codex/discussions/1174) 记录了选型原因，[早期版本](https://github.com/openai/codex/blob/rust-v0.20.0/codex-rs/README.md) 记录了两版差异。 |
| [Turborepo](https://github.com/vercel/turborepo) | Go → Rust | 构建工具的命令行入口与执行逻辑分开，迁移期间可以单独编译 Rust 部分。[架构说明](https://github.com/vercel/turborepo/blob/main/crates/turborepo/README.md) 解释了这个设计的来历。 |
| [librsvg](https://github.com/GNOME/librsvg) | C → Rust | GNOME 在 2016 至 2020 年间逐步移植 SVG 渲染库，保留了供 C 程序调用的接口。项目整理了[迁移经验](https://github.com/GNOME/librsvg#presentations-on-librsvg)。 |

<a name="dev-tools"></a>

## 开发与数据工具

| 原软件 | Rust 项目 | 重写范围与使用差异 |
| --- | --- | --- |
| Git | [gitoxide](https://github.com/GitoxideLabs/gitoxide) | 在 Rust 程序中用 `gix` 库读写 Git 仓库。项目提醒，`gix` 和 `ein` 的命令行接口可能变化，脚本应避免依赖它们。 |
| SQLite | [Turso Database](https://github.com/tursodatabase/turso) | 重新实现嵌入式数据库，兼容范围包括 SQL、文件格式和 C 接口。例如将无效 UTF-8 字节转成文本时，两者会得到不同结果，详见[兼容性清单](https://github.com/tursodatabase/turso/blob/main/COMPAT.md#limitations)。 |
| jq | [jaq](https://github.com/01mf02/jaq) | 重新实现 jq 查询语言，可在命令行运行，也可嵌入 Rust 程序。除 JSON 外，还能处理 YAML、TOML 等格式。 |

<a name="system"></a>

## 系统命令

| 原软件 | Rust 项目 | 重写范围与使用差异 |
| --- | --- | --- |
| GNU coreutils | [uutils coreutils](https://github.com/uutils/coreutils) | 跨平台实现 `ls`、`cp`、`mv` 等基础命令。部分选项和行为仍有差异，迁移脚本时要核对实际使用的参数。 |
| GNU findutils | [uutils findutils](https://github.com/uutils/findutils) | 覆盖 `find`、`xargs`、`locate` 和 `updatedb`。项目用 GNU 的测试集对照行为，并公开测试结果。 |
| GNU diffutils | [uutils diffutils](https://github.com/uutils/diffutils) | 以兼容 `diff`、`cmp`、`diff3`、`sdiff` 为目标。可从项目的 `diff -u` 示例查看补丁输出格式。 |
| procps | [uutils procps](https://github.com/uutils/procps) | 读取 Linux 的 `/proc` 数据，逐项实现 `ps`、`free`、`pgrep` 等命令。各命令的进度见项目清单。 |
| sudo、su | [sudo-rs](https://github.com/trifectatechfoundation/sudo-rs) | 重新实现用户切换与授权命令。部分配置项的处理方式有变化，迁移前应核对[与原版的差异](https://github.com/trifectatechfoundation/sudo-rs#differences-from-original-sudo)。 |

<a name="media"></a>

## 多媒体与游戏

| 原软件 | Rust 项目 | 重写范围与使用差异 |
| --- | --- | --- |
| Adobe Flash Player | [Ruffle](https://github.com/ruffle-rs/ruffle) | 模拟 Flash 播放器，可在桌面和浏览器里运行 SWF。ActionScript 支持仍有缺口，可用[在线演示](https://ruffle.rs/demo/)试播自己的文件。 |
| 洞窟物语（Cave Story） | [doukutsu-rs](https://github.com/doukutsu-rs/doukutsu-rs) | 重新实现游戏引擎。运行时还需要对应版本的游戏数据，仓库不含原作素材。 |
| OptiPNG | [Oxipng](https://github.com/oxipng/oxipng) | 为多线程优化而重写的无损 PNG 压缩工具。后来加入 APNG 支持，命令参数也有变化。[项目历史](https://github.com/oxipng/oxipng#history) 说明了两者如何分化。 |

<a name="graphics"></a>

## 图形与排版

| 原软件 | Rust 项目 | 重写范围与使用差异 |
| --- | --- | --- |
| HarfBuzz | [HarfRust](https://github.com/harfbuzz/harfrust) | 移植文字塑形引擎，把字符转换为排好位置的字形。调用方需要自行缩放结果，部分字体库集成也有[变化](https://github.com/harfbuzz/harfrust#major-changes)。 |
| Skia | [tiny-skia](https://github.com/linebender/tiny-skia) | 只移植 CPU 二维绘图库的一部分，可填充、描边和裁剪路径。文字渲染需要另找方案。 |

<a name="libraries"></a>

## 压缩与数学库

| 原软件 | Rust 项目 | 重写范围与使用差异 |
| --- | --- | --- |
| zlib | [zlib-rs](https://github.com/trifectatechfoundation/zlib-rs) | 重新实现压缩与解压逻辑。Rust 程序可用 `zlib-rs`，需要兼容 zlib 的 C 接口时可用 `libz-rs-sys`。 |
| libbzip2 | [libbzip2-rs](https://github.com/trifectatechfoundation/libbzip2-rs) | 实现兼容 libbzip2 的 C 接口。Rust 程序也可通过 `bzip2` 库使用这个后端。 |
| miniz | [miniz_oxide](https://github.com/Frommi/miniz_oxide) | [Rust 核心](https://github.com/Frommi/miniz_oxide/blob/master/miniz_oxide/src/lib.rs) 实现 DEFLATE 和 zlib 编解码。实验性的 C 接口与原版有数据结构布局差异。 |
| musl 的数学库 | [libm](https://github.com/rust-lang/compiler-builtins/tree/main/libm) | 从 musl 移植浮点数学函数。开发工作已从[原仓库](https://github.com/rust-lang/libm)转到 `compiler-builtins`，范围限于数学库。 |

## 收录标准

每项都要能指明原软件，并从项目文档、发布说明或维护者文章中查到重写关系。原团队迁移、独立重写、模拟器和有明确边界的局部移植均可收录。仅把原库包装成 Rust 接口、功能相似或只宣布计划的项目暂不收录。

点击项目名可查看上游仓库。表中兼容性说明来自上游文档，未经 RustHub 逐项实测。欢迎[推荐项目](https://github.com/hxinchen/rusthub/issues/new?template=recommend.yml)、[纠正条目](CONTRIBUTING.md)或[分享迁移经验](https://github.com/hxinchen/rusthub/discussions)。

本目录的原创整理内容采用 [CC0 1.0](LICENSE)。各项目的代码、名称与素材权利归各自权利人所有。
