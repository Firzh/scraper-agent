# Data Contract — scraper-agent

Dokumen ini mendefinisikan format data staging dan export JSONL.

## 1. Early-stage export mode

Mode awal yang disarankan adalah document-level export. Scraper tidak perlu melakukan chunking terlalu dini.

## 2. Document-level JSONL record

```json
{
  "doc_id": "sha256_document_hash",
  "title": "Judul Halaman",
  "source": "https://example.com/artikel",
  "source_type": "web",
  "parser": "scraper_light_parser_v1",
  "page": null,
  "text": "Isi utama halaman web yang sudah dibersihkan.",
  "metadata": {
    "url": "https://example.com/artikel",
    "domain": "example.com",
    "fetched_at": "2026-05-10T10:00:00+07:00",
    "content_type": "text/html",
    "status_code": 200,
    "document_hash": "sha256...",
    "content_hash": "sha256...",
    "language": "id",
    "scraper_version": "scraper_agent_v0.1",
    "parse_method": "light_parser_v1",
    "sanitized": true,
    "quality_status": "approved",
    "char_count": 2500,
    "paragraph_count": 8,
    "noise_ratio": 0.21,
    "duplicate_status": "unique",
    "source_policy_status": "allowed",
    "sanitizer_warnings": [],
    "quality_warnings": []
  }
}
```

## 3. Minimum required fields

```text
doc_id
title
source
source_type
text
metadata.url
metadata.domain
metadata.document_hash
metadata.content_hash
metadata.sanitized
metadata.quality_status
```

## 4. Recommended fields

```text
parser
page
metadata.fetched_at
metadata.status_code
metadata.content_type
metadata.language
metadata.scraper_version
metadata.parse_method
metadata.char_count
metadata.paragraph_count
metadata.noise_ratio
metadata.duplicate_status
metadata.source_policy_status
metadata.sanitizer_warnings
metadata.quality_warnings
```

## 5. Field rules

| Field | Rule |
|---|---|
| `source_type` | Must be `web` |
| `page` | Must be `null` for HTML page |
| `metadata.sanitized` | Must be `true` before export |
| `metadata.quality_status` | Must be `approved` before export |
| `metadata.document_hash` | Required |
| `metadata.content_hash` | Required |
| `text` | Must be non-empty and cleaned |
| `source` | Must be canonical URL |

## 6. Chunk-level export

Chunk-level export is future work. It may be used only if chunking rules are aligned with downstream RAG.

Chunk-level record adds:

```text
chunk_index
metadata.section_title
metadata.section_index
metadata.heading_path
metadata.token_estimate
metadata.chunk_hash
metadata.chunker
```

## 7. Registry record

`registry/source_registry.jsonl` should use one record per URL:

```json
{
  "url": "https://example.com/artikel",
  "domain": "example.com",
  "status": "approved",
  "last_seen_at": "2026-05-10T10:00:00+07:00",
  "document_hash": "sha256...",
  "content_hash": "sha256...",
  "reason": null
}
```

## 8. Crawl log record

`registry/crawl_log.jsonl` should use one record per fetch attempt:

```json
{
  "url": "https://example.com/artikel",
  "attempted_at": "2026-05-10T10:00:00+07:00",
  "status_code": 200,
  "content_type": "text/html",
  "elapsed_ms": 340,
  "result": "fetched",
  "error": null
}
```

## 9. Forbidden export

A record must not be exported if:

```text
metadata.sanitized != true
metadata.quality_status != approved
source_policy_status != allowed
content_hash missing
document_hash missing
text too short
sensitive content detected
duplicate exact hash rejected
```
