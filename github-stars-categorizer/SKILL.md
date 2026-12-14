---
name: github-stars-categorizer
description: Sort every repository a GitHub user has starred into AI-related and not-AI-related groups with finer categories, and note what each project does, its license and whether it can be used commercially, written as Markdown. Use when someone asks to organize, categorize, clean up or license-check their GitHub stars.
---

# Sort Your GitHub Stars

Turn a GitHub user's full star list into readable Markdown so they don't have to sort it by hand. Each repository gets: what it does, its license, whether commercial use is allowed, whether it may be modified and redistributed, and any notes (paid tiers, archived, to verify).

Read-only on GitHub: never star, unstar, or change anything. The output is the user's own data, so save it locally and don't publish it anywhere unless they ask.

## 0. Ask first (only if unclear)

- Which GitHub username? (If `gh` is logged in, default to the authenticated user.)
- Output language (default: the language the user writes in).
- Where to save the files.

## 1. Fetch all stars (paginate)

Use the first route that works:

1. `gh api "user/starred?per_page=100" --paginate` for the logged-in user, or `gh api "users/<login>/starred?per_page=100&page=N"` for anyone.
2. `curl "https://api.github.com/users/<login>/starred?per_page=100&page=N"` (no token: 60 requests/hour, enough for ~6,000 stars).
3. If the shell has no access to api.github.com but a browser does, open the same URL in the browser and parse `document.body.innerText` with page JavaScript into one compact line per repo.

Rules:

- Start at page 1 and continue until a page returns `[]`. Never stop at page 1.
- Keep: `full_name`, `description`, `language`, `stargazers_count`, `pushed_at`, `license.spdx_id`, `topics`, `archived`.
- Save a compact table first (`name|stars|pushed|license|lang|archived`) so you never re-request.
- README and LICENSE text: `https://raw.githubusercontent.com/<owner>/<repo>/HEAD/<file>`.

## 2. Find out what each repo does

- Start from description and topics.
- If the description is empty, only a slogan, or doesn't match the name, read the first ~30 lines of the README.
- Don't guess from the name. If still unclear, write "to verify" and list it in the summary.
- Flag archived, long-inactive (no push in over a year), deleted-source and moved repos.

## 3. Categorize

Two top-level groups:

- **AI-related**: uses or serves AI / LLMs / ML, including tools, skills, prompts and tutorials for AI agents.
- **Not AI-related**: everything else.

Then subdivide. Pick categories that fit the actual list and merge tiny ones (fewer than ~3 repos). Starting points:

- AI: video generation / AI film / avatars; audio (TTS, speech recognition, music); image, 3D and design generation; agent frameworks and orchestration; AI coding assistants and tools; agent skills, plugins and prompts; browser automation, crawling and search for agents; RAG, knowledge bases, document parsing/OCR and memory; model inference and deployment; AI finance; AI content creation (writing, slides, social media); AI security; AI learning resources and awesome lists; AI workflow automation; other.
- Not AI: dev frameworks and tools; desktop/office/creative software; downloaders and media; security and OSINT; system, hardware and gaming tools; personal finance and market data; learning and certification material; free resource collections and side hustles.

Also build a cross-group **Free resources** quick list (awesome lists, free APIs/models/hosting/domains, free courses).

## 4. License and commercial use

If `spdx_id` is `NOASSERTION`, `OTHER` or missing, read the LICENSE file (try `LICENSE`, `LICENSE.md`, `LICENSE.txt`, `LICENCE`, `COPYING`) and look for: commercial, revenue, users, MAU, hosted, SaaS, logo, non-commercial, change date.

| License | Commercial use | Modify / redistribute | Notes |
|---|---|---|---|
| MIT / Apache-2.0 / BSD / ISC | ✅ | ✅ even closed-source | Keep notices; Apache adds a patent grant |
| Unlicense / CC0 | ✅ | ✅ | Public domain |
| MPL-2.0 | ✅ | ⚠️ changed files stay open | File-level copyleft |
| GPL-3.0 | ✅ | ⚠️ distributed work stays GPL | Strong copyleft |
| AGPL-3.0 | ✅ | ⚠️ network services must publish source too | Watch out for SaaS |
| CC BY-NC / PolyForm Noncommercial | ❌ | non-commercial only | |
| OpenRAIL / CreativeML | ✅ with use restrictions | restrictions must be passed on | Common for models |
| BSL / Sustainable Use / vendor community licenses | ⚠️ conditional | ⚠️ | Revenue/MAU/headcount thresholds; often no reselling or hosting |
| No license | ❌ by default | ❌ | All rights reserved |

- Code, model weights, docs and data may each have different licenses.
- Mention paid hosted or enterprise tiers when you can tell.
- Mark anything uncertain as "to verify". Say clearly that this is not legal advice.

## 5. Output

Write Markdown, in the user's language:

- `README.md`: totals, the category tree with counts and top examples, license statistics, a short legend explaining the license marks, the free-resources list, and repos to double-check.
- `STARS.md`: the full catalog in one file. Table of contents, then one section per subcategory, sorted by stars. Entry format:

  ```
  - **[owner/repo](https://github.com/owner/repo)** ⭐ 12.3k · Language · updated YYYY-MM
    - What it does: one concrete sentence
    - License: X | Commercial use: ✅/⚠️/❌ | Modify / redistribute: ...
    - Notes: custom terms, paid tiers, archived, to verify
  ```

Tip: keep the data as a text table (`name|stars|pushed|license|lang|category|summary|note`) and generate the Markdown with a small script, so a later refresh is just a re-run.

## 6. Finish

- Check the entry count equals the number of stars fetched, with no duplicates.
- Report: total, count per group and category, the file list, and repos that couldn't be read or classified.
