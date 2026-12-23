---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking/examples/reminding-a-quiet-agent-to-send-progress-updates
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 73e938dcc5d0974701e9ac5664dd33a81ea3ea120fe09b5943be0a5ffaf0fe48
---

---
title: Mengingatkan agen yang diam untuk mengirim pembaruan progres
url: https://platform.claude.com/docs/id/build-with-claude/thinking/examples/reminding-a-quiet-agent-to-send-progress-updates
description: Hitung langkah pemanggilan alat yang senyap, lalu kirim pesan sistem berlingkup giliran yang meminta Claude memberikan pembaruan.
featureMetadata:
  status: beta
  betaHeader: thinking-display-updates-2026-08-18
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
  supportedPlatforms:
    Claude API: beta
    Amazon Bedrock: beta
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: Kirim beta dalam array `anthropic_beta` pada body permintaan.
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

[Pesan sistem berlingkup giliran](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#turn-scoped-system-messages) memberi Claude instruksi yang berlaku hingga pesan pengguna berikutnya. Selama rangkaian panjang pemanggilan alat, sebuah agen bisa menjadi diam sementara seseorang menunggu. Kirim pengingat hanya setelah beberapa langkah senyap, sehingga pengingat tersebut hanya tiba saat dibutuhkan.

## Hitung langkah senyap dan kirim pengingat

Loop ini meminta [pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates) dengan `display`, menghitung langkah yang tidak menampilkan apa pun kepada pengguna, dan menambahkan pengingat setelah hasil alat.

<CodeGroup exclude="shell">
  ```python Python
  client = anthropic.Anthropic()

  REMINDER = (
      "The user hasn't heard from you in a while: "
      "say in a few words what you're doing, then continue."
  )
  QUIET_LIMIT = 5
  MAX_REMINDERS = 3
  FILES = {
      "app.py": "from db import connect\nconnect()\n",
      "db.py": "def connect():\n    raise TimeoutError\n",
  }

  tools: list[BetaToolParam] = [
      {
          "name": "read_file",
          "description": "Read a text file from the project.",
          "input_schema": {
              "type": "object",
              "properties": {"path": {"type": "string"}},
              "required": ["path"],
          },
      }
  ]
  messages: list[BetaMessageParam] = [
      {"role": "user", "content": "Find out why app.py fails at startup."}
  ]
  quiet_steps = 0
  reminders = 0

  while True:
      response = client.beta.messages.create(
          model="claude-opus-5-6",
          max_tokens=16000,
          betas=[
              "thinking-display-updates-2026-08-18",
              "mid-conversation-system-clear-at-2026-08-21",
          ],
          tools=tools,
          messages=messages,
          # Pembaruan progres dikembalikan beserta teks
          thinking={"type": "adaptive", "display": "updates"},
      )
      messages.append({"role": "assistant", "content": response.content})

      spoke = False
      results: list[BetaToolResultBlockParam] = []
      for block in response.content:
          match block.type:
              case "text" if block.text:
                  print(block.text)
                  spoke = True
              case "thinking" if block.thinking:
                  print(f"[update] {block.thinking}")
                  spoke = True
              case "tool_use":
                  path = str(block.input.get("path"))
                  results.append(
                      {
                          "type": "tool_result",
                          "tool_use_id": block.id,
                          "content": FILES.get(path, f"File not found: {path}"),
                          "is_error": path not in FILES,
                      }
                  )
      if response.stop_reason != "tool_use":
          break
      messages.append({"role": "user", "content": results})

      if spoke:
          quiet_steps = reminders = 0
      else:
          quiet_steps += 1
      if quiet_steps >= QUIET_LIMIT and reminders < MAX_REMINDERS:
          messages.append(
              {
                  "role": "system",
                  "content": REMINDER,
                  "clear_at": "next_user_message",
              }
          )
          quiet_steps = 0
          reminders += 1
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const REMINDER =
    "The user hasn't heard from you in a while: " +
    "say in a few words what you're doing, then continue.";
  const QUIET_LIMIT = 5;
  const MAX_REMINDERS = 3;
  const FILES = new Map([
    ["app.py", "from db import connect\nconnect()\n"],
    ["db.py", "def connect():\n    raise TimeoutError\n"]
  ]);

  const tools: Anthropic.Beta.Messages.BetaTool[] = [
    {
      name: "read_file",
      description: "Read a text file from the project.",
      input_schema: {
        type: "object",
        properties: { path: { type: "string" } },
        required: ["path"]
      }
    }
  ];
  const messages: Anthropic.Beta.Messages.BetaMessageParam[] = [
    { role: "user", content: "Find out why app.py fails at startup." }
  ];
  let quietSteps = 0;
  let reminders = 0;

  while (true) {
    const response = await client.beta.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 16000,
      betas: [
        "thinking-display-updates-2026-08-18",
        "mid-conversation-system-clear-at-2026-08-21"
      ],
      tools,
      messages,
      // Pembaruan progres dikembalikan beserta teks
      thinking: { type: "adaptive", display: "updates" }
    });
    messages.push({ role: "assistant", content: response.content });

    let spoke = false;
    const results: Anthropic.Beta.Messages.BetaToolResultBlockParam[] = [];
    for (const block of response.content) {
      switch (block.type) {
        case "text":
          if (block.text) {
            console.log(block.text);
            spoke = true;
          }
          break;
        case "thinking":
          if (block.thinking) {
            console.log(`[update] ${block.thinking}`);
            spoke = true;
          }
          break;
        case "tool_use": {
          const { path } = block.input as { path: string };
          const text = FILES.get(path);
          results.push({
            type: "tool_result",
            tool_use_id: block.id,
            content: text ?? `File not found: ${path}`,
            is_error: text === undefined
          });
          break;
        }
      }
    }
    if (response.stop_reason !== "tool_use") {
      break;
    }
    messages.push({ role: "user", content: results });

    if (spoke) {
      quietSteps = 0;
      reminders = 0;
    } else {
      quietSteps += 1;
    }

    if (quietSteps >= QUIET_LIMIT && reminders < MAX_REMINDERS) {
      messages.push({
        role: "system",
        content: REMINDER,
        clear_at: "next_user_message"
      });
      quietSteps = 0;
      reminders += 1;
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  const string Reminder =
      "The user hasn't heard from you in a while: "
      + "say in a few words what you're doing, then continue.";
  const int QuietLimit = 5;
  const int MaxReminders = 3;
  Dictionary<string, string> files = new()
  {
      ["app.py"] = "from db import connect\nconnect()\n",
      ["db.py"] = "def connect():\n    raise TimeoutError\n",
  };

  List<BetaToolUnion> tools =
  [
      new BetaTool
      {
          Name = "read_file",
          Description = "Read a text file from the project.",
          InputSchema = new InputSchema
          {
              Properties = new Dictionary<string, JsonElement>
              {
                  ["path"] = JsonSerializer.SerializeToElement(
                      new { type = "string" }
                  ),
              },
              Required = ["path"],
          },
      },
  ];
  List<BetaMessageParam> messages =
  [
      new BetaUserMessageParam
      {
          Content = "Find out why app.py fails at startup.",
      },
  ];
  var quietSteps = 0;
  var reminders = 0;

  while (true)
  {
      var response = await client.Beta.Messages.Create(new()
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 16000,
          Betas =
          [
              "thinking-display-updates-2026-08-18",
              "mid-conversation-system-clear-at-2026-08-21",
          ],
          Tools = tools,
          Messages = messages,
          // Pembaruan progres dikembalikan bersama teks
          Thinking = new BetaThinkingConfigAdaptive
          {
              Display = Display.Updates,
          },
      });
      messages.Add(new BetaAssistantMessageParam
      {
          Content = response.Content
              .Select(block => new BetaContentBlockParam(block.Json))
              .ToList(),
      });

      var spoke = false;
      List<BetaContentBlockParam> results = [];
      foreach (var block in response.Content)
      {
          if (block.TryPickText(out var text) && text.Text != "")
          {
              Console.WriteLine(text.Text);
              spoke = true;
          }
          else if (block.TryPickThinking(out var thinking)
              && thinking.Thinking != "")
          {
              Console.WriteLine($"[update] {thinking.Thinking}");
              spoke = true;
          }
          else if (block.TryPickToolUse(out var toolUse))
          {
              var path = toolUse.Input["path"].GetString() ?? "";
              var found = files.TryGetValue(path, out var content);
              results.Add(new BetaToolResultBlockParam
              {
                  ToolUseID = toolUse.ID,
                  Content = content ?? $"File not found: {path}",
                  IsError = !found,
              });
          }
      }
      if (response.StopReason != BetaStopReason.ToolUse)
      {
          break;
      }
      messages.Add(new BetaUserMessageParam { Content = results });

      if (spoke)
      {
          quietSteps = reminders = 0;
      }
      else
      {
          quietSteps++;
      }
      if (quietSteps >= QuietLimit && reminders < MaxReminders)
      {
          messages.Add(new BetaSystemMessageParam
          {
              Content = Reminder,
              ClearAt = ClearAt.NextUserMessage,
          });
          quietSteps = 0;
          reminders++;
      }
  }
  ```

  ```go Go
  const (
  	reminder = "The user hasn't heard from you in a while: " +
  		"say in a few words what you're doing, then continue."
  	quietLimit   = 5
  	maxReminders = 3
  )

  var files = map[string]string{
  	"app.py": "from db import connect\nconnect()\n",
  	"db.py":  "def connect():\n    raise TimeoutError\n",
  }

  func main() {
  	client := anthropic.NewClient()

  	tools := []anthropic.BetaToolUnionParam{
  		{OfTool: &anthropic.BetaToolParam{
  			Name: "read_file",
  			Description: anthropic.String(
  				"Read a text file from the project.",
  			),
  			InputSchema: anthropic.BetaToolInputSchemaParam{
  				Properties: map[string]any{
  					"path": map[string]any{"type": "string"},
  				},
  				Required: []string{"path"},
  			},
  		}},
  	}
  	messages := []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(
  			anthropic.NewBetaTextBlock(
  				"Find out why app.py fails at startup.",
  			),
  		),
  	}
  	quietSteps, reminders := 0, 0
  	// Pembaruan progres dikembalikan beserta teks
  	thinking := anthropic.BetaThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.BetaThinkingConfigAdaptiveParam{
  			Display: anthropic.BetaThinkingConfigAdaptiveDisplayUpdates,
  		},
  	}
  	reminderMessage := anthropic.BetaSystemMessageParam{
  		Content: []anthropic.BetaSystemMessageParamContentUnion{
  			{OfText: &anthropic.BetaTextBlockParam{Text: reminder}},
  		},
  		ClearAt: anthropic.BetaSystemMessageParamClearAtNextUserMessage,
  	}

  	ctx := context.Background()
  	for {
  		params := anthropic.BetaMessageNewParams{
  			Model:     anthropic.ModelClaudeOpus5_6,
  			MaxTokens: 16000,
  			Betas: []anthropic.AnthropicBeta{
  				"thinking-display-updates-2026-08-18",
  				"mid-conversation-system-clear-at-2026-08-21",
  			},
  			Tools:    tools,
  			Messages: messages,
  			Thinking: thinking,
  		}
  		response, err := client.Beta.Messages.New(ctx, params)
  		if err != nil {
  			log.Fatal(err)
  		}
  		messages = append(messages, response.ToParam())

  		spoke := false
  		var results []anthropic.BetaContentBlockParamUnion
  		for _, block := range response.Content {
  			switch b := block.AsAny().(type) {
  			case anthropic.BetaTextBlock:
  				if b.Text != "" {
  					fmt.Println(b.Text)
  					spoke = true
  				}
  			case anthropic.BetaThinkingBlock:
  				if b.Thinking != "" {
  					fmt.Println("[update]", b.Thinking)
  					spoke = true
  				}
  			case anthropic.BetaToolUseBlock:
  				var input struct {
  					Path string `json:"path"`
  				}
  				raw := []byte(b.JSON.Input.Raw())
  				if err := json.Unmarshal(raw, &input); err != nil {
  					log.Fatal(err)
  				}
  				text, found := files[input.Path]
  				if !found {
  					text = "File not found: " + input.Path
  				}
  				results = append(
  					results,
  					anthropic.NewBetaToolResultBlock(b.ID, text, !found),
  				)
  			}
  		}
  		if response.StopReason != anthropic.BetaStopReasonToolUse {
  			break
  		}
  		messages = append(
  			messages,
  			anthropic.NewBetaUserMessage(results...),
  		)

  		if spoke {
  			quietSteps, reminders = 0, 0
  		} else {
  			quietSteps++
  		}
  		if quietSteps >= quietLimit && reminders < maxReminders {
  			messages = append(messages, anthropic.BetaMessageParam{
  				OfSystem: &reminderMessage,
  			})
  			quietSteps = 0
  			reminders++
  		}
  	}
  }
  ```

  ```java Java
  static final String REMINDER =
      "The user hasn't heard from you in a while: "
          + "say in a few words what you're doing, then continue.";
  static final int QUIET_LIMIT = 5;
  static final int MAX_REMINDERS = 3;
  static final Map<String, String> FILES = Map.of(
      "app.py", "from db import connect\nconnect()\n",
      "db.py", "def connect():\n    raise TimeoutError\n");

  record ReadFile(String path) {}

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      BetaTool readFile = BetaTool.builder()
          .name("read_file")
          .description("Read a text file from the project.")
          .inputSchema(BetaTool.InputSchema.builder()
              .properties(
                  JsonValue.from(Map.of("path", Map.of("type", "string"))))
              .required(List.of("path"))
              .build())
          .build();
      List<BetaMessageParam> messages = new ArrayList<>();
      messages.add(
          BetaMessageParam.ofUser("Find out why app.py fails at startup."));
      int quietSteps = 0;
      int reminders = 0;

      while (true) {
          var params = MessageCreateParams.builder()
              .model(Model.CLAUDE_OPUS_5_6)
              .maxTokens(16000)
              .addBeta("thinking-display-updates-2026-08-18")
              .addBeta("mid-conversation-system-clear-at-2026-08-21")
              .addTool(readFile)
              .messages(messages)
              // Pembaruan progres dikembalikan beserta teks
              .thinking(BetaThinkingConfigAdaptive.builder()
                  .display(BetaThinkingConfigAdaptive.Display.UPDATES)
                  .build())
              .build();
          BetaMessage response = client.beta().messages().create(params);
          messages.add(response.toParam());

          boolean spoke = false;
          List<BetaContentBlockParam> results = new ArrayList<>();
          for (BetaContentBlock block : response.content()) {
              switch (block.type().value()) {
                  case TEXT -> {
                      String text = block.asText().text();
                      if (!text.isEmpty()) {
                          IO.println(text);
                          spoke = true;
                      }
                  }
                  case THINKING -> {
                      String update = block.asThinking().thinking();
                      if (!update.isEmpty()) {
                          IO.println("[update] " + update);
                          spoke = true;
                      }
                  }
                  case TOOL_USE -> {
                      BetaToolUseBlock toolUse = block.asToolUse();
                      String path =
                          toolUse._input().convert(ReadFile.class).path();
                      String text =
                          FILES.getOrDefault(path, "File not found: " + path);
                      results.add(BetaContentBlockParam.ofToolResult(
                          BetaToolResultBlockParam.builder()
                              .toolUseId(toolUse.id())
                              .content(text)
                              .isError(!FILES.containsKey(path))
                              .build()));
                  }
              }
          }
          if (!response.stopReason()
                  .map(BetaStopReason.TOOL_USE::equals)
                  .orElse(false)) {
              break;
          }
          messages.add(
              BetaMessageParam.ofUserOfContentBlockParams(results));

          if (spoke) {
              quietSteps = 0;
              reminders = 0;
          } else {
              quietSteps++;
          }
          if (quietSteps >= QUIET_LIMIT && reminders < MAX_REMINDERS) {
              var reminder = BetaSystemMessageParam.builder()
                  .content(REMINDER)
                  .clearAt(BetaSystemMessageParam.ClearAt.NEXT_USER_MESSAGE)
                  .build();
              messages.add(BetaMessageParam.ofSystem(reminder));
              quietSteps = 0;
              reminders++;
          }
      }
  }
  ```

  ```php PHP
  $client = new Client();

  const REMINDER = "The user hasn't heard from you in a while: "
      . "say in a few words what you're doing, then continue.";
  const QUIET_LIMIT = 5;
  const MAX_REMINDERS = 3;
  const FILES = [
      'app.py' => "from db import connect\nconnect()\n",
      'db.py' => "def connect():\n    raise TimeoutError\n",
  ];

  $tools = [
      [
          'name' => 'read_file',
          'description' => 'Read a text file from the project.',
          'inputSchema' => [
              'type' => 'object',
              'properties' => ['path' => ['type' => 'string']],
              'required' => ['path'],
          ],
      ],
  ];
  $messages = [
      BetaUserMessageParam::with(content: 'Find out why app.py fails at startup.'),
  ];
  $quietSteps = 0;
  $reminders = 0;

  while (true) {
      $response = $client->beta->messages->create(
          model: Model::CLAUDE_OPUS_5_6,
          maxTokens: 16000,
          betas: [
              'thinking-display-updates-2026-08-18',
              'mid-conversation-system-clear-at-2026-08-21',
          ],
          tools: $tools,
          messages: $messages,
          // Pembaruan progres dikembalikan beserta teks
          thinking: ['type' => 'adaptive', 'display' => 'updates'],
      );
      $messages[] = BetaAssistantMessageParam::fromArray([
          'content' => $response->content,
      ]);

      $spoke = false;
      $results = [];
      foreach ($response->content as $block) {
          switch (true) {
              case $block instanceof \Anthropic\Beta\Messages\BetaTextBlock:
                  if ($block->text !== '') {
                      echo $block->text, PHP_EOL;
                      $spoke = true;
                  }
                  break;
              case $block instanceof \Anthropic\Beta\Messages\BetaThinkingBlock:
                  if ($block->thinking !== '') {
                      echo "[update] {$block->thinking}", PHP_EOL;
                      $spoke = true;
                  }
                  break;
              case $block instanceof \Anthropic\Beta\Messages\BetaToolUseBlock:
                  /** @var array{path: string} $input */
                  $input = $block->input;
                  $path = $input['path'];
                  $results[] = BetaToolResultBlockParam::with(
                      toolUseID: $block->id,
                      content: FILES[$path] ?? "File not found: {$path}",
                      isError: !isset(FILES[$path]),
                  );
                  break;
          }
      }
      if ($response->stopReason !== BetaStopReason::TOOL_USE->value) {
          break;
      }
      $messages[] = BetaUserMessageParam::with(content: $results);

      if ($spoke) {
          $quietSteps = $reminders = 0;
      } else {
          $quietSteps++;
      }
      if ($quietSteps >= QUIET_LIMIT && $reminders < MAX_REMINDERS) {
          $messages[] = BetaSystemMessageParam::with(
              content: REMINDER,
              clearAt: 'next_user_message',
          );
          $quietSteps = 0;
          $reminders++;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  REMINDER =
    "The user hasn't heard from you in a while: " \
    "say in a few words what you're doing, then continue."
  QUIET_LIMIT = 5
  MAX_REMINDERS = 3
  FILES = {
    "app.py" => "from db import connect\nconnect()\n",
    "db.py" => "def connect():\n    raise TimeoutError\n"
  }

  tools = [
    {
      name: "read_file",
      description: "Read a text file from the project.",
      input_schema: {
        type: "object",
        properties: {path: {type: "string"}},
        required: ["path"]
      }
    }
  ]
  messages = [
    {role: "user", content: "Find out why app.py fails at startup."}
  ]
  quiet_steps = 0
  reminders = 0

  loop do
    response = client.beta.messages.create(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 16000,
      betas: [
        "thinking-display-updates-2026-08-18",
        "mid-conversation-system-clear-at-2026-08-21"
      ],
      tools: tools,
      messages: messages,
      # Pembaruan progres dikembalikan beserta teks
      thinking: {type: "adaptive", display: "updates"}
    )
    messages << {role: "assistant", content: response.content}

    spoke = false
    results = []
    response.content.each do |block|
      case block
      when Anthropic::Models::Beta::BetaTextBlock
        next if block.text.empty?
        puts block.text
        spoke = true
      when Anthropic::Models::Beta::BetaThinkingBlock
        next if block.thinking.empty?
        puts "[update] #{block.thinking}"
        spoke = true
      when Anthropic::Models::Beta::BetaToolUseBlock
        path = block.input[:path]
        results << {
          type: "tool_result",
          tool_use_id: block.id,
          content: FILES.fetch(path, "File not found: #{path}"),
          is_error: !FILES.key?(path)
        }
      end
    end
    break unless response.stop_reason == :tool_use

    messages << {role: "user", content: results}

    if spoke
      quiet_steps = reminders = 0
    else
      quiet_steps += 1
    end
    if quiet_steps >= QUIET_LIMIT && reminders < MAX_REMINDERS
      messages << {
        role: "system",
        content: REMINDER,
        clear_at: "next_user_message"
      }
      quiet_steps = 0
      reminders += 1
    end
  end
  ```

  ```rust Rust
  // cargo add anthropic schemars serde \
  //   --features anthropic/schemars,serde/derive
  // ...
  const REMINDER: &str = "The user hasn't heard from you in a while: \
      say in a few words what you're doing, then continue.";
  const QUIET_LIMIT: u32 = 5;
  const MAX_REMINDERS: u32 = 3;

  #[derive(Deserialize, JsonSchema)]
  struct ReadFile {
      path: String,
  }

  fn read_file(call: &BetaToolUseBlock) -> BetaToolResultBlockParam {
      match call.parse_input::<ReadFile>() {
          Ok(input) => match input.path.as_str() {
              "app.py" => call.result("from db import connect\nconnect()\n"),
              "db.py" => call.result("def connect():\n    raise TimeoutError\n"),
              path => call.error_result(format!("File not found: {path}")),
          },
          Err(error) => call.error_result(error.to_string()),
      }
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let tool = BetaTool::for_type::<ReadFile>("read_file")
          .description("Read a text file from the project.");
      let question = BetaMessageParam::user("Find out why app.py fails at startup.");
      let mut params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(16_000)
          .messages([question])
          .add_beta(AnthropicBeta::ThinkingDisplayUpdates2026_08_18)
          .add_beta(AnthropicBeta::MidConversationSystemClearAt2026_08_21)
          .add_tool(tool)
          // Pembaruan progres dikembalikan bersama teks
          .thinking(BetaThinkingConfigAdaptive::new().display(BetaThinkingDisplayMode::Updates))
          .build();
      let (mut quiet_steps, mut reminders) = (0, 0);

      loop {
          let response = client.beta().messages().create(&params).await?;

          let mut spoke = false;
          for block in &response.content {
              match block {
                  BetaContentBlock::Text(block) if !block.text.is_empty() => {
                      println!("{}", block.text);
                      spoke = true;
                  }
                  BetaContentBlock::Thinking(block) if !block.thinking.is_empty() => {
                      println!("[update] {}", block.thinking);
                      spoke = true;
                  }
                  _ => {}
              }
          }
          if response.stop_reason != Some(BetaStopReason::ToolUse) {
              break;
          }
          let tool_results: Vec<_> = response.tool_uses().map(read_file).collect();
          params = params
              .add_message(response)
              .add_message(BetaMessageParam::user(tool_results));

          if spoke {
              (quiet_steps, reminders) = (0, 0);
          } else {
              quiet_steps += 1;
          }
          if quiet_steps >= QUIET_LIMIT && reminders < MAX_REMINDERS {
              params = params.add_message(
                  BetaSystemMessageParam::new(REMINDER)
                      .clear_at(BetaSystemMessageParamClearAt::NextUserMessage),
              );
              quiet_steps = 0;
              reminders += 1;
          }
      }
      Ok(())
  }
  ```
</CodeGroup>

## Yang akan Anda perhatikan

* **Pengaturan display:** Dengan `"updates"`, setiap blok `thinking` yang berisi teks adalah pembaruan progres. Dengan `"omitted"`, setiap blok kosong, sehingga hitungannya akan salah.
* **Batas jumlah pengingat:** Jika giliran tetap diam, berhentilah setelah dua atau tiga kali. Claude Sonnet 5.5 dapat membaca teks yang sering muncul setelah hasil alat sebagai “prompt injection” (injeksi prompt).
* **Tidak ada yang dihapus:** Setiap pengingat tetap berada di `messages`, sehingga “prompt cache” (cache prompt) tetap cocok dan blok pemikiran berikutnya tetap valid. [Aturan dan error untuk pesan berlingkup giliran](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#rules-and-errors-for-turn-scoped-messages) memuat aturannya.
* **Tanpa pesan berlingkup giliran:** Jika pesan tersebut tidak tersedia, minta pembaruan rutin di prompt sistem. [Jaga agar pengguna tetap mendapat informasi selama giliran yang panjang](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5-2#keep-users-informed-during-long-turns) memuat kalimat untuk Claude Fable 5.2.
* **Efek yang terukur:** Dalam pengujian Anthropic pada Claude Opus 5.5, pengingat ini kurang lebih mengurangi separuh porsi tugas coding yang memiliki rentang senyap panjang. Biaya tidak berubah secara terukur.
