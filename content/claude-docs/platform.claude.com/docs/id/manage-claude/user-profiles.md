---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/user-profiles
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 899d574d10ef94d1d7148f90d7aa8b62818d39752483c4f9229f9cec097eb930
---

---
title: Profil pengguna
url: https://platform.claude.com/docs/id/manage-claude/user-profiles
description: Profil pengguna memungkinkan Anthropic membedakan lalu lintas pelanggan Anda tanpa mengharuskan Anda mengungkapkan informasi identitas. Dengan begitu, pembatasan atau pemblokiran dapat diterapkan pada satu profil pengguna, bukan pada seluruh organisasi Anda.
---

Saat Anda memanggil Claude API, Anthropic mengaitkan setiap permintaan dengan organisasi Anda. Jika pelanggan Anda (“pelanggan akhir”) menggunakan Claude melalui produk atau platform Anda, bahkan tanpa melihat nama Claude, permintaan mereka juga tiba di bawah organisasi Anda. Misalnya, Anda mungkin menjalankan chatbot dukungan yang digunakan oleh pengguna aplikasi Anda untuk bercakap-cakap, atau menjual kembali akses API kepada pengembang, seperti melalui gateway. Tanpa profil pengguna, penggunaan oleh satu pelanggan akhir dapat menyebabkan pembatasan atau pemblokiran pada seluruh organisasi Anda.

Profil pengguna memungkinkan Anthropic membedakan lalu lintas API setiap pelanggan akhir dari penggunaan Anda sendiri dan dari lalu lintas pelanggan akhir Anda yang lain. Dengan begitu, pembatasan atau pemblokiran dapat diterapkan pada satu profil pengguna alih-alih pada seluruh organisasi Anda. Anda tidak perlu membagikan informasi identitas tentang pelanggan akhir Anda untuk membuat atau menggunakan profil pengguna. Jika hanya perusahaan Anda sendiri yang menggunakan Claude, Anda tidak memerlukan profil pengguna.

Saat Anda membuat profil pengguna untuk pelanggan akhir, Anthropic memberi profil pengguna tersebut ID “opaque” (buram) yang tidak memuat detail apa pun yang Anda berikan. Anda mengirim ID tersebut bersama setiap permintaan yang Anda buat untuk pelanggan akhir tersebut.

Apakah Anda memerlukan profil pengguna [bergantung pada untuk siapa permintaan tersebut ditujukan](https://platform.claude.com/docs/id/manage-claude/user-profiles/how-user-profiles-work#when-to-use-it).

Untuk menyiapkan profil pengguna, Anda perlu melakukan hal berikut:

1. [Buat profil pengguna untuk setiap pelanggan akhir](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests), dan kirim ID profil pengguna tersebut pada setiap permintaan yang Anda buat untuk mereka.
2. [Periksa bahwa permintaan pelanggan akhir Anda membawa ID profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#check-your-traffic).
3. Jika Anda menawarkan “zero data retention” (retensi data nol), atau ZDR, kepada pelanggan akhir Anda dalam [penawaran promptable](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings) pada [model tertentu](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements), setujui ketentuan yang mencakup lalu lintas mereka. Kemudian, periksa pelanggan akhir mana yang memenuhi syarat dan bagi lalu lintas Anda ke dalam workspace. Anda dapat memulai langkah ini sebelum menyelesaikan langkah lainnya. Lihat [Menawarkan zero data retention kepada pelanggan akhir Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention).

Jika Anda menggunakan Claude melalui platform cloud, mulailah dengan [Menggunakan profil pengguna di platform cloud](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms). Jika Anda berencana menawarkan ZDR, tanyakan terlebih dahulu kepada tim akun Anda apakah Anda dapat melakukannya.

## Pilih jalur Anda

* [Cara kerja profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/how-user-profiles-work): jika Anda baru mengenal profil pengguna atau tidak yakin apakah Anda memerlukannya.
* [Membuat profil pengguna dan mengatribusikan permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests): jika Anda menulis kode yang membuat profil pengguna dan mengirim ID profil pengguna pada setiap permintaan.
* [Memeriksa pelanggan akhir mana yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility): jika Anda menawarkan “zero data retention” (retensi data nol), atau ZDR, kepada pelanggan akhir Anda dan perlu memeriksa mana yang memenuhi syarat.
* [Memungkinkan pelanggan akhir mengajukan permohonan zero data retention](https://platform.claude.com/docs/id/manage-claude/user-profiles/end-customer-applications): jika Anthropic memberi tahu Anda bahwa pelanggan akhir Anda mengajukan permohonan ZDR ke Anthropic, sehingga Anda tidak perlu memeriksa mereka sendiri.
* [Menawarkan zero data retention kepada pelanggan akhir Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention): jika Anda menawarkan ZDR kepada pelanggan akhir Anda dan harus menyetujui ketentuan yang mencakup lalu lintas mereka.
* [Menggunakan profil pengguna di platform cloud](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms): jika Anda menggunakan Claude melalui platform cloud.
* [Mengelola profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles): jika detail pelanggan akhir berubah atau Anthropic membatasi atau memblokir salah satu profil pengguna Anda.
* [Kirim tautan ke Verification Portal kepada pelanggan akhir](https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal): jika pelanggan akhir ingin menggunakan program Anthropic, seperti Cyber Verification Program, melalui platform Anda.
* [Menawarkan Enterprise Frontier Safeguards kepada pelanggan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms): jika Anda menyetujui ketentuan Enterprise Frontier Safeguards (EFS) dan menawarkan EFS kepada pelanggan akhir Anda.
