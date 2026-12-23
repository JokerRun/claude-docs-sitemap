---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 7aae88394c7c05c29f4f647fa9639b2189fd88a1efe7dcceacb51f5bad55e791
---

---
title: Field dan aturan kredensial Claude Tag
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules
description: Endpoint, field, dan tipe untuk kredensial Bundle, beserta batas dan aturan untuk host, path, pembaruan, dan kredensial hanya-baca.
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

Field dan aturan ini berlaku saat Anda [mengelola kredensial Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credentials). Untuk setiap kode error dan perbaikannya, gunakan [pemecahan masalah Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#credential-errors).

## Endpoint kredensial

Setiap URL diawali dengan `https://api.anthropic.com/v1/organizations/claude_tag/bundles/{bundle_id}`. Kirimkan [kunci Admin API Enterprise](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#scopes) dan [header Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#clients-and-headers).

| Permintaan | Fungsinya |
| ----- | ----- |
| `POST /credentials` | Menambahkan kredensial dan mengembalikannya |
| `GET /credentials` | Mengembalikan kredensial Bundle sebagai [daftar berhalaman](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#pagination) |
| `GET /credentials/{credential_id}` | Mengembalikan satu kredensial |
| `POST /credentials/{credential_id}` | Memperbarui kredensial dan mengembalikannya |
| `DELETE /credentials/{credential_id}` | Menghapus kredensial dan mengembalikan ID-nya dalam `bundle_credential_id` (java: `bundleCredentialId`; php: `bundleCredentialID`; csharp, go: `BundleCredentialID`) |

## Field kredensial

Permintaan yang menambahkan kredensial menerima field berikut. Jika API menolak field apa pun, API tidak menyimpan apa pun.

| Field | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `display_name` (java, php: `displayName`; csharp, go: `DisplayName`) | String | Wajib. Nama dalam satu baris. Tidak boleh kosong, hanya terdiri dari spasi, atau berisi `sk-ant-`. |
| `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) | Daftar string | Wajib. [Host yang menerima kredensial](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules#hosts-and-paths). |
| `path_prefixes` (java, php: `pathPrefixes`; csharp, go: `PathPrefixes`) | Daftar string | Opsional. Path yang menerima kredensial. Default-nya adalah setiap path. |
| `auth` (csharp, go: `Auth`) | Objek | Wajib. Secret dan pengaturan untuk salah satu [tipe kredensial](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules#types). |

Kredensial dalam respons memuat field yang sama, tetapi `auth` (csharp, go: `Auth`)-nya tidak menyertakan satu pun field yang ditandai sebagai secret di halaman ini. Kredensial tersebut juga memuat field berikut:

| Field | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `type` (csharp, go: `Type`; java: `_type()`) | String | Selalu `bundle_credential`. |
| `id` (csharp, go: `ID`) | String | ID kredensial, yang diawali dengan `apc_`. |
| `bundle_id` (java: `bundleId`; php: `bundleID`; csharp, go: `BundleID`) | String | ID Bundle. |
| `read_only` (java, php: `readOnly`; csharp, go: `ReadOnly`) | Boolean | `true` untuk [kredensial hanya-baca](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules#read-only). |
| `last_used_at` (java, php: `lastUsedAt`; csharp, go: `LastUsedAt`) | Timestamp RFC 3339 | Kapan kredensial terakhir digunakan. Nilainya `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`; go: `time.Time{}`) sebelum penggunaan pertama dan dapat tertinggal dari penggunaan terbaru. |
| `created_at` (java, php: `createdAt`; csharp, go: `CreatedAt`), `updated_at` (java, php: `updatedAt`; csharp, go: `UpdatedAt`) | Timestamp RFC 3339 | Kapan kredensial ditambahkan dan terakhir diubah. |

## Tipe kredensial

API dapat menambahkan, memperbarui, dan menghapus empat tipe kredensial. Atur `auth.type` ke nama tipe tersebut, dan letakkan field tipe tersebut di sampingnya dalam `auth` (csharp, go: `Auth`).

Ketika permintaan Claude cocok dengan salah satu kredensial ini, Claude Tag menghapus header `Authorization` apa pun yang dikirim Claude, bahkan jika kredensial tersebut menggunakan header lain.

### `bearer`

Kredensial `bearer` menambahkan header HTTP ke permintaan Claude, menggantikan header apa pun dengan nama yang sama. Field `headers` (csharp, go: `Headers`)-nya adalah daftar objek dengan field berikut:

| Field | Deskripsi |
| ----- | ----- |
| `name` (csharp, go: `Name`) | Wajib. Nama header, seperti `Authorization`. |
| `value` (csharp, go: `Value`) | Wajib, secret. Seluruh nilai header, termasuk skema apa pun, seperti `Bearer YOUR_TOKEN`. Tidak boleh diawali atau diakhiri dengan spasi. |

API mengabaikan huruf besar/kecil pada nama, dan kredensial tidak boleh mengulang nama. Kredensial juga tidak dapat mengatur header-header berikut:

* `Connection`
* `Content-Length`
* `Host`
* `Keep-Alive`
* `TE`
* `Trailer`
* `Transfer-Encoding`
* `Upgrade`
* Header apa pun yang diawali dengan `Proxy-`

Untuk contoh, lihat [Menambahkan kredensial](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credentials#add).

### `basic`

Kredensial `basic` mengirimkan username dan password dengan autentikasi HTTP Basic.

| Field | Deskripsi |
| ----- | ----- |
| `username` (csharp, go: `Username`) | Wajib, secret. Beberapa layanan menerima kunci API mereka di sini. |
| `password` (csharp, go: `Password`) | Wajib, secret. Dapat berupa string kosong. |

### `gcp_service_account_key`

Dengan kredensial `gcp_service_account_key`, Claude Tag mendapatkan access token dari Google dan menambahkannya ke permintaan Claude. Dalam `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`), cantumkan host dari Google API yang dipanggil Claude. Anda tidak perlu mencantumkan host token Google.

| Field | Deskripsi |
| ----- | ----- |
| `key` (csharp, go: `Key`) | Wajib, secret. Teks file kunci JSON dari service account Google Cloud sebagai string. |
| `scope` (csharp, go: `Scope`) | Wajib. Satu atau beberapa scope OAuth, dipisahkan dengan spasi. |
| `subject` (csharp, go: `Subject`) | Opsional. Alamat email pengguna Google Workspace yang akan diperankan. Tanpanya, Claude bertindak sebagai service account. |

Untuk menggunakan `subject` (csharp, go: `Subject`), service account memerlukan delegasi seluruh domain (domain-wide delegation), yang diberikan oleh administrator Google Workspace.

Permintaan ini menambahkan kunci service account dari file `service-account-key.json`:

<CodeGroup>
  ```bash cURL
  # Memerlukan jq, yang mengubah file kunci menjadi string JSON
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/credentials" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d @- <<EOF
  {
    "display_name": "Cloud Storage reports",
    "allowed_hosts": ["storage.googleapis.com"],
    "auth": {
      "type": "gcp_service_account_key",
      "key": $(jq -Rs . service-account-key.json),
      "scope": "https://www.googleapis.com/auth/devstorage.read_only"
    }
  }
  EOF
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:credentials create \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq <<'YAML'
  display_name: Cloud Storage reports
  allowed_hosts: [storage.googleapis.com]
  auth:
    type: gcp_service_account_key
    key: "@./service-account-key.json"
    scope: https://www.googleapis.com/auth/devstorage.read_only
  YAML
  ```

  ```python Python
  from pathlib import Path
  # ...

  client = anthropic.Anthropic()

  credential = client.beta.organization.claude_tag.bundles.credentials.create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      display_name="Cloud Storage reports",
      allowed_hosts=["storage.googleapis.com"],
      auth={
          "type": "gcp_service_account_key",
          "key": Path("service-account-key.json").read_text(),
          "scope": "https://www.googleapis.com/auth/devstorage.read_only",
      },
  )

  print(credential.id)
  ```

  ```typescript TypeScript
  import { readFile } from "node:fs/promises";

  const client = new Anthropic();

  const credential = await client.beta.organization.claudeTag.bundles.credentials.create(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    {
      display_name: "Cloud Storage reports",
      allowed_hosts: ["storage.googleapis.com"],
      auth: {
        type: "gcp_service_account_key",
        key: await readFile("service-account-key.json", "utf8"),
        scope: "https://www.googleapis.com/auth/devstorage.read_only"
      }
    }
  );

  console.log(credential.id);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ClaudeTag.Bundles.Credentials;

  AnthropicClient client = new();

  var credential = await client.Beta.Organization.ClaudeTag.Bundles.Credentials.Create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new()
      {
          DisplayName = "Cloud Storage reports",
          AllowedHosts = ["storage.googleapis.com"],
          Auth = new BetaClaudeTagBundleCredentialGcpServiceAccountKeyAuthParam
          {
              Key = await File.ReadAllTextAsync("service-account-key.json"),
              Scope = "https://www.googleapis.com/auth/devstorage.read_only",
          },
      }
  );

  Console.WriteLine(credential.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  key, err := os.ReadFile("service-account-key.json")
  if err != nil {
  	log.Fatal(err)
  }

  credential, err := client.Beta.Organization.ClaudeTag.Bundles.Credentials.New(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleCredentialNewParams{
  		DisplayName:  "Cloud Storage reports",
  		AllowedHosts: []string{"storage.googleapis.com"},
  		Auth: anthropic.BetaClaudeTagBundleCredentialAuthParamUnion{
  			OfGCPServiceAccountKey: &anthropic.BetaClaudeTagBundleCredentialGCPServiceAccountKeyAuthParam{
  				Key:   string(key),
  				Scope: "https://www.googleapis.com/auth/devstorage.read_only",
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
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.BetaClaudeTagBundleCredentialGcpServiceAccountKeyAuthParam;
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.CredentialCreateParams;

  void main() throws IOException {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var auth = BetaClaudeTagBundleCredentialGcpServiceAccountKeyAuthParam.builder()
          .key(Files.readString(Path.of("service-account-key.json")))
          .scope("https://www.googleapis.com/auth/devstorage.read_only")
          .build();
      var params = CredentialCreateParams.builder()
          .displayName("Cloud Storage reports")
          .addAllowedHost("storage.googleapis.com")
          .auth(auth)
          .build();
      var credential = client.beta().organization().claudeTag().bundles().credentials()
          .create("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      IO.println(credential.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $key = file_get_contents('service-account-key.json')
      ?: throw new \RuntimeException('Could not read the key file');

  $credential = $client->beta->organization->claudeTag->bundles->credentials->create(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      displayName: 'Cloud Storage reports',
      allowedHosts: ['storage.googleapis.com'],
      auth: [
          'type' => 'gcp_service_account_key',
          'key' => $key,
          'scope' => 'https://www.googleapis.com/auth/devstorage.read_only',
      ],
  );

  echo "{$credential->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  credential = client.beta.organization.claude_tag.bundles.credentials.create(
    bundle_id,
    display_name: "Cloud Storage reports",
    allowed_hosts: ["storage.googleapis.com"],
    auth: {
      type: :gcp_service_account_key,
      key: File.read("service-account-key.json"),
      scope: "https://www.googleapis.com/auth/devstorage.read_only"
    }
  )

  puts credential.id
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::organization::claude_tag::bundles::credentials::{
          BetaClaudeTagBundleCredentialGcpServiceAccountKeyAuthParam, CredentialCreateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      // cargo add anthropic --features admin
      let client = Client::from_env()?;

      let key = tokio::fs::read_to_string("service-account-key.json").await?;
      let auth = BetaClaudeTagBundleCredentialGcpServiceAccountKeyAuthParam::builder()
          .key(key)
          .scope("https://www.googleapis.com/auth/devstorage.read_only")
          .build();
      let params = CredentialCreateParams::builder()
          .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .display_name("Cloud Storage reports")
          .allowed_hosts(["storage.googleapis.com"])
          .auth(auth)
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

### `oauth2_jwt_bearer`

Dengan kredensial `oauth2_jwt_bearer`, Claude Tag menandatangani JSON Web Token (JWT) dengan RS256 dan menukarkannya dengan access token, sebagaimana dijelaskan dalam [RFC 7523](https://www.rfc-editor.org/rfc/rfc7523). Token tersebut ditambahkan dalam header `Authorization`.

| Field | Deskripsi |
| ----- | ----- |
| `private_key` (java, php: `privateKey`; csharp, go: `PrivateKey`) | Wajib, secret. Private key RSA tidak terenkripsi dalam format PEM. |
| `token_endpoint` (java, php: `tokenEndpoint`; csharp, go: `TokenEndpoint`) | Wajib. URL HTTPS yang menukarkan JWT. Tidak boleh memiliki alamat IP, username, query, atau fragment. |
| `issuer` (csharp, go: `Issuer`) | Wajib. Klaim `iss` pada JWT. |
| `audience` (csharp, go: `Audience`) | Wajib. Klaim `aud` pada JWT. |
| `subject` (csharp, go: `Subject`) | Opsional. Klaim `sub` pada JWT. |
| `scope` (csharp, go: `Scope`) | Opsional. Klaim `scope` pada JWT. |
| `jwt_lifetime_seconds` (java, php: `jwtLifetimeSeconds`; csharp: `JwtLifetimeSeconds`; go: `JWTLifetimeSeconds`) | Opsional. Berapa lama JWT berlaku, sebagai bilangan bulat. Default-nya 300. |

Aturan-aturan berikut berlaku untuk pertukaran tersebut:

* **Host:** `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) tidak memerlukan host dari token endpoint, karena Claude Tag yang mengirimkan permintaan tersebut, bukan Claude.
* **Scope:** `scope` (csharp, go: `Scope`) hanya dikirim dalam JWT. Jika layanan tidak membacanya di sana, access token dapat memiliki akses lebih besar atau lebih kecil daripada yang Anda minta.
* **URL instance:** Jika respons token memiliki `instance_url`, seperti respons dari Salesforce, access token hanya dikirim ke host URL tersebut. Cantumkan host tersebut dalam `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`), atau tidak ada permintaan yang mendapatkan token.

Permintaan ini menambahkan kredensial JWT bearer dengan kunci dari file `private-key.pem`:

<CodeGroup>
  ```bash cURL
  # Memerlukan jq, yang mengubah file kunci menjadi string JSON
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/credentials" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d @- <<EOF
  {
    "display_name": "Customer records",
    "allowed_hosts": ["crm.example.com"],
    "auth": {
      "type": "oauth2_jwt_bearer",
      "private_key": $(jq -Rs . private-key.pem),
      "token_endpoint": "https://login.example.com/oauth2/token",
      "issuer": "crm-client",
      "audience": "https://login.example.com"
    }
  }
  EOF
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:credentials create \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq <<'YAML'
  display_name: Customer records
  allowed_hosts: [crm.example.com]
  auth:
    type: oauth2_jwt_bearer
    private_key: "@./private-key.pem"
    token_endpoint: https://login.example.com/oauth2/token
    issuer: crm-client
    audience: https://login.example.com
  YAML
  ```

  ```python Python
  from pathlib import Path
  # ...

  client = anthropic.Anthropic()

  credential = client.beta.organization.claude_tag.bundles.credentials.create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      display_name="Customer records",
      allowed_hosts=["crm.example.com"],
      auth={
          "type": "oauth2_jwt_bearer",
          "private_key": Path("private-key.pem").read_text(),
          "token_endpoint": "https://login.example.com/oauth2/token",
          "issuer": "crm-client",
          "audience": "https://login.example.com",
      },
  )

  print(credential.id)
  ```

  ```typescript TypeScript
  import { readFile } from "node:fs/promises";

  const client = new Anthropic();

  const credential = await client.beta.organization.claudeTag.bundles.credentials.create(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    {
      display_name: "Customer records",
      allowed_hosts: ["crm.example.com"],
      auth: {
        type: "oauth2_jwt_bearer",
        private_key: await readFile("private-key.pem", "utf8"),
        token_endpoint: "https://login.example.com/oauth2/token",
        issuer: "crm-client",
        audience: "https://login.example.com"
      }
    }
  );

  console.log(credential.id);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ClaudeTag.Bundles.Credentials;

  AnthropicClient client = new();

  var credential = await client.Beta.Organization.ClaudeTag.Bundles.Credentials.Create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new()
      {
          DisplayName = "Customer records",
          AllowedHosts = ["crm.example.com"],
          Auth = new BetaClaudeTagBundleCredentialOAuth2JwtBearerAuthParam
          {
              PrivateKey = await File.ReadAllTextAsync("private-key.pem"),
              TokenEndpoint = "https://login.example.com/oauth2/token",
              Issuer = "crm-client",
              Audience = "https://login.example.com",
          },
      }
  );

  Console.WriteLine(credential.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  privateKey, err := os.ReadFile("private-key.pem")
  if err != nil {
  	log.Fatal(err)
  }

  credential, err := client.Beta.Organization.ClaudeTag.Bundles.Credentials.New(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleCredentialNewParams{
  		DisplayName:  "Customer records",
  		AllowedHosts: []string{"crm.example.com"},
  		Auth: anthropic.BetaClaudeTagBundleCredentialAuthParamUnion{
  			OfOAuth2JWTBearer: &anthropic.BetaClaudeTagBundleCredentialOAuth2JWTBearerAuthParam{
  				PrivateKey:    string(privateKey),
  				TokenEndpoint: "https://login.example.com/oauth2/token",
  				Issuer:        "crm-client",
  				Audience:      "https://login.example.com",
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
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.BetaClaudeTagBundleCredentialOAuth2JwtBearerAuthParam;
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.CredentialCreateParams;

  void main() throws IOException {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var auth = BetaClaudeTagBundleCredentialOAuth2JwtBearerAuthParam.builder()
          .privateKey(Files.readString(Path.of("private-key.pem")))
          .tokenEndpoint("https://login.example.com/oauth2/token")
          .issuer("crm-client")
          .audience("https://login.example.com")
          .build();
      var params = CredentialCreateParams.builder()
          .displayName("Customer records")
          .addAllowedHost("crm.example.com")
          .auth(auth)
          .build();
      var credential = client.beta().organization().claudeTag().bundles().credentials()
          .create("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      IO.println(credential.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $privateKey = file_get_contents('private-key.pem')
      ?: throw new \RuntimeException('Could not read the key file');

  $credential = $client->beta->organization->claudeTag->bundles->credentials->create(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      displayName: 'Customer records',
      allowedHosts: ['crm.example.com'],
      auth: [
          'type' => 'oauth2_jwt_bearer',
          'privateKey' => $privateKey,
          'tokenEndpoint' => 'https://login.example.com/oauth2/token',
          'issuer' => 'crm-client',
          'audience' => 'https://login.example.com',
      ],
  );

  echo "{$credential->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  credential = client.beta.organization.claude_tag.bundles.credentials.create(
    bundle_id,
    display_name: "Customer records",
    allowed_hosts: ["crm.example.com"],
    auth: {
      type: :oauth2_jwt_bearer,
      private_key: File.read("private-key.pem"),
      token_endpoint: "https://login.example.com/oauth2/token",
      issuer: "crm-client",
      audience: "https://login.example.com"
    }
  )

  puts credential.id
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::organization::claude_tag::bundles::credentials::{
          BetaClaudeTagBundleCredentialOAuth2JwtBearerAuthParam, CredentialCreateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let private_key = tokio::fs::read_to_string("private-key.pem").await?;
      let auth = BetaClaudeTagBundleCredentialOAuth2JwtBearerAuthParam::builder()
          .private_key(private_key)
          .token_endpoint("https://login.example.com/oauth2/token")
          .issuer("crm-client")
          .audience("https://login.example.com")
          .build();
      let params = CredentialCreateParams::builder()
          .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .display_name("Customer records")
          .allowed_hosts(["crm.example.com"])
          .auth(auth)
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

## Host dan path kredensial

Kredensial yang Anda tambahkan berlaku ketika permintaan Claude cocok dengan host dan prefiks path-nya sekaligus. Permintaan harus menggunakan HTTPS pada port 443 dan dapat menggunakan metode apa pun.

| Field | Contoh entri | Yang dicocokkan |
| ----- | ----- | ----- |
| `allowed_hosts` | `api.example.com` | Hanya host tersebut |
| `allowed_hosts` | `*.example.com` | Setiap host di bawah `example.com` pada kedalaman berapa pun, tetapi tidak termasuk `example.com` itu sendiri |
| `path_prefixes` | `/v1/data` | Setiap path yang diawali dengan teks tersebut, termasuk `/v1/data-2` |
| `path_prefixes` | `/v1/data/` | Path di bawah `/v1/data/`, tetapi tidak termasuk `/v1/data` itu sendiri |

Daftar `path_prefixes` (java, php: `pathPrefixes`; csharp, go: `PathPrefixes`) yang kosong cocok dengan setiap path. Mengirimkan JSON `null` akan menyimpan daftar kosong.

API menolak entri-entri berikut:

* Alamat IP, nama tanpa titik, host dengan skema atau port, atau `*` saja
* Entri `*.` yang mencakup host milik pemilik yang tidak berkaitan, seperti `*.com` atau `*.github.io`
* Host yang tidak dapat dijangkau oleh kredensial apa pun, seperti host milik Anthropic sendiri
* Host atau wildcard yang tumpang tindih dengan [entri blokir](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domains#block) untuk port 443 di salah satu Bundle Anda, bahkan jika hanya untuk sebagian metode atau path
* Prefiks path yang hanya berupa `/` atau tidak diawali dengan `/`

Prefiks path tidak menggantikan izin milik layanan itu sendiri, jadi batasi juga secret tersebut di sisi layanan.

Kredensial tidak berlaku untuk [permintaan yang tidak dicakup oleh entri domain](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#not-covered), meskipun API menerima host-nya. Dalam [environment yang di-host oleh Anthropic](https://claude.com/docs/claude-tag/concepts/glossary#environment), permintaan ini mencakup permintaan ke GitHub dan dari alat fetch Claude.

### Kredensial yang tumpang tindih

Menambahkan atau memperbarui kredensial akan mengembalikan `409` jika tindakan tersebut menimbulkan salah satu tumpang tindih berikut dalam sebuah Bundle:

* Kredensial memiliki host dan prefiks path yang persis sama, dalam urutan apa pun, dengan kredensial lain yang tidak bersifat hanya-baca.
* Kredensial mencakup host yang dicakup oleh kredensial hanya-baca, apa pun path-nya.

API menerima tumpang tindih lainnya, dengan hasil berikut untuk permintaan Claude:

* **Beberapa kredensial cocok:** Claude Tag mengirimkan kredensial yang berada paling awal dalam [urutan prioritas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#order). Jika berada pada tingkat yang sama, Anda tidak dapat memilih kredensial mana yang digunakan.
* **Kredensial dan [entri izin](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domains#allow) cocok:** [Permintaan dapat kehilangan kredensialnya](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#allow-side-effects) di beberapa channel, jadi jangan menambahkan entri izin untuk permintaan yang sama.

## Pembaruan kredensial

Pembaruan mempertahankan setiap field yang tidak Anda sertakan. Field yang Anda kirimkan memiliki hasil berikut:

| Field | Hasil |
| ----- | ----- |
| `display_name` | Menggantikan nama |
| `allowed_hosts`, `path_prefixes` | Menggantikan seluruh daftar |
| `auth` untuk `bearer` atau `basic` | Menggantikan seluruh objek |
| `auth` untuk `gcp_service_account_key` atau `oauth2_jwt_bearer` | Hanya mengubah field yang Anda kirimkan di dalamnya, dan `null` mengatur ulang field opsional |

Jika Anda mengirimkan `auth` (csharp, go: `Auth`), field tersebut harus memuat `type` kredensial, yang tidak dapat diubah. Untuk menggunakan tipe lain, hapus kredensial tersebut dan tambahkan yang lain.

Pembaruan yang melakukan salah satu hal berikut harus mengirimkan secret, atau akan mengembalikan `400` dengan `credential_auth_required`:

* Membuat kredensial cocok dengan permintaan yang sebelumnya tidak cocok, misalnya dengan menambahkan atau mengganti host
* Mengubah pengaturan dalam `auth` (csharp, go: `Auth`), seperti `scope` (csharp, go: `Scope`) atau `token_endpoint` (java, php: `tokenEndpoint`; csharp, go: `TokenEndpoint`)

Secret yang Anda kirimkan menggantikan secret yang tersimpan:

| Tipe | Secret yang dikirim dalam `auth` |
| ----- | ----- |
| `bearer` | `headers` dengan setiap header dan nilainya |
| `basic` | `username` dan `password` |
| `gcp_service_account_key` | `key` |
| `oauth2_jwt_bearer` | `private_key` |

## Kredensial hanya-baca

API dapat membaca kredensial yang `read_only` (java, php: `readOnly`; csharp, go: `ReadOnly`)-nya bernilai `true`, tetapi pembaruan atau penghapusan akan mengembalikan `400` dengan `credential_read_only`. Pengguna mengubah dan menghapusnya di claude.ai. Hanya-baca menggambarkan apa yang dapat diubah oleh API ini, bukan apa yang dapat dilakukan Claude.

Kredensial bersifat hanya-baca dalam kasus-kasus berikut:

* `auth.type`-nya bukan salah satu dari empat [tipe kredensial](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules#types) yang dapat ditambahkan API. Contohnya adalah `aws_sigv4` dan `oauth2_authorization_code`.
* Kredensial memiliki pengaturan yang tidak dimiliki API ini, seperti batasan metode HTTP, port lain, atau klaim JWT tambahan.
* Claude tidak dapat menggunakannya karena sedang menunggu persetujuan atau belum diaktifkan di claude.ai.

Perubahan di claude.ai dapat membuat kredensial yang Anda tambahkan menjadi hanya-baca. API kemudian tidak dapat merotasi secret-nya.

API tidak menampilkan path mana yang cocok dengan kredensial hanya-baca. `path_prefixes` (java, php: `pathPrefixes`; csharp, go: `PathPrefixes`)-nya selalu `null` (python, rust: `None`; ruby, go: `nil`; java: `Optional.empty()`), jadi periksa path-nya di claude.ai.

## Batas kredensial

Anda dapat menambahkan kredensial hingga sebuah Bundle memuat 100 kredensial, termasuk yang ditambahkan oleh pengguna. Setelah itu, menambahkan kredensial akan mengembalikan `400` dengan `credential_limit_exceeded`.

Permintaan yang melampaui salah satu batas berikut akan mengembalikan `400` tanpa kode error:

| Field | Batas |
| ----- | ----- |
| `display_name` | 255 karakter |
| `allowed_hosts` | 1–100 entri |
| `path_prefixes` | 8 entri masing-masing hingga 128 byte |
| `headers` | 1–16 entri |
| `name` dari sebuah header | 128 byte |
| `value` dari sebuah header | 8.192 byte |
| `username` | 1–512 byte |
| `password` | 8.192 byte |
| `key`, `private_key` | 65.536 byte |
| `jwt_lifetime_seconds` | 1–3.600 |
| `token_endpoint`, `issuer`, `audience`, `subject`, `scope` | Masing-masing 4.096 byte |
