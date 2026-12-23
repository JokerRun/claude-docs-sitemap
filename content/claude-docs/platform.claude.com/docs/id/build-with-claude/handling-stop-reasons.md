---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 30ada5be4bc2dda92394dc30a668bf1b342abca9bdf36b95143ceb2f638e9d56
---

---
title: Alasan berhenti dan fallback
url: https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons
description: Pelajari arti setiap nilai stop_reason dan cara menangani pemotongan, penggunaan alat, giliran yang dijeda, dan penolakan dalam aplikasi Anda.
---

Setiap respons Messages API menyertakan field [`stop_reason`](https://platform.claude.com/docs/id/api/messages/create#message.stop_reason) yang memberi tahu Anda mengapa Claude berhenti menghasilkan output. Periksa field ini untuk memutuskan apakah akan menggunakan respons apa adanya, melanjutkan percakapan, mencoba ulang, atau beralih (fallback) ke model lain.

Untuk skema respons lengkap, lihat [referensi Messages API](https://platform.claude.com/docs/id/api/messages/create).

## Referensi cepat

| Nilai | Kapan terjadi | Apa yang harus dilakukan |
| ----- | ----- | ----- |
| [`end_turn`](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#end-turn) | Claude menyelesaikan responsnya secara alami. | Gunakan responsnya. Dengan alat asinkron, panggilan alat mungkin masih berjalan: [kirim hasil panggilan tersebut ketika sudah siap](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#continue-after-claude-ends-its-turn). |
| [`max_tokens`](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#max-tokens) | Respons mencapai batas `max_tokens` Anda. | Naikkan `max_tokens` atau [lanjutkan respons](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#ensuring-complete-responses). |
| [`stop_sequence`](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#stop-sequence) | Claude mengeluarkan salah satu `stop_sequences` Anda. | Baca `stop_sequence` untuk melihat mana yang terpicu. |
| [`tool_use`](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#tool-use) | Claude sedang memanggil alat. | Jalankan alat dan kembalikan hasilnya. Panggilan alat server yang masih belum memiliki blok hasilnya akan selesai dalam respons berikutnya. |
| [`pause_turn`](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#pause-turn) | Loop alat server mencapai batas iterasinya. | Kirim kembali konten asisten untuk melanjutkan. |
| [`refusal`](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#refusal) | Claude menolak untuk merespons. | Baca `stop_details` dan [coba ulang pada model fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback). |
| [`model_context_window_exceeded`](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#model-context-window-exceeded) | Respons memenuhi jendela konteks model. | Perlakukan respons sebagai terpotong. |
| [`server_timeout`](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#server-timeout) (beta) | API mengakhiri permintaan yang mengaktifkan Resumable Messages pada atau sebelum [server timeout](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#server-timeout) permintaan tersebut. | Perlakukan respons sebagai terpotong. [Lanjutkan giliran](https://platform.claude.com/docs/id/build-with-claude/resumption#resume-a-turn) jika `stop_details.resumption` memiliki tipe `available`. |
| [`schema_enforcement_failed`](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#schema-enforcement-failed) | Pada [model yang lebih baru dari Claude 5.5](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/later-models), output tidak pernah cocok dengan skema Anda. | Buang respons tersebut, dan jangan jalankan panggilan alatnya. |

Dengan Resumable Messages, yang masih dalam tahap beta, satu giliran dapat mencakup beberapa permintaan. Jika sebuah permintaan mengaktifkannya, ikuti [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption) alih-alih langkah dan contoh di halaman ini untuk `max_tokens`, `tool_use`, `pause_turn`, `refusal`, dan `model_context_window_exceeded`.

## Field stop\_reason

Field `stop_reason` adalah bagian dari setiap respons Messages API yang berhasil. Tidak seperti error, yang menunjukkan kegagalan dalam memproses permintaan Anda, `stop_reason` memberi tahu Anda mengapa Claude menyelesaikan pembuatan responsnya.

```json Example response
{
  "id": "msg_01234",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "Here's the answer to your question..."
    }
  ],
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "stop_details": null,
  "usage": {
    "input_tokens": 100,
    "output_tokens": 50
  }
}
```

## Nilai alasan berhenti

### end\_turn

Alasan berhenti yang paling umum. Menunjukkan bahwa Claude menyelesaikan responsnya secara alami.

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [{"role": "user", "content": "Hello!"}]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello!"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello!"}],
  )
  if response.stop_reason == "end_turn":
      # Proses respons lengkap
      for block in response.content:
          if block.type == "text":
              print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello!" }]
  });

  if (response.stop_reason === "end_turn") {
    // Proses respons lengkap
    const textBlock = response.content.find((block) => block.type === "text");
    console.log(textBlock?.text);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello!" }]
  });

  if (response.StopReason == "end_turn")
  {
      // Proses respons lengkap
      foreach (var block in response.Content)
      {
          if (block.TryPickText(out var textBlock))
          {
              Console.WriteLine(textBlock.Text);
          }
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Hello!")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }

  if response.StopReason == "end_turn" {
  	// Proses respons lengkap
  	for _, block := range response.Content {
  		if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
  			fmt.Println(textBlock.Text)
  		}
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  Message response = client.messages().create(
      MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024L)
          .addUserMessage("Hello!")
          .build()
  );

  if (response.stopReason().map(StopReason.END_TURN::equals).orElse(false)) {
      // Proses respons lengkap
      response.content().stream()
          .flatMap(block -> block.text().stream())
          .forEach(textBlock -> IO.println(textBlock.text()));
  }
  ```

  ```php PHP
  $client = new Client();

  $response = $client->messages->create(
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello!']],
      model: 'claude-opus-5-6',
  );

  if ($response->stopReason === 'end_turn') {
      // Proses respons lengkap
      foreach ($response->content as $block) {
          if ($block->type === 'text') {
              echo $block->text, PHP_EOL;
          }
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello!" }]
  )

  if response.stop_reason == :end_turn
    # Proses respons lengkap
    response.content.each do |block|
      puts block.text if block.type == :text
    end
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = MessageParam::user("Hello!");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      .messages([question])
      .build();
  let response = client.messages().create(params).await?;

  if response.stop_reason == Some(StopReason::EndTurn) {
      // Proses respons lengkap
      println!("{}", response.text());
  }
  ```
</CodeGroup>

Jika Anda menggunakan [alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools), Claude dapat mengakhiri gilirannya sementara panggilan alat yang Anda jawab dengan `status: "running"` belum selesai. Contoh-contoh di halaman ini tidak menunggu panggilan semacam itu, jadi ikuti [Lanjutkan setelah Claude mengakhiri gilirannya](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#continue-after-claude-ends-its-turn) di Menjadikan panggilan alat asinkron sebagai gantinya.

<Accordion title="Respons kosong dengan end_turn">
  Terkadang Claude mengembalikan respons kosong (tepat 2–3 token tanpa konten) dengan `stop_reason: "end_turn"`. Hal ini biasanya terjadi ketika Claude menentukan bahwa giliran assistant sudah selesai, terutama setelah hasil alat.

  **Penyebab umum:**

  * Menambahkan blok teks tepat setelah hasil alat (riwayat kemudian menunjukkan teks pengguna setelah setiap hasil alat, sehingga Claude mengakhiri gilirannya untuk mengikuti pola tersebut)
  * Mengirim kembali respons Claude yang sudah selesai tanpa menambahkan apa pun (Claude sudah menentukan bahwa ia selesai, jadi ia akan tetap selesai)

  **Cara mencegah respons kosong:**

  <CodeGroup exclude="shell">
    ```python Python
    # SALAH: Menambahkan teks langsung setelah tool_result
    messages = [
        {"role": "user", "content": "Calculate the sum of 1234 and 5678"},
        {
            "role": "assistant",
            "content": [
                {
                    "type": "tool_use",
                    "id": "toolu_123",
                    "name": "calculator",
                    "input": {"operation": "add", "a": 1234, "b": 5678},
                }
            ],
        },
        {
            "role": "user",
            "content": [
                {"type": "tool_result", "tool_use_id": "toolu_123", "content": "6912"},
                {
                    "type": "text",
                    "text": "Here's the result",  # Don't add text after tool_result
                },
            ],
        },
    ]

    # BENAR: Kirim hasil alat secara langsung tanpa teks tambahan
    messages = [
        {"role": "user", "content": "Calculate the sum of 1234 and 5678"},
        {
            "role": "assistant",
            "content": [
                {
                    "type": "tool_use",
                    "id": "toolu_123",
                    "name": "calculator",
                    "input": {"operation": "add", "a": 1234, "b": 5678},
                }
            ],
        },
        {
            "role": "user",
            "content": [
                {"type": "tool_result", "tool_use_id": "toolu_123", "content": "6912"}
            ],
        },  # Only the tool_result, no additional text
    ]
    ```

    ```typescript TypeScript
    // SALAH: Menambahkan teks langsung setelah tool_result
    let messages: Anthropic.MessageParam[] = [
      { role: "user", content: "Calculate the sum of 1234 and 5678" },
      {
        role: "assistant",
        content: [
          {
            type: "tool_use",
            id: "toolu_123",
            name: "calculator",
            input: { operation: "add", a: 1234, b: 5678 }
          }
        ]
      },
      {
        role: "user",
        content: [
          { type: "tool_result", tool_use_id: "toolu_123", content: "6912" },
          { type: "text", text: "Here's the result" } // Don't add text after tool_result
        ]
      }
    ];

    // BENAR: Kirim hasil alat secara langsung tanpa teks tambahan
    messages = [
      { role: "user", content: "Calculate the sum of 1234 and 5678" },
      {
        role: "assistant",
        content: [
          {
            type: "tool_use",
            id: "toolu_123",
            name: "calculator",
            input: { operation: "add", a: 1234, b: 5678 }
          }
        ]
      },
      {
        role: "user",
        // Hanya tool_result, tanpa teks tambahan
        content: [{ type: "tool_result", tool_use_id: "toolu_123", content: "6912" }]
      }
    ];
    ```

    ```csharp C#
    using System.Text.Json;
    using Anthropic.Models.Messages;

    var input = JsonSerializer.Deserialize<Dictionary<string, JsonElement>>(
        """{"operation":"add","a":1234,"b":5678}"""
    )!;

    // SALAH: Menambahkan teks langsung setelah tool_result
    List<MessageParam> messages =
    [
        new UserMessageParam { Content = "Calculate the sum of 1234 and 5678" },
        new AssistantMessageParam
        {
            Content = new List<ContentBlockParam>
            {
                new ToolUseBlockParam { ID = "toolu_123", Name = "calculator", Input = input }
            }
        },
        new UserMessageParam
        {
            Content = new List<ContentBlockParam>
            {
                new ToolResultBlockParam { ToolUseID = "toolu_123", Content = "6912" },
                new TextBlockParam { Text = "Here's the result" } // Don't add text after tool_result
            }
        }
    ];

    // BENAR: Kirim hasil alat secara langsung tanpa teks tambahan
    messages =
    [
        new UserMessageParam { Content = "Calculate the sum of 1234 and 5678" },
        new AssistantMessageParam
        {
            Content = new List<ContentBlockParam>
            {
                new ToolUseBlockParam { ID = "toolu_123", Name = "calculator", Input = input }
            }
        },
        new UserMessageParam
        {
            // Hanya tool_result, tanpa teks tambahan
            Content = new List<ContentBlockParam>
            {
                new ToolResultBlockParam { ToolUseID = "toolu_123", Content = "6912" }
            }
        }
    ];
    ```

    ```go Go
    input := map[string]any{"operation": "add", "a": 1234, "b": 5678}

    // SALAH: Menambahkan teks langsung setelah tool_result
    messages := []anthropic.MessageParam{
    	anthropic.NewUserMessage(anthropic.NewTextBlock("Calculate the sum of 1234 and 5678")),
    	anthropic.NewAssistantMessage(
    		anthropic.NewToolUseBlock("toolu_123", input, "calculator"),
    	),
    	anthropic.NewUserMessage(
    		anthropic.NewToolResultBlock("toolu_123", "6912", false),
    		anthropic.NewTextBlock("Here's the result"), // Don't add text after tool_result
    	),
    }

    // BENAR: Kirim hasil alat secara langsung tanpa teks tambahan
    messages = []anthropic.MessageParam{
    	anthropic.NewUserMessage(anthropic.NewTextBlock("Calculate the sum of 1234 and 5678")),
    	anthropic.NewAssistantMessage(
    		anthropic.NewToolUseBlock("toolu_123", input, "calculator"),
    	),
    	// Hanya tool_result, tanpa teks tambahan
    	anthropic.NewUserMessage(
    		anthropic.NewToolResultBlock("toolu_123", "6912", false),
    	),
    }
    ```

    ```java Java
    ToolUseBlockParam toolUse = ToolUseBlockParam.builder()
        .id("toolu_123")
        .name("calculator")
        .input(ToolUseBlockParam.Input.builder()
            .putAdditionalProperty("operation", JsonValue.from("add"))
            .putAdditionalProperty("a", JsonValue.from(1234))
            .putAdditionalProperty("b", JsonValue.from(5678))
            .build())
        .build();

    // SALAH: Menambahkan teks langsung setelah tool_result
    List<MessageParam> messages = List.of(
        MessageParam.ofUser("Calculate the sum of 1234 and 5678"),
        MessageParam.ofAssistantOfContentBlockParams(List.of(ContentBlockParam.ofToolUse(toolUse))),
        MessageParam.ofUserOfContentBlockParams(List.of(
            ContentBlockParam.ofToolResult(
                ToolResultBlockParam.builder()
                    .toolUseId("toolu_123")
                    .content("6912")
                    .build()),
            // Jangan tambahkan teks setelah tool_result
            ContentBlockParam.ofText(TextBlockParam.builder()
                .text("Here's the result")
                .build())
        ))
    );

    // BENAR: Kirim hasil alat secara langsung tanpa teks tambahan
    messages = List.of(
        MessageParam.ofUser("Calculate the sum of 1234 and 5678"),
        MessageParam.ofAssistantOfContentBlockParams(List.of(ContentBlockParam.ofToolUse(toolUse))),
        // Hanya tool_result, tanpa teks tambahan
        MessageParam.ofUserOfContentBlockParams(List.of(
            ContentBlockParam.ofToolResult(
                ToolResultBlockParam.builder()
                    .toolUseId("toolu_123")
                    .content("6912")
                    .build())
        ))
    );
    ```

    ```php PHP
    // SALAH: Menambahkan teks langsung setelah tool_result
    $messages = [
        ['role' => 'user', 'content' => 'Calculate the sum of 1234 and 5678'],
        [
            'role' => 'assistant',
            'content' => [
                [
                    'type' => 'tool_use',
                    'id' => 'toolu_123',
                    'name' => 'calculator',
                    'input' => ['operation' => 'add', 'a' => 1234, 'b' => 5678],
                ],
            ],
        ],
        [
            'role' => 'user',
            'content' => [
                ['type' => 'tool_result', 'tool_use_id' => 'toolu_123', 'content' => '6912'],
                // Jangan tambahkan teks setelah tool_result
                ['type' => 'text', 'text' => "Here's the result"],
            ],
        ],
    ];

    // BENAR: Kirim hasil alat secara langsung tanpa teks tambahan
    $messages = [
        ['role' => 'user', 'content' => 'Calculate the sum of 1234 and 5678'],
        [
            'role' => 'assistant',
            'content' => [
                [
                    'type' => 'tool_use',
                    'id' => 'toolu_123',
                    'name' => 'calculator',
                    'input' => ['operation' => 'add', 'a' => 1234, 'b' => 5678],
                ],
            ],
        ],
        [
            'role' => 'user',
            // Hanya tool_result, tanpa teks tambahan
            'content' => [
                ['type' => 'tool_result', 'tool_use_id' => 'toolu_123', 'content' => '6912'],
            ],
        ],
    ];
    ```

    ```ruby Ruby
    # SALAH: Menambahkan teks langsung setelah tool_result
    messages = [
      { role: "user", content: "Calculate the sum of 1234 and 5678" },
      {
        role: "assistant",
        content: [
          {
            type: "tool_use",
            id: "toolu_123",
            name: "calculator",
            input: { operation: "add", a: 1234, b: 5678 }
          }
        ]
      },
      {
        role: "user",
        content: [
          { type: "tool_result", tool_use_id: "toolu_123", content: "6912" },
          # Jangan tambahkan teks setelah tool_result
          { type: "text", text: "Here's the result" }
        ]
      }
    ]

    # BENAR: Kirim hasil alat secara langsung tanpa teks tambahan
    messages = [
      { role: "user", content: "Calculate the sum of 1234 and 5678" },
      {
        role: "assistant",
        content: [
          {
            type: "tool_use",
            id: "toolu_123",
            name: "calculator",
            input: { operation: "add", a: 1234, b: 5678 }
          }
        ]
      },
      {
        role: "user",
        # Hanya tool_result, tanpa teks tambahan
        content: [
          { type: "tool_result", tool_use_id: "toolu_123", content: "6912" }
        ]
      }
    ]
    ```

    ```rust Rust
    use anthropic::types::messages::{ContentBlockParam, MessageParam, ToolUseBlockParam};
    use serde_json::json;

    #[tokio::main]
    async fn main() -> anthropic::Result<()> {
        let tool_use = ToolUseBlockParam::builder()
            .id("toolu_123")
            .name("calculator")
            .input(json!({ "operation": "add", "a": 1234, "b": 5678 }))
            .build();

        // SALAH: Menambahkan teks tepat setelah tool_result
        let messages = [
            MessageParam::user("Calculate the sum of 1234 and 5678"),
            MessageParam::assistant([tool_use.clone()]),
            MessageParam::user([
                ContentBlockParam::tool_result("toolu_123", "6912"),
                ContentBlockParam::text("Here's the result"), // Don't add text after tool_result
            ]),
        ];

        // BENAR: Kirim hasil alat secara langsung tanpa teks tambahan
        let messages = [
            MessageParam::user("Calculate the sum of 1234 and 5678"),
            MessageParam::assistant([tool_use]),
            // Hanya tool_result, tanpa teks tambahan
            MessageParam::user([ContentBlockParam::tool_result("toolu_123", "6912")]),
        ];
        Ok(())
    }
    ```
  </CodeGroup>

  Jika Anda menggunakan alat asinkron dan panggilan alat masih berjalan, jangan gunakan prompt lanjutan berikut. Sebagai gantinya, lihat [Jika responsnya kosong](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#if-the-response-is-empty) di Menjadikan panggilan alat asinkron.

  Jika Anda masih mendapatkan respons kosong setelah memperbaiki struktur pesan, tambahkan prompt lanjutan dalam pesan pengguna baru alih-alih mencoba ulang dengan respons kosong tersebut:

  <CodeGroup exclude="shell">
    ```python Python
    def handle_empty_response(client, messages):
        response = client.messages.create(
            model="claude-opus-5-6", max_tokens=1024, messages=messages
        )

        # Periksa apakah respons kosong
        if response.stop_reason == "end_turn" and not response.content:
            # SALAH: Jangan hanya mencoba ulang dengan respons kosong
            # Ini tidak akan berhasil karena Claude sudah memutuskan bahwa ia selesai

            # BENAR: Tambahkan prompt lanjutan dalam pesan pengguna BARU
            messages.append({"role": "user", "content": "Please continue"})

            response = client.messages.create(
                model="claude-opus-5-6", max_tokens=1024, messages=messages
            )

        return response
    ```

    ```typescript TypeScript
    async function handleEmptyResponse(
      client: Anthropic,
      messages: Anthropic.MessageParam[]
    ): Promise<Anthropic.Message> {
      let response = await client.messages.create({
        model: "claude-opus-5-6",
        max_tokens: 1024,
        messages
      });

      // Periksa apakah respons kosong
      if (response.stop_reason === "end_turn" && response.content.length === 0) {
        // SALAH: Jangan hanya mencoba ulang dengan respons yang kosong
        // Ini tidak akan berhasil karena Claude sudah memutuskan bahwa ia selesai

        // BENAR: Tambahkan prompt lanjutan dalam pesan pengguna BARU
        messages.push({ role: "user", content: "Please continue" });

        response = await client.messages.create({
          model: "claude-opus-5-6",
          max_tokens: 1024,
          messages
        });
      }

      return response;
    }
    ```

    ```csharp C#
    static async Task<Message> HandleEmptyResponse(AnthropicClient client, List<MessageParam> messages)
    {
        var response = await client.Messages.Create(new MessageCreateParams
        {
            Model = Model.ClaudeOpus5_6,
            MaxTokens = 1024,
            Messages = messages
        });

        // Periksa apakah respons kosong
        if (response.StopReason == "end_turn" && response.Content.Count == 0)
        {
            // BENAR: Tambahkan prompt lanjutan dalam pesan pengguna BARU
            messages.Add(new UserMessageParam { Content = "Please continue" });

            response = await client.Messages.Create(new MessageCreateParams
            {
                Model = Model.ClaudeOpus5_6,
                MaxTokens = 1024,
                Messages = messages
            });
        }

        return response;
    }
    ```

    ```go Go
    func handleEmptyResponse(client anthropic.Client, messages []anthropic.MessageParam) (*anthropic.Message, error) {
    	response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
    		Model:     anthropic.ModelClaudeOpus5_6,
    		MaxTokens: 1024,
    		Messages:  messages,
    	})
    	if err != nil {
    		return nil, err
    	}

    	// Periksa apakah respons kosong
    	if response.StopReason == "end_turn" && len(response.Content) == 0 {
    		// BENAR: Tambahkan prompt lanjutan dalam pesan pengguna BARU
    		messages = append(messages, anthropic.NewUserMessage(anthropic.NewTextBlock("Please continue")))

    		response, err = client.Messages.New(context.TODO(), anthropic.MessageNewParams{
    			Model:     anthropic.ModelClaudeOpus5_6,
    			MaxTokens: 1024,
    			Messages:  messages,
    		})
    		if err != nil {
    			return nil, err
    		}
    	}

    	return response, nil
    }
    ```

    ```java Java
    static Message handleEmptyResponse(AnthropicClient client, List<MessageParam> messages) {
        Message response = client.messages().create(
            MessageCreateParams.builder()
                .model(Model.CLAUDE_OPUS_5_6)
                .maxTokens(1024L)
                .messages(messages)
                .build()
        );

        // Periksa apakah respons kosong
        boolean isEndTurn = response.stopReason().map(StopReason.END_TURN::equals).orElse(false);
        if (isEndTurn && response.content().isEmpty()) {
            // BENAR: Tambahkan prompt lanjutan dalam pesan pengguna BARU
            List<MessageParam> extended = new ArrayList<>(messages);
            extended.add(MessageParam.ofUser("Please continue"));

            response = client.messages().create(
                MessageCreateParams.builder()
                    .model(Model.CLAUDE_OPUS_5_6)
                    .maxTokens(1024L)
                    .messages(extended)
                    .build()
            );
        }

        return response;
    }
    ```

    ```php PHP
    function handle_empty_response(Client $client, array $messages)
    {
        $response = $client->messages->create(
            maxTokens: 1024,
            messages: $messages,
            model: 'claude-opus-5-6',
        );

        // Periksa apakah respons kosong
        if ($response->stopReason === 'end_turn' && count($response->content) === 0) {
            // BENAR: Tambahkan prompt lanjutan dalam pesan pengguna BARU
            $messages[] = ['role' => 'user', 'content' => 'Please continue'];

            $response = $client->messages->create(
                maxTokens: 1024,
                messages: $messages,
                model: 'claude-opus-5-6',
            );
        }

        return $response;
    }
    ```

    ```ruby Ruby
    def handle_empty_response(client, messages)
      response = client.messages.create(
        model: "claude-opus-5-6",
        max_tokens: 1024,
        messages: messages
      )

      # Periksa apakah respons kosong
      if response.stop_reason == :end_turn && response.content.empty?
        # BENAR: Tambahkan prompt lanjutan dalam pesan pengguna BARU
        messages << { role: "user", content: "Please continue" }

        response = client.messages.create(
          model: "claude-opus-5-6",
          max_tokens: 1024,
          messages: messages
        )
      end

      response
    end
    ```

    ```rust Rust
    async fn handle_empty_response(
        client: &Client,
        messages: Vec<MessageParam>,
    ) -> anthropic::Result<Message> {
        let params = MessageCreateParams::builder()
            .model(Model::ClaudeOpus5_6)
            .max_tokens(1024)
            .messages(messages)
            .build();
        let mut response = client.messages().create(&params).await?;

        // Periksa apakah respons kosong
        if response.stop_reason == Some(StopReason::EndTurn) && response.content.is_empty() {
            // SALAH: Jangan hanya mencoba ulang dengan respons kosong
            // Ini tidak akan berhasil karena Claude sudah menentukan bahwa ia telah selesai

            // BENAR: Tambahkan prompt lanjutan dalam pesan pengguna BARU
            let params = params.add_message(MessageParam::user("Please continue"));
            response = client.messages().create(params).await?;
        }

        Ok(response)
    }
    ```
  </CodeGroup>

  **Praktik terbaik:**

  1. **Jangan pernah menambahkan blok teks tepat setelah hasil alat:** Hal ini membentuk pola input pengguna setelah setiap penggunaan alat, dan Claude mengikuti pola tersebut dengan mengakhiri gilirannya.
  2. **Jangan mencoba ulang respons kosong tanpa modifikasi:** Mengirim kembali respons kosong tidak akan membantu.
  3. **Gunakan prompt lanjutan sebagai upaya terakhir:** Hanya jika perbaikan ini tidak menyelesaikan masalah.
</Accordion>

### max\_tokens

Claude berhenti karena mencapai batas [`max_tokens`](https://platform.claude.com/docs/id/api/messages/create#create.max_tokens) yang ditentukan dalam permintaan Anda.

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 10,
      "messages": [{"role": "user", "content": "Explain quantum physics"}]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 10 \
    --message '{role: user, content: "Explain quantum physics"}'
  ```

  ```python Python
  client = anthropic.Anthropic()
  # Permintaan dengan token terbatas
  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=10,
      messages=[{"role": "user", "content": "Explain quantum physics"}],
  )

  if response.stop_reason == "max_tokens":
      # Respons terpotong
      print("Response was cut off at token limit")
      # Pertimbangkan untuk membuat permintaan lain agar dapat melanjutkan
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  // Permintaan dengan token terbatas
  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 10,
    messages: [{ role: "user", content: "Explain quantum physics" }]
  });

  if (response.stop_reason === "max_tokens") {
    // Respons terpotong
    console.log("Response was cut off at token limit");
    // Pertimbangkan untuk membuat permintaan lain guna melanjutkan
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  // Permintaan dengan token terbatas
  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 10,
      Messages = [new UserMessageParam { Content = "Explain quantum physics" }]
  });

  if (response.StopReason == "max_tokens")
  {
      // Respons terpotong
      Console.WriteLine("Response was cut off at token limit");
      // Pertimbangkan untuk membuat permintaan lain guna melanjutkan
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  // Permintaan dengan token terbatas
  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 10,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Explain quantum physics")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }

  if response.StopReason == "max_tokens" {
  	// Respons terpotong
  	fmt.Println("Response was cut off at token limit")
  	// Pertimbangkan untuk membuat permintaan lain guna melanjutkan
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  // Permintaan dengan token terbatas
  Message response = client.messages().create(
      MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(10L)
          .addUserMessage("Explain quantum physics")
          .build()
  );

  if (response.stopReason().map(StopReason.MAX_TOKENS::equals).orElse(false)) {
      // Respons terpotong
      IO.println("Response was cut off at token limit");
      // Pertimbangkan untuk membuat permintaan lain guna melanjutkan
  }
  ```

  ```php PHP
  $client = new Client();

  // Permintaan dengan token terbatas
  $response = $client->messages->create(
      maxTokens: 10,
      messages: [['role' => 'user', 'content' => 'Explain quantum physics']],
      model: Model::CLAUDE_OPUS_5_6,
  );

  if ($response->stopReason === 'max_tokens') {
      // Respons terpotong
      echo 'Response was cut off at token limit', PHP_EOL;
      // Pertimbangkan untuk membuat permintaan lain guna melanjutkan
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  # Permintaan dengan jumlah token terbatas
  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 10,
    messages: [{ role: "user", content: "Explain quantum physics" }]
  )

  if response.stop_reason == :max_tokens
    # Respons terpotong
    puts "Response was cut off at token limit"
    # Pertimbangkan untuk mengirim permintaan lain guna melanjutkan
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  // Permintaan dengan token terbatas
  let question = MessageParam::user("Explain quantum physics");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(10)
      .messages([question])
      .build();
  let response = client.messages().create(params).await?;

  if response.stop_reason == Some(StopReason::MaxTokens) {
      // Respons terpotong
      println!("Response was cut off at token limit");
      // Pertimbangkan untuk membuat permintaan lain guna melanjutkan
  }
  ```
</CodeGroup>

<Accordion title="Blok penggunaan alat yang tidak lengkap">
  Jika respons Claude terpotong karena mencapai batas `max_tokens`, dan respons yang terpotong tersebut berisi blok penggunaan alat yang tidak lengkap, Anda perlu mencoba ulang permintaan dengan nilai `max_tokens` yang lebih tinggi untuk mendapatkan penggunaan alat secara lengkap.

  Tanpa streaming, pada model yang lebih baru dari Claude 5.5, respons menghilangkan [panggilan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use) yang terpotong dan tidak cocok dengan skemanya. `content` kemudian dapat kosong atau hanya berisi pemikiran. Untuk permintaan ini, coba ulang dengan batas yang lebih tinggi setelah setiap penghentian `max_tokens`. Contoh berikut ditujukan untuk alat yang tidak ketat.

  <CodeGroup exclude="shell:cURL, shell:CLI">
    <CodeGroupItem language="cURL">
      Alur kerja ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
    </CodeGroupItem>

    <CodeGroupItem language="CLI">
      Alur kerja ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
    </CodeGroupItem>

    ```python Python
    # Periksa apakah respons terpotong saat penggunaan alat
    if response.stop_reason == "max_tokens":
        # Periksa apakah blok konten terakhir adalah tool_use yang tidak lengkap
        last_block = response.content[-1]
        if last_block.type == "tool_use":
            # Kirim permintaan dengan max_tokens yang lebih tinggi
            response = client.messages.create(
                model="claude-opus-5-6",
                max_tokens=4096,  # Increased limit
                messages=messages,
                tools=tools,
            )
    ```

    ```typescript TypeScript
    // Periksa apakah respons terpotong selama penggunaan alat
    if (response.stop_reason === "max_tokens") {
      // Periksa apakah blok konten terakhir adalah tool_use yang tidak lengkap
      const lastBlock = response.content[response.content.length - 1];
      if (lastBlock.type === "tool_use") {
        // Kirim permintaan dengan max_tokens yang lebih tinggi
        response = await client.messages.create({
          model: "claude-opus-5-6",
          max_tokens: 4096, // Increased limit
          messages: messages,
          tools: tools
        });
      }
    }
    ```

    ```csharp C#
    using System.Linq;
    using Anthropic;
    using Anthropic.Models.Messages;

    AnthropicClient client = new();

    var parameters = new MessageCreateParams
    {
        Model = Model.ClaudeOpus5_6,
        MaxTokens = 1024,
        Messages = messages,
        Tools = tools
    };

    var response = await client.Messages.Create(parameters);

    if (response.StopReason == "max_tokens")
    {
        var lastBlock = response.Content.Last();
        if (lastBlock.TryPickToolUse(out _))
        {
            response = await client.Messages.Create(parameters with { MaxTokens = 4096 });
        }
    }
    ```

    ```go Go
    response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
    	Model:     anthropic.ModelClaudeOpus5_6,
    	MaxTokens: 1024,
    	Messages:  messages,
    	Tools:     tools,
    })
    if err != nil {
    	log.Fatal(err)
    }

    if response.StopReason == "max_tokens" {
    	lastBlock := response.Content[len(response.Content)-1]
    	switch lastBlock.AsAny().(type) {
    	case anthropic.ToolUseBlock:
    		response, err = client.Messages.New(context.TODO(), anthropic.MessageNewParams{
    			Model:     anthropic.ModelClaudeOpus5_6,
    			MaxTokens: 4096,
    			Messages:  messages,
    			Tools:     tools,
    		})
    		if err != nil {
    			log.Fatal(err)
    		}
    	}
    }
    ```

    ```java Java
    // Periksa apakah respons terpotong selama penggunaan alat
    if (response.stopReason().isPresent() && response.stopReason().get().equals(StopReason.MAX_TOKENS)) {
        ContentBlock lastBlock = response.content().get(response.content().size() - 1);
        if (lastBlock.toolUse().isPresent()) {
            // Kirim permintaan dengan max_tokens yang lebih tinggi
            response = client.messages().create(
                MessageCreateParams.builder()
                    .model(Model.CLAUDE_OPUS_5_6)
                    .maxTokens(4096L) // Increased limit
                    .messages(messages)
                    .tools(tools)
                    .build()
            );
        }
    }
    ```

    ```php PHP
    $response = $client->messages->create(
        maxTokens: 1024,
        messages: $messages,
        model: 'claude-opus-5-6',
        tools: $tools,
    );

    if ($response->stopReason === 'max_tokens') {
        $lastBlock = end($response->content);
        if ($lastBlock->type === 'tool_use') {
            $response = $client->messages->create(
                maxTokens: 4096,
                messages: $messages,
                model: 'claude-opus-5-6',
                tools: $tools,
            );
        }
    }
    ```

    ```ruby Ruby
    response = client.messages.create(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 1024,
      messages: messages,
      tools: tools
    )

    if response.stop_reason == :max_tokens
      last_block = response.content.last
      if last_block.type == :tool_use
        response = client.messages.create(
          model: Anthropic::Model::CLAUDE_OPUS_5_6,
          max_tokens: 4096,
          messages: messages,
          tools: tools
        )
      end
    end
    ```

    ```rust Rust
    // cargo add anthropic schemars --features anthropic/schemars
    use anthropic::{
        Client,
        types::messages::{ContentBlock, MessageCreateParams, MessageParam, Model, StopReason, Tool},
    };
    use schemars::JsonSchema;

    #[derive(JsonSchema)]
    struct GetWeather {
        location: String,
    }

    #[tokio::main]
    async fn main() -> anthropic::Result<()> {
        let client = Client::from_env()?;

        let weather_tool = Tool::for_type::<GetWeather>("get_weather")
            .description("Get the current weather in a given location");
        let question = MessageParam::user("What's the weather in San Francisco?");
        let params = MessageCreateParams::builder()
            .model(Model::ClaudeOpus5_6)
            .max_tokens(1024)
            .messages([question])
            .add_tool(weather_tool)
            .build();
        let mut response = client.messages().create(&params).await?;

        // Periksa apakah respons terpotong selama penggunaan alat
        if response.stop_reason == Some(StopReason::MaxTokens)
            && let Some(ContentBlock::ToolUse(_)) = response.content.last()
        {
            // Kirim permintaan dengan max_tokens yang lebih tinggi
            response = client.messages().create(params.max_tokens(4096)).await?;
        }
        Ok(())
    }
    ```
  </CodeGroup>
</Accordion>

### stop\_sequence

Claude menemukan salah satu [stop sequence](https://platform.claude.com/docs/id/api/messages/create#create.stop_sequences) kustom Anda.

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "stop_sequences": ["END", "STOP"],
      "messages": [{"role": "user", "content": "Generate text until you say END"}]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --stop-sequence END --stop-sequence STOP \
    --message '{role: user, content: "Generate text until you say END"}'
  ```

  ```python Python
  client = anthropic.Anthropic()
  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      stop_sequences=["END", "STOP"],
      messages=[{"role": "user", "content": "Generate text until you say END"}],
  )

  if response.stop_reason == "stop_sequence":
      print(f"Stopped at sequence: {response.stop_sequence}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    stop_sequences: ["END", "STOP"],
    messages: [{ role: "user", content: "Generate text until you say END" }]
  });

  if (response.stop_reason === "stop_sequence") {
    console.log(`Stopped at sequence: ${response.stop_sequence}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      StopSequences = ["END", "STOP"],
      Messages = [new UserMessageParam { Content = "Generate text until you say END" }]
  });

  if (response.StopReason == "stop_sequence")
  {
      Console.WriteLine($"Stopped at sequence: {response.StopSequence}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:         anthropic.ModelClaudeOpus5_6,
  	MaxTokens:     1024,
  	StopSequences: []string{"END", "STOP"},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Generate text until you say END")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }

  if response.StopReason == "stop_sequence" {
  	fmt.Printf("Stopped at sequence: %s\n", response.StopSequence)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  Message response = client.messages().create(
      MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024L)
          .addStopSequence("END")
          .addStopSequence("STOP")
          .addUserMessage("Generate text until you say END")
          .build()
  );

  if (response.stopReason().map(StopReason.STOP_SEQUENCE::equals).orElse(false)) {
      IO.println("Stopped at sequence: " + response.stopSequence().orElse(""));
  }
  ```

  ```php PHP
  $client = new Client();

  $response = $client->messages->create(
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Generate text until you say END']],
      model: Model::CLAUDE_OPUS_5_6,
      stopSequences: ['END', 'STOP'],
  );

  if ($response->stopReason === 'stop_sequence') {
      echo "Stopped at sequence: {$response->stopSequence}", PHP_EOL;
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    stop_sequences: ["END", "STOP"],
    messages: [{ role: "user", content: "Generate text until you say END" }]
  )

  if response.stop_reason == :stop_sequence
    puts "Stopped at sequence: #{response.stop_sequence}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = MessageParam::user("Generate text until you say END");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      .messages([question])
      .stop_sequences(["END", "STOP"])
      .build();
  let response = client.messages().create(params).await?;

  if response.stop_reason == Some(StopReason::StopSequence)
      && let Some(sequence) = response.stop_sequence
  {
      println!("Stopped at sequence: {sequence}");
  }
  ```
</CodeGroup>

### tool\_use

Claude sedang memanggil alat yang perlu Anda jalankan.

<Note>
  Untuk sebagian besar implementasi “tool use” (penggunaan alat), gunakan [tool runner](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner), yang secara otomatis menangani eksekusi alat, pemformatan hasil, dan pengelolaan percakapan.
</Note>

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "tools": [{
        "name": "get_weather",
        "description": "Get the current weather in a given location",
        "input_schema": {
          "type": "object",
          "properties": {"location": {"type": "string", "description": "City and state"}},
          "required": ["location"]
        }
      }],
      "messages": [{"role": "user", "content": "What is the weather in San Francisco?"}]
    }'
  ```

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 1024
  messages:
    - role: user
      content: What is the weather in San Francisco?
  tools:
    - name: get_weather
      description: Get the current weather in a given location
      input_schema:
        type: object
        properties:
          location: {type: string, description: City and state}
        required: [location]
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()
  weather_tool = {
      "name": "get_weather",
      "description": "Get the current weather in a given location",
      "input_schema": {
          "type": "object",
          "properties": {
              "location": {"type": "string", "description": "City and state"},
          },
          "required": ["location"],
      },
  }


  def execute_tool(name, tool_input):
      """Run a tool and return the result."""
      return f"Weather in {tool_input.get('location', 'unknown')}: 72°F"


  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      tools=[weather_tool],
      messages=[{"role": "user", "content": "What is the weather in San Francisco?"}],
  )

  if response.stop_reason == "tool_use":
      # Ekstrak dan jalankan alat
      for block in response.content:
          if block.type == "tool_use":
              result = execute_tool(block.name, block.input)
              # Kembalikan hasil ke Claude untuk respons akhir
  ```

  ```typescript TypeScript
  const client = new Anthropic();
  const weatherTool: Anthropic.Tool = {
    name: "get_weather",
    description: "Get the current weather in a given location",
    input_schema: {
      type: "object",
      properties: {
        location: { type: "string", description: "City and state" }
      },
      required: ["location"]
    }
  };

  function executeTool(name: string, input: Record<string, string>): string {
    return `Weather in ${input.location ?? "unknown"}: 72°F`;
  }

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    tools: [weatherTool],
    messages: [{ role: "user", content: "What is the weather in San Francisco?" }]
  });

  if (response.stop_reason === "tool_use") {
    // Ekstrak dan jalankan alat
    for (const block of response.content) {
      if (block.type === "tool_use") {
        const result = executeTool(block.name, block.input as Record<string, string>);
        // Kembalikan hasil ke Claude untuk respons akhir
      }
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var weatherTool = new Tool
  {
      Name = "get_weather",
      Description = "Get the current weather in a given location",
      InputSchema = new InputSchema
      {
          Properties = new Dictionary<string, JsonElement>
          {
              ["location"] = JsonSerializer.SerializeToElement(
                  new { type = "string", description = "City and state" }
              ),
          },
          Required = ["location"]
      }
  };

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Tools = [weatherTool],
      Messages = [new UserMessageParam { Content = "What is the weather in San Francisco?" }]
  });

  if (response.StopReason == "tool_use")
  {
      // Ekstrak dan jalankan alat
      foreach (var block in response.Content)
      {
          if (block.TryPickToolUse(out var toolUse))
          {
              // Jalankan toolUse.Name dengan toolUse.Input dan kembalikan hasilnya ke Claude
          }
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  weatherTool := anthropic.ToolParam{
  	Name:        "get_weather",
  	Description: anthropic.String("Get the current weather in a given location"),
  	InputSchema: anthropic.ToolInputSchemaParam{
  		Properties: map[string]any{
  			"location": map[string]string{"type": "string", "description": "City and state"},
  		},
  		Required: []string{"location"},
  	},
  }

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Tools:     []anthropic.ToolUnionParam{{OfTool: &weatherTool}},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("What is the weather in San Francisco?")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }

  if response.StopReason == "tool_use" {
  	// Ekstrak dan jalankan alat
  	for _, block := range response.Content {
  		if toolUse, ok := block.AsAny().(anthropic.ToolUseBlock); ok {
  			fmt.Println(toolUse.Name, toolUse.Input)
  			// Kembalikan hasil ke Claude untuk respons akhir
  		}
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  Tool weatherTool = Tool.builder()
      .name("get_weather")
      .description("Get the current weather in a given location")
      .inputSchema(Tool.InputSchema.builder()
          .properties(JsonValue.from(Map.of(
              "location", Map.of("type", "string", "description", "City and state")
          )))
          .putAdditionalProperty("required", JsonValue.from(List.of("location")))
          .build())
      .build();

  Message response = client.messages().create(
      MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024L)
          .addTool(weatherTool)
          .addUserMessage("What is the weather in San Francisco?")
          .build()
  );

  if (response.stopReason().map(StopReason.TOOL_USE::equals).orElse(false)) {
      // Ekstrak dan jalankan alat
      for (ContentBlock block : response.content()) {
          block.toolUse().ifPresent(toolUse -> {
              // Jalankan toolUse.name() dengan toolUse.input() lalu kembalikan hasilnya ke Claude
          });
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $weatherTool = [
      'name' => 'get_weather',
      'description' => 'Get the current weather in a given location',
      'input_schema' => [
          'type' => 'object',
          'properties' => [
              'location' => ['type' => 'string', 'description' => 'City and state'],
          ],
          'required' => ['location'],
      ],
  ];

  $response = $client->messages->create(
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'What is the weather in San Francisco?']],
      model: 'claude-opus-5-6',
      tools: [$weatherTool],
  );

  if ($response->stopReason === 'tool_use') {
      // Ekstrak dan jalankan alat
      foreach ($response->content as $block) {
          if ($block->type === 'tool_use') {
              // Jalankan $block->name dengan $block->input lalu kembalikan hasilnya ke Claude
          }
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  weather_tool = {
    name: "get_weather",
    description: "Get the current weather in a given location",
    input_schema: {
      type: "object",
      properties: {
        location: { type: "string", description: "City and state" }
      },
      required: ["location"]
    }
  }

  response = client.messages.create(
    model: "claude-opus-5-6",
    max_tokens: 1024,
    tools: [weather_tool],
    messages: [{ role: "user", content: "What is the weather in San Francisco?" }]
  )

  if response.stop_reason == :tool_use
    # Ekstrak dan jalankan alat
    response.content.each do |block|
      next unless block.type == :tool_use
      # Jalankan block.name dengan block.input dan kembalikan hasilnya ke Claude
    end
  end
  ```

  ```rust Rust
  // cargo add anthropic schemars serde --features anthropic/schemars,serde/derive
  #[derive(Deserialize, JsonSchema)]
  struct GetWeather {
      /// City and state
      location: String,
  }

  /// Menjalankan alat dan mengembalikan hasilnya.
  fn execute_tool(name: &str, input: GetWeather) -> String {
      format!("Weather in {}: 72°F", input.location)
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let weather_tool = Tool::for_type::<GetWeather>("get_weather")
          .description("Get the current weather in a given location");

      let question = MessageParam::user("What is the weather in San Francisco?");
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(1024)
          .messages([question])
          .add_tool(weather_tool)
          .build();
      let response = client.messages().create(params).await?;

      if response.stop_reason == Some(StopReason::ToolUse) {
          // Ekstrak dan jalankan alat
          for call in response.tool_uses() {
              let result = execute_tool(&call.name, call.parse_input()?);
              // Kembalikan hasil ke Claude untuk respons akhir
          }
      }
      Ok(())
  }
  ```
</CodeGroup>

Jika permintaan mengaktifkan Resumable Messages, yang masih dalam tahap beta, panggilan alat dapat berada di respons-respons sebelumnya dalam giliran tersebut. Lihat [Alat klien](https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases#client-tools) di Resumable Messages dengan fitur lain.

#### Ketika alat server masih menunggu

Claude dapat memanggil sebuah [alat server](https://platform.claude.com/docs/id/agents-and-tools/tool-use/server-tools) dan alat klien (alat yang dijalankan oleh kode Anda) dalam kelompok [panggilan alat paralel](https://platform.claude.com/docs/id/agents-and-tools/tool-use/parallel-tool-use) yang sama. API kemudian mengembalikan respons `tool_use` tanpa menjalankan alat server agar Anda dapat menjalankan alat klien terlebih dahulu.

Panggilan yang menunggu adalah blok `server_tool_use` atau `mcp_tool_use` tanpa blok hasil. Tidak ada hal lain dalam respons yang menandainya. Setelah alat server berjalan, blok hasilnya, seperti `web_search_tool_result`, menyimpan `id` panggilan tersebut di field `tool_use_id`-nya.

<Note>
  Dengan [pemanggilan alat terprogram](https://platform.claude.com/docs/id/agents-and-tools/tool-use/programmatic-tool-calling), bentuk respons yang sama memiliki arti yang berbeda. Blok `tool_use` klien berasal dari kode yang sedang berjalan di alat `code_execution` alih-alih langsung dari Claude, dan field `caller`-nya menyebutkan blok `code_execution` yang memanggilnya. Kode tersebut sudah dimulai: kode itu dijeda sambil menunggu blok `tool_result` Anda, dan mengirimkannya akan melanjutkan eksekusi alih-alih memulai alat yang ditunda. Blok hasil milik blok `code_execution` itu sendiri tiba setelah kode selesai, yang dapat memerlukan lebih dari satu putaran hasil alat. Pesan pengguna lanjutan itu sendiri sama dalam kedua kasus; dengan pemanggilan alat terprogram, kirimkan juga kembali `id` dari field `container` respons, seperti yang ditunjukkan di halaman tersebut.
</Note>

Respons campuran ini memiliki alat server yang sedang menunggu dan panggilan alat klien:

```json A mixed tool_use response
{
  "stop_reason": "tool_use",
  "content": [
    {
      "type": "server_tool_use",
      "id": "srvtoolu_01HxbWnMRmbWyMfUtJKC45rA",
      "name": "web_search",
      "input": { "query": "example article" }
    },
    {
      "type": "tool_use",
      "id": "toolu_01PjgRJLbXrXEMZwDNYLnBqk",
      "name": "run_command",
      "input": { "command": "uname -a" }
    }
  ]
}
```

Untuk melanjutkan dari respons campuran seperti ini, buat permintaan lanjutan:

1. Pertahankan pesan-pesan sebelumnya dan tambahkan `content` respons tanpa diubah sebagai pesan `assistant`.
2. Tambahkan pesan pengguna yang hanya berisi blok `tool_result`, satu untuk setiap blok `tool_use` klien. Panggilan yang menunggu tidak mendapatkannya.
3. Kirim permintaan dengan array `tools` yang sama seperti sebelumnya agar alat server yang menunggu tetap terdefinisi.

Untuk field-field blok `tool_result`, lihat [Menangani panggilan alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-tool-calls). Pesan pengguna dalam permintaan lanjutan terlihat seperti ini:

```json The follow-up user message
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01PjgRJLbXrXEMZwDNYLnBqk",
      "content": "Linux demo-host 6.8.0-52-generic x86_64 GNU/Linux"
    }
  ]
}
```

API menambahkan hasil Anda ke giliran Claude yang belum selesai, menjalankan alat server yang menunggu, dan melanjutkan. Untuk alat server yang dipanggil Claude secara langsung, `content` respons berikutnya dimulai dengan blok hasil alat tersebut.

Loop yang mengikuti langkah-langkah sebelumnya untuk setiap respons `tool_use` tidak perlu mendeteksi alat server yang menunggu. Pada permintaan berikutnya, pertahankan tiga pesan terpisah di `messages`, dengan urutan berikut: respons pertama, pesan `tool_result` Anda, dan respons berikutnya.

Dua kasus memerlukan satu field tambahan dalam permintaan lanjutan:

* **Respons menyertakan `container`:** Kirimkan kembali ID-nya (lihat bagian [Penggunaan ulang container](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool#container-reuse) pada alat eksekusi kode).
* **Blok yang menunggu adalah [blok `mcp_tool_use`](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector#mcp-tool-use-block):** Kirim `mcp_servers` yang sama seperti sebelumnya.

Setiap kesalahan berikut dalam permintaan lanjutan akan gagal dengan 400 `invalid_request_error`. Pesan yang ditampilkan adalah untuk pencarian web. Untuk alat server lainnya, nama-nama di dalamnya berbeda.

| Kesalahan | Pesan error mencakup |
| ----- | ----- |
| `tools` tidak lagi mendefinisikan alat server yang menunggu | ``but no `web_search` tool was provided`` |
| Teks atau konten lain muncul setelah blok `tool_result` | ``was found without a corresponding `web_search_tool_result` block`` |
| Dengan pemanggilan alat terprogram, teks atau konten lain muncul setelah blok `tool_result` | `only tool_result blocks are allowed` |
| Teks atau konten lain muncul sebelum blok `tool_result` | `` `tool_use` ids were found without `tool_result` blocks immediately after `` |
| Sebuah blok `tool_result` hilang | `` `tool_use` ids were found without `tool_result` blocks immediately after `` |

Konten setelah blok `tool_result` akan gagal karena mengakhiri giliran Claude saat alat server masih menunggu. Untuk memberi Claude input tambahan, lanjutkan hingga `stop_reason` sebuah respons bukan `tool_use` maupun `pause_turn`. Kemudian, kirimkan input tersebut sebagai pesan pengguna baru dalam daftar `messages` yang sama.

### pause\_turn

Dikembalikan ketika loop sampling sisi server mencapai batas iterasinya saat menjalankan [server tool](https://platform.claude.com/docs/id/agents-and-tools/tool-use/server-tools) seperti pencarian web. Batas default adalah 10 iterasi untuk setiap permintaan.

Ketika Claude berhenti untuk memanggil alat yang Anda jalankan, alasan berhentinya adalah [`tool_use`](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#tool-use), tidak pernah `pause_turn`.

Agar Claude dapat menyelesaikan giliran yang dijeda, buat permintaan baru:

1. Pertahankan pesan-pesan sebelumnya dan tambahkan `content` respons tanpa diubah sebagai pesan `assistant`, termasuk blok `server_tool_use` apa pun yang tidak memiliki blok hasil.
2. Kirim permintaan dengan `tools` yang sama seperti sebelumnya dan tanpa pesan pengguna setelah pesan `assistant`.

Jika respons menyertakan `container`, kirimkan juga ID-nya kembali agar giliran tersebut mempertahankan file-filenya. Untuk detailnya, lihat bagian [Penggunaan ulang container](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool#container-reuse) pada alat eksekusi kode. Contoh-contoh berikut menggunakan pencarian web dan tidak mengirimkan ID container:

<CodeGroup>
  ```bash cURL
  # SDK menangani kelanjutan secara langsung. Dengan cURL, periksa stop_reason
  # pada respons lalu kirim ulang POST dengan konten assistant ditambahkan.
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 4096,
      "tools": [{"type": "web_search_20250305", "name": "web_search"}],
      "messages": [{"role": "user", "content": "Search for latest AI news"}]
    }'
  ```

  ```bash CLI
  # Periksa stop_reason; jika nilainya pause_turn, jalankan ulang dengan respons
  # asisten ditambahkan ke --message.
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 4096
  tools:
    - {type: web_search_20250305, name: web_search}
  messages:
    - {role: user, content: "Search for latest AI news"}
  YAML
  ```

  ```python Python
  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=4096,
      tools=[{"type": "web_search_20250305", "name": "web_search"}],
      messages=[{"role": "user", "content": "Search for latest AI news"}],
  )

  if response.stop_reason == "pause_turn":
      # Lanjutkan percakapan dengan mengirimkan kembali respons tersebut
      messages = [
          {"role": "user", "content": "Search for latest AI news"},
          {"role": "assistant", "content": response.content},
      ]
      continuation = client.messages.create(
          model="claude-opus-5-6",
          max_tokens=4096,
          messages=messages,
          tools=[{"type": "web_search_20250305", "name": "web_search"}],
      )
  ```

  ```typescript TypeScript
  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 4096,
    tools: [{ type: "web_search_20250305", name: "web_search" }],
    messages: [{ role: "user", content: "Search for latest AI news" }]
  });

  if (response.stop_reason === "pause_turn") {
    // Lanjutkan percakapan dengan mengirimkan kembali respons tersebut
    const continuation = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 4096,
      tools: [{ type: "web_search_20250305", name: "web_search" }],
      messages: [
        { role: "user", content: "Search for latest AI news" },
        { role: "assistant", content: response.content }
      ]
    });
  }
  ```

  ```csharp C#
  List<ToolUnion> tools = [new ToolUnion(new WebSearchTool20250305())];
  MessageParam userMessage = new UserMessageParam { Content = "Search for latest AI news" };

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 4096,
      Tools = tools,
      Messages = [userMessage]
  });

  if (response.StopReason == "pause_turn")
  {
      // Lanjutkan percakapan dengan mengirimkan kembali respons tersebut
      var continuation = await client.Messages.Create(new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 4096,
          Tools = tools,
          Messages =
          [
              userMessage,
              new AssistantMessageParam
              {
                  Content = response.Content.Select(block => new ContentBlockParam(block.Json)).ToList()
              }
          ]
      });
  }
  ```

  ```go Go
  tools := []anthropic.ToolUnionParam{
  	{OfWebSearchTool20250305: &anthropic.WebSearchTool20250305Param{}},
  }
  userMessage := anthropic.NewUserMessage(anthropic.NewTextBlock("Search for latest AI news"))

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 4096,
  	Tools:     tools,
  	Messages:  []anthropic.MessageParam{userMessage},
  })
  if err != nil {
  	log.Fatal(err)
  }

  if response.StopReason == "pause_turn" {
  	// Lanjutkan percakapan dengan mengirimkan kembali respons tersebut
  	var contentParams []anthropic.ContentBlockParamUnion
  	for _, block := range response.Content {
  		contentParams = append(contentParams, block.ToParam())
  	}
  	continuation, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 4096,
  		Tools:     tools,
  		Messages:  []anthropic.MessageParam{userMessage, anthropic.NewAssistantMessage(contentParams...)},
  	})
  	if err != nil {
  		log.Fatal(err)
  	}
  	_ = continuation
  }
  ```

  ```java Java
  Message response = client.messages().create(
      MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(4096L)
          .addTool(WebSearchTool20250305.builder().build())
          .addUserMessage("Search for latest AI news")
          .build()
  );

  if (response.stopReason().map(StopReason.PAUSE_TURN::equals).orElse(false)) {
      // Lanjutkan percakapan dengan mengirimkan kembali respons tersebut
      Message continuation = client.messages().create(
          MessageCreateParams.builder()
              .model(Model.CLAUDE_OPUS_5_6)
              .maxTokens(4096L)
              .addTool(WebSearchTool20250305.builder().build())
              .addUserMessage("Search for latest AI news")
              .addMessage(response)
              .build()
      );
  }
  ```

  ```php PHP
  $tools = [['type' => 'web_search_20250305', 'name' => 'web_search']];
  $userMessage = ['role' => 'user', 'content' => 'Search for latest AI news'];

  $response = $client->messages->create(
      maxTokens: 4096,
      messages: [$userMessage],
      model: 'claude-opus-5-6',
      tools: $tools,
  );

  if ($response->stopReason === 'pause_turn') {
      // Lanjutkan percakapan dengan mengirimkan kembali respons tersebut
      $continuation = $client->messages->create(
          maxTokens: 4096,
          messages: [
              $userMessage,
              ['role' => 'assistant', 'content' => $response->content],
          ],
          model: 'claude-opus-5-6',
          tools: $tools,
      );
  }
  ```

  ```ruby Ruby
  tools = [{ type: "web_search_20250305", name: "web_search" }]
  user_message = { role: "user", content: "Search for latest AI news" }

  response = client.messages.create(
    model: "claude-opus-5-6",
    max_tokens: 4096,
    tools: tools,
    messages: [user_message]
  )

  if response.stop_reason == :pause_turn
    # Lanjutkan percakapan dengan mengirimkan kembali respons tersebut
    continuation = client.messages.create(
      model: "claude-opus-5-6",
      max_tokens: 4096,
      tools: tools,
      messages: [user_message, { role: "assistant", content: response.content }]
    )
  end
  ```

  ```rust Rust
  let question = MessageParam::user("Search for latest AI news");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(4096)
      .messages([question])
      .add_tool(WebSearchTool20250305::new())
      .build();
  let response = client.messages().create(&params).await?;

  if response.stop_reason == Some(StopReason::PauseTurn) {
      // Lanjutkan percakapan dengan mengirimkan kembali respons tersebut
      let params = params.add_message(response);
      let continuation = client.messages().create(params).await?;
  }
  ```
</CodeGroup>

Aplikasi Anda harus menangani `pause_turn` dalam setiap loop agen yang menggunakan alat server. Untuk loop yang menangani jeda berulang dan mengirimkan kembali ID container, lihat [Implementasikan logika percobaan ulang untuk pause\_turn](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#implement-retry-logic-for-pause-turn).

Jika permintaan mengaktifkan Resumable Messages, yang masih dalam beta, lanjutkan respons `pause_turn` dengan token pelanjutannya. Permintaan lanjutan yang mengaktifkan Resumable Messages dan tidak memiliki token dapat mengembalikan error 400. Untuk langkah-langkahnya, lihat [Alat server](https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases#server-tools) di Resumable Messages dengan fitur lain.

### refusal

Claude menolak untuk menghasilkan respons. Pengklasifikasi keamanan mengembalikan alasan berhenti ini sebagai respons HTTP 200 normal, bukan error.

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [{"role": "user", "content": "[Unsafe request]"}]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --message '{role: user, content: "[Unsafe request]"}'
  ```

  ```python Python
  client = anthropic.Anthropic()
  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "[Unsafe request]"}],
  )

  if response.stop_reason == "refusal":
      # Claude menolak untuk merespons
      print("Claude was unable to process this request")
      # Pertimbangkan untuk menyusun ulang atau mengubah permintaan
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "[Unsafe request]" }]
  });

  if (response.stop_reason === "refusal") {
    // Claude menolak untuk merespons
    console.log("Claude was unable to process this request");
    // Pertimbangkan untuk menyusun ulang atau mengubah permintaan
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "[Unsafe request]" }]
  });

  if (response.StopReason == "refusal")
  {
      // Claude menolak untuk merespons
      Console.WriteLine("Claude was unable to process this request");
      // Pertimbangkan untuk menyusun ulang atau mengubah permintaan
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("[Unsafe request]")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }

  if response.StopReason == "refusal" {
  	// Claude menolak untuk merespons
  	fmt.Println("Claude was unable to process this request")
  	// Pertimbangkan untuk menyusun ulang atau mengubah permintaan
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  Message response = client.messages().create(
      MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024L)
          .addUserMessage("[Unsafe request]")
          .build()
  );

  if (response.stopReason().map(StopReason.REFUSAL::equals).orElse(false)) {
      // Claude menolak untuk merespons
      IO.println("Claude was unable to process this request");
      // Pertimbangkan untuk menyusun ulang atau mengubah permintaan
  }
  ```

  ```php PHP
  $client = new Client();

  $response = $client->messages->create(
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => '[Unsafe request]']],
      model: Model::CLAUDE_OPUS_5_6,
  );

  if ($response->stopReason === 'refusal') {
      // Claude menolak untuk merespons
      echo 'Claude was unable to process this request', PHP_EOL;
      // Pertimbangkan untuk menyusun ulang atau mengubah permintaan
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [{ role: "user", content: "[Unsafe request]" }]
  )

  if response.stop_reason == :refusal
    # Claude menolak untuk merespons
    puts "Claude was unable to process this request"
    # Pertimbangkan untuk menyusun ulang atau mengubah permintaan
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = MessageParam::user("[Unsafe request]");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      .messages([question])
      .build();
  let response = client.messages().create(params).await?;

  if response.stop_reason == Some(StopReason::Refusal) {
      // Claude menolak untuk merespons
      println!("Claude was unable to process this request");
      // Pertimbangkan untuk menyusun ulang atau mengubah permintaan
  }
  ```
</CodeGroup>

Pada penolakan, objek [`stop_details`](https://platform.claude.com/docs/id/api/messages/create#message.stop_details) mengidentifikasi kategori kebijakan yang memicunya. [Kategori penolakan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories) mencantumkan kategori-kategori tersebut, dan [Penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#refusal-response) menunjukkan bentuk lengkap respons penolakan. `stop_details` bernilai `null` untuk semua alasan berhenti selain `refusal`.

Pengecualiannya adalah permintaan yang mengaktifkan Resumable Messages, yang masih dalam tahap beta. Dalam kasus tersebut, [setiap respons memiliki `stop_details`](https://platform.claude.com/docs/id/build-with-claude/resumption-responses#stop-reasons), dan `type`-nya mengulang `stop_reason`.

Anda biasanya dapat memperoleh respons dengan mencoba ulang permintaan yang ditolak pada model Claude lain. Untuk penolakan `reasoning_extraction`, ubah prompt untuk [menyimpan penalaran di blok thinking](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction) sebagai gantinya.

Untuk menyiapkan percobaan ulang, [pilih pendekatan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#picking-a-fallback-approach) yang didukung oleh platform dan model Anda. Jika Anda membangun sendiri percobaan ulang tersebut, [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) dapat menghindarkan Anda dari membayar biaya cache prompt dua kali. Lihat [di mana kredit fallback berlaku](https://platform.claude.com/docs/id/build-with-claude/fallback-credit#feature-availability).

### model\_context\_window\_exceeded

Claude berhenti karena mencapai batas “context window” (jendela konteks) model. Ini memungkinkan Anda meminta token maksimum yang mungkin tanpa mengetahui ukuran input yang tepat.

Pada Claude 4.5 dan model yang lebih baru, API dapat mengembalikan nilai ini. Pada model yang lebih lama, tambahkan [header beta](https://platform.claude.com/docs/id/api/beta-headers) `model-context-window-exceeded-2025-08-26` untuk mengaktifkannya.

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 20000,
      "messages": [{"role": "user", "content": "Large input that uses most of context window..."}]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 20000 \
    --message '{role: user, content: "Large input that uses most of context window..."}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  # Permintaan dengan token maksimum untuk mendapatkan hasil sebanyak mungkin
  response = client.beta.messages.create(
      model="claude-opus-5-6",
      max_tokens=20000,  # Python SDK requires streaming for max_tokens above ~21k
      messages=[
          {"role": "user", "content": "Large input that uses most of context window..."}
      ],
  )

  if response.stop_reason == "model_context_window_exceeded":
      # Respons mencapai batas jendela konteks sebelum max_tokens
      print("Response reached model's context window limit")
      # Respons tetap valid tetapi dibatasi oleh jendela konteks
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  // Permintaan dengan token maksimum untuk mendapatkan hasil sebanyak mungkin
  const response = await client.beta.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 20000,
    messages: [{ role: "user", content: "Large input that uses most of context window..." }]
  });

  if (response.stop_reason === "model_context_window_exceeded") {
    // Respons mencapai batas jendela konteks sebelum max_tokens
    console.log("Response reached model's context window limit");
    // Respons tetap valid tetapi dibatasi oleh jendela konteks
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  // Permintaan dengan token maksimum untuk mendapatkan hasil sebanyak mungkin
  var response = await client.Beta.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 20000,
      Messages = [new BetaUserMessageParam { Content = "Large input that uses most of context window..." }]
  });

  if (response.StopReason?.Value() == BetaStopReason.ModelContextWindowExceeded)
  {
      // Respons mencapai batas jendela konteks sebelum max_tokens
      Console.WriteLine("Response reached model's context window limit");
      // Respons tetap valid tetapi dibatasi oleh jendela konteks
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  // Permintaan dengan token maksimum untuk mendapatkan hasil sebanyak mungkin
  response, err := client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 20000,
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Large input that uses most of context window...")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }

  if response.StopReason == anthropic.BetaStopReasonModelContextWindowExceeded {
  	// Respons mencapai batas jendela konteks sebelum max_tokens
  	fmt.Println("Response reached model's context window limit")
  	// Respons tetap valid tetapi dibatasi oleh jendela konteks
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  // Permintaan dengan token maksimum untuk mendapatkan hasil sebanyak mungkin
  BetaMessage response = client.beta().messages().create(
      MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(20000L)
          .addUserMessage("Large input that uses most of context window...")
          .build()
  );

  if (response.stopReason().map(BetaStopReason.MODEL_CONTEXT_WINDOW_EXCEEDED::equals).orElse(false)) {
      // Respons mencapai batas jendela konteks sebelum max_tokens
      IO.println("Response reached model's context window limit");
      // Respons tetap valid tetapi dibatasi oleh jendela konteks
  }
  ```

  ```php PHP
  $client = new Client();

  // Permintaan dengan token maksimum untuk mendapatkan hasil sebanyak mungkin
  $response = $client->beta->messages->create(
      maxTokens: 20000,
      messages: [['role' => 'user', 'content' => 'Large input that uses most of context window...']],
      model: 'claude-opus-5-6',
  );

  if ($response->stopReason === 'model_context_window_exceeded') {
      // Respons mencapai batas jendela konteks sebelum max_tokens
      echo 'Response reached model\'s context window limit', PHP_EOL;
      // Respons tetap valid tetapi dibatasi oleh jendela konteks
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  # Permintaan dengan token maksimum untuk mendapatkan hasil sebanyak mungkin
  response = client.beta.messages.create(
    model: "claude-opus-5-6",
    max_tokens: 20000,
    messages: [{ role: "user", content: "Large input that uses most of context window..." }]
  )

  if response.stop_reason == :model_context_window_exceeded
    # Respons mencapai batas jendela konteks sebelum max_tokens
    puts "Response reached model's context window limit"
    # Respons tetap valid tetapi dibatasi oleh jendela konteks
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  // Permintaan dengan token maksimum untuk mendapatkan sebanyak mungkin
  let question = BetaMessageParam::user("Large input that uses most of context window...");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(20_000)
      .messages([question])
      .build();
  let response = client.beta().messages().create(params).await?;

  if response.stop_reason == Some(BetaStopReason::ModelContextWindowExceeded) {
      // Respons mencapai batas jendela konteks sebelum max_tokens
      println!("Response reached model's context window limit");
      // Respons tetap valid tetapi dibatasi oleh jendela konteks
  }
  ```
</CodeGroup>

### server\_timeout

API mengakhiri permintaan pada atau sebelum [server timeout](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#server-timeout) permintaan tersebut. Hanya permintaan yang mengaktifkan Resumable Messages, yang masih dalam tahap beta, yang mendapatkan nilai ini. Perlakukan respons sebagai terpotong, karena `content` hanya memuat blok yang sudah lengkap. `type` dari `stop_details.resumption` menentukan apa yang Anda lakukan selanjutnya:

* **`available`:** [Lanjutkan giliran](https://platform.claude.com/docs/id/build-with-claude/resumption#resume-a-turn) dengan token dalam objek tersebut.
* **Tipe lainnya:** Lihat [Respons tidak memiliki token](https://platform.claude.com/docs/id/build-with-claude/resumption-troubleshooting#the-response-has-no-token) di Pemecahan masalah Resumable Messages.

### schema\_enforcement\_failed

Output Claude tidak pernah cocok dengan skema Anda. Pada model yang lebih baru dari Claude 5.5, permintaan dengan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) atau [penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use) dapat mengembalikan alasan berhenti ini sebagai respons HTTP 200.

`content` dapat kosong atau terpotong. Buang respons tersebut, dan jangan jalankan panggilan alatnya. Anda tetap ditagih untuk respons tersebut. Untuk langkah selanjutnya, contoh, dan permintaan yang justru mengembalikan error, lihat [Menangani output yang tidak pernah cocok dengan skema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/output-that-never-matches).

## Praktik terbaik untuk menangani alasan berhenti

### Selalu periksa stop\_reason

Biasakan untuk memeriksa `stop_reason` dalam logika penanganan respons Anda:

<CodeGroup exclude="shell">
  ```python Python
  def handle_response(response):
      match response.stop_reason:
          case "tool_use":
              return handle_tool_use(response)
          case "max_tokens":
              return handle_truncation(response)
          case "model_context_window_exceeded":
              return handle_context_limit(response)
          case "pause_turn":
              return handle_pause(response)
          case "refusal":
              return handle_refusal(response)
          case _:
              # Tangani end_turn dan kasus lainnya
              return next(
                  (block.text for block in response.content if block.type == "text"),
                  "",
              )
  ```

  ```typescript TypeScript
  function handleResponse(response: Anthropic.Beta.BetaMessage): string {
    switch (response.stop_reason) {
      case "tool_use":
        return handleToolUse(response);
      case "max_tokens":
        return handleTruncation(response);
      case "model_context_window_exceeded":
        return handleContextLimit(response);
      case "pause_turn":
        return handlePause(response);
      case "refusal":
        return handleRefusal(response);
      default: {
        // Tangani end_turn dan kasus lainnya
        const textBlock = response.content.find((block) => block.type === "text");
        return textBlock?.text ?? "";
      }
    }
  }
  ```

  ```csharp C#
  static string HandleResponse(BetaMessage response)
  {
      return response.StopReason?.Value() switch
      {
          BetaStopReason.ToolUse => HandleToolUse(response),
          BetaStopReason.MaxTokens => HandleTruncation(response),
          BetaStopReason.ModelContextWindowExceeded => HandleContextLimit(response),
          BetaStopReason.PauseTurn => HandlePause(response),
          BetaStopReason.Refusal => HandleRefusal(response),
          // Tangani end_turn dan kasus lainnya
          _ => response.Content.Select(b => b.Value).OfType<BetaTextBlock>().FirstOrDefault()?.Text ?? "",
      };
  }
  ```

  ```go Go
  func handleResponse(response *anthropic.BetaMessage) string {
  	switch response.StopReason {
  	case anthropic.BetaStopReasonToolUse:
  		return handleToolUse(response)
  	case anthropic.BetaStopReasonMaxTokens:
  		return handleTruncation(response)
  	case anthropic.BetaStopReasonModelContextWindowExceeded:
  		return handleContextLimit(response)
  	case anthropic.BetaStopReasonPauseTurn:
  		return handlePause(response)
  	case anthropic.BetaStopReasonRefusal:
  		return handleRefusal(response)
  	default:
  		// Tangani end_turn dan kasus lainnya
  		for _, block := range response.Content {
  			if textBlock, ok := block.AsAny().(anthropic.BetaTextBlock); ok {
  				return textBlock.Text
  			}
  		}
  		return ""
  	}
  }
  ```

  ```java Java
  static String handleResponse(BetaMessage response) {
      BetaStopReason reason = response.stopReason().orElse(BetaStopReason.END_TURN);
      if (reason.equals(BetaStopReason.TOOL_USE)) {
          return handleToolUse(response);
      } else if (reason.equals(BetaStopReason.MAX_TOKENS)) {
          return handleTruncation(response);
      } else if (reason.equals(BetaStopReason.MODEL_CONTEXT_WINDOW_EXCEEDED)) {
          return handleContextLimit(response);
      } else if (reason.equals(BetaStopReason.PAUSE_TURN)) {
          return handlePause(response);
      } else if (reason.equals(BetaStopReason.REFUSAL)) {
          return handleRefusal(response);
      }
      // Tangani end_turn dan kasus lainnya
      return response.content().stream()
          .filter(BetaContentBlock::isText)
          .findFirst()
          .map(block -> block.asText().text())
          .orElse("");
  }
  ```

  ```php PHP
  function handle_response($response): string
  {
      return match ($response->stopReason) {
          'tool_use' => handle_tool_use($response),
          'max_tokens' => handle_truncation($response),
          'model_context_window_exceeded' => handle_context_limit($response),
          'pause_turn' => handle_pause($response),
          'refusal' => handle_refusal($response),
          // Tangani end_turn dan kasus lainnya
          default => array_find($response->content, static fn ($block): bool => $block->type === 'text')?->text ?? '',
      };
  }
  ```

  ```ruby Ruby
  def handle_response(response)
    case response.stop_reason
    when :tool_use then handle_tool_use(response)
    when :max_tokens then handle_truncation(response)
    when :model_context_window_exceeded then handle_context_limit(response)
    when :pause_turn then handle_pause(response)
    when :refusal then handle_refusal(response)
    else
      # Tangani end_turn dan kasus lainnya
      response.content.find { it.type == :text }&.text
    end
  end
  ```

  ```rust Rust
  fn handle_response(response: &Message) -> String {
      match response.stop_reason {
          Some(StopReason::ToolUse) => handle_tool_use(response),
          Some(StopReason::MaxTokens) => handle_truncation(response),
          Some(StopReason::ModelContextWindowExceeded) => handle_context_limit(response),
          Some(StopReason::PauseTurn) => handle_pause(response),
          Some(StopReason::Refusal) => handle_refusal(response),
          // Tangani end_turn dan kasus lainnya
          _ => response.text(),
      }
  }
  ```
</CodeGroup>

Contoh-contoh ini memperlakukan nilai lain apa pun sebagai respons lengkap. Pada model yang lebih baru dari Claude 5.5, tambahkan kasus untuk [`schema_enforcement_failed`](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#schema-enforcement-failed) jika Anda menggunakan output terstruktur atau alat ketat.

### Tangani respons terpotong dengan baik

Ketika respons terpotong karena batas token atau jendela konteks, tambahkan pemberitahuan agar pembaca tahu bahwa output tidak lengkap. Untuk melanjutkan pembuatan dari titik respons terhenti, lihat [Memastikan respons lengkap](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#ensuring-complete-responses).

<CodeGroup exclude="shell">
  ```python Python
  def handle_truncated_response(response):
      text = next((block.text for block in response.content if block.type == "text"), "")
      if response.stop_reason in ["max_tokens", "model_context_window_exceeded"]:
          if response.stop_reason == "max_tokens":
              note = "[Response truncated due to max_tokens limit]"
          else:
              note = "[Response truncated due to context window limit]"
          return f"{text}\n\n{note}"
      return text
  ```

  ```typescript TypeScript
  function handleTruncatedResponse(response: Anthropic.Beta.BetaMessage): string {
    const textBlock = response.content.find((block) => block.type === "text");
    const text = textBlock?.text ?? "";

    if (
      response.stop_reason === "max_tokens" ||
      response.stop_reason === "model_context_window_exceeded"
    ) {
      const note =
        response.stop_reason === "max_tokens"
          ? "[Response truncated due to max_tokens limit]"
          : "[Response truncated due to context window limit]";
      return `${text}\n\n${note}`;
    }
    return text;
  }
  ```

  ```csharp C#
  static string HandleTruncatedResponse(BetaMessage response)
  {
      var text = response.Content.Select(b => b.Value).OfType<BetaTextBlock>().FirstOrDefault()?.Text ?? "";
      var reason = response.StopReason?.Value();

      if (reason is BetaStopReason.MaxTokens or BetaStopReason.ModelContextWindowExceeded)
      {
          var note = reason == BetaStopReason.MaxTokens
              ? "[Response truncated due to max_tokens limit]"
              : "[Response truncated due to context window limit]";
          return $"{text}\n\n{note}";
      }
      return text;
  }
  ```

  ```go Go
  func handleTruncatedResponse(response *anthropic.BetaMessage) string {
  	text := ""
  	for _, block := range response.Content {
  		if textBlock, ok := block.AsAny().(anthropic.BetaTextBlock); ok {
  			text = textBlock.Text
  			break
  		}
  	}

  	if response.StopReason == anthropic.BetaStopReasonMaxTokens ||
  		response.StopReason == anthropic.BetaStopReasonModelContextWindowExceeded {
  		note := "[Response truncated due to context window limit]"
  		if response.StopReason == anthropic.BetaStopReasonMaxTokens {
  			note = "[Response truncated due to max_tokens limit]"
  		}
  		return text + "\n\n" + note
  	}
  	return text
  }
  ```

  ```java Java
  static String handleTruncatedResponse(BetaMessage response) {
      String text = response.content().stream()
          .filter(BetaContentBlock::isText)
          .findFirst()
          .map(block -> block.asText().text())
          .orElse("");
      BetaStopReason reason = response.stopReason().orElse(BetaStopReason.END_TURN);

      if (reason.equals(BetaStopReason.MAX_TOKENS)
              || reason.equals(BetaStopReason.MODEL_CONTEXT_WINDOW_EXCEEDED)) {
          String note = reason.equals(BetaStopReason.MAX_TOKENS)
              ? "[Response truncated due to max_tokens limit]"
              : "[Response truncated due to context window limit]";
          return text + "\n\n" + note;
      }
      return text;
  }
  ```

  ```php PHP
  function handle_truncated_response($response): string
  {
      $text = array_find($response->content, static fn ($block): bool => $block->type === 'text')?->text ?? '';

      if (in_array($response->stopReason, ['max_tokens', 'model_context_window_exceeded'], true)) {
          $note = $response->stopReason === 'max_tokens'
              ? '[Response truncated due to max_tokens limit]'
              : '[Response truncated due to context window limit]';
          return "{$text}\n\n{$note}";
      }
      return $text;
  }
  ```

  ```ruby Ruby
  def handle_truncated_response(response)
    text = response.content.find { it.type == :text }&.text

    if [:max_tokens, :model_context_window_exceeded].include?(response.stop_reason)
      note = if response.stop_reason == :max_tokens
        "[Response truncated due to max_tokens limit]"
      else
        "[Response truncated due to context window limit]"
      end
      return "#{text}\n\n#{note}"
    end
    text
  end
  ```

  ```rust Rust
  fn handle_truncated_response(response: &Message) -> String {
      let text = response.text();
      let limit = match response.stop_reason {
          Some(StopReason::MaxTokens) => "max_tokens",
          Some(StopReason::ModelContextWindowExceeded) => "context window",
          _ => return text,
      };
      format!("{text}\n\n[Response truncated due to {limit} limit]")
  }
  ```
</CodeGroup>

### Implementasikan logika percobaan ulang untuk pause\_turn

Ketika Anda menggunakan [alat server](https://platform.claude.com/docs/id/agents-and-tools/tool-use/server-tools), API mungkin mengembalikan `pause_turn` jika loop sampling sisi server mencapai batas iterasinya (default 10). Tangani hal ini dengan menambahkan respons yang dijeda ke pesan Anda tanpa diubah, lalu kirim permintaan tersebut lagi. Jika respons menyertakan `container`, [kirimkan juga ID-nya kembali](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool#container-reuse). Tanpa ID tersebut, permintaan berikutnya akan memulai container baru, dan file dari bagian sebelumnya dalam giliran tersebut akan hilang.

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Alur kerja ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Alur kerja ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  client = anthropic.Anthropic()


  def handle_server_tool_conversation(client, user_query, tools, max_requests=5):
      messages = [{"role": "user", "content": user_query}]
      container_id = None

      for _ in range(max_requests):
          response = client.messages.create(
              model="claude-opus-5-6",
              max_tokens=4096,
              messages=messages,
              tools=tools,
              container=container_id,
          )

          if response.stop_reason != "pause_turn":
              # Tidak dijeda: kembalikan respons
              return response

          # pause_turn: tambahkan respons yang dijeda sebagai pesan assistant, lalu lanjutkan
          messages.append({"role": "assistant", "content": response.content})

          # Jika alat berjalan di container, kirim kembali ID-nya agar file-nya tetap tersimpan
          if response.container:
              container_id = response.container.id

      # Masih dijeda setelah max_requests permintaan: kembalikan respons terakhir
      return response


  response = handle_server_tool_conversation(
      client,
      "Use the code execution tool to find the 1,000th prime number.",
      [{"type": "code_execution_20250825", "name": "code_execution"}],
  )
  print(response.stop_reason)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  async function handleServerToolConversation(
    client: Anthropic,
    userQuery: string,
    tools: Anthropic.ToolUnion[],
    maxRequests = 5
  ): Promise<Anthropic.Message> {
    const messages: Anthropic.MessageParam[] = [{ role: "user", content: userQuery }];
    let containerId: string | null = null;
    let response: Anthropic.Message;
    let requestCount = 0;

    do {
      response = await client.messages.create({
        model: "claude-opus-5-6",
        max_tokens: 4096,
        messages,
        tools,
        container: containerId
      });

      if (response.stop_reason !== "pause_turn") {
        // Tidak dijeda: kembalikan respons
        return response;
      }

      // pause_turn: tambahkan respons yang dijeda sebagai pesan assistant, lalu lanjutkan
      messages.push({ role: "assistant", content: response.content });

      // Jika alat berjalan di container, kirim kembali ID-nya agar file-filenya tetap tersimpan
      if (response.container) {
        containerId = response.container.id;
      }
    } while (++requestCount < maxRequests);

    // Masih dijeda setelah maxRequests permintaan: kembalikan respons terakhir
    return response;
  }

  const response = await handleServerToolConversation(
    client,
    "Use the code execution tool to find the 1,000th prime number.",
    [{ type: "code_execution_20250825", name: "code_execution" }]
  );
  console.log(response.stop_reason);
  ```

  ```csharp C#
  // Giliran alat server dapat berjalan beberapa menit, lebih lama dari timeout default SDK,
  // yang diatur berdasarkan MaxTokens (sekitar 2 menit pada 4096).
  AnthropicClient client = new() { Timeout = TimeSpan.FromMinutes(10) };

  static async Task<Message> HandleServerToolConversation(
      AnthropicClient client,
      string userQuery,
      List<ToolUnion> tools,
      int maxRequests = 5)
  {
      List<MessageParam> messages = [new UserMessageParam { Content = userQuery }];
      MessageCreateParamsContainer? container = null;
      Message response;
      var requestCount = 0;

      do
      {
          response = await client.Messages.Create(new MessageCreateParams
          {
              Model = Model.ClaudeOpus5_6,
              MaxTokens = 4096,
              Messages = messages,
              Tools = tools,
              Container = container
          });

          if (response.StopReason != StopReason.PauseTurn)
          {
              // Tidak dijeda: kembalikan respons
              return response;
          }

          // pause_turn: tambahkan respons yang dijeda sebagai pesan assistant, lalu lanjutkan
          // Blok permintaan dan respons adalah tipe terpisah: salin JSON setiap blok apa adanya
          messages.Add(new AssistantMessageParam
          {
              Content = response.Content.Select(block => new ContentBlockParam(block.Json)).ToList()
          });

          // Jika alat berjalan di dalam container, kirim kembali ID-nya agar file-nya tetap disimpan
          if (response.Container is not null)
          {
              container = response.Container.ID;
          }
      } while (++requestCount < maxRequests);

      // Masih dijeda setelah maxRequests permintaan: kembalikan respons terakhir
      return response;
  }

  var response = await HandleServerToolConversation(
      client,
      "Use the code execution tool to find the 1,000th prime number.",
      [new CodeExecutionTool20250825()]);
  Console.WriteLine(response.StopReason?.Raw());
  ```

  ```go Go
  func handleServerToolConversation(
  	client anthropic.Client,
  	userQuery string,
  	tools []anthropic.ToolUnionParam,
  	maxRequests int,
  ) (*anthropic.Message, error) {
  	messages := []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(userQuery)),
  	}
  	var container anthropic.MessageCreateParamsContainerUnion
  	var response *anthropic.Message
  	var err error

  	for range maxRequests {
  		response, err = client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  			Model:     anthropic.ModelClaudeOpus5_6,
  			MaxTokens: 4096,
  			Messages:  messages,
  			Tools:     tools,
  			Container: container,
  		})
  		if err != nil {
  			return nil, err
  		}

  		if response.StopReason != anthropic.StopReasonPauseTurn {
  			// Tidak dijeda: kembalikan respons
  			return response, nil
  		}

  		// pause_turn: tambahkan respons yang dijeda sebagai pesan assistant, lalu lanjutkan
  		messages = append(messages, response.ToParam())

  		// Jika alat berjalan di container, kirim kembali ID-nya agar file-nya tetap disimpan
  		if response.Container.ID != "" {
  			container.OfString = anthropic.String(response.Container.ID)
  		}
  	}

  	// Masih dijeda setelah maxRequests permintaan: kembalikan respons terakhir
  	return response, nil
  }

  func main() {
  	client := anthropic.NewClient()

  	response, err := handleServerToolConversation(
  		client,
  		"Use the code execution tool to find the 1,000th prime number.",
  		[]anthropic.ToolUnionParam{
  			{OfCodeExecutionTool20250825: &anthropic.CodeExecutionTool20250825Param{}},
  		},
  		5,
  	)
  	if err != nil {
  		log.Fatal(err)
  	}
  	fmt.Println(response.StopReason)
  }
  ```

  ```java Java
  Message handleServerToolConversation(
      AnthropicClient client,
      String userQuery,
      List<ToolUnion> tools,
      int maxRequests
  ) {
      var params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(4096L)
          .tools(tools)
          .addUserMessage(userQuery);
      Message response = null;

      for (int request = 0; request < maxRequests; request++) {
          response = client.messages().create(params.build());

          boolean paused = response.stopReason().filter(StopReason.PAUSE_TURN::equals).isPresent();
          if (!paused) {
              // Tidak dijeda: kembalikan respons
              return response;
          }

          // pause_turn: tambahkan respons yang dijeda sebagai pesan assistant, lalu lanjutkan
          params.addMessage(response);

          // Jika alat berjalan di dalam container, kirim kembali ID-nya agar file-nya tetap tersimpan
          response.container().ifPresent(container -> params.container(container.id()));
      }

      // Masih dijeda setelah maxRequests permintaan: kembalikan respons terakhir
      return response;
  }

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      Message response = handleServerToolConversation(
          client,
          "Use the code execution tool to find the 1,000th prime number.",
          List.of(ToolUnion.ofCodeExecutionTool20250825(CodeExecutionTool20250825.builder().build())),
          5
      );
      response.stopReason().ifPresent(IO::println);
  }
  ```

  ```php PHP
  $client = new Client();

  function handle_server_tool_conversation(
      Client $client,
      string $userQuery,
      array $tools,
      int $maxRequests = 5,
  ): Message {
      $messages = [['role' => 'user', 'content' => $userQuery]];
      $containerId = null;
      $requestCount = 0;

      do {
          $response = $client->messages->create(
              maxTokens: 4096,
              messages: $messages,
              model: Model::CLAUDE_OPUS_5_6,
              tools: $tools,
              container: $containerId,
          );

          if ($response->stopReason !== StopReason::PAUSE_TURN->value) {
              // Tidak dijeda: kembalikan respons
              return $response;
          }

          // pause_turn: tambahkan respons yang dijeda sebagai pesan assistant, lalu lanjutkan
          $messages[] = ['role' => 'assistant', 'content' => $response->content];

          // Jika alat berjalan di dalam container, kirim kembali ID-nya agar file-nya tetap tersimpan
          $containerId = $response->container->id ?? $containerId;
      } while (++$requestCount < $maxRequests);

      // Masih dijeda setelah $maxRequests permintaan: kembalikan respons terakhir
      return $response;
  }

  $response = handle_server_tool_conversation(
      $client,
      'Use the code execution tool to find the 1,000th prime number.',
      [new CodeExecutionTool20250825()],
  );
  echo $response->stopReason, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  def handle_server_tool_conversation(client, user_query, tools, max_requests: 5)
    messages = [{ role: "user", content: user_query }]
    container_id = nil
    response = nil

    max_requests.times do
      response = client.messages.create(
        model: Anthropic::Model::CLAUDE_OPUS_5_6,
        max_tokens: 4096,
        messages:,
        tools:,
        container: container_id
      )

      # Tidak dijeda: kembalikan respons
      return response unless response.stop_reason == :pause_turn

      # pause_turn: tambahkan respons yang dijeda sebagai pesan assistant, lalu lanjutkan
      messages << { role: "assistant", content: response.content }

      # Jika alat berjalan di container, kirim kembali ID-nya agar file-nya tetap disimpan
      container_id = response.container&.id || container_id
    end

    # Masih dijeda setelah max_requests permintaan: kembalikan respons terakhir
    response
  end

  response = handle_server_tool_conversation(
    client,
    "Use the code execution tool to find the 1,000th prime number.",
    [Anthropic::CodeExecutionTool20250825.new]
  )
  puts response.stop_reason
  ```

  ```rust Rust
  async fn handle_server_tool_conversation(
      client: &Client,
      user_query: &str,
      tools: Vec<ToolUnion>,
      max_requests: usize,
  ) -> anthropic::Result<Message> {
      let question = MessageParam::user(user_query);
      let mut params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(4096)
          .messages([question])
          .tools(tools)
          .build();
      let mut response = client.messages().create(&params).await?;

      for _ in 1..max_requests {
          if response.stop_reason != Some(StopReason::PauseTurn) {
              break;
          }

          // Jika alat dijalankan dalam container, kirim kembali ID-nya agar file-filenya tetap disimpan
          if let Some(container) = &response.container {
              params = params.container(&container.id);
          }

          // pause_turn: tambahkan respons yang dijeda sebagai pesan assistant, lalu lanjutkan
          params = params.add_message(response);
          response = client.messages().create(&params).await?;
      }

      // Tidak dijeda, atau masih dijeda setelah max_requests permintaan: kembalikan respons terakhir
      Ok(response)
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let query = "Use the code execution tool to find the 1,000th prime number.";
      let tools = vec![CodeExecutionTool20250825::new().into()];
      let response = handle_server_tool_conversation(&client, query, tools, 5).await?;
      if let Some(stop_reason) = response.stop_reason {
          println!("{stop_reason}");
      }
      Ok(())
  }
  ```
</CodeGroup>

Fungsi ini mengembalikan respons terakhir, yang hanya memuat bagian akhir dari giliran tersebut. Untuk menampilkan seluruh giliran atau untuk melanjutkan percakapan, simpan juga respons-respons yang dijeda.

Jika permintaan mengaktifkan Resumable Messages, yang masih dalam beta, lanjutkan respons `pause_turn` dengan token pelanjutannya. Permintaan lanjutan yang mengaktifkan Resumable Messages dan tidak memiliki token dapat mengembalikan error 400. Untuk langkah-langkahnya, lihat [Alat server](https://platform.claude.com/docs/id/build-with-claude/resumption-special-cases#server-tools) di Resumable Messages dengan fitur lain.

## Alasan berhenti vs. error

Penting untuk membedakan antara nilai `stop_reason` dan error yang sebenarnya:

### Alasan berhenti (respons berhasil)

* Bagian dari body respons
* Menunjukkan mengapa pembuatan berhenti secara normal
* Respons berisi konten yang valid, kecuali alasan berhentinya adalah [`schema_enforcement_failed`](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#schema-enforcement-failed)

### Error (permintaan gagal)

* Kode status HTTP 4xx atau 5xx
* Menunjukkan kegagalan pemrosesan permintaan
* Respons berisi detail error

<CodeGroup>
  ```bash cURL
  # cURL keluar dengan kode non-nol pada error HTTP jika memakai --fail-with-body; periksa
  # $? untuk error dan stop_reason untuk respons yang berhasil.
  curl --fail-with-body https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [{"role": "user", "content": "Hello!"}]
    }'
  ```

  ```bash CLI
  # CLI keluar dengan kode non-nol saat terjadi error API; stop_reason muncul jika berhasil.
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello!"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  try:
      response = client.messages.create(
          model="claude-opus-5-6",
          max_tokens=1024,
          messages=[{"role": "user", "content": "Hello!"}],
      )

      # Tangani respons yang berhasil dengan stop_reason
      if response.stop_reason == "max_tokens":
          print("Response was truncated")

  except anthropic.APIStatusError as e:
      # Tangani error yang sebenarnya
      match e.status_code:
          case 429:
              print("Rate limit exceeded")
          case 500:
              print("Server error")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  try {
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 1024,
      messages: [{ role: "user", content: "Hello!" }]
    });

    // Tangani respons yang berhasil dengan stop_reason
    if (response.stop_reason === "max_tokens") {
      console.log("Response was truncated");
    }
  } catch (err) {
    // Tangani error yang sebenarnya
    if (err instanceof Anthropic.APIError) {
      switch (err.status) {
        case 429:
          console.log("Rate limit exceeded");
          break;
        case 500:
          console.log("Server error");
          break;
      }
    } else {
      throw err;
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  try
  {
      var response = await client.Messages.Create(new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 1024,
          Messages = [new UserMessageParam { Content = "Hello!" }]
      });

      // Tangani respons yang berhasil dengan stop_reason
      if (response.StopReason == "max_tokens")
      {
          Console.WriteLine("Response was truncated");
      }
  }
  catch (AnthropicRateLimitException)
  {
      // Tangani error yang sebenarnya
      Console.WriteLine("Rate limit exceeded");
  }
  catch (Anthropic5xxException)
  {
      Console.WriteLine("Server error");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Hello!")),
  	},
  })
  if err != nil {
  	// Tangani error yang sebenarnya
  	var apiErr *anthropic.Error
  	if errors.As(err, &apiErr) {
  		switch apiErr.StatusCode {
  		case 429:
  			fmt.Println("Rate limit exceeded")
  		case 500:
  			fmt.Println("Server error")
  		}
  	}
  	log.Fatal(err)
  }

  // Tangani respons sukses dengan stop_reason
  if response.StopReason == "max_tokens" {
  	fmt.Println("Response was truncated")
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  try {
      Message response = client.messages().create(
          MessageCreateParams.builder()
              .model(Model.CLAUDE_OPUS_5_6)
              .maxTokens(1024L)
              .addUserMessage("Hello!")
              .build()
      );

      // Tangani respons yang berhasil dengan stop_reason
      if (response.stopReason().map(StopReason.MAX_TOKENS::equals).orElse(false)) {
          IO.println("Response was truncated");
      }
  } catch (RateLimitException e) {
      // Tangani error yang sebenarnya
      IO.println("Rate limit exceeded");
  } catch (AnthropicServiceException e) {
      if (e.statusCode() == 500) {
          IO.println("Server error");
      }
  }
  ```

  ```php PHP
  $client = new Client();

  try {
      $response = $client->messages->create(
          maxTokens: 1024,
          messages: [['role' => 'user', 'content' => 'Hello!']],
          model: Model::CLAUDE_OPUS_5_6,
      );

      // Tangani respons yang berhasil dengan stop_reason
      if ($response->stopReason === 'max_tokens') {
          echo 'Response was truncated', PHP_EOL;
      }
  } catch (RateLimitException $e) {
      // Tangani error yang sebenarnya
      echo 'Rate limit exceeded', PHP_EOL;
  } catch (InternalServerException $e) {
      echo 'Server error', PHP_EOL;
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  begin
    response = client.messages.create(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 1024,
      messages: [{ role: "user", content: "Hello!" }]
    )

    # Tangani respons yang berhasil dengan stop_reason
    if response.stop_reason == :max_tokens
      puts "Response was truncated"
    end
  rescue Anthropic::Errors::RateLimitError
    # Tangani error yang sebenarnya
    puts "Rate limit exceeded"
  rescue Anthropic::Errors::APIStatusError => e
    puts "Server error" if e.status == 500
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = MessageParam::user("Hello!");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      .messages([question])
      .build();

  match client.messages().create(params).await {
      // Tangani respons yang berhasil dengan stop_reason
      Ok(response) => {
          if response.stop_reason == Some(StopReason::MaxTokens) {
              println!("Response was truncated");
          }
      }
      // Tangani error yang sebenarnya
      Err(CallError::Api(error)) if error.status() == 429 => println!("Rate limit exceeded"),
      Err(CallError::Api(error)) if error.status() == 500 => println!("Server error"),
      Err(error) => return Err(error.into()),
  }
  ```
</CodeGroup>

## Pertimbangan streaming

Saat menggunakan streaming, `stop_reason`:

* Bernilai `null` dalam event `message_start` awal
* Disediakan dalam event `message_delta`
* Tidak disediakan dalam event lainnya

<CodeGroup>
  ```bash cURL
  # Event message_delta dalam stream SSE membawa stop_reason.
  curl -N https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "stream": true,
      "messages": [{"role": "user", "content": "Hello!"}]
    }'
  ```

  ```bash CLI
  # stop_reason muncul di event message_delta.
  ant messages create --stream \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello!"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  with client.messages.stream(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello!"}],
  ) as stream:
      for event in stream:
          if event.type == "message_delta":
              stop_reason = event.delta.stop_reason
              if stop_reason:
                  print(f"Stream ended with: {stop_reason}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const stream = client.messages.stream({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello!" }]
  });

  for await (const event of stream) {
    if (event.type === "message_delta" && event.delta.stop_reason) {
      console.log(`Stream ended with: ${event.delta.stop_reason}`);
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello!" }]
  };

  await foreach (var streamEvent in client.Messages.CreateStreaming(parameters))
  {
      switch (streamEvent.Value)
      {
          case RawMessageDeltaEvent deltaEvent when deltaEvent.Delta.StopReason is not null:
              Console.WriteLine($"Stream ended with: {deltaEvent.Delta.StopReason}");
              break;
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  stream := client.Messages.NewStreaming(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Hello!")),
  	},
  })

  // Akumulasikan event ke dalam Message akhir, yang membawa stop_reason.
  message := anthropic.Message{}
  for stream.Next() {
  	if err := message.Accumulate(stream.Current()); err != nil {
  		log.Fatal(err)
  	}
  }
  if err := stream.Err(); err != nil {
  	log.Fatal(err)
  }

  if message.StopReason != "" {
  	fmt.Printf("Stream ended with: %s\n", message.StopReason)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024L)
      .addUserMessage("Hello!")
      .build();

  // Kumpulkan event ke dalam Message akhir, yang memuat stop_reason.
  MessageAccumulator accumulator = MessageAccumulator.create();
  try (StreamResponse<RawMessageStreamEvent> streamResponse =
          client.messages().createStreaming(params)) {
      streamResponse.stream().forEach(accumulator::accumulate);
  }

  accumulator.message().stopReason().ifPresent(stopReason ->
      IO.println("Stream ended with: " + stopReason)
  );
  ```

  ```php PHP
  $client = new Client();

  $stream = $client->messages->createStream(
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello!']],
      model: Model::CLAUDE_OPUS_5_6,
  );

  foreach ($stream as $event) {
      if ($event instanceof \Anthropic\Messages\RawMessageDeltaEvent && $event->delta->stopReason !== null) {
          echo "Stream ended with: {$event->delta->stopReason}", PHP_EOL;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  stream = client.messages.stream(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello!" }]
  )

  stream.each do |event|
    next unless event.type == :message_delta
    stop_reason = event.delta.stop_reason
    puts "Stream ended with: #{stop_reason}" if stop_reason
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = MessageParam::user("Hello!");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      .messages([question])
      .build();

  let mut stream = client.messages().create_stream(params).await?;
  while let Some(event) = stream.try_next().await? {
      if let MessageStreamEvent::MessageDelta(event) = event
          && let Some(stop_reason) = event.delta.stop_reason
      {
          println!("Stream ended with: {stop_reason}");
      }
  }
  ```
</CodeGroup>

## Pola umum

### Menangani alur kerja penggunaan alat

<Tip>
  **Lebih sederhana dengan tool runner:** Contoh berikut menunjukkan penanganan alat secara manual. Untuk sebagian besar kasus penggunaan, [tool runner](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner) secara otomatis menangani eksekusi alat dengan kode yang jauh lebih sedikit.
</Tip>

Baik loop berikut maupun tool runner tidak mendukung alat asinkron. Loop berakhir pada respons pertama yang `stop_reason`-nya bukan `tool_use`, dan pada saat itu panggilan alat mungkin masih berjalan. Untuk loop yang mendukungnya, lihat [Membangun loop alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-loop).

<CodeGroup exclude="shell">
  ```python Python
  def complete_tool_workflow(client, user_query, tools):
      messages = [{"role": "user", "content": user_query}]

      while True:
          response = client.messages.create(
              model="claude-opus-5-6",
              max_tokens=1024,
              messages=messages,
              tools=tools,
          )

          if response.stop_reason == "tool_use":
              # Jalankan alat dan lanjutkan
              tool_results = execute_tools(response.content)
              messages.append({"role": "assistant", "content": response.content})
              messages.append({"role": "user", "content": tool_results})
          else:
              # Respons akhir
              return response
  ```

  ```typescript TypeScript
  async function completeToolWorkflow(
    client: Anthropic,
    userQuery: string,
    tools: Anthropic.ToolUnion[]
  ): Promise<Anthropic.Message> {
    const messages: Anthropic.MessageParam[] = [{ role: "user", content: userQuery }];

    while (true) {
      const response = await client.messages.create({
        model: "claude-opus-5-6",
        max_tokens: 1024,
        messages,
        tools
      });

      if (response.stop_reason === "tool_use") {
        // Jalankan alat dan lanjutkan
        const toolResults = executeTools(response.content);
        messages.push({ role: "assistant", content: response.content });
        messages.push({ role: "user", content: toolResults });
      } else {
        // Respons akhir
        return response;
      }
    }
  }
  ```

  ```csharp C#
  static async Task<Message> CompleteToolWorkflow(
      AnthropicClient client,
      string userQuery,
      List<ToolUnion> tools)
  {
      List<MessageParam> messages = [new UserMessageParam { Content = userQuery }];

      while (true)
      {
          var response = await client.Messages.Create(new MessageCreateParams
          {
              Model = Model.ClaudeOpus5_6,
              MaxTokens = 1024,
              Messages = messages,
              Tools = tools
          });

          if (response.StopReason == "tool_use")
          {
              // Jalankan alat dan lanjutkan
              var toolResults = ExecuteTools(response.Content);
              messages.Add(new AssistantMessageParam
              {
                  Content = response.Content.Select(block => new ContentBlockParam(block.Json)).ToList()
              });
              messages.Add(new UserMessageParam { Content = toolResults });
          }
          else
          {
              // Respons akhir
              return response;
          }
      }
  }
  ```

  ```go Go
  func completeToolWorkflow(
  	client anthropic.Client,
  	userQuery string,
  	tools []anthropic.ToolUnionParam,
  ) (*anthropic.Message, error) {
  	messages := []anthropic.MessageParam{anthropic.NewUserMessage(anthropic.NewTextBlock(userQuery))}

  	for {
  		response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  			Model:     anthropic.ModelClaudeOpus5_6,
  			MaxTokens: 1024,
  			Messages:  messages,
  			Tools:     tools,
  		})
  		if err != nil {
  			return nil, err
  		}

  		if response.StopReason != "tool_use" {
  			// Respons akhir
  			return response, nil
  		}

  		// Jalankan alat dan lanjutkan
  		toolResults := executeTools(response.Content)
  		var contentParams []anthropic.ContentBlockParamUnion
  		for _, block := range response.Content {
  			contentParams = append(contentParams, block.ToParam())
  		}
  		messages = append(messages, anthropic.NewAssistantMessage(contentParams...))
  		messages = append(messages, anthropic.NewUserMessage(toolResults...))
  	}
  }
  ```

  ```java Java
  static Message completeToolWorkflow(
      AnthropicClient client,
      String userQuery,
      List<Tool> tools
  ) {
      List<MessageParam> messages = new ArrayList<>();
      messages.add(MessageParam.ofUser(userQuery));

      while (true) {
          MessageCreateParams.Builder params = MessageCreateParams.builder()
              .model(Model.CLAUDE_OPUS_5_6)
              .maxTokens(1024L)
              .messages(messages);
          tools.forEach(params::addTool);

          Message response = client.messages().create(params.build());

          if (!response.stopReason().map(StopReason.TOOL_USE::equals).orElse(false)) {
              // Respons akhir
              return response;
          }

          // Jalankan alat dan lanjutkan
          List<ToolResultBlockParam> toolResults = executeTools(response.content());
          messages.add(response.toParam());
          messages.add(MessageParam.ofUserOfContentBlockParams(
              toolResults.stream().map(ContentBlockParam::ofToolResult).toList()));
      }
  }
  ```

  ```php PHP
  function complete_tool_workflow(Client $client, string $userQuery, array $tools)
  {
      $messages = [['role' => 'user', 'content' => $userQuery]];

      while (true) {
          $response = $client->messages->create(
              maxTokens: 1024,
              messages: $messages,
              model: 'claude-opus-5-6',
              tools: $tools,
          );

          if ($response->stopReason !== 'tool_use') {
              // Respons akhir
              return $response;
          }

          // Jalankan alat dan lanjutkan
          $toolResults = execute_tools($response->content);
          $messages[] = ['role' => 'assistant', 'content' => $response->content];
          $messages[] = ['role' => 'user', 'content' => $toolResults];
      }
  }
  ```

  ```ruby Ruby
  def complete_tool_workflow(client, user_query, tools)
    messages = [{ role: "user", content: user_query }]

    loop do
      response = client.messages.create(
        model: "claude-opus-5-6",
        max_tokens: 1024,
        messages: messages,
        tools: tools
      )

      # Respons akhir
      return response unless response.stop_reason == :tool_use

      # Jalankan alat dan lanjutkan
      tool_results = execute_tools(response.content)
      messages << { role: "assistant", content: response.content }
      messages << { role: "user", content: tool_results }
    end
  end
  ```

  ```rust Rust
  async fn complete_tool_workflow(
      client: &Client,
      user_query: &str,
      tools: Vec<Tool>,
  ) -> anthropic::Result<Message> {
      let question = MessageParam::user(user_query);
      let mut params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(1024)
          .messages([question])
          .tools(tools)
          .build();

      loop {
          let response = client.messages().create(&params).await?;
          if response.stop_reason != Some(StopReason::ToolUse) {
              // Respons akhir
              return Ok(response);
          }

          // Jalankan alat dan lanjutkan
          let tool_results = execute_tools(&response);
          params = params
              .add_message(response)
              .add_message(MessageParam::user(tool_results));
      }
  }
  ```
</CodeGroup>

### Memastikan respons lengkap

Jika permintaan mengaktifkan Resumable Messages, yang masih dalam tahap beta, `content` tidak menyertakan blok yang belum lengkap, sehingga contoh-contoh ini dapat kehilangan teks. Ikuti [Melanjutkan giliran](https://platform.claude.com/docs/id/build-with-claude/resumption#resume-a-turn) di Resumable Messages sebagai gantinya.

<CodeGroup exclude="shell">
  ```python Python
  def get_complete_response(client, prompt, max_attempts=3):
      messages = [{"role": "user", "content": prompt}]
      full_response = ""

      for _ in range(max_attempts):
          response = client.messages.create(
              model="claude-opus-5-6", messages=messages, max_tokens=4096
          )

          full_response += next(
              (block.text for block in response.content if block.type == "text"), ""
          )

          if response.stop_reason != "max_tokens":
              break

          # Lanjutkan dari titik terakhir berhenti
          messages = [
              {"role": "user", "content": prompt},
              {"role": "assistant", "content": full_response},
              {"role": "user", "content": "Please continue from where you left off."},
          ]

      return full_response
  ```

  ```typescript TypeScript
  async function getCompleteResponse(
    client: Anthropic,
    prompt: string,
    maxAttempts = 3
  ): Promise<string> {
    let messages: Anthropic.MessageParam[] = [{ role: "user", content: prompt }];
    let fullResponse = "";

    for (let i = 0; i < maxAttempts; i++) {
      const response = await client.messages.create({
        model: "claude-opus-5-6",
        max_tokens: 4096,
        messages
      });

      const textBlock = response.content.find((block) => block.type === "text");
      fullResponse += textBlock?.text ?? "";

      if (response.stop_reason !== "max_tokens") {
        break;
      }

      // Lanjutkan dari titik terakhir yang ditinggalkan
      messages = [
        { role: "user", content: prompt },
        { role: "assistant", content: fullResponse },
        { role: "user", content: "Please continue from where you left off." }
      ];
    }

    return fullResponse;
  }
  ```

  ```csharp C#
  static async Task<string> GetCompleteResponse(AnthropicClient client, string prompt, int maxAttempts = 3)
  {
      List<MessageParam> messages = [new UserMessageParam { Content = prompt }];
      var fullResponse = "";

      for (var i = 0; i < maxAttempts; i++)
      {
          var response = await client.Messages.Create(new MessageCreateParams
          {
              Model = Model.ClaudeOpus5_6,
              MaxTokens = 4096,
              Messages = messages
          });

          foreach (var block in response.Content)
          {
              if (block.TryPickText(out var textBlock))
              {
                  fullResponse += textBlock.Text;
                  break;
              }
          }

          if (response.StopReason != "max_tokens")
          {
              break;
          }

          // Lanjutkan dari titik terakhir yang ditinggalkan
          messages =
          [
              new UserMessageParam { Content = prompt },
              new AssistantMessageParam { Content = fullResponse },
              new UserMessageParam { Content = "Please continue from where you left off." }
          ];
      }

      return fullResponse;
  }
  ```

  ```go Go
  func getCompleteResponse(client anthropic.Client, prompt string, maxAttempts int) (string, error) {
  	messages := []anthropic.MessageParam{anthropic.NewUserMessage(anthropic.NewTextBlock(prompt))}
  	fullResponse := ""

  	for range maxAttempts {
  		response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  			Model:     anthropic.ModelClaudeOpus5_6,
  			MaxTokens: 4096,
  			Messages:  messages,
  		})
  		if err != nil {
  			return "", err
  		}

  		for _, block := range response.Content {
  			if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
  				fullResponse += textBlock.Text
  				break
  			}
  		}

  		if response.StopReason != "max_tokens" {
  			break
  		}

  		// Lanjutkan dari titik terakhir yang ditinggalkan
  		messages = []anthropic.MessageParam{
  			anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
  			anthropic.NewAssistantMessage(anthropic.NewTextBlock(fullResponse)),
  			anthropic.NewUserMessage(anthropic.NewTextBlock("Please continue from where you left off.")),
  		}
  	}

  	return fullResponse, nil
  }
  ```

  ```java Java
  static String getCompleteResponse(AnthropicClient client, String prompt, int maxAttempts) {
      List<MessageParam> messages = List.of(MessageParam.ofUser(prompt));
      StringBuilder fullResponse = new StringBuilder();

      for (int i = 0; i < maxAttempts; i++) {
          Message response = client.messages().create(
              MessageCreateParams.builder()
                  .model(Model.CLAUDE_OPUS_5_6)
                  .maxTokens(4096L)
                  .messages(messages)
                  .build()
          );

          response.content().stream()
              .filter(ContentBlock::isText)
              .findFirst()
              .ifPresent(block -> fullResponse.append(block.asText().text()));

          if (!response.stopReason().map(StopReason.MAX_TOKENS::equals).orElse(false)) {
              break;
          }

          // Lanjutkan dari titik terakhir yang ditinggalkan
          messages = List.of(
              MessageParam.ofUser(prompt),
              MessageParam.ofAssistant(fullResponse.toString()),
              MessageParam.ofUser("Please continue from where you left off.")
          );
      }

      return fullResponse.toString();
  }
  ```

  ```php PHP
  function get_complete_response(Client $client, string $prompt, int $maxAttempts = 3): string
  {
      $messages = [['role' => 'user', 'content' => $prompt]];
      $fullResponse = '';

      for ($i = 0; $i < $maxAttempts; $i++) {
          $response = $client->messages->create(
              maxTokens: 4096,
              messages: $messages,
              model: 'claude-opus-5-6',
          );

          $fullResponse .= array_find($response->content, static fn ($block): bool => $block->type === 'text')?->text ?? '';

          if ($response->stopReason !== 'max_tokens') {
              break;
          }

          // Lanjutkan dari titik terakhir yang ditinggalkan
          $messages = [
              ['role' => 'user', 'content' => $prompt],
              ['role' => 'assistant', 'content' => $fullResponse],
              ['role' => 'user', 'content' => 'Please continue from where you left off.'],
          ];
      }

      return $fullResponse;
  }
  ```

  ```ruby Ruby
  def get_complete_response(client, prompt, max_attempts: 3)
    messages = [{ role: "user", content: prompt }]
    full_response = +""

    max_attempts.times do
      response = client.messages.create(
        model: "claude-opus-5-6",
        max_tokens: 4096,
        messages: messages
      )

      full_response << response.content.find { it.type == :text }&.text.to_s

      break unless response.stop_reason == :max_tokens

      # Lanjutkan dari titik terakhir berhenti
      messages = [
        { role: "user", content: prompt },
        { role: "assistant", content: full_response },
        { role: "user", content: "Please continue from where you left off." }
      ]
    end

    full_response
  end
  ```

  ```rust Rust
  async fn get_complete_response(
      client: &Client,
      prompt: &str,
      max_attempts: usize,
  ) -> anthropic::Result<String> {
      let mut messages = vec![MessageParam::user(prompt)];
      let mut full_response = String::new();

      for _ in 0..max_attempts {
          let params = MessageCreateParams::builder()
              .model(Model::ClaudeOpus5_6)
              .max_tokens(4096)
              .messages(messages)
              .build();
          let response = client.messages().create(params).await?;
          full_response += &response.text();

          if response.stop_reason != Some(StopReason::MaxTokens) {
              break;
          }

          // Lanjutkan dari titik terakhir berhenti
          messages = vec![
              MessageParam::user(prompt),
              MessageParam::assistant(&full_response),
              MessageParam::user("Please continue from where you left off."),
          ];
      }

      Ok(full_response)
  }
  ```
</CodeGroup>

### Mendapatkan token maksimum tanpa mengetahui ukuran input

Dengan alasan berhenti `model_context_window_exceeded`, Anda dapat meminta token maksimum yang mungkin tanpa menghitung ukuran input:

<CodeGroup exclude="shell">
  ```python Python
  def get_max_possible_tokens(client, prompt):
      """
      Get as many tokens as possible within the model's context window
      without needing to calculate input token count
      """
      response = client.beta.messages.create(
          model="claude-opus-5-6",
          messages=[{"role": "user", "content": prompt}],
          max_tokens=20000,  # Python SDK requires streaming for max_tokens above ~21k
      )

      match response.stop_reason:
          case "model_context_window_exceeded":
              # Mendapat token maksimum yang dimungkinkan sesuai ukuran input
              print(
                  f"Generated {response.usage.output_tokens} tokens (context limit reached)"
              )
          case "max_tokens":
              # Mendapat token tepat sebanyak yang diminta
              print(
                  f"Generated {response.usage.output_tokens} tokens (max_tokens reached)"
              )
          case _:
              # Penyelesaian alami
              print(
                  f"Generated {response.usage.output_tokens} tokens (natural completion)"
              )

      return next((block.text for block in response.content if block.type == "text"), "")
  ```

  ```typescript TypeScript
  async function getMaxPossibleTokens(client: Anthropic, prompt: string): Promise<string> {
    const response = await client.beta.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 20000,
      messages: [{ role: "user", content: prompt }]
    });

    const tokens = response.usage.output_tokens;
    switch (response.stop_reason) {
      case "model_context_window_exceeded":
        // Mendapatkan token maksimum yang dimungkinkan berdasarkan ukuran input
        console.log(`Generated ${tokens} tokens (context limit reached)`);
        break;
      case "max_tokens":
        // Mendapatkan token tepat sebanyak yang diminta
        console.log(`Generated ${tokens} tokens (max_tokens reached)`);
        break;
      default:
        // Penyelesaian alami
        console.log(`Generated ${tokens} tokens (natural completion)`);
    }

    const textBlock = response.content.find((block) => block.type === "text");
    return textBlock?.text ?? "";
  }
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Messages;
  using Model = Anthropic.Models.Messages.Model;

  static async Task<string> GetMaxPossibleTokens(AnthropicClient client, string prompt)
  {
      var response = await client.Beta.Messages.Create(new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 20000,
          Messages = [new BetaUserMessageParam { Content = prompt }]
      });

      var tokens = response.Usage.OutputTokens;
      var reason = response.StopReason?.Value();
      if (reason == BetaStopReason.ModelContextWindowExceeded)
      {
          // Mendapatkan jumlah token maksimum yang dimungkinkan berdasarkan ukuran input
          Console.WriteLine($"Generated {tokens} tokens (context limit reached)");
      }
      else if (reason == BetaStopReason.MaxTokens)
      {
          // Mendapatkan jumlah token persis seperti yang diminta
          Console.WriteLine($"Generated {tokens} tokens (max_tokens reached)");
      }
      else
      {
          // Penyelesaian alami
          Console.WriteLine($"Generated {tokens} tokens (natural completion)");
      }

      return response.Content.Select(b => b.Value).OfType<BetaTextBlock>().FirstOrDefault()?.Text ?? "";
  }
  ```

  ```go Go
  func getMaxPossibleTokens(client anthropic.Client, prompt string) (string, error) {
  	response, err := client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 20000,
  		Messages: []anthropic.BetaMessageParam{
  			anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(prompt)),
  		},
  	})
  	if err != nil {
  		return "", err
  	}

  	tokens := response.Usage.OutputTokens
  	switch response.StopReason {
  	case anthropic.BetaStopReasonModelContextWindowExceeded:
  		// Mendapat token maksimum yang dimungkinkan berdasarkan ukuran input
  		fmt.Printf("Generated %d tokens (context limit reached)\n", tokens)
  	case anthropic.BetaStopReasonMaxTokens:
  		// Mendapat token tepat sebanyak yang diminta
  		fmt.Printf("Generated %d tokens (max_tokens reached)\n", tokens)
  	default:
  		// Penyelesaian alami
  		fmt.Printf("Generated %d tokens (natural completion)\n", tokens)
  	}

  	for _, block := range response.Content {
  		if textBlock, ok := block.AsAny().(anthropic.BetaTextBlock); ok {
  			return textBlock.Text, nil
  		}
  	}
  	return "", nil
  }
  ```

  ```java Java
  import com.anthropic.models.beta.messages.BetaContentBlock;
  import com.anthropic.models.beta.messages.BetaMessage;
  import com.anthropic.models.beta.messages.BetaStopReason;
  import com.anthropic.models.beta.messages.MessageCreateParams;

  static String getMaxPossibleTokens(AnthropicClient client, String prompt) {
      BetaMessage response = client.beta().messages().create(
          MessageCreateParams.builder()
              .model(Model.CLAUDE_OPUS_5_6)
              .maxTokens(20000L)
              .addUserMessage(prompt)
              .build()
      );

      long tokens = response.usage().outputTokens();
      BetaStopReason reason = response.stopReason().orElse(BetaStopReason.END_TURN);
      if (reason.equals(BetaStopReason.MODEL_CONTEXT_WINDOW_EXCEEDED)) {
          // Mendapatkan token maksimum yang dimungkinkan berdasarkan ukuran input
          IO.println("Generated " + tokens + " tokens (context limit reached)");
      } else if (reason.equals(BetaStopReason.MAX_TOKENS)) {
          // Mendapatkan token tepat sebanyak yang diminta
          IO.println("Generated " + tokens + " tokens (max_tokens reached)");
      } else {
          // Penyelesaian alami
          IO.println("Generated " + tokens + " tokens (natural completion)");
      }

      return response.content().stream()
          .filter(BetaContentBlock::isText)
          .findFirst()
          .map(block -> block.asText().text())
          .orElse("");
  }
  ```

  ```php PHP
  function get_max_possible_tokens(Client $client, string $prompt): string
  {
      $response = $client->beta->messages->create(
          maxTokens: 20000,
          messages: [['role' => 'user', 'content' => $prompt]],
          model: 'claude-opus-5-6',
      );

      $tokens = $response->usage->outputTokens;
      echo match ($response->stopReason) {
          // Mendapat token maksimum yang dimungkinkan sesuai ukuran input
          'model_context_window_exceeded' => "Generated {$tokens} tokens (context limit reached)",
          // Mendapat token tepat sesuai jumlah yang diminta
          'max_tokens' => "Generated {$tokens} tokens (max_tokens reached)",
          // Penyelesaian alami
          default => "Generated {$tokens} tokens (natural completion)",
      }, PHP_EOL;

      return array_find($response->content, static fn ($block): bool => $block->type === 'text')?->text ?? '';
  }
  ```

  ```ruby Ruby
  def get_max_possible_tokens(client, prompt)
    response = client.beta.messages.create(
      model: "claude-opus-5-6",
      max_tokens: 20000,
      messages: [{ role: "user", content: prompt }]
    )

    tokens = response.usage.output_tokens
    case response.stop_reason
    when :model_context_window_exceeded
      # Mendapat token maksimum yang dimungkinkan sesuai ukuran input
      puts "Generated #{tokens} tokens (context limit reached)"
    when :max_tokens
      # Mendapat token tepat sebanyak yang diminta
      puts "Generated #{tokens} tokens (max_tokens reached)"
    else
      # Penyelesaian alami
      puts "Generated #{tokens} tokens (natural completion)"
    end

    response.content.find { it.type == :text }.text
  end
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::{
          beta::messages::{BetaMessageParam, BetaStopReason, MessageCreateParams},
          messages::Model,
      },
  };

  /// Dapatkan token sebanyak mungkin dalam "context window" (jendela konteks) model
  /// tanpa perlu menghitung jumlah token input
  async fn get_max_possible_tokens(client: &Client, prompt: &str) -> anthropic::Result<String> {
      let question = BetaMessageParam::user(prompt);
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(20_000)
          .messages([question])
          .build();
      let response = client.beta().messages().create(params).await?;

      let outcome = match response.stop_reason {
          // Mendapatkan token maksimum yang mungkin sesuai ukuran input
          Some(BetaStopReason::ModelContextWindowExceeded) => "context limit reached",
          // Mendapatkan token persis sesuai yang diminta
          Some(BetaStopReason::MaxTokens) => "max_tokens reached",
          _ => "natural completion",
      };
      let tokens = response.usage.output_tokens;
      println!("Generated {tokens} tokens ({outcome})");

      Ok(response.text())
  }
  ```
</CodeGroup>

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Penolakan dan fallback" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback">
    Coba ulang permintaan yang ditolak pada model fallback, di sisi server atau di klien Anda.
  </Card>

  <Card title="Tool runner (SDK)" icon="wrench" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner">
    Biarkan SDK mengelola loop `tool_use`, pemformatan hasil, dan percobaan ulang untuk Anda.
  </Card>

  <Card title="Streaming pesan" icon="lightning" href="https://platform.claude.com/docs/id/build-with-claude/streaming">
    Baca `stop_reason` dari event `message_delta` saat streaming.
  </Card>

  <Card title="Error" icon="info" href="https://platform.claude.com/docs/id/api/errors">
    Tangani error HTTP 4xx dan 5xx, yang berbeda dari alasan berhenti.
  </Card>
</CardGroup>
