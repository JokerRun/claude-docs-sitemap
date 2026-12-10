---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/setup
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: ea100f7b4e6704bba740a664f885af065013adbf865f2959eba5e5e71f84684b
---

---
title: Aktifkan deteksi risiko untuk agen Anda
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/setup
description: Pilih agen yang ditinjau oleh deteksi risiko, jalankan pemeriksaan pertama Anda, lihat hasilnya, dan aktifkan jeda otomatis.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Aktifkan [deteksi risiko](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection) di konsol pada server Anda, lalu pilih agen yang ditinjaunya. Untuk mendapatkan peringatan email, [siapkan email](https://platform.claude.com/docs/id/managed-agents/self-hosted/email) di server terlebih dahulu.

## Sebelum Anda memulai

* **Rilis Claude Managed Agents yang di-host sendiri yang menyertakan deteksi risiko:** Untuk beralih ke rilis tersebut, [tingkatkan server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade).
* **Peran `admin`:** Untuk menyiapkan proses masuk, lihat [Gunakan konsol di server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/console).
* **Claude Haiku 5.5 di penyedia inferensi Anda:** Kredensial inferensi server harus dapat memanggil `claude-haiku-5-5`. Untuk mengetahui apa yang dibutuhkan setiap penyedia, lihat [detail ketersediaan deteksi risiko](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/settings-and-limits#availability-details).

## Aktifkan deteksi risiko

<Steps>
  <Step title="Buka Risk detection">
    Di konsol, pilih **Risk detection** lalu klik **Turn on risk detection**.
  </Step>

  <Step title="Pilih agen">
    Hapus centang pada agen mana pun yang ingin Anda kecualikan.
  </Step>

  <Step title="Mulai pemeriksaan pertama">
    Klik **Turn on for all agents**.
  </Step>
</Steps>

<Warning>
  Pemeriksaan pertama dimulai segera. Pemeriksaan ini mengirimkan konten sesi terbaru ke penyedia inferensi Anda, dan panggilan tersebut ditagihkan kepada Anda.
</Warning>

Untuk mengetahui biaya pemeriksaan, lihat [Harga deteksi risiko](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/pricing).

Untuk mengubah agen yang ditinjau, klik **More actions** (⋯) lalu **Select agents**.

## Periksa hasilnya

Halaman **Risk detection** menampilkan **Check running** hingga pemeriksaan selesai, yang dapat memakan waktu beberapa menit. Kemudian, halaman tersebut menampilkan satu baris untuk setiap risiko dan agen, dengan risiko tinggi di urutan pertama. Pilih sebuah risiko lalu sebuah sesi untuk melihat temuan, bukti, dan perbaikan yang direkomendasikan, seperti dalam [Selidiki agen yang ditandai](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/investigate-a-flagged-agent).

Jika halaman menampilkan kesalahan, lihat [Pemecahan masalah deteksi risiko](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/troubleshooting).

## Aktifkan jeda otomatis

Untuk mengetahui agen mana yang dijeda, lihat [Jeda agen secara otomatis](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection#pause-agents-automatically).

<Warning>
  Jeda menghentikan semua sesi agen yang sedang berjalan, memblokir sesi baru, dan mengakhiri sandbox dari semua sesinya. Melanjutkan agen tidak akan mengembalikan sandbox tersebut.
</Warning>

Di halaman **Risk detection**, klik **More actions**, aktifkan **Auto-pause**, lalu konfirmasi. Untuk melanjutkan agen, administrator mengklik **Resume** di halaman agen tersebut. Pemeriksaan berikutnya dapat menjedanya lagi.

## Nonaktifkan deteksi risiko

Untuk menghentikan pemeriksaan, klik **More actions** lalu **Turn off risk detection**.

Untuk menonaktifkan fitur ini di server juga, lanjutkan terlebih dahulu agen yang dijeda yang ingin Anda jalankan lagi. Konsol tidak dapat melanjutkannya setelahnya. Kemudian, atur `serve: false` di bawah `risk_detection` dalam [file pengaturan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#where-settings-go), lalu [terapkan perubahannya](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file). Pada Docker Compose, baris `CMA_RISK_DETECTION__SERVE` di `.env` menimpa file tersebut. Hapus baris itu, lalu ikuti [langkah restart Docker Compose](https://platform.claude.com/docs/id/managed-agents/self-hosted/email#set-up-email).
