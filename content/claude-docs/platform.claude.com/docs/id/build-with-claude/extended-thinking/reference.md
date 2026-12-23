---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 9c61e41766845903c81a1bd43045a31034844ea5130ae3cdf63f827012f8e8ec
---

---
title: Referensi pemikiran diperpanjang
url: https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference
description: Aturan anggaran, dukungan model, interleaving, struktur giliran, dan caching untuk pemikiran diperpanjang.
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

“Extended thinking” (pemikiran diperpanjang) sudah tidak digunakan lagi (deprecated). Blok, tampilan, streaming, dan penagihannya mengikuti aturan yang sama seperti “adaptive thinking” (pemikiran adaptif), dalam [Blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks).

## Field permintaan

(See `thinking_config_enabled` on `messages` in [the API reference](https://platform.claude.com/docs/id/api/messages#thinking_config_enabled).)

## Batas anggaran

| Batas | Nilai | Pada batas |
| ----- | ----- | ----- |
| `budget_tokens` minimum | 1.024 token | Nilai yang lebih kecil mengembalikan error 400. |
| Maksimum | Kurang dari `max_tokens` | Nilai yang sama atau lebih besar mengembalikan error 400. |
| Maksimum dengan interleaving | “Context window” (jendela konteks) model | Nilai yang lebih besar mengembalikan error 400. |
| Anggaran yang terpakai | Nilai yang Anda tetapkan | Tidak ditegakkan. Penggunaan bisa kurang dari atau melebihinya, dan `max_tokens` adalah batas kerasnya. |

Dengan interleaving, anggaran mencakup semua blok pemikiran dari satu giliran asisten, sehingga nilainya bisa lebih besar dari `max_tokens`.

## Model

| Model | Pemikiran diperpanjang | Pemikiran adaptif | Effort |
| ----- | ----- | ----- | ----- |
| Claude Mythos Preview | Ya | Ya | Ya |
| Claude Opus 4.6 | Ya, deprecated | Ya | Ya |
| Claude Sonnet 4.6 | Ya, deprecated | Ya | Ya |
| Claude Opus 4.5 | Ya | Tidak | Ya, bersama dengan anggaran |
| Claude Haiku 4.5 | Ya | Tidak | Tidak |

Semua model lain dalam [Tipe pemikiran berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#thinking-types-by-model), di Konfigurasi pemikiran, mengembalikan error 400 untuk `"enabled"`. Claude Sonnet 4.5, Claude Opus 4.1, Claude Opus 4, dan Claude Sonnet 4 hanya memiliki pemikiran diperpanjang pada platform yang masih melayaninya. [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations) memuat status mereka.

## Interleaving berdasarkan model

Dengan pemikiran diperpanjang, Claude berpikir di antara pemanggilan alat hanya dengan beta `interleaved-thinking-2025-05-14`.

| Model | Dengan beta |
| ----- | ----- |
| Claude Opus 4.5, Claude Haiku 4.5 | Melakukan interleaving |
| Claude Sonnet 4.5, Claude Opus 4.1, Claude Opus 4, Claude Sonnet 4 | Melakukan interleaving |
| Claude Sonnet 4.6 | Melakukan interleaving. Penggunaan ini sudah deprecated, jadi gunakan pemikiran adaptif. |
| Claude Opus 4.6 | Tidak berpengaruh. Hanya pemikiran adaptif yang melakukan interleaving. |
| Model yang menolak `"enabled"` | Tidak berpengaruh. Pemikiran adaptif melakukan interleaving tanpa beta. |

Claude API, Amazon Bedrock (`bedrock-mantle`), Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), dan Claude Models on Google Cloud (Google managed) menerima beta tersebut pada model apa pun, dan mengabaikannya jika tidak berpengaruh. Pada Amazon Bedrock (`bedrock-runtime`), kirimkan dalam array `anthropic_beta` di badan permintaan.

## Struktur giliran

* Claude berpikir di awal setiap giliran asisten yang tidak Anda isi sebelumnya (prefill).
* Giliran asisten terakhir dari permintaan harus dimulai dengan blok pemikiran. Jika tidak, API melayani permintaan dengan pemikiran dinonaktifkan.
* Aturan dalam [Pemikiran dengan penggunaan alat](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/tool-use) juga berlaku.

## Field permintaan lainnya

| Field | Dengan pemikiran diperpanjang |
| ----- | ----- |
| `tool_choice` | Hanya `auto` dan `none` |
| `max_tokens: 0` | Error 400, sehingga [pre-warming cache](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#pre-warming-the-cache) tidak dimungkinkan |
| `temperature`, `top_p`, `top_k` | Dibatasi saat pemikiran aktif. Lihat [Parameter sampling](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#sampling-parameters) di Konfigurasi pemikiran. |
| Respons yang diisi sebelumnya (prefill) | Dilayani dengan pemikiran dinonaktifkan, pada model yang menerima prefill |

## Caching prompt

Perubahan pada `budget_tokens` membuat pesan yang di-cache mengalami miss dan juga dapat membuat alat serta prompt sistem yang di-cache mengalami miss. Angka-angka ini berasal dari percakapan pada Claude Sonnet 4.6 dengan breakpoint di pesan pertama:

| Permintaan | Anggaran | Ditulis ke cache | Dibaca dari cache |
| ----- | ----- | ----- | ----- |
| 1 | 4.000 | 1.370 | 0 |
| 2 | 4.000 | 0 | 1.370 |
| 3 | 8.000 | 1.370 | 0 |

## Selengkapnya tentang pemikiran diperpanjang

<CardGroup cols={2}>
  <Card title="Pemikiran diperpanjang" icon="clock" href="https://platform.claude.com/docs/id/build-with-claude/extended-thinking">
    Pengaturan deprecated untuk model-model sebelumnya. Tetapkan anggaran pemikiran tetap dengan `budget_tokens` jika pemikiran adaptif tidak tersedia.
  </Card>

  <Card title="Migrasi" icon="arrow-right" href="https://platform.claude.com/docs/id/build-with-claude/extended-thinking/migration">
    Pindahkan permintaan yang menetapkan `budget_tokens` ke pemikiran adaptif dan effort.
  </Card>

  <Card title="Pemecahan masalah" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/extended-thinking/troubleshooting">
    Perbaiki error terkait `budget_tokens` dan `"enabled"`, serta pemikiran yang hilang di antara pemanggilan alat.
  </Card>
</CardGroup>
