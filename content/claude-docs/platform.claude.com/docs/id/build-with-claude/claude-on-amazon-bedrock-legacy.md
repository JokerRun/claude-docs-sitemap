---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 6254c99ebc25b7511fcd85c404aae6877c127b7fd8614f7d183a5c33e5d3c297
---

---
title: Claude di Amazon Bedrock (bedrock-runtime)
url: https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy
description: Gunakan model Claude di endpoint bedrock-runtime Amazon Bedrock, melalui API InvokeModel dan Converse.
---

Halaman ini membahas endpoint `bedrock-runtime` Amazon Bedrock: API `InvokeModel` dan `Converse`, dengan encoding event-stream AWS. Untuk model yang tersedia di endpoint `bedrock-mantle`, lihat [Claude di Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock), yang menggunakan Messages API di `/anthropic/v1/messages` dengan streaming SSE. Untuk alternatif yang dioperasikan Anthropic dengan penagihan AWS Marketplace dan akses fitur yang biasanya di hari yang sama, lihat [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws). Pengguna Bedrock yang sudah ada dapat mengikuti [panduan migrasi](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#migrating-from-amazon-bedrock).

<Warning>
  Versi terbaru SDK mengirimkan versi API `2026-10-21` secara default, termasuk melalui Amazon Bedrock. Model bernomor 4.6 atau lebih rendah dalam tabel model di halaman ini tidak mendukung `2026-10-21` di Bedrock, dan permintaan ke model tersebut yang mengirimkannya dapat mengembalikan error 400. Jika Anda memanggil model tersebut melalui SDK, tetap gunakan versi SDK yang Anda gunakan saat ini, dan kunci (pin) versi tersebut di tempat Anda menginstalnya agar instalasi berikutnya tidak meng-upgrade-nya. Jika Anda memanggil `InvokeModel` melalui SDK AWS seperti Boto3, Anda sendiri yang menetapkan `anthropic_version` dalam isi permintaan. Default baru Anthropic SDK tidak berlaku untuk permintaan tersebut.

  Untuk menginstal SDK untuk model-model ini, gunakan perintah di [Instal SDK untuk mengakses Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#install-an-sdk-for-accessing-bedrock), yang menginstal versi mayor terakhir sebelum versi API `2026-10-21`.
</Warning>

Memanggil Claude melalui Bedrock sedikit berbeda dari cara Anda memanggil Claude di Claude API secara langsung. Panduan ini memandu Anda menyelesaikan panggilan API ke Claude di Bedrock menggunakan salah satu [SDK klien](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) Anthropic.

Perhatikan bahwa panduan ini mengasumsikan Anda telah mendaftar untuk [akun AWS](https://portal.aws.amazon.com/billing/signup) dan mengonfigurasi akses terprogram.

## Instal dan konfigurasikan AWS CLI

1. [Instal versi AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html) pada atau lebih baru dari versi `2.13.23`.
2. Konfigurasikan kredensial AWS Anda menggunakan perintah AWS configure (lihat [Mengonfigurasi AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html)) atau temukan kredensial Anda dengan membuka **Command line or programmatic access** di dalam dasbor AWS Anda dan mengikuti petunjuk di jendela modal.
3. Verifikasi bahwa kredensial Anda berfungsi:

```bash AWS CLI
aws sts get-caller-identity
```

## Instal SDK untuk mengakses Bedrock

[SDK klien](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) Anthropic mendukung Bedrock. Anda juga dapat menggunakan SDK AWS seperti `boto3` secara langsung.

<Tabs>
  <Tab title="Python">
    ```bash
    pip install -U "anthropic[bedrock]<2"
    ```
  </Tab>

  <Tab title="TypeScript">
    ```bash
    npm install @anthropic-ai/bedrock-sdk@0
    ```

    Contoh di [Daftar model yang tersedia](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#list-available-models) juga memerlukan klien Bedrock dari AWS. Instal dengan `npm install @aws-sdk/client-bedrock`.
  </Tab>

  <Tab title="C#">
    ```bash
    dotnet add package Anthropic.Bedrock --version 0.14.1
    ```

    Jika proyek Anda juga mereferensikan paket `Anthropic`, pertahankan di bawah versi 13.

    Tetapkan variabel lingkungan `AWS_REGION`, karena versi ini tidak dapat menggunakan region dari file konfigurasi AWS Anda.

    Contoh di [Daftar model yang tersedia](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#list-available-models) juga memerlukan klien Bedrock dari AWS. Instal dengan `dotnet add package AWSSDK.Bedrock`.
  </Tab>

  <Tab title="Go">
    ```bash
    go get github.com/anthropics/anthropic-sdk-go/bedrock
    ```

    Contoh di [Daftar model yang tersedia](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#list-available-models) juga memerlukan klien Bedrock dari AWS. Instal dengan `go get github.com/aws/aws-sdk-go-v2/service/bedrock`.
  </Tab>

  <Tab title="Java">
    <CodeGroup exclude="shell, python, typescript, csharp, go, php, ruby">
      ```groovy Gradle
      implementation("com.anthropic:anthropic-java:2.+")
      implementation("com.anthropic:anthropic-java-bedrock:2.+")
      ```

      ```xml Maven
      <dependency>
          <groupId>com.anthropic</groupId>
          <artifactId>anthropic-java</artifactId>
          <version>[2.0.0,3.0.0)</version>
      </dependency>
      <dependency>
          <groupId>com.anthropic</groupId>
          <artifactId>anthropic-java-bedrock</artifactId>
          <version>[2.0.0,3.0.0)</version>
      </dependency>
      ```

      ```java Java
      import com.anthropic.client.AnthropicClient;
      import com.anthropic.client.okhttp.AnthropicOkHttpClient;
      import com.anthropic.bedrock.backends.BedrockBackend;
      import com.anthropic.models.messages.MessageCreateParams;
      import com.anthropic.models.messages.Message;

      void main() {
          AnthropicClient client = AnthropicOkHttpClient.builder()
              .backend(BedrockBackend.fromEnv())
              .build();

          MessageCreateParams params = MessageCreateParams.builder()
              .model("global.anthropic.claude-opus-4-6-v1")
              .maxTokens(1024L)
              .addUserMessage("What is the capital of France?")
              .build();

          Message response = client.messages().create(params);
          response.content().stream()
              .flatMap(block -> block.text().stream())
              .forEach(textBlock -> IO.println(textBlock.text()));
      }
      ```
    </CodeGroup>

    Contoh di [Daftar model yang tersedia](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#list-available-models) juga memerlukan klien Bedrock dari AWS. Tambahkan `software.amazon.awssdk:bedrock` ke build Anda.
  </Tab>

  <Tab title="PHP">
    ```bash
    composer require "anthropic-ai/sdk:<1.0" aws/aws-sdk-php
    ```
  </Tab>

  <Tab title="Ruby">
    ```bash
    # Gemfile
    gem "anthropic", "~> 1.0"
    gem "aws-sdk-bedrockruntime"
    ```

    Contoh di [Daftar model yang tersedia](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#list-available-models) juga memerlukan klien Bedrock dari AWS. Tambahkan `gem "aws-sdk-bedrock"` ke `Gemfile` Anda.
  </Tab>

  <Tab title="Rust">
    ```bash
    cargo add anthropic --features bedrock
    cargo add tokio --features macros,rt-multi-thread
    ```

    SDK Rust tidak memiliki versi dari sebelum versi API `2026-10-21`. Untuk memanggil model bernomor 4.6 atau lebih rendah, tetapkan header `anthropic-version` klien ke `bedrock-2023-05-31`.
  </Tab>

  <Tab title="Boto3 (Python)">
    ```bash
    pip install "boto3>=1.28.59"
    ```
  </Tab>
</Tabs>

## Mengakses Bedrock

### Berlangganan model Anthropic

Buka [AWS Console > Bedrock > Akses model](https://console.aws.amazon.com/bedrock/home?region=us-west-2#/modelaccess) dan minta akses ke model Anthropic. Perhatikan bahwa ketersediaan model Anthropic bervariasi menurut region. Lihat [dokumentasi AWS tentang ketersediaan model menurut region](https://docs.aws.amazon.com/bedrock/latest/userguide/models-regions.html) untuk informasi terbaru.

### Retensi data

[Covered Models](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements), termasuk Claude Opus 5.6, memerlukan retensi data selama 30 hari kecuali Anda memenuhi syarat untuk menggunakannya dengan retensi data nol. Jika Anda memerlukan retensi data nol, tanyakan kepada tim akun Anda apakah Anda memenuhi syarat.

Kecuali Anthropic atau AWS telah mengonfirmasi bahwa akun Anda dapat menggunakan Claude Opus 5.6 dengan “zero data retention” (retensi data nol), model tersebut hanya berjalan dalam [mode retensi data](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html) yang menyimpan prompt dan respons, seperti `aws_review`:

* Jika akun Anda sudah mengaktifkan retensi data, misalnya untuk menggunakan Claude Fable, prompt dan respons untuk Claude Opus 5.6 juga disimpan. Pengaturan tersebut berlaku di seluruh akun AWS Anda di setiap region tempat Anda menetapkannya. Sebuah proyek juga dapat memiliki pengaturannya sendiri.
* Jika pengaturan tersebut dinonaktifkan dan akun Anda belum dikonfirmasi untuk retensi data nol, Amazon Bedrock menolak permintaan ke model ini. Untuk mengaktifkan retensi 30 hari, buka kartu model tersebut dari [kartu model Anthropic](https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-anthropic.html) milik AWS dan ikuti petunjuknya.

Jika Anda memenuhi syarat untuk [Enterprise Frontier Safeguards di Amazon Bedrock](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock), penggunaan model ini oleh Anda sendiri dapat memenuhi syarat untuk retensi data nol. Hal tersebut tidak memerlukan bucket Amazon S3. Sebelum Anda mengandalkannya, konfirmasikan kepada AWS bahwa retensi data nol aktif untuk akun Anda. Jika Anda sudah memiliki bucket yang terhubung, tanyakan kepada AWS apakah bucket tersebut menerima data model ini. [Cyber Verification Program memiliki persyaratannya sendiri](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#amazon-bedrock).

Jika Anda memerlukan retensi data nol, tetap gunakan Claude Opus 5.5 hingga tim akun AWS atau Anthropic Anda mengonfirmasi akun Anda.

Di AWS GovCloud (US), Claude Opus 5.6 hanya tersedia dengan retensi data nol, bagi pelanggan yang memenuhi syarat untuk [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview). Anda tidak perlu menyiapkan Enterprise Frontier Safeguards untuk mendapatkan akses ini. Tanyakan kepada tim akun AWS Anda apakah akun Anda dapat menggunakan model tersebut di sana.

### ID model API

Untuk memanggil model, teruskan ID “inference profile” (profil inferensi) model tersebut: prefiks, titik, dan ID model dasar. Misalnya, global.anthropic.claude-opus-5-6 memanggil Claude Opus 5.6. Prefiks menentukan ke mana AWS merutekan permintaan melalui [“cross-region inference” (inferensi lintas region)](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html) (CRIS). Untuk mempelajari bagaimana prefiks memengaruhi perutean dan harga, lihat [Endpoint global versus regional](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#global-vs-regional-endpoints).

Sebagai pengganti ID profil inferensi, Anda dapat meneruskan ARN lengkapnya: `arn:aws:bedrock:{region}:{account-id}:inference-profile/{inference-profile-id}`.

Tabel berikut mencantumkan ID dasar setiap model dan prefiks yang dapat digunakannya:

| Model | Base Bedrock model ID | `global` | `us` | `eu` | `jp` | `au` |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| Claude Fable 5.2 | `anthropic.claude-fable-5-2` | Yes | Yes | No | No | No |
| Claude Mythos 5.2 ([limited availability](https://support.claude.com/articles/14604842)) | `anthropic.claude-mythos-5-2` | Yes | Yes | No | No | No |
| Claude Fable 5.1 | `anthropic.claude-fable-5-1` | Yes | Yes | No | No | No |
| Claude Mythos 5.1 ([limited availability](https://support.claude.com/articles/14604842)) | `anthropic.claude-mythos-5-1` | Yes | Yes | No | No | No |
| Claude Fable 5 | `anthropic.claude-fable-5` | Yes | Yes | No | No | No |
| Claude Opus 5.6 | `anthropic.claude-opus-5-6` | Yes | Yes | No | No | No |
| Claude Opus 5.5 | `anthropic.claude-opus-5-5` | Yes | Yes | Yes | Yes | Yes |
| Claude Opus 5 | `anthropic.claude-opus-5` | Yes | Yes | Yes | No | Yes |
| Claude Opus 4.8 | `anthropic.claude-opus-4-8` | Yes | Yes | Yes | Yes | Yes |
| Claude Opus 4.7 | `anthropic.claude-opus-4-7` | Yes | Yes | Yes | Yes | Yes |
| Claude Opus 4.6 | `anthropic.claude-opus-4-6-v1` | Yes | Yes | Yes | No | Yes |
| Claude Opus 4.5 ([deprecated](https://platform.claude.com/docs/id/about-claude/model-deprecations)) | `anthropic.claude-opus-4-5-20251101-v1:0` | Yes | Yes | Yes | No | No |
| Claude Opus 4.1 ([deprecated](https://platform.claude.com/docs/id/about-claude/model-deprecations)) | `anthropic.claude-opus-4-1-20250805-v1:0` | No | Yes | No | No | No |
| Claude Sonnet 5.6 | `anthropic.claude-sonnet-5-6` | Yes | Yes | No | No | No |
| Claude Sonnet 5.5 | `anthropic.claude-sonnet-5-5` | Yes | Yes | Yes | Yes | Yes |
| Claude Sonnet 5 | `anthropic.claude-sonnet-5` | Yes | Yes | Yes | No | Yes |
| Claude Sonnet 4.6 | `anthropic.claude-sonnet-4-6` | Yes | Yes | Yes | Yes | Yes |
| Claude Sonnet 4.5 ([deprecated](https://platform.claude.com/docs/id/about-claude/model-deprecations)) | `anthropic.claude-sonnet-4-5-20250929-v1:0` | Yes | Yes | Yes | Yes | Yes |
| Claude Haiku 5.5 | `anthropic.claude-haiku-5-5` | Yes | Yes | Yes | Yes | Yes |
| Claude Haiku 4.5 | `anthropic.claude-haiku-4-5-20251001-v1:0` | Yes | Yes | Yes | Yes | Yes |

Di sebagian besar region AWS, permintaan yang meneruskan ID model dasar tanpa prefiks akan gagal dengan error HTTP 400 seperti berikut:

```text wrap
Invocation of model ID anthropic.claude-opus-5 with on-demand throughput isn’t supported. Retry your request with the ID or ARN of an inference profile that contains this model.
```

AWS menambahkan prefiks selama masa pakai model, sehingga tabel dapat berbeda dari [kartu model Anthropic](https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-anthropic.html) milik AWS. Kartu tersebut mencantumkan ID profil inferensi dan region tempat masing-masing ID berfungsi. Kartu juga dapat menunjukkan region tempat ID model dasar dapat digunakan tanpa prefiks.

Model Claude Mythos dalam tabel hanya tersedia bagi organisasi yang telah diverifikasi melalui program verifikasi Anthropic, seperti [Cyber Verification Program](https://support.claude.com/en/articles/14604842).

[Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations) mendefinisikan istilah siklus hidup (Deprecated, Retired). Di platform yang dioperasikan mitra, mitra menetapkan tanggal siklus hidup, yang dapat berbeda dari jadwal Claude API. Untuk tanggal pensiun terkini dari model apa pun di Amazon Bedrock, lihat [halaman siklus hidup model Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html).

### Daftar model yang tersedia

Untuk mencetak ID profil inferensi yang dapat Anda panggil dari suatu region, jalankan `aws bedrock list-inference-profiles --region us-west-2`. Ganti `us-west-2` dengan region Anda.

Contoh berikut mencetak ID model dasar dari semua model Claude yang tersedia melalui Bedrock:

<CodeGroup exclude="shell">
  ```bash AWS CLI
  aws bedrock list-foundation-models --region=us-west-2 --by-provider anthropic --query "modelSummaries[*].modelId"
  ```

  ```python Boto3 (Python)
  import boto3

  bedrock = boto3.client(service_name="bedrock")
  response = bedrock.list_foundation_models(byProvider="anthropic")

  for summary in response["modelSummaries"]:
      print(summary["modelId"])
  ```

  ```typescript TypeScript
  import { BedrockClient, ListFoundationModelsCommand } from "@aws-sdk/client-bedrock";

  const client = new BedrockClient({ region: "us-west-2" });

  const command = new ListFoundationModelsCommand({ byProvider: "anthropic" });
  const response = await client.send(command);

  if (response.modelSummaries) {
    for (const summary of response.modelSummaries) {
      console.log(summary.modelId);
    }
  }
  ```

  ```csharp C#
  using Amazon;
  using Amazon.Bedrock;
  using Amazon.Bedrock.Model;

  var client = new AmazonBedrockClient(RegionEndpoint.USWest2);

  var request = new ListFoundationModelsRequest
  {
      ByProvider = "anthropic"
  };

  var response = await client.ListFoundationModelsAsync(request);

  foreach (var summary in response.ModelSummaries)
  {
      Console.WriteLine(summary.ModelId);
  }
  ```

  ```go Go
  import (
  	"context"
  	"fmt"
  	"log"

  	"github.com/aws/aws-sdk-go-v2/config"
  	"github.com/aws/aws-sdk-go-v2/service/bedrock"
  )
  // ...
  	cfg, err := config.LoadDefaultConfig(context.TODO(), config.WithRegion("us-west-2"))
  	if err != nil {
  		log.Fatal(err)
  	}

  	client := bedrock.NewFromConfig(cfg)

  	byProvider := "anthropic"
  	response, err := client.ListFoundationModels(context.TODO(), &bedrock.ListFoundationModelsInput{
  		ByProvider: &byProvider,
  	})
  	if err != nil {
  		log.Fatal(err)
  	}

  	for _, summary := range response.ModelSummaries {
  		fmt.Println(*summary.ModelId)
  	}
  ```

  ```java Java
  import software.amazon.awssdk.regions.Region;
  import software.amazon.awssdk.services.bedrock.BedrockClient;
  import software.amazon.awssdk.services.bedrock.model.ListFoundationModelsRequest;
  import software.amazon.awssdk.services.bedrock.model.ListFoundationModelsResponse;
  import software.amazon.awssdk.services.bedrock.model.FoundationModelSummary;

  void main() {
      BedrockClient client = BedrockClient.builder()
          .region(Region.US_WEST_2)
          .build();

      ListFoundationModelsRequest request = ListFoundationModelsRequest.builder()
          .byProvider("anthropic")
          .build();

      ListFoundationModelsResponse response = client.listFoundationModels(request);

      for (FoundationModelSummary summary : response.modelSummaries()) {
          IO.println(summary.modelId());
      }

      client.close();
  }
  ```

  ```php PHP
  <?php

  use Aws\Bedrock\BedrockClient;

  $client = new BedrockClient([
      'region' => 'us-west-2',
      'version' => 'latest'
  ]);

  $result = $client->listFoundationModels([
      'byProvider' => 'anthropic'
  ]);

  foreach ($result['modelSummaries'] as $summary) {
      echo $summary['modelId'] . PHP_EOL;
  }
  ```

  ```ruby Ruby
  require "aws-sdk-bedrock"

  client = Aws::Bedrock::Client.new(region: "us-west-2")

  response = client.list_foundation_models({
    by_provider: "anthropic"
  })

  response.model_summaries.each do |summary|
    puts summary.model_id
  end
  ```
</CodeGroup>

### Membuat permintaan

Sebelum Anda memanggil [Covered Model](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements), seperti Claude Opus 5.6, pastikan Anda memenuhi [persyaratan retensi data](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#data-retention)-nya.

Contoh berikut menunjukkan cara menghasilkan teks dari Claude di Bedrock:

<Tabs>
  <Tab title="cURL">
    cURL menandatangani permintaan dengan kredensial AWS di variabel lingkungan. Untuk ID model yang berisi titik dua, gunakan cURL 8.9.0 atau yang lebih baru, yang menandatangani path tersebut dengan benar.

    ```bash
    # Atur variabel dari konfigurasi AWS CLI Anda
    eval "$(aws configure export-credentials --format env)"

    curl https://bedrock-runtime.us-west-2.amazonaws.com/model/global.anthropic.claude-opus-5-6/invoke \
      --aws-sigv4 "aws:amz:us-west-2:bedrock" \
      -u "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
      -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
      -H "content-type: application/json" \
      -d '{
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 1024,
        "messages": [{"role": "user", "content": "Hello, world"}]
      }'
    ```
  </Tab>

  <Tab title="CLI">
    [Versi terbaru `ant`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#installation) mengirimkan permintaan ini ke `bedrock-runtime` saat Anda menetapkan `ANTHROPIC_BEDROCK_REGION` atau meneruskan `--bedrock-region`. CLI menandatangani permintaan tersebut dengan kredensial dari rantai kredensial AWS default, kecuali `AWS_BEARER_TOKEN_BEDROCK` ditetapkan.

    Pengaturan berikut lebih diutamakan daripada region dan dapat mengirimkan permintaan ke tempat lain, jadi biarkan tidak ditetapkan:

    * `ANTHROPIC_API_KEY` dan `ANTHROPIC_AUTH_TOKEN`
    * Profil `ant` yang ditetapkan dengan `--profile` atau `ANTHROPIC_PROFILE`
    * Variabel [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation)
    * Pengaturan untuk platform cloud lainnya

    Untuk memeriksanya, jalankan `ant auth status` dengan pengaturan region yang sama, lalu pastikan baris `Bedrock` ditandai `(active)`.

    ```bash
    ANTHROPIC_BEDROCK_REGION=us-west-2 ant messages create \
      --model global.anthropic.claude-opus-5-6 \
      --max-tokens 1024 \
      --message '{role: user, content: "Hello, world"}'
    ```

    Secara default, CLI mengirimkan [versi API `2026-10-21`](https://platform.claude.com/docs/id/api/versioning), yang tidak didukung di Amazon Bedrock oleh model bernomor 4.6 atau lebih rendah dalam [tabel model](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#api-model-ids). Untuk memanggil model tersebut, tetapkan `anthropic_version` ke `bedrock-2023-05-31` dalam [body permintaan melalui stdin](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/using#stdin), seperti pada [Mengirim beta melalui InvokeModel](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#send-a-beta-through-invoke-model).
  </Tab>

  <Tab title="Python">
    ```python
    from anthropic import AnthropicBedrock

    client = AnthropicBedrock(
        # Lakukan autentikasi dengan memberikan kunci-kunci berikut atau menggunakan penyedia kredensial AWS default, seperti
        # menggunakan ~/.aws/credentials atau variabel lingkungan "AWS_SECRET_ACCESS_KEY" dan "AWS_ACCESS_KEY_ID".
        aws_access_key="<access key>",
        aws_secret_key="<secret key>",
        # Kredensial sementara dapat digunakan dengan aws_session_token.
        # Baca selengkapnya di https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html.
        aws_session_token="<session_token>",
        # aws_region mengubah region AWS tujuan permintaan. Jika tidak diberikan, SDK membaca
        # AWS_REGION / AWS_DEFAULT_REGION, lalu region yang dikonfigurasi untuk sesi boto3 atau profil AWS Anda
        # (termasuk ~/.aws/config), dan memunculkan ValueError jika tidak ada region yang dapat ditentukan.
        aws_region="us-west-2",
    )

    message = client.messages.create(
        model="global.anthropic.claude-opus-4-6-v1",
        max_tokens=256,
        messages=[{"role": "user", "content": "Hello, world"}],
    )
    print(message.content)
    ```
  </Tab>

  <Tab title="TypeScript">
    ```typescript
    import AnthropicBedrock from "@anthropic-ai/bedrock-sdk";

    const client = new AnthropicBedrock({
      // Lakukan autentikasi dengan memberikan kunci berikut atau menggunakan
      // penyedia kredensial AWS default, seperti
      // ~/.aws/credentials atau variabel lingkungan "AWS_SECRET_ACCESS_KEY" dan
      // "AWS_ACCESS_KEY_ID".
      awsAccessKey: "<access key>",
      awsSecretKey: "<secret key>",

      // Kredensial sementara dapat digunakan dengan awsSessionToken.
      // Baca selengkapnya di https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html.
      awsSessionToken: "<session_token>",

      // awsRegion mengubah region AWS tempat permintaan
      // dikirim. Secara default, SDK membaca AWS_REGION, dan jika
      // tidak ada, menggunakan default us-east-1. Perhatikan bahwa
      // SDK tidak membaca ~/.aws/config untuk region.
      awsRegion: "us-west-2"
    });

    const message = await client.messages.create({
      model: "global.anthropic.claude-opus-4-6-v1",
      max_tokens: 256,
      messages: [{ role: "user", content: "Hello, world" }]
    });
    console.log(message);
    ```
  </Tab>

  <Tab title="C#">
    ```csharp
    using Anthropic.Bedrock;
    using Anthropic.Models.Messages;

    AnthropicBedrockClient client = new(
        await AnthropicBedrockCredentialsHelper.FromEnv()
        ?? throw new InvalidOperationException("AWS credentials not configured.")
    );

    var response = await client.Messages.Create(new MessageCreateParams
    {
        Model = "global.anthropic.claude-opus-4-6-v1",
        MaxTokens = 256,
        Messages = [new() { Role = Role.User, Content = "Hello, world" }],
    });

    Console.WriteLine(
        string.Join("", response.Content
            .Select(block => block.Value)
            .OfType<TextBlock>()
            .Select(textBlock => textBlock.Text)));
    ```
  </Tab>

  <Tab title="Go">
    ```go
    import (
    	"context"
    	"fmt"

    	"github.com/anthropics/anthropic-sdk-go"
    	"github.com/anthropics/anthropic-sdk-go/bedrock"
    )
    // ...
    	// Menggunakan rantai penyedia kredensial AWS default
    	client := anthropic.NewClient(
    		bedrock.WithLoadDefaultConfig(context.Background()),
    	)

    	message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
    		Model:     "global.anthropic.claude-opus-4-6-v1",
    		MaxTokens: 256,
    		Messages: []anthropic.MessageParam{
    			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, world")),
    		},
    	})
    	if err != nil {
    		panic(err)
    	}
    	fmt.Println(message.Content)
    ```
  </Tab>

  <Tab title="Java">
    ```java
    import com.anthropic.bedrock.backends.BedrockBackend;
    import com.anthropic.client.AnthropicClient;
    import com.anthropic.client.okhttp.AnthropicOkHttpClient;
    import com.anthropic.models.messages.Message;
    import com.anthropic.models.messages.MessageCreateParams;

    void main() {
        // Menggunakan rantai penyedia kredensial AWS default
        AnthropicClient client = AnthropicOkHttpClient.builder()
            .backend(BedrockBackend.fromEnv())
            .build();

        Message message = client
            .messages()
            .create(
                MessageCreateParams.builder()
                    .model("global.anthropic.claude-opus-4-6-v1")
                    .maxTokens(256)
                    .addUserMessage("Hello, world")
                    .build()
            );

        IO.println(message.content());
    }
    ```
  </Tab>

  <Tab title="PHP">
    ```php
    <?php

    use Anthropic\Bedrock;

    $client = Bedrock\Client::withCredentials(
        accessKeyId: getenv('AWS_ACCESS_KEY_ID'),
        secretAccessKey: getenv('AWS_SECRET_ACCESS_KEY'),
        region: 'us-west-2',
        securityToken: getenv('AWS_SESSION_TOKEN'),
    );

    $message = $client->messages->create(
        maxTokens: 256,
        messages: [
            ['role' => 'user', 'content' => 'Hello, world']
        ],
        model: 'global.anthropic.claude-opus-4-6-v1',
    );
    echo $message->content[0]->text;
    ```
  </Tab>

  <Tab title="Ruby">
    ```ruby
    require "anthropic"

    client = Anthropic::BedrockClient.new

    message = client.messages.create(
      model: "global.anthropic.claude-opus-4-6-v1",
      max_tokens: 256,
      messages: [{role: "user", content: "Hello, world"}]
    )

    puts message.content.first.text
    ```
  </Tab>

  <Tab title="Rust">
    ```rust
    use anthropic::{
        platforms::bedrock,
        types::messages::{MessageCreateParams, MessageParam},
    };

    #[tokio::main]
    async fn main() -> anthropic::Result<()> {
        // Menggunakan penyedia kredensial AWS default, seperti ~/.aws/credentials atau
        // variabel lingkungan AWS_ACCESS_KEY_ID dan AWS_SECRET_ACCESS_KEY.
        let client = bedrock::ClientBuilder::from_env()
            .region("us-west-2")
            // Wajib untuk model bernomor 4.6 atau lebih rendah
            .default_header("anthropic-version", "bedrock-2023-05-31")
            .build()?;

        let model = "global.anthropic.claude-opus-4-6-v1";
        let question = MessageParam::user("Hello, world");
        let params = MessageCreateParams::builder()
            .model(model)
            .max_tokens(256)
            .messages([question])
            .build();
        let message = client.messages().create(params).await?;
        println!("{}", message.text());
        Ok(())
    }
    ```
  </Tab>

  <Tab title="Boto3 (Python)">
    ```python
    import boto3
    import json

    bedrock = boto3.client(service_name="bedrock-runtime")
    body = json.dumps(
        {
            "max_tokens": 256,
            "messages": [{"role": "user", "content": "Hello, world"}],
            "anthropic_version": "bedrock-2023-05-31",
        }
    )

    response = bedrock.invoke_model(
        body=body, modelId="global.anthropic.claude-opus-5-6"
    )

    response_body = json.loads(response.get("body").read())
    print(response_body.get("content"))
    ```
  </Tab>
</Tabs>

Untuk detailnya, lihat [SDK, CLI, dan library](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) dan [dokumentasi Amazon Bedrock](https://docs.aws.amazon.com/bedrock/).

### Mengirim beta melalui InvokeModel

SDK dan CLI `ant` memanggil InvokeModel API pada endpoint ini. InvokeModel membaca beta dari array `anthropic_beta` di body permintaan, bukan dari header.

Jika Anda menggunakan SDK, instal versi di [Instal SDK untuk mengakses Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#install-an-sdk-for-accessing-bedrock).

Permintaan ini mengirimkan beta `compact-2026-09-04` untuk merangkum percakapan dengan [compaction sesuai permintaan di Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#compaction-on-demand-on-bedrock):

<CodeGroup>
  <CodeGroupItem>
    ```bash cURL
    curl https://bedrock-runtime.us-west-2.amazonaws.com/model/global.anthropic.claude-opus-5-6/invoke \
      --aws-sigv4 "aws:amz:us-west-2:bedrock" \
      -u "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
      -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
      -H "content-type: application/json" \
      -d '{
        "anthropic_version": "bedrock-2023-05-31",
        "anthropic_beta": ["compact-2026-09-04"],
        "max_tokens": 16000,
        "messages": [
          {"role": "user", "content": "Name the main entities for a recipe app."},
          {"role": "assistant", "content": "Recipe, Ingredient, and Step."},
          {"role": "user", "content": "Now suggest field names for Recipe."}
        ],
        "compaction": {"type": "summarize"}
      }'
    ```

    Untuk menetapkan variabel kredensial, lihat [Membuat permintaan](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#making-requests).
  </CodeGroupItem>

  <CodeGroupItem>
    ```bash CLI
    ANTHROPIC_BEDROCK_REGION=us-west-2 ant beta:messages create \
      --beta compact-2026-09-04 <<'YAML'
    anthropic_version: bedrock-2023-05-31
    model: global.anthropic.claude-opus-5-6
    max_tokens: 16000
    messages:
      - role: user
        content: Name the main entities for a recipe app.
      - role: assistant
        content: Recipe, Ingredient, and Step.
      - role: user
        content: Now suggest field names for Recipe.
    compaction:
      type: summarize
    YAML
    ```

    CLI menempatkan beta di body permintaan. Untuk versi API dan pengaturan yang perlu dibiarkan tidak ditetapkan, lihat [Membuat permintaan](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#making-requests).
  </CodeGroupItem>

  ```python Python
  from anthropic import AnthropicBedrock

  client = AnthropicBedrock(aws_region="us-west-2")

  response = client.beta.messages.create(
      model="global.anthropic.claude-opus-4-6-v1",
      max_tokens=16000,
      # SDK menempatkan ini di body permintaan
      betas=["compact-2026-09-04"],
      messages=[
          {"role": "user", "content": "Name the main entities for a recipe app."},
          {"role": "assistant", "content": "Recipe, Ingredient, and Step."},
          {"role": "user", "content": "Now suggest field names for Recipe."},
      ],
      compaction={"type": "summarize"},
  )
  print(f"Stop reason: {response.stop_reason}")
  ```

  ```typescript TypeScript
  import AnthropicBedrock from "@anthropic-ai/bedrock-sdk";

  const client = new AnthropicBedrock({ awsRegion: "us-west-2" });

  const response = await client.beta.messages.create({
    model: "global.anthropic.claude-opus-4-6-v1",
    max_tokens: 16000,
    // SDK menempatkan ini di body permintaan
    betas: ["compact-2026-09-04"],
    messages: [
      { role: "user", content: "Name the main entities for a recipe app." },
      { role: "assistant", content: "Recipe, Ingredient, and Step." },
      { role: "user", content: "Now suggest field names for Recipe." }
    ],
    compaction: { type: "summarize" }
  });
  console.log(`Stop reason: ${response.stop_reason}`);
  ```

  ```csharp C#
  using Anthropic.Bedrock;
  using Anthropic.Models.Beta;
  using Anthropic.Models.Beta.Messages;

  AnthropicBedrockClient client = new(
      await AnthropicBedrockCredentialsHelper.FromEnv()
      ?? throw new InvalidOperationException("AWS credentials not configured.")
  );

  var response = await client.Beta.Messages.Create(new MessageCreateParams
  {
      Model = "global.anthropic.claude-opus-4-6-v1",
      MaxTokens = 16000,
      // SDK menempatkan ini di body permintaan
      Betas = [AnthropicBeta.Compact2026_09_04],
      Messages =
      [
          new() { Role = Role.User, Content = "Name the main entities for a recipe app." },
          new() { Role = Role.Assistant, Content = "Recipe, Ingredient, and Step." },
          new() { Role = Role.User, Content = "Now suggest field names for Recipe." },
      ],
      Compaction = new BetaCompactionConfig(), // type defaults to "summarize"
  });

  Console.WriteLine($"Stop reason: {response.StopReason?.Raw()}");
  ```

  ```go Go
  import (
  	"context"
  	"fmt"
  	"log"

  	"github.com/anthropics/anthropic-sdk-go"
  	"github.com/anthropics/anthropic-sdk-go/bedrock"
  )
  // ...
  	ctx := context.Background()
  	client := anthropic.NewClient(bedrock.WithLoadDefaultConfig(ctx))

  	response, err := client.Beta.Messages.New(ctx, anthropic.BetaMessageNewParams{
  		Model:     "global.anthropic.claude-opus-4-6-v1",
  		MaxTokens: 16000,
  		// SDK menempatkan ini di body permintaan
  		Betas: []anthropic.AnthropicBeta{anthropic.AnthropicBetaCompact2026_09_04},
  		Messages: []anthropic.BetaMessageParam{
  			anthropic.NewBetaUserMessage(
  				anthropic.NewBetaTextBlock("Name the main entities for a recipe app."),
  			),
  			{
  				Role: anthropic.BetaMessageParamRoleAssistant,
  				Content: []anthropic.BetaContentBlockParamUnion{
  					anthropic.NewBetaTextBlock("Recipe, Ingredient, and Step."),
  				},
  			},
  			anthropic.NewBetaUserMessage(
  				anthropic.NewBetaTextBlock("Now suggest field names for Recipe."),
  			),
  		},
  		Compaction: anthropic.BetaCompactionConfigUnionParam{
  			OfSummarize: &anthropic.BetaSummarizeCompactionParam{},
  		},
  	})
  	if err != nil {
  		log.Fatal(err)
  	}
  	fmt.Println("Stop reason:", response.StopReason)
  ```

  ```java Java
  import com.anthropic.bedrock.backends.BedrockBackend;
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.models.beta.AnthropicBeta;
  import com.anthropic.models.beta.messages.BetaCompactionConfig;
  import com.anthropic.models.beta.messages.MessageCreateParams;

  void main() {
      var client = AnthropicOkHttpClient.builder()
          .backend(BedrockBackend.fromEnv())
          .build();

      var params = MessageCreateParams.builder()
          .model("global.anthropic.claude-opus-4-6-v1")
          .maxTokens(16000)
          // SDK menempatkan ini di body permintaan
          .addBeta(AnthropicBeta.COMPACT_2026_09_04)
          .addUserMessage("Name the main entities for a recipe app.")
          .addAssistantMessage("Recipe, Ingredient, and Step.")
          .addUserMessage("Now suggest field names for Recipe.")
          .compaction(BetaCompactionConfig.builder().build()) // type defaults to "summarize"
          .build();

      var response = client.beta().messages().create(params);
      response.stopReason().ifPresent(reason -> IO.println("Stop reason: " + reason));
  }
  ```

  ```php PHP
  use Anthropic\Bedrock\Client;
  use Anthropic\Beta\AnthropicBeta;
  use Anthropic\Beta\Messages\BetaCompactionConfig;

  $client = Client::fromEnvironment(region: 'us-west-2');

  $response = $client->beta->messages->create(
      model: 'global.anthropic.claude-opus-4-6-v1',
      maxTokens: 16000,
      // SDK menempatkan ini di body permintaan
      betas: [AnthropicBeta::COMPACT_2026_09_04],
      messages: [
          ['role' => 'user', 'content' => 'Name the main entities for a recipe app.'],
          ['role' => 'assistant', 'content' => 'Recipe, Ingredient, and Step.'],
          ['role' => 'user', 'content' => 'Now suggest field names for Recipe.'],
      ],
      compaction: BetaCompactionConfig::with(), // type defaults to 'summarize'
  );

  echo "Stop reason: {$response->stopReason}", PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::BedrockClient.new(aws_region: "us-west-2")

  response = client.beta.messages.create(
    model: "global.anthropic.claude-opus-4-6-v1",
    max_tokens: 16000,
    messages: [
      { role: "user", content: "Name the main entities for a recipe app." },
      { role: "assistant", content: "Recipe, Ingredient, and Step." },
      { role: "user", content: "Now suggest field names for Recipe." }
    ],
    compaction: { type: "summarize" },
    # Versi SDK ini mengirim betas sebagai header, jadi atur field body sebagai gantinya
    request_options: { extra_body: { anthropic_beta: ["compact-2026-09-04"] } }
  )
  puts "Stop reason: #{response.stop_reason}"
  ```

  ```rust Rust
  use anthropic::{
      platforms::bedrock,
      types::beta::{
          AnthropicBeta,
          messages::{BetaCompactionConfig, BetaMessageParam, MessageCreateParams},
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = bedrock::ClientBuilder::from_env()
          .region("us-west-2")
          // Wajib untuk model bernomor 4.6 atau lebih rendah
          .default_header("anthropic-version", "bedrock-2023-05-31")
          .build()?;

      let params = MessageCreateParams::builder()
          .model("global.anthropic.claude-opus-4-6-v1")
          .max_tokens(16_000)
          // SDK menempatkan ini di body permintaan
          .add_beta(AnthropicBeta::Compact2026_09_04)
          .messages([
              BetaMessageParam::user("Name the main entities for a recipe app."),
              BetaMessageParam::assistant("Recipe, Ingredient, and Step."),
              BetaMessageParam::user("Now suggest field names for Recipe."),
          ])
          .compaction(BetaCompactionConfig::summarize())
          .build();
      let response = client.beta().messages().create(params).await?;
      if let Some(stop_reason) = response.stop_reason {
          println!("Stop reason: {stop_reason}");
      }
      Ok(())
  }
  ```

  ```python Boto3 (Python)
  import json

  import boto3

  bedrock = boto3.client(service_name="bedrock-runtime", region_name="us-west-2")

  body = {
      "anthropic_version": "bedrock-2023-05-31",
      "anthropic_beta": ["compact-2026-09-04"],
      "max_tokens": 16000,
      "messages": [
          {"role": "user", "content": "Name the main entities for a recipe app."},
          {"role": "assistant", "content": "Recipe, Ingredient, and Step."},
          {"role": "user", "content": "Now suggest field names for Recipe."},
      ],
      "compaction": {"type": "summarize"},
  }

  response = bedrock.invoke_model(
      modelId="global.anthropic.claude-opus-5-6", body=json.dumps(body)
  )
  message = json.loads(response["body"].read())
  print(f"Stop reason: {message['stop_reason']}")
  ```
</CodeGroup>

Untuk mengirim beta lain, ganti nama dan parameter beta compaction dengan milik beta Anda.

### Autentikasi bearer token

Anda dapat melakukan autentikasi dengan Bedrock menggunakan “bearer token” (token pembawa) alih-alih kredensial AWS. Ini berguna di lingkungan perusahaan di mana tim memerlukan akses ke Bedrock tanpa mengelola kredensial AWS, peran IAM, atau izin tingkat akun.

Tetapkan variabel lingkungan `AWS_BEARER_TOKEN_BEDROCK` ke token Anda. SDK membaca variabel tersebut saat menyelesaikan kredensial dari lingkungan.

Anda juga dapat meneruskan token ke klien SDK. Contoh berikut mengirimkan permintaan dengan bearer token:

<Tabs>
  <Tab title="cURL">
    Bagian ini menunjukkan cara mengonfigurasi bearer token di klien SDK, yang juga membaca token dari variabel lingkungan `AWS_BEARER_TOKEN_BEDROCK`. Untuk membuat permintaan HTTP langsung dengan bearer token, lihat [dokumentasi Amazon Bedrock](https://docs.aws.amazon.com/bedrock/).
  </Tab>

  <Tab title="CLI">
    CLI `ant` membaca token dari variabel lingkungan `AWS_BEARER_TOKEN_BEDROCK`. Untuk pengaturan yang perlu dibiarkan tidak ditetapkan dan model yang memerlukan versi API sebelumnya, lihat [Membuat permintaan](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#making-requests).

    ```bash
    AWS_BEARER_TOKEN_BEDROCK="your-bearer-token" \
      ANTHROPIC_BEDROCK_REGION=us-west-2 \
      ant messages create \
        --model us.anthropic.claude-opus-5-6 \
        --max-tokens 1024 \
        --message '{role: user, content: "Hello!"}'
    ```
  </Tab>

  <Tab title="Python">
    ```python
    from anthropic import AnthropicBedrock

    client = AnthropicBedrock(
        api_key="your-bearer-token",
        aws_region="us-west-2",
    )

    message = client.messages.create(
        model="us.anthropic.claude-opus-4-6-v1",
        max_tokens=1024,
        messages=[{"role": "user", "content": "Hello!"}],
    )
    print(message.content)
    ```
  </Tab>

  <Tab title="TypeScript">
    ```typescript
    import AnthropicBedrock from "@anthropic-ai/bedrock-sdk";

    const client = new AnthropicBedrock({
      apiKey: "your-bearer-token",
      awsRegion: "us-west-2"
    });

    const message = await client.messages.create({
      model: "us.anthropic.claude-opus-4-6-v1",
      max_tokens: 1024,
      messages: [{ role: "user", content: "Hello!" }]
    });
    console.log(message);
    ```
  </Tab>

  <Tab title="C#">
    ```csharp
    using Anthropic.Bedrock;
    using Anthropic.Models.Messages;

    var client = new AnthropicBedrockClient(
        new AnthropicBedrockApiTokenCredentials
        {
            BearerToken = "your-bearer-token",
            Region = "us-west-2",
        }
    );

    var response = await client.Messages.Create(new MessageCreateParams
    {
        Model = "us.anthropic.claude-opus-4-6-v1",
        MaxTokens = 1024,
        Messages = [new() { Role = Role.User, Content = "Hello!" }],
    });
    ```
  </Tab>

  <Tab title="Go">
    ```go
    import (
    	"context"
    	"fmt"

    	"github.com/anthropics/anthropic-sdk-go"
    	"github.com/anthropics/anthropic-sdk-go/bedrock"
    	"github.com/aws/aws-sdk-go-v2/aws"
    )
    // ...
    	cfg := aws.Config{
    		Region:                  "us-west-2",
    		BearerAuthTokenProvider: bedrock.NewStaticBearerTokenProvider("your-bearer-token"),
    	}
    	client := anthropic.NewClient(
    		bedrock.WithConfig(cfg),
    	)

    	message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
    		Model:     "us.anthropic.claude-opus-4-6-v1",
    		MaxTokens: 1024,
    		Messages: []anthropic.MessageParam{
    			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello!")),
    		},
    	})
    	if err != nil {
    		panic(err)
    	}
    	fmt.Println(message.Content[0].Text)
    ```
  </Tab>

  <Tab title="Java">
    ```java
    import com.anthropic.bedrock.backends.BedrockBackend;
    import com.anthropic.client.AnthropicClient;
    import com.anthropic.client.okhttp.AnthropicOkHttpClient;
    import com.anthropic.models.messages.MessageCreateParams;
    import software.amazon.awssdk.regions.Region;

    void main() {
        // Opsi 1: Atur variabel lingkungan AWS_BEARER_TOKEN_BEDROCK dan gunakan fromEnv()
        AnthropicClient client = AnthropicOkHttpClient.builder()
            .backend(BedrockBackend.fromEnv())
            .build();

        // Opsi 2: Berikan token secara terprogram
        client = AnthropicOkHttpClient.builder()
            .backend(BedrockBackend.builder()
                .apiKey("your-bearer-token")
                .region(Region.US_WEST_2)
                .build())
            .build();

        MessageCreateParams params = MessageCreateParams.builder()
            .model("us.anthropic.claude-opus-4-6-v1")
            .maxTokens(1024)
            .addUserMessage("Hello!")
            .build();

        client.messages().create(params).content().stream()
            .flatMap(block -> block.text().stream())
            .forEach(textBlock -> IO.println(textBlock.text()));
    }
    ```
  </Tab>

  <Tab title="PHP">
    ```php
    <?php

    use Anthropic\Bedrock;

    $client = Bedrock\Client::withApiKey('your-bearer-token', 'us-west-2');

    $message = $client->messages->create(
        maxTokens: 1024,
        messages: [
            ['role' => 'user', 'content' => 'Hello!']
        ],
        model: 'us.anthropic.claude-opus-4-6-v1',
    );
    echo $message->content[0]->text;
    ```
  </Tab>

  <Tab title="Ruby">
    ```ruby
    require "anthropic"

    client = Anthropic::BedrockClient.new(
      api_key: "your-bearer-token",
      aws_region: "us-west-2"
    )

    message = client.messages.create(
      model: "us.anthropic.claude-opus-4-6-v1",
      max_tokens: 1024,
      messages: [{role: "user", content: "Hello!"}]
    )
    puts message.content.first.text
    ```
  </Tab>

  <Tab title="Rust">
    ```rust
    use anthropic::{
        platforms::bedrock,
        types::messages::{MessageCreateParams, MessageParam},
    };

    #[tokio::main]
    async fn main() -> anthropic::Result<()> {
        let client = bedrock::ClientBuilder::from_env()
            .auth(bedrock::Auth::ApiKey("your-bearer-token".into()))
            .region("us-west-2")
            // Wajib untuk model bernomor 4.6 atau lebih rendah
            .default_header("anthropic-version", "bedrock-2023-05-31")
            .build()?;

        let model = "us.anthropic.claude-opus-4-6-v1";
        let question = MessageParam::user("Hello!");
        let params = MessageCreateParams::builder()
            .model(model)
            .max_tokens(1024)
            .messages([question])
            .build();
        let message = client.messages().create(params).await?;
        println!("{}", message.text());
        Ok(())
    }
    ```
  </Tab>
</Tabs>

## Pencatatan aktivitas

Bedrock menyediakan [layanan pencatatan invocation](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html) yang memungkinkan Anda mencatat prompt dan completion yang terkait dengan penggunaan Anda.

Anthropic merekomendasikan agar Anda mencatat aktivitas Anda setidaknya secara bergulir selama 30 hari untuk memahami aktivitas Anda dan menyelidiki potensi penyalahgunaan.

<Note>
  Mengaktifkan layanan ini tidak memberikan AWS atau Anthropic akses apa pun ke konten Anda.
</Note>

## Dukungan fitur

Untuk memeriksa fitur yang tidak tercantum di sini, temukan fitur tersebut di [Ikhtisar fitur](https://platform.claude.com/docs/id/build-with-claude/overview) dan baca bagian Ketersediaan di halamannya. Bagian tersebut menyebut endpoint ini sebagai Amazon Bedrock (`bedrock-runtime`).

### Sorotan fitur yang didukung

* [Messages API](https://platform.claude.com/docs/id/api/messages/create)
* [Caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching)
* [Penghitungan token](https://platform.claude.com/docs/id/build-with-claude/token-counting) pada [model tertentu](https://platform.claude.com/docs/id/build-with-claude/token-counting#feature-availability), melalui [API `CountTokens`](https://docs.aws.amazon.com/bedrock/latest/userguide/count-tokens.html) Amazon Bedrock dengan SDK AWS
* [Pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking)
* [Penggunaan alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview), termasuk [alat Bash](https://platform.claude.com/docs/id/agents-and-tools/tool-use/bash-tool), [alat penggunaan komputer](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool), [alat memori](https://platform.claude.com/docs/id/agents-and-tools/tool-use/memory-tool), dan [alat editor teks](https://platform.claude.com/docs/id/agents-and-tools/tool-use/text-editor-tool)
* [Kutipan](https://platform.claude.com/docs/id/build-with-claude/citations)
* [Compaction sesuai permintaan di Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#compaction-on-demand-on-bedrock), dalam beta pada [model yang didukung](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand#feature-availability) melalui InvokeModel API
* [Output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs)
* [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption), dalam beta, melalui InvokeModel API
* [Profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles), pada [model yang menerima ID profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#amazon-bedrock-models) (kirim ID di [body permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#send-the-id-on-amazon-bedrock), bukan di header)

### Fitur yang tidak didukung

* Sumber input (sumber URL untuk gambar dan dokumen, Files API)
* Alat sisi server (eksekusi kode, pencarian web, pengambilan web, advisor)
* Infrastruktur agen (Agent Skills, konektor MCP, pemanggilan alat terprogram)
* Endpoint API (Message Batches, Models, Admin, Compliance, Usage and Cost)
* Claude Managed Agents
* Fallback sisi server ([parameter `fallbacks`](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback); gunakan pola [fallback sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback) sebagai gantinya)
* Caching prompt otomatis ([field `cache_control` tingkat atas](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#automatic-caching); gunakan [breakpoint cache eksplisit](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#explicit-cache-breakpoints) sebagai gantinya)

### Toolset penggunaan komputer dan penggunaan browser di Bedrock

Toolset [penggunaan komputer](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool) dan [penggunaan browser](https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-tool) tersedia melalui InvokeModel API pada model tertentu. Kedua toolset berfungsi pada model yang sama. Untuk daftarnya, lihat entri untuk Amazon Bedrock (`bedrock-runtime`) di [Ketersediaan alat penggunaan browser](https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-tool#feature-availability).

Untuk menggunakan salah satunya, tambahkan entri bertipe `computer_toolset_20260801` atau `browser_toolset_20260801` ke array `tools`.

### Dukungan PDF di Bedrock

[Dukungan PDF](https://platform.claude.com/docs/id/build-with-claude/pdf-support) tersedia di Bedrock melalui Converse API maupun InvokeModel API.

### Pesan sistem di tengah percakapan di Bedrock

[Pesan sistem di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages) tersedia melalui InvokeModel API pada model tertentu. Untuk daftarnya, lihat entri untuk Amazon Bedrock (`bedrock-runtime`) di [Ketersediaan pesan sistem di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#feature-availability). Fitur ini tidak tersedia di Claude Sonnet 5. Jika model Anda tidak mendukungnya, [bermigrasilah ke model yang didukung](https://platform.claude.com/docs/id/about-claude/models/migration-guide) atau gunakan field `system` tingkat atas sebagai gantinya.

**Bagi pengguna Converse API:** Converse API menerima instruksi sistem melalui [parameter `system`](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) tingkat atasnya. Untuk menambahkan instruksi sistem di tengah percakapan, gunakan InvokeModel API.

#### Effort per pesan

Dalam permintaan InvokeModel, pesan `role: "system"` dapat menetapkan `output_config.effort` untuk [mengubah effort di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message). Effort per pesan masih dalam beta, dan permintaan memerlukan kedua hal berikut:

* Beta `mid-conversation-output-config-2026-07-01`, yang dikirim seperti yang ditunjukkan di [Mengirim beta melalui InvokeModel](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#send-a-beta-through-invoke-model)
* Model yang tercantum untuk Amazon Bedrock (`bedrock-runtime`) di [Ketersediaan effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message#feature-availability)

Jika salah satunya tidak ada, permintaan dapat mengembalikan error 400 `messages.N.output_config: Extra inputs are not permitted`. `N` adalah indeks pesan `system` di `messages`.

### Compaction sesuai permintaan di Bedrock

[Compaction sesuai permintaan](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand) masih dalam beta. Untuk menggunakannya, panggil InvokeModel API, bukan Converse API. Untuk model yang didukung, lihat entri untuk Amazon Bedrock (`bedrock-runtime`) di [Ketersediaan compaction sesuai permintaan](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand#feature-availability).

Permintaan di [Mengirim beta melalui InvokeModel](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#send-a-beta-through-invoke-model) meminta ringkasan, dan respons berisi satu blok konten `compaction`. Kirim beta `compact-2026-09-04` dengan cara yang sama pada setiap permintaan berikutnya yang menyertakan blok tersebut. Untuk respons dan ke mana blok tersebut ditempatkan selanjutnya, lihat [Meminta ringkasan](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand#request-a-summary) dan [Melanjutkan dari ringkasan](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand#continue-from-the-summary) di halaman Compaction sesuai permintaan.

### Jendela konteks

Di `bedrock-runtime`, model Claude 4.6 dan yang lebih baru memiliki [“context window” (jendela konteks) 1M token](https://platform.claude.com/docs/id/build-with-claude/context-windows). Claude Opus 4.5, Claude Opus 4.1, Claude Sonnet 4.5, dan Claude Haiku 4.5 memiliki jendela konteks 200k token.

Bedrock membatasi payload permintaan hingga 20 MB. Saat mengirim dokumen besar atau banyak gambar, Anda mungkin mencapai batas ini sebelum batas token.

## Endpoint global versus regional

Bedrock menawarkan dua jenis endpoint:

* **Endpoint global:** Perutean dinamis untuk ketersediaan maksimum
* **Endpoint regional:** Perutean data yang dijamin melalui region geografis tertentu

Tabel di [ID model API](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#api-model-ids) menunjukkan jenis endpoint yang ditawarkan setiap model. Prefiks `global` adalah endpoint global. Prefiks lainnya adalah endpoint regional, masing-masing dinamai menurut geografinya, seperti `au` untuk Australia dan `jp` untuk Jepang.

### Kapan menggunakan setiap opsi

**Endpoint global (direkomendasikan):**

* Memberikan ketersediaan dan uptime maksimum
* Merutekan permintaan secara dinamis ke region dengan kapasitas yang tersedia
* Tanpa premi harga
* Paling cocok untuk aplikasi di mana residensi data bersifat fleksibel

**Endpoint regional (CRIS):**

* Merutekan lalu lintas melalui region geografis tertentu
* Diperlukan untuk persyaratan residensi data dan kepatuhan
* Dikenakan [premi harga](https://platform.claude.com/docs/id/about-claude/pricing#cloud-platform-pricing) 10 persen dibandingkan endpoint global pada model Claude 4.5 dan yang lebih baru di luar AWS GovCloud

### Implementasi

**Menggunakan endpoint global:**

Untuk menggunakan endpoint global, tambahkan prefiks `global.` ke ID model dasar:

<Tabs>
  <Tab title="cURL">
    Untuk menetapkan variabel kredensial, lihat [Membuat permintaan](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#making-requests).

    ```bash
    curl https://bedrock-runtime.us-west-2.amazonaws.com/model/global.anthropic.claude-opus-5-6/invoke \
      --aws-sigv4 "aws:amz:us-west-2:bedrock" \
      -u "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
      -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
      -H "content-type: application/json" \
      -d '{
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 1024,
        "messages": [{"role": "user", "content": "Hello, world"}]
      }'
    ```
  </Tab>

  <Tab title="CLI">
    Untuk pengaturan yang perlu dibiarkan tidak ditetapkan dan model yang memerlukan versi API sebelumnya, lihat [Membuat permintaan](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#making-requests).

    ```bash
    ANTHROPIC_BEDROCK_REGION=us-west-2 ant messages create \
      --model global.anthropic.claude-opus-5-6 \
      --max-tokens 1024 \
      --message '{role: user, content: "Hello, world"}'
    ```
  </Tab>

  <Tab title="Python">
    ```python
    from anthropic import AnthropicBedrock

    client = AnthropicBedrock(aws_region="us-west-2")

    message = client.messages.create(
        model="global.anthropic.claude-opus-4-6-v1",
        max_tokens=256,
        messages=[{"role": "user", "content": "Hello, world"}],
    )
    ```
  </Tab>

  <Tab title="TypeScript">
    ```typescript
    import AnthropicBedrock from "@anthropic-ai/bedrock-sdk";

    const client = new AnthropicBedrock({
      awsRegion: "us-west-2"
    });

    const message = await client.messages.create({
      model: "global.anthropic.claude-opus-4-6-v1",
      max_tokens: 256,
      messages: [{ role: "user", content: "Hello, world" }]
    });
    ```
  </Tab>

  <Tab title="C#">
    ```csharp
    using Anthropic.Bedrock;
    using Anthropic.Models.Messages;

    // Klien C# Bedrock menggunakan ID model dengan prefiks region untuk perutean global
    AnthropicBedrockClient client = new(
        await AnthropicBedrockCredentialsHelper.FromEnv()
        ?? throw new InvalidOperationException("AWS credentials not configured.")
    );

    var response = await client.Messages.Create(new MessageCreateParams
    {
        // Gunakan prefiks "global." untuk inferensi lintas region global
        Model = "global.anthropic.claude-opus-4-6-v1",
        MaxTokens = 256,
        Messages = [new() { Role = Role.User, Content = "Hello, world" }],
    });
    ```
  </Tab>

  <Tab title="Go">
    ```go
    import (
    	"context"

    	"github.com/anthropics/anthropic-sdk-go"
    	"github.com/anthropics/anthropic-sdk-go/bedrock"
    )
    // ...
    	// Menggunakan rantai penyedia kredensial AWS default
    	client := anthropic.NewClient(
    		bedrock.WithLoadDefaultConfig(context.Background()),
    	)

    	message, _ := client.Messages.New(context.Background(), anthropic.MessageNewParams{
    		Model:     "global.anthropic.claude-opus-4-6-v1",
    		MaxTokens: 256,
    		Messages: []anthropic.MessageParam{
    			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, world")),
    		},
    	})
    ```
  </Tab>

  <Tab title="Java">
    ```java
    import com.anthropic.bedrock.backends.BedrockBackend;
    import com.anthropic.client.AnthropicClient;
    import com.anthropic.client.okhttp.AnthropicOkHttpClient;
    import com.anthropic.models.messages.MessageCreateParams;

    void main() {
        // Menggunakan rantai penyedia kredensial AWS default
        AnthropicClient client = AnthropicOkHttpClient.builder()
            .backend(BedrockBackend.fromEnv())
            .build();

        var message = client
            .messages()
            .create(
                MessageCreateParams.builder()
                    .model("global.anthropic.claude-opus-4-6-v1")
                    .maxTokens(256)
                    .addUserMessage("Hello, world")
                    .build()
            );
    }
    ```
  </Tab>

  <Tab title="PHP">
    ```php
    <?php

    use Anthropic\Bedrock;

    $client = Bedrock\Client::fromEnvironment();

    $message = $client->messages->create(
        maxTokens: 256,
        messages: [
            ['role' => 'user', 'content' => 'Hello, world']
        ],
        model: 'global.anthropic.claude-opus-4-6-v1',
    );
    ```
  </Tab>

  <Tab title="Ruby">
    ```ruby
    require "anthropic"

    # Kredensial default menentukan region dari variabel lingkungan AWS_REGION
    client = Anthropic::BedrockClient.new

    message = client.messages.create(
      # Gunakan prefiks "global." untuk inferensi lintas region global
      model: "global.anthropic.claude-opus-4-6-v1",
      max_tokens: 256,
      messages: [{role: "user", content: "Hello, world"}]
    )
    ```
  </Tab>

  <Tab title="Rust">
    ```rust
    use anthropic::{
        platforms::bedrock,
        types::messages::{MessageCreateParams, MessageParam},
    };

    #[tokio::main]
    async fn main() -> anthropic::Result<()> {
        let client = bedrock::ClientBuilder::from_env()
            .region("us-west-2")
            // Wajib untuk model bernomor 4.6 atau lebih rendah
            .default_header("anthropic-version", "bedrock-2023-05-31")
            .build()?;

        let model = "global.anthropic.claude-opus-4-6-v1";
        let question = MessageParam::user("Hello, world");
        let params = MessageCreateParams::builder()
            .model(model)
            .max_tokens(256)
            .messages([question])
            .build();
        let message = client.messages().create(params).await?;
        Ok(())
    }
    ```
  </Tab>
</Tabs>

**Menggunakan endpoint regional (CRIS):**

Untuk menggunakan endpoint regional, ganti prefiks `global.` dengan [prefiks regional yang diterima model Anda](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#api-model-ids), seperti `us.`. Kirim permintaan ke region AWS yang dicakup oleh prefiks tersebut, seperti `us-west-2` untuk `us.` atau `ap-southeast-2` untuk `au.`:

<Tabs>
  <Tab title="cURL">
    Untuk menetapkan variabel kredensial, lihat [Membuat permintaan](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#making-requests).

    ```bash
    curl https://bedrock-runtime.us-west-2.amazonaws.com/model/us.anthropic.claude-opus-5-6/invoke \
      --aws-sigv4 "aws:amz:us-west-2:bedrock" \
      -u "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
      -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
      -H "content-type: application/json" \
      -d '{
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 1024,
        "messages": [{"role": "user", "content": "Hello, world"}]
      }'
    ```
  </Tab>

  <Tab title="CLI">
    Untuk pengaturan yang perlu dibiarkan tidak ditetapkan dan model yang memerlukan versi API sebelumnya, lihat [Membuat permintaan](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#making-requests).

    ```bash
    ANTHROPIC_BEDROCK_REGION=us-west-2 ant messages create \
      --model us.anthropic.claude-opus-5-6 \
      --max-tokens 1024 \
      --message '{role: user, content: "Hello, world"}'
    ```
  </Tab>

  <Tab title="Python">
    ```python
    from anthropic import AnthropicBedrock

    client = AnthropicBedrock(aws_region="us-west-2")

    # Menggunakan endpoint regional AS (CRIS)
    message = client.messages.create(
        model="us.anthropic.claude-opus-4-6-v1",  # Regional prefix
        max_tokens=256,
        messages=[{"role": "user", "content": "Hello, world"}],
    )
    ```
  </Tab>

  <Tab title="TypeScript">
    ```typescript
    import AnthropicBedrock from "@anthropic-ai/bedrock-sdk";

    const client = new AnthropicBedrock({
      awsRegion: "us-west-2"
    });

    // Menggunakan endpoint regional AS (CRIS)
    const message = await client.messages.create({
      model: "us.anthropic.claude-opus-4-6-v1", // Regional prefix
      max_tokens: 256,
      messages: [{ role: "user", content: "Hello, world" }]
    });
    ```
  </Tab>

  <Tab title="C#">
    ```csharp
    using Anthropic.Bedrock;
    using Anthropic.Models.Messages;

    // Kredensial default menentukan region dari variabel lingkungan AWS_REGION
    AnthropicBedrockClient client = new(
        await AnthropicBedrockCredentialsHelper.FromEnv()
        ?? throw new InvalidOperationException("AWS credentials not configured.")
    );

    // Menggunakan endpoint regional AS (CRIS)
    var response = await client.Messages.Create(new MessageCreateParams
    {
        Model = "us.anthropic.claude-opus-4-6-v1", // Regional prefix
        MaxTokens = 256,
        Messages = [new() { Role = Role.User, Content = "Hello, world" }],
    });
    ```
  </Tab>

  <Tab title="Go">
    ```go
    import (
    	"context"

    	"github.com/anthropics/anthropic-sdk-go"
    	"github.com/anthropics/anthropic-sdk-go/bedrock"
    )
    // ...
    	// Menggunakan rantai penyedia kredensial AWS default
    	client := anthropic.NewClient(
    		bedrock.WithLoadDefaultConfig(context.Background()),
    	)

    	// Menggunakan endpoint regional AS (CRIS)
    	message, _ := client.Messages.New(context.Background(), anthropic.MessageNewParams{
    		Model:     "us.anthropic.claude-opus-4-6-v1", // Regional prefix
    		MaxTokens: 256,
    		Messages: []anthropic.MessageParam{
    			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, world")),
    		},
    	})
    ```
  </Tab>

  <Tab title="Java">
    ```java
    import com.anthropic.bedrock.backends.BedrockBackend;
    import com.anthropic.client.AnthropicClient;
    import com.anthropic.client.okhttp.AnthropicOkHttpClient;
    import com.anthropic.models.messages.MessageCreateParams;

    void main() {
        // Menggunakan rantai penyedia kredensial AWS default
        AnthropicClient client = AnthropicOkHttpClient.builder()
            .backend(BedrockBackend.fromEnv())
            .build();

        // Menggunakan endpoint regional AS (CRIS)
        var message = client
            .messages()
            .create(
                MessageCreateParams.builder()
                    .model("us.anthropic.claude-opus-4-6-v1") // Regional prefix
                    .maxTokens(256)
                    .addUserMessage("Hello, world")
                    .build()
            );
    }
    ```
  </Tab>

  <Tab title="PHP">
    ```php
    <?php

    use Anthropic\Bedrock;

    $client = Bedrock\Client::fromEnvironment();

    $message = $client->messages->create(
        maxTokens: 256,
        messages: [
            ['role' => 'user', 'content' => 'Hello, world']
        ],
        model: 'us.anthropic.claude-opus-4-6-v1',
    );
    ```
  </Tab>

  <Tab title="Ruby">
    ```ruby
    require "anthropic"

    # Menggunakan endpoint regional AS (CRIS)
    client = Anthropic::BedrockClient.new(aws_region: "us-west-2")

    message = client.messages.create(
      model: "us.anthropic.claude-opus-4-6-v1", # Regional prefix
      max_tokens: 256,
      messages: [{role: "user", content: "Hello, world"}]
    )
    ```
  </Tab>

  <Tab title="Rust">
    ```rust
    use anthropic::{
        platforms::bedrock,
        types::messages::{MessageCreateParams, MessageParam},
    };

    #[tokio::main]
    async fn main() -> anthropic::Result<()> {
        let client = bedrock::ClientBuilder::from_env()
            .region("us-west-2")
            // Wajib untuk model bernomor 4.6 atau lebih rendah
            .default_header("anthropic-version", "bedrock-2023-05-31")
            .build()?;

        // Menggunakan endpoint regional AS (CRIS)
        let model = "us.anthropic.claude-opus-4-6-v1"; // Regional prefix
        let question = MessageParam::user("Hello, world");
        let params = MessageCreateParams::builder()
            .model(model)
            .max_tokens(256)
            .messages([question])
            .build();
        let message = client.messages().create(params).await?;
        Ok(())
    }
    ```
  </Tab>
</Tabs>

## Sumber daya tambahan

* **Harga Bedrock:** [Halaman harga Amazon Bedrock](https://aws.amazon.com/bedrock/pricing/)
* **Dokumentasi harga AWS:** [Panduan harga Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-pricing.html)
* **Postingan blog AWS:** [Memperkenalkan Claude Sonnet 4.5 di Amazon Bedrock](https://aws.amazon.com/blogs/aws/introducing-claude-sonnet-4-5-in-amazon-bedrock-anthropics-most-intelligent-model-best-for-coding-and-complex-agents/)
* **Detail harga Anthropic:** [Harga platform cloud](https://platform.claude.com/docs/id/about-claude/pricing#cloud-platform-pricing)
