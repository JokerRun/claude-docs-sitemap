---
source: platform
url: https://platform.claude.com/docs/id/models/sonnet-5-5/overview
fetched_at: 2026-12-19T02:10:55.234426Z
sha256: d97d351dc6737f520686a0c138962d349e3a6288e40b8b6694193849f5ff1217
---

---
title: Claude Sonnet 5.5
url: https://platform.claude.com/docs/id/models/sonnet-5-5/overview
description: "Ikhtisar Claude Sonnet 5.5: kegunaannya, ID model di setiap platform, jendela konteks, batas output, harga, ketersediaan, serta panduan dan sumber daya untuk membangun dengannya."
---

**Latest.** Released September 28, 2026.

The best combination of speed and intelligence

Model ID: `claude-sonnet-5-5`

Context window: 1M tokens · Max output: 128K tokens · Input pricing: $2 / MTok · Output pricing: $10 / MTok

[Announcement](https://www.anthropic.com/claude-sonnet-5-5) · [What’s new](https://platform.claude.com/docs/id/models/sonnet-5-5/whats-new-sonnet-5-5) · [Migration guide](https://platform.claude.com/docs/id/models/sonnet-5-5/migration-guide)

## Ikhtisar

Claude Sonnet 5.5 dibuat untuk beban kerja coding, agen, dan enterprise dengan cakupan yang jelas. Contohnya meliputi perbaikan bug, pembuatan kode yang terarah, analisis data, pembuatan konten, pemahaman visual, dan penggunaan alat agentik.

## Perbandingannya

| Model | Context | Max output | Price / MTok | Latency | Thinking | Default effort | Knowledge cutoff |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview) | 1M | 128K | $8 / $40 | Moderate | Adaptive (always on) | `high` | Jun 2026 |
| [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview) | 1M | 128K | $4 / $20 | Moderate | Adaptive (always on) | `medium` | Jun 2026 |
| **Claude Sonnet 5.5** (this model) | 1M | 128K | $2 / $10 | Fast | Adaptive | `high` | Jun 2026 |
| [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview) | 1M | 128K | From $0.10 / $0.50 | Fastest | Adaptive | `medium` | Jun 2026 |

* **Context:** 1M tokens is roughly 555k words or 2.5M Unicode characters on the current tokenizer (introduced with Claude Opus 4.7); models before it fit about 750k words in 1M tokens. 200k tokens is roughly 150k words.
* **Max output:** Synchronous Messages API limit. On the Message Batches API, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, and Claude Sonnet 4.6 support up to 300k output tokens with the output-300k-2026-03-24 beta header.
* **Price / MTok:** Input / output, base price per million tokens. Batch API requests are 50% off; prompt caching reads cost 10% of the base input price (2.5% on Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, and Claude Mythos 5.1, 5% on Claude Opus 5.5 and Claude Sonnet 5.5). See Pricing for the full list.
* **Latency:** Comparative latency, relative to the current lineup, as published in the models overview. Actual latency depends on prompt length, output length, and thinking effort.
* **Thinking:** Adaptive thinking lets the model decide how much to think, steered by effort. Extended thinking is the manual budget\_tokens mode on earlier models.
* **Default effort:** The effort parameter’s default on the Claude API. Models without a value don’t support the parameter.
* **Knowledge cutoff:** Reliable knowledge cutoff: the date through which the model’s knowledge is most extensive and reliable.

## Spesifikasi

### Model IDs

| Platform | Model ID |
| :---- | :---- |
| Claude API | `claude-sonnet-5-5` |
| [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock) | `anthropic.claude-sonnet-5-5` |
| [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy) | `global.anthropic.claude-sonnet-5-5` |
| [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed) | `claude-sonnet-5-5` |
| [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry) | `claude-sonnet-5-5` |
| [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws) | `claude-sonnet-5-5` |
| [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed) | `claude-sonnet-5-5` |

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
| [Max output (Batch API, beta)](https://platform.claude.com/docs/id/build-with-claude/batch-processing#extended-output-beta) | 300K tokens |
| [Thinking](https://platform.claude.com/docs/id/build-with-claude/thinking) | Adaptive |
| [Default effort](https://platform.claude.com/docs/id/build-with-claude/effort) | `high` |
| Comparative latency | Fast |
| Input → output | Text and images → text |
| Reliable knowledge cutoff | Jun 2026 |
| Training data cutoff | Jun 2026 |

### Availability

| Feature | Value |
| :---- | :---- |
| [Status](https://platform.claude.com/docs/id/about-claude/model-deprecations) | Active (latest) |
| Released | September 28, 2026 |
| Retirement | Not sooner than September 28, 2027 |
| Platforms | Claude API, [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock), [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry), [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed) |

## Hal yang perlu diketahui

* “[Adaptive thinking](https://platform.claude.com/docs/id/build-with-claude/thinking)” (pemikiran adaptif) aktif secara default. Untuk [menonaktifkan pemikiran di awal](https://platform.claude.com/docs/id/build-with-claude/thinking#turning-thinking-off), kirim pengaturan terendah, `thinking: {type: "between_tools"}`, pada tingkat effort `high` atau lebih rendah. Tipe `"disabled"` akan menghasilkan error 400.
* Mengatur `temperature`, `top_p`, atau `top_k` akan menghasilkan error 400.
* Panjang prompt minimum yang dapat di-cache adalah 512 token. Lihat [Caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#cache-limitations).
* Pada [Message Batches API](https://platform.claude.com/docs/id/build-with-claude/batch-processing#extended-output-beta), Claude Sonnet 5.5 mendukung hingga 300k token output dengan header beta `output-300k-2026-03-24`.
* Kueri batas dan kemampuan secara terprogram dengan [Models API](https://platform.claude.com/docs/id/api/models/list).

## Sumber daya

<CardGroup cols={3}>
  <Card title="Prompting untuk Claude Sonnet 5.5" icon="lightbulb" href="https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5">
    Perbedaan perilaku dan pola prompting yang khusus untuk Claude Sonnet 5.5.
  </Card>

  <Card title="Effort" icon="sliders" href="https://platform.claude.com/docs/id/build-with-claude/effort">
    Kontrol untuk kedalaman pemikiran, latensi, dan biaya. Pilih level untuk setiap beban kerja.
  </Card>

  <Card title="Pemikiran adaptif" icon="brain" href="https://platform.claude.com/docs/id/build-with-claude/thinking">
    Cara kerja pemikiran adaptif, pengaturan pemikiran mana yang diterima setiap model, dan bagaimana blok pemikiran dipertahankan.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={3}>
  <Card title="Prompt sistem" icon="text" href="https://platform.claude.com/docs/id/release-notes/system-prompts/claude-sonnet-5-5">
    Prompt sistem yang digunakan Claude Sonnet 5.5 di claude.ai dan aplikasi Claude.
  </Card>

  <Card title="Kartu sistem" icon="file" href="https://www.anthropic.com/document/claude-sonnet-5-5-system-card">
    Evaluasi keamanan dan keputusan penerapan untuk Claude Sonnet 5.5.
  </Card>

  <Card title="Harga" icon="coins" href="https://platform.claude.com/docs/id/about-claude/pricing">
    Daftar harga lengkap, termasuk diskon batch dan tarif caching prompt.
  </Card>

  <Card title="ID model dan pembuatan versi" icon="fingerprint" href="https://platform.claude.com/docs/id/about-claude/models/model-ids-and-versions">
    Cara kerja ID model, alias, dan snapshot yang disematkan.
  </Card>

  <Card title="Penghentian model" icon="clock" href="https://platform.claude.com/docs/id/about-claude/model-deprecations">
    Status siklus hidup dan komitmen penghentian untuk setiap model Claude.
  </Card>
</CardGroup>
