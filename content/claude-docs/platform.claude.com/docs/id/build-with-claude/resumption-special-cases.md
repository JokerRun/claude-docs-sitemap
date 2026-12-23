---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: c03950a98782bd99b66b54ae5acc1604f8224211af1aff56182b0d6154f1ec5c
---

---
title: Resumable Messages dengan fitur lain
url: https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases
description: Cari aturan untuk SDK, alat, thread pesan, Message Batches, dan fitur lain ketika permintaan mengaktifkan Resumable Messages.
featureMetadata:
  status: beta
  betaHeader: resumption-2026-10-08
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-opus-4-8
  supportedPlatforms:
    Claude API: beta
    Amazon Bedrock:
      availability: beta
      note: Tidak tersedia di AWS GovCloud.
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: Hanya melalui InvokeModel (bukan Converse). Tidak tersedia di AWS GovCloud.
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

Aturan-aturan ini berlaku untuk permintaan yang mengaktifkan [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption). Aturan ini menggantikan langkah-langkah di halaman fitur lain untuk penghentian yang sama.

Resumable Messages berada dalam tahap beta. Ini adalah fitur beta, yang disediakan berdasarkan perjanjian Anda dengan Anthropic, seperti [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan bagian Beta Services dari [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms).

## Helper SDK

SDK menerima `resumption` dalam metode Messages beta-nya. Aturan berikut berlaku ketika Anda [melanjutkan giliran](https://platform.claude.com/docs/id/build-with-claude/resumption#resume-a-turn) dengan SDK:

* Tanpa pelanjutan otomatis, [tool runner](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner) berhenti pada `max_tokens` atau server timeout.
* Untuk melanjutkan pada [helper thread](https://platform.claude.com/docs/id/build-with-claude/message-threads#sdk-helper-handles), jalankan kembali tool runner milik thread tersebut atau kirim permintaan tanpa pesan.
* [Middleware fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback) mengembalikan error untuk permintaan yang mengaktifkan Resumable Messages. Gunakan [fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback) jika tersedia.

Aturan-aturan ini berlaku ketika klien memiliki [middleware SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/middleware) yang [melanjutkan secara otomatis](https://platform.claude.com/docs/id/build-with-claude/resumption#resume-automatically):

* Tool runner dan helper thread melanjutkan giliran untuk Anda.
* Ketika sebuah giliran mencapai batas Anda atau tidak memiliki token, Anda mendapatkan giliran tersebut apa adanya. Blok yang belum lengkap ada di [`incomplete_content`](https://platform.claude.com/docs/id/build-with-claude/resumption-responses#response-fields), dan `content` bisa kosong.
* Jika permintaan pelanjutan gagal, panggilan mengembalikan error-nya tanpa token, jadi mulai ulang giliran tersebut.
* `usage` adalah total dari giliran tersebut. Jika lebih dari satu model melayani giliran tersebut, `usage` mencakup model terakhir, dan `usage.iterations` mencakup semuanya.
* Pelanjutan otomatis tidak berlaku untuk penghitungan token, Message Batches API, atau permintaan tempat Anda menetapkan `thread` (csharp, go: `Thread`) tanpa helper thread.
* Pelanjutan otomatis tidak berfungsi bersama middleware fallback.
* Hanya permintaan pertama dari sebuah giliran yang dapat [melakukan fallback di server](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals#server-side-fallback).

## Alat klien

Sebuah giliran dapat dijeda di dalam pemanggilan alat. Jangan mem-parsing atau menjalankan pemanggilan yang belum lengkap.

1. Selama giliran dijeda, kirim kembali setiap blok `tool_use` yang sudah lengkap bersama blok yang sudah lengkap lainnya, tanpa `tool_result`.
2. Ketika `stop_reason` adalah `tool_use`, jalankan pemanggilan dari setiap respons dalam giliran tersebut, kecuali [pemanggilan yang dilewati](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals#fallback-blocks). Respons terakhir mungkin tidak berisi blok `tool_use`.
3. Dalam pesan `user` baru, kirim satu `tool_result` untuk setiap pemanggilan yang Anda jalankan. Biarkan `resumption` tetap aktif, dan jangan sertakan token-nya.

## Alat server

[Respons `pause_turn`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/server-tools#the-server-side-loop-and-pause-turn) memiliki `stop_details.resumption` dan tidak memiliki blok yang belum lengkap. [Lanjutkan dengan token-nya](https://platform.claude.com/docs/id/build-with-claude/resumption#resume-a-turn), dan API menjalankan setiap pemanggilan alat server yang belum memiliki hasil, kecuali [pemanggilan yang dilewati](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals#fallback-blocks). Jika tidak ada token, lihat [Respons tidak memiliki token](https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting#the-response-has-no-token).

Jika sebuah respons dalam giliran tersebut mengembalikan [objek `container`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool#container-reuse), kirim ID container terbaru pada setiap permintaan pelanjutan.

## Thread pesan

Sebuah [thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads) menyimpan blok yang sudah lengkap, dan Anda menyimpan token-nya. Penyimpanan server sebuah thread kedaluwarsa jauh sebelum token kedaluwarsa, jadi simpan juga percakapan dan blok yang sudah lengkap. Jika sebuah giliran berakhir tanpa blok yang sudah lengkap dan Anda tidak melanjutkannya, simpan pesan `assistant`-nya dengan `content` kosong di salinan percakapan Anda. Kirim header beta `message-threads-2026-08-12` dan `resumption-2026-10-08` pada setiap permintaan dalam thread tersebut.

Untuk melanjutkan, kirim permintaan continue dari respons yang dijeda terbaru, dengan `messages` kosong dan token-nya. Jangan sertakan `system` dan `tools`:

```json Resuming request on a thread
{
  "model": "claude-opus-5-6",
  "max_tokens": 32768,
  "messages": [],
  "thread": { "type": "continue", "previous_message_id": "msg_01XFDUDYJgAACzvnptvVoYEL" },
  "resumption": { "type": "enabled", "token": "Er0BCkYIBxgC..." }
}
```

Sebuah respons pada thread mungkin tidak mendapatkan token. Jika tidak ada token, lihat [Respons tidak memiliki token](https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting#the-response-has-no-token).

### Error thread

Jika permintaan continue mengembalikan `error_code` yang diawali dengan `thread_`, ikuti [tabel error thread](https://platform.claude.com/docs/id/build-with-claude/message-threads#errors), dengan tambahan berikut:

* Untuk melanjutkan dengan percakapan lengkap, di thread baru atau tanpa `thread`, sertakan `system`, `tools`, giliran-giliran sebelumnya, blok yang sudah lengkap, token yang sama, dan header beta yang sama.
* Batasan pada [field yang dapat diubah](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#fields-that-can-change) juga berlaku di thread baru.
* Jika Anda menerima respons yang lebih baru, tangani sebagai respons berikutnya dari giliran tersebut. Jika respons itu dijeda, gunakan token-nya sejak saat itu.

Untuk kode `resumption_`, error 429, atau error 5xx, lihat [Pemecahan masalah Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting).

## Message Batches

Resumable Messages tidak tersedia di [Message Batches](https://platform.claude.com/docs/id/build-with-claude/batch-processing). Permintaan batch yang mengaktifkannya akan berjalan tanpa fitur tersebut, sehingga responsnya tidak memiliki token pelanjutan. Permintaan batch yang mengirimkan token akan gagal dengan `resumption_token_unusable`.

## Fitur lain

| Fitur | Dengan Resumable Messages diaktifkan |
| ----- | ----- |
| [Pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking) | Blok `thinking` yang belum lengkap tidak memiliki signature. Signature tiba saat blok tersebut lengkap. |
| [Penggunaan alat paksa](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools#forcing-tool-use) | `tool_choice` berlaku untuk giliran tersebut, sehingga model yang dijeda tidak dipaksa untuk melakukan pemanggilan lain. |
| [Pengeditan konteks](https://platform.claude.com/docs/id/build-with-claude/context-editing) | Permintaan dengan token `available` mengulangi pengeditan sebelumnya. Permintaan tersebut hanya membuat pengeditan baru setelah hasil alat server. |
| [Fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback) | Lihat [Aturan fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals#server-side-fallback) di Penolakan dan fallback dengan Resumable Messages. |
| [Penghitungan token](https://platform.claude.com/docs/id/build-with-claude/token-counting) | Endpoint menerima `resumption`. Hitungan mencakup blok yang belum lengkap, dan token tetap dapat digunakan. |

## Selengkapnya tentang Resumable Messages

<CardGroup cols={3}>
  <Card title="Resumable Messages" icon="book" href="https://platform.claude.com/docs/id/build-with-claude/resumption">
    Tentukan apakah akan menggunakan Resumable Messages, lalu lanjutkan giliran.
  </Card>

  <Card title="Harga Resumable Messages" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/resumption-pricing">
    Lihat cara penagihan permintaan-permintaan dalam sebuah giliran.
  </Card>

  <Card title="Pemecahan masalah Resumable Messages" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting">
    Lanjutkan giliran yang tidak memiliki token, atau perbaiki permintaan yang gagal.
  </Card>
</CardGroup>

## Referensi lainnya

<CardGroup cols={3}>
  <Card title="Permintaan dan batasan Resumable Messages" icon="settings" href="https://platform.claude.com/docs/id/build-with-claude/resumption-requests">
    Field yang dapat diubah, masa berlaku dan ukuran token, serta penghentian tanpa token.
  </Card>

  <Card title="Respons dan stream Resumable Messages" icon="code" href="https://platform.claude.com/docs/id/build-with-claude/resumption-responses">
    Field respons, alasan berhenti, dan event stream.
  </Card>

  <Card title="Penolakan dan fallback dengan Resumable Messages" icon="shield" href="https://platform.claude.com/docs/id/build-with-claude/resumption-refusals">
    Cara model lain mengambil alih giliran yang ditolak.
  </Card>
</CardGroup>
