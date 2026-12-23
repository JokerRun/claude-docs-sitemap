---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 2445648b9a721d6e9391c4a272d1adaca76aee19f018fe91d33984dab95b8720
---

---
title: Nonaktifkan pemikiran
url: https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off
description: Dapatkan jawaban tanpa pemikiran di awal, pada model yang mengizinkannya.
featureMetadata:
  status: stable
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
  supportedModels:
    - claude-opus-5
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
    Claude API:
      availability: stable
      note: Claude Sonnet 5.5 menerima `between_tools`, pada effort `high` atau lebih rendah. Claude Haiku 5.5 dan Claude Opus 5 menerima `disabled`, pada effort `high` atau lebih rendah.
    Amazon Bedrock:
      availability: stable
      note: Claude Sonnet 5.5 menerima `between_tools`, pada effort `high` atau lebih rendah. Claude Haiku 5.5 dan Claude Opus 5 menerima `disabled`, pada effort `high` atau lebih rendah.
    Amazon Bedrock (bedrock-runtime):
      availability: stable
      note: Claude Sonnet 5.5 menerima `between_tools`, pada effort `high` atau lebih rendah. Claude Haiku 5.5 dan Claude Opus 5 menerima `disabled`, pada effort `high` atau lebih rendah.
    Claude Platform on AWS:
      availability: stable
      note: Claude Sonnet 5.5 menerima `between_tools`, pada effort `high` atau lebih rendah. Claude Haiku 5.5 dan Claude Opus 5 menerima `disabled`, pada effort `high` atau lebih rendah.
    Claude Models on Google Cloud (Anthropic managed):
      availability: stable
      note: Claude Sonnet 5.5 menerima `between_tools`, pada effort `high` atau lebih rendah. Claude Haiku 5.5 dan Claude Opus 5 menerima `disabled`, pada effort `high` atau lebih rendah.
    Claude Models on Google Cloud (Google managed):
      availability: stable
      note: Claude Sonnet 5.5 menerima `between_tools`, pada effort `high` atau lebih rendah. Claude Haiku 5.5 dan Claude Opus 5 menerima `disabled`, pada effort `high` atau lebih rendah.
    Microsoft Foundry:
      availability: stable
      note: Claude Sonnet 5.5 menerima `between_tools`, pada effort `high` atau lebih rendah. Claude Haiku 5.5 dan Claude Opus 5 menerima `disabled`, pada effort `high` atau lebih rendah.
---

**Dukungan API**: Penggunaan berbeda menurut produk.

* **Messages API**: Atur `thinking.type` ke nilai yang diterima model.
* **Managed Agents**: Tidak tersedia. Pemikiran selalu aktif. Gunakan [Effort](https://platform.claude.com/docs/id/build-with-claude/effort) sebagai gantinya.

Mematikan pemikiran membuat Claude menjawab permintaan tanpa melakukan penalaran terlebih dahulu. Ini menghemat waktu dan token pada tugas rutin yang singkat, tetapi menurunkan kualitas pada tugas dengan beberapa langkah. Banyak model tidak mengizinkannya, dan menurunkan effort adalah langkah pertama yang lebih baik.

## Kapan mematikan pemikiran

Nonaktifkan pemikiran ketika Anda:

* Telah mengukur bahwa tugas singkat masih terlalu lambat pada effort `low`
* Menjalankan kode yang dibuat dan diuji tanpa pemikiran, hingga Anda dapat mengujinya lagi

Turunkan [effort](https://platform.claude.com/docs/id/build-with-claude/effort) ketika Anda menginginkan respons yang lebih cepat atau lebih murah, karena Claude masih dapat berpikir untuk permintaan sulit yang jarang terjadi. Ketika Anda hanya ingin menyembunyikan teks pemikiran dari pengguna, atur `display` ke `"omitted"`, salah satu [nilai display](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#display-values) dalam konfigurasi pemikiran. Claude Sonnet 5.6 selalu berpikir. Untuk beralih ke model ini dari pemikiran yang dimatikan, [mulailah pada effort `low`](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking).

Mematikan pemikiran hanya tersedia di Messages API. Dengan Managed Agents, turunkan [effort](https://platform.claude.com/docs/id/build-with-claude/effort) pada model agen.

## Apa yang dilakukan dengan mematikan pemikiran

Dengan pemikiran dimatikan, Claude langsung memulai jawabannya atau pemanggilan alat pertamanya, dan respons tidak memiliki blok penalaran. Effort tetap berlaku untuk teks dan pemanggilan alat.

Tersedia pada model termasuk Claude Sonnet 5.5 dan Claude Haiku 5.5. Lihat [Ketersediaan](https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off#feature-availability) untuk semua model yang didukung.

## Nonaktifkan pemikiran untuk sebuah permintaan

Atur `thinking.type` ke nilai yang diterima oleh model Anda. Sebuah model menerima salah satu dari nilai-nilai ini atau tidak menerima satu pun, dan `thinking` kemudian tidak menerima field lain.

| Nilai | Gunakan ketika | Konsekuensi |
| ----- | ----- | ----- |
| `"disabled"` | Model menerimanya, seperti Claude Haiku 5.5 | Claude tidak berpikir pada titik mana pun dalam giliran tersebut. |
| `"between_tools"` | Modelnya adalah Claude Sonnet 5.5 | Claude tidak berpikir di awal. [Pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates) tetap datang sebagai blok pemikiran. |

<Tabs>
  <Tab title="disabled">
    Dengan `"disabled"`, respons hanya berisi teks dan pemanggilan alat.

    <CodeGroup>
      ```bash cURL wrap
      # Token berasal dari ant auth login. Workload atau pemegang kunci mengirimkan kredensialnya sendiri.
      curl https://api.anthropic.com/v1/messages \
        -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
        -H "anthropic-version: 2026-10-21" \
        -H "content-type: application/json" \
        -d '{
          "model": "claude-haiku-5-5",
          "max_tokens": 1024,
          "thinking": {"type": "disabled"},
          "messages": [{
            "role": "user",
            "content": "Classify this support ticket as billing, bug, or feature request. Reply with the label only: I was charged twice for my March invoice."
          }]
        }'
      ```

      ```bash CLI
      ant messages create <<'YAML'
      model: claude-haiku-5-5
      max_tokens: 1024
      thinking:
        type: disabled
      messages:
        - role: user
          content: >-
            Classify this support ticket as billing, bug, or feature
            request. Reply with the label only: I was charged twice
            for my March invoice.
      YAML
      ```

      ```python Python
      client = anthropic.Anthropic()

      prompt = (
          "Classify this support ticket as billing, bug, or feature "
          "request. Reply with the label only: I was charged twice "
          "for my March invoice."
      )

      response = client.messages.create(
          model="claude-haiku-5-5",
          max_tokens=1024,
          thinking={"type": "disabled"},
          messages=[{"role": "user", "content": prompt}],
      )

      for block in response.content:
          if block.type == "text":
              print(block.text)
      ```

      ```typescript TypeScript
      const client = new Anthropic();

      const prompt =
        "Classify this support ticket as billing, bug, or feature " +
        "request. Reply with the label only: I was charged twice " +
        "for my March invoice.";

      const response = await client.messages.create({
        model: "claude-haiku-5-5",
        max_tokens: 1024,
        thinking: { type: "disabled" },
        messages: [{ role: "user", content: prompt }]
      });

      for (const block of response.content) {
        if (block.type === "text") {
          console.log(block.text);
        }
      }
      ```

      ```csharp C#
      AnthropicClient client = new();

      var prompt =
          "Classify this support ticket as billing, bug, or feature "
          + "request. Reply with the label only: I was charged twice "
          + "for my March invoice.";

      var response = await client.Messages.Create(new MessageCreateParams
      {
          Model = Model.ClaudeHaiku5_5,
          MaxTokens = 1024,
          Thinking = new ThinkingConfigDisabled(),
          Messages = [new UserMessageParam { Content = prompt }],
      });

      foreach (var block in response.Content)
      {
          if (block.TryPickText(out var text))
          {
              Console.WriteLine(text.Text);
          }
      }
      ```

      ```go Go
      client := anthropic.NewClient()

      prompt := "Classify this support ticket as billing, bug, or feature " +
      	"request. Reply with the label only: I was charged twice " +
      	"for my March invoice."

      thinkingOff := anthropic.NewThinkingConfigDisabledParam()
      params := anthropic.MessageNewParams{
      	Model:     anthropic.ModelClaudeHaiku5_5,
      	MaxTokens: 1024,
      	Thinking: anthropic.ThinkingConfigParamUnion{
      		OfDisabled: &thinkingOff,
      	},
      	Messages: []anthropic.MessageParam{
      		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
      	},
      }
      response, err := client.Messages.New(context.Background(), params)
      if err != nil {
      	log.Fatal(err)
      }

      for _, block := range response.Content {
      	if text, ok := block.AsAny().(anthropic.TextBlock); ok {
      		fmt.Println(text.Text)
      	}
      }
      ```

      ```java Java
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      String prompt = "Classify this support ticket as billing, bug, or feature "
          + "request. Reply with the label only: I was charged twice "
          + "for my March invoice.";

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_HAIKU_5_5)
          .maxTokens(1024L)
          .thinking(ThinkingConfigDisabled.builder().build())
          .addUserMessage(prompt)
          .build();

      Message response = client.messages().create(params);

      for (var block : response.content()) {
          block.text().ifPresent(text -> IO.println(text.text()));
      }
      ```

      ```php PHP
      $client = new Client();

      $prompt = 'Classify this support ticket as billing, bug, or feature '
          . 'request. Reply with the label only: I was charged twice '
          . 'for my March invoice.';

      $response = $client->messages->create(
          model: Model::CLAUDE_HAIKU_5_5,
          maxTokens: 1024,
          thinking: ['type' => 'disabled'],
          messages: [['role' => 'user', 'content' => $prompt]],
      );

      foreach ($response->content as $block) {
          if ($block instanceof \Anthropic\Messages\TextBlock) {
              echo $block->text, PHP_EOL;
          }
      }
      ```

      ```ruby Ruby
      client = Anthropic::Client.new

      prompt = "Classify this support ticket as billing, bug, or feature " \
        "request. Reply with the label only: I was charged twice " \
        "for my March invoice."

      response = client.messages.create(
        model: Anthropic::Model::CLAUDE_HAIKU_5_5,
        max_tokens: 1024,
        thinking: {type: :disabled},
        messages: [{role: "user", content: prompt}]
      )

      response.content.each do |block|
        puts block.text if block.is_a?(Anthropic::Models::TextBlock)
      end
      ```

      ```rust Rust
      let client = Client::from_env()?;

      let prompt = "Classify this support ticket as billing, bug, or feature \
          request. Reply with the label only: I was charged twice \
          for my March invoice.";

      let params = MessageCreateParams::builder()
          .model(Model::ClaudeHaiku5_5)
          .max_tokens(1024)
          .messages([MessageParam::user(prompt)])
          .thinking(ThinkingConfigDisabled::new())
          .build();
      let response = client.messages().create(params).await?;

      // text() menggabungkan blok teks dan melewati jenis blok lainnya
      println!("{}", response.text());
      ```
    </CodeGroup>

    ```text Output wrap
    Billing
    ```
  </Tab>

  <Tab title="between_tools">
    Dengan `"between_tools"`, permintaan tanpa alat hanya mengembalikan teks.

    <CodeGroup>
      ```bash cURL wrap
      curl https://api.anthropic.com/v1/messages \
        -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
        -H "anthropic-version: 2026-10-21" \
        -H "content-type: application/json" \
        -d '{
          "model": "claude-sonnet-5-5",
          "max_tokens": 1024,
          "thinking": {"type": "between_tools"},
          "messages": [{
            "role": "user",
            "content": "Classify this support ticket as billing, bug, or feature request. Reply with the label only: I was charged twice for my March invoice."
          }]
        }'
      ```

      ```bash CLI
      ant messages create <<'YAML'
      model: claude-sonnet-5-5
      max_tokens: 1024
      thinking:
        type: between_tools
      messages:
        - role: user
          content: >-
            Classify this support ticket as billing, bug, or feature
            request. Reply with the label only: I was charged twice
            for my March invoice.
      YAML
      ```

      ```python Python
      client = anthropic.Anthropic()

      prompt = (
          "Classify this support ticket as billing, bug, or feature "
          "request. Reply with the label only: I was charged twice "
          "for my March invoice."
      )

      response = client.messages.create(
          model="claude-sonnet-5-5",
          max_tokens=1024,
          thinking={"type": "between_tools"},
          messages=[{"role": "user", "content": prompt}],
      )

      for block in response.content:
          if block.type == "text":
              print(block.text)
      ```

      ```typescript TypeScript
      const client = new Anthropic();

      const prompt =
        "Classify this support ticket as billing, bug, or feature " +
        "request. Reply with the label only: I was charged twice " +
        "for my March invoice.";

      const response = await client.messages.create({
        model: "claude-sonnet-5-5",
        max_tokens: 1024,
        thinking: { type: "between_tools" },
        messages: [{ role: "user", content: prompt }]
      });

      for (const block of response.content) {
        if (block.type === "text") {
          console.log(block.text);
        }
      }
      ```

      ```csharp C#
      AnthropicClient client = new();

      var prompt =
          "Classify this support ticket as billing, bug, or feature "
          + "request. Reply with the label only: I was charged twice "
          + "for my March invoice.";

      var response = await client.Messages.Create(new MessageCreateParams
      {
          Model = Model.ClaudeSonnet5_5,
          MaxTokens = 1024,
          Thinking = new ThinkingConfigBetweenTools(),
          Messages = [new UserMessageParam { Content = prompt }],
      });

      foreach (var block in response.Content)
      {
          if (block.TryPickText(out var text))
          {
              Console.WriteLine(text.Text);
          }
      }
      ```

      ```go Go
      client := anthropic.NewClient()

      prompt := "Classify this support ticket as billing, bug, or feature " +
      	"request. Reply with the label only: I was charged twice " +
      	"for my March invoice."

      thinkingOff := anthropic.NewThinkingConfigBetweenToolsParam()
      params := anthropic.MessageNewParams{
      	Model:     anthropic.ModelClaudeSonnet5_5,
      	MaxTokens: 1024,
      	Thinking: anthropic.ThinkingConfigParamUnion{
      		OfBetweenTools: &thinkingOff,
      	},
      	Messages: []anthropic.MessageParam{
      		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
      	},
      }
      response, err := client.Messages.New(context.Background(), params)
      if err != nil {
      	log.Fatal(err)
      }

      for _, block := range response.Content {
      	if text, ok := block.AsAny().(anthropic.TextBlock); ok {
      		fmt.Println(text.Text)
      	}
      }
      ```

      ```java Java
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      String prompt = "Classify this support ticket as billing, bug, or feature "
          + "request. Reply with the label only: I was charged twice "
          + "for my March invoice.";

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_SONNET_5_5)
          .maxTokens(1024L)
          .thinking(ThinkingConfigBetweenTools.builder().build())
          .addUserMessage(prompt)
          .build();

      Message response = client.messages().create(params);

      for (var block : response.content()) {
          block.text().ifPresent(text -> IO.println(text.text()));
      }
      ```

      ```php PHP
      $client = new Client();

      $prompt = 'Classify this support ticket as billing, bug, or feature '
          . 'request. Reply with the label only: I was charged twice '
          . 'for my March invoice.';

      $response = $client->messages->create(
          model: Model::CLAUDE_SONNET_5_5,
          maxTokens: 1024,
          thinking: ['type' => 'between_tools'],
          messages: [['role' => 'user', 'content' => $prompt]],
      );

      foreach ($response->content as $block) {
          if ($block instanceof \Anthropic\Messages\TextBlock) {
              echo $block->text, PHP_EOL;
          }
      }
      ```

      ```ruby Ruby
      client = Anthropic::Client.new

      prompt = "Classify this support ticket as billing, bug, or feature " \
        "request. Reply with the label only: I was charged twice " \
        "for my March invoice."

      response = client.messages.create(
        model: Anthropic::Model::CLAUDE_SONNET_5_5,
        max_tokens: 1024,
        thinking: {type: :between_tools},
        messages: [{role: "user", content: prompt}]
      )

      response.content.each do |block|
        puts block.text if block.is_a?(Anthropic::Models::TextBlock)
      end
      ```

      ```rust Rust
      let client = Client::from_env()?;

      let prompt = "Classify this support ticket as billing, bug, or feature \
          request. Reply with the label only: I was charged twice \
          for my March invoice.";

      let params = MessageCreateParams::builder()
          .model(Model::ClaudeSonnet5_5)
          .max_tokens(1024)
          .messages([MessageParam::user(prompt)])
          .thinking(ThinkingConfigBetweenTools::new())
          .build();
      let response = client.messages().create(params).await?;

      // text() menggabungkan blok teks dan melewati jenis blok lainnya
      println!("{}", response.text());
      ```
    </CodeGroup>

    ```text Output wrap
    billing
    ```
  </Tab>
</Tabs>

## Periksa nilai mana yang diterima model

Baca `capabilities.thinking.types` dari [Models API](https://platform.claude.com/docs/id/models/overview#using-the-models-api) sebelum Anda mengirim permintaan. Nilai yang `supported`-nya `false` mengembalikan error 400.

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/models/claude-haiku-5-5 \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant models retrieve --model-id claude-haiku-5-5
  ```

  ```python Python
  client = anthropic.Anthropic()

  model = client.models.retrieve("claude-haiku-5-5")

  if model.capabilities:
      types = model.capabilities.thinking.types
      print("disabled:", types.disabled.supported)
      print("between_tools:", types.between_tools.supported)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const model = await client.models.retrieve("claude-haiku-5-5");

  if (model.capabilities) {
    const types = model.capabilities.thinking.types;
    console.log("disabled:", types.disabled.supported);
    console.log("between_tools:", types.between_tools.supported);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var model = await client.Models.Retrieve("claude-haiku-5-5");

  if (model.Capabilities is { } capabilities)
  {
      var types = capabilities.Thinking.Types;
      Console.WriteLine($"disabled: {types.Disabled.Supported}");
      Console.WriteLine($"between_tools: {types.BetweenTools.Supported}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  ctx := context.Background()
  model, err := client.Models.Get(
  	ctx, string(anthropic.ModelClaudeHaiku5_5), anthropic.ModelGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  types := model.Capabilities.Thinking.Types
  fmt.Println("disabled:", types.Disabled.Supported)
  fmt.Println("between_tools:", types.BetweenTools.Supported)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  ModelInfo model = client.models().retrieve("claude-haiku-5-5");

  model.capabilities().ifPresent(capabilities -> {
      var types = capabilities.thinking().types();
      IO.println("disabled: " + types.disabled().supported());
      IO.println("between_tools: " + types.betweenTools().supported());
  });
  ```

  ```php PHP
  $client = new Client();

  $model = $client->models->retrieve('claude-haiku-5-5');

  if ($model->capabilities !== null) {
      $types = $model->capabilities->thinking->types;
      echo 'disabled: ', json_encode($types->disabled->supported), PHP_EOL;
      echo 'between_tools: ',
          json_encode($types->betweenTools->supported), PHP_EOL;
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  model = client.models.retrieve("claude-haiku-5-5")

  if (capabilities = model.capabilities)
    types = capabilities.thinking.types
    puts "disabled: #{types.disabled.supported}"
    puts "between_tools: #{types.between_tools.supported}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let model = client.models().retrieve("claude-haiku-5-5").await?;

  if let Some(capabilities) = model.capabilities {
      let types = capabilities.thinking.types;
      let disabled = types.disabled.is_some_and(|support| support.supported);
      let between_tools = types.between_tools.is_some_and(|support| support.supported);
      println!("disabled: {disabled}");
      println!("between_tools: {between_tools}");
  }
  ```
</CodeGroup>

## Pertimbangan

* **Kualitas:** Tanpa pemikiran, Claude dapat melewatkan pemanggilan alat yang dibutuhkannya atau menulis pemanggilan alat sebagai teks biasa. [Pemecahan masalah menonaktifkan pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off/troubleshooting) berisi perbaikannya.
* **Batas effort:** Beberapa model hanya mematikan pemikiran pada effort `high` atau lebih rendah, dan effort tidak dapat berubah di tengah percakapan pada model tersebut. [Tipe pemikiran berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#thinking-types-by-model), dalam konfigurasi pemikiran, menyebutkan model-model tersebut.
* **Waktu:** Ubah `thinking.type` di antara giliran, bukan selama loop alat. Perubahan juga membuat pesan yang di-cache mengalami miss, dan [blok yang dipertahankan dari giliran sebelumnya](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/context-and-caching#blocks-kept-by-model) tetap ditagih sebagai input.
* **Konflik:** [Pembersihan blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/context-editing#thinking-block-clearing) dan field `block_binding` dari [pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#preserved-thinking-controls) mengembalikan error 400 saat pemikiran dimatikan.
* **Portabilitas:** Kode yang mematikan pemikiran akan gagal pada model yang selalu berpikir. Effort rendah berfungsi pada keduanya.

## Selengkapnya tentang mematikan pemikiran

<CardGroup cols={2}>
  <Card title="Pemecahan masalah" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off/troubleshooting">
    Perbaiki error terkait `"disabled"` dan `"between_tools"`, serta masalah output saat pemikiran dimatikan.
  </Card>
</CardGroup>

## Ketersediaan

Menonaktifkan pemikiran tersedia di model tertentu dan layak untuk retensi data nol dan kesiapan HIPAA.

### Dukungan API

* **[Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages)**: Atur `thinking.type` ke nilai yang diterima model.
* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Tidak tersedia. Pemikiran selalu aktif. Gunakan [Effort](https://platform.claude.com/docs/id/build-with-claude/effort) sebagai gantinya.

#### Claude API, [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy), [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia<sup>1</sup> | [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview) |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview), [Claude Opus 4.7](https://platform.claude.com/docs/id/models/opus-4-7/overview), [Claude Opus 4.6](https://platform.claude.com/docs/id/models/opus-4-6/overview), [Claude Opus 4.5](https://platform.claude.com/docs/id/models/opus-4-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/sonnet-4-6/overview), [Claude Haiku 4.5](https://platform.claude.com/docs/id/models/haiku-4-5/overview) |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia<sup>2</sup> | [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview) |

1. Claude Haiku 5.5 dan Claude Opus 5 menerima `disabled`, pada effort `high` atau lebih rendah.
2. Claude Sonnet 5.5 menerima `between_tools`, pada effort `high` atau lebih rendah.

#### [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia<sup>1</sup> | Claude Opus 5, Claude Haiku 5.5 |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Opus 4.8, Claude Opus 4.7, Claude Sonnet 5, Claude Haiku 4.5 |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia<sup>2</sup> | Claude Sonnet 5.5 |

1. Claude Haiku 5.5 dan Claude Opus 5 menerima `disabled`, pada effort `high` atau lebih rendah.
2. Claude Sonnet 5.5 menerima `between_tools`, pada effort `high` atau lebih rendah.

#### [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia<sup>1</sup> | Claude Opus 5, Claude Haiku 5.5 |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Opus 4.8, Claude Sonnet 5, Claude Haiku 4.5 |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia<sup>2</sup> | Claude Sonnet 5.5 |

1. Claude Haiku 5.5 dan Claude Opus 5 menerima `disabled`, pada effort `high` atau lebih rendah.
2. Claude Sonnet 5.5 menerima `between_tools`, pada effort `high` atau lebih rendah.

### Penanganan data

[Ikhtisar penanganan data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility)

| Item | Retensi data nol | HIPAA |
| ----- | ----- | ----- |
| Status | Layak (pembatasan berlaku untuk [Model yang dicakup](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)) | Layak |
| Detail | — | Judul pemikiran tidak memiliki kelayakan HIPAA. Permintaan dari organisasi yang mengaktifkan HIPAA yang mengirim header beta `thinking-display-titles-2026-12-01` akan menghasilkan error 400. |

Endpoint yang berlaku:

* `/v1/messages` dengan `thinking`
