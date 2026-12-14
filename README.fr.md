# Sort Your GitHub Stars

[English](README.md) · [简体中文](README.zh.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [Italiano](README.it.md) · [Español](README.es.md) · **Français** · [한국어](README.ko.md)

**Une skill pour agents IA qui trie vos étoiles GitHub à votre place.**

Vous avez étoilé des centaines de dépôts et ne savez plus à quoi ils servent ? Les trier à la main prend des heures. Confiez cette skill à votre agent IA : il récupère toute votre liste d'étoiles, comprend ce que fait réellement chaque projet, les classe par catégorie et indique si vous pouvez les utiliser commercialement.

## Exemple

![before](docs/example-before.png)

![after](docs/example-after.png)

## Ce que vous obtenez

- Deux grands groupes, **liés à l'IA** et **sans lien avec l'IA**, chacun divisé en catégories plus fines (génération vidéo, voix, frameworks d'agents, outils de code, RAG, outils de développement, ressources gratuites, etc.) adaptées à votre liste.
- Pour chaque dépôt : ce qu'il fait, nombre d'étoiles, dernière mise à jour, licence.
- Un verdict sur l'usage commercial : ✅ autorisé, ⚠️ sous conditions (copyleft, seuils de revenus, pas de SaaS) ou ❌ interdit (non commercial ou sans licence).
- Un signalement des dépôts archivés, abandonnés ou flous, et une liste rapide de ressources gratuites.
- Des fichiers Markdown enregistrés sur votre ordinateur. Rien n'est publié et rien n'est modifié sur GitHub.

## Installation

- **Claude Code** : copiez le dossier `github-stars-categorizer` dans `~/.claude/skills/` (tous les projets) ou `.claude/skills/` (un projet).
- **Applications Claude** : compressez le dossier `github-stars-categorizer` en zip et importez-le dans Paramètres → Fonctionnalités → Skills.
- **Autres agents** : donnez `github-stars-categorizer/SKILL.md` comme instructions.

## Utilisation

Ensuite, demandez simplement :

> Trie mes étoiles GitHub par catégorie et dis-moi lesquelles je peux utiliser commercialement. Mon nom d'utilisateur est `votre-nom`.

> Les informations de licence sont indicatives et ne constituent pas un avis juridique.

## Licence

[MIT](LICENSE) : utilisez-la, modifiez-la et partagez-la librement.
