---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-bundle-plugins
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 80ced5d00e12753f2bb966e2f08bc5ab13e075062a6e2eb9f4a53b959462240a
---

---
title: Kelola plugin Claude Tag Bundle
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-bundle-plugins
description: Baca, tambahkan, dan hapus plugin yang dimuat oleh Bundle, atau hentikan plugin agar tidak dimuat di Slack.
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

[Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles) memberi Claude alat di channel dan workspace Slack tempat Bundle tersebut dilampirkan. Bundle dapat memuat plugin ke dalam [sesi Claude](https://claude.com/docs/claude-tag/concepts/glossary#session), menambahkan [komponen plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#plugins-and-components) seperti skill, hook, dan server MCP. Kelola plugin Bundle dari sistem Anda sendiri agar Claude memiliki alur kerja setiap tim di Slack.

## Kapan menggunakan plugin Bundle

Gunakan plugin Bundle ketika Anda:

* Menyimpan daftar plugin yang harus dimuat Claude di Slack dalam kontrol versi
* Memberikan plugin kepada tim dari sebuah pipeline
* Perlu menghentikan plugin agar tidak dimuat di Slack

Untuk mengunggah plugin atau mengubah isinya, gunakan [Plugins API](https://platform.claude.com/docs/id/manage-claude/plugins-api).

## Sebelum Anda memulai

Selain [prasyarat Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api#prerequisites), Anda memerlukan hal berikut:

* **Kunci Admin API Enterprise:** Simpan di `ANTHROPIC_API_KEY`. Kunci ini memerlukan scope berikut:

  * `read:claude_tag`, untuk membaca plugin Bundle
  * `write:claude_tag`, untuk mengubahnya
  * `read:plugins`, untuk menemukan ID plugin organisasi Anda

* **ID Bundle:** [Temukan Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#list-bundles) untuk mendapatkan ID `capp_`-nya.

## Membaca plugin Bundle

Kirim ID Bundle untuk mendapatkan daftar pluginnya:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/plugins" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:plugins retrieve \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq
  ```

  ```python Python
  client = anthropic.Anthropic()

  result = client.beta.organization.claude_tag.bundles.plugins.retrieve(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  )

  for plugin_id in result.plugin_ids:
      print(plugin_id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const result = await client.beta.organization.claudeTag.bundles.plugins.retrieve(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  for (const pluginId of result.plugin_ids) {
    console.log(pluginId);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var result = await client.Beta.Organization.ClaudeTag.Bundles.Plugins.Retrieve(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  foreach (var pluginId in result.PluginIds)
  {
      Console.WriteLine(pluginId);
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  result, err := client.Beta.Organization.ClaudeTag.Bundles.Plugins.Get(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundlePluginGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for _, pluginID := range result.PluginIDs {
  	fmt.Println(pluginID)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var result = client.beta().organization().claudeTag().bundles().plugins()
      .retrieve("capp_011CZkZjLP1cWxj5EtMmdgbq");

  result.pluginIds().forEach(IO::println);
  ```

  ```php PHP
  $client = new Client();

  $result = $client->beta->organization->claudeTag->bundles->plugins->retrieve(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  foreach ($result->pluginIDs as $pluginID) {
      echo "{$pluginID}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  result = client.beta.organization.claude_tag.bundles.plugins.retrieve(bundle_id)

  puts result.plugin_ids
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  let client = Client::from_env()?;

  let result = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .plugins()
      .retrieve("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .await?;

  for plugin_id in result.plugin_ids {
      println!("{plugin_id}");
  }
  ```
</CodeGroup>

Respons JSON mencantumkan ID setiap plugin di `plugin_ids`:

```json Response
{
  "type": "bundle_plugins",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "plugin_ids": ["plugin_01Hq3vX8kZcN2mB7pR4tY9wL"]
}
```

Daftar tersebut dapat berisi [plugin yang tidak dimuat](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#plugin-reads), seperti plugin yang telah dihapus.

## Menemukan ID plugin

Untuk menambahkan plugin, Anda memerlukan ID-nya, yang diawali dengan `plugin_`. Tempat Anda menemukannya bergantung pada siapa yang memublikasikan plugin tersebut:

* **Organisasi Anda:** [Cantumkan plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#list-plugins) dengan Plugins API, difilter berdasarkan `owner_type=organization`, lalu ambil `id` setiap plugin.
* **Anthropic:** Plugins API tidak mencantumkan plugin ini. [Baca plugin](https://platform.claude.com/docs/id/manage-claude/claude-tag-bundle-plugins#read) dari Bundle yang seharusnya menjalankan plugin tersebut, lalu tambahkan plugin ke Bundle itu di claude.ai. Baca lagi untuk menemukan ID baru, yang juga berfungsi dengan Bundle lain.

API menolak menambahkan plugin yang tidak memenuhi [syarat untuk menambahkan plugin](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#plugins-you-can-add).

## Menambahkan atau menghapus plugin

Pembaruan menggantikan seluruh daftar plugin Bundle. Pembaruan juga memiliki efek berikut:

* **Plugin yang ditambahkan menjalankan kode:** Hook dan server MCP-nya berjalan di sesi yang menggunakan Bundle.
* **Pekerjaan dapat terganggu:** Pembaruan dapat mengakhiri sesi yang sedang berjalan di channel yang menggunakan Bundle dan memulai sesi baru sebagai gantinya.
* **Penghapusan bisa sulit dibatalkan:** API tidak dapat menambahkan kembali beberapa [plugin yang dihapus](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#removed-plugins), seperti plugin yang dibatasi untuk sekelompok anggota. [Organisasi dengan perubahan terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations) mungkin tidak dapat menambahkan kembali plugin apa pun.

<Warning>
  Pembaruan menghapus setiap plugin yang tidak Anda sertakan, termasuk plugin yang ditambahkan di claude.ai setelah Anda membaca daftar.
</Warning>

Kirim daftar lengkap dari pembacaan terbaru dengan ID yang ditambahkan atau dihilangkan. Anda dapat mengirim kembali entri yang tidak dimuat. Permintaan ini menambahkan plugin kedua ke daftar dari respons sebelumnya:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/plugins" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{
      "plugin_ids": [
        "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
        "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"
      ]
    }'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:plugins update \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --plugin-id plugin_01Hq3vX8kZcN2mB7pR4tY9wL \
    --plugin-id plugin_01Mr2wP7sU3aJ8vX5cY6nS9t
  ```

  ```python Python
  client = anthropic.Anthropic()

  result = client.beta.organization.claude_tag.bundles.plugins.update(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      plugin_ids=["plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"],
  )

  for plugin_id in result.plugin_ids:
      print(plugin_id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const result = await client.beta.organization.claudeTag.bundles.plugins.update(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    { plugin_ids: ["plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"] }
  );

  for (const pluginId of result.plugin_ids) {
    console.log(pluginId);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var result = await client.Beta.Organization.ClaudeTag.Bundles.Plugins.Update(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new() { PluginIds = ["plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"] }
  );

  foreach (var pluginId in result.PluginIds)
  {
      Console.WriteLine(pluginId);
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  result, err := client.Beta.Organization.ClaudeTag.Bundles.Plugins.Update(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundlePluginUpdateParams{
  		// Untuk mengosongkan daftar, gunakan []string{}. Slice nil diabaikan sehingga tidak mengubah apa pun.
  		PluginIDs: []string{"plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for _, pluginID := range result.PluginIDs {
  	fmt.Println(pluginID)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.plugins.PluginUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = PluginUpdateParams.builder()
          .pluginIds(List.of("plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"))
          .build();
      var result = client.beta().organization().claudeTag().bundles().plugins()
          .update("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      result.pluginIds().forEach(IO::println);
  }
  ```

  ```php PHP
  $client = new Client();

  $result = $client->beta->organization->claudeTag->bundles->plugins->update(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      pluginIDs: ['plugin_01Hq3vX8kZcN2mB7pR4tY9wL', 'plugin_01Mr2wP7sU3aJ8vX5cY6nS9t'],
  );

  foreach ($result->pluginIDs as $pluginID) {
      echo "{$pluginID}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  result = client.beta.organization.claude_tag.bundles.plugins.update(
    bundle_id,
    plugin_ids: ["plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"]
  )

  puts result.plugin_ids
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = PluginUpdateParams::new("capp_011CZkZjLP1cWxj5EtMmdgbq").plugin_ids([
      "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
      "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t",
  ]);
  let result = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .plugins()
      .update(params)
      .await?;

  for plugin_id in result.plugin_ids {
      println!("{plugin_id}");
  }
  ```
</CodeGroup>

Respons berisi daftar baru:

```json Response
{
  "type": "bundle_plugins",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "plugin_ids": ["plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"]
}
```

Daftar kosong menghapus semua plugin, dan [aturan untuk pembaruan plugin](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#plugin-updates) menunjukkan cara mengirimkannya.

Jika permintaan gagal, temukan solusinya di [pemecahan masalah Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting).

## Menghentikan plugin agar tidak dimuat

Plugin dalam Bundle dapat tetap dimuat meskipun [pengaturan instalasinya](https://platform.claude.com/docs/id/manage-claude/plugins-api#installation-settings) membuatnya `not_available` atau membatasinya untuk sekelompok anggota.

Langkah-langkah ini menghapus plugin dari semua tempat plugin tersebut ditambahkan, meskipun sesi yang sudah berjalan mungkin tetap memuatnya:

1. Hapus plugin dari daftar apa pun yang dikirim pipeline Anda, agar tidak ditambahkan kembali.

2. [Cantumkan Bundle Anda](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#list-bundles) dan baca plugin masing-masing. Catat Bundle mana yang berisi plugin tersebut.

3. [Hapus plugin](https://platform.claude.com/docs/id/manage-claude/claude-tag-bundle-plugins#replace) dari setiap Bundle tersebut.

4. Jika API menolak salah satu [Bundle yang tidak dapat diubahnya](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-ai-only), hapus plugin dari Bundle itu di claude.ai.

5. Di claude.ai, hapus plugin dari [tempat lain di mana plugin dilampirkan](https://claude.com/docs/claude-tag/admins/add-connections#attach-plugins), yang dapat terlewat oleh langkah 2. Tempat-tempat tersebut mencakup:

   * Seluruh Slack
   * Workspace Slack
   * Channel Slack tempat admin atau anggota menambahkannya

## Pertimbangan

Antisipasi hal-hal berikut:

* **Kunci dapat menambahkan kode ke sesi:** Scope `write:claude_tag` saja sudah cukup untuk menambahkan plugin, jadi batasi siapa yang memegang kunci semacam itu.
* **Beberapa organisasi tidak dapat menambahkan plugin:** [Organisasi dengan perubahan terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations) mencakup organisasi yang menyimpan data di luar AS.

## Referensi

<CardGroup cols={2}>
  <Card title="Endpoint plugin Bundle" icon="code-brackets" href="https://platform.claude.com/docs/id/api/beta/organization/claude_tag/bundles/plugins">
    Dapatkan dan perbarui plugin Bundle
  </Card>

  <Card title="Aturan dan batasan Claude Tag Bundle" icon="stack" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits">
    Cari plugin mana yang dapat Anda tambahkan, aturan entri, dan batasan
  </Card>

  <Card title="Peristiwa Activity Feed Claude Tag" icon="clock" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/activity-feed-events">
    Cari peristiwa yang dicatat oleh perubahan plugin
  </Card>
</CardGroup>
