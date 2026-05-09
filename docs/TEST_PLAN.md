# Test Plan — scraper-agent

Dokumen ini menjelaskan test yang perlu dibuat.

## 1. Prinsip test

1. Unit test harus deterministik.
2. Unit test tidak melakukan network call sungguhan.
3. Network test harus dipisah sebagai integration test.
4. Data sensitif palsu harus menggunakan fixture dummy.
5. Approved export harus divalidasi terhadap `DATA_CONTRACT.md`.
6. Quality gate harus punya positive dan negative test.

## 2. S0 documentation tests

Manual checklist:

```text
README links valid
IMPLEMENTATION_STATUS tidak mengklaim fitur belum ada
SCRAPER_BOUNDARY jelas
SOURCE_POLICY public-only
DATA_CONTRACT lengkap
QUALITY_GATE lengkap
RAG_KAGGLE_HANDOFF_CONTRACT tidak mengizinkan direct Chroma main
DOCS_MAINTENANCE_POLICY memuat aturan 9+1
```

## 3. Source policy tests

| Test | Skenario | Ekspektasi |
|---|---|---|
| `test_allowed_domain_passes` | URL dari allowed domain | allowed |
| `test_unknown_domain_blocked` | URL dari domain tidak dikenal | blocked_domain |
| `test_blocked_extension_rejected` | URL `.zip` | blocked_file_type |
| `test_blocked_pattern_rejected` | URL mengandung `/login` | blocked_pattern |
| `test_public_http_url_normalized` | URL publik valid | canonical URL |

## 4. Fetch gate tests

| Test | Skenario | Ekspektasi |
|---|---|---|
| `test_status_200_accepted` | response 200 HTML | fetched |
| `test_status_404_rejected` | response 404 | failed_fetch |
| `test_non_html_rejected` | content type image/png | failed_fetch |
| `test_html_too_large_rejected` | size > max | failed_fetch |
| `test_timeout_logged` | timeout | failed_fetch with error |

## 5. Parser tests

| Test | Skenario | Ekspektasi |
|---|---|---|
| `test_extract_title` | HTML has title | title extracted |
| `test_extract_paragraphs` | HTML has paragraphs | text extracted |
| `test_remove_script_style` | script/style present | removed |
| `test_nav_footer_noise_flagged` | mostly menu/footer | failed_parse or high noise |
| `test_parser_warning_saved` | structure uncertain | warning saved |

## 6. Sanitizer tests

| Test | Skenario | Ekspektasi |
|---|---|---|
| `test_api_key_quarantined` | fake API key | quarantine |
| `test_password_quarantined` | password-like text | quarantine |
| `test_nik_pattern_quarantined` | dummy NIK pattern | quarantine |
| `test_phone_harvesting_quarantined` | many phone numbers | quarantine |
| `test_clean_text_passes` | normal article | sanitized |

## 7. Quality gate tests

| Test | Skenario | Ekspektasi |
|---|---|---|
| `test_short_text_rejected` | text below threshold | failed_quality_gate |
| `test_low_paragraph_count_rejected` | paragraph too few | failed_quality_gate |
| `test_high_noise_rejected` | high noise ratio | failed_quality_gate |
| `test_exact_duplicate_rejected` | same content hash | duplicate_content |
| `test_complete_metadata_approved` | all checks pass | approved |

## 8. Export contract tests

| Test | Skenario | Ekspektasi |
|---|---|---|
| `test_export_only_approved` | approved + quarantined input | only approved exported |
| `test_export_required_fields` | missing required field | validation fail |
| `test_manifest_created` | export run | manifest exists |
| `test_jsonl_one_object_per_line` | export output | valid JSONL |
| `test_no_raw_html_in_export` | raw HTML tags | rejected or cleaned |

## 9. Handoff tests

Future work:

| Test | Skenario | Ekspektasi |
|---|---|---|
| `test_rag_to_kaggle_adapter_accepts_export` | copy JSONL to rag-to-kaggle | adapter accepts |
| `test_downstream_validation_fails_quarantine` | quarantined record sent | validation fail |
| `test_no_direct_chroma_write` | scraper command | no Chroma dependency |

## 10. Documentation cadence test

Manual:

```text
After every 9 implementation commits, commit ke-10 must update docs.
```

If safety/source/data/handoff boundary changes, docs must be updated immediately.
