---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domains
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 8eb17ded65a94a0cf5f63b312570a147c9bfea7d3567daeebfe80d0f5cbc0ab3
---

---
title: Kelola domain Claude Tag Bundle
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domains
description: Izinkan atau blokir permintaan Claude ke sebuah host, serta baca, perbarui, atau hapus entri domain sebuah Bundle.
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

Entri domain mengizinkan atau memblokir permintaan jaringan Claude ke host yang disebutkannya. Tambahkan entri ke [Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles) untuk mengontrol layanan mana yang dapat dijangkau Claude.

## Kapan menggunakan entri domain

Gunakan entri domain ketika Anda:

* Ingin Claude memanggil layanan yang tidak memerlukan kredensial, seperti API status
* Perlu menghentikan permintaan Claude ke sebuah host
* Harus mengaudit host mana yang diizinkan atau diblokir oleh sebuah Bundle

Jika layanan memerlukan kunci atau kata sandi, [tambahkan kredensial](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credentials#add) sebagai gantinya. Permintaan yang cocok dengan kredensial tidak memerlukan entri domain.

## Cara kerja entri domain

Misalkan Claude menjalankan `curl` di channel dukungan Anda untuk memeriksa `status.example.com`. Permintaan tersebut melewati [Agent Proxy](https://claude.com/docs/claude-tag/concepts/glossary#agent-proxy), lapisan jaringan Claude Tag. Entri izin yang cocok dengan permintaan akan meloloskannya, dan entri blokir akan menolaknya.

Jika beberapa entri atau kredensial cocok, [urutan prioritas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#order) menempatkan Bundle milik channel di atas Bundle milik workspace-nya. Pada tingkat yang sama, entri blokir yang menang.

Jika tidak ada yang cocok, Agent Proxy mengikuti pengaturan akses jaringan dari [environment channel](https://claude.com/docs/claude-tag/concepts/glossary#environment), yaitu sandbox tempat Claude bekerja. Namun, jika sebuah entri menyebutkan `status.example.com` dan hanya mengizinkan beberapa metode (default) atau path, Agent Proxy menolak permintaan yang tidak cocok ke host tersebut.

## Sebelum Anda memulai

Selain [prasyarat Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api#prerequisites), Anda memerlukan hal-hal berikut:

* **Scope:** Kunci Admin API Enterprise di `ANTHROPIC_API_KEY` memerlukan `read:claude_tag` untuk membaca dan `write:claude_tag` untuk membuat perubahan.
* **ID Bundle:** [Temukan Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#list-bundles) untuk mendapatkan ID `capp_`-nya.
* **Lampiran:** [Lampirkan Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#attach) ke setiap channel atau workspace tempat entrinya harus berlaku.

## Mengizinkan host

Tambahkan entri izin agar Claude dapat menjangkau sebuah host. Secara default, entri ini hanya mengizinkan permintaan `GET`, `HEAD`, dan `OPTIONS` pada port 443.

<Warning>
  Jika environment sudah mengizinkan host tersebut, [entri izin dapat mengurangi akses](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#allow-side-effects), misalnya dengan membuat sertifikat klien tidak berfungsi atau menolak permintaan `POST`. Agar sebuah metode atau port tetap berfungsi, cantumkan di [field pencocokan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#match).
</Warning>

Kirim host dengan aksi `allow`:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/domains" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{
      "match": {"hosts": ["status.example.com"]},
      "action": {"type": "allow"}
    }'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:domains create \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --match '{hosts: [status.example.com]}' \
    --action '{type: allow}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  domain = client.beta.organization.claude_tag.bundles.domains.create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      match={"hosts": ["status.example.com"]},
      action={"type": "allow"},
  )

  print(domain.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const domain = await client.beta.organization.claudeTag.bundles.domains.create(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    {
      match: { hosts: ["status.example.com"] },
      action: { type: "allow" }
    }
  );

  console.log(domain.id);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ClaudeTag.Bundles.Domains;

  AnthropicClient client = new();

  var domain = await client.Beta.Organization.ClaudeTag.Bundles.Domains.Create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new()
      {
          Match = new() { Hosts = ["status.example.com"] },
          Action = new BetaClaudeTagBundleDomainAllow(),
      }
  );

  Console.WriteLine(domain.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  domain, err := client.Beta.Organization.ClaudeTag.Bundles.Domains.New(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleDomainNewParams{
  		Match: anthropic.BetaClaudeTagBundleDomainMatchParam{
  			Hosts: []string{"status.example.com"},
  		},
  		Action: anthropic.BetaClaudeTagBundleDomainActionUnionParam{
  			OfAllow: &anthropic.BetaClaudeTagBundleDomainAllowParam{},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(domain.ID)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.BetaClaudeTagBundleDomainAllow;
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.BetaClaudeTagBundleDomainMatchParam;
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.DomainCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var match = BetaClaudeTagBundleDomainMatchParam.builder()
          .addHost("status.example.com")
          .build();
      var params = DomainCreateParams.builder()
          .match(match)
          .action(BetaClaudeTagBundleDomainAllow.builder().build())
          .build();
      var domain = client.beta().organization().claudeTag().bundles().domains()
          .create("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      IO.println(domain.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $domain = $client->beta->organization->claudeTag->bundles->domains->create(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      match: ['hosts' => ['status.example.com']],
      action: ['type' => 'allow'],
  );

  echo "{$domain->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  domain = client.beta.organization.claude_tag.bundles.domains.create(
    bundle_id,
    match: { hosts: ["status.example.com"] },
    action: { type: :allow }
  )

  puts domain.id
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::organization::claude_tag::bundles::domains::{
          BetaClaudeTagBundleDomainAction, BetaClaudeTagBundleDomainMatchParam, DomainCreateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      // cargo add anthropic --features admin
      let client = Client::from_env()?;

      let params = DomainCreateParams::builder()
          .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .request_match(BetaClaudeTagBundleDomainMatchParam::new([
              "status.example.com",
          ]))
          .action(BetaClaudeTagBundleDomainAction::allow())
          .build();
      let domain = client
          .beta()
          .organization()
          .claude_tag()
          .bundles()
          .domains()
          .create(params)
          .await?;

      println!("{}", domain.id);
      Ok(())
  }
  ```
</CodeGroup>

Respons berisi entri tersebut dengan ID-nya dan nilai default yang telah diisi:

```json Response
{
  "type": "bundle_domain",
  "id": "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "match": {
    "hosts": ["status.example.com"],
    "ports": [443],
    "methods": ["GET", "HEAD", "OPTIONS"],
    "path_patterns": null,
    "condition": null
  },
  "action": { "type": "allow" },
  "read_only": false,
  "created_at": "2026-12-16T10:12:45Z",
  "updated_at": "2026-12-16T10:12:45Z"
}
```

Untuk mencocokkan subdomain, gunakan [host wildcard](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#hosts). Untuk mencocokkan hanya beberapa path, tambahkan [pola path](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#path-patterns).

Jika permintaan Anda gagal, lihat [pemecahan masalah Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#domain-errors).

## Memblokir host

Tambahkan entri blokir untuk menolak permintaan ke host yang dapat dijangkau Claude jika entri itu tidak ada. Secara default, entri ini mencocokkan setiap port, metode, dan path.

<Warning>
  Entri blokir tidak menghentikan setiap cara untuk menjangkau sebuah host, misalnya membuka halaman dengan alat fetch Claude. Sebelum Anda mengandalkannya, periksa [permintaan yang tidak dicakup oleh entri domain](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#not-covered).
</Warning>

Kirim host dengan aksi `block`:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/domains" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{
      "match": {"hosts": ["uploads.example.com"]},
      "action": {"type": "block"}
    }'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:domains create \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --match '{hosts: [uploads.example.com]}' \
    --action '{type: block}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  domain = client.beta.organization.claude_tag.bundles.domains.create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      match={"hosts": ["uploads.example.com"]},
      action={"type": "block"},
  )

  print(domain.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const domain = await client.beta.organization.claudeTag.bundles.domains.create(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    {
      match: { hosts: ["uploads.example.com"] },
      action: { type: "block" }
    }
  );

  console.log(domain.id);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ClaudeTag.Bundles.Domains;

  AnthropicClient client = new();

  var domain = await client.Beta.Organization.ClaudeTag.Bundles.Domains.Create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new()
      {
          Match = new() { Hosts = ["uploads.example.com"] },
          Action = new BetaClaudeTagBundleDomainBlock(),
      }
  );

  Console.WriteLine(domain.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  domain, err := client.Beta.Organization.ClaudeTag.Bundles.Domains.New(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleDomainNewParams{
  		Match: anthropic.BetaClaudeTagBundleDomainMatchParam{
  			Hosts: []string{"uploads.example.com"},
  		},
  		Action: anthropic.BetaClaudeTagBundleDomainActionUnionParam{
  			OfBlock: &anthropic.BetaClaudeTagBundleDomainBlockParam{},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(domain.ID)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.BetaClaudeTagBundleDomainBlock;
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.BetaClaudeTagBundleDomainMatchParam;
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.DomainCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var match = BetaClaudeTagBundleDomainMatchParam.builder()
          .addHost("uploads.example.com")
          .build();
      var params = DomainCreateParams.builder()
          .match(match)
          .action(BetaClaudeTagBundleDomainBlock.builder().build())
          .build();
      var domain = client.beta().organization().claudeTag().bundles().domains()
          .create("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      IO.println(domain.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $domain = $client->beta->organization->claudeTag->bundles->domains->create(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      match: ['hosts' => ['uploads.example.com']],
      action: ['type' => 'block'],
  );

  echo "{$domain->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  domain = client.beta.organization.claude_tag.bundles.domains.create(
    bundle_id,
    match: { hosts: ["uploads.example.com"] },
    action: { type: :block }
  )

  puts domain.id
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::organization::claude_tag::bundles::domains::{
          BetaClaudeTagBundleDomainAction, BetaClaudeTagBundleDomainMatchParam, DomainCreateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let params = DomainCreateParams::builder()
          .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .request_match(BetaClaudeTagBundleDomainMatchParam::new([
              "uploads.example.com",
          ]))
          .action(BetaClaudeTagBundleDomainAction::block())
          .build();
      let domain = client
          .beta()
          .organization()
          .claude_tag()
          .bundles()
          .domains()
          .create(params)
          .await?;

      println!("{}", domain.id);
      Ok(())
  }
  ```
</CodeGroup>

Bundle milik channel dapat mengizinkan host yang diblokir oleh Bundle milik workspace-nya, jadi periksa setiap Bundle untuk [menjaga host tetap diblokir di mana saja](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#blocked-everywhere).

[Memblokir hanya sebagian dari sebuah host](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#block-side-effects) kurang dapat diandalkan dan dapat membuat beberapa alat gagal.

## Membaca entri domain sebuah Bundle

Tampilkan daftar entri untuk mengauditnya atau menemukan ID:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/domains" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:domains list \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq
  ```

  ```python Python
  client = anthropic.Anthropic()

  domains = client.beta.organization.claude_tag.bundles.domains.list(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  )

  # Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  for domain in domains:
      print(domain.id, domain.match.hosts)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const domains = await client.beta.organization.claudeTag.bundles.domains.list(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  for await (const domain of domains) {
    console.log(domain.id, domain.match.hosts);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.Organization.ClaudeTag.Bundles.Domains.List(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  await foreach (var domain in page.Paginate())
  {
      Console.WriteLine($"{domain.ID} {string.Join(", ", domain.Match.Hosts)}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  domains := client.Beta.Organization.ClaudeTag.Bundles.Domains.ListAutoPaging(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleDomainListParams{},
  )

  for domains.Next() {
  	domain := domains.Current()
  	fmt.Println(domain.ID, domain.Match.Hosts)
  }
  if err := domains.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var domains = client.beta().organization().claudeTag().bundles().domains()
      .list("capp_011CZkZjLP1cWxj5EtMmdgbq");

  for (var domain : domains.autoPager()) {
      IO.println(domain.id() + " " + domain.match().hosts());
  }
  ```

  ```php PHP
  $client = new Client();

  $domains = $client->beta->organization->claudeTag->bundles->domains->list(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  foreach ($domains->pagingEachItem() as $domain) {
      echo "{$domain->id} " . json_encode($domain->match->hosts) . "\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  page = client.beta.organization.claude_tag.bundles.domains.list(bundle_id)

  page.auto_paging_each do |domain|
    puts "#{domain.id} #{domain.match.hosts}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = DomainListParams::new("capp_011CZkZjLP1cWxj5EtMmdgbq");
  let mut domains = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .domains()
      .list(params)
      .auto_pager();

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  while let Some(domain) = domains.try_next().await? {
      println!("{} {}", domain.id, domain.request_match.hosts.join(", "));
  }
  ```
</CodeGroup>

Respons berupa [daftar berpaginasi](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#pagination), dengan yang terbaru lebih dulu. Daftar ini mencakup entri yang ditambahkan di claude.ai. Beberapa di antaranya dapat berupa [entri hanya-baca](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#read-only), yang tidak dapat diperbarui atau dihapus oleh API.

Daftar ini tidak menyertakan host yang diizinkan oleh kredensial, jadi [baca juga kredensial Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credentials#read).

Untuk membaca satu entri, kirim ID-nya:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/domains/apr_01Tk7mWb4XcQ9dF2yLs8Vn3e" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:domains retrieve \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --domain-id apr_01Tk7mWb4XcQ9dF2yLs8Vn3e
  ```

  ```python Python
  client = anthropic.Anthropic()

  domain = client.beta.organization.claude_tag.bundles.domains.retrieve(
      "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
      bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
  )

  print(domain.match.hosts)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const domain = await client.beta.organization.claudeTag.bundles.domains.retrieve(
    "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
    { bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  console.log(domain.match.hosts);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var domain = await client.Beta.Organization.ClaudeTag.Bundles.Domains.Retrieve(
      "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
      new() { BundleID = "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  Console.WriteLine(string.Join(", ", domain.Match.Hosts));
  ```

  ```go Go
  client := anthropic.NewClient()

  domain, err := client.Beta.Organization.ClaudeTag.Bundles.Domains.Get(
  	context.Background(),
  	"apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
  	anthropic.BetaOrganizationClaudeTagBundleDomainGetParams{
  		BundleID: "capp_011CZkZjLP1cWxj5EtMmdgbq",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(domain.Match.Hosts)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.DomainRetrieveParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = DomainRetrieveParams.builder()
          .bundleId("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .build();
      var domain = client.beta().organization().claudeTag().bundles().domains()
          .retrieve("apr_01Tk7mWb4XcQ9dF2yLs8Vn3e", params);

      IO.println(domain.match().hosts());
  }
  ```

  ```php PHP
  $client = new Client();

  $domain = $client->beta->organization->claudeTag->bundles->domains->retrieve(
      domainID: 'apr_01Tk7mWb4XcQ9dF2yLs8Vn3e',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  echo json_encode($domain->match->hosts) . "\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  domain_id = "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e"
  domain = client.beta.organization.claude_tag.bundles.domains.retrieve(
    domain_id,
    bundle_id: bundle_id
  )

  puts domain.match.hosts
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = DomainRetrieveParams::builder()
      .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .domain_id("apr_01Tk7mWb4XcQ9dF2yLs8Vn3e")
      .build();
  let domain = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .domains()
      .retrieve(params)
      .await?;

  println!("{}", domain.request_match.hosts.join(", "));
  ```
</CodeGroup>

## Memperbarui entri domain

Perbarui entri untuk mengubah permintaan mana yang dicocokkannya. Field yang tidak Anda sertakan tetap mempertahankan nilainya, dan setiap daftar yang Anda kirim menggantikan daftar yang tersimpan. Permintaan ini mempertahankan host dan menambahkan `POST` ke metode:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/domains/apr_01Tk7mWb4XcQ9dF2yLs8Vn3e" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{"match": {"methods": ["GET", "HEAD", "OPTIONS", "POST"]}}'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:domains update \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --domain-id apr_01Tk7mWb4XcQ9dF2yLs8Vn3e \
    --match '{methods: [GET, HEAD, OPTIONS, POST]}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  domain = client.beta.organization.claude_tag.bundles.domains.update(
      "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
      bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
      match={"methods": ["GET", "HEAD", "OPTIONS", "POST"]},
  )

  print(domain.match.methods)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const domain = await client.beta.organization.claudeTag.bundles.domains.update(
    "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
    {
      bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq",
      match: { methods: ["GET", "HEAD", "OPTIONS", "POST"] }
    }
  );

  console.log(domain.match.methods);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ClaudeTag.Bundles.Domains;

  AnthropicClient client = new();

  var domain = await client.Beta.Organization.ClaudeTag.Bundles.Domains.Update(
      "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
      new()
      {
          BundleID = "capp_011CZkZjLP1cWxj5EtMmdgbq",
          Match = new()
          {
              Methods =
              [
                  BetaClaudeTagBundleDomainMethod.Get,
                  BetaClaudeTagBundleDomainMethod.Head,
                  BetaClaudeTagBundleDomainMethod.Options,
                  BetaClaudeTagBundleDomainMethod.Post,
              ],
          },
      }
  );

  Console.WriteLine(string.Join(", ", domain.Match.Methods ?? []));
  ```

  ```go Go
  client := anthropic.NewClient()

  domain, err := client.Beta.Organization.ClaudeTag.Bundles.Domains.Update(
  	context.Background(),
  	"apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
  	anthropic.BetaOrganizationClaudeTagBundleDomainUpdateParams{
  		BundleID: "capp_011CZkZjLP1cWxj5EtMmdgbq",
  		Match: anthropic.BetaClaudeTagBundleDomainMatchUpdateParam{
  			Methods: []anthropic.BetaClaudeTagBundleDomainMethod{
  				anthropic.BetaClaudeTagBundleDomainMethodGet,
  				anthropic.BetaClaudeTagBundleDomainMethodHead,
  				anthropic.BetaClaudeTagBundleDomainMethodOptions,
  				anthropic.BetaClaudeTagBundleDomainMethodPost,
  			},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(domain.Match.Methods)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.BetaClaudeTagBundleDomainMatchUpdate;
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.BetaClaudeTagBundleDomainMethod;
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.DomainUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var match = BetaClaudeTagBundleDomainMatchUpdate.builder()
          .methods(List.of(
              BetaClaudeTagBundleDomainMethod.GET,
              BetaClaudeTagBundleDomainMethod.HEAD,
              BetaClaudeTagBundleDomainMethod.OPTIONS,
              BetaClaudeTagBundleDomainMethod.POST))
          .build();
      var params = DomainUpdateParams.builder()
          .bundleId("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .match(match)
          .build();
      var domain = client.beta().organization().claudeTag().bundles().domains()
          .update("apr_01Tk7mWb4XcQ9dF2yLs8Vn3e", params);

      IO.println(domain.match().methods().orElse(null));
  }
  ```

  ```php PHP
  $client = new Client();

  $domain = $client->beta->organization->claudeTag->bundles->domains->update(
      domainID: 'apr_01Tk7mWb4XcQ9dF2yLs8Vn3e',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      match: ['methods' => ['GET', 'HEAD', 'OPTIONS', 'POST']],
  );

  echo json_encode($domain->match->methods) . "\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  domain_id = "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e"
  domain = client.beta.organization.claude_tag.bundles.domains.update(
    domain_id,
    bundle_id: bundle_id,
    match: { http_methods: [:GET, :HEAD, :OPTIONS, :POST] }
  )

  puts domain.match.http_methods
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::organization::claude_tag::bundles::domains::{
          BetaClaudeTagBundleDomainMatchUpdate, BetaClaudeTagBundleDomainMethod, DomainUpdateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let methods = [
          BetaClaudeTagBundleDomainMethod::Get,
          BetaClaudeTagBundleDomainMethod::Head,
          BetaClaudeTagBundleDomainMethod::Options,
          BetaClaudeTagBundleDomainMethod::Post,
      ];
      let params = DomainUpdateParams::builder()
          .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .domain_id("apr_01Tk7mWb4XcQ9dF2yLs8Vn3e")
          .request_match(BetaClaudeTagBundleDomainMatchUpdate::new().methods(methods))
          .build();
      let domain = client
          .beta()
          .organization()
          .claude_tag()
          .bundles()
          .domains()
          .update(params)
          .await?;

      for method in domain.request_match.methods.iter().flatten() {
          println!("{method}");
      }
      Ok(())
  }
  ```
</CodeGroup>

Entri tetap mempertahankan ID-nya. [Beralih antara izin dan blokir](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#updates) memerlukan lebih banyak field.

## Menghapus entri domain

Setelah Anda menghapus sebuah entri, entri, kredensial, dan environment yang tersisa menentukan apakah Claude dapat menjangkau host-nya.

<Warning>
  Menghapus entri jenis apa pun dapat memperluas akses Claude, karena environment mungkin mengizinkan permintaan yang sebelumnya dihentikan oleh entri tersebut.
</Warning>

Kirim ID entri:

<CodeGroup>
  ```bash cURL
  curl -X DELETE "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/domains/apr_01Tk7mWb4XcQ9dF2yLs8Vn3e" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:domains delete \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --domain-id apr_01Tk7mWb4XcQ9dF2yLs8Vn3e
  ```

  ```python Python
  client = anthropic.Anthropic()

  deleted = client.beta.organization.claude_tag.bundles.domains.delete(
      "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
      bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
  )

  print(deleted.bundle_domain_id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const deleted = await client.beta.organization.claudeTag.bundles.domains.delete(
    "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
    { bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  console.log(deleted.bundle_domain_id);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var deleted = await client.Beta.Organization.ClaudeTag.Bundles.Domains.Delete(
      "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
      new() { BundleID = "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  Console.WriteLine(deleted.BundleDomainID);
  ```

  ```go Go
  client := anthropic.NewClient()

  deleted, err := client.Beta.Organization.ClaudeTag.Bundles.Domains.Delete(
  	context.Background(),
  	"apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
  	anthropic.BetaOrganizationClaudeTagBundleDomainDeleteParams{
  		BundleID: "capp_011CZkZjLP1cWxj5EtMmdgbq",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(deleted.BundleDomainID)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.DomainDeleteParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = DomainDeleteParams.builder()
          .bundleId("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .build();
      var deleted = client.beta().organization().claudeTag().bundles().domains()
          .delete("apr_01Tk7mWb4XcQ9dF2yLs8Vn3e", params);

      IO.println(deleted.bundleDomainId());
  }
  ```

  ```php PHP
  $client = new Client();

  $deleted = $client->beta->organization->claudeTag->bundles->domains->delete(
      domainID: 'apr_01Tk7mWb4XcQ9dF2yLs8Vn3e',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  echo "{$deleted->bundleDomainID}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  domain_id = "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e"
  deleted = client.beta.organization.claude_tag.bundles.domains.delete(
    domain_id,
    bundle_id: bundle_id
  )

  puts deleted.bundle_domain_id
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = DomainDeleteParams::builder()
      .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .domain_id("apr_01Tk7mWb4XcQ9dF2yLs8Vn3e")
      .build();
  let deleted = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .domains()
      .delete(params)
      .await?;

  println!("{}", deleted.bundle_domain_id);
  ```
</CodeGroup>

Respons mengonfirmasi penghapusan:

```json Response
{
  "type": "bundle_domain_deleted",
  "bundle_domain_id": "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e"
}
```

## Pertimbangan

Antisipasi hal-hal berikut:

* **API dapat memperluas akses jaringan Claude:** Kunci Admin API Enterprise dengan scope `write:claude_tag` dapat mengizinkan host dan menghapus entri blokir yang tidak hanya-baca, siapa pun yang menambahkannya. Batasi siapa yang memegang kunci semacam itu.
* **Entri blokir dapat mencegah kredensial baru:** Jika salah satu Bundle Anda memblokir host pada port 443, menambahkan kredensial untuk host tersebut akan mengembalikan [`credential_host_restricted`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#credential-host-restricted). Kredensial yang sudah ada mengikuti urutan prioritas.
* **Entri memerlukan Agent Proxy:** [Environment yang di-host sendiri](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#self-hosted) mungkin tidak melewatinya.
* **Perubahan memengaruhi pekerjaan yang sedang berlangsung:** Perubahan menjangkau thread Slack yang sudah ada maupun yang baru dalam waktu sekitar satu menit.
* **Beberapa organisasi tidak dapat menambahkan atau memperbarui entri:** [Organisasi dengan perubahan terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations) mencakup organisasi yang menyimpan data di luar AS.
* **Beberapa Bundle hanya dapat diubah di claude.ai:** [Bundle yang tidak dapat diubah oleh API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-ai-only) mencakup Bundle yang dilampirkan oleh [penyiapan on-call](https://claude.com/docs/claude-tag/admins/setup-oncall).

## Referensi

<CardGroup cols={2}>
  <Card title="Field dan aturan domain Claude Tag" icon="list" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules">
    Cari endpoint, field pencocokan, urutan prioritas, dan batasan
  </Card>

  <Card title="Peristiwa Activity Feed Claude Tag" icon="clock" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/activity-feed-events">
    Cari peristiwa yang dicatat oleh perubahan domain
  </Card>
</CardGroup>
