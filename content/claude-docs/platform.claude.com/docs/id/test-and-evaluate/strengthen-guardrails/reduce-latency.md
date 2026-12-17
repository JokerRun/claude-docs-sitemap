---
source: platform
url: https://platform.claude.com/docs/id/test-and-evaluate/strengthen-guardrails/reduce-latency
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: d1a76fd097cfc449ab3149777d76e94e50e205d90320f497ae83d87738887c7a
---

---
title: Mengurangi latensi
url: https://platform.claude.com/docs/id/test-and-evaluate/strengthen-guardrails/reduce-latency
description: Kurangi latensi respons Claude dengan memilih model yang lebih cepat seperti Claude Haiku 5.5, memangkas token prompt dan output, serta melakukan streaming respons.
---

“Latency” (latensi) mengacu pada waktu yang diperlukan model untuk memproses prompt dan menghasilkan output. Latensi dapat dipengaruhi oleh berbagai faktor, seperti ukuran model, kompleksitas prompt, serta infrastruktur dasar yang mendukung model dan titik interaksi.

<Note>
  Selalu lebih baik untuk terlebih dahulu merancang prompt yang berfungsi dengan baik tanpa batasan model atau prompt, lalu mencoba strategi pengurangan latensi setelahnya. Mencoba mengurangi latensi terlalu dini dapat menghalangi Anda menemukan seperti apa kinerja terbaik itu.
</Note>

***

## Cara mengukur latensi

Saat membahas latensi, Anda mungkin menemukan beberapa istilah dan ukuran:

* **Latensi dasar (baseline latency):** Ini adalah waktu yang dibutuhkan model untuk memproses prompt dan menghasilkan respons, tanpa mempertimbangkan token input dan output per detik. Ini memberikan gambaran umum tentang kecepatan model.
* **“Time to first token” (waktu hingga token pertama), atau TTFT:** Metrik ini mengukur waktu yang diperlukan model untuk menghasilkan token pertama dari respons, sejak prompt dikirim. Ini sangat relevan ketika Anda menggunakan streaming (lebih lanjut tentang itu nanti) dan ingin memberikan pengalaman yang responsif kepada pengguna Anda.

Untuk pemahaman yang lebih mendalam tentang istilah-istilah ini, lihat [glosarium](https://platform.claude.com/docs/id/about-claude/glossary).

***

## Cara mengurangi latensi

### 1. Pilih model yang tepat

Salah satu cara paling langsung untuk mengurangi latensi adalah memilih model yang sesuai untuk kasus penggunaan Anda. Anthropic menawarkan [berbagai model](https://platform.claude.com/docs/id/models/overview) dengan kemampuan dan karakteristik performa yang berbeda. Pertimbangkan kebutuhan spesifik Anda dan pilih model yang paling sesuai dengan kebutuhan Anda dalam hal kecepatan dan kualitas output.

Untuk aplikasi yang mengutamakan kecepatan, **Claude Haiku 5.5** menawarkan waktu respons tercepat sambil tetap mempertahankan kecerdasan yang tinggi. [Effort](https://platform.claude.com/docs/id/build-with-claude/effort) adalah kontrol utamanya untuk kecepatan dan biaya. Lihat [Gunakan effort untuk mengontrol thinking](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5#use-effort-to-control-thinking). Contoh berikut menjalankannya pada `low`, tingkat termurah dan tercepat, serta menyisakan ruang di `max_tokens` untuk pemikiran:

<CodeGroup>
  ```bash cURL
  # Untuk aplikasi yang sensitif terhadap waktu, gunakan Claude Haiku 5.5 dengan effort rendah
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-haiku-5-5",
      "max_tokens": 1024,
      "output_config": {"effort": "low"},
      "messages": [{"role": "user", "content": "Summarize this customer feedback in 2 sentences: [feedback text]"}]
    }'
  ```

  ```bash CLI
  # Untuk aplikasi yang sensitif terhadap waktu, gunakan Claude Haiku 5.5 dengan effort rendah
  ant messages create \
    --model claude-haiku-5-5 \
    --max-tokens 1024 \
    --output-config '{effort: low}' \
    --message '{"role": "user", "content": "Summarize this customer feedback in 2 sentences: [feedback text]"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  # Untuk aplikasi yang sensitif terhadap waktu, gunakan Claude Haiku 5.5 dengan effort rendah
  message = client.messages.create(
      model="claude-haiku-5-5",
      max_tokens=1024,
      output_config={"effort": "low"},
      messages=[
          {
              "role": "user",
              "content": "Summarize this customer feedback in 2 sentences: [feedback text]",
          }
      ],
  )
  print(next(block.text for block in message.content if block.type == "text"))
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  // Untuk aplikasi yang sensitif terhadap waktu, gunakan Claude Haiku 5.5 dengan effort rendah
  const message = await client.messages.create({
    model: "claude-haiku-5-5",
    max_tokens: 1024,
    output_config: { effort: "low" },
    messages: [
      {
        role: "user",
        content: "Summarize this customer feedback in 2 sentences: [feedback text]"
      }
    ]
  });
  const textBlock = message.content.find((block) => block.type === "text");
  console.log(textBlock?.text);
  ```

  ```csharp C#
  AnthropicClient client = new();

  // Untuk aplikasi yang sensitif terhadap waktu, gunakan Claude Haiku 5.5 dengan effort rendah
  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeHaiku5_5,
      MaxTokens = 1024,
      OutputConfig = new() { Effort = Effort.Low },
      Messages = [
          new UserMessageParam
          {
              Content = "Summarize this customer feedback in 2 sentences: [feedback text]"
          }
      ]
  };
  var message = await client.Messages.Create(parameters);
  foreach (var block in message.Content)
  {
      if (block.TryPickText(out var textBlock))
      {
          Console.WriteLine(textBlock.Text);
          break;
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  // Untuk aplikasi yang sensitif terhadap waktu, gunakan Claude Haiku 5.5 dengan effort rendah
  message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeHaiku5_5,
  	MaxTokens: 1024,
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortLow,
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Summarize this customer feedback in 2 sentences: [feedback text]")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  for _, block := range message.Content {
  	if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
  		fmt.Println(textBlock.Text)
  		break
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  // Untuk aplikasi yang sensitif terhadap waktu, gunakan Claude Haiku 5.5 dengan effort rendah
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_HAIKU_5_5)
      .maxTokens(1024L)
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.LOW)
          .build())
      .addUserMessage("Summarize this customer feedback in 2 sentences: [feedback text]")
      .build();
  Message message = client.messages().create(params);
  IO.println(message.content().stream()
      .flatMap(block -> block.text().stream())
      .map(TextBlock::text)
      .findFirst()
      .orElse(""));
  ```

  ```php PHP
  $client = new Client();

  // Untuk aplikasi yang sensitif terhadap waktu, gunakan Claude Haiku 5.5 dengan effort rendah
  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Summarize this customer feedback in 2 sentences: [feedback text]']],
      model: 'claude-haiku-5-5',
      outputConfig: ['effort' => 'low'],
  );
  foreach ($message->content as $block) {
      if ($block->type === 'text') {
          echo $block->text;
          break;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  # Untuk aplikasi yang sensitif terhadap waktu, gunakan Claude Haiku 5.5 dengan effort rendah
  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_HAIKU_5_5,
    max_tokens: 1024,
    output_config: { effort: :low },
    messages: [{ role: "user", content: "Summarize this customer feedback in 2 sentences: [feedback text]" }]
  )
  puts message.content.find { |block| block.type == :text }&.text
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  // Untuk aplikasi yang sensitif terhadap waktu, gunakan Claude Haiku 5.5 dengan effort rendah
  let prompt = "Summarize this customer feedback in 2 sentences: [feedback text]";
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeHaiku5_5)
      .max_tokens(1024)
      .output_config(OutputConfig::new().effort(EffortLevel::Low))
      .messages([MessageParam::user(prompt)])
      .build();
  let message = client.messages().create(params).await?;
  println!("{}", message.text());
  ```
</CodeGroup>

Untuk detail lebih lanjut tentang metrik model, lihat [Ikhtisar model](https://platform.claude.com/docs/id/models/overview).

### 2. Optimalkan panjang prompt dan output

Minimalkan jumlah token baik dalam prompt input Anda maupun output yang diharapkan, sambil tetap mempertahankan kinerja yang tinggi. Semakin sedikit token yang harus diproses dan dihasilkan model, semakin cepat responsnya.

Berikut beberapa tips untuk membantu Anda mengoptimalkan prompt dan output Anda:

* **Jelas tetapi ringkas:** Usahakan untuk menyampaikan maksud Anda dengan jelas dan ringkas dalam prompt. Hindari detail yang tidak perlu atau informasi yang berulang, sambil tetap mengingat bahwa [Claude tidak memiliki konteks](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices#be-clear-and-direct) tentang kasus penggunaan Anda dan mungkin tidak membuat kesimpulan yang dimaksud jika instruksinya tidak jelas.
* **Minta respons yang lebih pendek:** Minta Claude secara langsung untuk bersikap ringkas. Jika Claude menghasilkan output dengan panjang yang tidak diinginkan, minta Claude untuk [mengurangi verbositasnya](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices#communication-style-and-verbosity).
  <Tip>
    Karena cara LLM menghitung [token](https://platform.claude.com/docs/id/about-claude/glossary#tokens) alih-alih kata, meminta jumlah kata yang tepat atau batas jumlah kata bukanlah strategi yang seefektif meminta batas jumlah paragraf atau kalimat.
  </Tip>
* **Tetapkan batas output yang sesuai:** Gunakan parameter `max_tokens` untuk menetapkan batas keras pada panjang maksimum respons yang dihasilkan. Ini mencegah Claude menghasilkan output yang terlalu panjang.
  <Note>
    Ketika respons mencapai `max_tokens` token, API akan memotongnya, mungkin di tengah kalimat atau di tengah kata. Ini adalah teknik kasar yang mungkin memerlukan pasca-pemrosesan. Teknik ini biasanya paling sesuai untuk respons pilihan ganda atau jawaban singkat di mana jawabannya muncul tepat di awal.
  </Note>

Menemukan keseimbangan yang tepat antara kejelasan prompt, kualitas output, dan jumlah token mungkin memerlukan beberapa eksperimen.

### 3. Lakukan streaming respons

Streaming adalah fitur yang memungkinkan model mulai mengirimkan responsnya sebelum output lengkap selesai. Ini dapat secara signifikan meningkatkan responsivitas yang dirasakan dari aplikasi Anda, karena pengguna dapat melihat output model secara real time.

Dengan streaming diaktifkan, Anda dapat memproses output model saat output tersebut tiba, memperbarui antarmuka pengguna Anda atau melakukan tugas lain secara paralel.

Kunjungi [Streaming pesan](https://platform.claude.com/docs/id/build-with-claude/streaming) untuk mempelajari cara mengimplementasikan streaming untuk kasus penggunaan Anda.

***

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Claude Cookbook: optimasi latensi pada Claude API" icon="book" href="https://platform.claude.com/cookbook/latency-optimization-latency-optimization">
    Ikuti notebook yang dapat dijalankan yang membangun eval latensi untuk agen contoh, menerapkan satu teknik dalam satu waktu, dan memeriksa bahwa kualitas output tetap berada di atas ambang batas.
  </Card>

  <Card title="Mengurangi halusinasi" icon="shield" href="https://platform.claude.com/docs/id/test-and-evaluate/strengthen-guardrails/reduce-hallucinations">
    Minimalkan halusinasi dalam output Claude dengan mengizinkan ketidakpastian, mendasarkan respons pada kutipan langsung, dan memverifikasi klaim dengan sitasi.
  </Card>

  <Card title="Streaming pesan" icon="bolt" href="https://platform.claude.com/docs/id/build-with-claude/streaming">
    Lakukan streaming respons Messages API secara bertahap dengan server-sent events, termasuk delta teks, penggunaan alat, dan pemikiran diperpanjang.
  </Card>

  <Card title="Skill Claude API" icon="terminal" href="https://platform.claude.com/docs/id/agents-and-tools/agent-skills/claude-api-skill">
    Jalankan `/claude-api latency-optimize` di Claude Code untuk mengukur di mana aplikasi Anda menunggu Claude API, dan untuk menguji perubahan yang mempersingkat waktu tunggu tanpa menurunkan kualitas output.
  </Card>
</CardGroup>
