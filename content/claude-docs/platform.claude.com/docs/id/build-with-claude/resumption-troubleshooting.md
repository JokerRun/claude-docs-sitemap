---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 8e178491d725a8529c5f547719bc51ed0292db7cb81ed59170c0bcef855ae926
---

---
title: Pemecahan masalah Resumable Messages
url: https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting
description: Lanjutkan giliran yang tidak memiliki token pelanjutan, dan perbaiki permintaan pelanjutan yang gagal.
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

Perbaikan ini berlaku untuk permintaan yang mengaktifkan [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption). Perbaikan ini menggantikan langkah-langkah di halaman fitur lain untuk penghentian yang sama.

Resumable Messages berada dalam tahap beta. Ini adalah fitur beta, yang disediakan berdasarkan perjanjian Anda dengan Anthropic, seperti [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan bagian Beta Services dari [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms).

## Respons tidak memiliki token

Coba lagi, mulai ulang, atau minta Claude untuk melanjutkan ketika sebuah giliran belum selesai dan Anda tidak memiliki token yang dapat digunakan. Penghentian `end_turn` atau `tool_use` memiliki langkah-langkahnya sendiri di [Alasan berhenti](https://platform.claude.com/docs/id/build-with-claude/resumption-responses#stop-reasons).

Jika “context window” (jendela konteks) penuh, persingkat percakapan dan mulai ulang.

Pada “message thread” (thread pesan), kirim seluruh percakapan dalam permintaan create baru kecuali Anda hanya menambahkan pesan `user`. Lakukan hal yang sama jika permintaan tersebut mengembalikan `thread_not_found`.

Anda dapat melakukan salah satu dari berikut ini:

* **Coba lagi:** Kirim kembali “resuming request” (permintaan pelanjutan) sebelumnya, beserta token dan bloknya, lalu buang respons-respons setelahnya. Cara ini hanya berfungsi hingga token tersebut kedaluwarsa. Alat server dapat berjalan lagi.
* **Mulai ulang:** Kirim permintaan tanpa token dan tanpa blok-blok dari giliran tersebut. Hapus output giliran tersebut dari tampilan Anda.
* **Minta Claude untuk melanjutkan:** Kirim pesan `user` setelah blok yang sudah lengkap. Pertama, ikuti [Menyiapkan giliran untuk pesan baru](https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting#prepare-the-turn-for-a-new-message).

Untuk penyebab umum, lihat [Penghentian tanpa token](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#stops-with-no-token). Pada platform cloud, lihat juga [Platform cloud](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#cloud-platforms).

### Menyiapkan giliran untuk pesan baru

Claude tidak melihat blok yang belum lengkap, kecuali Anda menyalin teksnya seperti yang dijelaskan pada langkah terakhir. Siapkan giliran sebelum Anda mengirim permintaan:

1. Letakkan `tool_result` untuk setiap blok `tool_use` di awal pesan `user`, kecuali untuk [pemanggilan yang dilewati](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals#fallback-blocks). Setelah penolakan, kirim hasil error, dan jangan jalankan pemanggilan tersebut.
2. Hapus setiap blok `server_tool_use` atau `mcp_tool_use` yang tidak memiliki hasil dan tidak dilewati.
3. Hapus setiap blok `connector_text` yang tidak diikuti oleh pemanggilan alat atau blok `fallback`.
4. Agar Claude dapat melihat teks yang belum lengkap, salin teks tersebut ke dalam blok `text` di akhir pesan `assistant`.

## Permintaan pelanjutan gagal atau tidak pernah kembali

API menagih setiap percobaan ulang yang dilayaninya, dan percobaan ulang dapat menjalankan alat server lagi. Jika permintaan pelanjutan gagal dengan error 429, error 5xx, atau event stream `error`, kirim lagi dengan token yang sama. Ini termasuk error 529 dengan kode `resumption_token_check_unavailable`. Lakukan hal yang sama jika responsnya tidak pernah tiba. Untuk error 400 dengan kode `resumption_`, gunakan perbaikan di [Error Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting#errors). Untuk kode `thread_`, ikuti [Error thread](https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases#thread-errors).

Setiap percobaan ulang yang dilayani API menghasilkan output baru. Hapus output baru dari stream yang gagal dari tampilan Anda.

Token hanya tiba di akhir respons, sehingga Anda tidak dapat melanjutkan permintaan pertama dari sebuah giliran jika koneksinya terputus. Sebagai gantinya, ikuti [Pemulihan error](https://platform.claude.com/docs/id/build-with-claude/streaming#error-recovery) di Streaming pesan.

## Permintaan pada thread pesan mengembalikan kode error `thread_`

Ikuti [Error thread](https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases#thread-errors) di Resumable Messages dengan fitur lain.

## Tampilan Anda menampilkan output yang sama dua kali

Di tampilan Anda, lewati delta dengan `replayed: true` jika Anda sudah menampilkan output tersebut, dan tetap bangun blok dari setiap delta. [Event stream](https://platform.claude.com/docs/id/build-with-claude/resumption-responses#stream-events) menunjukkan mengapa output berulang.

## Error

Jika API tidak dapat melanjutkan giliran, API mengembalikan error dan tidak memulai ulang giliran tersebut. Respons 400 `invalid_request_error` ini memiliki kode di `error.details.error_code`:

| Kode | Penyebab | Perbaikan |
| ----- | ----- | ----- |
| `resumption_request_changed` | Sebuah field, header beta, profil pengguna, atau blok berbeda dari yang diizinkan token, atau `max_tokens` terlalu rendah. [Perubahan urutan kunci](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#fields-that-can-change) dapat dihitung sebagai perbedaan. | Perbaiki lalu kirim token yang sama. |
| `resumption_token_invalid` | Token tidak valid formatnya, atau tidak diterbitkan oleh Anthropic. | Kirim token tanpa perubahan. |
| `resumption_token_unusable` | Token telah kedaluwarsa, permintaan berada di luar [cakupan token](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#token-lifetime-scope-and-size), atau API tidak dapat menggunakan token tersebut. | Jika permintaan berada di luar cakupan, kirim lagi dari dalam cakupan. Jika tidak, [lanjutkan tanpa token](https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting#the-response-has-no-token). |
| `resumption_token_required` | Permintaan tidak memiliki token, dan `messages` diakhiri dengan pemanggilan alat server, hasil alat server, atau blok `thinking` yang belum lengkap. Atau, pada thread pesan, permintaan continue dari respons yang dijeda tidak memiliki token dan `messages` kosong. | Kirim token. Jika Anda tidak memilikinya, [lanjutkan tanpa token](https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting#the-response-has-no-token). |
| `resumption_token_required` | Permintaan memiliki token [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) dan tidak memiliki token pelanjutan. | Token kredit fallback berasal dari permintaan tanpa Resumable Messages. Kirim percobaan ulangnya juga tanpa `resumption`. |

## Tips debugging

* **Laporkan respons yang tidak terduga:** Kirim [ID permintaan](https://platform.claude.com/docs/id/api/errors#request-id) miliknya ke tim dukungan.

## Selengkapnya tentang Resumable Messages

<CardGroup cols={2}>
  <Card title="Resumable Messages" icon="book" href="https://platform.claude.com/docs/id/build-with-claude/resumption">
    Tentukan apakah akan menggunakan Resumable Messages, lalu lanjutkan giliran.
  </Card>

  <Card title="Harga Resumable Messages" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/resumption-pricing">
    Lihat cara penagihan permintaan-permintaan dalam sebuah giliran.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Permintaan dan batasan Resumable Messages" icon="settings" href="https://platform.claude.com/docs/id/build-with-claude/resumption-requests">
    Field yang dapat diubah, masa berlaku dan ukuran token, serta penghentian tanpa token.
  </Card>

  <Card title="Respons dan stream Resumable Messages" icon="code" href="https://platform.claude.com/docs/id/build-with-claude/resumption-responses">
    Field respons, alasan berhenti, dan event stream.
  </Card>

  <Card title="Resumable Messages dengan fitur lain" icon="link" href="https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases">
    Aturan untuk SDK, alat, thread pesan, dan Message Batches API.
  </Card>

  <Card title="Penolakan dan fallback dengan Resumable Messages" icon="shield" href="https://platform.claude.com/docs/id/build-with-claude/resumption-refusals">
    Cara model lain mengambil alih giliran yang ditolak.
  </Card>
</CardGroup>
