---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 3805cd71925ecb4b9f3e8f74a79a59b279c0b8847510b50af9bcdcbc96015e5c
---

---
title: Gunakan Cyber Verification Program dengan Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program
description: Temukan di mana Anda dapat menggunakan Cyber Verification Program dengan Enterprise Frontier Safeguards, serta apa yang dibutuhkannya di platform Anda atau dengan Legacy ZDR.
---

<Warning>
  Enterprise Frontier Safeguards berada dalam tahap beta. Fitur ini tersedia berdasarkan perjanjian Anda dengan Anthropic, seperti ketentuan Internal use only, [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms).
</Warning>

[Cyber Verification Program](https://support.claude.com/en/articles/14604842) membantu tim keamanan Anda menggunakan Claude untuk pekerjaan yang diblokir oleh “standard cyber safeguards” (perlindungan siber standar). [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) (EFS) menjaga prompt dan respons yang tersimpan tetap berada di akun cloud milik organisasi Anda sendiri. Anda dapat menggunakan program tersebut dan EFS secara bersamaan di [beberapa platform](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#platforms).

## Di mana program ini berfungsi dengan EFS

Program ini berfungsi dengan EFS di platform berikut:

* Claude Platform
* Claude Platform on AWS
* Claude Models on Google Cloud (Anthropic managed)
* Claude Models on Google Cloud (Google managed), setelah Anda [mengikutsertakan proyek Anda dalam EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#agent-platform)

EFS tidak mendaftarkan Anda ke dalam program ini, jadi ajukan permohonan untuk program tersebut secara terpisah. Program ini memiliki [aturan retensi data](https://support.claude.com/en/articles/14604842#h_1f03346398) tersendiri.

## Jika Anda menggunakan Legacy ZDR

Pengecualian retensi data adalah otorisasi dari Anthropic untuk menggunakan [model Claude Fable atau Claude Mythos](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) di bawah [Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq#glossary). Jika Anthropic menyediakan pengecualian tersebut untuk organisasi Anda sebelum 15 Desember 2026, Anda dapat menggunakan program tersebut dengan Legacy ZDR untuk penggunaan internal. Tanyakan kepada tim akun Anthropic Anda untuk informasi lebih lanjut, termasuk apakah pengecualian Anda mencakup program tersebut.

Saat ini, untuk program ini, pengecualian Anda tidak mencakup permintaan yang dikirim oleh produk pihak ketiga dari akun vendornya. Hal ini tetap berlaku meskipun staf Anda menggunakan produk tersebut, seperti alat pengodean.

Tanpa pengecualian yang mencakup program tersebut, workspace yang menggunakan Legacy ZDR tidak mendapatkan akses program, bahkan jika Anda memindahkannya ke sana dari EFS. Permintaannya mendapatkan perlindungan siber standar, dan model Claude Mythos yang disertakan dengan program tersebut tidak tersedia.

Sebagai gantinya, kirim permintaan yang membutuhkan program ini dari workspace yang telah mengaktifkannya dan menggunakan EFS atau [penyimpanan yang dikelola Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq#glossary).

Jika Anda tidak memiliki pengecualian yang mencakup program tersebut, hubungi tim akun Anthropic Anda untuk membahas opsi Anda. Jika Anda tidak memiliki tim akun, hubungi [tim penjualan Anthropic](https://claude.com/contact-sales).

## Jika Anda menggunakan Amazon Bedrock

Untuk menggunakan program ini, organisasi Anda membutuhkan [pengecualian retensi data](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#legacy-zdr) yang mencakupnya. [Enterprise Frontier Safeguards di Amazon Bedrock](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock) tidak dengan sendirinya membuat program ini tersedia.

## Jika Anda menggunakan Claude Models on Google Cloud (Google managed)

Untuk menggunakan program ini dengan [Enterprise Frontier Safeguards di Google Cloud’s Agent Platform](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform), ikuti panduan penyiapan dari tim akun Anthropic Anda untuk menyelesaikan langkah-langkah berikut:

1. Siapkan bucket Anda.
2. Ikutsertakan (opt in) proyek dalam EFS. Langkah pendaftaran Google dan penyiapan bucket Anda tidak mengikutsertakannya.

Program ini juga harus diaktifkan untuk proyek tersebut. Permintaan yang dicakup EFS kemudian mendapatkan akses program setelah salinan terenkripsi dari prompt dan responsnya dikirim ke bucket Anda.

Jika organisasi Anda memiliki [pengecualian retensi data](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#legacy-zdr) yang mencakup program ini, proyek tersebut tidak perlu diikutsertakan.
