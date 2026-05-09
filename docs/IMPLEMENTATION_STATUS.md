# Implementation Status — scraper-agent

Status dokumen ini disusun untuk mencegah kebingungan antara rencana dan implementasi.

## 1. Status ringkas

| Area | Status |
|---|---|
| Dokumentasi awal `SCRAPER_AGENT_DEV.md` | Ada |
| Kontrak boundary detail | Baru ditambahkan melalui dokumen ini |
| Source policy public-only | Direncanakan / terdokumentasi |
| Data contract JSONL | Direncanakan / terdokumentasi |
| Folder skeleton | Belum dipastikan |
| Config loader | Belum implemented |
| Allowed-domain guard | Belum implemented |
| Robots policy check | Belum implemented |
| HTML collector | Belum implemented |
| Response metadata writer | Belum implemented |
| Light parser | Belum implemented |
| Sanitizer | Belum implemented |
| Quality gate | Belum implemented |
| Quarantine flow | Belum implemented |
| Export JSONL handoff | Belum implemented |
| Integration dengan `rag-to-kaggle` | Future handoff, belum runtime |
| Integration dengan Chroma | Tidak termasuk scope awal |

## 2. Implemented

Saat dokumen ini dibuat, repo publik hanya menunjukkan dokumen pengembangan awal `SCRAPER_AGENT_DEV.md`. Dokumen tersebut sudah mendefinisikan tujuan, pipeline, batas etika/teknis, struktur folder rencana, workflow status, quality gate, konfigurasi, testing, dan roadmap. Dokumen tersebut juga sudah menyebut bahwa target awal adalah menghasilkan clean staged auditable JSONL, bukan langsung mendorong data ke Chroma utama.

## 3. Not yet implemented

| Area | Status | Catatan |
|---|---:|---|
| `configs/scraper.yaml` | Not started | Konfigurasi crawling |
| `configs/allowed_domains.txt` | Not started | Daftar domain yang boleh |
| `configs/blocked_patterns.txt` | Not started | Pola URL/konten yang dilarang |
| `configs/quality_rules.yaml` | Not started | Ambang quality gate |
| `data/seeds/seed_urls.txt` | Not started | Seed URL manual |
| `scripts/web_collect.py` | Not started | Fetch HTML publik |
| `scripts/web_parse.py` | Not started | Light parser |
| `scripts/web_sanitize.py` | Not started | Sanitization dan quarantine |
| `scripts/web_quality_check.py` | Not started | Quality gate |
| `scripts/web_export_for_rag_to_kaggle.py` | Not started | Export approved JSONL |
| `scripts/web_pipeline_status.py` | Not started | Status report |
| `registry/source_registry.jsonl` | Not started | Status per URL |
| `registry/crawl_log.jsonl` | Not started | Log fetch |
| `registry/rejected_urls.jsonl` | Not started | Log reject |
| `registry/content_hash_index.jsonl` | Not started | Dedup hash |
| Contract tests | Not started | Test skema dan boundary |

## 4. Current development position

```text
S0 Documentation and contract baseline
```

Sebelum menulis scraper runtime, repo harus punya kontrak yang jelas:

```text
source policy
data contract
quality gate
boundary
handoff contract
test plan
maintenance rule
```

## 5. Status yang tidak boleh diklaim

Dokumentasi tidak boleh menyatakan bahwa fitur berikut sudah tersedia sebelum benar-benar ada:

```text
- scraping otomatis penuh
- crawling multi-domain
- parsing robust
- sanitization sempurna
- export JSONL production-ready
- import ke rag-to-kaggle
- import ke Chroma sandbox
- promote ke Chroma utama
- Agent Zero orchestration
- LLM-based scraping
- scheduling otomatis
```

## 6. Aturan update dokumentasi 9+1

Setiap 9 commit implementasi utama, commit ke-10 wajib menjadi commit dokumentasi. Perubahan source policy, data contract, quality gate, boundary, atau handoff contract wajib didokumentasikan segera, walaupun belum mencapai commit ke-10.
