---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 9111675c29f562eb4018198efdabd1fdc9172c51fddc09b0ca159e29045889c0
---

---
title: Melaporkan penggunaan dan biaya berdasarkan proyek dan tag proyek
url: https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags
description: Lacak pengeluaran berdasarkan proyek atau kode biaya. Rinci penggunaan dan biaya Claude Enterprise berdasarkan proyek claude.ai atau berdasarkan tag proyek.
featureMetadata:
  status: beta
  betaHeader: analytics-usage-cost-2026-08-24
---

Misalkan setiap departemen membayar pekerjaan di proyek claude.ai miliknya sendiri, dan Anda memerlukan pengeluaran bulan lalu untuk setiap proyek beserta kode biayanya. Laporan [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api) yang dikelompokkan berdasarkan proyek dan “project tag” (tag proyek) memberi Anda keduanya. Tag proyek adalah label yang dipasang organisasi Anda pada sebuah proyek claude.ai. Tag proyek memiliki “tag key” (kunci tag), seperti `cost_code`, dan sebuah nilai, seperti `CC-4410`.

## Kapan menggunakan laporan berdasarkan proyek dan tag proyek

Gunakan laporan berdasarkan proyek dan tag proyek ketika Anda:

* Membebankan pekerjaan di proyek Anda kembali ke pusat biaya, nomor klien-perkara, atau kode lainnya
* Ingin mengetahui proyek mana yang paling mahal
* Memerlukan angka hanya untuk satu proyek atau satu kode
* Memuat penggunaan dan biaya untuk setiap proyek ke dalam sistem Anda sendiri

Gunakan cara lain ketika Anda:

* Menginginkan total atau file CSV tanpa menulis kode: halaman [pengeluaran berdasarkan proyek atau tag](https://claude.ai/admin-settings/usage/projects) di claude.ai, untuk periode yang ditawarkannya
* Menginginkan total yang mencakup tag pada chat dan sesi, seperti total di halaman pengeluaran: [Sertakan tag chat dan sesi dalam laporan](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags)
* Ingin menetapkan batas pengeluaran pada setiap anggota: [Spend Limits API](https://platform.claude.com/docs/id/manage-claude/spend-limits-api)

Laporan ini hanya untuk organisasi Claude Enterprise. Dalam organisasi Claude Console, rinci biaya berdasarkan workspace dengan [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api).

## Cara kerja laporan berdasarkan proyek dan tag proyek

Anda dapat mengelompokkan laporan berdasarkan proyek, berdasarkan tag proyek, atau keduanya. Jika dikelompokkan berdasarkan keduanya, laporan memiliki satu baris untuk setiap kombinasi proyek dan nilai yang memiliki penggunaan atau biaya. Misalnya, laporan satu bulan dapat memiliki baris-baris berikut, yang ditampilkan dengan nama sebagai pengganti ID proyek:

| Proyek | `cost_code` | Biaya (USD) |
| ----- | ----- | ----- |
| Analisis pasar | `CC-4410` | $864 |
| `null` | `null` | $500 |
| Tinjauan kontrak | `CC-4410` | $300 |
| Pindahan kantor | `null` | $150 |

`null` menandai penggunaan yang tidak memiliki proyek atau tidak memiliki nilai. Jika dikelompokkan hanya berdasarkan `cost_code`, bulan yang sama memiliki dua baris: $1.164 USD untuk `CC-4410` dan $650 USD untuk `null`.

Penggunaan dihitung ke nilai yang dimiliki proyeknya saat penggunaan terjadi, sehingga menetapkan, mengubah, atau menghapus tag proyek tidak memindahkan penggunaan sebelumnya. Hanya tag milik proyek itu sendiri yang dihitung: penggunaan di luar proyek tidak memiliki nilai tag dalam laporan ini, meskipun chat atau sesinya memiliki tag.

## Sebelum Anda memulai

Anda memerlukan hal-hal berikut:

* **Akses ke tag proyek:** [Track spend by cost code with project tags](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags) menjelaskan siapa yang memiliki akses, cara menyiapkan tag, dan produk mana yang mencatat proyek.
* **Kunci tag:** Ini adalah nama tag di [halaman tag](https://claude.ai/admin-settings/tags) di bawah **Pengaturan organisasi** di claude.ai, dalam huruf kecil dan dengan garis bawah untuk setiap spasi. Misalnya, untuk **Cost code**, gunakan `cost_code`.
* **Proyek yang diberi tag:** Tetapkan tag pada proyek Anda di claude.ai atau [melalui Admin API](https://platform.claude.com/docs/id/manage-claude/project-tags#tag-a-project).
* **Kunci Analytics API dengan cakupan `read:analytics`:** Pemilik utama Anda [mengaktifkan Analytics API dan membuat kuncinya](https://platform.claude.com/docs/id/manage-claude/analytics-api#get-access-to-the-claude-enterprise-analytics-api). [Kunci organisasi induk](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#if-you-use-a-parent-organizations-key) tidak dapat membuat laporan berdasarkan tag proyek.
* **SDK atau CLI `ant` terbaru, jika Anda menggunakannya:** Lihat [SDK klien](https://platform.claude.com/docs/id/cli-sdks-libraries/overview#client-sdks) atau [instalasi CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#installation).

Contoh ini membaca kunci Analytics API dari variabel lingkungan `ANTHROPIC_API_KEY`.

## Mendapatkan biaya satu bulan berdasarkan proyek dan tag proyek

Dapatkan biaya bulan November berdasarkan proyek dan nilai `cost_code`, lalu cocokkan ID proyek dengan nama.

### Meminta laporan

Sebelum Anda mengirim permintaan, ganti `cost_code`, di mana pun ia muncul, dengan kunci tag Anda sendiri, dan biarkan `claude_project` seperti yang tertulis. Untuk bulan lain, ubah kedua tanggal.

<CodeGroup>
  ```bash cURL
  curl -g "https://api.anthropic.com/v1/organizations/analytics/cost?\
  starting_at=2026-11-01T00:00:00Z&\
  ending_at=2026-12-01T00:00:00Z&\
  group_by[]=claude_project_id&\
  group_by[]=tags.claude_project[cost_code]&\
  limit=1000" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: analytics-usage-cost-2026-08-24" \
    -H "x-api-key: $ANTHROPIC_API_KEY"
  ```

  ```bash CLI
  ant beta:organization:analytics:cost list \
    --starting-at 2026-11-01T00:00:00Z \
    --ending-at 2026-12-01T00:00:00Z \
    --group-by claude_project_id \
    --group-by 'tags.claude_project[cost_code]' \
    --limit 1000
  ```

  ```python Python
  client = anthropic.Anthropic()

  rows = client.beta.organization.analytics.cost.list(
      starting_at="2026-11-01T00:00:00Z",
      ending_at="2026-12-01T00:00:00Z",
      group_by=["claude_project_id", "tags.claude_project[cost_code]"],
      limit=1000,
  )

  for row in rows:
      tags = row.group.tags or {}
      cost_code = tags.get("claude_project", {}).get("cost_code")
      print(f"{row.group.claude_project_id}, {cost_code}: {row.cost.amount}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const rows = await client.beta.organization.analytics.cost.list({
    starting_at: "2026-11-01T00:00:00Z",
    ending_at: "2026-12-01T00:00:00Z",
    group_by: ["claude_project_id", "tags.claude_project[cost_code]"],
    limit: 1000
  });

  for await (const row of rows) {
    const costCode = row.group.tags?.claude_project?.cost_code;
    console.log(`${row.group.claude_project_id}, ${costCode}: ${row.cost.amount}`);
  }
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.Analytics.Cost;

  AnthropicClient client = new();

  var page = await client.Beta.Organization.Analytics.Cost.List(
      new()
      {
          StartingAt = DateTimeOffset.Parse("2026-11-01T00:00:00Z"),
          EndingAt = DateTimeOffset.Parse("2026-12-01T00:00:00Z"),
          GroupBy = [BetaAnalyticsCostGroupBy.ClaudeProjectID, "tags.claude_project[cost_code]"],
          Limit = 1000,
      }
  );

  await foreach (var row in page.Paginate())
  {
      var costCode = row.Group.Tags
          ?.GetValueOrDefault("claude_project")
          ?.GetValueOrDefault("cost_code");
      Console.WriteLine($"{row.Group.ClaudeProjectID}, {costCode}: {row.Cost.Amount}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  rows := client.Beta.Organization.Analytics.Cost.ListAutoPaging(
  	context.Background(),
  	anthropic.BetaOrganizationAnalyticsCostListParams{
  		StartingAt: time.Date(2026, time.November, 1, 0, 0, 0, 0, time.UTC),
  		EndingAt:   anthropic.Time(time.Date(2026, time.December, 1, 0, 0, 0, 0, time.UTC)),
  		GroupBy: []anthropic.BetaAnalyticsCostGroupBy{
  			anthropic.BetaAnalyticsCostGroupByClaudeProjectID,
  			"tags.claude_project[cost_code]",
  		},
  		Limit: anthropic.Int(1000),
  	},
  )

  for rows.Next() {
  	row := rows.Current()
  	costCode := row.Group.Tags["claude_project"]["cost_code"]
  	fmt.Printf("%s, %s: %s\n", row.Group.ClaudeProjectID, costCode, row.Cost.Amount)
  }
  if err := rows.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.organization.analytics.cost.BetaAnalyticsCostGroupBy;
  import com.anthropic.models.beta.organization.analytics.cost.CostListParams;
  import java.time.OffsetDateTime;
  import java.util.Map;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = CostListParams.builder()
          .startingAt(OffsetDateTime.parse("2026-11-01T00:00:00Z"))
          .endingAt(OffsetDateTime.parse("2026-12-01T00:00:00Z"))
          .addGroupBy(BetaAnalyticsCostGroupBy.CLAUDE_PROJECT_ID)
          .addGroupBy("tags.claude_project[cost_code]")
          .limit(1000)
          .build();
      var rows = client.beta().organization().analytics().cost().list(params);

      for (var row : rows.autoPager()) {
          var costCode = row.group().tags()
              .map(tags -> tags._additionalProperties().get("claude_project"))
              .map(project -> project.convert(Map.class))
              .map(project -> project.get("cost_code"))
              .orElse(null);
          var projectId = row.group().claudeProjectId().orElse(null);
          IO.println(projectId + ", " + costCode + ": " + row.cost().amount());
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $rows = $client->beta->organization->analytics->cost->list(
      startingAt: new \DateTimeImmutable('2026-11-01T00:00:00Z'),
      endingAt: new \DateTimeImmutable('2026-12-01T00:00:00Z'),
      groupBy: ['claude_project_id', 'tags.claude_project[cost_code]'],
      limit: 1000,
  );

  foreach ($rows->pagingEachItem() as $row) {
      $costCode = $row->group->tags['claude_project']['cost_code'] ?? null;
      echo "{$row->group->claudeProjectID}, {$costCode}: {$row->cost->amount}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  page = client.beta.organization.analytics.cost.list(
    starting_at: Time.utc(2026, 11, 1),
    ending_at: Time.utc(2026, 12, 1),
    group_by: [:claude_project_id, "tags.claude_project[cost_code]"],
    limit: 1000
  )

  page.auto_paging_each do |row|
    cost_code = row.group.tags&.dig(:claude_project, :cost_code)
    puts "#{row.group.claude_project_id}, #{cost_code}: #{row.cost.amount}"
  end
  ```
</CodeGroup>

Daftar `data` dalam respons berisi baris-baris. Berikut adalah satu baris, dengan `group` disingkat:

```json
{
  "starting_at": "2026-11-01T00:00:00Z",
  "ending_at": "2026-12-01T00:00:00Z",
  "group": {
    ...,
    "claude_project_id": "claude_proj_01KGp4eZNug9ri4kE35RSppq",
    ...,
    "tags": {
      "claude_project": {
        "cost_code": "CC-4410"
      }
    },
    ...
  },
  "cost": {
    "currency": "USD",
    "amount": "86400.000000",
    "list_amount": "96000.000000",
    "requests": 3120
  }
}
```

Jumlah berupa string desimal dalam sen, sehingga `"86400.000000"` adalah $864,00 USD. Setiap baris memiliki dua jumlah:

* `amount` adalah biaya setelah diskon dan sebelum kredit apa pun. Gunakan untuk membebankan biaya ke departemen. Jumlah ini mungkin tidak sesuai dengan faktur Anda.
* `list_amount` adalah biaya berdasarkan harga daftar.

Pada paket Enterprise berbasis seat, kedua jumlah tersebut tidak mencakup penggunaan yang ditanggung oleh seat.

SDK dan CLI `ant` meminta setiap halaman untuk Anda. Dengan cURL, minta setiap halaman sendiri. Untuk mendapatkan setiap baris, kirim permintaan yang sama lagi dengan `page` ditetapkan ke nilai `next_page` dari respons hingga `has_more`-nya bernilai `false`.

### Mencocokkan ID proyek dengan nama

Laporan menampilkan proyek sebagai ID, bukan nama. Untuk mendapatkan nama proyek untuk bulan November, panggil endpoint Claude Enterprise Analytics API yang sesuai dengan ID tersebut, dengan kunci Analytics API yang sama. Kirim `starting_date=2026-11-01` dan `ending_date=2026-12-01`; tanggal akhir ini bersifat eksklusif.

| ID diawali dengan | Endpoint |
| ----- | ----- |
| `claude_proj_` | [Get Chat Project Usage](https://platform.claude.com/docs/id/api/beta/organization/analytics/apps/chat/projects/list) |
| `chan_`, untuk [pengalaman Projects baru](https://code.claude.com/docs/id/claude-projects) | [Get Project Usage](https://platform.claude.com/docs/id/api/beta/organization/analytics/projects/list) |

Kedua endpoint menggunakan paginasi, jadi kirim setiap permintaan lagi dengan `page` ditetapkan ke `next_page` hingga `next_page` bernilai `null`. SDK dan CLI `ant` dapat melakukan ini untuk Anda.

Cocokkan `claude_project_id` (java: `claudeProjectId`; php: `claudeProjectID`; csharp, go: `ClaudeProjectID`) dari setiap baris laporan dengan `project_id` (java: `projectId`; php: `projectID`; csharp, go: `ProjectID`) dalam respons, lalu baca `project_name` (java, php: `projectName`; csharp, go: `ProjectName`)-nya. Kedua endpoint dapat menyisakan [proyek tanpa nama](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting#a-project-has-no-name).

## Memeriksa hasil

Kirim contoh permintaan lagi dengan kedua nilai group-by dihilangkan. Permintaan ini mengembalikan satu baris yang menjumlahkan seluruh rentang. Selain pembulatan pada beberapa digit desimal terakhir, nilai `amount` (csharp, go: `Amount`) pada semua baris laporan, dari setiap halaman, berjumlah sama dengan total itu. Jika tidak, cari tahu mengapa [jumlah baris tidak sesuai](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting#if-the-rows-dont-add-up).

## Mengubah cakupan laporan

Mulailah dari permintaan yang sama, dan ubah satu bagiannya:

| Untuk mendapatkan | Ubah |
| ----- | ----- |
| Satu total untuk setiap nilai tag proyek | Hilangkan nilai group-by `claude_project_id`. |
| Satu total untuk setiap proyek | Hilangkan nilai group-by `tags.claude_project[cost_code]`. |
| Hanya baris-baris untuk satu proyek atau satu kode | Tambahkan [filter proyek atau tag proyek](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#group-and-filter-parameters). |
| Baris terpisah untuk setiap hari | Tetapkan `time_bucket_width` (java, php: `timeBucketWidth`; csharp, go: `TimeBucketWidth`) ke `1d`. |
| Penggunaan token | Kirim parameter yang sama ke [endpoint penggunaan](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api#usage-endpoint). Baris-barisnya memiliki `usage` (csharp, go: `Usage`) sebagai pengganti `cost` (csharp, go: `Cost`). |

Seperti contoh permintaan, masing-masing permintaan ini dapat mencakup hingga 31 hari. [Batasan pengelompokan berdasarkan proyek atau tag proyek](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#limits-on-grouping) mencakup time bucket yang lebih pendek dan dimensi lainnya.

## Pertimbangan

Sebelum Anda membebankan biaya kembali berdasarkan laporan ini, rencanakan hal-hal berikut:

* **Biaya tanpa proyek:** Laporan mencantumkan sebagian biaya tanpa proyek, seperti sebagian biaya dari setiap proses Research di claude.ai dan sebagian besar penggunaan dari sebelum pelaporan berdasarkan proyek tersedia untuk organisasi Anda. Lihat [isi baris tanpa proyek](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting#rows-with-no-project-or-tag-value).
* **Waktu pemberian tag proyek:** Beri tag pada proyek sebelum pekerjaan dimulai di dalamnya. Panduan tag proyek menjelaskan [kapan laporan menampilkan tag proyek](https://platform.claude.com/docs/id/manage-claude/project-tags/rules-and-limits#when-reports-show-a-tag).
* **Bulan yang telah berlalu:** Total suatu bulan yang telah berlalu untuk sebuah proyek atau nilai tag dapat berubah, meskipun jumlah baris-barisnya sesuai, dan tidak ada tanggal tetap yang menandainya sebagai final. Simpan laporan setiap bulan, lalu minta laporan bulan tersebut lagi di kemudian hari untuk melihat apakah [baris-barisnya berubah](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting#a-past-months-rows-changed).
* **Proyek dan tag yang dilaporkan sendiri:** Orang-orang memilih proyek untuk pekerjaan mereka dan tag pada proyek tersebut. Claude tidak memeriksa apakah pekerjaan tersebut memang termasuk dalam proyek atau tag itu.
* **Proyek hasil upgrade:** Laporan dapat mencantumkan proyek yang telah [di-upgrade ke pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#if-a-project-was-upgraded) di bawah dua ID, sehingga proyek tersebut dapat memiliki dua baris.

## Ketersediaan

Pengelompokan berdasarkan proyek dan pengelompokan berdasarkan tag proyek masih dalam tahap beta dan hanya tersedia untuk organisasi Claude Enterprise yang memiliki akses ke tag proyek.

## Selengkapnya tentang laporan berdasarkan proyek dan tag proyek

<CardGroup cols={2}>
  <Card title="Memecahkan masalah laporan berdasarkan proyek dan tag proyek" icon="wrench" href="https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting">
    Cocokkan error atau baris yang tidak terduga dengan penyebabnya
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Aturan dan batasan untuk laporan berdasarkan proyek dan tag proyek" icon="list" href="https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits">
    Cari parameter grup dan filter, batasan, serta kasus khusus
  </Card>
</CardGroup>

## Topik terkait

<CardGroup cols={2}>
  <Card title="Mengklasifikasikan penggunaan dan biaya Claude Enterprise dengan tag proyek" icon="key" href="https://platform.claude.com/docs/id/manage-claude/project-tags">
    Tetapkan tag proyek dari sistem Anda sendiri melalui Admin API
  </Card>
</CardGroup>
