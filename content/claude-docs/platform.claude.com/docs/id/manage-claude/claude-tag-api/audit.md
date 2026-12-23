---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/audit
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 39281cc70fe40e4727ccdfddd873017dcf4402ac452b5ab87aedff8193ee2ce6
---

---
title: Audit pengaturan Claude Tag
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/audit
description: Lihat pengaturan mana yang berlaku di setiap channel, dari mana asal masing-masing pengaturan, dan di mana Bundle dilampirkan.
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

Pengaturan sebuah channel dapat berasal dari channel itu sendiri, workspace-nya, atau default Slack Anda (nilai yang berlaku di seluruh organisasi yang ditetapkan di claude.ai). [Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api) menggabungkan tingkat-tingkat tersebut dan menyebutkan asal setiap nilai, sehingga Anda dapat memeriksa bahwa Claude mengikuti kebijakan Anda. API ini juga menunjukkan di mana setiap [Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles), yaitu sekumpulan akses bernama seperti konektor dan repositori, dilampirkan.

## Kapan melakukan audit pengaturan Claude Tag

Lakukan audit pengaturan Claude Tag ketika Anda:

* Tidak dapat mengetahui mengapa Claude berperilaku seperti itu di satu channel
* Perlu mengetahui di mana akses ke sistem sensitif dilampirkan
* Harus melaporkan bagaimana Claude dikonfigurasi di setiap channel

Untuk memeriksa channel terhadap konfigurasi yang Anda simpan, [sinkronkan pengaturan dari version control](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/settings#sync). Untuk mengetahui siapa yang mengubah sebuah pengaturan, gunakan [peristiwa Activity Feed Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/activity-feed-events).

## Membaca apa yang berlaku di sebuah channel

Baca sebuah channel dengan `include_inherited` (java, php: `includeInherited`; csharp, go: `IncludeInherited`) diatur ke `true` untuk mendapatkan pengaturan yang berlaku di dalamnya.

Contoh-contoh ini memerlukan kunci Admin API Enterprise dari [prasyarat Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api#prerequisites) di `ANTHROPIC_API_KEY`. Sebuah audit hanya memerlukan scope `read:claude_tag`.

Dapatkan ID `slch_` channel dari [pencarian berdasarkan ID Slack](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#lookups). Dalam Enterprise Grid, coba juga ID Grid tersebut. Jika tidak ada yang ditemukan, [baca workspace](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#workspace-object) dengan nilai yang diwarisi sebagai gantinya. Permintaan ini membaca sebuah channel:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels/slch_011CZkZmRt4vNq8sHbYw2KdX?include_inherited=true" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:slack-channels retrieve \
    --id slch_011CZkZmRt4vNq8sHbYw2KdX \
    --include-inherited
  ```

  ```python Python
  client = anthropic.Anthropic()

  channel = client.beta.organization.claude_tag.slack_channels.retrieve(
      "slch_011CZkZmRt4vNq8sHbYw2KdX",
      include_inherited=True,
  )

  print(channel.settings.instructions)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const channel = await client.beta.organization.claudeTag.slackChannels.retrieve(
    "slch_011CZkZmRt4vNq8sHbYw2KdX",
    { include_inherited: true }
  );

  console.log(channel.settings.instructions);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var channel = await client.Beta.Organization.ClaudeTag.SlackChannels.Retrieve(
      "slch_011CZkZmRt4vNq8sHbYw2KdX",
      new() { IncludeInherited = true }
  );

  Console.WriteLine(channel.Settings.Instructions);
  ```

  ```go Go
  client := anthropic.NewClient()

  channel, err := client.Beta.Organization.ClaudeTag.SlackChannels.Get(
  	context.Background(),
  	"slch_011CZkZmRt4vNq8sHbYw2KdX",
  	anthropic.BetaOrganizationClaudeTagSlackChannelGetParams{
  		IncludeInherited: anthropic.Bool(true),
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(channel.Settings.Instructions)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.slackchannels.SlackChannelRetrieveParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = SlackChannelRetrieveParams.builder()
          .includeInherited(true)
          .build();
      var channel = client.beta().organization().claudeTag().slackChannels()
          .retrieve("slch_011CZkZmRt4vNq8sHbYw2KdX", params);

      IO.println(channel.settings().instructions().orElse(null));
  }
  ```

  ```php PHP
  $client = new Client();

  $channel = $client->beta->organization->claudeTag->slackChannels->retrieve(
      id: 'slch_011CZkZmRt4vNq8sHbYw2KdX',
      includeInherited: true,
  );

  echo "{$channel->settings->instructions}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  channel_id = "slch_011CZkZmRt4vNq8sHbYw2KdX"
  channel = client.beta.organization.claude_tag.slack_channels.retrieve(channel_id, include_inherited: true)

  puts channel.settings.instructions
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  let client = Client::from_env()?;

  let params =
      SlackChannelRetrieveParams::new("slch_011CZkZmRt4vNq8sHbYw2KdX").include_inherited(true);
  let channel = client
      .beta()
      .organization()
      .claude_tag()
      .slack_channels()
      .retrieve(params)
      .await?;

  println!(
      "{}",
      channel.settings.instructions.as_deref().unwrap_or("none")
  );
  ```
</CodeGroup>

Dalam respons ini, default Slack menetapkan instruksi, workspace menonaktifkan Claude, dan channel menetapkan sebuah model:

```json Response
{
  "type": "slack_channel",
  "id": "slch_011CZkZmRt4vNq8sHbYw2KdX",
  "slack": {
    "workspace_id": "T01ABCD2EFG",
    "channel_id": "C05HJKL6MNP"
  },
  "settings": {
    "enabled": false,
    "instructions": "Be brief.",
    "model": "claude-opus-5-6",
    "environment_id": null,
    "guest_policy": { "type": "restrict" },
    "reply_mode": null
  },
  "sources": {
    "enabled": {
      "type": "slack_workspace",
      "slack_workspace_id": "slws_011CZkZnWa7xPc3uJfZe5LgT"
    },
    "instructions": [{ "type": "slack_default" }],
    "model": {
      "type": "slack_channel",
      "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX"
    },
    "environment_id": { "type": "default" },
    "guest_policy": { "type": "default" },
    "reply_mode": { "type": "default" }
  },
  "created_at": "2026-10-19T16:20:05Z",
  "updated_at": "2026-10-19T16:24:38Z"
}
```

Untuk membedakan nilai milik channel sendiri dari nilai yang diwarisi, periksa [tipe sumber](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#source-types)-nya di `sources`. Tipe `slack_default` berarti default Slack Anda, dan `default` berarti nilai bawaan, karena tidak ada tingkat yang menetapkannya. Instruksi menggabungkan teks dari setiap tingkat, sehingga sumbernya berupa daftar.

Tidak ada endpoint yang mencantumkan Bundle dari satu channel atau workspace, jadi [lihat juga di mana sebuah Bundle dilampirkan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/audit#bundle-attachments).

## Melihat di mana sebuah Bundle dilampirkan

Target sebuah Bundle adalah lampirannya ke channel dan workspace. Untuk mencantumkannya, kirim ID yang Anda dapatkan saat Anda [menemukan sebuah Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#list-bundles):

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/targets" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:targets list \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq
  ```

  ```python Python
  client = anthropic.Anthropic()

  targets = client.beta.organization.claude_tag.bundles.targets.list(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  )

  # Otomatis mengambil halaman berikutnya sesuai kebutuhan.
  for target in targets:
      print(f"{target.id}: {target.type}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const targets = await client.beta.organization.claudeTag.bundles.targets.list(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  for await (const target of targets) {
    console.log(`${target.id}: ${target.type}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.Organization.ClaudeTag.Bundles.Targets.List(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  await foreach (var target in page.Paginate())
  {
      Console.WriteLine($"{target.ID}: {target.Type.Raw()}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  targets := client.Beta.Organization.ClaudeTag.Bundles.Targets.ListAutoPaging(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleTargetListParams{},
  )

  for targets.Next() {
  	target := targets.Current()
  	fmt.Printf("%s: %s\n", target.ID, target.Type)
  }
  if err := targets.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var targets = client.beta().organization().claudeTag().bundles().targets()
      .list("capp_011CZkZjLP1cWxj5EtMmdgbq");

  for (var target : targets.autoPager()) {
      IO.println(target.id() + ": " + target.type().asString());
  }
  ```

  ```php PHP
  $client = new Client();

  $targets = $client->beta->organization->claudeTag->bundles->targets->list(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  foreach ($targets->pagingEachItem() as $target) {
      echo "{$target->id}: {$target->type}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  page = client.beta.organization.claude_tag.bundles.targets.list(bundle_id)

  page.auto_paging_each do |target|
    puts "#{target.id}: #{target.type}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let mut targets = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .targets()
      .list("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .auto_pager();

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  while let Some(target) = targets.try_next().await? {
      println!("{}: {}", target.id().unwrap_or("none"), target.kind());
  }
  ```
</CodeGroup>

Dalam respons, target workspace juga mencakup channel-channel di workspace tersebut:

```json Response
{
  "data": [
    {
      "type": "slack_channel",
      "id": "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
      "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX",
      "created_at": "2026-10-19T16:21:44Z"
    },
    {
      "type": "slack_workspace",
      "id": "btgt_011CZkZuMc3dVk7xQpGw9StZ1CZkZxRe6gTk9uNyVs4adJ",
      "slack_workspace_id": "slws_011CZkZnWa7xPc3uJfZe5LgT",
      "created_at": "2026-09-12T08:17:02Z"
    }
  ],
  "next_page": null
}
```

[Daftar ini menggunakan paginasi](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#pagination). Target tidak menunjukkan [seluruh akses Claude](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/audit#considerations).

## Mengaudit setiap channel

Untuk memeriksa organisasi Anda terhadap kebijakan Anda, ikuti langkah-langkah berikut dan baca [setiap halaman dari setiap daftar](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#pagination):

1. Panggil [Daftar Workspace Slack](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_workspaces/list) dengan `include_inherited` (java, php: `includeInherited`; csharp, go: `IncludeInherited`) diatur ke `true`.
2. Untuk setiap workspace, panggil [Daftar Channel Slack](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_channels/list) dengan cara yang sama. Kirim ID milik Slack sendiri untuk workspace tersebut dari `slack.workspace_id` (java: `slack.workspaceId`; php: `slack.workspaceID`; csharp, go: `Slack.WorkspaceID`)-nya, bukan ID `slws_`-nya.
3. Jika organisasi Anda menghubungkan Slack Enterprise Grid, cantumkan juga [channel yang disimpan dengan ID Grid](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#grid-channels).
4. Panggil [Daftar Bundle](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/bundles/list) dan cantumkan target setiap Bundle.
5. Cocokkan ID `slch_` setiap target dengan sebuah channel, atau ID `slws_`-nya dengan sebuah workspace beserta channel-channel di workspace tersebut.
6. Periksa claude.ai untuk [akses dan channel yang tidak dicantumkan dalam daftar](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/audit#considerations).
7. Tandai pengaturan dan akses yang dilarang oleh kebijakan Anda. Misalnya, tandai channel yang tidak disetujui tempat Claude aktif atau [kebijakan tamu](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#guest-policy) bernilai `allow`.

Jika ada permintaan yang gagal, temukan perbaikannya di [pemecahan masalah Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting).

## Pertimbangan

Audit melalui Claude Tag API memiliki celah-celah berikut:

* **Target hanya menunjukkan channel dan workspace:** Periksa claude.ai untuk Bundle yang dilampirkan ke hal lain, seperti default Slack Anda atau [aturan yang mencakup banyak channel](https://claude.com/docs/claude-tag/admins/attach-to-scope#attach-a-bundle-to-channels-by-name).
* **Beberapa Bundle tidak dicantumkan:** API tidak menyertakan [Bundle yang dikelola Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-tag-managed), seperti Bundle yang dibuatnya untuk sebuah channel.
* **Beberapa channel tidak dicantumkan:** Daftar hanya memuat [channel yang sudah disiapkan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#set-up-and-ownership). Channel lainnya tidak menyimpan pengaturan apa pun, sehingga mengikuti workspace-nya.
* **Beberapa workspace Grid tidak dicantumkan:** Periksa claude.ai untuk workspace yang [belum disiapkan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#grid-workspaces-not-set-up).
* **Channel bersama dapat berbeda:** Dalam [channel yang dibagikan lintas workspace Grid](https://claude.com/docs/claude-tag/admins/restrict-access#channels-shared-across-workspaces-in-your-enterprise-grid), Claude mungkin hanya menggunakan default Slack Anda, apa pun yang dikembalikan oleh API. Claude juga dapat aktif karena diaktifkan untuk [channel yang sama di bawah workspace lain](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#grid-inheritance). Membagikan channel dengan workspace lain juga [mengubah Bundle mana yang berlaku di sana](https://claude.com/docs/claude-tag/admins/attach-to-scope#attach-to-a-channel).

## Referensi

<CardGroup cols={2}>
  <Card title="Endpoint Claude Tag" icon="code-brackets" href="https://platform.claude.com/docs/id/api/beta/organization/claude_tag">
    Cari parameter dan respons setiap endpoint
  </Card>

  <Card title="Nilai pengaturan dan pewarisan Claude Tag" icon="sliders" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values">
    Cari nilai, batas, dan aturan pewarisan setiap pengaturan
  </Card>

  <Card title="Aturan channel dan workspace Claude Tag" icon="book" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules">
    Cari aturan penyiapan, penghapusan, dan Enterprise Grid
  </Card>

  <Card title="Aturan dan batasan Claude Tag API" icon="list" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits">
    Cari scope, ID, paginasi, dan batas laju
  </Card>
</CardGroup>
