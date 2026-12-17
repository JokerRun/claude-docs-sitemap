---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 5f16c6a650adbe747b913231f103c14857613c33276a32cdc995941f16ce0617
---

---
title: Enterprise Frontier Safeguards di Amazon Bedrock
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock
description: Temukan panduan penyiapan dari AWS untuk Enterprise Frontier Safeguards di Amazon Bedrock.
---

Untuk menggunakan [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) (EFS) di Amazon Bedrock, Anda mendapatkan akses dan menyiapkannya melalui AWS, bukan di Claude Console. EFS di Bedrock masih dalam tahap beta.

Jangan gunakan EFS untuk lalu lintas yang mencakup “protected health information” (informasi kesehatan yang dilindungi), atau PHI, meskipun Anda memiliki “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan penyedia cloud Anda.

<Warning>
  EFS baru aktif setelah Anda menghubungkan bucket Amazon S3 milik Anda sendiri, meskipun Bedrock sudah menampilkan EFS sebagai `enabled`. Sampai saat itu, Bedrock menyimpan salinan prompt dan respons Anda di penyimpanan yang dikelola AWS, dan penyiapan tersebut bukan EFS.
</Warning>

Untuk menyiapkan EFS, ikuti [panduan penyiapan dari AWS](https://docs.aws.amazon.com/bedrock/latest/userguide/anthropic-efs-enterprise-data-controls.html). Gunakan panduan tersebut juga untuk penyimpanan, kunci, dan Safety Cases, karena halaman-halaman lain dalam panduan ini menjelaskan Claude Console.

Untuk menggunakan Cyber Verification Program, periksa [apa yang dibutuhkan program ini di platform ini](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#amazon-bedrock).

Selama masa beta, beberapa kontrol dan retensi data di Bedrock dapat berbeda dari yang dijelaskan dalam panduan ini. Tanyakan detailnya kepada AWS.
