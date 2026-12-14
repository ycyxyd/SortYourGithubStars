# Sort Your GitHub Stars

[English](README.md) · [简体中文](README.zh.md) · **Deutsch** · [日本語](README.ja.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Français](README.fr.md) · [한국어](README.ko.md)

**Ein KI-Agent-Skill, der deine GitHub-Stars für dich sortiert.**

Hunderte Repos mit einem Stern markiert und den Überblick verloren? Von Hand zu sortieren dauert Stunden. Gib diesen Skill deinem KI-Agenten: Er lädt deine komplette Star-Liste, findet heraus, was jedes Projekt wirklich tut, ordnet alles in Kategorien und vermerkt, ob du es kommerziell nutzen darfst.

## Beispiel

![before](docs/example-before.png)

![after](docs/example-after.png)

## Was du bekommst

- Zwei Hauptgruppen, **KI-bezogen** und **nicht KI-bezogen**, jeweils in feinere Kategorien unterteilt (Videogenerierung, Sprache, Agent-Frameworks, Coding-Tools, RAG, Entwicklertools, kostenlose Ressourcen usw.), passend zu deiner Liste.
- Für jedes Repo: Zweck, Sterne, letzte Aktualisierung, Lizenz.
- Eine Einschätzung zur kommerziellen Nutzung: ✅ erlaubt, ⚠️ bedingt (Copyleft, Umsatzschwellen, kein SaaS) oder ❌ nicht erlaubt (nicht kommerziell oder ohne Lizenz).
- Hinweise auf archivierte, verwaiste oder unklare Repos sowie eine Schnellliste kostenloser Ressourcen.
- Markdown-Dateien auf deinem Rechner. Nichts wird veröffentlicht, nichts auf GitHub verändert.

## Installation

- **Claude Code**: Den Ordner `github-stars-categorizer` nach `~/.claude/skills/` (alle Projekte) oder `.claude/skills/` (ein Projekt) kopieren.
- **Claude-Apps**: Den Ordner `github-stars-categorizer` zippen und unter Einstellungen → Funktionen → Skills hochladen.
- **Andere Agents**: `github-stars-categorizer/SKILL.md` als Anweisung übergeben.

## Verwendung

Dann einfach fragen:

> Sortiere meine GitHub-Stars nach Kategorien und sag mir, welche ich kommerziell nutzen darf. Mein Benutzername ist `dein-benutzername`.

> Lizenzhinweise dienen nur der Information und sind keine Rechtsberatung.

## Lizenz

[MIT](LICENSE): frei nutzen, ändern und teilen.
