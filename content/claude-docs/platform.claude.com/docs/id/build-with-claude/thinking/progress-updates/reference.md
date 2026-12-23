---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates/reference
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 2f5e90b070c631c25a43ee1c71b87fe208e8462e8ddbe91a85681639af1f21be
---

---
title: Referensi pembaruan progres
url: https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates/reference
description: Model mana yang menulis pembaruan progres, di mana letak bloknya, bagaimana blok tersebut di-stream, dan cara menangani respons yang berhenti lebih awal.
featureMetadata:
  status: beta
  betaHeader: thinking-display-updates-2026-08-18
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
  supportedPlatforms:
    Claude API: beta
    Amazon Bedrock: beta
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: Kirim beta dalam array `anthropic_beta` pada body permintaan.
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

## Model

[Model yang didukung](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates#feature-availability) menulis “progress updates” (pembaruan progres) sebagai blok `thinking`. Model lain menulis catatan semacam itu sebagai blok `text`.

Pada Claude Opus 5.6, Claude Sonnet 5.6, dan Claude Sonnet 5.5, catatan yang lebih panjang dari satu atau dua kalimat adalah pembaruan progres, dan komentar yang lebih pendek tetap berupa `text`.

## Pengaturan yang mengembalikan teks

Nilai `display` default pada model-model ini adalah `"omitted"`, yang membuat blok pembaruan progres kosong. [Nilai display](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#display-values), dalam Konfigurasi pemikiran, mencantumkan teks yang dikembalikan oleh setiap nilai.

* Dengan `display: "updates"` dan beta `thinking-display-updates-2026-08-18`, setiap blok `thinking` yang memiliki teks adalah pembaruan progres.
* Dengan `type: "between_tools"` pada Claude Sonnet 5.5, hal yang sama berlaku tanpa beta, dan tidak ada blok penalaran.
* Dengan `display: "summarized"`, pembaruan memiliki teks, dan tidak ada yang membedakannya dari penalaran.
* Dengan `display: "titles"`, sebuah blok pembaruan memiliki paling banyak satu [judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/titles).

Tanpa beta, `"updates"` mengembalikan `invalid_request_error` 400 yang sama seperti nilai yang tidak dikenal. Untuk mengirim beta pada platform cloud, lihat [Header beta](https://platform.claude.com/docs/id/api/beta-headers).

## Penempatan blok

* Sebuah pembaruan adalah blok `thinking` tersendiri, dengan signature-nya sendiri.
* Pembaruan muncul tepat sebelum blok `tool_use` atau `server_tool_use` yang diperkenalkannya, setelah blok penalaran apa pun.
* Setiap pemanggilan alat memiliki paling banyak 1 pembaruan sebelumnya, dan Claude dapat melewatkan yang mana pun.
* Pembaruan muncul dengan atau tanpa [pemikiran berselang](https://platform.claude.com/docs/id/build-with-claude/thinking/interleaved), dan sebuah respons dapat memiliki keduanya.
* Sebuah blok pembaruan dapat kosong dengan nilai `display` apa pun. Jangan tampilkan apa pun untuknya.

```json Response wrap
{
  "content": [
    {
      "type": "thinking",
      "thinking": "",
      "signature": "EqMBCkYICxIM..."
    },
    {
      "type": "thinking",
      "thinking": "Tokens in auth.py last an hour. Checking whether session.py refreshes them.",
      "signature": "Es8CCkYICxIM..."
    },
    {
      "type": "tool_use",
      "id": "toolu_01A09q90qw90lq917835lq9",
      "name": "read_file",
      "input": { "path": "session.py" }
    }
  ]
}
```

## Teks dan penagihan

* Teksnya adalah ringkasan dari catatan, biasanya satu atau dua kalimat. Jangan bergantung pada panjangnya.
* Blok yang Anda kirim kembali memberikan catatan lengkap kepada Claude.
* Catatan dihitung terhadap `usage.output_tokens` dengan panjang penuhnya. Catatan tersebut bukan bagian dari `thinking_tokens`.
* Ketika Claude harus menampilkan teks yang persis selama satu giliran, seperti kode, berikan alat yang mengirimkan pesan kepada pengguna.

## Streaming

Sebuah pembaruan di-stream sebagai event `thinking_delta`, lalu `signature_delta`, sebelum blok pemanggilan alat dibuka. Dengan `"updates"`, perlakukan sebuah blok sebagai pembaruan begitu salah satu delta-nya memiliki teks. Jeda beberapa detik sebelum sebuah pembaruan adalah hal yang normal.

```sse Stream with display updates wrap
event: content_block_start
data: {"type":"content_block_start","index":1,"content_block":{"type":"thinking","thinking":"","signature":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"thinking_delta","thinking":"Tokens in auth.py last an hour. Checking whether session.py refreshes them."}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"signature_delta","signature":"Es8CCkYICxIM..."}}

event: content_block_stop
data: {"type":"content_block_stop","index":1}

event: content_block_start
data: {"type":"content_block_start","index":2,"content_block":{"type":"tool_use","id":"toolu_01A09q90qw90lq917835lq9","name":"read_file","input":{}}}
```

## Respons yang berhenti lebih awal

Sebuah respons dapat berhenti karena `max_tokens`, `model_context_window_exceeded`, atau `stop_sequence` tidak lama setelah pemanggilan atau hasil alat. Blok terakhirnya kemudian dapat berupa pembaruan yang menggantikan pekerjaan yang belum selesai. Dengan [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases#other-features) diaktifkan, respons tersebut tidak memiliki blok semacam itu.

* Dengan `"updates"` atau `"summarized"`, teksnya persis `This part of the response was interrupted before it finished.` Dengan `"titles"`, teksnya sama diikuti oleh baris baru. Dengan `"omitted"`, teksnya kosong.
* Untuk melanjutkan, kirim kembali pesan asisten tanpa perubahan, dan tambahkan pesan `user` dengan `tool_result` untuk setiap blok `tool_use` di dalamnya.

## Seberapa sering Claude menulisnya

Claude menulis lebih sedikit pembaruan pada [effort](https://platform.claude.com/docs/id/build-with-claude/effort) yang lebih tinggi dan dalam rangkaian panjang pemanggilan alat. Mintalah pembaruan tersebut di prompt sistem atau ikuti [Mengingatkan agen yang diam untuk mengirim pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/examples/reminding-a-quiet-agent-to-send-progress-updates).

## Selengkapnya tentang pembaruan progres

<CardGroup cols={2}>
  <Card title="Pembaruan progres" icon="message" href="https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates">
    Tampilkan catatan singkat yang ditulis Claude di antara pemanggilan alat, dan tetap sembunyikan penalarannya.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Mengingatkan agen yang diam untuk mengirim pembaruan progres" icon="message" href="https://platform.claude.com/docs/id/build-with-claude/thinking/examples/reminding-a-quiet-agent-to-send-progress-updates">
    Hitung langkah pemanggilan alat yang diam, dan kirim pesan sistem yang berlingkup giliran yang meminta Claude untuk memberikan pembaruan.
  </Card>
</CardGroup>
