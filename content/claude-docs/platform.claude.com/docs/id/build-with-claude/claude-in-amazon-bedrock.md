---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock
fetched_at: 2026-12-02T02:18:14.112616Z
sha256: 3414fdc2423d760ba4edacda2654bd9b616c311433c1962c2183401bfb70a2b2
---

---
title: Claude di Amazon Bedrock (bedrock-mantle)
url: https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock
description: Panggil Claude melalui Messages API pada endpoint bedrock-mantle milik Amazon Bedrock, dengan autentikasi, penagihan, dan batas keamanan native AWS.
---

Panduan ini memandu Anda dalam menyiapkan dan melakukan panggilan API ke Claude di Amazon Bedrock. Claude di Amazon Bedrock berjalan pada infrastruktur yang dikelola AWS dengan akses operator nol: personel Anthropic tidak memiliki akses ke infrastruktur inferensi. Anda dapat membangun aplikasi sensitif sepenuhnya di dalam batas keamanan AWS, dengan bentuk Messages API yang sama dengan yang Anda gunakan pada Claude API.

<Note>
  Halaman ini membahas Claude di Amazon Bedrock, yang menyajikan Claude melalui Messages API di `/anthropic/v1/messages` pada endpoint `bedrock-mantle`. Endpoint tersebut berjalan pada infrastruktur yang dikelola AWS. API `InvokeModel` dan `Converse`, pada endpoint `bedrock-runtime`, didokumentasikan di [Claude di Amazon Bedrock (`bedrock-runtime`)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy). Untuk alternatif yang dioperasikan Anthropic di AWS dengan penagihan AWS Marketplace, lihat [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws).
</Note>

## Akses

Amazon Bedrock menetapkan kriteria akses untuk setiap model Claude secara individual. Claude Fable 5.1, Claude Fable 5, Claude Opus 4.8, Claude Sonnet 5, Claude Opus 4.7, dan Claude Haiku 4.5 terbuka untuk semua pelanggan Amazon Bedrock. Untuk kriteria model lainnya, periksa [akses model Amazon Bedrock](https://console.aws.amazon.com/bedrock/home#/modelaccess) di konsol AWS. Untuk ketersediaan region, lihat [Region](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#regions).

## Prasyarat

Sebelum memulai, pastikan Anda memiliki:

* Akun AWS dengan [akses model Amazon Bedrock](https://console.aws.amazon.com/bedrock/home#/modelaccess) yang diaktifkan untuk model Claude yang ingin Anda gunakan
* [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) yang telah diinstal dan dikonfigurasi (opsional, untuk manajemen kredensial)

## Autentikasi

Claude di Amazon Bedrock mendukung tiga jalur autentikasi. Pilih yang paling sesuai dengan persyaratan keamanan Anda.

### Peran layanan Bedrock (direkomendasikan)

Gunakan peran layanan Bedrock dengan kunci yang dikelola AWS untuk akses jangka panjang yang paling aman:

<Steps>
  <Step title="Admin: sediakan peran layanan">
    Administrator AWS menyediakan peran layanan Bedrock dan memberikan izin `iam:PassRole` kepada developer pada ARN peran layanan tersebut.
  </Step>

  <Step title="Developer: teruskan peran">
    Saat Anda memanggil API, Bedrock mengambil (assume) peran layanan tersebut atas nama Anda. Lihat [dokumentasi Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-mantle.html) untuk cara mengaitkan peran dengan permintaan Anda.
  </Step>
</Steps>

### Peran IAM yang diasumsikan

Untuk akses terfederasi identitas dengan sesi maksimum 12 jam:

<Steps>
  <Step title="Admin: konfigurasikan peran IAM">
    Buat peran IAM yang dibatasi cakupannya pada model Claude Anda. Kebijakan kepercayaan menyebutkan penyedia identitas Anda (SAML, OIDC, atau AWS Identity Center). Kebijakan izin memberikan `bedrock-mantle:CreateInference` hanya pada ARN model yang diizinkan.
  </Step>

  <Step title="Developer: autentikasi dan ambil peran">
    Lakukan autentikasi melalui penyedia identitas perusahaan Anda, lalu ambil peran IAM tersebut. AWS STS menerbitkan kredensial sementara yang digunakan SDK atau CLI untuk menandatangani permintaan.
  </Step>
</Steps>

### Bearer token

Bearer token memungkinkan Anda memanggil endpoint tanpa menandatangani permintaan dengan kredensial AWS. AWS menyebut token ini sebagai kunci API Amazon Bedrock. AWS merekomendasikan penandatanganan dengan kredensial AWS sementara jika memungkinkan, sehingga bearer token adalah jalur yang paling tidak disarankan di antara ketiga jalur autentikasi. Gunakan bearer token jika perangkat lunak Anda tidak dapat menandatangani permintaan.

Bearer token tersedia dalam dua jenis:

| Aspek | Jangka pendek | Jangka panjang |
| ----- | ----- | ----- |
| **Masa berlaku** | Hingga 12 jam, atau hingga sesi AWS yang membuatnya berakhir, mana yang lebih dulu | Hingga tanggal kedaluwarsanya. Jika tidak memilikinya, token tidak pernah kedaluwarsa. |
| **Izin** | Izin dari identitas IAM yang membuatnya | Izin dari pengguna IAM pemilik token tersebut |
| **Catatan** | Hanya berfungsi di region AWS tempat Anda membuatnya | Direkomendasikan oleh AWS hanya untuk eksplorasi |

Untuk kedua jenis, identitas IAM yang izinnya dibawa oleh token memerlukan izin `bedrock-mantle:CallWithBearerToken` dan `bedrock-mantle:CreateInference`.

Untuk menggunakan bearer token:

<Steps>
  <Step title="Buat token">
    Buat salah satu jenis token di konsol Amazon Bedrock. Anda juga dapat membuat token jangka pendek dengan salah satu pustaka pembuat token dari AWS. Untuk petunjuknya, lihat [API keys](https://docs.aws.amazon.com/bedrock/latest/userguide/api-keys.html) di Amazon Bedrock User Guide.
  </Step>

  <Step title="Kirim token">
    Cara Anda mengirim token bergantung pada cara Anda memanggil endpoint:

    * **Dengan SDK:** Atur variabel lingkungan `AWS_BEARER_TOKEN_BEDROCK`. Untuk cara klien menemukan kredensial, lihat [Membuat permintaan pertama Anda](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#making-your-first-request).
    * **Dengan permintaan HTTP langsung:** Alih-alih menandatangani setiap permintaan, teruskan token dalam header `x-api-key` atau sebagai `Authorization: Bearer <token>`. Hilangkan bagian penandatanganan permintaan, seperti header `x-amz-security-token` serta opsi `--aws-sigv4` dan `-u` pada cURL.
  </Step>
</Steps>

#### Blokir bearer token jangka panjang

Administrator dapat mencegah pengguna IAM memanggil Amazon Bedrock dengan token jangka panjang. Token berfungsi pada kedua endpoint Amazon Bedrock, dan setiap endpoint memiliki tindakan IAM dan kunci kondisi tersendiri:

| Endpoint | Tindakan yang ditolak | Kunci kondisi |
| ----- | ----- | ----- |
| `bedrock-mantle` | `bedrock-mantle:CallWithBearerToken` | `bedrock-mantle:bearerTokenType` |
| `bedrock-runtime` | `bedrock:CallWithBearerToken` | `bedrock:bearerTokenType` |

Tulis kebijakan dengan satu pernyataan Deny untuk setiap endpoint. Pada setiap pernyataan, atur `Resource` ke `*`, dan gunakan `StringEquals` untuk mensyaratkan bahwa kunci kondisi bernilai `LONG_TERM`.

Tempat Anda melampirkan kebijakan menentukan token mana yang diblokirnya:

* **Satu pengguna IAM:** Kebijakan memblokir token milik pengguna tersebut. Konsol Amazon Bedrock membuat pengguna IAM baru untuk setiap token jangka panjang, sehingga cara ini tidak mencakup token yang dibuat di sana di kemudian hari.
* **Akun anggota di AWS Organizations:** Sebagai service control policy (SCP), kebijakan memblokir token dari setiap pengguna IAM di akun tersebut, termasuk pengguna baru.

Kebijakan ini memblokir penggunaan token jangka panjang, bukan pembuatannya. Untuk contoh kebijakan ini dan kebijakan yang mengontrol pembuatan token, lihat [Control permissions for generating and using Amazon Bedrock API keys](https://docs.aws.amazon.com/bedrock/latest/userguide/api-keys-permissions.html) di Amazon Bedrock User Guide.

## Instal SDK

[SDK klien](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) mendukung Claude di Amazon Bedrock melalui paket atau modul khusus Bedrock.

<Tabs>
  <Tab title="Python">
    ```bash
    pip install -U "anthropic[bedrock]"
    ```
  </Tab>

  <Tab title="TypeScript">
    ```bash
    npm install @anthropic-ai/bedrock-sdk
    ```
  </Tab>

  <Tab title="C#">
    ```bash
    dotnet add package Anthropic.Bedrock
    ```
  </Tab>

  <Tab title="Go">
    ```bash
    go get github.com/anthropics/anthropic-sdk-go/v2/bedrock
    ```
  </Tab>

  <Tab title="Java">
    <Tabs>
      <Tab title="Gradle">
        ```kotlin
        implementation("com.anthropic:anthropic-java:3.16.0")
        implementation("com.anthropic:anthropic-java-bedrock:3.16.0")
        ```
      </Tab>

      <Tab title="Maven">
        ```xml
        <dependency>
            <groupId>com.anthropic</groupId>
            <artifactId>anthropic-java</artifactId>
            <version>3.16.0</version>
        </dependency>
        <dependency>
            <groupId>com.anthropic</groupId>
            <artifactId>anthropic-java-bedrock</artifactId>
            <version>3.16.0</version>
        </dependency>
        ```
      </Tab>
    </Tabs>
  </Tab>

  <Tab title="PHP">
    ```bash
    composer require anthropic-ai/sdk aws/aws-sdk-php
    ```
  </Tab>

  <Tab title="Ruby">
    ```bash
    bundle add anthropic
    bundle add aws-sdk-core
    ```
  </Tab>
</Tabs>

## Membuat permintaan pertama Anda

Endpoint mengikuti pola `https://bedrock-mantle.{region}.api.aws/anthropic/v1/messages`. Endpoint ini menggunakan streaming SSE standar dan bentuk body permintaan yang sama dengan Claude API.

Teruskan region saat Anda membuat klien, atau atur variabel lingkungan `AWS_REGION`. Jika Anda tidak melakukan keduanya, SDK Python, TypeScript, C#, Go, PHP, dan Ruby mencoba `AWS_DEFAULT_REGION`. SDK Java hanya membaca lingkungan saat Anda memanggil `BedrockMantleBackend.fromEnv()`, yang menggunakan [rantai penyedia AWS Region default](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/region-selection.html). Rantai tersebut juga memeriksa file konfigurasi AWS dan metadata instans EC2 Anda.

Untuk kredensial, klien menggunakan apa yang Anda teruskan saat membuatnya. Jika tidak, variabel lingkungan `AWS_BEARER_TOKEN_BEDROCK` lebih diprioritaskan daripada rantai kredensial AWS milik klien, yang mencakup variabel lingkungan `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, dan `AWS_SESSION_TOKEN`.

<Tabs>
  <Tab title="cURL">
    ```bash
    curl https://bedrock-mantle.us-east-1.api.aws/anthropic/v1/messages \
      --aws-sigv4 "aws:amz:us-east-1:bedrock-mantle" \
      -u "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
      -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
      -H "content-type: application/json" \
      -H "anthropic-version: 2026-10-21" \
      -d '{
        "model": "anthropic.claude-opus-5-5",
        "max_tokens": 1024,
        "messages": [
          {"role": "user", "content": "Hello, Claude"}
        ]
      }'
    ```
  </Tab>

  <Tab title="CLI">
    CLI `ant` tidak mendukung Amazon Bedrock. Gunakan cURL atau SDK.
  </Tab>

  <Tab title="Python">
    ```python
    from anthropic import AnthropicBedrockMantle

    client = AnthropicBedrockMantle(aws_region="us-east-1")

    message = client.messages.create(
        model="anthropic.claude-opus-5-5",
        max_tokens=1024,
        messages=[{"role": "user", "content": "Hello, Claude"}],
    )

    print(next(block.text for block in message.content if block.type == "text"))
    ```
  </Tab>

  <Tab title="TypeScript">
    ```typescript
    import { AnthropicBedrockMantle } from "@anthropic-ai/bedrock-sdk";

    const client = new AnthropicBedrockMantle({
      awsRegion: "us-east-1"
    });

    const message = await client.messages.create({
      model: "anthropic.claude-opus-5-5",
      max_tokens: 1024,
      messages: [{ role: "user", content: "Hello, Claude" }]
    });

    const textBlock = message.content.find((block) => block.type === "text");
    if (textBlock) {
      console.log(textBlock.text);
    }
    ```
  </Tab>

  <Tab title="C#">
    ```csharp
    using Anthropic.Bedrock;
    using Anthropic.Models.Messages;

    var client = new AnthropicBedrockMantleClient(new() { AwsRegion = "us-east-1" });

    var message = await client.Messages.Create(new()
    {
        Model = "anthropic.claude-opus-5-5",
        MaxTokens = 1024,
        Messages = [new UserMessageParam { Content = "Hello, Claude" }],
    });

    foreach (var item in message.Content)
    {
        if (item.Value is TextBlock block)
        {
            Console.WriteLine(block.Text);
            break;
        }
    }
    ```
  </Tab>

  <Tab title="Go">
    ```go
    import (
    	"context"
    	"fmt"

    	"github.com/anthropics/anthropic-sdk-go/v2"
    	"github.com/anthropics/anthropic-sdk-go/v2/bedrock"
    )

    func main() {
    	client, err := bedrock.NewMantleClient(
    		context.Background(),
    		bedrock.MantleClientConfig{AWSRegion: "us-east-1"},
    	)
    	if err != nil {
    		panic(err)
    	}

    	message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
    		Model:     "anthropic.claude-opus-5-5",
    		MaxTokens: 1024,
    		Messages: []anthropic.MessageParam{
    			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, Claude")),
    		},
    	})
    	if err != nil {
    		panic(err)
    	}

    	for _, block := range message.Content {
    		if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
    			fmt.Println(textBlock.Text)
    			break
    		}
    	}
    }
    ```
  </Tab>

  <Tab title="Java">
    ```java
    import com.anthropic.bedrock.backends.BedrockMantleBackend;
    import com.anthropic.client.AnthropicClient;
    import com.anthropic.client.okhttp.AnthropicOkHttpClient;
    import com.anthropic.models.messages.ContentBlock;
    import com.anthropic.models.messages.Message;
    import com.anthropic.models.messages.MessageCreateParams;

    void main() {
        AnthropicClient client = AnthropicOkHttpClient.builder()
            .backend(BedrockMantleBackend.fromEnv())
            .build();

        Message message = client.messages().create(
            MessageCreateParams.builder()
                .model("anthropic.claude-opus-5-5")
                .maxTokens(1024)
                .addUserMessage("Hello, Claude")
                .build()
        );

        message.content().stream()
            .filter(ContentBlock::isText)
            .findFirst()
            .ifPresent(block -> IO.println(block.asText().text()));
    }
    ```
  </Tab>

  <Tab title="PHP">
    ```php
    use Anthropic\Bedrock\MantleClient;

    $client = new MantleClient(awsRegion: 'us-east-1');

    $message = $client->messages->create(
        model: 'anthropic.claude-opus-5-5',
        maxTokens: 1024,
        messages: [
            ['role' => 'user', 'content' => 'Hello, Claude'],
        ],
    );

    echo array_find($message->content, fn ($block) => $block->type === 'text')->text;
    ```
  </Tab>

  <Tab title="Ruby">
    ```ruby
    require "anthropic"

    client = Anthropic::BedrockMantleClient.new(aws_region: "us-east-1")

    message = client.messages.create(
      model: "anthropic.claude-opus-5-5",
      max_tokens: 1024,
      messages: [{role: "user", content: "Hello, Claude"}]
    )

    text_block = message.content.grep(Anthropic::Models::TextBlock).first
    puts text_block.text if text_block
    ```
  </Tab>
</Tabs>

<Tip>
  Anda juga dapat membuat klien standar dengan `Anthropic` (go: `anthropic.NewClient()`; java: `AnthropicOkHttpClient.builder()`; csharp: `AnthropicClient`; php: `Anthropic\Client`; ruby: `Anthropic::Client`): atur `base_url` (typescript: `baseURL`; go: `option.WithBaseURL()`; java: `.baseUrl()`; csharp: `BaseUrl`; php: `baseUrl`) ke `https://bedrock-mantle.{region}.api.aws/anthropic` dan teruskan bearer token Anda sebagai `api_key` (typescript, php: `apiKey`; go: `option.WithAPIKey()`; java: `.apiKey()`; csharp: `ApiKey`). Jalur ini hanya mendukung autentikasi bearer token. Penandatanganan SigV4 memerlukan `AnthropicBedrockMantle` (csharp: `AnthropicBedrockMantleClient`; go: `bedrock.NewMantleClient()`; java: `BedrockMantleBackend`; php: `MantleClient`; ruby: `Anthropic::BedrockMantleClient`).
</Tip>

## Model yang didukung

ID model di Claude di Amazon Bedrock memiliki prefiks penyedia `anthropic.`. Untuk kemampuan dan perilaku model, lihat [Ikhtisar model](https://platform.claude.com/docs/id/models/overview). Claude Fable 5.2 dan Claude Mythos 5.2 tidak tersedia di Claude di Amazon Bedrock. Amazon Bedrock menyajikannya hanya pada endpoint `bedrock-runtime`. Untuk ID model keduanya, lihat [ID model API](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#api-model-ids). Untuk melihat endpoint mana yang menyajikan setiap model, lihat [Endpoint availability by models](https://docs.aws.amazon.com/bedrock/latest/userguide/models-endpoint-availability.html) di dokumentasi AWS.

| Model | Model ID | Access |
| :---- | :---- | :---- |
| Claude Fable 5.1 | `anthropic.claude-fable-5-1` | Open |
| Claude Mythos 5.1 ([limited availability](https://support.claude.com/en/articles/14604842)) | `anthropic.claude-mythos-5-1` | Active (verification required) |
| Claude Fable 5 | `anthropic.claude-fable-5` | Open |
| Claude Mythos 5 ([limited availability](https://support.claude.com/en/articles/14604842)) | `anthropic.claude-mythos-5` | Active (verification required) |
| Claude Opus 5.5 | `anthropic.claude-opus-5-5` | [See Access](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#access) |
| Claude Opus 5 | `anthropic.claude-opus-5` | [See Access](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#access) |
| Claude Opus 4.8 | `anthropic.claude-opus-4-8` | Open |
| Claude Opus 4.7 | `anthropic.claude-opus-4-7` | Open |
| Claude Sonnet 5.5 | `anthropic.claude-sonnet-5-5` | [See Access](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#access) |
| Claude Sonnet 5 | `anthropic.claude-sonnet-5` | Open |
| Claude Haiku 5.5 | `anthropic.claude-haiku-5-5` | [See Access](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#access) |
| Claude Haiku 4.5 | `anthropic.claude-haiku-4-5` | Open |

Gunakan versi terbaru Claude Code dengan Claude di Amazon Bedrock; jalankan `claude update` untuk memperbarui.

Biarkan Claude Code memigrasikan kode Anda ke model yang lebih baru

```text
/claude-api migrate proyek ini ke model Claude Opus terbaru
```

## Dukungan fitur

Untuk daftar fitur lengkap beserta ketersediaannya di Amazon Bedrock, lihat [Ikhtisar fitur](https://platform.claude.com/docs/id/build-with-claude/overview).

### Sorotan fitur yang didukung

* [Messages API](https://platform.claude.com/docs/id/api/messages/create) (`/anthropic/v1/messages`)
* [Caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching)
* [Pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking)
* [Penggunaan alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview), termasuk [alat Bash](https://platform.claude.com/docs/id/agents-and-tools/tool-use/bash-tool), [alat penggunaan browser](https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-tool), [alat penggunaan komputer](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool), [alat memori](https://platform.claude.com/docs/id/agents-and-tools/tool-use/memory-tool), dan [alat editor teks](https://platform.claude.com/docs/id/agents-and-tools/tool-use/text-editor-tool)
* [Sitasi](https://platform.claude.com/docs/id/build-with-claude/citations)
* [Output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs)

### Claude Managed Agents

[Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) tersedia di Amazon Bedrock, tempat AWS mengoperasikan dan menagihnya. Anda mengirim permintaan ke Amazon Bedrock dan menandatanganinya dengan kredensial AWS Anda. Alat bawaan agen berjalan di akun AWS Anda sendiri atau di mesin Anda sendiri.

Untuk menyiapkan akun AWS Anda, membuat agen, dan menjalankan sesi, lihat [dokumentasi AWS untuk Amazon Bedrock](https://docs.aws.amazon.com/bedrock/). Dokumentasi AWS juga mencantumkan perbedaan API di Amazon Bedrock dibandingkan layanan yang di-host Anthropic.

Claude Managed Agents di Amazon Bedrock bekerja dengan layanan AWS lainnya. Saat alat bawaan agen berjalan di Amazon Bedrock AgentCore Runtime di akun AWS Anda, setiap sesi mendapatkan container-nya sendiri. Agen mengakses alat MCP melalui Amazon Bedrock AgentCore Gateway, yang mengontrol akses dengan peran IAM yang Anda tentukan. Anda dapat menggunakan Amazon EventBridge untuk menjalankan agen sesuai jadwal. Untuk detail integrasi, lihat dokumentasi AWS.

Tabel di bawah [Region](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#regions) mencakup Messages API. Bagian yang sama mencantumkan region AWS tempat Claude Managed Agents tersedia.

#### Default kebijakan izin

Di Amazon Bedrock, toolset agen dan toolset MCP mendapatkan [kebijakan izin](https://platform.claude.com/docs/id/managed-agents/permission-policies) default-nya sendiri, yang sama untuk keduanya. Sebuah toolset tidak memiliki kebijakan izin ketika [kolom `default_config`](https://platform.claude.com/docs/id/managed-agents/permission-policies#set-a-policy-for-a-toolset)-nya tidak menyebutkan kebijakan apa pun atau dihilangkan.

* Toolset agen atau toolset MCP yang dikirim oleh sebuah permintaan tanpa kebijakan izin mendapatkan [kebijakan `auto`](https://platform.claude.com/docs/id/managed-agents/permission-policies#let-the-server-evaluate-each-call-with-auto), atau `always_ask` jika `auto` tidak tersedia.
* Dalam respons terhadap permintaan yang mengirim toolset tersebut, `default_config.permission_policy`-nya menunjukkan kebijakan mana dari keduanya yang didapatkan toolset.
* [Entri `configs`](https://platform.claude.com/docs/id/managed-agents/permission-policies#override-an-individual-tool-policy) yang tidak menyebutkan kebijakan mendapatkan kebijakan yang dimiliki `default_config` toolset-nya saat toolset disimpan.
* Saat Anda membaca kembali agen, entri tersebut menampilkan kebijakan itu. Jika Anda mengirim kembali alat-alat tersebut dan hanya mengubah `default_config`, entri tetap memiliki kebijakan itu. Entri yang dikirim lagi tanpa kebijakan akan mengambil kebijakan yang saat itu dimiliki `default_config`.
* Dengan `always_ask`, tidak ada panggilan yang berjalan tanpa persetujuan Anda, dan dengan `auto`, suatu panggilan dapat menunggu persetujuan tersebut atau ditolak. Klien yang ditulis untuk Claude API, tempat panggilan toolset agen tidak dijeda secara default, sebaiknya menangani permintaan konfirmasi di sini: lihat [Merespons permintaan konfirmasi](https://platform.claude.com/docs/id/managed-agents/permission-policies#respond-to-confirmation-requests).
* Dengan `auto`, panggilan dari alat yang ditambahkan server MCP di kemudian hari dievaluasi seperti panggilan lainnya dan dapat berjalan tanpa persetujuan Anda. Jika seseorang harus menyetujui panggilan sebuah toolset, tetapkan `default_config.permission_policy`-nya ke `always_ask`. Tetapkan juga `always_ask` pada setiap entri `configs` yang menampilkan kebijakan lain saat Anda membaca kembali agen, karena kebijakan milik entri itu sendiri menimpa kebijakan toolset-nya.
* Untuk agen yang Anda buat di konsol Amazon Bedrock, lihat [dokumentasi AWS](https://docs.aws.amazon.com/bedrock/) untuk nilai yang ditetapkan konsol.

### Fitur yang tidak didukung

* Sumber input (sumber URL untuk gambar dan dokumen, Files API)
* Alat sisi server (eksekusi kode, pencarian web, pengambilan web, advisor)
* Infrastruktur agen (Agent Skills, konektor MCP, pemanggilan alat terprogram)
* Endpoint API (Message Batches, Models, Admin, Compliance, Usage and Cost)
* Fallback sisi server ([parameter `fallbacks`](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#server-side-fallback); gunakan [pola fallback sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#client-side-fallback) sebagai gantinya)

## Region

Claude di Amazon Bedrock tersedia di region AWS berikut. Amazon Bedrock menawarkan dua jenis endpoint:

* **Global:** perutean dinamis di seluruh region yang tersedia untuk ketersediaan maksimum. Tanpa premi harga.
* **Regional:** endpoint mengarah ke satu region AWS yang Anda tentukan, untuk kebutuhan residensi data. Endpoint regional dikenakan premi harga 10 persen dibandingkan endpoint global. Untuk merutekan ke beberapa region dalam satu wilayah geografis, gunakan [profil inferensi](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html) (US, EU, JP, atau AU). Region yang ditandai **Hanya dalam region** dalam tabel mendukung perutean langsung ke satu region tanpa profil inferensi.

Endpoint global tersedia untuk Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5, dan Claude Haiku 4.5.

| Region AWS | Lokasi | Jenis endpoint |
| ----- | ----- | ----- |
| `af-south-1` | Afrika (Cape Town) | Global |
| `ap-northeast-1` | Asia Pasifik (Tokyo) | Global, JP, Hanya dalam region |
| `ap-northeast-2` | Asia Pasifik (Seoul) | Global |
| `ap-northeast-3` | Asia Pasifik (Osaka) | Global, JP |
| `ap-south-1` | Asia Pasifik (Mumbai) | Global |
| `ap-south-2` | Asia Pasifik (Hyderabad) | Global |
| `ap-southeast-1` | Asia Pasifik (Singapura) | Global |
| `ap-southeast-2` | Asia Pasifik (Sydney) | Global, AU |
| `ap-southeast-3` | Asia Pasifik (Jakarta) | Global |
| `ap-southeast-4` | Asia Pasifik (Melbourne) | Global, AU, Hanya dalam region |
| `ca-central-1` | Kanada (Tengah) | Global, US |
| `ca-west-1` | Kanada Barat (Calgary) | Global |
| `eu-central-1` | Eropa (Frankfurt) | Global, EU |
| `eu-central-2` | Eropa (Zurich) | Global, EU |
| `eu-north-1` | Eropa (Stockholm) | Global, EU, Hanya dalam region |
| `eu-south-1` | Eropa (Milan) | Global, EU |
| `eu-south-2` | Eropa (Spanyol) | Global, EU |
| `eu-west-1` | Eropa (Irlandia) | Global, EU, Hanya dalam region |
| `eu-west-2` | Eropa (London) | Global, EU |
| `eu-west-3` | Eropa (Paris) | Global, EU |
| `il-central-1` | Israel (Tel Aviv) | Global |
| `me-central-1` | Timur Tengah (UEA) | Global |
| `sa-east-1` | Amerika Selatan (São Paulo) | Global |
| `us-east-1` | AS Timur (Virginia Utara) | Global, US, Hanya dalam region |
| `us-east-2` | AS Timur (Ohio) | Global, US, Hanya dalam region |
| `us-west-1` | AS Barat (California Utara) | Global, US |
| `us-west-2` | AS Barat (Oregon) | Global, US, Hanya dalam region |

Claude Managed Agents tersedia di region AWS berikut:

* `ap-northeast-1`
* `ap-northeast-2`
* `ap-south-1`
* `ap-southeast-1`
* `ap-southeast-2`
* `ca-central-1`
* `eu-central-1`
* `eu-north-1`
* `eu-west-1`
* `eu-west-2`
* `sa-east-1`
* `us-east-1`
* `us-east-2`
* `us-west-2`

## Kuota

Kuota default adalah 2 juta token input per menit (TPM). Anda dapat meminta hingga 5 juta TPM input dan 500.000 TPM output tanpa persetujuan tambahan dari Anthropic. AWS memberlakukan batas requests-per-minute (RPM) di sisi Bedrock; hubungi AWS Support untuk penyesuaian RPM.

## Retensi data

Amazon Bedrock mengatur penanganan data untuk Claude di Amazon Bedrock. Untuk detailnya, lihat [Perlindungan data di Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html).

## Pemantauan dan logging

Claude di Amazon Bedrock mengirimkan log ke CloudWatch dan CloudTrail. Anthropic merekomendasikan untuk menyimpan log aktivitas setidaknya secara bergulir selama 30 hari untuk memahami pola penggunaan dan menyelidiki potensi masalah.

## Dukungan

Untuk dukungan, hubungi AWS Support atau tim akun AWS Anda. Sertakan ID akun AWS Anda dan `request-id` dari respons API yang gagal.
