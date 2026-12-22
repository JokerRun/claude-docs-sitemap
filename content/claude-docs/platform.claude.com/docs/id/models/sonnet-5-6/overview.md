---
source: platform
url: https://platform.claude.com/docs/id/models/sonnet-5-6/overview
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: cfbe9bddefa8f05cf7f2ea821eaf8d09bca97ce674fb0c97f7dda6ebb9958633
---

---
title: Claude Sonnet 5.6
url: https://platform.claude.com/docs/id/models/sonnet-5-6/overview
description: "Sekilas tentang Claude Sonnet 5.6: kegunaannya, ID model di setiap platform, jendela konteks, batas output, harga, ketersediaan, serta panduan dan sumber daya untuk membangun dengannya."
---

**Latest.** Released December 21, 2026.

The best combination of speed and intelligence

Model ID: `claude-sonnet-5-6`

Context window: 1M tokens · Max output: 128K tokens · Input pricing: $2 / MTok · Output pricing: $10 / MTok

[Announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) · [What’s new](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6) · [Migration guide](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide)

Biarkan Claude membantu Anda membangun dengan Claude Sonnet 5.6

Migrasikan proyek yang sudah ada:

```text
/claude-api migrate proyek ini ke claude-sonnet-5-6
```

Periksa apa yang akan rusak:

```text
/claude-api sebutkan apa saja yang rusak saat beralih ke claude-sonnet-5-6. Jangan mengedit kode.
```

Perbarui prompt:

```text
/claude-api perbarui prompt proyek ini untuk claude-sonnet-5-6. Hanya perbaiki perilaku yang saya konfirmasi.
```

Mulai dari awal:

```text
/claude-api buat aplikasi kecil yang menggunakan claude-sonnet-5-6
```

## Tentang Claude Sonnet 5.6

Claude Sonnet 5.6 dibuat untuk beban kerja coding, agen, dan enterprise dengan cakupan yang jelas. Penggunaan umum mencakup perbaikan bug, pembuatan kode yang terarah, analisis data, pembuatan konten, pemahaman visual, dan “agentic tool use” (penggunaan alat agentik). [Pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking) adaptif selalu aktif, dan Anda mengontrol kedalamannya dengan [effort](https://platform.claude.com/docs/id/build-with-claude/effort).

## Panduan

<CardGroup cols={3}>
  <Card title="Yang baru" icon="sparkle" href="https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6">
    Tinjau kemampuan dan perubahan yang merusak kompatibilitas di Claude Sonnet 5.6.
  </Card>

  <Card title="Prompting" icon="lightbulb" href="https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6">
    Dapatkan hasil terbaik dari Claude Sonnet 5.6.
  </Card>

  <Card title="Migrasi" icon="arrows-left-right" href="https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide">
    Pindahkan kode Anda dari model sebelumnya ke Claude Sonnet 5.6.
  </Card>
</CardGroup>

## Spesifikasi

### Model IDs

| Platform | Model ID |
| :---- | :---- |
| Claude API | `claude-sonnet-5-6` |
| [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy) | `global.anthropic.claude-sonnet-5-6` |
| [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed) | `claude-sonnet-5-6` |
| [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry) | `claude-sonnet-5-6` |
| [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws) | `claude-sonnet-5-6` |
| [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed) | `claude-sonnet-5-6` |

### Pricing

| Feature | Value |
| :---- | :---- |
| Input | $2 / MTok |
| Output | $10 / MTok |
| [5m cache write](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) | $2.50 / MTok |
| [1h cache write](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) | $4 / MTok |
| [Cache read](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) | $0.10 / MTok |
| [Batch API](https://platform.claude.com/docs/id/build-with-claude/batch-processing) | 50% discount on input and output |

[Full price list](https://platform.claude.com/docs/id/about-claude/pricing)

### Capabilities

| Feature | Value |
| :---- | :---- |
| [Context window](https://platform.claude.com/docs/id/build-with-claude/context-windows) | 1M tokens |
| Max output | 128K tokens |
| [Thinking](https://platform.claude.com/docs/id/build-with-claude/thinking) | Adaptive (always on) |
| [Default effort](https://platform.claude.com/docs/id/build-with-claude/effort) | `medium` |
| Comparative latency | Fast |
| Input → output | Text and images → text |
| Reliable knowledge cutoff | Oct 2026 |
| Training data cutoff | Oct 2026 |

### Availability

| Feature | Value |
| :---- | :---- |
| [Status](https://platform.claude.com/docs/id/about-claude/model-deprecations) | Active (latest) |
| Released | December 21, 2026 |
| Retirement | Not sooner than December 21, 2027 |
| Platforms | Claude API, [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry), [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed) |

## Bandingkan model

| Model | Context | Max output | Price / MTok | Latency | Thinking | Default effort | Knowledge cutoff |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview) | 1M | 128K | $8 / $40 | Moderate | Adaptive (always on) | `high` | Jun 2026 |
| [Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview) | 1M | 128K | $4 / $20 | Moderate | Adaptive (always on) | `medium` | Oct 2026 |
| **Claude Sonnet 5.6** (this model) | 1M | 128K | $2 / $10 | Fast | Adaptive (always on) | `medium` | Oct 2026 |
| [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview) | 1M | 128K | From $0.10 / $0.50 | Fastest | Adaptive | `medium` | Jun 2026 |

* **Context:** 1M tokens is roughly 555k words or 2.5M Unicode characters on the current tokenizer (introduced with Claude Opus 4.7); models before it fit about 750k words in 1M tokens. 200k tokens is roughly 150k words.
* **Max output:** Synchronous Messages API limit. On the Message Batches API, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, and Claude Sonnet 4.6 support up to 300k output tokens with the output-300k-2026-03-24 beta header.
* **Price / MTok:** Input / output, base price per million tokens. Batch API requests are 50% off; prompt caching reads cost 10% of the base input price (2.5% on Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, and Claude Mythos 5.1, 5% on Claude Opus 5.6, Claude Opus 5.5, Claude Sonnet 5.6, and Claude Sonnet 5.5). See Pricing for the full list.
* **Latency:** Comparative latency, relative to the current lineup, as published in the models overview. Actual latency depends on prompt length, output length, and thinking effort.
* **Thinking:** Adaptive thinking lets the model decide how much to think, steered by effort. Extended thinking is the manual budget\_tokens mode on earlier models.
* **Default effort:** The effort parameter’s default on the Claude API. Models without a value don’t support the parameter.
* **Knowledge cutoff:** Reliable knowledge cutoff: the date through which the model’s knowledge is most extensive and reliable.

## Referensi

<CardGroup cols={3}>
  <Card title="Persyaratan permintaan" icon="check" href="https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#request-requirements">
    Pengaturan yang dapat menghasilkan error 400, seperti penggunaan alat yang dipaksakan, prefill, dan parameter sampling.
  </Card>

  <Card title="Pemikiran yang dipertahankan" icon="brain" href="https://platform.claude.com/docs/id/build-with-claude/preserved-thinking">
    Mengapa mengedit giliran sebelumnya dapat menghasilkan error 400 saat Anda mengirim kembali blok thinking.
  </Card>

  <Card title="Prompt sistem" icon="text" href="https://platform.claude.com/docs/id/release-notes/system-prompts/claude-sonnet-5-6">
    Prompt sistem yang digunakan Claude Sonnet 5.6 di claude.ai dan aplikasi Claude.
  </Card>

  <Card title="Memilih model yang tepat" icon="compass" href="https://platform.claude.com/docs/id/about-claude/models/choosing-a-model">
    Cara menimbang kemampuan, kecepatan, dan biaya.
  </Card>

  <Card title="ID model dan pembuatan versi" icon="fingerprint" href="https://platform.claude.com/docs/id/about-claude/models/model-ids-and-versions">
    Cara kerja ID model, alias, dan snapshot yang disematkan.
  </Card>

  <Card title="Models API" icon="code" href="https://platform.claude.com/docs/id/api/models/list">
    Cara melakukan kueri batas dan kemampuan model dari kode.
  </Card>
</CardGroup>

## Sumber daya tambahan

<CardGroup cols={3}>
  <Card title="Kartu sistem" icon="file" href="https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card">
    Evaluasi keamanan dan keputusan penerapan untuk Claude Sonnet 5.6.
  </Card>

  <Card title="Pengumuman" icon="rocket" href="https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6">
    Postingan peluncuran Claude Sonnet 5.6 di anthropic.com.
  </Card>
</CardGroup>
