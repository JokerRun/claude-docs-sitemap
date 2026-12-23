---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/troubleshooting
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 91492400ea39e01ffad8b0fd97b298af5893c23f076dd6ce586ff1bd23f69566
---

---
title: Pemecahan masalah fallback sisi server
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/troubleshooting
description: Perbaikan untuk permintaan yang tidak melakukan fallback, respons dari model yang tidak terduga, dan error pada field fallbacks.
featureMetadata:
  status: beta
  betaHeader: server-side-fallback-2026-07-01
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
  supportedPlatforms:
    Claude API: beta
    Claude Models on Google Cloud (Anthropic managed): beta
---

## Respons masih berupa penolakan

Baca `stop_details` dan `usage.iterations` untuk menemukan penyebabnya, dimulai dari yang paling mungkin:

* **Terdapat entri `fallback_message`:** Model fallback telah berjalan dan juga menolak. Ubah susunan kata permintaan Anda.
* **`recommended_model` menyebutkan sebuah model:** Model tersebut terkena batas laju atau kelebihan beban. Kirim permintaan langsung ke model tersebut atau naikkan [batas laju](https://platform.claude.com/docs/id/api/rate-limits)-nya.
* **Permintaan menetapkan `"default"`:** Kategori tersebut tidak memiliki model yang direkomendasikan yang dapat Anda akses. Untuk `reasoning_extraction`, ubah prompt.
* **Kategori tersebut tidak dicoba ulang:** Pada Claude Opus 5.6 dan Claude Sonnet 5.6, fallback sisi server tidak pernah mencoba ulang penolakan `general_harms` atau `reasoning_extraction`, bahkan ketika Anda menyebutkan model fallback. Untuk `reasoning_extraction`, [ubah prompt](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction) sebagai gantinya.
* **Permintaan berada pada thread pesan:** API [mungkin melewati model fallback](https://platform.claude.com/docs/id/build-with-claude/message-threads#fallbacks). Untuk melakukan fallback ke model yang dilewati, kirim seluruh percakapan tanpa thread.
* **Permintaan memiliki skema:** [Output terstruktur dan penggunaan alat ketat](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses#structured-outputs-and-strict-tool-use) di Respons fallback sisi server mencantumkan kasus-kasus yang tidak mendapatkan fallback.
* **Panggilan alat sedang di-streaming:** Penolakan saat blok penggunaan alat masih terbuka dalam stream tidak dicoba ulang. Coba ulang sendiri dan tukarkan [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit).

## Model fallback menjawab, dan tidak ada blok `fallback`

Identifikasi giliran tersebut melalui entri `fallback_message`-nya. [Sticky routing](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses#sticky-routing) mengirimkannya langsung ke model fallback, sehingga tidak ada model yang menolak.

## Stream menyebutkan model yang salah

Baca model dari `to.model` pada blok `fallback` terakhir. Setelah fallback terjadi di tengah stream, `message_start` sudah menyebutkan model yang diminta.

## Jawaban fallback mengabaikan pengaturan effort atau pemikiran saya

Tetapkan field tersebut pada entri `fallbacks`. Nilai yang tidak didukung oleh model fallback akan beralih ke nilai default model tersebut, tanpa error. [Pengaturan untuk setiap percobaan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/requests#settings-for-each-attempt) menjelaskan urutannya.

## Error batas laju atau kelebihan beban dikembalikan

Coba ulang seperti yang dijelaskan di [Percobaan ulang](https://platform.claude.com/docs/id/api/errors#retries). Hanya penolakan dari pengklasifikasi keamanan yang memicu fallback.

## Error

Ini adalah respons 400 `invalid_request_error`.

### Beta tidak ada

```text wrap
fallbacks: Extra inputs are not permitted
```

* Permintaan tidak memiliki beta `server-side-fallback` yang diterima. Kirim `server-side-fallback-2026-07-01`.
* Platform tidak menerima field tersebut. Gunakan [fallback sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback).

### Model bukan fallback yang diizinkan

```text wrap
'{entry}' is not a valid fallback target for '{model}'. See this model's `allowed_fallback_models` on GET /v1/models/{model}.
```

Entri menyebutkan model di luar daftar model yang diminta, model yang diminta itu sendiri, atau model yang tidak dapat Anda akses. Sebutkan salah satu [model fallback yang diizinkan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models).

### Model tidak memiliki model fallback

```text wrap
'{model}' does not support the `fallbacks` parameter.
```

Permintaan mencantumkan model fallback untuk model yang tidak memilikinya, seperti Claude Haiku 5.5. Hapus `fallbacks` dan coba ulang di klien Anda.

### Model tercantum dua kali

```text wrap
`fallbacks[{index}].model` '{entry}' duplicates an earlier entry in the fallback chain.
```

Dua entri merujuk ke model yang sama. Hapus salah satunya.

### Daftar terlalu panjang

```text wrap
fallbacks: List should have at most 3 items after validation, not {count}
```

Daftar memiliki lebih dari tiga entri. Pertahankan tiga atau kurang.

### Nilai bukan daftar

```text wrap
fallbacks: Input should be a valid array
```

* Permintaan menetapkan `"default"` dengan `server-side-fallback-2026-06-01`. Kirim `server-side-fallback-2026-07-01` atau gunakan daftar.
* Nilainya adalah string lain. Kirim `"default"` atau daftar entri.

### Entri memiliki field yang tidak didukung

```text wrap
fallbacks.{index}: '{field}' is not a supported field. Supported: model, max_tokens, output_config, speed, thinking.
```

Sebuah entri menetapkan field yang hanya dapat ditetapkan oleh permintaan. Hapus field tersebut dari entri.

### Entri menetapkan `between_tools`

```text wrap
fallbacks.{index}.thinking: `thinking.type` "between_tools" cannot be set on a fallback entry; set it on the top-level `thinking` instead
```

`thinking` milik sebuah entri memiliki tipe `between_tools`. Tetapkan pada permintaan atau berikan tipe lain pada entri tersebut.

### Override tidak valid

```text wrap
the effective fallback request for '{entry}' is invalid with `fallbacks[].{field}` overridden: {reason}
```

Permintaan, dengan pengaturan entri diterapkan, tidak valid untuk model tersebut. Ubah field entri sesuai yang disebutkan oleh `{reason}`.

### Permintaan batch

```text wrap
requests[{index}] (custom_id='{custom_id}'): The `fallbacks` parameter is not supported for batch requests.
```

Sebuah permintaan dalam batch menetapkan `fallbacks`, sehingga seluruh batch ditolak. Hapus field tersebut dan ikuti [Mencoba ulang permintaan batch yang ditolak](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-refused-batch-requests).

### Permintaan Microsoft Foundry

```text wrap
The `fallbacks` parameter is not supported for Azure AI Foundry requests.
```

Fallback sisi server tidak tersedia di Microsoft Foundry. Pesan error menggunakan nama lain untuk platform ini. Gunakan [fallback sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback) atau mekanisme percobaan ulang Anda sendiri.

### Blok fallback tidak diterima

```text wrap
messages.{i}.content.{j}: Input tag 'fallback' found using 'type' does not match any of the expected tags: {tags}
```

Riwayat memiliki blok `fallback`, dan permintaan tidak memiliki beta `server-side-fallback`. Pertahankan beta tersebut pada setiap permintaan dalam percakapan.

## Tips debugging

* **Baca percobaannya:** `usage.iterations` mencantumkan setiap model yang berjalan, secara berurutan. Blok `fallback` memberikan kategori setiap penolakan.
* **Periksa daftarnya:** Ambil model dengan beta untuk melihat `allowed_fallback_models`-nya.
* **Minta bantuan:** Kirimkan kepada tim dukungan [ID permintaan](https://platform.claude.com/docs/id/api/errors#request-id) dan `stop_details` dari respons.

## Selengkapnya tentang fallback sisi server

<CardGroup cols={2}>
  <Card title="Fallback sisi server" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback">
    Biarkan API mencoba ulang permintaan yang ditolak pada model lain dan mengembalikan satu respons.
  </Card>

  <Card title="Harga fallback sisi server" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/pricing">
    Bagaimana setiap percobaan dari sebuah permintaan ditagih, dan di mana respons melaporkannya.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Permintaan fallback sisi server" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/requests">
    Aturan untuk field fallbacks, bagaimana pengaturan setiap percobaan ditentukan, dan bagaimana fitur ini bekerja dengan fitur lain.
  </Card>

  <Card title="Respons fallback sisi server" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses">
    Apa isi respons setelah fallback, dengan dan tanpa streaming, serta apa yang perlu dikirim kembali pada giliran berikutnya.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Streaming respons dengan fallback sisi server" icon="lightning" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/streaming-a-response-with-server-side-fallback">
    Tampilkan teks saat di-streaming, tandai titik di mana model lain mengambil alih, dan temukan model yang menjawab.
  </Card>
</CardGroup>
