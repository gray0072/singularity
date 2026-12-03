# AGENTS.md: Stories

Instructions for writing and translating the stories. **Read the root [AGENTS.md](../AGENTS.md) first**: it covers
authorship, languages, the shared sources and the tooling notes that apply here too. File conventions for the
stories are in [SPEC.md](SPEC.md). Paths in code spans are given from the repository root.

## 1. What the stories are

Fourteen linked novellas (*повести*) that show one transition from fourteen places. Each follows one hero from the
early 2010s to the autumn of 2036: a developer in Stockholm, his former classmate who tests software, her brother at
a lathe, their mother who lost her job to a computer in the 1990s, a call-centre agent in Cebu, a truck driver in
the United States, a founder in San Francisco, a mayor in the north of Sweden, an AI agent, and others. The full
list, the heroes, how they are related and the days they share are in
[`plans/network.ru.md`](plans/network.ru.md).

The idea that holds the network together (network §1): every hero **tries to survive and adapt**, and almost every
one does it sensibly. Some go with the change and speed it up, so that their gain is somebody's loss in the next
story; others hold on to the old and feel first the price of their work go, then the work itself. There are no
villains and no saviours. **The machine knows what has been written down and breaks where people did something by
hand and never wrote it down; a person stays where a signature, presence or hands are needed, while they are
needed.**

**How they relate to the Campfire Dialogues.** The dialogues argue what happens and why; the stories show what it
looks like from inside one life. From the dialogues the stories take only the background and its development: the
dated marks of articles 27–30 and 67 (a machine that does a month of a specialist's work by itself, the share of
labour in world income, the young who are not hired, people at the two ends of the chain, general-purpose robots),
and each story lists the articles it rests on in `builds_on`. All of them end in **the autumn of 2036**, when
Andrey's marks fall due, and each afterword gives the writer's own marks with odds, to be checked the way the
dialogues check theirs. **There is no campfire in them, no Andrey and Oleg and no vocabulary of the series**: it is
ordinary prose about the real world and its most likely continuation. A term of the series may appear in an
afterword only with its plain meaning next to it.

**Who writes them.** Not Andrey Gordienko, and not the models that wrote the dialogues unless they say so: each
story names the model that wrote it at the end of its last chapter and of its afterword. *Not a Line by Hand* (01),
*Expected Result* (02), *Tolerance* (03), *Drawing Board* (04), *Cebu Shift* (05), *Long Haul* (06) and *Hands That
Are Needed* (07) were written by
**Claude Opus 5.5** (Anthropic) in November and December 2026.

| № | Story | Hero | Plan | State |
|---|-------|------|------|-------|
| 01 | Not a Line by Hand | Semyon, developer, Stockholm | [plan](plans/01-not-a-line-by-hand.ru.md) | written (14 chapters and an afterword), Russian original |
| 02 | Expected Result | Ira, software tester, Ulyanovsk to Porto | [plan](plans/02-expected-result.ru.md) | written (12 chapters and an afterword), Russian original |
| 03 | Tolerance | Kolya, machinist and setter, Ulyanovsk | [plan](plans/03-tolerance.ru.md) | written (12 chapters and an afterword), Russian original |
| 04 | Drawing Board | Tatyana Ivanovna, former draughtswoman, Ulyanovsk | [plan](plans/04-drawing-board.ru.md) | written (8 chapters and an afterword), Russian original |
| 05 | Cebu Shift | Tin, call-centre agent, Cebu to Japan | [plan](plans/05-cebu-shift.ru.md) | written (10 chapters and an afterword), Russian original |
| 06 | Long Haul | Seryoga, truck driver, the United States | [plan](plans/06-long-haul.ru.md) | written (10 chapters and an afterword), Russian original |
| 07 | Hands That Are Needed | Analyn, caregiver, a nursing home near Nagoya | [plan](plans/07-hands-that-are-needed.ru.md) | written (9 chapters and an afterword), Russian original |
| 08–14 | see [README.md](README.md) | | [network](plans/network.ru.md) | planned; 08 *Scale* and 14 *Capacity* next |

The order of writing, if not all are written (network §2): 02 and 03 (the family core), 08 and 14 (capital and
politics), 05 (a poor country), 04 (the precedent), 12 (the machine's view), the rest as wished.

## 2. What is here

| Path | What it holds |
|------|---------------|
| [README.md](README.md) | the list of the stories with their heroes, places and state (English) |
| [ru/](ru/) | the Russian originals: one folder per story, with its table of chapters; [ru/README.md](ru/README.md) is the Russian list |
| `en/` | the English translations, created when the first one is made, with the same folder and file names |
| [SPEC.md](SPEC.md) | folders, file names, front matter, chapter headers and footers |
| [plans/network.ru.md](plans/network.ru.md) | the network: all stories and their forms, who is whose relative, the shared days, the rhymes, what to keep consistent with story 01 |
| `plans/NN-slug.ru.md` | the plan of each story: idea, hero, engines of the plot, chapters by date, skills, the world around, facts with sources, afterword and marks |

## 3. Before writing, read

1. [`plans/network.ru.md`](plans/network.ru.md), all of it: the forms (§3), the links between heroes (§5), the
   shared days (§6) and what must agree with story 01 (§8).
2. The plan of your story in [`plans/`](plans/), all of it.
3. Story 01, [*Not a Line by Hand*](ru/01-not-a-line-by-hand/README.md), as the measure of tone and accessibility,
   and its afterword as the model of an afterword.
4. Every chapter of your story written so far. Ages, dates, numbers and repeated lines carry over from chapter to
   chapter and must agree.
5. The written chapters of other stories that share a day with yours (network §6).
6. The articles of the dialogues in your story's `builds_on`, and the marks they set: articles
   [27](../dialogues/ru/27-scenario-of-events.md), [30](../dialogues/ru/30-the-last-campfire.md) and
   [67](../dialogues/ru/67-who-held-the-pencil.md) for every story, and
   [`dialogues/notes/continuation-notes.md`](../dialogues/notes/continuation-notes.md) for the facts already used.

## 4. Rules

- **Plain and accessible**, like the first story: the hero's motives and feelings first, the links between stories
  second. No lectures inside the scenes.
- **Each story has its own form and voice** (network §3): who narrates, in which tense, what opens a chapter (a news
  feed, a test case, a payslip, a log entry, a client card), the tone and the length. They must not read as one story
  with different names.
- **One chapter is one day**, with its place and date in an italic line under the heading; the past comes as memories
  inside the scene, not as a retelling.
- **Facts are real and checked**, with sources, up to November 2026. Everything after November 2026, and every news
  item, ticket, chat message and document quoted in the chapters, is invented; the subtitle of the story and its
  afterword say so.
- **Shared days are written as a pair**: the weather, the time of day and who said what to whom must match in both
  stories (network §6). Do not add new facts about the heroes of story 01 (parents, wife, colleagues) without
  checking its chapters.
- **The most likely scenario**, not the most frightening and not the prettiest. The world does not collapse, it
  quietly rearranges itself. The ending is open, and nobody is a villain.
- **Countries and laws appear as facts**, without taking political sides; the dialogues' rule against party
  politics, religion and geopolitics holds here too.
- **The afterword** is non-fiction: what in the story is fact and what is invented (chapter → fact → source), the
  forces in figures, a forecast with odds (each mark with a threshold, a date, odds and where to check it, written
  in the "soft pencil" of article 64), signals to watch, countries and states, a practical guide for a person in the
  hero's trade in 2026 with how many years each piece of advice is good for, where the story may be wrong, and a
  note on the writer's interest: the story is written by an AI made by a company that makes tools of the kind the
  heroes use.
- **The original is Russian** (`original_lang: ru`): these are the lives of Russian speakers or are told for them.
  The English translation keeps the same chapters and the same number of paragraphs.
- **A plan is not a text.** Plans were written quickly and from memory; check every fact a plan gives before using
  it, and when the chapter departs from the plan, correct the plan in the same commit.

## 5. Writing a chapter, step by step

1. Read what §3 lists. Chapters are written one at a time and in order.
2. Check every fact the chapter uses, with a primary source where possible and the year of every figure.
3. Write the chapter file by [SPEC.md](SPEC.md): front matter, the line with the story and the chapter number, the
   heading, the place and date, the opening of the form, the text, the navigation.
4. Update the story's `README.md`: the comment `<!-- Написаны главы 1–N из M. … -->` and, if the chapter got another
   title, the table of chapters.
5. The last chapter and the afterword end with the line naming the model that wrote the story (SPEC §4).
6. When a story is finished, set its state in [README.md](README.md) and [ru/README.md](ru/README.md), and in the
   root [README.md](../README.md).
7. If the chapter contradicts another story, or a shared day changes, write it into network §8 (or the plan of the
   other story) in the same commit. A fix to an already written story is a separate commit.
8. **The user is a native Russian speaker and proofreads.** Corrections go into the Russian original, whose
   `status` stays `original`; `reviewed` is set on a translation once a native speaker has read it (SPEC §3).
