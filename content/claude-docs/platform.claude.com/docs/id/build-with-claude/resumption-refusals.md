---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/resumption-refusals
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 04a16480b4097811ecf920fa7d822c420291eb6f2bd5d75eb1415afa7cc4737f
---

---
title: Penolakan dan fallback dengan Resumable Messages
url: https://platform.claude.com/docs/id/build-with-claude/resumption-refusals
description: Pelajari cara model lain mengambil alih giliran yang ditolak ketika permintaan mengaktifkan Resumable Messages.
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

Misalkan Claude menulis setengah dari sebuah laporan panjang lalu menolak untuk melanjutkan.

Ketika Claude menolak permintaan yang mengaktifkan [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption), model lain mungkin dapat mengambil alih giliran tersebut. “Resumption token” (token pelanjutan) menggantikan token [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) dan memberikan kredit yang sama.

Ikuti halaman ini pada penghentian `refusal` atau ketika permintaan menggunakan fallback sisi server. Jika halaman ini dan [Penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback) berbeda, ikuti halaman ini.

Resumable Messages berada dalam tahap beta. Ini adalah fitur beta, yang disediakan berdasarkan perjanjian Anda dengan Anthropic, seperti [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan bagian Beta Services dari [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms).

## Coba lagi pada model lain

Jangan jalankan pemanggilan alat dari respons yang ditolak. `stop_details.resumption` menunjukkan apakah model lain dapat mengambil alih giliran tersebut:

```json stop_details of a refusal
{
  "type": "refusal",
  "category": "cyber",
  "explanation": "This request was declined because it could enable cyber harm.",
  "resumption": { "type": "available_on_other_model", "token": "Er0BCkYIBxgC..." }
}
```

Jika tipenya adalah `available_on_other_model`, kirim ulang permintaan dalam waktu 5 menit dengan perubahan berikut:

1. Atur `resumption.token` ke token tersebut.
2. Atur `model` ke [model yang diizinkan oleh percobaan ulang kredit fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models), dan jangan sertakan `fallbacks`.
3. Pilih apa yang dimuat oleh `messages`:

| `messages` | Apa yang dilakukan model lain |
| ----- | ----- |
| Diakhiri dengan semua blok yang sudah lengkap dari giliran tersebut, termasuk blok dari respons yang ditolak | Mengambil alih giliran tersebut. Respons dibuka dengan blok `fallback`. Tambahkan `content` respons ke pesan `assistant` yang sama, lalu ikuti [Blok fallback](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals#fallback-blocks). |
| Tidak memuat satu pun dari blok tersebut, atau tidak ada blok yang selesai | Memulai dari awal, dan alat server dapat berjalan lagi. Buang blok-blok tersebut, dan kirim `container` seperti pada permintaan pertama giliran tersebut. |

Aturan-aturan ini berlaku untuk kedua pilihan:

* Model lain tidak pernah melihat blok yang belum lengkap, jadi hapus blok tersebut dari tampilan Anda.
* Selain `resumption`, permintaan juga dapat mengubah field yang dapat diubah oleh percobaan ulang kredit fallback. Baris “Dapat diubah” dan “Dapat dihapus, tidak dapat ditambahkan” pada [Field yang harus cocok](https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption#fields-that-must-match) mencantumkan field-field tersebut.
* Pada thread pesan, kirim seluruh percakapan dalam permintaan create baru atau tanpa `thread`.

Untuk batasan dan error token, lihat [Masa berlaku, cakupan, dan ukuran token](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#token-lifetime-scope-and-size), [Message Batches](https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases#message-batches), dan [Error Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting#errors).

Jika tipenya adalah `unavailable`, [lanjutkan tanpa token](https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting#the-response-has-no-token). Jika Anda memulai dari awal pada model lain, Anda tidak mendapatkan kredit fallback.

Tipenya selalu `unavailable` ketika Claude menolak permintaan yang [melanjutkan giliran](https://platform.claude.com/docs/id/build-with-claude/resumption#resume-a-turn) yang dijeda pada `max_tokens` atau [server timeout](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#server-timeout). Dalam kasus tersebut, mulai giliran dari awal.

## Fallback sisi server

Ketika permintaan menggunakan [fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback) dan mengaktifkan Resumable Messages, aturan-aturan berikut berlaku:

* Blok yang sudah lengkap dari model yang menolak tetap berada di `content`. Blok yang belum lengkap tidak, jadi hapus blok tersebut dari tampilan Anda.
* Dalam stream, jangan sertakan blok apa pun yang ditutup dengan `incomplete: true`. Blok `fallback` kemudian mengambil `index` blok tersebut.
* Penolakan di dalam pemanggilan alat dapat melakukan fallback.
* Untuk melanjutkan giliran yang dijeda, pertahankan `model` dan `fallbacks` tetap sama. Model yang dijeda melanjutkan giliran tersebut, meskipun model tersebut adalah model fallback.
* Permintaan pelanjutan tidak melakukan fallback. Jika Claude menolaknya, mulai giliran dari awal. Jika giliran dijeda pada `pause_turn`, Anda mungkin dapat [mencoba lagi pada model lain](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals#retry-on-another-model) sebagai gantinya.
* Thread pesan tidak menyimpan respons dari model fallback. Jika respons tersebut dijeda, lanjutkan dengan tokennya dan seluruh percakapan, sebagaimana dijelaskan di [Error thread](https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases#thread-errors). Ketika giliran berakhir, ikuti [Menggunakan fallback dengan thread](https://platform.claude.com/docs/id/build-with-claude/message-threads#fallbacks).

Setelah fallback, ikuti [Blok fallback](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals#fallback-blocks).

## Blok fallback

Model lain hanya melihat teks dari output yang ditolak jika ada hasil alat yang muncul setelah teks tersebut. Model tersebut memulai lagi teks lainnya setelah blok `fallback`. Hapus salinan sebelumnya dari tampilan Anda, tetapi jangan dari `messages`.

Kirim kembali setiap blok yang sudah lengkap persis seperti yang Anda terima, dan pertahankan header beta `resumption-2026-10-08` pada permintaan-permintaan berikutnya. API melewati setiap pemanggilan alat tanpa hasil yang muncul sebelum blok `fallback` dalam pesan `assistant` yang sama. Jangan jalankan pemanggilan yang dilewati.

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

  <Card title="Resumable Messages dengan fitur lain" icon="link" href="https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases">
    Aturan untuk SDK, alat, thread pesan, dan Message Batches API.
  </Card>
</CardGroup>
