---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: b8c65c341977f748bad70c8a7509046652dcaff27f1d7e181506a73a13c950cc
---

---
title: Claude di Microsoft Foundry
url: https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry
description: Akses model Claude melalui Microsoft Foundry dengan endpoint dan autentikasi native Azure.
---

Panduan ini menunjukkan cara menyiapkan Claude di Microsoft Foundry dan melakukan panggilan API ke Claude. Anda dapat menggunakan salah satu SDK klien Anthropic atau permintaan HTTP langsung. Saat Anda mengakses Claude di Microsoft Foundry, Anda membayar penggunaan Claude melalui Azure Marketplace. [ID model API dan deployment](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#api-model-ids-and-deployments) mencantumkan model yang tersedia. Fitur seperti [“context window” (jendela konteks) 1M token](https://platform.claude.com/docs/id/build-with-claude/context-windows) juga tersedia. Anda mengelola biaya melalui langganan Azure Anda.

Claude tersedia dalam jenis deployment Global Standard dan US Data Zone Standard di resource Foundry, ditagih dalam Claude Consumption Units melalui Azure Marketplace. Kunjungi [harga Claude di Microsoft Foundry](https://platform.claude.com/docs/id/about-claude/pricing#claude-in-microsoft-foundry-pricing) untuk detailnya.

## Opsi hosting

Model Claude di Microsoft Foundry tersedia dalam dua opsi hosting. Anda memilih opsi hosting saat mengonfigurasi deployment.

|  | Hosted on Azure | Hosted on Anthropic |
| ----- | ----- | ----- |
| Tempat inferensi berjalan | Layanan yang dioperasikan Anthropic yang berjalan di infrastruktur Azure | Layanan yang dioperasikan Anthropic yang berjalan di infrastruktur Anthropic |
| Ketersediaan model | [Beberapa model Opus, Sonnet, dan Haiku](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#api-model-ids-and-deployments) | [Semua model Claude yang tersedia di Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#api-model-ids-and-deployments) |
| Jenis deployment | Global Standard, US Data Zone Standard | Global Standard |
| Direkomendasikan untuk | Sebagian besar beban kerja | Beban kerja yang memerlukan [model yang hanya di-hosting di Anthropic](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#api-model-ids-and-deployments) atau [fitur yang hanya tersedia saat di-hosting di Anthropic](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#additional-features-not-supported-when-hosted-on-azure) |

Untuk deployment yang di-hosting di Azure, Anthropic memproses prompt dan completion di infrastruktur Azure dan menyimpan konten yang dipertahankan di sana. Konten yang dipertahankan mencakup konten yang ditandai oleh sistem keamanan Anthropic untuk ditinjau oleh Anthropic. Data operasional yang tidak berisi prompt atau completion disimpan di sistem Anthropic di luar Azure. Contohnya meliputi skor pengklasifikasi keamanan, pengidentifikasi, serta data penggunaan dan penagihan.

<Note>
  Anthropic bertindak sebagai pemroses independen untuk Microsoft. Pelanggan yang menggunakan Claude melalui Microsoft Foundry tunduk pada [ketentuan penggunaan data](https://www.anthropic.com/legal) Anthropic. Anthropic memberikan komitmennya terkait keamanan dan data.
</Note>

Jika Anda memiliki persyaratan retensi data atau HIPAA, lihat [Penanganan data pada Claude di Microsoft Foundry](https://platform.claude.com/docs/id/manage-claude/microsoft-foundry-data-handling) sebelum Anda mengirim data.

## Prasyarat

Sebelum memulai, pastikan Anda memiliki:

* Langganan Azure yang aktif
* Akses ke [portal Foundry](https://ai.azure.com/)
* Peran “Azure role-based access control” (kontrol akses berbasis peran Azure), atau RBAC, seperti **Foundry User** atau **Cognitive Services User**, untuk resource Foundry yang Anda buat di [Penyediaan](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#provisioning)
* Opsional: [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) untuk mendapatkan token [Microsoft Entra ID](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#microsoft-entra-authentication) dengan `az account get-access-token`

## Instal SDK

[SDK klien](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) Anthropic mendukung Foundry melalui paket atau kelas klien khusus platform. Contoh di halaman ini juga menunjukkan permintaan dengan cURL dan CLI `ant`. Untuk menyiapkan CLI, lihat [panduan memulai cepat CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart).

<Tabs>
  <Tab title="Python">
    ```bash
    pip install -U "anthropic"

    # Untuk autentikasi Entra ID, instal juga pustaka Azure Identity
    pip install azure-identity
    ```
  </Tab>

  <Tab title="TypeScript">
    ```bash
    npm install @anthropic-ai/foundry-sdk

    # Untuk autentikasi Entra ID, instal juga pustaka Azure Identity
    npm install @azure/identity
    ```
  </Tab>

  <Tab title="C#">
    ```bash
    dotnet add package Anthropic.Foundry
    ```
  </Tab>

  <Tab title="Go">
    ```bash
    go get github.com/anthropics/anthropic-sdk-go/v2/foundry

    # Untuk autentikasi Entra ID, instal juga pustaka Azure Identity
    go get github.com/Azure/azure-sdk-for-go/sdk/azidentity
    ```
  </Tab>

  <Tab title="Java">
    <Tabs>
      <Tab title="Gradle">
        ```kotlin
        implementation("com.anthropic:anthropic-java:3.26.0")
        implementation("com.anthropic:anthropic-java-foundry:3.26.0")
        ```
      </Tab>

      <Tab title="Maven">
        ```xml
        <dependency>
            <groupId>com.anthropic</groupId>
            <artifactId>anthropic-java</artifactId>
            <version>3.26.0</version>
        </dependency>
        <dependency>
            <groupId>com.anthropic</groupId>
            <artifactId>anthropic-java-foundry</artifactId>
            <version>3.26.0</version>
        </dependency>
        ```
      </Tab>
    </Tabs>

    Untuk autentikasi Entra ID, tambahkan juga pustaka Azure Identity (`com.azure:azure-identity`) ke build Anda, pada versi terbaru di [Maven Central](https://central.sonatype.com/artifact/com.azure/azure-identity).
  </Tab>

  <Tab title="PHP">
    ```bash
    composer require "anthropic-ai/sdk" "guzzlehttp/guzzle:^7"
    ```
  </Tab>

  <Tab title="Ruby">
    ```bash
    bundle add anthropic
    ```

    Untuk autentikasi Entra ID, Anda memberikan penyedia token kepada klien. Penyedia di [Autentikasi Microsoft Entra](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#microsoft-entra-authentication) mendapatkan tokennya dari [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli), jadi instal Azure CLI untuk menggunakan penyedia tersebut.
  </Tab>

  <Tab title="Rust">
    ```bash
    cargo add anthropic --features foundry
    cargo add tokio --features macros,rt-multi-thread

    # Untuk autentikasi Entra ID, instal juga pustaka Azure Identity dan anyhow
    cargo add anyhow azure_core azure_identity
    ```
  </Tab>
</Tabs>

## Penyediaan

Foundry menggunakan hierarki dua tingkat: **resource** berisi konfigurasi keamanan dan penagihan Anda, sedangkan **deployment** adalah instans model yang Anda panggil melalui API. Anda akan terlebih dahulu membuat resource Foundry, lalu membuat satu atau beberapa deployment Claude di dalamnya.

### Provisioning resource Foundry

Untuk melakukan provisioning resource Anda:

1. Buka [portal Foundry](https://ai.azure.com/).
2. Buat atau pilih resource Foundry di [region Azure tempat model Anda tersedia](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-claude). Anda dapat mengikuti [petunjuk Microsoft untuk membuat resource Foundry](https://learn.microsoft.com/en-us/azure/ai-services/multi-service-resource?pivots=azportal) atau [membuat proyek Foundry](https://learn.microsoft.com/en-us/azure/foundry/how-to/create-projects), yang akan membuat resource untuk Anda.
3. Catat nama resource Anda, yang merupakan `{resource}` dalam endpoint API seperti `https://{resource}.services.ai.azure.com/anthropic/v1/*`.

Untuk membatasi akses jaringan, Anda dapat [menambahkan resource Anda ke jaringan privat](https://learn.microsoft.com/en-us/azure/foundry/how-to/configure-private-link) (Azure Virtual Network).

### Membuat deployment Foundry

Setelah membuat resource Anda, deploy model Claude agar tersedia untuk panggilan API.

Sebelum Anda men-deploy Claude Opus 5.6 untuk contoh di halaman ini, periksa [persyaratan retensi datanya](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#models-that-require-data-retention). Model tersebut hanya [di-hosting di Anthropic](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#hosting-options). Jika Anda memerlukan hosting Azure atau deployment US Data Zone, pilih [model yang di-hosting di Azure](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#api-model-ids-and-deployments).

Untuk men-deploy model di portal Foundry baru (toggle **New Foundry** aktif), ikuti langkah-langkah berikut:

1. Masuk ke portal Foundry. Dari beranda portal, pilih **Discover** di navigasi kanan atas, lalu **Models** di panel kiri untuk membuka katalog model.

2. Cari dan pilih model Claude (misalnya, `claude-opus-5-6`). Setiap model muncul satu kali di katalog, terlepas dari berapa banyak opsi hosting yang didukungnya.

3. Di kartu model, pilih **Deploy**, lalu **Custom settings** untuk membuka panel pengaturan deployment. Jika Anda memilih **Default settings** sebagai gantinya, deployment secara otomatis dikonfigurasi sebagai Hosted on Azure untuk model yang tersedia di kedua opsi hosting.

4. Pada deployment Claude pertama Anda, tinjau ketentuan Azure Marketplace, pilih industri, dan pilih **Agree and Proceed** untuk menerima ketentuan dan berlangganan penawaran Azure Marketplace.

5. Konfigurasikan deployment:

   * **Deployment name:** Default-nya adalah ID model, tetapi Anda dapat menyesuaikannya (misalnya, `my-claude-deployment`). Nama deployment tidak dapat diubah setelah dibuat.
   * **Model version:** Pengaturan ini menentukan [opsi hosting](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#hosting-options). Perluas **Model version settings**, buka menu dropdown **Model version**, dan pilih versi yang diberi label dengan opsi hosting yang Anda inginkan.
   * **Region scope:** Pilih **Global**, atau **Data Zone** jika deployment di-hosting di Azure. **Data Zone** membuat deployment US Data Zone Standard, yang menjaga inferensi tetap berada di Amerika Serikat. Untuk harga, lihat [Geografi inferensi](https://platform.claude.com/docs/id/about-claude/pricing#foundry-inference-geography).

6. Pilih **Deploy** dan tunggu hingga provisioning selesai.

7. Setelah di-deploy, pilih **Build** di navigasi kanan atas, lalu **Models** di panel kiri, dan buka deployment Anda. Tab **Details** menampilkan **Target URI** (URL endpoint Anda) dan **Key** (kunci API Anda).

Jika toggle **New Foundry** nonaktif, Anda berada di tata letak portal klasik. Di sana, buka **Model catalog** di panel kiri untuk menemukan dan men-deploy model, dan buka **Models + endpoints** (di bawah **My assets**) untuk melihat deployment Anda beserta detail endpoint-nya.

<Note>
  Nama deployment yang Anda pilih menjadi nilai yang Anda berikan di parameter `model` pada permintaan API Anda. Anda dapat membuat beberapa deployment dari model yang sama dengan nama berbeda untuk mengelola konfigurasi atau “rate limit” (batas laju) yang terpisah.
</Note>

## Autentikasi

Claude di Microsoft Foundry mendukung dua metode autentikasi: kunci API dan token Entra ID. Kedua metode menggunakan endpoint dengan format `https://{resource}.services.ai.azure.com/anthropic/v1/*`. Untuk [model Claude Mythos](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#api-model-ids-and-deployments), gunakan [token Entra ID](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#microsoft-entra-authentication).

### Autentikasi kunci API

Setelah melakukan provisioning resource Claude Foundry Anda, Anda dapat memperoleh kunci API dari portal Foundry:

1. Di portal Foundry, pilih **Build** di navigasi kanan atas, lalu **Models** di panel kiri.
2. Buka deployment Claude Anda dan pilih tab **Details**.
3. Salin nilai **Key** (dan catat **Target URI** untuk endpoint Anda).
4. Gunakan header `api-key` atau `x-api-key` dalam permintaan Anda, atau berikan ke SDK.

Klien Foundry pada SDK memerlukan kunci API dan salah satu dari nama resource atau base URL, dan secara otomatis membacanya dari variabel lingkungan berikut jika didefinisikan:

* `ANTHROPIC_FOUNDRY_API_KEY` - Kunci API Anda
* `ANTHROPIC_FOUNDRY_RESOURCE` - Nama resource Anda (misalnya, `example-resource`)
* `ANTHROPIC_FOUNDRY_BASE_URL` - Alternatif untuk nama resource di setiap SDK kecuali C#: base URL lengkap (misalnya, `https://example-resource.services.ai.azure.com/anthropic/`)

<Note>
  Parameter `resource` dan `base_url` saling eksklusif. Berikan nama resource (yang digunakan SDK untuk membangun URL sebagai `https://{resource}.services.ai.azure.com/anthropic/`) atau base URL lengkap secara langsung.
</Note>

Contoh berikut melakukan autentikasi dengan kunci API. Ganti setiap `{resource}` atau `example-resource` dengan nama resource Anda. Jika Anda memilih nama deployment kustom, gunakan nama tersebut sebagai pengganti ID model.

<CodeGroup>
  ```bash cURL
  curl https://{resource}.services.ai.azure.com/anthropic/v1/messages \
    -H "content-type: application/json" \
    -H "api-key: YOUR_AZURE_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [
        {"role": "user", "content": "Hello!"}
      ]
    }'
  ```

  ```bash CLI
  # ant membaca ANTHROPIC_API_KEY
  export ANTHROPIC_API_KEY="YOUR_AZURE_API_KEY"

  ant messages create \
    --base-url https://example-resource.services.ai.azure.com/anthropic \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello!"}'
  ```

  ```python Python
  import os
  from anthropic import AnthropicFoundry

  client = AnthropicFoundry(
      api_key=os.environ.get("ANTHROPIC_FOUNDRY_API_KEY"),
      resource="example-resource",  # your resource name
  )

  message = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello!"}],
  )
  print(message.content)
  ```

  ```typescript TypeScript
  import AnthropicFoundry from "@anthropic-ai/foundry-sdk";

  const client = new AnthropicFoundry({
    apiKey: process.env.ANTHROPIC_FOUNDRY_API_KEY,
    resource: "example-resource" // your resource name
  });

  const message = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello!" }]
  });
  console.log(message.content);
  ```

  ```csharp C#
  using Anthropic.Foundry;
  using Anthropic.Models.Messages;

  // Klien C# selalu membangun URL dasar dari nama resource.
  // Klien ini tidak membaca ANTHROPIC_FOUNDRY_BASE_URL.
  var client = new AnthropicFoundryClient(
      new AnthropicFoundryApiKeyCredentials(
          Environment.GetEnvironmentVariable("ANTHROPIC_FOUNDRY_API_KEY")!,
          "example-resource"
      )
  );

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = "claude-opus-5-6",
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello!" }],
  });

  Console.WriteLine(
      string.Join("", response.Content
          .Select(block => block.Value)
          .OfType<TextBlock>()
          .Select(textBlock => textBlock.Text)));
  ```

  ```go Go
  package main

  import (
  	"context"
  	"fmt"
  	"os"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  	"github.com/anthropics/anthropic-sdk-go/v2/foundry"
  )

  func main() {
  	client, err := foundry.NewClient(foundry.ClientConfig{
  		APIKey:   os.Getenv("ANTHROPIC_FOUNDRY_API_KEY"),
  		Resource: "example-resource", // your resource name
  	})
  	if err != nil {
  		panic(err)
  	}

  	message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
  		Model:     "claude-opus-5-6",
  		MaxTokens: 1024,
  		Messages: []anthropic.MessageParam{
  			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello!")),
  		},
  	})
  	if err != nil {
  		panic(err)
  	}
  	fmt.Println(message.Content)
  }
  ```

  ```java Java
  import com.anthropic.client.AnthropicClient;
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.foundry.backends.FoundryBackend;
  import com.anthropic.models.messages.MessageCreateParams;

  void main() {
      // Memerlukan variabel lingkungan: ANTHROPIC_FOUNDRY_API_KEY, ANTHROPIC_FOUNDRY_RESOURCE
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .backend(FoundryBackend.fromEnv())
          .build();

      MessageCreateParams params = MessageCreateParams.builder()
          .model("claude-opus-5-6")
          .maxTokens(1024)
          .addUserMessage("Hello!")
          .build();

      client.messages().create(params).content().stream()
          .flatMap(block -> block.text().stream())
          .forEach(textBlock -> IO.println(textBlock.text()));
  }
  ```

  ```php PHP
  use Anthropic\Foundry;

  $client = Foundry\Client::withCredentials(
      apiKey: getenv('ANTHROPIC_FOUNDRY_API_KEY'),
      baseUrl: 'https://example-resource.services.ai.azure.com/anthropic',
  );

  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [
          ['role' => 'user', 'content' => 'Hello!']
      ],
      model: 'claude-opus-5-6',
  );
  echo array_find($message->content, fn ($block) => $block->type === 'text')->text;
  ```

  ```ruby Ruby
  require "anthropic"

  client = Anthropic::FoundryClient.new(
    api_key: ENV.fetch("ANTHROPIC_FOUNDRY_API_KEY"),
    resource: "example-resource" # your resource name
  )

  message = client.messages.create(
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{role: "user", content: "Hello!"}]
  )

  message.content.grep(Anthropic::Models::TextBlock).each { |block| puts block.text }
  ```

  ```rust Rust
  use anthropic::{
      platforms::foundry,
      types::messages::{MessageCreateParams, MessageParam},
  };

  // Membaca kunci API dari ANTHROPIC_FOUNDRY_API_KEY
  let client = foundry::ClientBuilder::from_env()
      .resource("example-resource") // your resource name
      .build()?;

  let question = MessageParam::user("Hello!");
  let params = MessageCreateParams::new("claude-opus-5-6", [question], 1024);
  let message = client.messages().create(params).await?;
  println!("{}", message.text());
  ```
</CodeGroup>

<Warning>
  Jaga keamanan kunci API Anda. Jangan pernah meng-commit-nya ke kontrol versi atau membagikannya secara publik. Siapa pun yang memiliki akses ke kunci API Anda dapat membuat permintaan ke Claude melalui resource Foundry Anda.
</Warning>

### Autentikasi Microsoft Entra

Autentikasi Entra ID memungkinkan Anda mengelola akses dengan Azure RBAC, berintegrasi dengan manajemen identitas organisasi Anda, dan menghindari penanganan kunci API secara manual. Untuk menggunakan token Entra ID:

1. Aktifkan [autentikasi Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/ai-foundry/model-inference/how-to/configure-entra-id) untuk resource Foundry Anda.
2. Dapatkan token akses dari Entra ID.
3. Gunakan token tersebut di header `Authorization: Bearer {TOKEN}`.

Contoh berikut melakukan autentikasi dengan token Entra ID. Ganti setiap `{resource}` atau `example-resource` dengan nama resource Anda. Jika Anda memilih nama deployment kustom, gunakan nama tersebut sebagai pengganti ID model.

<CodeGroup>
  ```bash cURL
  # Buat permintaan dengan token Microsoft Entra ID. Ganti {resource} dengan nama resource Anda
  curl https://{resource}.services.ai.azure.com/anthropic/v1/messages \
    -H "content-type: application/json" \
    -H "Authorization: Bearer $(az account get-access-token --resource https://ai.azure.com --query accessToken -o tsv)" \
    -H "anthropic-version: 2026-10-21" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [
        {"role": "user", "content": "Hello!"}
      ]
    }'
  ```

  ```bash CLI
  # Buat permintaan dengan token Microsoft Entra ID. Ganti {resource} dengan nama resource Anda
  # env -u menghapus ANTHROPIC_API_KEY, yang jika ada akan dikirim CLI sebagai pengganti token
  env -u ANTHROPIC_API_KEY \
    ANTHROPIC_AUTH_TOKEN="$(az account get-access-token --resource https://ai.azure.com --query accessToken -o tsv)" \
    ant messages create \
      --base-url https://{resource}.services.ai.azure.com/anthropic \
      --model claude-opus-5-6 \
      --max-tokens 1024 \
      --message '{role: user, content: "Hello!"}'
  ```

  ```python Python
  from anthropic import AnthropicFoundry
  from azure.identity import DefaultAzureCredential, get_bearer_token_provider

  # Dapatkan token Microsoft Entra ID menggunakan pola penyedia token
  token_provider = get_bearer_token_provider(
      DefaultAzureCredential(), "https://ai.azure.com/.default"
  )

  # Buat klien dengan autentikasi Entra ID
  client = AnthropicFoundry(
      resource="example-resource",  # your resource name
      azure_ad_token_provider=token_provider,  # Use token provider for Entra ID auth
  )

  # Kirim permintaan
  message = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello!"}],
  )
  print(message.content)
  ```

  ```typescript TypeScript
  import AnthropicFoundry from "@anthropic-ai/foundry-sdk";
  import { DefaultAzureCredential, getBearerTokenProvider } from "@azure/identity";

  // Dapatkan token Entra ID menggunakan pola penyedia token
  const credential = new DefaultAzureCredential();
  const tokenProvider = getBearerTokenProvider(credential, "https://ai.azure.com/.default");

  // Buat klien dengan autentikasi Entra ID
  const client = new AnthropicFoundry({
    resource: "example-resource", // your resource name
    azureADTokenProvider: tokenProvider // Use token provider for Entra ID auth
  });

  // Kirim permintaan
  const message = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello!" }]
  });
  console.log(message.content);
  ```

  ```csharp C#
  using Anthropic.Foundry;
  using Anthropic.Models.Messages;
  using Azure.Identity;

  var client = new AnthropicFoundryClient(
      new AnthropicFoundryIdentityTokenCredentials(
          new DefaultAzureCredential(),
          "example-resource"
      )
  );

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = "claude-opus-5-6",
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello!" }],
  });

  Console.WriteLine(
      string.Join("", response.Content
          .Select(block => block.Value)
          .OfType<TextBlock>()
          .Select(textBlock => textBlock.Text)));
  ```

  ```go Go
  package main

  import (
  	"context"
  	"fmt"

  	"github.com/Azure/azure-sdk-for-go/sdk/azcore/policy"
  	"github.com/Azure/azure-sdk-for-go/sdk/azidentity"
  	"github.com/anthropics/anthropic-sdk-go/v2"
  	"github.com/anthropics/anthropic-sdk-go/v2/foundry"
  )

  func main() {
  	credential, err := azidentity.NewDefaultAzureCredential(nil)
  	if err != nil {
  		panic(err)
  	}

  	tokenProvider := func(ctx context.Context) (string, error) {
  		token, err := credential.GetToken(ctx, policy.TokenRequestOptions{
  			Scopes: []string{foundry.EntraIDScope},
  		})
  		return token.Token, err
  	}

  	client, err := foundry.NewClient(foundry.ClientConfig{
  		Resource:             "example-resource", // your resource name
  		AzureADTokenProvider: tokenProvider,
  	})
  	if err != nil {
  		panic(err)
  	}

  	message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
  		Model:     "claude-opus-5-6",
  		MaxTokens: 1024,
  		Messages: []anthropic.MessageParam{
  			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello!")),
  		},
  	})
  	if err != nil {
  		panic(err)
  	}
  	fmt.Println(message.Content)
  }
  ```

  ```java Java
  import com.anthropic.client.AnthropicClient;
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.foundry.backends.FoundryBackend;
  import com.anthropic.models.messages.MessageCreateParams;
  import com.azure.identity.AuthenticationUtil;
  import com.azure.identity.DefaultAzureCredentialBuilder;
  import java.util.function.Supplier;

  void main() {
      Supplier<String> bearerTokenSupplier = AuthenticationUtil.getBearerTokenSupplier(
          new DefaultAzureCredentialBuilder().build(),
          "https://ai.azure.com/.default"
      );

      AnthropicClient client = AnthropicOkHttpClient.builder()
          .backend(FoundryBackend.builder()
              .bearerTokenSupplier(bearerTokenSupplier)
              .resource("example-resource")
              .build())
          .build();

      MessageCreateParams params = MessageCreateParams.builder()
          .model("claude-opus-5-6")
          .maxTokens(1024)
          .addUserMessage("Hello!")
          .build();

      client.messages().create(params).content().stream()
          .flatMap(block -> block.text().stream())
          .forEach(textBlock -> IO.println(textBlock.text()));
  }
  ```

  ```php PHP
  use Anthropic\Foundry;

  // Dapatkan token akses Entra ID, misalnya menggunakan Azure CLI:
  //   az account get-access-token --resource https://ai.azure.com \
  //     --query accessToken -o tsv
  $token = getenv('AZURE_ACCESS_TOKEN');

  $client = Foundry\Client::withCredentials(
      authToken: $token,
      baseUrl: 'https://example-resource.services.ai.azure.com/anthropic',
  );

  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [
          ['role' => 'user', 'content' => 'Hello!']
      ],
      model: 'claude-opus-5-6',
  );
  echo array_find($message->content, fn ($block) => $block->type === 'text')->text;
  ```

  ```ruby Ruby
  require "anthropic"

  # Dapatkan token Microsoft Entra ID dari Azure CLI. Klien memanggil lambda
  # ini untuk setiap permintaan dan percobaan ulang, jadi di produksi, simpan token di cache
  # hingga mendekati masa kedaluwarsanya.
  token_provider = lambda do
    `az account get-access-token --resource https://ai.azure.com --query accessToken -o tsv`
  end

  client = Anthropic::FoundryClient.new(
    resource: "example-resource", # your resource name
    azure_ad_token_provider: token_provider
  )

  message = client.messages.create(
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{role: "user", content: "Hello!"}]
  )

  message.content.grep(Anthropic::Models::TextBlock).each { |block| puts block.text }
  ```

  ```rust Rust
  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      use anthropic::{
          platforms::foundry::{self, Auth, ENTRA_ID_SCOPE},
          types::messages::{MessageCreateParams, MessageParam},
      };
      use azure_core::credentials::TokenCredential;
      use azure_identity::DeveloperToolsCredential;

      // Dapatkan token Microsoft Entra ID dari Azure CLI. Klien memanggil penyedia
      // ini untuk setiap permintaan dan percobaan ulang, jadi di produksi, gunakan kredensial
      // yang melakukan caching token, seperti ManagedIdentityCredential.
      let credential = DeveloperToolsCredential::new(None)?;
      let token_provider = Auth::token_provider(|| async move {
          let result = credential.get_token(&[ENTRA_ID_SCOPE], None).await;
          result.map(|access| access.token.secret().to_owned())
      });

      let client = foundry::Client::builder()
          .resource("example-resource") // your resource name
          .auth(token_provider)
          .build()?;

      let question = MessageParam::user("Hello!");
      let params = MessageCreateParams::new("claude-opus-5-6", [question], 1024);
      let message = client.messages().create(params).await?;
      println!("{}", message.text());
      Ok(())
  }
  ```
</CodeGroup>

## ID permintaan korelasi

Foundry menyertakan pengidentifikasi permintaan dalam header respons HTTP untuk debugging dan tracing. Saat menghubungi dukungan, berikan nilai `request-id` dan `apim-request-id` (Azure API Management) untuk membantu tim menemukan dan menyelidiki permintaan Anda dengan cepat di sistem Anthropic maupun Azure.

## Dukungan fitur

Claude di Microsoft Foundry mendukung sebagian besar fitur Claude. [Ikhtisar fitur](https://platform.claude.com/docs/id/build-with-claude/overview) mencantumkan fitur-fitur Claude, dan bagian **Ketersediaan** di halaman suatu fitur menunjukkan apakah Foundry mendukungnya dan dengan opsi hosting mana.

### Jendela konteks

Di Microsoft Foundry, semua [model yang tersedia](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#api-model-ids-and-deployments) memiliki [jendela konteks 1M token](https://platform.claude.com/docs/id/build-with-claude/context-windows) kecuali model-model dalam daftar berikut. Model-model ini memiliki jendela konteks 200k token:

* Claude Opus 4.5 (deprecated)
* Claude Haiku 4.5

### Fitur Claude yang tidak didukung untuk Claude di Microsoft Foundry

* Admin API
* Alat advisor
* Claude Managed Agents
* Compliance API
* Models API
* Message Batches API
* Fallback sisi server ([parameter `fallbacks`](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#server-side-fallback); gunakan [pola fallback sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#client-side-fallback) sebagai gantinya)
* [Masuk dengan Claude](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude) (buat aplikasi Anda di organisasi pada Claude API pihak pertama sebagai gantinya)
* Endpoint profil pengguna (`/v1/user_profiles`; [buat profil di Claude API](https://platform.claude.com/docs/id/manage-claude/user-profiles#before-you-begin) sebagai gantinya)

### Fitur tambahan yang tidak didukung saat di-hosting di Azure

Fitur-fitur berikut tersedia untuk deployment yang di-hosting di Anthropic tetapi tidak didukung untuk deployment yang di-hosting di Azure:

* [Eksekusi kode](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool)
* Versi alat [pencarian web](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-search-tool) dan [web fetch](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-fetch-tool) yang lebih baru dari `web_search_20250305` dan `web_fetch_20250910`. Deployment yang di-hosting di Azure hanya mendukung versi dasar ini, sehingga pemfilteran dinamis, penyertaan respons, dan bypass cache tidak tersedia.
* [Agent Skills](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview)
* [Pemanggilan alat terprogram](https://platform.claude.com/docs/id/agents-and-tools/tool-use/programmatic-tool-calling)
* [Files API](https://platform.claude.com/docs/id/build-with-claude/files)

Permintaan yang menggunakan fitur-fitur ini terhadap deployment yang di-hosting di Azure akan mengembalikan error `400 Bad Request` sesuai desain. Claude Code mendeteksi deployment yang di-hosting di Azure dan secara otomatis menyesuaikan set fiturnya.

Deployment yang di-hosting di Azure juga mengganti [gambar dari alat MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector#mcp-tool-images) dengan teks, tanpa error.

## Legacy zero data retention dan kesiapan HIPAA

Anda dapat meminta dua pengaturan penanganan data di [opsi hosting](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#hosting-options) mana pun:

* **[Legacy zero data retention (Legacy ZDR)](https://platform.claude.com/docs/id/manage-claude/microsoft-foundry-data-handling#legacy-zero-data-retention):** Tersedia bagi pelanggan yang memenuhi syarat, berdasarkan permintaan dan dengan persetujuan Anthropic.
* **[Kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/microsoft-foundry-data-handling#hipaa-readiness):** Gunakan pengaturan ini jika organisasi Anda menangani “protected health information” (informasi kesehatan yang dilindungi), atau PHI. Claude di Microsoft Foundry adalah layanan yang memenuhi syarat jika Anda memenuhi persyaratannya.

Untuk persyaratan dan pihak yang perlu dihubungi, lihat [Penanganan data pada Claude di Microsoft Foundry](https://platform.claude.com/docs/id/manage-claude/microsoft-foundry-data-handling).

### Model yang memerlukan retensi data

[Covered Models](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements), termasuk Claude Opus 5.6, memerlukan retensi data selama 30 hari kecuali Anda memenuhi syarat untuk menggunakannya dengan retensi data nol. Jika Anda memerlukan retensi data nol, tanyakan kepada tim akun Anda apakah Anda memenuhi syarat.

Untuk menggunakan model-model ini dari langganan Azure yang memiliki Legacy ZDR, lihat [Legacy zero data retention di Foundry](https://platform.claude.com/docs/id/manage-claude/microsoft-foundry-data-handling#legacy-zero-data-retention).

## Respons API

Respons API dari Claude di Microsoft Foundry mengikuti [format respons Claude API](https://platform.claude.com/docs/id/api/messages/create) standar, termasuk objek `usage`.

Untuk detail tentang header respons khusus Foundry, lihat [ID permintaan korelasi](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#correlation-request-ids).

## ID model API dan deployment

Istilah siklus hidup (Deprecated, Retired) didefinisikan di [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations). Microsoft Foundry mengikuti jadwal siklus hidup Claude API.

Model Claude berikut tersedia melalui Foundry:

| Model | Default deployment name | Hosted on Azure | Hosted on Anthropic |
| :---- | :---- | :---: | :---: |
| Claude Fable 5.2 | `claude-fable-5-2` |  | ✓ |
| Claude Mythos 5.2 ([limited availability](https://support.claude.com/articles/14604842)) | `claude-mythos-5-2` |  | ✓ |
| Claude Fable 5.1 | `claude-fable-5-1` |  | ✓ |
| Claude Mythos 5.1 ([limited availability](https://support.claude.com/articles/14604842)) | `claude-mythos-5-1` |  | ✓ |
| Claude Fable 5 | `claude-fable-5` |  | ✓ |
| Claude Mythos 5 ([limited availability](https://support.claude.com/articles/14604842)) | `claude-mythos-5` |  | ✓ |
| Claude Opus 5.6 | `claude-opus-5-6` |  | ✓ |
| Claude Opus 5.5 | `claude-opus-5-5` | ✓ | ✓ |
| Claude Opus 5 | `claude-opus-5` | ✓ | ✓ |
| Claude Opus 4.8 | `claude-opus-4-8` | ✓ | ✓ |
| Claude Opus 4.7 | `claude-opus-4-7` |  | ✓ |
| Claude Opus 4.6 | `claude-opus-4-6` |  | ✓ |
| Claude Opus 4.5 ([deprecated](https://platform.claude.com/docs/id/about-claude/model-deprecations)) | `claude-opus-4-5` |  | ✓ |
| Claude Sonnet 5.6 | `claude-sonnet-5-6` | ✓ | ✓ |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | ✓ | ✓ |
| Claude Sonnet 5 | `claude-sonnet-5` | ✓ | ✓ |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` |  | ✓ |
| Claude Haiku 5.5 | `claude-haiku-5-5` | ✓ | ✓ |
| Claude Haiku 4.5 | `claude-haiku-4-5` | ✓ | ✓ |

Secara default, nama deployment sama dengan ID model yang ditampilkan pada tabel di atas. Namun, Anda dapat membuat deployment kustom dengan nama berbeda di portal Foundry untuk mengelola konfigurasi, versi, atau batas laju yang berbeda. Gunakan nama deployment (tidak harus ID model) dalam permintaan API Anda.

<Info>
  [Claude Mythos Preview](https://anthropic.com/glasswing) adalah pratinjau riset yang tersedia bagi pelanggan yang diundang di Microsoft Foundry.
</Info>

Biarkan Claude Code memigrasikan kode Anda ke model yang lebih baru

```text
/claude-api migrate proyek ini ke model Claude Opus terbaru
```

## Penagihan

Claude di Microsoft Foundry ditagih melalui [Azure Marketplace](https://azuremarketplace.microsoft.com/). Penggunaan dinyatakan dalam Claude Consumption Units (CCU), diukur per jam, dan ditagihkan bulanan di akhir periode pada tagihan Azure Anda. CCU bukan kredit prabayar. Tidak ada saldo atau komitmen CCU.

Untuk harga CCU, mekanisme konversi, dan tarif token per model, lihat [harga Claude di Microsoft Foundry](https://platform.claude.com/docs/id/about-claude/pricing#claude-in-microsoft-foundry-pricing).

## Migrasi antaropsi hosting

Untuk memindahkan deployment yang ada dari satu opsi hosting ke opsi lainnya:

1. Buat deployment baru dari versi hosting lain model tersebut (Hosted on Azure atau Hosted on Anthropic). Ini dapat berada di resource Foundry yang sama, atau yang baru.
2. Perbarui aplikasi Anda untuk memberikan nama deployment baru dalam parameter `model`.
3. Hapus deployment lama setelah lalu lintas berpindah.

Jika deployment baru berada di resource Foundry yang sama, URL endpoint dan autentikasi Anda tidak berubah. Jika Anda membuat resource baru, perbarui endpoint dan kredensial aplikasi Anda agar mengarah ke resource tersebut.

## Pemantauan dan logging

Azure menyediakan pemantauan dan logging untuk penggunaan Claude Anda melalui pola Azure standar:

* **Azure Monitor:** Lacak penggunaan API, latensi, dan tingkat error
* **Azure Log Analytics:** Kueri dan analisis log permintaan/respons
* **Cost Management:** Pantau dan perkirakan biaya yang terkait dengan penggunaan Claude

Anthropic merekomendasikan untuk mencatat aktivitas Anda setidaknya dalam basis bergulir 30 hari untuk memahami pola penggunaan dan menyelidiki potensi masalah apa pun.

<Note>
  Layanan logging Azure dikonfigurasi di dalam langganan Azure Anda. Mengaktifkan logging tidak memberikan Microsoft atau Anthropic akses ke konten Anda di luar apa yang diperlukan untuk penagihan dan operasi layanan.
</Note>

## Pemecahan masalah

### Error autentikasi

**Error:** `401 Unauthorized` atau `Invalid API key`

* **Solusi:** Verifikasi bahwa kunci API Anda benar. Anda dapat menemukannya di portal Foundry pada tab **Details** deployment Anda (di bawah **Build** > **Models**).
* **Solusi:** Jika menggunakan Microsoft Entra ID, pastikan token akses Anda valid dan belum kedaluwarsa. Token biasanya kedaluwarsa setelah 1 jam.

**Error:** `403 Forbidden`

**Penyebab:** Akun Azure Anda mungkin tidak memiliki izin yang diperlukan.

* **Solusi:** Pastikan Anda memiliki peran Azure RBAC yang sesuai (misalnya, **Foundry User** atau **Cognitive Services User**).

### Pembatasan laju

**Error:** `429 Too Many Requests`

* **Solusi:** Anda telah melampaui batas laju Anda. Terapkan logika exponential backoff dan percobaan ulang dalam aplikasi Anda.
* **Solusi:** Pertimbangkan untuk meminta peningkatan batas laju melalui portal Azure atau dukungan Azure.

#### Header batas laju

Foundry tidak menyertakan header batas laju standar Anthropic (`anthropic-ratelimit-tokens-limit`, `anthropic-ratelimit-tokens-remaining`, `anthropic-ratelimit-tokens-reset`, `anthropic-ratelimit-input-tokens-limit`, `anthropic-ratelimit-input-tokens-remaining`, `anthropic-ratelimit-input-tokens-reset`, `anthropic-ratelimit-output-tokens-limit`, `anthropic-ratelimit-output-tokens-remaining`, dan `anthropic-ratelimit-output-tokens-reset`) dalam respons. Kelola pembatasan laju melalui alat pemantauan Azure sebagai gantinya.

### Error model dan deployment

**Error:** `Model not found` atau `Deployment not found`

* **Solusi:** Periksa bahwa Anda telah [men-deploy model](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#creating-foundry-deployments) dan bahwa `model` (csharp, go: `Model`) adalah nama deployment Anda. Nama default-nya adalah ID model (misalnya, `claude-opus-5-6`).
* **Solusi:** Periksa bahwa model atau deployment tersedia di region Azure Anda.

**Error:** `Invalid model parameter`

* **Solusi:** Atur `model` (csharp, go: `Model`) ke nama deployment Anda. Di portal Foundry, periksa bahwa deployment ada dan dikonfigurasi dengan benar.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Ikhtisar fitur" icon="stack" href="https://platform.claude.com/docs/id/build-with-claude/overview">
    Jelajahi fitur dan kemampuan lanjutan Claude.
  </Card>

  <Card title="Harga" icon="chart" href="https://platform.claude.com/docs/id/about-claude/pricing#claude-in-microsoft-foundry-pricing">
    Pelajari struktur harga Anthropic untuk model dan fitur.
  </Card>

  <Card title="Penghentian model" icon="arrow-clockwise" href="https://platform.claude.com/docs/id/about-claude/model-deprecations">
    Seiring diluncurkannya model yang lebih aman dan lebih mumpuni, Anthropic secara rutin menghentikan model lama. Lihat semua penghentian API, beserta pengganti yang direkomendasikan.
  </Card>
</CardGroup>

## Sumber daya tambahan

<CardGroup cols={2}>
  <Card title="Katalog model Foundry" icon="grid" href="https://ai.azure.com/catalog/publishers/anthropic">
    Telusuri model Anthropic di katalog Foundry.
  </Card>

  <Card title="Harga Microsoft Foundry" icon="calculator" href="https://azure.microsoft.com/en-us/pricing/details/ai-foundry/#pricing">
    Lihat detail harga Microsoft untuk Microsoft Foundry.
  </Card>

  <Card title="Harga model" icon="table" href="https://platform.claude.com/docs/id/about-claude/pricing#model-pricing">
    Lihat detail harga per model Anthropic.
  </Card>

  <Card title="Portal Azure" icon="cloud" href="https://portal.azure.com/">
    Kelola resource Azure Anda.
  </Card>
</CardGroup>
