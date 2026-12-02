# Repository specification

Conventions for the whole repository. Each part has its own specification for its files:
[`dialogues/SPEC.md`](dialogues/SPEC.md) (the articles of the Campfire Dialogues) and
[`stories/SPEC.md`](stories/SPEC.md) (the stories). How to write is in [AGENTS.md](AGENTS.md) and the `AGENTS.md` of
each part.

## 1. Purpose

A multilingual collection about the technological (evolutionary) singularity, in two parts:

- **Campfire Dialogues** (*«Диалог у костра»*): popular-science essays told as evenings by a campfire. The series
  was started in 2011–2012 on the sql.ru blog *«Технологическая сингулярность»* by **Андрей Гордиенко** (Andrey
  Gordienko, nickname **Garya**): 15 numbered articles and 2 unnumbered posts. sql.ru stopped working in March 2022;
  the blog survives only in the Wayback Machine:
  <https://web.archive.org/web/20181022050755/http://www.sql.ru/blogs/garya/>. Addresses on sql.ru are kept as
  plain text, never as links (see §4). The author today: [proza.ru/avtor/garya](https://proza.ru/avtor/garya),
  [stihi.ru/avtor/garya](https://stihi.ru/avtor/garya). **The continuation (16 onwards) is not written by Andrey
  Gordienko**: 16–32 were written by **Claude Opus 5.5** and 33 onwards by **Claude Fable 5.2**, AI models made by
  Anthropic, imitating his style and method; every table of contents and the footer of every continuation article
  say so.
- **Stories** (*«Истории»*): fourteen linked novellas about the same transition, each from inside one life, from the
  early 2010s to the autumn of 2036. Written for this repository by AI models, each named at the end of its story;
  Russian originals.

The blog was public, and sql.ru has been closed since 2022. The posts and all the comments under them, the author's
and the readers', are kept here in full; the author's authorship of 01–15 is stated on every page. His views,
including those he stated only in reader comments, and his later prose are collected in
[`sources/garya/`](sources/garya/) so that new texts can follow them closely.

## 2. Languages

| Code | Role | Folders |
|------|------|---------|
| `en` | Primary language: repository docs, READMEs, metadata; original of dialogues 16 onwards | `dialogues/en/`, `stories/en/` |
| `ru` | First translation; original of dialogues 01–15 and of the stories | `dialogues/ru/`, `stories/ru/` |
| …    | Future languages (`de`, `es`, …), same layout | `<part>/<code>/` |

Rules:

- Language folders use ISO 639-1 codes and sit inside a part: `dialogues/<lang>/`, `stories/<lang>/`.
- Each text has a single **original** (`original_lang` in front matter). All other language versions are
  translations of that original, not of each other.
- A text has the same file name in every language folder. In `dialogues/` a missing text is a stub with
  `status: pending`, so links between languages never break; in `stories/` a missing translation is absent until it
  is made (see each part's SPEC).
- Repository-level files (`README.md`, `SPEC.md`, `AGENTS.md`, the `README.md`, `AGENTS.md` and `SPEC.md` of each
  part, `images/README.md`, `tools/README.md`) are in English.
- **English files are English only.** No Cyrillic in English pages, tables of contents or READMEs: names, titles and
  links are given in English translation (*Technological Singularity*, Andrey Gordienko, "Russian"). The only
  exceptions are instructions about Russian text itself: the glossary and the style quotes in `dialogues/AGENTS.md`,
  the table of original titles in §4, source notes quoting the originals, and the names of Russian files.
  Each language folder has its own `README.md`, a table of contents in that language.
- Source material by the author (original comments, prose) stays in **Russian**, exactly as written. English
  analysis and translations of source material live in `sources/garya/en/`. The plans of the stories are in Russian,
  the language of their originals.

## 3. Repository layout

```
README.md                  overview of the whole repository, both parts, who wrote what
SPEC.md                    this file
AGENTS.md                  instructions for every agent and author; index of where to start
CLAUDE.md                  imports AGENTS.md for Claude Code
dialogues/                 Campfire Dialogues (dialogues/SPEC.md §1)
  README.md                table of contents, every language
  AGENTS.md, CLAUDE.md     how to write and translate an evening
  SPEC.md                  conventions of the articles
  glossary.md              the terms of the series
  en/  ru/                 the articles, NN-slug.md, with a README.md table of contents in each
  notes/                   continuation-notes.md, next-evenings.md, next-evenings.ru.md
stories/                   Stories (stories/SPEC.md §1)
  README.md                the list of the stories, every language
  AGENTS.md, CLAUDE.md     how to write and translate a story
  SPEC.md                  conventions of the stories
  ru/                      the originals: README.md and one folder per story, NN-slug/
  plans/                   network.ru.md and one plan per story, NN-slug.ru.md
sources/
  README.md                what the source material is and how to use it
  garya/
    README.md              об авторе: ссылки, состав материалов (ru)
    sqlru/                 the sql.ru blog: each post as published, article text + comments (ru)
      01-introduction.md   same NN-slug as the article
      ...
      2012-05-17-seti-talk.md   unnumbered posts (date + slug)
      2009-09-15-apocalypse-scenario-thread.md   the forum thread the blog grew out of (surviving pages)
    proza/                 the author's later prose from proza.ru, Russian originals
    en/                    English analysis of everything above
      author-profile.md    the author: worldview, logic, voice, debating manner, life
      01-introduction.md   notes on an article + the author's comments under it
      ...
images/                    shared, language-neutral images used by any part and language
  README.md                image registry: file, used in, source, license, author
tools/
  README.md                what each script does and how to run it
  import/                  importers of the author's texts (§4)
    import_sqlru.py        blog: articles → dialogues/ru/, posts with comments → sources/garya/sqlru/, charts → images/
    import_forum.py        forum: the surviving pages of the sql.ru thread → sources/garya/sqlru/
    import_proza.py        prose: proza.ru → sources/garya/proza/
  figures/                 our own figures (§6)
    figures.py             draws the diagrams and charts → images/<name>.svg and <name>.ru.svg
    yard_sale.py           plays the game of matches of article 49 (fixed seed); its output is the data of two figures
```

## 4. Import of the originals

The originals are imported by scripts (standard library only). The blog and the forum were public, and sql.ru has
been closed since 2022, so the posts and all the comments are kept in full; the author's own texts stay his.

- `python tools/import/import_sqlru.py` imports the blog from pinned Wayback Machine snapshots:
  1. decodes `windows-1251`, takes the title, date, tags and the article body (no site chrome);
  2. converts HTML to Markdown: `<br>` → paragraphs, `<b>`/`<font>` → `**bold**`, `<i>`/`<u>` → `*italic*`,
     `<sup>`/`<sub>` kept, Wayback prefixes stripped; links to other posts of the blog become relative links;
  3. replaces images per its `IMAGES` table with shared files from `images/`, otherwise a `TODO` comment, and
     downloads the author's own charts that survive in the archive into `images/`;
  4. normalises dialogue typography only (`- ` → `— `, ` - ` → ` — `). The wording is kept as is; editorial
     fixes go in separate commits;
  5. fills the `dialogues/ru/NN-slug.md` stubs (`status: original`, author line, navigation);
  6. writes `sources/garya/sqlru/<name>.md` for every post — the blog page as published: the post text, then
     all the comments under it in full, the author's marked as his. `--skip-articles` rebuilds these pages without
     touching `dialogues/ru/`;
  7. since sql.ru is closed, rewrites every link to it: links to posts of the blog become relative links to the
     copies in this repository, pages that the Wayback Machine kept (its `ARCHIVED_PAGES` table) link to the
     archive, and all other addresses stay as plain text in a code span.
- `python tools/import/import_forum.py` imports the forum thread «Вот, решил процитировать на ПТ сценарий апокалипсиса...»
  (sql.ru, «Просто треп», thread 695766), which Garya started on 15 September 2009 and from which the blog grew. Of its
  568 pages only 40 survive in the Wayback Machine (1, 2, 269–271, 465–468, 496–505, 540–568 with gaps); the script
  takes every message on them, the author's and the readers', in full and in order, marks the gaps between pages,
  turns forum quotes into Markdown quotes and handles links to sql.ru as above. It writes
  `sources/garya/sqlru/2009-09-15-apocalypse-scenario-thread.md` (958 messages, 292 by Garya, 2009–2017).
- `python tools/import/import_proza.py` imports the books «Подпольщики» and «Диалоги с самим собой» from
  [proza.ru/avtor/garya](https://proza.ru/avtor/garya): one Markdown file per book, one `##` per chapter.

Already imported files are skipped unless `--force`; `--root DIR` writes the same tree elsewhere (dry run).

| # | Original title | Slug | Published | Post |
|---|----------------|------|-----------|------|
| 01 | Вступление | `introduction` | 2011-10-09 | [1051](https://web.archive.org/web/20181204120328/http://www.sql.ru/blogs/garya/1051) |
| 02 | Антропоцентризм | `anthropocentrism` | 2011-10-14 | [1053](https://web.archive.org/web/20181113064905/http://www.sql.ru/blogs/garya/1053) |
| 03 | Разум и интеллект | `mind-and-intelligence` | 2011-10-16 | [1055](https://web.archive.org/web/20181027074322/http://www.sql.ru/blogs/garya/1055) |
| 04 | В поисках источника инициативы | `source-of-initiative` | 2011-10-20 | [1058](https://web.archive.org/web/20181113070611/http://www.sql.ru/blogs/garya/1058) |
| 05 | Искусственный интеллект | `artificial-intelligence` | 2011-10-22 | [1061](https://web.archive.org/web/20181025210541/http://www.sql.ru/blogs/garya/1061) |
| 06 | Ошибка Карла Маркса | `karl-marx-mistake` | 2011-10-25 | [1065](https://web.archive.org/web/20190415122212/http://www.sql.ru/blogs/garya/1065) |
| 07 | Истинные причины глобального экономического кризиса | `global-economic-crisis` | 2011-10-26 | [1066](https://web.archive.org/web/20181022054953/http://www.sql.ru/blogs/garya/1066) |
| 08 | О некоторых особенностях человеческой психики | `human-psyche` | 2011-10-29 | [1069](https://web.archive.org/web/20181109163017/http://www.sql.ru/blogs/garya/1069) |
| 09 | История безработицы, причины голода в Африке и избирательность недальновидности разума | `unemployment-and-famine` | 2011-11-01 | [1073](https://web.archive.org/web/20181109162420/http://www.sql.ru/blogs/garya/1073) |
| 10 | О жизненном цикле динамических систем и о смысле смерти | `life-cycle-and-death` | 2011-11-09 | [1077](https://web.archive.org/web/20180910062855/http://www.sql.ru/blogs/garya/1077) |
| 11 | О замедлении роста численности человечества, о симбиозе и паразитизме | `symbiosis-and-parasitism` | 2011-11-12 | [1078](https://web.archive.org/web/20181024064141/http://www.sql.ru/blogs/garya/1078) |
| 12 | Доли ценности, создаваемые людьми и техносферой | `value-shares` | 2011-11-13 | [1079](https://web.archive.org/web/20181109162425/http://www.sql.ru/blogs/garya/1079) |
| 13 | Сингулярность как процесс | `singularity-as-process` | 2011-12-06 | [1095](https://web.archive.org/web/20181018164254/http://www.sql.ru/blogs/garya/1095) |
| 14 | Апоптоз человечества | `apoptosis-of-humanity` | 2011-12-18 | [1103](https://web.archive.org/web/20181109163024/http://www.sql.ru/blogs/garya/1103) |
| 15 | Контраргументы Роджера Пенроуза | `penrose-counterarguments` | 2012-04-05 | [1245](https://web.archive.org/web/20181109163033/http://www.sql.ru/blogs/garya/1245) |
| — | Международный конгресс GF2045 | notes only | 2012-02-18 | [1135](https://web.archive.org/web/20181109163027/http://www.sql.ru/blogs/garya/1135) |
| — | Доклад автора блога в НКЦ SETI ГАИШ МГУ | notes only | 2012-05-17 | [1278](https://web.archive.org/web/20181024181550/http://www.sql.ru/blogs/garya/1278) |

The two unnumbered posts are announcements, not articles of the series; they exist only as source notes
(the SETI post carries the largest comment discussion of the blog). The forum thread is not a post of the blog but
its prehistory; it too exists only as a source with a note.

## 5. Source material (`sources/`)

Material for writing and translating, not published content of the series.

- `sources/garya/sqlru/` (the source: the blog on sql.ru, posts with comments) and `sources/garya/proza/` hold
  the author's original texts in Russian, untouched. `dialogues/ru/` holds the same articles as the edition of the series:
  editorial fixes go there, while `sqlru/` stays as published.
- `sources/garya/en/` holds the English analysis. One file per post: `NN-slug.md` (same name as the article),
  or `YYYY-MM-DD-slug.md` for unnumbered posts. One `proza-<book>.md` per book. A post file has: metadata, summary,
  key theses, staging and devices, terms, sources and images, **the author in the comments** (objection → his
  answer, grouped by topic), voice and personality, open threads.
- [`sources/garya/en/author-profile.md`](sources/garya/en/author-profile.md) is the synthesis: worldview, chain of
  conclusions, logic, voice, debating manner, life experience. [`dialogues/AGENTS.md`](dialogues/AGENTS.md) relies on it.
- Notes are written in our own words with short quotes. Readers' comments are paraphrased, without names.
- Working notes of each part live in the part: [`dialogues/notes/`](dialogues/notes/) (the record of the
  continuation, the plans of the evenings) and [`stories/plans/`](stories/plans/) (the plans and the network of the stories).

## 6. Images

- All images live in one shared folder, [`images/`](images/), and are referenced by a relative path
  (`../../images/<name>` from an article, `../../../images/<name>` from a chapter of a story). An image is stored once, however many articles or languages use it
  (the original blog itself reused one chart in articles 10 and 13).
- Names describe the content, not the article: `venus-flytrap-closing.gif`, `brain-simulation-forecast.svg`
  (not `article-05-image-1.png`). English kebab-case.
- Images without text are language-neutral. If an image contains text, keep the source neutral where possible
  (SVG with text layers) and add localized variants with a language suffix: `world-population-growth.png` (en),
  `world-population-growth.ru.png`. An article uses the variant for its language, falling back to the neutral one.
- Our own diagrams and charts are drawn by [`tools/figures/figures.py`](tools/figures/figures.py) (standard library
  only): one function per figure, labels for every language in one place, `python tools/figures/figures.py [NAME ...]`
  rewrites the SVG files. Edit the script, not the SVG.
- Formats: SVG for charts and diagrams, PNG for illustrations, JPEG for photos, GIF only for animations.
  Keep files under ~500 KB.
- Only images we may redistribute: our own work, public domain, or free licenses (CC BY / CC BY-SA, …).
  Every image is registered in [`images/README.md`](images/README.md) with source, author and license.
  Third-party images that cannot be redistributed are redrawn as our own (e.g. a chart re-plotted from the
  cited data) or replaced by a link to the source. The author's own pictures come from his archived blog and are
  credited to him.
- Alt text is written in the language of the article.

## 7. Tools

- Python, standard library only; run from the repository root: `python tools/<group>/<script>.py`. On Windows set
  `PYTHONIOENCODING=utf-8` for scripts that print Russian.
- Every script finds the repository root from its own location, so it works from any current directory; the
  importers take `--root DIR` to write the same tree elsewhere (dry run).
- [`tools/README.md`](tools/README.md) lists the scripts and their commands.

## 8. Roadmap

1. Repository skeleton, spec, agent instructions, stubs — **done**.
2. English notes on all 17 posts and the author's prose; the author profile — **done**.
3. Import the originals and all comments in full — **done**.
4. Redraw the remaining charts (articles 05, 08, 10, 11) as SVG; replace the third-party picture of 09.
5. Translate dialogues 01–15 into English.
6. The continuation of the dialogues, Parts I–V (16–32, Claude Opus 5.5) — **done**; Part VI, "Just Chatter" (33–66),
   and the essay of Part VII (67), Claude Fable 5.2 — **done**. Russian translations of 16–30 reviewed, of 31–67
   awaiting review.
7. The stories: 01 *Not a Line by Hand*, 02 *Expected Result*, 03 *Tolerance* and 04 *Drawing Board* — **done**;
   05–14 planned in [`stories/plans/`](stories/plans/), 08 and 14 next; then English translations.
8. New evenings (about 2028, from 68): check the dated forecasts of 27–30, the marks and prohibitions of Part VI, the
   second column of odds of 67 and the marks of the stories honestly, and add new ones.
9. Further languages.
