---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/resumption
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: cd7320a00f7382fab0b7f736c3751613cf3682081245ea2717eac2791c4b69b0
---

---
title: Resumable Messages
url: https://platform.claude.com/docs/id/build-with-claude/resumption
description: Lanjutkan respons panjang dari titik berhentinya, dengan token pelanjutan.
featureMetadata:
  status: beta
  betaHeader: resumption-2026-10-08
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
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-opus-4-8
  supportedPlatforms:
    Claude API: beta
    Amazon Bedrock:
      availability: beta
      note: Tidak tersedia di AWS GovCloud.
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: Hanya melalui InvokeModel (bukan Converse). Tidak tersedia di AWS GovCloud.
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

Misalkan Anda meminta Claude membuat panduan sepanjang 30.000 kata, dan respons mencapai batas panjangnya di tengah kalimat. Anda menginginkan sisa panduan tersebut, bukan panduan yang baru.

Resumable Messages memungkinkan satu giliran asisten mencakup beberapa permintaan. Respons yang panjang dapat dijeda lalu diselesaikan pada permintaan berikutnya, sehingga Claude melanjutkan pekerjaannya alih-alih memulai dari awal.

Resumable Messages berada dalam tahap beta. Ini adalah fitur beta, yang disediakan berdasarkan perjanjian Anda dengan Anthropic, seperti [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan bagian Beta Services dari [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms).

## Kapan menggunakan Resumable Messages

Gunakan Resumable Messages ketika Anda:

* Membutuhkan lebih banyak output dalam satu giliran daripada yang diizinkan oleh satu permintaan
* Membutuhkan lebih banyak waktu untuk satu giliran daripada yang diizinkan oleh satu permintaan
* Memiliki respons panjang yang berhenti di tengah kalimat atau di tengah pemanggilan alat

Resumable Messages ditujukan untuk respons yang panjang, dan respons yang pendek mungkin tidak mendapatkan “resumption token” (token pelanjutan). Dalam hal ini, ikuti [Respons tidak memiliki token](https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting#the-response-has-no-token) di Pemecahan masalah Resumable Messages.

## Cara kerja Resumable Messages

Ketika respons berhenti pada `max_tokens`, pada [server timeout](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#server-timeout), atau dengan `pause_turn`, API dapat menjeda giliran dan mengembalikan token pelanjutan. Klien dapat mengirim kembali blok yang sudah lengkap beserta token tersebut, dan Claude melanjutkan dari titik berhentinya.

![Sebuah giliran dijeda dengan token pelanjutan, dan permintaan kedua melanjutkannya dari titik berhentinya.](https://platform.claude.com/docs/id/images/resumable-messages-flow.svg)

Urutan antara aplikasi Anda dan Claude API, sesuai urutan berikut. 1. Aplikasi Anda mengirim permintaan yang mengaktifkan Resumable Messages: header anthropic-beta resumption-2026-10-08, pesan user, dan resumption bertipe enabled. 2. API menjeda giliran dan mengembalikan token pelanjutan. Dalam contoh ini, content berisi blok thinking yang sudah lengkap, dan incomplete\_content berisi item incomplete\_text yang tidak Anda kirim kembali. stop\_reason-nya adalah max\_tokens. Field stop\_details.resumption memiliki tipe available dan token, yang mewakili blok yang belum lengkap. 3. Aplikasi Anda mengirim permintaan yang sama dengan blok yang sudah lengkap di pesan assistant dan token di resumption. 4. Claude melanjutkan dari titik berhentinya, dan blok text tiba secara utuh, dengan output dari sebelum jeda dan output baru. stop\_reason end\_turn berarti giliran telah selesai. Jika giliran dijeda lagi, aplikasi Anda menambahkan blok-blok baru dan mengirim token yang baru, mengulangi langkah 3 dan 4. Hasilnya adalah satu giliran asisten dari dua permintaan: blok thinking dari respons 1 dan blok text dari respons 2.

API memutar ulang blok yang belum lengkap saat Anda melanjutkan, sehingga Anda tidak mengirimkannya kembali. “Resuming request” (permintaan pelanjutan) juga dapat dijeda: satu giliran dapat memerlukan beberapa permintaan pelanjutan ketika output berukuran besar dibandingkan `max_tokens` atau server timeout.

## Melanjutkan secara otomatis

SDK dapat melakukan pelanjutan untuk Anda. Berikan `BetaAutoResumeMiddleware` (typescript: `betaAutoResumeMiddleware()`; csharp: `BetaAutoResumeHandler`; go: `betaresumption.WithResumes()`; java: `BetaAutoResumeInterceptor`; rust: `beta_max_resumes()`) saat Anda membuat klien, dengan batas pada permintaan pelanjutan di setiap giliran. Untuk permintaan melalui `client.beta.messages` (csharp, go: `client.Beta.Messages`; java, rust: `client.beta().messages()`; php: `$client->beta->messages`), SDK mengaktifkan Resumable Messages, mengirim header beta, dan mengembalikan output dari semua permintaan sebagai satu respons. Stream-nya tidak mengulang output dari sebelum jeda. API menagih setiap permintaan tersebut. Poin-poin yang perlu diperiksa di [Melanjutkan giliran](https://platform.claude.com/docs/id/build-with-claude/resumption#resume-a-turn) juga berlaku, dan [Helper SDK](https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases#sdk-helpers) mencantumkan aturannya.

<CodeGroup exclude="shell:cURL, shell:CLI">
  ```python Python
  from anthropic import Anthropic, BetaAutoResumeMiddleware

  client = Anthropic(middleware=[BetaAutoResumeMiddleware(max_resumes=3)])

  with client.beta.messages.stream(
      model="claude-opus-5-6",
      max_tokens=32768,
      messages=[{"role": "user", "content": "Write a 30,000-word guide to SQL indexes."}],
  ) as stream:
      response = stream.get_final_message()

  print(response.stop_details)
  ```

  ```typescript TypeScript
  import { betaAutoResumeMiddleware } from "@anthropic-ai/sdk";

  const client = new Anthropic({
    middleware: [betaAutoResumeMiddleware({ maxResumes: 3 })]
  });

  const stream = client.beta.messages.stream({
    model: "claude-opus-5-6",
    max_tokens: 32768,
    messages: [{ role: "user", content: "Write a 30,000-word guide to SQL indexes." }]
  });

  const response = await stream.finalMessage();
  console.log(response.stop_details);
  ```

  ```csharp C#
  using Anthropic.Helpers;
  using Anthropic.Models.Beta.Messages;
  using Model = Anthropic.Models.Messages.Model;

  AnthropicClient client = new() { Handlers = [new BetaAutoResumeHandler(maxResumes: 3)] };

  var stream = client.Beta.Messages.CreateStreaming(
      new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 32768,
          Messages =
          [
              new BetaUserMessageParam { Content = "Write a 30,000-word guide to SQL indexes." },
          ],
      }
  );

  var response = await stream.Aggregate();
  Console.WriteLine(response.StopDetails);
  ```

  ```go Go
  import (
  	// ...
  	"github.com/anthropics/anthropic-sdk-go/v2/lib/betaresumption"
  )

  func main() {
  	client := anthropic.NewClient(betaresumption.WithResumes(3))
  	ctx := context.Background()

  	stream := client.Beta.Messages.NewStreaming(ctx, anthropic.BetaMessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 32768,
  		Messages: []anthropic.BetaMessageParam{
  			anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Write a 30,000-word guide to SQL indexes.")),
  		},
  	})

  	response := anthropic.BetaMessage{}
  	for stream.Next() {
  		if err := response.Accumulate(stream.Current()); err != nil {
  			log.Fatal(err)
  		}
  	}
  	if err := stream.Err(); err != nil {
  		log.Fatal(err)
  	}

  	fmt.Println(response.StopDetails.RawJSON())
  }
  ```

  ```java Java
  import com.anthropic.helpers.BetaAutoResumeInterceptor;
  import com.anthropic.helpers.BetaMessageAccumulator;
  import com.anthropic.models.beta.messages.MessageCreateParams;

  void main() {
      var client = AnthropicOkHttpClient.builder()
          .fromEnv()
          .addInterceptor(BetaAutoResumeInterceptor.builder().maxResumes(3).build())
          .build();

      var request = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(32768)
          .addUserMessage("Write a 30,000-word guide to SQL indexes.")
          .build();

      var accumulator = BetaMessageAccumulator.create();
      try (var stream = client.beta().messages().createStreaming(request)) {
          stream.stream().forEach(accumulator::accumulate);
      }

      accumulator.message().stopDetails().ifPresent(IO::println);
  }
  ```

  ```php PHP
  use Anthropic\Lib\Middleware\BetaAutoResumeMiddleware;
  use Anthropic\Lib\Streaming\MessageAccumulator;

  $client = new Client(
      requestOptions: ['middleware' => [new BetaAutoResumeMiddleware(maxResumes: 3)]],
  );

  $stream = $client->beta->messages->createStream(
      maxTokens: 32768,
      messages: [['role' => 'user', 'content' => 'Write a 30,000-word guide to SQL indexes.']],
      model: Model::CLAUDE_OPUS_5_6,
  );

  $accumulator = MessageAccumulator::forBetaMessages();
  foreach ($stream as $event) {
      $accumulator->accumulate($event);
  }

  echo json_encode($accumulator->message()->stopDetails), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new(
    middleware: [Anthropic::BetaAutoResumeMiddleware.new(max_resumes: 3)]
  )

  response = client.beta.messages.stream(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 32768,
    messages: [{ role: "user", content: "Write a 30,000-word guide to SQL indexes." }]
  ).accumulated_message

  puts response.stop_details
  ```

  ```rust Rust
  use anthropic::types::beta::messages::{BetaMessageParam, MessageCreateParams};
  use anthropic::types::messages::Model;

  let client = anthropic::ClientBuilder::from_env()
      .beta_max_resumes(3)
      .build()?;

  let question = BetaMessageParam::user("Write a 30,000-word guide to SQL indexes.");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(32_768)
      .add_message(question)
      .build();

  let call = client.beta().messages().create_stream(params);
  let response = call.accumulate().await?.final_message().await?;
  println!("{:?}", response.stop_details);
  ```
</CodeGroup>

Respons dapat belum selesai jika giliran mencapai batas Anda atau tidak mendapatkan token. Periksa respons tersebut seperti yang dijelaskan di [Menangani respons terakhir](https://platform.claude.com/docs/id/build-with-claude/resumption#handle-the-last-response).

## Melanjutkan giliran

Tanpa pelanjutan otomatis, kirim permintaan yang mengaktifkan Resumable Messages, lalu kirim kembali token dari setiap respons yang dijeda hingga giliran berakhir. Periksa poin-poin berikut terlebih dahulu, bahkan jika SDK melanjutkan giliran untuk Anda:

* **Kredensial:** Di Claude API, masuklah menggunakan CLI, seperti yang dijelaskan di [Login interaktif](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#interactive-login). Permintaan di halaman ini [mengambil token akses dari proses masuk tersebut](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/scripting#authenticate-curl-requests-with-cli-credentials). [Autentikasi](https://platform.claude.com/docs/id/manage-claude/authentication) mencantumkan kredensial lainnya.
* **Platform cloud:** Di platform cloud, gunakan kredensial platform tersebut, dan baca [Platform cloud](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#cloud-platforms) terlebih dahulu. Beberapa aturannya mencegah token hilang atau biaya yang lebih tinggi.
* **SDK:** SDK dapat [melanjutkan secara otomatis](https://platform.claude.com/docs/id/build-with-claude/resumption#resume-automatically). Jika Anda menggunakan SDK, baca [Helper SDK](https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases#sdk-helpers) terlebih dahulu. Beberapa helper tidak berfungsi dengan Resumable Messages.
* **Timeout klien:** Jika klien Anda membatasi waktu seluruh permintaan, atur timeout tersebut ke [server timeout](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#server-timeout) atau lebih tinggi, agar klien menunggu respons.

### Mengirim permintaan pertama

Kirim [header beta](https://platform.claude.com/docs/id/api/beta-headers) `resumption-2026-10-08` dan `"resumption": {"type": "enabled"}`, tanpa token. Lakukan streaming pada setiap permintaan, seperti yang Anda lakukan pada [permintaan panjang](https://platform.claude.com/docs/id/api/errors#long-requests) lainnya. Bangun setiap respons dari [event stream](https://platform.claude.com/docs/id/build-with-claude/resumption-responses#stream-events)-nya, dan jangan masukkan sebuah blok ke `content` jika blok tersebut ditutup dengan `incomplete: true`. Dengan SDK, bacalah [pesan akhir](https://platform.claude.com/docs/id/build-with-claude/streaming#get-the-final-message-without-handling-events) sebagai gantinya. Pesan tersebut memiliki field yang sama dengan respons tanpa streaming.

<CodeGroup>
  ```bash cURL
  # API mengembalikan event stream. Token berada di event message_delta.
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: resumption-2026-10-08" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 32768,
      "stream": true,
      "messages": [
        {"role": "user", "content": "Write a 30,000-word guide to SQL indexes."}
      ],
      "resumption": {"type": "enabled"}
    }'
  ```

  ```bash CLI
  # CLI mencetak event stream. Token ada di event message_delta.
  ant beta:messages create \
    --beta resumption-2026-10-08 \
    --stream \
    --model claude-opus-5-6 \
    --max-tokens 32768 \
    --message '{role: user, content: "Write a 30,000-word guide to SQL indexes."}' \
    --resumption '{type: enabled}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  with client.beta.messages.stream(
      model="claude-opus-5-6",
      max_tokens=32768,
      messages=[{"role": "user", "content": "Write a 30,000-word guide to SQL indexes."}],
      resumption={"type": "enabled"},
      betas=["resumption-2026-10-08"],
  ) as stream:
      response = stream.get_final_message()

  print(response.stop_details)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const stream = client.beta.messages.stream({
    model: "claude-opus-5-6",
    max_tokens: 32768,
    messages: [{ role: "user", content: "Write a 30,000-word guide to SQL indexes." }],
    resumption: { type: "enabled" },
    betas: ["resumption-2026-10-08"]
  });

  const response = await stream.finalMessage();
  console.log(response.stop_details);
  ```

  ```csharp C#
  using Anthropic.Models.Beta;
  using Anthropic.Models.Beta.Messages;
  using Model = Anthropic.Models.Messages.Model;

  AnthropicClient client = new();

  var stream = client.Beta.Messages.CreateStreaming(
      new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 32768,
          Messages =
          [
              new BetaUserMessageParam { Content = "Write a 30,000-word guide to SQL indexes." },
          ],
          Resumption = new BetaResumptionEnabled(),
          Betas = [AnthropicBeta.Resumption2026_10_08],
      }
  );

  var response = await stream.Aggregate();
  Console.WriteLine(response.StopDetails);
  ```

  ```go Go
  client := anthropic.NewClient()
  ctx := context.Background()

  stream := client.Beta.Messages.NewStreaming(ctx, anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 32768,
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Write a 30,000-word guide to SQL indexes.")),
  	},
  	Resumption: anthropic.BetaResumptionParamUnion{
  		OfEnabled: &anthropic.BetaResumptionEnabledParam{},
  	},
  	Betas: []anthropic.AnthropicBeta{anthropic.AnthropicBetaResumption2026_10_08},
  })

  response := anthropic.BetaMessage{}
  for stream.Next() {
  	if err := response.Accumulate(stream.Current()); err != nil {
  		log.Fatal(err)
  	}
  }
  if err := stream.Err(); err != nil {
  	log.Fatal(err)
  }

  fmt.Println(response.StopDetails.RawJSON())
  ```

  ```java Java
  import com.anthropic.helpers.BetaMessageAccumulator;
  import com.anthropic.models.beta.AnthropicBeta;
  import com.anthropic.models.beta.messages.BetaResumptionEnabled;
  import com.anthropic.models.beta.messages.MessageCreateParams;

  void main() {
      var client = AnthropicOkHttpClient.fromEnv();

      var request = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(32768)
          .addUserMessage("Write a 30,000-word guide to SQL indexes.")
          .resumption(BetaResumptionEnabled.builder().build())
          .addBeta(AnthropicBeta.RESUMPTION_2026_10_08)
          .build();

      var accumulator = BetaMessageAccumulator.create();
      try (var stream = client.beta().messages().createStreaming(request)) {
          stream.stream().forEach(accumulator::accumulate);
      }

      accumulator.message().stopDetails().ifPresent(IO::println);
  }
  ```

  ```php PHP
  use Anthropic\Beta\AnthropicBeta;
  use Anthropic\Beta\Messages\BetaResumptionEnabled;
  use Anthropic\Lib\Streaming\MessageAccumulator;

  $client = new Client();

  $stream = $client->beta->messages->createStream(
      maxTokens: 32768,
      messages: [['role' => 'user', 'content' => 'Write a 30,000-word guide to SQL indexes.']],
      model: Model::CLAUDE_OPUS_5_6,
      resumption: BetaResumptionEnabled::with(),
      betas: [AnthropicBeta::RESUMPTION_2026_10_08],
  );

  $accumulator = MessageAccumulator::forBetaMessages();
  foreach ($stream as $event) {
      $accumulator->accumulate($event);
  }

  echo json_encode($accumulator->message()->stopDetails), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.beta.messages.stream(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 32768,
    messages: [{ role: "user", content: "Write a 30,000-word guide to SQL indexes." }],
    resumption: { type: :enabled },
    betas: [Anthropic::AnthropicBeta::RESUMPTION_2026_10_08]
  ).accumulated_message

  puts response.stop_details
  ```

  ```rust Rust
  use anthropic::types::beta::AnthropicBeta;
  use anthropic::types::beta::messages::{
      BetaMessageParam, BetaResumptionParam, MessageCreateParams,
  };
  use anthropic::types::messages::Model;

  let client = anthropic::Client::from_env()?;

  let question = BetaMessageParam::user("Write a 30,000-word guide to SQL indexes.");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(32_768)
      .add_message(question)
      .resumption(BetaResumptionParam::enabled())
      .add_beta(AnthropicBeta::Resumption2026_10_08)
      .build();

  let call = client.beta().messages().create_stream(params);
  let response = call.accumulate().await?.final_message().await?;
  println!("{:?}", response.stop_details);
  ```
</CodeGroup>

Dalam contoh ini, respons menyelesaikan [blok `thinking`](https://platform.claude.com/docs/id/build-with-claude/thinking), lalu mencapai `max_tokens` di dalam blok `text`. Tanpa streaming, responsnya terlihat seperti ini:

```json Paused response
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "content": [{ "type": "thinking", "thinking": "", "signature": "EqQBCgIYAhIM..." }],
  "incomplete_content": [{ "type": "incomplete_text", "text": "An ind", "citations": null }],
  "stop_reason": "max_tokens",
  "stop_details": {
    "type": "max_tokens",
    "resumption": { "type": "available", "token": "Er0BCkYIBxgC..." }
  }
}
```

`content` berisi blok yang sudah lengkap, dan `stop_details.resumption` berisi token. `incomplete_content` hanya bersifat informatif, jadi jangan kirim kembali item-itemnya di `messages`. [Field respons](https://platform.claude.com/docs/id/build-with-claude/resumption-responses#response-fields) menjelaskan setiap field.

### Mengirim kembali token

API menagih setiap permintaan yang dilayaninya, termasuk percobaan ulang, jadi [tetapkan anggaran untuk giliran tersebut](https://platform.claude.com/docs/id/build-with-claude/resumption-pricing#controlling-spend). Selama `stop_details.resumption` memiliki tipe `available`, ulangi langkah-langkah berikut:

1. Tambahkan `content` dari respons ke satu pesan `assistant` di akhir `messages`. Gunakan pesan yang sama untuk setiap respons dalam giliran tersebut. Jika tidak ada blok dari giliran yang dijeda yang sudah lengkap, biarkan `messages` apa adanya. Kirim kembali blok `tool_use` yang sudah lengkap tanpa `tool_result`, seperti yang dijelaskan di [Alat klien](https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases#client-tools).
2. Atur `resumption.token` ke token dari respons tersebut. Jika sebuah respons mengembalikan `container`, [kirim juga ID container](https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases#server-tools) tersebut.
3. Kirim permintaan lagi. Ubah hanya [field yang dapat diubah](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#fields-that-can-change).

Jika permintaan gagal, lihat [Pemecahan masalah Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting). Percobaan ulang dapat menjalankan alat server lagi.

Contoh ini melanjutkan giliran satu kali. Untuk melanjutkan lagi, tambahkan blok-blok baru ke pesan `assistant` yang sama dan gunakan token yang baru. Di bagian contoh yang menampilkan blok dan token, gunakan blok dan token dari respons Anda yang dijeda:

<CodeGroup>
  ```bash cURL
  # API mengembalikan event stream. Token ada di event message_delta.
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: resumption-2026-10-08" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 32768,
      "stream": true,
      "messages": [
        {"role": "user", "content": "Write a 30,000-word guide to SQL indexes."},
        {
          "role": "assistant",
          "content": [
            {"type": "thinking", "thinking": "", "signature": "EqQBCgIYAhIM..."}
          ]
        }
      ],
      "resumption": {"type": "enabled", "token": "Er0BCkYIBxgC..."}
    }'
  ```

  ```bash CLI
  # CLI mencetak event stream. Token berada di event message_delta.
  ant beta:messages create --beta resumption-2026-10-08 --stream <<'YAML'
  model: claude-opus-5-6
  max_tokens: 32768
  messages:
    - role: user
      content: Write a 30,000-word guide to SQL indexes.
    - role: assistant
      content:
        - type: thinking
          thinking: ""
          signature: EqQBCgIYAhIM...
  resumption:
    type: enabled
    token: Er0BCkYIBxgC...
  YAML
  ```

  ```python Python
  from anthropic.types.beta import BetaMessageParam

  client = anthropic.Anthropic()

  messages: list[BetaMessageParam] = [
      {"role": "user", "content": "Write a 30,000-word guide to SQL indexes."}
  ]

  with client.beta.messages.stream(
      model="claude-opus-5-6",
      max_tokens=32768,
      messages=messages,
      resumption={"type": "enabled"},
      betas=["resumption-2026-10-08"],
  ) as stream:
      paused = stream.get_final_message()

  resumption = None
  if details := paused.stop_details:
      match details.type:
          case "max_tokens" | "server_timeout" | "pause_turn":
              resumption = details.resumption

  if resumption and resumption.type == "available":
      # Tambahkan blok yang sudah lengkap, jika ada
      if paused.content:
          messages.append({"role": "assistant", "content": paused.content})

      # Kirim permintaan yang sama beserta token
      with client.beta.messages.stream(
          model="claude-opus-5-6",
          max_tokens=32768,
          messages=messages,
          resumption={"type": "enabled", "token": resumption.token},
          betas=["resumption-2026-10-08"],
      ) as stream:
          resumed = stream.get_final_message()
      print(resumed.stop_details)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const request: Anthropic.Beta.MessageCreateParams = {
    model: "claude-opus-5-6",
    max_tokens: 32768,
    messages: [{ role: "user", content: "Write a 30,000-word guide to SQL indexes." }],
    resumption: { type: "enabled" },
    betas: ["resumption-2026-10-08"]
  };

  const paused = await client.beta.messages.stream(request).finalMessage();

  let token: string | undefined;
  switch (paused.stop_details?.type) {
    case "max_tokens":
    case "server_timeout":
    case "pause_turn":
      if (paused.stop_details.resumption?.type === "available") {
        token = paused.stop_details.resumption.token;
      }
  }

  if (token) {
    // Tambahkan blok yang sudah lengkap, jika ada
    if (paused.content.length > 0) {
      request.messages.push({ role: "assistant", content: paused.content });
    }

    // Kirim permintaan yang sama beserta token
    const resumed = await client.beta.messages
      .stream({ ...request, resumption: { type: "enabled", token } })
      .finalMessage();
    console.log(resumed.stop_details);
  }
  ```

  ```csharp C#
  using Anthropic.Models.Beta;
  using Anthropic.Models.Beta.Messages;
  using Model = Anthropic.Models.Messages.Model;

  AnthropicClient client = new();

  var request = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 32768,
      Messages =
      [
          new BetaUserMessageParam { Content = "Write a 30,000-word guide to SQL indexes." },
      ],
      Resumption = new BetaResumptionEnabled(),
      Betas = [AnthropicBeta.Resumption2026_10_08],
  };

  var paused = await client.Beta.Messages.CreateStreaming(request).Aggregate();

  var resumption = paused.StopDetails?.Value switch
  {
      BetaMaxTokensStopDetails details => details.Resumption,
      BetaServerTimeoutStopDetails details => details.Resumption,
      BetaPauseStopDetails details => details.Resumption,
      _ => null,
  };

  if (resumption?.Value is BetaResumptionAvailable available)
  {
      // Tambahkan blok yang sudah lengkap, jika ada
      List<BetaMessageParam> messages = [.. request.Messages];
      if (paused.Content.Count > 0)
      {
          messages.Add(
              new BetaAssistantMessageParam
              {
                  Content = paused.Content
                      .Select(block => new BetaContentBlockParam(block.Json))
                      .ToList(),
              }
          );
      }

      // Kirim permintaan yang sama beserta token
      var stream = client.Beta.Messages.CreateStreaming(
          request with
          {
              Messages = messages,
              Resumption = new BetaResumptionEnabled { Token = available.Token },
          }
      );
      var resumed = await stream.Aggregate();
      Console.WriteLine(resumed.StopDetails);
  }
  ```

  ```go Go
  func streamMessage(ctx context.Context, client anthropic.Client, request anthropic.BetaMessageNewParams) anthropic.BetaMessage {
  	stream := client.Beta.Messages.NewStreaming(ctx, request)
  	message := anthropic.BetaMessage{}
  	for stream.Next() {
  		if err := message.Accumulate(stream.Current()); err != nil {
  			log.Fatal(err)
  		}
  	}
  	if err := stream.Err(); err != nil {
  		log.Fatal(err)
  	}
  	return message
  }

  func main() {
  	client := anthropic.NewClient()
  	ctx := context.Background()

  	request := anthropic.BetaMessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 32768,
  		Messages: []anthropic.BetaMessageParam{
  			anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Write a 30,000-word guide to SQL indexes.")),
  		},
  		Resumption: anthropic.BetaResumptionParamUnion{
  			OfEnabled: &anthropic.BetaResumptionEnabledParam{},
  		},
  		Betas: []anthropic.AnthropicBeta{anthropic.AnthropicBetaResumption2026_10_08},
  	}

  	paused := streamMessage(ctx, client, request)

  	var resumption anthropic.BetaStopDetailsResumptionUnion
  	switch details := paused.StopDetails.AsAny().(type) {
  	case anthropic.BetaMaxTokensStopDetails:
  		resumption = details.Resumption
  	case anthropic.BetaServerTimeoutStopDetails:
  		resumption = details.Resumption
  	case anthropic.BetaPauseStopDetails:
  		resumption = details.Resumption
  	}

  	if available, ok := resumption.AsAny().(anthropic.BetaResumptionAvailable); ok {
  		// Tambahkan blok yang sudah lengkap, jika ada
  		if len(paused.Content) > 0 {
  			request.Messages = append(request.Messages, paused.ToParam())
  		}

  		// Kirim permintaan yang sama beserta token
  		request.Resumption.OfEnabled.Token = anthropic.String(available.Token)
  		resumed := streamMessage(ctx, client, request)
  		fmt.Println(resumed.StopDetails.RawJSON())
  	}
  }
  ```

  ```java Java
  import com.anthropic.client.AnthropicClient;
  import com.anthropic.helpers.BetaMessageAccumulator;
  import com.anthropic.models.beta.AnthropicBeta;
  import com.anthropic.models.beta.messages.BetaMessage;
  import com.anthropic.models.beta.messages.BetaResumptionEnabled;
  import com.anthropic.models.beta.messages.BetaStopDetailsResumption;
  import com.anthropic.models.beta.messages.MessageCreateParams;

  BetaMessage streamMessage(AnthropicClient client, MessageCreateParams request) {
      var accumulator = BetaMessageAccumulator.create();
      try (var stream = client.beta().messages().createStreaming(request)) {
          stream.stream().forEach(accumulator::accumulate);
      }
      return accumulator.message();
  }

  void main() {
      var client = AnthropicOkHttpClient.fromEnv();

      var request = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(32768)
          .addUserMessage("Write a 30,000-word guide to SQL indexes.")
          .resumption(BetaResumptionEnabled.builder().build())
          .addBeta(AnthropicBeta.RESUMPTION_2026_10_08)
          .build();

      var paused = streamMessage(client, request);

      paused.stopDetails()
          .map(details -> switch (details.type().value()) {
              case MAX_TOKENS -> details.asMaxTokens().resumption();
              case SERVER_TIMEOUT -> details.asServerTimeout().resumption();
              case PAUSE_TURN -> details.asPauseTurn().resumption();
              default -> null;
          })
          .flatMap(BetaStopDetailsResumption::available)
          .ifPresent(available -> {
              // Tambahkan blok yang sudah lengkap, jika ada
              var resumingRequest = request.toBuilder();
              if (!paused.content().isEmpty()) {
                  resumingRequest.addMessage(paused);
              }

              // Kirim permintaan yang sama beserta token
              resumingRequest.resumption(BetaResumptionEnabled.builder()
                  .token(available.token())
                  .build());
              var resumed = streamMessage(client, resumingRequest.build());
              resumed.stopDetails().ifPresent(IO::println);
          });
  }
  ```

  ```php PHP
  use Anthropic\Beta\AnthropicBeta;
  use Anthropic\Beta\Messages\BetaMaxTokensStopDetails;
  use Anthropic\Beta\Messages\BetaMessage;
  use Anthropic\Beta\Messages\BetaPauseStopDetails;
  use Anthropic\Beta\Messages\BetaResumptionAvailable;
  use Anthropic\Beta\Messages\BetaResumptionEnabled;
  use Anthropic\Beta\Messages\BetaServerTimeoutStopDetails;
  use Anthropic\Lib\Streaming\MessageAccumulator;

  function finalMessage(iterable $stream): BetaMessage
  {
      $accumulator = MessageAccumulator::forBetaMessages();
      foreach ($stream as $event) {
          $accumulator->accumulate($event);
      }

      return $accumulator->message();
  }

  $client = new Client();

  $messages = [['role' => 'user', 'content' => 'Write a 30,000-word guide to SQL indexes.']];

  $paused = finalMessage($client->beta->messages->createStream(
      maxTokens: 32768,
      messages: $messages,
      model: Model::CLAUDE_OPUS_5_6,
      resumption: BetaResumptionEnabled::with(),
      betas: [AnthropicBeta::RESUMPTION_2026_10_08],
  ));

  $details = $paused->stopDetails;
  $resumption = match (true) {
      $details instanceof BetaMaxTokensStopDetails,
      $details instanceof BetaServerTimeoutStopDetails,
      $details instanceof BetaPauseStopDetails => $details->resumption ?? null,
      default => null,
  };

  if ($resumption instanceof BetaResumptionAvailable) {
      // Tambahkan blok yang sudah lengkap, jika ada
      if ($paused->content !== []) {
          $messages[] = ['role' => 'assistant', 'content' => $paused->content];
      }

      // Kirim permintaan yang sama dengan token tersebut
      $resumed = finalMessage($client->beta->messages->createStream(
          maxTokens: 32768,
          messages: $messages,
          model: Model::CLAUDE_OPUS_5_6,
          resumption: BetaResumptionEnabled::with(token: $resumption->token),
          betas: [AnthropicBeta::RESUMPTION_2026_10_08],
      ));
      echo json_encode($resumed->stopDetails), PHP_EOL;
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  request = {
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 32768,
    messages: [{ role: "user", content: "Write a 30,000-word guide to SQL indexes." }],
    resumption: { type: :enabled },
    betas: [Anthropic::AnthropicBeta::RESUMPTION_2026_10_08]
  }

  paused = client.beta.messages.stream(**request).accumulated_message

  resumption =
    case (details = paused.stop_details)
    when Anthropic::Beta::BetaMaxTokensStopDetails,
         Anthropic::Beta::BetaServerTimeoutStopDetails,
         Anthropic::Beta::BetaPauseStopDetails
      details.resumption
    end

  if resumption.is_a?(Anthropic::Beta::BetaResumptionAvailable)
    # Tambahkan blok yang sudah lengkap, jika ada
    unless paused.content.empty?
      request[:messages] << { role: "assistant", content: paused.content }
    end

    # Kirim permintaan yang sama dengan token tersebut
    resumed = client.beta.messages.stream(
      **request,
      resumption: { type: :enabled, token: resumption.token }
    ).accumulated_message
    puts resumed.stop_details
  end
  ```

  ```rust Rust
  use anthropic::types::beta::AnthropicBeta;
  use anthropic::types::beta::messages::{
      BetaMessageParam, BetaResumptionEnabled, BetaResumptionParam, BetaStopDetails,
      BetaStopDetailsResumption, MessageCreateParams,
  };
  use anthropic::types::messages::Model;

  let client = anthropic::Client::from_env()?;

  let question = BetaMessageParam::user("Write a 30,000-word guide to SQL indexes.");
  let mut params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(32_768)
      .add_message(question)
      .resumption(BetaResumptionParam::enabled())
      .add_beta(AnthropicBeta::Resumption2026_10_08)
      .build();

  let call = client.beta().messages().create_stream(&params);
  let paused = call.accumulate().await?.final_message().await?;

  let resumption = match &paused.stop_details {
      Some(BetaStopDetails::MaxTokens(details)) => Some(&details.resumption),
      Some(BetaStopDetails::ServerTimeout(details)) => Some(&details.resumption),
      Some(BetaStopDetails::PauseTurn(details)) => Some(&details.resumption),
      _ => None,
  };

  if let Some(BetaStopDetailsResumption::Available(available)) = resumption {
      // Tambahkan blok yang sudah lengkap, jika ada
      if !paused.content.is_empty() {
          params = params.add_message(paused.clone());
      }

      // Kirim permintaan yang sama beserta token
      let params = params.resumption(BetaResumptionEnabled::new().token(&available.token));
      let call = client.beta().messages().create_stream(params);
      let resumed = call.accumulate().await?.final_message().await?;
      println!("{:?}", resumed.stop_details);
  }
  ```
</CodeGroup>

Ketika sebuah blok selesai, blok tersebut tiba di `content` dengan seluruh outputnya dari setiap permintaan. Anda tidak pernah perlu menggabungkan dua bagian dari sebuah blok.

## Menangani respons terakhir

Berhentilah ketika `stop_details` tidak memiliki token `available`. Pada penghentian seperti `end_turn` atau `tool_use`, `stop_details` sama sekali tidak memiliki field `resumption`.

Kemudian, periksa `stop_reason`. Pada `tool_use`, `refusal`, `model_context_window_exceeded`, `max_tokens`, `server_timeout`, atau `pause_turn`, ikuti [Alasan berhenti](https://platform.claude.com/docs/id/build-with-claude/resumption-responses#stop-reasons). Jangan jalankan pemanggilan alat dari respons yang ditolak.

Dengan nilai seperti `end_turn`, giliran berakhir. Tambahkan `content` dari respons ini ke pesan `assistant` yang sama, lalu kirim pesan `user` berikutnya tanpa token. Dalam kasus langka [`schema_enforcement_failed`](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting#schema-enforcement-failed), buang respons tersebut sebagai gantinya, dan jangan jalankan pemanggilan alatnya.

Jika respons berhenti di dalam sebuah blok, `content` tidak menyertakan blok tersebut dan dapat kosong. Kecuali penghentiannya adalah `refusal`, Anda dapat menampilkan output tersebut. Bacalah dari [`incomplete_content`](https://platform.claude.com/docs/id/build-with-claude/resumption-responses#response-fields), atau dari [event stream](https://platform.claude.com/docs/id/build-with-claude/resumption-responses#stream-events) blok tersebut.

## Menampilkan stream yang dilanjutkan

Hanya pada tampilan Anda, lewati output yang sudah Anda tampilkan. Stream dari permintaan pelanjutan mengirim ulang blok yang belum lengkap dari awal dan menandai output tersebut dengan `replayed: true`. Bangun blok itu sendiri dari setiap delta, seperti yang ditunjukkan di [Event stream](https://platform.claude.com/docs/id/build-with-claude/resumption-responses#stream-events).

## Praktik terbaik

* **Tetapkan batas untuk giliran:** Satu giliran dapat dijeda berkali-kali, jadi berhentilah pada [batas Anda sendiri](https://platform.claude.com/docs/id/build-with-claude/resumption-pricing#controlling-spend).
* **Simpan apa yang dibutuhkan permintaan berikutnya:** Untuk melanjutkan nanti, simpan permintaan, blok yang sudah lengkap, ID `container` terbaru jika ada, dan token terakhir, yang [kedaluwarsa setelah 24 jam](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#token-lifetime-scope-and-size). Simpan juga teks yang belum lengkap, untuk berjaga-jaga jika Anda harus [melanjutkan tanpa token](https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting#the-response-has-no-token).
* **Jeda lebih cepat bila diperlukan:** Persingkat [server timeout](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#server-timeout) jika sebuah permintaan tidak dapat berjalan selama 60 menit.

## Pertimbangan

* **Biaya:** Setiap permintaan pelanjutan menghitung output sebelumnya sebagai input, seperti yang dijelaskan di [Harga Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption-pricing).
* **Penghentian tanpa token:** Beberapa permintaan, seperti yang menggunakan alat strict atau format output, [dijeda pada lebih sedikit titik](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#stops-with-no-token).
* **Fitur lain:** [Resumable Messages dengan fitur lain](https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases) berisi aturan untuk alat, thread pesan, dan Message Batches API. [Penolakan dan fallback dengan Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals) berisi aturan untuk penolakan dan untuk fallback sisi server.

## Selengkapnya tentang Resumable Messages

<CardGroup cols={2}>
  <Card title="Harga Resumable Messages" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/resumption-pricing">
    Lihat cara penagihan permintaan-permintaan dalam sebuah giliran.
  </Card>

  <Card title="Pemecahan masalah Resumable Messages" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting">
    Lanjutkan giliran yang tidak memiliki token, atau perbaiki permintaan yang gagal.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Permintaan dan batasan Resumable Messages" icon="settings" href="https://platform.claude.com/docs/id/build-with-claude/resumption-requests">
    Field yang dapat diubah, masa berlaku dan ukuran token, serta penghentian tanpa token.
  </Card>

  <Card title="Respons dan stream Resumable Messages" icon="code" href="https://platform.claude.com/docs/id/build-with-claude/resumption-responses">
    Field respons, alasan berhenti, dan event stream.
  </Card>

  <Card title="Resumable Messages dengan fitur lain" icon="link" href="https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases">
    Aturan untuk SDK, alat, thread pesan, dan Message Batches API.
  </Card>

  <Card title="Penolakan dan fallback dengan Resumable Messages" icon="shield" href="https://platform.claude.com/docs/id/build-with-claude/resumption-refusals">
    Cara model lain mengambil alih giliran yang ditolak.
  </Card>
</CardGroup>

## Topik terkait

<CardGroup cols={2}>
  <Card title="Streaming pesan" icon="lightning" href="https://platform.claude.com/docs/id/build-with-claude/streaming">
    Baca setiap tipe event dari sebuah stream.
  </Card>

  <Card title="Menangani alasan berhenti" icon="list" href="https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons">
    Tangani setiap alasan respons berhenti.
  </Card>
</CardGroup>

## Ketersediaan

Resumable Messages dalam versi beta di model tertentu.

### Dukungan API

Di Claude API, Claude Opus 4.8 serta Claude 5 dan model yang lebih baru mendukung Resumable Messages. Model yang lebih lama menerima permintaan tersebut, tetapi model tersebut [hanya dapat dijeda tepat setelah pemanggilan atau hasil alat server](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#stops-with-no-token). Platform cloud mungkin mendukung lebih sedikit model.

#### Claude API, [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/id/models/mythos-5/overview), [Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview), [Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview) |

#### [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |

1. Tidak tersedia di AWS GovCloud.

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |

1. Hanya melalui InvokeModel (bukan Converse). Tidak tersedia di AWS GovCloud.

#### [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |

#### [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |

### Header beta yang diperlukan

[Ikhtisar header beta](https://platform.claude.com/docs/id/api/beta-headers)

Header beta memungkinkan Anda mengakses fitur eksperimental dan kemampuan model baru sebelum menjadi bagian dari API standar.

* `resumption-2026-10-08`

### Penanganan data

Resumable Messages memenuhi syarat untuk [“zero data retention” (retensi data nol), atau ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention). [Persyaratan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) milik model itu sendiri tetap berlaku. Di bawah ZDR, jeda tidak menambah retensi, karena Anda yang memegang token. Token bersifat opaque, dan pemegangnya tidak dapat membaca output di dalamnya. Thread pesan dan Message Batches tidak memenuhi syarat untuk ZDR, baik dengan maupun tanpa Resumable Messages.
