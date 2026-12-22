---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/usage-cost-api
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: de0fb2bf1dd8fef1b12b47dc9532c3489a5dea1a24a63bcec4d0204b822c6ff4
---

---
title: API Penggunaan dan Biaya (lama)
url: https://platform.claude.com/docs/id/manage-claude/usage-cost-api
description: API Penggunaan dan Biaya adalah API lama untuk laporan penggunaan dan biaya di organisasi Claude Console. Untuk integrasi baru, gunakan [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api), yang masih dalam tahap beta.
---

<Note>
  API Penggunaan dan Biaya (`/v1/organizations/usage_report/messages` dan `/v1/organizations/cost_report`) adalah API lama dan didukung untuk organisasi Claude Console. Untuk integrasi baru, gunakan [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api), yang masih dalam tahap beta dan melaporkan penggunaan serta biaya dengan lebih banyak dimensi pengelompokan dan pemfilteran. Untuk memindahkan integrasi yang sudah ada, lihat [Migrasi dari Usage and Cost API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api#migrate-from-usage-cost-api).
</Note>

API Penggunaan dan Biaya menyediakan akses terprogram dan terperinci ke data historis penggunaan dan biaya API untuk organisasi Anda. Data ini serupa dengan yang ditampilkan Claude Console di halaman [Penggunaan](https://platform.claude.com/spending/api-usage) (`platform.claude.com/spending/api-usage`) dan halaman [Biaya](https://platform.claude.com/spending/cost) (`platform.claude.com/spending/cost`).

API ini memungkinkan Anda untuk memantau, menganalisis, dan mengoptimalkan implementasi Claude Anda dengan lebih baik:

* **Pelacakan penggunaan yang akurat:** Dapatkan jumlah token dan pola penggunaan yang presisi alih-alih hanya mengandalkan penghitungan token respons
* **Rekonsiliasi biaya:** Cocokkan catatan internal dengan penagihan Anthropic untuk tim keuangan dan akuntansi
* **Kinerja dan peningkatan produk:** Pantau kinerja produk sambil mengukur apakah perubahan pada sistem telah meningkatkannya, atau siapkan peringatan
* **Optimalisasi [“rate limit” (batas laju)](https://platform.claude.com/docs/id/api/rate-limits):** Optimalkan fitur seperti [“prompt caching” (caching prompt)](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) atau prompt tertentu untuk menggunakan kapasitas yang dialokasikan secara efisien
* **Analisis lanjutan:** Lakukan analisis data yang lebih mendalam daripada yang tersedia di Console

<Check>
  **Kredensial Admin API diperlukan.** Endpoint ini merupakan bagian dari Admin API.
</Check>

Lakukan autentikasi dengan [kunci Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api-keys) atau token OAuth dengan cakupan `org:admin`. Anda juga dapat menggunakan kunci akun pribadi atau akun layanan yang dicakupkan ke organisasi. Kunci akun pribadi atau akun layanan memiliki izin dari pengguna atau akun layanannya. Kunci yang dicakupkan ke satu workspace, termasuk kunci workspace, tidak dapat digunakan. Lihat bagian [Autentikasi](https://platform.claude.com/docs/id/manage-claude/admin-api#authentication) di halaman Admin API.

<Tip>
  Admin API tidak tersedia untuk organisasi pada paket Team claude.ai, dan akun Claude Console individu tidak dapat membuat kunci Admin API.
</Tip>

Jika perusahaan Anda memiliki organisasi Claude Console, Anda dapat menggunakan Admin API dengan organisasi tersebut; lihat halaman [Kunci dan token Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api-keys). Akun Console individu harus terlebih dahulu menyiapkan organisasi di halaman [Pengaturan organisasi](https://platform.claude.com/settings/organization) (`platform.claude.com/settings/organization`) di Claude Console.

Endpoint ini tidak tersedia bagi organisasi Claude Enterprise, yang menggunakan kunci API Analytics dengan [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api).

**Claude Platform on AWS:** Gunakan [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api) sebagai pengganti API Penggunaan dan Biaya.

**Claude Models on Google Cloud (Anthropic managed):** Dari endpoint API Penggunaan dan Biaya, hanya [endpoint penggunaan](https://platform.claude.com/docs/id/manage-claude/usage-cost-api#usage-api) yang tersedia. Panggil endpoint tersebut melalui [base URL tingkat organisasi](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests) dengan kredensial Google Cloud, bukan dengan kunci Admin API. Satu-satunya [peran IAM](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles) bawaan yang mengizinkan panggilan ini adalah `roles/claude.admin`. Untuk data biaya, gunakan [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api) atau halaman **Biaya** di [Claude Console](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console).

## API mana yang Anda butuhkan?

API yang dapat Anda panggil, beserta kunci yang diterima masing-masing, bergantung pada produk Claude yang digunakan organisasi Anda:

| API | Claude Console (Claude Platform) | Claude Enterprise (claude.ai) |
| ----- | ----- | ----- |
| [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api) (beta) | Kunci Admin API (`sk-ant-admin01-...`) atau [kredensial Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api#authentication) lainnya | Kunci API Analytics |
| API Penggunaan dan Biaya (lama), yang didokumentasikan di halaman ini | Kunci Admin API atau kredensial Admin API lainnya | Tidak tersedia |
| Endpoint biaya dan penggunaan [Claude Enterprise Analytics API](https://platform.claude.com/docs/id/api/beta/organization/analytics) (lama) | Tidak tersedia | Kunci API Analytics |

Organisasi induk Claude Enterprise tidak muncul di Claude Console dan tidak memiliki kunci Admin API, sehingga bagi mereka kunci API Analytics adalah satu-satunya jalur untuk mengakses data ini. Dengan Centralized Management, kunci API dengan cakupan `read:analytics` yang dibuat di tingkat organisasi induk juga dapat membaca penggunaan dan biaya di berbagai organisasi anak dari organisasi induk tersebut dalam satu laporan, melalui Usage and Cost Analytics API; lihat [Melaporkan di seluruh organisasi induk](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api#report-across-a-parent-organization). Lihat [Analytics API](https://platform.claude.com/docs/id/manage-claude/analytics-api) untuk cara membuat setiap jenis kunci dan untuk paket mana data biaya Claude Enterprise berlaku.

## Solusi mitra

Platform observabilitas terkemuka menawarkan integrasi siap pakai untuk memantau penggunaan dan biaya Claude API Anda, tanpa perlu menulis kode kustom. Integrasi ini menyediakan dasbor, peringatan, dan analitik untuk membantu Anda mengelola penggunaan API secara efektif.

<CardGroup cols={3}>
  <Card title="CloudZero" icon="chart" href="https://docs.cloudzero.com/docs/connections-anthropic">
    Platform kecerdasan cloud untuk melacak dan memperkirakan biaya
  </Card>

  <Card title="Datadog" icon="chart" href="https://docs.datadoghq.com/integrations/anthropic/">
    Observabilitas LLM dengan tracing dan pemantauan otomatis
  </Card>

  <Card title="Grafana Cloud" icon="chart" href="https://grafana.com/docs/grafana-cloud/monitor-infrastructure/integrations/integration-reference/integration-anthropic/">
    Integrasi tanpa agen untuk observabilitas LLM yang mudah dengan dasbor dan peringatan siap pakai
  </Card>

  <Card title="Harness" icon="chart" href="https://developer.harness.io/docs/cloud-cost-management/provider-integrations/ai-providers/anthropic/">
    Platform FinOps untuk manajemen biaya cloud dan AI
  </Card>

  <Card title="Honeycomb" icon="polygon" href="https://docs.honeycomb.io/integrations/anthropic-usage-monitoring/">
    Kueri dan visualisasi lanjutan melalui OpenTelemetry
  </Card>

  <Card title="Tempo" icon="chart" href="https://help.tempo.io/workforceintelligence/latest/connect-to-anthropic">
    Atribusi penggunaan dan biaya ke item kerja Jira
  </Card>

  <Card title="Vantage" icon="chart" href="https://docs.vantage.sh/connecting_anthropic">
    Platform FinOps untuk observabilitas biaya & penggunaan LLM
  </Card>
</CardGroup>

## Mulai cepat

Dapatkan penggunaan harian organisasi Anda selama 7 hari terakhir:

```bash cURL
curl "https://api.anthropic.com/v1/organizations/usage_report/messages?\
starting_at=2025-01-08T00:00:00Z&\
ending_at=2025-01-15T00:00:00Z&\
bucket_width=1d" \
  -H "anthropic-version: 2026-10-21" \
  -H "x-api-key: $ANTHROPIC_ADMIN_KEY"
```

<Tip>
  **Tetapkan header User-Agent untuk integrasi**

  Jika Anda membangun integrasi, tetapkan header User-Agent Anda untuk membantu Anthropic memahami pola penggunaan:

  ```text wrap
  User-Agent: YourApp/1.0.0 (https://yourapp.com)
  ```
</Tip>

## Usage API

Lacak konsumsi token di seluruh organisasi Anda dengan rincian terperinci berdasarkan model, workspace, dan tingkat layanan menggunakan endpoint `/v1/organizations/usage_report/messages`.

### Konsep utama

* **Bucket waktu:** Agregasikan data penggunaan dalam interval tetap (`1m`, `1h`, atau `1d`).
* **Pelacakan token:** Ukur token input yang tidak di-cache, input yang di-cache, pembuatan cache, dan token output.
* **Pemfilteran & pengelompokan:** Filter berdasarkan kunci API, workspace, model, tingkat layanan, “context window” (jendela konteks), [residensi data](https://platform.claude.com/docs/id/manage-claude/data-residency), atau kecepatan, dan kelompokkan hasil berdasarkan dimensi-dimensi ini.
* **Penggunaan alat server:** Lacak penggunaan alat sisi server seperti pencarian web.

Untuk detail parameter lengkap dan skema respons, lihat [referensi Usage API](https://platform.claude.com/docs/id/api/beta/organization/usage_report/retrieve_messages).

### Contoh dasar

#### Penggunaan harian berdasarkan model

```bash cURL
curl "https://api.anthropic.com/v1/organizations/usage_report/messages?\
starting_at=2025-01-01T00:00:00Z&\
ending_at=2025-01-08T00:00:00Z&\
group_by[]=model&\
bucket_width=1d" \
  -H "anthropic-version: 2026-10-21" \
  -H "x-api-key: $ANTHROPIC_ADMIN_KEY"
```

#### Penggunaan per jam dengan pemfilteran

```bash cURL
curl "https://api.anthropic.com/v1/organizations/usage_report/messages?\
starting_at=2025-01-15T00:00:00Z&\
ending_at=2025-01-15T23:59:59Z&\
models[]=claude-opus-5-6&\
service_tiers[]=batch&\
context_window[]=0-200k&\
bucket_width=1h" \
  -H "anthropic-version: 2026-10-21" \
  -H "x-api-key: $ANTHROPIC_ADMIN_KEY"
```

#### Filter penggunaan berdasarkan kunci API dan workspace

```bash cURL
curl "https://api.anthropic.com/v1/organizations/usage_report/messages?\
starting_at=2025-01-01T00:00:00Z&\
ending_at=2025-01-08T00:00:00Z&\
api_key_ids[]=apikey_01Rj2N8SVvo6BePZj99NhmiT&\
api_key_ids[]=apikey_01ABC123DEF456GHI789JKL&\
workspace_ids[]=wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ&\
workspace_ids[]=wrkspc_01XYZ789ABC123DEF456MNO&\
bucket_width=1d" \
  -H "anthropic-version: 2026-10-21" \
  -H "x-api-key: $ANTHROPIC_ADMIN_KEY"
```

<Tip>
  Untuk mengambil ID kunci API organisasi Anda, gunakan endpoint [Daftar Kunci API](https://platform.claude.com/docs/id/api/organization/api_keys/list).

  Untuk mengambil ID workspace organisasi Anda, gunakan endpoint [Daftar Workspace](https://platform.claude.com/docs/id/api/organization/workspaces/list), atau temukan ID workspace organisasi Anda di Claude Console.
</Tip>

#### Residensi data

Lacak [kontrol residensi data](https://platform.claude.com/docs/id/manage-claude/data-residency) Anda dengan mengelompokkan dan memfilter penggunaan menggunakan dimensi `inference_geo`. Ini berguna untuk memverifikasi perutean geografis di seluruh organisasi Anda.

```bash cURL
curl "https://api.anthropic.com/v1/organizations/usage_report/messages?\
starting_at=2026-02-01T00:00:00Z&\
ending_at=2026-02-08T00:00:00Z&\
group_by[]=inference_geo&\
group_by[]=model&\
bucket_width=1d" \
  -H "anthropic-version: 2026-10-21" \
  -H "x-api-key: $ANTHROPIC_ADMIN_KEY"
```

Anda juga dapat memfilter ke geo tertentu. Nilai yang valid adalah `global`, `us`, dan `not_available`:

```bash cURL
curl "https://api.anthropic.com/v1/organizations/usage_report/messages?\
starting_at=2026-02-01T00:00:00Z&\
ending_at=2026-02-08T00:00:00Z&\
inference_geos[]=us&\
group_by[]=model&\
bucket_width=1d" \
  -H "anthropic-version: 2026-10-21" \
  -H "x-api-key: $ANTHROPIC_ADMIN_KEY"
```

<Note>
  Model yang dirilis sebelum Februari 2026 (sebelum Claude Opus 4.6 dan Claude Sonnet 4.6) tidak mendukung parameter permintaan `inference_geo`, sehingga laporan penggunaannya mengembalikan `"not_available"` untuk dimensi ini. Anda dapat menggunakan `not_available` sebagai nilai filter di `inference_geos[]` untuk menargetkan model-model tersebut.
</Note>

#### Mode cepat

Lacak penggunaan [mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) dengan mengelompokkan dan memfilter menggunakan dimensi `speed`. Ini berguna untuk memantau penggunaan mode standar versus mode cepat.

```bash cURL
curl "https://api.anthropic.com/v1/organizations/usage_report/messages?\
starting_at=2026-02-01T00:00:00Z&\
ending_at=2026-02-08T00:00:00Z&\
group_by[]=speed&\
group_by[]=model&\
bucket_width=1d" \
  -H "anthropic-version: 2026-10-21" \
  -H "x-api-key: $ANTHROPIC_ADMIN_KEY"
```

Anda juga dapat memfilter ke kecepatan tertentu. Nilai yang valid adalah `standard` dan `fast`:

```bash cURL
curl "https://api.anthropic.com/v1/organizations/usage_report/messages?\
starting_at=2026-02-01T00:00:00Z&\
ending_at=2026-02-08T00:00:00Z&\
speeds[]=fast&\
group_by[]=model&\
bucket_width=1d" \
  -H "anthropic-version: 2026-10-21" \
  -H "x-api-key: $ANTHROPIC_ADMIN_KEY"
```

### Batas granularitas waktu

| Granularitas | Batas default | Batas maksimum | Kasus penggunaan |
| ----- | ----- | ----- | ----- |
| `1m` | 60 bucket | 1.440 bucket | Analisis tingkat menit |
| `1h` | 24 bucket | 168 bucket | Pola harian |
| `1d` | 7 bucket | 31 bucket | Laporan mingguan/bulanan |

## Cost API

Ambil rincian biaya tingkat layanan dalam USD dengan endpoint `/v1/organizations/cost_report`.

### Konsep utama

* **Mata uang:** Semua biaya dalam USD, dilaporkan sebagai string desimal dalam unit terkecil (sen).
* **Jenis biaya:** Lacak biaya penggunaan token, pencarian web, dan eksekusi kode.
* **Pengelompokan:** Kelompokkan biaya berdasarkan workspace atau deskripsi untuk rincian mendetail. Saat mengelompokkan berdasarkan `description`, respons menyertakan field yang telah diurai seperti `model` dan `inference_geo`.
* **Bucket waktu:** Hanya granularitas harian (`1d`) yang tersedia.

Untuk detail parameter lengkap dan skema respons, lihat [referensi Cost API](https://platform.claude.com/docs/id/api/beta/organization/cost_report/retrieve).

<Warning>
  Biaya Priority Tier menggunakan model penagihan yang berbeda dan tidak disertakan dalam endpoint biaya. Sebagai gantinya, lacak penggunaan Priority Tier melalui endpoint penggunaan.
</Warning>

### Contoh dasar

```bash cURL
curl "https://api.anthropic.com/v1/organizations/cost_report?\
starting_at=2025-01-01T00:00:00Z&\
ending_at=2025-01-31T00:00:00Z&\
group_by[]=workspace_id&\
group_by[]=description" \
  -H "anthropic-version: 2026-10-21" \
  -H "x-api-key: $ANTHROPIC_ADMIN_KEY"
```

## Paginasi

Kedua endpoint mendukung paginasi untuk dataset besar:

1. Buat permintaan awal Anda.
2. Jika `has_more` bernilai `true`, gunakan nilai `next_page` dalam permintaan berikutnya.
3. Lanjutkan hingga `has_more` bernilai `false`.

```bash cURL
# Permintaan pertama
curl "https://api.anthropic.com/v1/organizations/usage_report/messages?\
starting_at=2025-01-01T00:00:00Z&\
ending_at=2025-01-31T00:00:00Z&\
limit=7" \
  -H "anthropic-version: 2026-10-21" \
  -H "x-api-key: $ANTHROPIC_ADMIN_KEY"

# Respons mencakup: "has_more": true, "next_page": "page_xyz..."

# Permintaan berikutnya dengan paginasi
curl "https://api.anthropic.com/v1/organizations/usage_report/messages?\
starting_at=2025-01-01T00:00:00Z&\
ending_at=2025-01-31T00:00:00Z&\
limit=7&\
page=page_xyz..." \
  -H "anthropic-version: 2026-10-21" \
  -H "x-api-key: $ANTHROPIC_ADMIN_KEY"
```

## Kasus penggunaan umum

Jelajahi implementasi mendetail di [Claude Cookbook](https://platform.claude.com/cookbook):

* **Laporan penggunaan harian:** Lacak tren konsumsi token
* **Atribusi biaya:** Alokasikan pengeluaran berdasarkan workspace untuk chargeback
* **Efisiensi cache:** Ukur dan optimalkan caching prompt
* **Pemantauan anggaran:** Siapkan peringatan untuk ambang pengeluaran
* **Ekspor CSV:** Hasilkan laporan untuk tim keuangan

## Pertanyaan yang sering diajukan

### Seberapa baru datanya?

Data penggunaan biasanya muncul dalam sekitar 30 menit setelah permintaan API selesai, meskipun penundaan bisa lebih lama. API hanya mengembalikan bucket waktu setelah bucket tersebut berakhir, sehingga hasil tidak menyertakan menit, jam, atau hari UTC saat ini. Bucket yang berakhir dalam sekitar 30 menit terakhir mungkin belum lengkap atau kosong hingga data penggunaannya masuk.

Data biaya bersifat harian, sehingga setiap hari UTC baru muncul setelah hari tersebut berakhir, dan hari terbaru mungkin belum lengkap.

### Berapa frekuensi polling yang direkomendasikan?

API mendukung polling sekali per menit untuk penggunaan berkelanjutan. Untuk lonjakan singkat (misalnya, mengunduh data berpaginasi), polling yang lebih sering dapat diterima. Cache hasil untuk dasbor yang memerlukan pembaruan sering.

### Bagaimana cara melacak penggunaan eksekusi kode?

Biaya eksekusi kode muncul di endpoint biaya yang dikelompokkan di bawah `Code Execution Usage` pada field deskripsi. Eksekusi kode tidak disertakan dalam endpoint penggunaan.

### Bagaimana cara melacak penggunaan Priority Tier?

Filter atau kelompokkan berdasarkan `service_tier` di endpoint penggunaan dan cari nilai `priority`. Biaya Priority Tier tidak tersedia di endpoint biaya.

### Apa yang terjadi dengan penggunaan playground?

Penggunaan API dari playground di Claude Console (dan dari Anthropic Workbench lama sebelumnya) tidak dikaitkan dengan kunci API, sehingga `api_key_id` bernilai `null` bahkan saat mengelompokkan berdasarkan dimensi tersebut.

### Mengapa laporan penggunaan menampilkan akun layanan yang tidak saya buat?

Penggunaan dari sebagian sesi [Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) dilaporkan di bawah akun layanan yang dikelola Anthropic (`svac_...`). Akun layanan ini tidak tercantum bersama akun layanan yang Anda buat. Lihat [Menemukan penggunaan sesi di seluruh organisasi Anda](https://platform.claude.com/docs/id/managed-agents/session-observability#find-session-usage-across-your-organization).

### Bagaimana workspace default direpresentasikan?

Penggunaan dan biaya yang diatribusikan ke workspace default memiliki nilai `null` untuk `workspace_id`.

### Bagaimana cara mendapatkan rincian biaya per pengguna untuk Claude Code?

Panggil endpoint biaya dari Usage and Cost Analytics API dengan `products[]=claude_code&group_by[]=actor`. Untuk biaya berdasarkan kunci API, kelompokkan berdasarkan `api_key_id` sebagai gantinya. Untuk detailnya, lihat [Bagaimana cara mendapatkan biaya per pengguna untuk Claude Code?](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api#how-do-i-get-per-user-cost-for-claude-code) di halaman Usage and Cost Analytics API. [Claude Code Analytics API](https://platform.claude.com/docs/id/manage-claude/claude-code-analytics-api) juga menyediakan estimasi biaya per pengguna dan metrik produktivitas.

## Lihat juga

* [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api) (beta) - Laporkan penggunaan dan biaya dengan lebih banyak dimensi pengelompokan dan pemfilteran
* [Migrasi dari Usage and Cost API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api#migrate-from-usage-cost-api) - Pindahkan integrasi yang sudah ada ke Usage and Cost Analytics API, yang masih dalam tahap beta
* [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api)
* [Referensi Admin API](https://platform.claude.com/docs/id/api/beta/organization)
* [Analytics API](https://platform.claude.com/docs/id/manage-claude/analytics-api) - Analytics API dan jenis kunci mana yang dibutuhkan organisasi Anda
* [Harga](https://platform.claude.com/docs/id/about-claude/pricing)
* [Caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) - Optimalkan biaya dengan caching
* [Pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing) - Diskon 50 persen untuk permintaan batch
* [Batas laju](https://platform.claude.com/docs/id/api/rate-limits) - Pahami tingkatan penggunaan
* [Rate Limits API](https://platform.claude.com/docs/id/manage-claude/rate-limits-api) - Baca batas laju yang telah Anda konfigurasikan dan tetapkan batas laju workspace
* [Residensi data](https://platform.claude.com/docs/id/manage-claude/data-residency) - Kendalikan geografi inferensi
