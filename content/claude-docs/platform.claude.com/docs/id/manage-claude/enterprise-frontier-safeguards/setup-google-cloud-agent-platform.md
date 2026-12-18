---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 1ec79ea58053181d512a1c4f5cb322969b34e24ec6d26b2fe0ad43de5493fb98
---

---
title: Enterprise Frontier Safeguards di Google Cloud's Agent Platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform
description: Dapatkan akses ke Enterprise Frontier Safeguards di Google Cloud's Agent Platform, dan temukan API yang mengatur kunci dan bucket proyek.
---

Dengan [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) (EFS), bucket Cloud Storage di proyek Google Cloud Anda menyimpan salinan terenkripsi dari prompt dan respons yang dicakup oleh EFS. EFS masih dalam tahap beta. Untuk model yang didukung dan langkah-langkah pendaftaran, lihat [dokumentasi EFS dari Google](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/enterprise-frontier-safeguards).

Untuk menawarkan EFS kepada pelanggan Anda sendiri, ikuti [langkah-langkah penyiapan Google Cloud untuk platform](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud) sebagai gantinya.

Access Transparency tidak mencakup permintaan Anda ke Claude Models on Google Cloud (Google managed).

Jangan gunakan EFS untuk lalu lintas yang mencakup “protected health information” (informasi kesehatan yang dilindungi), atau PHI, meskipun Anda memiliki “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan penyedia cloud Anda. Jika perusahaan Anda memiliki BAA dengan Anthropic, EFS saat ini tidak tersedia untuk organisasi Anda di platform ini.

Untuk menyiapkan EFS, hubungi tim akun Anthropic Anda untuk mendapatkan akses dan panduan penyiapan. Jika Anda tidak memiliki tim akun, hubungi [tim penjualan Anthropic](https://claude.com/contact-sales). Beri tahu mereka terlebih dahulu jika “data retention” (retensi data) atau “data sharing” (berbagi data) aktif untuk model Claude mana pun di proyek Anda. EFS hanya mencakup endpoint dan model yang tercantum dalam panduan penyiapan, dan tidak mencakup “batch prediction” (prediksi batch).

Tanyakan juga kepada tim akun Anda tentang penyimpanan, kunci, transkrip, dan Safety Cases, karena halaman EFS lainnya menjelaskan Claude Console.

Untuk menggunakan Cyber Verification Program, periksa [apa yang dibutuhkan program ini di platform ini](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#agent-platform).

## Mengatur kunci dan bucket proyek

Gunakan [API kontrol data](https://platform.claude.com/docs/id/api/beta/organization/providers/google/projects/data_controls), yang masih dalam tahap beta, untuk mengatur bucket Cloud Storage proyek Anda dan kunci Cloud KMS opsional. Anda memanggilnya di Claude API, bukan di Agent Platform. Anda memerlukan:

* Organisasi Claude Console yang tidak dikelola melalui penyedia cloud
* Bukti bahwa Anda memiliki setiap proyek yang mengirim permintaan atau menyimpan kunci atau bucket
* Persetujuan Anthropic untuk mengatur kunci dan bucket

Panduan penyiapan dari tim akun Anda berisi langkah-langkah lengkapnya, termasuk cara memenuhi persyaratan ini. Setelah Anda mengatur bucket, EFS tidak menggunakannya hingga Anda mengikutsertakan proyek Anda, seperti yang dijelaskan dalam panduan tersebut.

### Menjaga kunci atau bucket lama tetap berfungsi

<Warning>
  Setelah Anda mengganti, menghapus, atau menonaktifkan pengaturan kunci atau bucket, pastikan kunci atau bucket tersebut tetap berfungsi di Google Cloud, dengan akses yang telah Anda berikan. Anthropic masih membutuhkannya untuk data yang sudah disimpan.
</Warning>

Untuk mengetahui berapa lama Anda harus mempertahankannya, [ambil kontrol data proyek](https://platform.claude.com/docs/id/api/beta/organization/providers/google/projects/data_controls/retrieve). Kunci atau bucket dipindahkan ke `retired_keys` (java, php: `retiredKeys`; csharp, go: `RetiredKeys`) atau `retired_buckets` (java, php: `retiredBuckets`; csharp, go: `RetiredBuckets`) hanya setelah EFS berhenti menggunakannya untuk data baru. Pertahankan hingga waktu `expires_at` (java, php: `expiresAt`; csharp, go: `ExpiresAt`) yang tercantum di sana.
