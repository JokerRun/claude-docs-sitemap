---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 00026b4504cabfc435947ccf5d24ee41d3f27463f3b3042e77d4b1df42f99bd9
---

---
title: Model fallback
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models
description: Model mana yang dapat mengambil alih permintaan yang ditolak, dan apa yang perlu diubah dalam permintaan ketika itu terjadi.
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

## Model fallback yang diizinkan

Dua hal memerlukan model fallback yang diizinkan dari model yang Anda minta: entri dalam daftar `fallbacks` dan percobaan ulang yang menukarkan kredit fallback. Percobaan ulang tanpa token dapat dikirim ke model mana pun.

| Model yang diminta | Model fallback yang diizinkan |
| ----- | ----- |
| Claude Fable 5.2 | `claude-fable-5-1`, `claude-opus-5`, `claude-opus-4-8` |
| Claude Fable 5.1 | `claude-opus-5`, `claude-opus-4-8` |
| Claude Fable 5 | `claude-opus-5`, `claude-opus-4-8` |
| Claude Opus 5.6 | `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8` |
| Claude Opus 5.5 | `claude-opus-5`, `claude-opus-4-8` |
| Claude Opus 5 | `claude-opus-4-8` |
| Claude Sonnet 5.6 | `claude-sonnet-5-5`, `claude-sonnet-5` |
| Claude Sonnet 5.5 | `claude-sonnet-5` |
| Claude Haiku 5.5 | Tidak ada |

* Setiap entri dalam daftar diperiksa terhadap baris model yang diminta, bukan baris entri sebelumnya.
* Model yang tidak dapat Anda akses dianggap tidak diizinkan.
* Di Amazon Bedrock dan Claude Models on Google Cloud (Google managed), Claude Fable 5.1 hanya menerima kredit dari penolakan `cryptanalysis`.
* Claude Haiku 5.5 tidak memiliki fallback sisi server dan tidak memiliki kredit fallback. Dengan `fallbacks: "default"`, permintaan yang ditolak tetap ditolak, dan daftar akan mengembalikan error 400. Percobaan ulang setelah penolakannya membayar harga penuh untuk menulis cache model fallback.

## Mencari daftar

Di Claude API, Claude Platform on AWS, dan Claude Models on Google Cloud (Anthropic managed), [Models API](https://platform.claude.com/docs/id/models/overview#using-the-models-api) mengembalikan daftar tersebut. Kirim beta `server-side-fallback` pada permintaan. Beta `fallback-credit` saja tidak akan menyertakan field tersebut.

(See `beta_model_info.allowed_fallback_models` on `beta/models` in [the API reference](https://platform.claude.com/docs/id/api/beta/models#beta_model_info.allowed_fallback_models).)

Models API tidak memublikasikan perutean yang digunakan oleh `fallbacks: "default"`. Untuk Claude Sonnet 5.5, perutean ini mencoba ulang penolakan `cyber` dan `frontier_llm` pada Claude Sonnet 5, dan tidak ada kategori lain. Untuk Claude Sonnet 5.6, perutean ini mencoba ulang penolakan `cyber` dan `frontier_llm` pada Claude Sonnet 5, penolakan `bio` dan `cryptanalysis` pada Claude Sonnet 5.5, dan tidak ada kategori lain.

## Blok pemikiran

Tidak ada model fallback yang diizinkan yang dapat membaca pemikiran dari model yang menolak, sehingga model fallback menjawab tanpa penalaran itu. API membuang blok yang tidak dapat dibaca oleh model, tidak mengembalikan error, dan tidak menagihnya.

| Percobaan ulang | Blok `thinking` dan `redacted_thinking` sebelumnya |
| ----- | ----- |
| Fallback sisi server atau sisi klien | Ditangani untuk Anda |
| Percobaan ulang Anda sendiri, dengan token kredit | Kirim tanpa perubahan. Menghapusnya akan menggagalkan pencocokan |
| Percobaan ulang Anda sendiri, tanpa token | Biarkan atau hapus. Biarkan jika model fallback dapat membacanya |

[Peralihan model mana yang mempertahankan penalaran](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#which-model-switches-keep-reasoning) mencantumkan model mana yang membaca blok mana. Misalnya, beberapa model membaca blok Claude Haiku 5.5.

## Pengaturan yang perlu diubah dalam percobaan ulang Anda sendiri

Model fallback memvalidasi percobaan ulang seperti permintaan lainnya, jadi periksa field yang bergantung pada model. Misalnya, Claude Haiku 5.5 menerima penggunaan alat yang dipaksakan, sedangkan Claude Sonnet 5.5 menolaknya.

| Pengaturan | Perubahan |
| ----- | ----- |
| `model` | ID model fallback di platform Anda |
| `thinking: {"type": "between_tools"}` | Hanya Claude Sonnet 5.5 yang menerimanya. Hilangkan `thinking` atau tetapkan tipe yang diterima oleh model fallback. Token kredit hanya bertahan pada opsi pertama, dan hanya jika permintaan yang ditolak mengirim `server-side-fallback-2026-07-01` |
| Tanpa field `thinking` | Claude Opus 4.8 kemudian berjalan tanpa pemikiran. Untuk mempertahankannya, kirim juga `{"type": "adaptive"}` pada permintaan pertama, karena menambahkannya hanya pada percobaan ulang akan menggagalkan pencocokan token kredit |
| `speed: "fast"` | Hapus, kecuali Anda memiliki mode cepat pada model fallback. [Fallback dengan mode cepat](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fast-mode) berisi aturannya |
| `output_config.effort` | Gunakan salah satu [tingkat effort](https://platform.claude.com/docs/id/build-with-claude/effort#effort-levels) model fallback |
| `fallbacks` | Hapus ketika Anda mengirim token kredit |
| Pesan `system` di dalam `messages` | Claude Sonnet 5 tidak mendukungnya. Hilangkan dari percobaan ulang, jangan kirim token kredit, dan [simpan di riwayat Anda](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#unchosen-switches-details) |
| [Effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message#feature-availability) | Claude Opus 4.8 dan Claude Sonnet 5 tidak memilikinya. Tanpa token kredit, hilangkan pesan tersebut dari percobaan ulang. Dengan token kredit, biarkan untuk Claude Opus 4.8. Untuk Claude Sonnet 5, atau jika percobaan ulang mengembalikan error 400 untuk pesan tersebut, hilangkan pesan dan tokennya |
| [Alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools) | Model fallback harus mendukungnya |

Ketika Anda menukarkan kredit, ubah hanya apa yang diizinkan oleh [Field yang harus cocok](https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption#fields-that-must-match).

## Giliran berikutnya

Pertahankan percakapan pada model yang menjawab. Fallback sisi server melakukannya dengan [sticky routing](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses#sticky-routing), dan fallback sisi klien melakukannya dengan [status fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback/reference#state)-nya. Kembali pada model yang pertama kali Anda minta, Claude membaca pemikiran dari kedua model, kecuali pasangan yang hanya berfungsi di [platform cloud](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#account-bound-thinking) yang dicantumkan oleh Pemikiran yang dipertahankan.

## Selengkapnya tentang penolakan dan fallback

<CardGroup cols={2}>
  <Card title="Penolakan dan fallback" icon="shield" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback">
    Seperti apa permintaan yang ditolak, dan cara mendapatkan jawaban dari model lain.
  </Card>

  <Card title="Harga penolakan dan fallback" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/pricing">
    Penolakan mana yang ditagih, dan apa yang ditambahkan oleh percobaan ulang pada model lain.
  </Card>

  <Card title="Pemecahan masalah penolakan dan fallback" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/troubleshooting">
    Perbaikan untuk respons kosong, penolakan berulang, dan penolakan yang tidak dicoba ulang oleh fallback mana pun.
  </Card>
</CardGroup>

## Referensi lainnya

<CardGroup cols={2}>
  <Card title="Respons penolakan" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/responses">
    Field dari penolakan, kapan penolakan muncul, dan bagaimana penolakan ditampilkan dalam batch, thread, compaction, dan Managed Agents.
  </Card>

  <Card title="Kategori penolakan" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories">
    Apa yang dicakup oleh setiap nilai kategori penolakan, model mana yang mengembalikannya, dan cara menanganinya.
  </Card>

  <Card title="Fallback dengan mode cepat" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fast-mode">
    Pada kecepatan berapa percobaan fallback berjalan, dan apa yang perlu ditetapkan untuk setiap cara fallback.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Mencoba ulang permintaan yang ditolak pada model lain" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model">
    Deteksi penolakan dalam kode Anda sendiri, kirim permintaan ke model kedua, dan pertahankan percakapan di sana.
  </Card>
</CardGroup>
