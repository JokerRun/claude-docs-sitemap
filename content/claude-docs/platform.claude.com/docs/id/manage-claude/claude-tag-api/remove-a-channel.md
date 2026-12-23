---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/remove-a-channel
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: d3b530afd9ccbc83cc6a6852ab70fca5296d7a3b5c72c644ab21c7ecfc077e37
---

---
title: Menghapus channel dari Claude Tag
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/remove-a-channel
description: Hapus pengaturan, sesi, dan memori channel Slack dari Claude Tag.
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

Menghapus channel akan menghapus data dari Claude Tag, termasuk pengaturan, sesi, dan memori channel tersebut. [Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api) melakukan penghapusan yang sama dengan yang dilakukan pemilik organisasi di claude.ai. Penghapusan tidak menghapus, mengarsipkan, atau mengubah channel Slack maupun pesan-pesannya.

## Kapan menghapus channel

Hapus channel ketika Anda:

* Tidak lagi memakai channel yang sebelumnya menggunakan Claude
* Tidak lagi memerlukan sesi atau memori sebuah channel

Untuk menjauhkan Claude dari sebuah channel, [ubah pengaturan channel tersebut](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/settings#change-a-channel) untuk menonaktifkan Claude. Untuk mengosongkan pengaturannya tetapi mempertahankan sesi dan memorinya, lakukan [reset channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#reset).

## Cara kerja penghapusan channel

Penghapusan akan menghapus hal-hal berikut dari Claude Tag:

* Pengaturan tersimpan channel dan [lampiran Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#attach), tetapi tidak termasuk Bundle atau isinya
* Konfigurasinya yang tidak ditampilkan oleh API, seperti daftar plugin, skill, dan [pengelola channel](https://claude.com/docs/claude-tag/concepts/glossary#channel-manager) miliknya sendiri
* [Sesi Claude Tag](https://claude.com/docs/claude-tag/concepts/glossary#session) miliknya beserta transkripnya, termasuk sesi yang sedang berjalan
* Memorinya, yaitu apa yang disimpan Claude tentang channel tersebut di antara sesi
* Routine (tugas terjadwal) miliknya dan artefak yang dipublikasikan dari channel tersebut

Beberapa data dapat tetap ada, termasuk yang berikut:

* Beberapa sesi yang dimulai ulang atau kedaluwarsa, beserta transkripnya
* Artefak yang kini dimiliki oleh seseorang atau yang dipublikasikan sebelum channel mendapatkan [ID saat ini](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#id-changes)
* [Catatan workspace](https://claude.com/docs/claude-tag/users/memory#channel-and-workspace-memory) yang disimpan Claude dari channel tersebut
* File di runner self-hosted Anda
* Memori dan data lain dari channel yang dibagikan di seluruh [Enterprise Grid](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#enterprise-grid)

Untuk cara lain menghapus data, lihat [Delete data or request deletion](https://claude.com/docs/claude-tag/concepts/data-lifecycle#delete-data-or-request-deletion) di dokumentasi Claude Tag.

Channel yang telah dihapus tidak memiliki pengaturan sendiri, sehingga channel tersebut [mewarisi status aktif atau tidaknya Claude](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#inheritance), misalnya dari workspace Slack-nya. Penghapusan tidak mengubah nilai yang diwarisi:

* **Nonaktif:** Claude tetap nonaktif di channel tersebut.
* **Aktif:** Claude akan menjawab saat disebut berikutnya. Penyebutan tersebut akan menyiapkan channel kembali dengan ID baru, tanpa pengaturan sendiri, dan tanpa memori yang telah dihapus.

## Penggunaan dasar

Nonaktifkan Claude di channel, periksa apa yang diwarisinya, lalu hapus channel tersebut. Contoh ini memerlukan kunci Admin API Enterprise dari [prasyarat Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api#prerequisites) di `ANTHROPIC_API_KEY`.

Untuk melindungi channel yang sedang digunakan, API biasanya menolak penghapusan selama Claude aktif.

<Steps>
  <Step title="Nonaktifkan Claude di channel">
    Ikuti [Mengubah pengaturan channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/settings#change-a-channel) untuk menemukan ID `slch_` miliknya dan atur `enabled` (csharp, go: `Enabled`) ke `false`.

    Dengan [konfigurasi kepatuhan terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#compliance-configuration-restricted), seperti zero data retention, cukup temukan ID-nya. Anda tidak dapat mengubah pengaturan tersebut, dan penghapusan tetap berfungsi meskipun Claude aktif.
  </Step>

  <Step title="Periksa apa yang diwarisi channel">
    Jika Claude harus tetap nonaktif, panggil [Daftar Workspace Slack](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_workspaces/list) dengan `include_inherited` (java, php: `includeInherited`; csharp, go: `IncludeInherited`) diatur ke `true` dan temukan workspace channel tersebut. Jika pengaturan `enabled` (csharp, go: `Enabled`) miliknya bernilai `true`, penghapusan akan mengaktifkan kembali Claude, jadi pertahankan channel tersebut.

    Pemeriksaan ini tidak cukup untuk [channel yang dibagikan di seluruh Enterprise Grid](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#grid-inheritance). Pertahankan channel semacam itu dan [batasi Claude di dalamnya](https://claude.com/docs/claude-tag/admins/restrict-access#limit-claude-in-a-channel-shared-across-workspaces) jika Claude harus tetap nonaktif.
  </Step>

  <Step title="Kirim permintaan penghapusan">
    <Warning>
      Anda tidak dapat membatalkan penghapusan, yang [menghapus konfigurasi, sesi, memori, routine, dan artefak channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/remove-a-channel#after-removal).
    </Warning>

    Periksa channel di claude.ai terlebih dahulu, karena penghapusan juga menghapus konfigurasi yang tidak ditampilkan oleh API, seperti daftar plugin channel tersebut.

    Selanjutnya, [ekspor transkrip apa pun](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-remote-sessions) yang harus Anda simpan. Transkrip tersebut menyebut channel berdasarkan [ID agent](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/activity-feed-events#ids) miliknya.

    Kemudian, kirim permintaan delete dengan ID `slch_`:

    <CodeGroup>
      ```bash cURL
      curl -X DELETE "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels/slch_011CZkZmRt4vNq8sHbYw2KdX" \
        -H "x-api-key: $ANTHROPIC_API_KEY" \
        -H "anthropic-version: 2026-10-21" \
        -H "anthropic-beta: experimental-claude-tag-2026-10-21"
      ```

      ```bash CLI
      ant beta:organization:claude-tag:slack-channels delete \
        --id slch_011CZkZmRt4vNq8sHbYw2KdX
      ```

      ```python Python
      client = anthropic.Anthropic()

      deleted = client.beta.organization.claude_tag.slack_channels.delete(
          "slch_011CZkZmRt4vNq8sHbYw2KdX"
      )

      print(deleted.slack_channel_id)
      ```

      ```typescript TypeScript
      const client = new Anthropic();

      const deletedChannel = await client.beta.organization.claudeTag.slackChannels.delete(
        "slch_011CZkZmRt4vNq8sHbYw2KdX"
      );

      console.log(deletedChannel.slack_channel_id);
      ```

      ```csharp C#
      AnthropicClient client = new();

      var deletedChannel = await client.Beta.Organization.ClaudeTag.SlackChannels.Delete(
          "slch_011CZkZmRt4vNq8sHbYw2KdX"
      );

      Console.WriteLine(deletedChannel.SlackChannelID);
      ```

      ```go Go
      client := anthropic.NewClient()

      deletedChannel, err := client.Beta.Organization.ClaudeTag.SlackChannels.Delete(
      	context.Background(),
      	"slch_011CZkZmRt4vNq8sHbYw2KdX",
      	anthropic.BetaOrganizationClaudeTagSlackChannelDeleteParams{},
      )
      if err != nil {
      	log.Fatal(err)
      }

      fmt.Println(deletedChannel.SlackChannelID)
      ```

      ```java Java
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var deletedChannel = client.beta().organization().claudeTag().slackChannels()
          .delete("slch_011CZkZmRt4vNq8sHbYw2KdX");

      IO.println(deletedChannel.slackChannelId());
      ```

      ```php PHP
      $client = new Client();

      $deletedChannel = $client->beta->organization->claudeTag->slackChannels->delete(
          id: 'slch_011CZkZmRt4vNq8sHbYw2KdX',
      );

      echo "{$deletedChannel->slackChannelID}\n";
      ```

      ```ruby Ruby
      client = Anthropic::Client.new

      deleted_channel = client.beta.organization.claude_tag.slack_channels.delete(
        "slch_011CZkZmRt4vNq8sHbYw2KdX"
      )

      puts deleted_channel.slack_channel_id
      ```

      ```rust Rust
      // cargo add anthropic --features admin
      let client = Client::from_env()?;

      let deleted_channel = client
          .beta()
          .organization()
          .claude_tag()
          .slack_channels()
          .delete("slch_011CZkZmRt4vNq8sHbYw2KdX")
          .await?;

      if let Some(id) = &deleted_channel.slack_channel_id {
          println!("{id}");
      }
      ```
    </CodeGroup>

    Respons mengonfirmasi penghapusan:

    ```json Response
    {
      "type": "slack_channel_deleted",
      "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX",
      "id": "slch_011CZkZmRt4vNq8sHbYw2KdX"
    }
    ```
  </Step>
</Steps>

Sejak saat itu, permintaan dengan ID channel tersebut akan mengembalikan `404`. Pengaturan dan lampiran Bundle-nya langsung hilang, dan sisanya dihapus di latar belakang.

Jika penghapusan mengembalikan `400`, periksa [aturan penghapusan channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#cannot-remove). Untuk kegagalan lainnya, lihat [pemecahan masalah Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting).

## Referensi

<CardGroup cols={2}>
  <Card title="Hapus Channel Slack" icon="code-brackets" href="https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_channels/delete">
    Cari parameter dan respons endpoint
  </Card>

  <Card title="Aturan channel dan workspace Claude Tag" icon="book" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules">
    Cari aturan penyiapan, penghapusan, dan Enterprise Grid
  </Card>
</CardGroup>
