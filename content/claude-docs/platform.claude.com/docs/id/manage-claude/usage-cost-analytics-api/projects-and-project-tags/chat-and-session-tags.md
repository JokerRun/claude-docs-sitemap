---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: d1d80ac922c80c6e263eed47c0adefb6f36be2cdebe24843e7f6d61513633487
---

---
title: Sertakan tag chat dan sesi dalam laporan
url: https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags
description: Laporkan penggunaan dan biaya Claude Enterprise berdasarkan tag, seperti kode biaya, di seluruh proyek, chat, dan sesi.
featureMetadata:
  status: beta
  betaHeader: analytics-usage-cost-2026-08-24
---

“Chat and session tags” (tag chat dan sesi) memberi label pada pekerjaan di luar proyek claude.ai, yaitu di chat serta di sesi Claude Code dan Cowork. Laporan [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api) dapat menghitung pekerjaan tersebut bersama dengan proyek Anda. Laporan ini berstatus beta untuk organisasi Claude Enterprise yang memenuhi syarat.

## Kapan menggunakan tag chat dan sesi

Gunakan tag chat dan sesi ketika Anda:

* Membebankan biaya kembali ke departemen atau klien, dan sebagian pekerjaan mereka tidak berada dalam proyek
* Ingin mengetahui siapa yang memiliki penggunaan yang tidak ditetapkan ke departemen mana pun

Untuk menghitung hanya tag proyek, gunakan [laporan berdasarkan tag proyek](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags).

## Cara kerja tag chat dan sesi

Sebuah proyek memiliki tag `cost_code` yang disetel ke `CC-4410` dan berbiaya $200 USD. Sebuah chat di luar proyek tersebut memiliki tag yang sama dan berbiaya $50 USD. Dengan tag chat dan sesi, total untuk `CC-4410` adalah $250 USD. Laporan berdasarkan tag proyek menampilkan $200 USD dan mencantumkan sisanya tanpa nilai.

Penggunaan dalam proyek dihitung ke nilai proyek tersebut. Penggunaan di luar proyek dihitung ke nilai pada chat atau sesinya.

## Sebelum Anda memulai

Anda memerlukan hal berikut:

* **Akses, kunci tag, dan kunci Analytics API:** Selesaikan [prasyarat untuk laporan berdasarkan tag proyek](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags#before-you-begin). Proyek yang diberi tag bersifat opsional.
* **Tag yang dapat ditambahkan anggota ke chat dan sesi:** Di [halaman tag](https://claude.ai/admin-settings/tags) di claude.ai, pemilik menyetel pengaturan **Chats and sessions** pada tag ke **Optional** atau **Required**.

Anggota kemudian dapat [memberi tag pada chat atau sesi](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags) yang tidak berada dalam proyek.

## Mendapatkan biaya satu bulan berdasarkan tag

Kelompokkan berdasarkan `tags.claude_apps[cost_code]` untuk mendapatkan biaya Desember untuk setiap nilai `cost_code` di seluruh proyek, chat, dan sesi. Ganti `cost_code` dengan kunci tag Anda sendiri di mana pun ia muncul. Biarkan `claude_apps` seperti yang tertulis. Setel `ANTHROPIC_API_KEY` ke kunci Analytics API Anda.

<CodeGroup>
  ```bash cURL
  curl -g "https://api.anthropic.com/v1/organizations/analytics/cost?\
  starting_at=2026-12-01T00:00:00Z&\
  ending_at=2027-01-01T00:00:00Z&\
  group_by[]=tags.claude_apps[cost_code]&\
  limit=1000" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: analytics-usage-cost-2026-08-24" \
    -H "x-api-key: $ANTHROPIC_API_KEY"
  ```

  ```bash CLI
  ant beta:organization:analytics:cost list \
    --starting-at 2026-12-01T00:00:00Z \
    --ending-at 2027-01-01T00:00:00Z \
    --group-by 'tags.claude_apps[cost_code]' \
    --limit 1000
  ```

  ```python Python
  client = anthropic.Anthropic()

  rows = client.beta.organization.analytics.cost.list(
      starting_at="2026-12-01T00:00:00Z",
      ending_at="2027-01-01T00:00:00Z",
      group_by=["tags.claude_apps[cost_code]"],
      limit=1000,
  )

  for row in rows:
      tags = row.group.tags or {}
      cost_code = tags.get("claude_apps", {}).get("cost_code")
      print(f"{cost_code}: {row.cost.amount} cents")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const rows = await client.beta.organization.analytics.cost.list({
    starting_at: "2026-12-01T00:00:00Z",
    ending_at: "2027-01-01T00:00:00Z",
    group_by: ["tags.claude_apps[cost_code]"],
    limit: 1000
  });

  for await (const row of rows) {
    const costCode = row.group.tags?.claude_apps?.cost_code;
    console.log(`${costCode}: ${row.cost.amount} cents`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.Organization.Analytics.Cost.List(
      new()
      {
          StartingAt = DateTimeOffset.Parse("2026-12-01T00:00:00Z"),
          EndingAt = DateTimeOffset.Parse("2027-01-01T00:00:00Z"),
          GroupBy = ["tags.claude_apps[cost_code]"],
          Limit = 1000,
      }
  );

  await foreach (var row in page.Paginate())
  {
      var costCode = row.Group.Tags?.GetValueOrDefault("claude_apps")?.GetValueOrDefault("cost_code");
      // Baris tanpa nilai tag mencetak kode biaya kosong
      Console.WriteLine($"{costCode}: {row.Cost.Amount} cents");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  rows := client.Beta.Organization.Analytics.Cost.ListAutoPaging(
  	context.Background(),
  	anthropic.BetaOrganizationAnalyticsCostListParams{
  		StartingAt: time.Date(2026, time.December, 1, 0, 0, 0, 0, time.UTC),
  		EndingAt:   anthropic.Time(time.Date(2027, time.January, 1, 0, 0, 0, 0, time.UTC)),
  		GroupBy:    []anthropic.BetaAnalyticsCostGroupBy{"tags.claude_apps[cost_code]"},
  		Limit:      anthropic.Int(1000),
  	},
  )

  for rows.Next() {
  	row := rows.Current()
  	costCode := row.Group.Tags["claude_apps"]["cost_code"]
  	// Baris tanpa nilai tag mencetak kode biaya kosong
  	fmt.Printf("%s: %s cents\n", costCode, row.Cost.Amount)
  }
  if err := rows.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.organization.analytics.cost.CostListParams;
  import java.time.OffsetDateTime;
  import java.util.Map;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = CostListParams.builder()
          .startingAt(OffsetDateTime.parse("2026-12-01T00:00:00Z"))
          .endingAt(OffsetDateTime.parse("2027-01-01T00:00:00Z"))
          .addGroupBy("tags.claude_apps[cost_code]")
          .limit(1000)
          .build();
      var rows = client.beta().organization().analytics().cost().list(params);

      for (var row : rows.autoPager()) {
          var costCode = row.group().tags()
              .map(tags -> tags._additionalProperties().get("claude_apps"))
              .map(values -> values.convert(Map.class))
              .map(values -> values.get("cost_code"))
              .orElse(null);
          IO.println(costCode + ": " + row.cost().amount() + " cents");
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $rows = $client->beta->organization->analytics->cost->list(
      startingAt: new \DateTimeImmutable('2026-12-01T00:00:00Z'),
      endingAt: new \DateTimeImmutable('2027-01-01T00:00:00Z'),
      groupBy: ['tags.claude_apps[cost_code]'],
      limit: 1000,
  );

  foreach ($rows->pagingEachItem() as $row) {
      $costCode = $row->group->tags['claude_apps']['cost_code'] ?? null;
      // Baris tanpa nilai tag mencetak kode biaya yang kosong
      echo "{$costCode}: {$row->cost->amount} cents\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  page = client.beta.organization.analytics.cost.list(
    starting_at: Time.utc(2026, 12, 1),
    ending_at: Time.utc(2027, 1, 1),
    group_by: ["tags.claude_apps[cost_code]"],
    limit: 1000
  )

  page.auto_paging_each do |row|
    cost_code = row.group.tags&.dig(:claude_apps, :cost_code)
    # Baris tanpa nilai tag mencetak kode biaya kosong
    puts "#{cost_code}: #{row.cost.amount} cents"
  end
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  use anthropic::{Timestamp, types::beta::organization::analytics::cost::CostListParams};

  let client = anthropic::Client::from_env()?;

  let params = CostListParams::builder()
      .starting_at(Timestamp::try_from("2026-12-01T00:00:00Z")?)
      .ending_at(Timestamp::try_from("2027-01-01T00:00:00Z")?)
      .add_group_by("tags.claude_apps[cost_code]")
      .limit(1000)
      .build();
  let mut rows = client
      .beta()
      .organization()
      .analytics()
      .cost()
      .list(params)
      .auto_pager();

  while let Some(row) = rows.try_next().await? {
      let tags = row.group.tags.unwrap_or_default();
      let cost_code = tags
          .get("claude_apps")
          .and_then(|values| values.get("cost_code")?.as_deref())
          .unwrap_or("none");
      println!("{cost_code}: {} cents", row.cost.amount);
  }
  ```
</CodeGroup>

Respons memiliki satu baris untuk setiap nilai tag yang memiliki penggunaan atau biaya, ditambah satu baris untuk penggunaan tanpa nilai. `group` pada sebuah baris berisi nilainya:

```json
{ "tags": { "claude_apps": { "cost_code": "CC-4410" } } }
```

Jumlah dinyatakan dalam sen. Panduan laporan berdasarkan tag proyek menjelaskan [apa saja yang termasuk dalam jumlah dan cara mendapatkan setiap halaman](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags#request-the-report).

## Mengubah cakupan laporan

Mulailah dari permintaan yang sama, lalu ubah sebagai berikut:

| Untuk mendapatkan | Ubah |
| ----- | ----- |
| Bagian biaya setiap nilai yang berasal dari proyek | Kelompokkan juga berdasarkan `claude_project_id`. Untuk setiap nilai, jumlahkan baris-baris yang memiliki ID proyek. |
| Siapa yang memiliki penggunaan tanpa nilai tag | Kelompokkan berdasarkan `actor` sebagai pengganti tag, dan tambahkan [filter `claude_apps`](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#chat-and-session-tags) dengan nilai kosong. Dalam URL, itu adalah `tags[claude_apps][cost_code][]=`. |

Sebelum Anda mengubah rentang atau menambahkan dimensi lain, periksa [batasan pengelompokan berdasarkan `tags.claude_apps`](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#limits-on-grouping-by-claude-apps).

## Pertimbangan

[Pertimbangan untuk laporan berdasarkan tag proyek](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags#considerations) juga berlaku di sini. Rencanakan juga hal-hal berikut:

* **Penggunaan sebelumnya:** Penggunaan tetap mempertahankan nilainya jika seseorang kemudian mengubah tag atau memindahkan chat atau sesi ke dalam atau ke luar proyek. [Sebagian penggunaan lama](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#which-usage-can-change-projects) merupakan pengecualian setelah pemindahan.
* **Biaya tanpa nilai:** Sebagian biaya [tidak memiliki nilai tag](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting#claude-apps-value-is-null), bahkan untuk anggota yang memberi tag pada semua pekerjaannya.
* **Nilai tidak dikenal:** Nilai yang [diawali dengan `anthropic:unknown`](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting#a-tag-value-starts-with-anthropic-unknown) bukan salah satu nilai tag tersebut.
