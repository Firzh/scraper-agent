# Mini Scraper Agent Development Plan

This document outlines the development plan for the **Mini Scraper Agent**, designed to collect public web data for **RAG (Retrieval-Augmented Generation)** purposes, using a staged, controlled pipeline that ensures clean and sanitized data. The agent is modular, scalable, and aims to integrate into Kaggle and Chroma systems for embedding, chunking, and testing.

## 1. Objective

The **Mini Scraper Agent** is created to extract information from publicly available web sources in a controlled manner. The collected data will go through several stages before being used for RAG, ensuring no noisy, irrelevant, or duplicate content reaches the primary database.

**Data Collection Pipeline**:

```text
1. Web Scraping (public pages only)
↓
2. Local Staging Area (raw data)
↓
3. Light Parser (structure data)
↓
4. Sanitization (remove sensitive data)
↓
5. Quality Check (ensure data cleanliness)
↓
6. Export to Kaggle (chunked, cleaned)
↓
7. Chroma Sandbox (evaluate data)
↓
8. Promotion to Main Chroma Database (if it passes tests)
```

## 2. Ethical and Technical Constraints

The agent will adhere to strict ethical and technical guidelines to ensure safe and legal data extraction:

**Prohibited actions**:

- Bypassing logins, paywalls, and captchas
- Scraping personal data (NIK, phone numbers, health data, etc.)
- Harvesting internal office files, API keys, tokens, passwords
- Aggressive requests to websites

**Permitted actions**:

- Scraping public-facing websites
- Collecting RSS feeds, sitemaps, public articles
- Saving the URL, timestamp, and content hash for deduplication
- Storing sanitized data in local folders

## 3. Folder Structure

The project will have the following folder structure:

```text
rag-to-kaggle/
├── data/
│   ├── web_raw/
│   │   ├── html/
│   │   └── response_meta/
│   ├── web_parsed/
│   ├── web_sanitized/
│   ├── web_quarantine/
│   ├── web_export/
│   └── import/
├── registry/
│   ├── source_registry.jsonl
│   ├── crawl_log.jsonl
│   └── rejected_urls.jsonl
├── configs/
│   ├── scraper.yaml
│   ├── allowed_domains.txt
│   └── blocked_patterns.txt
└── scripts/
    ├── web_collect.py
    ├── web_parse.py
    ├── web_sanitize.py
    ├── web_quality_check.py
    ├── web_export_for_kaggle.py
    └── web_pipeline_status.py
```

### 3.1 `web_collect.py`

- **Purpose**: Collect HTML from a list of seed URLs.
- **Functionality**:
  - Read seed URLs.
  - Ensure they belong to allowed domains.
  - Fetch HTML content and store it in `web_raw/html`.
  - Save response metadata (headers, status codes) to `response_meta`.

### 3.2 `web_parse.py`

- **Purpose**: Clean and parse the raw HTML content.
- **Functionality**:
  - Extract usable text (titles, paragraphs, headings, lists).
  - Remove scripts, styles, footers, and irrelevant content.
  - Store parsed content in `web_parsed`.

### 3.3 `web_sanitize.py`

- **Purpose**: Cleanse the parsed data.
- **Functionality**:
  - Remove sensitive information (e.g., API keys, passwords).
  - Eliminate redundant spaces and characters.
  - Flag suspicious data for quarantine.
  - Store sanitized data in `web_sanitized` and quarantined data in `web_quarantine`.

### 3.4 `web_quality_check.py`

- **Purpose**: Perform a quality check on the sanitized data.
- **Functionality**:
  - Verify content length.
  - Check for duplicate data using content hashes.
  - Validate required metadata (source, timestamp).
  - Assess the noise ratio (irrelevant data).
  - Generate a report for review.

### 3.5 `web_export_for_kaggle.py`

- **Purpose**: Export the sanitized data to Kaggle.
- **Functionality**:
  - Convert sanitized content into JSONL format.
  - Include metadata such as source, timestamp, and content hash.

---

## 4. Data Status Workflow

Every URL goes through various status stages:

```text
discovered
↓
fetched
↓
parsed
↓
sanitized
↓
approved
↓
exported_to_kaggle
↓
imported_to_chroma_sandbox
↓
promoted_to_chroma_main
```

**Failure Statuses**:

```text
rejected
quarantined
failed_fetch
failed_parse
failed_quality_gate
```

This will be tracked in `registry/source_registry.jsonl` to maintain a history of each URL's status.

---

## 5. Quality Gate and Data Export

The agent will ensure that only high-quality data proceeds to Kaggle and Chroma by implementing a series of **quality checks**:

- Length of the content
- Deduplication of similar content
- Ensuring no sensitive information is present
- Export to Kaggle for further processing

---

## 6. Configuration (scraper.yaml)

The configuration for the scraper will include the following:

```yaml
request_timeout_seconds: 20
sleep_between_requests_seconds: 2
max_pages_per_run: 20
max_html_size_mb: 5
user_agent: "rag-local-learning-bot/0.1"
respect_robots_txt: true
allow_redirects: true
allowed_content_types:
  - text/html
  - application/xhtml+xml
blocked_file_extensions:
  - .zip
  - .rar
  - .exe
  - .dmg
  - .mp4
  - .mp3
  - .jpg
  - .png
  - .webp
```

---

## 7. Testing and Evaluation

Before promoting data to the main Chroma database, we must ensure:

1. **Quality of the retrieved data**: Ensure relevant, clean, and valuable data.
2. **Chroma Sandbox Testing**: Query RAG to ensure that the retrieved data provides meaningful and accurate results.

---

## 8. Future Enhancements

Once the basic pipeline is stable, the next steps will include:

- Implementing **Agent Zero** for more advanced decision-making and orchestration.
- **Scaling**: Increase the number of domains and sources.
- **Automation**: Develop automatic scheduling for periodic scraping.

---

## 9. Roadmap Implementation

```text
S1  Basic folder structure and pipeline setup
S2  Implement `web_collect.py`
S3  Implement `web_parse.py`
S4  Implement `web_sanitize.py`
S5  Implement `web_quality_check.py`
S6  Implement `web_export_for_kaggle.py`
S7  Implement Kaggle data processing
S8  Sandbox testing and integration
S9  Full Chroma integration
S10  Agent Zero integration for advanced management
```

---

## 10. Conclusion

The **Mini Scraper Agent** is an essential tool in collecting web data for RAG purposes. It ensures that data is collected responsibly, processed efficiently, and can be scaled to meet future needs. Through careful testing, we ensure that only clean and relevant data is used in the Chroma system.

---

# Addendum A — Alignment with `rag-to-kaggle` K2–K5

## A.1 Current Coordination Decision

K6 in `rag-to-kaggle` is postponed because only two projects will run simultaneously for now:

```text
1. rag-lc improvements
2. mini scraper agent
```

`rag-to-kaggle` is treated as a stable downstream contract receiver. The scraper agent must prepare data so that it can later be handed off into `rag-to-kaggle` without major refactoring.

The immediate goal is not to push scraper data into ChromaDB. The immediate goal is to produce clean, staged, auditable JSONL output.

## A.2 Current State of `rag-to-kaggle`

`rag-to-kaggle` has established the following contracts and utilities:

```text
K2 — Kaggle output contract and schema validation
K3 — explicit import modes
K4 — local retrieval benchmark
K5 — rag-lc L1 chunking_v2 handoff integration
```

The most important contract for the scraper agent is that all data eventually handed to `rag-to-kaggle` must be convertible into the K2-compatible output package:

```text
cleaned_chunks.parquet
metadata.jsonl
retrieval_score.csv
evaluation_report.md
```

The scraper agent does not need to generate these files directly at the beginning. It only needs to generate clean JSONL staging data that can later be normalized by `rag-to-kaggle`.

## A.3 Required Scraper Output Contract

The scraper agent should export one JSON object per web document or per parsed web chunk, depending on the maturity of the scraper.

### A.3.1 Document-Level Export

This is the preferred early-stage format because the scraper agent should not duplicate chunking logic too early.

```json
{
  "doc_id": "hash_dokumen_web",
  "title": "Judul Halaman",
  "source": "https://example.com/artikel",
  "source_type": "web",
  "parser": "scraper_light_parser_v1",
  "page": null,
  "text": "Isi utama halaman web yang sudah dibersihkan.",
  "metadata": {
    "url": "https://example.com/artikel",
    "domain": "example.com",
    "fetched_at": "2026-04-27T10:00:00+07:00",
    "content_type": "text/html",
    "status_code": 200,
    "document_hash": "...",
    "content_hash": "...",
    "language": "id",
    "scraper_version": "mini_scraper_v0.1",
    "parse_method": "readability_or_bs4",
    "sanitized": true,
    "quality_status": "approved"
  }
}
```

### A.3.2 Chunk-Level Export

Chunk-level export may be used later if the scraper agent already uses the same chunking rules as `rag-lc` L1 `chunking_v2`.

```json
{
  "doc_id": "hash_dokumen_web",
  "title": "Judul Halaman",
  "source": "https://example.com/artikel",
  "source_type": "web",
  "parser": "scraper_light_parser_v1",
  "page": null,
  "chunk_index": 0,
  "text": "Isi chunk",
  "metadata": {
    "url": "https://example.com/artikel",
    "domain": "example.com",
    "section_title": "Pendahuluan",
    "section_index": 0,
    "heading_path": "Pendahuluan",
    "char_count": 850,
    "token_estimate": 210,
    "document_hash": "...",
    "chunk_hash": "...",
    "chunker": "chunking_v2",
    "fetched_at": "2026-04-27T10:00:00+07:00",
    "sanitized": true,
    "quality_status": "approved"
  }
}
```

## A.4 Field Requirements

### Minimum Required Fields

```text
doc_id
title
source
source_type
text
metadata.url
metadata.domain
metadata.document_hash or metadata.content_hash
metadata.sanitized
metadata.quality_status
```

### Recommended Fields

```text
parser
page
chunk_index
metadata.fetched_at
metadata.status_code
metadata.content_type
metadata.language
metadata.scraper_version
metadata.parse_method
metadata.section_title
metadata.section_index
metadata.heading_path
metadata.char_count
metadata.token_estimate
metadata.chunk_hash
metadata.chunker
```

### Fixed Values for Web Sources

```text
source_type = web
page = null
metadata.quality_status = approved | rejected | quarantined
```

Only `approved` records may be exported into the `web_export` folder.

## A.5 Status Workflow Aligned to `rag-to-kaggle`

The scraper agent should maintain the same status vocabulary so it can be joined later with `rag-to-kaggle` logs.

```text
discovered
↓
fetched
↓
parsed
↓
sanitized
↓
quality_checked
↓
approved
↓
exported_to_rag_to_kaggle
↓
normalized_to_k2
↓
imported_to_chroma_sandbox
↓
benchmarked
↓
promoted_to_chroma_main
```

Failure statuses:

```text
rejected
quarantined
failed_fetch
failed_parse
failed_sanitize
failed_quality_gate
duplicate_url
duplicate_content
blocked_domain
blocked_file_type
robots_disallowed
```

## A.6 Folder Structure Adjustment

The scraper project may remain separate, but its folders should mirror the future `rag-to-kaggle` adapter contract.

Recommended structure:

```text
mini-scraper-agent/
├── data/
│   ├── seeds/
│   │   └── seed_urls.txt
│   ├── web_raw/
│   │   ├── html/
│   │   └── response_meta/
│   ├── web_parsed/
│   ├── web_sanitized/
│   ├── web_quarantine/
│   ├── web_export/
│   │   └── web_export_for_rag_to_kaggle.jsonl
│   └── reports/
├── registry/
│   ├── source_registry.jsonl
│   ├── crawl_log.jsonl
│   ├── content_hash_index.jsonl
│   └── rejected_urls.jsonl
├── configs/
│   ├── scraper.yaml
│   ├── allowed_domains.txt
│   ├── blocked_patterns.txt
│   └── quality_rules.yaml
├── scripts/
│   ├── web_collect.py
│   ├── web_parse.py
│   ├── web_sanitize.py
│   ├── web_quality_check.py
│   ├── web_export_for_rag_to_kaggle.py
│   └── web_pipeline_status.py
└── README.md
```

## A.7 Export File for Future `rag-to-kaggle` K7

The main handoff file should be:

```text
data/web_export/web_export_for_rag_to_kaggle.jsonl
```

This file should contain only approved records.

It will later be copied into `rag-to-kaggle`, most likely into:

```text
rag-to-kaggle/data/web_staging_incoming/web_export_for_rag_to_kaggle.jsonl
```

Then future K7 in `rag-to-kaggle` will do:

```text
web_export_for_rag_to_kaggle.jsonl
→ normalize_web_staging.py
→ K2-compatible output
→ validate_kaggle_outputs.py
→ kaggle_import_pipeline.py --mode local-embedding
→ rag_kaggle_web_sandbox
→ benchmark
```

## A.8 Quality Gate Before Export

A web record may be exported only if all minimum checks pass.

Minimum checks:

```text
1. URL is public.
2. URL belongs to allowed domain.
3. URL is not blocked by extension or pattern.
4. HTTP status code is 200.
5. Content type is text/html or application/xhtml+xml.
6. Parsed text length is above minimum threshold.
7. Parsed text is not mostly navigation/footer/boilerplate.
8. No credentials, API keys, tokens, passwords, NIK, phone numbers, or personal addresses.
9. document_hash exists.
10. content_hash exists.
11. Duplicate content has been checked.
12. quality_status = approved.
```

Suggested thresholds:

```yaml
min_text_chars: 500
max_text_chars: 50000
max_noise_ratio: 0.35
min_paragraph_count: 3
duplicate_policy: reject_exact_hash
```

## A.9 Scraper Agent Boundaries

The scraper agent must not:

```text
- write directly to ChromaDB
- create final embeddings
- promote data to main RAG collection
- bypass login/paywall/captcha
- scrape private or sensitive records
- run aggressive crawling
- upload raw HTML directly to Kaggle without sanitization
```

The scraper agent may:

```text
- collect public HTML
- parse and clean text
- calculate hash and metadata
- quarantine suspicious records
- export approved JSONL for rag-to-kaggle
```

## A.10 Relationship with `rag-lc`

`rag-lc` is responsible for core RAG logic, including parser/chunker improvements.

The scraper agent should not duplicate `rag-lc` deeply. It should stay light:

```text
scraper agent:
collect → light parse → sanitize → quality gate → export JSONL

rag-lc:
robust parser → chunking_v2 → RAG runtime

rag-to-kaggle:
normalize → validate → embed locally → Chroma sandbox → benchmark
```

If `rag-lc` L2 `html_parser.py` becomes stable, the scraper agent can later either:

```text
Option A:
use its own light parser only for staging

Option B:
call/import the stable html_parser logic from rag-lc

Option C:
export raw/sanitized HTML text and let rag-lc/rag-to-kaggle normalize downstream
```

For now, use Option A to reduce dependency and prevent simultaneous project coupling.

## A.11 Updated Roadmap

```text
S1  Create scraper repository/folder structure
S2  Implement config loader and allowed domain guard
S3  Implement web_collect.py for public HTML fetch
S4  Implement response metadata and crawl_log.jsonl
S5  Implement web_parse.py light parser
S6  Implement web_sanitize.py and quarantine rules
S7  Implement web_quality_check.py
S8  Implement web_export_for_rag_to_kaggle.py
S9  Test handoff JSONL against rag-to-kaggle K2-style expectations
S10 Wait for rag-to-kaggle K7 adapter before Chroma sandbox integration
S11 Optional: connect to rag-lc stable html_parser if beneficial
S12 Future: automation/scheduling after quality gate is stable
```

## A.12 Immediate Implementation Priority

Because K6 in `rag-to-kaggle` is postponed, the scraper agent should focus on these near-term outputs:

```text
1. Folder structure
2. scraper.yaml
3. seed_urls.txt
4. web_collect.py
5. web_parse.py
6. web_sanitize.py
7. web_quality_check.py
8. web_export_for_rag_to_kaggle.py
9. sample web_export_for_rag_to_kaggle.jsonl
10. README instructions
```

Do not implement Chroma import inside the scraper project.

Do not implement Kaggle notebook logic inside the scraper project.

The scraper project ends at a clean JSONL handoff file.

## A.13 Future Integration Test

When `rag-to-kaggle` resumes K7, use this test sequence:

```bash
# inside scraper project
python scripts/web_collect.py
python scripts/web_parse.py
python scripts/web_sanitize.py
python scripts/web_quality_check.py
python scripts/web_export_for_rag_to_kaggle.py

# copy output into rag-to-kaggle later
cp data/web_export/web_export_for_rag_to_kaggle.jsonl   ../rag-to-kaggle/data/web_staging_incoming/web_export_for_rag_to_kaggle.jsonl

# inside rag-to-kaggle later
python scripts/normalize_web_staging.py
python scripts/validate_kaggle_outputs.py data/web_staging_import
python scripts/kaggle_import_pipeline.py   --mode local-embedding   --input-dir data/web_staging_import   --collection rag_kaggle_web_sandbox   --reset

python scripts/run_local_retrieval_benchmark.py   --collection rag_kaggle_web_sandbox   --eval-file configs/local_retrieval_eval_web.jsonl   --top-k 3
```

This test remains future work. It should not block initial scraper development.

reference:
https://github.com/ScrapeGraphAI/Scrapegraph-ai

https://github.com/assafelovic/gpt-researcher

https://github.com/D4Vinci/Scrapling

https://github.com/firecrawl/firecrawl
