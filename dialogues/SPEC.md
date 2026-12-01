# Campfire Dialogues: specification of the articles

File conventions for the evenings of the series. Repository-wide rules (languages, images, sources, tools) are in
the root [SPEC.md](../SPEC.md); how to write is in [AGENTS.md](AGENTS.md).

## 1. Layout

```
dialogues/
  README.md                 table of contents in every language, with the status of each article (English)
  AGENTS.md                 how to write and translate an evening
  SPEC.md                   this file
  glossary.md               the terms of the series, Russian and English
  en/
    README.md               English table of contents
    01-introduction.md
    ...
  ru/
    README.md               Русское оглавление
    01-introduction.md
    ...
  notes/
    continuation-notes.md   record of the written continuation articles: conclusions, facts, images, deferrals
    next-evenings.md        plan of Part VI "Just Chatter", 33–66, and of the check of the marks, 68 (not part of the series)
    next-evenings.ru.md     the same plan in Russian
```

## 2. File naming

`dialogues/<lang>/<NN>-<slug>.md`

- `NN` — two-digit sequence number in the series (`01`…`99`); it defines the reading order. The series is
  meant to be read sequentially: later articles build on conclusions of earlier ones.
  `01`–`15` are the author's originals; `16` onwards is the **continuation** written for this repository
  (16–32 are written, in five parts; 33–66 are Part VI; 67 is the essay of Part VII; the next free number is `68`,
  kept for the check of the marks).
- `slug` — short English kebab-case name, **identical in every language** (`ru/02-anthropocentrism.md`
  and `en/02-anthropocentrism.md` are the same article). Slugs never change once published.
- Numbers are never reused or renumbered. The stories ([`../stories/`](../stories/)) have their own numbering and
  never take a number of the series.
- Every language folder holds the same set of files with the same names. A missing text is a stub with
  `status: pending` (see §3), never an absent file, so links between languages never break.

## 3. Front matter

```yaml
---
id: 02                          # same as NN in the file name
slug: anthropocentrism          # same as in the file name
title: "Антропоцентризм"        # title in this language
lang: ru                        # language of this file
original_lang: ru               # language of the original
series: "Диалог у костра"       # series name in this language ("Campfire Dialogues" in en)
published: 2011-10-14           # date of first publication of the original
tags: ["антропоцентризм"]       # tags in this language
source: sql.ru/blogs/garya/1053                   # only for 01–15: the address on the closed sql.ru, plain text
archive: https://web.archive.org/web/.../1053       # only for articles 01–15
author: "Андрей Гордиенко (Garya)"                  # in the language of the file
author_url: https://proza.ru/avtor/garya
sqlru: ../../sources/garya/sqlru/02-anthropocentrism.md   # the post on sql.ru with its comments
notes: ../../sources/garya/en/02-anthropocentrism.md      # source notes, if any
status: pending                 # original | translated | reviewed | pending
---
```

A continuation article has no `source`/`archive`/`author` fields and adds instead:

```yaml
original_lang: en
continuation: true              # written for this repository, not by the original author
part: II                        # part of the continuation: I–VII
builds_on: [04, 08, 11, 22]     # articles whose conclusions it relies on
form: essay                     # optional: essay | fantasy, for an article outside the campfire form (Parts V, VII)
```

`status`: `original` — this file is the original text; `pending` — stub, the text is not here yet;
`translated` — translated, not yet proofread by a native speaker; `reviewed` — proofread and approved.
When the original changes, its translations go back to `translated` and are re-checked.

A `pending` stub contains the front matter, the H1, a two-to-three sentence abstract in that language,
a link to the archived original (for 01–15) and the marker `<!-- import:pending -->`.

## 4. Body

- `# <Title>` — the only H1, equal to `title`. No number in the heading.
- Dialogue lines start with an em dash and a space: `— Текст реплики, — сказал Андрей.` (never a hyphen:
  in Markdown `- ` starts a list). One line of dialogue per paragraph, blank line between paragraphs.
- Emphasis: `*italic*`. The key conclusion of the evening: `**bold**`. `<sup>`/`<sub>` allowed.
- Links to other articles are relative and stay inside the same language: `[антропоцентризм](02-anthropocentrism.md)`.
- Images: `![alt text in the language of the article](../../images/<name>.svg)`, the `.ru.svg` variant in Russian
  (root [SPEC.md](../SPEC.md) §6).
- External links point to the original source; if it is dead, to its Wayback Machine snapshot.
- Footer — an author line (01–15: links to the author and to his comments under the article; 16 onwards: that
  Andrey Gordienko did not write it and which model did), then the navigation line:
  `[← 01](./01-introduction.md) · [Contents](./README.md) · [03 →](./03-mind-and-intelligence.md)`
  (in Russian: `Оглавление`).

## 5. Tables of contents

- [`README.md`](README.md) (English): the table of contents with links to every language version and the status of
  each article.
- `<lang>/README.md`: the same table of contents in that language.
- Continuation articles are listed in a separate *Continuation* / *Продолжение* block and marked as such.
- Adding, renaming or changing the status of an article updates all three in the same commit. The root
  [`README.md`](../README.md) lists only the parts; it changes when a part begins or ends.

## 6. Workflow

1. **New article.** Read [AGENTS.md](AGENTS.md) and the notes of the articles it builds on. Write the original
   (default `en/`), take the next number and a slug. Create `pending` stubs for the other languages. Update all
   tables of contents and [`notes/continuation-notes.md`](notes/continuation-notes.md) (AGENTS.md §5).
2. **Translation.** Replace the stub with the translation, set `status: translated`, keep the slug, the
   structure, links and images. Use the [glossary](glossary.md).
3. **Review.** A native speaker proofreads and sets `status: reviewed`.
