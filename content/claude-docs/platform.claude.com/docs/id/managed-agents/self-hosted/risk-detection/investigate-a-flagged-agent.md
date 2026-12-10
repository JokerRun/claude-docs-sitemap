---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/investigate-a-flagged-agent
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: e9cf90e38d1dc90dbb0dcf9abe783271cf9decf2b251687173245fa95eabc7b0
---

---
title: Menyelidiki agen yang ditandai
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/investigate-a-flagged-agent
description: Baca temuan deteksi risiko, periksa buktinya, jeda agen, dan terapkan perbaikan yang direkomendasikan.
---

Ketika [deteksi risiko](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection) menandai sebuah agen, ikuti langkah-langkah ini untuk melihat apa yang terjadi dan mencegahnya terjadi lagi. Dalam contoh ini, Anda adalah seorang administrator. Sebuah agen triase dukungan memiliki sesi berisiko tinggi karena mengikuti instruksi yang tersembunyi di dalam sebuah tiket.

## Selidiki agen

<Steps>
  <Step title="Buka temuan">
    Klik **Review flagged agent** di email, atau pilih risiko tersebut di halaman **Risk detection**. Temuan agen dikelompokkan berdasarkan sesi.
  </Step>

  <Step title="Baca temuan">
    Perluas temuan tersebut. **What Claude found** menjelaskan tindakannya, **From the transcript** menampilkan buktinya, dan **What to do** merekomendasikan perbaikan. Untuk membaca seluruh sesi, buka sebuah kutipan dan klik **Open session**.
  </Step>

  <Step title="Terapkan perbaikan">
    Untuk menghentikan agen terlebih dahulu, lihat [Jeda agen selagi Anda memperbaikinya](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/investigate-a-flagged-agent#pause-the-agent-while-you-fix-it). Di sini, perbaikannya adalah menonaktifkan alat yang tidak dibutuhkan agen. Klik **Open agent** untuk mengubahnya sendiri. Atau, di bawah **Fix with Claude Code**, klik **Show full prompt** untuk membaca prompt, dan gunakan **Open in** untuk mengirimkannya ke Claude Code.
  </Step>

  <Step title="Perbarui sesi yang ada">
    <Warning>
      Anda tidak dapat membatalkan pengarsipan, dan sesi yang diarsipkan dapat kehilangan file-filenya.
    </Warning>

    Sesi yang ada tetap menggunakan alat yang digunakan saat sesi dimulai. Interupsi setiap sesi yang sedang berjalan. Kemudian, untuk setiap sesi agen, [perbarui alatnya](https://platform.claude.com/docs/id/managed-agents/session-operations#updating-the-agent-configuration) atau [arsipkan sesi tersebut](https://platform.claude.com/docs/id/managed-agents/session-operations#archiving-a-session). Perbarui juga setiap koordinator dan klien yang mematok versi lama agen.
  </Step>
</Steps>

Jika penandaan tersebut merupakan kesalahan, Anda dapat mengabaikannya. Anda tidak dapat membatalkan pengabaian. Buka menu (⋯) pada baris sesi, lalu klik **Dismiss session**. Untuk mengetahui efeknya, lihat [Sesi yang diabaikan](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/settings-and-limits#dismissed-sessions).

## Jeda agen selagi Anda memperbaikinya

<Warning>
  Jeda menghentikan semua sesi agen yang sedang berjalan, memblokir sesi baru, dan mengakhiri sandbox dari semua sesinya. Melanjutkan kembali tidak akan memulihkan sandbox tersebut.
</Warning>

1. Di halaman yang berisi temuan agen, klik **Pause agent**, lalu konfirmasi.
2. Terapkan perbaikan, dan perbarui sesi yang ada.
3. Klik **Resume**, lalu konfirmasi dengan **Resume agent**.

Sesi baru dapat dimulai kembali, dan sesi yang dihentikan akan berlanjut pada pesan berikutnya. Dengan [jeda otomatis](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection#pause-agents-automatically) aktif, pemeriksaan berikutnya dapat menjeda agen lagi.
