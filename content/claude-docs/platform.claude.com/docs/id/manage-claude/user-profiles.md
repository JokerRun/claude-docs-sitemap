---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/user-profiles
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: 2e28e7526f4797aa5f107afcc28913d6d4b9f1877ff3741a88f0de9281f5f486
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

Jika Anda menggunakan Claude melalui platform cloud, mulailah dengan [Menggunakan profil pengguna di platform cloud](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms).

## Pilih jalur Anda

* [Cara kerja profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/how-user-profiles-work): jika Anda baru mengenal profil pengguna atau tidak yakin apakah Anda memerlukannya.
* [Membuat profil pengguna dan mengatribusikan permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests): jika Anda menulis kode yang membuat profil pengguna dan mengirim ID profil pengguna pada setiap permintaan.
* [Memeriksa pelanggan akhir mana yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility): jika Anda menawarkan “zero data retention” (retensi data nol), atau ZDR, kepada pelanggan akhir Anda dan perlu memeriksa mana yang memenuhi syarat.
* [Menggunakan profil pengguna di platform cloud](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms): jika Anda menggunakan Claude melalui platform cloud.
* [Mengelola profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles): jika detail pelanggan akhir berubah atau Anthropic membatasi atau memblokir salah satu profil pengguna Anda.
* [Kirim tautan ke Verification Portal kepada pelanggan akhir](https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal): jika pelanggan akhir ingin menggunakan program Anthropic, seperti Cyber Verification Program, melalui platform Anda.
