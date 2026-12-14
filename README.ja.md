# Sort Your GitHub Stars

[English](README.md) · [简体中文](README.zh.md) · [Deutsch](README.de.md) · **日本語** · [Italiano](README.it.md) · [Español](README.es.md) · [Français](README.fr.md) · [한국어](README.ko.md)

**GitHub のスターを代わりに整理してくれる AI エージェント用スキル。**

数百件もスターを付けて、何が何だか分からなくなっていませんか？手作業で整理すると何時間もかかります。このスキルを AI エージェントに渡せば、スター一覧をすべて取得し、各プロジェクトが実際に何をするのかを調べ、カテゴリに分類し、商用利用できるかどうかまで記録します。

## 使用例

![before](docs/example-before.png)

![after](docs/example-after.png)

## 得られるもの

- **AI 関連** と **AI 非関連** の 2 大分類。それぞれをあなたのリストに合わせて細分類（動画生成、音声、エージェントフレームワーク、コーディングツール、RAG、開発ツール、無料リソースなど）。
- 各リポジトリについて：何をするか、スター数、最終更新、ライセンス。
- 商用利用の判定：✅ 可、⚠️ 条件付き（コピーレフト、売上閾値、SaaS 禁止など）、❌ 不可（非商用ライセンスまたはライセンスなし）。
- アーカイブ済み・放置・用途不明のリポジトリの指摘と、無料リソースの早見表。
- Markdown ファイルはあなたのパソコンに保存されます。何も公開されず、GitHub 上も一切変更しません。

## インストール

- **Claude Code**：`github-stars-categorizer` フォルダを `~/.claude/skills/`（全プロジェクト）または `.claude/skills/`（単一プロジェクト）にコピー。
- **Claude アプリ**：`github-stars-categorizer` フォルダを zip にして、設定 → 機能 → スキル からアップロード。
- **その他のエージェント**：`github-stars-categorizer/SKILL.md` を指示として渡す。

## 使い方

あとはこう頼むだけ：

> 私の GitHub スターをカテゴリ別に整理して、商用利用できるものを教えて。ユーザー名は `あなたのユーザー名` です。

> ライセンスの記載は参考情報であり、法的助言ではありません。

## ライセンス

[MIT](LICENSE)：自由に利用・改変・共有できます。
