# Documentation Maintenance Policy — scraper-agent

Dokumen ini mengatur kapan dokumentasi harus diperbarui.

## 1. Aturan 9+1 commit

Setiap 9 commit implementasi utama, commit ke-10 wajib menjadi commit dokumentasi.

```text
9 implementation commits -> 1 documentation commit
```

Commit dokumentasi ke-10 minimal mengecek:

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

## 2. Dokumentasi wajib segera

Tidak perlu menunggu commit ke-10 jika perubahan menyentuh:

```text
- source policy
- allowed domain policy
- robots policy
- sensitive data policy
- data contract
- JSONL export schema
- handoff contract
- quality gate threshold
- quarantine rule
- Chroma boundary
- Kaggle boundary
- safety rule
```

## 3. Dokumen status harus jujur

`IMPLEMENTATION_STATUS.md` harus membedakan:

```text
Implemented
Not started
Planned
Future
Blocked
Deprecated
Archived
```

Dokumen tidak boleh menyebut fitur sebagai done sebelum ada:

```text
- command/script
- output artefak
- test atau minimal smoke check
- status update
```

## 4. Commit title dokumentasi

Rekomendasi:

```bash
git commit -m "docs(scraper): update implementation status and contracts"
```

Untuk siklus 9+1:

```bash
git commit -m "docs(scraper): refresh docs after implementation cycle"
```

## 5. Checklist sebelum commit dokumentasi

```text
[ ] README link benar
[ ] status implemented/pending benar
[ ] boundary tidak tumpang tindih dengan rag-to-kaggle
[ ] boundary tidak tumpang tindih dengan ai-rag-local
[ ] no direct Chroma main write
[ ] source policy public-only
[ ] JSONL schema sinkron
[ ] quality gate sinkron
[ ] test plan sinkron
[ ] legacy docs diarsipkan jika diganti
```
