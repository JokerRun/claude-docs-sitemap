---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/compliance-sessions
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: aa0c8e7e048d679e02af108752bf0533502ad2cc6d9bea2ab280cf9dda4f00b2
---

---
title: Mengambil transkrip sesi
url: https://platform.claude.com/docs/id/manage-claude/compliance-sessions
description: Daftarkan sesi yang dijalankan pengguna Anda di aplikasi dan agen Claude, seperti Claude Cowork dan Claude Code, dan ambil transkripnya melalui Compliance API.
---

<Note>
  Endpoint di halaman ini hanya tersedia untuk organisasi Claude Enterprise, dan cakupan untuk beberapa produk berada dalam tahap beta. Lihat [Keluarga endpoint dan cakupan](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#endpoint-families-and-coverage).
</Note>

<Check>
  **Cakupan yang diperlukan:** `read:compliance_user_data` pada Compliance Access Key. [Endpoint chat, file, dan proyek](https://platform.claude.com/docs/id/manage-claude/compliance-content-data) menggunakan kunci dan “scope” (cakupan) yang sama, sehingga tidak diperlukan kunci, cakupan, pengaturan, atau pembaruan klien baru. Lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access).

  **Prasyarat:** Tidak ada untuk mencantumkan sesi di seluruh organisasi. Untuk memfilter daftar sesi jarak jauh (sesi di cloud) ke pengguna tertentu, Anda memerlukan ID pengguna dari [Daftar pengguna organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#list-organization-users); daftar sesi lokal tidak memiliki filter pengguna.
</Check>

Endpoint di halaman ini menyediakan transkrip sesi dari organisasi Claude Enterprise Anda kepada peninjau kepatuhan. Transkrip tersebut mencakup sesi yang dijalankan pengguna Anda di aplikasi dan agen Claude (Cowork, Claude Code, Claude Science, Claude for Microsoft 365, add-in Claude untuk Google Docs, Google Sheets, dan Google Slides, Claude in Chrome, Claude Tag, serta pengalaman Projects baru). Setiap sesi adalah satu percakapan dengan Claude; transkripnya adalah urutan prompt pengguna, respons asisten, serta panggilan alat dan hasilnya dalam percakapan tersebut. Endpoint ini mendukung ekspor “eDiscovery” (penemuan elektronik) dan penegakan “data loss prevention” (pencegahan kehilangan data), atau DLP.

## Keluarga endpoint dan cakupan

Compliance API mengelompokkan sesi ke dalam dua keluarga endpoint:

* **Endpoint sesi lokal** mengembalikan sesi yang berjalan di mesin pengguna.
* **Endpoint sesi jarak jauh** mengembalikan sesi yang berjalan di cloud dalam lingkungan yang dikelola Anthropic. Endpoint ini juga mengembalikan sesi Claude Tag yang berjalan di pool runner yang di-hosting sendiri serta sesi dalam pengalaman Projects baru, di mana pun sesi tersebut berjalan.

Kedua keluarga bersifat hanya-baca. Keduanya tidak tersedia untuk kunci Admin API (`sk-ant-admin01-...`): panggilan yang diautentikasi dengan kunci tersebut mengembalikan [403 Forbidden](https://platform.claude.com/docs/id/manage-claude/compliance-errors#403-forbidden).

Tabel berikut memetakan setiap produk, beserta tempat produk tersebut berjalan, ke keluarga endpoint yang mengembalikan sesinya dan nilai `product_surface` yang mengidentifikasinya dalam respons.

| Produk dan tempat berjalannya | Keluarga endpoint | `product_surface` |
| ----- | ----- | ----- |
| Cowork di Claude Desktop, berjalan di mesin pengguna | Endpoint sesi lokal (`/v1/compliance/apps/sessions/local`) | `cowork` |
| Claude Code di terminal, di Claude Desktop, atau di ekstensi IDE, berjalan di mesin pengguna | Endpoint sesi lokal | `claude_code` |
| Aplikasi desktop Claude Science, berjalan di mesin pengguna | Endpoint sesi lokal | `claude_science` |
| Claude for Microsoft 365 (add-in Claude untuk Excel, PowerPoint, Word, dan Outlook), berjalan di aplikasi desktop atau web Microsoft 365 | Endpoint sesi lokal | `office_agents/excel`, `office_agents/powerpoint`, `office_agents/word`, atau `office_agents/outlook` |
| Add-in Claude untuk Google Docs, Google Sheets, dan Google Slides, berjalan di aplikasi Google tersebut | Endpoint sesi lokal | `office_agents/google_docs`, `office_agents/google_sheets`, atau `office_agents/google_slides` |
| Claude in Chrome (chat bawaan ekstensi browser), berjalan di mesin pengguna | Endpoint sesi lokal | `claude_in_chrome` |
| Sesi Cowork yang berjalan di cloud dalam lingkungan yang dikelola Anthropic, termasuk sesi yang dimulai di claude.ai web atau seluler dan eksekusi tugas terjadwal Cowork di cloud | Endpoint sesi jarak jauh (`/v1/compliance/apps/sessions/remote`) | `cowork_remote` |
| Sesi [Claude Tag](https://claude.com/docs/claude-tag/overview) yang dimulai di Slack, berjalan di cloud dalam lingkungan yang dikelola Anthropic atau di pool runner yang di-hosting sendiri | Endpoint sesi jarak jauh | `claude_tag` |
| Sesi dalam [pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#the-new-projects-experience) (percakapan proyek dan thread-nya) | Endpoint sesi jarak jauh | `claude_projects` |

Cakupan bersifat stabil untuk sesi Cowork (lokal dan jarak jauh), sesi Claude Code, dan sesi Claude for Microsoft 365. Cakupan untuk setiap produk lain dalam tabel berada dalam tahap beta.

`office_agents` saja tidak menunjukkan dari aplikasi mana sesi berasal, dan sesi tersebut dapat berasal dari Claude for Microsoft 365 atau add-in Google. Lihat deskripsi `product_surface` di bagian [Sesi di mesin pengguna](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions).

Perekaman sesi lokal terkait dengan diaktifkannya Compliance API untuk organisasi Anda dan berlaku selama pengguna masuk dengan akun Claude Enterprise mereka. Endpoint sesi tidak mengembalikan hal-hal berikut:

* Sesi Claude Code yang diautentikasi dengan kunci API pengembang Claude Console, atau dijalankan melalui platform cloud pihak ketiga seperti Amazon Bedrock, Claude Models on Google Cloud (Google managed), atau Microsoft Foundry.
* [Sesi cloud Claude Code](https://code.claude.com/docs/id/claude-code-on-the-web) (termasuk [tugas terjadwal cloud Claude Code](https://code.claude.com/docs/id/routines)), yang berjalan di infrastruktur cloud alih-alih di mesin pengguna. Sesi cloud ini bukan sesi jarak jauh, meskipun keduanya berjalan di cloud, kecuali jika sesi tersebut termasuk dalam proyek di [pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#the-new-projects-experience). Endpoint sesi jarak jauh hanya mengembalikan sesi dari Cowork, Claude Tag, [Claude Duet](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#claude-duet-sessions), dan pengalaman Projects baru.
* Sesi lokal dari produk selain Cowork dan Claude Code di organisasi yang mengaktifkan [kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness). Di organisasi tersebut, endpoint sesi lokal hanya mengembalikan sesi Cowork dan Claude Code, dan konten sesi yang direkam disimpan selama 30 hari.
* Sesi lokal yang dikenai [“zero data retention” (retensi data nol), atau ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope). Sesi ini dikecualikan dari hasil daftar, dan endpoint pengambilan serta messages mengembalikan 404 untuk sesi tersebut.

Anthropic merekomendasikan Compliance API untuk mengambil konten sesi. Tabel berikut membandingkan [sesi lokal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions) dan [sesi jarak jauh](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-remote-sessions) dengan alternatif berbasis OpenTelemetry yang tersedia untuk Cowork dan Claude Code, yaitu [logging OpenTelemetry Cowork](https://support.claude.com/en/articles/14477985-monitor-claude-cowork-activity-with-opentelemetry) dan [pemantauan Claude Code](https://code.claude.com/docs/id/monitoring-usage).

|  | Sesi lokal (di mesin pengguna) | Sesi jarak jauh (di cloud) | Logging OpenTelemetry |
| ----- | ----- | ----- | ----- |
| Pengiriman | Pull: kueri dan ekspor melalui HTTPS | Pull: kueri dan ekspor melalui HTTPS | Push: di-stream ke kolektor OTLP Anda |
| Penyiapan | Bekerja dengan Compliance Access Key Anda yang sudah ada | Bekerja dengan Compliance Access Key Anda yang sudah ada | Admin mengonfigurasi endpoint OTLP dan pengaturan perekaman konten |
| Infrastruktur | Di-hosting oleh Anthropic | Di-hosting oleh Anthropic | Anda menjalankan kolektor dan penyimpanan |
| Prefiks ID | `clls_` | `cse_` | T/A |
| Nilai `product_surface` | `cowork`, `claude_code`, `claude_science`, `claude_in_chrome`, dan nilai yang diawali dengan `office_agents` | `cowork_remote`, `claude_tag`, `claude_projects` | T/A |
| Retensi | 6 tahun secara default, atau periode retensi percakapan kustom organisasi Anda jika periode terbatas ditetapkan; 30 hari di organisasi yang mengaktifkan kesiapan HIPAA; disimpan oleh Anthropic | Tidak ada periode default; lihat [Retensi dan penghapusan](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retention-and-deletion); disimpan oleh Anthropic | Infrastruktur Anda, kebijakan Anda |
| Prompt pengguna dan respons asisten | Ya | Ya | Ya, tergantung pengaturan perekaman konten |
| Input alat | Dipotong menjadi 10.000 byte per input secara default; hingga sekitar 1 MiB atas permintaan | Dipotong menjadi 10.000 byte per input secara default; hingga sekitar 1 MiB atas permintaan | Ringkasan yang dipotong |
| Konten hasil alat | Setiap entri teks dipotong menjadi 10.000 byte secara default; hingga sekitar 1 MiB atas permintaan | Setiap entri teks dipotong menjadi 10.000 byte secara default; hingga sekitar 1 MiB atas permintaan | Metadata seperti ukuran dan keberhasilan; Claude Code juga dapat merekam konten dengan pengaturan opsional yang ukurannya dibatasi |
| Isi file | Ya, melalui panggilan alat dalam transkrip (hanya teks; konten lain muncul sebagai placeholder) | Ya, melalui panggilan alat dalam transkrip (hanya teks; konten lain dihilangkan) | Path file; Claude Code juga dapat merekam isi dengan pengaturan opsional yang ukurannya dibatasi |
| Metadata host dan perangkat (jenis terminal, path workspace) | Tidak | Tidak | Ya |
| Penggunaan token dan biaya | Tidak; tersedia melalui [Claude Enterprise Analytics API](https://platform.claude.com/docs/id/manage-claude/analytics-api#get-access-to-the-claude-enterprise-analytics-api) | Tidak; tersedia melalui [Claude Enterprise Analytics API](https://platform.claude.com/docs/id/manage-claude/analytics-api#get-access-to-the-claude-enterprise-analytics-api) | Ya |

## Sesi di mesin pengguna (sesi lokal)

Sesi lokal berjalan di mesin pengguna saat mereka masuk dengan akun Claude Enterprise mereka, di produk-produk berikut:

* Cowork di Claude Desktop
* Claude Code (di terminal, di Claude Desktop, atau di ekstensi IDE)
* Aplikasi desktop Claude Science
* Claude for Microsoft 365 (di Excel, PowerPoint, Word, dan Outlook)
* Add-in Claude untuk Google Docs, Google Sheets, dan Google Slides
* Ekstensi browser Claude in Chrome

Compliance API menyediakan sesi lokal melalui tiga endpoint: `GET /v1/compliance/apps/sessions/local` mencantumkan metadata sesi, `GET /v1/compliance/apps/sessions/local/{session_id}` mengambil metadata satu sesi, dan `GET /v1/compliance/apps/sessions/local/{session_id}/messages` mengembalikan transkrip satu sesi. Ketiganya memerlukan cakupan `read:compliance_user_data` dan hanya dihitung terhadap “rate limit” (batas laju) Compliance API bersama; ketiganya tidak dikenai anggaran permintaan kedua yang berlaku untuk endpoint sesi jarak jauh. Lihat [429 Too Many Requests](https://platform.claude.com/docs/id/manage-claude/compliance-errors#429-too-many-requests). Jika sesi lokal tidak tersedia untuk organisasi induk Anda, ketiga endpoint mengembalikan 404 dengan pesan `Local sessions are not available.` (lihat [Sesi lokal tidak ditemukan](https://platform.claude.com/docs/id/manage-claude/compliance-errors#local-session-not-found)); selama daftar sesi atau konten yang direkam untuk sementara tidak tersedia, endpoint tersebut mengembalikan 503 (lihat [Sesi lokal untuk sementara tidak tersedia](https://platform.claude.com/docs/id/manage-claude/compliance-errors#local-sessions-temporarily-unavailable)).

Untuk sesi lokal, Anthropic mencatat setiap percakapan di sisi server saat permintaannya mencapai Claude API; tidak ada yang diinstal di perangkat, dan tidak ada yang dikumpulkan selain permintaan yang sudah dikirim klien ke Claude API. Transkrip sesi lokal menunjukkan apa yang diminta untuk dilakukan Claude dan apa yang dikembalikannya, bukan apa yang terjadi di perangkat. Aktivitas file dan jaringan hanya terlihat melalui panggilan alat dan hasil alat dalam transkrip, sehingga aktivitas yang tidak pernah mencapai API (misalnya, file lokal yang tidak pernah dikirim oleh sesi) tidak ditangkap.

Di organisasi yang menggunakan [“customer-managed encryption keys” (kunci enkripsi yang dikelola pelanggan)](https://platform.claude.com/docs/id/manage-claude/cmek), transkrip sesi lokal dienkripsi dengan kunci yang dikelola pelanggan Anda dan dikembalikan seperti biasa. Selama kunci tersebut tidak dapat digunakan (misalnya, karena Anda menonaktifkan atau mencabutnya, atau karena kunci tersebut tidak dapat dijangkau), endpoint messages mengembalikan [503 Service Unavailable](https://platform.claude.com/docs/id/manage-claude/compliance-errors#local-sessions-temporarily-unavailable) untuk halaman yang terdampak alih-alih konten transkrip. Pesan-pesan tersebut tidak pernah dilaporkan sebagai `not_captured` (lihat [Mengambil transkrip sesi lokal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-a-local-session-transcript)). Mencantumkan sesi dan mengambil metadata sesi tidak terpengaruh.

Endpoint list mengembalikan metadata sesi, tanpa konten transkrip, untuk setiap organisasi tertaut yang dapat dibaca oleh kunci Anda. Tidak seperti daftar sesi jarak jauh, endpoint ini tidak memiliki filter organisasi atau pengguna: batasi hasil berdasarkan waktu dengan `created_at.gte`, `created_at.gt`, `created_at.lt`, dan `created_at.lte`. Masing-masing menerima timestamp RFC 3339 dengan offset UTC yang wajib. Jika Anda memberikan batas bawah dan batas atas sekaligus, batas atas harus setelah batas bawah (atau sama dengannya, jika Anda menggunakan `created_at.gte` dengan `created_at.lte`), atau permintaan akan mengembalikan [400 Bad Request](https://platform.claude.com/docs/id/manage-claude/compliance-errors#400-bad-request). Filter waktu terpisah, `updated_at.gte`, membatasi berdasarkan aktivitas terakhir alih-alih aktivitas pertama: filter ini mengembalikan sesi yang panggilan inferensi terakhirnya terjadi pada atau setelah waktu yang diberikan dan dapat dikombinasikan dengan filter `created_at` tanpa mengubah urutan atau paginasi. Gunakan filter ini untuk melakukan polling sesi yang aktif sejak putaran sebelumnya, seperti yang dijelaskan nanti di bagian ini. Sesi dan pesan baru muncul dalam hasil setelah penundaan pemrosesan singkat, biasanya dalam hitungan menit; sesi yang tidak muncul segera setelah dimulai belum tentu tidak direkam. Permintaan berikut mencantumkan sesi yang dibuat sejak tanggal tertentu.

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/apps/sessions/local" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21" \
  --data-urlencode "created_at.gte=2026-07-01T00:00:00Z" \
  --data-urlencode "limit=100"
```

```json Response
{
  "data": [
    {
      "type": "compliance_local_session",
      "id": "clls_01HxKpLmNoPqRsTuVwXyZaBc",
      "organization_uuid": "9a1e0000-0000-0000-0000-000000000000",
      "workspace_id": "wrkspc_01SvYKoWVRVHoEbwESNvzYdR",
      "user": {
        "id": "user_01GpKpLmNoPqRsTuVwXyZaBc",
        "email_address": "engineer@example.com"
      },
      "product_surface": "cowork",
      "created_at": "2026-07-09T14:02:11Z",
      "updated_at": "2026-07-09T14:02:38Z",
      "tags": {
        "cost_code": "CC-4410"
      }
    },
    {
      "type": "compliance_local_session",
      "id": "clls_01HyLqMnOpQrStUvWxYzAbCd",
      "organization_uuid": "9a1e0000-0000-0000-0000-000000000000",
      "workspace_id": null,
      "user": {
        "id": "user_01HqRsTuVwXyZaBcDeFgHiJk",
        "email_address": null
      },
      "product_surface": "claude_code",
      "created_at": "2026-07-08T09:15:43Z",
      "updated_at": "2026-07-08T09:52:10Z",
      "tags": {}
    }
  ],
  "next_page": "page_AAEfQx7mPdLkq9Rt2VwHbZk"
}
```

Hasil diurutkan dalam urutan kronologis terbalik (terbaru terlebih dahulu) berdasarkan `created_at`, dengan nilai yang sama diurutkan menurut urutan tetap di sisi server, dan dibatasi hingga `limit` hasil untuk setiap respons (default 100, maksimum 500). Endpoint ini melakukan paginasi hanya ke depan dengan token `page` dan `next_page` (lihat [Memaginasi hasil](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed#paginate-results)): teruskan nilai `next_page` dari respons sebagai parameter kueri `page` pada permintaan berikutnya, dan berhenti ketika `next_page` bernilai `null`. Respons tidak memiliki field `has_more`. Selesaikan penelusuran daftar dalam 24 jam sejak memulainya; kursor daftar yang lebih lama masih diterima tetapi dievaluasi ulang terhadap batas retensi saat ini, sehingga sesi yang aktivitas tertua yang masih disimpannya akan segera melewati periode retensi dapat terlewati.

Dalam setiap objek sesi, `user.id` selalu diisi dan tetap ada setelah penghapusan akun. `user.email_address` bernilai `null` ketika akun pengguna telah dihapus atau pengguna tidak lagi menjadi anggota organisasi yang dapat dibaca oleh kunci Anda. `workspace_id` bernilai `null` ketika sesi tidak dikaitkan dengan workspace. Satu sesi lokal sesuai dengan satu ID sesi klien: membuka percakapan baru di klien, atau menghapus konteksnya, akan memulai catatan sesi baru. Untuk Claude Science, daftar juga dapat menyertakan sesi terpisah untuk pekerjaan latar belakang aplikasi itu sendiri, seperti memberi nama percakapan. Pada versi aplikasi yang lebih baru, pekerjaan tersebut mencakup jalur peninjau dan delegasi. Pada versi aplikasi yang lebih lama, sebagian pekerjaan tersebut muncul sebagai pesan tambahan di dalam transkrip percakapan itu sendiri. Percakapan Claude Science yang berlanjut melewati beberapa pembaruan aplikasi muncul sebagai dua sesi. Perilaku ini memang diharapkan. Perlakukan nilai `id` sebagai string buram; formatnya dapat berubah tanpa pemberitahuan.

Untuk Claude for Microsoft 365 dan add-in Claude untuk Google Docs, Google Sheets, dan Google Slides, penghapusan percakapan di add-in hanya terjadi di klien, sehingga tidak tercermin di API: sesi lokal tidak memiliki field `deleted_at`, dan sesi tetap tercantum hingga retensi menghapusnya.

Sesi lokal memiliki `updated_at` tetapi tidak memiliki `status`: sesi lokal tidak memiliki status siklus hidup di sisi server, dan visibilitasnya diatur oleh retensi. Sesi lokal direkam sebagai rangkaian panggilan Claude API (panggilan inferensi) yang dilakukan klien selama sesi, dan retensi berlaku untuk setiap panggilan yang direkam secara individual. `created_at` adalah timestamp panggilan tertua yang dipertahankan dalam sesi dan `updated_at` adalah timestamp panggilan terakhirnya, keduanya dalam UTC. Saat panggilan yang lebih lama melewati periode retensi, `created_at` bergeser maju sesuai dengan itu, dan setelah setiap panggilan dalam sesi melewati retensi, sesi tersebut tidak lagi dikembalikan; `updated_at` mengikuti panggilan terbaru dan tidak terpengaruh hingga saat itu. Karena `created_at` dapat bergeser di antara eksekusi, lakukan deduplikasi berdasarkan `id` saat Anda menelusuri ulang daftar dari waktu ke waktu. Agar transkrip tetap mutakhir saat sesi mendapatkan pesan baru, lakukan polling dengan filter `updated_at.gte`, dengan jendela berturut-turut yang saling tumpang tindih. Pada endpoint list, `updated_at` adalah batas bawah: untuk sesi yang masih aktif pada batas halaman atau pada ujung atas jendela `created_at`, nilainya dapat sesaat tertinggal dari aktivitas terakhir sesi yang sebenarnya, dan panggilan baru baru dapat dikueri setelah penundaan pemrosesan singkat yang disebutkan sebelumnya. Karena keterlambatan tersebut, tetapkan `updated_at.gte` setiap eksekusi beberapa menit sebelum waktu mulai eksekusi sebelumnya, bukan tepat pada waktu eksekusi sebelumnya. Batas yang ditetapkan tepat pada waktu sebelumnya akan secara diam-diam dan permanen melewatkan sesi yang panggilan terakhirnya masih diindeks pada saat itu, karena setelah batas bergeser melewati panggilan tersebut, tidak ada eksekusi berikutnya yang mengembalikannya. Lakukan deduplikasi sesi yang dikembalikan berdasarkan `id`, ambil ulang transkripnya, dan lakukan deduplikasi pesan berdasarkan `id`. Mengambil sesi, atau pesannya, selalu mencerminkan panggilan terbaru yang dipertahankan secara tepat, sehingga putaran rekonsiliasi berkala atas jendela yang lebih lama merupakan alternatif yang lebih menyeluruh dibandingkan memperlebar tumpang tindih.

Daftar hanya menyertakan sesi dengan setidaknya satu panggilan yang direkam. Sesi yang berakhir sebelum perekaman dimulai untuk organisasi Anda tidak dicantumkan. Untuk sesi yang sudah berjalan pada saat itu, `created_at` adalah waktu panggilan pertamanya yang direkam. Beberapa pesan dalam sesi yang tercantum masih dapat ditandai tidak tersedia, misalnya karena kebijakan penanganan data Anthropic menahan kontennya (lihat [Mengambil transkrip sesi lokal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-a-local-session-transcript)).

Konten sesi lokal yang direkam disimpan selama 6 tahun sejak perekaman secara default. Organisasi dapat menetapkan periode retensi percakapan kustom yang terbatas di halaman [Data dan privasi](https://claude.ai/admin-settings/data-privacy-controls) di bawah **Pengaturan organisasi** di claude.ai. Jika organisasi yang menjalankan sesi telah menetapkannya, periode tersebut yang berlaku, baik lebih pendek maupun lebih panjang dari default. Hanya periode yang ditetapkan untuk chat atau untuk semua data yang berlaku; periode yang ditetapkan untuk proyek atau Artifacts tidak memengaruhi sesi lokal. Perubahan pada periode tersebut berlaku dengan dua cara. Segera setelah pengaturan berubah, endpoint berhenti mengembalikan aktivitas yang lebih lama dari periode organisasi saat ini. Namun, setiap pesan yang direkam disimpan selama periode yang berlaku saat pesan tersebut direkam. Oleh karena itu, memperpanjang periode di kemudian hari tidak memulihkan konten yang sudah kedaluwarsa. Di organisasi yang mengaktifkan [kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness), konten sesi lokal yang direkam disimpan selama 30 hari sejak perekaman. Jika periode retensi percakapan kustom organisasi lebih pendek, periode tersebut yang berlaku. Di organisasi ini, default 6 tahun tidak berlaku.

Untuk mengambil metadata satu sesi secara langsung, teruskan ID-nya ke `GET /v1/compliance/apps/sessions/local/{session_id}`. Responsnya adalah objek sesi yang sama dengan yang dikembalikan endpoint daftar, tanpa envelope dan tanpa konten transkrip. ID sesi yang salah format mengembalikan [400 Bad Request](https://platform.claude.com/docs/id/manage-claude/compliance-errors#400-bad-request). Satu [404 Not Found](https://platform.claude.com/docs/id/manage-claude/compliance-errors#404-not-found) mencakup empat kasus yang tidak dibedakan oleh respons:

* Sesi tidak berada dalam organisasi yang dapat dibaca oleh kunci Anda (termasuk sesi di bawah organisasi induk lain).
* Sesi tidak ada.
* Retensi data nol berlaku untuk sesi tersebut.
* Setiap panggilan dalam sesi telah melewati periode retensi.

`product_surface` (string atau `null`) memberi tahu Anda dari produk mana sesi berasal. Nilainya `null` jika produk tidak tercatat. Jika tidak, nilainya adalah salah satu dari nilai berikut:

* `cowork`: Cowork di Claude Desktop pada mesin pengguna
* `claude_code`: Claude Code
* `claude_science`: Claude Science
* `claude_in_chrome`: chat bawaan di ekstensi browser Claude in Chrome
* `office_agents/excel`, `office_agents/powerpoint`, `office_agents/word`, atau `office_agents/outlook`: Claude for Microsoft 365 di Excel, PowerPoint, Word, atau Outlook
* `office_agents/google_docs`, `office_agents/google_sheets`, atau `office_agents/google_slides`: add-in Claude untuk Google Docs, Google Sheets, atau Google Slides
* `office_agents`: Claude for Microsoft 365 atau salah satu add-in Google, jika aplikasinya tidak tercatat

Jika sebuah sesi menampilkan `office_agents` saja, tidak ada hal lain dalam respons yang memberi tahu Anda dari produk mana sesi tersebut berasal. Jangan berasumsi bahwa sesi tersebut berasal dari Claude for Microsoft 365.

Nilai ini berasal dari aktivitas terbaru sesi, sehingga dapat berubah seiring waktu. API mulai mencatat nilai Google pada 5 Oktober 2026. Sesi add-in Google yang aktivitas terbarunya terjadi pada atau sebelum tanggal tersebut dapat menampilkan `office_agents`. Jika pengguna bekerja lagi di sesi tersebut, nilainya beralih ke nilai Google yang sesuai.

<Note>
  **Bangun handler yang kompatibel ke depan.** Teruskan nilai `product_surface` yang tidak dikenali, dan abaikan field yang tidak diharapkan oleh handler Anda, agar integrasi Anda tetap berfungsi saat permukaan produk baru dirilis.
</Note>

### Tag pada sesi lokal

Pengguna dapat menetapkan tag, seperti kode biaya, pada sesi Claude Code atau Cowork lokal yang tidak berada dalam proyek claude.ai. Tag tersedia untuk [organisasi Claude Enterprise yang memenuhi syarat](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags).

Ketiga endpoint sesi lokal mengembalikan tag sesi dalam objek `tags`. Objek ini memiliki format yang sama dengan [objek `tags` pada chat](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#tags-on-a-chat). Jika API tidak dapat membaca tag dari satu sesi, seluruh permintaan mengembalikan error 503. Coba ulang permintaan dengan backoff, seperti yang dijelaskan di [Sesi lokal untuk sementara tidak tersedia](https://platform.claude.com/docs/id/manage-claude/compliance-errors#local-sessions-temporarily-unavailable).

`tags` memuat tag yang dikirim bersama panggilan Claude API terbaru yang dipertahankan dalam sesi, sehingga perubahan tag baru muncul setelah panggilan berikutnya dalam sesi tersebut. `tags` bernilai `{}` dalam kasus seperti berikut:

* Panggilan terbaru tidak memiliki tag atau dilakukan dalam proyek claude.ai.
* Organisasi sesi tidak memenuhi syarat untuk tag.
* Organisasi sesi menggunakan [“customer-managed encryption key” (kunci enkripsi yang dikelola pelanggan)](https://platform.claude.com/docs/id/manage-claude/cmek).

[Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) tidak mencatat perubahan tag pada sesi lokal. Agar tag tetap mutakhir, lakukan polling dengan jendela `updated_at.gte` yang saling tumpang tindih, seperti yang dijelaskan di [Sesi di mesin pengguna (sesi lokal)](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions).

### Mengambil transkrip sesi lokal

Endpoint messages mengembalikan transkrip sesi, yang direkonstruksi dari panggilan Claude API yang direkam: prompt pengguna, teks asisten, panggilan alat, dan bagian teks dari hasil alat, semuanya dikembalikan sebagaimana dikirim kecuali pemotongan ukuran. Tidak ada yang menyamarkan URL, kredensial, atau data pribadi dalam konten tersebut, jadi perlakukan transkrip sebagai data sensitif. Transkrip menghilangkan atau mengganti hal-hal berikut:

* Blok thinking tidak pernah disertakan.
* “System prompt” (prompt sistem) dari permintaan tidak pernah dikembalikan. Pesan penanda yang berbunyi `[system prompt content not shown]` menggantikannya (biasanya sekali untuk setiap sesi; sesi tanpa konten yang tersedia tidak memiliki penanda).
* Definisi alat dan konfigurasi server “Model Context Protocol”, atau MCP, bukan bagian dari transkrip.
* Gambar, PDF, dan blok biner atau terstruktur lainnya tidak dikembalikan. Masing-masing muncul sebagai blok `text` yang berbunyi `[<block type> content not shown]` (misalnya, `[image content not shown]`) dengan `truncated` diatur ke `true`. Item non-teks di dalam hasil alat, seperti hasil [pencarian web](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-search-tool) atau output dari [alat eksekusi kode](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool), diganti dengan satu entri `[N non-text item(s) not shown]`, dan `truncated` pada blok hasil alat bernilai `true`. Panggilan alat yang sesuai, dengan kueri pencarian atau kode dalam `input`-nya, tetap dikembalikan.
* Metadata sitasi pada blok `text`, seperti sitasi sumber pada jawaban yang memanfaatkan hasil pencarian web, dihilangkan. Teksnya sendiri dikembalikan, dan blok tersebut memiliki `truncated` yang diatur ke `true`.
* [Teks konektor yang disimpan dalam file](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#connector-text-in-files) tidak dikembalikan bersama panggilan konektor. `input` panggilan tersebut hanya menampilkan referensi ke file, dan hasil yang disimpan hanya menampilkan path file dan pratinjau singkat.

File instruksi proyek seperti `CLAUDE.md` muncul sebagai konten peran pengguna biasa. Konten skill muncul ketika klien mengirimkannya sebagai konten pesan dan tidak dibedakan dari teks pengguna lainnya. Untuk ringkasan cakupan, lihat [FAQ Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-faq#data-coverage-and-retention); untuk tabel yang membandingkan sesi lokal dengan sesi jarak jauh dan logging OpenTelemetry, lihat [Keluarga endpoint dan cakupan](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#endpoint-families-and-coverage).

```bash cURL
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/apps/sessions/local/clls_01HxKpLmNoPqRsTuVwXyZaBc/messages" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

```json Response
{
  "session": {
    "type": "compliance_local_session",
    "id": "clls_01HxKpLmNoPqRsTuVwXyZaBc",
    "organization_uuid": "9a1e0000-0000-0000-0000-000000000000",
    "workspace_id": "wrkspc_01SvYKoWVRVHoEbwESNvzYdR",
    "user": {
      "id": "user_01GpKpLmNoPqRsTuVwXyZaBc",
      "email_address": null
    },
    "product_surface": "cowork",
    "created_at": "2026-07-09T14:02:11Z",
    "updated_at": "2026-07-09T14:02:38Z",
    "tags": {
      "cost_code": "CC-4410"
    }
  },
  "data": [
    {
      "type": "compliance_local_session_message",
      "id": "clsm_01J4KpLmNoPqRsTuVwXyZaBa",
      "role": "user",
      "model": null,
      "created_at": "2026-07-09T14:02:11Z",
      "provenance": {
        "type": "synthetic_marker"
      },
      "content": [
        {
          "type": "text",
          "text": "[system prompt content not shown]",
          "truncated": true
        }
      ]
    },
    {
      "type": "compliance_local_session_message",
      "id": "clsm_01J4KpLmNoPqRsTuVwXyZaBc",
      "role": "user",
      "model": null,
      "created_at": "2026-07-09T14:02:11Z",
      "provenance": null,
      "content": [
        {
          "type": "text",
          "text": "Fix the failing test in tests/auth_test.py",
          "truncated": false
        }
      ]
    },
    {
      "type": "compliance_local_session_message",
      "id": "clsm_01J4KpLmNoPqRsTuVwXyZaBd",
      "role": "assistant",
      "model": "claude-opus-5-6",
      "created_at": "2026-07-09T14:02:11Z",
      "provenance": null,
      "content": [
        {
          "type": "text",
          "text": "I'll read the test file first.",
          "truncated": false
        },
        {
          "type": "tool_use",
          "id": "toolu_01AbCdEfGhIjKlMnOpQrSt",
          "name": "Read",
          "input": "{\"file_path\":\"tests/auth_test.py\"}",
          "truncated": false
        }
      ]
    },
    {
      "type": "compliance_local_session_message",
      "id": "clsm_01J4KpLmNoPqRsTuVwXyZaBe",
      "role": "user",
      "model": null,
      "created_at": "2026-07-09T14:02:38Z",
      "provenance": null,
      "content": [
        {
          "type": "tool_result",
          "tool_use_id": "toolu_01AbCdEfGhIjKlMnOpQrSt",
          "name": "Read",
          "is_error": false,
          "content": [
            {
              "type": "text",
              "text": "def test_login_expiry():\n    ..."
            }
          ],
          "truncated": false
        }
      ]
    },
    {
      "type": "compliance_local_session_message",
      "id": "clsm_01J4KpLmNoPqRsTuVwXyZaBf",
      "role": "assistant",
      "model": "claude-opus-5-6",
      "created_at": "2026-07-09T14:02:38Z",
      "provenance": null,
      "content": [
        {
          "type": "text",
          "text": "The test was asserting on a stale expiry timestamp. I've updated it.",
          "truncated": false
        }
      ]
    }
  ],
  "next_page": null
}
```

Respons menyematkan envelope `session` di samping array `data` yang dipaginasi. Catatan pertama dalam contoh ini adalah penanda yang menggantikan prompt sistem dari permintaan; `provenance`-nya dijelaskan nanti di bagian ini. Pada endpoint ini `user.email_address` selalu bernilai `null`: endpoint messages tidak me-resolve alamat email, sehingga `null` di sini tidak berarti akun pengguna telah dihapus. Untuk mengaitkan sesi dengan alamat email, gabungkan `user.id` dengan [endpoint daftar](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions) atau endpoint pengambilan (`GET /v1/compliance/apps/sessions/local/{session_id}`).

Pesan dikembalikan dari yang tertua lebih dulu secara default; berikan `order=desc` untuk membalik urutan. Paginasi menggunakan skema `page`/`next_page` yang sama dengan endpoint list, dengan `limit` default 100 dan maksimum 1.000. Sebuah halaman dapat berakhir lebih awal ketika respons mencapai batas ukurannya, sehingga halaman dengan pesan kurang dari `limit` tidak berarti Anda telah mencapai akhir; terus lakukan paginasi hingga `next_page` bernilai `null`. Kursor halaman terikat pada sesi dan urutan pengurutan saat kursor tersebut diterbitkan, dan kursor suatu penelusuran kedaluwarsa 24 jam setelah halaman pertamanya: kursor yang kedaluwarsa mengembalikan [400 Bad Request](https://platform.claude.com/docs/id/manage-claude/compliance-errors#400-bad-request) yang meminta Anda memulai ulang tanpa parameter `page`, dan penelusuran yang dimulai ulang mencerminkan batas retensi saat ini. Kursor yang diterbitkan untuk sesi atau `order` yang berbeda juga mengembalikan 400, sebagai kursor yang tidak valid.

Pada sesi yang sangat besar, endpoint messages dapat mengembalikan 400 untuk suatu halaman, dengan pesan yang menyatakan bahwa halaman tersebut terlalu besar untuk dibaca; lihat [Halaman transkrip terlalu besar](https://platform.claude.com/docs/id/manage-claude/compliance-errors#transcript-page-too-large). Jangan mencoba ulang permintaan tersebut. Jika permintaan tersebut menggunakan `order=desc`, baca sesi tersebut dari yang tertua lebih dulu mulai dari halaman pertamanya, tanpa `order` dan tanpa `page`, dan atur batas waktu permintaan klien Anda setidaknya 5 menit. Jika halaman dengan urutan tertua lebih dulu mengembalikan error yang sama, entri panduan error tersebut menjelaskan apa yang harus dilakukan.

Pada sesi yang sangat besar, endpoint messages juga mungkin mengembalikan 429 dengan `error.details.error_code` bernilai `transcript_read_server_busy`. Ini tidak berarti organisasi Anda melampaui batas laju. Tidak seperti 400, coba ulang permintaan ini: tunggu selama jumlah detik yang tertera di header `retry-after`, lalu kirim permintaan yang sama lagi tanpa perubahan (dengan nilai `page` yang sama, jika ada). Lihat [Server sibuk membaca transkrip besar](https://platform.claude.com/docs/id/manage-claude/compliance-errors#server-busy-reading-large-transcripts).

Setiap pesan memiliki `role` (`user` atau `assistant`) dan array `content` yang berisi blok `text`, `tool_use`, dan `tool_result`. Pesan juga memiliki `model`: pada giliran asisten yang ditangkap dari Claude API, ini adalah model yang melayani giliran tersebut. `model` bernilai `null` pada pesan pengguna dan pada pesan asisten mana pun yang `provenance`-nya diisi, karena riwayat yang diklaim klien dan penanda sintetis tidak dihasilkan oleh model, dan model yang melayani tidak diketahui untuk konten yang tidak tersedia. Blok `text` memiliki `text` dan `truncated`. Blok `tool_use` memiliki `id`, `name`, `input`, dan `truncated`, dengan `input` berupa string yang dienkode JSON, bukan objek. Blok `tool_result` memiliki `tool_use_id`, `name`, `is_error`, array `content` berisi entri `text`, dan `truncated`. Panggilan dan hasil alat MCP, serta sebagian besar panggilan dan hasil alat server, dinormalisasi ke dalam bentuk `tool_use` dan `tool_result` yang sama ini; jenis blok lainnya muncul sebagai placeholder `[<block type> content not shown]`. `id` pesan stabil selama giliran tersebut disimpan. Setiap pesan yang direkonstruksi dari panggilan inferensi yang sama memiliki timestamp panggilan tersebut, sehingga pesan yang berurutan sering kali berbagi nilai `created_at`; pertahankan urutan yang dikembalikan alih-alih mengurutkan ulang berdasarkan timestamp.

Setiap pesan juga memiliki field `provenance` yang menjelaskan bagaimana kontennya direkam. `provenance` bernilai `null` untuk konten terverifikasi yang direkam oleh Claude API, yang merupakan kasus umum. Jika tidak, nilainya adalah objek yang `type`-nya menandai pengecualian:

* `content_unavailable` berarti konten tidak dapat dikembalikan. Array `content` kosong, dan `provenance.reason` menyatakan alasannya. `not_captured` berarti tidak ada konten yang tersedia untuk giliran tersebut. Hal ini tidak membuktikan bahwa tidak ada catatan yang disimpan: konten yang ditahan dari Compliance API oleh kebijakan penanganan data Anthropic dilaporkan dengan alasan yang sama, begitu pula giliran individual dalam sesi yang selebihnya tertangkap yang tidak tersedia karena alasan tersebut. Kunci yang dikelola pelanggan yang tidak dapat digunakan adalah satu-satunya pengecualian dan sebagai gantinya mengembalikan [503 Service Unavailable](https://platform.claude.com/docs/id/manage-claude/compliance-errors#local-sessions-temporarily-unavailable). `client_aborted` berarti klien menutup koneksi atau membatalkan permintaan sebelum respons selesai, sehingga respons giliran tersebut tidak ditangkap; output parsial apa pun yang sudah di-stream ke klien tidak disertakan, dan alasan ini hanya berlaku untuk giliran dengan role asisten. `cmek_key_revoked` dicadangkan untuk konten yang dienkripsi dengan kunci yang dikelola pelanggan milik organisasi Anda ketika kunci tersebut tidak tersedia (misalnya, dicabut). Nilai ini saat ini tidak dikembalikan, karena kunci yang tidak dapat digunakan menghasilkan 503, tetapi tangani nilai ini untuk kompatibilitas ke depan. `retention_elapsed` berarti konten telah melewati periode retensi. `oversize` berarti satu pesan melebihi batas ukuran per pesan; pesan tersebut tetap dikembalikan, dengan array `content` yang kosong.
* `client_asserted` menandai pesan asisten yang diberikan klien sebagai riwayat percakapan dan tidak dapat dicocokkan dengan respons yang direkam; kepengarangannya tidak terverifikasi.
* `synthetic_marker` menandai catatan yang dihasilkan oleh endpoint itu sendiri, seperti penanda yang menggantikan prompt sistem. Ketika klien menulis ulang atau memadatkan riwayat percakapannya di tengah sesi (misalnya, setelah pemadatan konteks), transkrip menyisipkan pesan penanda pada titik tersebut dan melanjutkan dengan konten baru yang dikirim klien. Ketika organisasi Anda memiliki periode retensi yang terbatas dan konten baru tersebut menyertakan pesan asisten, transkrip menahan konten baru hingga dan termasuk pesan asisten terakhirnya (penanda kedua mencatat hal ini) dan hanya menampilkan pesan pengguna setelah titik tersebut, diikuti oleh sisa sesi.

Pesan penanda dan pesan yang diklaim klien diawali dengan blok `text` penjelasan dalam tanda kurung siku yang ditandai `truncated: true`, misalnya `[system prompt content not shown]`. Perlakukan catatan ini sebagai ada tetapi tidak tersedia atau tidak terverifikasi, bukan hilang, dan toleransi jenis dan alasan `provenance` yang tidak dikenali.

Dua parameter membatasi berapa banyak byte dari setiap blok alat yang dikembalikan: `tool_use_input_max_bytes` dan `tool_result_max_bytes`, keduanya default 10.000 byte. Teruskan `-1` untuk maksimum server (sekitar 1 MiB untuk setiap string); `0` mengembalikan [400 Bad Request](https://platform.claude.com/docs/id/manage-claude/compliance-errors#400-bad-request), dan nilai di atas maksimum akan dibatasi ke maksimum tersebut. String yang terpotong oleh salah satu batas dipotong pada batas karakter dan diberi sufiks in-band (misalnya, `…[truncated; pass tool_result_max_bytes=-1 for the server max]`), dan bloknya memiliki `"truncated": true`. Oleh karena itu, `input` `tool_use` yang terpotong bukan lagi JSON yang valid, jadi parse input alat hanya dari blok yang tidak terpotong (atau naikkan batasnya dan ambil ulang). Blok bertipe `text` selalu dibatasi pada maksimum server yang sama, yaitu sekitar 1 MiB; tidak ada parameter yang dapat menaikkannya, dan blok `text` yang mencapai batas tersebut juga memiliki `"truncated": true`.

Claude Science memanggil konektor (server MCP) dari kode yang dijalankannya melalui alat `repl`, bukan sebagai alat yang diberi nama terpisah, sehingga tidak ada blok dalam transkrip Claude Science yang dinamai sesuai konektor. Setiap panggilan konektor muncul dalam kode di dalam `input` blok `tool_use` `repl` (misalnya, panggilan `host.mcp("<server>", "<tool>", ...)`), dan output konektor muncul di `tool_result` yang sesuai hanya jika kode tersebut mencetaknya. Sesi Cowork dan Claude Code berbeda: keduanya memanggil setiap alat konektor dengan namanya sendiri `mcp__<server>__<tool>`, yang merupakan `name` dari blok `tool_use`. Untuk memantau penggunaan konektor dalam sesi Claude Science, parse string `input` dan cocokkan berdasarkan kode yang dikandungnya, bukan berdasarkan nama alat. Berikan `tool_use_input_max_bytes=-1` untuk sesi ini agar input kode yang panjang dikembalikan hingga maksimum server alih-alih dipotong pada default 10.000 byte sebelum panggilan konektor muncul.

Konten transkrip mematuhi periode retensi yang dijelaskan di bagian [Sesi di mesin pengguna](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions). Ketika panggilan paling awal dalam sesi telah melewati periode tersebut, transkrip diawali dengan satu placeholder `content_unavailable` dengan `reason` bernilai `retention_elapsed`, diikuti oleh pesan-pesan yang masih disimpan. Ketika setiap panggilan dalam sesi telah melewati periode retensi, endpoint pesan mengembalikan [404 Not Found](https://platform.claude.com/docs/id/manage-claude/compliance-errors#404-not-found), sama seperti untuk sesi di organisasi yang tidak dapat dibaca oleh kunci Anda, sesi yang tidak ada, dan sesi yang menerapkan retensi data nol. ID sesi yang salah format mengembalikan [400 Bad Request](https://platform.claude.com/docs/id/manage-claude/compliance-errors#400-bad-request).

## Sesi di cloud (sesi jarak jauh)

Sesi Cowork yang dimulai di claude.ai web atau seluler dan sesi Claude Tag yang dimulai di Slack berjalan di cloud dalam lingkungan yang dikelola Anthropic; sesi Claude Tag juga dapat berjalan di kumpulan runner yang di-hosting sendiri. Compliance API mengekspos sesi jarak jauh ini melalui dua endpoint: `GET /v1/compliance/apps/sessions/remote` mencantumkan metadata sesi, dan `GET /v1/compliance/apps/sessions/remote/{session_id}/messages` mengembalikan transkrip satu sesi. Keduanya memerlukan cakupan `read:compliance_user_data`, dan keduanya dihitung terhadap batas laju Compliance API bersama ditambah anggaran permintaan kedua yang khusus untuk endpoint ini; lihat [429 Too Many Requests](https://platform.claude.com/docs/id/manage-claude/compliance-errors#429-too-many-requests).

Endpoint list secara default menggunakan cakupan seluruh organisasi: hilangkan `organization_ids[]` untuk menyertakan setiap organisasi claude.ai yang dapat dibaca oleh kunci Anda, atau berikan hingga 500 nilai untuk mempersempit cakupan. Sebagai gantinya, untuk membatasi daftar ke pengguna tertentu, berikan 1–10 nilai `user_ids[]`. Dapatkan ID dari [Daftar pengguna organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#list-organization-users). Filter ini mencocokkan pengguna pemilik sesi, sehingga sesi milik agen, termasuk sesi Claude Tag milik agen, dikecualikan setiap kali `user_ids[]` ditetapkan. Batasi hasil berdasarkan waktu dengan parameter rentang `created_at` (`gte`, `gt`, `lt`, `lte`, dalam format RFC 3339). Tidak ada filter `scheduled_task_id`. Untuk mencantumkan sesi berdasarkan aktivitas terbarunya, lihat [Melakukan polling sesi dengan aktivitas baru](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#poll-for-sessions-with-new-activity). Permintaan berikut mencantumkan sesi yang dibuat sejak tanggal tertentu.

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/apps/sessions/remote" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21" \
  --data-urlencode "created_at.gte=2026-06-01T00:00:00Z" \
  --data-urlencode "limit=100"
```

```json Response
{
  "data": [
    {
      "id": "cse_01WpQrStUvXyZaBcDeFgHjK6",
      "organization_uuid": "91012d09-e48b-438e-a489-1bebfd8fa6f9",
      "user": {
        "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
        "email_address": "user@example.com"
      },
      "agent_id": null,
      "started_by_user": null,
      "status": "active",
      "created_at": "2026-07-01T17:04:05Z",
      "updated_at": "2026-07-01T18:00:41Z",
      "product_surface": "cowork_remote",
      "claude_project_id": "claude_proj_01KGp4eZNug9ri4kE35RSppq",
      "scheduled_task_id": null,
      "tags": {}
    },
    {
      "id": "cse_01TkNpRsUvWxYzAbCdEfGhJ4",
      "organization_uuid": "91012d09-e48b-438e-a489-1bebfd8fa6f9",
      "user": {
        "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
        "email_address": "user@example.com"
      },
      "agent_id": null,
      "started_by_user": null,
      "status": "archived",
      "created_at": "2026-06-28T09:15:22Z",
      "updated_at": "2026-06-28T09:47:10Z",
      "product_surface": "cowork_remote",
      "claude_project_id": null,
      "scheduled_task_id": "trig_01HnRsTuVwXyZaBcDeFgHjK7",
      "tags": {
        "cost_code": "CC-4410"
      }
    }
  ],
  "next_page": "page_AAEfMk93cXpYdGxrZXk"
}
```

Secara default (`order_by=created_at`), hasil diurutkan dalam urutan kronologis terbalik (terbaru terlebih dahulu) berdasarkan `created_at`. Setiap respons memuat paling banyak `limit` hasil (default 100, maksimum 500). Endpoint ini melakukan paginasi dengan token `page` dan `next_page` (lihat [Memaginasi hasil](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed#paginate-results)): teruskan nilai `next_page` dari respons sebagai parameter kueri `page` pada permintaan berikutnya, dan berhenti ketika `next_page` bernilai `null`.

Sebuah sesi dimiliki oleh pengguna atau agen, tidak pernah keduanya. Untuk sesi milik pengguna, `user` memuat ID dan alamat email pemilik (`email_address` bernilai `null` ketika pengguna tidak lagi menjadi anggota organisasi yang dapat dibaca oleh kunci Anda) dan `agent_id` bernilai `null`. Untuk sesi milik agen (misalnya, sesi Claude Tag yang dimulai oleh mention di Slack), `user` bernilai `null` dan `agent_id` memuat ID agen (awalan `cagt_`). Pada sesi tersebut, `started_by_user` mengidentifikasi manusia yang memulai sesi jika tercatat, sehingga nilainya dapat `null` pada sesi Claude Tag. Pada sesi milik pengguna, `started_by_user` bernilai `null`.

Setiap eksekusi tugas terjadwal Cowork di cloud berlangsung dalam sesi yang memiliki pemilik yang sama dengan tugas tersebut. Ketika pengguna membuat tugas di Cowork, sesi-sesi tersebut dimiliki oleh pengguna: `user` mengidentifikasi pengguna tersebut, dan `agent_id` serta `started_by_user` bernilai `null`. Filter `user_ids[]` yang menyebutkan pengguna tersebut mencocokkan sesi-sesi ini. Sebuah eksekusi dapat memulai sesi baru atau melanjutkan sesi yang sudah ada. Ketika eksekusi melanjutkan sesi yang sudah ada, `created_at` sesi tersebut adalah waktu sesi dimulai, bukan waktu eksekusi berlangsung.

`scheduled_task_id` (awalan `trig_`) adalah ID tugas yang eksekusinya memulai sesi tersebut; tugas tersebut mungkin sudah tidak ada lagi. Nilainya `null` ketika tidak ada tugas yang tercatat, meskipun ada tugas yang memulai sesi tersebut atau dijalankan di dalamnya. Eksekusi yang melanjutkan sesi yang sudah ada tidak mengubah `scheduled_task_id` sesi tersebut. Tidak ada field sesi yang memuat nama atau jadwal tugas.

`claude_project_id` adalah ID [proyek claude.ai](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#retrieve-projects-and-attachments) tempat sesi tersebut berada (awalan `claude_proj_` atau, dalam pengalaman Projects baru, `chan_`), atau `null` ketika sesi tidak berada dalam proyek. Nilainya juga dapat `null` untuk sesi yang masih tersisa setelah proyeknya dalam pengalaman Projects baru dihapus. Lihat [Konten yang dapat disisakan oleh penghapusan](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#content-the-delete-can-leave).

`status` adalah salah satu dari `pending`, `active`, `paused`, `archived`, atau `failed`. Sebuah sesi berstatus `pending` selama sedang disiapkan; sesi `pending` belum memiliki transkrip, dan endpoint messages mengembalikan 404 untuknya hingga penyiapan selesai. Sesi yang telah dihapus tidak pernah dikembalikan.

`product_surface` (string atau `null`) mengidentifikasi produk yang membuat sesi. `claude_projects` untuk sesi dalam pengalaman Projects baru. Lihat [Mencantumkan sesi proyek](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#list-a-projects-sessions). `cowork_remote` untuk sesi Cowork di cloud, termasuk sesi yang dimulai di claude.ai web atau seluler dan eksekusi tugas terjadwal Cowork di cloud. `claude_tag` untuk sesi Claude Tag yang dimulai di Slack.

Untuk mengambil chat dalam pengalaman Claude terpadu, termasuk bagian yang berjalan di cloud, gunakan endpoint chat ([Mendapatkan pesan chat](https://platform.claude.com/docs/id/api/compliance/apps/chats/messages/list)). Daftar sesi jarak jauh juga mengembalikan sesi tempat chat tersebut berlanjut, sebagai `cowork_remote`, sehingga ekspor chat dan sesi jarak jauh sekaligus akan memuat sebagian besar pekerjaan tersebut dua kali. Masing-masing dapat memuat konten yang tidak dimuat oleh yang lain, jadi simpan kedua catatan tersebut. Misalnya, pesan pengguna dalam sesi jarak jauh tidak menyertakan file yang dilampirkan atau teks panjang yang ditempelkan, dan biasanya tidak menunjukkan bahwa file atau teks tersebut ada. Chat mencantumkannya di `files`. Untuk konten yang tidak disertakan chat, lihat [Apa yang tidak dikembalikan oleh pesan chat](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#what-chat-messages-do-not-return).

<Note>
  **Bangun handler yang kompatibel ke depan.** Teruskan nilai `status` dan `product_surface` yang tidak dikenali, dan abaikan field yang tidak diharapkan oleh handler Anda, sehingga integrasi Anda tetap berfungsi saat status dan permukaan produk baru dirilis.
</Note>

### Tag pada sesi jarak jauh

Pengguna dapat menetapkan tag, seperti kode biaya, pada sesi yang mereka miliki dan yang tidak berada dalam proyek. Tag tersedia untuk [organisasi Claude Enterprise yang memenuhi syarat](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags).

Kedua endpoint sesi jarak jauh mengembalikan tag sesi dalam objek `tags`. Objek ini memiliki format yang sama dengan [objek `tags` pada chat](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#tags-on-a-chat). Jika API tidak dapat membaca tag dari satu sesi, seluruh permintaan mengembalikan error 503. Coba ulang permintaan dengan backoff, seperti yang dijelaskan di [500 Internal Server Error](https://platform.claude.com/docs/id/manage-claude/compliance-errors#500-internal-server-error).

Sesi tanpa tag memiliki `{}`. Sesi juga dapat memiliki `{}` dalam kasus seperti berikut:

* Sesi berada dalam proyek.
* Sesi disimpan dengan [kunci enkripsi yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/cmek).
* Organisasi sesi tidak memenuhi syarat untuk tag.

Untuk mendapatkan tag terkini dari satu sesi, baca `session.tags` dalam [respons transkrip](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-a-remote-session-transcript)-nya. Dalam respons tersebut, `claude_project_id` selalu bernilai `null`. Jika `tags` bernilai `{}`, gunakan endpoint list untuk melihat apakah sesi tersebut berada dalam proyek.

Polling berdasarkan `updated_at` dapat melewatkan perubahan tag. Untuk mengikuti perubahan tag, baca aktivitas `ccr_session_tags_updated` di [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed). Aktivitas ini memiliki batasan berikut:

* Aktivitas mencantumkan ID kunci tag yang berubah, tidak pernah teks kunci tag atau nilainya. Untuk membaca teks kunci tag, lihat [Tag pada chat](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#tags-on-a-chat).
* Memindahkan sesi ke dalam atau ke luar proyek tidak mencatat aktivitas tersebut.
* Ketika chat berlanjut dalam sebuah sesi, perubahan tag pada sesi tersebut mencatat `claude_chat_tags_updated` sebagai gantinya.

### Mencantumkan sesi proyek

Dalam [pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#the-new-projects-experience), percakapan proyek dan setiap thread-nya berjalan sebagai satu atau beberapa sesi jarak jauh. Pada masing-masing sesi tersebut, `product_surface` bernilai `claude_projects` dan `claude_project_id` adalah ID proyek. `user` mengidentifikasi pemilik proyek, dan `agent_id` bernilai `null`. Thread yang berjalan di mesin pengguna juga dapat dikembalikan sebagai sesi lokal, dan tidak ada field yang menautkan keduanya.

Daftar sesi jarak jauh mengembalikan sesi-sesi ini, tetapi daftar tersebut dapat tidak menyertakan sebagian sesi:

* Dengan atau tanpa filter proyek, daftar tersebut dapat tidak menyertakan sesi yang dimulai sebelum 13 November 2026.
* Tanpa filter, daftar tersebut juga tidak menyertakan sesi yang dimulai sebelum Compliance API mencakup proyek-proyek ini untuk organisasi Anda. Gunakan filter untuk mencantumkan sesi tersebut.
* Tanpa filter, daftar tersebut juga tidak menyertakan eksekusi yang memiliki sesinya sendiri dari tugas terjadwal Claude Code milik proyek.

Untuk mencantumkan hanya sesi dari proyek tertentu, berikan 1–10 nilai `project_ids[]`. Filter ini hanya menerima ID proyek dalam pengalaman Projects baru (`is_coordinated` bernilai `true`), yang dapat Anda peroleh dari [Mencantumkan proyek](https://platform.claude.com/docs/id/api/compliance/apps/projects/list). Permintaan harus mencakup tepat satu organisasi: jika kunci Anda dapat membaca beberapa organisasi, berikan `organization_uuid` proyek sebagai satu-satunya nilai `organization_ids[]`. Anda tidak dapat menggabungkan filter ini dengan `user_ids[]`. Filter ini menerima proyek yang secara keseluruhan memuat hingga 5.000 sesi. Permintaan yang melanggar salah satu aturan ini mengembalikan 400. Lihat [Filter proyek tidak valid](https://platform.claude.com/docs/id/manage-claude/compliance-errors#invalid-project-filter). Permintaan berikut mencantumkan sesi dari satu proyek.

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/apps/sessions/remote" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21" \
  --data-urlencode "organization_ids[]=91012d09-e48b-438e-a489-1bebfd8fa6f9" \
  --data-urlencode "project_ids[]=chan_01Hq7ZkXw3Tn5vB8mRc2LdPy"
```

```json Response
{
  "data": [
    {
      "id": "cse_01RmTvWxYzAbCdEfGhJkMnP8",
      "organization_uuid": "91012d09-e48b-438e-a489-1bebfd8fa6f9",
      "user": {
        "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
        "email_address": "user@example.com"
      },
      "agent_id": null,
      "started_by_user": null,
      "status": "active",
      "created_at": "2026-12-01T16:20:11Z",
      "updated_at": "2026-12-01T16:42:57Z",
      "product_surface": "claude_projects",
      "claude_project_id": "chan_01Hq7ZkXw3Tn5vB8mRc2LdPy",
      "scheduled_task_id": null,
      "tags": {}
    }
  ],
  "next_page": null
}
```

Filter ini mengembalikan eksekusi tugas terjadwal yang berlangsung di percakapan proyek atau di sebuah thread.

Filter ini juga dapat mengembalikan eksekusi yang memiliki sesinya sendiri dari tugas terjadwal proyek, jika eksekusi tersebut dimulai pada atau setelah 24 November 2026. Filter ini juga mengembalikan sebagian besar sesi yang dipindahkan ke proyek dari proyek klasik. Sesi-sesi ini mempertahankan `product_surface`-nya sendiri, seperti `cowork_remote`, atau `null` untuk eksekusi tugas terjadwal Claude Code.

Kecuali thread di mesin pengguna, filter ini tidak mengembalikan sesi yang dimulai oleh salah satu sesi proyek untuk pengguna. `chats_count` proyek juga tidak menghitungnya.

### Melakukan polling sesi dengan aktivitas baru

Agar ekspor tetap mutakhir, cantumkan setiap sesi sekali dalam urutan default. Kemudian, lakukan polling dengan `order_by=updated_at` dan `updated_at.gte` (atau `updated_at.gt`) untuk mencantumkan sesi yang aktif sejak waktu tertentu, dimulai dari yang paling lama tidak aktif. Pada endpoint ini, `updated_at` adalah waktu aktivitas transkrip terbaru suatu sesi. Daftar dapat menyertakan sesi yang terakhir aktif sesaat sebelum waktu yang Anda berikan. Permintaan berikut mencantumkan sesi dengan aktivitas sejak waktu tertentu.

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/apps/sessions/remote" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21" \
  --data-urlencode "order_by=updated_at" \
  --data-urlencode "updated_at.gte=2026-12-03T08:00:00Z" \
  --data-urlencode "limit=500"
```

Setiap entri memiliki field yang sama seperti dalam urutan default. Lakukan hal berikut pada setiap eksekusi:

* **Mulai sekitar 2 jam sebelum eksekusi terakhir Anda yang selesai dimulai.** Sebuah eksekusi selesai ketika mencapai `next_page` bernilai `null` dan Anda telah mengambil transkripnya. Hitung pencantuman pertama dalam urutan default sebagai sebuah eksekusi. Catat kapan setiap eksekusi dimulai, dan tetapkan `updated_at.gte` eksekusi berikutnya sekitar 2 jam sebelum waktu mulai eksekusi terakhir yang selesai. Jangan gunakan `updated_at` terbaru yang Anda terima: `updated_at` dapat tertinggal dari aktivitas, dalam giliran yang panjang hingga 1 jam atau lebih, dan waktu satu sesi dapat disimpan setelah waktu sesi lain yang lebih akhir.
* **Ikuti `next_page` hingga bernilai `null`,** dengan parameter yang sama di setiap halaman. Daftar mengikuti aktivitas baru dan berakhir ketika mencapai waktu sekarang.
* **Lakukan deduplikasi berdasarkan `id`.** Eksekusi yang tumpang tindih mengembalikan sesi lebih dari sekali, begitu pula satu eksekusi jika sesi aktif selama eksekusi tersebut. Simpan entri terbaru, ambil ulang transkrip sesi meskipun `updated_at`-nya tidak berubah, dan lakukan deduplikasi pesannya berdasarkan `id`.

Pada halaman pertama, `updated_at.gte` atau `updated_at.gt` harus berada dalam 30 hari terakhir. Setelah jeda yang lebih lama, cantumkan setiap sesi sekali dalam urutan default, lalu lakukan polling lagi.

Cantumkan juga setiap sesi dalam urutan default dari waktu ke waktu. Dalam kasus yang jarang terjadi, waktu aktivitas suatu sesi tercatat terlambat atau tidak tercatat sama sekali, dan polling melewatkan aktivitas tersebut tanpa error. Mengambil transkrip sesi tidak bergantung pada waktu tersebut. Perubahan status dan penghapusan tidak memajukan `updated_at`, sehingga polling juga tidak melaporkannya.

Dengan `order_by=updated_at`, satu-satunya filter lain yang dapat Anda gunakan adalah `organization_ids[]`, dan filter `updated_at.*` hanya berfungsi dengan `order_by=updated_at`. Permintaan yang melanggar salah satu aturan ini mengembalikan 400. Lihat [Urutan atau filter sesi jarak jauh tidak valid](https://platform.claude.com/docs/id/manage-claude/compliance-errors#invalid-remote-session-order-or-filter). Permintaan ini juga memiliki batas laju tersendiri. Lihat [429 Too Many Requests](https://platform.claude.com/docs/id/manage-claude/compliance-errors#429-too-many-requests).

### Mengambil transkrip sesi jarak jauh

Endpoint messages mengembalikan transkrip sesi: prompt pengguna, respons asisten, serta panggilan alat dan hasilnya. Blok thinking dan gambar tidak disertakan. Untuk ringkasan cakupan, lihat [FAQ Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-faq#data-coverage-and-retention); untuk tabel yang membandingkan sesi jarak jauh dengan sesi lokal dan logging OpenTelemetry Cowork, lihat [Keluarga endpoint dan cakupan](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#endpoint-families-and-coverage).

Transkrip tidak menyertakan setiap pesan yang diterima Claude, dan tidak setiap pesan `user` berasal dari seseorang. Lihat [Apa yang tidak disertakan dalam transkrip sesi jarak jauh](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#remote-transcript-gaps).

```bash cURL
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/apps/sessions/remote/cse_01WpQrStUvXyZaBcDeFgHjK6/messages" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

```json Response
{
  "session": {
    "id": "cse_01WpQrStUvXyZaBcDeFgHjK6",
    "organization_uuid": "91012d09-e48b-438e-a489-1bebfd8fa6f9",
    "user": {
      "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
      "email_address": null
    },
    "agent_id": null,
    "started_by_user": null,
    "status": "active",
    "created_at": "2026-07-01T17:04:05Z",
    "updated_at": "2026-07-01T18:00:41Z",
    "product_surface": "cowork_remote",
    "claude_project_id": null,
    "scheduled_task_id": null,
    "tags": {}
  },
  "data": [
    {
      "id": "csev_01HjKmNpQrStUvWxYzAbCdE2",
      "role": "user",
      "created_at": "2026-07-01T17:04:05Z",
      "content": [
        {
          "type": "text",
          "text": "Summarize the customer feedback in the attached spreadsheet.",
          "truncated": false
        }
      ],
      "sent_by_user_id": null,
      "content_unavailable": false
    },
    {
      "id": "csev_01BcDeFgHjKmNpQrStUvWxY4",
      "role": "assistant",
      "created_at": "2026-07-01T17:04:06Z",
      "content": [
        {
          "type": "text",
          "text": "I'll start by reading the spreadsheet...",
          "truncated": false
        }
      ],
      "sent_by_user_id": null,
      "content_unavailable": false
    }
  ],
  "next_page": null
}
```

Respons menyematkan envelope `session` di samping array `data` yang dipaginasi. Pada endpoint ini, envelope selalu memiliki `user.email_address`, `started_by_user`, dan `claude_project_id` bernilai `null`; dapatkan nilai-nilai tersebut dari endpoint list sebagai gantinya. `scheduled_task_id` pada envelope memiliki nilai yang sama seperti pada endpoint list.

Pesan dikembalikan dari yang terlama lebih dulu secara default; teruskan `order=desc` untuk membalik urutan. Paginasi menggunakan skema `page`/`next_page` yang sama dengan endpoint list, dengan `limit` default 100 dan maks 1.000. Sebuah halaman dapat berakhir lebih awal ketika respons mencapai batas ukurannya, sehingga halaman dengan pesan kurang dari `limit` tidak berarti Anda telah mencapai akhir; teruslah melakukan paginasi hingga `next_page` bernilai `null`.

Setiap pesan memiliki `role` (`user` atau `assistant`) dan array `content` berisi blok `text`, `tool_use`, dan `tool_result`. Nilai `created_at` pesan adalah timestamp commit: pesan berurutan dapat berbagi timestamp atau sedikit terbalik, jadi pertahankan urutan yang dikembalikan alih-alih mengurutkan ulang berdasarkan `created_at`. Pada sesi milik agen, `sent_by_user_id` mencatat pengguna yang mengirim pesan pengguna tertentu ketika dapat diatribusikan; nilainya `null` jika tidak, termasuk pada semua pesan asisten. Ketika konten pesan tidak dapat dikembalikan sama sekali (misalnya, melebihi batas ukuran), pesan memiliki `content_unavailable` diatur ke `true`.

Dua parameter membatasi berapa banyak byte dari setiap blok alat yang dikembalikan: `tool_use_input_max_bytes` dan `tool_result_max_bytes`, keduanya default 10.000 byte. Teruskan `-1` untuk maksimum server (sekitar 1 MiB untuk setiap string); `0` mengembalikan [400 Bad Request](https://platform.claude.com/docs/id/manage-claude/compliance-errors#400-bad-request). Blok yang terpotong oleh salah satu batas memiliki `"truncated": true`, dan input `tool_use` yang terpotong bukan lagi JSON yang valid, jadi parse input alat hanya dari blok yang tidak terpotong (atau naikkan batasnya dan ambil ulang).

Endpoint messages mengembalikan [404 Not Found](https://platform.claude.com/docs/id/manage-claude/compliance-errors#404-not-found) untuk sesi `pending`, sesi yang tidak ada atau telah dihapus, dan sesi di organisasi yang tidak dapat dibaca kunci Anda.

### Teks konektor yang disimpan dalam file

Di beberapa organisasi, Claude dapat meneruskan teks konektor melalui file alih-alih menuliskannya dalam percakapan. Jika demikian, blok `tool_result` biasanya diakhiri dengan entri `text` tambahan yang memuat teks tersebut, jadi pindai input alat dan hasil alat.

* **Teks yang dikirim ke konektor:** `input` blok `tool_use` memuat `sha256:<hash>:<path>` sebagai pengganti argumen teks yang panjang. Hasilnya diakhiri dengan satu entri untuk setiap referensi tersebut: baris `[Text from file sha256:<hash>:<path>]`, lalu teksnya. Entri tersebut dapat tidak ada, misalnya ketika panggilan ditolak atau pengguna menghentikan Claude saat sedang berjalan. Entri tersebut juga dapat tidak ada ketika teks diedit sebelum dikirim atau sesi berjalan di pool runner yang di-hosting sendiri. Unggahan file dan lampiran menggunakan jenis referensi yang sama tetapi tidak mendapatkan entri.
* **Hasil konektor yang disimpan ke file:** Hasilnya memuat path file dan pratinjau singkat. Hasil tersebut diakhiri dengan satu atau beberapa entri, masing-masing dengan baris `[Text from file <path>]` lalu teks yang disimpan. Entri-entri ini dapat tidak ada, misalnya ketika hasilnya terlalu panjang untuk ditampilkan dalam percakapan.

Setiap entri dipotong menjadi 10.000 byte secara default. Untuk mendapatkan lebih banyak, teruskan `tool_result_max_bytes=-1`. Untuk [pesan chat](https://platform.claude.com/docs/id/api/compliance/apps/chats/messages/list), default-nya adalah 10.000 karakter, dan parameternya adalah `tool_result_max_chars`.

Sebuah alat dapat mengembalikan teks yang terlihat seperti entri. Untuk mengonfirmasi teks yang dikirim, ambil entri yang tidak terpotong dan bandingkan hash SHA-256 dari teks UTF-8 setelah baris pertamanya dengan hash dalam `input`. Teks yang disimpan tidak memiliki hash untuk diperiksa.

Transkrip sesi lokal tidak menyertakan entri-entri ini.

### Apa yang tidak disertakan dalam transkrip sesi jarak jauh

Di Claude Tag, pesan dari sesi Claude lain dan postingan Slack dari bot lain dapat mencapai sesi di luar giliran seseorang. Sebagian besar dikembalikan sebagai pesan `user` dengan objek `delivery` yang menyatakan bagaimana masing-masing pesan tiba dan, jika tercatat, siapa pengirimnya.

Transkrip memiliki batasan berikut:

* Dalam sesi jarak jauh mana pun, pesan `user` dapat menyertakan [teks yang ditambahkan Anthropic untuk Claude](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#text-that-anthropic-adds). Transkrip menghilangkan sebagian teks tersebut.
* Tidak setiap pesan `user` berasal dari seseorang, bahkan ketika pesan tersebut tidak memiliki objek `delivery`. Postingan yang dibuat aplikasi melalui akun Slack seseorang dapat muncul sebagai pesan `user`. Begitu pula jawaban Claude dari sesi milik orang tersebut.
* Claude tidak menerima setiap postingan Slack, jadi simpan riwayat Slack Anda jika Anda memerlukan setiap postingan.

### Teks yang ditambahkan Anthropic ke pesan pengguna

Dalam sesi jarak jauh mana pun, server Anthropic dapat menambahkan teks untuk Claude ke pesan `user`. Transkrip menghilangkan sebagian teks tersebut dan tidak selalu menandai sisanya. Di Claude Tag dan [pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#the-new-projects-experience), sebagian teks yang ditambahkan berada di antara tag bergaya XML di dalam blok `text`:

* **`<system-note>`** memuat catatan untuk Claude, seperti cara menangani pesan atau apa yang berubah dalam sesi.
* **`<session-context nonce="...">`** memuat instruksi dan konteks untuk sesi, seperti instruksi dan memori proyek. Tag ini biasanya membuka pesan `user` pertama, dan dapat mencakup seluruh pesan. Tag penutupnya mengulangi atribut `nonce`.

Transkrip dapat menghilangkan sebagian atau seluruh teks di antara tag yang ditambahkan Anthropic, dan tidak ada field yang menandai penghilangan tersebut. Tag-nya tetap ada, sehingga transkrip dapat menampilkan pasangan kosong, seperti `<system-note></system-note>`.

Seseorang juga dapat mengetikkan tag ini ke dalam pesan, sehingga tag saja tidak membuktikan siapa yang menulis teks tersebut. Pasangan kosong juga tidak membuktikan bahwa teks telah dihilangkan. Saat Anda memindai atau meninjau transkrip, sertakan teks di antara tag tersebut.

## Sesi Claude Duet

[Endpoint sesi jarak jauh](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-remote-sessions) mengembalikan sesi Claude Duet, dalam tahap beta, dengan `product_surface` diatur ke `claude_duet`. Transkripnya menghilangkan sebagian konten, termasuk hal-hal berikut:

* Sisi Claude dalam panggilan suara
* Memori, alat internal, serta input dan hasil dari banyak alat lainnya
* Banner informasi saluran bantuan dan pemilu
* Giliran Claude sebelumnya dalam sesi yang dipindahkan dari produk lain

Sesi Claude Duet dapat memperoleh pesan baru tanpa `updated_at`-nya berubah, jadi ambil ulang transkripnya secara berkala.

## Retensi dan penghapusan

Endpoint sesi bersifat hanya-baca; sesi lokal dan jarak jauh tidak dapat dihapus melalui endpoint tersebut. Transkrip sesi lokal disimpan selama 6 tahun secara default, atau sesuai periode retensi percakapan kustom organisasi Anda ketika periode terbatas ditetapkan, atau 30 hari di organisasi dengan kesiapan HIPAA diaktifkan, seperti dijelaskan di bagian [Sesi di mesin pengguna](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions).

Transkrip sesi jarak jauh (seperti Cowork di cloud) tidak memiliki periode retensi default. Sesi di cloud yang dimulai Claude dari chat dihapus bersama chat, termasuk ketika periode retensi percakapan kustom organisasi Anda menghapus chat tersebut.

Menghapus tugas terjadwal juga menghapus sesi yang dimulai oleh eksekusinya. Lihat [Batasan untuk tugas terjadwal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#limits-for-scheduled-tasks).

Ketika pengguna menghapus proyek dalam [pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#the-new-projects-experience), sesi dari percakapan proyek dan thread-nya ikut dihapus bersama proyek tersebut.

Menghapus proyek semacam itu melalui Compliance API juga menghapus sesi jarak jauhnya. Lihat [Menghapus proyek atau file dalam pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience).

Transkrip sesi Claude Tag juga tidak memiliki periode retensi default. Transkrip tersebut dihapus dalam kasus-kasus berikut:

* Channel dihapus dari Claude Tag, kecuali [apa yang tersisa setelah penghapusan channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/remove-a-channel#after-removal).
* Channel dihapus di Slack.
* Workspace Slack atau Enterprise Grid diputuskan koneksinya.
* Aplikasi Slack di-uninstall dari workspace.

Menghapus instalasi tingkat organisasi dari Enterprise Grid tidak menghapusnya. Ekspor transkrip Claude Tag apa pun yang harus Anda simpan sebelum Anda menghapus channel atau memutuskan koneksi workspace.

Endpoint sesi jarak jauh tidak lagi mengembalikan sesi setelah sesi tersebut dihapus, dan transkripnya tidak dapat dipulihkan melalui Compliance API. Untuk mempelajari bagaimana retensi sesi berdampingan dengan pengaturan retensi Anthropic lainnya, lihat [API dan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention).

## Batasan untuk tugas terjadwal

Daftar sesi jarak jauh mengembalikan eksekusi tugas terjadwal Cowork di cloud, termasuk tugas yang dibuat pengguna dalam pengalaman Claude terpadu. Batasan berikut berlaku:

* **Tugas Claude Code:** Daftar tidak mengembalikan sebagian besar eksekusi [tugas terjadwal cloud Claude Code](https://code.claude.com/docs/id/routines). Daftar dapat mengembalikan eksekusi yang termasuk dalam proyek di pengalaman Projects baru. Lihat [Mencantumkan sesi proyek](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#list-a-projects-sessions). Pengguna membuat tugas terjadwal cloud Claude Code, misalnya, dengan menambahkan repositori, pemicu peristiwa GitHub, atau pemicu API di formulir tugas terjadwal.
* **Mengelola tugas:** Tidak ada endpoint Compliance API yang mencantumkan, mengambil, atau menghapus tugas terjadwal.
* **Perubahan pada tugas:** [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) tidak mencatat saat pengguna membuat, mengedit, atau menghapus tugas.
* **Tugas yang dihapus:** Ketika pengguna menghapus tugas, sesi yang dimulai oleh eksekusinya dihapus dan tidak dapat dipulihkan melalui Compliance API. Activity Feed tidak mencatat penghapusan tersebut.

Pengguna dapat menghapus tugas kapan saja, jadi ekspor secara berkala transkrip yang harus Anda simpan.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Mengambil dan menghapus chat, file, dan proyek" href="https://platform.claude.com/docs/id/manage-claude/compliance-content-data">
    Akses konten chat claude.ai, lampiran file, dan proyek dengan Compliance Access Key yang sama.
  </Card>

  <Card title="FAQ Compliance API" href="https://platform.claude.com/docs/id/manage-claude/compliance-faq#data-coverage-and-retention">
    Ringkasan per bidang tentang apa saja yang tercakup dalam transkrip sesi, serta pertanyaan umum lainnya.
  </Card>

  <Card title="Menangani error Compliance API" href="https://platform.claude.com/docs/id/manage-claude/compliance-errors">
    Payload error secara verbatim dan perbaikan untuk masing-masingnya.
  </Card>

  <Card title="Referensi API" href="https://platform.claude.com/docs/id/api/compliance/apps">
    Path endpoint, parameter, dan skema respons untuk Compliance API.
  </Card>
</CardGroup>
