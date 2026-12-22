---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-loop
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 59f0f6da755262a5146aab08647a575a385a55d313eda406d49ce9d654a177d5
---

---
title: Membangun loop alat asinkron
url: https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-loop
description: Tulis loop Messages API lengkap yang menjalankan alat lambat di latar belakang, menjawab panggilan wait, dan mengakhiri setiap panggilan yang dihentikannya.
---

Dalam tutorial ini, Anda akan membangun loop lengkap untuk [alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools) yang memanggil Messages API secara langsung. Anda akan mempelajari cara menjalankan alat lambat di latar belakang, menjawab panggilan wait, mengirim hasil susulan, dan mengakhiri panggilan yang Anda hentikan. Tutorial ini membutuhkan waktu sekitar 15 menit.

Baca halaman alat asinkron terlebih dahulu. Mulailah dari [Cara kerja alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools#how-async-tools-work). Halaman tersebut menjelaskan hasil running, panggilan wait, dan hasil susulan, serta mencantumkan [model yang mendukung alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools#availability-feature-support). [Tool runner](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner) milik SDK tidak mendukung alat asinkron, sehingga loop memanggil API sendiri.

Program ini memiliki alat lambat, `run_tests`, yang dijalankannya di latar belakang. Program ini juga memiliki alat cepat, `list_packages`, yang langsung dijawabnya. Keduanya adalah pengganti sementara: alat yang lambat tidur selama 10 detik dan mengembalikan ringkasan tetap. Program ini tidak mengirim [pembaruan progres](https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-async-tool-calls#send-progress-updates).

Kelima bagian dari “Mendeklarasikan alat” hingga “Memulai loop dan mengakhiri panggilan” masing-masing menambahkan satu bagian dari satu program. Susun bagian-bagian untuk bahasa Anda secara berurutan dalam satu file. Tidak ada yang berjalan sampai Anda menambahkan bagian terakhir, sehingga bagian-bagian sebelumnya tidak memiliki output untuk diperiksa.

## Sebelum Anda memulai

Anda memerlukan hal berikut:

* [Versi terbaru SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview#latest-versions)
* Kredensial yang dapat ditemukan oleh SDK
* Untuk program C#, .NET 9 atau yang lebih baru

Di komputer Anda sendiri, [masuk melalui CLI](https://platform.claude.com/docs/id/manage-claude/authentication#sign-in-with-the-cli) untuk mendapatkan kredensial. [Autentikasi](https://platform.claude.com/docs/id/manage-claude/authentication) mencantumkan kredensial lainnya.

## Mendeklarasikan alat

Mulailah dengan membuat klien dan mendeklarasikan alat. Klien [mencoba ulang permintaan yang gagal](https://platform.claude.com/docs/id/api/errors#retries) hingga 10 kali, sedangkan default SDK adalah 2. Dengan begitu, kelebihan beban API yang singkat tidak mengakhiri loop saat suatu panggilan sedang berjalan.

Alat wait adalah entri terakhir:

<CodeGroup exclude="shell">
  <CodeGroupItem language="cURL">
    Loop ini memerlukan logika yang lebih banyak daripada satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Loop ini memerlukan logika yang lebih banyak daripada satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  import threading
  import time
  from concurrent import futures

  import anthropic
  from anthropic.types import (
      ContentBlock,
      MessageParam,
      ToolResultBlockParam,
      ToolUnionParam,
  )

  client = anthropic.Anthropic(max_retries=10)

  MAX_WAIT_SECONDS = 600

  tools: list[ToolUnionParam] = [
      {
          "name": "run_tests",
          "description": "Run the test suite of one package. A run takes minutes.",
          "input_schema": {
              "type": "object",
              "properties": {
                  "package": {"type": "string", "description": "The name of the package"}
              },
              "required": ["package"],
          },
      },
      {
          "name": "list_packages",
          "description": "List the packages in the repository.",
          "input_schema": {"type": "object", "properties": {}},
      },
      {"type": "wait_20261101", "name": "wait", "max_wait_seconds": MAX_WAIT_SECONDS},
  ]
  ```

  ```typescript TypeScript
  import Anthropic from "@anthropic-ai/sdk";

  type ToolResult = Anthropic.ToolResultBlockParam;

  const client = new Anthropic({ maxRetries: 10 });

  const MAX_WAIT_SECONDS = 600;

  const tools: Anthropic.ToolUnion[] = [
    {
      name: "run_tests",
      description: "Run the test suite of one package. A run takes minutes.",
      input_schema: {
        type: "object",
        properties: { package: { type: "string", description: "The name of the package" } },
        required: ["package"]
      }
    },
    {
      name: "list_packages",
      description: "List the packages in the repository.",
      input_schema: { type: "object", properties: {} }
    },
    { type: "wait_20261101", name: "wait", max_wait_seconds: MAX_WAIT_SECONDS }
  ];
  ```

  ```csharp C#
  using System.Text.Json;
  using Anthropic;
  using Anthropic.Models.Messages;

  AnthropicClient client = new() { MaxRetries = 10 };

  const int MaxWaitSeconds = 600;

  List<ToolUnion> tools =
  [
      new Tool
      {
          Name = "run_tests",
          Description = "Run the test suite of one package. A run takes minutes.",
          InputSchema = new()
          {
              Properties = new Dictionary<string, JsonElement>
              {
                  ["package"] = JsonSerializer.SerializeToElement(
                      new { type = "string", description = "The name of the package" }
                  ),
              },
              Required = ["package"],
          },
      },
      new Tool
      {
          Name = "list_packages",
          Description = "List the packages in the repository.",
          InputSchema = new() { Properties = new Dictionary<string, JsonElement>() },
      },
      new WaitTool20261101 { MaxWaitSeconds = MaxWaitSeconds },
  ];
  ```

  ```go Go
  package main

  import (
  	"context"
  	"encoding/json"
  	"fmt"
  	"log"
  	"slices"
  	"sync"
  	"time"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  	"github.com/anthropics/anthropic-sdk-go/v2/option"
  )

  type toolResult = anthropic.ToolResultBlockParam

  func textContent(text string) []anthropic.ToolResultBlockParamContentUnion {
  	return []anthropic.ToolResultBlockParamContentUnion{
  		{OfText: &anthropic.TextBlockParam{Text: text}},
  	}
  }

  var client = anthropic.NewClient(option.WithMaxRetries(10))

  const maxWaitSeconds = 600

  var tools = []anthropic.ToolUnionParam{
  	{OfTool: &anthropic.ToolParam{
  		Name:        "run_tests",
  		Description: anthropic.String("Run the test suite of one package. A run takes minutes."),
  		InputSchema: anthropic.ToolInputSchemaParam{
  			Properties: map[string]any{
  				"package": map[string]any{"type": "string", "description": "The name of the package"},
  			},
  			Required: []string{"package"},
  		},
  	}},
  	{OfTool: &anthropic.ToolParam{
  		Name:        "list_packages",
  		Description: anthropic.String("List the packages in the repository."),
  		InputSchema: anthropic.ToolInputSchemaParam{Properties: map[string]any{}},
  	}},
  	{OfWaitTool20261101: &anthropic.WaitTool20261101Param{
  		MaxWaitSeconds: anthropic.Int(maxWaitSeconds),
  	}},
  }
  ```

  ```java Java
  import com.anthropic.client.AnthropicClient;
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.core.JsonNumber;
  import com.anthropic.core.JsonObject;
  import com.anthropic.core.JsonString;
  import com.anthropic.core.JsonValue;
  import com.anthropic.models.messages.ContentBlockParam;
  import com.anthropic.models.messages.Message;
  import com.anthropic.models.messages.MessageCreateParams;
  import com.anthropic.models.messages.MessageParam;
  import com.anthropic.models.messages.Model;
  import com.anthropic.models.messages.StopReason;
  import com.anthropic.models.messages.Tool;
  import com.anthropic.models.messages.ToolResultBlockParam;
  import com.anthropic.models.messages.ToolUnion;
  import com.anthropic.models.messages.ToolUseBlock;
  import com.anthropic.models.messages.WaitTool20261101;
  import java.time.Duration;
  import java.util.ArrayList;
  import java.util.LinkedHashMap;
  import java.util.List;
  import java.util.Map;
  import java.util.concurrent.CompletableFuture;
  import java.util.concurrent.ExecutorService;
  import java.util.concurrent.Executors;
  import java.util.concurrent.TimeUnit;
  import java.util.stream.Stream;

  AnthropicClient client = AnthropicOkHttpClient.builder().fromEnv().maxRetries(10).build();

  static final long MAX_WAIT_SECONDS = 600;

  List<ToolUnion> tools = List.of(
      ToolUnion.ofTool(Tool.builder()
          .name("run_tests")
          .description("Run the test suite of one package. A run takes minutes.")
          .inputSchema(Tool.InputSchema.builder()
              .properties(Tool.InputSchema.Properties.builder()
                  .putAdditionalProperty("package", JsonValue.from(Map.of(
                      "type", "string",
                      "description", "The name of the package")))
                  .build())
              .addRequired("package")
              .build())
          .build()),
      ToolUnion.ofTool(Tool.builder()
          .name("list_packages")
          .description("List the packages in the repository.")
          .inputSchema(Tool.InputSchema.builder()
              .properties(Tool.InputSchema.Properties.builder()
                  .build())
              .build())
          .build()),
      ToolUnion.ofWaitTool20261101(WaitTool20261101.builder()
          .maxWaitSeconds(MAX_WAIT_SECONDS)
          .build()));
  ```

  ```php PHP
  // Mulai file dengan `<?php` dan `require 'vendor/autoload.php';`.
  use Anthropic\Client;
  use Anthropic\Messages\AssistantMessageParam;
  use Anthropic\Messages\Message;
  use Anthropic\Messages\Model;
  use Anthropic\Messages\Tool;
  use Anthropic\Messages\ToolResultBlockParam;
  use Anthropic\Messages\ToolResultBlockParam\Status;
  use Anthropic\Messages\UserMessageParam;
  use Anthropic\Messages\WaitTool20261101;

  $client = new Client(requestOptions: ['maxRetries' => 10]);

  const MAX_WAIT_SECONDS = 600;

  $tools = [
      Tool::with(
          name: 'run_tests',
          description: 'Run the test suite of one package. A run takes minutes.',
          inputSchema: [
              'type' => 'object',
              'properties' => ['package' => ['type' => 'string', 'description' => 'The name of the package']],
              'required' => ['package'],
          ],
      ),
      Tool::with(
          name: 'list_packages',
          description: 'List the packages in the repository.',
          inputSchema: ['type' => 'object', 'properties' => []],
      ),
      WaitTool20261101::with(maxWaitSeconds: MAX_WAIT_SECONDS),
  ];
  ```

  ```ruby Ruby
  require "anthropic"

  CLIENT = Anthropic::Client.new(max_retries: 10)

  MAX_WAIT_SECONDS = 600

  TOOLS = [
    {
      name: "run_tests",
      description: "Run the test suite of one package. A run takes minutes.",
      input_schema: {
        type: "object",
        properties: {package: {type: "string", description: "The name of the package"}},
        required: ["package"]
      }
    },
    {
      name: "list_packages",
      description: "List the packages in the repository.",
      input_schema: {type: "object", properties: {}}
    },
    {type: "wait_20261101", name: "wait", max_wait_seconds: MAX_WAIT_SECONDS}
  ]
  ```

  ```rust Rust
  // cargo add anthropic schemars serde --features anthropic/schemars,serde/derive
  use std::{
      collections::HashMap,
      time::{Duration, Instant},
  };

  use anthropic::{
      Client, ClientBuilder,
      types::messages::{
          ContentBlock, Message, MessageCreateParams, MessageParam, Model, StopReason, Tool,
          ToolResultBlockParam, ToolResultBlockParamStatus as Status, ToolUnion, ToolUseBlock,
          WaitTool20261101,
      },
  };
  use schemars::JsonSchema;
  use serde::Deserialize;
  use tokio::task::{self, JoinSet};

  const MAX_WAIT_SECONDS: u64 = 600;

  #[derive(Deserialize, JsonSchema)]
  struct RunTests {
      /// The name of the package
      package: String,
  }

  #[derive(JsonSchema)]
  struct ListPackages {}

  #[derive(Deserialize)]
  struct Wait {
      timeout_seconds: Option<u64>,
  }

  fn tools() -> [ToolUnion; 3] {
      let run_tests = Tool::for_type::<RunTests>("run_tests")
          .description("Run the test suite of one package. A run takes minutes.");
      let list_packages = Tool::for_type::<ListPackages>("list_packages")
          .description("List the packages in the repository.");
      let wait = WaitTool20261101::new().max_wait_seconds(MAX_WAIT_SECONDS as i64);
      [run_tests.into(), list_packages.into(), wait.into()]
  }

  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      let client = ClientBuilder::from_env().max_retries(10).build()?;
      start_loop(&client).await
  }
  ```
</CodeGroup>

## Melacak panggilan yang sedang berjalan

Selanjutnya, tambahkan kode yang memulai pekerjaan, melacak panggilan yang sedang berjalan, menunggu hingga salah satunya selesai, dan mengumpulkan hasil final. Kode ini menyimpan setiap panggilan yang sedang berjalan bersama nama paketnya, yang dimasukkan ke dalam hasil jika panggilan gagal atau Anda menghentikannya:

<CodeGroup exclude="shell">
  <CodeGroupItem language="cURL">
    Loop ini memerlukan logika yang lebih banyak daripada satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Loop ini memerlukan logika yang lebih banyak daripada satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  executor = futures.ThreadPoolExecutor()
  running: dict[str, futures.Future[str]] = {}
  packages: dict[str, str] = {}
  stop = threading.Event()


  def run_tests(package: str) -> str:
      if stop.wait(timeout=10):
          raise RuntimeError("The test run was stopped.")
      # Output nyata tidak tepercaya: escape tanda kurung sudutnya.
      return f"{package}: 227 passed, 1 failed (test_login)"


  def start_tests(
      tool_use_id: str, tool_input: dict[str, object]
  ) -> ToolResultBlockParam:
      package = tool_input.get("package")
      if not isinstance(package, str):
          return {
              "type": "tool_result",
              "tool_use_id": tool_use_id,
              "content": "Missing input: package",
              "status": "failed",
          }
      packages[tool_use_id] = package
      running[tool_use_id] = executor.submit(run_tests, package)
      return {
          "type": "tool_result",
          "tool_use_id": tool_use_id,
          "content": f"Started the tests of {package}. They are still running.",
          "status": "running",
      }


  def take_finished(seconds: float) -> list[ToolResultBlockParam]:
      futures.wait(running.values(), timeout=seconds, return_when=futures.FIRST_COMPLETED)
      results: list[ToolResultBlockParam] = []
      for tool_use_id, future in list(running.items()):
          if not future.done():
              continue
          del running[tool_use_id]
          package = packages.pop(tool_use_id)
          error = future.exception()
          if error is None:
              results.append(
                  {
                      "type": "tool_result",
                      "tool_use_id": tool_use_id,
                      "content": future.result(),
                  }
              )
          else:
              results.append(
                  {
                      "type": "tool_result",
                      "tool_use_id": tool_use_id,
                      "content": f"{package}: {type(error).__name__}: {error}",
                      "status": "failed",
                  }
              )
      return results
  ```

  ```typescript TypeScript
  const running = new Map<string, Promise<void>>();
  const packages = new Map<string, string>();
  const finished: ToolResult[] = [];
  const stop = new AbortController();

  async function runTests(packageName: string): Promise<string> {
    await new Promise<void>((resolve, reject) => {
      const timer = setTimeout(resolve, 10_000);
      stop.signal.addEventListener("abort", () => {
        clearTimeout(timer);
        reject(new Error("The test run was stopped."));
      });
    });
    // Output nyata tidak tepercaya: escape tanda kurung sudutnya.
    return `${packageName}: 227 passed, 1 failed (test_login)`;
  }

  function startTests(toolUseId: string, input: unknown): ToolResult {
    const packageName = (input as { package?: unknown }).package;
    if (typeof packageName !== "string") {
      return {
        type: "tool_result",
        tool_use_id: toolUseId,
        content: "Missing input: package",
        status: "failed"
      };
    }
    const settled = runTests(packageName)
      .then(
        (output): ToolResult => ({
          type: "tool_result",
          tool_use_id: toolUseId,
          content: output
        }),
        (error: unknown): ToolResult => ({
          type: "tool_result",
          tool_use_id: toolUseId,
          content: `${packageName}: ${String(error)}`,
          status: "failed"
        })
      )
      .then((result) => {
        if (running.delete(toolUseId)) {
          packages.delete(toolUseId);
          finished.push(result);
        }
      });
    packages.set(toolUseId, packageName);
    running.set(toolUseId, settled);
    return {
      type: "tool_result",
      tool_use_id: toolUseId,
      content: `Started the tests of ${packageName}. They are still running.`,
      status: "running"
    };
  }

  async function waitForResult(seconds: number) {
    if (finished.length > 0 || running.size === 0) {
      return;
    }
    let timer: ReturnType<typeof setTimeout> | undefined;
    const timeout = new Promise<void>((resolve) => {
      timer = setTimeout(resolve, seconds * 1000);
    });
    await Promise.race([...running.values(), timeout]);
    clearTimeout(timer);
  }
  ```

  ```csharp C#
  Dictionary<string, Task<string>> running = [];

  Dictionary<string, string> packages = [];

  CancellationTokenSource stop = new();

  async Task<string> RunTests(string package)
  {
      await Task.Delay(TimeSpan.FromSeconds(10), stop.Token);
      // Output nyata tidak tepercaya: escape tanda kurung sudutnya.
      return $"{package}: 227 passed, 1 failed (test_login)";
  }

  ToolResultBlockParam StartTests(string toolUseId, IReadOnlyDictionary<string, JsonElement> input)
  {
      var value = input.GetValueOrDefault("package");
      if (value.ValueKind != JsonValueKind.String)
      {
          return new ToolResultBlockParam(toolUseId)
          {
              Content = "Missing input: package",
              Status = ToolResultBlockParamStatus.Failed,
          };
      }
      var package = value.GetString()!;
      packages[toolUseId] = package;
      running[toolUseId] = Task.Run(() => RunTests(package));
      return new ToolResultBlockParam(toolUseId)
      {
          Content = $"Started the tests of {package}. They are still running.",
          Status = ToolResultBlockParamStatus.Running,
      };
  }

  async Task<List<ToolResultBlockParam>> TakeFinished(double seconds)
  {
      if (running.Count > 0)
      {
          using CancellationTokenSource timer = new();
          var timeout = Task.Delay(TimeSpan.FromSeconds(seconds), timer.Token);
          await Task.WhenAny([.. running.Values, timeout]);
          timer.Cancel();
      }
      List<ToolResultBlockParam> results = [];
      foreach (var (toolUseId, task) in running.Where(call => call.Value.IsCompleted).ToList())
      {
          running.Remove(toolUseId);
          packages.Remove(toolUseId, out var package);
          try
          {
              results.Add(new ToolResultBlockParam(toolUseId) { Content = await task });
          }
          catch (Exception error)
          {
              results.Add(
                  new ToolResultBlockParam(toolUseId)
                  {
                      Content = $"{package}: {error.GetType().Name}: {error.Message}",
                      Status = ToolResultBlockParamStatus.Failed,
                  }
              );
          }
      }
      return results;
  }
  ```

  ```go Go
  var running = map[string]string{}

  var finished = make(chan toolResult)

  var workCtx, stop = context.WithCancel(context.Background())

  var work sync.WaitGroup

  func runTests(ctx context.Context, packageName string) (string, error) {
  	select {
  	case <-time.After(10 * time.Second):
  		// Output nyata tidak tepercaya: escape tanda kurung sudutnya.
  		return packageName + ": 227 passed, 1 failed (test_login)", nil
  	case <-ctx.Done():
  		return "", ctx.Err()
  	}
  }

  func startTests(toolUseID string, rawInput json.RawMessage) toolResult {
  	var input struct {
  		Package *string `json:"package"`
  	}
  	if err := json.Unmarshal(rawInput, &input); err != nil || input.Package == nil {
  		return toolResult{
  			ToolUseID: toolUseID,
  			Content:   textContent("Missing input: package"),
  			Status:    anthropic.ToolResultBlockParamStatusFailed,
  		}
  	}
  	packageName := *input.Package
  	running[toolUseID] = packageName
  	work.Go(func() {
  		output, err := runTests(workCtx, packageName)
  		result := toolResult{ToolUseID: toolUseID, Content: textContent(output)}
  		if err != nil {
  			result.Content = textContent(packageName + ": " + err.Error())
  			result.Status = anthropic.ToolResultBlockParamStatusFailed
  		}
  		select {
  		case finished <- result:
  		case <-workCtx.Done():
  		}
  	})
  	return toolResult{
  		ToolUseID: toolUseID,
  		Content:   textContent(fmt.Sprintf("Started the tests of %s. They are still running.", packageName)),
  		Status:    anthropic.ToolResultBlockParamStatusRunning,
  	}
  }

  func takeFinished(ctx context.Context, seconds int) []toolResult {
  	var results []toolResult
  	if len(running) > 0 {
  		select {
  		case result := <-finished:
  			results = append(results, result)
  		case <-time.After(time.Duration(seconds) * time.Second):
  		case <-ctx.Done():
  		}
  	}
  	for {
  		select {
  		case result := <-finished:
  			results = append(results, result)
  		default:
  			for _, result := range results {
  				delete(running, result.ToolUseID)
  			}
  			return results
  		}
  	}
  }
  ```

  ```java Java
  ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
  Map<String, CompletableFuture<String>> running = new LinkedHashMap<>();
  Map<String, String> packages = new LinkedHashMap<>();

  String runTests(String packageName) {
      try {
          Thread.sleep(Duration.ofSeconds(10));
      } catch (InterruptedException e) {
          throw new IllegalStateException("The test run was stopped.", e);
      }
      // Output nyata tidak tepercaya: escape tanda kurung sudutnya.
      return packageName + ": 227 passed, 1 failed (test_login)";
  }

  ToolResultBlockParam startTests(ToolUseBlock call) {
      if (!(call._input() instanceof JsonObject input
              && input.values().get("package") instanceof JsonString packageInput)) {
          return ToolResultBlockParam.builder()
              .toolUseId(call.id())
              .content("Missing input: package")
              .status(ToolResultBlockParam.Status.FAILED)
              .build();
      }
      String packageName = packageInput.value();
      packages.put(call.id(), packageName);
      running.put(call.id(), CompletableFuture.supplyAsync(() -> runTests(packageName), executor));
      return ToolResultBlockParam.builder()
          .toolUseId(call.id())
          .content("Started the tests of " + packageName + ". They are still running.")
          .status(ToolResultBlockParam.Status.RUNNING)
          .build();
  }

  List<ToolResultBlockParam> takeFinished(long seconds) {
      if (!running.isEmpty()) {
          CompletableFuture.anyOf(running.values().toArray(CompletableFuture<?>[]::new))
              .completeOnTimeout(null, seconds, TimeUnit.SECONDS)
              .exceptionally(_ -> null)
              .join();
      }
      List<ToolResultBlockParam> results = new ArrayList<>();
      for (String toolUseId : List.copyOf(running.keySet())) {
          CompletableFuture<String> future = running.get(toolUseId);
          if (!future.isDone()) {
              continue;
          }
          running.remove(toolUseId);
          String packageName = packages.remove(toolUseId);
          ToolResultBlockParam.Builder result = ToolResultBlockParam.builder()
              .toolUseId(toolUseId);
          if (future.isCompletedExceptionally()) {
              result.content(packageName + ": " + future.exceptionNow())
                  .status(ToolResultBlockParam.Status.FAILED);
          } else {
              result.content(future.resultNow());
          }
          results.add(result.build());
      }
      return results;
  }
  ```

  ```php PHP
  /** @return list<string> */
  function testCommand(string $package): array
  {
      $code = 'sleep(10); echo $argv[1], ": 227 passed, 1 failed (test_login)";';

      // Bentuk list berjalan tanpa shell, dan "--" mengakhiri opsi,
      // sehingga input tidak dapat menambahkan perintah atau opsi.
      return [PHP_BINARY, '-r', $code, '--', $package];
  }

  final class BackgroundTests
  {
      /** @var array<string, array{resource, resource, string}> */
      public array $running = [];

      /** @param array<string, mixed> $input */
      public function start(string $toolUseId, array $input): ToolResultBlockParam
      {
          $package = $input['package'] ?? null;
          if (!is_string($package)) {
              return ToolResultBlockParam::with(
                  toolUseID: $toolUseId,
                  content: 'Missing input: package',
                  status: Status::FAILED,
              );
          }
          $output = tmpfile();
          try {
              $process = $output ? proc_open(testCommand($package), [1 => $output, 2 => $output], $pipes) : false;
          } catch (\ValueError) {
              $process = false; // For example, the input contains a null byte
          }
          if (!$output || !$process) {
              return ToolResultBlockParam::with(
                  toolUseID: $toolUseId,
                  content: "The tests of {$package} didn't start.",
                  status: Status::FAILED,
              );
          }
          $this->running[$toolUseId] = [$process, $output, $package];

          return ToolResultBlockParam::with(
              toolUseID: $toolUseId,
              content: "Started the tests of {$package}. They are still running.",
              status: Status::RUNNING,
          );
      }

      /** @return list<ToolResultBlockParam> */
      public function takeFinished(float $seconds): array
      {
          $results = [];
          $deadline = hrtime(true) + $seconds * 1e9; // A monotonic clock in nanoseconds
          while ($this->running !== []) {
              foreach ($this->running as $toolUseId => [$process, $output, $package]) {
                  $status = proc_get_status($process);
                  if ($status['running']) {
                      continue;
                  }
                  unset($this->running[$toolUseId]);
                  rewind($output);
                  // Request tidak dapat membawa byte yang bukan UTF-8 valid, jadi ganti byte tersebut.
                  // mb_scrub memerlukan ekstensi mbstring.
                  $text = mb_scrub(trim((string) stream_get_contents($output)), 'UTF-8');
                  // Output nyata tidak tepercaya: escape tanda kurung sudutnya.
                  $results[] = $status['exitcode'] === 0
                      ? ToolResultBlockParam::with(toolUseID: $toolUseId, content: $text)
                      : ToolResultBlockParam::with(
                          toolUseID: $toolUseId,
                          content: "{$package}: exit code {$status['exitcode']}: {$text}",
                          status: Status::FAILED,
                      );
              }
              if ($results !== [] || hrtime(true) >= $deadline) {
                  break;
              }
              usleep(100_000);
          }

          return $results;
      }
  }

  $tests = new BackgroundTests();
  ```

  ```ruby Ruby
  @running = {}
  @finished = Queue.new

  def run_tests(package)
    sleep 10
    # Output nyata tidak tepercaya: escape tanda kurung sudutnya.
    "#{package}: 227 passed, 1 failed (test_login)"
  end

  def start_tests(tool_use_id, input)
    package = input[:package]
    unless package.is_a?(String)
      return {
        type: "tool_result",
        tool_use_id:,
        content: "Missing input: package",
        status: "failed"
      }
    end
    thread = Thread.new do
      @finished << {type: "tool_result", tool_use_id:, content: run_tests(package)}
    rescue StandardError, ScriptError => error
      @finished << {
        type: "tool_result",
        tool_use_id:,
        content: "#{package}: #{error.class}: #{error.message}",
        status: "failed"
      }
    end
    @running[tool_use_id] = [thread, package]
    {
      type: "tool_result",
      tool_use_id:,
      content: "Started the tests of #{package}. They are still running.",
      status: "running"
    }
  end

  def take_finished(seconds)
    results = []
    results << @finished.pop(timeout: seconds) unless @running.empty?
    results << @finished.pop until @finished.empty?
    results.compact.select { |result| @running.delete(result[:tool_use_id]) }
  end
  ```

  ```rust Rust
  #[derive(Default)]
  struct RunningCalls {
      tasks: JoinSet<anyhow::Result<String>>,
      // ID penggunaan alat dan paket dari setiap tugas
      calls: HashMap<task::Id, (String, String)>,
  }

  async fn run_tests(package: String) -> anyhow::Result<String> {
      tokio::time::sleep(Duration::from_secs(10)).await;
      // Output asli tidak tepercaya: escape tanda kurung sudutnya.
      Ok(format!("{package}: 227 passed, 1 failed (test_login)"))
  }

  impl RunningCalls {
      fn start_tests(&mut self, call: &ToolUseBlock) -> ToolResultBlockParam {
          let Ok(RunTests { package }) = call.parse_input() else {
              return call.result("Missing input: package").status(Status::Failed);
          };
          let started = format!("Started the tests of {package}. They are still running.");
          let task = self.tasks.spawn(run_tests(package.clone()));
          self.calls.insert(task.id(), (call.id.clone(), package));
          call.result(started).status(Status::Running)
      }

      async fn take_finished(&mut self, seconds: u64) -> Vec<ToolResultBlockParam> {
          let mut results = Vec::new();
          let limit = Duration::from_secs(seconds);
          let first = self.tasks.join_next_with_id();
          let mut next = tokio::time::timeout(limit, first).await.unwrap_or(None);
          while let Some(finished) = next {
              let (task, output) = match finished {
                  Ok((task, output)) => (task, output),
                  Err(error) => (error.id(), Err(error.into())),
              };
              if let Some((tool_use_id, package)) = self.calls.remove(&task) {
                  let result = ToolResultBlockParam::new(tool_use_id);
                  results.push(match output {
                      Ok(text) => result.content(text),
                      Err(error) => result
                          .content(format!("{package}: {error}"))
                          .status(Status::Failed),
                  });
              }
              next = self.tasks.try_join_next_with_id();
          }
          results
      }
  }
  ```
</CodeGroup>

## Menyimpan riwayat percakapan

Selanjutnya, tambahkan dua helper yang menyimpan riwayat percakapan. Satu menambahkan respons, dan yang lainnya menambahkan hasil. Keduanya mengikuti aturan dalam [Kirim hasil susulan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#send-a-late-result). Ke mana hasil ditempatkan bergantung pada pesan terakhir:

* Jika respons dari Claude mengikuti hasil terakhir, helper hasil menambahkan pesan `user` baru.
* Jika tidak ada respons yang mengikutinya, helper hasil menempatkan hasil baru dalam pesan yang sama tersebut. Hasil yang lebih baru dari suatu panggilan menggantikan hasil yang lebih lama di sana.

Kasus kedua muncul ketika [respons kosong](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#if-the-response-is-empty). Helper respons tidak menyertakan respons tersebut, sehingga tidak ada respons yang mengikuti hasil. Loop berlanjut. Kasus kedua juga muncul ketika loop berhenti sebelum menyimpan respons: setelah terjadi error atau setelah respons yang berhenti lebih awal. Bagian terakhir kemudian mengakhiri panggilan yang sedang berjalan.

<CodeGroup exclude="shell">
  <CodeGroupItem language="cURL">
    Loop ini memerlukan logika yang lebih banyak daripada satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Loop ini memerlukan logika yang lebih banyak daripada satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  messages: list[MessageParam] = [
      {
          "role": "user",
          "content": "Run the tests of the api package and tell me what failed.",
      }
  ]
  last_results: dict[str, ToolResultBlockParam] = {}


  def add_response(content: list[ContentBlock]) -> None:
      if content:
          messages.append({"role": "assistant", "content": content})
          last_results.clear()


  def add_results(results: list[ToolResultBlockParam]) -> None:
      if last_results:
          messages.pop()
      for result in results:
          last_results[result["tool_use_id"]] = result
      messages.append({"role": "user", "content": list(last_results.values())})
  ```

  ```typescript TypeScript
  const messages: Anthropic.MessageParam[] = [
    { role: "user", content: "Run the tests of the api package and tell me what failed." }
  ];
  const lastResults = new Map<string, ToolResult>();

  function addResponse(content: Anthropic.ContentBlock[]) {
    if (content.length > 0) {
      messages.push({ role: "assistant", content });
      lastResults.clear();
    }
  }

  function addResults(results: ToolResult[]) {
    if (lastResults.size > 0) {
      messages.pop();
    }
    for (const result of results) {
      lastResults.set(result.tool_use_id, result);
    }
    messages.push({ role: "user", content: [...lastResults.values()] });
  }
  ```

  ```csharp C#
  List<MessageParam> messages =
  [
      new UserMessageParam { Content = "Run the tests of the api package and tell me what failed." },
  ];

  OrderedDictionary<string, ToolResultBlockParam> lastResults = [];

  void AddResponse(IReadOnlyList<ContentBlock> content)
  {
      if (content.Count > 0)
      {
          messages.Add(
              new AssistantMessageParam
              {
                  Content = content.Select(block => new ContentBlockParam(block.Json)).ToList(),
              }
          );
          lastResults.Clear();
      }
  }

  void AddResults(List<ToolResultBlockParam> results)
  {
      if (lastResults.Count > 0)
      {
          messages.RemoveAt(messages.Count - 1);
      }
      foreach (var result in results)
      {
          lastResults[result.ToolUseID] = result;
      }
      List<ContentBlockParam> content = [.. lastResults.Values];
      messages.Add(new UserMessageParam { Content = content });
  }
  ```

  ```go Go
  var messages = []anthropic.MessageParam{
  	anthropic.NewUserMessage(
  		anthropic.NewTextBlock("Run the tests of the api package and tell me what failed."),
  	),
  }

  var lastResults []toolResult

  func addResponse(response *anthropic.Message) {
  	if len(response.Content) > 0 {
  		messages = append(messages, response.ToParam())
  		lastResults = nil
  	}
  }

  func addResults(results []toolResult) {
  	if lastResults != nil {
  		messages = messages[:len(messages)-1]
  	}
  	for _, result := range results {
  		index := slices.IndexFunc(lastResults, func(earlier toolResult) bool {
  			return earlier.ToolUseID == result.ToolUseID
  		})
  		if index < 0 {
  			lastResults = append(lastResults, result)
  		} else {
  			lastResults[index] = result
  		}
  	}
  	var blocks []anthropic.ContentBlockParamUnion
  	for _, result := range lastResults {
  		blocks = append(blocks, anthropic.ContentBlockParamUnion{OfToolResult: &result})
  	}
  	messages = append(messages, anthropic.NewUserMessage(blocks...))
  }
  ```

  ```java Java
  List<MessageParam> messages = new ArrayList<>(List.of(
      MessageParam.ofUser("Run the tests of the api package and tell me what failed.")));
  Map<String, ToolResultBlockParam> lastResults = new LinkedHashMap<>();

  void addResponse(Message response) {
      if (!response.content().isEmpty()) {
          messages.add(response.toParam());
          lastResults.clear();
      }
  }

  void addResults(List<ToolResultBlockParam> results) {
      if (!lastResults.isEmpty()) {
          messages.removeLast();
      }
      for (ToolResultBlockParam result : results) {
          lastResults.put(result.toolUseId(), result);
      }
      messages.add(MessageParam.ofUserOfContentBlockParams(lastResults.values().stream()
          .map(ContentBlockParam::ofToolResult)
          .toList()));
  }
  ```

  ```php PHP
  final class Conversation
  {
      /** @var list<UserMessageParam|AssistantMessageParam> */
      public array $messages = [];

      /** @var array<string, ToolResultBlockParam> */
      private array $lastResults = [];

      public function __construct(string $task)
      {
          $this->messages[] = UserMessageParam::with(content: $task);
      }

      public function addResponse(Message $response): void
      {
          if ($response->content !== []) {
              $this->messages[] = AssistantMessageParam::fromArray(['content' => $response->content]);
              $this->lastResults = [];
          }
      }

      /** @param list<ToolResultBlockParam> $results */
      public function addResults(array $results): void
      {
          if ($this->lastResults !== []) {
              array_pop($this->messages);
          }
          foreach ($results as $result) {
              $this->lastResults[$result->toolUseID] = $result;
          }
          $this->messages[] = UserMessageParam::with(content: array_values($this->lastResults));
      }
  }

  $conversation = new Conversation('Run the tests of the api package and tell me what failed.');
  ```

  ```ruby Ruby
  @messages = [
    {role: "user", content: "Run the tests of the api package and tell me what failed."}
  ]
  @last_results = {}

  def add_response(content)
    return if content.empty?

    @messages << {role: "assistant", content:}
    @last_results.clear
  end

  def add_results(results)
    @messages.pop unless @last_results.empty?
    results.each { |result| @last_results[result[:tool_use_id]] = result }
    @messages << {role: "user", content: @last_results.values}
  end
  ```

  ```rust Rust
  struct Conversation {
      messages: Vec<MessageParam>,
      last_results: Vec<ToolResultBlockParam>,
  }

  impl Conversation {
      fn add_response(&mut self, response: Message) {
          if !response.content.is_empty() {
              self.messages.push(response.into());
              self.last_results.clear();
          }
      }

      fn add_results(&mut self, results: Vec<ToolResultBlockParam>) {
          let last_results = &mut self.last_results;
          if !last_results.is_empty() {
              self.messages.pop();
          }
          for result in results {
              last_results.retain(|last| last.tool_use_id != result.tool_use_id);
              last_results.push(result);
          }
          self.messages.push(MessageParam::user(last_results.clone()));
      }
  }
  ```
</CodeGroup>

## Menulis loop

Sekarang, tulis loop-nya. Apa yang dilakukannya setelah setiap respons bergantung pada respons tersebut:

| Respons Claude | Apa yang dilakukan loop |
| ----- | ----- |
| Memanggil `run_tests` | Memulai pengujian dan langsung menjawab dengan hasil running. |
| Memanggil `list_packages` | Langsung menjawab dengan hasil final bahkan saat pengujian sedang berjalan. |
| Hanya memanggil `wait` tanpa ada panggilan yang sedang berjalan | Langsung menjawab. |
| Hanya memanggil `wait` saat ada panggilan yang sedang berjalan | Membiarkan panggilan wait tidak dijawab (menahannya) hingga panggilan yang sedang berjalan selesai atau batas waktu terlewati. Kemudian, menjawab panggilan wait dan mengirim hasil susulan dalam pesan yang sama. |
| Memanggil `wait` dan alat lain | Langsung menjawab setiap panggilan. Menahan panggilan wait akan menunda hasil pertama alat lain. |
| Mengakhiri gilirannya saat ada panggilan yang sedang berjalan | Menunggu hingga 30 menit agar panggilan yang sedang berjalan selesai, lalu mengirim hasil susulan. Jika tidak ada yang selesai dalam waktu tersebut, loop berakhir. |
| Mengakhiri gilirannya tanpa ada panggilan yang sedang berjalan | Berakhir. |
| Berhenti karena alasan lain, seperti `max_tokens` | Berakhir dan tidak menyertakan respons dalam `messages`. |

Aturan berikut juga berlaku:

* Saat loop menjawab panggilan, hasil susulan yang sudah siap ditempatkan dalam pesan yang sama.
* Batas waktu penahanan dan susunan kata jawaban untuk panggilan wait berasal dari [Jawab panggilan wait](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#answer-a-wait-call).
* Loop hanya menyimpan respons setelah setiap panggilannya memiliki hasil, sehingga error selama penahanan tidak dapat membuat suatu panggilan tidak terjawab.

<CodeGroup exclude="shell">
  <CodeGroupItem language="cURL">
    Loop ini memerlukan logika yang lebih banyak daripada satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Loop ini memerlukan logika yang lebih banyak daripada satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  MAX_IDLE_SECONDS = 1800


  def run_loop() -> None:
      while True:
          response = client.messages.create(
              model="claude-opus-5-6",
              max_tokens=1024,
              tools=tools,
              messages=messages,
          )
          for block in response.content:
              if block.type == "text":
                  print(block.text)
          if response.stop_reason not in ("tool_use", "end_turn"):
              print(f"Claude stopped early: {response.stop_reason}")
              return
          calls = [block for block in response.content if block.type == "tool_use"]

          if not calls:
              add_response(response.content)
              late_results = take_finished(MAX_IDLE_SECONDS)
              if not late_results:
                  return
              add_results(late_results)
              continue

          limit = 0
          if all(call.name == "wait" for call in calls):
              limit = MAX_WAIT_SECONDS
              for call in calls:
                  timeout = call.input.get("timeout_seconds")
                  if isinstance(timeout, int):
                      limit = min(limit, timeout)

          hold_start = time.monotonic()
          late_results = take_finished(limit)
          held_seconds = int(time.monotonic() - hold_start)
          first_results: list[ToolResultBlockParam] = []
          for call in calls:
              match call.name:
                  case "run_tests":
                      first_results.append(start_tests(call.id, call.input))
                  case "list_packages":
                      first_results.append(
                          {
                              "type": "tool_result",
                              "tool_use_id": call.id,
                              "content": "api, web",
                          }
                      )
                  case "wait":
                      pass  # Answered after every new call has started
                  case _:
                      first_results.append(
                          {
                              "type": "tool_result",
                              "tool_use_id": call.id,
                              "content": f"Unknown tool: {call.name}",
                              "status": "failed",
                          }
                      )

          if late_results:
              wait_answer = "A result arrived."
          elif running:
              wait_answer = f"No news. The wait ended after {held_seconds} seconds."
          else:
              wait_answer = "No call is running."
          for call in calls:
              if call.name == "wait":
                  first_results.append(
                      {
                          "type": "tool_result",
                          "tool_use_id": call.id,
                          "content": wait_answer,
                      }
                  )

          add_response(response.content)
          add_results([*first_results, *late_results])
  ```

  ```typescript TypeScript
  const MAX_IDLE_SECONDS = 1800;

  async function runLoop() {
    while (true) {
      const response = await client.messages.create({
        model: "claude-opus-5-6",
        max_tokens: 1024,
        tools,
        messages
      });
      for (const block of response.content) {
        if (block.type === "text") {
          console.log(block.text);
        }
      }
      if (response.stop_reason !== "tool_use" && response.stop_reason !== "end_turn") {
        console.log(`Claude stopped early: ${response.stop_reason}`);
        return;
      }
      const calls = response.content.filter((block) => block.type === "tool_use");

      if (calls.length === 0) {
        addResponse(response.content);
        await waitForResult(MAX_IDLE_SECONDS);
        const lateResults = finished.splice(0);
        if (lateResults.length === 0) {
          return;
        }
        addResults(lateResults);
        continue;
      }

      const holdStart = Date.now();
      if (calls.every((call) => call.name === "wait")) {
        let limit = MAX_WAIT_SECONDS;
        for (const call of calls) {
          const { timeout_seconds: timeout } = call.input as { timeout_seconds?: number };
          if (typeof timeout === "number") {
            limit = Math.min(limit, timeout);
          }
        }
        await waitForResult(limit);
      }
      const heldSeconds = Math.floor((Date.now() - holdStart) / 1000);

      const lateResults = finished.splice(0);
      const firstResults: ToolResult[] = [];
      for (const call of calls) {
        switch (call.name) {
          case "run_tests":
            firstResults.push(startTests(call.id, call.input));
            break;
          case "list_packages":
            firstResults.push({
              type: "tool_result",
              tool_use_id: call.id,
              content: "api, web"
            });
            break;
          case "wait":
            break; // Answered after every new call has started
          default:
            firstResults.push({
              type: "tool_result",
              tool_use_id: call.id,
              content: `Unknown tool: ${call.name}`,
              status: "failed"
            });
        }
      }

      let waitAnswer = "No call is running.";
      if (lateResults.length > 0) {
        waitAnswer = "A result arrived.";
      } else if (running.size > 0) {
        waitAnswer = `No news. The wait ended after ${heldSeconds} seconds.`;
      }
      for (const call of calls) {
        if (call.name === "wait") {
          firstResults.push({ type: "tool_result", tool_use_id: call.id, content: waitAnswer });
        }
      }

      addResponse(response.content);
      addResults([...firstResults, ...lateResults]);
    }
  }
  ```

  ```csharp C#
  const int MaxIdleSeconds = 1800;

  async Task RunLoop()
  {
      while (true)
      {
          var response = await client.Messages.Create(
              new MessageCreateParams
              {
                  Model = Model.ClaudeOpus5_6,
                  MaxTokens = 1024,
                  Tools = tools,
                  Messages = messages,
              }
          );
          foreach (var block in response.Content)
          {
              if (block.TryPickText(out var textBlock))
              {
                  Console.WriteLine(textBlock.Text);
              }
          }
          if (response.StopReason != StopReason.ToolUse && response.StopReason != StopReason.EndTurn)
          {
              Console.WriteLine($"Claude stopped early: {response.StopReason?.Raw()}");
              return;
          }
          var calls = response.Content.Select(block => block.Value).OfType<ToolUseBlock>().ToList();

          if (calls.Count == 0)
          {
              AddResponse(response.Content);
              var finished = await TakeFinished(MaxIdleSeconds);
              if (finished.Count == 0)
              {
                  return;
              }
              AddResults(finished);
              continue;
          }

          double limit = 0;
          if (calls.All(call => call.Name == "wait"))
          {
              limit = MaxWaitSeconds;
              foreach (var call in calls)
              {
                  var timeout = call.Input.GetValueOrDefault("timeout_seconds");
                  if (timeout.ValueKind == JsonValueKind.Number)
                  {
                      limit = Math.Clamp(timeout.GetDouble(), 0, limit);
                  }
              }
          }

          var holdStart = Environment.TickCount64;
          var lateResults = await TakeFinished(limit);
          var heldSeconds = (Environment.TickCount64 - holdStart) / 1000;
          List<ToolResultBlockParam> firstResults = [];
          foreach (var call in calls)
          {
              switch (call.Name)
              {
                  case "run_tests":
                      firstResults.Add(StartTests(call.ID, call.Input));
                      break;
                  case "list_packages":
                      firstResults.Add(new ToolResultBlockParam(call.ID) { Content = "api, web" });
                      break;
                  case "wait":
                      break; // Answered after every new call has started
                  default:
                      firstResults.Add(
                          new ToolResultBlockParam(call.ID)
                          {
                              Content = $"Unknown tool: {call.Name}",
                              Status = ToolResultBlockParamStatus.Failed,
                          }
                      );
                      break;
              }
          }

          var waitAnswer = "No call is running.";
          if (lateResults.Count > 0)
          {
              waitAnswer = "A result arrived.";
          }
          else if (running.Count > 0)
          {
              waitAnswer = $"No news. The wait ended after {heldSeconds} seconds.";
          }
          foreach (var call in calls)
          {
              if (call.Name == "wait")
              {
                  firstResults.Add(new ToolResultBlockParam(call.ID) { Content = waitAnswer });
              }
          }

          AddResponse(response.Content);
          AddResults([.. firstResults, .. lateResults]);
      }
  }
  ```

  ```go Go
  const maxIdleSeconds = 1800

  func runLoop(ctx context.Context) error {
  	for {
  		response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
  			Model:     anthropic.ModelClaudeOpus5_6,
  			MaxTokens: 1024,
  			Tools:     tools,
  			Messages:  messages,
  		})
  		if err != nil {
  			return err
  		}
  		var calls []anthropic.ToolUseBlock
  		for _, block := range response.Content {
  			switch variant := block.AsAny().(type) {
  			case anthropic.TextBlock:
  				fmt.Println(variant.Text)
  			case anthropic.ToolUseBlock:
  				calls = append(calls, variant)
  			}
  		}
  		if response.StopReason != anthropic.StopReasonToolUse &&
  			response.StopReason != anthropic.StopReasonEndTurn {
  			fmt.Println("Claude stopped early:", response.StopReason)
  			return nil
  		}

  		if len(calls) == 0 {
  			addResponse(response)
  			lateResults := takeFinished(ctx, maxIdleSeconds)
  			if len(lateResults) == 0 {
  				return nil
  			}
  			addResults(lateResults)
  			continue
  		}

  		limit := 0
  		otherTool := func(call anthropic.ToolUseBlock) bool { return call.Name != "wait" }
  		if !slices.ContainsFunc(calls, otherTool) {
  			limit = maxWaitSeconds
  			for _, call := range calls {
  				var input struct {
  					TimeoutSeconds *int `json:"timeout_seconds"`
  				}
  				if err := json.Unmarshal(call.Input, &input); err == nil && input.TimeoutSeconds != nil {
  					limit = min(limit, *input.TimeoutSeconds)
  				}
  			}
  		}

  		holdStart := time.Now()
  		lateResults := takeFinished(ctx, limit)
  		heldSeconds := int(time.Since(holdStart).Seconds())
  		var firstResults []toolResult
  		for _, call := range calls {
  			switch call.Name {
  			case "run_tests":
  				firstResults = append(firstResults, startTests(call.ID, call.Input))
  			case "list_packages":
  				firstResults = append(firstResults, toolResult{
  					ToolUseID: call.ID,
  					Content:   textContent("api, web"),
  				})
  			case "wait":
  				// Dijawab nanti, setelah semua panggilan baru dimulai
  			default:
  				firstResults = append(firstResults, toolResult{
  					ToolUseID: call.ID,
  					Content:   textContent("Unknown tool: " + call.Name),
  					Status:    anthropic.ToolResultBlockParamStatusFailed,
  				})
  			}
  		}

  		var waitAnswer string
  		switch {
  		case len(lateResults) > 0:
  			waitAnswer = "A result arrived."
  		case len(running) > 0:
  			waitAnswer = fmt.Sprintf("No news. The wait ended after %d seconds.", heldSeconds)
  		default:
  			waitAnswer = "No call is running."
  		}
  		for _, call := range calls {
  			if call.Name == "wait" {
  				firstResults = append(firstResults, toolResult{
  					ToolUseID: call.ID,
  					Content:   textContent(waitAnswer),
  				})
  			}
  		}

  		addResponse(response)
  		addResults(append(firstResults, lateResults...))
  	}
  }
  ```

  ```java Java
  static final long MAX_IDLE_SECONDS = 1800;

  void runLoop() {
      while (true) {
          Message response = client.messages().create(MessageCreateParams.builder()
              .model(Model.CLAUDE_OPUS_5_6)
              .maxTokens(1024)
              .tools(tools)
              .messages(messages)
              .build());
          response.content().stream()
              .flatMap(block -> block.text().stream())
              .forEach(textBlock -> IO.println(textBlock.text()));
          StopReason stopReason = response.stopReason().orElseThrow();
          if (!List.of(StopReason.TOOL_USE, StopReason.END_TURN).contains(stopReason)) {
              IO.println("Claude stopped early: " + stopReason.asString());
              return;
          }
          List<ToolUseBlock> calls = response.content().stream()
              .flatMap(block -> block.toolUse().stream())
              .toList();

          if (calls.isEmpty()) {
              addResponse(response);
              List<ToolResultBlockParam> lateResults = takeFinished(MAX_IDLE_SECONDS);
              if (lateResults.isEmpty()) {
                  return;
              }
              addResults(lateResults);
              continue;
          }

          long limit = 0;
          if (calls.stream().allMatch(call -> call.name().equals("wait"))) {
              limit = MAX_WAIT_SECONDS;
              for (ToolUseBlock call : calls) {
                  if (call._input() instanceof JsonObject input
                          && input.values().get("timeout_seconds") instanceof JsonNumber timeout) {
                      limit = Math.min(limit, timeout.value().longValue());
                  }
              }
          }

          long holdStart = System.nanoTime();
          List<ToolResultBlockParam> lateResults = takeFinished(limit);
          long heldSeconds = Duration.ofNanos(System.nanoTime() - holdStart).toSeconds();
          List<ToolResultBlockParam> firstResults = new ArrayList<>();
          for (ToolUseBlock call : calls) {
              switch (call.name()) {
                  case "run_tests" -> firstResults.add(startTests(call));
                  case "list_packages" -> firstResults.add(ToolResultBlockParam.builder()
                      .toolUseId(call.id())
                      .content("api, web")
                      .build());
                  case "wait" -> {} // Answered after every new call has started
                  default -> firstResults.add(ToolResultBlockParam.builder()
                      .toolUseId(call.id())
                      .content("Unknown tool: " + call.name())
                      .status(ToolResultBlockParam.Status.FAILED)
                      .build());
              }
          }

          String waitAnswer = "No call is running.";
          if (!lateResults.isEmpty()) {
              waitAnswer = "A result arrived.";
          } else if (!running.isEmpty()) {
              waitAnswer = "No news. The wait ended after " + heldSeconds + " seconds.";
          }
          for (ToolUseBlock call : calls) {
              if (call.name().equals("wait")) {
                  firstResults.add(ToolResultBlockParam.builder()
                      .toolUseId(call.id())
                      .content(waitAnswer)
                      .build());
              }
          }

          addResponse(response);
          addResults(Stream.concat(firstResults.stream(), lateResults.stream()).toList());
      }
  }
  ```

  ```php PHP
  const MAX_IDLE_SECONDS = 1800;

  /** @param list<Tool|WaitTool20261101> $tools */
  function runLoop(Client $client, array $tools, BackgroundTests $tests, Conversation $conversation): void
  {
      while (true) {
          $response = $client->messages->create(
              model: Model::CLAUDE_OPUS_5_6,
              maxTokens: 1024,
              tools: $tools,
              messages: $conversation->messages,
          );
          foreach ($response->content as $block) {
              if ($block instanceof \Anthropic\Messages\TextBlock) {
                  echo $block->text, PHP_EOL;
              }
          }
          if ($response->stopReason !== 'tool_use' && $response->stopReason !== 'end_turn') {
              echo "Claude stopped early: {$response->stopReason}", PHP_EOL;

              return;
          }
          $calls = array_filter(
              $response->content,
              fn ($block) => $block instanceof \Anthropic\Messages\ToolUseBlock,
          );

          if ($calls === []) {
              $conversation->addResponse($response);
              $lateResults = $tests->takeFinished(MAX_IDLE_SECONDS);
              if ($lateResults === []) {
                  return;
              }
              $conversation->addResults($lateResults);
              continue;
          }

          $limit = 0;
          if (array_filter($calls, fn ($call) => $call->name !== 'wait') === []) {
              $limit = MAX_WAIT_SECONDS;
              foreach ($calls as $call) {
                  $timeout = $call->input['timeout_seconds'] ?? null;
                  if (is_int($timeout)) {
                      $limit = min($limit, $timeout);
                  }
              }
          }

          $holdStart = hrtime(true);
          $lateResults = $tests->takeFinished($limit);
          $heldSeconds = (int) ((hrtime(true) - $holdStart) / 1e9);
          $firstResults = [];
          foreach ($calls as $call) {
              switch ($call->name) {
                  case 'run_tests':
                      $firstResults[] = $tests->start($call->id, $call->input);
                      break;
                  case 'list_packages':
                      $firstResults[] = ToolResultBlockParam::with(toolUseID: $call->id, content: 'api, web');
                      break;
                  case 'wait':
                      break; // Answered after every new call has started
                  default:
                      $firstResults[] = ToolResultBlockParam::with(
                          toolUseID: $call->id,
                          content: "Unknown tool: {$call->name}",
                          status: Status::FAILED,
                      );
              }
          }

          $waitAnswer = match (true) {
              $lateResults !== [] => 'A result arrived.',
              $tests->running !== [] => "No news. The wait ended after {$heldSeconds} seconds.",
              default => 'No call is running.',
          };
          foreach ($calls as $call) {
              if ($call->name === 'wait') {
                  $firstResults[] = ToolResultBlockParam::with(toolUseID: $call->id, content: $waitAnswer);
              }
          }

          $conversation->addResponse($response);
          $conversation->addResults([...$firstResults, ...$lateResults]);
      }
  }
  ```

  ```ruby Ruby
  MAX_IDLE_SECONDS = 1800

  def run_loop
    loop do
      response = CLIENT.messages.create(
        model: Anthropic::Model::CLAUDE_OPUS_5_6,
        max_tokens: 1024,
        tools: TOOLS,
        messages: @messages
      )
      response.content.each do |block|
        puts block.text if block.is_a?(Anthropic::Models::TextBlock)
      end
      unless [:tool_use, :end_turn].include?(response.stop_reason)
        puts "Claude stopped early: #{response.stop_reason}"
        return
      end
      calls = response.content.grep(Anthropic::Models::ToolUseBlock)

      if calls.empty?
        add_response(response.content)
        late_results = take_finished(MAX_IDLE_SECONDS)
        return if late_results.empty?

        add_results(late_results)
        next
      end

      limit = 0
      if calls.all? { |call| call.name == "wait" }
        timeouts = calls.map { |call| call.input[:timeout_seconds] }.grep(Integer)
        limit = [MAX_WAIT_SECONDS, *timeouts].min
      end

      hold_start = Process.clock_gettime(Process::CLOCK_MONOTONIC)
      late_results = take_finished(limit)
      held_seconds = (Process.clock_gettime(Process::CLOCK_MONOTONIC) - hold_start).floor
      first_results = []
      calls.each do |call|
        case call.name
        when "run_tests"
          first_results << start_tests(call.id, call.input)
        when "list_packages"
          first_results << {type: "tool_result", tool_use_id: call.id, content: "api, web"}
        when "wait"
          # Dijawab nanti, setelah semua panggilan baru dimulai
        else
          first_results << {
            type: "tool_result",
            tool_use_id: call.id,
            content: "Unknown tool: #{call.name}",
            status: "failed"
          }
        end
      end

      wait_answer =
        if late_results.any?
          "A result arrived."
        elsif @running.any?
          "No news. The wait ended after #{held_seconds} seconds."
        else
          "No call is running."
        end
      calls.each do |call|
        next unless call.name == "wait"

        first_results << {type: "tool_result", tool_use_id: call.id, content: wait_answer}
      end

      add_response(response.content)
      add_results(first_results + late_results)
    end
  end
  ```

  ```rust Rust
  const MAX_IDLE_SECONDS: u64 = 1800;

  async fn run_loop(
      client: &Client,
      conversation: &mut Conversation,
      running: &mut RunningCalls,
  ) -> anyhow::Result<()> {
      loop {
          let messages = conversation.messages.clone();
          let params = MessageCreateParams::builder()
              .model(Model::ClaudeOpus5_6)
              .max_tokens(1024)
              .messages(messages)
              .tools(tools())
              .build();
          let response = client.messages().create(params).await?;
          for block in &response.content {
              if let ContentBlock::Text(block) = block {
                  println!("{}", block.text);
              }
          }
          if let Some(reason) = &response.stop_reason
              && !matches!(reason, StopReason::ToolUse | StopReason::EndTurn)
          {
              println!("Claude stopped early: {reason}");
              return Ok(());
          }

          let calls: Vec<_> = response.tool_uses().collect();
          if calls.is_empty() {
              conversation.add_response(response);
              let late_results = running.take_finished(MAX_IDLE_SECONDS).await;
              if late_results.is_empty() {
                  return Ok(());
              }
              conversation.add_results(late_results);
              continue;
          }

          let limit = if calls.iter().all(|call| call.name == "wait") {
              calls
                  .iter()
                  .filter_map(|call| call.parse_input::<Wait>().ok()?.timeout_seconds)
                  .fold(MAX_WAIT_SECONDS, u64::min)
          } else {
              0
          };

          let hold_start = Instant::now();
          let late_results = running.take_finished(limit).await;
          let held_seconds = hold_start.elapsed().as_secs();
          let mut results = Vec::new();
          for call in &calls {
              match call.name.as_str() {
                  "run_tests" => results.push(running.start_tests(call)),
                  "list_packages" => results.push(call.result("api, web")),
                  "wait" => {} // Answered after every new call has started
                  name => {
                      let text = format!("Unknown tool: {name}");
                      results.push(call.result(text).status(Status::Failed));
                  }
              }
          }

          let wait_answer = if !late_results.is_empty() {
              "A result arrived.".to_owned()
          } else if !running.calls.is_empty() {
              format!("No news. The wait ended after {held_seconds} seconds.")
          } else {
              "No call is running.".to_owned()
          };
          results.extend(
              calls
                  .iter()
                  .filter(|call| call.name == "wait")
                  .map(|call| call.result(wait_answer.as_str())),
          );

          results.extend(late_results);
          conversation.add_response(response);
          conversation.add_results(results);
      }
  }
  ```
</CodeGroup>

## Memulai loop dan mengakhiri panggilan

Terakhir, mulai loop-nya. Saat loop berhenti, bahkan setelah permintaan gagal atau terjadi error selama menunggu, kode ini melakukan dua hal:

* Menambahkan ke `messages` hasil final yang tidak dikirim oleh loop.
* Menghentikan pekerjaan setiap panggilan yang sedang berjalan dan [mengakhiri panggilan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-async-tool-calls#end-a-call-early) dengan hasil `failed` dalam `messages`.

Kode ini tidak mengirim permintaan. Program ini kemudian keluar dan membuang `messages`. Hasil-hasil tersebut menjadi penting setelah Anda menyimpan `messages` dan mengirim percakapan lagi nanti. Aplikasi Anda sendiri mungkin melakukan hal itu.

<CodeGroup exclude="shell">
  <CodeGroupItem language="cURL">
    Loop ini memerlukan logika yang lebih banyak daripada satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Loop ini memerlukan logika yang lebih banyak daripada satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  def end_running_calls() -> None:
      unsent = take_finished(0)
      stopped_text = (
          "This tool call was stopped before it finished. Its outcome is unknown."
      )
      for tool_use_id in running:
          unsent.append(
              {
                  "type": "tool_result",
                  "tool_use_id": tool_use_id,
                  "content": f"{packages[tool_use_id]}: {stopped_text}",
                  "status": "failed",
              }
          )
      running.clear()
      packages.clear()
      stop.set()
      executor.shutdown(wait=False, cancel_futures=True)
      if unsent:
          add_results(unsent)


  try:
      run_loop()
  finally:
      end_running_calls()
  ```

  ```typescript TypeScript
  function endRunningCalls() {
    const unsent = finished.splice(0);
    const stoppedText = "This tool call was stopped before it finished. Its outcome is unknown.";
    for (const toolUseId of running.keys()) {
      unsent.push({
        type: "tool_result",
        tool_use_id: toolUseId,
        content: `${packages.get(toolUseId)}: ${stoppedText}`,
        status: "failed"
      });
    }
    running.clear();
    packages.clear();
    stop.abort();
    if (unsent.length > 0) {
      addResults(unsent);
    }
  }

  try {
    await runLoop();
  } finally {
    endRunningCalls();
  }
  ```

  ```csharp C#
  async Task EndRunningCalls()
  {
      var unsent = await TakeFinished(0);
      List<Task> stopped = [.. running.Values];
      var stoppedText = "This tool call was stopped before it finished. Its outcome is unknown.";
      foreach (var toolUseId in running.Keys)
      {
          unsent.Add(
              new ToolResultBlockParam(toolUseId)
              {
                  Content = $"{packages[toolUseId]}: {stoppedText}",
                  Status = ToolResultBlockParamStatus.Failed,
              }
          );
      }
      running.Clear();
      packages.Clear();
      if (unsent.Count > 0)
      {
          AddResults(unsent);
      }
      stop.Cancel();
      await Task.WhenAll(stopped).ConfigureAwait(ConfigureAwaitOptions.SuppressThrowing);
  }

  try
  {
      await RunLoop();
  }
  finally
  {
      await EndRunningCalls();
  }
  ```

  ```go Go
  func endRunningCalls() {
  	unsent := takeFinished(context.Background(), 0)
  	stoppedText := "This tool call was stopped before it finished. Its outcome is unknown."
  	for toolUseID, packageName := range running {
  		unsent = append(unsent, toolResult{
  			ToolUseID: toolUseID,
  			Content:   textContent(packageName + ": " + stoppedText),
  			Status:    anthropic.ToolResultBlockParamStatusFailed,
  		})
  	}
  	clear(running)
  	stop()
  	work.Wait()
  	if len(unsent) > 0 {
  		addResults(unsent)
  	}
  }

  func main() {
  	err := runLoop(context.Background())
  	endRunningCalls()
  	if err != nil {
  		log.Fatal(err)
  	}
  }
  ```

  ```java Java
  void endRunningCalls() {
      List<ToolResultBlockParam> unsent = takeFinished(0);
      String stoppedText = "This tool call was stopped before it finished. Its outcome is unknown.";
      for (String toolUseId : running.keySet()) {
          unsent.add(ToolResultBlockParam.builder()
              .toolUseId(toolUseId)
              .content(packages.get(toolUseId) + ": " + stoppedText)
              .status(ToolResultBlockParam.Status.FAILED)
              .build());
      }
      running.clear();
      packages.clear();
      executor.shutdownNow();
      executor.close();
      if (!unsent.isEmpty()) {
          addResults(unsent);
      }
  }

  void main() {
      try {
          runLoop();
      } finally {
          endRunningCalls();
      }
  }
  ```

  ```php PHP
  function endRunningCalls(BackgroundTests $tests, Conversation $conversation): void
  {
      $unsent = $tests->takeFinished(0);
      $stoppedText = 'This tool call was stopped before it finished. Its outcome is unknown.';
      foreach ($tests->running as $toolUseId => [$process, , $package]) {
          proc_terminate($process);
          $unsent[] = ToolResultBlockParam::with(
              toolUseID: $toolUseId,
              content: "{$package}: {$stoppedText}",
              status: Status::FAILED,
          );
      }
      $tests->running = [];
      if ($unsent !== []) {
          $conversation->addResults($unsent);
      }
  }

  try {
      runLoop($client, $tools, $tests, $conversation);
  } finally {
      endRunningCalls($tests, $conversation);
  }
  ```

  ```ruby Ruby
  def end_running_calls
    unsent = take_finished(0)
    stopped_text = "This tool call was stopped before it finished. Its outcome is unknown."
    @running.each do |tool_use_id, (thread, package)|
      thread.kill
      unsent << {
        type: "tool_result",
        tool_use_id:,
        content: "#{package}: #{stopped_text}",
        status: "failed"
      }
    end
    @running.clear
    add_results(unsent) unless unsent.empty?
  end

  begin
    run_loop
  ensure
    end_running_calls
  end
  ```

  ```rust Rust
  async fn end_running_calls(conversation: &mut Conversation, running: &mut RunningCalls) {
      let mut unsent = running.take_finished(0).await;
      running.tasks.shutdown().await;
      unsent.extend(running.calls.drain().map(|(_, (tool_use_id, package))| {
          let text = format!(
              "{package}: This tool call was stopped before it finished. Its outcome is unknown."
          );
          ToolResultBlockParam::new(tool_use_id)
              .content(text)
              .status(Status::Failed)
      }));
      if !unsent.is_empty() {
          conversation.add_results(unsent);
      }
  }

  async fn start_loop(client: &Client) -> anyhow::Result<()> {
      let question = "Run the tests of the api package and tell me what failed.";
      let mut conversation = Conversation {
          messages: vec![MessageParam::user(question)],
          last_results: Vec::new(),
      };
      let mut running = RunningCalls::default();
      let outcome = run_loop(client, &mut conversation, &mut running).await;
      end_running_calls(&mut conversation, &mut running).await;
      outcome
  }
  ```
</CodeGroup>

## Menjalankan program

Jalankan program. Program ini mencetak blok `text` dari Claude. Dalam eksekusi yang umum, Claude memanggil `run_tests`, menunggu hasilnya, lalu melaporkan pengujian yang gagal. Untuk menunggu, Claude memanggil `wait` atau mengakhiri gilirannya, dan mungkin terlebih dahulu mengatakan bahwa pengujian sedang berjalan. Loop menangani keduanya. Pengganti sementara tersebut tidur selama 10 detik, sehingga laporan muncul setelah jeda.

Susunan kata laporan berbeda dari satu eksekusi ke eksekusi lainnya. Sebagai contoh:

```text Output wrap
The api test run has finished: 227 tests passed and 1 failed. The failing test is `test_login`. The results didn't include an error message or stack trace, so I can't tell yet why it failed.
```

Jika program malah mencetak `Claude stopped early: max_tokens`, naikkan `max_tokens` dalam loop dan jalankan program lagi. Jika program keluar dengan error 400, cari pesannya di [Error alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors).

## Apa yang Anda bangun

Anda membangun loop yang menjawab panggilan lambat dengan hasil running, menahan panggilan wait, mengirim hasil susulan, dan mengakhiri panggilan yang dihentikannya. Loop ini terus berjalan ketika Claude mengakhiri gilirannya saat ada panggilan yang berjalan.

Untuk menggunakan loop ini dalam aplikasi Anda sendiri, ubah hal-hal berikut:

* **Alat.** Ganti `run_tests` dan `list_packages` dengan alat Anda sendiri.
* **Pekerjaan lambat.** Berikan batas waktu pada pekerjaan lambat sehingga setiap panggilan berakhir. Pastikan bagian terakhir masih dapat menghentikan pekerjaan tersebut, termasuk proses anaknya.
* **Langkah berisiko.** Jika suatu alat mengambil langkah berisiko, seperti deploy atau pembayaran, ikuti [Tangani output alat asinkron dengan aman](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-async-tool-output-safely).
* **Error.** Jika alat cepat gagal atau alat lambat tidak dapat dimulai, jawab panggilan tersebut dengan hasil `failed`. Jangan biarkan error mengakhiri loop. Program akan kehilangan respons Claude dan hasil susulan apa pun yang akan dikirimnya. Panggilan yang memiliki hasil-hasil tersebut akan tetap `running`. Mengirim percakapan lagi kemudian dapat mengembalikan [error `unexpected tool_use_id`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors#unexpected-tool-use-id-found-in-tool-result-blocks).
* **Permintaan yang gagal.** 10 kali percobaan ulang program ini biasanya memakan waktu kurang dari satu menit, atau lebih lama jika API menyebutkan berapa lama harus menunggu. Jika percobaan terakhir juga gagal, atau SDK tidak mencoba ulang error tersebut, loop berakhir, dan bagian terakhir menghentikan pekerjaan yang sedang berjalan. Jika pekerjaan Anda harus bertahan lebih lama dari itu, tangkap error kelebihan beban dan error koneksi. Kemudian, kirim permintaan lagi selama ada panggilan yang sedang berjalan, dengan jeda dan batas.
* **Batas waktu.** Batas untuk satu penantian (di [Mendeklarasikan alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-loop#declare-the-tools)) dan batas setelah Claude mengakhiri gilirannya (di [Menulis loop](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-loop#write-the-loop)) adalah pilihan program ini. Tetapkan yang kedua lebih lama daripada waktu yang dibutuhkan alat Anda yang paling lambat.
* **Output.** Output `run_tests` dimulai dengan nama paket. Dalam alat Anda sendiri, ulangi apa yang mengidentifikasi pekerjaan tersebut, juga dalam error: lihat [Jawab panggilan dengan hasil running](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#answer-a-call-with-a-running-result).
* **Teks dari luar.** Output nyata, seperti log pengujian, dapat membawa teks dari luar kendali Anda: ikuti [Perlakukan output alat sebagai tidak tepercaya](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-async-tool-output-safely#treat-tool-output-as-untrusted).
* **Hasil.** Jika Anda mengirim pembaruan progres, ubah kode yang menunggu dan mengumpulkan hasil. Kode tersebut hanya menangani panggilan yang selesai, jadi buat kode tersebut juga menangani output baru. Kemudian, ubah helper yang menambahkan hasil: ikuti [Setelah respons yang Anda hilangkan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-async-tool-calls#after-a-response-that-you-leave-out). Helper harus membedakan hasil running pertama suatu panggilan dari pembaruan progres, dan `status` sama pada keduanya. Jika helper melewatkan suatu pembaruan, simpan output-nya dan jangan kirim permintaan.
* **Pesan pengguna.** Program ini mengirim satu pesan dari pengguna di awal. Helper yang menambahkan hasil hanya mengharapkan hasil dalam pesan terakhir, dan helper tersebut membangun ulang pesan itu. Untuk menerima lebih banyak pesan, simpan teks pengguna terpisah dari hasil. Minta helper membangun setiap pesan `user` dan menempatkan teks setelah hasil.
* **Menunggu.** Berhentilah menunggu ketika pengguna mengirim pesan. Lakukan ini baik saat penahanan maupun setelah Claude mengakhiri gilirannya. [Jawab panggilan wait](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#answer-a-wait-call) dan [Lanjutkan setelah Claude mengakhiri gilirannya](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#continue-after-claude-ends-its-turn) menjelaskan apa yang harus dikirim.
* **Percakapan.** Untuk mengirim percakapan lagi nanti, simpan `messages` tepat setelah bagian terakhir mengakhiri panggilan, bahkan jika loop gagal.

## Langkah selanjutnya

<CardGroup cols={3}>
  <Card title="Penggunaan alat paralel" icon="grid" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/parallel-tool-use">
    Tangani respons di mana Claude memanggil beberapa alat, yang sebagian di antaranya dapat bersifat asinkron.
  </Card>

  <Card title="Menangani panggilan alat" icon="wrench" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-tool-calls">
    Baca blok `tool_use` dan format blok `tool_result` untuk panggilan yang langsung selesai.
  </Card>

  <Card title="Alasan berhenti dan fallback" icon="hammer" href="https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons">
    Tangani alasan berhenti yang mengakhiri loop lebih awal, seperti `max_tokens` dan `refusal`.
  </Card>
</CardGroup>
