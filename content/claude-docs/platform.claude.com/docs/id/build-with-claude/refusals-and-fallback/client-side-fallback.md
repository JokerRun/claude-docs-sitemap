---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 8e966fa985bf855c39282034cba74230047dd19b296752f640735bda5dc7010e
---

---
title: Fallback sisi klien
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback
description: Minta SDK mencoba ulang permintaan yang ditolak pada model-model yang Anda cantumkan.
featureMetadata:
  status: beta
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-haiku-5-5
  supportedPlatforms:
    Claude API: beta
    Amazon Bedrock: beta
    Amazon Bedrock (bedrock-runtime): beta
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

> **Fallback sisi klien sedang dalam beta:** Middleware menangani panggilan ke metode Messages beta milik SDK.

Biarkan Claude Code menambahkan ini ke proyek Anda

```text
/claude-api tambahkan fallback sisi klien ke proyek ini, seperti yang dijelaskan https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback
```

“Client-side fallback” (fallback sisi klien) mencoba ulang permintaan yang ditolak pada model berikutnya dalam daftar Anda, dari dalam SDK. Ini adalah [middleware SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/middleware), yaitu kode yang berjalan di sekitar setiap permintaan. Anda mengaturnya sekali pada klien, dan pengguna Anda mendapatkan jawaban tanpa kode percobaan ulang di aplikasi Anda.

## Kapan menggunakan fallback sisi klien

Gunakan fallback sisi klien ketika Anda:

* Memanggil Claude melalui SDK, dan API tidak dapat mencoba ulang untuk model atau platform Anda
* Menginginkan satu pengaturan yang mencakup setiap permintaan yang dikirim oleh klien
* Ingin memilih model fallback dan mempertahankan setiap percakapan pada model yang menjawab

Gunakan [fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback) jika tersedia bagi Anda, karena hanya memerlukan satu permintaan, bukan dua. Tulis sendiri percobaan ulangnya, dengan [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit), ketika Anda memanggil API melalui HTTP atau memerlukan logika khusus.

Fallback sisi klien hanya tersedia di Messages API. Dengan Managed Agents, tangani giliran yang ditolak seperti yang dijelaskan di [Penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#managed-agents).

## Apa yang dilakukan fallback sisi klien

Setelah penolakan, middleware mengirimkan permintaan asli Anda ke model berikutnya, hingga salah satunya menjawab atau daftar habis. Middleware menukarkan kredit fallback untuk Anda, sehingga percakapan yang di-cache tidak ditagih sebagai penulisan cache kedua. Ketika setiap model menolak, Anda mendapatkan penolakan terakhir, bukan error.

Seperti halnya fallback sisi server, respons menyebutkan model yang menjawab, dan blok `fallback` menandai peralihannya. [Non-streaming](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback/reference#non-streaming) di Referensi fallback sisi klien mencantumkan perbedaannya.

## Penggunaan dasar

Tambahkan middleware ke klien dengan model fallback Anda, lalu panggil metode Messages beta. SDK Python, TypeScript, C#, Go, Java, PHP, dan Ruby memilikinya.

<CodeGroup exclude="shell">
  ```python Python
  from anthropic import Anthropic, BetaRefusalFallbackMiddleware

  client = Anthropic(
      middleware=[
          BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8"}]),
      ],
  )

  response = client.beta.messages.create(
      model="claude-opus-5-5",
      max_tokens=1024,
      messages=[{"role": "user", "content": "How do I prevent buffer overflows in C?"}],
  )
  print("Served by", response.model)
  ```

  ```typescript TypeScript
  import { betaRefusalFallbackMiddleware } from "@anthropic-ai/sdk";

  const client = new Anthropic({
    middleware: [betaRefusalFallbackMiddleware([{ model: "claude-opus-4-8" }])]
  });

  const response = await client.beta.messages.create({
    model: "claude-opus-5-5",
    max_tokens: 1024,
    messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }]
  });
  console.log("Served by", response.model);
  ```

  ```csharp C#
  using Anthropic.Helpers;
  // ...

  AnthropicClient client = new()
  {
      Handlers =
      [
          new BetaRefusalFallbackHandler
          {
              Fallbacks = [new(Model.ClaudeOpus4_8)],
          },
      ],
  };

  MessageCreateParams parameters = new()
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 1024,
      Messages =
      [
          new BetaUserMessageParam
          {
              Content = "How do I prevent buffer overflows in C?",
          },
      ],
  };

  var response = await client.Beta.Messages.Create(parameters);
  Console.WriteLine($"Served by {response.Model.Raw()}");
  ```

  ```go Go
  import (
  	// ...
  	"github.com/anthropics/anthropic-sdk-go/v2/lib/betafallback"
  	// ...
  )
  // ...
  	client := anthropic.NewClient(
  		option.WithMiddleware(betafallback.BetaRefusalFallbackMiddleware(
  			[]anthropic.BetaFallbackParam{{Model: anthropic.ModelClaudeOpus4_8}},
  		)),
  	)

  	params := anthropic.BetaMessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_5,
  		MaxTokens: 1024,
  		Messages: []anthropic.BetaMessageParam{
  			anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(
  				"How do I prevent buffer overflows in C?",
  			)),
  		},
  	}

  	response, err := client.Beta.Messages.New(context.Background(), params)
  	if err != nil {
  		log.Fatal(err)
  	}
  	fmt.Println("Served by", response.Model)
  ```

  ```java Java
  import com.anthropic.helpers.BetaRefusalFallbackInterceptor;
  // ...
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .fromEnv()
          .addInterceptor(BetaRefusalFallbackInterceptor.builder()
              .addFallback(Model.CLAUDE_OPUS_4_8)
              .build())
          .build();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(1024)
          .addUserMessage("How do I prevent buffer overflows in C?")
          .build();

      BetaMessage response = client.beta().messages().create(params);
      IO.println("Served by " + response.model().asString());
  ```

  ```php PHP
  use Anthropic\Lib\Middleware\RefusalFallbackMiddleware;
  // ...

  $fallback = ['model' => Model::CLAUDE_OPUS_4_8];
  $client = new Client(
      requestOptions: [
          'middleware' => [new RefusalFallbackMiddleware([$fallback])],
      ],
  );

  $response = $client->beta->messages->create(
      model: Model::CLAUDE_OPUS_5_5,
      maxTokens: 1024,
      messages: [
          [
              'role' => 'user',
              'content' => 'How do I prevent buffer overflows in C?',
          ],
      ],
  );
  echo "Served by {$response->model}\n";
  ```

  ```ruby Ruby
  fallback = {model: Anthropic::Model::CLAUDE_OPUS_4_8}
  client = Anthropic::Client.new(
    middleware: [Anthropic::BetaRefusalFallbackMiddleware.new([fallback])]
  )

  response = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 1024,
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ]
  )
  puts "Served by #{response.model}"
  ```
</CodeGroup>

## Pertahankan percakapan pada model fallback

Buat satu objek state untuk setiap percakapan dan teruskan bersama setiap permintaan. Objek ini mencatat model yang mengambil alih, sehingga giliran berikutnya melewati model yang menolak.

<CodeGroup exclude="shell">
  ```python Python
  from anthropic import Anthropic, BetaFallbackState, BetaRefusalFallbackMiddleware

  client = Anthropic(
      middleware=[BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8"}])],
  )
  state = BetaFallbackState()

  with state:
      response = client.beta.messages.create(
          model="claude-opus-5-5",
          max_tokens=1024,
          messages=[
              {
                  "role": "user",
                  "content": "How do I prevent buffer overflows in C?",
              }
          ],
      )
  print("Served by", response.model)
  ```

  ```typescript TypeScript
  import { BetaFallbackState, betaRefusalFallbackMiddleware } from "@anthropic-ai/sdk";

  const client = new Anthropic({
    middleware: [betaRefusalFallbackMiddleware([{ model: "claude-opus-4-8" }])]
  });
  const fallbackState = new BetaFallbackState();

  const response = await client.beta.messages.create(
    {
      model: "claude-opus-5-5",
      max_tokens: 1024,
      messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }]
    },
    { fallbackState }
  );
  console.log("Served by", response.model);
  ```

  ```csharp C#
  using Anthropic.Helpers;
  // ...

  AnthropicClient client = new()
  {
      Handlers =
      [
          new BetaRefusalFallbackHandler
          {
              Fallbacks = [new(Model.ClaudeOpus4_8)],
          },
      ],
  };
  var fallbackState = BetaFallbackState.Create();

  MessageCreateParams parameters = new()
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 1024,
      Messages =
      [
          new BetaUserMessageParam
          {
              Content = "How do I prevent buffer overflows in C?",
          },
      ],
  };

  using (fallbackState.Use())
  {
      var response = await client.Beta.Messages.Create(parameters);
      Console.WriteLine($"Served by {response.Model.Raw()}");
  }
  ```

  ```go Go
  import (
  	// ...
  	"github.com/anthropics/anthropic-sdk-go/v2/lib/betafallback"
  	// ...
  )
  // ...
  	client := anthropic.NewClient(
  		option.WithMiddleware(betafallback.BetaRefusalFallbackMiddleware(
  			[]anthropic.BetaFallbackParam{{Model: anthropic.ModelClaudeOpus4_8}},
  		)),
  	)
  	conversation := betafallback.WithBetaFallbackState(
  		&betafallback.BetaFallbackState{},
  	)

  	params := anthropic.BetaMessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_5,
  		MaxTokens: 1024,
  		Messages: []anthropic.BetaMessageParam{
  			anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(
  				"How do I prevent buffer overflows in C?",
  			)),
  		},
  	}

  	response, err := client.Beta.Messages.New(
  		context.Background(), params, conversation)
  	if err != nil {
  		log.Fatal(err)
  	}
  	fmt.Println("Served by", response.Model)
  ```

  ```java Java
  import com.anthropic.helpers.BetaFallbackState;
  import com.anthropic.helpers.BetaRefusalFallbackInterceptor;
  // ...
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .fromEnv()
          .addInterceptor(BetaRefusalFallbackInterceptor.builder()
              .addFallback(Model.CLAUDE_OPUS_4_8)
              .build())
          .build();
      RequestOptions conversation = RequestOptions.builder()
          .fallbackState(BetaFallbackState.create())
          .build();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(1024)
          .addUserMessage("How do I prevent buffer overflows in C?")
          .build();

      BetaMessage response = client.beta().messages().create(params, conversation);
      IO.println("Served by " + response.model().asString());
  ```

  ```php PHP
  use Anthropic\Lib\Middleware\BetaFallbackState;
  use Anthropic\Lib\Middleware\RefusalFallbackMiddleware;
  // ...

  $fallback = ['model' => Model::CLAUDE_OPUS_4_8];
  $client = new Client(
      requestOptions: [
          'middleware' => [new RefusalFallbackMiddleware([$fallback])],
      ],
  );
  $state = new BetaFallbackState();

  $response = $client->beta->messages->create(
      model: Model::CLAUDE_OPUS_5_5,
      maxTokens: 1024,
      messages: [
          [
              'role' => 'user',
              'content' => 'How do I prevent buffer overflows in C?',
          ],
      ],
      requestOptions: ['fallbackState' => $state],
  );
  echo "Served by {$response->model}\n";
  ```

  ```ruby Ruby
  fallback = {model: Anthropic::Model::CLAUDE_OPUS_4_8}
  client = Anthropic::Client.new(
    middleware: [Anthropic::BetaRefusalFallbackMiddleware.new([fallback])]
  )
  state = Anthropic::BetaFallbackState.new

  response = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 1024,
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ],
    request_options: {fallback_state: state}
  )
  puts "Served by #{response.model}"
  ```
</CodeGroup>

## Streaming melalui fallback

Lakukan streaming seperti biasa dan baca model dari pesan akhir. Middleware menambahkan event model fallback ke stream yang terbuka. Beberapa penolakan tidak dicoba ulang dalam stream, jadi tetap periksa alasan berhenti.<sup>[1](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback#user-content-fn-haiku)</sup> [Referensi fallback sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback/reference#streaming) mencantumkannya.

<CodeGroup exclude="shell">
  ```python Python
  from anthropic import Anthropic, BetaFallbackState, BetaRefusalFallbackMiddleware

  client = Anthropic(
      middleware=[BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8"}])],
  )
  state = BetaFallbackState()

  with (
      state,
      client.beta.messages.stream(
          model="claude-opus-5-5",
          max_tokens=1024,
          messages=[
              {
                  "role": "user",
                  "content": "How do I prevent buffer overflows in C?",
              }
          ],
      ) as stream,
  ):
      for text in stream.text_stream:
          print(text, end="", flush=True)
      response = stream.get_final_message()
  print("\nServed by", response.model)
  ```

  ```typescript TypeScript
  import { BetaFallbackState, betaRefusalFallbackMiddleware } from "@anthropic-ai/sdk";

  const client = new Anthropic({
    middleware: [betaRefusalFallbackMiddleware([{ model: "claude-opus-4-8" }])]
  });
  const fallbackState = new BetaFallbackState();

  const stream = client.beta.messages
    .stream(
      {
        model: "claude-opus-5-5",
        max_tokens: 1024,
        messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }]
      },
      { fallbackState }
    )
    .on("text", (text) => process.stdout.write(text));
  const response = await stream.finalMessage();
  console.log("\nServed by", response.model);
  ```

  ```csharp C#
  using Anthropic.Helpers;
  // ...

  AnthropicClient client = new()
  {
      Handlers =
      [
          new BetaRefusalFallbackHandler
          {
              Fallbacks = [new(Model.ClaudeOpus4_8)],
          },
      ],
  };
  var fallbackState = BetaFallbackState.Create();

  MessageCreateParams parameters = new()
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 1024,
      Messages =
      [
          new BetaUserMessageParam
          {
              Content = "How do I prevent buffer overflows in C?",
          },
      ],
  };

  BetaMessageContentAggregator aggregator = new();
  using (fallbackState.Use())
  {
      var events = client.Beta.Messages.CreateStreaming(parameters);
      await foreach (var streamEvent in events.CollectAsync(aggregator))
      {
          if (
              streamEvent.TryPickContentBlockDelta(out var delta)
              && delta.Delta.TryPickText(out var text)
          )
              Console.Write(text.Text);
      }
  }
  var response = aggregator.Message();
  Console.WriteLine($"\nServed by {response.Model.Raw()}");
  ```

  ```go Go
  import (
  	// ...
  	"github.com/anthropics/anthropic-sdk-go/v2/lib/betafallback"
  	// ...
  )
  // ...
  	client := anthropic.NewClient(
  		option.WithMiddleware(betafallback.BetaRefusalFallbackMiddleware(
  			[]anthropic.BetaFallbackParam{{Model: anthropic.ModelClaudeOpus4_8}},
  		)),
  	)
  	conversation := betafallback.WithBetaFallbackState(
  		&betafallback.BetaFallbackState{},
  	)

  	params := anthropic.BetaMessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_5,
  		MaxTokens: 1024,
  		Messages: []anthropic.BetaMessageParam{
  			anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(
  				"How do I prevent buffer overflows in C?",
  			)),
  		},
  	}

  	stream := client.Beta.Messages.NewStreaming(
  		context.Background(), params, conversation)
  	defer stream.Close()
  	var response anthropic.BetaMessage
  	for stream.Next() {
  		event := stream.Current()
  		if err := response.Accumulate(event); err != nil {
  			log.Fatal(err)
  		}
  		delta, ok := event.AsAny().(anthropic.BetaRawContentBlockDeltaEvent)
  		if ok {
  			fmt.Print(delta.Delta.Text)
  		}
  	}
  	if err := stream.Err(); err != nil {
  		log.Fatal(err)
  	}
  	fmt.Println("\nServed by", response.Model)
  ```

  ```java Java
  import com.anthropic.helpers.BetaFallbackState;
  // ...
  import com.anthropic.helpers.BetaRefusalFallbackInterceptor;
  // ...
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .fromEnv()
          .addInterceptor(BetaRefusalFallbackInterceptor.builder()
              .addFallback(Model.CLAUDE_OPUS_4_8)
              .build())
          .build();
      RequestOptions conversation = RequestOptions.builder()
          .fallbackState(BetaFallbackState.create())
          .build();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(1024)
          .addUserMessage("How do I prevent buffer overflows in C?")
          .build();

      BetaMessageAccumulator accumulator = BetaMessageAccumulator.create();
      try (StreamResponse<BetaRawMessageStreamEvent> stream =
              client.beta().messages().createStreaming(params, conversation)) {
          stream.stream()
              .peek(accumulator::accumulate)
              .forEach(event -> event.contentBlockDelta()
                  .flatMap(delta -> delta.delta().text())
                  .ifPresent(text -> IO.print(text.text())));
      }
      BetaMessage response = accumulator.message();
      IO.println("\nServed by " + response.model().asString());
  ```

  ```php PHP
  use Anthropic\Lib\Middleware\BetaFallbackState;
  use Anthropic\Lib\Middleware\RefusalFallbackMiddleware;
  // ...

  $fallback = ['model' => Model::CLAUDE_OPUS_4_8];
  $client = new Client(
      requestOptions: [
          'middleware' => [new RefusalFallbackMiddleware([$fallback])],
      ],
  );
  $state = new BetaFallbackState();

  $stream = $client->beta->messages->createStream(
      model: Model::CLAUDE_OPUS_5_5,
      maxTokens: 1024,
      messages: [
          [
              'role' => 'user',
              'content' => 'How do I prevent buffer overflows in C?',
          ],
      ],
      requestOptions: ['fallbackState' => $state],
  );
  $accumulator = MessageAccumulator::forBetaMessages();
  foreach ($stream as $event) {
      $accumulator->accumulate($event);
      if ($event instanceof \Anthropic\Beta\Messages\BetaRawContentBlockDeltaEvent
          && $event->delta instanceof \Anthropic\Beta\Messages\BetaTextDelta) {
          echo $event->delta->text;
      }
  }
  $response = $accumulator->message();
  echo "\nServed by {$response->model}\n";
  ```

  ```ruby Ruby
  fallback = {model: Anthropic::Model::CLAUDE_OPUS_4_8}
  client = Anthropic::Client.new(
    middleware: [Anthropic::BetaRefusalFallbackMiddleware.new([fallback])]
  )
  state = Anthropic::BetaFallbackState.new

  stream = client.beta.messages.stream(
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 1024,
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ],
    request_options: {fallback_state: state}
  )
  stream.text.each { |text| print text }
  response = stream.accumulated_message
  puts "\nServed by #{response.model}"
  ```
</CodeGroup>

## Pertimbangan

* **Biaya:** Setiap percobaan ulang adalah permintaan terpisah dengan harga model fallback. [Harga penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/pricing) menjelaskan kapan penolakan juga ditagih.
* **Setiap kategori dicoba ulang:** Middleware tidak memeriksa kategori, sehingga juga mencoba ulang penolakan `reasoning_extraction`. Ubah prompt tersebut, seperti yang dijelaskan di [Ekstraksi penalaran](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction).
* **Mode cepat:** Percobaan ulang mempertahankan `speed: "fast"` dan dapat gagal pada model yang tidak mendukungnya. [Fallback dengan mode cepat](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fast-mode#client-side-fallback) menunjukkan cara menghapusnya.
* **Konflik:** Permintaan yang mengatur `fallbacks` akan memunculkan error, jadi kirimkan dari klien tanpa middleware.
* **Thread pesan:** Percobaan ulang gagal pada permintaan yang melanjutkan thread, yang digunakan secara default oleh [tool runner](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner). [Thread pesan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback/reference#message-threads) di Referensi fallback sisi klien berisi perbaikannya.
* **Resumable Messages:** Middleware tidak dapat digabungkan dengan `resumption` yang diaktifkan atau dengan resume otomatis yang dijelaskan di [helper SDK](https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases#sdk-helpers).

## Selengkapnya tentang fallback sisi klien

<CardGroup cols={2}>
  <Card title="Pemecahan masalah fallback sisi klien" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback/troubleshooting">
    Perbaikan untuk penolakan yang tidak dicoba ulang oleh middleware dan untuk error pada percobaan ulang.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Referensi fallback sisi klien" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback/reference">
    Nama dan opsi middleware di setiap SDK, aturan percobaan ulangnya, dan perbedaannya di setiap bahasa.
  </Card>
</CardGroup>

## Pelajari lebih lanjut

<CardGroup cols={2}>
  <Card title="Fallback pengklasifikasi dan penagihan untuk Claude Fable 5" icon="book" href="https://platform.claude.com/cookbook/fable-5-fallback-billing-guide">
    Deteksi permintaan yang ditolak dan beralih ke model lain, di server atau di SDK.
  </Card>
</CardGroup>

## Topik terkait

<CardGroup cols={2}>
  <Card title="Middleware SDK" icon="settings" href="https://platform.claude.com/docs/id/cli-sdks-libraries/middleware">
    Jalankan kode Anda sendiri sebelum SDK mengirim setiap permintaan dan setelah respons tiba.
  </Card>
</CardGroup>

## Footnotes

1. Pada Claude Haiku 5.5, penolakan tidak memiliki token kredit, sehingga SDK TypeScript, C#, Java, dan Ruby tidak pernah mencobanya ulang dalam stream. SDK lainnya mencoba ulang hanya sebelum ada output, seperti yang ditunjukkan [Referensi fallback sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback/reference#streaming). [↩](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback#user-content-fnref-haiku)

## Ketersediaan

Fallback sisi klien dalam versi beta di model tertentu.

### Dukungan API

* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Tidak tersedia.

#### Claude API, [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/id/models/mythos-5/overview), [Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview) |

#### [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |
