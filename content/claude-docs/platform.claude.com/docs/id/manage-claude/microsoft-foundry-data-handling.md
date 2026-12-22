---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/microsoft-foundry-data-handling
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: f3ac6ff3a6acf31fe1ab0bfccaedd66f829fa74ad75dc0748851351b5e27d0e9
---

---
title: Penanganan data pada Claude di Microsoft Foundry
url: https://platform.claude.com/docs/id/manage-claude/microsoft-foundry-data-handling
description: Ketentuan penggunaan data, pengenal akun, pengaturan retensi, legacy zero data retention, dan kesiapan HIPAA untuk panggilan ke Claude melalui Microsoft Foundry.
---

Halaman ini membahas panggilan ke Claude melalui [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry), di bawah kedua opsi hosting: Hosted on Azure dan Hosted on Anthropic. Untuk mengetahui di mana inferensi berjalan di bawah masing-masing opsi, dan di mana Hosted on Azure menyimpan data, lihat [Opsi hosting untuk Claude di Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#hosting-options).

Untuk pengaturan penanganan data yang ditawarkan Anthropic, seperti “legacy zero data retention” (retensi data nol lama), atau Legacy ZDR, serta fitur yang dicakup oleh masing-masing pengaturan, lihat [API dan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention).

## Ketentuan penggunaan data

[Ketentuan penggunaan data](https://www.anthropic.com/legal) Anthropic berlaku untuk panggilan ini, dan ketentuan Microsoft juga berlaku untuk penggunaan Foundry oleh Anda.

Untuk ketentuan penggunaan data Anthropic, lihat [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms) dan [Adendum Pemrosesan Data](https://www.anthropic.com/legal/data-processing-addendum). Jika Anda menegosiasikan perjanjian dengan Anthropic yang mencakup Foundry, lihat perjanjian tersebut sebagai gantinya.

## Pengenal akun

Pada setiap panggilan Microsoft Foundry, Anthropic menerima pengenal untuk akun Azure Anda dari Microsoft. Pengenal tersebut mencakup tenant, langganan, dan resource Foundry yang dituju oleh panggilan tersebut.

## Pengaturan retensi

Untuk setiap langganan Azure, Anthropic mengonfigurasi apa yang disimpannya dari panggilan ini. Untuk menanyakan pengaturan retensi suatu langganan, hubungi tim akun Anthropic Anda atau perwakilan penjualan Microsoft Anda.

Jika Anda juga memiliki organisasi Claude Console, pengaturan retensi datanya, termasuk jenis ZDR apa pun, tidak berlaku untuk panggilan ini.

Untuk mengetahui apa yang dapat disimpan Anthropic di bawah pengaturan apa pun, lihat [Retensi terlepas dari pengaturan](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#retention-regardless-of-arrangement).

## Legacy zero data retention

Di Foundry, [Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope) tersedia di bawah kedua opsi hosting bagi pelanggan yang memenuhi syarat, berdasarkan permintaan dan dengan persetujuan Anthropic. Untuk memintanya, hubungi tim akun Anthropic Anda atau perwakilan penjualan Microsoft Anda. Berikut cara Legacy ZDR berlaku untuk panggilan ini:

* **Tempat pengaktifannya:** Di Foundry, Legacy ZDR tidak aktif kecuali Anthropic telah mengaktifkannya untuk langganan Azure Anda. ZDR pada organisasi Claude Console atau pada langganan Azure lain tidak ikut berlaku.
* **Apa yang dicakup:** Legacy ZDR mencakup fitur-fitur yang ditandai sebagai memenuhi syarat oleh [tabel kelayakan fitur](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility). Untuk memeriksa fitur mana yang ditawarkan Microsoft Foundry, lihat [Dukungan fitur pada Claude di Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#feature-support). Untuk pengecualian, lihat [Apa yang tidak dicakup Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#what-zdr-does-not-cover).
* **[Claude Managed Agents yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted):** Jika Legacy ZDR diaktifkan untuk langganan yang memuat resource Foundry Anda, Legacy ZDR mencakup panggilan model dari server Anda dengan cara yang sama seperti panggilan Foundry lainnya.
* **[Covered Models](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements):** Model-model ini memerlukan retensi data 30 hari kecuali Anda memenuhi syarat untuk menggunakannya dengan zero data retention. Meskipun langganan Anda memiliki Legacy ZDR, tanyakan kepada tim akun Anthropic Anda apakah Anda memenuhi syarat. Untuk menggunakan model-model ini di Foundry dengan retensi 30 hari, ikuti artikel dukungan [Praktik retensi data untuk Covered Models](https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models), bukan [langkah-langkah Claude Console](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#enable-30-day-retention-for-a-workspace).

## Kesiapan HIPAA

Jika organisasi Anda menangani “protected health information” (informasi kesehatan yang dilindungi), atau PHI, [kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness) adalah pengaturan yang perlu digunakan. Anda tidak perlu juga menggunakan Legacy ZDR.

Claude di Microsoft Foundry merupakan layanan yang memenuhi syarat untuk kesiapan HIPAA di opsi hosting mana pun jika Anda memiliki hal-hal berikut:

* “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan Anthropic
* Konfigurasi HIPAA yang diaktifkan pada langganan Azure
* Untuk deployment yang di-hosting di Azure, BAA dengan Microsoft

Minta konfigurasi HIPAA melalui tim akun Anthropic Anda. Untuk persyaratan dan fitur yang tercakup, lihat [Panduan Implementasi HIPAA](https://trust.anthropic.com/resources).

Kesiapan HIPAA tidak mencakup Claude Code melalui Microsoft Foundry, jadi jangan sertakan PHI dalam sesi tersebut. Sebelum Anda mengirim PHI, periksa [Apa yang tidak dicakup kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#what-hipaa-readiness-does-not-cover) untuk pengecualian lainnya.
