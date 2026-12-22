---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/workload-authorization-grants
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: b1ef482801e58baa1915fd91eaacc37d043fa91b41aafc4d1bec90e866a4f3af
---

---
title: Workload authorization grants
url: https://platform.claude.com/docs/id/managed-agents/workload-authorization-grants
description: Izinkan agen memanggil server MCP yang dilindungi OAuth sebagai dirinya sendiri, tanpa rahasia yang perlu Anda simpan.
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
  zdr:
    eligibility: not-eligible
    note: Tidak memiliki kelayakan ZDR, kecuali untuk Managed Agents yang di-host sendiri di bawah Legacy ZDR. Sesi adalah sumber daya stateful; transkrip tetap tersimpan hingga Anda menghapusnya.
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
    Claude API: beta
---

<Note>
  Workload authorization grant sedang dalam tahap beta dan tersedia berdasarkan permintaan. [Minta akses](https://claude.com/form/workload-authorization-grants) untuk organisasi Anda.
</Note>

Workload authorization grant (WAG) adalah bagian dari identitas agen di Claude Managed Agents. WAG memungkinkan agen mengakses server MCP di bawah identitasnya sendiri, bukan sebagai Anda. Tidak ada token atau rahasia yang perlu Anda buat, simpan, atau rotasi. WAG didasarkan pada [spesifikasi draf Workload Authorization Grant](https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/).

Gunakan WAG ketika agen tidak bertindak untuk satu pengguna tertentu, seperti agen yang melakukan triase semua tiket dukungan baru. Sebaliknya, jika agen bertindak untuk pengguna tertentu, seperti untuk membaca email mereka, simpan token pengguna tersebut sebagai gantinya (lihat [Autentikasi dengan vault](https://platform.claude.com/docs/id/managed-agents/vaults)).

## Cara kerjanya

Anda menyiapkan kredensial sekali, dan Anthropic memperoleh token akses setiap kali agen membutuhkannya:

1. **Anda menambahkan kredensial `wag` ke vault.** Respons menyertakan URL issuer yang mengidentifikasi organisasi Anda. Anda mendaftarkan issuer tersebut ke server otorisasi milik server MCP.
2. **Anthropic menandatangani grant.** Ketika sesi memanggil server MCP, Anthropic menandatangani grant, yaitu “JSON Web Token” (token web JSON) berumur pendek, atau JWT, yang mengidentifikasi agen dan organisasi Anda. Untuk semua yang disertakan dalam grant, lihat [Claim grant](https://platform.claude.com/docs/id/managed-agents/accept-workload-authorization-grants#grant-claims).
3. **Anthropic menukar grant dengan token akses.** Anthropic mengirim grant ke server otorisasi milik server MCP dan menerima token akses sebagai gantinya. Kemudian Anthropic memanggil server MCP dengan token tersebut.

## Sebelum Anda mulai

Anda memerlukan hal-hal berikut:

* **Akses untuk organisasi Anda:** [Minta akses](https://claude.com/form/workload-authorization-grants) jika Anda belum melakukannya.
* **Server MCP yang mendukung WAG:** Periksa dokumentasi server untuk memastikan dukungannya. Jika Anda menjalankan server sendiri, lihat [Menerima workload authorization grant](https://platform.claude.com/docs/id/managed-agents/accept-workload-authorization-grants).
* **Agen yang menggunakan server:** Lihat [Mendeklarasikan server MCP pada agen](https://platform.claude.com/docs/id/managed-agents/mcp-connector#declare-mcp-servers-on-the-agent).
* **Izin untuk membuat vault dan kredensial di workspace tempat agen Anda berjalan:** Peran organisasi `developer` memiliki izin ini di Default Workspace, dan [peran Workspace Developer](https://platform.claude.com/docs/id/manage-claude/workspaces#workspace-roles-and-permissions) memilikinya di workspace lain. Autentikasi dengan [masuk melalui CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication), [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation), atau [kunci API pengembang](https://platform.claude.com/docs/id/manage-claude/api-keys). Kunci Admin API tidak didukung.

## Menyiapkan kredensial

<Steps>
  <Step title="Buat vault">
    [Buat vault](https://platform.claude.com/docs/id/managed-agents/vaults#create-a-vault) untuk kredensial `wag` Anda. Kredensial `wag` menentukan server mana yang dipanggil, bukan agen mana yang memanggil. Agen yang berbagi vault tidak berbagi identitas: grant setiap agen membawa ID agennya sendiri, dan setiap agen mendapatkan token aksesnya sendiri.

    <CodeGroup>
      <CodeGroupItem>
        Contoh ini menggunakan token dari [masuk melalui CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication). Di server atau di CI, gunakan token dari [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation) sebagai gantinya. Anda juga dapat meneruskan kunci API pengembang di header ini.

        ```bash cURL
        curl --fail-with-body -sS https://api.anthropic.com/v1/vaults \
          -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
          -H "anthropic-version: 2026-10-21" \
          -H "anthropic-beta: managed-agents-2026-04-01" \
          -H "content-type: application/json" \
          -d '{"display_name": "Service accounts"}'
        ```
      </CodeGroupItem>

      <CodeGroupItem>
        ```bash CLI
        ant apply vaults/service_accounts.yaml
        ```

        <File filename="vaults/service_accounts.yaml">
          ```yaml
          # yaml-language-server: $schema=https://platform.claude.com/schemas/ant/beta/vault.json
          display_name: Service accounts
          ```
        </File>

        [`ant apply`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/apply) membuat vault dari `vaults/service_accounts.yaml`, mencetak ID-nya, dan mencatatnya di `claude-lock.json`.
      </CodeGroupItem>

      ```python Python
      vault = client.beta.vaults.create(display_name="Service accounts")
      print(vault.id)
      ```

      ```typescript TypeScript
      const vault = await client.beta.vaults.create({ display_name: "Service accounts" });
      console.log(vault.id);
      ```

      ```csharp C#
      var vault = await client.Beta.Vaults.Create(new() { DisplayName = "Service accounts" });
      Console.WriteLine(vault.ID);
      ```

      ```go Go
      vault, err := client.Beta.Vaults.New(ctx, anthropic.BetaVaultNewParams{
      	DisplayName: "Service accounts",
      })
      if err != nil {
      	panic(err)
      }
      fmt.Println(vault.ID)
      ```

      ```java Java
      var vault = client.beta().vaults().create(VaultCreateParams.builder()
          .displayName("Service accounts")
          .build());
      IO.println(vault.id());
      ```

      ```php PHP
      $vault = $client->beta->vaults->create(displayName: 'Service accounts');
      echo $vault->id . "\n";
      ```

      ```ruby Ruby
      vault = client.beta.vaults.create(display_name: "Service accounts")
      puts vault.id
      ```

      ```rust Rust
      let params = VaultCreateParams::new("Service accounts");
      let vault = client.beta().vaults().create(params).await?;
      println!("{}", vault.id);
      ```

      ```hcl Terraform
      resource "anthropic_beta_vault" "service_accounts" {
        display_name = "Service accounts"
      }
      ```
    </CodeGroup>

    Salin ID vault dari output. Anda akan menggunakannya pada langkah berikutnya.
  </Step>

  <Step title="Tambahkan kredensial ke vault">
    Buat kredensial dengan `type` diatur ke `wag` dan field berikut. Dokumentasi server MCP memberi tahu Anda field opsional mana yang perlu diatur. Field ini tidak dapat diubah, jadi untuk mengubah salah satunya, [ganti kredensial](https://platform.claude.com/docs/id/managed-agents/workload-authorization-grants#if-you-need-to-change-a-credential).

    * **`mcp_server_url` (java: `mcpServerUrl`; php: `mcpServerURL`; csharp: `McpServerUrl`; go: `MCPServerURL`):** URL `https` server, sebagaimana dideklarasikan pada agen.
    * **`scope` (csharp, go: `Scope`) (opsional):** Scope OAuth yang diminta, dipisahkan dengan spasi. Server otorisasi menentukan scope mana yang diberikan. Jika Anda menghilangkannya, server otorisasi menerapkan scope default-nya atau menolak permintaan.
    * **`aud_tenant` (java, php: `audTenant`; csharp, go: `AudTenant`) (opsional):** Pengidentifikasi akun Anda di server otorisasi, seperti `acme-prod`. Atur field ini jika server memerlukannya, biasanya ketika Anda memiliki [beberapa akun di satu server](https://platform.claude.com/docs/id/managed-agents/workload-authorization-grants#if-you-have-several-accounts-on-one-server).

    Sebelum Anda menjalankan contoh, ganti nilai-nilai berikut:

    * **`vlt_011CZkZDLs7fYzm1hXNPeRjv`:** ID vault yang Anda buat.
    * **`https://mcp.example.com/mcp`:** URL server MCP Anda.
    * **`tickets:read`:** Scope yang diminta. Jika Anda tidak memerlukan scope apa pun, hapus field tersebut.

    <CodeGroup>
      <CodeGroupItem>
        Contoh ini menggunakan token dari [masuk melalui CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication), tetapi salah satu dari [kredensial yang didukung](https://platform.claude.com/docs/id/managed-agents/workload-authorization-grants#before-you-begin) dapat digunakan di header ini.

        ```bash cURL
        curl --fail-with-body -sS \
          https://api.anthropic.com/v1/vaults/vlt_011CZkZDLs7fYzm1hXNPeRjv/credentials \
          -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
          -H "anthropic-version: 2026-10-21" \
          -H "anthropic-beta: managed-agents-2026-04-01" \
          -H "content-type: application/json" \
          -d '{
            "display_name": "Tickets",
            "auth": {
              "type": "wag",
              "mcp_server_url": "https://mcp.example.com/mcp",
              "scope": "tickets:read"
            }
          }'
        ```
      </CodeGroupItem>

      <CodeGroupItem>
        Teruskan `auth` dengan flag `--auth`, bukan melalui input standar. Beberapa rilis `ant` secara diam-diam membuang `scope` ketika diteruskan melalui input standar.

        ```bash CLI
        ant beta:vaults:credentials create \
          --vault-id vlt_011CZkZDLs7fYzm1hXNPeRjv \
          --display-name Tickets \
          --auth '{type: wag, mcp_server_url: "https://mcp.example.com/mcp", scope: "tickets:read"}'
        ```
      </CodeGroupItem>
    </CodeGroup>
  </Step>

  <Step title="Salin URL issuer Anda">
    Salin URL `issuer` dari objek `auth` dalam respons. URL ini mengidentifikasi organisasi Anda di setiap grant dan tidak dapat dibuka di browser. Semua kredensial `wag` Anda berbagi issuer yang sama.

    ```json
    {
      "type": "wag",
      "mcp_server_url": "https://mcp.example.com/mcp",
      "aud_tenant": null,
      "scope": "tickets:read",
      "issuer": "https://identity.anthropic.com/issuers/iss_abcdefghijklmnopqrstuv"
    }
    ```
  </Step>

  <Step title="Daftarkan issuer ke server otorisasi">
    Tempat Anda mendaftarkan issuer bergantung pada server MCP. Di dokumentasi atau pengaturan admin server, cari cara menerima workload authorization grant. Daftarkan URL issuer lengkap Anda di sana dan berikan akses kepada agen Anda. Jika Anda menjalankan server sendiri, lihat [Percayai issuer pelanggan](https://platform.claude.com/docs/id/managed-agents/accept-workload-authorization-grants#trust-a-customer-issuer).

    Anda mungkin juga memerlukan hal-hal berikut:

    * **ID agen:** Sertakan setiap agen yang memanggil server dalam [sesi multiagen](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#connect-agents-to-mcp-servers). [Agen inline](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#predefined-and-inline-agents) menggunakan identitas agen sesi.
    * **ID workspace:** Gunakan ID [workspace tempat sesi berjalan](https://platform.claude.com/docs/id/manage-claude/workspaces). ID ini mencakup setiap agen saat ini dan di masa mendatang di workspace tersebut.
  </Step>

  <Step title="Mulai sesi dengan vault">
    [Merujuk vault saat pembuatan sesi](https://platform.claude.com/docs/id/managed-agents/vaults#reference-the-vault-at-session-creation), seperti yang Anda lakukan dengan vault lainnya.
  </Step>
</Steps>

## Memeriksa hasilnya

Membuat kredensial tidak menghubungi server, jadi jalankan sesi untuk menguji penyiapan:

1. Kirim pesan ke sesi yang memerlukan salah satu alat server. Jika panggilan memerlukan persetujuan, [konfirmasi panggilan alat](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#confirm-a-tool-call).
2. Di [event sesi](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#list-past-events), cari event `agent.mcp_tool_result` dengan output alat. Jika Anda melihat error, lihat [Jika panggilan gagal](https://platform.claude.com/docs/id/managed-agents/workload-authorization-grants#if-a-call-fails).
3. Jika server MCP menyediakan log atau dasbor, periksa bahwa panggilan muncul di bawah agen yang Anda harapkan.

[Endpoint validasi untuk kredensial OAuth](https://platform.claude.com/docs/id/managed-agents/vaults#diagnose-an-o-auth-refresh-failure) tidak mendukung kredensial `wag`.

## Detail teknis, aturan, dan kasus khusus

### Cara token dibagikan dan diperbarui

Anthropic meminta token akses saat pertama kali sebuah panggilan membutuhkannya. Anthropic meminta token baru ketika token mendekati kedaluwarsa atau server mengembalikan 401. Setiap agen mendapatkan token aksesnya sendiri untuk setiap kredensial. Semua sesi untuk satu agen yang menggunakan kredensial tersebut berbagi token itu. Agen inline atau [evaluasi hasil](https://platform.claude.com/docs/id/managed-agents/define-outcomes) menggunakan token agen sesi.

### Jika panggilan gagal

Jika Anthropic tidak dapat memperoleh token yang valid, atau server MCP menolak token, sesi melaporkan error:

* **Saat terhubung ke server:** Sesi memancarkan [event `session.error`](https://platform.claude.com/docs/id/managed-agents/mcp-connector#handle-connection-and-authentication-failures), dan giliran berlanjut tanpa alat server. Jenis error-nya adalah `mcp_authentication_failed_error` untuk grant atau token yang ditolak, dan `mcp_connection_failed_error` ketika endpoint token tidak tersedia.
* **Selama panggilan alat:** Sesi memancarkan event `agent.mcp_tool_result` dengan `is_error` (java, php: `isError`; csharp, go: `IsError`) diatur.

Untuk mencoba lagi, kirim pesan lain ke sesi. Setelah server otorisasi menolak grant, Anthropic menunggu sebelum mengirim grant lain, bahkan untuk sesi baru. Untuk segera meminta token baru, [ganti kredensial](https://platform.claude.com/docs/id/managed-agents/workload-authorization-grants#if-you-need-to-change-a-credential).

Anthropic membatasi berapa banyak grant yang ditandatanganinya untuk organisasi Anda setiap menit. Jika Anda melebihi batas tersebut, panggilan yang memerlukan token baru akan gagal hingga menit berikutnya.

### Jika Anda memiliki beberapa akun di satu server

Nama `aud_tenant` adalah singkatan dari “audience tenant.” Audience adalah server otorisasi yang menerima grant, dan tenant adalah akun Anda di server tersebut.

Satu server otorisasi sering melayani banyak akun, dan issuer Anda sama untuk semua akun Anda. Misalnya, Anda mungkin memiliki dua akun dengan sebuah issue tracker, `acme-prod` dan `acme-sandbox`, di balik URL server MCP yang sama. Buat satu kredensial untuk setiap akun, di vault terpisah, dan atur `aud_tenant` (java, php: `audTenant`; csharp, go: `AudTenant`) ke pengidentifikasi akun tersebut. Server otorisasi kemudian dapat menerbitkan token untuk akun yang benar. Sebuah sesi menggunakan satu kredensial untuk setiap URL server, jadi rujuk hanya vault untuk akun yang Anda inginkan.

### Jika Anda menggunakan penyedia identitas

Menggunakan penyedia identitas untuk mengontrol agen mana yang mendapatkan akses sedang dalam tahap beta. Untuk detail integrasi, sebutkan penyedia Anda saat Anda meminta akses.

### Jika Anda perlu mengubah kredensial

Anda dapat memperbarui `display_name` (java, php: `displayName`; csharp, go: `DisplayName`) dan `metadata` (csharp, go: `Metadata`), tetapi tidak dengan field di dalam `auth` (csharp, go: `Auth`). Untuk mengubah salah satu field tersebut, catat nilai kredensial saat ini, arsipkan atau hapus kredensial, lalu buat yang baru. Kredensial `wag` yang diarsipkan tidak memiliki nilai untuk `scope` (csharp, go: `Scope`), `aud_tenant` (java, php: `audTenant`; csharp, go: `AudTenant`), atau `issuer` (csharp, go: `Issuer`).

### Jika kredensial lain cocok dengan server yang sama

Kredensial `wag` mengikuti aturan yang sama dengan kredensial MCP lainnya. Lihat [Menambahkan kredensial](https://platform.claude.com/docs/id/managed-agents/vaults#add-a-credential) untuk duplikat dalam satu vault, dan [Merujuk vault saat pembuatan sesi](https://platform.claude.com/docs/id/managed-agents/vaults#reference-the-vault-at-session-creation) untuk kecocokan di beberapa vault.

### Batas field

| Field | Maksimum | Format |
| ----- | ----- | ----- |
| `mcp_server_url` (java: `mcpServerUrl`; php: `mcpServerURL`; csharp: `McpServerUrl`; go: `MCPServerURL`) | 2.047 karakter | Port default, hostname ASCII publik tanpa titik di akhir, tanpa nama pengguna atau kata sandi |
| `scope` (csharp, go: `Scope`) | 512 karakter, 16 nilai | Nilai scope OAuth, tidak termasuk scope yang dicadangkan Anthropic |
| `aud_tenant` (java, php: `audTenant`; csharp, go: `AudTenant`) | 256 karakter | ASCII yang dapat dicetak tanpa spasi |

URL server MCP tidak dapat mengarah ke [tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/overview).

## Ketersediaan

Workload authorization grants dalam versi beta di semua model.

### Dukungan API

#### Claude API

| API | Status | Model |
| ----- | ----- | ----- |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Beta | [Semua model](https://platform.claude.com/docs/id/models/overview) |

### Header beta yang diperlukan

[Ikhtisar header beta](https://platform.claude.com/docs/id/api/beta-headers)

Header beta memungkinkan Anda mengakses fitur eksperimental dan kemampuan model baru sebelum menjadi bagian dari API standar.

* `managed-agents-2026-04-01`

### Penanganan data

[Ikhtisar penanganan data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility)

| Item | Retensi data nol | HIPAA |
| ----- | ----- | ----- |
| Status | Tidak layak | Tidak layak |
| Detail | Tidak memiliki kelayakan ZDR, kecuali untuk Managed Agents yang di-host sendiri di bawah Legacy ZDR. Sesi adalah sumber daya stateful; transkrip tetap tersimpan hingga Anda menghapusnya. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/managed-agents/self-hosted-data-and-access#how-long-data-is-kept) | Tidak memiliki kelayakan HIPAA. Berlaku untuk semua subfitur Managed Agents. |

Endpoint yang berlaku:

* `/v1/agents`
* `/v1/sessions`
* `/v1/environments`

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Kebijakan izin" icon="check" href="https://platform.claude.com/docs/id/managed-agents/permission-policies">
    Kontrol kapan agen dapat menjalankan alat server.
  </Card>
</CardGroup>
