---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/compliance-api-access
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: 89133842a237e40abb232e354099d90d15073944241bef24be04721a7329cce5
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
| **Compliance Access Key** (`sk-ant-api01-...`) | [claude.ai > Pengaturan organisasi > API](https://claude.ai/admin-settings/api-access) | Activity Feed, chat, file, proyek, sesi (di aplikasi seperti Cowork dan Claude Code), pengguna, metadata organisasi, dan pengaturan organisasi | Ya (semua endpoint kecuali sebagian dari API Safety Cases) |
| **Kunci Admin API** (`sk-ant-admin01-...`) | Halaman [Kunci admin](https://platform.claude.com/keys/admin-keys) di Claude Console | [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api) dan Activity Feed Compliance API | Activity Feed dan [API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access), untuk kunci yang dibuat saat API tersebut tersedia |
| **Kunci Analytics API** | [claude.ai > Pengaturan organisasi > API](https://claude.ai/admin-settings/api-access) | Claude Enterprise Analytics API (lihat [API Analitik](https://platform.claude.com/docs/id/manage-claude/analytics-api)) | Tidak |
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

Menerima ketentuan EFS dan Enterprise Data Controls akan mengaktifkan Compliance API untuk organisasi Anda.

<Warning>
  Compliance Access Key dengan `read:compliance_user_data` dapat membaca setiap chat, file, proyek, dan transkrip sesi di setiap organisasi yang dicakup kunci tersebut, termasuk konten yang belum pernah dilihat oleh pemilik utama. Kunci dengan `delete:compliance_user_data` dapat menghapus chat, file, proyek, dan artefak kode secara permanen. Perlakukan Compliance Access Key seperti kredensial database produksi: simpan di pengelola rahasia, jangan pernah di kontrol sumber atau konfigurasi forwarder SIEM. Perlakukan kunci Admin API dengan cara yang sama: kunci yang Anda buat saat [API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access) tersedia untuk organisasi Anda dapat membaca prompt dan respons dari pesan yang ditandai.
</Warning>

<Steps>
  <Step title="Aktifkan Compliance API">
    Tempat Anda mengaktifkan Compliance API bergantung pada cara organisasi Anda disiapkan:

    * **Organisasi Claude Enterprise:** Pemilik utama mengaktifkan Compliance API di [claude.ai > Pengaturan organisasi > API](https://claude.ai/admin-settings/api-access). Jika organisasi induk Anda terdaftar di [Centralized Management](https://support.claude.com/en/articles/18232924-get-started-with-centralized-management), pemilik organisasi induk mengaktifkannya di [halaman Kunci API admin.claude.com](https://admin.claude.com/api-keys) sebagai gantinya. Pengaktifan terjadi di tingkat organisasi induk dan berlaku ke setiap organisasi yang ditautkan, baik claude.ai maupun Claude Console.
    * **Organisasi Claude Console mandiri:** Admin organisasi mengaktifkan toggle **Compliance API** di halaman [Kepatuhan](https://platform.claude.com/data-controls/compliance) (`platform.claude.com/data-controls/compliance`) di Claude Console. Pengaktifan bersifat swalayan untuk organisasi yang memenuhi syarat, dan perubahan berlaku segera. Jika halaman menampilkan error halaman tidak ditemukan, atau tidak menampilkan bagian **Compliance API**, ada tiga kemungkinan penyebab. Anda mungkin tidak memiliki peran admin. Organisasi Anda mungkin tertaut ke organisasi induk. Atau organisasi Anda mungkin tidak memenuhi syarat untuk pengaktifan swalayan. Untuk organisasi yang tertaut, Compliance API diaktifkan dari organisasi induk. Hubungi tim akun Anda atau [dukungan Anthropic](https://support.claude.com) jika Anda tidak yakin penyebab mana yang berlaku.
    * **Organisasi Claude Console yang tertaut ke organisasi induk:** Tidak ada yang perlu diaktifkan di Claude Console. Minta pihak yang mengelola organisasi induk Anda untuk mengaktifkan Compliance API, atau hubungi tim akun Anda.
    * **Organisasi Claude Platform on AWS:** Dengan peran Admin, [buka Claude Console](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#using-the-claude-console). Kemudian, aktifkan toggle **Compliance API** di halaman [Kepatuhan](https://platform.claude.com/data-controls/compliance). Anda juga dapat memanggil [Perbarui Pengaturan Kepatuhan](https://platform.claude.com/docs/id/api/organization/compliance_settings/update) dengan kredensial AWS. Dengan cara mana pun, principal IAM Anda memerlukan tindakan `UpdateComplianceSettings` pada `Resource: "*"`.
    * **Organisasi Claude Models on Google Cloud (Anthropic managed):** Dengan peran IAM `roles/claude.admin`, [buka Claude Console dari konsol Google Cloud](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console). Kemudian, aktifkan toggle **Compliance API** di halaman [Kepatuhan](https://platform.claude.com/data-controls/compliance).

    <Warning>
      **Menonaktifkan Compliance API menghentikan pencatatan aktivitas.** Untuk menonaktifkannya, gunakan toggle **Compliance API** yang sama. Jika Anda tidak dapat menonaktifkannya, tanyakan kepada tim akun Anthropic Anda atau [dukungan Anthropic](https://support.claude.com). Selama Compliance API nonaktif, tidak ada peristiwa aktivitas yang dicatat untuk organisasi Anda, sehingga [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) tidak menerima peristiwa baru. Aktivitas yang tidak dicatat selama Compliance API nonaktif tidak dapat dipulihkan di kemudian hari. Mengaktifkan kembali Compliance API melanjutkan pencatatan sejak saat itu; aktivitas yang sudah dicatat tidak dihapus. Peristiwa Access Transparency merupakan pengecualian. Jika organisasi Anda terdaftar dalam [Access Transparency](https://platform.claude.com/docs/id/manage-claude/access-transparency), menonaktifkan Compliance API menghentikan akses Anda ke peristiwa ini, bukan pencatatannya. Peristiwa tersebut tetap dicatat selama Compliance API nonaktif, dan Activity Feed mengembalikannya setelah Compliance API diaktifkan kembali. Untuk organisasi Claude Enterprise, pengaturan Compliance API di claude.ai juga mengatur penangkapan transkrip untuk [sesi lokal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions) (sesi di mesin pengguna). Penangkapan dimulai saat Compliance API diaktifkan dan berhenti selama nonaktif. Konten transkrip dari sesi lokal yang berjalan selama Compliance API nonaktif tidak ditangkap dan tidak dapat dipulihkan di kemudian hari.
    </Warning>

    Langkah-langkah selanjutnya menyediakan Compliance Access Key, yang hanya tersedia bagi organisasi yang merupakan bagian dari tenant Claude Enterprise. Organisasi berikut melewati langkah-langkah tersebut setelah pengaktifan:

    * **Organisasi Claude Console mandiri di Claude API:** [Buat kunci Admin API baru](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#create-an-admin-api-key) sebagai gantinya.
    * **Organisasi Claude Models on Google Cloud (Anthropic managed):** Untuk membaca Activity Feed, kirim permintaan ke [base URL tingkat organisasi](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests) dengan [kredensial Google Cloud](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#authentication). Tambahkan `/v1/compliance/activities` ke URL tersebut, dan kirim permintaan melalui HTTP, misalnya dengan cURL, bukan melalui klien SDK.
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
    Buka halaman [pengaturan API](https://claude.ai/admin-settings/api-access) di claude.ai (**Pengaturan organisasi** > **API**) dan temukan bagian **Kunci**.
  </Step>

  <Step title="Buat kunci">
    Klik **Buat kunci**, beri nama kunci, dan pilih satu atau beberapa scope dari tabel berikut. Klik **Buat**.

    | Cakupan | Memberikan |
    | ----- | ----- |
    | `read:compliance_activities` | Membaca Activity Feed. Kunci yang mencakup organisasi induk membaca peristiwa untuk organisasi induk dan semua organisasi tertaut. |
    | `read:compliance_user_data` | Membaca chat, pesan, file, proyek, metadata dan transkrip sesi pengguna, pengguna organisasi, preferensi pengguna, dan anggota grup. Bersama dengan `read:compliance_org_data`, juga membaca siapa yang membuat [atestasi Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/results-reference#who-attested-and-comments), jika endpoint mengembalikannya: ID pengguna. |
    | `delete:compliance_user_data` | Menghapus chat, file, proyek, dan artefak kode pengguna. |
    | `read:compliance_org_data` | Membaca metadata organisasi (nama, jenis, peran, dan grup) serta pengaturan efektif yang berlaku untuk organisasi di bawah organisasi induk. Juga membaca [Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/results-reference) milik organisasi: hasil saat ini dari sebagian besar kontrol keamanannya, beserta atestasi yang ditampilkan dalam respons. Daftar pengguna dan keanggotaan grup memerlukan `read:compliance_user_data`. |

    Melalui Admin API, `read:compliance_org_data` juga membaca plugin dan marketplace plugin organisasi Anda, termasuk plugin pribadi anggota beserta file-filenya. Scope ini juga membaca konektor organisasi Anda dan permintaan konektor dari anggota (dalam beta). Pembacaan ini mengidentifikasi anggota: pembacaan tersebut memuat ID pengguna, dan sebagian memuat nama dan alamat email. Lihat [Membaca plugin dan marketplace plugin](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#read-plugins-and-plugin-marketplaces) dan [Membaca konektor dan permintaan konektor](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#read-connectors-and-connector-requests).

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

## Memeriksa scope kunci Anda

Untuk memeriksa scope pada kunci yang sudah Anda miliki, gunakan salah satu sinyal berikut.

* **Prefiks kunci.** `sk-ant-admin01-` adalah kunci Admin API Console. Dari scope Compliance API, kunci ini hanya membawa `read:compliance_activities`, dan hanya jika Compliance API telah diaktifkan untuk organisasi saat kunci dibuat. Pengecualiannya adalah kunci yang dibuat saat API Safety Cases tersedia, yang juga membawa scope API tersebut. `sk-ant-api01-` adalah [kunci Admin API Enterprise](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization), dengan scope yang Anda pilih saat membuatnya. Kunci yang hanya memiliki scope Compliance API juga disebut Compliance Access Key.
* **UI pengaturan.** Untuk Compliance Access Key, buka bagian **Kunci** di halaman [pengaturan API](https://claude.ai/admin-settings/api-access) di claude.ai (**Pengaturan organisasi** > **API**). Kolom **Cakupan** mencantumkan scope setiap kunci. Kunci Admin API Console, yang tercantum di halaman [Kunci admin](https://platform.claude.com/keys/admin-keys) (`platform.claude.com/keys/admin-keys`) di Claude Console, tidak memiliki cakupan yang dapat dipilih.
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

Hapus Compliance Access Key di bagian **Kunci** pada halaman [pengaturan API](https://claude.ai/admin-settings/api-access) di claude.ai (**Pengaturan organisasi** > **API**). Hapus kunci Admin API Console dari halaman [Kunci admin](https://platform.claude.com/keys/admin-keys) (`platform.claude.com/keys/admin-keys`) di Claude Console.

Penghapusan kunci berlaku pada permintaan berikutnya: tidak ada masa tenggang. Compliance Access Key tidak kedaluwarsa dengan sendirinya.

Untuk merotasi kunci tanpa gangguan layanan:

1. Buat kunci baru dengan scope yang sama. Untuk mengganti kunci yang juga membaca organisasi lain, lihat [Kunci di bawah Centralized Management](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#keys-under-centralized-management). Kunci Admin API baru juga mendapatkan scope API Safety Cases selama API tersebut tersedia untuk organisasi Anda.
2. Perbarui integrasi Anda untuk menggunakan kunci baru.
3. Verifikasi bahwa integrasi berhasil dengan kunci baru.
4. Hapus kunci lama.

Kursor paginasi yang disimpan sebelum rotasi tetap valid: kursor dicakup ke organisasi, bukan ke kunci.

Jika Compliance Access Key atau kunci Admin API bocor, segera hapus, audit [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) untuk aktivitas `compliance_api_accessed` oleh kunci yang disusupi, dan rotasi kredensial hilir apa pun yang dapat dijangkau oleh kunci yang bocor tersebut. Teruskan `activity_types[]=compliance_api_accessed` untuk membatasi cakupan kueri, lalu di klien Anda, pertahankan aktivitas yang `actor.type`-nya adalah `api_actor` dan `actor.api_key_id`-nya cocok dengan kunci yang disusupi; lihat [Memahami objek Activity](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed#understand-the-activity-object) untuk skema actor. Panggilan kunci Admin API ke Admin API muncul di bawah jenis aktivitas lain. Untuk menemukannya, lakukan kueri tanpa filter tersebut, dan pertahankan aktivitas yang `actor.type`-nya adalah `admin_api_key_actor` dan `actor.admin_api_key_id`-nya cocok dengan kunci tersebut. ID ini memiliki prefiks yang berbeda dari `api_key_id` kunci tersebut.

Beberapa panggilan ke Compliance API tidak meninggalkan aktivitas apa pun di Activity Feed, termasuk panggilan yang berhasil. Jadi, tidak ditemukannya aktivitas `compliance_api_accessed` untuk kunci tersebut tidak menunjukkan bahwa kunci tersebut tidak digunakan.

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
