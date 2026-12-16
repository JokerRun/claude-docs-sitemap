---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/amazon-bedrock
fetched_at: 2026-12-16T02:11:42.247658Z
sha256: 2adaeb75fed9015ed1b6d94caf44715d6c622ac4a04122e127bb6720c867d07c
---

---
title: Claude Managed Agents untuk Amazon Bedrock
url: https://platform.claude.com/docs/id/managed-agents/amazon-bedrock
description: Siapkan SDK untuk memanggil Claude Managed Agents di Amazon Bedrock, dan lihat kebijakan izin default di sana.
---

[Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) tersedia dalam versi beta di Amazon Bedrock, tempat AWS mengoperasikan dan menagihnya. Anda mengirim permintaan ke Amazon Bedrock dan menandatanganinya dengan kredensial AWS Anda. Alat bawaan agen berjalan di akun AWS Anda sendiri atau di mesin Anda sendiri.

Claude Managed Agents di Amazon Bedrock bekerja dengan layanan AWS lainnya:

* **Amazon Bedrock AgentCore Runtime** memberikan setiap sesi container-nya sendiri ketika alat bawaan agen berjalan di atasnya di akun AWS Anda.
* **Amazon Bedrock AgentCore Gateway** menghubungkan agen ke alat MCP dan mengontrol akses dengan peran IAM yang Anda tentukan. Alat-alat ini mencakup Web Search Tool milik AWS, yang dijelaskan AWS di halaman [Add tools and skills](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-tools.html) miliknya.
* **Amazon EventBridge** memungkinkan Anda menjalankan agen sesuai jadwal.

## Menyiapkan akun AWS Anda

Untuk menyiapkan akun AWS Anda, membuat agen, dan menjalankan sesi, lihat [dokumentasi AWS untuk Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html). Dokumentasi AWS juga mencantumkan di mana API di Amazon Bedrock berbeda dari layanan yang di-host oleh Anthropic.

## Menyiapkan SDK

SDK memanggil Claude Managed Agents melalui klien yang berbeda dari klien di [Claude di Amazon Bedrock (`bedrock-mantle`)](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#making-your-first-request).

<Steps>
  <Step title="Instal SDK">
    Instal [versi terbaru SDK](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#install-an-sdk) dengan perintah di halaman Claude di Amazon Bedrock. Paket yang sama sudah menyertakan klien ini. Jika Anda sudah memiliki SDK, tingkatkan versinya dengan package manager Anda.
  </Step>

  <Step title="Atur variabel lingkungan Anda">
    Atur `AWS_REGION` ke [region tempat Claude Managed Agents tersedia](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#claude-managed-agents-regions). Hapus pengaturan `AWS_BEARER_TOKEN_BEDROCK` agar klien menandatangani permintaan Anda dengan kredensial AWS Anda.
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
    </CodeGroup>
  </Step>
</Steps>

## Menemukan agen, sesi, dan memory store

Di Amazon Bedrock, SDK mendukung tiga sumber daya Claude Managed Agents. Gunakan nama-nama dalam tabel ini, bahkan ketika panduan Claude Managed Agents lainnya menampilkan nama yang berbeda:

| Sumber daya | Pada klien |
| ----- | ----- |
| Agen | `client.beta.agents` (csharp: `client.Beta.Agents`; go: `client.Beta.Bedrock.Agents`; java: `client.beta().bedrock().agents()`; php: `$client->beta->agents`) |
| Sesi | `client.beta.sessions` (csharp: `client.Beta.Sessions`; go: `client.Beta.Bedrock.Sessions`; java: `client.beta().bedrock().sessions()`; php: `$client->beta->sessions`) |
| Memory store | `client.beta.memory_stores` (typescript: `client.beta.memoryStores`; csharp: `client.Beta.MemoryStores`; go: `client.Beta.Bedrock.MemoryStores`; java: `client.beta().bedrock().memoryStores()`; php: `$client->beta->memoryStores`) |

Sumber daya ini juga memiliki tipe parameternya sendiri, seperti `BedrockAgentCreateParams` (csharp: `Anthropic.Models.Beta.Bedrock.Agents.BedrockAgentCreateParams`; go: `anthropic.BetaBedrockAgentNewParams`; java: `com.anthropic.models.beta.bedrock.agents.BedrockAgentCreateParams`) untuk membuat agen. Tipe tersebut memerlukan `execution_identity` (java, php: `executionIdentity`; csharp, go: `ExecutionIdentity`). Untuk nilai yang diterima oleh `execution_identity` (java, php: `executionIdentity`; csharp, go: `ExecutionIdentity`) dan `model` (csharp, go: `Model`), lihat [dokumentasi AWS](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html).

## Default kebijakan izin

Di Amazon Bedrock, toolset agen dan toolset MCP mendapatkan [kebijakan izin](https://platform.claude.com/docs/id/managed-agents/permission-policies) default-nya sendiri, yang sama untuk keduanya. Sebuah toolset tidak memiliki kebijakan izin ketika [field `default_config` (java, php: `defaultConfig`; csharp, go: `DefaultConfig`)](https://platform.claude.com/docs/id/managed-agents/permission-policies#set-a-policy-for-a-toolset) miliknya tidak menyebutkan kebijakan apa pun atau dihilangkan.

* Toolset agen atau toolset MCP yang dikirim oleh sebuah permintaan tanpa kebijakan izin mendapatkan [kebijakan `auto`](https://platform.claude.com/docs/id/managed-agents/permission-policies#let-the-server-evaluate-each-call-with-auto), atau `always_ask` ketika `auto` tidak tersedia.
* Dalam respons terhadap permintaan yang mengirim toolset tersebut, `default_config.permission_policy` (java, php: `defaultConfig.permissionPolicy`; csharp, go: `DefaultConfig.PermissionPolicy`) miliknya menunjukkan kebijakan mana dari keduanya yang didapatkannya.
* Sebuah [entri `configs` (csharp, go: `Configs`)](https://platform.claude.com/docs/id/managed-agents/permission-policies#override-an-individual-tool-policy) yang tidak menyebutkan kebijakan mendapatkan kebijakan yang dipegang oleh `default_config` (java, php: `defaultConfig`; csharp, go: `DefaultConfig`) toolset-nya saat toolset tersebut disimpan.
* Ketika Anda membaca kembali agen, entri tersebut menampilkan kebijakan itu. Jika Anda mengirim kembali alat-alat tersebut dan hanya mengubah `default_config` (java, php: `defaultConfig`; csharp, go: `DefaultConfig`), entri tersebut mempertahankan kebijakan itu. Entri yang dikirim lagi tanpa kebijakan akan mengambil apa yang saat itu dipegang oleh `default_config` (java, php: `defaultConfig`; csharp, go: `DefaultConfig`).
* Di bawah `always_ask`, tidak ada panggilan yang berjalan tanpa persetujuan Anda, dan di bawah `auto`, sebuah panggilan dapat menunggu persetujuan tersebut atau ditolak. Klien yang ditulis untuk Claude API, di mana panggilan toolset agen tidak dijeda secara default, harus menangani permintaan konfirmasi di sini: lihat [Menanggapi permintaan konfirmasi](https://platform.claude.com/docs/id/managed-agents/permission-policies#respond-to-confirmation-requests).
* Di bawah `auto`, panggilan dari alat yang ditambahkan kemudian oleh server MCP dievaluasi seperti panggilan lainnya dan dapat berjalan tanpa persetujuan Anda. Jika seseorang harus menyetujui panggilan sebuah toolset, atur `default_config.permission_policy` (java, php: `defaultConfig.permissionPolicy`; csharp, go: `DefaultConfig.PermissionPolicy`) miliknya ke `always_ask`. Atur juga `always_ask` pada setiap entri `configs` (csharp, go: `Configs`) yang menampilkan kebijakan lain saat Anda membaca kembali agen, karena kebijakan milik entri itu sendiri menimpa kebijakan toolset-nya.
* Atur `permission_policy` (java, php: `permissionPolicy`; csharp, go: `PermissionPolicy`) pada setidaknya satu alat kustom. Jika tidak, event `agent.custom_tool_use` tidak memiliki [field `evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`)](https://platform.claude.com/docs/id/managed-agents/permission-policies#see-how-each-call-was-evaluated).
* Untuk agen yang Anda buat di konsol Amazon Bedrock, lihat [dokumentasi AWS](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html) untuk nilai yang diatur oleh konsol.
