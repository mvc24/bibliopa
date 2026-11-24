# bibliopa

My grandfather, a retired librarian, catalogued his private library for
decades in about 50 Word documents, one per topic, one table row per book.
bibliopa moved that catalogue into PostgreSQL and a web app he used himself.

**Live:** https://bibliopa.vercel.app · **Project page (DE/EN):**
https://bibliopa.vercel.app/project

This is a portfolio project. The migration was done twice, and the second
run exists because of what the first one got wrong. Both runs are kept in
the repo as they were, with their counts and logs. The evidence is
traceability: one book can be followed from its Word row to its database
row (`docs/trace.md`).

## Where to look

| If you want to see | Open |
|---|---|
| the whole story in five minutes | this file |
| both migration runs, stage by stage, with counts | [`pipeline/README.md`](pipeline/README.md) |
| one real book followed through every stage | [`docs/trace.md`](docs/trace.md) |
| how ~1,000 books went missing and were found | [`docs/data-quality.md`](docs/data-quality.md) |
| how person mentions became 8,947 people, in two runs | [`docs/entity-resolution.md`](docs/entity-resolution.md) |
| the tables, and what changed between the runs | [`docs/schema.md`](docs/schema.md) |
| how an LLM was used: in the pipeline, and as a tool | [`docs/working-with-ai.md`](docs/working-with-ai.md) |
| the prompt that parsed 12,000 German catalogue entries | [`pipeline/iteration-2/03_parse/`](pipeline/iteration-2/03_parse/) |
| the web app | [`frontend/`](frontend/) |

## What it is

- **Source:** ~50 `.docx` files, each a table, one bibliographic entry per
  row, written over decades in RAK cataloguing style with hand-typed
  abbreviations, prices and cross-references.
- **Target:** PostgreSQL with `books`, `people`, `books2people`,
  `book_admin`, `prices`, `books2volumes`, `topics`; a Next.js app on top.
- **Transformation:** Python. Extract rows with `python-docx`, parse each
  entry into JSON with the Claude Batch API, deduplicate people with
  RapidFuzz and a second API pass, validate, load with `executemany`.
- **Constraints:** one person, no reviewers, learning Python while doing
  it; a 90-year-old end user with low vision and a tremor; an API budget
  of a few hundred euros.

## Why twice

**Iteration 1 (September 2025 to January 2026).** Two non-identical
versions of the catalogue existed: one with prices, one without, made by
hand from the first and then edited further. They had to be collated
before parsing. Collation matched 11,544 rows exactly and left 1,156
priced rows it could not place. A second stage located 935 of them by fuzzy
matching, but its results were never written back. The database went
live with those entries missing, which my grandfather noticed.

**Iteration 2 (April to August 2026).** Rather than reconcile two
versions, he corrected one document set and marked every edited row with
`! ` and every removed row with `AUS! `. That set was re-extracted,
re-parsed with a rewritten prompt and reloaded onto a database branch,
because the first version was live. People were matched onto the existing
people table instead of being deduplicated again.

Full stage tables with dates and counts: [`pipeline/README.md`](pipeline/README.md).

## Numbers

| | |
|---|---|
| Word documents | 49 (46 topics; one topic split over three files) |
| Table rows in the documents | 12,614 |
| Records after extraction | 12,492 (122 document rows dropped: they hold only a cross-reference) |
| Records returned by parsing | 11,498 (994 never came back from the API) |
| … of which the model marked as references | 565 (these become no book) |
| Book records to load | 10,933 |
| Books in the database | 10,919 (14 parsed books did not arrive) |
| Books found missing in August 2026, re-parsed, not yet loaded | 1,008 (the 994 lost at parsing + the 14 not loaded) |
| Person mentions, iteration 1 parse | 17,722 |
| Person mentions, iteration 2 parse | 15,892 (9,060 different spellings) |
| People in the database | 8,947 |
| Parsing cost, both runs | about 200 € (iteration 2 not recorded separately) |
| People deduplication, API | about 6 €, 252 batches, 3h45 |

## Three decisions and what they cost

1. **A human-readable id on every record.** `composite_id` is
   `topic_index_batch_totalbatches`, assigned at batching time and kept
   through parsing, loading and the app. It is what made the trace, the
   missing-books hunt and the reload possible. Cost: the id encodes the
   row position, so 92% of books have a different `composite_id` in the
   two runs and the runs cannot be joined on it. They are joined on entry
   text instead.
2. **Flags instead of a confidence score.** Iteration 1 asked the model
   for `parsing_confidence` and `needs_review`, which turned out to be
   unreviewable. Iteration 2 asks for six booleans, each with a written
   reason, and lets the model correct obvious typos but mark that it did.
   Cost: a full re-parse, and a review queue that still needs building.
3. **Keep the existing people.** In the reload, new person mentions were
   matched onto the 7,817 people already in the database rather than
   deduplicated from scratch. Cost: only 62% matched exactly, so a third
   API pass with context was needed, and a few hundred books still have no
   people rows.

## Status

Delivered and used. My grandfather browsed, searched and added entries
through the app for several months. In 2026 he decided to sell the
collection; the app is now the catalogue that goes with the sale, and the
focus shifted from structured detail to "every book is visible, with its
original entry text".

Open data work, in order (`todos.md`): load the 1,008 re-parsed books
after matching their people; merge the 20 `books2people` rows that hold
the same person twice, then add the unique constraint; run the fixed
Splink model on the remaining unmatched names (see
`docs/entity-resolution.md`).

## Known limitations

- The author filter needs three characters, so two-letter surnames ("Ku")
  cannot be filtered.
- Full-text search is a substring match on the original entry, so "Ku"
  also hits "Kunst", "Kultur" and every other word containing it.
- Multi-volume works are stored but not yet displayed as volumes.
- Nothing is ever deleted: removed books are soft-deleted (`is_removed`).

## Running it

The migration is an archive, not a package: `pipeline/` reads in order but
does not run end to end (see its README). What does run:

```bash
# database schema, empty
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
printf 'DATABASE_URL=postgresql://user:password@localhost/bibliopa\nANTHROPIC_API_KEY=...\n' > .env
alembic upgrade head
```

```bash
# web app
cd frontend
npm install
npm run dev                 # http://localhost:3000, needs frontend/.env.local
```

`npm run dev` uses `--webpack`; Turbopack runs out of memory on the
development machine.

## Stack

Python 3.14 · `python-docx` · `anthropic` (Batch API) · RapidFuzz ·
Splink (experiment) · psycopg · SQLAlchemy · Alembic · PostgreSQL on Neon ·
Next.js 16 · React 19 · React Aria Components · Tailwind 4 · next-auth ·
Vercel


---

# The Word-to-database migration, as it was run

This folder is a readable archive, not a package. Nothing in it runs end to
end any more: paths point at data folders that are not in the repo, and the
scripts were edited between runs. It is here so the migration can be read in
the order it happened, with the counts and logs as they were produced.

The source was about 50 Word documents, one per topic, each a table with one
bibliographic entry per row. The target is the PostgreSQL schema built by
`alembic/`. The transformation was done twice.

## Iteration 1 — September 2025 to January 2026

Two non-identical versions of the catalogue existed: "keine Preise" (kp, the
newer text) and "Preise" (p, older but with prices). kp was made by going
through p and stripping every price out, so that the catalogue could be
shown to antiquarian dealers without a seller's own estimates in it; text
was corrected and entries moved between topics in the same pass. They had to
be collated before parsing. After parsing was done and paid for, a third,
newer set of documents arrived, so the parsed records were matched back onto
the new text instead of being re-parsed.

| stage | what | when | counts |
|---|---|---|---|
| 01 | read both versions, take text from kp and prices from p, batch | 2025-09-08 – 09-12 | 12,573 kp rows, 12,700 p rows, 11,544 prices matched, 1,156 unmatched p rows |
| 02 | fuzzy-resolve the unmatched p rows against everything | 2025-09-29 | 1,179 discrepancies, which are the 1,156 from stage 01 plus 23 rows written twice by a partial re-run (the file is extended, never reset): 935 resolved (≥95), 52 probable (75–94), 192 unresolved |
| 03 | parse every batch with the Claude Batch API | 2025-09-11 – 09-25 | 25 entries per batch, `claude-sonnet-4-20250514`, about 200 € |
| 04 | match parsed records onto the newer documents | 2025-12-14 – 12-17 | flags `topic_changed`, `price_changed` |
| 05 | people: split multi-person strings, then deduplicate by surname | 2025-10-06 – 10-09 | 17,722 person records; 64 split in 3 batches; 17,702 into 252 batches over 7,076 surname groups |
| 06 | validate books against their people rows before loading | 2026-01-15 | 48 files, 11,439 books: 9,830 validated, 35 with role mismatches, 141 failed, 1,433 without people rows |
| 07 | load: first an orchestrator script, then Alembic data migrations | 2026-01-20 – 01-26 | topics → books → people → related tables |

The result was deployed and used.

## Iteration 2 — April to August 2026

Iteration 1 ended with 1,156 entries that were in the priced version and not
in the authoritative one. Stage 02 located 935 of them but never wrote the
results back, so from my grandfather's side the catalogue he was being shown
was incomplete — which was his objection to it. He had also gone on working
in a document that had prices again, without consolidating the two versions.
Reconciling them by hand would have been slower than reading one corrected
document from scratch, so the second iteration disregards the earlier
discrepancies entirely and starts from a single source.

That source is a single corrected version of all documents, marked up by
hand: `! ` at the start of an edited row, `AUS! ` at the start of a removed
one. The schema was also adapted to what the first iteration had shown:
`isbn` went (it was never
going to be researched); `is_active` came in as a number, not a boolean, so
that entries with certain API flags could be held back from display with
room for finer levels later; and name particles were split into
`name_prefix`, `name_particles` and `name_suffix`, because one field for all
of them made conditional rendering and sorting impractical. Rather than
patch, the whole thing was re-extracted, re-parsed and reloaded onto a Neon
database branch, because the first version was live and in use.

| stage | what | when | counts |
|---|---|---|---|
| 01 | read the documents, drop `AUS! ` rows, strip `! `, join line breaks with ` \|\| ` | 2026-04-26 – 04-28 | 12,614 document rows → 12,492 records; the 122 missing are cross-reference rows |
| 02 | batch and assign `composite_id` | 2026-04-26 | `topic_index_batch_totalbatches` |
| 03 | parse with a rewritten prompt: flags instead of a confidence score | 2026-04 – 05 | `claude-sonnet-4-6`, prompt cached |
| 04 | people: match onto the existing `people_variants`, clean the rest, resolve the "nopes" | 2026-05-01 – 05-13 | 15,892 mentions, 9,060 unique names, 5,595 matched (62%), 3,465 not matched; 7,817 people cleaned in 16 batches; 1,223 nopes in 41 batches (how 3,465 became 1,223 is not recorded, see `docs/entity-resolution.md`) |
| 05 | flatten parsed JSON into per-table records | 2026-05 | 11,498 parsed records in; 565 are references and produce no record; 10,933 book records out |
| 06 | load with `executemany` onto a database branch | 2026-05-20 – 05-22 | 110 book files, 2 rows rejected (null title); books2people rows found missing, 1,441 + 734 added in June |

Entries that had gone missing between the two runs were hunted down and
re-parsed in August 2026 (see `docs/data-quality.md`).

## Layout

Each stage folder has a `README.md` with the same five lines: input, output,
what it decided, what it logged, what went wrong. `logs/` holds the run logs
that survived, unedited apart from replacing the home directory in paths.
`shared/` holds the two helpers several stages import.

The Alembic data migrations under `iteration-1/07_load/` are copies. The live
ones in `alembic/versions/` are no-ops with a pointer here, so that
`alembic upgrade head` builds an empty schema without needing the data files.


---


# One book, traced end to end

One real entry, followed from the Word table through both migration runs
into the database and the live app.

**The book:** Paul Zech, *Menschen der Calle Tuyuti. Erzählungen aus dem
Exil.* Topic `erstausgaben`, `book_id` 1171.

It is here because its `composite_id` is different in the two iterations.
That is not a special case. 9,950 books can be found in both runs by their
entry text; 9,181 of those — 92% — came out of the second run with a
different `composite_id`. It is the reason the second iteration could not
join the two runs on the id.

---

## 1. The Word row

### Iteration 1 (2025-09)

The first run had two non-identical versions of the catalogue to work
from. `p` ("Preise") is the older one my grandfather had always kept, with
his price estimates in it. `kp` ("keine Preise") is the one he made a few
months before the project started, by going through `p` and removing every
price — antiquarian dealers dislike being handed a seller's own estimates,
and he wanted a version he could give them on a stick. While doing that he
also corrected things he noticed and moved entries between topics, so `kp`
is the authoritative text — but there was no guarantee that nothing
relevant had also been changed in `p`. Collating the two is the first
stage of iteration 1.

The entry in `kp` — one cell in a table, author line then body, no price:

![The entry in the kp document](1-i1_kp_zech.png)

The same entry in `p`:

![The entry in the Preise document](2-i1_p_zech.png)

The cell happens to fall across a page break, which is why `ZECH, Paul`
appears at the foot of one page and the body at the top of the next. That
is Word rendering one cell, not two cells — the entry is intact.

This book has no price in `p` either. It had none in either old version.

### Iteration 2 (2026-05)

![The entry in the corrected version](3-i2_zech.png)

The corrected document, `ERSTAUSGABEN N - Z.docx`. Two things changed:
the row is marked `! ` (edited since the last run), and it now carries a
price, `€ 20.-`. Neither of the older versions had a price for this book.

What `python-docx` reads out of that cell:

```python
'! ZECH, Paul \nMenschen der Calle Tuyuti. Erzählungen aus dem Exil. Herausgegeben und mit einem Nachwort versehen von Wolfgang Kießling. Greifenwald zu Rudolfstadt 1982. 319 S. OLn.m.OU € 20.-'
```

---

## 2. Extracted, with the price taken out

`pipeline/iteration-2/01_extract/transform_docx.py` turns that cell into:

```json
{
  "text": "ZECH, Paul || Menschen der Calle Tuyuti. Erzählungen aus dem Exil. Herausgegeben und mit einem Nachwort versehen von Wolfgang Kießling. Greifenwald zu Rudolfstadt 1982. 319 S. OLn.m.OU",
  "source": "ERSTAUSGABEN N - Z.docx",
  "price": 20,
  "topic": "erstausgaben",
  "topic_normalised": "erstausgaben3"
}
```

Four things happened in that step:

- Rows beginning `AUS! ` are skipped entirely — the book is gone from the
  collection. This one is not such a row.
- The price is matched, converted to an integer, and **removed from the
  text**. A price never stays in `original_entry`; it belongs in its own
  field, because there can be several prices per book over time.
- The leading `! ` is stripped once the row has been recognised as edited.
- The line break inside the cell becomes ` || `, so the entry survives as
  a single string and the break can be restored later.

---

## 3. The `composite_id`, and why it moved

Both runs build the id with the same formula:

```python
record["composite_id"] = f"{topic_normalised}_{index}_{batch_id}_{total_batches}"
```

| | iteration 1 | iteration 2 |
|---|---|---|
| `composite_id` | `erstausgaben3_1918_77_79` | `erstausgaben_1461_59_78` |
| slug | `erstausgaben3` | `erstausgaben` |
| index | 1918 | 1461 |
| batch | 77 of 79 | 59 of 78 |

Every component is different, for two separate reasons.

**The slug.** Both runs concatenate `erstausgaben1`, `erstausgaben2` and
`erstausgaben3` into one topic. Iteration 1 rewrote
`record["topic_normalised"]` to `"erstausgaben"` inside the loop, but built
the id from the loop's own `topic_normalised` variable, which was still
`"erstausgaben3"`. Iteration 2 reassigns the variable before batching, so
the id matches the topic. The ids differ because of a fix, not because the
data moved.

**The index.** The index is the entry's position in the combined list, so
every `AUS! ` row removed above this one moves it.

The id is positional. It identifies a row in one run, not a book across
two, and nothing in it is stable enough to join on. Iteration 2 matched
the two runs on the normalised `original_entry` text instead.

---

## 4. Parsed

The entry goes to the Claude API in a batch of 25. What came back:

**Iteration 1** — `data/backup/really_old/backup_parsed/batch_erstausgaben3_77-79.json`

```json
{
  "custom_id": "erstausgaben3_1918_77_79",
  "parsed_entry": {
    "title": "Menschen der Calle Tuyuti",
    "subtitle": "Erzählungen aus dem Exil",
    "authors": [{"display_name": "ZECH, Paul", "family_name": "Zech", "given_names": "Paul"}],
    "editors": [{"display_name": "Kießling, Wolfgang", "family_name": "Kießling", "given_names": "Wolfgang"}],
    "publisher": null,
    "place_of_publication": "Greifenwald zu Rudolfstadt",
    "publication_year": 1982,
    "pages": 319,
    "format_original": "OLn.m.OU",
    "format_expanded": "Originalleinen mit Originalumschlag",
    "price": null,
    "administrative": {
      "original_entry": "ZECH, Paul . Menschen der Calle Tuyuti. …",
      "parsing_confidence": "high",
      "needs_review": false,
      "verification_notes": null
    }
  }
}
```

**Iteration 2** — `data/parsed/batch_erstausgaben_59-78.json`

```json
{
  "custom_id": "erstausgaben_1461_59_78",
  "price": 20,
  "parsed_entry": {
    "title": "Menschen der Calle Tuyuti",
    "subtitle": "Erzählungen aus dem Exil",
    "authors": [{"display_name": "ZECH, Paul"}],
    "editors": [{"display_name": "Kießling, Wolfgang"}],
    "publisher": "Greifenwald",
    "place_of_publication": "Rudolfstadt",
    "publication_year": 1982,
    "pages": 319,
    "administrative": {
      "original_entry": "ZECH, Paul || Menschen der Calle Tuyuti. …",
      "corrected_by_api": false,
      "missing_person": false,
      "multiple_editions": false,
      "api_concerned": true,
      "problematic_multi_volume": false,
      "verification_notes": "The publisher is listed as 'Greifenwald zu Rudolfstadt', which is an unusual formulation. The known publisher for this work is 'Greifenverlag zu Rudolfstadt' (Greifenverlag). 'Greifenwald' may be a typo for 'Greifenverlag'; flagged for human verification rather than auto-corrected."
    }
  }
}
```

The second run split `Greifenwald zu Rudolfstadt` into publisher and
place, and raised `api_concerned` with a note: the catalogue says
*Greifenwald*, the publisher is *Greifenverlag*. The instruction was to
flag rather than silently correct, so the typo is preserved and marked.
The flag prompt is the visible difference between the two parsing runs.

---

## 5. Prepared for loading

`pipeline/iteration-2/05_prepare/prep_parsed.py` splits the record into
the shapes the tables expect, restores the line break, and derives
`is_active` from the flags:

```json
{
  "books_data": {
    "composite_id": "erstausgaben_1461_59_78",
    "is_active": 0,
    "title": "Menschen der Calle Tuyuti",
    "subtitle": "Erzählungen aus dem Exil",
    "publisher": "Greifenwald",
    "place_of_publication": "Rudolfstadt",
    "publication_year": 1982,
    "pages": 319,
    "topic_id": 27
  },
  "admin_data": {
    "composite_id": "erstausgaben_1461_59_78",
    "original_entry": "ZECH, Paul\nMenschen der Calle Tuyuti. Erzählungen aus dem Exil. …",
    "api_concerned": true,
    "verification_notes": "The publisher is listed as 'Greifenwald zu Rudolfstadt' …"
  },
  "price_data": {
    "amount": 20,
    "imported_price": true
  },
  "volumes_data": {"volumes": []}
}
```

` || ` has become `\n` again. `is_active` is 0 because `api_concerned` is
true, which would keep the entry out of the public list until it had been
looked at — see section 6 for why the live row is 2. `imported_price` is
true: the 20 came from the document, not from someone typing it into the
app.

---

## 6. In the database

`book_id` 1171.

**`books`**

```json
{"book_id": 1171, "composite_id": "erstausgaben_1461_59_78", "is_active": 2,
 "is_removed": false, "title": "Menschen der Calle Tuyuti",
 "subtitle": "Erzählungen aus dem Exil", "publisher": "Greifenwald",
 "place_of_publication": "Rudolfstadt", "publication_year": 1982, "pages": 319,
 "format_original": "OLn.m.OU", "format_expanded": "Originalleinen mit Originalumschlag",
 "topic_id": 27, "created_at": "2026-05-22 10:36:31", "updated_at": "2026-07-28 12:42:37"}
```

**`book_admin`** keeps the entry exactly as the document had it, price
removed:

```json
{"book_id": 1171, "original_entry": "ZECH, Paul\nMenschen der Calle Tuyuti. Erzählungen aus dem Exil. Herausgegeben und mit einem Nachwort versehen von Wolfgang Kießling. Greifenwald zu Rudolfstadt 1982. 319 S. OLn.m.OU",
 "api_concerned": true, "verification_notes": "The publisher is listed as 'Greifenwald zu Rudolfstadt' …"}
```

`is_active` is 2 here, not the 0 that came out of the preparation step,
and `updated_at` is two months after the load. That is a manual change I
made. Holding flagged entries back for review was my decision; my
grandfather's priority was that every entry show up as it was, with review
happening later or not at all. So the flagged entries were set to 2 and
made visible, and `api_concerned` stays true on the row. I keep a separate
list of every entry I changed this way, so the review is still possible.

**`prices`** — `amount` 20, `imported_price` true.

**`books2people`** — two rows, each pointing at a person who already
existed after deduplication, with the role from the entry:

```json
[
 {"b2p_id": 116, "book_id": 1171, "person_id": 2107, "unified_id": "zech_paul",
  "display_name": "ZECH, Paul", "is_author": true, "sort_order": 1},
 {"b2p_id": 118, "book_id": 1171, "person_id": 1127, "unified_id": "kiessling_wolfgang",
  "display_name": "Kießling, Wolfgang", "is_editor": true, "sort_order": 1}
]
```

The people themselves are single rows in `people`, reached by
`unified_id`:

```json
{"person_id": 2107, "unified_id": "zech_paul", "family_name": "Zech", "given_names": "Paul"}
{"person_id": 1127, "unified_id": "kiessling_wolfgang", "family_name": "Kießling", "given_names": "Wolfgang"}
```

How those two rows came to be single rows — the two matching passes, the
surname blocking, the cases that needed a human — is `docs/entity-resolution.md`.

---

## 7. In the app

https://bibliopa.vercel.app/books/erstausgaben/1171

![The book in the app](4-screenshot_zech_admin.png)

**Datensatz original.** The block at the bottom shows the Word entry as it
stood, unchanged. It is there because my grandfather asked for it: he
wanted the record to look like it did "on his stick" — his catalogue lived
across several USB sticks, and he was not always certain which version he
had last edited. Keeping the original text visible next to the parsed
fields is what made the database trustworthy to him. It is also what makes
this trace possible at all: `book_admin.original_entry` is the only thing
that survives both runs unchanged, and it is what iteration 2 matched on.


---


# Working with an LLM: in the pipeline, and as a tool

Two different things happened in this project under the name "AI", and
they should be judged separately.

1. **A language model is a component of the pipeline.** Every catalogue
   entry was parsed into JSON by Claude through the Batch API, and person
   records were deduplicated the same way. That is prompt design,
   output validation and cost control, and it is data engineering.
2. **A language model was my teacher and, for the web app, my pair
   programmer.** I learned Python on this project. How much I delegated,
   how I kept control of what was delegated, and where that went wrong,
   is the second half of this page.

---

## 1. The model inside the pipeline

### What it does

Each of the 12,492 entries is free-form German text like this:

```
KERTESZ, Imre/ ESTERHAZY, Peter/SCHULZE, Ingo. Eine, zwei, noch eine
Geschichte/n. Berlin Verlag 2008. 94 S. OPbd.
```

The model returns one JSON object per entry with about thirty fields:
title, people by role, place, publisher, year, pages, binding
abbreviation and its expansion, edition, condition, copies, translation
and multi-volume structure, plus an administrative block. The full system
prompt is in [`pipeline/iteration-2/03_parse/parse_single_batch.py`](../pipeline/iteration-2/03_parse/parse_single_batch.py).

### What changed between the two runs

Iteration 1 asked the model for a `parsing_confidence` of high, medium or
low and a `needs_review` boolean. After the run, neither was usable:
"medium" told me nothing about *what* to check, and the model set
`needs_review` inconsistently.

Iteration 2 replaced both with six boolean flags. Each flag has a
definition, examples taken from iteration-1 output, and a rule that
`verification_notes` must explain any flag that is set.

| Flag | Set when | What the model may do |
|---|---|---|
| `is_reference` | the row is a cross-reference ("Siehe …") | stop parsing, fill nothing else |
| `corrected_by_api` | an obvious typo with one plausible fix | apply the fix, record the reasoning |
| `missing_person` | a role is named but the name is absent | parse the rest, flag |
| `multiple_editions` | more than one edition or conflicting copy counts | first-described edition becomes the record, the rest goes in notes |
| `api_concerned` | world knowledge contradicts the entry | change nothing, flag |
| `problematic_multi_volume` | volume structure cannot be parsed cleanly | record only the clear volumes |

The rule that matters most is at the end of the prompt:

> When in doubt, prefer flagging over correcting. A flagged record can be
> reviewed; a wrongly-corrected record is invisible.

The examples were chosen from real output, including one where the
model's correction would have been wrong: it wanted to change
`MICHELAGNIOLO BUONAROTI` to "Michelangelo", but "Michelagniolo" is a
legitimate historical variant. The actual typo was the single R in the
surname. That case is in the prompt as a caution.

### What was kept out of the prompt

- **Prices.** In iteration 1 the price was sent with the entry and came
  back parsed. In iteration 2 it is extracted with a regular expression
  before batching and merged back afterwards by `custom_id`. The model
  never sees it.
- **Name splitting.** The model returns `display_name` as one string per
  person. Splitting into family name, given names and particles is a
  separate stage, because doing both in one prompt produced output that
  could not be checked.
- **Topic.** Sent as context, never returned; it comes from the filename.

### Checking the output

- Every batch file's input ids are compared with the output ids after
  retrieval. This is how the 1,008 entries the API silently dropped were
  found, though only in August 2026, three months after the run.
  See [`data-quality.md`](data-quality.md).
- Two rows came back with no title and were rejected by the `NOT NULL`
  constraint at load time.
- Flags and notes are stored in `book_admin`. Showing them on the book
  page for logged-in users, as a review queue, was planned and is not
  built; review currently means querying the table.

### Cost

| Run | Model | Entries | Cost |
|---|---|---|---|
| Iteration 1 parse | `claude-sonnet-4-20250514` | 12,573 | about 200 € |
| Iteration 1 people, two passes | same | 17,722 rows, 255 batches | about 6 € |
| Iteration 2 parse | `claude-sonnet-4-6`, prompt cached | 12,492 | not recorded separately; system prompt cached |
| Iteration 2 people, clean + nopes | same | 7,817 + 1,223 | 57 batches |

Batch API, temperature 0, one request per entry, 25 entries per file.

---

## 2. The model as a working tool

### What I delegated and what I did not

| Done by me, with the model explaining | Delegated to the model, reviewed by me |
|---|---|
| every pipeline script in `pipeline/` | most of the React components in `frontend/src/components/` |
| the collation rule (kp is truth, p is prices only) | TypeScript wiring between form, API route and query |
| `composite_id` and `unified_id` design | Alembic migration boilerplate |
| the six-flag design and the prompt text | CSS from a written design brief |
| all SQL in `frontend/src/lib/queries/` | the `README.md` files in `pipeline/` (from my notes and the git history) |
| people matching in the notebooks | this documentation, from my drafts |
| deciding what to load, when, onto which branch | |

The split follows interest. I wanted to understand the data work line by
line and I did not want to spend the same effort on the web app. Of 279
commits, 96 touch `frontend/`.

### How I kept control

Delegating to a model is only safe if the instructions are written down
and enforced. Mine evolved from a paragraph pasted into each chat to a
set of rule files the tool reads on every session. The rules that did the
most work:

- **Teach, do not solve.** For pipeline work the model was not allowed to
  write code; it explained the mechanism and I wrote it. This was the
  point of the project.
- **One step, then stop.** No plans for the next five steps, no "while
  we're here". A step ends with my decision, not the model's.
- **Ask when unsure; do not guess about my data.** The model does not
  know the shape of `people_sorted` or why `books2people` has a
  `composite_id` column. If it needs to know, it asks one question.
- **Use my names.** Variable names, table names, German labels are not to
  be "improved".
- **Never delete.** Old files are moved to `archive/`, not removed.
- **Fresh session per task.** Long conversations drift.

These rules live in `CLAUDE.md` at the repo root and in a per-project
memory the tool maintains between sessions. Every violation I caught
became a new line in that memory.

### Where it went wrong, and what I learned from it

Two failures are worth recording because they are the kind an employer
should ask about.

**The model wrote code I could not debug.** Early on, when I let it write
matching logic, the result used comprehensions and nested structures I
did not yet read fluently. It worked until it did not, and at that point
I had no way in. The fix was the "teach, do not solve" rule: slower, and
the only way the code stayed mine.

**The model reasoned in circles instead of asking.** During the Splink
work I asked how to interpret a chart. The model's reasoning trace ran to
dozens of paragraphs, repeatedly noting that it needed information about
my data and repeatedly not asking for it, then proposing a fix anyway. I
went through the trace line by line, marked every place it should have
stopped, and turned that into a rule: a sentence like "I should ask
before proposing" in the model's reasoning must end the turn with the
question. Reviewing a model's reasoning, not only its answer, is now part
of how I work with one.

### What I would tell someone starting the same way

- The model is good at syntax and bad at knowing what your data looks
  like. Keep the second part yours.
- Write the rules down and keep them under version control. A rule that
  lives in chat history is not a rule.
- Delegate what you do not need to own. Own everything you will have to
  debug at eleven at night.


---

# Schema

PostgreSQL on Neon. The schema is built by `alembic upgrade head`
(24 migrations). The data migrations from iteration 1 are no-ops with a
pointer to `pipeline/iteration-1/07_load/`, so the chain builds an empty
database without the data files.

## Tables

| Table | One line |
|---|---|
| `topics` | 46 topics, `topic_normalised` is the URL slug; never truncated since the first load because ids were remapped by hand once |
| `books` | one row per catalogue entry; `book_id` serial, `composite_id` unique text from the pipeline, `is_active` integer for visibility levels, `is_removed` for soft delete |
| `book_admin` | one row per book: `original_entry` (the text as my grandfather wrote it), five of the six parser flags, `verification_notes`; the sixth, `is_reference`, is not stored because a reference produces no book row |
| `people` | one row per resolved person; `person_id` serial, `unified_id` unique text, name split into `family_name`, `given_names`, `name_prefix`, `name_particles`, `name_suffix`, `single_name`; `is_organisation` |
| `books2people` | one row per person per book with four role booleans (`is_author`, `is_editor`, `is_contributor`, `is_translator`) and `sort_order`; carries both `book_id`/`composite_id` and `person_id`/`unified_id` |
| `prices` | several per book; `imported_price` marks the ones from the documents, `source` and `date_added` for ones added in the app |
| `books2volumes` | volumes of multi-volume works: number, title, pages, notes |
| `users`, `sessions` | next-auth; roles admin, family, researcher, viewer |

Definitions as Python dicts: [`database/table_schemas.py`](../database/table_schemas.py).

## Two ids per record

`books` and `people` each carry a serial id and a text id. The serial id
is for joins and the app. The text id is for the pipeline: `composite_id`
encodes the topic and row position in the source document,
`unified_id` is a normalised name. `books2people` stores both pairs.

This is redundant on purpose. When the people table was accidentally
reloaded during iteration 1 and three sets of `person_id` values existed,
`unified_id` was what recovered the links. When the reload assigned new
`composite_id` values to 92% of books, `book_id` was what the app kept
working on.

## What changed between the iterations

| Change | Why |
|---|---|
| `books.isbn` removed | never going to be researched for a private collection |
| `books.is_active` added as integer, not boolean | so entries with certain parser flags can be held back from display, with room for levels (0 hidden, 1 visible, 2 visible but in a review queue) |
| `people.name_prefix`, `name_particles`, `name_suffix` split out | one field for all of them made sorting and conditional rendering impractical |
| `book_admin` flags replaced | out: `parsing_confidence`, `needs_review`, `topic_changed`, `price_changed`, `batch_id`; in: `corrected_by_api`, `missing_person`, `multiple_editions`, `api_concerned`, `problematic_multi_volume` |
| `people_variants` added, then dropped | held known spellings during the reload's matching step |
| German collation on sortable text columns | `pg_catalog."de-x-icu"` so ä sorts with a; lost in the reload and re-added twice (`6d4a826e1f97`, `b3f7d2c1a890`) |
| trigram indexes on `original_entry` | substring search in the app |
| foreign-key and visibility indexes | list queries were slow |

## The reload on a branch

The first version was live and in use when the reload happened. Neon
supports database branches, so the reload went onto a branch:

1. branch from production
2. truncate everything except `topics`
3. load books, people, related tables, `books2people` with `executemany`
   and `ON CONFLICT DO NOTHING`
4. reset each serial sequence to `MAX(id)` so rows added in the app do
   not collide
5. compare counts per topic against the documents
6. promote the branch

The load order matters: books first because they carry the ids, then
people, then the three related tables, then `books2people` last because
it references both.

## Known constraint gaps

- `books2people` has no unique constraint on `(book_id, person_id)`.
  20 rows violate the intended rule; the constraint waits for their merge.
- `books2people.unified_id` is text, not a foreign key to `people`, from
  when the people table was still changing.


---


# Entity resolution: from person mentions to 8,947 people

Two runs, two different starting counts: iteration 1 parsed 17,722 person
mentions; iteration 2 re-parsed everything and got 15,892. The 8,947
people in the database are the result of iteration 2.

The parser returns every person as they appear in the entry:
"ADORNO, Theodor W.", "ADORNO, Th. W." and "Adorno, Theodor W." are three
mentions of one person. Author search only works if the database knows
that. This page is what it took.

Two constraints shaped everything:

- **The link from each mention to its book must survive.** A mention
  carries the `composite_id` of its book. Any grouping that loses that
  link is useless.
- **The original spelling must survive too.** `display_name` keeps what my
  grandfather wrote; `unified_id` is the normalised key that groups
  spellings. Both are stored on every `books2people` row.

## Iteration 1: two API passes

Code: [`pipeline/iteration-1/05_people/`](../pipeline/iteration-1/05_people/).

**Pass 1, split.** 64 rows had no `family_name` and an " und " or " u. "
in the name: "Otto Abel u. Wilhelm Wattenbach" is two people. Sent in
3 batches, returned as separate people with a `sort_order`.

**Pass 2, group.** 17,702 rows, batched **by normalised surname** so that
every spelling of one name lands in the same request: 7,076 surname
groups, 252 batches of about 70 rows. The model returns a `unified_id`
per row and a `variants` list. Anything it was unsure about got
`unified_id: "oops"` for manual review, under 1%.

Batching by surname is the decision that made this work. A random batch
of 70 rows contains no duplicates to find; a surname batch contains all
of them.

Before the API passes there was a non-API attempt, `normalise_people.py`,
that grouped by normalised string with RapidFuzz. It found the easy cases
and stalled on abbreviations ("A. Schmidt" against "Anna Schmidt" against
"Schmidt, A.") and on transliterated Slavic names, where the same person
appears as Dostojewski, Dostojewskij and Dostoevsky. The notebooks under
`scripts/notebooks/` are that work.

Cost: about 6 €, 3h45.

## Iteration 2: match onto what exists

Code: [`pipeline/iteration-2/04_people/`](../pipeline/iteration-2/04_people/).

The reload produced 9,060 unique name spellings (15,892 mentions). The
database already held 7,817 people with their variants from iteration 1.
Deduplicating from scratch would have thrown that away, so:

| Step | What | Result |
|---|---|---|
| exact match | each new spelling against the existing variants | 5,595 of 9,060 matched (62%); 3,465 not matched |
| clean (operation A) | every existing person through the model once, to redistribute prefixes, particles and suffixes into the new columns | 7,817 people, 16 batches of 500 |
| nopes (operation B) | the 1,223 still-unmatched names, batched by surname, with the matching existing people sent as context; the model points at an existing person or creates a new one | 41 batches; see the note below on how 3,465 became 1,223 |
| reattach | put the book links back onto the resolved people | `people_nopes_reattach.py` |

**Not recorded: the step from 3,465 to 1,223.** The exact match left
3,465 spellings unmatched; operation B received 1,223. Its input file,
`scripts/notebooks/nopes_fixed.json`, was made by a step that is in none
of the saved scripts or notebooks, and `prep_unmatched()` in
`match_people2people.py` is an empty stub. These two counts should not be
used side by side until that step is reconstructed.

62% was the disappointing number. The other 38% were mostly spelling
variants the exact match could not see, which is what the nopes pass with
context was for. A temporary `people_variants` table held the known
spellings during this step and was dropped afterwards.

After the load, `books2people` was found incomplete; 1,441 and then 734
rows were added in June 2026 (`fix_missing/`). A few hundred books still
have no people rows.

## Splink: an unfinished experiment

Notebooks: `scripts/notebooks/16_0_lets_splink_existing people.ipynb`,
`16_1_lets_splink_this.ipynb`. Model: `splink_model.json`.

For the 1,008 re-parsed books and the remaining unmatched names I tried
[Splink](https://moj-analytical-services.github.io/splink/), a
probabilistic record-linkage library, with DuckDB as the backend,
comparing `family_name` and `given_names` with Jaro-Winkler levels and
blocking on each in turn for the EM training.

The first trained model was wrong, and the chart shows where:

![m and u probabilities per comparison level, first training](splink-m-u.png)

The left panel is the m probability: among record pairs that *are* the
same person, how often does each comparison level fire. For
`family_name`, "exact match" is near zero and "Jaro-Winkler ≥ 0.7" is
near 0.8. Read literally, that says two mentions of the same person
almost never share an exact surname, which is false for this data. The
consequence is in the match weights: an exact surname match carried a
large **negative** weight, so the model penalised the strongest evidence
it had.

The cause is in Splink's own training output: "parameter estimates cannot
be made for comparisons used in the blocking rules". Expectation
maximisation runs once per blocking rule and can only estimate the
comparisons that rule does not block on. So `family_name` was only ever
estimated in the pass blocked on the first letter of `given_names`. Within
a block of people who share a first initial, pairs that are the same
person and also share an exact surname are a small minority of all pairs,
and EM learned that minority as the m probability. That is a property of
the block, not of the data.

The fix (commit `36c7f02`, 2026-09-01) takes that level out of EM's
hands. The exact-match level on `family_name` is built with
`comparison_level_library` and its m probability is set to 0.9 and
locked:

```python
cll.ExactMatchLevel("family_name").configure(
    tf_adjustment_column="family_name",
    m_probability=0.9,
    fix_m_probability=True,
),
```

0.9 is a judgement, not an estimate: if two mentions are the same person,
the surname is written identically about nine times in ten in this data.
The term-frequency adjustment keeps a match on "Müller" worth less than a
match on "Dostojewski". The saved `splink_model.json` is the model after
this change. The prediction step on the unmatched names has not been run
with it yet.

## Open

- Run the fixed Splink model on the remaining unmatched names and the
  people of the 1,008 re-parsed books.
- A few hundred books with no people rows.
- 20 books where `books2people` holds the same person twice (editor and
  translator as two rows instead of one row with both flags); merge, then
  add `UNIQUE (book_id, person_id)`.
- An idea not started: link `people` to the Deutsche Nationalbibliothek's
  Gemeinsame Normdatei (GND) to get authority records for the people who
  have them.

---

# Data quality: the missing books

How 1,008 books went missing between the documents and the database, how
they were found, and what the count checks looked like.

## The symptom

In August 2026, three months after the reload, my grandfather could not
find books he knew were in the catalogue. The database held 10,919 books.
The documents had 12,614 rows. Some of that gap was expected; all of it
was not.

## The count chain

Every stage of iteration 2 writes a file keyed by `composite_id`, so
each stage can be counted and the sets compared. This is the whole
method: sets of ids, subtracted.

| Stage | Set | Count | Source |
|---|---|---|---|
| Word table rows | | 12,614 | `get_the_numbers.ipynb`, `book_counts_comparison.csv` |
| Extracted records | `raw` | 12,492 | one JSON per topic after `transform_docx.py` |
| Parsed records | `parsed` | 11,498 | `data/parsed/`; references still included |
| Parsed records marked `is_reference` | `references` | 565 | flag set by the model; all of them are inside `parsed` |
| Books in the database | `db` | 10,919 | export of 2026-08-07 |

Two differences, two different causes.

**12,614 − 12,492 = 122.** Rows that contain only a cross-reference to
another entry ("siehe Assmann") and produce no record. Expected, and
verified per topic: the difference is 0 for most topics and at most 14
(FRÜHES CHRISTENTUM, RELIGION ALLGEMEIN). Checked in
`book_counts_comparison.csv`.

**12,492 − 565 − 10,919 = 1,008.** Not expected. Computed as

```python
missing = raw - references - db      # sets of composite_id
len(missing)                          # 1008
```

in `10_found_them_maybe.ipynb`. The split of the 1,008 was recomputed on
2026-11-24 from the id sets the notebooks saved in `scripts/notebooks/`:

```python
len(raw - parsed)                     # 994 → never came back from the API
len(parsed - references - db)         # 14  → parsed as books, not in the database
len(db - parsed)                      # 0   → nothing in the database that wasn't parsed
```

So 1,008 = 994 lost at parsing + 14 lost between parsing and the
database. The load log records 2 books rejected for a null title (see
the table below); whether those are 2 of the 14 has not been checked.
The 14:

```
aegypten_46_2_3, biographie_0_1_27, buddhismus_48_2_3, fruehes_80_4_4,
judentum_195_8_9, mittelalter_105_5_7, oesterreich_268_11_13,
okkultismus_139_6_8, philosophie_364_15_24, philosophie_368_15_24,
renaissance_44_2_4, suchliste_38_2_3, wien_165_7_10, zeitgeschichte_38_2_4
```

For the 994, the Batch API had returned per-entry errors
inside batches whose overall status was "succeeded", and the retrieval
code skipped those entries without logging them.

## Why it took three months

The processing log for stage 03 records batch ids and their status, not
entry counts. A batch of 25 that came back with 22 results looked
finished. The check that would have caught it, comparing input ids with
output ids per batch, existed in iteration 1 (`06_validate`) but was not
carried into the reload. It was done by hand in the notebooks in August.

## What was done

- The 1,008 raw records were looked up by id, written to
  `data_reload/reparse_missing/missing_entries.json`, batched into 41
  files and re-parsed with the same prompt and model as the reload.
- Their people have not yet been matched, so they are not loaded. Loading
  books without people rows would put them in the same pile as the few
  hundred books already missing their `books2people` rows.

## The other known gaps

| Gap | Count | Status |
|---|---|---|
| Books with no `books2people` rows although the parse has people | a few hundred | open, `todos.md` |
| `books2people` rows holding the same person twice for one book | 20 | open; merge, then add `UNIQUE (book_id, person_id)` |
| Books rejected at load for a null title | 2 | logged in `pipeline/iteration-2/logs/book_loading_log.json` |
| Multi-person strings not split | 64 in iteration 1 | fixed by people pass 1 |

## What changed because of this

- Count per stage and per topic, and store the id sets. Totals hide the
  problem; per-topic differences of 0 are what make a difference of 14
  visible.
- A batch job's status is not the entry count. Compare ids in and out.
- The two-column table above, documents versus records per topic, is
  now the first thing produced after any extraction.
