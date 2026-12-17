---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/compliance-api
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 9a3b493111a7e73887b0624c906f795179ed1b7ed1833898043aa0d381aae011
---

---
title: Compliance API
url: https://platform.claude.com/docs/id/manage-claude/compliance-api
description: Akses terprogram ke aktivitas Claude, chat, file, proyek, sesi di aplikasi Claude, dan pengguna di organisasi Anda untuk kepatuhan, audit, dan tata kelola.
---

Compliance API memberi pelanggan Claude Enterprise dan Claude Console akses terprogram ke Activity Feed organisasi mereka. Untuk organisasi Claude Enterprise, API ini juga mencakup direktori pengguna, peran, dan grup di seluruh organisasi tertaut; pengaturan efektif yang berlaku untuk setiap organisasi; chat, file, dan proyek yang mendasarinya di organisasi claude.ai; serta sesi di Cowork, Claude Code, Claude Science, Claude for Microsoft 365, add-in Claude untuk Google Docs, Google Sheets, dan Google Slides, Claude in Chrome, Claude Tag, serta pengalaman Projects baru. Tim keamanan, hukum, dan kepatuhan menggunakannya untuk mengaudit aktivitas, mengambil atau menghapus konten, dan mengalirkan peristiwa ke alat hilir.

<Note>
  Dua jenis kunci membuka akses ke Compliance API. **Compliance Access Key** (dibuat di claude.ai) menjangkau setiap endpoint kecuali sebagian API Safety Cases, dan **kunci Admin API** (dibuat di Claude Console) menjangkau Activity Feed. Kunci Admin API yang Anda buat saat [API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access) tersedia untuk organisasi Anda juga menjangkau API tersebut. Lihat [Kunci mana yang Anda butuhkan?](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#which-key-do-you-need) untuk perbandingan lengkap jenis kunci.
</Note>

Panggilan berikut mengembalikan peristiwa aktivitas terbaru di organisasi Anda. Kunci apa pun dengan scope `read:compliance_activities` dapat melakukannya. Untuk membuat kunci dan memberinya scope tersebut, lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access).

```bash cURL
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/activities?limit=1" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

Respons yang berhasil mengembalikan objek JSON yang berisi `data` (array berisi record `Activity`), `has_more`, `first_id`, dan `last_id`:

```json Response
{
  "data": [
    {
      "id": "activity_01DeFgHjKmNpQrStUvWxYzAb",
      "created_at": "2026-04-10T08:09:10Z",
      "organization_id": "org_01Wv6QeBcDfGhJkLmNpQrSt8",
      "organization_uuid": "abcdef01-2345-6789-abcd-ef0123456789",
      "actor": {
        "type": "user_actor",
        "email_address": "user@example.com",
        "user_id": "user_01TuVwXyZaBcDeFgH2JkLmN4",
        "ip_address": "192.0.2.34",
        "user_agent": "Mozilla/5.0..."
      },
      "type": "claude_chat_created",
      "claude_chat_id": "claude_chat_01CdEfGhJkMnPqRsTuVwXyZa",
      "claude_project_id": "claude_proj_01KGp4eZNug9ri4kE35RSppq"
    }
  ],
  "has_more": true,
  "first_id": "activity_01DeFgHjKmNpQrStUvWxYzAb",
  "last_id": "activity_01DeFgHjKmNpQrStUvWxYzAb"
}
```

***

## Cara kerja Compliance API

Setiap endpoint berada di bawah `/v1/compliance/*` dan menerima header `anthropic-version` ([Versi API](https://platform.claude.com/docs/id/api/versioning)) pada setiap permintaan. Cara Anda mengirim permintaan bergantung pada organisasi Anda:

* **Organisasi dengan Compliance Access Key atau kunci Admin API:** Kirim permintaan ke `https://api.anthropic.com` dan teruskan kunci tersebut di header `x-api-key`. Untuk menyediakan kunci, lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access).
* **Organisasi Claude Models on Google Cloud (Anthropic managed):** Anda tidak membuat kunci-kunci ini. Untuk membaca Activity Feed atau memanggil [API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api?cloud=gcp#get-access), gunakan kredensial platform tersebut dan base URL-nya tanpa workspace. Lihat [Melakukan permintaan di Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests).
* **Organisasi Claude Platform on AWS:** Anda tidak membuat kunci-kunci ini. Untuk membaca Activity Feed atau memanggil [API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api?cloud=aws#get-access), gunakan base URL dan kredensial platform tersebut. Lihat [Membuat permintaan di Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#making-requests).

Jenis dan scope sebuah kunci menentukan apa yang dapat dijangkaunya:

* Activity Feed (`GET /v1/compliance/activities`) tersedia untuk kunci apa pun yang memiliki scope `read:compliance_activities`. Untuk filter, paginasi, dan objek `Activity` lengkap, lihat [Mengkueri Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed).
* Endpoint lainnya memerlukan Compliance Access Key yang memiliki scope yang relevan. Pengecualiannya adalah [API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access). Kunci Admin API Console yang Anda buat saat API tersebut tersedia untuk organisasi Anda juga menjangkaunya.

Tenant Claude Enterprise memiliki satu “parent organization” (organisasi induk), yaitu kontainer tingkat teratas yang memusatkan identitas, dengan organisasi tertaut dari dua jenis: organisasi claude.ai, tempat pengguna melakukan chat dan menyimpan konten, dan organisasi Claude Console, tempat pengguna mengelola beban kerja Claude API. Untuk kunci yang mencakup organisasi induk, endpoint direktori (organisasi, pengguna, peran, dan grup) mengembalikan data dari setiap organisasi tertaut dari kedua jenis tersebut. Endpoint konten (chat, file, proyek, lampiran proyek, dan sesi) hanya melayani data Claude Enterprise:

| Endpoint konten | Yang dikembalikan |
| ----- | ----- |
| Endpoint chat, file, dan proyek | Chat, file, dan proyek claude.ai. |
| Endpoint sesi lokal | Transkrip sesi di mesin pengguna (sesi lokal), yang direkam saat pengguna masuk dengan akun Claude Enterprise mereka: sesi di Cowork, Claude Code, Claude Science, Claude for Microsoft 365, add-in Claude untuk Google Docs, Google Sheets, dan Google Slides, serta Claude in Chrome. |
| Endpoint sesi jarak jauh | Transkrip sesi jarak jauh: sesi Cowork yang dimulai di claude.ai versi web atau seluler, dan sesi Claude Tag yang dimulai di Slack. Sesi jarak jauh berjalan di cloud dalam lingkungan yang dikelola Anthropic. Sesi Claude Tag juga dapat berjalan di pool runner yang di-host sendiri. Sesi dalam [pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#the-new-projects-experience) juga merupakan sesi jarak jauh, di mana pun sesi tersebut berjalan. |

Organisasi Claude Console mandiri (yang tidak memiliki organisasi induk) bukan bagian dari tenant Claude Enterprise; organisasi tersebut menggunakan kunci Admin API.

Semua endpoint `/v1/compliance/*` berbagi “rate limit” (batas laju) sebesar 600 permintaan per menit untuk setiap organisasi induk (untuk organisasi Claude Console mandiri, untuk setiap organisasi). Endpoint sesi lokal hanya dihitung terhadap batas bersama tersebut, sedangkan endpoint sesi jarak jauh memiliki anggaran permintaan kedua di atasnya. Lihat [429 Too Many Requests](https://platform.claude.com/docs/id/manage-claude/compliance-errors#429-too-many-requests) untuk header respons dan ketentuan percobaan ulang.

***

## Pembuatan versi

Anda harus mengirim header `anthropic-version` pada setiap permintaan. Atur header tersebut ke versi yang tersedia, misalnya, `2026-10-21`; lihat [Versi API](https://platform.claude.com/docs/id/api/versioning) untuk daftarnya.

Jika nilai `anthropic-version` kosong atau bukan versi yang tersedia, setiap endpoint mengembalikan [400 `invalid_request_error`](https://platform.claude.com/docs/id/manage-claude/compliance-errors#missing-or-invalid-version-header). Jika permintaan tidak menyertakan header tersebut, beberapa endpoint mengembalikan 400 `invalid_request_error`, dan endpoint lainnya memprosesnya sebagai versi `2023-06-01`. Selalu kirim header tersebut agar kode yang sama berfungsi di setiap endpoint.

***

## Compliance API versus fitur terkait

Beberapa fitur yang berdekatan tumpang tindih dengan Compliance API; berikut cara memilihnya.

### Ekspor log audit

Ekspor log audit adalah fitur terpisah di halaman [Data dan privasi](https://claude.ai/admin-settings/data-privacy-controls) di bawah **Pengaturan organisasi** di claude.ai. Fitur ini memungkinkan pemilik dan pemilik utama mengunduh CSV berisi peristiwa organisasi. Fitur ini jauh lebih sempit daripada Compliance API: jendela lihat-balik yang dibatasi, hanya unduhan CSV, dan tanpa akses ke konten chat, file, atau proyek. Standarkan pada Compliance API untuk penggunaan terprogram yang berkelanjutan.

### API Analitik

Anthropic menyediakan dua API analitik: Claude Enterprise Analytics API dan [Claude Code Analytics API](https://platform.claude.com/docs/id/manage-claude/claude-code-analytics-api). Keduanya mengembalikan angka penggunaan dan biaya teragregasi untuk tim IT, FinOps, dan platform, sedangkan Compliance API mengembalikan record per peristiwa untuk tim keamanan, hukum, dan kepatuhan. Kedua keluarga API ini menjawab pertanyaan yang berbeda, menggunakan kunci yang berbeda, dan disediakan secara terpisah.

### Logging OpenTelemetry

[Logging OpenTelemetry Cowork](https://support.claude.com/en/articles/14477985-monitor-claude-cowork-activity-with-opentelemetry) dan [pemantauan Claude Code](https://code.claude.com/docs/id/monitoring-usage) mengalirkan telemetri per peristiwa, termasuk metadata token, biaya, dan host, ke kolektor yang Anda jalankan saat aktivitas terjadi, sedangkan Compliance API mengembalikan transkrip per sesi yang disimpan dari Anthropic berdasarkan permintaan dan bekerja dengan Compliance Access Key Anda yang sudah ada. Logging OpenTelemetry juga dapat merekam prompt dan respons, tetapi Anthropic merekomendasikan Compliance API untuk mengambil konten sesi Cowork dan Claude Code. Untuk tabel yang membandingkan sesi lokal, sesi jarak jauh, dan logging OpenTelemetry, lihat pengantar [Mengambil transkrip sesi](https://platform.claude.com/docs/id/manage-claude/compliance-sessions).

### Inference hooks

[Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks) bekerja secara inline: server keamanan AI organisasi Anda menerima setiap prompt yang diatur sebelum inferensi dan dapat menolaknya secara real time, sedangkan Compliance API mengambil record setelah kejadian dan mengembalikan data yang lebih kaya, seperti pengaturan organisasi dan file non-teks lengkap.

***

## Di bagian ini

<CardGroup>
  <Card href="https://platform.claude.com/docs/id/manage-claude/compliance-api-access" title="Menyiapkan Compliance API">
    Aktifkan Compliance API untuk organisasi Anda, lalu buat Compliance Access Key (dengan izin berbasis scope) atau kunci Admin API, dan pelajari mana yang harus digunakan.
  </Card>

  <Card href="https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed" title="Mengkueri Activity Feed">
    Ambil, filter, dan lakukan paginasi pada Activity Feed bersama. Didukung oleh kedua jenis kunci.
  </Card>

  <Card href="https://platform.claude.com/docs/id/manage-claude/compliance-content-data" title="Mengambil dan menghapus chat, file, dan proyek">
    Baca konten chat, file, dan lampiran proyek; hapus chat, file, dan proyek sesuai permintaan. Memerlukan Compliance Access Key.
  </Card>

  <Card href="https://platform.claude.com/docs/id/manage-claude/compliance-sessions" title="Mengambil transkrip sesi">
    Tampilkan daftar sesi yang dijalankan pengguna Anda di aplikasi dan agen Claude, seperti Cowork dan Claude Code, lalu ambil transkripnya. Memerlukan Compliance Access Key.
  </Card>

  <Card href="https://platform.claude.com/docs/id/manage-claude/compliance-org-data" title="Mendaftarkan organisasi, pengguna, peran, grup, dan pengaturan">
    Enumerasikan organisasi tertaut, anggota, peran, dan grup direktori, serta baca pengaturan efektif setiap organisasi.
  </Card>

  <Card href="https://platform.claude.com/docs/id/manage-claude/compliance-integration-patterns" title="Merancang integrasi kepatuhan Anda">
    Pilih pola konsumsi feed, rencanakan korelasi SIEM, dan tentukan pendekatan retensi Anda.
  </Card>

  <Card href="https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview" title="Security posture di Compliance API">
    Masukkan perubahan dari halaman Security posture ke SIEM dan alat keamanan Anda lainnya.
  </Card>

  <Card href="https://platform.claude.com/docs/id/manage-claude/compliance-errors" title="Menangani error Compliance API">
    Respons 400, 401, 403, 404, 409, 429, dan 5xx yang umum dari Compliance API, beserta penyebab dan perbaikan untuk masing-masing.
  </Card>

  <Card href="https://platform.claude.com/docs/id/api/compliance" title="Referensi API">
    Path endpoint, parameter, dan skema respons untuk setiap panggilan Compliance API.
  </Card>

  <Card href="https://platform.claude.com/docs/id/manage-claude/compliance-faq" title="FAQ Compliance API">
    Jawaban atas pertanyaan umum tentang kunci, scope, ketersediaan, dan integrasi.
  </Card>
</CardGroup>
