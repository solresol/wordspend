# Status

Last updated: 2026-12-02

## 2026-12-02 readiness reconciliation; human review required

- Corrected the current work inventory, readiness summary, and remaining-book
  range against the existing manifests: Butler Books 1–10 contain 477 candidates,
  covering 6,266 Greek lines and 58,544 translation tokens. Earlier dated progress
  entries retain their historical totals. This is a documentation correction,
  not an increase in prepared or reviewed evidence.
- Verified all 20 candidate/worklist file checksums and row counts. All 477
  review rows have blank human-input fields, and all candidates and worklists
  remain paper-facing ineligible. The next evidence step requires an actual
  human to complete Book 1's 54 decisions, followed by import and adjudication
  using the commands in `docs/database-pipeline.md`.
- A bounded bibliography search did not establish Pope's publisher or link a
  physical printing to Gutenberg's text. The [provider title page](https://www.gutenberg.org/files/6130/6130-h/6130-h.htm)
  still supplies an edition year without a publisher; no registry claim changed.
- Both bibliography receipts and both translation provenance validators pass;
  the prepared-text selector selects two human-published texts, not reviewed
  alignments. Tests: 64 passed, 56 subtests passed, one PostgreSQL integration
  test skipped without a disposable database. No database writes, new queues,
  translation generation, or human decisions were made.

## 2026-11-25 bibliography audit coverage

- Added explicit `historical_publication_receipt_path` registry links for Butler
  and Pope. The standalone bibliography audit now requires a link for each
  historical edition date and validates linked files even when directory discovery
  cannot find them. Missing, shared, mismatched, unsafe, or unlinked receipts fail.
- Regression coverage reproduces deletion of one receipt while another remains
  valid, which previously let the audit silently report success with reduced
  coverage. No historical date, translation body, or human review was changed.
- Verified 64 tests and 56 subtests; the PostgreSQL integration test was skipped
  without a disposable database. Both cached receipts, both translation provenance
  validators, the two-source prepared selector, and `git diff --check` pass.
- The provider material checked still does not establish Pope's publisher.
  Physical printing fidelity and Butler transcription ancestry remain unresolved.
  All 477 local review rows still await human input; review/adjudication remains
  the paper-evidence blocker. No database writes or evidence promotion performed.


## 2026-11-18 Pope title-page receipt

- Added `data/bibliography/pope-pg6130-edition.json` for the existing cached
  title block (lines 36–49), recording exact text, SHA-256, bytes, translator,
  edition year, and original download provenance. The registry links the receipt.
- Extended the bibliography validator to support provider-transcribed title
  pages, cross-check their original download manifests and translator, and allow
  an explicitly unknown publisher. Existing Butler credit requirements remain.
- The provider returned HTTP 503 during this run; no fresh retrieval is claimed.
  Verification uses the original checksum-linked June 24 cache. Physical printing
  fidelity and Pope’s publisher remain unverified.
- Verified 59 tests and 53 subtests; the disposable database integration test
  was skipped because no test database was configured. Both bibliography receipts,
  both translation provenance validators, the two-source prepared-text selector,
  and `git diff --check` pass. No database writes or corpus-body edits were made.
- Human review/adjudication still blocks paper evidence; no decisions or
  eligibility flags were changed.


## 2026-11-11 bibliography receipt verification

- Added `scripts/validate_bibliography_receipts.py` to check the Butler archived
  edition-credit receipt against cached bytes/SHA-256, exact credit passage and
  inclusive line bounds, retrieval provenance, and registry edition date/URL.
- Stored the exact credit passage in the existing receipt so location drift is
  detectable. Missing cache, altered bytes, malformed receipts and mismatched
  registry links fail closed. This is a local audit command; it does not add a
  nightly dependency on the separately cached bibliography download.
- Verified 56 tests and 45 subtests with `uv run --with pytest pytest -q tests`;
  the database integration test was skipped (no disposable database configured).
  The live cached receipt, both translation provenance validators, two-source
  prepared-text selector, and `git diff --check` pass. No database writes made.
- Physical-printing fidelity, Pope's publisher and anonymous Butler transcription
  ancestry remain unresolved. No translation body, review decision or eligibility
  flag was changed; human review/adjudication still blocks paper evidence.

## 2026-11-04 Butler edition provenance

- Recovered the archived Gutenberg eBook 2199 production credit identifying
  scans of the Longmans, Green & Co. 1898 edition, credited to Norm Wolcott,
  and Jim Tinsley's editing from an anonymous online transcription.
- Recorded 1898 as the provider-credited scan edition with citation, archive
  URL, raw checksum and line location. The provider release stays 2000-06-01.
  The retrieval receipt is in data/bibliography/butler-pg2199-edition.json;
  its raw download is cached separately from corpus translation inputs.
- This is provider testimony about the scan source, not verification of a
  physical printing or exact fidelity of the current revised digital text.
  Anonymous transcription ancestry and Pope's publisher remain unresolved.
- Verified the cached receipt hash/byte count, credit line location, and registry
  cross-links; both provenance validators and two-source selection pass.
  All 44 tests and 25 subtests pass with a disposable PostgreSQL database,
  including date persistence, eligibility gates, and the shell pipeline.
  Used uv run --with pytest pytest -q tests: the newly pulled routing tests
  require pytest, which is not in the locked dependencies. The initial
  unittest run passed integration but failed importing that test module.
- Removed the disposable database. Read-only production checks show zero
  entered reviews and zero paper-facing segments. No production writes made.
- No translation bodies, review decisions, or eligibility flags were changed.
  Human review and adjudication remain necessary for paper-facing segments.

## 2026-10-28 edition-date provenance

- Recorded Pope's provider-transcribed 1899 edition date, citation, source URL,
  and cached title-block location/SHA-256 in the translation registry. The
  provider release date remains 2004-07-01. The physical printing and publisher
  remain unverified; Butler's underlying edition date remains blank.
- Historical-date validation now accepts a year without fabricated month/day
  precision and requires a citation, valid HTTP(S) source URL, and explicit
  edition scope. Translation first-publication dates cannot substitute for
  edition dates.
- Confirmed the citation against the cached raw text and live provider text.
  Both provenance validators and the two-source prepared-text selector pass.
- All 37 tests pass, including disposable PostgreSQL staging, date/citation
  persistence, idempotency, review/adjudication gates, and the shell pipeline.
  The test database used `template0` because `template1` has an unrelated
  collation-version mismatch; no cluster maintenance was performed.
- No text bodies, alignments, rights statuses, or human reviews were changed.
  A read-only live database check still reports zero entered reviews and zero
  paper-facing segments. Human review/adjudication remains the evidence blocker.

## Current state

The current checkout began as the initial commit with only `README.md`.
`TODO.md`, `docs/status.md`, `docs/translation-policy.md`, and `docs/works.md`
were absent, so this run added the minimal project surfaces needed to track
paper-facing translation provenance.

## 2026-06-03 progress

- Added `data/translation_sources.csv` with one prepared human-published source:
  Project Gutenberg eBook #2199, Homer, *The Iliad*, translated into English by
  Samuel Butler.
- Recorded the target language, translator, edition, publication date, catalog
  URL, plain-text download URL, rights status, rights basis, and machine/human
  status for that source.
- Added `scripts/validate_translation_sources.py` to validate registry shape and
  block machine or unclear rows from being marked paper-facing.

## 2026-06-10 progress

- Restored the minimal provenance registry surfaces into this checkout from the
  archived sparse-worktree snapshot, because `origin/main` still only contained
  `README.md`.
- Added `scripts/fetch_translation_sources.py` to fetch validated plain-text
  rows into `data/raw/translations/` and write
  `data/raw/translation_downloads.csv` with bytes, SHA-256, retrieval time,
  HTTP last-modified time, rights status, machine/human status, and raw-text
  stage.
- Downloaded the Butler *Iliad* Project Gutenberg text as raw provider text.

## 2026-06-17 progress

- Restored the June 10 provenance/fetch scaffold into this checkout from the
  archived sparse-worktree snapshot, because `origin/main` still only contained
  `README.md`.
- Added `data/text_preparation_rules.csv` to declare the source-specific body
  boundary markers for the Project Gutenberg Butler *Iliad* text.
- Added `scripts/prepare_translation_texts.py` to verify the raw checksum,
  strip Project Gutenberg title/contents/license material, and write prepared
  translation-body checksum provenance.
- Prepared `data/prepared/translations/homer-iliad-en-butler-pg2199.txt` from
  raw lines 77-14591, leaving the raw provider text unchanged.

## 2026-06-24 progress

- Added a second metadata-complete, human-published source for the same work:
  Project Gutenberg eBook #6130, Homer, *The Iliad*, translated into English by
  Alexander Pope.
- Recorded its target language, translator, edition, publication date, catalog
  URL, plain-text download URL, rights status, rights basis, and machine/human
  status in `data/translation_sources.csv`.
- Added source-specific preparation boundaries that start after the Buckley
  introduction and Pope preface and stop before the concluding note, notes, and
  Project Gutenberg license.
- Made the fetcher retry transient incomplete reads observed while retrieving
  the larger Project Gutenberg plain-text file.

## 2026-07-01 progress

- Added `scripts/validate_prepared_translation_texts.py` as a reusable
  prepared-text manifest gate for paper-facing analysis.
- The validator checks that prepared manifest rows match the source registry,
  raw and prepared checksum provenance matches the files on disk, and
  paper-facing prepared rows have `text_stage=prepared_translation_body`,
  `front_back_matter_status=stripped`, `machine_human_status=human_published`,
  and a publication-usable rights status.

## 2026-07-08 progress

- Added `wordspend/prepared_texts.py` as the reusable prepared-text manifest
  filter for paper-facing work.
- Added `scripts/select_paper_facing_translation_texts.py`, which runs the
  prepared-text validator first and then writes the selected paper-facing rows
  to `build/paper-facing/prepared_translation_texts.csv`.
- Verified the selector against the current corpus: it validated 2 prepared
  translation rows and selected the 2 human-published, publication-usable,
  stripped *Iliad* prepared texts by Samuel Butler and Alexander Pope.

## 2026-07-15 progress

- Added an explicit tokenization stage for the validated paper-facing prepared
  texts. It records the tokenizer ID, source prepared-text checksum, token-table
  checksum, token count, character offsets, and line locations.
- The tokenizer accepts only configured alphabetic, space-delimited language
  profiles; languages such as Classical Chinese fail closed until a suitable
  segmenter and version are configured.
- Tokenization remains a corpus-preparation output. It does not create aligned
  source-target segments or paper-facing residual claims.

## 2026-07-22 progress

- Added `data/source_editions.csv` with a provenance-complete Ancient Greek
  *Iliad*: Monro and Allen's *Homeri Opera*, third edition, volumes 1-2,
  published 1908-1920 and supplied as TEI XML by the Perseus Project.
- Recorded the CTS edition URN, editors, publication details, catalog URL,
  commit-pinned download URL, CC BY-SA 4.0 rights basis, and
  `human_edited_published` / paper-facing status.
- Added `scripts/import_source_editions.py` and reusable validation/extraction
  code in `wordspend/source_editions.py`. The importer preserves the raw XML
  checksum and writes deterministic, NFC-normalized `book.line` records.
- Prepared all 24 books as 15,687 unique line records, with raw and prepared
  SHA-256 provenance in `data/prepared/source_editions.csv`; four TEI
  editorial-deletion lines are retained but explicitly flagged.

## 2026-07-29 progress

- Added `data/translation_book_rules.csv` with an explicit Butler rule: identify
  the 24 canonical `BOOK` headings and skip the single Project Gutenberg
  editorial summary paragraph after each heading.
- Added `wordspend/book_alignment.py` and
  `scripts/prepare_book_alignments.py` to validate upstream prepared-text
  provenance, extract deterministic book bodies, and retain prepared-text
  character and line offsets plus per-book SHA-256 checksums.
- Prepared 24 Butler translation-book rows containing 153,268 translation
  tokens, with a checksum-linked summary in
  `data/prepared/translation_books.csv`.
- Recorded 24 structural Greek-to-English book alignments in
  `data/prepared/book_alignments.csv`. Each carries the Greek edition and
  translation checksums, source reference range, source editorial-deletion
  count, target checksum and token count, rights and human/editorial statuses,
  and an explicit restriction to book-length analysis.

## 2026-08-05 progress

- Extended translation-book rules with an explicit internal-paratext policy
  and carried that policy plus excluded-paragraph counts into the generated
  book and alignment manifests.
- Added Pope's reviewed rule: skip the argument label, argument title, and
  prose synopsis at the start of each book, then remove internal Gutenberg
  illustration paragraphs together with wrapped caption lines.
- Prepared all 24 Pope book bodies with 146,800 translation tokens, removing
  71 illustration/caption paragraphs, and recorded 24 checksum-linked
  structural alignments to the Monro and Allen Greek source books.
- Verified that the generated Pope bodies contain no argument headings or
  Gutenberg illustration markers. The alignments remain explicitly limited to
  book-length use and do not support lexical residual claims.

## 2026-08-12 progress

- Added a deterministic fine-alignment candidate generator and a Butler Book 1
  pilot review queue containing 54 translation paragraphs with whole-book
  token spans provisionally paired to contiguous Greek line ranges.
- The queue covers every one of the 611 prepared Greek Book 1 lines exactly
  once and all 5,835 Butler Book 1 tokens. Candidate rows retain both texts,
  source and translation checksums, stable references, and token/character
  offsets for review.
- The proportional allocation is a navigation aid rather than a semantic
  alignment. Every row is recorded as `machine_proposed_unreviewed`,
  `review_status=pending_human_review`, `paper_facing_eligible=no`, and
  `analysis_status=excluded_until_human_review`.

## 2026-08-19 progress

- Added a deterministic review-worklist generator for the Butler Book 1
  fine-alignment candidates. It verifies the candidate file against the
  checksum and row count in its summary before preparing review material and
  refuses to overwrite entered human review data.
- Prepared 54 checksum-linked worklist rows with proposed Greek ranges and both
  Greek and English text visible to the reviewer. Decision, reviewed-range,
  reviewer, review-date, and notes fields are all blank.
- Recorded a checksum-linked worklist summary with zero completed reviews. All
  rows remain `paper_facing_eligible=no` and
  `analysis_status=excluded_until_completed_review`; this run made no human
  alignment decisions and promoted no candidate evidence.

## 2026-08-26 progress

- Added a completed-review import gate for the Butler Book 1 worklist. It checks
  the candidate and source-edition checksums, reconstructs the known blank
  worklist baseline, and rejects changes to immutable candidate material.
- The gate accepts only explicit `accept_proposed_range` or
  `adjust_source_range` decisions with identified reviewers and timezone-aware
  timestamps. Adjusted ranges require notes, and all imported ranges must cover
  the complete source book in order with no gaps or overlaps.
- Successful imports reconstruct Greek text from the checksum-verified source
  edition and remain `paper_facing_eligible=no` with
  `analysis_status=excluded_until_adjudication`. The current 54-row worklist is
  still blank and is rejected by the gate; no reviewed evidence was created.

## 2026-09-02 progress

- Extended the existing Butler fine-alignment preparation to Book 2, using the
  published Project Gutenberg translation and checksum-verified Monro and Allen
  source edition already in the corpus.
- Prepared 83 machine-proposed segments covering all 877 Greek Book 2 lines and
  all 7,945 Butler Book 2 tokens. Each row retains source and target text,
  offsets, references, and upstream checksums.
- Prepared a checksum-linked 83-row human-review worklist with every decision,
  reviewed range, reviewer, timestamp, and note field blank. All candidate and
  worklist rows remain paper-facing ineligible and excluded from analysis; no
  human alignment decision or translation was generated.

## 2026-09-09 progress

- Extended the existing Butler fine-alignment preparation to Book 3, using the
  published Project Gutenberg translation and checksum-verified Monro and Allen
  source edition already in the corpus.
- Prepared 41 machine-proposed segments covering all 461 Greek Book 3 lines and
  all 4,040 Butler Book 3 tokens. Each row retains source and target text,
  offsets, references, and upstream checksums.
- Prepared a checksum-linked 41-row human-review worklist with every decision,
  reviewed range, reviewer, timestamp, and note field blank. All candidate and
  worklist rows remain paper-facing ineligible and excluded from analysis.
- Verified exact ordered source-line and target-token coverage, byte-identical
  regeneration, blank-worklist rejection without a reviewed output, both
  translation provenance validators, the two-source paper-facing selector,
  and all 30 local unit tests.

## 2026-09-16 progress

- Extended the existing Butler fine-alignment preparation to Book 4, using the
  published Project Gutenberg translation and checksum-verified Monro and Allen
  source edition already in the corpus.
- Prepared 39 machine-proposed segments covering all 544 Greek Book 4 lines and
  all 5,048 Butler Book 4 tokens. Each row retains source and target text,
  offsets, references, and upstream checksums.
- Prepared a checksum-linked 39-row human-review worklist with every decision,
  reviewed range, reviewer, timestamp, and note field blank. All candidate and
  worklist rows remain paper-facing ineligible and excluded from analysis.
- Verified exact ordered source-line and target-token coverage, text spans and
  checksum links, byte-identical regeneration, blank-worklist rejection without
  a reviewed output, both translation provenance validators, the two-source
  paper-facing selector, and all 30 local unit tests.
- Books 1–4 now have 217 candidate and pending-review rows covering 2,493 Greek
  lines and 22,868 published translation tokens. No translation or human review
  decision was generated.

## 2026-09-23 progress

- Extended the existing Butler fine-alignment preparation to Book 5, using the
  published Project Gutenberg translation and checksum-verified Monro and Allen
  source edition already in the corpus.
- Prepared 67 machine-proposed segments covering all 909 Greek Book 5 lines and
  all 8,590 Butler Book 5 tokens. Each row retains source and target text,
  offsets, references, and upstream checksums.
- Prepared a checksum-linked 67-row human-review worklist with every decision,
  reviewed range, reviewer, timestamp, and note field blank. All candidate and
  worklist rows remain paper-facing ineligible and excluded from analysis.
- Verified exact ordered source-line and target-token coverage, text spans and
  checksum links, byte-identical regeneration, blank-worklist rejection without
  a reviewed output, both translation provenance validators, the two-source
  paper-facing selector, and all 30 local unit tests.
- Books 1–5 now have 284 candidate and pending-review rows covering 3,402 Greek
  lines and 31,458 published translation tokens. No translation or human review
  decision was generated.

## 2026-09-30 progress

- Extended the existing Butler fine-alignment preparation to Book 6, using the
  published Project Gutenberg translation and checksum-verified Monro and Allen
  source edition already in the corpus.
- Prepared 35 machine-proposed segments covering all 529 Greek Book 6 lines and
  all 4,984 Butler Book 6 tokens. Each row retains source and target text,
  offsets, references, and upstream checksums.
- Prepared a checksum-linked 35-row human-review worklist with every decision,
  reviewed range, reviewer, timestamp, and note field blank. All candidate and
  worklist rows remain paper-facing ineligible and excluded from analysis.
- Verified exact ordered source-line and target-token coverage, text spans and
  checksum links, byte-identical regeneration, blank-worklist rejection without
  a reviewed output, both translation provenance validators, the two-source
  paper-facing selector, and all 30 local unit tests.
- Books 1–6 now have 319 candidate and pending-review rows covering 3,931 Greek
  lines and 36,442 published translation tokens. No translation or human review
  decision was generated.

## 2026-10-07 progress

- Extended the existing Butler fine-alignment preparation to Book 7, using the
  published Project Gutenberg translation and checksum-verified Monro and Allen
  source edition already in the corpus.
- Prepared 35 machine-proposed segments covering all 482 Greek Book 7 lines and
  all 4,400 Butler Book 7 tokens. Each row retains source and target text,
  offsets, references, and upstream checksums.
- Prepared a checksum-linked 35-row human-review worklist with every decision,
  reviewed range, reviewer, timestamp, and note field blank. All candidate and
  worklist rows remain paper-facing ineligible and excluded from analysis.
- Verified exact ordered source-line and target-token coverage, text spans and
  checksum links, byte-identical regeneration, blank-worklist rejection without
  a reviewed output, both translation provenance validators, the two-source
  paper-facing selector, and all 30 local unit tests.
- Books 1–7 now have 354 candidate and pending-review rows covering 4,413 Greek
  lines and 40,842 published translation tokens. No translation or human review
  decision was generated.

## 2026-10-14 progress

- Extended the existing Butler fine-alignment preparation to Book 8, using the
  published Project Gutenberg translation and checksum-verified Monro and Allen
  source edition already in the corpus.
- Prepared 41 machine-proposed segments covering all 565 Greek Book 8 lines and
  all 5,289 Butler Book 8 tokens. Each row retains source and target text,
  offsets, references, and upstream checksums.
- Prepared a checksum-linked 41-row human-review worklist with every decision,
  reviewed range, reviewer, timestamp, and note field blank. All candidate and
  worklist rows remain paper-facing ineligible and excluded from analysis.
- Verified exact ordered source-line and target-token coverage, text spans and
  checksum links, byte-identical regeneration, blank-worklist rejection without
  a reviewed output, both translation provenance validators, the two-source
  paper-facing selector, and all 30 local unit tests.
- Books 1–8 now have 395 candidate and pending-review rows covering 4,978 Greek
  lines and 46,131 published translation tokens. No translation or human review
  decision was generated.

## 2026-10-21 progress

- Extended the existing Butler fine-alignment preparation to Book 9, using the
  published Project Gutenberg translation and checksum-verified Monro and Allen
  source edition already in the corpus.
- Prepared 34 machine-proposed segments covering all 709 Greek Book 9 lines and
  all 6,895 Butler Book 9 tokens. Each row retains source and target text,
  offsets, references, and upstream checksums.
- Prepared a checksum-linked 34-row human-review worklist with every decision,
  reviewed range, reviewer, timestamp, and note field blank. All candidate and
  worklist rows remain paper-facing ineligible and excluded from analysis.
- Verified exact ordered source-line and target-token coverage, text spans and
  checksum links, byte-identical regeneration, blank-worklist rejection without
  a reviewed output, both translation provenance validators, the two-source
  paper-facing selector, and all 30 local unit tests.
- Books 1–9 now have 429 candidate and pending-review rows covering 5,687 Greek
  lines and 53,026 published translation tokens. No translation or human review
  decision was generated.

## Paper-facing readiness

There are two metadata-complete, paper-facing-eligible translation rows for the
same work. Their raw provider texts have been fetched and checksum-recorded,
and prepared translation-body texts with front/back matter stripped are
available behind local validation and selection gates. A provenance-complete,
open-licensed, human-edited Ancient Greek source edition is prepared as a
checksum-linked line table. Both translations are now structurally aligned to
that edition at book level under explicit paratext rules. Butler Books 1–10
also have unreviewed, explicitly analysis-excluded candidate queues for finer
alignment and checksum-linked pending human-review worklists. No reviewed
source-line-to-translation alignment or lexical residual analysis is
paper-ready. A fail-closed import gate is ready for completed review decisions,
but it cannot create an imported artifact until a human worksheet is complete.

## Blocked or pending

- Lexical comparative claims still need an explicit, reviewable finer alignment
  between the prepared Greek `book.line` rows and Butler translation tokens.
  The Butler Books 1–10 worklists still need human decisions and
  adjudication; the validated import gate is prepared but has no completed
  decisions to import. Books 11–24 still need candidate queues and review.
- Pope likewise needs a finer reviewed Greek-line-to-translation-token
  alignment before lexical comparative claims.
- The English translation rights status is recorded for the United States; use
  outside the United States needs jurisdiction-specific review. The Perseus
  source edition is recorded under CC BY-SA 4.0 and must retain attribution and
  share-alike terms when redistributed.

## 2026-10-22 local automation migration and trial

- Paused `wordspend-todo-progress` on udara and enabled the same weekly
  Wednesday 10:00 schedule in the local Codex app, retaining GPT-6 Astra
  with high reasoning effort. The prompt enters the repository root because
  the registered local project path points inside the Python package.
- Pulled `origin/main` through `60a87b8` and installed locked dependencies
  with `uv sync`. The TODO/provenance workflow requires no database credentials;
  its inputs and prepared source tables are already available locally.
  The separate nightly PostgreSQL/site pipeline remains on raksasa.
- Manually exercised the automation's next coherent TODO increment: Butler
  Book 10 now has 48 checksum-linked machine proposals covering all 579 Greek
  lines and 5,518 published translation tokens, plus a blank review worklist.
  Books 1–10 total 477 candidates, 6,266 Greek lines, and 58,544 target tokens.
- Verified 30 unit tests, both provenance validators, paper-facing selection,
  byte-identical regeneration, checksum links, source coverage and text, target
  spans, blank review fields, and rejection of the incomplete review worksheet.
  All new rows remain paper-facing ineligible and excluded from analysis.
- Human review/adjudication, Butler Books 11–24, and Pope fine alignment remain
  pending. This trial executed the workflow manually; the next scheduled app
  invocation has not yet occurred.

## 2026-10-22 database and pipeline audit

- Confirmed that this machine is raksasa and that both `gregb` and the
  `wordspend` service account can connect locally without database passwords.
- Verified a read-only analysis/site build against the live database and the
  complete pipeline against a disposable corpus snapshot, including analysis
  persistence and rsync into a local test directory. Production was unchanged.
- Reconciled repository preparation with PostgreSQL: two published Iliad
  translations, 15,687 Greek lines, 48 book pairs, and 477 unreviewed candidates
  remain file-only; PostgreSQL contains only 3,170 Pausanias bootstrap passages.
- Verified 23 manifest checksums, all ten candidate queues' coverage/text spans,
  30 unit tests, and both translation provenance validators. No human review
  decisions have been entered.
- Found no database ingestion for the new corpus and no paper-facing gate in
  database analysis. The nightly worker has no `.git` directory and uses a
  May-era copied application tree. Updated TODO priorities to address these
  integration gaps before extending blank review queues.
- Recorded the complete findings, maintenance warnings, and reproducible
  evidence in `docs/database-audit-2026-10-22.md` and its companion notebook.

## 2026-10-24 database integration and production repair

- Implemented and imported the published corpus into PostgreSQL staging:
  two translation records, one Greek source edition, 15,687 source lines,
  48 translation books, 48 structural book pairs, 477 candidates, and 477
  pending review records. Repeated imports reuse the existing snapshot.
- Added default paper-facing eligibility checks shared by CSV and database
  analysis. Database selection additionally requires current reviewed artifacts
  and adjudication receipts. Bootstrap analysis is explicitly selected and
  labelled; CSV row numbers cannot be saved as database segment identities.
- Connected completed worksheets to normalized reviewed staging and added
  export/import of checksum-linked human adjudication decisions. Partial books,
  stale hashes, invalid timestamps, and older adjudication replays are rejected.
  A whole approved book can be promoted; rejection withdraws it. No real human
  decisions were generated or promoted. Paper-facing eligible segments remain 0.
- Added tracked migrations, analysis run keys to prevent repeated identical
  persistence, and source-revision/build/deployment status records.
- First activated the replacement Git checkout at `192466a`, retaining
  `/home/wordspend/wordspend.pre-integration-20261024`. The 04:35 cron explicitly
  selects bootstrap mode. Git pull now happens before Python/dependency loading
  and failures stop the job. The site reports preparation and review progress.
- Took a restricted PostgreSQL backup, rebuilt indexes concurrently, then
  refreshed the database collation version. Recorded/actual versions both read
  2.43; no invalid indexes were found.
- Passed 34 tests including a guarded disposable-PostgreSQL integration test,
  complete shell-pipeline runs, idempotency checks, deployment failure tracking,
  synthetic review/adjudication/rejection, and stale-provenance exclusion.
  Both provenance validators and the explicit bootstrap CSV example passed.
- Historical publication dates are now distinct from provider release dates.
  Unknown historical dates remain blank rather than treating Gutenberg's 2000
  and 2004 releases as historical translation dates. See
  `docs/database-pipeline.md` for operating and review commands.
