---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking/interleaved
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 4fcedd9667a8dd6ac1969785fe545f6d892c81bd9aa9a0061e9a4afa02d43b1a
---

---
title: Pemikiran berselang
url: https://platform.claude.com/docs/id/build-with-claude/thinking/interleaved
description: Claude berpikir di antara panggilan alat, sehingga setiap langkah dibangun berdasarkan apa yang ditunjukkan oleh hasil terakhir.
featureMetadata:
  betaHeader: interleaved-thinking-2025-05-14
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
    Claude API:
      availability: stable
      note: Claude Opus 4.5 dan Claude Haiku 4.5 hanya melakukan pemikiran berselang dengan pemikiran diperpanjang yang sudah deprecated dan beta. Lihat [Pemikiran berselang berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference#interleaving-by-model).
    Amazon Bedrock:
      availability: stable
      note: Claude Opus 4.5 dan Claude Haiku 4.5 hanya melakukan pemikiran berselang dengan pemikiran diperpanjang yang sudah deprecated dan beta. Lihat [Pemikiran berselang berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference#interleaving-by-model).
    Amazon Bedrock (bedrock-runtime):
      availability: stable
      note: Claude Opus 4.5 dan Claude Haiku 4.5 hanya melakukan pemikiran berselang dengan pemikiran diperpanjang yang sudah deprecated dan beta. Lihat [Pemikiran berselang berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference#interleaving-by-model).
    Claude Platform on AWS:
      availability: stable
      note: Claude Opus 4.5 dan Claude Haiku 4.5 hanya melakukan pemikiran berselang dengan pemikiran diperpanjang yang sudah deprecated dan beta. Lihat [Pemikiran berselang berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference#interleaving-by-model).
    Claude Models on Google Cloud (Anthropic managed):
      availability: stable
      note: Claude Opus 4.5 dan Claude Haiku 4.5 hanya melakukan pemikiran berselang dengan pemikiran diperpanjang yang sudah deprecated dan beta. Lihat [Pemikiran berselang berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference#interleaving-by-model).
    Claude Models on Google Cloud (Google managed):
      availability: stable
      note: Claude Opus 4.5 dan Claude Haiku 4.5 hanya melakukan pemikiran berselang dengan pemikiran diperpanjang yang sudah deprecated dan beta. Lihat [Pemikiran berselang berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference#interleaving-by-model).
    Microsoft Foundry:
      availability: stable
      note: Claude Opus 4.5 dan Claude Haiku 4.5 hanya melakukan pemikiran berselang dengan pemikiran diperpanjang yang sudah deprecated dan beta. Lihat [Pemikiran berselang berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference#interleaving-by-model).
---

**Dukungan API**: Penggunaan berbeda menurut produk.

* **Messages API**: Aktif secara default. Bagian dari pemikiran adaptif.
* **Managed Agents**: Selalu aktif. Bagian dari pemikiran adaptif, yang diatur oleh Managed Agents.

“Interleaved thinking” (pemikiran berselang) adalah pemikiran yang terjadi di antara panggilan alat. Setelah sebuah alat mengembalikan hasil, Claude dapat menalar hasil tersebut sebelum melakukan panggilan berikutnya atau menjawab. Agen kemudian menyesuaikan rencananya dengan apa yang mereka temukan, alih-alih mengikuti rencana yang mereka buat di awal.

## Kapan pemikiran berselang memengaruhi Anda

Pemikiran berselang penting ketika Anda:

* Membangun agen yang langkah berikutnya bergantung pada apa yang dikembalikan oleh alat
* Melihat penalaran muncul di tengah-tengah loop panggilan alat
* Menetapkan batas output atau memperkirakan biaya untuk tugas dengan banyak panggilan alat

Gunakan [pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates) ketika Anda menginginkan baris status untuk pengguna di antara panggilan tanpa penalaran yang ditampilkan di layar.

## Apa yang dilakukan pemikiran berselang

Tanpa pemikiran berselang, Claude berpikir sekali, di awal gilirannya. Dengan pemikiran berselang, Claude dapat berpikir lagi setelah setiap hasil. Pemikiran berselang adalah bagian dari [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive), sehingga Claude menentukan kapan suatu hasil memerlukan pemikiran lebih lanjut. Fitur ini mengubah di mana pemikiran muncul, dan Claude dapat merangkai panggilan alat dengan atau tanpanya.

![Dua jalur: satu hanya berpikir sebelum panggilan alat pertama, dan yang lainnya juga berpikir setelah setiap hasil](https://platform.claude.com/docs/id/images/interleaved-thinking-lanes.svg)

Dua jalur berdampingan, Berpikir sekali dan Pemikiran berselang, dalam empat langkah. Langkah 1: pengguna bertanya apakah produk MUG-7 akan habis sebelum pemesanan ulang tiba. Langkah 2: di kedua jalur, Claude berpikir, lalu memanggil get\_record untuk MUG-7, dan hasilnya menunjukkan stok 140 dan penjualan mingguan 20, 35, dan 61. Langkah 3: jalur pertama langsung memanggil get\_record untuk pemasok SUP-2. Jalur kedua terlebih dahulu berpikir bahwa penjualan terus naik, sehingga rata-rata akan terlalu rendah, lalu melakukan panggilan yang sama. Waktu tunggunya 2 minggu. Langkah 4: jalur pertama menjawab bahwa stok seharusnya cukup untuk 2 minggu. Jalur kedua berpikir bahwa 2 minggu dengan pertumbuhan ini memerlukan lebih dari 140 unit, dan menjawab bahwa produk kemungkinan akan habis pada minggu kedua. Kasus ini rekaan.

## Membaca pemikiran di antara panggilan alat

Atur `display` ke `"summarized"` dan baca blok pemikiran di setiap respons dari loop. Permintaan ini mengembalikan hasil alat, dan respons dapat dimulai dengan pemikiran tentang hasil tersebut.

<CodeGroup>
  ```bash cURL wrap
  # Token berasal dari ant auth login. Workload atau pemegang kunci mengirimkan kredensialnya sendiri.
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "thinking": {"type": "adaptive", "display": "summarized"},
      "tools": [{
        "name": "get_record",
        "description": "Get a product or supplier record by ID.",
        "input_schema": {
          "type": "object",
          "properties": {"id": {"type": "string"}},
          "required": ["id"]
        }
      }],
      "messages": [
        {"role": "user", "content": "Will product MUG-7 sell out before a reorder lands?"},
        {"role": "assistant", "content": [{
          "type": "tool_use",
          "id": "toolu_01D7FLrfh4GYq7yT1ULFeyMV",
          "name": "get_record",
          "input": {"id": "MUG-7"}
        }]},
        {"role": "user", "content": [{
          "type": "tool_result",
          "tool_use_id": "toolu_01D7FLrfh4GYq7yT1ULFeyMV",
          "content": "stock: 140, sales by week: 20, 35, 61, suppliers: SUP-2, SUP-5"
        }]}
      ]
    }'
  ```

  ```bash CLI wrap
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 16000
  thinking:
    type: adaptive
    display: summarized
  tools:
    - name: get_record
      description: Get a product or supplier record by ID.
      input_schema:
        type: object
        properties:
          id: {type: string}
        required: [id]
  messages:
    - role: user
      content: Will product MUG-7 sell out before a reorder lands?
    - role: assistant
      content:
        - type: tool_use
          id: toolu_01D7FLrfh4GYq7yT1ULFeyMV
          name: get_record
          input: {id: MUG-7}
    - role: user
      content:
        - type: tool_result
          tool_use_id: toolu_01D7FLrfh4GYq7yT1ULFeyMV
          content: "stock: 140, sales by week: 20, 35, 61, suppliers: SUP-2, SUP-5"
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  tool_use_id = "toolu_01D7FLrfh4GYq7yT1ULFeyMV"

  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive", "display": "summarized"},
      tools=[
          {
              "name": "get_record",
              "description": "Get a product or supplier record by ID.",
              "input_schema": {
                  "type": "object",
                  "properties": {"id": {"type": "string"}},
                  "required": ["id"],
              },
          }
      ],
      messages=[
          {
              "role": "user",
              "content": "Will product MUG-7 sell out before a reorder lands?",
          },
          # Respons pertama Claude. Kirim kembali secara utuh, termasuk blok
          # thinking apa pun.
          {
              "role": "assistant",
              "content": [
                  {
                      "type": "tool_use",
                      "id": tool_use_id,
                      "name": "get_record",
                      "input": {"id": "MUG-7"},
                  }
              ],
          },
          {
              "role": "user",
              "content": [
                  {
                      "type": "tool_result",
                      "tool_use_id": tool_use_id,
                      "content": "stock: 140, sales by week: 20, 35, 61, "
                      "suppliers: SUP-2, SUP-5",
                  }
              ],
          },
      ],
  )

  for block in response.content:
      match block.type:
          case "thinking" if block.thinking:
              print(f"Thinking: {block.thinking}")
          case "tool_use":
              print(f"Tool call: {block.name}")
          case "text":
              print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const toolUseId = "toolu_01D7FLrfh4GYq7yT1ULFeyMV";

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive", display: "summarized" },
    tools: [
      {
        name: "get_record",
        description: "Get a product or supplier record by ID.",
        input_schema: {
          type: "object",
          properties: { id: { type: "string" } },
          required: ["id"]
        }
      }
    ],
    messages: [
      {
        role: "user",
        content: "Will product MUG-7 sell out before a reorder lands?"
      },
      // Respons pertama Claude. Kirim kembali secara utuh, termasuk blok thinking apa pun.
      {
        role: "assistant",
        content: [
          {
            type: "tool_use",
            id: toolUseId,
            name: "get_record",
            input: { id: "MUG-7" }
          }
        ]
      },
      {
        role: "user",
        content: [
          {
            type: "tool_result",
            tool_use_id: toolUseId,
            content: "stock: 140, sales by week: 20, 35, 61, suppliers: SUP-2, SUP-5"
          }
        ]
      }
    ]
  });

  for (const block of response.content) {
    switch (block.type) {
      case "thinking":
        if (block.thinking) {
          console.log(`Thinking: ${block.thinking}`);
        }
        break;
      case "tool_use":
        console.log(`Tool call: ${block.name}`);
        break;
      case "text":
        console.log(block.text);
        break;
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var toolUseId = "toolu_01D7FLrfh4GYq7yT1ULFeyMV";

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive { Display = Display.Summarized },
      Tools =
      [
          new Tool
          {
              Name = "get_record",
              Description = "Get a product or supplier record by ID.",
              InputSchema = new InputSchema
              {
                  Properties = new Dictionary<string, JsonElement>
                  {
                      ["id"] = JsonSerializer.SerializeToElement(
                          new { type = "string" }
                      ),
                  },
                  Required = ["id"],
              },
          },
      ],
      Messages =
      [
          new UserMessageParam
          {
              Content = "Will product MUG-7 sell out before a reorder lands?",
          },
          // Respons pertama Claude. Kirim kembali secara utuh, beserta blok
          // thinking apa pun.
          new AssistantMessageParam
          {
              Content = new List<ContentBlockParam>
              {
                  new ToolUseBlockParam
                  {
                      ID = toolUseId,
                      Name = "get_record",
                      Input = new Dictionary<string, JsonElement>
                      {
                          ["id"] = JsonSerializer.SerializeToElement("MUG-7"),
                      },
                  },
              },
          },
          new UserMessageParam
          {
              Content = new List<ContentBlockParam>
              {
                  new ToolResultBlockParam(toolUseId)
                  {
                      Content = "stock: 140, sales by week: 20, 35, 61, "
                          + "suppliers: SUP-2, SUP-5",
                  },
              },
          },
      ],
  });

  foreach (var block in response.Content)
  {
      if (block.TryPickThinking(out var thinking) && thinking.Thinking != "")
      {
          Console.WriteLine($"Thinking: {thinking.Thinking}");
      }
      else if (block.TryPickToolUse(out var toolUse))
      {
          Console.WriteLine($"Tool call: {toolUse.Name}");
      }
      else if (block.TryPickText(out var text))
      {
          Console.WriteLine(text.Text);
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  question := "Will product MUG-7 sell out before a reorder lands?"
  toolUseID := "toolu_01D7FLrfh4GYq7yT1ULFeyMV"
  toolInput := map[string]any{"id": "MUG-7"}
  toolResult := "stock: 140, sales by week: 20, 35, 61, " +
  	"suppliers: SUP-2, SUP-5"

  ctx := context.Background()
  response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{
  			Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
  		},
  	},
  	Tools: []anthropic.ToolUnionParam{{
  		OfTool: &anthropic.ToolParam{
  			Name: "get_record",
  			Description: anthropic.String(
  				"Get a product or supplier record by ID.",
  			),
  			InputSchema: anthropic.ToolInputSchemaParam{
  				Properties: map[string]any{
  					"id": map[string]any{"type": "string"},
  				},
  				Required: []string{"id"},
  			},
  		},
  	}},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(question)),
  		// Respons pertama Claude. Kirim kembali secara utuh, termasuk blok
  		// thinking apa pun.
  		anthropic.NewAssistantMessage(
  			anthropic.NewToolUseBlock(toolUseID, toolInput, "get_record"),
  		),
  		anthropic.NewUserMessage(
  			anthropic.NewToolResultBlock(toolUseID, toolResult, false),
  		),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }

  for _, block := range response.Content {
  	switch block := block.AsAny().(type) {
  	case anthropic.ThinkingBlock:
  		if block.Thinking != "" {
  			fmt.Println("Thinking:", block.Thinking)
  		}
  	case anthropic.ToolUseBlock:
  		fmt.Println("Tool call:", block.Name)
  	case anthropic.TextBlock:
  		fmt.Println(block.Text)
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  String toolUseId = "toolu_01D7FLrfh4GYq7yT1ULFeyMV";

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder()
          .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
          .build())
      .addTool(Tool.builder()
          .name("get_record")
          .description("Get a product or supplier record by ID.")
          .inputSchema(Tool.InputSchema.builder()
              .properties(
                  JsonValue.from(Map.of("id", Map.of("type", "string"))))
              .required(List.of("id"))
              .build())
          .build())
      .addUserMessage("Will product MUG-7 sell out before a reorder lands?")
      // Respons pertama Claude. Kirim kembali secara utuh, termasuk blok
      // thinking apa pun.
      .addAssistantMessageOfContentBlockParams(List.of(
          ContentBlockParam.ofToolUse(ToolUseBlockParam.builder()
              .id(toolUseId)
              .name("get_record")
              .input(ToolUseBlockParam.Input.builder()
                  .putAdditionalProperty("id", JsonValue.from("MUG-7"))
                  .build())
              .build())))
      .addUserMessageOfContentBlockParams(List.of(
          ContentBlockParam.ofToolResult(ToolResultBlockParam.builder()
              .toolUseId(toolUseId)
              .content("stock: 140, sales by week: 20, 35, 61, "
                  + "suppliers: SUP-2, SUP-5")
              .build())))
      .build();

  Message response = client.messages().create(params);

  for (var block : response.content()) {
      block.thinking()
          .filter(thinking -> !thinking.thinking().isEmpty())
          .ifPresent(thinking ->
              IO.println("Thinking: " + thinking.thinking()));
      block.toolUse().ifPresent(toolUse ->
          IO.println("Tool call: " + toolUse.name()));
      block.text().ifPresent(text -> IO.println(text.text()));
  }
  ```

  ```php PHP
  $client = new Client();

  $toolUseId = 'toolu_01D7FLrfh4GYq7yT1ULFeyMV';

  $response = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive', 'display' => 'summarized'],
      tools: [[
          'name' => 'get_record',
          'description' => 'Get a product or supplier record by ID.',
          'inputSchema' => [
              'type' => 'object',
              'properties' => ['id' => ['type' => 'string']],
              'required' => ['id'],
          ],
      ]],
      messages: [
          [
              'role' => 'user',
              'content' => 'Will product MUG-7 sell out before a reorder lands?',
          ],
          // Respons pertama Claude. Kirim kembali secara utuh, termasuk blok
          // thinking apa pun.
          ['role' => 'assistant', 'content' => [[
              'type' => 'tool_use',
              'id' => $toolUseId,
              'name' => 'get_record',
              'input' => ['id' => 'MUG-7'],
          ]]],
          ['role' => 'user', 'content' => [[
              'type' => 'tool_result',
              'toolUseID' => $toolUseId,
              'content' => 'stock: 140, sales by week: 20, 35, 61, '
                  . 'suppliers: SUP-2, SUP-5',
          ]]],
      ],
  );

  foreach ($response->content as $block) {
      switch (true) {
          case $block instanceof \Anthropic\Messages\ThinkingBlock:
              if ($block->thinking !== '') {
                  echo "Thinking: {$block->thinking}\n";
              }
              break;
          case $block instanceof \Anthropic\Messages\ToolUseBlock:
              echo "Tool call: {$block->name}\n";
              break;
          case $block instanceof \Anthropic\Messages\TextBlock:
              echo $block->text, PHP_EOL;
              break;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  tool_use_id = "toolu_01D7FLrfh4GYq7yT1ULFeyMV"

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16_000,
    thinking: {type: :adaptive, display: :summarized},
    tools: [
      {
        name: "get_record",
        description: "Get a product or supplier record by ID.",
        input_schema: {
          type: "object",
          properties: {id: {type: "string"}},
          required: ["id"]
        }
      }
    ],
    messages: [
      {
        role: "user",
        content: "Will product MUG-7 sell out before a reorder lands?"
      },
      # Respons pertama Claude. Kirim kembali secara utuh, termasuk blok thinking apa pun.
      {
        role: "assistant",
        content: [
          {
            type: "tool_use",
            id: tool_use_id,
            name: "get_record",
            input: {id: "MUG-7"}
          }
        ]
      },
      {
        role: "user",
        content: [
          {
            type: "tool_result",
            tool_use_id: tool_use_id,
            content: "stock: 140, sales by week: 20, 35, 61, " \
                     "suppliers: SUP-2, SUP-5"
          }
        ]
      }
    ]
  )

  response.content.each do |block|
    case block
    when Anthropic::Models::ThinkingBlock
      puts "Thinking: #{block.thinking}" unless block.thinking.empty?
    when Anthropic::Models::ToolUseBlock
      puts "Tool call: #{block.name}"
    when Anthropic::Models::TextBlock
      puts block.text
    end
  end
  ```

  ```rust Rust
  // cargo add anthropic schemars serde_json --features anthropic/schemars
  // ...
  #[derive(JsonSchema)]
  struct GetRecord {
      id: String,
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let tool_use_id = "toolu_01D7FLrfh4GYq7yT1ULFeyMV";

      let tool = Tool::for_type::<GetRecord>("get_record")
          .description("Get a product or supplier record by ID.");

      let tool_use = ToolUseBlockParam::builder()
          .id(tool_use_id)
          .name("get_record")
          .input(json!({"id": "MUG-7"}))
          .build();
      let tool_result = ToolResultBlockParam::new(tool_use_id)
          .content("stock: 140, sales by week: 20, 35, 61, suppliers: SUP-2, SUP-5");

      let thinking = ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized);
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(16_000)
          .thinking(thinking)
          .add_tool(tool)
          .messages([
              MessageParam::user("Will product MUG-7 sell out before a reorder lands?"),
              // Respons pertama Claude. Kirim kembali secara utuh, termasuk blok
              // thinking apa pun.
              MessageParam::assistant(vec![tool_use]),
              MessageParam::user(vec![tool_result]),
          ])
          .build();
      let response = client.messages().create(params).await?;

      for block in &response.content {
          match block {
              ContentBlock::Thinking(block) if !block.thinking.is_empty() => {
                  println!("Thinking: {}", block.thinking)
              }
              ContentBlock::ToolUse(block) => {
                  println!("Tool call: {}", block.name)
              }
              ContentBlock::Text(block) => println!("{}", block.text),
              _ => {}
          }
      }
      Ok(())
  }
  ```
</CodeGroup>

Kirim kembali setiap respons secara utuh, beserta blok pemikirannya, saat Anda mengembalikan hasil berikutnya. [Pemikiran dengan penggunaan alat](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/tool-use) berisi aturannya.

## Meminta refleksi lebih lanjut atas hasil

Ketika Claude melanjutkan terlalu cepat, naikkan [effort](https://platform.claude.com/docs/id/build-with-claude/effort) atau tambahkan satu baris ke prompt sistem. Claude sering melewatkan pemikiran ketika panggilan berikutnya sudah jelas.

```text System wrap
After each tool result, reflect on what it shows and plan your next step before you act.
```

## Pertimbangan

* **Biaya:** Setiap putaran pemikiran ditagih sebagai output lalu sebagai input untuk sisa giliran. [Harga pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/pricing) menunjukkan cara mengukurnya.
* **Batas output:** `max_tokens` berlaku untuk setiap permintaan, sehingga tidak membatasi seluruh loop. [Anggaran tugas](https://platform.claude.com/docs/id/build-with-claude/task-budgets) memberi Claude target untuk giliran tersebut.
* **Caching:** Lebih banyak blok pemikiran berada di antara hasil alat, sehingga menghapus atau membersihkan salah satunya akan membatalkan lebih banyak cache. [Konteks dan caching pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/context-and-caching) mencantumkan apa yang dibatalkan oleh setiap perubahan.
* **Pemikiran diperpanjang:** Dengan [pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking), yang sudah tidak digunakan lagi, pemikiran berselang memerlukan beta. [Interleaving berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference#interleaving-by-model), di Referensi pemikiran diperpanjang, mencantumkan di mana fitur ini berfungsi.

## Contoh

<CardGroup cols={2}>
  <Card title="Membangun agen yang berpikir di seluruh panggilan alat" icon="graduation-cap" href="https://platform.claude.com/docs/id/build-with-claude/thinking/examples/think-with-tools-across-turns">
    Bangun agen inventaris kecil yang menalar di antara panggilan alat dan mempertahankan penalarannya dari satu giliran ke giliran berikutnya.
  </Card>
</CardGroup>

## Ketersediaan

Pemikiran berselang tersedia atau dalam versi beta di model tertentu dan layak untuk retensi data nol dan kesiapan HIPAA.

### Dukungan API

* **[Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages)**: Aktif secara default. Bagian dari pemikiran adaptif.
* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Selalu aktif. Bagian dari pemikiran adaptif, yang diatur oleh Managed Agents.

#### Claude API

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/id/models/mythos-5/overview), Claude Mythos Preview, [Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview), [Claude Opus 4.7](https://platform.claude.com/docs/id/models/opus-4-7/overview), [Claude Opus 4.6](https://platform.claude.com/docs/id/models/opus-4-6/overview), [Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/sonnet-4-6/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview) |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta<sup>1</sup> | [Claude Opus 4.5](https://platform.claude.com/docs/id/models/opus-4-5/overview), [Claude Haiku 4.5](https://platform.claude.com/docs/id/models/haiku-4-5/overview) |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Mythos Preview, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

1. Claude Opus 4.5 dan Claude Haiku 4.5 hanya melakukan pemikiran berselang dengan pemikiran diperpanjang yang sudah deprecated dan beta. Lihat [Pemikiran berselang berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference#interleaving-by-model).

#### [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Haiku 4.5 |

1. Claude Opus 4.5 dan Claude Haiku 4.5 hanya melakukan pemikiran berselang dengan pemikiran diperpanjang yang sudah deprecated dan beta. Lihat [Pemikiran berselang berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference#interleaving-by-model).

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Opus 4.5, Claude Haiku 4.5 |

1. Claude Opus 4.5 dan Claude Haiku 4.5 hanya melakukan pemikiran berselang dengan pemikiran diperpanjang yang sudah deprecated dan beta. Lihat [Pemikiran berselang berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference#interleaving-by-model).

#### [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Opus 4.5, Claude Haiku 4.5 |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Tersedia | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

1. Claude Opus 4.5 dan Claude Haiku 4.5 hanya melakukan pemikiran berselang dengan pemikiran diperpanjang yang sudah deprecated dan beta. Lihat [Pemikiran berselang berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference#interleaving-by-model).

#### [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Opus 4.5, Claude Haiku 4.5 |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

1. Claude Opus 4.5 dan Claude Haiku 4.5 hanya melakukan pemikiran berselang dengan pemikiran diperpanjang yang sudah deprecated dan beta. Lihat [Pemikiran berselang berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference#interleaving-by-model).

#### [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Opus 4.5, Claude Haiku 4.5 |

1. Claude Opus 4.5 dan Claude Haiku 4.5 hanya melakukan pemikiran berselang dengan pemikiran diperpanjang yang sudah deprecated dan beta. Lihat [Pemikiran berselang berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference#interleaving-by-model).

#### [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Haiku 4.5 |

1. Claude Opus 4.5 dan Claude Haiku 4.5 hanya melakukan pemikiran berselang dengan pemikiran diperpanjang yang sudah deprecated dan beta. Lihat [Pemikiran berselang berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference#interleaving-by-model).

### Header beta yang diperlukan

[Ikhtisar header beta](https://platform.claude.com/docs/id/api/beta-headers)

Header beta memungkinkan Anda mengakses fitur eksperimental dan kemampuan model baru sebelum menjadi bagian dari API standar.

| Header | API | Model |
| ----- | ----- | ----- |
| `interleaved-thinking-2025-05-14` | [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Claude Haiku 4.5, Claude Opus 4.5 |

### Penanganan data

[Ikhtisar penanganan data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility)

| Item | Retensi data nol | HIPAA |
| ----- | ----- | ----- |
| Status | Layak (pembatasan berlaku untuk [Model yang dicakup](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)) | Layak |

Endpoint yang berlaku:

* `/v1/messages`
