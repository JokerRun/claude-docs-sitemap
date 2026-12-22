---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 67f5d2a88d801119ad77c3e68cbe227a4b2025055a00e1eb8b6ed6bbc86ec167
---

---
title: Pemecahan masalah API Safety Cases
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting
description: Perbaiki permintaan API Safety Cases yang gagal, dan selidiki pesan yang ditandai yang tidak dapat Anda baca.
---

Temukan gejala Anda berdasarkan apa yang dikembalikan oleh [API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api). Pembacaan pesan adalah permintaan untuk [membaca pesan yang ditandai](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-a-message). Untuk error yang tidak tercantum di sini, lihat [Menangani error Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-errors).

## Setiap permintaan mengembalikan error 400

Periksa kedua hal berikut:

* Compliance API sudah aktif. Untuk mengaktifkannya, lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api).
* Setiap permintaan mengirimkan header [`anthropic-version`](https://platform.claude.com/docs/id/api/versioning).

## Anda tidak dapat menampilkan daftar Safety Cases

Jika permintaan mengembalikan error 401, 403, atau 404, periksa penyiapan Anda terhadap setiap langkah di [Dapatkan akses](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access).

## Permintaan mengembalikan error 429 atau 503

Coba lagi permintaan tersebut nanti. <Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">Jaga agar pembacaan pesan tetap dalam [batas laju](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-limits)-nya.</Where>

## Pembacaan pesan mengembalikan error 400

Temukan `error.details.error_code` dalam daftar berikut, perbaiki penyebabnya, lalu coba lagi:

* **`cmek_key_disabled`:** Kunci yang dikelola pelanggan Anda menolak pembacaan. Lihat [`cmek_key_disabled`](https://platform.claude.com/docs/id/manage-claude/cmek-troubleshooting#cmek-key-disabled).
* **`storage_bucket_unreadable`:** Bucket Anda menolak pembacaan. Lihat [Jika bucket Anda berhenti berfungsi](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage-manage#if-your-bucket-stops-working).
* **`customer_storage_refusal_unattributed`:** Kunci yang dikelola pelanggan Anda atau bucket Anda menolak pembacaan. Anthropic tidak dapat mengetahui yang mana, jadi periksa keduanya.

Jika error terus berlanjut, [hubungi tim akun Anthropic Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases#get-help).

## Pembacaan pesan mengembalikan error 401

Kredensial Anda tidak valid, kedaluwarsa, atau dicabut, jadi dapatkan kredensial baru.

<Where cloud="claude" label="Claude Platform">

Kredensial tersebut adalah [token akses untuk pesan yang ditandai](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-a-message). Hapus pengaturan `ANTHROPIC_AUTH_TOKEN` jika variabel tersebut berisi token lama.

</Where>

## Pembacaan pesan mengembalikan error 403

<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

Periksa penyiapan Anda terhadap setiap langkah di [Dapatkan akses](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access).

</Where>

<Where cloud="claude" label="Claude Platform">

Kirimkan [token akses untuk pesan yang ditandai](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-a-message). Token tersebut memerlukan scope `flagged_messages:read`, dan pengguna atau akun layanannya memerlukan peran admin. Hapus pengaturan `ANTHROPIC_API_KEY` dan `ANTHROPIC_AUTH_TOKEN` jika variabel tersebut berisi kredensial lain.

Jika organisasi Anda memiliki [daftar izin IP](https://platform.claude.com/docs/id/manage-claude/ip-allowlist), kirimkan permintaan dari alamat yang ada di dalamnya.

</Where>

## Setiap pembacaan pesan mengembalikan error 404

<Where cloud="claude" label="Claude Platform">

Kirimkan [token akses untuk pesan yang ditandai](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-a-message). Kunci API pengembang mengembalikan error ini. Hapus pengaturan `ANTHROPIC_API_KEY` dan `ANTHROPIC_AUTH_TOKEN` jika variabel tersebut berisi kredensial lain.

</Where>

Periksa permintaan Anda terhadap [batasan pembacaan pesan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-limits), lalu coba lagi nanti. Jika error terus berlanjut, [hubungi tim akun Anthropic Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases#get-help) mengenai kemungkinan penyebab berikut:

* Anthropic belum mengaktifkan pembacaan pesan untuk organisasi Anda.
* Organisasi Anda tidak lagi memiliki persetujuan Anthropic untuk [menonaktifkan Anthropic Human Review](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review).

## Beberapa pembacaan pesan mengembalikan error 404

Periksa permintaan terhadap [batasan pembacaan pesan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-limits). Kemudian, coba lagi nanti, karena error tersebut dapat bersifat sementara. Jika Anda masih tidak dapat membaca pesan tersebut, [selidiki dengan cara lain](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting#unreadable-message).

Kemungkinan penyebab error yang menetap meliputi hal-hal berikut:

<Where cloud="claude" label="Claude Platform">

* Pesan telah kedaluwarsa atau tidak lagi ditandai.
* Tidak ada satu pun Safety Cases Anda yang mencantumkan pesan tersebut.
* Anda mengirim pesan tersebut dengan [profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles), dan kredensial Anda tidak dapat membaca pesan semacam itu.
* Header `anthropic-user-profile-id` tidak cocok dengan pesan tersebut.

</Where>

<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

* Pesan telah kedaluwarsa atau tidak lagi ditandai.
* Tidak ada satu pun Safety Cases Anda yang mencantumkan pesan tersebut.
* Anda mengirim pesan tersebut dengan [profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles).
* Anda mengirim pesan tersebut sebelum workspace mulai menggunakan [bucket data keselamatan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq#glossary)-nya.
* Anda mengirim pesan tersebut sebelum pembacaan pesan tersedia di platform Anda.
* Pesan tersebut tidak memiliki salinan tersimpan. Pembacaan pesan semacam itu dapat mengembalikan error ini atau [tanpa konten](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting#read-no-content).

</Where>

## Pembacaan pesan terus mengembalikan error 503

Jika workspace memiliki kunci yang dikelola pelanggan, periksa kunci tersebut (lihat [Memecahkan masalah CMEK](https://platform.claude.com/docs/id/manage-claude/cmek-troubleshooting)). Jika Anda masih tidak dapat membaca pesan tersebut, [selidiki dengan cara lain](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting#unreadable-message).

<Where cloud="aws" label="Claude Platform on AWS">

Pesan yang Anda kirim sebelum workspace mulai menggunakan [bucket data keselamatan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq#glossary)-nya dapat terus mengembalikan error ini.

</Where>

## Pembacaan pesan tidak mengembalikan konten

Selidiki pesan tersebut dengan log Anda sendiri (lihat [Catat ID pesan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases#log-message-ids)).

Ketika Anthropic tidak dapat mengembalikan teks pesan, `details.content` bernilai `null`, dan `details.model` juga dapat bernilai `null`. `details.content_unavailable_reason.type` menjelaskan alasannya:

* **`not_captured`:** Tidak ada salinan yang disimpan.
* **`stored_copy_unavailable`:** Anthropic tidak dapat mengembalikan salinan yang tersimpan.

## Anda masih tidak dapat membaca pesan

Jika workspace memiliki [bucket kasus](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq#glossary), cari [transkrip](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-case-files#transcript) pesan tersebut di bucket itu. [File Safety Case](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-case-files#safety-case-file) memberikan lokasi transkrip di `transcripts[].object_key`.

Jika tidak ada transkrip, gunakan log Anda sendiri. Bagaimanapun juga, [tanggapi Safety Case](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases#respond-to-a-case) dalam batas waktu 7 harinya.
