---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking/examples/think-with-tools-across-turns
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 2face3555570724cb677ef52cc0557c1d7160871036ba30fa53e09b64b9b5cdb
---

---
title: Membangun agen yang berpikir di seluruh panggilan alat
url: https://platform.claude.com/docs/id/build-with-claude/thinking/examples/think-with-tools-across-turns
description: Bangun agen inventaris kecil yang bernalar di antara panggilan alat dan mempertahankan penalarannya dari satu giliran ke giliran berikutnya.
featureMetadata:
  status: stable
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
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

Biarkan Claude membantu Anda dengan halaman ini

Ikuti tutorial ini:

```text
/claude-api pandu saya membangun agen yang berpikir di seluruh panggilan alat, seperti yang dijelaskan https://platform.claude.com/docs/id/build-with-claude/thinking/examples/think-with-tools-across-turns
```

Explain it:

```text
Baca https://platform.claude.com/docs/id/build-with-claude/thinking/examples/think-with-tools-across-turns dan jelaskan cara kerja pemikiran dengan panggilan alat
```

Anda membangun agen yang menjawab pertanyaan tentang stok sebuah toko dengan mencari catatan menggunakan satu alat. Sepanjang prosesnya, Anda melihat di mana [pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking) muncul dalam loop alat, apa yang harus dikirim kembali, dan berapa biayanya. Catatan-catatan tersebut dibuat-buat, dan teks pemikiran serta jawaban dalam setiap output adalah ilustrasi.

## Prasyarat

* [SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk bahasa Anda
* Kredensial untuk Claude API, dari [Autentikasi](https://platform.claude.com/docs/id/manage-claude/authentication)

## Ajukan pertanyaan dengan alat yang tersedia

Definisikan alat `get_record` dan kirim pertanyaan dengan pemikiran adaptif. Atur `display` ke `"summarized"` agar blok pemikiran memiliki teks untuk dicetak. “System prompt” (prompt sistem) meminta Claude untuk merenung sebelum bertindak.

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
      "system": "After each tool result, reflect on what it shows and plan your next step before you act.",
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
        {"role": "user", "content": "Will product MUG-7 sell out before a reorder lands?"}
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
  system: >-
    After each tool result, reflect on what it shows and
    plan your next step before you act.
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
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  get_record: ToolParam = {
      "name": "get_record",
      "description": "Get a product or supplier record by ID.",
      "input_schema": {
          "type": "object",
          "properties": {"id": {"type": "string"}},
          "required": ["id"],
      },
  }

  SYSTEM = (
      "After each tool result, reflect on what it shows and "
      "plan your next step before you act."
  )

  messages: list[MessageParam] = []


  def send() -> Message:
      response = client.messages.create(
          model="claude-opus-5-6",
          max_tokens=16000,
          thinking={"type": "adaptive", "display": "summarized"},
          system=SYSTEM,
          tools=[get_record],
          messages=messages,
      )
      for block in response.content:
          match block.type:
              case "thinking" if block.thinking:
                  print(f"[thinking] {block.thinking}")
              case "tool_use":
                  print(f"[tool_use] {block.input['id']}")
              case "text":
                  print(f"[text] {block.text}")
      return response


  def ask(question: str) -> None:
      print(f"> {question}")
      messages.append({"role": "user", "content": question})
      send()


  ask("Will product MUG-7 sell out before a reorder lands?")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const getRecord: Anthropic.Tool = {
    name: "get_record",
    description: "Get a product or supplier record by ID.",
    input_schema: {
      type: "object",
      properties: { id: { type: "string" } },
      required: ["id"]
    }
  };

  const system =
    "After each tool result, reflect on what it shows and " +
    "plan your next step before you act.";

  const messages: Anthropic.MessageParam[] = [];

  async function send(): Promise<Anthropic.Message> {
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 16000,
      thinking: { type: "adaptive", display: "summarized" },
      system,
      tools: [getRecord],
      messages
    });
    for (const block of response.content) {
      switch (block.type) {
        case "thinking":
          if (block.thinking) {
            console.log(`[thinking] ${block.thinking}`);
          }
          break;
        case "tool_use":
          console.log(`[tool_use] ${(block.input as { id: string }).id}`);
          break;
        case "text":
          console.log(`[text] ${block.text}`);
          break;
      }
    }
    return response;
  }

  async function ask(question: string): Promise<void> {
    console.log(`> ${question}`);
    messages.push({ role: "user", content: question });
    await send();
  }

  await ask("Will product MUG-7 sell out before a reorder lands?");
  ```

  ```csharp C#
  AnthropicClient client = new();

  var getRecord = new Tool
  {
      Name = "get_record",
      Description = "Get a product or supplier record by ID.",
      InputSchema = new InputSchema
      {
          Properties = new Dictionary<string, JsonElement>
          {
              ["id"] = JsonSerializer.SerializeToElement(
                  new { type = "string" }),
          },
          Required = ["id"],
      },
  };

  const string SystemPrompt =
      "After each tool result, reflect on what it shows and "
      + "plan your next step before you act.";

  List<MessageParam> messages = [];

  async Task<Message> Send()
  {
      var response = await client.Messages.Create(new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 16000,
          Thinking = new ThinkingConfigAdaptive
          {
              Display = Display.Summarized,
          },
          System = SystemPrompt,
          Tools = [getRecord],
          Messages = messages,
      });
      foreach (var block in response.Content)
      {
          if (block.TryPickThinking(out var thinking)
              && thinking.Thinking != "")
              Console.WriteLine($"[thinking] {thinking.Thinking}");
          else if (block.TryPickToolUse(out var toolUse))
              Console.WriteLine($"[tool_use] {toolUse.Input["id"]}");
          else if (block.TryPickText(out var text))
              Console.WriteLine($"[text] {text.Text}");
      }
      return response;
  }

  async Task Ask(string question)
  {
      Console.WriteLine($"> {question}");
      messages.Add(new UserMessageParam { Content = question });
      await Send();
  }

  await Ask("Will product MUG-7 sell out before a reorder lands?");
  ```

  ```go Go
  var client = anthropic.NewClient()

  var getRecord = anthropic.ToolParam{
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
  }

  const systemPrompt = "After each tool result, reflect on what it shows " +
  	"and plan your next step before you act."

  var messages []anthropic.MessageParam

  func recordID(toolUse anthropic.ToolUseBlock) string {
  	var input struct {
  		ID string `json:"id"`
  	}
  	if err := json.Unmarshal(toolUse.Input, &input); err != nil {
  		log.Fatal(err)
  	}
  	return input.ID
  }

  func send() *anthropic.Message {
  	ctx := context.Background()
  	adaptive := &anthropic.ThinkingConfigAdaptiveParam{
  		Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
  	}
  	response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 16000,
  		Thinking: anthropic.ThinkingConfigParamUnion{
  			OfAdaptive: adaptive,
  		},
  		System:   []anthropic.TextBlockParam{{Text: systemPrompt}},
  		Tools:    []anthropic.ToolUnionParam{{OfTool: &getRecord}},
  		Messages: messages,
  	})
  	if err != nil {
  		log.Fatal(err)
  	}
  	for _, block := range response.Content {
  		switch block := block.AsAny().(type) {
  		case anthropic.ThinkingBlock:
  			if block.Thinking != "" {
  				fmt.Println("[thinking]", block.Thinking)
  			}
  		case anthropic.ToolUseBlock:
  			fmt.Println("[tool_use]", recordID(block))
  		case anthropic.TextBlock:
  			fmt.Println("[text]", block.Text)
  		}
  	}
  	return response
  }

  func ask(question string) {
  	fmt.Println(">", question)
  	messages = append(
  		messages,
  		anthropic.NewUserMessage(anthropic.NewTextBlock(question)),
  	)
  	send()
  }

  func main() {
  	ask("Will product MUG-7 sell out before a reorder lands?")
  }
  ```

  ```java Java
  final AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  final Tool getRecord = Tool.builder()
      .name("get_record")
      .description("Get a product or supplier record by ID.")
      .inputSchema(Tool.InputSchema.builder()
          .properties(
              JsonValue.from(Map.of("id", Map.of("type", "string"))))
          .required(List.of("id"))
          .build())
      .build();

  // Builder menyimpan pesan-pesan dari percakapan
  final MessageCreateParams.Builder params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder()
          .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
          .build())
      .system("After each tool result, reflect on what it shows and "
          + "plan your next step before you act.")
      .addTool(getRecord);

  String recordId(ToolUseBlock toolUse) {
      return String.valueOf(toolUse._input().convert(Map.class).get("id"));
  }

  Message send() {
      Message response = client.messages().create(params.build());
      for (var block : response.content()) {
          block.thinking()
              .filter(thinking -> !thinking.thinking().isEmpty())
              .ifPresent(thinking ->
                  IO.println("[thinking] " + thinking.thinking()));
          block.toolUse()
              .ifPresent(call -> IO.println("[tool_use] " + recordId(call)));
          block.text()
              .ifPresent(text -> IO.println("[text] " + text.text()));
      }
      return response;
  }

  void ask(String question) {
      IO.println("> " + question);
      params.addUserMessage(question);
      send();
  }

  void main() {
      ask("Will product MUG-7 sell out before a reorder lands?");
  }
  ```

  ```php PHP
  $client = new Client();

  const GET_RECORD = [
      'name' => 'get_record',
      'description' => 'Get a product or supplier record by ID.',
      'inputSchema' => [
          'type' => 'object',
          'properties' => ['id' => ['type' => 'string']],
          'required' => ['id'],
      ],
  ];

  const SYSTEM = 'After each tool result, reflect on what it shows and '
      . 'plan your next step before you act.';

  $messages = [];

  /** @param list<UserMessageParam> $messages */
  function send(Client $client, array $messages): Message
  {
      $response = $client->messages->create(
          model: Model::CLAUDE_OPUS_5_6,
          maxTokens: 16000,
          thinking: ['type' => 'adaptive', 'display' => 'summarized'],
          system: SYSTEM,
          tools: [GET_RECORD],
          messages: $messages,
      );
      foreach ($response->content as $block) {
          switch (true) {
              case $block instanceof \Anthropic\Messages\ThinkingBlock:
                  if ($block->thinking !== '') {
                      echo "[thinking] {$block->thinking}\n";
                  }
                  break;
              case $block instanceof \Anthropic\Messages\ToolUseBlock:
                  /** @var array{id: string} $input */
                  $input = $block->input;
                  echo "[tool_use] {$input['id']}\n";
                  break;
              case $block instanceof \Anthropic\Messages\TextBlock:
                  echo "[text] {$block->text}\n";
                  break;
          }
      }

      return $response;
  }

  /** @param list<UserMessageParam> $messages */
  function ask(Client $client, array &$messages, string $question): void
  {
      echo "> {$question}\n";
      $messages[] = UserMessageParam::with(content: $question);
      send($client, $messages);
  }

  ask(
      $client,
      $messages,
      'Will product MUG-7 sell out before a reorder lands?',
  );
  ```

  ```ruby Ruby
  CLIENT = Anthropic::Client.new

  GET_RECORD = {
    name: "get_record",
    description: "Get a product or supplier record by ID.",
    input_schema: {
      type: "object",
      properties: {id: {type: "string"}},
      required: ["id"]
    }
  }

  SYSTEM = "After each tool result, reflect on what it shows and " \
    "plan your next step before you act."

  def send_request(messages)
    response = CLIENT.messages.create(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 16_000,
      thinking: {type: :adaptive, display: :summarized},
      system_: SYSTEM,
      tools: [GET_RECORD],
      messages: messages
    )
    response.content.each do |block|
      case block
      when Anthropic::Models::ThinkingBlock
        puts "[thinking] #{block.thinking}" unless block.thinking.empty?
      when Anthropic::Models::ToolUseBlock
        puts "[tool_use] #{block.input[:id]}"
      when Anthropic::Models::TextBlock
        puts "[text] #{block.text}"
      end
    end
    response
  end

  def ask(messages, question)
    puts "> #{question}"
    messages << {role: "user", content: question}
    send_request(messages)
  end

  messages = []
  ask(messages, "Will product MUG-7 sell out before a reorder lands?")
  ```

  ```rust Rust
  // cargo add anthropic schemars serde \
  //   --features anthropic/schemars,serde/derive
  // ...
  #[derive(Deserialize, JsonSchema)]
  struct GetRecord {
      id: String,
  }

  const SYSTEM: &str = "After each tool result, reflect on what it shows \
      and plan your next step before you act.";

  async fn send(client: &Client, params: &MessageCreateParams) -> anthropic::Result<Message> {
      let response = client.messages().create(params).await?;
      for block in &response.content {
          match block {
              ContentBlock::Thinking(block) if !block.thinking.is_empty() => {
                  println!("[thinking] {}", block.thinking)
              }
              ContentBlock::ToolUse(block) => {
                  let GetRecord { id } = block.parse_input()?;
                  println!("[tool_use] {id}")
              }
              ContentBlock::Text(block) => {
                  println!("[text] {}", block.text)
              }
              _ => {}
          }
      }
      Ok(response)
  }

  async fn ask(
      client: &Client,
      params: &mut MessageCreateParams,
      question: &str,
  ) -> anthropic::Result<()> {
      println!("> {question}");
      params.messages.push(MessageParam::user(question));
      send(client, params).await?;
      Ok(())
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let tool = Tool::for_type::<GetRecord>("get_record")
          .description("Get a product or supplier record by ID.");
      let thinking = ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized);

      // Params berisi pesan-pesan dari percakapan
      let mut params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(16_000)
          .messages([])
          .thinking(thinking)
          .system(SYSTEM)
          .add_tool(tool)
          .build();

      ask(
          &client,
          &mut params,
          "Will product MUG-7 sell out before a reorder lands?",
      )
      .await?;
      Ok(())
  }
  ```
</CodeGroup>

```text Output wrap
> Will product MUG-7 sell out before a reorder lands?
[thinking] I need the stock and sales for MUG-7 first.
[text] I'll start with the product record.
[tool_use] MUG-7
```

Respons berakhir dengan panggilan alat dan tidak memiliki jawaban. Blok pemikiran muncul lebih dulu, jika ada. Claude dapat melewatkannya ketika langkah berikutnya sudah jelas. Catatan sebelum panggilan dicetak sebagai teks, atau sebagai pemikiran jika merupakan [pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates).

## Kembalikan hasil alat bersama pemikiran

Program berhenti pada panggilan pertama. Tambahkan loop yang menjalankan setiap panggilan dan mengembalikan hasilnya. Sebelum hasilnya, tambahkan seluruh respons ke `messages`, agar blok pemikirannya dikirim kembali tanpa perubahan.

<CodeGroup exclude="shell">
  ```python Python
  client = anthropic.Anthropic()

  RECORDS = {
      "MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
      "MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
      "SUP-2": "lead time: 4 weeks, minimum order: 200 units",
  }

  get_record: ToolParam = {
      "name": "get_record",
      "description": "Get a product or supplier record by ID.",
      "input_schema": {
          "type": "object",
          "properties": {"id": {"type": "string"}},
          "required": ["id"],
      },
  }

  SYSTEM = (
      "After each tool result, reflect on what it shows and "
      "plan your next step before you act."
  )

  messages: list[MessageParam] = []


  def send() -> Message:
      response = client.messages.create(
          model="claude-opus-5-6",
          max_tokens=16000,
          thinking={"type": "adaptive", "display": "summarized"},
          system=SYSTEM,
          tools=[get_record],
          messages=messages,
      )
      for block in response.content:
          match block.type:
              case "thinking" if block.thinking:
                  print(f"[thinking] {block.thinking}")
              case "tool_use":
                  print(f"[tool_use] {block.input['id']}")
              case "text":
                  print(f"[text] {block.text}")
      return response


  def ask(question: str) -> None:
      print(f"> {question}")
      messages.append({"role": "user", "content": question})
      while True:
          response = send()
          # Kirim kembali respons secara utuh, termasuk blok thinking
          messages.append({"role": "assistant", "content": response.content})
          if response.stop_reason != "tool_use":
              break
          results: list[ToolResultBlockParam] = [
              {
                  "type": "tool_result",
                  "tool_use_id": block.id,
                  "content": RECORDS.get(str(block.input["id"]), "Not found"),
              }
              for block in response.content
              if block.type == "tool_use"
          ]
          messages.append({"role": "user", "content": results})


  ask("Will product MUG-7 sell out before a reorder lands?")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const records: Record<string, string> = {
    "MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
    "MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
    "SUP-2": "lead time: 4 weeks, minimum order: 200 units"
  };

  const getRecord: Anthropic.Tool = {
    name: "get_record",
    description: "Get a product or supplier record by ID.",
    input_schema: {
      type: "object",
      properties: { id: { type: "string" } },
      required: ["id"]
    }
  };

  const system =
    "After each tool result, reflect on what it shows and " +
    "plan your next step before you act.";

  const messages: Anthropic.MessageParam[] = [];

  async function send(): Promise<Anthropic.Message> {
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 16000,
      thinking: { type: "adaptive", display: "summarized" },
      system,
      tools: [getRecord],
      messages
    });
    for (const block of response.content) {
      switch (block.type) {
        case "thinking":
          if (block.thinking) {
            console.log(`[thinking] ${block.thinking}`);
          }
          break;
        case "tool_use":
          console.log(`[tool_use] ${(block.input as { id: string }).id}`);
          break;
        case "text":
          console.log(`[text] ${block.text}`);
          break;
      }
    }
    return response;
  }

  async function ask(question: string): Promise<void> {
    console.log(`> ${question}`);
    messages.push({ role: "user", content: question });
    while (true) {
      const response = await send();
      // Kirim kembali respons secara utuh, termasuk blok thinking
      messages.push({ role: "assistant", content: response.content });
      if (response.stop_reason !== "tool_use") {
        break;
      }
      const results: Anthropic.ToolResultBlockParam[] = [];
      for (const block of response.content) {
        if (block.type !== "tool_use") {
          continue;
        }
        const { id } = block.input as { id: string };
        results.push({
          type: "tool_result",
          tool_use_id: block.id,
          content: records[id] ?? "Not found"
        });
      }
      messages.push({ role: "user", content: results });
    }
  }

  await ask("Will product MUG-7 sell out before a reorder lands?");
  ```

  ```csharp C#
  AnthropicClient client = new();

  var records = new Dictionary<string, string>
  {
      ["MUG-7"] = "stock: 140, weekly sales: 45, supplier: SUP-2",
      ["MUG-9"] = "stock: 300, weekly sales: 30, supplier: SUP-2",
      ["SUP-2"] = "lead time: 4 weeks, minimum order: 200 units",
  };

  var getRecord = new Tool
  {
      Name = "get_record",
      Description = "Get a product or supplier record by ID.",
      InputSchema = new InputSchema
      {
          Properties = new Dictionary<string, JsonElement>
          {
              ["id"] = JsonSerializer.SerializeToElement(
                  new { type = "string" }),
          },
          Required = ["id"],
      },
  };

  const string SystemPrompt =
      "After each tool result, reflect on what it shows and "
      + "plan your next step before you act.";

  List<MessageParam> messages = [];

  async Task<Message> Send()
  {
      var response = await client.Messages.Create(new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 16000,
          Thinking = new ThinkingConfigAdaptive
          {
              Display = Display.Summarized,
          },
          System = SystemPrompt,
          Tools = [getRecord],
          Messages = messages,
      });
      foreach (var block in response.Content)
      {
          if (block.TryPickThinking(out var thinking)
              && thinking.Thinking != "")
              Console.WriteLine($"[thinking] {thinking.Thinking}");
          else if (block.TryPickToolUse(out var toolUse))
              Console.WriteLine($"[tool_use] {toolUse.Input["id"]}");
          else if (block.TryPickText(out var text))
              Console.WriteLine($"[text] {text.Text}");
      }
      return response;
  }

  async Task Ask(string question)
  {
      Console.WriteLine($"> {question}");
      messages.Add(new UserMessageParam { Content = question });
      while (true)
      {
          var response = await Send();
          // Kirim kembali respons secara utuh, termasuk blok thinking
          messages.Add(new AssistantMessageParam
          {
              Content = response.Content
                  .Select(block => new ContentBlockParam(block.Json))
                  .ToList(),
          });
          if (response.StopReason != StopReason.ToolUse) break;
          List<ContentBlockParam> results = [];
          foreach (var block in response.Content)
          {
              if (!block.TryPickToolUse(out var toolUse)) continue;
              var id = toolUse.Input["id"].ToString();
              results.Add(new ToolResultBlockParam(toolUse.ID)
              {
                  Content = records.GetValueOrDefault(id, "Not found"),
              });
          }
          messages.Add(new UserMessageParam { Content = results });
      }
  }

  await Ask("Will product MUG-7 sell out before a reorder lands?");
  ```

  ```go Go
  var client = anthropic.NewClient()

  var records = map[string]string{
  	"MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
  	"MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
  	"SUP-2": "lead time: 4 weeks, minimum order: 200 units",
  }

  var getRecord = anthropic.ToolParam{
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
  }

  const systemPrompt = "After each tool result, reflect on what it shows " +
  	"and plan your next step before you act."

  var messages []anthropic.MessageParam

  func recordID(toolUse anthropic.ToolUseBlock) string {
  	var input struct {
  		ID string `json:"id"`
  	}
  	if err := json.Unmarshal(toolUse.Input, &input); err != nil {
  		log.Fatal(err)
  	}
  	return input.ID
  }

  func send() *anthropic.Message {
  	ctx := context.Background()
  	adaptive := &anthropic.ThinkingConfigAdaptiveParam{
  		Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
  	}
  	response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 16000,
  		Thinking: anthropic.ThinkingConfigParamUnion{
  			OfAdaptive: adaptive,
  		},
  		System:   []anthropic.TextBlockParam{{Text: systemPrompt}},
  		Tools:    []anthropic.ToolUnionParam{{OfTool: &getRecord}},
  		Messages: messages,
  	})
  	if err != nil {
  		log.Fatal(err)
  	}
  	for _, block := range response.Content {
  		switch block := block.AsAny().(type) {
  		case anthropic.ThinkingBlock:
  			if block.Thinking != "" {
  				fmt.Println("[thinking]", block.Thinking)
  			}
  		case anthropic.ToolUseBlock:
  			fmt.Println("[tool_use]", recordID(block))
  		case anthropic.TextBlock:
  			fmt.Println("[text]", block.Text)
  		}
  	}
  	return response
  }

  func ask(question string) {
  	fmt.Println(">", question)
  	messages = append(
  		messages,
  		anthropic.NewUserMessage(anthropic.NewTextBlock(question)),
  	)
  	for {
  		response := send()
  		// Kirim kembali respons secara utuh, termasuk blok thinking
  		messages = append(messages, response.ToParam())
  		if response.StopReason != anthropic.StopReasonToolUse {
  			break
  		}
  		var results []anthropic.ContentBlockParamUnion
  		for _, block := range response.Content {
  			if toolUse, ok := block.AsAny().(anthropic.ToolUseBlock); ok {
  				record, found := records[recordID(toolUse)]
  				if !found {
  					record = "Not found"
  				}
  				results = append(results, anthropic.NewToolResultBlock(
  					toolUse.ID, record, false,
  				))
  			}
  		}
  		messages = append(messages, anthropic.NewUserMessage(results...))
  	}
  }

  func main() {
  	ask("Will product MUG-7 sell out before a reorder lands?")
  }
  ```

  ```java Java
  final AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  final Map<String, String> records = Map.of(
      "MUG-7", "stock: 140, weekly sales: 45, supplier: SUP-2",
      "MUG-9", "stock: 300, weekly sales: 30, supplier: SUP-2",
      "SUP-2", "lead time: 4 weeks, minimum order: 200 units");

  final Tool getRecord = Tool.builder()
      .name("get_record")
      .description("Get a product or supplier record by ID.")
      .inputSchema(Tool.InputSchema.builder()
          .properties(
              JsonValue.from(Map.of("id", Map.of("type", "string"))))
          .required(List.of("id"))
          .build())
      .build();

  // Builder menyimpan pesan-pesan dalam percakapan
  final MessageCreateParams.Builder params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder()
          .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
          .build())
      .system("After each tool result, reflect on what it shows and "
          + "plan your next step before you act.")
      .addTool(getRecord);

  String recordId(ToolUseBlock toolUse) {
      return String.valueOf(toolUse._input().convert(Map.class).get("id"));
  }

  Message send() {
      Message response = client.messages().create(params.build());
      for (var block : response.content()) {
          block.thinking()
              .filter(thinking -> !thinking.thinking().isEmpty())
              .ifPresent(thinking ->
                  IO.println("[thinking] " + thinking.thinking()));
          block.toolUse()
              .ifPresent(call -> IO.println("[tool_use] " + recordId(call)));
          block.text()
              .ifPresent(text -> IO.println("[text] " + text.text()));
      }
      return response;
  }

  void ask(String question) {
      IO.println("> " + question);
      params.addUserMessage(question);
      while (true) {
          Message response = send();
          // Kirim kembali respons secara utuh, termasuk blok thinking
          params.addMessage(response);
          if (!StopReason.TOOL_USE.equals(
                  response.stopReason().orElse(null))) {
              break;
          }
          List<ContentBlockParam> results = new ArrayList<>();
          for (var block : response.content()) {
              block.toolUse().ifPresent(toolUse -> results.add(
                  ContentBlockParam.ofToolResult(
                      ToolResultBlockParam.builder()
                          .toolUseId(toolUse.id())
                          .content(records.getOrDefault(
                              recordId(toolUse), "Not found"))
                          .build())));
          }
          params.addUserMessageOfContentBlockParams(results);
      }
  }

  void main() {
      ask("Will product MUG-7 sell out before a reorder lands?");
  }
  ```

  ```php PHP
  $client = new Client();

  const RECORDS = [
      'MUG-7' => 'stock: 140, weekly sales: 45, supplier: SUP-2',
      'MUG-9' => 'stock: 300, weekly sales: 30, supplier: SUP-2',
      'SUP-2' => 'lead time: 4 weeks, minimum order: 200 units',
  ];

  const GET_RECORD = [
      'name' => 'get_record',
      'description' => 'Get a product or supplier record by ID.',
      'inputSchema' => [
          'type' => 'object',
          'properties' => ['id' => ['type' => 'string']],
          'required' => ['id'],
      ],
  ];

  const SYSTEM = 'After each tool result, reflect on what it shows and '
      . 'plan your next step before you act.';

  $messages = [];

  /** @param list<UserMessageParam|AssistantMessageParam> $messages */
  function send(Client $client, array $messages): Message
  {
      $response = $client->messages->create(
          model: Model::CLAUDE_OPUS_5_6,
          maxTokens: 16000,
          thinking: ['type' => 'adaptive', 'display' => 'summarized'],
          system: SYSTEM,
          tools: [GET_RECORD],
          messages: $messages,
      );
      foreach ($response->content as $block) {
          switch (true) {
              case $block instanceof \Anthropic\Messages\ThinkingBlock:
                  if ($block->thinking !== '') {
                      echo "[thinking] {$block->thinking}\n";
                  }
                  break;
              case $block instanceof \Anthropic\Messages\ToolUseBlock:
                  /** @var array{id: string} $input */
                  $input = $block->input;
                  echo "[tool_use] {$input['id']}\n";
                  break;
              case $block instanceof \Anthropic\Messages\TextBlock:
                  echo "[text] {$block->text}\n";
                  break;
          }
      }

      return $response;
  }

  /** @param list<UserMessageParam|AssistantMessageParam> $messages */
  function ask(Client $client, array &$messages, string $question): void
  {
      echo "> {$question}\n";
      $messages[] = UserMessageParam::with(content: $question);
      while (true) {
          $response = send($client, $messages);
          // Kirim kembali respons secara utuh, termasuk blok thinking
          $messages[] = AssistantMessageParam::fromArray([
              'content' => $response->content,
          ]);
          if ($response->stopReason !== 'tool_use') {
              break;
          }
          $results = [];
          foreach ($response->content as $block) {
              if ($block instanceof \Anthropic\Messages\ToolUseBlock) {
                  /** @var array{id: string} $input */
                  $input = $block->input;
                  $results[] = ToolResultBlockParam::with(
                      toolUseID: $block->id,
                      content: RECORDS[$input['id']] ?? 'Not found',
                  );
              }
          }
          $messages[] = UserMessageParam::with(content: $results);
      }
  }

  ask(
      $client,
      $messages,
      'Will product MUG-7 sell out before a reorder lands?',
  );
  ```

  ```ruby Ruby
  CLIENT = Anthropic::Client.new

  RECORDS = {
    "MUG-7" => "stock: 140, weekly sales: 45, supplier: SUP-2",
    "MUG-9" => "stock: 300, weekly sales: 30, supplier: SUP-2",
    "SUP-2" => "lead time: 4 weeks, minimum order: 200 units"
  }

  GET_RECORD = {
    name: "get_record",
    description: "Get a product or supplier record by ID.",
    input_schema: {
      type: "object",
      properties: {id: {type: "string"}},
      required: ["id"]
    }
  }

  SYSTEM = "After each tool result, reflect on what it shows and " \
    "plan your next step before you act."

  def send_request(messages)
    response = CLIENT.messages.create(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 16_000,
      thinking: {type: :adaptive, display: :summarized},
      system_: SYSTEM,
      tools: [GET_RECORD],
      messages: messages
    )
    response.content.each do |block|
      case block
      when Anthropic::Models::ThinkingBlock
        puts "[thinking] #{block.thinking}" unless block.thinking.empty?
      when Anthropic::Models::ToolUseBlock
        puts "[tool_use] #{block.input[:id]}"
      when Anthropic::Models::TextBlock
        puts "[text] #{block.text}"
      end
    end
    response
  end

  def ask(messages, question)
    puts "> #{question}"
    messages << {role: "user", content: question}
    loop do
      response = send_request(messages)
      # Kirim kembali respons secara utuh, termasuk blok thinking
      messages << {role: "assistant", content: response.content}
      break unless response.stop_reason == :tool_use

      calls = response.content.grep(Anthropic::Models::ToolUseBlock)
      results = calls.map do |block|
        {
          type: "tool_result",
          tool_use_id: block.id,
          content: RECORDS.fetch(block.input[:id], "Not found")
        }
      end
      messages << {role: "user", content: results}
    end
  end

  messages = []
  ask(messages, "Will product MUG-7 sell out before a reorder lands?")
  ```

  ```rust Rust
  // cargo add anthropic schemars serde \
  //   --features anthropic/schemars,serde/derive
  // ...
  #[derive(Deserialize, JsonSchema)]
  struct GetRecord {
      id: String,
  }

  const SYSTEM: &str = "After each tool result, reflect on what it shows \
      and plan your next step before you act.";

  fn get_record(id: &str) -> &'static str {
      match id {
          "MUG-7" => "stock: 140, weekly sales: 45, supplier: SUP-2",
          "MUG-9" => "stock: 300, weekly sales: 30, supplier: SUP-2",
          "SUP-2" => "lead time: 4 weeks, minimum order: 200 units",
          _ => "Not found",
      }
  }

  async fn send(client: &Client, params: &MessageCreateParams) -> anthropic::Result<Message> {
      let response = client.messages().create(params).await?;
      for block in &response.content {
          match block {
              ContentBlock::Thinking(block) if !block.thinking.is_empty() => {
                  println!("[thinking] {}", block.thinking)
              }
              ContentBlock::ToolUse(block) => {
                  let GetRecord { id } = block.parse_input()?;
                  println!("[tool_use] {id}")
              }
              ContentBlock::Text(block) => {
                  println!("[text] {}", block.text)
              }
              _ => {}
          }
      }
      Ok(response)
  }

  async fn ask(
      client: &Client,
      params: &mut MessageCreateParams,
      question: &str,
  ) -> anthropic::Result<()> {
      println!("> {question}");
      params.messages.push(MessageParam::user(question));
      loop {
          let response = send(client, params).await?;
          // Kirim kembali respons secara utuh, termasuk blok thinking
          params.messages.push(response.clone().into());
          if response.stop_reason != Some(StopReason::ToolUse) {
              break;
          }
          let tool_results: Vec<_> = response
              .tool_uses()
              .map(|call| match call.parse_input::<GetRecord>() {
                  Ok(input) => call.result(get_record(&input.id)),
                  Err(error) => call.error_result(error.to_string()),
              })
              .collect();
          params.messages.push(MessageParam::user(tool_results));
      }
      Ok(())
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let tool = Tool::for_type::<GetRecord>("get_record")
          .description("Get a product or supplier record by ID.");
      let thinking = ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized);

      // Params menyimpan pesan-pesan dari percakapan
      let mut params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(16_000)
          .messages([])
          .thinking(thinking)
          .system(SYSTEM)
          .add_tool(tool)
          .build();

      ask(
          &client,
          &mut params,
          "Will product MUG-7 sell out before a reorder lands?",
      )
      .await?;
      Ok(())
  }
  ```
</CodeGroup>

```text Output wrap
> Will product MUG-7 sell out before a reorder lands?
[thinking] I need the stock and sales for MUG-7 first.
[text] I'll start with the product record.
[tool_use] MUG-7
[thinking] 140 units at 45 a week is about 3 weeks. I need the lead time for SUP-2.
[text] Stock covers about 3 weeks. Next, I'll check the supplier.
[tool_use] SUP-2
[thinking] The lead time is 4 weeks, so there's a gap of about 1 week.
[text] Yes. MUG-7 sells out in about 3 weeks, and a reorder takes 4.
```

Ketiga permintaan tersebut adalah satu giliran asisten. Claude berpikir lagi setelah setiap hasil, yang merupakan [pemikiran berselang](https://platform.claude.com/docs/id/build-with-claude/thinking/interleaved). Jika loop mengedit atau membangun ulang blok pemikiran, API akan mengembalikan error 400. [Pemikiran dengan penggunaan alat](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/tool-use) berisi aturannya.

## Ajukan pertanyaan lanjutan

Agen menjawab satu pertanyaan. Ajukan pertanyaan kedua dengan `messages` yang sama. Riwayat sudah menyimpan pemikiran sebelumnya, jadi tidak ada hal lain yang berubah.

<CodeGroup exclude="shell">
  ```python Python
  client = anthropic.Anthropic()

  RECORDS = {
      "MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
      "MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
      "SUP-2": "lead time: 4 weeks, minimum order: 200 units",
  }

  get_record: ToolParam = {
      "name": "get_record",
      "description": "Get a product or supplier record by ID.",
      "input_schema": {
          "type": "object",
          "properties": {"id": {"type": "string"}},
          "required": ["id"],
      },
  }

  SYSTEM = (
      "After each tool result, reflect on what it shows and "
      "plan your next step before you act."
  )

  messages: list[MessageParam] = []


  def send() -> Message:
      response = client.messages.create(
          model="claude-opus-5-6",
          max_tokens=16000,
          thinking={"type": "adaptive", "display": "summarized"},
          system=SYSTEM,
          tools=[get_record],
          messages=messages,
      )
      for block in response.content:
          match block.type:
              case "thinking" if block.thinking:
                  print(f"[thinking] {block.thinking}")
              case "tool_use":
                  print(f"[tool_use] {block.input['id']}")
              case "text":
                  print(f"[text] {block.text}")
      return response


  def ask(question: str) -> None:
      print(f"> {question}")
      messages.append({"role": "user", "content": question})
      while True:
          response = send()
          # Kirim kembali respons secara utuh, termasuk blok thinking
          messages.append({"role": "assistant", "content": response.content})
          if response.stop_reason != "tool_use":
              break
          results: list[ToolResultBlockParam] = [
              {
                  "type": "tool_result",
                  "tool_use_id": block.id,
                  "content": RECORDS.get(str(block.input["id"]), "Not found"),
              }
              for block in response.content
              if block.type == "tool_use"
          ]
          messages.append({"role": "user", "content": results})


  ask("Will product MUG-7 sell out before a reorder lands?")
  ask("How about MUG-9? Can both share one order?")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const records: Record<string, string> = {
    "MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
    "MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
    "SUP-2": "lead time: 4 weeks, minimum order: 200 units"
  };

  const getRecord: Anthropic.Tool = {
    name: "get_record",
    description: "Get a product or supplier record by ID.",
    input_schema: {
      type: "object",
      properties: { id: { type: "string" } },
      required: ["id"]
    }
  };

  const system =
    "After each tool result, reflect on what it shows and " +
    "plan your next step before you act.";

  const messages: Anthropic.MessageParam[] = [];

  async function send(): Promise<Anthropic.Message> {
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 16000,
      thinking: { type: "adaptive", display: "summarized" },
      system,
      tools: [getRecord],
      messages
    });
    for (const block of response.content) {
      switch (block.type) {
        case "thinking":
          if (block.thinking) {
            console.log(`[thinking] ${block.thinking}`);
          }
          break;
        case "tool_use":
          console.log(`[tool_use] ${(block.input as { id: string }).id}`);
          break;
        case "text":
          console.log(`[text] ${block.text}`);
          break;
      }
    }
    return response;
  }

  async function ask(question: string): Promise<void> {
    console.log(`> ${question}`);
    messages.push({ role: "user", content: question });
    while (true) {
      const response = await send();
      // Kirim kembali respons secara utuh, termasuk blok thinking
      messages.push({ role: "assistant", content: response.content });
      if (response.stop_reason !== "tool_use") {
        break;
      }
      const results: Anthropic.ToolResultBlockParam[] = [];
      for (const block of response.content) {
        if (block.type !== "tool_use") {
          continue;
        }
        const { id } = block.input as { id: string };
        results.push({
          type: "tool_result",
          tool_use_id: block.id,
          content: records[id] ?? "Not found"
        });
      }
      messages.push({ role: "user", content: results });
    }
  }

  await ask("Will product MUG-7 sell out before a reorder lands?");
  await ask("How about MUG-9? Can both share one order?");
  ```

  ```csharp C#
  AnthropicClient client = new();

  var records = new Dictionary<string, string>
  {
      ["MUG-7"] = "stock: 140, weekly sales: 45, supplier: SUP-2",
      ["MUG-9"] = "stock: 300, weekly sales: 30, supplier: SUP-2",
      ["SUP-2"] = "lead time: 4 weeks, minimum order: 200 units",
  };

  var getRecord = new Tool
  {
      Name = "get_record",
      Description = "Get a product or supplier record by ID.",
      InputSchema = new InputSchema
      {
          Properties = new Dictionary<string, JsonElement>
          {
              ["id"] = JsonSerializer.SerializeToElement(
                  new { type = "string" }),
          },
          Required = ["id"],
      },
  };

  const string SystemPrompt =
      "After each tool result, reflect on what it shows and "
      + "plan your next step before you act.";

  List<MessageParam> messages = [];

  async Task<Message> Send()
  {
      var response = await client.Messages.Create(new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 16000,
          Thinking = new ThinkingConfigAdaptive
          {
              Display = Display.Summarized,
          },
          System = SystemPrompt,
          Tools = [getRecord],
          Messages = messages,
      });
      foreach (var block in response.Content)
      {
          if (block.TryPickThinking(out var thinking)
              && thinking.Thinking != "")
              Console.WriteLine($"[thinking] {thinking.Thinking}");
          else if (block.TryPickToolUse(out var toolUse))
              Console.WriteLine($"[tool_use] {toolUse.Input["id"]}");
          else if (block.TryPickText(out var text))
              Console.WriteLine($"[text] {text.Text}");
      }
      return response;
  }

  async Task Ask(string question)
  {
      Console.WriteLine($"> {question}");
      messages.Add(new UserMessageParam { Content = question });
      while (true)
      {
          var response = await Send();
          // Kirim kembali respons secara utuh, termasuk blok thinking
          messages.Add(new AssistantMessageParam
          {
              Content = response.Content
                  .Select(block => new ContentBlockParam(block.Json))
                  .ToList(),
          });
          if (response.StopReason != StopReason.ToolUse) break;
          List<ContentBlockParam> results = [];
          foreach (var block in response.Content)
          {
              if (!block.TryPickToolUse(out var toolUse)) continue;
              var id = toolUse.Input["id"].ToString();
              results.Add(new ToolResultBlockParam(toolUse.ID)
              {
                  Content = records.GetValueOrDefault(id, "Not found"),
              });
          }
          messages.Add(new UserMessageParam { Content = results });
      }
  }

  await Ask("Will product MUG-7 sell out before a reorder lands?");
  await Ask("How about MUG-9? Can both share one order?");
  ```

  ```go Go
  var client = anthropic.NewClient()

  var records = map[string]string{
  	"MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
  	"MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
  	"SUP-2": "lead time: 4 weeks, minimum order: 200 units",
  }

  var getRecord = anthropic.ToolParam{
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
  }

  const systemPrompt = "After each tool result, reflect on what it shows " +
  	"and plan your next step before you act."

  var messages []anthropic.MessageParam

  func recordID(toolUse anthropic.ToolUseBlock) string {
  	var input struct {
  		ID string `json:"id"`
  	}
  	if err := json.Unmarshal(toolUse.Input, &input); err != nil {
  		log.Fatal(err)
  	}
  	return input.ID
  }

  func send() *anthropic.Message {
  	ctx := context.Background()
  	adaptive := &anthropic.ThinkingConfigAdaptiveParam{
  		Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
  	}
  	response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 16000,
  		Thinking: anthropic.ThinkingConfigParamUnion{
  			OfAdaptive: adaptive,
  		},
  		System:   []anthropic.TextBlockParam{{Text: systemPrompt}},
  		Tools:    []anthropic.ToolUnionParam{{OfTool: &getRecord}},
  		Messages: messages,
  	})
  	if err != nil {
  		log.Fatal(err)
  	}
  	for _, block := range response.Content {
  		switch block := block.AsAny().(type) {
  		case anthropic.ThinkingBlock:
  			if block.Thinking != "" {
  				fmt.Println("[thinking]", block.Thinking)
  			}
  		case anthropic.ToolUseBlock:
  			fmt.Println("[tool_use]", recordID(block))
  		case anthropic.TextBlock:
  			fmt.Println("[text]", block.Text)
  		}
  	}
  	return response
  }

  func ask(question string) {
  	fmt.Println(">", question)
  	messages = append(
  		messages,
  		anthropic.NewUserMessage(anthropic.NewTextBlock(question)),
  	)
  	for {
  		response := send()
  		// Kirim kembali respons secara utuh, termasuk blok thinking
  		messages = append(messages, response.ToParam())
  		if response.StopReason != anthropic.StopReasonToolUse {
  			break
  		}
  		var results []anthropic.ContentBlockParamUnion
  		for _, block := range response.Content {
  			if toolUse, ok := block.AsAny().(anthropic.ToolUseBlock); ok {
  				record, found := records[recordID(toolUse)]
  				if !found {
  					record = "Not found"
  				}
  				results = append(results, anthropic.NewToolResultBlock(
  					toolUse.ID, record, false,
  				))
  			}
  		}
  		messages = append(messages, anthropic.NewUserMessage(results...))
  	}
  }

  func main() {
  	ask("Will product MUG-7 sell out before a reorder lands?")
  	ask("How about MUG-9? Can both share one order?")
  }
  ```

  ```java Java
  final AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  final Map<String, String> records = Map.of(
      "MUG-7", "stock: 140, weekly sales: 45, supplier: SUP-2",
      "MUG-9", "stock: 300, weekly sales: 30, supplier: SUP-2",
      "SUP-2", "lead time: 4 weeks, minimum order: 200 units");

  final Tool getRecord = Tool.builder()
      .name("get_record")
      .description("Get a product or supplier record by ID.")
      .inputSchema(Tool.InputSchema.builder()
          .properties(
              JsonValue.from(Map.of("id", Map.of("type", "string"))))
          .required(List.of("id"))
          .build())
      .build();

  // Builder menyimpan pesan-pesan dari percakapan
  final MessageCreateParams.Builder params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder()
          .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
          .build())
      .system("After each tool result, reflect on what it shows and "
          + "plan your next step before you act.")
      .addTool(getRecord);

  String recordId(ToolUseBlock toolUse) {
      return String.valueOf(toolUse._input().convert(Map.class).get("id"));
  }

  Message send() {
      Message response = client.messages().create(params.build());
      for (var block : response.content()) {
          block.thinking()
              .filter(thinking -> !thinking.thinking().isEmpty())
              .ifPresent(thinking ->
                  IO.println("[thinking] " + thinking.thinking()));
          block.toolUse()
              .ifPresent(call -> IO.println("[tool_use] " + recordId(call)));
          block.text()
              .ifPresent(text -> IO.println("[text] " + text.text()));
      }
      return response;
  }

  void ask(String question) {
      IO.println("> " + question);
      params.addUserMessage(question);
      while (true) {
          Message response = send();
          // Kirim kembali respons secara utuh, termasuk blok thinking
          params.addMessage(response);
          if (!StopReason.TOOL_USE.equals(
                  response.stopReason().orElse(null))) {
              break;
          }
          List<ContentBlockParam> results = new ArrayList<>();
          for (var block : response.content()) {
              block.toolUse().ifPresent(toolUse -> results.add(
                  ContentBlockParam.ofToolResult(
                      ToolResultBlockParam.builder()
                          .toolUseId(toolUse.id())
                          .content(records.getOrDefault(
                              recordId(toolUse), "Not found"))
                          .build())));
          }
          params.addUserMessageOfContentBlockParams(results);
      }
  }

  void main() {
      ask("Will product MUG-7 sell out before a reorder lands?");
      ask("How about MUG-9? Can both share one order?");
  }
  ```

  ```php PHP
  $client = new Client();

  const RECORDS = [
      'MUG-7' => 'stock: 140, weekly sales: 45, supplier: SUP-2',
      'MUG-9' => 'stock: 300, weekly sales: 30, supplier: SUP-2',
      'SUP-2' => 'lead time: 4 weeks, minimum order: 200 units',
  ];

  const GET_RECORD = [
      'name' => 'get_record',
      'description' => 'Get a product or supplier record by ID.',
      'inputSchema' => [
          'type' => 'object',
          'properties' => ['id' => ['type' => 'string']],
          'required' => ['id'],
      ],
  ];

  const SYSTEM = 'After each tool result, reflect on what it shows and '
      . 'plan your next step before you act.';

  $messages = [];

  /** @param list<UserMessageParam|AssistantMessageParam> $messages */
  function send(Client $client, array $messages): Message
  {
      $response = $client->messages->create(
          model: Model::CLAUDE_OPUS_5_6,
          maxTokens: 16000,
          thinking: ['type' => 'adaptive', 'display' => 'summarized'],
          system: SYSTEM,
          tools: [GET_RECORD],
          messages: $messages,
      );
      foreach ($response->content as $block) {
          switch (true) {
              case $block instanceof \Anthropic\Messages\ThinkingBlock:
                  if ($block->thinking !== '') {
                      echo "[thinking] {$block->thinking}\n";
                  }
                  break;
              case $block instanceof \Anthropic\Messages\ToolUseBlock:
                  /** @var array{id: string} $input */
                  $input = $block->input;
                  echo "[tool_use] {$input['id']}\n";
                  break;
              case $block instanceof \Anthropic\Messages\TextBlock:
                  echo "[text] {$block->text}\n";
                  break;
          }
      }

      return $response;
  }

  /** @param list<UserMessageParam|AssistantMessageParam> $messages */
  function ask(Client $client, array &$messages, string $question): void
  {
      echo "> {$question}\n";
      $messages[] = UserMessageParam::with(content: $question);
      while (true) {
          $response = send($client, $messages);
          // Kirim kembali respons secara utuh, termasuk blok thinking
          $messages[] = AssistantMessageParam::fromArray([
              'content' => $response->content,
          ]);
          if ($response->stopReason !== 'tool_use') {
              break;
          }
          $results = [];
          foreach ($response->content as $block) {
              if ($block instanceof \Anthropic\Messages\ToolUseBlock) {
                  /** @var array{id: string} $input */
                  $input = $block->input;
                  $results[] = ToolResultBlockParam::with(
                      toolUseID: $block->id,
                      content: RECORDS[$input['id']] ?? 'Not found',
                  );
              }
          }
          $messages[] = UserMessageParam::with(content: $results);
      }
  }

  ask(
      $client,
      $messages,
      'Will product MUG-7 sell out before a reorder lands?',
  );
  ask($client, $messages, 'How about MUG-9? Can both share one order?');
  ```

  ```ruby Ruby
  CLIENT = Anthropic::Client.new

  RECORDS = {
    "MUG-7" => "stock: 140, weekly sales: 45, supplier: SUP-2",
    "MUG-9" => "stock: 300, weekly sales: 30, supplier: SUP-2",
    "SUP-2" => "lead time: 4 weeks, minimum order: 200 units"
  }

  GET_RECORD = {
    name: "get_record",
    description: "Get a product or supplier record by ID.",
    input_schema: {
      type: "object",
      properties: {id: {type: "string"}},
      required: ["id"]
    }
  }

  SYSTEM = "After each tool result, reflect on what it shows and " \
    "plan your next step before you act."

  def send_request(messages)
    response = CLIENT.messages.create(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 16_000,
      thinking: {type: :adaptive, display: :summarized},
      system_: SYSTEM,
      tools: [GET_RECORD],
      messages: messages
    )
    response.content.each do |block|
      case block
      when Anthropic::Models::ThinkingBlock
        puts "[thinking] #{block.thinking}" unless block.thinking.empty?
      when Anthropic::Models::ToolUseBlock
        puts "[tool_use] #{block.input[:id]}"
      when Anthropic::Models::TextBlock
        puts "[text] #{block.text}"
      end
    end
    response
  end

  def ask(messages, question)
    puts "> #{question}"
    messages << {role: "user", content: question}
    loop do
      response = send_request(messages)
      # Kirim kembali respons secara utuh, termasuk blok thinking
      messages << {role: "assistant", content: response.content}
      break unless response.stop_reason == :tool_use

      calls = response.content.grep(Anthropic::Models::ToolUseBlock)
      results = calls.map do |block|
        {
          type: "tool_result",
          tool_use_id: block.id,
          content: RECORDS.fetch(block.input[:id], "Not found")
        }
      end
      messages << {role: "user", content: results}
    end
  end

  messages = []
  ask(messages, "Will product MUG-7 sell out before a reorder lands?")
  ask(messages, "How about MUG-9? Can both share one order?")
  ```

  ```rust Rust
  // cargo add anthropic schemars serde \
  //   --features anthropic/schemars,serde/derive
  // ...
  #[derive(Deserialize, JsonSchema)]
  struct GetRecord {
      id: String,
  }

  const SYSTEM: &str = "After each tool result, reflect on what it shows \
      and plan your next step before you act.";

  fn get_record(id: &str) -> &'static str {
      match id {
          "MUG-7" => "stock: 140, weekly sales: 45, supplier: SUP-2",
          "MUG-9" => "stock: 300, weekly sales: 30, supplier: SUP-2",
          "SUP-2" => "lead time: 4 weeks, minimum order: 200 units",
          _ => "Not found",
      }
  }

  async fn send(client: &Client, params: &MessageCreateParams) -> anthropic::Result<Message> {
      let response = client.messages().create(params).await?;
      for block in &response.content {
          match block {
              ContentBlock::Thinking(block) if !block.thinking.is_empty() => {
                  println!("[thinking] {}", block.thinking)
              }
              ContentBlock::ToolUse(block) => {
                  let GetRecord { id } = block.parse_input()?;
                  println!("[tool_use] {id}")
              }
              ContentBlock::Text(block) => {
                  println!("[text] {}", block.text)
              }
              _ => {}
          }
      }
      Ok(response)
  }

  async fn ask(
      client: &Client,
      params: &mut MessageCreateParams,
      question: &str,
  ) -> anthropic::Result<()> {
      println!("> {question}");
      params.messages.push(MessageParam::user(question));
      loop {
          let response = send(client, params).await?;
          // Kirim kembali respons secara utuh, termasuk blok thinking
          params.messages.push(response.clone().into());
          if response.stop_reason != Some(StopReason::ToolUse) {
              break;
          }
          let tool_results: Vec<_> = response
              .tool_uses()
              .map(|call| match call.parse_input::<GetRecord>() {
                  Ok(input) => call.result(get_record(&input.id)),
                  Err(error) => call.error_result(error.to_string()),
              })
              .collect();
          params.messages.push(MessageParam::user(tool_results));
      }
      Ok(())
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let tool = Tool::for_type::<GetRecord>("get_record")
          .description("Get a product or supplier record by ID.");
      let thinking = ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized);

      // Params menyimpan pesan-pesan dari percakapan
      let mut params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(16_000)
          .messages([])
          .thinking(thinking)
          .system(SYSTEM)
          .add_tool(tool)
          .build();

      ask(
          &client,
          &mut params,
          "Will product MUG-7 sell out before a reorder lands?",
      )
      .await?;
      ask(
          &client,
          &mut params,
          "How about MUG-9? Can both share one order?",
      )
      .await?;
      Ok(())
  }
  ```
</CodeGroup>

```text Output wrap
> Will product MUG-7 sell out before a reorder lands?
...
> How about MUG-9? Can both share one order?
[tool_use] MUG-9
[thinking] 300 units at 30 a week is 10 weeks. Both come from SUP-2, with a 200-unit minimum.
[text] MUG-9 has about 10 weeks of stock. Both come from SUP-2, so they can share an order.
```

Claude tidak mencari pemasok lagi, karena hasil tersebut ada di riwayat. Respons pertama pada giliran ini tidak memiliki blok pemikiran, dan loop menanganinya tanpa kasus khusus. Terus tambahkan ke riwayat dan jangan mengeditnya, karena [pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking) mengikat setiap blok dengan apa yang ada sebelumnya.

## Ukur pemikiran di setiap giliran

Ringkasan tidak menunjukkan biaya pemikiran. Jumlahkan token output dan token pemikiran di seluruh permintaan pada setiap giliran.

<CodeGroup exclude="shell">
  ```python Python
  client = anthropic.Anthropic()

  RECORDS = {
      "MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
      "MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
      "SUP-2": "lead time: 4 weeks, minimum order: 200 units",
  }

  get_record: ToolParam = {
      "name": "get_record",
      "description": "Get a product or supplier record by ID.",
      "input_schema": {
          "type": "object",
          "properties": {"id": {"type": "string"}},
          "required": ["id"],
      },
  }

  SYSTEM = (
      "After each tool result, reflect on what it shows and "
      "plan your next step before you act."
  )

  messages: list[MessageParam] = []


  def send() -> Message:
      response = client.messages.create(
          model="claude-opus-5-6",
          max_tokens=16000,
          thinking={"type": "adaptive", "display": "summarized"},
          system=SYSTEM,
          tools=[get_record],
          messages=messages,
      )
      for block in response.content:
          match block.type:
              case "thinking" if block.thinking:
                  print(f"[thinking] {block.thinking}")
              case "tool_use":
                  print(f"[tool_use] {block.input['id']}")
              case "text":
                  print(f"[text] {block.text}")
      return response


  def ask(question: str) -> None:
      print(f"> {question}")
      messages.append({"role": "user", "content": question})
      output = thinking = 0
      while True:
          response = send()
          output += response.usage.output_tokens
          if details := response.usage.output_tokens_details:
              thinking += details.thinking_tokens
          # Kirim kembali respons secara utuh, termasuk blok thinking
          messages.append({"role": "assistant", "content": response.content})
          if response.stop_reason != "tool_use":
              break
          results: list[ToolResultBlockParam] = [
              {
                  "type": "tool_result",
                  "tool_use_id": block.id,
                  "content": RECORDS.get(str(block.input["id"]), "Not found"),
              }
              for block in response.content
              if block.type == "tool_use"
          ]
          messages.append({"role": "user", "content": results})
      print(f"Turn: {output} output tokens, {thinking} for thinking")


  ask("Will product MUG-7 sell out before a reorder lands?")
  ask("How about MUG-9? Can both share one order?")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const records: Record<string, string> = {
    "MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
    "MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
    "SUP-2": "lead time: 4 weeks, minimum order: 200 units"
  };

  const getRecord: Anthropic.Tool = {
    name: "get_record",
    description: "Get a product or supplier record by ID.",
    input_schema: {
      type: "object",
      properties: { id: { type: "string" } },
      required: ["id"]
    }
  };

  const system =
    "After each tool result, reflect on what it shows and " +
    "plan your next step before you act.";

  const messages: Anthropic.MessageParam[] = [];

  async function send(): Promise<Anthropic.Message> {
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 16000,
      thinking: { type: "adaptive", display: "summarized" },
      system,
      tools: [getRecord],
      messages
    });
    for (const block of response.content) {
      switch (block.type) {
        case "thinking":
          if (block.thinking) {
            console.log(`[thinking] ${block.thinking}`);
          }
          break;
        case "tool_use":
          console.log(`[tool_use] ${(block.input as { id: string }).id}`);
          break;
        case "text":
          console.log(`[text] ${block.text}`);
          break;
      }
    }
    return response;
  }

  async function ask(question: string): Promise<void> {
    console.log(`> ${question}`);
    messages.push({ role: "user", content: question });
    let output = 0;
    let thinking = 0;
    while (true) {
      const response = await send();
      output += response.usage.output_tokens;
      thinking += response.usage.output_tokens_details?.thinking_tokens ?? 0;
      // Kirim kembali respons secara utuh, termasuk blok thinking
      messages.push({ role: "assistant", content: response.content });
      if (response.stop_reason !== "tool_use") {
        break;
      }
      const results: Anthropic.ToolResultBlockParam[] = [];
      for (const block of response.content) {
        if (block.type !== "tool_use") {
          continue;
        }
        const { id } = block.input as { id: string };
        results.push({
          type: "tool_result",
          tool_use_id: block.id,
          content: records[id] ?? "Not found"
        });
      }
      messages.push({ role: "user", content: results });
    }
    console.log(`Turn: ${output} output tokens, ${thinking} for thinking`);
  }

  await ask("Will product MUG-7 sell out before a reorder lands?");
  await ask("How about MUG-9? Can both share one order?");
  ```

  ```csharp C#
  AnthropicClient client = new();

  var records = new Dictionary<string, string>
  {
      ["MUG-7"] = "stock: 140, weekly sales: 45, supplier: SUP-2",
      ["MUG-9"] = "stock: 300, weekly sales: 30, supplier: SUP-2",
      ["SUP-2"] = "lead time: 4 weeks, minimum order: 200 units",
  };

  var getRecord = new Tool
  {
      Name = "get_record",
      Description = "Get a product or supplier record by ID.",
      InputSchema = new InputSchema
      {
          Properties = new Dictionary<string, JsonElement>
          {
              ["id"] = JsonSerializer.SerializeToElement(
                  new { type = "string" }),
          },
          Required = ["id"],
      },
  };

  const string SystemPrompt =
      "After each tool result, reflect on what it shows and "
      + "plan your next step before you act.";

  List<MessageParam> messages = [];

  async Task<Message> Send()
  {
      var response = await client.Messages.Create(new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 16000,
          Thinking = new ThinkingConfigAdaptive
          {
              Display = Display.Summarized,
          },
          System = SystemPrompt,
          Tools = [getRecord],
          Messages = messages,
      });
      foreach (var block in response.Content)
      {
          if (block.TryPickThinking(out var thinking)
              && thinking.Thinking != "")
              Console.WriteLine($"[thinking] {thinking.Thinking}");
          else if (block.TryPickToolUse(out var toolUse))
              Console.WriteLine($"[tool_use] {toolUse.Input["id"]}");
          else if (block.TryPickText(out var text))
              Console.WriteLine($"[text] {text.Text}");
      }
      return response;
  }

  async Task Ask(string question)
  {
      Console.WriteLine($"> {question}");
      messages.Add(new UserMessageParam { Content = question });
      long output = 0, thinking = 0;
      while (true)
      {
          var response = await Send();
          output += response.Usage.OutputTokens;
          thinking +=
              response.Usage.OutputTokensDetails?.ThinkingTokens ?? 0;
          // Kirim kembali respons secara utuh, termasuk blok thinking
          messages.Add(new AssistantMessageParam
          {
              Content = response.Content
                  .Select(block => new ContentBlockParam(block.Json))
                  .ToList(),
          });
          if (response.StopReason != StopReason.ToolUse) break;
          List<ContentBlockParam> results = [];
          foreach (var block in response.Content)
          {
              if (!block.TryPickToolUse(out var toolUse)) continue;
              var id = toolUse.Input["id"].ToString();
              results.Add(new ToolResultBlockParam(toolUse.ID)
              {
                  Content = records.GetValueOrDefault(id, "Not found"),
              });
          }
          messages.Add(new UserMessageParam { Content = results });
      }
      Console.WriteLine(
          $"Turn: {output} output tokens, {thinking} for thinking");
  }

  await Ask("Will product MUG-7 sell out before a reorder lands?");
  await Ask("How about MUG-9? Can both share one order?");
  ```

  ```go Go
  var client = anthropic.NewClient()

  var records = map[string]string{
  	"MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
  	"MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
  	"SUP-2": "lead time: 4 weeks, minimum order: 200 units",
  }

  var getRecord = anthropic.ToolParam{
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
  }

  const systemPrompt = "After each tool result, reflect on what it shows " +
  	"and plan your next step before you act."

  var messages []anthropic.MessageParam

  func recordID(toolUse anthropic.ToolUseBlock) string {
  	var input struct {
  		ID string `json:"id"`
  	}
  	if err := json.Unmarshal(toolUse.Input, &input); err != nil {
  		log.Fatal(err)
  	}
  	return input.ID
  }

  func send() *anthropic.Message {
  	ctx := context.Background()
  	adaptive := &anthropic.ThinkingConfigAdaptiveParam{
  		Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
  	}
  	response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 16000,
  		Thinking: anthropic.ThinkingConfigParamUnion{
  			OfAdaptive: adaptive,
  		},
  		System:   []anthropic.TextBlockParam{{Text: systemPrompt}},
  		Tools:    []anthropic.ToolUnionParam{{OfTool: &getRecord}},
  		Messages: messages,
  	})
  	if err != nil {
  		log.Fatal(err)
  	}
  	for _, block := range response.Content {
  		switch block := block.AsAny().(type) {
  		case anthropic.ThinkingBlock:
  			if block.Thinking != "" {
  				fmt.Println("[thinking]", block.Thinking)
  			}
  		case anthropic.ToolUseBlock:
  			fmt.Println("[tool_use]", recordID(block))
  		case anthropic.TextBlock:
  			fmt.Println("[text]", block.Text)
  		}
  	}
  	return response
  }

  func ask(question string) {
  	fmt.Println(">", question)
  	messages = append(
  		messages,
  		anthropic.NewUserMessage(anthropic.NewTextBlock(question)),
  	)
  	var output, thinking int64
  	for {
  		response := send()
  		output += response.Usage.OutputTokens
  		thinking += response.Usage.OutputTokensDetails.ThinkingTokens
  		// Kirim kembali respons secara utuh, termasuk blok thinking
  		messages = append(messages, response.ToParam())
  		if response.StopReason != anthropic.StopReasonToolUse {
  			break
  		}
  		var results []anthropic.ContentBlockParamUnion
  		for _, block := range response.Content {
  			if toolUse, ok := block.AsAny().(anthropic.ToolUseBlock); ok {
  				record, found := records[recordID(toolUse)]
  				if !found {
  					record = "Not found"
  				}
  				results = append(results, anthropic.NewToolResultBlock(
  					toolUse.ID, record, false,
  				))
  			}
  		}
  		messages = append(messages, anthropic.NewUserMessage(results...))
  	}
  	fmt.Printf(
  		"Turn: %d output tokens, %d for thinking\n", output, thinking,
  	)
  }

  func main() {
  	ask("Will product MUG-7 sell out before a reorder lands?")
  	ask("How about MUG-9? Can both share one order?")
  }
  ```

  ```java Java
  final AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  final Map<String, String> records = Map.of(
      "MUG-7", "stock: 140, weekly sales: 45, supplier: SUP-2",
      "MUG-9", "stock: 300, weekly sales: 30, supplier: SUP-2",
      "SUP-2", "lead time: 4 weeks, minimum order: 200 units");

  final Tool getRecord = Tool.builder()
      .name("get_record")
      .description("Get a product or supplier record by ID.")
      .inputSchema(Tool.InputSchema.builder()
          .properties(
              JsonValue.from(Map.of("id", Map.of("type", "string"))))
          .required(List.of("id"))
          .build())
      .build();

  // Builder menyimpan pesan-pesan dalam percakapan
  final MessageCreateParams.Builder params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder()
          .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
          .build())
      .system("After each tool result, reflect on what it shows and "
          + "plan your next step before you act.")
      .addTool(getRecord);

  String recordId(ToolUseBlock toolUse) {
      return String.valueOf(toolUse._input().convert(Map.class).get("id"));
  }

  Message send() {
      Message response = client.messages().create(params.build());
      for (var block : response.content()) {
          block.thinking()
              .filter(thinking -> !thinking.thinking().isEmpty())
              .ifPresent(thinking ->
                  IO.println("[thinking] " + thinking.thinking()));
          block.toolUse()
              .ifPresent(call -> IO.println("[tool_use] " + recordId(call)));
          block.text()
              .ifPresent(text -> IO.println("[text] " + text.text()));
      }
      return response;
  }

  void ask(String question) {
      IO.println("> " + question);
      params.addUserMessage(question);
      long output = 0, thinking = 0;
      while (true) {
          Message response = send();
          output += response.usage().outputTokens();
          thinking += response.usage().outputTokensDetails()
              .map(details -> details.thinkingTokens())
              .orElse(0L);
          // Kirim kembali respons secara utuh, termasuk blok thinking
          params.addMessage(response);
          if (!StopReason.TOOL_USE.equals(
                  response.stopReason().orElse(null))) {
              break;
          }
          List<ContentBlockParam> results = new ArrayList<>();
          for (var block : response.content()) {
              block.toolUse().ifPresent(toolUse -> results.add(
                  ContentBlockParam.ofToolResult(
                      ToolResultBlockParam.builder()
                          .toolUseId(toolUse.id())
                          .content(records.getOrDefault(
                              recordId(toolUse), "Not found"))
                          .build())));
          }
          params.addUserMessageOfContentBlockParams(results);
      }
      IO.println("Turn: " + output + " output tokens, "
          + thinking + " for thinking");
  }

  void main() {
      ask("Will product MUG-7 sell out before a reorder lands?");
      ask("How about MUG-9? Can both share one order?");
  }
  ```

  ```php PHP
  $client = new Client();

  const RECORDS = [
      'MUG-7' => 'stock: 140, weekly sales: 45, supplier: SUP-2',
      'MUG-9' => 'stock: 300, weekly sales: 30, supplier: SUP-2',
      'SUP-2' => 'lead time: 4 weeks, minimum order: 200 units',
  ];

  const GET_RECORD = [
      'name' => 'get_record',
      'description' => 'Get a product or supplier record by ID.',
      'inputSchema' => [
          'type' => 'object',
          'properties' => ['id' => ['type' => 'string']],
          'required' => ['id'],
      ],
  ];

  const SYSTEM = 'After each tool result, reflect on what it shows and '
      . 'plan your next step before you act.';

  $messages = [];

  /** @param list<UserMessageParam|AssistantMessageParam> $messages */
  function send(Client $client, array $messages): Message
  {
      $response = $client->messages->create(
          model: Model::CLAUDE_OPUS_5_6,
          maxTokens: 16000,
          thinking: ['type' => 'adaptive', 'display' => 'summarized'],
          system: SYSTEM,
          tools: [GET_RECORD],
          messages: $messages,
      );
      foreach ($response->content as $block) {
          switch (true) {
              case $block instanceof \Anthropic\Messages\ThinkingBlock:
                  if ($block->thinking !== '') {
                      echo "[thinking] {$block->thinking}\n";
                  }
                  break;
              case $block instanceof \Anthropic\Messages\ToolUseBlock:
                  /** @var array{id: string} $input */
                  $input = $block->input;
                  echo "[tool_use] {$input['id']}\n";
                  break;
              case $block instanceof \Anthropic\Messages\TextBlock:
                  echo "[text] {$block->text}\n";
                  break;
          }
      }

      return $response;
  }

  /** @param list<UserMessageParam|AssistantMessageParam> $messages */
  function ask(Client $client, array &$messages, string $question): void
  {
      echo "> {$question}\n";
      $messages[] = UserMessageParam::with(content: $question);
      $output = $thinking = 0;
      while (true) {
          $response = send($client, $messages);
          $output += $response->usage->outputTokens;
          $details = $response->usage->outputTokensDetails;
          $thinking += $details === null ? 0 : $details->thinkingTokens;
          // Kirim kembali respons secara utuh, termasuk blok thinking
          $messages[] = AssistantMessageParam::fromArray([
              'content' => $response->content,
          ]);
          if ($response->stopReason !== 'tool_use') {
              break;
          }
          $results = [];
          foreach ($response->content as $block) {
              if ($block instanceof \Anthropic\Messages\ToolUseBlock) {
                  /** @var array{id: string} $input */
                  $input = $block->input;
                  $results[] = ToolResultBlockParam::with(
                      toolUseID: $block->id,
                      content: RECORDS[$input['id']] ?? 'Not found',
                  );
              }
          }
          $messages[] = UserMessageParam::with(content: $results);
      }
      echo "Turn: {$output} output tokens, {$thinking} for thinking\n";
  }

  ask(
      $client,
      $messages,
      'Will product MUG-7 sell out before a reorder lands?',
  );
  ask($client, $messages, 'How about MUG-9? Can both share one order?');
  ```

  ```ruby Ruby
  CLIENT = Anthropic::Client.new

  RECORDS = {
    "MUG-7" => "stock: 140, weekly sales: 45, supplier: SUP-2",
    "MUG-9" => "stock: 300, weekly sales: 30, supplier: SUP-2",
    "SUP-2" => "lead time: 4 weeks, minimum order: 200 units"
  }

  GET_RECORD = {
    name: "get_record",
    description: "Get a product or supplier record by ID.",
    input_schema: {
      type: "object",
      properties: {id: {type: "string"}},
      required: ["id"]
    }
  }

  SYSTEM = "After each tool result, reflect on what it shows and " \
    "plan your next step before you act."

  def send_request(messages)
    response = CLIENT.messages.create(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 16_000,
      thinking: {type: :adaptive, display: :summarized},
      system_: SYSTEM,
      tools: [GET_RECORD],
      messages: messages
    )
    response.content.each do |block|
      case block
      when Anthropic::Models::ThinkingBlock
        puts "[thinking] #{block.thinking}" unless block.thinking.empty?
      when Anthropic::Models::ToolUseBlock
        puts "[tool_use] #{block.input[:id]}"
      when Anthropic::Models::TextBlock
        puts "[text] #{block.text}"
      end
    end
    response
  end

  def ask(messages, question)
    puts "> #{question}"
    messages << {role: "user", content: question}
    output = thinking = 0
    loop do
      response = send_request(messages)
      output += response.usage.output_tokens
      thinking += response.usage.output_tokens_details&.thinking_tokens || 0
      # Kirim kembali respons secara utuh, termasuk blok thinking
      messages << {role: "assistant", content: response.content}
      break unless response.stop_reason == :tool_use

      calls = response.content.grep(Anthropic::Models::ToolUseBlock)
      results = calls.map do |block|
        {
          type: "tool_result",
          tool_use_id: block.id,
          content: RECORDS.fetch(block.input[:id], "Not found")
        }
      end
      messages << {role: "user", content: results}
    end
    puts "Turn: #{output} output tokens, #{thinking} for thinking"
  end

  messages = []
  ask(messages, "Will product MUG-7 sell out before a reorder lands?")
  ask(messages, "How about MUG-9? Can both share one order?")
  ```

  ```rust Rust
  // cargo add anthropic schemars serde \
  //   --features anthropic/schemars,serde/derive
  // ...
  #[derive(Deserialize, JsonSchema)]
  struct GetRecord {
      id: String,
  }

  const SYSTEM: &str = "After each tool result, reflect on what it shows \
      and plan your next step before you act.";

  fn get_record(id: &str) -> &'static str {
      match id {
          "MUG-7" => "stock: 140, weekly sales: 45, supplier: SUP-2",
          "MUG-9" => "stock: 300, weekly sales: 30, supplier: SUP-2",
          "SUP-2" => "lead time: 4 weeks, minimum order: 200 units",
          _ => "Not found",
      }
  }

  async fn send(client: &Client, params: &MessageCreateParams) -> anthropic::Result<Message> {
      let response = client.messages().create(params).await?;
      for block in &response.content {
          match block {
              ContentBlock::Thinking(block) if !block.thinking.is_empty() => {
                  println!("[thinking] {}", block.thinking)
              }
              ContentBlock::ToolUse(block) => {
                  let GetRecord { id } = block.parse_input()?;
                  println!("[tool_use] {id}")
              }
              ContentBlock::Text(block) => {
                  println!("[text] {}", block.text)
              }
              _ => {}
          }
      }
      Ok(response)
  }

  async fn ask(
      client: &Client,
      params: &mut MessageCreateParams,
      question: &str,
  ) -> anthropic::Result<()> {
      println!("> {question}");
      params.messages.push(MessageParam::user(question));
      let (mut output, mut thinking) = (0, 0);
      loop {
          let response = send(client, params).await?;
          output += response.usage.output_tokens;
          if let Some(details) = &response.usage.output_tokens_details {
              thinking += details.thinking_tokens;
          }
          // Kirim kembali respons secara utuh, termasuk blok thinking
          params.messages.push(response.clone().into());
          if response.stop_reason != Some(StopReason::ToolUse) {
              break;
          }
          let tool_results: Vec<_> = response
              .tool_uses()
              .map(|call| match call.parse_input::<GetRecord>() {
                  Ok(input) => call.result(get_record(&input.id)),
                  Err(error) => call.error_result(error.to_string()),
              })
              .collect();
          params.messages.push(MessageParam::user(tool_results));
      }
      println!("Turn: {output} output tokens, {thinking} for thinking");
      Ok(())
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let tool = Tool::for_type::<GetRecord>("get_record")
          .description("Get a product or supplier record by ID.");
      let thinking = ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized);

      // Params berisi pesan-pesan dalam percakapan
      let mut params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(16_000)
          .messages([])
          .thinking(thinking)
          .system(SYSTEM)
          .add_tool(tool)
          .build();

      ask(
          &client,
          &mut params,
          "Will product MUG-7 sell out before a reorder lands?",
      )
      .await?;
      ask(
          &client,
          &mut params,
          "How about MUG-9? Can both share one order?",
      )
      .await?;
      Ok(())
  }
  ```
</CodeGroup>

```text Output wrap
> Will product MUG-7 sell out before a reorder lands?
...
Turn: 595 output tokens, 99 for thinking
> How about MUG-9? Can both share one order?
...
Turn: 733 output tokens, 148 for thinking
```

Angka-angka ini berasal dari satu kali eksekusi pada Claude Opus 5.5. Pemikiran adalah bagian dari total output, dan dikembalikan sebagai input pada permintaan berikutnya. Untuk mengubah seberapa banyak Claude berpikir, sesuaikan [effort](https://platform.claude.com/docs/id/build-with-claude/effort) dan bandingkan angkanya.

## Apa yang Anda bangun

Loop ini memiliki tiga kebiasaan yang dibutuhkan setiap agen dengan pemikiran: membaca blok berdasarkan tipe, mengirim setiap respons kembali secara utuh, dan hanya menambahkan ke riwayat. Sebelum produksi, tangani [alasan berhenti](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons) lainnya, seperti `max_tokens`, dan batasi jumlah permintaan dalam satu giliran. [Tool runner](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner) menjalankan loop yang sama untuk Anda.
