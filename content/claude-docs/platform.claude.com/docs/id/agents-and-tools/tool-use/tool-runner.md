---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: 5a81ad0711fbadf487cedb110ffcb5182c0cb0a51596404df6040a138b01cfab
---

---
title: Tool runner (SDK)
url: https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner
description: Gunakan tool runner SDK untuk menangani loop agentik, pembungkusan error, dan keamanan tipe secara otomatis.
featureMetadata:
  status: beta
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
    Claude API: beta
    Amazon Bedrock: beta
    Amazon Bedrock (bedrock-runtime): beta
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

Tool runner menangani “agentic loop” (loop agentik), pembungkusan error, dan “type safety” (keamanan tipe) sehingga Anda tidak perlu melakukannya sendiri. Ketika Anda memerlukan persetujuan human-in-the-loop, logging kustom, atau eksekusi bersyarat, gunakan [loop manual](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-tool-calls) sebagai gantinya.

Alih-alih menangani pemanggilan alat, hasil alat, dan manajemen percakapan secara manual, tool runner secara otomatis:

* Menjalankan alat ketika Claude memanggilnya
* Menangani siklus permintaan/respons
* Mengelola status percakapan
* Menyediakan keamanan tipe dan validasi

Tool runner tersedia di [Python SDK](https://github.com/anthropics/anthropic-sdk-python/blob/main/tools.md), [TypeScript SDK](https://github.com/anthropics/anthropic-sdk-typescript/blob/main/helpers.md#tool-helpers), [C# SDK](https://github.com/anthropics/anthropic-sdk-csharp/blob/main/examples/ToolRunnerExample/Program.cs), [Go SDK](https://github.com/anthropics/anthropic-sdk-go/blob/main/tools.md), [Java SDK](https://github.com/anthropics/anthropic-sdk-java/blob/main/anthropic-java-example/src/main/java/com/anthropic/example/BetaToolRunnerRunnableToolExample.java), [PHP SDK](https://github.com/anthropics/anthropic-sdk-php/blob/main/examples/beta/beta_tool_runner.php), dan [Ruby SDK](https://github.com/anthropics/anthropic-sdk-ruby/blob/main/helpers.md#3-auto-looping-tool-runner-beta).

## Penggunaan dasar

Definisikan alat menggunakan helper SDK, lalu gunakan tool runner untuk menjalankannya.

Bergantung pada signature alat di SDK, sebuah alat mengembalikan hasilnya sebagai string atau sebagai blok konten (blok teks, gambar, atau dokumen), sehingga sebuah alat dapat mengembalikan hasil multimodal. String yang dikembalikan menjadi satu blok konten teks. Untuk mengembalikan data terstruktur, seperti objek JSON atau angka, enkode terlebih dahulu sebagai string.

<Tabs exclude="shell">
  <Tab title="Python">
    Gunakan decorator `@beta_tool` untuk mendefinisikan alat dengan type hint dan docstring.

    <Note>
      Jika Anda menggunakan klien async, ganti `@beta_tool` dengan `@beta_async_tool` dan definisikan fungsi dengan `async def`.
    </Note>

    ```python
    import json
    from anthropic import Anthropic, beta_tool

    client = Anthropic()


    @beta_tool
    def get_weather(location: str, unit: str = "fahrenheit") -> str:
        """Get the current weather in a given location.

        Args:
            location: The city and state, e.g. San Francisco, CA
            unit: Temperature unit, either 'celsius' or 'fahrenheit'
        """
        return json.dumps({"temperature": "20°C", "condition": "Sunny"})


    @beta_tool
    def calculate_sum(a: int, b: int) -> str:
        """Add two numbers together.

        Args:
            a: First number
            b: Second number
        """
        return str(a + b)


    runner = client.beta.messages.tool_runner(
        model="claude-opus-5-6",
        max_tokens=1024,
        tools=[get_weather, calculate_sum],
        messages=[
            {
                "role": "user",
                "content": "What's the weather like in Paris? Also, what's 15 + 27?",
            }
        ],
    )
    for message in runner:
        print(message)
    ```

    Decorator `@beta_tool` memeriksa argumen fungsi dan docstring untuk menurunkan skema JSON bagi Anda.
  </Tab>

  <Tab title="TypeScript">
    Gunakan `betaZodTool()` untuk definisi alat yang aman secara tipe dengan validasi Zod, atau `betaTool()` untuk definisi berbasis JSON Schema.

    TypeScript menawarkan dua pendekatan untuk mendefinisikan alat:

    **Menggunakan Zod (direkomendasikan):** Gunakan `betaZodTool()` untuk definisi alat yang aman tipe dengan validasi Zod (memerlukan Zod 3.25.0 atau lebih tinggi):

    ```typescript
    import Anthropic from "@anthropic-ai/sdk";
    import { betaZodTool } from "@anthropic-ai/sdk/helpers/beta/zod";
    import { z } from "zod";

    const client = new Anthropic();

    const getWeatherTool = betaZodTool({
      name: "get_weather",
      description: "Get the current weather in a given location",
      inputSchema: z.object({
        location: z.string().describe("The city and state, e.g. San Francisco, CA"),
        unit: z.enum(["celsius", "fahrenheit"]).default("fahrenheit").describe("Temperature unit")
      }),
      run: async (input) => {
        return JSON.stringify({ temperature: "20°C", condition: "Sunny" });
      }
    });

    const finalMessage = await client.beta.messages.toolRunner({
      model: "claude-opus-5-6",
      max_tokens: 1024,
      tools: [getWeatherTool],
      messages: [{ role: "user", content: "What's the weather like in Paris?" }]
    });

    for (const block of finalMessage.content) {
      if (block.type === "text") {
        console.log(block.text);
      }
    }
    ```

    **Menggunakan JSON Schema:** Gunakan `betaTool()` untuk definisi alat yang aman tipe tanpa Zod:

    <Note>
      Input yang dihasilkan oleh Claude tidak divalidasi saat runtime. Lakukan validasi di dalam fungsi `run` jika diperlukan.
    </Note>

    ```typescript
    import Anthropic from "@anthropic-ai/sdk";
    import { betaTool } from "@anthropic-ai/sdk/helpers/beta/json-schema";

    const client = new Anthropic();

    const calculateSumTool = betaTool({
      name: "calculate_sum",
      description: "Add two numbers together",
      inputSchema: {
        type: "object",
        properties: {
          a: { type: "number", description: "First number" },
          b: { type: "number", description: "Second number" }
        },
        required: ["a", "b"]
      },
      run: async (input) => {
        return String(input.a + input.b);
      }
    });

    const finalMessage = await client.beta.messages.toolRunner({
      model: "claude-opus-5-6",
      max_tokens: 1024,
      tools: [calculateSumTool],
      messages: [{ role: "user", content: "What's 15 + 27?" }]
    });

    for (const block of finalMessage.content) {
      if (block.type === "text") {
        console.log(block.text);
      }
    }
    ```
  </Tab>

  <Tab title="C#">
    Definisikan setiap alat sebagai `BetaRunnableTool`, dengan menyediakan `Definition` berisi skema JSON dan delegate `Run` yang dijalankan ketika Claude memanggil alat tersebut.

    ```csharp
    using System.Text.Json;
    using Anthropic;
    using Anthropic.Helpers.Beta;
    using Anthropic.Models.Beta.Messages;
    using MessageCreateParams = Anthropic.Models.Beta.Messages.MessageCreateParams;
    using InputSchema = Anthropic.Models.Beta.Messages.InputSchema;
    using Model = Anthropic.Models.Messages.Model;

    var client = new AnthropicClient();

    var getWeatherTool = new BetaRunnableTool
    {
        Name = "get_weather",
        Definition = new BetaTool
        {
            Name = "get_weather",
            Description = "Get the current weather in a given location.",
            InputSchema = new InputSchema
            {
                Properties = new Dictionary<string, JsonElement>
                {
                    ["location"] = JsonSerializer.SerializeToElement(
                        new { type = "string", description = "The city and state, e.g. San Francisco, CA" }
                    ),
                },
                Required = ["location"],
            },
        },
        Run = (toolUse, _) =>
        {
            var location = toolUse.Input["location"].GetString();
            return Task.FromResult<BetaToolResultBlockParamContent>(
                $"Weather in {location}: 20°C, sunny"
            );
        },
    };

    var calculateSumTool = new BetaRunnableTool
    {
        Name = "calculate_sum",
        Definition = new BetaTool
        {
            Name = "calculate_sum",
            Description = "Add two numbers together.",
            InputSchema = new InputSchema
            {
                Properties = new Dictionary<string, JsonElement>
                {
                    ["a"] = JsonSerializer.SerializeToElement(new { type = "number" }),
                    ["b"] = JsonSerializer.SerializeToElement(new { type = "number" }),
                },
                Required = ["a", "b"],
            },
        },
        Run = (toolUse, _) =>
        {
            var a = toolUse.Input["a"].GetDouble();
            var b = toolUse.Input["b"].GetDouble();
            return Task.FromResult<BetaToolResultBlockParamContent>($"{a + b}");
        },
    };

    var runner = client.Beta.Messages.ToolRunner(
        new MessageCreateParams
        {
            Model = Model.ClaudeOpus5_6,
            MaxTokens = 1024,
            Messages =
            [
                new BetaUserMessageParam
                {
                    Content = "What's the weather like in Paris? Also, what's 15 + 27?",
                },
            ],
        },
        [getWeatherTool, calculateSumTool]
    );

    await foreach (var message in runner)
    {
        Console.WriteLine(message);
    }
    ```
  </Tab>

  <Tab title="Go">
    Definisikan alat dengan `toolrunner.NewBetaToolFromJSONSchema`. Tipe input handler adalah struct dengan tag `jsonschema:`. SDK melakukan refleksi terhadapnya untuk menghasilkan skema JSON.

    ```go
    package main

    import (
    	"context"
    	"fmt"
    	"log"

    	"github.com/anthropics/anthropic-sdk-go/v2"
    	"github.com/anthropics/anthropic-sdk-go/v2/toolrunner"
    )

    type GetWeatherInput struct {
    	Location string `json:"location" jsonschema:"required" jsonschema_description:"The city and state, for example, San Francisco, CA"`
    	Unit     string `json:"unit,omitempty" jsonschema:"enum=celsius,enum=fahrenheit,description=Temperature unit"`
    }

    type CalculateSumInput struct {
    	A int `json:"a" jsonschema:"required,description=First number"`
    	B int `json:"b" jsonschema:"required,description=Second number"`
    }

    func main() {
    	client := anthropic.NewClient()
    	ctx := context.Background()

    	getWeather, err := toolrunner.NewBetaToolFromJSONSchema(
    		"get_weather",
    		"Get the current weather in a given location.",
    		func(ctx context.Context, input GetWeatherInput) (anthropic.BetaToolResultBlockParamContentUnion, error) {
    			return anthropic.BetaToolResultBlockParamContentUnion{
    				OfText: &anthropic.BetaTextBlockParam{Text: "20°C, Sunny"},
    			}, nil
    		},
    	)
    	if err != nil {
    		log.Fatal(err)
    	}

    	calculateSum, err := toolrunner.NewBetaToolFromJSONSchema(
    		"calculate_sum",
    		"Add two numbers together.",
    		func(ctx context.Context, input CalculateSumInput) (anthropic.BetaToolResultBlockParamContentUnion, error) {
    			return anthropic.BetaToolResultBlockParamContentUnion{
    				OfText: &anthropic.BetaTextBlockParam{Text: fmt.Sprintf("%d", input.A+input.B)},
    			}, nil
    		},
    	)
    	if err != nil {
    		log.Fatal(err)
    	}

    	runner := client.Beta.Messages.NewToolRunner(
    		[]anthropic.BetaTool{getWeather, calculateSum},
    		anthropic.BetaToolRunnerParams{
    			BetaMessageNewParams: anthropic.BetaMessageNewParams{
    				Model:     anthropic.ModelClaudeOpus5_6,
    				MaxTokens: 1024,
    				Messages: []anthropic.BetaMessageParam{
    					anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(
    						"What's the weather like in Paris? Also, what's 15 + 27?",
    					)),
    				},
    			},
    		},
    	)

    	for message, err := range runner.All(ctx) {
    		if err != nil {
    			log.Fatal(err)
    		}
    		fmt.Println(message)
    	}
    }
    ```

    Tag struct `jsonschema:` menghasilkan skema input. Sebagai contoh, `CalculateSumInput` menjadi:

    ```json
    {
      "name": "calculate_sum",
      "description": "Add two numbers together.",
      "input_schema": {
        "type": "object",
        "properties": {
          "a": { "type": "integer", "description": "First number" },
          "b": { "type": "integer", "description": "Second number" }
        },
        "required": ["a", "b"]
      }
    }
    ```
  </Tab>

  <Tab title="Java">
    Definisikan setiap alat sebagai `BetaRunnableTool` yang memasangkan kelas input dengan fungsi yang dijalankan ketika Claude memanggil alat tersebut. Beri anotasi `@JsonClassDescription` pada kelas input untuk deskripsi alat, dan `@JsonPropertyDescription` pada setiap field publik untuk deskripsi parameter. SDK menurunkan skema JSON, nama alat (nama kelas dalam format snake-case), dan parsing input dari kelas tersebut, serta menandai alat dengan `strict: true` ([penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use)).

    Fungsi tersebut menerima input yang telah di-parse sebagai instance dari kelas itu dan mengembalikan `BetaToolResultBlockParam.Content`. Untuk mengembalikan teks, bungkus dengan `BetaToolResultBlockParam.Content.ofString()`. Karena fungsi tersebut adalah lambda, fungsi itu dapat menggunakan objek dari aplikasi Anda, seperti `WeatherService` pada contoh berikut.

    ```java
    import com.anthropic.client.AnthropicClient;
    import com.anthropic.client.okhttp.AnthropicOkHttpClient;
    import com.anthropic.helpers.BetaRunnableTool;
    import com.anthropic.helpers.BetaToolRunner;
    import com.anthropic.models.beta.messages.BetaMessage;
    import com.anthropic.models.beta.messages.BetaToolResultBlockParam;
    import com.anthropic.models.beta.messages.MessageCreateParams;
    import com.anthropic.models.messages.Model;
    import com.fasterxml.jackson.annotation.JsonClassDescription;
    import com.fasterxml.jackson.annotation.JsonPropertyDescription;

    @JsonClassDescription("Get the current weather in a given location")
    static class GetWeather {
        @JsonPropertyDescription("The city and state, e.g. San Francisco, CA")
        public String location;

        @JsonPropertyDescription("Temperature unit, either 'celsius' or 'fahrenheit'")
        public String unit;
    }

    @JsonClassDescription("Add two numbers together")
    static class CalculateSum {
        @JsonPropertyDescription("First number")
        public double a;

        @JsonPropertyDescription("Second number")
        public double b;
    }

    // Mewakili kelas yang sudah ada di aplikasi Anda,
    // seperti klien database atau wrapper API.
    static class WeatherService {
        String currentWeather(String location, String unit) {
            return "{\"temperature\": \"20°C\", \"condition\": \"Sunny\"}";
        }
    }

    void main() {
        AnthropicClient client = AnthropicOkHttpClient.fromEnv();
        WeatherService weatherService = new WeatherService();

        // Lambda dapat menggunakan weatherService.
        BetaRunnableTool getWeather = BetaRunnableTool.of(
            GetWeather.class,
            input -> BetaToolResultBlockParam.Content.ofString(
                weatherService.currentWeather(input.location, input.unit)));

        BetaRunnableTool calculateSum = BetaRunnableTool.of(
            CalculateSum.class,
            input -> BetaToolResultBlockParam.Content.ofString(
                String.valueOf(input.a + input.b)));

        BetaToolRunner runner = client.beta()
            .messages()
            .toolRunner(MessageCreateParams.builder()
                .model(Model.CLAUDE_OPUS_5_6)
                .maxTokens(1024)
                .addUserMessage("What's the weather like in Paris? Also, what's 15 + 27?")
                .addTool(getWeather)
                .addTool(calculateSum)
                .build());

        for (BetaMessage message : runner) {
            IO.println(message);
        }
    }
    ```

    Nama kelas `CalculateSum` menjadi nama alat `calculate_sum`, dan SDK menghasilkan skema JSON dari field yang dianotasi:

    ```json
    {
      "name": "calculate_sum",
      "description": "Add two numbers together",
      "input_schema": {
        "type": "object",
        "properties": {
          "a": { "description": "First number", "type": "number" },
          "b": { "description": "Second number", "type": "number" }
        },
        "required": ["a", "b"],
        "additionalProperties": false
      },
      "strict": true
    }
    ```
  </Tab>

  <Tab title="PHP">
    Definisikan setiap alat sebagai `BetaRunnableTool` yang memasangkan definisi skema JSON alat dengan closure yang menjalankannya.

    ```php
    <?php

    use Anthropic\Client;
    use Anthropic\Beta\Messages\BetaTextBlock;
    use Anthropic\Beta\Messages\BetaToolUseBlock;
    use Anthropic\Lib\Tools\BetaRunnableTool;
    use Anthropic\Messages\Model;

    $client = new Client();

    $getWeather = new BetaRunnableTool(
        definition: [
            'name' => 'get_weather',
            'description' => 'Get the current weather in a given location.',
            'input_schema' => [
                'type' => 'object',
                'properties' => [
                    'location' => [
                        'type' => 'string',
                        'description' => 'The city and state, e.g. San Francisco, CA',
                    ],
                    'unit' => [
                        'type' => 'string',
                        'enum' => ['celsius', 'fahrenheit'],
                    ],
                ],
                'required' => ['location'],
            ],
        ],
        run: fn (array $input): string => json_encode([
            'temperature' => '20°C',
            'condition' => 'Sunny',
        ]),
    );

    $calculateSum = new BetaRunnableTool(
        definition: [
            'name' => 'calculate_sum',
            'description' => 'Add two numbers together.',
            'input_schema' => [
                'type' => 'object',
                'properties' => [
                    'a' => ['type' => 'number', 'description' => 'First number'],
                    'b' => ['type' => 'number', 'description' => 'Second number'],
                ],
                'required' => ['a', 'b'],
            ],
        ],
        run: fn (array $input): string => (string) ($input['a'] + $input['b']),
    );

    $runner = $client->beta->messages->toolRunner(
        maxTokens: 1024,
        messages: [
            ['role' => 'user', 'content' => "What's the weather like in Paris? Also, what's 15 + 27?"],
        ],
        model: Model::CLAUDE_OPUS_5_6,
        tools: [$getWeather, $calculateSum],
    );

    foreach ($runner as $message) {
        foreach ($message->content as $block) {
            switch (true) {
                case $block instanceof BetaTextBlock:
                    echo $block->text, "\n";
                    break;
                case $block instanceof BetaToolUseBlock:
                    echo "[Tool call: {$block->name}]\n";
                    break;
            }
        }
    }
    ```
  </Tab>

  <Tab title="Ruby">
    Gunakan kelas `Anthropic::BaseTool` untuk mendefinisikan alat dengan skema input bertipe.

    ```ruby
    require "anthropic"

    # Inisialisasi klien
    client = Anthropic::Client.new

    # Definisikan skema input
    class GetWeatherInput < Anthropic::BaseModel
      required :location, String, doc: "The city and state, e.g. San Francisco, CA"
      optional :unit, Anthropic::InputSchema::EnumOf["celsius", "fahrenheit"],
               doc: "Temperature unit"
    end

    # Definisikan alat
    class GetWeather < Anthropic::BaseTool
      doc "Get the current weather in a given location"
      input_schema GetWeatherInput

      def call(input)
        # Dalam implementasi lengkap, Anda akan memanggil API cuaca di sini
        JSON.generate({temperature: "20°C", condition: "Sunny"})
      end
    end

    class CalculateSumInput < Anthropic::BaseModel
      required :a, Integer, doc: "First number"
      required :b, Integer, doc: "Second number"
    end

    class CalculateSum < Anthropic::BaseTool
      doc "Add two numbers together"
      input_schema CalculateSumInput

      def call(input)
        (input.a + input.b).to_s
      end
    end

    # Gunakan tool runner
    runner = client.beta.messages.tool_runner(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 1024,
      tools: [GetWeather.new, CalculateSum.new],
      messages: [
        {role: "user", content: "What's the weather like in Paris? Also, what's 15 + 27?"}
      ]
    )

    runner.each_message do |message|
      message.content.each do |block|
        puts block.text if block.is_a?(Anthropic::Beta::BetaTextBlock)
      end
    end
    ```

    Kelas `Anthropic::BaseTool` menggunakan metode `doc` untuk deskripsi alat dan `input_schema` untuk mendefinisikan parameter yang diharapkan. SDK secara otomatis mengonversinya ke format skema JSON yang sesuai.
  </Tab>

  <Tab title="Rust">
    Rust SDK tidak memiliki tool runner. Gunakan [loop manual](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-tool-calls) sebagai gantinya.
  </Tab>
</Tabs>

Tool runner tidak mendukung [alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools), yaitu fitur Messages API yang memungkinkan Claude tetap bekerja selagi alat yang lambat berjalan. Fitur ini tidak terkait dengan fungsi async dalam kode Anda, seperti fungsi alat yang Anda definisikan sebagai async. Dengan tool runner, Claude menunggu hasil dari setiap alat. Runner menjawab panggilan ke [alat wait](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#declare-the-wait-tool) milik fitur tersebut dengan error-nya untuk alat yang tidak dikenal, seperti `Error: Tool 'wait' not found`. Fungsi alat juga tidak dapat mengembalikan hasil yang menyatakan bahwa alat tersebut masih berjalan. Untuk menggunakan alat asinkron, tulis loop sendiri seperti pada [Membangun loop alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-loop).

## Melakukan iterasi pada tool runner

Tool runner adalah iterable yang menghasilkan pesan dari Claude. Pada setiap iterasi, runner memeriksa apakah Claude meminta penggunaan alat. Jika ya, runner menjalankan alat tersebut dan mengirim hasilnya kembali ke Claude secara otomatis, lalu menghasilkan pesan berikutnya dari Claude untuk melanjutkan loop Anda.

Anda dapat mengakhiri loop pada iterasi mana pun dengan pernyataan `break`. Runner terus melakukan loop hingga Claude mengembalikan pesan tanpa penggunaan alat, atau hingga mencapai `max_iterations` (csharp, php: `maxIterations`; java: `.maxIterations()`; go: `MaxIterations`) jika Anda mengaturnya.

Jika Anda tidak memerlukan pesan perantara, Anda dapat memperoleh pesan akhir secara langsung:

<Tabs exclude="shell">
  <Tab title="Python">
    Gunakan `runner.until_done()` untuk mendapatkan pesan akhir.

    ```python
    client = anthropic.Anthropic()
    # ...
    runner = client.beta.messages.tool_runner(
        model="claude-opus-5-6",
        max_tokens=1024,
        tools=[get_weather, calculate_sum],
        messages=[
            {
                "role": "user",
                "content": "What's the weather like in Paris? Also, what's 15 + 27?",
            }
        ],
    )
    final_message = runner.until_done()
    for block in final_message.content:
        if block.type == "text":
            print(block.text)
    ```
  </Tab>

  <Tab title="TypeScript">
    Lakukan `await` pada runner untuk mendapatkan pesan akhir.

    ```typescript
    const client = new Anthropic();
    // ...
    const runner = client.beta.messages.toolRunner({
      model: "claude-opus-5-6",
      max_tokens: 1024,
      tools: [getWeatherTool, calculateSumTool],
      messages: [
        { role: "user", content: "What's the weather like in Paris? Also, what's 15 + 27?" }
      ]
    });

    const finalMessage = await runner;
    for (const block of finalMessage.content) {
      if (block.type === "text") {
        console.log(block.text);
      }
    }
    ```
  </Tab>

  <Tab title="C#">
    Gunakan `runner.RunUntilDoneAsync()` untuk mendapatkan pesan akhir.

    ```csharp
    var client = new AnthropicClient();
    // ...
    var runner = client.Beta.Messages.ToolRunner(
        new MessageCreateParams
        {
            Model = Model.ClaudeOpus5_6,
            MaxTokens = 1024,
            Messages =
            [
                new BetaUserMessageParam
                {
                    Content = "What's the weather like in Paris? Also, what's 15 + 27?",
                },
            ],
        },
        [getWeatherTool, calculateSumTool]
    );

    var finalMessage = await runner.RunUntilDoneAsync();
    foreach (var block in finalMessage.Content)
    {
        if (block.TryPickText(out var textBlock))
        {
            Console.WriteLine(textBlock.Text);
        }
    }
    ```
  </Tab>

  <Tab title="Go">
    Gunakan `runner.RunToCompletion(ctx)` untuk mendapatkan pesan akhir.

    ```go
    client := anthropic.NewClient()
    ctx := context.Background()
    // ...
    runner := client.Beta.Messages.NewToolRunner(
    	[]anthropic.BetaTool{getWeather, calculateSum},
    	anthropic.BetaToolRunnerParams{
    		BetaMessageNewParams: anthropic.BetaMessageNewParams{
    			Model:     anthropic.ModelClaudeOpus5_6,
    			MaxTokens: 1024,
    			Messages: []anthropic.BetaMessageParam{
    				anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(
    					"What's the weather like in Paris? Also, what's 15 + 27?",
    				)),
    			},
    		},
    	},
    )

    finalMessage, err := runner.RunToCompletion(ctx)
    if err != nil {
    	log.Fatal(err)
    }
    for _, block := range finalMessage.Content {
    	if textBlock, ok := block.AsAny().(anthropic.BetaTextBlock); ok {
    		fmt.Println(textBlock.Text)
    	}
    }
    ```
  </Tab>

  <Tab title="Java">
    Java SDK tidak memiliki pintasan `until_done()`. Lakukan iterasi hingga habis dan simpan pesan terakhir.

    ```java
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    BetaToolRunner runner = client.beta()
        .messages()
        .toolRunner(MessageCreateParams.builder()
            .model(Model.CLAUDE_OPUS_5_6)
            .maxTokens(1024)
            .addUserMessage("What's the weather like in Paris? Also, what's 15 + 27?")
            .addTool(getWeather)
            .addTool(calculateSum)
            .build());

    BetaMessage finalMessage = null;
    for (BetaMessage message : runner) {
        finalMessage = message;
    }
    for (BetaContentBlock block : finalMessage.content()) {
        block.text().ifPresent(textBlock -> IO.println(textBlock.text()));
    }
    ```
  </Tab>

  <Tab title="PHP">
    Gunakan `runUntilDone()` untuk mendapatkan pesan akhir.

    ```php
    $client = new Client();
    // ...
    $runner = $client->beta->messages->toolRunner(
        maxTokens: 1024,
        messages: [
            ['role' => 'user', 'content' => "What's the weather like in Paris? Also, what's 15 + 27?"],
        ],
        model: Model::CLAUDE_OPUS_5_6,
        tools: [$getWeather, $calculateSum],
    );

    $finalMessage = $runner->runUntilDone();
    foreach ($finalMessage->content as $block) {
        if ($block->type === 'text') {
            echo $block->text, "\n";
        }
    }
    ```
  </Tab>

  <Tab title="Ruby">
    Gunakan `runner.run_until_finished` untuk mendapatkan semua pesan.

    ```ruby
    client = Anthropic::Client.new
    # ...
    runner = client.beta.messages.tool_runner(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 1024,
      tools: [GetWeather.new, CalculateSum.new],
      messages: [
        {role: "user", content: "What's the weather like in Paris? Also, what's 15 + 27?"}
      ]
    )

    all_messages = runner.run_until_finished
    all_messages.each { |msg| puts msg.content }
    ```
  </Tab>

  <Tab title="Rust">
    Rust SDK tidak memiliki tool runner. Gunakan [loop manual](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-tool-calls) sebagai gantinya.
  </Tab>
</Tabs>

## Penggunaan lanjutan

Di dalam loop, Anda dapat membaca setiap pesan respons dan memodifikasi status runner sebelum panggilan API berikutnya. Setiap iterasi mengikuti siklus hidup berikut:

1. Runner mengirim permintaan ke Messages API dengan statusnya saat ini.

2. Runner menghasilkan pesan respons ke badan loop Anda.

3. Badan loop Anda dijalankan. Anda dapat membaca pesan dan secara opsional memodifikasi status runner.

4. Ketika badan loop Anda selesai, runner memeriksa apakah Anda memodifikasi riwayat pesannya.

   * **Jika Anda tidak memodifikasi riwayat pesan:** Jika pesan berisi pemanggilan alat, runner menambahkan pesan asisten dan hasil alat, lalu melanjutkan. Jika tidak ada pemanggilan alat, loop berakhir.
   * **Jika Anda memodifikasi riwayat pesan:** Runner melewati penambahan otomatisnya dan menggunakan status Anda tanpa perubahan. Lihat [Mengambil alih riwayat pesan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner#taking-over-message-history).

```mermaid
sequenceDiagram
  accTitle: The tool runner loop
  accDescr: In each iteration, the tool runner sends a request with the current state to the Messages API. It receives the response message and yields it to your code. Your loop body runs, then the tool runner resumes. If the message history is unchanged and there are tool calls, it appends the assistant message and the tool results and continues. If there are none, it exits the loop. If the message history changed, it uses your state unchanged.
  participant U as Your code
  participant TR as ToolRunner
  participant API as Messages API

  loop For each iteration
    TR->>API: Send request with current state
    API-->>TR: Response message
    TR-->>U: Yield message
    note over U: Your loop body runs
    U->>TR: Resume
    alt Message history unchanged
      TR->>TR: If tool calls, append assistant<br/>message + tool results and continue.<br/>If none, exit the loop
    else Message history changed
      TR->>TR: Use your state unchanged
    end
  end
```

### Ketika output tidak cocok dengan skemanya

Dalam kasus yang jarang terjadi, respons mungkin tidak cocok dengan skema Anda. Pada model yang lebih baru dari Claude 5.5, sebuah alasan berhenti dapat memberi tahu Anda kapan hal itu terjadi. Pada alasan berhenti tersebut, runner keluar dari loop, kecuali kode Anda mengubah pesan pada giliran tersebut. Dengan format output JSON, runner dapat memunculkan error parsing sebagai gantinya. Periksa pesan akhir untuk alasan berhenti `schema_enforcement_failed`. Untuk mencoba ulang, mulai runner baru tanpa giliran tersebut. Untuk mempelajari lebih lanjut, lihat [Pemecahan masalah output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting#schema-enforcement-failed).

Runner tidak menjalankan pemanggilan alat dari giliran yang gagal, kecuali dalam kasus berikut:

* Versi SDK yang dirilis sebelum 26 Agustus 2026 dapat menjalankannya, bahkan pemanggilan yang belum selesai. Gunakan [versi terbaru SDK Anda](https://platform.claude.com/docs/id/cli-sdks-libraries/overview#latest-versions).
* Di Python dan TypeScript, `generate_tool_call_response()` (typescript: `generateToolResponse()`) menjalankannya. Panggil hanya ketika alasan berhenti adalah `tool_use`.
* Di TypeScript dan PHP, runner menjalankannya jika Anda menambahkan giliran tersebut sebagai pesan terakhir dengan `pushMessages()` atau `setMessagesParams()`. Jangan sertakan giliran tersebut.
* Di Python dan TypeScript, pemanggilan yang lengkap dapat berjalan sebelum giliran berhenti jika Anda mengaktifkan `run_tools_eagerly` (typescript: `runToolsEagerly`). Biarkan nonaktif untuk alat yang memiliki efek samping.

Jika Anda menjalankan pemanggilan di kode Anda sendiri, periksa terlebih dahulu bahwa alasan berhenti adalah `tool_use`.

Di tempat [thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads) tersedia, runner menggunakan thread secara default. Dalam kasus yang jarang ini, beberapa stream di sana berakhir dengan error API. Lihat [Setelah output yang tidak cocok](https://platform.claude.com/docs/id/build-with-claude/message-threads#after-output-that-does-not-match) di Thread pesan. Untuk berjalan tanpa thread, lihat [Metode helper lainnya](https://platform.claude.com/docs/id/build-with-claude/message-threads#sdk-helper-more) di halaman yang sama.

### Mengambil alih riwayat pesan

Secara default, runner mengelola status percakapan untuk Anda: setelah setiap giliran pemanggilan alat, runner menambahkan pesan asisten dan hasil alat apa pun ke riwayat pesannya sendiri. Anda mengambil alih riwayat pesan ketika Anda ingin mencoba ulang suatu giliran (membuang respons dan mengirim ulang), menyisipkan pesan lanjutan, atau membangun hasil alat sendiri.

Anda mengambil alih dengan memodifikasi pesan runner dari dalam badan loop. Metode persisnya bergantung pada SDK. Lihat tab per bahasa berikut ini.

Ketika Anda mengambil alih untuk suatu iterasi, runner tidak menambahkan pesan asisten atau hasil alat dari giliran tersebut. Anda menjadi bertanggung jawab untuk menjaga agar percakapan tetap valid. Tambahkan sendiri pesan asisten dan hasil alat jika Anda ingin giliran tersebut dihitung. Ubah status hanya secara bersyarat, agar loop tetap dapat berhenti ketika tidak ada pemanggilan alat. Untuk membatasi loop, berikan `max_iterations` (csharp, php: `maxIterations`; java: `.maxIterations()`; go: `MaxIterations`).

<Tabs exclude="shell">
  <Tab title="Python">
    Gunakan `generate_tool_call_response()` untuk memeriksa atau menghitung hasil alat. Memanggil `append_messages()` di dalam loop memberi tahu runner bahwa Anda mengelola riwayat sendiri, jadi sertakan pesan asisten dan hasil alat dalam apa yang Anda tambahkan.

    ```python
    runner = client.beta.messages.tool_runner(
        model="claude-opus-5-6",
        max_tokens=1024,
        max_iterations=10,
        tools=[get_weather],
        messages=[{"role": "user", "content": "What's the weather in San Francisco?"}],
    )

    for message in runner:
        if message.stop_reason != "tool_use":
            continue

        tool_response = runner.generate_tool_call_response()
        if tool_response is not None:
            # append_messages() menandai state sebagai termodifikasi, sehingga runner melewati
            # penambahan otomatisnya untuk iterasi ini. Tambahkan sendiri pesan asisten dan
            # hasil alat, ditambah tindak lanjut apa pun.
            runner.append_messages(
                message,
                tool_response,
                {"role": "user", "content": "Please be concise."},
            )
        # Jika tidak ada panggilan alat, biarkan state tidak berubah agar loop berhenti.
    ```

    Untuk mengubah parameter permintaan seperti `max_tokens` tanpa mengambil alih riwayat pesan, gunakan `set_messages_params()`. Runner tetap menambahkan pesan asisten dan hasil alat secara otomatis.

    ```python
    for message in runner:
        runner.set_messages_params(lambda params: {**params, "max_tokens": 2048})
    ```
  </Tab>

  <Tab title="TypeScript">
    Gunakan `runner.params` untuk membaca parameter permintaan saat ini dan `setMessagesParams()` untuk menggantinya. Memanggil `setMessagesParams()` atau `pushMessages()` di dalam loop memberi tahu runner bahwa Anda mengelola status sendiri: pesan asisten dan hasil alat dari iterasi ini dibuang, dan permintaan berikutnya dikirim dengan status Anda.

    Contoh berikut mencoba ulang respons yang terpotong dengan anggaran `max_tokens` yang lebih besar.

    ```typescript
    const runner = client.beta.messages.toolRunner({
      model: "claude-opus-5-6",
      max_tokens: 1024,
      max_iterations: 10,
      tools: [getWeatherTool],
      messages: [
        {
          role: "user",
          content: "Give me a detailed weather report for every major US city."
        }
      ]
    });

    const MAX_TOKEN_CEILING = 8192;

    for await (const message of runner) {
      if (message.stop_reason === "max_tokens") {
        const current = runner.params.max_tokens;
        if (current >= MAX_TOKEN_CEILING) {
          console.warn(`Hit ceiling (${MAX_TOKEN_CEILING}); stopping.`);
          break;
        }
        const doubled = Math.min(current * 2, MAX_TOKEN_CEILING);
        console.log(`Response truncated at ${current} tokens; retrying with ${doubled}.`);
        // Naikkan anggaran. setMessagesParams() menandai state sebagai dimodifikasi, jadi
        // runner TIDAK menambahkan pesan yang terpotong. Iterasi berikutnya mencoba ulang
        // giliran yang sama dengan anggaran yang lebih besar.
        runner.setMessagesParams((params) => ({ ...params, max_tokens: doubled }));
      }
      // Jika tidak, biarkan state tak tersentuh agar runner menambahkan otomatis dan lanjut.
    }
    ```
  </Tab>

  <Tab title="C#">
    Memanggil `SetParams()` atau `PushMessages()` menandai status sebagai termodifikasi, yang menyebabkan runner melewati penambahan otomatisnya untuk giliran tersebut. Runner tidak menjalankan pemanggilan alat dari giliran tersebut. Ketika Anda mengambil alih, push sendiri pesan asisten dan hasil alat. Jika tidak, percakapan tidak akan mengalami kemajuan. Runner C# berakhir setelah alasan berhenti apa pun selain `tool_use`, `pause_turn`, atau `compaction`, bahkan jika Anda mengubah statusnya. Ubah status hanya ketika alasan berhenti adalah `tool_use`.

    ```csharp
    var runner = client.Beta.Messages.ToolRunner(
        new MessageCreateParams
        {
            Model = Model.ClaudeOpus5_6,
            MaxTokens = 1024,
            Messages = [new BetaUserMessageParam { Content = "What's the weather in San Francisco?" }],
        },
        [getWeatherTool],
        maxIterations: 10
    );

    await foreach (var message in runner)
    {
        var toolUseBlock = message
            .Content.Select(block => block.TryPickToolUse(out var toolUse) ? toolUse : null)
            .FirstOrDefault(toolUse => toolUse is not null);

        if (message.StopReason != "tool_use" || toolUseBlock is null)
        {
            // Tidak ada panggilan alat untuk dijalankan: biarkan state tak berubah agar loop keluar normal.
            continue;
        }

        // Jalankan alat sendiri dan buat blok hasilnya.
        var toolResult = new BetaToolResultBlockParam(toolUseBlock.ID)
        {
            Content = await getWeatherTool.ExecuteAsync(toolUseBlock, default),
        };

        // PushMessages() menandai state sebagai diubah; runner melewati penambahan otomatisnya.
        // Sediakan giliran asisten dan hasil alat sendiri, lalu tambahkan tindak lanjut.
        runner.PushMessages(
            new BetaAssistantMessageParam
            {
                Content = new BetaMessageContentParam(
                    JsonSerializer.SerializeToElement(
                        message.Content.Select(block => block.Json).ToArray()
                    )
                ),
            },
            new BetaUserMessageParam { Content = new List<BetaContentBlockParam> { toolResult } },
            new BetaUserMessageParam { Content = "Please be concise in your response." }
        );
    }
    ```
  </Tab>

  <Tab title="Go">
    Runner Go mengekspos parameter sebagai field publik `Params`. Memodifikasi `runner.Params` di antara panggilan ke `NextMessage(ctx)` berlaku untuk permintaan API berikutnya. Tidak seperti SDK lain, runner Go selalu menambahkan pesan asisten dan hasil alat tanpa syarat. Memodifikasi `Params` tidak menekan langkah tersebut.

    ```go
    runner := client.Beta.Messages.NewToolRunner(
    	[]anthropic.BetaTool{getWeather},
    	anthropic.BetaToolRunnerParams{
    		BetaMessageNewParams: anthropic.BetaMessageNewParams{
    			Model:     anthropic.ModelClaudeOpus5_6,
    			MaxTokens: 1024,
    			Messages: []anthropic.BetaMessageParam{
    				anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(
    					"What's the weather in San Francisco?",
    				)),
    			},
    		},
    		MaxIterations: 10,
    	},
    )

    for {
    	message, err := runner.NextMessage(ctx)
    	if err != nil {
    		log.Fatal(err)
    	}
    	if message == nil {
    		break // conversation complete
    	}

    	// Runner Go selalu menambahkan pesan asisten dan hasil alat.
    	// Perubahan parameter di sini berlaku untuk iterasi berikutnya.
    	runner.Params.MaxTokens = 2048
    }
    ```
  </Tab>

  <Tab title="Java">
    Gunakan `runner.params()` untuk membaca parameter saat ini dan `runner.setNextParams()` untuk menggantinya pada iterasi berikutnya. Ketika Anda memanggil `setNextParams()` di dalam loop, runner melewati penambahan otomatisnya. Pesan yang baru saja dihasilkan dibuang, dan iterasi berikutnya mengirimkan parameter baru Anda tanpa perubahan.

    Contoh berikut mencoba ulang giliran yang mencapai batas token dengan menggandakan `max_tokens`. Melakukan mutasi hanya pada cabang `max_tokens` menjaga loop tetap konvergen: giliran yang selesai secara normal diteruskan, dan runner menambahkan secara otomatis serta berakhir ketika tidak ada lagi pemanggilan alat.

    ```java
    BetaToolRunner runner = client.beta()
        .messages()
        .toolRunner(ToolRunnerCreateParams.builder()
            .initialMessageParams(MessageCreateParams.builder()
                .model(Model.CLAUDE_OPUS_5_6)
                .maxTokens(1024)
                .addUserMessage("Give me a detailed weather report for every major US city.")
                .addTool(getWeather)
                .build())
            .maxIterations(10L)
            .build());

    long ceiling = 8192;

    for (BetaMessage message : runner) {
        if (BetaStopReason.MAX_TOKENS.equals(message.stopReason().orElse(null))) {
            long current = runner.params().maxTokens();
            if (current >= ceiling) {
                IO.println("Hit ceiling (" + ceiling + "), accepting truncated response.");
                break;
            }
            long doubled = Math.min(current * 2, ceiling);
            IO.println("Response truncated at " + current + " tokens, retrying with " + doubled + ".");

            // Memanggil setNextParams() menandai giliran ini sebagai dikelola pengguna: runner
            // TIDAK otomatis menambahkan pesan yang terpotong, sehingga iterasi berikutnya
            // mengirim ulang prefiks percakapan yang sama dengan anggaran lebih besar.
            runner.setNextParams(runner.params().toBuilder()
                .maxTokens(doubled)
                .build());
        }
        // Tanpa mutasi pada giliran normal: runner otomatis menambahkan dan melanjutkan.
    }
    ```
  </Tab>

  <Tab title="PHP">
    Gunakan `setMessagesParams()` dan `pushMessages()` untuk memodifikasi status runner, dan `getParams()` untuk membacanya. Memanggil salah satu setter di dalam loop memberi tahu runner untuk melewati penambahan otomatisnya, sehingga percakapan berlanjut dari status yang Anda modifikasi.

    Contoh berikut menggandakan `max_tokens` dan mencoba ulang ketika respons terpotong.

    ```php
    use Anthropic\Beta\Messages\BetaStopReason;

    $runner = $client->beta->messages->toolRunner(
        maxTokens: 1024,
        messages: [
            ['role' => 'user', 'content' => 'Give a detailed weather report for every major US city.'],
        ],
        model: Model::CLAUDE_OPUS_5_6,
        tools: [$getWeather],
        maxIterations: 10,
    );

    $maxTokenCeiling = 8192;

    foreach ($runner as $message) {
        if ($message->stopReason === BetaStopReason::MAX_TOKENS->value) {
            $current = $runner->getParams()['maxTokens'];

            if ($current >= $maxTokenCeiling) {
                echo "Hit ceiling ({$maxTokenCeiling}), accepting truncated response.\n";
                break;
            }

            $doubled = min($current * 2, $maxTokenCeiling);
            echo "Response truncated at {$current} tokens, retrying with {$doubled}.\n";

            // Memanggil setMessagesParams() di dalam loop memberi tahu runner untuk melewati
            // penambahan otomatisnya. Pesan yang terpotong dibuang; iterasi
            // berikutnya mencoba ulang dengan anggaran yang lebih besar.
            // Kunci menggunakan camelCase, sesuai dengan parameter bernama toolRunner().
            $runner->setMessagesParams(['maxTokens' => $doubled]);
        }
    }
    ```
  </Tab>

  <Tab title="Ruby">
    Gunakan `next_message` untuk kontrol langkah demi langkah. Pada saat `next_message` selesai, pesan asisten dan hasil alat untuk giliran tersebut sudah ditambahkan. Gunakan `feed_messages` untuk menyisipkan pesan lanjutan di antara giliran, dan `runner.params.update(...)` untuk mengubah parameter permintaan di tempat.

    Anda mengambil alih riwayat pesan ketika, dari dalam blok `each_message` atau `each_streaming`, Anda menetapkan ulang `runner.params[:messages]` atau memanggil `feed_messages`. Pola berikut memanggil `feed_messages` di antara panggilan `next_message`, yang tidak mengambil alih.

    ```ruby
    runner = client.beta.messages.tool_runner(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 1024,
      max_iterations: 10,
      tools: [GetWeather.new],
      messages: [{role: "user", content: "What's the weather in San Francisco?"}]
    )

    # Jalankan runner satu langkah. Pesan asisten dan hasil alat ditambahkan
    # ke runner.params[:messages] sebelum next_message kembali.
    message = runner.next_message
    puts message.content

    # Sisipkan tindak lanjut sebelum melanjutkan. feed_messages menerima splat, bukan array.
    runner.feed_messages({role: "user", content: "Also check Boston."})

    # Ubah parameter di tempat. Menetapkan ulang runner.params[:messages] mengambil alih
    # riwayat pesan hanya jika dilakukan di dalam blok each_message atau each_streaming.
    runner.params.update(max_tokens: 2048)

    runner.run_until_finished
    ```
  </Tab>

  <Tab title="Rust">
    Rust SDK tidak memiliki tool runner. Gunakan [loop manual](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-tool-calls) sebagai gantinya.
  </Tab>
</Tabs>

### Mengubah permintaan di tengah loop

Selama loop, Anda dapat mengubah batas token output. Bergantung pada SDK Anda, Anda juga dapat [menambahkan pesan atau mencoba ulang suatu giliran](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner#taking-over-message-history) dan [mengedit hasil alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner#modifying-tool-results) sebelum hasil tersebut pertama kali dikirim. Untuk mempersingkat riwayat, [padatkan percakapan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner#automatic-context-management).

Pada model yang mendukung [pesan sistem dan perubahan alat di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages), Anda juga dapat melakukan hal berikut:

* **Mengubah instruksi:** [Ambil alih riwayat pesan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner#taking-over-message-history) dan [tambahkan pesan sistem](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/change-tools-or-instructions#new-instructions) setelah hasil alat dari giliran tersebut.
* **Menambahkan atau menghapus alat:** Panggil helper `add_tools()` (typescript, php: `addTools()`; java: `addTool()`; csharp, go: `AddTools()`) atau `remove_tools()` (typescript, php: `removeTools()`; java: `removeTool()`; csharp, go: `RemoveTools()`) milik runner. Keduanya memerlukan runner yang dibuat dengan beta `inline-tools-2026-09-15`, pada [platform yang menerimanya](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#mid-conversation-tool-changes).

Hindari mengedit apa yang sudah dikirim oleh runner. Pengeditan dapat gagal karena dua alasan:

* **Thread pesan:** Runner menggunakan [thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads) secara default jika thread tersedia. Pada sebuah thread, Anda tidak dapat mengedit prompt sistem, alat, atau [parameter tetap](https://platform.claude.com/docs/id/build-with-claude/message-threads#what-to-send). Untuk menghilangkan batasan ini, [buat runner tanpa thread](https://platform.claude.com/docs/id/build-with-claude/message-threads#sdk-helper-more).
* **Preserved thinking:** Pada [model dengan “preserved thinking” (pemikiran yang dipertahankan)](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#outcomes), mengedit prompt sistem, alat, atau pesan sebelumnya akan membatalkan validitas blok thinking setelahnya. Permintaan berikutnya dapat menerima error 400, bahkan jika Anda tidak meminta thinking.

### Memadatkan percakapan panjang

Tool runner mendukung dua jenis “compaction” (pemadatan). [Pilih cara melakukan compaction](https://platform.claude.com/docs/id/build-with-claude/compaction#choose-how-to-compact) membandingkan keduanya.

* [Compaction pada ambang batas token](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold): ketika percakapan mencapai ambang batas token yang dapat Anda atur, API merangkumnya. Runner secara otomatis mengirimkan kembali ringkasan tersebut pada permintaan-permintaan berikutnya, sehingga tugas dapat berlanjut melampaui jendela konteks. Tambahkan entri bertipe [`compact_20260112`](https://platform.claude.com/docs/id/api/beta/messages#beta_compact_20260112_edit) ke array `edits` pada parameter permintaan [`context_management`](https://platform.claude.com/docs/id/api/beta/messages/create#create.context_management) milik runner. Buat runner dengan beta `compact-2026-01-12`, karena runner tidak menambahkannya.
* [Compaction sesuai permintaan](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand): Anda memilih kapan melakukan compaction. Panggil helper `compact_before_next_turn()` (ruby: `compact_before_next_turn`; typescript, java, php: `compactBeforeNextTurn()`; csharp, go: `CompactBeforeNextTurn()`) milik runner, dan runner melakukan compaction sebelum giliran berikutnya. [Compaction dalam loop](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand#compact-in-a-loop) menunjukkan panggilan tersebut dan menyebutkan header beta yang diperlukan.

Runner tidak dapat melakukan compaction sesuai permintaan selama `context_management`-nya memuat entri `compact_20260112`, jadi gunakan satu jenis saja pada sebuah runner.

### Men-debug eksekusi alat

Ketika sebuah alat melempar exception, tool runner menangkapnya dan mengembalikan error tersebut ke Claude sebagai hasil alat dengan `is_error: true`. Hasil alat membawa pesan exception (di Python, tipe dan pesannya), bukan stack trace lengkap.

Apa yang dicatat oleh SDK bersifat spesifik per bahasa. Python SDK mencatat exception lengkap, termasuk stack trace-nya, melalui modul `logging` standar setiap kali sebuah alat memunculkan exception yang tidak ditangani. Python, TypeScript, dan Java SDK membaca variabel lingkungan `ANTHROPIC_LOG` untuk mengaktifkan logging SDK, yang mencakup detail permintaan dan respons:

```bash
# Log pada level info
export ANTHROPIC_LOG=info

# Log pada level debug untuk output yang lebih rinci
export ANTHROPIC_LOG=debug
```

Go, Ruby, C#, dan PHP SDK tidak membaca `ANTHROPIC_LOG`. Di luar Python, tidak ada SDK yang mencatat alat yang gagal: untuk melihat mengapa sebuah alat gagal, tangkap dan catat exception di dalam fungsi alat sebelum mengembalikan atau melemparnya kembali.

### Mencegat error alat

Secara default, tool runner meneruskan error alat kembali ke Claude, yang kemudian dapat merespons dengan tepat. Namun, Anda mungkin ingin mendeteksi error dan menanganinya secara berbeda, misalnya, untuk menghentikan eksekusi lebih awal atau menerapkan penanganan error kustom.

<Tabs exclude="shell">
  <Tab title="Python">
    ```python
    client = anthropic.Anthropic()
    # ...
    runner = client.beta.messages.tool_runner(
        model="claude-opus-5-6",
        max_tokens=1024,
        tools=[my_tool],
        messages=[{"role": "user", "content": "Run my_tool with the query 'hello'."}],
    )

    for message in runner:
        tool_response = None
        if message.stop_reason == "tool_use":
            tool_response = runner.generate_tool_call_response()

        if tool_response is not None:
            # tool_response adalah dict: {"role": "user", "content": [...]}
            # Periksa apakah ada hasil alat yang berisi error
            for block in tool_response["content"]:
                if block.get("is_error"):
                    # Opsi 1: Munculkan exception untuk menghentikan loop
                    raise RuntimeError(f"Tool failed: {json.dumps(block['content'])}")

                    # Opsi 2: Catat log dan lanjutkan (biarkan Claude menanganinya)
                    # logger.error(f"Tool error: {json.dumps(block['content'])}")

        # Proses pesan seperti biasa
        print(message.content)
    ```

    <Note>
      Panggil `runner.generate_tool_call_response()` di dalam loop untuk mendapatkan hasil alat dan memeriksanya untuk error sebelum runner mengirimkannya ke Claude.
    </Note>
  </Tab>

  <Tab title="TypeScript">
    ```typescript
    const client = new Anthropic();
    // ...
    const runner = client.beta.messages.toolRunner({
      model: "claude-opus-5-6",
      max_tokens: 1024,
      tools: [myTool],
      messages: [{ role: "user", content: "Run my_tool with the query 'hello'." }]
    });

    for await (const message of runner) {
      const toolResultMessage =
        message.stop_reason === "tool_use" ? await runner.generateToolResponse() : null;

      if (toolResultMessage && typeof toolResultMessage.content !== "string") {
        // Periksa apakah ada hasil alat yang berisi error
        for (const block of toolResultMessage.content) {
          if (block.type === "tool_result" && block.is_error) {
            // Opsi 1: Lempar error untuk menghentikan loop
            throw new Error(`Tool failed: ${JSON.stringify(block.content)}`);

            // Opsi 2: Catat log dan lanjutkan (biarkan Claude menanganinya)
            // console.error(`Tool error: ${JSON.stringify(block.content)}`);
          }
        }
      }

      // Proses pesan seperti biasa
      console.log(message.content);
    }
    ```

    <Note>
      Panggil `runner.generateToolResponse()` di dalam loop untuk mendapatkan hasil alat dan memeriksanya untuk error sebelum runner mengirimkannya ke Claude.
    </Note>
  </Tab>

  <Tab title="C#">
    Tool runner C# tidak mengekspos hook untuk memeriksa hasil alat sebelum dikirim ke Claude. Untuk mengontrol konten error, lempar `BetaToolError` dari dalam badan alat. Runner mengonversinya menjadi `tool_result` dengan `is_error: true` dan konten yang Anda berikan.

    ```csharp
    var client = new AnthropicClient();

    var getWeatherTool = new BetaRunnableTool
    {
        Name = "get_weather",
        Definition = new BetaTool
        {
            Name = "get_weather",
            Description = "Get the current weather in a given location.",
            InputSchema = new InputSchema
            {
                Properties = new Dictionary<string, JsonElement>
                {
                    ["location"] = JsonSerializer.SerializeToElement(new { type = "string" }),
                },
                Required = ["location"],
            },
        },
        Run = async (toolUse, cancellationToken) =>
        {
            try
            {
                return await CallExternalWeatherService(
                    toolUse.Input["location"].GetString()!,
                    cancellationToken
                );
            }
            catch (HttpRequestException ex)
            {
                // Lakukan logging di sini jika Anda perlu memeriksa kegagalan sebelum Claude melihatnya.
                throw new BetaToolError($"Weather service unavailable: {ex.Message}");
            }
        },
    };

    var runner = client.Beta.Messages.ToolRunner(
        new MessageCreateParams
        {
            Model = Model.ClaudeOpus5_6,
            MaxTokens = 1024,
            Messages = [new BetaUserMessageParam { Content = "What's the weather in San Francisco?" }],
        },
        [getWeatherTool]
    );

    Console.WriteLine(await runner.RunUntilDoneAsync());
    ```
  </Tab>

  <Tab title="Go">
    Mencegat error alat sebelum dikirim ke Claude saat ini tidak didukung di Go SDK. Runner mengonversi error yang dikembalikan dari handler Anda menjadi hasil alat dengan `is_error: true` secara internal. Untuk menyesuaikan konten error, tangkap error di dalam handler Anda dan kembalikan hasil alih-alih mengembalikan error.
  </Tab>

  <Tab title="Java">
    Mencegat error alat sebelum dikirim ke Claude saat ini tidak didukung di Java SDK. Runner menangkap setiap exception yang dilempar dari fungsi alat dan secara otomatis mengonversinya menjadi hasil alat dengan `is_error: true`. Untuk mengontrol konten error, tangkap exception di dalam fungsi dan kembalikan konten Anda sendiri.
  </Tab>

  <Tab title="PHP">
    Tool runner PHP saat ini tidak mengekspos hasil alat sebelum ditambahkan. Exception yang dilempar dari closure `run` alat ditangkap dan dikirim ke Claude sebagai hasil alat dengan `is_error: true` secara otomatis. Untuk memeriksa atau mengganti konten error, gunakan pola `pushMessages()` manual yang ditunjukkan di [Memodifikasi hasil alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner#modifying-tool-results).
  </Tab>

  <Tab title="Ruby">
    ```ruby
    client = Anthropic::Client.new
    # ...
    runner = client.beta.messages.tool_runner(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 1024,
      tools: [MyTool.new],
      messages: [{role: "user", content: "Run my_tool with the query 'hello'."}]
    )

    loop do
      message = runner.next_message
      break unless message

      # Saat next_message kembali, runner telah menjalankan alat giliran ini dan
      # menambahkan hasilnya sebagai pesan terakhir (peran user). Periksa di sini,
      # sebelum permintaan berikutnya mengirimkannya ke Claude.
      tool_results = runner.params[:messages].last

      if tool_results && tool_results[:role] == :user && tool_results[:content].is_a?(Array)
        tool_results[:content].each do |block|
          if block[:type] == :tool_result && block[:is_error]
            # Opsi 1: Munculkan exception untuk menghentikan loop
            raise "Tool failed: #{block[:content]}"

            # Opsi 2: Catat log dan lanjutkan (biarkan Claude menanganinya)
            # logger.error("Tool error: #{block[:content]}")
          end
        end
      end

      puts message.content
      break if message.stop_reason != :tool_use
    end
    ```

    <Note>
      Tool runner Ruby tidak memiliki hook yang mengembalikan hasil alat. Setelah `runner.next_message` kembali, hasil alat tersebut merupakan entri terakhir di `runner.params[:messages]`, jadi periksa di sana sebelum permintaan berikutnya mengirimkannya ke Claude.
    </Note>
  </Tab>

  <Tab title="Rust">
    Rust SDK tidak memiliki tool runner. Gunakan [loop manual](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-tool-calls) sebagai gantinya.
  </Tab>
</Tabs>

### Memodifikasi hasil alat

Anda dapat memodifikasi hasil alat sebelum dikirim kembali ke Claude. Ini berguna untuk menambahkan metadata seperti `cache_control` guna mengaktifkan [caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) pada hasil alat, atau untuk mentransformasi output alat.

<Tabs exclude="shell">
  <Tab title="Python">
    ```python
    client = anthropic.Anthropic()
    # ...
    runner = client.beta.messages.tool_runner(
        model="claude-opus-5-6",
        max_tokens=1024,
        tools=[search_documents],
        messages=[
            {
                "role": "user",
                "content": "Search for information about the climate of San Francisco",
            }
        ],
    )

    for message in runner:
        tool_response = None
        if message.stop_reason == "tool_use":
            tool_response = runner.generate_tool_call_response()

        if tool_response is not None:
            # tool_response adalah dict: {"role": "user", "content": [...]}
            # Ubah hasil alat untuk menambahkan cache control
            for block in tool_response["content"]:
                if block["type"] == "tool_result":
                    # Tambahkan cache_control untuk meng-cache hasil alat ini
                    block["cache_control"] = {"type": "ephemeral"}

            # Tambahkan respons yang telah diubah (ini mencegah penambahan otomatis respons asli)
            runner.append_messages(message, tool_response)

        print(message.content)
    ```

    <Note>
      Panggil `runner.generate_tool_call_response()` untuk mendapatkan hasil alat, modifikasi hasil tersebut, lalu teruskan ke `runner.append_messages()` agar runner tidak menambahkan hasil aslinya.
    </Note>
  </Tab>

  <Tab title="TypeScript">
    ```typescript
    const client = new Anthropic();
    // ...
    const runner = client.beta.messages.toolRunner({
      model: "claude-opus-5-6",
      max_tokens: 1024,
      tools: [searchDocuments],
      messages: [
        { role: "user", content: "Search for information about the climate of San Francisco" }
      ]
    });

    for await (const message of runner) {
      const toolResultMessage =
        message.stop_reason === "tool_use" ? await runner.generateToolResponse() : null;

      if (toolResultMessage && typeof toolResultMessage.content !== "string") {
        // Ubah hasil alat untuk menambahkan kontrol cache
        for (const block of toolResultMessage.content) {
          if (block.type === "tool_result") {
            // Tambahkan cache_control untuk meng-cache hasil alat ini
            block.cache_control = { type: "ephemeral" };
          }
        }
        // Tidak perlu memanggil pushMessages: runner otomatis menambahkan pesan
        // asisten dan respons alat yang di-cache (yang kini telah dimodifikasi).
      }

      console.log(message.content);
    }
    ```

    <Note>
      Panggil `runner.generateToolResponse()` untuk mendapatkan hasil alat, lalu modifikasi secara langsung. Runner menambahkan hasil yang telah dimodifikasi untuk Anda.
    </Note>
  </Tab>

  <Tab title="C#">
    Memodifikasi hasil alat sebelum ditambahkan (misalnya, untuk menambahkan `cache_control`) saat ini tidak didukung di C# SDK. Runner membangun blok `tool_result` secara internal dan tidak menyediakan hook untuk mengubahnya.
  </Tab>

  <Tab title="Go">
    Runner Go tidak mengekspos hook untuk memodifikasi blok `tool_result` luar. Namun, Anda dapat mengatur `cache_control` pada blok konten dalam yang dikembalikan handler Anda.

    ```go
    client := anthropic.NewClient()
    ctx := context.Background()

    searchDocuments, err := toolrunner.NewBetaToolFromJSONSchema(
    	"search_documents",
    	"Search documents for relevant information.",
    	func(ctx context.Context, input SearchDocumentsInput) (anthropic.BetaToolResultBlockParamContentUnion, error) {
    		return anthropic.BetaToolResultBlockParamContentUnion{
    			OfText: &anthropic.BetaTextBlockParam{
    				Text: fmt.Sprintf("Found 3 documents matching: %s", input.Query),
    				// Atur cache_control pada blok konten bagian dalam. cache_control milik
    				// blok tool_result bagian luar saat ini belum dapat
    				// diatur melalui runner Go.
    				CacheControl: anthropic.NewBetaCacheControlEphemeralParam(),
    			},
    		}, nil
    	},
    )
    if err != nil {
    	log.Fatal(err)
    }

    runner := client.Beta.Messages.NewToolRunner(
    	[]anthropic.BetaTool{searchDocuments},
    	anthropic.BetaToolRunnerParams{
    		BetaMessageNewParams: anthropic.BetaMessageNewParams{
    			Model:     anthropic.ModelClaudeOpus5_6,
    			MaxTokens: 1024,
    			Messages: []anthropic.BetaMessageParam{
    				anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(
    					"Search for information about the climate of San Francisco",
    				)),
    			},
    		},
    	},
    )

    finalMessage, err := runner.RunToCompletion(ctx)
    if err != nil {
    	log.Fatal(err)
    }
    fmt.Println(finalMessage)
    ```
  </Tab>

  <Tab title="Java">
    Untuk mengatur `cache_control` pada hasil alat, bangun `BetaToolResultBlockParam.Content` yang dikembalikan dengan `ofBlocks()` alih-alih `ofString()` dan atur `cacheControl` pada blok teks bagian dalam. Runner saat ini tidak mendukung pengaturan `cache_control` pada blok `tool_result` bagian luar.

    ```java
    @JsonClassDescription("Search documents for relevant information")
    static class SearchDocuments {
        @JsonPropertyDescription("Search query")
        public String query;
    }

    BetaRunnableTool searchDocuments = BetaRunnableTool.of(SearchDocuments.class, input -> {
        String largeResult = "..."; // a long document worth caching
        return BetaToolResultBlockParam.Content.ofBlocks(List.of(
            BetaToolResultBlockParam.Content.Block.ofText(
                BetaTextBlockParam.builder()
                    .text(largeResult)
                    .cacheControl(BetaCacheControlEphemeral.builder().build())
                    .build())));
    });

    void main() {
        AnthropicClient client = AnthropicOkHttpClient.fromEnv();

        BetaToolRunner runner = client.beta()
            .messages()
            .toolRunner(MessageCreateParams.builder()
                .model(Model.CLAUDE_OPUS_5_6)
                .maxTokens(1024)
                .addUserMessage("Search for information about the climate of San Francisco")
                .addTool(searchDocuments)
                .build());

        for (BetaMessage message : runner) {
            IO.println(message);
        }
    }
    ```
  </Tab>

  <Tab title="PHP">
    Tool runner PHP tidak memiliki callback untuk memutasi blok `tool_result` yang dihasilkan otomatis. Untuk menambahkan field seperti `cache_control`, bangun sendiri hasil alat dan push. Memanggil `pushMessages()` melewati penambahan otomatis runner untuk giliran tersebut.

    ```php
    $client = new Client();
    // ...
    $runner = $client->beta->messages->toolRunner(
        maxTokens: 1024,
        messages: [
            ['role' => 'user', 'content' => 'Search for information about the climate of San Francisco.'],
        ],
        model: Model::CLAUDE_OPUS_5_6,
        tools: [$searchDocuments],
    );

    foreach ($runner as $message) {
        $toolResults = [];
        foreach ($message->content as $block) {
            if ($block instanceof \Anthropic\Beta\Messages\BetaToolUseBlock) {
                $toolResults[] = [
                    'type' => 'tool_result',
                    'tool_use_id' => $block->id,
                    'content' => $searchDocuments->run($block->input),
                    // Tambahkan cache_control untuk meng-cache hasil alat ini
                    'cache_control' => ['type' => 'ephemeral'],
                ];
            }
        }

        if ($toolResults !== []) {
            // pushMessages() menandai state sebagai telah diubah, sehingga runner melewati
            // penambahan otomatisnya. Dorong pesan asisten dan hasil alat.
            $runner->pushMessages(
                ['role' => 'assistant', 'content' => $message->content],
                ['role' => 'user', 'content' => $toolResults],
            );
        }
        // Tidak ada panggilan alat: biarkan state tidak berubah agar loop berhenti.
    }
    ```
  </Tab>

  <Tab title="Ruby">
    ```ruby
    client = Anthropic::Client.new
    # ...
    runner = client.beta.messages.tool_runner(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 1024,
      tools: [SearchDocuments.new],
      messages: [{role: "user", content: "Search for information about the climate of San Francisco"}]
    )

    loop do
      message = runner.next_message
      break unless message

      # Akses hasil alat terbaru dari array messages
      # Runner otomatis menambahkan hasil alat, tetapi Anda dapat mengubahnya
      tool_results_message = runner.params[:messages].last

      if tool_results_message && tool_results_message[:role] == :user && tool_results_message[:content].is_a?(Array)
        tool_results_message[:content].each do |block|
          if block[:type] == :tool_result
            # Ubah hasil alat untuk menambahkan kontrol cache
            block[:cache_control] = {type: "ephemeral"}
          end
        end
      end

      puts message.content
      break if message.stop_reason != :tool_use
    end
    ```

    <Note>
      Tool runner Ruby tidak memiliki hook yang mengembalikan hasil alat. Setelah `runner.next_message` kembali, hasil alat tersebut merupakan entri terakhir di `runner.params[:messages]`, jadi modifikasi di sana sebelum permintaan berikutnya mengirimkannya ke Claude.
    </Note>
  </Tab>

  <Tab title="Rust">
    Rust SDK tidak memiliki tool runner. Gunakan [loop manual](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-tool-calls) sebagai gantinya.
  </Tab>
</Tabs>

<Tip>
  Menambahkan `cache_control` ke hasil alat sangat berguna ketika alat mengembalikan data dalam jumlah besar (seperti hasil pencarian dokumen) yang ingin Anda cache untuk panggilan API berikutnya. Lihat [Caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) untuk detail lebih lanjut tentang strategi caching.
</Tip>

## Streaming

Aktifkan streaming untuk memproses respons setiap giliran secara bertahap. Setiap iterasi menghasilkan objek stream yang dapat Anda iterasi untuk mendapatkan event.

<Tabs exclude="shell">
  <Tab title="Python">
    Atur `stream=True` dan gunakan `get_final_message()` untuk mendapatkan pesan yang terakumulasi.

    ```python
    client = anthropic.Anthropic()
    # ...
    runner = client.beta.messages.tool_runner(
        model="claude-opus-5-6",
        max_tokens=1024,
        tools=[calculate_sum],
        messages=[{"role": "user", "content": "What is 15 + 27?"}],
        stream=True,
    )

    # Saat streaming, runner mengembalikan BetaMessageStream
    for message_stream in runner:
        for event in message_stream:
            print("event:", event)
        print("message:", message_stream.get_final_message())

    print(runner.until_done())
    ```
  </Tab>

  <Tab title="TypeScript">
    Atur `stream: true` dan gunakan `finalMessage()` untuk mendapatkan pesan yang terakumulasi.

    ```typescript
    const client = new Anthropic();
    // ...
    const runner = client.beta.messages.toolRunner({
      model: "claude-opus-5-6",
      max_tokens: 1024,
      messages: [{ role: "user", content: "What is 15 + 27?" }],
      tools: [calculateSumTool],
      stream: true
    });

    // Saat streaming, runner mengembalikan BetaMessageStream
    for await (const messageStream of runner) {
      for await (const event of messageStream) {
        console.log("event:", event);
      }
      console.log("message:", await messageStream.finalMessage());
    }

    console.log(await runner);
    ```
  </Tab>

  <Tab title="C#">
    Panggil `runner.Streaming()` untuk mendapatkan urutan async bersarang: satu stream dalam untuk setiap panggilan API.

    ```csharp
    var client = new AnthropicClient();
    // ...
    var runner = client.Beta.Messages.ToolRunner(
        new MessageCreateParams
        {
            Model = Model.ClaudeOpus5_6,
            MaxTokens = 1024,
            Messages = [new BetaUserMessageParam { Content = "What is 15 + 27?" }],
        },
        [calculateSumTool]
    );

    await foreach (var stream in runner.Streaming())
    {
        await foreach (var streamEvent in stream)
        {
            if (
                streamEvent.TryPickContentBlockDelta(out var deltaEvent)
                && deltaEvent.Delta.TryPickText(out var textDelta)
            )
            {
                Console.Write(textDelta.Text);
            }
        }
        Console.WriteLine();
    }
    ```
  </Tab>

  <Tab title="Go">
    Gunakan `NewToolRunnerStreaming` dan iterasi `runner.AllStreaming(ctx)`. Setiap iterasi luar menghasilkan stream event untuk satu panggilan API.

    ```go
    client := anthropic.NewClient()
    ctx := context.Background()
    // ...
    runner := client.Beta.Messages.NewToolRunnerStreaming(
    	[]anthropic.BetaTool{calculateSum},
    	anthropic.BetaToolRunnerParams{
    		BetaMessageNewParams: anthropic.BetaMessageNewParams{
    			Model:     anthropic.ModelClaudeOpus5_6,
    			MaxTokens: 1024,
    			Messages: []anthropic.BetaMessageParam{
    				anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("What is 15 + 27?")),
    			},
    		},
    	},
    )

    for events, err := range runner.AllStreaming(ctx) {
    	if err != nil {
    		log.Fatal(err)
    	}
    	for event, err := range events {
    		if err != nil {
    			log.Fatal(err)
    		}
    		switch eventVariant := event.AsAny().(type) {
    		case anthropic.BetaRawContentBlockDeltaEvent:
    			switch deltaVariant := eventVariant.Delta.AsAny().(type) {
    			case anthropic.BetaTextDelta:
    				fmt.Print(deltaVariant.Text)
    			case anthropic.BetaInputJSONDelta:
    				fmt.Print(deltaVariant.PartialJSON)
    			}
    		case anthropic.BetaRawMessageStopEvent:
    			fmt.Println()
    		}
    	}
    }
    ```
  </Tab>

  <Tab title="Java">
    Panggil `runner.streaming()` untuk mendapatkan stream untuk setiap giliran. Tutup setiap `StreamResponse` setelah digunakan.

    ```java
    void main() {
        AnthropicClient client = AnthropicOkHttpClient.fromEnv();

        BetaToolRunner runner = client.beta()
            .messages()
            .toolRunner(MessageCreateParams.builder()
                .model(Model.CLAUDE_OPUS_5_6)
                .maxTokens(1024)
                .addUserMessage("What is 15 + 27?")
                .addTool(calculateSum)
                .build());

        for (StreamResponse<BetaRawMessageStreamEvent> stream : runner.streaming()) {
            try (stream) {
                stream.stream().forEach(event -> IO.println("event: " + event));
            }
        }
    }
    ```
  </Tab>

  <Tab title="PHP">
    Streaming saat ini tidak tersedia pada tool runner PHP.
  </Tab>

  <Tab title="Ruby">
    Gunakan `each_streaming` untuk melakukan iterasi pada event streaming.

    ```ruby
    client = Anthropic::Client.new
    # ...
    runner = client.beta.messages.tool_runner(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 1024,
      tools: [CalculateSum.new],
      messages: [{role: "user", content: "What is 15 + 27?"}]
    )

    runner.each_streaming do |stream|
      stream.each do |event|
        case event
        when Anthropic::Streaming::TextEvent
          print event.text
        when Anthropic::Streaming::InputJsonEvent
          print event.partial_json
        end
      end
      puts
    end
    ```
  </Tab>

  <Tab title="Rust">
    Rust SDK tidak memiliki tool runner. Gunakan [loop manual](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-tool-calls) sebagai gantinya.
  </Tab>
</Tabs>

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Penggunaan alat strict" icon="check" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use">
    Terapkan kepatuhan JSON Schema pada input alat Claude.
  </Card>

  <Card title="Menangani pemanggilan alat" icon="arrows-left-right" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-tool-calls">
    Parse blok `tool_use`, format respons `tool_result`, dan tangani error dengan `is_error`.
  </Card>

  <Card title="Penggunaan alat paralel" icon="grid" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/parallel-tool-use">
    Aktifkan, format, dan nonaktifkan pemanggilan alat paralel, dengan panduan riwayat pesan dan pemecahan masalah.
  </Card>

  <Card title="Mendefinisikan alat" icon="hammer" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools">
    Tentukan skema alat, tulis deskripsi yang efektif, dan kontrol kapan Claude memanggil alat Anda.
  </Card>
</CardGroup>

## Ketersediaan

Tool runner dalam versi beta di semua model.

### Dukungan API

* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: SDK Python, TypeScript, dan Go memiliki tool runner sesi yang menjalankan alat Anda untuk panggilan alat kustom sesi. Sesi itu sendiri yang menjalankan loop agen.

#### Claude API, [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | [Semua model](https://platform.claude.com/docs/id/models/overview) |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Beta | Semua model |

#### [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock), [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | Semua model |
