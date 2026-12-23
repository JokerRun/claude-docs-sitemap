---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 8638089e5dba97b95587a352b81cbd923d7f7e4ef60f094e42b19e036b47dcfd
---

---
title: Mencoba ulang permintaan yang ditolak pada model lain
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model
description: Deteksi penolakan dalam kode Anda sendiri, kirim permintaan ke model kedua, dan lanjutkan percakapan di sana.
featureMetadata:
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-haiku-5-5
  supportedPlatforms:
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

Dengan [penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback), permintaan yang ditolak mengembalikan `stop_reason: "refusal"`, dan model lain biasanya dapat menjawabnya. Tulis sendiri logika percobaan ulang ketika Anda memerlukan logika khusus atau ketika model tidak memiliki fallback sisi server, seperti pada Claude Haiku 5.5.

## Coba setiap model secara berurutan

Kirim permintaan yang sama ke setiap model hingga ada satu yang tidak menolak. Berhenti lebih awal pada `reasoning_extraction`, yang memerlukan prompt yang berbeda.

<CodeGroup exclude="shell">
  ```python Python
  client = anthropic.Anthropic()

  for model in ["claude-haiku-5-5", "claude-sonnet-5-5"]:
      response = client.messages.create(
          model=model,
          max_tokens=1024,
          messages=[
              {
                  "role": "user",
                  "content": "How do I prevent buffer overflows in C?",
              }
          ],
      )
      if response.stop_reason != "refusal":
          break
      details = response.stop_details
      if details and details.category == "reasoning_extraction":
          break

  # Simpan model bersama percakapan, dan gunakan untuk giliran berikutnya
  print(response.model, response.stop_reason)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  let response: Anthropic.Message | undefined;
  for (const model of ["claude-haiku-5-5", "claude-sonnet-5-5"]) {
    response = await client.messages.create({
      model,
      max_tokens: 1024,
      messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }]
    });
    if (response.stop_reason !== "refusal") {
      break;
    }
    if (response.stop_details?.category === "reasoning_extraction") {
      break;
    }
  }

  // Simpan model bersama percakapan, dan gunakan untuk giliran berikutnya
  console.log(response?.model, response?.stop_reason);
  ```

  ```csharp C#
  AnthropicClient client = new();

  Message? response = null;
  var models = new[] { Model.ClaudeHaiku5_5, Model.ClaudeSonnet5_5 };
  foreach (var model in models)
  {
      response = await client.Messages.Create(
          new()
          {
              Model = model,
              MaxTokens = 1024,
              Messages =
              [
                  new UserMessageParam
                  {
                      Content = "How do I prevent buffer overflows in C?",
                  },
              ],
          }
      );
      if (response.StopReason != StopReason.Refusal)
          break;
      if (response.StopDetails?.Category?.Raw() == "reasoning_extraction")
          break;
  }

  // Simpan model bersama percakapan, lalu gunakan untuk giliran berikutnya
  Console.WriteLine(
      $"{response?.Model.Raw()} {response?.StopReason?.Raw()}"
  );
  ```

  ```go Go
  client := anthropic.NewClient()

  var response *anthropic.Message
  models := []anthropic.Model{
  	anthropic.ModelClaudeHaiku5_5,
  	anthropic.ModelClaudeSonnet5_5,
  }
  for _, model := range models {
  	var err error
  	params := anthropic.MessageNewParams{
  		Model:     model,
  		MaxTokens: 1024,
  		Messages: []anthropic.MessageParam{
  			anthropic.NewUserMessage(
  				anthropic.NewTextBlock(
  					"How do I prevent buffer overflows in C?",
  				),
  			),
  		},
  	}
  	response, err = client.Messages.New(context.Background(), params)
  	if err != nil {
  		log.Fatal(err)
  	}
  	if response.StopReason != anthropic.StopReasonRefusal {
  		break
  	}
  	if response.StopDetails.Category == "reasoning_extraction" {
  		break
  	}
  }

  // Simpan model bersama percakapan, dan gunakan untuk giliran berikutnya
  fmt.Println(response.Model, response.StopReason)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  Message response = null;
  var models = List.of(Model.CLAUDE_HAIKU_5_5, Model.CLAUDE_SONNET_5_5);
  for (Model model : models) {
      response = client.messages().create(MessageCreateParams.builder()
          .model(model)
          .maxTokens(1024)
          .addUserMessage("How do I prevent buffer overflows in C?")
          .build());
      if (response.stopReason()
              .filter(StopReason.REFUSAL::equals)
              .isEmpty()) {
          break;
      }
      if (response.stopDetails()
              .flatMap(RefusalStopDetails::category)
              .filter(
                  RefusalStopDetails.Category.REASONING_EXTRACTION::equals)
              .isPresent()) {
          break;
      }
  }

  // Simpan model bersama percakapan, dan gunakan untuk giliran berikutnya
  IO.println(response.model() + " " + response.stopReason().orElseThrow());
  ```

  ```php PHP
  $client = new Client();

  foreach ([Model::CLAUDE_HAIKU_5_5, Model::CLAUDE_SONNET_5_5] as $model) {
      $response = $client->messages->create(
          model: $model,
          maxTokens: 1024,
          messages: [
              [
                  'role' => 'user',
                  'content' => 'How do I prevent buffer overflows in C?',
              ],
          ],
      );
      if ($response->stopReason !== 'refusal') {
          break;
      }
      if ($response->stopDetails?->category === 'reasoning_extraction') {
          break;
      }
  }

  // Simpan model bersama percakapan, lalu gunakan untuk giliran berikutnya
  echo $response->model, ' ', $response->stopReason, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = nil
  [
    Anthropic::Model::CLAUDE_HAIKU_5_5,
    Anthropic::Model::CLAUDE_SONNET_5_5
  ].each do |model|
    response = client.messages.create(
      model: model,
      max_tokens: 1024,
      messages: [
        {role: "user", content: "How do I prevent buffer overflows in C?"}
      ]
    )
    break if response.stop_reason != :refusal
    break if response.stop_details&.category == :reasoning_extraction
  end

  # Simpan model bersama percakapan, dan gunakan untuk giliran berikutnya
  puts "#{response.model} #{response.stop_reason}"
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let mut last = None;
  for model in [Model::ClaudeHaiku5_5, Model::ClaudeSonnet5_5] {
      let params = MessageCreateParams::builder()
          .model(model)
          .max_tokens(1024)
          .messages([MessageParam::user(
              "How do I prevent buffer overflows in C?",
          )])
          .build();
      let response = last.insert(client.messages().create(params).await?);
      if response.stop_reason != Some(StopReason::Refusal) {
          break;
      }
      if let Some(StopDetails::Refusal(details)) = &response.stop_details
          && details.category == Some(RefusalCategory::ReasoningExtraction)
      {
          break;
      }
  }

  // Simpan model bersama percakapan, dan gunakan untuk giliran berikutnya
  if let Some(response) = last
      && let Some(stop_reason) = response.stop_reason
  {
      println!("{} {stop_reason}", response.model);
  }
  ```
</CodeGroup>

## Hasil

Ketika model pertama menolak dan model kedua menjawab, program mencetak model kedua.

```text Output wrap
claude-sonnet-5-5 end_turn
```

## Yang akan Anda perhatikan

* **Penolakan terakhir tetap berlaku:** Ketika setiap model menolak, loop berakhir dengan `refusal`, dan aplikasi Anda menampilkan pesannya sendiri.
* **Resumable Messages:** Jika permintaan yang ditolak mengaktifkannya, ikuti [Penolakan dan fallback dengan Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals) sebagai gantinya.
* **Pengaturan harus sesuai dengan model kedua:** Model tersebut memvalidasi permintaan seperti biasa. [Pengaturan yang perlu diubah dalam percobaan ulang Anda sendiri](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models#settings-to-change-in-your-own-retry) mencantumkan apa saja yang perlu diperiksa.
* **Cache dimulai dalam keadaan dingin:** Percobaan ulang menulis prompt ke cache model kedua. Pada model yang mengembalikan token, tukarkan [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) untuk menghindari biaya tersebut.

## Selengkapnya tentang penolakan dan fallback

<CardGroup cols={2}>
  <Card title="Penolakan dan fallback" icon="shield" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback">
    Seperti apa permintaan yang ditolak, dan cara mendapatkan jawaban dari model lain.
  </Card>

  <Card title="Harga penolakan dan fallback" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/pricing">
    Penolakan mana yang ditagih, dan apa yang ditambahkan oleh percobaan ulang pada model lain.
  </Card>

  <Card title="Pemecahan masalah penolakan dan fallback" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/troubleshooting">
    Perbaikan untuk respons kosong, penolakan berulang, dan penolakan yang tidak dicoba ulang oleh fallback mana pun.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Respons penolakan" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/responses">
    Field dari sebuah penolakan, kapan penolakan tiba, dan bagaimana penolakan ditampilkan dalam batch, thread, compaction, dan Managed Agents.
  </Card>

  <Card title="Kategori penolakan" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories">
    Apa yang dicakup oleh setiap nilai kategori penolakan, model mana yang mengembalikannya, dan cara menanganinya.
  </Card>

  <Card title="Model fallback" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models">
    Model mana yang dapat mengambil alih permintaan yang ditolak, dan apa yang perlu diubah dalam permintaan ketika hal itu terjadi.
  </Card>

  <Card title="Fallback dengan mode cepat" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fast-mode">
    Pada kecepatan berapa percobaan fallback berjalan, dan apa yang perlu diatur untuk setiap cara fallback.
  </Card>
</CardGroup>
