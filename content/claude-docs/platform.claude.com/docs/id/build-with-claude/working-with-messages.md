---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/working-with-messages
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: 09e465782c99597f6d9df4ab4da1aba4306c835a683b9802f43867a834247efc
---

---
title: Menggunakan Messages API
url: https://platform.claude.com/docs/id/build-with-claude/working-with-messages
description: "Pola permintaan untuk Messages API: permintaan dasar, percakapan multi-giliran, pesan sistem di tengah percakapan, prefill dan alternatifnya, serta gambar."
featureMetadata:
  status: stable
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Panggilan API standar untuk menghasilkan respons Claude.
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

Halaman ini mencakup [permintaan dasar](https://platform.claude.com/docs/id/build-with-claude/working-with-messages#basic-request-and-response), [percakapan multi-giliran](https://platform.claude.com/docs/id/build-with-claude/working-with-messages#multiple-conversational-turns), [pesan sistem di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/working-with-messages#system-role-in-messages), [prefill respons](https://platform.claude.com/docs/id/build-with-claude/working-with-messages#putting-words-in-claudes-mouth), [alternatif untuk prefill](https://platform.claude.com/docs/id/build-with-claude/working-with-messages#alternatives-to-a-prefill), dan [gambar dalam permintaan](https://platform.claude.com/docs/id/build-with-claude/working-with-messages#vision).

Anthropic menawarkan dua cara untuk membangun dengan Claude, masing-masing cocok untuk kasus penggunaan yang berbeda:

|  | Messages API | Claude Managed Agents |
| ----- | ----- | ----- |
| **Apa itu** | Akses langsung untuk memberikan prompt ke model | Harness agen siap pakai yang dapat dikonfigurasi dan berjalan di infrastruktur terkelola |
| **Paling cocok untuk** | Loop agen kustom dan kontrol yang terperinci | Tugas yang berjalan lama dan pekerjaan asinkron |

Untuk spesifikasi API lengkap, lihat [referensi Messages API](https://platform.claude.com/docs/id/api/messages/create). Jika Anda menginginkan harness agen terkelola, lihat [ikhtisar Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview).

## Permintaan dan respons dasar

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [
        {"role": "user", "content": "Hello, Claude"}
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello, Claude"}'
  ```

  ```python Python
  message = anthropic.Anthropic().messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
  )
  print(message)
  ```

  ```typescript TypeScript
  const anthropic = new Anthropic();

  const message = await anthropic.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }]
  });
  console.log(message);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello, Claude" }]
  };
  var message = await client.Messages.Create(parameters);
  Console.WriteLine(message);
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, Claude")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response.RawJSON())
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024L)
      .addUserMessage("Hello, Claude")
      .build();

  Message response = client.messages().create(params);
  System.out.println(response);
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello, Claude']],
      model: Model::CLAUDE_OPUS_5_6,
  );
  echo json_encode($message, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [
      { role: "user", content: "Hello, Claude" }
    ]
  )
  puts message
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let params = MessageCreateParams::new(
      Model::ClaudeOpus5_6,
      [MessageParam::user("Hello, Claude")],
      1024, // max_tokens
  );
  let message = client.messages().create(params).await?;
  println!("{message:#?}");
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

Respons penolakan (`stop_reason: "refusal"`) juga menyertakan objek `stop_details` yang mengidentifikasi kategori kebijakan yang memicu penolakan, pada setiap model. Lihat [Respons penolakan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/responses) untuk referensi field dan [Penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#what-to-do) untuk contoh kode penanganan.

Hilangkan `temperature`, `top_p`, dan `top_k`, dan gunakan prompting untuk mengarahkan Claude sebagai gantinya. Mulai dari [versi API `2026-10-21`](https://platform.claude.com/docs/id/api/migration-2026-10-21#sampling-parameters), mengirimkan salah satu dari parameter tersebut akan mengembalikan error 400 pada setiap model. Pada versi sebelumnya, model Claude 4.7 dan yang lebih baru serta Claude Mythos Preview [dapat mengembalikan error 400](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#sampling-parameters).

## Beberapa giliran percakapan

Secara default, Messages API bersifat “stateless” (tanpa status), sehingga Anda mengirimkan riwayat percakapan lengkap dengan setiap permintaan. Untuk melanjutkan percakapan, tambahkan `content` dari respons ke `messages` sebagai pesan `assistant`. Biarkan tanpa perubahan. Pesan tersebut dapat berisi blok `thinking` dan `tool_use`, dan selama penggunaan alat, blok-blok tersebut harus dikirim kembali persis seperti saat diterima. Lalu, tambahkan pesan `user` berikutnya.

Pesan `assistant` sebelumnya tidak harus berasal dari Claude. Anda dapat menulisnya sendiri, seperti yang dilakukan contoh berikut. Dalam permintaan, `content` dapat berupa string atau array blok. Respons berisi array blok. Pesan terakhir adalah kasus khusus. Lihat [Prefill respons Claude](https://platform.claude.com/docs/id/build-with-claude/working-with-messages#putting-words-in-claudes-mouth).

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [
        {"role": "user", "content": "Hello, Claude"},
        {"role": "assistant", "content": "Hello!"},
        {"role": "user", "content": "Can you describe LLMs to me?"}
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello, Claude"}' \
    --message '{role: assistant, content: "Hello!"}' \
    --message '{role: user, content: "Can you describe LLMs to me?"}'
  ```

  ```python Python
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

  ```typescript TypeScript
  const anthropic = new Anthropic();

  const message = await anthropic.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [
      { role: "user", content: "Hello, Claude" },
      { role: "assistant", content: "Hello!" },
      { role: "user", content: "Can you describe LLMs to me?" }
    ]
  });
  console.log(message);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages =
      [
          new UserMessageParam { Content = "Hello, Claude" },
          new AssistantMessageParam { Content = "Hello!" },
          new UserMessageParam { Content = "Can you describe LLMs to me?" }
      ]
  };

  var message = await client.Messages.Create(parameters);
  Console.WriteLine(message);
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, Claude")),
  		anthropic.NewAssistantMessage(anthropic.NewTextBlock("Hello!")),
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Can you describe LLMs to me?")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response.RawJSON())
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024L)
      .addUserMessage("Hello, Claude")
      .addAssistantMessage("Hello!")
      .addUserMessage("Can you describe LLMs to me?")
      .build();

  Message response = client.messages().create(params);
  System.out.println(response);
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [
          ['role' => 'user', 'content' => 'Hello, Claude'],
          ['role' => 'assistant', 'content' => 'Hello!'],
          ['role' => 'user', 'content' => 'Can you describe LLMs to me?'],
      ],
      model: Model::CLAUDE_OPUS_5_6,
  );

  echo json_encode($message, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [
      { role: "user", content: "Hello, Claude" },
      { role: "assistant", content: "Hello!" },
      { role: "user", content: "Can you describe LLMs to me?" }
    ]
  )
  puts message
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let messages = [
      MessageParam::user("Hello, Claude"),
      MessageParam::assistant("Hello!"),
      MessageParam::user("Can you describe LLMs to me?"),
  ];
  let params = MessageCreateParams::new(Model::ClaudeOpus5_6, messages, 1024);
  let message = client.messages().create(params).await?;
  println!("{message:#?}");
  ```
</CodeGroup>

```json Output
{
  "id": "msg_018gCsTGsXkYJVqYPxTgDHBU",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "Sure, I'd be happy to provide..."
    }
  ],
  "model": "claude-opus-5-6",
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 30,
    "output_tokens": 309
  }
}
```

Dengan [thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads), dalam beta, API dapat menyimpan percakapan sehingga setiap permintaan berikutnya hanya mengirimkan pesan baru. Thread bersifat best-effort dan berumur pendek, sehingga aplikasi Anda tetap menyimpan seluruh percakapan. Rancang aplikasi Anda dengan asumsi bahwa thread kedaluwarsa 5 menit setelah respons terakhir yang disimpan API. API menghapus setiap thread paling lambat 1 jam setelah penggunaan terakhirnya (lihat [Berapa lama thread bertahan](https://platform.claude.com/docs/id/build-with-claude/message-threads#lifetime)).

### Peran sistem dalam pesan

Letak instruksi sistem bergantung pada kapan instruksi tersebut harus mulai berlaku:

* **Sejak giliran pertama:** Gunakan field `system` (ruby: `system_`; csharp, go: `System`) tingkat atas.
* **Di tengah percakapan:** Pada [model yang didukung](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#feature-availability), tambahkan pesan dengan `"role": "system"` tepat setelah giliran pengguna (lihat [aturan penempatan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#limitations)). Biarkan pesan tersebut di sana pada permintaan berikutnya.

[Pesan sistem di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages) memiliki otoritas yang sama dengan field tingkat atas. Menambahkannya tidak membatalkan [cache prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) untuk konten yang ada sebelumnya.

## Prefill respons Claude

Prefill adalah teks yang Anda tulis dalam pesan `assistant` dan letakkan di posisi terakhir dalam `messages`. Pesan `assistant` di posisi lain mana pun dalam `messages` bukanlah prefill. Claude melanjutkan teks yang di-prefill, dan respons hanya berisi lanjutannya.

Gunakan prefill untuk menentukan bagaimana respons dimulai, misalnya, untuk memulainya dalam format tetap atau untuk melewati pembukaan.

Apakah API menerima prefill bergantung pada model, bukan pada versi API:

* **Model Claude 4.5 dan sebelumnya:** API menerima prefill kecuali model tersebut sudah dipensiunkan di platform yang Anda gunakan. Semua permintaan ke model yang sudah dipensiunkan akan gagal. Untuk memeriksa status model, lihat [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations).
* **Semua model lainnya:** API mengembalikan error 400 (lihat bagian [Prefill tidak didukung](https://platform.claude.com/docs/id/api/errors#prefill-not-supported) di halaman Error Claude API). Sebagai gantinya, gunakan salah satu [alternatif untuk prefill](https://platform.claude.com/docs/id/build-with-claude/working-with-messages#alternatives-to-a-prefill).

Claude Opus 4.5 dihentikan (deprecated) di [platform yang dioperasikan Anthropic](https://platform.claude.com/docs/id/about-claude/model-deprecations#overview). Claude Sonnet 4.5 telah dipensiunkan di platform yang sama. Untuk tanggal pensiun dan pengganti yang direkomendasikan, lihat [Riwayat penghentian](https://platform.claude.com/docs/id/about-claude/model-deprecations#deprecation-history) di halaman Penghentian model. [Platform yang dioperasikan mitra](https://platform.claude.com/docs/id/about-claude/model-deprecations#overview) menetapkan jadwal pensiun mereka sendiri.

Model pengganti yang direkomendasikan untuk Claude Opus 4.5 dan Claude Sonnet 4.5 tidak menerima prefill.

Contoh berikut berjalan pada Claude Opus 4.5 dan menetapkan format jawaban pilihan ganda. Prefill, `The answer is (`, berakhir tepat sebelum huruf jawaban sehingga Claude menulis huruf tersebut terlebih dahulu. Karena jawabannya berupa satu huruf, contoh ini juga menetapkan `max_tokens` ke `1`. Untuk jawaban yang lebih panjang, tetapkan `max_tokens` yang lebih tinggi.

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-4-5-20251101",
      "max_tokens": 1,
      "messages": [
        {"role": "user", "content": "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"},
        {"role": "assistant", "content": "The answer is ("}
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-4-5-20251101 \
    --max-tokens 1 \
    --message '{role: user, content: "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"}' \
    --message '{role: assistant, content: "The answer is ("}'
  ```

  ```python Python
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

  ```typescript TypeScript
  const anthropic = new Anthropic();

  const message = await anthropic.messages.create({
    model: "claude-opus-4-5-20251101",
    max_tokens: 1,
    messages: [
      {
        role: "user",
        content: "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"
      },
      { role: "assistant", content: "The answer is (" }
    ]
  });
  console.log(message);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus4_5_20251101,
      MaxTokens = 1,
      Messages = [
          new UserMessageParam { Content = "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae" },
          new AssistantMessageParam { Content = "The answer is (" }
      ]
  };

  var message = await client.Messages.Create(parameters);
  Console.WriteLine(message);
  ```

  ```go Go
  client := anthropic.NewClient()

  message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus4_5_20251101,
  	MaxTokens: 1,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae")),
  		anthropic.NewAssistantMessage(anthropic.NewTextBlock("The answer is (")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(message.RawJSON())
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_4_5_20251101)
      .maxTokens(1L)
      .addUserMessage("What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae")
      .addAssistantMessage("The answer is (")
      .build();

  Message message = client.messages().create(params);
  IO.println(message);
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 1,
      messages: [
          ['role' => 'user', 'content' => 'What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae'],
          ['role' => 'assistant', 'content' => 'The answer is ('],
      ],
      model: Model::CLAUDE_OPUS_4_5_20251101,
  );
  echo json_encode($message, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_4_5_20251101,
    max_tokens: 1,
    messages: [
      {
        role: "user",
        content: "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"
      },
      { role: "assistant", content: "The answer is (" }
    ]
  )
  puts message
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let messages = [
      MessageParam::user("What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"),
      MessageParam::assistant("The answer is ("),
  ];
  let params = MessageCreateParams::new(Model::ClaudeOpus4_5_20251101, messages, 1);
  let message = client.messages().create(params).await?;
  println!("{message:#?}");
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

Untuk mendapatkan teks lengkap, `The answer is (C`, gabungkan prefill dan nilai `text` di kode Anda.

Pada model Claude 4.5 dan sebelumnya, batasan berikut berlaku untuk prefill:

* **Whitespace:** Jika prefill diakhiri dengan whitespace, API mengembalikan error 400.
* **Output terstruktur:** Jika permintaan juga menetapkan `output_config.format`, API mengembalikan error 400 (lihat bagian [Kompatibilitas fitur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs#feature-compatibility) di halaman Output terstruktur).
* **[Pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking):** Jika permintaan juga menetapkan `thinking.type` ke `enabled`, prefill tidak menyebabkan error. API memperlakukan thinking sebagai nonaktif, sehingga respons tidak memiliki blok `thinking`.

`message` dalam setiap error 400 menjelaskan penyebabnya.

### Alternatif untuk prefill

Sebagai pengganti prefill, akhiri `messages` dengan pesan `user`. Kemudian, pilih pendekatan berdasarkan apa yang Anda inginkan dari respons:

* **JSON yang mengikuti skema:** Gunakan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs), yang membuat respons mengikuti skema. Dengan `enum` dalam skema, output terstruktur juga membatasi nilai pada opsi-opsi tetap, kecuali [kapitalisasi pada model Claude 5.5 dan sebelumnya](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/earlier-models#enum-value-casing).
* **Format output lain:** Jelaskan format tersebut dalam prompt sistem, yaitu [field `system`](https://platform.claude.com/docs/id/api/messages/create#create.system) pada permintaan.
* **Tanpa pembukaan:** Minta jawaban langsung dalam prompt sistem.
* **Lanjutan, penolakan yang lebih sedikit, atau peran yang konsisten:** Lihat bagian [Bermigrasi dari respons prefill](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices#migrating-away-from-prefilled-responses) pada halaman Praktik terbaik prompting.

Tidak seperti prefill, instruksi prompt sistem tidak menjamin bagaimana respons dimulai, jadi periksa teks respons di kode Anda.

Contoh berikut mengajukan pertanyaan pilihan ganda dari contoh prefill tanpa pesan `assistant`. Agar balasan tidak berisi penjelasan apa pun, prompt sistem meminta Claude untuk menentukan jawaban dalam [pemikirannya](https://platform.claude.com/docs/id/build-with-claude/thinking) dan hanya memberikan hurufnya. Token thinking dihitung dalam `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`), sehingga contoh ini menetapkan batas tersebut ke `1024`, bukan `1`.

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "system": "Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer.",
      "messages": [
        {"role": "user", "content": "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"}
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --system "Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer." \
    --message '{role: user, content: "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"}'
  ```

  ```python Python
  message = anthropic.Anthropic().messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      system="Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer.",
      messages=[
          {
              "role": "user",
              "content": "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae",
          }
      ],
  )
  answer = next(
      (block.text.strip() for block in message.content if block.type == "text"), None
  )
  if answer not in ("A", "B", "C"):
      raise ValueError(f"Unexpected answer: {answer}")
  print(answer)
  ```

  ```typescript TypeScript
  const anthropic = new Anthropic();

  const message = await anthropic.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    system:
      "Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer.",
    messages: [
      {
        role: "user",
        content: "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"
      }
    ]
  });
  const answer = message.content.find((block) => block.type === "text")?.text.trim();
  if (answer === undefined || !["A", "B", "C"].includes(answer)) {
    throw new Error(`Unexpected answer: ${answer}`);
  }
  console.log(answer);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      System = "Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer.",
      Messages = [
          new UserMessageParam { Content = "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae" }
      ]
  };

  var message = await client.Messages.Create(parameters);
  string? answer = null;
  foreach (var block in message.Content)
  {
      if (block.TryPickText(out var textBlock))
      {
          answer = textBlock.Text.Trim();
          break;
      }
  }
  if (answer is not ("A" or "B" or "C"))
  {
      throw new InvalidOperationException($"Unexpected answer: {answer}");
  }
  Console.WriteLine(answer);
  ```

  ```go Go
  client := anthropic.NewClient()

  message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	System: []anthropic.TextBlockParam{
  		{Text: "Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer."},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  var answer string
  for _, block := range message.Content {
  	if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
  		answer = strings.TrimSpace(textBlock.Text)
  		break
  	}
  }
  if !slices.Contains([]string{"A", "B", "C"}, answer) {
  	log.Fatalf("unexpected answer: %q", answer)
  }
  fmt.Println(answer)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024L)
      .system("Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer.")
      .addUserMessage("What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae")
      .build();

  Message message = client.messages().create(params);
  String answer = message.content().stream()
      .flatMap(block -> block.text().stream())
      .map(textBlock -> textBlock.text().strip())
      .findFirst()
      .orElse("");
  if (!List.of("A", "B", "C").contains(answer)) {
      throw new IllegalStateException("Unexpected answer: " + answer);
  }
  IO.println(answer);
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [
          ['role' => 'user', 'content' => 'What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae'],
      ],
      model: Model::CLAUDE_OPUS_5_6,
      system: 'Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer.',
  );
  $answer = null;
  foreach ($message->content as $block) {
      if ($block instanceof \Anthropic\Messages\TextBlock) {
          $answer = trim($block->text);
          break;
      }
  }
  if (!in_array($answer, ['A', 'B', 'C'], true)) {
      throw new \UnexpectedValueException("Unexpected answer: {$answer}");
  }
  echo $answer, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    system_: "Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer.",
    messages: [
      {
        role: "user",
        content: "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"
      }
    ]
  )
  text_block = message.content.find { |block| block.is_a?(Anthropic::Models::TextBlock) }
  answer = text_block&.text&.strip
  raise "Unexpected answer: #{answer.inspect}" unless %w[A B C].include?(answer)
  puts answer
  ```

  ```rust Rust
  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      let client = anthropic::Client::from_env()?;

      let question =
          MessageParam::user("What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae");
      let system = "Answer with only the letter of the correct option. Work it out in your thinking \
          first. The reply is plain text with no Markdown and holds nothing but the answer.";
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(1024)
          .messages([question])
          .system(system)
          .build();
      let message = client.messages().create(params).await?;

      match message.text().trim() {
          answer @ ("A" | "B" | "C") => println!("{answer}"),
          answer => anyhow::bail!("Unexpected answer: {answer}"),
      }
      Ok(())
  }
  ```
</CodeGroup>

API mengembalikan respons seperti berikut. Dengan SDK, contoh ini hanya mencetak jawabannya, `C`.

```json Output
{
  "id": "msg_01HCDu5LRGeP2o7s2xGmxyx8",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "thinking",
      "thinking": "",
      "signature": "EosnCkYICxIMMb3LzNrMu..."
    },
    {
      "type": "text",
      "text": "C"
    }
  ],
  "model": "claude-opus-5-6",
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 95,
    "output_tokens": 31
  }
}
```

Field `thinking` kosong karena permintaan tidak [meminta ringkasan thinking](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#display-values). Thinking tetap ditagih sebagai output, sehingga respons ini menghitung 31 token output untuk jawaban satu huruf. Untuk menggunakan lebih sedikit token, tetapkan [tingkat effort](https://platform.claude.com/docs/id/build-with-claude/effort) yang lebih rendah.

Pada pertanyaan sesederhana ini, Claude mungkin melewati thinking dan hanya mengembalikan blok `text`. Temukan blok tersebut berdasarkan `type`-nya, bukan berdasarkan posisinya. Kemudian, pangkas whitespace pada teks tersebut dan periksa bahwa teksnya adalah `A`, `B`, atau `C`.

Jika pemeriksaan gagal, tindakan yang harus dilakukan bergantung pada `stop_reason` respons:

* **`max_tokens`:** Respons mungkin tidak memiliki blok `text`. Naikkan `max_tokens` dan kirim permintaan lagi.
* **`refusal`:** Claude menolak untuk merespons. Untuk mencoba lagi pada model lain, lihat [Penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback).
* **Nilai lainnya:** Kirim permintaan lagi atau laporkan kegagalan tersebut.

Model dalam contoh ini mengaktifkan thinking secara default. Untuk menggunakan thinking pada model Claude 4.6 atau yang lebih baru yang [menonaktifkannya secara default](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#thinking-types-by-model), kirim `thinking: {"type": "adaptive"}`.

## Vision

Claude dapat membaca teks dan gambar dalam permintaan. Anda dapat menyediakan gambar menggunakan tipe sumber `base64`, `url`, atau `file`. Tipe sumber `file` mereferensikan gambar yang diunggah melalui [Files API](https://platform.claude.com/docs/id/build-with-claude/files). Tipe media yang didukung adalah `image/jpeg`, `image/png`, `image/gif`, dan `image/webp`. Lihat panduan [Vision](https://platform.claude.com/docs/id/build-with-claude/vision) untuk detail lebih lanjut.

Contoh berikut membuat dua permintaan terpisah dengan gambar yang sama, yang pertama sebagai `base64` dan yang kedua sebagai `url`. Dalam kode Anda sendiri, kirim hanya salah satunya.

<CodeGroup>
  ```bash cURL
  # Opsi 1: gambar yang dienkode base64
  IMAGE_BASE64=$(curl "https://platform.claude.com/docs/images/vision-example.jpg" | base64 | tr -d '\n')

  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d @- <<EOF
  {
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "messages": [
      {"role": "user", "content": [
        {"type": "image", "source": {
          "type": "base64",
          "media_type": "image/jpeg",
          "data": "$IMAGE_BASE64"
        }},
        {"type": "text", "text": "What is in the above image?"}
      ]}
    ]
  }
  EOF

  # Opsi 2: gambar yang dirujuk melalui URL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [
        {"role": "user", "content": [
          {"type": "image", "source": {
            "type": "url",
            "url": "https://platform.claude.com/docs/images/vision-example.jpg"
          }},
          {"type": "text", "text": "What is in the above image?"}
        ]}
      ]
    }'
  ```

  ```bash CLI
  # Opsi 1: gambar yang di-encode base64 (CLI otomatis meng-encode referensi @file biner)
  curl -s "https://platform.claude.com/docs/images/vision-example.jpg" \
    -o ./vision-example.jpg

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

  # Opsi 2: gambar yang direferensikan lewat URL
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
  import base64
  import httpx2

  # Opsi 1: gambar yang dienkode base64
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
  print(message)

  # Opsi 2: gambar yang dirujuk melalui URL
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
  print(message_from_url)
  ```

  ```typescript TypeScript
  const anthropic = new Anthropic();

  // Opsi 1: gambar yang dienkode base64
  const imageUrl = "https://platform.claude.com/docs/images/vision-example.jpg";
  const imageMediaType = "image/jpeg";
  const imageArrayBuffer = await (await fetch(imageUrl)).arrayBuffer();
  const imageData = Buffer.from(imageArrayBuffer).toString("base64");

  const message = await anthropic.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [
      {
        role: "user",
        content: [
          {
            type: "image",
            source: {
              type: "base64",
              media_type: imageMediaType,
              data: imageData
            }
          },
          {
            type: "text",
            text: "What is in the above image?"
          }
        ]
      }
    ]
  });
  console.log(message);

  // Opsi 2: gambar yang dirujuk melalui URL
  const messageFromUrl = await anthropic.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [
      {
        role: "user",
        content: [
          {
            type: "image",
            source: {
              type: "url",
              url: "https://platform.claude.com/docs/images/vision-example.jpg"
            }
          },
          {
            type: "text",
            text: "What is in the above image?"
          }
        ]
      }
    ]
  });
  console.log(messageFromUrl);
  ```

  ```csharp C#
  using System.Collections.Generic;
  using System.Net.Http;
  using Anthropic;
  using Anthropic.Models.Messages;

  AnthropicClient client = new();

  // Opsi 1: gambar yang dienkode base64
  string imageUrl = "https://platform.claude.com/docs/images/vision-example.jpg";

  using HttpClient httpClient = new();
  byte[] imageBytes = await httpClient.GetByteArrayAsync(imageUrl);
  string imageData = Convert.ToBase64String(imageBytes);

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages =
      [
          new UserMessageParam
          {
              Content = new List<ContentBlockParam>
              {
                  new ContentBlockParam(new ImageBlockParam(
                      new ImageBlockParamSource(new Base64ImageSource()
                      {
                          Data = imageData,
                          MediaType = MediaType.ImageJpeg,
                      })
                  )),
                  new ContentBlockParam(new TextBlockParam("What is in the above image?")),
              },
          }
      ]
  };

  var message = await client.Messages.Create(parameters);
  Console.WriteLine(message);

  // Opsi 2: gambar yang dirujuk melalui URL
  var parametersFromUrl = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages =
      [
          new UserMessageParam
          {
              Content = new List<ContentBlockParam>
              {
                  new ContentBlockParam(new ImageBlockParam(
                      new ImageBlockParamSource(new UrlImageSource()
                      {
                          Url = "https://platform.claude.com/docs/images/vision-example.jpg",
                      })
                  )),
                  new ContentBlockParam(new TextBlockParam("What is in the above image?")),
              },
          }
      ]
  };

  var messageFromUrl = await client.Messages.Create(parametersFromUrl);
  Console.WriteLine(messageFromUrl);
  ```

  ```go Go
  client := anthropic.NewClient()

  // Opsi 1: gambar yang dienkode base64
  imageURL := "https://platform.claude.com/docs/images/vision-example.jpg"

  req, err := http.NewRequest("GET", imageURL, nil)
  if err != nil {
  	log.Fatal(err)
  }
  req.Header.Set("User-Agent", "AnthropicDocsBot/1.0")

  resp, err := http.DefaultClient.Do(req)
  if err != nil {
  	log.Fatal(err)
  }
  defer resp.Body.Close()

  imageBytes, err := io.ReadAll(resp.Body)
  if err != nil {
  	log.Fatal(err)
  }
  imageData := base64.StdEncoding.EncodeToString(imageBytes)

  message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(
  			anthropic.NewImageBlockBase64("image/jpeg", imageData),
  			anthropic.NewTextBlock("What is in the above image?"),
  		),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(message.RawJSON())

  // Opsi 2: gambar yang direferensikan melalui URL
  messageFromURL, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(
  			anthropic.NewImageBlock(anthropic.URLImageSourceParam{
  				URL: "https://platform.claude.com/docs/images/vision-example.jpg",
  			}),
  			anthropic.NewTextBlock("What is in the above image?"),
  		),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(messageFromURL.RawJSON())
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  // Opsi 1: gambar yang dienkode base64
  String imageUrl = "https://platform.claude.com/docs/images/vision-example.jpg";

  HttpClient httpClient = HttpClient.newHttpClient();
  HttpRequest request = HttpRequest.newBuilder()
      .uri(URI.create(imageUrl))
      .build();
  HttpResponse<byte[]> response = httpClient.send(request, HttpResponse.BodyHandlers.ofByteArray());
  String imageData = Base64.getEncoder().encodeToString(response.body());

  List<ContentBlockParam> base64Content = List.of(
      ContentBlockParam.ofImage(
          ImageBlockParam.builder()
              .source(Base64ImageSource.builder()
                  .data(imageData)
                  .mediaType(Base64ImageSource.MediaType.IMAGE_JPEG)
                  .build())
              .build()),
      ContentBlockParam.ofText(
          TextBlockParam.builder()
              .text("What is in the above image?")
              .build())
  );

  Message message = client.messages().create(
      MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024L)
          .addUserMessageOfContentBlockParams(base64Content)
          .build());
  System.out.println(message);

  // Opsi 2: gambar yang dirujuk melalui URL
  List<ContentBlockParam> urlContent = List.of(
      ContentBlockParam.ofImage(
          ImageBlockParam.builder()
              .source(UrlImageSource.builder()
                  .url("https://platform.claude.com/docs/images/vision-example.jpg")
                  .build())
              .build()),
      ContentBlockParam.ofText(
          TextBlockParam.builder()
              .text("What is in the above image?")
              .build())
  );

  Message messageFromUrl = client.messages().create(
      MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024L)
          .addUserMessageOfContentBlockParams(urlContent)
          .build());
  System.out.println(messageFromUrl);
  ```

  ```php PHP
  $client = new Client();

  // Opsi 1: gambar yang dienkode base64
  $image_url = 'https://platform.claude.com/docs/images/vision-example.jpg';
  $image_media_type = 'image/jpeg';
  $image_data = base64_encode(file_get_contents($image_url));

  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [
          [
              'role' => 'user',
              'content' => [
                  [
                      'type' => 'image',
                      'source' => [
                          'type' => 'base64',
                          'media_type' => $image_media_type,
                          'data' => $image_data,
                      ],
                  ],
                  [
                      'type' => 'text',
                      'text' => 'What is in the above image?',
                  ],
              ],
          ],
      ],
      model: 'claude-opus-5-6',
  );
  echo $message;

  // Opsi 2: gambar yang dirujuk melalui URL
  $message_from_url = $client->messages->create(
      maxTokens: 1024,
      messages: [
          [
              'role' => 'user',
              'content' => [
                  [
                      'type' => 'image',
                      'source' => [
                          'type' => 'url',
                          'url' => 'https://platform.claude.com/docs/images/vision-example.jpg',
                      ],
                  ],
                  [
                      'type' => 'text',
                      'text' => 'What is in the above image?',
                  ],
              ],
          ],
      ],
      model: 'claude-opus-5-6',
  );
  echo $message_from_url;
  ```

  ```ruby Ruby
  require "base64"
  require "net/http"

  client = Anthropic::Client.new

  # Opsi 1: gambar yang dienkode base64
  image_url = "https://platform.claude.com/docs/images/vision-example.jpg"
  image_media_type = "image/jpeg"
  image_data = Base64.strict_encode64(Net::HTTP.get(URI(image_url)))

  message = client.messages.create(
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [
      {
        role: "user",
        content: [
          {
            type: "image",
            source: {
              type: "base64",
              media_type: image_media_type,
              data: image_data
            }
          },
          {
            type: "text",
            text: "What is in the above image?"
          }
        ]
      }
    ]
  )
  puts message

  # Opsi 2: gambar yang direferensikan melalui URL
  message_from_url = client.messages.create(
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [
      {
        role: "user",
        content: [
          {
            type: "image",
            source: {
              type: "url",
              url: "https://platform.claude.com/docs/images/vision-example.jpg"
            }
          },
          {
            type: "text",
            text: "What is in the above image?"
          }
        ]
      }
    ]
  )
  puts message_from_url
  ```

  ```rust Rust
  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      use anthropic::types::messages::{
          Base64ImageSourceMediaType, ContentBlockParam, ImageBlockParam, MessageCreateParams,
          MessageParam, Model,
      };

      let client = anthropic::Client::from_env()?;
      let image_url = "https://platform.claude.com/docs/images/vision-example.jpg";

      // Opsi 1: gambar yang dienkode base64
      let image_data = reqwest::get(image_url).await?.bytes().await?;
      let question = MessageParam::user([
          ImageBlockParam::from_bytes(image_data, Base64ImageSourceMediaType::Jpeg).into(),
          ContentBlockParam::text("What is in the above image?"),
      ]);
      let params = MessageCreateParams::new(Model::ClaudeOpus5_6, [question], 1024);
      let message = client.messages().create(params).await?;
      println!("{message:#?}");

      // Opsi 2: gambar yang direferensikan melalui URL
      let question = MessageParam::user([
          ImageBlockParam::from_url(image_url).into(),
          ContentBlockParam::text("What is in the above image?"),
      ]);
      let params = MessageCreateParams::new(Model::ClaudeOpus5_6, [question], 1024);
      let message_from_url = client.messages().create(params).await?;
      println!("{message_from_url:#?}");
      Ok(())
  }
  ```
</CodeGroup>

```json Output
{
  "id": "msg_011CdKmWtV3oFx1C5yUbf5CY",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "This image is a beautiful minimalist/flat-design illustration of a sunset landscape. Here's what it contains:\n\n**Sky & Sun:**\n- A warm gradient sky transitioning from golden-yellow at the top to deep orange toward the horizon\n- A large pale yellow sun positioned in the upper-right area\n\n**Birds:**\n- Three small silhouetted birds flying in the upper-left portion of the sky, depicted as simple \"M\" or \"v\" shapes\n\n**Mountains:**\n- Multiple layered mountain peaks in purple and maroon tones\n- The mountains overlap to create depth, with varying shades of dusty purple and deep burgundy\n\n**Water:**\n- A dark purple body of water at the bottom of the image\n- A reflection of the sun shown as horizontal cream/peach colored lines in the center-bottom area\n\nThe overall style is clean, geometric, and uses a warm sunset color palette (oranges, yellows, purples, and maroons), giving it a peaceful, serene aesthetic typical of modern vector/flat design artwork."
    }
  ],
  "model": "claude-opus-5-6",
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 1030,
    "output_tokens": 350
  }
}
```

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Alasan berhenti dan fallback" icon="list" href="https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons">
    Tangani setiap nilai `stop_reason` dan tentukan apa yang harus dilakukan ketika respons berakhir.
  </Card>

  <Card title="Penggunaan alat dengan Claude" icon="wrench" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview">
    Berikan Claude alat untuk memanggil layanan eksternal dan API dari dalam Messages API.
  </Card>

  <Card title="Alat penggunaan komputer" icon="computer" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool">
    Kendalikan lingkungan komputer desktop dengan Messages API.
  </Card>

  <Card title="Alat penggunaan browser" icon="browser" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-tool">
    Biarkan Claude menavigasi, membaca, dan berinteraksi dengan halaman web di browser yang Anda jalankan.
  </Card>

  <Card title="Output terstruktur" icon="code-brackets" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs">
    Dapatkan output JSON yang terjamin dan tervalidasi skema dari Claude.
  </Card>

  <Card title="Anggaran tugas" icon="gauge" href="https://platform.claude.com/docs/id/build-with-claude/task-budgets">
    Tetapkan anggaran token yang bersifat saran di seluruh loop agentik penuh dengan `output_config.task_budget`.
  </Card>
</CardGroup>

## Ketersediaan

Messages API tersedia di semua model dan layak untuk retensi data nol dan kesiapan HIPAA.

### Dukungan API

#### Claude API, [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock), [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy), [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| Status | Model |
| ----- | ----- |
| Tersedia | [Semua model](https://platform.claude.com/docs/id/models/overview) |

### Penanganan data

[Ikhtisar penanganan data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility)

| Item | Retensi data nol | HIPAA |
| ----- | ----- | ----- |
| Status | Layak (pembatasan berlaku untuk [Model yang dicakup](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)) | Layak |
| Detail | Panggilan API standar untuk menghasilkan respons Claude. | — |

Endpoint yang berlaku:

* `/v1/messages`
