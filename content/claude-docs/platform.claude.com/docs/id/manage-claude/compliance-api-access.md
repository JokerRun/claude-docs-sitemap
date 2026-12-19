---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/compliance-api-access
fetched_at: 2026-12-19T02:10:55.234426Z
sha256: dc9cb80b7ea06cfb7181615403d8ac16efd7be5d292b845c45650bf7c8b2ffe1
---

---
title: Menyiapkan Compliance API
url: https://platform.claude.com/docs/id/manage-claude/compliance-api-access
description: Aktifkan Compliance API untuk organisasi Anda, lalu buat Compliance Access Key (dengan izin terbatas cakupan) atau kunci Admin API, dan pelajari mana yang harus digunakan.
---

<Note>
  Organisasi Claude Enterprise dan organisasi Claude Console mandiri yang memenuhi syarat memiliki akses swalayan ke Compliance API. Halaman ini menjelaskan cara mengaktifkan Compliance API untuk organisasi Anda dan membuat kunci API.
</Note>

<Check>
  **Peran yang diperlukan:** admin organisasi (Claude Console), atau pemilik utama atau pemilik organisasi (claude.ai), atau pemilik organisasi induk (admin.claude.com).
</Check>

Compliance API menggunakan dua jenis kunci, dan kunci mana yang Anda buat bergantung pada produk Claude yang digunakan organisasi Anda. Pemilik utama dan pemilik organisasi membuat Compliance Access Key di claude.ai; kunci ini membuka akses ke seluruh Compliance API, kecuali sebagian dari [API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access). Kunci baru mencakup satu organisasi, kecuali jika dibuat di admin.claude.com. Admin organisasi membuat kunci Admin API di Claude Console; kunci ini hanya membuka akses ke [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed). Pengecualiannya adalah API Safety Cases: kunci Admin API yang Anda buat saat API tersebut tersedia untuk organisasi Anda juga dapat menjangkaunya. Melalui API tersebut, kunci dapat membaca pesan yang ditandai dan merespons Safety Cases.

## Kunci mana yang Anda perlukan?

| Jenis kunci | Dibuat di | Digunakan untuk | Berfungsi dengan Compliance API? |
| ----- | ----- | ----- | ----- |
| **Compliance Access Key** (`sk-ant-api01-...`) | Halaman [pengaturan API](https://claude.ai/admin-settings/api-access) di claude.ai (**API** di bawah **Pengaturan organisasi**) | Activity Feed, chat, file, proyek, sesi (di aplikasi seperti Cowork dan Claude Code), pengguna, metadata organisasi, dan pengaturan organisasi | Ya (semua endpoint kecuali sebagian dari API Safety Cases) |
| **Kunci Admin API** (`sk-ant-admin01-...`) | Halaman [Kunci admin](https://platform.claude.com/keys/admin-keys) di Claude Console | [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api) dan Activity Feed Compliance API | Activity Feed dan [API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access), untuk kunci yang dibuat saat API tersebut tersedia |
| **Kunci Analytics API** | Halaman [pengaturan API](https://claude.ai/admin-settings/api-access) di claude.ai (**API** di bawah **Pengaturan organisasi**) | Claude Enterprise Analytics API (lihat [API Analitik](https://platform.claude.com/docs/id/manage-claude/analytics-api)) | Tidak |
| **Kunci Claude API** (`sk-ant-api03-...`) | Halaman [Kunci API](https://platform.claude.com/keys/api-keys) di Claude Console | Memanggil model Claude melalui [Claude API](https://platform.claude.com/docs/id/api/overview) | Tidak |

Tenant Claude Enterprise memiliki satu **organisasi induk** (“parent organization”) yang memusatkan identitas, SSO, dan SCIM untuk setiap organisasi beban kerja di bawahnya. Organisasi beban kerja ini adalah **organisasi tertaut** (“linked organizations”) milik induk tersebut.

<Warning>
  **Organisasi induk Claude Enterprise tidak muncul di Claude Console (`platform.claude.com`).** Organisasi induk tidak memiliki beban kerja, tidak memiliki kunci Claude API, dan tidak memiliki kunci Admin API. Buat Compliance Access Key di **Pengaturan organisasi** claude.ai, bukan di Claude Console.
</Warning>

## Menyiapkan Compliance API

Penyiapan dimulai dengan mengaktifkan Compliance API. Langkah selanjutnya bergantung pada organisasi Anda:

* **Organisasi Claude Enterprise:** Buat Compliance Access Key di claude.ai. Langkah-langkah berikut mencakup alur ini dari awal hingga akhir.
* **Organisasi Claude Console mandiri di Claude API:** Setelah langkah pertama, [buat kunci Admin API baru](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#create-an-admin-api-key). Kunci Admin API dapat menjangkau [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed).
* **Organisasi Claude Models on Google Cloud (Anthropic managed) dan Claude Platform on AWS:** Selesaikan langkah pertama saja. Anda tidak membuat kunci mana pun.
* **Organisasi Claude Console tertaut yang telah menerima ketentuan Enterprise Frontier Safeguards dan Enterprise Data Controls:** Lewati langkah-langkah ini. Lihat [Organisasi Claude Console tertaut dengan Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#linked-organizations-with-efs).

Menerima ketentuan Enterprise Frontier Safeguards (EFS) dan Enterprise Data Controls akan mengaktifkan Compliance API untuk organisasi Anda.

<Warning>
  Compliance Access Key dengan `read:compliance_user_data` dapat membaca setiap chat, file, proyek, dan transkrip sesi di setiap organisasi yang dicakup kunci tersebut, termasuk konten yang belum pernah dilihat oleh pemilik utama. Kunci dengan `delete:compliance_user_data` dapat menghapus chat, file, proyek, dan artefak kode secara permanen. Perlakukan Compliance Access Key seperti kredensial database produksi: simpan di pengelola rahasia, jangan pernah di kontrol sumber atau konfigurasi forwarder SIEM. Perlakukan kunci Admin API dengan cara yang sama: kunci yang Anda buat saat [API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access) tersedia untuk organisasi Anda dapat membaca prompt dan respons dari pesan yang ditandai.
</Warning>

<Steps>
  <Step title="Aktifkan Compliance API">
    Mengaktifkan Compliance API memulai pencatatan aktivitas dan, untuk organisasi Claude Enterprise, penangkapan transkrip untuk [sesi lokal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions) (sesi di mesin pengguna). Tempat Anda mengaktifkannya bergantung pada cara organisasi Anda disiapkan:

    * **Organisasi Claude Enterprise:** Pemilik utama mengaktifkan Compliance API di halaman [pengaturan API](https://claude.ai/admin-settings/api-access) di claude.ai (**API** di bawah **Pengaturan organisasi**). Jika organisasi induk Anda terdaftar di [Centralized Management](https://support.claude.com/en/articles/18232924-get-started-with-centralized-management), pemilik organisasi induk mengaktifkannya di [halaman Kunci API admin.claude.com](https://admin.claude.com/api-keys) sebagai gantinya. Pengaktifan terjadi di tingkat organisasi induk dan berlaku ke setiap organisasi yang ditautkan, baik claude.ai maupun Claude Console.
    * **Organisasi Claude Console mandiri:** Admin organisasi mengaktifkan toggle **Compliance API** di halaman [Kepatuhan](https://platform.claude.com/data-controls/compliance) (`platform.claude.com/data-controls/compliance`) di Claude Console. Perubahan berlaku segera.
    * **Organisasi Claude Console yang tertaut ke organisasi induk, tanpa EFS:** Tidak ada yang perlu diaktifkan di Claude Console. Minta pihak yang mengelola organisasi induk Anda untuk mengaktifkan Compliance API, atau hubungi tim akun Anda.
    * **Organisasi Claude Platform on AWS:** Dengan peran Admin, [buka Claude Console](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#using-the-claude-console). Kemudian, aktifkan toggle **Compliance API** di halaman [Kepatuhan](https://platform.claude.com/data-controls/compliance). Anda juga dapat memanggil [Perbarui Pengaturan Kepatuhan](https://platform.claude.com/docs/id/api/organization/compliance_settings/update) dengan kredensial AWS. Dengan cara mana pun, principal IAM Anda memerlukan tindakan `UpdateComplianceSettings` pada `Resource: "*"`.
    * **Organisasi Claude Models on Google Cloud (Anthropic managed):** Dengan peran IAM `roles/claude.admin`, [buka Claude Console dari konsol Google Cloud](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console). Kemudian, aktifkan toggle **Compliance API** di halaman [Kepatuhan](https://platform.claude.com/data-controls/compliance).

    Untuk organisasi Claude Console di Claude API, halaman **Kepatuhan** dapat menampilkan error halaman tidak ditemukan atau tidak memiliki bagian **Compliance API**. Jika demikian, periksa bahwa Anda memiliki peran admin dan bahwa organisasi Anda tidak memiliki organisasi induk. Jika keduanya terpenuhi, organisasi Anda mungkin tidak memenuhi syarat untuk pengaktifan swalayan. Hubungi tim akun Anda atau [dukungan Anthropic](https://support.claude.com).

    Langkah-langkah selanjutnya menyediakan Compliance Access Key, yang hanya tersedia bagi organisasi yang merupakan bagian dari tenant Claude Enterprise. Organisasi berikut melewati langkah-langkah tersebut setelah pengaktifan:

    * **Organisasi Claude Console mandiri di Claude API:** [Buat kunci Admin API baru](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#create-an-admin-api-key) sebagai gantinya.
    * **Organisasi Claude Models on Google Cloud (Anthropic managed):** Untuk membaca Activity Feed, kirim permintaan ke [base URL tanpa workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests) dengan [kredensial Google Cloud](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#authentication). Tambahkan `/v1/compliance/activities` ke URL tersebut.
    * **Organisasi Claude Platform on AWS:** Untuk membaca Activity Feed, gunakan [kredensial AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#authentication). Principal yang memanggil memerlukan [tindakan IAM `ListComplianceActivities`](https://platform.claude.com/docs/id/api/claude-platform-on-aws-iam-actions#compliance).
  </Step>

  <Step title="Tentukan cakupan kunci">
    Akses sebuah kunci ditetapkan saat kunci dibuat. Tentukan organisasi mana yang dicakup kunci tersebut:

    * Kunci untuk **organisasi induk** dapat mengakses setiap organisasi di bawah organisasi induk. Untuk membuatnya, ikuti [Kunci di bawah Centralized Management](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#keys-under-centralized-management) alih-alih langkah-langkah berikutnya.
    * Kunci untuk **satu organisasi** hanya dapat mengakses organisasi tersebut.
  </Step>

  <Step title="Masuk dengan peran yang sesuai">
    Masuk ke claude.ai. Pemilik utama organisasi atau pemilik organisasi dapat membuat kunci tersebut.

    Jika halaman **API** pada langkah berikutnya tidak terlihat, atau scope kepatuhan tidak tersedia saat Anda membuat kunci, ada dua kemungkinan penyebab. Peran Anda tidak dapat membuat Compliance Access Key, atau Compliance API belum diaktifkan untuk organisasi Anda (kembali ke langkah pertama).
  </Step>

  <Step title="Buka pengaturan API">
    Buka halaman [pengaturan API](https://claude.ai/admin-settings/api-access) di claude.ai (**API** di bawah **Pengaturan organisasi**) dan temukan bagian **Kunci**.
  </Step>

  <Step title="Buat kunci">
    Klik **Buat kunci**, beri nama kunci, dan pilih satu atau beberapa scope dari tabel berikut. Klik **Buat**.

    | Cakupan | Memberikan |
    | ----- | ----- |
    | `read:compliance_activities` | Membaca Activity Feed. Kunci yang mencakup organisasi induk membaca peristiwa untuk organisasi induk dan semua organisasi tertaut. |
    | `read:compliance_user_data` | Membaca chat, pesan, file, proyek, metadata dan transkrip sesi pengguna, pengguna organisasi, preferensi pengguna, dan anggota grup. Bersama dengan `read:compliance_org_data`, juga membaca siapa yang membuat [atestasi Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/results-reference#who-attested-and-comments), jika endpoint mengembalikannya: ID pengguna. |
    | `delete:compliance_user_data` | Menghapus chat, file, proyek, dan artefak kode pengguna. |
    | `read:compliance_org_data` | Membaca metadata organisasi (nama, jenis, peran, dan grup) serta pengaturan efektif yang berlaku untuk organisasi di bawah organisasi induk. Juga membaca [Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/results-reference) milik organisasi: hasil saat ini dari sebagian besar kontrol keamanannya, beserta atestasi yang ditampilkan dalam respons. Daftar pengguna dan keanggotaan grup memerlukan `read:compliance_user_data`. |

    Melalui Admin API, `read:compliance_org_data` juga membaca plugin dan marketplace plugin organisasi Anda, termasuk plugin pribadi anggota beserta file-filenya (lihat [Akses ke file plugin anggota](https://platform.claude.com/docs/id/manage-claude/plugins-api#access-to-members-plugin-files)). Scope ini juga membaca konektor organisasi Anda dan permintaan konektor dari anggota (dalam beta). Pembacaan ini mengidentifikasi anggota: pembacaan tersebut memuat ID pengguna, dan sebagian memuat nama dan alamat email. Lihat [Membaca plugin dan marketplace plugin](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#read-plugins-and-plugin-marketplaces) dan [Membaca konektor dan permintaan konektor](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#read-connectors-and-connector-requests).

    Pilih kumpulan scope terkecil yang dibutuhkan integrasi Anda:

    * Pipeline audit yang hanya membaca Activity Feed hanya memerlukan `read:compliance_activities`.
    * Alat eDiscovery yang membaca chat dan file tetapi tidak pernah menghapusnya tidak memerlukan `delete:compliance_user_data`.
    * Jika alur kerja Anda membaca sekaligus menghapus, gunakan **dua kunci** dengan scope terpisah sehingga kunci baca yang bocor tidak dapat menghapus data.

    Scope Compliance Access Key tidak dapat diubah setelah dibuat. Untuk mengubah scope, buat kunci baru dengan scope yang Anda inginkan, lalu hapus kunci lama.
  </Step>

  <Step title="Salin dan simpan secret">
    Salin kunci rahasia yang ditampilkan (diawali dengan `sk-ant-api01-`) dan simpan di pengelola rahasia Anda. Rahasia lengkap hanya ditampilkan satu kali.
  </Step>

  <Step title="Ekspor kunci untuk contoh dalam panduan ini">
    Tetapkan kunci sebagai variabel lingkungan agar contoh shell dalam panduan ini dapat membacanya:

    ```bash
    export ANTHROPIC_COMPLIANCE_ACCESS_KEY=sk-ant-api01-...
    ```
  </Step>
</Steps>

## Membuat kunci Admin API

<Note>
  Compliance API harus sudah [diaktifkan untuk organisasi Claude Console Anda](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api) sebelum kunci Admin API dapat memanggil Activity Feed.
</Note>

Ikuti langkah-langkah di [Membuat kunci untuk organisasi Claude Console](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#create-a-key-for-a-claude-console-organization) pada halaman kunci dan token Admin API. Kemudian, tetapkan kunci sebagai variabel lingkungan:

```bash
export ANTHROPIC_ADMIN_KEY=sk-ant-admin01-...
```

Nama variabel yang berbeda mencegah kunci Admin API menimpa Compliance Access Key jika Anda menyediakan keduanya. Contoh cURL dalam panduan ini membaca kunci dari `$ANTHROPIC_COMPLIANCE_ACCESS_KEY`; ganti dengan `$ANTHROPIC_ADMIN_KEY` saat memanggil [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) dengan kunci Admin API.

Kunci Admin API membawa scope `read:compliance_activities` hanya jika Compliance API telah diaktifkan untuk organisasi pada saat kunci dibuat; lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api). Kunci ini tidak dapat diberi scope Compliance API lainnya, sehingga panggilan ke endpoint apa pun selain Activity Feed mengembalikan [403 Forbidden](https://platform.claude.com/docs/id/manage-claude/compliance-errors#403-forbidden). Pengecualiannya adalah [API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access): kunci yang Anda buat saat API tersebut tersedia juga membawa tiga scope API tersebut. Kunci yang Anda buat sebelumnya tidak pernah memperolehnya, jadi untuk menjangkau API tersebut, buat kunci baru.

Untuk peran kunci yang sama dalam mengelola organisasi Claude Console Anda, lihat [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api).

## Organisasi Claude Console tertaut dengan Enterprise Frontier Safeguards

Saat organisasi Claude Console tertaut menerima [ketentuan EFS dan Enterprise Data Controls](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#get-access), Compliance API aktif dan mulai mencatat aktivitasnya. Pengaktifan ini tidak menyebar ke organisasi induk atau ke organisasi lain di bawahnya. Anda tidak dapat [menonaktifkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#turn-off-the-compliance-api) sendiri.

Untuk membaca aktivitas organisasi Anda, [buat kunci Admin API Console baru](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#create-an-admin-api-key) setelah Anda menerima ketentuan tersebut. Kunci baru dibatasi untuk organisasi Anda, sehingga tidak dapat membaca organisasi lain di bawah induk. Kunci yang lebih lama dapat gagal dengan [Insufficient scope: Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-errors#insufficient-scope-activity-feed) atau [Key not restricted to the organization](https://platform.claude.com/docs/id/manage-claude/compliance-errors#key-not-restricted-to-the-organization).

Untuk memastikan bahwa Compliance API aktif, buka halaman [Kepatuhan](https://platform.claude.com/data-controls/compliance) di Claude Console, tempat toggle **Compliance API** terkunci dalam keadaan aktif. Anda juga dapat memanggil endpoint [Ambil Pengaturan Kepatuhan](https://platform.claude.com/docs/id/api/organization/compliance_settings/retrieve) milik Admin API dengan kunci tersebut. Dalam respons, `state.type` bernilai `enabled`.

### Selama Compliance API organisasi induk nonaktif

Hanya endpoint Compliance API berikut yang berfungsi, dan hanya dengan kunci yang dibatasi untuk organisasi Anda:

| Fitur | Endpoint |
| ----- | ----- |
| [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed), termasuk peristiwa [Access Transparency](https://platform.claude.com/docs/id/manage-claude/access-transparency) | `GET /v1/compliance/activities` |
| [Log transparansi](https://platform.claude.com/docs/id/manage-claude/access-transparency-log#transparency-log-endpoints) | Endpoint di bawah `/v1/compliance/transparency_log/` |
| [Safety Cases dan Safety Notices](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access) | Endpoint di bawah `/v1/compliance/review/cases` dan `/v1/compliance/review/notices` |
| [Pesan yang ditandai](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-a-message) | `GET /v1/compliance/review/items/{item_id}` |

Setiap endpoint lainnya, seperti endpoint untuk pengguna, grup, peran, chat, file, dan proyek, mengembalikan error. Kunci Admin API Console mendapatkan [error 403](https://platform.claude.com/docs/id/manage-claude/compliance-errors#403-forbidden), karena kunci tersebut tidak dapat membawa scope endpoint-endpoint tersebut. Kunci dengan scope yang tepat mendapatkan error 400 [Compliance API not enabled](https://platform.claude.com/docs/id/manage-claude/compliance-errors#compliance-api-not-enabled).

Aktivitas milik organisasi induk, seperti proses masuk anggota Anda dan perubahan grup, tidak dicatat.

### Jika organisasi induk mengaktifkan Compliance API

Pencatatan aktivitas dimulai untuk setiap organisasi tertaut. Kunci untuk organisasi induk kemudian dapat membaca aktivitas organisasi Anda, termasuk aktivitas sebelumnya.

## Memeriksa scope kunci Anda

Untuk memeriksa scope pada kunci yang sudah Anda miliki, gunakan salah satu sinyal berikut.

* **Prefiks kunci.** `sk-ant-admin01-` adalah kunci Admin API Console. Dari scope Compliance API, kunci ini hanya membawa `read:compliance_activities`, dan hanya jika Compliance API telah diaktifkan untuk organisasi saat kunci dibuat. Pengecualiannya adalah kunci yang dibuat saat API Safety Cases tersedia, yang juga membawa scope API tersebut. `sk-ant-api01-` adalah [kunci Admin API Enterprise](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization), dengan scope yang Anda pilih saat membuatnya. Kunci yang hanya memiliki scope Compliance API juga disebut Compliance Access Key.
* **UI pengaturan.** Untuk Compliance Access Key, buka bagian **Kunci** di halaman [pengaturan API](https://claude.ai/admin-settings/api-access) di claude.ai (**API** di bawah **Pengaturan organisasi**). Kolom **Cakupan** mencantumkan scope setiap kunci. Kunci Admin API Console, yang tercantum di halaman [Kunci admin](https://platform.claude.com/keys/admin-keys) (`platform.claude.com/keys/admin-keys`) di Claude Console, tidak memiliki cakupan yang dapat dipilih.
* **Respons error.** Panggilan yang melebihi cakupan kunci akan mengembalikan 403 dengan pesan dalam format `Missing required scopes. Got: [<scopes the key carries>] Needed one of: [<scopes the endpoint accepts>]` (`Needed: [...]` pada endpoint penghapusan). Lihat [Menangani error Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-errors#403-forbidden) untuk katalog error lengkap.

```json
{
  "error": {
    "type": "permission_error",
    "message": "Missing required scopes. Got: ['read:compliance_activities'] Needed one of: ['read:compliance_user_data', 'read:org_audit']"
  }
}
```

## Mengelola dan merotasi kunci

Hapus Compliance Access Key di bagian **Kunci** pada halaman [pengaturan API](https://claude.ai/admin-settings/api-access) di claude.ai (**API** di bawah **Pengaturan organisasi**). Hapus kunci Admin API Console dari halaman [Kunci admin](https://platform.claude.com/keys/admin-keys) (`platform.claude.com/keys/admin-keys`) di Claude Console.

Penghapusan kunci berlaku pada permintaan berikutnya: tidak ada masa tenggang. Compliance Access Key tidak kedaluwarsa dengan sendirinya.

Untuk merotasi kunci tanpa gangguan layanan:

1. Buat kunci baru dengan scope yang sama. Untuk mengganti kunci yang juga membaca organisasi lain, lihat [Kunci di bawah Centralized Management](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#keys-under-centralized-management). Kunci Admin API baru juga mendapatkan scope API Safety Cases selama API tersebut tersedia untuk organisasi Anda.
2. Perbarui integrasi Anda untuk menggunakan kunci baru.
3. Verifikasi bahwa integrasi berhasil dengan kunci baru.
4. Hapus kunci lama.

Kursor paginasi yang disimpan sebelum rotasi tetap valid: kursor dicakup ke organisasi, bukan ke kunci.

Jika Compliance Access Key atau kunci Admin API bocor, segera hapus, audit [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) untuk aktivitas `compliance_api_accessed` oleh kunci yang disusupi, dan rotasi kredensial hilir apa pun yang dapat dijangkau oleh kunci yang bocor tersebut. Teruskan `activity_types[]=compliance_api_accessed` untuk membatasi cakupan kueri, lalu di klien Anda, pertahankan aktivitas yang `actor.type`-nya adalah `api_actor` dan `actor.api_key_id`-nya cocok dengan kunci yang disusupi; lihat [Memahami objek Activity](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed#understand-the-activity-object) untuk skema actor. Panggilan kunci Admin API ke Admin API muncul di bawah jenis aktivitas lain. Untuk menemukannya, lakukan kueri tanpa filter tersebut, dan pertahankan aktivitas yang `actor.type`-nya adalah `admin_api_key_actor` dan `actor.admin_api_key_id`-nya cocok dengan kunci tersebut. ID ini memiliki prefiks yang berbeda dari `api_key_id` kunci tersebut.

Beberapa panggilan ke Compliance API tidak meninggalkan aktivitas apa pun di Activity Feed, termasuk panggilan yang berhasil. Jadi, tidak ditemukannya aktivitas `compliance_api_accessed` untuk kunci tersebut tidak menunjukkan bahwa kunci tersebut tidak digunakan.

## Menonaktifkan Compliance API

<Warning>
  Aktivitas dan transkrip yang tidak ditangkap selama Compliance API nonaktif tidak dapat dipulihkan di kemudian hari.
</Warning>

Untuk menonaktifkan Compliance API, gunakan toggle **Compliance API** yang sama seperti di [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api). Menonaktifkannya memengaruhi setiap jenis data secara berbeda:

| Data | Selama Compliance API nonaktif | Setelah diaktifkan kembali |
| ----- | ----- | ----- |
| Peristiwa [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) | Aktivitas baru tidak dicatat. Peristiwa sebelumnya tidak dihapus. | Pencatatan dilanjutkan sejak saat itu. |
| Peristiwa [Access Transparency](https://platform.claude.com/docs/id/manage-claude/access-transparency), jika organisasi Anda terdaftar | Peristiwa dicatat, tetapi Anda tidak dapat membacanya. | Activity Feed mengembalikannya. |
| Transkrip [sesi lokal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions), untuk organisasi Claude Enterprise | Konten transkrip tidak ditangkap. | Penangkapan dilanjutkan sejak saat itu. |
| Plugin, konektor, dan permintaan konektor | Kunci tidak dapat menggunakan `read:compliance_org_data` untuk membacanya melalui Admin API. | Kunci dapat membacanya kembali. |

Organisasi Claude Console dengan [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) tidak dapat menonaktifkan Compliance API sendiri, karena Safety Cases dan Access Transparency memerlukannya. Menonaktifkannya untuk organisasi induk membiarkannya tetap aktif untuk [organisasi Claude Console tertaut dengan Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#linked-organizations-with-efs).

Jika Anda tidak dapat menonaktifkan Compliance API, tanyakan kepada tim akun Anthropic Anda atau [dukungan Anthropic](https://support.claude.com).

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Mengkueri Activity Feed" href="https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed">
    Baca peristiwa aktivitas seluruh organisasi dengan kunci apa pun yang memiliki `read:compliance_activities`.
  </Card>

  <Card title="Mengambil dan menghapus chat, file, dan proyek" href="https://platform.claude.com/docs/id/manage-claude/compliance-content-data">
    Gunakan Compliance Access Key dengan `read:compliance_user_data` untuk mengambil chat, file, dan proyek claude.ai, dan `delete:compliance_user_data` untuk menghapusnya.
  </Card>

  <Card title="Mengambil transkrip sesi" href="https://platform.claude.com/docs/id/manage-claude/compliance-sessions">
    Gunakan Compliance Access Key dengan `read:compliance_user_data` untuk mencantumkan sesi yang dijalankan pengguna Anda di aplikasi dan agen Claude, seperti Cowork dan Claude Code, serta mengambil transkripnya.
  </Card>
</CardGroup>
