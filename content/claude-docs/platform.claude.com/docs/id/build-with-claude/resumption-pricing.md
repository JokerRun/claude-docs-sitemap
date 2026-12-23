---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/resumption-pricing
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 8aa18a75a39901aa8ff6e9bbc0e29b5e6ab7d67c73322f0c351e4dd44d10a800
---

---
title: Harga Resumable Messages
url: https://platform.claude.com/docs/id/build-with-claude/resumption-pricing
description: Lihat cara API menagih permintaan-permintaan dari giliran yang dilanjutkan, dan cara membatasi biaya sebuah giliran.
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

## Tarif

Dengan [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption), API menagih setiap permintaan yang dilayaninya dalam sebuah giliran, termasuk percobaan ulang. [Harga model](https://platform.claude.com/docs/id/about-claude/pricing#model-pricing) mencantumkan tarif setiap model. Untuk platform cloud, lihat [Harga platform cloud](https://platform.claude.com/docs/id/about-claude/pricing#cloud-platform-pricing).

Resumable Messages berada dalam tahap beta. Ini adalah fitur beta, yang disediakan berdasarkan perjanjian Anda dengan Anthropic, seperti [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan bagian Beta Services dari [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms).

## Cara penghitungan penggunaan

* **Output:** Tidak ada output yang dihitung dua kali dalam `output_tokens`. Jika model lain [memulai kembali teks yang ditolak](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals#fallback-blocks), Anda membayar output dari kedua model.
* **Input:** Pada “resuming request” (permintaan pelanjutan), output sebelumnya yang dilihat model ditagih sebagai input. Blok yang belum lengkap dihitung dalam `input_tokens`.
* **Caching prompt:** Dengan [caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching), blok yang sudah lengkap hingga sebuah cache breakpoint dihitung sebagai penulisan cache atau pembacaan cache. Cache 5 menit dapat kedaluwarsa selama respons yang panjang, dan permintaan pelanjutan kemudian menulis prompt ke cache lagi.
* **Prompt yang terus bertambah:** Output sebelumnya dapat memicu [harga konteks panjang](https://platform.claude.com/docs/id/about-claude/pricing#long-context-pricing) pada beberapa model, atau membuat penulisan cache terakhir berada di luar [jendela lookback](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#how-automatic-prefix-checking-works) dan menyebabkan penulisan lagi.

## Mengendalikan pengeluaran

Jika Anda melanjutkan setiap jeda, jumlahkan `usage` dan berhenti pada batas Anda sendiri untuk giliran tersebut. `max_tokens`, `server_timeout_minutes`, dan `max_uses` dari sebuah alat server hanya membatasi satu permintaan. Jika SDK [melanjutkan secara otomatis](https://platform.claude.com/docs/id/build-with-claude/resumption#resume-automatically), tetapkan batasnya pada permintaan pelanjutan.

## Selengkapnya tentang Resumable Messages

<CardGroup cols={2}>
  <Card title="Resumable Messages" icon="book" href="https://platform.claude.com/docs/id/build-with-claude/resumption">
    Tentukan apakah akan menggunakan Resumable Messages, lalu lanjutkan giliran.
  </Card>

  <Card title="Pemecahan masalah Resumable Messages" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting">
    Lanjutkan giliran yang tidak memiliki token, atau perbaiki permintaan yang gagal.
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
