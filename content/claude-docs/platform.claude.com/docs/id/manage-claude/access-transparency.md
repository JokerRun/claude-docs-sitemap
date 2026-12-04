---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/access-transparency
fetched_at: 2026-12-04T02:15:15.330594Z
sha256: 946fef7fcb038ca1ffc6dcb2bae0b52c8bdf39955820fb814fbdeaef90d01b31
---

---
title: Access Transparency
url: https://platform.claude.com/docs/id/manage-claude/access-transparency
description: Terima catatan audit atas akses manusia terhadap data organisasi Anda oleh personel Anthropic melalui Compliance API.
---

Pelajari bagaimana “Access Transparency” (Transparansi Akses) membuat catatan atas akses manusia terhadap data organisasi Anda oleh personel Anthropic, apa saja yang dicakupnya, dan cara menerima event melalui Compliance API.

<Note>
  Ketika Access Transparency diaktifkan untuk organisasi Anda:

  * Setiap kali seorang karyawan Anthropic melihat data Anda yang disimpan (lihat [konten yang dicakup](https://platform.claude.com/docs/id/manage-claude/access-transparency#what-access-transparency-covers)), sebuah aktivitas `anthropic_access` ditulis ke [Activity Feed Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) Anda.
  * Akses hanya terjadi untuk peninjauan keamanan atau respons insiden. Lihat [Kode alasan](https://platform.claude.com/docs/id/manage-claude/access-transparency#reason-codes).

  Access Transparency tersedia bagi pelanggan yang memenuhi syarat. Untuk kelayakan, lihat ketentuan kontrak Anda atau hubungi perwakilan akun Anthropic Anda. Anthropic juga mengaktifkan Access Transparency ketika [menyetujui seluruh organisasi Anda untuk kunci yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/access-transparency#access-transparency-with-customer-managed-keys). Di Claude Platform atau Claude Models on Google Cloud (Anthropic managed), jika Anda mendapatkan akses melalui Enterprise Frontier Safeguards atau Enterprise Data Controls, melampirkan kunci pertama Anda akan mengaktifkan Access Transparency sebagai gantinya, kecuali fitur ini sudah aktif. Anda tidak dapat menonaktifkan Access Transparency di Claude Console atau melalui API.
</Note>

## Cara kerja Access Transparency

Personel Anthropic mengakses konten pelanggan hanya dalam kondisi yang telah ditetapkan. Access Transparency dirancang untuk membuat akses tersebut terlihat oleh Anda. Rancangan ini bertumpu pada prinsip-prinsip berikut:

* **Akses manusia hanya terjadi berdasarkan kode alasan yang dipublikasikan.**
* **Setiap kali manusia melihat konten Anda yang dicakup, hal itu dicatat.** Perangkat internal Anthropic yang dapat menjangkau konten Anda yang dicakup telah diinstrumentasi untuk memancarkan event pada setiap tampilan.
* **Event merepresentasikan akses manusia, bukan pemrosesan otomatis.** Sistem keamanan otomatis Anthropic memproses konten Anda dalam pipeline yang diamankan tanpa akses manusia interaktif; pemrosesan tersebut tidak menghasilkan event `anthropic_access`. Satu-satunya event yang dapat dipicu oleh pemrosesan otomatis adalah catatan preservasi `cmek_preserve` (lihat [Preservasi konten CMEK](https://platform.claude.com/docs/id/manage-claude/access-transparency#cmek-content-preservation)).
* **Event tiba di feed Anda yang sudah ada.** Aktivitas dapat diakses melalui [Activity Feed Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) Anda. Kredensial, audit, ekspor, dan integrasi SIEM yang sudah ada untuk Compliance API tetap berlaku.
* **Event bersifat tamper-evident (dapat mendeteksi perubahan).** Setiap event yang dicatat setelah [log transparansi](https://platform.claude.com/docs/id/manage-claude/access-transparency-log) (beta) organisasi Anda dibuat juga di-commit ke log tersebut. Log ini adalah catatan append-only yang ditandatangani, yang dapat Anda verifikasi secara independen dari sistem penyajian Anthropic.

## Apa yang dicakup Access Transparency

* **Konten yang dicakup:** Access Transparency mencakup konten prompt dan respons yang dikirim melalui Claude Messages API atau sesi Claude Code. Halaman [API dan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention) menjelaskan API dan fitur mana yang dicakup oleh ZDR. API dan fitur yang sama dicakup oleh Access Transparency.
* **Tampilan manual oleh personel Anthropic:** Tampilan manual atas konten Anda yang dicakup oleh peninjau Anthropic menghasilkan event.

## Apa yang tidak dicakup Access Transparency

* **Pemrosesan otomatis:** Penyajian model, pengklasifikasi keamanan, dan pipeline deteksi penyalahgunaan memproses konten Anda sebagai bagian dari operasi normal dan tidak menghasilkan event `anthropic_access`. Preservasi yang dipicu oleh pemrosesan otomatis memang menghasilkan event `cmek_preserve` (lihat [Preservasi konten CMEK](https://platform.claude.com/docs/id/manage-claude/access-transparency#cmek-content-preservation)).
* **Aktivitas organisasi Anda sendiri:** Panggilan API, tindakan admin, dan pembacaan Compliance API Anda dicakup oleh tipe event [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) standar.
* **Claude for Enterprise dan Claude Apps:** Seat claude.ai Enterprise, Claude for Work, Cowork, dan Claude in Chrome tidak dicakup.
* **Produk konsumen Claude:** paket Claude Free, Pro, Max, atau Ultra.
* **Platform yang dioperasikan mitra:** Claude Models on Google Cloud (Google managed) dan Amazon Bedrock. Lihat kontrol transparansi platform tersebut.
* **Apa pun yang tidak dicakup ZDR:** Produk yang tidak dicakup oleh ZDR (misalnya, Files API, aplikasi stateful yang di-host Anthropic, dan Batch API) tidak dicakup oleh Access Transparency. Lihat [Legacy zero data retention (Legacy ZDR)](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope) untuk detail tambahan.
* **Data di penyimpanan milik pelanggan:** Di Claude Platform (Claude API), Access Transparency tidak memiliki catatan untuk data di [penyimpanan milik pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-owned-storage).

## Memulai

Jika organisasi Anda memiliki [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) atau Enterprise Data Controls dan belum memiliki Access Transparency, Anda tidak perlu memintanya. Di Claude Platform atau Claude Models on Google Cloud (Anthropic managed), fitur ini aktif secara otomatis saat pertama kali Anda mulai menghubungkan penyimpanan milik pelanggan, melampirkan kunci yang dikelola pelanggan, atau menonaktifkan Anthropic Human Review.

Untuk mengaktifkan Access Transparency:

<Steps>
  <Step title="Minta Access Transparency">
    Hubungi perwakilan akun Anthropic Anda.
  </Step>

  <Step title="Anthropic meninjau kelayakan">
    Anthropic mengonfirmasi bahwa organisasi Anda memenuhi kriteria kelayakan dan mengaktifkan kapabilitas ini di tingkat organisasi.
  </Step>

  <Step title="Terima event melalui Compliance API">
    Aktivitas `anthropic_access` muncul di Activity Feed Anda yang sudah ada di bawah Compliance Access Key Anda yang sudah ada; tidak diperlukan endpoint atau kredensial baru.
  </Step>
</Steps>

Access Transparency diaktifkan di tingkat organisasi dan mencakup semua workspace. Pendaftaran per workspace saat ini tidak tersedia.

### Access Transparency dengan kunci yang dikelola pelanggan

Ketika Anthropic menyetujui seluruh organisasi Anda untuk [kunci enkripsi yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/cmek) (CMEK), Anthropic juga mengaktifkan Access Transparency untuk organisasi tersebut. Hal ini terjadi saat persetujuan, sebelum Anda melampirkan kunci. Di Claude Platform atau Claude Models on Google Cloud (Anthropic managed), jika Anda mendapatkan akses melalui Enterprise Frontier Safeguards atau Enterprise Data Controls, melampirkan kunci pertama Anda akan mengaktifkan Access Transparency sebagai gantinya, kecuali fitur ini sudah aktif. Anda tidak perlu meminta Access Transparency secara terpisah. Access Transparency tetap tidak mencakup konten di claude.ai. Lihat [Apa yang tidak dicakup Access Transparency](https://platform.claude.com/docs/id/manage-claude/access-transparency#what-access-transparency-does-not-cover).

Perhatikan hal-hal berikut tentang persetujuan tersebut:

* **Organisasi yang ditautkan:** Jika organisasi Anda ditautkan ke [organisasi induk](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#which-key-do-you-need), persetujuan tersebut tidak menjamin Access Transparency untuk organisasi Claude Console lain yang ditautkan ke induk tersebut, baik sekarang maupun nanti. Beberapa organisasi tersebut mungkin memilikinya.
* **Panggilan dari browser:** Organisasi yang mengaktifkan Access Transparency tidak dapat memanggil Claude API langsung dari browser. Lihat [Aplikasi berbasis browser](https://platform.claude.com/docs/id/manage-claude/authentication#browser-based-applications).

Persetujuan tersebut tidak mengubah pengaturan Compliance API Anda. Anthropic mencatat event Access Transparency bahkan saat Compliance API nonaktif, tetapi Anda hanya dapat membacanya saat Compliance API aktif. Untuk membacanya:

1. [Aktifkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api).
2. Baca [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) dengan [Compliance Access Key atau kunci Admin API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#which-key-do-you-need). Buat kunci Admin API setelah Anda mengaktifkan Compliance API, karena kunci yang dibuat sebelumnya tidak dapat membaca feed.

Di Claude Platform on AWS, masuk ke Claude Console dari AWS Console dengan peran Admin. Aktifkan sakelar **Compliance API** di halaman [Kepatuhan](https://platform.claude.com/data-controls/compliance). Kemudian, baca feed. Kebijakan IAM Anda harus mengizinkan `UpdateComplianceSettings` untuk sakelar dan [`ListComplianceActivities`](https://platform.claude.com/docs/id/api/claude-platform-on-aws-iam-actions#compliance) untuk feed. Kebijakan `AnthropicFullAccess` mencakup keduanya.

Tidak setiap organisasi yang menggunakan CMEK memiliki Access Transparency. Misalnya, fitur ini mungkin tidak diaktifkan dalam kasus-kasus berikut:

* Anthropic menyetujui workspace individual untuk CMEK, bukan seluruh organisasi Anda.
* Anthropic menyetujui organisasi Anda untuk CMEK sebelum 2 November 2026.

Untuk memeriksanya, hubungi perwakilan akun Anthropic Anda.

## Menerima event Access Transparency

Event Access Transparency dikirimkan sebagai tipe aktivitas `anthropic_access` pada Activity Feed Compliance API. Filter dengan `activity_types[]`:

```bash
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/activities" \
  --data-urlencode "activity_types[]=anthropic_access" \
  --data-urlencode "limit=50" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

Paginasi, pemfilteran rentang tanggal (`created_at.gte` / `.lt`), dan envelope respons (`has_more`, `first_id`, `last_id`) sama dengan bagian lain dari Activity Feed. Lihat [Mengkueri Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed).

Menonaktifkan Compliance API menghentikan akses Anda ke event Access Transparency, bukan pencatatannya. Activity Feed akan mengembalikan event tersebut setelah Compliance API diaktifkan kembali.

Setiap aktivitas `anthropic_access` membawa field Activity standar ditambah yang berikut:

| Field | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `id` | string | Pengidentifikasi unik untuk aktivitas ini |
| `accessed_at` | string RFC 3339 | Kapan akses terjadi. Mungkin lebih awal daripada saat aktivitas terlihat di feed Anda |
| `created_at` | string RFC 3339 | Kapan Anthropic mencatat event. Event biasanya menjadi terlihat di feed Anda tidak lama setelahnya; lihat [Waktu](https://platform.claude.com/docs/id/manage-claude/access-transparency-log#timing) untuk kapan hal ini dapat tertunda |
| `actor` | object | Selalu `{ "type": "anthropic_actor", "email_address": null }`. Identitas karyawan individual tidak diungkapkan |
| `accessor_department` | string | Tim Anthropic yang melakukan akses (misalnya, `Safeguards`) |
| `reason_code` | enum | Lihat [Kode alasan](https://platform.claude.com/docs/id/manage-claude/access-transparency#reason-codes) |
| `resource_details.type` | enum | Tipe resource, saat ini hanya `message`. Dapat diperluas untuk tipe resource di masa mendatang |
| `resource_details.id` | string atau null | Pengidentifikasi konten yang diakses |
| `resource_details.parent` | string atau null | Pengidentifikasi induk konten, misalnya ID percakapan yang berisi sebuah pesan. Saat ini `null` atau dihilangkan hingga resource dengan induk didukung |
| `organization_id` | string | Organisasi pemilik konten. Format ID bertag (`org_...`) |
| `organization_uuid` | string | Organisasi pemilik konten. Format UUID |
| `workspace_id` | string atau null | Workspace pemilik konten |
| `workspace_uuid` | string | Workspace pemilik konten. Format UUID. Ada ketika akses dibatasi pada sebuah workspace, dan tidak ada jika sebaliknya. Bukan salah satu [field leaf](https://platform.claude.com/docs/id/manage-claude/access-transparency-log#how-an-event-becomes-a-leaf) log transparansi, sehingga bukti inklusi tidak mencakupnya |
| `transparency_log_leaf_index` | integer | Posisi berbasis nol event dalam log transparansi (beta) organisasi Anda. Ada setiap kali event memiliki leaf, dan tidak ada jika sebaliknya. Lihat [Memverifikasi event Access Transparency dengan log transparansi](https://platform.claude.com/docs/id/manage-claude/access-transparency-log) |
| `user_profile_id` | string | [Profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles) yang di bawahnya konten yang diakses atau dipreservasi dibuat. Format ID bertag (`uprof_...`). Hanya ada ketika konten dibuat di bawah sebuah profil pengguna |

Contoh pesan JSON:

```json
{
  "id": "activity_013b013744txqZtFHLUaRqLr",
  "type": "anthropic_access",
  "created_at": "2026-06-08T17:12:09.812446Z",
  "accessed_at": "2026-06-08T17:12:06.478035Z",
  "organization_id": "org_0910d9133038914eta7i3vt",
  "actor": { "type": "anthropic_actor", "email_address": null },
  "resource_details": { "type": "message", "id": "msg_1234ABCD" },
  "accessor_department": "Safeguards",
  "reason_code": "safety_review",
  "organization_uuid": "5b236db4-3fb4-4bf3-a560-b5e266038a15",
  "transparency_log_leaf_index": 41
}
```

## Preservasi konten CMEK

Dalam kasus yang jarang terjadi, Anthropic mempreservasi konten tertentu melampaui jendela retensi standar (misalnya, ketika peninjauan keamanan mengonfirmasi konten yang sangat berbahaya yang harus disimpan untuk investigasi yang sedang berlangsung). Preservasi itu sendiri merupakan tindakan yang dicatat dan terlihat oleh pelanggan:

* **Event preservasi ditulis ke feed Anda.** Ketika konten dipreservasi, sebuah event dengan tipe `cmek_preserve` ditulis ke Activity Feed Compliance API Anda. Event preservasi membawa field yang sama dengan event `anthropic_access`; hanya tipe event-nya yang berbeda, sehingga parser yang menangani salah satunya dapat menangani keduanya. Lihat [Kode alasan](https://platform.claude.com/docs/id/manage-claude/access-transparency#reason-codes).
* **Event preservasi ditulis terlepas dari bagaimana preservasi tersebut dipicu.** Preservasi biasanya mengikuti peninjauan manusia atas konten, tetapi event ditulis baik preservasi dipicu oleh peninjau manusia maupun oleh pipeline keamanan otomatis: catatan tersebut mencerminkan bahwa status retensi konten Anda berubah, terlepas dari siapa yang mengubahnya.
* **Untuk organisasi CMEK, preservasi adalah perpindahan kunci yang terlihat.** Konten yang dipreservasi dienkripsi ulang di luar kunci yang dikelola pelanggan Anda sehingga investigasi dapat berlanjut secara independen dari kunci Anda. Event preservasi adalah catatan Anda bahwa hal ini terjadi. Semua konten lain yang disimpan tetap berada di bawah kunci Anda.

Filter event preservasi dengan cara yang sama seperti event akses:

```bash
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/activities" \
  --data-urlencode "activity_types[]=cmek_preserve" \
  --data-urlencode "limit=50" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

Contoh pesan JSON:

```json
{
  "id": "activity_01AbCdEfGhJkMnPqRsTuVwXy",
  "type": "cmek_preserve",
  "created_at": "2026-07-02T09:41:53.204118Z",
  "accessed_at": "2026-07-02T09:41:50.118764Z",
  "organization_id": "org_0123456789abcdefghijklmn",
  "actor": { "type": "anthropic_actor", "email_address": null },
  "resource_details": { "type": "message", "id": "msg_0ExampleExampleExample" },
  "accessor_department": "Safeguards",
  "reason_code": "policy_violation_investigation",
  "organization_uuid": "00000000-1111-2222-3333-444444444444",
  "transparency_log_leaf_index": 57
}
```

Untuk event preservasi, `accessed_at` mencatat kapan konten dipreservasi.

## Kode alasan

Kumpulan kode alasan bersifat tertutup. Anthropic akan memperbarui halaman ini jika memperkenalkan kode baru.

| Kode | Arti |
| ----- | ----- |
| `safety_review` | Konten dilihat sebagai bagian dari investigasi kebijakan penggunaan atau keamanan |
| `incident_response` | Konten dilihat saat menginvestigasi insiden yang memengaruhi organisasi Anda |
| `policy_violation_investigation` | Konten dipreservasi selama investigasi pelanggaran kebijakan Kepercayaan dan keamanan |
| `csae_report` | Konten dipreservasi sebagai bukti untuk laporan keselamatan anak (CSAE) |

## Kelayakan permukaan

Tabel berikut mencantumkan permukaan mana yang dicakup oleh Access Transparency. Cakupan berarti akses manusia terhadap konten dari permukaan tersebut menghasilkan event `anthropic_access`.

| Permukaan | Dicakup | Detail |
| ----- | ----- | ----- |
| Claude API (`api.anthropic.com`) | Ya | Prompt, completion, dan data yang disematkan langsung dalam input API |
| Claude Code (menggunakan kunci API) | Ya | Lalu lintas API dari Claude Code dicakup sebagai lalu lintas Claude API |
| Claude Platform on AWS | Ya | Claude Platform on AWS menghasilkan event Access Transparency di dalam Compliance API (bukan AWS CloudTrail) |
| Claude Models on Google Cloud (Anthropic managed) | Ya | Claude Models on Google Cloud (Anthropic managed) menghasilkan event Access Transparency di dalam Compliance API, yang Anda [baca dengan kredensial Google Cloud](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api) |
| Claude API (`api.anthropic.com`) (Batch, Files) | Tidak | Batch API dan Files API pada Claude API tidak dicakup, sama seperti keduanya tidak dicakup oleh ZDR |
| Claude for Enterprise (kursi claude.ai) | Tidak | Tidak dicakup |
| Claude for Work | Tidak | Tidak dicakup |
| Claude Free, Pro, Max, Ultra | Tidak | Paket konsumen tidak memenuhi syarat |
| Playground (Claude Console) | Tidak | Tidak dicakup |
| Microsoft Foundry | Tidak | Tidak tersedia |
| Amazon Bedrock, Claude Models on Google Cloud (Google managed) | Tidak | Platform yang dioperasikan mitra; lihat kontrol transparansi platform tersebut |

## Batasan dan pengecualian

### Waktu cakupan

Access Transparency berlaku sejak diaktifkan untuk organisasi Anda. Konten yang sudah berada dalam jendela retensi Anda saat pengaktifan mungkin juga menghasilkan event saat diakses, tetapi Anthropic tidak menjamin cakupan untuk konten yang ditulis sebelum pengaktifan. Perlakukan tanggal pengaktifan Anda sebagai awal cakupan yang andal. Mungkin ada penundaan hingga 2 jam antara pengaktifan Access Transparency dan konten Anda mulai dicakup.

### Waktu notifikasi

Event `anthropic_access` dan `cmek_preserve` dikirimkan ke feed Compliance API Anda dalam 2 hari kerja sejak akses atau preservasi yang dicatatnya. Jangan perlakukan feed ini sebagai saluran peringatan real-time. Timestamp `accessed_at` mencerminkan kapan akses terjadi, yang mungkin hingga 2 hari kerja sebelum aktivitas menjadi terlihat di feed Anda. Field `created_at` mencerminkan waktu Anthropic mencatat event, dan event biasanya menjadi terlihat di feed Anda tidak lama setelah waktu tersebut. Event ini tidak mengikuti [jeda pengindeksan](https://platform.claude.com/docs/id/manage-claude/compliance-integration-patterns#window-polling) 1 menit yang biasa pada Activity Feed: event dapat menjadi terlihat hingga 2 hari kerja setelah `created_at`-nya. Jika Anda melakukan polling feed berdasarkan jendela `created_at`, tumpang-tindihkan jendela yang berurutan setidaknya 2 hari kerja untuk event `anthropic_access` dan `cmek_preserve` agar event yang terlambat diindeks tidak terlewat.

### Pemrosesan otomatis tidak menghasilkan event akses

Event `anthropic_access` hanya mencatat akses manusia. Sistem keamanan otomatis dan pengklasifikasi Anthropic terus memproses konten Anda sebagai bagian dari operasi normal, dan pemrosesan tersebut tidak menghasilkan event `anthropic_access`. Satu-satunya event yang dapat dipicu oleh pemrosesan otomatis adalah catatan preservasi `cmek_preserve` (lihat [Preservasi konten CMEK](https://platform.claude.com/docs/id/manage-claude/access-transparency#cmek-content-preservation)). Feed yang kosong berarti tidak ada manusia di Anthropic yang telah melihat konten Anda yang dicakup; ini tidak berarti konten Anda tidak diproses oleh sistem otomatis.

### Access Transparency tidak mengubah apa yang dapat diakses Anthropic

Access Transparency mencatat akses; fitur ini tidak memberikan atau membatasinya. Tujuan-tujuan yang memperbolehkan personel Anthropic mengakses konten Anda diatur oleh perjanjian Anda dengan Anthropic dan [Kebijakan Penggunaan](https://www.anthropic.com/legal/aup), dan tetap sama terlepas dari apakah Access Transparency diaktifkan atau tidak.

### Log penggunaan kunci CMEK bukan catatan per pembacaan

Untuk organisasi yang juga mengaktifkan CMEK, log audit KMS cloud Anda (CloudTrail, Cloud Audit Logs, atau Azure Monitor) mencatat penggunaan kunci Anda oleh Anthropic. Karena kunci di-cache untuk periode singkat selama operasi, satu pembacaan manusia tidak selalu menghasilkan entri dekripsi KMS yang terpisah. Gunakan feed Access Transparency sebagai catatan per akses; log KMS Anda secara independen mengonfirmasi pola penggunaan kunci.

## Pertanyaan yang sering diajukan

<AccordionGroup>
  <Accordion title="Bagaimana saya tahu apakah organisasi saya telah mengaktifkan Access Transparency?">
    Hubungi perwakilan akun Anthropic Anda.
  </Accordion>

  <Accordion title="Apakah saya akan melihat event setiap kali pengklasifikasi keamanan berjalan pada lalu lintas saya?">
    Tidak. Pemrosesan otomatis tidak menghasilkan event `anthropic_access`; Anda hanya akan melihat event `anthropic_access` jika seorang peninjau manusia kemudian melihat konten tersebut. Secara terpisah, event `cmek_preserve` ditulis ketika konten dipreservasi, baik preservasi tersebut dipicu oleh peninjau manusia maupun pipeline keamanan otomatis.
  </Accordion>

  <Accordion title="Dapatkah platform yang menyajikan Claude kepada pengguna akhirnya sendiri mengaktifkan Access Transparency?">
    Access Transparency tidak tersedia berdasarkan permintaan untuk deployment platform. Anthropic memang mengaktifkannya ketika menyetujui seluruh organisasi sebuah platform untuk CMEK. Lihat [Access Transparency dengan kunci yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/access-transparency#access-transparency-with-customer-managed-keys). Hubungi perwakilan akun Anthropic Anda untuk mendiskusikan kasus penggunaan Anda.
  </Accordion>

  <Accordion title="Apakah saya akan melihat event untuk akses yang terjadi sebelum organisasi saya mendaftar, atau untuk data lamanya?">
    Access Transparency tidak dijamin berlaku surut. Fitur ini mencakup akses manusia terhadap konten yang ditulis ke Claude API pada atau setelah tanggal pendaftaran Anda. Anda mungkin melihat event untuk akses terhadap konten yang ditulis sebelum pendaftaran.
  </Accordion>

  <Accordion title="Seberapa cepat setelah akses saya akan melihat event-nya?">
    Dalam 2 hari kerja sejak akses. Konfigurasikan peringatan SIEM atau ekspor terjadwal apa pun dengan jendela lookback yang sesuai alih-alih mengasumsikan kedatangan secara real-time.
  </Accordion>

  <Accordion title="Bagaimana saya tahu permintaan mana yang dirujuk oleh event anthropic_access?">
    Gunakan field `resource_details.id`. Field ini berisi ID pesan yang sama (`msg_...`) yang dikembalikan oleh [Messages API](https://platform.claude.com/docs/id/api/messages/create) dalam field `id` pada setiap body respons. Agar ini berguna, catat `id` di sistem Anda sendiri bersama metadata internal Anda, seperti aplikasi, pengguna akhir, atau percakapan yang menghasilkan permintaan tersebut. Ketika sebuah event tiba, gabungkan `resource_details.id`-nya dengan log Anda untuk mengidentifikasi secara tepat permintaan mana yang dilihat.
  </Accordion>

  <Accordion title="Dapatkah saya mengaktifkan Access Transparency untuk satu workspace saja?">
    Access Transparency diaktifkan di tingkat organisasi dan mencakup semua workspace.
  </Accordion>

  <Accordion title="Bagaimana hubungan Access Transparency dengan CMEK?">
    Access Transparency tidak memerlukan CMEK. Ketika Anthropic menyetujui seluruh organisasi Anda untuk CMEK, Anthropic juga mengaktifkan Access Transparency. Lihat [Access Transparency dengan kunci yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/access-transparency#access-transparency-with-customer-managed-keys). Dengan CMEK, preservasi keselamatan di luar kunci Anda memancarkan event `cmek_preserve` terpisah di feed yang sama. Lihat [Preservasi konten CMEK](https://platform.claude.com/docs/id/manage-claude/access-transparency#cmek-content-preservation) dan [Preservasi terbatas di luar kunci Anda](https://platform.claude.com/docs/id/manage-claude/cmek-data-retention#limited-preservation-outside-your-key).
  </Accordion>

  <Accordion title="Bagaimana saya dapat memastikan bahwa catatan Access Transparency saya belum diubah?">
    Verifikasi log transparansi (beta) organisasi Anda: catatan append-only yang ditandatangani atas event Access Transparency Anda, dengan bukti inklusi dan konsistensi yang Anda periksa di infrastruktur Anda sendiri. Lihat [Memverifikasi event Access Transparency dengan log transparansi](https://platform.claude.com/docs/id/manage-claude/access-transparency-log).
  </Accordion>

  <Accordion title="Bagaimana cara meminta Access Transparency?">
    Hubungi perwakilan akun Anthropic Anda.
  </Accordion>
</AccordionGroup>

## Sumber daya terkait

* [Memverifikasi event Access Transparency dengan log transparansi (beta)](https://platform.claude.com/docs/id/manage-claude/access-transparency-log)
* [Ikhtisar Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api)
* [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed)
* [API dan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention)
* [Kunci enkripsi yang dikelola pelanggan (CMEK)](https://platform.claude.com/docs/id/manage-claude/cmek)
* [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview)
* [Penggunaan data Claude Code](https://code.claude.com/docs/id/data-usage)
* [Trust Center](https://trust.anthropic.com/resources)
