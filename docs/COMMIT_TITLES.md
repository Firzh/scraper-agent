# Commit Titles — scraper-agent Documentation Sync

## Commit utama yang disarankan

```bash
git commit -m "docs(scraper): add contract-first boundary and handoff docs"
```

## Alternatif

```bash
git commit -m "docs(scraper): align source policy, data contract, and maintenance cadence"
```

```bash
git commit -m "docs(scraper): document public-web staging and rag handoff contract"
```

## Jika sekaligus mengarsipkan dokumen lama

```bash
git commit -m "docs(scraper): add boundary docs and archive legacy dev plan"
```

## Commit berikutnya setelah dokumentasi

```bash
git commit -m "chore(scraper): create documented project folder skeleton"
```

```bash
git commit -m "feat(scraper): add config loader and allowed-domain guard"
```

```bash
git commit -m "feat(scraper): add deterministic public html collector"
```

## Aturan 9+1

Setiap 9 commit implementasi utama, commit ke-10 wajib menjadi commit dokumentasi.

Contoh:

```text
1  feat(...)
2  feat(...)
3  test(...)
4  feat(...)
5  fix(...)
6  feat(...)
7  test(...)
8  refactor(...)
9  feat(...)
10 docs(...)
```

Commit dokumentasi ke-10 minimal mengecek:

```text
README.md
docs/IMPLEMENTATION_STATUS.md
docs/DEVELOPMENT_PLAN.md
docs/SCRAPER_BOUNDARY.md
docs/RAG_KAGGLE_HANDOFF_CONTRACT.md
docs/DATA_CONTRACT.md
docs/QUALITY_GATE.md
docs/TEST_PLAN.md
docs/DOCS_MAINTENANCE_POLICY.md
```
