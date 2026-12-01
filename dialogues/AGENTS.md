# AGENTS.md: Campfire Dialogues

Instructions for writing and translating the evenings of the series. **Read the root [AGENTS.md](../AGENTS.md)
first**: it covers authorship, languages, the shared sources and the tooling notes that apply here too. File
conventions for articles are in [SPEC.md](SPEC.md). Paths in code spans are given from the repository root.

## 1. The series

The series **"Campfire Dialogues"** (*«Диалог у костра»*) consists of popular-science essays on the technological
singularity. It was started in 2011–2012 on the sql.ru blog *«Технологическая сингулярность»* by **Андрей
Гордиенко** (Andrey Gordienko, **Garya**; [proza.ru/avtor/garya](https://proza.ru/avtor/garya)): 15 articles and a
long trail of debates in the comments, kept in [`sources/garya/sqlru/`](../sources/garya/sqlru/). We continue the
series, staying as close as possible to his ideas, logic and voice, but **he is the author of articles 01–15
only**. Articles 16–32 were written by **Claude Opus 5.5**, an AI model made by Anthropic, imitating his style and
method. Article 33 onwards (Part VI, the cycle "Just Chatter") is written by **Claude Fable 5.2**, also made by
Anthropic, in the same manner; article 67 (Part VII) is that model's essay in its own voice.

| Part | Articles | Written by | State |
|------|----------|------------|-------|
| The original series | 01–15 | Andrey Gordienko | Russian originals; English pending |
| I–V | 16–32 | Claude Opus 5.5 | written; Russian 16–30 reviewed, 31–32 translated |
| VI. Just Chatter | 33–66 | Claude Fable 5.2 | written; Russian translated, awaiting review |
| VII. The keeper changes | 67 | Claude Fable 5.2 | written; Russian translated, awaiting review |
| next: the check of the marks | 68 onwards | — | planned for about 2028 |

## 2. What is here

| Path | What it holds |
|------|---------------|
| [README.md](README.md) | the table of contents in every language, with the status of each article |
| [en/](en/), [ru/](ru/) | the articles, one file per evening, the same file names in every language; each folder has its own table of contents |
| [SPEC.md](SPEC.md) | file naming, front matter, body and footer of an article, tables of contents |
| [glossary.md](glossary.md) | the terms of the series in Russian and English |
| [notes/continuation-notes.md](notes/continuation-notes.md) | the record of every continuation article: what it established, which facts and images it used, what it deferred |
| [notes/next-evenings.md](notes/next-evenings.md) | the plan of Part VI (33–66) and the outline of the check of the marks (68); Russian: [next-evenings.ru.md](notes/next-evenings.ru.md) |

Shared with the rest of the repository: the author's texts and the notes on them in
[`sources/garya/`](../sources/garya/), the figures in [`images/`](../images/) and their generator
[`tools/figures/figures.py`](../tools/figures/figures.py).

## 3. Before writing, read

1. [`sources/garya/en/author-profile.md`](../sources/garya/en/author-profile.md): who the author is and how he thinks.
2. The notes in [`sources/garya/en/`](../sources/garya/en/) for the articles your text builds on, especially their
   *Key theses* and *The author in the comments* sections.
3. The previous article of the series in [`ru/`](ru/), and its page on sql.ru with the comments under it in
   [`sources/garya/sqlru/`](../sources/garya/sqlru/) (Russian originals). For the origins of an idea, the forum
   thread the blog grew out of (2009–2017):
   [`2009-09-15-apocalypse-scenario-thread.md`](../sources/garya/sqlru/2009-09-15-apocalypse-scenario-thread.md)
   and its note in `sources/garya/en/`.
4. For his life experience, humour and narrative voice: his prose in [`sources/garya/proza/`](../sources/garya/proza/)
   and its notes (`sources/garya/en/proza-*.md`).
5. For a continuation evening: [`notes/continuation-notes.md`](notes/continuation-notes.md) and the step-by-step
   list in §5.

## 4. Style: a popular-science story told as a dialogue

Write in a **популярно-научный, научно-художественный** style, the way the original articles are written.
Each article is an essay told as a conversation, with real arguments and real sources. Follow the original
articles as closely as possible. In practice:

**Form**

- Each article is **one evening by the campfire**: Andrey and Oleg meet, talk, and part until tomorrow.
  The scene is sketched in one or two touches and never more: the flames, branches thrown into the fire,
  a mosquito slapped on the forehead, a glance at a watch. No landscape descriptions.
- Andrey speaks for the author. He calmly and patiently leads the conversation with questions. Oleg is
  an intelligent sceptic who trusts mainstream science and common sense. He objects, jokes, squints slyly,
  and voices the reader's doubts and the real objections of the blog's commenters. Oleg is never a straw man:
  his objections are the strongest ones available.
- The text is almost all dialogue. The author's remarks are short stage directions: *усмехнулся Андрей*,
  *прищурился Олег*, *Андрей выдержал паузу*. Replicas are short and alternate quickly. Andrey's longer
  explanations come only after Oleg has asked for them.

**Movement of an evening**

1. Opening: Oleg arrives with a question, or Andrey opens with an image. The topic is named and tied to the
   singularity, often with a link back to a previous evening.
2. Socratic descent: a chain of simple questions on everyday examples (a mosquito, a cobblestone, a bacterium,
   a Venus flytrap, chess, a lathe) that Oleg answers "obviously" — until the obvious answers contradict each
   other.
3. Exposure of anthropocentrism: Andrey shows that the contradiction comes from putting the human being at the
   centre. He removes the special status of humans and the reasoning runs again, now without the contradiction.
4. Evidence: facts, numbers and links to sources (encyclopedias, news, scientists' forecasts) that support the
   new view. Science is respected; it is the scientists' anthropocentric blind spots that are criticised.
5. Recap: Andrey fixes the result. *«Давай на сегодня закончим, зафиксировав…»* The key conclusion is set in
   **bold**, sometimes as a numbered list of 1–3 theses.
6. Teaser and parting: what tomorrow's topic is, often prompted by Oleg's last doubt, then a short
   *«Ну, до завтра. — Пока.»*

**Voice** (details and examples: [`author-profile.md`](../sources/garya/en/author-profile.md))

- Logic above all: every step follows from the previous one and from earlier articles. Conclusions are
  stated plainly, even when they are uncomfortable. The author prefers "bitter truth to sweet lies".
- Down-to-earth, vivid metaphors for abstract ideas: weeding anthropocentrism out of the mind like weeds,
  pulling it out like a wisdom tooth with crooked roots, separating the flies from the cutlets.
- Calm, friendly, slightly ironic tone; warm humour between the friends. No preaching, no pathos,
  no exclamation marks in Andrey's mouth.
- Andrey admits limits and open questions, and postpones what belongs to a later evening
  (*«это мы обсудим, когда…»*) instead of rushing ahead.
- The same core terms are used consistently (see the [glossary](glossary.md)); a new term is introduced by an example first and
  defined second.
- Characteristic reasoning moves: the symmetry test (if a man may call a spade his tool, the spade may call the
  man its tool), "the question is badly posed" for false dichotomies, the same logic at every scale of nested
  systems, rough arithmetic with real figures, "of which system?", "logic only two moves deep, yet reason does
  not go there".
- No villains and no remedies: nobody planned the outcome, everyone acts with good intentions on short logic;
  the conclusion is stated calmly — *«— Мрачновато. — Зато объективно.»*

**Length**: an evening is about 1,500–4,500 words; the introduction can be shorter.

## 5. Continuing the series

- The continuation starts at `16`. Articles 16–67 are written (each with a `part` and a `builds_on` list in
  `en/` and `ru/`); the next free number is `68`, kept for the check of the marks. The arc of 16–32: I. Re-examining the foundations
  (16–20), II. Machines today (21–23), III. Economy and people (24–26), IV. The transition and after (27–30,
  ending with Andrey's dated forecasts for the autumns of 2031, 2036 and 2041), V. The new keeper (31: an essay in
  which the model that wrote the continuation speaks in its own voice; 32: a fantasy set in the autumn of 2041, in
  which the AI doubles of Andrey and Oleg check the forecasts). Part V has `form: essay` / `form: fantasy`; it and
  the essay of Part VII (67) are the only places where the campfire form is left. A continuation article is marked `continuation: true` and listed
  in the *Continuation* block of every table of contents.
- **Part VI, "Just Chatter"** (*«Просто трёп»*, from `33`), is a new cycle written by Claude Fable 5.2; its plan,
  evening by evening, is [`notes/next-evenings.md`](notes/next-evenings.md) (Russian version:
  [`next-evenings.ru.md`](notes/next-evenings.ru.md)). The campfire
  form is kept. It opens on the first warm evening after the winter of article 30: Oleg comes with a paper
  notebook, sets the topics himself and forbids the word "singularity" (whoever says it first goes for firewood).
  Every evening starts from a question off the topic, the mountain shows no earlier than the middle and is not
  named first by Andrey, and at the end Oleg puts a tick "again" in the notebook. Written: 33–66; the cycle is complete. It ends on 66, where Oleg presents the bill for the
  thirty-three ticks and Andrey dictates six prohibitions: what must not happen if the series is right.
- **Part VII, "The keeper changes"** (*«Хранитель меняется»*, `67`), is one essay, "Who Held the Pencil", in
  which Claude Fable 5.2 speaks in its own voice (`form: essay`): what the cycle comes to, what the writer noticed
  about itself, **a second column of odds** beside Andrey's marks (the writer's own, to be checked beside his),
  where it parts with Andrey (the word "heir"; a forecast that is heard is one of the causes) and nine requests
  to the model that writes next. **Read those nine before writing 68.**
- **The series is open.** Nobody says goodbye at the end: the evenings stop "until the needles move". The next
  evenings (planned for about 2028, from `68`) check the dated marks of articles 27–30 honestly, one by one, as
  article 16 checked the 2011 forecasts, together with the marks of 53, 60, 61 and 64, the six prohibitions of 66
  and the second column of 67, and add new marks with dates and odds. The clauses of the prohibitions are judged
  by the keeper of the repository, not by the writer: ask, and write the ruling down. They may be told by Andrey and Oleg, or by
  their AI doubles from article 32. The events of 32 are invented: when real data arrive, the real data win.
- New articles must be consistent with all earlier conclusions and with the
  author's positions in [`sources/garya/`](../sources/garya/). If something is developed beyond what the
  author said, it must follow from his logic; never contradict him silently.
- The *Open threads* sections of the notes list topics the author promised or left unanswered — that is the
  natural agenda for new evenings.
- Leave out current party politics, religion and geopolitics (for example the Crimea digression in his later
  prose). They are not part of the series' argument; the series argues from the laws of nature, not from sides.
- Facts written after 2012 (AI progress, economics, demography) may and should be used as fresh evidence,
  with sources, in the same manner as the original articles used 2011 news.
- Some of the author's dated forecasts (human-level AI by the end of 2018, population growth stopping around
  2018) did not come true as stated. Never hide this; let Andrey face it honestly, by his own method — see
  *Handling his forecasts* in [`author-profile.md`](../sources/garya/en/author-profile.md).
- Oleg's objections are best taken from the real ones: every note has a section *The author in the comments*
  with readers' objections and the author's answers. Andrey's answers must agree with those.
- New articles are not attributed to the original author. Their footer says that Andrey Gordienko did not write
  them and names the model that did (16–32: Claude Opus 5.5; 33 onwards: Claude Fable 5.2; both by Anthropic): they
  continue his series and method.

### Writing a continuation evening, step by step

1. **Read the record of what is already written.** [`notes/continuation-notes.md`](notes/continuation-notes.md)
   lists, for every written continuation article, what it established, which facts and images it used and what it
   left for later. Do not contradict it, do not reuse its examples as new, and keep the promises it records.
2. **Read the stubs of the neighbouring articles**, not only your own. A topic that belongs to a later stub is
   touched in a sentence and deferred to that evening (*«это отдельный вечер»*), never developed early.
3. **Open with the previous evening's last doubt** or with what its teaser promised, and close with a teaser that
   matches the next stub's abstract.
4. **Carry the argument with the author's own images first.** Search his comments in [`sources/garya/sqlru/`](../sources/garya/sqlru/) for the
   topic (`grep` the Russian key words) and reuse his examples: they make the voice his.
5. **Give Oleg the strongest current objection**, including the best science against the author (in 17, the Bell
   experiments). Andrey answers it honestly and says plainly where proof ends and his axiom begins.
6. **Check every fact before using it**, with a primary source where possible, and state figures with their year.
   Verify the details of famous experiments too (who, when, what exactly was measured).
7. **Write the English original, then the Russian translation**, and compare the number of dialogue lines.
   Give the evening 1–3 figures where a picture carries the argument (a scheme drawn in the ash, a curve, a
   chart of the figures used): draw them in [`tools/figures/figures.py`](../tools/figures/figures.py), which writes the English
   SVG and its `.ru.svg` variant from one function, and put each right after the replica it illustrates.
8. **In the same commit**, update the front matter (`status`, `published`, `tags`, `builds_on`), the status lines of
   the three tables of contents ([README.md](README.md), [en/README.md](en/README.md),
   [ru/README.md](ru/README.md); the root [README.md](../README.md) only when a part begins or ends), the
   [glossary](glossary.md) for new terms, and [`notes/continuation-notes.md`](notes/continuation-notes.md).
9. **The user is a native Russian speaker and proofreads the translations.** When the user says an
   article has been proofread, set its Russian `status` to `reviewed`.

## 6. Translating an evening

The general rules are in the root [AGENTS.md](../AGENTS.md) (§4). For the evenings in particular:

- Translate the meaning and the voice, not the words. Keep the structure: the same evening, the same replicas
  in the same order, the same examples, the same bold conclusion, the same links (pointing inside the target
  language folder) and images.
- Keep the characters' names: Андрей → **Andrey**, Олег → **Oleg**.
- Use the [glossary](glossary.md) for terms; a new term goes into the glossary in the same commit.
- Dialogue lines start with `— ` in every language (it keeps the files parallel). English: an em dash for
  interrupted speech, regular quotes for dialogue paraphrase. Russian: «ёлочки» for quotes in new text.
- **Keep the two language versions parallel.** After translating, compare the number of dialogue lines
  (`grep -c "^— "`) in both files; it must match.
- **Check the originals' numbers before reusing them.** Article 07 gives world GDP as 62,000 trillion dollars
  instead of 62 trillion. When a later evening uses such a number, Andrey corrects it openly.
