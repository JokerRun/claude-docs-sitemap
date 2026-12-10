---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/roles
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: 9c4ced0387791ff143a2194f8c28344f1229295af56ff0ad910302bbd74205a4
---

---
title: Peran untuk halaman Security posture
url: https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/roles
description: Pelajari apa yang dapat dilakukan anggota dengan setiap peran di halaman Security posture serta siapa yang dapat membaca, mengubah, dan menghapus komentarnya.
---

Anda mungkin ingin seorang anggota organisasi Anda melakukan atestasi di halaman Security posture di claude.ai tanpa menjadikan anggota tersebut Owner. Peran kustom dapat melakukannya.

Peran seorang anggota menentukan apakah anggota tersebut dapat melihat halaman, melakukan atestasi di halaman tersebut, atau menonaktifkan dan mengaktifkannya. Peran seorang anggota tidak mengubah komentar mana yang ditampilkan halaman kepada anggota tersebut. Untuk kontrol, atestasi, komentar, dan tanggal berakhir, lihat [Security posture di Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview).

Gunakan tabel di [Cara kerjanya](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/roles#how-it-works) untuk memilih peran bagi seorang anggota. Suatu peran memberikan akses ke halaman hanya jika Security posture tersedia untuk organisasi Anda. Lihat [Ketersediaan Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview#availability).

Halaman tersebut berada di [claude.ai > Pengaturan organisasi > Security posture](https://claude.ai/admin-settings/security-center). Item sidebar-nya adalah **Security posture**, dan halaman yang dibukanya berjudul **Security Center**.

## Cara kerjanya

Anda dapat mengizinkan seorang anggota melakukan atestasi di halaman tanpa mengizinkan anggota tersebut menonaktifkan halaman. Apa yang dapat dilakukan anggota di halaman bergantung pada asal akses anggota tersebut.

Anda menyiapkan peran kustom di [claude.ai > Pengaturan organisasi > Roles](https://claude.ai/admin-settings/roles) dan menetapkannya ke grup di sana. Jika peran kustom di sana memiliki baris **Security posture** pada tab **Admin permissions**, baris tersebut dapat memberikan akses ke halaman kepada peran kustom. Peran kustom memberikan akses ke halaman hanya kepada anggota yang jenis perannya di halaman Anggota adalah **Kustom**. Bagi anggota dengan jenis peran lain, seperti **Pengguna** atau **Admin**, peran kustom tidak memberikan akses ke halaman.

Baris **Security posture** tidak tersedia di organisasi yang menggunakan [paket Enterprise siap HIPAA](https://support.claude.com/en/articles/13296973-hipaa-ready-enterprise-plans).

Nama-nama berikut berasal dari tab **Admin permissions**:

* **Owner access** adalah sebuah baris pada tab tersebut.
* **Dapat melihat** dan **Can manage** adalah pengaturan di baris **Security posture** pada tab tersebut.

Untuk setiap sumber akses anggota, tabel berikut menunjukkan apa yang dapat dilakukan anggota di halaman. Empat kolom terakhir menunjukkan apakah anggota dapat melihat halaman, melakukan atestasi di halaman tersebut, mencabut atestasi, serta menonaktifkan dan mengaktifkan halaman. Jika lebih dari satu baris sesuai untuk seorang anggota, baris pertama di antara baris-baris tersebut yang berlaku.

| Akses berasal dari | Melihat | Atestasi | Mencabut | Menonaktifkan dan mengaktifkan |
| ----- | ----- | ----- | ----- | ----- |
| **Owner**, **Pemilik utama**, atau peran kustom dengan **Owner access** | Ya | Ya | Ya | Ya |
| **Can manage** | Ya | Ya | Ya | Tidak |
| **Dapat melihat** | Ya | Tidak | Tidak | Tidak |

Apa pun yang memberikan akses kepada anggota, anggota tersebut harus memegang peran itu di organisasi Anda, bukan di [organisasi induk](https://platform.claude.com/docs/id/manage-claude/compliance-api#how-the-compliance-api-works) organisasi tersebut.

Anggota yang perannya tidak memberikan akses apa pun di atas tidak dapat melihat halaman.

Jika peran kustom tidak memiliki baris **Security posture**, hanya peran-peran berikut yang memberikan akses ke halaman: **Owner**, **Pemilik utama**, dan peran kustom dengan **Owner access**.

Saat Compliance API menjawab panggilan, API tersebut tidak memeriksa akses anggota mana pun ke halaman. Lihat [Security posture di Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview).

## Menonaktifkan dan mengaktifkan halaman

<Warning>
  Setelah Anda menonaktifkan halaman, endpoint Security posture pada Compliance API mengembalikan 404 untuk organisasi Anda hingga halaman tersebut diaktifkan. Lihat [Ketersediaan Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview#availability).
</Warning>

**Turn off Security Center** berada di menu tindakan di ujung baris header halaman.

Selama halaman dinonaktifkan, setiap anggota yang dapat melihat halaman tidak mendapatkan hasil apa pun dan melihat **Security Center is off**. Selebihnya bergantung pada anggota:

* Anggota yang dapat menonaktifkan dan mengaktifkan halaman juga melihat tombol **Turn on**.
* Anggota yang aksesnya ke halaman hanya berasal dari baris **Security posture** tidak mendapatkan tombol **Turn on**. Sebuah pemberitahuan memberi tahu anggota tersebut agar meminta pemilik organisasi mengaktifkan halaman.

Meskipun pemberitahuan menyebut pemilik organisasi, Pemilik utama atau anggota yang peran kustomnya memiliki **Owner access** juga dapat mengaktifkan halaman.

## Siapa yang dapat membaca, mengubah, dan menghapus komentar

Anggota dengan **Dapat melihat** atau **Can manage** melihat setiap komentar yang ditampilkan halaman kepada Owner, termasuk:

* Komentar yang disimpan oleh anggota lain
* Komentar apa pun yang disimpan sebelum anggota tersebut mendapatkan akses ke halaman
* Apa yang disebut halaman sebagai “reasons”: komentar pada risiko diterima untuk kontrol otomatis atau kontrol khusus informasi

Saat Anda memberikan **Dapat melihat** atau **Can manage** kepada seorang anggota, Anda memberikan akses kepada anggota tersebut ke semua komentar ini.

Anggota dengan **Can manage** juga dapat mengganti dan menghapus komentar, termasuk komentar yang disimpan oleh anggota lain. Lihat [Apa yang disimpan Anthropic saat seseorang melakukan atestasi](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview#what-anthropic-stores-when-someone-attests).

<Warning>
  Mencabut atestasi akan menghapus komentarnya, siapa pun yang mencabutnya. Penghapusan ini tidak dapat dibatalkan. Untuk konsekuensi lain dari pencabutan atestasi, lihat [Sebelum Anda mencabut atestasi](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/refused-saves#before-you-clear-an-attestation).
</Warning>

Halaman dapat menolak untuk menyimpan atestasi karena komentarnya. Peran tidak memengaruhi penolakan ini, sehingga penolakan tersebut juga berlaku untuk Owner. Lihat [Penyimpanan yang ditolak di halaman Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/refused-saves).
