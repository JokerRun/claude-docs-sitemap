---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/resumption-requests
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: b9ca59350ce727f28b7972230dac7d32da91fa76f0accbaac953648d0e6a17cf
---

---
title: Permintaan dan batasan Resumable Messages
url: https://platform.claude.com/docs/id/build-with-claude/resumption-requests
description: Cari tahu apa saja yang dapat diubah oleh permintaan pelanjutan, batasan sebuah token, server timeout, dan penghentian yang tidak memiliki token.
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

## Field yang dapat diubah

Selain blok yang ditambahkan dan token, “resuming request” (permintaan pelanjutan) hanya dapat mengubah field-field berikut:

* `max_tokens`, `stream`, [`server_timeout_minutes`](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#server-timeout), `service_tier`, dan `thread`
* `cache_control`, kecuali nilai tingkat atas pada permintaan continue thread
* [Pengaturan `thinking.block_binding`](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#preserved-thinking-controls)
* Token otorisasi di `mcp_servers`

Pertahankan setiap field lain, header beta, [profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles), dan blok yang sudah lengkap tetap sama. Pengecualiannya adalah ID `container` terbaru dan perubahan yang dijelaskan oleh [Resumable Messages dengan fitur lain](https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases) dan [Penolakan dan fallback dengan Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals).

Pertahankan juga urutan kunci JSON di `tools` dan `output_config` tetap sama. Beberapa library JSON dan database mengubah urutan kunci, dan permintaan kemudian dapat mengembalikan `resumption_request_changed`.

Perubahan pada field seperti `thinking.block_binding` dapat mengubah blok yang dilihat Claude. Jika demikian, dan token berasal dari penghentian pada `max_tokens` atau server timeout, permintaan akan mengembalikan `resumption_request_changed`.

## Masa berlaku, cakupan, dan ukuran token

* **Masa berlaku:** “Resumption token” (token pelanjutan) kedaluwarsa 24 jam setelah respons yang mengembalikannya. [Token `available_on_other_model`](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals#retry-on-another-model) kedaluwarsa setelah 5 menit.
* **Cakupan:** Hanya organisasi dan workspace yang menerima token yang dapat menggunakannya. Token `available_on_other_model` juga terikat pada platform.
* **Ukuran:** Token bertambah besar seiring dengan blok yang belum lengkap dan dihitung terhadap [batas ukuran permintaan](https://platform.claude.com/docs/id/api/overview#request-size-limits). Jangan menyimpannya di kolom atau header yang memiliki batas ukuran.

## Server timeout

“Server timeout” (batas waktu server) adalah lamanya API bekerja pada satu permintaan. Nilainya 60 menit secara default. Untuk mempersingkatnya, kirim header beta dan atur field tingkat atas `server_timeout_minutes` ke bilangan bulat dari 15 hingga 60.

Dengan Resumable Messages diaktifkan, permintaan yang mencapai server timeout berakhir dengan respons 200 dengan `stop_reason: "server_timeout"`, terkadang lebih awal dari nilai tersebut. Jika respons memiliki token, lanjutkan seperti Anda melanjutkan penghentian `max_tokens`. Permintaan berakhir dengan [respons `timeout_error`](https://platform.claude.com/docs/id/api/errors#http-errors) hanya jika tidak ada output baru atau API tidak dapat menghentikannya dengan bersih.

## Penghentian tanpa token

Pada `max_tokens`, `server_timeout`, atau `pause_turn`, penghentian tanpa token memiliki `stop_details.resumption` bertipe `unavailable`. Permintaan-permintaan berikut hanya dapat dijeda tepat setelah pemanggilan atau hasil alat server:

* Permintaan ke [model yang tidak dapat melanjutkan blok yang belum lengkap](https://platform.claude.com/docs/id/build-with-claude/resumption#feature-availability)
* Permintaan dengan [alat strict](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use)
* Permintaan dengan [format output](https://platform.claude.com/docs/id/build-with-claude/structured-outputs)
* Beberapa permintaan dengan `stop_sequences`

[Permintaan compaction](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand) tidak pernah mendapatkan token. Begitu pula respons yang permintaan pelanjutannya tidak akan muat dalam batas ukuran permintaan atau jendela konteks. Respons yang pendek mungkin tidak mendapatkan token. Kondisi lain juga dapat mencegah adanya token.

Untuk melanjutkan giliran seperti itu, lihat [Respons tidak memiliki token](https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting#the-response-has-no-token).

## Platform cloud

Pada [platform cloud yang mendukung Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption#feature-availability), kirim header beta seperti yang dijelaskan dalam [Fitur beta di platform lain](https://platform.claude.com/docs/id/api/beta-headers#beta-features-on-other-platforms). Token dihitung terhadap [batas ukuran permintaan](https://platform.claude.com/docs/id/api/overview#request-size-limits) platform tersebut.

### Amazon Bedrock (`bedrock-mantle` dan `bedrock-runtime`)

* Akun AWS menggantikan organisasi dan workspace dalam [cakupan token](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#token-lifetime-scope-and-size).
* Pada [Amazon Bedrock (`bedrock-runtime`)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy), gunakan InvokeModel API, dengan atau tanpa streaming, dan bukan Converse API.
* Permintaan dalam batch inference job Amazon Bedrock tidak mendapatkan token pelanjutan dan tidak dapat mengirimkannya.
* [Thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads) tidak tersedia, dengan atau tanpa Resumable Messages.

### Claude Models on Google Cloud (Anthropic managed)

* Permintaan dapat berakhir setelah 30 menit, yaitu sebelum server timeout default, dan kemudian tidak memiliki token pelanjutan.
* Atur `server_timeout_minutes` ke nilai dari 15 hingga 29 agar giliran dapat dijeda terlebih dahulu.

### Claude Models on Google Cloud (Google managed)

* [Gunakan streaming](https://platform.claude.com/docs/id/build-with-claude/streaming) untuk permintaan pertama dan setiap permintaan pelanjutan. Jika tidak, Anda mungkin tidak dapat melanjutkan giliran tersebut.
* Letakkan `resumption` setelah `messages` di setiap body permintaan. Jika tidak, permintaan pelanjutan dapat melewatkan cache prompt dan menelan biaya lebih besar.
* Proyek Google Cloud menggantikan organisasi dan workspace dalam [cakupan token](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#token-lifetime-scope-and-size).
* Permintaan dalam batch prediction job Google Cloud tidak mendapatkan token pelanjutan dan tidak dapat mengirimkannya.
* [Thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads) tidak tersedia, dengan atau tanpa Resumable Messages.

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
