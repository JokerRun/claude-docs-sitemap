---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/pricing
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 06238d267438de2c37bae31facfd40310334c0fd71a6ac3221c951ca58a295d9
---

---
title: Harga fallback sisi server
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/pricing
description: Bagaimana setiap percobaan dari sebuah permintaan ditagih, dan di mana respons melaporkannya.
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

## Tarif

Fallback sisi server tidak dikenakan biaya tambahan. Setiap percobaan ditagih sesuai [harga model](https://platform.claude.com/docs/id/about-claude/pricing#model-pricing) dari model yang menjalankannya.

| Percobaan | Ditagih |
| ----- | ----- |
| Menjawab permintaan | Ya |
| Menolak di tengah outputnya | Ya, termasuk output yang tidak disertakan oleh respons non-streaming |
| Menolak sebelum ada output | Hanya dalam [kategori yang ditagih](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/pricing#rates) |
| Dilewati oleh [sticky routing](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses#sticky-routing) atau tidak dapat dimulai | Tidak |

## Cara penggunaan dihitung

`usage.iterations` adalah catatan dari setiap percobaan. Hitungan `usage` tingkat atas hanya menggambarkan percobaan yang menghasilkan pesan yang dikembalikan dan tidak pernah menjumlahkan token dari model yang berbeda. Di sini, `FALLBACK_MODEL_ID` mewakili model yang menjawab.

```json Response
{
  "usage": {
    "input_tokens": 412,
    "output_tokens": 264,
    "iterations": [
      {
        "type": "message",
        "model": "claude-fable-5",
        "input_tokens": 535,
        "output_tokens": 0,
        "cache_read_input_tokens": 0,
        "cache_creation_input_tokens": 0
      },
      {
        "type": "fallback_message",
        "model": "FALLBACK_MODEL_ID",
        "input_tokens": 412,
        "output_tokens": 264,
        "cache_read_input_tokens": 0,
        "cache_creation_input_tokens": 0
      }
    ]
  }
}
```

* Percobaan yang ditolak melaporkan tokennya baik ditagih maupun tidak. Baca kategorinya dari `trigger.category` pada blok `fallback` yang mengikutinya.
* Dalam sebuah stream, teks yang ditulis oleh model pertama dihitung dalam token output-nya dan dihitung lagi dalam token input model fallback.
* API menerapkan [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) untuk Anda. Kredit ini ditampilkan sebagai pembacaan cache sebagai pengganti penulisan cache pada entri percobaan fallback, dan nilainya bisa nol. Giliran yang dilayani oleh sticky routing tidak mendapatkannya.
* Percobaan yang berjalan dalam mode cepat mengikuti [Harga mode cepat](https://platform.claude.com/docs/id/about-claude/pricing#fast-mode-pricing).

## Mengendalikan pengeluaran

* **Pertahankan `fallbacks` pada giliran berikutnya:** Sticky routing kemudian melewati model pertama, sehingga Anda tidak membayar percobaan yang kemungkinan besar akan ditolak.
* **Sebutkan model Anda:** Sebuah daftar memberi tahu Anda sebelumnya harga mana yang dapat berlaku. Anda kemudian perlu menjaga daftar tersebut tetap terkini sendiri.
* **Batasi sebuah percobaan:** Atur `max_tokens` atau `output_config.effort` pada sebuah entri untuk membatasi apa yang ditulis oleh model fallback.
* **Atur kecepatan:** Atur `speed` ke `null` pada sebuah entri untuk menjalankannya pada kecepatan dan harga standar.

## Selengkapnya tentang fallback sisi server

<CardGroup cols={2}>
  <Card title="Fallback sisi server" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback">
    Minta API mencoba ulang permintaan yang ditolak pada model lain dan mengembalikan satu respons.
  </Card>

  <Card title="Pemecahan masalah fallback sisi server" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/troubleshooting">
    Perbaikan untuk permintaan yang tidak melakukan fallback, respons dari model yang tidak terduga, dan error pada field fallbacks.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Permintaan fallback sisi server" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/requests">
    Aturan untuk field fallbacks, bagaimana pengaturan setiap percobaan ditentukan, dan cara kerjanya dengan fitur lain.
  </Card>

  <Card title="Respons fallback sisi server" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses">
    Isi respons setelah fallback, dengan dan tanpa streaming, serta apa yang perlu dikirim kembali pada giliran berikutnya.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Streaming respons dengan fallback sisi server" icon="lightning" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/streaming-a-response-with-server-side-fallback">
    Tampilkan teks saat di-stream, tandai titik di mana model lain mengambil alih, dan temukan model yang menjawab.
  </Card>
</CardGroup>
