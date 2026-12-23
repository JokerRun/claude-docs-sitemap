---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/settings
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: deca9e03f92eb73e57b00ed3aefb93c109cd44d321cd35d34a2a5c7274684140
---

---
title: Mengubah pengaturan Claude Tag
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/settings
description: Ubah atau kosongkan pengaturan Claude Tag pada channel dan workspace Slack, aktifkan Claude hanya di channel yang disetujui, dan sinkronkan pengaturan dari version control.
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

Pengaturan Claude Tag mengontrol apakah Claude aktif di Slack dan bagaimana perilakunya, seperti instruksi dan modelnya. Ubah pengaturan tersebut dengan [Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api) untuk menyesuaikan Claude dengan setiap tim tanpa mengedit setiap channel di claude.ai.

## Kapan menyesuaikan pengaturan Claude Tag

Sesuaikan pengaturan Claude Tag ketika Anda:

* Perlu mengaktifkan atau menonaktifkan Claude di satu channel
* Menginginkan perilaku yang sama di seluruh channel dalam sebuah workspace
* Harus menyetujui setiap channel sebelum Claude menjawab di sana
* Menyimpan konfigurasi Slack Anda di sebuah repositori

Secara default, sebuah channel [mewarisi pengaturannya](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#inheritance) dari workspace-nya dan default Slack organisasi Anda, yang ditetapkan oleh pemilik organisasi di claude.ai. Biarkan sebuah pengaturan apa adanya ketika channel seharusnya mengikuti workspace-nya dan default Slack tersebut.

Jika Anda sudah menggunakan Terraform, [kelola Claude Tag dengan Terraform](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform) sebagai gantinya.

## Mengubah pengaturan channel

Temukan ID `slch_` channel dan kirimkan hanya pengaturan yang ingin diubah. Contoh-contoh ini memerlukan kunci Admin API Enterprise dari [prasyarat Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api#prerequisites) di `ANTHROPIC_API_KEY`.

<Steps>
  <Step title="Temukan channel">
    Tampilkan daftar channel, difilter berdasarkan ID Slack sendiri untuk workspace dan channel:

    <CodeGroup>
      ```bash cURL
      curl "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels?slack_workspace_id=T01ABCD2EFG&slack_channel_id=C05HJKL6MNP" \
        -H "x-api-key: $ANTHROPIC_API_KEY" \
        -H "anthropic-version: 2026-10-21" \
        -H "anthropic-beta: experimental-claude-tag-2026-10-21"
      ```

      ```bash CLI
      ant beta:organization:claude-tag:slack-channels list \
        --slack-workspace-id T01ABCD2EFG \
        --slack-channel-id C05HJKL6MNP
      ```

      ```python Python
      client = anthropic.Anthropic()

      page = client.beta.organization.claude_tag.slack_channels.list(
          slack_workspace_id="T01ABCD2EFG",
          slack_channel_id="C05HJKL6MNP",
      )

      for channel in page.data:
          print(channel.id)
      ```

      ```typescript TypeScript
      const client = new Anthropic();

      const page = await client.beta.organization.claudeTag.slackChannels.list({
        slack_workspace_id: "T01ABCD2EFG",
        slack_channel_id: "C05HJKL6MNP"
      });

      for (const channel of page.data) {
        console.log(channel.id);
      }
      ```

      ```csharp C#
      AnthropicClient client = new();

      var page = await client.Beta.Organization.ClaudeTag.SlackChannels.List(
          new() { SlackWorkspaceID = "T01ABCD2EFG", SlackChannelID = "C05HJKL6MNP" }
      );

      foreach (var channel in page.Items)
      {
          Console.WriteLine(channel.ID);
      }
      ```

      ```go Go
      client := anthropic.NewClient()

      page, err := client.Beta.Organization.ClaudeTag.SlackChannels.List(
      	context.Background(),
      	anthropic.BetaOrganizationClaudeTagSlackChannelListParams{
      		SlackWorkspaceID: "T01ABCD2EFG",
      		SlackChannelID:   anthropic.String("C05HJKL6MNP"),
      	},
      )
      if err != nil {
      	log.Fatal(err)
      }

      for _, channel := range page.Data {
      	fmt.Println(channel.ID)
      }
      ```

      ```java Java
      import com.anthropic.models.beta.organization.claudetag.slackchannels.SlackChannelListParams;

      void main() {
          AnthropicClient client = AnthropicOkHttpClient.fromEnv();

          var params = SlackChannelListParams.builder()
              .slackWorkspaceId("T01ABCD2EFG")
              .slackChannelId("C05HJKL6MNP")
              .build();
          var page = client.beta().organization().claudeTag().slackChannels().list(params);

          for (var channel : page.items()) {
              IO.println(channel.id());
          }
      }
      ```

      ```php PHP
      $client = new Client();

      $channels = $client->beta->organization->claudeTag->slackChannels->list(
          slackWorkspaceID: 'T01ABCD2EFG',
          slackChannelID: 'C05HJKL6MNP',
      );

      foreach ($channels->getItems() as $channel) {
          echo "{$channel->id}\n";
      }
      ```

      ```ruby Ruby
      client = Anthropic::Client.new

      page = client.beta.organization.claude_tag.slack_channels.list(
        slack_workspace_id: "T01ABCD2EFG",
        slack_channel_id: "C05HJKL6MNP"
      )

      page.data&.each do |channel|
        puts channel.id
      end
      ```

      ```rust Rust
      // cargo add anthropic --features admin
      let client = Client::from_env()?;

      let params = SlackChannelListParams::new("T01ABCD2EFG").slack_channel_id("C05HJKL6MNP");
      let page = client
          .beta()
          .organization()
          .claude_tag()
          .slack_channels()
          .list(params)
          .await?;

      for channel in page {
          println!("{}", channel.id);
      }
      ```
    </CodeGroup>

    Simpan ID channel yang dikembalikan, yang diawali dengan `slch_`.

    Jika daftar kosong, [siapkan channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api#basic-usage) untuk memberinya ID. Di Slack Enterprise Grid, cari terlebih dahulu channel tersebut [di bawah ID Grid](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#grid-channels). Untuk `404`, lihat [Pencarian berdasarkan ID Slack](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#lookups).
  </Step>

  <Step title="Perbarui channel">
    <Warning>
      Mengubah [kebijakan tamu](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#guest-policy) sebuah channel, yang menetapkan apa yang dilakukan Claude saat ada tamu Slack, dapat mengakhiri [sesi yang sedang berjalan](https://claude.com/docs/claude-tag/concepts/glossary#session) milik Claude di sana.
    </Warning>

    Kirimkan ID `slch_` dan pengaturan yang ingin diubah. Permintaan ini menetapkan `enabled` (csharp, go: `Enabled`) menjadi `false`, yang menonaktifkan Claude, dan membiarkan pengaturan lainnya apa adanya:

    <CodeGroup>
      ```bash cURL
      curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels/slch_011CZkZmRt4vNq8sHbYw2KdX" \
        -H "content-type: application/json" \
        -H "x-api-key: $ANTHROPIC_API_KEY" \
        -H "anthropic-version: 2026-10-21" \
        -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
        -d '{"settings": {"enabled": false}}'
      ```

      ```bash CLI
      ant beta:organization:claude-tag:slack-channels update \
        --id slch_011CZkZmRt4vNq8sHbYw2KdX \
        --settings '{enabled: false}'
      ```

      ```python Python
      client = anthropic.Anthropic()

      channel = client.beta.organization.claude_tag.slack_channels.update(
          "slch_011CZkZmRt4vNq8sHbYw2KdX",
          settings={"enabled": False},
      )

      print(channel.settings.enabled)
      ```

      ```typescript TypeScript
      const client = new Anthropic();

      const channel = await client.beta.organization.claudeTag.slackChannels.update(
        "slch_011CZkZmRt4vNq8sHbYw2KdX",
        { settings: { enabled: false } }
      );

      console.log(channel.settings.enabled);
      ```

      ```csharp C#
      AnthropicClient client = new();

      var channel = await client.Beta.Organization.ClaudeTag.SlackChannels.Update(
          "slch_011CZkZmRt4vNq8sHbYw2KdX",
          new() { Settings = new() { Enabled = false } }
      );

      Console.WriteLine(channel.Settings.Enabled);
      ```

      ```go Go
      client := anthropic.NewClient()

      channel, err := client.Beta.Organization.ClaudeTag.SlackChannels.Update(
      	context.Background(),
      	"slch_011CZkZmRt4vNq8sHbYw2KdX",
      	anthropic.BetaOrganizationClaudeTagSlackChannelUpdateParams{
      		Settings: anthropic.BetaClaudeTagSettingsUpdateParam{
      			Enabled: anthropic.Bool(false),
      		},
      	},
      )
      if err != nil {
      	log.Fatal(err)
      }

      fmt.Println(channel.Settings.Enabled)
      ```

      ```java Java
      import com.anthropic.models.beta.organization.claudetag.BetaClaudeTagSettingsUpdate;
      import com.anthropic.models.beta.organization.claudetag.slackchannels.SlackChannelUpdateParams;

      void main() {
          AnthropicClient client = AnthropicOkHttpClient.fromEnv();

          var params = SlackChannelUpdateParams.builder()
              .settings(BetaClaudeTagSettingsUpdate.builder()
                  .enabled(false)
                  .build())
              .build();
          var channel = client.beta().organization().claudeTag().slackChannels()
              .update("slch_011CZkZmRt4vNq8sHbYw2KdX", params);

          IO.println(channel.settings().enabled().orElse(null));
      }
      ```

      ```php PHP
      $client = new Client();

      $channel = $client->beta->organization->claudeTag->slackChannels->update(
          id: 'slch_011CZkZmRt4vNq8sHbYw2KdX',
          settings: ['enabled' => false],
      );

      echo json_encode($channel->settings->enabled) . "\n";
      ```

      ```ruby Ruby
      client = Anthropic::Client.new

      channel_id = "slch_011CZkZmRt4vNq8sHbYw2KdX"
      channel = client.beta.organization.claude_tag.slack_channels.update(
        channel_id,
        settings: { enabled: false }
      )

      puts channel.settings.enabled
      ```

      ```rust Rust
      let client = Client::from_env()?;

      let params = SlackChannelUpdateParams::builder()
          .id("slch_011CZkZmRt4vNq8sHbYw2KdX")
          .settings(BetaClaudeTagSettingsUpdate::new().enabled(false))
          .build();
      let channel = client
          .beta()
          .organization()
          .claude_tag()
          .slack_channels()
          .update(params)
          .await?;

      if let Some(enabled) = channel.settings.enabled {
          println!("{enabled}");
      }
      ```
    </CodeGroup>

    Responsnya adalah channel tersebut, dengan pengaturan yang disimpannya tetapi tidak termasuk pengaturan yang diwarisinya.
  </Step>
</Steps>

Jika API menolak satu pengaturan untuk sebuah channel atau workspace, API tidak menyimpan satu pun pengaturan. Temukan solusinya di [pemecahan masalah Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting).

## Mengubah pengaturan workspace

Ubah pengaturan workspace untuk menerapkannya di setiap channel yang tidak menetapkan pengaturannya sendiri. Instruksi adalah pengecualiannya: sebuah channel menambahkan instruksinya sendiri ke instruksi workspace.

<Warning>
  Mengubah [kebijakan tamu](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#guest-policy) sebuah workspace dapat mengakhiri sesi Claude yang sedang berjalan di channel yang mewarisinya.
</Warning>

Kirimkan ID `slws_` workspace, yang dikembalikan oleh [Daftar Workspace Slack](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_workspaces/list). Permintaan ini menetapkan kebijakan tamu menjadi `restrict`, sehingga Claude tidak menjawab saat ada tamu di dalam channel:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/slack_workspaces/slws_011CZkZnWa7xPc3uJfZe5LgT" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{"settings": {"guest_policy": {"type": "restrict"}}}'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:slack-workspaces update \
    --id slws_011CZkZnWa7xPc3uJfZe5LgT \
    --settings '{guest_policy: {type: restrict}}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  workspace = client.beta.organization.claude_tag.slack_workspaces.update(
      "slws_011CZkZnWa7xPc3uJfZe5LgT",
      settings={"guest_policy": {"type": "restrict"}},
  )

  print(workspace.settings.guest_policy)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const workspace = await client.beta.organization.claudeTag.slackWorkspaces.update(
    "slws_011CZkZnWa7xPc3uJfZe5LgT",
    { settings: { guest_policy: { type: "restrict" } } }
  );

  console.log(workspace.settings.guest_policy?.type);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ClaudeTag;

  AnthropicClient client = new();

  var workspace = await client.Beta.Organization.ClaudeTag.SlackWorkspaces.Update(
      "slws_011CZkZnWa7xPc3uJfZe5LgT",
      new() { Settings = new() { GuestPolicy = new BetaClaudeTagGuestPolicyRestrict() } }
  );

  Console.WriteLine(workspace.Settings.GuestPolicy?.Type.Raw());
  ```

  ```go Go
  client := anthropic.NewClient()

  workspace, err := client.Beta.Organization.ClaudeTag.SlackWorkspaces.Update(
  	context.Background(),
  	"slws_011CZkZnWa7xPc3uJfZe5LgT",
  	anthropic.BetaOrganizationClaudeTagSlackWorkspaceUpdateParams{
  		Settings: anthropic.BetaClaudeTagSettingsUpdateParam{
  			GuestPolicy: anthropic.BetaClaudeTagGuestPolicyUnionParam{
  				OfRestrict: &anthropic.BetaClaudeTagGuestPolicyRestrictParam{},
  			},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(workspace.Settings.GuestPolicy.Type)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.BetaClaudeTagGuestPolicyRestrict;
  import com.anthropic.models.beta.organization.claudetag.BetaClaudeTagSettingsUpdate;
  import com.anthropic.models.beta.organization.claudetag.slackworkspaces.SlackWorkspaceUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = SlackWorkspaceUpdateParams.builder()
          .settings(BetaClaudeTagSettingsUpdate.builder()
              .guestPolicy(BetaClaudeTagGuestPolicyRestrict.builder().build())
              .build())
          .build();
      var workspace = client.beta().organization().claudeTag().slackWorkspaces()
          .update("slws_011CZkZnWa7xPc3uJfZe5LgT", params);

      IO.println(workspace.settings().guestPolicy().map(policy -> policy.type().asString()).orElse(null));
  }
  ```

  ```php PHP
  $client = new Client();

  $workspace = $client->beta->organization->claudeTag->slackWorkspaces->update(
      id: 'slws_011CZkZnWa7xPc3uJfZe5LgT',
      settings: ['guestPolicy' => ['type' => 'restrict']],
  );

  echo "{$workspace->settings->guestPolicy?->type}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  workspace_id = "slws_011CZkZnWa7xPc3uJfZe5LgT"
  workspace = client.beta.organization.claude_tag.slack_workspaces.update(
    workspace_id,
    settings: { guest_policy: { type: :restrict } }
  )

  puts workspace.settings.guest_policy&.type
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::organization::claude_tag::{
          BetaClaudeTagGuestPolicy, BetaClaudeTagSettingsUpdate,
          slack_workspaces::SlackWorkspaceUpdateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let settings =
          BetaClaudeTagSettingsUpdate::new().guest_policy(BetaClaudeTagGuestPolicy::restrict());
      let params = SlackWorkspaceUpdateParams::builder()
          .id("slws_011CZkZnWa7xPc3uJfZe5LgT")
          .settings(settings)
          .build();
      let workspace = client
          .beta()
          .organization()
          .claude_tag()
          .slack_workspaces()
          .update(params)
          .await?;

      if let Some(guest_policy) = &workspace.settings.guest_policy {
          println!("{guest_policy:?}");
      }
      Ok(())
  }
  ```
</CodeGroup>

## Mengosongkan pengaturan

Agar sebuah channel atau workspace mewarisi suatu pengaturan lagi, tetapkan pengaturan tersebut ke `null`. Pengaturan yang tidak Anda sertakan akan mempertahankan nilainya. Mengosongkan nilai `false` yang tersimpan dapat mengaktifkan Claude. Mengosongkan kebijakan tamu `restrict` dapat membuat Claude menjawab saat ada tamu Slack di dalam channel.

Permintaan ini mengosongkan instruksi sebuah channel:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels/slch_011CZkZmRt4vNq8sHbYw2KdX" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{"settings": {"instructions": null}}'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:slack-channels update \
    --id slch_011CZkZmRt4vNq8sHbYw2KdX \
    --settings '{instructions: null}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  channel = client.beta.organization.claude_tag.slack_channels.update(
      "slch_011CZkZmRt4vNq8sHbYw2KdX",
      settings={"instructions": None},
  )

  print(channel.settings.instructions)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const channel = await client.beta.organization.claudeTag.slackChannels.update(
    "slch_011CZkZmRt4vNq8sHbYw2KdX",
    { settings: { instructions: null } }
  );

  console.log(channel.settings.instructions);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var channel = await client.Beta.Organization.ClaudeTag.SlackChannels.Update(
      "slch_011CZkZmRt4vNq8sHbYw2KdX",
      new() { Settings = new() { Instructions = null } }
  );

  Console.WriteLine(channel.Settings.Instructions);
  ```

  ```go Go
  import (
  	"context"
  	"fmt"
  	"log"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  	"github.com/anthropics/anthropic-sdk-go/v2/packages/param"
  )

  func main() {
  	client := anthropic.NewClient()

  	channel, err := client.Beta.Organization.ClaudeTag.SlackChannels.Update(
  		context.Background(),
  		"slch_011CZkZmRt4vNq8sHbYw2KdX",
  		anthropic.BetaOrganizationClaudeTagSlackChannelUpdateParams{
  			Settings: anthropic.BetaClaudeTagSettingsUpdateParam{
  				Instructions: param.Null[string](),
  			},
  		},
  	)
  	if err != nil {
  		log.Fatal(err)
  	}

  	fmt.Println(channel.Settings.Instructions)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.BetaClaudeTagSettingsUpdate;
  import com.anthropic.models.beta.organization.claudetag.slackchannels.SlackChannelUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = SlackChannelUpdateParams.builder()
          .settings(BetaClaudeTagSettingsUpdate.builder()
              .instructions(Optional.empty())
              .build())
          .build();
      var channel = client.beta().organization().claudeTag().slackChannels()
          .update("slch_011CZkZmRt4vNq8sHbYw2KdX", params);

      IO.println(channel.settings().instructions().orElse(null));
  }
  ```

  ```php PHP
  use Anthropic\Beta\Organization\ClaudeTag\ClaudeTagSettingsUpdate;
  // ...

  $client = new Client();

  $channel = $client->beta->organization->claudeTag->slackChannels->update(
      id: 'slch_011CZkZmRt4vNq8sHbYw2KdX',
      settings: (new ClaudeTagSettingsUpdate())->withInstructions(null),
  );

  echo "{$channel->settings->instructions}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  channel_id = "slch_011CZkZmRt4vNq8sHbYw2KdX"
  channel = client.beta.organization.claude_tag.slack_channels.update(
    channel_id,
    settings: { instructions: nil }
  )

  puts channel.settings.instructions
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = SlackChannelUpdateParams::builder()
      .id("slch_011CZkZmRt4vNq8sHbYw2KdX")
      .settings(BetaClaudeTagSettingsUpdate::new().instructions(Nullable::Null))
      .build();
  let channel = client
      .beta()
      .organization()
      .claude_tag()
      .slack_channels()
      .update(params)
      .await?;

  println!("{:?}", channel.settings.instructions);
  ```
</CodeGroup>

Responsnya tidak memiliki instruksi, dan hanya instruksi yang diwarisi yang berlaku.

Permintaan yang mengosongkan salah satu dari nilai tersimpan berikut akan mengembalikan `400`:

* [Mode balasan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#reply-mode), yang menetapkan bagaimana Claude berpartisipasi dalam sebuah channel
* Environment yang merupakan [runner pool terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#restricted-pools), yang hanya dapat digunakan oleh sebagian anggota dan dipilih oleh pemilik organisasi di claude.ai

## Mengaktifkan Claude hanya di channel yang disetujui

Setiap anggota dapat mengundang Claude ke channel publik. Untuk membatasi Claude pada channel yang disetujui, aktifkan Claude di masing-masing channel tersebut dan nonaktifkan secara default.

### Mengaktifkan Claude di sebuah channel

Untuk mengaktifkan Claude di channel yang disetujui, ikuti langkah-langkah berikut:

1. [Siapkan channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api#basic-usage) dengan `enabled` (csharp, go: `Enabled`) ditetapkan ke `true`. Jika channel sudah disiapkan, channel tersebut mempertahankan pengaturan lainnya.
2. Segera setelah itu, [lampirkan setiap Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#attach) (kumpulan akses bernama) yang dibutuhkan channel, sehingga sesi pertamanya memiliki alat-alatnya.

### Menonaktifkan Claude secara default

<Warning>
  Langkah-langkah ini menonaktifkan Claude di channel yang sedang digunakan, jadi aktifkan Claude di channel yang disetujui terlebih dahulu.
</Warning>

Langkah-langkah ini juga menonaktifkan Claude di pesan langsung grup. Langkah-langkah ini mungkin menonaktifkannya di channel yang disetujui yang dibagikan di seluruh Enterprise Grid.

Untuk menonaktifkan Claude di semua channel lainnya, ikuti langkah-langkah berikut sekali:

1. Jika [mode hanya-baca Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode) aktif, minta pemilik organisasi untuk menonaktifkannya.
2. Minta pemilik untuk menonaktifkan default, **Enable Claude Tag in Slack**, di [halaman **Slack** pada pengaturan Claude Tag](https://claude.ai/admin-settings/claude-tag/channels/slack) di claude.ai.
3. Untuk mencegah orang mengaktifkan Claude secara manual, minta pemilik untuk [mengaktifkan mode hanya-baca](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode#turn-on), yang tidak memblokir permintaan API.
4. [Audit setiap channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/audit#audit-every-channel) dan workspace. [Kosongkan pengaturan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/settings#clear-a-setting) `enabled` (csharp, go: `Enabled`) pada setiap workspace dan channel yang tidak disetujui yang menyimpan `true`.

Channel tempat Claude diundang di kemudian hari akan mewarisi default, sehingga Claude tetap nonaktif di sana.

Langkah-langkah ini tidak mencakup pesan langsung satu-satu. Untuk membatasi pesan tersebut atau channel bersama milik Grid, lihat [Limit Claude Tag to specific channels](https://claude.com/docs/claude-tag/admins/restrict-access#limit-claude-tag-to-specific-channels) dalam dokumentasi Claude Tag.

## Menyinkronkan pengaturan dari version control

<Warning>
  Sinkronisasi dapat mengakhiri sesi yang sedang berjalan atau membuat Claude menjawab di tempat yang sebelumnya tidak.
</Warning>

Sebelum melakukan sinkronisasi, periksa perubahan berikut:

* Mengubah kebijakan tamu dapat mengakhiri sesi yang sedang berjalan.
* Mengosongkan nilai `false` yang tersimpan dapat mengaktifkan Claude.
* Mengosongkan kebijakan tamu `restrict` dapat membuat Claude menjawab saat ada tamu Slack di dalam channel.

Untuk membuat channel Anda sesuai dengan konfigurasi Anda, ikuti langkah-langkah berikut:

1. Gunakan ID Slack sendiri sebagai kunci konfigurasi Anda dan [temukan setiap channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/settings#change-a-channel) berdasarkan ID tersebut. Siapkan channel yang belum ada.
2. Bandingkan [nilai tersimpan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#stored-and-inherited) setiap channel yang dikembalikan dengan konfigurasi Anda.
3. Kirimkan pengaturan yang berbeda, dan kosongkan pengaturan yang tidak dideklarasikan oleh konfigurasi Anda.

Langkah 3 memiliki dua pengecualian:

* **Mode balasan:** Anda tidak dapat mengosongkannya, jadi jangan sertakan kecuali konfigurasi Anda mendeklarasikannya.
* **Runner pool terbatas:** Jika API menolak environment dengan `runner_pool_restricted`, kirim ulang pengaturan lainnya dan laporkan perbedaannya kepada pemilik organisasi.

Untuk mencegah sebagian besar perubahan manual di antara eksekusi, minta pemilik organisasi untuk [mengaktifkan mode hanya-baca](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode#turn-on).

## Referensi

<CardGroup cols={2}>
  <Card title="Endpoint channel Slack" icon="code-brackets" href="https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_channels">
    Cari permintaan untuk sebuah channel
  </Card>

  <Card title="Endpoint workspace Slack" icon="code-brackets" href="https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_workspaces">
    Cari permintaan untuk sebuah workspace
  </Card>

  <Card title="Nilai pengaturan dan pewarisan Claude Tag" icon="sliders" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values">
    Cari nilai, batas, dan aturan pewarisan setiap pengaturan
  </Card>

  <Card title="Aturan channel dan workspace Claude Tag" icon="book" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules">
    Cari aturan penyiapan, penghapusan, dan Enterprise Grid
  </Card>
</CardGroup>
