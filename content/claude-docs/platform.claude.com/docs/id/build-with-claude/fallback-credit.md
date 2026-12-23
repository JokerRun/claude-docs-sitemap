---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/fallback-credit
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: f2e8fd44d2fff23b96f896e1658badeaccb24bbba2147b3513ae56bf5744af59
---

---
title: Kredit fallback
url: https://platform.claude.com/docs/id/build-with-claude/fallback-credit
description: Coba ulang permintaan yang ditolak pada model lain tanpa membayar dua kali untuk meng-cache percakapan.
featureMetadata:
  status: beta
  betaHeader: fallback-credit-2026-07-01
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
    Amazon Bedrock:
      availability: beta
      note: Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, token terikat pada identitas pemanggil Anda (tidak ada workspace).
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, token terikat pada identitas pemanggil Anda (tidak ada workspace).
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed):
      availability: beta
      note: Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, token terikat pada identitas pemanggil Anda (tidak ada workspace).
    Microsoft Foundry: beta
---

> **Kredit fallback masih dalam versi beta:** Kirim beta `fallback-credit-2026-07-01` pada permintaan pertama dan pada percobaan ulang.

Biarkan Claude Code menambahkan ini ke proyek Anda

```text
/claude-api tukarkan kredit fallback dalam percobaan ulang penolakan di proyek ini, seperti yang dijelaskan https://platform.claude.com/docs/id/build-with-claude/fallback-credit
```

“Fallback credit” (kredit fallback) menurunkan biaya percobaan ulang permintaan yang ditolak pada model lain. Penolakan mengembalikan sebuah token, dan percobaan ulang yang mengirimkan token tersebut ditagih seolah-olah percakapan telah berada di model tersebut sejak awal. Token ini juga dapat memungkinkan model kedua menyelesaikan jawaban parsial.

## Kapan menggunakan kredit fallback

Gunakan kredit fallback ketika Anda:

* Menulis percobaan ulang Anda sendiri setelah penolakan
* Meng-cache percakapan panjang atau prompt sistem
* Ingin model kedua melanjutkan jawaban alih-alih memulai dari awal

Gunakan [fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback) atau [fallback sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback) ketika Anda tidak memerlukan logika kustom. Keduanya menerapkan kredit untuk Anda. [Lanjutkan pada model lain](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals#retry-on-another-model) ketika permintaan Anda menggunakan Resumable Messages. Tokennya memberikan kredit yang sama.

Kredit fallback hanya tersedia di Messages API. Dengan Managed Agents, tangani giliran yang ditolak seperti yang dijelaskan dalam [Penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#managed-agents).

## Apa yang dilakukan kredit fallback

Setiap model memiliki cache sendiri untuk prompt. Percobaan ulang pada model lain menulis percakapan ke cache model tersebut, dan penulisan lebih mahal daripada pembacaan. Dengan token, bagian yang dibaca model pertama dari cache-nya ditagih dengan harga pembacaan.

Misalkan 100.000 token telah di-cache, dan harga input model fallback adalah $5 USD per juta token. Meng-cache token tersebut lagi berbiaya $0,625 USD tanpa token kredit dan $0,05 USD dengannya. Penolakan dan token lain dari percobaan ulang ditagih seperti biasa.

Lihat [Ketersediaan](https://platform.claude.com/docs/id/build-with-claude/fallback-credit#feature-availability) untuk model yang didukung.

## Penggunaan dasar

Kirim beta pada kedua permintaan. Pada penolakan, kirim permintaan yang sama ke [model fallback yang diizinkan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models) dalam 5 menit, dengan token dari `stop_details`. Token bernilai `null` ketika tidak ada yang perlu dikreditkan, dan percobaan ulang kemudian dikirim tanpanya.

<CodeGroup exclude="shell">
  <CodeGroupItem language="cURL">
    Contoh ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Contoh ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  client = anthropic.Anthropic()
  messages: list[BetaMessageParam] = [
      {"role": "user", "content": "How do I prevent buffer overflows in C?"}
  ]


  def send(
      model: str, messages: list[BetaMessageParam], token: str | None = None
  ) -> BetaMessage:
      return client.beta.messages.create(
          model=model,
          max_tokens=1024,
          cache_control={"type": "ephemeral"},
          messages=messages,
          fallback_credit_token=token or anthropic.omit,
          betas=["fallback-credit-2026-07-01"],
      )


  response = send("claude-opus-5-5", messages)
  details = response.stop_details
  if details and details.type == "refusal":
      token = details.fallback_credit_token
      response = send("claude-opus-4-8", messages, token)
  print(response.model)
  ```

  ```typescript TypeScript
  const client = new Anthropic();
  const request: Anthropic.Beta.MessageCreateParamsNonStreaming = {
    model: "claude-opus-5-5",
    max_tokens: 1024,
    cache_control: { type: "ephemeral" },
    messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }],
    betas: ["fallback-credit-2026-07-01"]
  };

  let response = await client.beta.messages.create(request);
  const details = response.stop_details;
  if (details?.type === "refusal") {
    response = await client.beta.messages.create({
      ...request,
      model: "claude-opus-4-8",
      fallback_credit_token: details.fallback_credit_token ?? undefined
    });
  }
  console.log(response.model);
  ```

  ```csharp C#
  AnthropicClient client = new();
  MessageCreateParams request = new()
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 1024,
      CacheControl = new BetaCacheControlEphemeral(),
      Messages =
      [
          new BetaUserMessageParam
          {
              Content = "How do I prevent buffer overflows in C?",
          },
      ],
      Betas = [AnthropicBeta.FallbackCredit2026_07_01],
  };

  var response = await client.Beta.Messages.Create(request);
  if (response.StopDetails is { } stop && stop.TryPickRefusal(out var details))
  {
      var retry = request with { Model = Model.ClaudeOpus4_8 };
      if (details.FallbackCreditToken is string token)
          retry = retry with { FallbackCreditToken = token };
      response = await client.Beta.Messages.Create(retry);
  }
  Console.WriteLine(response.Model.Raw());
  ```

  ```go Go
  ctx := context.Background()
  client := anthropic.NewClient()
  request := anthropic.BetaMessageNewParams{
  	Model:        anthropic.ModelClaudeOpus5_5,
  	MaxTokens:    1024,
  	CacheControl: anthropic.NewBetaCacheControlEphemeralParam(),
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(
  			anthropic.NewBetaTextBlock(
  				"How do I prevent buffer overflows in C?",
  			),
  		),
  	},
  	Betas: []anthropic.AnthropicBeta{
  		anthropic.AnthropicBetaFallbackCredit2026_07_01,
  	},
  }

  response, err := client.Beta.Messages.New(ctx, request)
  if err != nil {
  	log.Fatal(err)
  }
  if response.StopReason == anthropic.BetaStopReasonRefusal {
  	details := response.StopDetails
  	retry := request
  	retry.Model = anthropic.ModelClaudeOpus4_8
  	if token := details.FallbackCreditToken; token != "" {
  		retry.FallbackCreditToken.OfString = anthropic.String(token)
  	}
  	if response, err = client.Beta.Messages.New(ctx, retry); err != nil {
  		log.Fatal(err)
  	}
  }
  fmt.Println(response.Model)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();
  MessageCreateParams request = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_5)
      .maxTokens(1024)
      .cacheControl(BetaCacheControlEphemeral.builder().build())
      .addUserMessage("How do I prevent buffer overflows in C?")
      .addBeta(AnthropicBeta.FALLBACK_CREDIT_2026_07_01)
      .build();

  BetaMessage response = client.beta().messages().create(request);
  if (response.stopDetails().flatMap(BetaStopDetails::refusal).orElse(null)
          instanceof BetaRefusalStopDetails details) {
      MessageCreateParams.Builder retry = request.toBuilder()
          .model(Model.CLAUDE_OPUS_4_8);
      details.fallbackCreditToken().ifPresent(retry::fallbackCreditToken);
      response = client.beta().messages().create(retry.build());
  }
  IO.println(response.model().asString());
  ```

  ```php PHP
  $client = new Client();
  $request = [
      'model' => Model::CLAUDE_OPUS_5_5,
      'maxTokens' => 1024,
      'cacheControl' => ['type' => 'ephemeral'],
      'messages' => [
          [
              'role' => 'user',
              'content' => 'How do I prevent buffer overflows in C?',
          ],
      ],
      'betas' => [AnthropicBeta::FALLBACK_CREDIT_2026_07_01],
  ];

  $response = $client->beta->messages->create(...$request);
  $details = $response->stopDetails;
  if ($details instanceof \Anthropic\Beta\Messages\BetaRefusalStopDetails) {
      $retry = [
          ...$request,
          'model' => Model::CLAUDE_OPUS_4_8,
          'fallbackCreditToken' => $details->fallbackCreditToken,
      ];
      $response = $client->beta->messages->create(...$retry);
  }
  echo $response->model, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new
  request = {
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 1024,
    cache_control: {type: :ephemeral},
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ],
    betas: [Anthropic::AnthropicBeta::FALLBACK_CREDIT_2026_07_01]
  }

  response = client.beta.messages.create(**request)
  details = response.stop_details
  if details.is_a?(Anthropic::Beta::BetaRefusalStopDetails)
    retry_request = request.merge(
      model: Anthropic::Model::CLAUDE_OPUS_4_8,
      fallback_credit_token: details.fallback_credit_token
    ).compact
    response = client.beta.messages.create(**retry_request)
  end
  puts response.model
  ```

  ```rust Rust
  let client = Client::from_env()?;
  let messages = client.beta().messages();
  let question = BetaMessageParam::user("How do I prevent buffer overflows in C?");
  let request = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_5)
      .max_tokens(1024)
      .messages([question])
      .cache_control(BetaCacheControlEphemeral::new())
      .add_beta(AnthropicBeta::FallbackCredit2026_07_01)
      .build();

  let mut response = messages.create(&request).await?;
  if let Some(BetaStopDetails::Refusal(details)) = &response.stop_details {
      let mut retry = request.model(Model::ClaudeOpus4_8);
      if let Some(token) = &details.fallback_credit_token {
          retry = retry.fallback_credit_token(token);
      }
      response = messages.create(retry).await?;
  }
  println!("{}", response.model);
  ```
</CodeGroup>

## Melanjutkan respons parsial

Ketika `fallback_has_prefill_claim` bernilai `true`, tambahkan `content` yang ditolak sebagai satu pesan asisten di akhir. Model fallback melanjutkan dari sana, dan alat server yang sudah berjalan tidak dijalankan lagi. Hilangkan panggilan alat yang tidak memiliki hasil, lalu hapus spasi di akhir.

<CodeGroup exclude="shell">
  ```python Python
  client = anthropic.Anthropic()
  messages: list[BetaMessageParam] = [
      {"role": "user", "content": "How do I prevent buffer overflows in C?"}
  ]


  def send(
      model: str, messages: list[BetaMessageParam], token: str | None = None
  ) -> BetaMessage:
      return client.beta.messages.create(
          model=model,
          max_tokens=1024,
          cache_control={"type": "ephemeral"},
          messages=messages,
          fallback_credit_token=token or anthropic.omit,
          betas=["fallback-credit-2026-07-01"],
      )


  def continuation(content: list[BetaContentBlock]) -> BetaMessageParam:
      blocks = [block for block in content if block.type != "tool_use"]
      if blocks and blocks[-1].type == "text":
          blocks[-1] = blocks[-1].model_copy(update={"text": blocks[-1].text.rstrip()})
      return {"role": "assistant", "content": blocks}


  response = send("claude-opus-5-5", messages)
  details = response.stop_details
  if details and details.type == "refusal":
      token = details.fallback_credit_token
      if details.fallback_has_prefill_claim:
          messages = [*messages, continuation(response.content)]
      response = send("claude-opus-4-8", messages, token)
  print(response.model)
  ```

  ```typescript TypeScript
  const client = new Anthropic();
  const request: Anthropic.Beta.MessageCreateParamsNonStreaming = {
    model: "claude-opus-5-5",
    max_tokens: 1024,
    cache_control: { type: "ephemeral" },
    messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }],
    betas: ["fallback-credit-2026-07-01"]
  };

  function continuation(
    content: Anthropic.Beta.BetaContentBlock[]
  ): Anthropic.Beta.BetaMessageParam {
    const blocks = content.filter((block) => block.type !== "tool_use");
    const last = blocks.at(-1);
    if (last?.type === "text") {
      blocks[blocks.length - 1] = { ...last, text: last.text.trimEnd() };
    }
    return { role: "assistant", content: blocks };
  }

  let response = await client.beta.messages.create(request);
  const details = response.stop_details;
  if (details?.type === "refusal") {
    response = await client.beta.messages.create({
      ...request,
      model: "claude-opus-4-8",
      fallback_credit_token: details.fallback_credit_token ?? undefined,
      messages: details.fallback_has_prefill_claim
        ? [...request.messages, continuation(response.content)]
        : request.messages
    });
  }
  console.log(response.model);
  ```

  ```csharp C#
  AnthropicClient client = new();
  MessageCreateParams request = new()
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 1024,
      CacheControl = new BetaCacheControlEphemeral(),
      Messages =
      [
          new BetaUserMessageParam
          {
              Content = "How do I prevent buffer overflows in C?",
          },
      ],
      Betas = [AnthropicBeta.FallbackCredit2026_07_01],
  };

  static BetaMessageParam Continuation(BetaMessage refused)
  {
      var blocks = JsonArray.Create(refused.RawData["content"])!;
      blocks.RemoveAll(block => (string?)block?["type"] == "tool_use");
      if (blocks is [.., JsonObject last] && (string?)last["type"] == "text")
          last["text"] = ((string)last["text"]!).TrimEnd();
      return new BetaAssistantMessageParam
      {
          Content = new BetaMessageContentParam(
              JsonSerializer.SerializeToElement(blocks)),
      };
  }

  var response = await client.Beta.Messages.Create(request);
  if (response.StopDetails is { } stop && stop.TryPickRefusal(out var details))
  {
      var retry = request with { Model = Model.ClaudeOpus4_8 };
      if (details.FallbackCreditToken is string token)
          retry = retry with { FallbackCreditToken = token };
      if (details.FallbackHasPrefillClaim is true)
          retry = retry with
          {
              Messages = [.. request.Messages, Continuation(response)],
          };
      response = await client.Beta.Messages.Create(retry);
  }
  Console.WriteLine(response.Model.Raw());
  ```

  ```go Go
  func continuation(refused *anthropic.BetaMessage) anthropic.BetaMessageParam {
  	turn := refused.ToParam()
  	blocks := slices.DeleteFunc(turn.OfAssistant.Content,
  		func(block anthropic.BetaContentBlockParamUnion) bool {
  			return block.OfToolUse != nil
  		})
  	if len(blocks) > 0 {
  		if text := blocks[len(blocks)-1].OfText; text != nil {
  			text.Text = strings.TrimRightFunc(text.Text, unicode.IsSpace)
  		}
  	}
  	turn.OfAssistant.Content = blocks
  	return turn
  }

  func main() {
  	ctx := context.Background()
  	client := anthropic.NewClient()
  	request := anthropic.BetaMessageNewParams{
  		Model:        anthropic.ModelClaudeOpus5_5,
  		MaxTokens:    1024,
  		CacheControl: anthropic.NewBetaCacheControlEphemeralParam(),
  		Messages: []anthropic.BetaMessageParam{
  			anthropic.NewBetaUserMessage(
  				anthropic.NewBetaTextBlock(
  					"How do I prevent buffer overflows in C?",
  				),
  			),
  		},
  		Betas: []anthropic.AnthropicBeta{
  			anthropic.AnthropicBetaFallbackCredit2026_07_01,
  		},
  	}

  	response, err := client.Beta.Messages.New(ctx, request)
  	if err != nil {
  		log.Fatal(err)
  	}
  	if response.StopReason == anthropic.BetaStopReasonRefusal {
  		details := response.StopDetails
  		retry := request
  		retry.Model = anthropic.ModelClaudeOpus4_8
  		if token := details.FallbackCreditToken; token != "" {
  			retry.FallbackCreditToken.OfString = anthropic.String(token)
  		}
  		if details.FallbackHasPrefillClaim {
  			retry.Messages = append(
  				slices.Clone(request.Messages),
  				continuation(response),
  			)
  		}
  		if response, err = client.Beta.Messages.New(ctx, retry); err != nil {
  			log.Fatal(err)
  		}
  	}
  	fmt.Println(response.Model)
  }
  ```

  ```java Java
  List<BetaContentBlockParam> continuation(BetaMessage refused) {
      List<BetaContentBlockParam> blocks = new ArrayList<>(
          refused.content().stream()
              .filter(block -> !block.isToolUse())
              .map(BetaContentBlock::toParam)
              .toList());
      if (!blocks.isEmpty() && blocks.getLast().isText()) {
          var last = blocks.removeLast().asText();
          blocks.add(BetaContentBlockParam.ofText(
              last.toBuilder().text(last.text().stripTrailing()).build()));
      }
      return blocks;
  }

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();
      MessageCreateParams request = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(1024)
          .cacheControl(BetaCacheControlEphemeral.builder().build())
          .addUserMessage("How do I prevent buffer overflows in C?")
          .addBeta(AnthropicBeta.FALLBACK_CREDIT_2026_07_01)
          .build();

      BetaMessage response = client.beta().messages().create(request);
      if (response.stopDetails().flatMap(BetaStopDetails::refusal).orElse(null)
              instanceof BetaRefusalStopDetails details) {
          MessageCreateParams.Builder retry = request.toBuilder()
              .model(Model.CLAUDE_OPUS_4_8);
          details.fallbackCreditToken().ifPresent(retry::fallbackCreditToken);
          if (details.fallbackHasPrefillClaim().orElse(false)) {
              retry.addAssistantMessageOfContentBlockParams(
                  continuation(response));
          }
          response = client.beta().messages().create(retry.build());
      }
      IO.println(response.model().asString());
  }
  ```

  ```php PHP
  $client = new Client();
  $request = [
      'model' => Model::CLAUDE_OPUS_5_5,
      'maxTokens' => 1024,
      'cacheControl' => ['type' => 'ephemeral'],
      'messages' => [
          [
              'role' => 'user',
              'content' => 'How do I prevent buffer overflows in C?',
          ],
      ],
      'betas' => [AnthropicBeta::FALLBACK_CREDIT_2026_07_01],
  ];
  $continuation = function (BetaMessage $refused): BetaAssistantMessageParam {
      $blocks = array_values(array_filter(
          $refused->content,
          fn ($block) => !$block instanceof \Anthropic\Beta\Messages\BetaToolUseBlock,
      ));
      $last = end($blocks);
      if ($last instanceof \Anthropic\Beta\Messages\BetaTextBlock) {
          $blocks[count($blocks) - 1] = $last->withText(rtrim($last->text));
      }

      return BetaAssistantMessageParam::fromArray(['content' => $blocks]);
  };

  $response = $client->beta->messages->create(...$request);
  $details = $response->stopDetails;
  if ($details instanceof \Anthropic\Beta\Messages\BetaRefusalStopDetails) {
      $retry = [
          ...$request,
          'model' => Model::CLAUDE_OPUS_4_8,
          'fallbackCreditToken' => $details->fallbackCreditToken,
      ];
      if ($details->fallbackHasPrefillClaim) {
          $retry['messages'][] = $continuation($response);
      }
      $response = $client->beta->messages->create(...$retry);
  }
  echo $response->model, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new
  request = {
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 1024,
    cache_control: {type: :ephemeral},
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ],
    betas: [Anthropic::AnthropicBeta::FALLBACK_CREDIT_2026_07_01]
  }

  def continuation(content)
    blocks = content.map(&:to_h).reject { |block| block[:type] == :tool_use }
    last = blocks.last
    if last && last[:type] == :text
      blocks[-1] = last.merge(text: last[:text].rstrip)
    end
    {role: "assistant", content: blocks}
  end

  response = client.beta.messages.create(**request)
  details = response.stop_details
  if details.is_a?(Anthropic::Beta::BetaRefusalStopDetails)
    retry_request = request.merge(
      model: Anthropic::Model::CLAUDE_OPUS_4_8,
      fallback_credit_token: details.fallback_credit_token
    ).compact
    if details.fallback_has_prefill_claim
      retry_request[:messages] += [continuation(response.content)]
    end
    response = client.beta.messages.create(**retry_request)
  end
  puts response.model
  ```

  ```rust Rust
  fn continuation(refused: &BetaMessage) -> BetaMessage {
      let mut turn = refused.clone();
      turn.content
          .retain(|block| !matches!(block, BetaContentBlock::ToolUse(_)));
      if let Some(BetaContentBlock::Text(block)) = turn.content.last_mut() {
          block.text.truncate(block.text.trim_end().len());
      }
      turn
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;
      let messages = client.beta().messages();
      let question = BetaMessageParam::user("How do I prevent buffer overflows in C?");
      let request = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_5)
          .max_tokens(1024)
          .messages([question])
          .cache_control(BetaCacheControlEphemeral::new())
          .add_beta(AnthropicBeta::FallbackCredit2026_07_01)
          .build();

      let mut response = messages.create(&request).await?;
      if let Some(BetaStopDetails::Refusal(details)) = &response.stop_details {
          let mut retry = request.model(Model::ClaudeOpus4_8);
          if let Some(token) = &details.fallback_credit_token {
              retry = retry.fallback_credit_token(token);
          }
          if details.fallback_has_prefill_claim == Some(true) {
              retry = retry.add_message(continuation(&response));
          }
          response = messages.create(retry).await?;
      }
      println!("{}", response.model);
      Ok(())
  }
  ```
</CodeGroup>

## Memeriksa bahwa kredit telah diterapkan

Baca `usage.fallback_credit` pada percobaan ulang. Ketika nilainya `redeemed`, token yang dikreditkan telah berpindah dari `cache_creation_input_tokens` ke `cache_read_input_tokens`.

```json Response
{
  "usage": {
    "input_tokens": 32,
    "cache_creation_input_tokens": 0,
    "cache_read_input_tokens": 100000,
    "output_tokens": 264,
    "fallback_credit": { "status": { "type": "redeemed" } }
  }
}
```

## Melayani percobaan ulang ketika token gagal

Token yang gagal mengembalikan error 400 secara default. Untuk mendapatkan jawaban dengan harga normal sebagai gantinya, kirim `{"token": token, "mode": "best_effort"}` sebagai pengganti string. [Mode penukaran](https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption#redemption-modes) membandingkan keduanya. Untuk menangani error di kode Anda sendiri, ikuti [Memulihkan dari percobaan ulang kredit fallback yang ditolak](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/recovering-from-a-rejected-fallback-credit-retry).

## Pertimbangan

* **Permintaan yang cocok:** Percobaan ulang harus mengulang prompt, alat, dan blok pemikiran secara persis. [Field yang harus cocok](https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption#fields-that-must-match) mencantumkan apa saja yang boleh berubah.
* **Alat server:** Setelah alat server berjalan, token hanya berfungsi ketika Anda melanjutkan respons. Percobaan ulang tanpanya akan menjalankan dan menagih alat-alat tersebut lagi.
* **Biaya:** Kredit hanya mencakup apa yang dibaca dari cache. [Harga kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit/pricing) berisi detailnya.
* **Konflik:** Percobaan ulang tidak dapat mengatur `fallbacks`, dan [pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing) tidak mengembalikan maupun menukarkan token.
* **Resumable Messages:** Permintaan yang mengaktifkan `resumption` tidak dapat mengirim `fallback_credit_token`, dan penolakannya mengembalikan `null` di `fallback_credit_token` dan `fallback_has_prefill_claim`.

## Selengkapnya tentang kredit fallback

<CardGroup cols={2}>
  <Card title="Harga kredit fallback" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/fallback-credit/pricing">
    Apa yang dikurangi kredit dari tagihan percobaan ulang, dan di mana respons menampilkannya.
  </Card>

  <Card title="Pemecahan masalah kredit fallback" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/fallback-credit/troubleshooting">
    Perbaikan untuk token yang hilang, kredit yang tidak diterapkan, dan setiap error yang dapat dikembalikan percobaan ulang.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Penukaran kredit fallback" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption">
    Kapan penolakan memiliki token kredit, apa yang harus dicocokkan percobaan ulang, dan bagaimana setiap mode dan platform menanganinya.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Memulihkan dari percobaan ulang kredit fallback yang ditolak" icon="scales" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/recovering-from-a-rejected-fallback-credit-retry">
    Turun melalui percobaan ulang yang lebih sederhana ketika API menolak token kredit, tanpa menjalankan alat server dua kali.
  </Card>
</CardGroup>

## Topik terkait

<CardGroup cols={2}>
  <Card title="Caching prompt" icon="bolt" href="https://platform.claude.com/docs/id/build-with-claude/prompt-caching">
    Gunakan kembali bagian awal prompt di seluruh permintaan, sehingga konten yang berulang lebih murah dan respons dimulai lebih cepat.
  </Card>
</CardGroup>

## Ketersediaan

Kredit fallback dalam versi beta di model tertentu.

### Dukungan API

* **[Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages)**: Hanya diperlukan jika Anda menulis percobaan ulang sendiri: kirim header beta `fallback-credit-2026-07-01` dan sertakan `fallback_credit_token` dari penolakan pada percobaan ulang.
* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Tidak tersedia.

#### Claude API, [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), [Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview) |

#### [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5 |

1. Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, token terikat pada identitas pemanggil Anda (tidak ada workspace).

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Fable 5.2, Claude Opus 5.6, Claude Sonnet 5.6 |

1. Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, token terikat pada identitas pemanggil Anda (tidak ada workspace).

#### [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5 |

#### [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5 |

1. Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, token terikat pada identitas pemanggil Anda (tidak ada workspace).

#### [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5 |

### Header beta yang diperlukan

[Ikhtisar header beta](https://platform.claude.com/docs/id/api/beta-headers)

Header beta memungkinkan Anda mengakses fitur eksperimental dan kemampuan model baru sebelum menjadi bagian dari API standar.

| Header | Platform cloud |
| ----- | ----- |
| `fallback-credit-2026-07-01` atau `server-side-fallback-2026-07-01` atau `fallback-credit-2026-06-01` atau `server-side-fallback-2026-06-01` | Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry) |
| `fallback-credit-2026-07-01` atau `fallback-credit-2026-06-01` | Amazon Bedrock, Amazon Bedrock (bedrock-runtime), Claude Models on Google Cloud (Google managed) |
