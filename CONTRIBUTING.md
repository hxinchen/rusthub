# 给 RustHub 补充一条记录

[English](#english)

先在 [README](README.md) 搜原软件名和 Rust 项目名。同一款软件可以有多个独立实现，同一个仓库只收录一次。

## 推荐新项目

填写[项目推荐表](https://github.com/hxinchen/rusthub/issues/new?template=recommend.yml)，或直接提交修改 README 的拉取请求（PR）。请提供以下信息。

1. 原产品名、Rust 项目名及各自的仓库地址。Rust 项目需有公开源码。原产品没有公开仓库时，请保留产品名，仓库地址留空。
2. 介绍项目功能或两者关系的资料，例如 README、发布说明或维护者文章。长文请指到相关章节。
3. 说明它们能解决什么共同问题，写清一处值得注意的使用差异。功能相似时按用途介绍。只有上游明确说明时，才称为移植或重写。请把兼容目标与已验证的行为区分开。

例如，[tiny-skia](https://github.com/linebender/tiny-skia) 明确说明它只移植了 Skia 的部分 CPU 绘图功能，且不提供文字渲染。这样的边界能帮助读者判断它是否适合自己的项目。

## 直接改目录

同一项目逐步采用 Rust 的，放在「原项目迁移」，列一次仓库地址。其他项目按用途归类。复制同一分类中的一行 HTML（`<tr>…</tr>`），左侧突出 Rust 项目，列出图标、名称、Star 数、使用场景和仓库链接。右侧用正文字号列出同类软件名称，下方附仓库链接。两侧图标均按 36 像素的长边等比显示。原项目迁移则标注语言变化。各分类按仓库 Star 数从高到低排列。新增时更新项目总数，整体刷新 Star 数时再更新统计日期。

优先采用项目官网或仓库公开的标识，并在[图标来源](assets/CREDITS.md)记录出处和许可。找不到可靠图标时省略对应的图片标签，保留产品名。请勿使用个人头像代替产品图标。第三方图标与截图保留原有权利，不适用目录的 CC0 声明。

请尽量同步更新[英文版](README.en.md)。提交前用 GitHub 的 **Preview** 看一下表格，确认链接能打开、列数正确。请用自己的话概括，避免复制上游的大段文字。提交的原创整理内容将按 [CC0 1.0](LICENSE) 公开。

## 纠正已有条目

请指出具体项目、需要更正的句子和依据。涉及某个版本的行为变化时，请附版本号。仓库迁移后优先更新为新地址，旧地址可以保留作历史来源。

<a name="english"></a>

## Contributing to RustHub

Search the [catalog](README.en.md) for both names first. We welcome multiple independent implementations of the same software, with one entry per repository.

Use the [suggestion form](https://github.com/hxinchen/rusthub/issues/new?template=recommend.yml) or open a pull request. Include both names, the public Rust repository, the original repository if available, a source, and a practical difference. Describe shared use cases. Only call a project a port or rewrite if upstream documents it as such. Distinguish compatibility goals from verified behavior.

Place in-place migrations under “Migrations” and list the shared repository once. Group other projects by use case. Copy one nearby HTML row (`<tr>…</tr>`). Lead with the Rust project on the left, including its icon, name, stars, use case and repository. On the right, use regular body text for the comparable product name and put its repository link below. Size icons on both sides to 36 pixels on the longer edge, keeping their aspect ratio. For migrations, show the language change instead. Sort each category by descending repository stars. Update the project count when adding entries and change the snapshot date when refreshing all counts.

Prefer official icons, record [credits](assets/CREDITS.md), and omit missing icons and repository links. Third-party icons and screenshots are outside the CC0 dedication. Update both language editions when possible. Preview your changes and check the links. For corrections, quote the affected wording and include a source and version where relevant. Original catalog contributions are published under [CC0 1.0](LICENSE).
