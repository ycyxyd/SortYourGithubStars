# Sort Your GitHub Stars

[English](README.md) · [简体中文](README.zh.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [Italiano](README.it.md) · **Español** · [Français](README.fr.md) · [한국어](README.ko.md)

**Una skill para agentes de IA que ordina tus estrellas de GitHub por ti.**

¿Has marcado con estrella cientos de repositorios y ya no recuerdas para qué sirven? Ordenarlos a mano lleva horas. Dale esta skill a tu agente de IA: descarga toda tu lista de estrellas, averigua qué hace realmente cada proyecto, los clasifica por categorías e indica si puedes usarlos comercialmente.

## Ejemplo

![before](docs/example-before.png)

![after](docs/example-after.png)

## Qué obtienes

- Dos grupos principales, **relacionados con la IA** y **no relacionados con la IA**, cada uno dividido en categorías más finas (generación de vídeo, voz, frameworks de agentes, herramientas de programación, RAG, herramientas de desarrollo, recursos gratuitos y más) adaptadas a tu lista.
- Para cada repositorio: qué hace, estrellas, última actualización, licencia.
- Un veredicto de uso comercial: ✅ permitido, ⚠️ condicionado (copyleft, umbrales de ingresos, sin SaaS) o ❌ no permitido (no comercial o sin licencia).
- Avisos de repositorios archivados, abandonados o poco claros, y una lista rápida de recursos gratuitos.
- Archivos Markdown guardados en tu ordenador. No se publica nada y no se cambia nada en GitHub.

## Instalación

- **Claude Code**: copia la carpeta `github-stars-categorizer` en `~/.claude/skills/` (todos los proyectos) o `.claude/skills/` (un proyecto).
- **Apps de Claude**: comprime la carpeta `github-stars-categorizer` en un zip y súbela en Ajustes → Funciones → Skills.
- **Otros agentes**: dale `github-stars-categorizer/SKILL.md` como instrucciones.

## Uso

Después solo pide:

> Ordena mis estrellas de GitHub por categoría y dime cuáles puedo usar comercialmente. Mi usuario es `tu-usuario`.

> Las notas sobre licencias son solo informativas y no constituyen asesoramiento legal.

## Licencia

[MIT](LICENSE): úsala, modifícala y compártela libremente.
