---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/extended-thinking/migration
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: d13bf507bad0f65b0ae5ae5b905a8fd812a8fa0934250b6144991a972429fee0
---

---
title: Migrasi pemikiran diperpanjang
url: https://platform.claude.com/docs/id/build-with-claude/extended-thinking/migration
description: Pindahkan permintaan yang menetapkan budget_tokens ke pemikiran adaptif dan effort.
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

Biarkan Claude membantu Anda dengan halaman ini

Migrasikan proyek yang sudah ada:

```text
/claude-api migrate dari pemikiran diperpanjang ke pemikiran adaptif dalam proyek ini, seperti yang dijelaskan https://platform.claude.com/docs/id/build-with-claude/extended-thinking/migration
```

Periksa apa yang akan rusak:

```text
/claude-api periksa apa yang berubah dalam proyek ini jika beralih dari pemikiran diperpanjang, seperti yang dijelaskan https://platform.claude.com/docs/id/build-with-claude/extended-thinking/migration. Jangan edit kode.
```

## Siapa yang perlu bermigrasi

Lakukan migrasi jika permintaan Anda menetapkan `thinking.type` ke `"enabled"` dan salah satu kondisi berikut berlaku:

* Anda memanggil Claude Opus 4.6 atau Claude Sonnet 4.6. Permintaan tetap berfungsi, tetapi “extended thinking” (pemikiran diperpanjang) sudah deprecated pada model-model ini.
* Anda beralih ke model Claude 4.7 atau yang lebih baru, seperti Claude Opus 5.6. Model-model ini mengembalikan error 400 untuk `"enabled"`.

Claude Opus 4.5 dan Claude Haiku 4.5 hanya memiliki pemikiran diperpanjang. Pertahankan `budget_tokens` di sana hingga Anda beralih ke model yang memiliki [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive). Claude Opus 4.5 sudah deprecated, dan [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations) memuat tanggal penghentian dan penggantinya.

## Ganti budget dengan pemikiran adaptif

Hapus `budget_tokens`, tetapkan tipe ke `"adaptive"`, dan atur kedalaman dengan `output_config.effort`. Sebelum perubahan, permintaan memiliki budget:

<CodeGroup>
  ```bash cURL wrap
  # Token berasal dari ant auth login. Workload atau pemegang kunci mengirimkan kredensialnya sendiri.
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-4-6",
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
  model: claude-sonnet-4-6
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
      model="claude-sonnet-4-6",
      max_tokens=16000,
      thinking={"type": "enabled", "budget_tokens": 10000},
      messages=[{"role": "user", "content": prompt}],
  )

  for block in response.content:
      if block.type == "text":
          print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const prompt =
    "A $120 jacket is 25% off, and I have a $15 coupon. Sales " +
    "tax is 8%. Which should the store apply first for the " +
    "lowest total, and what do I pay?";

  const response = await client.messages.create({
    model: "claude-sonnet-4-6",
    max_tokens: 16000,
    thinking: { type: "enabled", budget_tokens: 10000 },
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
      "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      + "tax is 8%. Which should the store apply first for the "
      + "lowest total, and what do I pay?";

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeSonnet4_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigEnabled { BudgetTokens = 10000 },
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
  ctx := context.Background()

  prompt := "A $120 jacket is 25% off, and I have a $15 coupon. Sales " +
  	"tax is 8%. Which should the store apply first for the " +
  	"lowest total, and what do I pay?"

  response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet4_6,
  	MaxTokens: 16000,
  	Thinking:  anthropic.ThinkingConfigParamOfEnabled(10000),
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
  	},
  })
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

  String prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      + "tax is 8%. Which should the store apply first for the "
      + "lowest total, and what do I pay?";

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_4_6)
      .maxTokens(16000L)
      .enabledThinking(10000L)
      .addUserMessage(prompt)
      .build();

  Message response = client.messages().create(params);

  for (var block : response.content()) {
      block.text().ifPresent(text -> IO.println(text.text()));
  }
  ```

  ```php PHP
  $client = new Client();

  $prompt = 'A $120 jacket is 25% off, and I have a $15 coupon. Sales '
      . 'tax is 8%. Which should the store apply first for the '
      . 'lowest total, and what do I pay?';

  $response = $client->messages->create(
      model: Model::CLAUDE_SONNET_4_6,
      maxTokens: 16000,
      thinking: ['type' => 'enabled', 'budgetTokens' => 10000],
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

  prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales " \
    "tax is 8%. Which should the store apply first for the " \
    "lowest total, and what do I pay?"

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_4_6,
    max_tokens: 16_000,
    thinking: {type: :enabled, budget_tokens: 10_000},
    messages: [{role: "user", content: prompt}]
  )

  response.content.each do |block|
    puts block.text if block.is_a?(Anthropic::Models::TextBlock)
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales \
      tax is 8%. Which should the store apply first for the \
      lowest total, and what do I pay?";

  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet4_6)
      .max_tokens(16_000)
      .messages([MessageParam::user(prompt)])
      .thinking(ThinkingConfigEnabled::new(10_000))
      .build();
  let response = client.messages().create(params).await?;

  // text() menggabungkan blok teks dan melewati jenis blok lainnya
  println!("{}", response.text());
  ```
</CodeGroup>

Setelah perubahan, effort mengontrol kedalaman:

<CodeGroup>
  ```bash cURL wrap
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-4-6",
      "max_tokens": 16000,
      "thinking": {"type": "adaptive"},
      "output_config": {"effort": "high"},
      "messages": [{
        "role": "user",
        "content": "A $120 jacket is 25% off, and I have a $15 coupon. Sales tax is 8%. Which should the store apply first for the lowest total, and what do I pay?"
      }]
    }'
  ```

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-sonnet-4-6
  max_tokens: 16000
  thinking:
    type: adaptive
  output_config:
    effort: high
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
      model="claude-sonnet-4-6",
      max_tokens=16000,
      thinking={"type": "adaptive"},
      output_config={"effort": "high"},
      messages=[{"role": "user", "content": prompt}],
  )

  for block in response.content:
      if block.type == "text":
          print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const prompt =
    "A $120 jacket is 25% off, and I have a $15 coupon. Sales " +
    "tax is 8%. Which should the store apply first for the " +
    "lowest total, and what do I pay?";

  const response = await client.messages.create({
    model: "claude-sonnet-4-6",
    max_tokens: 16000,
    thinking: { type: "adaptive" },
    output_config: { effort: "high" },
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
      "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      + "tax is 8%. Which should the store apply first for the "
      + "lowest total, and what do I pay?";

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeSonnet4_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive(),
      OutputConfig = new OutputConfig { Effort = Effort.High },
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
  ctx := context.Background()

  prompt := "A $120 jacket is 25% off, and I have a $15 coupon. Sales " +
  	"tax is 8%. Which should the store apply first for the " +
  	"lowest total, and what do I pay?"

  response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet4_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
  	},
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortHigh,
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
  	},
  })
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

  String prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      + "tax is 8%. Which should the store apply first for the "
      + "lowest total, and what do I pay?";

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_4_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder().build())
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.HIGH)
          .build())
      .addUserMessage(prompt)
      .build();

  Message response = client.messages().create(params);

  for (var block : response.content()) {
      block.text().ifPresent(text -> IO.println(text.text()));
  }
  ```

  ```php PHP
  $client = new Client();

  $prompt = 'A $120 jacket is 25% off, and I have a $15 coupon. Sales '
      . 'tax is 8%. Which should the store apply first for the '
      . 'lowest total, and what do I pay?';

  $response = $client->messages->create(
      model: Model::CLAUDE_SONNET_4_6,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive'],
      outputConfig: ['effort' => 'high'],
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

  prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales " \
    "tax is 8%. Which should the store apply first for the " \
    "lowest total, and what do I pay?"

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_4_6,
    max_tokens: 16_000,
    thinking: {type: :adaptive},
    output_config: {effort: :high},
    messages: [{role: "user", content: prompt}]
  )

  response.content.each do |block|
    puts block.text if block.is_a?(Anthropic::Models::TextBlock)
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales \
      tax is 8%. Which should the store apply first for the \
      lowest total, and what do I pay?";

  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet4_6)
      .max_tokens(16_000)
      .messages([MessageParam::user(prompt)])
      .thinking(ThinkingConfigAdaptive::new())
      .output_config(OutputConfig::new().effort(EffortLevel::High))
      .build();
  let response = client.messages().create(params).await?;

  // text() menggabungkan blok teks dan melewati jenis blok lainnya
  println!("{}", response.text());
  ```
</CodeGroup>

Permintaan pertama setelah perubahan tidak mengenai cache prompt, karena pengaturan pemikiran merupakan bagian dari prompt yang di-cache.

## Pilih tingkat effort

Mulailah dari tingkat untuk model Anda di [Tingkat effort yang direkomendasikan](https://platform.claude.com/docs/id/build-with-claude/effort#recommended-effort-levels), di halaman Effort. Jangan menerjemahkan budget menjadi suatu tingkat. Bandingkan tingkat-tingkat tersebut pada evaluasi Anda sendiri, seperti dalam [Membandingkan tingkat effort](https://platform.claude.com/docs/id/build-with-claude/thinking/examples/comparing-effort-levels).

## Hapus beta pemikiran berselang

Hapus `interleaved-thinking-2025-05-14` dari daftar beta Anda. Pemikiran adaptif sudah mencakup [pemikiran berselang](https://platform.claude.com/docs/id/build-with-claude/thinking/interleaved) tanpa beta.

## Tangani respons tanpa pemikiran

Perbarui kode yang mengharapkan blok pemikiran di setiap respons.

| Perilaku | Pemikiran diperpanjang | Pemikiran adaptif |
| ----- | ----- | ----- |
| Kapan Claude berpikir | Di awal setiap giliran asisten | Saat permintaan membutuhkannya |
| Kedalaman | `budget_tokens` | `output_config.effort` |
| Berpikir di antara pemanggilan alat | Dengan beta, pada model di [Interleaving berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference#interleaving-by-model) | Selalu memungkinkan |
| Giliran asisten terakhir | Harus dimulai dengan blok pemikiran | Dapat dimulai dengan blok apa pun |
| Penggunaan alat yang dipaksakan | Mengembalikan error | Bergantung pada model |

Jika Anda juga mengganti model, periksa dua default. Model Claude 4.7 dan yang lebih baru mengembalikan teks pemikiran kosong hingga Anda menetapkan `display` ke `"summarized"`. Model Claude 4.6 dan yang lebih baru menyimpan blok pemikiran sebelumnya dalam konteks dan menagihnya sebagai input, sedangkan Claude Haiku 4.5 menghapusnya.

## Uji sebelum memindahkan lalu lintas

Jalankan sampel permintaan nyata. Bandingkan kualitas jawaban, “latency” (latensi), dan `usage.output_tokens_details.thinking_tokens` dengan hasil Anda sebelumnya. Jika respons berakhir dengan `stop_reason` bernilai `max_tokens`, naikkan `max_tokens` atau turunkan tingkat effort.

## Daftar periksa

* [ ] Hapus `budget_tokens` dan tetapkan `thinking.type` ke `"adaptive"`.
* [ ] Tetapkan `output_config.effort` berdasarkan evaluasi Anda sendiri.
* [ ] Hapus beta `interleaved-thinking-2025-05-14`.
* [ ] Baca respons berdasarkan tipe blok, dengan atau tanpa pemikiran.
* [ ] Tetapkan `display` jika Anda menampilkan teks pemikiran.
* [ ] Pastikan `max_tokens` menyisakan ruang untuk pemikiran dan jawaban.

## Versi sebelumnya

Untuk melakukan rollback pada Claude Opus 4.6 atau Claude Sonnet 4.6, pulihkan budget di antara giliran. Permintaan berikutnya tidak mengenai cache. Model Claude 4.7 dan yang lebih baru tidak memiliki rollback, karena model tersebut menolak `"enabled"`. Untuk tanggal penghentian, lihat [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations).

## Selengkapnya tentang pemikiran diperpanjang

<CardGroup cols={2}>
  <Card title="Pemikiran diperpanjang" icon="clock" href="https://platform.claude.com/docs/id/build-with-claude/extended-thinking">
    Pengaturan deprecated untuk model-model sebelumnya. Tetapkan anggaran pemikiran tetap dengan `budget_tokens` di mana pemikiran adaptif tidak tersedia.
  </Card>

  <Card title="Pemecahan masalah" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/extended-thinking/troubleshooting">
    Perbaiki error terkait `budget_tokens` dan `"enabled"`, serta pemikiran yang hilang di antara pemanggilan alat.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Referensi pemikiran diperpanjang" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference">
    Aturan budget, dukungan model, interleaving, struktur giliran, dan caching untuk pemikiran diperpanjang.
  </Card>
</CardGroup>
