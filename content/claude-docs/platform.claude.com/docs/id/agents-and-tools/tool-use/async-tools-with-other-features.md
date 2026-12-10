---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: 3e546157a8154e6a837698bf3f275ffa64532e9f70ad746e9ecf43e15a9435b7
---

---
title: Alat asinkron dengan fitur lain
url: https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features
description: Periksa apakah suatu fitur Messages API berfungsi dengan alat asinkron, dan aturan mana yang berlaku jika berfungsi.
---

Halaman ini mencantumkan cara fitur Messages API lainnya bekerja dengan [alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools).

## Dukungan fitur

Untuk istilah yang digunakan halaman ini, lihat [Istilah](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools#terms) di Alat asinkron.

Tabel ini menunjukkan fitur lain mana yang bekerja dengan alat asinkron dan bagaimana caranya:

| Fitur | Dengan alat asinkron |
| ----- | ----- |
| [Caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) | Didukung: lihat [apa yang memengaruhi cache](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#prompt-caching). |
| [Pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking) | Didukung: lihat [suntingan mana yang gagal dalam pemeriksaan prefiks](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#preserved-thinking). |
| [Memaksa penggunaan alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools#forcing-tool-use) | Didukung jika model dan pengaturan thinking mengizinkan penggunaan alat secara paksa. Pilihan paksa [dapat memilih alat wait](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#declare-the-wait-tool). |
| [Output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) | Didukung: lihat [cara mengetahui kapan pekerjaan telah selesai](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#structured-outputs). |
| [Penghitungan token](https://platform.claude.com/docs/id/build-with-claude/token-counting) | Didukung, dengan aturan yang sama seperti request Messages. Penghitungan mencakup alat wait, teks yang ditambahkan API ke hasil, dan panggilan apa pun yang masih diterima Claude setelah ringkasan compaction. |
| [Pengeditan konteks](https://platform.claude.com/docs/id/build-with-claude/context-editing) | Didukung. `clear_tool_uses_20250919` membiarkan setiap panggilan asinkron dan semua hasilnya tetap di tempatnya bahkan setelah panggilan berakhir. Hal itu [memengaruhi cache](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#prompt-caching). |
| [Compaction sesuai permintaan](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand) | Tidak tersedia. Dengan hasil running atau hasil susulan di `messages`, request yang mengatur `compaction` mengembalikan error 400, bahkan setelah setiap panggilan berakhir. |
| [Compaction pada ambang batas token](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold) | Didukung. Suntingan `compact_20260112` bukan parameter `compaction`. Lihat [pesan mana yang perlu dipertahankan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#compaction-at-a-token-threshold). |
| [Thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads) | Didukung dengan batasan: lihat [Alat asinkron pada thread pesan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#async-tools-on-a-message-thread). |
| [Perubahan alat di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#mid-conversation-tool-changes) | Didukung: lihat [apa yang berlaku untuk alat yang Anda tambahkan atau tarik](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#mid-conversation-tool-changes). |
| [Fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#server-side-fallback) | Didukung dengan batasan: lihat [Model fallback](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#fallback-models). |
| [Alat server](https://platform.claude.com/docs/id/agents-and-tools/tool-use/server-tools), [konektor MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector), dan [pemanggilan alat secara programatik](https://platform.claude.com/docs/id/agents-and-tools/tool-use/programmatic-tool-calling) | Didukung dengan batasan. Panggilan-panggilannya [tidak dapat menjadi asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#which-calls-can-be-async). Untuk apa yang dikirim di sampingnya, lihat [Dengan alat server dalam permintaan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#with-server-tools-in-the-request). |
| [Alat advisor](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool) | Didukung. `model` advisor harus [mendukung alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools#availability-feature-support) jika request memiliki alat wait, hasil running, atau hasil susulan. Jika tidak, request mengembalikan error 400. |
| [Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks) | Hanya tersedia untuk organisasi Claude Enterprise: lihat [Batasan saat ini](https://platform.claude.com/docs/id/manage-claude/inference-hooks#current-limitations). Untuk apa yang diterima server keamanan AI, lihat [Isi transkrip](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#what-the-transcript-contains). |
| [Pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing) | Tidak tersedia. Dalam batch, request dengan alat wait atau `status` berakhir dengan hasil `errored`. |
| [Tool runner (SDK)](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner) | Tidak tersedia. Panggil Messages API secara langsung seperti di [Membangun loop alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-loop). |

## Caching prompt

Hasil susulan diletakkan di akhir `messages`, sehingga biasanya tidak mengubah apa pun yang sudah di-cache. Hal-hal berikut memengaruhi cache:

* **Respons kosong atau hilang.** Setelah respons kosong atau [respons yang Anda hilangkan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-async-tool-calls#after-a-response-that-you-leave-out), hasil susulan dapat membatalkan cache mulai dari hasil sebelumnya.
* **Respons yang berakhir pada blok `compaction`.** Hasil susulan tepat setelah respons semacam itu dapat membatalkan cache mulai dari hasil terbaru panggilan sebelum blok tersebut.
* **Menambahkan alat wait.** Hal ini mengubah `tools`, yang membatalkan cache. Deklarasikan alat wait pada request pertama.
* **Pembersihan hasil alat.** Hasil panggilan asinkron dapat membuat prompt tetap melebihi pemicu `input_tokens` (default). Setiap hasil biasa yang baru kemudian dapat membuat `clear_tool_uses_20250919` membersihkan hasil yang lebih lama, yang membatalkan cache setiap kali. Atur `clear_at_least` untuk membersihkan dalam batch yang lebih besar.
* **Penantian yang lama.** Penantian yang melebihi masa berlaku cache akan kehilangan cache.

Untuk mempertahankan cache selama penantian yang lama, kirim request sebelumnya lagi dengan `max_tokens: 0` sebelum cache kedaluwarsa. Request sebelumnya adalah request yang dijawab Claude dengan panggilan wait. [Memanaskan cache terlebih dahulu](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#pre-warming-the-cache) mencantumkan request yang tidak dapat menggunakan `max_tokens: 0`.

## Preserved thinking

Hasil running dan hasil susulan adalah konten baru di akhir percakapan, sehingga keduanya lolos [pemeriksaan prefiks](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks). Beberapa pengeditan dapat membuatnya gagal, seperti berikut:

* Menambahkan entri alat wait atau mengeditnya
* Mengedit hasil yang muncul sebelum respons dengan blok thinking
* Setelah [ringkasan compaction](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold), menghapus atau mengedit panggilan yang masih berjalan pada titik tersebut atau hasil terbaru panggilan itu sebelumnya

[Akibat dari pemeriksaan prefiks yang gagal](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#outcomes) bergantung pada model.

## Output terstruktur

Dengan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs), Claude dapat mengakhiri gilirannya selagi suatu panggilan berjalan, sehingga respons JSON tidak selalu merupakan jawaban akhir. Berikan skema Anda sebuah field yang menyatakan apakah pekerjaan telah selesai, atau periksa panggilan Anda sendiri yang sedang berjalan sebelum Anda memperlakukan respons sebagai final.

## Compaction pada ambang token

Biasanya, Anda dapat menghapus pesan-pesan yang muncul sebelum blok `compaction`. Dengan alat asinkron, jika suatu panggilan masih berjalan pada blok tersebut, pertahankan pesan-pesan itu agar panggilan tetap dapat menerima hasil. Pertahankan bahkan setelah panggilan berakhir. [Ketika panggilan alat asinkron masih berjalan](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#when-an-async-tool-call-is-still-running) di Compaction pada ambang token berisi aturannya, termasuk kapan Anda dapat menghapus pesan-pesan tersebut lagi.

## Alat asinkron pada thread pesan

Thread pesan berumur pendek (lihat [Berapa lama thread bertahan](https://platform.claude.com/docs/id/build-with-claude/message-threads#lifetime)), sehingga panggilan yang berjalan selama beberapa menit dapat bertahan lebih lama daripada thread, dan permintaan dengan hasil susulannya kemudian mengembalikan error 404. Jika hal itu akan terjadi pada sebagian besar hasil susulan Anda, kirim percakapan tanpa `thread`.

Sebuah thread dimulai dengan permintaan create, dan setiap permintaan berikutnya adalah permintaan continue. Ikuti aturan berikut:

* **Deklarasikan alat wait pada permintaan create.** Permintaan continue tidak dapat mengirim `tools`. Jika Anda tidak mendeklarasikannya, putar ulang percakapan dalam permintaan create baru yang mendeklarasikannya. Hal itu mengubah `tools`, sehingga pada beberapa model Anda [tidak menyertakan blok `thinking`](https://platform.claude.com/docs/id/build-with-claude/message-threads#what-to-send).
* **Letakkan hasil susulan di awal.** Kirim hasil running atau hasil susulan pada permintaan continue seperti pesan baru lainnya. Hasil susulan ditempatkan di pesan pertama permintaan. Di pesan tersebut, hasil susulan ditempatkan sebelum teks apa pun. Di tempat lain dalam `messages`, hal itu dapat menyebabkan error 404 atau [error `unexpected tool_use_id`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors#unexpected-tool-use-id-found-in-tool-result-blocks).
* **Bersiaplah untuk error 404.** Permintaan continue yang mengirim hasil dapat mengembalikan error 404 dengan kode `thread_not_found`. Bersiaplah untuk hal ini setiap kali Anda mengirim hasil susulan. Hal ini dapat terjadi bahkan pada thread yang baru saja Anda gunakan. Beberapa thread sama sekali tidak menerima hasil susulan, dan hanya error ini yang memberi tahu Anda hal tersebut.
* **Putar ulang untuk memulihkan.** [Putar ulang percakapan](https://platform.claude.com/docs/id/build-with-claude/message-threads#recover) dari salinan Anda sendiri dalam permintaan create baru yang menyertakan hasil tersebut. Permintaan create menerima setiap hasil yang diterima oleh permintaan tanpa `thread`. Thread baru juga dapat kedaluwarsa, dan pada beberapa thread setiap permintaan dengan hasil berikutnya akan mengembalikan error itu lagi.

Antisipasi error tersebut untuk hasil-hasil berikut:

* Hasil running atau hasil susulan untuk alat yang didefinisikan oleh blok `tool_addition`
* Hasil susulan pada thread yang dimulai dari blok `compaction`
* Hasil running atau hasil susulan setelah respons dengan [panggilan alat server yang belum selesai](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#with-server-tools-in-the-request), panggilan konektor MCP, atau eksekusi kode Claude
* Hasil susulan setelah respons yang mengakhiri giliran pada thread yang `tools`-nya memiliki alat server

Jika suatu panggilan masih berjalan pada blok `compaction`, kirim percakapan tanpa `thread`: lihat [Pada thread pesan](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#on-a-message-thread) di Compaction pada ambang token.

## Perubahan alat di tengah percakapan

Dengan [perubahan alat di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#mid-conversation-tool-changes), alat kustom yang didefinisikan oleh blok `tool_addition` dapat memiliki panggilan asinkron. Suatu panggilan tetap menerima hasil susulan setelah blok `tool_removal` menarik alatnya.

Dalam request dengan hasil running atau hasil susulan, alat wait harus tersedia setelah pesan terakhir. Jika tidak, request mengembalikan [error 400](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors#must-leave-the-wait-tool-available-after-its-last-message).

Untuk menghentikan Claude agar tidak memanggil alat kustom, pertahankan definisinya dan tarik alat tersebut dengan blok `tool_removal`. [Perubahan alat di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#mid-conversation-tool-changes) masih dalam tahap beta. Pada model yang tidak mendukungnya, jawab panggilan berikutnya ke alat tersebut dengan hasil `failed` yang menyatakan bahwa alat tersebut tidak lagi tersedia.

## Model fallback

Aturan berikut berlaku untuk permintaan dengan alat wait, hasil running, atau hasil susulan:

* Setiap model yang Anda cantumkan dalam `fallbacks` harus [mendukung alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools#availability-feature-support), atau permintaan akan mengembalikan error 400.
* Dengan `fallbacks: "default"`, API melewati model fallback yang tidak mendukungnya. Jika hal itu menyebabkan tidak ada model fallback untuk kategori penolakan tersebut, penolakan tetap berlaku.
* Model yang Anda [gunakan sebagai fallback di sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#client-side-fallback) juga harus mendukungnya.

## Dengan alat server dalam permintaan

Sebuah respons dapat memiliki blok `server_tool_use` atau `mcp_tool_use` tanpa hasil: tidak ada blok berikutnya dalam respons yang memiliki `id`-nya sebagai `tool_use_id`. API menjalankan panggilan tersebut saat Anda mengirim permintaan berikutnya. Apa yang Anda kirim bergantung pada `stop_reason` respons:

* **`pause_turn`:** Kirim kembali respons tanpa pesan `user` setelahnya (lihat [`pause_turn`](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#pause-turn) di Alasan berhenti dan fallback). Kirim hasil susulan setelah respons berikutnya yang tidak dijeda. API menerima hasil susulan bersama respons yang dijeda, tetapi Claude mungkin memperlakukannya sebagai teks dalam output alat lain, memberi tahu pengguna, dan menunggu.
* **`tool_use`:** Seperti biasa, jawab blok `tool_use` respons dalam satu pesan `user`. Hasil pertama dapat berupa hasil running, dan hasil susulan dari panggilan sebelumnya dapat ditempatkan di pesan yang sama. Jangan [menahan panggilan wait](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#answer-a-wait-call).
* **Nilai lain, seperti `max_tokens`:** Jangan sertakan respons tersebut dalam `messages`. Lihat [Setelah respons yang Anda hilangkan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-async-tool-calls#after-a-response-that-you-leave-out).

Dengan pemanggilan alat terprogram, blok `tool_use` yang [field `caller`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/programmatic-tool-calling#the-caller-field-in-responses)-nya menyebut eksekusi kode adalah panggilan yang dibuat oleh kode Claude. Panggilan tersebut tidak dapat bersifat asinkron, jadi jawablah dengan hasil final. Hasil susulan dari panggilan lain dapat ditempatkan di pesan yang sama.

Selama panggilan alat server, panggilan konektor MCP, atau eksekusi kode Claude belum selesai, pesan `user` hanya dapat berisi blok `tool_result`. Simpan teks pengguna hingga sebuah respons tidak menyisakan satu pun yang belum selesai. Lihat [Ketika alat server masih menunggu](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#when-a-server-tool-is-still-waiting) di Alasan berhenti dan fallback.
