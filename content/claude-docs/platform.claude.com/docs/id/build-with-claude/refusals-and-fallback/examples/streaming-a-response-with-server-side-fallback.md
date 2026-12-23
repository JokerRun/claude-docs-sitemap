---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/streaming-a-response-with-server-side-fallback
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: bc43e81c8172c675f5e10919f85bbd31a0edec2ccb9f242fb868152ab4f3a39c
---

---
title: Streaming respons dengan fallback sisi server
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/streaming-a-response-with-server-side-fallback
description: Tampilkan teks saat di-stream, tandai titik tempat model lain mengambil alih, dan temukan model yang menjawab.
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

[Fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback) mencoba ulang permintaan yang ditolak pada model lain di dalam panggilan API yang sama. Dalam sebuah stream, model kedua dapat mengambil alih setelah teks sudah tiba. Perhatikan serah terima ini ketika aplikasi Anda memberi label atau mencatat model mana yang menulis respons.

## Lacak model sepanjang stream

Mulailah dengan model di `message_start` dan perbarui model tersebut di setiap blok `fallback`.

<CodeGroup exclude="shell">
  ```python Python
  client = anthropic.Anthropic()

  stream = client.beta.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      fallbacks="default",
      messages=[
          {
              "role": "user",
              "content": "How do I prevent buffer overflows in C?",
          },
      ],
      betas=["server-side-fallback-2026-07-01"],
      stream=True,
  )

  model = None
  for event in stream:
      match event.type:
          case "message_start":
              model = event.message.model
          case "content_block_start":
              block = event.content_block
              if block.type == "fallback":
                  model = block.to.model
          case "content_block_delta":
              delta = event.delta
              if delta.type == "text_delta":
                  print(delta.text, end="", flush=True)
          case "message_delta":
              print(f"\n{model} {event.delta.stop_reason}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const stream = await client.beta.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    fallbacks: "default",
    messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }],
    betas: ["server-side-fallback-2026-07-01"],
    stream: true
  });

  let model: string | undefined;
  for await (const event of stream) {
    switch (event.type) {
      case "message_start":
        model = event.message.model;
        break;
      case "content_block_start":
        if (event.content_block.type === "fallback") {
          model = event.content_block.to.model;
        }
        break;
      case "content_block_delta":
        if (event.delta.type === "text_delta") {
          process.stdout.write(event.delta.text);
        }
        break;
      case "message_delta":
        console.log("\n" + model, event.delta.stop_reason);
        break;
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var stream = client.Beta.Messages.CreateStreaming(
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

  string? model = null;
  await foreach (var streamEvent in stream)
  {
      if (streamEvent.TryPickStart(out var start))
          model = start.Message.Model.Raw();
      else if (
          streamEvent.TryPickContentBlockStart(out var blockStart)
          && blockStart.ContentBlock.TryPickBetaFallback(out var fallback)
      )
          model = fallback.To.Model.Raw();
      else if (
          streamEvent.TryPickContentBlockDelta(out var blockDelta)
          && blockDelta.Delta.TryPickText(out var text)
      )
          Console.Write(text.Text);
      else if (streamEvent.TryPickDelta(out var delta))
          Console.WriteLine($"\n{model} {delta.Delta.StopReason?.Raw()}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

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
  stream := client.Beta.Messages.NewStreaming(context.Background(), params)

  var model anthropic.Model
  for stream.Next() {
  	switch event := stream.Current().AsAny().(type) {
  	case anthropic.BetaRawMessageStartEvent:
  		model = event.Message.Model
  	case anthropic.BetaRawContentBlockStartEvent:
  		if block, ok := event.ContentBlock.AsAny().(anthropic.BetaFallbackBlock); ok {
  			model = block.To.Model
  		}
  	case anthropic.BetaRawContentBlockDeltaEvent:
  		if delta, ok := event.Delta.AsAny().(anthropic.BetaTextDelta); ok {
  			fmt.Print(delta.Text)
  		}
  	case anthropic.BetaRawMessageDeltaEvent:
  		fmt.Printf("\n%s %s\n", model, event.Delta.StopReason)
  	}
  }
  if err := stream.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024)
      .fallbacksDefault()
      .addUserMessage("How do I prevent buffer overflows in C?")
      .addBeta(AnthropicBeta.SERVER_SIDE_FALLBACK_2026_07_01)
      .build();

  AtomicReference<Model> model = new AtomicReference<>();
  try (StreamResponse<BetaRawMessageStreamEvent> stream =
          client.beta().messages().createStreaming(params)) {
      stream.stream().forEach(event -> {
          event.messageStart().ifPresent(
              start -> model.set(start.message().model()));
          event.contentBlockStart()
              .flatMap(start -> start.contentBlock().fallback())
              .ifPresent(fallback -> model.set(fallback.to().model()));
          event.contentBlockDelta()
              .flatMap(delta -> delta.delta().text())
              .ifPresent(text -> IO.print(text.text()));
          event.messageDelta()
              .flatMap(delta -> delta.delta().stopReason())
              .ifPresent(
                  reason -> IO.println("\n" + model.get() + " " + reason));
      });
  }
  ```

  ```php PHP
  $client = new Client();

  $stream = $client->beta->messages->createStream(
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

  $model = null;
  foreach ($stream as $event) {
      switch (true) {
          case $event instanceof \Anthropic\Beta\Messages\BetaRawMessageStartEvent:
              $model = $event->message->model;
              break;
          case $event instanceof \Anthropic\Beta\Messages\BetaRawContentBlockStartEvent:
              if ($event->contentBlock instanceof \Anthropic\Beta\Messages\BetaFallbackBlock) {
                  $model = $event->contentBlock->to->model;
              }
              break;
          case $event instanceof \Anthropic\Beta\Messages\BetaRawContentBlockDeltaEvent:
              if ($event->delta instanceof \Anthropic\Beta\Messages\BetaTextDelta) {
                  echo $event->delta->text;
              }
              break;
          case $event instanceof \Anthropic\Beta\Messages\BetaRawMessageDeltaEvent:
              echo "\n{$model} {$event->delta->stopReason}\n";
              break;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  stream = client.beta.messages.stream_raw(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    fallbacks: :default,
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ],
    betas: [Anthropic::AnthropicBeta::SERVER_SIDE_FALLBACK_2026_07_01]
  )

  model = nil
  stream.each do |event|
    case event
    when Anthropic::Beta::BetaRawMessageStartEvent
      model = event.message.model
    when Anthropic::Beta::BetaRawContentBlockStartEvent
      block = event.content_block
      if block.is_a?(Anthropic::Beta::BetaFallbackBlock)
        model = block.to.model
      end
    when Anthropic::Beta::BetaRawContentBlockDeltaEvent
      delta = event.delta
      print delta.text if delta.is_a?(Anthropic::Beta::BetaTextDelta)
    when Anthropic::Beta::BetaRawMessageDeltaEvent
      puts "\n#{model} #{event.delta.stop_reason}"
    end
  end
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
  let mut stream = client.beta().messages().create_stream(params).await?;

  let mut model = String::new();
  while let Some(event) = stream.try_next().await? {
      if let Some(text) = event.text_delta() {
          print!("{text}");
      }
      match &event {
          BetaMessageStreamEvent::MessageStart(start) => {
              model = start.message.model.to_string();
          }
          BetaMessageStreamEvent::ContentBlockStart(start)
              if let Block::Fallback(fallback) = &start.content_block =>
          {
              model = fallback.to.model.to_string();
          }
          BetaMessageStreamEvent::MessageDelta(delta)
              if let Some(stop_reason) = &delta.delta.stop_reason =>
          {
              println!("\n{model} {stop_reason}");
          }
          _ => {}
      }
  }
  ```
</CodeGroup>

## Hasil

Pada serah terima di tengah jalan, blok yang terbuka ditutup dan blok `fallback` tiba tanpa delta. `FALLBACK_MODEL_ID` mewakili model yang mengambil alih.

```text Stream wrap
event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: content_block_start
data: {"type":"content_block_start","index":1,"content_block":{"type":"fallback","from":{"model":"claude-opus-5-5"},"to":{"model":"FALLBACK_MODEL_ID"},"trigger":{"type":"refusal","category":"cyber"}}}

event: content_block_stop
data: {"type":"content_block_stop","index":1}

event: content_block_start
data: {"type":"content_block_start","index":2,"content_block":{"type":"text","text":""}}
```

## Yang akan Anda perhatikan

* **Teks tetap di layar:** Model fallback melanjutkan dari teks yang sudah di-stream, sehingga tidak ada yang perlu dihapus.
* **Event pertama dapat menyebutkan salah satu model:** Setelah penolakan sebelum ada output atau dengan [sticky routing](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses#sticky-routing), `message_start` sudah menyebutkan model fallback.
* **Penolakan masih mungkin terjadi:** Ketika alasan berhenti adalah `refusal`, tidak ada model yang menjawab, jadi buang teks tersebut.

## Selengkapnya tentang fallback sisi server

<CardGroup cols={2}>
  <Card title="Fallback sisi server" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback">
    Minta API mencoba ulang permintaan yang ditolak pada model lain dan mengembalikan satu respons.
  </Card>

  <Card title="Harga fallback sisi server" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/pricing">
    Bagaimana setiap percobaan dari sebuah permintaan ditagih, dan di mana respons melaporkannya.
  </Card>

  <Card title="Pemecahan masalah fallback sisi server" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/troubleshooting">
    Perbaikan untuk permintaan yang tidak beralih ke fallback, respons dari model yang tidak terduga, dan error pada field fallbacks.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Permintaan fallback sisi server" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/requests">
    Aturan untuk field fallbacks, bagaimana pengaturan setiap percobaan ditentukan, dan cara kerjanya dengan fitur lain.
  </Card>

  <Card title="Respons fallback sisi server" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses">
    Isi respons setelah fallback, dengan dan tanpa streaming, serta apa yang harus dikirim kembali pada giliran berikutnya.
  </Card>
</CardGroup>
