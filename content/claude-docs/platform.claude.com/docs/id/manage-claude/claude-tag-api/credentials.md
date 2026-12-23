---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credentials
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: a9bcc5bfdd3e29ccdb065f7a165871ab6ae4fa668136ddc34978dfa4e0eb19f2
---

---
title: Kelola kredensial Claude Tag Bundle
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credentials
description: Tambahkan, baca, perbarui, dan hapus kredensial yang digunakan Claude untuk memanggil layanan luar melalui sebuah Bundle.
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

Sebuah [Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles) dapat menyimpan kredensial untuk layanan luar, seperti API penagihan Anda, sehingga Claude dapat bekerja dengan layanan tersebut dari Slack. Dengan Claude Tag API, sistem Anda sendiri menambahkan kredensial tersebut dan merotasi secret-nya.

## Kapan menggunakan kredensial Bundle

Gunakan kredensial Bundle ketika Anda:

* Ingin Claude memanggil layanan yang menerima kunci API, kata sandi, atau kunci privat
* Merotasi secret dari pipeline atau secrets manager
* Harus mengaudit kredensial mana saja yang disimpan oleh sebuah Bundle
* Perlu Claude berhenti menggunakan sebuah kredensial

Jika layanan menggunakan metode lain, seperti masuk melalui OAuth atau client secret, [tambahkan konektor ke Bundle di claude.ai](https://claude.com/docs/claude-tag/admins/add-connections#create-a-bundle). Jika layanan tidak memerlukan kredensial, [izinkan host-nya](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domains#allow) sebagai gantinya. Untuk GitHub, [tambahkan repositori ke Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-bundle-repositories).

## Cara kerja kredensial Bundle

Misalkan sebuah Bundle yang dilampirkan ke channel dukungan Anda memiliki kredensial untuk `billing.example.com`. Claude menjalankan perintah seperti `curl` untuk memanggil host tersebut melalui HTTPS. Claude Tag mengizinkan permintaan tersebut dan menambahkan secret atau access token yang diperolehnya menggunakan secret tersebut.

Claude Tag tidak memberikan secret kepada Claude, dan tidak ada respons dari API ini yang memuatnya. Claude memang membaca respons layanan, sehingga Claude dapat melihat secret jika layanan mengulanginya.

## Sebelum Anda memulai

Selain [prasyarat Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api#prerequisites), Anda memerlukan hal berikut:

* **Scope:** Kunci Admin API Enterprise di `ANTHROPIC_API_KEY` memerlukan `read:claude_tag` untuk membaca dan `write:claude_tag` untuk melakukan perubahan.
* **ID Bundle:** [Temukan Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#list-bundles) untuk mendapatkan ID `capp_`-nya.
* **Lampiran:** [Lampirkan Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#attach) ke setiap channel atau workspace Slack tempat Claude harus menggunakan kredensialnya.

## Menambahkan kredensial

Pilih tipe kredensial berdasarkan secret yang Anda miliki:

| Yang Anda miliki | Tipe |
| ----- | ----- |
| Kunci API atau token untuk dikirim dalam header HTTP | [`bearer`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules#bearer) |
| Nama pengguna dan kata sandi | [`basic`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules#basic) |
| File kunci dari service account Google Cloud | [`gcp_service_account_key`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules#service-account-key) |
| Kunci privat untuk alur bearer OAuth 2.0 JSON Web Token (JWT) | [`oauth2_jwt_bearer`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules#jwt-bearer) |

Kirimkan nama, host layanan, dan objek `auth` (csharp, go: `Auth`) yang berisi secret. Claude dapat menggunakan kredensial tersebut dengan setiap metode HTTP. Kredensial mencakup setiap path kecuali Anda mengirimkan [prefiks path](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules#hosts-and-paths).

<Warning>
  Siapa pun yang dapat bekerja dengan Claude di tempat Bundle dilampirkan dapat meminta Claude menggunakan kredensial tersebut. Berikan kepada secret tersebut hanya akses yang dibutuhkan Claude.
</Warning>

Permintaan ini menambahkan kredensial `bearer` dengan secret dari variabel lingkungan `BILLING_API_KEY`. Tuliskan seluruh nilai header, termasuk skema apa pun seperti `Bearer`:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/credentials" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d @- <<EOF
  {
    "display_name": "Billing API",
    "allowed_hosts": ["billing.example.com"],
    "auth": {
      "type": "bearer",
      "headers": [
        {"name": "Authorization", "value": "Bearer $BILLING_API_KEY"}
      ]
    }
  }
  EOF
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:credentials create \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq <<YAML
  display_name: Billing API
  allowed_hosts: [billing.example.com]
  auth:
    type: bearer
    headers:
      - name: Authorization
        value: "Bearer $BILLING_API_KEY"
  YAML
  ```

  ```python Python
  import os
  # ...

  client = anthropic.Anthropic()

  secret = os.environ["BILLING_API_KEY"]

  credential = client.beta.organization.claude_tag.bundles.credentials.create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      display_name="Billing API",
      allowed_hosts=["billing.example.com"],
      auth={
          "type": "bearer",
          "headers": [{"name": "Authorization", "value": f"Bearer {secret}"}],
      },
  )

  print(credential.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const secret = process.env.BILLING_API_KEY;
  if (!secret) {
    throw new Error("BILLING_API_KEY is not set");
  }

  const credential = await client.beta.organization.claudeTag.bundles.credentials.create(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    {
      display_name: "Billing API",
      allowed_hosts: ["billing.example.com"],
      auth: {
        type: "bearer",
        headers: [{ name: "Authorization", value: `Bearer ${secret}` }]
      }
    }
  );

  console.log(credential.id);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ClaudeTag.Bundles.Credentials;

  AnthropicClient client = new();

  var secret =
      Environment.GetEnvironmentVariable("BILLING_API_KEY")
      ?? throw new InvalidOperationException("Set BILLING_API_KEY.");

  var credential = await client.Beta.Organization.ClaudeTag.Bundles.Credentials.Create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new()
      {
          DisplayName = "Billing API",
          AllowedHosts = ["billing.example.com"],
          Auth = new BetaClaudeTagBundleCredentialBearerAuthParam
          {
              Headers = [new() { Name = "Authorization", Value = $"Bearer {secret}" }],
          },
      }
  );

  Console.WriteLine(credential.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  billingKey, ok := os.LookupEnv("BILLING_API_KEY")
  if !ok {
  	log.Fatal("BILLING_API_KEY is not set")
  }

  credential, err := client.Beta.Organization.ClaudeTag.Bundles.Credentials.New(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleCredentialNewParams{
  		DisplayName:  "Billing API",
  		AllowedHosts: []string{"billing.example.com"},
  		Auth: anthropic.BetaClaudeTagBundleCredentialAuthParamUnion{
  			OfBearer: &anthropic.BetaClaudeTagBundleCredentialBearerAuthParam{
  				Headers: []anthropic.BetaClaudeTagBundleCredentialHeaderParam{
  					{Name: "Authorization", Value: "Bearer " + billingKey},
  				},
  			},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(credential.ID)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.BetaClaudeTagBundleCredentialHeaderParam;
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.CredentialCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var billingApiKey = Objects.requireNonNull(System.getenv("BILLING_API_KEY"));
      var header = BetaClaudeTagBundleCredentialHeaderParam.builder()
          .name("Authorization")
          .value("Bearer " + billingApiKey)
          .build();
      var params = CredentialCreateParams.builder()
          .displayName("Billing API")
          .addAllowedHost("billing.example.com")
          .bearerAuth(List.of(header))
          .build();
      var credential = client.beta().organization().claudeTag().bundles().credentials()
          .create("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      IO.println(credential.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $apiKey = getenv('BILLING_API_KEY')
      ?: throw new \RuntimeException('BILLING_API_KEY is not set');

  $credential = $client->beta->organization->claudeTag->bundles->credentials->create(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      displayName: 'Billing API',
      allowedHosts: ['billing.example.com'],
      auth: [
          'type' => 'bearer',
          'headers' => [
              ['name' => 'Authorization', 'value' => "Bearer {$apiKey}"],
          ],
      ],
  );

  echo "{$credential->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  credential = client.beta.organization.claude_tag.bundles.credentials.create(
    bundle_id,
    display_name: "Billing API",
    allowed_hosts: ["billing.example.com"],
    auth: {
      type: :bearer,
      headers: [
        { name: "Authorization", value: "Bearer #{ENV.fetch("BILLING_API_KEY")}" }
      ]
    }
  )

  puts credential.id
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::organization::claude_tag::bundles::credentials::{
          BetaClaudeTagBundleCredentialAuthParam, BetaClaudeTagBundleCredentialHeaderParam,
          CredentialCreateParams,
      },
  };
  use anyhow::Context;

  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      // cargo add anthropic --features admin
      let client = Client::from_env()?;

      let api_key = std::env::var("BILLING_API_KEY").context("BILLING_API_KEY is not set")?;
      let header = BetaClaudeTagBundleCredentialHeaderParam::builder()
          .name("Authorization")
          .value(format!("Bearer {api_key}"))
          .build();
      let params = CredentialCreateParams::builder()
          .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .display_name("Billing API")
          .allowed_hosts(["billing.example.com"])
          .auth(BetaClaudeTagBundleCredentialAuthParam::bearer([header]))
          .build();
      let credential = client
          .beta()
          .organization()
          .claude_tag()
          .bundles()
          .credentials()
          .create(params)
          .await?;

      println!("{}", credential.id);
      Ok(())
  }
  ```
</CodeGroup>

Responsnya adalah kredensial tanpa secret. Permintaan selanjutnya memerlukan ID-nya:

```json Response
{
  "type": "bundle_credential",
  "id": "apc_01SvpyRQK3nN6eH9uhRA7n1q",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "display_name": "Billing API",
  "allowed_hosts": ["billing.example.com"],
  "path_prefixes": [],
  "auth": {
    "type": "bearer",
    "headers": [{ "name": "Authorization" }]
  },
  "read_only": false,
  "last_used_at": null,
  "created_at": "2026-12-10T09:30:12Z",
  "updated_at": "2026-12-10T09:30:12Z"
}
```

API tidak mencoba secret tersebut terhadap layanan. Untuk mengujinya, tunggu sekitar satu menit lalu minta Claude menggunakan layanan tersebut di channel tempat Bundle dilampirkan.

Jika API mengembalikan error, lihat [pemecahan masalah Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#credential-errors).

## Membaca kredensial Bundle

Tampilkan daftar kredensial Bundle untuk mengauditnya atau untuk menemukan ID:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/credentials" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:credentials list \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq
  ```

  ```python Python
  client = anthropic.Anthropic()

  credentials = client.beta.organization.claude_tag.bundles.credentials.list(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  )

  # Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  for credential in credentials:
      print(credential.id, credential.display_name)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const credentials = await client.beta.organization.claudeTag.bundles.credentials.list(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  for await (const credential of credentials) {
    console.log(credential.id, credential.display_name);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.Organization.ClaudeTag.Bundles.Credentials.List(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  await foreach (var credential in page.Paginate())
  {
      Console.WriteLine($"{credential.ID} {credential.DisplayName}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  credentials := client.Beta.Organization.ClaudeTag.Bundles.Credentials.ListAutoPaging(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleCredentialListParams{},
  )

  for credentials.Next() {
  	credential := credentials.Current()
  	fmt.Println(credential.ID, credential.DisplayName)
  }
  if err := credentials.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var credentials = client.beta().organization().claudeTag().bundles().credentials()
      .list("capp_011CZkZjLP1cWxj5EtMmdgbq");

  for (var credential : credentials.autoPager()) {
      IO.println(credential.id() + " " + credential.displayName());
  }
  ```

  ```php PHP
  $client = new Client();

  $credentials = $client->beta->organization->claudeTag->bundles->credentials->list(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  foreach ($credentials->pagingEachItem() as $credential) {
      echo "{$credential->id} {$credential->displayName}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  page = client.beta.organization.claude_tag.bundles.credentials.list(bundle_id)

  page.auto_paging_each do |credential|
    puts "#{credential.id} #{credential.display_name}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = CredentialListParams::new("capp_011CZkZjLP1cWxj5EtMmdgbq");
  let mut credentials = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .credentials()
      .list(params)
      .auto_pager();

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  while let Some(credential) = credentials.try_next().await? {
      println!("{} {}", credential.id, credential.display_name);
  }
  ```
</CodeGroup>

Responsnya adalah [daftar berhalaman](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#pagination), diurutkan dari yang terbaru. Daftar ini mencakup kredensial yang ditambahkan orang di luar API ini, seperti di claude.ai.

API tidak dapat memperbarui atau menghapus [kredensial hanya-baca](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules#read-only), seperti kredensial dengan tipe yang tidak dapat ditambahkannya. Nilai `read_only` (java, php: `readOnly`; csharp, go: `ReadOnly`) kredensial tersebut adalah `true`.

Untuk membaca satu kredensial, kirimkan ID-nya:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/credentials/apc_01SvpyRQK3nN6eH9uhRA7n1q" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:credentials retrieve \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --credential-id apc_01SvpyRQK3nN6eH9uhRA7n1q
  ```

  ```python Python
  client = anthropic.Anthropic()

  credential = client.beta.organization.claude_tag.bundles.credentials.retrieve(
      "apc_01SvpyRQK3nN6eH9uhRA7n1q",
      bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
  )

  print(credential.display_name)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const credential = await client.beta.organization.claudeTag.bundles.credentials.retrieve(
    "apc_01SvpyRQK3nN6eH9uhRA7n1q",
    { bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  console.log(credential.display_name);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var credential = await client.Beta.Organization.ClaudeTag.Bundles.Credentials.Retrieve(
      "apc_01SvpyRQK3nN6eH9uhRA7n1q",
      new() { BundleID = "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  Console.WriteLine(credential.DisplayName);
  ```

  ```go Go
  client := anthropic.NewClient()

  credential, err := client.Beta.Organization.ClaudeTag.Bundles.Credentials.Get(
  	context.Background(),
  	"apc_01SvpyRQK3nN6eH9uhRA7n1q",
  	anthropic.BetaOrganizationClaudeTagBundleCredentialGetParams{
  		BundleID: "capp_011CZkZjLP1cWxj5EtMmdgbq",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(credential.DisplayName)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.CredentialRetrieveParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = CredentialRetrieveParams.builder()
          .bundleId("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .build();
      var credential = client.beta().organization().claudeTag().bundles().credentials()
          .retrieve("apc_01SvpyRQK3nN6eH9uhRA7n1q", params);

      IO.println(credential.displayName());
  }
  ```

  ```php PHP
  $client = new Client();

  $credential = $client->beta->organization->claudeTag->bundles->credentials->retrieve(
      credentialID: 'apc_01SvpyRQK3nN6eH9uhRA7n1q',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  echo "{$credential->displayName}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  credential_id = "apc_01SvpyRQK3nN6eH9uhRA7n1q"
  credential = client.beta.organization.claude_tag.bundles.credentials.retrieve(
    credential_id,
    bundle_id: bundle_id
  )

  puts credential.display_name
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = CredentialRetrieveParams::builder()
      .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .credential_id("apc_01SvpyRQK3nN6eH9uhRA7n1q")
      .build();
  let credential = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .credentials()
      .retrieve(params)
      .await?;

  println!("{}", credential.display_name);
  ```
</CodeGroup>

## Memperbarui kredensial

Perbarui kredensial untuk merotasi secret-nya atau untuk mengubah nama, host, atau path-nya. Field yang tidak Anda sertakan akan mempertahankan nilainya, dan setiap daftar yang Anda kirimkan akan menggantikan daftar yang tersimpan. Beberapa [pembaruan kredensial](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules#updates), seperti menambahkan host, juga harus mengirimkan secret.

<Warning>
  Sebelum Anda merotasi, baca kredensial tersebut dan periksa host serta pengaturannya, termasuk [token endpoint](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules#jwt-bearer) apa pun. Semua itu berlaku untuk secret baru, dan orang lain mungkin telah mengubahnya.
</Warning>

Permintaan ini merotasi secret `bearer`. Kirimkan setiap header yang dibutuhkan kredensial tersebut:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/credentials/apc_01SvpyRQK3nN6eH9uhRA7n1q" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d @- <<EOF
  {
    "auth": {
      "type": "bearer",
      "headers": [
        {"name": "Authorization", "value": "Bearer $NEW_BILLING_API_KEY"}
      ]
    }
  }
  EOF
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:credentials update \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --credential-id apc_01SvpyRQK3nN6eH9uhRA7n1q <<YAML
  auth:
    type: bearer
    headers:
      - name: Authorization
        value: "Bearer $NEW_BILLING_API_KEY"
  YAML
  ```

  ```python Python
  import os
  # ...

  client = anthropic.Anthropic()

  secret = os.environ["NEW_BILLING_API_KEY"]

  credential = client.beta.organization.claude_tag.bundles.credentials.update(
      "apc_01SvpyRQK3nN6eH9uhRA7n1q",
      bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
      auth={
          "type": "bearer",
          "headers": [{"name": "Authorization", "value": f"Bearer {secret}"}],
      },
  )

  print(credential.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const secret = process.env.NEW_BILLING_API_KEY;
  if (!secret) {
    throw new Error("NEW_BILLING_API_KEY is not set");
  }

  const credential = await client.beta.organization.claudeTag.bundles.credentials.update(
    "apc_01SvpyRQK3nN6eH9uhRA7n1q",
    {
      bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq",
      auth: {
        type: "bearer",
        headers: [{ name: "Authorization", value: `Bearer ${secret}` }]
      }
    }
  );

  console.log(credential.id);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ClaudeTag.Bundles.Credentials;

  AnthropicClient client = new();

  var secret =
      Environment.GetEnvironmentVariable("NEW_BILLING_API_KEY")
      ?? throw new InvalidOperationException("Set NEW_BILLING_API_KEY.");

  var credential = await client.Beta.Organization.ClaudeTag.Bundles.Credentials.Update(
      "apc_01SvpyRQK3nN6eH9uhRA7n1q",
      new()
      {
          BundleID = "capp_011CZkZjLP1cWxj5EtMmdgbq",
          Auth = new BetaClaudeTagBundleCredentialBearerAuthParam
          {
              Headers = [new() { Name = "Authorization", Value = $"Bearer {secret}" }],
          },
      }
  );

  Console.WriteLine(credential.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  billingKey, ok := os.LookupEnv("NEW_BILLING_API_KEY")
  if !ok {
  	log.Fatal("NEW_BILLING_API_KEY is not set")
  }

  credential, err := client.Beta.Organization.ClaudeTag.Bundles.Credentials.Update(
  	context.Background(),
  	"apc_01SvpyRQK3nN6eH9uhRA7n1q",
  	anthropic.BetaOrganizationClaudeTagBundleCredentialUpdateParams{
  		BundleID: "capp_011CZkZjLP1cWxj5EtMmdgbq",
  		Auth: anthropic.BetaClaudeTagBundleCredentialAuthUpdateUnionParam{
  			OfBearer: &anthropic.BetaClaudeTagBundleCredentialBearerAuthParam{
  				Headers: []anthropic.BetaClaudeTagBundleCredentialHeaderParam{
  					{Name: "Authorization", Value: "Bearer " + billingKey},
  				},
  			},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(credential.ID)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.BetaClaudeTagBundleCredentialHeaderParam;
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.CredentialUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var billingApiKey = Objects.requireNonNull(System.getenv("NEW_BILLING_API_KEY"));
      var header = BetaClaudeTagBundleCredentialHeaderParam.builder()
          .name("Authorization")
          .value("Bearer " + billingApiKey)
          .build();
      var params = CredentialUpdateParams.builder()
          .bundleId("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .bearerAuth(List.of(header))
          .build();
      var credential = client.beta().organization().claudeTag().bundles().credentials()
          .update("apc_01SvpyRQK3nN6eH9uhRA7n1q", params);

      IO.println(credential.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $apiKey = getenv('NEW_BILLING_API_KEY')
      ?: throw new \RuntimeException('NEW_BILLING_API_KEY is not set');

  $credential = $client->beta->organization->claudeTag->bundles->credentials->update(
      credentialID: 'apc_01SvpyRQK3nN6eH9uhRA7n1q',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      auth: [
          'type' => 'bearer',
          'headers' => [
              ['name' => 'Authorization', 'value' => "Bearer {$apiKey}"],
          ],
      ],
  );

  echo "{$credential->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  credential_id = "apc_01SvpyRQK3nN6eH9uhRA7n1q"
  credential = client.beta.organization.claude_tag.bundles.credentials.update(
    credential_id,
    bundle_id: bundle_id,
    auth: {
      type: :bearer,
      headers: [
        { name: "Authorization", value: "Bearer #{ENV.fetch("NEW_BILLING_API_KEY")}" }
      ]
    }
  )

  puts credential.id
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::organization::claude_tag::bundles::credentials::{
          BetaClaudeTagBundleCredentialAuthUpdate, BetaClaudeTagBundleCredentialHeaderParam,
          CredentialUpdateParams,
      },
  };
  use anyhow::Context;

  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      let client = Client::from_env()?;

      let api_key = std::env::var("NEW_BILLING_API_KEY").context("NEW_BILLING_API_KEY is not set")?;
      let header = BetaClaudeTagBundleCredentialHeaderParam::builder()
          .name("Authorization")
          .value(format!("Bearer {api_key}"))
          .build();
      let params = CredentialUpdateParams::builder()
          .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .credential_id("apc_01SvpyRQK3nN6eH9uhRA7n1q")
          .auth(BetaClaudeTagBundleCredentialAuthUpdate::bearer([header]))
          .build();
      let credential = client
          .beta()
          .organization()
          .claude_tag()
          .bundles()
          .credentials()
          .update(params)
          .await?;

      println!("{}", credential.id);
      Ok(())
  }
  ```
</CodeGroup>

Pembaruan melalui API mempertahankan ID kredensial. Claude Tag mulai menggunakan secret baru dalam waktu sekitar satu menit, termasuk dalam pekerjaan yang sedang berlangsung. Tunggu beberapa menit sebelum Anda mencabut secret lama di layanan.

## Menghapus kredensial

Menghapus kredensial mengakhiri akses yang diberikannya kepada Claude dalam waktu sekitar satu menit. Secret tersebut masih berfungsi di layanan, jadi jika secret bocor, cabut juga di sana.

<Warning>
  Anda tidak dapat membatalkan penghapusan kredensial. Untuk menambahkannya lagi, Anda memerlukan salinan secret Anda sendiri.
</Warning>

Hapus kredensial hanya-baca di claude.ai. Untuk kredensial lainnya, kirimkan ID-nya:

<CodeGroup>
  ```bash cURL
  curl -X DELETE "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/credentials/apc_01SvpyRQK3nN6eH9uhRA7n1q" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:credentials delete \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --credential-id apc_01SvpyRQK3nN6eH9uhRA7n1q
  ```

  ```python Python
  client = anthropic.Anthropic()

  deleted = client.beta.organization.claude_tag.bundles.credentials.delete(
      "apc_01SvpyRQK3nN6eH9uhRA7n1q",
      bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
  )

  print(deleted.bundle_credential_id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const deleted = await client.beta.organization.claudeTag.bundles.credentials.delete(
    "apc_01SvpyRQK3nN6eH9uhRA7n1q",
    { bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  console.log(deleted.bundle_credential_id);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var deleted = await client.Beta.Organization.ClaudeTag.Bundles.Credentials.Delete(
      "apc_01SvpyRQK3nN6eH9uhRA7n1q",
      new() { BundleID = "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  Console.WriteLine(deleted.BundleCredentialID);
  ```

  ```go Go
  client := anthropic.NewClient()

  deleted, err := client.Beta.Organization.ClaudeTag.Bundles.Credentials.Delete(
  	context.Background(),
  	"apc_01SvpyRQK3nN6eH9uhRA7n1q",
  	anthropic.BetaOrganizationClaudeTagBundleCredentialDeleteParams{
  		BundleID: "capp_011CZkZjLP1cWxj5EtMmdgbq",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(deleted.BundleCredentialID)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.CredentialDeleteParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = CredentialDeleteParams.builder()
          .bundleId("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .build();
      var deleted = client.beta().organization().claudeTag().bundles().credentials()
          .delete("apc_01SvpyRQK3nN6eH9uhRA7n1q", params);

      IO.println(deleted.bundleCredentialId());
  }
  ```

  ```php PHP
  $client = new Client();

  $deleted = $client->beta->organization->claudeTag->bundles->credentials->delete(
      credentialID: 'apc_01SvpyRQK3nN6eH9uhRA7n1q',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  echo "{$deleted->bundleCredentialID}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  credential_id = "apc_01SvpyRQK3nN6eH9uhRA7n1q"
  deleted = client.beta.organization.claude_tag.bundles.credentials.delete(
    credential_id,
    bundle_id: bundle_id
  )

  puts deleted.bundle_credential_id
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = CredentialDeleteParams::builder()
      .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .credential_id("apc_01SvpyRQK3nN6eH9uhRA7n1q")
      .build();
  let deleted = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .credentials()
      .delete(params)
      .await?;

  println!("{}", deleted.bundle_credential_id);
  ```
</CodeGroup>

Respons memuat ID kredensial yang dihapus di `bundle_credential_id` (java: `bundleCredentialId`; php: `bundleCredentialID`; csharp, go: `BundleCredentialID`).

## Pertimbangan

Antisipasi hal-hal berikut:

* **API dapat mengubah kredensial yang ditambahkan orang:** Kunci apa pun dengan scope `write:claude_tag` dapat memperbarui atau menghapusnya kecuali kredensial tersebut hanya-baca, jadi batasi siapa yang memegang kunci tersebut.
* **ID kredensial dapat berubah:** Ketika seseorang mengganti secret di claude.ai, kredensial mendapatkan ID baru, dan ID lama mengembalikan `404`. Tampilkan daftar kredensial untuk menemukan ID yang baru.
* **Beberapa organisasi tidak dapat menambahkan atau memperbarui kredensial:** [Organisasi dengan perubahan terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations) mencakup organisasi yang menyimpan data di luar AS.
* **Beberapa Bundle hanya dapat diubah di claude.ai:** [Bundle yang tidak dapat diubah oleh API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-ai-only) mencakup Bundle yang dilampirkan oleh [penyiapan on-call](https://claude.com/docs/claude-tag/admins/setup-oncall).

## Referensi

<CardGroup cols={2}>
  <Card title="Field dan aturan kredensial Claude Tag" icon="list" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules">
    Cari endpoint, field, tipe kredensial, dan batasan
  </Card>

  <Card title="Peristiwa Activity Feed Claude Tag" icon="clock" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/activity-feed-events">
    Cari peristiwa yang dicatat oleh perubahan kredensial
  </Card>
</CardGroup>
