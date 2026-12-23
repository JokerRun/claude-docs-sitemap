---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: e2c44167ac66036d0e13d50aeb4d88b43ee3f89d04e367464c82a219c5bd946b
---

---
title: Kategori penolakan
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories
description: Apa yang dicakup oleh setiap nilai kategori penolakan, model mana yang mengembalikannya, dan cara menanganinya.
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

## Nilai

(See `refusal_stop_details.category` on `messages` in [the API reference](https://platform.claude.com/docs/id/api/messages#refusal_stop_details.category).)

Nilai yang sama muncul di `trigger.category` pada blok `fallback` dan di `stop_details.category` pada event idle Managed Agents. Nilai lainnya dapat ditambahkan.

## Penanganan berdasarkan kategori

| Kategori | Untuk permintaan yang tidak berbahaya |
| ----- | ----- |
| `cyber`, `cryptanalysis`, `bio`, `frontier_llm` | Coba ulang pada model fallback |
| `reasoning_extraction` | Ubah prompt. Tidak ada model fallback yang direkomendasikan |
| `null` | Coba ulang pada model fallback dan tampilkan pesan Anda sendiri |

Model fallback memiliki safeguard-nya sendiri dan juga dapat menolak. Dengan `fallbacks: "default"`, kategori tanpa model yang direkomendasikan tetap ditolak, seperti yang dijelaskan dalam [Perutean default](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/requests#default-routing). Pada Claude Opus 5.6 dan Claude Sonnet 5.6, fallback sisi server tidak pernah mencoba ulang penolakan `general_harms` atau `reasoning_extraction`, bahkan ketika Anda menyebutkan model fallback. [Harga penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/pricing#rates) mencantumkan kategori mana yang ditagih.

## Kategori berdasarkan model

Setiap model memiliki safeguard-nya sendiri. Tangani setiap nilai, termasuk nilai yang belum pernah Anda lihat dari model Anda.

| Model | Kategori |
| ----- | ----- |
| Claude Fable 5.2 | Keenamnya |
| Claude Opus 5.6 | `cyber`, `cryptanalysis`, `bio`, `frontier_llm`, dan `reasoning_extraction`, di antara lainnya |
| Claude Opus 5.5 | `cyber`, `cryptanalysis`, `bio`, dan `reasoning_extraction`, di antara lainnya |
| Claude Opus 5 | Lebih sedikit daripada Claude Opus 5.5 |
| Claude Sonnet 5.6 | Keenamnya |
| Claude Sonnet 5.5, Claude Haiku 5.5 | Semua kecuali `cryptanalysis` |

Claude Opus 5.6 mungkin menolak beberapa permintaan biologi yang dijawab oleh Claude Opus 5.5, dan model ini menolak lebih banyak permintaan tentang aspek-aspek tertentu dari pengembangan LLM, seperti riset pretraining. [Tangani penolakan safeguard](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#safeguard-refusals) dalam Menulis prompt untuk Claude Opus 5.6 memuat area-area tersebut.

Claude Sonnet 5.6 dapat menolak lebih banyak permintaan biologi daripada Claude Sonnet 5.5.

## Pekerjaan keamanan dan ilmu hayati

Menemukan kerentanan dalam kode sumber diperbolehkan, sedangkan pekerjaan keamanan siber dwiguna berisiko tinggi tidak diperbolehkan. Anda tetap dapat mengajukan pertanyaan kesehatan dan pendidikan sehari-hari, tetapi pada Claude Opus 5.6, safeguard mungkin menandai pertanyaan yang tidak berbahaya. Jika penolakan menghalangi pekerjaan sah organisasi Anda, ajukan permohonan ke program untuk kategori tersebut.

| Kategori | Program |
| ----- | ----- |
| `cyber` | [Cyber Verification Program](https://support.claude.com/en/articles/14604842) |
| `bio` | [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program) |

Life Sciences Verification Program tidak tersedia di [platform cloud](https://platform.claude.com/docs/id/api/overview#claude-api-vs-cloud-platforms).

## Riset kriptografi

Pada Claude Fable 5.2, Claude Mythos 5.2, dan Claude Opus 5.5, penolakan untuk riset yang bertujuan membobol kriptografi yang banyak digunakan dapat memiliki kategori `cryptanalysis`. Pekerjaan matematika dan keamanan siber yang tidak berbahaya juga dapat memicunya. Safeguard ini tidak dimaksudkan untuk menolak penggunaan kriptografi dalam perangkat lunak. Cyber Verification Program tidak mencabut penolakan ini.

Claude Opus 5.6 dan Claude Sonnet 5.6 juga dapat menolak riset yang bertujuan membobol kriptografi yang banyak digunakan. Cyber Verification Program tidak mencabut penolakan ini.

## Penolakan riset matematika

Claude Opus 5.6 dan Claude Sonnet 5.6 dapat menolak riset di bidang kriptografi, matematika, dan ilmu komputer teoretis yang mungkin secara tidak langsung membantu membobol kriptografi yang sudah diterapkan. Ini termasuk beberapa riset tidak berbahaya yang tampak tidak berkaitan dengan kriptografi. Apa yang dapat Anda harapkan bergantung pada bidangnya:

* **Sering ditolak:** Riset di bidang kriptografi, teori bilangan, teori kompleksitas, dan algoritma kuantum
* **Terkadang ditolak:** Riset di bidang seperti geometri aljabar dan kombinatorika, dan mungkin bidang lain yang menjadi landasan kriptografi modern
* **Seharusnya berfungsi seperti biasa:** Tugas kuliah matematika, matematika terapan, dan rekayasa kriptografi rutin

Penolakan riset matematika memiliki kategori `cryptanalysis`. Anda dapat [mencoba ulang penolakan tersebut pada model lain](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#picking-a-fallback-approach). Claude Opus 5.5 dan Claude Sonnet 5.5 lebih jarang menolak riset semacam ini. Dengan [`fallbacks: "default"`](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/requests#default-routing), kategori ini dirutekan dari Claude Opus 5.6 ke Claude Opus 5.5 dan dari Claude Sonnet 5.6 ke Claude Sonnet 5.5.

## Ekstraksi penalaran

Penolakan `reasoning_extraction` biasanya berasal dari prompt yang meminta Claude untuk menuliskan pemikiran atau penalarannya di output, kata demi kata atau dalam format tetap:

* Bagian `<thinking>`, `<reasoning>`, atau scratchpad yang diisi Claude sebelum menjawab
* Field `reasoning`, `thinking`, atau `trace` dalam output JSON atau dalam input alat
* Catatan pribadi Claude, atau log berjalan dari penalarannya
* Penalaran yang diminta secara verbatim atau secara lengkap

Kata-kata tersebut dapat berada dalam “system prompt” (prompt sistem), Skill, atau deskripsi alat. Giliran asisten sebelumnya dan contoh yang menampilkan penalaran dalam tag juga dapat memicunya.

| Untuk mendapatkan | Mintalah |
| ----- | ----- |
| Mengapa Claude memberikan suatu jawaban | Penjelasan singkat atau bukti di balik hasilnya |
| Apa yang dilakukan Claude | Ringkasan tindakan yang diambilnya |
| Gambaran penalarannya | Pemikiran adaptif dengan `thinking: {"type": "adaptive", "display": "summarized"}`, lalu baca [blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks) |

Model-model berikut mungkin mengembalikan kategori ini:

* Claude Fable 5.2, Claude Fable 5.1, dan Claude Fable 5
* Claude Mythos 5.2, Claude Mythos 5.1, dan Claude Mythos 5
* Claude Opus 5.6, Claude Opus 5.5, dan Claude Opus 5
* Claude Sonnet 5.6 dan Claude Sonnet 5.5
* Claude Haiku 5.5

Jika permintaan yang telah diubah kata-katanya masih ditolak, [hubungi dukungan](https://support.claude.com/en/articles/9015913-how-to-get-support) dan sertakan [ID permintaan](https://platform.claude.com/docs/id/api/errors#request-id).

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
    Field dari sebuah penolakan, kapan penolakan itu tiba, dan bagaimana penolakan itu tampil dalam batch, thread, compaction, dan Managed Agents.
  </Card>

  <Card title="Model fallback" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models">
    Model mana yang dapat mengambil alih permintaan yang ditolak, dan apa yang perlu diubah dalam permintaan saat model tersebut mengambil alih.
  </Card>

  <Card title="Fallback dengan mode cepat" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fast-mode">
    Pada kecepatan berapa percobaan fallback dijalankan, dan apa yang perlu diatur untuk setiap cara fallback.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Mencoba ulang permintaan yang ditolak pada model lain" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model">
    Deteksi penolakan dalam kode Anda sendiri, kirim permintaan ke model kedua, dan lanjutkan percakapan di sana.
  </Card>
</CardGroup>
