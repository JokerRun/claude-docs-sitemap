---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 6e345473483bf7d72b51dcd4369db5ee92c22338b340b1d9a789dcbda1ad307c
---

---
title: Claude Tag API
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api
description: Ubah dan audit pengaturan Claude Tag untuk channel dan workspace Slack, serta kendalikan apa yang dapat diakses Claude di dalamnya.
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

[Claude Tag](https://claude.com/docs/claude-tag/overview) adalah Claude yang bekerja sebagai rekan tim di Slack: seseorang menyebut Claude di sebuah channel, dan Claude menjawab di thread. Bagaimana jika setiap proyek baru mendapatkan channel, dan Claude memerlukan instruksi yang berbeda di masing-masing channel? Dengan Claude Tag API, sistem Anda sendiri yang mengonfigurasi dan mengaudit channel-channel tersebut, sehingga tidak ada yang perlu melakukannya secara manual.

## Kapan menggunakan Claude Tag API

Gunakan Claude Tag API ketika Anda:

* Ingin [mengaktifkan Claude hanya di channel yang disetujui](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/settings#approved-channels)
* Menyimpan [konfigurasi dalam version control](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/settings#sync)
* Ingin [mengelola Claude Tag dengan Terraform](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform)
* Harus [mengaudit pengaturan Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/audit)
* Menginginkan skrip untuk [memberikan alat kepada sebuah channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#attach)

Beberapa [tugas tetap dilakukan di claude.ai](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#stays-in-claude-ai), seperti menghubungkan workspace Slack.

## Cara kerja Claude Tag API

Pengaturan Claude Tag ada di tiga tingkat: default Slack organisasi Anda di claude.ai, setiap workspace, dan setiap channel. Setiap pengaturan memiliki [aturan pewarisan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#inheritance) sendiri. Misalnya, sebuah channel dapat mengaktifkan Claude sementara workspace-nya tetap menonaktifkan Claude. Instruksi sebuah channel ditambahkan ke instruksi workspace-nya.

[Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles) adalah sekumpulan akses bernama ke alat-alat Anda. Claude Tag API melampirkannya ke channel atau workspace. API ini juga mengubah instruksi Bundle, [repositori GitHub](https://platform.claude.com/docs/id/manage-claude/claude-tag-bundle-repositories), [plugin yang dimuat](https://platform.claude.com/docs/id/manage-claude/claude-tag-bundle-plugins), [kredensial layanan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credentials), dan [domain yang diizinkan atau diblokir](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domains).

```mermaid
flowchart LR
  accTitle: Claude Tag settings levels and Bundles
  accDescr: A Slack workspace inherits settings from the Slack defaults, and a Slack channel inherits settings from its workspace. A Bundle can be attached to a workspace or to a channel.
  defaults["Slack defaults"] -->|inherited by| workspace["Slack workspace"]
  workspace -->|inherited by| channel["Slack channel"]
  bundle["Bundle"] -.->|attached to| workspace
  bundle -.->|attached to| channel
```

## Sebelum Anda memulai

Anda memerlukan hal berikut:

* **Koneksi ke Slack:** [Siapkan Claude Tag](https://claude.com/docs/claude-tag/admins/setup-overview) dengan setidaknya satu workspace Slack atau Enterprise Grid.
* **Kunci:** Minta pemilik utama Anda untuk [membuat kunci Admin API Enterprise](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization) dengan scope `read:claude_tag`, ditambah `write:claude_tag` untuk membuat perubahan. Contoh-contoh membacanya dari `ANTHROPIC_API_KEY`.
* **Beta `experimental-claude-tag-2026-10-21`:** Kirimkan di [header beta](https://platform.claude.com/docs/id/api/beta-headers) setiap permintaan. SDK dan [CLI `ant`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart) mengirimkannya untuk Anda.

## Penggunaan dasar

Siapkan channel untuk memberinya ID di API ini dan menyimpan pengaturannya. Penyiapan tidak menambahkan Claude ke channel di Slack.

<Steps>
  <Step title="Cantumkan workspace Slack Anda">
    Untuk mendapatkan ID milik Slack sendiri untuk workspace Anda, cantumkan workspace yang terhubung:

    <CodeGroup>
      ```bash cURL
      curl "https://api.anthropic.com/v1/organizations/claude_tag/slack_workspaces" \
        -H "x-api-key: $ANTHROPIC_API_KEY" \
        -H "anthropic-version: 2026-10-21" \
        -H "anthropic-beta: experimental-claude-tag-2026-10-21"
      ```

      ```bash CLI
      ant beta:organization:claude-tag:slack-workspaces list
      ```

      ```python Python
      client = anthropic.Anthropic()

      workspaces = client.beta.organization.claude_tag.slack_workspaces.list()

      # Otomatis mengambil halaman berikutnya sesuai kebutuhan.
      for workspace in workspaces:
          print(f"{workspace.id}: {workspace.slack.workspace_id}")
      ```

      ```typescript TypeScript
      const client = new Anthropic();

      const workspaces = await client.beta.organization.claudeTag.slackWorkspaces.list();

      for await (const workspace of workspaces) {
        console.log(`${workspace.id}: ${workspace.slack.workspace_id}`);
      }
      ```

      ```csharp C#
      AnthropicClient client = new();

      var page = await client.Beta.Organization.ClaudeTag.SlackWorkspaces.List();

      await foreach (var workspace in page.Paginate())
      {
          Console.WriteLine($"{workspace.ID}: {workspace.Slack.WorkspaceID}");
      }
      ```

      ```go Go
      client := anthropic.NewClient()

      workspaces := client.Beta.Organization.ClaudeTag.SlackWorkspaces.ListAutoPaging(
      	context.Background(),
      	anthropic.BetaOrganizationClaudeTagSlackWorkspaceListParams{},
      )

      for workspaces.Next() {
      	workspace := workspaces.Current()
      	fmt.Printf("%s: %s\n", workspace.ID, workspace.Slack.WorkspaceID)
      }
      if err := workspaces.Err(); err != nil {
      	log.Fatal(err)
      }
      ```

      ```java Java
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var workspaces = client.beta().organization().claudeTag().slackWorkspaces().list();

      for (var workspace : workspaces.autoPager()) {
          IO.println(workspace.id() + ": " + workspace.slack().workspaceId());
      }
      ```

      ```php PHP
      $client = new Client();

      $workspaces = $client->beta->organization->claudeTag->slackWorkspaces->list();

      // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
      foreach ($workspaces->pagingEachItem() as $workspace) {
          echo "{$workspace->id}: {$workspace->slack->workspaceID}\n";
      }
      ```

      ```ruby Ruby
      client = Anthropic::Client.new

      page = client.beta.organization.claude_tag.slack_workspaces.list

      page.auto_paging_each do |workspace|
        puts "#{workspace.id}: #{workspace.slack.workspace_id}"
      end
      ```

      ```rust Rust
      // cargo add anthropic --features admin
      let client = Client::from_env()?;

      let params = SlackWorkspaceListParams::new();
      let mut workspaces = client
          .beta()
          .organization()
          .claude_tag()
          .slack_workspaces()
          .list(params)
          .auto_pager();

      // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
      while let Some(workspace) = workspaces.try_next().await? {
          println!("{}: {}", workspace.id, workspace.slack.workspace_id);
      }
      ```
    </CodeGroup>

    Salin `slack.workspace_id` dari respons:

    ```json Response
    {
      "data": [
        {
          "type": "slack_workspace",
          "id": "slws_011CZkZnWa7xPc3uJfZe5LgT",
          "slack": {
            "workspace_id": "T01ABCD2EFG"
          },
          "settings": {
            "enabled": null,
            "instructions": "Keep answers brief.",
            "model": null,
            "environment_id": null,
            "guest_policy": null,
            "reply_mode": null
          },
          "sources": {
            "enabled": null,
            "instructions": [
              {
                "type": "slack_workspace",
                "slack_workspace_id": "slws_011CZkZnWa7xPc3uJfZe5LgT"
              }
            ],
            "model": null,
            "environment_id": null,
            "guest_policy": null,
            "reply_mode": null
          },
          "created_at": "2026-09-02T17:04:11Z",
          "updated_at": "2026-10-06T09:41:53Z"
        }
      ],
      "next_page": null
    }
    ```
  </Step>

  <Step title="Siapkan channel">
    <Warning>
      Jika channel sudah disiapkan, permintaan ini menggantikan pengaturan yang Anda kirim dan mempertahankan pengaturan lainnya.
    </Warning>

    Kirim ID workspace milik Slack, ID channel dari detail channel di Slack, dan pengaturan apa pun. Permintaan ini menyimpan instruksi:

    <CodeGroup>
      ```bash cURL
      curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels" \
        -H "content-type: application/json" \
        -H "x-api-key: $ANTHROPIC_API_KEY" \
        -H "anthropic-version: 2026-10-21" \
        -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
        -d '{
          "slack": {"workspace_id": "T01ABCD2EFG", "channel_id": "C05HJKL6MNP"},
          "settings": {"instructions": "Answer in the language of the question."}
        }'
      ```

      ```bash CLI
      ant beta:organization:claude-tag:slack-channels create \
        --slack '{workspace_id: T01ABCD2EFG, channel_id: C05HJKL6MNP}' \
        --settings '{instructions: "Answer in the language of the question."}'
      ```

      ```python Python
      client = anthropic.Anthropic()

      channel = client.beta.organization.claude_tag.slack_channels.create(
          slack={"workspace_id": "T01ABCD2EFG", "channel_id": "C05HJKL6MNP"},
          settings={"instructions": "Answer in the language of the question."},
      )

      print(channel.id)
      ```

      ```typescript TypeScript
      const client = new Anthropic();

      const channel = await client.beta.organization.claudeTag.slackChannels.create({
        slack: { workspace_id: "T01ABCD2EFG", channel_id: "C05HJKL6MNP" },
        settings: { instructions: "Answer in the language of the question." }
      });

      console.log(channel.id);
      ```

      ```csharp C#
      AnthropicClient client = new();

      var channel = await client.Beta.Organization.ClaudeTag.SlackChannels.Create(
          new()
          {
              Slack = new() { WorkspaceID = "T01ABCD2EFG", ChannelID = "C05HJKL6MNP" },
              Settings = new() { Instructions = "Answer in the language of the question." },
          }
      );

      Console.WriteLine(channel.ID);
      ```

      ```go Go
      client := anthropic.NewClient()

      channel, err := client.Beta.Organization.ClaudeTag.SlackChannels.New(
      	context.Background(),
      	anthropic.BetaOrganizationClaudeTagSlackChannelNewParams{
      		Slack: anthropic.BetaClaudeTagSlackChannelIdentifiersParam{
      			WorkspaceID: "T01ABCD2EFG",
      			ChannelID:   "C05HJKL6MNP",
      		},
      		Settings: anthropic.BetaClaudeTagSettingsCreateParam{
      			Instructions: anthropic.String("Answer in the language of the question."),
      		},
      	},
      )
      if err != nil {
      	log.Fatal(err)
      }

      fmt.Println(channel.ID)
      ```

      ```java Java
      import com.anthropic.models.beta.organization.claudetag.BetaClaudeTagSettingsCreate;
      import com.anthropic.models.beta.organization.claudetag.BetaClaudeTagSlackChannelIdentifiers;
      import com.anthropic.models.beta.organization.claudetag.slackchannels.SlackChannelCreateParams;

      void main() {
          AnthropicClient client = AnthropicOkHttpClient.fromEnv();

          var params = SlackChannelCreateParams.builder()
              .slack(BetaClaudeTagSlackChannelIdentifiers.builder()
                  .workspaceId("T01ABCD2EFG")
                  .channelId("C05HJKL6MNP")
                  .build())
              .settings(BetaClaudeTagSettingsCreate.builder()
                  .instructions("Answer in the language of the question.")
                  .build())
              .build();
          var channel = client.beta().organization().claudeTag().slackChannels().create(params);

          IO.println(channel.id());
      }
      ```

      ```php PHP
      $client = new Client();

      $channel = $client->beta->organization->claudeTag->slackChannels->create(
          slack: ['workspaceID' => 'T01ABCD2EFG', 'channelID' => 'C05HJKL6MNP'],
          settings: ['instructions' => 'Answer in the language of the question.'],
      );

      echo "{$channel->id}\n";
      ```

      ```ruby Ruby
      client = Anthropic::Client.new

      channel = client.beta.organization.claude_tag.slack_channels.create(
        slack: { workspace_id: "T01ABCD2EFG", channel_id: "C05HJKL6MNP" },
        settings: { instructions: "Answer in the language of the question." }
      )

      puts channel.id
      ```

      ```rust Rust
      let client = Client::from_env()?;

      let slack = BetaClaudeTagSlackChannelIdentifiers::builder()
          .workspace_id("T01ABCD2EFG")
          .channel_id("C05HJKL6MNP")
          .build();
      let settings =
          BetaClaudeTagSettingsCreate::new().instructions("Answer in the language of the question.");
      let params = SlackChannelCreateParams::new(slack).settings(settings);
      let channel = client
          .beta()
          .organization()
          .claude_tag()
          .slack_channels()
          .create(params)
          .await?;

      println!("{}", channel.id);
      ```
    </CodeGroup>

    Responsnya adalah channel tersebut:

    ```json Response
    {
      "type": "slack_channel",
      "id": "slch_011CZkZmRt4vNq8sHbYw2KdX",
      "slack": {
        "workspace_id": "T01ABCD2EFG",
        "channel_id": "C05HJKL6MNP"
      },
      "settings": {
        "enabled": null,
        "instructions": "Answer in the language of the question.",
        "model": null,
        "environment_id": null,
        "guest_policy": null,
        "reply_mode": null
      },
      "sources": {
        "enabled": null,
        "instructions": [
          {
            "type": "slack_channel",
            "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX"
          }
        ],
        "model": null,
        "environment_id": null,
        "guest_policy": null,
        "reply_mode": null
      },
      "created_at": "2026-10-19T16:20:05Z",
      "updated_at": "2026-10-19T16:20:05Z"
    }
    ```
  </Step>
</Steps>

JSON channel mencakup field berikut:

* **`id`:** Kirim ID ini, bukan ID milik Slack, untuk [mengubah pengaturan Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/settings).
* **`settings`:** Hanya berisi apa yang disimpan channel, bukan apa yang diwarisinya.
* **`sources`:** Menyebutkan tingkat asal setiap nilai yang tersimpan.

Karena `enabled` bernilai `null`, channel ini mewarisi apakah Claude aktif. Untuk memeriksanya, [baca apa yang berlaku di sebuah channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/audit#read-what-applies).

## Pertimbangan

Antisipasi hal-hal berikut:

* **Kunci bertahan lebih lama dari pembuatnya:** Kunci Admin API Enterprise adalah milik organisasi dan tetap berfungsi setelah pembuatnya keluar. Jangan membagikannya atau memasukkannya ke kontrol sumber.
* **Orang mengubah pengaturan yang sama:** Perubahan yang lebih akhir yang menang, baik berasal dari API, claude.ai, maupun Slack. Untuk menghentikan sebagian besar perubahan manual, gunakan [mode hanya-baca Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode).
* **Anda tidak dapat membatalkan penghapusan:** Ketika Anda [menghapus channel dari Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/remove-a-channel), Anda menghapus [sesi channel](https://claude.com/docs/claude-tag/concepts/glossary#session) dan memorinya.

## Ketersediaan

Claude Tag API hanya tersedia untuk organisasi Claude Enterprise. Organisasi dengan [konfigurasi kepatuhan terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#compliance-configuration-restricted), seperti zero data retention, hanya dapat mengirim permintaan `GET` dan `DELETE`.

## Selengkapnya tentang Claude Tag API

<CardGroup cols={2}>
  <Card title="Mengubah pengaturan Claude Tag" icon="settings" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/settings">
    Ubah cara Claude berperilaku di sebuah channel atau workspace
  </Card>

  <Card title="Audit pengaturan Claude Tag" icon="magnifying-glass" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/audit">
    Lihat pengaturan mana yang berlaku dan dari mana masing-masing berasal
  </Card>

  <Card title="Claude Tag Bundle" icon="stack" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles">
    Berikan Claude akses ke alat-alat Anda
  </Card>

  <Card title="Pemecahan masalah Claude Tag API" icon="wrench" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting">
    Cocokkan permintaan yang gagal dengan perbaikannya
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Endpoint Claude Tag" icon="code-brackets" href="https://platform.claude.com/docs/id/api/beta/organization/claude_tag">
    Cari parameter dan respons endpoint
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

  <Card title="Aturan dan batasan Claude Tag Bundle" icon="stack" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits">
    Cari alasan API menerima atau menolak perubahan Bundle
  </Card>

  <Card title="Field dan aturan kredensial Claude Tag" icon="key" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules">
    Cari endpoint, tipe, dan batas kredensial
  </Card>

  <Card title="Field dan aturan domain Claude Tag" icon="link" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules">
    Cari endpoint domain, field pencocokan, dan batas
  </Card>

  <Card title="Peristiwa Activity Feed Claude Tag" icon="clock" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/activity-feed-events">
    Cari peristiwa yang dicatat oleh sebuah perubahan
  </Card>
</CardGroup>
