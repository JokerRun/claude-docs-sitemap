---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: ade70c6455cf0ef06d1259cf482d34e3d9fbc9a5e1eeb8f2b81a7c20590c749b
---

---
title: Enterprise Frontier Safeguards di Google Cloud's Agent Platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform
description: Dapatkan akses ke Enterprise Frontier Safeguards di Google Cloud's Agent Platform.
---

Dengan [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) (EFS), bucket Cloud Storage di proyek Google Cloud Anda menyimpan salinan terenkripsi dari prompt dan respons yang dicakup oleh EFS. EFS masih dalam tahap beta. Untuk model yang didukung dan langkah-langkah pendaftaran, lihat [dokumentasi EFS dari Google](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/enterprise-frontier-safeguards).

Access Transparency tidak mencakup permintaan Anda ke Claude Models on Google Cloud (Google managed).

Jangan gunakan EFS untuk lalu lintas yang mencakup “protected health information” (informasi kesehatan yang dilindungi), atau PHI, meskipun Anda memiliki “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan penyedia cloud Anda.

Untuk menyiapkan EFS, hubungi tim akun Anthropic Anda untuk mendapatkan akses dan panduan penyiapan. Beri tahu mereka terlebih dahulu jika “data retention” (retensi data) atau “data sharing” (berbagi data) aktif untuk model Claude mana pun di proyek Anda. EFS hanya mencakup endpoint dan model yang tercantum dalam panduan penyiapan, dan tidak mencakup “batch prediction” (prediksi batch).

Tanyakan juga kepada tim akun Anda tentang penyimpanan, kunci, transkrip, dan Safety Cases, karena halaman EFS lainnya menjelaskan Claude Console. Jika Anda tidak memiliki tim akun, lengkapi [formulir permintaan Enterprise Frontier Safeguards](https://claude.com/form/enterprise-frontier-safeguards).

Untuk menggunakan Cyber Verification Program, periksa [apa yang dibutuhkan program ini di platform ini](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#agent-platform).
