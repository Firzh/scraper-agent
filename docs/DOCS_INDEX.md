# Documentation Index — scraper-agent

Dokumen ini menjadi indeks dokumentasi teknis untuk `scraper-agent`.

Repo ini masih berada pada tahap dokumentasi/kontrak. Artinya, dokumen tidak boleh memberi kesan bahwa pipeline scraper sudah berjalan penuh sebelum command, test, dan output artefak tersedia.

## Dokumen wajib

| Dokumen | Status | Fungsi |
|---|---:|---|
| `IMPLEMENTATION_STATUS.md` | Wajib | Menjelaskan fitur yang sudah ada dan yang belum ada |
| `DEVELOPMENT_PLAN.md` | Wajib | Rencana pengembangan bertahap |
| `SCRAPER_BOUNDARY.md` | Wajib | Batas scope scraper-agent |
| `RAG_KAGGLE_HANDOFF_CONTRACT.md` | Wajib | Kontrak hubungan dengan `rag-to-kaggle` dan `ai-rag-local` |
| `SOURCE_POLICY.md` | Wajib | Kebijakan sumber dan etika crawling |
| `DATA_CONTRACT.md` | Wajib | Skema data staging dan export JSONL |
| `QUALITY_GATE.md` | Wajib | Sanitization, quarantine, approval, dan deduplication gate |
| `TEST_PLAN.md` | Wajib | Rencana pengujian |
| `DOCS_MAINTENANCE_POLICY.md` | Wajib | Aturan update dokumentasi 9+1 |
| `DOCS_MIGRATION_PLAN.md` | Wajib sementara | Panduan migrasi dari dokumen lama |

## Prinsip navigasi

1. README cukup memuat ringkasan dan link dokumen.
2. Status aktual harus dibaca dari `IMPLEMENTATION_STATUS.md`.
3. Rencana kerja harus dibaca dari `DEVELOPMENT_PLAN.md`.
4. Batas scope harus dibaca dari `SCRAPER_BOUNDARY.md`.
5. Kontrak handoff harus dibaca dari `RAG_KAGGLE_HANDOFF_CONTRACT.md`.
6. Format JSONL harus dibaca dari `DATA_CONTRACT.md`.

## Catatan boundary

`scraper-agent` bukan runtime RAG, bukan pipeline Kaggle, dan bukan pemilik Chroma utama. Repo ini hanya bertugas mengumpulkan, membersihkan, menilai, dan mengekspor data web publik yang sudah lolos quality gate.
