---
source: platform
url: https://platform.claude.com/docs/id/models/opus-5-6/migration-guide
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 4cee34927c42049a8be04a7b057a1f44f76b5f93d8a795785f1c8a8da30379b9
---

---
title: Panduan migrasi Claude Opus 5.6
url: https://platform.claude.com/docs/id/models/opus-5-6/migration-guide
description: Beralih ke Claude Opus 5.6 dari Claude Opus 5.5, model Opus sebelumnya, atau Claude Sonnet 5 atau yang lebih baru dengan panduan migrasi ini. Panduan untuk mengaktifkan Claude Opus 5.6 mencakup ID model baru, aturan blok thinking, pengaturan permintaan yang mengembalikan error, dan daftar periksa untuk setiap model awal.
---

Biarkan Claude membantu Anda memigrasikan kode Anda

Migrasikan proyek yang sudah ada:

```text
/claude-api migrate proyek ini ke claude-opus-5-6
```

Periksa apa yang akan rusak:

```text
/claude-api sebutkan apa saja yang rusak saat beralih ke claude-opus-5-6. Jangan edit kode.
```

Explain it:

```text
Baca https://platform.claude.com/docs/id/models/opus-5-6/migration-guide dan jelaskan apa saja yang berubah saat beralih ke Claude Opus 5.6
```

<Note>
  Panduan ini membahas migrasi kode [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages). Jika Anda menggunakan [Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview), ikuti [langkah-langkah untuk memindahkan agen ke model baru](https://platform.claude.com/docs/id/managed-agents/migration#prepare-for-the-new-model).
</Note>

Jika Anda hanya mengubah ID model, permintaan yang berfungsi pada model Anda saat ini dapat mengembalikan error 400 pada Claude Opus 5.6. Untuk latar belakang, baca [Yang baru di Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6).

<Where from-model="opus-5-5" label="Claude Opus 5.5">

Claude Opus 5.6 memiliki [harga yang sama](https://platform.claude.com/docs/id/about-claude/pricing#model-pricing) dengan Claude Opus 5.5, dan pengaturan Anda untuk thinking dan pilihan alat tetap berlaku. Periksa dua hal terlebih dahulu: [persyaratan retensi data](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#data-retention), dan apakah kode Anda [mengedit giliran sebelumnya](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#keep-earlier-turns-unchanged).

</Where>

<Where from-model="opus-5" label="Claude Opus 5">

Claude Opus 5.6 [lebih murah per token](https://platform.claude.com/docs/id/about-claude/pricing#model-pricing) dibandingkan Claude Opus 5. Di antara perubahan lainnya, Anda tidak dapat menonaktifkan thinking atau memaksa pemanggilan alat, dan effort default lebih rendah.

</Where>

<Where from-model="opus-4-8" label="Claude Opus 4.8">

Claude Opus 5.6 [lebih murah per token](https://platform.claude.com/docs/id/about-claude/pricing#model-pricing) dibandingkan Claude Opus 4.8. Di antara perubahan lainnya, thinking selalu aktif, Anda tidak dapat memaksa pemanggilan alat, dan effort default lebih rendah.

</Where>

<Where from-model="opus-4-7" label="Claude Opus 4.7">

Claude Opus 5.6 [lebih murah per token](https://platform.claude.com/docs/id/about-claude/pricing#model-pricing) dibandingkan Claude Opus 4.7. Di antara perubahan lainnya, thinking selalu aktif, Anda tidak dapat memaksa pemanggilan alat, dan effort default lebih rendah.

</Where>

<Where from-model="opus-4-6" label="Claude Opus 4.6">

Claude Opus 5.6 [lebih murah per token](https://platform.claude.com/docs/id/about-claude/pricing#model-pricing) dibandingkan Claude Opus 4.6, tetapi teks yang sama dapat memerlukan lebih banyak token. Di antara perubahan lainnya, thinking selalu aktif, dan model menolak anggaran thinking dan parameter sampling.

</Where>

<Where from-model="opus-4-5" label="Claude Opus 4.5">

Claude Opus 5.6 [lebih murah per token](https://platform.claude.com/docs/id/about-claude/pricing#model-pricing) dibandingkan Claude Opus 4.5, tetapi teks yang sama dapat memerlukan lebih banyak token. Di antara perubahan lainnya, thinking selalu aktif, dan model menolak anggaran thinking, parameter sampling, dan prefill.

</Where>

<Where from-model="opus-4-1" label="Claude Opus 4.1">

Claude Opus 5.6 [lebih murah per token](https://platform.claude.com/docs/id/about-claude/pricing#model-pricing) dibandingkan Claude Opus 4.1, tetapi teks yang sama dapat memerlukan lebih banyak token. Di antara perubahan lainnya, thinking selalu aktif, dan model menolak anggaran thinking, parameter sampling, dan prefill.

</Where>

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

Claude Opus 5.6 memiliki [harga input dan output yang lebih tinggi](https://platform.claude.com/docs/id/about-claude/pricing#model-pricing) dibandingkan Claude Sonnet 5.5. Di antara perubahan lainnya, model ini memiliki [persyaratan retensi data](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#data-retention) dan effort default yang lebih rendah, serta menolak tipe thinking `between_tools`.

</Where>

<Where from-model="sonnet-5" label="Claude Sonnet 5">

Claude Opus 5.6 memiliki [harga input dan output yang lebih tinggi](https://platform.claude.com/docs/id/about-claude/pricing#model-pricing) dibandingkan Claude Sonnet 5. Di antara perubahan lainnya, Anda tidak dapat menonaktifkan thinking atau memaksa pemanggilan alat, dan effort default lebih rendah.

</Where>

<Where from-model="sonnet-5-6" label="Claude Sonnet 5.6">

Claude Opus 5.6 memiliki [harga input dan output yang lebih tinggi](https://platform.claude.com/docs/id/about-claude/pricing#model-pricing) dibandingkan Claude Sonnet 5.6. Pengaturan Anda untuk thinking dan pilihan alat tetap berlaku, dan kedua model menggunakan effort `medium` secara default. Periksa [persyaratan retensi data](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#data-retention), dan [ganti model Sonnet apa pun](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#request-requirements) yang Anda tetapkan sebagai advisor atau fallback.

</Where>

Pilih model Anda di bawah **Migrasi dari** untuk melihat perubahannya dan [daftar periksa migrasinya](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#migration-checklist). Untuk model Opus sebelum Claude Opus 4.1, pilih Claude Opus 4.1. Untuk model Sonnet sebelum Claude Sonnet 5, ikuti terlebih dahulu panduan Claude Sonnet di [Panduan migrasi](https://platform.claude.com/docs/id/about-claude/models/migration-guide).

## Perbarui ID model

Ganti ID model Anda, seperti <Where from-model="opus-5-5" label="Claude Opus 5.5">`claude-opus-5-5`</Where> <Where from-model="opus-5" label="Claude Opus 5">`claude-opus-5`</Where> <Where from-model="opus-4-8" label="Claude Opus 4.8">`claude-opus-4-8`</Where> <Where from-model="opus-4-7" label="Claude Opus 4.7">`claude-opus-4-7`</Where> <Where from-model="opus-4-6" label="Claude Opus 4.6">`claude-opus-4-6`</Where> <Where from-model="opus-4-5" label="Claude Opus 4.5">`claude-opus-4-5`</Where> <Where from-model="opus-4-1" label="Claude Opus 4.1">`claude-opus-4-1`</Where> <Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">`claude-sonnet-5-5`</Where> <Where from-model="sonnet-5" label="Claude Sonnet 5">`claude-sonnet-5`</Where><Where from-model="sonnet-5-6" label="Claude Sonnet 5.6">`claude-sonnet-5-6`</Where>, dengan ID Claude Opus 5.6 untuk platform Anda:

| Platform | Claude Opus 5.6 |
| ----- | ----- |
| Claude API | `claude-opus-5-6` |
| Amazon Bedrock (`bedrock-runtime`) | `global.anthropic.claude-opus-5-6` |
| Claude Platform on AWS | `claude-opus-5-6` |
| Claude Models on Google Cloud (Anthropic managed) | `claude-opus-5-6` |
| Claude Models on Google Cloud (Google managed) | `claude-opus-5-6` |
| Microsoft Foundry | `claude-opus-5-6` |

`claude-opus-5-6` adalah ID model tetap tanpa akhiran tanggal dan tanpa alias terpisah. Beberapa penyiapan memerlukan langkah tambahan:

* **Konstanta SDK:** Perbarui ke [versi terbaru SDK Anda](https://platform.claude.com/docs/id/cli-sdks-libraries/overview#latest-versions) untuk mendapatkan konstanta model. Jika itu adalah versi mayor baru, [migrasikan juga ke versi API `2026-10-21`](https://platform.claude.com/docs/id/api/migration-2026-10-21).
* **Framework dan gateway:** Jika milik Anda menyesuaikan permintaan berdasarkan ID model, periksa apakah rilis Anda mengenali ID ini. Jika tidak, ID tersebut mungkin ditolak atau pengaturan yang ditolak Claude Opus 5.6 mungkin terkirim.
* **Endpoint Amazon Bedrock:** ID dalam tabel adalah untuk `bedrock-runtime` (API `InvokeModel` dan `Converse`). Jika Anda memanggil `bedrock-mantle`, periksa [model yang didukungnya](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#supported-models). Jika Claude Opus 5.6 tidak tercantum, panggil `bedrock-runtime` sebagai gantinya. Sebelum Anda mengganti endpoint, periksa [dukungan untuk fitur yang Anda gunakan](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#feature-support), seperti penghitungan token.
* **Region Amazon Bedrock:** Prefiks `global` memungkinkan AWS merutekan permintaan Anda ke seluruh dunia. Untuk mempertahankannya dalam satu wilayah geografis, Anda memerlukan prefiks wilayah geografis tersebut. Sebelum Anda beralih, [periksa prefiks mana yang diterima Claude Opus 5.6](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#api-model-ids), karena model ini mungkin tidak menerima prefiks Anda.
* **Microsoft Foundry:** Buat deployment Claude Opus 5.6, dan kirim namanya sebagai ID model. Model ini [hanya di-host di Anthropic](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#hosting-options). <Where from-model="opus-5-5 opus-5 opus-4-8 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Sonnet 5.5 or Claude Sonnet 5">Jika deployment Anda saat ini di-host di Azure, peralihan ini mengubah tempat prompt Anda diproses.</Where><Where from-model="sonnet-5-6" label="Claude Sonnet 5.6">Jika deployment Anda saat ini di-host di Azure, peralihan ini mengubah tempat prompt Anda diproses.</Where>

<Where from-model="opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* **Claude Models on Google Cloud (Google managed):** Endpoint regional tidak melayani Claude Opus 5.6, jadi gunakan [endpoint global atau multi-region](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed#global-multi-region-and-regional-endpoints).

</Where>

## Persyaratan permintaan

Dari model mana pun Anda memulai, permintaan yang melanggar salah satu aturan berikut dapat mengembalikan error 400:

* **Retensi data:** Penuhi [persyaratan retensi data](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#data-retention) model.
* **Thinking:** Hilangkan `thinking` (csharp, go: `Thinking`) atau atur tipenya ke `"adaptive"`. Dengan cara mana pun, [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking) aktif. <Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">Untuk thinking yang lebih sedikit, [turunkan tingkat effort](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#thinking-cant-be-disabled).</Where>
* **Riwayat:** Saat Anda mengirim kembali blok thinking, [pertahankan giliran sebelumnya tanpa perubahan](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#keep-earlier-turns-unchanged).
* **Pilihan alat:** Gunakan tipe `tool_choice` (java, php: `toolChoice`; csharp, go: `ToolChoice`) `auto` (default) atau `none`. <Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">Untuk mendapatkan pemanggilan alat, [mintalah di dalam prompt](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#forced-tool-use).</Where>
* **Parameter sampling:** Hilangkan [`temperature`, `top_p`, dan `top_k`](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#sampling-parameters).
* **Prefill:** Jangan akhiri `messages` (csharp, go: `Messages`) dengan giliran asisten yang di-prefill.
* **Penggunaan komputer:** Deklarasikan toolset `computer_toolset_20260801`, bukan versi alat yang lebih lama. <Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">Toolset ini juga [mengubah loop agen Anda](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#computer-use-toolset).</Where>
* **Alat advisor (beta):** Gunakan [advisor yang didukung](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool#model-compatibility). API menolak model Sonnet, model Haiku, dan model Opus sebelum Claude Opus 5. <Where from-model="opus-4-8 opus-4-7 opus-4-6 sonnet-5" label="Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Sonnet 5">Setiap advisor yang didukung [mengembalikan sarannya dalam bentuk terenkripsi](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool#result-variants), jadi perbarui kode apa pun yang membaca teks saran.</Where>
* **Model fallback (beta):** Dalam daftar `fallbacks` (csharp, go: `Fallbacks`), sebutkan hanya [model fallback yang diizinkan](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#fallback-models).

Permintaan berikut memenuhi aturan-aturan ini. [Tingkat effort](https://platform.claude.com/docs/id/build-with-claude/effort#recommended-effort-levels)-nya mengontrol seberapa banyak model berpikir: `low`, `medium` (default), `high`, `xhigh`, atau `max`.

<CodeGroup>
  <CodeGroupItem>
    Permintaan ini mengirimkan token akses dari proses [masuk melalui CLI](https://platform.claude.com/docs/id/manage-claude/authentication#sign-in-with-the-cli) Anda. Workload, seperti job CI, menggunakan token dari [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#authenticate-from-your-workload) sebagai gantinya. Jika Anda memiliki kunci API pengembang, [kirim kunci tersebut sebagai pengganti token](https://platform.claude.com/docs/id/manage-claude/api-keys#run-the-docs-samples-with-a-key).

    ```bash cURL
    curl https://api.anthropic.com/v1/messages \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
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
  </CodeGroupItem>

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
  ```

  ```php PHP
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
      if ($block instanceof \Anthropic\Messages\TextBlock) {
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
    puts block.text if block.is_a?(Anthropic::Models::TextBlock)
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

Baca respons berdasarkan tipe blok, karena blok `thinking` dapat muncul lebih dulu. Contoh di halaman ini menetapkan batas output yang rendah, jadi [tinjau kembali batasnya](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#recommended-changes-from-claude-opus-5-5) saat Anda menyalin salah satunya.

## Perubahan yang merusak kompatibilitas

Perubahan ini dapat membuat permintaan gagal atau merusak kode yang menangani responsnya.

### Retensi data 30 hari diwajibkan, kecuali untuk organisasi yang memenuhi syarat

Claude Opus 5.6 [mewajibkan retensi data 30 hari](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#data-retention) kecuali organisasi Anda memenuhi syarat untuk menggunakannya dengan “zero data retention” (retensi data nol), atau ZDR. Model ini adalah [Covered Model](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements), sedangkan model Anda saat ini bukan.

Di Claude API, permintaan yang tidak memenuhi persyaratan mengembalikan error 400. Apa yang Anda lakukan bergantung pada pengaturan organisasi Anda:

* **Retensi data standar:** Tidak ada yang berubah.
* **[Enterprise Frontier Safeguards ZDR](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview):** Anda dapat menggunakan Claude Opus 5.6 dengan pengaturan ini.
* **[Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope):** Ini adalah pengaturan ZDR lainnya. Sebelum Anda memindahkan lalu lintas, [periksa apakah Anda dapat menggunakan model di bawah Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#legacy-zdr-eligibility). Tidak setiap organisasi dapat melakukannya, dan beberapa memerlukan persetujuan atau harus menerima ketentuan terlebih dahulu.

Jika pengaturan Legacy ZDR Anda tidak mencakup Claude Opus 5.6, [aktifkan retensi 30 hari untuk sebuah workspace](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#enable-30-day-retention-for-a-workspace) dan panggil model dari sana. Pengaturan ini berlaku untuk seluruh workspace, jadi simpan workload apa pun yang memerlukan Legacy ZDR di workspace lain, pada model yang tidak mewajibkan retensi.

Persyaratan ini juga berlaku di platform cloud, tempat Anda [mungkin perlu mengaktifkan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Di Amazon Bedrock, retensi yang sudah diaktifkan akun Anda untuk model lain juga dapat berlaku untuk model ini. Sebelum Anda beralih, baca tentang [retensi data di Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#data-retention), termasuk siapa yang dapat menggunakan model ini di AWS GovCloud (US).

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

### Thinking tidak dapat dinonaktifkan

Permintaan dengan `thinking: {"type": "disabled"}` mengembalikan error 400:

```text wrap
"thinking.type.disabled" is not supported for this model. Use "thinking.type.adaptive" and to minimize thinking, set "output_config.effort" to "low".
```

Ubah tipenya ke `"adaptive"` atau hilangkan `thinking` (csharp, go: `Thinking`). Jika sebelumnya Anda menonaktifkan thinking untuk menghemat token, gunakan tingkat [effort](https://platform.claude.com/docs/id/build-with-claude/effort) yang lebih rendah.

Sebelumnya, pada model seperti Claude Opus 5:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5",
      "max_tokens": 16000,
      "thinking": {"type": "disabled"},
      "messages": [{"role": "user", "content": "..."}]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5 \
    --max-tokens 16000 \
    --thinking '{type: disabled}' \
    --message '{role: user, content: "..."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-opus-5",
      max_tokens=16000,
      thinking={"type": "disabled"},
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-opus-5",
    max_tokens: 16000,
    thinking: { type: "disabled" },
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigDisabled(),
      Messages = [new UserMessageParam { Content = "..." }],
  });
  ```

  ```go Go
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfDisabled: &anthropic.ThinkingConfigDisabledParam{},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5)
      .maxTokens(16000L)
      .thinking(ThinkingConfigDisabled.builder().build())
      .addUserMessage("...")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_OPUS_5,
      maxTokens: 16000,
      thinking: ThinkingConfigDisabled::with(),
      messages: [['role' => 'user', 'content' => '...']],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5,
    max_tokens: 16000,
    thinking: Anthropic::ThinkingConfigDisabled.new,
    messages: [{ role: "user", content: "..." }]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5)
      .max_tokens(16_000)
      .thinking(ThinkingConfigParam::disabled())
      .messages([MessageParam::user("...")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

Sesudahnya, pada Claude Opus 5.6:

<CodeGroup>
  ```bash cURL
  # thinking selalu aktif; effort adalah pengendalinya
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "output_config": {"effort": "low"},
      "messages": [{"role": "user", "content": "..."}]
    }'
  ```

  ```bash CLI
  # thinking selalu aktif; effort adalah kontrolnya
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 16000 \
    --output-config '{effort: low}' \
    --message '{role: user, content: "..."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-opus-5-6",
      max_tokens=16000,
      output_config={"effort": "low"},  # thinking is always on; effort is the control
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    output_config: { effort: "low" }, // thinking is always on; effort is the control
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      OutputConfig = new() { Effort = Effort.Low }, // thinking is always on; effort is the control
      Messages = [new UserMessageParam { Content = "..." }],
  });
  ```

  ```go Go
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortLow, // thinking is always on; effort is the control
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      // thinking selalu aktif; effort adalah pengendalinya
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.LOW)
          .build())
      .addUserMessage("...")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      // thinking selalu aktif; effort yang menjadi pengendalinya
      outputConfig: OutputConfig::with(effort: Effort::LOW),
      messages: [['role' => 'user', 'content' => '...']],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16000,
    # thinking selalu aktif; effort adalah pengendalinya
    output_config: { effort: Anthropic::OutputConfig::Effort::LOW },
    messages: [{ role: "user", content: "..." }]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(16_000)
      // thinking selalu aktif; effort adalah pengendalinya
      .output_config(OutputConfig::new().effort(EffortLevel::Low))
      .messages([MessageParam::user("...")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

</Where>

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

### Tipe thinking `between_tools` mengembalikan error

Permintaan dengan `thinking: {"type": "between_tools"}`, yang menonaktifkan thinking di awal pada Claude Sonnet 5.5, mengembalikan error 400. Ubah tipenya ke `"adaptive"` atau hilangkan `thinking` (csharp, go: `Thinking`). Gunakan tingkat [effort](https://platform.claude.com/docs/id/build-with-claude/effort) yang lebih rendah jika Anda menginginkan thinking yang lebih sedikit, dan naikkan `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) untuk memberi ruang baginya.

Sebelumnya, pada Claude Sonnet 5.5:

```json
{
  "model": "claude-sonnet-5-5",
  "max_tokens": 4096,
  "thinking": { "type": "between_tools" },
  "messages": [{ "role": "user", "content": "..." }]
}
```

Sesudahnya, pada Claude Opus 5.6:

```json
{
  "model": "claude-opus-5-6",
  "max_tokens": 16000,
  "output_config": { "effort": "low" },
  "messages": [{ "role": "user", "content": "..." }]
}
```

</Where>

<Where from-model="opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

### Anggaran thinking mengembalikan error

Permintaan dengan `thinking: {"type": "enabled", "budget_tokens": N}` mengembalikan error 400:

```text wrap
"thinking.type.enabled" is not supported for this model. Use "thinking.type.adaptive" and "output_config.effort" to control thinking behavior.
```

Ubah tipenya ke `"adaptive"`, dan ganti anggaran dengan salah satu [tingkat effort](https://platform.claude.com/docs/id/build-with-claude/effort#effort-levels). Mulailah dari `medium`, dan uji beberapa tingkat pada tugas Anda sendiri alih-alih menerjemahkan nilai `budget_tokens` (java, php: `budgetTokens`; csharp, go: `BudgetTokens`).

Sebelumnya, pada model seperti Claude Opus 4.6:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-4-6",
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
    --model claude-opus-4-6 \
    --max-tokens 16000 \
    --thinking '{type: enabled, budget_tokens: 10000}' \
    --message '{role: user, content: "..."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-opus-4-6",
      max_tokens=16000,
      thinking={"type": "enabled", "budget_tokens": 10000},
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-opus-4-6",
    max_tokens: 16000,
    thinking: { type: "enabled", budget_tokens: 10000 },
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus4_6,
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
  	Model:     anthropic.ModelClaudeOpus4_6,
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
      .model(Model.CLAUDE_OPUS_4_6)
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
      model: Model::CLAUDE_OPUS_4_6,
      thinking: ['type' => 'enabled', 'budgetTokens' => 10000],
  );
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_4_6,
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
      .model(Model::ClaudeOpus4_6)
      .max_tokens(16_000)
      .thinking(ThinkingConfigParam::enabled(10_000))
      .messages([MessageParam::user("...")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

Sesudahnya, pada Claude Opus 5.6:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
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
    --model claude-opus-5-6 \
    --max-tokens 16000 \
    --thinking '{type: adaptive}' \
    --output-config '{effort: medium}' \
    --message '{role: user, content: "..."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive"},
      output_config={"effort": "medium"},  # or "max", "xhigh", "high", "low"
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-opus-5-6",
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
      Model = Model.ClaudeOpus5_6,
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
  	Model:     anthropic.ModelClaudeOpus5_6,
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
      .model(Model.CLAUDE_OPUS_5_6)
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
      model: Model::CLAUDE_OPUS_5_6,
      thinking: ['type' => 'adaptive'],
      outputConfig: ['effort' => 'medium'], // or 'max', 'xhigh', 'high', 'low'
  );
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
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
      .model(Model::ClaudeOpus5_6)
      .max_tokens(16_000)
      .thinking(ThinkingConfigParam::adaptive())
      .output_config(OutputConfig::new().effort(EffortLevel::Medium)) // or Max, XHigh, High, Low
      .messages([MessageParam::user("...")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

</Where>

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

### Respons dapat dimulai dengan blok thinking

Thinking aktif untuk setiap permintaan Claude Opus 5.6, sehingga respons apa pun dapat dimulai dengan blok `thinking`. <Where from-model="opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">Pada model Anda saat ini, thinking nonaktif kecuali Anda memintanya.</Where> Lakukan perubahan berikut jika Anda belum melakukannya:

* **Baca blok berdasarkan tipe:** Pilih blok konten berdasarkan `type`-nya, bukan posisinya. Kode seperti `content[0].text` akan rusak, begitu pula handler stream yang memperlakukan blok pertama sebagai teks.
* **Kirim kembali blok thinking tanpa perubahan:** Saat Anda mengembalikan hasil alat, [kirim ulang pesan asisten persis seperti yang Anda terima](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#send-thinking-blocks-back), termasuk blok kosong. Blok thinking yang diedit, diurutkan ulang, atau sebagian dibuang akan mengembalikan error 400.
* **Anggarkan token thinking:** Token ini dihitung terhadap `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) dan [ditagih sebagai token output](https://platform.claude.com/docs/id/build-with-claude/thinking/pricing), bahkan ketika teksnya tidak dikembalikan. Untuk menghabiskan lebih sedikit, turunkan tingkat effort.
* **Perbarui prompt yang menggantikan thinking:** Prompt yang meminta penalaran tertulis, seperti bagian `<thinking>`, [dapat ditolak](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction). Tinjau [prompt apa pun yang ditulis untuk thinking nonaktif](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-5#prompts-written-for-thinking-disabled).

#### Tampilkan teks thinking atau pembaruan progres

Secara default, blok `thinking` kosong. Hal itu menyembunyikan penalaran model dan [pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates)-nya: teks apa pun di antara pemanggilan alat yang lebih panjang dari satu atau dua kalimat. Teks yang lebih pendek tetap berada di blok `text`.

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">Model Anda saat ini mengembalikan semua teks di antara pemanggilan alat dalam blok `text`.</Where> <Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">Dengan `between_tools`, Claude Sonnet 5.5 mengembalikan ringkasan di setiap pembaruan progres.</Where> <Where from-model="opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">Dengan thinking aktif, model ini juga merangkum penalarannya secara default.</Where> Setelah Anda beralih, antarmuka Anda mungkin berhenti menampilkan konten ini, tanpa error. Untuk [mendapatkan ringkasan](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#display-values), atur field `display` (ruby: `display_`; csharp, go: `Display`) dari `thinking` (csharp, go: `Thinking`) ke salah satu nilai berikut:

* **`"updates"` (beta):** Mengembalikan ringkasan setiap pembaruan progres dan tetap menyembunyikan penalaran. Memerlukan header beta `thinking-display-updates-2026-08-18`.
* **`"summarized"`:** Mengembalikan ringkasan pembaruan progres dan penalaran, tercampur bersama.

Contoh berikut meminta kedua jenis ringkasan:

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Di badan permintaan, atur `thinking` ke `{"type": "adaptive", "display": "summarized"}`.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Di badan permintaan, atur `thinking` ke `{"type": "adaptive", "display": "summarized"}`.
  </CodeGroupItem>

  ```python Python
  thinking = {
      "type": "adaptive",
      "display": "summarized",
  }
  ```

  ```typescript TypeScript
  const thinking = {
    type: "adaptive",
    display: "summarized"
  };
  ```

  ```csharp C#
  var thinking = new ThinkingConfigAdaptive { Display = Display.Summarized };
  ```

  ```go Go
  thinking := anthropic.ThinkingConfigParamUnion{
  	OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{
  		Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
  	},
  }
  ```

  ```java Java
  ThinkingConfigAdaptive thinking = ThinkingConfigAdaptive.builder()
      .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
      .build();
  ```

  ```php PHP
  $thinking = ['type' => 'adaptive', 'display' => 'summarized'];
  ```

  ```ruby Ruby
  thinking = {
    type: "adaptive",
    display: "summarized"
  }
  ```

  ```rust Rust
  let thinking = ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized);
  ```
</CodeGroup>

Render setiap blok `text` dan setiap blok `thinking` yang tidak kosong secara berurutan. Gunakan ringkasan hanya untuk tampilan, karena ringkasan tersebut bukan kata-kata asli model. Anda juga dapat [meminta pembaruan progres melalui prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#user-facing-progress-updates).

</Where>

### Mengedit giliran sebelumnya mengembalikan error secara default

Pada Claude Opus 5.6, [percakapan harus bersifat append-only](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#editing-earlier-turns). Saat Anda mengirim kembali blok thinking, API memeriksa bahwa prompt `system` (ruby: `system_`; csharp, go: `System`), `tools` (csharp, go: `Tools`), dan pesan-pesan sebelumnya tidak berubah. Secara default, permintaan yang gagal dalam [pemeriksaan prefiks](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#prefix-check) ini mengembalikan [error 400 “bound to a different conversation”](https://platform.claude.com/docs/id/api/errors#thinking-block-conversation-mismatch). <Where from-model="opus-5-5 sonnet-5-5" label="Claude Opus 5.5 or Claude Sonnet 5.5">Pada model Anda saat ini, permintaan yang sama [mungkin tidak mengembalikan error](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#possible-400-error).</Where> <Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">Pemeriksaan ini tidak berjalan pada model Anda saat ini.</Where><Where from-model="sonnet-5-6" label="Claude Sonnet 5.6">Model Anda saat ini memiliki aturan yang sama. Pertahankan juga giliran sebelumnya tanpa perubahan saat percakapan berganti model.</Where>

Jika produk seperti Claude Agent SDK mengelola riwayat Anda, cari tahu [apakah pemeriksaan ini memengaruhi Anda](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#who-is-affected).

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

Untuk menyiapkan kode Anda:

1. **Temukan editannya.** Bandingkan kode Anda dengan [tabel editan umum](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#what-to-check).

2. **Ganti setiap editan.** Gunakan [pola append-only](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/change-tools-or-instructions)-nya. Dua pola umum berikut juga mempertahankan hit [cache prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) Anda:

   * **Instruksi:** Pada [platform yang didukung](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#feature-availability), tambahkan [pesan `role: "system"`](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages). <Where from-model="opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">Model Anda saat ini tidak mendukung pesan-pesan ini, jadi lakukan perubahan ini saat Anda beralih.</Where>
   * **Alat (beta):** Tambahkan atau hapus alat dalam pesan sistem, dan kirim [header beta untuk platform Anda](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#mid-conversation-tool-changes).

3. **Kirim kembali setiap blok thinking di posisi aslinya.** Sertakan blok kosong dan [pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates), yaitu blok `thinking` yang berisi teks di antara pemanggilan alat.

4. **Sematkan daftar alat MCP (beta).** Jika Anda menggunakan konektor MCP tanpa [daftar yang disematkan](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector#pin-mcp-tool-list), perubahan pada alat server dapat menggagalkan pemeriksaan.

5. **Uji apakah ada editan yang terlewat.** Jalankan [uji pemeriksaan prefiks](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation#how-to-tell-whether-your-integration-is-impacted) pada Claude Opus 5.6. <Where from-model="opus-5-5" label="Claude Opus 5.5">Anda dapat memulainya pada Claude Opus 5.5, tetapi pengujian tersebut tidak mencakup pembaruan progres atau daftar alat MCP.</Where>

</Where>

[Item Message Batches](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation#batches) yang gagal dalam pemeriksaan tidak mendapatkan error secara default, dan API dapat membuang blok yang gagal sebagai gantinya.

#### Jika Anda tidak dapat menghindari editan

Percakapan yang sedang berjalan mungkin sudah memiliki editan atau memerlukan editan yang diminta panduan ini, seperti definisi alat yang berubah. <Where from-model="opus-5-5 sonnet-5-5" label="Claude Opus 5.5 or Claude Sonnet 5.5">Pemeriksaan ini juga mencakup blok thinking dari sebelum peralihan.</Where> <Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">Editan dapat menggagalkan pemeriksaan hanya jika percakapan sudah memiliki blok dari [model dengan pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#outcomes), seperti Claude Opus 5.6.</Where><Where from-model="sonnet-5-6" label="Claude Sonnet 5.6">Pemeriksaan ini juga mencakup blok thinking dari sebelum peralihan.</Where> Jika pemeriksaan akan gagal, selesaikan percakapan pada model Anda saat ini tanpa perubahan dari panduan ini, atau minta API membuang blok yang gagal.

Untuk membuangnya, ubah setiap permintaan yang tersisa dalam percakapan. Kirim header `anthropic-beta: thinking-binding-controls-2026-08-01`, dan tambahkan `block_binding` ke field `thinking`, di samping pengaturan `display` apa pun:

```json
{
  "thinking": {
    "type": "adaptive",
    "block_binding": { "prefix_mismatch_behavior": "drop_block" }
  }
}
```

Permintaan kemudian berhasil tanpa penalaran dalam blok-blok tersebut. Perlakukan `"drop_block"` sebagai solusi sementara, karena [membuang blok dapat menaikkan token output](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation#drop-block-cost).

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

### Penggunaan alat yang dipaksakan tidak didukung

Tipe `tool_choice` (java, php: `toolChoice`; csharp, go: `ToolChoice`) `any` dan `tool` mengembalikan error 400, termasuk pada endpoint penghitungan token:

```text wrap
tool_choice: type "tool" and "any" are not supported for this model.
```

Gunakan `auto` dengan [penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use) atau [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs), dan sebutkan di prompt kapan alat tersebut berlaku. Model mungkin tidak memanggil alat, jadi tangani respons yang tidak memiliki blok `tool_use`.

Sebelumnya, pada model seperti Claude Opus 5:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5",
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
  model: claude-opus-5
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
      content: What is the weather in Paris?
  YAML
  ```

  ```python Python
  client.messages.create(
      model="claude-opus-5",
      max_tokens=1024,
      tools=tools,
      tool_choice={"type": "tool", "name": "get_weather"},
      messages=[{"role": "user", "content": "What is the weather in Paris?"}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-opus-5",
    max_tokens: 1024,
    tools,
    tool_choice: { type: "tool", name: "get_weather" },
    messages: [{ role: "user", content: "What is the weather in Paris?" }]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5,
      MaxTokens = 1024,
      Tools = [.. tools],
      ToolChoice = new ToolChoiceTool { Name = "get_weather" },
      Messages = [new UserMessageParam { Content = "What is the weather in Paris?" }],
  });
  ```

  ```go Go
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:      anthropic.ModelClaudeOpus5,
  	MaxTokens:  1024,
  	Tools:      tools,
  	ToolChoice: anthropic.ToolChoiceParamOfTool("get_weather"),
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("What is the weather in Paris?")),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5)
      .maxTokens(1024L)
      .tools(tools)
      .toolChoice(ToolChoiceTool.of("get_weather"))
      .addUserMessage("What is the weather in Paris?")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_OPUS_5,
      maxTokens: 1024,
      tools: $tools,
      toolChoice: ToolChoiceTool::with(name: 'get_weather'),
      messages: [['role' => 'user', 'content' => 'What is the weather in Paris?']],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5,
    max_tokens: 1024,
    tools: tools,
    tool_choice: Anthropic::ToolChoiceTool.new(name: "get_weather"),
    messages: [{ role: "user", content: "What is the weather in Paris?" }]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5)
      .max_tokens(1024)
      .tools(tools)
      .tool_choice(ToolChoice::tool("get_weather"))
      .messages([MessageParam::user("What is the weather in Paris?")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

Sesudahnya, pada Claude Opus 5.6:

<CodeGroup>
  ```bash cURL
  # aktifkan penggunaan alat yang ketat (strict)
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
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
  model: claude-opus-5-6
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
      # aktifkan penggunaan alat secara ketat (strict)
      strict: true
  tool_choice:
    type: auto
  messages:
    - role: user
      content: What is the weather in Paris? Use the get_weather tool.
  YAML
  ```

  ```python Python
  client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      # aktifkan penggunaan alat yang ketat (strict)
      tools=[{**tool, "strict": True} for tool in tools],
      tool_choice={"type": "auto"},
      messages=[
          {
              "role": "user",
              "content": "What is the weather in Paris? Use the get_weather tool.",
          }
      ],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    // aktifkan penggunaan alat yang ketat (strict)
    tools: tools.map((tool) => ({ ...tool, strict: true })),
    tool_choice: { type: "auto" },
    messages: [
      {
        role: "user",
        content: "What is the weather in Paris? Use the get_weather tool."
      }
    ]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      // aktifkan penggunaan alat yang ketat (strict)
      Tools = [.. tools.Select(tool => tool with { Strict = true })],
      ToolChoice = new ToolChoiceAuto(),
      Messages =
      [
          new UserMessageParam { Content = "What is the weather in Paris? Use the get_weather tool." },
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
  	Model:      anthropic.ModelClaudeOpus5_6,
  	MaxTokens:  1024,
  	Tools:      strictTools,
  	ToolChoice: anthropic.ToolChoiceUnionParam{OfAuto: &anthropic.ToolChoiceAutoParam{}},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(
  			anthropic.NewTextBlock("What is the weather in Paris? Use the get_weather tool."),
  		),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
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
      .addUserMessage("What is the weather in Paris? Use the get_weather tool.")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 1024,
      // aktifkan penggunaan alat yang ketat
      tools: array_map(fn (Tool $tool) => $tool->withStrict(true), $tools),
      toolChoice: ToolChoiceAuto::with(),
      messages: [
          [
              'role' => 'user',
              'content' => 'What is the weather in Paris? Use the get_weather tool.',
          ],
      ],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    # aktifkan penggunaan alat yang ketat (strict)
    tools: tools.map { |tool| tool.merge(strict: true) },
    tool_choice: Anthropic::ToolChoiceAuto.new,
    messages: [
      { role: "user", content: "What is the weather in Paris? Use the get_weather tool." }
    ]
  )
  ```

  ```rust Rust
  let question = MessageParam::user("What is the weather in Paris? Use the get_weather tool.");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      // aktifkan penggunaan alat ketat
      .tools(tools.map(|tool| tool.strict(true)))
      .tool_choice(ToolChoice::auto())
      .messages([question])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

Contoh ini membuat setiap alat menjadi strict. Dalam kode Anda, tambahkan `strict: true` hanya pada alat kustom yang `input_schema` (java, php: `inputSchema`; csharp, go: `InputSchema`)-nya sesuai dengan [batasan JSON Schema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#json-schema-limitations). Misalnya, setiap objek harus menetapkan `additionalProperties: false`. Dengan alat strict, [tangani juga output yang tidak sesuai skema Anda](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#schema-checks) dan [hapus kata kunci skema nonstandar](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#schema-keywords).

</Where>

<Where from-model="opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

### Parameter sampling mengembalikan error

Mengirim `temperature`, `top_p`, atau `top_k` [dapat mengembalikan error 400](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#sampling-parameters), bahkan pada nilai default. Hilangkan parameter tersebut, dan gunakan prompting untuk mengarahkan perilaku model.

</Where>

<Where from-model="opus-4-5 opus-4-1" label="Claude Opus 4.5 or Claude Opus 4.1">

### Prefill mengembalikan error

Permintaan yang diakhiri dengan giliran asisten yang di-prefill mengembalikan error 400. Gunakan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) atau instruksi prompt sistem sebagai gantinya.

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

### Output terstruktur dapat berhenti tanpa memenuhi skema Anda

Dengan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) atau [penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use), Claude Opus 5.6 dapat [gagal memenuhi skema Anda](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#schema-checks). Respons kemudian berakhir dengan output yang hilang atau belum selesai.

Pindah ke [versi terbaru SDK Anda](https://platform.claude.com/docs/id/cli-sdks-libraries/overview#latest-versions), dan perbarui kode yang membaca respons:

* **Periksa alasan berhenti terlebih dahulu:** Gunakan output JSON hanya pada `end_turn`, dan jalankan pemanggilan alat hanya pada `tool_use`.
* **Tangani `schema_enforcement_failed`:** Alasan berhenti ini datang dengan status 200. Buang [output yang tidak valid](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/output-that-never-matches), dan coba ulang dalam jumlah terbatas. Amazon Bedrock justru melaporkan kegagalan sebagai error 400 atau, pada stream, sebagai event `error`.
* **Baca output JSON dari blok `text` terakhir:** Blok sebelumnya dapat berisi JSON yang belum selesai.
* **Baca nilai berdasarkan kunci:** Field opsional, dan semua field input alat strict, dapat datang dalam urutan apa pun.
* **Tangkap error parsing:** Di Python dan TypeScript, `client.messages.parse()` dapat memunculkan error JSON.

Kemudian, perbarui permintaan Anda:

* **Antisipasi nilai yang hilang:** Jika skema mewajibkan nilai yang tidak ada dalam teks sumber Anda, model dapat mengarang nilai atau gagal memenuhi skema. Percobaan ulang jarang membantu, jadi jadikan field tersebut opsional atau izinkan `null`. Jika prompt Anda meminta `null`, skema harus mengizinkannya.
* **Sisakan ruang di `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`):** Respons dapat menggunakan lebih banyak token output daripada yang dikembalikannya. Sediakan sekitar dua kali lipat output yang Anda harapkan, termasuk thinking.
* **Coba ulang error 429 dan 529:** API dapat mengembalikannya saat [mengompilasi skema output JSON](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/later-models#schema-compilation).

Jika Anda melakukan streaming, lakukan dua perubahan lagi:

* **Naikkan idle timeout yang pendek:** Output tiba dalam potongan yang lebih besar, dengan jeda hingga 30 detik antar-event.
* **Buang pemanggilan alat yang belum selesai:** Jika suatu pemanggilan tidak memiliki event `content_block_stop`, jangan jalankan atau kirim kembali. Stream tersebut dapat berakhir dengan event `error`.

### Sebagian besar kata kunci skema nonstandar mengembalikan error

Dengan output terstruktur atau penggunaan alat ketat, sebagian besar [kata kunci yang bukan bagian dari JSON Schema](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#schema-keywords) mengembalikan error 400. Hapus kata kunci tersebut, dan ganti `nullable` dengan `anyOf` yang mencantumkan skema asli dan `{"type": "null"}`. Mengubah skema alat [dihitung sebagai editan](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#keep-earlier-turns-unchanged), jadi lakukan di percakapan baru jika memungkinkan.

[Batasan JSON Schema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#json-schema-limitations) lainnya tetap berlaku, tetapi [batas kompleksitas](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#explicit-limits) lebih tinggi dibandingkan pada Claude 5.5 dan model sebelumnya. Sebuah permintaan dapat memiliki 256 alat strict alih-alih 20, dan batas pada parameter opsional dan bertipe union tidak berlaku.

</Where>

<Where from-model="opus-4-5 opus-4-1" label="Claude Opus 4.5 or Claude Opus 4.1">

### Parameter `output_format` dapat mengembalikan error

Parameter `output_format` untuk output terstruktur sudah usang. Pindahkan nilainya ke `output_config.format` (ruby: `output_config.format_`; java, php: `outputConfig.format`; csharp, go: `OutputConfig.Format`). Apakah parameter usang tersebut gagal bergantung pada cara Anda mengirimkannya:

* **Di badan permintaan:** API mengembalikan error 400 kecuali Anda menambahkan header beta `structured-outputs-2025-11-13`.
* **Sebagai dictionary skema di Python SDK (v1.0 dan yang lebih baru):** SDK memunculkan `TypeError`.
* **Sebagai model Pydantic yang diteruskan ke `parse()` atau `stream()`:** Berfungsi tanpa perubahan dan tanpa header beta, karena SDK mengirimkannya sebagai `output_config`.

</Where>

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

### Penggunaan komputer memerlukan toolset

Claude Opus 5.6 mendukung [penggunaan komputer](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool) melalui toolset `computer_toolset_20260801`. Versi sebelumnya, seperti `computer_20251124` atau `computer_20250124`, mengembalikan error 400. Di Claude API, pesannya dimulai dengan `'claude-opus-5-6' does not support tool types:` dan menyebutkan tipe yang ditolak.

Untuk beralih ke toolset:

1. Hapus header beta versi sebelumnya, dan kirim entri `computer_toolset_20260801` tanpa `name` (csharp, go: `Name`) atau dimensi tampilan. Contoh berikut menunjukkan langkah ini di Claude API.
2. Dalam loop agen Anda, tangani setiap blok `tool_use` dalam satu giliran, karena Claude dapat mengirim beberapa aksi sekaligus.
3. Baca aksi dari `name` (csharp, go: `Name`) setiap blok, bukan dari `input.action`.
4. Kirim ulang `toolset_name` (java, php: `toolsetName`; csharp, go: `ToolsetName`) setiap blok pada hasil yang sesuai.
5. Lakukan perubahan yang tersisa di [Migrasi dari `computer_20251124`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool#migrate-from-computer-20251124).

Sebelumnya, pada model seperti Claude Opus 5:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: computer-use-2025-11-24" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5",
      "max_tokens": 4096,
      "tools": [{
        "type": "computer_20251124",
        "name": "computer",
        "display_width_px": 1024,
        "display_height_px": 768
      }],
      "messages": [{"role": "user", "content": "Open the display settings."}]
    }'
  ```

  ```bash CLI
  ant beta:messages create --beta computer-use-2025-11-24 <<'YAML'
  model: claude-opus-5
  max_tokens: 4096
  tools:
    - type: computer_20251124
      name: computer
      display_width_px: 1024
      display_height_px: 768
  messages:
    - role: user
      content: Open the display settings.
  YAML
  ```

  ```python Python
  client.beta.messages.create(
      model="claude-opus-5",
      max_tokens=4096,
      betas=["computer-use-2025-11-24"],
      tools=[
          {
              "type": "computer_20251124",
              "name": "computer",
              "display_width_px": 1024,
              "display_height_px": 768,
          }
      ],
      messages=[{"role": "user", "content": "Open the display settings."}],
  )
  ```

  ```typescript TypeScript
  await client.beta.messages.create({
    model: "claude-opus-5",
    max_tokens: 4096,
    betas: ["computer-use-2025-11-24"],
    tools: [
      {
        type: "computer_20251124",
        name: "computer",
        display_width_px: 1024,
        display_height_px: 768
      }
    ],
    messages: [{ role: "user", content: "Open the display settings." }]
  });
  ```

  ```csharp C#
  await client.Beta.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5,
      MaxTokens = 4096,
      Betas = [AnthropicBeta.ComputerUse2025_11_24],
      Tools =
      [
          new BetaToolComputerUse20251124
          {
              DisplayWidthPx = 1024,
              DisplayHeightPx = 768,
          },
      ],
      Messages = [new BetaUserMessageParam { Content = "Open the display settings." }],
  });
  ```

  ```go Go
  client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5,
  	MaxTokens: 4096,
  	Betas:     []anthropic.AnthropicBeta{anthropic.AnthropicBetaComputerUse2025_11_24},
  	Tools: []anthropic.BetaToolUnionParam{
  		{OfComputerUseTool20251124: &anthropic.BetaToolComputerUse20251124Param{
  			DisplayWidthPx:  1024,
  			DisplayHeightPx: 768,
  		}},
  	},
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Open the display settings.")),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5)
      .maxTokens(4096L)
      .addBeta(AnthropicBeta.COMPUTER_USE_2025_11_24)
      .addTool(BetaToolComputerUse20251124.builder()
          .displayWidthPx(1024L)
          .displayHeightPx(768L)
          .build())
      .addUserMessage("Open the display settings.")
      .build();

  client.beta().messages().create(params);
  ```

  ```php PHP
  $client->beta->messages->create(
      model: Model::CLAUDE_OPUS_5,
      maxTokens: 4096,
      betas: [AnthropicBeta::COMPUTER_USE_2025_11_24],
      tools: [
          BetaToolComputerUse20251124::with(
              displayWidthPx: 1024,
              displayHeightPx: 768,
          ),
      ],
      messages: [['role' => 'user', 'content' => 'Open the display settings.']],
  );
  ```

  ```ruby Ruby
  client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5,
    max_tokens: 4096,
    betas: [Anthropic::AnthropicBeta::COMPUTER_USE_2025_11_24],
    tools: [
      Anthropic::Beta::BetaToolComputerUse20251124.new(
        name: :computer,
        display_width_px: 1024,
        display_height_px: 768
      )
    ],
    messages: [{ role: "user", content: "Open the display settings." }]
  )
  ```

  ```rust Rust
  let computer = BetaToolComputerUse20251124::builder()
      .display_width_px(1024)
      .display_height_px(768)
      .build();
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5)
      .max_tokens(4096)
      .add_beta(AnthropicBeta::ComputerUse2025_11_24)
      .add_tool(computer)
      .messages([BetaMessageParam::user("Open the display settings.")])
      .build();
  client.beta().messages().create(params).await?;
  ```
</CodeGroup>

Sesudahnya, pada Claude Opus 5.6:

<CodeGroup>
  ```bash cURL
  # tanpa header beta; entri toolset tidak menerima nama atau ukuran tampilan
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 4096,
      "tools": [{"type": "computer_toolset_20260801"}],
      "messages": [{"role": "user", "content": "Open the display settings."}]
    }'
  ```

  ```bash CLI
  # tanpa header beta; entri toolset tidak menerima name maupun ukuran tampilan
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 4096 \
    --tool '{type: computer_toolset_20260801}' \
    --message '{role: user, content: "Open the display settings."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-opus-5-6",
      max_tokens=4096,
      # tanpa header beta; entri toolset tidak menerima nama atau ukuran tampilan
      tools=[{"type": "computer_toolset_20260801"}],
      messages=[{"role": "user", "content": "Open the display settings."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 4096,
    // tanpa header beta; entri toolset tidak menerima nama atau ukuran tampilan
    tools: [{ type: "computer_toolset_20260801" }],
    messages: [{ role: "user", content: "Open the display settings." }]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 4096,
      // tanpa header beta; entri toolset tidak menerima nama atau ukuran tampilan
      Tools = [new ComputerToolset20260801()],
      Messages = [new UserMessageParam { Content = "Open the display settings." }],
  });
  ```

  ```go Go
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 4096,
  	// tanpa header beta; entri toolset tidak menerima nama atau ukuran tampilan
  	Tools: []anthropic.ToolUnionParam{
  		{OfComputerToolset20260801: &anthropic.ComputerToolset20260801Param{}},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Open the display settings.")),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(4096L)
      // tanpa header beta; entri toolset tidak menerima nama atau ukuran tampilan
      .addTool(ComputerToolset20260801.builder().build())
      .addUserMessage("Open the display settings.")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 4096,
      // tanpa header beta; entri toolset tidak menerima nama atau ukuran tampilan
      tools: [ComputerToolset20260801::with()],
      messages: [['role' => 'user', 'content' => 'Open the display settings.']],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 4096,
    # tanpa header beta; entri toolset tidak menerima nama atau ukuran tampilan
    tools: [Anthropic::ComputerToolset20260801.new],
    messages: [{ role: "user", content: "Open the display settings." }]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(4096)
      // tanpa header beta; entri toolset tidak menerima nama atau ukuran tampilan
      .add_tool(ComputerToolset20260801::new())
      .messages([MessageParam::user("Open the display settings.")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

</Where>

<Where from-model="opus-5-5 sonnet-5-5" label="Claude Opus 5.5 or Claude Sonnet 5.5">

### Penggunaan komputer di Amazon Bedrock memerlukan toolset

Di Amazon Bedrock, Claude Opus 5.6 [menolak alat `computer_20251124`](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#computer-use-toolset) dengan error 400, meskipun model Anda saat ini menerimanya. Untuk [beralih ke toolset](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool#migrate-from-computer-20251124), deklarasikan `computer_toolset_20260801`, hapus header beta versi sebelumnya, dan perbarui loop agen Anda.

</Where>

<Where from-model="opus-4-1" label="Claude Opus 4.1">

### Versi alat yang lebih lama perlu diperbarui

Claude Opus 5.6 hanya menerima versi `text_editor_20250728` dari [alat editor teks](https://platform.claude.com/docs/id/agents-and-tools/tool-use/text-editor-tool). Deklarasikan dengan nama `str_replace_based_edit_tool`, dan hapus kode apa pun yang menggunakan perintah `undo_edit`:

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Di badan permintaan, ganti entri `tools` text editor dengan `{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}`.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Di badan permintaan, ganti entri `tools` text editor dengan `{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}`.
  </CodeGroupItem>

  ```python Python
  # Sebelum
  tools = [{"type": "text_editor_20250124", "name": "str_replace_editor"}]

  # Sesudah
  tools = [{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}]
  ```

  ```typescript TypeScript
  // Sebelum
  const legacyTools = [{ type: "text_editor_20250124", name: "str_replace_editor" }];

  // Sesudah
  const tools = [{ type: "text_editor_20250728", name: "str_replace_based_edit_tool" }];
  ```

  ```csharp C#
  var parameters = new MessageCreateParams
  {
      // Sebelum: {"type": "text_editor_20250124", "name": "str_replace_editor"}
      // Sesudah:
      Tools = [new ToolTextEditor20250728()],
      // ...
  };
  ```

  ```go Go
  params := anthropic.MessageNewParams{
  	// Sebelum: {"type": "text_editor_20250124", "name": "str_replace_editor"}
  	// Sesudah:
  	Tools: []anthropic.ToolUnionParam{
  		{OfTextEditor20250728: &anthropic.ToolTextEditor20250728Param{}},
  	},
  	// ...
  }
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      // Sebelum: {"type": "text_editor_20250124", "name": "str_replace_editor"}
      // Sesudah:
      .addTool(ToolTextEditor20250728.builder().build())
      // ...
      .build();
  ```

  ```php PHP
  $message = $client->messages->create(
      // Sebelum: ['type' => 'text_editor_20250124', 'name' => 'str_replace_editor']
      // Sesudah:
      tools: [new ToolTextEditor20250728()],
      // ...
  );
  ```

  ```ruby Ruby
  # Sebelum
  legacy_tools = [{ type: "text_editor_20250124", name: "str_replace_editor" }]

  # Sesudah
  tools = [{ type: "text_editor_20250728", name: "str_replace_based_edit_tool" }]
  ```

  ```rust Rust
  // Sebelum
  let tools = [ToolTextEditor20250124::new()];

  // Sesudah
  let tools = [ToolTextEditor20250728::new()];
  ```
</CodeGroup>

Jika Anda menggunakan `code_execution_20250522`, pertimbangkan juga untuk [meningkatkan ke `code_execution_20260521`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool#upgrade-to-latest-tool-version).

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

### Beberapa nama server MCP mengembalikan error

Dengan [konektor MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector), Claude Opus 5.6 [menolak beberapa nama server](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#mcp-server-names), seperti `localhost:8080`, yang mengandung titik dua. Nama pendek yang terdiri dari huruf ASCII, angka, tanda hubung, dan garis bawah, seperti `example-mcp`, tidak perlu diubah.

Untuk memeriksa nama lainnya, kirim permintaan uji. Jika gagal, error 400 memberikan aturan penamaannya. Untuk memperbaiki nama yang ditolak:

* **Di percakapan baru:** Ganti nama server di `mcp_servers` (java, php: `mcpServers`; csharp: `McpServers`; go: `MCPServers`) dan `tools` (csharp, go: `Tools`).
* **Di percakapan yang sedang berjalan:** Ganti juga namanya di `server_name` (java, php: `serverName`; csharp, go: `ServerName`) setiap blok `mcp_tool_use` yang Anda kirim kembali. Hal itu mengedit giliran sebelumnya, jadi Anda mungkin perlu [membuang blok yang gagal](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#drop-failing-blocks).

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-6" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.6">

### Permintaan mode cepat dapat mengembalikan error

Jika [mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) tidak tersedia untuk permintaan Claude Opus 5.6 Anda, [`speed: "fast"` mengembalikan error](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#fast-mode). Sebelum Anda beralih, [periksa di mana mode cepat tersedia](https://platform.claude.com/docs/id/build-with-claude/fast-mode#feature-availability). Claude Opus 5.6 memilikinya di Claude Models on Google Cloud (Anthropic managed) dan Claude Models on Google Cloud (Google managed).

<Where from-model="opus-5-5 opus-5" label="Claude Opus 5.5 or Claude Opus 5">

Jika mode cepat tidak tersedia, gunakan Claude Opus 5.5 atau pindahkan permintaan ke kecepatan standar:

</Where>

<Where from-model="opus-4-6" label="Claude Opus 4.6">

Kode Anda mungkin masih mengirim `speed: "fast"`, karena Claude Opus 4.6 dapat menerimanya dan berjalan pada kecepatan standar. [Di platform tempat Claude Opus 5.6 memiliki mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode#feature-availability), permintaan tersebut ditagih dengan harga premium. Untuk tetap pada kecepatan standar:

</Where>

* **Messages API:** Hapus `speed` (csharp, go: `Speed`), dan header beta `fast-mode-2026-02-01` jika Anda mengirimkannya.
* **Claude Managed Agents:** Hapus `speed` (csharp, go: `Speed`) dari objek `model` (csharp, go: `Model`) agen.

<Where from-model="opus-5-5" label="Claude Opus 5.5">

Sebelumnya, pada Claude Opus 5.5:

```json
{
  "model": "claude-opus-5-5",
  "max_tokens": 4096,
  "speed": "fast",
  "messages": [{ "role": "user", "content": "..." }]
}
```

Sesudahnya, pada Claude Opus 5.6 dengan kecepatan standar:

```json
{
  "model": "claude-opus-5-6",
  "max_tokens": 4096,
  "messages": [{ "role": "user", "content": "..." }]
}
```

Di Microsoft Foundry, deployment yang menetapkan kecepatan. Untuk kecepatan standar, gunakan deployment `claude-opus-5-6`. Untuk mode cepat, pertahankan deployment `claude-opus-5-5-fast` Anda.

</Where>

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Sonnet 5.5 or Claude Sonnet 5">

### Output batch yang diperpanjang tidak tersedia

Pada Claude Opus 5.6, permintaan batch dengan `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) [di atas 128.000 mengembalikan error](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#extended-batch-output), bahkan dengan header beta `output-300k-2026-03-24`. Pada model Anda saat ini, header tersebut [menaikkan batas menjadi 300.000](https://platform.claude.com/docs/id/build-with-claude/batch-processing#extended-output-beta). Minta 128.000 token atau kurang. Jika suatu workload memerlukan output yang lebih panjang dalam satu giliran, pertahankan pada model Anda saat ini.

</Where>

<Where from-model="opus-4-1" label="Claude Opus 4.1">

### Respons dapat berhenti pada batas jendela konteks

Respons yang memenuhi “context window” (jendela konteks) berhenti dengan `model_context_window_exceeded`. Tanpa header beta `model-context-window-exceeded-2025-08-26`, Claude Opus 4.1 mengembalikan error 400 ketika input Anda ditambah `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) melebihi jendela. Claude Opus 5.6 menerima permintaan jika inputnya muat, jadi tangani alasan berhenti ini:

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Alur kerja ini memerlukan lebih banyak logika daripada satu perintah shell. Gunakan Anthropic SDK untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Alur kerja ini memerlukan lebih banyak logika daripada satu perintah shell. Gunakan Anthropic SDK untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  response = client.messages.create(...)

  if response.stop_reason == "model_context_window_exceeded":
      # Tangani batas jendela konteks dengan tepat
      pass
  ```

  ```typescript TypeScript
  const response = await client.messages.create(/* ... */);

  if (response.stop_reason === "model_context_window_exceeded") {
    // Tangani batas jendela konteks dengan tepat
  }
  ```

  ```csharp C#
  var response = await client.Messages.Create(...);

  if (response.StopReason?.Raw() == "model_context_window_exceeded")
  {
      // Tangani batas jendela konteks dengan tepat
  }
  ```

  ```go Go
  response, _ := client.Messages.New(ctx, params) // your existing request

  if response.StopReason == "model_context_window_exceeded" {
  	// Tangani batas jendela konteks dengan tepat
  }
  ```

  ```java Java
  Message response = client.messages().create(...);

  StopReason reason = response.stopReason().orElse(StopReason.END_TURN);
  if (reason.equals(StopReason.of("model_context_window_exceeded"))) {
      // Tangani batas jendela konteks dengan tepat
  }
  ```

  ```php PHP
  $response = $client->messages->create(...);

  if ($response->stopReason === 'model_context_window_exceeded') {
      // Tangani batas jendela konteks dengan tepat
  }
  ```

  ```ruby Ruby
  response = client.messages.create(...)

  if response.stop_reason == :model_context_window_exceeded
    # Tangani batas jendela konteks dengan tepat
  end
  ```

  ```rust Rust
  let response = client.messages().create(params).await?; // your existing request

  if response.stop_reason == Some(StopReason::ModelContextWindowExceeded) {
      // Tangani batas jendela konteks dengan tepat
  }
  ```
</CodeGroup>

</Where>

## Perubahan lainnya

Perubahan ini dapat memengaruhi aplikasi Anda bahkan ketika setiap permintaan berhasil:

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 sonnet-5-5 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Sonnet 5.5 or Claude Sonnet 5">

* **Effort default:** Default turun dari `high` ke `medium`, sehingga permintaan yang menghilangkan [effort](https://platform.claude.com/docs/id/build-with-claude/effort) berjalan satu tingkat lebih rendah. Atur `output_config.effort` (java, php: `outputConfig.effort`; csharp, go: `OutputConfig.Effort`) ke `high` untuk mempertahankan tingkat Anda saat ini. Anda juga dapat [menguji beberapa tingkat](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#recommended-changes-from-claude-opus-5-5).

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

* **Ringkasan thinking:** Setiap ringkasan [tiba hanya setelah penalaran selesai](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream). Jika antarmuka Anda melakukan streaming ringkasan, [tampilkan progres dengan cara lain](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#showing-progress) atau ganti ringkasan dengan [judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/titles), yang masih dalam beta. Jika Anda menggunakan LiteLLM atau klien yang menunggu teks, [naikkan timeout Anda](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#avoiding-timeouts).

</Where>

* **Peralihan model:** Saat percakapan [berganti model](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#switching-models), tetap kirimkan riwayat lengkapnya. API membuang blok thinking apa pun yang tidak dapat dibaca model, dan tidak menagihnya.

  * **Ke Claude Opus 5.6:** Penalaran terbawa dari Claude Opus 5.5, Claude Sonnet 5.6, Claude Haiku 5.5, dan model sebelumnya dalam kelas-kelas tersebut. Di antara model Claude Fable dan Claude Mythos, penalaran hanya terbawa dari Claude Fable 5.2 dan Claude Mythos 5.2.
  * **Dari Claude Opus 5.6:** Penalarannya tidak terbawa ke model lain mana pun, bahkan dalam rollback atau fallback penolakan. Jika Anda beralih kembali, model membaca blok miliknya sendiri lagi.

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

* **Akun:** Blok thinking Claude Opus 5.6 [hanya berfungsi di akun yang menghasilkannya](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#account-bound-thinking) atau akun yang tertaut, dan API membuangnya di tempat lain. Jika Anda menggunakan beberapa akun (organisasi, di Claude API), putar ulang setiap percakapan yang tersimpan melalui akun aslinya. Untuk memindahkan percakapan antarorganisasi Anda sendiri, tanyakan kepada tim akun Anda tentang menautkannya.

</Where>

* **Compaction (beta):** Claude Opus 5.6 menulis ringkasan [compaction](https://platform.claude.com/docs/id/build-with-claude/compaction) yang panjang, sehingga `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) yang rendah dapat membuat ringkasan terpotong atau hilang. Pada permintaan yang dapat melakukan compaction, atur batasnya minimal 16.000. Pada effort `xhigh` atau `max`, atur minimal 64.000.

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

* **Pengeditan konteks (beta):** Claude 5.5 dan model sebelumnya mendapatkan peringatan sebelum [pengeditan konteks](https://platform.claude.com/docs/id/build-with-claude/context-editing) menghapus hasil alat, sedangkan Claude Opus 5.6 tidak. Pastikan agen Anda menyimpan hasil yang dibutuhkannya tepat waktu, misalnya dengan [alat memori](https://platform.claude.com/docs/id/agents-and-tools/tool-use/memory-tool). Jika tidak, cantumkan alat yang mengembalikan hasil tersebut dalam [opsi `exclude_tools`](https://platform.claude.com/docs/id/build-with-claude/context-editing#configuration-options-for-tool-result-clearing).

</Where>

* **Pesan sistem:** Dalam pesan sistem tepat setelah hasil alat, model mungkin mengabaikan teks seperti keputusan atau catatan serah terima. [Awali dengan baris yang memperkenalkan teks tersebut](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#placement-after-tool-results).
* **Respons tanpa teks:** Jika model menjawab melalui alat, seperti alat yang mengirim pesan kepada pengguna, respons model terhadap hasil alat mungkin tidak memiliki blok `text`. Periksa bahwa blok tersebut ada sebelum Anda membacanya.
* **Batas laju:** Di Claude API, Claude Opus 5.6 berbagi [“rate limits” (batas laju)](https://platform.claude.com/docs/id/api/rate-limits#rate-limits) dengan Claude Opus 5.5, termasuk batas kustom apa pun. Model ini memiliki [“ramp limit” (batas ramp)](https://platform.claude.com/docs/id/api/rate-limits#ramp-limits) sendiri, jadi pindahkan lalu lintas besar secara bertahap.

<Where from-model="opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

### Perubahan dari rilis sebelumnya

<Where from-model="sonnet-5" label="Claude Sonnet 5">

[Prompt minimum yang dapat di-cache](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#cache-limitations) turun dari 1.024 token menjadi 512, sehingga prompt yang lebih pendek dapat di-cache tanpa perubahan kode.

</Where>

<Where from-model="opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

Claude Opus 5.6 juga menyertakan perubahan berikut dari model yang dirilis setelah model Anda:

</Where>

<Where from-model="opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* **Tokenizer:** Teks yang sama dapat memerlukan hingga sekitar 35 persen lebih banyak token. Tambahkan ruang cadangan pada `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`), pemicu compaction, dan estimasi biaya. Periksa estimasi sisi klien apa pun terhadap [penghitungan token](https://platform.claude.com/docs/id/build-with-claude/token-counting).

* **Gambar:** [Dukungan gambar resolusi tinggi](https://platform.claude.com/docs/id/build-with-claude/vision#high-resolution-image-support-on-claude-opus-4-7) bersifat otomatis. Batasnya naik dari 1.568 menjadi 2.576 piksel pada sisi panjang, dan dari 1.568 menjadi 4.784 token visual.

  * **Biaya:** Gambar beresolusi penuh dapat menggunakan sekitar tiga kali lebih banyak token. Turunkan resolusinya jika Anda tidak memerlukan detail tambahan.
  * **Koordinat:** Jika kode Anda [menskalakan ulang koordinat titik atau bounding box](https://platform.claude.com/docs/id/build-with-claude/vision-coordinates#rescale-coordinates-when-you-cannot-pre-resize), gunakan batas yang lebih tinggi. Batas yang lebih rendah dapat menghasilkan koordinat yang salah.

* **Pembaruan progres:** Claude Opus 5.6 menulis pembaruannya sendiri selama tugas agentik yang panjang. Jika Anda memaksakan pesan status sesuai jadwal, seperti setelah setiap tiga pemanggilan alat, [minta pembaruan progres melalui prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#user-facing-progress-updates) sebagai gantinya.

</Where>

<Where from-model="opus-4-5 opus-4-1" label="Claude Opus 4.5 or Claude Opus 4.1">

* **Input alat:** Model mungkin melakukan escape pada karakter Unicode atau garis miring dengan cara berbeda, jadi baca `input` (csharp, go: `Input`) pemanggilan alat dengan parser JSON standar. <Where from-model="opus-4-1" label="Claude Opus 4.1">Parameter string juga mempertahankan baris baru di awal dan akhir, jadi periksa alat apa pun yang mencocokkan string secara persis.</Where>
* **Jendela konteks:** [Jendela konteks](https://platform.claude.com/docs/id/build-with-claude/context-windows) bertambah dari 200k menjadi 1M token, tanpa header beta.

</Where>

<Where from-model="opus-4-1" label="Claude Opus 4.1">

* **Thinking sebelumnya:** Blok thinking dari giliran sebelumnya [tetap berada dalam konteks](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/context-and-caching#blocks-kept-by-model) dan dihitung sebagai token input. Claude Opus 4.1 menghapusnya.

</Where>

<Where from-model="opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* **Priority Tier:** Claude Opus 5.6 tidak mendukung [Priority Tier](https://platform.claude.com/docs/id/api/service-tiers#supported-models). Jika organisasi Anda memiliki komitmen, rencanakan kapasitas secara terpisah.
* **Caching prompt:** [Prompt minimum yang dapat di-cache](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#cache-limitations) turun menjadi 512 token, sehingga prompt yang lebih pendek dapat di-cache tanpa perubahan kode.

</Where>

<Where from-model="opus-4-7 opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* **Penggunaan browser:** Claude Opus 5.6 mendukung [alat penggunaan browser](https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-tool) untuk tugas di dalam halaman web.

</Where>

</Where>

### Penolakan dan fallback

Pengklasifikasi keamanan Claude Opus 5.6 dapat menolak permintaan. Respons kemudian memiliki `stop_reason: "refusal"`, dan `stop_details.category` (java, php: `stopDetails.category`; csharp, go: `StopDetails.Category`) memberikan [kategori penolakan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories). <Where from-model="opus-5-5" label="Claude Opus 5.5">Kode yang sudah membaca penolakan tidak perlu diubah.</Where> <Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">Kategorinya berbeda dari milik Claude Sonnet 5.5, jadi jika kode Anda bercabang berdasarkan kategori tersebut, tambahkan `cryptanalysis` dan tinjau sisanya.</Where> <Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">Contoh berikut [memeriksa penolakan](https://platform.claude.com/docs/id/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals):</Where>

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Alur kerja ini memerlukan lebih banyak logika daripada satu perintah shell. Gunakan Anthropic SDK untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Alur kerja ini memerlukan lebih banyak logika daripada satu perintah shell. Gunakan Anthropic SDK untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  response = client.messages.create(...)

  if response.stop_reason == "refusal":
      # Tangani penolakan dengan tepat
      pass
  ```

  ```typescript TypeScript
  const response = await client.messages.create(/* ... */);

  if (response.stop_reason === "refusal") {
    // Tangani penolakan dengan tepat
  }
  ```

  ```csharp C#
  var response = await client.Messages.Create(...);

  if (response.StopReason?.Value() == StopReason.Refusal)
  {
      // Tangani penolakan dengan tepat
  }
  ```

  ```go Go
  response, _ := client.Messages.New(ctx, params) // your existing request

  if response.StopReason == anthropic.StopReasonRefusal {
  	// Tangani penolakan dengan tepat
  }
  ```

  ```java Java
  Message response = client.messages().create(...);

  StopReason reason = response.stopReason().orElse(StopReason.END_TURN);
  if (reason.equals(StopReason.REFUSAL)) {
      // Tangani penolakan dengan tepat
  }
  ```

  ```php PHP
  $response = $client->messages->create(...);

  if ($response->stopReason === 'refusal') {
      // Tangani penolakan dengan tepat
  }
  ```

  ```ruby Ruby
  response = client.messages.create(...)

  if response.stop_reason == :refusal
    # Tangani penolakan dengan tepat
  end
  ```

  ```rust Rust
  let response = client.messages().create(params).await?; // your existing request

  if response.stop_reason == Some(StopReason::Refusal) {
      // Tangani penolakan dengan tepat
  }
  ```
</CodeGroup>

</Where>

Anda dapat mencoba ulang permintaan yang ditolak pada model lain. Model fallback yang diizinkan untuk Claude Opus 5.6 adalah `claude-opus-5-5`, `claude-opus-5`, dan `claude-opus-4-8`. Pilih salah satu [pendekatan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#picking-a-fallback-approach) berikut:

* **[Fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback) (beta):** Pada [platform yang didukung](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback#feature-availability), kirim header beta `server-side-fallback-2026-07-01`. Atur `fallbacks` (csharp, go: `Fallbacks`) ke [daftar model yang diizinkan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback#name-your-own-fallback-models) atau ke `"default"`.

  * Dengan `"default"`, [kategori penolakan menentukan modelnya](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/requests#default-routing). Jika kategori tersebut tidak memiliki model default, penolakan tetap berlaku.
  * Penolakan `general_harms` atau `reasoning_extraction` tetap berlaku meskipun Anda menyebutkan model fallback. Untuk `reasoning_extraction`, [ubah prompt](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction) sebagai gantinya.

* **Fallback sisi klien:** Gunakan [middleware SDK](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback) atau [percobaan ulang Anda sendiri](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model). [Kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) (beta) berlaku untuk model yang diizinkan.

<Where from-model="opus-5-5" label="Claude Opus 5.5">Dalam pengembangan LLM serta dalam [riset kriptografi dan matematika](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#math-research-refusals), Claude Opus 5.6 dapat menolak lebih banyak permintaan dibandingkan Claude Opus 5.5. Model ini juga mungkin menolak beberapa permintaan biologi yang dijawab Claude Opus 5.5.</Where> <Where from-model="opus-5" label="Claude Opus 5">Pengklasifikasi Claude Opus 5.6 mencakup lebih banyak kategori dibandingkan milik Claude Opus 5.</Where> <Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">Claude Opus 5.6 dapat menolak lebih banyak permintaan biologi dibandingkan Claude Sonnet 5.5.</Where> Antisipasi [penolakan safeguard](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#safeguard-refusals) jika Anda bekerja di bidang-bidang berikut:

* **Riset biologi:** Penolakan memiliki kategori `bio`. Jika penolakan ini memengaruhi pekerjaan ilmu hayati organisasi Anda, ajukan permohonan ke [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program).
* **Pengembangan LLM:** Penolakan memiliki kategori `frontier_llm`. Untuk latar belakang, lihat [tulisan Anthropic tentang safeguard riset AI](https://www.anthropic.com/news/expanding-safeguards-ai-research).
* **Riset kriptografi dan matematika terkait:** Penolakan memiliki kategori `cryptanalysis`.
* **Keamanan siber:** Jika pekerjaan keamanan yang sah mendapatkan penolakan `cyber`, ajukan permohonan ke [Cyber Verification Program](https://support.claude.com/en/articles/14604842-real-time-cyber-safeguards-on-claude-opus-and-sonnet). Program ini tidak mencabut penolakan kriptografi.

## Perubahan yang direkomendasikan

Untuk menyesuaikan aplikasi Anda dengan Claude Opus 5.6, lakukan perubahan berikut:

* **Uji beberapa tingkat effort:** Satu tingkat tidak berarti jumlah thinking yang sama pada setiap model. Mulailah dari `medium`, dan [bandingkan kualitas, biaya, dan latensi](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#calibrate-effort) pada tugas Anda sendiri.
* **Tinjau kembali `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`):** Thinking dihitung dalam batas ini, sehingga batas yang rendah dapat memotong giliran yang panjang. Mulailah dari 128.000 untuk coding agentik atau 64.000 untuk pekerjaan lain pada effort `xhigh` atau `max`. Pada batas tersebut, [lakukan streaming respons](https://platform.claude.com/docs/id/api/errors#long-requests).
* **Periksa loop alat Anda:** Claude Opus 5.6 [memanggil alat server dan alat klien bersamaan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/server-tools#mixing-server-tools-and-client-tools-in-one-turn) lebih sering dibandingkan Claude Opus 5.5. Balas respons tersebut hanya dengan blok `tool_result`, atau permintaan akan mengembalikan error 400.
* **Tinjau prompt Anda:** Dibandingkan dengan Claude Opus 5.5, model menulis lebih ringkas dan dapat membaca lebih banyak pada tugas riset. Model juga dapat mulai memanggil alat sebelum menyatakan rencana. [Estimasi waktu](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#time-estimates)-nya biasanya mengasumsikan bahwa model yang mengerjakan pekerjaan tersebut. Jika manusia yang akan mengerjakannya, sebutkan di prompt. Untuk mengarahkan perilaku ini, ikuti [Menulis prompt untuk Claude Opus 5.6](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6). <Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">Periksa juga instruksi apa pun yang disesuaikan untuk model Anda saat ini terhadap [Menulis prompt untuk Claude Opus 5.5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-5).</Where>

<Where from-model="opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* **Coba anggaran tugas:** [Anggaran tugas](https://platform.claude.com/docs/id/build-with-claude/task-budgets) (beta) memberi tahu model berapa banyak token yang dimilikinya untuk satu loop agentik penuh. Fitur ini memerlukan header beta `task-budgets-2026-03-13`.

</Where>

<Where from-model="opus-4-7 opus-4-6" label="Claude Opus 4.7 or Claude Opus 4.6">

* **Hapus header beta:** Claude Opus 5.6 melayani [jendela konteks](https://platform.claude.com/docs/id/build-with-claude/context-windows) penuhnya sebesar 1M token tanpa header beta, jadi hapus header apa pun yang Anda kirimkan untuk itu.

</Where>

<Where from-model="opus-4-5 opus-4-1" label="Claude Opus 4.5 or Claude Opus 4.1">

* **Hapus header beta:** Claude Opus 5.6 memerlukan lebih sedikit header, jadi perbarui permintaan Anda:

  * Hapus `interleaved-thinking-2025-05-14`. <Where from-model="opus-4-5" label="Claude Opus 4.5">Hapus juga `effort-2025-11-24`.</Where> <Where from-model="opus-4-1" label="Claude Opus 4.1">Hapus juga `token-efficient-tools-2025-02-19` dan `output-128k-2025-02-19`.</Where>
  * Ganti `fine-grained-tool-streaming-2025-05-14` dengan `eager_input_streaming: true` pada setiap alat yang ditentukan pengguna yang memerlukan fine-grained streaming.
  * Setelah permintaan tidak menggunakan fitur beta apa pun, kirimkan dengan metode Messages standar SDK.

</Where>

## Daftar periksa migrasi

Langkah-langkahnya berbeda tergantung model awal, jadi pilih model Anda di bawah **Migrasi dari**.

Jika suatu item mengubah `system` (ruby: `system_`; csharp, go: `System`) atau `tools` (csharp, go: `Tools`), terapkan di percakapan baru. Untuk menerapkannya di percakapan yang sedang berjalan, Anda mungkin perlu [membuang blok yang gagal](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#drop-failing-blocks).

<Where from-model="opus-5-5" label="Claude Opus 5.5">

Untuk bermigrasi ke Claude Opus 5.6, lakukan perubahan berikut:

</Where>

<Where from-model="opus-5" label="Claude Opus 5">

Untuk bermigrasi ke Claude Opus 5.6, lakukan perubahan berikut:

</Where>

<Where from-model="opus-4-8" label="Claude Opus 4.8">

Untuk bermigrasi ke Claude Opus 5.6, lakukan perubahan berikut:

</Where>

<Where from-model="opus-4-7" label="Claude Opus 4.7">

Untuk bermigrasi ke Claude Opus 5.6, lakukan perubahan berikut:

</Where>

<Where from-model="opus-4-6" label="Claude Opus 4.6">

Untuk bermigrasi ke Claude Opus 5.6, lakukan perubahan berikut:

</Where>

<Where from-model="opus-4-5" label="Claude Opus 4.5">

Untuk bermigrasi ke Claude Opus 5.6, lakukan perubahan berikut:

</Where>

<Where from-model="opus-4-1" label="Claude Opus 4.1">

Untuk bermigrasi ke Claude Opus 5.6, lakukan perubahan berikut:

</Where>

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

Untuk bermigrasi ke Claude Opus 5.6, lakukan perubahan berikut:

</Where>

<Where from-model="sonnet-5" label="Claude Sonnet 5">

Untuk bermigrasi ke Claude Opus 5.6, lakukan perubahan berikut:

</Where>

<Where from-model="sonnet-5-6" label="Claude Sonnet 5.6">

Untuk bermigrasi ke Claude Opus 5.6, lakukan perubahan berikut:

</Where>

* Pastikan platform Anda menyediakan Claude Opus 5.6. Kemudian, [perbarui ID model](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#use-the-claude-opus-5-6-model-id) dan SDK, framework, atau gateway apa pun yang perlu mengenalinya.
* [Periksa endpoint dan prefiks regional Anda](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#use-the-claude-opus-5-6-model-id) di Amazon Bedrock.
* [Buat deployment yang di-host di Anthropic](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#use-the-claude-opus-5-6-model-id) jika Anda menggunakan Microsoft Foundry.

<Where from-model="opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* [Gunakan endpoint global atau multi-region](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#use-the-claude-opus-5-6-model-id) jika Anda memanggil model melalui Claude Models on Google Cloud (Google managed).

</Where>

<Where from-model="opus-4-8 opus-4-7 opus-4-6 sonnet-5" label="Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Sonnet 5">

* [Gunakan advisor yang didukung](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#request-requirements) dengan alat advisor, dan antisipasi saran yang terenkripsi.

</Where>

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

* [Ganti model Sonnet apa pun](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#request-requirements) yang Anda tetapkan sebagai advisor atau fallback.

</Where>

<Where from-model="sonnet-5-6" label="Claude Sonnet 5.6">

* [Ganti model Sonnet apa pun](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#request-requirements) yang Anda tetapkan sebagai advisor atau fallback.

</Where>

* [Penuhi persyaratan retensi data](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#data-retention) jika Anda memiliki ZDR atau menggunakan platform cloud.

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

* [Hapus tipe thinking `disabled`](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#thinking-cant-be-disabled).

</Where>

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

* [Hapus tipe thinking `between_tools`](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#remove-between-tools).

</Where>

<Where from-model="opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* [Ganti anggaran thinking](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#choosing-an-effort-level) dengan tingkat effort.

</Where>

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

* [Tangani blok thinking](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#thinking-in-every-response) di setiap respons, dan anggarkan token-nya.
* [Minta ringkasan](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#text-between-tool-calls) dengan `display` (ruby: `display_`; csharp, go: `Display`) jika Anda menampilkan thinking atau teks di antara pemanggilan alat.

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

* [Pertahankan giliran sebelumnya tanpa perubahan](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#keep-earlier-turns-unchanged), dan kirim kembali setiap blok thinking.
* [Sematkan daftar alat MCP](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#keep-earlier-turns-unchanged) (beta) jika Anda menggunakan konektor MCP.

</Where>

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

* [Ganti penggunaan alat yang dipaksakan](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#forced-tool-use) dengan `auto`.

</Where>

<Where from-model="opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* [Hapus parameter sampling](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#opus-46-breaking-changes).

</Where>

<Where from-model="opus-4-5 opus-4-1" label="Claude Opus 4.5 or Claude Opus 4.1">

* [Hapus giliran asisten yang di-prefill](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#breaking-changes-from-claude-opus-45).

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

* [Tangani output yang tidak sesuai skema Anda](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#schema-checks) jika Anda menggunakan output terstruktur atau alat strict.
* [Hapus kata kunci skema nonstandar](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#schema-keywords), seperti `nullable`, dari skema output dan alat strict.

</Where>

<Where from-model="opus-4-5 opus-4-1" label="Claude Opus 4.5 or Claude Opus 4.1">

* [Ganti `output_format`](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#output-format) dengan `output_config.format` (ruby: `output_config.format_`; java, php: `outputConfig.format`; csharp, go: `OutputConfig.Format`).

</Where>

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

* [Pindahkan penggunaan komputer ke toolset](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#computer-use-toolset), dan perbarui loop agen Anda.

</Where>

<Where from-model="opus-5-5 sonnet-5-5" label="Claude Opus 5.5 or Claude Sonnet 5.5">

* [Ganti alat `computer_20251124`](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#computer-use-on-amazon-bedrock) dengan toolset di Amazon Bedrock.

</Where>

<Where from-model="opus-4-1" label="Claude Opus 4.1">

* [Perbarui alat editor teks](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#additional-breaking-changes) jika Anda menggunakan versi yang lebih lama.

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

* [Ganti nama server MCP apa pun](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#mcp-server-names) yang ditolak API.

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-6" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.6">

* [Periksa permintaan yang meminta mode cepat](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#fast-mode).

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Sonnet 5.5 or Claude Sonnet 5">

* [Batasi setiap permintaan batch](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#batch-output) hingga 128.000 token output.

</Where>

<Where from-model="opus-4-1" label="Claude Opus 4.1">

* [Tangani alasan berhenti `model_context_window_exceeded`](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#context-window-stop-reason).

</Where>

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 sonnet-5-5 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Sonnet 5.5 or Claude Sonnet 5">

* [Atur tingkat effort](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#recommended-changes) secara eksplisit.

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

* [Tampilkan progres dan hindari timeout](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#thinking-summaries) jika Anda melakukan streaming ringkasan, menggunakan LiteLLM, atau memiliki klien yang menunggu teks.

</Where>

* [Tetap kirimkan riwayat lengkap](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#switching-models) saat percakapan berganti model.

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

* [Pertahankan setiap percakapan di akun aslinya](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#replay-thinking-blocks-through-the-producing-account), atau akun yang tertaut, jika Anda menggunakan beberapa akun.

</Where>

* [Sisakan ruang untuk ringkasan yang panjang](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#compaction-max-tokens) jika Anda menggunakan compaction.

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

* [Pastikan agen Anda menyimpan hasil alat](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#context-editing-warning) jika menggunakan pengeditan konteks.

</Where>

* [Tambahkan baris pengantar](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#system-messages-after-tool-results) jika Anda mengirim keputusan atau catatan serah terima dalam pesan sistem setelah hasil alat.
* [Tangani respons tanpa teks](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#responses-with-no-text) jika model menjawab melalui alat.
* [Pindahkan lalu lintas besar secara bertahap](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#rate-limits) di Claude API.

<Where from-model="opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* [Antisipasi jumlah token yang lebih tinggi](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#token-counting) dalam batas dan estimasi Anda.
* [Periksa ulang biaya dan koordinat](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#image-limits) jika Anda mengirim gambar.
* [Ganti pesan status yang dipaksakan](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#behavior-changes) dengan pembaruan progres.

</Where>

<Where from-model="opus-4-5 opus-4-1" label="Claude Opus 4.5 or Claude Opus 4.1">

* [Periksa cara Anda membaca input alat](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#tool-parameter-quoting).

</Where>

<Where from-model="opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* [Rencanakan kapasitas tanpa Priority Tier](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#other-differences) jika Anda memiliki komitmen.

</Where>

* [Antisipasi penolakan](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#fallback-models), dan siapkan fallback.
* [Uji beberapa tingkat effort](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#recommended-changes-from-claude-opus-5-5).
* [Tinjau kembali batas token output Anda](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#recommended-changes-from-claude-opus-5-5).
* [Periksa loop alat Anda](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#recommended-changes-from-claude-opus-5-5) jika Anda menggunakan alat server dan alat klien.
* [Tinjau prompt Anda](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#recommended-changes-from-claude-opus-5-5).

<Where from-model="opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* [Coba anggaran tugas](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#recommended-changes-from-claude-opus-4-8) (beta) untuk pekerjaan agentik.

</Where>

<Where from-model="opus-4-7 opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* [Hapus header beta](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#recommended-changes-from-claude-opus-5-5) yang tidak diperlukan model.

</Where>

* Uji di lingkungan pengembangan sebelum Anda mengalihkan lalu lintas produksi.

## Selengkapnya tentang Claude Opus 5.6

<CardGroup cols={3}>
  <Card title="Claude Opus 5.6" icon="book" href="https://platform.claude.com/docs/id/models/opus-5-6/overview">
    ID model, batas, dan harga.
  </Card>

  <Card title="Yang baru di Claude Opus 5.6" icon="sparkle" href="https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6">
    Perubahan dari Claude Opus 5.5.
  </Card>

  <Card title="Menulis prompt untuk Claude Opus 5.6" icon="lightbulb" href="https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6">
    Apa yang perlu diubah dalam prompt Anda.
  </Card>
</CardGroup>
