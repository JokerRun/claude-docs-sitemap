---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/amazon-bedrock
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 4bb7fe2d597e5958f63469e7755bafc8a3e447db4546666576253bfc0a78667b
---

---
title: Claude Managed Agents untuk Amazon Bedrock
url: https://platform.claude.com/docs/id/managed-agents/amazon-bedrock
description: Siapkan SDK untuk memanggil Claude Managed Agents di Amazon Bedrock, dan lihat apa yang berbeda dari panduan lainnya.
---

[Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) tersedia dalam versi beta di Amazon Bedrock, tempat AWS mengoperasikan dan menagihnya. Anda mengirim permintaan ke Amazon Bedrock dan menandatanganinya dengan kredensial AWS Anda.

Panduan Claude Managed Agents lainnya menjelaskan Claude API, jadi periksa [apa yang berbeda di Amazon Bedrock](https://platform.claude.com/docs/id/managed-agents/amazon-bedrock#what-differs-from-the-other-guides) sebelum Anda mengikutinya.

Alat bawaan agen, yaitu [“agent toolset” (toolset agen)](https://platform.claude.com/docs/id/managed-agents/tools) miliknya, berjalan di sandbox di akun AWS Anda sendiri atau di mesin Anda sendiri. Anda [memilih sandbox untuk setiap sesi](https://platform.claude.com/docs/id/managed-agents/amazon-bedrock#choose-the-sessions-sandbox).

Claude Managed Agents di Amazon Bedrock bekerja dengan layanan AWS berikut:

* **Amazon Bedrock AgentCore Runtime** menjalankan alat bawaan di akun AWS Anda dan memberikan setiap sesi container-nya sendiri.
* **Amazon Bedrock AgentCore Gateway** memberikan alat MCP kepada agen. Alat-alat ini mencakup Web Search Tool milik AWS, yang dijelaskan AWS di halaman [Add tools and skills](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-tools.html) miliknya. Peran IAM sesi dan otorisasi milik gateway itu sendiri mengontrol akses ke alat-alat tersebut.
* **Amazon EventBridge Scheduler** dapat memulai sesi sesuai jadwal.

## Sebelum Anda memulai

Ikuti [panduan AWS untuk Claude Managed Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html), yang memuat detail integrasi, untuk menyiapkan akun AWS Anda, peran IAM Anda, dan sandbox.

## Menyiapkan SDK

SDK memanggil Claude Managed Agents melalui klien yang berbeda dari klien di [Claude di Amazon Bedrock (`bedrock-mantle`)](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#making-your-first-request).

Bearer token dan ID model di halaman tersebut tidak berfungsi dengan Claude Managed Agents.

Tanpa SDK, gunakan referensi REST API yang ditautkan oleh [panduan AWS untuk Claude Managed Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html).

<Steps>
  <Step title="Instal SDK">
    Instal [versi terbaru SDK](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#install-an-sdk) dengan perintah di halaman Claude di Amazon Bedrock. Paket yang sama sudah menyertakan klien ini. Jika Anda sudah memiliki SDK, tingkatkan versinya dengan package manager Anda.
  </Step>

  <Step title="Atur kredensial dan region Anda">
    Siapkan lingkungan Anda sebagai berikut:

    * Gunakan kredensial peran IAM untuk menandatangani permintaan.
    * Atur `AWS_REGION` ke [region tempat Claude Managed Agents tersedia](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#claude-managed-agents-regions).
    * Hapus pengaturan `AWS_BEARER_TOKEN_BEDROCK` agar klien menandatangani permintaan Anda dengan kredensial AWS Anda.
  </Step>

  <Step title="Buat klien">
    Klien ini mengirim permintaan Claude Managed Agents ke `https://bedrock.{region}.amazonaws.com/anthropic`. Klien ini menemukan kredensial Anda melalui rantai kredensial AWS default.

    <CodeGroup exclude="shell">
      <CodeGroupItem language="cURL">
        Kirim permintaan Anda ke URL ini, dan tandatangani masing-masing dengan kredensial AWS Anda.
      </CodeGroupItem>

      <CodeGroupItem language="CLI">
        Atur `ANTHROPIC_BEDROCK_REGION` ke region Anda, karena `AWS_REGION` tidak memilih Amazon Bedrock di CLI. Lalu gunakan perintah `beta:bedrock:*` di [versi terbaru `ant`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#installation).
      </CodeGroupItem>

      ```python Python
      from anthropic import AnthropicBedrock

      client = AnthropicBedrock()
      ```

      ```typescript TypeScript
      import { AnthropicBedrock } from "@anthropic-ai/bedrock-sdk";

      const client = new AnthropicBedrock();
      ```

      ```csharp C#
      using Anthropic.Bedrock;

      AnthropicBedrockClient client = new(
          await AnthropicBedrockCredentialsHelper.FromEnv()
          ?? throw new InvalidOperationException("AWS credentials not configured.")
      );
      ```

      ```go Go
      import (
      	"context"

      	"github.com/anthropics/anthropic-sdk-go/v2"
      	"github.com/anthropics/anthropic-sdk-go/v2/bedrock"
      )

      func main() {
      	client := anthropic.NewClient(
      		bedrock.WithLoadDefaultConfig(context.Background()),
      	)
      	// ...
      }
      ```

      ```java Java
      import com.anthropic.bedrock.backends.BedrockBackend;
      import com.anthropic.client.AnthropicClient;
      import com.anthropic.client.okhttp.AnthropicOkHttpClient;

      void main() {
          AnthropicClient client = AnthropicOkHttpClient.builder()
              .backend(BedrockBackend.fromEnv())
              .build();
      }
      ```

      ```php PHP
      use Anthropic\Bedrock\Client;

      $client = Client::fromEnvironment();
      ```

      <CodeGroupItem>
        Klien ini memerlukan satu gem tambahan. Untuk menambahkannya, jalankan `bundle add aws-sdk-bedrockruntime`.

        ```ruby Ruby
        require "anthropic"

        client = Anthropic::BedrockClient.new
        ```
      </CodeGroupItem>

      <CodeGroupItem language="Rust">
        Klien Amazon Bedrock milik Rust SDK tidak mendukung Claude Managed Agents.
      </CodeGroupItem>
    </CodeGroup>
  </Step>
</Steps>

### Jika klien tidak dapat memperoleh kredensial peran Anda

Pertama, tingkatkan ke versi terbaru SDK.

Jika itu tidak membantu, gunakan AWS CLI versi 2 untuk memuat kredensial dari profil AWS Anda ke shell Anda. Ganti `my-profile` dengan nama profil Anda:

```bash
eval "$(aws configure export-credentials --profile my-profile --format env)"
```

Di shell tersebut, kredensial ini lebih diutamakan daripada `AWS_PROFILE`. Ketika kedaluwarsa, jalankan perintah itu lagi dan mulai ulang program Anda.

## Menemukan agen, sesi, dan memory store

Di Amazon Bedrock, SDK mendukung tiga sumber daya Claude Managed Agents. Gunakan nama-nama dalam tabel ini, bahkan ketika panduan Claude Managed Agents lainnya menampilkan nama yang berbeda:

| Sumber daya | Pada klien |
| ----- | ----- |
| Agen | `client.beta.agents` (csharp: `client.Beta.Agents`; go: `client.Beta.Bedrock.Agents`; java: `client.beta().bedrock().agents()`; php: `$client->beta->agents`) |
| Sesi | `client.beta.sessions` (csharp: `client.Beta.Sessions`; go: `client.Beta.Bedrock.Sessions`; java: `client.beta().bedrock().sessions()`; php: `$client->beta->sessions`) |
| Memory store | `client.beta.memory_stores` (typescript: `client.beta.memoryStores`; csharp: `client.Beta.MemoryStores`; go: `client.Beta.Bedrock.MemoryStores`; java: `client.beta().bedrock().memoryStores()`; php: `$client->beta->memoryStores`) |

Sumber daya ini juga memiliki tipe parameternya sendiri, seperti `BedrockAgentCreateParams` (csharp: `Anthropic.Models.Beta.Bedrock.Agents.BedrockAgentCreateParams`; go: `anthropic.BetaBedrockAgentNewParams`; java: `com.anthropic.models.beta.bedrock.agents.BedrockAgentCreateParams`) untuk membuat agen. Tipe-tipe ini menunjukkan field dari setiap permintaan.

## Mengatur model dan peran agen

Saat Anda membuat agen, atur `model` (csharp, go: `Model`) miliknya ke ID [“inference profile” (profil inferensi)](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html) dari model Claude, seperti `us.anthropic.claude-sonnet-5-5` di region AS. Prefiks ID, seperti `us.`, `eu.`, atau `global.`, menentukan tempat model berjalan. Untuk ID yang ditawarkan setiap region, lihat [Supported Regions and models for inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html) milik AWS.

Atur juga `execution_identity` (java, php: `executionIdentity`; csharp, go: `ExecutionIdentity`), yang diwajibkan oleh Amazon Bedrock. Ini menyebutkan peran IAM yang digunakan untuk menjalankan sesi agen, kecuali sebuah sesi menyebutkan peran lain. Dalam sesi coordinator, subagen berjalan dengan peran sesi tersebut, bukan peran agen mereka sendiri.

Peran sesi memerlukan izin yang berbeda dari peran yang menandatangani permintaan Anda. Claude Managed Agents memiliki aksi IAM `bedrock:` miliknya sendiri. [Panduan AWS untuk Claude Managed Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html) mencantumkan izin untuk kedua peran tersebut.

Untuk format `execution_identity` (java, php: `executionIdentity`; csharp, go: `ExecutionIdentity`) dan contoh permintaan, lihat [Run your first agent on Amazon Bedrock AgentCore Runtime](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-first-agent.html) milik AWS.

## Memilih sandbox sesi

Saat Anda membuat sesi, atur `environment_id` (java: `environmentId`; php: `environmentID`; csharp, go: `EnvironmentID`) miliknya ke Amazon Resource Name (ARN) dari sandbox tempat alat-alatnya berjalan:

* **Di akun AWS Anda:** Gunakan ARN dari AgentCore Runtime Anda atau salah satu endpoint-nya.
* **Di mesin Anda sendiri:** Gunakan [ARN environment yang di-host sendiri](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-self-hosted.html) dari proyek Amazon Bedrock Anda.

## Apa yang berbeda dari panduan lainnya

Berikut adalah perbedaan utamanya, per panduan:

| Panduan | Di Amazon Bedrock |
| ----- | ----- |
| [Definisikan agen Anda](https://platform.claude.com/docs/id/managed-agents/agent-setup) | Agen baru memerlukan [ID profil inferensi dan peran IAM](https://platform.claude.com/docs/id/managed-agents/amazon-bedrock#set-the-agents-model-and-role). |
| [Memulai sesi](https://platform.claude.com/docs/id/managed-agents/sessions) | Tidak ada API environment. ID environment adalah [ARN yang memilih sandbox](https://platform.claude.com/docs/id/managed-agents/amazon-bedrock#choose-the-sessions-sandbox). |
| [Alat](https://platform.claude.com/docs/id/managed-agents/tools) | Pencarian web dan web fetch tidak tersedia. Menyebutkan salah satunya di `configs` (csharp, go: `Configs`) toolset agen, bahkan untuk menonaktifkannya, akan mengembalikan error 400. |
| [Konektor MCP](https://platform.claude.com/docs/id/managed-agents/mcp-connector) | Server MCP adalah AgentCore Gateway, yang disebutkan dengan ARN, bukan dengan URL. Sebuah gateway menyimpan kredensial alat-alatnya dan [menetapkan nama alat](https://platform.claude.com/docs/id/managed-agents/amazon-bedrock#use-the-gateways-tool-names). |
| [Kebijakan izin](https://platform.claude.com/docs/id/managed-agents/permission-policies) | Toolset memiliki [default kebijakan izin](https://platform.claude.com/docs/id/managed-agents/amazon-bedrock#permission-policy-defaults) yang berbeda. Sebuah panggilan dapat berjalan tanpa persetujuan, dan klien Anda harus [menangani panggilan yang menunggu](https://platform.claude.com/docs/id/managed-agents/amazon-bedrock#handle-calls-that-wait). |
| [Skills](https://platform.claude.com/docs/id/managed-agents/skills) | Tidak ada Skills API, dan tidak ada skill bawaan. Skill adalah folder di sandbox atau, dengan AgentCore Runtime, di Amazon S3. |
| [Menambahkan file](https://platform.claude.com/docs/id/managed-agents/files) | Tidak ada Files API. Sesi baru menyebutkan file dan folder di sandbox atau, dengan AgentCore Runtime, di [bucket Amazon S3](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-s3-folders-and-files.html). |
| [Menggunakan memori agen](https://platform.claude.com/docs/id/managed-agents/memory) | Memory store tidak di-mount sebagai direktori. Tambahkan toolset memori, `memory_toolset_20261030`, ke alat agen. [Kebijakan izin default](https://platform.claude.com/docs/id/managed-agents/amazon-bedrock#permission-policy-defaults)-nya menjalankan panggilan, termasuk penghapusan, tanpa persetujuan. |
| [Orkestrasi multiagen](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration) | Hanya tipe multiagen `coordinator` yang tersedia, bukan `multiagent_20261001` atau advisor. |

Fitur-fitur ini tidak tersedia, jadi lakukan hal berikut sebagai gantinya:

| Fitur | Sebagai gantinya |
| ----- | ----- |
| [Pengaturan geo inferensi](https://platform.claude.com/docs/id/managed-agents/agent-setup#pin-the-inference-geo) | Pilih lokasi dengan [prefiks ID model](https://platform.claude.com/docs/id/managed-agents/amazon-bedrock#set-the-agents-model-and-role). |
| [Deployment terjadwal](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments) | Mulai sesi dengan Amazon EventBridge Scheduler. |
| [Anggaran sesi](https://platform.claude.com/docs/id/managed-agents/budgets) | Lacak field `usage` (csharp, go: `Usage`) setiap sesi di aplikasi Anda. |

Fitur-fitur ini juga tidak tersedia:

* [Vault kredensial](https://platform.claude.com/docs/id/managed-agents/vaults)
* [Dreams](https://platform.claude.com/docs/id/managed-agents/dreams)
* [Alur kerja dinamis](https://platform.claude.com/docs/id/managed-agents/workflow-runs)
* [Mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode)
* [Sumber daya repositori GitHub](https://platform.claude.com/docs/id/managed-agents/github)
* [Outcome sesi](https://platform.claude.com/docs/id/managed-agents/define-outcomes)
* [Notifikasi webhook](https://platform.claude.com/docs/id/managed-agents/webhooks)

Untuk contoh permintaan dengan gateway, skill, memori, dan tipe `coordinator`, lihat [Add tools and skills](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-tools.html) milik AWS.

Untuk informasi lebih lanjut tentang di mana API di Amazon Bedrock berbeda dari layanan yang di-host oleh Anthropic, dan apa yang harus digunakan sebagai gantinya, lihat [Claude Managed Agents preview availability and limitations](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html) milik AWS.

## Default kebijakan izin

Sebuah toolset mendapatkan [kebijakan izin](https://platform.claude.com/docs/id/managed-agents/permission-policies) default ketika Anda tidak mengaturnya di [field `default_config` (java, php: `defaultConfig`; csharp, go: `DefaultConfig`)](https://platform.claude.com/docs/id/managed-agents/permission-policies#set-a-policy-for-a-toolset) miliknya:

| Toolset | Kebijakan default | Efek |
| ----- | ----- | ----- |
| Toolset agen dan toolset MCP | [`auto`](https://platform.claude.com/docs/id/managed-agents/permission-policies#let-the-server-evaluate-each-call-with-auto) | Sebuah panggilan dapat berjalan tanpa persetujuan Anda, menunggu persetujuan tersebut, atau ditolak. |
| Toolset agen dan toolset MCP, ketika `auto` tidak tersedia | `always_ask` | Setiap panggilan menunggu persetujuan Anda. |
| Toolset memori | `always_allow` | Agen menulis dan menghapus memori tanpa persetujuan Anda. |

Di bawah `auto`, Claude Managed Agents dapat mengirim permintaan model tambahan untuk mengevaluasi panggilan alat. Untuk cara AWS menagihnya, lihat bagian Charges di [panduan AWS untuk Claude Managed Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html).

Kebijakan toolset MCP mencakup alat yang ditambahkan kemudian oleh gateway-nya, sehingga di bawah `auto` alat-alat tersebut dapat berjalan tanpa persetujuan Anda.

Untuk melihat kebijakan mana yang didapatkan sebuah toolset, baca `default_config.permission_policy` (java, php: `defaultConfig.permissionPolicy`; csharp, go: `DefaultConfig.PermissionPolicy`) miliknya dalam respons saat Anda membuat atau memperbarui agen. Konsol Amazon Bedrock mengatur nilainya sendiri, jadi baca kembali juga agen yang Anda buat di sana.

Atur `permission_policy` (java, php: `permissionPolicy`; csharp, go: `PermissionPolicy`) pada setidaknya satu alat kustom. Jika tidak, event `agent.custom_tool_use` tidak memiliki [field `evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`)](https://platform.claude.com/docs/id/managed-agents/permission-policies#see-how-each-call-was-evaluated).

### Menangani panggilan yang menunggu

Ketika sebuah panggilan menunggu, sesi menunggu tanpa batas waktu hingga klien Anda [merespons permintaan konfirmasi](https://platform.claude.com/docs/id/managed-agents/permission-policies#respond-to-confirmation-requests) atau menginterupsi sesi. Kirim setiap konfirmasi dalam permintaannya sendiri.

Di AgentCore Runtime, penantian yang lama dapat melampaui umur container sesi dan file di dalamnya.

Di Claude API, panggilan toolset agen tidak menunggu secara default, sehingga klien yang ditulis untuknya mungkin tidak memiliki penanganan ini.

### Mewajibkan persetujuan

Jika seseorang harus menyetujui panggilan sebuah toolset, atur `{"type": "always_ask"}` di dua tempat: `default_config.permission_policy` (java, php: `defaultConfig.permissionPolicy`; csharp, go: `DefaultConfig.PermissionPolicy`) milik toolset dan setiap [entri `configs` (csharp, go: `Configs`)](https://platform.claude.com/docs/id/managed-agents/permission-policies#override-an-individual-tool-policy) yang menyebutkan kebijakan lain. Untuk agen baru, lakukan ini dalam permintaan yang membuatnya. Jika sebuah sesi menimpa alat agen, lakukan ini juga dalam override tersebut, karena override itu menggantikan alat-alat agen.

<Warning>
  Pembaruan menggantikan `tools` (csharp, go: `Tools`) agen. Pada dua langkah pertama, kirim juga semua isi field tersebut yang ingin Anda pertahankan. Jika Anda menghilangkan entri yang menonaktifkan sebuah alat, alat tersebut dapat menjadi aktif.
</Warning>

Untuk mengubah agen yang sudah ada, ikuti langkah-langkah berikut:

1. Baca agen, lalu perbarui dengan `{"type": "always_ask"}` pada toolset dan pada setiap entri yang menampilkan kebijakan lain.

2. Baca kembali agen. Jika sebuah entri menampilkan kebijakan lain, perbarui agen dengan `{"type": "always_ask"}` pada entri tersebut.

3. Jika sebuah coordinator mencantumkan agen ini, perbarui coordinator agar menyebutkan versi baru. Sampai saat itu, perubahan tidak menjangkau sesi baru milik coordinator. Dalam pembaruan tersebut, lakukan hal berikut:

   * Kirim seluruh daftar agennya, karena pembaruan [menggantikan daftar agen](https://platform.claude.com/docs/id/managed-agents/agent-setup#update-semantics).
   * Pertahankan `version` (csharp, go: `Version`) dari setiap entri lainnya, karena entri tanpa versi akan berpindah ke versi terbaru agen tersebut.

4. Periksa cara Anda memulai sesi baru. Pembaruan tidak menjangkau sesi yang menyebutkan versi agen yang lebih lama atau yang menimpa alat agen.

5. [Arsipkan setiap sesi yang sudah ada](https://platform.claude.com/docs/id/managed-agents/session-operations#archiving-a-session) dari agen ini atau dari coordinator yang mencantumkannya, lalu mulai sesi baru. Pembaruan tidak menjangkau sesi yang sudah ada.

Kebijakan sebuah entri menimpa kebijakan toolset-nya. Saat Anda mengirim sebuah toolset, apa yang Anda kirim menentukan kebijakan setiap entri:

* **Entri tanpa kebijakan** disimpan dengan kebijakan toolset dari permintaan tersebut.
* **Entri yang Anda baca dan kirim kembali** mempertahankan kebijakannya, bahkan jika Anda mengubah kebijakan toolset.
* **Entri yang Anda hilangkan** akan dibuang, sehingga alatnya mengikuti pengaturan toolset, termasuk apakah alat tersebut aktif.

Entri untuk alat MCP hanya berlaku jika memiliki [nama persis alat tersebut](https://platform.claude.com/docs/id/managed-agents/amazon-bedrock#use-the-gateways-tool-names).

## Menggunakan nama alat dari gateway

Target adalah apa yang Anda tempatkan di balik gateway, seperti fungsi AWS Lambda atau server MCP Anda sendiri. Gateway menamai alat-alat sebuah target `<target>___<tool>`, dengan tiga garis bawah. Misalnya, alat `search_tickets` pada target bernama `tickets` adalah `tickets___search_tickets`.

<Warning>
  Di `configs` (csharp, go: `Configs`) toolset MCP, nama yang tidak cocok dengan alat apa pun tidak memunculkan error. Alat yang ingin Anda nonaktifkan dapat tetap aktif. Di bawah `auto` atau `always_allow`, panggilan yang ingin Anda tahan untuk persetujuan dapat berjalan tanpa persetujuan tersebut.
</Warning>

Di setiap entri, gunakan nama persis alat dari [daftar alat gateway](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-using-mcp-list.html). Jika tidak, alat tersebut mengikuti `default_config` (java, php: `defaultConfig`; csharp, go: `DefaultConfig`) toolset, meskipun entri tersebut muncul saat Anda membaca kembali agen. Periksa kembali nama-nama tersebut setiap kali target atau alat gateway berubah.
