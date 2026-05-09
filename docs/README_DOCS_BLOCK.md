## Dokumentasi teknis

| Dokumen | Fungsi |
|---|---|
| `docs/DOCS_INDEX.md` | Peta dokumentasi teknis scraper-agent |
| `docs/IMPLEMENTATION_STATUS.md` | Status implementasi saat ini: mana yang sudah ada dan mana yang masih rencana |
| `docs/DEVELOPMENT_PLAN.md` | Rencana pengembangan jangka pendek berbasis kontrak |
| `docs/SCRAPER_BOUNDARY.md` | Batas scope scraper-agent |
| `docs/RAG_KAGGLE_HANDOFF_CONTRACT.md` | Kontrak handoff dari scraper-agent ke rag-to-kaggle dan ai-rag-local |
| `docs/SOURCE_POLICY.md` | Kebijakan sumber: public-only, robots, allowed domain, dan larangan scraping |
| `docs/DATA_CONTRACT.md` | Skema data staging dan JSONL export |
| `docs/QUALITY_GATE.md` | Aturan sanitization, quarantine, deduplication, dan approval |
| `docs/TEST_PLAN.md` | Rencana test dokumentasi dan pipeline scraper |
| `docs/DOCS_MAINTENANCE_POLICY.md` | Kebijakan update dokumentasi, termasuk aturan 9+1 commit |
| `docs/DOCS_MIGRATION_PLAN.md` | Panduan migrasi dari dokumen lama |

Catatan maintenance: setiap 9 commit implementasi utama, commit ke-10 wajib menjadi commit dokumentasi. Perubahan boundary, safety policy, source policy, data contract, atau handoff contract tetap wajib didokumentasikan segera walaupun belum mencapai commit ke-10.
