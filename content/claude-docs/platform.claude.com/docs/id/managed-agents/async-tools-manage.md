---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/async-tools-manage
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: bb883ef55efcbd3e42d9cef7ec9605b8b57d5a771dbb7bae5574e7e0e1ebc69f
---

---
title: Mengelola sesi dengan alat asinkron
url: https://platform.claude.com/docs/id/managed-agents/async-tools-manage
description: Kirim pesan, dapatkan laporan, akhiri pekerjaan lebih awal, atau sambungkan ulang selagi panggilan alat sesi berjalan.
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

Misalkan sebuah deploy telah berjalan selama 10 menit, dan pengguna Anda menanyakan sejauh mana kemajuannya lalu membatalkannya.

Halaman ini membahas tugas-tugas yang muncul dalam sesi dengan [alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools) selagi [skrip dan panggilan alat milik agen masih terbuka](https://platform.claude.com/docs/id/managed-agents/async-tools#terms).

## Sebelum Anda mulai

Anda memerlukan sesi dan klien yang menjawab panggilan alatnya, seperti yang dijelaskan di [Menjalankan sesi dengan alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools-run).

## Mengirim pesan saat panggilan terbuka

Kirim event `user.message` tanpa menunggu sesi menjadi idle. Agen dapat membacanya dan merespons sebelum skripnya berakhir, atau dapat membaca pesan tersebut nanti. Balasannya mungkin baru datang setelah sebuah skrip memberikan output. Jika agen memulai skrip atau penantian dalam respons yang sama, balasan tersebut mungkin tidak pernah sampai kepada Anda sebagai event `agent.message`. Lihat [Mendapatkan laporan dari agen](https://platform.claude.com/docs/id/managed-agents/async-tools-manage#get-a-report-from-the-agent).

Pesan tidak mengizinkan ataupun menolak panggilan. Pesan tidak menutup panggilan ataupun mengakhiri skrip, kecuali setelah penghentian tertentu. Lihat [apa yang dilakukan setiap penghentian terhadap skrip](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-a-turn-stops-while-scripts-are-open).

API menerima `user.message` pada `requires_action`. API tetap [menolak pesan dalam beberapa kasus](https://platform.claude.com/docs/id/managed-agents/async-tools-errors#while-you-send-a-message).

[`system.message`](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#send-system-messages) yang Anda kirim bersama hasil panggilan dapat berlaku sebelum agen membaca output skrip.

## Mendapatkan laporan dari agen

Teks yang ditulis agen dalam respons yang sama dengan skrip atau penantian mungkin tidak memiliki event `agent.message`. Agar laporan lebih mungkin diberikan selagi skrip terbuka, kirim pesan yang memintanya.

Alat kustom tidak dapat mengirim progres selagi berjalan karena sebuah panggilan hanya memiliki satu hasil. Untuk memberikan pembaruan kepada agen, kirim pesan. Thread utama membacanya, bahkan jika subagen yang membuat panggilan tersebut.

## Mengakhiri panggilan alat kustom lebih awal

Tetapkan [batas waktu Anda sendiri untuk setiap panggilan](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#how-scripts-run) yang dijawab oleh kode Anda. Agen mungkin memanggil alat tersebut lagi setelah Anda mengakhiri sebuah panggilan, jadi pastikan panggilan berulang aman. Untuk mengakhiri panggilan pada batas tersebut atau atas permintaan pengguna, ikuti langkah-langkah berikut:

1. Hentikan pekerjaan di kode Anda sendiri.
2. Kirim [event `user.custom_tool_result`](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#return-a-custom-tool-result) dengan `is_error` (java, php: `isError`; csharp, go: `IsError`) diatur ke `true`. Dalam teksnya, nyatakan bahwa Anda menghentikan panggilan tersebut dan apakah Anda mengetahui hasilnya.

Skrip yang membuat panggilan tersebut mendapatkan error, dan skrip lain agen tetap berlanjut. Jika panggilan masih menunggu konfirmasi Anda, tolak panggilan tersebut alih-alih mengirim hasil.

## Menginterupsi agen

Sebuah [event `user.interrupt`](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#interrupt-the-agent) mengakhiri setiap skrip terbuka dari thread yang dijangkaunya dan menutup panggilan terbuka skrip-skrip tersebut. Untuk mengetahui thread mana yang dijangkau oleh interupsi, lihat [Menginterupsi thread sesi](https://platform.claude.com/docs/id/managed-agents/session-threads#interrupt-a-session-thread).

## Meminta agen mengakhiri satu skrip

Untuk mengakhiri hanya sebagian pekerjaan thread utama, kirim `user.message` yang meminta agen untuk mengakhirinya. Agen dapat melihat daftar skrip terbuka di thread tersebut dan mengakhiri salah satunya. Server kemudian [menutup panggilan terbuka skrip tersebut](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-the-server-closes-a-call). Agen mungkin tidak melakukan ini, jadi jika sebuah skrip harus berakhir, [interupsi agen](https://platform.claude.com/docs/id/managed-agents/async-tools-manage#interrupt-the-agent).

## Menyambung ulang ke sesi

Ikuti [Menyambung ulang tanpa kehilangan event](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#reconnect-without-missing-events), tetapi jangan lewati panggilan dalam riwayat. Sebuah panggilan dapat menunggu Anda selagi thread dalam status `running`, sehingga event idle terbaru mungkin tidak mencantumkannya.

Untuk menemukan dan menjawab panggilan yang masih menunggu Anda, ikuti langkah-langkah berikut:

1. [Cantumkan thread](https://platform.claude.com/docs/id/managed-agents/session-threads#list-threads), lalu [cantumkan event setiap thread](https://platform.claude.com/docs/id/managed-agents/session-threads#session-thread-events) dari awal. Sebuah event bisa jadi baru dapat dibaca setelah event yang mengikutinya, jadi jangan melanjutkan dari event terakhir yang Anda baca.
2. Kumpulkan panggilan alat kustom dan panggilan yang `evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`)-nya adalah `ask`. Simpan satu entri untuk setiap panggilan, karena thread utama juga mencantumkan panggilan subagennya.
3. Buang setiap panggilan yang memiliki hasil pada thread yang membuatnya. Buang juga setiap panggilan bawaan atau MCP yang memiliki konfirmasi di sana.
4. Buang setiap panggilan yang dibuat oleh thread yang `terminated`, karena thread tersebut tidak menerima input lebih lanjut.
5. Buang setiap panggilan yang dibuat oleh thread idle jika event `session.thread_status_idle` terbaru thread tersebut memiliki `retries_exhausted`. Cocokkan event dengan thread berdasarkan `session_thread_id` (java: `sessionThreadId`; php: `sessionThreadID`; csharp, go: `SessionThreadID`). Server [menutup panggilan tersebut ketika thread berjalan lagi](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-an-error-comes-as-a-thread-starts-to-run-again).
6. Periksa sisanya terhadap [catatan Anda sendiri tentang panggilan yang telah Anda mulai](https://platform.claude.com/docs/id/managed-agents/async-tools-run#handle-failures), dan jangan memulai lagi panggilan yang sudah tercatat. Kirim hasilnya ketika Anda memilikinya. Jika pekerjaan hilang, kirim hasil error yang menyatakan bahwa hasilnya tidak diketahui.
7. Jawab panggilan yang tersisa. Panggilan alat kustom yang sudah Anda izinkan tetap menampilkan `ask`, jadi jalankan panggilan tersebut dan [kembalikan hasil alat kustom](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#return-a-custom-tool-result) tanpa konfirmasi lagi.
