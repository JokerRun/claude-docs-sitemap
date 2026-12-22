---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/analytics-api
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 13f5a5440d87ddec96e8b99d27d95a1fb8418dbcf6650738a191e17c22ab61f0
---

---
title: API Analitik
url: https://platform.claude.com/docs/id/manage-claude/analytics-api
description: Pahami API analitik dan kunci API mana yang dibutuhkan organisasi Anda, lalu sediakan akses ke metrik produktivitas Claude Code atau data keterlibatan dan adopsi Claude Enterprise.
---

Anthropic menyediakan dua API analitik produk, dan API mana yang Anda gunakan bergantung pada produk Claude mana yang dikelola organisasi Anda:

* **Claude Code Analytics API** melaporkan metrik produktivitas Claude Code harian untuk organisasi yang menggunakan Claude Platform. API ini merupakan bagian dari [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api) dan menggunakan kunci Admin API Console.
* **Claude Enterprise Analytics API** melaporkan data keterlibatan, adopsi, dan biaya di seluruh organisasi untuk berbagai produk Claude (chat, proyek, Claude Code, dan lainnya) bagi organisasi Claude Enterprise. API ini menggunakan kunci Analytics API yang dibuat di claude.ai.

Kedua API tersebut menggunakan jenis kunci yang berbeda, yang dibuat di tempat berbeda oleh peran yang berbeda. Halaman ini menjelaskan API mana yang sesuai untuk organisasi Anda dan cara membuat kunci yang tepat.

## API mana yang Anda butuhkan?

| API | Jenis kunci | Dibuat di | Siapa yang dapat membuatnya | Cakupan |
| ----- | ----- | ----- | ----- | ----- |
| **Claude Code Analytics API** | Kunci Admin API Console | Halaman [Kunci admin](https://platform.claude.com/keys/admin-keys) di Claude Console | Admin organisasi | Metrik Claude Code harian untuk setiap pengguna: sesi, baris kode, commit, pull request, penerimaan alat, dan estimasi biaya per model |
| **Claude Enterprise Analytics API** | Kunci Analytics API | Halaman [pengaturan API](https://claude.ai/admin-settings/api-access) di claude.ai (**API** di bawah **Pengaturan organisasi**) | Pemilik utama | Keterlibatan dan adopsi di seluruh organisasi (aktivitas pengguna, ringkasan pengguna aktif, penggunaan proyek, skill, dan konektor), ditambah laporan biaya dan penggunaan |

Kedua jenis kunci tersebut berbeda dalam hal apa yang dapat dipanggilnya:

* **Kunci Admin API Console** (`sk-ant-admin01-...`) tidak dapat memanggil Claude Enterprise Analytics API.
* **Kunci Analytics API** adalah kunci Admin API Enterprise, yang dibuat di claude.ai, dengan scope `read:analytics`. Selain Claude Enterprise Analytics API, kunci ini berfungsi dengan [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api). Untuk memanggil endpoint Admin API, seperti endpoint untuk anggota dan undangan, kunci Admin API Enterprise memerlukan scope lain. Lihat halaman [Scope kunci Admin API Enterprise](https://platform.claude.com/docs/id/manage-claude/enterprise-admin-api-key-scopes).

Claude Code Analytics API dan Claude Enterprise Analytics API sama-sama muncul di bawah [referensi Admin API](https://platform.claude.com/docs/id/api/beta/organization), tetapi keduanya adalah API terpisah. Jika organisasi Anda menggunakan Claude Platform dan Claude Enterprise sekaligus, Anda dapat menyediakan kedua kunci dan menggunakan masing-masing API untuk datanya sendiri.

<Note>
  Mencari data penggunaan token dan biaya, bukan analitik produk? Lihat [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api), yang melayani organisasi Claude Console maupun Claude Enterprise.
</Note>

Jika Anda ingin melihat data keterlibatan dan adopsi di dalam produk alih-alih secara terprogram, gunakan [dasbor Analitik](https://claude.ai/analytics/activity) di claude.ai. Untuk kasus penggunaan tata kelola dan audit (tindakan pengguna individual, peristiwa aktivitas mentah, konten percakapan), lihat [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api).

## Mendapatkan akses ke Claude Code Analytics API

Claude Code Analytics API gratis untuk organisasi Claude Console di Claude API. Organisasi Anda memerlukan [akses ke Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api#availability), dan admin organisasi yang membuat kuncinya.

<Steps>
  <Step title="Buat kunci Admin API Console">
    Ikuti langkah-langkah di [Membuat kunci untuk organisasi Claude Console](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#create-a-key-for-a-claude-console-organization) pada halaman kunci dan token Admin API.
  </Step>

  <Step title="Panggil API">
    Teruskan kunci di header `x-api-key`:

    ```bash
    curl "https://api.anthropic.com/v1/organizations/usage_report/claude_code?starting_at=2025-09-08" \
      -H "anthropic-version: 2026-10-21" \
      -H "x-api-key: $ANTHROPIC_ADMIN_KEY"
    ```
  </Step>
</Steps>

Untuk metrik yang tersedia, parameter permintaan, dan skema respons, lihat panduan [Claude Code Analytics API](https://platform.claude.com/docs/id/manage-claude/claude-code-analytics-api) dan [referensi API](https://platform.claude.com/docs/id/api/beta/organization/usage_report/retrieve_claude_code).

## Mendapatkan akses ke Claude Enterprise Analytics API

Claude Enterprise Analytics API tersedia untuk organisasi Claude Enterprise. Data keterlibatan dan adopsi tersedia di semua paket Enterprise. Endpoint biaya dan penggunaan berlaku untuk paket Enterprise berbasis penggunaan; untuk paket Enterprise berbasis seat, endpoint tersebut hanya mencerminkan kredit penggunaan.

<Steps>
  <Step title="Masuk sebagai pemilik utama">
    Hanya pemilik utama (primary owner) organisasi yang dapat mengaktifkan Analytics API dan membuat kunci Analytics API.
  </Step>

  <Step title="Aktifkan Analytics API dan buat kunci">
    Buka halaman [pengaturan API](https://claude.ai/admin-settings/api-access) di claude.ai (**API** di bawah **Pengaturan organisasi**) dan aktifkan toggle **Analytics API**. Kemudian, di bagian **Kunci**, klik **Buat kunci**, beri nama kunci, pilih scope `read:analytics`, lalu klik **Buat**. Salin secret yang ditampilkan dan simpan di pengelola secret Anda.
  </Step>

  <Step title="Panggil API">
    Dalam permintaan cURL, teruskan kunci di header `x-api-key` dan sertakan header `anthropic-version` ([Versi API](https://platform.claude.com/docs/id/api/versioning)). Endpoint berada di bawah `https://api.anthropic.com/v1/organizations/analytics/`. Untuk contoh permintaan, parameter, dan skema respons, lihat [referensi Claude Enterprise Analytics API](https://platform.claude.com/docs/id/api/beta/organization/analytics).
  </Step>
</Steps>

Claude Enterprise Analytics API menyediakan:

* **Aktivitas pengguna:** metrik harian per pengguna di seluruh chat (percakapan, pesan, proyek, file, artifact), Claude Code (sesi, commit, pull request, baris kode, tindakan alat), Chat and Cowork unified (aktivitas chat dan sesi Cowork), serta produk Claude lainnya
* **Ringkasan aktivitas:** pengguna aktif harian, mingguan, dan bulanan tingkat organisasi, jumlah seat, dan undangan yang tertunda
* **Penggunaan proyek, skill, dan konektor:** rincian adopsi untuk proyek klasik, pengalaman Projects baru, skill, dan konektor
* **Laporan biaya dan penggunaan:** penggunaan token dan biaya per pengguna dan tingkat organisasi dari waktu ke waktu (paket Enterprise berbasis penggunaan)

<Note>
  Endpoint laporan biaya dan penggunaan di bawah `/v1/organizations/analytics/` (`usage_report`, `cost_report`, `user_usage_report`, dan `user_cost_report`) merupakan endpoint lama (legacy) dan tetap didukung. Untuk integrasi baru, gunakan [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api). Untuk memindahkan integrasi yang sudah ada, lihat [Migrasi dari laporan penggunaan dan biaya Claude Enterprise](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api#migrate-from-enterprise-analytics-reports). Endpoint Claude Enterprise Analytics API lainnya bukan endpoint lama.
</Note>

Untuk detail endpoint, parameter, dan skema respons, lihat [referensi Claude Enterprise Analytics API](https://platform.claude.com/docs/id/api/beta/organization/analytics). Bagian-bagian berikut membahas kesegaran data, definisi metrik, dan panduan operasional yang berlaku di seluruh endpoint tersebut.

## Ketersediaan dan kesegaran data

Data Claude Enterprise Analytics API tersedia untuk tanggal pada atau setelah 1 Januari 2026.

**Endpoint keterlibatan dan adopsi** (aktivitas pengguna, ringkasan, proyek, skill, konektor) mengembalikan snapshot per hari untuk tanggal yang Anda tentukan. Data untuk hari tertentu biasanya tersedia sekitar pukul 13:00–13:30 UTC pada hari berikutnya (jeda 1 hari). Sebelum itu, hari terbaru yang tersedia biasanya 2 hari sebelum tanggal UTC saat ini. Data datang lebih lambat pada hari ketika pipeline data hulu berjalan terlambat, dan kesegaran pastinya bervariasi per kueri. Alih-alih mengasumsikan waktu tetap, periksa respons error: meminta tanggal yang belum tersedia akan mengembalikan error 400 yang menyebutkan hari terbaru yang tersedia. Jika data belum tersedia jauh melewati jeda yang biasa, hal ini biasanya menandakan kegagalan pipeline data di sisi Anthropic; hubungi dukungan jika kesenjangan tersebut berlanjut.

**Endpoint biaya dan penggunaan** mengikuti model kesegaran yang berbeda. Data biasanya tersedia dalam 4 jam setelah penggunaan yang mendasarinya, tetapi mungkin memerlukan waktu hingga 24 jam. Nilai dapat berubah di kemudian hari, dan tidak ada tanggal tetap yang setelahnya nilai suatu bulan menjadi final. Lihat [Kesegaran data](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api#data-freshness).

<Note>
  Respons biaya dan penggunaan menyertakan timestamp `data_refreshed_at`. Jika Anda menghilangkan `ending_at`, nilai default-nya adalah waktu saat ini atau 31 hari setelah `starting_at`, mana pun yang lebih awal. Rentang tersebut dapat melewati `data_refreshed_at`, dan data setelah waktu itu belum lengkap. Data sebelumnya pun mungkin juga belum lengkap.
</Note>

## Bagaimana metrik didefinisikan

**Pengguna aktif.** Seorang pengguna dihitung aktif untuk suatu hari jika salah satu kondisi berikut terpenuhi:

* Mereka mengirim setidaknya satu pesan chat di Claude.
* Mereka memiliki setidaknya satu sesi Claude Code (lokal atau jarak jauh) yang terkait dengan organisasi Claude Enterprise Anda yang mencakup penggunaan alat atau aktivitas git.
* Mereka memiliki setidaknya satu sesi Cowork dengan penggunaan alat atau aktivitas pesan.

**Chat and Cowork unified.** Chat and Cowork unified menghadirkan fitur-fitur Cowork ke dalam chat claude.ai. Sebagian besar aktivitas di Chat and Cowork unified dilaporkan di bawah nilai produk `chat_cowork_unified`, bukan `chat` atau `cowork`.

Dalam aktivitas pengguna serta dalam penggunaan skill, konektor, dan plugin, penggunaan ini muncul di objek `chat_cowork_unified_metrics`. Dalam ringkasan aktivitas, penggunaan ini dihitung dalam `chat_cowork_unified_daily_active_user_count`, `chat_cowork_unified_weekly_active_user_count`, dan `chat_cowork_unified_monthly_active_user_count`.

Ketika seorang pengguna mulai menggunakan Chat and Cowork unified, penggunaan mereka berpindah dari angka chat dan Cowork Anda ke angka Chat and Cowork unified. Penggunaan dari hari-hari sebelum seorang pengguna mulai menggunakan Chat and Cowork unified tetap berada di bawah chat atau Cowork. Angka di seluruh organisasi, seperti total penggunaan token, total biaya, dan jumlah pengguna aktif keseluruhan, tidak berubah. Laporan biaya dan penggunaan yang difilter berdasarkan produk tidak menyertakan penggunaan Chat and Cowork unified kecuali `products[]` menyertakan `chat_cowork_unified`.

Sebagian aktivitas dari pengguna Chat and Cowork unified, seperti mode suara, masih dapat dilaporkan di bawah chat atau Cowork. Aktivitas seorang pengguna juga dapat terbagi antarproduk pada hari mereka mulai menggunakan Chat and Cowork unified. Hal yang sama berlaku pada hari fitur tersebut dinonaktifkan untuk mereka. Cara pembagian aktivitas tidak dijamin.

Seorang pengguna dapat muncul baik di hitungan chat atau Cowork maupun di hitungan Chat and Cowork unified. Hal ini dapat terjadi pada hari ketika mereka menggunakan Chat and Cowork unified dan sebagian aktivitas mereka masih dilaporkan di bawah chat atau Cowork. Hitungan mingguan dan bulanan dapat menyertakan mereka di keduanya ketika jendela waktu memiliki aktivitas dari kedua jenis, bahkan pada hari yang berbeda. Misalnya, jendela waktu tersebut mungkin mencakup hari-hari sebelum dan sesudah mereka mulai menggunakan Chat and Cowork unified.

Ketika Anda memfilter aktivitas pengguna berdasarkan proyek, aktivitas proyek setiap hari hanya dihitung di satu tempat. Filter ini hanya menerima ID proyek klasik. ID yang dimulai dengan `chan_` mengembalikan error 400. Jika seorang pengguna mengirim pesan chat di Chat and Cowork unified pada hari itu, semua aktivitas proyek mereka dihitung dalam `chat_cowork_unified_metrics.chat`. Jika tidak, aktivitas tersebut dihitung dalam `chat_metrics`.

**Pengalaman Projects baru.** Dalam pengalaman Projects baru, proyek adalah satu percakapan berkelanjutan tempat Claude mengoordinasikan pekerjaan terkait dan memulai thread untuk setiap tugas. Lihat [Biarkan Claude mengoordinasikan pekerjaan berkelanjutan dengan Projects](https://code.claude.com/docs/en/claude-projects). Proyek-proyek ini memiliki endpoint sendiri, `/v1/organizations/analytics/projects`. Endpoint penggunaan proyek klasik, `/v1/organizations/analytics/apps/chat/projects`, hanya melaporkan proyek klasik. Proyek klasik mengelompokkan chat.

Tidak ada ID proyek yang muncul di kedua endpoint. Untuk mencakup semua penggunaan proyek organisasi Anda, panggil keduanya. Penggunaan dalam pengalaman Projects baru tidak dihitung dalam angka proyek klasik Anda, sehingga angka tersebut dapat turun seiring pengguna mulai menggunakannya.

Meng-upgrade proyek klasik akan mengarsipkannya dan membuat proyek dalam pengalaman Projects baru yang memiliki ID `chan_` sendiri. Proyek yang di-upgrade tersebut kemudian dapat muncul di kedua endpoint dengan dua ID, dan tidak ada field yang menautkan keduanya. Chat-nya tetap berada di proyek klasik.

Pada `/v1/organizations/analytics/projects`, `project_id` dimulai dengan `chan_` alih-alih `claude_proj_`, dan `distinct_session_count` menggantikan `distinct_conversation_count`. Setiap baris juga memiliki `project_status` (`active` atau `archived`), yang bernilai `null` untuk proyek yang dihapus. `project_name` bernilai `null` untuk proyek privat, proyek yang dihapus, atau proyek tanpa nama. Endpoint ini menerima parameter kueri yang sama dengan endpoint penggunaan proyek klasik, dan filter `project_id`-nya hanya menerima ID `chan_`.

**Blok metrik per produk.** Objek metrik per produk (misalnya, metrik Office Agent atau Cowork pada catatan aktivitas pengguna) selalu ada di setiap catatan. Organisasi tanpa penggunaan produk tersebut akan melihat hitungan nol, bukan objek `null`. Pengecualiannya adalah Chat and Cowork unified: pada deployment yang tidak menawarkannya, field-nya dihilangkan dari respons. Field individual di dalam objek-objek ini dapat bernilai `null`, yang berarti nilainya tidak tersedia. Misalnya, ketika Anda memfilter aktivitas pengguna berdasarkan proyek, `distinct_skills_used_count` dalam `chat_metrics` bernilai `null`. [Referensi Claude Enterprise Analytics API](https://platform.claude.com/docs/id/api/beta/organization/analytics) menunjukkan field mana yang dapat bernilai `null`.

**Nama konektor.** Nama konektor dinormalisasi di seluruh sumber. Misalnya, `Atlassian MCP server`, `mcp-atlassian`, dan `atlassian_MCP` semuanya muncul sebagai `atlassian` di endpoint penggunaan konektor.

## Bekerja dengan API

**Kursor paginasi terikat pada kueri yang menerbitkannya.** Pada endpoint biaya dan penggunaan, jangan mengubah parameter kueri di tengah urutan: jika Anda mengubah `products[]`, `group_by[]`, `order_by`, rentang tanggal, atau filter apa pun dan meneruskan kursor lama, permintaan akan mengembalikan error 400. Untuk mengubah parameter, mulai ulang dari halaman pertama tanpa kursor.

**Parameter daftar menggunakan notasi kurung siku.** Ulangi parameter untuk setiap nilai, misalnya `products[]=chat&products[]=claude_code`.

**Field jumlah berupa string desimal dalam sen.** Jumlah mata uang dikembalikan sebagai string desimal seperti `"41280.000000"` (yang mewakili $412,80 USD). Untuk mengonversi ke dolar, parse sebagai desimal dan bagi dengan 100. Hindari parsing floating-point biner untuk nilai yang mungkin melebihi beberapa juta dolar.

**Batas laju (rate limit) berlaku di tingkat organisasi**, bukan untuk setiap kunci, dengan default 60 permintaan per menit di semua endpoint dalam API ini. Jika itu tidak mencukupi untuk kasus penggunaan Anda, hubungi tim akun Anthropic Anda untuk membahas penyesuaian batas tersebut.

## Pembuatan versi

Kirim header `anthropic-version` pada setiap permintaan; lihat [Versi API](https://platform.claude.com/docs/id/api/versioning) untuk versi yang tersedia.

## Keterbatasan yang diketahui

### Claude Code melalui Amazon Bedrock

Jika organisasi Anda menggunakan Claude Code melalui Amazon Bedrock, Claude Enterprise Analytics API tidak mengembalikan aktivitas Claude Code untuk penggunaan tersebut.

### Claude Code dan Cowork dengan kunci enkripsi yang dikelola pelanggan

Jika organisasi Anda menggunakan [kunci enkripsi yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/cmek), Anthropic tidak menyertakan sebagian detail penggunaan Claude Code dan Cowork dalam analitik penggunaannya, untuk melindungi data Anda. Akibatnya, jangan gunakan angka Claude Enterprise Analytics API berikut untuk mengukur seberapa banyak organisasi Anda menggunakan Claude Code atau Cowork. Angka-angka tersebut dapat bernilai nol atau lebih rendah dari penggunaan sebenarnya:

* **Perubahan kode:** Dalam aktivitas pengguna, field berikut di `claude_code_metrics.core_metrics` dapat bernilai nol: `lines_of_code` (baris yang ditambahkan dan dihapus) dan `commit_count`. Field `pull_request_count` dapat lebih rendah dari jumlah pull request yang sebenarnya.
* **Skill yang dimulai dengan perintah slash:** Jika pengguna memulai skill di Claude Code atau Cowork dengan mengetik perintah slash, seperti `/skill-name`, penggunaan tersebut tidak dihitung. Hal ini berlaku untuk penggunaan skill, dan untuk hitungan skill Cowork dalam aktivitas pengguna. Skill yang dipanggil Claude tanpa perintah slash tetap dihitung.

Angka konektor juga dapat bernilai rendah. Lihat [Panggilan konektor Cowork dalam sesi cloud](https://platform.claude.com/docs/id/manage-claude/analytics-api#cowork-connector-calls-in-cloud-sessions).

Untuk perubahan analitik lainnya dengan kunci enkripsi yang dikelola pelanggan, lihat [Apa yang dicakup CMEK di Claude Enterprise](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-enterprise#turned-off-or-changed).

### Panggilan konektor Cowork dalam sesi cloud

Beberapa sesi Cowork berjalan di cloud dalam lingkungan yang dikelola Anthropic, bukan di mesin pengguna. `connectors_used_count` dalam [aktivitas pengguna](https://platform.claude.com/docs/id/api/beta/organization/analytics/users/list) menghitung panggilan konektor yang berhasil yang dilakukan dalam sesi cloud tersebut. Untuk tanggal sebelum 9 November 2026, sebagian besar panggilan tersebut tidak disertakan. Hal ini berlaku untuk `connectors_used_count` di `cowork_metrics` maupun `chat_cowork_unified_metrics.sessions`.

Data untuk tanggal-tanggal sebelumnya tidak dihitung ulang. Jika organisasi Anda menjalankan sesi Cowork di cloud, hitungan ini naik pada 9 November 2026, tanpa adanya perubahan penggunaan. Akibatnya, jangan bandingkan total dari sebelum dan sesudah tanggal tersebut. Hitungan untuk hari terbaru yang tersedia juga dapat bernilai rendah hingga data hari berikutnya tiba.

Untuk tanggal sebelum 14 Desember 2026, angka-angka berikut tidak menyertakan sebagian besar penggunaan konektor dalam sesi cloud:

* **Konektor berbeda:** Dalam aktivitas pengguna, hal ini berlaku untuk `distinct_connectors_used_count` di dua objek yang sama. Seorang pengguna dapat memiliki panggilan konektor dan nol konektor berbeda pada hari yang sama.
* **Penggunaan konektor:** Dalam [penggunaan konektor](https://platform.claude.com/docs/id/api/beta/organization/analytics/connectors/list), hal ini berlaku untuk `distinct_user_count` dan `unclassified_call_count` untuk setiap konektor.

Data untuk tanggal-tanggal ini tidak dihitung ulang. Jika organisasi Anda menjalankan sesi Cowork di cloud, angka-angka ini dapat naik pada 14 Desember tanpa adanya perubahan penggunaan. `read_call_count` dan `write_call_count` dapat turun, karena sebagian panggilan berpindah ke `unclassified_call_count`. Jangan bandingkan total dari sebelum dan sesudah tanggal tersebut.

Beberapa angka dapat bernilai rendah pada tanggal mana pun:

* **Organisasi yang dibatasi:** Angka-angka dalam daftar sebelumnya dapat bernilai rendah jika organisasi Anda menggunakan [kunci enkripsi yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/cmek). Hal yang sama berlaku di bawah beberapa pembatasan penanganan data lainnya. Untuk memeriksa apakah salah satunya berlaku untuk organisasi Anda, tanyakan kepada tim akun Anthropic Anda.
* **Hitungan sesi:** Dalam penggunaan konektor, `distinct_session_connector_used_count` dapat tidak menyertakan banyak sesi cloud. Hal ini berlaku untuk `cowork_metrics` dan `chat_cowork_unified_metrics.sessions`.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Claude Code Analytics API" href="https://platform.claude.com/docs/id/manage-claude/claude-code-analytics-api">
    Lacak sesi Claude Code, perubahan kode, dan penggunaan alat dengan kunci Admin API Console.
  </Card>

  <Card title="Usage and Cost Analytics API" href="https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api">
    Lacak penggunaan token dan biaya untuk organisasi Anda.
  </Card>

  <Card title="Referensi Claude Enterprise Analytics API" href="https://platform.claude.com/docs/id/api/beta/organization/analytics">
    Referensi endpoint untuk data keterlibatan, adopsi, dan biaya.
  </Card>

  <Card title="Menyiapkan Compliance API" href="https://platform.claude.com/docs/id/manage-claude/compliance-api-access">
    Data audit dan kepatuhan menggunakan jenis kuncinya sendiri.
  </Card>
</CardGroup>
