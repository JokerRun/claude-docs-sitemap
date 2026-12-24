---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: 4d01f72963ff210539a23ebf3b1811935c689d2bc857824ef6fa34a42df1a39f
---

---
title: Pemecahan masalah output terstruktur
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting
description: Perbaiki respons yang tidak cocok dengan skema Anda, nilai yang tidak terduga, dan kesalahan skema.
featureMetadata:
  status: stable
  zdr:
    eligibility: qualified
    note: "Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Prompt Anda dan output Claude tidak disimpan. Hanya JSON schema yang di-cache, hingga 24 jam sejak terakhir digunakan. Ini juga mencakup penggunaan alat ketat (`strict: true` pada alat), yang menggunakan pipeline grammar yang sama."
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
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

Parsing output JSON hanya ketika `stop_reason` bernilai `end_turn`, dan input alat ketat hanya ketika bernilai `tool_use`. Dengan alasan berhenti lainnya, output mungkin tidak cocok dengan skema Anda.

Beberapa penyebab berbeda pada Claude 5.5 dan model sebelumnya, seperti nilai enum dengan kapitalisasi yang berbeda. Lihat [Output terstruktur pada Claude 5.5 dan sebelumnya](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/earlier-models).

## JSON terpotong

Coba lagi dengan nilai `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) yang lebih tinggi untuk mendapatkan output terstruktur yang lengkap. Sisakan ruang sekitar dua kali lipat output yang Anda harapkan, termasuk pemikiran. Token pemikiran dihitung terhadap batas tersebut, dan [pemikiran aktif secara default untuk banyak model](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#thinking-types-by-model). Output yang tidak dikembalikan oleh respons juga dapat dihitung terhadapnya.

Respons yang terpotong dengan cara ini memiliki `stop_reason: "max_tokens"` dan dapat berhenti sebelum mencapai batas. Output-nya mungkin pendek, kosong, atau tidak lengkap, dan tidak cocok dengan skema Anda.

[Stop sequence](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#stop-sequence) mengakhiri JSON lebih awal hanya di tempat yang skema Anda izinkan untuk teks tersebut, seperti di dalam string. Di tempat lain, hal itu dihitung sebagai output yang tidak cocok.

## Permintaan mengembalikan kesalahan 429 atau 529 sebelum Claude berjalan

Coba lagi nanti. API dapat mengembalikan kesalahan ini saat mengompilasi skema output JSON. Untuk penyebabnya, lihat [Kompilasi skema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#schema-compilation) di Aturan skema output terstruktur.

## Claude menolak permintaan

Jika sebuah properti meminta pemikiran model atau penalaran langkah demi langkah, mintalah penjelasan singkat sebagai gantinya. Properti seperti itu dapat menyebabkan penolakan `reasoning_extraction`. Untuk detailnya, lihat [Ekstraksi penalaran](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction) di Kategori penolakan.

Claude mempertahankan properti keamanan dan kebermanfaatannya dengan output terstruktur. Jika Claude menolak permintaan karena alasan keamanan:

* Respons memiliki kode status 200 dan `stop_reason: "refusal"`.
* Anda ditagih untuk token yang dihasilkan.
* Output mungkin tidak cocok dengan skema Anda, karena pesan penolakan lebih diutamakan daripada batasan skema.

## Panggilan alat ketat hilang atau terpotong

Jalankan alat hanya ketika alasan berhenti adalah `tool_use`. Pada penghentian dini, panggilan alat ketat yang tidak cocok dengan skemanya akan dihilangkan, beserta panggilan-panggilan setelahnya. Pada stream, bloknya dapat tetap terbuka. Pada stop sequence, penolakan, atau batas jendela konteks, respons dapat mempertahankan panggilan yang terpotong jika cocok. Nilai di dalamnya bisa tidak lengkap.

## Sebuah nilai dikarang atau hilang

Biarkan properti tetap wajib, dan izinkan `null` jika input Anda mungkin tidak memiliki nilai untuknya. Jika tidak, Claude mungkin mengarang sebuah nilai. Claude juga mungkin melewatkan properti opsional, bahkan ketika input Anda memiliki nilai untuknya.

## Array berhenti setelah item pertamanya

Pada output JSON, hal ini dapat terjadi ketika properti terakhir dari setiap item berupa teks bebas yang panjang, seperti catatan. Jadikan properti tersebut wajib, dengan mengizinkan `null` jika input Anda mungkin tidak memilikinya, dan cantumkan properti wajib yang pendek setelahnya.

## Sebuah field dikembalikan sebagai objek kosong

Cantumkan kunci objek tersebut, atau gunakan array jika Anda tidak mengetahuinya. Lihat [Objek dengan kunci arbitrer](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#objects-with-arbitrary-keys) di Aturan skema output terstruktur.

## API menolak skema dengan kesalahan 400

Hapus [fitur yang tidak didukung](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#unsupported-features) dari skema Anda, serta [kata kunci nonstandar](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#schema-keywords) apa pun yang disebutkan oleh kesalahan. Sebagian besar helper SDK dapat [mentransformasi skema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/sdk-helpers#how-sdk-transformation-works) yang menggunakan batasan yang tidak didukung.

## Skema terlalu kompleks

Jika permintaan mencapai [batas kompleksitas](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#schema-complexity-limits) atau mengembalikan `Schema is too complex for compilation.`, coba strategi berikut secara berurutan:

1. **Tandai hanya alat penting sebagai ketat.** Jika Anda memiliki banyak alat, khususkan penggunaan alat ketat untuk alat yang pelanggaran skemanya menimbulkan masalah nyata, dan andalkan kepatuhan alami Claude untuk alat yang lebih sederhana.
2. **Sederhanakan struktur bersarang.** Objek yang bersarang dalam dengan field opsional memperbesar kompleksitas. Ratakan struktur jika memungkinkan.
3. **Pisahkan menjadi beberapa permintaan.** Jika Anda memiliki banyak alat ketat, pertimbangkan untuk membaginya ke beberapa permintaan atau subagen terpisah.

Pada Claude 5.5 dan model sebelumnya, [kurangi juga parameter opsional](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/earlier-models#complexity-limits).

Untuk masalah yang terus berlanjut dengan skema yang valid, [hubungi dukungan](https://support.claude.com/en/articles/9015913-how-to-get-support) dengan menyertakan definisi skema Anda.

## Alasan berhenti adalah `schema_enforcement_failed`

Dalam kasus yang jarang terjadi, respons mungkin tidak cocok dengan skema Anda. Pada model yang lebih baru dari Claude 5.5, alasan berhenti ini dapat memberi tahu Anda kapan hal itu terjadi. Untuk memulihkan, ikuti langkah-langkah berikut:

1. Buang respons tersebut. Jangan jalankan panggilan alatnya, dan jangan masukkan ke dalam riwayat percakapan Anda.
2. Alat server mungkin sudah berjalan, dan dapat berjalan lagi. Kirim ulang permintaan dari kode Anda sendiri. Permintaan Anda valid, sehingga dapat berhasil. Pada thread pesan, kirimkan dalam permintaan create yang baru.
3. Jika gagal lagi, periksa apakah prompt dan skema Anda meminta kunci dan nilai yang sama.
4. Jika ya, catat permintaan tersebut dalam log atau kirimkan ke seseorang alih-alih membuangnya. Mengirimnya lagi mungkin tidak membantu jika input tidak memiliki nilai yang diwajibkan skema Anda atau merupakan kasus yang tidak dapat diekspresikan oleh skema Anda.

Contoh berikut menunjukkan pemeriksaan untuk langkah 1. Contoh ini mem-parsing JSON hanya jika alasan berhenti adalah `end_turn`:

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Alur kerja ini memerlukan lebih banyak logika daripada satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Alur kerja ini memerlukan lebih banyak logika daripada satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  client = anthropic.Anthropic()

  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[
          {
              "role": "user",
              "content": "Extract the name: John Smith wants a demo.",
          }
      ],
      output_config={
          "format": {
              "type": "json_schema",
              "schema": {
                  "type": "object",
                  "properties": {"name": {"type": "string"}},
                  "required": ["name"],
                  "additionalProperties": False,
              },
          }
      },
  )

  if response.stop_reason == "end_turn":
      texts = [block.text for block in response.content if block.type == "text"]
      print(json.loads(texts[-1])["name"])
  else:
      print(f"No usable output: {response.stop_reason}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Extract the name: John Smith wants a demo." }],
    output_config: {
      format: {
        type: "json_schema",
        schema: {
          type: "object",
          properties: { name: { type: "string" } },
          required: ["name"],
          additionalProperties: false
        }
      }
    }
  });

  const textBlock = response.content.filter((block) => block.type === "text").at(-1);
  if (response.stop_reason === "end_turn" && textBlock) {
    console.log(JSON.parse(textBlock.text).name);
  } else {
    console.log(`No usable output: ${response.stop_reason}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Extract the name: John Smith wants a demo." }],
      OutputConfig = new OutputConfig
      {
          Format = new JsonOutputFormat
          {
              Schema = new Dictionary<string, JsonElement>
              {
                  ["type"] = JsonSerializer.SerializeToElement("object"),
                  ["properties"] = JsonSerializer.SerializeToElement(new { name = new { type = "string" } }),
                  ["required"] = JsonSerializer.SerializeToElement(new[] { "name" }),
                  ["additionalProperties"] = JsonSerializer.SerializeToElement(false),
              },
          },
      },
  });

  if (response.StopReason == "end_turn")
  {
      var textBlock = response.Content.Select(block => block.Value).OfType<TextBlock>().Last();
      var contact = JsonSerializer.Deserialize<JsonElement>(textBlock.Text);
      Console.WriteLine(contact.GetProperty("name"));
  }
  else
  {
      Console.WriteLine($"No usable output: {response.StopReason?.Raw()}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Extract the name: John Smith wants a demo.")),
  	},
  	OutputConfig: anthropic.OutputConfigParam{
  		Format: anthropic.JSONOutputFormatParam{
  			Schema: map[string]any{
  				"type":                 "object",
  				"properties":           map[string]any{"name": map[string]string{"type": "string"}},
  				"required":             []string{"name"},
  				"additionalProperties": false,
  			},
  		},
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }

  if response.StopReason != anthropic.StopReasonEndTurn {
  	fmt.Printf("No usable output: %s\n", response.StopReason)
  	return
  }

  var text string
  for _, block := range response.Content {
  	if variant, ok := block.AsAny().(anthropic.TextBlock); ok {
  		text = variant.Text
  	}
  }
  var contact struct {
  	Name string `json:"name"`
  }
  if err := json.Unmarshal([]byte(text), &contact); err != nil {
  	log.Fatal(err)
  }
  fmt.Println(contact.Name)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  JsonOutputFormat.Schema schema = JsonOutputFormat.Schema.builder()
      .putAdditionalProperty("type", JsonValue.from("object"))
      .putAdditionalProperty("properties", JsonValue.from(Map.of("name", Map.of("type", "string"))))
      .putAdditionalProperty("required", JsonValue.from(List.of("name")))
      .putAdditionalProperty("additionalProperties", JsonValue.from(false))
      .build();

  Message response = client.messages().create(MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024)
      .outputConfig(OutputConfig.builder()
          .format(JsonOutputFormat.builder().schema(schema).build())
          .build())
      .addUserMessage("Extract the name: John Smith wants a demo.")
      .build());

  StopReason stopReason = response.stopReason().orElseThrow();
  if (stopReason.equals(StopReason.END_TURN)) {
      String text = response.content().stream()
          .flatMap(block -> block.text().stream())
          .toList()
          .getLast()
          .text();
      IO.println(new ObjectMapper().readTree(text).get("name").asText());
  } else {
      IO.println("No usable output: " + stopReason);
  }
  ```

  ```php PHP
  use Anthropic\Messages\JSONOutputFormat;
  use Anthropic\Messages\Model;
  use Anthropic\Messages\OutputConfig;
  use Anthropic\Messages\TextBlock;

  $client = new Client();

  $response = $client->messages->create(
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Extract the name: John Smith wants a demo.']],
      model: Model::CLAUDE_OPUS_5_6,
      outputConfig: OutputConfig::with(format: JSONOutputFormat::with(schema: [
          'type' => 'object',
          'properties' => ['name' => ['type' => 'string']],
          'required' => ['name'],
          'additionalProperties' => false,
      ])),
  );

  $textBlock = array_find(array_reverse($response->content), static fn ($block): bool => $block instanceof TextBlock);
  if ($response->stopReason === 'end_turn' && $textBlock instanceof TextBlock) {
      /** @var array{name: string} $contact */
      $contact = json_decode($textBlock->text, associative: true);
      echo $contact['name'], "\n";
  } else {
      echo "No usable output: {$response->stopReason}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [{ role: "user", content: "Extract the name: John Smith wants a demo." }],
    output_config: {
      format: {
        type: "json_schema",
        schema: {
          type: "object",
          properties: { name: { type: "string" } },
          required: ["name"],
          additionalProperties: false
        }
      }
    }
  )

  if response.stop_reason == :end_turn
    text = response.content.grep(Anthropic::Models::TextBlock).last.text
    puts JSON.parse(text)["name"]
  else
    puts "No usable output: #{response.stop_reason}"
  end
  ```

  ```rust Rust
  // cargo add anthropic schemars serde --features anthropic/schemars,serde/derive
  #[derive(Deserialize, JsonSchema)]
  struct Contact {
      name: String,
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let format = JsonOutputFormat::for_type::<Contact>();
      let question = MessageParam::user("Extract the name: John Smith wants a demo.");
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(1024)
          .messages([question])
          .output_config(OutputConfig::new().format(format))
          .build();
      let response = client.messages().create(params).await?;

      if response.stop_reason == Some(StopReason::EndTurn) {
          let contact: Contact = response.parse_output()?;
          println!("{}", contact.name);
      } else if let Some(stop_reason) = response.stop_reason {
          println!("No usable output: {stop_reason}");
      }
      Ok(())
  }
  ```
</CodeGroup>

### Isi respons

Kecuali dalam kasus-kasus di bawah [Di mana hasilnya berbeda](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting#where-the-result-differs), alasan berhenti ini bukan error:

* Respons memiliki kode status 200 dan `stop_reason: "schema_enforcement_failed"`. `stop_details` adalah `null` (python: `None`; ruby: `nil`; java: `Optional.empty()`). Pada stream, event `message_delta` membawa alasan berhenti tersebut.
* `content` bisa kosong, dan JSON bisa terpotong atau tidak ada.
* Anda ditagih untuk respons tersebut.
* Panggilan alat ketat yang tidak cocok akan dihilangkan, beserta panggilan-panggilan setelahnya. Panggilan sebelumnya dapat tetap ada. Pada stream, bloknya dapat tetap terbuka. Lihat [Streaming pemanggilan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use#streaming-strict-tool-calls).

### Di mana hasilnya berbeda

Platform dan fitur berikut mengubah apa yang Anda terima:

* **Amazon Bedrock:** Permintaan mengembalikan error 400 atau, pada stream, berakhir dengan error. Untuk output JSON, error 400 menyatakan bahwa “the response could not be completed to match the schema.” Error pada stream mungkin tidak menyebutkan alasannya.
* **[Thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads#after-output-that-does-not-match):** Respons dapat tetap berada di thread, jadi mulailah thread baru tanpanya. Stream yang telah mengirim sebagian panggilan alat ketat berakhir dengan event `error`.
* **[Hasil batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing#retrieving-batch-results):** Jenis hasilnya adalah `succeeded`.
* **[Kompatibilitas OpenAI SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/libraries/openai-sdk):** `finish_reason` adalah `length`, seperti saat mencapai batas token.

### Helper SDK

Pada `schema_enforcement_failed`, SDK tidak mencoba ulang permintaan. Di Python dan TypeScript, helper berperilaku sebagai berikut:

* `client.messages.parse()` memunculkan `pydantic.ValidationError` (typescript: `AnthropicError`) jika JSON terpotong. Begitu pula helper stream dengan format output. Error tersebut tidak menyebutkan alasan berhenti. Tangkap error tersebut, atau panggil `client.messages.create()` dan periksa alasan berhenti sebelum Anda melakukan parsing.
* Jika `content` tidak memiliki blok `text`, `parsed_output` adalah `null` (python: `None`). Periksa alasan berhenti sebelum Anda membacanya.
* Pesan akhir dari helper stream dapat berakhir dengan blok `tool_use` yang `input`-nya tidak lengkap.
* Tool runner tidak menjalankan panggilan yang tetap ada. Dengan format output, tool runner dapat memunculkan error yang sama dengan `parse()`. Untuk pengecualiannya, lihat [Ketika output tidak cocok dengan skemanya](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner#when-output-does-not-match-its-schema) di Tool runner (SDK).

### Menguji penanganan Anda

Untuk mendapatkan alasan berhenti ini secara sengaja, kirim [skema JSON mentah](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/raw-json-schema) berikut dengan prompt singkat ke [model yang mengembalikannya](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#schema-enforcement-failed). Setiap objek harus memuat objek lain, sehingga tidak ada JSON yang dapat cocok. [Skema rekursif tidak didukung](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#unsupported-features), tetapi API menerima skema ini, jadi gunakan hanya untuk pengujian ini. Atur `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) ke setidaknya 1.024, atau permintaan dapat berhenti pada batas tersebut terlebih dahulu.

```json
{
  "type": "object",
  "properties": {
    "next": { "$ref": "#" }
  },
  "required": ["next"],
  "additionalProperties": false
}
```

Dengan atau tanpa streaming, `content` hanya berisi pemikiran atau kosong, sehingga pengujian ini tidak mencakup JSON yang terpotong atau panggilan alat ketat. Anda ditagih untuk permintaan ini seperti permintaan lainnya.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Aturan skema output terstruktur" icon="check" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules">
    Fitur JSON Schema yang didukung, urutan properti, batas kompleksitas, dan kompilasi skema.
  </Card>

  <Card title="Output terstruktur" icon="book" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs">
    Apa itu output terstruktur, kapan menggunakannya, dan permintaan pertama.
  </Card>
</CardGroup>
