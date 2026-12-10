---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/refused-saves
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: 6d665d33e8b2365bc13dca0e3b41a72f6152d5c2044fed8e611b5c8fa010cbf0
---

---
title: Penyimpanan yang ditolak di halaman Security posture
url: https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/refused-saves
description: Pelajari mengapa halaman Security posture menolak untuk menyimpan atestasi dan apa yang harus dilakukan terlebih dahulu untuk setiap pesan.
---

Anda melihat pesan tentang komentar atestasi di halaman Security posture di claude.ai. Bagian-bagian berikut mencantumkan setiap pesan serta menjelaskan mengapa halaman menolak penyimpanan tersebut dan apa yang harus dilakukan terlebih dahulu.

## Temukan pesan Anda

Pesan-pesan ini terlihat mirip. Apa yang ditampilkan claude.ai dapat berbeda dalam susunan kata atau bahasa dari kutipan di tabel dan setelahnya. Anda dapat membedakan pesan-pesan tersebut berdasarkan isinya dan kapan pesan tersebut muncul.

| Pesan berbunyi | Kapan Anda melihatnya | Apa yang harus dilakukan terlebih dahulu |
| ----- | ----- | ----- |
| “Atestasi kontrol ini memiliki komentar yang tidak lagi ditampilkan oleh halaman ini untuk organisasi Anda” (lihat [Jika organisasi Anda tidak dapat melihat komentar](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/refused-saves#if-your-organization-cannot-see-the-comment)) | Hanya setelah Anda mengklik **Attest** di kotak dialog. Tidak ada yang muncul pada atestasi sebelum itu. | Hubungi tim akun Anthropic Anda. Jangan mencoba menyimpan lagi atau meminta anggota lain melakukannya. Jangan mencabut atestasi terlebih dahulu. |
| “Atestasi ini mungkin memiliki komentar yang tidak dapat dimuat.” (lihat [Jika komentar tidak dapat dimuat](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/refused-saves#if-a-comment-could-not-be-loaded)) | Pada atestasi dan di kotak dialog, tempat Anda tidak dapat mengklik **Attest**. | Muat ulang halaman dan coba lagi. Jangan mencabut atestasi. |

Selama Anda menunggu jawaban, tanggal berakhir atestasi tetap tiba (lihat [Setelah penyimpanan ditolak](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/refused-saves#after-a-refused-save)). Jika tanggal berakhir tiba, atestasi berhenti berlaku, dan Anthropic tetap menyimpan atestasi beserta komentarnya.

Untuk risiko diterima pada kontrol otomatis atau kontrol khusus informasi, pesan-pesan ini menggunakan kata-kata lain. Pesan tersebut menyebut “risiko diterima” sebagai pengganti “atestasi” dan “alasan” sebagai pengganti “komentar”.

Halaman juga dapat menolak penyimpanan karena penyebab lain dan dengan pesan lain. Bagian-bagian ini tidak membahasnya.

Untuk atestasi, komentar, dan tanggal berakhir, lihat [Security posture di Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview).

## Setelah penyimpanan ditolak

Halaman sengaja menolak penyimpanan ini karena penyimpanan dapat menghapus komentar yang tersembunyi dari Anda. Penolakannya sama, baik Anda memilih nilai lain maupun memperpanjang dengan nilai yang sama.

Hal berikut berlaku untuk setiap pesan ini:

* Penyimpanan yang ditolak membiarkan atestasi tetap seperti semula.
* [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) tidak mencatat aktivitas apa pun untuk penyimpanan yang ditolak.
* Jika atestasi memiliki tanggal berakhir, perpanjangan yang ditolak tidak menggeser tanggal tersebut, sehingga atestasi berhenti berlaku saat tanggal tersebut tiba. Lihat [Apa yang membuat atestasi berhenti berlaku](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview#what-ends-an-attestation).
* Tibanya tanggal berakhir tidak mengakhiri penolakan.

## Jika organisasi Anda tidak dapat melihat komentar

Hubungi tim akun Anthropic Anda. Pesan itu sendiri meminta Anda melakukan hal ini sebelum Anda mencabut atestasi.

Beberapa organisasi tidak dapat menyimpan komentar bersama atestasi karena pengaturan penanganan data seperti kunci enkripsi yang dikelola pelanggan (CMEK) atau zero data retention (ZDR). Komentar yang disimpan sebelum pengaturan tersebut diterapkan tetap tersimpan bersama atestasinya. Lihat [Apa yang disimpan Anthropic saat seseorang melakukan atestasi](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview#what-anthropic-stores-when-someone-attests).

Jangan mencoba menyimpan lagi, dan jangan meminta anggota lain untuk mencobanya:

* Halaman dapat menolak penyimpanan lagi. Memuat ulang tidak mengakhiri penolakan, dan penolakan dapat berlaku untuk setiap anggota yang dapat melakukan atestasi, termasuk Owner.
* Dalam beberapa kasus, halaman tidak menolak penyimpanan. Dalam hal itu, menyimpan atestasi lagi dapat menghapus komentar tersebut tanpa menampilkannya terlebih dahulu.

Tidak seorang pun di organisasi Anda dapat membaca komentar tersebut di halaman, di laporan yang Anda unduh darinya, atau melalui Compliance API.

<Warning>
  Mencabut atestasi akan menghapus komentar yang tersembunyi dan membuat atestasi berhenti berlaku jika atestasi tersebut masih berlaku. Penghapusan ini tidak dapat dibatalkan.
</Warning>

Mencabut atestasi mengakhiri penolakan dengan konsekuensi tersebut. Lihat [Sebelum Anda mencabut atestasi](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/refused-saves#before-you-clear-an-attestation).

## Jika komentar tidak dapat dimuat

Muat ulang halaman dan coba lagi.

<Warning>
  Jangan mencabut atestasi. Mencabut atestasi mungkin tidak mengakhiri pesan, yang kemudian masih dapat muncul di setiap atestasi. Tindakan ini juga menghapus komentar apa pun pada atestasi tersebut, dan penghapusan ini tidak dapat dibatalkan.
</Warning>

Pesan muncul di setiap atestasi, baik yang memiliki komentar maupun tidak, dan tidak bergantung pada peran Anda. Owner mungkin juga mendapatkan pesan tersebut.

Pesan ini memiliki lebih dari satu penyebab:

* Halaman tidak dapat memuat komentar untuk Anda. Memuat ulang dapat mengakhiri pesan. Anggota lain mungkin dapat memuat halaman tanpa pesan tersebut.
* Halaman tidak dapat memuat satu komentar yang tersimpan. Halaman memuat semua komentar organisasi Anda secara bersamaan, sehingga setiap anggota kemudian mendapatkan pesan tersebut. Memuat ulang mungkin tidak mengakhirinya. Halaman tidak menunjukkan komentar mana itu.

Jika pesan tetap ada setelah memuat ulang, peringatan tersebut tetap berlaku. Hubungi tim akun Anthropic Anda. Untuk membantu membedakan penyebabnya, tanyakan kepada anggota lain yang dapat melakukan atestasi apakah anggota tersebut juga mendapatkan pesan itu.

Untuk konsekuensi lain dari pencabutan atestasi, lihat [Sebelum Anda mencabut atestasi](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/refused-saves#before-you-clear-an-attestation).

## Sebelum Anda mencabut atestasi

<Warning>
  Mencabut atestasi akan menghapus komentarnya, termasuk komentar yang tidak dapat Anda lihat. Tindakan ini tidak dapat dibatalkan.
</Warning>

Pencabutan juga membuat atestasi berhenti berlaku jika atestasi tersebut masih berlaku. Setelahnya, halaman tidak selalu menawarkan cara untuk melakukan atestasi pada kontrol tersebut lagi.

Anggota yang dapat melakukan atestasi di halaman dapat mencabut atestasi. Untuk peran-perannya, lihat tabel di [Peran untuk halaman Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/roles#how-it-works).

Di detail kontrol, **Clear attestation** ada di menu tindakan di ujung baris atestasi. Beberapa atestasi memiliki tombol dengan ikon tempat sampah sebagai pengganti menu. Atestasi yang telah berhenti berlaku pada kontrol otomatis atau kontrol khusus informasi adalah salah satunya.

Halaman meminta Anda untuk mengonfirmasi. Kecuali dalam kasus setelah daftar ini, konfirmasi bergantung pada pesan yang Anda dapatkan:

* Jika organisasi Anda tidak dapat melihat komentar, konfirmasi tidak menyebutkan komentar.
* Jika komentar tidak dapat dimuat, konfirmasi menambahkan “Pencabutan juga menghapus komentar apa pun yang tidak dapat dimuat.” Untuk risiko diterima pada kontrol otomatis atau kontrol khusus informasi, konfirmasi menyebut “alasan”.

Ada satu kasus yang berbeda. Atestasi memiliki nilai Risiko diterima atau Gagal dan berada pada kontrol otomatis. Sebuah catatan pada atestasi menyatakan bahwa atestasi tidak berlaku karena pemeriksaan kontrol tersebut berhasil. Dalam kasus ini, konfirmasi tidak bergantung pada pesan yang Anda dapatkan. Konfirmasi menyatakan bahwa komentar apa pun yang disimpan bersama atestasi akan dihapus dan bahwa pencabutan tidak dapat dibatalkan. Konfirmasi tidak menambahkan kalimat tentang komentar yang tidak dapat dimuat. Untuk risiko diterima, konfirmasi menyebut “alasan” sebagai pengganti “komentar”.

Activity Feed mencatat pencabutan tersebut. Aktivitas tersebut tidak menunjukkan bahwa pencabutan itu menghapus komentar.
