---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 272a98b48b71d240b7f230374723b314e646493197f54851b5ca7c47bf6a5f61
---

---
title: Akun cloud tertaut
url: https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts
description: Tautkan akun AWS, proyek Google Cloud, atau langganan Azure ke organisasi Anthropic Anda, sehingga program yang telah disetujui untuk Anda dapat berlaku di tempat Anda menggunakan Claude.
---

Tim keamanan Anda mungkin telah disetujui untuk [Cyber Verification Program](https://support.claude.com/en/articles/14604842), salah satu program yang memberikan akses lebih kepada organisasi yang disetujui. Jika tim tersebut memanggil Claude dari akun AWS, Anthropic tidak dapat mengetahui bahwa akun tersebut milik Anda. “Linked cloud account” (akun cloud tertaut) adalah akun AWS, proyek Google Cloud, atau langganan Azure yang telah Anda buktikan bahwa Anda adalah adminnya, sehingga program organisasi Anda dapat berlaku di sana.

## Kapan menggunakan akun cloud tertaut

Gunakan akun cloud tertaut ketika Anda:

* Menggunakan Claude melalui AWS, Google Cloud, atau Microsoft Azure, dan ingin program Anthropic berlaku di sana
* Mulai menggunakan Claude di akun, proyek, atau langganan lain yang memerlukan program yang sama
* Mengirim ID [profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles) dari Claude Models on Google Cloud (Google managed) atau Amazon Bedrock

Tautkan dengan cara lain dalam dua kasus:

* Jika pelanggan Anda sendiri menggunakan Claude melalui produk Anda di Claude di Microsoft Foundry, jangan menautkan langganan Azure sendiri. Sebagai gantinya, tim akun Anthropic Anda yang menautkan organisasi Foundry Anda. Untuk informasi tentang apa yang perlu dikirimkan kepada mereka, lihat [Jika Anda menggunakan Microsoft Foundry](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#microsoft-foundry) di Menggunakan profil pengguna di platform cloud.
* Untuk mendapatkan Enterprise Frontier Safeguards (EFS) atau zero data retention (ZDR) di Amazon Bedrock, mulailah penautan dari AWS. Untuk EFS, ikuti [Enterprise Frontier Safeguards di Amazon Bedrock](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock). Untuk ZDR bagi pelanggan akhir Anda, ikuti [Menyiapkan ZDR untuk pelanggan akhir Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention?cloud=aws_bedrock#set-up-zdr). Untuk ZDR bagi penggunaan perusahaan Anda sendiri, tanyakan kepada tim akun Anda cara memulainya.

## Cara kerja akun cloud tertaut

Anda memasukkan ID akun di Verification Portal, tempat organisasi mengajukan permintaan untuk program Anthropic. Seorang admin akun menjalankan penyiapan singkat di cloud Anda, dan portal memeriksa hasilnya. Hanya admin akun tersebut yang dapat menjalankan penyiapan, sehingga tautan tersebut menunjukkan kepada Anthropic bahwa akun tersebut milik Anda.

Tautan bukanlah persetujuan. Organisasi Anda tetap memerlukan persetujuan untuk setiap program, dan beberapa program memiliki tingkat akses yang Anda aktifkan untuk setiap akun. Program yang telah disetujui untuk Anda dapat berlaku setelah akun ditautkan, jadi tautkan hanya akun yang seharusnya memilikinya.

<CardGroup cols={1}>
  <Card title="Menautkan akun cloud" icon="rocket" href="https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/setup">
    Berakhir dengan akun yang ditampilkan sebagai Linked (Tertaut) di Verification Portal
  </Card>
</CardGroup>

## Aktifkan akses program untuk akun tertaut

Cyber Verification Program memiliki tingkat akses yang Anda aktifkan untuk setiap akun AWS atau proyek Google Cloud yang ditautkan. Setelah organisasi Anda disetujui, aktifkan tingkat akses tersebut di bawah **Access on linked accounts** (Akses pada akun tertaut) di halaman program di portal. Portal dapat meminta detail penagihan terlebih dahulu, dan perubahan dapat memerlukan waktu untuk mencapai akun.

Untuk mengetahui apa yang diperlukan setiap platform, lihat [Apa yang harus dilakukan setelah Anda disetujui](https://support.claude.com/en/articles/14604842-cyber-verification-program#h_f043681e51) di Claude Help Center. Dengan EFS, baca [Gunakan Cyber Verification Program dengan Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program) terlebih dahulu, karena beberapa platform memerlukan langkah yang berbeda.

## Segarkan akun tertaut

Anda mungkin menyiapkan Claude Models on Google Cloud (Anthropic managed) atau Claude Platform on AWS setelah Anda menautkan akun. Penyegaran memverifikasi akun tersebut lagi dan menautkan organisasi Claude Platform barunya ke organisasi Anda.

Anda tidak dapat membatalkan tautan tersebut sendiri, jadi terlebih dahulu [periksa alasan untuk menunggu](https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/setup#check-first), seperti yang Anda lakukan sebelum menautkan akun.

Untuk menyegarkan, buka akun di halaman **Linked accounts** (Akun tertaut) portal dan klik **Refresh** (Segarkan). Hanya akun AWS atau proyek Google Cloud yang Anda tautkan dengan langkah-langkah di [Menautkan akun cloud](https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/setup) yang memiliki tombol tersebut.

## Pertimbangan

Sebelum Anda menautkan akun cloud, rencanakan hal-hal berikut:

* **Retensi data:** Hubungi tim akun Anthropic Anda terlebih dahulu jika akun tersebut sudah memiliki ZDR atau pengecualian retensi data, atau jika Anda menawarkan ZDR kepada pelanggan akhir. Penyiapan dimulai dengan langkah untuk [memeriksa alasan untuk menunggu](https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/setup#check-first).
* **Pembatalan penautan:** Hanya Anthropic yang dapat membatalkan penautan akun atau memindahkannya ke organisasi lain, seperti yang dijelaskan di [Hapus akses atau batalkan penautan akun](https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/setup#remove-access).
* **Ketersediaan program:** Tautan tidak dapat membuat program berfungsi di platform yang tidak menawarkannya. Claude Help Center mencantumkan [platform yang menawarkan Cyber Verification Program](https://support.claude.com/en/articles/14604842-cyber-verification-program#h_fd157f3bb1).
* **Akses ke cloud Anda:** Ketika Anda [memberikan akses verifikasi](https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/setup#grant-verification-access), Anthropic mendapatkan akses baca yang berbeda-beda menurut cloud. Anda dapat menghapusnya nanti.
* **Batas:** Sebuah akun dapat ditautkan ke satu organisasi pada satu waktu. Secara default, Anda dapat menautkan 10 akun di setiap cloud, dan organisasi yang ditautkan bersama di portal berbagi batas tersebut. Setelah itu, portal menampilkan [“Account limit reached”](https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/troubleshooting#account-limit-reached) (Batas akun tercapai).

## Ketersediaan

Tautan mencakup platform berikut di akun tersebut:

| Apa yang Anda tautkan | Platform yang dicakup oleh tautan |
| ----- | ----- |
| Akun AWS | Amazon Bedrock dan Claude Platform on AWS |
| Proyek Google Cloud | Claude Models on Google Cloud (Anthropic managed) dan Claude Models on Google Cloud (Google managed) |
| Langganan Azure | Claude di Microsoft Foundry |

## Selengkapnya tentang akun cloud tertaut

<CardGroup cols={2}>
  <Card title="Menautkan akun cloud" icon="settings" href="https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/setup">
    Identifikasi akun, berikan akses verifikasi, dan lakukan verifikasi
  </Card>

  <Card title="Pemecahan masalah akun cloud tertaut" icon="wrench" href="https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/troubleshooting">
    Cocokkan apa yang Anda lihat di portal dengan perbaikannya
  </Card>
</CardGroup>
