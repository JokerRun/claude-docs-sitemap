---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/project-tags
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: d68ae883344e0247bee11561d5be8949a41be2584e6b33ed5fca0f943bff744d
---

---
title: Mengklasifikasikan penggunaan dan biaya Claude Enterprise dengan tag proyek
url: https://platform.claude.com/docs/id/manage-claude/project-tags
description: Lacak pengeluaran berdasarkan pusat biaya atau kategori lainnya. Beri tag pada proyek claude.ai melalui Admin API, dan laporan akan mengelompokkan penggunaan dan biaya Claude Enterprise Anda berdasarkan tag proyek.
featureMetadata:
  status: beta
  betaHeader: ce-project-tags-2026-10-09
---

Misalkan tim keuangan Anda menanyakan ke pusat biaya mana pengeluaran setiap proyek dibebankan. “Project tag” (tag proyek) adalah label yang dipasang organisasi Anda pada proyek claude.ai, seperti `cost_code` yang diatur ke `CC-4410`. Tag proyek memungkinkan Anda mengklasifikasikan penggunaan dan biaya Claude Enterprise berdasarkan kode yang sudah digunakan organisasi Anda. Admin API memungkinkan sistem Anda sendiri mengaturnya.

## Kapan menggunakan tag proyek

Gunakan tag proyek saat Anda:

* Perlu membebankan pengeluaran Claude ke pusat biaya, nomor klien-perkara, atau kode lainnya
* Menginginkan satu total untuk sekelompok proyek
* Menyimpan kode Anda di sistem lain dan ingin claude.ai sesuai dengannya
* Memiliki terlalu banyak proyek untuk diberi tag secara manual di claude.ai

Gunakan cara lain saat Anda:

* Ingin menetapkan batas pengeluaran untuk setiap anggota: [Spend Limits API](https://platform.claude.com/docs/id/manage-claude/spend-limits-api)
* Ingin mengubah pengaturan Claude di Slack, yang tidak terkait dengan tag proyek: [Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api)

Tag proyek ditujukan untuk organisasi Claude Enterprise. Dalam organisasi Claude Console, rinci biaya berdasarkan workspace dengan [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api).

## Cara kerja tag proyek

Tag proyek memiliki dua bagian:

* **“Tag key” (kunci tag):** Kategori yang Anda laporkan, seperti `cost_code`. Di claude.ai, kunci tag disebut tag.
* **Nilai:** Kode itu sendiri, seperti `CC-4410`. Kunci tag menerima nilai valid apa pun atau hanya nilai di daftar yang dipertahankannya.

Sebuah proyek dapat memiliki beberapa tag proyek, dengan satu nilai untuk setiap kunci tag.

<Frame>
  ![Seorang pemilik membuat tag key (kunci tag), sistem Anda mengatur nilai setiap proyek, dan laporan menjumlahkan penggunaan dan biaya berdasarkan nilai](https://platform.claude.com/docs/id/images/project-tags-how-they-work.svg)

  Diagram berjalan dari kiri ke kanan dalam tiga kolom. Di kolom pertama, seorang pemilik organisasi membuat kunci tag cost\_code dan team di claude.ai. Sebuah panah mengarah ke bawah ke sistem Anda, yang mengatur nilai setiap proyek melalui Admin API. Panah-panah mengarah dari sistem Anda ke tiga proyek di kolom kedua. Analisis pasar memiliki cost\_code CC-4410 dan team research. Tinjauan kontrak memiliki cost\_code CC-4410 dan team legal. Rencana perekrutan memiliki cost\_code CC-2075 dan team people. Kolom ketiga adalah laporan yang dikelompokkan berdasarkan cost\_code. Panah dari Analisis pasar dan Tinjauan kontrak mengarah ke satu total, CC-4410. Sebuah panah dari Rencana perekrutan mengarah ke total kedua, CC-2075.
</Frame>

Penggunaan dalam sebuah proyek dihitung terhadap nilai yang dimiliki proyek tersebut saat penggunaan terjadi. Untuk tugas-tugas yang tidak dapat dilakukan Admin API, lihat [Apa yang tetap di claude.ai](https://platform.claude.com/docs/id/manage-claude/project-tags/rules-and-limits#what-stays-in-claude-ai).

## Sebelum Anda memulai

Anda memerlukan hal-hal berikut:

* **Akses ke tag proyek:** Lihat [Ketersediaan tag proyek](https://platform.claude.com/docs/id/manage-claude/project-tags#availability).

* **Sebuah kunci tag:** Seorang pemilik organisasi membuatnya di [halaman tag](https://claude.ai/admin-settings/tags) di bawah **Pengaturan organisasi** di claude.ai.

* **Sebuah kunci Admin API Enterprise:** Pemilik utama Anda membuatnya di claude.ai dalam organisasi yang menampung proyek-proyek tersebut. Lihat [Membuat kunci untuk organisasi Claude Enterprise](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization). Anda tidak dapat menambahkan scope ke kunci Admin API di kemudian hari, jadi mintalah setiap scope yang Anda perlukan:

  * `read:project_tags` untuk permintaan `GET` dan `write:project_tags` untuk permintaan `POST`
  * `read:analytics` jika Anda berencana mendapatkan ID proyek dari Analytics API (lihat [Sumber ID proyek](https://platform.claude.com/docs/id/manage-claude/project-tags/project-ids#sources-of-project-ids))

* **Beta `ce-project-tags-2026-10-09`:** Kirimkan dalam [header beta](https://platform.claude.com/docs/id/api/beta-headers) pada setiap permintaan ke endpoint ini. SDK dan CLI `ant` mengirimkannya untuk Anda.

* **SDK atau CLI `ant` versi terbaru, jika Anda menggunakannya:** Lihat [SDK klien](https://platform.claude.com/docs/id/cli-sdks-libraries/overview#client-sdks) atau [Instalasi CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#installation).

Contoh-contoh membaca kunci Admin API dari variabel lingkungan `ANTHROPIC_API_KEY`.

## Memberi tag pada proyek

Cari kunci tag, tambahkan nilai Anda jika kunci tag memerlukannya, temukan ID proyek, lalu atur tag. Laporan kemudian menghitung penggunaan proyek di bawah nilai tersebut.

### Mencantumkan kunci tag Anda

Permintaan ini mencantumkan kunci tag aktif organisasi Anda, dimulai dari yang terbaru:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/apps/project_tag_keys" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: ce-project-tags-2026-10-09"
  ```

  ```bash CLI
  ant beta:organization:apps:project-tag-keys list
  ```

  ```python Python
  client = anthropic.Anthropic()

  for tag_key in client.beta.organization.apps.project_tag_keys.list():
      print(f"{tag_key.key}: {tag_key.id}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  for await (const tagKey of client.beta.organization.apps.projectTagKeys.list()) {
    console.log(`${tagKey.key}: ${tagKey.id}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.Organization.Apps.ProjectTagKeys.List();

  await foreach (var tagKey in page.Paginate())
  {
      Console.WriteLine($"{tagKey.Key}: {tagKey.ID}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  tagKeys := client.Beta.Organization.Apps.ProjectTagKeys.ListAutoPaging(
  	context.Background(),
  	anthropic.BetaOrganizationAppProjectTagKeyListParams{},
  )

  for tagKeys.Next() {
  	tagKey := tagKeys.Current()
  	fmt.Printf("%s: %s\n", tagKey.Key, tagKey.ID)
  }
  if err := tagKeys.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var tagKeys = client.beta().organization().apps().projectTagKeys().list();

  for (var tagKey : tagKeys.autoPager()) {
      IO.println(tagKey.key() + ": " + tagKey.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $tagKeys = $client->beta->organization->apps->projectTagKeys->list();

  foreach ($tagKeys->pagingEachItem() as $tagKey) {
      echo "{$tagKey->key}: {$tagKey->id}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  tag_keys = client.beta.organization.apps.project_tag_keys.list

  tag_keys.auto_paging_each do |tag_key|
    puts "#{tag_key.key}: #{tag_key.id}"
  end
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  let client = anthropic::Client::from_env()?;

  let params = ProjectTagKeyListParams::new();
  let mut tag_keys = client
      .beta()
      .organization()
      .apps()
      .project_tag_keys()
      .list(params)
      .auto_pager();

  while let Some(tag_key) = tag_keys.try_next().await? {
      println!("{}: {}", tag_key.key, tag_key.id);
  }
  ```
</CodeGroup>

Respons berisi satu objek untuk setiap kunci tag:

```json
{
  "data": [
    {
      "type": "project_tag_key",
      "id": "tkey_011CBw5RtN2mKq8sHbYx3LdZ",
      "key": "team",
      "allow_any_value": true,
      "created_at": "2026-11-12T16:40:09Z",
      "archived_at": null
    },
    {
      "type": "project_tag_key",
      "id": "tkey_011CApj74oBi3YEPAowfXi4W",
      "key": "cost_code",
      "allow_any_value": false,
      "created_at": "2026-11-06T18:02:00Z",
      "archived_at": null
    }
  ],
  "next_page": null
}
```

Anda menggunakan tiga dari field ini dalam tugas-tugas lainnya:

* **`key`:** Nama yang Anda kirim saat mengatur atau menghapus tag proyek.
* **`id`:** ID yang Anda kirim saat menambahkan nilai ke daftar milik kunci tag.
* **`allow_any_value`:** Nilai yang dapat dimiliki proyek. `false` hanya mengizinkan nilai yang ada di daftar milik kunci tag (**Predefined values only** di claude.ai). `true` mengizinkan nilai valid apa pun kecuali [nilai yang diarsipkan](https://platform.claude.com/docs/id/manage-claude/project-tags/rules-and-limits#if-a-tag-key-or-a-value-is-archived) (**Any value** di claude.ai).

Sebuah respons memuat hingga 20 kunci tag kecuali Anda meminta lebih banyak. Lihat [Daftar Kunci Tag Proyek](https://platform.claude.com/docs/id/api/beta/organization/apps/project_tag_keys/list).

### Menambahkan nilai ke daftar milik kunci tag

<Warning>
  Semua orang di organisasi Anda dapat melihat nama dan nilai kunci tag, jadi jangan cantumkan informasi sensitif di dalamnya.
</Warning>

Tambahkan nilai saat kunci tag hanya menerima nilai di daftarnya dan nilai Anda belum ada di sana. Kirimkan nilai tersebut dengan ID kunci tag:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/apps/project_tag_keys/tkey_011CApj74oBi3YEPAowfXi4W/values" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: ce-project-tags-2026-10-09" \
    -d '{"value": "CC-4410"}'
  ```

  ```bash CLI
  ant beta:organization:apps:project-tag-keys:values create \
    --project-tag-key-id tkey_011CApj74oBi3YEPAowfXi4W \
    --value CC-4410
  ```

  ```python Python
  client = anthropic.Anthropic()

  tag_value = client.beta.organization.apps.project_tag_keys.values.create(
      "tkey_011CApj74oBi3YEPAowfXi4W",
      value="CC-4410",
  )

  print(tag_value.value)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const tagValue = await client.beta.organization.apps.projectTagKeys.values.create(
    "tkey_011CApj74oBi3YEPAowfXi4W",
    { value: "CC-4410" }
  );

  console.log(tagValue.value);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var tagValue = await client.Beta.Organization.Apps.ProjectTagKeys.Values.Create(
      "tkey_011CApj74oBi3YEPAowfXi4W",
      new() { Value = "CC-4410" }
  );

  Console.WriteLine(tagValue.Value);
  ```

  ```go Go
  client := anthropic.NewClient()

  tagValue, err := client.Beta.Organization.Apps.ProjectTagKeys.Values.New(
  	context.Background(),
  	"tkey_011CApj74oBi3YEPAowfXi4W",
  	anthropic.BetaOrganizationAppProjectTagKeyValueNewParams{
  		Value: "CC-4410",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(tagValue.Value)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.apps.projecttagkeys.values.ValueCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = ValueCreateParams.builder()
          .projectTagKeyId("tkey_011CApj74oBi3YEPAowfXi4W")
          .value("CC-4410")
          .build();
      var tagValue = client.beta().organization().apps().projectTagKeys().values().create(params);

      IO.println(tagValue.value());
  }
  ```

  ```php PHP
  $client = new Client();

  $tagValue = $client->beta->organization->apps->projectTagKeys->values->create(
      projectTagKeyID: 'tkey_011CApj74oBi3YEPAowfXi4W',
      value: 'CC-4410',
  );

  echo "{$tagValue->value}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  tag_value = client.beta.organization.apps.project_tag_keys.values.create(
    "tkey_011CApj74oBi3YEPAowfXi4W",
    value: "CC-4410"
  )

  puts tag_value.value
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let params = ValueCreateParams::builder()
      .project_tag_key_id("tkey_011CApj74oBi3YEPAowfXi4W")
      .value("CC-4410")
      .build();
  let tag_value = client
      .beta()
      .organization()
      .apps()
      .project_tag_keys()
      .values()
      .create(params)
      .await?;

  println!("{}", tag_value.value);
  ```
</CodeGroup>

Respons berisi nilai sebagaimana adanya di daftar:

```json
{
  "type": "project_tag_value",
  "project_tag_key_id": "tkey_011CApj74oBi3YEPAowfXi4W",
  "value": "CC-4410",
  "created_at": "2026-12-01T17:15:42Z",
  "archived_at": null
}
```

Permintaan ini aman untuk diulang. Nilai yang sudah ada di daftar dikembalikan tanpa perubahan. Jika `archived_at` berisi timestamp, [nilai tersebut diarsipkan](https://platform.claude.com/docs/id/manage-claude/project-tags/rules-and-limits#if-a-tag-key-or-a-value-is-archived).

Setiap permintaan menambahkan satu nilai. Untuk menambahkan banyak nilai sekaligus, seorang pemilik dapat mengimpor file CSV dari [halaman tag](https://claude.ai/admin-settings/tags) di claude.ai.

### Menemukan ID proyek

Endpoint tag proyek tidak mencantumkan proyek. Tempat Anda menemukan ID bergantung pada jenis proyek yang Anda miliki dari dua jenis berikut:

* **Proyek dalam [pengalaman Projects baru](https://code.claude.com/docs/en/claude-projects):** Proyek tersebut adalah satu percakapan berkelanjutan tempat Claude mengoordinasikan pekerjaan terkait. ID-nya diawali dengan `chan_`. Siapa pun yang dapat membuka proyek tersebut dapat menyalin ID dari URL claude.ai-nya setelah `/project/` dan sebelum tanda tanya apa pun. Kirimkan ID tersebut di tempat contoh menampilkan ID `claude_proj_`.
* **Proyek klasik:** Proyek tersebut mengelompokkan chat. ID-nya diawali dengan `claude_proj_` dan bukan ID yang ada di URL claude.ai proyek tersebut. Dapatkan ID tersebut dari ekspor CSV di claude.ai, Analytics API, atau Compliance API.

Untuk apa yang diperlukan dan dicantumkan setiap sumber, serta untuk banyak ID sekaligus, lihat [Sumber ID proyek](https://platform.claude.com/docs/id/manage-claude/project-tags/project-ids#sources-of-project-ids).

### Mengatur tag proyek

Tag proyek hanya dihitung dalam laporan sejak saat Anda mengaturnya. Beri tag pada proyek sebelum pekerjaan dimulai di dalamnya.

Kirimkan nama kunci tag dan nilai dari setiap tag yang ingin Anda atur atau ubah:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/apps/projects/claude_proj_01KGp4eZNug9ri4kE35RSppq/tags" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: ce-project-tags-2026-10-09" \
    -d '{"tags": {"cost_code": "CC-4410", "team": "research"}}'
  ```

  ```bash CLI
  ant beta:organization:apps:projects:tags update \
    --claude-project-id claude_proj_01KGp4eZNug9ri4kE35RSppq \
    --tags '{cost_code: CC-4410, team: research}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  project_tags = client.beta.organization.apps.projects.tags.update(
      "claude_proj_01KGp4eZNug9ri4kE35RSppq",
      tags={"cost_code": "CC-4410", "team": "research"},
  )

  for key, value in project_tags.tags.items():
      print(f"{key}: {value}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const projectTags = await client.beta.organization.apps.projects.tags.update(
    "claude_proj_01KGp4eZNug9ri4kE35RSppq",
    { tags: { cost_code: "CC-4410", team: "research" } }
  );

  for (const [key, value] of Object.entries(projectTags.tags)) {
    console.log(`${key}: ${value}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var projectTags = await client.Beta.Organization.Apps.Projects.Tags.Update(
      "claude_proj_01KGp4eZNug9ri4kE35RSppq",
      new()
      {
          Tags = new Dictionary<string, string?>
          {
              ["cost_code"] = "CC-4410",
              ["team"] = "research",
          },
      }
  );

  foreach (var (key, value) in projectTags.Tags)
  {
      Console.WriteLine($"{key}: {value}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  projectTags, err := client.Beta.Organization.Apps.Projects.Tags.Update(
  	context.Background(),
  	"claude_proj_01KGp4eZNug9ri4kE35RSppq",
  	anthropic.BetaOrganizationAppProjectTagUpdateParams{
  		Tags: map[string]string{
  			"cost_code": "CC-4410",
  			"team":      "research",
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for key, value := range projectTags.Tags {
  	fmt.Printf("%s: %s\n", key, value)
  }
  ```

  ```java Java
  import com.anthropic.core.JsonValue;
  import com.anthropic.models.beta.organization.apps.projects.tags.TagUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = TagUpdateParams.builder()
          .claudeProjectId("claude_proj_01KGp4eZNug9ri4kE35RSppq")
          .tags(TagUpdateParams.Tags.builder()
              .putAdditionalProperty("cost_code", JsonValue.from("CC-4410"))
              .putAdditionalProperty("team", JsonValue.from("research"))
              .build())
          .build();
      var projectTags = client.beta().organization().apps().projects().tags().update(params);

      projectTags.tags()._additionalProperties().forEach((key, value) ->
          IO.println(key + ": " + value.asStringOrThrow())
      );
  }
  ```

  ```php PHP
  $client = new Client();

  $projectTags = $client->beta->organization->apps->projects->tags->update(
      claudeProjectID: 'claude_proj_01KGp4eZNug9ri4kE35RSppq',
      tags: ['cost_code' => 'CC-4410', 'team' => 'research'],
  );

  foreach ($projectTags->tags as $key => $value) {
      echo "{$key}: {$value}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  project_tags = client.beta.organization.apps.projects.tags.update(
    "claude_proj_01KGp4eZNug9ri4kE35RSppq",
    tags: { cost_code: "CC-4410", team: "research" }
  )

  project_tags.tags.each do |key, value|
    puts "#{key}: #{value}"
  end
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let params = TagUpdateParams::builder()
      .claude_project_id("claude_proj_01KGp4eZNug9ri4kE35RSppq")
      .tags([("cost_code", "CC-4410"), ("team", "research")])
      .build();
  let project_tags = client
      .beta()
      .organization()
      .apps()
      .projects()
      .tags()
      .update(params)
      .await?;

  for (key, value) in project_tags.tags {
      println!("{key}: {value}");
  }
  ```
</CodeGroup>

Respons berisi semua tag proyek setelah perubahan:

```json
{
  "type": "project_tags",
  "claude_project_id": "claude_proj_01KGp4eZNug9ri4kE35RSppq",
  "tags": {
    "cost_code": "CC-4410",
    "team": "research"
  }
}
```

Permintaan hanya mengubah tag yang disebutkannya. Jika API menolak salah satu tag, tidak ada yang diubah.

## Membaca tag proyek

Untuk memeriksa perubahan atau melihat apa yang dimiliki proyek sebelum Anda mengubahnya, baca tag-nya:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/apps/projects/claude_proj_01KGp4eZNug9ri4kE35RSppq/tags" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: ce-project-tags-2026-10-09"
  ```

  ```bash CLI
  ant beta:organization:apps:projects:tags retrieve \
    --claude-project-id claude_proj_01KGp4eZNug9ri4kE35RSppq
  ```

  ```python Python
  client = anthropic.Anthropic()

  project_tags = client.beta.organization.apps.projects.tags.retrieve(
      "claude_proj_01KGp4eZNug9ri4kE35RSppq"
  )

  for key, value in project_tags.tags.items():
      print(f"{key}: {value}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const projectTags = await client.beta.organization.apps.projects.tags.retrieve(
    "claude_proj_01KGp4eZNug9ri4kE35RSppq"
  );

  for (const [key, value] of Object.entries(projectTags.tags)) {
    console.log(`${key}: ${value}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var projectTags = await client.Beta.Organization.Apps.Projects.Tags.Retrieve(
      "claude_proj_01KGp4eZNug9ri4kE35RSppq"
  );

  foreach (var (key, value) in projectTags.Tags)
  {
      Console.WriteLine($"{key}: {value}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  projectTags, err := client.Beta.Organization.Apps.Projects.Tags.Get(
  	context.Background(),
  	"claude_proj_01KGp4eZNug9ri4kE35RSppq",
  	anthropic.BetaOrganizationAppProjectTagGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for key, value := range projectTags.Tags {
  	fmt.Printf("%s: %s\n", key, value)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var projectTags = client.beta().organization().apps().projects().tags()
      .retrieve("claude_proj_01KGp4eZNug9ri4kE35RSppq");

  projectTags.tags()._additionalProperties().forEach((key, value) ->
      IO.println(key + ": " + value.asStringOrThrow())
  );
  ```

  ```php PHP
  $client = new Client();

  $projectTags = $client->beta->organization->apps->projects->tags->retrieve(
      claudeProjectID: 'claude_proj_01KGp4eZNug9ri4kE35RSppq',
  );

  foreach ($projectTags->tags as $key => $value) {
      echo "{$key}: {$value}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  project_tags = client.beta.organization.apps.projects.tags.retrieve(
    "claude_proj_01KGp4eZNug9ri4kE35RSppq"
  )

  project_tags.tags.each do |key, value|
    puts "#{key}: #{value}"
  end
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let project_tags = client
      .beta()
      .organization()
      .apps()
      .projects()
      .tags()
      .retrieve("claude_proj_01KGp4eZNug9ri4kE35RSppq")
      .await?;

  for (key, value) in project_tags.tags {
      println!("{key}: {value}");
  }
  ```
</CodeGroup>

Respons memiliki bentuk yang sama seperti saat Anda mengatur tag. Untuk proyek tanpa tag, `tags` bernilai `{}`.

## Menghapus tag dari proyek

<Warning>
  Penggunaan yang terjadi saat proyek tidak memiliki nilai untuk suatu kunci tag tetap tidak bertag dalam laporan, bahkan setelah Anda mengatur tag tersebut lagi.
</Warning>

Jika kunci tag atau nilainya diarsipkan, [Anda tidak dapat mengatur tag tersebut lagi](https://platform.claude.com/docs/id/manage-claude/project-tags/rules-and-limits#if-a-tag-key-or-a-value-is-archived).

Untuk menghapus tag, atur kunci tag-nya ke `null`:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/apps/projects/claude_proj_01KGp4eZNug9ri4kE35RSppq/tags" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: ce-project-tags-2026-10-09" \
    -d '{"tags": {"team": null}}'
  ```

  ```bash CLI
  ant beta:organization:apps:projects:tags update \
    --claude-project-id claude_proj_01KGp4eZNug9ri4kE35RSppq \
    --tags '{team: null}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  project_tags = client.beta.organization.apps.projects.tags.update(
      "claude_proj_01KGp4eZNug9ri4kE35RSppq",
      tags={"team": None},
  )

  for key, value in project_tags.tags.items():
      print(f"{key}: {value}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const projectTags = await client.beta.organization.apps.projects.tags.update(
    "claude_proj_01KGp4eZNug9ri4kE35RSppq",
    { tags: { team: null } }
  );

  for (const [key, value] of Object.entries(projectTags.tags)) {
    console.log(`${key}: ${value}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var projectTags = await client.Beta.Organization.Apps.Projects.Tags.Update(
      "claude_proj_01KGp4eZNug9ri4kE35RSppq",
      new() { Tags = new Dictionary<string, string?> { ["team"] = null } }
  );

  foreach (var (key, value) in projectTags.Tags)
  {
      Console.WriteLine($"{key}: {value}");
  }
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

  	// Field Tags tidak dapat berisi null, jadi ini mengirim seluruh body permintaan sebagai map.
  	projectTags, err := client.Beta.Organization.Apps.Projects.Tags.Update(
  		context.Background(),
  		"claude_proj_01KGp4eZNug9ri4kE35RSppq",
  		param.Override[anthropic.BetaOrganizationAppProjectTagUpdateParams](map[string]any{
  			"tags": map[string]any{"team": nil},
  		}),
  	)
  	if err != nil {
  		log.Fatal(err)
  	}

  	for key, value := range projectTags.Tags {
  		fmt.Printf("%s: %s\n", key, value)
  	}
  }
  ```

  ```java Java
  import com.anthropic.core.JsonValue;
  import com.anthropic.models.beta.organization.apps.projects.tags.TagUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = TagUpdateParams.builder()
          .claudeProjectId("claude_proj_01KGp4eZNug9ri4kE35RSppq")
          .tags(TagUpdateParams.Tags.builder()
              .putAdditionalProperty("team", JsonValue.from(null))
              .build())
          .build();
      var projectTags = client.beta().organization().apps().projects().tags().update(params);

      projectTags.tags()._additionalProperties().forEach((key, value) ->
          IO.println(key + ": " + value.asStringOrThrow())
      );
  }
  ```

  ```php PHP
  $client = new Client();

  $projectTags = $client->beta->organization->apps->projects->tags->update(
      claudeProjectID: 'claude_proj_01KGp4eZNug9ri4kE35RSppq',
      tags: ['team' => null],
  );

  foreach ($projectTags->tags as $key => $value) {
      echo "{$key}: {$value}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  project_tags = client.beta.organization.apps.projects.tags.update(
    "claude_proj_01KGp4eZNug9ri4kE35RSppq",
    tags: { team: nil }
  )

  project_tags.tags.each do |key, value|
    puts "#{key}: #{value}"
  end
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let params = TagUpdateParams::builder()
      .claude_project_id("claude_proj_01KGp4eZNug9ri4kE35RSppq")
      .tags([("team", None)])
      .build();
  let project_tags = client
      .beta()
      .organization()
      .apps()
      .projects()
      .tags()
      .update(params)
      .await?;

  for (key, value) in project_tags.tags {
      println!("{key}: {value}");
  }
  ```
</CodeGroup>

Respons memuat tag yang tersisa.

## Melihat penggunaan dan biaya berdasarkan tag proyek

Untuk melihat totalnya, buka halaman [pengeluaran berdasarkan proyek atau tag](https://claude.ai/admin-settings/usage/projects) di bawah **Pengaturan organisasi** di claude.ai, lalu kelompokkan berdasarkan kunci tag Anda. Untuk mendapatkan penggunaan dan biaya berdasarkan tag proyek dari sistem Anda sendiri, lihat [Melaporkan penggunaan dan biaya berdasarkan proyek dan tag proyek](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags).

Total di halaman pengeluaran mencakup tag pada chat dan sesi. Untuk menyertakannya dalam laporan Anda sendiri, lihat [Sertakan tag chat dan sesi dalam laporan](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags).

## Pertimbangan

Sebelum Anda membangun di atas tag proyek, rencanakan hal-hal berikut:

* **Kunci Admin API menjangkau lebih jauh daripada seseorang:** Kunci ini juga membaca dan mengatur tag proyek pada proyek pribadi. Lihat [Apa yang dapat diubah oleh kunci Admin API](https://platform.claude.com/docs/id/manage-claude/project-tags/rules-and-limits#what-an-admin-api-key-can-change).
* **Perubahan memerlukan waktu untuk muncul:** Sebuah perubahan dapat memerlukan beberapa jam untuk sampai ke laporan. Lihat [Kapan laporan menampilkan tag proyek](https://platform.claude.com/docs/id/manage-claude/project-tags/rules-and-limits#when-reports-show-a-tag).
* **Sebagian penggunaan tidak memiliki proyek:** Tag sebuah proyek hanya dihitung untuk penggunaan di dalam proyek tersebut, dan hanya pada [beberapa produk Claude](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags).
* **Upgrade memindahkan pekerjaan baru:** Setelah proyek klasik di-upgrade ke pengalaman Projects baru, pekerjaan baru berjalan di proyek hasil upgrade, yang memiliki ID-nya sendiri. Lihat [Proyek hasil upgrade](https://platform.claude.com/docs/id/manage-claude/project-tags/project-ids#upgraded-projects).

## Ketersediaan

Admin API untuk tag proyek berstatus beta bagi organisasi Claude Enterprise yang memenuhi syarat. Organisasi yang memenuhi syarat memiliki akses tanpa perlu mengaktifkan apa pun. Untuk mengetahui apakah organisasi Anda memenuhi syarat, lihat [Track spend by cost code with project tags](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags) di Claude Help Center.

### Proyek mana yang dapat memiliki tag

Endpoint tag proyek berfungsi dengan [kedua jenis proyek](https://platform.claude.com/docs/id/manage-claude/project-tags#find-a-projects-id): proyek klasik dan proyek dalam pengalaman Projects baru. Anda dapat membaca dan mengatur tag milik proyek yang diarsipkan seperti proyek lainnya.

Permintaan untuk proyek-proyek berikut, antara lain, mengembalikan error `404`:

* [Proyek yang dilindungi dengan perangkat tepercaya](https://platform.claude.com/docs/id/manage-claude/project-tags/project-ids#projects-protected-with-trusted-devices)
* Proyek yang dihapus dan proyek organisasi lain
* Proyek yang dibuat claude.ai untuk fiturnya sendiri

Untuk mengetahui apa yang harus dilakukan terhadap error tersebut, lihat [Permintaan untuk satu proyek atau kunci tag mengembalikan error `404`](https://platform.claude.com/docs/id/manage-claude/project-tags/troubleshooting#one-request-returns-404).

## Selengkapnya tentang tag proyek

<CardGroup cols={2}>
  <Card title="ID proyek untuk tag proyek" icon="key" href="https://platform.claude.com/docs/id/manage-claude/project-tags/project-ids">
    Dapatkan ID proyek secara massal, serta tangani proyek yang dilindungi dan proyek hasil upgrade
  </Card>

  <Card title="Pemecahan masalah tag proyek" icon="wrench" href="https://platform.claude.com/docs/id/manage-claude/project-tags/troubleshooting">
    Cocokkan error atau laporan yang tidak terduga dengan perbaikannya
  </Card>

  <Card title="Aturan dan batasan tag proyek" icon="list" href="https://platform.claude.com/docs/id/manage-claude/project-tags/rules-and-limits">
    Cari batasan, aturan nilai, pengarsipan, dan waktu laporan
  </Card>

  <Card title="Scope kunci Admin API Enterprise" icon="lock" href="https://platform.claude.com/docs/id/manage-claude/enterprise-admin-api-key-scopes">
    Lihat apa yang diizinkan setiap scope dan siapa yang dapat memilihnya
  </Card>
</CardGroup>
