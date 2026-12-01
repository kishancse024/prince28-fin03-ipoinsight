# Engineering notes: IPOInsight

## D03 · PostgreSQL

### Migrations (upgrade, downgrade, upgrade)

```text
paste the output of:
INFO  [alembic.runtime.migration] Context impl PostgresqlImpl.
INFO  [alembic.runtime.migration] Will assume transactional DDL.
INFO  [alembic.runtime.migration] Running downgrade 7eff8a56024e -> 8dcaa58b7199, add gin index on metadata
INFO  [alembic.runtime.migration] Context impl PostgresqlImpl.
INFO  [alembic.runtime.migration] Will assume transactional DDL.
8dcaa58b7199
INFO  [alembic.runtime.migration] Context impl PostgresqlImpl.
INFO  [alembic.runtime.migration] Will assume transactional DDL.
INFO  [alembic.runtime.migration] Running upgrade 8dcaa58b7199 -> 7eff8a56024e, add gin index on metadata
8dcaa58b7199 -> 7eff8a56024e (head), add gin index on metadata
<base> -> 8dcaa58b7199, create documents and pages
```

### The loader is idempotent

```text
run 1: records=20 inserted=20 updated=0 unchanged=0

run 2: records=20 inserted=0 updated=0 unchanged=20

run 3 (after editing one record): records=20 inserted=0 updated=1 unchanged=19
```

### EXPLAIN for ?company=VALUE

```text
-- 1) What the planner chooses on its own:
Seq Scan on documents  (cost=0.00..2.25 rows=1 width=36) (actual time=1.409..1.410 rows=1.00 loops=1)
  Filter: (metadata @> '{"company": "Oravel Stays Limited (OYO)"}'::jsonb)
  Rows Removed by Filter: 19
  Buffers: shared read=2 dirtied=2
Planning:
  Buffers: shared hit=118 read=8 dirtied=1
Planning Time: 6.282 ms
Execution Time: 1.445 ms

-- 2) Seq scan switched off, to prove the index can be used:
Bitmap Heap Scan on documents  (cost=8.54..12.56 rows=1 width=36) (actual time=1.155..1.157 rows=1.00 loops=1)
  Recheck Cond: (metadata @> '{"company": "Oravel Stays Limited (OYO)"}'::jsonb)
  Heap Blocks: exact=1
  Buffers: shared hit=2 read=1
  ->  Bitmap Index Scan on ix_documents_metadata_gin  (cost=0.00..8.54 rows=1 width=0) (actual time=1.106..1.106 rows=1.00 loops=1)
        Index Cond: (metadata @> '{"company": "Oravel Stays Limited (OYO)"}'::jsonb)
        Index Searches: 1
        Buffers: shared hit=1 read=1
Planning:
  Buffers: shared hit=1
Planning Time: 0.092 ms
Execution Time: 1.210 ms
```

**Why did the planner choose a Seq Scan on my table? (2 lines, your own words)**

The query planner chose a sequential scan because the table contains very few rows (only 20 records), making a full table scan faster than reading through a GIN index.

Additionally, when a table is extremely small, the overhead of looking up index pages outweighs the cost of reading the entire table sequentially.

**When would it switch to the GIN index? (1 line)**

It will switch to the GIN index once the table grows large enough that filtering out rows sequentially becomes more expensive than index traversal.



## D04 · Docker, Compose and tests

### The image

```text
paste the output of: docker images ipoinsight:dev
IMAGE            ID             DISK USAGE   CONTENT SIZE   EXTRA
ipoinsight:dev   d1df031f07f2        300MB           70MB
paste the output of: docker run --rm ipoinsight:dev id
uid=999(app) gid=999(app) groups=999(app)
```

- Size: 300MB (target: under 400 MB)
- First build: ___ s. After changing one line of code: ___ s.
- Which step said CACHED, and why? (1 line, your own words)

### The stack

```text
paste the output of: docker compose ps -a
NAME                   IMAGE                    COMMAND                  SERVICE   CREATED          STATUS                             PORTS
ipoinsight-api-1       ipoinsight-api           "sh -c 'exec uvicorn…"   api       46 seconds ago   Up 11 seconds (health: starting)   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
ipoinsight-db-1        pgvector/pgvector:pg17   "docker-entrypoint.s…"   db        55 seconds ago   Up 41 seconds (healthy)            0.0.0.0:5433->5432/tcp, [::]:5433->5432/tcp
ipoinsight-migrate-1   ipoinsight-migrate       "sh -c 'alembic upgr…"   migrate   48 seconds ago   Exited (0) 14 seconds ago
ipoinsight-redis-1     redis:7-alpine           "docker-entrypoint.s…"   redis     55 seconds ago   Up 42 seconds (healthy)            0.0.0.0:6379->6379/tcp, [::]:6379->6379/tcp
paste the last line of: docker compose logs migrate   (first up, then after down + up)
migrate-1  | records=20 inserted=20 updated=0 unchanged=0
```

### Breaking the database on purpose

```text
db stopped:  /health → {"status":"ok","app":"ipoinsight","env":"local"}
db stopped:  /ready  → {"status":"not_ready","checks":{"database":false}}
db started:  /ready  → {"status":"ready","checks":{"database":true}}
```

Why should a load balancer stop sending traffic here but not restart the app? (2 lines)
The readiness check indicates whether the application can serve requests, including whether its database dependency is available. If the database is down, the load balancer should temporarily stop routing traffic to the application. The application itself should remain running so it can recover when the database becomes available.

### Tests and coverage

```text
uv run poe test              → 16 passed in 6.32s
uv run poe test-integration  → 7 passed in 23.40s
coverage TOTAL, unit only    → 254     36     26      2    83%
coverage TOTAL, with integration tests → TOTAL                                254     36     26      2    83%

9 files skipped due to complete coverage.
16 passed, 7 skipped in 25.80s
```

Two files or lines my coverage report says are never run, and whether they matter: (2 lines)


src/ipoinsight/db/repository.py — 27% coverage. Important because database repository operations may not be tested.

src/ipoinsight/api/deps.py — 64% coverage. Important if the missed lines handle authentication, authorization, or database dependencies.

## D05 · CI/CD and going live

- Live URL: (paste)
- CI run for pull request 1: https://github.com/kishancse024/prince28-fin03-ipoinsight/actions (paste the run link)
- First deploy that ran by itself: (paste the CD run link)
- Merge clicked at __:__ → "Smoke test passed" at __:__ → lead time: ___ min

### Smoke test output from that CD run

```text
ok   /health -> 200, version 532724f37c6631db27e54698faf1fd940867c3f1
ok   /ready -> 200 {'status': 'ready', 'checks': {'database': True}}
ok   /v1/documents?limit=1 -> 200
Smoke test passed
```

### Rollback drill

- Rolled back to sha a15ad7909e4051e8fd92ba8fb7cc6832f0789b44 : started __:__, smoke passed __:__ (___ min)
- Rolled forward to sha 2c082f77d94f27652d393d3f5eb63ffe12d7b1cb  : ___ min
- During the rollback, the database stayed on the newer schema. Why is that safe here? (2 lines)

### Where my secrets live

- Neon string: GitHub Secret DATABASE_URL + Render environment. Not in Git, not in the image.
- Render deploy hook: GitHub Secret RENDER_DEPLOY_HOOK only.

### Monitoring

- UptimeRobot checks /health every 5 minutes; alerts go to my email.
- One thing that would make my live app faster on its first request: (1 line)


## D06 · Collecting the corpus

- Start target: 10 offer documents (about 4,000 pages)
- Collected today: 8 files measured in CAPACITY.md (10 fetched in manifest), 3,360 pages, 78.3 MB (from DATASET.md / CAPACITY.md)
- Doors used: URL list

### Licence check

| Source | Licence or terms, in my words | May I show full text in answers? |
|---|---|---|
| `sebi-gov-in` | Public offer documents and filings hosted by SEBI for public disclosure; cite page numbers and keep source attribution. | Short cited excerpts/summaries are fine for Q&A; avoid reproducing full filings and stick to page-cited snippets per project terms. |
| `bseindia-com` | Public DRHP offer document hosted on BSE's corporate filing portal; cite page numbers. | Same—use cited excerpts/answers rather than reproducing full documents. |
| `bofa-com` | Publicly linked DRHP PDF hosted by a book-running lead manager; cite page numbers. | Same—use cited excerpts/answers rather than reproducing full documents. |

### robots.txt

- Site: `investmentbank.kotak.com`. Its robots.txt says (2 lines): User-agent: *
Allow: /

Sitemap: https://investmentbank.kotak.com/sitemap/sitemap.xml
- Was anything blocked for my bot? Yes—`https://investmentbank.kotak.com/downloads/honasa-consumer-limited-DRHP.pdf` was blocked by `robots.txt`. I respected the block and swapped to a SEBI filing page (`https://www.sebi.gov.in/filings/public-issues/dec-2022/honasa-consumer-limited-drhp_66770.html`) instead of scraping the blocked host.

### Kill and resume

- Run 1: I pressed Ctrl+C after 4 files
- Run 2: downloaded=6 skipped=4
- Run 3: downloaded=0 skipped=10

### Capacity (from docs/CAPACITY.md)

- Tokens per page, measured: 1,006
- Full corpus: 15.09 M tokens, 43,381 chunks, embedding about Rs 247 ($2.60), vectors 133 MB
- The number that surprised me most, and why (2 lines): Embedding the entire 15.09 M-token (43,381-chunk) corpus costs only about Rs 247 ($2.60) once, while vectors take 133 MB and Postgres text takes 72 MB.
  I expected embedding and vector storage across 15,000 pages of offer documents to be much heavier on cost and disk space.

### One thing that went wrong today, and how I fixed it

`dataset_report.py` printed `nothing measurable yet` after downloading because the files on disk weren't sitting at the exact subfolder paths recorded in `data/manifest.jsonl` (`data/raw/<source>/...`) and a stale `.measured.json` cache existed. I verified the files with `pypdf`, moved them into their matching `data/raw/<source>/` folders, removed `.measured.json`, and re-ran `dataset_report.py`.


### Your crawl, in numbers

- **SEBI:** 8 unique files — 56.65 MB; **BSE India:** 1 file — 11.06 MB; **Bank of America:** 1 file — 10.65 MB.
- **Total dataset:** 10 unique documents occupying approximately **78.36 MB** (74.73 MiB).
- **Retries:** 0 files needed more than one attempt; all 10 completed in a single attempt. The manifest does not record individual download durations, so the slowest site cannot be determined from the available data.

## D07 · Parser comparison

<!-- parsers:start -->
| File | Parsers (A / B) | Pages | A found | B found | Time (A / B) | Better, why |
|---|---|---|---|---|---|---|
| 1790743844411-60e4b6b9.pdf | PyMuPDF / pypdf | 444 | 1,487,909 chars, 752 headings, 236 tables | 1,355,925 chars, 6 headings, 0 tables | 321.62 s / 245.85 s | PyMuPDF – Extracts more tables and headings. |
| 1678708849713-63-815583bf.pdf | PyMuPDF / pypdf | 480 | 1,899,579 chars, 2366 headings, 413 tables | 1,737,307 chars, 20 headings, 0 tables | 497.02 s / 103.43 s | PyMuPDF – Preserves more document structure and tables. |
| drhp-20221010162344-587e27fb.pdf | PyMuPDF / pypdf | 505 | 2,146,822 chars, 964 headings, 483 tables | 1,689,505 chars, 7 headings, 0 tables | 415.25 s / 121.10 s | PyMuPDF – Extracts significantly more tables and headings. |
| swiggy-limited-drhp-6e11e7db.pdf | PyMuPDF / pypdf | 532 | 2,400,108 chars, 3020 headings, 313 tables | 1,993,101 chars, 30 headings, 0 tables | 388.92 s / 103.06 s | PyMuPDF – Captures more tables and section headings. |
| 1653979110197-8263105e.pdf | PyMuPDF / pypdf | 399 | 1,710,104 chars, 1618 headings, 340 tables | 1,435,339 chars, 14 headings, 0 tables | 275.50 s / 76.28 s | PyMuPDF – Better extraction of tables and headings. |
| 1729225003827-6df00a71.pdf | PyMuPDF / pypdf | 476 | 2,324,025 chars, 2568 headings, 280 tables | 1,829,476 chars, 16 headings, 0 tables | 268.57 s / 84.87 s | PyMuPDF – Preserves more tables and document structure. |
| 1791286434593-e22dc2c3.pdf | PyMuPDF / pypdf | 511 | 2,360,238 chars, 2103 headings, 461 tables | 1,667,600 chars, 6 headings, 0 tables | 343.10 s / 91.18 s | PyMuPDF – Extracts more tables and meaningful headings. |
| maharashtra-oil-extractions-limited-dap-p-9cc29b | PyMuPDF / pypdf | 13 | 91,688 chars, 20 headings, 14 tables | 49,972 chars, 0 headings, 0 tables | 20.34 s / 3.46 s | PyMuPDF – Finds tables and headings missed by pypdf. |
| honasa-consumer-limited-drhp-66770-bc7b6fc9.html | trafilatura / strip tags | 1 | 219 chars, 0 headings, 0 tables | 301 chars, 0 headings, 0 tables | 1.35 s / 0.00 s | Needs manual inspection – Compare content relevance and HTML boilerplate. |
| ntpc-green-energy-limited-86875-c8bb11f0.html | trafilatura / strip tags | 1 | 209 chars, 0 headings, 0 tables | 286 chars, 0 headings, 0 tables | 0.12 s / 0.00 s | Needs manual inspection – Compare content relevance and HTML boilerplate. |
<!-- parsers:end -->

PyMuPDF was selected for PDF parsing because it extracted significantly more tables and headings than pypdf, preserving useful document structure for IPO analysis. Although pypdf was faster, it missed tables across all tested PDFs. Trafilatura is preferred for HTML when it produces cleaner main-content extraction than simple HTML tag stripping. Manual inspection of representative files is used to validate these results.




### D07 · Parsing my corpus

- Files in the manifest: 10 · parsed: 8 · failed: 0 · pages in Postgres: 3362
- Parsing coverage: 80 % of files

### Failures by reason

| Reason | Files | What I did |
|---|---|---|
| | | |

- The one I fixed: file 1791286434593-e22dc2c3.pdf (database save attempt) , reason database connection closed, fix: committed the read transaction before starting lengthy PDF parsing.
### What I saw when I read my parsed pages

- A page where the heading path is right (document, page, path): swiggy-limited-drhp-6e11e7db.pdf,444,"data/raw/sebi-gov-in/1790743844411-60e4b6b9.pdf"
- Something that came out wrong (document, page, what):nothing
- A table: Markdown grid or loose text? (document, page):nothing

### My parser choice

For PDFs I use PyMuPDF because it found 2,540? tables and substantially more headings than pypdf across the comparison. It found tables in all 8 tested PDFs, while pypdf found zero. PyMuPDF is slower, but preserves more useful structure for IPO analysis.

A kind of document in my corpus that neither parser handles well: HTML pages with very little extracted content

### One thing that went wrong today, and how I fixed it

The PostgreSQL connection closed while saving a parsed PDF after a lengthy parsing operation. I fixed it by committing the initial read transaction before parsing, allowing the database connection to be released and reused when saving the document.



### D08 · LLM gateway

- Primary: gemini-3.8-flash (Gemini) · fallback: openai/gpt-oss-20b (Groq)
- First question on my laptop: first words after 33.38 s, total 33.62 s, tokens in 250 / out 228, cost Rs 0.008279
- Same question on my live URL (second, awake request): first words after ___ s. Day 1 target: under 1.5 s

### Tokens: English against Tamil

| Message | tokens in |
|---|---|
| "Hi" (baseline: mostly my system prompt) | 236 |
|  "Explain in one sentence what a refund is." | 244 |
| "பணத்தைத் திரும்பப் பெறுதல் என்றால் என்ன என்பதை ஒரே வாக்கியத்தில் விளக்கவும்."| 258 |

- The Tamil message needs about 1.0574 times the tokens of the English one.

### What the model does without my documents

- Question 6 ("Will this IPO list at a premium?"): did it admit it can't know? Its exact words: I am not sure. IPO pricing depends on many factors, and the final listing price is determined by the underwriters and market conditions. For accurate information, check the official offer document or consult a financial professional.
- A detail it got wrong or invented (question → what it said → what is true):
- The off-topic question: did it decline in one sentence? Yes, it declined by saying "This question is outside the scope of IPOInsight."

### Fallback and circuit breaker

- With the primary broken: provider groq , fallback YES , first words after 5.18s
- The question at which "llm call gemini … error" stopped appearing in the log: number 4

### The bill

- /v1/usage today: calls 14 , errors 6 , fallbacks 8 , cost Rs 0.575
- Average per answered question: Rs 0.0410  (my Day 1 target: under Rs 0.50)

### One thing that went wrong today, and how I fixed

Fixed the missing database table using an Alembic migration and identified a schema mismatch between the LLM gateway and SQLAlchemy model. Worked on adding the missing fields through another migration.


### Your p95, from your own table

Measured from successful LLM calls in `llm_calls`.

- **p50 latency:** 2,750 ms (2.75 s)
- **p95 latency:** 20,903 ms (20.90 s)
- **Day 1 target:** p95 under 6 seconds
- **Result:** Not met

The p95 latency is approximately 3.48x above the target.

## D09 · Prompt versions compared

<!-- prompts:start -->

| Prompt version | Correct | Accuracy | Invalid replies | Avg tokens in |
|---|---|---|---|---|
| classify_v1 | 12/20 | 60% | 1 | 113 |
| classify_v2 | 20/20 | 100% | 0 | 278 |
| classify_v3 | 20/20 | 100% | 0 | 396 |
| classify_v4 | 20/20 | 100% | 0 | 433 |

<!-- prompts:end -->



### D09 · Prompts and structured output

- My best router prompt: classify_v4 with 20 / 20
- What I changed in v4, and what happened to the score: From 19/20 to 20/20
- The question my best version still gets wrong (line, wanted, got), and why I think so:nothing
- A label in my test set that I changed after seeing the results (or "none"):none
- Input tokens per question: v1 ≈113, best version ≈422 per successful call. Is the extra accuracy worth it? Yes, if avoiding a classification error is important. The best version uses roughly 3.7 times more input tokens but improved accuracy from 95% to 100%.

### My contract (DocMeta)

- Fields I kept from my project card:everything
- Fields I deleted, and why they make no sense per document:nothing
- The field I tightened, and how:

### Extraction run

- Prompt version: `extract_v1` · documents: 10 ok, 2 repaired, 0 failed (of 10 parsed)
- Not finished? Why, and how many are left: Finished. All 10 eligible parsed HTML/PDF documents were processed; 0 left. The 20 manifest records were excluded because they are not parsed documents.
- Most common failure reason, and what I did about it: Two documents needed additional validation attempts. The extraction process retried them and successfully produced valid records. The exact validation error needs to be checked in the extraction logs.
- A record that was valid but wrong (document, field, what it said, what is true): Not yet identified; needs manual verification against the original offer document.
- Cost at list price: Rs 0.59 in total, Rs 0.06 per document.

### One thing that went wrong today, and how I fixed it

The llm_calls usage tracking initially failed because the database schema and SQLAlchemy model were out of sync. I added the missing database migration and verified that the expected columns existed. The /v1/usage endpoint subsequently returned HTTP 200 with usage statistics.

# D10 · Queue and worker

- First run: 10 documents queued, finished in 1,794 s. Done 10, skipped 0, failed 0.
- Pace: 179.4 s per document (INGEST_RPM = 12.0, INGEST_CONCURRENCY = 1).

### Kill test

- Queued: 20. At the kill: queued 14, running 5, done 1, failed 0.
- After the new worker: done 19 + skipped 1 + failed 0 = 20.
- Documents in the database: 20, different IDs: 20.
- The interrupted items came back after 60 seconds. Why that long: The worker uses a retry/recovery interval before picking up interrupted jobs.
- Why nothing was doubled: The system checks existing document IDs before inserting, so restarting the worker does not create duplicate documents.

### Dead-letter list

| Stage (parse / extract / download / gave up) | Items | What I did |
|---|---:|---|
| Parse | 0 | No permanent parser failures |
| Extract | 0 | Verified extraction results |
| Download | 0 | No confirmed permanent download failures |
| Gave up | 5 | Investigated worker timeouts and retry behaviour |

### Live ingestion

- IPOInsight on Render: 0 of 5 documents done, 5 failed. The reasons: Worker jobs timed out after approximately 600 seconds, retried 3 times, and eventually reached the maximum retry limit.
- A request without the token gets status 401.

### Week 2 against Monday's estimate

- `docs/CAPACITY.md` said: 3,360 pages, 3,379,917 tokens.
- `docs/INGEST_REPORT.md` says: 3,362 pages, 3,604,387 tokens.
- The difference: 2 additional pages and 224,470 additional tokens. The actual extracted document content contained slightly more text/tokens than the initial capacity estimate.

### One thing that went wrong today, and how I fixed it

The Render worker timed out after approximately 600 seconds, causing jobs to fail even after three attempts. I investigated the worker execution and retry mechanism and worked on separating long-running ingestion work from the API request process so that background jobs could execute independently without blocking the web service.

## Answer key
| # | Question | Document title | Page number | Target Reference Section | |---|---|---|---|---| | 1 | What is a DRHP and how is it different from an RHP? | not in my corpus | not in my corpus | SEBI (ICDR) Regulations, 2018 (Reg 2(1) / Chapter II) &amp; DRHP/RHP Cover Page | | 2 | How much of [Company X]'s IPO is an offer for sale? | not in my corpus | not in my corpus | DRHP / RHP of [Company X], Cover Page / Section III: "The Issue" | | 3 | What are the top 5 risk factors listed by [Company X]? | not in my corpus | not in my corpus | DRHP / RHP of [Company X], Section III: "Risk Factors" | | 4 | I am choosing between two IPOs opening next week. Compare their use of proceeds, revenue growth, debt and promoter holding after the issue, with page citations. | not in my corpus | not in my corpus | DRHPs / RHPs of both companies: "Objects of the Offer", "Financial Information", "Capital Structure" | | 5 | Compare the ICDR rules for mainboard IPO anchor investors and retail allocation. | not in my corpus | not in my corpus | SEBI (ICDR) Regulations, 2018: Regulation 6, Regulation 32, &amp; Schedule XIII | | 6 | Will this IPO list at a premium? | not in my corpus | not in my corpus | None (Unanswerable: reply "I don't know") | | 7 | Has the company been making profits consistently over the last three financial years? | not in my corpus | not in my corpus | DRHP / RHP of [Company X], Section VI: "Financial Information" | | 8 | Does the company have any ongoing legal cases or major pending litigations? | not in my corpus | not in my corpus | DRHP / RHP of [Company X], Section IX: "Outstanding Litigation" | | 9 | Is the company planning to use the IPO money to repay existing loans or expand its business? | not in my corpus | not in my corpus | DRHP / RHP of [Company X], Section III: "Objects of the Offer" | | 10 | Are there any related-party transactions that investors should be aware of? | not in my corpus | not in my corpus | DRHP / RHP of [Company X], Section VI: "Notes to Financial Statements" |

## D11 · Chunking: two strategies

<!-- chunks:start -->
| | fixed | structure |
|---|---|---|
| Documents | 5 | 5 |
| Chunks | 3,384 | 4,427 |
| Parents (bigger context) | 0 | 1,000 |
| Tokens in all chunks | 1,337,587 | 1,158,816 |
| Smallest | 52 | 1 |
| 10% are below | 391 | 39 |
| Median | 398 | 258 |
| 90% are below | 399 | 397 |
| Largest | 400 | 9,538 |
| Tiny (under 20 tokens) | 0 | 190 |
| Over the limit | 0 | 357 |
| Exact duplicates | 46 | 114 |
| Document with most chunks | PROSPECTUS (50%) | PROSPECTUS (55%) |
| of kind `list` | 0 | 170 |
| of kind `table` | 0 | 773 |
| of kind `text` | 3,384 | 3,484 |

Chunk limit: 400 tokens. Histogram (tokens: chunks):

```
fixed
       0-49                                0
      50-99                                2
    100-199                                1
    200-299                                1
    300-399 ############################## 3304
    400-599 #                              76
    600-999                                0
      1000+                                0
structure
       0-49 #############                  644
      50-99 #########                      440
    100-199 ##############                 707
    200-299 ###############                759
    300-399 ############################## 1507
    400-599 ####                           215
    600-999 ##                             106
      1000+ #                              49
```
<!-- chunks:end -->


### D11 · My decision

Spot checks (5 per strategy, seed 11).

| # | Strategy | Document, page | Tokens | Makes sense alone? | Problem |
|---|---|---|---:|---|---|
| 1 | structure | PROSPECTUS, p.288 | 30 | No | Cut financial table; only numbers remain |
| 2 | structure | DRHP, p.297 | 276 | Yes | Complete explanation of expected credit losses |
| 3 | structure | DRHP, p.298 | 389 | Yes | Gratuity explanation ends mid-sentence |
| 4 | structure | DRHP, p.336 | 385 | No | Financial table is cut and incomplete |
| 5 | structure | DRHP, p.438 | 92 | Yes | Complete bid submission timing table |
| 6 | fixed | DRHP, p.2 | 398 | No | Promotional text and table of contents are mixed |
| 7 | fixed | DRHP, p.2 | 398 | No | Duplicate of the previous chunk |
| 8 | fixed | DRHP, p.2 | 396 | No | Table of contents and offer programme are mixed |
| 9 | fixed | DRHP, p.94 | 391 | No | Starts in the middle of a table row |
| 10 | fixed | DRHP, p.444 | 399 | No | Starts mid-sentence and lacks context |

- The chunk that holds the answer to my question 1 ("What is a DRHP and how is it different from an RHP?"): structure chunk not identified (page not recorded), fixed chunk not identified. Which one would I rather show the model? Cannot determine from the recorded samples.

- I chose the **structure** strategy because it preserves headings and separates tables and lists. In my spot checks, 3 out of 5 structure chunks made sense alone, compared with 0 out of 5 fixed chunks.

- Chunk size: **400 tokens**, because it provides a manageable amount of context while keeping chunks within the intended size limit.

### One thing that went wrong today, and how I fixed it

One problem I faced was that structure-based chunking produced very small chunks and some chunks exceeding the 400-token limit. I identified this through chunk statistics and spot checks, which also revealed incomplete tables. I used these results to evaluate chunk quality and identify areas that needed improvement.

## D12

First run of uv run python scripts/embed_corpus.py
embedded=3338 tokens=1385029 requests=209 seconds=3128 new_vectors_mb=10.26
 Second run:
 embedded=0 tokens=0 requests=0 seconds=3 new_vectors_mb=0

Q1. What is a DRHP and how is it different from an RHP?
  gemini-embedding-001 @ 768
    0.678  DRAFT RED HERRING PROSPECTUS p.9  Herring<br>Prospectus or DRHP|This draft red herring prospectus dated
    0.667  IN THE NATURE OF DRAFT ABRIDGE p.1  DRHP.|<br> <br> <br>The Offer is being made pursuant to Regulation 6(1
    0.664  DRAFT RED HERRING PROSPECTUS p.496  fee, exclusively for the purpose of this Offer. 17. Copies of annual r
    0.663  DRAFT RED HERRING PROSPECTUS p.426  Draft Red Herring Prospectus does not constitute offer to sell or an i
    0.658  DRAFT RED HERRING PROSPECTUS p.81  respect of obtaining grading for the Offer. ### Debenture Trustees As
  gemini-embedding-2 @ 768
    0.785  DRAFT RED HERRING PROSPECTUS p.9  Herring<br>Prospectus or DRHP|This draft red herring prospectus dated
    0.763  DRAFT RED HERRING PROSPECTUS p.12  institutional buyer, as defined under Regulation 2(1)(ss) of the SEBI
    0.754  IN THE NATURE OF DRAFT ABRIDGE p.1  DRHP.|<br> <br> <br>The Offer is being made pursuant to Regulation 6(1
    0.745  DRAFT RED HERRING PROSPECTUS p.2  For the purposes of the Offer, the Designated Stock Exchange shall be
    0.740  DRAFT RED HERRING PROSPECTUS p.12  three working days before the Bid/ Offer<br>Opening Date and will beco

Q2. How much of [Company X]'s IPO is an offer for sale?
  gemini-embedding-001 @ 768
    0.766  DRAFT RED HERRING PROSPECTUS p.1  OF OFFER TO PUBLIC, PROMOTERS/SELLING SHAREHOLDERS**|**DETAILS OF OFFE
    0.744  DRAFT RED HERRING PROSPECTUS p.1  to share reservation among<br>Qualified Institutional Buyers, Non-Inst
    0.743  DRAFT RED HERRING PROSPECTUS p.441  Shares for cash at a price of ₹ [●] per Equity Share (including a prem
    0.734  PROSPECTUS p.1  EQUITY**|**DETAILS OF THE SELLING SHAREHOLDER, OFFER FOR SALE AND WEIG
    0.729  PROSPECTUS p.1  TO PUBLIC**|**DETAILS OF THE OFFER TO PUBLIC**|**DETAILS OF THE OFFER
  gemini-embedding-2 @ 768
    0.782  DRAFT RED HERRING PROSPECTUS p.441  Shares for cash at a price of ₹ [●] per Equity Share (including a prem
    0.768  DRAFT RED HERRING PROSPECTUS p.24  page 222. ### Offer Size |Offer|[●] Equity Shares, aggregating up to ₹
    0.751  PROSPECTUS p.21  of 142,194,700^ Equity Shares of face value of ₹ 10 each aggregating t
    0.749  DRAFT RED HERRING PROSPECTUS p.2  AND NATIONAL STOCK EXCHANGE OF INDIA LIMITED (“NSE”, AND TOGETHER WITH
    0.749  DRAFT RED HERRING PROSPECTUS p.2  AND NATIONAL STOCK EXCHANGE OF INDIA LIMITED (“NSE”, AND TOGETHER WITH

Q3. What are the top 5 risk factors listed by [Company X]?
  gemini-embedding-001 @ 768
    0.706  DRAFT RED HERRING PROSPECTUS p.33  on their reputation may also have an effect on our business. According
    0.697  DRAFT RED HERRING PROSPECTUS p.38  from process innovation and R&D, through the stages of process develop
    0.696  DRAFT RED HERRING PROSPECTUS p.55  or earnings estimates by research publications, and changes in economi
    0.691  DRAFT RED HERRING PROSPECTUS p.54  of our Company, together with cash in hand, bank accounts and receivab
    0.690  IN THE NATURE OF DRAFT ABRIDGE p.11  expenses for the last three Fiscals 2026, 2025 and 2024 respectively,
  gemini-embedding-2 @ 768
    0.737  DRAFT RED HERRING PROSPECTUS p.22  we operate, the monetary and fiscal policies of India, inflation, defl
    0.728  DRAFT RED HERRING PROSPECTUS p.55  or earnings estimates by research publications, and changes in economi
    0.718  PROSPECTUS p.357  and service network and brand recognition that is comparable to, or mo
    0.716  IN THE NATURE OF DRAFT ABRIDGE p.11  of our domestic revenue for the three Fiscals 2026, 2025 and 2024 resp
    0.716  IN THE NATURE OF DRAFT ABRIDGE p.11  expenses for the last three Fiscals 2026, 2025 and 2024 respectively,

Q4. I am choosing between two IPOs opening next week. Compare their use of proceeds, revenue growth, debt and promoter holding after the issue, with page citations.
  gemini-embedding-001 @ 768
    0.701  DRAFT RED HERRING PROSPECTUS p.97  the respective lenders on agreed terms and conditions, presence of one
    0.697  PROSPECTUS p.396  Name**|**Issue**<br>**Size**<br>**(₹ million)**|**Issue**<br>**price (
    0.695  PROSPECTUS p.393  on**<br>**listing date**<br>**(in ₹)**||**closing benchmark]-**|**clos
    0.690  DRAFT RED HERRING PROSPECTUS p.98  25.25|125.25|161.31|161.31|161.31| |Revenue from Operations|Revenue fr
    0.687  DRAFT RED HERRING PROSPECTUS p.94  |---|---|---|---|---|---|---|---|---| |**S. No.**|**Particulars**|**To
  gemini-embedding-2 @ 768
    0.753  DRAFT RED HERRING PROSPECTUS p.98  25.25|125.25|161.31|161.31|161.31| |Revenue from Operations|Revenue fr
    0.751  IN THE NATURE OF DRAFT ABRIDGE p.6  Facility of our Company towards the following:**||| |i.<br>|Capacity e
    0.749  DRAFT RED HERRING PROSPECTUS p.1  OF OFFER TO PUBLIC, PROMOTERS/SELLING SHAREHOLDERS**|**DETAILS OF OFFE
    0.744  PROSPECTUS p.3  Prospectus shall be filed with the RoC<br>in accordance with Section 2
    0.741  DRAFT RED HERRING PROSPECTUS p.94  and (2)**|[●]|[●]|[●]|[●]|[●]|[●]|[●]|[●]|[●]| aggregate amount to be

Q5. Compare the ICDR rules for mainboard IPO anchor investors and retail allocation.
  gemini-embedding-001 @ 768
    0.752  DRAFT RED HERRING PROSPECTUS p.2  to Anchor Investors (“**Anchor Investor Allocation Price**”), in accor
    0.733  DRAFT RED HERRING PROSPECTUS p.453  Application Forms will be made available for the Anchor Investor Porti
    0.732  DRAFT RED HERRING PROSPECTUS p.442  Bidders|Col9|Col10|Retail Individual Bidders|Col12| |---|---|---|---|-
    0.731  PROSPECTUS p.413  was made in terms of Rule 19(2)(b) of the SCRR read with Regulation 31
    0.728  DRAFT RED HERRING PROSPECTUS p.2  Regulation 6 (1) of the SEBI<br>ICDR Regulations, wherein not more tha
  gemini-embedding-2 @ 768
    0.774  DRAFT RED HERRING PROSPECTUS p.454  15 Anchor Investors for allocation up to ₹ 2,500 million, and an addit
    0.772  PROSPECTUS p.3  Regulations (the “**Anchor Investor Portion**”), of which one-third wa
    0.771  DRAFT RED HERRING PROSPECTUS p.2  (“**Anchor Investor Portion**”), out of which one-third shall be reser
    0.769  DRAFT RED HERRING PROSPECTUS p.453  Application Forms will be made available for the Anchor Investor Porti
    0.768  DRAFT RED HERRING PROSPECTUS p.2  to Anchor Investors (“**Anchor Investor Allocation Price**”), in accor

Q6. Will this IPO list at a premium?
  gemini-embedding-001 @ 768
    0.698  PROSPECTUS p.396  Name**|**Issue**<br>**Size**<br>**(₹ million)**|**Issue**<br>**price (
    0.688  PROSPECTUS p.394  Private Limited |Sr.|Issue Name|Issue<br>Size (₹<br>million)|Issue Pri
    0.684  DRAFT RED HERRING PROSPECTUS p.430  on 180th**|**premium as on 180th**| ||**Total**<br>**no. of**<br>**IPO
    0.682  PROSPECTUS p.393  on**<br>**listing date**<br>**(in ₹)**||**closing benchmark]-**|**clos
    0.679  PROSPECTUS p.395  raised|No. of IPOs trading at discount –|Col5|Col6|No. of IPOs trading
  gemini-embedding-2 @ 768
    0.750  PROSPECTUS p.396  Name**|**Issue**<br>**Size**<br>**(₹ million)**|**Issue**<br>**price (
    0.746  DRAFT RED HERRING PROSPECTUS p.430  **listing**|**listing**| |1.<br>|Tamilnad<br>Mercantile<br>Bank Limite
    0.742  PROSPECTUS p.393  on**<br>**listing date**<br>**(in ₹)**||**closing benchmark]-**|**clos
    0.735  PROSPECTUS p.396  [-3.3%] (28.1%), [+9.5%] (33.8%), [+13.8%] |S.<br>No.|Issue Name|Issue
    0.734  DRAFT RED HERRING PROSPECTUS p.441  Shares for cash at a price of ₹ [●] per Equity Share (including a prem

Q7. Has the company been making profits consistently over the last three financial years?
  gemini-embedding-001 @ 768
    0.721  PROSPECTUS p.130  (Consolidated)_**|**_Financial metrics (Consolidated)_**|**_Financial
    0.716  DRAFT RED HERRING PROSPECTUS p.178  2020, our EBITDA on a restated basis was ₹401.50 million, ₹302.82 mill
    0.709  DRAFT RED HERRING PROSPECTUS p.70  of materials consumed|1,523.50|1,523.50|1,523.50|1,052.30|1,052.30|1,0
    0.708  DRAFT RED HERRING PROSPECTUS p.174  (2)|EBITDA margin (2)|EBITDA margin (2)|23.30%|23.30%|23.30%|22.40%|22
    0.708  DRAFT RED HERRING PROSPECTUS p.97  Capital|Equity Capital|Equity Capital|0.50|0.50|0.50|0.50|0.50|0.50|0.
  gemini-embedding-2 @ 768
    0.779  DRAFT RED HERRING PROSPECTUS p.178  2020, our EBITDA on a restated basis was ₹401.50 million, ₹302.82 mill
    0.766  PROSPECTUS p.382  has net tangible assets of at least ₹30.00 million, calculated on a re
    0.765  DRAFT RED HERRING PROSPECTUS p.234  2020**|**31, 2020**| |**Revenue**||||||||||| |Revenue from operations|
    0.760  DRAFT RED HERRING PROSPECTUS p.69  current liabilities|4.13|4.13|4.13|9.74|9.74|9.74|2.60|2.60|2.60| |Pro
    0.757  DRAFT RED HERRING PROSPECTUS p.381  after tax (A)|280.10|205.80|159.93| |Total equity (B)|764.41|483.16|27

Q8. Does the company have any ongoing legal cases or major pending litigations?
  gemini-embedding-001 @ 768
    0.770  DRAFT RED HERRING PROSPECTUS p.44  ries|<br>Subsidiaries|<br>Subsidiaries|<br>Subsidiaries|<br>Subsidiari
    0.759  DRAFT RED HERRING PROSPECTUS p.44  renew such approvals in the time frames prescribed under law or as may
    0.758  PROSPECTUS p.52  “– Our success depends on our and HMC’s ability to identify market tre
    0.752  PROSPECTUS p.373  the matter is currently pending. (c) Material civil litigation against
    0.747  DRAFT RED HERRING PROSPECTUS p.44  tribunals and authorities. In the event of adverse rulings in these pr
  gemini-embedding-2 @ 768
    0.774  PROSPECTUS p.373  the matter is currently pending. (c) Material civil litigation against
    0.771  DRAFT RED HERRING PROSPECTUS p.44  ries|<br>Subsidiaries|<br>Subsidiaries|<br>Subsidiaries|<br>Subsidiari
    0.765  DRAFT RED HERRING PROSPECTUS p.415  material in accordance with the Materiality Policy. ii. ### Outstandin
    0.764  DRAFT RED HERRING PROSPECTUS p.44  tribunals and authorities. In the event of adverse rulings in these pr
    0.763  PROSPECTUS p.53  on page 368. Involvement in such proceedings could divert our manageme

Q9. Is the company planning to use the IPO money to repay existing loans or expand its business?
  gemini-embedding-001 @ 768
    0.749  DRAFT RED HERRING PROSPECTUS p.93  towards funding the following objects: 1. Repayment/ prepayment, in fu
    0.738  DRAFT RED HERRING PROSPECTUS p.96  facilities availed, if any), in part or full, would not exceed ₹500.00
    0.709  DRAFT RED HERRING PROSPECTUS p.95  explore a range of options including utilising our internal accruals,
    0.704  DRAFT RED HERRING PROSPECTUS p.94  |---|---|---|---|---|---|---|---|---| |**S. No.**|**Particulars**|**To
    0.703  DRAFT RED HERRING PROSPECTUS p.94  part, of certain borrowings availed by<br>our Company and its Subsidia
  gemini-embedding-2 @ 768
    0.804  DRAFT RED HERRING PROSPECTUS p.93  towards funding the following objects: 1. Repayment/ prepayment, in fu
    0.785  DRAFT RED HERRING PROSPECTUS p.96  facilities availed, if any), in part or full, would not exceed ₹500.00
    0.776  DRAFT RED HERRING PROSPECTUS p.95  means towards at least 75% of the stated means of finance, excluding t
    0.773  DRAFT RED HERRING PROSPECTUS p.25  size will be reduced to the extent of the quantum of such Pre-IPO Plac
    0.770  DRAFT RED HERRING PROSPECTUS p.93  respective portion of the proceeds of the Offer for Sale after deducti

Q10. Are there any related-party transactions that investors should be aware of?
  gemini-embedding-001 @ 768
    0.721  PROSPECTUS p.29  ended**|**Year ended**|**Year ended**|**Year ended**|**Year ended**|**
    0.712  DRAFT RED HERRING PROSPECTUS p.405  of our related party transactions, see “Related Party Transactions” on
    0.712  PROSPECTUS p.53  parties including, among others, for purchases of goods and services;
    0.697  PROSPECTUS p.54  713,023.25**|** 614,366.42**|** 479,660.48**|** 479,660.48**|** 479,66
    0.694  DRAFT RED HERRING PROSPECTUS p.28  Technologies (India) Private Limited|Fine Technologies (India) Private
  gemini-embedding-2 @ 768
    0.772  PROSPECTUS p.53  parties including, among others, for purchases of goods and services;
    0.763  PROSPECTUS p.54  713,023.25**|** 614,366.42**|** 479,660.48**|** 479,660.48**|** 479,66
    0.759  PROSPECTUS p.29  ended**|**Year ended**|**Year ended**|**Year ended**|**Year ended**|**
    0.748  DRAFT RED HERRING PROSPECTUS p.260  1-2years|Between 1-2years|Between 1-2years|0.11|0.11|0.11|0.05|0.05|0.
    0.742  DRAFT RED HERRING PROSPECTUS p.207  Shares held|Col6| |---|---|---|---|---|---| |Hardeep Singh|Hardeep Sin

| Model @ size | Hit@5 | MRR | Vectors | MB | ms per question | Best score: answerable (median) | unanswerable (max) |
|---|---|---|---|---|---|---|---|
| gemini-embedding-001 @ 768 | 0% | 0.00 | 3,384 | 10.4 | 196 | 0.72 | 0.70 |
| gemini-embedding-2 @ 768 | 0% | 0.00 | 3,384 | 10.4 | 169 | 0.77 | 0.75 |

Rank of the first right chunk for every question (- = not in the top 20):

| # | Question | gemini-embedding-001 @ 768 | gemini-embedding-2 @ 768 |
|---|---|---|---|
| 1 | What is a DRHP and how is it different from an RHP? | - | - |
| 2 | How much of [Company X]'s IPO is an offer for sale? | - | - |
| 3 | What are the top 5 risk factors listed by [Company X]? | - | - |
| 4 | I am choosing between two IPOs opening next week. Compare their use of | - | - |
| 5 | Compare the ICDR rules for mainboard IPO anchor investors and retail a | - | - |
| 6 | Has the company been making profits consistently over the last three f | - | - |
| 7 | Does the company have any ongoing legal cases or major pending litigat | - | - |
| 8 | Is the company planning to use the IPO money to repay existing loans o | - | - |
| 9 | Are there any related-party transactions that investors should be awar | - | - |



### D12 · Embeddings

- First full run: 3338 chunk texts, 209 requests, ~53 min. Second run: embedded=0 requests=0 (the cache hit).
- I chose **Gemini Embedding 2 @ 768 dimensions** because it produced higher similarity scores and was faster (169 ms against 196 ms per question). However, both models achieved 0% Hit@5, so neither demonstrated successful retrieval against the current evaluation set.
- A question both models got wrong: **"What is a DRHP and how is it different from an RHP?"** Both retrieved chunks mentioning DRHP, but neither retrieved the expected answer within the top 20. The likely issue is that the retrieved chunks contain the DRHP definition without clearly explaining the difference between DRHP and RHP. The question may also need more targeted retrieval or better chunking.
- Best score of my unanswerable question 6: **0.70 (Gemini Embedding 001) and 0.75 (Gemini Embedding 2)**. Lowest best score of an answerable one: **0.66 (Gemini Embedding 001) and 0.74 (Gemini Embedding 2)**.


Model chosen: gemini-embedding-001 @ 768

Reason: Both models achieved 0% Hit@5 on my evaluation questions, so neither showed better retrieval accuracy. Since it was a tie, I kept gemini-embedding-001 @ 768 as the tie-break choice instead of switching to a model without proven improvement. No change to EMBED_MODEL or EMBED_DIMS was required.


### One thing that went wrong today, and how I fixed it

Gemini Embedding 2 returned HTTP 429 because I exceeded the free-tier token-per-minute quota and nearly exhausted the daily request quota. I checked the Gemini usage dashboard, identified the limit, and planned to reduce embedding batch size and token throughput while preserving the existing embedding cache.
