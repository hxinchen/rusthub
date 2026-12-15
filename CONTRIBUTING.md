# 给 RustHub 补充一条记录

[English](#english)

先在 [README](README.md) 搜原软件名和 Rust 项目名。同一款软件可以有多个独立实现，同一个仓库只收录一次。

## 推荐新项目

填写[项目推荐表](https://github.com/hxinchen/rusthub/issues/new?template=recommend.yml)，或直接提交修改 README 的拉取请求（PR）。请提供以下信息。

1. 原软件名、Rust 项目名及公开源码链接。
2. 能证明两者关系的上游资料，例如项目 README、发布说明、维护者文章。长文请指到相关章节。
3. 一句说明重写了哪部分，另一句写清使用时最值得注意的差异。项目只声明了兼容目标时，请保留「以……为目标」的措辞。

例如，[tiny-skia](https://github.com/linebender/tiny-skia) 明确说明它只移植了 Skia 的部分 CPU 绘图功能，且不提供文字渲染。这样的边界能帮助读者判断它是否适合自己的项目。

## 直接改目录

原项目自己迁移到 Rust 的，放在「原项目迁移」。其他实现按用途归类。项目名链接到源码仓库，若仓库首页没有说明重写关系，请在最后一列补上来源。

```markdown
| 原软件 | [Rust 项目](源码链接) | 重写范围。使用差异及[依据](上游文档链接)。 |
```

请尽量同步更新[英文版](README.en.md)。提交前用 GitHub 的 **Preview** 看一下表格，确认链接能打开、列数正确。请用自己的话概括，避免复制上游的大段文字。提交的原创整理内容将按 [CC0 1.0](LICENSE) 公开。

## 纠正已有条目

请指出具体项目、需要更正的句子和依据。涉及某个版本的行为变化时，请附版本号。仓库迁移后优先更新为新地址，旧地址可以保留作历史来源。

<a name="english"></a>

## Contributing to RustHub

Search the [catalog](README.en.md) for both names first. We welcome multiple independent implementations of the same software, with one entry per repository.

Use the [suggestion form](https://github.com/hxinchen/rusthub/issues/new?template=recommend.yml) or open a pull request. Include the original name, the Rust repository, an upstream source documenting the rewrite, and a practical difference a user should know about. Distinguish compatibility goals from verified behavior.

Place upstream migrations in the first section and other projects under their main use case. Update both language editions when possible. Preview your table row and check the links. For corrections, quote the affected wording and include a source and version where relevant. Original catalog contributions are published under [CC0 1.0](LICENSE).
