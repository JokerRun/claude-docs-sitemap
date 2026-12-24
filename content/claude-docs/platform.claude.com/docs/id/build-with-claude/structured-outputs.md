---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: 376367527bbf9bc3d3981d6335ae348441422c102524bc7c16c962a2d2bea563
---

---
title: Output terstruktur
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs
description: Dapatkan respons dari Claude sebagai JSON yang mengikuti skema Anda.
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

Jika kode Anda mem-parse jawaban Claude, satu bidang yang hilang dapat merusak langkah berikutnya. Output terstruktur membuat respons Claude mengikuti skema tertentu, sehingga kode Anda dapat mem-parse-nya. Output terstruktur mencakup dua fitur: output JSON (`output_config.format`), yang menetapkan format respons Claude, dan penggunaan alat ketat. Halaman ini membahas output JSON.

## Kapan menggunakan output terstruktur

Gunakan output terstruktur ketika Anda:

* Perlu [mengekstrak data](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/extract-data) dari teks atau gambar
* Ingin konten [dikelompokkan ke dalam kategori](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/classify-content)
* Menghasilkan laporan terstruktur atau [memformat respons API](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/format-api-responses)
* Mendapatkan JSON yang tidak valid, bidang yang hilang, tipe yang tidak konsisten, atau pelanggaran skema lainnya, bahkan dengan prompting yang cermat

Jika input alat yang tidak valid merusak aplikasi Anda, gunakan [penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use) (`strict: true`) untuk menjamin validasi skema pada nama dan input alat. Anda dapat menggunakan output JSON dan penggunaan alat ketat secara terpisah atau bersama-sama dalam permintaan yang sama. Jika menggunakan keduanya, Claude mungkin memanggil alat terlebih dahulu (blok `tool_use`) atau merespons dengan JSON (blok `text`), jadi periksa tipe setiap blok.

Jika Anda menggunakan Claude 5.5 atau model sebelumnya, lihat [Output terstruktur pada Claude 5.5 dan sebelumnya](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/earlier-models).

## Cara kerja output terstruktur

Untuk mengambil nama dan alamat email dari email penjualan, Anda menjelaskan kedua bidang tersebut, dan jawaban Claude berupa JSON dengan bidang-bidang tersebut. Anda menjelaskan struktur sebagai skema JSON atau sebagai tipe dalam bahasa pemrograman Anda, lalu mengirimkannya bersama permintaan. Claude mengembalikan JSON yang mengikuti skema Anda di blok konten teks respons.

Dalam kasus yang jarang terjadi, respons mungkin tidak cocok dengan skema Anda. Pada model yang lebih baru dari Claude 5.5, alasan berhenti dapat memberi tahu Anda kapan hal ini terjadi. Untuk mempelajari lebih lanjut, lihat [Pemecahan masalah output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting#schema-enforcement-failed).

Skema respons hanya berlaku untuk output langsung Claude, bukan untuk panggilan alat, hasil alat, atau [pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking). Claude dapat berpikir secara bebas dan tetap menghasilkan output terstruktur dalam respons akhir.

## Penggunaan dasar

Kirim skema Anda dalam `output_config.format` dengan `type: "json_schema"`, lalu baca JSON dari respons. Helper SDK mengatur bidang ini untuk Anda dan mem-parse respons ke dalam tipe Anda.

<Tabs>
  <Tab title="cURL">
    Permintaan ini mengirimkan token akses dari [masuk melalui CLI](https://platform.claude.com/docs/id/manage-claude/authentication#sign-in-with-the-cli) Anda. Sebuah workload, seperti job CI, menggunakan token dari [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#authenticate-from-your-workload) sebagai gantinya. Jika Anda memiliki kunci API pengembang, [kirim kunci tersebut sebagai pengganti token](https://platform.claude.com/docs/id/manage-claude/api-keys#run-the-docs-samples-with-a-key).

    ```bash
    curl https://api.anthropic.com/v1/messages \
      -H "content-type: application/json" \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -d '{
        "model": "claude-opus-5-6",
        "max_tokens": 1024,
        "messages": [
          {
            "role": "user",
            "content": "Extract the key information from this email: John Smith (john@example.com) is interested in our Enterprise plan and wants to schedule a demo for next Tuesday at 2pm."
          }
        ],
        "output_config": {
          "format": {
            "type": "json_schema",
            "schema": {
              "type": "object",
              "properties": {
                "name": {"type": "string"},
                "email": {"type": "string"},
                "plan_interest": {"type": "string"},
                "demo_requested": {"type": "boolean"}
              },
              "required": ["name", "email", "plan_interest", "demo_requested"],
              "additionalProperties": false
            }
          }
        }
      }'
    ```

    Claude mengembalikan JSON seperti ini di blok konten teks respons:

    ```json Output
    {
      "name": "John Smith",
      "email": "john@example.com",
      "plan_interest": "Enterprise",
      "demo_requested": true
    }
    ```
  </Tab>

  <Tab title="CLI">
    ```bash
    ant messages create <<'YAML'
    model: claude-opus-5-6
    max_tokens: 1024
    messages:
      - role: user
        content: >-
          Extract the key information from this email: John Smith
          (john@example.com) is interested in our Enterprise plan and wants
          to schedule a demo for next Tuesday at 2pm.
    output_config:
      format:
        type: json_schema
        schema:
          type: object
          properties:
            name: {type: string}
            email: {type: string}
            plan_interest: {type: string}
            demo_requested: {type: boolean}
          required: [name, email, plan_interest, demo_requested]
          additionalProperties: false
    YAML
    ```

    Claude mengembalikan JSON seperti ini di blok konten teks respons:

    ```json Output
    {
      "name": "John Smith",
      "email": "john@example.com",
      "plan_interest": "Enterprise",
      "demo_requested": true
    }
    ```
  </Tab>

  <Tab title="Python">
    ```python
    from pydantic import BaseModel
    # ...


    class ContactInfo(BaseModel):
        name: str
        email: str
        plan_interest: str
        demo_requested: bool


    client = Anthropic()

    response = client.messages.parse(
        model="claude-opus-5-6",
        max_tokens=1024,
        messages=[
            {
                "role": "user",
                "content": (
                    "Extract the key information from this email: "
                    "John Smith (john@example.com) is interested in our Enterprise plan "
                    "and wants to schedule a demo for next Tuesday at 2pm."
                ),
            }
        ],
        output_format=ContactInfo,
    )

    print(response.parsed_output)
    ```

    Berikan model [Pydantic](https://docs.pydantic.dev/) ke `client.messages.parse()`, metode yang direkomendasikan, sebagai `output_format`. SDK mentransformasi skema model, mengirimkannya sebagai `output_config.format`, memvalidasi respons, dan mengembalikan model yang telah di-parse dalam `parsed_output`.

    Contoh sebelumnya menghasilkan output:

    ```text Output wrap
    name='John Smith' email='john@example.com' plan_interest='Enterprise' demo_requested=True
    ```
  </Tab>

  <Tab title="TypeScript">
    ```typescript
    import { z } from "zod";
    import { zodOutputFormat } from "@anthropic-ai/sdk/helpers/zod";

    const ContactInfoSchema = z.object({
      name: z.string(),
      email: z.string(),
      plan_interest: z.string(),
      demo_requested: z.boolean()
    });

    const client = new Anthropic();

    const response = await client.messages.parse({
      model: "claude-opus-5-6",
      max_tokens: 1024,
      messages: [
        {
          role: "user",
          content:
            "Extract the key information from this email: " +
            "John Smith (john@example.com) is interested in our Enterprise plan " +
            "and wants to schedule a demo for next Tuesday at 2pm."
        }
      ],
      output_config: { format: zodOutputFormat(ContactInfoSchema) }
    });

    // Diurai dan divalidasi secara otomatis
    console.log(response.parsed_output);
    ```

    Bungkus skema [Zod](https://zod.dev/) dalam `zodOutputFormat()` dan berikan ke `client.messages.parse()` sebagai `output_config.format`. `zodOutputFormat()` mentransformasi skema, dan `parse()` memvalidasi respons serta mengembalikan hasil yang telah di-parse dalam `parsed_output`, dengan tipe yang sesuai dengan skema.

    Contoh sebelumnya menghasilkan output:

    ```text Output wrap
    {
      name: 'John Smith',
      email: 'john@example.com',
      plan_interest: 'Enterprise',
      demo_requested: true
    }
    ```
  </Tab>

  <Tab title="C#">
    ```csharp
    using Anthropic;
    using Anthropic.Models.Messages;
    using Anthropic.Services;

    var client = new AnthropicClient();

    var response = await client.Messages.Create<ContactInfo>(new MessageCreateParams
    {
        Model = Model.ClaudeOpus5_6,
        MaxTokens = 1024,
        Messages = [
            new UserMessageParam
            {
                Content = "Extract the key information from this email: "
                    + "John Smith (john@example.com) is interested in our Enterprise plan "
                    + "and wants to schedule a demo for next Tuesday at 2pm."
            }
        ],
    });

    if (response.Content.Select(block => block.Parsed()).OfType<ContactInfo>().FirstOrDefault() is { } contact)
    {
        Console.WriteLine(contact);
    }

    public record ContactInfo
    {
        public string Name { get; set; } = "";
        public string Email { get; set; } = "";
        public string PlanInterest { get; set; } = "";
        public bool DemoRequested { get; set; }
    }
    ```

    Berikan class atau record C# biasa ke overload generik `Create<T>()`. SDK menurunkan skema JSON dari tipe tersebut, mentransformasinya, dan mem-parse setiap blok teks kembali ke dalamnya.

    Contoh sebelumnya menghasilkan output:

    ```text Output wrap
    ContactInfo { Name = John Smith, Email = john@example.com, PlanInterest = Enterprise, DemoRequested = True }
    ```
  </Tab>

  <Tab title="Go">
    ```go
    type ContactInfo struct {
    	Name          string `json:"name"`
    	Email         string `json:"email"`
    	PlanInterest  string `json:"plan_interest"`
    	DemoRequested bool   `json:"demo_requested"`
    }

    func main() {
    	client := anthropic.NewClient()

    	var contact ContactInfo
    	_, err := client.Beta.Messages.New(context.Background(), anthropic.BetaMessageNewParams{
    		Model:     anthropic.ModelClaudeOpus5_6,
    		MaxTokens: 1024,
    		Messages: []anthropic.BetaMessageParam{
    			anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(
    				"Extract the key information from this email: " +
    					"John Smith (john@example.com) is interested in our Enterprise plan " +
    					"and wants to schedule a demo for next Tuesday at 2pm.",
    			)),
    		},
    		OutputConfig: anthropic.BetaOutputConfigParam{
    			Format: anthropic.BetaJSONOutputFormatParam{Schema: &contact},
    		},
    	})
    	if err != nil {
    		panic(err)
    	}

    	fmt.Printf("%#v\n", contact)
    }
    ```

    SDK menghasilkan dan mentransformasi skema JSON dari struct dan melakukan unmarshal respons ke dalamnya. Memberikan struct sebagai skema masih dalam beta di Go, sehingga contoh ini menggunakan `client.Beta.Messages.New`. Untuk menggunakan `client.Messages.New` yang stabil, berikan [skema JSON mentah](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/raw-json-schema).

    Contoh sebelumnya menghasilkan output:

    ```text Output wrap
    main.ContactInfo{Name:"John Smith", Email:"john@example.com", PlanInterest:"Enterprise", DemoRequested:true}
    ```
  </Tab>

  <Tab title="Java">
    ```java
    static class ContactInfo {
        public String name;
        public String email;
        public String plan_interest;
        public boolean demo_requested;
    }

    void main() throws Exception {
        AnthropicClient client = AnthropicOkHttpClient.fromEnv();

        StructuredMessageCreateParams<ContactInfo> params = MessageCreateParams.builder()
            .model(Model.CLAUDE_OPUS_5_6)
            .maxTokens(1024)
            .addUserMessage("Extract the key information from this email: "
                + "John Smith (john@example.com) is interested in our Enterprise plan "
                + "and wants to schedule a demo for next Tuesday at 2pm.")
            .outputConfig(ContactInfo.class)
            .build();

        StructuredMessage<ContactInfo> response = client.messages().create(params);
        ContactInfo contact = response.content().stream()
            .flatMap(block -> block.text().stream())
            .findFirst().orElseThrow().text();
        IO.println(new ObjectMapper().writeValueAsString(contact));
    }
    ```

    Saat Anda memberikan class Java ke `outputConfig()`, SDK menurunkan skema JSON darinya dan memvalidasi skema tersebut. Builder kemudian menghasilkan `StructuredMessageCreateParams<T>`. Alih-alih mentransformasi skema, validasi lokal SDK menolak [batasan yang tidak didukung oleh API](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#json-schema-limitations). Baca hasil yang telah di-parse dengan `response.content().stream().flatMap(block -> block.text().stream()).findFirst().orElseThrow().text()`.

    Contoh sebelumnya menghasilkan output:

    ```json Output
    {"name":"John Smith","email":"john@example.com","plan_interest":"Enterprise","demo_requested":true}
    ```

    Deklarasikan class skema Anda sebagai class tingkat atas atau class bersarang `static`. Untuk alasannya dan opsi lainnya, lihat [Helper SDK Java](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/sdk-helpers#java).
  </Tab>

  <Tab title="PHP">
    ```php
    use Anthropic\Lib\Concerns\StructuredOutputModelTrait;
    use Anthropic\Lib\Contracts\StructuredOutputModel;

    $client = new Client();

    class ContactInfo implements StructuredOutputModel
    {
        use StructuredOutputModelTrait;

        public string $name;
        public string $email;
        public string $plan_interest;
        public bool $demo_requested;
    }

    $message = $client->messages->create(
        maxTokens: 1024,
        messages: [
            [
                'role' => 'user',
                'content' => 'Extract the key information from this email: '
                    . 'John Smith (john@example.com) is interested in our Enterprise plan '
                    . 'and wants to schedule a demo for next Tuesday at 2pm.',
            ],
        ],
        model: 'claude-opus-5-6',
        outputConfig: ['format' => ContactInfo::class],
    );

    $contact = $message->parsedOutput();
    if ($contact instanceof ContactInfo) {
        var_dump($contact);
    }
    ```

    Definisikan class yang mengimplementasikan `StructuredOutputModel` dan menggunakan `StructuredOutputModelTrait`, lalu berikan namanya dalam `outputConfig: ['format' => MyClass::class]`. SDK menurunkan skema JSON dari tipe properti PHP 8 class tersebut, mentransformasinya, dan mengembalikan instance bertipe dari `$message->parsedOutput()`.

    `parsedOutput()` mengembalikan instance model Anda jika berhasil, atau `null` (atau array kesalahan) jika parsing gagal. Gunakan `instanceof` untuk mempersempit tipe sebelum mengakses bidang.

    Contoh sebelumnya menghasilkan output:

    ```text Output wrap
    object(ContactInfo)#42 (4) {
      ["name"]=>
      string(10) "John Smith"
      ["email"]=>
      string(16) "john@example.com"
      ["plan_interest"]=>
      string(10) "Enterprise"
      ["demo_requested"]=>
      bool(true)
    }
    ```

    Untuk pemetaan tipe dan batasan, lihat [Helper SDK PHP](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/sdk-helpers#php).
  </Tab>

  <Tab title="Ruby">
    ```ruby
    client = Anthropic::Client.new

    class ContactInfo < Anthropic::BaseModel
      required :name, String
      required :email, String
      required :plan_interest, String
      required :demo_requested, Anthropic::Boolean
    end

    message = client.messages.create(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 1024,
      messages: [{
        role: "user",
        content: "Extract the key information from this email: " \
          "John Smith (john@example.com) is interested in our Enterprise plan " \
          "and wants to schedule a demo for next Tuesday at 2pm."
      }],
      output_config: { format: ContactInfo }
    )

    contact = message.parsed_output
    puts contact
    ```

    Definisikan class yang memperluas `Anthropic::BaseModel` dan berikan ke `messages.create()` sebagai `output_config: { format: Model }`. SDK menurunkan skema JSON dari class tersebut, mentransformasinya, dan menetapkan hasil yang telah di-parse ke atribut `parsed_output` respons sebagai objek Ruby bertipe.

    Contoh sebelumnya menghasilkan output:

    ```text Output wrap
    {name: "John Smith", email: "john@example.com", plan_interest: "Enterprise", demo_requested: true}
    ```

    Untuk array bertipe, enum, dan union, lihat [Helper SDK Ruby](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/sdk-helpers#ruby).
  </Tab>

  <Tab title="Rust">
    ```rust
    // cargo add anthropic schemars serde --features anthropic/schemars,serde/derive
    use anthropic::{
        Client,
        types::messages::{MessageCreateParams, MessageParam, Model},
    };
    use schemars::JsonSchema;
    use serde::Deserialize;

    #[derive(Debug, Deserialize, JsonSchema)]
    struct ContactInfo {
        name: String,
        email: String,
        plan_interest: String,
        demo_requested: bool,
    }

    #[tokio::main]
    async fn main() -> anthropic::Result<()> {
        let client = Client::from_env()?;

        let prompt = "Extract the key information from this email: \
            John Smith (john@example.com) is interested in our Enterprise plan \
            and wants to schedule a demo for next Tuesday at 2pm.";
        let question = MessageParam::user(prompt);
        let params = MessageCreateParams::builder()
            .model(Model::ClaudeOpus5_6)
            .max_tokens(1024)
            .messages([question])
            .build();
        let response = client.messages().parse::<ContactInfo>(params).await?;
        println!("{:?}", response.parsed_output?);
        Ok(())
    }
    ```

    Turunkan `Deserialize` dan `JsonSchema` (dari [crate `schemars`](https://docs.rs/schemars)) untuk tipe Anda, lalu sebutkan tipe tersebut dalam `parse()`. SDK mentransformasi skema tipe tersebut, mengirimkannya sebagai `output_config.format`, dan mengembalikan nilai yang telah dideserialisasi dalam `parsed_output`.

    Contoh sebelumnya menghasilkan output:

    ```text Output wrap
    ContactInfo { name: "John Smith", email: "john@example.com", plan_interest: "Enterprise", demo_requested: true }
    ```
  </Tab>
</Tabs>

Cantumkan setiap kunci sebuah objek dalam skema Anda, karena tipe map, dictionary, atau record tidak mencantumkan kunci apa pun untuk diisi oleh Claude. Untuk apa yang harus digunakan ketika Anda tidak mengetahui kuncinya, lihat [Objek dengan kunci arbitrer](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#objects-with-arbitrary-keys) di Aturan skema output terstruktur.

## Pertimbangan

* **Alasan berhenti:** Periksa [alasan berhenti](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons) sebelum Anda melakukan parse. Penolakan atau batas token dapat mengakhiri respons lebih awal.
* **Nilai yang tidak diterapkan:** API tidak menerapkan [panjang string](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#unsupported-features) atau [beberapa kata kunci nonstandar](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#schema-keywords). Periksa nilai-nilai ini dalam kode Anda. Hal yang sama berlaku untuk input alat ketat.
* **Alat server:** Dengan [alat server](https://platform.claude.com/docs/id/agents-and-tools/tool-use/server-tools), baca JSON dari blok `text` terakhir. Blok sebelumnya dapat berisi JSON atau teks yang ditulis Claude di sekitar panggilan alat, seperti pencarian web. Helper parse Python dan TypeScript membaca blok `text` pertama, jadi panggil `client.messages.create()` untuk permintaan ini.
* **Dukungan skema:** Output terstruktur mendukung JSON Schema standar, dengan tunduk pada [batasan JSON Schema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#json-schema-limitations) dan [batas kompleksitas](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#schema-complexity-limits).
* **Latensi:** API [mengompilasi skema output JSON](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#schema-compilation) sebelum Claude berjalan, yang dapat menambah latensi untuk skema yang besar.
* **Biaya token:** Claude secara otomatis menerima prompt sistem tambahan yang menjelaskan format output. Hal ini sedikit meningkatkan jumlah token input Anda, dan membebankan token seperti prompt sistem lainnya. Untuk tarif token, lihat [Harga](https://platform.claude.com/docs/id/about-claude/pricing).
* **Penagihan:** Anda mungkin dikenai biaya dalam [kasus langka ketika Claude tidak dapat memenuhi skema Anda](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting#schema-enforcement-failed).
* **Caching prompt:** Mengubah `output_config.format` menginvalidasi [cache prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) apa pun untuk thread percakapan tersebut.

## Streaming output terstruktur

Output terstruktur di-streaming dalam potongan yang ukurannya dapat berubah. Selama jeda yang panjang, API mengirimkan [event `ping`](https://platform.claude.com/docs/id/build-with-claude/streaming#ping-events). Event ini dapat berjarak 30 detik, jadi atur batas waktu idle lebih tinggi dari itu.

* **Output JSON** tiba satu kunci dan nilai pada satu waktu. Setelah 200 byte pertamanya, nilai string yang panjang biasanya tiba kata demi kata.
* **Input alat ketat** dapat tiba sekaligus di akhir panggilan atau satu parameter pada satu waktu. Lihat [Streaming pemanggilan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use#streaming-strict-tool-calls).

Dalam output JSON, nilai-nilai berikut dapat tiba sekaligus:

* Daftar string atau angka
* String dengan `enum`, `const`, `format`, atau `pattern`
* String panjang apa pun di Claude Models on Google Cloud (Google managed) atau Amazon Bedrock

Periksa alasan berhenti dalam event `message_delta` sebelum Anda menggunakan output.

## Kompatibilitas fitur

Output terstruktur berfungsi dengan fitur-fitur berikut:

* **[Pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing):** Proses output terstruktur dalam skala besar dengan diskon 50 persen
* **[Penghitungan token](https://platform.claude.com/docs/id/build-with-claude/token-counting):** Hitung token tanpa mengompilasi skema
* **[Streaming](https://platform.claude.com/docs/id/build-with-claude/streaming):** Terima output terstruktur dalam potongan (lihat [Streaming output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs#streaming-structured-outputs))

Output JSON tidak kompatibel dengan fitur-fitur berikut:

* **[Kutipan](https://platform.claude.com/docs/id/build-with-claude/citations):** Kutipan memerlukan penyisipan blok kutipan di antara teks, yang bertentangan dengan batasan skema JSON yang ketat. API mengembalikan kesalahan 400 jika Anda mengaktifkan kutipan bersama `output_config.format`. Dengan pencarian web, permintaan berhasil, tetapi JSON tidak membawa kutipan. Untuk mengekstrak data terstruktur dengan kutipan untuk setiap nilai, lihat [Mendapatkan data terstruktur dengan kutipan](https://platform.claude.com/docs/id/build-with-claude/citations#get-structured-data-with-citations).
* **Prefilling pesan:** Anda tidak dapat melakukan prefill respons Claude dalam permintaan yang menggunakan output JSON.

## Migrasi dari beta

Pindahkan skema Anda dari bidang `output_format` API ke `output_config.format`, yang tidak memerlukan header beta. Bidang `output_format` sudah usang. Untuk tetap menggunakannya, tambahkan header beta `structured-outputs-2025-11-13`. Tanpa header tersebut, API mengembalikan kesalahan 400.

Di Python SDK (v1.0 dan yang lebih baru), dictionary skema yang diberikan sebagai `output_format={...}` memunculkan `TypeError`. Gunakan `output_config` sebagai gantinya. Model Pydantic yang diberikan sebagai `output_format=Model` ke `parse()` atau `stream()` berfungsi tanpa perubahan dan tanpa header beta, karena SDK mengirimkannya sebagai `output_config`. Untuk permintaan `output_config.format` lengkap, lihat [Menggunakan skema JSON mentah untuk output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/raw-json-schema).

## Ketersediaan

Output terstruktur tersedia di semua model dan layak untuk kesiapan HIPAA.

### Dukungan API

* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Tidak tersedia.

#### Claude API, [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock), [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy), [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | [Semua model](https://platform.claude.com/docs/id/models/overview) |

### Penanganan data

[Ikhtisar penanganan data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility)

| Item | Retensi data nol | HIPAA |
| ----- | ----- | ----- |
| Status | Layak (bersyarat; pembatasan berlaku untuk [Model yang dicakup](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)) | Layak |
| Detail | Prompt Anda dan output Claude tidak disimpan. Hanya JSON schema yang di-cache, hingga 24 jam sejak terakhir digunakan. Ini juga mencakup penggunaan alat ketat (`strict: true` pada alat), yang menggunakan pipeline grammar yang sama. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/build-with-claude/structured-outputs#data-retention) | PHI tidak boleh disertakan dalam definisi JSON schema; lihat panduan penanganan PHI. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#phi-handling-guidelines) |

Endpoint yang berlaku:

* `/v1/messages`

Prompt dan respons diproses dengan ZDR saat menggunakan output terstruktur. Prompt dan respons tidak disimpan setelah respons API dikembalikan, kecuali jika [persyaratan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) milik suatu model berlaku, atau jika diperlukan untuk mematuhi hukum atau memerangi penyalahgunaan. Skema JSON itu sendiri di-cache sementara hingga 24 jam sejak penggunaan terakhir untuk tujuan optimasi.

Output terstruktur memenuhi syarat HIPAA, tetapi **PHI tidak boleh disertakan dalam definisi skema JSON**. API mengompilasi skema JSON menjadi tata bahasa yang di-cache secara terpisah dari konten pesan, dan skema yang di-cache ini tidak menerima perlindungan PHI yang sama seperti prompt dan respons. Jangan sertakan PHI dalam nama properti skema, nilai `enum`, nilai `const`, atau ekspresi reguler `pattern`. PHI hanya boleh muncul dalam konten pesan (prompt dan respons), di mana PHI dilindungi berdasarkan perlindungan HIPAA.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Menggunakan skema JSON mentah untuk output terstruktur" icon="code-brackets" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/raw-json-schema">
    Kirim skema dari file, spesifikasi OpenAPI, atau kode.
  </Card>

  <Card title="Mengekstrak data dengan output terstruktur" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/extract-data">
    Ubah teks tidak terstruktur menjadi bidang bertipe.
  </Card>

  <Card title="Mengklasifikasikan konten dengan output terstruktur" icon="list" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/classify-content">
    Kelompokkan konten ke dalam kategori.
  </Card>

  <Card title="Memformat respons API dengan output terstruktur" icon="code" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/format-api-responses">
    Hasilkan respons yang siap untuk API.
  </Card>

  <Card title="Aturan skema output terstruktur" icon="check" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules">
    Fitur JSON Schema yang didukung, urutan properti, batas kompleksitas, dan kompilasi skema.
  </Card>

  <Card title="Helper SDK untuk output terstruktur" icon="terminal" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/sdk-helpers">
    Cara SDK mentransformasi skema, serta opsi Java, PHP, dan Ruby.
  </Card>

  <Card title="Pemecahan masalah output terstruktur" icon="wrench" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting">
    Perbaiki JSON yang terpotong, kesalahan skema, dan nilai yang tidak terduga.
  </Card>

  <Card title="Penggunaan alat dengan Claude" icon="wrench" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview">
    Hubungkan Claude ke alat dan API eksternal. Pelajari di mana alat dijalankan dan bagaimana loop agentik bekerja.
  </Card>
</CardGroup>
