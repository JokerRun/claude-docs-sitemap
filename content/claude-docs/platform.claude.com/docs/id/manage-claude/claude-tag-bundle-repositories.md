---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-bundle-repositories
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 8382f65f2c56441994b9a5b42a373f43716728628973172dd6cf99debf272915
---

---
title: Kelola repositori Claude Tag Bundle
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-bundle-repositories
description: Baca dan ganti repositori GitHub yang diizinkan oleh Bundle untuk ditulis atau hanya dibaca oleh Claude.
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

Sebuah [Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles) dapat memberi Claude akses ke repositori GitHub di mana pun Anda melampirkan Bundle tersebut di Slack. Kelola repositori Bundle dari sistem Anda sendiri agar Claude dapat bekerja dengan kode setiap tim dari Slack.

## Kapan menggunakan repositori Bundle

Gunakan repositori Bundle ketika Anda:

* Menyimpan daftar repositori yang dapat digunakan Claude dari Slack dengan kontrol versi
* Memberikan atau mencabut akses repositori suatu tim melalui sebuah pipeline
* Ingin Claude membaca repositori tetapi tidak menulis ke dalamnya

Untuk perubahan satu kali, [edit Bundle di claude.ai](https://claude.com/docs/claude-tag/admins/configure-github#grant-repositories-through-a-bundle).

## Cara kerja repositori Bundle

Sebuah Bundle mungkin mengizinkan Claude menulis ke repositori aplikasi Anda tetapi hanya membaca repositori dokumentasi Anda. Setiap Bundle memiliki daftar akses tulis dan daftar hanya-baca. Akses tulis mencakup akses baca.

Claude menjangkau repositori melalui GitHub App-nya, yang diinstal di [organisasi GitHub yang terhubung](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#connected-organizations). Instalasi tersebut menentukan repositori mana yang dijangkau oleh GitHub App.

## Sebelum Anda memulai

Selain [prasyarat Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api#prerequisites), Anda memerlukan hal berikut:

* **Kunci Admin API Enterprise:** Masukkan ke dalam `ANTHROPIC_API_KEY`. Kunci ini memerlukan scope berikut:

  * `read:claude_tag`, untuk membaca daftar
  * `write:claude_tag`, untuk mengubahnya

* **ID Bundle:** [Temukan Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#list-bundles) untuk mendapatkan ID `capp_`-nya.

* **GitHub:** Setiap repositori yang Anda tambahkan harus berada di organisasi GitHub yang terhubung, tempat GitHub App menjangkaunya.

## Membaca repositori Bundle

Kirim ID Bundle. Satu permintaan mengembalikan kedua daftar:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/repositories" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:repositories retrieve \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq
  ```

  ```python Python
  client = anthropic.Anthropic()

  result = client.beta.organization.claude_tag.bundles.repositories.retrieve(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  )

  for repository in result.repositories:
      print(repository)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const result = await client.beta.organization.claudeTag.bundles.repositories.retrieve(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  for (const repository of result.repositories) {
    console.log(repository);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var result = await client.Beta.Organization.ClaudeTag.Bundles.Repositories.Retrieve(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  foreach (var repository in result.Repositories)
  {
      Console.WriteLine(repository);
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  result, err := client.Beta.Organization.ClaudeTag.Bundles.Repositories.Get(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleRepositoryGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for _, repository := range result.Repositories {
  	fmt.Println(repository)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var result = client.beta().organization().claudeTag().bundles().repositories()
      .retrieve("capp_011CZkZjLP1cWxj5EtMmdgbq");

  result.repositories().forEach(IO::println);
  ```

  ```php PHP
  $client = new Client();

  $result = $client->beta->organization->claudeTag->bundles->repositories->retrieve(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  foreach ($result->repositories as $repository) {
      echo "{$repository}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  result = client.beta.organization.claude_tag.bundles.repositories.retrieve(bundle_id)

  puts result.repositories
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  let client = Client::from_env()?;

  let result = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .repositories()
      .retrieve("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .await?;

  for repository in result.repositories {
      println!("{repository}");
  }
  ```
</CodeGroup>

Respons JSON memuat daftar akses tulis di `repositories` dan daftar hanya-baca di `read_only_repositories`:

```json Response
{
  "type": "bundle_repositories",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "repositories": ["acme-labs/*", "acme/api"],
  "read_only_repositories": ["acme/docs"]
}
```

Setiap entri memiliki salah satu [bentuk entri repositori](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#entry-forms). Entri `owner/*`, seperti `acme-labs/*`, mencakup setiap repositori yang dijangkau GitHub App di organisasi GitHub tersebut, termasuk repositori yang dijangkaunya di kemudian hari.

## Menambahkan repositori ke Bundle atau menghapusnya dari Bundle

Pembaruan mengganti setiap daftar yang Anda kirim dan mempertahankan daftar lainnya.

Jika Anda menyimpan sebuah daftar, perbarui nama-namanya dari pembacaan terbaru terlebih dahulu. [Nama lama repositori yang telah diganti namanya](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#renamed-repositories) dapat memberikan akses ke repositori lain yang mengambil nama tersebut.

<Warning>
  Memperbarui repositori Bundle akan menghapus dari Bundle setiap repositori yang tidak Anda sertakan dalam daftar yang Anda kirim. Ini termasuk repositori yang ditambahkan di claude.ai setelah Anda membaca daftar tersebut.
</Warning>

Untuk menambahkan repositori, kirim setiap entri saat ini beserta entri baru. Permintaan ini menambahkan `acme/web` ke daftar akses tulis dari respons sebelumnya:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/repositories" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{
      "repositories": ["acme-labs/*", "acme/api", "acme/web"]
    }'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:repositories update \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --repository 'acme-labs/*' \
    --repository 'acme/api' \
    --repository 'acme/web'
  ```

  ```python Python
  client = anthropic.Anthropic()

  result = client.beta.organization.claude_tag.bundles.repositories.update(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      repositories=["acme-labs/*", "acme/api", "acme/web"],
  )

  for repository in result.repositories:
      print(repository)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const result = await client.beta.organization.claudeTag.bundles.repositories.update(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    { repositories: ["acme-labs/*", "acme/api", "acme/web"] }
  );

  for (const repository of result.repositories) {
    console.log(repository);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var result = await client.Beta.Organization.ClaudeTag.Bundles.Repositories.Update(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new() { Repositories = ["acme-labs/*", "acme/api", "acme/web"] }
  );

  foreach (var repository in result.Repositories)
  {
      Console.WriteLine(repository);
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  result, err := client.Beta.Organization.ClaudeTag.Bundles.Repositories.Update(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleRepositoryUpdateParams{
  		// Untuk mengosongkan daftar, gunakan []string{}. Slice nil akan diabaikan sehingga tidak mengubah apa pun.
  		Repositories: []string{"acme-labs/*", "acme/api", "acme/web"},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for _, repository := range result.Repositories {
  	fmt.Println(repository)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.repositories.RepositoryUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = RepositoryUpdateParams.builder()
          .repositories(List.of("acme-labs/*", "acme/api", "acme/web"))
          .build();
      var result = client.beta().organization().claudeTag().bundles().repositories()
          .update("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      result.repositories().forEach(IO::println);
  }
  ```

  ```php PHP
  $client = new Client();

  $result = $client->beta->organization->claudeTag->bundles->repositories->update(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      repositories: ['acme-labs/*', 'acme/api', 'acme/web'],
  );

  foreach ($result->repositories as $repository) {
      echo "{$repository}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  result = client.beta.organization.claude_tag.bundles.repositories.update(
    bundle_id,
    repositories: ["acme-labs/*", "acme/api", "acme/web"]
  )

  puts result.repositories
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = RepositoryUpdateParams::new("capp_011CZkZjLP1cWxj5EtMmdgbq").repositories([
      "acme-labs/*",
      "acme/api",
      "acme/web",
  ]);
  let result = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .repositories()
      .update(params)
      .await?;

  for repository in result.repositories {
      println!("{repository}");
  }
  ```
</CodeGroup>

Respons memuat kedua daftar dengan entri baru:

```json Response
{
  "type": "bundle_repositories",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "repositories": ["acme-labs/*", "acme/api", "acme/web"],
  "read_only_repositories": ["acme/docs"]
}
```

Sebelum Anda menghapus repositori dari Bundle, periksa [akses yang tersisa setelah penghapusan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#access-that-a-removal-leaves), seperti akses melalui Bundle lain. Kemudian, kirim daftarnya tanpa repositori tersebut. Untuk menghapus setiap entri, [kirim daftar kosong](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#what-you-can-send).

Jika entri `owner/*` mencakup repositori tersebut, ganti entri itu dengan repositori yang ingin dipertahankan. Hal itu dihitung sebagai penambahan, yang tidak dapat dilakukan oleh [organisasi dengan perubahan terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations). Setelah itu, daftar tidak lagi mencakup repositori yang dijangkau GitHub App di kemudian hari.

## Beralih antara akses tulis dan hanya-baca

Untuk memindahkan repositori dari satu daftar ke daftar lainnya, kirim kedua daftar dalam satu permintaan. Daftar-daftar tersebut tidak boleh tumpang tindih, jadi untuk menjadikan repositori hanya-baca, [ganti juga entri `owner/*` apa pun](https://platform.claude.com/docs/id/manage-claude/claude-tag-bundle-repositories#replace) yang mencakupnya.

Permintaan ini menjadikan `acme/api` hanya-baca:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/repositories" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{
      "repositories": ["acme-labs/*", "acme/web"],
      "read_only_repositories": ["acme/api", "acme/docs"]
    }'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:repositories update \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --repository 'acme-labs/*' \
    --repository 'acme/web' \
    --read-only-repository 'acme/api' \
    --read-only-repository 'acme/docs'
  ```

  ```python Python
  client = anthropic.Anthropic()

  result = client.beta.organization.claude_tag.bundles.repositories.update(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      repositories=["acme-labs/*", "acme/web"],
      read_only_repositories=["acme/api", "acme/docs"],
  )

  for repository in result.read_only_repositories:
      print(repository)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const result = await client.beta.organization.claudeTag.bundles.repositories.update(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    {
      repositories: ["acme-labs/*", "acme/web"],
      read_only_repositories: ["acme/api", "acme/docs"]
    }
  );

  for (const repository of result.read_only_repositories) {
    console.log(repository);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var result = await client.Beta.Organization.ClaudeTag.Bundles.Repositories.Update(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new()
      {
          Repositories = ["acme-labs/*", "acme/web"],
          ReadOnlyRepositories = ["acme/api", "acme/docs"],
      }
  );

  foreach (var repository in result.ReadOnlyRepositories)
  {
      Console.WriteLine(repository);
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  result, err := client.Beta.Organization.ClaudeTag.Bundles.Repositories.Update(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleRepositoryUpdateParams{
  		Repositories:         []string{"acme-labs/*", "acme/web"},
  		ReadOnlyRepositories: []string{"acme/api", "acme/docs"},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for _, repository := range result.ReadOnlyRepositories {
  	fmt.Println(repository)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.repositories.RepositoryUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = RepositoryUpdateParams.builder()
          .repositories(List.of("acme-labs/*", "acme/web"))
          .readOnlyRepositories(List.of("acme/api", "acme/docs"))
          .build();
      var result = client.beta().organization().claudeTag().bundles().repositories()
          .update("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      result.readOnlyRepositories().forEach(IO::println);
  }
  ```

  ```php PHP
  $client = new Client();

  $result = $client->beta->organization->claudeTag->bundles->repositories->update(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      repositories: ['acme-labs/*', 'acme/web'],
      readOnlyRepositories: ['acme/api', 'acme/docs'],
  );

  foreach ($result->readOnlyRepositories as $repository) {
      echo "{$repository}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  result = client.beta.organization.claude_tag.bundles.repositories.update(
    bundle_id,
    repositories: ["acme-labs/*", "acme/web"],
    read_only_repositories: ["acme/api", "acme/docs"]
  )

  puts result.read_only_repositories
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = RepositoryUpdateParams::new("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .repositories(["acme-labs/*", "acme/web"])
      .read_only_repositories(["acme/api", "acme/docs"]);
  let result = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .repositories()
      .update(params)
      .await?;

  for repository in result.read_only_repositories {
      println!("{repository}");
  }
  ```
</CodeGroup>

Respons menampilkan `acme/api` di daftar hanya-baca:

```json Response
{
  "type": "bundle_repositories",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "repositories": ["acme-labs/*", "acme/web"],
  "read_only_repositories": ["acme/api", "acme/docs"]
}
```

Claude masih dapat menulis ke repositori hanya-baca di channel mana pun tempat Bundle lain memberikan akses tulis.

Jika permintaan gagal, temukan solusinya di [pemecahan masalah Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting).

## Pertimbangan

Antisipasi hal-hal berikut:

* **Daftar bukan audit lengkap:** Bahkan dengan dua daftar kosong, sebuah Bundle dapat memiliki [akses yang tidak dicantumkan dalam daftar](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#unlisted-access), seperti akses ke repositori akun pribadi.
* **Anda tidak dapat mengunci daftar:** Orang-orang dapat mengeditnya di claude.ai bahkan ketika Anda [membatasi perubahan manual](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode). Perubahan yang terakhir yang berlaku.
* **Beberapa organisasi tidak dapat menambahkan repositori:** [Organisasi dengan perubahan terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations) mencakup organisasi yang menyimpan data di luar AS.
* **Beberapa Bundle hanya dapat diubah di claude.ai:** Edit [Bundle yang tidak dapat diubah oleh API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-ai-only) di sana.

## Referensi

<CardGroup cols={2}>
  <Card title="Endpoint repositori Bundle" icon="code-brackets" href="https://platform.claude.com/docs/id/api/beta/organization/claude_tag/bundles/repositories">
    Ambil dan perbarui repositori Bundle
  </Card>

  <Card title="Aturan dan batasan Claude Tag Bundle" icon="stack" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits">
    Cari aturan entri, batasan, dan efek penggantian nama
  </Card>

  <Card title="Peristiwa Activity Feed Claude Tag" icon="clock" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/activity-feed-events">
    Cari peristiwa yang dicatat oleh perubahan repositori
  </Card>
</CardGroup>
