# RAG / Kaggle Handoff Contract — scraper-agent

Dokumen ini menjelaskan kontrak handoff antara `scraper-agent`, `rag-to-kaggle`, dan `ai-rag-local`.

## 1. Prinsip

`scraper-agent` tidak mengirim data langsung ke Chroma utama. Output scraper harus melewati handoff JSONL, validasi downstream, sandbox, benchmark, dan promote gate.

## 2. Output utama scraper

```text
data/web_export/web_export_for_rag_to_kaggle.jsonl
data/web_export/manifest.json
```

File JSONL hanya boleh berisi record dengan:

```text
metadata.quality_status = approved
metadata.sanitized = true
```

## 3. Handoff ke rag-to-kaggle

Alur target:

```text
scraper-agent/data/web_export/web_export_for_rag_to_kaggle.jsonl
→ rag-to-kaggle/data/web_staging_incoming/web_export_for_rag_to_kaggle.jsonl
→ normalize web staging
→ validate output contract
→ local embedding import mode
→ Chroma sandbox
→ benchmark
→ report
```

## 4. Handoff ke ai-rag-local

`ai-rag-local` tidak menerima raw scraper output sebagai Chroma utama.

Output hanya boleh kembali ke `ai-rag-local` sebagai:

```text
- approved JSONL candidate
- manifest
- benchmark report
- failed queries
- risk labels
- recommended runtime policy
```

Final decision tetap milik `ai-rag-local` melalui local compare dan promote gate.

## 5. Minimum JSONL fields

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

## 6. Recommended fields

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

## 7. Fixed values

```text
source_type = web
page = null
metadata.quality_status = approved | rejected | quarantined
metadata.sanitized = true | false
```

Only `approved` may be exported.

## 8. Manifest contract

`manifest.json` should include:

```json
{
  "project": "scraper-agent",
  "export_type": "web_staging_approved_jsonl",
  "schema_version": "scraper_web_export_v1",
  "created_at": "2026-05-10T00:00:00Z",
  "records_count": 0,
  "source_policy": "public_web_only",
  "sanitized": true,
  "quality_status": "approved_only",
  "handoff_target": "rag-to-kaggle",
  "handoff_file": "data/web_export/web_export_for_rag_to_kaggle.jsonl"
}
```

## 9. Forbidden handoff

The following handoffs are forbidden:

```text
scraper-agent → Chroma main
scraper-agent → final embedding store
scraper-agent → production RAG runtime
raw HTML → Kaggle without sanitization
quarantined data → approved JSONL
failed quality data → approved JSONL
```

## 10. Status vocabulary

Success statuses:

```text
discovered
allowed
fetched
parsed
sanitized
quality_checked
approved
exported_to_rag_to_kaggle
```

Failure/stop statuses:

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
blocked_pattern
robots_disallowed
sensitive_content_detected
```

## 11. Future integration test

Future test sequence:

```bash
# inside scraper-agent
python scripts/web_collect.py
python scripts/web_parse.py
python scripts/web_sanitize.py
python scripts/web_quality_check.py
python scripts/web_export_for_rag_to_kaggle.py

# later, inside rag-to-kaggle
cp ../scraper-agent/data/web_export/web_export_for_rag_to_kaggle.jsonl data/web_staging_incoming/
python scripts/normalize_web_staging.py
python scripts/validate_kaggle_outputs.py data/web_staging_import
```

This sequence is future work and must not be claimed as implemented until scripts exist.
