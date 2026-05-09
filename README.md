# scraper-agent

`scraper-agent` is a public-web staging pipeline for RAG data preparation.

The project collects public HTML from allowed sources, stores raw and parsed data locally, sanitizes content, applies a quality gate, quarantines risky records, and exports approved JSONL for downstream validation.

It does not write to ChromaDB, does not generate production embeddings, does not promote data to the main RAG collection, and does not run Kaggle notebooks.

## Current status

| Area | Status |
|---|---|
| Initial development note | Available in legacy `SCRAPER_AGENT_DEV.md` or archive |
| Contract-first documentation | Added |
| Source policy | Documented |
| Data contract | Documented |
| Quality gate | Documented |
| Runtime scraper scripts | Not yet implemented |
| rag-to-kaggle adapter | Future handoff |
| Chroma integration | Out of scope for scraper-agent |

## Intended flow

```text
seed URL
→ source policy check
→ fetch public HTML
→ raw HTML + response metadata
→ light parse
→ sanitize
→ quality gate
→ approved/quarantine
→ export approved JSONL
→ rag-to-kaggle downstream validation
```

## Documentation

| Document | Purpose |
|---|---|
| `docs/DOCS_INDEX.md` | Documentation map |
| `docs/IMPLEMENTATION_STATUS.md` | Current implementation status |
| `docs/DEVELOPMENT_PLAN.md` | Short-term development plan |
| `docs/SCRAPER_BOUNDARY.md` | Scope boundary |
| `docs/RAG_KAGGLE_HANDOFF_CONTRACT.md` | Handoff contract |
| `docs/SOURCE_POLICY.md` | Public source and crawling policy |
| `docs/DATA_CONTRACT.md` | JSONL and registry schema |
| `docs/QUALITY_GATE.md` | Approval, quarantine, and quality rules |
| `docs/TEST_PLAN.md` | Test plan |
| `docs/DOCS_MAINTENANCE_POLICY.md` | Documentation maintenance policy |

## Documentation cadence

Every 9 main implementation commits, the 10th commit must update documentation. Boundary, source policy, safety, data contract, quality gate, or handoff changes must be documented immediately even before the 10th commit.
