---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 823f282ebdfbc48c11fc6afb6eef9e6f50dd07cf16b1a6d37837184b283a2252
---

---
title: Enterprise Frontier Safeguards di Amazon Bedrock
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock
description: Temukan panduan penyiapan dari AWS untuk Enterprise Frontier Safeguards di Amazon Bedrock.
---

Untuk menggunakan [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) (EFS) di Amazon Bedrock, Anda mendapatkan akses dan menyiapkannya melalui AWS, bukan di Claude Console. EFS di Bedrock masih dalam tahap beta.

Untuk menawarkan EFS kepada pelanggan Anda sendiri, ikuti [Menawarkan Enterprise Frontier Safeguards di Amazon Bedrock](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock), bukan halaman ini.

Jangan gunakan EFS untuk lalu lintas yang mencakup “protected health information” (informasi kesehatan yang dilindungi), atau PHI, meskipun Anda memiliki “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan penyedia cloud Anda. Jika perusahaan Anda memiliki BAA dengan Anthropic, EFS saat ini tidak tersedia untuk organisasi Anda di platform ini.

<Warning>
  EFS baru aktif setelah Anda menghubungkan bucket Amazon S3 milik Anda sendiri, meskipun Bedrock sudah menampilkan EFS sebagai `enabled`. Sampai saat itu, Bedrock menyimpan salinan prompt dan respons Anda di penyimpanan yang dikelola AWS, dan penyiapan tersebut bukan EFS.
</Warning>

Sebelum Anda menyiapkan EFS untuk Claude Opus 5.6, periksa [cara kerja retensi data untuk model tersebut di Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#data-retention). Jika AWS mengonfirmasi bahwa retensi data nol aktif untuk model tersebut, Anda tidak memerlukan bucket untuk model itu. Jangan berasumsi bahwa hal ini berlaku untuk model lain. Tanyakan kepada AWS sebelum Anda menggunakan model lain tanpa bucket.

Untuk menyiapkan EFS, ikuti [panduan penyiapan dari AWS](https://docs.aws.amazon.com/bedrock/latest/userguide/anthropic-efs-enterprise-data-controls.html). Gunakan panduan tersebut juga untuk penyimpanan, kunci, dan Safety Cases, karena halaman-halaman lain dalam panduan ini menjelaskan Claude Console.

Untuk menggunakan Cyber Verification Program, periksa [apa yang dibutuhkan program ini di platform ini](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#amazon-bedrock).

Selama masa beta, beberapa kontrol dan retensi data di Bedrock dapat berbeda dari yang dijelaskan dalam panduan ini. Tanyakan detailnya kepada AWS.
