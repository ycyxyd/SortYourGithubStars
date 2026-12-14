# Sort Your GitHub Stars

[English](README.md) · **简体中文** · [Deutsch](README.de.md) · [日本語](README.ja.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Français](README.fr.md) · [한국어](README.ko.md)

**一个帮你整理 GitHub Stars 的 AI Agent 技能。**

Star 了几百个仓库，自己都记不清哪个是干什么的？手动整理要花好几个小时。把这个技能交给你的 AI Agent，它会拉取你的全部 Star，弄清每个项目具体做什么，自动分类，并标注每个项目能不能商用。

## 效果示例

![before](docs/example-before.png)

![after](docs/example-after.png)

## 你会得到什么

- 两大类：**AI 相关** 和 **与 AI 无关**，每类再按你的实际收藏细分（视频生成、语音、Agent 框架、编程工具、RAG、开发工具、免费资源等）。
- 每个仓库：做什么、Star 数、最近更新时间、许可证。
- 每个仓库的商用结论：✅ 可商用、⚠️ 有条件（copyleft、收入阈值、禁止 SaaS 等）、❌ 不可商用（非商用许可或无许可证）。
- 标出已归档、停更或用途不明的仓库，另附一份免费资源速查。
- Markdown 文件保存在你自己的电脑上。不会公开任何内容，也不会改动你的 GitHub。

## 安装

- **Claude Code**：把 `github-stars-categorizer` 文件夹复制到 `~/.claude/skills/`（所有项目可用）或 `.claude/skills/`（单个项目）。
- **Claude 应用**：把 `github-stars-categorizer` 文件夹压缩成 zip，在 设置 → 功能 → 技能 里上传。
- **其他 Agent**：把 `github-stars-categorizer/SKILL.md` 作为指令交给它。

## 使用

然后直接说：

> 帮我把 GitHub Stars 按类别整理好，并告诉我哪些可以商用。我的用户名是 `你的用户名`。

> 许可证说明仅供参考，不构成法律意见。

## 许可证

[MIT](LICENSE)：可以自由使用、修改和分享。
