---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/extended-thinking
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: f2ff71bcab9ebf161b59f1eb807d3e8c11598459d22a5def397bcc8356b82dbc
---

---
title: Pemikiran diperpanjang
url: https://platform.claude.com/docs/id/build-with-claude/extended-thinking
description: Pengaturan yang sudah deprecated untuk model-model sebelumnya. Tetapkan anggaran pemikiran tetap dengan budget_tokens jika pemikiran adaptif tidak tersedia.
featureMetadata:
  supportedModels:
    - claude-mythos-preview
    - claude-haiku-4-5-20251001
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

<Warning>
  Pemikiran diperpanjang adalah fitur lama.

  Pemikiran diperpanjang (`thinking.type: "enabled"` dengan `budget_tokens`) sudah deprecated. Model Claude 4.7 dan yang lebih baru tidak mendukungnya dan menolak permintaan yang menggunakannya dengan mengembalikan error 400.

  * Alternatif yang direkomendasikan: [Pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive)
  * Panduan migrasi: [Panduan migrasi](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/migration)
</Warning>

“Extended thinking” (pemikiran diperpanjang) adalah kasus khusus dari pemikiran untuk model-model sebelumnya, di mana Anda menetapkan anggaran token pada setiap permintaan. Claude berpikir dengan mengacu pada anggaran tersebut sebelum mulai menyusun jawabannya. Anda hanya memerlukannya untuk mendapatkan pemikiran dari model yang tidak memiliki “adaptive thinking” (pemikiran adaptif).

## Kapan menggunakan pemikiran diperpanjang

Gunakan pemikiran diperpanjang ketika Anda:

* Memerlukan pemikiran dari model yang menolak pemikiran adaptif
* Memelihara kode yang menetapkan anggaran pemikiran, hingga Anda dapat memigrasikannya

Gunakan [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive) untuk semua hal lainnya, termasuk model apa pun yang menerima keduanya. Sesuaikan [effort](https://platform.claude.com/docs/id/build-with-claude/effort) ketika Anda menginginkan kendali atas kedalaman dan biaya pada model-model tersebut.

Menetapkan anggaran pemikiran hanya tersedia di Messages API. Dengan Managed Agents, atur [effort](https://platform.claude.com/docs/id/build-with-claude/effort) pada model agen.

## Apa yang dilakukan pemikiran diperpanjang

Dengan pemikiran diperpanjang, Claude berpikir di awal setiap giliran asisten, terlepas dari apakah permintaannya sulit atau tidak. Anggaran adalah target, bukan batas: Claude dapat berhenti jauh sebelum mencapainya, dan hanya `max_tokens` yang merupakan batas mutlak. Blok pemikiran, ringkasan, signature, dan penagihan bekerja sama seperti pada semua [pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking).

## Menetapkan anggaran pemikiran

Atur `thinking` ke `{"type": "enabled"}` dengan `budget_tokens`. Anggaran harus minimal 1.024 token dan kurang dari `max_tokens`, sehingga jawaban memiliki ruang.

<CodeGroup>
  ```bash cURL wrap
  # Token berasal dari ant auth login. Workload atau pemegang kunci mengirimkan kredensialnya sendiri.
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-haiku-4-5",
      "max_tokens": 16000,
      "thinking": {"type": "enabled", "budget_tokens": 10000},
      "messages": [{
        "role": "user",
        "content": "A $120 jacket is 25% off, and I have a $15 coupon. Sales tax is 8%. Which should the store apply first for the lowest total, and what do I pay?"
      }]
    }'
  ```

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-haiku-4-5
  max_tokens: 16000
  thinking:
    type: enabled
    budget_tokens: 10000
  messages:
    - role: user
      content: >-
        A $120 jacket is 25% off, and I have a $15 coupon. Sales
        tax is 8%. Which should the store apply first for the
        lowest total, and what do I pay?
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  prompt = (
      "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      "tax is 8%. Which should the store apply first for the "
      "lowest total, and what do I pay?"
  )

  response = client.messages.create(
      model="claude-haiku-4-5",
      max_tokens=16000,
      thinking={"type": "enabled", "budget_tokens": 10000},
      messages=[{"role": "user", "content": prompt}],
  )

  for block in response.content:
      match block.type:
          case "thinking":
              print(f"Thinking: {block.thinking}\n")
          case "text":
              print(f"Answer: {block.text}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const prompt =
    "A $120 jacket is 25% off, and I have a $15 coupon. Sales " +
    "tax is 8%. Which should the store apply first for the " +
    "lowest total, and what do I pay?";

  const response = await client.messages.create({
    model: "claude-haiku-4-5",
    max_tokens: 16000,
    thinking: { type: "enabled", budget_tokens: 10000 },
    messages: [{ role: "user", content: prompt }]
  });

  for (const block of response.content) {
    switch (block.type) {
      case "thinking":
        console.log(`Thinking: ${block.thinking}\n`);
        break;
      case "text":
        console.log(`Answer: ${block.text}`);
        break;
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var prompt =
      "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      + "tax is 8%. Which should the store apply first for the "
      + "lowest total, and what do I pay?";

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeHaiku4_5,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigEnabled { BudgetTokens = 10000 },
      Messages = [new UserMessageParam { Content = prompt }],
  });

  foreach (var block in response.Content)
  {
      if (block.TryPickThinking(out var thinking))
      {
          Console.WriteLine($"Thinking: {thinking.Thinking}\n");
      }
      else if (block.TryPickText(out var text))
      {
          Console.WriteLine($"Answer: {text.Text}");
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  prompt := "A $120 jacket is 25% off, and I have a $15 coupon. Sales " +
  	"tax is 8%. Which should the store apply first for the " +
  	"lowest total, and what do I pay?"

  params := anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeHaiku4_5,
  	MaxTokens: 16000,
  	Thinking:  anthropic.ThinkingConfigParamOfEnabled(10000),
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
  	},
  }
  response, err := client.Messages.New(context.Background(), params)
  if err != nil {
  	log.Fatal(err)
  }

  for _, block := range response.Content {
  	switch block := block.AsAny().(type) {
  	case anthropic.ThinkingBlock:
  		fmt.Printf("Thinking: %s\n\n", block.Thinking)
  	case anthropic.TextBlock:
  		fmt.Printf("Answer: %s\n", block.Text)
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  String prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      + "tax is 8%. Which should the store apply first for the "
      + "lowest total, and what do I pay?";

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_HAIKU_4_5)
      .maxTokens(16000L)
      .enabledThinking(10000L)
      .addUserMessage(prompt)
      .build();

  Message response = client.messages().create(params);

  for (var block : response.content()) {
      block.thinking().ifPresent(thinking ->
          IO.println("Thinking: " + thinking.thinking() + "\n"));
      block.text().ifPresent(text -> IO.println("Answer: " + text.text()));
  }
  ```

  ```php PHP
  $client = new Client();

  $prompt = 'A $120 jacket is 25% off, and I have a $15 coupon. Sales '
      . 'tax is 8%. Which should the store apply first for the '
      . 'lowest total, and what do I pay?';

  $response = $client->messages->create(
      model: Model::CLAUDE_HAIKU_4_5,
      maxTokens: 16000,
      thinking: ['type' => 'enabled', 'budgetTokens' => 10000],
      messages: [['role' => 'user', 'content' => $prompt]],
  );

  foreach ($response->content as $block) {
      switch (true) {
          case $block instanceof \Anthropic\Messages\ThinkingBlock:
              echo "Thinking: {$block->thinking}\n\n";
              break;
          case $block instanceof \Anthropic\Messages\TextBlock:
              echo "Answer: {$block->text}\n";
              break;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales " \
    "tax is 8%. Which should the store apply first for the " \
    "lowest total, and what do I pay?"

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_HAIKU_4_5,
    max_tokens: 16_000,
    thinking: {type: :enabled, budget_tokens: 10_000},
    messages: [{role: "user", content: prompt}]
  )

  response.content.each do |block|
    case block
    when Anthropic::Models::ThinkingBlock
      puts "Thinking: #{block.thinking}\n\n"
    when Anthropic::Models::TextBlock
      puts "Answer: #{block.text}"
    end
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales \
      tax is 8%. Which should the store apply first for the \
      lowest total, and what do I pay?";

  let params = MessageCreateParams::builder()
      .model(Model::ClaudeHaiku4_5)
      .max_tokens(16_000)
      .messages([MessageParam::user(prompt)])
      .thinking(ThinkingConfigEnabled::new(10_000))
      .build();
  let response = client.messages().create(params).await?;

  for block in &response.content {
      match block {
          ContentBlock::Thinking(block) => {
              println!("Thinking: {}\n", block.thinking)
          }
          ContentBlock::Text(block) => println!("Answer: {}", block.text),
          _ => {}
      }
  }
  ```
</CodeGroup>

## Menyetel anggaran

Mulailah mendekati 1.024 token untuk tugas singkat dan 16.000 atau lebih untuk tugas kompleks, lalu sesuaikan berdasarkan hasil Anda. Anggaran yang lebih besar memungkinkan penalaran yang lebih banyak, dengan hasil yang semakin berkurang dan latensi yang lebih tinggi. Baca `usage.output_tokens_details.thinking_tokens` untuk melihat berapa banyak yang digunakan Claude.

## Beralih ke pemikiran adaptif

Hapus anggaran, atur type ke `"adaptive"`, dan pilih tingkat effort. [Migrasi pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/migration) berisi langkah-langkahnya dan perilaku yang berubah.

## Pertimbangan

* **Caching:** Mengubah anggaran di antara permintaan membuat pesan yang di-cache mengalami miss. Pertahankan satu anggaran untuk satu percakapan.
* **Penggunaan alat:** Dengan pemikiran diperpanjang, pemanggilan alat yang dipaksakan mengembalikan error, dan pemikiran di antara pemanggilan alat memerlukan beta. [Referensi pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference) berisi kedua aturan tersebut.
* **Permintaan panjang:** Untuk anggaran di atas 32.000 token, gunakan [pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing) untuk menghindari timeout.
* **Pre-warming cache:** Permintaan dengan `max_tokens` diatur ke 0 tidak dapat memiliki anggaran, sehingga [pre-warming cache](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#pre-warming-the-cache) tidak berfungsi dengan pemikiran diperpanjang.

## Selengkapnya tentang pemikiran diperpanjang

<CardGroup cols={2}>
  <Card title="Migrasi" icon="arrow-right" href="https://platform.claude.com/docs/id/build-with-claude/extended-thinking/migration">
    Pindahkan permintaan yang menetapkan `budget_tokens` ke pemikiran adaptif dan effort.
  </Card>

  <Card title="Pemecahan masalah" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/extended-thinking/troubleshooting">
    Perbaiki error terkait `budget_tokens` dan `"enabled"`, serta pemikiran yang tidak muncul di antara pemanggilan alat.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Referensi pemikiran diperpanjang" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference">
    Aturan anggaran, dukungan model, interleaving, struktur giliran, dan caching untuk pemikiran diperpanjang.
  </Card>
</CardGroup>

## Ketersediaan

Pemikiran diperpanjang tersedia atau tidak digunakan lagi di model tertentu.

### Dukungan API

* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Tidak tersedia. Pada model Claude 4.5, Managed Agents mengaktifkan sendiri pemikiran manual dengan anggaran tetap yang tidak dapat Anda ubah. Pada model yang lebih baru, Managed Agents menggunakan pemikiran adaptif. Gunakan [Effort](https://platform.claude.com/docs/id/build-with-claude/effort) sebagai gantinya.

#### Claude API

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Mythos Preview, [Claude Opus 4.5](https://platform.claude.com/docs/id/models/opus-4-5/overview), [Claude Haiku 4.5](https://platform.claude.com/docs/id/models/haiku-4-5/overview) |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tidak digunakan lagi | [Claude Opus 4.6](https://platform.claude.com/docs/id/models/opus-4-6/overview), [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/sonnet-4-6/overview) |

#### [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock), [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Haiku 4.5 |

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy), [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tidak digunakan lagi | Claude Opus 4.6, Claude Sonnet 4.6 |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Opus 4.5, Claude Haiku 4.5 |
