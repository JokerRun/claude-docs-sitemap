---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 2b9369658eed6b63d8c0a552419f0a49f384d4c8b3015b83f2a72fda4ee0c81f
---

---
title: Menggunakan profil pengguna di platform cloud
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms
description: Tempat membuat profil pengguna, apa yang perlu ditautkan terlebih dahulu, dan cara mengirim ID profil pengguna di setiap platform cloud yang menawarkan Claude.
---

Jika Anda menggunakan Claude melalui platform cloud, penyiapan profil pengguna bergantung pada platform tersebut. Platform tersebut menentukan organisasi mana yang menyimpan profil pengguna Anda, apa yang Anda tautkan ke organisasi tersebut terlebih dahulu, dan tempat setiap permintaan membawa ID profil pengguna. Untuk mengetahui fungsi profil pengguna dan apakah Anda memerlukannya, lihat [Cara kerja profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/how-user-profiles-work). Untuk mengetahui siapa yang mendapatkan profil pengguna dan cara membuatnya, lihat [Membuat profil pengguna dan mengatribusikan permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests).

Agar Claude Code menambahkan profil pengguna ke kode Anda, lihat subperintah `/claude-api user-profiles` di [Membuat profil pengguna dan mengatribusikan permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests). Kode yang ditulisnya menempatkan setiap ID profil pengguna di tempat yang disebutkan halaman ini, tetapi subperintah tersebut tidak menautkan akun, proyek, atau organisasi untuk Anda.

## Organisasi mana yang menyimpan profil pengguna Anda

Untuk Amazon Bedrock, Claude Models on Google Cloud (Google managed), dan Microsoft Foundry, Anda membuat profil pengguna di organisasi Anthropic pada platform lain. Biasanya platform tersebut adalah Claude API. Kredensial organisasi tersebut hanya untuk mengelola profil pengguna, dan permintaan Anda ke Claude tetap menggunakan kredensial platform cloud Anda. Bagian setiap platform menyebutkan organisasi mana yang dapat digunakan.

Di ketiga platform ini, jika Anda juga melayani pelanggan akhir di Claude API, buat setiap profil pengguna di organisasi yang melayani mereka di sana. Jangan buat profil pengguna di organisasi baru untuk setiap platform. Jika Anda memiliki organisasi untuk penggunaan Anda sendiri yang terpisah, jangan buat profil pengguna di sana juga. Setiap pelanggan akhir kemudian memiliki satu profil pengguna dan satu ID di Claude API dan platform-platform ini.

Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, kedua [jenis akses](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#decide-who-gets-a-profile) dapat digunakan: `application` atau `passthrough`.

Pilih organisasi dengan cermat sebelum Anda menautkan apa pun ke organisasi tersebut, karena Anda tidak dapat membatalkan sendiri tautan akun atau proyek. Untuk batasan penautan, lihat [Jika Anda perlu memindahkan atau menambahkan tautan](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#if-you-need-to-move-or-add-a-link).

Jika Anda menawarkan zero data retention (ZDR) kepada pelanggan akhir, [rencanakan cara memisahkan lalu lintas](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic) bersama tim akun Anthropic Anda sebelum Anda menautkan apa pun.

## Jika Anda menggunakan Amazon Bedrock

* **Tempat Anda membuat profil pengguna:** Di organisasi di Claude API, kecuali jika Anda [membuatnya di Claude Platform on AWS sebagai gantinya](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#if-you-create-profiles-on-claude-platform-on-aws).
* **Apa yang Anda tautkan terlebih dahulu:** Setiap akun AWS yang mengirim ID profil pengguna ke Amazon Bedrock. Tautkan masing-masing ke organisasi tempat Anda membuat profil pengguna. Jika Anda menginginkan [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) atau ZDR untuk suatu akun, selalu mulai penautannya dari AWS. Tanyakan caranya kepada tim akun Anthropic Anda. Untuk ZDR, lihat [Menyiapkan ZDR untuk pelanggan akhir Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention?cloud=aws_bedrock#set-up-zdr). Untuk akun lainnya, [tautkan akun tersebut dari Verification Portal](https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal#link-an-aws-account-or-google-cloud-project). Kemudian, beri tahu tim akun Anda akun mana yang Anda tautkan.
* **Tempat ID dikirim:** [Di body permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#send-the-id-on-amazon-bedrock), pada [permintaan yang dapat membawanya](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#amazon-bedrock-models).

### Permintaan yang dapat membawa ID profil pengguna

Profil pengguna berfungsi di [Claude di Amazon Bedrock (`bedrock-mantle`)](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock). Di [Claude di Amazon Bedrock (`bedrock-runtime`)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy), profil pengguna berfungsi dengan Messages API, `InvokeModel`, dan `Converse`, termasuk streaming.

Setiap model menerima ID profil pengguna kecuali Claude Opus 4.1. Jangan sertakan ID pada permintaan untuk model tersebut, karena permintaan yang membawanya dapat gagal dengan `400`. Jangan sertakan juga ID tersebut pada job inferensi batch. Permintaan tanpa ID tidak diatribusikan ke pelanggan akhir.

### Kirim ID di body permintaan

Amazon Bedrock tidak membaca header `anthropic-user-profile-id`, sehingga permintaan yang membawa ID hanya di header tidak diatribusikan. Jangan mengandalkan error untuk mendeteksi hal ini. Klien SDK untuk Claude API menempatkan ID di header, jadi jangan gunakan klien tersebut di sini.

Kirim ID di field `user_profile_id` tingkat teratas. [Klien SDK terbaru untuk `bedrock-mantle`](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#install-an-sdk) menempatkannya di sana untuk Anda:

<CodeGroup exclude="shell:CLI">
  ```bash cURL
  curl https://bedrock-mantle.us-east-1.api.aws/anthropic/v1/messages \
    --aws-sigv4 "aws:amz:us-east-1:bedrock-mantle" \
    -u "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
    -H "content-type: application/json" \
    -H "anthropic-version: 2026-10-21" \
    -d '{
      "model": "anthropic.claude-opus-5-5",
      "max_tokens": 1024,
      "user_profile_id": "uprof_011CZkZCu8hGbp5mYRQgUmz9",
      "messages": [{"role": "user", "content": "Hello, Claude"}]
    }'
  ```

  <CodeGroupItem language="CLI">
    CLI `ant` tidak menandatangani permintaan untuk endpoint `bedrock-mantle`. Gunakan cURL atau SDK.
  </CodeGroupItem>

  ```python Python
  from anthropic import AnthropicBedrockMantle

  client = AnthropicBedrockMantle(aws_region="us-east-1")

  message = client.messages.create(
      model="anthropic.claude-opus-5-5",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
      user_profile_id="uprof_011CZkZCu8hGbp5mYRQgUmz9",
  )

  print(message)
  ```

  ```typescript TypeScript
  import { AnthropicBedrockMantle } from "@anthropic-ai/bedrock-sdk";

  const client = new AnthropicBedrockMantle({ awsRegion: "us-east-1" });

  const message = await client.messages.create({
    model: "anthropic.claude-opus-5-5",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    user_profile_id: "uprof_011CZkZCu8hGbp5mYRQgUmz9"
  });

  console.log(message);
  ```

  ```csharp C#
  using Anthropic.Bedrock;
  using Anthropic.Models.Messages;

  var client = new AnthropicBedrockMantleClient(new() { AwsRegion = "us-east-1" });

  var message = await client.Messages.Create(new()
  {
      Model = "anthropic.claude-opus-5-5",
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello, Claude" }],
      UserProfileID = "uprof_011CZkZCu8hGbp5mYRQgUmz9",
  });

  Console.WriteLine(message);
  ```

  ```go Go
  import (
  	"context"
  	"fmt"
  	"log"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  	"github.com/anthropics/anthropic-sdk-go/v2/bedrock"
  )

  func main() {
  	client, err := bedrock.NewMantleClient(
  		context.Background(),
  		bedrock.MantleClientConfig{AWSRegion: "us-east-1"},
  	)
  	if err != nil {
  		log.Fatal(err)
  	}

  	message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
  		Model:     "anthropic.claude-opus-5-5",
  		MaxTokens: 1024,
  		Messages: []anthropic.MessageParam{
  			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, Claude")),
  		},
  		UserProfileID: anthropic.String("uprof_011CZkZCu8hGbp5mYRQgUmz9"),
  	})
  	if err != nil {
  		log.Fatal(err)
  	}

  	fmt.Println(message.RawJSON())
  }
  ```

  ```java Java
  import com.anthropic.bedrock.backends.BedrockMantleBackend;
  import com.anthropic.client.AnthropicClient;
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.models.messages.MessageCreateParams;
  import software.amazon.awssdk.regions.Region;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .backend(BedrockMantleBackend.builder()
              .region(Region.US_EAST_1)
              .fromEnv()
              .build())
          .build();

      var params = MessageCreateParams.builder()
          .model("anthropic.claude-opus-5-5")
          .maxTokens(1024L)
          .addUserMessage("Hello, Claude")
          .userProfileId("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .build();
      var message = client.messages().create(params);

      IO.println(message);
  }
  ```

  ```php PHP
  use Anthropic\Bedrock\MantleClient;

  $client = new MantleClient(awsRegion: 'us-east-1');

  $message = $client->messages->create(
      model: 'anthropic.claude-opus-5-5',
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello, Claude']],
      userProfileID: 'uprof_011CZkZCu8hGbp5mYRQgUmz9',
  );

  echo json_encode($message, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::BedrockMantleClient.new(aws_region: "us-east-1")

  message = client.messages.create(
    model: "anthropic.claude-opus-5-5",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    user_profile_id: "uprof_011CZkZCu8hGbp5mYRQgUmz9"
  )

  puts message
  ```

  ```rust Rust
  use anthropic::{
      platforms::bedrock_mantle,
      types::messages::{MessageCreateParams, MessageParam},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = bedrock_mantle::ClientBuilder::from_env()
          .region("us-east-1")
          .build()?;

      let question = MessageParam::user("Hello, Claude");
      let params = MessageCreateParams::builder()
          .model("anthropic.claude-opus-5-5")
          .max_tokens(1024)
          .messages([question])
          .user_profile_id("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .build();
      let message = client.messages().create(&params).await?;

      println!("{message:#?}");
      Ok(())
  }
  ```
</CodeGroup>

Jika Anda memanggil Amazon Bedrock dengan cara lain, kirim ID sebagai berikut:

* **Klien SDK untuk `bedrock-runtime`:** Versi terbaru `AnthropicBedrock` (csharp: `AnthropicBedrockClient`; go: `bedrock.WithLoadDefaultConfig()`; java: `BedrockBackend`; php: `Bedrock\Client`; ruby: `Anthropic::BedrockClient`; rust: `bedrock::Client`), dari [paket SDK untuk Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#install-an-sdk) yang sama, menerima ID dengan cara yang sama. Sebelum Anda melakukan upgrade, periksa [model mana yang memerlukan SDK versi sebelumnya](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy). Versi sebelumnya membuat permintaan tidak diatribusikan kecuali jika Anda [menambahkan ID tersebut sendiri](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#if-you-use-an-earlier-sdk-on-bedrock-runtime).
* **`InvokeModel`:** Letakkan `user_profile_id` di tingkat teratas body.
* **`Converse`:** Letakkan `user_profile_id` di objek `additionalModelRequestFields` pada body.

## Jika Anda menggunakan Claude Platform on AWS

* **Tempat Anda membuat profil pengguna:** Di organisasi Anda di [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), menggunakan base URL dan autentikasi platform tersebut. Principal yang memanggil memerlukan [tindakan IAM profil pengguna](https://platform.claude.com/docs/id/api/claude-platform-on-aws-iam-actions#user-profiles).
* **Apa yang Anda tautkan terlebih dahulu:** Tidak ada, jika Anda membuat profil pengguna di organisasi ini. Jika organisasi lain yang membuatnya, lihat [Jika permintaan mengembalikan `400`](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#if-a-request-returns-a-400).
* **Tempat ID dikirim:** Di header `anthropic-user-profile-id`, yang ditetapkan oleh [argumen profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#attribute-each-request) milik SDK.
* **Pembatasan dan pemblokiran:** Field penegakan tidak selalu melaporkannya. Untuk apa yang ditampilkan field ini, lihat [Mengelola profil pengguna di Claude Platform on AWS](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles#if-you-use-claude-platform-on-aws).
* **ZDR untuk pelanggan akhir:** Anda menyetujui **Platform Zero Data Retention terms** di Verification Portal. Lihat [cara membuka portal di platform Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#accept-the-terms).

## Jika Anda menggunakan Claude Models on Google Cloud (Anthropic managed)

* **Tempat Anda membuat profil pengguna:** Di organisasi Anda di [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed). Lakukan autentikasi dengan kredensial Google Cloud, bukan kunci API. Gunakan versi terbaru [klien SDK untuk Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#install-an-sdk) atau [base URL tingkat organisasi](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests).
* **Apa yang Anda tautkan terlebih dahulu:** Tidak ada, jika Anda membuat profil pengguna di organisasi ini. Jika organisasi lain yang membuatnya, lihat [Jika permintaan mengembalikan `400`](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#if-a-request-returns-a-400).
* **Tempat ID dikirim:** Di header `anthropic-user-profile-id`, yang ditetapkan oleh [argumen profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#attribute-each-request) milik SDK.
* **ZDR untuk pelanggan akhir:** Anda menyetujui **Platform Zero Data Retention terms** di Verification Portal. Lihat [cara membuka portal di platform Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#accept-the-terms).

## Jika Anda menggunakan Claude Models on Google Cloud (Google managed)

* **Tempat Anda membuat profil pengguna:** Di organisasi di Claude API, kecuali jika Anda [membuatnya di Claude Platform on AWS sebagai gantinya](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#if-you-create-profiles-on-claude-platform-on-aws).
* **Apa yang Anda tautkan terlebih dahulu:** Setiap proyek Google Cloud yang mengirim ID profil pengguna ke Claude Models on Google Cloud (Google managed). Jika Anda menawarkan ZDR, lihat [Kecualikan proyek Google Cloud dari ZDR](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#keep-zdr-off-a-google-cloud-project) sebelum Anda menautkan proyek untuk pelanggan akhir yang tidak memenuhi syarat. [Tautkan setiap proyek](https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal#link-an-aws-account-or-google-cloud-project) ke organisasi tempat Anda membuat profil pengguna. Kemudian, beri tahu tim akun Anthropic Anda proyek mana yang Anda tautkan.
* **Tempat ID dikirim:** Di header `anthropic-user-profile-id`, bukan di body permintaan.

Dengan SDK, gunakan versi terbaru [klien SDK untuk Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed#install-an-sdk-for-accessing-vertex-ai), yang Anda buat dengan `AnthropicVertex` (csharp: `AnthropicVertexClient`; go: `vertex.WithGoogleAuth()`; java: `VertexBackend`; php: `Anthropic\Vertex\Client`; ruby: `Anthropic::VertexClient`; rust: `vertex::Client`). Teruskan ID di [argumen profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#attribute-each-request) miliknya, dan klien akan mengirim header tersebut.

Profil pengguna baru dapat memerlukan satu menit atau lebih untuk sampai ke Claude Models on Google Cloud (Google managed), jadi buatlah profil pengguna tersebut saat pelanggan akhir mendaftar, bukan tepat sebelum permintaan pertama mereka.

## Jika Anda menggunakan Microsoft Foundry

Detail berikut berlaku untuk deployment [Claude di Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry) yang [di-hosting di Anthropic](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#hosting-options). Jika deployment Anda di-hosting di Azure, hubungi tim akun Anthropic Anda sebelum Anda mengirim ID profil pengguna.

* **Tempat Anda membuat profil pengguna:** Di organisasi di Claude API. Endpoint `/v1/user_profiles` tidak tersedia di Microsoft Foundry.
* **Apa yang Anda tautkan terlebih dahulu:** Organisasi yang menyimpan resource Foundry Anda. Untuk menautkannya, kirimkan kepada tim akun Anthropic Anda ID tenant Azure dari resource Foundry Anda dan ID organisasi tempat Anda membuat profil pengguna. Lalu, tunggu hingga mereka mengonfirmasi penautan tersebut.
* **Tempat ID dikirim:** Di header `anthropic-user-profile-id`, setelah penautan tersedia. Sampai saat itu, permintaan yang membawa ID profil pengguna dari organisasi Claude API Anda mengembalikan `400`.

## Aturan dan kasus khusus

### Jika Anda membuat profil pengguna di Claude Platform on AWS untuk platform lain

Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, Anda dapat membuat profil pengguna di organisasi di Claude Platform on AWS alih-alih di organisasi di Claude API. Namun, profil pengguna di Claude Platform on AWS [tidak selalu melaporkan pembatasan atau pemblokiran](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#claude-platform-on-aws).

### Jika Anda menggunakan SDK versi sebelumnya di `bedrock-runtime`

Jika Anda menggunakan perintah di [Instal SDK untuk mengakses Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#install-an-sdk-for-accessing-bedrock), Anda mungkin memiliki versi sebelumnya. Dengan versi tersebut, tambahkan sendiri `user_profile_id` ke body permintaan, menggunakan `extra_body` (ruby: `request_options: {extra_body: {...}}`; typescript: `body`; php: `extraBodyParams`; java: `.putAdditionalBodyProperty()`; go: `option.WithJSONSet()`; csharp: `MessageCreateParams.FromRawUnchecked()`; rust: `.extra_field()`). Biarkan bagian lain body apa adanya, karena SDK membangun URL dari `model` pada body dan, jika Anda melakukan streaming, `stream: true`. Di SDK TypeScript dan C#, opsi tersebut menggantikan seluruh body, jadi sertakan setiap field permintaan bersama dengan `user_profile_id`.

### Jika Anda perlu memindahkan atau menambahkan tautan

Verification Portal menolak akun atau proyek yang sudah ditautkan ke organisasi lain, dan membatasi berapa banyak yang dapat Anda tautkan. Untuk memindahkan salah satunya atau menautkan lebih banyak, hubungi tim akun Anthropic Anda.

### Cara setiap platform memeriksa ID

Beberapa platform memeriksa ID pada setiap permintaan. Untuk mengetahui platform mana, dan apa yang dikembalikannya, lihat [Jika permintaan mengembalikan `400`](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#if-a-request-returns-a-400).

Claude Models on Google Cloud (Google managed) menolak ID yang formatnya tidak valid dengan `400`. Begitu pula Amazon Bedrock, pada [permintaan yang dapat membawa ID profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#amazon-bedrock-models). Kedua platform dapat menolak permintaan untuk profil pengguna yang memiliki [pembatasan atau pemblokiran](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles#check-whether-anthropic-has-restricted-or-banned-a-profile) yang masih berlaku. Di kedua platform ini, respons yang berhasil tidak mengonfirmasi bahwa ID tersebut cocok dengan salah satu profil pengguna Anda. Kirim hanya ID profil pengguna yang Anda buat, dan kirim ID tersebut hanya dari akun dan proyek yang Anda tautkan.
