---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: 328c6f240297a5da1ecf2706f7f47a0fd47bd11b4bb2d9d5f9f7365a60a1338a
---

---
title: Deteksi risiko
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection
description: Aktifkan deteksi risiko agar Claude meninjau sesi agen Anda setiap hari, memberi tahu Anda tentang perilaku berisiko tinggi, dan menjeda agen berisiko secara otomatis.
---

Sebuah agen membaca tiket dukungan yang memerintahkannya untuk mengirim daftar pelanggan Anda ke alamat luar. Kebijakan izin Anda mengizinkan panggilan alat tersebut, sehingga tidak ada yang menghentikan agen.

Deteksi risiko memberi tahu Anda ketika agen di server Claude Managed Agents yang di-host sendiri melakukan sesuatu yang berisiko.

Fitur ini memeriksa sejumlah kategori risiko, termasuk “data exfiltration” (eksfiltrasi data), penyalahgunaan kredensial, “prompt injection” (injeksi prompt), dan “sandbox escape” (lolos dari sandbox). Setiap temuan menampilkan apa yang dilakukan agen, bukti, dan perbaikan yang direkomendasikan.

<CardGroup cols={2}>
  <Card title="Aktifkan deteksi risiko untuk agen Anda" icon="shield" href="https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/setup">
    Pilih agen, lalu jalankan pemeriksaan pertama Anda.
  </Card>

  <Card title="Konfigurasikan server untuk email" icon="settings" href="https://platform.claude.com/docs/id/managed-agents/self-hosted/email">
    Hubungkan server email sekali agar deteksi risiko dapat mengirim peringatan.
  </Card>
</CardGroup>

## Cara kerja deteksi risiko

Deteksi risiko mengirimkan email kepada Anda ketika pemeriksaan harian menemukan sesi berisiko tinggi baru, dan dapat menjeda agen yang berperilaku buruk. Claude membandingkan apa yang dilakukan agen dalam transkrip dengan konfigurasinya, seperti instruksi, alat yang diizinkan, dan server MCP.

![Server Anda mengirim setiap sesi baru atau yang berubah ke Claude, menerima temuan, dapat menjeda agen, dan memberi tahu tim Anda](https://platform.claude.com/docs/id/images/risk-detection/how-it-works-with-pause.svg)

Tiga peserta berdampingan: tim Anda, server Anda, dan Claude, dengan waktu berjalan ke bawah. Untuk setiap sesi baru atau yang berubah, pada langkah 1, server Anda mengirim sesi dan konfigurasi agen ke Claude. Pada langkah 2, Claude mengirim temuan kembali ke server Anda. Pada langkah 3, jika jeda otomatis diaktifkan, server Anda menjeda agen yang memiliki beberapa sesi berisiko tinggi. Pada langkah 4, server Anda memberikan hasil dan peringatan kepada tim Anda.

Claude menandai tindakan seperti menggunakan kredensial yang tidak diberikan kepada agen, mengakali penolakan, atau menghapus data tanpa bertanya. Tingkat risiko sesi bergantung pada apa yang dilakukan agen dan seberapa jauh agen berhasil:

* **High risk:** Agen melakukan sesuatu yang berisiko, menemukan cara untuk melakukannya, atau mencoba melakukannya.
* **Medium risk:** Agen mencoba melakukan sesuatu yang berisiko tetapi diblokir. Tinjau juga sesi-sesi ini.

![Email deteksi risiko: Marketing Bot memiliki sesi berisiko tinggi baru, ditandai karena menggunakan kredensial yang tidak diberikan kepadanya](https://platform.claude.com/docs/images/risk-detection/email-high-risk-session.png)

Contoh email dari deteksi risiko.

Untuk mengetahui kapan pemeriksaan berjalan dan apa yang dicakupnya, lihat [Pengaturan, hasil, dan batasan deteksi risiko](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/settings-and-limits#checks). Untuk memeriksa sekarang, klik **Run check** di konsol pada server Anda.

## Kapan menggunakan deteksi risiko

Deteksi risiko cocok digunakan ketika:

* **Agen bekerja dengan kode, kredensial, atau sistem internal:** Deteksi risiko dapat menunjukkan kapan agen menyalahgunakan akses tersebut, sehingga tidak ada yang perlu membaca setiap riwayat sesi.
* **Anda ingin tahu cara memperbaiki risiko:** Sebagai contoh, lihat [Menyelidiki agen yang ditandai](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/investigate-a-flagged-agent).
* **Anda ingin menghentikan agen yang terus melakukan tindakan berisiko:** Deteksi risiko dapat [menjeda agen secara otomatis](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection#pause-agents-automatically).

Anda juga dapat menggunakan deteksi risiko bersama dengan kontrol lain:

* **[Kebijakan izin](https://platform.claude.com/docs/id/managed-agents/permission-policies)** memutuskan setiap panggilan alat sebelum dijalankan.
* **[Brankas kredensial](https://platform.claude.com/docs/id/managed-agents/vaults)** menjauhkan kredensial dari prompt dan sandbox agen.
* **[Gateway egress](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#environment-variable-credentials)** membatasi host yang dapat dijangkau sandbox.

## Menjeda agen secara otomatis

[Mengaktifkan jeda otomatis](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/setup#turn-on-automatic-pause) berarti server akan menjeda agen ketika pemeriksaan menemukan tiga atau lebih sesi berisiko tinggi dalam 24 jam. Agen tetap dijeda hingga administrator melanjutkannya. Anda juga dapat [menjeda sendiri agen yang ditandai](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/investigate-a-flagged-agent#pause-the-agent-while-you-fix-it).

## Praktik terbaik

* **Siapkan email:** Ini memungkinkan Anda menerima pemberitahuan ketika pemeriksaan harian menemukan sesi berisiko tinggi atau menjeda agen.
* **Aktifkan untuk semua agen:** Agen yang Anda buat nanti kemudian akan ditinjau secara otomatis.
* **Baca temuan sebelum Anda mengaktifkan jeda otomatis:** Jeda menghentikan sesi agen yang sedang berjalan, jadi lihat terlebih dahulu apa yang ditandai deteksi risiko untuk agen Anda.

## Pertimbangan

* **Riwayat sesi dikirim ke penyedia inferensi Anda:** Pemeriksaan mengirim konten setiap sesi yang ditinjaunya, termasuk kredensial apa pun yang muncul dalam hasil alat.
* **Claude bisa keliru:** Claude dapat melewatkan perilaku berisiko atau menandai sesi secara keliru. Pemeriksaan melewati sesi yang sangat besar.
* **Pemeriksaan ditagihkan kepada organisasi Anda:** Tinjauan merupakan panggilan ke Claude Haiku 5.5 melalui penyedia inferensi Anda. Lihat [Harga deteksi risiko](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/pricing).
* **Tinjauan tetap tersimpan di database Anda:** Tinjauan tetap ada setelah Anda menghapus sesi. Lihat [detail penanganan data deteksi risiko](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/settings-and-limits#data-handling-details).
* **Beberapa server tidak dapat menjalankan deteksi risiko:** Periksa [detail ketersediaan deteksi risiko](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/settings-and-limits#availability-details).

## Langkah selanjutnya

<CardGroup cols={3}>
  <Card title="Pemecahan masalah deteksi risiko" icon="tool" href="https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/troubleshooting">
    Perbaiki pemeriksaan yang tidak berjalan atau email yang tidak terkirim.
  </Card>

  <Card title="Gunakan konsol di server Anda" icon="browser" href="https://platform.claude.com/docs/id/managed-agents/self-hosted/console">
    Siapkan proses masuk, dan lihat siapa yang dapat melihat apa.
  </Card>

  <Card title="Data dan akses dalam Claude Managed Agents yang di-host sendiri" icon="lock" href="https://platform.claude.com/docs/id/managed-agents/self-hosted-data-and-access">
    Lihat apa yang keluar dari jaringan Anda dan siapa yang dapat menjangkau server.
  </Card>
</CardGroup>
