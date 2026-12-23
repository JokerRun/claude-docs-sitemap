---
source: platform
url: https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 2c3fbe769536865ed4894ac9e483acd862a7b4bc3af2541bd87a73f5871fca9d
---

---
title: Panduan migrasi Claude Sonnet 5.6
url: https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide
description: Beralih ke Claude Sonnet 5.6 dari model Sonnet sebelumnya atau model Haiku dengan panduan migrasi ini. Panduan untuk mengaktifkan Claude Sonnet 5.6 mencakup ID model baru, pengaturan yang mengembalikan error, perubahan thinking, dan daftar periksa untuk setiap model awal.
---

Biarkan Claude membantu Anda memigrasikan kode Anda

Migrasikan proyek yang sudah ada:

```text
/claude-api migrate proyek ini ke claude-sonnet-5-6
```

Periksa apa yang akan rusak:

```text
/claude-api sebutkan apa saja yang rusak saat beralih ke claude-sonnet-5-6. Jangan edit kode.
```

Explain it:

```text
Baca https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide dan jelaskan apa saja yang berubah saat beralih ke Claude Sonnet 5.6
```

<Note>
  Panduan ini membahas migrasi kode [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages). Jika Anda menggunakan [Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview), ikuti [langkah-langkah untuk memindahkan agen ke model baru](https://platform.claude.com/docs/id/managed-agents/migration#prepare-for-the-new-model).
</Note>

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

Perubahan terbesar dari Claude Sonnet 5.5 adalah bahwa [thinking tidak dapat dinonaktifkan](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking) dan bahwa [pengeditan giliran sebelumnya](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#keep-earlier-turns-unchanged) mengembalikan error secara default. Effort default juga turun dari `high` ke `medium`. [Harga per token](https://platform.claude.com/docs/id/about-claude/pricing) tetap sama.

Model awal lainnya memerlukan lebih banyak langkah, jadi pilih model Anda di bawah **Migrasi dari**. Untuk model Sonnet sebelum Claude Sonnet 4, pilih Claude Sonnet 4.

</Where>

<Where from-model="sonnet-5" label="Claude Sonnet 5">

Perubahan terbesar dari Claude Sonnet 5 adalah bahwa [thinking tidak dapat dinonaktifkan](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking) dan bahwa [penggunaan alat paksa](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#forced-tool-use) serta [pengeditan giliran sebelumnya](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#keep-earlier-turns-unchanged) mengembalikan error. Effort default juga turun dari `high` ke `medium`. [Harga input dan output](https://platform.claude.com/docs/id/about-claude/pricing) tetap sama.

</Where>

<Where from-model="sonnet-4-6" label="Claude Sonnet 4.6">

Perubahan terbesar dari Claude Sonnet 4.6 adalah bahwa [thinking selalu aktif](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking), bahkan dalam permintaan yang tidak memintanya. Anggaran thinking, parameter sampling, dan penggunaan alat paksa mengembalikan error. [Harga per token](https://platform.claude.com/docs/id/about-claude/pricing) lebih rendah, tetapi teks yang sama menghasilkan sekitar 30 persen lebih banyak token.

</Where>

<Where from-model="sonnet-4-5" label="Claude Sonnet 4.5">

Perubahan terbesar dari Claude Sonnet 4.5 adalah bahwa [thinking selalu aktif](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking), bahkan dalam permintaan yang tidak memintanya. Anggaran thinking, parameter sampling, prefill, dan penggunaan alat paksa mengembalikan error. [Harga per token](https://platform.claude.com/docs/id/about-claude/pricing) lebih rendah, tetapi teks yang sama menghasilkan sekitar 30 persen lebih banyak token.

</Where>

<Where from-model="sonnet-4" label="Claude Sonnet 4">

Perubahan terbesar dari Claude Sonnet 4 adalah bahwa [thinking selalu aktif](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking), bahkan dalam permintaan yang tidak memintanya. Anggaran thinking, parameter sampling, prefill, dan penggunaan alat paksa mengembalikan error. [Harga per token](https://platform.claude.com/docs/id/about-claude/pricing) lebih rendah, tetapi teks yang sama menghasilkan sekitar 30 persen lebih banyak token. Langkah-langkah ini juga mencakup model Sonnet sebelumnya, seperti Claude Sonnet 3.7.

</Where>

<Where from-model="haiku-5-5" label="Claude Haiku 5.5">

Perubahan terbesar dari Claude Haiku 5.5 adalah bahwa [thinking tidak dapat dinonaktifkan](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking) dan bahwa [penggunaan alat paksa](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#forced-tool-use) serta [pengeditan giliran sebelumnya](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#keep-earlier-turns-unchanged) mengembalikan error. [Harga per token](https://platform.claude.com/docs/id/about-claude/pricing) lebih tinggi.

</Where>

<Where from-model="haiku-4-5" label="Claude Haiku 4.5">

Perubahan terbesar dari Claude Haiku 4.5 adalah bahwa [thinking selalu aktif](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking), bahkan dalam permintaan yang tidak memintanya. Anggaran thinking, parameter sampling, prefill, dan penggunaan alat paksa mengembalikan error. [Harga per token](https://platform.claude.com/docs/id/about-claude/pricing) lebih tinggi, dan teks yang sama menghasilkan sekitar 30 persen lebih banyak token.

</Where>

Gunakan [daftar periksa migrasi](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#migration-checklist) untuk melacak perubahan Anda. Untuk merencanakan peralihan, baca [Yang baru di Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6) dan periksa [berapa lama model Anda tetap tersedia](https://platform.claude.com/docs/id/about-claude/model-deprecations).

## Perbarui ID model

Ganti ID model Anda saat ini, seperti <Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">`claude-sonnet-5-5`</Where> <Where from-model="sonnet-5" label="Claude Sonnet 5">`claude-sonnet-5`</Where> <Where from-model="sonnet-4-6" label="Claude Sonnet 4.6">`claude-sonnet-4-6`</Where> <Where from-model="sonnet-4-5" label="Claude Sonnet 4.5">`claude-sonnet-4-5`</Where> <Where from-model="sonnet-4" label="Claude Sonnet 4">`claude-sonnet-4-20250514`</Where> <Where from-model="haiku-5-5" label="Claude Haiku 5.5">`claude-haiku-5-5`</Where> <Where from-model="haiku-4-5" label="Claude Haiku 4.5">`claude-haiku-4-5`</Where>, dengan ID untuk platform Anda:

| Platform | Claude Sonnet 5.6 |
| ----- | ----- |
| Claude API | `claude-sonnet-5-6` |
| Amazon Bedrock (`bedrock-runtime`) | `global.anthropic.claude-sonnet-5-6` |
| Claude Platform on AWS | `claude-sonnet-5-6` |
| Claude Models on Google Cloud (Anthropic managed) | `claude-sonnet-5-6` |
| Claude Models on Google Cloud (Google managed) | `claude-sonnet-5-6` |
| Microsoft Foundry | `claude-sonnet-5-6` |

ID baru ini bersifat tetap, tanpa sufiks tanggal atau alias terpisah. Periksa apakah bagian lain dari penyiapan Anda mendukungnya:

* **Konstanta SDK:** Untuk mendapatkan konstanta model, perbarui ke [versi terbaru SDK Anda](https://platform.claude.com/docs/id/cli-sdks-libraries/overview#latest-versions).
* **Framework dan gateway:** Jika milik Anda menyesuaikan permintaan berdasarkan ID model, gunakan rilis yang mengenali ID baru. Jika tidak, ia mungkin mengirim pengaturan yang ditolak model.
* **Endpoint Amazon Bedrock:** ID ini untuk `bedrock-runtime` (API `InvokeModel` dan `Converse`). Jika Anda memanggil `bedrock-mantle` dan [model yang didukungnya](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#supported-models) tidak mencakup Claude Sonnet 5.6, panggil `bedrock-runtime` sebagai gantinya. Sebelum Anda mengganti endpoint, periksa [dukungan untuk fitur yang Anda gunakan](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#feature-support), seperti penghitungan token.
* **Region Amazon Bedrock:** Prefiks `global` memungkinkan AWS merutekan permintaan Anda ke seluruh dunia. Untuk menjaganya dalam satu wilayah geografis, Anda memerlukan prefiks wilayah geografis tersebut. Sebelum beralih, [periksa prefiks mana yang diterima Claude Sonnet 5.6](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#api-model-ids), karena model mungkin tidak menerima prefiks Anda.
* **Microsoft Foundry:** Deploy model dengan **Custom settings**, dan pilih [opsi hosting](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#hosting-options)-nya, yang menentukan tempat prompt Anda diproses. Default-nya, **Hosted on Azure**, [tidak mendukung beberapa fitur](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#additional-features-not-supported-when-hosted-on-azure), dan tidak semua langganan Azure dapat menggunakannya.

## Persyaratan permintaan

Permintaan yang melanggar salah satu aturan berikut dapat mengembalikan error 400:

* **Thinking:** Hilangkan `thinking` (csharp, go: `Thinking`), atau atur tipenya ke [`"adaptive"`](https://platform.claude.com/docs/id/build-with-claude/thinking). Anda tidak dapat [menonaktifkan thinking](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking) atau mengatur anggaran thinking.
* **Giliran sebelumnya:** Saat Anda mengirim kembali blok thinking, [biarkan semua yang ada sebelum blok tersebut tidak berubah](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#keep-earlier-turns-unchanged).
* **Pilihan alat:** Gunakan `auto` atau `none`. Sebagai pengganti `any` atau `tool`, gunakan [alternatif untuk penggunaan alat paksa](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools#alternatives-to-forced-tool-use).
* **Parameter sampling:** Hilangkan [`temperature`, `top_p`, dan `top_k`](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#sampling-parameters).
* **Prefill:** Jangan akhiri `messages` (csharp, go: `Messages`) dengan giliran asisten yang di-prefill.

Permintaan ini mengikuti aturan tersebut dan mengatur [effort](https://platform.claude.com/docs/id/build-with-claude/effort), satu-satunya parameter permintaan yang mengontrol seberapa banyak model berpikir:

<CodeGroup>
  <CodeGroupItem>
    Permintaan ini mengirim token akses dari proses [masuk melalui CLI](https://platform.claude.com/docs/id/manage-claude/authentication#sign-in-with-the-cli) Anda. Workload, seperti job CI, menggunakan token dari [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#authenticate-from-your-workload) sebagai gantinya. Jika Anda memiliki kunci API pengembang, [kirim kunci tersebut sebagai pengganti token](https://platform.claude.com/docs/id/manage-claude/api-keys#run-the-docs-samples-with-a-key).

    ```bash cURL
    curl https://api.anthropic.com/v1/messages \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -H "content-type: application/json" \
      -d '{
        "model": "claude-sonnet-5-6",
        "max_tokens": 4096,
        "messages": [{
          "role": "user",
          "content": "Analyze the trade-offs between microservices and monolithic architectures"
        }],
        "output_config": {
          "effort": "medium"
        }
      }'
    ```
  </CodeGroupItem>

  ```bash CLI
  ant messages create \
    --model claude-sonnet-5-6 \
    --max-tokens 4096 \
    --output-config '{effort: medium}' \
    --message '{role: user, content: "Analyze the trade-offs between microservices and monolithic architectures"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  response = client.messages.create(
      model="claude-sonnet-5-6",
      max_tokens=4096,
      messages=[
          {
              "role": "user",
              "content": "Analyze the trade-offs between microservices and monolithic architectures",
          }
      ],
      output_config={"effort": "medium"},
  )

  print(f"Stop reason: {response.stop_reason}")
  for block in response.content:
      if block.type == "text":
          print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.messages.create({
    model: "claude-sonnet-5-6",
    max_tokens: 4096,
    messages: [
      {
        role: "user",
        content: "Analyze the trade-offs between microservices and monolithic architectures"
      }
    ],
    output_config: {
      effort: "medium"
    }
  });

  console.log(`Stop reason: ${response.stop_reason}`);
  const textBlock = response.content.find((block) => block.type === "text");
  console.log(textBlock?.text);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5_6,
      MaxTokens = 4096,
      Messages = [
          new UserMessageParam
          {
              Content = "Analyze the trade-offs between microservices and monolithic architectures"
          }
      ],
      OutputConfig = new OutputConfig
      {
          Effort = Effort.Medium
      }
  };

  var message = await client.Messages.Create(parameters);
  Console.WriteLine($"Stop reason: {message.StopReason?.Raw()}");
  foreach (var block in message.Content)
  {
      if (block.TryPickText(out var textBlock))
      {
          Console.WriteLine(textBlock.Text);
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet5_6,
  	MaxTokens: 4096,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Analyze the trade-offs between microservices and monolithic architectures")),
  	},
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortMedium,
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println("Stop reason:", response.StopReason)
  for _, block := range response.Content {
  	if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
  		fmt.Println(textBlock.Text)
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_5_6)
      .maxTokens(4096L)
      .addUserMessage("Analyze the trade-offs between microservices and monolithic architectures")
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.MEDIUM)
          .build())
      .build();

  Message response = client.messages().create(params);
  response.stopReason().ifPresent(reason -> IO.println("Stop reason: " + reason));
  response.content().stream()
      .flatMap(block -> block.text().stream())
      .forEach(textBlock -> IO.println(textBlock.text()));
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 4096,
      messages: [
          ['role' => 'user', 'content' => 'Analyze the trade-offs between microservices and monolithic architectures']
      ],
      model: Model::CLAUDE_SONNET_5_6,
      outputConfig: ['effort' => 'medium'],
  );

  echo "Stop reason: {$message->stopReason}", PHP_EOL;
  foreach ($message->content as $block) {
      if ($block instanceof \Anthropic\Messages\TextBlock) {
          echo $block->text, PHP_EOL;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_5_6,
    max_tokens: 4096,
    messages: [
      { role: "user", content: "Analyze the trade-offs between microservices and monolithic architectures" }
    ],
    output_config: {
      effort: "medium"
    }
  )

  puts "Stop reason: #{message.stop_reason}"
  message.content.each do |block|
    puts block.text if block.is_a?(Anthropic::Models::TextBlock)
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = MessageParam::user(
      "Analyze the trade-offs between microservices and monolithic architectures",
  );
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet5_6)
      .max_tokens(4096)
      .messages([question])
      .output_config(OutputConfig::new().effort(EffortLevel::Medium))
      .build();
  let response = client.messages().create(params).await?;

  if let Some(stop_reason) = &response.stop_reason {
      println!("Stop reason: {stop_reason}");
  }
  println!("{}", response.text());
  ```
</CodeGroup>

## Perubahan yang merusak kompatibilitas

Perubahan ini dapat membuat permintaan gagal atau merusak kode yang menangani responsnya.

### Thinking tidak dapat dinonaktifkan

Claude Sonnet 5.6 [hanya menerima pemikiran adaptif](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#thinking-cant-be-disabled), di mana model menentukan kapan dan seberapa banyak berpikir. Permintaan yang menonaktifkan thinking mengembalikan `invalid_request_error` 400:

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

```text wrap
"thinking.type.between_tools" is not supported for this model. Use "thinking.type.adaptive" and to minimize thinking, set "output_config.effort" to "low".
```

</Where>

<Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-5-5 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 5.5 or Claude Haiku 4.5">

```text wrap
"thinking.type.disabled" is not supported for this model. Use "thinking.type.adaptive" and to minimize thinking, set "output_config.effort" to "low".
```

</Where>

<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

Permintaan yang menghilangkan `thinking` (csharp, go: `Thinking`) berjalan tanpa thinking pada model Anda saat ini. Pada Claude Sonnet 5.6, permintaan tersebut berjalan dengan thinking dan tidak mengembalikan error.

</Where>

Jika kode Anda berjalan tanpa thinking, ikuti langkah-langkah berikut:

1. Kirim `thinking: {"type": "adaptive"}`, atau hilangkan field tersebut.
2. Mulailah dengan effort `low`. Pada tingkat itu, model berpikir lebih sedikit, dapat melewatkan thinking pada permintaan yang lebih sederhana, dan lebih jarang memeriksa pekerjaannya.
3. Naikkan `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) sebesar [jumlah untuk kasus penggunaan Anda](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#thinking-off-use-cases).
4. [Tangani blok thinking](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#thinking-in-responses) dalam respons.

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

Sebelumnya, pada Claude Sonnet 5.5:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-5-5",
      "max_tokens": 4096,
      "thinking": {"type": "between_tools"},
      "output_config": {"effort": "high"},
      "messages": [{"role": "user", "content": "..."}]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-sonnet-5-5 \
    --max-tokens 4096 \
    --thinking '{type: between_tools}' \
    --output-config '{effort: high}' \
    --message '{role: user, content: "..."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-sonnet-5-5",
      max_tokens=4096,
      thinking={"type": "between_tools"},
      output_config={"effort": "high"},
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-sonnet-5-5",
    max_tokens: 4096,
    thinking: { type: "between_tools" },
    output_config: { effort: "high" },
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5_5,
      MaxTokens = 4096,
      Thinking = new ThinkingConfigBetweenTools(),
      OutputConfig = new() { Effort = Effort.High },
      Messages = [new UserMessageParam { Content = "..." }],
  });
  ```

  ```go Go
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet5_5,
  	MaxTokens: 4096,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfBetweenTools: &anthropic.ThinkingConfigBetweenToolsParam{},
  	},
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortHigh,
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_5_5)
      .maxTokens(4096L)
      .thinking(ThinkingConfigBetweenTools.builder().build())
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.HIGH)
          .build())
      .addUserMessage("...")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_SONNET_5_5,
      maxTokens: 4096,
      thinking: ThinkingConfigBetweenTools::with(),
      outputConfig: OutputConfig::with(effort: Effort::HIGH),
      messages: [['role' => 'user', 'content' => '...']],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_5_5,
    max_tokens: 4096,
    thinking: Anthropic::ThinkingConfigBetweenTools.new,
    output_config: { effort: Anthropic::OutputConfig::Effort::HIGH },
    messages: [{ role: "user", content: "..." }]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet5_5)
      .max_tokens(4096)
      .thinking(ThinkingConfigParam::between_tools())
      .output_config(OutputConfig::new().effort(EffortLevel::High))
      .messages([MessageParam::user("...")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

</Where>

<Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-5-5 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 5.5 or Claude Haiku 4.5">

Sebelumnya, pada model seperti Claude Sonnet 5:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-5",
      "max_tokens": 4096,
      "thinking": {"type": "disabled"},
      "output_config": {"effort": "high"},
      "messages": [{"role": "user", "content": "..."}]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-sonnet-5 \
    --max-tokens 4096 \
    --thinking '{type: disabled}' \
    --output-config '{effort: high}' \
    --message '{role: user, content: "..."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-sonnet-5",
      max_tokens=4096,
      thinking={"type": "disabled"},
      output_config={"effort": "high"},
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-sonnet-5",
    max_tokens: 4096,
    thinking: { type: "disabled" },
    output_config: { effort: "high" },
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5,
      MaxTokens = 4096,
      Thinking = new ThinkingConfigDisabled(),
      OutputConfig = new() { Effort = Effort.High },
      Messages = [new UserMessageParam { Content = "..." }],
  });
  ```

  ```go Go
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet5,
  	MaxTokens: 4096,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfDisabled: &anthropic.ThinkingConfigDisabledParam{},
  	},
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortHigh,
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_5)
      .maxTokens(4096L)
      .thinking(ThinkingConfigDisabled.builder().build())
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.HIGH)
          .build())
      .addUserMessage("...")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_SONNET_5,
      maxTokens: 4096,
      thinking: ThinkingConfigDisabled::with(),
      outputConfig: OutputConfig::with(effort: Effort::HIGH),
      messages: [['role' => 'user', 'content' => '...']],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_5,
    max_tokens: 4096,
    thinking: Anthropic::ThinkingConfigDisabled.new,
    output_config: { effort: Anthropic::OutputConfig::Effort::HIGH },
    messages: [{ role: "user", content: "..." }]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet5)
      .max_tokens(4096)
      .thinking(ThinkingConfigParam::disabled())
      .output_config(OutputConfig::new().effort(EffortLevel::High))
      .messages([MessageParam::user("...")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

</Where>

Sesudahnya, pada Claude Sonnet 5.6:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-5-6",
      "max_tokens": 20000,
      "thinking": {"type": "adaptive"},
      "output_config": {"effort": "low"},
      "messages": [{"role": "user", "content": "..."}]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-sonnet-5-6 \
    --max-tokens 20000 \
    --thinking '{type: adaptive}' \
    --output-config '{effort: low}' \
    --message '{role: user, content: "..."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-sonnet-5-6",
      max_tokens=20000,
      thinking={"type": "adaptive"},
      output_config={"effort": "low"},
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-sonnet-5-6",
    max_tokens: 20000,
    thinking: { type: "adaptive" },
    output_config: { effort: "low" },
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5_6,
      MaxTokens = 20000,
      Thinking = new ThinkingConfigAdaptive(),
      OutputConfig = new() { Effort = Effort.Low },
      Messages = [new UserMessageParam { Content = "..." }],
  });
  ```

  ```go Go
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet5_6,
  	MaxTokens: 20000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
  	},
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortLow,
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_5_6)
      .maxTokens(20000L)
      .thinking(ThinkingConfigAdaptive.builder().build())
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.LOW)
          .build())
      .addUserMessage("...")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_SONNET_5_6,
      maxTokens: 20000,
      thinking: ThinkingConfigAdaptive::with(),
      outputConfig: OutputConfig::with(effort: Effort::LOW),
      messages: [['role' => 'user', 'content' => '...']],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_5_6,
    max_tokens: 20000,
    thinking: Anthropic::ThinkingConfigAdaptive.new,
    output_config: { effort: Anthropic::OutputConfig::Effort::LOW },
    messages: [{ role: "user", content: "..." }]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet5_6)
      .max_tokens(20_000)
      .thinking(ThinkingConfigParam::adaptive())
      .output_config(OutputConfig::new().effort(EffortLevel::Low))
      .messages([MessageParam::user("...")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

Thinking memerlukan waktu dan menggunakan token output. Tabel ini menunjukkan berapa banyak ruang yang perlu ditambahkan pada effort `low` untuk kode yang sebelumnya berjalan tanpa thinking:

| Kasus penggunaan | Rekomendasi | Naikkan `max_tokens` sebesar |
| ----- | ----- | ----- |
| Coding, agen, dan dokumen | Beralih ke Claude Sonnet 5.6. | Sekitar 16.000 |
| Classifier | Beralih ke Claude Sonnet 5.6. | Sekitar 1.024 |
| Chat dan dukungan | Uji terlebih dahulu, karena balasan dapat dimulai lebih lambat. | Sekitar 1.024 |

Jika batas baru lebih besar dari 21.333, SDK mengharuskan Anda untuk [melakukan streaming respons](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#long-requests).

Jika Anda memerlukan respons cepat, coba opsi berikut secara berurutan:

1. Gunakan effort `low`.
2. Jika respons masih terlalu lambat, [minta model untuk berpikir lebih sedikit](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6#migrate-from-thinking-off) melalui prompt. Ini dapat menurunkan kualitas, terutama pada tugas yang memerlukan penalaran.
3. Hanya jika keduanya tidak cukup cepat, <Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">tetap gunakan Claude Sonnet 5.5 dengan thinking dinonaktifkan.</Where> <Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-5-5 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 5.5 or Claude Haiku 4.5">gunakan Claude Sonnet 5.5, yang [menonaktifkan thinking](https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off) dengan `"between_tools"` alih-alih `"disabled"`.</Where>

<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

### Anggaran thinking mengembalikan error

Claude Sonnet 5.6 menolak `thinking: {"type": "enabled", "budget_tokens": N}` dengan error 400:

```text wrap
"thinking.type.enabled" is not supported for this model. Use "thinking.type.adaptive" and "output_config.effort" to control thinking behavior.
```

Ganti anggaran dengan pemikiran adaptif dan tingkat effort. Tidak ada pemetaan tetap dari anggaran ke tingkat, jadi uji dua atau tiga tingkat, mulai dari `medium`. Agar tetap mendapatkan teks thinking, [minta juga ringkasan](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#show-thinking-text).

Sebelumnya, pada model seperti Claude Sonnet 4.6:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-4-6",
      "max_tokens": 16000,
      "thinking": {
        "type": "enabled",
        "budget_tokens": 10000
      },
      "messages": [
        {
          "role": "user",
          "content": "..."
        }
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-sonnet-4-6 \
    --max-tokens 16000 \
    --thinking '{type: enabled, budget_tokens: 10000}' \
    --message '{role: user, content: "..."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-sonnet-4-6",
      max_tokens=16000,
      thinking={"type": "enabled", "budget_tokens": 10000},
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-sonnet-4-6",
    max_tokens: 16000,
    thinking: { type: "enabled", budget_tokens: 10000 },
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeSonnet4_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigEnabled(budgetTokens: 10000),
      Messages = [new UserMessageParam { Content = "..." }]
  };

  var response = await client.Messages.Create(parameters);
  Console.WriteLine(response);
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet4_6,
  	MaxTokens: 16000,
  	Thinking:  anthropic.ThinkingConfigParamOfEnabled(10000),
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_4_6)
      .maxTokens(16000L)
      .enabledThinking(10000L)
      .addUserMessage("...")
      .build();

  Message response = client.messages().create(params);
  IO.println(response);
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 16000,
      messages: [['role' => 'user', 'content' => '...']],
      model: Model::CLAUDE_SONNET_4_6,
      thinking: ['type' => 'enabled', 'budgetTokens' => 10000],
  );
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_4_6,
    max_tokens: 16000,
    thinking: {
      type: "enabled",
      budget_tokens: 10000
    },
    messages: [
      { role: "user", content: "..." }
    ]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet4_6)
      .max_tokens(16_000)
      .thinking(ThinkingConfigParam::enabled(10_000))
      .messages([MessageParam::user("...")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

Sesudahnya, pada Claude Sonnet 5.6:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-5-6",
      "max_tokens": 16000,
      "thinking": {
        "type": "adaptive"
      },
      "output_config": {
        "effort": "medium"
      },
      "messages": [
        {
          "role": "user",
          "content": "..."
        }
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-sonnet-5-6 \
    --max-tokens 16000 \
    --thinking '{type: adaptive}' \
    --output-config '{effort: medium}' \
    --message '{role: user, content: "..."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-sonnet-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive"},
      output_config={"effort": "medium"},  # or "max", "xhigh", "high", "low"
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-sonnet-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive" },
    output_config: { effort: "medium" }, // or "max", "xhigh", "high", "low"
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive(),
      OutputConfig = new OutputConfig { Effort = Effort.Medium }, // or Max, Xhigh, High, Low
      Messages = [new UserMessageParam { Content = "..." }]
  };

  var response = await client.Messages.Create(parameters);
  Console.WriteLine(response);
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet5_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
  	},
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortMedium, // or Max, Xhigh, High, Low
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder().build())
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.MEDIUM) // or MAX, XHIGH, HIGH, LOW
          .build())
      .addUserMessage("...")
      .build();

  Message response = client.messages().create(params);
  IO.println(response);
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 16000,
      messages: [['role' => 'user', 'content' => '...']],
      model: Model::CLAUDE_SONNET_5_6,
      thinking: ['type' => 'adaptive'],
      outputConfig: ['effort' => 'medium'], // or 'max', 'xhigh', 'high', 'low'
  );
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_5_6,
    max_tokens: 16000,
    thinking: {
      type: "adaptive"
    },
    output_config: {
      effort: "medium" # or "max", "xhigh", "high", "low"
    },
    messages: [
      { role: "user", content: "..." }
    ]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet5_6)
      .max_tokens(16_000)
      .thinking(ThinkingConfigParam::adaptive())
      .output_config(OutputConfig::new().effort(EffortLevel::Medium)) // or Max, XHigh, High, Low
      .messages([MessageParam::user("...")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

</Where>

### Respons dapat dimulai dengan blok thinking

Setiap respons dari Claude Sonnet 5.6 [dapat dimulai dengan blok `thinking`](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#responses-can-start-with-thinking-blocks). Periksa apakah kode Anda menanganinya:

* **Baca blok konten berdasarkan `type`:** Kode yang membaca `content[0].text` akan rusak ketika blok `thinking` muncul lebih dulu.
* **Kirim kembali blok tersebut:** Dalam loop penggunaan alat, [kirim kembali setiap blok `thinking` tanpa perubahan](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#send-thinking-blocks-back), termasuk yang kosong.
* **Periksa alasan berhenti:** Thinking [ditagih sebagai output](https://platform.claude.com/docs/id/build-with-claude/thinking/pricing) dan dihitung dalam `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`). Respons dapat berhenti dengan [`stop_reason: "max_tokens"`](https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting#stopped-at-max-tokens) sebelum ada teks apa pun.

#### Tampilkan teks thinking atau pembaruan progres

Secara default, blok `thinking` memiliki signature dan tidak memiliki teks. Hal ini menyembunyikan penalaran model dan [pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates) yang ditulisnya di antara pemanggilan alat. <Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">Antarmuka yang menampilkan pembaruan tersebut dengan `between_tools` berhenti menampilkannya.</Where> <Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-5-5 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 5.5 or Claude Haiku 4.5">Model Anda saat ini mengembalikan pembaruan tersebut dalam blok `text`. Pada Claude Sonnet 5.6, pembaruan yang lebih panjang dari satu atau dua kalimat tiba dalam blok `thinking`, sehingga antarmuka Anda berhenti menampilkannya.</Where>

Untuk mendapatkan teksnya, atur `display` (ruby: `display_`; csharp, go: `Display`) dalam [konfigurasi thinking](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#display-values) Anda ke salah satu nilai berikut:

* **`"updates"`:** Hanya mengembalikan ringkasan setiap pembaruan progres. Memerlukan header beta `thinking-display-updates-2026-08-18`.
* **`"summarized"`:** Mengembalikan ringkasan penalaran beserta pembaruan progres. <Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">Ini adalah default model Anda saat ini.</Where>

Kemudian, render blok `text` dan blok `thinking` yang tidak kosong sesuai urutan kedatangannya. Anda juga dapat [meminta pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6#user-facing-progress-updates) dalam prompt Anda.

### Mengedit giliran sebelumnya mengembalikan error secara default

Saat Anda mengirim kembali blok thinking, API [memeriksa bahwa tidak ada yang berubah sebelum blok tersebut](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#editing-earlier-turns): prompt sistem, alat, dan setiap pesan sebelumnya. Secara default, permintaan yang gagal dalam [pemeriksaan prefiks](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#prefix-check) ini mengembalikan [error 400 “bound to a different conversation”](https://platform.claude.com/docs/id/api/errors#thinking-block-conversation-mismatch).

Model Anda saat ini <Where from-model="sonnet-5-5 haiku-5-5" label="Claude Sonnet 5.5 or Claude Haiku 5.5">[mungkin menerima permintaan yang sama](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#possible-400-error)</Where> <Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">tidak menjalankan pemeriksaan ini</Where>, sehingga kode yang berfungsi di sana masih bisa gagal. Sebelum beralih, buat percakapan Anda bersifat append-only:

1. [Periksa apakah kode Anda melakukan pengeditan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#what-to-check). Jika produk seperti Claude Agent SDK mengelola riwayat Anda, Anda [mungkin tidak perlu mengubah apa pun](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#who-is-affected).
2. Ganti setiap pengeditan. Misalnya, Anda dapat [mengubah instruksi atau alat tanpa pengeditan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/change-tools-or-instructions).
3. Jika daftar alat server MCP dapat berubah, [sematkan daftar tersebut](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector#pin-mcp-tool-list).
4. Uji pada Claude Sonnet 5.6, di luar batch. [Item batch yang gagal](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation#batches) tidak mengembalikan error secara default, dan API dapat membuang blok yang gagal.

Beberapa langkah dalam panduan ini mengubah prompt sistem atau alat Anda. <Where from-model="sonnet-5-5 haiku-5-5" label="Claude Sonnet 5.5 or Claude Haiku 5.5">Lakukan perubahan tersebut dalam percakapan baru, karena pemeriksaan ini juga mencakup blok thinking dari model Anda saat ini. Jika percakapan yang sedang berjalan memerlukan pengeditan atau sudah memilikinya, selesaikan percakapan itu pada model Anda saat ini atau [buang blok yang gagal](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#drop-failing-blocks).</Where> <Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">Anda dapat melakukan perubahan tersebut saat beralih. Jika percakapan sudah berisi blok dari [model dengan pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#outcomes), [buang juga blok yang gagal](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#drop-failing-blocks).</Where>

#### Jika Anda tidak dapat menghindari pengeditan

Kirim header beta `thinking-binding-controls-2026-08-01`, dan atur `prefix_mismatch_behavior` (java, php: `prefixMismatchBehavior`; csharp, go: `PrefixMismatchBehavior`) ke `"drop_block"` hingga percakapan berakhir:

```json
{
  "model": "claude-sonnet-5-6",
  "max_tokens": 16000,
  "thinking": {
    "type": "adaptive",
    "block_binding": { "prefix_mismatch_behavior": "drop_block" }
  },
  "messages": [{ "role": "user", "content": "..." }]
}
```

API membuang blok thinking yang gagal dan mencantumkannya dalam array tingkat atas `input_transformations` (java, php: `inputTransformations`; csharp, go: `InputTransformations`) pada respons. Perlakukan `"drop_block"` sebagai solusi sementara, karena [membuang blok dapat menaikkan token output](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation#drop-block-cost).

<Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-5-5 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 5.5 or Claude Haiku 4.5">

### Penggunaan alat paksa tidak didukung

Claude Sonnet 5.6 menolak `tool_choice` (java, php: `toolChoice`; csharp, go: `ToolChoice`) bertipe `any` atau `tool` dengan error 400, termasuk pada endpoint [penghitungan token](https://platform.claude.com/docs/id/build-with-claude/token-counting):

```text wrap
tool_choice: type "tool" and "any" are not supported for this model.
```

Untuk mengganti penggunaan alat paksa, ikuti langkah-langkah berikut:

1. Kirim `tool_choice: {"type": "auto"}`. Model kemudian dapat menjawab tanpa memanggil alat, jadi tangani kasus tersebut dalam kode Anda.
2. Sebutkan dalam prompt kapan harus menggunakan alat.
3. Tandai alat dengan `strict: true`, dan atur `additionalProperties: false` pada setiap objek dalam skemanya. [Penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use) mendukung [subset JSON Schema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#json-schema-limitations).
4. Untuk alat strict, perbarui [kata kunci skema](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#schema-keywords) dan [penanganan respons](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#schema-checks) Anda.

Sebelumnya, pada model seperti Claude Sonnet 5:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-5",
      "max_tokens": 1024,
      "tools": [{
        "name": "get_weather",
        "description": "Get the current weather in a given location",
        "input_schema": {
          "type": "object",
          "properties": {
            "location": {
              "type": "string",
              "description": "The city and state, e.g. San Francisco, CA"
            }
          },
          "required": ["location"],
          "additionalProperties": false
        }
      }],
      "tool_choice": {"type": "tool", "name": "get_weather"},
      "messages": [{"role": "user", "content": "What is the weather in Paris?"}]
    }'
  ```

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-sonnet-5
  max_tokens: 1024
  tools:
    - name: get_weather
      description: Get the current weather in a given location
      input_schema:
        type: object
        properties:
          location:
            type: string
            description: The city and state, e.g. San Francisco, CA
        required: [location]
        additionalProperties: false
  tool_choice:
    type: tool
    name: get_weather
  messages:
    - role: user
      content: What's the weather in Paris?
  YAML
  ```

  ```python Python
  client.messages.create(
      model="claude-sonnet-5",
      max_tokens=1024,
      tools=tools,
      tool_choice={"type": "tool", "name": "get_weather"},
      messages=[{"role": "user", "content": "What's the weather in Paris?"}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-sonnet-5",
    max_tokens: 1024,
    tools,
    tool_choice: { type: "tool", name: "get_weather" },
    messages: [{ role: "user", content: "What's the weather in Paris?" }]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5,
      MaxTokens = 1024,
      Tools = [.. tools],
      ToolChoice = new ToolChoiceTool { Name = "get_weather" },
      Messages = [new UserMessageParam { Content = "What's the weather in Paris?" }],
  });
  ```

  ```go Go
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:      anthropic.ModelClaudeSonnet5,
  	MaxTokens:  1024,
  	Tools:      tools,
  	ToolChoice: anthropic.ToolChoiceParamOfTool("get_weather"),
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("What's the weather in Paris?")),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_5)
      .maxTokens(1024L)
      .tools(tools)
      .toolChoice(ToolChoiceTool.of("get_weather"))
      .addUserMessage("What's the weather in Paris?")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_SONNET_5,
      maxTokens: 1024,
      tools: $tools,
      toolChoice: ToolChoiceTool::with(name: 'get_weather'),
      messages: [['role' => 'user', 'content' => "What's the weather in Paris?"]],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_5,
    max_tokens: 1024,
    tools: tools,
    tool_choice: Anthropic::ToolChoiceTool.new(name: "get_weather"),
    messages: [{ role: "user", content: "What's the weather in Paris?" }]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet5)
      .max_tokens(1024)
      .tools(tools)
      .tool_choice(ToolChoice::tool("get_weather"))
      .messages([MessageParam::user("What's the weather in Paris?")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

Sesudahnya, pada Claude Sonnet 5.6:

<CodeGroup>
  ```bash cURL
  # aktifkan penggunaan alat mode ketat
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-5-6",
      "max_tokens": 1024,
      "tools": [{
        "name": "get_weather",
        "description": "Get the current weather in a given location",
        "input_schema": {
          "type": "object",
          "properties": {
            "location": {
              "type": "string",
              "description": "The city and state, e.g. San Francisco, CA"
            }
          },
          "required": ["location"],
          "additionalProperties": false
        },
        "strict": true
      }],
      "tool_choice": {"type": "auto"},
      "messages": [{
        "role": "user",
        "content": "What is the weather in Paris? Use the get_weather tool."
      }]
    }'
  ```

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-sonnet-5-6
  max_tokens: 1024
  tools:
    - name: get_weather
      description: Get the current weather in a given location
      input_schema:
        type: object
        properties:
          location:
            type: string
            description: The city and state, e.g. San Francisco, CA
        required: [location]
        additionalProperties: false
      # aktifkan penggunaan alat yang ketat (strict)
      strict: true
  tool_choice:
    type: auto
  messages:
    - role: user
      content: What's the weather in Paris? Use the get_weather tool.
  YAML
  ```

  ```python Python
  client.messages.create(
      model="claude-sonnet-5-6",
      max_tokens=1024,
      # aktifkan penggunaan alat mode ketat (strict)
      tools=[{**tool, "strict": True} for tool in tools],
      tool_choice={"type": "auto"},
      messages=[
          {
              "role": "user",
              "content": "What's the weather in Paris? Use the get_weather tool.",
          }
      ],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-sonnet-5-6",
    max_tokens: 1024,
    // aktifkan penggunaan alat yang ketat (strict)
    tools: tools.map((tool) => ({ ...tool, strict: true })),
    tool_choice: { type: "auto" },
    messages: [
      {
        role: "user",
        content: "What's the weather in Paris? Use the get_weather tool."
      }
    ]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5_6,
      MaxTokens = 1024,
      // aktifkan penggunaan alat ketat (strict)
      Tools = [.. tools.Select(tool => tool with { Strict = true })],
      ToolChoice = new ToolChoiceAuto(),
      Messages =
      [
          new UserMessageParam
          {
              Content = "What's the weather in Paris? Use the get_weather tool.",
          },
      ],
  });
  ```

  ```go Go
  // aktifkan penggunaan alat yang ketat (strict)
  var strictTools []anthropic.ToolUnionParam
  for _, tool := range tools {
  	strictTool := *tool.OfTool
  	strictTool.Strict = anthropic.Bool(true)
  	strictTools = append(strictTools, anthropic.ToolUnionParam{OfTool: &strictTool})
  }
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:      anthropic.ModelClaudeSonnet5_6,
  	MaxTokens:  1024,
  	Tools:      strictTools,
  	ToolChoice: anthropic.ToolChoiceUnionParam{OfAuto: &anthropic.ToolChoiceAutoParam{}},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(
  			anthropic.NewTextBlock("What's the weather in Paris? Use the get_weather tool."),
  		),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_5_6)
      .maxTokens(1024L)
      // aktifkan penggunaan alat yang ketat (strict)
      .tools(tools.stream()
          .map(tool -> tool.tool()
              .map(customTool -> customTool.toBuilder()
                  .strict(true)
                  .build())
              .map(ToolUnion::ofTool)
              .orElse(tool))
          .toList())
      .toolChoice(ToolChoiceAuto.builder().build())
      .addUserMessage("What's the weather in Paris? Use the get_weather tool.")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_SONNET_5_6,
      maxTokens: 1024,
      // aktifkan penggunaan alat secara ketat
      tools: array_map(fn (Tool $tool) => $tool->withStrict(true), $tools),
      toolChoice: ToolChoiceAuto::with(),
      messages: [
          [
              'role' => 'user',
              'content' => "What's the weather in Paris? Use the get_weather tool.",
          ],
      ],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_5_6,
    max_tokens: 1024,
    # aktifkan penggunaan alat yang ketat (strict)
    tools: tools.map { |tool| tool.merge(strict: true) },
    tool_choice: Anthropic::ToolChoiceAuto.new,
    messages: [
      { role: "user", content: "What's the weather in Paris? Use the get_weather tool." }
    ]
  )
  ```

  ```rust Rust
  let question = MessageParam::user("What's the weather in Paris? Use the get_weather tool.");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet5_6)
      .max_tokens(1024)
      // aktifkan penggunaan alat yang ketat
      .tools(tools.map(|tool| tool.strict(true)))
      .tool_choice(ToolChoice::auto())
      .messages([question])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

Dalam permintaan Anda sendiri, atur tingkat effort dan [sisakan ruang untuk thinking](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#thinking-off-use-cases), atau respons dapat berhenti sebelum pemanggilan alat. Atur `strict: true` hanya pada alat yang membutuhkannya. Toolset MCP, penggunaan komputer, dan penggunaan browser tidak menerimanya.

</Where>

<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

### Parameter sampling mengembalikan error

Claude Sonnet 5.6 mengembalikan error 400 jika body permintaan berisi `temperature`, `top_p`, atau `top_k`, bahkan pada nilai default-nya. Hapus parameter tersebut, dan arahkan model melalui prompt Anda sebagai gantinya. Versi API sebelum `2026-10-21` hanya mengembalikan error untuk nilai non-default, atau untuk `temperature` dan `top_p` secara bersamaan.

</Where>

<Where from-model="sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

### Prefill mengembalikan error

Claude Sonnet 5.6 menolak giliran asisten terakhir yang di-prefill dengan error 400:

```text wrap
This model does not support assistant message prefill. The conversation must end with a user message.
```

Ganti setiap prefill sesuai dengan tujuannya:

* **Format output:** Gunakan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs), dan perbarui [kata kunci skema](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#schema-keywords) dan [penanganan respons](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#schema-checks) Anda. Untuk klasifikasi, Anda dapat menggunakan alat dengan field enum sebagai gantinya.
* **Pembukaan:** Minta jawaban langsung dalam prompt sistem.
* **Penolakan yang tidak diinginkan:** Instruksi yang jelas dalam pesan pengguna biasanya sudah cukup.
* **Kelanjutan:** Pindahkan ke pesan pengguna, misalnya “Respons Anda sebelumnya terputus dan berakhir dengan `[previous_response]`. Lanjutkan dari bagian terakhir.”
* **Pengingat konteks:** Letakkan di giliran pengguna.

</Where>

### Output terstruktur dapat berhenti tanpa memenuhi skema Anda

Dengan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) atau [penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use), Claude Sonnet 5.6 dapat [gagal memenuhi skema Anda](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#schema-checks). Anda kemudian mendapatkan respons 200 dengan alasan berhenti `schema_enforcement_failed`, dan output-nya hilang atau belum selesai. Amazon Bedrock justru melaporkan kegagalan tersebut sebagai error 400, atau sebagai event `error` jika Anda melakukan streaming respons.

Buang [output yang tidak valid](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/output-that-never-matches), dan coba ulang dalam jumlah terbatas. Percobaan ulang jarang membantu ketika teks sumber Anda tidak memiliki nilai yang diwajibkan skema.

Untuk mengurangi kemungkinan kegagalan, perbarui permintaan Anda:

* **Izinkan nilai yang hilang:** Jika skema mewajibkan nilai yang tidak ada dalam teks sumber Anda, model dapat mengarangnya atau gagal memenuhi skema. Izinkan `null` untuk nilai tersebut, misalnya dengan cabang `{"type": "null"}` dalam `anyOf`. Meminta `null` dalam prompt Anda saja tidak cukup.
* **Sisakan ruang di `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`):** Respons dapat menggunakan lebih banyak token output daripada yang dikembalikannya. Sediakan sekitar dua kali output yang Anda harapkan, termasuk thinking.

Kemudian, beralihlah ke [versi terbaru SDK Anda](https://platform.claude.com/docs/id/cli-sdks-libraries/overview#latest-versions), dan perbarui kode yang membaca respons:

* **Periksa alasan berhenti terlebih dahulu:** Gunakan output JSON hanya pada `end_turn`, dan jalankan pemanggilan alat hanya pada `tool_use`.
* **Baca JSON dari blok `text` terakhir:** Blok sebelumnya dapat berisi JSON yang belum selesai.
* **Baca nilai berdasarkan kunci:** Field mungkin tidak mengikuti urutan skema Anda.
* **Tangkap error parsing:** Di Python dan TypeScript, `client.messages.parse()` dapat memunculkan error JSON.
* **Coba ulang error 429 dan 529:** API dapat mengembalikannya saat [mengompilasi skema output JSON](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/later-models#schema-compilation).

Jika Anda melakukan streaming, lakukan dua perubahan lagi:

* **Naikkan idle timeout yang pendek:** Output tiba dalam potongan yang lebih besar, dengan jeda hingga 30 detik antar-event.
* **Buang pemanggilan alat yang belum selesai:** Jika pemanggilan tidak memiliki event `content_block_stop`, jangan jalankan atau kirim kembali. Stream tersebut dapat berakhir dengan event `error`.

### Sebagian besar kata kunci skema nonstandar mengembalikan error

Dengan output terstruktur atau alat strict, sebagian besar [kata kunci yang bukan bagian dari JSON Schema](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#schema-keywords) mengembalikan error 400. Hapus kata kunci tersebut, dan ganti `nullable` dengan `anyOf` yang mencantumkan skema asli dan `{"type": "null"}`. Mengubah skema alat dalam percakapan yang sedang berjalan [dihitung sebagai pengeditan](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#keep-earlier-turns-unchanged).

[Batasan JSON Schema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#json-schema-limitations) lainnya masih berlaku, tetapi [batas kompleksitas](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#explicit-limits) lebih tinggi dibandingkan pada Claude 5.5 dan model sebelumnya. Permintaan dapat memiliki 256 alat strict alih-alih 20, dan batas pada parameter opsional serta parameter bertipe union tidak berlaku.

<Where from-model="sonnet-4-5 haiku-4-5" label="Claude Sonnet 4.5 or Claude Haiku 4.5">

### Parameter `output_format` dapat mengembalikan error

Parameter `output_format` yang sudah deprecated mengembalikan error 400 tanpa header beta `structured-outputs-2025-11-13`. [Pindahkan nilainya](https://platform.claude.com/docs/id/build-with-claude/structured-outputs#migrating-from-the-beta) ke `output_config.format` (ruby: `output_config.format_`; java, php: `outputConfig.format`; csharp, go: `OutputConfig.Format`).

</Where>

### Penggunaan komputer memerlukan toolset

Claude Sonnet 5.6 mendukung [penggunaan komputer](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool) melalui toolset `computer_toolset_20260801` dan mengembalikan error 400 untuk setiap versi alat sebelumnya. <Where from-model="sonnet-5-5 haiku-5-5" label="Claude Sonnet 5.5 or Claude Haiku 5.5">Hal ini [memengaruhi kode di Amazon Bedrock](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#computer-use-toolset), tempat model Anda saat ini menerima `computer_20251124`.</Where>

Untuk beralih dari versi sebelumnya, ikuti langkah-langkah berikut:

1. Ganti alat dengan toolset, dan hapus header beta alat tersebut.
2. [Perbarui permintaan dan loop agen Anda](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool#migrate-from-computer-20251124). Dengan toolset, Claude dapat mengirim beberapa aksi dalam satu giliran.
3. Hapus header beta `fine-grained-tool-streaming-2025-05-14` apa pun, yang mengembalikan error 400 dengan toolset. Sebagai gantinya, atur `eager_input_streaming: true` pada setiap alat yang ditentukan pengguna yang membutuhkannya.

<Where from-model="sonnet-4" label="Claude Sonnet 4">

### Versi alat sebelumnya perlu diperbarui

Claude Sonnet 5.6 hanya menerima versi `text_editor_20250728` dari [alat editor teks](https://platform.claude.com/docs/id/agents-and-tools/tool-use/text-editor-tool). Beri nama alat tersebut `str_replace_based_edit_tool`, dan hapus kode apa pun untuk perintah `undo_edit`. Jika Anda menggunakan eksekusi kode, [tingkatkan juga ke `code_execution_20260521`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool#upgrade-to-latest-tool-version).

</Where>

<Where from-model="sonnet-5-5 sonnet-5 sonnet-4-6 haiku-5-5 haiku-4-5" label="Claude Sonnet 5.5 or Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Haiku 5.5 or Claude Haiku 4.5">

### Alat advisor menerima lebih sedikit advisor

Dengan [alat advisor](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool), yang masih dalam beta, Claude Sonnet 5.6 [hanya menerima advisor berikut](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#advisor-tool):

* Claude Mythos 5.2, Claude Mythos 5.1, Claude Mythos 5
* Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5
* Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5
* Claude Sonnet 5.6 itu sendiri

Ganti advisor lainnya, seperti Claude Sonnet 5.5 atau Claude Opus 4.8, atau permintaan akan mengembalikan error 400. Saran dikembalikan dalam bentuk terenkripsi dalam blok `advisor_redacted_result`, sehingga kode Anda tidak dapat membacanya.

</Where>

### Beberapa nama server MCP mengembalikan error

Dengan [konektor MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector), Claude Sonnet 5.6 [menolak nama server](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#mcp-server-names) yang kosong, terlalu panjang, atau berisi karakter yang tidak didukung, seperti titik dua dalam `localhost:8080`. Error 400 menyebutkan batasannya. Nama pendek yang terdiri dari huruf ASCII, angka, tanda hubung, dan garis bawah, seperti `example-mcp`, tidak perlu diubah. Untuk menguji nama lain, kirim permintaan ke Claude Sonnet 5.6 yang mencantumkan server tersebut.

Untuk memperbaiki nama yang ditolak, ganti nama server di `mcp_servers` (java, php: `mcpServers`; csharp: `McpServers`; go: `MCPServers`) dan `tools` (csharp, go: `Tools`). Dalam percakapan yang sedang berjalan, perbarui juga `server_name` (java, php: `serverName`; csharp, go: `ServerName`) dari setiap blok `mcp_tool_use` yang Anda kirim kembali. Karena hal itu mengedit giliran sebelumnya, [gunakan `"drop_block"`](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#drop-failing-blocks) hingga percakapan berakhir.

<Where from-model="sonnet-5-5 sonnet-5 sonnet-4-6 haiku-5-5" label="Claude Sonnet 5.5 or Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Haiku 5.5">

### Output batch yang diperpanjang tidak tersedia

Header beta `output-300k-2026-03-24` [tidak menaikkan batas output Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#extended-batch-output). Dalam [permintaan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing#extended-output-beta), pertahankan `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) pada 128.000 atau kurang, dan pisahkan output yang lebih panjang ke beberapa permintaan. Jika tidak, API membuat batch, tetapi setiap permintaan yang melebihi batas mendapatkan hasil `errored`.

</Where>

<Where from-model="sonnet-4" label="Claude Sonnet 4">

### Respons dapat berhenti pada batas jendela konteks

Ketika respons memenuhi “context window” (jendela konteks), Claude Sonnet 5.6 berhenti dengan `model_context_window_exceeded`. Tambahkan nilai tersebut ke kode yang [menangani alasan berhenti](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons).

</Where>

<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

### Endpoint regional Google Cloud tidak melayani model ini

Pada Claude Models on Google Cloud (Google managed), endpoint regional tidak melayani Claude Sonnet 5.6. Gunakan [endpoint global atau multi-region](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed#global-multi-region-and-regional-endpoints).

</Where>

## Perubahan lainnya

Perubahan ini dapat memengaruhi aplikasi Anda bahkan ketika setiap permintaan berhasil:

<Where from-model="sonnet-5-5 sonnet-5 sonnet-4-6" label="Claude Sonnet 5.5 or Claude Sonnet 5 or Claude Sonnet 4.6">

* **Effort default:** Permintaan yang tidak mengatur tingkat effort berjalan pada `medium`, turun dari `high`. Atur `high` untuk tetap pada tingkat tersebut, atau [uji beberapa tingkat](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#recommended-changes).

</Where>

* **Ringkasan thinking:** Setiap ringkasan [tiba hanya setelah penalaran selesai](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream). Jika Anda melakukan streaming ringkasan, [tampilkan progres dengan cara lain](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#showing-progress) atau ganti dengan [judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/titles), yang masih dalam beta. Jika Anda menggunakan LiteLLM atau klien yang menunggu teks, [hindari timeout saat Claude berpikir](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#avoiding-timeouts).

* **Peralihan model:** Ketika router, rollback, atau fallback [memindahkan percakapan ke model lain](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#switching-models), tetap kirim riwayat lengkap. API membuang blok thinking yang tidak dapat dibaca model tujuan, dan tidak menagihnya.

  * **Ke Claude Sonnet 5.6:** Penalaran hanya terbawa dari Claude Sonnet 5.5 atau sebelumnya, Claude Opus 5.5 atau sebelumnya, dan Claude Haiku 5.5 atau sebelumnya.
  * **Dari Claude Sonnet 5.6:** Penalaran hanya terbawa ke Claude Opus 5.6. Jika percakapan kembali, Claude Sonnet 5.6 membaca bloknya sendiri lagi.

<Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* **Akun:** Blok thinking Claude Sonnet 5.6 [hanya berfungsi di akun yang menghasilkannya](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#account-bound-thinking) atau di akun yang tertaut. Di akun lain, API membuangnya, jadi putar ulang setiap percakapan tersimpan melalui akun aslinya.

</Where>

* **Pengeditan konteks:** Tidak seperti Claude 5.5 dan model sebelumnya, Claude Sonnet 5.6 tidak mendapatkan peringatan sebelum [`clear_tool_uses_20250919`](https://platform.claude.com/docs/id/build-with-claude/context-editing) menghapus hasil alat lama. Model kemudian mungkin mengambilnya kembali. Baik Claude Sonnet 5.5 maupun Claude Sonnet 5.6 dapat mengarang nilai yang telah dihapus. [Periksa apakah agen Anda menyimpan hasil yang dibutuhkannya](https://platform.claude.com/docs/id/build-with-claude/context-editing#using-with-the-memory-tool).
* **Alat yang dihapus:** Menghapus alat dari permintaan di tengah percakapan [dihitung sebagai pengeditan](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#keep-earlier-turns-unchanged). Bahkan ketika itu tidak mengembalikan error, Claude Sonnet 5.6 mungkin terus memanggil alat tersebut. Sebagai gantinya, [hapus alat dengan blok `tool_removal`](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/change-tools-or-instructions#tool-changes), yang masih dalam beta.
* **Jumlah token:** API dapat menambahkan jumlah token yang berbeda untuk prompt sistem dan alat Anda, jadi bandingkan penggunaan token pada beberapa permintaan utuh. <Where from-model="sonnet-5-5 sonnet-5 haiku-5-5" label="Claude Sonnet 5.5 or Claude Sonnet 5 or Claude Haiku 5.5">Tokenizer-nya sama dengan model Anda saat ini.</Where>

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

* **Batas laju:** Di Claude API, Claude Sonnet 5.6 berbagi [“rate limit” (batas laju)](https://platform.claude.com/docs/id/api/rate-limits) dengan Claude Sonnet 5.5, termasuk batas kustom apa pun. Model ini memiliki [batas ramp](https://platform.claude.com/docs/id/api/rate-limits#ramp-limits) sendiri, jadi pindahkan traffic besar secara bertahap.

</Where>

<Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

### Perubahan dari rilis sebelumnya

Claude Sonnet 5.6 juga mencakup perubahan berikut dari model yang dirilis setelah model Anda:

</Where>

<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* **Tokenizer:** Teks yang sama menghasilkan sekitar 30 persen lebih banyak token, tergantung pada kontennya. Tinjau kembali `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) dan estimasi biaya Anda.

* **Gambar:** [Batas untuk setiap gambar](https://platform.claude.com/docs/id/build-with-claude/vision#evaluate-image-size) naik dari 1.568 menjadi 2.576 piksel pada sisi terpanjang, dan dari 1.568 menjadi 4.784 token visual.

  * **Biaya:** Gambar 2.000×1.500 menggunakan sekitar 2,5 kali lebih banyak token.
  * **Koordinat:** Jika Anda [menskalakan ulang koordinat titik atau bounding box](https://platform.claude.com/docs/id/build-with-claude/vision-coordinates#rescale-coordinates-when-you-cannot-pre-resize), gunakan batas yang lebih tinggi. Batas yang lebih rendah dapat memberikan koordinat yang salah tanpa error.

* **Priority Tier:** Claude Sonnet 5.6 tidak mendukung [Priority Tier](https://platform.claude.com/docs/id/api/service-tiers#supported-models). Jika Anda memiliki komitmen, rencanakan kapasitas tanpanya.

</Where>

<Where from-model="sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* **Input alat:** Argumen pemanggilan alat dapat di-escape secara berbeda, jadi baca dengan parser JSON standar. <Where from-model="sonnet-4" label="Claude Sonnet 4">Nilai string juga mempertahankan baris baru di akhirnya, jadi periksa kode yang memerlukan kecocokan persis.</Where>
* **Konteks dan output:** [Jendela konteks dan batas output](https://platform.claude.com/docs/id/models/sonnet-5-6/overview) lebih besar. Thinking dari giliran sebelumnya [tetap berada dalam konteks](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/context-and-caching#blocks-kept-by-model) dan ditagih sebagai input, sehingga percakapan panjang dapat lebih mahal.

</Where>

<Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* **Caching prompt:** [Prompt minimum yang dapat di-cache](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#cache-limitations) turun dari <Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4">1.024</Where> <Where from-model="haiku-4-5" label="Claude Haiku 4.5">4.096</Where> menjadi 512 token, sehingga Anda dapat melakukan cache pada prompt yang lebih pendek.
* **Perubahan di tengah percakapan:** Di tengah percakapan, Anda dapat [menambahkan pesan sistem](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages) dan, dalam beta, [mengubah alat](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#mid-conversation-tool-changes).

</Where>

### Penolakan dan fallback

Pengklasifikasi keamanan Claude Sonnet 5.6 dapat menolak permintaan yang dijawab oleh model Anda saat ini. Periksa `stop_reason: "refusal"` sebelum Anda membaca konten. `stop_details` (java, php: `stopDetails`; csharp, go: `StopDetails`) pada respons dapat menyebutkan salah satu [kategori penolakan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories) berikut. Jika Anda memilih fallback default, kategori menentukan model mana yang mencoba ulang permintaan:

| Kategori | Arti | Fallback default |
| ----- | ----- | ----- |
| `"cyber"` | Permintaan dapat memungkinkan bahaya siber, seperti pengembangan malware atau exploit. | Claude Sonnet 5 |
| `"cryptanalysis"` | Permintaan dapat membantu riset yang bertujuan membobol kriptografi yang banyak digunakan. [Riset yang tidak berbahaya dalam matematika dan bidang terkait](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#math-research-refusals) juga dapat memicu kategori ini. | Claude Sonnet 5.5 |
| `"bio"` | Permintaan dapat memungkinkan bahaya biologis, seperti metode laboratorium yang berbahaya. | Claude Sonnet 5.5 |
| `"frontier_llm"` | Permintaan mungkin melibatkan pekerjaan yang dapat mempercepat pengembangan AI frontier. | Claude Sonnet 5 |
| `"reasoning_extraction"` | Permintaan meminta model untuk mereproduksi penalaran internalnya dalam teks respons. | Tidak ada |
| `"general_harms"` | Permintaan termasuk dalam area kebijakan penggunaan lainnya. Pekerjaan yang tidak berbahaya juga dapat memicu kategori ini. | Tidak ada |

Untuk latar belakang tentang penolakan `"frontier_llm"`, lihat [postingan Anthropic tentang perlindungan riset AI](https://www.anthropic.com/news/expanding-safeguards-ai-research).

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

Model Anda saat ini tidak memiliki kategori `"cryptanalysis"` dan tidak memiliki fallback default untuk `"bio"`. Jika kode Anda bercabang berdasarkan kategori, tambahkan `"cryptanalysis"`.

</Where>

Anda dapat mencoba ulang permintaan yang ditolak pada model lain dengan dua cara:

* **Di server:** Untuk menggunakan fallback default, kirim `fallbacks: "default"` dan header beta `server-side-fallback-2026-07-01`. [Fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback) masih dalam beta di [platform yang mendukungnya](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback#feature-availability). Model fallback juga harus menerima permintaan tersebut. Misalnya, Claude Sonnet 5 tidak menerima perubahan alat di tengah percakapan.
* **Di klien Anda:** Gunakan [middleware SDK](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback) atau [percobaan ulang Anda sendiri](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model).

Jika Anda menyebutkan model fallback Anda sendiri atau menukarkan [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) pada percobaan ulang Anda sendiri, model yang diizinkan adalah `claude-sonnet-5-5` dan `claude-sonnet-5`. Penolakan `general_harms` atau `reasoning_extraction` tetap berlaku meskipun Anda menyebutkan model fallback. Untuk `reasoning_extraction`, [ubah prompt](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction) sebagai gantinya. Untuk biaya, lihat [Harga penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/pricing).

Beberapa jenis pekerjaan memerlukan perhatian ekstra:

* **Ilmu hayati:** Model ini memiliki [perlindungan biologi yang lebih luas](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#biology-safeguards) dibandingkan Claude Sonnet 5.5. Jika pekerjaan organisasi Anda mendapatkan penolakan `"bio"` di Claude API, ajukan permohonan ke [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program).
* **Keamanan:** Jika pekerjaan keamanan yang sah mendapatkan penolakan `"cyber"`, ajukan permohonan ke [Cyber Verification Program](https://support.claude.com/en/articles/14604842-real-time-cyber-safeguards-on-claude-opus-and-sonnet). Program ini tidak mencabut penolakan kriptografi.
* **Riset kriptografi dan matematika:** Claude Sonnet 5.6 dapat menolak [riset dalam kriptografi, matematika, dan ilmu komputer teoretis](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#math-research-refusals) yang mungkin secara tidak langsung membantu membobol kriptografi yang diterapkan. Ini mencakup sebagian riset yang tidak berbahaya yang tampaknya tidak berkaitan dengan kriptografi. Penolakan ini memiliki kategori `"cryptanalysis"`, sehingga fallback default mencobanya ulang pada Claude Sonnet 5.5.

## Perubahan yang direkomendasikan

Perubahan ini membantu Anda mendapatkan hasil terbaik sesuai biaya Anda:

* **Uji beberapa tingkat effort:** Bandingkan kualitas dan biaya pada tugas Anda sendiri, karena suatu tingkat mungkin tidak menghasilkan jumlah thinking yang sama seperti pada model lain.

  * Mulailah dengan `output_config.effort` (java, php: `outputConfig.effort`; csharp, go: `OutputConfig.Effort`) pada `medium` (default), atau pada `low` jika kode Anda sebelumnya berjalan tanpa thinking.
  * Dari [lima tingkat effort](https://platform.claude.com/docs/id/build-with-claude/effort#recommended-effort-levels), coba `max` terakhir. Tingkat ini dapat menggunakan jauh lebih banyak token tanpa hasil yang lebih baik, atau mencapai `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) dan tidak mengembalikan teks.
  * Untuk mengubah tingkat di tengah percakapan, gunakan effort per pesan, yang masih dalam beta di [platform yang didukung](https://platform.claude.com/docs/id/build-with-claude/effort-per-message#feature-availability).

* **Tinjau prompt Anda:** Instruksi yang Anda tulis untuk model lain dapat bekerja secara berbeda pada model ini.

  * Periksa instruksi tersebut terhadap [Menulis prompt untuk Claude Sonnet 5.6](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6). <Where from-model="sonnet-4" label="Claude Sonnet 4">Terapkan juga [Praktik terbaik prompting](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices).</Where>
  * Hapus [instruksi untuk menuliskan penalaran](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction), seperti dalam tag `<thinking>`. Instruksi tersebut dapat menyebabkan penolakan `"reasoning_extraction"`.
  * Minta linimasa jika Anda membutuhkannya, dan sebutkan siapa yang akan melakukan pekerjaan. Saat Anda memberikan tugas kepada model, [estimasi waktunya](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#time-estimates) biasanya mengasumsikan bahwa model itu sendiri yang melakukan pekerjaan.

<Where from-model="sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* **Hapus header beta:** Claude Sonnet 5.6 tidak memerlukan beberapa header yang mungkin dikirim oleh kode Anda.

  * Hapus `context-1m-2025-08-07`. <Where from-model="sonnet-4" label="Claude Sonnet 4">Hapus juga `output-128k-2025-02-19` dan `token-efficient-tools-2025-02-19`.</Where>
  * Hapus `interleaved-thinking-2025-05-14`. Pemikiran adaptif berjalan di antara pemanggilan alat secara otomatis.
  * Ganti `fine-grained-tool-streaming-2025-05-14` dengan [`eager_input_streaming: true`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/fine-grained-tool-streaming) pada setiap alat yang ditentukan pengguna yang membutuhkannya. Dengan toolset penggunaan komputer atau penggunaan browser, header tersebut mengembalikan error 400.

</Where>

## Daftar periksa migrasi

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

Model awal lainnya memerlukan lebih banyak langkah daripada Claude Sonnet 5.5, jadi pilih model Anda di bawah **Migrasi dari**.

</Where>

<Where from-model="sonnet-5-5 haiku-5-5" label="Claude Sonnet 5.5 or Claude Haiku 5.5">

Jika suatu langkah mengubah prompt sistem atau alat Anda, terapkan langkah tersebut [dalam percakapan baru](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#keep-earlier-turns-unchanged).

</Where>

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

Untuk bermigrasi ke Claude Sonnet 5.6, lakukan perubahan berikut:

</Where>

<Where from-model="sonnet-5" label="Claude Sonnet 5">

Untuk bermigrasi ke Claude Sonnet 5.6, lakukan perubahan berikut:

</Where>

<Where from-model="sonnet-4-6" label="Claude Sonnet 4.6">

Untuk bermigrasi ke Claude Sonnet 5.6, lakukan perubahan berikut:

</Where>

<Where from-model="sonnet-4-5" label="Claude Sonnet 4.5">

Untuk bermigrasi ke Claude Sonnet 5.6, lakukan perubahan berikut:

</Where>

<Where from-model="sonnet-4" label="Claude Sonnet 4">

Untuk bermigrasi ke Claude Sonnet 5.6, lakukan perubahan berikut:

</Where>

<Where from-model="haiku-5-5" label="Claude Haiku 5.5">

Untuk bermigrasi ke Claude Sonnet 5.6, lakukan perubahan berikut:

</Where>

<Where from-model="haiku-4-5" label="Claude Haiku 4.5">

Untuk bermigrasi ke Claude Sonnet 5.6, lakukan perubahan berikut:

</Where>

* [Perbarui ID model](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#use-the-claude-sonnet-5-6-model-id), dan periksa apakah platform, deployment, region, SDK, dan gateway apa pun yang Anda gunakan mendukungnya.
* [Pindahkan kode yang berjalan tanpa thinking](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking) ke pemikiran adaptif dengan effort `low`, dan [naikkan batas output-nya](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#thinking-off-use-cases).

<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* [Ganti anggaran thinking](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#sonnet-46-breaking-changes) dengan tingkat effort.

</Where>

* [Tangani blok thinking](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#thinking-in-responses) dalam respons.
* [Atur tampilan thinking](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#show-thinking-text) jika Anda menampilkan teks thinking atau teks di antara pemanggilan alat.
* [Biarkan giliran sebelumnya, prompt sistem, dan alat tidak berubah](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#keep-earlier-turns-unchanged) jika Anda mengirim kembali blok thinking.

<Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-5-5 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 5.5 or Claude Haiku 4.5">

* [Ganti penggunaan alat paksa](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#forced-tool-use) dengan `auto` dan alat strict.

</Where>

<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* [Hapus parameter sampling](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#sampling-parameters), seperti `temperature`.

</Where>

<Where from-model="sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* [Ganti prefill asisten](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#assistant-prefill).

</Where>

* [Tangani output yang tidak sesuai skema Anda](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#schema-checks) jika Anda menggunakan output terstruktur atau alat strict.
* [Hapus kata kunci nonstandar](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#schema-keywords) dari skema tersebut.

<Where from-model="sonnet-4-5 haiku-4-5" label="Claude Sonnet 4.5 or Claude Haiku 4.5">

* [Ganti parameter `output_format`](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#output-format).

</Where>

* [Beralih ke toolset penggunaan komputer](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#computer-use-toolset) jika Anda menggunakan versi alat sebelumnya.

<Where from-model="sonnet-4" label="Claude Sonnet 4">

* [Perbarui alat editor teks dan eksekusi kode](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#tool-versions).

</Where>

<Where from-model="sonnet-5-5 sonnet-5 sonnet-4-6 haiku-5-5 haiku-4-5" label="Claude Sonnet 5.5 or Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Haiku 5.5 or Claude Haiku 4.5">

* [Ganti advisor apa pun](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#advisor-tool) yang ditolak model, dan antisipasi saran yang terenkripsi.

</Where>

* [Ganti nama server MCP apa pun](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#mcp-server-names) yang ditolak API.

<Where from-model="sonnet-5-5 sonnet-5 sonnet-4-6 haiku-5-5" label="Claude Sonnet 5.5 or Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Haiku 5.5">

* [Batasi permintaan batch](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#extended-batch-output) hingga 128.000 token output.

</Where>

<Where from-model="sonnet-4" label="Claude Sonnet 4">

* [Tangani alasan berhenti jendela konteks](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#stop-reasons).

</Where>

<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* [Ganti endpoint regional](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#regional-endpoints) jika Anda memanggil model melalui Claude Models on Google Cloud (Google managed).

</Where>

* [Tampilkan progres dan hindari timeout](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#thinking-summaries) jika Anda melakukan streaming ringkasan thinking, menggunakan LiteLLM, atau memiliki klien yang menunggu teks.
* [Kirim riwayat lengkap](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#switching-models) saat percakapan berganti model.

<Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* [Putar ulang percakapan tersimpan](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#replay-thinking-blocks-through-the-producing-account) melalui akun yang menghasilkannya.

</Where>

* [Uji agen yang menghapus hasil alat](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#context-editing-warning).
* [Gunakan blok `tool_removal`](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#other-changes) jika Anda menghapus alat di tengah percakapan.
* [Bandingkan penggunaan token](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#other-changes) pada beberapa permintaan utuh.

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

* [Pindahkan traffic besar secara bertahap](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#other-changes) di Claude API.

</Where>

<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* [Anggarkan lebih banyak token teks dan gambar](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#other-differences), dan perbarui kode apa pun yang menskalakan ulang koordinat gambar.
* [Rencanakan kapasitas tanpa Priority Tier](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#other-differences) jika Anda memiliki komitmen.

</Where>

<Where from-model="sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* [Periksa cara Anda mem-parsing input alat](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#tool-input-escaping).

</Where>

* [Tangani penolakan](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#safety-classifiers-and-fallback) di setiap kategori, dan konfigurasikan fallback.
* [Uji beberapa tingkat effort](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#recommended-changes), tetapkan satu, dan ukur biaya Anda.
* [Tinjau prompt Anda](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#recommended-changes).

<Where from-model="sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* [Hapus header beta](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#remove-beta-headers) yang tidak diperlukan model.

</Where>

* Uji di lingkungan pengembangan sebelum Anda mengalihkan traffic produksi.

## Selengkapnya tentang Claude Sonnet 5.6

<CardGroup cols={3}>
  <Card title="Claude Sonnet 5.6" icon="book" href="https://platform.claude.com/docs/id/models/sonnet-5-6/overview">
    ID model, batas, dan harga.
  </Card>

  <Card title="Yang baru di Claude Sonnet 5.6" icon="sparkle" href="https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6">
    Perubahan dari Claude Sonnet 5.5.
  </Card>

  <Card title="Menulis prompt untuk Claude Sonnet 5.6" icon="lightbulb" href="https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6">
    Apa yang perlu diubah dalam prompt Anda.
  </Card>
</CardGroup>
