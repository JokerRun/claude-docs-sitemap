---
source: platform
url: https://platform.claude.com/docs/id/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 1c9c1b3678137529471d38720159da9cd9737d8924e342425f5d81b0c3054cca
---

---
title: Penolakan streaming
url: https://platform.claude.com/docs/id/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals
description: Bagaimana sebuah stream berakhir ketika pengklasifikasi keamanan menghentikannya, dan apa yang harus dilakukan dengan teks yang sudah Anda tampilkan.
featureMetadata:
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

* **Messages API**: Stream berakhir dengan `stop_reason` `"refusal"`, dan `stop_details` (`category` dan `explanation`) tiba pada event `message_delta`.
* **Managed Agents**: Giliran yang ditolak berakhir, dan sesi menjadi idle. Anggap giliran ditolak jika `stop_details.type` atau `stop_reason.type` bernilai `"refusal"`.

Pengklasifikasi keamanan memeriksa respons selama respons tersebut di-stream dan dapat menghentikannya karena potensi pelanggaran kebijakan. Stream kemudian berakhir sebagai penolakan, terkadang setelah aplikasi Anda menampilkan sebagian teks. Handler stream Anda perlu mendeteksi penolakan tersebut dan membuang teks itu.

## Kapan penolakan streaming memengaruhi Anda

Penolakan streaming penting ketika Anda:

* Menampilkan teks kepada pengguna saat teks tersebut tiba
* Bertindak berdasarkan output parsial, seperti pemanggilan alat, sebelum respons berakhir
* Melanjutkan percakapan setelah stream berhenti lebih awal
* Mengikuti event dari sesi Managed Agents

## Apa yang dilakukan penolakan streaming

Penolakan streaming menutup stream dengan cara normal, tanpa event error. Event yang sudah Anda terima tetap seperti semula, sehingga API tidak dapat menarik kembali teks yang sudah ada di layar. Alasan berhenti hanya datang di akhir.

Giliran yang ditolak memengaruhi sisa percakapan. Selama giliran tersebut tetap ada dalam riwayat, permintaan berikutnya ke model yang sama akan terus mendapatkan penolakan.

## Apa yang akan Anda lihat

Event `message_delta` berisi alasan berhenti beserta detailnya. Kemudian, `message_stop` mengakhiri stream.

```text Stream wrap
event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"refusal","stop_sequence":null,"stop_details":{"type":"refusal","category":"cyber","explanation":"This request was declined because it could enable cyber harm."}},"usage":{"output_tokens":18}}

event: message_stop
data: {"type":"message_stop"}
```

## Apa yang harus dilakukan

Periksa alasan berhenti ketika stream berakhir. Pada penolakan, ganti teks parsial dengan sebuah pesan dan hapus giliran yang ditolak dari riwayat.

<CodeGroup exclude="shell">
  ```python Python
  client = anthropic.Anthropic()
  messages: list[anthropic.types.MessageParam] = [
      {"role": "user", "content": "How do I prevent buffer overflows in C?"}
  ]

  with client.messages.stream(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=messages,
  ) as stream:
      for text in stream.text_stream:
          print(text, end="", flush=True)
      response = stream.get_final_message()

  if response.stop_reason == "refusal":
      messages.pop()
      print("\n[This response was stopped. Try rephrasing your message.]")
  else:
      messages.append({"role": "assistant", "content": response.content})
  ```

  ```typescript TypeScript
  const client = new Anthropic();
  const messages: Anthropic.MessageParam[] = [
    { role: "user", content: "How do I prevent buffer overflows in C?" }
  ];

  const stream = client.messages
    .stream({ model: "claude-opus-5-6", max_tokens: 1024, messages })
    .on("text", (text) => process.stdout.write(text));
  const response = await stream.finalMessage();

  if (response.stop_reason === "refusal") {
    messages.pop();
    console.log("\n[This response was stopped. Try rephrasing your message.]");
  } else {
    messages.push({ role: "assistant", content: response.content });
  }
  ```

  ```csharp C#
  AnthropicClient client = new();
  List<MessageParam> messages =
  [
      new UserMessageParam
      {
          Content = "How do I prevent buffer overflows in C?",
      },
  ];

  MessageContentAggregator aggregator = new();
  var events = client.Messages.CreateStreaming(
      new()
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 1024,
          Messages = messages,
      }
  );
  await foreach (var streamEvent in events.CollectAsync(aggregator))
  {
      if (
          streamEvent.TryPickContentBlockDelta(out var delta)
          && delta.Delta.TryPickText(out var text)
      )
          Console.Write(text.Text);
  }
  var response = aggregator.Message();

  if (response.StopReason == StopReason.Refusal)
  {
      messages.RemoveAt(messages.Count - 1);
      Console.WriteLine(
          "\n[This response was stopped. Try rephrasing your message.]");
  }
  else
  {
      messages.Add(
          new AssistantMessageParam
          {
              Content = response.Content
                  .Select(block => new ContentBlockParam(block.Json))
                  .ToList(),
          }
      );
  }
  ```

  ```go Go
  client := anthropic.NewClient()
  messages := []anthropic.MessageParam{
  	anthropic.NewUserMessage(
  		anthropic.NewTextBlock("How do I prevent buffer overflows in C?"),
  	),
  }

  params := anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages:  messages,
  }
  stream := client.Messages.NewStreaming(context.Background(), params)
  var response anthropic.Message
  for stream.Next() {
  	event := stream.Current()
  	if err := response.Accumulate(event); err != nil {
  		log.Fatal(err)
  	}
  	if delta, ok := event.AsAny().(anthropic.ContentBlockDeltaEvent); ok {
  		fmt.Print(delta.Delta.Text)
  	}
  }
  if err := stream.Err(); err != nil {
  	log.Fatal(err)
  }

  if response.StopReason == anthropic.StopReasonRefusal {
  	messages = messages[:len(messages)-1]
  	fmt.Println("\n[This response was stopped. Try rephrasing your message.]")
  } else {
  	messages = append(messages, response.ToParam())
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();
  List<MessageParam> messages = new ArrayList<>();
  messages.add(MessageParam.ofUser(UserMessageParam.builder()
      .content("How do I prevent buffer overflows in C?")
      .build()));

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024)
      .messages(messages)
      .build();

  MessageAccumulator accumulator = MessageAccumulator.create();
  try (StreamResponse<RawMessageStreamEvent> stream =
          client.messages().createStreaming(params)) {
      stream.stream()
          .peek(accumulator::accumulate)
          .forEach(event -> event.contentBlockDelta()
              .flatMap(delta -> delta.delta().text())
              .ifPresent(text -> IO.print(text.text())));
  }
  Message response = accumulator.message();

  if (response.stopReason().filter(StopReason.REFUSAL::equals).isPresent()) {
      messages.removeLast();
      IO.println("\n[This response was stopped. Try rephrasing your message.]");
  } else {
      messages.add(response.toParam());
  }
  ```

  ```php PHP
  $client = new Client();
  $messages = [
      ['role' => 'user', 'content' => 'How do I prevent buffer overflows in C?'],
  ];

  $stream = $client->messages->createStream(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 1024,
      messages: $messages,
  );
  $accumulator = MessageAccumulator::forMessages();
  foreach ($stream as $event) {
      $accumulator->accumulate($event);
      if (
          $event instanceof \Anthropic\Messages\RawContentBlockDeltaEvent
          && $event->delta instanceof \Anthropic\Messages\TextDelta
      ) {
          echo $event->delta->text;
      }
  }
  $response = $accumulator->message();

  if ($response->stopReason === 'refusal') {
      array_pop($messages);
      echo "\n[This response was stopped. Try rephrasing your message.]\n";
  } else {
      $messages[] = ['role' => 'assistant', 'content' => $response->content];
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new
  messages = [{role: "user", content: "How do I prevent buffer overflows in C?"}]

  stream = client.messages.stream(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: messages
  )
  stream.text.each { |text| print text }
  response = stream.accumulated_message

  if response.stop_reason == :refusal
    messages.pop
    puts "\n[This response was stopped. Try rephrasing your message.]"
  else
    messages << {role: "assistant", content: response.content}
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;
  let mut messages = vec![MessageParam::user(
      "How do I prevent buffer overflows in C?",
  )];

  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      .messages(messages.clone())
      .build();
  let mut stream = client.messages().create_stream(params).accumulate().await?;
  while let Some(event) = stream.try_next().await? {
      if let Some(text) = event.text_delta() {
          print!("{text}");
      }
  }
  let response = stream.final_message().await?;

  if response.stop_reason == Some(StopReason::Refusal) {
      messages.pop();
      println!("\n[This response was stopped. Try rephrasing your message.]");
  } else {
      messages.push(response.into());
  }
  ```
</CodeGroup>

Untuk mendapatkan jawaban, lanjutkan pada model lain. [Fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback) mencoba ulang di dalam API, dan [fallback sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback) mencoba ulang di SDK. Keduanya menambahkan event dari model kedua ke stream yang sudah terbuka.<sup>[1](https://platform.claude.com/docs/id/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals#user-content-fn-haiku)</sup> Penolakan untuk [ekstraksi penalaran](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction) memerlukan prompt yang berbeda, bukan model yang berbeda.

## Managed Agents

Di Managed Agents, giliran yang ditolak berakhir dengan event `session.status_idle` dalam stream sesi. Periksa `stop_reason.type` dan `stop_details.type` untuk nilai `refusal`, seperti yang dijelaskan di [Respons penolakan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/responses#managed-agents).

## Pertimbangan

* **Pemanggilan alat:** Penolakan dapat datang setelah pemanggilan alat di-stream. Tunggu alasan berhenti sebelum Anda menjalankan alat yang mengubah sesuatu.
* **Biaya:** Penolakan di tengah stream menagih input dan output sejauh ini. [Harga penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/pricing) membahas penolakan sebelum ada output apa pun.
* **Detail yang hilang:** `category` dan `explanation` dapat bernilai `null`, jadi siapkan pesan Anda sendiri.

## Pelajari lebih lanjut

<CardGroup cols={2}>
  <Card title="Fallback pengklasifikasi dan penagihan untuk Claude Fable 5" icon="book" href="https://platform.claude.com/cookbook/fable-5-fallback-billing-guide">
    Deteksi permintaan yang ditolak dan lakukan fallback ke model lain, di server atau di SDK.
  </Card>
</CardGroup>

## Topik terkait

<CardGroup cols={2}>
  <Card title="Streaming pesan" icon="lightning" href="https://platform.claude.com/docs/id/build-with-claude/streaming">
    Terima respons Messages API sepotong demi sepotong saat Claude menuliskannya.
  </Card>
</CardGroup>

## Footnotes

1. Pada Claude Haiku 5.5, fallback sisi server tidak tersedia, dan fallback sisi klien hanya mencoba ulang sebagian penolakan dalam stream. [Referensi fallback sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback/reference#streaming) mencantumkannya untuk setiap SDK. [↩](https://platform.claude.com/docs/id/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals#user-content-fnref-haiku)

## Ketersediaan

Penolakan streaming tersedia atau dalam versi beta, tergantung pada API.

### Dukungan API

* **[Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages)**: Selalu aktif. Stream berakhir dengan `stop_reason` `"refusal"`, dan `stop_details` (`category` dan `explanation`) tiba pada event `message_delta`.
* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Selalu aktif. Giliran yang ditolak berakhir, dan sesi menjadi idle. Anggap giliran ditolak jika `stop_details.type` atau `stop_reason.type` pada event `session.status_idle` bernilai `"refusal"`. Pada giliran yang ditolak, `stop_reason.type` dapat bernilai `"end_turn"`. `stop_details` bernilai `null` pada giliran lainnya, dan juga dapat bernilai `null` pada giliran yang ditolak.

#### Claude API, [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | [Semua model](https://platform.claude.com/docs/id/models/overview) |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Beta | Semua model |

#### [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock), [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Semua model |
