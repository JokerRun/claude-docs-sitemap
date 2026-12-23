---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 7e4f10dfb9990db0c7f5e7af9d31706fffeef5a77710c4de5035c654009d732b
---

---
title: Aturan dan batasan Claude Tag API
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits
description: "Aturan yang berlaku di seluruh endpoint Claude Tag API: scope, header, tugas yang tetap berada di claude.ai, ID, perubahan berulang, paginasi, batas laju, dan nilai yang tidak dikenali."
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

## Kunci dan scope

[Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api) menerima [kunci Admin API Enterprise](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization) dengan salah satu atau kedua scope berikut. Tidak ada scope lain yang memberikan akses. Contoh-contoh membaca kunci dari `ANTHROPIC_API_KEY`.

| Scope | Memberikan |
| ----- | ----- |
| `read:claude_tag` | Setiap endpoint `GET` |
| `write:claude_tag` | Setiap endpoint `POST` dan `DELETE` |

Scope `write:claude_tag` tidak memberikan akses baca. Respons terhadap suatu perubahan tetap memuat resource yang diubah, bahkan untuk kunci yang hanya memiliki scope tersebut.

Pemilik utama Anda membuat kunci di halaman [pengaturan API](https://claude.ai/admin-settings/api-access), pada **Pengaturan organisasi > API** di claude.ai. Kunci yang dibuat di Claude Console tidak berfungsi.

Kunci harus dimiliki oleh organisasi Claude Enterprise Anda secara keseluruhan. Setiap permintaan bertindak atas organisasi pemilik kunci, dan tidak ada permintaan yang menyebutkan organisasi.

## Klien dan header

SDK menyediakan endpoint di bawah `client.beta.organization.claude_tag` (typescript: `client.beta.organization.claudeTag`; csharp, go: `client.Beta.Organization.ClaudeTag`; java: `client.beta().organization().claudeTag()`; php: `$client->beta->organization->claudeTag`; rust: `client.beta().organization().claude_tag()`). [CLI `ant`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart) menyediakannya di bawah `ant beta:organization:claude-tag`. Keduanya mengirimkan header `anthropic-version` dan `anthropic-beta` untuk Anda.

Permintaan cURL membawa header berikut:

| Header | Nilai | Dikirim pada |
| ----- | ----- | ----- |
| `x-api-key` | Kunci Anda | Setiap permintaan |
| `anthropic-version` | `2026-10-21` | Setiap permintaan |
| `anthropic-beta` | `experimental-claude-tag-2026-10-21` | Setiap permintaan |
| `content-type` | `application/json` | Permintaan dengan body JSON |

Tanpa header beta, [setiap permintaan mengembalikan `404`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#every-request-404), seolah-olah endpoint tersebut tidak ada. Untuk nilai yang diterima oleh `anthropic-version`, lihat [versi API](https://platform.claude.com/docs/id/api/versioning).

API mengabaikan header `anthropic-workspace-id`, karena tidak ada apa pun di Claude Tag yang termasuk dalam workspace Claude Platform.

## Apa yang tetap berada di claude.ai

Claude Tag adalah produk claude.ai, yang tidak terkait dengan Claude Console maupun dengan organisasi, workspace, dan penggunaan API Claude Platform.

Claude Tag API mengelola Claude Tag di Slack. Beberapa tugas tetap berada di claude.ai, termasuk yang berikut:

* Menghubungkan atau memutuskan workspace Slack atau [Enterprise Grid](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#enterprise-grid)
* Mengubah default Slack organisasi Anda (halaman **Slack** di pengaturan Claude Tag)
* Menghapus [Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles)
* Mengelola batas pengeluaran Claude Tag
* Mengubah pengaturan Claude Tag yang bukan salah satu dari [enam pengaturan API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#settings)

## ID

`slack_channel_id` (java: `slackChannelId`; php: `slackChannelID`; csharp, go: `SlackChannelID`) dan `slack_workspace_id` (java: `slackWorkspaceId`; php: `slackWorkspaceID`; csharp, go: `SlackWorkspaceID`) masing-masing memiliki dua makna:

* **Dalam parameter query:** Ini adalah ID milik Slack sendiri.
* **Dalam body permintaan atau respons:** Ini adalah `id` yang dikeluarkan oleh API ini.

Dalam body atau respons, ID milik Slack sendiri selalu berada di bawah `slack`. API Slack menyebut workspace sebagai team, sehingga ID workspace-nya adalah team ID. ID workspace Claude Platform, yang diawali dengan `wrkspc_`, tidak terkait.

| ID | Diawali dengan | Muncul di |
| ----- | ----- | ----- |
| ID channel API ini | `slch_` | `id` pada channel, `slack_channel_id` dalam body dan respons |
| ID workspace API ini | `slws_` | `id` pada workspace, `slack_workspace_id` dalam body dan respons |
| Bundle | `capp_` | `id` pada Bundle, `{bundle_id}` dalam path |
| [Target Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#how) | `btgt_` | `id` pada target Bundle, `{target_id}` dalam path |
| [Kredensial Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credentials) | `apc_` | `id` pada kredensial, `{credential_id}` dalam path |
| [Entri domain](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domains) | `apr_` | `id` pada entri domain, `{domain_id}` dalam path |
| ID workspace milik Slack sendiri | `T`, atau `E` untuk Grid | `slack.workspace_id`, parameter query `slack_workspace_id` |
| ID channel milik Slack sendiri | `C` atau `G` | `slack.channel_id`, parameter query `slack_channel_id` |

### ID yang tidak valid dan tidak dikenal

`id` yang bukan pengenal valid untuk jenisnya mengembalikan `400`. ID yang valid mengembalikan `404` dalam kasus-kasus berikut:

* **Channel atau workspace:** ID tersebut tidak merujuk ke satu pun milik organisasi Anda.
* **Bundle:** Bundle tersebut tidak ada atau milik organisasi lain. Permintaan yang formatnya benar mendapatkan `404` ini bahkan jika memiliki error lain.
* **Target Bundle:** Target tersebut milik Bundle lain, telah dilepas, atau merujuk ke channel atau workspace yang sudah tidak lagi [disiapkan di Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#set-up-and-ownership).
* **Kredensial atau entri domain:** Bundle dalam path tidak memuatnya.

ID milik Slack sendiri dalam parameter query atau di bawah `slack` dalam body permintaan mengembalikan `400` dalam kasus-kasus berikut:

* ID diawali dengan huruf yang salah, seperti halnya ID `slch_` atau `slws_`.
* ID memiliki karakter selain huruf kapital dan angka setelah huruf pertamanya.
* ID lebih panjang dari 32 karakter.

## Perubahan berulang dan tumpang tindih

Tidak ada endpoint yang menerima `Idempotency-Key`. Mengulangi permintaan untuk membuat Bundle akan membuat Bundle kedua. Jika permintaan tersebut mengalami timeout atau mengembalikan error `5xx`, tunggu sebentar dan [tampilkan daftar Bundle Anda](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#list-bundles) sebelum Anda mengirimkannya kembali.

Setiap perubahan lainnya aman untuk diulang:

* Permintaan yang diulang membiarkan resource dalam keadaan yang sama seperti yang ditinggalkan oleh permintaan pertama. Misalnya, melampirkan Bundle lagi mengembalikan `200` dengan target Bundle yang sudah ada.
* Menambahkan kredensial atau entri domain yang sama lagi tidak menambahkan duplikat. Permintaan tersebut mengembalikan `409` dengan [`credential_already_exists`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#credential-already-exists) atau [`domain_already_exists`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#domain-already-exists).
* Permintaan yang tidak mengubah apa pun tidak menulis apa pun, kecuali jika permintaan tersebut mengirimkan secret kredensial. Permintaan yang mengirimkan secret selalu memperbarui `updated_at` (java, php: `updatedAt`; csharp, go: `UpdatedAt`) kredensial.
* `DELETE` yang diulang mengembalikan `404` karena resource sudah tidak ada. [ID kredensial juga mengembalikan `404`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#credential-id-404) setelah seseorang mengganti secret-nya di claude.ai.

Ketika dua pemanggil mengubah pengaturan yang sama atau [instruksi Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#instructions) yang sama, hasilnya bergantung pada waktu:

* **Satu setelah yang lain:** Penulisan terakhir yang berlaku. Tidak ada permintaan yang menerima prasyarat, sehingga penulisan Anda menggantikan perubahan yang dibuat sejak Anda membaca.
* **Saat permintaan Anda berjalan:** Permintaan Anda dapat mengembalikan [error konflik `409`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#409).

## Paginasi

Setiap daftar diurutkan dari yang terbaru berdasarkan `created_at` (java, php: `createdAt`; csharp, go: `CreatedAt`), dan tidak ada urutan lain yang tersedia.

`limit` (csharp, go: `Limit`) menetapkan ukuran halaman. Nilai default-nya adalah 20, dan nilai di luar rentang 1–100 mengembalikan `400` pada setiap daftar.

Selama masih ada halaman berikutnya, respons memiliki cursor, yaitu `next_page` dalam JSON. Untuk mendapatkan sisanya, ikuti aturan berikut:

* Teruskan cursor tanpa perubahan sebagai `page` (csharp, go: `Page`) pada permintaan berikutnya.
* Biarkan parameter query lainnya tidak berubah. Mengubah `include_inherited` (java, php: `includeInherited`; csharp, go: `IncludeInherited`), yang memilih [nilai tersimpan atau warisan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#stored-and-inherited), mengembalikan `400`.
* Ulangi hingga respons tidak memiliki cursor, yaitu `"next_page": null` dalam JSON.
* Jangan berhenti pada halaman yang pendek. Halaman channel dapat memuat lebih sedikit channel daripada batasnya, atau tidak ada sama sekali, dan tetap memiliki cursor.
* Jangan mem-parsing, memodifikasi, atau membuat cursor sendiri.

[Iterator paginasi otomatis](https://platform.claude.com/docs/id/api/overview#pagination) milik SDK dan CLI meminta halaman berikutnya untuk Anda, sehingga batas tidak membatasi total. Dengan cURL atau `--format raw` pada CLI, mintalah setiap halaman sendiri.

Contoh ini menelusuri halaman-halaman channel dari suatu workspace, menggunakan ID milik Slack sendiri untuk workspace tersebut:

<CodeGroup>
  ```bash cURL
  # Halaman pertama
  curl "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels?slack_workspace_id=T01ABCD2EFG" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"

  # Halaman berikutnya: atur page ke next_page dari respons sebelumnya
  curl "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels?slack_workspace_id=T01ABCD2EFG&page=page_xK9f2LqT7vNw3pRzBd8sHy" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:slack-channels list \
    --slack-workspace-id T01ABCD2EFG
  ```

  ```python Python
  client = anthropic.Anthropic()

  channels = client.beta.organization.claude_tag.slack_channels.list(
      slack_workspace_id="T01ABCD2EFG"
  )

  # Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  for channel in channels:
      print(f"{channel.id}: {channel.slack.channel_id}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const channels = await client.beta.organization.claudeTag.slackChannels.list({
    slack_workspace_id: "T01ABCD2EFG"
  });

  for await (const channel of channels) {
    console.log(`${channel.id}: ${channel.slack.channel_id}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.Organization.ClaudeTag.SlackChannels.List(
      new() { SlackWorkspaceID = "T01ABCD2EFG" }
  );

  await foreach (var channel in page.Paginate())
  {
      Console.WriteLine($"{channel.ID}: {channel.Slack.ChannelID}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  channels := client.Beta.Organization.ClaudeTag.SlackChannels.ListAutoPaging(
  	context.Background(),
  	anthropic.BetaOrganizationClaudeTagSlackChannelListParams{
  		SlackWorkspaceID: "T01ABCD2EFG",
  	},
  )

  for channels.Next() {
  	channel := channels.Current()
  	fmt.Printf("%s: %s\n", channel.ID, channel.Slack.ChannelID)
  }
  if err := channels.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.slackchannels.SlackChannelListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = SlackChannelListParams.builder()
          .slackWorkspaceId("T01ABCD2EFG")
          .build();
      var channels = client.beta().organization().claudeTag().slackChannels().list(params);

      for (var channel : channels.autoPager()) {
          IO.println(channel.id() + ": " + channel.slack().channelId());
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $channels = $client->beta->organization->claudeTag->slackChannels->list(
      slackWorkspaceID: 'T01ABCD2EFG',
  );

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  foreach ($channels->pagingEachItem() as $channel) {
      echo "{$channel->id}: {$channel->slack->channelID}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  page = client.beta.organization.claude_tag.slack_channels.list(slack_workspace_id: "T01ABCD2EFG")

  page.auto_paging_each do |channel|
    puts "#{channel.id}: #{channel.slack.channel_id}"
  end
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  let client = Client::from_env()?;

  let params = SlackChannelListParams::new("T01ABCD2EFG");
  let mut channels = client
      .beta()
      .organization()
      .claude_tag()
      .slack_channels()
      .list(params)
      .auto_pager();

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  while let Some(channel) = channels.try_next().await? {
      println!("{}: {}", channel.id, channel.slack.channel_id);
  }
  ```
</CodeGroup>

Dengan `slack_channel_id` (java: `slackChannelId`; php: `slackChannelID`; csharp, go: `SlackChannelID`) ditambahkan, permintaan daftar [mencari satu channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#lookups) dan tidak melakukan paginasi. Permintaan tersebut mengabaikan cursor dan batas yang valid apa pun, dan responsnya tidak memiliki cursor.

## Batas laju

Setiap organisasi memiliki dua anggaran, dan semua kuncinya berbagi keduanya. Anggaran ini terpisah dari batas Admin API lainnya milik organisasi. Setiap anggaran mengizinkan lonjakan, lalu terisi kembali dengan laju yang stabil.

| Batas | Nilai | Saat mencapai batas |
| ----- | ----- | ----- |
| Pembacaan (setiap `GET`) | Lonjakan 120, lalu 2 per detik | `429 Too Many Requests` |
| Perubahan (setiap `POST` dan `DELETE`) | Lonjakan 60, lalu 1 per detik | `429 Too Many Requests` |

Permintaan untuk menyiapkan channel juga dapat mengembalikan `429` karena batas laju milik Slack sendiri. Setelah `429` apa pun, tunggu selama jumlah detik dalam header `retry-after`, lalu kirim ulang permintaan.

Setelah API memeriksa permintaan terhadap anggarannya, respons memiliki header berikut untuk anggaran tersebut, apa pun statusnya:

* `anthropic-ratelimit-requests-limit`
* `anthropic-ratelimit-requests-remaining`
* `anthropic-ratelimit-requests-reset`

Permintaan yang ditolak sebelum pemeriksaan tersebut tidak mendapatkan satu pun header tersebut, seperti dalam kasus-kasus berikut:

* Kunci, scope, atau header-nya salah.
* Organisasi Anda tidak memiliki API tersebut, sehingga [setiap permintaan mengembalikan `404`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#every-request-404).
* Organisasi Anda tidak diaktifkan untuk perubahan atau memiliki konfigurasi kepatuhan terbatas, sehingga mendapatkan [error akses](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#access-errors).

## Nilai yang tidak dikenali

Field berikut dapat memperoleh nilai baru kapan saja:

* `type` dari [kebijakan tamu](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#guest-policy) atau [mode balasan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#reply-mode)
* `type` dari [sumber pengaturan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#source-types) atau target Bundle
* `type` dari autentikasi kredensial atau tindakan entri domain
* `error.details.error_code` dari suatu error

Tulis kode Anda agar menerima nilai yang tidak dikenali sebagai string biasa alih-alih gagal karenanya. Untuk `error_code` yang tidak dikenali, tangani respons berdasarkan status HTTP-nya.
