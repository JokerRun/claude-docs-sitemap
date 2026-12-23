---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking/titles
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 5bfad1b06a484ae91ee1ca1bc1303fddd1b81e26fb1dfd2fc6b07a7cf9df3ec3
---

---
title: Judul pemikiran
url: https://platform.claude.com/docs/id/build-with-claude/thinking/titles
description: Streaming baris status singkat yang menyatakan apa yang sedang dikerjakan Claude saat berpikir.
featureMetadata:
  status: beta
  betaHeader: thinking-display-titles-2026-12-01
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
    Claude API: beta
    Amazon Bedrock: beta
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: Model Claude 4.6 dan yang lebih lama mungkin menolak header beta dengan error 400.
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

> **Judul pemikiran sedang dalam beta:** Kirim beta `thinking-display-titles-2026-12-01` dengan setiap permintaan.

**Dukungan API**: Penggunaan berbeda menurut produk.

* **Messages API**: Lakukan streaming permintaan, dan atur `thinking.display` ke `"titles"`.
* **Managed Agents**: Tidak tersedia. Agen tidak memiliki field `thinking`, sehingga tidak memiliki pengaturan tampilan.

“Thinking title” (judul pemikiran) adalah baris status singkat yang menyatakan apa yang sedang dikerjakan Claude. Judul di-streaming saat Claude berpikir, sehingga antarmuka Anda dapat menampilkan kemajuan selama penalaran yang panjang.

## Kapan menggunakan judul pemikiran

Gunakan judul pemikiran ketika Anda:

* Melakukan streaming respons, dan pengguna menunggu tanpa teks saat Claude berpikir
* Menginginkan baris status selama penalaran, bukan penalaran itu sendiri

[Tampilkan ringkasan pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#show-a-summary-of-the-thinking) ketika Anda ingin menampilkan penalaran. Gunakan [pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates) ketika Anda hanya menginginkan catatan di antara pemanggilan alat.

Judul pemikiran hanya tersedia di Messages API. Dengan Managed Agents, ikuti kemajuan agen dengan [event sesi](https://platform.claude.com/docs/id/managed-agents/events-and-streaming).

## Apa yang dilakukan judul pemikiran

Judul menggantikan ringkasan di setiap blok pemikiran, sehingga sebuah permintaan mendapatkan judul atau ringkasan, bukan keduanya. Judul berfungsi pada model Claude 4 dan yang lebih baru, dengan [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive) atau [“extended thinking” (pemikiran diperpanjang)](https://platform.claude.com/docs/id/build-with-claude/extended-thinking). Jika sebuah permintaan tidak dapat memperoleh judul, misalnya ketika tidak menggunakan streaming, API memperlakukan `"titles"` sebagai `"omitted"`.

## Tampilkan judul pemikiran

Lakukan streaming pada permintaan, atur `display` ke `"titles"`, dan kirim beta.

<CodeGroup>
  ```bash cURL
  # Token berasal dari ant auth login. Workload atau pemegang kunci mengirimkan kredensialnya sendiri.
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: thinking-display-titles-2026-12-01" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "stream": true,
      "thinking": {
        "type": "adaptive",
        "display": "titles"
      },
      "messages": [
        {
          "role": "user",
          "content": "In five steps, plan a no-downtime move of a 2 TB orders table."
        }
      ]
    }'
  ```

  ```bash CLI
  ant beta:messages create \
    --beta thinking-display-titles-2026-12-01 \
    --model claude-opus-5-6 \
    --max-tokens 16000 \
    --thinking '{type: adaptive, display: titles}' \
    --message '{role: user, content: "In five steps, plan a no-downtime move of a 2 TB orders table."}' \
    --stream
  ```

  ```python Python
  client = anthropic.Anthropic()

  with client.beta.messages.stream(
      model="claude-opus-5-6",
      max_tokens=16000,
      betas=["thinking-display-titles-2026-12-01"],
      thinking={"type": "adaptive", "display": "titles"},
      messages=[
          {
              "role": "user",
              "content": "In five steps, plan a no-downtime move of a 2 TB orders table.",
          }
      ],
  ) as stream:
      for event in stream:
          match event.type:
              case "thinking":
                  print(event.thinking, end="", flush=True)
              case "text":
                  print(event.text, end="", flush=True)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const stream = client.beta.messages.stream({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    betas: ["thinking-display-titles-2026-12-01"],
    thinking: { type: "adaptive", display: "titles" },
    messages: [
      { role: "user", content: "In five steps, plan a no-downtime move of a 2 TB orders table." }
    ]
  });

  stream.on("thinking", (title) => process.stdout.write(title));
  stream.on("text", (text) => process.stdout.write(text));
  await stream.done();
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Messages;
  using Model = Anthropic.Models.Messages.Model;

  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Betas = ["thinking-display-titles-2026-12-01"],
      Thinking = new BetaThinkingConfigAdaptive { Display = Display.Titles },
      Messages = [new BetaUserMessageParam { Content = "In five steps, plan a no-downtime move of a 2 TB orders table." }]
  };

  await foreach (var rawEvent in client.Beta.Messages.CreateStreaming(parameters))
  {
      if (rawEvent.TryPickContentBlockDelta(out var delta))
      {
          if (delta.Delta.TryPickThinking(out var thinkingDelta))
          {
              Console.Write(thinkingDelta.Thinking);
          }
          else if (delta.Delta.TryPickText(out var textDelta))
          {
              Console.Write(textDelta.Text);
          }
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  stream := client.Beta.Messages.NewStreaming(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Betas:     []anthropic.AnthropicBeta{"thinking-display-titles-2026-12-01"},
  	Thinking: anthropic.BetaThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.BetaThinkingConfigAdaptiveParam{
  			Display: anthropic.BetaThinkingConfigAdaptiveDisplayTitles,
  		},
  	},
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("In five steps, plan a no-downtime move of a 2 TB orders table.")),
  	},
  })

  for stream.Next() {
  	if event, ok := stream.Current().AsAny().(anthropic.BetaRawContentBlockDeltaEvent); ok {
  		switch delta := event.Delta.AsAny().(type) {
  		case anthropic.BetaThinkingDelta:
  			fmt.Print(delta.Thinking)
  		case anthropic.BetaTextDelta:
  			fmt.Print(delta.Text)
  		}
  	}
  }
  if err := stream.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.messages.BetaThinkingConfigAdaptive;
  import com.anthropic.models.beta.messages.MessageCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(16000L)
          .addBeta("thinking-display-titles-2026-12-01")
          .thinking(BetaThinkingConfigAdaptive.builder()
              .display(BetaThinkingConfigAdaptive.Display.TITLES)
              .build())
          .addUserMessage("In five steps, plan a no-downtime move of a 2 TB orders table.")
          .build();

      try (var streamResponse = client.beta().messages().createStreaming(params)) {
          streamResponse.stream()
              .flatMap(event -> event.contentBlockDelta().stream())
              .forEach(event -> {
                  event.delta().thinking().ifPresent(delta -> IO.print(delta.thinking()));
                  event.delta().text().ifPresent(delta -> IO.print(delta.text()));
              });
      }
  }
  ```

  ```php PHP
  use Anthropic\Beta\Messages\BetaRawContentBlockDeltaEvent;
  use Anthropic\Beta\Messages\BetaTextDelta;
  use Anthropic\Beta\Messages\BetaThinkingDelta;
  use Anthropic\Messages\Model;

  $client = new Client();

  $stream = $client->beta->messages->createStream(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      betas: ['thinking-display-titles-2026-12-01'],
      thinking: ['type' => 'adaptive', 'display' => 'titles'],
      messages: [
          ['role' => 'user', 'content' => 'In five steps, plan a no-downtime move of a 2 TB orders table.']
      ],
  );

  foreach ($stream as $event) {
      if ($event instanceof BetaRawContentBlockDeltaEvent) {
          echo match (true) {
              $event->delta instanceof BetaThinkingDelta => $event->delta->thinking,
              $event->delta instanceof BetaTextDelta => $event->delta->text,
              default => '',
          };
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  stream = client.beta.messages.stream(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16000,
    betas: ["thinking-display-titles-2026-12-01"],
    thinking: { type: "adaptive", display: "titles" },
    messages: [
      { role: "user", content: "In five steps, plan a no-downtime move of a 2 TB orders table." }
    ]
  )

  stream.each do |event|
    case event
    when Anthropic::Streaming::ThinkingEvent
      print event.thinking
    when Anthropic::Streaming::TextEvent
      print event.text
    end
  end
  ```

  ```rust Rust
  use std::io::{Write, stdout};

  use anthropic::{
      Client,
      types::{
          beta::{
              AnthropicBeta,
              messages::{
                  BetaContentBlockDelta, BetaMessageParam, BetaMessageStreamEvent,
                  BetaThinkingConfigAdaptive, BetaThinkingDisplayMode, MessageCreateParams,
              },
          },
          messages::Model,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let question =
          BetaMessageParam::user("In five steps, plan a no-downtime move of a 2 TB orders table.");
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(16_000)
          .messages([question])
          .add_beta(AnthropicBeta::ThinkingDisplayTitles2026_12_01)
          .thinking(BetaThinkingConfigAdaptive::new().display(BetaThinkingDisplayMode::Titles))
          .build();

      let mut stream = client.beta().messages().create_stream(params).await?;
      while let Some(event) = stream.try_next().await? {
          if let BetaMessageStreamEvent::ContentBlockDelta(event) = event {
              match event.delta {
                  BetaContentBlockDelta::Thinking(delta) => print!("{}", delta.thinking),
                  BetaContentBlockDelta::Text(delta) => print!("{}", delta.text),
                  _ => {}
              }
              stdout().flush()?;
          }
      }
      Ok(())
  }
  ```
</CodeGroup>

Setiap judul tiba sebagai event `thinking_delta` tersendiri dan diakhiri dengan baris baru. Tampilkan judul terbaru, dan lewati event yang string `thinking`-nya kosong.

```sse Output wrap
event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"Outlining the provisioning and replication setup step.\n"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"Outlining the bulk copy and change capture step.\n"}}
```

## Praktik terbaik

* **Tampilkan indikator Anda sendiri hingga judul tiba:** Sebuah blok dapat memiliki beberapa judul atau tidak sama sekali.
* **Jangan anggap jeda sebagai macet:** Judul dapat berhenti sebelum penalaran berakhir. Untuk terus menampilkan kemajuan, tambahkan [perkiraan jumlah token](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#showing-progress) ke stream yang sama.
* **Jangan parsing judul:** Kata-kata, jumlah, dan bahasanya dapat berubah.
* **Kirim kembali blok tanpa perubahan:** Blok tersebut berfungsi seperti blok `thinking` lainnya, sesuai aturan di [Kirim kembali blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#send-thinking-blocks-back).

## Pertimbangan

* **Biaya:** Anda membayar token pemikiran secara penuh. [Harga pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/pricing) menunjukkan cara mengukurnya.
* **Beta tidak ada:** Tanpa header beta, `"titles"` mengembalikan error 400. Untuk mengirim header di platform cloud, lihat [Fitur beta di platform lain](https://platform.claude.com/docs/id/api/beta-headers#beta-features-on-other-platforms).
* **Amazon Bedrock:** Pada endpoint `bedrock-runtime`, model Claude 4.6 dan yang lebih lama mungkin menolak header dengan error 400. Jika demikian, hilangkan header tersebut dan gunakan nilai display lain.
* **HIPAA:** Judul tidak memenuhi syarat untuk [kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness). Jika organisasi Anda mengaktifkan HIPAA, setiap permintaan yang mengirim header beta judul akan mengembalikan error 400. Hilangkan header tersebut, dan gunakan nilai display selain `"titles"`.

## Referensi

<CardGroup cols={2}>
  <Card title="Konfigurasi pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration">
    Field `thinking`, apa yang dilakukan setiap model dengan setiap nilai, default display, dan batasan yang berlaku saat pemikiran digunakan.
  </Card>

  <Card title="Blok pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks">
    Blok pemikiran dan blok pemikiran yang disamarkan dalam respons, ringkasan dan signaturenya, cara blok di-streaming, dan cara mengirimkannya kembali.
  </Card>
</CardGroup>

## Ketersediaan

Judul pemikiran dalam versi beta di model tertentu dan layak untuk retensi data nol.

### Dukungan API

* **[Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages)**: Lakukan streaming permintaan, dan atur `thinking.display` ke `"titles"`.
* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Tidak tersedia. Agen tidak memiliki field `thinking`, sehingga tidak memiliki pengaturan tampilan.

#### Claude API, [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock), [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | [Semua model](https://platform.claude.com/docs/id/models/overview) |

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview), [Claude Opus 4.7](https://platform.claude.com/docs/id/models/opus-4-7/overview), [Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview) |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta<sup>1</sup> | [Claude Opus 4.6](https://platform.claude.com/docs/id/models/opus-4-6/overview), [Claude Opus 4.5](https://platform.claude.com/docs/id/models/opus-4-5/overview), [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/sonnet-4-6/overview), [Claude Haiku 4.5](https://platform.claude.com/docs/id/models/haiku-4-5/overview) |

1. Model Claude 4.6 dan yang lebih lama mungkin menolak header beta dengan error 400.

### Header beta yang diperlukan

[Ikhtisar header beta](https://platform.claude.com/docs/id/api/beta-headers)

Header beta memungkinkan Anda mengakses fitur eksperimental dan kemampuan model baru sebelum menjadi bagian dari API standar.

* `thinking-display-titles-2026-12-01`

### Penanganan data

[Ikhtisar penanganan data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility)

| Item | Retensi data nol | HIPAA |
| ----- | ----- | ----- |
| Status | Layak (pembatasan berlaku untuk [Model yang dicakup](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)) | Tidak layak |
| Detail | — | Permintaan dari organisasi yang mengaktifkan HIPAA yang mengirim header beta akan menghasilkan error 400. |

Endpoint yang berlaku:

* `/v1/messages` dengan `display: "titles"`
