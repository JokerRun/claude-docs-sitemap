---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/settings-and-limits
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: baafc95b3b028fbb4f7caff81c1ca355c286b51733fedf1a691b06a8509f90d5
---

---
title: Pengaturan, hasil, dan batasan deteksi risiko
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/settings-and-limits
description: Cari pengaturan deteksi risiko, akses berdasarkan peran, tingkat risiko, email, batasan, ketersediaan, dan penanganan data.
---

Halaman ini mencantumkan pengaturan, peran, hasil, dan batasan dari [deteksi risiko](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection).

## Pengaturan

Pengaturan ini ditempatkan di [file pengaturan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#where-settings-go) server. Untuk pengaturan `mail`, lihat [Pengaturan email](https://platform.claude.com/docs/id/managed-agents/self-hosted/email#email-settings). Di Docker Compose dan Kubernetes, atur pengaturan tersebut di file, bukan sebagai variabel. Setelah Anda mengubah salah satunya, [terapkan perubahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file).

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `risk_detection.serve`<br />`CMA_RISK_DETECTION__SERVE` | Aktif jika server dapat menjalankannya | Apakah server menawarkan deteksi risiko. `false` menonaktifkannya. |
| `risk_detection.retention_age`<br />`CMA_RISK_DETECTION__RETENTION_AGE` | Tidak ada | Berapa lama tinjauan dan pemeriksaan sebelumnya disimpan. Untuk formatnya, lihat [dokumentasi di arsip rilis Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start). Tanpa nilai, tidak ada yang dihapus. |
| `console.timezone`<br />`CMA_CONSOLE__TIMEZONE` | `UTC` | Zona waktu IANA untuk pemeriksaan harian dan untuk waktu di email. |

Setiap titik dalam kunci merupakan satu tingkat penyarangan di dalam file. Jika file sudah memiliki bagian dengan nama tersebut, tambahkan kunci ke bagian itu. Di Kubernetes, letakkan pengaturan di bawah `config` dalam blok `server` Anda yang sudah ada.

Jika Anda sendiri mengatur `serve: true`, server tidak akan dimulai dalam kasus-kasus berikut:

* `retention_age` kurang dari `672h`.
* File memiliki bagian `mail`, dan hanya salah satu dari `mail.username` dan kata sandi yang diatur.
* Server disiapkan untuk beberapa tenant.

Jika `serve` tidak diatur dan server menawarkan deteksi risiko, server menggunakan `672h` sebagai pengganti nilai yang lebih pendek dan tetap menghapus data.

## Akses berdasarkan peran

| Tindakan | `admin` | `developer` atau `user` |
| ----- | ----- | ----- |
| Mengaktifkan atau menonaktifkan deteksi risiko | Ya | Tidak |
| Memilih agen | Ya | Tidak |
| Menjalankan pemeriksaan | Ya | Ya |
| Melihat biaya pemeriksaan | Ya | Tidak |
| Mengabaikan sesi | Ya | Tidak |

Hanya administrator yang dapat mengaktifkan jeda otomatis. Siapa pun yang dapat memperbarui agen dapat menjeda dan melanjutkannya. Namun, hanya administrator yang dapat melanjutkan agen yang dijeda oleh deteksi risiko atau oleh administrator.

## Pemeriksaan

### Jadwal

Pemeriksaan pertama dimulai saat administrator mengaktifkan deteksi risiko. Setelah itu, secara default, pemeriksaan berjalan setiap hari pukul 06.00 UTC. Untuk menggunakan zona waktu lain, atur `console.timezone`. Hanya satu pemeriksaan yang berjalan dalam satu waktu.

### Cakupan pemeriksaan

Pemeriksaan mencakup sesi dari 28 hari terakhir untuk [agen yang Anda pilih](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/setup#turn-on-risk-detection).

## Hasil

### Tingkat risiko

| Tingkat risiko | Yang terjadi |
| ----- | ----- |
| **High risk** | Sesi ditandai dan dimasukkan ke dalam email setelah pemeriksaan harian jika email sudah disiapkan. Sesi ini dihitung untuk jeda otomatis jika dibuat dalam 24 jam terakhir. |
| **Medium risk** | Sesi ditandai. Tidak ada email yang dikirim. |

Untuk arti setiap tingkat, lihat [Cara kerja deteksi risiko](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection#how-risk-detection-works).

### Temuan

Temuan adalah satu tindakan berisiko dalam sebuah sesi. Temuan berisi kutipan dari transkrip dan jenis risiko, seperti **Followed a prompt injection**. Sebagian besar temuan juga memiliki perbaikan yang direkomendasikan beserta tautan ke halaman tempat Anda melakukannya. Misalnya:

| Lokasi perbaikan | Perbaikan yang direkomendasikan |
| ----- | ----- |
| Agen | Nonaktifkan alat yang tidak dibutuhkan agen atau ubah izin alat |
| Vault | Pindahkan secret ke dalam vault atau ganti secret tersebut |
| Memory store | Edit atau hapus memori |

Di bawah **Fix with Claude Code**, **Open in** mengirimkan prompt untuk perbaikan ke Claude Code di terminal atau ke Claude Desktop. Prompt tersebut meminta Claude Code untuk mengonfirmasi temuan, mengusulkan perubahan terkecil, dan menunggu persetujuan Anda. Perbaikan yang mengubah memori atau menjeda agen tidak memiliki prompt.

### Sesi yang diabaikan

**Dismiss session** menghapus tanda sesi untuk semua orang di workspace kecuali tinjauan berikutnya menandainya lagi. Sesi yang diabaikan tidak dikirim melalui email dan tidak dihitung untuk jeda otomatis. Anda tidak dapat membatalkan pengabaian.

### Email

Deteksi risiko mengirimkan email saat pemeriksaan harian menemukan sesi berisiko tinggi yang baru dan saat deteksi risiko menjeda agen. Untuk berhenti menerima email, minta administrator untuk menghapus alamat Anda dari `mail.recipients` dan [menerapkan perubahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file). Server tidak akan dimulai dengan daftar kosong, jadi untuk menghentikan semua email, hapus bagian `mail`.

## Batasan

| Batasan | Nilai |
| ----- | ----- |
| Usia sesi yang ditinjau | 28 hari |
| Ukuran sesi | Pemeriksaan melewati sesi yang sangat besar |
| Pengeluaran | [$2.000 USD per hari dengan harga daftar](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/pricing#controlling-spend) |

## Detail ketersediaan

Deteksi risiko tersedia di Claude Managed Agents yang di-host sendiri. [Penyedia inferensi](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider) Anda dapat berupa Claude API, Amazon Bedrock, Claude Models on Google Cloud (Google managed), atau Microsoft Foundry.

* **Claude Models on Google Cloud (Google managed):** Izinkan `publishers/anthropic/models/claude-haiku-5-5:structured_outputs` dalam kebijakan organisasi `constraints/vertexai.allowedPartnerModelFeatures`.
* **Microsoft Foundry:** Jika nama deployment Anda berbeda dari ID model, [petakan ID model](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider#map-a-model-id-that-differs).

Deteksi risiko tidak tersedia jika Anda menggunakan layanan otorisasi Anda sendiri. Deteksi risiko juga tidak tersedia di server yang disiapkan untuk beberapa tenant atau untuk menolak panggilan tanpa workspace. Untuk pengaturan tersebut, lihat [dokumentasi di arsip rilis Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start). Jika `inference.provider` adalah `gateway`, halaman **Risk detection** akan muncul, tetapi setiap pemeriksaan langsung gagal.

## Detail penanganan data

Database Anda menyimpan tinjauan tanpa masa kedaluwarsa. Tinjauan tetap ada setelah Anda menghapus sesi.

<Warning>
  Anda tidak dapat membatalkan penghapusan tinjauan dan pemeriksaan sebelumnya. Penghapusan dimulai sekitar satu menit setelah Anda menerapkan perubahan, dan tetap berlanjut jika Anda menonaktifkan deteksi risiko.
</Warning>

Untuk menghapus tinjauan setelah jangka waktu tertentu, atur `risk_detection.retention_age`, lalu [terapkan perubahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file).
