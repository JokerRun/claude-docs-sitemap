---
source: platform
url: https://platform.claude.com/docs/id/claude_api_primer
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: da4375fb8ac23cc24933d1a2a5c46372a1aa28cef5627136f8b98ae2fd291442
---

---
title: Panduan dasar penggunaan API untuk Claude
url: https://platform.claude.com/docs/id/claude_api_primer
description: Dasar-dasar Claude API dalam satu halaman, ditulis untuk Claude dan agen lainnya.
---

Halaman ini memberikan kepada Claude, atau agen lain mana pun yang menulis kode untuk Claude API, dasar-dasarnya di satu tempat. Halaman ini mencakup ID model, permintaan Messages API dengan teks dan gambar, thinking, penggunaan alat beserta error-nya, output JSON, dan streaming. Instruksi di halaman ini ditujukan bagi siapa pun yang mengirim permintaan, dan “Claude” adalah model yang menjawabnya.

Untuk selebihnya, lihat [referensi Messages API](https://platform.claude.com/docs/id/api/messages/create) dan panduan yang ditautkan oleh setiap bagian.

## Model

| Peran | Model dan ID |
| ----- | ----- |
| Default yang direkomendasikan untuk sebagian besar pekerjaan, termasuk coding agentik yang kompleks | Claude Opus 5.6 (`claude-opus-5-6`) |
| Peningkatan untuk tugas agentik dan riset jangka panjang yang paling sulit, dengan harga 2x Claude Opus 5.6 | Claude Fable 5.2 (`claude-fable-5-2`) |
| Untuk tugas yang membutuhkan kecepatan sekaligus kecerdasan | Claude Sonnet 5.6 (`claude-sonnet-5-6`) |
| Untuk tugas yang cepat dan hemat biaya | Claude Haiku 5.5 (`claude-haiku-5-5`) |
| Model Opus sebelumnya | Claude Opus 5.5 (`claude-opus-5-5`) |
| Model Sonnet sebelumnya | Claude Sonnet 5.5 (`claude-sonnet-5-5`) |
| Model Haiku sebelumnya | Claude Haiku 4.5 (`claude-haiku-4-5-20251001`) |

Dari model-model ini, hanya Claude Opus 5.6 dan Claude Fable 5.2 yang memerlukan retensi data 30 hari. Beberapa organisasi memenuhi syarat untuk menggunakannya dengan “zero data retention” (retensi data nol), atau ZDR, sebagai gantinya. Jika Anda memiliki pengaturan ZDR atau menggunakan platform cloud, periksa terlebih dahulu [persyaratan retensi data khusus model](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Claude API mengembalikan error 400 jika konfigurasi Anda tidak memenuhinya.

## Memanggil API

### Permintaan dan respons dasar

<CodeGroup exclude="shell:cURL, typescript, csharp, go, java, php, ruby">
  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --message '{"role": "user", "content": "Hello, Claude"}'
  ```

  ```python Python
  import anthropic

  message = anthropic.Anthropic().messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
  )
  print(message)
  ```
</CodeGroup>

```json Output
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "Hello!"
    }
  ],
  "model": "claude-opus-5-6",
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 12,
    "output_tokens": 6
  }
}
```

### Beberapa giliran percakapan

Secara default, Messages API bersifat “stateless” (tanpa status), sehingga Anda mengirimkan seluruh riwayat percakapan dengan setiap permintaan. Untuk melanjutkan percakapan, tambahkan dua pesan ke `messages`:

1. Pesan `assistant` dengan array `content` dari respons, tanpa diubah. Selama penggunaan alat, blok `thinking` dan `tool_use`-nya harus dikembalikan apa adanya.
2. Pesan `user` berikutnya.

Anda juga dapat menulis pesan `assistant` sendiri, seperti yang dilakukan contoh berikut. Jika Anda meletakkannya di posisi terakhir dalam `messages`, pesan tersebut [mengisi awal respons Claude](https://platform.claude.com/docs/id/claude_api_primer#putting-words-in-claudes-mouth). Dalam permintaan, `content` dapat berupa string atau array blok.

<CodeGroup exclude="shell:cURL, typescript, csharp, go, java, php, ruby">
  ```bash CLI
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 1024
  messages:
    - role: user
      content: Hello, Claude
    - role: assistant
      content: Hello!
    - role: user
      content: Can you describe LLMs to me?
  YAML
  ```

  ```python Python
  import anthropic

  message = anthropic.Anthropic().messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[
          {"role": "user", "content": "Hello, Claude"},
          {"role": "assistant", "content": "Hello!"},
          {"role": "user", "content": "Can you describe LLMs to me?"},
      ],
  )
  print(message)
  ```
</CodeGroup>

Setelah Anda mengirim permintaan, biarkan `system`, `tools`, dan pesan-pesannya tidak berubah selama sisa percakapan. Jika tidak, mengirim blok `thinking` kembali ke [model dengan pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#outcomes) dapat mengembalikan error 400.

Dengan [thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads), yang masih dalam tahap beta, API dapat menyimpan percakapan sehingga setiap permintaan berikutnya hanya mengirimkan pesan-pesan baru. Thread bersifat best-effort dan berumur pendek. Rancang aplikasi Anda dengan asumsi bahwa thread kedaluwarsa 5 menit setelah respons terakhir yang disimpan API. API menghapus setiap thread paling lambat 1 jam setelah penggunaan terakhirnya. Simpan sendiri salinan percakapan tersebut. Jika permintaan berikutnya mengembalikan error 404 dengan `error.details.error_code` yang diatur ke `thread_not_found`, kirim ulang seluruh percakapan dan mulai thread baru.

### Mengisi awal respons Claude

“Prefill” (pengisian awal) adalah teks yang Anda tulis dalam pesan `assistant` dan letakkan di posisi terakhir dalam `messages`. Pesan `assistant` di posisi lain mana pun dalam `messages` bukanlah prefill. Claude melanjutkan teks yang diisi di awal, dan respons hanya berisi lanjutannya.

Gunakan prefill untuk menentukan bagaimana respons dimulai, misalnya, untuk memulainya dalam format tetap atau untuk melewati pembukaan.

Apakah API menerima prefill bergantung pada modelnya:

* **Model Claude 4.5 dan yang lebih awal:** API menerima prefill kecuali model tersebut sudah dipensiunkan pada platform yang Anda gunakan. Semua permintaan ke model yang sudah dipensiunkan akan gagal. Untuk memeriksa status model, lihat [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations).
* **Semua model lainnya:** API mengembalikan error 400 (lihat bagian [Prefill tidak didukung](https://platform.claude.com/docs/id/api/errors#prefill-not-supported) di halaman Error Claude API). Gunakan salah satu [alternatif untuk prefill](https://platform.claude.com/docs/id/claude_api_primer#alternatives-to-a-prefill) sebagai gantinya.

Claude Opus 4.5 dihentikan (deprecated) di [platform yang dioperasikan Anthropic](https://platform.claude.com/docs/id/about-claude/model-deprecations#overview). Claude Sonnet 4.5 telah dipensiunkan di platform yang sama. Untuk tanggal pensiun dan pengganti yang direkomendasikan, lihat [Riwayat penghentian](https://platform.claude.com/docs/id/about-claude/model-deprecations#deprecation-history) di halaman Penghentian model. [Platform yang dioperasikan mitra](https://platform.claude.com/docs/id/about-claude/model-deprecations#overview) menetapkan jadwal pensiun mereka sendiri.

Pengganti yang direkomendasikan untuk Claude Opus 4.5 dan Claude Sonnet 4.5 tidak menerima prefill.

Contoh berikut berjalan pada Claude Opus 4.5 dan menetapkan format jawaban pilihan ganda. Prefill, `The answer is (`, berakhir tepat sebelum huruf jawaban sehingga Claude menulis huruf tersebut terlebih dahulu. Karena jawabannya berupa satu huruf, contoh ini juga mengatur `max_tokens` ke `1`. Untuk jawaban yang lebih panjang, atur `max_tokens` yang lebih tinggi.

<CodeGroup exclude="shell:cURL, typescript, csharp, go, java, php, ruby">
  ```bash CLI
  ant messages create \
    --model claude-opus-4-5-20251101 \
    --max-tokens 1 \
    --message '{role: user, content: "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"}' \
    --message '{role: assistant, content: "The answer is ("}'
  ```

  ```python Python
  import anthropic

  message = anthropic.Anthropic().messages.create(
      model="claude-opus-4-5-20251101",
      max_tokens=1,
      messages=[
          {
              "role": "user",
              "content": "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae",
          },
          {"role": "assistant", "content": "The answer is ("},
      ],
  )
  print(message)
  ```
</CodeGroup>

```json Output
{
  "id": "msg_01Q8Faay6S7QPTvEUUQARt7h",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "C"
    }
  ],
  "model": "claude-opus-4-5-20251101",
  "stop_reason": "max_tokens",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 42,
    "output_tokens": 1
  }
}
```

Perhatikan dua field dalam respons ini:

* **`text`:** Nilainya adalah `C`. Nilai ini hanya berisi lanjutannya, bukan prefill.
* **`stop_reason`:** Nilainya adalah `max_tokens` karena contoh ini mengakhiri respons setelah satu token.

Untuk mendapatkan teks lengkap, `The answer is (C`, gabungkan prefill dan nilai `text` dalam kode Anda.

Pada model Claude 4.5 dan yang lebih awal, batasan berikut berlaku untuk prefill:

* **Whitespace:** Jika prefill diakhiri dengan whitespace, API mengembalikan error 400.
* **Output terstruktur:** Jika permintaan juga mengatur `output_config.format`, API mengembalikan error 400 (lihat bagian [Kompatibilitas fitur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs#feature-compatibility) di halaman Output terstruktur).
* **[Pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking):** Jika permintaan juga mengatur `thinking.type` ke `enabled`, prefill tidak menyebabkan error. API memperlakukan thinking sebagai nonaktif, sehingga respons tidak memiliki blok `thinking`.

`message` dalam setiap error 400 menjelaskan penyebabnya.

#### Alternatif untuk prefill

Sebagai pengganti prefill, akhiri `messages` dengan pesan `user`. Kemudian, pilih pendekatan berdasarkan apa yang Anda inginkan dari respons:

* **JSON yang mengikuti skema:** Gunakan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs), yang membuat respons mengikuti skema. Dengan `enum` dalam skema, output terstruktur juga membatasi nilai pada opsi-opsi tetap, kecuali [kapitalisasi pada Claude 5.5 dan model yang lebih awal](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/earlier-models#enum-value-casing).
* **Format output lainnya:** Jelaskan format tersebut dalam prompt sistem, yaitu [field `system`](https://platform.claude.com/docs/id/api/messages/create#create.system) pada permintaan.
* **Tanpa pembukaan:** Minta jawaban langsung dalam prompt sistem.
* **Lanjutan, lebih sedikit penolakan, atau peran yang konsisten:** Lihat bagian [Bermigrasi dari respons prefill](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices#migrating-away-from-prefilled-responses) di halaman Praktik terbaik prompting.

Tidak seperti prefill, instruksi dalam prompt sistem tidak menjamin bagaimana respons dimulai, jadi periksa teks respons dalam kode Anda.

Untuk memindahkan contoh pilihan ganda ini ke model yang tidak menerima prefill, ikuti langkah-langkah berikut:

1. Ubah model dan hapus pesan `assistant`.
2. Minta dalam prompt sistem agar hanya huruf jawabannya yang diberikan.
3. Atur `max_tokens` cukup tinggi untuk seluruh respons. Pada [model yang thinking-nya selalu aktif atau aktif secara default](https://platform.claude.com/docs/id/claude_api_primer#thinking), token thinking juga dihitung terhadap `max_tokens`.
4. Baca huruf tersebut dari blok `text` respons. Blok ini dapat muncul setelah blok `thinking`. Jangan gabungkan huruf tersebut dengan prefill.

Untuk langkah-langkah ini dalam bentuk permintaan di kode, lihat [Menggunakan Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages#alternatives-to-a-prefill).

### Vision

Claude dapat membaca teks maupun gambar dalam permintaan. Tipe sumber `base64` dan `url` keduanya didukung untuk gambar, bersama dengan tipe media `image/jpeg`, `image/png`, `image/gif`, dan `image/webp`.

<CodeGroup exclude="shell:cURL, typescript, csharp, go, java, php, ruby">
  ```bash CLI
  # Opsi 1: gambar yang dienkode base64 (prefiks @ otomatis mengenkode file biner sebagai base64)
  curl -sSo vision-example.jpg \
    https://platform.claude.com/docs/images/vision-example.jpg

  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 1024
  messages:
    - role: user
      content:
        - type: image
          source:
            type: base64
            media_type: image/jpeg
            data: "@./vision-example.jpg"
        - type: text
          text: What is in the above image?
  YAML

  # Opsi 2: gambar yang dirujuk melalui URL
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 1024
  messages:
    - role: user
      content:
        - type: image
          source:
            type: url
            url: https://platform.claude.com/docs/images/vision-example.jpg
        - type: text
          text: What is in the above image?
  YAML
  ```

  ```python Python
  import anthropic
  import base64
  import httpx2

  # Opsi 1: Gambar yang dienkode Base64
  image_url = "https://platform.claude.com/docs/images/vision-example.jpg"
  image_media_type = "image/jpeg"
  image_data = base64.standard_b64encode(httpx2.get(image_url).content).decode("utf-8")

  message = anthropic.Anthropic().messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[
          {
              "role": "user",
              "content": [
                  {
                      "type": "image",
                      "source": {
                          "type": "base64",
                          "media_type": image_media_type,
                          "data": image_data,
                      },
                  },
                  {"type": "text", "text": "What is in the above image?"},
              ],
          }
      ],
  )
  print(next(block.text for block in message.content if block.type == "text"))

  # Opsi 2: Gambar yang dirujuk melalui URL
  message_from_url = anthropic.Anthropic().messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[
          {
              "role": "user",
              "content": [
                  {
                      "type": "image",
                      "source": {
                          "type": "url",
                          "url": "https://platform.claude.com/docs/images/vision-example.jpg",
                      },
                  },
                  {"type": "text", "text": "What is in the above image?"},
              ],
          }
      ],
  )
  print(next(block.text for block in message_from_url.content if block.type == "text"))
  ```
</CodeGroup>

## Pemikiran

Thinking dapat membantu Claude dengan tugas yang sangat sulit. Dengan [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking) (`thinking: {"type": "adaptive"}`), Claude menentukan kapan dan seberapa banyak berpikir.

Dalam mode ini, Anda mengarahkan kedalaman thinking dengan [parameter `effort`](https://platform.claude.com/docs/id/build-with-claude/effort), bukan anggaran token. Atur parameter ini di `output_config`, misalnya, `output_config: {"effort": "medium"}`. Dari thinking paling sedikit hingga paling banyak, tingkatannya adalah `low`, `medium`, `high`, `xhigh`, dan `max`. Halaman Effort mencantumkan [model yang mendukung `max` dan `xhigh`](https://platform.claude.com/docs/id/build-with-claude/effort#models-that-support-max-and-xhigh).

Bergantung pada modelnya, thinking selalu aktif, aktif secara default, atau nonaktif secara default.

**Selalu aktif:** Model-model berikut menggunakan pemikiran adaptif, dan Anda tidak dapat menonaktifkannya:

* Claude Fable 5.2 (`claude-fable-5-2`)
* Claude Mythos 5.2 (`claude-mythos-5-2`)
* Claude Opus 5.6 (`claude-opus-5-6`)
* Claude Opus 5.5 (`claude-opus-5-5`)
* Claude Sonnet 5.6 (`claude-sonnet-5-6`)
* Claude Fable 5.1 (`claude-fable-5-1`)
* Claude Mythos 5.1 (`claude-mythos-5-1`)
* Claude Fable 5 (`claude-fable-5`)
* Claude Mythos 5 (`claude-mythos-5`)

**Aktif secara default:** Model-model berikut menggunakan pemikiran adaptif ketika Anda menghilangkan parameter `thinking`:

* Claude Sonnet 5.5 (`claude-sonnet-5-5`): Untuk menonaktifkan thinking di awal, yang muncul sebelum respons, kirim `thinking: {"type": "between_tools"}` pada effort `high` atau lebih rendah. Tipe `between_tools` tidak menerima field lain. Tipe `disabled` mengembalikan error 400.
* Claude Haiku 5.5 (`claude-haiku-5-5`) dan Claude Opus 5 (`claude-opus-5`): Untuk menonaktifkan thinking, kirim `thinking: {"type": "disabled"}` pada effort `high` atau lebih rendah.
* Claude Sonnet 5 (`claude-sonnet-5`): Untuk menonaktifkan thinking, kirim `thinking: {"type": "disabled"}`.

**Nonaktif secara default:** Model-model berikut hanya berpikir ketika Anda mengatur `thinking`:

* Claude Opus 4.8 (`claude-opus-4-8`) dan Claude Opus 4.7 (`claude-opus-4-7`): hanya pemikiran adaptif
* Claude Opus 4.6 (`claude-opus-4-6`) dan Claude Sonnet 4.6 (`claude-sonnet-4-6`): pemikiran adaptif atau [pemikiran diperpanjang manual](https://platform.claude.com/docs/id/claude_api_primer#how-thinking-works) lama
* Claude Opus 4.5 (`claude-opus-4-5-20251101`, [dihentikan (deprecated) di platform yang dioperasikan Anthropic](https://platform.claude.com/docs/id/about-claude/model-deprecations#overview)): hanya pemikiran diperpanjang manual
* Claude Sonnet 4.5 (sudah dipensiunkan, kecuali di [Amazon Bedrock (`bedrock-runtime`)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#api-model-ids)): hanya pemikiran diperpanjang manual
* Claude Haiku 4.5 (`claude-haiku-4-5-20251001`): hanya pemikiran diperpanjang manual

Untuk apa yang dilakukan setiap model, termasuk Claude Mythos Preview, dengan setiap nilai `thinking`, lihat [Tipe thinking berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#thinking-types-by-model) di Konfigurasi pemikiran.

<Note>
  Pada model Claude 4.7 dan yang lebih baru, pemikiran diperpanjang manual (`type: enabled` dengan nilai `budget_tokens`) tidak didukung dan mengembalikan error 400. Gunakan [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking) (`type: adaptive`) sebagai gantinya.
</Note>

### Cara kerja thinking

Ketika thinking aktif, respons API dapat menyertakan blok konten `thinking` sebelum blok konten `text`-nya. Dengan pemikiran adaptif, Claude dapat melewati thinking untuk permintaan yang tidak memerlukannya, dan respons kemudian tidak memiliki blok `thinking`. Jadi, pilih blok berdasarkan `type`, bukan berdasarkan posisi.

Field `display` dari parameter `thinking` menentukan apa yang dikembalikan setiap blok `thinking`. Anda dapat mengaturnya dengan `type: "adaptive"` atau `type: "enabled"`:

* `"summarized"`: field `thinking` pada blok berisi ringkasan thinking. Ini adalah default pada model Claude 4.6 dan yang lebih awal.
* `"omitted"`: field `thinking` pada blok kosong. Ini adalah default pada model Claude 4.7 dan yang lebih baru serta Claude Mythos Preview. Meskipun field tersebut kosong, tetap kembalikan blok tersebut.

Contoh berikut mengatur `display: "summarized"`.

<CodeGroup exclude="shell:cURL, typescript, csharp, go, java, php, ruby">
  ```bash CLI
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 16000
  thinking:
    type: adaptive
    display: summarized
  messages:
    - role: user
      content: Plan a no-downtime move of a 2 TB orders table.
  YAML
  ```

  ```python Python
  import anthropic

  client = anthropic.Anthropic()

  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive", "display": "summarized"},
      messages=[
          {
              "role": "user",
              "content": "Plan a no-downtime move of a 2 TB orders table.",
          }
      ],
  )

  # Respons berisi blok thinking yang diringkas dan blok teks
  for block in response.content:
      match block.type:
          case "thinking":
              print(f"\nThinking summary: {block.thinking}")
          case "text":
              print(f"\nResponse: {block.text}")
  ```
</CodeGroup>

“Manual extended thinking” (pemikiran diperpanjang manual) (`thinking: {"type": "enabled", "budget_tokens": N}`) adalah mekanisme lama. `budget_tokens` menetapkan target jumlah token yang digunakan Claude untuk thinking, bukan batas yang ketat:

* Anggaran berlaku untuk thinking penuh, bukan untuk ringkasan yang dikembalikan respons.
* `budget_tokens` harus lebih kecil dari `max_tokens`, yang menyisakan ruang untuk respons, kecuali Anda menggunakan [pemikiran berselang](https://platform.claude.com/docs/id/claude_api_primer#interleaved-thinking).

## Thinking dengan penggunaan alat

Anda dapat menggunakan thinking bersama penggunaan alat, yang memungkinkan Claude untuk bernalar dalam pemilihan alat dan pemrosesan hasil.

Batasan penting:

1. **Batasan pilihan alat:** Dengan pemikiran diperpanjang manual (`thinking: {"type": "enabled"}`), hanya `tool_choice: {"type": "auto"}` (default) atau `tool_choice: {"type": "none"}` yang didukung. Pemikiran adaptif menerima penggunaan alat yang dipaksakan, kecuali pada model yang tercantum di bawah [Memaksa penggunaan alat](https://platform.claude.com/docs/id/claude_api_primer#forcing-tool-use). Jika diterima, pemanggilan alat yang dipaksakan akan melewati thinking: respons dimulai dengan pemanggilan alat dan tidak memiliki blok `thinking`.
2. **Mempertahankan blok thinking:** Selama penggunaan alat, Anda harus meneruskan blok `thinking` kembali ke API untuk pesan asisten terakhir.

### Mempertahankan blok thinking

Untuk mempertahankan blok `thinking` apa pun, kirim kembali seluruh array `content` dari respons bersama hasil alat:

<CodeGroup exclude="shell:cURL, shell:CLI, typescript, csharp, go, java, php, ruby">
  ```python Python
  import anthropic

  client = anthropic.Anthropic()

  weather_tool = {
      "name": "get_weather",
      "description": "Get the current weather for a location.",
      "input_schema": {
          "type": "object",
          "properties": {"location": {"type": "string", "description": "The city name."}},
          "required": ["location"],
      },
  }

  weather_data = {"temperature": 72}

  # Permintaan pertama: Claude memanggil alat, dan mungkin berpikir terlebih dahulu
  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive", "display": "summarized"},
      tools=[weather_tool],
      messages=[{"role": "user", "content": "What's the weather in Paris?"}],
  )

  tool_results = [
      {
          "type": "tool_result",
          "tool_use_id": block.id,
          "content": f"Current temperature: {weather_data['temperature']}°F",
      }
      for block in response.content
      if block.type == "tool_use"
  ]

  # Permintaan kedua: kirim kembali respons beserta hasil alat
  continuation = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive", "display": "summarized"},
      tools=[weather_tool],
      messages=[
          {"role": "user", "content": "What's the weather in Paris?"},
          # Kirim kembali konten tanpa diubah, termasuk blok thinking apa pun
          {"role": "assistant", "content": response.content},
          {"role": "user", "content": tool_results},
      ],
  )

  for block in continuation.content:
      if block.type == "text":
          print(block.text)
  ```
</CodeGroup>

### Pemikiran berselang

“Interleaved thinking” (pemikiran berselang) memungkinkan Claude untuk berpikir di antara pemanggilan alat dan bernalar tentang setiap hasil alat sebelum langkah berikutnya.

Dengan [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking), pemikiran berselang berlangsung secara otomatis. Pada Claude Opus 4.6, hanya pemikiran adaptif yang berselang.

Dengan pemikiran diperpanjang manual, tambahkan [header beta](https://platform.claude.com/docs/id/api/beta-headers) `interleaved-thinking-2025-05-14` ke permintaan Anda. Ini berfungsi pada Claude Sonnet 4.6, Claude Opus 4.5, Claude Sonnet 4.5, dan Claude Haiku 4.5. Pada Claude Sonnet 4.6, header tersebut sudah deprecated. Contoh berikut mengirimkan header tersebut:

<CodeGroup exclude="shell:cURL, typescript, csharp, go, java, php, ruby">
  ```bash CLI
  ant beta:messages create --beta interleaved-thinking-2025-05-14 <<'YAML'
  model: claude-sonnet-4-6
  max_tokens: 16000
  thinking:
    type: enabled
    budget_tokens: 10000
  tools:
    - name: calculator
      description: Perform arithmetic calculations.
      input_schema:
        type: object
        properties:
          expression:
            type: string
            description: The math expression to evaluate.
        required:
          - expression
    - name: database_query
      description: Query the product database.
      input_schema:
        type: object
        properties:
          query:
            type: string
            description: The database query.
        required:
          - query
  messages:
    - role: user
      content: "What's the total revenue if we sold 150 units of product A at $50 each?"
  YAML
  ```

  ```python Python
  import anthropic

  client = anthropic.Anthropic()

  calculator_tool = {
      "name": "calculator",
      "description": "Perform arithmetic calculations.",
      "input_schema": {
          "type": "object",
          "properties": {
              "expression": {
                  "type": "string",
                  "description": "The math expression to evaluate.",
              }
          },
          "required": ["expression"],
      },
  }

  database_tool = {
      "name": "database_query",
      "description": "Query the product database.",
      "input_schema": {
          "type": "object",
          "properties": {
              "query": {"type": "string", "description": "The database query."}
          },
          "required": ["query"],
      },
  }

  response = client.beta.messages.create(
      model="claude-sonnet-4-6",
      max_tokens=16000,
      thinking={"type": "enabled", "budget_tokens": 10000},
      tools=[calculator_tool, database_tool],
      messages=[
          {
              "role": "user",
              "content": "What's the total revenue if we sold 150 units of product A at $50 each?",
          }
      ],
      betas=["interleaved-thinking-2025-05-14"],
  )

  for block in response.content:
      match block.type:
          case "thinking":
              print(f"Thinking: {block.thinking}")
          case "tool_use":
              print(f"Tool call: {block.name}({block.input})")
          case "text":
              print(f"Response: {block.text}")
  ```
</CodeGroup>

Dengan pemikiran berselang, `budget_tokens` dapat melebihi `max_tokens`, karena anggaran tersebut mencakup semua blok thinking dalam satu giliran asisten (seluruh loop penggunaan alat).

## Penggunaan alat

### Menentukan alat klien

Alat klien ditentukan dalam parameter tingkat atas `tools` dari permintaan API. Setiap definisi alat mencakup:

| Parameter | Deskripsi |
| ----- | ----- |
| `name` | Nama alat. Harus cocok dengan regex `^[a-zA-Z0-9_-]{1,128}$`. |
| `description` | Deskripsi teks biasa yang terperinci tentang apa yang dilakukan alat, kapan harus digunakan, dan bagaimana perilakunya. |
| `input_schema` | Objek [JSON Schema](https://json-schema.org/) yang mendefinisikan parameter yang diharapkan untuk alat. |

```json
{
  "name": "get_weather",
  "description": "Get the current weather in a given location",
  "input_schema": {
    "type": "object",
    "properties": {
      "location": {
        "type": "string",
        "description": "The city and state, e.g. San Francisco, CA"
      },
      "unit": {
        "type": "string",
        "enum": ["celsius", "fahrenheit"],
        "description": "The unit of temperature, either 'celsius' or 'fahrenheit'"
      }
    },
    "required": ["location"]
  }
}
```

### Praktik terbaik untuk definisi alat

**Berikan deskripsi yang sangat terperinci.** Ini merupakan faktor terpenting dalam kinerja alat. Deskripsi Anda harus menjelaskan setiap detail tentang alat, termasuk:

* Apa yang dilakukan alat
* Kapan alat harus digunakan (dan kapan tidak)
* Apa arti setiap parameter dan bagaimana pengaruhnya terhadap perilaku alat
* Peringatan atau batasan penting apa pun

Contoh deskripsi alat yang baik:

```json
{
  "name": "get_stock_price",
  "description": "Retrieves the current stock price for a given ticker symbol. The ticker symbol must be a valid symbol for a publicly traded company on a major US stock exchange like NYSE or NASDAQ. The tool will return the latest trade price in USD. It should be used when the user asks about the current or most recent price of a specific stock. It will not provide any other information about the stock or company.",
  "input_schema": {
    "type": "object",
    "properties": {
      "ticker": {
        "type": "string",
        "description": "The stock ticker symbol, e.g. AAPL for Apple Inc."
      }
    },
    "required": ["ticker"]
  }
}
```

**Pertimbangkan untuk menggunakan `input_examples` untuk alat yang kompleks.** Untuk alat dengan objek bersarang, parameter opsional, atau input yang sensitif terhadap format, tambahkan field `input_examples` ke definisi alat. Field ini menerima array objek input contoh, yang masing-masing valid terhadap `input_schema` alat tersebut. Lihat bagian [Menyediakan contoh penggunaan alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools#providing-tool-use-examples) di halaman Mendefinisikan alat.

## Mengontrol output Claude

### Memaksa penggunaan alat

Parameter `tool_choice` mengontrol apakah Claude memanggil alat. Parameter ini memiliki empat tipe:

* `auto` (default) memungkinkan Claude menentukan apakah akan memanggil alat.
* `any` memaksa pemanggilan salah satu alat yang disediakan.
* `tool` memaksa pemanggilan alat yang Anda sebutkan namanya.
* `none` mencegah pemanggilan alat.

Model-model berikut tidak menerima pemanggilan yang dipaksakan, sehingga `any` dan `tool` mengembalikan error 400:

* Claude Fable 5.2 dan Claude Fable 5.1
* Claude Mythos 5.2 dan Claude Mythos 5.1
* Claude Opus 5.6 dan Claude Opus 5.5
* Claude Sonnet 5.6 dan Claude Sonnet 5.5

Pada model-model ini, biarkan `tool_choice` pada `auto` dan sebutkan dalam prompt kapan harus menggunakan alat tersebut. Claude mungkin tetap menjawab tanpa memanggilnya, jadi periksa apakah respons memiliki blok `tool_use`. Untuk membuat setiap pemanggilan yang selesai sesuai dengan `input_schema` alat tersebut, aktifkan [penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use) dengan `"strict": true` dalam definisi alat.

Pada model yang menerima pemanggilan yang dipaksakan, seperti Claude Haiku 5.5, nilai berikut memaksa pemanggilan `get_weather`:

```json
{
  "tool_choice": { "type": "tool", "name": "get_weather" }
}
```

Dengan pemikiran diperpanjang manual, Anda tidak dapat memaksakan pemanggilan pada model apa pun (lihat [Thinking dengan penggunaan alat](https://platform.claude.com/docs/id/claude_api_primer#thinking-with-tool-use)). Gunakan `auto`, dan sebutkan dalam prompt kapan harus menggunakan alat tersebut.

### Output JSON

Untuk mendapatkan respons yang mengikuti skema JSON, gunakan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs). Kirim skema di `output_config.format`:

```json
{
  "output_config": {
    "format": {
      "type": "json_schema",
      "schema": {
        "type": "object",
        "properties": { "city": { "type": "string" } },
        "required": ["city"],
        "additionalProperties": false
      }
    }
  }
}
```

Ketika `stop_reason` adalah `end_turn`, baca JSON dari blok `text` terakhir pada respons. Dengan alasan berhenti lainnya, [JSON dapat hilang atau tidak lengkap](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting).

### Penggunaan alat paralel

Secara default, Claude dapat memanggil beberapa alat dalam satu respons, yang kemudian memiliki beberapa blok `tool_use`. Untuk menonaktifkan penggunaan alat paralel, atur `disable_parallel_tool_use: true` di dalam `tool_choice`. Dengan tipe `auto`, Claude kemudian memanggil paling banyak satu alat dalam setiap respons:

```json
{
  "tool_choice": { "type": "auto", "disable_parallel_tool_use": true }
}
```

## Menangani blok konten penggunaan alat dan hasil alat

### Menangani hasil dari alat klien

Respons memiliki `stop_reason` berupa `tool_use` dan satu atau lebih blok konten `tool_use` yang mencakup:

* `id`: Pengidentifikasi unik untuk blok penggunaan alat tertentu ini
* `name`: Nama alat yang digunakan
* `input`: Objek yang berisi input yang diteruskan ke alat

```json
{
  "role": "assistant",
  "content": [
    {
      "type": "tool_use",
      "id": "toolu_01A09q90qw90lq917835lq9",
      "name": "get_weather",
      "input": { "location": "San Francisco, CA" }
    }
  ]
}
```

Ketika Anda menerima respons penggunaan alat, Anda harus:

1. Mengekstrak `name`, `id`, dan `input` dari blok `tool_use`.

2. Menjalankan alat sebenarnya di basis kode Anda yang sesuai dengan nama alat tersebut.

3. Melanjutkan percakapan dalam permintaan baru. Tambahkan dua pesan ke `messages`:

   1. Pesan `assistant` dengan `content` dari respons, tanpa diubah.
   2. Pesan `user` dengan `tool_result` untuk setiap blok `tool_use`.

Pesan `user` terlihat seperti ini:

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
      "content": "15 degrees"
    }
  ]
}
```

### Menangani alasan berhenti `max_tokens`

Jika respons Claude terpotong karena mencapai batas `max_tokens` selama penggunaan alat, coba lagi permintaan dengan nilai `max_tokens` yang lebih tinggi.

### Menangani alasan berhenti `pause_turn`

Saat menggunakan alat server seperti pencarian web, API dapat mengembalikan alasan berhenti `pause_turn`. Lanjutkan percakapan dengan meneruskan respons yang dijeda kembali apa adanya dalam permintaan berikutnya.

## Pemecahan masalah error

### Error eksekusi alat

Jika alat itu sendiri melempar error selama eksekusi, kembalikan pesan error dengan `"is_error": true`:

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
      "content": "ConnectionError: the weather service API is not available (HTTP 500)",
      "is_error": true
    }
  ]
}
```

### Pemanggilan alat tidak valid

Jika kode Anda mendapati bahwa pemanggilan alat tidak valid (misalnya, parameter wajib tidak ada), kembalikan `tool_result` yang menyatakan error tersebut, dengan `"is_error": true`. Claude kemudian dapat mencoba pemanggilan lagi dengan perbaikan.

Pemanggilan yang tidak valid biasanya berarti Claude tidak memiliki cukup informasi untuk menggunakan alat tersebut. Selama pengembangan, berikan nilai `description` yang lebih terperinci pada definisi alat Anda. Untuk membuat setiap pemanggilan yang selesai sesuai dengan `input_schema` alat tersebut, aktifkan [penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use) dengan `"strict": true` dalam definisi alat.

## Streaming pesan

Saat membuat Message, Anda dapat mengatur `"stream": true` untuk melakukan streaming respons secara bertahap menggunakan “server-sent events” (peristiwa yang dikirim server), atau SSE.

### Streaming dengan SDK

<CodeGroup exclude="shell:cURL, typescript, csharp, go, java, php, ruby">
  ```bash CLI
  ant messages create --stream \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello"}'
  ```

  ```python Python
  import anthropic

  client = anthropic.Anthropic()

  with client.messages.stream(
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello"}],
      model="claude-opus-5-6",
  ) as stream:
      for text in stream.text_stream:
          print(text, end="", flush=True)
  ```
</CodeGroup>

### Tipe event

Setiap server-sent event menyertakan tipe event bernama dan data JSON terkait. Setiap stream menggunakan alur event berikut:

1. `message_start`: berisi objek `Message` dengan `content` kosong.
2. Serangkaian blok konten, masing-masing dengan `content_block_start`, satu atau lebih event `content_block_delta`, dan `content_block_stop`.
3. Satu atau lebih event `message_delta`, yang menunjukkan perubahan tingkat atas pada objek `Message` akhir.
4. Event `message_stop` terakhir.

**Peringatan:** Jumlah token yang ditampilkan di field `usage` dari event `message_delta` bersifat *kumulatif*.

### Tipe delta blok konten

#### Delta teks

```json
{
  "type": "content_block_delta",
  "index": 0,
  "delta": { "type": "text_delta", "text": "Hello frien" }
}
```

#### Delta JSON input

Untuk blok konten `tool_use`, delta berupa *string JSON parsial*:

```json
{"type": "content_block_delta","index": 1,"delta": {"type": "input_json_delta","partial_json": "{\"location\": \"San Fra"}}
```

#### Delta pemikiran

Dengan `display: "summarized"`, event `thinking_delta` membawa ringkasan thinking, seperti pada contoh berikut. Dengan `display: "omitted"`, setiap blok `thinking` men-stream satu atau lebih event ini, semuanya dengan string `thinking` yang kosong.

```json
{
  "type": "content_block_delta",
  "index": 0,
  "delta": {
    "type": "thinking_delta",
    "thinking": "Let me solve this step by step..."
  }
}
```

Dengan nilai `display` mana pun, delta terakhir blok adalah `signature_delta`. Simpan `signature`-nya bersama blok tersebut.

Pada Claude Opus 5.6 dan Claude Sonnet 5.6, [ringkasan tidak di-stream](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream) saat Claude berpikir. Ringkasan sebuah blok, jika ada, tiba setelah thinking-nya berakhir. Hingga saat itu, hitung event `thinking_delta` yang kosong sebagai progres agar klien Anda tidak mengalami timeout.

### Contoh stream event

Event berikut men-stream respons teks singkat:

```sse
event: message_start
data: {"type": "message_start", "message": {"id": "msg_1nZdL29xx5MUA1yADyHTEsnR8uuvGzszyY", "type": "message", "role": "assistant", "content": [], "model": "claude-opus-5-6", "stop_reason": null, "stop_sequence": null, "usage": {"input_tokens": 25, "output_tokens": 1}}}

event: content_block_start
data: {"type": "content_block_start", "index": 0, "content_block": {"type": "text", "text": ""}}

event: content_block_delta
data: {"type": "content_block_delta", "index": 0, "delta": {"type": "text_delta", "text": "Hello"}}

event: content_block_delta
data: {"type": "content_block_delta", "index": 0, "delta": {"type": "text_delta", "text": "!"}}

event: content_block_stop
data: {"type": "content_block_stop", "index": 0}

event: message_delta
data: {"type": "message_delta", "delta": {"stop_reason": "end_turn", "stop_sequence":null}, "usage": {"output_tokens": 15}}

event: message_stop
data: {"type": "message_stop"}
```
