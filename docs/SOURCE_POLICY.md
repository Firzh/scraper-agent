# Source Policy — scraper-agent

Dokumen ini mendefinisikan kebijakan sumber untuk `scraper-agent`.

## 1. Public-web-only rule

`scraper-agent` hanya boleh mengambil data dari halaman web publik.

Allowed:

```text
- halaman publik tanpa login
- RSS publik
- sitemap publik
- artikel publik
- dokumentasi publik
- halaman institusi/perusahaan yang dapat diakses normal
```

Forbidden:

```text
- halaman login
- halaman berbayar/paywall
- captcha bypass
- dokumen internal
- dashboard admin
- file private
- data personal sensitif
- API key/token/password
- data kesehatan pribadi
- NIK/KTP/KK
- alamat personal
- nomor telepon personal dalam skala harvesting
```

## 2. Allowed domain rule

Setiap URL harus melewati `allowed_domains.txt`.

Contoh:

```text
example.com
docs.example.org
subdomain.example.ac.id
```

URL dari domain yang tidak ada di daftar harus diberi status:

```text
blocked_domain
```

## 3. Blocked pattern rule

`blocked_patterns.txt` digunakan untuk menolak URL atau konten yang berisiko.

Contoh pattern:

```text
/login
/admin
/dashboard
/private
/account
/cart
/checkout
token=
password=
session=
```

## 4. Blocked file extension rule

Default blocked extension:

```text
.zip
.rar
.7z
.exe
.dmg
.iso
.mp4
.mp3
.jpg
.jpeg
.png
.webp
.gif
```

PDF boleh diputuskan terpisah. Untuk scope awal, scraper-agent sebaiknya fokus pada HTML, bukan PDF.

## 5. Robots policy

Default policy:

```text
respect_robots_txt: true
```

Jika robots parser belum implemented, dokumentasi dan status harus jelas:

```text
robots_check_status = not_implemented
```

Pipeline tidak boleh mengklaim sudah patuh robots jika belum ada test dan implementasi.

## 6. Rate limit

Default:

```yaml
request_timeout_seconds: 20
sleep_between_requests_seconds: 2
max_pages_per_run: 20
max_html_size_mb: 5
```

## 7. User agent

Gunakan user agent yang jelas:

```yaml
user_agent: "scraper-agent-public-rag-staging/0.1"
```

## 8. Sensitive-content handling

Jika ditemukan konten sensitif:

```text
- jangan export sebagai approved
- masukkan quarantine
- tulis sanitizer warning
- simpan minimal metadata untuk audit
- jangan tampilkan nilai rahasia/token di log
```

## 9. No aggressive crawling

`scraper-agent` bukan crawler skala besar. Scope awal menggunakan seed URL manual dan max pages kecil.
