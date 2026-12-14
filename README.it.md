# Sort Your GitHub Stars

[English](README.md) · [简体中文](README.zh.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · **Italiano** · [Español](README.es.md) · [Français](README.fr.md) · [한국어](README.ko.md)

**Una skill per agenti IA che ordina le tue stelle di GitHub al posto tuo.**

Hai messo la stella a centinaia di repository e non ricordi più a cosa servono? Ordinarli a mano richiede ore. Dai questa skill al tuo agente IA: scarica tutta la tua lista di stelle, capisce cosa fa davvero ogni progetto, li ordina per categoria e indica se puoi usarli a fini commerciali.

## Esempio

![before](docs/example-before.png)

![after](docs/example-after.png)

## Cosa ottieni

- Due gruppi principali, **legati all'IA** e **non legati all'IA**, ciascuno suddiviso in categorie più fini (generazione video, voce, framework per agenti, strumenti di programmazione, RAG, strumenti di sviluppo, risorse gratuite e altro) scelte in base alla tua lista.
- Per ogni repository: cosa fa, numero di stelle, ultimo aggiornamento, licenza.
- Un giudizio sull'uso commerciale: ✅ consentito, ⚠️ condizionato (copyleft, soglie di ricavi, divieto di SaaS) o ❌ non consentito (non commerciale o senza licenza).
- Segnalazione di repository archiviati, abbandonati o poco chiari, più un elenco rapido di risorse gratuite.
- File Markdown salvati sul tuo computer. Nulla viene pubblicato e nulla viene modificato su GitHub.

## Installazione

- **Claude Code**: copia la cartella `github-stars-categorizer` in `~/.claude/skills/` (tutti i progetti) o `.claude/skills/` (un progetto).
- **App Claude**: comprimi la cartella `github-stars-categorizer` in zip e caricala in Impostazioni → Funzionalità → Skill.
- **Altri agenti**: fornisci `github-stars-categorizer/SKILL.md` come istruzioni.

## Uso

Poi basta chiedere:

> Ordina le mie stelle di GitHub per categoria e dimmi quali posso usare a fini commerciali. Il mio nome utente è `tuo-nome-utente`.

> Le note sulle licenze sono solo informative e non costituiscono consulenza legale.

## Licenza

[MIT](LICENSE): usala, modificala e condividila liberamente.
