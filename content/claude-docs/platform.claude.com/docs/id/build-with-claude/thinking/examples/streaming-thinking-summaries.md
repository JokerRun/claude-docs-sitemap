---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking/examples/streaming-thinking-summaries
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: ab97007c657aa0bb249b825486a4a09968978a50d78343382b87b90bb7896f77
---

---
title: Streaming ringkasan pemikiran
url: https://platform.claude.com/docs/id/build-with-claude/thinking/examples/streaming-thinking-summaries
description: Tampilkan ringkasan pemikiran Claude saat tiba, lalu jawabannya.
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

Lakukan streaming ringkasan [pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking) Claude untuk menunjukkan kepada orang-orang bagaimana Claude mencapai jawabannya.

## Cetak pemikiran dan teks saat tiba

Permintaan mengatur `display` ke `"summarized"`, dan loop mencetak event `thinking_delta` secara terpisah dari event `text_delta`.

<CodeGroup>
  ```bash cURL wrap
  # Token berasal dari ant auth login. Workload atau pemegang kunci mengirimkan kredensialnya sendiri.
  curl -N https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "stream": true,
      "thinking": {"type": "adaptive", "display": "summarized"},
      "messages": [{
        "role": "user",
        "content": "A $120 jacket is 25% off, and I have a $15 coupon. Sales tax is 8%. Which should the store apply first for the lowest total, and what do I pay?"
      }]
    }'
  ```

  ```bash CLI
  ant messages create --stream <<'YAML'
  model: claude-opus-5-6
  max_tokens: 16000
  thinking:
    type: adaptive
    display: summarized
  messages:
    - role: user
      content: >-
        A $120 jacket is 25% off, and I have a $15 coupon.
        Sales tax is 8%. Which should the store apply first for
        the lowest total, and what do I pay?
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  prompt = (
      "A $120 jacket is 25% off, and I have a $15 coupon. "
      "Sales tax is 8%. Which should the store apply first for "
      "the lowest total, and what do I pay?"
  )

  with client.messages.stream(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive", "display": "summarized"},
      messages=[{"role": "user", "content": prompt}],
  ) as stream:
      for event in stream:
          match event.type:
              case "content_block_start":
                  print(f"\n[{event.content_block.type}]")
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

  const prompt =
    "A $120 jacket is 25% off, and I have a $15 coupon. " +
    "Sales tax is 8%. Which should the store apply first for " +
    "the lowest total, and what do I pay?";

  const stream = client.messages.stream({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive", display: "summarized" },
    messages: [{ role: "user", content: prompt }]
  });

  for await (const event of stream) {
    switch (event.type) {
      case "content_block_start":
        console.log(`\n[${event.content_block.type}]`);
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

  var prompt =
      "A $120 jacket is 25% off, and I have a $15 coupon. "
      + "Sales tax is 8%. Which should the store apply first for "
      + "the lowest total, and what do I pay?";

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive
      {
          Display = Display.Summarized,
      },
      Messages = [new UserMessageParam { Content = prompt }],
  };

  var stream = client.Messages.CreateStreaming(parameters);
  await foreach (var streamEvent in stream)
  {
      if (streamEvent.TryPickContentBlockStart(out var start))
      {
          Console.WriteLine($"\n[{start.ContentBlock.Type.Raw()}]");
      }
      else if (streamEvent.TryPickContentBlockDelta(out var delta))
      {
          if (delta.Delta.TryPickThinking(out var thinking))
          {
              Console.Write(thinking.Thinking);
          }
          else if (delta.Delta.TryPickText(out var text))
          {
              Console.Write(text.Text);
          }
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  prompt := "A $120 jacket is 25% off, and I have a $15 coupon. " +
  	"Sales tax is 8%. Which should the store apply first for " +
  	"the lowest total, and what do I pay?"

  thinking := anthropic.ThinkingConfigAdaptiveParam{
  	Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
  }
  params := anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &thinking,
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
  	},
  }
  stream := client.Messages.NewStreaming(context.Background(), params)

  for stream.Next() {
  	switch event := stream.Current().AsAny().(type) {
  	case anthropic.ContentBlockStartEvent:
  		fmt.Printf("\n[%s]\n", event.ContentBlock.Type)
  	case anthropic.ContentBlockDeltaEvent:
  		switch delta := event.Delta.AsAny().(type) {
  		case anthropic.ThinkingDelta:
  			fmt.Print(delta.Thinking)
  		case anthropic.TextDelta:
  			fmt.Print(delta.Text)
  		}
  	}
  }
  if err := stream.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  String prompt = "A $120 jacket is 25% off, and I have a $15 coupon. "
      + "Sales tax is 8%. Which should the store apply first for "
      + "the lowest total, and what do I pay?";

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder()
          .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
          .build())
      .addUserMessage(prompt)
      .build();

  try (var stream = client.messages().createStreaming(params)) {
      stream.stream().forEach(event -> {
          event.contentBlockStart().ifPresent(start ->
              IO.println("\n[" + start.contentBlock().type() + "]"));
          event.contentBlockDelta().ifPresent(delta -> {
              delta.delta().thinking().ifPresent(
                  thinking -> IO.print(thinking.thinking()));
              delta.delta().text().ifPresent(text -> IO.print(text.text()));
          });
      });
  }
  ```

  ```php PHP
  $client = new Client();

  $prompt = 'A $120 jacket is 25% off, and I have a $15 coupon. '
      . 'Sales tax is 8%. Which should the store apply first for '
      . 'the lowest total, and what do I pay?';

  $stream = $client->messages->createStream(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive', 'display' => 'summarized'],
      messages: [['role' => 'user', 'content' => $prompt]],
  );

  foreach ($stream as $event) {
      switch (true) {
          case $event instanceof \Anthropic\Messages\RawContentBlockStartEvent:
              echo "\n[{$event->contentBlock->type}]\n";
              break;
          case $event instanceof \Anthropic\Messages\RawContentBlockDeltaEvent:
              switch (true) {
                  case $event->delta instanceof \Anthropic\Messages\ThinkingDelta:
                      echo $event->delta->thinking;
                      break;
                  case $event->delta instanceof \Anthropic\Messages\TextDelta:
                      echo $event->delta->text;
                      break;
              }
              break;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  prompt = "A $120 jacket is 25% off, and I have a $15 coupon. " \
    "Sales tax is 8%. Which should the store apply first for " \
    "the lowest total, and what do I pay?"

  stream = client.messages.stream(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16_000,
    thinking: {type: :adaptive, display: :summarized},
    messages: [{role: "user", content: prompt}]
  )

  stream.each do |event|
    case event
    when Anthropic::Models::RawContentBlockStartEvent
      puts "\n[#{event.content_block.type}]"
    when Anthropic::Streaming::ThinkingEvent
      print event.thinking
    when Anthropic::Streaming::TextEvent
      print event.text
    end
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let prompt = "A $120 jacket is 25% off, and I have a $15 coupon. \
      Sales tax is 8%. Which should the store apply first for \
      the lowest total, and what do I pay?";

  let thinking = ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized);
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(16_000)
      .thinking(thinking)
      .messages([MessageParam::user(prompt)])
      .build();

  let mut stream = client.messages().create_stream(params).await?;
  while let Some(event) = stream.try_next().await? {
      match event {
          MessageStreamEvent::ContentBlockStart(event) => {
              println!("\n[{}]", event.content_block.kind());
          }
          MessageStreamEvent::ContentBlockDelta(event) => match event.delta {
              ContentBlockDelta::Thinking(delta) => {
                  print!("{}", delta.thinking)
              }
              ContentBlockDelta::Text(delta) => {
                  print!("{}", delta.text)
              }
              _ => {}
          },
          _ => {}
      }
      stdout().flush()?;
  }
  ```
</CodeGroup>

## Hasil

Program SDK mencetak label saat setiap blok dimulai. Ringkasan di sini hanyalah ilustrasi.

```text Output wrap
[thinking]
Compare both orders. Discount first gives $75.00, and coupon first gives $78.75. Add 8% tax to the lower one.
[text]
**Apply the 25% discount first, then the $15 coupon.** You'll pay **$81.00**. ...
```

## Yang akan Anda perhatikan

* **Blok bersifat opsional:** Claude dapat melewati pemikiran, dan stream kemudian dimulai dengan teks.
* **Teks datang dalam semburan:** Pemikiran dapat tiba dalam potongan besar, dengan jeda di antaranya.
* **Beberapa ringkasan tiba terlambat:** Pada Claude Opus 5.6 dan Claude Sonnet 5.6, [ringkasan tiba setelah penalaran berakhir](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream), sehingga kode mencetaknya setelah jeda. Untuk menampilkan status selama jeda, gunakan [judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/titles).
* **Signature datang terakhir:** Untuk melanjutkan percakapan, bangun pesan akhir dengan helper SDK agar signature tetap terjaga. [Streaming blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#streaming), di Blok pemikiran, berisi urutan event.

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
    Jawaban singkat tentang apa yang ditampilkan pemikiran, berapa biayanya, dan apa yang perlu disimpan serta dikirim kembali.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Konfigurasi pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration">
    Field `thinking`, apa yang dilakukan setiap model dengan setiap nilai, default tampilan, dan batasan yang berlaku dengan pemikiran.
  </Card>

  <Card title="Blok pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks">
    Blok pemikiran dan blok pemikiran yang disamarkan dalam respons, ringkasan dan signaturenya, cara streaming-nya, dan cara mengirimnya kembali.
  </Card>

  <Card title="Pemikiran dengan penggunaan alat" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/tool-use">
    Cara kerja pemikiran dalam loop alat, dengan blok yang perlu dikirim kembali, perubahan selama giliran, pilihan alat, dan di mana pemikiran muncul.
  </Card>

  <Card title="Konteks dan caching pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/context-and-caching">
    Blok pemikiran sebelumnya mana yang disimpan setiap model, bagaimana pemikiran dihitung terhadap jendela konteks, dan apa yang membatalkan cache prompt.
  </Card>
</CardGroup>

## Contoh lainnya

<CardGroup cols={2}>
  <Card title="Membangun agen yang berpikir di seluruh panggilan alat" icon="graduation-cap" href="https://platform.claude.com/docs/id/build-with-claude/thinking/examples/think-with-tools-across-turns">
    Bangun agen inventaris kecil yang menalar di antara panggilan alat dan mempertahankan penalarannya dari satu giliran ke giliran berikutnya.
  </Card>
</CardGroup>
