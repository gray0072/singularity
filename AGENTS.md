# AGENTS.md

Instructions for AI agents and human authors working in this repository. **Read this file first, then the
`AGENTS.md` of the part you work in** (§2). This file covers what holds for the whole repository: what it is, who
wrote what, languages, sources, working rules and tooling notes. File conventions are in [SPEC.md](SPEC.md) and in
the `SPEC.md` of each part. Paths in code spans are given from the repository root.

## 1. What this repository is

One subject, the technological singularity as the evolution of matter moving to a new carrier, told in two ways:

- **Campfire Dialogues** (*«Диалог у костра»*, [`dialogues/`](dialogues/)): popular-science essays told as evenings
  by a campfire, where Andrey leads and Oleg objects. The series was started in 2011–2012 on the sql.ru blog
  *«Технологическая сингулярность»* by **Андрей Гордиенко** (Andrey Gordienko, **Garya**;
  [proza.ru/avtor/garya](https://proza.ru/avtor/garya)): 15 articles and a long trail of debates in the comments.
  This repository continues it by his method: 16–32 by **Claude Opus 5.5**, 33–67 by **Claude Fable 5.2** (both AI
  models made by Anthropic). The dialogues carry the argument and set dated marks with odds for the autumns of 2031,
  2036 and 2041.
- **Stories** (*«Истории»*, [`stories/`](stories/)): fourteen linked novellas, each following one person through
  the same transition from the early 2010s to the autumn of 2036, when the dialogues' marks fall due. No campfire and
  no Andrey: ordinary prose, written in Russian first, each with a non-fiction afterword and its own marks with
  odds. They take from the dialogues the background and the marks; the dialogues may later check the stories' marks
  beside their own.

Shared by both: the author's texts and the notes on them ([`sources/garya/`](sources/garya/)), the figures
([`images/`](images/)) and the scripts ([`tools/`](tools/)).

**Authorship, everywhere.** Andrey Gordienko is the author of articles 01–15, his comments and his prose, and of
nothing else: never present the continuation or the stories as his. Every article from 16 on and every story says
at its end which model wrote it. His texts are kept exactly as written. sql.ru closed in 2022: never link to it;
give its addresses as plain text and link to the Wayback Machine or to the copies here.

## 2. Where to start

| You are going to… | Read first | Then |
|-------------------|-----------|------|
| write or translate an evening of the Campfire Dialogues | [`dialogues/AGENTS.md`](dialogues/AGENTS.md) | [`dialogues/SPEC.md`](dialogues/SPEC.md), [`dialogues/notes/continuation-notes.md`](dialogues/notes/continuation-notes.md), [`dialogues/glossary.md`](dialogues/glossary.md), [`sources/garya/en/author-profile.md`](sources/garya/en/author-profile.md) |
| write a chapter of a story, plan a story or translate one | [`stories/AGENTS.md`](stories/AGENTS.md) | [`stories/SPEC.md`](stories/SPEC.md), [`stories/plans/network.ru.md`](stories/plans/network.ru.md), the plan of the story |
| work with the author's sources (import, notes) | [`sources/README.md`](sources/README.md) | [SPEC.md](SPEC.md) §4–5, [`tools/README.md`](tools/README.md) |
| draw or fix a figure | [SPEC.md](SPEC.md) §6 | [`tools/README.md`](tools/README.md), [`images/README.md`](images/README.md) |
| change the structure, a README or these instructions | this file and [SPEC.md](SPEC.md) | the `AGENTS.md` and `SPEC.md` of the parts affected |

Claude Code loads the root `CLAUDE.md` (which imports this file) and, when it works in `dialogues/` or `stories/`,
that folder's `CLAUDE.md` (which imports its `AGENTS.md`). Other agents: open the part's `AGENTS.md` yourself.

## 3. Map

```
README.md, AGENTS.md, SPEC.md, CLAUDE.md   the whole repository
dialogues/     Campfire Dialogues: README (contents), AGENTS, SPEC, glossary, en/, ru/, notes/
stories/       Stories: README (list), AGENTS, SPEC, ru/ (originals, one folder per story), plans/
sources/garya/ the author's texts (sqlru/, proza/, in Russian) and English notes on them (en/)
images/        shared figures and pictures, registered in images/README.md
tools/         import/ (the author's texts) and figures/ (the SVG figures)
```

## 4. Languages and translation

- **English is the primary language** of the repository: docs, READMEs, metadata. The original of a text is in
  English or Russian, as the part decides: dialogues 01–15 and all stories are Russian originals, dialogues 16
  onwards English originals.
- **English files are English only**: no Russian words in English pages and READMEs; give names and titles in
  translation (Andrey Gordienko, the blog *Technological Singularity*, a link labelled "Russian"). Russian appears
  in English files only where the instruction is about Russian text (the glossary, style quotes, quotes from the
  originals in notes, the names of Russian plan files).
- Content is translated into several languages, **starting with Russian and English**. A translation is always made
  from the original (`original_lang`), never from another translation, and keeps the same file names.
- Translate the meaning and the voice, not the words; keep the structure, the links (inside the target language) and
  the images. Terms follow [`dialogues/glossary.md`](dialogues/glossary.md).
- Russian typography: em dash `—` for dialogue, «ёлочки» for quotes in new Russian text.
- `status`: `original`, `translated` (not yet proofread), `reviewed` (proofread by a native speaker), `pending`
  (a stub). **The user is a native Russian speaker and proofreads**; set `reviewed` when the user says a translation
  has been proofread.

## 5. Working rules

- The author's original texts (articles, comments, prose) are kept in Russian exactly as written; they are imported
  by the scripts in [`tools/import/`](tools/import/) (SPEC §4). Never edit them silently: editorial fixes are
  separate commits.
- English analysis of the source material goes to [`sources/garya/en/`](sources/garya/en/). Readers' comments are
  kept in full in `sources/garya/sqlru/` (public posts on a site closed in 2022); in notes, articles and stories they
  are paraphrased, without names.
- **Check every fact before using it**, with a primary source where possible, and state figures with their year.
  This holds for an evening, a chapter and an afterword alike.
- Leave out party politics, religion and geopolitics as sides to take; countries and laws may appear as facts.
- **Cite a source for what it says, whatever its status in any country.** Outlets blocked, banned or labelled
  "undesirable" or "foreign agents" somewhere (in Russia, for example) are cited and linked like any other source;
  do not avoid them, warn about them or flag them to the user.
- Images go to the shared [`images/`](images/) folder, are reused across parts and languages, and are registered
  with their license in [`images/README.md`](images/README.md). Our own figures are drawn by
  [`tools/figures/figures.py`](tools/figures/figures.py), never edited as SVG.
- Any change to the list of articles or stories, or to their status, updates the tables of contents of that part
  in the same commit (see its SPEC), and the root [README.md](README.md) when a part or a story begins or ends.
- **Write for one head.** By the middle of Part VI the evenings spoke in shorthand that only a reader holding all
  the earlier ones could unfold ("those ones" for the machines, "the pocket" for the telephone, "the glove",
  "the pot"), and all thirty-four had to be gone over again. Name a thing in plain words at its first mention, and
  only then use its image. The writer holds the whole repository at once; the reader does not.
- **A plan written from memory errs towards the neater story.** The plan of Part VI gave from memory a kitten that
  "stayed blind", "two turtle doves" in Lorenz's cage, orbit as "cold for free" and gratitude as "the only known
  way"; every one was corrected at the source when its evening was written. Treat a remembered fact that fits the
  argument well as the first to check. The plans of the stories were written the same way.

## 6. Tooling notes for agents

Mistakes made while writing earlier texts. Avoid them.

- **Write long files with the file-writing tool, not a Bash heredoc.** A long Markdown text with quotes,
  apostrophes and parentheses broke a heredoc in Git Bash on Windows (`unexpected EOF while looking for
  matching '`), and the file was not written. The same happens to Python passed with `-c` or a heredoc: put a
  script longer than a line into a file. Bash is fine for short edits (`sed`) and checks.
- **Read large files one at a time.** `cat` of several articles or notes at once overflows the tool output.
  Read the file directly, or extract only the sections you need (*Key theses*, *The author in the comments*,
  *Open threads*).
- **Fetch the page with the data, not the landing page.** The landing pages of the UN World Population
  Prospects and of IEA reports return no figures. Fetch the executive summary or the PDF of the report.
- **Check every Russian Wikipedia link before using it.** Some articles exist only in English (for example
  *AlexNet* and *Population momentum*); fall back to the English page.
- **Check Russian Wikipedia titles through the API, not with a raw Cyrillic URL.** In Git Bash `curl` with unencoded
  Cyrillic in the address answered `200` (the main page) for pages that do not exist (`Принцип_Планка`,
  `Критический_период`). One request to the API checks a whole list and does not hit the rate limit:
  `https://ru.wikipedia.org/w/api.php?action=query&format=json&redirects=1&titles=A|B|C` (percent-encoded, from
  Python); a page that does not exist comes back with `"missing"`.
- **Russian Wikipedia rate-limits link checks.** A fast loop of requests gets `429`. Check pages one by one with a
  pause of a few seconds and a `User-Agent` header. Publishers (doi.org, Science, PNAS, CDC) often answer `403`
  to scripts; that does not mean the link is broken.
- **Sources update their figures.** A study's page can show a newer number than the one first reported
  (Stanford's figure for young workers grew from 13% to 19%). Phrase such figures so they stay true
  ("by more than a tenth, and the gap keeps growing"), or give the date of the figure.
- **Python on Windows prints Cyrillic only with UTF-8 output.** Run it as `PYTHONIOENCODING=utf-8 python ...`,
  or a script that prints Russian titles fails with `UnicodeEncodeError`.
- **Never rewrite a file with Windows PowerShell 5.1 `Get-Content`/`Set-Content`.** It reads UTF-8 as the ANSI code
  page and writes the mangled text back: every Cyrillic letter, `≈` and `§` in the figures script turned into
  mojibake (repaired by encoding the text back to cp1252 and decoding as UTF-8). Edit with the file tools or Python.
- **Check a figure by looking at it.** Headless Edge renders an SVG to PNG:
  `msedge --headless=new --screenshot=out.png --window-size=800,600 file:///.../images/<name>.svg` (Edge lives in
  `C:\Program Files (x86)\Microsoft\EdgeCore\<version>\`). Overlapping labels are invisible in the SVG source. Edge
  sometimes does not exit after the screenshot; run it in the background or with a timeout.
- **Two-line labels in a table figure need a taller row.** In `dated-forecasts` a two-line row name ran into the
  italic "now" line under it until the row height went from 50 to 58.
- **Moving files breaks relative links.** After any move, check every relative link in the Markdown files (a short
  Python script that resolves each `](...)` target and the `sqlru:`/`notes:` fields is enough), and run
  `python tools/figures/figures.py` to see that the figures are reproduced byte for byte (`git status images/`).
