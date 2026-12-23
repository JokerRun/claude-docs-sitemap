---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: b83899385397297a1cdf82e00abdd9ec21e6ab0e638462a10f8dbbaa9201e459
---

---
title: Konfigurasi pemikiran
url: https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration
description: Field thinking, apa yang dilakukan setiap model dengan setiap nilai, default tampilan, dan batasan yang berlaku dengan pemikiran.
featureMetadata:
  status: stable
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-mythos-preview
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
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
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

## Field permintaan

(See `create.thinking` on `messages/create` in [the API reference](https://platform.claude.com/docs/id/api/messages/create#create.thinking).)

| `type` | Fungsinya | Field lainnya |
| ----- | ----- | ----- |
| `"adaptive"` | [Pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive). Claude menentukan apakah dan seberapa banyak berpikir. | `display`, `block_binding` |
| `"disabled"` | Tanpa pemikiran. Lihat [Nonaktifkan pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off). | Tidak ada |
| `"between_tools"` | Tanpa pemikiran di awal. Pembaruan progres dikembalikan dengan berisi teks. | Tidak ada |
| `"enabled"` | [Pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking), yang sudah deprecated. Claude berpikir berdasarkan anggaran token. | `budget_tokens` (wajib), `display`, `block_binding` |

`block_binding` adalah bagian dari [pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking) dan memerlukan beta `thinking-binding-controls-2026-08-01`. [Pemeriksaan prefiks pada blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#preserved-thinking-controls) mencantumkan nilai-nilainya.

## Tipe pemikiran berdasarkan model

“Pada `high` atau lebih rendah” berarti permintaan berfungsi pada effort `low`, `medium`, dan `high` serta mengembalikan error 400 pada `xhigh` atau `max`.

| Model | Tanpa field `thinking` | `"adaptive"` | `"disabled"` | `"enabled"` |
| ----- | ----- | ----- | ----- | ----- |
| [Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview) | Adaptive | Adaptive | Error 400 | Error 400 |
| [Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview) | Adaptive | Adaptive | Error 400 | Error 400 |
| [Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview) | Adaptive | Adaptive | Error 400 | Error 400 |
| [Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/overview) | Adaptive | Adaptive | Error 400 | Error 400 |
| [Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview) | Adaptive | Adaptive | Error 400 | Error 400 |
| [Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview) | Adaptive | Adaptive | Error 400 | Error 400 |
| [Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview) | Adaptive | Adaptive | Nonaktif, pada `high` atau lebih rendah | Error 400 |
| [Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview) | Adaptive | Adaptive | Error 400 | Error 400 |
| [Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview) | Adaptive | Adaptive | Error 400 | Error 400 |
| [Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview) | Adaptive | Adaptive | Error 400 | Error 400 |
| [Mythos 5](https://platform.claude.com/docs/id/models/mythos-5/overview) | Adaptive | Adaptive | Error 400 | Error 400 |
| Mythos Preview | Adaptive | Adaptive | Error 400 | Extended |
| [Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview) | Adaptive | Adaptive | Nonaktif, pada `high` atau lebih rendah | Error 400 |
| [Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview) | Adaptive | Adaptive | Nonaktif | Error 400 |
| [Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview) | Nonaktif | Adaptive | Nonaktif | Error 400 |
| [Opus 4.7](https://platform.claude.com/docs/id/models/opus-4-7/overview) | Nonaktif | Adaptive | Nonaktif | Error 400 |
| [Opus 4.6](https://platform.claude.com/docs/id/models/opus-4-6/overview) | Nonaktif | Adaptive | Nonaktif | Extended, deprecated |
| [Sonnet 4.6](https://platform.claude.com/docs/id/models/sonnet-4-6/overview) | Nonaktif | Adaptive | Nonaktif | Extended, deprecated |
| [Opus 4.5](https://platform.claude.com/docs/id/models/opus-4-5/overview) | Nonaktif | Error 400 | Nonaktif | Extended |
| [Haiku 4.5](https://platform.claude.com/docs/id/models/haiku-4-5/overview) | Nonaktif | Error 400 | Nonaktif | Extended |

Hanya Claude Sonnet 5.5 yang menerima `"between_tools"`, yang menonaktifkan pemikiran di awal pada `high` atau lebih rendah. Setiap model lain mengembalikan error 400 untuk nilai tersebut.

Jika sebuah model menerima baik `"adaptive"` maupun `"enabled"`, gunakan `"adaptive"`. Pada model yang berpikir secara default, mengirim `{"type": "adaptive"}` sama dengan menghilangkan field tersebut, baik untuk perilaku maupun untuk caching.

Untuk memeriksa sebuah model dalam kode, baca [`capabilities.thinking.types`](https://platform.claude.com/docs/id/models/overview#using-the-models-api) dari Models API. Baca setiap key secara terpisah. Nilai yang didukung tetap dapat ditolak karena alasan lain, seperti tingkat effort.

## Nilai display

`display` menentukan teks apa yang dimuat oleh blok pemikiran. Ini tidak mengubah apa yang dihasilkan Claude, apa yang ditagihkan kepada Anda, atau signature, dan Anda dapat mengubahnya di antara permintaan.

| Nilai | Blok penalaran | Blok pembaruan progres | Header beta |
| ----- | ----- | ----- | ----- |
| `"summarized"` | Teks ringkasan | Teks ringkasan, tanpa apa pun yang membedakannya dari penalaran | Tidak ada |
| `"omitted"` | Kosong | Kosong | Tidak ada |
| `"updates"` | Kosong | Teks ringkasan | `thinking-display-updates-2026-08-18` |
| `"titles"` | Nol atau lebih [judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/titles), jika Anda melakukan streaming | Paling banyak satu judul | `thinking-display-titles-2026-12-01` |

* Dengan `"omitted"`, stream tidak mengirim teks pemikiran, sehingga jawaban dimulai lebih cepat.
* `display` dengan `"disabled"` atau `"between_tools"` mengembalikan error 400.
* Ketika Claude melewatkan pemikiran, tidak ada blok, apa pun nilainya.
* Hash Ruby biasa menerima `display:`, dan kelas Ruby bertipe menuliskannya sebagai `display_`.

## Default display berdasarkan model

| Default | Model |
| ----- | ----- |
| `"omitted"` | Claude Fable 5.2, Claude Mythos 5.2, Claude Opus 5.6, Claude Sonnet 5.6, Claude Opus 5.5, Claude Sonnet 5.5, Claude Haiku 5.5, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Mythos Preview, Claude Opus 5, Claude Sonnet 5, Claude Opus 4.8, Claude Opus 4.7 |
| `"summarized"` | Claude Opus 4.6, Claude Sonnet 4.6, Claude Opus 4.5, Claude Haiku 4.5 |

## Pemikiran dan effort

`thinking` menentukan apakah Claude berpikir dalam blok pemikiran. [Effort](https://platform.claude.com/docs/id/build-with-claude/effort), di `output_config.effort`, menentukan seberapa banyak kerja yang dicurahkan untuk seluruh respons.

| Tujuan | Perubahan |
| ----- | ----- |
| Biaya atau latensi lebih rendah | Turunkan effort. Ini memperkecil seluruh respons, termasuk pemikiran. |
| Pemikiran lebih sering atau lebih mendalam | Naikkan effort, lalu [arahkan pemikiran dari prompt](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive#steer-thinking-from-the-prompt). |
| Tidak ada teks pemikiran dalam respons | Atur `display` ke `"omitted"`. |
| Batas keras pada output | Atur `max_tokens`. |
| Target untuk seluruh loop agen | Atur [anggaran tugas](https://platform.claude.com/docs/id/build-with-claude/task-budgets). |

## Batas output

`max_tokens` mencakup pemikiran dan teks bersama-sama, dan Claude tidak menulis melewatinya. Dalam loop alat, setiap permintaan memiliki batasnya sendiri. Permintaan dengan [alat server](https://platform.claude.com/docs/id/agents-and-tools/tool-use/server-tools) dapat memanggil model lebih dari sekali, sehingga `usage.output_tokens`-nya dapat lebih tinggi dari `max_tokens`. Tabel berikut mencantumkan maksimum setiap model, dan [output diperpanjang](https://platform.claude.com/docs/id/build-with-claude/batch-processing#extended-output-beta) menaikkannya dalam batch.

| Model | Max output tokens | Batches beta ceiling |
| :---- | :---- | :---- |
| Claude Fable 5.2 | 128K | — |
| Claude Mythos 5.2 | 128K | — |
| Claude Fable 5.1 | 128K | — |
| Claude Mythos 5.1 | 128K | — |
| Claude Fable 5 | 128K | — |
| Claude Mythos 5 | 128K | — |
| Claude Mythos Preview | 128K | Not available |
| Claude Opus 5.6 | 128K | Not available |
| Claude Opus 5.5 | 128K | 300K |
| Claude Opus 5 | 128K | 300K |
| Claude Opus 4.8 | 128K | 300K |
| Claude Opus 4.7 | 128K | 300K |
| Claude Opus 4.6 | 128K | 300K |
| Claude Opus 4.5 | 64K | Not available |
| Claude Sonnet 5.6 | 128K | Not available |
| Claude Sonnet 5.5 | 128K | 300K |
| Claude Sonnet 5 | 128K | 300K |
| Claude Sonnet 4.6 | 128K | 300K |
| Claude Haiku 5.5 | 128K | 300K |
| Claude Haiku 4.5 | 64K | Not available |

Dengan [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption) diaktifkan, blok `thinking` yang belum selesai dihilangkan dari `content`, tidak memiliki signature, dan tidak dapat dikirim kembali. Hanya token yang melanjutkannya.

## Permintaan panjang

Perkirakan waktu respons yang lebih lama ketika Claude berpikir. Permintaan dengan lebih dari sekitar 32.000 token pemikiran dapat mengalami timeout dan batas koneksi, jadi gunakan [pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing) untuk permintaan tersebut. SDK juga dapat menolak nilai `max_tokens` yang besar tanpa streaming, meskipun API tidak memiliki aturan seperti itu. Tabel berikut berisi ambang batas untuk setiap SDK, dan [Permintaan panjang](https://platform.claude.com/docs/id/api/errors#long-requests) menunjukkan cara mendapatkan satu pesan lengkap dari stream.

| SDK | Menolak ketika | Memunculkan |
| ----- | ----- | ----- |
| Python | `max_tokens` lebih dari 21.333 | `ValueError` |
| TypeScript | `max_tokens` lebih dari 21.333 | `AnthropicError` |
| Go | `MaxTokens` lebih dari 21.333 | Sebuah error |
| Ruby | `max_tokens` lebih dari 21.333 | `ArgumentError` |
| Rust | `max_tokens` lebih dari 21.333 | Sebuah error |
| C#, Java, PHP, dan CLI | Tidak pernah, untuk model di [Model Claude](https://platform.claude.com/docs/id/models/overview) | Tidak ada. Permintaan berjalan hingga timeout-nya |

## Parameter sampling

| Versi API | Model | `temperature` | `top_p` | `top_k` |
| ----- | ----- | ----- | ----- | ----- |
| `2026-10-21` | Semua | Tidak ada | Tidak ada | Tidak ada |
| `2023-06-01` | Claude 4.7 dan model yang lebih baru, Claude Mythos Preview | Hanya 1 | Hanya 0,99 | Tidak ada |
| `2023-06-01` | Claude Opus 4.6, Claude Sonnet 4.6, Claude Opus 4.5, Claude Haiku 4.5, dengan pemikiran | Hanya 1 | 0,95–1 | Tidak ada |
| `2023-06-01` | Empat model yang sama, tanpa pemikiran | 0–1 | 0–1 | 0 atau lebih |

Nilai lainnya mengembalikan error 400. Pada Claude 4.7 dan model yang lebih baru, `top_p` bernilai 1 mengembalikan error, meskipun deskripsi field mengizinkan 0,99 atau lebih.

Permintaan yang memiliki `temperature` dan `top_p` sekaligus mengembalikan error 400 pada setiap model dalam tabel, bahkan pada nilai default. `top_k` dapat dikombinasikan dengan salah satunya.

## Field permintaan lainnya

| Field | Dengan pemikiran |
| ----- | ----- |
| `temperature`, `top_p`, `top_k` | Tidak diterima di versi API `2026-10-21`. Untuk versi sebelumnya, lihat [Parameter sampling](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#sampling-parameters). |
| Pesan `assistant` terakhir | Claude 4.6 dan model yang lebih baru serta Claude Mythos Preview menolak [prefill](https://platform.claude.com/docs/id/build-with-claude/working-with-messages#putting-words-in-claudes-mouth). Pada model lain, API melayani permintaan yang di-prefill dengan pemikiran dinonaktifkan. |
| `stop_sequences` | Dicocokkan hanya di luar pemikiran. Urutan yang ditulis Claude saat berpikir tidak mengakhiri respons. |
| `tool_choice` | Lihat [Pilihan alat](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/tool-use#tool-choice) di Pemikiran dengan penggunaan alat. |
| `output_config.format` | Berfungsi. Blok teks hanya memuat JSON, sehingga pemikiran adalah tempat Claude menyusun jawabannya. |
| `context_management` | [Pembersihan blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/context-editing#thinking-block-clearing) mengembalikan error 400 ketika pemikiran dinonaktifkan. |
| `compaction`, atau edit `compact_20260112` | Panggilan ringkasan menggunakan `thinking` dari permintaan, dalam batas `max_tokens`. Lihat [Compaction sesuai permintaan](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand) dan [Compaction pada ambang batas token](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold). |
| Alat advisor di `tools` | `thinking` hanya berlaku untuk executor. Lihat [Alat advisor](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool). |
| `thread` | `thinking` bersifat tetap untuk sebuah [thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads#what-to-send), kecuali `display` dan `block_binding`. |
| `fallbacks` | Lihat [Permintaan fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/requests) untuk tipe yang digunakan setiap model fallback. |
| `cache_control` | Lihat [Caching prompt](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/context-and-caching#prompt-caching) di Konteks dan caching pemikiran. |

## Endpoint lainnya

* **Kompatibilitas OpenAI SDK:** `"adaptive"` mengembalikan error 400 di sana. [Kompatibilitas OpenAI SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/libraries/openai-sdk#thinking-support) mencantumkan nilai-nilai yang berfungsi.

## Managed Agents

Managed Agents mengatur konfigurasi pemikiran, dan agen tidak memiliki field `thinking`. Agen menggunakan pemikiran adaptif, kecuali pada model Claude 4.5, yang menggunakan pemikiran diperpanjang dengan anggaran tetap yang tidak dapat Anda ubah. Event `agent.thinking` dari sebuah sesi menandakan progres dan tidak membawa teks pemikiran.

## Selengkapnya tentang pemikiran

<CardGroup cols={2}>
  <Card title="Pemikiran" icon="brain" href="https://platform.claude.com/docs/id/build-with-claude/thinking">
    Biarkan Claude menalar suatu masalah sebelum menjawab, dan pilih seberapa banyak penalaran tersebut yang Anda lihat.
  </Card>

  <Card title="Harga" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/thinking/pricing">
    Bagaimana token pemikiran ditagih, di mana respons melaporkannya, dan cara membatasi biaya pemikiran.
  </Card>

  <Card title="Pemecahan masalah" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting">
    Perbaiki blok pemikiran yang kosong atau hilang, jawaban yang terpotong, cache hit yang hilang, dan error terkait blok pemikiran.
  </Card>

  <Card title="FAQ" icon="help" href="https://platform.claude.com/docs/id/build-with-claude/thinking/faq">
    Jawaban singkat tentang apa yang ditampilkan pemikiran, berapa biayanya, dan apa yang harus disimpan dan dikirim kembali.
  </Card>
</CardGroup>

## Referensi lainnya

<CardGroup cols={2}>
  <Card title="Blok pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks">
    Blok pemikiran dan pemikiran yang disamarkan dalam respons, ringkasan dan signature-nya, cara streaming-nya, dan cara mengirimkannya kembali.
  </Card>

  <Card title="Pemikiran dengan penggunaan alat" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/tool-use">
    Cara kerja pemikiran dalam loop alat, dengan blok yang harus dikirim kembali, perubahan selama giliran, pilihan alat, dan di mana pemikiran muncul.
  </Card>

  <Card title="Konteks dan caching pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/context-and-caching">
    Blok pemikiran sebelumnya mana yang disimpan setiap model, bagaimana pemikiran dihitung terhadap jendela konteks, dan apa yang membatalkan cache prompt.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Streaming ringkasan pemikiran" icon="lightbulb" href="https://platform.claude.com/docs/id/build-with-claude/thinking/examples/streaming-thinking-summaries">
    Tampilkan ringkasan pemikiran Claude saat tiba, lalu jawabannya.
  </Card>

  <Card title="Membangun agen yang berpikir di seluruh panggilan alat" icon="graduation-cap" href="https://platform.claude.com/docs/id/build-with-claude/thinking/examples/think-with-tools-across-turns">
    Bangun agen inventaris kecil yang menalar di antara panggilan alat dan mempertahankan penalarannya dari satu giliran ke giliran berikutnya.
  </Card>
</CardGroup>
