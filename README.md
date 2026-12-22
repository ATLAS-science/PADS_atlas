# PADS Authors Atlas

**Open the atlas: https://atlas-science.github.io/PADS_atlas/**

A map of the people of **PADS, the ACM SIGSIM Conference on Principles of Advanced Discrete Simulation**.
*Discrete simulation* means playing out a real process in a computer event by event: a car reaches a crossing, a message
arrives, a patient enters a hospital. When there are too many events for one computer, many computers share the work
and must agree on the order of the events. PADS began with this question.

- Every circle is a person who took part in PADS.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's PADS papers and co-authors.
Type a name or a word of a title in the search box.

## One series, several full names

| Years | Full name |
|---|---|
| 1985 | conference on Distributed Simulation |
| 1988-2005 | Workshop on Parallel and Distributed Simulation |
| 2006-2012 | Workshop on Principles of Advanced and Distributed Simulation |
| since 2013 | ACM SIGSIM Conference on Principles of Advanced Discrete Simulation |

The short name PADS stayed, and the numbers go on without a break: PADS 2012 was the 26th, PADS 2024 the 38th.
So it is one conference.

## What is inside

The meetings of 1993-2026. The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

- **Papers** of the proceedings, with the reproducibility reports printed there since 2020 (short works in which another
  person repeats the experiments of a paper).
- **Posters**: works of one or two pages, and the works of the Ph.D. Colloquium (young researchers show their theses).
- **Journal papers**: papers of the journal ACM TOMACS that were presented at the conference.
- **Programmes**: sessions with the works in them for 1998, 2000-2002, 2006 and 2012-2026, with keynotes, invited
  talks, tutorials, panels and session chairs; only the keynotes or invited talks for 1999, 2004, 2005, 2007, 2008, 2010 and 2011.

No workshop with organizers of its own was found together with PADS.

## Where the data come from

- [dblp](https://dblp.org/db/conf/pads/), the computer science bibliography (dump of 2026-12-21, licence CC0).
  dblp gives every author an id of their own, so two people with the same name stay two circles. Six people whom dblp
  lists under two or three ids are joined by hand (`data/people.yaml`).
- [Crossref](https://www.crossref.org/): every year from 1993 was compared with it on 2026-12-22. No paper is missing.
- The programmes: the [pages of the conference](https://sigsim.acm.org/conf/pads/2026/), its announcements on
  mailing lists, and the contents pages of its books. Each file in `data/programs/` names its source.

## What is missing

- The papers of 1985 and 1988-1992: no list of them is found yet.
- The sessions and chairs of 1993-1997, 1999, 2003-2005 and 2007-2011.
- The chairs of 2000-2002, 2006, 2012 and 2018, and the titles of some keynotes.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page, or open an
[issue](https://github.com/ATLAS-science/PADS_atlas/issues).

## Files

| File | What it is |
|---|---|
| `docs/` | the web page |
| `data/programs/pads<year>.txt` | the papers and the programme of one meeting, one line each ([format](data/programs/README.md)) |
| `data/workshops.yaml` | the list of the meetings: number, dates, place |
| `data/sources/kinds.tsv` | which records are keynotes, invited talks or posters |
| `data/programme/`, `tools/add_programme.py` | the programmes, and the tool that adds them to the programme files |
| `tools/import_dblp.py` | writes the programme files |
| `tools/build_atlas.py`, `tools/check_atlas.py` | build and check the atlas (the same in all [conference atlases](CONFERENCE-ATLAS.md)) |

To rebuild: `pip install -r requirements.txt`, then `python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
