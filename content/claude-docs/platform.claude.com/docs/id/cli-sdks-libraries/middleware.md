---
source: platform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/middleware
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: de2b15705a93ec1749cf954a08b6333a5c68d4866ff6608b4661dedddc9e45e8
---

---
title: Middleware SDK
url: https://platform.claude.com/docs/id/cli-sdks-libraries/middleware
description: Mencegat dan memodifikasi permintaan dan respons SDK.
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

Anthropic SDK menyediakan hook middleware (atau interceptor). Hook tersebut menjalankan kode Anda sebelum klien HTTP mengirim permintaan dan setelah klien HTTP menerima respons. Gunakan middleware untuk kebutuhan lintas bagian seperti logging, percobaan ulang kustom, anotasi permintaan, dan [model fallback](https://platform.claude.com/docs/id/cli-sdks-libraries/middleware#built-in-middleware) untuk permintaan yang ditolak.

```mermaid
sequenceDiagram
    accTitle: How a request and its response pass through middleware
    accDescr: Your code calls the SDK. On each attempt, including each automatic retry, the SDK passes the request to Middleware A. Middleware A forwards the request to Middleware B. Middleware B forwards the request to the HTTP client. The response returns from the HTTP client through Middleware B and then Middleware A to the SDK. After the last attempt, the SDK returns the result to your code.
    autonumber
    participant App as Your code
    participant SDK as SDK
    participant M1 as Middleware A
    participant M2 as Middleware B
    participant HTTP as HTTP client
    App->>SDK: API call
    loop Each attempt, including retries
        SDK->>M1: request
        M1->>M2: request
        M2->>HTTP: request
        HTTP-->>M2: response
        M2-->>M1: response
        M1-->>SDK: response
    end
    SDK-->>App: result
```

Setiap middleware dapat memeriksa atau mengganti permintaan saat keluar dan respons saat kembali.

Middleware dijalankan pada setiap percobaan pengiriman permintaan, sehingga setiap percobaan ulang otomatis SDK melewati setiap middleware lagi. Akibatnya, middleware yang mencatat log atau mengukur waktu sebuah permintaan melakukannya sekali untuk setiap percobaan.

## Mendaftarkan middleware

Anda dapat menulis setiap middleware sebagai fungsi. Parameter fungsi tersebut mencakup permintaan keluar dan handler berikutnya. Handler berikutnya adalah middleware berikutnya. Untuk middleware terakhir, handler berikutnya mengirim permintaan menggunakan klien HTTP.

Panggil `call_next(request)` (typescript: `next(request)`; csharp: `next(request, cancellationToken)`; go: `next(req)`; java: `nextClient.execute(request, requestOptions)`; php: `$next($request)`; ruby: `call_next.call(request)`; rust: `next.run(request)`) untuk meneruskan permintaan ke handler berikutnya. Kembalikan respons dari panggilan tersebut atau penggantinya. Apa pun sebelum panggilan tersebut berjalan saat permintaan keluar; apa pun setelah panggilan tersebut berjalan saat respons kembali.

<CodeGroup exclude="shell">
  <CodeGroupItem language="cURL">
    Middleware adalah fitur dari [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview). Permintaan HTTP mentah tidak memiliki padanannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Middleware adalah fitur dari [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview). CLI tidak memiliki padanannya.
  </CodeGroupItem>

  ```python Python
  from typing import Any

  from anthropic import Anthropic, APIRequest, APIResponse, CallNext


  def logging_middleware(request: APIRequest, call_next: CallNext) -> APIResponse[Any]:
      # Sebelum permintaan
      print(f"-> {request.method} {request.url}")

      # Teruskan permintaan ke handler berikutnya
      response = call_next(request)

      # Setelah permintaan
      print(f"<- {response.status_code}")

      return response


  # AsyncAnthropic hanya menerima middleware async. Deklarasikan fungsi dengan async def,
  # lakukan await call_next(request), dan gunakan tipe AsyncCallNext serta AsyncAPIResponse.
  client = Anthropic(middleware=[logging_middleware])
  ```

  ```typescript TypeScript
  import type { Middleware } from "@anthropic-ai/sdk";

  const loggingMiddleware: Middleware = async (request, next) => {
    // Sebelum permintaan
    console.log("->", request.method, request.url);

    // Teruskan permintaan ke handler berikutnya
    const response = await next(request);

    // Setelah permintaan
    console.log("<-", response.status);

    return response;
  };

  const client = new Anthropic({ middleware: [loggingMiddleware] });
  ```

  ```csharp C#
  using Anthropic.Core;

  AnthropicClient client = new()
  {
      Handlers =
      [
          Handler.Create(async (request, next, cancellationToken) =>
          {
              // Sebelum permintaan
              Console.WriteLine($"Sending {request.Method} {request.RequestUri}");

              // Teruskan permintaan ke handler berikutnya
              var response = await next(request, cancellationToken);

              // Setelah permintaan
              Console.WriteLine($"Received {(int)response.StatusCode}");

              return response;
          }),
      ],
  };
  ```

  ```go Go
  client := anthropic.NewClient(
  	// option.WithProfile(), option.WithConfig(), dan option.WithFederationTokenProvider()
  	// dapat mengirim ulang permintaan dengan token baru setelah respons 401. Sebagai pengecualian,
  	// middleware yang didaftarkan sebelum opsi tersebut tidak berjalan pada percobaan tersebut.
  	option.WithMiddleware(func(req *http.Request, next option.MiddlewareNext) (*http.Response, error) {
  		// Sebelum permintaan
  		start := time.Now()
  		slog.Info("sending request", "method", req.Method, "url", req.URL)

  		// Teruskan permintaan ke handler berikutnya
  		res, err := next(req)
  		if err != nil {
  			return nil, err
  		}

  		// Setelah permintaan
  		slog.Info("received response", "status", res.StatusCode, "duration", time.Since(start))

  		return res, nil
  	}),
  )
  ```

  ```java Java
  import com.anthropic.core.http.HttpResponse;
  import com.anthropic.core.http.Interceptor;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .fromEnv()
          // Interceptor syncOnly() menyebabkan panggilan asinkron, seperti panggilan melalui
          // client.async(), gagal. Interceptor asyncOnly() menyebabkan panggilan sinkron gagal.
          // Di asyncOnly(), panggil nextClient.executeAsync(request, requestOptions).
          .addInterceptor(Interceptor.syncOnly((nextClient, request, requestOptions) -> {
              // Sebelum permintaan
              IO.println(request.method() + " /" + String.join("/", request.pathSegments()));

              // Teruskan permintaan ke handler berikutnya
              HttpResponse response = nextClient.execute(request, requestOptions);

              // Setelah permintaan
              IO.println(response.statusCode());

              return response;
          }))
          .build();
  }
  ```

  <CodeGroupItem>
    ```php PHP
    use Psr\Http\Message\RequestInterface;
    use Psr\Http\Message\ResponseInterface;

    $loggingMiddleware = function (RequestInterface $request, callable $next): ResponseInterface {
        // Sebelum permintaan
        error_log("-> {$request->getMethod()} {$request->getUri()}");

        // Teruskan permintaan ke handler berikutnya
        $response = $next($request);

        // Setelah permintaan
        error_log("<- {$response->getStatusCode()}");

        return $response;
    };

    $client = new Client(requestOptions: ['middleware' => [$loggingMiddleware]]);
    ```

    Untuk kelas middleware, argumen opsi permintaan, serta cara middleware berinteraksi dengan percobaan ulang, error, dan penandatanganan permintaan, lihat [Middleware di PHP SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/php#middleware).
  </CodeGroupItem>

  ```ruby Ruby
  logging_middleware = lambda do |request, call_next|
    # Sebelum permintaan
    puts "-> #{request.method.upcase} #{request.url}"

    # Teruskan permintaan ke handler berikutnya
    response = call_next.call(request)

    # Setelah permintaan
    puts "<- #{response.status}"

    response
  end

  client = Anthropic::Client.new(middleware: [logging_middleware])
  ```

  ```rust Rust
  use anthropic::{ClientBuilder, middleware};

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let logging = middleware::from_fn(async |request, next| {
          // Sebelum permintaan
          println!("-> {} {}", request.method(), request.uri());

          // Teruskan permintaan ke handler berikutnya
          let response = next.run(request).await?;

          // Setelah permintaan
          println!("<- {}", response.status());

          Ok(response)
      });

      let client = ClientBuilder::from_env().middleware(logging).build()?;
      Ok(())
  }
  ```
</CodeGroup>

Untuk mendaftarkan lebih dari satu middleware, teruskan semua middleware tersebut saat Anda membuat klien (misalnya, `middleware=[first, second]` (typescript, ruby: `middleware: [first, second]`; csharp: `Handlers = [first, second]`; go: `option.WithMiddleware(first, second)`; java: `.addInterceptor(first).addInterceptor(second)`; php: `'middleware' => [$first, $second]`; rust: `.middleware(first).middleware(second)`)).

### Menambahkan middleware untuk satu permintaan

Anda dapat menambahkan middleware ke satu permintaan tanpa mengubah klien. Dalam contoh ini, klien memiliki middleware logging. Satu permintaan juga menjalankan middleware pengukur waktu, dan permintaan lain hanya menjalankan middleware logging.

<CodeGroup exclude="shell">
  <CodeGroupItem language="cURL">
    Middleware adalah fitur dari [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview). Permintaan HTTP mentah tidak memiliki padanannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Middleware adalah fitur dari [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview). CLI tidak memiliki padanannya.
  </CodeGroupItem>

  ```python Python
  client = Anthropic(middleware=[logging_middleware])

  # with_middleware() mengembalikan salinan klien. Untuk menambahkan lebih dari satu middleware,
  # teruskan masing-masing sebagai argumen tersendiri: with_middleware(first, second).
  # Dalam salinan, middleware milik klien berada di urutan pertama dan middleware tambahan di urutan terakhir.
  # Salinan berbagi klien HTTP milik klien, jadi jangan tutup salinan tersebut.
  message = client.with_middleware(timing_middleware).messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
  )
  ```

  ```typescript TypeScript
  const client = new Anthropic({ middleware: [loggingMiddleware] });

  // Untuk permintaan ini, SDK menambahkan timingMiddleware ke akhir daftar middleware
  // klien. SDK tidak mengganti middleware klien.
  const message = await client.messages.create(
    {
      model: "claude-opus-5-6",
      max_tokens: 1024,
      messages: [{ role: "user", content: "Hello, Claude" }]
    },
    { middleware: [timingMiddleware] }
  );
  ```

  <CodeGroupItem>
    Untuk menambahkan handler untuk satu permintaan di C#, tetapkan daftar handler baru pada salinan klien. `WithOptions()` mengembalikan salinan tersebut, dan menetapkan `Handlers` dalam panggilan `WithOptions()` akan mengganti seluruh daftar. Handler dijalankan sesuai urutan daftar baru.

    ```csharp C#
    AnthropicClient client = new() { Handlers = [CreateLoggingHandler()] };

    var message = await client
        .WithOptions(options =>
            options with { Handlers = [CreateLoggingHandler(), CreateTimingHandler()] }
        )
        .Messages.Create(new MessageCreateParams
        {
            Model = Model.ClaudeOpus5_6,
            MaxTokens = 1024,
            Messages = [new UserMessageParam { Content = "Hello, Claude" }],
        });
    ```

    Buat instans baru dari setiap handler. Jangan menggunakan ulang instans handler milik klien (misalnya, `[.. options.Handlers, extra]`). Menggunakan ulang sebuah instans menyebabkan exception, seketika atau pada permintaan selanjutnya.

    Salinan tersebut berbagi `HttpClient` milik klien, jadi jangan panggil `Dispose()` pada salinan tersebut.
  </CodeGroupItem>

  <CodeGroupItem>
    ```go Go
    client := anthropic.NewClient(option.WithMiddleware(loggingMiddleware))

    // Untuk permintaan ini, SDK menambahkan timingMiddleware ke akhir daftar middleware
    // klien. SDK tidak mengganti middleware klien.
    message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
    	Model:     anthropic.ModelClaudeOpus5_6,
    	MaxTokens: 1024,
    	Messages: []anthropic.MessageParam{
    		anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, Claude")),
    	},
    }, option.WithMiddleware(timingMiddleware))
    if err != nil {
    	panic(err)
    }
    ```

    Jika Anda menggunakan paket `bedrock`, `vertex`, atau `aws` dari Go SDK, SDK menyiapkan permintaan untuk platform paket tersebut sebelum middleware yang ditambahkan dijalankan. Middleware yang ditambahkan melihat permintaan yang telah disiapkan, yang dapat berbeda dari permintaan asli. Paket `bedrock` dan `vertex` dapat mengubah URL dan body permintaan. Paket `aws` tidak mengubah URL atau body. Contoh kode dalam dokumentasi ini mengimpor paket `aws` sebagai `anthropicaws`, dan paragraf-paragraf berikut menggunakan nama tersebut.

    Paket `bedrock` dan `anthropicaws` juga menandatangani permintaan dengan AWS Signature Version 4. Setiap paket menghitung tanda tangan dari permintaan, jadi jangan ubah permintaan yang telah ditandatangani. Paket-paket ini tidak menandatangani permintaan jika Anda melakukan autentikasi dengan kunci API.

    Untuk mengubah permintaan, daftarkan middleware pada klien. Jika Anda meneruskan opsi dari paket `bedrock` atau `vertex` ke `anthropic.NewClient()`, letakkan `option.WithMiddleware()` sebelum opsi tersebut. `bedrock.NewMantleClient()` dan `anthropicaws.NewClient()` menerima `option.WithMiddleware()` pada posisi mana pun.

    [Middleware refusal-fallback](https://platform.claude.com/docs/id/cli-sdks-libraries/middleware#built-in-middleware) memerlukan permintaan asli, jadi daftarkan middleware tersebut pada klien dengan cara yang sama.
  </CodeGroupItem>

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.builder()
      .fromEnv()
      .addInterceptor(loggingInterceptor)
      .build();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024)
      .addUserMessage("Hello, Claude")
      .build();

  // withOptions() mengembalikan salinan klien beserta interceptor milik klien.
  // Salinan tersebut berbagi klien HTTP milik klien, jadi jangan tutup salinan tersebut.
  // addInterceptor() menempatkan timingInterceptor di posisi terakhir dalam daftar interceptor salinan.
  Message message = client
      .withOptions(options -> options.addInterceptor(timingInterceptor))
      .messages()
      .create(params);
  ```

  ```php PHP
  $client = new Client(requestOptions: ['middleware' => [$loggingMiddleware]]);

  // Untuk permintaan ini, SDK menambahkan $timingMiddleware ke akhir daftar middleware
  // klien. SDK tidak menggantikan middleware klien.
  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello, Claude']],
      model: Model::CLAUDE_OPUS_5_6,
      requestOptions: ['middleware' => [$timingMiddleware]],
  );
  ```

  ```ruby Ruby
  client = Anthropic::Client.new(middleware: [logging_middleware])

  # Untuk permintaan ini, SDK menambahkan timing_middleware ke akhir daftar middleware
  # klien. SDK tidak mengganti middleware klien.
  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    request_options: { middleware: [timing_middleware] }
  )
  ```

  ```rust Rust
  let client = ClientBuilder::from_env().middleware(logging).build()?;

  let question = MessageParam::user("Hello, Claude");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      .messages([question])
      .build();

  // Untuk permintaan ini, SDK menambahkan `timing` ke akhir daftar middleware milik klien.
  // SDK tidak menggantikan middleware milik klien.
  let message = client.messages().create(params).middleware(timing).await?;
  ```
</CodeGroup>

## Urutan middleware

Middleware dijalankan sesuai urutan Anda mendaftarkannya, dan setiap middleware membungkus middleware berikutnya. Kode “sebelum” dari middleware pertama dijalankan paling awal, dan kode “setelah” dari middleware tersebut dijalankan paling akhir.

Misalnya, daftarkan middleware logging terlebih dahulu, lalu middleware pengukur waktu. Middleware logging membungkus middleware pengukur waktu, dan kode dijalankan dalam urutan berikut:

1. Kode “sebelum” dari middleware logging.
2. Kode “sebelum” dari middleware pengukur waktu.
3. Kode “setelah” dari middleware pengukur waktu.
4. Kode “setelah” dari middleware logging.

Saat Anda menambahkan middleware untuk satu permintaan, setiap SDK kecuali C# SDK meletakkan middleware yang ditambahkan setelah middleware milik klien. Akibatnya, middleware milik klien membungkus middleware yang ditambahkan. Di C# SDK, Anda menetapkan daftar handler yang sepenuhnya baru untuk permintaan tersebut. Handler dijalankan sesuai urutan daftar tersebut. Dalam contoh di bagian [Menambahkan middleware untuk satu permintaan](https://platform.claude.com/docs/id/cli-sdks-libraries/middleware#adding-middleware-for-one-request), middleware logging membungkus middleware pengukur waktu. Kode dijalankan sesuai urutan langkah 1 hingga 4.

## Mengganti klien HTTP

Anda dapat mengganti klien HTTP dengan menetapkan `http_client` (typescript: `fetch`; csharp: `HttpClient`; go: `option.WithHTTPClient()`; java: `ClientOptions.builder().httpClient()`; php: `requestOptions: ['transporter' => $httpClient]`) saat Anda membuat klien, kecuali Anda menggunakan Ruby SDK. Di Ruby SDK, `Anthropic::Client.new` menerima opsi `proxy`.

Halaman [Python SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/python#configuring-the-http-client), [TypeScript SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/typescript#customizing-the-fetch-client), dan [Java SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java#http-client-customization) memberikan detailnya untuk SDK tersebut.

Klien HTTP kustom tidak melompati middleware. Permintaan mencapai klien HTTP setelah semua middleware menjalankan kode “sebelum”-nya.

## Middleware bawaan

SDK menyertakan middleware refusal-fallback. Saat Claude menolak permintaan yang dikirim melalui `client.beta.messages` (csharp, go: `client.Beta.Messages`; java: `client.beta().messages()`; php: `$client->beta->messages`) (`stop_reason: "refusal"`), middleware ini secara otomatis mengirim permintaan tersebut lagi ke model fallback. Permintaan kedua tersebut hanya melewati middleware yang didaftarkan setelah middleware refusal-fallback. Pada permintaan streaming, middleware refusal-fallback dapat mengembalikan penolakan ke kode Anda tanpa mengirim permintaan tersebut lagi, bahkan ketika masih ada model fallback yang tersisa. Middleware refusal-fallback hanya dijalankan jika Anda mendaftarkannya.

[Penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback) mencantumkan model-model yang pengklasifikasi keamanannya dapat menolak permintaan. [Fallback sisi klien dengan middleware SDK](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#client-side-fallback) membahas penyiapan serta memberikan contoh untuk setiap bahasa.

## Ketersediaan

Middleware SDK tersedia atau dalam versi beta, tergantung pada API.

### Dukungan API

* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Berjalan pada panggilan klien SDK Anda ke Managed Agents API. Middleware ini tidak melihat panggilan model yang dilakukan agen di dalam loop-nya.

#### Claude API, [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | [Semua model](https://platform.claude.com/docs/id/models/overview) |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Beta | Semua model |

#### [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock), [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Semua model |
