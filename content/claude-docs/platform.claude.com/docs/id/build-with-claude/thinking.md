---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 628d125cffd1d774a9cd549770d8bff7b2c574f2a89cf14193852b6296f915fd
---

---
title: Pemikiran
url: https://platform.claude.com/docs/id/build-with-claude/thinking
description: Biarkan Claude bernalar melalui suatu masalah sebelum menjawab, dan pilih seberapa banyak penalaran tersebut yang Anda lihat.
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

Biarkan Claude membantu Anda dengan halaman ini

Tambahkan ke proyek saya:

```text
/claude-api tangani blok pemikiran dengan benar dalam proyek ini, seperti yang dijelaskan https://platform.claude.com/docs/id/build-with-claude/thinking
```

Explain it:

```text
Baca https://platform.claude.com/docs/id/build-with-claude/thinking dan jelaskan apa itu pemikiran dan bagaimana pemikiran akan membantu aplikasi saya
```

Pemikiran memungkinkan Claude mengerjakan suatu masalah sebelum menjawab, seperti cara seseorang menggunakan kertas coretan. Claude menentukan seberapa banyak pemikiran yang dibutuhkan setiap permintaan dan memisahkan pekerjaan tersebut dari jawaban. Tugas dengan beberapa langkah, seperti debugging, analisis, dan pekerjaan agen, paling banyak mendapat manfaat darinya.

## Kapan menyesuaikan pemikiran

Sesuaikan pemikiran ketika Anda:

* Ingin melihat bagaimana Claude mencapai suatu jawaban
* Mendapatkan jawaban yang dangkal untuk pertanyaan yang sulit
* Membayar lebih banyak penalaran daripada yang dibutuhkan permintaan rutin
* Menjalankan tugas agen yang panjang, dan pengguna tidak dapat mengetahui apa yang sedang terjadi

Secara default, Claude berpikir ketika suatu permintaan membutuhkannya, dan respons tidak menyertakan teks pemikiran tersebut. Pertahankan default jika Anda hanya menampilkan jawaban, serta kualitas dan biayanya memenuhi kebutuhan Anda. Gunakan [mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) jika Anda ingin respons yang sama ditulis lebih cepat.

## Apa yang dilakukan pemikiran

Claude menulis respons satu token pada satu waktu, dan sebuah token adalah sebuah kata atau bagian dari kata. Tanpa pemikiran, kata-kata pertama sudah merupakan jawaban. Claude tidak memiliki ruang untuk menguji suatu gagasan atau menangkap kesalahan terlebih dahulu.

Pemikiran memberi Claude ruang tersebut. Sebelum menjawab, Claude menyatakan ulang masalahnya, menguji berbagai pendekatan, memeriksa hasil, dan meninggalkan jalur yang tidak bertahan. Kemudian, ia menulis jawaban dari pekerjaan tersebut. Pemikiran tidak menambahkan fakta: Claude tetap bekerja dari prompt Anda, hasil alat, dan pelatihannya.

![Percakapan: Claude membandingkan kedua urutan dalam blok pemikiran, lalu memberikan jawaban dalam bloknya sendiri](https://platform.claude.com/docs/id/images/thinking-conversation.svg)

Percakapan dalam tiga bagian. Pengguna bertanya apakah diskon 25% atau kupon $15 yang harus diterapkan lebih dulu pada jaket seharga $120 dengan pajak 8%. Dalam blok pemikiran, Claude menghitung kedua urutan: diskon lebih dulu menghasilkan $75,00, dan kupon lebih dulu menghasilkan $78,75. Kemudian, dalam bloknya sendiri, Claude menjawab: terapkan diskon lebih dulu, dan bayar $81,00.

Jumlah pemikiran menyesuaikan dengan permintaan. Dengan [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive), Claude berpikir sedikit atau tidak sama sekali untuk pertanyaan satu fakta, dan panjang lebar untuk bug yang rumit. Saat menggunakan alat, Claude juga dapat berpikir setelah setiap hasil, yang disebut [pemikiran berselang](https://platform.claude.com/docs/id/build-with-claude/thinking/interleaved).

Pemikiran dikembalikan dalam blok pemikiran, sebelum jawaban. Sebuah blok berisi ringkasan atau tanpa teks, tidak pernah pemikiran mentah. Blok tersebut juga berisi signature, salinan terenkripsi dari pemikiran lengkap yang dapat dilanjutkan Claude pada giliran berikutnya.

## Mendapatkan respons dengan pemikiran

Tetapkan `thinking` ke `{"type": "adaptive"}` dan baca respons berdasarkan tipe blok, karena blok pertama tidak selalu merupakan jawaban. Pemikiran dihitung terhadap `max_tokens`, jadi sisakan ruang untuk keduanya.

<CodeGroup>
  ```bash cURL wrap
  # Token berasal dari ant auth login. Workload atau pemegang kunci mengirimkan kredensialnya sendiri.
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "thinking": {"type": "adaptive"},
      "messages": [{
        "role": "user",
        "content": "A $120 jacket is 25% off, and I have a $15 coupon. Sales tax is 8%. Which should the store apply first for the lowest total, and what do I pay?"
      }]
    }'
  ```

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 16000
  thinking:
    type: adaptive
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
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive"},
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
    model: "claude-opus-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive" },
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
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive(),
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

  prompt := "A $120 jacket is 25% off, and I have a $15 coupon. Sales " +
  	"tax is 8%. Which should the store apply first for the " +
  	"lowest total, and what do I pay?"

  params := anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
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

  String prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      + "tax is 8%. Which should the store apply first for the "
      + "lowest total, and what do I pay?";

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder().build())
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
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive'],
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
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16_000,
    thinking: {type: :adaptive},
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
      .model(Model::ClaudeOpus5_6)
      .max_tokens(16_000)
      .messages([MessageParam::user(prompt)])
      .thinking(ThinkingConfigAdaptive::new())
      .build();
  let response = client.messages().create(params).await?;

  // text() menggabungkan blok teks dan melewati jenis blok lainnya
  println!("{}", response.text());
  ```
</CodeGroup>

```json Response wrap
{
  "content": [
    {
      "type": "thinking",
      "thinking": "",
      "signature": "EosnCkYICxIMMb3LzNrMu..."
    },
    {
      "type": "text",
      "text": "**Apply the 25% discount first, then the $15 coupon.** You'll pay **$81.00**. ..."
    }
  ]
}
```

Blok pemikiran memiliki signature dan tidak memiliki teks, karena teksnya disembunyikan secara default.

## Menampilkan ringkasan pemikiran

Tetapkan `display` ke `"summarized"` untuk mengisi setiap blok pemikiran dengan ringkasan yang dapat dibaca. Gunakan ringkasan untuk menampilkan penalaran Claude kepada pengguna atau untuk men-debug prompt. Biayanya sama dengan atau tanpa ringkasan.

<CodeGroup>
  ```bash cURL wrap
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "thinking": {"type": "adaptive", "display": "summarized"},
      "messages": [{
        "role": "user",
        "content": "A $120 jacket is 25% off, and I have a $15 coupon. Sales tax is 8%. Which should the store apply first for the lowest total, and what do I pay?"
      }]
    }'
  ```

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 16000
  thinking:
    type: adaptive
    display: summarized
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
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive", "display": "summarized"},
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
    model: "claude-opus-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive", display: "summarized" },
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
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive { Display = Display.Summarized },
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
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{
  			Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
  		},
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
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder()
          .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
          .build())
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
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive', 'display' => 'summarized'],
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
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16_000,
    thinking: {type: :adaptive, display: :summarized},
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
      .model(Model::ClaudeOpus5_6)
      .max_tokens(16_000)
      .messages([MessageParam::user(prompt)])
      .thinking(ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized))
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

Untuk menampilkan ringkasan dalam stream, ikuti [Streaming ringkasan pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/examples/streaming-thinking-summaries). Pada Claude Opus 5.6 dan Claude Sonnet 5.6, ringkasan [tiba setelah penalaran berakhir](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream). Untuk menampilkan baris status singkat saat Claude berpikir, gunakan [judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/titles).

## Menyetel seberapa banyak Claude berpikir

Sesuaikan [effort](https://platform.claude.com/docs/id/build-with-claude/effort) untuk mengubah seberapa mudah dan seberapa dalam Claude berpikir. Naikkan ketika jawaban dangkal dan turunkan ketika permintaan rutin terlalu mahal atau terlalu lama. Untuk satu giliran yang sulit atau rutin, [arahkan pemikiran dari prompt](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive#steer-thinking-from-the-prompt).

## Melanjutkan percakapan

Tambahkan seluruh respons ke `messages`, termasuk blok pemikiran, agar Claude mempertahankan penalaran sebelumnya. Kirimkan blok tanpa diubah, bahkan yang kosong. Blok tersebut wajib ketika Anda mengembalikan hasil alat, sesuai aturan dalam [Pemikiran dengan penggunaan alat](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/tool-use).

<CodeGroup exclude="shell">
  ```python Python
  client = anthropic.Anthropic()

  messages: list[MessageParam] = [
      {
          "role": "user",
          "content": "A $120 jacket is 25% off, and I have a $15 coupon. "
          "Sales tax is 8%. Which should the store apply first for "
          "the lowest total, and what do I pay?",
      }
  ]

  first = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive"},
      messages=messages,
  )

  messages.append({"role": "assistant", "content": first.content})
  messages.append({"role": "user", "content": "What if the coupon is $30?"})

  second = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive"},
      messages=messages,
  )

  for block in second.content:
      if block.type == "text":
          print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const messages: Anthropic.MessageParam[] = [
    {
      role: "user",
      content:
        "A $120 jacket is 25% off, and I have a $15 coupon. " +
        "Sales tax is 8%. Which should the store apply first for " +
        "the lowest total, and what do I pay?"
    }
  ];

  const first = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive" },
    messages
  });

  messages.push({ role: "assistant", content: first.content });
  messages.push({ role: "user", content: "What if the coupon is $30?" });

  const second = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive" },
    messages
  });

  for (const block of second.content) {
    if (block.type === "text") {
      console.log(block.text);
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  List<MessageParam> messages =
  [
      new UserMessageParam
      {
          Content = "A $120 jacket is 25% off, and I have a $15 coupon. "
              + "Sales tax is 8%. Which should the store apply first for "
              + "the lowest total, and what do I pay?",
      },
  ];

  Task<Message> Send() => client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive(),
      Messages = messages,
  });

  var first = await Send();

  messages.Add(new AssistantMessageParam
  {
      Content = first.Content
          .Select(block => new ContentBlockParam(block.Json))
          .ToList(),
  });
  messages.Add(new UserMessageParam { Content = "What if the coupon is $30?" });

  var second = await Send();

  foreach (var block in second.Content)
  {
      if (block.TryPickText(out var text))
      {
          Console.WriteLine(text.Text);
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  prompt := "A $120 jacket is 25% off, and I have a $15 coupon. " +
  	"Sales tax is 8%. Which should the store apply first for " +
  	"the lowest total, and what do I pay?"

  params := anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
  	},
  }

  first, err := client.Messages.New(context.Background(), params)
  if err != nil {
  	log.Fatal(err)
  }

  params.Messages = append(params.Messages,
  	first.ToParam(),
  	anthropic.NewUserMessage(
  		anthropic.NewTextBlock("What if the coupon is $30?"),
  	),
  )

  second, err := client.Messages.New(context.Background(), params)
  if err != nil {
  	log.Fatal(err)
  }

  for _, block := range second.Content {
  	if text, ok := block.AsAny().(anthropic.TextBlock); ok {
  		fmt.Println(text.Text)
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams.Builder params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder().build())
      .addUserMessage("A $120 jacket is 25% off, and I have a $15 coupon. "
          + "Sales tax is 8%. Which should the store apply first for "
          + "the lowest total, and what do I pay?");

  Message first = client.messages().create(params.build());

  params.addMessage(first);
  params.addUserMessage("What if the coupon is $30?");

  Message second = client.messages().create(params.build());

  for (var block : second.content()) {
      block.text().ifPresent(text -> IO.println(text.text()));
  }
  ```

  ```php PHP
  $client = new Client();

  $messages = [
      [
          'role' => 'user',
          'content' => 'A $120 jacket is 25% off, and I have a $15 coupon. '
              . 'Sales tax is 8%. Which should the store apply first for '
              . 'the lowest total, and what do I pay?',
      ],
  ];

  $first = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive'],
      messages: $messages,
  );

  $messages[] = AssistantMessageParam::fromArray(['content' => $first->content]);
  $messages[] = ['role' => 'user', 'content' => 'What if the coupon is $30?'];

  $second = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive'],
      messages: $messages,
  );

  foreach ($second->content as $block) {
      if ($block instanceof \Anthropic\Messages\TextBlock) {
          echo $block->text, PHP_EOL;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  messages = [
    {
      role: "user",
      content: "A $120 jacket is 25% off, and I have a $15 coupon. " \
        "Sales tax is 8%. Which should the store apply first for " \
        "the lowest total, and what do I pay?"
    }
  ]

  first = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16_000,
    thinking: {type: :adaptive},
    messages: messages
  )

  messages << {role: "assistant", content: first.content}
  messages << {role: "user", content: "What if the coupon is $30?"}

  second = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16_000,
    thinking: {type: :adaptive},
    messages: messages
  )

  second.content.each do |block|
    puts block.text if block.is_a?(Anthropic::Models::TextBlock)
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let prompt = "A $120 jacket is 25% off, and I have a $15 coupon. \
      Sales tax is 8%. Which should the store apply first for \
      the lowest total, and what do I pay?";

  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(16_000)
      .messages([MessageParam::user(prompt)])
      .thinking(ThinkingConfigAdaptive::new())
      .build();
  let first = client.messages().create(&params).await?;

  let params = params
      .add_message(first)
      .add_message(MessageParam::user("What if the coupon is $30?"));
  let second = client.messages().create(params).await?;

  println!("{}", second.text());
  ```
</CodeGroup>

## Menampilkan progres selama penggunaan alat

Tampilkan [pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates) sebagai baris status sementara penalaran tetap tersembunyi. Pembaruan tersebut adalah catatan singkat yang ditulis Claude di antara pemanggilan alat, tentang apa yang ditemukannya dan apa yang akan dilakukan selanjutnya.

## Managed Agents

Di Managed Agents, pemikiran selalu aktif, dan agen tidak memiliki field `thinking`. Tetapkan [effort](https://platform.claude.com/docs/id/build-with-claude/effort) pada model agen untuk menyetelnya. Sebuah sesi melaporkan pemikiran dengan event `agent.thinking`, salah satu [event sesi](https://platform.claude.com/docs/id/managed-agents/events-and-streaming). Event tersebut tidak memiliki teks.

## Pertimbangan

* **Biaya:** Anda membayar semua pemikiran sebagai token output, baik Anda melihatnya maupun tidak. [Harga pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/pricing) menunjukkan cara mengukur dan membatasinya.
* **Jawaban terpotong:** Pemikiran yang panjang dapat menghabiskan seluruh `max_tokens` sebelum jawaban dimulai. Naikkan batasnya atau turunkan effort. [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption) memungkinkan Claude melanjutkan penalaran yang sama dalam permintaan lain.
* **Konteks:** Blok pemikiran sebelumnya tetap berada dalam percakapan dan dihitung sebagai input. [Pembersihan blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/context-editing#thinking-block-clearing) membebaskan ruang tersebut.
* **Caching:** Mengubah tipe pemikiran di antara permintaan membuat pesan yang di-cache mengalami miss. [Konteks dan caching pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/context-and-caching) mencantumkan apa yang dibatalkan oleh setiap perubahan.
* **Riwayat yang diedit:** Mengubah prompt sistem, alat, atau pesan sebelumnya dapat membuat blok pemikiran berikutnya tidak valid. [Pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking) menjelaskan suntingan mana yang aman.
* **Konflik:** Pemanggilan alat paksa atau prefill akan melewatkan pemikiran atau mengembalikan error. [Field permintaan lainnya](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#other-request-fields), dalam Konfigurasi pemikiran, mencantumkan perilaku setiap field.
* **Kasus khusus:** [Pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking), anggaran token tetap, sudah usang dan hanya untuk model-model sebelumnya. Beberapa model memungkinkan Anda [menonaktifkan pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off), tetapi menurunkan effort adalah langkah pertama yang lebih baik.

## Selengkapnya tentang pemikiran

<CardGroup cols={2}>
  <Card title="Harga" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/thinking/pricing">
    Cara token pemikiran ditagih, di mana respons melaporkannya, dan cara membatasi biaya pemikiran.
  </Card>

  <Card title="Pemecahan masalah" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting">
    Perbaiki blok pemikiran yang kosong atau hilang, jawaban yang terpotong, cache hit yang hilang, dan error tentang blok pemikiran.
  </Card>

  <Card title="FAQ" icon="help" href="https://platform.claude.com/docs/id/build-with-claude/thinking/faq">
    Jawaban singkat tentang apa yang ditampilkan pemikiran, berapa biayanya, serta apa yang perlu disimpan dan dikirimkan kembali.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Konfigurasi pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration">
    Field `thinking`, apa yang dilakukan setiap model dengan setiap nilai, default display, dan batasan yang berlaku dengan pemikiran.
  </Card>

  <Card title="Blok pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks">
    Blok pemikiran dan blok pemikiran yang disamarkan dalam respons, ringkasan dan signature-nya, cara blok tersebut di-stream, dan cara mengirimkannya kembali.
  </Card>

  <Card title="Pemikiran dengan penggunaan alat" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/tool-use">
    Cara kerja pemikiran dalam loop alat, dengan blok yang perlu dikirimkan kembali, perubahan selama giliran, pilihan alat, dan di mana pemikiran muncul.
  </Card>

  <Card title="Konteks dan caching pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/context-and-caching">
    Blok pemikiran sebelumnya mana yang dipertahankan setiap model, bagaimana pemikiran dihitung terhadap jendela konteks, dan apa yang membatalkan cache prompt.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Streaming ringkasan pemikiran" icon="lightbulb" href="https://platform.claude.com/docs/id/build-with-claude/thinking/examples/streaming-thinking-summaries">
    Tampilkan ringkasan pemikiran Claude saat tiba, lalu jawabannya.
  </Card>

  <Card title="Membangun agen yang berpikir di seluruh panggilan alat" icon="graduation-cap" href="https://platform.claude.com/docs/id/build-with-claude/thinking/examples/think-with-tools-across-turns">
    Bangun agen inventaris kecil yang bernalar di antara pemanggilan alat dan mempertahankan penalarannya dari satu giliran ke giliran berikutnya.
  </Card>
</CardGroup>

## Pelajari lebih lanjut

<CardGroup cols={2}>
  <Card title="Bekerja dengan blok pemikiran" icon="book" href="https://platform.claude.com/cookbook/extended-thinking-extended-thinking">
    Gunakan pemikiran adaptif, baca dan stream penalaran Claude, serta hitung token yang digunakannya.
  </Card>

  <Card title="Menggunakan pemikiran dengan alat" icon="book" href="https://platform.claude.com/cookbook/extended-thinking-extended-thinking-with-tool-use">
    Gabungkan pemikiran adaptif dengan satu atau beberapa pemanggilan alat, dan kirimkan kembali blok pemikiran dengan benar.
  </Card>
</CardGroup>

## Topik terkait

<CardGroup cols={2}>
  <Card title="Effort" icon="sliders" href="https://platform.claude.com/docs/id/build-with-claude/effort">
    Kendalikan berapa banyak token yang digunakan Claude untuk sebuah respons, dan seimbangkan kedalaman dengan kecepatan dan biaya pada satu model.
  </Card>

  <Card title="Pemikiran yang dipertahankan" icon="stack" href="https://platform.claude.com/docs/id/build-with-claude/preserved-thinking">
    Pemeriksaan yang menentukan apakah Claude dapat menggunakan blok pemikiran yang Anda kirimkan kembali dari giliran sebelumnya.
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

Untuk nilai default dan nilai yang diterima setiap model, lihat [Konfigurasi pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration).
