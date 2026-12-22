---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 5bf7be9f76d1a8a427da7e88bc95dc0e7e2c01d814617ed0181b2b0b45a25c29
---

---
title: Pemikiran
url: https://platform.claude.com/docs/id/build-with-claude/thinking
description: "Pahami cara kerja pemikiran Claude: mengaktifkannya, membaca output pemikiran, mengarahkan kedalaman pemikiran dengan effort, dan menggunakan pemikiran dengan alat, caching, dan streaming."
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

**Dukungan API**: Penggunaan berbeda menurut produk.

* **Messages API**: Aktif secara default. `thinking: {"type": "disabled"}` menonaktifkannya pada model yang menerima nilai tersebut. Jika nonaktif secara default, atur `thinking` untuk mengaktifkannya.
* **Managed Agents**: Selalu aktif. Managed Agents yang mengatur konfigurasi pemikiran; definisi agen tidak memiliki field `thinking`.

Model yang menjawab dalam satu kali proses harus melakukan semuanya dengan benar pada percobaan pertama: tanpa coretan kerja, tanpa pemeriksaan, tanpa mengubah pendekatan di tengah jalan. Untuk sebuah pembuktian, bug yang rumit, atau tugas agentik yang panjang, pendekatan pertama sering kali bukan yang terbaik.

Pemikiran menghilangkan batasan tersebut. Saat pemikiran aktif, Claude mengerjakan masalah dengan kata-katanya sendiri sebelum menjawab: ia menyatakan ulang apa yang diminta, mencoba berbagai pendekatan, memeriksa hasil antara, dan meninggalkan jalur yang tidak bertahan. Pemikiran di awal tersebut tiba dalam blok konten `thinking` sebelum respons, dan Claude memanfaatkannya untuk menghasilkan jawaban akhir. Inilah sebabnya pemikiran meningkatkan kinerja pada tugas kompleks seperti matematika, pemrograman, analisis, dan pekerjaan agentik yang berjalan lama, di mana kualitas jawaban bergantung pada pekerjaan antara yang jika tidak ada pemikiran akan dipadatkan ke dalam respons itu sendiri atau dilewati.

Pemikiran memiliki biaya: token yang digunakan Claude untuk bernalar ditagih sebagai token output, bahkan ketika teks pemikiran tidak dikembalikan kepada Anda, dan token tersebut dihitung terhadap `max_tokens` bersama teks respons. Halaman ini membahas bagaimana pemikiran berperilaku di seluruh permukaan API: mengaktifkannya, membaca outputnya, dan mengelola interaksinya dengan alat, streaming, caching, dan jendela konteks.

## Cara kerja pemikiran

<Frame>
  ![Diagram: Claude menentukan apakah akan berpikir di awal, mungkin berpikir di antara pemanggilan alat, dan mengembalikan blok pemikiran sebelum teks](https://platform.claude.com/docs/id/images/how-thinking-works.svg)

  * Langkah
    * Permintaan API
    * Claude mengevaluasi prompt
      * Lalu salah satu dari dua ini
        * berpikir di awal
          * Claude berpikir di awal, lalu menyaring ringkasan ke dalam blok "thinking"
        * melewatkan pemikiran di awal
          * tidak ada blok "thinking" yang dihasilkan
    * Penggunaan alat?
      * Jawaban yang mungkin
        * ya
          * loop alat · satu giliran asisten
            * Claude memanggil alat
            * Hasil alat dikembalikan
            * Claude mengevaluasi hasil — dapat berpikir lagi, menambahkan ringkasan "thinking"
              * Lalu salah satu dari dua ini
                * pemanggilan alat lainnya
                  * Kembali ke “Claude memanggil alat”
                * selesai
                  * Lanjut ke “Satu respons dikembalikan”
        * tidak
          * Lanjut ke “Satu respons dikembalikan”
    * Satu respons dikembalikan: Satu atau lebih blok "thinking", lalu blok "text" akhir
</Frame>

Apakah Claude berpikir pada permintaan tertentu, dan seberapa dalam, bergantung pada konfigurasi pemikiran Anda dan kompleksitas permintaan.

Berikut tampilan pemikiran di awal dalam sebuah respons: satu atau lebih blok konten `thinking` tiba sebelum blok `text`. Blok pemikiran tetap merupakan konten yang dihasilkan, seperti blok `text` yang mengikutinya, tetapi dipisahkan dari respons kanonis. Setiap blok pemikiran juga membawa field `signature`, salinan terenkripsi dari penalaran lengkap yang Anda kirimkan kembali tanpa diubah dalam percakapan multi-giliran dan percakapan penggunaan alat (lihat [Enkripsi pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-encryption)):

```json
{
  "content": [
    {
      "type": "thinking",
      "thinking": "Let me break this down. The question has two parts, so I'll start with the simpler one and use its result to constrain the second...",
      "signature": "WaUjzkypQ2mUEVM36O2Txu...."
    },
    {
      "type": "text",
      "text": "Based on my analysis..."
    }
  ]
}
```

Anda tidak selalu melihat teks ini, dan yang Anda lihat tidak pernah berupa rantai pemikiran mentah: teks dalam blok pemikiran adalah [ringkasan penalaran Claude](https://platform.claude.com/docs/id/build-with-claude/thinking#summarized-thinking). Field `display` pada konfigurasi pemikiran mengontrol apakah ringkasan tersebut dikembalikan sama sekali: `"summarized"` mengembalikannya, sedangkan `"omitted"`, default pada banyak model, mengembalikan blok pemikiran dengan field `thinking` yang kosong. Bagaimanapun juga, blok tersebut ditagih dengan cara yang sama dan dikirimkan kembali dengan cara yang sama dalam percakapan multi-giliran. Lihat [Mengontrol tampilan pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#controlling-thinking-display) untuk default per model dan detailnya.

Jika Claude menggunakan alat, pemikiran juga dapat muncul di antara pemanggilan alat. Lihat [Pemikiran dengan penggunaan alat](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-with-tool-use). Untuk format respons lengkap, lihat [referensi Messages API](https://platform.claude.com/docs/id/api/messages/create).

## Mengonfigurasi pemikiran

Pemikiran memiliki dua mode: pemikiran adaptif dan [pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking). Pemikiran adaptif memungkinkan Claude menentukan kapan dan seberapa dalam berpikir. Pemikiran diperpanjang, yang juga disebut mode manual, menggunakan anggaran token yang Anda tetapkan.

Pada sebagian besar model, pemikiran aktif secara default atau hanya memerlukan satu parameter. Tabel berikut menunjukkan jenis pemikiran yang digunakan setiap model untuk setiap nilai `thinking` yang dapat dikirim oleh permintaan. Error 400 berarti API menolak permintaan tersebut, dan [Pemecahan masalah thinking](https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting) memuat setiap error beserta perbaikannya.

| Model | Tanpa field `thinking` | `"adaptive"` | `"enabled"` dengan `budget_tokens` | `"between_tools"` | `"disabled"` |
| ----- | ----- | ----- | ----- | ----- | ----- |
| Opus 5.6 | Adaptif | Adaptif | Error 400 | Error 400 | Error 400 |
| Sonnet 5.6 | Adaptif | Adaptif | Error 400 | Error 400 | Error 400 |
| Opus 5.5 | Adaptif | Adaptif | Error 400 | Error 400 | Error 400 |
| Sonnet 5.5 | Adaptif | Adaptif | Error 400 | Pemikiran di awal nonaktif pada effort `high` atau lebih rendah | Error 400 |
| Haiku 5.5 | Adaptif | Adaptif | Error 400 | Error 400 | Nonaktif pada effort `high` atau lebih rendah |
| Fable 5.2 | Adaptif | Adaptif | Error 400 | Error 400 | Error 400 |
| Mythos 5.2 | Adaptif | Adaptif | Error 400 | Error 400 | Error 400 |
| Fable 5.1 | Adaptif | Adaptif | Error 400 | Error 400 | Error 400 |
| Mythos 5.1 | Adaptif | Adaptif | Error 400 | Error 400 | Error 400 |
| Fable 5 | Adaptif | Adaptif | Error 400 | Error 400 | Error 400 |
| Mythos 5 | Adaptif | Adaptif | Error 400 | Error 400 | Error 400 |
| Opus 5 | Adaptif | Adaptif | Error 400 | Error 400 | Nonaktif pada effort `high` atau lebih rendah |
| Sonnet 5 | Adaptif | Adaptif | Error 400 | Error 400 | Nonaktif |
| Opus 4.8 | Nonaktif | Adaptif | Error 400 | Error 400 | Nonaktif |
| Opus 4.7 | Nonaktif | Adaptif | Error 400 | Error 400 | Nonaktif |
| Mythos Preview | Adaptif | Adaptif | Diperpanjang | Error 400 | Error 400 |
| Opus 4.6 | Nonaktif | Adaptif | Diperpanjang (usang) | Error 400 | Nonaktif |
| Sonnet 4.6 | Nonaktif | Adaptif | Diperpanjang (usang) | Error 400 | Nonaktif |
| Opus 4.5 | Nonaktif | Error 400 | Diperpanjang | Error 400 | Nonaktif |
| Sonnet 4.5 | Nonaktif | Error 400 | Diperpanjang | Error 400 | Nonaktif |
| Haiku 4.5 | Nonaktif | Error 400 | Diperpanjang | Error 400 | Nonaktif |

Dalam tabel, “pada effort `high` atau lebih rendah” berarti permintaan berfungsi pada effort `low`, `medium`, dan `high` serta mengembalikan error 400 pada `xhigh` atau `max`.

Pada Claude 5 dan model yang lebih baru serta Claude Mythos Preview, pemikiran sudah aktif, tetapi teksnya [disembunyikan secara default](https://platform.claude.com/docs/id/build-with-claude/thinking#controlling-thinking-display). Untuk melihat ringkasan, kirimkan `thinking: {type: "adaptive", display: "summarized"}`:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "thinking": {
        "type": "adaptive",
        "display": "summarized"
      },
      "messages": [
        {
          "role": "user",
          "content": "Plan a no-downtime move of a 2 TB orders table."
        }
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 16000 \
    --thinking '{type: adaptive, display: summarized}' \
    --message '{role: user, content: "Plan a no-downtime move of a 2 TB orders table."}'
  ```

  ```python Python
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

  for block in response.content:
      match block.type:
          case "thinking":
              print(f"\nThinking: {block.thinking}")
          case "text":
              print(f"\nResponse: {block.text}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    thinking: {
      type: "adaptive",
      display: "summarized"
    },
    messages: [
      {
        role: "user",
        content: "Plan a no-downtime move of a 2 TB orders table."
      }
    ]
  });

  for (const block of response.content) {
    switch (block.type) {
      case "thinking":
        console.log(`\nThinking: ${block.thinking}`);
        break;
      case "text":
        console.log(`\nResponse: ${block.text}`);
        break;
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive { Display = Display.Summarized },
      Messages = [
          new UserMessageParam { Content = "Plan a no-downtime move of a 2 TB orders table." }
      ]
  };

  var message = await client.Messages.Create(parameters);

  foreach (var block in message.Content)
  {
      if (block.TryPickThinking(out ThinkingBlock? thinking))
      {
          Console.WriteLine($"\nThinking: {thinking.Thinking}");
      }
      else if (block.TryPickText(out TextBlock? text))
      {
          Console.WriteLine($"\nResponse: {text.Text}");
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{
  			Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
  		},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Plan a no-downtime move of a 2 TB orders table.")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }

  for _, block := range response.Content {
  	switch v := block.AsAny().(type) {
  	case anthropic.ThinkingBlock:
  		fmt.Printf("\nThinking: %s", v.Thinking)
  	case anthropic.TextBlock:
  		fmt.Printf("\nResponse: %s", v.Text)
  	}
  }
  ```

  ```java Java
  import com.anthropic.models.messages.ThinkingConfigAdaptive;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(16000L)
          .thinking(ThinkingConfigAdaptive.builder()
              .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
              .build())
          .addUserMessage("Plan a no-downtime move of a 2 TB orders table.")
          .build();

      Message response = client.messages().create(params);

      response.content().forEach(block -> {
          block.thinking().ifPresent(thinkingBlock ->
              IO.println("\nThinking: " + thinkingBlock.thinking())
          );
          block.text().ifPresent(textBlock ->
              IO.println("\nResponse: " + textBlock.text())
          );
      });
  }
  ```

  ```php PHP
  use Anthropic\Messages\Model;
  use Anthropic\Messages\TextBlock;
  use Anthropic\Messages\ThinkingBlock;

  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 16000,
      messages: [
          [
              'role' => 'user',
              'content' => 'Plan a no-downtime move of a 2 TB orders table.'
          ]
      ],
      model: Model::CLAUDE_OPUS_5_6,
      thinking: ['type' => 'adaptive', 'display' => 'summarized'],
  );

  foreach ($message->content as $block) {
      switch (true) {
          case $block instanceof ThinkingBlock:
              echo "\nThinking: " . $block->thinking;
              break;
          case $block instanceof TextBlock:
              echo "\nResponse: " . $block->text;
              break;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16000,
    thinking: {
      type: "adaptive",
      # Hash biasa seperti ini menerima display:. Kelas bertipe ThinkingConfigAdaptive
      # menuliskannya display_ (garis bawah di akhir) agar tidak menutupi Kernel#display milik Ruby.
      # Permintaan tetap mengirimkan display.
      display: "summarized"
    },
    messages: [
      {
        role: "user",
        content: "Plan a no-downtime move of a 2 TB orders table."
      }
    ]
  )

  message.content.each do |block|
    case block
    when Anthropic::Models::ThinkingBlock
      puts "\nThinking: #{block.thinking}"
    when Anthropic::Models::TextBlock
      puts "\nResponse: #{block.text}"
    end
  end
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let question = MessageParam::user("Plan a no-downtime move of a 2 TB orders table.");
  let params = MessageCreateParams::new(Model::ClaudeOpus5_6, [question], 16_000)
      .thinking(ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized));
  let response = client.messages().create(params).await?;

  for block in &response.content {
      match block {
          ContentBlock::Thinking(block) => println!("\nThinking: {}", block.thinking),
          ContentBlock::Text(block) => println!("\nResponse: {}", block.text),
          _ => {}
      }
  }
  ```
</CodeGroup>

Claude mungkin melewatkan pemikiran pada permintaan sederhana. Ketika Claude berpikir, respons membawa ringkasannya, lalu jawabannya:

```text Output wrap
Thinking: I need to plan a zero-downtime move of the 2TB orders table, but the database and target aren't specified. I'll state my assumptions and lay out a plan with branches for the likely cases.

Response: # No-downtime move of a 2 TB orders table

I'm assuming Postgres or MySQL, moving the table to a new cluster, with live OLTP writes...
```

Token pemikiran dihitung terhadap `max_tokens`, jadi tetapkan nilainya cukup tinggi untuk menyisakan ruang bagi pemikiran dan teks respons. Lihat [Kontrol biaya](https://platform.claude.com/docs/id/build-with-claude/thinking-steering-and-cost#cost-control) di halaman pengarahan dan [Pemikiran dan jendela konteks](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-and-the-context-window).

Pada model-model berikut, pemikiran nonaktif hingga Anda mengaktifkannya:

* **Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, dan Claude Sonnet 4.6:** Kirimkan permintaan yang sama dengan [string model](https://platform.claude.com/docs/id/models/overview) Anda. `type: "adaptive"` di dalamnya mengaktifkan pemikiran.
* **Claude Opus 4.5, Claude Sonnet 4.5, Claude Haiku 4.5, dan Claude Opus 4.1:** Kirimkan `type: "enabled"` dan nilai `budget_tokens` (java, php: `budgetTokens`; csharp, go: `BudgetTokens`) sebagai gantinya. Model-model ini hanya mendukung pemikiran diperpanjang. Untuk mendapatkan pemikiran adaptif, [bermigrasilah ke model yang lebih baru](https://platform.claude.com/docs/id/about-claude/models/migration-guide).

### Menonaktifkan pemikiran

Anda tidak dapat menonaktifkan pemikiran pada banyak model, dan beberapa hanya mengizinkannya pada tingkat [effort](https://platform.claude.com/docs/id/build-with-claude/effort) tertentu. Temukan model Anda di [tabel per model](https://platform.claude.com/docs/id/build-with-claude/thinking#configuring-thinking), lalu gunakan pengaturan yang berlaku:

* **Jika pemikiran nonaktif secara default:** Hilangkan field `thinking` (csharp, go: `Thinking`).
* **Jika model menerima `"disabled"`:** Kirimkan `thinking: {type: "disabled"}`.
* **Jika model menerima `"between_tools"` (Claude Sonnet 5.5):** Kirimkan `thinking: {type: "between_tools"}`, pengaturan pemikiran terendah model tersebut. Pengaturan ini hanya menonaktifkan pemikiran di awal, berfungsi pada effort `high` atau lebih rendah, dan tidak menerima field lain.
* **Jika model menolak keduanya:** Pemikiran selalu aktif. Untuk mengurangi pemikiran, turunkan tingkat effort.

Contoh berikut menonaktifkan pemikiran pada Claude Sonnet 5:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-5",
      "max_tokens": 4096,
      "thinking": {"type": "disabled"},
      "messages": [
        {
          "role": "user",
          "content": "Summarize this article in one sentence."
        }
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-sonnet-5 \
    --max-tokens 4096 \
    --thinking '{type: disabled}' \
    --message '{role: user, content: "Summarize this article in one sentence."}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  response = client.messages.create(
      model="claude-sonnet-5",
      max_tokens=4096,
      thinking={"type": "disabled"},
      messages=[{"role": "user", "content": "Summarize this article in one sentence."}],
  )
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.messages.create({
    model: "claude-sonnet-5",
    max_tokens: 4096,
    thinking: { type: "disabled" },
    messages: [{ role: "user", content: "Summarize this article in one sentence." }]
  });
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5,
      MaxTokens = 4096,
      Thinking = new ThinkingConfigDisabled(),
      Messages = [new UserMessageParam { Content = "Summarize this article in one sentence." }]
  };

  var message = await client.Messages.Create(parameters);
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet5,
  	MaxTokens: 4096,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfDisabled: &anthropic.ThinkingConfigDisabledParam{},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Summarize this article in one sentence.")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.messages.ThinkingConfigDisabled;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_SONNET_5)
          .maxTokens(4096L)
          .thinking(ThinkingConfigDisabled.builder().build())
          .addUserMessage("Summarize this article in one sentence.")
          .build();

      Message response = client.messages().create(params);
  }
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 4096,
      messages: [
          [
              'role' => 'user',
              'content' => 'Summarize this article in one sentence.'
          ]
      ],
      model: Model::CLAUDE_SONNET_5,
      thinking: ['type' => 'disabled'],
  );
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_5,
    max_tokens: 4096,
    thinking: { type: "disabled" },
    messages: [
      {
        role: "user",
        content: "Summarize this article in one sentence."
      }
    ]
  )
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let question = MessageParam::user("Summarize this article in one sentence.");
  let params = MessageCreateParams::new(Model::ClaudeSonnet5, [question], 4096)
      .thinking(ThinkingConfigParam::disabled());
  let response = client.messages().create(params).await?;
  ```
</CodeGroup>

Menonaktifkan pemikiran mengubah apa yang dikembalikan beberapa model:

* **Claude Opus 5 dengan `"disabled"`:** Model sesekali dapat menulis pemanggilan alat sebagai teks biasa atau menyertakan tag XML internal dalam outputnya. Untuk mengurangi keduanya, lihat [Menjalankan dengan thinking dinonaktifkan](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5#running-with-thinking-disabled).
* **Claude Sonnet 5.5 dengan `"between_tools"`:** Model tetap mengembalikan ringkasan [pembaruan progres di antara pemanggilan alat](https://platform.claude.com/docs/id/build-with-claude/thinking#progress-updates). Untuk panduan prompting, lihat [Berjalan tanpa pemikiran di awal](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5#running-without-up-front-thinking).
* **Claude Haiku 5.5 dengan `"disabled"`:** Model dapat melewatkan pemanggilan alat yang dibutuhkannya ketika Anda juga [meminta output JSON](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5#json-output-with-your-own-tools). Coba [tingkat effort yang lebih rendah](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5#use-effort-to-control-thinking) sebelum Anda menonaktifkan pemikiran.

Dalam ketiga kasus tersebut, [perubahan effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message#errors) dapat mengembalikan error 400.

Untuk memeriksa dalam kode pengaturan mana yang diterima suatu model, baca `capabilities.thinking.types.disabled.supported` dan `capabilities.thinking.types.between_tools.supported` dari [Models API](https://platform.claude.com/docs/id/models/overview#using-the-models-api).

## Membaca output pemikiran

### Mengontrol tampilan pemikiran

Field `display` (ruby: `display_`; csharp, go: `Display`) mengontrol teks yang Anda terima dalam blok pemikiran. Tetapkan bersama `type: "adaptive"` atau `type: "enabled"`; hanya kedua tipe ini yang menerimanya.

| Nilai | Teks yang Anda terima | Gunakan untuk |
| ----- | ----- | ----- |
| `"summarized"` | [Ringkasan penalaran Claude](https://platform.claude.com/docs/id/build-with-claude/thinking#summarized-thinking) | Membaca atau menampilkan penalaran |
| `"omitted"` | Tidak ada | Hanya menampilkan jawaban |
| `"updates"` (beta) | Hanya [pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking#progress-updates) yang ditulis beberapa model | Menampilkan status di antara pemanggilan alat |
| `"titles"` (beta) | [Judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-titles) singkat, jika Anda melakukan streaming | Menampilkan status saat Claude berpikir |

Default-nya adalah `"omitted"` pada Claude 4.7 dan model yang lebih baru serta [Claude Mythos Preview](https://anthropic.com/glasswing). Pada Claude 4.6 dan model-model sebelumnya, default-nya adalah `"summarized"`. Nilai yang masih dalam tahap beta memerlukan header beta yang disebutkan di bagian yang ditautkan.

Dengan `"omitted"`, API tidak mengirimkan teks pemikiran, sehingga jawaban yang di-stream dimulai lebih cepat. Field `thinking` (csharp, go: `Thinking`) pada setiap blok bernilai kosong, dan `signature` (csharp, go: `Signature`)-nya tetap membawa [pemikiran lengkap yang terenkripsi](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-encryption):

```json Output
{
  "content": [
    {
      "type": "thinking",
      "thinking": "",
      "signature": "EosnCkYICxIMMb3LzNrMu..."
    },
    {
      "type": "text",
      "text": "The answer is 12,231."
    }
  ]
}
```

Aturan berikut berlaku apa pun nilai yang Anda tetapkan:

* **Penagihan:** Anda dikenakan biaya untuk token pemikiran secara penuh, sehingga jumlah token output yang ditagih tidak sama dengan teks yang Anda lihat. Menghilangkan teks mengurangi “latency” (latensi), bukan biaya.
* **Giliran berikutnya:** [Kirimkan kembali blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#preserving-thinking-blocks) tanpa diubah, bahkan yang kosong. API merekonstruksi pemikiran asli dari signature.
* **Mengubah nilai:** Anda dapat mengganti nilai di antara giliran. Signature-nya sama untuk semua nilai.

### Pemikiran yang diringkas

Untuk melihat ringkasan penalaran Claude, tetapkan `display: "summarized"` dan baca blok `thinking`. Tidak ada pengaturan display yang mengembalikan rantai pemikiran mentah. Pemikiran yang diringkas memberikan manfaat kecerdasan penuh dari pemikiran sekaligus mencegah penyalahgunaan.

Perhatikan hal-hal berikut saat bekerja dengan pemikiran yang diringkas:

* **Biaya:** Token ringkasan tidak ditagih. Token pemikiran lengkaplah yang ditagih.
* **Sumber:** Model yang berbeda menulis ringkasan, yang mempertahankan gagasan utama. Model pemikiran tidak menerimanya.
* **Waktu:** Bergantung pada model, ringkasan di-stream saat Claude berpikir atau [tiba setelah penalaran berakhir](https://platform.claude.com/docs/id/build-with-claude/thinking#summaries-that-dont-stream).
* **Detail:** Pada Claude 4.6 dan model-model sebelumnya, beberapa baris pertama lebih terperinci, yang membantu untuk rekayasa prompt. Claude Mythos Preview meringkas sejak token pertama, sehingga tidak memiliki pembukaan yang terperinci.

Jangan meminta Claude menempatkan penalaran internalnya dalam teks respons. Jika Anda melakukannya, [model dengan pengklasifikasi keamanan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#feature-availability) mana pun mungkin [menolak permintaan tersebut](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#refusal-response) dengan `stop_details.category: "reasoning_extraction"`. Untuk mengetahui apa yang sebaiknya diminta, lihat [Simpan penalaran di blok thinking](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#keep-reasoning-in-thinking-blocks).

<Note>
  Dalam kasus langka di mana Anda memerlukan akses ke output pemikiran lengkap, [hubungi tim penjualan Anthropic](mailto:sales@anthropic.com).
</Note>

### Streaming pemikiran

Pemikiran berfungsi dengan [streaming](https://platform.claude.com/docs/id/build-with-claude/streaming). Blok pemikiran di-stream sebagai event `thinking_delta` di dalam event `content_block_delta`, diikuti oleh satu event `signature_delta` tepat sebelum `content_block_stop` blok tersebut. Blok teks di-stream setelahnya seperti biasa.

<Frame>
  ![Stream pemikiran: blok terbuka, delta membawa teks hanya jika display mengembalikan teks, satu delta tanda tangan menutupnya, lalu teks](https://platform.claude.com/docs/id/images/how-thinking-streams.svg)

  * Event stream
    * Stream dibuka: message\_start
    * Blok pemikiran terbuka: content\_block\_start
      * Lalu, sesuai pengaturan display
        * display: "summarized"
          * Event thinking\_delta membawa ringkasan pemikiran
        * display: "omitted"
          * Event thinking\_delta tidak membawa teks
    * satu signature\_delta tiba, lalu content\_block\_stop menutupnya
    * Blok teks terbuka: content\_block\_start
    * Event text\_delta men-stream respons
    * Stream ditutup: message\_delta dengan alasan berhenti, lalu message\_stop
</Frame>

Contoh-contoh berikut men-stream respons dengan pemikiran adaptif, mencetak delta pemikiran dan teks saat tiba:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "stream": true,
      "thinking": {
        "type": "adaptive",
        "display": "summarized"
      },
      "messages": [
        {
          "role": "user",
          "content": "Plan a no-downtime move of a 2 TB orders table."
        }
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 16000 \
    --thinking '{type: adaptive, display: summarized}' \
    --message '{role: user, content: "Plan a no-downtime move of a 2 TB orders table."}' \
    --stream \
    --format jsonl
  ```

  ```python Python
  client = anthropic.Anthropic()

  with client.messages.stream(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive", "display": "summarized"},
      messages=[
          {
              "role": "user",
              "content": "Plan a no-downtime move of a 2 TB orders table.",
          }
      ],
  ) as stream:
      for event in stream:
          match event.type:
              case "content_block_start":
                  print(f"\nStarting {event.content_block.type} block...")
              case "content_block_delta":
                  delta = event.delta
                  match delta.type:
                      case "thinking_delta":
                          print(delta.thinking, end="", flush=True)
                      case "text_delta":
                          print(delta.text, end="", flush=True)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const stream = client.messages.stream({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive", display: "summarized" },
    messages: [{ role: "user", content: "Plan a no-downtime move of a 2 TB orders table." }]
  });

  for await (const event of stream) {
    switch (event.type) {
      case "content_block_start":
        console.log(`\nStarting ${event.content_block.type} block...`);
        break;
      case "content_block_delta":
        switch (event.delta.type) {
          case "thinking_delta":
            process.stdout.write(event.delta.thinking);
            break;
          case "text_delta":
            process.stdout.write(event.delta.text);
            break;
        }
        break;
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive { Display = Display.Summarized },
      Messages = [new UserMessageParam { Content = "Plan a no-downtime move of a 2 TB orders table." }]
  };

  await foreach (var rawEvent in client.Messages.CreateStreaming(parameters))
  {
      if (rawEvent.TryPickContentBlockStart(out var start))
      {
          Console.WriteLine($"\nStarting {start.ContentBlock.Type.Raw()} block...");
      }
      else if (rawEvent.TryPickContentBlockDelta(out var delta))
      {
          if (delta.Delta.TryPickThinking(out var thinkingDelta))
          {
              Console.Write(thinkingDelta.Thinking);
          }
          else if (delta.Delta.TryPickText(out var textDelta))
          {
              Console.Write(textDelta.Text);
          }
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  stream := client.Messages.NewStreaming(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{
  			Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
  		},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Plan a no-downtime move of a 2 TB orders table.")),
  	},
  })

  for stream.Next() {
  	event := stream.Current()
  	switch eventVariant := event.AsAny().(type) {
  	case anthropic.ContentBlockStartEvent:
  		fmt.Printf("\nStarting %s block...\n", eventVariant.ContentBlock.Type)
  	case anthropic.ContentBlockDeltaEvent:
  		switch deltaVariant := eventVariant.Delta.AsAny().(type) {
  		case anthropic.ThinkingDelta:
  			fmt.Print(deltaVariant.Thinking)
  		case anthropic.TextDelta:
  			fmt.Print(deltaVariant.Text)
  		}
  	}
  }
  if err := stream.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.messages.ThinkingConfigAdaptive;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(16000L)
          .thinking(ThinkingConfigAdaptive.builder()
              .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
              .build())
          .addUserMessage("Plan a no-downtime move of a 2 TB orders table.")
          .build();

      try (var streamResponse = client.messages().createStreaming(params)) {
          streamResponse.stream().forEach(event -> {
              switch (event.type().value()) {
                  case CONTENT_BLOCK_START -> {
                      var startEvent = event.asContentBlockStart();
                      var block = startEvent.contentBlock();
                      switch (block.type().value()) {
                          case THINKING -> IO.println("\nStarting thinking block...");
                          case TEXT -> IO.println("\nStarting text block...");
                      }
                  }
                  case CONTENT_BLOCK_DELTA -> {
                      var deltaEvent = event.asContentBlockDelta();
                      deltaEvent.delta().thinking().ifPresent(thinkingDelta ->
                          IO.print(thinkingDelta.thinking())
                      );
                      deltaEvent.delta().text().ifPresent(textDelta ->
                          IO.print(textDelta.text())
                      );
                  }
              }
          });
      }
  }
  ```

  ```php PHP
  use Anthropic\Messages\Model;
  use Anthropic\Messages\RawContentBlockDeltaEvent;
  use Anthropic\Messages\RawContentBlockStartEvent;
  use Anthropic\Messages\TextDelta;
  use Anthropic\Messages\ThinkingDelta;

  $client = new Client();

  $stream = $client->messages->createStream(
      maxTokens: 16000,
      messages: [
          ['role' => 'user', 'content' => 'Plan a no-downtime move of a 2 TB orders table.']
      ],
      model: Model::CLAUDE_OPUS_5_6,
      thinking: ['type' => 'adaptive', 'display' => 'summarized'],
  );

  foreach ($stream as $event) {
      switch (true) {
          case $event instanceof RawContentBlockStartEvent:
              echo "\nStarting {$event->contentBlock->type} block...\n";
              break;
          case $event instanceof RawContentBlockDeltaEvent:
              switch (true) {
                  case $event->delta instanceof ThinkingDelta:
                      echo $event->delta->thinking;
                      break;
                  case $event->delta instanceof TextDelta:
                      echo $event->delta->text;
                      break;
              }
              break;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  stream = client.messages.stream(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16000,
    # Hash biasa seperti ini menggunakan display:. Kelas bertipe ThinkingConfigAdaptive
    # menuliskannya display_ (garis bawah di akhir) agar tidak membayangi Kernel#display milik Ruby.
    # Permintaan tetap mengirim display.
    thinking: { type: "adaptive", display: "summarized" },
    messages: [
      { role: "user", content: "Plan a no-downtime move of a 2 TB orders table." }
    ]
  )

  stream.each do |event|
    case event
    when Anthropic::Streaming::ThinkingEvent
      print event.thinking
    when Anthropic::Streaming::TextEvent
      print event.text
    end
  end
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let question = MessageParam::user("Plan a no-downtime move of a 2 TB orders table.");
  let params = MessageCreateParams::new(Model::ClaudeOpus5_6, [question], 16_000)
      .thinking(ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized));

  let mut stream = client.messages().create_stream(params).await?;
  while let Some(event) = stream.try_next().await? {
      match event {
          MessageStreamEvent::ContentBlockStart(event) => {
              println!("\nStarting {} block...", event.content_block.kind());
          }
          MessageStreamEvent::ContentBlockDelta(event) => match event.delta {
              ContentBlockDelta::Thinking(delta) => print!("{}", delta.thinking),
              ContentBlockDelta::Text(delta) => print!("{}", delta.text),
              _ => {}
          },
          _ => {}
      }
      stdout().flush()?;
  }
  ```
</CodeGroup>

Untuk menyusun kembali blok pemikiran lengkap beserta signature-nya setelah streaming, gunakan helper akumulasi pesan dari SDK Anda, `stream.get_final_message()` (typescript: `stream.finalMessage()`; ruby: `stream.accumulated_message`; csharp: `.Aggregate()`; go: `message.Accumulate(event)`; java, php: `MessageAccumulator`; rust: `.accumulate()`), alih-alih menggabungkan delta sendiri.

<Accordion title="Jejak event streaming lengkap">
  ```sse Output
  event: message_start
  data: {"type": "message_start", "message": {"id": "msg_01...", "type": "message", "role": "assistant", "content": [], "model": "claude-opus-5-6", "stop_reason": null, "stop_sequence": null}}

  event: content_block_start
  data: {"type": "content_block_start", "index": 0, "content_block": {"type": "thinking", "thinking": "", "signature": ""}}

  event: content_block_delta
  data: {"type": "content_block_delta", "index": 0, "delta": {"type": "thinking_delta", "thinking": "I need to plan a zero-downtime move of the 2TB orders table, but the database and target aren't specified. I'll state my assumptions and lay out a plan with branches for the likely cases."}}

  // Any additional thinking deltas...

  event: content_block_delta
  data: {"type": "content_block_delta", "index": 0, "delta": {"type": "signature_delta", "signature": "EqQBCgIYAhIM1gbcDa9GJwZA2b..."}}

  event: content_block_stop
  data: {"type": "content_block_stop", "index": 0}

  event: content_block_start
  data: {"type": "content_block_start", "index": 1, "content_block": {"type": "text", "text": ""}}

  event: content_block_delta
  data: {"type": "content_block_delta", "index": 1, "delta": {"type": "text_delta", "text": "# No-downtime move of a 2 TB orders table"}}

  // Additional text deltas...

  event: content_block_stop
  data: {"type": "content_block_stop", "index": 1}

  event: message_delta
  data: {"type": "message_delta", "delta": {"stop_reason": "end_turn", "stop_sequence": null}}

  event: message_stop
  data: {"type": "message_stop"}
  ```
</Accordion>

Dengan `display: "summarized"`, seperti pada contoh-contoh sebelumnya, event `thinking_delta` membawa ringkasannya. Pada Claude Opus 5.6 dan Claude Sonnet 5.6, ringkasan [tiba setelah penalaran berakhir](https://platform.claude.com/docs/id/build-with-claude/thinking#summaries-that-dont-stream). Pada model lain, ringkasan di-stream saat Claude berpikir.

Dengan `display: "omitted"`, blok memiliki satu atau lebih event `thinking_delta` kosong, lalu `signature_delta`-nya. Teks mulai di-stream segera setelah blok ditutup:

```sse Output wrap
event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"thinking","thinking":"","signature":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"signature_delta","signature":"EosnCkYICxIMMb3LzNrMu..."}}

event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: content_block_start
data: {"type":"content_block_start","index":1,"content_block":{"type":"text","text":""}}
```

Dengan `display: "updates"` (dalam tahap beta), blok penalaran di-stream seperti di bawah `"omitted"`. Setiap [blok pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking#progress-updates) men-stream teksnya sebagai event `thinking_delta` sebelum blok `tool_use` yang diperkenalkannya. Jeda beberapa detik sebelum blok pembaruan progres terbuka adalah hal yang normal:

```sse Output wrap
event: content_block_start
data: {"type":"content_block_start","index":1,"content_block":{"type":"thinking","thinking":"","signature":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"thinking_delta","thinking":"Confirmed the retry path never refreshes the expired token. Editing auth.py to add the refresh call."}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"signature_delta","signature":"Es8CCkYICxIM..."}}

event: content_block_stop
data: {"type":"content_block_stop","index":1}

event: content_block_start
data: {"type":"content_block_start","index":2,"content_block":{"type":"tool_use","id":"toolu_01D7FLrfh4GYq7yT1ULFeyMV","name":"edit_file","input":{}}}
```

Di bawah `"updates"`, perlakukan sebuah blok sebagai pembaruan progres segera setelah salah satu event `thinking_delta`-nya membawa teks yang tidak kosong.

Dengan `display: "titles"` (dalam tahap beta), setiap event `thinking_delta` yang membawa teks adalah satu [judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-titles).

API men-stream konten dalam batch, sehingga teks dapat tiba setelah jeda dan dalam potongan yang tidak merata, terutama dalam blok pemikiran. Untuk mekanisme streaming secara umum, lihat [Streaming pesan](https://platform.claude.com/docs/id/build-with-claude/streaming).

### Ringkasan yang tidak di-stream

Pada Claude Opus 5.6 dan Claude Sonnet 5.6, ringkasan setiap blok `thinking` tiba setelah penalaran dalam blok tersebut berakhir. Tidak ada pengaturan permintaan yang membuatnya di-stream saat Claude berpikir.

Jika Anda melakukan streaming dengan `display: "summarized"`, akan ada jeda tanpa teks, lalu ringkasan dalam event `thinking_delta`. Sisa respons di-stream seperti biasa, termasuk [pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking#progress-updates).

#### Menampilkan progres saat Claude berpikir

Untuk menampilkan apa yang sedang dikerjakan Claude, minta [judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-titles) sebagai pengganti ringkasan.

Untuk menampilkan seberapa banyak Claude telah berpikir sejauh ini, stream perkiraan jumlah token (dalam tahap beta). Kirimkan header beta `thinking-token-count-2026-05-13` ([cara mengirimkannya di platform cloud](https://platform.claude.com/docs/id/api/beta-headers#beta-features-on-other-platforms)). Header ini menambahkan field `estimated_tokens` ke event `thinking_delta`:

```sse Output wrap
event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"","estimated_tokens":150}}
```

Setiap nilai adalah perkiraan jumlah token penalaran sejak perkiraan terakhir, atau `null` jika event tidak memiliki perkiraan. Jumlahkan nilai-nilainya untuk mendapatkan total berjalan. Untuk token yang ditagih, baca `usage` (csharp, go: `Usage`) sebagai gantinya. Jika Anda menyusun blok dari stream sendiri, perhitungkan event-event ini dalam blok `redacted_thinking`, yang tidak memiliki field teks.

Perkiraan tiba pada interval yang tidak teratur, sehingga jeda tidak berarti respons macet. Pada Claude Opus 5.6 dan Claude Sonnet 5.6, Anda mendapatkannya dengan pengaturan display apa pun. Pada model lain, Anda mendapatkannya dengan pengaturan apa pun kecuali `"summarized"`.

#### Menghindari timeout saat Claude berpikir

Saat Claude berpikir, API menjaga stream tetap terbuka dengan event yang tidak membawa teks, seperti event `thinking_delta` kosong. Jika klien atau proxy Anda mengalami timeout saat menunggu teks, atur ulang timer-nya pada setiap event atau naikkan timeout-nya.

Jika Anda menggunakan gateway LiteLLM, rute format OpenAI-nya, seperti `/chat/completions`, membuang event kosong tersebut. Pemikiran yang panjang kemudian dapat menyebabkan timeout, bahkan jika Anda tidak pernah menampilkan ringkasan. Untuk menghindarinya, lakukan salah satu hal berikut:

* Naikkan timeout klien Anda.
* Gunakan rute `/v1/messages` dari LiteLLM.
* Pada proxy LiteLLM, tetapkan `sse_keepalive_ping_interval_seconds` ke `15` di bawah `litellm_settings` dalam file konfigurasinya.

#### Menangani ringkasan yang hilang

[Ringkasan yang tidak di-stream](https://platform.claude.com/docs/id/build-with-claude/thinking#summaries-that-dont-stream) tiba setelah penalaran berakhir. Jika penolakan, error, atau batas seperti `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) memotong penalaran, blok tersebut tidak memiliki ringkasan. Hal ini berlaku untuk permintaan streaming maupun non-streaming. Untuk menangani kasus-kasus tersebut, lihat [Alasan berhenti dan fallback](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons) dan [Event error](https://platform.claude.com/docs/id/build-with-claude/streaming#error-events).

Ringkasan juga dapat hilang dari respons yang berakhir secara normal, jadi selalu perhitungkan field `thinking` (csharp, go: `Thinking`) yang kosong. Jika blok memiliki signature, [kirimkan kembali](https://platform.claude.com/docs/id/build-with-claude/thinking#preserving-thinking-blocks) seperti biasa.

### Judul pemikiran

Judul pemikiran adalah baris status singkat yang menyatakan apa yang sedang dikerjakan Claude. Judul di-stream saat Claude berpikir, sehingga antarmuka Anda dapat menampilkan progres selama penalaran yang panjang. Sebuah permintaan mendapatkan judul atau [pemikiran yang diringkas](https://platform.claude.com/docs/id/build-with-claude/thinking#summarized-thinking), bukan keduanya.

Judul tersedia dalam tahap beta pada Claude 4 dan model yang lebih baru, dengan [mode pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#configuring-thinking) mana pun. Untuk menerimanya, stream permintaan dengan `display: "titles"` dan header beta `thinking-display-titles-2026-12-01`:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: thinking-display-titles-2026-12-01" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "stream": true,
      "thinking": {
        "type": "adaptive",
        "display": "titles"
      },
      "messages": [
        {
          "role": "user",
          "content": "In five steps, plan a no-downtime move of a 2 TB orders table."
        }
      ]
    }'
  ```

  ```bash CLI
  ant beta:messages create \
    --beta thinking-display-titles-2026-12-01 \
    --model claude-opus-5-6 \
    --max-tokens 16000 \
    --thinking '{type: adaptive, display: titles}' \
    --message '{role: user, content: "In five steps, plan a no-downtime move of a 2 TB orders table."}' \
    --stream \
    --format jsonl
  ```

  ```python Python
  client = anthropic.Anthropic()

  with client.beta.messages.stream(
      model="claude-opus-5-6",
      max_tokens=16000,
      betas=["thinking-display-titles-2026-12-01"],
      thinking={"type": "adaptive", "display": "titles"},
      messages=[
          {
              "role": "user",
              "content": "In five steps, plan a no-downtime move of a 2 TB orders table.",
          }
      ],
  ) as stream:
      for event in stream:
          match event.type:
              case "thinking":
                  print(event.thinking, end="", flush=True)
              case "text":
                  print(event.text, end="", flush=True)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const stream = client.beta.messages.stream({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    betas: ["thinking-display-titles-2026-12-01"],
    thinking: { type: "adaptive", display: "titles" },
    messages: [
      { role: "user", content: "In five steps, plan a no-downtime move of a 2 TB orders table." }
    ]
  });

  stream.on("thinking", (title) => process.stdout.write(title));
  stream.on("text", (text) => process.stdout.write(text));
  await stream.done();
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Messages;
  using Model = Anthropic.Models.Messages.Model;

  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Betas = ["thinking-display-titles-2026-12-01"],
      Thinking = new BetaThinkingConfigAdaptive { Display = Display.Titles },
      Messages = [new BetaUserMessageParam { Content = "In five steps, plan a no-downtime move of a 2 TB orders table." }]
  };

  await foreach (var rawEvent in client.Beta.Messages.CreateStreaming(parameters))
  {
      if (rawEvent.TryPickContentBlockDelta(out var delta))
      {
          if (delta.Delta.TryPickThinking(out var thinkingDelta))
          {
              Console.Write(thinkingDelta.Thinking);
          }
          else if (delta.Delta.TryPickText(out var textDelta))
          {
              Console.Write(textDelta.Text);
          }
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  stream := client.Beta.Messages.NewStreaming(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Betas:     []anthropic.AnthropicBeta{"thinking-display-titles-2026-12-01"},
  	Thinking: anthropic.BetaThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.BetaThinkingConfigAdaptiveParam{
  			Display: anthropic.BetaThinkingConfigAdaptiveDisplayTitles,
  		},
  	},
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("In five steps, plan a no-downtime move of a 2 TB orders table.")),
  	},
  })

  for stream.Next() {
  	if event, ok := stream.Current().AsAny().(anthropic.BetaRawContentBlockDeltaEvent); ok {
  		switch delta := event.Delta.AsAny().(type) {
  		case anthropic.BetaThinkingDelta:
  			fmt.Print(delta.Thinking)
  		case anthropic.BetaTextDelta:
  			fmt.Print(delta.Text)
  		}
  	}
  }
  if err := stream.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.messages.BetaThinkingConfigAdaptive;
  import com.anthropic.models.beta.messages.MessageCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(16000L)
          .addBeta("thinking-display-titles-2026-12-01")
          .thinking(BetaThinkingConfigAdaptive.builder()
              .display(BetaThinkingConfigAdaptive.Display.TITLES)
              .build())
          .addUserMessage("In five steps, plan a no-downtime move of a 2 TB orders table.")
          .build();

      try (var streamResponse = client.beta().messages().createStreaming(params)) {
          streamResponse.stream()
              .flatMap(event -> event.contentBlockDelta().stream())
              .forEach(event -> {
                  event.delta().thinking().ifPresent(delta -> IO.print(delta.thinking()));
                  event.delta().text().ifPresent(delta -> IO.print(delta.text()));
              });
      }
  }
  ```

  ```php PHP
  use Anthropic\Beta\Messages\BetaRawContentBlockDeltaEvent;
  use Anthropic\Beta\Messages\BetaTextDelta;
  use Anthropic\Beta\Messages\BetaThinkingDelta;
  use Anthropic\Messages\Model;

  $client = new Client();

  $stream = $client->beta->messages->createStream(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      betas: ['thinking-display-titles-2026-12-01'],
      thinking: ['type' => 'adaptive', 'display' => 'titles'],
      messages: [
          ['role' => 'user', 'content' => 'In five steps, plan a no-downtime move of a 2 TB orders table.']
      ],
  );

  foreach ($stream as $event) {
      if ($event instanceof BetaRawContentBlockDeltaEvent) {
          echo match (true) {
              $event->delta instanceof BetaThinkingDelta => $event->delta->thinking,
              $event->delta instanceof BetaTextDelta => $event->delta->text,
              default => '',
          };
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  stream = client.beta.messages.stream(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16000,
    betas: ["thinking-display-titles-2026-12-01"],
    thinking: { type: "adaptive", display: "titles" },
    messages: [
      { role: "user", content: "In five steps, plan a no-downtime move of a 2 TB orders table." }
    ]
  )

  stream.each do |event|
    case event
    when Anthropic::Streaming::ThinkingEvent
      print event.thinking
    when Anthropic::Streaming::TextEvent
      print event.text
    end
  end
  ```

  ```rust Rust
  use std::io::{Write, stdout};

  use anthropic::{
      Client,
      types::{
          beta::{
              AnthropicBeta,
              messages::{
                  BetaContentBlockDelta, BetaMessageParam, BetaMessageStreamEvent,
                  BetaThinkingConfigAdaptive, BetaThinkingDisplayMode, MessageCreateParams,
              },
          },
          messages::Model,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let question =
          BetaMessageParam::user("In five steps, plan a no-downtime move of a 2 TB orders table.");
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(16_000)
          .messages([question])
          .add_beta(AnthropicBeta::ThinkingDisplayTitles2026_12_01)
          .thinking(BetaThinkingConfigAdaptive::new().display(BetaThinkingDisplayMode::Titles))
          .build();

      let mut stream = client.beta().messages().create_stream(params).await?;
      while let Some(event) = stream.try_next().await? {
          if let BetaMessageStreamEvent::ContentBlockDelta(event) = event {
              match event.delta {
                  BetaContentBlockDelta::Thinking(delta) => print!("{}", delta.thinking),
                  BetaContentBlockDelta::Text(delta) => print!("{}", delta.text),
                  _ => {}
              }
              stdout().flush()?;
          }
      }
      Ok(())
  }
  ```
</CodeGroup>

Setiap judul tiba sebagai event `thinking_delta` tersendiri dan diakhiri dengan baris baru. Tampilkan judul terbaru, dan lewati event yang string `thinking`-nya kosong:

```sse Output wrap
event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"Outlining the provisioning and replication setup step.\n"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"Outlining the bulk copy and change capture step.\n"}}
```

Tangani judul sebagai berikut:

* **Tampilkan indikator Anda sendiri hingga judul tiba:** Sebuah blok dapat memiliki beberapa judul atau tidak sama sekali.
* **Jangan anggap jeda sebagai tanda respons macet:** Judul dapat berhenti sebelum penalaran berakhir. Untuk terus menampilkan progres, tambahkan [perkiraan jumlah token](https://platform.claude.com/docs/id/build-with-claude/thinking#showing-progress) ke stream yang sama.
* **Jangan mem-parse judul:** Kata-kata, jumlah, dan bahasanya dapat berubah.
* **Kirimkan kembali blok tanpa diubah:** Blok tersebut berfungsi seperti blok `thinking` lainnya, dan Anda dikenakan biaya untuk token pemikiran secara penuh.

Jika suatu permintaan tidak dapat memperoleh judul, misalnya ketika tidak melakukan streaming, API memperlakukan `"titles"` sebagai `"omitted"`.

Tanpa header beta-nya, `"titles"` mengembalikan error 400. Untuk mengirimkan header tersebut di platform cloud, lihat [Fitur beta di platform lain](https://platform.claude.com/docs/id/api/beta-headers#beta-features-on-other-platforms). Pada endpoint `bedrock-runtime` Amazon Bedrock, Claude 4.6 dan model-model sebelumnya mungkin menolak header tersebut dengan error 400. Jika demikian, hilangkan header tersebut dan gunakan pengaturan display lain.

Judul tidak memenuhi syarat untuk [kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness). Jika organisasi Anda mengaktifkan HIPAA, setiap permintaan yang mengirimkan header beta judul mengembalikan error 400. Hilangkan header tersebut, dan gunakan pengaturan display selain `"titles"`.

## Pemikiran dan effort

Parameter `thinking` mengontrol apakah Claude berpikir dalam [blok thinking](https://platform.claude.com/docs/id/build-with-claude/thinking) sebelum menjawab; parameter `effort` mengontrol seberapa banyak upaya yang Claude curahkan untuk keseluruhan respons, yang dalam mode adaptif mencakup seberapa sering dan seberapa dalam Claude berpikir. Jangan berikan `adaptive` sebagai nilai `effort`: `adaptive` adalah mode berpikir, bukan tingkat upaya.

Pilih kontrol yang sesuai dengan tujuan Anda:

* **Biaya atau latensi lebih rendah:** Turunkan tingkat effort terlebih dahulu. Ini mengecilkan seluruh respons, termasuk pemikiran.
* **Mendapatkan pemikiran yang lebih sering atau lebih dalam:** Naikkan tingkat effort, atau lihat [Mengarahkan seberapa sering Claude berpikir](https://platform.claude.com/docs/id/build-with-claude/thinking-steering-and-cost#tuning-thinking-behavior).
* **Melewatkan pemikiran:** [Nonaktifkan pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#turning-thinking-off). Jika model Anda tidak mengizinkannya, turunkan tingkat effort.
* **Membatasi output setiap permintaan:** Tetapkan `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`), yang merupakan batas yang ketat. Effort adalah panduan yang lunak.

Untuk memilih tingkat, bandingkan [bagaimana setiap tingkat memengaruhi pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking-steering-and-cost#effort-levels). Halaman [Effort](https://platform.claude.com/docs/id/build-with-claude/effort) mencantumkan tingkat yang didukung setiap model. Di antara model yang hanya memiliki pemikiran diperpanjang, hanya Claude Opus 4.5 yang mendukung effort, yang [bekerja bersama anggaran pemikiran](https://platform.claude.com/docs/id/build-with-claude/extended-thinking#budget-rules-and-tuning).

## Pemikiran dengan penggunaan alat

Pemikiran berfungsi bersama [“tool use” (penggunaan alat)](https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview), memungkinkan Claude bernalar dalam pemilihan alat dan memproses hasil alat. Dua batasan berlaku:

1. **Pilihan alat:** Gunakan `tool_choice: {"type": "auto"}` (default) atau `tool_choice: {"type": "none"}`. Memaksa penggunaan alat akan mengembalikan error atau melewatkan pemikiran, bergantung pada model dan mode pemikiran. Lihat [Prefill respons dan penggunaan alat paksa](https://platform.claude.com/docs/id/build-with-claude/thinking#response-prefill-and-forced-tool-use).
2. **Mempertahankan blok pemikiran:** Saat Anda mengembalikan hasil alat, Anda harus mengirimkan kembali blok pemikiran dari pesan asisten ke API, lengkap dan tanpa diubah. Lihat [Mempertahankan blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#preserving-thinking-blocks).

**Loop penggunaan alat adalah satu giliran asisten.** Dari sudut pandang model, giliran asisten hanya berakhir ketika Claude menyelesaikan respons lengkapnya, yang mungkin mencakup beberapa pemanggilan alat dan hasilnya. Seluruh urutan ini adalah satu giliran asisten:

```text wrap
User: "What's the weather in Paris?"
Assistant: [thinking] + [tool_use: get_weather]
User: [tool_result: "20°C, sunny"]
Assistant: [text: "The weather in Paris is 20°C and sunny"]
```

**Aktifkan atau nonaktifkan pemikiran di antara giliran, bukan di dalamnya.** Pemikiran tetap aktif atau nonaktif, dan dalam satu mode, selama seluruh giliran. Selesaikan giliran asisten, lalu ubah konfigurasi pemikiran untuk giliran berikutnya:

```text wrap
User: "What's the weather?"
Assistant: [tool_use] (thinking disabled)
User: [tool_result]
Assistant: [text: "It's sunny"]
User: "What about tomorrow?"
Assistant: [thinking] + [text: "..."] (thinking enabled - new turn)
```

Mengaktifkan atau menonaktifkan pemikiran, atau mengubah modenya, membatalkan caching prompt. Lihat [Pemikiran dan caching prompt](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-and-prompt-caching).

**Konflik di tengah giliran ditangani dengan baik.** Jika Anda mengaktifkan atau menonaktifkan pemikiran di tengah giliran, misalnya antara pemanggilan alat dan hasilnya, API menonaktifkan pemikiran untuk permintaan tersebut dan tidak mengembalikan error. Untuk memastikan bahwa pemikiran aktif, periksa keberadaan blok `thinking` dalam respons.

API juga mungkin menghapus blok pemikiran atau menonaktifkan pemikiran jika riwayat percakapan tidak sesuai dengan mode pemikiran. Dengan pemikiran diperpanjang, giliran asisten terakhir harus dimulai dengan blok pemikiran. Dengan pemikiran adaptif, tidak ada giliran yang perlu dimulai dengan blok pemikiran.

### Mempertahankan blok pemikiran

Ketika Claude memanggil alat, ia menjeda penyusunan responsnya untuk menunggu informasi eksternal. Ketika Anda mengembalikan hasil alat, Claude melanjutkan penyusunan respons yang sama, sehingga penalaran sebelumnya harus tetap ada. Kirimkan kembali setiap blok `thinking` ke API secara lengkap dan tanpa diubah, bersama blok `tool_use` yang menyertainya. Hal ini penting karena dua alasan:

1. **Kesinambungan penalaran:** blok pemikiran menangkap penalaran langkah demi langkah yang mengarah ke permintaan alat. Menyertakannya memungkinkan Claude melanjutkan penalaran dari titik terakhirnya.
2. **Pemeliharaan konteks:** hasil alat muncul sebagai pesan pengguna dalam struktur API, tetapi merupakan bagian dari satu alur penalaran yang berkesinambungan. Mempertahankan blok pemikiran menjaga alur tersebut di seluruh pemanggilan API.

Singkatnya:

* **Wajib:** dalam giliran penggunaan alat, kirimkan kembali blok pemikiran.
* **Disarankan:** di seluruh giliran, kirimkan kembali semuanya.
* **Diizinkan:** di luar penggunaan alat, hilangkan pemikiran dari giliran sebelumnya, tetapi jangan hilangkan blok yang berada di antara dua blok yang Anda pertahankan.

Anda tidak perlu memangkas pemikiran lama sendiri. Kirimkan kembali semua blok pemikiran dalam percakapan multi-giliran, dan API secara otomatis menyaringnya, mempertahankan blok yang diperlukan untuk menjaga penalaran model, dan hanya menagih token input untuk blok yang benar-benar ditampilkan kepada Claude. Blok giliran sebelumnya mana yang dipertahankan bergantung pada model. Lihat [Preservasi blok pemikiran berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-block-preservation-by-model). Untuk mengganti default, gunakan [strategi context-editing `clear_thinking_20251015`](https://platform.claude.com/docs/id/build-with-claude/context-editing#thinking-block-clearing).

Dalam pesan asisten terbaru, urutan blok `thinking` yang berurutan harus sesuai dengan yang dihasilkan model dalam permintaan asli: Anda tidak dapat menyusun ulang, mengedit, atau menghilangkan sebagian darinya. Ini termasuk [blok `redacted_thinking`](https://platform.claude.com/docs/id/build-with-claude/thinking#redacted-thinking-blocks).

<Note>
  Blok pemikiran yang dimodifikasi ditolak dengan error 400. Lihat [Error 400 menyatakan blok pemikiran tidak dapat dimodifikasi](https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting#error-thinking-blocks-modified) untuk pesan yang tepat dan perbaikannya. Satu-satunya pengecualian: teks yang ditempatkan di field `thinking` kosong dari blok yang [dihilangkan](https://platform.claude.com/docs/id/build-with-claude/thinking#controlling-thinking-display) diabaikan alih-alih ditolak.
</Note>

Untuk contoh lengkap dengan kode di setiap SDK, lihat [Panduan bolak-balik penggunaan alat dua giliran](https://platform.claude.com/docs/id/build-with-claude/thinking-tool-workflows#two-turn-tool-use-round-trip). Contoh tersebut mendefinisikan alat, menerima respons pemikiran-plus-penggunaan-alat, dan mengembalikan giliran asisten bersama hasil alat.

### Pemikiran berselang

“Interleaved thinking” (pemikiran berselang) memungkinkan Claude berpikir di antara pemanggilan alat, sehingga dapat bernalar tentang setiap hasil sebelum menentukan apa yang harus dilakukan selanjutnya. Claude dapat merangkai pemanggilan alat tanpanya: pemikiran berselang mengubah di mana blok pemikiran muncul, bukan apakah pemanggilan dapat dirangkai.

Dengan [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking#configuring-thinking), pemikiran berselang berlangsung otomatis. Pada model-model berikut, penalaran di antara pemanggilan alat selalu muncul dalam blok pemikiran:

* Claude Fable 5.2, Claude Fable 5.1, dan Claude Fable 5
* Claude Mythos 5.2, Claude Mythos 5.1, Claude Mythos 5, dan Claude Mythos Preview
* Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, dan Claude Opus 4.7
* Claude Sonnet 5.6 dan Claude Sonnet 5.5

Pada model yang menggunakan pemikiran diperpanjang manual, pemikiran berselang memerlukan header beta dan mengubah cara anggaran pemikiran dihitung. [Pemikiran berselang-seling dalam mode manual](https://platform.claude.com/docs/id/build-with-claude/extended-thinking#interleaved-thinking) membahas aturan per model dan perilaku header khusus platform.

Dengan pemikiran berselang, alokasi pemikiran dapat mencakup seluruh giliran asisten, bukan hanya satu respons. Pemikiran berselang hanya didukung untuk [alat yang digunakan melalui Messages API](https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview).

Untuk perbandingan lengkap yang menunjukkan apa yang diubah pemikiran berselang dalam alur kerja dua alat, lihat [Bagaimana pemikiran berselang mengubah alur](https://platform.claude.com/docs/id/build-with-claude/thinking-tool-workflows#how-interleaved-thinking-changes-the-flow).

### Pembaruan progres di antara pemanggilan alat

Pembaruan progres adalah catatan untuk orang yang mengamati agen, terpisah dari penalaran model. Catatan ini menyatakan apa yang baru saja ditemukan model dan apa yang akan dilakukannya selanjutnya. Model-model berikut dapat menulis pembaruan progres di antara pemanggilan alat:

* Claude Fable 5.2, Claude Fable 5.1, dan Claude Fable 5
* Claude Mythos 5.2 dan Claude Mythos 5.1
* Claude Opus 5.6 dan Claude Opus 5.5
* Claude Sonnet 5.6 dan Claude Sonnet 5.5

Setiap pembaruan dikembalikan sebagai blok `thinking` tersendiri yang bertanda tangan, tepat sebelum blok `tool_use` atau `server_tool_use` yang diperkenalkannya. Pembaruan yang singkat dapat dikembalikan sebagai blok `text`. Isi blok pembaruan progres bergantung pada [pengaturan display](https://platform.claude.com/docs/id/build-with-claude/thinking#controlling-thinking-display):

| `display` | Blok penalaran | Blok pembaruan progres |
| ----- | ----- | ----- |
| `"omitted"` (default pada model-model ini) | Field `thinking` kosong | Field `thinking` kosong |
| `"updates"` (beta) | Field `thinking` kosong | Teks ringkasan |
| `"summarized"` | Teks ringkasan | Teks ringkasan, tidak dapat dibedakan dari blok penalaran |
| `"titles"` (beta) | Nol atau lebih [judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-titles) | Paling banyak satu judul |

Untuk menampilkan pembaruan progres dan tetap menyembunyikan penalaran, tetapkan `display: "updates"` dan kirimkan header beta `thinking-display-updates-2026-08-18`:

```json
{
  "model": "claude-opus-5-6",
  "max_tokens": 16000,
  "thinking": { "type": "adaptive", "display": "updates" },
  "tools": [
    {
      "name": "edit_file",
      "description": "Replace the contents of a file in the repository.",
      "input_schema": {
        "type": "object",
        "properties": {
          "path": { "type": "string" },
          "content": { "type": "string" }
        },
        "required": ["path", "content"]
      }
    }
  ],
  "messages": [
    {
      "role": "user",
      "content": "The login test fails after an hour of uptime. Find out why and fix it."
    }
  ]
}
```

Setiap blok `thinking` yang berisi teks kemudian merupakan pembaruan progres, jadi tampilkan blok-blok tersebut bersama blok `text`. Dalam respons berikut terhadap `tool_result`, blok pertama adalah penalaran dan blok kedua adalah pembaruan progres:

```json Output
{
  "content": [
    {
      "type": "thinking",
      "thinking": "",
      "signature": "EqMBCkYICxIM..."
    },
    {
      "type": "thinking",
      "thinking": "Confirmed the retry path never refreshes the expired token. Editing auth.py to add the refresh call.",
      "signature": "Es8CCkYICxIM..."
    },
    {
      "type": "tool_use",
      "id": "toolu_01D7FLrfh4GYq7yT1ULFeyMV",
      "name": "edit_file",
      "input": { "path": "auth.py", "content": "..." }
    }
  ]
}
```

Tangani pembaruan progres sebagai berikut:

* **Jangan berharap ada pembaruan di setiap langkah:** Sebuah pemanggilan alat memiliki paling banyak satu pembaruan, dengan atau tanpa [pemikiran berselang](https://platform.claude.com/docs/id/build-with-claude/thinking#interleaved-thinking). Model mungkin menulis lebih sedikit pembaruan pada [effort](https://platform.claude.com/docs/id/build-with-claude/effort) yang lebih tinggi dan dalam rantai alat yang panjang. Untuk meminta lebih banyak melalui prompt, temukan panduan model Anda di [Panduan khusus model](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices#model-specific-guidance).
* **Jangan tampilkan blok kosong:** Blok pembaruan progres dapat kosong dengan pengaturan display apa pun.
* **Perhitungkan panjang berapa pun:** Ringkasan sebuah catatan biasanya satu atau dua kalimat, tetapi hal itu tidak dijamin.
* **Antisipasi jeda saat Anda melakukan streaming:** Beberapa detik dapat berlalu sebelum blok pembaruan progres terbuka. Untuk event-nya, lihat [Streaming pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#streaming-thinking).
* **Kirimkan kembali setiap blok tanpa diubah:** Sertakan blok yang kosong. Model mendapatkan catatan lengkap yang ditulisnya, bukan ringkasannya. Catatan lengkap itu pula yang dihitung sebagai token output Anda.

Tanpa header beta-nya, `"updates"` mengembalikan error 400 `invalid_request_error` yang sama seperti nilai yang tidak dikenal. Untuk mengirimkan header tersebut di platform cloud, lihat [Fitur beta di platform lain](https://platform.claude.com/docs/id/api/beta-headers#beta-features-on-other-platforms).

Dengan [`"between_tools"` pada Claude Sonnet 5.5](https://platform.claude.com/docs/id/build-with-claude/thinking#turning-thinking-off), hilangkan `display` (ruby: `display_`; csharp, go: `Display`). Pembaruan dikembalikan dengan teks ringkasannya, seperti di bawah `"updates"`.

#### Melanjutkan respons yang terinterupsi

Respons mungkin berhenti karena `max_tokens`, `model_context_window_exceeded`, atau `stop_sequence` segera setelah pemanggilan alat atau hasil alat. Blok terakhirnya kemudian dapat berupa pembaruan progres yang menggantikan pekerjaan yang belum selesai, dan Anda dapat menampilkannya seperti pembaruan lainnya.

Di bawah `"updates"` dan `"summarized"`, teksnya persis `This part of the response was interrupted before it finished.` Di bawah `"titles"`, teksnya sama diikuti dengan baris baru. Di bawah `"omitted"`, blok tersebut kosong.

Untuk melanjutkan, kirimkan kembali giliran asisten tanpa diubah dan tambahkan pesan `user` baru. Sertakan `tool_result` untuk setiap blok `tool_use` dalam giliran tersebut.

### Preservasi blok pemikiran berdasarkan model

Apakah blok pemikiran dari giliran asisten sebelumnya tetap berada dalam konteks secara default bergantung pada model:

* **Mempertahankan semua giliran sebelumnya:** Claude Opus 4.5 dan model Opus yang lebih baru, Claude Sonnet 4.6 dan model Sonnet yang lebih baru, Claude Haiku 5.5, Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, dan Claude Mythos Preview.
* **Hanya mempertahankan giliran yang sedang berlangsung (model hanya-giliran-terakhir):** model Opus dan Sonnet yang lebih lama, serta semua model Haiku hingga Claude Haiku 4.5. Saat Anda mengirimkan kembali blok pemikiran yang lebih lama, API menghapusnya secara otomatis. Anda tidak perlu menghapusnya sendiri.

Preservasi membawa dua manfaat:

* **Optimasi cache:** blok pemikiran yang dipertahankan memungkinkan cache hit selama penggunaan alat, karena blok tersebut dikirimkan kembali bersama hasil alat dan di-cache secara bertahap di sepanjang giliran asisten, sehingga menghemat token dalam alur kerja multilangkah.
* **Tanpa dampak pada kecerdasan:** mempertahankan blok pemikiran tidak berdampak negatif pada performa model.

Konsekuensinya adalah penggunaan konteks: percakapan panjang menghabiskan lebih banyak ruang konteks pada model yang mempertahankan semua giliran, karena blok pemikiran yang dipertahankan dihitung sebagai input seperti riwayat percakapan lainnya (lihat [Pemikiran dan jendela konteks](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-and-the-context-window)). Perilaku ini otomatis di kedua rezim. Tetap kirimkan kembali blok pemikiran yang lengkap dan tidak dimodifikasi, seperti dijelaskan dalam [Mempertahankan blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#preserving-thinking-blocks). Untuk mengganti default ke arah mana pun, gunakan [pembersihan blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/context-editing#thinking-block-clearing).

## Berpindah model di tengah percakapan

Saat Anda [berpindah model](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#switching-models), misalnya setelah [fallback penolakan classifier](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback), tetap kirimkan kembali blok pemikiran tanpa perubahan. Jika Anda menghapusnya, Anda kehilangan penalaran apa pun yang dapat dibaca oleh model baru. Anda juga kehilangan [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit), yang mengharuskan body permintaan tidak berubah.

Setiap model hanya membaca bloknya sendiri dan blok dari model tertentu lainnya. API mengabaikan atau tidak menyertakan sisanya dan tidak menagihnya. Untuk mengetahui apakah suatu peralihan mempertahankan penalaran, periksa [tabel peralihan model](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#which-model-switches-keep-reasoning).

## Pemikiran yang dipertahankan

Pada [model dengan pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#outcomes), sebuah blok pemikiran terikat pada apa yang ada sebelumnya: prompt sistem, alat, dan pesan-pesan sebelumnya. Jika kode Anda mengubah salah satunya dan mengirimkan blok tersebut kembali, blok tersebut gagal dalam [“prefix check” (pemeriksaan prefiks)](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#prefix-check). Permintaan tersebut kemudian dapat mengalami error 400.

Untuk mengetahui apa yang dihitung sebagai perubahan dan apa yang harus dikirim sebagai gantinya, lihat [Pemeriksaan prefiks pada blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks). Jika permintaan gagal dengan “The block is bound to a different conversation”, buka [Perbaiki blok pemikiran yang terikat ke percakapan lain](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation).

Selain pemeriksaan prefiks, dua aturan membuat blok tidak disertakan, tanpa memunculkan error. Sebuah model hanya membaca blok pemikiran dari sebagian model lain (lihat [Beralih model dan kembali lagi](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#switching-models)). Dan blok dari beberapa model hanya berfungsi di akun yang menghasilkannya atau di akun yang ditautkan dengannya (lihat [Akun dan platform cloud](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#account-bound-thinking)).

## Pemikiran dan caching prompt

[“Prompt caching”](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) (caching prompt) berinteraksi dengan pemikiran dalam beberapa cara spesifik. Aturan berikut berlaku di kedua mode pemikiran.

**Perubahan konfigurasi dapat membatalkan caching.** Konfigurasi pemikiran dan level [`effort`](https://platform.claude.com/docs/id/build-with-claude/effort) yang ditetapkan dirender ke dalam prompt itu sendiri, sehingga mengubah salah satunya akan mengubah prompt.

Berpindah antara `adaptive`, `enabled`, dan `disabled`, atau mengubah `budget_tokens`, membatalkan breakpoint cache. Breakpoint tingkat pesan selalu miss, dan breakpoint alat serta prompt sistem juga dapat miss, tergantung di mana model merender konfigurasi. Mengubah nilai effort dapat membatalkan breakpoint tingkat pesan pada model apa pun. Pada Claude Opus 5, Claude Sonnet 5, Claude Fable 5, Claude Mythos 5, dan model sebelumnya yang mendukung effort, mengubah nilai effort juga dapat membatalkan breakpoint alat dan prompt sistem. Anggap setiap perubahan pemikiran atau effort tingkat atas sebagai membatalkan seluruh cache.

Pada model yang mendukung [effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message), perubahan effort yang dibawa dalam pesan `role: "system"` di dalam `messages` membiarkan prefiks yang di-cache tetap utuh. Permintaan berturut-turut yang mempertahankan konfigurasi yang sama menjaga cache, dan mengatur parameter secara eksplisit ke nilai default-nya setara dengan menghilangkannya.

Blok pemikiran yang tidak disertakan oleh API di bawah [kondisi pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/thinking#preserved-thinking) apa pun mengubah prefiks yang di-cache mulai dari posisi blok tersebut dan seterusnya. Blok yang dikirimkan kembali tanpa perubahan menjaga cache tetap utuh.

**Blok pemikiran di-cache bersama hasil alat.** Selama loop penggunaan alat, caching terjadi saat Anda membuat permintaan lanjutan yang menyertakan hasil alat. Pada titik tersebut, riwayat percakapan sebelumnya, termasuk blok pemikirannya, dapat di-cache, dan blok pemikiran yang di-cache tersebut dihitung sebagai token input dalam metrik penggunaan Anda saat dibaca dari cache. Hal ini terjadi secara otomatis, bahkan tanpa penanda `cache_control` eksplisit, dan berperilaku sama untuk pemikiran reguler maupun berselang. Konsekuensinya: blok pemikiran yang tidak pernah Anda lihat lagi dalam respons tetap berkontribusi pada penggunaan token input saat dibaca dari cache.

**Apakah blok sebelumnya berada dalam konteks sama sekali bergantung pada model.** [Default preservasi](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-block-preservation-by-model) mengatur hal ini. Pada model yang mempertahankan semua giliran, blok pemikiran dari giliran sebelumnya tetap di-cache dan berada dalam konteks. Pada model hanya-giliran-terakhir, begitu Anda mengirim pesan pengguna yang bukan hasil alat, semua blok pemikiran sebelumnya dihapus dari konteks. Pada model tersebut, percakapan seperti ini:

```text wrap
User: ["What's the weather in Paris?"],
Assistant: [thinking_block_1] + [tool_use block 1],
User: [tool_result_1, cache=True],
Assistant: [thinking_block_2] + [text block 2],
User: [Text response, cache=True]
```

diproses seolah-olah blok pemikiran tidak pernah ada:

```text wrap
User: ["What's the weather in Paris?"],
Assistant: [tool_use block 1],
User: [tool_result_1, cache=True],
Assistant: [text block 2],
User: [Text response, cache=True]
```

Pada model yang mempertahankan semua giliran, permintaan yang sama mempertahankan `thinking_block_1` dan `thinking_block_2` dalam konteks dan dalam cache.

**Degradasi menghapus pemikiran dari riwayat yang dapat di-cache.** Jika pemikiran menjadi nonaktif di tengah giliran dan Anda mengirimkan konten pemikiran dalam giliran penggunaan alat saat ini, konten pemikiran dihapus dan pemikiran tetap nonaktif untuk permintaan tersebut (lihat [degradasi yang mulus](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-with-tool-use)). [Pemikiran berselang](https://platform.claude.com/docs/id/build-with-claude/thinking#interleaved-thinking) memperkuat efek pembatalan cache, karena blok pemikiran dapat muncul di antara beberapa panggilan alat.

<Tip>
  Tugas yang banyak melibatkan pemikiran sering kali membutuhkan waktu lebih lama daripada masa hidup cache default 5 menit untuk diselesaikan. Pertimbangkan [durasi cache 1 jam](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#1-hour-cache-duration) untuk mempertahankan cache hit di sepanjang sesi pemikiran yang lebih panjang dan alur kerja multilangkah.
</Tip>

## Pemikiran dan jendela konteks

`max_tokens`, yang mencakup semua pemikiran yang dihasilkan Claude dalam giliran saat ini, diterapkan sebagai batas ketat. Pada model Claude 4.5 dan yang lebih baru, jika token input ditambah `max_tokens` melebihi ukuran “context window” (jendela konteks), API menerima permintaan tersebut. Jika pembuatan kemudian mencapai batas jendela konteks, proses berhenti dengan `stop_reason: "model_context_window_exceeded"` alih-alih mengembalikan error. Pada model yang lebih lama, API mengembalikan error validasi sebagai gantinya. Lihat [Alasan berhenti dan fallback](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons).

Bagaimana pemikiran dihitung terhadap jendela bergantung pada kapan pemikiran tersebut dihasilkan:

* **Pemikiran giliran saat ini** selalu dihitung terhadap `max_tokens`, ditagih sebagai token output, dan menempati ruang jendela konteks untuk giliran yang menghasilkannya.
* **Pemikiran giliran sebelumnya** bergantung pada [default preservasi](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-block-preservation-by-model). Pada [model yang mempertahankan semua giliran sebelumnya](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-block-preservation-by-model), blok pemikiran sebelumnya tetap dalam konteks, dihitung terhadap jendela, dan ditagih sebagai token input seperti riwayat percakapan lainnya. Pada model yang hanya mempertahankan giliran terakhir, API menghapus blok pemikiran yang lebih lama secara otomatis saat Anda mengirimkannya kembali, sehingga blok tersebut tidak menghabiskan ruang jendela maupun token input.

Dalam praktiknya:

* Pada model yang mempertahankan semua giliran, anggarkan jendela konteks Anda seolah-olah pemikiran adalah riwayat percakapan biasa, karena memang demikian. Sesi agentik yang panjang mengakumulasi pemikiran dalam konteks. Gunakan [pembersihan blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/context-editing#thinking-block-clearing) jika Anda perlu mengambil kembali ruang.
* Pada model hanya-giliran-terakhir, pemikiran hanya merupakan biaya per giliran: pemikiran setiap giliran dihitung terhadap `max_tokens` giliran tersebut lalu keluar dari jendela.

Diagram berikut mengilustrasikan rezim hanya-giliran-terakhir (penghapusan). Diagram pertama menunjukkan percakapan multi-giliran: blok pemikiran setiap giliran dihasilkan dalam output tetapi tidak dibawa ke input giliran berikutnya.

<Frame>
  ![Pemikiran pada model yang menghapus pemikiran sebelumnya: pemikiran setiap giliran dihasilkan tetapi tidak dibawa ke input giliran berikutnya](https://platform.claude.com/docs/id/images/context-window-thinking.svg)

  * 0 token
  * Jendela konteks dimulai kosong; blok setiap giliran mengisinya dari sini ke bawah
  * Giliran
    * Giliran 1
      * Input giliran 1
        * Sistem
        * Pesan pengguna
      * Output giliran 1
        * Pemikiran
        * Respons teks
      * Input dan respons teks giliran 1 menjadi bagian dari input giliran 2; blok pemikiran tidak
    * Giliran 2
      * Input giliran 2
        * Sistem
        * Pesan pengguna
        * Respons teks
        * Pesan pengguna
      * Output giliran 2
        * Pemikiran
        * Respons teks
      * Input dan respons teks giliran 2 menjadi bagian dari input giliran 3; blok pemikiran tidak
    * Giliran 3
      * Input giliran 3
        * Sistem
        * Pesan pengguna
        * Respons teks
        * Pesan pengguna
        * Respons teks
        * Pesan pengguna
      * Output giliran 3
        * Pemikiran
        * Respons teks
  * Jendela konteks
  * 1M (atau 200k) token
  * Batas jendela konteks memotong output giliran 3
</Frame>

Diagram kedua menunjukkan rezim yang sama dengan penggunaan alat: pemikiran tetap dalam konteks bersama hasil alatnya selama giliran asisten berlangsung, lalu keluar pada giliran pengguna berikutnya.

<Frame>
  ![Pemikiran dengan alat pada model yang menghapus pemikiran sebelumnya: pemikiran tetap bersama hasil alatnya hingga giliran pengguna berikutnya](https://platform.claude.com/docs/id/images/context-window-thinking-tools.svg)

  * 0 token
  * Jendela konteks dimulai kosong; blok setiap giliran mengisinya dari sini ke bawah
  * Giliran
    * Giliran 1
      * Input giliran 1
        * Alat
        * Pesan pengguna
      * Output giliran 1
        * Pemikiran
        * Respons teks
        * Penggunaan alat
      * Input dan output giliran 1, termasuk blok pemikiran, menjadi bagian dari input giliran 2
    * Giliran 2
      * Input giliran 2
        * Alat
        * Pesan pengguna
        * Pemikiran
        * Respons teks
        * Penggunaan alat
        * Hasil alat
      * Output giliran 2
        * Respons teks
      * Input dan output giliran 2, tanpa blok pemikiran, menjadi bagian dari input giliran 3
    * Giliran 3
      * Input giliran 3
        * Alat
        * Pesan pengguna
        * Respons teks
        * Penggunaan alat
        * Hasil alat
        * Respons teks
        * Pesan pengguna
      * Output giliran 3
        * Pemikiran
        * Terpotong: tidak ada respons teks
  * Jendela konteks 1M (atau 200k) token
  * Batas jendela konteks memotong output giliran 3 selama blok pemikirannya
</Frame>

Gunakan [API penghitungan token](https://platform.claude.com/docs/id/build-with-claude/token-counting) untuk mendapatkan jumlah yang akurat untuk kasus penggunaan spesifik Anda, terutama untuk percakapan multi-giliran yang menyertakan pemikiran.

## Enkripsi pemikiran

Konten pemikiran lengkap dienkripsi dan dikembalikan dalam field `signature` pada setiap blok pemikiran. API menggunakan signature untuk memverifikasi bahwa blok pemikiran dihasilkan oleh Claude saat Anda mengirimkannya kembali.

Perhatikan hal-hal berikut saat bekerja dengan signature:

* Mengirimkan kembali blok pemikiran hanya benar-benar diperlukan saat [menggunakan alat dengan pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-with-tool-use). Jika tidak, Anda dapat menghilangkan blok pemikiran dari giliran sebelumnya, tetapi jangan hilangkan blok yang berada di antara dua blok yang Anda pertahankan. Jika Anda mengirimkannya kembali, apakah API mempertahankan atau menghapusnya bergantung pada model (lihat [Preservasi blok pemikiran berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-block-preservation-by-model)). Gunakan [pengeditan konteks](https://platform.claude.com/docs/id/build-with-claude/context-editing) untuk mengonfigurasi hal ini.
* Saat mengirimkan kembali blok pemikiran, kirimkan semuanya persis seperti saat Anda menerimanya, demi konsistensi dan untuk menghindari potensi masalah.
* Saat [melakukan streaming respons](https://platform.claude.com/docs/id/build-with-claude/thinking#streaming-thinking), signature tiba sebagai `signature_delta` di dalam event `content_block_delta` tepat sebelum event `content_block_stop`.
* Nilai `signature` jauh lebih panjang pada model Claude 4 dan yang lebih baru dibandingkan model sebelumnya.
* Field `signature` bersifat opaque: jangan menafsirkan atau mem-parse-nya.
* Nilai `signature` kompatibel lintas platform: nilai yang dihasilkan di satu platform berfungsi di platform lain.
* Blok pemikiran dari beberapa model merupakan pengecualian. Blok tersebut hanya berfungsi di akun yang menghasilkannya atau di akun yang ditautkan dengannya. Untuk model-model tersebut, lihat [Akun dan platform cloud](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#account-bound-thinking).

## Blok pemikiran yang disunting

Selain blok `thinking` reguler, API mungkin mengembalikan blok `redacted_thinking` ketika sebagian penalaran Claude diredaksi demi keamanan. Blok `redacted_thinking` berisi konten pemikiran terenkripsi dalam field `data`, tanpa teks yang dapat dibaca:

```json
{
  "type": "redacted_thinking",
  "data": "..."
}
```

Field `data` bersifat opaque dan terenkripsi. Sama seperti field `signature` pada blok pemikiran reguler, kirimkan blok `redacted_thinking` kembali ke API tanpa perubahan saat melanjutkan percakapan multi-giliran dengan [alat](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-with-tool-use).

Jika kode Anda memfilter blok konten berdasarkan tipe (misalnya, `block.type == "thinking"`) saat mengirim bolak-balik respons dengan penggunaan alat, sertakan juga blok `redacted_thinking`. Memfilter hanya dengan `block.type == "thinking"` secara diam-diam tidak menyertakan blok `redacted_thinking` dan merusak protokol multi-giliran yang dijelaskan dalam [Mempertahankan blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#preserving-thinking-blocks).

Blok `redacted_thinking` adalah tipe blok konten tersendiri yang dikembalikan ketika pemikiran diredaksi demi keamanan. Ini terpisah dari opsi [`display: "omitted"`](https://platform.claude.com/docs/id/build-with-claude/thinking#controlling-thinking-display), yang mengembalikan blok `thinking` reguler dengan field `thinking` kosong.

## Batasan dan kompatibilitas fitur

### Parameter sampling

Hilangkan `temperature`, `top_p`, dan `top_k`. Pada [versi API `2026-10-21`](https://platform.claude.com/docs/id/api/migration-2026-10-21#sampling-parameters) dan yang lebih baru, permintaan yang menyertakan salah satunya mengembalikan error 400 pada setiap model. Pada versi API sebelumnya, batasannya bergantung pada model:

* **Claude 4.7 dan model yang lebih baru serta Claude Mythos Preview:** Nilai yang bukan default mengembalikan error 400, baik pemikiran aktif maupun tidak. Default `temperature` adalah `1`. Default `top_p` adalah `0.99`, sehingga `top_p` bernilai `1` gagal. Mengirimkan `temperature` dan `top_p` sekaligus gagal bahkan pada nilai default-nya.
* **Claude 4.6 dan model-model sebelumnya:** Saat pemikiran aktif, Anda hanya dapat mengubah `top_p`, dan nilainya harus antara `0.95` dan `1`.

### Prefill respons dan penggunaan alat paksa

Model Claude 4.6 dan yang lebih baru serta Claude Mythos Preview menolak giliran asisten terakhir yang di-prefill dengan error 400, dengan atau tanpa pemikiran. Lihat [Prefill tidak didukung](https://platform.claude.com/docs/id/api/errors#prefill-not-supported). Pada model yang lebih lama, API menerima prefill teks tetapi menjalankan permintaan tersebut dengan pemikiran nonaktif.

Agar Claude dapat berpikir sebelum memanggil alat, gunakan `tool_choice: {"type": "auto"}` dan sebutkan dalam prompt kapan harus menggunakan alat tersebut. Memaksa penggunaan alat (`{"type": "any"}` atau `{"type": "tool", ...}`) akan gagal atau melewatkan pemikiran:

* **[Model yang menolak penggunaan alat paksa](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools#forcing-tool-use):** Permintaan selalu mengembalikan error 400. Untuk mendapatkan output yang sesuai dengan skema, gunakan [penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use) atau [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) sebagai gantinya.
* **Model lain, dengan pemikiran diperpanjang:** Permintaan mengembalikan error.
* **Model lain, dengan pemikiran adaptif:** Respons dimulai dengan pemanggilan alat dan tidak memiliki blok `thinking`.

### Batas output

Setiap model menerima `max_tokens` hingga batas atas yang tercantum di sini. Pada [Message Batches API](https://platform.claude.com/docs/id/build-with-claude/batch-processing#extended-output-beta), [header beta](https://platform.claude.com/docs/id/api/beta-headers) `output-300k-2026-03-24` menaikkan batas atas tersebut untuk model-model yang memiliki batas atas batch yang tercantum.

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

Untuk membaca batasan model secara terprogram, lihat [Menggunakan Models API](https://platform.claude.com/docs/id/models/overview#using-the-models-api).

### Permintaan panjang

SDK mewajibkan streaming ketika `max_tokens` lebih besar dari 21.333, untuk menghindari timeout HTTP pada permintaan yang berjalan lama. Ini adalah validasi sisi klien, bukan pembatasan API. Jika Anda tidak perlu memproses event secara bertahap, gunakan `.stream()` (java: `.createStreaming()`; csharp: `.CreateStreaming()`; go: `.NewStreaming()`; php: `->createStream()`; rust: `.create_stream()`) dengan `.get_final_message()` (typescript: `.finalMessage()`; ruby: `.accumulated_message`; csharp: `.Aggregate()`; go: `message.Accumulate(event)`; java, php: `MessageAccumulator`; rust: `.accumulate()`) untuk mendapatkan objek `Message` lengkap tanpa harus menyusunnya sendiri dari event-event individual. Lihat [Mendapatkan pesan akhir tanpa menangani event](https://platform.claude.com/docs/id/build-with-claude/streaming#get-the-final-message-without-handling-events). Perkirakan waktu respons yang lebih lama saat pemikiran aktif, karena pembuatan blok pemikiran menambah waktu pemrosesan. Untuk beban kerja yang mendorong pemikiran di atas sekitar 32 ribu token per permintaan, gunakan [pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing) untuk menghindari masalah jaringan: permintaan seperti itu dapat berjalan cukup lama hingga mencapai timeout sistem dan batas koneksi terbuka.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Mengarahkan pemikiran" icon="compass" href="https://platform.claude.com/docs/id/build-with-claude/thinking-steering-and-cost">
    Arahkan seberapa sering dan seberapa dalam Claude berpikir dengan level effort, panduan prompt sistem, dan pengarahan per pesan, serta pahami biaya dan harga pemikiran.
  </Card>

  <Card title="Pemikiran dalam alur kerja alat dan multi-giliran" icon="wrench" href="https://platform.claude.com/docs/id/build-with-claude/thinking-tool-workflows">
    Telusuri perjalanan bolak-balik penggunaan alat dua giliran yang lengkap yang mempertahankan blok pemikiran dengan benar, dan lihat bagaimana pemikiran berselang mengubah alurnya.
  </Card>

  <Card title="Pemikiran yang dipertahankan" icon="stack" href="https://platform.claude.com/docs/id/build-with-claude/preserved-thinking">
    Cari tahu apakah integrasi Messages API Anda menyunting riwayat percakapan, dan ganti setiap suntingan dengan fitur API yang menjaga blok pemikiran sebelumnya tetap valid.
  </Card>

  <Card title="Pemecahan masalah thinking" icon="hammer" href="https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting">
    Diagnosis dan perbaiki kegagalan pemikiran yang paling umum: error 400 konfigurasi, blok pemikiran yang kosong atau hilang, penghentian karena `max_tokens`, dan cache miss.
  </Card>

  <Card title="Effort" icon="sliders" href="https://platform.claude.com/docs/id/build-with-claude/effort">
    Kendalikan berapa banyak token yang digunakan Claude saat merespons dengan parameter effort, menyeimbangkan antara ketelitian respons dan efisiensi token.
  </Card>
</CardGroup>

## Ketersediaan

Pemikiran tersedia di semua model dan layak untuk retensi data nol dan kesiapan HIPAA.

### Dukungan API

* **[Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages)**: Aktif secara default. `thinking: {"type": "disabled"}` menonaktifkannya pada model yang menerima nilai tersebut. Jika nonaktif secara default, atur `thinking` untuk mengaktifkannya.
* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Selalu aktif. Managed Agents yang mengatur konfigurasi pemikiran; definisi agen tidak memiliki field `thinking`.

#### Claude API, [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | [Semua model](https://platform.claude.com/docs/id/models/overview) |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Tersedia | Semua model |

#### [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock), [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Semua model |

### Penanganan data

[Ikhtisar penanganan data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility)

| Item | Retensi data nol | HIPAA |
| ----- | ----- | ----- |
| Status | Layak (pembatasan berlaku untuk [Model yang dicakup](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)) | Layak |
| Detail | — | Judul pemikiran tidak memiliki kelayakan HIPAA. Permintaan dari organisasi yang mengaktifkan HIPAA yang mengirim header beta `thinking-display-titles-2026-12-01` akan menghasilkan error 400. |

Endpoint yang berlaku:

* `/v1/messages` dengan `thinking`
