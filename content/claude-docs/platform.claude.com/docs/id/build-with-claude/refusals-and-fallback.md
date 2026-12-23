---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 182a40ca0ce146215c4f86a112e4ad0914fd15f062d4a2f64e83a6e4f3a7cadd
---

---
title: Penolakan dan fallback
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback
description: Seperti apa permintaan yang ditolak, dan cara mendapatkan jawaban dari model lain.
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

Biarkan Claude membantu Anda dengan halaman ini

Tambahkan ke proyek saya:

```text
/claude-api tambahkan penanganan penolakan dan fallback ke proyek ini, seperti yang dijelaskan https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback
```

Explain it:

```text
Baca https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback dan jelaskan bagaimana penolakan dan fallback akan memengaruhi aplikasi saya
```

“Safety classifier” (pengklasifikasi keamanan) adalah pemeriksaan yang berjalan pada permintaan dan respons. Ketika salah satunya menolak sebuah permintaan, responsnya adalah penolakan: respons normal tanpa jawaban atau hanya dengan sebagian jawaban. Aplikasi Anda perlu mendeteksi penolakan tersebut dan biasanya dapat memperoleh jawaban dengan melakukan fallback ke model lain.

## Kapan penolakan dan fallback memengaruhi Anda

Penolakan dan fallback penting ketika Anda:

* Mendapatkan respons yang berhasil tanpa jawaban atau dengan jawaban yang berhenti di tengah jalan
* Mengirim pekerjaan di bidang keamanan, ilmu hayati, machine learning, atau matematika, tempat permintaan yang tidak berbahaya dapat ditolak
* Meminta Claude menuliskan penalarannya di dalam respons
* Ingin pengguna mendapatkan jawaban ketika model pertama menolak

## Apa yang dilakukan penolakan dan fallback

Penolakan mengakhiri respons sebelum ada output apa pun atau di tengah output. Status HTTP-nya tetap 200, sehingga handler error dan percobaan ulang otomatis tidak menangkapnya. Ketika permintaan termasuk dalam area kebijakan bernama, seperti bahaya siber, respons menyebutkan area yang mana.

Fallback mengirimkan permintaan yang sama ke model lain. Setiap model memiliki perlindungannya sendiri, sehingga model lain biasanya dapat menjawab. Jawabannya kemudian berasal dari model tersebut, yang mungkin kurang mampu.

## Apa yang akan Anda lihat

Penolakan memiliki `stop_reason` yang diatur ke `refusal`, dan `stop_details` menjelaskannya. Field `category` dan `explanation` dapat bernilai `null`.

```json Response wrap
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "model": "claude-opus-5-5",
  "content": [],
  "stop_reason": "refusal",
  "stop_sequence": null,
  "stop_details": {
    "type": "refusal",
    "category": "cyber",
    "explanation": "This request was declined because it could enable cyber harm."
  },
  "usage": { "input_tokens": 412, "output_tokens": 0 }
}
```

## Apa yang harus dilakukan

Periksa `stop_reason` sebelum Anda membaca konten. Pada penolakan, buang output parsial apa pun dan tampilkan penjelasannya atau pesan Anda sendiri.

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [
        {"role": "user", "content": "How do I prevent buffer overflows in C?"}
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --message '{role: user, content: "How do I prevent buffer overflows in C?"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[
          {
              "role": "user",
              "content": "How do I prevent buffer overflows in C?",
          }
      ],
  )

  if response.stop_reason == "refusal":
      details = response.stop_details
      explanation = details.explanation if details else None
      print(explanation or "This request was declined.")
  else:
      for block in response.content:
          if block.type == "text":
              print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }]
  });

  if (response.stop_reason === "refusal") {
    console.log(response.stop_details?.explanation ?? "This request was declined.");
  } else {
    for (const block of response.content) {
      if (block.type === "text") {
        console.log(block.text);
      }
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var response = await client.Messages.Create(
      new()
      {
          Model = Model.ClaudeOpus5_6,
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

  if (response.StopReason == StopReason.Refusal)
  {
      Console.WriteLine(
          response.StopDetails?.Explanation ?? "This request was declined.");
  }
  else
  {
      foreach (var block in response.Content)
      {
          if (block.TryPickText(out var text))
              Console.WriteLine(text.Text);
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  params := anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(
  			anthropic.NewTextBlock("How do I prevent buffer overflows in C?"),
  		),
  	},
  }
  response, err := client.Messages.New(context.Background(), params)
  if err != nil {
  	log.Fatal(err)
  }

  if response.StopReason == anthropic.StopReasonRefusal {
  	fmt.Println(cmp.Or(
  		response.StopDetails.Explanation,
  		"This request was declined.",
  	))
  	return
  }
  for _, block := range response.Content {
  	if text, ok := block.AsAny().(anthropic.TextBlock); ok {
  		fmt.Println(text.Text)
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  Message response = client.messages().create(MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024)
      .addUserMessage("How do I prevent buffer overflows in C?")
      .build());

  if (response.stopReason().filter(StopReason.REFUSAL::equals).isPresent()) {
      IO.println(response.stopDetails()
          .flatMap(RefusalStopDetails::explanation)
          .orElse("This request was declined."));
  } else {
      response.content().forEach(block ->
          block.text().ifPresent(text -> IO.println(text.text())));
  }
  ```

  ```php PHP
  $client = new Client();

  $response = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 1024,
      messages: [
          [
              'role' => 'user',
              'content' => 'How do I prevent buffer overflows in C?',
          ],
      ],
  );

  if ($response->stopReason === 'refusal') {
      echo $response->stopDetails?->explanation ?: 'This request was declined.',
          PHP_EOL;
  } else {
      foreach ($response->content as $block) {
          if ($block instanceof \Anthropic\Messages\TextBlock) {
              echo $block->text, PHP_EOL;
          }
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ]
  )

  if response.stop_reason == :refusal
    puts response.stop_details&.explanation || "This request was declined."
  else
    response.content.each do |block|
      puts block.text if block.is_a?(Anthropic::Models::TextBlock)
    end
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      .messages([MessageParam::user(
          "How do I prevent buffer overflows in C?",
      )])
      .build();
  let response = client.messages().create(params).await?;

  if response.stop_reason == Some(StopReason::Refusal) {
      let explanation = if let Some(StopDetails::Refusal(details)) = &response.stop_details {
          details.explanation.as_deref()
      } else {
          None
      };
      println!("{}", explanation.unwrap_or("This request was declined."));
  } else {
      println!("{}", response.text());
  }
  ```
</CodeGroup>

Kemudian, pilih cara mencoba ulang pada model lain. Model yang sama biasanya akan menolak permintaan yang sama lagi.<sup>[1](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#user-content-fn-haiku)</sup>

| Pendekatan | Gunakan ketika | Konsekuensi |
| ----- | ----- | ----- |
| [Fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback) | Anda ingin API mencoba ulang di dalam satu permintaan | Masih dalam beta, dan Anda hanya dapat menyebutkan model yang diizinkan |
| [Fallback sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback) | Anda menggunakan SDK dan menginginkan satu pengaturan pada klien | Masih dalam beta, dan setiap percobaan ulang adalah permintaan tambahan |
| [Percobaan ulang Anda sendiri](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model) | Anda membutuhkan logika kustom | Anda menulisnya sendiri, dan Anda menukarkan [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) agar tidak membayar penulisan cache kedua |

Penolakan dengan kategori `reasoning_extraction` membutuhkan prompt yang berbeda, bukan model yang berbeda. [Ekstraksi penalaran](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction) mencantumkan apa yang sebaiknya diminta sebagai gantinya. Saat Anda melakukan streaming, tangani juga [penolakan streaming](https://platform.claude.com/docs/id/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals), yang dapat datang setelah teks sudah tampil di layar.

Dengan [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption) diaktifkan, penolakan mengeluarkan blok yang terputus dari `content` dan dapat mengembalikan token untuk [melanjutkan pada model lain](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals#retry-on-another-model). Token tersebut menggantikan token kredit fallback.

## Managed Agents

Di Managed Agents, penolakan mengakhiri giliran agen, dan sesi menjadi idle. Perlakukan giliran tersebut sebagai ditolak ketika `stop_reason` atau `stop_details` pada event idle memiliki tipe `refusal`. [Respons penolakan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/responses#managed-agents) memuat aturannya.

## Praktik terbaik

* **Hitung penolakan secara terpisah:** Tingkat error tidak mencakupnya. Catat setiap penolakan dan setiap respons yang dilayani model fallback, lalu buat peringatan atas selisih antara kedua jumlah tersebut.
* **Cakup setiap jalur permintaan:** Handler percobaan ulang, worker latar belakang, subagen, dan panggilan model di dalam alat Anda masing-masing membutuhkan fallback-nya sendiri.
* **Atur fallback pada permintaan:** Flag bersama atau pengaturan yang di-cache dapat menjadi tidak sinkron dan membiarkan permintaan tidak terlindungi, tanpa error.

## Pertimbangan

* **Biaya:** Penolakan di tengah output ditagih. [Harga penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/pricing) mencantumkan kategori yang juga ditagih sebelum ada output.
* **Batas laju:** Permintaan yang ditolak dihitung terhadap [batas laju](https://platform.claude.com/docs/id/api/rate-limits) Anda, baik ditagih maupun tidak.
* **Penalaran sebelumnya:** Model fallback biasanya tidak dapat membaca [pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking) model pertama. [Model fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models#thinking-blocks) menjelaskan apa yang harus dikirim.
* **Penolakan lainnya:** Jawaban yang menolak dalam teks biasa tidak memicu fallback. [Jenis-jenis penolakan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/responses#kinds-of-decline) membandingkannya.
* **Riset AI:** Penolakan dengan kategori `frontier_llm` berarti permintaan tersebut mungkin melibatkan pekerjaan yang dapat mempercepat pengembangan AI frontier. Pekerjaan riset AI yang berdekatan juga dapat memicu kategori ini. [Kategori penolakan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories) menjelaskan cara menanganinya.
* **Riset matematika:** Claude Opus 5.6 dan Claude Sonnet 5.6 dapat menolak riset di bidang matematika dan ilmu komputer teoretis. [Penolakan riset matematika](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#math-research-refusals) memuat area-areanya.
* **Skema:** Permintaan dengan skema dapat menerima penolakan tanpa percobaan fallback. [Output terstruktur dan penggunaan alat ketat](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses#structured-outputs-and-strict-tool-use) mencantumkan kasus-kasusnya.

## Selengkapnya tentang penolakan dan fallback

<CardGroup cols={2}>
  <Card title="Harga penolakan dan fallback" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/pricing">
    Penolakan mana yang ditagih, dan apa yang ditambahkan oleh percobaan ulang pada model lain.
  </Card>

  <Card title="Pemecahan masalah penolakan dan fallback" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/troubleshooting">
    Perbaikan untuk respons kosong, penolakan berulang, dan penolakan yang tidak dicoba ulang oleh fallback.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Respons penolakan" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/responses">
    Field-field pada penolakan, kapan penolakan tiba, dan bagaimana penolakan muncul di batch, thread, compaction, dan Managed Agents.
  </Card>

  <Card title="Kategori penolakan" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories">
    Apa yang dicakup setiap nilai kategori penolakan, model mana yang mengembalikannya, dan cara menanganinya.
  </Card>

  <Card title="Model fallback" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models">
    Model mana yang dapat mengambil alih permintaan yang ditolak, dan apa yang perlu diubah dalam permintaan ketika hal itu terjadi.
  </Card>

  <Card title="Fallback dengan mode cepat" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fast-mode">
    Kecepatan yang digunakan percobaan fallback, dan apa yang perlu diatur untuk setiap cara melakukan fallback.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Mencoba ulang permintaan yang ditolak pada model lain" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model">
    Deteksi penolakan dalam kode Anda sendiri, kirim permintaan ke model kedua, dan pertahankan percakapan di sana.
  </Card>
</CardGroup>

## Pelajari lebih lanjut

<CardGroup cols={2}>
  <Card title="Fallback pengklasifikasi dan penagihan untuk Claude Fable 5" icon="book" href="https://platform.claude.com/cookbook/fable-5-fallback-billing-guide">
    Deteksi permintaan yang ditolak dan lakukan fallback ke model lain, di server atau di SDK.
  </Card>
</CardGroup>

## Topik terkait

<CardGroup cols={2}>
  <Card title="Alasan berhenti dan fallback" icon="list" href="https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons">
    Cari tahu mengapa respons Messages API berakhir, dan apa yang dilakukan kode Anda selanjutnya.
  </Card>
</CardGroup>

## Footnotes

1. Pada Claude Haiku 5.5, hanya fallback sisi klien dan percobaan ulang Anda sendiri yang berfungsi, dan penolakan tidak membawa kredit fallback. Untuk apa yang diizinkan setiap model, lihat [Model fallback yang diizinkan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models). [↩](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#user-content-fnref-haiku)

## Ketersediaan

Penolakan pengklasifikasi tersedia atau dalam versi beta di model tertentu, tergantung pada API.

### Dukungan API

* **[Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages)**: Selalu aktif.
* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Selalu aktif.

#### Claude API

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/id/models/mythos-5/overview), [Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview) |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Beta | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Beta | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |
