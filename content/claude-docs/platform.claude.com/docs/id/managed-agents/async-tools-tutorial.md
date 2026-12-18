---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/async-tools-tutorial
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: d28c18e8be1361bde27be18c6fca76f687d534962e37bd521843a3550f645729
---

---
title: Membangun klien untuk alat asinkron
url: https://platform.claude.com/docs/id/managed-agents/async-tools-tutorial
description: Tulis program lengkap yang menjalankan alat kustom yang lambat di latar belakang dan mengirim pesan ke agen selama alat tersebut berjalan.
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

Misalkan Anda meminta agen rilis Anda untuk melakukan deploy, lalu teringat bahwa catatan rilis harus segera diserahkan. Anda menginginkan drafnya sekarang, bukan setelah deploy selesai.

Dalam tutorial ini, Anda akan membangun klien yang mendapatkan keduanya dari satu sesi dengan [alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools). Anda akan mempelajari cara menjalankan alat kustom di latar belakang, mengirim pesan selama alat tersebut berjalan, dan mengetahui kapan giliran telah berakhir. Tutorial ini memakan waktu sekitar 10 menit.

## Sebelum Anda mulai

Anda memerlukan hal-hal berikut:

* [Versi terbaru SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview#latest-versions)
* Kredensial yang dapat ditemukan SDK, seperti kredensial dari proses [masuk melalui CLI](https://platform.claude.com/docs/id/manage-claude/authentication#sign-in-with-the-cli) Anda
* Sebuah [lingkungan agen](https://platform.claude.com/docs/id/managed-agents/environments)

## Membuat agen

Buat agen dengan satu [alat kustom](https://platform.claude.com/docs/id/managed-agents/tools#custom-tools), `deploy`. Alat asinkron tidak memerlukan perubahan apa pun pada definisi alat:

<CodeGroup defaultLanguage="CLI">
  <CodeGroupItem>
    Permintaan ini mengirimkan token akses dari proses [masuk melalui CLI](https://platform.claude.com/docs/id/manage-claude/authentication#sign-in-with-the-cli) Anda. Sebuah workload, seperti job CI, menggunakan token dari [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#authenticate-from-your-workload) sebagai gantinya. Jika Anda memiliki kunci API pengembang, [kirimkan kunci tersebut sebagai pengganti token](https://platform.claude.com/docs/id/manage-claude/api-keys#run-the-docs-samples-with-a-key).

    ```bash cURL
    curl -fsSL https://api.anthropic.com/v1/agents \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -H "anthropic-beta: managed-agents-2026-04-01" \
      -H "content-type: application/json" \
      -d '{
        "name": "Release Agent",
        "model": "claude-opus-5-5",
        "tools": [
          {
            "type": "custom",
            "name": "deploy",
            "description": "Deploy a Git branch to staging",
            "input_schema": {
              "type": "object",
              "properties": {
                "branch": {"type": "string", "description": "Branch name"}
              },
              "required": ["branch"]
            }
          }
        ]
      }'
    ```
  </CodeGroupItem>

  <CodeGroupItem>
    ```bash CLI
    ant apply agent.md
    ```

    <File filename="agent.md">
      ```markdown
      ---
      name: Release Agent
      model: claude-opus-5-5
      tools:
        - type: custom
          name: deploy
          description: Deploy a Git branch to staging
          input_schema:
            type: object
            properties:
              branch:
                type: string
                description: Branch name
            required:
              - branch
      ---
      ```
    </File>

    ID agen ada di `claude-lock.json`.
  </CodeGroupItem>

  ```python Python
  from anthropic import Anthropic

  client = Anthropic()

  agent = client.beta.agents.create(
      name="Release Agent",
      model="claude-opus-5-5",
      tools=[
          {
              "type": "custom",
              "name": "deploy",
              "description": "Deploy a Git branch to staging",
              "input_schema": {
                  "type": "object",
                  "properties": {
                      "branch": {"type": "string", "description": "Branch name"},
                  },
                  "required": ["branch"],
              },
          },
      ],
  )
  print(agent.id)
  ```

  ```typescript TypeScript
  import Anthropic from "@anthropic-ai/sdk";

  const client = new Anthropic();

  const agent = await client.beta.agents.create({
    name: "Release Agent",
    model: "claude-opus-5-5",
    tools: [
      {
        type: "custom",
        name: "deploy",
        description: "Deploy a Git branch to staging",
        input_schema: {
          type: "object",
          properties: { branch: { type: "string", description: "Branch name" } },
          required: ["branch"]
        }
      }
    ]
  });
  console.log(agent.id);
  ```

  ```csharp C#
  using System.Text.Json;
  using Anthropic;
  using Anthropic.Models.Beta.Agents;

  var client = new AnthropicClient();

  var agent = await client.Beta.Agents.Create(new()
  {
      Name = "Release Agent",
      Model = BetaManagedAgentsModel.ClaudeOpus5_5,
      Tools =
      [
          new BetaManagedAgentsCustomToolParams
          {
              Name = "deploy",
              Description = "Deploy a Git branch to staging",
              InputSchema = new()
              {
                  Properties = new Dictionary<string, JsonElement>
                  {
                      ["branch"] = JsonSerializer.SerializeToElement(
                          new { type = "string", description = "Branch name" }
                      ),
                  },
                  Required = ["branch"],
              },
          },
      ],
  });
  Console.WriteLine(agent.ID);
  ```

  ```go Go
  package main

  import (
  	"context"
  	"fmt"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  )

  func main() {
  	client := anthropic.NewClient()
  	ctx := context.Background()

  	agent, err := client.Beta.Agents.New(ctx, anthropic.BetaAgentNewParams{
  		Name: "Release Agent",
  		Model: anthropic.BetaManagedAgentsModelConfigParams{
  			ID: anthropic.BetaManagedAgentsModelClaudeOpus5_5,
  		},
  		Tools: []anthropic.BetaAgentNewParamsToolUnion{{
  			OfCustom: &anthropic.BetaManagedAgentsCustomToolParams{
  				Name:        "deploy",
  				Description: "Deploy a Git branch to staging",
  				InputSchema: anthropic.BetaManagedAgentsCustomToolInputSchemaParam{
  					Properties: map[string]any{
  						"branch": map[string]any{
  							"type":        "string",
  							"description": "Branch name",
  						},
  					},
  					Required: []string{"branch"},
  				},
  			},
  		}},
  	})
  	if err != nil {
  		panic(err)
  	}
  	fmt.Println(agent.ID)
  }
  ```

  ```java Java
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.core.JsonValue;
  import com.anthropic.models.beta.agents.*;
  import java.util.Map;

  void main() {
      var client = AnthropicOkHttpClient.fromEnv();

      var agent = client.beta().agents().create(AgentCreateParams.builder()
          .name("Release Agent")
          .model(BetaManagedAgentsModel.CLAUDE_OPUS_5_5)
          .addTool(BetaManagedAgentsCustomToolParams.builder()
              .name("deploy")
              .description("Deploy a Git branch to staging")
              .inputSchema(BetaManagedAgentsCustomToolInputSchema.builder()
                  .properties(BetaManagedAgentsCustomToolInputSchema.Properties.builder()
                      .putAdditionalProperty("branch", JsonValue.from(Map.of(
                          "type", "string",
                          "description", "Branch name")))
                      .build())
                  .addRequired("branch")
                  .build())
              .build())
          .build());
      IO.println(agent.id());
  }
  ```

  ```php PHP
  use Anthropic\Beta\Agents\BetaManagedAgentsCustomToolInputSchema;
  use Anthropic\Beta\Agents\BetaManagedAgentsCustomToolParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsModel;
  use Anthropic\Client;

  require_once __DIR__ . '/vendor/autoload.php';

  $client = new Client();

  $agent = $client->beta->agents->create(
      name: 'Release Agent',
      model: BetaManagedAgentsModel::CLAUDE_OPUS_5_5,
      tools: [
          BetaManagedAgentsCustomToolParams::with(
              name: 'deploy',
              description: 'Deploy a Git branch to staging',
              inputSchema: BetaManagedAgentsCustomToolInputSchema::with(
                  properties: ['branch' => ['type' => 'string', 'description' => 'Branch name']],
                  required: ['branch'],
              ),
          ),
      ],
  );
  echo $agent->id, PHP_EOL;
  ```

  ```ruby Ruby
  require "anthropic"

  client = Anthropic::Client.new

  agent = client.beta.agents.create(
    name: "Release Agent",
    model: Anthropic::Beta::BetaManagedAgentsModel::CLAUDE_OPUS_5_5,
    tools: [
      {
        type: :custom,
        name: "deploy",
        description: "Deploy a Git branch to staging",
        input_schema: {
          type: :object,
          properties: { branch: { type: "string", description: "Branch name" } },
          required: ["branch"]
        }
      }
    ]
  )
  puts agent.id
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::agents::{
          AgentCreateParams, BetaManagedAgentsCustomToolInputSchema,
          BetaManagedAgentsCustomToolParams, BetaManagedAgentsModel,
      },
  };
  use serde_json::json;

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let schema = BetaManagedAgentsCustomToolInputSchema::try_from(json!({
          "type": "object",
          "properties": {
              "branch": { "type": "string", "description": "Branch name" },
          },
          "required": ["branch"],
      }))?;
      let deploy = BetaManagedAgentsCustomToolParams::builder()
          .name("deploy")
          .description("Deploy a Git branch to staging")
          .input_schema(schema)
          .build();
      let params = AgentCreateParams::builder()
          .name("Release Agent")
          .model(BetaManagedAgentsModel::ClaudeOpus5_5)
          .add_tool(deploy)
          .build();
      let agent = client.beta().agents().create(params).await?;
      println!("{}", agent.id);
      Ok(())
  }
  ```
</CodeGroup>

Simpan ID agen, yang diawali dengan `agent_`.

## Membuat sesi

Buat sesi untuk agen tersebut, seperti yang ditunjukkan di [Mengaktifkan alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools-run#turn-on-async-tools). Simpan ID sesi, yang diawali dengan `sesn_`. Jika permintaan mengembalikan error 400, lihat [error saat membuat sesi](https://platform.claude.com/docs/id/managed-agents/async-tools-errors#while-you-create-a-session).

## Menyiapkan program

Bagian ini dan dua bagian berikutnya masing-masing menambahkan satu bagian dari sebuah program tunggal. Letakkan bagian-bagian untuk bahasa Anda secara berurutan dalam satu file baru. Program tidak mencetak apa pun sampai Anda menambahkan bagian terakhir.

Bagian pertama membuat klien dan mendefinisikan pengganti sementara untuk kode deployment Anda, yang tidur selama 2 detik. Ganti `sesn_...` dengan ID sesi Anda:

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Alur kerja ini memerlukan logika yang lebih banyak daripada satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Alur kerja ini memerlukan logika yang lebih banyak daripada satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  import threading
  import time

  from anthropic import Anthropic

  client = Anthropic()

  session_id = "sesn_..."


  def run_deploy(tool_input: dict[str, object]) -> str:
      time.sleep(2)
      if "branch" not in tool_input:
          raise ValueError("branch is required")
      return "Deployed to staging."
  ```

  ```typescript TypeScript
  import Anthropic from "@anthropic-ai/sdk";

  const client = new Anthropic();

  const sessionId = "sesn_...";

  async function runDeploy(input: Record<string, unknown>): Promise<string> {
    await new Promise((resolve) => setTimeout(resolve, 2000));
    if (!("branch" in input)) {
      throw new Error("branch is required");
    }
    return "Deployed to staging.";
  }
  ```

  ```csharp C#
  using System.Text.Json;
  using Anthropic;
  using Anthropic.Models.Beta.Sessions.Events;

  var client = new AnthropicClient();

  var sessionId = "sesn_...";

  static async Task<string> RunDeploy(IReadOnlyDictionary<string, JsonElement> input)
  {
      await Task.Delay(TimeSpan.FromSeconds(2));
      return input.ContainsKey("branch")
          ? "Deployed to staging."
          : throw new ArgumentException("branch is required");
  }
  ```

  ```go Go
  package main

  import (
  	"context"
  	"errors"
  	"fmt"
  	"log"
  	"sync"
  	"time"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  )

  func runDeploy(input map[string]any) (string, error) {
  	time.Sleep(2 * time.Second)
  	if _, ok := input["branch"]; !ok {
  		return "", errors.New("branch is required")
  	}
  	return "Deployed to staging.", nil
  }

  func main() {
  	ctx := context.Background()
  	client := anthropic.NewClient()

  	sessionID := "sesn_..."
  ```

  ```java Java
  import com.anthropic.client.AnthropicClient;
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.models.beta.sessions.events.BetaManagedAgentsAgentCustomToolUseEvent;
  import com.anthropic.models.beta.sessions.events.BetaManagedAgentsUserCustomToolResultEventParams;
  import com.anthropic.models.beta.sessions.events.BetaManagedAgentsUserMessageEventParams;
  import com.anthropic.models.beta.sessions.events.EventSendParams;

  final AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  final String sessionId = "sesn_...";

  String runDeploy(BetaManagedAgentsAgentCustomToolUseEvent.Input input) throws InterruptedException {
      Thread.sleep(Duration.ofSeconds(2));
      if (!input._additionalProperties().containsKey("branch")) {
          throw new IllegalArgumentException("branch is required");
      }
      return "Deployed to staging.";
  }
  ```

  ```php PHP
  // Awali file dengan tag pembuka PHP
  use Anthropic\Beta\Sessions\Events\ManagedAgentsTextBlock;
  use Anthropic\Beta\Sessions\Events\ManagedAgentsUserCustomToolResultEventParams;
  use Anthropic\Beta\Sessions\Events\ManagedAgentsUserMessageEventParams;
  use Anthropic\Client;

  require_once __DIR__ . '/vendor/autoload.php';

  $client = new Client();

  $sessionId = 'sesn_...';

  $runDeploy = function (mixed $input): string {
      sleep(2);
      if (!is_array($input) || !array_key_exists('branch', $input)) {
          throw new \InvalidArgumentException('branch is required');
      }
      return 'Deployed to staging.';
  };
  ```

  ```ruby Ruby
  require "anthropic"

  client = Anthropic::Client.new

  session_id = "sesn_..."

  run_deploy = lambda do |input|
    sleep 2
    raise ArgumentError, "branch is required" unless input.key?(:branch)
    "Deployed to staging."
  end
  ```

  ```rust Rust
  use std::time::Duration;

  use anthropic::{
      Client,
      types::beta::sessions::events::{
          BetaManagedAgentsAgentCustomToolUseEvent,
          BetaManagedAgentsAgentMessageContentBlock as Block, BetaManagedAgentsEventParams,
          BetaManagedAgentsSessionStatusIdleEventStopReason as StopReason,
          BetaManagedAgentsStreamSessionEvents as Event,
          BetaManagedAgentsUserCustomToolResultEventParams, EventSendParams,
      },
  };
  use serde_json::Value;

  const SESSION_ID: &str = "sesn_...";

  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      let client = Client::from_env()?;
      serve(&client).await
  }

  async fn run_deploy(input: &Value) -> anyhow::Result<&'static str> {
      tokio::time::sleep(Duration::from_secs(2)).await;
      anyhow::ensure!(input.get("branch").is_some(), "branch is required");
      Ok("Deployed to staging.")
  }
  ```
</CodeGroup>

## Menjalankan alat dan mengirim hasilnya

Selanjutnya, tambahkan kode yang mengirim pesan dan kode yang menjalankan alat. Jika deploy gagal, program mengirim hasil error, karena sebuah panggilan tetap terbuka sampai panggilan tersebut memiliki hasil:

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Alur kerja ini memerlukan logika yang lebih banyak daripada satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Alur kerja ini memerlukan logika yang lebih banyak daripada satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  def send_message(text: str) -> None:
      client.beta.sessions.events.send(
          session_id,
          events=[{"type": "user.message", "content": [{"type": "text", "text": text}]}],
      )


  def deploy(call_id: str, tool_input: dict[str, object]) -> None:
      try:
          text, is_error = run_deploy(tool_input), False  # Your own code
      except Exception as error:
          text, is_error = f"Deploy failed: {error}", True
      client.beta.sessions.events.send(
          session_id,
          events=[
              {
                  "type": "user.custom_tool_result",
                  "custom_tool_use_id": call_id,
                  "content": [{"type": "text", "text": text}],
                  "is_error": is_error,
              },
          ],
      )
  ```

  ```typescript TypeScript
  async function sendMessage(text: string): Promise<void> {
    await client.beta.sessions.events.send(sessionId, {
      events: [{ type: "user.message", content: [{ type: "text", text }] }]
    });
  }

  async function deploy(callId: string, input: Record<string, unknown>): Promise<void> {
    let text: string;
    let isError = false;
    try {
      text = await runDeploy(input); // Your own code
    } catch (error) {
      text = `Deploy failed: ${error instanceof Error ? error.message : error}`;
      isError = true;
    }
    await client.beta.sessions.events.send(sessionId, {
      events: [
        {
          type: "user.custom_tool_result",
          custom_tool_use_id: callId,
          content: [{ type: "text", text }],
          is_error: isError
        }
      ]
    });
  }
  ```

  ```csharp C#
  Task SendMessage(string text) => client.Beta.Sessions.Events.Send(sessionId, new()
  {
      Events =
      [
          new BetaManagedAgentsUserMessageEventParams
          {
              Content = [new BetaManagedAgentsTextBlock { Text = text }],
          },
      ],
  });

  async Task Deploy(string callId, IReadOnlyDictionary<string, JsonElement> input)
  {
      var (text, isError) = ("", false);
      try
      {
          text = await RunDeploy(input);  // Your own code
      }
      catch (Exception error)
      {
          (text, isError) = ($"Deploy failed: {error.Message}", true);
      }
      try
      {
          await client.Beta.Sessions.Events.Send(sessionId, new()
          {
              Events =
              [
                  new BetaManagedAgentsUserCustomToolResultEventParams
                  {
                      CustomToolUseID = callId,
                      Content = [new BetaManagedAgentsTextBlock { Text = text }],
                      IsError = isError,
                  },
              ],
          });
      }
      catch (Exception error)
      {
          Console.Error.WriteLine(error);
      }
  }
  ```

  ```go Go
  send := func(event anthropic.BetaManagedAgentsEventParamsUnion) error {
  	_, err := client.Beta.Sessions.Events.Send(ctx, sessionID, anthropic.BetaSessionEventSendParams{
  		Events: []anthropic.BetaManagedAgentsEventParamsUnion{event},
  	})
  	return err
  }
  sendMessage := func(text string) {
  	if err := send(anthropic.BetaManagedAgentsEventParamsUnion{
  		OfUserMessage: &anthropic.BetaManagedAgentsUserMessageEventParams{
  			Content: []anthropic.BetaManagedAgentsUserMessageEventParamsContentUnion{{
  				OfText: &anthropic.BetaManagedAgentsTextBlockParam{Text: text},
  			}},
  		},
  	}); err != nil {
  		panic(err)
  	}
  }
  deploy := func(callID string, input map[string]any) {
  	text, deployErr := runDeploy(input) // Your own code
  	if deployErr != nil {
  		text = "Deploy failed: " + deployErr.Error()
  	}
  	if err := send(anthropic.BetaManagedAgentsEventParamsUnion{
  		OfUserCustomToolResult: &anthropic.BetaManagedAgentsUserCustomToolResultEventParams{
  			CustomToolUseID: callID,
  			Content: []anthropic.BetaManagedAgentsUserCustomToolResultEventParamsContentUnion{{
  				OfText: &anthropic.BetaManagedAgentsTextBlockParam{Text: text},
  			}},
  			IsError: anthropic.Bool(deployErr != nil),
  		},
  	}); err != nil {
  		log.Print(err)
  	}
  }
  ```

  ```java Java
  void sendMessage(String text) {
      client.beta().sessions().events().send(
          sessionId,
          EventSendParams.builder()
              .addEvent(BetaManagedAgentsUserMessageEventParams.builder()
                  .addTextContent(text)
                  .build())
              .build());
  }

  void deploy(String callId, BetaManagedAgentsAgentCustomToolUseEvent.Input input) {
      var result = BetaManagedAgentsUserCustomToolResultEventParams.builder()
          .customToolUseId(callId);
      try {
          var output = runDeploy(input);  // Your own code
          result.addTextContent(output)
              .isError(false);
      } catch (Exception error) {
          result.addTextContent("Deploy failed: " + error.getMessage())
              .isError(true);
      }
      client.beta().sessions().events().send(
          sessionId,
          EventSendParams.builder()
              .addEvent(result.build())
              .build());
  }
  ```

  ```php PHP
  // PHP tidak punya thread bawaan, jadi setiap panggilan menjalankan ulang skrip baris perintah ini
  // dalam prosesnya sendiri. Letakkan blok ini di atas kode apa pun yang membuat resource API.
  if (isset($argv[3])) {
      [, $sessionId, $callId, $input] = $argv;
      try {
          [$text, $isError] = [$runDeploy(json_decode($input, true)), false]; // Your own code
      } catch (\Throwable $error) {
          [$text, $isError] = ["Deploy failed: {$error->getMessage()}", true];
      }
      $client->beta->sessions->events->send($sessionId, events: [
          ManagedAgentsUserCustomToolResultEventParams::with(
              customToolUseID: $callId,
              content: [ManagedAgentsTextBlock::with(text: $text)],
              isError: $isError,
          ),
      ]);
      exit;
  }

  $sendMessage = fn (string $text) => $client->beta->sessions->events->send($sessionId, events: [
      ManagedAgentsUserMessageEventParams::with(content: [ManagedAgentsTextBlock::with(text: $text)]),
  ]);
  ```

  ```ruby Ruby
  send_message = lambda do |text|
    client.beta.sessions.events.send_(
      session_id,
      events: [{ type: "user.message", content: [{ type: "text", text: text }] }]
    )
  end

  deploy = lambda do |call_id, input|
    text, is_error = begin
      [run_deploy.call(input), false] # Your own code
    rescue => error
      ["Deploy failed: #{error.message}", true]
    end
    client.beta.sessions.events.send_(
      session_id,
      events: [{
        type: "user.custom_tool_result",
        custom_tool_use_id: call_id,
        content: [{ type: "text", text: text }],
        is_error: is_error
      }]
    )
  end
  ```

  ```rust Rust
  async fn send(client: &Client, event: BetaManagedAgentsEventParams) -> anyhow::Result<()> {
      let params = EventSendParams::builder()
          .session_id(SESSION_ID)
          .events([event])
          .build();
      client.beta().sessions().events().send(params).await?;
      Ok(())
  }

  async fn send_message(client: &Client, text: &str) -> anyhow::Result<()> {
      send(client, BetaManagedAgentsEventParams::user_message(text)).await
  }

  async fn deploy(
      client: Client,
      call: BetaManagedAgentsAgentCustomToolUseEvent,
  ) -> anyhow::Result<()> {
      let result = BetaManagedAgentsUserCustomToolResultEventParams::new(call.id);
      // Kode Anda sendiri
      let result = match run_deploy(&call.input).await {
          Ok(text) => result.content(text),
          Err(error) => result
              .content(format!("Deploy failed: {error}"))
              .is_error(true),
      };
      send(&client, result.into()).await
  }
  ```
</CodeGroup>

## Membaca aliran event

Bagian terakhir membuka aliran event dan meminta deploy. Ketika event panggilan tiba, program memulai `deploy` di latar belakang dan meminta catatan rilis. Program terus membaca pada `requires_action`, karena giliran belum berakhir selama sebuah panggilan [menunggu Anda](https://platform.claude.com/docs/id/managed-agents/async-tools#terms).

Program tidak memeriksa [hasil izin](https://platform.claude.com/docs/id/managed-agents/permission-policies#act-on-the-outcome-of-each-call) setiap panggilan, jadi gunakan program ini hanya dengan alat yang menggunakan `always_allow`. Itu adalah default untuk alat kustom yang Anda buat melalui API.

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Alur kerja ini memerlukan logika yang lebih banyak daripada satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Alur kerja ini memerlukan logika yang lebih banyak daripada satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  # Buka stream terlebih dahulu, lalu kirim pesan pengguna
  with client.beta.sessions.events.stream(session_id) as stream:
      send_message("Deploy main to staging.")
      for event in stream:
          match event.type:
              case "agent.custom_tool_use" if event.name == "deploy":
                  # Jalankan alat di latar belakang
                  threading.Thread(target=deploy, args=(event.id, event.input)).start()
                  send_message("While that runs, draft the release note.")
              case "agent.message":
                  for block in event.content:
                      if block.type == "text":
                          print(block.text)
              case "session.status_idle":
                  # Saat requires_action, ada panggilan yang menunggu Anda, jadi lanjutkan membaca
                  if event.stop_reason.type != "requires_action":
                      print(f"Session idle: {event.stop_reason.type}")
                      break
              case "session.status_terminated":
                  break
  ```

  ```typescript TypeScript
  // Buka stream terlebih dahulu, lalu kirim pesan pengguna
  const stream = await client.beta.sessions.events.stream(sessionId);
  await sendMessage("Deploy main to staging.");

  events: for await (const event of stream) {
    switch (event.type) {
      case "agent.custom_tool_use":
        if (event.name === "deploy") {
          // Jalankan alat di latar belakang
          deploy(event.id, event.input).catch(console.error);
          await sendMessage("While that runs, draft the release note.");
        }
        break;
      case "agent.message":
        for (const block of event.content) {
          if (block.type === "text") {
            console.log(block.text);
          }
        }
        break;
      case "session.status_idle":
        // Pada requires_action, ada panggilan yang menunggu Anda, jadi lanjutkan membaca
        if (event.stop_reason.type !== "requires_action") {
          console.log(`Session idle: ${event.stop_reason.type}`);
          break events;
        }
        break;
      case "session.status_terminated":
        break events;
    }
  }
  ```

  ```csharp C#
  var deploys = new List<Task>();

  // Buka stream terlebih dahulu, lalu kirim pesan pengguna. Panggilan raw-response
  // membuka stream sekarang. Panggilan biasa akan menunggu pembacaan pertama.
  using var stream = await client.Beta.Sessions.Events.WithRawResponse.StreamStreaming(sessionId);
  await SendMessage("Deploy main to staging.");

  await foreach (var streamEvent in stream.Enumerate())
  {
      if (streamEvent.Value is BetaManagedAgentsAgentCustomToolUseEvent { Name: "deploy" } call)
      {
          // Jalankan alat di latar belakang
          deploys.Add(Task.Run(() => Deploy(call.ID, call.Input)));
          await SendMessage("While that runs, draft the release note.");
      }
      else if (streamEvent.Value is BetaManagedAgentsAgentMessageEvent message)
      {
          foreach (var block in message.Content)
          {
              if (block.Value is BetaManagedAgentsTextBlock textBlock)
              {
                  Console.WriteLine(textBlock.Text);
              }
          }
      }
      else if (streamEvent.Value is BetaManagedAgentsSessionStatusIdleEvent idle)
      {
          // Saat requires_action, ada panggilan yang menunggu Anda, jadi teruslah membaca
          if (idle.StopReason.Value is not BetaManagedAgentsSessionRequiresAction)
          {
              Console.WriteLine($"Session idle: {idle.StopReason.Type.Raw()}");
              break;
          }
      }
      else if (streamEvent.Value is BetaManagedAgentsSessionStatusTerminatedEvent)
      {
          break;
      }
  }
  await Task.WhenAll(deploys);
  ```

  ```go Go
  	var deploys sync.WaitGroup
  	defer deploys.Wait()

  	// Buka stream terlebih dahulu, lalu kirim pesan pengguna
  	stream := client.Beta.Sessions.Events.StreamEvents(ctx, sessionID, anthropic.BetaSessionEventStreamParams{})
  	defer stream.Close()
  	if err := stream.Err(); err != nil {
  		panic(err)
  	}
  	sendMessage("Deploy main to staging.")

  events:
  	for stream.Next() {
  		switch event := stream.Current().AsAny().(type) {
  		case anthropic.BetaManagedAgentsAgentCustomToolUseEvent:
  			if event.Name == "deploy" {
  				// Jalankan alat di latar belakang
  				deploys.Go(func() { deploy(event.ID, event.Input) })
  				sendMessage("While that runs, draft the release note.")
  			}
  		case anthropic.BetaManagedAgentsAgentMessageEvent:
  			for _, block := range event.Content {
  				if block.Type == "text" {
  					fmt.Println(block.Text)
  				}
  			}
  		case anthropic.BetaManagedAgentsSessionStatusIdleEvent:
  			// Saat requires_action, ada panggilan yang menunggu Anda, jadi lanjutkan membaca
  			if event.StopReason.Type != "requires_action" {
  				fmt.Printf("Session idle: %s\n", event.StopReason.Type)
  				break events
  			}
  		case anthropic.BetaManagedAgentsSessionStatusTerminatedEvent:
  			break events
  		}
  	}
  	if err := stream.Err(); err != nil {
  		panic(err)
  	}
  }
  ```

  ```java Java
  void main() {
      // Buka stream terlebih dahulu, lalu kirim pesan pengguna
      try (var deploys = Executors.newVirtualThreadPerTaskExecutor();
          var stream = client.beta().sessions().events().streamStreaming(sessionId)) {
          sendMessage("Deploy main to staging.");

          events:
          for (var event : stream) {
              switch (event.type().value()) {
                  case AGENT_CUSTOM_TOOL_USE -> {
                      var call = event.asAgentCustomToolUse();
                      if (call.name().equals("deploy")) {
                          // Jalankan alat di latar belakang
                          deploys.execute(() -> deploy(call.id(), call.input()));
                          sendMessage("While that runs, draft the release note.");
                      }
                  }
                  case AGENT_MESSAGE -> event.asAgentMessage().content().forEach(block ->
                      block.text().ifPresent(textBlock -> IO.println(textBlock.text())));
                  case SESSION_STATUS_IDLE -> {
                      // Saat requires_action, ada panggilan yang menunggu Anda, jadi lanjutkan membaca
                      var stopReason = event.asSessionStatusIdle().stopReason();
                      if (!stopReason.isRequiresAction()) {
                          IO.println("Session idle: " + stopReason.type().asString());
                          break events;
                      }
                  }
                  case SESSION_STATUS_TERMINATED -> {
                      break events;
                  }
                  default -> {}
              }
          }
      }
  }
  ```

  ```php PHP
  $deploys = [];

  // Buka stream terlebih dahulu, lalu kirim pesan pengguna
  $stream = $client->beta->sessions->events->streamStream($sessionId);
  $sendMessage('Deploy main to staging.');

  foreach ($stream as $event) {
      switch (true) {
          case $event instanceof \Anthropic\Beta\Sessions\Events\ManagedAgentsAgentCustomToolUseEvent:
              if ($event->name === 'deploy') {
                  // Jalankan alat di latar belakang
                  $input = json_encode($event->input, JSON_THROW_ON_ERROR);
                  $command = [PHP_BINARY, __FILE__, $sessionId, $event->id, $input];
                  $deploys[] = proc_open($command, [], $pipes)
                      ?: throw new \RuntimeException('Could not start the deploy process');
                  $sendMessage('While that runs, draft the release note.');
              }
              break;
          case $event instanceof \Anthropic\Beta\Sessions\Events\ManagedAgentsAgentMessageEvent:
              foreach ($event->content as $block) {
                  if ($block instanceof \Anthropic\Beta\Sessions\Events\ManagedAgentsTextBlock) {
                      echo $block->text, PHP_EOL;
                  }
              }
              break;
          case $event instanceof \Anthropic\Beta\Sessions\Events\ManagedAgentsSessionStatusIdleEvent:
              // Pada requires_action, ada panggilan yang menunggu Anda, jadi teruslah membaca
              if (!$event->stopReason instanceof \Anthropic\Beta\Sessions\Events\ManagedAgentsSessionRequiresAction) {
                  echo "Session idle: {$event->stopReason->type}", PHP_EOL;
                  break 2; // Break foreach loop
              }
              break;
          case $event instanceof \Anthropic\Beta\Sessions\Events\ManagedAgentsSessionStatusTerminatedEvent:
              break 2; // Break foreach loop
      }
  }
  $stream->close();
  array_map(proc_close(...), $deploys);
  ```

  ```ruby Ruby
  deploys = []

  # Buka stream terlebih dahulu, lalu kirim pesan pengguna
  stream = client.beta.sessions.events.stream_events(session_id)
  send_message.call("Deploy main to staging.")

  stream.each do |event|
    case event
    when Anthropic::Beta::Sessions::BetaManagedAgentsAgentCustomToolUseEvent
      next unless event.name == "deploy"
      # Jalankan alat di latar belakang
      deploys << Thread.new { deploy.call(event.id, event.input) }
      send_message.call("While that runs, draft the release note.")
    when Anthropic::Beta::Sessions::BetaManagedAgentsAgentMessageEvent
      event.content.each do |block|
        puts block.text if block.is_a?(Anthropic::Beta::Sessions::BetaManagedAgentsTextBlock)
      end
    when Anthropic::Beta::Sessions::BetaManagedAgentsSessionStatusIdleEvent
      # Saat requires_action, ada panggilan yang menunggu Anda, jadi lanjutkan membaca
      stop_reason = event.stop_reason
      next if stop_reason.is_a?(Anthropic::Beta::Sessions::BetaManagedAgentsSessionRequiresAction)
      puts "Session idle: #{stop_reason.type}"
      break
    when Anthropic::Beta::Sessions::BetaManagedAgentsSessionStatusTerminatedEvent
      break
    end
  end
  deploys.each(&:join)
  ```

  ```rust Rust
  async fn serve(client: &Client) -> anyhow::Result<()> {
      // Buka stream terlebih dahulu, lalu kirim pesan pengguna
      let events = client.beta().sessions().events();
      let mut stream = events.stream(SESSION_ID).await?;
      send_message(client, "Deploy main to staging.").await?;

      let mut deploys = tokio::task::JoinSet::new();
      while let Some(event) = stream.try_next().await? {
          match event {
              Event::AgentCustomToolUse(call) if call.name == "deploy" => {
                  // Jalankan alat di latar belakang
                  let deploy = deploy(client.clone(), call);
                  deploys.spawn(async move {
                      if let Err(error) = deploy.await {
                          eprintln!("{error}");
                      }
                  });
                  send_message(client, "While that runs, draft the release note.").await?;
              }
              Event::AgentMessage(message) => {
                  for block in message.content {
                      if let Block::Text(block) = block {
                          println!("{}", block.text);
                      }
                  }
              }
              // Saat requires_action, ada panggilan yang menunggu Anda, jadi terus baca
              Event::SessionStatusIdle(idle) => match idle.stop_reason {
                  StopReason::RequiresAction(_) => {}
                  reason => {
                      println!("Session idle: {}", reason.kind());
                      break;
                  }
              },
              Event::SessionStatusTerminated(_) => break,
              _ => {}
          }
      }
      deploys.join_all().await;
      Ok(())
  }
  ```
</CodeGroup>

## Menjalankan program

Jalankan program. Program mencetak pesan-pesan agen, yang biasanya memuat draf dan hasil deploy. Susunan kata dan urutannya berbeda dari satu eksekusi ke eksekusi lainnya. Baris terakhir menunjukkan bahwa giliran telah berakhir:

```text Output wrap
Session idle: end_turn
```

Pengganti sementara dapat selesai sebelum agen menulis draf. Untuk memberi waktu agar draf tiba lebih dulu, buat pengganti sementara tidur selama 60 detik, lalu jalankan program lagi dengan sesi baru.

Jika baris terakhir menyebutkan alasan berhenti lain, lihat [bagaimana thread menjadi idle setelah penghentian](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#how-a-thread-goes-idle-after-a-stop).

## Yang telah Anda bangun

Anda telah membangun klien yang memulai alat ketika event panggilannya tiba, mengirim pesan ke agen selagi alat tersebut berjalan, dan mengirim hasilnya ketika sudah siap.

Program ini mengasumsikan satu panggilan `deploy`, tanpa anggaran, dan tidak ada panggilan lain yang menunggu Anda. Untuk menggunakannya dalam aplikasi Anda sendiri, ganti pengganti sementara dengan kode Anda sendiri dan [tangani kegagalan](https://platform.claude.com/docs/id/managed-agents/async-tools-run#handle-failures), seperti aliran yang berakhir lebih awal.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Menggunakan alat asinkron dengan aman" icon="lock" href="https://platform.claude.com/docs/id/managed-agents/async-tools-safety">
    Cegah langkah berisiko berjalan sebelum disetujui.
  </Card>

  <Card title="Mengelola sesi dengan alat asinkron" icon="settings" href="https://platform.claude.com/docs/id/managed-agents/async-tools-manage">
    Kirim pesan, akhiri pekerjaan lebih awal, atau sambungkan ulang.
  </Card>
</CardGroup>
