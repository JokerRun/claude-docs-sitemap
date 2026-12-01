---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/user-profiles
fetched_at: 2026-12-01T02:18:06.133953Z
sha256: 72487d9d21140b7c0f66d5729079d8782ef5bf4024e97c81f35084829d4d37aa
---

---
title: Profil pengguna
url: https://platform.claude.com/docs/id/manage-claude/user-profiles
description: Profil pengguna memberi tahu Anthropic untuk pelanggan mana setiap permintaan ditujukan. Dengan begitu, pembatasan atau pemblokiran dapat diterapkan pada salah satu dari mereka, bukan pada seluruh organisasi Anda.
---

Saat Anda memanggil Claude API, Anthropic mengaitkan setiap permintaan dengan organisasi Anda. Jika pelanggan Anda (“pelanggan akhir”) menggunakan Claude melalui produk atau platform Anda, bahkan tanpa melihat nama Claude, permintaan mereka juga tiba di bawah organisasi Anda. Misalnya, Anda mungkin menjalankan chatbot dukungan yang digunakan oleh pengguna aplikasi Anda untuk bercakap-cakap, atau menjual kembali akses API kepada pengembang, seperti melalui gateway. Tanpa profil pengguna, penggunaan oleh satu pelanggan akhir dapat menyebabkan pembatasan atau pemblokiran pada seluruh organisasi Anda.

Profil pengguna memberi tahu Anthropic untuk pelanggan akhir mana setiap permintaan API ditujukan. Dengan begitu, pembatasan atau pemblokiran dapat diterapkan pada satu pelanggan akhir tersebut alih-alih pada seluruh organisasi Anda. Jika hanya perusahaan Anda sendiri yang menggunakan Claude, Anda tidak memerlukan profil pengguna.

Saat Anda membuat profil pengguna untuk pelanggan akhir, Anthropic memberi profil pengguna tersebut ID “opaque” (buram) yang tidak memuat detail apa pun yang Anda berikan. Anda mengirim ID tersebut bersama setiap permintaan yang Anda buat untuk pelanggan akhir tersebut.

## Pilih jalur Anda

* [Cara kerja profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/how-user-profiles-work): jika Anda baru mengenal profil pengguna atau tidak yakin apakah Anda memerlukannya.
* [Membuat profil pengguna dan mengatribusikan permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests): jika Anda menulis kode yang membuat profil pengguna dan mengirim ID profil pengguna pada setiap permintaan.
* [Menggunakan profil pengguna di platform cloud](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms): jika Anda menggunakan Claude melalui platform cloud.
* [Mengelola profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles): jika detail pelanggan akhir berubah atau Anthropic membatasi atau memblokir salah satu pelanggan akhir Anda.
* [Kirim tautan ke Verification Portal kepada pelanggan akhir](https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal): jika pelanggan akhir ingin menggunakan program Anthropic, seperti Cyber Verification Program, melalui platform Anda.
