# Tools

Python scripts, standard library only. Run them from the repository root; each finds the root from its own location.
On Windows set `PYTHONIOENCODING=utf-8` for the ones that print Russian.

## `import/`: the author's texts

They fetch the originals from the Wayback Machine and proza.ru and write them into the repository as Markdown
([SPEC.md](../SPEC.md) §4). Files already imported are skipped unless `--force`; `--root DIR` writes the same tree
elsewhere (a dry run).

| Script | Writes | Command |
|--------|--------|---------|
| [`import_sqlru.py`](import/import_sqlru.py) | the blog: articles 01–15 → `dialogues/ru/`, every post with its comments → `sources/garya/sqlru/`, the author's charts → `images/` | `python tools/import/import_sqlru.py [--force] [--skip-articles]` |
| [`import_forum.py`](import/import_forum.py) | the surviving pages of the forum thread the blog grew out of → `sources/garya/sqlru/2009-09-15-apocalypse-scenario-thread.md` | `python tools/import/import_forum.py [--force] [--cache DIR]` |
| [`import_proza.py`](import/import_proza.py) | the books from proza.ru → `sources/garya/proza/` | `python tools/import/import_proza.py [--force]` |

`import_forum.py` uses the HTML-to-Markdown conversion of `import_sqlru.py`, so the two stay in one folder.

## `figures/`: our own figures

| Script | What it does | Command |
|--------|--------------|---------|
| [`figures.py`](figures/figures.py) | draws every diagram and chart of the repository as SVG: one function per figure, the English `images/<name>.svg` and the Russian `images/<name>.ru.svg` from the same code ([SPEC.md](../SPEC.md) §6) | `python tools/figures/figures.py [NAME ...]` |
| [`yard_sale.py`](figures/yard_sale.py) | plays the game of matches of article 49 with a fixed seed; its output is the data of the figures `matches-go-to-one` and `a-brake-in-the-game` | `python tools/figures/yard_sale.py hand\|curve\|long\|fixed\|levy` |

Edit the script, never the SVG. After a change, redraw and look at the figure (headless Edge, see the tooling notes
in [AGENTS.md](../AGENTS.md) §6), and register a new figure in [`images/README.md`](../images/README.md). Running
`figures.py` with no arguments must leave every existing SVG unchanged unless its function was edited.
