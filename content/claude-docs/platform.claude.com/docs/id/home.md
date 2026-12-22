---
source: platform
url: https://platform.claude.com/docs/id/home
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: c28be7dfef83e9262243a781e23c6d32011f42e2f4a2903432e7490320a56f40
---

---
title: Mulai membangun dengan Claude
url: https://platform.claude.com/docs/id/home
description: Bangun dengan model Claude melalui Messages API atau Claude Managed Agents.
---

<HomePage>
  # Mulai membangun dengan Claude

  Claude Platform memberi Anda akses terprogram ke model Claude yang sama yang digunakan di claude.ai dan Claude Code.

  <HomeQuickChip primary icon="Play" href="https://platform.claude.com/docs/id/get-started">
    Mulai cepat
  </HomeQuickChip>

  <HomeQuickChip icon="Key" href="https://platform.claude.com/keys/api-keys">
    Dapatkan kunci API
  </HomeQuickChip>

  <HomePrompt icon="Agent" title="Otomatiskan pekerjaan" short="Otomatisasi" project="/claude-api di proyek ini, tambahkan agen yang melakukan triase antrean dukungan kami setiap malam. Tanyakan dulu kepada saya apa yang perlu Anda ketahui." fresh="/claude-api bangun agen yang melakukan triase antrean dukungan kami setiap malam. Mulai proyek baru untuk itu." explain="Jelaskan bagaimana saya akan menggunakan Claude API untuk membangun agen yang melakukan triase antrean dukungan kami setiap malam" />

  <HomePrompt icon="Chat" title="Bangun alat chat" short="Chat" project="/claude-api di proyek ini, tambahkan chatbot dukungan berbasis dokumen pusat bantuan kami. Tanyakan dulu kepada saya apa yang perlu Anda ketahui." fresh="/claude-api bangun chatbot dukungan berbasis dokumen pusat bantuan kami. Mulai proyek baru untuk itu." explain="Jelaskan bagaimana saya akan menggunakan Claude API untuk membangun chatbot dukungan berbasis dokumen pusat bantuan kami" />

  <HomePrompt icon="CodeBrackets" title="Ekstrak data" short="Ekstrak" project="/claude-api di proyek ini, tambahkan layanan yang mengubah faktur yang diunggah menjadi JSON terstruktur. Tanyakan dulu kepada saya apa yang perlu Anda ketahui." fresh="/claude-api bangun layanan yang mengubah faktur yang diunggah menjadi JSON terstruktur. Mulai proyek baru untuk itu." explain="Jelaskan bagaimana saya akan menggunakan Claude API untuk membangun layanan yang mengubah faktur yang diunggah menjadi JSON terstruktur" />

  <HomePrompt icon="Edit" title="Hasilkan konten" short="Hasilkan" project="/claude-api di proyek ini, tambahkan alat yang menghasilkan teks email sesuai merek dari brief. Tanyakan dulu kepada saya apa yang perlu Anda ketahui." fresh="/claude-api bangun alat yang menghasilkan teks email sesuai merek dari brief. Mulai proyek baru untuk itu." explain="Jelaskan bagaimana saya akan menggunakan Claude API untuk membangun alat yang menghasilkan teks email sesuai merek dari brief" />

  ## Jelajahi model Claude

  Jika Anda tidak yakin model mana yang akan digunakan, mulailah dengan [Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview) untuk sebagian besar beban kerja. Gunakan [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview) untuk penalaran yang menuntut dan pekerjaan agentik jangka panjang, atau ketika hasil evaluasi (evals) Anda pada Claude Opus 5.6 dengan tingkat effort yang lebih tinggi masih belum memadai. Semua model saat ini mendukung input teks dan gambar, output teks, kemampuan multibahasa, “vision” (penglihatan), dan “tool use” (penggunaan alat). Jika organisasi Anda menggunakan zero data retention, periksa [persyaratan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) sebelum Anda memilih Claude Opus 5.6 atau Claude Fable 5.2.

  * [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview) (`claude-fable-5-2`) — Most capable — *For demanding reasoning and long-horizon agentic work* — $8 / input MTok, $40 / output MTok
  * [Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview) (`claude-opus-5-6`) — Complex projects — *For long-running agentic coding and knowledge work* — $4 / input MTok, $20 / output MTok
  * [Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/overview) (`claude-sonnet-5-6`) — Everyday tasks — *The best combination of speed and intelligence* — $2 / input MTok, $10 / output MTok
  * [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview) (`claude-haiku-5-5`) — Fastest — *Untuk tugas bervolume tinggi yang sensitif terhadap latensi* — From $0.10 / input MTok, From $0.50 / output MTok

  [Bandingkan model](https://platform.claude.com/docs/id/models/overview)

  ## Pilih cara Anda membangun

  Jalankan loop agen Anda sendiri di [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages), atau biarkan [Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) menjalankan loop, alat, dan sandbox untuk Anda.

  |  | Messages API | Claude Managed Agents |
  | ----- | ----- | ----- |
  | Apa itu | Akses langsung ke model Claude | Harness agen siap pakai yang berjalan di infrastruktur terkelola |
  | Paling cocok untuk | Respons satu giliran dan kontrol tingkat rendah | Agen yang kompleks dan berjalan lama |
  | Loop agen | Anda menulis loop alat | Anthropic menjalankan loop alat dan orkestrasi multiagen |
  | Status | Anda mengelola riwayat percakapan | Sesi menyimpan riwayat dan file untuk Anda |
  | Sandbox | Gunakan milik Anda sendiri | Container Linux [yang di-host oleh Anthropic](https://platform.claude.com/docs/id/managed-agents/environments), atau [sandbox yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes) |

  [Messages API quickstart](https://platform.claude.com/docs/id/get-started), [Managed Agents quickstart](https://platform.claude.com/docs/id/managed-agents/quickstart)

  ## Instal SDK

  Anthropic menawarkan [SDK klien](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) dalam banyak bahasa populer, dengan streaming, percobaan ulang, dan penanganan error bawaan.

  ### Python

  * [Python SDK docs](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/python)
  * [PyPI](https://pypi.org/project/anthropic/)

  ```bash
  pip install anthropic
  ```

  ```python Python
  import anthropic

  client = anthropic.Anthropic()
  message = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
  )
  print(message.content)
  ```

  ### TypeScript

  * [TypeScript SDK docs](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/typescript)
  * [npm](https://www.npmjs.com/package/@anthropic-ai/sdk)

  ```bash
  npm install @anthropic-ai/sdk
  ```

  ```typescript TypeScript
  import Anthropic from "@anthropic-ai/sdk";

  const client = new Anthropic();
  const message = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }]
  });
  console.log(message.content);
  ```

  ### C\#

  * [C# SDK docs](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/csharp)
  * [NuGet](https://www.nuget.org/packages/Anthropic)

  ```bash
  dotnet add package Anthropic
  ```

  ```csharp C#
  using Anthropic;
  using Anthropic.Models.Messages;

  var client = new AnthropicClient();
  var message = await client.Messages.Create(new()
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello, Claude" }]
  });
  Console.WriteLine(message);
  ```

  ### Go

  * [Go SDK docs](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/go)
  * [pkg.go.dev](https://pkg.go.dev/github.com/anthropics/anthropic-sdk-go/v2)

  ```bash
  go get github.com/anthropics/anthropic-sdk-go/v2
  ```

  ```go Go
  package main

  import (
  	"context"
  	"fmt"
  	"log"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  )

  func main() {
  	client := anthropic.NewClient()
  	hello := anthropic.NewTextBlock("Hello, Claude")
  	params := anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 1024,
  		Messages:  []anthropic.MessageParam{anthropic.NewUserMessage(hello)},
  	}
  	message, err := client.Messages.New(context.TODO(), params)
  	if err != nil {
  		log.Fatal(err)
  	}
  	fmt.Println(message.Content)
  }
  ```

  ### Java

  * [Java SDK docs](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java)
  * [Maven Central](https://central.sonatype.com/artifact/com.anthropic/anthropic-java)

  ```kotlin
  implementation("com.anthropic:anthropic-java:3.26.0")
  ```

  ```java Java
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.models.messages.MessageCreateParams;
  import com.anthropic.models.messages.Model;

  static void main() {
      var client = AnthropicOkHttpClient.fromEnv();
      var message = client.messages().create(MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024)
          .addUserMessage("Hello, Claude")
          .build());
      IO.println(message.content());
  }
  ```

  ### PHP

  * [PHP SDK docs](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/php)
  * [Packagist](https://packagist.org/packages/anthropic-ai/sdk)

  ```bash
  composer require "anthropic-ai/sdk" "guzzlehttp/guzzle:^7"
  ```

  ```php PHP
  <?php

  require 'vendor/autoload.php';

  use Anthropic\Client;
  use Anthropic\Messages\Model;

  $client = new Client();
  $message = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello, Claude']],
  );
  print_r($message->content);
  ```

  ### Ruby

  * [Ruby SDK docs](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/ruby)
  * [RubyGems](https://rubygems.org/gems/anthropic)

  ```bash
  bundle add anthropic
  ```

  ```ruby Ruby
  require "anthropic"

  client = Anthropic::Client.new
  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }]
  )
  puts(message.content)
  ```

  ### Rust (beta)

  * [Rust SDK docs](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/rust)
  * [crates.io](https://crates.io/crates/anthropic)

  ```bash
  cargo add anthropic
  cargo add tokio --features macros,rt-multi-thread
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::messages::{MessageCreateParams, MessageParam, Model},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(1024)
          .messages([MessageParam::user("Hello, Claude")])
          .build();
      let message = client.messages().create(params).await?;
      println!("{}", message.text());
      Ok(())
  }
  ```

  ### CLI

  * [CLI docs](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart)
  * [Releases](https://github.com/anthropics/anthropic-cli/releases)

  ```bash
  curl -fsSL https://platform.claude.com/install/ant.sh | sh
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello, Claude"}'
  ```

  ### cURL

  * [API reference](https://platform.claude.com/docs/id/api/overview)

  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [{"role": "user", "content": "Hello, Claude"}]
    }'
  ```

  ## Jelajahi fitur

  Hubungkan Claude ke alat dan data Anda, dan kendalikan cara Claude merespons. Lihat [ikhtisar fitur](https://platform.claude.com/docs/id/build-with-claude/overview) untuk daftar lengkapnya.

  <HomeFeatures>
    <HomeFeature title="Alat kustom" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools" art="custom-tools">
      Claude meminta untuk memanggilnya; kode Anda menjalankannya dan mengembalikan hasilnya.
    </HomeFeature>

    <HomeFeature title="Output terstruktur" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs" art="structured-outputs">
      Membuat respons Claude mengikuti skema JSON yang Anda berikan.
    </HomeFeature>

    <HomeFeature title="Effort" href="https://platform.claude.com/docs/id/build-with-claude/effort" art="effort">
      Mengontrol berapa banyak token yang digunakan Claude untuk sebuah respons, menyeimbangkan ketelitian dengan efisiensi token.
    </HomeFeature>

    <HomeFeature title="Vision" href="https://platform.claude.com/docs/id/build-with-claude/vision" art="vision">
      Claude dapat membaca dan menganalisis gambar yang Anda kirimkan.
    </HomeFeature>

    <HomeFeature title="Konektor MCP" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-connector" art="mcp-connector">
      Hubungkan Claude ke server MCP jarak jauh agar Claude dapat memanggil alatnya, tanpa menjalankan klien MCP Anda sendiri.
    </HomeFeature>

    <HomeFeature tile title="Streaming" href="https://platform.claude.com/docs/id/build-with-claude/streaming" art="streaming" />

    <HomeFeature tile title="Penggunaan komputer" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool" art="computer-use" />

    <HomeFeature tile title="Mode cepat" href="https://platform.claude.com/docs/id/build-with-claude/fast-mode" art="fast-mode" />

    <HomeFeature tile title="Caching prompt" href="https://platform.claude.com/docs/id/build-with-claude/prompt-caching" art="prompt-caching" />
  </HomeFeatures>

  ## Gunakan Claude di cloud Anda

  Tetap gunakan akun dan penagihan yang sudah Anda miliki.

  * [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock): Dioperasikan oleh AWS, di dalam batas keamanan AWS.
  * [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws): Dioperasikan oleh Anthropic dan ditagih melalui AWS Marketplace.
  * [Claude Models on Google Cloud](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/overview): Dioperasikan oleh Anthropic atau Google dan ditagih melalui Google Cloud.
  * [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry): Endpoint native Azure, ditagih melalui Azure Marketplace.

  ## Memulai

  1. **Lakukan panggilan API pertama Anda:** Siapkan lingkungan Anda, instal SDK, dan kirim pesan pertama Anda ke Claude. [Go to the quickstart](https://platform.claude.com/docs/id/get-started)
  2. **Pilih cara autentikasi:** Pilih kredensial berdasarkan tempat kode Anda berjalan. Di mesin Anda sendiri, masuk melalui CLI. Di CI atau di server dengan penyedia identitas, gunakan Workload Identity Federation. Gunakan kunci API pengembang jika keduanya tidak memungkinkan, misalnya dengan alat yang memerlukan kunci. [Read the authentication guide](https://platform.claude.com/docs/id/manage-claude/authentication)
  3. **Pahami Messages API:** Pelajari struktur permintaan dan respons inti, termasuk percakapan multi-giliran, prompt sistem, dan alasan berhenti. [Read the Messages API guide](https://platform.claude.com/docs/id/build-with-claude/working-with-messages)
  4. **Pilih model yang tepat:** Bandingkan model Claude berdasarkan kemampuan dan biaya untuk memilih yang paling sesuai dengan kasus penggunaan Anda. [See the models overview](https://platform.claude.com/docs/id/models/overview)
  5. **Jelajahi fitur dan alat:** Temukan apa yang dapat dilakukan Claude: pemikiran, pencarian web, penanganan file, output terstruktur, dan banyak lagi. [Browse the features overview](https://platform.claude.com/docs/id/build-with-claude/overview)

  ## Yang baru

  * December 21, 2026: [Claude Opus 5.6](https://platform.claude.com/docs/id/release-notes/overview#claude-opus-5-6) — Kami telah meluncurkan Claude Opus 5.6 (claude-opus-5-6), yang dibangun untuk coding agentik dan pekerjaan pengetahuan yang berjalan lama.
  * December 21, 2026: [Claude Sonnet 5.6](https://platform.claude.com/docs/id/release-notes/overview#claude-sonnet-5-6) — Kami telah meluncurkan Claude Sonnet 5.6 (claude-sonnet-5-6), yang dibuat untuk beban kerja coding, agen, dan enterprise dengan cakupan yang jelas.
  * December 21, 2026: [Output terstruktur pada model yang lebih baru dari Claude 5.5](https://platform.claude.com/docs/id/release-notes/overview#structured-outputs-later-models) — Pada model yang lebih baru dari Claude 5.5, respons dengan output terstruktur atau pemanggilan alat ketat dapat berhenti dengan alasan berhenti baru schema\_enforcement\_failed.
  * December 21, 2026: [Pendaftaran Claude Academy di Admin API](https://platform.claude.com/docs/id/release-notes/overview#academy-enrollments) — Organisasi Claude Enterprise kini dapat menggunakan Admin API untuk membaca anggota mana yang mengikuti kursus Claude Academy mana dan siapa yang telah menyelesaikannya.
  * December 21, 2026: [Mode cepat untuk Claude Opus 5.6 di Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/release-notes/overview#fast-mode-claude-opus-5-6-google-cloud-anthropic-managed) — Di Claude Models on Google Cloud (Anthropic managed), kami telah meluncurkan “fast mode” (mode cepat) untuk Claude Opus 5.6.

  [Catatan rilis](https://platform.claude.com/docs/id/release-notes/overview)

  ## Sumber daya tambahan

  * [Claude Cookbook](https://platform.claude.com/cookbook): Contoh kode dan pola
  * [Aplikasi awal](https://github.com/anthropics/claude-quickstarts): Proyek siap deploy untuk dikembangkan lebih lanjut
  * [Kursus](https://academy.claude.com/courses): Kursus interaktif untuk menguasai Claude
  * [Claude Code](https://code.claude.com/docs): Asisten coding agentik

  ## Langkah selanjutnya

  * [Mulai cepat](https://platform.claude.com/docs/id/get-started): Lakukan panggilan API pertama Anda ke Claude.
  * [Ikhtisar fitur](https://platform.claude.com/docs/id/build-with-claude/overview): Jelajahi fitur dan kemampuan lanjutan Claude.
  * [Referensi API](https://platform.claude.com/docs/id/api/overview): Cari endpoint, header, dan batas laju.
  * [Harga](https://platform.claude.com/docs/id/about-claude/pricing): Lihat harga untuk model dan fitur.
</HomePage>
