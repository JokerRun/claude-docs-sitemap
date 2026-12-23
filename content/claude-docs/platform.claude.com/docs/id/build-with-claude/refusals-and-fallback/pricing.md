---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/pricing
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: cc30b8d638ba92505bd315fba48f2541d438963d4afde8b9204918ffd36f11de
---

---
title: Harga penolakan dan fallback
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/pricing
description: Penolakan mana yang ditagih, dan apa yang ditambahkan oleh percobaan ulang pada model lain.
featureMetadata:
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
    - claude-haiku-5-5
  supportedPlatforms:
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

## Tarif

Penolakan dan fallback tidak memiliki biaya tersendiri. Penolakan yang ditagih dikenai biaya yang sama seperti permintaan lainnya, sesuai [harga model](https://platform.claude.com/docs/id/about-claude/pricing#model-pricing) dari model yang menjalankannya. Aturan ini berlaku di setiap platform.

| Penolakan | Ditagih |
| ----- | ----- |
| Di tengah respons, dalam kategori apa pun | Ya: input, dan output hingga titik penolakan |
| Sebelum ada output, dalam `bio`, `frontier_llm`, atau `reasoning_extraction` | Ya |
| Sebelum ada output, dalam `cyber`, `cryptanalysis`, atau `general_harms` | Tidak |
| Sebelum ada output, dengan kategori `null` | Tidak |

Kategori yang ditagih dapat berubah. [Kategori penolakan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories) menjelaskan masing-masing kategori.

## Cara penggunaan dihitung

Penolakan melaporkan token-nya di `usage` baik ditagih maupun tidak, dan tidak ada field yang menyatakan mana yang berlaku. Tentukan hal tersebut dari `stop_details.category` dan dari apakah model menghasilkan output.

Percobaan ulang pada model lain merupakan biaya terpisah, sesuai harga model tersebut. Biaya ini ditambahkan ke biaya apa pun untuk penolakan. Cache prompt dimiliki oleh satu model, sehingga percobaan ulang menulis percakapan ke cache model fallback. [Kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) menagih bagian yang sudah di-cache dengan harga baca sebagai gantinya. [Harga fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/pricing) menunjukkan bagaimana satu respons melaporkan setiap percobaan.

## Contoh perhitungan

Misalkan Claude Opus 5.5 menolak permintaan dengan 20.000 token input yang tidak di-cache, lalu Claude Opus 4.8 menjawabnya dalam 1.000 token. Asumsikan input tersebut memiliki jumlah yang sama pada kedua model. Harga dalam USD.

| Biaya | Sebelum ada output, tidak ditagih | Sebelum ada output, ditagih |
| ----- | ----- | ----- |
| Penolakan: 20.000 token input dengan harga $4 per juta | $0 | $0,08 |
| Percobaan ulang: 20.000 token input dengan harga $5 per juta | $0,10 | $0,10 |
| Percobaan ulang: 1.000 token output dengan harga $25 per juta | $0,025 | $0,025 |
| Total | $0,125 | $0,205 |

## Mengendalikan pengeluaran

* **Tetap gunakan model fallback:** Setelah fallback, kirim giliran percakapan berikutnya ke model yang menjawab. Cara ini menghemat percobaan yang kemungkinan akan ditolak lagi, dan Anda melepaskan model pertama untuk giliran-giliran tersebut.
* **Tukarkan kredit fallback:** Saat Anda menulis percobaan ulang, kirimkan token dari penolakan. Fallback sisi server dan sisi klien menerapkan kredit tersebut untuk Anda.
* **Perbaiki prompt yang meminta penalaran:** Penolakan `reasoning_extraction` ditagih setiap kali terjadi, dan model lain bukanlah solusinya. [Ekstraksi penalaran](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction) mencantumkan apa yang sebaiknya diminta sebagai gantinya.

## Selengkapnya tentang penolakan dan fallback

<CardGroup cols={2}>
  <Card title="Penolakan dan fallback" icon="shield" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback">
    Seperti apa permintaan yang ditolak, dan cara mendapatkan jawaban dari model lain.
  </Card>

  <Card title="Pemecahan masalah penolakan dan fallback" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/troubleshooting">
    Perbaikan untuk respons kosong, penolakan berulang, dan penolakan yang tidak dicoba ulang oleh fallback.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Respons penolakan" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/responses">
    Field dari sebuah penolakan, kapan penolakan tiba, dan bagaimana penolakan ditampilkan dalam batch, thread, compaction, dan Managed Agents.
  </Card>

  <Card title="Kategori penolakan" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories">
    Apa yang dicakup oleh setiap nilai kategori penolakan, model mana yang mengembalikannya, dan cara menanganinya.
  </Card>

  <Card title="Model fallback" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models">
    Model mana yang dapat mengambil alih permintaan yang ditolak, dan apa yang perlu diubah dalam permintaan saat hal itu terjadi.
  </Card>

  <Card title="Fallback dengan mode cepat" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fast-mode">
    Kecepatan apa yang digunakan percobaan fallback, dan apa yang perlu diatur untuk setiap cara fallback.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Mencoba ulang permintaan yang ditolak pada model lain" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model">
    Deteksi penolakan dalam kode Anda sendiri, kirim permintaan ke model kedua, dan pertahankan percakapan di sana.
  </Card>
</CardGroup>
