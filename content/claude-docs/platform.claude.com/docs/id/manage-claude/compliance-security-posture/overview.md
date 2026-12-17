---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 8f9103d4481c7a28fbfbd1e6af86a0dcc8187c5de15ce29fc1db87b4773b03bc
---

---
title: Security posture di Compliance API
url: https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview
description: Pahami apa yang diungkapkan Compliance API tentang halaman Security posture (Security Center) di claude.ai, dan dari mana harus memulai.
---

<Note>
  Untuk mengaktifkan Compliance API, lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access).
</Note>

Halaman **Security posture** di **Pengaturan organisasi** claude.ai membandingkan pengaturan Claude organisasi Anda dengan kontrol keamanan yang direkomendasikan Anthropic. Melalui Compliance API, alat keamanan Anda dapat membaca perubahan yang dicatat halaman tersebut. Alat tersebut juga dapat membaca hasil saat ini. Security posture melaporkan pengaturan Anda dan tidak mengubahnya. Item sidebar-nya adalah **Security posture**, dan halaman yang dibukanya berjudul **Security Center**.

## Pilih jalur Anda

Untuk memasukkan perubahan di halaman ke sistem security information and event management (SIEM) Anda, mulailah dengan [Mengirim peristiwa Security posture ke SIEM Anda](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/send-events). Jika Anda sudah menyerap seluruh Activity Feed, Anda sudah memilikinya; periksa dua hal di bagian [Jika Anda sudah menyerap seluruh feed](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/send-events#if-you-already-ingest-the-full-feed).

* Untuk memberikan peringatan atas perubahan berisiko, lihat [Mendeteksi perubahan pada Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/detect-changes).
* Untuk menormalkan ke Open Cybersecurity Schema Framework (OCSF), lihat [Memetakan peristiwa Security posture ke OCSF](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/ocsf-mapping).
* Untuk menemukan siapa yang menerima risiko mana, kapan, dan sampai kapan, lihat [Referensi peristiwa Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/events-reference); untuk risiko yang berlaku, lihat [Hasil saat ini](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview#current-results).

Untuk bekerja dengan hasil saat ini dari endpoint, gunakan halaman-halaman berikut:

* Untuk dasbor, lihat [Referensi hasil Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/results-reference).
* Untuk memverifikasi peristiwa yang tersimpan, lihat [Mencocokkan peristiwa Security posture yang tersimpan dengan hasil saat ini](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/check-events-against-results).
* Jika endpoint dan halaman tidak sesuai, lihat [Bagaimana atestasi ditampilkan dalam respons](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/results-reference#how-an-attestation-shows-in-the-response).

Untuk bantuan terkait halaman Security posture itu sendiri, gunakan halaman-halaman berikut:

* Untuk mengetahui siapa yang dapat melihat halaman Security posture, melakukan atestasi di halaman tersebut, atau menonaktifkan dan mengaktifkannya, lihat [Peran untuk halaman Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/roles).
* Jika halaman Security posture menolak untuk menyimpan atestasi karena komentarnya, lihat [Penyimpanan yang ditolak di halaman Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/refused-saves).
* Untuk mengetahui berapa lama Anthropic menyimpan atestasi dan bagaimana atestasi tersebut dienkripsi, lihat [Retensi dan enkripsi atestasi](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/attestation-retention).

Untuk memahami datanya, baca terus.

## Apa yang dievaluasi Security posture

Security posture mengevaluasi daftar kontrol, dan memberikan hasil untuk masing-masing kontrol.

### Kontrol

Kontrol adalah satu pengaturan atau praktik yang direkomendasikan, seperti single sign-on. Setiap kontrol memiliki nama tampilan dan pengidentifikasi. Pengidentifikasi tersebut sama untuk setiap organisasi. Kontrol juga dapat memiliki nilai saat ini (`current_value`) dan nilai yang direkomendasikan (`desired_state`). Ada tiga jenis kontrol:

| Jenis | Apa yang menentukan hasilnya | Contoh |
| ----- | ----- | ----- |
| Kontrol otomatis | Pemeriksaan otomatis atas nilai saat ini terhadap nilai yang direkomendasikan, kecuali ada atestasi yang berlaku. | `sso_enabled` |
| Kontrol manual | Seseorang, karena Anthropic tidak dapat membaca pengaturan tersebut, misalnya ketika pengaturan itu berada di konsol vendor lain. | `oauth_conditional_access` |
| Kontrol khusus informasi | Tidak ada: tidak ada nilai yang direkomendasikan, sehingga kontrol dilaporkan dan tidak diberi hasil. | `allowed_invite_domains` |

### Atestasi

Atestasi adalah pernyataan tercatat dari seseorang tentang posisi organisasi terhadap suatu kontrol; atestasi bukan hasil pemeriksaan. Sebagian besar kontrol dapat memiliki atestasi, termasuk kontrol otomatis, apa pun hasil pemeriksaannya. Atestasi memiliki salah satu dari tiga nilai:

* Selesai (`completed`): kontrol sudah diterapkan.
* Risiko diterima (`accepted_risk`): kontrol tidak diterapkan, dan organisasi menerima risikonya.
* Gagal (`control_failed`): kontrol tidak diterapkan.

Seseorang yang dapat melakukan atestasi melakukannya di halaman. API membaca atestasi dan tidak dapat membuatnya. Halaman dapat mengajukan pertanyaan ketika seseorang melakukan atestasi, dan terkadang mewajibkan jawaban. Halaman menyimpan jawaban tersebut bersama atestasi sebagai komentar atestasi tersebut, paling banyak 2.000 karakter (lihat [Retensi dan enkripsi atestasi](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/attestation-retention)). Aktivitas di Activity Feed tidak pernah menyertakan komentar tersebut atau menunjukkan bahwa komentar tersebut ada. Endpoint juga tidak mengembalikan komentar.

Untuk mengetahui siapa yang dapat melakukan atestasi, lihat [Peran untuk halaman Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/roles).

Saat seseorang menyimpan atestasi, Security posture memberi atestasi tersebut tanggal berakhir yang jatuh 90 hari setelah penyimpanan. Jika orang tersebut memilih untuk menyimpan atestasi tanpa tanggal berakhir, atestasi tersebut tidak memiliki tanggal berakhir.

### Hasil

Setiap kontrol memiliki salah satu dari empat hasil.

| Hasil | Arti |
| ----- | ----- |
| Lulus (`passed`) | Memenuhi nilai yang direkomendasikan, atau atestasi Selesai atau Risiko diterima sedang berlaku. |
| Gagal (`failed`) | Tidak memenuhi nilai yang direkomendasikan, atau diatestasi sebagai Gagal (`control_failed`). |
| Belum diatestasi (`not_attested`) | Kontrol manual tanpa atestasi yang berlaku. |
| Deskriptif (`descriptive`) | Tidak diberi hasil, bahkan ketika diatestasi; mencakup kontrol khusus informasi serta kontrol yang tidak relevan atau tidak dapat dibaca. |

Risiko diterima yang berlaku dihitung sebagai Lulus pada kontrol otomatis atau manual, meskipun kontrol tersebut tidak diterapkan. Dalam respons, kontrol otomatis yang [diatestasi sebagai Selesai selama pemeriksaannya tidak berhasil](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/results-reference#how-an-attestation-shows-in-the-response) bernilai `failed`.

### Apa yang membuat atestasi berhenti berlaku

Atestasi tetap berlaku sampai salah satu dari tiga hal berikut terjadi:

* Seseorang mencabut atau mengubahnya.
* Tanggal berakhirnya (`review_date`) tiba.
* Pada kontrol otomatis atau kontrol khusus informasi, nilai saat ini berubah, atau, untuk risiko diterima pada beberapa kontrol otomatis, pemeriksaan otomatis berhasil.

Tanpa atestasi yang berlaku, hasil kontrol otomatis mengikuti pemeriksaannya, dan kontrol manual bernilai Belum diatestasi.

## Perubahan dari waktu ke waktu: Activity Feed

Activity Feed menjawab apa yang berubah, kapan, dan siapa yang mengubahnya. Feed mencatat aktivitas ketika seseorang melakukan atestasi pada kontrol, mengubah atestasi, atau mencabutnya, dan terkadang ketika atestasi berhenti berlaku secara otomatis.

Judul halaman-halaman ini menyebut aktivitas tersebut sebagai peristiwa. Membacanya memerlukan scope `read:compliance_activities` atau `read:org_audit`. [Referensi peristiwa Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/events-reference) mencantumkan field-nya. Untuk mengumpulkannya, lihat [Mengirim peristiwa Security posture ke SIEM Anda](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/send-events).

## Hasil saat ini: endpoint

Endpoint menjawab apa hasil suatu kontrol pada saat permintaan dibuat. Gunakan endpoint untuk membuat laporan di seluruh organisasi di bawah [organisasi induk](https://platform.claude.com/docs/id/manage-claude/compliance-api#how-the-compliance-api-works) Anda. Setiap panggilan membaca satu organisasi dan tidak mengembalikan riwayat. Untuk setiap kontrol yang dicantumkannya, respons memberikan `id`, `display_name`, dan hasilnya dalam `rating`, menggunakan pengidentifikasi dalam [tabel hasil](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview#results).

Memanggilnya memerlukan scope `read:compliance_org_data` atau `read:org_audit`.

Halaman, endpoint, dan feed tidak selalu menampilkan hal yang sama, karena respons tidak menyertakan sebagian kontrol dan sebagian atestasi. Lihat [Bagaimana atestasi ditampilkan dalam respons](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/results-reference#how-an-attestation-shows-in-the-response) dan [Mencocokkan peristiwa Security posture yang tersimpan dengan hasil saat ini](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/check-events-against-results).

## Ketersediaan

**Jika organisasi Anda menggunakan Claude Enterprise, Security posture tersedia untuknya, dan organisasi induknya telah mengaktifkan Compliance API,** Activity Feed mencatat aktivitas atestasi untuk organisasi tersebut, dan endpoint mengembalikan hasil organisasi Anda.

Anda juga memerlukan Compliance Access Key dengan scope yang sesuai. Halaman-halaman ini mengasumsikan Anda telah membaca [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access) dan [Mengkueri Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed).

**Jika organisasi Anda menggunakan paket lain, atau merupakan organisasi Claude Console,** Activity Feed tidak mencatat aktivitas Security posture untuknya, dan endpoint mengembalikan 404.

**Jika halaman Security posture telah dinonaktifkan untuk organisasi Anda,** endpoint mengembalikan 404 untuk organisasi Anda hingga halaman tersebut diaktifkan. Bahkan kunci untuk organisasi induk pun mendapatkan 404 tersebut.

Untuk mengetahui siapa yang dapat mengaktifkan halaman Security posture, lihat [Peran untuk halaman Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/roles).

Untuk beberapa organisasi, endpoint mengembalikan 404 meskipun ketiga kondisi tersebut terpenuhi dan halaman tidak dinonaktifkan.

## Siapa yang dapat melihat siapa yang melakukan atestasi

Setiap aktivitas atestasi yang disebabkan oleh seseorang mencatat ID pengguna orang tersebut, alamat emailnya pada saat itu, serta alamat IP dan user agent permintaan. Kunci mana pun yang mencakup organisasi dan memiliki `read:compliance_activities` atau `read:org_audit` dapat membacanya, bahkan setelah orang tersebut meninggalkan organisasi atau akunnya telah dihapus. Menghapus organisasi tidak menghapus aktivitas-aktivitas ini dari Activity Feed, yang menyimpan aktivitas selama 6 tahun. Kunci milik organisasi itu sendiri berhenti berfungsi saat organisasi tersebut dihapus.

Kunci mana pun yang memiliki `read:compliance_org_data` dan `read:compliance_user_data` sekaligus, atau `read:org_audit`, dapat membaca, di `attested_by` pada endpoint, ID pengguna orang yang melakukan atestasi, jika endpoint mengembalikannya, bahkan untuk atestasi yang dibuat sebelum Anda memiliki akses.

Nilai-nilai ini adalah data pribadi; salinan Anda tetap ada lebih lama daripada keanggotaan orang tersebut. Sebelum Anda mengumpulkan data ini, beri tahu orang-orang yang melakukan atestasi.

## Apa yang disimpan Anthropic saat seseorang melakukan atestasi

Anthropic menyimpan atestasi terbaru suatu kontrol dan komentar apa pun yang disimpan bersamanya. Anthropic tetap menyimpan atestasi meskipun organisasi Anda menggunakan kunci enkripsi yang dikelola pelanggan, zero data retention untuk Claude Code, atau paket Enterprise siap HIPAA. Untuk retensi, enkripsi, dan batasan dalam menyimpan komentar, lihat [Retensi dan enkripsi atestasi](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/attestation-retention).
