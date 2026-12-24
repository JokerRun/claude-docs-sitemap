---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/resumption-responses
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: 71b0f8c5b07f7968dab320ad5109fbf690e636d81cef4e9e0809d70aa691bad6
---

---
title: Respons dan stream Resumable Messages
url: https://platform.claude.com/docs/id/build-with-claude/resumption-responses
description: Cari field dari respons yang dijeda, alasan berhenti dari respons terakhir, dan event stream.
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

Permintaan yang mengaktifkan [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption) dapat dijeda dengan atau tanpa streaming.

Resumable Messages berada dalam tahap beta. Ini adalah fitur beta, yang disediakan berdasarkan perjanjian Anda dengan Anthropic, seperti [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan bagian Beta Services dari [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms).

## Field respons

| Field | Isinya saat `max_tokens` atau server timeout |
| ----- | ----- |
| `content` | Blok yang sudah lengkap. Kosong ketika tidak ada blok yang selesai. |
| `incomplete_content` | Daftar yang menampilkan blok yang belum lengkap dari awalnya, sebagai item yang tipenya adalah `incomplete_` ditambah tipe blok tersebut, seperti `incomplete_text`. Kosong ketika respons berhenti di antara blok. |
| `stop_details.resumption` | `{"type": "available", "token": "..."}` ketika Anda dapat melanjutkan. Tipe lainnya adalah [`unavailable`](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#stops-with-no-token) dan, saat terjadi penolakan, [`available_on_other_model`](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals#retry-on-another-model). Tipe baru dapat ditambahkan, jadi periksa `available`. |

`incomplete_content` hanya bersifat informatif, dan Anda dapat mengabaikannya saat melanjutkan. Jangan mengirim kembali item-itemnya di `messages`.

## Tipe blok yang belum lengkap

Item dari `incomplete_content` memiliki salah satu tipe berikut, dan tipe baru dapat ditambahkan:

* `incomplete_text`
* `incomplete_thinking`
* `incomplete_connector_text`
* `incomplete_tool_use`
* `incomplete_server_tool_use`
* `incomplete_mcp_tool_use`

Blok `redacted_thinking` tidak memiliki tipe seperti itu, sehingga `incomplete_content` kosong ketika respons berhenti di dalam blok tersebut.

## Alasan berhenti

Dengan Resumable Messages diaktifkan, setiap respons memiliki `stop_details`. Ketika respons tidak memiliki token `available`, periksa `stop_reason`:

* **Nilai seperti `end_turn`:** Giliran berakhir. Ikuti [Menangani respons terakhir](https://platform.claude.com/docs/id/build-with-claude/resumption#handle-the-last-response).
* **`tool_use`:** Tambahkan `content` dari respons ini ke pesan `assistant` milik giliran tersebut. Kemudian, ikuti [Alat klien](https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases#client-tools), karena respons sebelumnya juga dapat memiliki pemanggilan alat.
* **`refusal`:** Jangan jalankan pemanggilan alat dari respons tersebut. Ikuti [Penolakan dan fallback dengan Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals).
* **`schema_enforcement_failed`:** Dalam kasus langka ini, buang respons tersebut, dan jangan jalankan pemanggilan alatnya. Lihat [Pemecahan masalah output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting#schema-enforcement-failed).
* **`model_context_window_exceeded`:** Lihat [Respons tidak memiliki token](https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting#the-response-has-no-token).
* **`max_tokens`, `server_timeout`, atau `pause_turn`:** `stop_details.resumption` memiliki tipe lain, seperti `unavailable`. Lihat [Penghentian tanpa token](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#stops-with-no-token) dan [Respons tidak memiliki token](https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting#the-response-has-no-token).

## Event stream

Dua field event memberi tahu Anda apa yang perlu disimpan:

* **`incomplete` pada `content_block_stop`:** `true` ketika blok belum lengkap. Jangan sertakan blok tersebut di `content`. Stream tidak mengisi `incomplete_content`.
* **`replayed` pada `content_block_delta`:** `true` ketika respons yang dijeda sudah mengembalikan output ini.

Helper streaming SDK memindahkan blok yang belum lengkap dari `content` ke `incomplete_content`.

Stream yang dijeda berakhir dengan event-event berikut. Token berada di `message_delta`:

```sse Paused stream
event: content_block_delta
data: {"type": "content_block_delta", "index": 1, "replayed": false, "delta": {"type": "text_delta", "text": "An ind"}}

event: content_block_stop
data: {"type": "content_block_stop", "index": 1, "incomplete": true}

event: message_delta
data: {"type": "message_delta", "delta": {"stop_reason": "max_tokens", "stop_sequence": null, "stop_details": {"type": "max_tokens", "resumption": {"type": "available", "token": "Er0BCkYIBxgC..."}}}, "usage": {"output_tokens": 32768}}

event: message_stop
data: {"type": "message_stop"}
```

Stream dari permintaan pelanjutan mengirim kembali blok yang belum lengkap dari awalnya:

```sse Stream of the resuming request
event: content_block_start
data: {"type": "content_block_start", "index": 0, "content_block": {"type": "text", "text": ""}}

event: content_block_delta
data: {"type": "content_block_delta", "index": 0, "replayed": true, "delta": {"type": "text_delta", "text": "An ind"}}

event: content_block_delta
data: {"type": "content_block_delta", "index": 0, "replayed": false, "delta": {"type": "text_delta", "text": "ex speeds up"}}
```

Setiap respons dimulai pada `index` 0, jadi bangun blok setiap respons secara terpisah, dari setiap delta. Di tampilan Anda, lewati delta yang diputar ulang jika Anda sudah menampilkan output tersebut.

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

  <Card title="Resumable Messages dengan fitur lain" icon="link" href="https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases">
    Aturan untuk SDK, alat, thread pesan, dan Message Batches API.
  </Card>

  <Card title="Penolakan dan fallback dengan Resumable Messages" icon="shield" href="https://platform.claude.com/docs/id/build-with-claude/resumption-refusals">
    Cara model lain mengambil alih giliran yang ditolak.
  </Card>
</CardGroup>
