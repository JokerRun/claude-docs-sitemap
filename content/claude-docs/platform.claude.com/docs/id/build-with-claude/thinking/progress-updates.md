---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 6d8e557bd4c0d7ccacc32e97d62d753b6ac3f34896876a4c6c4f8b102c2f8409
---

---
title: Pembaruan progres
url: https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates
description: Tampilkan catatan singkat yang ditulis Claude di antara pemanggilan alat, dan tetap sembunyikan penalarannya.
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

> **Pengaturan tampilan untuk pembaruan progres masih dalam beta:** Kirim beta `thinking-display-updates-2026-08-18` bersama setiap permintaan.

**Dukungan API**: Penggunaan berbeda menurut produk.

* **Messages API**: Atur `thinking.display` ke `"updates"`.
* **Managed Agents**: Tidak tersedia. Agen tidak memiliki field `thinking`, sehingga tidak memiliki pengaturan tampilan.

Biarkan Claude membantu Anda dengan halaman ini

Tambahkan ke proyek saya:

```text
/claude-api tampilkan pembaruan progres di agen proyek ini, sebagaimana dijelaskan oleh https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates
```

Explain it:

```text
Baca https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates dan jelaskan bagaimana pembaruan progres akan membantu aplikasi saya
```

“Progress updates” (pembaruan progres) adalah catatan singkat yang ditulis Claude di antara pemanggilan alat, tentang apa yang ditemukannya dan apa yang akan dilakukannya selanjutnya. Catatan ini ditulis untuk orang yang sedang mengamati agen, dan bukan merupakan penalaran. Tampilkan sebagai baris status agar tugas yang panjang tidak terlihat macet.

## Kapan menggunakan pembaruan progres

Gunakan pembaruan progres ketika Anda:

* Memiliki antarmuka agen yang menjadi senyap selama rangkaian panjang pemanggilan alat
* Menginginkan baris status untuk setiap langkah, tanpa penalaran di layar
* Beralih model, dan catatan di antara pemanggilan alat tidak lagi muncul sebagai teks

[Tampilkan ringkasan pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#show-a-summary-of-the-thinking) ketika Anda juga ingin menampilkan penalarannya. Gunakan [judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/titles) ketika Anda menginginkan baris status saat Claude berpikir. Berikan Claude sebuah [alat kustom](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools) yang mengirim pesan ketika orang membutuhkan teks persis di tengah proses, seperti kode.

Pengaturan tampilan untuk pembaruan progres hanya tersedia di Messages API. Dengan Managed Agents, ikuti progres agen dengan [event sesi](https://platform.claude.com/docs/id/managed-agents/events-and-streaming).

## Apa yang dilakukan pembaruan progres

Pembaruan progres dikembalikan sebagai blok pemikiran tersendiri, tepat sebelum pemanggilan alat yang diperkenalkannya. Secara default, blok tersebut kosong, sehingga aplikasi yang hanya menampilkan blok teks terlihat senyap. Satu nilai `thinking.display` mengisi pembaruan tersebut dan membiarkan blok penalaran kosong.

![Percakapan: di antara dua pemanggilan alat, Claude menulis pembaruan progres yang ditampilkan aplikasi sebagai baris status](https://platform.claude.com/docs/id/images/progress-updates-conversation.svg)

Percakapan dengan dua pemanggilan alat. Pengguna bertanya mengapa login gagal setelah satu jam. Claude memanggil read\_file pada auth.py, aplikasi Anda menjalankannya, dan hasilnya menyatakan bahwa token berlaku selama 3.600 detik. Claude lalu menulis pembaruan progres, yang ditampilkan aplikasi sebagai baris status: token di auth.py berlaku satu jam, dan Claude sedang memeriksa apakah session.py memperbaruinya. Claude memanggil read\_file pada session.py, dan hasilnya tidak menunjukkan pemanggilan pembaruan. Claude menjawab bahwa jalur percobaan ulang tidak pernah memperbarui token yang kedaluwarsa.

Tersedia pada model termasuk Claude Fable 5.2 dan Claude Opus 5.6. Lihat [Ketersediaan](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates#feature-availability) untuk semua model yang didukung.

## Tampilkan pembaruan progres

Atur `display` ke `"updates"`, kirim beta, dan tampilkan setiap blok pemikiran yang memiliki teks. Permintaan ini mengembalikan hasil alat, dan prompt sistemnya meminta catatan sebelum setiap pemanggilan.

<CodeGroup>
  ```bash cURL wrap
  # Token berasal dari ant auth login. Workload atau pemegang kunci mengirimkan kredensialnya sendiri.
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: thinking-display-updates-2026-08-18" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-5",
      "max_tokens": 16000,
      "thinking": {"type": "adaptive", "display": "updates"},
      "system": "Before each tool call, say what you found and what comes next.",
      "tools": [{
        "name": "read_file",
        "description": "Read a file in the repository.",
        "input_schema": {
          "type": "object",
          "properties": {"path": {"type": "string"}},
          "required": ["path"]
        }
      }],
      "messages": [
        {"role": "user", "content": "Logins fail after an hour. Find out why."},
        {"role": "assistant", "content": [{
          "type": "tool_use",
          "id": "toolu_01D7FLrfh4GYq7yT1ULFeyMV",
          "name": "read_file",
          "input": {"path": "auth.py"}
        }]},
        {"role": "user", "content": [{
          "type": "tool_result",
          "tool_use_id": "toolu_01D7FLrfh4GYq7yT1ULFeyMV",
          "content": "from session import retry  # tokens last 3600s"
        }]}
      ]
    }'
  ```

  ```bash CLI
  ant beta:messages create \
    --beta thinking-display-updates-2026-08-18 <<'YAML'
  model: claude-opus-5-5
  max_tokens: 16000
  thinking:
    type: adaptive
    display: updates
  system: Before each tool call, say what you found and what comes next.
  tools:
    - name: read_file
      description: Read a file in the repository.
      input_schema:
        type: object
        properties:
          path: {type: string}
        required: [path]
  messages:
    - role: user
      content: Logins fail after an hour. Find out why.
    - role: assistant
      content:
        - type: tool_use
          id: toolu_01D7FLrfh4GYq7yT1ULFeyMV
          name: read_file
          input: {path: auth.py}
    - role: user
      content:
        - type: tool_result
          tool_use_id: toolu_01D7FLrfh4GYq7yT1ULFeyMV
          content: "from session import retry  # tokens last 3600s"
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  tool_use_id = "toolu_01D7FLrfh4GYq7yT1ULFeyMV"

  response = client.beta.messages.create(
      model="claude-opus-5-5",
      max_tokens=16000,
      thinking={"type": "adaptive", "display": "updates"},
      betas=["thinking-display-updates-2026-08-18"],
      system="Before each tool call, say what you found and what comes next.",
      tools=[
          {
              "name": "read_file",
              "description": "Read a file in the repository.",
              "input_schema": {
                  "type": "object",
                  "properties": {"path": {"type": "string"}},
                  "required": ["path"],
              },
          }
      ],
      messages=[
          {
              "role": "user",
              "content": "Logins fail after an hour. Find out why.",
          },
          # Respons pertama Claude. Kirimkan kembali secara utuh, beserta
          # blok thinking apa pun.
          {
              "role": "assistant",
              "content": [
                  {
                      "type": "tool_use",
                      "id": tool_use_id,
                      "name": "read_file",
                      "input": {"path": "auth.py"},
                  }
              ],
          },
          {
              "role": "user",
              "content": [
                  {
                      "type": "tool_result",
                      "tool_use_id": tool_use_id,
                      "content": ("from session import retry  # tokens last 3600s"),
                  }
              ],
          },
      ],
  )

  for block in response.content:
      match block.type:
          case "thinking" if block.thinking:
              print(f"Update: {block.thinking}")
          case "tool_use":
              print(f"Tool call: {block.name}")
          case "text":
              print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const toolUseId = "toolu_01D7FLrfh4GYq7yT1ULFeyMV";

  const response = await client.beta.messages.create({
    model: "claude-opus-5-5",
    max_tokens: 16000,
    thinking: { type: "adaptive", display: "updates" },
    betas: ["thinking-display-updates-2026-08-18"],
    system: "Before each tool call, say what you found and what comes next.",
    tools: [
      {
        name: "read_file",
        description: "Read a file in the repository.",
        input_schema: {
          type: "object",
          properties: { path: { type: "string" } },
          required: ["path"]
        }
      }
    ],
    messages: [
      { role: "user", content: "Logins fail after an hour. Find out why." },
      // Respons pertama Claude. Kirim kembali secara utuh, termasuk blok thinking apa pun.
      {
        role: "assistant",
        content: [
          {
            type: "tool_use",
            id: toolUseId,
            name: "read_file",
            input: { path: "auth.py" }
          }
        ]
      },
      {
        role: "user",
        content: [
          {
            type: "tool_result",
            tool_use_id: toolUseId,
            content: "from session import retry  # tokens last 3600s"
          }
        ]
      }
    ]
  });

  for (const block of response.content) {
    switch (block.type) {
      case "thinking":
        if (block.thinking) {
          console.log(`Update: ${block.thinking}`);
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

  var response = await client.Beta.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 16000,
      Thinking = new BetaThinkingConfigAdaptive { Display = Display.Updates },
      Betas = [AnthropicBeta.ThinkingDisplayUpdates2026_08_18],
      System = "Before each tool call, say what you found and what comes next.",
      Tools =
      [
          new BetaTool
          {
              Name = "read_file",
              Description = "Read a file in the repository.",
              InputSchema = new InputSchema
              {
                  Properties = new Dictionary<string, JsonElement>
                  {
                      ["path"] = JsonSerializer.SerializeToElement(
                          new { type = "string" }),
                  },
                  Required = ["path"],
              },
          },
      ],
      Messages =
      [
          new BetaUserMessageParam
          {
              Content = "Logins fail after an hour. Find out why.",
          },
          // Respons pertama Claude. Kirim kembali secara utuh, beserta
          // semua blok thinking.
          new BetaAssistantMessageParam
          {
              Content = new List<BetaContentBlockParam>
              {
                  new BetaToolUseBlockParam
                  {
                      ID = toolUseId,
                      Name = "read_file",
                      Input = new Dictionary<string, JsonElement>
                      {
                          ["path"] =
                              JsonSerializer.SerializeToElement("auth.py"),
                      },
                  },
              },
          },
          new BetaUserMessageParam
          {
              Content = new List<BetaContentBlockParam>
              {
                  new BetaToolResultBlockParam(toolUseId)
                  {
                      Content = "from session import retry  # tokens last 3600s",
                  },
              },
          },
      ],
  });

  foreach (var block in response.Content)
  {
      if (block.TryPickThinking(out var thinking) && thinking.Thinking != "")
      {
          Console.WriteLine($"Update: {thinking.Thinking}");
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

  question := "Logins fail after an hour. Find out why."
  toolUseID := "toolu_01D7FLrfh4GYq7yT1ULFeyMV"
  toolInput := map[string]any{"path": "auth.py"}
  toolResult := "from session import retry  # tokens last 3600s"

  params := anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_5,
  	MaxTokens: 16000,
  	Thinking: anthropic.BetaThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.BetaThinkingConfigAdaptiveParam{
  			Display: anthropic.BetaThinkingConfigAdaptiveDisplayUpdates,
  		},
  	},
  	Betas: []anthropic.AnthropicBeta{
  		anthropic.AnthropicBetaThinkingDisplayUpdates2026_08_18,
  	},
  	System: []anthropic.BetaTextBlockParam{{
  		Text: "Before each tool call, say what you found " +
  			"and what comes next.",
  	}},
  	Tools: []anthropic.BetaToolUnionParam{{
  		OfTool: &anthropic.BetaToolParam{
  			Name: "read_file",
  			Description: anthropic.String(
  				"Read a file in the repository.",
  			),
  			InputSchema: anthropic.BetaToolInputSchemaParam{
  				Properties: map[string]any{
  					"path": map[string]any{"type": "string"},
  				},
  				Required: []string{"path"},
  			},
  		},
  	}},
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(question)),
  		// Respons pertama Claude. Kirimkan kembali secara utuh, beserta
  		// blok thinking apa pun.
  		{OfAssistant: &anthropic.BetaAssistantMessageParam{
  			Content: []anthropic.BetaContentBlockParamUnion{
  				anthropic.NewBetaToolUseBlock(
  					toolUseID, toolInput, "read_file",
  				),
  			},
  		}},
  		anthropic.NewBetaUserMessage(
  			anthropic.NewBetaToolResultBlock(toolUseID, toolResult, false),
  		),
  	},
  }
  response, err := client.Beta.Messages.New(context.Background(), params)
  if err != nil {
  	log.Fatal(err)
  }

  for _, block := range response.Content {
  	switch block := block.AsAny().(type) {
  	case anthropic.BetaThinkingBlock:
  		if block.Thinking != "" {
  			fmt.Println("Update:", block.Thinking)
  		}
  	case anthropic.BetaToolUseBlock:
  		fmt.Println("Tool call:", block.Name)
  	case anthropic.BetaTextBlock:
  		fmt.Println(block.Text)
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  String toolUseId = "toolu_01D7FLrfh4GYq7yT1ULFeyMV";

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_5)
      .maxTokens(16000L)
      .thinking(BetaThinkingConfigAdaptive.builder()
          .display(BetaThinkingConfigAdaptive.Display.UPDATES)
          .build())
      .addBeta(AnthropicBeta.THINKING_DISPLAY_UPDATES_2026_08_18)
      .system(
          "Before each tool call, say what you found and what comes next.")
      .addTool(BetaTool.builder()
          .name("read_file")
          .description("Read a file in the repository.")
          .inputSchema(BetaTool.InputSchema.builder()
              .properties(
                  JsonValue.from(Map.of("path", Map.of("type", "string"))))
              .required(List.of("path"))
              .build())
          .build())
      .addUserMessage("Logins fail after an hour. Find out why.")
      // Respons pertama Claude. Kirim kembali secara utuh, beserta
      // semua blok thinking.
      .addAssistantMessageOfContentBlockParams(List.of(
          BetaContentBlockParam.ofToolUse(BetaToolUseBlockParam.builder()
              .id(toolUseId)
              .name("read_file")
              .input(BetaToolUseBlockParam.Input.builder()
                  .putAdditionalProperty("path", JsonValue.from("auth.py"))
                  .build())
              .build())))
      .addUserMessageOfContentBlockParams(List.of(
          BetaContentBlockParam.ofToolResult(
              BetaToolResultBlockParam.builder()
                  .toolUseId(toolUseId)
                  .content("from session import retry  # tokens last 3600s")
                  .build())))
      .build();

  BetaMessage response = client.beta().messages().create(params);

  for (var block : response.content()) {
      block.thinking()
          .filter(thinking -> !thinking.thinking().isEmpty())
          .ifPresent(
              thinking -> IO.println("Update: " + thinking.thinking()));
      block.toolUse().ifPresent(
          toolUse -> IO.println("Tool call: " + toolUse.name()));
      block.text().ifPresent(text -> IO.println(text.text()));
  }
  ```

  ```php PHP
  $client = new Client();

  $toolUseId = 'toolu_01D7FLrfh4GYq7yT1ULFeyMV';

  $response = $client->beta->messages->create(
      model: Model::CLAUDE_OPUS_5_5,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive', 'display' => 'updates'],
      betas: [AnthropicBeta::THINKING_DISPLAY_UPDATES_2026_08_18],
      system: 'Before each tool call, say what you found and what comes next.',
      tools: [[
          'name' => 'read_file',
          'description' => 'Read a file in the repository.',
          'inputSchema' => [
              'type' => 'object',
              'properties' => ['path' => ['type' => 'string']],
              'required' => ['path'],
          ],
      ]],
      messages: [
          [
              'role' => 'user',
              'content' => 'Logins fail after an hour. Find out why.',
          ],
          // Respons pertama Claude. Kirim kembali secara utuh, beserta
          // blok thinking apa pun.
          ['role' => 'assistant', 'content' => [[
              'type' => 'tool_use',
              'id' => $toolUseId,
              'name' => 'read_file',
              'input' => ['path' => 'auth.py'],
          ]]],
          ['role' => 'user', 'content' => [[
              'type' => 'tool_result',
              'toolUseID' => $toolUseId,
              'content' => 'from session import retry  # tokens last 3600s',
          ]]],
      ],
  );

  foreach ($response->content as $block) {
      switch (true) {
          case $block instanceof \Anthropic\Beta\Messages\BetaThinkingBlock:
              if ($block->thinking !== '') {
                  echo "Update: {$block->thinking}\n";
              }
              break;
          case $block instanceof \Anthropic\Beta\Messages\BetaToolUseBlock:
              echo "Tool call: {$block->name}\n";
              break;
          case $block instanceof \Anthropic\Beta\Messages\BetaTextBlock:
              echo $block->text, PHP_EOL;
              break;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  tool_use_id = "toolu_01D7FLrfh4GYq7yT1ULFeyMV"

  response = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 16_000,
    thinking: {type: :adaptive, display: :updates},
    betas: [Anthropic::AnthropicBeta::THINKING_DISPLAY_UPDATES_2026_08_18],
    system_: "Before each tool call, say what you found and what comes next.",
    tools: [
      {
        name: "read_file",
        description: "Read a file in the repository.",
        input_schema: {
          type: "object",
          properties: {path: {type: "string"}},
          required: ["path"]
        }
      }
    ],
    messages: [
      {role: "user", content: "Logins fail after an hour. Find out why."},
      # Respons pertama Claude. Kirimkan kembali secara utuh, termasuk blok thinking apa pun.
      {
        role: "assistant",
        content: [
          {
            type: "tool_use",
            id: tool_use_id,
            name: "read_file",
            input: {path: "auth.py"}
          }
        ]
      },
      {
        role: "user",
        content: [
          {
            type: "tool_result",
            tool_use_id: tool_use_id,
            content: "from session import retry  # tokens last 3600s"
          }
        ]
      }
    ]
  )

  response.content.each do |block|
    case block
    when Anthropic::Models::Beta::BetaThinkingBlock
      puts "Update: #{block.thinking}" unless block.thinking.empty?
    when Anthropic::Models::Beta::BetaToolUseBlock
      puts "Tool call: #{block.name}"
    when Anthropic::Models::Beta::BetaTextBlock
      puts block.text
    end
  end
  ```

  ```rust Rust
  // cargo add anthropic schemars serde_json --features anthropic/schemars
  // ...
  #[derive(JsonSchema)]
  struct ReadFile {
      path: String,
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let tool_use_id = "toolu_01D7FLrfh4GYq7yT1ULFeyMV";

      let tool =
          BetaTool::for_type::<ReadFile>("read_file").description("Read a file in the repository.");

      let tool_use = BetaToolUseBlockParam::builder()
          .id(tool_use_id)
          .name("read_file")
          .input(json!({"path": "auth.py"}))
          .build();
      let tool_result = BetaToolResultBlockParam::new(tool_use_id)
          .content("from session import retry  # tokens last 3600s");

      let thinking = BetaThinkingConfigAdaptive::new().display(BetaThinkingDisplayMode::Updates);
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_5)
          .max_tokens(16_000)
          .thinking(thinking)
          .add_beta(AnthropicBeta::ThinkingDisplayUpdates2026_08_18)
          .system("Before each tool call, say what you found and what comes next.")
          .add_tool(tool)
          .messages([
              BetaMessageParam::user("Logins fail after an hour. Find out why."),
              // Respons pertama Claude. Kirim kembali secara utuh, beserta
              // semua blok thinking.
              BetaMessageParam::assistant(vec![tool_use]),
              BetaMessageParam::user(vec![tool_result]),
          ])
          .build();
      let response = client.beta().messages().create(params).await?;

      for block in &response.content {
          match block {
              BetaContentBlock::Thinking(block) if !block.thinking.is_empty() => {
                  println!("Update: {}", block.thinking)
              }
              BetaContentBlock::ToolUse(block) => {
                  println!("Tool call: {}", block.name)
              }
              BetaContentBlock::Text(block) => println!("{}", block.text),
              _ => {}
          }
      }
      Ok(())
  }
  ```
</CodeGroup>

Claude dapat melewatkan pembaruan progres atau menulis komentar singkat sebagai blok teks, jadi tangani kedua kasus tersebut.

## Kirim kembali pembaruan

Tambahkan seluruh respons ke `messages`, seperti halnya blok pemikiran lainnya. Teks pembaruan progres adalah ringkasan, dan blok tersebut memberikan catatan lengkapnya kepada Claude pada permintaan berikutnya.

## Minta lebih banyak pembaruan

Sebutkan di prompt sistem kapan Anda menginginkan pembaruan progres, misalnya sebelum pemanggilan alat pertama dan di akhir. Claude menulis lebih sedikit pada [effort](https://platform.claude.com/docs/id/build-with-claude/effort) yang lebih tinggi dan dalam rantai pemanggilan yang panjang. Jika sebuah giliran masih senyap, ikuti [Mengingatkan agen yang diam untuk mengirim pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/examples/reminding-a-quiet-agent-to-send-progress-updates).

## Pertimbangan

* **Biaya:** Pembaruan progres ditagih sebagai token output dengan panjang penuhnya, baik Anda menampilkannya maupun tidak. [Harga pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/pricing) memuat field penggunaan.
* **Waktu:** Dalam stream, jeda beberapa detik sebelum pembaruan progres adalah hal yang normal.
* **Respons yang terputus:** Respons yang terpotong dapat diakhiri dengan pembaruan progres yang menyatakan hal tersebut. [Referensi pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates/reference) menunjukkan cara melanjutkannya.
* **Fitur terkait:** [Pemikiran berselang](https://platform.claude.com/docs/id/build-with-claude/thinking/interleaved) adalah penalaran di antara pemanggilan alat. Sebuah respons dapat memiliki pemikiran berselang, pembaruan progres, atau keduanya.

## Referensi

<CardGroup cols={2}>
  <Card title="Referensi pembaruan progres" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates/reference">
    Model mana yang menulis pembaruan progres, di mana posisi blok-bloknya, bagaimana blok tersebut di-stream, dan cara menangani respons yang berhenti lebih awal.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Mengingatkan agen yang diam untuk mengirim pembaruan progres" icon="message" href="https://platform.claude.com/docs/id/build-with-claude/thinking/examples/reminding-a-quiet-agent-to-send-progress-updates">
    Hitung langkah pemanggilan alat yang senyap, dan kirim pesan sistem yang berlingkup giliran yang meminta Claude memberikan pembaruan.
  </Card>
</CardGroup>

## Ketersediaan

Pembaruan progres dalam versi beta di model tertentu dan layak untuk retensi data nol.

### Dukungan API

* **[Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages)**: Atur `thinking.display` ke `"updates"`.
* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Tidak tersedia. Agen tidak memiliki field `thinking`, sehingga tidak memiliki pengaturan tampilan.

#### Claude API, [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview) |

#### [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Opus 5.5, Claude Sonnet 5.5 |

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Sonnet 5.6, Claude Sonnet 5.5 |

1. Kirim beta dalam array `anthropic_beta` pada body permintaan.

#### [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Sonnet 5.6, Claude Sonnet 5.5 |

#### [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | Claude Opus 5.5, Claude Sonnet 5.6, Claude Sonnet 5.5 |

### Header beta yang diperlukan

[Ikhtisar header beta](https://platform.claude.com/docs/id/api/beta-headers)

Header beta memungkinkan Anda mengakses fitur eksperimental dan kemampuan model baru sebelum menjadi bagian dari API standar.

* `thinking-display-updates-2026-08-18`

### Penanganan data

[Ikhtisar penanganan data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility)

| Item | Retensi data nol |
| ----- | ----- |
| Status | Layak (pembatasan berlaku untuk [Model yang dicakup](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)) |

Endpoint yang berlaku:

* `/v1/messages` dengan `thinking`
