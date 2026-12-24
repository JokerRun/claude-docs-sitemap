---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs/format-api-responses
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: fc277261983bbefcfed5da7edaffb86fed3c5a5fef390f65a8f7a408340e852a
---

---
title: Memformat respons API dengan output terstruktur
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs/format-api-responses
description: Hasilkan badan respons siap-API dalam JSON yang sesuai dengan skema.
featureMetadata:
  status: stable
  zdr:
    eligibility: qualified
    note: "Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Prompt Anda dan output Claude tidak disimpan. Hanya JSON schema yang di-cache, hingga 24 jam sejak terakhir digunakan. Ini juga mencakup penggunaan alat ketat (`strict: true` pada alat), yang menggunakan pipeline grammar yang sama."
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

[Output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) membuat respons Claude mengikuti skema JSON yang Anda kirimkan bersama permintaan. Gunakan fitur ini ketika jawaban Claude memerlukan format respons API.

## Menghasilkan respons siap-API

Permintaan ini meminta badan respons dengan bidang `status`, `data`, `errors`, dan `metadata`:

<CodeGroup>
  <CodeGroupItem>
    Permintaan ini mengirimkan token akses dari [masuk melalui CLI](https://platform.claude.com/docs/id/manage-claude/authentication#sign-in-with-the-cli) Anda. Sebuah workload, seperti job CI, menggunakan token dari [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#authenticate-from-your-workload) sebagai gantinya. Jika Anda memiliki kunci API pengembang, [kirimkan kunci tersebut sebagai pengganti token](https://platform.claude.com/docs/id/manage-claude/api-keys#run-the-docs-samples-with-a-key).

    ```bash cURL
    curl https://api.anthropic.com/v1/messages \
      -H "content-type: application/json" \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -d '{
        "model": "claude-opus-5-6",
        "max_tokens": 1024,
        "messages": [
          {
            "role": "user",
            "content": "Write an API response: request req_2abc3def has an invalid email."
          }
        ],
        "output_config": {
          "format": {
            "type": "json_schema",
            "schema": {
              "type": "object",
              "properties": {
                "status": {"type": "string"},
                "data": {
                  "type": "object",
                  "properties": {"message": {"type": "string"}},
                  "required": ["message"],
                  "additionalProperties": false
                },
                "errors": {
                  "type": "array",
                  "items": {
                    "type": "object",
                    "properties": {
                      "code": {"type": "string"},
                      "detail": {"type": "string"}
                    },
                    "required": ["code", "detail"],
                    "additionalProperties": false
                  }
                },
                "metadata": {
                  "type": "object",
                  "properties": {"request_id": {"type": "string"}},
                  "required": ["request_id"],
                  "additionalProperties": false
                }
              },
              "required": ["status", "data", "metadata"],
              "additionalProperties": false
            }
          }
        }
      }'
    ```
  </CodeGroupItem>

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 1024
  output_config:
    format:
      type: json_schema
      schema:
        type: object
        properties:
          status:
            type: string
          data:
            type: object
            properties:
              message:
                type: string
            required:
              - message
            additionalProperties: false
          errors:
            type: array
            items:
              type: object
              properties:
                code:
                  type: string
                detail:
                  type: string
              required:
                - code
                - detail
              additionalProperties: false
          metadata:
            type: object
            properties:
              request_id:
                type: string
            required:
              - request_id
            additionalProperties: false
        required:
          - status
          - data
          - metadata
        additionalProperties: false
  messages:
    - role: user
      content: "Write an API response: request req_2abc3def has an invalid email."
  YAML
  ```

  ```python Python
  from pydantic import BaseModel

  client = Anthropic()


  class Payload(BaseModel):
      message: str


  class APIError(BaseModel):
      code: str
      detail: str


  class Metadata(BaseModel):
      request_id: str


  class APIResponse(BaseModel):
      status: str
      data: Payload
      errors: list[APIError] | None = None
      metadata: Metadata


  response = client.messages.parse(
      model="claude-opus-5-6",
      max_tokens=1024,
      output_format=APIResponse,
      messages=[
          {
              "role": "user",
              "content": "Write an API response: request req_2abc3def has an invalid email.",
          }
      ],
  )

  print(response.parsed_output)
  ```

  ```typescript TypeScript
  import { z } from "zod";
  import { zodOutputFormat } from "@anthropic-ai/sdk/helpers/zod";

  const client = new Anthropic();

  const APIResponseSchema = z.object({
    status: z.string(),
    data: z.object({ message: z.string() }),
    errors: z.array(z.object({ code: z.string(), detail: z.string() })).optional(),
    metadata: z.object({ request_id: z.string() })
  });

  const response = await client.messages.parse({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    output_config: { format: zodOutputFormat(APIResponseSchema) },
    messages: [
      {
        role: "user",
        content: "Write an API response: request req_2abc3def has an invalid email."
      }
    ]
  });

  console.log(response.parsed_output);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages =
      [
          new UserMessageParam
          {
              Content = "Write an API response: request req_2abc3def has an invalid email.",
          },
      ],
      OutputConfig = new OutputConfig
      {
          Format = new JsonOutputFormat
          {
              Schema = new Dictionary<string, JsonElement>
              {
                  ["type"] = JsonSerializer.SerializeToElement("object"),
                  ["properties"] = JsonSerializer.SerializeToElement(new
                  {
                      status = new { type = "string" },
                      data = new
                      {
                          type = "object",
                          properties = new { message = new { type = "string" } },
                          required = new[] { "message" },
                          additionalProperties = false,
                      },
                      errors = new
                      {
                          type = "array",
                          items = new
                          {
                              type = "object",
                              properties = new
                              {
                                  code = new { type = "string" },
                                  detail = new { type = "string" },
                              },
                              required = new[] { "code", "detail" },
                              additionalProperties = false,
                          },
                      },
                      metadata = new
                      {
                          type = "object",
                          properties = new { request_id = new { type = "string" } },
                          required = new[] { "request_id" },
                          additionalProperties = false,
                      },
                  }),
                  ["required"] = JsonSerializer.SerializeToElement(new[] { "status", "data", "metadata" }),
                  ["additionalProperties"] = JsonSerializer.SerializeToElement(false),
              },
          },
      },
  };

  var message = await client.Messages.Create(parameters);
  Console.WriteLine(message);
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	OutputConfig: anthropic.OutputConfigParam{
  		Format: anthropic.JSONOutputFormatParam{
  			Schema: map[string]any{
  				"type":                 "object",
  				"additionalProperties": false,
  				"properties": map[string]any{
  					"status": map[string]any{
  						"type": "string",
  					},
  					"data": map[string]any{
  						"type":                 "object",
  						"additionalProperties": false,
  						"properties": map[string]any{
  							"message": map[string]any{"type": "string"},
  						},
  						"required": []string{"message"},
  					},
  					"errors": map[string]any{
  						"type": "array",
  						"items": map[string]any{
  							"type":                 "object",
  							"additionalProperties": false,
  							"properties": map[string]any{
  								"code":   map[string]any{"type": "string"},
  								"detail": map[string]any{"type": "string"},
  							},
  							"required": []string{"code", "detail"},
  						},
  					},
  					"metadata": map[string]any{
  						"type":                 "object",
  						"additionalProperties": false,
  						"properties": map[string]any{
  							"request_id": map[string]any{"type": "string"},
  						},
  						"required": []string{"request_id"},
  					},
  				},
  				"required": []string{"status", "data", "metadata"},
  			},
  		},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(
  			"Write an API response: request req_2abc3def has an invalid email.",
  		)),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  for _, block := range response.Content {
  	switch variant := block.AsAny().(type) {
  	case anthropic.TextBlock:
  		fmt.Println(variant.Text)
  	}
  }
  ```

  ```java Java
  import com.fasterxml.jackson.annotation.JsonProperty;

  static class Payload {
      @JsonProperty("message")
      public String message;
  }

  static class APIError {
      @JsonProperty("code")
      public String code;

      @JsonProperty("detail")
      public String detail;
  }

  static class Metadata {
      @JsonProperty("request_id")
      public String requestId;
  }

  static class APIResponse {
      @JsonProperty("status")
      public String status;

      @JsonProperty("data")
      public Payload data;

      @JsonProperty("errors")
      public List<APIError> errors;

      @JsonProperty("metadata")
      public Metadata metadata;
  }

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      StructuredMessageCreateParams<APIResponse> params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024L)
          .outputConfig(APIResponse.class)
          .addUserMessage("Write an API response: request req_2abc3def has an invalid email.")
          .build();

      StructuredMessage<APIResponse> response = client.messages().create(params);
      APIResponse result = response.content().stream()
          .flatMap(block -> block.text().stream())
          .findFirst().orElseThrow().text();
      IO.println(result.status + ": " + result.data.message);
  }
  ```

  ```php PHP
  use Anthropic\Lib\Attributes\Constrained;
  use Anthropic\Lib\Concerns\StructuredOutputModelTrait;
  use Anthropic\Lib\Contracts\StructuredOutputModel;

  $client = new Client();

  class Payload implements StructuredOutputModel
  {
      use StructuredOutputModelTrait;

      public string $message;
  }

  class APIError implements StructuredOutputModel
  {
      use StructuredOutputModelTrait;

      public string $code;
      public string $detail;
  }

  class Metadata implements StructuredOutputModel
  {
      use StructuredOutputModelTrait;

      public string $request_id;
  }

  class APIResponse implements StructuredOutputModel
  {
      use StructuredOutputModelTrait;

      public string $status;
      public Payload $data;
      #[Constrained(itemClass: APIError::class)]
      public ?array $errors;
      public Metadata $metadata;
  }

  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [
          [
              'role' => 'user',
              'content' => 'Write an API response: request req_2abc3def has an invalid email.',
          ],
      ],
      model: 'claude-opus-5-6',
      outputConfig: ['format' => APIResponse::class],
  );

  $result = $message->parsedOutput();
  if ($result instanceof APIResponse) {
      echo "{$result->status}: {$result->data->message}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  class Payload < Anthropic::BaseModel
    required :message, String
  end

  class APIError < Anthropic::BaseModel
    required :code, String
    required :detail, String
  end

  class Metadata < Anthropic::BaseModel
    required :request_id, String
  end

  class APIResponse < Anthropic::BaseModel
    required :status, String
    required :data, Payload
    optional :errors, Anthropic::ArrayOf[APIError]
    required :metadata, Metadata
  end

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    output_config: { format: APIResponse },
    messages: [
      { role: "user", content: "Write an API response: request req_2abc3def has an invalid email." }
    ]
  )
  puts message.parsed_output
  ```

  ```rust Rust
  // cargo add anthropic schemars serde --features anthropic/schemars,serde/derive
  #[derive(Debug, Deserialize, JsonSchema)]
  struct Payload {
      message: String,
  }

  #[derive(Debug, Deserialize, JsonSchema)]
  struct ApiError {
      code: String,
      detail: String,
  }

  #[derive(Debug, Deserialize, JsonSchema)]
  struct Metadata {
      request_id: String,
  }

  #[derive(Debug, Deserialize, JsonSchema)]
  struct ApiResponse {
      status: String,
      data: Payload,
      errors: Option<Vec<ApiError>>,
      metadata: Metadata,
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let question =
          MessageParam::user("Write an API response: request req_2abc3def has an invalid email.");
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(1024)
          .messages([question])
          .build();
      let response = client.messages().parse::<ApiResponse>(params).await?;
      println!("{:#?}", response.parsed_output?);
      Ok(())
  }
  ```
</CodeGroup>

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Aturan skema output terstruktur" icon="check" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules">
    Fitur JSON Schema yang didukung, urutan properti, batas kompleksitas, dan kompilasi skema.
  </Card>

  <Card title="Pemecahan masalah output terstruktur" icon="wrench" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting">
    Perbaiki JSON yang terpotong, kesalahan skema, dan nilai yang tidak terduga.
  </Card>
</CardGroup>
