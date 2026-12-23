---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 518c09668f2870b9185ad3fa4364deddc9718bfe8d08cdadaab886f9b04352d7
---

---
title: Fallback sisi server
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback
description: Minta API mencoba ulang permintaan yang ditolak pada model lain dan mengembalikan satu respons.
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

> **Fallback sisi server sedang dalam tahap beta:** Kirim beta `server-side-fallback-2026-07-01` dengan setiap permintaan.

Biarkan Claude Code menambahkan ini ke proyek Anda

```text
/claude-api tambahkan fallback sisi server ke proyek ini, seperti yang dijelaskan https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback
```

“Server-side fallback” (fallback sisi server) mencoba ulang permintaan yang ditolak pada model lain, di dalam panggilan API yang sama. Pengguna Anda mendapatkan jawaban dalam satu kali bolak-balik, dan kode Anda tidak perlu menulis logika percobaan ulang. Respons menyebutkan model yang menjawab.

## Kapan menggunakan fallback sisi server

Gunakan fallback sisi server ketika Anda:

* Menginginkan jawaban dari satu permintaan, bahkan ketika model pertama menolak
* Tidak ingin terus memperbarui daftar model fallback
* Telah menguji model tertentu dan ingin model tersebut mengambil alih
* Memanggil API melalui HTTP atau dari bahasa yang tidak memiliki SDK

Gunakan [fallback sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback) ketika Anda ingin SDK yang mencoba ulang atau ketika [Ketersediaan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback#feature-availability) tidak mencantumkan model atau platform Anda. Ketika pilihan model bergantung pada logika aplikasi Anda, ikuti [Mencoba ulang permintaan yang ditolak pada model lain](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model).

Fallback sisi server hanya tersedia di Messages API. Dengan Managed Agents, tangani giliran yang ditolak seperti yang dijelaskan dalam [Penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#managed-agents).

## Apa yang dilakukan fallback sisi server

Ketika “safety classifier” (pengklasifikasi keamanan) menolak permintaan, API menjalankannya lagi pada model fallback. Batas laju, kelebihan beban, atau kesalahan server pada model pertama dikembalikan seperti biasa, tanpa fallback.

![Diagram urutan: model yang diminta menolak, dan API mengirimkan permintaan yang sama ke model fallback](https://platform.claude.com/docs/id/images/server-side-fallback-sequence.svg)

Tiga peserta berdampingan: aplikasi Anda, model yang diminta, dan model fallback, dengan waktu berjalan ke bawah. Aplikasi Anda mengirimkan permintaan dengan field fallbacks ke model yang diminta. Model yang diminta menolak. API mengirimkan permintaan yang sama ke model fallback. Model fallback mengembalikan jawaban ke aplikasi Anda, dengan entri fallback\_message. Atau, jika model fallback juga menolak, aplikasi Anda mendapatkan penolakan terakhir.

Selama sekitar 1 jam, permintaan berikutnya dalam percakapan tersebut dapat langsung diarahkan ke model fallback. [Sticky routing](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses#sticky-routing) ini melewati percobaan yang kemungkinan besar akan ditolak.

Lihat [Ketersediaan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback#feature-availability) untuk model yang didukung.

## Penggunaan dasar

Atur `fallbacks` ke `"default"` untuk mencoba ulang pada model yang direkomendasikan Anthropic untuk kategori penolakan tersebut. Kategori tanpa model yang direkomendasikan tetap ditolak.

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: server-side-fallback-2026-07-01" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "fallbacks": "default",
      "messages": [
        {"role": "user", "content": "How do I prevent buffer overflows in C?"}
      ]
    }'
  ```

  ```bash CLI
  ant beta:messages create \
    --beta server-side-fallback-2026-07-01 \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --fallbacks default \
    --message '{role: user, content: "How do I prevent buffer overflows in C?"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  response = client.beta.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      fallbacks="default",
      messages=[
          {
              "role": "user",
              "content": "How do I prevent buffer overflows in C?",
          }
      ],
      betas=["server-side-fallback-2026-07-01"],
  )
  print(response.model)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.beta.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    fallbacks: "default",
    messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }],
    betas: ["server-side-fallback-2026-07-01"]
  });
  console.log(response.model);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var response = await client.Beta.Messages.Create(
      new()
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 1024,
          Fallbacks = new Default(),
          Messages =
          [
              new BetaUserMessageParam
              {
                  Content = "How do I prevent buffer overflows in C?",
              },
          ],
          Betas = [AnthropicBeta.ServerSideFallback2026_07_01],
      }
  );
  Console.WriteLine(response.Model.Raw());
  ```

  ```go Go
  client := anthropic.NewClient()
  ctx := context.Background()

  params := anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Fallbacks: anthropic.BetaFallbacksParamOfDefault(),
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(
  			anthropic.NewBetaTextBlock(
  				"How do I prevent buffer overflows in C?",
  			),
  		),
  	},
  	Betas: []anthropic.AnthropicBeta{
  		anthropic.AnthropicBetaServerSideFallback2026_07_01,
  	},
  }
  response, err := client.Beta.Messages.New(ctx, params)
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response.Model)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  BetaMessage response = client.beta().messages().create(
      MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024)
          .fallbacksDefault()
          .addUserMessage("How do I prevent buffer overflows in C?")
          .addBeta(AnthropicBeta.SERVER_SIDE_FALLBACK_2026_07_01)
          .build());
  IO.println(response.model().asString());
  ```

  ```php PHP
  $client = new Client();

  $response = $client->beta->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 1024,
      fallbacks: 'default',
      messages: [
          [
              'role' => 'user',
              'content' => 'How do I prevent buffer overflows in C?',
          ],
      ],
      betas: [AnthropicBeta::SERVER_SIDE_FALLBACK_2026_07_01],
  );
  echo $response->model, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    fallbacks: :default,
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ],
    betas: [Anthropic::AnthropicBeta::SERVER_SIDE_FALLBACK_2026_07_01]
  )
  puts response.model
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = BetaMessageParam::user("How do I prevent buffer overflows in C?");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      .messages([question])
      .fallbacks(BetaFallbacksParam::Default)
      .add_beta(AnthropicBeta::ServerSideFallback2026_07_01)
      .build();
  let response = client.beta().messages().create(params).await?;
  println!("{}", response.model);
  ```
</CodeGroup>

## Tentukan model fallback Anda sendiri

Cantumkan hingga tiga model, dan API menjalankannya secara berurutan hingga salah satunya menjawab. Masing-masing harus merupakan salah satu [model fallback yang diizinkan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models) untuk model yang diminta. Sebuah entri juga dapat mengubah [pengaturan untuk setiap percobaan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/requests#settings-for-each-attempt), seperti `max_tokens`.

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: server-side-fallback-2026-07-01" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-5",
      "max_tokens": 1024,
      "fallbacks": [
        {"model": "claude-opus-5"},
        {"model": "claude-opus-4-8"}
      ],
      "messages": [
        {"role": "user", "content": "How do I prevent buffer overflows in C?"}
      ]
    }'
  ```

  ```bash CLI
  ant beta:messages create \
    --beta server-side-fallback-2026-07-01 \
    --model claude-opus-5-5 \
    --max-tokens 1024 \
    --fallbacks '[{"model": "claude-opus-5"}, {"model": "claude-opus-4-8"}]' \
    --message '{role: user, content: "How do I prevent buffer overflows in C?"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  response = client.beta.messages.create(
      model="claude-opus-5-5",
      max_tokens=1024,
      fallbacks=[
          {"model": "claude-opus-5"},
          {"model": "claude-opus-4-8"},
      ],
      messages=[
          {
              "role": "user",
              "content": "How do I prevent buffer overflows in C?",
          }
      ],
      betas=["server-side-fallback-2026-07-01"],
  )
  print(response.model)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.beta.messages.create({
    model: "claude-opus-5-5",
    max_tokens: 1024,
    fallbacks: [{ model: "claude-opus-5" }, { model: "claude-opus-4-8" }],
    messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }],
    betas: ["server-side-fallback-2026-07-01"]
  });
  console.log(response.model);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var response = await client.Beta.Messages.Create(
      new()
      {
          Model = Model.ClaudeOpus5_5,
          MaxTokens = 1024,
          Fallbacks = new([new(Model.ClaudeOpus5), new(Model.ClaudeOpus4_8)]),
          Messages =
          [
              new BetaUserMessageParam
              {
                  Content = "How do I prevent buffer overflows in C?",
              },
          ],
          Betas = [AnthropicBeta.ServerSideFallback2026_07_01],
      }
  );
  Console.WriteLine(response.Model.Raw());
  ```

  ```go Go
  client := anthropic.NewClient()
  ctx := context.Background()

  params := anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_5,
  	MaxTokens: 1024,
  	Fallbacks: anthropic.BetaFallbacksParamUnion{
  		OfBetaFallbackArray: []anthropic.BetaFallbackParam{
  			{Model: anthropic.ModelClaudeOpus5},
  			{Model: anthropic.ModelClaudeOpus4_8},
  		},
  	},
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(
  			anthropic.NewBetaTextBlock(
  				"How do I prevent buffer overflows in C?",
  			),
  		),
  	},
  	Betas: []anthropic.AnthropicBeta{
  		anthropic.AnthropicBetaServerSideFallback2026_07_01,
  	},
  }
  response, err := client.Beta.Messages.New(ctx, params)
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response.Model)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  BetaMessage response = client.beta().messages().create(
      MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(1024)
          .fallbacksOfFallbackParams(List.of(
              BetaFallbackParam.builder().model(Model.CLAUDE_OPUS_5).build(),
              BetaFallbackParam.builder()
                  .model(Model.CLAUDE_OPUS_4_8)
                  .build()))
          .addUserMessage("How do I prevent buffer overflows in C?")
          .addBeta(AnthropicBeta.SERVER_SIDE_FALLBACK_2026_07_01)
          .build());
  IO.println(response.model().asString());
  ```

  ```php PHP
  $client = new Client();

  $response = $client->beta->messages->create(
      model: Model::CLAUDE_OPUS_5_5,
      maxTokens: 1024,
      fallbacks: [
          ['model' => Model::CLAUDE_OPUS_5],
          ['model' => Model::CLAUDE_OPUS_4_8],
      ],
      messages: [
          [
              'role' => 'user',
              'content' => 'How do I prevent buffer overflows in C?',
          ],
      ],
      betas: [AnthropicBeta::SERVER_SIDE_FALLBACK_2026_07_01],
  );
  echo $response->model, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 1024,
    fallbacks: [
      {model: Anthropic::Model::CLAUDE_OPUS_5},
      {model: Anthropic::Model::CLAUDE_OPUS_4_8}
    ],
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ],
    betas: [Anthropic::AnthropicBeta::SERVER_SIDE_FALLBACK_2026_07_01]
  )
  puts response.model
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = BetaMessageParam::user("How do I prevent buffer overflows in C?");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_5)
      .max_tokens(1024)
      .messages([question])
      .fallbacks([
          BetaFallbackParam::new(Model::ClaudeOpus5),
          BetaFallbackParam::new(Model::ClaudeOpus4_8),
      ])
      .add_beta(AnthropicBeta::ServerSideFallback2026_07_01)
      .build();
  let response = client.beta().messages().create(params).await?;
  println!("{}", response.model);
  ```
</CodeGroup>

Pada Claude Opus 5.6 dan Claude Sonnet 5.6, fallback sisi server tidak pernah mencoba ulang penolakan `general_harms` atau `reasoning_extraction`, bahkan ketika Anda menentukan model fallback. Untuk `reasoning_extraction`, [ubah prompt](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction) sebagai gantinya.

## Periksa model mana yang menjawab

Cari entri `fallback_message` di `usage.iterations`, yang berarti model fallback telah dijalankan. Model tersebut menjawab ketika `stop_reason` bukan `refusal`. Blok `fallback` menandai titik di mana satu model menyerahkan ke model berikutnya. Dalam respons ini, `FALLBACK_MODEL_ID` mewakili ID model tersebut.

```json Response wrap
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "model": "FALLBACK_MODEL_ID",
  "content": [
    {
      "type": "fallback",
      "from": { "model": "claude-opus-5-5" },
      "to": { "model": "FALLBACK_MODEL_ID" },
      "trigger": { "type": "refusal", "category": "cyber" }
    },
    {
      "type": "text",
      "text": "Start with bounds checks on every copy into a buffer."
    }
  ],
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "stop_details": null,
  "usage": {
    "input_tokens": 412,
    "output_tokens": 264,
    "iterations": [
      {
        "type": "message",
        "model": "claude-opus-5-5",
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

Untuk stream, ikuti [Streaming respons dengan fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/streaming-a-response-with-server-side-fallback).

## Lanjutkan percakapan

Kirim kembali giliran asisten dengan blok `fallback` tetap di tempatnya. Pertahankan beta dan `fallbacks` pada permintaan berikutnya. Ketika model pertama telah menulis sebagian dari respons yang di-stream, hilangkan blok-blok yang dicantumkan dalam [Kirim kembali giliran tersebut](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses#send-the-turn-back).

## Pertimbangan

* **Biaya:** Setiap percobaan ditagih sesuai harga modelnya sendiri. [Harga fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/pricing) menunjukkan cara membacanya.
* **Batas laju:** Setiap percobaan dihitung terhadap batas model itu sendiri. Jika model fallback tidak memiliki kapasitas, Anda mendapatkan penolakan, jadi sesuaikan batasnya dengan jumlah penolakan yang Anda perkirakan.
* **Skema:** Dengan output terstruktur atau penggunaan alat ketat, Anda dapat menerima penolakan tanpa percobaan fallback lebih lanjut. [Output terstruktur dan penggunaan alat ketat](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses#structured-outputs-and-strict-tool-use) di Respons fallback sisi server menjelaskan kasus-kasusnya.
* **Thread pesan:** Pada sebuah thread, API [mungkin melewati model fallback](https://platform.claude.com/docs/id/build-with-claude/message-threads#fallbacks). Tool runner beta SDK [menggunakan thread secara default](https://platform.claude.com/docs/id/build-with-claude/message-threads#sdk-helper-handles).
* **Latensi:** Setelah penolakan sebelum ada output, waktu hingga byte pertama mencakup percobaan yang ditolak.
* **Pengaturan yang berubah:** Model fallback yang tidak mendukung tingkat effort, jenis pemikiran, atau mode cepat Anda akan menggunakan default-nya sendiri, tanpa kesalahan.
* **Konflik:** Sebuah permintaan tidak dapat menggabungkan `fallbacks` dengan [pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing), token [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit), atau middleware fallback sisi klien.
* **Resumable Messages:** Dengan [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption) diaktifkan, model fallback memulai ulang teks yang terputus. Tidak ada fallback yang berjalan pada permintaan yang dilanjutkan setelah `max_tokens` atau batas waktu server.

## Selengkapnya tentang fallback sisi server

<CardGroup cols={2}>
  <Card title="Harga fallback sisi server" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/pricing">
    Bagaimana setiap percobaan dari sebuah permintaan ditagih, dan di mana respons melaporkannya.
  </Card>

  <Card title="Pemecahan masalah fallback sisi server" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/troubleshooting">
    Perbaikan untuk permintaan yang tidak melakukan fallback, respons dari model yang tidak terduga, dan kesalahan pada field fallbacks.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Permintaan fallback sisi server" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/requests">
    Aturan untuk field fallbacks, bagaimana pengaturan setiap percobaan ditentukan, dan bagaimana cara kerjanya dengan fitur lain.
  </Card>

  <Card title="Respons fallback sisi server" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses">
    Apa isi respons setelah fallback, dengan dan tanpa streaming, serta apa yang harus dikirim kembali pada giliran berikutnya.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Streaming respons dengan fallback sisi server" icon="lightning" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/streaming-a-response-with-server-side-fallback">
    Tampilkan teks saat di-stream, tandai titik di mana model lain mengambil alih, dan temukan model yang menjawab.
  </Card>
</CardGroup>

## Pelajari lebih lanjut

<CardGroup cols={2}>
  <Card title="Fallback pengklasifikasi dan penagihan untuk Claude Fable 5" icon="book" href="https://platform.claude.com/cookbook/fable-5-fallback-billing-guide">
    Deteksi permintaan yang ditolak dan lakukan fallback ke model lain, di server atau di SDK.
  </Card>
</CardGroup>

## Ketersediaan

Fallback sisi server dalam versi beta di model tertentu.

### Dukungan API

* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Tidak tersedia.

#### Claude API, [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview) |

### Header beta yang diperlukan

[Ikhtisar header beta](https://platform.claude.com/docs/id/api/beta-headers)

Header beta memungkinkan Anda mengakses fitur eksperimental dan kemampuan model baru sebelum menjadi bagian dari API standar.

* `server-side-fallback-2026-07-01` atau `server-side-fallback-2026-06-01`
