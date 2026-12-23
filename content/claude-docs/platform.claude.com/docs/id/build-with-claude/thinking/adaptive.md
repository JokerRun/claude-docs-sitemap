---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 8ed787b7d612ed1acc42d1798e6ddb209bd7c8863ad0cde01eb46a36a26cd98f
---

---
title: Pemikiran adaptif
url: https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive
description: Claude menentukan untuk setiap permintaan apakah perlu berpikir dan seberapa banyak. Arahkan dengan effort dan dengan prompt Anda.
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
  supportedPlatforms:
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

Biarkan Claude membantu Anda dengan halaman ini

Tambahkan ke proyek saya:

```text
/claude-api gunakan pemikiran adaptif di proyek ini, seperti yang dijelaskan https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive
```

Explain it:

```text
Baca https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive dan jelaskan cara mengarahkan pemikiran adaptif untuk aplikasi saya
```

“Adaptive thinking” (pemikiran adaptif) adalah cara Claude berpikir: untuk setiap permintaan, Claude menentukan apakah perlu berpikir dan berapa lama. Anda tidak menetapkan anggaran token, sehingga permintaan yang sulit mendapatkan penalaran yang dibutuhkan dan permintaan rutin tetap cepat. Ini cocok untuk lalu lintas yang mencampur keduanya, serta pekerjaan agen di mana kebutuhannya berubah dari satu langkah ke langkah lainnya.

## Kapan menyesuaikan pemikiran adaptif

Sesuaikan pemikiran adaptif ketika Anda:

* Melihat penalaran panjang pada permintaan yang tidak membutuhkannya
* Mendapatkan jawaban cepat dan dangkal untuk permintaan yang membutuhkan kecermatan
* Memiliki percakapan di mana hanya sebagian giliran yang sulit
* Memanggil model yang menjawab tanpa berpikir kecuali Anda memintanya

Secara default, Claude berpikir sebanyak yang dibutuhkan oleh permintaan dan effort default model. Pertahankan itu sampai pengujian Anda sendiri menunjukkan pemikiran yang terlalu banyak atau terlalu sedikit. Gunakan [effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message) ketika kedalaman yang tepat berubah di tengah percakapan yang di-cache.

## Apa yang dilakukan pemikiran adaptif

Dengan pemikiran adaptif, Claude menimbang seberapa kompleks input dan apakah penalaran akan memperbaiki jawaban. Pertanyaan faktual bisa tidak mendapatkan blok pemikiran sama sekali, sedangkan masalah multilangkah mendapatkan blok yang panjang. Dalam satu pengujian pada effort default, pertanyaan tentang ibu kota sebuah negara memakan 0–6 token pemikiran. Masalah penetapan harga dengan dua opsi memakan 90–163.

Pemikiran adaptif dimulai ulang untuk setiap permintaan. Dalam loop alat, Claude dapat berpikir sebelum panggilan pertama, setelah hasil apa pun, atau tidak sama sekali. Kode Anda harus menangani respons dengan dan tanpa blok pemikiran.

## Gunakan pemikiran adaptif

Atur `thinking` ke `{"type": "adaptive"}`. Permintaan yang sama kemudian berfungsi pada model yang berpikir secara default maupun pada model yang hanya berpikir ketika diminta.

<CodeGroup>
  ```bash cURL wrap
  # Token berasal dari ant auth login. Workload atau pemegang kunci mengirimkan kredensialnya sendiri.
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "thinking": {"type": "adaptive"},
      "messages": [{
        "role": "user",
        "content": "Our nightly job fails on the last day of some months, but not all. It adds one month to the current date. What is the likely bug?"
      }]
    }'
  ```

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 16000
  thinking:
    type: adaptive
  messages:
    - role: user
      content: >-
        Our nightly job fails on the last day of some months, but
        not all. It adds one month to the current date. What is the
        likely bug?
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  prompt = (
      "Our nightly job fails on the last day of some months, but "
      "not all. It adds one month to the current date. What is the "
      "likely bug?"
  )

  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive"},
      messages=[{"role": "user", "content": prompt}],
  )

  for block in response.content:
      if block.type == "text":
          print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const prompt =
    "Our nightly job fails on the last day of some months, but " +
    "not all. It adds one month to the current date. What is the " +
    "likely bug?";

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive" },
    messages: [{ role: "user", content: prompt }]
  });

  for (const block of response.content) {
    if (block.type === "text") {
      console.log(block.text);
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var prompt =
      "Our nightly job fails on the last day of some months, but "
      + "not all. It adds one month to the current date. What is the "
      + "likely bug?";

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive(),
      Messages = [new UserMessageParam { Content = prompt }],
  });

  foreach (var block in response.Content)
  {
      if (block.TryPickText(out var text))
      {
          Console.WriteLine(text.Text);
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  prompt := "Our nightly job fails on the last day of some months, but " +
  	"not all. It adds one month to the current date. What is the " +
  	"likely bug?"

  ctx := context.Background()
  response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }

  for _, block := range response.Content {
  	if text, ok := block.AsAny().(anthropic.TextBlock); ok {
  		fmt.Println(text.Text)
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  String prompt = "Our nightly job fails on the last day of some months, "
      + "but not all. It adds one month to the current date. What is the "
      + "likely bug?";

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder().build())
      .addUserMessage(prompt)
      .build();

  Message response = client.messages().create(params);

  for (var block : response.content()) {
      block.text().ifPresent(text -> IO.println(text.text()));
  }
  ```

  ```php PHP
  $client = new Client();

  $prompt = 'Our nightly job fails on the last day of some months, but '
      . 'not all. It adds one month to the current date. What is the '
      . 'likely bug?';

  $response = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive'],
      messages: [['role' => 'user', 'content' => $prompt]],
  );

  foreach ($response->content as $block) {
      if ($block instanceof \Anthropic\Messages\TextBlock) {
          echo $block->text, PHP_EOL;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  prompt = "Our nightly job fails on the last day of some months, but " \
    "not all. It adds one month to the current date. What is the " \
    "likely bug?"

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16_000,
    thinking: {type: :adaptive},
    messages: [{role: "user", content: prompt}]
  )

  response.content.each do |block|
    puts block.text if block.is_a?(Anthropic::Models::TextBlock)
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let prompt = "Our nightly job fails on the last day of some months, but \
      not all. It adds one month to the current date. What is the \
      likely bug?";

  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(16_000)
      .messages([MessageParam::user(prompt)])
      .thinking(ThinkingConfigAdaptive::new())
      .build();
  let response = client.messages().create(params).await?;

  // text() menggabungkan blok teks dan melewati jenis blok lainnya
  println!("{}", response.text());
  ```
</CodeGroup>

## Atur seberapa mudah Claude berpikir

Atur [effort](https://platform.claude.com/docs/id/build-with-claude/effort) terlebih dahulu, karena itulah kontrol utamanya. Setiap level mengubah seberapa sering Claude berpikir dan seberapa dalam. Tidak ada level yang menjamin adanya blok pemikiran.

| Effort | Cara Claude berpikir |
| ----- | ----- |
| `low` | Sesedikit mungkin. Claude melewatkan pemikiran di mana kecepatan paling penting. |
| `medium` | Dalam jumlah sedang. Claude dapat melewatkan pemikiran pada pertanyaan rutin. |
| `high` | Pada sebagian besar permintaan yang mendapat manfaat darinya, dan secara mendalam pada permintaan yang kompleks. |
| `xhigh` | Lebih mudah dan lebih dalam daripada pada `high`, untuk eksplorasi panjang. |
| `max` | Paling mudah dan paling dalam, tanpa batas panjang selain `max_tokens`. |

## Arahkan pemikiran dari prompt

Tambahkan panduan ketika Claude masih berpikir terlalu sedikit atau terlalu banyak pada level yang Anda pilih. Satu baris dalam “system prompt” (prompt sistem) berlaku untuk setiap giliran. Baris ini meminta lebih banyak pemikiran.

```text System wrap
This task involves multistep reasoning. Think carefully before responding.
```

Baris ini meminta lebih sedikit.<sup>[1](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive#user-content-fn-less)</sup>

```text System wrap
Thinking adds latency and should only be used when it will meaningfully improve answer quality, typically for problems that require multistep reasoning. When in doubt, respond directly.
```

Untuk mengarahkan satu giliran, akhiri pesan pengguna dengan `Please think hard before responding.` atau `Answer directly without deliberating.` Prompt yang di-cache tetap seperti semula.

Ketika Anda hanya meminta angka pada effort `low` atau `medium`, Claude Opus 5.6 sesekali melewatkan langkah dan salah menghitung. Untuk mencegahnya, [minta model untuk menguraikan perhitungan](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#quick-calculations).

Pada Claude Sonnet 5.6, meminta jawaban langsung dapat menyebabkan kesalahan dalam perhitungan multilangkah. Untuk mengurangi pemikiran model tersebut, mulailah percakapan dengan [teks prompt sistem dari panduan prompting-nya](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6#migrate-from-thinking-off).

## Periksa seberapa banyak Claude berpikir

Baca `thinking_tokens` dalam usage respons. Lacak nilai ini di seluruh sampel lalu lintas nyata untuk melihat dampak suatu perubahan.

```json Response
{
  "usage": {
    "output_tokens": 505,
    "output_tokens_details": {
      "thinking_tokens": 163
    }
  }
}
```

## Praktik terbaik

* **Ukur sebelum merilis:** Jalankan permintaan yang sama dengan dan tanpa perubahan. Bandingkan seberapa sering Claude berpikir, token output, latensi, dan kualitas jawaban.
* **Utamakan effort daripada kata-kata:** Level effort sudah dikalibrasi, sedangkan prompt sensitif terhadap kata-kata yang tepat. Jika satu formulasi tidak berpengaruh, gunakan yang lebih langsung. Meminta lebih sedikit pemikiran dapat menurunkan kualitas pada tugas yang membutuhkannya.
* **Sisakan ruang dalam batas output:** Pada effort `high` dan lebih tinggi, Claude lebih mungkin menggunakan seluruh `max_tokens`.
* **Perkirakan pemikiran yang lebih sedikit dalam percakapan panjang:** Pemikiran untuk setiap permintaan cenderung menurun seiring bertambah panjangnya percakapan, jadi arahkan giliran sulit di akhir percakapan dari prompt.

## Pertimbangan

* **Anggaran tetap:** Pemikiran adaptif tidak menerima `budget_tokens`. Untuk memindahkan kode yang menetapkannya, ikuti [Migrasi pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/migration).
* **Panggilan alat yang dipaksakan:** Ketika `tool_choice` memaksakan panggilan, respons dimulai dengan panggilan tersebut dan tidak memiliki pemikiran. Beberapa model menolak [penggunaan alat yang dipaksakan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools#forcing-tool-use).

## Pelajari lebih lanjut

<CardGroup cols={2}>
  <Card title="Bekerja dengan blok pemikiran" icon="book" href="https://platform.claude.com/cookbook/extended-thinking-extended-thinking">
    Gunakan pemikiran adaptif, baca dan streaming penalaran Claude, serta hitung token yang digunakannya.
  </Card>

  <Card title="Gunakan pemikiran dengan alat" icon="book" href="https://platform.claude.com/cookbook/extended-thinking-extended-thinking-with-tool-use">
    Gabungkan pemikiran adaptif dengan satu atau beberapa panggilan alat, dan kembalikan blok pemikiran dengan benar.
  </Card>
</CardGroup>

## Ketersediaan

Pemikiran adaptif tersedia di model tertentu dan layak untuk retensi data nol dan kesiapan HIPAA.

### Dukungan API

* **[Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages)**: Aktif secara default. `thinking: {"type": "disabled"}` menonaktifkannya pada model yang menerima nilai tersebut. Jika nonaktif secara default, atur `thinking` ke `adaptive`.
* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Selalu aktif.

#### Claude API

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/id/models/mythos-5/overview), Claude Mythos Preview, [Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview), [Claude Opus 4.7](https://platform.claude.com/docs/id/models/opus-4-7/overview), [Claude Opus 4.6](https://platform.claude.com/docs/id/models/opus-4-6/overview), [Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/sonnet-4-6/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview) |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Mythos Preview, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

#### [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

#### [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Tersedia | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

#### [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

#### [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

#### [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |

### Penanganan data

[Ikhtisar penanganan data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility)

| Item | Retensi data nol | HIPAA |
| ----- | ----- | ----- |
| Status | Layak (pembatasan berlaku untuk [Model yang dicakup](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)) | Layak |

Endpoint yang berlaku:

* `/v1/messages`

Untuk default setiap model, lihat [Konfigurasi pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration).

## Footnotes

1. Pada Claude Fable 5.2, Claude Sonnet 5.5, dan Claude Haiku 5.5, prompt tidak secara andal mengurangi pemikiran. Turunkan [effort](https://platform.claude.com/docs/id/build-with-claude/effort) sebagai gantinya. [↩](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive#user-content-fnref-less)
