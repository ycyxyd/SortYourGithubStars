# Sort Your GitHub Stars

**English** · [简体中文](README.zh.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Français](README.fr.md) · [한국어](README.ko.md)

**An AI agent skill that sorts your GitHub stars for you.**

Starred hundreds of repos and lost track of them? Sorting them by hand takes hours. Give this skill to your AI agent and it fetches your whole star list, works out what each project actually does, sorts everything into categories, and notes whether you can use each project commercially.

## Example

![before](docs/example-before.png)

![after](docs/example-after.png)

## What you get

- Two top-level groups, **AI-related** and **not AI-related**, each split into finer categories (video generation, voice, agent frameworks, coding tools, RAG, dev tools, free resources and more), chosen to fit your list.
- For every repo: what it does, star count, last update, license.
- A commercial-use verdict for every repo: ✅ allowed, ⚠️ conditional (copyleft, revenue thresholds, no-SaaS clauses) or ❌ not allowed (non-commercial or no license).
- A flag on archived, abandoned or unclear repos, and a quick list of free-resource repos.
- Markdown files saved on your computer. Nothing is published, and nothing on GitHub is changed.

## Install

- **Claude Code**: copy the `github-stars-categorizer` folder to `~/.claude/skills/` (all projects) or `.claude/skills/` (one project).
- **Claude apps**: zip the `github-stars-categorizer` folder and upload it under Settings → Capabilities → Skills.
- **Other agents**: give the agent `github-stars-categorizer/SKILL.md` as instructions.

## Use

Then just ask:

> Sort my GitHub stars by category and tell me which ones I can use commercially. My username is `your-username`.

> License notes are informational only and not legal advice.

## License

[MIT](LICENSE): use, change and share it freely.
