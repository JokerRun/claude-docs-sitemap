---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 29a3244daf6ea2aa9e04668c5d7392f8c9003bd4f5f98081cb052e6b07a6d35c
---

---
title: Mendapatkan Enterprise Frontier Safeguards untuk organisasi internal Anda
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization
description: Jika Anda menyediakan Claude untuk pelanggan Anda sendiri, dapatkan Enterprise Frontier Safeguards untuk penggunaan internal Claude Anda sendiri.
---

Bagaimana jika para engineer dan analis Anda menggunakan Claude setiap hari, dan pimpinan keamanan Anda ingin prompt mereka berada di bawah perlindungan yang sama dengan prompt pelanggan Anda? Jika Anda [menawarkan Enterprise Frontier Safeguards (EFS) kepada pelanggan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms), organisasi internal Anda adalah organisasi terpisah untuk penggunaan Claude oleh staf Anda. Organisasi tersebut dapat memperoleh EFS berdasarkan ketentuan EFS yang sama.

Jika Anda tidak menyediakan Claude untuk pelanggan, ikuti [Menyiapkan Enterprise Frontier Safeguards di Claude Platform](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console) sebagai gantinya. Jika lalu lintas pelanggan Anda berjalan di platform lain, mulailah dari [ketersediaan EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#availability).

<Warning>
  Enterprise Frontier Safeguards berada dalam tahap beta. Fitur ini tersedia berdasarkan perjanjian Anda dengan Anthropic, seperti ketentuan Internal use only, [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms).
</Warning>

## Prasyarat

Anda harus menjadi admin organisasi yang membawa lalu lintas pelanggan Anda dan admin setiap organisasi yang Anda tautkan ke organisasi tersebut. Jika Anda hanya menjadi admin organisasi internal Anda, mintalah seseorang yang menjadi admin di kedua organisasi untuk menautkannya, meskipun pelanggan Anda sudah memiliki EFS. Setelah itu, Anda dapat menyiapkan EFS sendiri di Claude Console.

## Hal yang dapat menghalangi EFS untuk organisasi internal Anda

Di Claude Platform, menerima ketentuan memberikan akses ke EFS hanya kepada organisasi yang [tidak memproses “protected health information” (informasi kesehatan yang dilindungi), atau PHI](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#phi). Memiliki “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan Anthropic tidak mengubah hal tersebut. Jika Anda memiliki BAA, EFS saat ini tidak tersedia di Claude Models on Google Cloud (Google managed) atau Amazon Bedrock.

Jika perusahaan Anda memiliki “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan Anthropic sekaligus Legacy Zero Data Retention (ZDR), [gunakan EFS di organisasi baru](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#baa). Jangan mengonfirmasi bahwa organisasi Anda saat ini bebas dari PHI, baik di Verification Portal maupun melalui tim akun Anda.

Ikuti aturan berikut agar EFS atau penautan tidak terhalang:

* **Kesiapan HIPAA:** Biarkan [kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness) tetap nonaktif untuk organisasi internal Anda. Setelah diaktifkan, Anda tidak dapat menonaktifkannya, dan organisasi tersebut tidak dapat memperoleh EFS.
* **Portal, ketentuan, dan ZDR:** Hingga organisasi internal Anda ditautkan, jangan gunakan organisasi tersebut untuk membuka [Verification Portal](https://portal.anthropic.com) atau menerima ketentuan, dan jangan meminta zero data retention (ZDR) untuknya. Masing-masing hal tersebut dapat menghalangi penautan.
* **Cyber Verification Program:** Penautan juga dapat membuat beberapa tingkat akses [Cyber Verification Program](https://support.claude.com/en/articles/14604842) tidak tersedia. Jika Anda berencana mengajukan permohonan untuk salah satunya, tanyakan terlebih dahulu kepada tim akun Anthropic Anda.

## 1. Buat atau tautkan organisasi internal Anda

<Warning>
  Baik Anda membuat organisasi internal maupun menautkan organisasi yang sudah ada, tautan antara kedua organisasi tersebut tidak dapat dibatalkan.
</Warning>

Setelah Anda menautkannya, hanya orang yang menjadi admin di semua organisasi yang ditautkan yang dapat membuat perubahan di portal.

Organisasi yang membawa lalu lintas pelanggan Anda mungkin memiliki [Legacy zero data retention (Legacy ZDR)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq#glossary) untuk seluruh organisasi. Jika demikian, Legacy ZDR disalin ke organisasi internal baru hanya jika Anda menerima ketentuan EFS sebelum Anda membuat organisasi tersebut.

Baca [apa yang berubah saat Anda mendapatkan akses ke EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#what-getting-access-changes) dan [Jauhkan PHI dari EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#phi). Lalu, di portal, pilih organisasi yang membawa lalu lintas pelanggan Anda, dan ikuti langkah-langkah penyiapan pada kartu **Enterprise Frontier Safeguards** di bawah **Programs**.

## 2. Tunggu salinan Legacy ZDR, jika ada

Jika portal menyatakan bahwa portal menyalin ZDR ke organisasi yang Anda buat, tunggu hingga Legacy ZDR aktif di sana. Permintaan yang Anda kirim dari organisasi tersebut sebelum itu akan disimpan. Organisasi Anda yang lain tidak terpengaruh.

Hingga Legacy ZDR aktif, jangan menyiapkan EFS atau [kunci yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-managed-keys) di sana, dan jangan [menonaktifkan Anthropic Human Review](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review). Masing-masing hal ini akan menghentikan penyalinan.

Untuk memeriksa apakah Legacy ZDR sudah aktif, beralihlah ke organisasi internal Anda di Console dan muat ulang halaman [Retensi data](https://platform.claude.com/data-controls/retention)-nya. Di bawah **Kebijakan untuk ruang kerja baru**, **ZDR Lama** (Legacy ZDR) menggantikan **Dikelola Anthropic** (Anthropic managed) setelah aktif. Jika tidak kunjung aktif, tanyakan kepada tim akun Anthropic Anda.

## 3. Siapkan EFS di organisasi internal Anda

[Siapkan EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#plan-your-setup) di workspace baru dalam organisasi internal Anda. Jika organisasi tersebut tidak memiliki akses ke EFS, temukan kasus Anda di bawah [Terima ketentuan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps).

Jika Anda membuat organisasi internal Anda di portal, organisasi tersebut memerlukan kredit atau kontraknya sendiri sebelum dapat mengirim permintaan. Jika Anda juga menggunakan [inferensi khusus AS](https://platform.claude.com/docs/id/manage-claude/data-residency#workspace-level-restrictions), periksa bahwa setiap workspace organisasi itu memiliki pengaturan tersebut sebelum Anda mengirim permintaan.

## Verifikasi

Ikuti [Periksa penyiapan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#check-your-setup) di panduan penyiapan EFS.

## Topik terkait

<CardGroup cols={2}>
  <Card title="Menyiapkan organisasi Anda" icon="settings" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up">
    Ketentuan, bucket, dan workspace, cukup sekali.
  </Card>

  <Card title="Pemecahan masalah" icon="wrench" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting">
    Perubahan yang ditolak, kontrol yang tidak ada, dan kode error.
  </Card>
</CardGroup>
