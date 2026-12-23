---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: b13043e6272ae905a536a4ffd3158d3ee94ee5ff249b1c940d846df6b3f9fbbd
---

---
title: Field dan aturan domain Claude Tag
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules
description: Endpoint dan field untuk entri domain Bundle, beserta urutan prioritas dan permintaan yang tidak dicakup oleh entri.
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

Field dan aturan ini berlaku saat Anda [mengelola domain Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domains). Untuk setiap kode error dan perbaikannya, gunakan [pemecahan masalah Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#domain-errors).

## Endpoint domain

Setiap URL dimulai dengan `https://api.anthropic.com/v1/organizations/claude_tag/bundles/{bundle_id}`. Kirim [kunci Admin API Enterprise](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#scopes) dan [header Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#clients-and-headers).

| Permintaan | Fungsinya |
| ----- | ----- |
| `POST /domains` | Menambahkan entri domain dan mengembalikannya |
| `GET /domains` | Mengembalikan entri domain Bundle sebagai [daftar berhalaman](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#pagination) |
| `GET /domains/{domain_id}` | Mengembalikan satu entri domain |
| `POST /domains/{domain_id}` | Memperbarui entri domain dan mengembalikannya |
| `DELETE /domains/{domain_id}` | Menghapus entri domain dan mengembalikan ID-nya dalam `bundle_domain_id` (java: `bundleDomainId`; php: `bundleDomainID`; csharp, go: `BundleDomainID`) |

## Field entri domain

Referensi API dan pesan error menyebut entri domain sebagai Bundle Domain. Permintaan yang menambahkan entri menerima field berikut:

| Field | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `match` (csharp, go: `Match`; rust: `request_match`) | Object | Wajib. [Field pencocokan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#match), yang memilih permintaan. |
| `action` (csharp, go: `Action`) | Object | Wajib. `{"type": "allow"}` untuk entri izin atau `{"type": "block"}` untuk entri blokir. |

Entri domain dalam respons memuat field yang sama ditambah field berikut:

| Field | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `type` (csharp, go: `Type`; java: `_type()`) | String | Selalu `bundle_domain`. |
| `id` (csharp, go: `ID`) | String | ID entri, yang diawali dengan `apr_`. |
| `bundle_id` (java: `bundleId`; php: `bundleID`; csharp, go: `BundleID`) | String | ID Bundle. |
| `match.condition` (csharp, go: `Match.Condition`; rust: `request_match.condition`) | String | Kondisi tambahan pada permintaan dalam Common Expression Language (CEL). Nilainya `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`; go: `""`) jika tidak ada. API tidak dapat mengaturnya. |
| `read_only` (java, php: `readOnly`; csharp, go: `ReadOnly`) | Boolean | `true` untuk [entri hanya-baca](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#read-only). |
| `created_at` (java, php: `createdAt`; csharp, go: `CreatedAt`), `updated_at` (java, php: `updatedAt`; csharp, go: `UpdatedAt`) | Timestamp RFC 3339 | Waktu entri ditambahkan dan terakhir diubah. |

## Field pencocokan

Field yang dapat Anda kirim dalam `match` (csharp, go: `Match`; rust: `request_match`) berupa daftar. Entri domain cocok dengan permintaan yang sesuai dengan setidaknya satu item di setiap daftar. Saat Anda menambahkan entri, field yang tidak Anda sertakan akan mendapatkan nilai default-nya:

| Field | Isi daftarnya | Default untuk izin | Default untuk blokir |
| ----- | ----- | ----- | ----- |
| `hosts` (csharp, go: `Hosts`) | [Host](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#hosts) | Wajib | Wajib |
| `ports` (csharp, go: `Ports`) | Nomor port dari 1 hingga 65.535 | `443` | Setiap port |
| `methods` (csharp, go: `Methods`; ruby: `http_methods`) | [Metode HTTP](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#methods) | `GET`, `HEAD`, `OPTIONS` | Setiap metode |
| `path_patterns` (java, php: `pathPatterns`; csharp, go: `PathPatterns`) | [Pola path](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#path-patterns) | Setiap path | Setiap path |

Untuk mencocokkan setiap metode atau path, kirim `null` untuk field tersebut. Agar entri blokir cocok dengan setiap port, atur `ports` (csharp, go: `Ports`) ke `null`. Port entri izin harus berupa daftar. [Pembaruan entri domain](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#updates) memiliki contohnya.

Dalam [environment yang di-host oleh Anthropic](https://claude.com/docs/claude-tag/concepts/glossary#environment), entri izin tidak dapat memberi Claude akses ke hal-hal berikut:

* HTTPS pada port selain 443
* Protokol non-HTTP, seperti SSH
* Alamat jaringan privat

### Host

Host tidak boleh memiliki skema, port, atau path. Tuliskan dalam salah satu bentuk berikut:

| Bentuk | Yang dicocokkan |
| ----- | ----- |
| `example.com` | Hanya host tersebut |
| `*.example.com` | Setiap host di bawah `example.com` pada kedalaman berapa pun, tetapi tidak termasuk `example.com` itu sendiri |
| `*` | Setiap host |

Anda hanya dapat menggunakan `*` dalam entri izin yang tidak memiliki host lain. Sebelum melakukannya, baca [Izinkan semua host](https://claude.com/docs/claude-tag/admins/add-connections#allow-all-hosts) dalam dokumentasi Claude Tag.

API menolak nama tanpa titik, seperti `localhost`, dan wildcard atas domain tingkat atas, seperti `*.com`.

### Metode HTTP

`methods` (csharp, go: `Methods`; ruby: `http_methods`) menerima `GET`, `HEAD`, `POST`, `PUT`, `PATCH`, `DELETE`, dan `OPTIONS`.

Entri blokir hanya memblokir metode yang dicantumkannya. Entri yang mencantumkan ketujuh metode tersebut tetap tidak memblokir metode lain, seperti `PROPFIND`. Untuk memblokir setiap metode, atur `methods` (csharp, go: `Methods`; ruby: `http_methods`) ke `null`.

Untuk hanya meloloskan beberapa metode, cantumkan metode tersebut dalam entri izin yang menyebutkan host-nya. Metode lain tetap lolos jika kredensial atau entri izin lain cocok dengannya.

### Pola path

Setiap pola path adalah [ekspresi reguler RE2](https://github.com/google/re2/wiki/Syntax), yang dibandingkan dengan path permintaan yang telah didekode tanpa query string-nya.

Pola dapat cocok di bagian mana pun dari path, jadi awali dengan `^` untuk mencocokkan dari awal:

| Pola | Yang dicocokkan |
| ----- | ----- |
| `/docs` | `/docs`, `/docs-old`, dan `/private/docs/plan` |
| `^/docs/` | Path di bawah `/docs/`, tetapi tidak termasuk `/docs` itu sendiri |

## Urutan prioritas

Dalam environment yang di-host oleh Anthropic, [Agent Proxy](https://claude.com/docs/claude-tag/concepts/glossary#agent-proxy) memeriksa tingkat-tingkat berikut secara berurutan. Pemeriksaan berhenti pada tingkat pertama yang memiliki entri domain atau [kredensial Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credentials) yang cocok dengan permintaan:

1. Bundle yang dilampirkan ke channel Slack, termasuk melalui aturan di claude.ai yang menerapkan Bundle di banyak channel.
2. Bundle yang dilampirkan ke workspace channel tersebut.
3. Bundle yang dilampirkan ke default Slack Anda, yang mencakup setiap workspace.
4. Bundle yang dilampirkan secara lebih luas, seperti ke organisasi Anda.

Hasilnya bergantung pada apa yang cocok di tingkat tersebut:

* **Entri blokir:** Permintaan ditolak, meskipun entri izin atau kredensial di tingkat yang sama juga cocok.
* **Hanya entri izin atau kredensial:** Permintaan diloloskan.

Jika tidak ada yang cocok dengan permintaan, hasilnya bergantung pada host-nya:

* **Host yang dibatasi oleh entri izin ke beberapa metode atau path:** Permintaan ditolak. Entri tersebut dapat berada di tingkat mana pun dari tingkat-tingkat ini. Entri untuk `*` atau entri yang hanya dibatasi oleh port tidak dihitung.
* **Host lainnya:** Permintaan hanya diloloskan jika pengaturan akses jaringan environment mengizinkannya.

Urutan ini memiliki pengecualian berikut:

* Permintaan yang diloloskan oleh entri izin [biasanya tetap mendapatkan kredensial yang cocok](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#allow-side-effects) dari tingkat yang lebih luas.
* [Entri hanya-baca](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#read-only) dapat memiliki prioritas yang tidak ditampilkan oleh API.
* Channel dengan [akses khusus channel](https://claude.com/docs/claude-tag/admins/restrict-access#how-channel-only-works) tidak dapat menggunakan kredensial dari workspace-nya atau tingkat yang lebih luas.

### Menjaga host tetap diblokir di mana pun

Misalkan Bundle suatu workspace memblokir `api.example.com`. Sebuah channel masih dapat menjangkau host tersebut jika Bundle yang dilampirkan ke channel itu mengizinkannya. Untuk menemukan setiap pengecualian, periksa hal-hal berikut:

* Entri izin setiap Bundle, termasuk entri untuk `*` dan `*.example.com`
* Kredensial setiap Bundle
* [Bundle milik setiap channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-tag-managed) di claude.ai, karena API tidak dapat membacanya
* Environment setiap channel, yang mengontrol beberapa [permintaan yang tidak dicakup oleh entri domain](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#not-covered)

### Saat entri izin justru mengurangi akses

Entri izin dapat memiliki dampak berikut pada permintaan yang sebelumnya berfungsi:

* **Permintaan yang hanya diizinkan oleh environment dapat ditolak:** Secara default, entri izin membatasi host-nya ke `GET`, `HEAD`, dan `OPTIONS`. Permintaan `POST` ke salah satu host tersebut kemudian ditolak, kecuali ada entri izin lain atau kredensial yang cocok dengannya.
* **Permintaan dapat kehilangan kredensialnya:** Permintaan yang cocok dengan entri izin sekaligus kredensial biasanya mendapatkan kredensial tersebut. Di beberapa channel, seperti yang memiliki akses khusus channel, permintaan dapat dikirim tanpa kredensial. Jangan menambahkan entri izin untuk permintaan yang sudah dicocokkan oleh kredensial.
* **Beberapa alat dapat gagal:** Agent Proxy mendekripsi permintaan ke host entri, yang membuat sertifikat klien dan certificate pinning tidak berfungsi. Untuk beberapa host Anthropic dan GitHub, seperti `ghcr.io`, Agent Proxy juga menghapus header `Authorization` yang ditetapkan sendiri oleh Claude.

### Memblokir sebagian dari sebuah host

Blokir host tersebut secara keseluruhan jika memungkinkan. Memblokir hanya beberapa metode atau path memiliki dua kelemahan:

* **Kurang dapat diandalkan:** Layanan tersebut mungkin menawarkan tindakan yang sama melalui metode atau path lain.
* **Beberapa alat dapat gagal:** Agent Proxy mendekripsi permintaan ke bagian host lainnya, [seperti yang dilakukannya untuk entri izin](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#allow-side-effects).

## Permintaan yang tidak dicakup oleh entri domain

Entri domain hanya berlaku untuk permintaan yang melewati [Agent Proxy](https://claude.com/docs/claude-tag/concepts/glossary#agent-proxy). Dalam environment yang di-host oleh Anthropic, entri domain tidak mengizinkan atau memblokir permintaan seperti berikut:

| Permintaan | Yang mengontrolnya |
| ----- | ----- |
| Halaman yang dibuka Claude dengan alat fetch-nya | Pengaturan akses jaringan environment |
| Permintaan HTTP tanpa enkripsi dan beberapa instalasi paket | Pengaturan akses jaringan environment |
| Permintaan API dan operasi Git di GitHub | [Repositori yang dapat digunakan Claude](https://platform.claude.com/docs/id/manage-claude/claude-tag-bundle-repositories) |
| Pencarian web | Tidak ada pengaturan jaringan, karena berjalan di server Anthropic |

Agar alat fetch dan permintaan HTTP tanpa enkripsi tidak menjangkau host yang diblokir, Anda juga harus menggunakan [environment yang tidak mengizinkan host tersebut](https://claude.com/docs/claude-tag/admins/add-connections#broad-web-access-through-the-environment).

### Environment yang di-host sendiri

Dalam environment yang Anda host sendiri, entri domain hanya berlaku jika sesinya mengirimkan permintaan melalui Agent Proxy. Untuk proxy yang Anda jalankan sendiri, lihat [Self-hosted Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy) dalam dokumentasi Claude Code.

## Pembaruan entri domain

Pembaruan menerima `match` (csharp, go: `Match`; rust: `request_match`), `action` (csharp, go: `Action`), atau keduanya, dan mengikuti aturan berikut:

* **Field yang tidak Anda sertakan:** Nilainya tetap, termasuk field di dalam `match` (csharp, go: `Match`; rust: `request_match`).
* **Daftar yang Anda kirim:** Masing-masing menggantikan daftar yang tersimpan.
* **Beralih antara izin dan blokir:** Kirim `ports` (csharp, go: `Ports`), `methods` (csharp, go: `Methods`; ruby: `http_methods`), dan `path_patterns` (java, php: `pathPatterns`; csharp, go: `PathPatterns`) dalam permintaan yang sama dengan `action` (csharp, go: `Action`) yang baru. Jika tidak, permintaan akan mengembalikan `400` tanpa kode error.
* **Mengirim kembali entri yang Anda baca:** Kirim hanya `match` (csharp, go: `Match`; rust: `request_match`) dan `action` (csharp, go: `Action`), dan jangan sertakan `match.condition` (csharp, go: `Match.Condition`; rust: `request_match.condition`), yang tidak dapat diatur oleh API.

Permintaan ini mengubah entri izin menjadi entri blokir untuk setiap permintaan ke host-nya:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/domains/apr_01Tk7mWb4XcQ9dF2yLs8Vn3e" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{
      "match": {"ports": null, "methods": null, "path_patterns": null},
      "action": {"type": "block"}
    }'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:domains update \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --domain-id apr_01Tk7mWb4XcQ9dF2yLs8Vn3e \
    --match '{ports: null, methods: null, path_patterns: null}' \
    --action '{type: block}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  domain = client.beta.organization.claude_tag.bundles.domains.update(
      "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
      bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
      match={"ports": None, "methods": None, "path_patterns": None},
      action={"type": "block"},
  )

  print(domain.action.type)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const domain = await client.beta.organization.claudeTag.bundles.domains.update(
    "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
    {
      bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq",
      match: { ports: null, methods: null, path_patterns: null },
      action: { type: "block" }
    }
  );

  console.log(domain.action.type);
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
              Ports = null,
              Methods = null,
              PathPatterns = null,
          },
          Action = new BetaClaudeTagBundleDomainBlock(),
      }
  );

  Console.WriteLine(domain.Action.Type);
  ```

  ```go Go
  client := anthropic.NewClient()

  domain, err := client.Beta.Organization.ClaudeTag.Bundles.Domains.Update(
  	context.Background(),
  	"apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
  	anthropic.BetaOrganizationClaudeTagBundleDomainUpdateParams{
  		BundleID: "capp_011CZkZjLP1cWxj5EtMmdgbq",
  		Match: anthropic.BetaClaudeTagBundleDomainMatchUpdateParam{
  			Ports:        param.NullSlice[[]int64](),
  			Methods:      param.NullSlice[[]anthropic.BetaClaudeTagBundleDomainMethod](),
  			PathPatterns: param.NullSlice[[]string](),
  		},
  		Action: anthropic.BetaClaudeTagBundleDomainActionUnionParam{
  			OfBlock: &anthropic.BetaClaudeTagBundleDomainBlockParam{},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(domain.Action.Type)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.BetaClaudeTagBundleDomainBlock;
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.BetaClaudeTagBundleDomainMatchUpdate;
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.DomainUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var match = BetaClaudeTagBundleDomainMatchUpdate.builder()
          .ports(Optional.empty())
          .methods(Optional.empty())
          .pathPatterns(Optional.empty())
          .build();
      var params = DomainUpdateParams.builder()
          .bundleId("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .match(match)
          .action(BetaClaudeTagBundleDomainBlock.builder().build())
          .build();
      var domain = client.beta().organization().claudeTag().bundles().domains()
          .update("apr_01Tk7mWb4XcQ9dF2yLs8Vn3e", params);

      IO.println(domain.action().type());
  }
  ```

  ```php PHP
  $client = new Client();

  $domain = $client->beta->organization->claudeTag->bundles->domains->update(
      domainID: 'apr_01Tk7mWb4XcQ9dF2yLs8Vn3e',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      match: ['ports' => null, 'methods' => null, 'pathPatterns' => null],
      action: ['type' => 'block'],
  );

  echo "{$domain->action->type}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  domain_id = "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e"
  domain = client.beta.organization.claude_tag.bundles.domains.update(
    domain_id,
    bundle_id: bundle_id,
    match: { ports: nil, http_methods: nil, path_patterns: nil },
    action: { type: :block }
  )

  puts domain.action.type
  ```

  ```rust Rust
  use anthropic::{
      Client, Nullable,
      types::beta::organization::claude_tag::bundles::domains::{
          BetaClaudeTagBundleDomainAction, BetaClaudeTagBundleDomainMatchUpdate, DomainUpdateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      // cargo add anthropic --features admin
      let client = Client::from_env()?;

      let every_request = BetaClaudeTagBundleDomainMatchUpdate::new()
          .ports(Nullable::Null)
          .methods(Nullable::Null)
          .path_patterns(Nullable::Null);
      let params = DomainUpdateParams::builder()
          .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .domain_id("apr_01Tk7mWb4XcQ9dF2yLs8Vn3e")
          .request_match(every_request)
          .action(BetaClaudeTagBundleDomainAction::block())
          .build();
      let domain = client
          .beta()
          .organization()
          .claude_tag()
          .bundles()
          .domains()
          .update(params)
          .await?;

      println!("{}", domain.action.kind());
      Ok(())
  }
  ```
</CodeGroup>

## Entri hanya-baca

API dapat membaca entri domain yang `read_only` (java, php: `readOnly`; csharp, go: `ReadOnly`)-nya bernilai `true`, tetapi pembaruan atau penghapusan akan mengembalikan `400` dengan [`domain_read_only`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#domain-read-only). Sebuah entri bersifat hanya-baca jika memiliki pengaturan yang tidak dapat diatur oleh API ini, seperti berikut:

* Kondisi, yang muncul di `match.condition` (csharp, go: `Match.Condition`; rust: `request_match.condition`)
* Prioritasnya sendiri, yang mengubah posisinya dalam [urutan prioritas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#order)
* Persyaratan persetujuan

Entri yang memerlukan persetujuan muncul sebagai entri blokir dan menolak permintaan layaknya entri blokir. Tidak ada field yang membedakannya dari entri blokir hanya-baca lainnya.

`read_only` (java, php: `readOnly`; csharp, go: `ReadOnly`) tidak berkaitan dengan [mode hanya-baca Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode) maupun label **Read-only** di claude.ai. Label tersebut menjelaskan metode yang diizinkan untuk suatu entri.

## Batas domain

Anda dapat menambahkan entri domain hingga sebuah Bundle memuat 500 entri, termasuk entri yang ditambahkan oleh orang. Permintaan untuk menambahkan entri lagi akan mengembalikan `400` dengan `domain_limit_exceeded`.

Permintaan yang melampaui salah satu batas berikut akan mengembalikan `400` tanpa kode error:

| Field | Batas |
| ----- | ----- |
| Setiap daftar dalam `match` | 1–100 item |
| Setiap pola path | 1–1.024 byte |
