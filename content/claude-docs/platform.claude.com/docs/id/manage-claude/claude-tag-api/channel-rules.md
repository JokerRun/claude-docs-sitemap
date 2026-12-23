---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: c21d59bf51e515b25a8b5b692251d9179052530c0ad6e1cf62563b3177975f65
---

---
title: Aturan channel dan workspace Claude Tag
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules
description: "Aturan untuk channel dan workspace Slack di Claude Tag API: penyiapan, pencarian, objek, perubahan ID, penghapusan channel, Enterprise Grid, dan pesan langsung grup."
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

## Penyiapan dan kepemilikan

Sebuah channel atau workspace dianggap telah disiapkan ketika Claude Tag menyimpan catatan pengaturan untuknya. Hanya setelah itu channel atau workspace tersebut memiliki ID di [Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api) dan muncul dalam daftar API. Slack, bukan API ini, yang menyimpan daftar lengkap channel sebuah workspace.

Seorang pemilik organisasi menghubungkan workspace Slack ke organisasi Anda di claude.ai. Selama koneksi tersebut aktif, organisasi Anda memiliki workspace tersebut beserta channel-channelnya. Channel atau workspace yang tidak Anda miliki mengembalikan `404` yang sama seperti yang tidak ada.

### Penyiapan workspace

Sebuah workspace disiapkan ketika seorang pemilik menghubungkannya. Ketika seorang pemilik menghubungkan sebuah [Enterprise Grid](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#enterprise-grid), hingga 200 workspace-nya disiapkan tidak lama setelahnya.

Salah satu dari hal berikut akan menyiapkan workspace yang Anda miliki tetapi belum disiapkan:

* Penggunaan pertama Claude di dalamnya
* Permintaan [Siapkan Channel Slack](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_channels/create) pertama Anda untuk sebuah channel di dalamnya

Tidak ada endpoint lain yang menyiapkan workspace, dan tidak ada endpoint yang menghapusnya.

### Penyiapan channel

Sebuah channel disiapkan dengan salah satu cara berikut:

* Seseorang menyiapkannya di claude.ai.
* Claude pertama kali digunakan di dalamnya, yang biasanya terjadi ketika seseorang menambahkan Claude ke channel di Slack.
* Anda memanggil Siapkan Channel Slack, yang memerlukan ID workspace dan ID channel milik Slack sendiri.

Untuk channel yang sudah disiapkan, permintaan tersebut mengembalikan channel dan menerapkan pengaturan apa pun yang Anda kirim, sementara pengaturan lainnya tidak berubah. Permintaan ini mengembalikan `200`, sama seperti penyiapan baru.

## Pencarian berdasarkan ID Slack

Untuk menemukan ID sebuah channel atau workspace di API ini, filter sebuah daftar berdasarkan ID milik Slack sendiri:

| Permintaan | Parameter kueri |
| ----- | ----- |
| [Daftar Workspace Slack](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_workspaces/list) | `slack_workspace_id` (java: `slackWorkspaceId`; php: `slackWorkspaceID`; csharp, go: `SlackWorkspaceID`) |
| [Daftar Channel Slack](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_channels/list) | `slack_workspace_id` (java: `slackWorkspaceId`; php: `slackWorkspaceID`; csharp, go: `SlackWorkspaceID`) (wajib) dan `slack_channel_id` (java: `slackChannelId`; php: `slackChannelID`; csharp, go: `SlackChannelID`) |

Dengan setiap parameter yang tercantum, kedua permintaan tersebut memberikan salah satu hasil berikut:

* **Satu item:** Channel atau workspace tersebut telah disiapkan.
* **Daftar kosong:** Channel atau workspace tersebut belum disiapkan dengan ID tersebut. Channel yang dibagikan dengan seluruh Grid mungkin [disimpan dengan ID Grid](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#grid-channels).
* **Error `404`:** Workspace tersebut bukan milik Anda atau merupakan salah satu [workspace Grid yang belum disiapkan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#grid-workspaces-not-set-up).

## Objek channel

Objek channel menyimpan ID-nya, [pengaturan beserta sumbernya](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#stored-and-inherited), serta kapan channel tersebut disiapkan dan terakhir diubah. Dalam JSON-nya, `type` bernilai `slack_channel`, dan `slack` menyimpan `workspace_id` dan `channel_id` milik Slack sendiri.

(See `beta_claude_tag_slack_channel` on `beta/organization/claude_tag/slack_channels` in [the API reference](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_channels#beta_claude_tag_slack_channel).)

[Ambil Channel Slack](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_channels/retrieve) menerima ID `slch_` dari hasil pencarian. Tanpa `include_inherited` (java, php: `includeInherited`; csharp, go: `IncludeInherited`), permintaan ini mengembalikan nilai yang tersimpan, sehingga pengaturan yang diwarisi bernilai `null` dalam JSON. Untuk mengetahui apakah Claude aktif, [baca apa yang berlaku di sebuah channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/audit#read-what-applies).

Permintaan ini membaca nilai tersimpan sebuah channel dengan [kunci Admin API Enterprise](https://platform.claude.com/docs/id/manage-claude/claude-tag-api#prerequisites) di `ANTHROPIC_API_KEY`:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels/slch_011CZkZmRt4vNq8sHbYw2KdX" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:slack-channels retrieve \
    --id slch_011CZkZmRt4vNq8sHbYw2KdX
  ```

  ```python Python
  client = anthropic.Anthropic()

  channel = client.beta.organization.claude_tag.slack_channels.retrieve(
      "slch_011CZkZmRt4vNq8sHbYw2KdX"
  )

  print(channel.settings.enabled)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const channel = await client.beta.organization.claudeTag.slackChannels.retrieve(
    "slch_011CZkZmRt4vNq8sHbYw2KdX"
  );

  console.log(channel.settings.enabled);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var channel = await client.Beta.Organization.ClaudeTag.SlackChannels.Retrieve(
      "slch_011CZkZmRt4vNq8sHbYw2KdX"
  );

  Console.WriteLine(channel.Settings.Enabled);
  ```

  ```go Go
  client := anthropic.NewClient()

  channel, err := client.Beta.Organization.ClaudeTag.SlackChannels.Get(
  	context.Background(),
  	"slch_011CZkZmRt4vNq8sHbYw2KdX",
  	anthropic.BetaOrganizationClaudeTagSlackChannelGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(channel.Settings.Enabled)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var channel = client.beta().organization().claudeTag().slackChannels()
      .retrieve("slch_011CZkZmRt4vNq8sHbYw2KdX");

  IO.println(channel.settings().enabled().orElse(null));
  ```

  ```php PHP
  $client = new Client();

  $channel = $client->beta->organization->claudeTag->slackChannels->retrieve(
      id: 'slch_011CZkZmRt4vNq8sHbYw2KdX',
  );

  echo json_encode($channel->settings->enabled) . "\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  channel_id = "slch_011CZkZmRt4vNq8sHbYw2KdX"
  channel = client.beta.organization.claude_tag.slack_channels.retrieve(channel_id)

  puts channel.settings.enabled
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  let client = Client::from_env()?;

  let channel = client
      .beta()
      .organization()
      .claude_tag()
      .slack_channels()
      .retrieve("slch_011CZkZmRt4vNq8sHbYw2KdX")
      .await?;

  match channel.settings.enabled {
      Some(enabled) => println!("{enabled}"),
      None => println!("not set"),
  }
  ```
</CodeGroup>

### Kapan `updated_at` berubah

`updated_at` (java, php: `updatedAt`; csharp, go: `UpdatedAt`) sebuah channel berubah ketika sebuah pengaturan diubah melalui API ini, di claude.ai, atau di Slack. Nilai ini juga dapat berubah karena perubahan yang tidak ditampilkan dalam respons apa pun. Anggap nilai yang lebih baru sebagai alasan untuk membaca channel tersebut lagi, bukan sebagai bukti bahwa sebuah pengaturan telah berubah.

Dua perubahan dapat membuatnya tidak berubah:

* **Lampiran Bundle:** Melampirkan atau melepas sebuah [Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles) tidak mengubahnya dengan sendirinya. Untuk melacak lampiran, [lihat di mana sebuah Bundle dilampirkan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/audit#bundle-attachments).
* **Mode balasan:** Nilai ini mungkin tidak berubah ketika seseorang mengubah [mode balasan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#reply-mode) sebuah channel yang dibagikan di seluruh workspace sebuah Enterprise Grid.

## Objek workspace

Objek workspace memiliki field yang sama dengan objek channel. Dalam JSON-nya, `type` bernilai `slack_workspace`, dan `slack` hanya menyimpan `workspace_id`.

(See `beta_claude_tag_slack_workspace` on `beta/organization/claude_tag/slack_workspaces` in [the API reference](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_workspaces#beta_claude_tag_slack_workspace).)

[Ambil Workspace Slack](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_workspaces/retrieve) menerima ID `slws_` dari hasil pencarian:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/slack_workspaces/slws_011CZkZnWa7xPc3uJfZe5LgT" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:slack-workspaces retrieve \
    --id slws_011CZkZnWa7xPc3uJfZe5LgT
  ```

  ```python Python
  client = anthropic.Anthropic()

  workspace = client.beta.organization.claude_tag.slack_workspaces.retrieve(
      "slws_011CZkZnWa7xPc3uJfZe5LgT"
  )

  print(workspace.settings.instructions)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const workspace = await client.beta.organization.claudeTag.slackWorkspaces.retrieve(
    "slws_011CZkZnWa7xPc3uJfZe5LgT"
  );

  console.log(workspace.settings.instructions);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var workspace = await client.Beta.Organization.ClaudeTag.SlackWorkspaces.Retrieve(
      "slws_011CZkZnWa7xPc3uJfZe5LgT"
  );

  Console.WriteLine(workspace.Settings.Instructions);
  ```

  ```go Go
  client := anthropic.NewClient()

  workspace, err := client.Beta.Organization.ClaudeTag.SlackWorkspaces.Get(
  	context.Background(),
  	"slws_011CZkZnWa7xPc3uJfZe5LgT",
  	anthropic.BetaOrganizationClaudeTagSlackWorkspaceGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(workspace.Settings.Instructions)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var workspace = client.beta().organization().claudeTag().slackWorkspaces()
      .retrieve("slws_011CZkZnWa7xPc3uJfZe5LgT");

  IO.println(workspace.settings().instructions().orElse(null));
  ```

  ```php PHP
  $client = new Client();

  $workspace = $client->beta->organization->claudeTag->slackWorkspaces->retrieve(
      id: 'slws_011CZkZnWa7xPc3uJfZe5LgT',
  );

  echo "{$workspace->settings->instructions}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  workspace_id = "slws_011CZkZnWa7xPc3uJfZe5LgT"
  workspace = client.beta.organization.claude_tag.slack_workspaces.retrieve(workspace_id)

  puts workspace.settings.instructions
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let workspace = client
      .beta()
      .organization()
      .claude_tag()
      .slack_workspaces()
      .retrieve("slws_011CZkZnWa7xPc3uJfZe5LgT")
      .await?;

  println!(
      "{}",
      workspace.settings.instructions.as_deref().unwrap_or("none")
  );
  ```
</CodeGroup>

## Ketika sebuah ID berubah

Hanya dua peristiwa yang mengubah ID `slch_` atau `slws_`, dan ID lama kemudian mengembalikan `404`:

* **Penghapusan:** Channel atau workspace tersebut dihapus dan disiapkan kembali.
* **Penggantian:** Seseorang menyiapkan kembali sebuah channel di claude.ai saat [mode hanya-baca](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode) nonaktif, yang dapat menggantikan catatannya.

Hanya channel yang memenuhi kedua kondisi berikut yang dapat digantikan:

* **Disiapkan tanpa pengaturan:** Misalnya, channel tersebut disiapkan melalui penggunaan pertama Claude, dengan menambahkan Claude di Slack, atau melalui permintaan tanpa pengaturan.
* **Tidak ada yang disimpan sejak itu:** Sejak itu tidak ada seorang pun yang menyimpan pengaturan padanya atau melampirkan Bundle padanya. Model awal sebuah [channel kode](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#code-channels) tidak dihitung sebagai tersimpan. Begitu pula mode balasan yang dipilih seseorang di Slack, meskipun sebuah pembacaan mengembalikannya.

Gunakan ID milik Slack sendiri sebagai kunci catatan Anda agar Anda dapat mencari sebuah channel lagi. Untuk memeriksa ID lama, lihat [ID channel atau workspace yang tersimpan mengembalikan `404`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#stored-id-404) di pemecahan masalah Claude Tag API.

## Aturan penghapusan channel

Permintaan untuk [menghapus sebuah channel dari Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/remove-a-channel) biasanya memerlukan Claude dalam keadaan nonaktif. Organisasi dengan [konfigurasi kepatuhan terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#compliance-configuration-restricted), seperti zero data retention, tidak dapat menonaktifkan Claude melalui API. Permintaannya menghapus channel bahkan saat Claude aktif.

Sebuah permintaan tidak menghapus apa pun dalam kasus-kasus berikut:

| Kasus | Hasil | Yang harus dilakukan |
| ----- | ----- | ----- |
| Channel tersebut adalah [pesan langsung grup](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#group-direct-messages). | `400` tanpa `error_code` | Lewati saja. |
| Channel tersebut memiliki pengaturan tertentu yang dikelola oleh pemilik organisasi di claude.ai, seperti [runner pool terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#restricted-pools). | `400` tanpa `error_code` | Minta pemilik organisasi untuk menghapus channel tersebut di claude.ai. |
| Claude aktif berdasarkan pengaturan channel itu sendiri atau pengaturan yang diwarisi. | `400` dengan `slack_channel_enabled` | Nonaktifkan Claude pada channel itu sendiri, bukan pada workspace-nya. |
| API tidak dapat membaca pengaturan yang diperlukan untuk memeriksa apakah Claude aktif. | `503` | Kirim permintaan tersebut lagi. |

Kedua kasus `400` tanpa `error_code` berlaku untuk setiap organisasi, baik Claude aktif maupun nonaktif.

Plugin, skill, dan pengelola channel milik sebuah channel tidak menghentikan penghapusan. Lihat [apa yang dihapus oleh penghapusan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/remove-a-channel#after-removal).

### Reset channel

Untuk mereset sebuah channel tetapi tetap mempertahankan sesi dan memorinya, [kosongkan setiap pengaturan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/settings#clear-a-setting) kecuali [mode balasan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#reply-mode), yang tidak dapat Anda kosongkan. Jika permintaan mengembalikan `runner_pool_restricted`, kirim ulang tanpa pengaturan environment. Setelah reset, channel tersebut mewarisi status aktif atau tidaknya Claude. Untuk juga menghapus lampiran Bundle miliknya sendiri, [lepas setiap Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#detach).

## Enterprise Grid

Sebuah Slack Enterprise Grid mengelompokkan beberapa workspace di bawah satu perusahaan. Grid itu sendiri bukan sumber daya API ini dan tidak memiliki ID di dalamnya.

Selama organisasi Anda memiliki koneksi aktif ke sebuah Grid, organisasi Anda juga memiliki setiap workspace di Grid tersebut yang belum dihubungkan oleh organisasi lain. Setelah workspace semacam itu disiapkan, API memperlakukannya seperti workspace lainnya.

### Workspace yang belum disiapkan

Hingga disiapkan, workspace yang Anda miliki hanya melalui sebuah Grid mengembalikan `404` ketika Anda:

* Memfilter Daftar Workspace Slack berdasarkan [ID milik Slack sendiri](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#ids) untuk workspace tersebut
* Menampilkan daftar channel-channelnya
* Mencari channel di dalamnya yang belum disiapkan

Anda tetap dapat menyiapkan sebuah channel di workspace tersebut. Melakukannya juga akan menyiapkan workspace tersebut tanpa pengaturan.

### Channel yang disimpan dengan ID Grid

Channel yang dibagikan dengan seluruh Grid dapat disimpan dengan ID Slack milik Grid itu sendiri, bukan ID workspace. ID sebuah Grid adalah [ID org Slack](https://slack.com/help/articles/221769328-Locate-your-Slack-URL-or-ID) miliknya, yang diawali dengan `E`. ID tersebut merupakan `slack.workspace_id` (java: `slack.workspaceId`; php: `slack.workspaceID`; csharp, go: `Slack.WorkspaceID`) dari channel semacam itu. Untuk mendapatkan channel-channel tersebut, panggil [Daftar Channel Slack](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_channels/list) dengan ID Grid sebagai `slack_workspace_id` (java: `slackWorkspaceId`; php: `slackWorkspaceID`; csharp, go: `SlackWorkspaceID`).

### Pengaturan yang disimpan pada Grid

Channel yang disimpan dengan ID Grid mewarisi pengaturan apa pun yang disimpan pemilik pada Grid itu sendiri. [Sumber sebuah pengaturan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#sources) menyebutnya sebagai `slack_workspace`, tetapi Ambil Workspace Slack mengembalikan `404` untuk ID sumber tersebut. Periksa pengaturan tersebut di claude.ai.

## Pesan langsung grup

ID Slack sebuah pesan langsung grup memiliki bentuk yang sama dengan ID channel. Penggunaan Claude di dalamnya menyiapkannya seperti sebuah channel: pesan langsung grup tersebut memiliki ID, tercantum dalam daftar, dan dapat dibaca. Tidak ada field yang menandainya sebagai pesan langsung grup, tetapi pesan error dari perubahan yang ditolak menandainya.

| Permintaan | Hasil |
| ----- | ----- |
| Mengirim permintaan penyiapan untuk yang belum disiapkan | `400` |
| Mengirim permintaan penyiapan tanpa objek pengaturan untuk yang sudah disiapkan | `200`, sama seperti pembacaan |
| Mengirim pengaturan dalam permintaan penyiapan atau pembaruan | `400` |
| Melampirkan Bundle | `400` |
| Melepas Bundle yang dilampirkan oleh seseorang | Diizinkan |
| Menghapusnya | `400` |
