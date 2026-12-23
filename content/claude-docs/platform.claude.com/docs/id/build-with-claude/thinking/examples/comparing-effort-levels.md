---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking/examples/comparing-effort-levels
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 756a38f3bb3e7b184ba9ff8051e7df407564f1b7f17b83e0a784d914eceabee6
---

---
title: Membandingkan tingkat effort
url: https://platform.claude.com/docs/id/build-with-claude/thinking/examples/comparing-effort-levels
description: Kirim satu prompt di setiap tingkat effort dan bandingkan token serta waktu.
featureMetadata:
  status: stable
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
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

[Effort](https://platform.claude.com/docs/id/build-with-claude/effort) menentukan berapa banyak token yang digunakan Claude untuk sebuah respons, dan setiap model dikalibrasi secara berbeda. Jalankan “sweep” (penyapuan) saat Anda mengadopsi sebuah model atau menyetel sebuah rute. Ganti prompt dengan permintaan nyata dari aplikasi Anda dan baca juga jawabannya.

## Lakukan loop pada setiap tingkat

Program ini hanya mengubah `effort` dan mencetak token output, token pemikiran, dan waktu untuk setiap tingkat.

<CodeGroup exclude="shell">
  ```python Python
  client = anthropic.Anthropic()

  prompt = (
      "A team of 6 engineers runs a monolith with 40 deploys a "
      "week. Should they split it into microservices? Give a "
      "recommendation in under 200 words."
  )

  for effort in ("low", "medium", "high", "xhigh", "max"):
      started = time.monotonic()
      response = client.messages.create(
          model="claude-opus-5-6",
          max_tokens=16000,
          output_config={"effort": effort},
          messages=[{"role": "user", "content": prompt}],
      )
      seconds = time.monotonic() - started
      details = response.usage.output_tokens_details
      thinking = details.thinking_tokens if details else 0
      output = response.usage.output_tokens
      print(f"{effort}: {output} output, {thinking} thinking, {seconds:.1f}s")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const prompt =
    "A team of 6 engineers runs a monolith with 40 deploys a " +
    "week. Should they split it into microservices? Give a " +
    "recommendation in under 200 words.";

  for (const effort of ["low", "medium", "high", "xhigh", "max"] as const) {
    const started = Date.now();
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 16000,
      output_config: { effort },
      messages: [{ role: "user", content: prompt }]
    });
    const seconds = ((Date.now() - started) / 1000).toFixed(1);
    const details = response.usage.output_tokens_details;
    const thinking = details?.thinking_tokens ?? 0;
    const output = response.usage.output_tokens;
    console.log(`${effort}: ${output} output, ${thinking} thinking, ${seconds}s`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var prompt =
      "A team of 6 engineers runs a monolith with 40 deploys a "
      + "week. Should they split it into microservices? Give a "
      + "recommendation in under 200 words.";

  Effort[] levels =
      [Effort.Low, Effort.Medium, Effort.High, Effort.Xhigh, Effort.Max];

  foreach (var effort in levels)
  {
      var timer = Stopwatch.StartNew();
      var response = await client.Messages.Create(new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 16000,
          OutputConfig = new OutputConfig { Effort = effort },
          Messages = [new UserMessageParam { Content = prompt }],
      });
      var seconds = timer.Elapsed.TotalSeconds;
      var details = response.Usage.OutputTokensDetails;
      var thinking = details?.ThinkingTokens ?? 0;
      var output = response.Usage.OutputTokens;
      var name = effort.ToString().ToLower();
      Console.WriteLine(
          $"{name}: {output} output, {thinking} thinking, {seconds:F1}s");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  prompt := "A team of 6 engineers runs a monolith with 40 deploys a " +
  	"week. Should they split it into microservices? Give a " +
  	"recommendation in under 200 words."

  levels := []anthropic.OutputConfigEffort{
  	"low", "medium", "high", "xhigh", "max",
  }

  for _, effort := range levels {
  	started := time.Now()
  	params := anthropic.MessageNewParams{
  		Model:        anthropic.ModelClaudeOpus5_6,
  		MaxTokens:    16000,
  		OutputConfig: anthropic.OutputConfigParam{Effort: effort},
  		Messages: []anthropic.MessageParam{
  			anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
  		},
  	}
  	response, err := client.Messages.New(context.Background(), params)
  	if err != nil {
  		log.Fatal(err)
  	}
  	fmt.Printf("%s: %d output, %d thinking, %.1fs\n",
  		effort,
  		response.Usage.OutputTokens,
  		response.Usage.OutputTokensDetails.ThinkingTokens,
  		time.Since(started).Seconds(),
  	)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  String prompt = "A team of 6 engineers runs a monolith with 40 "
      + "deploys a week. Should they split it into microservices? "
      + "Give a recommendation in under 200 words.";

  var levels = List.of("low", "medium", "high", "xhigh", "max");
  for (String effort : levels) {
      long started = System.nanoTime();
      var params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(16000L)
          .outputConfig(OutputConfig.builder()
              .effort(OutputConfig.Effort.of(effort))
              .build())
          .addUserMessage(prompt)
          .build();
      Message response = client.messages().create(params);
      double seconds = (System.nanoTime() - started) / 1e9;
      long thinking = response.usage().outputTokensDetails()
          .map(details -> details.thinkingTokens())
          .orElse(0L);
      long output = response.usage().outputTokens();
      IO.println("%s: %d output, %d thinking, %.1fs"
          .formatted(effort, output, thinking, seconds));
  }
  ```

  ```php PHP
  $client = new Client();

  $prompt = 'A team of 6 engineers runs a monolith with 40 deploys a '
      . 'week. Should they split it into microservices? Give a '
      . 'recommendation in under 200 words.';

  foreach (['low', 'medium', 'high', 'xhigh', 'max'] as $effort) {
      $started = microtime(true);
      $response = $client->messages->create(
          model: Model::CLAUDE_OPUS_5_6,
          maxTokens: 16000,
          outputConfig: ['effort' => $effort],
          messages: [['role' => 'user', 'content' => $prompt]],
      );
      $seconds = microtime(true) - $started;
      $details = $response->usage->outputTokensDetails;
      $thinking = $details === null ? 0 : $details->thinkingTokens;
      $output = $response->usage->outputTokens;
      printf(
          "%s: %d output, %d thinking, %.1fs\n",
          $effort,
          $output,
          $thinking,
          $seconds,
      );
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  prompt = "A team of 6 engineers runs a monolith with 40 deploys a " \
    "week. Should they split it into microservices? Give a " \
    "recommendation in under 200 words."

  %i[low medium high xhigh max].each do |effort|
    started = Process.clock_gettime(Process::CLOCK_MONOTONIC)
    response = client.messages.create(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 16_000,
      output_config: {effort: effort},
      messages: [{role: "user", content: prompt}]
    )
    seconds = Process.clock_gettime(Process::CLOCK_MONOTONIC) - started
    thinking = response.usage.output_tokens_details&.thinking_tokens || 0
    output = response.usage.output_tokens
    puts "#{effort}: #{output} output, " \
      "#{thinking} thinking, #{seconds.round(1)}s"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let prompt = "A team of 6 engineers runs a monolith with 40 \
      deploys a week. Should they split it into microservices? \
      Give a recommendation in under 200 words.";

  use EffortLevel::{High, Low, Max, Medium, XHigh};
  for effort in [Low, Medium, High, XHigh, Max] {
      let started = Instant::now();
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(16_000)
          .output_config(OutputConfig::new().effort(effort.clone()))
          .messages([MessageParam::user(prompt)])
          .build();
      let response = client.messages().create(params).await?;
      let seconds = started.elapsed().as_secs_f64();
      let details = response.usage.output_tokens_details;
      let thinking = details.map_or(0, |details| details.thinking_tokens);
      let output = response.usage.output_tokens;
      println!(
          "{effort}: {output} output, \
           {thinking} thinking, {seconds:.1}s"
      );
  }
  ```
</CodeGroup>

## Hasil

Jumlah ini adalah rentang dari tiga kali eksekusi pada Claude Opus 5.5. Hasil Anda bergantung pada prompt dan model.

| Tingkat | Token output | Token pemikiran |
| ----- | ----- | ----- |
| `low` | 468–495 | 14–16 |
| `medium` | 540–569 | 77–97 |
| `high` | 450–578 | 19–116 |
| `xhigh` | 655–722 | 234–275 |
| `max` | 3.352–6.835 | 2.958–6.427 |

## Yang akan Anda perhatikan

* **Pemikiran membawa perbedaannya:** Balasan yang terlihat tetap sekitar 400–480 token di setiap tingkat, karena prompt menentukan panjangnya.
* **Hasil eksekusi bervariasi:** Satu eksekusi pada `high` menggunakan pemikiran lebih sedikit daripada eksekusi mana pun pada `medium`. Gunakan banyak prompt dan bandingkan rata-ratanya.
* **Tingkat teratas jauh lebih mahal:** `max` menggunakan sekitar 5–10 kali token output dari `xhigh` di sini. Gunakan hanya jika Anda mengukur adanya peningkatan.
* **Tingkat berbeda menurut model:** Hapus tingkat apa pun yang tidak dimiliki model Anda. [Model yang mendukung `max` dan `xhigh`](https://platform.claude.com/docs/id/build-with-claude/effort#models-that-support-max-and-xhigh), di halaman Effort, mencantumkannya.
