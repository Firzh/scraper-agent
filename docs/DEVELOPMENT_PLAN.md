# Development Plan — scraper-agent

Tanggal update: 2026-05-10
Target repo: `Firzh/scraper-agent`
Mode: documentation-first, contract-first, public-web-only

## 1. Prinsip pengembangan

`scraper-agent` dikembangkan sebagai pipeline staging data web publik untuk RAG. Repo ini harus mengikuti prinsip:

1. Contract-first.
2. Failure-first.
3. Public-web-only.
4. Deterministic before agentic.
5. No direct write to Chroma.
6. No Kaggle notebook logic inside scraper.
7. No promotion authority.
8. Every output must be auditable.
9. Every 9 implementation commits, commit ke-10 wajib dokumentasi.

## 2. Scope utama

`scraper-agent` bertugas:

```text
seed URL
→ source policy check
→ fetch public HTML
→ save raw HTML + response metadata
→ light parse
→ sanitize
→ quality gate
→ quarantine or approve
→ export approved JSONL
→ handoff to rag-to-kaggle
```

Repo ini tidak bertugas:

```text
- embedding
- vector indexing
- Chroma main write
- Chroma promote
- RAG answer generation
- Kaggle notebook orchestration
- local retrieval benchmark
- LLM-based autonomous crawling
```

## 3. Development phases

### S0 — Documentation and contract baseline

Status: current.

Output:

```text
README docs block
docs/IMPLEMENTATION_STATUS.md
docs/DEVELOPMENT_PLAN.md
docs/SCRAPER_BOUNDARY.md
docs/RAG_KAGGLE_HANDOFF_CONTRACT.md
docs/SOURCE_POLICY.md
docs/DATA_CONTRACT.md
docs/QUALITY_GATE.md
docs/TEST_PLAN.md
docs/DOCS_MAINTENANCE_POLICY.md
docs/DOCS_MIGRATION_PLAN.md
```

Exit criteria:

```text
- README links updated
- legacy doc archived or clearly marked
- source policy documented
- data contract documented
- handoff contract documented
- docs maintenance rule documented
```

### S1 — Folder skeleton

Output:

```text
configs/
data/seeds/
data/web_raw/html/
data/web_raw/response_meta/
data/web_parsed/
data/web_sanitized/
data/web_quarantine/
data/web_export/
data/reports/
registry/
scripts/
tests/
```

Exit criteria:

```text
- .gitkeep added where needed
- runtime data files ignored if necessary
- no scraped data committed by default
```

### S2 — Config and source guard

Output:

```text
configs/scraper.yaml
configs/allowed_domains.txt
configs/blocked_patterns.txt
configs/quality_rules.yaml
scripts/load_config.py
```

Rules:

```text
- URL must belong to allowed domain
- blocked extension rejected
- blocked pattern rejected
- robots policy respected or explicitly marked unsupported until implemented
```

### S3 — Public HTML collector

Output:

```text
scripts/web_collect.py
registry/crawl_log.jsonl
data/web_raw/html/*.html
data/web_raw/response_meta/*.json
```

Collector rules:

```text
- public pages only
- no login
- no captcha bypass
- no paywall bypass
- no aggressive requests
- timeout enforced
- max pages per run enforced
- max HTML size enforced
- content type checked
```

### S4 — Light parser

Output:

```text
scripts/web_parse.py
data/web_parsed/*.json
```

Parser rules:

```text
- extract title
- extract headings
- extract main paragraphs
- remove script/style/nav/footer where possible
- preserve URL and source metadata
- mark parser warnings
```

### S5 — Sanitizer and quarantine

Output:

```text
scripts/web_sanitize.py
data/web_sanitized/*.json
data/web_quarantine/*.json
registry/rejected_urls.jsonl
```

Sanitizer rules:

```text
- remove or reject credentials
- reject API keys/tokens/password-like content
- reject personal sensitive records
- reject phone/NIK/address-like content when detected
- quarantine suspicious pages
```

### S6 — Quality gate

Output:

```text
scripts/web_quality_check.py
data/reports/quality_report.json
registry/content_hash_index.jsonl
```

Gate rules:

```text
- minimum text length
- paragraph count
- boilerplate ratio
- duplicate hash
- required metadata
- sanitizer status
```

### S7 — Approved JSONL export

Output:

```text
scripts/web_export_for_rag_to_kaggle.py
data/web_export/web_export_for_rag_to_kaggle.jsonl
data/web_export/manifest.json
```

Export rules:

```text
- approved records only
- one object per document in early stage
- chunk-level export only later
- must validate DATA_CONTRACT.md
```

### S8 — Contract tests

Output:

```text
tests/test_source_policy.py
tests/test_data_contract.py
tests/test_quality_gate.py
tests/test_handoff_manifest.py
```

Test rules:

```text
- no network test by default unless marked integration
- fixture-based deterministic tests
- no real external scraping in unit tests
```

### S9 — Future handoff validation with rag-to-kaggle

Output:

```text
copy exported JSONL into rag-to-kaggle staging input
validate adapter compatibility
produce handoff report
```

This phase is blocked until the matching `rag-to-kaggle` web staging adapter exists.

## 4. Trade-off notes

### Parser ringan vs parser robust

Parser ringan lebih cepat dibuat, tetapi mudah gagal pada halaman kompleks. Untuk scope awal, parser ringan cukup karena repo ini hanya staging. Parser robust tetap milik RAG/rag-to-kaggle downstream.

### Sanitizer ketat vs recall

Sanitizer ketat bisa membuang halaman yang sebenarnya berguna. Namun, data web publik tetap harus aman. Quarantine lebih baik daripada approved yang berisiko.

### Document-level export vs chunk-level export

Document-level export lebih aman di awal karena tidak menduplikasi chunking logic. Chunk-level export baru boleh dilakukan jika chunking rule sudah sinkron dengan `ai-rag-local`.

### No direct Chroma write

Tidak menulis ke Chroma membuat pipeline lebih panjang, tetapi menjaga boundary. Chroma utama tetap milik `ai-rag-local`.

## 5. Documentation maintenance

Setiap 9 commit implementasi utama, commit ke-10 wajib memperbarui dokumentasi.

Commit dokumentasi harus mengecek:

```text
README.md
docs/IMPLEMENTATION_STATUS.md
docs/DEVELOPMENT_PLAN.md
docs/SCRAPER_BOUNDARY.md
docs/RAG_KAGGLE_HANDOFF_CONTRACT.md
docs/SOURCE_POLICY.md
docs/DATA_CONTRACT.md
docs/QUALITY_GATE.md
docs/TEST_PLAN.md
docs/DOCS_MAINTENANCE_POLICY.md
```
