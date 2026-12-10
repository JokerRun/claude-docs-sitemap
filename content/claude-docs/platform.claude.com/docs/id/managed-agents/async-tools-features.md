---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/async-tools-features
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: b65db634338a0cf08643e518ce4b6c9f951d50a33fc181de55c492175ec8ca70
---

---
title: Alat asinkron dengan fitur sesi lainnya
url: https://platform.claude.com/docs/id/managed-agents/async-tools-features
description: Periksa apakah sebuah fitur Claude Managed Agents berfungsi dengan alat asinkron, dan aturan mana yang berlaku jika fitur tersebut berfungsi.
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

Halaman ini mencantumkan cara fitur Claude Managed Agents lainnya bekerja dengan [alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools). Untuk arti “terbuka”, “penghentian”, dan “menunggu Anda”, lihat [istilah alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools#terms).

## Dukungan fitur

Tabel ini menunjukkan cara setiap fitur bekerja dalam sesi dengan alat asinkron:

| Fitur | Dengan alat asinkron |
| ----- | ----- |
| [Kebijakan izin](https://platform.claude.com/docs/id/managed-agents/permission-policies) | Didukung. Lihat [apa yang ditahan oleh persetujuan](https://platform.claude.com/docs/id/managed-agents/async-tools-safety#approvals-hold-one-call). |
| [Anggaran sesi](https://platform.claude.com/docs/id/managed-agents/budgets) | Didukung. Lihat [aturan saat batas tercapai](https://platform.claude.com/docs/id/managed-agents/async-tools-features#session-budgets). |
| [Subagen dan advisor](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration) | Didukung. Lihat [aturan untuk thread lain](https://platform.claude.com/docs/id/managed-agents/async-tools-features#subagents-workflow-runs-and-advisors). |
| [Eksekusi workflow](https://platform.claude.com/docs/id/managed-agents/workflow-runs) | Didukung. Lihat [aturan untuk thread lain](https://platform.claude.com/docs/id/managed-agents/async-tools-features#subagents-workflow-runs-and-advisors). |
| [Outcome yang didefinisikan](https://platform.claude.com/docs/id/managed-agents/define-outcomes) | Didukung. Lihat [kapan evaluasi dimulai](https://platform.claude.com/docs/id/managed-agents/async-tools-features#outcomes). |
| [Server MCP](https://platform.claude.com/docs/id/managed-agents/mcp-connector) | Didukung. Lihat [batas waktu untuk panggilan](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#how-scripts-run). |
| [Sandbox yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes) | Didukung. Terlebih dahulu, [perbarui worker Anda](https://platform.claude.com/docs/id/managed-agents/async-tools-run#update-an-existing-client). |
| [Webhook sesi](https://platform.claude.com/docs/id/managed-agents/webhooks) | Didukung, tetapi [sebuah panggilan mungkin tidak mendapatkan webhook](https://platform.claude.com/docs/id/managed-agents/async-tools-run#answer-tool-calls-as-they-arrive). |
| [Web fetch](https://platform.claude.com/docs/id/managed-agents/secure-deployment#restrict-web-search-and-web-fetch) | Didukung. Lihat [aturan untuk URL dalam hasil](https://platform.claude.com/docs/id/managed-agents/async-tools-features#web-fetch). |
| [Deployment terjadwal](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments) | Didukung. Lihat [Menjalankan sesi dengan alat asinkron](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments#run-sessions-with-async-tools). |
| [Span OpenTelemetry](https://platform.claude.com/docs/id/api/opentelemetry/spans) | Didukung. Lihat [span mana yang muncul](https://platform.claude.com/docs/id/managed-agents/async-tools-features#open-telemetry). |

## Anggaran sesi

Ketika sesi mencapai batas [anggaran sesi](https://platform.claude.com/docs/id/managed-agents/budgets)-nya, aturan berikut berlaku:

* Panggilan baru tidak berjalan. Skrip mendapatkan error untuk panggilan baru pertama yang dibuatnya.
* Skrip yang terbuka dan panggilan terbukanya dapat berlanjut, dan menambah biaya daftar sampai berakhir. Panggilan yang Anda izinkan pada batas tersebut tetap berjalan.
* Jika skrip membuat panggilan lain setelah error tersebut, server mengakhiri skrip setelah panggilan terbukanya memiliki hasil.
* Jika server telah menjeda skrip karena agen memiliki banyak output yang belum dibaca, server mengakhiri skrip tersebut setelah tidak ada panggilan thread tersebut yang berjalan atau menunggu Anda.
* Untuk mempertahankan skrip tersebut, naikkan atau hapus anggaran sebelum salah satu panggilan terbuka thread tersebut mendapatkan hasil. Untuk panggilan yang menunggu Anda, itu berarti sebelum Anda menjawabnya.
* Jika panggilan yang berjalan pada sebuah thread hanyalah [MCP Tasks](https://platform.claude.com/docs/id/managed-agents/async-tools-features#mcp-tasks), server membatalkannya dan mengakhiri skripnya. Server menutup panggilan terbuka skrip tersebut, bahkan panggilan yang menunggu Anda.

## Subagen, eksekusi workflow, dan advisor

Aturan berikut berlaku ketika sesi memiliki lebih dari satu thread:

* Panggilan subagen yang menunggu Anda langsung mencapai aliran thread utama. Hasil yang ditulis server untuk panggilan tersebut muncul di aliran subagen. Jika server menutup panggilan tersebut atau Anda menolaknya, salinan hasil error juga muncul di aliran thread utama. Salinan tersebut dapat datang sebelum event panggilan, jadi jangan memulai panggilan yang sudah memiliki hasil. Jika thread subagen diarsipkan, panggilannya mungkin tidak mendapatkan salinan.
* Subagen dapat membaca output skrip lalu menunggu tanpa membalas thread utama. Server dapat mengingatkannya sekali untuk membalas, yang menambah satu permintaan model.
* Balasan akhir subagen ke thread utama menunggu sampai giliran subagen berakhir, tetapi subagen dapat mengirim pesan lebih awal.
* [Thread sebuah eksekusi](https://platform.claude.com/docs/id/managed-agents/workflow-runs#a-runs-threads) mengikuti aturan untuk thread subagen dan dua aturan tersendiri. [Penghentian selain anggaran](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-a-turn-stops-while-scripts-are-open) menggagalkan thread, mengakhiri skripnya, dan menutup panggilan terbukanya, bahkan panggilan yang menunggu Anda. Ketika server menerima hasil thread, server juga mengakhiri skrip thread dan menutup panggilannya. Hasil yang Anda kirim untuk panggilan seperti itu dapat mengembalikan 400 setelah server mengarsipkan thread tersebut. Lihat [Selama eksekusi terbuka](https://platform.claude.com/docs/id/managed-agents/workflow-runs#while-a-run-is-open).
* Thread tetap `running` selagi berkonsultasi dengan [model advisor](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#give-the-session-an-advisor), dan sebuah pesan dapat menunggu saran tersebut.
* Alat asinkron tidak berlaku untuk thread advisor atau thread evaluasi outcome.

## Outcome

Evaluasi outcome menunggu sampai [giliran berakhir](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#when-the-session-goes-idle), begitu pula `user.define_outcome` yang Anda kirim selagi sesi dalam status `running`. Pada `requires_action`, event tersebut mendapatkan error 400.

## MCP Tasks

Server MCP dapat menjalankan panggilan sebagai **MCP Task**, yang dapat berlangsung lebih lama daripada [batas waktu biasa untuk alat MCP](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#how-scripts-run). Sementara itu, agen dapat melakukan pekerjaan lain, dan skrip mendapatkan hasilnya ketika MCP Task berakhir.

Sesi harus memiliki alat asinkron, dan server MCP harus mendukung [ekstensi MCP Tasks](https://modelcontextprotocol.io/extensions/tasks/overview) dan versi protokol `2026-07-28`. Server MCP menentukan panggilan mana yang menjadi MCP Tasks. Untuk menghubungkan server MCP, lihat [Konektor MCP](https://platform.claude.com/docs/id/managed-agents/mcp-connector) dan [Autentikasi dengan vault](https://platform.claude.com/docs/id/managed-agents/vaults).

* **Event:** MCP Task memiliki event yang sama seperti panggilan alat MCP lainnya. Event `agent.mcp_tool_result`-nya datang ketika panggilan berakhir.
* **Status:** Thread tetap `running` selagi MCP Task berjalan, sehingga runtime bertambah. Untuk mengetahui apa yang terjadi saat sesi mencapai anggarannya, lihat [Anggaran sesi](https://platform.claude.com/docs/id/managed-agents/async-tools-features#session-budgets).
* **Progres:** Agen tidak dapat melihat progres MCP Task yang sedang berjalan, bahkan jika server MCP melaporkannya.
* **Batas waktu:** Panggilan yang menjadi MCP Task dapat tetap terbuka hingga 24 jam.
* **Autentikasi ulang:** Jika sesi memerlukan autentikasi ulang sebelum MCP Task berakhir, sesi menjadi idle dengan error, dan skrip tidak mendapatkan hasilnya. Di [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#claude-managed-agents), hal itu terjadi 6 jam setelah event pengguna terakhir, jadi kirim `user.message` sebelum waktu tersebut. Pesan tersebut tidak mengautentikasi ulang thread subagen, jadi jalankan MCP Tasks yang panjang pada thread utama. Pada Claude Managed Agents pihak pertama, hal itu dapat terjadi setelah sesi berumur beberapa hari, jadi mulai MCP Tasks yang panjang dalam sesi baru.

Server Anthropic memeriksa status MCP Task sampai MCP Task berakhir. Dalam kasus seperti berikut, server Anthropic [menutup panggilan dengan hasil error](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-the-server-closes-a-call) sebagai gantinya. Pekerjaan tersebut mungkin tetap selesai di server MCP.

Tabel ini menunjukkan apakah server MCP mendapatkan permintaan untuk membatalkan MCP Task:

| Kasus | Permintaan pembatalan |
| ----- | ----- |
| Server Anthropic mengakhiri skrip, seperti pada saat interupsi | Ya |
| MCP Task meminta input, yang tidak dapat diberikan oleh sesi | Ya |
| Panggilan mencapai batas waktunya | Tidak |
| Server MCP menolak pemeriksaan status, atau pemeriksaan status terus gagal | Tidak |

## Web fetch

URL dalam hasil alat kustom mungkin tidak dihitung sebagai [URL yang muncul dalam sesi](https://platform.claude.com/docs/id/managed-agents/secure-deployment#restrict-web-search-and-web-fetch). Jika agen harus mengambil URL tersebut, periksa bahwa URL tersebut adalah URL yang Anda harapkan, lalu kirimkan dalam `user.message`.

## OpenTelemetry

Skrip tidak memiliki [span OpenTelemetry](https://platform.claude.com/docs/id/api/opentelemetry/spans), begitu pula panggilan yang tidak memiliki event. Span sebuah panggilan yang dijalankan API adalah anak dari span giliran tempat panggilan tersebut berjalan, dan dapat tumpang tindih dengan permintaan model. Span giliran mencakup satu periode `running`, sehingga giliran yang menjadi idle pada `requires_action` memiliki lebih dari satu span.
