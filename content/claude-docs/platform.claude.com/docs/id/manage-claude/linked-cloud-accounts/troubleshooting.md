---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/troubleshooting
fetched_at: 2026-12-19T02:10:55.234426Z
sha256: 2a52f866d2e1fc711c6ed1d3e309737720481071f3a2491c6c6340a690af05be
---

---
title: Pemecahan masalah akun cloud tertaut
url: https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/troubleshooting
description: Perbaiki akun AWS, proyek Google Cloud, atau langganan Azure yang tidak dapat diverifikasi atau ditautkan di Verification Portal.
---

Temukan apa yang Anda lihat di Verification Portal, atau di cloud Anda, saat Anda [menautkan akun cloud](https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/setup).

## Portal menampilkan “Couldn’t verify access” (Tidak dapat memverifikasi akses) saat Anda menautkan

Tunggu satu menit, lalu klik **Try again** (Coba lagi). Cloud Anda dapat memerlukan waktu selama itu untuk menerapkan penyiapan.

Jika verifikasi masih gagal, periksa satu per satu kemungkinan penyebab yang dicantumkan portal di bawah pesan tersebut. Untuk melihat penyiapan lagi, klik **Back to instructions** (Kembali ke instruksi). Jika tidak ada penyebab dari portal yang sesuai, periksa hal-hal berikut:

* **AWS:** Tanyakan kepada admin AWS Anda apakah ada “resource control policy” (kebijakan kontrol sumber daya) yang mencegah principal di luar organisasi AWS Anda mengambil alih peran.
* **Microsoft Azure:** Jika seseorang memberikan peran Reader kepada aplikasi Anthropic dengan cara lain, misalnya di portal Azure, hapus penetapan peran tersebut. Kemudian, minta pemilik langganan menjalankan kembali perintah kedua dari dua perintah Verification Portal.

## Status bukan Linked (Tertaut)

Buka akun dari halaman **Linked accounts** (Akun tertaut), lalu ikuti sesuai statusnya:

| Status | Yang harus dilakukan |
| ----- | ----- |
| **Waiting for verification** (Menunggu verifikasi) | Klik **Continue verification** (Lanjutkan verifikasi). Akun belum ditautkan. |
| **Verification failed** (Verifikasi gagal) | Klik **Retry verification** (Coba ulang verifikasi). Akun belum ditautkan. |
| **In progress** (Sedang berlangsung) | Tunggu. Akun sudah ditautkan, dan Anthropic masih membagikan profil pengguna Anda yang sudah ada ke akun tersebut. |
| **Taking longer than expected** (Memakan waktu lebih lama dari perkiraan) | Akun sudah ditautkan, tetapi pembagian profil pengguna Anda yang sudah ada ke akun tersebut terhenti. Jika status tetap seperti itu, hubungi tim akun Anda atau [dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support). |

Hingga verifikasi berhasil, upaya tersebut hanya disimpan di browser Anda, sehingga admin lain melihat akun tersebut sebagai belum ditautkan.

## Perintah Google Cloud menampilkan “do not belong to a permitted customer”

Minta admin organisasi Google Cloud Anda untuk mengizinkan proyek ini memberikan peran kepada akun layanan verifier Anthropic yang namanya tercantum dalam perintah tersebut. Kemudian, jalankan perintah itu lagi. Jika kebijakan Anda hanya dapat mengizinkan seluruh organisasi, minta ID yang perlu diizinkan kepada tim akun Anthropic Anda.

“Domain-restricted sharing policy” (kebijakan berbagi terbatas domain) hanya mengizinkan pemberian IAM kepada anggota organisasi Anda, dan perubahan pada kebijakan tersebut dapat memerlukan waktu hingga 15 menit untuk diterapkan. Error tersebut juga dapat menampilkan “not in permitted organization”.

## Portal menampilkan “This account is already linked somewhere else” (Akun ini sudah ditautkan di tempat lain)

Periksa apakah salah satu organisasi Anda yang lain memegang tautan tersebut. Untuk memindahkan akun, hubungi tim akun Anda atau [dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support). Sebuah akun hanya dapat ditautkan di satu tempat dalam satu waktu, jadi mencoba lagi tidak akan membantu.

## Portal memverifikasi langganan Azure tetapi tidak menautkannya

Biarkan penyiapan di Azure apa adanya, karena akses sudah diverifikasi. Jika pelanggan Anda sendiri menggunakan Claude melalui produk Anda, jangan menautkan lagi. Hubungi tim akun Anda, dan lihat [Jika Anda menggunakan Microsoft Foundry](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#microsoft-foundry) untuk mengetahui apa yang perlu dikirimkan kepada mereka. Jika tidak, ikuti sesuai pesannya:

| Pesan | Yang harus dilakukan |
| ----- | ----- |
| “No Claude usage found in Microsoft Foundry for this subscription” (Tidak ditemukan penggunaan Claude di Microsoft Foundry untuk langganan ini) | Pastikan Anda menggunakan Claude di langganan ini. Jika tidak ada model Claude yang di-deploy di sana, deploy satu model dan tautkan lagi. Jika tidak, hubungi tim akun Anda. |
| “Claude usage in this subscription is already linked somewhere else” (Penggunaan Claude di langganan ini sudah ditautkan di tempat lain) | Tautkan langganan sekali lagi. Jika Anda mendapatkan pesan yang sama, hubungi tim akun Anda. |
| “This subscription couldn’t be linked” (Langganan ini tidak dapat ditautkan) | Hubungi tim akun Anda, dan berikan ID langganan kepada mereka. |

## Portal menampilkan “Account limit reached” (Batas akun tercapai)

Hubungi tim akun Anda atau [dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support) untuk menautkan lebih banyak akun. Organisasi Anda sudah memiliki jumlah akun maksimum yang dapat ditautkan di cloud yang Anda pilih.

## Portal menampilkan “Admin access needed” (Diperlukan akses admin)

Pastikan Anda masuk ke organisasi yang ingin Anda gunakan untuk menautkan. Jika tidak, [buka portal di organisasi yang tepat](https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/setup#open-the-portal). Jika ya, dan Anda memiliki [peran yang dapat menautkan akun](https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/setup#before-you-begin), klik **Try again**. Jika tidak, minta seseorang yang memiliki peran tersebut untuk menautkan akun.

## Portal menampilkan “You have view-only access here” (Anda hanya memiliki akses lihat di sini)

Minta seseorang yang menjadi admin di semua organisasi yang ditautkan ke organisasi Anda di portal untuk menautkan akun, atau hubungi [dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support). Halaman tersebut tidak memiliki tombol **Link account** (Tautkan akun) untuk Anda. Jangan beralih ke organisasi lain untuk mendapatkan tombol tersebut, karena Anda tidak dapat memindahkan tautan setelahnya.

## Penyegaran menampilkan “Couldn’t verify access” (Tidak dapat memverifikasi akses)

Saat Anda [menyegarkan akun tertaut](https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts#refresh-a-linked-account) dan mendapatkan pesan ini, berikan akses lagi:

1. Di halaman **Linked accounts**, klik **Link account** dan masukkan akun yang sama. Untuk proyek Google Cloud, masukkan ID proyek, bukan nomor yang dicantumkan di halaman tersebut.
2. Jalankan penyiapan yang ditampilkan portal, klik **I’ve granted access** (Saya telah memberikan akses), lalu klik **Verify** (Verifikasi).

Akses tersebut mungkin telah dihapus, disiapkan dengan cara yang tidak lagi diterima portal, atau tidak pernah disiapkan. Sementara itu, akun tetap ditautkan. Jika portal menampilkan “Account limit reached” (Batas akun tercapai) saat Anda mengklik **Berikutnya**, hubungi [dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support) dan sampaikan bahwa akun tersebut sudah ditautkan.

## Penyegaran tidak menautkan organisasi Claude Platform

Ikuti sesuai pesannya:

| Pesan | Yang harus dilakukan |
| ----- | ----- |
| “No Claude Platform organization was found for this account” (Tidak ditemukan organisasi Claude Platform untuk akun ini) | Jika Anda baru saja membuat organisasi tersebut, klik **Refresh** (Segarkan) lagi dalam beberapa menit. |
| “The Claude Platform organization on this account is already managed under another Verification Portal profile” (Organisasi Claude Platform di akun ini sudah dikelola di bawah profil Verification Portal lain) | Masuk sebagai admin organisasi tersebut, atau hubungi [dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support). |

## Dapatkan bantuan lebih lanjut

Hubungi tim akun Anthropic Anda atau [dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support). Sertakan nama organisasi Anda, ID akun, dan pesan persis yang Anda dapatkan.

## Selengkapnya tentang akun cloud tertaut

<CardGroup cols={2}>
  <Card title="Akun cloud tertaut" icon="link" href="https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts">
    Putuskan apakah akan menautkan, dan aktifkan akses program
  </Card>

  <Card title="Menautkan akun cloud" icon="settings" href="https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/setup">
    Identifikasi akun, berikan akses verifikasi, dan lakukan verifikasi
  </Card>
</CardGroup>
