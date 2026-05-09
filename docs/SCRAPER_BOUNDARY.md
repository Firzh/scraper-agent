# Scraper Boundary — scraper-agent

Dokumen ini menjelaskan batas scope `scraper-agent`.

## 1. Definisi

`scraper-agent` adalah pipeline staging untuk mengambil data web publik secara aman, menyimpannya secara terstruktur, membersihkannya, memeriksanya, dan mengekspornya sebagai JSONL approved untuk downstream pipeline.

## 2. In scope

`scraper-agent` boleh melakukan:

```text
- membaca seed URL manual
- mengecek allowed domain
- mengecek blocked pattern dan extension
- mengecek robots policy jika sudah tersedia
- melakukan fetch HTML publik
- menyimpan raw HTML lokal
- menyimpan response metadata
- melakukan light parsing
- melakukan sanitization
- melakukan quarantine
- melakukan quality gate
- melakukan deduplication berbasis hash
- membuat source registry
- membuat crawl log
- membuat approved JSONL export
- membuat manifest export
```

## 3. Out of scope

`scraper-agent` tidak boleh melakukan:

```text
- bypass login
- bypass captcha
- bypass paywall
- scraping data private
- scraping data personal sensitif
- aggressive crawling
- scraping internal office files
- menyimpan API key/token/password dari halaman
- membuat embedding final
- menulis ke ChromaDB
- promote ke main Chroma
- menjalankan RAG answer generation
- menjalankan benchmark retrieval produksi
- membuat Kaggle notebook
- menganggap hasil export sebagai production-ready tanpa downstream validation
```

## 4. Boundary dengan ai-rag-local

`ai-rag-local` adalah pemilik:

```text
- RAG runtime
- Chroma utama
- local sandbox compare
- promote gate
- graph/retrieval/compressor/evidence pack
- final parser/chunker untuk runtime RAG
```

`scraper-agent` hanya menyediakan input web yang sudah distaging dan disanitasi.

## 5. Boundary dengan rag-to-kaggle

`rag-to-kaggle` adalah pemilik:

```text
- normalisasi output scraper
- validasi output package
- embedding experiment
- local-embedding import mode
- Chroma sandbox import
- retrieval benchmark
- report/risk label/recommendation
```

`scraper-agent` hanya menghasilkan:

```text
data/web_export/web_export_for_rag_to_kaggle.jsonl
data/web_export/manifest.json
```

## 6. Boundary dengan selfdev

SelfDev menjadi inspirasi pola kontrak:

```text
- contract-first
- failure-first
- deterministic before autonomous
- artifact-based
- safety gate
- no hidden write action
```

Namun, `scraper-agent` tidak bergantung langsung pada SelfDev. Repo ini cukup mengadopsi gaya dokumentasi, boundary, dan maintenance cadence.

## 7. Authority rule

| Aksi | Pemilik |
|---|---|
| Fetch public HTML | scraper-agent |
| Approve/quarantine scraped page | scraper-agent |
| Export approved JSONL | scraper-agent |
| Normalize for Kaggle contract | rag-to-kaggle |
| Embed data | rag-to-kaggle or ai-rag-local sandbox, sesuai phase |
| Import to Chroma sandbox | rag-to-kaggle / ai-rag-local sandbox |
| Promote to Chroma utama | ai-rag-local only |
| Generate RAG answer | ai-rag-local only |
