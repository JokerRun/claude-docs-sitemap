---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off/troubleshooting
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 73ea950e7cd01b8b2ad4d98c6393f3a21ad83735bd95463bb28fa688958c32a6
---

---
title: Pemecahan masalah menonaktifkan pemikiran
url: https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off/troubleshooting
description: Perbaiki error tentang "disabled" dan "between_tools", serta masalah output saat pemikiran dinonaktifkan.
featureMetadata:
  status: stable
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
  supportedModels:
    - claude-opus-5
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-haiku-4-5-20251001
    - claude-opus-4-8
    - claude-opus-4-7
    - claude-opus-4-6
    - claude-sonnet-4-6
    - claude-opus-4-5-20251101
  supportedPlatforms:
    Claude API:
      availability: stable
      note: Claude Sonnet 5.5 menerima `between_tools`, pada effort `high` atau lebih rendah. Claude Haiku 5.5 dan Claude Opus 5 menerima `disabled`, pada effort `high` atau lebih rendah.
    Amazon Bedrock:
      availability: stable
      note: Claude Sonnet 5.5 menerima `between_tools`, pada effort `high` atau lebih rendah. Claude Haiku 5.5 dan Claude Opus 5 menerima `disabled`, pada effort `high` atau lebih rendah.
    Amazon Bedrock (bedrock-runtime):
      availability: stable
      note: Claude Sonnet 5.5 menerima `between_tools`, pada effort `high` atau lebih rendah. Claude Haiku 5.5 dan Claude Opus 5 menerima `disabled`, pada effort `high` atau lebih rendah.
    Claude Platform on AWS:
      availability: stable
      note: Claude Sonnet 5.5 menerima `between_tools`, pada effort `high` atau lebih rendah. Claude Haiku 5.5 dan Claude Opus 5 menerima `disabled`, pada effort `high` atau lebih rendah.
    Claude Models on Google Cloud (Anthropic managed):
      availability: stable
      note: Claude Sonnet 5.5 menerima `between_tools`, pada effort `high` atau lebih rendah. Claude Haiku 5.5 dan Claude Opus 5 menerima `disabled`, pada effort `high` atau lebih rendah.
    Claude Models on Google Cloud (Google managed):
      availability: stable
      note: Claude Sonnet 5.5 menerima `between_tools`, pada effort `high` atau lebih rendah. Claude Haiku 5.5 dan Claude Opus 5 menerima `disabled`, pada effort `high` atau lebih rendah.
    Microsoft Foundry:
      availability: stable
      note: Claude Sonnet 5.5 menerima `between_tools`, pada effort `high` atau lebih rendah. Claude Haiku 5.5 dan Claude Opus 5 menerima `disabled`, pada effort `high` atau lebih rendah.
---

## Pemanggilan alat atau tag XML muncul di teks

Gunakan pemikiran adaptif pada tingkat [effort](https://platform.claude.com/docs/id/build-with-claude/effort) yang lebih rendah. Dengan pemikiran dinonaktifkan, Claude Opus 5 dapat menulis pemanggilan alat ke dalam teksnya atau menyertakan `<thinking>` dan tag internal lainnya. Pemanggilan alat di dalam teks tidak pernah dijalankan, dan tetap berada dalam riwayat untuk giliran berikutnya.

Jika pemikiran harus tetap dinonaktifkan, hapus instruksi apa pun yang memberi tahu model untuk tidak berpikir, karena instruksi semacam itu membuat tag lebih mungkin muncul. Hal yang sama berlaku untuk `"between_tools"` pada Claude Sonnet 5.5. [Menulis prompt untuk Claude Opus 5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5#running-with-thinking-disabled) dan [Prompting untuk Claude Sonnet 5.5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5#running-without-up-front-thinking) memiliki lebih banyak perbaikan.

## Claude melewatkan pemanggilan alat saat output berupa JSON

Gunakan pemikiran adaptif untuk permintaan yang menggabungkan output JSON dengan alat Anda sendiri. Dengan pemikiran dinonaktifkan, Claude Haiku 5.5 dapat melewatkan pemanggilan yang diperlukannya.

## Blok pemikiran tetap dikembalikan

Kirim kembali blok tersebut tanpa perubahan bersama sisa giliran. Dengan `"between_tools"`, catatan yang ditulis Claude di antara pemanggilan alat adalah [pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates), yang datang sebagai blok `thinking` dengan teks ringkasan.

## Error

Dalam pesan-pesan ini, “thinking is disabled” juga mencakup `"between_tools"`. “Enable thinking” berarti pemikiran adaptif: hilangkan `thinking` atau kirim `{"type": "adaptive"}`.

Error ini adalah respons 400 `invalid_request_error`.

### Model selalu berpikir

```text wrap
"thinking.type.disabled" is not supported for this model. Use "thinking.type.adaptive" and to minimize thinking, set "output_config.effort" to "low".
```

Model selalu berpikir. Model mengembalikan pesan yang sama untuk `"between_tools"`, dengan nama tersebut di dalamnya. Hilangkan `thinking` dan turunkan effort, atau gunakan [model yang dapat menonaktifkan pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off#feature-availability).

### Model menerima `between_tools`

```text wrap
To turn thinking off on this model, send "thinking": {"type": "between_tools"} instead of {"type": "disabled"}. The model does not think before responding. The short updates it writes between tool calls come back as thinking blocks.
```

Claude Sonnet 5.5 menerima `"between_tools"` sebagai pengganti `"disabled"`. Kirim `{"type": "between_tools"}` pada effort `high` atau lebih rendah.

### `between_tools` tidak didukung

```text wrap
"thinking.type.between_tools" is not supported for this model.
```

Hanya Claude Sonnet 5.5 yang menerima `"between_tools"`. Kirim nilai yang diterima model. [Tipe pemikiran berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#thinking-types-by-model), di Konfigurasi pemikiran, mencantumkannya.

Pada Claude Sonnet 5.6, pesannya berlanjut seperti pada [Model selalu berpikir](https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off/troubleshooting#model-always-thinks). Jika Anda beralih ke model tersebut, rencanakan perubahan berikut:

* **Pemikiran selalu aktif:** Untuk membatasi biaya dan latensi yang dapat ditambahkannya, [mulai pada effort `low`](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking).
* **Pembaruan progres yang lebih panjang disembunyikan secara default:** Pembaruan yang lebih panjang dari satu atau dua kalimat dikembalikan sebagai blok `thinking` kosong kecuali Anda [mengatur nilai display untuk menampilkannya](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#show-thinking-text).

### Effort terlalu tinggi

```text wrap
output_config.effort '{level}' is not supported when thinking is disabled on this model. Use effort 'high' or below, or enable thinking.
```

Permintaan memiliki effort `xhigh` atau `max` dengan pemikiran dinonaktifkan, pada Claude Opus 5, Claude Sonnet 5.5, atau Claude Haiku 5.5. Turunkan effort ke `high` atau gunakan pemikiran adaptif.

### Effort berubah selama percakapan

```text wrap
messages.{i}: output_config.effort '{level}' differs from the '{current}' in effect before it; effort cannot change when thinking is disabled on this model. Use effort '{current}', or enable thinking.
```

Perubahan [effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message) menetapkan tingkat lain saat pemikiran dinonaktifkan. Hapus perubahan tersebut atau gunakan pemikiran adaptif.

### Field tambahan

```text wrap
thinking.{type}.{field}: Extra inputs are not permitted
```

Permintaan mengirim `display`, `budget_tokens`, atau `block_binding` bersama `"disabled"` atau `"between_tools"`. Kirim `type` saja.

### Claude Mythos Preview selalu berpikir

```text wrap
"thinking.type.disabled" is not supported for this model. Thinking defaults to adaptive mode when not specified; use "thinking.type.enabled" with "budget_tokens" for extended thinking.
```

Claude Mythos Preview selalu berpikir. Hilangkan `thinking` dan turunkan effort.

## Selengkapnya tentang menonaktifkan pemikiran

<CardGroup cols={2}>
  <Card title="Nonaktifkan pemikiran" icon="sliders" href="https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off">
    Dapatkan jawaban tanpa pemikiran di awal, pada model yang mengizinkannya.
  </Card>
</CardGroup>
