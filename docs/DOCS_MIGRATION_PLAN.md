# Documentation Migration Plan — scraper-agent

Dokumen ini memandu migrasi dokumentasi lama ke struktur baru.

## 1. Tujuan

Repo saat ini masih berada pada tahap dokumentasi awal. Dokumen lama `SCRAPER_AGENT_DEV.md` berisi rencana awal yang berguna, tetapi perlu dipecah menjadi dokumen kontrak yang lebih terstruktur.

## 2. File lama

```text
SCRAPER_AGENT_DEV.md
```

File ini boleh:

```text
- tetap ada sebagai legacy reference
- atau dipindahkan ke docs/_archive/<stamp>/SCRAPER_AGENT_DEV.old.md
```

Saran awal: archive agar README baru menjadi entry point utama.

## 3. File baru

```text
README.md
docs/DOCS_INDEX.md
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
docs/README_DOCS_BLOCK.md
docs/COMMIT_TITLES.md
```

## 4. Bash migration sketch

```bash
STAMP="2026-05-10-docs-contract-baseline"
mkdir -p "docs/_archive/$STAMP"

[ -f README.md ] && cp README.md "docs/_archive/$STAMP/README.backup.md"
[ -f SCRAPER_AGENT_DEV.md ] && mv SCRAPER_AGENT_DEV.md "docs/_archive/$STAMP/SCRAPER_AGENT_DEV.old.md"

cp -v "$PACK"/docs/*.md docs/
cp -v "$PACK"/README_DOCS_BLOCK.md docs/README_DOCS_BLOCK.md
cp -v "$PACK"/COMMIT_TITLES.md docs/COMMIT_TITLES.md
```

## 5. Acceptance criteria

```text
- README menjadi entry point utama
- SCRAPER_AGENT_DEV.md tidak lagi menjadi source of truth utama
- status implemented/pending jelas
- source policy jelas
- data contract jelas
- handoff contract jelas
- quality gate jelas
- aturan 9+1 commit tercatat
```

## 6. Post-migration check

```bash
git diff --check
grep -RIn "Chroma main\|Chroma utama\|promote" README.md docs --exclude-dir=_archive || true
grep -RIn "SCRAPER_AGENT_DEV.md" README.md docs --exclude-dir=_archive || true
git status --short
git diff --stat
```
