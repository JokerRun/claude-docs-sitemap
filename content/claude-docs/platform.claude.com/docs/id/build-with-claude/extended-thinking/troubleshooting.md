---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/extended-thinking/troubleshooting
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 17284fe0ca6adeb512b336932e182689b3d119da8fd858eb923bdd14fcb5c5a7
---

---
title: Pemecahan masalah pemikiran diperpanjang
url: https://platform.claude.com/docs/id/build-with-claude/extended-thinking/troubleshooting
description: Perbaiki error terkait budget_tokens dan "enabled", serta pemikiran yang hilang di antara pemanggilan alat.
featureMetadata:
  supportedModels:
    - claude-mythos-preview
    - claude-haiku-4-5-20251001
    - claude-opus-4-6
    - claude-sonnet-4-6
    - claude-opus-4-5-20251101
  supportedPlatforms:
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

## Claude tidak berpikir setelah hasil alat

Kirim beta `interleaved-thinking-2025-05-14`. [Interleaving berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference#interleaving-by-model), di Referensi pemikiran diperpanjang, mencantumkan model tempat beta ini berfungsi. Tanpa beta tersebut, Claude berpikir sekali, di awal giliran. Claude Opus 4.6 mengabaikan beta ini, jadi gunakan [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive) di sana.

## Respons tidak memiliki blok pemikiran, dan tidak ada error

Kirim kembali giliran asisten secara utuh, dimulai dengan blok pemikirannya. Ketika giliran yang sedang berlangsung tidak dimulai dengan blok pemikiran, API melayani permintaan dengan pemikiran dinonaktifkan. Hal ini terjadi ketika kode membuang blok tersebut selama loop alat atau ketika permintaan diakhiri dengan prefill.

## Mengubah effort tidak mengubah pemikiran

Ubah `budget_tokens`. Dengan “extended thinking” (pemikiran diperpanjang), anggaran menentukan kedalaman pemikiran. Pada Claude Opus 4.5, effort membentuk keseluruhan respons dan bekerja bersama dengan anggaran.

## Cache hit turun ke nol

Pertahankan `budget_tokens` tetap sama untuk seluruh percakapan. Nilai ini merupakan bagian dari prompt yang di-cache, sehingga perubahan membuat pesan yang di-cache mengalami miss.

## Error

Error berikut adalah respons 400 `invalid_request_error`.

### Pemikiran diperpanjang tidak didukung

```text wrap
"thinking.type.enabled" is not supported for this model. Use "thinking.type.adaptive" and "output_config.effort" to control thinking behavior.
```

Model tidak memiliki pemikiran diperpanjang. Ikuti [Migrasi pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/migration).

### Anggaran tidak lebih kecil dari `max_tokens`

```text wrap
`max_tokens` must be greater than `thinking.budget_tokens`. Please consult our documentation at https://platform.claude.com/docs/en/build-with-claude/extended-thinking#max-tokens-and-context-window-size-with-extended-thinking
```

Anggaran sama dengan atau lebih besar dari `max_tokens`, dan interleaving tidak berlaku. Naikkan `max_tokens` atau turunkan anggaran.

### Anggaran di bawah minimum

```text wrap
thinking.enabled.budget_tokens: Input should be greater than or equal to 1024
```

Anggaran berada di bawah minimum. Atur `budget_tokens` ke 1.024 atau lebih.

### Anggaran lebih besar dari jendela konteks

```text wrap
`thinking.budget_tokens` should not exceed maximum possible tokens in the context window.
```

Dengan beta pemikiran berselang, anggaran lebih besar dari “context window” (jendela konteks) model. Turunkan anggaran hingga sebesar ukuran jendela konteks atau kurang.

### Penggunaan alat yang dipaksakan

```text wrap
Thinking may not be enabled when tool_choice forces tool use.
```

`tool_choice` bernilai `any` atau alat bernama. Atur `tool_choice` ke `auto` atau `none`.

## Selengkapnya tentang pemikiran diperpanjang

<CardGroup cols={2}>
  <Card title="Pemikiran diperpanjang" icon="clock" href="https://platform.claude.com/docs/id/build-with-claude/extended-thinking">
    Pengaturan usang untuk model-model sebelumnya. Tetapkan anggaran pemikiran tetap dengan `budget_tokens` di mana pemikiran adaptif tidak tersedia.
  </Card>

  <Card title="Migrasi" icon="arrow-right" href="https://platform.claude.com/docs/id/build-with-claude/extended-thinking/migration">
    Pindahkan permintaan yang mengatur `budget_tokens` ke pemikiran adaptif dan effort.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Referensi pemikiran diperpanjang" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference">
    Aturan anggaran, dukungan model, interleaving, struktur giliran, dan caching untuk pemikiran diperpanjang.
  </Card>
</CardGroup>
