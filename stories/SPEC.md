# Stories: specification

File conventions for the stories. Repository-wide rules (languages, images, sources, tools) are in the root
[SPEC.md](../SPEC.md); how to write is in [AGENTS.md](AGENTS.md).

## 1. Layout

```
stories/
  README.md                       list of the stories in every language, with their state (English)
  AGENTS.md                       how to write and translate a story
  SPEC.md                         this file
  plans/
    network.ru.md                 the network of the stories: forms, links between heroes, shared days, rhymes
    01-not-a-line-by-hand.ru.md   the plan of one story (Russian, the language of the originals)
    ...
  ru/
    README.md                     Русский список повестей
    01-not-a-line-by-hand/
      README.md                   front matter of the story and its table of chapters
      01-subscription.md          one file per chapter
      ...
      afterword.md                the non-fiction afterword
  en/                             translations: the same folders and file names
```

## 2. Names

- A story folder is `stories/<lang>/<NN>-<slug>/`. `NN` is the story's number in the network (`01`–`14`, see
  [`plans/network.ru.md`](plans/network.ru.md) §2); it is not a number of the Campfire Dialogues and never takes
  one. `slug` is short English kebab-case, the same in every language, and never changes.
- A chapter file is `<NN>-<slug>.md`, numbered from `01` inside the story; the slug translates the chapter's title.
  The afterword is `afterword.md`.
- A plan is `plans/<NN>-<slug>.<lang>.md`; the plans are in Russian (`.ru.md`).
- Every language folder of a story holds the same files. A translation not yet made is simply absent: the story's
  `README.md` in the other language says so.

## 3. Front matter

The story's `README.md`:

```yaml
---
id: 01
slug: not-a-line-by-hand
title: "Ни строчки руками"               # title in this language
lang: ru
original_lang: ru
series: "Диалог у костра · Истории"      # "Campfire Dialogues · Stories" in en
tags: ["работа", "ИИ-разработка"]        # tags in this language
continuation: true                       # written for this repository, not by Andrey Gordienko
form: story
builds_on: [27, 30, 67]                  # articles of the Campfire Dialogues whose marks the story uses
status: original                         # original | translated | reviewed
chapters: 14
---
```

A chapter:

```yaml
---
story: not-a-line-by-hand                # the slug of the story
chapter: 1
title: "Подписка"
lang: ru
original_lang: ru
status: original
---
```

The afterword has the same fields without `chapter` (`title: "Послесловие"` / `"Afterword"`).
`status`: `original` — this file is the original text; `translated` — translated, not yet proofread by a native
speaker; `reviewed` — proofread and approved.

## 4. Body

- The story's `README.md`: the H1 with the title; an italic subtitle saying what in the story is real and what is
  invented; the comment `<!-- Написаны главы 1–N из M. План: ../../plans/NN-slug.ru.md -->` while it is being
  written; the table of chapters grouped by time ("The present", "The future"); the link to the afterword; at the end
  `[Start: 1. <title> →](./01-....md) · [All stories](../README.md)`.
- A chapter: the line `*[<story title>](./README.md) · глава N из M*` (`chapter N of M`), then `# N. <Title>`, then
  the place and date in italics (`*Стокгольм, 30 ноября 2026*`), then the opening that belongs to the story's form
  (network §3), then the text. One chapter is one day.
- Dialogue lines start with an em dash, as in the series.
- The footer of a chapter: `---`, then the navigation line
  `[← N−1. <title>](./...) · [Оглавление](./README.md) · [N+1. <title> →](./...)` (`Contents` in English).
- The last chapter and the afterword end, before the navigation, with an italic line naming the model that wrote the
  story, as in story 01: *«Написано Claude Opus 5.5 (Anthropic). Частично основано на реальных событиях; все
  персонажи и компании, в которых они работают, вымышлены; события после ноября 2026 года и все новости в лентах —
  тоже.»* (with the story's own kinds of invented documents in place of the news feeds).
- Links to the articles of the series go to the same language: `../../../dialogues/ru/27-scenario-of-events.md`.
- Images: `../../../images/<name>.svg`, the `.ru.svg` variant in Russian (root [SPEC.md](../SPEC.md) §6).

## 5. Tables of contents

- [`README.md`](README.md) (English): every story with its hero, place, state and links to each language.
- `<lang>/README.md`: the same list in that language.
- The root [`README.md`](../README.md) lists the stories and their state too.
- A story that is started or finished, or a new translation, updates all of them in the same commit.
