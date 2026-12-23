---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fast-mode
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 5af4e16741ab599eb74fafec1bac38ea0dddbd56590ea776f9c2d01d64e14e96
---

---
title: Fallback dengan mode cepat
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fast-mode
description: Kecepatan apa yang digunakan oleh percobaan fallback, dan apa yang perlu diatur untuk setiap cara melakukan fallback.
featureMetadata:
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
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

## Fallback sisi server

Sebuah percobaan berjalan dan ditagih pada kecepatan cepat jika permintaan mengatur `speed: "fast"` dan Anda memiliki [mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode#feature-availability) pada model tersebut. Jika tidak, atau ketika batas laju mode cepatnya tercapai, percobaan tersebut berjalan pada kecepatan standar. `speed` pada entri akan menggantikan perilaku ini.

| `speed` pada entri | Percobaan berjalan pada |
| ----- | ----- |
| Tidak diatur | Cepat jika tersedia dan masih ada kapasitas. Jika tidak, standar |
| `null` | Standar, dengan beta `server-side-fallback-2026-07-01`. Dengan `server-side-fallback-2026-06-01`, dianggap tidak diatur |
| `"standard"` | Standar |
| `"fast"` | Hanya cepat. Pada model tanpa mode cepat, seluruh permintaan mengembalikan error 400. Jika batas mode cepat Anda pada model tersebut adalah 0 atau telah tercapai, Anda mendapatkan penolakan sebelumnya |

* Dengan `fallbacks: "default"`, tidak ada entri yang dapat mengatur `speed`. Sebutkan model Anda untuk mengendalikannya.
* Percobaan yang ditolak pada kecepatan cepat lalu berjalan pada kecepatan standar dihitung sebagai dua permintaan terhadap batas permintaan per menit model tersebut.

Untuk mengirim `null`, gunakan bentuk dari SDK:

| SDK | Entri dengan speed `null` |
| ----- | ----- |
| Python | `{"model": model, "speed": None}` |
| TypeScript | `{ model, speed: null }` |
| C# | `new BetaFallbackParam(model) { Speed = null }` |
| Go | `ExtraFields: map[string]any{"speed": nil}` |
| Java | `.speed(Optional.empty())` |
| PHP | `BetaFallbackParam::with(model: $model)->withSpeed(null)` |
| Ruby | `{model: model, speed: nil}` |
| Rust | `Nullable::Null` |

## Fallback sisi klien

Atur `speed` ke `null`, bukan `"standard"`, pada setiap entri. Entri yang tidak menyertakannya akan mencoba ulang pada `"fast"`, yang mengembalikan error 400 pada model tanpa mode cepat. Jika percobaan ulang tersebut malah mendapatkan error 429 atau 529, middleware akan mengirimkannya sekali lagi tanpa `speed`. Entri dengan `"fast"` tetap hanya cepat.

Dengan klien ini, permintaan mode cepat yang ditolak pada Claude Opus 5.5 akan diteruskan ke Claude Opus 4.8 pada kecepatan standar.

<CodeGroup exclude="shell">
  ```python Python
  from anthropic import Anthropic, BetaRefusalFallbackMiddleware

  client = Anthropic(
      middleware=[
          # None menghapus speed dari percobaan ulang
          BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8", "speed": None}]),
      ],
  )

  response = client.beta.messages.create(
      model="claude-opus-5-5",
      max_tokens=1024,
      speed="fast",
      messages=[{"role": "user", "content": "How do I prevent buffer overflows in C?"}],
  )
  print("Served by", response.model)
  ```

  ```typescript TypeScript
  import { betaRefusalFallbackMiddleware } from "@anthropic-ai/sdk";

  const client = new Anthropic({
    // null menghapus speed dari percobaan ulang
    middleware: [betaRefusalFallbackMiddleware([{ model: "claude-opus-4-8", speed: null }])]
  });

  const response = await client.beta.messages.create({
    model: "claude-opus-5-5",
    max_tokens: 1024,
    speed: "fast",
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
              // Speed bernilai null menghapus speed dari percobaan ulang
              Fallbacks = [new(Model.ClaudeOpus4_8) { Speed = null }],
          },
      ],
  };

  MessageCreateParams parameters = new()
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 1024,
      Speed = Speed.Fast,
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
  			[]anthropic.BetaFallbackParam{{
  				Model: anthropic.ModelClaudeOpus4_8,
  				// Field Speed tidak dapat berisi nil, jadi atur di sini untuk menghapus
  				// speed dari percobaan ulang
  				ExtraFields: map[string]any{"speed": nil},
  			}},
  		)),
  	)

  	params := anthropic.BetaMessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_5,
  		MaxTokens: 1024,
  		Speed:     anthropic.BetaMessageNewParamsSpeedFast,
  		Messages: []anthropic.BetaMessageParam{
  			anthropic.NewBetaUserMessage(
  				anthropic.NewBetaTextBlock(
  					"How do I prevent buffer overflows in C?",
  				),
  			),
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
  import com.anthropic.models.beta.messages.BetaFallbackParam;
  // ...

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .fromEnv()
          .addInterceptor(BetaRefusalFallbackInterceptor.builder()
              .addFallback(BetaFallbackParam.builder()
                  .model(Model.CLAUDE_OPUS_4_8)
                  // Nilai speed kosong akan menghapusnya dari percobaan ulang
                  .speed(Optional.empty())
                  .build())
              .build())
          .build();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(1024)
          .speed(MessageCreateParams.Speed.FAST)
          .addUserMessage("How do I prevent buffer overflows in C?")
          .build();

      BetaMessage response = client.beta().messages().create(params);
      IO.println("Served by " + response.model().asString());
  }
  ```

  ```php PHP
  use Anthropic\Lib\Middleware\RefusalFallbackMiddleware;
  // ...

  // Gunakan array: BetaFallbackParam::with(speed: null) membuang nilai null
  $fallback = ['model' => Model::CLAUDE_OPUS_4_8, 'speed' => null];
  $client = new Client(
      requestOptions: [
          'middleware' => [new RefusalFallbackMiddleware([$fallback])],
      ],
  );

  $response = $client->beta->messages->create(
      model: Model::CLAUDE_OPUS_5_5,
      maxTokens: 1024,
      speed: 'fast',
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
  # nil menghapus speed dari percobaan ulang
  fallback = {model: Anthropic::Model::CLAUDE_OPUS_4_8, speed: nil}
  client = Anthropic::Client.new(
    middleware: [Anthropic::BetaRefusalFallbackMiddleware.new([fallback])]
  )

  response = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 1024,
    speed: :fast,
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ]
  )
  puts "Served by #{response.model}"
  ```
</CodeGroup>

## Percobaan ulang Anda sendiri

Hapus `speed` untuk mencoba ulang pada kecepatan standar. Pertahankan hanya jika Anda memiliki mode cepat pada model fallback, beserta beta apa pun yang diperlukannya. Menghapus `speed` menjaga token kredit tetap valid, sedangkan menambahkannya tidak, seperti yang dijelaskan di [Field yang harus cocok](https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption#fields-that-must-match).

## Platform cloud

Hal-hal ini berlaku untuk fallback sisi klien dan untuk percobaan ulang Anda sendiri.

| Platform | Yang perlu dilakukan |
| ----- | ----- |
| Claude Models on Google Cloud (Google managed) | Jangan kirim beta `fast-mode-2026-02-01`. Permintaan berkecepatan standar dengan beta tersebut mengembalikan error 400, dan percobaan ulang middleware akan mengirimkannya lagi. Mode cepat tidak memerlukannya di sana |
| Microsoft Foundry | Mode cepat memiliki [ID model tersendiri](https://platform.claude.com/docs/id/build-with-claude/fast-mode#fast-mode-on-microsoft-foundry). Untuk setiap fallback, sebutkan deployment dari model yang berbeda, tanpa `-fast` |

## Kecepatan mana yang dijalankan

Baca `usage.speed`. Dalam stream, field ini mempertahankan nilai dari event pertama, dan tidak ada field yang menunjukkan kecepatan model fallback yang mengambil alih kemudian.

## Selengkapnya tentang penolakan dan fallback

<CardGroup cols={2}>
  <Card title="Penolakan dan fallback" icon="shield" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback">
    Seperti apa permintaan yang ditolak, dan cara mendapatkan jawaban dari model lain.
  </Card>

  <Card title="Harga penolakan dan fallback" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/pricing">
    Penolakan mana yang ditagih, dan apa yang ditambahkan oleh percobaan ulang pada model lain.
  </Card>

  <Card title="Pemecahan masalah penolakan dan fallback" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/troubleshooting">
    Perbaikan untuk respons kosong, penolakan berulang, dan penolakan yang tidak dicoba ulang oleh fallback mana pun.
  </Card>
</CardGroup>

## Referensi lainnya

<CardGroup cols={2}>
  <Card title="Respons penolakan" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/responses">
    Field-field dari sebuah penolakan, kapan penolakan tiba, dan bagaimana penolakan ditampilkan dalam batch, thread, compaction, dan Managed Agents.
  </Card>

  <Card title="Kategori penolakan" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories">
    Apa yang dicakup oleh setiap nilai kategori penolakan, model mana yang mengembalikannya, dan cara menanganinya.
  </Card>

  <Card title="Model fallback" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models">
    Model mana yang dapat mengambil alih permintaan yang ditolak, dan apa yang perlu diubah dalam permintaan ketika itu terjadi.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Mencoba ulang permintaan yang ditolak pada model lain" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model">
    Deteksi penolakan dalam kode Anda sendiri, kirim permintaan ke model kedua, dan lanjutkan percakapan di sana.
  </Card>
</CardGroup>
