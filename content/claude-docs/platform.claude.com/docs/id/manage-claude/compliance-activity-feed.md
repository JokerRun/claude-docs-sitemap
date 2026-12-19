---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed
fetched_at: 2026-12-19T02:10:55.234426Z
sha256: e5bac022714b57e2b1e1873684cebc8d069ab6c0bb840b9fb26888e4324bebb7
---

---
title: Mengkueri Activity Feed
url: https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed
description: Ambil, filter, dan paginasi Activity Feed Compliance API organisasi Anda.
---

<Note>
  Untuk mengaktifkan Compliance API, lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access).
</Note>

<Check>
  **Scope yang diperlukan:** `read:compliance_activities` pada Compliance Access Key atau kunci Admin API.

  Baik Compliance Access Key (`sk-ant-api01-...`) yang membawa scope ini maupun kunci Admin API (`sk-ant-admin01-...`) dapat memanggil Activity Feed. Lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access) untuk kondisi di mana setiap jenis kunci membawa scope tersebut.
</Check>

Activity Feed mencatat aktivitas autentikasi, obrolan, file, proyek, administratif, dan platform di seluruh organisasi Anda dan mengembalikannya dalam urutan kronologis terbalik.

* **Ketersediaan:** Aktivitas dapat dikueri dalam 1 menit setelah terjadi, dengan dua pengecualian. Beberapa aktivitas `ccr_session_deleted` memerlukan waktu lebih lama; lihat [Memahami objek Activity](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed#understand-the-activity-object). Aktivitas Security posture juga dapat memerlukan waktu lebih lama; lihat [Kirim peristiwa Security posture ke SIEM Anda](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/send-events#run-it-on-a-schedule).
* **Retensi:** Aktivitas disimpan selama 6 tahun.
* **Tanpa backfill:** Pencatatan dimulai saat Compliance API pertama kali diaktifkan untuk organisasi Anda. Aktivitas sebelumnya tidak dicatat secara retroaktif.
* **Access Transparency:** Jika organisasi Anda terdaftar dalam [Access Transparency](https://platform.claude.com/docs/id/manage-claude/access-transparency), peristiwa tersebut dicatat bahkan saat Compliance API nonaktif, sehingga feed dapat menyertakan beberapa peristiwa dari sebelum Compliance API pertama kali diaktifkan.

```bash cURL
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/activities?limit=1" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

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

Pada [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed) dan [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), gunakan URL dasar dan kredensial platform alih-alih kunci. Lihat [Cara kerja Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api#how-the-compliance-api-works).

## Memfilter aktivitas

Filter berdasarkan organisasi, aktor, jenis aktivitas, atau jendela waktu `created_at` menggunakan sub-parameter bertitik `created_at.gte`, `.gt`, `.lte`, dan `.lt`. Lihat [referensi API](https://platform.claude.com/docs/id/api/compliance/activities/list) untuk tipe dan nilai yang diterima setiap parameter.

Parameter yang dapat diulang menggunakan sintaks kueri kurung-array: berikan `activity_types[]=...`, `actor_ids[]=...`, atau `organization_ids[]=...` satu kali untuk setiap nilai. Permintaan yang memfilter berdasarkan `organization_ids[]` tidak mengembalikan [aktivitas yang dimiliki oleh akun](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed#activities-that-belong-to-an-account). Untuk membaca aktivitas masuk dan keluar suatu organisasi, gunakan kunci yang dibatasi untuk organisasi tersebut; lihat [Aktivitas yang disalin ke setiap organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed#activities-copied-to-each-organization).

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/activities" \
  --data-urlencode "activity_types[]=claude_file_uploaded" \
  --data-urlencode "activity_types[]=claude_chat_created" \
  --data-urlencode "created_at.gte=2026-04-01T00:00:00Z" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

Activity Feed menghasilkan ratusan jenis aktivitas yang berbeda. Lihat [Mengkueri aktivitas kepatuhan](https://platform.claude.com/docs/id/api/compliance/activities/list) di referensi API untuk daftar lengkap nilai yang diterima `activity_types[]`.

## Memaginasi hasil

Aktivitas dikembalikan dari yang terbaru terlebih dahulu, dengan nilai `created_at` yang sama diurutkan berdasarkan ID aktivitas, dan dibatasi hingga `limit` hasil dalam setiap respons (default 100, maksimum 5.000). Lihat [referensi API](https://platform.claude.com/docs/id/api/compliance/activities/list) untuk skema respons lengkap.

Compliance API menggunakan dua skema “pagination” (paginasi) tergantung pada keluarga endpoint:

| Keluarga endpoint | Urutan pengurutan | Skema | Parameter |
| ----- | ----- | ----- | ----- |
| Aktivitas | Terbaru terlebih dahulu | Kursor | `after_id`, `before_id` (dikembalikan sebagai `first_id`, `last_id`) |
| Chat dan pesan chat | Terlama terlebih dahulu | Kursor | `after_id`, `before_id` (dikembalikan sebagai `first_id`, `last_id`) |
| Organisasi, proyek, lampiran proyek, pengguna, peran, izin peran, grup, anggota grup | Spesifik per endpoint | Token halaman | `page` (dikembalikan sebagai `next_page`) |
| Sesi lokal dan jarak jauh serta pesan sesi | Sesi terbaru terlebih dahulu; pesan terlama terlebih dahulu secara default | Token halaman | `page` (dikembalikan sebagai `next_page`) |

File tidak dipaginasi: file diambil satu per satu berdasarkan ID.

Cursor paginasi dan token halaman adalah string buram (opaque): kirimkan kembali tanpa diubah. Format internalnya tidak stabil, dan mem-parsing-nya akan rusak tanpa pemberitahuan. Hanya salah satu dari `after_id` atau `before_id` yang boleh diatur dalam setiap permintaan, dan kedua skema mengembalikan `has_more` sehingga Anda tahu kapan harus berhenti. Endpoint sesi (lokal dan jarak jauh) adalah pengecualian: endpoint tersebut mengembalikan `next_page` tanpa `has_more`, jadi berhentilah ketika `next_page` bernilai `null`.

Untuk menelusuri halaman aktivitas:

* Berikan `last_id` dari respons sebagai `after_id` untuk maju ke halaman berikutnya dalam urutan hasil. Karena aktivitas diurutkan dari yang terbaru terlebih dahulu, halaman berikutnya berisi entri yang lebih lama.
* Berikan `first_id` sebagai `before_id` untuk kembali ke halaman sebelumnya.
* Berhenti ketika `has_more` bernilai `false`. Sebuah halaman dapat berisi aktivitas yang lebih sedikit dari `limit` meskipun `has_more` bernilai `true`.

Parameter kursor menentukan arah halaman; urutan pengurutan endpoint menentukan arah waktu. Parameter `after_id` yang sama menjangkau aktivitas yang lebih lama di sini. Chat diurutkan dari yang terlama terlebih dahulu; lihat [Mengambil dan menghapus chat, file, dan proyek](https://platform.claude.com/docs/id/manage-claude/compliance-content-data) untuk semantik kursor di sana.

<Note>
  **Cursor aman digunakan kembali saat percobaan ulang.** Cursor atau token halaman dari halaman yang berhasil dikembalikan tetap valid; permintaan yang gagal (5xx, timeout, kesalahan jaringan) tidak memajukan posisi Anda. Coba ulang permintaan yang sama dengan kursor yang sama. Hanya berpindah ke kursor berikutnya setelah Anda menyimpan halaman yang dilewatinya.

  Token halaman pada endpoint sesi lokal adalah pengecualian untuk jeda yang lebih lama. Pada [endpoint pesan sesi lokal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-a-local-session-transcript), token `page` dari suatu penelusuran kedaluwarsa 24 jam setelah halaman pertamanya (satu penelusuran adalah satu kali melewati semua halaman), jadi selesaikan atau lanjutkan dalam jendela waktu tersebut, atau mulai ulang tanpa parameter `page`. Pada [daftar sesi lokal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions), token `page` yang lebih lama masih diterima tetapi dievaluasi ulang terhadap batas retensi saat ini dan dapat melewatkan sesi, jadi selesaikan penelusuran daftar dalam 24 jam juga.
</Note>

```bash cURL
# Ambil halaman pertama (aktivitas terbaru lebih dulu).
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/activities?limit=2" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"

# LAST_ID adalah last_id dari respons pertama. Kirimkan kembali tanpa diubah untuk mengambil halaman berikutnya (lebih lama).
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/activities" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21" \
  --data-urlencode "limit=2" \
  --data-urlencode "after_id=$LAST_ID"
```

Loop **backfill** produksi menelusuri aktivitas yang lebih lama dengan menggerakkan iterasi berdasarkan `has_more` dan `last_id`:

1. Mulai dari kursor yang Anda simpan (atau hilangkan `after_id` untuk memulai dari awal).
2. Telusuri halaman dengan `after_id=<last_id>` hingga `has_more` bernilai `false`.
3. Simpan `last_id` terakhir secara permanen hanya setelah Anda menyimpan setiap halaman yang dicakupnya.

```text
cursor = stored_cursor
loop:
  if cursor is not null:
    page = GET /v1/compliance/activities?after_id={cursor}&limit=100
  else:
    page = GET /v1/compliance/activities?limit=100
  store(page.data)
  if page.last_id is not null:
    cursor = page.last_id
  if not page.has_more: break
persist(cursor)
```

## Memahami objek Activity

Setiap entri dalam `data` adalah Activity dengan bentuk tingkat atas berikut:

| Field | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `id` | string | Pengidentifikasi unik untuk aktivitas. |
| `created_at` | string RFC 3339 | Waktu aktivitas terjadi. |
| `organization_id` | string atau null | Organisasi tempat aktivitas terjadi, atau `null` untuk peristiwa yang tidak terkait dengan organisasi, seperti [aktivitas yang dimiliki oleh akun](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed#activities-that-belong-to-an-account). Pada [salinan aktivitas](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed#activities-copied-to-each-organization), organisasi tujuan aktivitas tersebut disalin. |
| `organization_uuid` | string atau null | Cakupan yang sama dengan `organization_id`, dinyatakan sebagai UUID. |
| `actor` | union Actor | Siapa atau apa yang melakukan aktivitas. Lihat tabel aktor berikut. |
| `type` | string | Jenis aktivitas, misalnya `claude_chat_created`. |
| *field tambahan* | bervariasi | Field spesifik per jenis, misalnya `claude_chat_id` pada peristiwa chat atau `claude_file_id` pada peristiwa file. Lihat [Mengkueri aktivitas kepatuhan](https://platform.claude.com/docs/id/api/compliance/activities/list) di referensi API untuk daftar field per jenis. |

Field `actor` adalah “discriminated union” (union terdiskriminasi). Diskriminator `type` memberi tahu Anda field lain mana yang ada:

| `actor.type` | Kapan muncul | Field utama |
| ----- | ----- | ----- |
| `user_actor` | Pengguna claude.ai atau Claude Console yang sudah masuk melakukan tindakan tersebut. Proses yang dijalankan Anthropic atas nama pengguna juga dapat muncul sebagai tipe ini; lihat paragraf setelah tabel ini. | `email_address`, `user_id`, `ip_address`, `user_agent` |
| `api_actor` | Sebuah permintaan memanggil Claude API atau Compliance API dengan kunci API yang diterbitkan pelanggan. Panggilan Compliance API menghasilkan jenis aktor ini baik untuk Compliance Access Key maupun kunci Admin API. | `api_key_id`, `ip_address`, `user_agent` |
| `admin_api_key_actor` | Admin organisasi menggunakan kunci Admin API untuk mengelola pengguna, undangan, workspace, atau kunci API. | `admin_api_key_id`, `ip_address`, `user_agent` |
| `unauthenticated_user_actor` | Suatu tindakan terjadi sebelum proses masuk selesai, misalnya `sso_login_initiated`. | `unauthenticated_email_address`, `ip_address`, `user_agent` |
| `anthropic_actor` | Anthropic bertindak terhadap organisasi, misalnya melalui perkakas internal. | `email_address` (selalu `null`; ada demi konsistensi bentuk dengan `user_actor`, karena operator Anthropic tidak direpresentasikan dengan email individu) |
| `system_actor` | Pemrosesan latar belakang otomatis yang dilakukan oleh sistem Anthropic, bertindak tanpa kredensial pengguna atau pelanggan. | `service` (nullable; nama proses otomatis yang melakukan tindakan, jika diketahui) |
| `scim_directory_sync_actor` | Penyedia identitas (seperti Okta, Microsoft Entra ID, atau JumpCloud) mendorong perubahan melalui sinkronisasi direktori SCIM. | `workos_event_id`, `directory_id`, `idp_connection_type` (nullable; misalnya `OktaSCIMV2`, `AzureSCIMV2`) |

Aktivitas `user_actor` tidak selalu berarti pengguna yang melakukan tindakan tersebut. Proses yang dijalankan Anthropic atas nama pengguna dapat muncul sebagai `user_actor` untuk pengguna tersebut alih-alih sebagai `system_actor`.

Pada aktivitas memori `platform_memory_store_created`, `platform_memory_created`, `platform_memory_updated`, dan `platform_memory_deleted`, `ip_address` bernilai `0.0.0.0` berarti tidak ada alamat klien yang dicatat. Nilai tersebut tidak menunjukkan apakah pengguna atau Anthropic yang bertindak.

Aktivitas `claude_*_viewed` berarti aplikasi Claude memuat konten, bukan berarti seseorang melihatnya. Jenis seperti `claude_chat_viewed`, `claude_file_viewed`, dan `claude_project_viewed` dicatat setiap kali aplikasi Claude memuat chat, file, atau proyek dari server Anthropic. Pemuatan berulang tidak dideduplikasi. Aplikasi web, desktop, dan seluler memuat konten pada saat yang berbeda, terkadang di latar belakang, dan dapat menampilkan salinan cache tanpa memuatnya. Akibatnya, jumlah aktivitas ini bervariasi menurut platform, dan tidak sesuai dengan jumlah pesan yang dikirim atau layar yang dilihat.

Tidak adanya aktivitas `*_deleted` tidak berarti konten tersebut masih ada. Ketika kebijakan retensi organisasi Anda menghapus chat, proyek, atau artifact yang dipublikasikan, Activity Feed tidak mencatat aktivitas `claude_chat_deleted`, `claude_project_deleted`, atau `claude_published_artifact_deleted`. Perubahan kebijakan oleh admin dicatat sebagai pembaruan `data_retention_periods` dalam `claude_organization_settings_updated`.

Aktivitas `ccr_session_deleted` mencatat penghapusan sesi di cloud. Aktivitas ini dapat memerlukan waktu berjam-jam atau berhari-hari untuk muncul setelah Compliance API atau kebijakan retensi Anda menghapus chat sesi tersebut. `created_at`-nya adalah waktu penghapusan, jadi untuk mengumpulkannya, kueri kembali jendela waktu sebelumnya dan lakukan deduplikasi berdasarkan `id`. Sesi yang dihapus karena pengguna menghapus tugas terjadwal tidak mendapatkan aktivitas tersebut; lihat [Batasan untuk tugas terjadwal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#limits-for-scheduled-tasks).

Aktivitas seperti `claude_organization_settings_updated` mencatat perubahan yang disimpan seseorang pada suatu pengaturan. Ketika Anthropic mengubah nilai default suatu pengaturan, Activity Feed tidak mencatat aktivitas apa pun. Untuk nilai pengaturan saat ini, panggil [Mendapatkan pengaturan organisasi efektif](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#get-effective-organization-settings).

Aktivitas tentang file, dokumen proyek, atau artifact tidak menyertakan nama atau judulnya. Mulai 24 September 2026, field `filename` dan `title` pada aktivitas ini selalu bernilai `null`, string kosong, atau dihilangkan, termasuk pada aktivitas yang dicatat sebelum tanggal tersebut. Untuk mencari nama atau judul, berikan ID `claude_file_*`, `claude_proj_doc_*`, atau `claude_artifact_version_*` dari aktivitas ke endpoint metadata yang sesuai di [Mengambil file dan artifact](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#retrieve-files-and-artifacts), menggunakan Compliance Access Key dengan scope `read:compliance_user_data`. Anda tidak dapat mencari nama atau judul setelah file, dokumen, atau artifact dihapus, atau ketika aktivitas tidak memiliki ID tersebut.

<Note>
  **Bangun handler yang kompatibel ke depan.** Teruskan nilai `type` dan `actor.type` yang tidak dikenali, dan abaikan field yang tidak diharapkan handler Anda, sehingga integrasi Anda tetap berfungsi ketika jenis aktivitas baru dirilis.
</Note>

## Aktivitas yang disalin ke setiap organisasi

Aktivitas masuk, keluar, dan beberapa perubahan pengaturan dicatat satu kali untuk [organisasi induk](https://platform.claude.com/docs/id/manage-claude/compliance-api#how-the-compliance-api-works) Anda. Feed juga mencatat salinan untuk setiap organisasi tertaut yang terkait dengan aktivitas tersebut. [Kunci yang dibatasi untuk satu organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api) membaca salinan milik organisasinya.

Feed hanya menyalin jenis aktivitas berikut:

| Aktivitas | Jenis | Organisasi tertaut yang mendapatkan salinan |
| ----- | ----- | ----- |
| Masuk atau keluar | `sso_login_succeeded`, `magic_link_login_succeeded`, `social_login_succeeded`, `user_logged_out` | Organisasi-organisasi milik anggota |
| Proses masuk yang gagal | `sso_login_failed`, `magic_link_login_failed` | Organisasi-organisasi milik anggota dengan alamat email tersebut |
| Perubahan pengaturan keamanan | `org_sso_toggled`, `org_domain_sso_enforcement_updated`, `org_connector_domain_guard_updated`, `org_compliance_api_settings_updated` | Setiap organisasi tempat pengaturan tersebut berlaku |

Jika suatu pengaturan diubah dari halaman pengaturan suatu organisasi, organisasi tersebut memiliki aktivitas aslinya alih-alih salinan.

Kunci yang Anda gunakan menentukan apakah permintaan mengembalikan salinan:

* **Kunci untuk satu organisasi:** Permintaan mengembalikan salinan milik organisasi tersebut.
* **Kunci untuk organisasi induk:** Permintaan tidak pernah mengembalikan salinan, bahkan ketika memfilter berdasarkan `organization_ids[]`. Untuk membaca aktivitas aslinya, hilangkan filter tersebut.

Salinan memiliki `id` sendiri, dan `organization_id`-nya adalah organisasi tujuan salinan tersebut.

Feed tidak melakukan backfill salinan. Aktivitas dari sebelum Desember 2026 tidak memiliki salinan.

## Aktivitas yang dimiliki oleh akun

Beberapa aktivitas dimiliki oleh akun anggota alih-alih oleh satu organisasi, sehingga `organization_id`-nya bernilai `null`. Activity Feed mencatatnya hanya untuk anggota yang alamat emailnya berada pada domain yang telah diverifikasi oleh [organisasi induk](https://platform.claude.com/docs/id/manage-claude/compliance-api#how-the-compliance-api-works) Anda. Aktivitas tersebut adalah:

* Proses masuk melalui tautan email atau login sosial: `magic_link_login_succeeded`, `social_login_succeeded`
* Proses keluar: `user_logged_out`
* Penghapusan akun: `account_deleted`
* Perangkat tepercaya: `trusted_device_enrolled`, `trusted_device_credential_rotated`, `trusted_device_revoked`
* “Step-up verification” (verifikasi step-up): `step_up_authentication_succeeded`, `step_up_authentication_failed`, `step_up_credential_enrolled`
* Perubahan pada pengaturan pribadi: `claude_user_settings_updated`

Beberapa aktivitas `claude_user_settings_updated` memiliki `organization_id`. Aktivitas tersebut dimiliki oleh organisasi itu, dan bagian ini tidak berlaku untuk aktivitas tersebut. Aktivitas masuk SSO (`sso_login_*`) tidak termasuk dalam daftar ini.

Hingga sekitar pukul 17:00 UTC pada 13 November 2026, feed juga dapat mencatat aktivitas ini untuk anggota pada domain lain. Aktivitas tersebut tetap berada di feed.

Hanya [kunci untuk organisasi induk](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api) yang mengembalikan aktivitas ini. Organisasi tanpa organisasi induk tidak menerimanya. Kunci untuk satu organisasi tertaut justru mengembalikan [salinan aktivitas masuk dan keluar](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed#activities-copied-to-each-organization).

Untuk mencatat aktivitas ini bagi anggota pada domain lain, verifikasi domain tersebut.

Feed mengembalikan placeholder untuk beberapa detail aktivitas ini jika aktivitas tersebut dicatat untuk anggota pada domain yang belum Anda verifikasi. `ip_address` bernilai `0.0.0.0` dan `user_agent` bernilai `UNKNOWN`. Dalam `claude_user_settings_updated`, setiap `previous_value` dan `current_value` bernilai `null`. Memverifikasi domain tersebut memulihkan sebagian besar detail ini.

<Warning>
  Jika organisasi induk Anda mewajibkan SSO, domain yang baru diverifikasi juga mewajibkannya, untuk produk yang sama. Setiap orang dengan alamat email pada domain tersebut, baik anggota maupun bukan, kemudian harus masuk dengan SSO. Dalam hal ini, siapa pun yang tidak disiapkan di penyedia identitas Anda tidak dapat masuk.
</Warning>

Untuk memverifikasi domain, ikuti langkah **Verify your domain(s)** di [Menyiapkan single sign-on (SSO)](https://support.claude.com/en/articles/13132885-set-up-single-sign-on-sso). Setiap subdomain dihitung secara terpisah: memverifikasi `example.com` tidak mencakup `eu.example.com`. Pencatatan dimulai saat Anda memverifikasi domain, dan feed tidak melakukan backfill aktivitas sebelumnya. Feed tidak mencatat aktivitas ini untuk anggota yang domainnya tidak dapat Anda verifikasi, seperti `gmail.com`.

## Aktivitas persetujuan

Feed mengembalikan aktivitas persetujuan (`user_consent_recorded`, `user_consent_revoked`) hanya ketika aktivitas tersebut memiliki `organization_id`, terlepas dari kapan aktivitas tersebut dicatat.

## Label sensitivitas Microsoft Purview (label MIP)

Activity Feed menampilkan label sensitivitas dari file yang diunggah anggota ke chat atau proyek. Lihat [Label sensitivitas Microsoft Purview (label MIP)](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#sensitivity-labels).

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Referensi API" href="https://platform.claude.com/docs/id/api/compliance/activities/list">
    Skema permintaan dan respons lengkap untuk `GET /v1/compliance/activities`, termasuk setiap nilai `activity_types[]` yang didukung.
  </Card>

  <Card title="Mengambil dan menghapus chat, file, dan proyek" href="https://platform.claude.com/docs/id/manage-claude/compliance-content-data">
    Kueri dan hapus konten yang mendasari aktivitas yang Anda temukan di feed (memerlukan Compliance Access Key).
  </Card>

  <Card title="Merancang integrasi kepatuhan Anda" href="https://platform.claude.com/docs/id/manage-claude/compliance-integration-patterns">
    Pilih pola konsumsi polling atau batch dan rencanakan korelasi SIEM.
  </Card>

  <Card title="Menangani kesalahan Compliance API" href="https://platform.claude.com/docs/id/manage-claude/compliance-errors">
    Katalog kesalahan lengkap.
  </Card>
</CardGroup>
