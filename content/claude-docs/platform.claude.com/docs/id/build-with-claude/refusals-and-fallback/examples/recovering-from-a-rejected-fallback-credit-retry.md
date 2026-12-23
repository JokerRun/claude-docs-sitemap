---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/recovering-from-a-rejected-fallback-credit-retry
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 6284ef5a9eda4fd7b4f90ba0dda47ee90d901958e88e119b0df0ec22b52bf18e
---

---
title: Memulihkan dari percobaan ulang kredit fallback yang ditolak
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/recovering-from-a-rejected-fallback-credit-retry
description: Turun bertahap melalui percobaan ulang yang lebih sederhana saat API menolak token kredit, tanpa menjalankan alat server dua kali.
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

[Kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) menagih percobaan ulang pada model lain dengan harga cache read saat percobaan ulang tersebut mengirimkan token dari penolakan. Sebagian besar percobaan ulang berhasil menukarkannya pada percobaan pertama. Saat API menolak salah satunya dengan error 400, kirim percobaan ulang yang lebih sederhana agar pengguna tetap mendapatkan jawaban.

## Coba tiga percobaan ulang secara berurutan

Lanjutkan respons parsial, lalu kirim ulang permintaan asli dengan token, lalu kirim ulang tanpa token. Lewati yang terakhir jika alat server telah dijalankan.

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
      attempts: list[tuple[list[BetaMessageParam], str | None]] = []
      if token:
          if details.fallback_has_prefill_claim is not False:
              attempts.append(([*messages, continuation(response.content)], token))
          attempts.append((messages, token))
      # Percobaan ulang tanpa token akan menjalankan alat server lagi
      types = {block.type for block in response.content}
      if types.isdisjoint({"server_tool_use", "mcp_tool_use"}):
          attempts.append((messages, None))

      numbered = enumerate(attempts, start=1)
      for index, (retry_messages, retry_token) in numbered:
          try:
              response = send("claude-opus-4-8", retry_messages, retry_token)
              break
          except anthropic.BadRequestError:
              if index == len(attempts):
                  raise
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
    const plain = { ...request, model: "claude-opus-4-8" };
    const attempts: (typeof request)[] = [];
    if (details.fallback_credit_token) {
      const withToken = {
        ...plain,
        fallback_credit_token: details.fallback_credit_token
      };
      if (details.fallback_has_prefill_claim !== false) {
        const messages = [...request.messages, continuation(response.content)];
        attempts.push({ ...withToken, messages });
      }
      attempts.push(withToken);
    }
    // Percobaan ulang tanpa token akan menjalankan alat server lagi
    const ranTools = response.content.some(
      (block) => block.type === "server_tool_use" || block.type === "mcp_tool_use"
    );
    if (!ranTools) {
      attempts.push(plain);
    }

    for (const [index, attempt] of attempts.entries()) {
      try {
        response = await client.beta.messages.create(attempt);
        break;
      } catch (error) {
        if (!(error instanceof Anthropic.BadRequestError)) {
          throw error;
        }
        if (index === attempts.length - 1) {
          throw error;
        }
      }
    }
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
      if (blocks is [.., JsonObject last]
          && (string?)last["type"] == "text")
          last["text"] = ((string)last["text"]!).TrimEnd();
      return new BetaAssistantMessageParam
      {
          Content = new BetaMessageContentParam(
              JsonSerializer.SerializeToElement(blocks)),
      };
  }

  var response = await client.Beta.Messages.Create(request);
  if (response.StopDetails is { } stop
      && stop.TryPickRefusal(out var details))
  {
      var plain = request with { Model = Model.ClaudeOpus4_8 };
      List<MessageCreateParams> attempts = [];
      if (details.FallbackCreditToken is string token)
      {
          var withToken = plain with { FallbackCreditToken = token };
          if (details.FallbackHasPrefillClaim is not false)
              attempts.Add(
                  withToken with
                  {
                      Messages =
                      [
                          .. request.Messages,
                          Continuation(response),
                      ],
                  }
              );
          attempts.Add(withToken);
      }
      // Percobaan ulang tanpa token akan menjalankan alat server lagi
      var ranTools = response.Content.Any(block =>
          block.TryPickServerToolUse(out _)
          || block.TryPickMcpToolUse(out _)
      );
      if (!ranTools)
          attempts.Add(plain);

      foreach (var (index, attempt) in attempts.Index())
      {
          try
          {
              response = await client.Beta.Messages.Create(attempt);
              break;
          }
          catch (AnthropicBadRequestException)
              when (index < attempts.Count - 1) { }
      }
  }
  Console.WriteLine(response.Model.Raw());
  ```

  ```go Go
  func continuation(
  	refused *anthropic.BetaMessage,
  ) anthropic.BetaMessageParam {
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
  		plain := request
  		plain.Model = anthropic.ModelClaudeOpus4_8
  		var attempts []anthropic.BetaMessageNewParams
  		if token := details.FallbackCreditToken; token != "" {
  			withToken := plain
  			credit := anthropic.String(token)
  			withToken.FallbackCreditToken.OfString = credit
  			if details.FallbackHasPrefillClaim ||
  				!details.JSON.FallbackHasPrefillClaim.Valid() {
  				continued := withToken
  				continued.Messages = append(
  					slices.Clone(request.Messages),
  					continuation(response),
  				)
  				attempts = append(attempts, continued)
  			}
  			attempts = append(attempts, withToken)
  		}
  		// Mencoba ulang tanpa token akan menjalankan alat server lagi
  		ranTools := slices.ContainsFunc(response.Content,
  			func(block anthropic.BetaContentBlockUnion) bool {
  				return block.Type == "server_tool_use" ||
  					block.Type == "mcp_tool_use"
  			})
  		if !ranTools {
  			attempts = append(attempts, plain)
  		}

  		for index, attempt := range attempts {
  			retried, err := client.Beta.Messages.New(ctx, attempt)
  			if err == nil {
  				response = retried
  				break
  			}
  			apiErr, ok := errors.AsType[*anthropic.Error](err)
  			if !ok || apiErr.StatusCode != 400 ||
  				index == len(attempts)-1 {
  				log.Fatal(err)
  			}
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
      var refusal =
          response.stopDetails().flatMap(BetaStopDetails::refusal);
      if (refusal.orElse(null) instanceof BetaRefusalStopDetails details) {
          MessageCreateParams plain = request.toBuilder()
              .model(Model.CLAUDE_OPUS_4_8)
              .build();
          List<MessageCreateParams> attempts = new ArrayList<>();
          if (details.fallbackCreditToken().orElse(null)
                  instanceof String token) {
              MessageCreateParams withToken = plain.toBuilder()
                  .fallbackCreditToken(token)
                  .build();
              if (details.fallbackHasPrefillClaim().orElse(true)) {
                  attempts.add(withToken.toBuilder()
                      .addAssistantMessageOfContentBlockParams(
                          continuation(response))
                      .build());
              }
              attempts.add(withToken);
          }
          // Percobaan ulang tanpa token akan menjalankan alat server lagi
          boolean ranTools = response.content().stream()
              .anyMatch(block ->
                  block.isServerToolUse() || block.isMcpToolUse());
          if (!ranTools) {
              attempts.add(plain);
          }

          for (MessageCreateParams attempt : attempts) {
              try {
                  response = client.beta().messages().create(attempt);
                  break;
              } catch (BadRequestException error) {
                  if (attempt == attempts.getLast()) {
                      throw error;
                  }
              }
          }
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
          fn ($block) => $block->type !== 'tool_use',
      ));
      $last = end($blocks);
      if ($last instanceof \Anthropic\Beta\Messages\BetaTextBlock) {
          $trimmed = $last->withText(rtrim($last->text));
          $blocks[count($blocks) - 1] = $trimmed;
      }

      return BetaAssistantMessageParam::fromArray(['content' => $blocks]);
  };

  $response = $client->beta->messages->create(...$request);
  $details = $response->stopDetails;
  if ($details instanceof \Anthropic\Beta\Messages\BetaRefusalStopDetails) {
      $plain = [...$request, 'model' => Model::CLAUDE_OPUS_4_8];
      $attempts = [];
      if ($details->fallbackCreditToken !== null) {
          $withToken = [
              ...$plain,
              'fallbackCreditToken' => $details->fallbackCreditToken,
          ];
          if ($details->fallbackHasPrefillClaim !== false) {
              $messages = [
                  ...$request['messages'],
                  $continuation($response),
              ];
              $attempts[] = [...$withToken, 'messages' => $messages];
          }
          $attempts[] = $withToken;
      }
      // Percobaan ulang tanpa token akan menjalankan alat server lagi
      $types = array_map(fn ($block) => $block->type, $response->content);
      $serverTypes = ['server_tool_use', 'mcp_tool_use'];
      if (array_intersect($types, $serverTypes) === []) {
          $attempts[] = $plain;
      }

      foreach ($attempts as $index => $attempt) {
          try {
              $response = $client->beta->messages->create(...$attempt);
              break;
          } catch (\Anthropic\Core\Exceptions\BadRequestException $error) {
              if ($index === array_key_last($attempts)) {
                  throw $error;
              }
          }
      }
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
    blocks = content.map(&:to_h).reject do |block|
      block[:type] == :tool_use
    end
    last = blocks.last
    if last && last[:type] == :text
      blocks[-1] = last.merge(text: last[:text].rstrip)
    end
    {role: "assistant", content: blocks}
  end

  response = client.beta.messages.create(**request)
  details = response.stop_details
  if details.is_a?(Anthropic::Beta::BetaRefusalStopDetails)
    plain = request.merge(model: Anthropic::Model::CLAUDE_OPUS_4_8)
    attempts = []
    if (token = details.fallback_credit_token)
      with_token = plain.merge(fallback_credit_token: token)
      if details.fallback_has_prefill_claim != false
        messages = [*request[:messages], continuation(response.content)]
        attempts << with_token.merge(messages: messages)
      end
      attempts << with_token
    end
    # Percobaan ulang tanpa token akan menjalankan alat server lagi
    types = response.content.map(&:type)
    unless types.intersect?([:server_tool_use, :mcp_tool_use])
      attempts << plain
    end

    attempts.each_with_index do |attempt, index|
      response = client.beta.messages.create(**attempt)
      break
    rescue Anthropic::Errors::BadRequestError
      raise if index == attempts.length - 1
    end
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
          let plain = request.model(Model::ClaudeOpus4_8);
          let mut attempts = Vec::new();
          if let Some(token) = &details.fallback_credit_token {
              let with_token = plain.clone().fallback_credit_token(token);
              if details.fallback_has_prefill_claim != Some(false) {
                  attempts.push(with_token.clone().add_message(continuation(&response)));
              }
              attempts.push(with_token);
          }
          // Percobaan ulang tanpa token akan menjalankan alat server lagi
          let ran_tools = response.content.iter().any(|block| {
              matches!(
                  block,
                  BetaContentBlock::ServerToolUse(_) | BetaContentBlock::McpToolUse(_)
              )
          });
          if !ran_tools {
              attempts.push(plain);
          }

          let count = attempts.len();
          for (index, attempt) in attempts.into_iter().enumerate() {
              match messages.create(attempt).await {
                  Err(CallError::Api(error)) if error.status() == 400 && index + 1 < count => {}
                  result => {
                      response = result?;
                      break;
                  }
              }
          }
      }
      println!("{}", response.model);
      Ok(())
  }
  ```
</CodeGroup>

## Yang akan Anda perhatikan

* **Flag yang hilang tetap melanjutkan:** Kode melanjutkan respons kecuali `fallback_has_prefill_claim` bernilai `false`, karena beberapa [platform cloud](https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption#cloud-platforms) dapat menghilangkannya.
* **Hanya error 400 yang menurunkan tahap:** Error 529 yang menyatakan bahwa penukaran sementara tidak tersedia tetap mempertahankan token. SDK akan mencobanya ulang.
* **Percobaan ulang terakhir melepaskan kredit:** Percobaan ini diproses dengan harga normal.
* **Alat server menghentikan tahapan:** Error diteruskan ke kode Anda, yang dapat menampilkan biaya atau meminta konfirmasi sebelum menjalankannya lagi.

## Selengkapnya tentang kredit fallback

<CardGroup cols={2}>
  <Card title="Kredit fallback" icon="scales" href="https://platform.claude.com/docs/id/build-with-claude/fallback-credit">
    Coba ulang permintaan yang ditolak pada model lain tanpa membayar caching percakapan dua kali.
  </Card>

  <Card title="Harga kredit fallback" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/fallback-credit/pricing">
    Apa yang dikurangi kredit dari tagihan percobaan ulang, dan di mana respons menampilkannya.
  </Card>

  <Card title="Pemecahan masalah kredit fallback" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/fallback-credit/troubleshooting">
    Perbaikan untuk token yang hilang, kredit yang tidak diterapkan, dan setiap error yang dapat dikembalikan oleh percobaan ulang.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Penukaran kredit fallback" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption">
    Kapan penolakan memiliki token kredit, apa yang harus dicocokkan oleh percobaan ulang, dan bagaimana setiap mode dan platform menanganinya.
  </Card>
</CardGroup>
