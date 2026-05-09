# Quality Gate — scraper-agent

Dokumen ini mendefinisikan quality gate sebelum data web diekspor.

## 1. Gate stages

```text
source policy gate
→ fetch gate
→ parser gate
→ sanitizer gate
→ dedup gate
→ quality gate
→ approval gate
```

## 2. Source policy gate

Harus lolos:

```text
- URL valid
- domain allowed
- blocked pattern tidak cocok
- blocked extension tidak cocok
- robots policy tidak melarang jika check sudah implemented
```

Jika gagal, status:

```text
blocked_domain
blocked_pattern
blocked_file_type
robots_disallowed
```

## 3. Fetch gate

Harus lolos:

```text
- HTTP status 200
- content type text/html atau application/xhtml+xml
- ukuran HTML di bawah max_html_size_mb
- timeout tidak terjadi
```

Jika gagal:

```text
failed_fetch
```

## 4. Parser gate

Harus lolos:

```text
- title atau heading ditemukan
- main text ditemukan
- paragraph count cukup
- bukan hanya nav/footer/menu
```

Jika gagal:

```text
failed_parse
```

## 5. Sanitizer gate

Harus lolos:

```text
- tidak ada API key
- tidak ada token
- tidak ada password
- tidak ada NIK/KTP/KK
- tidak ada data personal sensitif
- tidak ada private credential
```

Jika mencurigakan:

```text
quarantined
sensitive_content_detected
failed_sanitize
```

## 6. Dedup gate

Harus menghitung:

```text
document_hash
content_hash
```

Policy awal:

```yaml
duplicate_policy: reject_exact_hash
```

Jika duplicate:

```text
duplicate_content
```

## 7. Quality thresholds

Default awal:

```yaml
min_text_chars: 500
max_text_chars: 50000
min_paragraph_count: 3
max_noise_ratio: 0.35
required_status_code: 200
allowed_content_types:
  - text/html
  - application/xhtml+xml
```

## 8. Approval decision

Approved hanya jika:

```text
source policy passed
fetch passed
parser passed
sanitizer passed
dedup passed
quality threshold passed
metadata complete
```

Approved record boleh masuk:

```text
data/web_export/web_export_for_rag_to_kaggle.jsonl
```

Quarantine record masuk:

```text
data/web_quarantine/
```

Rejected URL masuk:

```text
registry/rejected_urls.jsonl
```

## 9. Quality report

`data/reports/quality_report.json` minimal memuat:

```json
{
  "total_discovered": 0,
  "total_fetched": 0,
  "total_parsed": 0,
  "total_sanitized": 0,
  "total_approved": 0,
  "total_quarantined": 0,
  "total_rejected": 0,
  "failure_counts": {},
  "generated_at": "2026-05-10T00:00:00Z"
}
```

## 10. Safety note

Quality gate tidak menjamin data benar secara faktual. Gate hanya menjamin data cukup bersih, aman, terstruktur, dan layak dikirim ke downstream validation.
