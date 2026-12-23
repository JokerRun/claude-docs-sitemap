---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/effort
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: a3fe4681301766595e25868e203d47b4991ba538e756ce4f418b22f70c65e6c4
---

---
title: Effort
url: https://platform.claude.com/docs/id/build-with-claude/effort
description: Kendalikan berapa banyak token yang digunakan Claude saat merespons dengan parameter effort, menyeimbangkan antara ketelitian respons dan efisiensi token.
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

**Dukungan API**: Penggunaan berbeda menurut produk.

* **Messages API**: Atur `output_config.effort` pada permintaan. Tanpa nilai, level default model yang berlaku.
* **Managed Agents**: Atur `effort` pada objek model agen, atau dalam override model sesi. Tanpa nilai, level default yang berlaku, yang untuk beberapa model berbeda dari default Messages API.

Parameter effort memungkinkan Anda mengendalikan berapa banyak token yang dihabiskan Claude saat merespons permintaan. Anda dapat menyeimbangkan antara ketelitian respons dan efisiensi token dengan satu model.

<Tip>
  Untuk mempelajari bagaimana effort berinteraksi dengan pemikiran dan kontrol mana yang sebaiknya digunakan, lihat [Thinking dan effort](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#thinking-and-effort). Jika pemikiran adaptif tersedia, effort adalah cara yang direkomendasikan untuk mengendalikan kedalaman pemikiran.
</Tip>

## Mengatur tingkat effort

Atur `output_config.effort` pada permintaan. Contoh berikut menjalankan satu permintaan dengan effort `medium`.

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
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

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 4096 \
    --output-config '{effort: medium}' \
    --message '{role: user, content: "Analyze the trade-offs between microservices and monolithic architectures"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=4096,
      messages=[
          {
              "role": "user",
              "content": "Analyze the trade-offs between microservices and monolithic architectures",
          }
      ],
      output_config={"effort": "medium"},
  )

  for block in response.content:
      if block.type == "text":
          print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.messages.create({
    model: "claude-opus-5-6",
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

  const textBlock = response.content.find((block) => block.type === "text");
  console.log(textBlock?.text);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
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
  	Model:     anthropic.ModelClaudeOpus5_6,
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
  for _, block := range response.Content {
  	if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
  		fmt.Println(textBlock.Text)
  	}
  }
  ```

  ```java Java
  import com.anthropic.models.messages.OutputConfig;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(4096L)
          .addUserMessage("Analyze the trade-offs between microservices and monolithic architectures")
          .outputConfig(OutputConfig.builder()
              .effort(OutputConfig.Effort.MEDIUM)
              .build())
          .build();

      Message response = client.messages().create(params);
      response.content().stream()
          .flatMap(block -> block.text().stream())
          .forEach(textBlock -> IO.println(textBlock.text()));
  }
  ```

  ```php PHP
  use Anthropic\Client;
  use Anthropic\Messages\Model;
  use Anthropic\Messages\TextBlock;

  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 4096,
      messages: [
          ['role' => 'user', 'content' => 'Analyze the trade-offs between microservices and monolithic architectures']
      ],
      model: Model::CLAUDE_OPUS_5_6,
      outputConfig: ['effort' => 'medium'],
  );

  foreach ($message->content as $block) {
      if ($block instanceof TextBlock) {
          echo $block->text, PHP_EOL;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 4096,
    messages: [
      { role: "user", content: "Analyze the trade-offs between microservices and monolithic architectures" }
    ],
    output_config: {
      effort: "medium"
    }
  )

  message.content.each do |block|
    case block
    when Anthropic::Models::TextBlock
      puts block.text
    end
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = MessageParam::user(
      "Analyze the trade-offs between microservices and monolithic architectures",
  );
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(4096)
      .messages([question])
      .output_config(OutputConfig::new().effort(EffortLevel::Medium))
      .build();
  let response = client.messages().create(params).await?;
  println!("{}", response.text());
  ```
</CodeGroup>

## Cara kerja effort

Tingkat effort yang lebih tinggi menghabiskan lebih banyak token untuk kemampuan yang lebih besar. Tingkat yang lebih rendah mengorbankan sebagian kemampuan demi respons yang lebih cepat dan lebih murah.

Parameter effort memengaruhi **semua token** dalam respons, termasuk:

* Respons teks dan penjelasan
* Pemanggilan alat dan argumen fungsi
* Pemikiran (saat aktif)

Karena effort berlaku untuk setiap token output, effort berfungsi dengan atau tanpa pemikiran. Effort yang lebih rendah juga berarti pemanggilan alat yang lebih sedikit dan lebih ringkas.

### Tingkat effort

Gunakan tabel berikut sebagai panduan umum. Jika [tingkat effort yang direkomendasikan](https://platform.claude.com/docs/id/build-with-claude/effort#recommended-effort-levels) untuk model Anda berbeda, ikuti rekomendasi tersebut.

| Tingkat | Deskripsi | Kasus penggunaan umum |
| ----- | ----- | ----- |
| `max` | Kemampuan maksimum mutlak tanpa batasan pada pengeluaran token selain batas token output. Tersedia di [sebagian besar model](https://platform.claude.com/docs/id/build-with-claude/effort#models-that-support-max-and-xhigh). | Tugas yang memerlukan penalaran sedalam mungkin dan analisis paling menyeluruh |
| `xhigh` | Kemampuan yang diperluas untuk pekerjaan jangka panjang. Tersedia di [sebagian besar model](https://platform.claude.com/docs/id/build-with-claude/effort#models-that-support-max-and-xhigh). | Tugas agentik dan coding yang berjalan lama (lebih dari 30 menit) dengan anggaran token dalam jutaan |
| `high` | Menghabiskan token sebanyak yang dibutuhkan tugas untuk hasil yang sangat baik. | Penalaran kompleks, masalah coding yang sulit, tugas agentik |
| `medium` | Pendekatan seimbang dengan penghematan token moderat. | Tugas agentik yang memerlukan keseimbangan kecepatan, biaya, dan performa |
| `low` | Paling efisien. Penghematan token signifikan dengan sedikit penurunan kemampuan. | Tugas yang lebih sederhana yang membutuhkan kecepatan terbaik dan biaya terendah, seperti subagen |

Effort adalah sinyal perilaku, bukan anggaran token yang ketat. Pada tingkat yang lebih rendah, Claude tetap berpikir pada masalah yang cukup sulit, tetapi lebih sedikit dibandingkan pada tingkat yang lebih tinggi.

#### Tingkat effort default

Model-model berikut secara default menggunakan `medium`:

* Claude Opus 5.6
* Claude Opus 5.5
* Claude Sonnet 5.6
* Claude Haiku 5.5

Setiap [model lain yang mendukung effort](https://platform.claude.com/docs/id/build-with-claude/effort#feature-availability) secara default menggunakan `high`. Mengatur parameter effort ke nilai default model menghasilkan perilaku yang persis sama dengan menghilangkannya.

#### Model yang mendukung `max` dan `xhigh`

Model Claude 4.7 dan yang lebih baru mendukung kedua tingkat tersebut. Model lain yang mendukung `max` hanyalah Claude Mythos Preview, Claude Opus 4.6, dan Claude Sonnet 4.6. Model-model tersebut tidak mendukung `xhigh`.

## Tingkat effort yang direkomendasikan

**[Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview) & [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview)** — *For demanding reasoning and long-horizon agentic work*

Claude Fable 5.2 mendukung kelima tingkat effort. Default API adalah `high`. Pemikiran adaptif selalu aktif, sehingga effort adalah kontrol utama Anda untuk kedalaman pemikiran, latensi, dan biaya.

Mulailah dengan `high`. Sebagian besar peningkatan kapabilitas sudah ada pada `high`, dan di atasnya, peningkatannya tidak merata dan bergantung pada tugas. Naikkan ke `xhigh` untuk pekerjaan coding dan agentik berjalan lama yang paling sulit, di mana Anda telah mengukur adanya peningkatan. Turunkan ke `medium` atau `low` jika eval Anda menunjukkan bahwa kualitas tetap terjaga. Khususkan `max` untuk mengukur batas atas model dan untuk tugas langka di mana waktu dan token tidak menjadi masalah. Pada `max`, model mengoptimalkan kapabilitas tanpa memperhatikan biaya token. Model berjalan lebih lambat dan lebih mahal dibandingkan pada `xhigh`, sering kali hanya untuk peningkatan kecil.

Jalankan sweep effort pada eval Anda sendiri alih-alih membawa pengaturan dari Claude Fable 5.1. Pada `high` ke atas, atur `max_tokens` yang besar. Ini adalah batas keras pada total output (pemikiran ditambah teks respons). Effort hampir tidak mengubah panjang balasan model, jadi gunakan prompt Anda untuk mengubah panjang dan nada balasan.

Rekomendasi yang sama berlaku untuk Claude Mythos 5.2.

Pada [platform yang didukung](https://platform.claude.com/docs/id/build-with-claude/effort-per-message#feature-availability), Claude Fable 5.2 dan Claude Mythos 5.2 juga mendukung [mengubah effort di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message) dengan `output_config` per pesan, yang mempertahankan cache prompt.

See also: [Menulis prompt untuk Claude Fable 5.2](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5-2#calibrate-effort)

**[Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview)** — *For long-running agentic coding and knowledge work*

Claude Opus 5.6 mendukung kelima tingkat effort. **Mulailah dengan `medium`, yang merupakan default.** Atur secara eksplisit, lalu uji tingkat lain pada tugas Anda sendiri. Gunakan `low` jika kualitas tetap terjaga. Gunakan tingkat yang lebih tinggi jika peningkatan kualitas sepadan dengan biayanya.

[Pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking) selalu aktif, sehingga effort adalah kontrol utama Anda untuk seberapa banyak model berpikir dan berapa biaya suatu permintaan. Untuk mengubah tingkat di tengah percakapan dan mempertahankan cache prompt, gunakan [effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message) pada [platform yang didukung](https://platform.claude.com/docs/id/build-with-claude/effort-per-message#feature-availability).

Thinking dihitung terhadap `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) bahkan ketika kontennya tidak dikembalikan, jadi sisakan ruang untuknya. Untuk coding agentik, atur batasnya ke 128.000 token, yaitu maksimum model. Untuk pekerjaan lain pada effort `xhigh` atau `max`, mulailah dari 64.000. Dengan batas sebesar ini, [lakukan streaming pada respons](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#long-requests).

Jika Anda beralih dari model sebelumnya, periksa pengaturan berikut:

* **Uji ulang tingkat effort Anda.** Suatu tingkat tidak menghasilkan jumlah thinking yang sama seperti pada Claude Opus 5.5. Default-nya juga satu tingkat lebih rendah dibandingkan pada Claude Opus 5 dan model Opus sebelumnya.
* **Jika Anda menjalankan dengan thinking nonaktif, hilangkan field `thinking` (csharp, go: `Thinking`).** Mengirim `thinking: {"type": "disabled"}` [mengembalikan error 400](https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off/troubleshooting#model-always-thinks) di setiap tingkat effort.

See also: [Menulis prompt untuk Claude Opus 5.6](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#calibrate-effort)

**[Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/overview)** — *The best combination of speed and intelligence*

Claude Sonnet 5.6 mendukung kelima tingkat effort. **Mulailah dengan `medium`, yang merupakan default.** Atur secara eksplisit, lalu uji tingkat lain pada tugas Anda sendiri. Pada `low`, model menggunakan lebih sedikit token tetapi lebih jarang memeriksa pekerjaannya. Jika `medium` tidak cukup, coba `high` dan `xhigh` sebelum `max`, yang dapat menggunakan jauh lebih banyak token tanpa peningkatan.

[Pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking) selalu aktif, sehingga effort adalah kontrol utama Anda untuk seberapa banyak model berpikir dan berapa biaya suatu permintaan. Untuk mengubah tingkat di tengah percakapan dan mempertahankan cache prompt, gunakan [effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message) pada [platform yang didukung](https://platform.claude.com/docs/id/build-with-claude/effort-per-message#feature-availability).

Thinking dihitung terhadap `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`), jadi sisakan ruang untuknya. Model dapat [mencapai batas tersebut sebelum menjawab](https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting#stopped-at-max-tokens), terutama pada effort `max`. Jika itu terjadi, turunkan tingkat effort atau naikkan batasnya, hingga 128.000 token. Dengan batas yang besar, [lakukan streaming pada respons](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#long-requests).

Jika Anda beralih dari model sebelumnya, periksa pengaturan berikut:

* **Uji ulang tingkat effort Anda.** Kalibrasi tingkat-tingkatnya berbeda dari Claude Sonnet 5.5. Default-nya juga satu tingkat lebih rendah dibandingkan pada model Sonnet sebelumnya yang mendukung effort.
* **Jika Anda menjalankan dengan thinking nonaktif, hilangkan field `thinking` (csharp, go: `Thinking`) dan mulailah dengan effort `low`.** Tipe thinking `"disabled"` atau `"between_tools"` mengembalikan error 400 di setiap tingkat effort. Untuk langkah lengkapnya, lihat [panduan migrasi Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking).

See also: [Menulis prompt untuk Claude Sonnet 5.6](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6#calibrate-effort)

**[Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview)** — *For high-volume, latency-sensitive tasks such as classification, extraction, and routing*

Claude Haiku 5.5 mendukung kelima tingkat effort, dan `medium` adalah default-nya. Effort adalah kontrol utama untuk seberapa banyak model berpikir, dan bersamaan dengan itu kualitas, latensi, dan biaya. **Mulailah dengan `medium`** untuk sebagian besar pekerjaan, termasuk coding agentik. Untuk pekerjaan lain:

* Gunakan `low`, tingkat termurah dan tercepat, untuk chat, tugas alat singkat, dan permintaan sederhana bervolume tinggi. Dalam prompt agen yang panjang, model lebih cenderung melewatkan pencarian, berhenti lebih awal, atau melewatkan pemeriksaan pada `low`.
* Gunakan `high` untuk pekerjaan berbasis pengetahuan, tugas agen yang lebih panjang, dan kepatuhan instruksi yang ketat.
* Gunakan `xhigh` atau `max` hanya jika eval Anda menunjukkan peningkatan kualitas. Pada tingkat tersebut, bandingkan juga kinerja, biaya, dan kecepatan dengan Claude Sonnet 5.6.

Thinking aktif secara default dan dihitung terhadap `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`), jadi sisakan ruang untuknya. Untuk mendapatkan lebih sedikit thinking, turunkan tingkat effort. Anda juga dapat mengirim `thinking: {"type": "disabled"}` pada effort `high` atau di bawahnya. Pada `xhigh` atau `max`, ini mengembalikan error 400, jadi gunakan pemikiran adaptif di sana: hilangkan field `thinking` (csharp, go: `Thinking`) atau kirim `thinking: {"type": "adaptive"}`.

Pada [platform yang didukung](https://platform.claude.com/docs/id/build-with-claude/effort-per-message#feature-availability), Claude Haiku 5.5 juga memungkinkan Anda [mengubah effort di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message) dengan `output_config` per pesan, yang mempertahankan cache prompt. Dengan `thinking: {"type": "disabled"}`, effort tidak dapat diubah di tengah percakapan: `output_config.effort` per pesan pada tingkat yang berbeda mengembalikan error 400. Untuk memvariasikan effort di setiap giliran, gunakan pemikiran adaptif.

See also: [Menulis prompt untuk Claude Haiku 5.5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5#use-effort-to-control-thinking)

**[Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview) & [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview)**

Claude Fable 5.1 mendukung kelima tingkat effort. **Mulailah dengan `high`, yang merupakan default.** Naikkan ke `xhigh` atau `max` untuk pekerjaan agentik dan coding yang paling sensitif terhadap kapabilitas, dan turunkan ke `medium` atau `low` untuk pekerjaan rutin atau yang sensitif terhadap latensi setelah eval Anda menunjukkan bahwa kualitas tetap terjaga. Pada `high` ke atas, atur `max_tokens` yang besar. Ini adalah batas keras pada total output (pemikiran ditambah teks respons).

Claude Fable 5.1 juga mendukung [mengubah effort di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message) dengan `output_config` per pesan, yang mempertahankan cache prompt.

See also: [Menulis prompt untuk Claude Fable 5.1](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5-1#consider-all-effort-levels)

**[Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview) & [Claude Mythos 5](https://platform.claude.com/docs/id/models/mythos-5/overview)**

Effort adalah kontrol utama untuk menyeimbangkan kecerdasan, latensi, dan biaya pada Claude Fable 5. **Mulailah dengan `high`, yang merupakan default, untuk sebagian besar tugas**, gunakan `xhigh` untuk beban kerja yang paling sensitif terhadap kapabilitas, dan turunkan ke `medium` atau `low` untuk pekerjaan rutin. Pengaturan effort yang lebih rendah pada Claude Fable 5 tetap berkinerja baik dan sering kali melampaui kinerja `xhigh` pada model sebelumnya. Pada `high` dan `xhigh`, atur `max_tokens` yang besar. Ini adalah batas keras pada total output (pemikiran ditambah teks respons). Lihat [Mengendalikan pengeluaran](https://platform.claude.com/docs/id/build-with-claude/thinking/pricing#controlling-spend).

Kurangi effort jika suatu tugas selesai tetapi memakan waktu lebih lama dari yang diperlukan, atau jika Anda menginginkan gaya kerja yang lebih cepat dan lebih interaktif.

See also: [Menulis prompt untuk Claude Fable 5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5)

**[Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview)**

Claude Opus 5.5 mendukung kelima tingkat effort. **Mulailah dengan `medium`, yang merupakan default.** Uji beberapa tingkat pada tugas Anda sendiri alih-alih membawa pengaturan dari model sebelumnya. Claude Opus 5 dan model Opus sebelumnya menggunakan default `high`, sehingga permintaan yang tidak menyertakan `effort` (csharp, go: `Effort`) berjalan satu tingkat lebih rendah pada Claude Opus 5.5.

Pemikiran adaptif selalu aktif dan tidak dapat dimatikan, sehingga effort adalah kontrol utama untuk seberapa banyak model bernalar dan berapa biaya suatu permintaan. Permintaan yang mengatur `thinking: {"type": "disabled"}` mengembalikan error 400 di setiap tingkat effort.

Pada `xhigh` atau `max`, atur `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) yang besar. Ini adalah batas keras pada total output (pemikiran ditambah teks respons).

Claude Opus 5.5 juga mendukung [mengubah effort di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message) dengan `output_config` per pesan, yang mempertahankan cache prompt.

See also: [Menulis prompt untuk Claude Opus 5.5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)

**[Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview)**

Claude Opus 5 mendukung kelima tingkat effort. **Mulailah dengan `high`, yang merupakan default**, dan sesuaikan berdasarkan eval Anda: naikkan ke `xhigh` untuk pekerjaan coding dan agentik yang menuntut, atau ke `max` ketika suatu tugas membenarkan pengeluaran token tanpa batas. Gunakan `low` dan `medium` secara leluasa sebagai kontrol utama Anda untuk biaya token dan waktu respons di mana pun eval Anda menunjukkan bahwa kualitas tetap terjaga. Jika Anda membawa pengaturan effort dari model sebelumnya, jalankan sweep effort baru pada eval Anda alih-alih menggunakannya kembali.

Effort mengontrol volume thinking, bukan panjang respons yang terlihat: pada Claude Opus 5, mengubah effort tidak secara andal memperpendek respons, jadi sebagai gantinya [gunakan prompt untuk mengatur panjang](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5#response-length-and-verbosity).

Saat menjalankan Claude Opus 5 pada effort `xhigh` atau `max`, atur `max_tokens` yang besar agar model memiliki ruang untuk berpikir dan bertindak di seluruh subagen dan pemanggilan alat. Memulai dari 64k token dan menyesuaikan dari sana adalah default yang wajar.

Pada [platform yang didukung](https://platform.claude.com/docs/id/build-with-claude/effort-per-message#feature-availability), Claude Opus 5 juga mendukung [mengubah effort di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message) dengan `output_config` per pesan, yang mempertahankan cache prompt.

Pada Claude Opus 5, `thinking: {"type": "disabled"}` mengembalikan error 400 pada effort `xhigh` atau `max`, atau dengan perubahan effort per pesan. Untuk menghindari error tersebut, hilangkan field `thinking` (csharp, go: `Thinking`) atau kirim `thinking: {"type": "adaptive"}`.

See also: [Menulis prompt untuk Claude Opus 5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5)

**[Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview)**

Panduan untuk Claude Opus 4.7 juga berlaku untuk Claude Opus 4.8. **Mulailah dengan `xhigh` untuk kasus penggunaan coding dan agentik**, gunakan `high` untuk sebagian besar beban kerja lain yang sensitif terhadap kecerdasan, dan turunkan ke `medium` atau `low` hanya ketika Anda telah mengukur bahwa tingkat yang lebih rendah mempertahankan kualitas pada eval Anda.

Default API adalah `high`. Atur `effort` secara eksplisit untuk menggunakan tingkat yang berbeda. Nilai yang Anda berikan akan menggantikan default.

Saat menjalankan Claude Opus 4.8 pada effort `xhigh` atau `max`, atur `max_tokens` yang besar agar model memiliki ruang untuk berpikir dan bertindak di seluruh subagen dan pemanggilan alat. Memulai dari 64k token dan menyesuaikan dari sana adalah default yang wajar.

See also: [Menulis prompt untuk Claude Opus 4.8](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-4-8)

**[Claude Opus 4.7](https://platform.claude.com/docs/id/models/opus-4-7/overview)**

**Mulailah dengan `xhigh` untuk kasus penggunaan coding dan agentik**, dan gunakan `high` sebagai minimum untuk sebagian besar beban kerja yang sensitif terhadap kecerdasan. Turunkan ke `medium` untuk beban kerja yang sensitif terhadap biaya, atau naikkan ke `max` hanya ketika eval Anda menunjukkan ruang peningkatan yang terukur pada `xhigh`.

Default API adalah `high`. Untuk menggunakan `xhigh`, atur `effort` secara eksplisit. Nilai yang Anda berikan akan menggantikan default.

* **Effort rendah:** Efisien, tetapi paling cocok untuk tugas singkat dengan cakupan terbatas. Pasangkan `low` dengan daftar periksa eksplisit jika tugas Anda memiliki beberapa bagian.
* **Effort sedang:** Pengaturan untuk alur kerja rata-rata di mana Anda menginginkan hasil yang baik sambil mengurangi biaya.
* **Effort tinggi:** Kasus penggunaan lanjutan yang tetap membutuhkan keseimbangan antara kecerdasan dan konsumsi token. Ini sering kali merupakan keseimbangan terbaik antara kualitas dan efisiensi token.
* **Effort xhigh:** Titik awal yang direkomendasikan untuk pekerjaan coding dan agentik, serta untuk tugas eksploratif seperti pemanggilan alat berulang, pencarian web terperinci, dan pencarian basis pengetahuan. Perkirakan penggunaan token yang jauh lebih tinggi daripada `high`.
* **Effort maks:** Khususkan untuk masalah di garis depan. Pada sebagian besar beban kerja, `max` menambah biaya yang signifikan untuk peningkatan kualitas yang relatif kecil, dan pada beberapa tugas output terstruktur atau tugas yang kurang sensitif terhadap kecerdasan, ini dapat menyebabkan overthinking.

Claude Opus 4.7 juga mematuhi tingkat effort secara lebih ketat dibandingkan Claude Opus 4.6, terutama pada `low` dan `medium`. Pada tingkat effort yang lebih rendah, model membatasi pekerjaannya pada apa yang diminta alih-alih melakukan lebih dari yang diminta. Jika Anda mengamati penalaran yang dangkal pada masalah kompleks dengan Claude Opus 4.7, naikkan effort alih-alih mengakalinya dengan prompt. Jika Anda harus mempertahankan effort rendah demi latensi, tambahkan panduan yang terarah seperti “This task involves multistep reasoning. Think carefully before responding.”

Saat menjalankan Claude Opus 4.7 pada effort `xhigh` atau `max`, atur `max_tokens` yang besar agar model memiliki ruang untuk berpikir dan bertindak di seluruh subagen dan pemanggilan alat. Memulai dari 64k token dan menyesuaikan dari sana adalah default yang wajar.

See also: [Praktik terbaik prompting](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices)

**[Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview)**

Claude Sonnet 5.5 mendukung kelima tingkat effort, dan `high` adalah default pada Claude API. Tingkat-tingkatnya dikalibrasi secara berbeda, sehingga suatu tingkat tidak menghasilkan jumlah thinking yang sama seperti pada Claude Sonnet 5. Jalankan sweep effort baru pada eval Anda alih-alih membawa pengaturan yang Anda gunakan pada Claude Sonnet 5.

Mulailah dengan `high` kecuali beban kerja Anda bersifat agentik atau sensitif terhadap latensi. Untuk coding agentik dan penggunaan alat multilangkah, mulailah dengan `medium` untuk tugas yang terdefinisi dengan baik dan beralih ke `high` untuk tugas yang lebih sulit atau lebih panjang. Untuk chat dan pekerjaan lain yang sensitif terhadap latensi, mulailah dengan `medium` atau `low`. Gunakan `xhigh` atau `max` hanya jika eval Anda menunjukkan peningkatan kualitas.

Atur `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) dengan ruang untuk thinking dan balasan. Thinking dihitung terhadap batas tersebut bahkan ketika konten thinking tidak dikembalikan. Untuk coding agentik, atur ke 128.000, yaitu maksimum model, dan lakukan streaming pada respons (lihat [Streaming pesan](https://platform.claude.com/docs/id/build-with-claude/streaming)).

Agar model merespons tanpa berpikir terlebih dahulu, kirim `thinking: {"type": "between_tools"}`, bukan `"disabled"`. Ini berfungsi pada effort `low`, `medium`, dan `high`. Pada `xhigh` atau `max`, ini mengembalikan error 400, jadi gunakan pemikiran adaptif, yang merupakan default, pada tingkat tersebut. Lihat [Berjalan tanpa thinking di awal](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5#running-without-up-front-thinking).

Pada [platform yang didukung](https://platform.claude.com/docs/id/build-with-claude/effort-per-message#feature-availability), Claude Sonnet 5.5 juga mendukung [mengubah effort di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message) dengan `output_config` per pesan, yang mempertahankan cache prompt. Dengan `between_tools`, effort tidak dapat diubah di tengah percakapan: `output_config.effort` per pesan pada tingkat yang berbeda mengembalikan error 400. Untuk memvariasikan effort di setiap giliran, gunakan pemikiran adaptif.

See also: [Prompting untuk Claude Sonnet 5.5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5#calibrate-effort)

**[Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview)**

Claude Sonnet 5 menggunakan default effort `high` pada Claude API dan Claude Code.

* **Effort tinggi (default):** Cocok untuk penalaran kompleks, coding, dan tugas agentik di mana kualitas lebih penting daripada kecepatan atau biaya.
* **Effort xhigh:** Untuk tugas coding dan agentik yang paling sulit.
* **Effort sedang:** Penurunan dari default untuk menghemat biaya. Sebanding dengan Claude Sonnet 4.6 pada effort tinggi.
* **Effort rendah:** Untuk beban kerja bervolume tinggi atau yang sensitif terhadap latensi. Cocok untuk chat dan kasus penggunaan non-coding di mana penyelesaian yang lebih cepat diprioritaskan.
* **Effort maks:** Untuk tugas yang membutuhkan kapabilitas tertinggi mutlak tanpa batasan pengeluaran token.

See also: [Menulis prompt untuk Claude Sonnet 5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5#calibrating-effort-and-thinking-depth)

**[Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/sonnet-4-6/overview)**

Claude Sonnet 4.6 menggunakan default effort `high`. Atur effort secara eksplisit untuk menghindari latensi yang tidak terduga:

* **Effort sedang (direkomendasikan):** Keseimbangan terbaik antara kecepatan, biaya, dan kinerja untuk sebagian besar aplikasi. Cocok untuk coding agentik, alur kerja yang banyak menggunakan alat, dan pembuatan kode.
* **Effort rendah:** Untuk beban kerja bervolume tinggi atau yang sensitif terhadap latensi. Cocok untuk chat dan kasus penggunaan non-coding di mana penyelesaian yang lebih cepat diprioritaskan.
* **Effort tinggi:** Untuk penalaran kompleks dan tugas di mana kualitas lebih penting daripada kecepatan atau biaya.
* **Effort maks:** Untuk tugas yang membutuhkan kapabilitas tertinggi mutlak tanpa batasan pengeluaran token.

See also: [Praktik terbaik prompting](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices)

## Effort dengan penggunaan alat

Saat menggunakan alat, parameter effort memengaruhi baik penjelasan seputar pemanggilan alat maupun pemanggilan alat itu sendiri. Tingkat effort yang lebih rendah cenderung:

* Menggabungkan beberapa operasi ke dalam lebih sedikit pemanggilan alat
* Melakukan lebih sedikit pemanggilan alat
* Langsung melanjutkan ke tindakan tanpa pembukaan
* Menggunakan pesan konfirmasi yang ringkas setelah selesai

Tingkat effort yang lebih tinggi mungkin:

* Melakukan lebih banyak pemanggilan alat
* Menjelaskan rencana sebelum mengambil tindakan
* Memberikan ringkasan perubahan yang terperinci
* Menyertakan komentar kode yang lebih komprehensif

## Effort dengan pemikiran

Parameter `thinking` mengontrol apakah Claude berpikir dalam [blok thinking](https://platform.claude.com/docs/id/build-with-claude/thinking) sebelum menjawab; parameter `effort` mengontrol seberapa banyak upaya yang Claude curahkan untuk keseluruhan respons, yang dalam mode adaptif mencakup seberapa sering dan seberapa dalam Claude berpikir. Jangan berikan `adaptive` sebagai nilai `effort`: `adaptive` adalah mode berpikir, bukan tingkat upaya.

Pada tingkat effort yang lebih tinggi, Claude lebih mudah berpikir dan dengan durasi yang lebih panjang. Dalam loop penggunaan alat, permintaan lanjutan yang hanya memproses hasil alat tetap dapat melewatkan pemikiran pada tingkat apa pun. Pada tingkat yang lebih rendah, Claude dapat melewatkan pemikiran sepenuhnya untuk masalah yang lebih sederhana. Lihat [Thinking dan effort](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#thinking-and-effort) untuk panduan lengkap tentang bagaimana kedua kontrol ini bekerja bersama.

Pada Claude Opus 4.5, satu-satunya model khusus pemikiran diperpanjang yang mendukung effort, effort bekerja bersama [`budget_tokens`](https://platform.claude.com/docs/id/build-with-claude/extended-thinking): atur tingkat effort untuk tugas Anda, lalu atur anggaran token pemikiran berdasarkan seberapa dalam penalaran yang dibutuhkan tugas tersebut.

Claude Opus 4.5 sudah dihentikan (deprecated) di [platform yang dioperasikan Anthropic](https://platform.claude.com/docs/id/about-claude/model-deprecations#overview). Untuk tanggal pensiun dan model pengganti yang direkomendasikan, lihat [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations#2026-11-23-claude-opus-4-5-model). [Platform yang dioperasikan mitra](https://platform.claude.com/docs/id/about-claude/model-deprecations#overview) menetapkan jadwal pensiun mereka sendiri.

Untuk ketersediaan pemikiran per model, lihat [tabel konfigurasi per model](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#thinking-types-by-model). Effort berfungsi dengan atau tanpa pemikiran. Lihat [Cara kerja effort](https://platform.claude.com/docs/id/build-with-claude/effort#how-effort-works).

## Mengubah effort di tengah percakapan

Anda dapat menjalankan giliran selanjutnya dari suatu percakapan pada tingkat effort yang berbeda dengan dua cara. Perubahan effort per pesan mempertahankan cache prompt. Nilai tingkat atas yang baru pada permintaan berikutnya dapat membuat seluruh atau sebagian cache prompt menjadi tidak valid.

### Effort per pesan

[Effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message) mengatur tingkat baru dengan pesan `system` di dalam `messages`.

### Effort tingkat atas pada permintaan berikutnya

`output_config.effort` tingkat atas berlaku untuk seluruh permintaan. Untuk menjalankan bagian selanjutnya dari suatu percakapan pada tingkat yang berbeda, atur nilai baru pada permintaan berikutnya. Karena effort tingkat atas membentuk prompt yang di-render, mengubahnya di antara permintaan dapat membuat prefix yang di-cache dari giliran sebelumnya menjadi tidak valid. Jika Anda mengandalkan [caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) di sepanjang sesi yang panjang dan model Anda tidak mendukung effort per pesan, pilih tingkat effort di awal dan pertahankan agar tetap konstan.

## Praktik terbaik

1. **Atur effort secara eksplisit:** [Default berbeda menurut model](https://platform.claude.com/docs/id/build-with-claude/effort#models-that-default-to-medium), dan [titik awal yang tepat](https://platform.claude.com/docs/id/build-with-claude/effort#recommended-effort-levels) bergantung pada model dan beban kerja Anda.
2. **Sesuaikan tingkat dengan tugas:** Gunakan `low` untuk tugas sederhana atau yang sensitif terhadap kecepatan, di mana effort rendah dapat secara signifikan mengurangi waktu respons dan biaya. Coding agentik dan penalaran kompleks mendapat manfaat dari tingkat yang lebih tinggi.
3. **Uji kasus penggunaan Anda:** Dampak tingkat effort bervariasi menurut jenis tugas. Evaluasi performa pada kasus penggunaan spesifik Anda sebelum melakukan deployment.
4. **Pertahankan effort tingkat atas tetap konstan dalam percakapan yang di-cache:** Mengubahnya di antara permintaan dapat [membuat seluruh atau sebagian cache prompt menjadi tidak valid](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/context-and-caching#prompt-caching). Untuk memvariasikan tingkat dan mempertahankan cache, gunakan [effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message) pada [model yang mendukungnya](https://platform.claude.com/docs/id/build-with-claude/effort-per-message#feature-availability).

## Langkah selanjutnya

<CardGroup>
  <Card title="Anggaran tugas" icon="gauge" href="https://platform.claude.com/docs/id/build-with-claude/task-budgets">
    Berikan Claude anggaran token bersifat anjuran untuk seluruh loop agentik guna membantu model mengatur dirinya sendiri pada tugas agentik yang panjang.
  </Card>

  <Card title="Pemikiran adaptif" icon="compass" href="https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive">
    Pahami pemikiran adaptif, di mana Claude menentukan kapan dan seberapa banyak berpikir, dan arahkan dengan effort dan prompting.
  </Card>

  <Card title="Pemikiran" icon="brain" href="https://platform.claude.com/docs/id/build-with-claude/thinking">
    Pahami cara kerja pemikiran, kapan Claude berpikir secara default, dan bagaimana pemikiran berinteraksi dengan effort.
  </Card>
</CardGroup>

## Ketersediaan

Effort tersedia di model tertentu dan layak untuk retensi data nol dan kesiapan HIPAA.

### Dukungan API

* **[Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages)**: Selalu aktif. Atur `output_config.effort` pada permintaan. Tanpa nilai, level default model yang berlaku.
* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Selalu aktif. Atur `effort` pada objek model agen, atau dalam override model sesi. Tanpa nilai, level default yang berlaku, yang untuk beberapa model berbeda dari default Messages API.

#### Claude API

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/id/models/mythos-5/overview), Claude Mythos Preview, [Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview), [Claude Opus 4.7](https://platform.claude.com/docs/id/models/opus-4-7/overview), [Claude Opus 4.6](https://platform.claude.com/docs/id/models/opus-4-6/overview), [Claude Opus 4.5](https://platform.claude.com/docs/id/models/opus-4-5/overview), [Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/sonnet-4-6/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview) |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Mythos Preview, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Opus 4.5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

#### [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Tersedia | Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Opus 4.5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

#### [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Opus 4.5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Tersedia | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Opus 4.5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

#### [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Opus 4.5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Opus 4.5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

#### [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Opus 4.5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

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

* `/v1/messages` dengan `effort`
