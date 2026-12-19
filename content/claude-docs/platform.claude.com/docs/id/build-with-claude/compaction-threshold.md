---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/compaction-threshold
fetched_at: 2026-12-19T02:10:55.234426Z
sha256: 640b2c89ea45233604703d011b31b7c24c57369dedd1e59a03796f38887e5831
---

---
title: Compaction pada ambang batas token
url: https://platform.claude.com/docs/id/build-with-claude/compaction-threshold
description: Biarkan API meringkas konteks lama secara otomatis, di dalam permintaan biasa, ketika percakapan mencapai ambang batas token yang Anda tetapkan.
featureMetadata:
  status: beta
  betaHeader: compact-2026-01-12
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Hasil compaction sisi server dikembalikan dan dikirim bolak-balik secara stateless melalui respons API.
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-mythos-preview
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-haiku-4-5-20251001
    - claude-opus-4-8
    - claude-opus-4-7
    - claude-opus-4-6
    - claude-sonnet-4-6
  supportedPlatforms:
    Claude API: beta
    Amazon Bedrock: beta
    Amazon Bedrock (bedrock-runtime): beta
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

**Dukungan API**: Penggunaan berbeda menurut produk.

* **Messages API**: Aktifkan dengan edit `compact_20260112`; compaction dimulai pada 150.000 token input secara default.
* **Managed Agents**: Selalu aktif. Melakukan compaction pada riwayat percakapan sesi agar muat dalam jendela konteks.

“Threshold compaction” (pemadatan berbasis ambang batas) adalah jenis “compaction” (pemadatan) yang otomatis: Anda menetapkan “token threshold” (ambang batas token) pada permintaan biasa Anda, dan API meringkas konteks lama di tengah permintaan begitu ambang batas tersebut tercapai. Fitur ini didukung bersama compaction sesuai permintaan, di mana Anda yang memutuskan kapan ringkasan ditulis (lihat [Compaction sesuai permintaan](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand)). Untuk memilih di antara keduanya, lihat [Pilih cara melakukan compaction](https://platform.claude.com/docs/id/build-with-claude/compaction#choose-how-to-compact).

Compaction memperluas panjang konteks efektif untuk percakapan dan tugas yang berjalan lama dengan meringkas konteks lama secara otomatis saat mendekati batas “context window” (jendela konteks). Compaction juga menjaga konteks aktif tetap kecil: seiring percakapan bertambah panjang, kualitas respons menurun, sehingga compaction menggantikan konten lama dengan ringkasan yang padat.

<Tip>
  Untuk penjelasan lebih mendalam tentang mengapa konteks panjang menurunkan kualitas dan bagaimana compaction membantu, lihat [Rekayasa konteks yang efektif](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents).
</Tip>

Ini ideal untuk:

* Percakapan multi-giliran berbasis chat di mana Anda ingin pengguna menggunakan satu chat dalam jangka waktu yang lama
* Prompt berorientasi tugas yang memerlukan banyak pekerjaan lanjutan (sering kali berupa “tool use” (penggunaan alat)) yang mungkin melebihi jendela konteks

## Cara kerja compaction

Ketika compaction diaktifkan, Claude secara otomatis meringkas percakapan Anda ketika mencapai ambang batas token yang dikonfigurasi. API akan:

1. Mendeteksi ketika token input mencapai ambang batas pemicu yang Anda tentukan.
2. Menghasilkan ringkasan dari percakapan saat ini.
3. Membuat blok `compaction` yang berisi ringkasan tersebut.
4. Melanjutkan respons dengan konteks yang telah dipadatkan.

Pada permintaan berikutnya, tambahkan respons ke pesan Anda. API secara otomatis membuang semua blok konten sebelum blok `compaction`, dan melanjutkan percakapan dari ringkasan.

<Frame>
  ![Compaction flow (alur pemadatan): ketika token input mencapai trigger (pemicu), Claude menulis ringkasan ke dalam compaction block (blok compaction) dan melanjutkan](https://platform.claude.com/docs/id/images/compaction-flow.svg)

  * Tempat setiap langkah berjalan
    * Server
      * Langkah server
        * Token input melebihi ambang batas pemicu
        * Percakapan diringkas
        * Blok compaction dibuat berisi ringkasan
        * Respons berlanjut dengan konteks yang dipadatkan
    * permintaan berikutnya
      * Klien
      * Langkah klien
        * Tambahkan respons ke pesan
  * Pesan sebelum blok compaction dibuang pada permintaan berikutnya
</Frame>

## Penggunaan dasar

Aktifkan compaction dengan menambahkan strategi `compact_20260112` ke `context_management.edits` dalam permintaan Messages API Anda.

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: compact-2026-01-12" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-5",
      "max_tokens": 16000,
      "messages": [
        {
          "role": "user",
          "content": "Help me build a website"
        }
      ],
      "context_management": {
        "edits": [
          {
            "type": "compact_20260112"
          }
        ]
      }
    }'
  ```

  ```bash CLI
  ant beta:messages create --beta compact-2026-01-12 <<'YAML'
  model: claude-opus-5-5
  max_tokens: 16000
  messages:
    - role: user
      content: Help me build a website
  context_management:
    edits:
      - type: compact_20260112
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  messages = [{"role": "user", "content": "Help me build a website"}]

  response = client.beta.messages.create(
      betas=["compact-2026-01-12"],
      model="claude-opus-5-5",
      max_tokens=16000,
      messages=messages,
      context_management={"edits": [{"type": "compact_20260112"}]},
  )

  # Tambahkan respons (termasuk blok compaction apa pun) untuk melanjutkan percakapan
  messages.append({"role": "assistant", "content": response.content})
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const messages: Anthropic.Beta.Messages.BetaMessageParam[] = [
    { role: "user", content: "Help me build a website" }
  ];

  const response = await client.beta.messages.create({
    betas: ["compact-2026-01-12"],
    model: "claude-opus-5-5",
    max_tokens: 16000,
    messages,
    context_management: {
      edits: [
        {
          type: "compact_20260112"
        }
      ]
    }
  });

  // Tambahkan respons (termasuk blok compaction apa pun) untuk melanjutkan percakapan
  messages.push({
    role: "assistant",
    content: response.content
  });
  ```

  ```csharp C#
  AnthropicClient client = new();

  var messages = new List<BetaMessageParam>
  {
      new BetaUserMessageParam { Content = "Help me build a website" }
  };

  var parameters = new MessageCreateParams
  {
      Betas = ["compact-2026-01-12"],
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 16000,
      Messages = messages,
      ContextManagement = new BetaContextManagementConfig
      {
          Edits = [new BetaCompact20260112Edit()]
      }
  };

  var response = await client.Beta.Messages.Create(parameters);

  // Tambahkan respons (termasuk blok compaction apa pun) untuk melanjutkan percakapan
  messages.Add(new BetaAssistantMessageParam
  {
      Content = response.Content.Select(block => new BetaContentBlockParam(block.Json)).ToList()
  });

  Console.WriteLine(response);
  ```

  ```go Go
  client := anthropic.NewClient()

  messages := []anthropic.BetaMessageParam{
  	anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Help me build a website")),
  }

  response, err := client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_5,
  	MaxTokens: 16000,
  	Messages:  messages,
  	ContextManagement: anthropic.BetaContextManagementConfigParam{
  		Edits: []anthropic.BetaContextManagementConfigEditUnionParam{
  			{OfCompact20260112: &anthropic.BetaCompact20260112EditParam{}},
  		},
  	},
  	Betas: []anthropic.AnthropicBeta{"compact-2026-01-12"},
  })
  if err != nil {
  	log.Fatal(err)
  }

  // Tambahkan respons (termasuk blok compaction apa pun) untuk melanjutkan percakapan
  messages = append(messages, response.ToParam())

  fmt.Println(response)
  ```

  ```java Java
  import com.anthropic.models.beta.messages.BetaContextManagementConfig;
  import com.anthropic.models.beta.messages.BetaCompact20260112Edit;
  // ...

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      MessageCreateParams params = MessageCreateParams.builder()
          .addBeta("compact-2026-01-12")
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(16000L)
          .addUserMessage("Help me build a website")
          .contextManagement(BetaContextManagementConfig.builder()
              .addEdit(BetaCompact20260112Edit.builder().build())
              .build())
          .build();

      BetaMessage response = client.beta().messages().create(params);

      // Untuk melanjutkan percakapan, tambahkan response.toParam() (termasuk blok
      // compaction apa pun) ke messages pada permintaan berikutnya
      System.out.println(response);
  }
  ```

  ```php PHP
  $client = new Client();

  $messages = [
      ['role' => 'user', 'content' => 'Help me build a website']
  ];

  $response = $client->beta->messages->create(
      maxTokens: 16000,
      messages: $messages,
      model: Model::CLAUDE_OPUS_5_5,
      betas: ['compact-2026-01-12'],
      contextManagement: [
          'edits' => [
              ['type' => 'compact_20260112']
          ]
      ]
  );

  // Tambahkan respons (termasuk blok compaction apa pun) untuk melanjutkan percakapan
  $messages[] = ['role' => 'assistant', 'content' => $response->content];

  echo json_encode($response, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  messages = [
    { role: "user", content: "Help me build a website" }
  ]

  response = client.beta.messages.create(
    betas: ["compact-2026-01-12"],
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 16000,
    messages: messages,
    context_management: {
      edits: [{ type: "compact_20260112" }]
    }
  )

  # Tambahkan respons (termasuk blok compaction apa pun) untuk melanjutkan percakapan
  messages << { role: "assistant", content: response.content }

  puts response
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let edit = BetaCompact20260112Edit::new();
  let question = BetaMessageParam::user("Help me build a website");
  let params = MessageCreateParams::new(Model::ClaudeOpus5_5, [question], 16_000)
      .add_beta(AnthropicBeta::Compact2026_01_12)
      .context_management(BetaContextManagementConfig::new().add_edit(edit));
  let response = client.beta().messages().create(&params).await?;

  // Tambahkan respons (termasuk blok compaction apa pun) untuk melanjutkan percakapan
  let params = params.add_message(response);
  ```
</CodeGroup>

`max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) pada permintaan juga membatasi ringkasan. Jika batasnya terlalu rendah, ringkasan dapat terpotong atau tidak ada, dan API tidak mengembalikan error.

## Parameter

| Parameter | Tipe | Default | Deskripsi |
| ----- | ----- | ----- | ----- |
| `type` | string | Wajib | Harus berupa `"compact_20260112"` |
| `trigger` | object | `{"type": "input_tokens", "value": 150000}` | Kapan compaction dipicu. `input_tokens` adalah satu-satunya tipe pemicu yang didukung. `value` harus minimal 50.000 token. |
| `pause_after_compaction` | boolean | `false` | Apakah akan berhenti sejenak setelah menghasilkan ringkasan compaction |
| `instructions` | string | `null` | Prompt peringkasan kustom. Sepenuhnya menggantikan prompt default jika diberikan. |

### Konfigurasi pemicu

Konfigurasikan kapan compaction dipicu menggunakan parameter `trigger`:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: compact-2026-01-12" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-5",
      "max_tokens": 16000,
      "messages": [
        {
          "role": "user",
          "content": "Help me build a website"
        }
      ],
      "context_management": {
        "edits": [
          {
            "type": "compact_20260112",
            "trigger": {
              "type": "input_tokens",
              "value": 150000
            }
          }
        ]
      }
    }'
  ```

  ```bash CLI
  ant beta:messages create --beta compact-2026-01-12 <<'YAML'
  model: claude-opus-5-5
  max_tokens: 16000
  messages:
    - role: user
      content: Help me build a website
  context_management:
    edits:
      - type: compact_20260112
        trigger:
          type: input_tokens
          value: 150000
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()
  messages = [{"role": "user", "content": "Help me build a website"}]
  response = client.beta.messages.create(
      betas=["compact-2026-01-12"],
      model="claude-opus-5-5",
      max_tokens=16000,
      messages=messages,
      context_management={
          "edits": [
              {
                  "type": "compact_20260112",
                  "trigger": {"type": "input_tokens", "value": 150000},
              }
          ]
      },
  )
  ```

  ```typescript TypeScript
  const client = new Anthropic();
  const messages: Anthropic.Beta.Messages.BetaMessageParam[] = [
    { role: "user", content: "Help me build a website" }
  ];

  const response = await client.beta.messages.create({
    betas: ["compact-2026-01-12"],
    model: "claude-opus-5-5",
    max_tokens: 16000,
    messages,
    context_management: {
      edits: [
        {
          type: "compact_20260112",
          trigger: {
            type: "input_tokens",
            value: 150000
          }
        }
      ]
    }
  });
  ```

  ```csharp C#
  AnthropicClient client = new();
  List<BetaMessageParam> messages = [new BetaUserMessageParam { Content = "Help me build a website" }];

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 16000,
      Betas = ["compact-2026-01-12"],
      Messages = messages,
      ContextManagement = new BetaContextManagementConfig
      {
          Edits = [new BetaCompact20260112Edit
          {
              Trigger = new BetaInputTokensTrigger(150000)
          }]
      }
  };

  var message = await client.Beta.Messages.Create(parameters);
  Console.WriteLine(message);
  ```

  ```go Go
  client := anthropic.NewClient()
  messages := []anthropic.BetaMessageParam{anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Help me build a website"))}

  response, err := client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_5,
  	MaxTokens: 16000,
  	Messages:  messages,
  	ContextManagement: anthropic.BetaContextManagementConfigParam{
  		Edits: []anthropic.BetaContextManagementConfigEditUnionParam{
  			{OfCompact20260112: &anthropic.BetaCompact20260112EditParam{
  				Trigger: anthropic.BetaInputTokensTriggerParam{Value: 150000},
  			}},
  		},
  	},
  	Betas: []anthropic.AnthropicBeta{"compact-2026-01-12"},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response)
  ```

  ```java Java
  import com.anthropic.models.beta.messages.BetaContextManagementConfig;
  import com.anthropic.models.beta.messages.BetaCompact20260112Edit;
  import com.anthropic.models.beta.messages.BetaInputTokensTrigger;
  // ...

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(16000L)
          .addBeta("compact-2026-01-12")
          .addUserMessage("Help me build a website")
          .contextManagement(BetaContextManagementConfig.builder()
              .addEdit(BetaCompact20260112Edit.builder()
                  .trigger(BetaInputTokensTrigger.builder()
                      .value(150000L)
                      .build())
                  .build())
              .build())
          .build();

      BetaMessage response = client.beta().messages().create(params);
      System.out.println(response);
  }
  ```

  ```php PHP
  $client = new Client();
  $messages = [['role' => 'user', 'content' => 'Help me build a website']];

  $message = $client->beta->messages->create(
      maxTokens: 16000,
      messages: $messages,
      model: Model::CLAUDE_OPUS_5_5,
      betas: ['compact-2026-01-12'],
      contextManagement: [
          'edits' => [
              [
                  'type' => 'compact_20260112',
                  'trigger' => [
                      'type' => 'input_tokens',
                      'value' => 150000
                  ]
              ]
          ]
      ]
  );

  echo $message;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new
  messages = [{ role: "user", content: "Help me build a website" }]

  response = client.beta.messages.create(
    betas: ["compact-2026-01-12"],
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 16000,
    messages: messages,
    context_management: {
      edits: [
        {
          type: "compact_20260112",
          trigger: {
            type: "input_tokens",
            value: 150000
          }
        }
      ]
    }
  )
  puts response
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let edit = BetaCompact20260112Edit::new().trigger(BetaInputTokensTrigger::new(150_000));
  let question = BetaMessageParam::user("Help me build a website");
  let params = MessageCreateParams::new(Model::ClaudeOpus5_5, [question], 16_000)
      .add_beta(AnthropicBeta::Compact2026_01_12)
      .context_management(BetaContextManagementConfig::new().add_edit(edit));
  let response = client.beta().messages().create(params).await?;
  ```
</CodeGroup>

### Instruksi peringkasan kustom

Prompt peringkasan default bervariasi menurut model. Setiap prompt default menginstruksikan Claude untuk menulis ringkasan di dalam tag `<summary></summary>` yang berisi informasi yang diperlukan untuk melanjutkan tugas dalam jendela konteks berikutnya. Sebagai contoh, berikut adalah salah satu prompt default:

```text wrap
You have written a partial transcript for the initial task above. Please write a summary of the transcript. The purpose of this summary is to provide continuity so you can continue to make progress towards solving the task in a future context, where the raw history above may not be accessible and will be replaced with this summary. Write down anything that would be helpful, including the state, next steps, learnings etc. You must wrap your summary in a <summary></summary> block.
```

Untuk menggunakan prompt Anda sendiri, atur `instructions` (csharp, go: `Instructions`). Prompt tersebut menggantikan prompt default sepenuhnya:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: compact-2026-01-12" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-5",
      "max_tokens": 16000,
      "messages": [
        {
          "role": "user",
          "content": "Help me build a website"
        }
      ],
      "context_management": {
        "edits": [
          {
            "type": "compact_20260112",
            "instructions": "Focus on preserving code snippets, variable names, and technical decisions."
          }
        ]
      }
    }'
  ```

  ```bash CLI
  ant beta:messages create --beta compact-2026-01-12 <<'YAML'
  model: claude-opus-5-5
  max_tokens: 16000
  messages:
    - role: user
      content: Help me build a website
  context_management:
    edits:
      - type: compact_20260112
        instructions: >-
          Focus on preserving code snippets, variable names, and
          technical decisions.
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()
  messages = [{"role": "user", "content": "Help me build a website"}]
  response = client.beta.messages.create(
      betas=["compact-2026-01-12"],
      model="claude-opus-5-5",
      max_tokens=16000,
      messages=messages,
      context_management={
          "edits": [
              {
                  "type": "compact_20260112",
                  "instructions": "Focus on preserving code snippets, variable names, and technical decisions.",
              }
          ]
      },
  )
  ```

  ```typescript TypeScript
  const client = new Anthropic();
  const messages: Anthropic.Beta.Messages.BetaMessageParam[] = [
    { role: "user", content: "Help me build a website" }
  ];

  const response = await client.beta.messages.create({
    betas: ["compact-2026-01-12"],
    model: "claude-opus-5-5",
    max_tokens: 16000,
    messages,
    context_management: {
      edits: [
        {
          type: "compact_20260112",
          instructions:
            "Focus on preserving code snippets, variable names, and technical decisions."
        }
      ]
    }
  });
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Betas = ["compact-2026-01-12"],
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 16000,
      Messages =
      [
          new BetaUserMessageParam { Content = "Help me build a Python web scraper" },
          new BetaAssistantMessageParam { Content = "I'll help you build a web scraper..." },
          new BetaUserMessageParam { Content = "Add support for JavaScript-rendered pages" }
      ],
      ContextManagement = new BetaContextManagementConfig
      {
          Edits = [new BetaCompact20260112Edit
          {
              Instructions = "Focus on preserving code snippets, variable names, and technical decisions."
          }]
      }
  };

  var message = await client.Beta.Messages.Create(parameters);
  Console.WriteLine(message);
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_5,
  	MaxTokens: 16000,
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Help me build a Python web scraper")),
  		{OfAssistant: &anthropic.BetaAssistantMessageParam{Content: []anthropic.BetaContentBlockParamUnion{anthropic.NewBetaTextBlock("I'll help you build a web scraper...")}}},
  		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Add support for JavaScript-rendered pages")),
  	},
  	ContextManagement: anthropic.BetaContextManagementConfigParam{
  		Edits: []anthropic.BetaContextManagementConfigEditUnionParam{
  			{OfCompact20260112: &anthropic.BetaCompact20260112EditParam{
  				Instructions: anthropic.String("Focus on preserving code snippets, variable names, and technical decisions."),
  			}},
  		},
  	},
  	Betas: []anthropic.AnthropicBeta{"compact-2026-01-12"},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response)
  ```

  ```java Java
  import com.anthropic.models.beta.messages.BetaContextManagementConfig;
  import com.anthropic.models.beta.messages.BetaCompact20260112Edit;
  // ...

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      MessageCreateParams params = MessageCreateParams.builder()
          .addBeta("compact-2026-01-12")
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(16000L)
          .addUserMessage("Help me build a Python web scraper")
          .addAssistantMessage("I'll help you build a web scraper...")
          .addUserMessage("Add support for JavaScript-rendered pages")
          .contextManagement(BetaContextManagementConfig.builder()
              .addEdit(BetaCompact20260112Edit.builder()
                  .instructions("Focus on preserving code snippets, variable names, and technical decisions.")
                  .build())
              .build())
          .build();

      BetaMessage response = client.beta().messages().create(params);
      System.out.println(response);
  }
  ```

  ```php PHP
  $client = new Client();

  $response = $client->beta->messages->create(
      maxTokens: 16000,
      messages: [
          ['role' => 'user', 'content' => 'Help me build a Python web scraper'],
          ['role' => 'assistant', 'content' => "I'll help you build a web scraper..."],
          ['role' => 'user', 'content' => 'Add support for JavaScript-rendered pages']
      ],
      model: Model::CLAUDE_OPUS_5_5,
      betas: ['compact-2026-01-12'],
      contextManagement: [
          'edits' => [
              [
                  'type' => 'compact_20260112',
                  'instructions' => 'Focus on preserving code snippets, variable names, and technical decisions.'
              ]
          ]
      ]
  );

  echo json_encode($response, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.beta.messages.create(
    betas: ["compact-2026-01-12"],
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 16000,
    messages: [
      { role: "user", content: "Help me build a Python web scraper" },
      { role: "assistant", content: "I'll help you build a web scraper..." },
      { role: "user", content: "Add support for JavaScript-rendered pages" }
    ],
    context_management: {
      edits: [
        {
          type: "compact_20260112",
          instructions:
            "Focus on preserving code snippets, variable names, and technical decisions."
        }
      ]
    }
  )

  puts response
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let edit = BetaCompact20260112Edit::new().instructions(
      "Focus on preserving code snippets, variable names, and technical decisions.",
  );
  let question = BetaMessageParam::user("Help me build a website");
  let params = MessageCreateParams::new(Model::ClaudeOpus5_5, [question], 16_000)
      .add_beta(AnthropicBeta::Compact2026_01_12)
      .context_management(BetaContextManagementConfig::new().add_edit(edit));
  let response = client.beta().messages().create(params).await?;
  ```
</CodeGroup>

Dengan `instructions` (csharp, go: `Instructions`) kustom, model-model berikut meringkas hanya dari percakapan yang terlihat, sehingga detail yang hanya terdapat dalam blok thinking sebelumnya tidak masuk ke ringkasan:

* Claude Fable 5.2 dan Claude Fable 5.1
* Claude Mythos 5.2 dan Claude Mythos 5.1
* Claude Opus 5.5
* Claude Sonnet 5.5
* Claude Haiku 5.5

Jika ringkasan memerlukan detail tersebut, pertahankan prompt default.

### Berhenti sejenak setelah compaction

Gunakan `pause_after_compaction` untuk menghentikan sejenak API setelah menghasilkan ringkasan compaction. Ini memungkinkan Anda menambahkan blok konten tambahan (seperti mempertahankan pesan terbaru atau pesan berorientasi instruksi tertentu) sebelum API melanjutkan respons.

Ketika diaktifkan, API mengembalikan pesan dengan alasan berhenti `compaction` setelah menghasilkan blok compaction:

<CodeGroup>
  ```bash cURL
  # pause_after_compaction menghentikan respons tepat setelah ringkasan
  # compaction sehingga Anda dapat menyesuaikan pesan sebelum melanjutkan. Melanjutkan
  # butuh logika lebih dari sekadar perintah shell sekali jalan. Satu permintaan yang dijeda:
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: compact-2026-01-12" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-5",
      "max_tokens": 16000,
      "messages": [
        {
          "role": "user",
          "content": "Help me build a website"
        }
      ],
      "context_management": {
        "edits": [
          {
            "type": "compact_20260112",
            "pause_after_compaction": true
          }
        ]
      }
    }'
  ```

  ```bash CLI
  # pause_after_compaction menghentikan respons tepat setelah ringkasan
  # compaction agar Anda dapat menyesuaikan pesan sebelum melanjutkan. Melanjutkan
  # butuh logika lebih dari satu perintah CLI sekali jalan. Satu permintaan terjeda:
  ant beta:messages create --beta compact-2026-01-12 <<'YAML'
  model: claude-opus-5-5
  max_tokens: 16000
  messages:
    - role: user
      content: Help me build a website
  context_management:
    edits:
      - type: compact_20260112
        pause_after_compaction: true
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()
  messages = [{"role": "user", "content": "Help me build a website"}]
  response = client.beta.messages.create(
      betas=["compact-2026-01-12"],
      model="claude-opus-5-5",
      max_tokens=16000,
      messages=messages,
      context_management={
          "edits": [{"type": "compact_20260112", "pause_after_compaction": True}]
      },
  )

  # Periksa apakah compaction memicu jeda
  if response.stop_reason == "compaction":
      # Respons hanya berisi blok compaction
      messages.append({"role": "assistant", "content": response.content})

      # Lanjutkan permintaan
      response = client.beta.messages.create(
          betas=["compact-2026-01-12"],
          model="claude-opus-5-5",
          max_tokens=16000,
          messages=messages,
          context_management={"edits": [{"type": "compact_20260112"}]},
      )
  ```

  ```typescript TypeScript
  const client = new Anthropic();
  const messages: Anthropic.Beta.Messages.BetaMessageParam[] = [
    { role: "user", content: "Help me build a website" }
  ];

  let response = await client.beta.messages.create({
    betas: ["compact-2026-01-12"],
    model: "claude-opus-5-5",
    max_tokens: 16000,
    messages,
    context_management: {
      edits: [
        {
          type: "compact_20260112",
          pause_after_compaction: true
        }
      ]
    }
  });

  // Periksa apakah compaction memicu jeda
  if (response.stop_reason === "compaction") {
    // Respons hanya berisi blok compaction
    messages.push({
      role: "assistant",
      content: response.content
    });

    // Lanjutkan permintaan
    response = await client.beta.messages.create({
      betas: ["compact-2026-01-12"],
      model: "claude-opus-5-5",
      max_tokens: 16000,
      messages,
      context_management: {
        edits: [{ type: "compact_20260112" }]
      }
    });
  }
  ```

  ```csharp C#
  var client = new AnthropicClient();
  var messages = new List<BetaMessageParam>
  {
      new BetaUserMessageParam { Content = "Help me build a website" }
  };

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 16000,
      Betas = ["compact-2026-01-12"],
      Messages = messages,
      ContextManagement = new BetaContextManagementConfig
      {
          Edits = [new BetaCompact20260112Edit
          {
              PauseAfterCompaction = true
          }]
      }
  };

  var response = await client.Beta.Messages.Create(parameters);

  if (response.StopReason == BetaStopReason.Compaction)
  {
      messages.Add(new BetaAssistantMessageParam
      {
          Content = response.Content.Select(block => new BetaContentBlockParam(block.Json)).ToList()
      });

      parameters = new()
      {
          Model = Model.ClaudeOpus5_5,
          MaxTokens = 16000,
          Betas = ["compact-2026-01-12"],
          Messages = messages,
          ContextManagement = new BetaContextManagementConfig
          {
              Edits = [new BetaCompact20260112Edit()]
          }
      };

      response = await client.Beta.Messages.Create(parameters);
  }

  Console.WriteLine(response);
  ```

  ```go Go
  client := anthropic.NewClient()
  messages := []anthropic.BetaMessageParam{anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Help me build a website"))}

  compactEdit := anthropic.BetaContextManagementConfigParam{
  	Edits: []anthropic.BetaContextManagementConfigEditUnionParam{
  		{OfCompact20260112: &anthropic.BetaCompact20260112EditParam{
  			PauseAfterCompaction: anthropic.Bool(true),
  		}},
  	},
  }

  response, err := client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:             anthropic.ModelClaudeOpus5_5,
  	MaxTokens:         16000,
  	Messages:          messages,
  	ContextManagement: compactEdit,
  	Betas:             []anthropic.AnthropicBeta{"compact-2026-01-12"},
  })
  if err != nil {
  	log.Fatal(err)
  }

  if response.StopReason == "compaction" {
  	messages = append(messages, response.ToParam())

  	response, err = client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_5,
  		MaxTokens: 16000,
  		Messages:  messages,
  		ContextManagement: anthropic.BetaContextManagementConfigParam{
  			Edits: []anthropic.BetaContextManagementConfigEditUnionParam{
  				{OfCompact20260112: &anthropic.BetaCompact20260112EditParam{}},
  			},
  		},
  		Betas: []anthropic.AnthropicBeta{"compact-2026-01-12"},
  	})
  	if err != nil {
  		log.Fatal(err)
  	}
  }

  fmt.Println(response)
  ```

  ```java Java
  import com.anthropic.models.beta.messages.BetaContextManagementConfig;
  import com.anthropic.models.beta.messages.BetaCompact20260112Edit;
  import com.anthropic.models.beta.messages.BetaStopReason;
  // ...

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(16000L)
          .addBeta("compact-2026-01-12")
          .addUserMessage("Help me build a website")
          .contextManagement(BetaContextManagementConfig.builder()
              .addEdit(BetaCompact20260112Edit.builder()
                  .pauseAfterCompaction(true)
                  .build())
              .build())
          .build();

      BetaMessage response = client.beta().messages().create(params);

      // Periksa apakah compaction memicu jeda
      if (response.stopReason().isPresent()
              && response.stopReason().get().equals(BetaStopReason.COMPACTION)) {
          // Tambahkan blok compaction dan lanjutkan permintaan
          // dengan membuat permintaan baru menggunakan konteks yang telah dipadatkan
          MessageCreateParams continueParams = MessageCreateParams.builder()
              .model(Model.CLAUDE_OPUS_5_5)
              .maxTokens(16000L)
              .addBeta("compact-2026-01-12")
              .addUserMessage("Help me build a website")
              .addMessage(response)
              .contextManagement(BetaContextManagementConfig.builder()
                  .addEdit(BetaCompact20260112Edit.builder().build())
                  .build())
              .build();

          response = client.beta().messages().create(continueParams);
      }

      System.out.println(response);
  }
  ```

  ```php PHP
  $client = new Client();
  $messages = [['role' => 'user', 'content' => 'Help me build a website']];

  $response = $client->beta->messages->create(
      maxTokens: 16000,
      messages: $messages,
      model: Model::CLAUDE_OPUS_5_5,
      betas: ['compact-2026-01-12'],
      contextManagement: [
          'edits' => [
              [
                  'type' => 'compact_20260112',
                  'pause_after_compaction' => true
              ]
          ]
      ]
  );

  if ($response->stopReason === 'compaction') {
      $messages[] = [
          'role' => 'assistant',
          'content' => $response->content
      ];

      $response = $client->beta->messages->create(
          maxTokens: 16000,
          messages: $messages,
          model: Model::CLAUDE_OPUS_5_5,
          betas: ['compact-2026-01-12'],
          contextManagement: [
              'edits' => [
                  ['type' => 'compact_20260112']
              ]
          ]
      );
  }

  echo $response;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new
  messages = [{ role: "user", content: "Help me build a website" }]

  response = client.beta.messages.create(
    betas: ["compact-2026-01-12"],
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 16000,
    messages: messages,
    context_management: {
      edits: [
        {
          type: "compact_20260112",
          pause_after_compaction: true
        }
      ]
    }
  )

  if response.stop_reason == :compaction
    messages << { role: "assistant", content: response.content }

    response = client.beta.messages.create(
      betas: ["compact-2026-01-12"],
      model: Anthropic::Model::CLAUDE_OPUS_5_5,
      max_tokens: 16000,
      messages: messages,
      context_management: {
        edits: [{ type: "compact_20260112" }]
      }
    )
  end

  puts response
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let edit = BetaCompact20260112Edit::new().pause_after_compaction(true);
  let question = BetaMessageParam::user("Help me build a website");
  let params = MessageCreateParams::new(Model::ClaudeOpus5_5, [question], 16_000)
      .add_beta(AnthropicBeta::Compact2026_01_12)
      .context_management(BetaContextManagementConfig::new().add_edit(edit));
  let mut response = client.beta().messages().create(&params).await?;

  // Periksa apakah compaction memicu jeda
  if response.stop_reason == Some(BetaStopReason::Compaction) {
      // Respons hanya berisi blok compaction
      let params = params.add_message(response);

      // Lanjutkan permintaan
      let edit = BetaCompact20260112Edit::new();
      let params = params.context_management(BetaContextManagementConfig::new().add_edit(edit));
      response = client.beta().messages().create(params).await?;
  }
  ```
</CodeGroup>

API berhenti sejenak bahkan jika tidak menulis ringkasan. `content` (csharp, go: `Content`) dari blok `compaction` kemudian bernilai `null` (python: `None`; ruby: `nil`; java: `Optional.empty()`; go: `""`), jadi pertahankan pesan asli saat Anda melanjutkan.

Hal yang sama berlaku jika perlindungan memblokir ringkasan. Dalam hal itu, [alasan berhentinya adalah `refusal`](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#refusal), dan `stop_details` (java, php: `stopDetails`; csharp, go: `StopDetails`) memberikan kategori kebijakan, jika ada. Contoh ini hanya memeriksa alasan berhenti `compaction`, sehingga tidak menangkap penolakan. Untuk menangkap setiap jeda, cari blok `compaction`, seperti yang dilakukan contoh di [Mempertahankan giliran terbaru](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#keeping-recent-turns).

#### Menerapkan anggaran token total

Ketika model mengerjakan tugas panjang dengan banyak iterasi penggunaan alat, total konsumsi token dapat bertambah secara signifikan. Anda dapat menggabungkan `pause_after_compaction` dengan penghitung compaction untuk memperkirakan penggunaan kumulatif dan menyelesaikan tugas dengan baik setelah anggaran tercapai.

Permintaan ini menggabungkan `trigger` dari [Konfigurasi pemicu](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#trigger-configuration) dengan `pause_after_compaction` dari [Berhenti sejenak setelah compaction](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#pausing-after-compaction).

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Alur kerja ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan Anthropic SDK untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Alur kerja ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan Anthropic SDK untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  client = anthropic.Anthropic()
  messages = [{"role": "user", "content": "Help me build a website"}]
  TRIGGER_THRESHOLD = 100_000
  TOTAL_TOKEN_BUDGET = 3_000_000
  n_compactions = 0

  response = client.beta.messages.create(
      betas=["compact-2026-01-12"],
      model="claude-opus-5-5",
      max_tokens=16000,
      messages=messages,
      context_management={
          "edits": [
              {
                  "type": "compact_20260112",
                  "trigger": {"type": "input_tokens", "value": TRIGGER_THRESHOLD},
                  "pause_after_compaction": True,
              }
          ]
      },
  )

  if response.stop_reason == "compaction":
      n_compactions += 1
      messages.append({"role": "assistant", "content": response.content})

      # Perkirakan total token yang terpakai; minta penyelesaian jika melebihi anggaran
      if n_compactions * TRIGGER_THRESHOLD >= TOTAL_TOKEN_BUDGET:
          messages.append(
              {
                  "role": "user",
                  "content": "Please wrap up your current work and summarize the final state.",
              }
          )
  ```

  ```typescript TypeScript
  const client = new Anthropic();
  const messages: Anthropic.Beta.Messages.BetaMessageParam[] = [
    { role: "user", content: "Help me build a website" }
  ];
  const TRIGGER_THRESHOLD = 100_000;
  const TOTAL_TOKEN_BUDGET = 3_000_000;
  let compactionCount = 0;

  const response = await client.beta.messages.create({
    betas: ["compact-2026-01-12"],
    model: "claude-opus-5-5",
    max_tokens: 16000,
    messages,
    context_management: {
      edits: [
        {
          type: "compact_20260112",
          trigger: { type: "input_tokens", value: TRIGGER_THRESHOLD },
          pause_after_compaction: true
        }
      ]
    }
  });

  if (response.stop_reason === "compaction") {
    compactionCount += 1;
    messages.push({ role: "assistant", content: response.content });

    // Perkirakan total token yang terpakai; minta penyelesaian jika melebihi anggaran
    if (compactionCount * TRIGGER_THRESHOLD >= TOTAL_TOKEN_BUDGET) {
      messages.push({
        role: "user",
        content: "Please wrap up your current work and summarize the final state."
      });
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();
  List<BetaMessageParam> messages = [new BetaUserMessageParam { Content = "Help me build a website" }];

  const int TriggerThreshold = 100_000;
  const int TotalTokenBudget = 3_000_000;
  int compactionCount = 0;

  var response = await client.Beta.Messages.Create(new()
  {
      Betas = ["compact-2026-01-12"],
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 16000,
      Messages = messages,
      ContextManagement = new BetaContextManagementConfig
      {
          Edits = [new BetaCompact20260112Edit
          {
              Trigger = new BetaInputTokensTrigger(TriggerThreshold),
              PauseAfterCompaction = true
          }]
      }
  });

  if (response.StopReason == BetaStopReason.Compaction)
  {
      compactionCount += 1;
      messages.Add(new BetaAssistantMessageParam
      {
          Content = response.Content.Select(block => new BetaContentBlockParam(block.Json)).ToList()
      });

      // Perkirakan total token yang dipakai; minta penyelesaian jika melebihi anggaran
      if (compactionCount * TriggerThreshold >= TotalTokenBudget)
      {
          messages.Add(new BetaUserMessageParam
          {
              Content = "Please wrap up your current work and summarize the final state."
          });
      }
  }

  Console.WriteLine(response);
  ```

  ```go Go
  client := anthropic.NewClient()
  messages := []anthropic.BetaMessageParam{anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Help me build a website"))}

  const triggerThreshold = 100_000
  const totalTokenBudget = 3_000_000
  compactionCount := 0

  response, err := client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_5,
  	MaxTokens: 16000,
  	Messages:  messages,
  	ContextManagement: anthropic.BetaContextManagementConfigParam{
  		Edits: []anthropic.BetaContextManagementConfigEditUnionParam{
  			{OfCompact20260112: &anthropic.BetaCompact20260112EditParam{
  				Trigger:              anthropic.BetaInputTokensTriggerParam{Value: triggerThreshold},
  				PauseAfterCompaction: anthropic.Bool(true),
  			}},
  		},
  	},
  	Betas: []anthropic.AnthropicBeta{"compact-2026-01-12"},
  })
  if err != nil {
  	log.Fatal(err)
  }

  if response.StopReason == "compaction" {
  	compactionCount++
  	messages = append(messages, response.ToParam())

  	// Perkirakan total token yang dipakai; minta penyelesaian jika melebihi anggaran
  	if compactionCount*triggerThreshold >= totalTokenBudget {
  		messages = append(messages, anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Please wrap up your current work and summarize the final state.")))
  	}
  }

  fmt.Println(response)
  ```

  ```java Java
  import com.anthropic.models.beta.messages.BetaContextManagementConfig;
  import com.anthropic.models.beta.messages.BetaCompact20260112Edit;
  import com.anthropic.models.beta.messages.BetaInputTokensTrigger;
  import com.anthropic.models.beta.messages.BetaStopReason;
  // ...

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      long triggerThreshold = 100_000;
      long totalTokenBudget = 3_000_000;
      int compactionCount = 0;

      List<BetaMessageParam> messages = new ArrayList<>();
      messages.add(BetaMessageParam.ofUser("Help me build a website"));

      MessageCreateParams params = MessageCreateParams.builder()
          .addBeta("compact-2026-01-12")
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(16000L)
          .messages(messages)
          .contextManagement(BetaContextManagementConfig.builder()
              .addEdit(BetaCompact20260112Edit.builder()
                  .trigger(BetaInputTokensTrigger.builder()
                      .value(triggerThreshold)
                      .build())
                  .pauseAfterCompaction(true)
                  .build())
              .build())
          .build();

      BetaMessage response = client.beta().messages().create(params);

      if (response.stopReason().isPresent()
              && response.stopReason().get().equals(BetaStopReason.COMPACTION)) {
          compactionCount += 1;
          messages.add(response.toParam());

          // Perkirakan total token yang terpakai; minta penyelesaian jika melebihi anggaran
          if (compactionCount * triggerThreshold >= totalTokenBudget) {
              messages.add(BetaMessageParam.ofUser(
                  "Please wrap up your current work and summarize the final state."));
          }
      }

      System.out.println(response);
  }
  ```

  ```php PHP
  $client = new Client();

  $triggerThreshold = 100_000;
  $totalTokenBudget = 3_000_000;
  $compactionCount = 0;

  $messages = [['role' => 'user', 'content' => 'Help me build a website']];

  $response = $client->beta->messages->create(
      maxTokens: 16000,
      messages: $messages,
      model: Model::CLAUDE_OPUS_5_5,
      betas: ['compact-2026-01-12'],
      contextManagement: [
          'edits' => [
              [
                  'type' => 'compact_20260112',
                  'trigger' => ['type' => 'input_tokens', 'value' => $triggerThreshold],
                  'pause_after_compaction' => true
              ]
          ]
      ]
  );

  if ($response->stopReason === 'compaction') {
      $compactionCount += 1;
      $messages[] = ['role' => 'assistant', 'content' => $response->content];

      // Perkirakan total token yang terpakai; minta penyelesaian jika melebihi anggaran
      if ($compactionCount * $triggerThreshold >= $totalTokenBudget) {
          $messages[] = [
              'role' => 'user',
              'content' => 'Please wrap up your current work and summarize the final state.'
          ];
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new
  messages = [{ role: "user", content: "Help me build a website" }]
  TRIGGER_THRESHOLD = 100_000
  TOTAL_TOKEN_BUDGET = 3_000_000
  compaction_count = 0

  response = client.beta.messages.create(
    betas: ["compact-2026-01-12"],
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 16000,
    messages: messages,
    context_management: {
      edits: [
        {
          type: "compact_20260112",
          trigger: { type: "input_tokens", value: TRIGGER_THRESHOLD },
          pause_after_compaction: true
        }
      ]
    }
  )

  if response.stop_reason == :compaction
    compaction_count += 1
    messages << { role: "assistant", content: response.content }

    # Perkirakan total token yang terpakai; minta penyelesaian jika melebihi anggaran
    if compaction_count * TRIGGER_THRESHOLD >= TOTAL_TOKEN_BUDGET
      messages << {
        role: "user",
        content: "Please wrap up your current work and summarize the final state."
      }
    end
  end
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  const TRIGGER_THRESHOLD: i64 = 100_000;
  const TOTAL_TOKEN_BUDGET: i64 = 3_000_000;
  let mut compactions = 0;

  let edit = BetaCompact20260112Edit::new()
      .trigger(BetaInputTokensTrigger::new(TRIGGER_THRESHOLD))
      .pause_after_compaction(true);
  let question = BetaMessageParam::user("Help me build a website");
  let mut params = MessageCreateParams::new(Model::ClaudeOpus5_5, [question], 16_000)
      .add_beta(AnthropicBeta::Compact2026_01_12)
      .context_management(BetaContextManagementConfig::new().add_edit(edit));
  let response = client.beta().messages().create(&params).await?;

  if response.stop_reason == Some(BetaStopReason::Compaction) {
      compactions += 1;
      params = params.add_message(response);

      // Perkirakan total token yang terpakai; minta penyelesaian jika melebihi anggaran
      if compactions * TRIGGER_THRESHOLD >= TOTAL_TOKEN_BUDGET {
          params = params.add_message(BetaMessageParam::user(
              "Please wrap up your current work and summarize the final state.",
          ));
      }
  }
  ```
</CodeGroup>

## Bekerja dengan blok compaction

Ketika compaction dipicu, API mengembalikan blok `compaction` di awal respons asisten.

Percakapan yang berjalan lama dapat menghasilkan beberapa compaction. Blok compaction terakhir mencerminkan status akhir prompt, menggantikan konten sebelumnya dengan ringkasan yang dihasilkan.

```json Output
{
  "content": [
    {
      "type": "compaction",
      "content": "Summary of the conversation: The user requested help building a web scraper..."
    },
    {
      "type": "text",
      "text": "Based on our conversation so far..."
    }
  ]
}
```

### Mengirimkan kembali blok compaction

Anda harus mengirimkan kembali blok `compaction` ke API pada permintaan berikutnya untuk melanjutkan percakapan dengan prompt yang telah dipersingkat. Pendekatan paling sederhana adalah menambahkan seluruh konten respons ke pesan Anda:

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Alur kerja ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Alur kerja ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem>
    ```python Python
    client = anthropic.Anthropic()
    messages = [{"role": "user", "content": "Help me build a website"}]
    response = client.beta.messages.create(
        betas=["compact-2026-01-12"],
        model="claude-opus-5-5",
        max_tokens=16000,
        messages=messages,
        context_management={"edits": [{"type": "compact_20260112"}]},
    )
    # Setelah menerima respons yang berisi blok compaction
    messages.append({"role": "assistant", "content": response.content})

    # Lanjutkan percakapan
    messages.append({"role": "user", "content": "Now add error handling"})

    response = client.beta.messages.create(
        betas=["compact-2026-01-12"],
        model="claude-opus-5-5",
        max_tokens=16000,
        messages=messages,
        context_management={"edits": [{"type": "compact_20260112"}]},
    )
    ```

    Di Python, gunakan `client.beta.messages`, seperti yang dilakukan contoh-contoh di halaman ini. Jika Anda memanggil `client.messages` dan melakukan serialisasi blok sendiri, `model_dump()` biasa akan menambahkan `text: null` dan `citations: null` ke blok `compaction`. API kemudian menolak permintaan tersebut dengan error 400 (`Extra inputs are not permitted`). Sebagai gantinya, gunakan `to_dict()` atau `model_dump(exclude_none=True)`.
  </CodeGroupItem>

  ```typescript TypeScript
  const client = new Anthropic();
  const messages: Anthropic.Beta.Messages.BetaMessageParam[] = [
    { role: "user", content: "Help me build a website" }
  ];

  const response = await client.beta.messages.create({
    betas: ["compact-2026-01-12"],
    model: "claude-opus-5-5",
    max_tokens: 16000,
    messages,
    context_management: {
      edits: [{ type: "compact_20260112" }]
    }
  });

  // Setelah menerima respons dengan blok compaction
  messages.push({
    role: "assistant",
    content: response.content
  });

  // Lanjutkan percakapan
  messages.push({ role: "user", content: "Now add error handling" });

  const nextResponse = await client.beta.messages.create({
    betas: ["compact-2026-01-12"],
    model: "claude-opus-5-5",
    max_tokens: 16000,
    messages,
    context_management: {
      edits: [{ type: "compact_20260112" }]
    }
  });
  ```

  ```csharp C#
  AnthropicClient client = new();

  var messages = new List<BetaMessageParam>
  {
      new BetaUserMessageParam { Content = "Help me build a web scraper" }
  };

  var response = await client.Beta.Messages.Create(new()
  {
      Betas = ["compact-2026-01-12"],
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 16000,
      Messages = messages,
      ContextManagement = new BetaContextManagementConfig
      {
          Edits = [new BetaCompact20260112Edit()]
      }
  });

  messages.Add(new BetaAssistantMessageParam
  {
      Content = response.Content.Select(block => new BetaContentBlockParam(block.Json)).ToList()
  });

  messages.Add(new BetaUserMessageParam { Content = "Now add error handling" });

  var nextResponse = await client.Beta.Messages.Create(new()
  {
      Betas = ["compact-2026-01-12"],
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 16000,
      Messages = messages,
      ContextManagement = new BetaContextManagementConfig
      {
          Edits = [new BetaCompact20260112Edit()]
      }
  });

  Console.WriteLine(nextResponse);
  ```

  ```go Go
  client := anthropic.NewClient()

  messages := []anthropic.BetaMessageParam{
  	anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Help me build a web scraper")),
  }

  compactEdit := anthropic.BetaContextManagementConfigParam{
  	Edits: []anthropic.BetaContextManagementConfigEditUnionParam{
  		{OfCompact20260112: &anthropic.BetaCompact20260112EditParam{}},
  	},
  }

  response, err := client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:             anthropic.ModelClaudeOpus5_5,
  	MaxTokens:         16000,
  	Messages:          messages,
  	ContextManagement: compactEdit,
  	Betas:             []anthropic.AnthropicBeta{"compact-2026-01-12"},
  })
  if err != nil {
  	log.Fatal(err)
  }

  messages = append(messages, response.ToParam())

  messages = append(messages, anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Now add error handling")))

  nextResponse, err := client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:             anthropic.ModelClaudeOpus5_5,
  	MaxTokens:         16000,
  	Messages:          messages,
  	ContextManagement: compactEdit,
  	Betas:             []anthropic.AnthropicBeta{"compact-2026-01-12"},
  })
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(nextResponse)
  ```

  ```java Java
  import com.anthropic.models.beta.messages.BetaContextManagementConfig;
  import com.anthropic.models.beta.messages.BetaCompact20260112Edit;
  // ...

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      // Permintaan pertama
      BetaMessage response = client.beta().messages().create(
          MessageCreateParams.builder()
              .addBeta("compact-2026-01-12")
              .model(Model.CLAUDE_OPUS_5_5)
              .maxTokens(16000L)
              .addUserMessage("Help me build a web scraper")
              .contextManagement(BetaContextManagementConfig.builder()
                  .addEdit(BetaCompact20260112Edit.builder().build())
                  .build())
              .build());

      // Setelah menerima respons dengan blok compaction, tambahkan seluruh
      // konten (termasuk blok compaction) dan lanjutkan percakapan
      BetaMessage nextResponse = client.beta().messages().create(
          MessageCreateParams.builder()
              .addBeta("compact-2026-01-12")
              .model(Model.CLAUDE_OPUS_5_5)
              .maxTokens(16000L)
              .addUserMessage("Help me build a web scraper")
              .addMessage(response)
              .addUserMessage("Now add error handling")
              .contextManagement(BetaContextManagementConfig.builder()
                  .addEdit(BetaCompact20260112Edit.builder().build())
                  .build())
              .build());

      System.out.println(nextResponse);
  }
  ```

  ```php PHP
  $client = new Client();

  $messages = [
      ['role' => 'user', 'content' => 'Help me build a web scraper']
  ];

  $response = $client->beta->messages->create(
      maxTokens: 16000,
      messages: $messages,
      model: Model::CLAUDE_OPUS_5_5,
      betas: ['compact-2026-01-12'],
      contextManagement: [
          'edits' => [['type' => 'compact_20260112']]
      ]
  );

  $messages[] = ['role' => 'assistant', 'content' => $response->content];

  $messages[] = ['role' => 'user', 'content' => 'Now add error handling'];

  $nextResponse = $client->beta->messages->create(
      maxTokens: 16000,
      messages: $messages,
      model: Model::CLAUDE_OPUS_5_5,
      betas: ['compact-2026-01-12'],
      contextManagement: [
          'edits' => [['type' => 'compact_20260112']]
      ]
  );

  echo json_encode($nextResponse, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  messages = [
    { role: "user", content: "Help me build a web scraper" }
  ]

  response = client.beta.messages.create(
    betas: ["compact-2026-01-12"],
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 16000,
    messages: messages,
    context_management: {
      edits: [{ type: "compact_20260112" }]
    }
  )

  messages << { role: "assistant", content: response.content }

  messages << { role: "user", content: "Now add error handling" }

  next_response = client.beta.messages.create(
    betas: ["compact-2026-01-12"],
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 16000,
    messages: messages,
    context_management: {
      edits: [{ type: "compact_20260112" }]
    }
  )

  puts next_response.content
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let edit = BetaCompact20260112Edit::new();
  let question = BetaMessageParam::user("Help me build a website");
  let params = MessageCreateParams::new(Model::ClaudeOpus5_5, [question], 16_000)
      .add_beta(AnthropicBeta::Compact2026_01_12)
      .context_management(BetaContextManagementConfig::new().add_edit(edit));
  let response = client.beta().messages().create(&params).await?;

  // Setelah menerima respons yang berisi blok compaction
  let params = params.add_message(response);

  // Lanjutkan percakapan
  let params = params.add_message(BetaMessageParam::user("Now add error handling"));
  let response = client.beta().messages().create(params).await?;
  ```
</CodeGroup>

Ketika API menerima blok `compaction`, semua blok konten sebelumnya diabaikan. Anda dapat memilih untuk:

* Mempertahankan pesan asli dalam daftar Anda dan membiarkan API menangani penghapusan konten yang telah dipadatkan
* Membuang pesan yang telah dipadatkan secara manual dan hanya menyertakan blok compaction dan seterusnya

Dengan “async tools” (alat asinkron), hanya opsi pertama yang selalu aman karena panggilan alat mungkin masih berjalan pada blok `compaction`. Sebelum Anda membuang pesan, lihat [Ketika panggilan alat asinkron masih berjalan](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#when-an-async-tool-call-is-still-running).

Jika tidak ada ringkasan yang dihasilkan, `content` dari blok tersebut bernilai `null` dan API mengabaikan blok tersebut. Tidak ada yang dipadatkan, jadi pertahankan pesan asli.

Blok thinking dari sebelum blok `compaction` tidak dibawa ke depan, sehingga ringkasan adalah satu-satunya yang dimiliki model dari pekerjaan sebelumnya tersebut. Jika Anda menulis `instructions` sendiri, beri tahu model apa yang harus dipertahankan dalam ringkasan; lihat [Beri tahu model apa yang harus dipertahankan dalam ringkasan compaction](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5-1#tell-the-model-what-to-preserve-in-compaction-summaries).

### Streaming

Blok compaction di-stream secara berbeda dari blok teks. Anda menerima event `content_block_start`, diikuti oleh satu `content_block_delta` dengan konten ringkasan lengkap (tanpa streaming bertahap), lalu event `content_block_stop`.

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: compact-2026-01-12" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-5",
      "max_tokens": 16000,
      "stream": true,
      "messages": [
        {
          "role": "user",
          "content": "Help me build a website"
        }
      ],
      "context_management": {
        "edits": [
          {
            "type": "compact_20260112"
          }
        ]
      }
    }'
  ```

  ```bash CLI
  ant beta:messages create \
    --stream \
    --beta compact-2026-01-12 \
    --format jsonl <<'YAML'
  model: claude-opus-5-5
  max_tokens: 16000
  messages:
    - role: user
      content: Help me build a website
  context_management:
    edits:
      - type: compact_20260112
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()
  messages = [{"role": "user", "content": "Help me build a website"}]

  with client.beta.messages.stream(
      betas=["compact-2026-01-12"],
      model="claude-opus-5-5",
      max_tokens=16000,
      messages=messages,
      context_management={"edits": [{"type": "compact_20260112"}]},
  ) as stream:
      for event in stream:
          match event.type:
              case "content_block_start":
                  block = event.content_block
                  match block.type:
                      case "compaction":
                          print("Compaction started...")
                      case "text":
                          print("Text response started...")

              case "content_block_delta":
                  delta = event.delta
                  match delta.type:
                      case "compaction_delta":
                          print(f"Compaction complete: {len(delta.content or '')} chars")
                      case "text_delta":
                          print(delta.text, end="", flush=True)

      # Dapatkan pesan akhir yang telah terakumulasi
      message = stream.get_final_message()
      messages.append({"role": "assistant", "content": message.content})
  ```

  ```typescript TypeScript
  const client = new Anthropic();
  const messages: Anthropic.Beta.Messages.BetaMessageParam[] = [
    { role: "user", content: "Help me build a website" }
  ];

  const stream = await client.beta.messages.stream({
    betas: ["compact-2026-01-12"],
    model: "claude-opus-5-5",
    max_tokens: 16000,
    messages,
    context_management: {
      edits: [{ type: "compact_20260112" }]
    }
  });

  for await (const event of stream) {
    switch (event.type) {
      case "content_block_start":
        switch (event.content_block.type) {
          case "compaction":
            console.log("Compaction started...");
            break;
          case "text":
            console.log("Text response started...");
            break;
        }
        break;
      case "content_block_delta":
        switch (event.delta.type) {
          case "compaction_delta":
            console.log(`Compaction complete: ${event.delta.content?.length ?? 0} chars`);
            break;
          case "text_delta":
            process.stdout.write(event.delta.text);
            break;
        }
        break;
    }
  }

  // Ambil pesan akhir yang telah terakumulasi
  const message = await stream.finalMessage();
  messages.push({
    role: "assistant",
    content: message.content
  });
  ```

  ```csharp C#
  var client = new AnthropicClient();
  List<BetaMessageParam> messages = [new BetaUserMessageParam { Content = "Help me build a website" }];

  var parameters = new MessageCreateParams
  {
      Betas = ["compact-2026-01-12"],
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 16000,
      Messages = messages,
      ContextManagement = new BetaContextManagementConfig
      {
          Edits = [new BetaCompact20260112Edit()]
      }
  };

  await foreach (var streamEvent in client.Beta.Messages.CreateStreaming(parameters))
  {
      if (streamEvent.TryPickContentBlockStart(out var startEvent))
      {
          if (startEvent.ContentBlock.TryPickBetaCompaction(out _))
          {
              Console.WriteLine("Compaction started...");
          }
          else if (startEvent.ContentBlock.TryPickBetaText(out _))
          {
              Console.WriteLine("Text response started...");
          }
      }
      else if (streamEvent.TryPickContentBlockDelta(out var deltaEvent))
      {
          if (deltaEvent.Delta.TryPickCompaction(out var compactionDelta))
          {
              Console.WriteLine($"Compaction complete: {compactionDelta.Content?.Length ?? 0} chars");
          }
          else if (deltaEvent.Delta.TryPickText(out var textDelta))
          {
              Console.Write(textDelta.Text);
          }
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()
  messages := []anthropic.BetaMessageParam{anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Help me build a website"))}

  stream := client.Beta.Messages.NewStreaming(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_5,
  	MaxTokens: 16000,
  	Messages:  messages,
  	ContextManagement: anthropic.BetaContextManagementConfigParam{
  		Edits: []anthropic.BetaContextManagementConfigEditUnionParam{
  			{OfCompact20260112: &anthropic.BetaCompact20260112EditParam{}},
  		},
  	},
  	Betas: []anthropic.AnthropicBeta{"compact-2026-01-12"},
  })

  for stream.Next() {
  	event := stream.Current()
  	switch eventVariant := event.AsAny().(type) {
  	case anthropic.BetaRawContentBlockStartEvent:
  		switch eventVariant.ContentBlock.AsAny().(type) {
  		case anthropic.BetaCompactionBlock:
  			fmt.Println("Compaction started...")
  		case anthropic.BetaTextBlock:
  			fmt.Println("Text response started...")
  		}
  	case anthropic.BetaRawContentBlockDeltaEvent:
  		switch deltaVariant := eventVariant.Delta.AsAny().(type) {
  		case anthropic.BetaCompactionContentBlockDelta:
  			fmt.Printf("Compaction complete: %d chars\n", len(deltaVariant.Content))
  		case anthropic.BetaTextDelta:
  			fmt.Print(deltaVariant.Text)
  		}
  	}
  }
  if err := stream.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.messages.BetaContextManagementConfig;
  import com.anthropic.models.beta.messages.BetaCompact20260112Edit;
  // ...

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(16000L)
          .addBeta("compact-2026-01-12")
          .addUserMessage("Help me build a website")
          .contextManagement(BetaContextManagementConfig.builder()
              .addEdit(BetaCompact20260112Edit.builder().build())
              .build())
          .build();

      try (var streamResponse = client.beta().messages().createStreaming(params)) {
          streamResponse.stream().forEach(event -> {
              switch (event.type().value()) {
                  case CONTENT_BLOCK_START -> {
                      var block = event.asContentBlockStart().contentBlock();
                      switch (block.type().value()) {
                          case COMPACTION -> System.out.println("Compaction started...");
                          case TEXT -> System.out.println("Text response started...");
                          default -> {}
                      }
                  }
                  case CONTENT_BLOCK_DELTA -> {
                      var delta = event.asContentBlockDelta().delta();
                      switch (delta.type().value()) {
                          case COMPACTION_DELTA -> System.out.println("Compaction complete: " + delta.asCompaction().content().map(String::length).orElse(0) + " chars");
                          case TEXT_DELTA -> System.out.print(delta.asText().text());
                          default -> {}
                      }
                  }
                  default -> {}
              }
          });
      }
  }
  ```

  ```php PHP
  use Anthropic\Beta\Messages\BetaCompactionBlock;
  use Anthropic\Beta\Messages\BetaCompactionContentBlockDelta;
  use Anthropic\Beta\Messages\BetaRawContentBlockDeltaEvent;
  use Anthropic\Beta\Messages\BetaRawContentBlockStartEvent;
  use Anthropic\Beta\Messages\BetaTextBlock;
  use Anthropic\Beta\Messages\BetaTextDelta;
  use Anthropic\Messages\Model;

  $client = new Client();
  $messages = [['role' => 'user', 'content' => 'Help me build a website']];

  $stream = $client->beta->messages->createStream(
      maxTokens: 16000,
      messages: $messages,
      model: Model::CLAUDE_OPUS_5_5,
      betas: ['compact-2026-01-12'],
      contextManagement: [
          'edits' => [
              ['type' => 'compact_20260112']
          ]
      ]
  );

  foreach ($stream as $event) {
      switch (true) {
          case $event instanceof BetaRawContentBlockStartEvent:
              switch (true) {
                  case $event->contentBlock instanceof BetaCompactionBlock:
                      echo "Compaction started...\n";
                      break;
                  case $event->contentBlock instanceof BetaTextBlock:
                      echo "Text response started...\n";
                      break;
              }
              break;
          case $event instanceof BetaRawContentBlockDeltaEvent:
              switch (true) {
                  case $event->delta instanceof BetaCompactionContentBlockDelta:
                      echo 'Compaction complete: ' . strlen($event->delta->content ?? '') . " chars\n";
                      break;
                  case $event->delta instanceof BetaTextDelta:
                      echo $event->delta->text;
                      break;
              }
              break;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new
  messages = [{ role: "user", content: "Help me build a website" }]

  stream = client.beta.messages.stream(
    betas: ["compact-2026-01-12"],
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 16000,
    messages: messages,
    context_management: {
      edits: [{ type: "compact_20260112" }]
    }
  )

  stream.each do |event|
    case event
    when Anthropic::Models::BetaRawContentBlockStartEvent
      case event.content_block
      when Anthropic::Models::BetaCompactionBlock
        puts "Compaction started..."
      when Anthropic::Models::BetaTextBlock
        puts "Text response started..."
      end
    when Anthropic::Models::BetaRawContentBlockDeltaEvent
      delta = event.delta
      case delta
      when Anthropic::Models::BetaCompactionContentBlockDelta
        puts "Compaction complete: #{(delta.content || "").length} chars"
      when Anthropic::Models::BetaTextDelta
        print delta.text
      end
    end
  end
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let edit = BetaCompact20260112Edit::new();
  let question = BetaMessageParam::user("Help me build a website");
  let params = MessageCreateParams::new(Model::ClaudeOpus5_5, [question], 16_000)
      .add_beta(AnthropicBeta::Compact2026_01_12)
      .context_management(BetaContextManagementConfig::new().add_edit(edit));

  let call = client.beta().messages().create_stream(&params);
  let mut stream = call.accumulate().await?;
  while let Some(event) = stream.try_next().await? {
      match event {
          BetaMessageStreamEvent::ContentBlockStart(event) => match event.content_block {
              BetaContentBlockStartEventContentBlock::Compaction(_) => {
                  println!("Compaction started...")
              }
              BetaContentBlockStartEventContentBlock::Text(_) => {
                  println!("Text response started...")
              }
              _ => {}
          },
          BetaMessageStreamEvent::ContentBlockDelta(event) => match event.delta {
              BetaContentBlockDelta::Compaction(delta) => {
                  let summary = delta.content.unwrap_or_default();
                  println!("Compaction complete: {} chars", summary.chars().count());
              }
              BetaContentBlockDelta::Text(delta) => {
                  print!("{}", delta.text);
                  stdout().flush()?;
              }
              _ => {}
          },
          _ => {}
      }
  }

  // Ambil pesan akhir yang telah diakumulasi
  let message = stream.final_message().await?;
  let params = params.add_message(message);
  ```
</CodeGroup>

### Caching prompt

Compaction bekerja dengan baik bersama [“prompt caching” (caching prompt)](https://platform.claude.com/docs/id/build-with-claude/prompt-caching). Anda dapat menambahkan breakpoint `cache_control` pada blok compaction untuk melakukan cache terhadap konten yang telah diringkas.

```json
{
  "role": "assistant",
  "content": [
    {
      "type": "compaction",
      "content": "[summary text]",
      "cache_control": { "type": "ephemeral" }
    },
    {
      "type": "text",
      "text": "Based on our conversation..."
    }
  ]
}
```

#### Memaksimalkan cache hit dengan prompt sistem

Ketika compaction terjadi, ringkasan menjadi konten baru yang perlu ditulis ke cache. Tanpa breakpoint cache tambahan, hal ini juga akan membatalkan “system prompt” (prompt sistem) yang telah di-cache, sehingga prompt tersebut harus di-cache ulang bersama ringkasan compaction.

Untuk memaksimalkan tingkat cache hit, tambahkan breakpoint `cache_control` di akhir prompt sistem Anda. Ini menjaga prompt sistem tetap di-cache secara terpisah dari percakapan, sehingga ketika compaction terjadi:

* Cache prompt sistem tetap valid dan dibaca dari cache
* Hanya ringkasan compaction yang perlu ditulis sebagai entri cache baru

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: compact-2026-01-12" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-5",
      "max_tokens": 16000,
      "system": [
        {
          "type": "text",
          "text": "You are a helpful coding assistant...",
          "cache_control": {
            "type": "ephemeral"
          }
        }
      ],
      "messages": [
        {
          "role": "user",
          "content": "Help me build a website"
        }
      ],
      "context_management": {
        "edits": [
          {
            "type": "compact_20260112"
          }
        ]
      }
    }'
  ```

  ```bash CLI
  ant beta:messages create --beta compact-2026-01-12 <<'YAML'
  model: claude-opus-5-5
  max_tokens: 16000
  system:
    - type: text
      text: You are a helpful coding assistant...
      cache_control:
        type: ephemeral
  messages:
    - role: user
      content: Help me build a website
  context_management:
    edits:
      - type: compact_20260112
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()
  messages = [{"role": "user", "content": "Help me build a website"}]
  response = client.beta.messages.create(
      betas=["compact-2026-01-12"],
      model="claude-opus-5-5",
      max_tokens=16000,
      system=[
          {
              "type": "text",
              "text": "You are a helpful coding assistant...",
              "cache_control": {
                  "type": "ephemeral"
              },  # Cache the system prompt separately
          }
      ],
      messages=messages,
      context_management={"edits": [{"type": "compact_20260112"}]},
  )
  ```

  ```typescript TypeScript
  const client = new Anthropic();
  const messages: Anthropic.Beta.Messages.BetaMessageParam[] = [
    { role: "user", content: "Help me build a website" }
  ];

  const response = await client.beta.messages.create({
    betas: ["compact-2026-01-12"],
    model: "claude-opus-5-5",
    max_tokens: 16000,
    system: [
      {
        type: "text",
        text: "You are a helpful coding assistant...",
        cache_control: { type: "ephemeral" } // Cache the system prompt separately
      }
    ],
    messages,
    context_management: {
      edits: [{ type: "compact_20260112" }]
    }
  });
  ```

  ```csharp C#
  var client = new AnthropicClient();

  var parameters = new MessageCreateParams
  {
      Betas = ["compact-2026-01-12"],
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 16000,
      System = new List<BetaTextBlockParam>
      {
          new()
          {
              Text = "You are a helpful coding assistant...",
              CacheControl = new BetaCacheControlEphemeral()
          }
      },
      Messages = [new BetaUserMessageParam { Content = "Help me build a website" }],
      ContextManagement = new BetaContextManagementConfig
      {
          Edits = [new BetaCompact20260112Edit()]
      }
  };

  var response = await client.Beta.Messages.Create(parameters);
  Console.WriteLine(response);
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_5,
  	MaxTokens: 16000,
  	System: []anthropic.BetaTextBlockParam{
  		{
  			Text:         "You are a helpful coding assistant...",
  			CacheControl: anthropic.NewBetaCacheControlEphemeralParam(),
  		},
  	},
  	Messages: []anthropic.BetaMessageParam{anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Help me build a website"))},
  	ContextManagement: anthropic.BetaContextManagementConfigParam{
  		Edits: []anthropic.BetaContextManagementConfigEditUnionParam{
  			{OfCompact20260112: &anthropic.BetaCompact20260112EditParam{}},
  		},
  	},
  	Betas: []anthropic.AnthropicBeta{"compact-2026-01-12"},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response)
  ```

  ```java Java
  import com.anthropic.models.beta.messages.BetaContextManagementConfig;
  import com.anthropic.models.beta.messages.BetaCompact20260112Edit;
  import com.anthropic.models.beta.messages.BetaCacheControlEphemeral;
  // ...

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(16000L)
          .addBeta("compact-2026-01-12")
          .systemOfBetaTextBlockParams(List.of(
              BetaTextBlockParam.builder()
                  .text("You are a helpful coding assistant...")
                  .cacheControl(BetaCacheControlEphemeral.builder().build())
                  .build()
          ))
          .addUserMessage("Help me build a website")
          .contextManagement(BetaContextManagementConfig.builder()
              .addEdit(BetaCompact20260112Edit.builder().build())
              .build())
          .build();

      BetaMessage response = client.beta().messages().create(params);
      System.out.println(response);
  }
  ```

  ```php PHP
  $client = new Client();

  $response = $client->beta->messages->create(
      maxTokens: 16000,
      messages: [['role' => 'user', 'content' => 'Help me build a website']],
      model: Model::CLAUDE_OPUS_5_5,
      betas: ['compact-2026-01-12'],
      system: [
          [
              'type' => 'text',
              'text' => 'You are a helpful coding assistant...',
              'cache_control' => [
                  'type' => 'ephemeral'
              ]
          ]
      ],
      contextManagement: [
          'edits' => [
              ['type' => 'compact_20260112']
          ]
      ]
  );

  echo json_encode($response, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.beta.messages.create(
    betas: ["compact-2026-01-12"],
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 16000,
    system: [
      {
        type: "text",
        text: "You are a helpful coding assistant...",
        cache_control: {
          type: "ephemeral"
        }
      }
    ],
    messages: [{ role: "user", content: "Help me build a website" }],
    context_management: {
      edits: [{ type: "compact_20260112" }]
    }
  )
  puts response
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  // Cache prompt sistem secara terpisah
  let system = BetaTextBlockParam::new("You are a helpful coding assistant...")
      .cache_control(BetaCacheControl::ephemeral());

  let edit = BetaCompact20260112Edit::new();
  let question = BetaMessageParam::user("Help me build a website");
  let params = MessageCreateParams::new(Model::ClaudeOpus5_5, [question], 16_000)
      .system([system])
      .add_beta(AnthropicBeta::Compact2026_01_12)
      .context_management(BetaContextManagementConfig::new().add_edit(edit));
  let response = client.beta().messages().create(params).await?;
  ```
</CodeGroup>

Ini menjaga prompt sistem yang panjang tetap di-cache di sepanjang beberapa event compaction selama percakapan.

## Memahami penggunaan

Compaction memerlukan langkah sampling tambahan, yang turut diperhitungkan dalam “rate limit” (batas laju) dan penagihan. API mengembalikan informasi penggunaan yang terperinci dalam respons:

```json Output
{
  "usage": {
    "input_tokens": 23000,
    "output_tokens": 1000,
    "iterations": [
      {
        "type": "compaction",
        "input_tokens": 180000,
        "output_tokens": 3500
      },
      {
        "type": "message",
        "input_tokens": 23000,
        "output_tokens": 1000
      }
    ]
  }
}
```

Array `iterations` menunjukkan penggunaan untuk setiap iterasi sampling. Ketika compaction terjadi, Anda akan melihat iterasi `compaction` diikuti oleh iterasi `message` utama. `input_tokens` dan `output_tokens` tingkat atas sama persis dengan iterasi `message` dalam contoh ini karena hanya ada satu iterasi non-compaction. Jumlah token pada iterasi terakhir mencerminkan ukuran konteks efektif setelah compaction.

<Note>
  `input_tokens` dan `output_tokens` tingkat atas tidak mencakup penggunaan iterasi compaction. Keduanya mencerminkan jumlah dari semua iterasi non-compaction. Untuk menghitung total token yang dikonsumsi dan ditagih untuk suatu permintaan, jumlahkan seluruh entri dalam array `usage.iterations`.

  Untuk melacak biaya atau mengaudit penggunaan ketika compaction diaktifkan, agregasikan seluruh `usage.iterations` alih-alih hanya membaca `usage.input_tokens` dan `usage.output_tokens`. Dengan beta compaction diaktifkan, setiap respons menyertakan `usage.iterations`, bahkan jika tidak ada compaction yang terjadi. Entri `compaction` hanya muncul ketika compaction baru dipicu selama permintaan. Menerapkan ulang blok `compaction` sebelumnya tidak menimbulkan biaya compaction tambahan, dan kolom penggunaan tingkat atas tetap akurat dalam kasus tersebut.
</Note>

## Menggabungkan dengan fitur lain

### Alat server

Saat menggunakan alat server (seperti pencarian web), pemicu compaction diperiksa di awal setiap iterasi sampling. Compaction dapat terjadi beberapa kali dalam satu permintaan, tergantung pada ambang batas pemicu Anda dan jumlah output yang dihasilkan.

### Thread pesan

Sebuah [thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads) menerima edit `compact_20260112` dalam satu bentuk: `pause_after_compaction` diatur ke `true` dan tanpa `instructions`. Anda dapat mengatur `trigger`. Bentuk ini tersedia di Claude API, Claude Platform on AWS, dan Claude di Microsoft Foundry. Bentuk lainnya mengembalikan error 400.

Thread hanya dapat ditambahkan, sehingga Anda tidak dapat mengganti giliran-giliran sebelumnya dengan ringkasan. API tidak menyimpan respons yang berisi blok `compaction`, sehingga Anda tidak dapat menambahkan respons tersebut dan melanjutkan thread. Sebagai gantinya, mulailah thread baru dari ringkasan. Untuk permintaan create, permintaan continue, dan pemutaran ulang, lihat [Cara kerja thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads#how-message-threads-work).

Dengan alat asinkron, thread baru dari ringkasan tidak dapat menerima hasil berikutnya dari panggilan alat yang masih berjalan. Sebelum Anda mengikuti langkah-langkah ini, lihat [Ketika panggilan alat asinkron masih berjalan](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#when-an-async-tool-call-is-still-running).

Untuk memadatkan thread, ikuti langkah-langkah berikut:

1. Kirim edit tersebut dan header beta `message-threads-2026-08-12` serta `compact-2026-01-12` pada setiap permintaan dalam thread, dimulai dari permintaan create. Semuanya adalah field tetap, jadi pertahankan nilainya tetap sama, termasuk `trigger` (lihat [Apa yang dikirim pada setiap permintaan](https://platform.claude.com/docs/id/build-with-claude/message-threads#what-to-send)). Di bawah trigger, thread berfungsi seperti biasa.
2. Cari blok `compaction` dalam setiap respons. Ketika token input mencapai trigger, API menulis ringkasan dan berhenti. Respons berisi blok `compaction`, dan `stop_reason` adalah `"compaction"`. Respons tersebut mungkin juga berisi blok lain, misalnya blok dari alat server. API tidak menyimpan respons ini maupun pesan-pesan dari permintaan tersebut, sehingga permintaan continue dari `id` respons ini mengembalikan error 404.
3. Periksa `content` dari blok tersebut. Jika nilainya `null`, tidak ada ringkasan. Berhenti di sini dan lihat [Ketika thread tidak mendapatkan ringkasan](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#when-a-thread-gets-no-summary).
4. Kirim permintaan create dengan `system`, `tools`, edit tersebut (tetap dengan `pause_after_compaction` diatur ke `true`), dan header beta yang sama. Jadikan pesan pertamanya sebuah pesan `assistant` yang hanya berisi blok `compaction`. Jangan sertakan blok lain dari respons tersebut maupun setiap pesan dari sebelum blok tersebut. Ringkasan mencakup seluruh percakapan, termasuk pesan-pesan baru dari permintaan yang mencapai trigger, seperti blok `tool_result` Anda. Anda tidak perlu mengirim pesan-pesan tersebut lagi.
5. Lanjutkan thread baru dari `id` respons pertamanya. Salinan percakapan Anda sekarang dimulai dari pesan `assistant` yang berisi blok tersebut: putar ulang dari sana setelah error 404.

Contoh berikut menunjukkan body permintaan create pada langkah 4:

```json
{
  "model": "claude-opus-5-5",
  "max_tokens": 16000,
  "cache_control": { "type": "ephemeral" },
  "system": "You are a support agent for Acme. Keep replies short.",
  "thread": { "type": "create" },
  "context_management": {
    "edits": [{ "type": "compact_20260112", "pause_after_compaction": true }]
  },
  "messages": [
    {
      "role": "assistant",
      "content": [
        {
          "type": "compaction",
          "content": "Summary of the conversation: the user asked about a late order. The agent confirmed that it shipped on Monday. The user then asked how long standard shipping usually takes."
        }
      ]
    }
  ]
}
```

Permintaan tersebut memulai thread baru hanya dari ringkasan. Untuk juga mempertahankan giliran-giliran terbaru kata demi kata, tambahkan giliran tersebut setelah pesan `assistant` dan akhiri dengan pesan `user`. Pada [model dengan pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#outcomes), jangan sertakan blok `thinking` dan `redacted_thinking` dalam giliran yang Anda tambahkan.

Batasan-batasan berikut berlaku untuk setiap thread yang menggunakan compaction pada ambang token:

* Tempatkan blok tersebut dalam pesan `assistant`, tanpa pesan apa pun sebelumnya, dan jangan akhiri permintaan dengan pesan `assistant` yang berisi apa pun selain blok tersebut. Jika tidak, API mungkin melayani permintaan tetapi tidak menyimpannya, dan permintaan continue berikutnya mengembalikan error 404.
* Jangan kirim header beta `task-budgets-2026-03-13` untuk [anggaran tugas](https://platform.claude.com/docs/id/build-with-claude/task-budgets) pada thread yang menggunakan edit ini. Dengan header tersebut, blok mungkin berisi nilai dalam `encrypted_content`, dan API melayani tetapi tidak menyimpan permintaan create dengan blok seperti itu. Jika Anda memerlukan anggaran tugas, kirim percakapan tanpa `thread`.
* Kirim edit tersebut pada setiap permintaan yang berisi blok `compaction`. Tanpanya, permintaan mengembalikan error 400.
* Gunakan model yang mendukung compaction pada ambang token. Claude Opus 4.5, Claude Sonnet 4.5, dan Claude Haiku 4.5 tidak mendukungnya, dan permintaan dengan edit tersebut mengembalikan error 400 pada model-model tersebut. Lihat [Dukungan API untuk compaction pada ambang token](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#availability-feature-support).

#### Ketika thread tidak mendapatkan ringkasan

API berhenti pada trigger meskipun tidak menulis ringkasan. Dalam hal itu, `content` dari blok tersebut bernilai `null`, dan `stop_reason` adalah `"compaction"`, atau `"refusal"` jika pengaman memblokir ringkasan. Jadi cari blok tersebut, dan jangan hanya memeriksa `stop_reason`. API tidak menyimpan apa pun dari permintaan yang mencapai trigger, sehingga [Setelah penolakan](https://platform.claude.com/docs/id/build-with-claude/message-threads#after-a-refusal) tidak berlaku.

Jangan memulai thread dari blok yang `content`-nya bernilai `null`. API mengabaikan blok seperti itu dan tidak mengembalikan error, sehingga thread baru tidak menampung apa pun dari percakapan. Dengan header beta `compact-2026-09-04`, permintaan justru mengembalikan error 400.

Lakukan salah satu dari berikut ini:

* Kirim permintaan yang sama lagi. Untuk permintaan continue, pertahankan `previous_message_id` yang sama. API melakukan panggilan ringkasan lain, yang mungkin gagal lagi, misalnya ketika permintaan memiliki `tools` (lihat [Keterbatasan saat ini](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#current-limitations)). Jika `stop_reason` adalah `"refusal"`, permintaan yang sama mungkin ditolak lagi, jadi utamakan dua opsi lainnya.
* Tulis ringkasan Anda sendiri (lihat [Memadatkan percakapan](https://platform.claude.com/docs/id/build-with-claude/message-threads#compaction)). Dengan alat asinkron, jangan gunakan opsi ini saat panggilan alat sedang berjalan: lihat [Ketika panggilan alat asinkron masih berjalan](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#when-an-async-tool-call-is-still-running).
* Kirim seluruh percakapan tanpa `thread`. Permintaan tersebut menerima `instructions`.

### Ketika panggilan alat asinkron masih berjalan

Dengan [alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools), panggilan alat mungkin masih berjalan pada blok `compaction`. Panggilan async dapat memiliki beberapa blok `tool_result`, dan panggilan tersebut sedang berjalan selama blok terbaru sebelum blok `compaction` memiliki `status: "running"`.

Dalam hal itu, kirimkan kembali blok tersebut seperti biasa dan pertahankan semua pesan asli sebelumnya. Tetap pertahankan pesan-pesan tersebut bahkan setelah panggilan berakhir. Panggilan tersebut kemudian menerima hasil berikutnya seperti biasa, baik blok berisi ringkasan maupun tidak. Claude tetap menerima panggilan tersebut dan hasil terbarunya. Dari pesan-pesan tersebut, hanya panggilan itu dan hasil itu yang dihitung sebagai token input jika blok berisi ringkasan. Tanpa pesan-pesan tersebut, API tidak dapat memasangkan blok `tool_result` berikutnya dari panggilan itu dengan panggilannya, dan permintaan mengembalikan [error `unexpected tool_use_id`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors#unexpected-tool-use-id-found-in-tool-result-blocks).

Jika blok `compaction` berikutnya berisi ringkasan dan tidak ada panggilan yang sedang berjalan pada blok tersebut, Anda dapat membuang semua pesan sebelum blok berikutnya itu. Hal itu juga membatalkan setiap [blok `tool_addition` atau `tool_removal`](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#mid-conversation-tool-changes) di antara pesan-pesan tersebut.

#### Pada thread pesan

Setiap kali respons berisi blok `compaction`, lakukan hal berikut setelah langkah 3 dan sebelum langkah 4 dari [Thread pesan](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#message-threads):

* Cari panggilan alat yang blok `tool_result` terbarunya memiliki `status: "running"`. Cari di salinan Anda sendiri dari setiap pesan yang Anda kirim pada thread, termasuk permintaan yang mencapai trigger.
* Jika Anda menemukannya, lewati langkah 4 dan 5. Kirim seluruh percakapan tanpa `thread` tetapi tetap dengan edit tersebut: pertahankan pesan-pesan sebelum blok dan kirimkan kembali blok tersebut setelahnya. Lanjutkan tanpa `thread` hingga blok `compaction` berikutnya berisi ringkasan dan tidak ada panggilan yang sedang berjalan pada blok tersebut. Kemudian, lakukan langkah 4 dan 5 dari blok itu. [Alat asinkron pada thread pesan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#async-tools-on-a-message-thread) memuat aturan lain untuk thread.

Thread baru yang dimulai dari blok tersebut tidak dapat menerima hasil berikutnya dari panggilan seperti itu, bahkan jika Anda menambahkan giliran-giliran panggilan tersebut setelah blok. Thread seperti itu tidak menyimpan catatan tentang panggilan yang sedang berjalan. Jika blok berisi ringkasan, API melayani permintaan create yang mempertahankan pesan-pesan sebelum blok. Tetapi API tidak menyimpan permintaan tersebut sebagai thread, dan respons tidak menyebutkannya. Setiap permintaan continue setelahnya mengembalikan error 404.

Jika blok tidak berisi ringkasan (lihat [Ketika thread tidak mendapatkan ringkasan](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#when-a-thread-gets-no-summary)), jangan menulis ringkasan Anda sendiri saat panggilan sedang berjalan. Thread yang dimulai dari ringkasan Anda tidak berisi panggilan tersebut, sehingga hasil berikutnya dari panggilan itu tidak memiliki panggilan untuk dijawab. Mengirim permintaan yang sama lagi atau mengirim seluruh percakapan tanpa `thread` akan mempertahankan panggilan tersebut. Jika `stop_reason` adalah `"refusal"`, kirim seluruh percakapan tanpa `thread`.

#### Ketika Anda hanya mempertahankan pesan-pesan terakhir

Contoh kedua dalam [Contoh](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#examples) mengganti daftar pesan Anda dengan blok tersebut dan tiga pesan terakhir. Sebelum melakukannya, jalankan dua pemeriksaan tambahan pada setiap compaction:

* Periksa apakah panggilan alat masih berjalan pada blok `compaction`. Bagian awal [Ketika panggilan alat asinkron masih berjalan](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#when-an-async-tool-call-is-still-running) menjelaskan pemeriksaan ini.
* Periksa apakah salah satu dari tiga pesan terakhir memiliki blok `tool_result` untuk panggilan dari sebelum pesan-pesan tersebut.

Dalam kedua kasus, panggilan-panggilan tersebut memerlukan pesan asli, jadi pertahankan daftar Anda, tambahkan respons, dan lanjutkan permintaan. Contoh dalam [Berhenti sejenak setelah compaction](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#pausing-after-compaction) menunjukkan dua langkah terakhir tersebut. Cari blok tersebut seperti yang dilakukan contoh kedua, alih-alih berdasarkan `stop_reason`.

### Penghitungan token

Endpoint penghitungan token (`/v1/messages/count_tokens`) menerapkan blok `compaction` yang sudah ada dalam prompt Anda tetapi tidak memicu compaction baru. Gunakan endpoint ini untuk memeriksa jumlah token efektif Anda setelah compaction sebelumnya:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages/count_tokens \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: compact-2026-01-12" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-5",
      "messages": [
        {
          "role": "user",
          "content": "Help me build a website"
        }
      ],
      "context_management": {
        "edits": [
          {
            "type": "compact_20260112"
          }
        ]
      }
    }'
  ```

  ```bash CLI
  ant beta:messages count-tokens --beta compact-2026-01-12 <<'YAML'
  model: claude-opus-5-5
  messages:
    - role: user
      content: Help me build a website
  context_management:
    edits:
      - type: compact_20260112
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()
  messages = [{"role": "user", "content": "Help me build a website"}]
  count_response = client.beta.messages.count_tokens(
      betas=["compact-2026-01-12"],
      model="claude-opus-5-5",
      messages=messages,
      context_management={"edits": [{"type": "compact_20260112"}]},
  )

  print(f"Current tokens: {count_response.input_tokens}")
  print(f"Original tokens: {count_response.context_management.original_input_tokens}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();
  const messages: Anthropic.Beta.Messages.BetaMessageParam[] = [
    { role: "user", content: "Summarize the key points of our conversation so far." }
  ];

  const countResponse = await client.beta.messages.countTokens({
    betas: ["compact-2026-01-12"],
    model: "claude-opus-5-5",
    messages,
    context_management: {
      edits: [{ type: "compact_20260112" }]
    }
  });

  console.log(`Current tokens: ${countResponse.input_tokens}`);
  console.log(`Original tokens: ${countResponse.context_management!.original_input_tokens}`);
  ```

  ```csharp C#
  AnthropicClient client = new();
  List<BetaMessageParam> messages = [new BetaUserMessageParam { Content = "Help me build a website" }];

  var countParams = new MessageCountTokensParams
  {
      Model = Model.ClaudeOpus5_5,
      Messages = messages,
      ContextManagement = new BetaContextManagementConfig
      {
          Edits = [new BetaCompact20260112Edit()]
      },
      Betas = ["compact-2026-01-12"]
  };

  var countResponse = await client.Beta.Messages.CountTokens(countParams);
  Console.WriteLine($"Current tokens: {countResponse.InputTokens}");
  Console.WriteLine($"Original tokens: {countResponse.ContextManagement?.OriginalInputTokens}");
  ```

  ```go Go
  client := anthropic.NewClient()
  messages := []anthropic.BetaMessageParam{anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Help me build a website"))}

  countResponse, err := client.Beta.Messages.CountTokens(context.TODO(), anthropic.BetaMessageCountTokensParams{
  	Model:    anthropic.ModelClaudeOpus5_5,
  	Messages: messages,
  	ContextManagement: anthropic.BetaContextManagementConfigParam{
  		Edits: []anthropic.BetaContextManagementConfigEditUnionParam{
  			{OfCompact20260112: &anthropic.BetaCompact20260112EditParam{}},
  		},
  	},
  	Betas: []anthropic.AnthropicBeta{"compact-2026-01-12"},
  })
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("Current tokens: %d\n", countResponse.InputTokens)
  fmt.Printf("Original tokens: %d\n", countResponse.ContextManagement.OriginalInputTokens)
  ```

  ```java Java
  import com.anthropic.models.beta.messages.BetaMessageTokensCount;
  import com.anthropic.models.beta.messages.MessageCountTokensParams;
  import com.anthropic.models.beta.messages.BetaContextManagementConfig;
  import com.anthropic.models.beta.messages.BetaCompact20260112Edit;
  // ...

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      MessageCountTokensParams params = MessageCountTokensParams.builder()
          .model(Model.CLAUDE_OPUS_5_5)
          .addUserMessage("Help me build a website")
          .contextManagement(BetaContextManagementConfig.builder()
              .addEdit(BetaCompact20260112Edit.builder().build())
              .build())
          .addBeta("compact-2026-01-12")
          .build();

      BetaMessageTokensCount countResponse = client.beta().messages().countTokens(params);
      System.out.println("Current tokens: " + countResponse.inputTokens());
      System.out.println("Original tokens: " + countResponse.contextManagement().get().originalInputTokens());
  }
  ```

  ```php PHP
  $client = new Client();
  $messages = [['role' => 'user', 'content' => 'Help me build a website']];

  $countResponse = $client->beta->messages->countTokens(
      messages: $messages,
      model: Model::CLAUDE_OPUS_5_5,
      betas: ['compact-2026-01-12'],
      contextManagement: [
          'edits' => [
              ['type' => 'compact_20260112']
          ]
      ]
  );

  echo 'Current tokens: ' . $countResponse->inputTokens . "\n";
  echo 'Original tokens: ' . $countResponse->contextManagement->originalInputTokens . "\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new
  messages = [{ role: "user", content: "Help me build a website" }]

  count_response = client.beta.messages.count_tokens(
    betas: ["compact-2026-01-12"],
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    messages: messages,
    context_management: {
      edits: [{ type: "compact_20260112" }]
    }
  )

  puts "Current tokens: #{count_response.input_tokens}"
  puts "Original tokens: #{count_response.context_management.original_input_tokens}"
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let edit = BetaCompact20260112Edit::new();
  let params = MessageCountTokensParams::builder()
      .model(Model::ClaudeOpus5_5)
      .messages([BetaMessageParam::user("Help me build a website")])
      .add_beta(AnthropicBeta::Compact2026_01_12)
      .context_management(BetaContextManagementConfig::new().add_edit(edit))
      .build();
  let count = client.beta().messages().count_tokens(params).await?;

  println!("Current tokens: {}", count.input_tokens);
  if let Some(context) = count.context_management {
      println!("Original tokens: {}", context.original_input_tokens);
  }
  ```
</CodeGroup>

## Contoh

Anda dapat melanjutkan hanya dari ringkasan atau mempertahankan giliran-giliran terbaru setelahnya.

### Melanjutkan hanya dari ringkasan

Berikut adalah contoh lengkap percakapan yang berjalan lama dengan compaction:

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Alur kerja ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Alur kerja ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  client = anthropic.Anthropic()

  messages: list[dict] = []


  def chat(user_message: str) -> str:
      messages.append({"role": "user", "content": user_message})

      response = client.beta.messages.create(
          betas=["compact-2026-01-12"],
          model="claude-opus-5-5",
          # Juga membatasi ringkasan, jadi sisakan ruang untuk ringkasan panjang
          max_tokens=16000,
          messages=messages,
          context_management={
              "edits": [
                  {
                      "type": "compact_20260112",
                      "trigger": {"type": "input_tokens", "value": 100000},
                  }
              ]
          },
      )

      # Tambahkan respons (blok compaction otomatis disertakan)
      messages.append({"role": "assistant", "content": response.content})

      # Kembalikan konten teks
      return next((block.text for block in response.content if block.type == "text"), "")


  # Jalankan percakapan panjang
  print(chat("Briefly, help me build a Python web scraper"))
  print(chat("Briefly, add support for JavaScript-rendered pages"))
  print(chat("Briefly, add rate limiting and error handling"))
  # Terus panggil chat() selama percakapan membutuhkannya
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const messages: Anthropic.Beta.Messages.BetaMessageParam[] = [];

  async function chat(userMessage: string): Promise<string> {
    messages.push({ role: "user", content: userMessage });

    const response = await client.beta.messages.create({
      betas: ["compact-2026-01-12"],
      model: "claude-opus-5-5",
      // Juga membatasi ringkasan, jadi sisakan ruang untuk ringkasan yang panjang
      max_tokens: 16000,
      messages,
      context_management: {
        edits: [
          {
            type: "compact_20260112",
            trigger: { type: "input_tokens", value: 100000 }
          }
        ]
      }
    });

    // Tambahkan respons (blok compaction disertakan secara otomatis)
    messages.push({ role: "assistant", content: response.content });

    // Kembalikan konten teks
    const textBlock = response.content.find((block) => block.type === "text");
    return textBlock?.text ?? "";
  }

  // Jalankan percakapan panjang
  console.log(await chat("Briefly, help me build a Python web scraper"));
  console.log(await chat("Briefly, add support for JavaScript-rendered pages"));
  console.log(await chat("Briefly, add rate limiting and error handling"));
  // Terus panggil chat() selama percakapan masih membutuhkannya
  ```

  ```csharp C#
  AnthropicClient client = new();
  List<BetaMessageParam> messages = new();

  Console.WriteLine(await Chat(client, messages, "Briefly, help me build a Python web scraper"));
  Console.WriteLine(await Chat(client, messages, "Briefly, add support for JavaScript-rendered pages"));
  Console.WriteLine(await Chat(client, messages, "Briefly, add rate limiting and error handling"));

  static async Task<string> Chat(AnthropicClient client, List<BetaMessageParam> messages, string userMessage)
  {
      messages.Add(new BetaUserMessageParam { Content = userMessage });

      var parameters = new MessageCreateParams
      {
          Betas = ["compact-2026-01-12"],
          Model = Model.ClaudeOpus5_5,
          // Juga membatasi ringkasan, jadi sisakan ruang untuk ringkasan yang panjang
          MaxTokens = 16000,
          Messages = messages,
          ContextManagement = new BetaContextManagementConfig
          {
              Edits = [new BetaCompact20260112Edit
              {
                  Trigger = new BetaInputTokensTrigger(100000)
              }]
          }
      };

      var response = await client.Beta.Messages.Create(parameters);

      messages.Add(new BetaAssistantMessageParam
      {
          Content = response.Content.Select(block => new BetaContentBlockParam(block.Json)).ToList()
      });

      return response.Content
          .Select(block => block.Value)
          .OfType<BetaTextBlock>()
          .Select(textBlock => textBlock.Text)
          .FirstOrDefault() ?? "";
  }
  ```

  ```go Go
  package main

  import (
  	"context"
  	"fmt"
  	"log"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  )

  var (
  	client   = anthropic.NewClient()
  	messages []anthropic.BetaMessageParam
  )

  func chat(userMessage string) string {
  	messages = append(messages, anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(userMessage)))

  	response, err := client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  		Model: anthropic.ModelClaudeOpus5_5,
  		// Juga membatasi ringkasan, jadi sisakan ruang untuk ringkasan yang panjang
  		MaxTokens: 16000,
  		Messages:  messages,
  		ContextManagement: anthropic.BetaContextManagementConfigParam{
  			Edits: []anthropic.BetaContextManagementConfigEditUnionParam{
  				{OfCompact20260112: &anthropic.BetaCompact20260112EditParam{
  					Trigger: anthropic.BetaInputTokensTriggerParam{Value: 100000},
  				}},
  			},
  		},
  		Betas: []anthropic.AnthropicBeta{"compact-2026-01-12"},
  	})
  	if err != nil {
  		log.Fatal(err)
  	}

  	messages = append(messages, response.ToParam())

  	for _, block := range response.Content {
  		if variant, ok := block.AsAny().(anthropic.BetaTextBlock); ok {
  			return variant.Text
  		}
  	}
  	return ""
  }

  func main() {
  	fmt.Println(chat("Briefly, help me build a Python web scraper"))
  	fmt.Println(chat("Briefly, add support for JavaScript-rendered pages"))
  	fmt.Println(chat("Briefly, add rate limiting and error handling"))
  }
  ```

  ```java Java
  import com.anthropic.models.beta.messages.BetaContextManagementConfig;
  import com.anthropic.models.beta.messages.BetaCompact20260112Edit;
  import com.anthropic.models.beta.messages.BetaInputTokensTrigger;
  // ...
  final AnthropicClient client = AnthropicOkHttpClient.fromEnv();
  final List<BetaMessageParam> messages = new ArrayList<>();

  void main() {
      System.out.println(chat("Briefly, help me build a Python web scraper"));
      System.out.println(chat("Briefly, add support for JavaScript-rendered pages"));
      System.out.println(chat("Briefly, add rate limiting and error handling"));
  }

  String chat(String userMessage) {
      messages.add(BetaMessageParam.ofUser(userMessage));

      MessageCreateParams params = MessageCreateParams.builder()
          .addBeta("compact-2026-01-12")
          .model(Model.CLAUDE_OPUS_5_5)
          // Juga membatasi ringkasan, jadi sisakan ruang untuk ringkasan yang panjang
          .maxTokens(16000L)
          .messages(messages)
          .contextManagement(BetaContextManagementConfig.builder()
              .addEdit(BetaCompact20260112Edit.builder()
                  .trigger(BetaInputTokensTrigger.builder()
                      .value(100000L)
                      .build())
                  .build())
              .build())
          .build();

      BetaMessage response = client.beta().messages().create(params);

      // Tambahkan respons (blok compaction disertakan secara otomatis)
      messages.add(response.toParam());

      return response.content().stream()
          .flatMap(block -> block.text().stream())
          .map(textBlock -> textBlock.text())
          .findFirst()
          .orElse("");
  }
  ```

  ```php PHP
  $client = new Client();
  $messages = [];

  function chat($client, &$messages, $userMessage)
  {
      $messages[] = ['role' => 'user', 'content' => $userMessage];

      $response = $client->beta->messages->create(
          // Juga membatasi ringkasan, jadi sisakan ruang untuk ringkasan yang panjang
          maxTokens: 16000,
          messages: $messages,
          model: Model::CLAUDE_OPUS_5_5,
          betas: ['compact-2026-01-12'],
          contextManagement: [
              'edits' => [
                  [
                      'type' => 'compact_20260112',
                      'trigger' => ['type' => 'input_tokens', 'value' => 100000]
                  ]
              ]
          ]
      );

      $messages[] = ['role' => 'assistant', 'content' => $response->content];

      foreach ($response->content as $block) {
          if ($block instanceof \Anthropic\Beta\Messages\BetaTextBlock) {
              return $block->text;
          }
      }
      return '';
  }

  echo chat($client, $messages, 'Briefly, help me build a Python web scraper') . "\n";
  echo chat($client, $messages, 'Briefly, add support for JavaScript-rendered pages') . "\n";
  echo chat($client, $messages, 'Briefly, add rate limiting and error handling') . "\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new
  messages = []

  def chat(client, messages, user_message)
    messages << { role: "user", content: user_message }

    response = client.beta.messages.create(
      betas: ["compact-2026-01-12"],
      model: Anthropic::Model::CLAUDE_OPUS_5_5,
      # Juga membatasi ringkasan, jadi sisakan ruang untuk ringkasan yang panjang
      max_tokens: 16000,
      messages: messages,
      context_management: {
        edits: [
          {
            type: "compact_20260112",
            trigger: { type: "input_tokens", value: 100000 }
          }
        ]
      }
    )

    messages << { role: "assistant", content: response.content }

    response.content.find { |block| block.type == :text }&.text || ""
  end

  puts chat(client, messages, "Briefly, help me build a Python web scraper")
  puts chat(client, messages, "Briefly, add support for JavaScript-rendered pages")
  puts chat(client, messages, "Briefly, add rate limiting and error handling")
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  async fn chat(
      client: &anthropic::Client,
      messages: &mut Vec<BetaMessageParam>,
      user_message: &str,
  ) -> anthropic::Result<String> {
      messages.push(BetaMessageParam::user(user_message));

      let edit = BetaCompact20260112Edit::new().trigger(BetaInputTokensTrigger::new(100_000));
      // max_tokens juga membatasi ringkasan, jadi sisakan ruang untuk ringkasan yang panjang
      let params = MessageCreateParams::new(Model::ClaudeOpus5_5, messages.clone(), 16_000)
          .add_beta(AnthropicBeta::Compact2026_01_12)
          .context_management(BetaContextManagementConfig::new().add_edit(edit));
      let response = client.beta().messages().create(params).await?;
      let text = response.text();

      // Tambahkan respons (blok compaction otomatis disertakan)
      messages.push(response.into());
      Ok(text)
  }

  // Jalankan percakapan yang panjang
  let mut messages = Vec::new();
  for prompt in [
      "Briefly, help me build a Python web scraper",
      "Briefly, add support for JavaScript-rendered pages",
      "Briefly, add rate limiting and error handling",
  ] {
      println!("{}", chat(&client, &mut messages, prompt).await?);
  }
  // Terus panggil chat() selama percakapan masih membutuhkannya
  ```
</CodeGroup>

### Mempertahankan giliran terbaru

Untuk mempertahankan giliran-giliran terbaru kata demi kata, [berhenti sejenak setelah compaction](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#pausing-after-compaction) dan sisipkan kembali giliran tersebut setelah blok `compaction`.

Dengan alat asinkron, contoh berikutnya memerlukan dua pemeriksaan tambahan pada setiap compaction: lihat [Ketika Anda hanya mempertahankan pesan-pesan terakhir](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#when-you-keep-only-the-last-messages).

Contoh ini mempertahankan tiga pesan terakhir: pertukaran sebelumnya dan pesan pengguna saat ini. Contoh ini mempertahankan blok teks dan blok alatnya tanpa perubahan. Contoh ini menghapus blok `thinking` dan `redacted_thinking` dari giliran asisten dan membuang giliran tersebut jika tidak ada lagi yang tersisa:

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Alur kerja ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Alur kerja ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  from typing import Any

  client = anthropic.Anthropic()

  messages: list[dict[str, Any]] = []


  def chat(user_message: str) -> str:
      messages.append({"role": "user", "content": user_message})

      response = client.beta.messages.create(
          betas=["compact-2026-01-12"],
          model="claude-opus-5-5",
          # Juga membatasi ringkasan, jadi sisakan ruang untuk ringkasan yang panjang
          max_tokens=16000,
          messages=messages,
          context_management={
              "edits": [
                  {
                      "type": "compact_20260112",
                      "trigger": {"type": "input_tokens", "value": 100000},
                      "pause_after_compaction": True,
                  }
              ]
          },
      )

      # Cari blok compaction, bukan alasan berhenti:
      # stop_reason bernilai "refusal", bukan "compaction", jika ringkasan diblokir
      compaction_block = next(
          (block for block in response.content if block.type == "compaction"), None
      )

      # Ganti riwayat hanya jika ringkasan berhasil dibuat
      if compaction_block is not None and compaction_block.content is not None:
          # Pertahankan pertukaran sebelumnya + pesan pengguna saat ini (3 pesan)
          # dengan menyertakannya setelah blok compaction, tanpa blok
          # thinking; giliran asisten yang tidak berisi konten akan dihapus
          preserved_messages = [
              {
                  **message,
                  "content": [
                      block
                      for block in message["content"]
                      if block.type not in ("thinking", "redacted_thinking")
                  ],
              }
              if message["role"] == "assistant"
              else message
              for message in messages[-3:]
          ]
          preserved_messages = [
              message for message in preserved_messages if message["content"]
          ]

          # Bangun daftar pesan baru: compaction + pesan yang dipertahankan
          new_assistant_content = [compaction_block]
          messages_after_compaction = [
              {"role": "assistant", "content": new_assistant_content}
          ] + preserved_messages

          # Perbarui daftar pesan agar mencerminkan compaction
          messages.clear()
          messages.extend(messages_after_compaction)

      if compaction_block is not None:
          # Lanjutkan permintaan, dengan riwayat lengkap jika tidak ada ringkasan
          response = client.beta.messages.create(
              betas=["compact-2026-01-12"],
              model="claude-opus-5-5",
              max_tokens=16000,
              messages=messages,
              context_management={"edits": [{"type": "compact_20260112"}]},
          )

      # Tambahkan respons akhir
      messages.append({"role": "assistant", "content": response.content})

      # Kembalikan konten teks
      return next((block.text for block in response.content if block.type == "text"), "")


  # Jalankan percakapan panjang
  print(chat("Briefly, help me build a Python web scraper"))
  print(chat("Briefly, add support for JavaScript-rendered pages"))
  print(chat("Briefly, add rate limiting and error handling"))
  # Terus panggil chat() selama percakapan membutuhkannya
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  let messages: Anthropic.Beta.Messages.BetaMessageParam[] = [];

  async function chat(userMessage: string): Promise<string> {
    messages.push({ role: "user", content: userMessage });

    let response = await client.beta.messages.create({
      betas: ["compact-2026-01-12"],
      model: "claude-opus-5-5",
      // Juga membatasi ringkasan, jadi sisakan ruang untuk ringkasan yang panjang
      max_tokens: 16000,
      messages,
      context_management: {
        edits: [
          {
            type: "compact_20260112",
            trigger: { type: "input_tokens", value: 100000 },
            pause_after_compaction: true
          }
        ]
      }
    });

    // Cari blok compaction, bukan alasan berhenti:
    // stop_reason bernilai "refusal", bukan "compaction", jika ringkasan diblokir
    const compactionBlock = response.content.find((block) => block.type === "compaction");

    // Ganti riwayat hanya jika ringkasan telah dibuat
    if (compactionBlock && compactionBlock.content !== null) {
      // Pertahankan pertukaran sebelumnya + pesan pengguna saat ini (3 pesan)
      // dengan menyertakannya setelah blok compaction, tanpa blok
      // thinking; giliran asisten yang tidak memiliki konten akan dibuang
      const preservedMessages = messages
        .slice(-3)
        .map((message) =>
          message.role === "assistant" && Array.isArray(message.content)
            ? {
                ...message,
                content: message.content.filter(
                  (block) => block.type !== "thinking" && block.type !== "redacted_thinking"
                )
              }
            : message
        )
        .filter((message) => message.role !== "assistant" || message.content.length > 0);

      // Bangun daftar pesan baru: compaction + pesan yang dipertahankan
      const messagesAfterCompaction: Anthropic.Beta.Messages.BetaMessageParam[] = [
        { role: "assistant", content: [compactionBlock] },
        ...preservedMessages
      ];

      // Perbarui daftar pesan untuk mencerminkan compaction
      messages = messagesAfterCompaction;
    }

    if (compactionBlock) {
      // Lanjutkan permintaan, dengan riwayat lengkap jika tidak ada ringkasan
      response = await client.beta.messages.create({
        betas: ["compact-2026-01-12"],
        model: "claude-opus-5-5",
        max_tokens: 16000,
        messages,
        context_management: {
          edits: [{ type: "compact_20260112" }]
        }
      });
    }

    // Tambahkan respons akhir
    messages.push({ role: "assistant", content: response.content });

    // Kembalikan konten teks
    const textBlock = response.content.find((block) => block.type === "text");
    return textBlock?.text ?? "";
  }

  // Jalankan percakapan panjang
  console.log(await chat("Briefly, help me build a Python web scraper"));
  console.log(await chat("Briefly, add support for JavaScript-rendered pages"));
  console.log(await chat("Briefly, add rate limiting and error handling"));
  // Terus panggil chat() selama percakapan membutuhkannya
  ```

  ```csharp C#
  AnthropicClient client = new();
  List<BetaMessageParam> messages = new();

  Console.WriteLine(await Chat("Briefly, help me build a Python web scraper"));
  Console.WriteLine(await Chat("Briefly, add support for JavaScript-rendered pages"));
  Console.WriteLine(await Chat("Briefly, add rate limiting and error handling"));

  async Task<string> Chat(string userMessage)
  {
      messages.Add(new BetaUserMessageParam { Content = userMessage });

      var response = await client.Beta.Messages.Create(new()
      {
          Betas = ["compact-2026-01-12"],
          Model = Model.ClaudeOpus5_5,
          // Juga membatasi ringkasan, jadi sisakan ruang untuk ringkasan yang panjang
          MaxTokens = 16000,
          Messages = messages,
          ContextManagement = new BetaContextManagementConfig
          {
              Edits = [new BetaCompact20260112Edit
              {
                  Trigger = new BetaInputTokensTrigger(100000),
                  PauseAfterCompaction = true
              }]
          }
      });

      // Cari blok compaction, bukan alasan berhenti:
      // StopReason bernilai Refusal, bukan Compaction, jika ringkasan diblokir
      var compactionBlock = response.Content.FirstOrDefault(block => block.Value is BetaCompactionBlock);

      // Ganti riwayat hanya jika ringkasan berhasil dibuat
      if (compactionBlock?.Value is BetaCompactionBlock { Content: not null })
      {
          // Pertahankan pertukaran sebelumnya + pesan pengguna saat ini (3 pesan),
          // tanpa blok thinking; giliran asisten yang menjadi kosong akan dihapus
          var preserved = new List<BetaMessageParam>();
          foreach (var message in messages.Skip(Math.Max(0, messages.Count - 3)))
          {
              if (!message.TryPickAssistant(out var assistant)
                  || !assistant.Content.TryPickBetaContentBlockParams(out var blocks))
              {
                  preserved.Add(message);
                  continue;
              }

              var kept = blocks
                  .Where(block => block.Type.Raw() is not ("thinking" or "redacted_thinking"))
                  .ToList();
              if (kept.Count > 0)
              {
                  preserved.Add(assistant with { Content = kept });
              }
          }

          var messagesAfterCompaction = new List<BetaMessageParam>
          {
              new BetaAssistantMessageParam
              {
                  Content = new List<BetaContentBlockParam> { new BetaContentBlockParam(compactionBlock.Json) }
              }
          };
          messagesAfterCompaction.AddRange(preserved);

          messages = messagesAfterCompaction;
      }

      if (compactionBlock is not null)
      {
          // Lanjutkan permintaan, dengan riwayat lengkap jika tidak ada ringkasan
          response = await client.Beta.Messages.Create(new()
          {
              Betas = ["compact-2026-01-12"],
              Model = Model.ClaudeOpus5_5,
              MaxTokens = 16000,
              Messages = messages,
              ContextManagement = new BetaContextManagementConfig
              {
                  Edits = [new BetaCompact20260112Edit()]
              }
          });
      }

      messages.Add(new BetaAssistantMessageParam
      {
          Content = response.Content.Select(block => new BetaContentBlockParam(block.Json)).ToList()
      });

      return response.Content
          .Select(block => block.Value)
          .OfType<BetaTextBlock>()
          .Select(textBlock => textBlock.Text)
          .FirstOrDefault() ?? "";
  }
  ```

  ```go Go
  package main

  import (
  	"context"
  	"fmt"
  	"log"
  	"slices"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  )

  var (
  	client   = anthropic.NewClient()
  	messages []anthropic.BetaMessageParam
  )

  func chat(userMessage string) string {
  	messages = append(messages, anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(userMessage)))

  	compactEdit := anthropic.BetaContextManagementConfigParam{
  		Edits: []anthropic.BetaContextManagementConfigEditUnionParam{
  			{OfCompact20260112: &anthropic.BetaCompact20260112EditParam{
  				Trigger:              anthropic.BetaInputTokensTriggerParam{Value: 100000},
  				PauseAfterCompaction: anthropic.Bool(true),
  			}},
  		},
  	}

  	response, err := client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  		Model: anthropic.ModelClaudeOpus5_5,
  		// Juga membatasi ringkasan, jadi sisakan ruang untuk ringkasan yang panjang
  		MaxTokens:         16000,
  		Messages:          messages,
  		ContextManagement: compactEdit,
  		Betas:             []anthropic.AnthropicBeta{"compact-2026-01-12"},
  	})
  	if err != nil {
  		log.Fatal(err)
  	}

  	// Cari blok compaction, bukan alasan berhenti:
  	// StopReason bernilai "refusal", bukan "compaction", jika ringkasan diblokir
  	compactionIndex := slices.IndexFunc(response.Content, func(block anthropic.BetaContentBlockUnion) bool {
  		return block.Type == "compaction"
  	})

  	// Ganti riwayat hanya jika ringkasan dihasilkan (content tidak null)
  	if compactionIndex >= 0 && response.Content[compactionIndex].JSON.Content.Valid() {
  		compactionParam := response.Content[compactionIndex].ToParam()

  		// Pertahankan pertukaran sebelumnya + pesan pengguna saat ini (3 pesan),
  		// tanpa blok thinking; giliran asisten yang jadi kosong akan dihapus
  		var preserved []anthropic.BetaMessageParam
  		for _, message := range messages[max(0, len(messages)-3):] {
  			if message.OfAssistant == nil {
  				preserved = append(preserved, message)
  				continue
  			}
  			var content []anthropic.BetaContentBlockParamUnion
  			for _, block := range message.OfAssistant.Content {
  				if block.OfThinking == nil && block.OfRedactedThinking == nil {
  					content = append(content, block)
  				}
  			}
  			if len(content) == 0 {
  				continue
  			}
  			preserved = append(preserved, anthropic.BetaMessageParam{OfAssistant: &anthropic.BetaAssistantMessageParam{Content: content}})
  		}

  		messagesAfterCompaction := []anthropic.BetaMessageParam{
  			{OfAssistant: &anthropic.BetaAssistantMessageParam{Content: []anthropic.BetaContentBlockParamUnion{compactionParam}}},
  		}
  		messagesAfterCompaction = append(messagesAfterCompaction, preserved...)

  		messages = messagesAfterCompaction
  	}

  	if compactionIndex >= 0 {
  		// Lanjutkan permintaan, dengan riwayat lengkap jika tidak ada ringkasan
  		response, err = client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  			Model:     anthropic.ModelClaudeOpus5_5,
  			MaxTokens: 16000,
  			Messages:  messages,
  			ContextManagement: anthropic.BetaContextManagementConfigParam{
  				Edits: []anthropic.BetaContextManagementConfigEditUnionParam{
  					{OfCompact20260112: &anthropic.BetaCompact20260112EditParam{}},
  				},
  			},
  			Betas: []anthropic.AnthropicBeta{"compact-2026-01-12"},
  		})
  		if err != nil {
  			log.Fatal(err)
  		}
  	}

  	messages = append(messages, response.ToParam())

  	for _, block := range response.Content {
  		if textBlock, ok := block.AsAny().(anthropic.BetaTextBlock); ok {
  			return textBlock.Text
  		}
  	}
  	return ""
  }

  func main() {
  	fmt.Println(chat("Briefly, help me build a Python web scraper"))
  	fmt.Println(chat("Briefly, add support for JavaScript-rendered pages"))
  	fmt.Println(chat("Briefly, add rate limiting and error handling"))
  }
  ```

  ```java Java
  import com.anthropic.models.beta.messages.BetaContextManagementConfig;
  import com.anthropic.models.beta.messages.BetaCompact20260112Edit;
  import com.anthropic.models.beta.messages.BetaInputTokensTrigger;
  // ...
  final AnthropicClient client = AnthropicOkHttpClient.fromEnv();
  final List<BetaMessageParam> messages = new ArrayList<>();

  String chat(String userMessage) {
      messages.add(BetaMessageParam.ofUser(userMessage));

      MessageCreateParams params = MessageCreateParams.builder()
          .addBeta("compact-2026-01-12")
          .model(Model.CLAUDE_OPUS_5_5)
          // Juga membatasi ringkasan, jadi sisakan ruang untuk ringkasan yang panjang
          .maxTokens(16000L)
          .messages(messages)
          .contextManagement(BetaContextManagementConfig.builder()
              .addEdit(BetaCompact20260112Edit.builder()
                  .trigger(BetaInputTokensTrigger.builder()
                      .value(100000L)
                      .build())
                  .pauseAfterCompaction(true)
                  .build())
              .build())
          .build();

      BetaMessage response = client.beta().messages().create(params);

      // Cari blok compaction, bukan alasan berhenti:
      // stopReason() bernilai REFUSAL, bukan COMPACTION, jika ringkasan diblokir
      var compactionBlock = response.content().stream()
          .flatMap(block -> block.compaction().stream())
          .findFirst();

      // Ganti riwayat hanya jika ringkasan telah dibuat
      if (compactionBlock.flatMap(block -> block.content()).isPresent()) {
          // Pertahankan pertukaran sebelumnya + pesan pengguna saat ini (3 pesan),
          // tanpa blok thinking; giliran asisten yang kosong akan dibuang
          List<BetaMessageParam> preservedMessages = new ArrayList<>();
          for (BetaMessageParam message : messages.subList(Math.max(0, messages.size() - 3), messages.size())) {
              if (message.isAssistant() && message.asAssistant().content().isContentBlockParams()) {
                  var keptBlocks = message.asAssistant().content().asContentBlockParams().stream()
                      .filter(block -> !block.isThinking() && !block.isRedactedThinking())
                      .toList();
                  if (keptBlocks.isEmpty()) {
                      continue;
                  }
                  message = BetaMessageParam.ofAssistantOfContentBlockParams(keptBlocks);
              }
              preservedMessages.add(message);
          }

          // Bangun daftar pesan baru: compaction + pesan yang dipertahankan
          List<BetaMessageParam> messagesAfterCompaction = new ArrayList<>();
          messagesAfterCompaction.add(response.toParam());
          messagesAfterCompaction.addAll(preservedMessages);

          // Perbarui daftar pesan untuk mencerminkan compaction
          messages.clear();
          messages.addAll(messagesAfterCompaction);
      }

      if (compactionBlock.isPresent()) {
          // Lanjutkan permintaan, dengan riwayat lengkap jika tidak ada ringkasan
          MessageCreateParams continueParams = MessageCreateParams.builder()
              .addBeta("compact-2026-01-12")
              .model(Model.CLAUDE_OPUS_5_5)
              .maxTokens(16000L)
              .messages(messages)
              .contextManagement(BetaContextManagementConfig.builder()
                  .addEdit(BetaCompact20260112Edit.builder().build())
                  .build())
              .build();

          response = client.beta().messages().create(continueParams);
      }

      // Tambahkan respons akhir
      messages.add(response.toParam());

      return response.content().stream()
          .flatMap(block -> block.text().stream())
          .map(textBlock -> textBlock.text())
          .findFirst()
          .orElse("");
  }

  void main() {
      System.out.println(chat("Briefly, help me build a Python web scraper"));
      System.out.println(chat("Briefly, add support for JavaScript-rendered pages"));
      System.out.println(chat("Briefly, add rate limiting and error handling"));
  }
  ```

  ```php PHP
  $client = new Client();
  $messages = [];

  function chat($client, &$messages, $userMessage)
  {
      $messages[] = ['role' => 'user', 'content' => $userMessage];

      $response = $client->beta->messages->create(
          // Juga membatasi ringkasan, jadi sisakan ruang untuk ringkasan yang panjang
          maxTokens: 16000,
          messages: $messages,
          model: Model::CLAUDE_OPUS_5_5,
          betas: ['compact-2026-01-12'],
          contextManagement: [
              'edits' => [
                  [
                      'type' => 'compact_20260112',
                      'trigger' => ['type' => 'input_tokens', 'value' => 100000],
                      'pause_after_compaction' => true
                  ]
              ]
          ]
      );

      // Cari blok compaction, bukan alasan berhenti:
      // stopReason bernilai 'refusal', bukan 'compaction', jika ringkasan diblokir
      $compactionBlock = null;
      foreach ($response->content as $block) {
          if ($block instanceof \Anthropic\Beta\Messages\BetaCompactionBlock) {
              $compactionBlock = $block;
              break;
          }
      }

      // Ganti riwayat hanya jika ringkasan berhasil dibuat
      if ($compactionBlock?->content !== null) {
          // Pertahankan pertukaran sebelumnya + pesan pengguna saat ini (3 pesan),
          // tanpa blok thinking; giliran asisten yang menjadi kosong akan dibuang
          $preserved = array_values(array_filter(array_map(
              fn($message) => $message['role'] === 'assistant'
                  ? array_merge($message, ['content' => array_values(array_filter(
                      $message['content'],
                      fn($block) => !in_array($block->type, ['thinking', 'redacted_thinking'], true)
                  ))])
                  : $message,
              array_slice($messages, -3)
          ), fn($message) => $message['content'] !== []));

          $messagesAfterCompaction = array_merge(
              [['role' => 'assistant', 'content' => [$compactionBlock]]],
              $preserved
          );

          $messages = $messagesAfterCompaction;
      }

      if ($compactionBlock !== null) {
          // Lanjutkan permintaan, dengan riwayat lengkap jika tidak ada ringkasan
          $response = $client->beta->messages->create(
              maxTokens: 16000,
              messages: $messages,
              model: Model::CLAUDE_OPUS_5_5,
              betas: ['compact-2026-01-12'],
              contextManagement: [
                  'edits' => [['type' => 'compact_20260112']]
              ]
          );
      }

      $messages[] = ['role' => 'assistant', 'content' => $response->content];

      foreach ($response->content as $block) {
          if ($block instanceof \Anthropic\Beta\Messages\BetaTextBlock) {
              return $block->text;
          }
      }
      return '';
  }

  echo chat($client, $messages, 'Briefly, help me build a Python web scraper') . "\n";
  echo chat($client, $messages, 'Briefly, add support for JavaScript-rendered pages') . "\n";
  echo chat($client, $messages, 'Briefly, add rate limiting and error handling') . "\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new
  messages = []

  def chat(client, messages, user_message)
    messages << { role: "user", content: user_message }

    response = client.beta.messages.create(
      betas: ["compact-2026-01-12"],
      model: Anthropic::Model::CLAUDE_OPUS_5_5,
      # Juga membatasi ringkasan, jadi sisakan ruang untuk ringkasan yang panjang
      max_tokens: 16000,
      messages: messages,
      context_management: {
        edits: [
          {
            type: "compact_20260112",
            trigger: { type: "input_tokens", value: 100000 },
            pause_after_compaction: true
          }
        ]
      }
    )

    # Cari blok compaction, bukan alasan berhenti:
    # stop_reason bernilai :refusal, bukan :compaction, jika ringkasan diblokir
    compaction_block = response.content.find { |block| block.type == :compaction }

    # Ganti riwayat hanya jika ringkasan berhasil dibuat
    if compaction_block&.content
      # Pertahankan pertukaran sebelumnya + pesan pengguna saat ini (3 pesan),
      # tanpa blok thinking; giliran asisten yang menjadi kosong akan dihapus
      preserved = messages.last(3).map do |message|
        next message unless message[:role] == "assistant"

        message.merge(content: message[:content].reject { |block| %i[thinking redacted_thinking].include?(block.type) })
      end.reject { |message| message[:content].empty? }

      messages_after_compaction = [
        { role: "assistant", content: [compaction_block] }
      ] + preserved

      messages.clear
      messages.concat(messages_after_compaction)
    end

    if compaction_block
      # Lanjutkan permintaan, dengan riwayat lengkap jika tidak ada ringkasan
      response = client.beta.messages.create(
        betas: ["compact-2026-01-12"],
        model: Anthropic::Model::CLAUDE_OPUS_5_5,
        max_tokens: 16000,
        messages: messages,
        context_management: {
          edits: [{ type: "compact_20260112" }]
        }
      )
    end

    messages << { role: "assistant", content: response.content }

    response.content.find { |block| block.type == :text }&.text || ""
  end

  puts chat(client, messages, "Briefly, help me build a Python web scraper")
  puts chat(client, messages, "Briefly, add support for JavaScript-rendered pages")
  puts chat(client, messages, "Briefly, add rate limiting and error handling")
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  async fn chat(
      client: &anthropic::Client,
      messages: &mut Vec<BetaMessageParam>,
      user_message: &str,
  ) -> anthropic::Result<String> {
      messages.push(BetaMessageParam::user(user_message));

      let edit = BetaCompact20260112Edit::new()
          .trigger(BetaInputTokensTrigger::new(100_000))
          .pause_after_compaction(true);
      // max_tokens juga membatasi ringkasan, jadi sisakan ruang untuk ringkasan yang panjang
      let params = MessageCreateParams::new(Model::ClaudeOpus5_5, messages.clone(), 16_000)
          .add_beta(AnthropicBeta::Compact2026_01_12)
          .context_management(BetaContextManagementConfig::new().add_edit(edit));
      let mut response = client.beta().messages().create(&params).await?;

      // Cari blok compaction, bukan alasan berhenti:
      // stop_reason bernilai Refusal, bukan Compaction, jika ringkasan diblokir
      let compaction_block = response.content.iter().find_map(|block| match block {
          BetaContentBlock::Compaction(block) => Some(block.clone()),
          _ => None,
      });

      if let Some(block) = compaction_block {
          // Ganti riwayat hanya jika ringkasan telah dibuat
          if block.content.is_some() {
              // Pertahankan pertukaran sebelumnya + pesan pengguna saat ini (3 pesan)
              // dengan menyertakannya setelah blok compaction, tanpa blok
              // thinking; giliran asisten yang tidak memiliki konten akan dibuang
              let preserved = messages.split_off(messages.len().saturating_sub(3));
              *messages = vec![BetaMessageParam::assistant([BetaContentBlock::from(block)])];
              messages.extend(preserved.into_iter().filter_map(without_thinking));
          }

          // Lanjutkan permintaan, dengan riwayat lengkap jika tidak ada ringkasan
          let edit = BetaCompact20260112Edit::new();
          let params = params
              .messages(messages.clone())
              .context_management(BetaContextManagementConfig::new().add_edit(edit));
          response = client.beta().messages().create(params).await?;
      }
      let text = response.text();

      // Tambahkan respons akhir
      messages.push(response.into());
      Ok(text)
  }

  fn without_thinking(mut message: BetaMessageParam) -> Option<BetaMessageParam> {
      if let BetaMessageParam::Assistant(reply) = &mut message
          && let BetaMessageContentParam::Blocks(blocks) = &mut reply.content
      {
          blocks.retain(|block| {
              !matches!(
                  block,
                  BetaContentBlockParam::Thinking(_) | BetaContentBlockParam::RedactedThinking(_)
              )
          });
          if blocks.is_empty() {
              return None;
          }
      }
      Some(message)
  }

  // Jalankan percakapan panjang
  let mut messages = Vec::new();
  for prompt in [
      "Briefly, help me build a Python web scraper",
      "Briefly, add support for JavaScript-rendered pages",
      "Briefly, add rate limiting and error handling",
  ] {
      println!("{}", chat(&client, &mut messages, prompt).await?);
  }
  // Terus panggil chat() selama percakapan membutuhkannya
  ```
</CodeGroup>

Contoh ini menghapus blok thinking karena Claude menghasilkannya ketika riwayat lengkap masih ada. Pada [model dengan pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#outcomes), blok-blok tersebut gagal dalam [pemeriksaan prefiks](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#prefix-check) begitu ringkasan menggantikan riwayat tersebut. Pemeriksaan yang gagal dapat menyebabkan error 400.

Agar API yang membuang blok-blok tersebut, atur `prefix_mismatch_behavior` (java, php: `prefixMismatchBehavior`; csharp, go: `PrefixMismatchBehavior`) ke `"drop_block"` dalam [pengaturan pengikatan blok thinking](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#preserved-thinking-controls) Anda dan kirim [header beta](https://platform.claude.com/docs/id/api/beta-headers) `thinking-binding-controls-2026-08-01`. Pada Claude Sonnet 5.5 dan Claude Haiku 5.5, ini hanya berfungsi dengan `thinking: {"type": "adaptive"}`. Dengan pengaturan thinking lainnya pada model-model tersebut, hapus blok-blok tersebut sendiri.

## Keterbatasan saat ini

* **Model yang sama untuk peringkasan:** Model yang ditentukan dalam permintaan Anda digunakan untuk peringkasan. Tidak ada opsi untuk menggunakan model yang berbeda (misalnya, yang lebih murah) untuk ringkasan.

* **Compaction mungkin gagal ketika alat didefinisikan:** Ketika permintaan Anda menyertakan `tools`, model terkadang memanggil alat selama langkah peringkasan internal alih-alih menulis ringkasan. Ketika hal ini terjadi, respons berisi blok `compaction` dengan `content: null`. Untuk mencegahnya, atur [`instructions`](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#custom-summarization-instructions) ke prompt yang secara eksplisit memberi tahu model untuk tidak memanggil alat, misalnya:

  ```text wrap
  Summarize the transcript inside <summary></summary> tags. Include relevant information in the summary for continuing the task in the next context window. Do not call any tools while writing this summary; respond with text only.
  ```

  Sebuah [thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads) tidak menerima `instructions`. Untuk thread, lihat [Ketika thread tidak mendapatkan ringkasan](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold#when-a-thread-gets-no-summary).

## Langkah selanjutnya

<CardGroup cols={3}>
  <Card title="Pengeditan konteks" icon="edit" href="https://platform.claude.com/docs/id/build-with-claude/context-editing">
    Kelola konteks percakapan secara otomatis seiring pertumbuhannya dengan pengeditan konteks.
  </Card>

  <Card title="Jendela konteks" icon="arrows-left-right" href="https://platform.claude.com/docs/id/build-with-claude/context-windows">
    Pelajari tentang ukuran jendela konteks dan strategi pengelolaannya.
  </Card>

  <Card title="Resep compaction memori sesi (Claude Cookbook)" icon="book" href="https://platform.claude.com/cookbook/misc-session-memory-compaction">
    Jelajahi implementasi praktis yang mengelola percakapan berjalan lama dengan compaction memori sesi instan menggunakan threading latar belakang dan caching prompt.
  </Card>
</CardGroup>

## Ketersediaan

Compaction ambang batas dalam versi beta di model tertentu dan layak untuk retensi data nol.

### Dukungan API

#### [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages)

* Ketersediaan: Tersedia
* Penggunaan: Aktifkan dengan edit `compact_20260112` di `context_management.edits`. Compaction dimulai saat token input mencapai pemicu, 150.000 secara default dan minimal 50.000.

| Status | Platform cloud | Model |
| ----- | ----- | ----- |
| Beta | Claude API | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/id/models/mythos-5/overview), Claude Mythos Preview, [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview), [Claude Opus 4.7](https://platform.claude.com/docs/id/models/opus-4-7/overview), [Claude Opus 4.6](https://platform.claude.com/docs/id/models/opus-4-6/overview), [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/sonnet-4-6/overview) |
| Beta | [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy) | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview), [Claude Opus 4.7](https://platform.claude.com/docs/id/models/opus-4-7/overview), [Claude Opus 4.6](https://platform.claude.com/docs/id/models/opus-4-6/overview), [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/sonnet-4-6/overview) |
| Beta | [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws) | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview), [Claude Opus 4.7](https://platform.claude.com/docs/id/models/opus-4-7/overview), [Claude Opus 4.6](https://platform.claude.com/docs/id/models/opus-4-6/overview), [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/sonnet-4-6/overview) |
| Beta | [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry) | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/id/models/mythos-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview), [Claude Opus 4.7](https://platform.claude.com/docs/id/models/opus-4-7/overview), [Claude Opus 4.6](https://platform.claude.com/docs/id/models/opus-4-6/overview), [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/sonnet-4-6/overview) |
| Beta | [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry) | [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview) |
| Beta | [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed) | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/id/models/mythos-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview), [Claude Opus 4.7](https://platform.claude.com/docs/id/models/opus-4-7/overview), [Claude Opus 4.6](https://platform.claude.com/docs/id/models/opus-4-6/overview), [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/sonnet-4-6/overview) |
| Beta | [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock) | [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/id/models/mythos-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview), [Claude Opus 4.7](https://platform.claude.com/docs/id/models/opus-4-7/overview) |

#### [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)

* Ketersediaan: Selalu aktif
* Penggunaan: Melakukan compaction pada riwayat percakapan sesi agar muat dalam jendela konteks, dan setiap compaction memancarkan event `agent.thread_context_compacted`.

| Status | Platform cloud | Model |
| ----- | ----- | ----- |
| Beta | Claude API | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/id/models/mythos-5/overview), Claude Mythos Preview, [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview), [Claude Haiku 4.5](https://platform.claude.com/docs/id/models/haiku-4-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview), [Claude Opus 4.7](https://platform.claude.com/docs/id/models/opus-4-7/overview), [Claude Opus 4.6](https://platform.claude.com/docs/id/models/opus-4-6/overview), [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/sonnet-4-6/overview) |
| Beta | [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws) | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview), [Claude Haiku 4.5](https://platform.claude.com/docs/id/models/haiku-4-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview), [Claude Opus 4.7](https://platform.claude.com/docs/id/models/opus-4-7/overview), [Claude Opus 4.6](https://platform.claude.com/docs/id/models/opus-4-6/overview), [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/sonnet-4-6/overview) |
| Beta | [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed) | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/id/models/mythos-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview), [Claude Haiku 4.5](https://platform.claude.com/docs/id/models/haiku-4-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview), [Claude Opus 4.7](https://platform.claude.com/docs/id/models/opus-4-7/overview), [Claude Opus 4.6](https://platform.claude.com/docs/id/models/opus-4-6/overview), [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/sonnet-4-6/overview) |

### Header beta yang diperlukan

[Ikhtisar header beta](https://platform.claude.com/docs/id/api/beta-headers)

Header beta memungkinkan Anda mengakses fitur eksperimental dan kemampuan model baru sebelum menjadi bagian dari API standar.

| Header | API |
| ----- | ----- |
| `compact-2026-01-12` | [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) |

### Penanganan data

[Ikhtisar penanganan data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility)

| Item | Retensi data nol | HIPAA |
| ----- | ----- | ----- |
| Status | Layak (pembatasan berlaku untuk [Model yang dicakup](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)) | Tidak layak |
| Detail | Hasil compaction sisi server dikembalikan dan dikirim bolak-balik secara stateless melalui respons API. | — |

Endpoint yang berlaku:

* `/v1/messages` dengan `context_management`
