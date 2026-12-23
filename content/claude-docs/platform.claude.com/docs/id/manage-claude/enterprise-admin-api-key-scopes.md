---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-admin-api-key-scopes
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 3a70c2d1d1d73a098a6405a6ae1f12f4a0d2bf0166b8354f5e6e67f4084a2180
---

---
title: Scope kunci Admin API Enterprise
url: https://platform.claude.com/docs/id/manage-claude/enterprise-admin-api-key-scopes
description: Lihat apa yang diizinkan oleh scope kunci Admin API Enterprise, siapa yang dapat memilihnya, dan organisasi mana yang dijangkau oleh sebuah kunci.
---

Halaman ini mencantumkan “scope” (cakupan) yang dapat dimiliki oleh [kunci Admin API Enterprise](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization), apa yang diizinkan oleh masing-masing scope, dan siapa yang dapat memilihnya.

## Siapa yang dapat memilih scope mana

* **[Pemilik utama](https://platform.claude.com/docs/id/manage-claude/user-management#organization-roles):** Mereka dapat memilih scope apa pun.
* **Pemilik organisasi:** Mereka hanya dapat memilih scope Compliance API dan hanya pada kunci untuk organisasinya sendiri. Untuk hal lainnya, mereka perlu meminta kepada pemilik utama.

## Scope berdasarkan API

### Manajemen pengguna Admin API

* `read:members`: Menampilkan daftar dan mencari anggota serta undangan; membaca peran dan izinnya.
* `write:members`: Mengubah peran anggota, menghapus anggota, [membuat anggota keluar dari semua perangkat](https://platform.claude.com/docs/id/manage-claude/user-management#sign-a-member-out-everywhere) (beta), serta membuat dan menarik undangan.
* `read:rbac_groups`: Membaca grup dan anggotanya.
* `write:rbac_groups`: Membuat, mengganti nama, dan menghapus grup; menambahkan dan menghapus anggota grup.

Untuk endpoint yang dicakup oleh scope ini, lihat [Manajemen pengguna](https://platform.claude.com/docs/id/manage-claude/user-management).

### Tag proyek Admin API

* `read:project_tags`: Membaca tag organisasi Anda, daftar nilai setiap tag, dan tag yang ditetapkan pada setiap proyek.
* `write:project_tags`: Menambahkan nilai ke daftar tag; menetapkan atau menghapus tag pada setiap proyek.

Kedua scope berlaku pada proyek di seluruh organisasi Anda, termasuk proyek pribadi.

Admin API untuk tag proyek masih dalam tahap beta. Artikel [Track spend by cost code with project tags](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags) di Claude Help Center menjelaskan organisasi mana yang dapat menggunakan tag proyek.

Untuk endpoint yang dicakup oleh scope ini, lihat [Mengklasifikasikan penggunaan dan biaya Claude Enterprise dengan tag proyek](https://platform.claude.com/docs/id/manage-claude/project-tags).

### Admin API allowlist IP

* `read:ip_allowlist`: Membaca allowlist IP organisasi Anda.
* `write:ip_allowlist`: Membaca dan mengganti allowlist IP organisasi Anda.

[Endpoint allowlist IP](https://platform.claude.com/docs/id/manage-claude/ip-allowlist-api) masih dalam tahap beta.

### Pendaftaran Claude Academy Admin API

Dengan scope `read:academy`, sebuah kunci dapat [membaca pendaftaran Claude Academy](https://platform.claude.com/docs/id/manage-claude/academy-enrollments), termasuk alamat email anggota.

### Plugins API

* `read:plugins`: Membaca plugin dan pengaturannya, serta mengunduh file plugin.
* `write:plugins`: Mengunggah plugin dan versi, memilih versi yang disajikan kepada anggota, menghapus plugin (termasuk plugin pribadi anggota), dan mengubah pengaturan instalasi.

Untuk informasi lebih lanjut tentang apa yang diizinkan oleh setiap scope dan organisasi mana yang dibacanya, lihat [Scope Plugins API](https://platform.claude.com/docs/id/manage-claude/plugins-api#scopes).

### Connectors API

* `read:connectors`: Membaca konektor organisasi Anda, apa yang diizinkan oleh setiap peran kustom pada konektor tersebut, permintaan konektor anggota, dan blokir.
* `write:connector_requests`: Menyetujui dan menolak permintaan konektor; menetapkan dan menghapus blokir.

Connectors API masih dalam tahap beta. Untuk mengetahui apa yang dikembalikan oleh endpoint bacanya, lihat [Membaca konektor dan permintaan konektor](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#read-connectors-and-connector-requests).

### Claude Tag API

Claude Tag adalah Claude yang bekerja sebagai rekan tim di Slack. [Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles) adalah kumpulan akses bernama, seperti konektor dan repositori, yang dapat digunakan Claude di channel atau workspace Slack.

* `read:claude_tag`: Membaca Bundle dan pengaturan Slack Claude Tag.
* `write:claude_tag`: Menyiapkan dan menghapus channel; mengubah pengaturan; mengubah instruksi, repositori, plugin, kredensial, dan domain Bundle; serta melampirkan dan melepaskan Bundle.

Untuk endpoint yang dicakup oleh scope ini, lihat [Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api).

### Claude Code Managed Settings API

* `read:claude_code_managed_settings`: Membaca pengaturan berikut:

  * Apakah pengaturan terkelola Claude Code berlaku di seluruh organisasi atau per grup, serta urutan grup
  * Pengaturan setiap grup
  * Pengaturan default untuk semua orang lainnya

* `write:claude_code_managed_settings`: Melakukan perubahan berikut:

  * Mengubah apakah pengaturan terkelola Claude Code berlaku di seluruh organisasi atau per grup, dan mengubah urutan grup
  * Membuat, mengganti, dan menghapus pengaturan setiap grup
  * Menetapkan, mengganti, dan mengosongkan pengaturan default

[Claude Code Managed Settings API](https://platform.claude.com/docs/id/api/beta/organization/claude_code/managed_settings) masih dalam tahap beta. Scope ini hanya berlaku pada organisasi tempat Anda membuat kunci.

### Spend Limits API

* `read:spend_limits`: Membaca batas pengeluaran yang berlaku untuk setiap anggota; membaca permintaan kenaikan anggota.
* `write:spend_limits`: Menetapkan atau menghapus batas pengeluaran per pengguna; menyetujui atau menolak permintaan kenaikan.

Untuk endpoint yang dicakup oleh scope ini, lihat [Spend Limits API](https://platform.claude.com/docs/id/manage-claude/spend-limits-api).

### Analytics API

* `read:analytics`: Membaca laporan melalui API berikut:

  * Laporan keterlibatan, adopsi, biaya, dan penggunaan melalui [Claude Enterprise Analytics API](https://platform.claude.com/docs/id/manage-claude/analytics-api)
  * Laporan penggunaan token dan biaya melalui [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api)

### Compliance API

* `read:compliance_activities`: Membaca [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed).

* `read:compliance_user_data`: Membaca catatan berikut:

  * [Chat, file, proyek, dan artifact](https://platform.claude.com/docs/id/manage-claude/compliance-content-data)
  * [Transkrip sesi](https://platform.claude.com/docs/id/manage-claude/compliance-sessions)
  * [Pengguna organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#list-organization-users)
  * [Preferensi pengguna](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#list-user-preferences) (beta)
  * [Anggota grup](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#list-groups-and-members)

* `delete:compliance_user_data`: Menghapus chat, file, proyek, dokumen proyek, dan artifact kode, seperti dokumen Claude Docs. Menghapus chat akan menghapus artifact lain miliknya, tetapi tidak menghapus artifact kodenya. Lihat [Konten yang tersisa setelah penghapusan](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#content-that-remains-after-a-delete) di halaman Mengambil dan menghapus chat, file, dan proyek.

* `read:compliance_org_data`: Membaca catatan berikut dan memanggil endpoint berikut:

  * [Metadata organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-org-data): nama, jenis, peran, dan grup
  * Pengaturan efektif
  * [Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/results-reference)
  * Setiap endpoint `GET` Plugins API
  * Setiap endpoint `GET` [Connectors API](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#read-connectors-and-connector-requests) (beta)

Untuk endpoint yang dicakup oleh scope ini, lihat [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api). Scope ini hanya berfungsi selama Compliance API diaktifkan.

### Lintas beberapa API

* `read:org_audit`: Memanggil endpoint berikut:

  * Setiap endpoint baca manajemen pengguna Admin API
  * Setiap endpoint baca Compliance API
  * Setiap endpoint `GET` Plugins API
  * Setiap endpoint `GET` [Connectors API](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#read-connectors-and-connector-requests) (beta)
  * Endpoint baca [allowlist IP](https://platform.claude.com/docs/id/manage-claude/ip-allowlist-api) (beta)

Jika Compliance API diaktifkan, scope ini membaca chat, file, proyek, artifact, dan transkrip sesi anggota.

`read:org_audit` bersifat hanya-baca dan ditujukan untuk audit keamanan. Scope ini tidak mencakup API lain di halaman ini, seperti Spend Limits API atau API analitik.

## Scope yang bekerja bersama atau memiliki batasan

* **Scope dari beberapa API:** Satu kunci dapat memiliki scope dari beberapa API, seperti `read:analytics` dan `read:spend_limits`.
* **Scope tulis dan hapus:** Scope tulis dan hapus di halaman ini tidak mencakup endpoint baca, kecuali `write:ip_allowlist`. Untuk juga memanggil endpoint tersebut, pilih juga scope baca, seperti `read:plugins` bersama `write:plugins`.
* **Peran `managed`:** Untuk menetapkan [peran `managed`](https://platform.claude.com/docs/id/manage-claude/user-management#organization-roles) pada perubahan peran atau undangan, pilih `write:members` dan `write:rbac_groups`. Pasangan yang sama juga menetapkan grup pada undangan.
* **Atestasi Security posture:** Dengan `read:org_audit` atau dengan `read:compliance_user_data` dan `read:compliance_org_data` sekaligus, kunci juga dapat membaca siapa yang membuat [atestasi Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/results-reference#who-attested-and-comments) jika endpoint mengembalikannya untuk organisasi tersebut.

## Organisasi mana yang dijangkau oleh sebuah kunci

Sebagian besar scope hanya berlaku pada organisasi tempat Anda membuat kunci. Organisasi Claude Enterprise biasanya berada di bawah [organisasi induk](https://platform.claude.com/docs/id/manage-claude/administering-claude#which-organization-you-have), yang dapat menaungi beberapa organisasi tertaut. Kunci dengan scope Compliance API, grup, atau audit dapat menjangkau lebih jauh:

* **Scope Compliance API:** Pada kunci baru, scope ini menjangkau semua organisasi tertaut hanya jika Anda membuatnya di admin.claude.com. Lihat [Kunci di bawah Centralized Management](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#keys-under-centralized-management).
* **Scope grup (`read:rbac_groups` dan `write:rbac_groups`):** Scope ini berlaku pada grup. Grup dimiliki oleh organisasi induk, dan organisasi-organisasi tertautnya berbagi grup tersebut. Untuk mengetahui kunci mana yang dapat memiliki scope ini, lihat [Grup dan peran](https://platform.claude.com/docs/id/manage-claude/user-management#groups-and-roles) di halaman Manajemen pengguna.
* **Scope audit (`read:org_audit`):** Hanya pemilik utama yang dapat membuat kunci dengan scope ini. Kunci baru hanya menjangkau organisasi tempat Anda membuatnya. Kunci yang menjangkau semua organisasi tertaut dapat membaca Compliance API dari setiap organisasi tertaut dan Plugins API dari organisasi mana pun yang memiliki akses ke Plugins API. Lihat [Membaca organisasi lain di bawah induk yang sama](https://platform.claude.com/docs/id/manage-claude/plugins-api#reading-another-organization-under-the-same-parent) di halaman Plugins API.
