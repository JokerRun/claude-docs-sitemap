---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/compliance-org-data
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: bf71bf71caa4d4d94ca6ec02bb37d2743f8154aa8b707305a6d6a3ba0eab2917
---

---
title: Daftar organisasi, pengguna, peran, grup, dan pengaturan
url: https://platform.claude.com/docs/id/manage-claude/compliance-org-data
description: Enumerasi organisasi di bawah organisasi induk Anda (pengguna, peran, dan grupnya) dan baca pengaturan efektif setiap organisasi melalui Compliance API.
---

<Note>
  Untuk mengaktifkan Compliance API, lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access).
</Note>

<Check>
  **Cakupan yang diperlukan:** `read:compliance_org_data` pada Compliance Access Key. Endpoint pengguna, preferensi pengguna, dan anggota grup memerlukan `read:compliance_user_data` sebagai gantinya.

  Compliance Access Key (`sk-ant-api01-...`) yang dibuat di claude.ai, atau di [admin.claude.com](https://admin.claude.com) jika organisasi induk Anda terdaftar di Centralized Management, adalah satu-satunya jenis kunci yang diterima. Lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access) untuk menyediakannya. Panggilan yang diautentikasi dengan kunci Admin API (`sk-ant-admin01-...`) mengembalikan [403 Forbidden](https://platform.claude.com/docs/id/manage-claude/compliance-errors#403-forbidden).
</Check>

Endpoint di halaman ini mengekspos sisi direktori dari organisasi Claude Enterprise: organisasi tertautnya, pengguna di masing-masing organisasi, peran yang didefinisikan pada masing-masing, serta grup “role-based access control” (kontrol akses berbasis peran), atau RBAC, maupun grup yang disediakan melalui SCIM (System for Cross-domain Identity Management) beserta anggotanya. Gunakan endpoint ini untuk mengisi daftar pengguna eDiscovery, membangun dasbor pelaporan, dan merekonsiliasi keanggotaan grup terhadap sistem pencatatan eksternal. Compliance Access Key yang mencakup organisasi induk mengembalikan data dari setiap organisasi tertaut di bawahnya, sehingga satu kunci menjangkau seluruh pohon. [Endpoint pengaturan efektif](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#get-effective-organization-settings) melengkapi direktori: endpoint ini mengembalikan pengaturan privasi data, keamanan, dan kapabilitas yang benar-benar berlaku untuk satu organisasi.

## Daftar organisasi

Endpoint [Daftar organisasi](https://platform.claude.com/docs/id/api/compliance/organizations/list) mengembalikan setiap organisasi yang dicakup oleh kunci tersebut.

Responsnya adalah array `data` berisi catatan organisasi yang diurutkan berdasarkan `created_at` secara menaik, ditambah `has_more` dan `next_page` untuk paginasi. Ketika `has_more` bernilai `true`, teruskan kembali token `next_page` yang dikembalikan tanpa perubahan sebagai parameter query `page` pada permintaan berikutnya. Lihat [Daftar organisasi](https://platform.claude.com/docs/id/api/compliance/organizations/list) di referensi API untuk nilai default dan rentang parameter `limit` dan `page`.

```bash cURL
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/organizations" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

```json Response
{
  "data": [
    {
      "uuid": "91012d09-e48b-438e-a489-1bebfd8fa6f9",
      "name": "Acme Engineering",
      "created_at": "2025-06-01T10:00:00Z",
      "organization_type": "claude_enterprise"
    },
    {
      "uuid": "5a1b2c3d-4e5f-6789-abcd-ef0123456789",
      "name": "Acme API",
      "created_at": "2025-07-15T14:30:00Z",
      "organization_type": "claude_platform"
    }
  ],
  "has_more": false,
  "next_page": null
}
```

Field `organization_type` menunjukkan jenis organisasi: `claude_enterprise` untuk organisasi claude.ai pada paket Enterprise, `claude_team` untuk organisasi claude.ai pada paket Team, atau `claude_platform` untuk organisasi Claude Console. Nilainya `null` untuk organisasi jenis lain, seperti organisasi claude.ai pada paket lain. Anthropic dapat menambahkan nilai baru, jadi perlakukan nilai yang tidak Anda kenali sama seperti `null`.

Field `uuid` adalah pengidentifikasi kanonis untuk pencarian lanjutan. Tabel berikut memetakannya ke pengidentifikasi organisasi lain di seluruh Compliance API:

| Field | Lokasi | Hubungan dengan `uuid` |
| ----- | ----- | ----- |
| `{org_uuid}` | Parameter path pada endpoint per-organisasi di halaman ini | Nilai yang sama |
| `organization_uuid` | Catatan Activity Feed, chat, proyek, dan sesi | Nilai yang sama; gabungkan langsung pada kedua field ini |
| `organization_id` | Catatan Activity Feed, chat, dan proyek | Organisasi yang sama, dengan awalan `org_`. Tidak lagi digunakan pada catatan chat dan proyek; gunakan `organization_uuid` sebagai gantinya. |
| `organization_ids[]` | Filter pada [Query Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed), [Mengambil chat dan pesan](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#retrieve-chats-and-messages), dan [daftar sesi remote](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-remote-sessions) (daftar sesi lokal tidak memiliki filter organisasi) | Menerima `uuid` atau bentuk berawalan `org_` |
| `organization_id` | Respons [Pengaturan organisasi efektif](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#get-effective-organization-settings) | Nilai yang sama, UUID polos; respons ini **tidak** menggunakan bentuk berawalan `org_` yang dibawa `organization_id` pada catatan Activity Feed, chat, dan proyek |

Sebagian besar API Anthropic lainnya menggunakan bentuk berawalan `org_`.

Untuk melacak perubahan keanggotaan organisasi dari waktu ke waktu, daftar ulang endpoint ini secara berkala, dengan mengikuti token `next_page` melalui setiap halaman pada setiap putaran. Activity Feed juga menampilkan peristiwa keanggotaan melalui tipe aktivitas `org_deletion_requested`, `org_deleted_via_bulk`, `org_parent_join_proposal_created`, dan `org_join_proposal_decided`; lihat [Query Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed).

## Daftar pengguna organisasi

Endpoint [Daftar pengguna organisasi](https://platform.claude.com/docs/id/api/compliance/organizations/users/list) mengembalikan daftar catatan pengguna berpaginasi untuk satu organisasi.

Endpoint ini memerlukan `read:compliance_user_data`, bukan `read:compliance_org_data`. Buat Compliance Access Key dengan kedua cakupan jika Anda bermaksud menggunakannya untuk enumerasi direktori; jika tidak, panggilan akan mengembalikan [403 Forbidden](https://platform.claude.com/docs/id/manage-claude/compliance-errors#403-forbidden).

Lihat [Daftar pengguna organisasi](https://platform.claude.com/docs/id/api/compliance/organizations/users/list) di referensi API untuk nilai default dan rentang parameter query `limit` dan `page`.

Hasil diurutkan berdasarkan tanggal bergabung ke organisasi secara menaik. Berbeda dengan kursor `before_id`/`after_id` pada Activity Feed (lihat [Paginasi hasil](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed#paginate-results)), endpoint direktori melakukan paginasi dengan token `next_page`: ketika `has_more` bernilai `true`, teruskan kembali `next_page` tanpa perubahan sebagai parameter query `page` pada permintaan berikutnya.

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/organizations/91012d09-e48b-438e-a489-1bebfd8fa6f9/users" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21" \
  --data-urlencode "limit=500"
```

```json Response
{
  "data": [
    {
      "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
      "full_name": "Priya Sharma",
      "email": "priya@example.com",
      "organization_role": "admin",
      "created_at": "2025-06-01T10:00:00Z"
    }
  ],
  "has_more": true,
  "next_page": "page_8aW5kZXgicG9zaXRpb25fdG9rZW5fOTE0"
}
```

ID pengguna yang dikembalikan di sini adalah pengidentifikasi `user_...` yang sama dengan yang diterima oleh filter `actor_ids[]` pada [Mengkueri Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed). Filter `user_ids[]` pada [Mengambil chat dan pesan](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#retrieve-chats-and-messages) dan [daftar sesi jarak jauh](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-remote-sessions) menerima pengidentifikasi yang sama. [Daftar sesi lokal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions) tidak memiliki filter pengguna, jadi atribusikan sesi lokal berdasarkan `user.id` pada setiap objek sesi. Field `organization_role` memuat tingkat keanggotaan bawaan pengguna dalam organisasi yang tercantum (salah satu dari `admin`, `billing`, `claude_code_user`, `developer`, `managed`, `membership_admin`, `owner`, `primary_owner`, atau `user`), sebuah sumbu yang independen dari penetapan peran RBAC kustom apa pun yang dikembalikan oleh [Daftar peran](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#list-roles). Alur eDiscovery yang umum mencantumkan pengguna untuk satu atau beberapa organisasi, memfilternya terhadap catatan eksternal Anda sendiri, lalu memasukkan ID yang dihasilkan ke dalam kueri chat dan proyek.

Seorang pengguna hanya muncul di sini selama mereka menjadi anggota aktif organisasi. Pengguna yang dihapus langsung dikeluarkan dari daftar. Aktivitas historis mereka tetap dapat di-query melalui Activity Feed selama jendela retensi penuh, diindeks dengan ID `user_...` yang sama.

## Mencantumkan preferensi pengguna

Endpoint `GET /v1/compliance/organizations/{org_uuid}/user_preferences` mengembalikan teks yang disimpan oleh anggota saat ini dari satu organisasi sebagai **Instruksi untuk Claude** di claude.ai (`conversation_preferences`) dan sebagai **Instruksi global** di Cowork (`cowork_global_instructions`). Keduanya merupakan pengaturan tingkat akun, sehingga teks yang sama dikembalikan di bawah setiap organisasi tempat seorang anggota bergabung. Endpoint ini masih dalam tahap beta.

Endpoint ini memerlukan `read:compliance_user_data`, bukan `read:compliance_org_data`; panggilan dengan kunci yang tidak memiliki `read:compliance_user_data` mengembalikan [403 Forbidden](https://platform.claude.com/docs/id/manage-claude/compliance-errors#403-forbidden).

Secara default, respons hanya mencantumkan anggota yang telah menetapkan setidaknya salah satu dari kedua nilai tersebut. Kirimkan `include_unset=true` untuk mencantumkan setiap anggota saat ini, dengan `null` untuk setiap nilai yang tidak ditetapkan. Untuk mengembalikan anggota tertentu saja, kirimkan hingga 10 ID pengguna dalam `user_ids[]`. Hasil dipaginasi dengan `limit` (default 20, maksimum 100) dan `page`. Seperti pada [endpoint pengguna organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#list-organization-users), kirimkan kembali `next_page` tanpa perubahan sebagai `page`; kirimkan juga nilai `include_unset` dan `user_ids[]` yang sama pada setiap halaman, atau panggilan akan mengembalikan [400 Bad Request](https://platform.claude.com/docs/id/manage-claude/compliance-errors#invalid-pagination-cursor). Sebuah halaman dapat berisi hasil yang lebih sedikit dari `limit`, atau tidak ada sama sekali, namun tetap bukan halaman terakhir, jadi teruslah meminta halaman hingga `next_page` bernilai `null`.

```bash cURL
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/organizations/91012d09-e48b-438e-a489-1bebfd8fa6f9/user_preferences" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

```json Response
{
  "data": [
    {
      "user": {
        "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
        "email_address": "priya@example.com"
      },
      "conversation_preferences": "Keep answers brief and cite sources.",
      "cowork_global_instructions": null
    }
  ],
  "has_more": false,
  "next_page": null
}
```

## Daftar peran

Endpoint [Daftar Peran Kepatuhan](https://platform.claude.com/docs/id/api/compliance/organizations/roles/list) mengembalikan daftar catatan peran berpaginasi yang didefinisikan pada satu organisasi, dan [Dapatkan Peran Kepatuhan](https://platform.claude.com/docs/id/api/compliance/organizations/roles/retrieve) mengembalikan satu peran berdasarkan ID.

Kedua endpoint peran memerlukan `read:compliance_org_data`. Endpoint daftar menerima parameter `limit` dan `page` yang sama dengan [endpoint pengguna organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#list-organization-users).

```bash cURL
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/organizations/91012d09-e48b-438e-a489-1bebfd8fa6f9/roles" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

```json Response
{
  "data": [
    {
      "id": "rbac_role_01N2pQrS8tUvWxYz5AbCdEfGh",
      "name": "Compliance Reviewer",
      "description": "Read-only access to chat and project content for legal review.",
      "created_at": "2025-06-01T10:00:00Z",
      "updated_at": "2025-06-15T14:30:00Z"
    }
  ],
  "has_more": false,
  "next_page": null
}
```

Lihat skema respons [Daftar Peran Kepatuhan](https://platform.claude.com/docs/id/api/compliance/organizations/roles/list) untuk bentuk lengkap catatan peran. Untuk mendaftar izin yang saat ini diberikan kepada suatu peran, gunakan [Daftar Izin Peran Kepatuhan](https://platform.claude.com/docs/id/api/compliance/organizations/roles/permissions/list). Untuk mengaudit penugasan peran historis dan perubahan izin, query tipe aktivitas RBAC (misalnya, `rbac_role_assigned` dan `rbac_role_permission_added`) melalui Activity Feed; lihat [Memfilter aktivitas](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed#filter-activities).

## Daftar grup dan anggota

Endpoint [Daftar Grup Kepatuhan](https://platform.claude.com/docs/id/api/compliance/groups/list) mengembalikan daftar berpaginasi grup RBAC dan grup yang disediakan melalui SCIM, dan [Dapatkan Grup Kepatuhan](https://platform.claude.com/docs/id/api/compliance/groups/retrieve) mengembalikan satu grup berdasarkan ID. Endpoint [Daftar Anggota Grup Kepatuhan](https://platform.claude.com/docs/id/api/compliance/groups/members/list) mengembalikan anggota dari satu grup.

Endpoint daftar dan pengambilan grup memerlukan `read:compliance_org_data`. Endpoint anggota memerlukan `read:compliance_user_data`. Buat kunci dengan kedua cakupan untuk menelusuri grup dari ujung ke ujung. Kedua endpoint daftar menerima parameter `limit` dan `page` yang sama dengan [endpoint pengguna organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#list-organization-users).

Lihat skema respons [Daftar Grup Kepatuhan](https://platform.claude.com/docs/id/api/compliance/groups/list) untuk bentuk lengkap catatan grup. Array `roles` mendaftar ID peran yang ditugaskan ke grup, sesuai dengan ID dari [Daftar peran](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#list-roles). `source_type` adalah pembeda antara grup yang dibuat secara manual melalui claude.ai (`direct`) dan grup yang disinkronkan dari penyedia identitas eksternal melalui SCIM (`scim`).

Daftar grup, lalu untuk setiap grup daftar anggotanya:

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/groups" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

```json Response
{
  "data": [
    {
      "id": "rbac_group_01P9qRsTuVwXyZa2BcDeFgHjK",
      "name": "Engineering",
      "description": "Engineering team members",
      "source_type": "scim",
      "roles": ["rbac_role_01N2pQrS8tUvWxYz5AbCdEfGh"],
      "created_at": "2025-06-01T10:00:00Z",
      "updated_at": "2025-06-15T14:30:00Z"
    }
  ],
  "has_more": false,
  "next_page": null
}
```

Untuk setiap ID grup, daftar anggotanya:

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/groups/rbac_group_01P9qRsTuVwXyZa2BcDeFgHjK/members" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

```json Response
{
  "data": [
    {
      "user_id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
      "email": "priya@example.com",
      "created_at": "2025-06-01T10:00:00Z",
      "updated_at": "2025-06-15T14:30:00Z"
    }
  ],
  "has_more": false,
  "next_page": null
}
```

Lihat skema respons [Daftar Anggota Grup Kepatuhan](https://platform.claude.com/docs/id/api/compliance/groups/members/list) untuk bentuk lengkap catatan anggota. Field `user_id` adalah pengidentifikasi `user_...` yang sama dengan yang diterima Activity Feed, daftar chat, dan daftar sesi jarak jauh. Field ini juga cocok dengan `user.id` pada objek sesi lokal dan pada objek sesi jarak jauh milik pengguna. Sesi jarak jauh milik agen membawa ID seorang manusia di `started_by_user.id` sebagai gantinya, jika ID tersebut tercatat. Untuk mendapatkan nama lengkap anggota, cari melalui daftar pengguna organisasi.

## Mendapatkan pengaturan organisasi efektif

Endpoint [Dapatkan pengaturan organisasi efektif](https://platform.claude.com/docs/id/api/compliance/organizations/settings/retrieve) mengembalikan pengaturan yang berlaku untuk satu organisasi di bawah induk Anda: status yang ditegakkan setelah pembatasan regulasi (seperti HIPAA), aturan ketersediaan fitur, default tipe organisasi, dan dependensi antarfitur diterapkan, yang dapat berbeda dari apa yang dikonfigurasi administrator. Gunakan endpoint ini untuk membuktikan bahwa jendela retensi, redaksi konten, penegakan single sign-on, allowlist IP, dan kontrol durasi sesi sesuai dengan baseline terdokumentasi Anda, tanpa akses Console administrator.

Endpoint ini memerlukan `read:compliance_org_data`; kunci tanpa cakupan tersebut akan mengembalikan [403 Forbidden](https://platform.claude.com/docs/id/manage-claude/compliance-errors#403-forbidden). Target harus merupakan salah satu organisasi yang tertaut ke induk: organisasi induk itu sendiri bukan target yang valid. Semua hal berikut mengembalikan [404 Not Found](https://platform.claude.com/docs/id/manage-claude/compliance-errors#404-not-found) yang sama:

* Organisasi yang tidak dikenal
* ID organisasi yang bukan UUID valid
* Organisasi di luar hierarki induk Anda
* Organisasi induk yang tidak memiliki akses ke endpoint ini

Oleh karena itu, 404 tidak mengungkapkan apakah suatu organisasi ada. Endpoint pengaturan diaktifkan per organisasi induk secara terpisah dari bagian lain Compliance API; jika setiap permintaan mengembalikan 404, hubungi perwakilan Anthropic Anda.

<Note>
  Sebelum 30 Juni 2026, endpoint ini memerlukan cakupan terpisah `read:compliance_org_settings`. Cakupan tersebut telah dipensiunkan: cakupan ini tidak dapat lagi dipilih atau diberikan saat membuat kunci, dan kunci yang hanya membawa cakupan yang dipensiunkan tersebut mengembalikan [403 Forbidden](https://platform.claude.com/docs/id/manage-claude/compliance-errors#403-forbidden). Buat Compliance Access Key baru dengan `read:compliance_org_data` sebagai gantinya.
</Note>

```bash cURL
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/organizations/91012d09-e48b-438e-a489-1bebfd8fa6f9/settings" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

Responsnya adalah daftar baris pengaturan bertipe, dan baris mana yang muncul bervariasi menurut organisasi: pengaturan yang tidak dapat diubah oleh administrator organisasi, karena dikendalikan oleh kebijakan Anthropic atau tidak tersedia untuk organisasi tersebut, dihilangkan dari daftar. Perlakukan baris yang tidak ada sebagai “tidak dapat dikendalikan oleh administrator organisasi ini”, bukan sebagai “nonaktif”. Contoh ringkas berikut menunjukkan tiga dari baris yang dapat dimuat sebuah respons:

```json Response
{
  "type": "effective_organization_settings",
  "organization_id": "91012d09-e48b-438e-a489-1bebfd8fa6f9",
  "settings": [
    {
      "name": "data_retention_periods",
      "type": "data_retention",
      "value": {
        "chat": {
          "type": "fixed",
          "timescale": "day",
          "duration": 90
        }
      }
    },
    {
      "name": "content_redaction_enabled",
      "type": "boolean",
      "value": true
    },
    {
      "name": "ip_allowlist_ip_ranges",
      "type": "string_list",
      "value": ["10.0.0.0/8", "203.0.113.0/24"]
    }
  ],
  "api_keys": [
    {
      "type": "compliance_api_key",
      "id": "apikey_01Hx7k2mP9nQ4rS6tU8vW0xY",
      "name": "Compliance Export Key",
      "scopes": ["read:compliance_activities", "read:compliance_org_data"],
      "is_active": true,
      "created_at": "2026-03-14T09:30:00Z",
      "created_by_id": "user_01Jz3a4bC5dE6fG7hI8jK9lM",
      "expires_at": null
    }
  ]
}
```

Setiap baris membawa `name`, `type`, dan `value`; field `type` (`boolean`, `integer`, `string_list`, `provisioning_mode`, atau `data_retention`) memberi tahu Anda bentuk dari `value`. Daftar lengkap nama pengaturan, dan skema `value` untuk setiap tipe, terdapat di [Dapatkan pengaturan organisasi efektif](https://platform.claude.com/docs/id/api/compliance/organizations/settings/retrieve) di referensi API.

Array `api_keys` mencantumkan setiap Compliance Access Key yang dikonfigurasi untuk organisasi induk Anda, sehingga daftar yang sama dikembalikan terlepas dari organisasi tertaut mana yang Anda kueri. Pengecualiannya adalah kunci untuk satu organisasi, yang hanya mencantumkan kunci milik organisasi tersebut. Setiap entri memuat `type` kunci (`compliance_api_key`), `id`, `name`, `scopes`, flag `is_active`, timestamp `created_at` dan `expires_at`, serta `created_by_id` (ID pengguna yang membuat kunci tersebut, atau `null`). Nilai rahasia kunci tidak pernah dikembalikan. Kunci yang dinonaktifkan disertakan dengan `is_active: false` sehingga Anda dapat meninjau kunci yang sebelumnya memiliki akses, dan kunci yang hanya memiliki cakupan `read:compliance_org_settings` yang sudah dipensiunkan tetap ada dalam daftar untuk keperluan audit dan visibilitas pembersihan meskipun cakupan tersebut tidak lagi memberikan akses.

`organization_id` tingkat atas adalah UUID polos organisasi: nilai yang sama dengan `uuid` dalam daftar organisasi, bukan bentuk berawalan `org_` yang dibawa `organization_id` pada catatan Activity Feed, chat, dan proyek (lihat [tabel pengidentifikasi organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#list-organizations)).

Baris mencerminkan status yang diberlakukan, bukan konfigurasi yang terakhir disimpan, seperti dalam contoh berikut:

* `sso_provisioning_mode` melaporkan mode SCIM yang dikonfigurasi hanya selama sinkronisasi direktori diaktifkan.
* `ip_allowlist_enabled` bernilai `true` hanya selama allowlist aktif dan memiliki setidaknya satu rentang aktif.
* `code_execution_network_egress_enabled` bernilai `false` setiap kali eksekusi kode dinonaktifkan.

Respons mencerminkan status pada saat pembacaan; tidak ada yang di-snapshot. Perubahan pada sebagian besar pengaturan ini muncul sebagai peristiwa di [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed); gunakan endpoint ini untuk status terselesaikan saat ini dan feed untuk mengaudit siapa yang mengubah apa, dan kapan. Untuk hasil saat ini dari kontrol keamanan yang direkomendasikan Anthropic, lihat [Security posture di Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview).

## Membaca plugin dan marketplace plugin

Plugin dan marketplace plugin organisasi Anda merupakan bagian dari [Plugins API](https://platform.claude.com/docs/id/manage-claude/plugins-api) milik Admin API, bukan Compliance API, tetapi Compliance Access Key dengan `read:compliance_org_data` dapat memanggil endpoint baca Plugins API secara langsung:

* Mencantumkan plugin dan mengambil sebuah plugin
* Mencantumkan versi plugin, mengambil sebuah versi, dan mengunduh file suatu versi
* Mencantumkan pengaturan instalasi plugin dan pembagiannya (shares)
* Mencantumkan marketplace plugin dan mengambil sebuah marketplace

Kirimkan header `anthropic-beta: ce-plugins-2026-09-01` pada setiap permintaan; tanpa header tersebut, endpoint ini mengembalikan 404 Not Found (lihat [Respons error](https://platform.claude.com/docs/id/manage-claude/plugins-api#error-responses) pada Plugins API). Setiap panggilan membaca satu organisasi. Kunci yang mencakup organisasi induk membaca organisasi tertaut tempat kunci tersebut dibuat. Untuk [membaca organisasi lain](https://platform.claude.com/docs/id/manage-claude/plugins-api#reading-another-organization-under-the-same-parent), teruskan parameter query `organization_id` (UUID organisasi tertaut atau ID-nya dengan awalan `org_`). Kunci yang dibatasi pada satu organisasi hanya membaca organisasi tersebut. Kunci yang tidak memiliki organisasinya sendiri harus selalu meneruskan `organization_id`. Panggilan ini dihitung terhadap [batas laju](https://platform.claude.com/docs/id/manage-claude/plugins-api#rate-limiting) Admin API, bukan Compliance API.

Membuat atau mengubah plugin, pengaturan instalasinya, atau pengaturan marketplace memerlukan kunci Admin API dengan `write:plugins`. Dari panggilan baca tersebut, hanya pengunduhan file plugin di marketplace pribadi anggota yang mencatat peristiwa [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) (`claude_plugin_archive_accessed`). Lihat panduan [Plugins API](https://platform.claude.com/docs/id/manage-claude/plugins-api) untuk setiap endpoint, contoh permintaan, dan [peristiwa yang dicatat oleh API](https://platform.claude.com/docs/id/manage-claude/plugins-api#activity-feed-events).

## Membaca konektor dan permintaan konektor

Konektor organisasi Anda dan permintaan anggotanya atas konektor merupakan bagian dari Connectors API milik Admin API, bukan Compliance API. Compliance Access Key dengan `read:compliance_org_data` dapat memanggil endpoint baca Connectors API secara langsung. Connectors API masih dalam tahap beta untuk organisasi Claude Enterprise, dan tidak tersedia untuk organisasi yang mengaktifkan kesiapan HIPAA.

Setiap path dalam tabel ini diawali dengan `/v1/organizations`:

| Endpoint | Mengembalikan |
| ----- | ----- |
| `GET /connectors`<br />`GET /connectors/{connector_id}` | Konektor organisasi Anda, termasuk konektor yang ditambahkan oleh Anthropic. Masing-masing menunjukkan apakah konektor tersebut aktif, alat mana yang dibatasinya, dan siapa yang menambahkannya. |
| `GET /connectors/{connector_id}/rbac_roles` | Apa yang diizinkan setiap peran kustom pada satu konektor. |
| `GET /connector_requests`<br />`GET /connector_requests/{directory_connector_id}` | Satu entri untuk setiap konektor yang diminta oleh anggota saat ini, beserta statusnya (`pending`, `approved`, atau `denied`) dan siapa yang memutuskannya. |
| `GET /connector_requests/{directory_connector_id}/requesters` | Satu entri untuk setiap kali anggota saat ini mengajukan permintaan. |
| `GET /connector_request_blocks`<br />`GET /connector_request_blocks/{directory_connector_id}` | Konektor yang telah diblokir organisasi Anda dari permintaan. |

Di mana pun sebuah entri menyebutkan seorang anggota, entri tersebut memuat ID pengguna, nama, dan alamat email anggota tersebut. `{connector_id}` adalah `id` sebuah konektor, dan `{directory_connector_id}` adalah `directory_connector.id` dari sebuah permintaan atau blokir.

Kirimkan header `anthropic-beta: ce-connectors-2026-09-16` pada setiap permintaan; tanpa header tersebut, endpoint ini mengembalikan 404 Not Found. Parameter query `organization_id` berfungsi sama seperti untuk [plugin dan marketplace plugin](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#read-plugins-and-plugin-marketplaces).

### Aktivitas permintaan konektor di Activity Feed

Compliance Access Key tidak dapat menyetujui atau menolak permintaan, maupun menetapkan atau menghapus blokir. Operasi tulis tersebut memerlukan kunci Admin API Enterprise dengan [cakupan tulis untuk permintaan konektor](https://platform.claude.com/docs/id/manage-claude/enterprise-admin-api-key-scopes#connectors-api). [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) mencatatnya di organisasi kunci tersebut, dengan kunci sebagai `api_actor`. Operasi baca tidak mencatat aktivitas apa pun, demikian pula operasi tulis yang tidak mengubah apa pun. Untuk membaca feed, kunci memerlukan `read:compliance_activities` atau `read:org_audit`.

| Aktivitas | Dicatat ketika |
| ----- | ----- |
| `admin_request_created` | Seorang anggota meminta konektor di claude.ai. Aktornya adalah anggota tersebut, `request_type` bernilai `enable_connector`, dan aktivitas tersebut tidak menyebutkan konektornya. |
| `admin_connector_request_resolved` | Sebuah kunci menyetujui permintaan (`decision` bernilai `approved`), atau sebuah kunci atau pemilik menolaknya (`decision` bernilai `dismissed`). `resolved_count` adalah jumlah anggota yang menunggu yang dijawab oleh keputusan tersebut. |
| `mcp_server_created` | Persetujuan oleh sebuah kunci menambahkan konektor, atau seorang pemilik menambahkannya di claude.ai. Pemilik menyetujui permintaan dengan cara tersebut, yang biasanya hanya mencatat aktivitas ini. |

Perhatikan dua hal pada `admin_connector_request_resolved`:

* **Blokir:** Aktivitas ini tidak menyebutkan apakah blokir ditetapkan atau dihapus. Menetapkan blokir mencatat `dismissed`. Menghapus blokir secara tersendiri mencatat `approved` dengan `resolved_count` bernilai `0`.
* **ID:** `mcp_server_id` miliknya mengidentifikasi konektor direktori yang menjadi tujuan permintaan. Nilai ini bukan `id` sebuah konektor, dan untuk keputusan yang dibuat di claude.ai, nilai ini dapat berupa pengidentifikasi yang lebih lama.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Referensi API organisasi Compliance" href="https://platform.claude.com/docs/id/api/compliance/organizations">
    Skema permintaan dan respons lengkap untuk setiap endpoint organisasi, pengguna, peran, grup, dan pengaturan.
  </Card>

  <Card title="Menangani error Compliance API" href="https://platform.claude.com/docs/id/manage-claude/compliance-errors">
    Payload error verbatim dan perbaikan untuk masing-masing.
  </Card>
</CardGroup>
