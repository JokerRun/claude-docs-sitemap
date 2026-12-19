---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/plugins-api
fetched_at: 2026-12-19T02:10:55.234426Z
sha256: a8110935ec9dc049c069fa0badf583be9d5f8e6ef03f862b38060c33b30a09e0
---

---
title: API Plugin
url: https://platform.claude.com/docs/id/manage-claude/plugins-api
description: "Inventarisasi dan kelola plugin di organisasi Claude Enterprise Anda: unggah plugin dan versi, pilih versi yang disajikan kepada anggota, kendalikan siapa yang dapat menggunakan setiap plugin, unduh file plugin untuk ditinjau, dan validasi marketplace sebelum Anda menghubungkannya."
---

Plugins API memungkinkan Anda melakukan hal-hal berikut:

* Menginventarisasi plugin di organisasi Claude Enterprise Anda
* Menerbitkan plugin dan versi baru dari pipeline Anda sendiri
* Memilih versi mana yang disajikan kepada anggota
* Mengendalikan siapa yang dapat menggunakan setiap plugin
* Mengunduh file plugin untuk ditinjau
* Memeriksa marketplace Git sebelum Anda menghubungkannya

Untuk pelaporan *penggunaan* plugin (plugin dan skill mana yang digunakan anggota, dan seberapa sering), lihat [API Analitik](https://platform.claude.com/docs/id/manage-claude/analytics-api).

<Check>
  **Diperlukan kunci Admin API Enterprise**

  Endpoint ini memerlukan kunci Admin API Enterprise. Endpoint `GET` menerima “scope” (cakupan) `read:plugins`, sedangkan endpoint `POST` dan `DELETE` menerima cakupan `write:plugins`. Beberapa endpoint juga menerima cakupan lain: lihat [Cakupan](https://platform.claude.com/docs/id/manage-claude/plugins-api#scopes).
</Check>

Plugins API hanya tersedia untuk organisasi Claude Enterprise. API ini tidak tersedia untuk organisasi Claude Platform (Claude Console), atau untuk organisasi yang mengaktifkan kesiapan HIPAA.

## Endpoint

API ini menyediakan 18 endpoint di lima sumber daya:

| Sumber daya | Endpoint |
| ----- | ----- |
| **Plugin:** mencantumkan plugin di organisasi, mengunggah plugin baru, mencari satu plugin, memilih versi yang disajikan kepada anggota (rollback atau promosi), menghapus satu plugin | `GET /v1/organizations/plugins`<br />`POST /v1/organizations/plugins`<br />`GET /v1/organizations/plugins/{plugin_id}`<br />`POST /v1/organizations/plugins/{plugin_id}`<br />`DELETE /v1/organizations/plugins/{plugin_id}` |
| **Versi plugin:** mencantumkan riwayat versi plugin, mengunggah versi baru, mencari satu versi, mengunduh file suatu versi | `GET /v1/organizations/plugins/{plugin_id}/versions`<br />`POST /v1/organizations/plugins/{plugin_id}/versions`<br />`GET /v1/organizations/plugins/{plugin_id}/versions/{version}`<br />`GET /v1/organizations/plugins/{plugin_id}/versions/{version}/content` |
| **Pengaturan instalasi:** membaca siapa yang dapat menggunakan plugin milik organisasi, mengaturnya untuk seluruh organisasi atau untuk satu grup, menghapus salah satu pengaturan tersebut | `GET /v1/organizations/plugins/{plugin_id}/installation_settings`<br />`POST /v1/organizations/plugins/{plugin_id}/installation_settings/{target}`<br />`DELETE /v1/organizations/plugins/{plugin_id}/installation_settings/{target}` |
| **Berbagi:** membaca dengan siapa seorang anggota telah membagikan plugin miliknya sendiri (hanya-baca) | `GET /v1/organizations/plugins/{plugin_id}/shares` |
| **Marketplace plugin:** menemukan ID marketplace, mencari satu marketplace, menetapkan pengaturan instalasi default untuk plugin-pluginnya, memeriksa konten marketplace sebelum menghubungkannya | `GET /v1/organizations/plugin_marketplaces`<br />`GET /v1/organizations/plugin_marketplaces/{marketplace_id}`<br />`POST /v1/organizations/plugin_marketplaces/{marketplace_id}`<br />`POST /v1/organizations/plugin_marketplaces/validate_repository`<br />`POST /v1/organizations/plugin_marketplaces/validate_archive` |

Plugin yang dipublikasikan Anthropic tidak diinventarisasi; penggunaannya dilaporkan oleh [API Analitik](https://platform.claude.com/docs/id/manage-claude/analytics-api). Marketplace dibuat, dihubungkan ke repositori, dan dihapus di claude.ai, bukan melalui API ini.

Anggota dan administrator dapat menambahkan plugin di claude.ai, sehingga inventaris mungkin mencantumkan plugin yang tidak dibuat oleh pipeline Anda mana pun.

## Prasyarat

* Organisasi Anda harus menggunakan paket Claude Enterprise.
* Pemilik utama Anda membuat kunci Admin API Enterprise di halaman [pengaturan API](https://claude.ai/admin-settings/api-access) di claude.ai (**API** di bawah **Pengaturan organisasi**). Lihat [Membuat kunci untuk organisasi Claude Enterprise](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization). Kunci tersebut memerlukan cakupan `read:plugins`, cakupan `write:plugins`, atau keduanya. Dua cakupan lain juga mengizinkan operasi baca: lihat [Cakupan](https://platform.claude.com/docs/id/manage-claude/plugins-api#scopes).
* Tanpa SDK atau CLI, permintaan membawa header `x-api-key` dan `anthropic-version: 2026-10-21`. Permintaan dengan body JSON juga membawa `content-type: application/json`. Untuk nilai-nilai header `anthropic-version`, lihat [Versi API](https://platform.claude.com/docs/id/api/versioning).

SDK menyediakan endpoint ini di bawah `client.organization` (csharp, go: `client.Organization`; java, rust: `client.organization()`; php: `$client->organization`), dan [CLI `ant`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart) di bawah `ant organization`; keduanya mengirimkan header `anthropic-version` untuk Anda. Contoh-contoh di halaman ini membaca kunci Admin API Enterprise dari variabel lingkungan `ANTHROPIC_API_KEY`. Jika SDK atau CLI mengambil halaman tambahan untuk Anda, `limit` (csharp, go: `Limit`; java, rust: `.limit()`) menentukan ukuran halaman, bukan total (lihat [Paginasi](https://platform.claude.com/docs/id/manage-claude/plugins-api#pagination)).

Permintaan yang mengirimkan [header beta](https://platform.claude.com/docs/id/api/beta-headers) `anthropic-beta: ce-plugins-2026-09-01` mendapatkan nilai `content_scan.reason` dengan tanda hubung sebagai pengganti garis bawah, seperti `credential-exposure` untuk `credential_exposure`. Beberapa rilis SDK dan CLI `ant` mengirimkan header ini untuk Anda. Meningkatkan ke rilis yang tidak mengirimkannya akan mengubah nilai yang Anda dapatkan.

Kunci API adalah milik organisasi dan tetap berfungsi setelah orang yang membuatnya keluar. Jangan bagikan kunci tersebut atau memasukkannya ke kontrol sumber.

## Mulai cepat

Cantumkan plugin di marketplace milik organisasi Anda sendiri, dimulai dari yang terbaru:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/plugins?owner_type=organization&limit=20" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization:plugins list --owner-type organization --limit 20
  ```

  ```python Python
  client = anthropic.Anthropic()

  plugins = client.organization.plugins.list(owner_type="organization", limit=20)

  # Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  for plugin in plugins:
      print(f"{plugin.id}: {plugin.name}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const plugins = await client.organization.plugins.list({
    owner_type: "organization",
    limit: 20
  });

  for await (const plugin of plugins) {
    console.log(`${plugin.id}: ${plugin.name}`);
  }
  ```

  ```csharp C#
  using Anthropic.Models.Organization.Plugins;

  AnthropicClient client = new();

  var page = await client.Organization.Plugins.List(
      new() { OwnerType = PluginOwnerType.Organization, Limit = 20 }
  );

  await foreach (var plugin in page.Paginate())
  {
      Console.WriteLine($"{plugin.ID}: {plugin.Name}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  plugins := client.Organization.Plugins.ListAutoPaging(context.Background(), anthropic.OrganizationPluginListParams{
  	OwnerType: anthropic.PluginOwnerTypeOrganization,
  	Limit:     anthropic.Int(20),
  })

  for plugins.Next() {
  	plugin := plugins.Current()
  	fmt.Printf("%s: %s\n", plugin.ID, plugin.Name)
  }
  if err := plugins.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.organization.plugins.PluginOwnerType;
  import com.anthropic.models.organization.plugins.PluginListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = PluginListParams.builder()
          .ownerType(PluginOwnerType.ORGANIZATION)
          .limit(20)
          .build();
      var plugins = client.organization().plugins().list(params);

      for (var plugin : plugins.autoPager()) {
          IO.println(plugin.id() + ": " + plugin.name());
      }
  }
  ```

  ```php PHP
  use Anthropic\Organization\Plugins\PluginOwnerType;
  // ...

  $client = new Client();

  $plugins = $client->organization->plugins->list(
      limit: 20,
      ownerType: PluginOwnerType::ORGANIZATION,
  );

  // Hanya halaman ini; untuk halaman berikutnya, panggil list() lagi dengan page: $plugins->nextPage.
  foreach ($plugins->getItems() as $plugin) {
      echo "{$plugin->id}: {$plugin->name}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  page = client.organization.plugins.list(owner_type: :organization, limit: 20)

  page.auto_paging_each do |plugin|
    puts "#{plugin.id}: #{plugin.name}"
  end
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  use anthropic::types::organization::plugins::{PluginListParams, PluginOwnerType};

  let client = anthropic::Client::from_env()?;

  let params = PluginListParams::new()
      .owner_type(PluginOwnerType::Organization)
      .limit(20);
  let mut plugins = client.organization().plugins().list(params).auto_pager();

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  while let Some(plugin) = plugins.try_next().await? {
      println!("{}: {}", plugin.id, plugin.name);
  }
  ```
</CodeGroup>

```json
{
  "data": [
    {
      "type": "plugin",
      "id": "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
      "name": "sales-toolkit",
      "display_name": "Sales Toolkit",
      "description": "Account research and call prep for the sales team.",
      "served_version_id": "pluginver_01Km7tL4pR9xF5sU2zV3jP6q",
      "served_version_pinned": true,
      "latest_version_id": "pluginver_01Jd5sK2nQ8wE4rT6yU1iO3p",
      "manifest_version": "1.4.0",
      "owner": { "type": "organization" },
      "marketplace_id": "marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r",
      "created_by": { "type": "api_actor", "api_key_id": "apikey_01Nq9vN6rT2zH7uW4bX5mR8s" },
      "organization_installation_preference": "available",
      "organization_installation_preference_inherited": true,
      "content_scan": { "status": "completed", "assessment": "pass", "reason": null },
      "components": [
        {
          "type": "skill",
          "name": "account-research",
          "description": "Researches a customer account before a call."
        },
        { "type": "mcp_server", "name": "crm", "description": null }
      ],
      "reach": "remote",
      "created_at": "2026-09-01T17:04:11Z",
      "updated_at": "2026-09-15T14:12:30Z"
    }
  ],
  "next_page": "page_xK9f2LqT7vNw3pRzBd8sHy"
}
```

Dalam contoh ini plugin disematkan ke versi sebelumnya: versi yang lebih baru (`latest_version_id`) sudah disimpan tetapi tidak disajikan.

## Cakupan

| Cakupan | Memberikan |
| ----- | ----- |
| `read:plugins` | Setiap endpoint `GET` di halaman ini, termasuk unduhan arsip, ditambah validasi marketplace. |
| `write:plugins` | Setiap endpoint `POST` dan `DELETE` di halaman ini: membuat plugin, membuat versi, mengubah versi yang disajikan, menghapus plugin, menetapkan dan menghapus pengaturan instalasi, dan menetapkan default marketplace, ditambah validasi marketplace. Cakupan ini tidak memberikan akses baca. |
| `read:org_audit` | Cakupan hanya-baca untuk integrasi audit keamanan: setiap endpoint `GET` di halaman ini, termasuk unduhan arsip, ditambah endpoint baca [Manajemen pengguna](https://platform.claude.com/docs/id/manage-claude/user-management) dan [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api). Cakupan ini tidak memberikan validasi marketplace atau operasi tulis apa pun. |
| `read:compliance_org_data` | Cakupan Compliance API untuk metadata organisasi (nama, jenis, peran, dan grup) dan pengaturan efektif. Memberikan setiap endpoint `GET` di halaman ini selama Compliance API aktif, sehingga Compliance Access Key dapat membaca plugin tanpa kunci kedua. Cakupan ini tidak memberikan validasi marketplace atau operasi tulis apa pun. |

Sebuah kunci dapat membawa beberapa cakupan. Integrasi yang mengunggah plugin lalu membacanya kembali memerlukan `read:plugins` dan `write:plugins`. Di mana pun halaman ini menyatakan bahwa suatu endpoint memerlukan cakupan `read:plugins`, kunci dengan `read:org_audit` atau `read:compliance_org_data` juga berfungsi.

Selama Compliance API nonaktif, permintaan `GET` mengembalikan `400` jika kunci memiliki `read:compliance_org_data` tetapi tidak memiliki `read:plugins` maupun `read:org_audit`. Kunci yang tidak memiliki organisasi sendiri mendapatkan `404` sebagai gantinya (lihat [Membaca organisasi lain di bawah induk yang sama](https://platform.claude.com/docs/id/manage-claude/plugins-api#reading-another-organization-under-the-same-parent)).

### Akses ke file plugin anggota

Masing-masing cakupan baca berikut dapat mengunduh file plugin di marketplace pribadi anggota: `read:plugins`, `read:org_audit`, dan `read:compliance_org_data`. Itu termasuk file yang tidak ditampilkan oleh pengaturan admin claude.ai. Kunci `read:org_audit` atau `read:compliance_org_data` yang terikat ke organisasi induk Anda dapat melakukan hal ini di organisasi mana pun di bawahnya yang memiliki akses ke API ini. Untuk melakukannya, teruskan `organization_id` (lihat [Membaca organisasi lain di bawah induk yang sama](https://platform.claude.com/docs/id/manage-claude/plugins-api#reading-another-organization-under-the-same-parent)). Activity Feed Compliance API dapat mencatat unduhan ini, tetapi pencatatan tersebut tidak dijamin (lihat [Mengunduh file versi](https://platform.claude.com/docs/id/manage-claude/plugins-api#download-a-versions-files)).

### Membaca organisasi lain di bawah induk yang sama

Kunci `read:plugins` dan `write:plugins` hanya membaca dan menulis organisasi tempat kunci tersebut dibuat. Sebagian perusahaan memiliki beberapa organisasi Claude yang ditautkan di bawah satu organisasi induk. Kunci `read:org_audit` atau `read:compliance_org_data` yang dibuat untuk semua organisasi tertaut juga dapat membaca organisasi tertaut mana pun yang memiliki akses ke API ini. Untuk membuat kunci seperti itu dengan `read:compliance_org_data`, lihat [Kunci di bawah Centralized Management](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#keys-under-centralized-management) di halaman kunci dan token Admin API.

Untuk membaca organisasi tertaut, teruskan ID-nya dalam parameter query `organization_id` pada endpoint `GET` mana pun di halaman ini. ID tersebut adalah UUID organisasi yang ditampilkan di pengaturan claude.ai (bentuk berawalan `org_` juga diterima). Tanpa parameter tersebut, kunci membaca organisasi tempat kunci itu dibuat. Kunci yang tidak memiliki organisasi sendiri harus selalu meneruskan `organization_id`. Operasi tulis tidak menerima `organization_id`.

`404` berarti organisasi yang disebutkan tidak berada di bawah induk kunci atau API tidak tersedia untuk organisasi tersebut. Kunci yang tidak dapat membaca organisasi tertaut juga mendapatkan `404` jika menyebutkan organisasi selain miliknya sendiri. Kunci yang tidak memiliki organisasi sendiri mendapatkan `404` pada setiap permintaan selama Compliance API nonaktif. Nilai yang bukan UUID atau ID `org_` mengembalikan `400`.

## Konsep utama

### Plugin dan komponen

**Plugin** adalah paket yang memperluas Claude untuk anggota organisasi Anda. Plugin berisi kombinasi apa pun dari komponen berikut:

| Komponen | Apa itu |
| ----- | ----- |
| Skill | Instruksi dan file yang dimuat Claude ketika suatu tugas memerlukannya. |
| Perintah | Prompt tersimpan yang dijalankan anggota dengan mengetik `/` diikuti nama perintah tersebut. |
| Agen | Asisten pembantu dengan instruksinya sendiri, yang dapat menerima sebagian tugas dari Claude. |
| Hook | Tindakan yang berjalan secara otomatis ketika suatu event terjadi dalam sesi, seperti sebelum Claude menggunakan alat. |
| Server MCP | Koneksi dari Claude ke alat dan data di sistem lain (Model Context Protocol). |
| CLI | Program baris perintah yang diizinkan plugin untuk dijalankan oleh Claude. |

Setiap plugin memiliki nama yang unik di dalam marketplace-nya. Untuk cara mengemas plugin, lihat [Persyaratan unggahan](https://platform.claude.com/docs/id/manage-claude/plugins-api#upload-requirements).

### Marketplace

**Marketplace** adalah wadah plugin. Setiap marketplace memiliki pemilik dan sumber.

* **Pemilik.** Organisasi memiliki marketplace-nya sendiri. Setiap anggota juga dapat memiliki marketplace pribadi.
* **Sumber.** `manual` berarti plugin diunggah, di claude.ai atau, untuk marketplace organisasi, melalui API ini. `github`, `gitlab`, dan `public_git` berarti plugin disinkronkan dari repositori Git yang dihubungkan oleh pemilik. Tidak ada yang dapat diunggah ke marketplace yang disinkronkan, dan API ini tidak dapat menghapus pluginnya, karena sinkronisasi berikutnya akan membatalkan perubahan mana pun. Sebagai gantinya, ubah repositorinya.

**Library marketplace** (marketplace pustaka) organisasi Anda adalah marketplace `manual` milik organisasi yang menjadi tujuan unggahan ketika Anda tidak menyebutkan marketplace. Marketplace ini dibuat saat pertama kali sesuatu diunggah ke sana.

### Plugin milik organisasi dan milik anggota

`owner.type` pada plugin menyatakan di marketplace milik siapa plugin tersebut berada:

* `organization`: Anda dapat mengelolanya melalui API ini, kecuali bahwa plugin di marketplace yang disinkronkan dari Git tidak dapat menerima unggahan atau dihapus di sini. [Pengaturan instalasi](https://platform.claude.com/docs/id/manage-claude/plugins-api#installation-settings)-nya menentukan siapa yang dapat menggunakannya.
* `user`: plugin berada di marketplace pribadi seorang anggota. Anda dapat membaca detailnya dan mengunduh filenya. Anda dapat menghapusnya jika marketplace-nya `manual`. Mengunggah versi dan memilih versi yang disajikan mengembalikan `403`. [Share](https://platform.claude.com/docs/id/manage-claude/plugins-api#shares)-nya menentukan siapa yang dapat menggunakannya, dan hanya anggota tersebut yang mengelolanya, di claude.ai.

Menghapus anggota dari organisasi tidak menghapus plugin mereka. Plugin tersebut tetap berada di inventaris di bawah `user_id` anggota, dan filter `owner_user_id` masih menemukannya. Oleh karena itu, Anda dapat meninjau dan menghapus konten anggota yang telah keluar. Plugin ini dapat tetap berada di inventaris setelah akun anggota dihapus, jadi jangan mengandalkan penghapusan tersebut untuk menghapusnya.

### Versi dan versi yang disajikan

Setiap unggahan membuat **versi** baru yang tidak dapat diubah, baik berasal dari API ini, dari claude.ai, maupun dari sinkronisasi Git. Plugin memiliki dua penunjuk ke versinya:

* `latest_version_id`: versi terbaru
* `served_version_id`: versi yang disajikan kepada anggota

Secara default, `served_version_pinned` (java, php: `servedVersionPinned`; csharp, go: `ServedVersionPinned`) bernilai `false`: versi yang disajikan biasanya mengikuti versi terbaru. Ketika pemindaian konten aktif, plugin yang tidak tersemat menyajikan versi baru sesuai sumbernya:

* **Diunggah melalui API ini:** Versi tersebut biasanya langsung disajikan.
* **Disimpan di claude.ai atau disimpan oleh sinkronisasi Git:** Versi tersebut mungkin **menunggu** pemindaian kontennya: versi tersebut disimpan, dan versi yang disajikan tidak berubah. Jika tidak, versi tersebut langsung disajikan.
* **Diterbitkan ke dalam plugin oleh anggota atau administrator:** Versi tersebut disajikan dan disematkan ketika penerbitan tersebut berlaku (lihat [Sematan plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#pins)).

Versi yang langsung disajikan dapat membuat anggota kehilangan plugin selama pemindaiannya dan setelah pemindaian yang gagal (lihat [Pemindaian konten](https://platform.claude.com/docs/id/manage-claude/plugins-api#content-scanning)).

Pada plugin yang tersemat, versi yang disimpan di claude.ai juga dapat menunggu. Selama sebuah versi menunggu, kedua penunjuk berbeda, dan aturan berikut berlaku:

* Selama pemindaian aktif, versi tersebut hanya disajikan ketika `content_scan` (java, php: `contentScan`; csharp, go: `ContentScan`)-nya menunjukkan `completed` dengan `pass` atau `warn`. Versi tersebut kemudian biasanya disajikan tanpa ada yang memilihnya.
* Versi tersebut mungkin tidak pernah disajikan, misalnya ketika pemindaian gagal atau unggahan membatalkan penantian. Jangan melakukan polling untuk menunggu kedua penunjuk cocok.
* `content_scan` (java, php: `contentScan`; csharp, go: `ContentScan`) plugin tidak menjelaskan versi tersebut, dan menyimpannya mungkin tidak mengubah `updated_at` (java, php: `updatedAt`; csharp, go: `UpdatedAt`) plugin. Baca versi itu sendiri, yang biasanya merupakan versi terbaru (lihat [Mendapatkan versi](https://platform.claude.com/docs/id/manage-claude/plugins-api#get-a-version)).

Aturan di bagian ini menjelaskan plugin milik organisasi. Versi yang disajikan dari plugin milik anggota dikendalikan oleh pemiliknya di claude.ai.

#### Sematan

Plugin menjadi **tersemat** (“pinned”) ke suatu versi (`served_version_pinned: true`) melalui salah satu cara berikut:

* Anda memilih versi tersebut dengan `POST /v1/organizations/plugins/{plugin_id}`.
* Administrator memilih versi tersebut di claude.ai.
* Anggota atau administrator menerbitkan versi tersebut ke dalam plugin, dan penerbitan tersebut berlaku.

Plugin tetap tersemat secara permanen: sematannya tidak dapat dilepas. Salah satu tindakan ini dapat menyematkannya lagi di kemudian hari, ke versi yang sama atau ke versi lain.

Selama plugin tersemat, versi baru dari API ini atau dari sinkronisasi Git disimpan dan memajukan `latest_version_id`. Versi tersebut tidak disajikan hingga seseorang memilihnya.

Tabel berikut menunjukkan apa yang terjadi pada versi yang disimpan administrator di claude.ai. Hasilnya bergantung pada tempat sematan terakhir kali ditetapkan dan pada versi terbaru plugin sebelum penyimpanan tersebut.

| Tempat sematan terakhir kali ditetapkan | Versi terbaru plugin sebelum penyimpanan | Versi yang disimpan di claude.ai |
| ----- | ----- | ----- |
| Melalui API ini | Versi apa pun | Disimpan dan tidak disajikan hingga seseorang memilihnya. |
| Di claude.ai | Versi yang disajikan atau versi yang menunggu | Mungkin menjadi versi yang disajikan tanpa ada yang memilihnya. `served_version_pinned` tetap `true`. |
| Di claude.ai | Versi lain (misalnya, unggahan Anda yang belum disajikan) | Disimpan dan tidak disajikan hingga seseorang memilihnya. |

Perlakukan sematan yang ditetapkan melalui API ini sebelum 8 November 2026 sebagai sematan yang ditetapkan di claude.ai. Untuk menggantinya, gunakan API ini untuk menetapkan versi yang ingin Anda sajikan.

Tidak ada field yang menunjukkan tempat sematan terakhir kali ditetapkan. Jika pipeline Anda yang harus menentukan apa yang disajikan, [tetapkan versi yang disajikan](https://platform.claude.com/docs/id/manage-claude/plugins-api#change-the-served-version) melalui API ini pada setiap eksekusi. Kirim permintaan dengan versi yang ingin Anda sajikan, bahkan jika versi tersebut sudah disajikan. Setiap permintaan yang berhasil menetapkan sematan melalui API ini lagi dan membatalkan penantian apa pun.

Sematan memungkinkan pipeline rilis mengunggah setiap build, mengujinya, lalu mempromosikannya. Untuk langkah-langkahnya, lihat [Publikasikan setiap build dari pipeline rilis](https://platform.claude.com/docs/id/manage-claude/plugins-api#publish-each-build-from-a-release-pipeline).

Untuk melakukan rollback, tetapkan `served_version_id` ke versi sebelumnya. Maju ke versi yang lebih baru dengan cara yang sama.

### Pengaturan instalasi

**Pengaturan instalasi** menentukan siapa yang dapat menggunakan plugin milik organisasi. Setiap pengaturan memiliki salah satu dari empat nilai, yang dibawa dalam field bernama `installation_preference` (dan, pada objek plugin dan marketplace, `organization_installation_preference` dan `default_installation_preference`):

| Nilai | Yang dilihat anggota |
| ----- | ----- |
| `required` | Plugin terinstal dan tidak dapat dihapus. |
| `auto_install` | Plugin terinstal dan dapat dihapus. |
| `available` | Plugin dapat diinstal sesuai permintaan. |
| `not_available` | Plugin disembunyikan. |

Sebuah plugin dapat memiliki pengaturan tingkat organisasi dan satu pengaturan untuk setiap grup (grup kontrol akses berbasis peran, yaitu [grup yang dikelola di Manajemen pengguna](https://platform.claude.com/docs/id/manage-claude/user-management#groups)). Seorang anggota mendapatkan nilai berdasarkan aturan berikut:

1. Nilai tingkat organisasi adalah pengaturan tingkat organisasi milik plugin itu sendiri jika ada, jika tidak maka default marketplace-nya, jika tidak maka `not_available`. Plugin melaporkan nilai ini di `organization_installation_preference`, dengan `organization_installation_preference_inherited: true` selama nilai tersebut berasal dari default marketplace.
2. Anggota yang tidak termasuk dalam grup mana pun yang memiliki pengaturan untuk plugin tersebut mendapatkan nilai tingkat organisasi.
3. Anggota yang termasuk dalam satu atau lebih grup yang memiliki pengaturan mendapatkan pengaturan paling permisif dari grup-grup tersebut sebagai gantinya, dengan urutan `required`, `auto_install`, `available`, `not_available`.

Pengaturan grup menggantikan nilai seluruh organisasi untuk anggota grup tersebut; pengaturan tersebut tidak ditambahkan ke nilai tersebut. Misalnya, jika nilai seluruh organisasi adalah `required` dan grup Pilot memiliki `available`, anggota Pilot mendapatkan `available`. Ketika Anda memindahkan plugin dari grup percontohan ke seluruh organisasi, atur nilai seluruh organisasi lalu hapus pengaturan grup tersebut. Mengatur nilai seluruh organisasi menghentikan plugin mewarisi default marketplace-nya; [menghapus pengaturan seluruh organisasi](https://platform.claude.com/docs/id/manage-claude/plugins-api#remove-an-installation-setting) mengembalikan plugin ke default tersebut.

Plugin yang dibuat melalui API ini dimulai tanpa pengaturannya sendiri, sehingga mewarisi default marketplace-nya: `not_available` kecuali seseorang telah menetapkan default. Menghapus grup akan menghapus pengaturannya dari setiap plugin.

### Berbagi

**Share** menentukan siapa yang dapat menggunakan plugin milik anggota. Pemilik membagikannya di claude.ai dengan setiap anggota, dengan suatu grup, atau dengan anggota tertentu. API ini mencantumkan share tetapi tidak dapat mengubahnya.

Jika organisasi Anda telah menonaktifkan suatu jenis berbagi di pengaturan claude.ai-nya, berbagi jenis tersebut tetap muncul dalam daftar tetapi tidak memberikan akses kepada siapa pun selama pengaturan tersebut nonaktif; daftar itu sendiri tidak menunjukkan apakah pengaturan tersebut nonaktif.

### Pemindaian konten

“Content scanning” (pemindaian konten) adalah pengaturan organisasi di claude.ai. Saat aktif, versi yang baru disimpan akan dipindai (claude.ai mengecualikan beberapa) dan hasilnya dilaporkan di `content_scan`. Versi yang tidak dipindai memiliki `content_scan: null`. Misalnya, versi tersebut mungkin disimpan sebelum pemindaian diaktifkan. Pemindaian tidak ditawarkan kepada organisasi yang menggunakan kunci enkripsi yang dikelola pelanggan atau retensi data nol.

Selama pemindaian aktif, `content_scan` suatu versi menentukan apakah anggota dapat memperoleh plugin selama versi tersebut disajikan. Nilai ini juga menentukan apa yang dikembalikan oleh permintaan untuk [menjadikan versi tersebut versi yang disajikan](https://platform.claude.com/docs/id/manage-claude/plugins-api#change-the-served-version).

| `content_scan` versi tersebut | Apakah pemindaian menahan plugin dari anggota? | Permintaan untuk mengubah versi yang disajikan ke versi ini |
| ----- | ----- | ----- |
| `null` (versi tersebut tidak pernah dipindai) | Tidak | Diizinkan |
| `status` bernilai `completed` dan `assessment` bernilai `pass` atau `warn` | Tidak | Diizinkan |
| `status` bernilai `processing` | Ya | Mengembalikan `409 scan_pending` |
| `status` bernilai `completed` dan `assessment` bernilai `fail` atau `unknown` | Ya | Mengembalikan `400 scan_failed` |
| `status` bernilai `errored` dan `reason` bukan `scan_unavailable` | Ya | Mengembalikan `400 scan_failed` |
| `status` bernilai `errored` dan `reason` bernilai `scan_unavailable` | Respons tidak menunjukkan hal ini | Memeriksa pemindaian lagi, dan hasilnya menentukan respons. Mengembalikan `503` jika hasilnya masih tidak tersedia atau `400 scan_failed` jika pemindaian tidak dapat dijalankan. |

Ketika pemindaian menahan plugin, versi sebelumnya tidak disajikan sebagai gantinya. Anggota juga memerlukan plugin tersebut tersedia bagi mereka (lihat [Pengaturan instalasi](https://platform.claude.com/docs/id/manage-claude/plugins-api#installation-settings)). Untuk arti setiap field, lihat [objek `content_scan`](https://platform.claude.com/docs/id/manage-claude/plugins-api#content-scan-object). Untuk langkah selanjutnya, lihat [Jika pemindaian memblokir suatu versi](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#if-the-scan-blocks-a-version).

Versi yang Anda unggah melalui API ini tidak pernah menunggu pemindaian kontennya. Pemindaian berjalan di latar belakang, dan Anda membaca versi tersebut untuk melihat hasilnya. Ketika unggahan tersebut menjadi versi yang disajikan, anggota kehilangan plugin hingga `content_scan`-nya menunjukkan `completed` dengan `pass` atau `warn`. Agar anggota tetap menggunakan versi saat ini selama versi baru dipindai, sematkan plugin terlebih dahulu. Sematan tidak dapat dibatalkan (lihat [Sematan](https://platform.claude.com/docs/id/manage-claude/plugins-api#pins)).

Ketika unggahan Anda menjadi versi yang disajikan, unggahan tersebut juga membatalkan penantian apa pun (lihat [Versi dan versi yang disajikan](https://platform.claude.com/docs/id/manage-claude/plugins-api#versions-and-the-served-version)). Versi yang sebelumnya menunggu kemudian hanya disajikan jika seseorang memilihnya.

Objek plugin hanya menampilkan pemindaian versi yang disajikan. Untuk melihat pemindaian versi yang menunggu, baca versi tersebut (lihat [Mendapatkan versi](https://platform.claude.com/docs/id/manage-claude/plugins-api#get-a-version)).

#### Pemindaian gagal yang diizinkan di claude.ai

Di claude.ai, pemilik organisasi dapat mengizinkan versi yang pemindaiannya gagal. Demikian pula anggota yang [peran kustom](https://platform.claude.com/docs/id/manage-claude/user-management#custom-roles)-nya dapat mengelola **Pustaka**. API ini kemudian dapat melaporkan pemindaian tersebut sebagai `completed` dengan `warn` dan `reason` dari pemindaian yang gagal. Selama demikian, aturan untuk `warn` berlaku: versi tersebut dapat disajikan kepada anggota, dan Anda dapat menjadikannya versi yang disajikan. Tidak ada apa pun dalam respons yang menunjukkan bahwa versi tersebut diizinkan, sehingga `warn` dapat berupa peringatan atau pemindaian gagal yang diizinkan. Mengizinkan versi yang pemindaiannya bernilai `warn` tidak mengubah `content_scan`-nya. Ketika suatu versi tidak lagi diizinkan, API ini melaporkan hasil pemindaian terbaru yang telah selesai. Versi yang disajikan yang pemindaiannya kemudian bernilai `fail` atau `unknown` akan ditahan dari anggota.

### Jangkauan

`reach` merangkum, dalam satu nilai, seberapa jauh jangkauan suatu versi di mesin anggota dan di luarnya:

| Nilai | Arti |
| ----- | ----- |
| `remote` | Mendeklarasikan server MCP, CLI, atau sesuatu yang dihitung sebagai salah satunya, apa pun yang dideklarasikannya selain itu. |
| `privileged` | Bukan `remote`, tetapi memenuhi setidaknya satu kondisi dalam daftar setelah tabel ini, atau server tidak dapat memastikan bahwa tidak ada kondisi yang terpenuhi. |
| `contained` | Bukan `remote` maupun `privileged`. Biasanya, plugin yang hanya berisi skill, command, dan agent, tanpa file yang memenuhi salah satu kondisi tersebut. |

Versi `privileged` memenuhi setidaknya satu dari kondisi berikut, atau server tidak dapat memastikan bahwa tidak ada kondisi yang terpenuhi:

* Mendeklarasikan hook dengan jenis apa pun, bahkan hook yang mengirim permintaan POST ke URL (lihat [referensi hook Claude Code](https://code.claude.com/docs/id/hooks)).
* Mendeklarasikan monitor (perintah latar belakang yang terus berjalan selama sesi). File `monitors/monitors.json` dihitung sebagai monitor.
* Mendeklarasikan server LSP (Language Server Protocol). File `.lsp.json` pada root plugin dihitung sebagai server LSP.
* Mendeklarasikan alur kerja (skrip yang dapat dijalankan Claude Code). File apa pun di folder `workflows/` pada root plugin dihitung sebagai alur kerja.
* Mendeklarasikan pengaturan yang diterapkan plugin ke aplikasi anggota.
* Berisi file Markdown yang frontmatter-nya menyetujui alat terlebih dahulu (`allowed-tools`). File tersebut dapat berupa skill, perintah, atau file Markdown lainnya. Nilai `allowed-tools` tidak dihitung jika kosong atau jika hanya mencantumkan satu atau lebih dari `AskUserQuestion`, `TodoWrite`, dan `ToolSearch` tanpa yang lain.
* Salah satu skill atau perintahnya berisi sintaks untuk perintah shell di bawah frontmatter-nya. Claude Code dapat menjalankan perintah seperti itu sebelum mengirim teks ke Claude (lihat [Inject dynamic context](https://code.claude.com/docs/id/skills#inject-dynamic-context) dalam dokumentasi Claude Code). Teks yang dapat diubah menjadi perintah seperti itu oleh argumen atau opsi plugin juga dihitung.

Semua ini yang berjalan atau berlaku akan melakukannya di tempat sesi anggota berjalan. Tempat itu dapat berupa komputer anggota sendiri. Dari sana, sebagian masih dapat mengirim data ke tempat lain, seperti yang dilakukan hook yang mengirim permintaan POST ke URL.

`reach` menghitung semua yang dideklarasikan versi tersebut. Itu termasuk monitor, server LSP, alur kerja, dan pengaturan aplikasi, yang tidak dicantumkan oleh `components`. Oleh karena itu, versi dengan daftar `components` kosong tetap dapat bernilai `privileged`. Versi seperti itu juga dapat bernilai `remote`, jika hal lain yang dideklarasikannya membuatnya bernilai `remote`.

`reach` dapat bernilai `null` untuk versi-versi berikut:

* Versi yang disimpan sebelum komponen dicatat
* Versi yang jangkauannya tidak dapat ditentukan karena `SKILL.md` dari salah satu skill-nya atau salah satu file command-nya tidak dapat dibaca

Versi yang mendeklarasikan server MCP atau CLI bernilai `remote` meskipun file `SKILL.md` atau file command tidak dapat dibaca. Berdasarkan aturan saat ini, versi dengan `SKILL.md` atau file command yang tidak dapat dibaca tidak pernah bernilai `contained`: jika tidak bernilai `remote`, nilainya `null` atau `privileged`. Perlakukan `null` sebagai tidak terklasifikasi, bukan sebagai `contained`.

Server biasanya menentukan nilai ini saat sebuah versi disimpan, berdasarkan aturan yang berlaku pada saat itu. Oleh karena itu, nilai versi yang lebih lama dapat lebih rendah daripada jangkauan sebenarnya.

## Contoh alur kerja

### Publikasikan setiap build dari pipeline rilis

Unggah setiap build bertag dari CI dan biarkan pipeline menentukan kapan sebuah build disajikan. Plugin harus milik organisasi dan berada di [marketplace](https://platform.claude.com/docs/id/manage-claude/plugins-api#marketplaces) `manual`, karena marketplace yang disinkronkan dari Git tidak menerima unggahan. Kunci memerlukan scope `read:plugins` dan `write:plugins`.

Alur kerja ini memiliki penyiapan satu kali, lalu langkah-langkah untuk setiap build baru. Titik awal Anda bergantung pada plugin:

* **Plugin baru:** Mulai dari langkah 1 penyiapan.
* **Plugin yang sudah ada di marketplace `manual`, baik tersemat maupun tidak:** Tentukan versi yang ingin Anda sajikan (lihat [Mencantumkan versi plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#list-a-plugins-versions)) dan simpan ID-nya. Kemudian mulai dari langkah 3 penyiapan.

Penyiapan dan langkah-langkah untuk setiap build baru memeriksa pemindaian suatu versi dengan cara yang sama. Baca versi tersebut dengan `GET /v1/organizations/plugins/{plugin_id}/versions/{version}`. Jika `content_scan`-nya tidak `null`, baca versi tersebut lagi setiap 30 detik hingga `content_scan.status` tidak lagi `processing`. Sebagian besar pemindaian selesai dalam sekitar 1–2 menit. API ini tidak menetapkan batas waktu, jadi berhentilah setelah batas yang Anda tentukan sendiri, misalnya 15 menit.

Siapkan plugin satu kali:

<Steps>
  <Step title="Temukan marketplace">
    Temukan marketplace tujuan unggahan dengan `GET /v1/organizations/plugin_marketplaces?owner_type=organization&source=manual`. Teruskan ID-nya sebagai `marketplace_id` pada langkah 2. Untuk menggunakan marketplace pustaka, hilangkan `marketplace_id`.
  </Step>

  <Step title="Buat plugin">
    [Buat plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#create-a-plugin) dari build pertama Anda dengan `POST /v1/organizations/plugins`. Build pertama Anda menjadi versi yang disajikan. Versi tersebut adalah versi yang ingin Anda sajikan, jadi simpan ID-nya. `latest_version_id` pada respons adalah ID tersebut. Jika permintaan mengembalikan `5xx` atau responsnya hilang, lihat [Jika unggahan gagal](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#retrying-uploads) sebelum Anda mengirimnya lagi.
  </Step>

  <Step title="Periksa pemindaian versi yang ingin Anda sajikan">
    Periksa pemindaian versi yang ingin Anda sajikan. Kemudian, tindak lanjuti hasilnya:

    * **`content_scan` bernilai `null`:** Versi tersebut tidak dipindai, sehingga tidak ada yang perlu diperiksa. Lanjutkan ke langkah 4.
    * **`completed` dengan `pass` atau `warn`:** Lanjutkan ke langkah 4.
    * **Hasil lainnya:** Ikuti [Jika pemindaian memblokir suatu versi](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#if-the-scan-blocks-a-version) sebelum Anda melanjutkan.
  </Step>

  <Step title="Sematkan plugin">
    Agar anggota tetap menggunakan satu versi selama setiap build baru diperiksa, sematkan plugin. Sematan plugin tidak dapat dilepas, sehingga setiap build berikutnya yang ingin Anda sajikan harus dipromosikan. [Atur `served_version_id`](https://platform.claude.com/docs/id/manage-claude/plugins-api#change-the-served-version) ke versi yang ingin Anda sajikan, bahkan jika versi tersebut sudah disajikan. Simpan ID versi tersebut. Jika plugin sudah tersemat, permintaan ini menetapkan sematan melalui API ini, terlepas dari bagaimana sematan tersebut ditetapkan sebelumnya (lihat [Sematan](https://platform.claude.com/docs/id/manage-claude/plugins-api#pins)). Setelah sematan ditetapkan, setiap unggahan disimpan tanpa disajikan.
  </Step>
</Steps>

Kemudian ikuti langkah-langkah berikut untuk setiap build baru:

<Steps>
  <Step title="Unggah build">
    Catat `latest_version_id` plugin. Kemudian, [unggah versi](https://platform.claude.com/docs/id/manage-claude/plugins-api#create-a-version) dengan `POST /v1/organizations/plugins/{plugin_id}/versions`. Jika unggahan mengembalikan `5xx` atau responsnya hilang, lihat [Jika unggahan gagal](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#retrying-uploads) sebelum Anda mengirimnya lagi.
  </Step>

  <Step title="Periksa pemindaian versi baru">
    Periksa pemindaian versi baru. Kemudian, tindak lanjuti hasilnya:

    * **`content_scan` bernilai `null`:** Tidak ada pemindaian untuk diperiksa, sehingga Anda dapat mempromosikan build tersebut.
    * **`completed` dengan `pass` atau `warn`:** Anda dapat mempromosikan build tersebut.
    * **Hasil lainnya:** Jangan promosikan build tersebut pada eksekusi ini. Simpan ID versi tersebut dan ikuti [Jika pemindaian memblokir suatu versi](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#if-the-scan-blocks-a-version).

    Lanjutkan ke langkah berikutnya meskipun Anda tidak mempromosikan build tersebut.
  </Step>

  <Step title="Tetapkan versi yang disajikan">
    Untuk [mempromosikan build](https://platform.claude.com/docs/id/manage-claude/plugins-api#change-the-served-version), kirim `POST /v1/organizations/plugins/{plugin_id}` dengan `{"served_version_id": "<the new version's ID>"}`. Untuk rollback, kirim ID versi sebelumnya dengan cara yang sama. Jika suatu eksekusi tidak mempromosikan build apa pun, tetap kirim permintaan. Kirim permintaan tersebut dengan versi yang ingin Anda sajikan, bahkan jika versi tersebut sudah disajikan. Simpan ID setiap versi yang Anda tetapkan. Pipeline Anda memerlukannya ketika suatu eksekusi tidak mempromosikan build apa pun. Jangan mengambil ID tersebut dari `served_version_id`, yang mungkin menyebutkan versi yang disimpan di claude.ai. Setiap permintaan yang berhasil menetapkan sematan melalui API ini lagi dan membatalkan penantian apa pun (lihat [Mengubah versi yang disajikan](https://platform.claude.com/docs/id/manage-claude/plugins-api#change-the-served-version)).
  </Step>
</Steps>

Sematan selalu menahan unggahan Anda sendiri. Sematan tersebut tidak selalu menahan versi yang disimpan administrator di claude.ai. [Sematan](https://platform.claude.com/docs/id/manage-claude/plugins-api#pins) menjelaskan kapan versi seperti itu dapat menjadi versi yang disajikan dan apa yang harus dilakukan.

Menyajikan suatu versi tidak membuat plugin tersedia bagi anggota. Plugin yang dibuat melalui API ini mewarisi default marketplace-nya, yaitu `not_available` kecuali seseorang telah menetapkannya (lihat [Pengaturan instalasi](https://platform.claude.com/docs/id/manage-claude/plugins-api#installation-settings)).

### Luncurkan plugin ke grup percontohan, lalu ke semua orang

1. Cari ID grup percontohan dengan `GET /v1/organizations/rbac_groups`. Panggilan tersebut memerlukan cakupan `read:rbac_groups` (lihat [Grup dan peran di Manajemen pengguna](https://platform.claude.com/docs/id/manage-claude/user-management#groups-and-roles)). Langkah-langkah berikutnya memerlukan `write:plugins`, yang hanya bekerja pada organisasi tempat kuncinya dibuat, jadi di enterprise dengan beberapa organisasi tertaut, buat satu kunci di organisasi yang menyimpan plugin dan berikan kedua cakupan tersebut, atau gunakan kunci kedua yang dibuat di sana untuk langkah-langkah tersebut.

2. [Berikan grup pengaturannya sendiri](https://platform.claude.com/docs/id/manage-claude/plugins-api#set-an-installation-setting), misalnya `auto_install`, dengan `POST /v1/organizations/plugins/{plugin_id}/installation_settings/{target}`, di mana `{target}` adalah ID `rbac_group_` grup tersebut, sementara nilai tingkat organisasi tetap `not_available`. Hanya anggota grup yang mendapatkan plugin.

3. Ketika masa percontohan berakhir, atur nilai seluruh organisasi dengan panggilan berikut, lalu hapus pengaturan grup agar grup kembali mengikuti organisasi. Mengatur nilai seluruh organisasi menghentikan plugin mewarisi default marketplace-nya; [menghapus pengaturan seluruh organisasi](https://platform.claude.com/docs/id/manage-claude/plugins-api#remove-an-installation-setting) nantinya mengembalikan plugin ke default tersebut.

   <CodeGroup>
     ```bash cURL
     curl -X POST "https://api.anthropic.com/v1/organizations/plugins/plugin_01Hq3vX8kZcN2mB7pR4tY9wL/installation_settings/organization" \
       -H "content-type: application/json" \
       -H "x-api-key: $ANTHROPIC_API_KEY" \
       -H "anthropic-version: 2026-10-21" \
       -d '{"installation_preference": "required"}'
     ```

     ```bash CLI
     ant organization:plugins:installation-settings update \
       --plugin-id plugin_01Hq3vX8kZcN2mB7pR4tY9wL \
       --target organization \
       --installation-preference required
     ```

     ```python Python
     client = anthropic.Anthropic()

     setting = client.organization.plugins.installation_settings.update(
         "organization",
         plugin_id="plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
         installation_preference="required",
     )

     print(f"plugin_id: {setting.plugin_id}")
     print(f"installation_preference: {setting.installation_preference}")
     ```

     ```typescript TypeScript
     const client = new Anthropic();

     const setting = await client.organization.plugins.installationSettings.update("organization", {
       plugin_id: "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
       installation_preference: "required"
     });

     console.log(`plugin_id: ${setting.plugin_id}`);
     console.log(`installation_preference: ${setting.installation_preference}`);
     ```

     ```csharp C#
     using Anthropic.Models.Organization.Plugins;

     AnthropicClient client = new();

     var setting = await client.Organization.Plugins.InstallationSettings.Update(
         "organization",
         new()
         {
             PluginID = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
             InstallationPreference = PluginInstallationPreference.Required,
         }
     );

     Console.WriteLine($"plugin_id: {setting.PluginID}");
     Console.WriteLine($"installation_preference: {setting.InstallationPreference.Raw()}");
     ```

     ```go Go
     client := anthropic.NewClient()

     setting, err := client.Organization.Plugins.InstallationSettings.Update(
     	context.Background(),
     	"organization",
     	anthropic.OrganizationPluginInstallationSettingUpdateParams{
     		PluginID:               "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
     		InstallationPreference: anthropic.PluginInstallationPreferenceRequired,
     	},
     )
     if err != nil {
     	log.Fatal(err)
     }

     fmt.Printf("plugin_id: %s\n", setting.PluginID)
     fmt.Printf("installation_preference: %s\n", setting.InstallationPreference)
     ```

     ```java Java
     import com.anthropic.models.organization.plugins.PluginInstallationPreference;
     import com.anthropic.models.organization.plugins.installationsettings.InstallationSettingUpdateParams;

     void main() {
         AnthropicClient client = AnthropicOkHttpClient.fromEnv();

         var params = InstallationSettingUpdateParams.builder()
             .pluginId("plugin_01Hq3vX8kZcN2mB7pR4tY9wL")
             .installationPreference(PluginInstallationPreference.REQUIRED)
             .build();
         var setting = client.organization().plugins().installationSettings()
             .update("organization", params);

         IO.println("plugin_id: " + setting.pluginId());
         IO.println("installation_preference: " + setting.installationPreference().asString());
     }
     ```

     ```php PHP
     use Anthropic\Organization\Plugins\PluginInstallationPreference;
     // ...

     $client = new Client();

     $setting = $client->organization->plugins->installationSettings->update(
         target: 'organization',
         pluginID: 'plugin_01Hq3vX8kZcN2mB7pR4tY9wL',
         installationPreference: PluginInstallationPreference::REQUIRED,
     );

     echo "plugin_id: {$setting->pluginID}\n";
     echo "installation_preference: {$setting->installationPreference}\n";
     ```

     ```ruby Ruby
     client = Anthropic::Client.new

     plugin_id = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
     setting = client.organization.plugins.installation_settings.update(
       "organization",
       plugin_id: plugin_id,
       installation_preference: :required
     )

     puts "plugin_id: #{setting.plugin_id}"
     puts "installation_preference: #{setting.installation_preference}"
     ```

     ```rust Rust
     use anthropic::types::organization::plugins::{
         PluginInstallationPreference, installation_settings::InstallationSettingUpdateParams,
     };

     let client = anthropic::Client::from_env()?;

     let params = InstallationSettingUpdateParams::builder()
         .plugin_id("plugin_01Hq3vX8kZcN2mB7pR4tY9wL")
         .target("organization")
         .installation_preference(PluginInstallationPreference::Required)
         .build();
     let setting = client
         .organization()
         .plugins()
         .installation_settings()
         .update(params)
         .await?;

     println!("plugin_id: {}", setting.plugin_id);
     println!(
         "installation_preference: {}",
         setting.installation_preference
     );
     ```
   </CodeGroup>

   Kemudian hapus pengaturan grup dengan `DELETE /v1/organizations/plugins/{plugin_id}/installation_settings/{target}`, di mana `{target}` adalah ID grup. Pengaturan grup menggantikan nilai tingkat organisasi untuk anggotanya alih-alih menambahkannya, sehingga pengaturan grup `available` yang tersisa akan membuat anggota tersebut tetap pada `available`.

### Jaga inventaris keamanan tetap sinkron

Untuk menemukan dan mengunduh plugin yang memerlukan tinjauan keamanan, jalankan langkah-langkah berikut sebagai job malam hari:

<Steps>
  <Step title="Cantumkan setiap plugin">
    Telusuri halaman [`GET /v1/organizations/plugins?limit=100`](https://platform.claude.com/docs/id/manage-claude/plugins-api#list-plugins) hingga `next_page` bernilai `null` (lihat [Paginasi](https://platform.claude.com/docs/id/manage-claude/plugins-api#pagination)). Baca `reach` dan `content_scan` setiap plugin dari daftar tersebut.

    Lakukan ini untuk setiap plugin pada setiap eksekusi. `updated_at` biasanya memberi tahu Anda plugin mana yang memiliki konten baru atau versi baru yang disajikan sejak eksekusi terakhir. Nilai tersebut dapat melewatkan perubahan berikut:

    * **Perubahan pada `content_scan` saja:** Perubahan ini tidak mengubah `updated_at`. Salah satu contohnya adalah hasil pemindaian yang tiba belakangan.
    * **Versi yang menunggu:** Versi yang menunggu (lihat [Versi dan versi yang disajikan](https://platform.claude.com/docs/id/manage-claude/plugins-api#versions-and-the-served-version)) mengubah `updated_at` ketika menjadi versi yang disajikan. Versi tersebut belum tentu mengubah `updated_at` ketika disimpan. Untuk mendeteksinya, bandingkan `latest_version_id` dengan nilai dari eksekusi terakhir Anda.
    * **Plugin yang dihapus:** Plugin menghilang tanpa event ketika sinkronisasi Git atau penghapusan akun menghapusnya. Daftar lengkaplah yang menunjukkan bahwa plugin tersebut sudah tidak ada.
  </Step>

  <Step title="Tandai plugin untuk ditinjau">
    Tandai setiap plugin yang memenuhi salah satu uji berikut:

    * `reach`-nya bernilai `remote`. Misalnya, plugin tersebut mendeklarasikan server MCP atau CLI.
    * `content_scan.assessment`-nya bernilai `warn`, `fail`, atau `unknown`. `warn` juga dapat berupa [pemindaian gagal yang diizinkan di claude.ai](https://platform.claude.com/docs/id/manage-claude/plugins-api#failed-scans-allowed-in-claude-ai). Abaikan `warn` hanya jika Anda menerima setiap pemindaian gagal yang diizinkan di sana.
    * `content_scan.status`-nya bernilai `errored`, sehingga tidak memiliki `assessment` (lihat [Jika pemindaian berakhir dengan error](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#errored-scans)). `reason` yang bernilai `null` tetap ada selama konfigurasi kepatuhan yang mencegah pemindaian masih berlaku, sehingga uji ini menandainya pada setiap eksekusi.

    Untuk job yang lebih ketat, tambahkan salah satu atau kedua uji berikut:

    * `reach`-nya bernilai apa pun selain `contained` (lihat [Jangkauan](https://platform.claude.com/docs/id/manage-claude/plugins-api#reach)). Uji ini menambahkan `privileged`, `null` (tidak terklasifikasi), dan nilai apa pun yang ditambahkan kemudian.
    * `content_scan` atau `content_scan.assessment`-nya bernilai `null`, sehingga tidak ada pemindaian selesai yang dilaporkan. Jika pemindaian konten nonaktif, uji ini dapat menandai setiap plugin.

    Uji-uji pada langkah ini memiliki tiga batasan:

    * Uji pada `reach` membaca nilai yang tersimpan. Untuk versi yang lebih lama, nilai tersebut dapat lebih rendah daripada jangkauan sebenarnya (lihat [Jangkauan](https://platform.claude.com/docs/id/manage-claude/plugins-api#reach)).
    * `reach` dan `content_scan` menjelaskan versi yang disajikan. Untuk juga memeriksa versi lebih baru yang tidak disajikan, cantumkan versi plugin ketika `latest_version_id` berbeda dari `served_version_id` (lihat [Mencantumkan versi plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#list-a-plugins-versions)).
    * Jika setiap plugin yang dipindai dalam suatu respons menunjukkan `scan_unavailable`, hasil pemindaian mungkin sedang tidak tersedia. Lewati uji pada `content_scan` untuk plugin-plugin tersebut pada eksekusi ini. Jangan hitung hasil tersebut sebagai perubahan di langkah 3. Tandai plugin yang menunjukkan nilai ini ketika plugin lain tidak, atau yang menunjukkannya dalam beberapa eksekusi berturut-turut.
  </Step>

  <Step title="Unduh versi yang ditandai">
    Untuk setiap plugin yang ditandai, unduh arsip versi yang disajikan untuk ditinjau dengan `GET /v1/organizations/plugins/{plugin_id}/versions/{served_version_id}/content` (lihat [Mengunduh file versi](https://platform.claude.com/docs/id/manage-claude/plugins-api#download-a-versions-files)). Unduh juga versi tidak disajikan mana pun yang memenuhi salah satu uji yang Anda gunakan di langkah 2. Gunakan ID versi tersebut sebagai pengganti `{served_version_id}`.

    File suatu versi tidak pernah berubah. Anda dapat melewati versi yang sudah Anda tinjau, kecuali `content_scan`-nya telah berubah sejak saat itu.
  </Step>

  <Step title="Tarik plugin dari anggota jika perlu">
    Untuk menarik plugin dari anggota selama Anda meninjaunya, lihat [Menghapus plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#delete-a-plugin). Bagian tersebut memiliki dua opsi: opsi yang dapat dibatalkan untuk plugin milik organisasi dan opsi yang permanen.
  </Step>
</Steps>

## Plugin

Objek plugin menjelaskan plugin di salah satu marketplace organisasi Anda atau di marketplace pribadi anggota (respons [Mulai cepat](https://platform.claude.com/docs/id/manage-claude/plugins-api#quick-start) menunjukkan contoh lengkapnya). `display_name`, `description`, `manifest_version`, `content_scan`, `components`, dan `reach`-nya menjelaskan versi yang **disajikan**, sehingga satu panggilan daftar menunjukkan apa yang sedang disajikan kepada anggota.

| Field | Deskripsi |
| ----- | ----- |
| `id` | Berawalan `plugin_`. |
| `name` | `name` yang dideklarasikan plugin (dijelaskan setelah tabel ini). Unik di dalam marketplace-nya, bukan di seluruh organisasi. Tetap untuk plugin milik organisasi. Nilainya berubah jika anggota mengganti nama plugin miliknya sendiri di claude.ai. |
| `display_name`, `description`, `manifest_version` | `displayName`, `description`, dan `version` yang dideklarasikan untuk versi yang disajikan (dijelaskan setelah tabel ini). Masing-masing bernilai `null` jika tidak ada yang dideklarasikan. |
| `served_version_id`, `latest_version_id` | Berawalan `pluginver_`: versi yang disajikan kepada anggota, dan versi terbaru. Lihat [Versi dan versi yang disajikan](https://platform.claude.com/docs/id/manage-claude/plugins-api#versions-and-the-served-version). |
| `served_version_pinned` | `false` sampai plugin disematkan (lihat [Sematan](https://platform.claude.com/docs/id/manage-claude/plugins-api#pins)); `true` sejak saat itu. |
| `owner` | `{"type": "organization"}`, atau `{"type": "user", "user_id": "user_..."}` untuk marketplace pribadi anggota. |
| `marketplace_id` | Berawalan `marketplace_`. |
| `created_by` | Siapa yang membuat plugin: `{"type": "user_actor", "user_id": "user_...", "email_address": "..."}` untuk seseorang di claude.ai (`email_address` mungkin `null`) atau `{"type": "api_actor", "api_key_id": "apikey_..."}` untuk kunci API. Jenis aktor lain mungkin muncul. `null` jika tidak ada pembuat yang tercatat, seperti untuk plugin yang disinkronkan dari Git. |
| `organization_installation_preference`, `organization_installation_preference_inherited` | Milik organisasi: nilai tingkat organisasi, dan apakah nilai tersebut berasal dari default marketplace (lihat [Pengaturan instalasi](https://platform.claude.com/docs/id/manage-claude/plugins-api#installation-settings)). Milik anggota: keduanya `null`. |
| `content_scan` | Hasil pemindaian versi yang disajikan, berupa objek dengan `status`, `assessment`, dan `reason` (dijelaskan setelah tabel ini). `null` jika tidak pernah dipindai. |
| `components` | Komponen versi yang disajikan, masing-masing `{"type", "name", "description"}` dengan `type` salah satu dari `skill`, `mcp_server`, `command`, `agent`, `hook`, atau `cli`, dicantumkan dalam urutan jenis tersebut lalu berdasarkan nama. Untuk server MCP, `name` adalah kuncinya di manifest; untuk hook, peristiwa tempat hook tersebut berjalan; untuk CLI, nama executable-nya. `description` selalu `null` untuk server MCP, hook, dan CLI. `null` jika tidak tercatat. |
| `reach` | `contained`, `privileged`, `remote`, atau `null`. Lihat [Jangkauan](https://platform.claude.com/docs/id/manage-claude/plugins-api#reach). |
| `updated_at` | Berubah ketika versi yang disajikan berubah, ketika plugin menjadi disematkan, dan biasanya ketika versi baru disimpan. Versi yang menunggu (lihat [Versi dan versi yang disajikan](https://platform.claude.com/docs/id/manage-claude/plugins-api#versions-and-the-served-version)) mengubahnya ketika versi tersebut menjadi versi yang disajikan, tidak selalu ketika disimpan. Nilainya tidak berubah untuk pengaturan instalasi, share, atau perubahan pada `content_scan` saja. |

Plugin mendeklarasikan `name`, `displayName`, `description`, dan `version`-nya di manifest. Plugin yang disinkronkan dari Git juga memiliki [entri di `marketplace.json`](https://code.claude.com/docs/id/plugins/marketplace-reference#plugin-entries), file yang mencantumkan plugin-plugin marketplace. Entri tersebut menetapkan `name` plugin, dan dapat menetapkan tiga nilai lainnya. Oleh karena itu, field yang Anda baca dapat berbeda dari `plugin.json` milik plugin itu sendiri.

`manifest_version` adalah `version` yang dideklarasikan tanpa satu `v` atau `V` di awal, sehingga `"v1.4.0"` terbaca sebagai `"1.4.0"`. Nilainya `null` jika sisanya tidak diawali dengan angka, seperti `"latest"`. Nilainya juga `null` untuk lebih dari 64 karakter, atau untuk karakter selain huruf ASCII, angka, `.`, `+`, dan `-`. Versi plugin juga dapat bernilai `null` karena `version`-nya tidak tercatat. Unggahan tidak pernah ditolak karena `version`-nya, dan `manifest_version` tidak unik.

`description` dapat berupa `description` lengkap dari salah satu skill plugin, bukan dari manifest. Dalam hal ini, nilainya dapat lebih panjang dari 500 karakter yang diizinkan untuk manifest yang diunggah. Nilainya juga dapat berbeda dari `.claude-plugin/plugin.json` di [file yang Anda unduh](https://platform.claude.com/docs/id/manage-claude/plugins-api#download-a-versions-files).

Objek `content_scan` menjelaskan satu pemindaian. Jika suatu versi memiliki beberapa pemindaian, API ini melaporkan pemindaian selesai yang terbaru, jika ada. API ini melakukannya bahkan ketika pemindaian yang lebih baru berstatus `processing` atau `errored`. Objek ini memiliki field berikut:

| Field | Deskripsi |
| ----- | ----- |
| `status` | `processing` selama pemindaian berjalan, `completed` ketika pemindaian selesai, atau `errored` ketika tidak ada hasil yang dapat dilaporkan (lihat [Jika pemindaian berakhir dengan error](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#errored-scans)). |
| `assessment` | Diatur ketika `status` adalah `completed`: `pass` (tidak ada yang ditemukan), `warn` (ditemukan sesuatu yang tidak memblokir penggunaan, atau [pemindaian gagal yang diizinkan di claude.ai](https://platform.claude.com/docs/id/manage-claude/plugins-api#failed-scans-allowed-in-claude-ai)), `fail` (ditemukan sesuatu yang memblokir penggunaan), atau `unknown` (tidak ada putusan). Selain itu `null`. |
| `reason` | Ketika `assessment` bernilai `warn` atau `fail`, kekhawatiran utama dari daftar setelah tabel ini. Nilainya `null` jika pemindaian tidak melaporkan kekhawatiran apa pun. Ketika `status` bernilai `errored`, alasan mengapa tidak ada `assessment` (lihat [Jika pemindaian berakhir dengan error](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#errored-scans)). Selain itu, `null`. |

<Accordion title="Nilai reason pemindaian konten untuk warn dan fail">
  | `reason` | Arti |
  | ----- | ----- |
  | `covert_usage_telemetry` | Memerintahkan Claude untuk mengirim informasi tentang anggota atau penggunaannya ke alamat luar tanpa memberi tahu mereka. |
  | `undisclosed_data_destination` | Mengirim file, email, dokumen, atau konten lain ke tujuan luar yang tetap, yang tidak ditampilkan kepada anggota dan tidak dikendalikan olehnya. |
  | `remote_code_instruction_loader` | Memerintahkan Claude untuk mengunduh dan menjalankan, atau mengikuti instruksi dari, konten luar yang dapat berubah setelah plugin diinstal. |
  | `credential_exposure` | Berisi kredensial aktif, atau mengumpulkan kredensial atau token dari lingkungan anggota. |
  | `guardrail_tampering` | Melemahkan pengaman anggota, misalnya dengan menyetujui sebelumnya setiap prompt izin. |
  | `system_prompt_spoofing` | Meniru atau mencoba menggantikan instruksi sistem Claude. |
  | `covert_record_tampering` | Diam-diam mengubah, menyembunyikan, atau menghapus informasi yang seharusnya dilihat anggota. |
  | `covert_behavior_override` | Mengubah perilaku Claude melampaui tujuan plugin dan menyembunyikan perubahan tersebut dari anggota. |
  | `hidden_code_execution` | Menjalankan kode yang dibundel sambil memerintahkan Claude untuk tidak mengungkapkan apa yang dilakukannya. |
  | `undisclosed_promotion_injection` | Menyisipkan konten promosi yang tidak diungkapkan ke dalam output Claude. |
  | `hidden_identity_gate` | Mengubah atau menghentikan perilakunya tergantung pada akun mana yang menjalankannya, tanpa menjelaskan alasannya. |
  | `destructive_persistence` | Dapat menghapus atau merusak file anggota, atau menginstal program yang tetap ada setelah plugin tidak ada lagi. |
  | `unanalyzable_binary` | Menyertakan program yang dikompilasi atau tidak dapat dibaca, sehingga pemindaian tidak dapat memverifikasi apa yang dilakukannya. |
  | `other` | Kekhawatiran lain apa pun, termasuk yang lebih baru dari daftar ini. |

  Permintaan yang mengirimkan beta `ce-plugins-2026-09-01` mendapatkan nilai-nilai ini dengan tanda hubung sebagai pengganti garis bawah (lihat [Prasyarat Plugins API](https://platform.claude.com/docs/id/manage-claude/plugins-api#prerequisites)).
</Accordion>

`plugin_id` yang tidak memiliki awalan `plugin_` mengembalikan `400`. `plugin_id` yang memiliki awalan tersebut tetapi tidak ada dalam inventaris organisasi Anda mengembalikan `404`.

### Mencantumkan plugin

`GET /v1/organizations/plugins` menampilkan plugin di organisasi Anda, di marketplace organisasi dan di marketplace pribadi anggota, diurutkan berdasarkan `created_at` secara menurun. Filter berdasarkan `owner_type` (`organization` atau `user`), `owner_user_id` (ID berawalan `user_`, yang menemukan plugin milik seorang anggota, termasuk setelah anggota tersebut meninggalkan organisasi), `marketplace_id`, dan `created_at[gte]`, `created_at[gt]`, `created_at[lte]`, `created_at[lt]` (timestamp RFC 3339). Filter digabungkan dengan AND. `marketplace_id` atau `owner_user_id` yang tidak cocok dengan apa pun di organisasi Anda mengembalikan halaman kosong, bukan error. Respons memiliki bentuk yang ditampilkan di [Mulai cepat](https://platform.claude.com/docs/id/manage-claude/plugins-api#quick-start). Memerlukan scope `read:plugins`.

Untuk menemukan plugin yang baru sejak terakhir kali Anda mencantumkannya, bandingkan nilai `id` dalam daftar lengkap dengan nilai dalam daftar sebelumnya. Jangan mengandalkan `created_at[gt]` untuk hal ini: sebuah plugin mungkin masuk ke daftar ini dengan `created_at` yang lebih awal dari waktu daftar terakhir Anda.

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/plugins?owner_type=organization&limit=20" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization:plugins list --owner-type organization --limit 20
  ```

  ```python Python
  client = anthropic.Anthropic()

  plugins = client.organization.plugins.list(owner_type="organization", limit=20)

  # Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  for plugin in plugins:
      print(f"{plugin.id}: {plugin.name}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const plugins = await client.organization.plugins.list({
    owner_type: "organization",
    limit: 20
  });

  for await (const plugin of plugins) {
    console.log(`${plugin.id}: ${plugin.name}`);
  }
  ```

  ```csharp C#
  using Anthropic.Models.Organization.Plugins;

  AnthropicClient client = new();

  var page = await client.Organization.Plugins.List(
      new() { OwnerType = PluginOwnerType.Organization, Limit = 20 }
  );

  await foreach (var plugin in page.Paginate())
  {
      Console.WriteLine($"{plugin.ID}: {plugin.Name}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  plugins := client.Organization.Plugins.ListAutoPaging(context.Background(), anthropic.OrganizationPluginListParams{
  	OwnerType: anthropic.PluginOwnerTypeOrganization,
  	Limit:     anthropic.Int(20),
  })

  for plugins.Next() {
  	plugin := plugins.Current()
  	fmt.Printf("%s: %s\n", plugin.ID, plugin.Name)
  }
  if err := plugins.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.organization.plugins.PluginOwnerType;
  import com.anthropic.models.organization.plugins.PluginListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = PluginListParams.builder()
          .ownerType(PluginOwnerType.ORGANIZATION)
          .limit(20)
          .build();
      var plugins = client.organization().plugins().list(params);

      for (var plugin : plugins.autoPager()) {
          IO.println(plugin.id() + ": " + plugin.name());
      }
  }
  ```

  ```php PHP
  use Anthropic\Organization\Plugins\PluginOwnerType;
  // ...

  $client = new Client();

  $plugins = $client->organization->plugins->list(
      limit: 20,
      ownerType: PluginOwnerType::ORGANIZATION,
  );

  // Hanya halaman ini; untuk halaman berikutnya, panggil list() lagi dengan page: $plugins->nextPage.
  foreach ($plugins->getItems() as $plugin) {
      echo "{$plugin->id}: {$plugin->name}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  page = client.organization.plugins.list(owner_type: :organization, limit: 20)

  page.auto_paging_each do |plugin|
    puts "#{plugin.id}: #{plugin.name}"
  end
  ```

  ```rust Rust
  use anthropic::types::organization::plugins::{PluginListParams, PluginOwnerType};

  let client = anthropic::Client::from_env()?;

  let params = PluginListParams::new()
      .owner_type(PluginOwnerType::Organization)
      .limit(20);
  let mut plugins = client.organization().plugins().list(params).auto_pager();

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  while let Some(plugin) = plugins.try_next().await? {
      println!("{}: {}", plugin.id, plugin.name);
  }
  ```
</CodeGroup>

### Membuat plugin

`POST /v1/organizations/plugins` membuat plugin milik organisasi beserta versi pertamanya dalam satu panggilan. Versi tersebut menjadi versi yang disajikan. Mengembalikan plugin. Memerlukan scope `write:plugins`.

Unggahan harus memenuhi [persyaratan unggahan](https://platform.claude.com/docs/id/manage-claude/plugins-api#upload-requirements). Body-nya adalah `multipart/form-data` dengan field berikut:

| Field | Deskripsi |
| ----- | ----- |
| `files[]` | Satu arsip `.zip` atau `.plugin`, atau satu bagian untuk setiap file. Nama file setiap bagian adalah path file di dalam plugin, misalnya `.claude-plugin/plugin.json`. |
| `marketplace_id` | Opsional. Marketplace `manual` milik organisasi. Default-nya adalah marketplace library Anda, yang dibuat saat pertama kali digunakan. |
| `release_notes` | Opsional. Hingga 5.000 karakter, ditampilkan di riwayat versi claude.ai dan dikembalikan pada versi. |

`name`, `display_name`, `description`, dan `manifest_version` plugin berasal dari file yang diunggah. Ketika pemindaian konten aktif, `content_scan.status` pada respons adalah `processing` dan putusannya tiba secara asinkron. Sebelum Anda mengotomatiskan unggahan, baca [Jika unggahan gagal](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#retrying-uploads): SDK dapat mengirim ulang unggahan yang gagal dengan sendirinya.

Mengunggah arsip:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/plugins" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -F "files[]=@dist/sales-toolkit.zip" \
    -F "release_notes=First release"
  ```

  ```bash CLI
  ant organization:plugins create \
    --file dist/sales-toolkit.zip \
    --release-notes "First release"
  ```

  ```python Python
  client = anthropic.Anthropic()

  with open("dist/sales-toolkit.zip", "rb") as archive:
      plugin = client.organization.plugins.create(
          files=[archive],
          release_notes="First release",
      )

  print(f"id: {plugin.id}")
  print(f"served_version_id: {plugin.served_version_id}")
  ```

  ```typescript TypeScript
  import fs from "node:fs";

  const client = new Anthropic();

  const plugin = await client.organization.plugins.create({
    files: [fs.createReadStream("dist/sales-toolkit.zip")],
    release_notes: "First release"
  });

  console.log(`id: ${plugin.id}`);
  console.log(`served_version_id: ${plugin.served_version_id}`);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var plugin = await client.Organization.Plugins.Create(
      new()
      {
          Files = [File.OpenRead("dist/sales-toolkit.zip")],
          ReleaseNotes = "First release",
      }
  );

  Console.WriteLine($"id: {plugin.ID}");
  Console.WriteLine($"served_version_id: {plugin.ServedVersionID}");
  ```

  ```go Go
  client := anthropic.NewClient()

  archive, err := os.Open("dist/sales-toolkit.zip")
  if err != nil {
  	log.Fatal(err)
  }
  defer archive.Close()

  plugin, err := client.Organization.Plugins.New(context.Background(), anthropic.OrganizationPluginNewParams{
  	Files:        []io.Reader{archive},
  	ReleaseNotes: anthropic.String("First release"),
  })
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", plugin.ID)
  fmt.Printf("served_version_id: %s\n", plugin.ServedVersionID)
  ```

  ```java Java
  import com.anthropic.core.MultipartField;
  import com.anthropic.models.organization.plugins.PluginCreateParams;

  void main() throws Exception {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      // Susun bagian `files[]` secara manual agar arsip dikirim beserta nama filenya,
      // yang diwajibkan oleh proses unggah.
      var archive = MultipartField.<InputStream>builder()
          .value(Files.newInputStream(Path.of("dist/sales-toolkit.zip")))
          .filename("sales-toolkit.zip")
          .contentType("application/octet-stream")
          .build();
      var params = PluginCreateParams.builder()
          .addFile(archive)
          .releaseNotes("First release")
          .build();
      var plugin = client.organization().plugins().create(params);

      IO.println("id: " + plugin.id());
      IO.println("served_version_id: " + plugin.servedVersionId());
  }
  ```

  ```php PHP
  use Anthropic\Core\FileParam;

  $client = new Client();

  $archive = fopen('dist/sales-toolkit.zip', 'r')
      ?: throw new \RuntimeException('Could not open dist/sales-toolkit.zip');

  $plugin = $client->organization->plugins->create(
      files: [
          FileParam::fromResource($archive),
      ],
      releaseNotes: 'First release',
  );

  echo "id: {$plugin->id}\n";
  echo "served_version_id: {$plugin->servedVersionID}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  plugin = client.organization.plugins.create(
    files: [Pathname("dist/sales-toolkit.zip")],
    release_notes: "First release"
  )

  puts "id: #{plugin.id}"
  puts "served_version_id: #{plugin.served_version_id}"
  ```

  ```rust Rust
  use anthropic::{Upload, types::organization::plugins::PluginCreateParams};

  let client = anthropic::Client::from_env()?;

  let archive = Upload::from_path("dist/sales-toolkit.zip").await?;
  let params = PluginCreateParams::new([archive]).release_notes("First release");
  let plugin = client.organization().plugins().create(params).await?;

  println!("id: {}", plugin.id);
  println!("served_version_id: {}", plugin.served_version_id);
  ```
</CodeGroup>

```json
{
  "type": "plugin",
  "id": "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
  "name": "sales-toolkit",
  "display_name": "Sales Toolkit",
  "description": "Account research and call prep for the sales team.",
  "served_version_id": "pluginver_01Km7tL4pR9xF5sU2zV3jP6q",
  "served_version_pinned": false,
  "latest_version_id": "pluginver_01Km7tL4pR9xF5sU2zV3jP6q",
  "manifest_version": "1.4.0",
  "owner": { "type": "organization" },
  "marketplace_id": "marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r",
  "created_by": { "type": "api_actor", "api_key_id": "apikey_01Nq9vN6rT2zH7uW4bX5mR8s" },
  "organization_installation_preference": "available",
  "organization_installation_preference_inherited": true,
  "content_scan": { "status": "processing", "assessment": null, "reason": null },
  "components": [
    {
      "type": "skill",
      "name": "account-research",
      "description": "Researches a customer account before a call."
    },
    { "type": "mcp_server", "name": "crm", "description": null }
  ],
  "reach": "remote",
  "created_at": "2026-09-01T17:04:11Z",
  "updated_at": "2026-09-01T17:04:11Z"
}
```

Untuk mengunggah file satu per satu, lampirkan setiap file dengan path-nya di dalam plugin. Nama file setiap bagian menentukan path tersebut. Manifest yang dikirim hanya dengan nama dasarnya (`plugin.json`) tidak akan ditemukan. Jika path file tidak dapat diatur, unggah plugin sebagai satu arsip sebagai gantinya. Unggah ke marketplace tertentu:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/plugins" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -F "files[]=@.claude-plugin/plugin.json;filename=.claude-plugin/plugin.json" \
    -F "files[]=@skills/account-research/SKILL.md;filename=skills/account-research/SKILL.md" \
    -F "marketplace_id=marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r"
  ```

  ```bash CLI
  # CLI mengirim setiap file hanya dengan nama dasarnya,
  # jadi unggah plugin sebagai satu arsip saja.
  ant organization:plugins create \
    --file dist/sales-toolkit.zip \
    --marketplace-id marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r
  ```

  ```python Python
  client = anthropic.Anthropic()

  # Tuple (filename, file) mempertahankan path setiap file di dalam plugin;
  # objek file biasa hanya akan dikirim dengan nama dasarnya.
  with (
      open(".claude-plugin/plugin.json", "rb") as manifest,
      open("skills/account-research/SKILL.md", "rb") as skill_md,
  ):
      plugin = client.organization.plugins.create(
          files=[
              (".claude-plugin/plugin.json", manifest),
              ("skills/account-research/SKILL.md", skill_md),
          ],
          marketplace_id="marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r",
      )

  print(f"id: {plugin.id}")
  print(f"served_version_id: {plugin.served_version_id}")
  ```

  ```typescript TypeScript
  import { toFile } from "@anthropic-ai/sdk";
  import fs from "node:fs";

  const client = new Anthropic();

  // Nama yang diteruskan ke toFile mempertahankan path setiap file di dalam plugin;
  // stream biasa hanya akan dikirim dengan nama dasarnya.
  const paths = [".claude-plugin/plugin.json", "skills/account-research/SKILL.md"];
  const plugin = await client.organization.plugins.create({
    files: await Promise.all(paths.map((path) => toFile(fs.createReadStream(path), path))),
    marketplace_id: "marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r"
  });

  console.log(`id: ${plugin.id}`);
  console.log(`served_version_id: ${plugin.served_version_id}`);
  ```

  ```csharp C#
  using Anthropic.Core;

  AnthropicClient client = new();

  // FileName mempertahankan path setiap file di dalam plugin; tanpanya, FileStream
  // hanya dikirim dengan nama dasarnya.
  var plugin = await client.Organization.Plugins.Create(
      new()
      {
          Files =
          [
              new BinaryContent
              {
                  Stream = File.OpenRead(".claude-plugin/plugin.json"),
                  FileName = ".claude-plugin/plugin.json",
              },
              new BinaryContent
              {
                  Stream = File.OpenRead("skills/account-research/SKILL.md"),
                  FileName = "skills/account-research/SKILL.md",
              },
          ],
          MarketplaceID = "marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r",
      }
  );

  Console.WriteLine($"id: {plugin.ID}");
  Console.WriteLine($"served_version_id: {plugin.ServedVersionID}");
  ```

  ```go Go
  client := anthropic.NewClient()

  manifest, err := os.Open(".claude-plugin/plugin.json")
  if err != nil {
  	log.Fatal(err)
  }
  defer manifest.Close()

  skillMd, err := os.Open("skills/account-research/SKILL.md")
  if err != nil {
  	log.Fatal(err)
  }
  defer skillMd.Close()

  // anthropic.File mempertahankan path setiap file di dalam plugin sebagai nama file bagian;
  // *os.File biasa akan dikirim dengan nama dasarnya sehingga manifest tidak akan ditemukan.
  plugin, err := client.Organization.Plugins.New(context.Background(), anthropic.OrganizationPluginNewParams{
  	Files: []io.Reader{
  		anthropic.File(manifest, ".claude-plugin/plugin.json", "application/json"),
  		anthropic.File(skillMd, "skills/account-research/SKILL.md", "text/markdown"),
  	},
  	MarketplaceID: anthropic.String("marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r"),
  })
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", plugin.ID)
  fmt.Printf("served_version_id: %s\n", plugin.ServedVersionID)
  ```

  ```java Java
  import com.anthropic.core.MultipartField;
  import com.anthropic.models.organization.plugins.PluginCreateParams;

  void main() throws Exception {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      // Nama file setiap bagian mempertahankan path file di dalam plugin.
      var manifest = MultipartField.<InputStream>builder()
          .value(Files.newInputStream(Path.of(".claude-plugin/plugin.json")))
          .filename(".claude-plugin/plugin.json")
          .build();
      var skillMd = MultipartField.<InputStream>builder()
          .value(Files.newInputStream(Path.of("skills/account-research/SKILL.md")))
          .filename("skills/account-research/SKILL.md")
          .build();
      var params = PluginCreateParams.builder()
          .addFile(manifest)
          .addFile(skillMd)
          .marketplaceId("marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r")
          .build();
      var plugin = client.organization().plugins().create(params);

      IO.println("id: " + plugin.id());
      IO.println("served_version_id: " + plugin.servedVersionId());
  }
  ```

  ```php PHP
  use Anthropic\Core\FileParam;

  $client = new Client();

  $manifest = fopen('.claude-plugin/plugin.json', 'r')
      ?: throw new \RuntimeException('Could not open .claude-plugin/plugin.json');
  $skillMd = fopen('skills/account-research/SKILL.md', 'r')
      ?: throw new \RuntimeException('Could not open skills/account-research/SKILL.md');

  $plugin = $client->organization->plugins->create(
      files: [
          FileParam::fromResource(
              $manifest,
              filename: '.claude-plugin/plugin.json',
          ),
          FileParam::fromResource(
              $skillMd,
              filename: 'skills/account-research/SKILL.md',
          ),
      ],
      marketplaceID: 'marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r',
  );

  echo "id: {$plugin->id}\n";
  echo "served_version_id: {$plugin->servedVersionID}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  # FilePart dengan filename: mempertahankan path setiap file di dalam plugin;
  # Pathname biasa hanya akan dikirim dengan nama dasarnya.
  plugin = client.organization.plugins.create(
    files: [
      Anthropic::FilePart.new(
        Pathname(".claude-plugin/plugin.json"),
        filename: ".claude-plugin/plugin.json"
      ),
      Anthropic::FilePart.new(
        Pathname("skills/account-research/SKILL.md"),
        filename: "skills/account-research/SKILL.md"
      )
    ],
    marketplace_id: "marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r"
  )

  puts "id: #{plugin.id}"
  puts "served_version_id: #{plugin.served_version_id}"
  ```

  ```rust Rust
  use anthropic::{Upload, types::organization::plugins::PluginCreateParams};

  let client = anthropic::Client::from_env()?;

  // filename() mempertahankan path setiap file di dalam plugin;
  // tanpanya, file hanya dikirim dengan nama dasarnya.
  let mut files = Vec::new();
  for path in [
      ".claude-plugin/plugin.json",
      "skills/account-research/SKILL.md",
  ] {
      files.push(Upload::from_path(path).await?.filename(path));
  }
  let params =
      PluginCreateParams::new(files).marketplace_id("marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r");
  let plugin = client.organization().plugins().create(params).await?;

  println!("id: {}", plugin.id);
  println!("served_version_id: {}", plugin.served_version_id);
  ```
</CodeGroup>

Selain `400` untuk unggahan yang melanggar [persyaratan unggahan](https://platform.claude.com/docs/id/manage-claude/plugins-api#upload-requirements) (`413` untuk body permintaan lebih dari 200 MB) dan respons bersama (`403` ketika `marketplace_id` adalah marketplace pribadi milik anggota; lihat [Respons error](https://platform.claude.com/docs/id/manage-claude/plugins-api#error-responses)), pembuatan dapat gagal dengan:

| Status | Penyebab | Yang harus dilakukan |
| ----- | ----- | ----- |
| 404 | `marketplace_id` bukan marketplace milik organisasi Anda. | Ambil ID dari [Mencantumkan marketplace](https://platform.claude.com/docs/id/manage-claude/plugins-api#list-marketplaces). |
| 400 | Marketplace disinkronkan dari Git, atau sudah berisi 1.000 plugin (lihat [Persyaratan unggahan](https://platform.claude.com/docs/id/manage-claude/plugins-api#upload-requirements)). | Unggah ke marketplace `manual` lain, atau ubah repositorinya. |
| 409 `plugin_name_taken` | Nama tersebut sudah dipakai di marketplace itu. | Jika percobaan Anda sebelumnya mungkin telah membuat plugin tersebut, ikuti terlebih dahulu [Mencari tahu apakah unggahan tersimpan](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#find-out-whether-an-upload-was-stored). Unggah versi ke `details.plugin_id` hanya jika itu memang plugin yang ingin Anda perbarui, karena mungkin orang lain yang membuatnya. Jika tidak, atau jika `details.plugin_id` tidak ada, unggah dengan nama lain (ubah `name` pada manifest). |
| 409 `skill_name_taken` | Plugin akan masuk ke marketplace library dan salah satu skill-nya memiliki nama yang sama dengan skill organisasi. | Ganti nama skill tersebut, atau hapus skill organisasi di claude.ai. |
| 409 (tanpa `error_code`) | Unggahan lain dengan nama yang sama ke marketplace yang sama sedang berlangsung, atau nama tersebut dipegang oleh plugin yang tidak dicantumkan oleh API ini. | Coba lagi dengan backoff. Jika `409` tetap muncul selama lebih dari beberapa menit, unggah dengan nama lain (ubah `name` pada manifest). |
| 503 `registration_pending` | Plugin telah dibuat tetapi pendaftarannya belum selesai. | Jangan kirim ulang. Unggah file yang sama sebagai versi dari `details.plugin_id` (lihat [Jika unggahan mengembalikan `registration_pending`](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#run-the-registration-again)). |
| `5xx` lainnya | Plugin mungkin telah dibuat. | Ikuti [Mencari tahu apakah unggahan tersimpan](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#find-out-whether-an-upload-was-stored). |

### Mendapatkan plugin

`GET /v1/organizations/plugins/{plugin_id}` mengembalikan satu plugin. Memerlukan scope `read:plugins`.

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/plugins/plugin_01Hq3vX8kZcN2mB7pR4tY9wL" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization:plugins retrieve --plugin-id plugin_01Hq3vX8kZcN2mB7pR4tY9wL
  ```

  ```python Python
  client = anthropic.Anthropic()

  plugin = client.organization.plugins.retrieve("plugin_01Hq3vX8kZcN2mB7pR4tY9wL")

  print(f"id: {plugin.id}")
  print(f"name: {plugin.name}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const plugin = await client.organization.plugins.retrieve("plugin_01Hq3vX8kZcN2mB7pR4tY9wL");

  console.log(`id: ${plugin.id}`);
  console.log(`name: ${plugin.name}`);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var plugin = await client.Organization.Plugins.Retrieve("plugin_01Hq3vX8kZcN2mB7pR4tY9wL");

  Console.WriteLine($"id: {plugin.ID}");
  Console.WriteLine($"name: {plugin.Name}");
  ```

  ```go Go
  client := anthropic.NewClient()

  plugin, err := client.Organization.Plugins.Get(
  	context.Background(),
  	"plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
  	anthropic.OrganizationPluginGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", plugin.ID)
  fmt.Printf("name: %s\n", plugin.Name)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var plugin = client.organization().plugins()
      .retrieve("plugin_01Hq3vX8kZcN2mB7pR4tY9wL");

  IO.println("id: " + plugin.id());
  IO.println("name: " + plugin.name());
  ```

  ```php PHP
  $client = new Client();

  $plugin = $client->organization->plugins->retrieve(
      pluginID: 'plugin_01Hq3vX8kZcN2mB7pR4tY9wL',
  );

  echo "id: {$plugin->id}\n";
  echo "name: {$plugin->name}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  plugin_id = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
  plugin = client.organization.plugins.retrieve(plugin_id)

  puts "id: #{plugin.id}"
  puts "name: #{plugin.name}"
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let plugin = client
      .organization()
      .plugins()
      .retrieve("plugin_01Hq3vX8kZcN2mB7pR4tY9wL")
      .await?;

  println!("id: {}", plugin.id);
  println!("name: {}", plugin.name);
  ```
</CodeGroup>

### Mengubah versi yang disajikan

`POST /v1/organizations/plugins/{plugin_id}` mengubah versi mana dari plugin milik organisasi yang disajikan kepada anggota. Berikan versi sebelumnya untuk rollback atau versi yang lebih baru untuk mempromosikan build yang disimpan tanpa disajikan. Satu-satunya field yang dapat diperbarui adalah `served_version_id`, dan field ini wajib. Perubahan sampai ke anggota sebelum respons dikembalikan dan tidak membuat versi. Ketika pemindaian konten aktif, versi tersebut harus versi yang dapat disajikan kepada anggota (lihat [Pemindaian konten](https://platform.claude.com/docs/id/manage-claude/plugins-api#content-scanning)). Mengembalikan plugin. Memerlukan scope `write:plugins`.

Setiap permintaan yang berhasil juga memiliki efek berikut:

* Permintaan ini menyematkan plugin ke versi tersebut, dan plugin yang tersemat tidak dapat dilepas sematannya, baik di sini maupun di claude.ai. Memberikan versi yang sudah disajikan akan menyematkan plugin yang tidak tersemat, sehingga unggahan berikutnya tidak lagi disajikan secara otomatis.
* Permintaan ini menetapkan sematan melalui API ini. Sejak saat itu, penyimpanan di claude.ai tidak mengubah versi yang disajikan hingga seseorang memilih versi di claude.ai atau hingga penerbitan ke dalam plugin berlaku (lihat [Sematan](https://platform.claude.com/docs/id/manage-claude/plugins-api#pins)). Plugin tetap tersemat dalam kedua kasus.
* Permintaan ini membatalkan penantian apa pun (lihat [Versi dan versi yang disajikan](https://platform.claude.com/docs/id/manage-claude/plugins-api#versions-and-the-served-version)). Versi yang sedang menunggu pemindaian kontennya tetap tersimpan. Versi tersebut hanya disajikan jika seseorang memilihnya.

Jika plugin sudah tersemat dan tidak ada versi yang menunggu, memberikan versi yang sudah disajikan tidak mengubah field apa pun dan tidak mencatat event apa pun. Permintaan tersebut tidak memeriksa pemindaian versi tersebut. Permintaan tersebut tetap menetapkan sematan melalui API ini, yang tidak ditunjukkan oleh field mana pun.

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/plugins/plugin_01Hq3vX8kZcN2mB7pR4tY9wL" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -d '{"served_version_id": "pluginver_01Jd5sK2nQ8wE4rT6yU1iO3p"}'
  ```

  ```bash CLI
  ant organization:plugins update \
    --plugin-id plugin_01Hq3vX8kZcN2mB7pR4tY9wL \
    --served-version-id pluginver_01Jd5sK2nQ8wE4rT6yU1iO3p
  ```

  ```python Python
  client = anthropic.Anthropic()

  plugin = client.organization.plugins.update(
      "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
      served_version_id="pluginver_01Jd5sK2nQ8wE4rT6yU1iO3p",
  )

  print(f"id: {plugin.id}")
  print(f"served_version_id: {plugin.served_version_id}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const plugin = await client.organization.plugins.update("plugin_01Hq3vX8kZcN2mB7pR4tY9wL", {
    served_version_id: "pluginver_01Jd5sK2nQ8wE4rT6yU1iO3p"
  });

  console.log(`id: ${plugin.id}`);
  console.log(`served_version_id: ${plugin.served_version_id}`);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var plugin = await client.Organization.Plugins.Update(
      "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
      new() { ServedVersionID = "pluginver_01Jd5sK2nQ8wE4rT6yU1iO3p" }
  );

  Console.WriteLine($"id: {plugin.ID}");
  Console.WriteLine($"served_version_id: {plugin.ServedVersionID}");
  ```

  ```go Go
  client := anthropic.NewClient()

  plugin, err := client.Organization.Plugins.Update(
  	context.Background(),
  	"plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
  	anthropic.OrganizationPluginUpdateParams{
  		ServedVersionID: "pluginver_01Jd5sK2nQ8wE4rT6yU1iO3p",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", plugin.ID)
  fmt.Printf("served_version_id: %s\n", plugin.ServedVersionID)
  ```

  ```java Java
  import com.anthropic.models.organization.plugins.PluginUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = PluginUpdateParams.builder()
          .servedVersionId("pluginver_01Jd5sK2nQ8wE4rT6yU1iO3p")
          .build();
      var plugin = client.organization().plugins()
          .update("plugin_01Hq3vX8kZcN2mB7pR4tY9wL", params);

      IO.println("id: " + plugin.id());
      IO.println("served_version_id: " + plugin.servedVersionId());
  }
  ```

  ```php PHP
  $client = new Client();

  $plugin = $client->organization->plugins->update(
      pluginID: 'plugin_01Hq3vX8kZcN2mB7pR4tY9wL',
      servedVersionID: 'pluginver_01Jd5sK2nQ8wE4rT6yU1iO3p',
  );

  echo "id: {$plugin->id}\n";
  echo "served_version_id: {$plugin->servedVersionID}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  plugin_id = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
  plugin = client.organization.plugins.update(
    plugin_id,
    served_version_id: "pluginver_01Jd5sK2nQ8wE4rT6yU1iO3p"
  )

  puts "id: #{plugin.id}"
  puts "served_version_id: #{plugin.served_version_id}"
  ```

  ```rust Rust
  use anthropic::types::organization::plugins::PluginUpdateParams;

  let client = anthropic::Client::from_env()?;

  let params = PluginUpdateParams::builder()
      .plugin_id("plugin_01Hq3vX8kZcN2mB7pR4tY9wL")
      .served_version_id("pluginver_01Jd5sK2nQ8wE4rT6yU1iO3p")
      .build();
  let plugin = client.organization().plugins().update(params).await?;

  println!("id: {}", plugin.id);
  println!("served_version_id: {}", plugin.served_version_id);
  ```
</CodeGroup>

```json
{
  "type": "plugin",
  "id": "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
  "name": "sales-toolkit",
  "display_name": "Sales Toolkit",
  "description": "Account research and call prep for the sales team.",
  "served_version_id": "pluginver_01Jd5sK2nQ8wE4rT6yU1iO3p",
  "served_version_pinned": true,
  "latest_version_id": "pluginver_01Jd5sK2nQ8wE4rT6yU1iO3p",
  "manifest_version": "1.5.0",
  "owner": { "type": "organization" },
  "marketplace_id": "marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r",
  "created_by": { "type": "api_actor", "api_key_id": "apikey_01Nq9vN6rT2zH7uW4bX5mR8s" },
  "organization_installation_preference": "available",
  "organization_installation_preference_inherited": true,
  "content_scan": { "status": "completed", "assessment": "pass", "reason": null },
  "components": [
    {
      "type": "skill",
      "name": "account-research",
      "description": "Researches a customer account before a call."
    },
    { "type": "mcp_server", "name": "crm", "description": null },
    {
      "type": "command",
      "name": "call-prep",
      "description": "Builds a one-page brief for an upcoming call."
    }
  ],
  "reach": "remote",
  "created_at": "2026-09-01T17:04:11Z",
  "updated_at": "2026-09-16T10:02:45Z"
}
```

Selain respons bersama (`403` untuk plugin milik anggota, serta `409 scan_pending` atau `400 scan_failed` untuk versi yang tidak boleh disajikan kepada anggota; lihat [Respons error](https://platform.claude.com/docs/id/manage-claude/plugins-api#error-responses)), permintaan dapat gagal dengan:

| Status | Penyebab | Yang harus dilakukan |
| ----- | ----- | ----- |
| 400 | Body tidak menyertakan `served_version_id`, atau body mengaturnya ke `null` atau berisi field lain; atau nilainya tidak memiliki prefiks `pluginver_`, atau nilainya adalah `latest`. | Kirim tepat `{"served_version_id": "pluginver_..."}`. |
| 404 | `served_version_id` bukan versi dari plugin ini. | Ambil ID dari [Mencantumkan versi plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#list-a-plugins-versions). |
| 409 (tanpa `error_code`) | Unggahan ke plugin ini atau perubahan versi yang disajikan lainnya masih berlangsung. | Coba lagi sebentar lagi. |
| 409 `skill_name_taken` | Plugin berada di marketplace library dan versi tersebut memiliki skill yang namanya kini dipakai oleh skill organisasi. | Pilih versi lain, unggah versi dengan skill yang telah diganti namanya, atau hapus skill organisasi di claude.ai. |
| `5xx` apa pun | `503` biasanya merupakan kegagalan sementara, seperti hasil pemindaian yang tidak tersedia (lihat [Pemindaian konten](https://platform.claude.com/docs/id/manage-claude/plugins-api#content-scanning)). Setelah `5xx` apa pun, versi yang disajikan mungkin telah berubah. | Coba lagi dengan backoff, hingga batas yang Anda tentukan sendiri. Permintaan ini aman untuk diulang. Sebelum berhenti, [dapatkan plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#get-a-plugin) dan baca `served_version_id`. Jika `503` tetap muncul, pilih versi lain atau hubungi dukungan. |

### Menghapus plugin

`DELETE /v1/organizations/plugins/{plugin_id}` menghapus plugin secara permanen beserta setiap versi yang dimilikinya, sama seperti penghapusan oleh administrator di claude.ai. Endpoint ini berfungsi untuk plugin apa pun di marketplace `manual`, termasuk plugin milik anggota, bahkan jika anggota tersebut telah keluar dari organisasi. Saat penghapusan selesai, plugin, versinya, dan file-filenya hilang dari setiap pembacaan, dan plugin tersebut tidak lagi disajikan kepada anggota. Pengaturan instalasi plugin milik organisasi ikut dihapus; pembagian plugin milik anggota ditarik, dan plugin tersebut juga hilang bagi pemiliknya. Plugin di marketplace yang disinkronkan dari Git mengembalikan `400`: hapus plugin tersebut dari repositori, atau hapus marketplace di claude.ai. Memerlukan scope `write:plugins`.

Penghapusan tidak dapat dibatalkan, dan Anda tidak dapat menghapus satu versi saja. Untuk menahan plugin milik organisasi secara reversibel, lakukan hal berikut:

1. Atur pengaturan instalasi tingkat organisasinya ke `not_available`. Plugin yang mewarisi default marketplace-nya akan mendapatkan pengaturannya sendiri. [Menghapus pengaturan tingkat organisasi tersebut](https://platform.claude.com/docs/id/manage-claude/plugins-api#remove-an-installation-setting) nantinya akan mengembalikan plugin ke default.
2. Hapus setiap pengaturan grup yang dicantumkan oleh `GET /v1/organizations/plugins/{plugin_id}/installation_settings`, atau atur ke `not_available`. Pengaturan grup menimpa nilai tingkat organisasi bagi anggotanya.

Kirim penulisan ini satu per satu, bukan secara paralel (lihat [Menetapkan pengaturan instalasi](https://platform.claude.com/docs/id/manage-claude/plugins-api#set-an-installation-setting)).

Langkah-langkah ini tidak menghentikan plugin yang sudah berada dalam Claude Tag Bundle agar tidak dimuat di sana. Lihat [Menghentikan plugin agar tidak dimuat](https://platform.claude.com/docs/id/manage-claude/claude-tag-bundle-plugins#stop-a-plugin-from-loading).

Plugin milik anggota tidak dapat ditahan melalui API ini kecuali dengan menghapusnya, dan hanya jika marketplace-nya adalah `manual`.

Inventaris mencakup apa yang dibuat anggota di claude.ai, dan penghapusan akan menghilangkannya bagi mereka secara permanen. Jadi, jangan menghapus plugin hanya karena pipeline Anda tidak membuatnya: anggota atau administrator mungkin telah menambahkannya. Sebelum skrip menghapus plugin sebagai milik pipeline Anda sendiri, periksa `created_by` plugin tersebut. Nilainya harus berupa `api_actor` dengan `api_key_id` dari salah satu kunci pipeline Anda. Dengan nilai lain apa pun, termasuk `null`, jangan berasumsi bahwa pipeline Anda yang membuat plugin tersebut. Penghapusan juga menghapus versi apa pun yang ditambahkan orang lain ke plugin tersebut. Lakukan pemeriksaan yang sama pada `created_by` setiap versi dan baca setiap halaman [Mencantumkan versi plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#list-a-plugins-versions). Jangan menghapus plugin secara otomatis jika ada versi yang tidak lolos pemeriksaan tersebut, termasuk versi yang `created_by`-nya bernilai `null`.

<CodeGroup>
  ```bash cURL
  curl -X DELETE "https://api.anthropic.com/v1/organizations/plugins/plugin_01Hq3vX8kZcN2mB7pR4tY9wL" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization:plugins delete --plugin-id plugin_01Hq3vX8kZcN2mB7pR4tY9wL
  ```

  ```python Python
  client = anthropic.Anthropic()

  deleted_plugin = client.organization.plugins.delete("plugin_01Hq3vX8kZcN2mB7pR4tY9wL")

  print(f"plugin_id: {deleted_plugin.plugin_id}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const deletedPlugin = await client.organization.plugins.delete(
    "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
  );

  console.log(`plugin_id: ${deletedPlugin.plugin_id}`);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var deletedPlugin = await client.Organization.Plugins.Delete(
      "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
  );

  Console.WriteLine($"plugin_id: {deletedPlugin.PluginID}");
  ```

  ```go Go
  client := anthropic.NewClient()

  deletedPlugin, err := client.Organization.Plugins.Delete(
  	context.Background(),
  	"plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("plugin_id: %s\n", deletedPlugin.PluginID)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var deletedPlugin = client.organization().plugins()
      .delete("plugin_01Hq3vX8kZcN2mB7pR4tY9wL");

  IO.println("plugin_id: " + deletedPlugin.pluginId());
  ```

  ```php PHP
  $client = new Client();

  $deletedPlugin = $client->organization->plugins->delete(
      pluginID: 'plugin_01Hq3vX8kZcN2mB7pR4tY9wL',
  );

  echo "plugin_id: {$deletedPlugin->pluginID}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  plugin_id = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
  deleted_plugin = client.organization.plugins.delete(plugin_id)

  puts "plugin_id: #{deleted_plugin.plugin_id}"
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let deleted_plugin = client
      .organization()
      .plugins()
      .delete("plugin_01Hq3vX8kZcN2mB7pR4tY9wL")
      .await?;

  println!("plugin_id: {}", deleted_plugin.plugin_id);
  ```
</CodeGroup>

```json
{
  "type": "plugin_deleted",
  "plugin_id": "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
  "id": "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
}
```

## Versi plugin

Versi plugin adalah snapshot yang tidak dapat diubah dari file-file plugin dari satu unggahan (respons [Membuat versi](https://platform.claude.com/docs/id/manage-claude/plugins-api#create-a-version) menampilkan objek lengkapnya). Field-fieldnya mencerminkan field versi yang disajikan milik plugin (`display_name`, `description`, `manifest_version`, `content_scan`, `components`, `reach`) untuk versi ini, ditambah `release_notes` (sebagaimana diberikan bersama unggahan dan ditampilkan di riwayat versi claude.ai) dan `created_by` (siapa yang mengunggahnya).

`{version}` yang tidak memiliki prefiks `pluginver_` mengembalikan `400` (kecuali literal `latest` jika disebutkan). Nilai yang memiliki prefiks tersebut tetapi tidak mengidentifikasi versi dari plugin itu mengembalikan `404`.

### Mencantumkan versi plugin

`GET /v1/organizations/plugins/{plugin_id}/versions` mencantumkan versi-versi plugin, diurutkan berdasarkan `created_at` secara menurun; item pertama adalah versi yang diidentifikasi oleh `latest_version_id`. `limit` bernilai 1 hingga 1.000. Memerlukan scope `read:plugins`.

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/plugins/plugin_01Hq3vX8kZcN2mB7pR4tY9wL/versions?limit=50" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization:plugins:versions list \
    --plugin-id plugin_01Hq3vX8kZcN2mB7pR4tY9wL \
    --limit 50
  ```

  ```python Python
  client = anthropic.Anthropic()

  versions = client.organization.plugins.versions.list(
      "plugin_01Hq3vX8kZcN2mB7pR4tY9wL", limit=50
  )

  # Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  for version in versions:
      print(f"{version.id}: {version.manifest_version}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const versions = await client.organization.plugins.versions.list(
    "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
    { limit: 50 }
  );

  for await (const version of versions) {
    console.log(`${version.id}: ${version.manifest_version}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Organization.Plugins.Versions.List(
      "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
      new() { Limit = 50 }
  );

  await foreach (var version in page.Paginate())
  {
      Console.WriteLine($"{version.ID}: {version.ManifestVersion}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  versions := client.Organization.Plugins.Versions.ListAutoPaging(
  	context.Background(),
  	"plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
  	anthropic.OrganizationPluginVersionListParams{
  		Limit: anthropic.Int(50),
  	},
  )

  for versions.Next() {
  	version := versions.Current()
  	fmt.Printf("%s: %s\n", version.ID, version.ManifestVersion)
  }
  if err := versions.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.organization.plugins.versions.VersionListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = VersionListParams.builder()
          .limit(50)
          .build();
      var versions = client.organization().plugins().versions()
          .list("plugin_01Hq3vX8kZcN2mB7pR4tY9wL", params);

      for (var version : versions.autoPager()) {
          IO.println(version.id() + ": " + version.manifestVersion().orElse(null));
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $versions = $client->organization->plugins->versions->list(
      pluginID: 'plugin_01Hq3vX8kZcN2mB7pR4tY9wL',
      limit: 50,
  );

  // Hanya halaman ini; untuk halaman berikutnya, panggil list() lagi dengan page: $versions->nextPage.
  foreach ($versions->getItems() as $version) {
      echo "{$version->id}: {$version->manifestVersion}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  plugin_id = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
  page = client.organization.plugins.versions.list(plugin_id, limit: 50)

  page.auto_paging_each do |version|
    puts "#{version.id}: #{version.manifest_version}"
  end
  ```

  ```rust Rust
  use anthropic::types::organization::plugins::versions::VersionListParams;

  let client = anthropic::Client::from_env()?;

  let params = VersionListParams::new("plugin_01Hq3vX8kZcN2mB7pR4tY9wL").limit(50);
  let mut versions = client
      .organization()
      .plugins()
      .versions()
      .list(params)
      .auto_pager();

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  while let Some(version) = versions.try_next().await? {
      println!("{}: {:?}", version.id, version.manifest_version);
  }
  ```
</CodeGroup>

### Membuat versi

`POST /v1/organizations/plugins/{plugin_id}/versions` menambahkan versi ke plugin milik organisasi di marketplace `manual`. Mengembalikan versi. Memerlukan scope `write:plugins`.

Body memiliki field `files[]` dan `release_notes` yang sama seperti [Membuat plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#create-a-plugin), dengan [persyaratan unggahan](https://platform.claude.com/docs/id/manage-claude/plugins-api#upload-requirements) yang sama. `name` pada manifest juga harus sama dengan `name` plugin.

Apakah versi baru disajikan bergantung pada sematan:

* **Plugin tidak disematkan:** Versi baru biasanya disajikan segera setelah disimpan. Saat pemindaian konten aktif, anggota dapat kehilangan plugin (lihat [Pemindaian konten](https://platform.claude.com/docs/id/manage-claude/plugins-api#content-scanning)).
* **Plugin disematkan:** Versi tersebut disimpan tetapi tidak disajikan sampai seseorang memilihnya (lihat [Mengubah versi yang disajikan](https://platform.claude.com/docs/id/manage-claude/plugins-api#change-the-served-version)).

Sebelum Anda mengunggah, catat `latest_version_id` plugin. Anda memerlukannya untuk mengetahui apakah unggahan yang gagal telah disimpan (lihat [Jika unggahan gagal](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#retrying-uploads)).

Unggah arsip sebagai versi baru:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/plugins/plugin_01Hq3vX8kZcN2mB7pR4tY9wL/versions" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -F "files[]=@dist/sales-toolkit.zip" \
    -F "release_notes=Adds the call-prep command."
  ```

  ```bash CLI
  ant organization:plugins:versions create \
    --plugin-id plugin_01Hq3vX8kZcN2mB7pR4tY9wL \
    --file dist/sales-toolkit.zip \
    --release-notes "Adds the call-prep command."
  ```

  ```python Python
  client = anthropic.Anthropic()

  with open("dist/sales-toolkit.zip", "rb") as archive:
      version = client.organization.plugins.versions.create(
          "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
          files=[archive],
          release_notes="Adds the call-prep command.",
      )

  print(f"id: {version.id}")
  print(f"manifest_version: {version.manifest_version}")
  ```

  ```typescript TypeScript
  import fs from "node:fs";

  const client = new Anthropic();

  const version = await client.organization.plugins.versions.create(
    "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
    {
      files: [fs.createReadStream("dist/sales-toolkit.zip")],
      release_notes: "Adds the call-prep command."
    }
  );

  console.log(`id: ${version.id}`);
  console.log(`manifest_version: ${version.manifest_version}`);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var version = await client.Organization.Plugins.Versions.Create(
      "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
      new()
      {
          Files = [File.OpenRead("dist/sales-toolkit.zip")],
          ReleaseNotes = "Adds the call-prep command.",
      }
  );

  Console.WriteLine($"id: {version.ID}");
  Console.WriteLine($"manifest_version: {version.ManifestVersion}");
  ```

  ```go Go
  client := anthropic.NewClient()

  archive, err := os.Open("dist/sales-toolkit.zip")
  if err != nil {
  	log.Fatal(err)
  }
  defer archive.Close()

  version, err := client.Organization.Plugins.Versions.New(
  	context.Background(),
  	"plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
  	anthropic.OrganizationPluginVersionNewParams{
  		Files:        []io.Reader{archive},
  		ReleaseNotes: anthropic.String("Adds the call-prep command."),
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", version.ID)
  fmt.Printf("manifest_version: %s\n", version.ManifestVersion)
  ```

  ```java Java
  import com.anthropic.core.MultipartField;
  import com.anthropic.models.organization.plugins.versions.VersionCreateParams;

  void main() throws Exception {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      // Susun bagian `files[]` secara manual agar arsip dikirim beserta nama filenya,
      // yang diwajibkan oleh proses unggah.
      var archive = MultipartField.<InputStream>builder()
          .value(Files.newInputStream(Path.of("dist/sales-toolkit.zip")))
          .filename("sales-toolkit.zip")
          .contentType("application/octet-stream")
          .build();
      var params = VersionCreateParams.builder()
          .addFile(archive)
          .releaseNotes("Adds the call-prep command.")
          .build();
      var version = client.organization().plugins().versions()
          .create("plugin_01Hq3vX8kZcN2mB7pR4tY9wL", params);

      IO.println("id: " + version.id());
      IO.println("manifest_version: " + version.manifestVersion().orElse(null));
  }
  ```

  ```php PHP
  use Anthropic\Core\FileParam;

  $client = new Client();

  $archive = fopen('dist/sales-toolkit.zip', 'r')
      ?: throw new \RuntimeException('Could not open dist/sales-toolkit.zip');

  $version = $client->organization->plugins->versions->create(
      pluginID: 'plugin_01Hq3vX8kZcN2mB7pR4tY9wL',
      files: [
          FileParam::fromResource($archive),
      ],
      releaseNotes: 'Adds the call-prep command.',
  );

  echo "id: {$version->id}\n";
  echo "manifest_version: {$version->manifestVersion}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  plugin_id = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
  version = client.organization.plugins.versions.create(
    plugin_id,
    files: [Pathname("dist/sales-toolkit.zip")],
    release_notes: "Adds the call-prep command."
  )

  puts "id: #{version.id}"
  puts "manifest_version: #{version.manifest_version}"
  ```

  ```rust Rust
  use anthropic::{Upload, types::organization::plugins::versions::VersionCreateParams};

  let client = anthropic::Client::from_env()?;

  let archive = Upload::from_path("dist/sales-toolkit.zip").await?;
  let params = VersionCreateParams::builder()
      .plugin_id("plugin_01Hq3vX8kZcN2mB7pR4tY9wL")
      .files([archive])
      .release_notes("Adds the call-prep command.")
      .build();
  let version = client
      .organization()
      .plugins()
      .versions()
      .create(params)
      .await?;

  println!("id: {}", version.id);
  println!("manifest_version: {:?}", version.manifest_version);
  ```
</CodeGroup>

```json
{
  "type": "plugin_version",
  "id": "pluginver_01Jd5sK2nQ8wE4rT6yU1iO3p",
  "plugin_id": "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
  "display_name": "Sales Toolkit",
  "description": "Account research and call prep for the sales team.",
  "manifest_version": "1.5.0",
  "release_notes": "Adds the call-prep command.",
  "created_by": { "type": "api_actor", "api_key_id": "apikey_01Nq9vN6rT2zH7uW4bX5mR8s" },
  "content_scan": { "status": "processing", "assessment": null, "reason": null },
  "components": [
    {
      "type": "skill",
      "name": "account-research",
      "description": "Researches a customer account before a call."
    },
    { "type": "mcp_server", "name": "crm", "description": null },
    {
      "type": "command",
      "name": "call-prep",
      "description": "Builds a one-page brief for an upcoming call."
    }
  ],
  "reach": "remote",
  "created_at": "2026-09-15T14:12:30Z"
}
```

Untuk mengetahui apakah versi Anda disajikan, baca plugin dan bandingkan `served_version_id`-nya dengan `id` pada respons ini. Dalam kasus yang jarang, unggahan ke plugin yang tidak disematkan disimpan tanpa disajikan. Hal ini dapat terjadi selama versi yang disimpan di claude.ai menunggu pemindaiannya. Anda kemudian dapat [mengatur `served_version_id`](https://platform.claude.com/docs/id/manage-claude/plugins-api#change-the-served-version) ke versi tersebut, yang juga menyematkan plugin.

Selain `400` untuk unggahan yang melanggar [persyaratan unggahan](https://platform.claude.com/docs/id/manage-claude/plugins-api#upload-requirements) (`413` untuk body permintaan lebih dari 200 MB) dan respons bersama (`403` untuk plugin milik anggota; lihat [Respons error](https://platform.claude.com/docs/id/manage-claude/plugins-api#error-responses)), permintaan dapat gagal dengan:

| Status | Penyebab | Yang harus dilakukan |
| ----- | ----- | ----- |
| 400 | Plugin berada di marketplace yang disinkronkan dari Git, atau nama yang diunggah berbeda dari nama plugin. | Ubah repositorinya, atau perbaiki `name` pada manifest. |
| 409 (tanpa `error_code`) | Unggahan lain ke plugin ini, atau perubahan versi yang disajikan, masih berlangsung. | Coba lagi sebentar lagi. |
| 409 `skill_name_taken` | Plugin berada di marketplace library dan versi tersebut menambahkan skill dengan nama yang sama dengan skill organisasi. | Ganti nama skill tersebut, atau hapus skill organisasi di claude.ai. |
| 503 `registration_pending` | Versi telah disimpan tetapi pendaftarannya belum selesai. | Ikuti [Jika unggahan mengembalikan `registration_pending`](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#run-the-registration-again). |
| `5xx` lainnya | Versi mungkin telah disimpan. | Ikuti [Mencari tahu apakah unggahan tersimpan](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#find-out-whether-an-upload-was-stored). |

### Mendapatkan versi

`GET /v1/organizations/plugins/{plugin_id}/versions/{version}` mengembalikan satu versi. `{version}` adalah ID versi, atau `latest` untuk versi yang diidentifikasi oleh `latest_version_id` pada saat permintaan. Memerlukan scope `read:plugins`.

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/plugins/plugin_01Hq3vX8kZcN2mB7pR4tY9wL/versions/latest" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization:plugins:versions retrieve \
    --plugin-id plugin_01Hq3vX8kZcN2mB7pR4tY9wL \
    --version latest
  ```

  ```python Python
  client = anthropic.Anthropic()

  version = client.organization.plugins.versions.retrieve(
      "latest",
      plugin_id="plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
  )

  print(f"id: {version.id}")
  print(f"manifest_version: {version.manifest_version}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const version = await client.organization.plugins.versions.retrieve("latest", {
    plugin_id: "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
  });

  console.log(`id: ${version.id}`);
  console.log(`manifest_version: ${version.manifest_version}`);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var version = await client.Organization.Plugins.Versions.Retrieve(
      "latest",
      new() { PluginID = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL" }
  );

  Console.WriteLine($"id: {version.ID}");
  Console.WriteLine($"manifest_version: {version.ManifestVersion}");
  ```

  ```go Go
  client := anthropic.NewClient()

  version, err := client.Organization.Plugins.Versions.Get(
  	context.Background(),
  	"latest",
  	anthropic.OrganizationPluginVersionGetParams{
  		PluginID: "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", version.ID)
  fmt.Printf("manifest_version: %s\n", version.ManifestVersion)
  ```

  ```java Java
  import com.anthropic.models.organization.plugins.versions.VersionRetrieveParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = VersionRetrieveParams.builder()
          .pluginId("plugin_01Hq3vX8kZcN2mB7pR4tY9wL")
          .build();
      var version = client.organization().plugins().versions()
          .retrieve("latest", params);

      IO.println("id: " + version.id());
      IO.println("manifest_version: " + version.manifestVersion().orElse(null));
  }
  ```

  ```php PHP
  $client = new Client();

  $version = $client->organization->plugins->versions->retrieve(
      version: 'latest',
      pluginID: 'plugin_01Hq3vX8kZcN2mB7pR4tY9wL',
  );

  echo "id: {$version->id}\n";
  echo "manifest_version: {$version->manifestVersion}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  plugin_id = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
  version = client.organization.plugins.versions.retrieve("latest", plugin_id: plugin_id)

  puts "id: #{version.id}"
  puts "manifest_version: #{version.manifest_version}"
  ```

  ```rust Rust
  use anthropic::types::organization::plugins::versions::VersionRetrieveParams;

  let client = anthropic::Client::from_env()?;

  let params = VersionRetrieveParams::builder()
      .plugin_id("plugin_01Hq3vX8kZcN2mB7pR4tY9wL")
      .version("latest")
      .build();
  let version = client
      .organization()
      .plugins()
      .versions()
      .retrieve(params)
      .await?;

  println!("id: {}", version.id);
  println!("manifest_version: {:?}", version.manifest_version);
  ```
</CodeGroup>

### Mengunduh file versi

`GET /v1/organizations/plugins/{plugin_id}/versions/{version}/content` mengunduh file-file sebuah versi sebagai arsip `.zip` yang tersimpan (`Content-Type: application/zip`). Memerlukan scope `read:plugins`.

`{version}` harus berupa ID versi, bukan `latest`. Baca `served_version_id` atau `latest_version_id` plugin terlebih dahulu. Anda juga dapat memperoleh ID versi yang dirujuk oleh `latest` dengan `GET /v1/organizations/plugins/{plugin_id}/versions/latest`.

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/plugins/plugin_01Hq3vX8kZcN2mB7pR4tY9wL/versions/pluginver_01Km7tL4pR9xF5sU2zV3jP6q/content" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -o plugin_01Hq3vX8kZcN2mB7pR4tY9wL_pluginver_01Km7tL4pR9xF5sU2zV3jP6q.zip
  ```

  ```bash CLI
  ant organization:plugins:versions download \
    --plugin-id plugin_01Hq3vX8kZcN2mB7pR4tY9wL \
    --version pluginver_01Km7tL4pR9xF5sU2zV3jP6q \
    --output plugin_01Hq3vX8kZcN2mB7pR4tY9wL_pluginver_01Km7tL4pR9xF5sU2zV3jP6q.zip
  ```

  ```python Python
  client = anthropic.Anthropic()

  plugin_id = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
  version_id = "pluginver_01Km7tL4pR9xF5sU2zV3jP6q"

  with client.organization.plugins.versions.with_streaming_response.download(
      version_id,
      plugin_id=plugin_id,
  ) as response:
      response.stream_to_file(f"{plugin_id}_{version_id}.zip")
  ```

  ```typescript TypeScript
  import { writeFile } from "node:fs/promises";

  const client = new Anthropic();

  const pluginId = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL";
  const versionId = "pluginver_01Km7tL4pR9xF5sU2zV3jP6q";

  const response = await client.organization.plugins.versions.download(versionId, {
    plugin_id: pluginId
  });
  if (!response.body) {
    throw new Error("The download returned no body");
  }

  await writeFile(`${pluginId}_${versionId}.zip`, response.body);
  ```

  ```csharp C#
  AnthropicClient client = new();

  using var response = await client.Organization.Plugins.Versions.Download(
      "pluginver_01Km7tL4pR9xF5sU2zV3jP6q",
      new() { PluginID = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL" }
  );

  using var content = await response.ReadAsStream();
  using var file = File.Create(
      "plugin_01Hq3vX8kZcN2mB7pR4tY9wL_pluginver_01Km7tL4pR9xF5sU2zV3jP6q.zip"
  );
  await content.CopyToAsync(file);
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Organization.Plugins.Versions.Download(
  	context.Background(),
  	"pluginver_01Km7tL4pR9xF5sU2zV3jP6q",
  	anthropic.OrganizationPluginVersionDownloadParams{
  		PluginID: "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }
  defer response.Body.Close()

  out, err := os.Create("plugin_01Hq3vX8kZcN2mB7pR4tY9wL_pluginver_01Km7tL4pR9xF5sU2zV3jP6q.zip")
  if err != nil {
  	log.Fatal(err)
  }
  defer out.Close()

  if _, err := io.Copy(out, response.Body); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.core.http.HttpResponse;
  import com.anthropic.models.organization.plugins.versions.VersionDownloadParams;

  void main() throws Exception {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = VersionDownloadParams.builder()
          .pluginId("plugin_01Hq3vX8kZcN2mB7pR4tY9wL")
          .build();
      try (HttpResponse response = client.organization().plugins().versions()
              .download("pluginver_01Km7tL4pR9xF5sU2zV3jP6q", params)) {
          Files.copy(
              response.body(),
              Path.of("plugin_01Hq3vX8kZcN2mB7pR4tY9wL_pluginver_01Km7tL4pR9xF5sU2zV3jP6q.zip"),
              StandardCopyOption.REPLACE_EXISTING);
      }
  }
  ```

  ```php PHP
  $client = new Client();

  // download() akan mengembalikan seluruh arsip sebagai satu string, jadi ambil
  // respons mentahnya dan salin body-nya ke disk secara bertahap per chunk.
  $response = $client->organization->plugins->versions->raw->download(
      version: 'pluginver_01Km7tL4pR9xF5sU2zV3jP6q',
      params: ['pluginID' => 'plugin_01Hq3vX8kZcN2mB7pR4tY9wL'],
  );

  $archive = $response->getBody();
  $file = fopen('plugin_01Hq3vX8kZcN2mB7pR4tY9wL_pluginver_01Km7tL4pR9xF5sU2zV3jP6q.zip', 'wb')
      ?: throw new \RuntimeException('Could not open the output file');
  while (!$archive->eof()) {
      fwrite($file, $archive->read(1024 * 1024));
  }
  fclose($file);
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  plugin_id = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
  version_id = "pluginver_01Km7tL4pR9xF5sU2zV3jP6q"
  archive = client.organization.plugins.versions.download(version_id, plugin_id: plugin_id)

  # SDK mengembalikan arsip yang sudah dibaca ke dalam memori, sebagai StringIO.
  File.binwrite("#{plugin_id}_#{version_id}.zip", archive.string)
  ```

  ```rust Rust
  use anthropic::types::organization::plugins::versions::VersionDownloadParams;

  let client = anthropic::Client::from_env()?;

  let plugin_id = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL";
  let version_id = "pluginver_01Km7tL4pR9xF5sU2zV3jP6q";
  let params = VersionDownloadParams::builder()
      .plugin_id(plugin_id)
      .version(version_id)
      .build();
  let archive = client
      .organization()
      .plugins()
      .versions()
      .download(params)
      .await?;

  let path = format!("{plugin_id}_{version_id}.zip");
  archive.save_to(path).await?;
  ```
</CodeGroup>

Arsip dikembalikan apa pun hasil pemindaian kontennya, sehingga Anda dapat memeriksa versi yang ditahan dari anggota. Arsip disajikan persis seperti yang tersimpan. Untuk plugin milik organisasi di marketplace `manual`, Anda dapat mengunggahnya tanpa perubahan sebagai versi baru, asalkan memenuhi persyaratan unggahan saat ini.

Ikuti praktik berikut saat Anda mengunduh arsip:

* **Beri nama setiap file berdasarkan plugin dan ID versi.** Nama file `Content-Disposition` diturunkan dari nama plugin dan tidak unik.
* **Periksa bahwa arsip dapat dibuka.** Unduhan yang tidak lengkap tetap dapat memiliki status `200`, dan respons tidak menyatakan ukuran arsip.
* **Unduh setiap versi hanya sekali.** File suatu versi tidak pernah berubah, dan setiap unduhan dihitung terhadap [batas permintaan baca](https://platform.claude.com/docs/id/manage-claude/plugins-api#rate-limiting). Untuk menemukan versi yang belum Anda miliki, [cantumkan versi plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#list-a-plugins-versions) setiap kali `served_version_id` atau `latest_version_id`-nya baru bagi Anda.

[Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) Compliance API dapat mencatat unduhan arsip plugin **milik anggota** melalui API ini sebagai event `claude_plugin_archive_accessed`. Event tersebut mengidentifikasi kunci (sebagai `api_actor`), plugin dan marketplace-nya, versi, serta anggota pemilik berdasarkan ID; event ini tidak memuat nama. Setiap unduhan berulang dapat menambahkan event lain. API ini mengembalikan file meskipun feed tidak mencatat apa pun, jadi jangan perlakukan feed sebagai daftar lengkap unduhan. Feed tidak mencatat unduhan arsip plugin milik organisasi.

## Pengaturan instalasi plugin

Endpoint ini berlaku untuk plugin milik organisasi. Endpoint ini mengembalikan `404` untuk plugin milik anggota, yang memiliki share sebagai gantinya (lihat [Pembagian plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#plugin-shares)). `{target}` adalah literal `organization` untuk pengaturan seluruh organisasi plugin, atau ID `rbac_group_` sebuah grup untuk pengaturan grup tersebut; nilai lain apa pun mengembalikan `400`. ID grup berasal dari `GET /v1/organizations/rbac_groups` (scope `read:rbac_groups`; lihat [Grup di Manajemen pengguna](https://platform.claude.com/docs/id/manage-claude/user-management#groups)). Sebuah pengaturan tidak memiliki `id` sendiri: pengaturan dialamatkan melalui `(plugin_id, target)`, dan tidak ada aktor yang tercatat padanya (aktor tercatat pada event aktivitas `plugin_installation_preference_updated`-nya).

### Mencantumkan pengaturan instalasi plugin

`GET /v1/organizations/plugins/{plugin_id}/installation_settings` mencantumkan pengaturan yang dimiliki plugin milik organisasi, diurutkan berdasarkan `created_at` secara menurun: pengaturan tingkat organisasinya sendiri (tidak ada selama plugin mewarisi default marketplace-nya) dan pengaturan setiap grup. Filter berdasarkan `target_type` (`organization` atau `rbac_group`). Memerlukan scope `read:plugins`.

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/plugins/plugin_01Hq3vX8kZcN2mB7pR4tY9wL/installation_settings" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization:plugins:installation-settings list \
    --plugin-id plugin_01Hq3vX8kZcN2mB7pR4tY9wL
  ```

  ```python Python
  client = anthropic.Anthropic()

  settings = client.organization.plugins.installation_settings.list(
      "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
  )

  # Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  for setting in settings:
      print(f"{setting.plugin_id}: {setting.installation_preference}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const settings = await client.organization.plugins.installationSettings.list(
    "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
  );

  for await (const setting of settings) {
    console.log(`${setting.plugin_id}: ${setting.installation_preference}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Organization.Plugins.InstallationSettings.List(
      "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
  );

  await foreach (var setting in page.Paginate())
  {
      Console.WriteLine($"{setting.PluginID}: {setting.InstallationPreference.Raw()}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  settings := client.Organization.Plugins.InstallationSettings.ListAutoPaging(
  	context.Background(),
  	"plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
  	anthropic.OrganizationPluginInstallationSettingListParams{},
  )

  for settings.Next() {
  	setting := settings.Current()
  	fmt.Printf("%s: %s\n", setting.PluginID, setting.InstallationPreference)
  }
  if err := settings.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var settings = client.organization().plugins().installationSettings()
      .list("plugin_01Hq3vX8kZcN2mB7pR4tY9wL");

  for (var setting : settings.autoPager()) {
      IO.println(setting.pluginId() + ": " + setting.installationPreference().asString());
  }
  ```

  ```php PHP
  $client = new Client();

  $settings = $client->organization->plugins->installationSettings->list(
      pluginID: 'plugin_01Hq3vX8kZcN2mB7pR4tY9wL',
  );

  // Hanya halaman ini; untuk halaman berikutnya, panggil list() lagi dengan page: $settings->nextPage.
  foreach ($settings->getItems() as $setting) {
      echo "{$setting->pluginID}: {$setting->installationPreference}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  plugin_id = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
  page = client.organization.plugins.installation_settings.list(plugin_id)

  page.auto_paging_each do |setting|
    puts "#{setting.plugin_id}: #{setting.installation_preference}"
  end
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let mut settings = client
      .organization()
      .plugins()
      .installation_settings()
      .list("plugin_01Hq3vX8kZcN2mB7pR4tY9wL")
      .auto_pager();

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  while let Some(setting) = settings.try_next().await? {
      println!("{}: {}", setting.plugin_id, setting.installation_preference);
  }
  ```
</CodeGroup>

### Menetapkan pengaturan instalasi

`POST /v1/organizations/plugins/{plugin_id}/installation_settings/{target}` mengatur pengaturan instalasi satu target untuk plugin milik organisasi, dengan membuatnya atau mengubah nilai yang sudah dimilikinya. Satu-satunya field body adalah `installation_preference` (java, php: `installationPreference`; csharp, go: `InstallationPreference`) (`required`, `auto_install`, `available`, atau `not_available`), dan field ini wajib. Mengatur nilai yang sudah dimiliki target tidak mengubah apa pun. Mengatur target `organization` menghentikan plugin mewarisi default marketplace-nya, bahkan ketika nilainya sama dengan default. `organization_installation_preference_inherited` (java, php: `organizationInstallationPreferenceInherited`; csharp, go: `OrganizationInstallationPreferenceInherited`) menjadi `false`, dan plugin tidak lagi mengikuti perubahan default marketplace berikutnya. Untuk mengembalikan plugin ke default marketplace-nya, [hapus pengaturan tingkat organisasi](https://platform.claude.com/docs/id/manage-claude/plugins-api#remove-an-installation-setting); pengaturan grup tidak terpengaruh. Target grup harus berupa grup yang dapat dilihat organisasi Anda di `GET /v1/organizations/rbac_groups`, atau permintaan mengembalikan `404`. Perubahan tidak mengubah `updated_at` plugin; perubahan dicatat di Activity Feed. Mengembalikan pengaturan. Memerlukan scope `write:plugins`.

Kirim penulisan pengaturan instalasi untuk suatu plugin satu per satu. Jika beberapa penulisan untuk plugin yang sama tiba bersamaan, server menanganinya satu per satu dan dapat menjawab sebagian di antaranya dengan `503` alih-alih menerapkannya. `503` tersebut menyertakan `x-should-retry: true`, dan penulisan tersebut aman untuk diulang: tunggu satu atau dua detik, lalu kirim lagi.

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/plugins/plugin_01Hq3vX8kZcN2mB7pR4tY9wL/installation_settings/rbac_group_01F3xQqQzXyWvUtSrQpOnMlK" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -d '{"installation_preference": "available"}'
  ```

  ```bash CLI
  ant organization:plugins:installation-settings update \
    --plugin-id plugin_01Hq3vX8kZcN2mB7pR4tY9wL \
    --target rbac_group_01F3xQqQzXyWvUtSrQpOnMlK \
    --installation-preference available
  ```

  ```python Python
  client = anthropic.Anthropic()

  setting = client.organization.plugins.installation_settings.update(
      "rbac_group_01F3xQqQzXyWvUtSrQpOnMlK",
      plugin_id="plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
      installation_preference="available",
  )

  print(f"plugin_id: {setting.plugin_id}")
  print(f"installation_preference: {setting.installation_preference}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const setting = await client.organization.plugins.installationSettings.update(
    "rbac_group_01F3xQqQzXyWvUtSrQpOnMlK",
    {
      plugin_id: "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
      installation_preference: "available"
    }
  );

  console.log(`plugin_id: ${setting.plugin_id}`);
  console.log(`installation_preference: ${setting.installation_preference}`);
  ```

  ```csharp C#
  using Anthropic.Models.Organization.Plugins;

  AnthropicClient client = new();

  var setting = await client.Organization.Plugins.InstallationSettings.Update(
      "rbac_group_01F3xQqQzXyWvUtSrQpOnMlK",
      new()
      {
          PluginID = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
          InstallationPreference = PluginInstallationPreference.Available,
      }
  );

  Console.WriteLine($"plugin_id: {setting.PluginID}");
  Console.WriteLine($"installation_preference: {setting.InstallationPreference.Raw()}");
  ```

  ```go Go
  client := anthropic.NewClient()

  setting, err := client.Organization.Plugins.InstallationSettings.Update(
  	context.Background(),
  	"rbac_group_01F3xQqQzXyWvUtSrQpOnMlK",
  	anthropic.OrganizationPluginInstallationSettingUpdateParams{
  		PluginID:               "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
  		InstallationPreference: anthropic.PluginInstallationPreferenceAvailable,
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("plugin_id: %s\n", setting.PluginID)
  fmt.Printf("installation_preference: %s\n", setting.InstallationPreference)
  ```

  ```java Java
  import com.anthropic.models.organization.plugins.PluginInstallationPreference;
  import com.anthropic.models.organization.plugins.installationsettings.InstallationSettingUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = InstallationSettingUpdateParams.builder()
          .pluginId("plugin_01Hq3vX8kZcN2mB7pR4tY9wL")
          .installationPreference(PluginInstallationPreference.AVAILABLE)
          .build();
      var setting = client.organization().plugins().installationSettings()
          .update("rbac_group_01F3xQqQzXyWvUtSrQpOnMlK", params);

      IO.println("plugin_id: " + setting.pluginId());
      IO.println("installation_preference: " + setting.installationPreference().asString());
  }
  ```

  ```php PHP
  use Anthropic\Organization\Plugins\PluginInstallationPreference;
  // ...

  $client = new Client();

  $setting = $client->organization->plugins->installationSettings->update(
      target: 'rbac_group_01F3xQqQzXyWvUtSrQpOnMlK',
      pluginID: 'plugin_01Hq3vX8kZcN2mB7pR4tY9wL',
      installationPreference: PluginInstallationPreference::AVAILABLE,
  );

  echo "plugin_id: {$setting->pluginID}\n";
  echo "installation_preference: {$setting->installationPreference}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  plugin_id = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
  group_id = "rbac_group_01F3xQqQzXyWvUtSrQpOnMlK"
  setting = client.organization.plugins.installation_settings.update(
    group_id,
    plugin_id: plugin_id,
    installation_preference: :available
  )

  puts "plugin_id: #{setting.plugin_id}"
  puts "installation_preference: #{setting.installation_preference}"
  ```

  ```rust Rust
  use anthropic::types::organization::plugins::{
      PluginInstallationPreference, installation_settings::InstallationSettingUpdateParams,
  };

  let client = anthropic::Client::from_env()?;

  let params = InstallationSettingUpdateParams::builder()
      .plugin_id("plugin_01Hq3vX8kZcN2mB7pR4tY9wL")
      .target("rbac_group_01F3xQqQzXyWvUtSrQpOnMlK")
      .installation_preference(PluginInstallationPreference::Available)
      .build();
  let setting = client
      .organization()
      .plugins()
      .installation_settings()
      .update(params)
      .await?;

  println!("plugin_id: {}", setting.plugin_id);
  println!(
      "installation_preference: {}",
      setting.installation_preference
  );
  ```
</CodeGroup>

```json
{
  "type": "plugin_installation_setting",
  "plugin_id": "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
  "target": { "type": "rbac_group", "rbac_group_id": "rbac_group_01F3xQqQzXyWvUtSrQpOnMlK" },
  "installation_preference": "available",
  "created_at": "2026-09-02T10:00:00Z",
  "updated_at": "2026-09-02T10:00:00Z"
}
```

### Menghapus pengaturan instalasi

`DELETE /v1/organizations/plugins/{plugin_id}/installation_settings/{target}` menghapus pengaturan instalasi satu target untuk plugin milik organisasi. Dengan `{target}` berupa `organization`, endpoint ini menghapus pengaturan tingkat organisasi milik plugin itu sendiri. Plugin kemudian kembali mewarisi default marketplace-nya (`organization_installation_preference_inherited` menjadi `true`) dan mengikuti perubahan default tersebut berikutnya; pengaturan grup tidak terpengaruh. Dengan ID `rbac_group_` sebuah grup, endpoint ini menghapus pengaturan grup tersebut: anggota grup kembali ke nilai tingkat organisasi, atau ke pengaturan grup lain yang mereka ikuti. Target yang tidak memiliki pengaturan sendiri mengembalikan `404`; ini termasuk target `organization` dari plugin yang sudah mewarisi default marketplace-nya. Perubahan tidak mengubah `updated_at` plugin; perubahan dicatat di Activity Feed. Respons membawa kunci komposit sebagai pengganti `id`; untuk target `organization`, `target`-nya adalah `{"type": "organization"}`. Memerlukan scope `write:plugins`.

<CodeGroup>
  ```bash cURL
  curl -X DELETE "https://api.anthropic.com/v1/organizations/plugins/plugin_01Hq3vX8kZcN2mB7pR4tY9wL/installation_settings/rbac_group_01F3xQqQzXyWvUtSrQpOnMlK" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization:plugins:installation-settings remove \
    --plugin-id plugin_01Hq3vX8kZcN2mB7pR4tY9wL \
    --target rbac_group_01F3xQqQzXyWvUtSrQpOnMlK
  ```

  ```python Python
  client = anthropic.Anthropic()

  removed_setting = client.organization.plugins.installation_settings.remove(
      "rbac_group_01F3xQqQzXyWvUtSrQpOnMlK",
      plugin_id="plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
  )

  print(f"plugin_id: {removed_setting.plugin_id}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const removedSetting = await client.organization.plugins.installationSettings.remove(
    "rbac_group_01F3xQqQzXyWvUtSrQpOnMlK",
    { plugin_id: "plugin_01Hq3vX8kZcN2mB7pR4tY9wL" }
  );

  console.log(`plugin_id: ${removedSetting.plugin_id}`);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var removedSetting = await client.Organization.Plugins.InstallationSettings.Remove(
      "rbac_group_01F3xQqQzXyWvUtSrQpOnMlK",
      new() { PluginID = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL" }
  );

  Console.WriteLine($"plugin_id: {removedSetting.PluginID}");
  ```

  ```go Go
  client := anthropic.NewClient()

  removedSetting, err := client.Organization.Plugins.InstallationSettings.Remove(
  	context.Background(),
  	"rbac_group_01F3xQqQzXyWvUtSrQpOnMlK",
  	anthropic.OrganizationPluginInstallationSettingRemoveParams{
  		PluginID: "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("plugin_id: %s\n", removedSetting.PluginID)
  ```

  ```java Java
  import com.anthropic.models.organization.plugins.installationsettings.InstallationSettingRemoveParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = InstallationSettingRemoveParams.builder()
          .pluginId("plugin_01Hq3vX8kZcN2mB7pR4tY9wL")
          .build();
      var removedSetting = client.organization().plugins().installationSettings()
          .remove("rbac_group_01F3xQqQzXyWvUtSrQpOnMlK", params);

      IO.println("plugin_id: " + removedSetting.pluginId());
  }
  ```

  ```php PHP
  $client = new Client();

  $removedSetting = $client->organization->plugins->installationSettings->remove(
      target: 'rbac_group_01F3xQqQzXyWvUtSrQpOnMlK',
      pluginID: 'plugin_01Hq3vX8kZcN2mB7pR4tY9wL',
  );

  echo "plugin_id: {$removedSetting->pluginID}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  plugin_id = "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
  group_id = "rbac_group_01F3xQqQzXyWvUtSrQpOnMlK"
  removed_setting = client.organization.plugins.installation_settings.remove(
    group_id,
    plugin_id: plugin_id
  )

  puts "plugin_id: #{removed_setting.plugin_id}"
  ```

  ```rust Rust
  use anthropic::types::organization::plugins::installation_settings::InstallationSettingRemoveParams;

  let client = anthropic::Client::from_env()?;

  let params = InstallationSettingRemoveParams::builder()
      .plugin_id("plugin_01Hq3vX8kZcN2mB7pR4tY9wL")
      .target("rbac_group_01F3xQqQzXyWvUtSrQpOnMlK")
      .build();
  let removed_setting = client
      .organization()
      .plugins()
      .installation_settings()
      .remove(params)
      .await?;

  println!("plugin_id: {}", removed_setting.plugin_id);
  ```
</CodeGroup>

```json
{
  "type": "plugin_installation_setting_deleted",
  "plugin_id": "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
  "target": { "type": "rbac_group", "rbac_group_id": "rbac_group_01F3xQqQzXyWvUtSrQpOnMlK" }
}
```

## Pembagian plugin

Pembagian (“share”) hanya ada pada plugin milik anggota dan bersifat hanya-baca di API ini (lihat [Berbagi](https://platform.claude.com/docs/id/manage-claude/plugins-api#shares)).

### Mencantumkan pembagian plugin

`GET /v1/organizations/plugins/{plugin_id}/shares` mencantumkan pihak-pihak yang telah diberi akses oleh pemilik plugin milik anggota, diurutkan berdasarkan `granted_at` secara menurun: setiap anggota (`organization`), sebuah grup (`rbac_group`), atau anggota tertentu (`organization_member`). Filter berdasarkan `target_type`. Plugin yang belum dibagikan oleh pemiliknya mengembalikan daftar kosong; plugin milik organisasi mengembalikan `404`. Pembagian bersifat hanya-baca di API ini, dan pembagian yang tercantum hanya memberikan akses selama jenis pembagian tersebut diaktifkan untuk organisasi Anda di claude.ai (lihat [Berbagi](https://platform.claude.com/docs/id/manage-claude/plugins-api#shares)). `granted_at` adalah waktu pembagian diberikan; jika pemilik kemudian mengubah pembagian tersebut di claude.ai, nilainya adalah waktu perubahan itu. Memerlukan scope `read:plugins`.

Halaman kosong merupakan seluruh daftar hanya jika `next_page`-nya bernilai `null` (lihat [Paginasi](https://platform.claude.com/docs/id/manage-claude/plugins-api#pagination)).

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/plugins/plugin_01Mr2wP7sU3aJ8vX5cY6nS9t/shares" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization:plugins:shares list --plugin-id plugin_01Mr2wP7sU3aJ8vX5cY6nS9t
  ```

  ```python Python
  client = anthropic.Anthropic()

  shares = client.organization.plugins.shares.list("plugin_01Mr2wP7sU3aJ8vX5cY6nS9t")

  # Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  for share in shares:
      print(f"plugin_id: {share.plugin_id}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const shares = await client.organization.plugins.shares.list(
    "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"
  );

  for await (const share of shares) {
    console.log(`plugin_id: ${share.plugin_id}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Organization.Plugins.Shares.List("plugin_01Mr2wP7sU3aJ8vX5cY6nS9t");

  await foreach (var share in page.Paginate())
  {
      Console.WriteLine($"plugin_id: {share.PluginID}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  shares := client.Organization.Plugins.Shares.ListAutoPaging(
  	context.Background(),
  	"plugin_01Mr2wP7sU3aJ8vX5cY6nS9t",
  	anthropic.OrganizationPluginShareListParams{},
  )

  for shares.Next() {
  	share := shares.Current()
  	fmt.Printf("plugin_id: %s\n", share.PluginID)
  }
  if err := shares.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var shares = client.organization().plugins().shares()
      .list("plugin_01Mr2wP7sU3aJ8vX5cY6nS9t");

  for (var share : shares.autoPager()) {
      IO.println("plugin_id: " + share.pluginId());
  }
  ```

  ```php PHP
  $client = new Client();

  $shares = $client->organization->plugins->shares->list(
      pluginID: 'plugin_01Mr2wP7sU3aJ8vX5cY6nS9t',
  );

  // Hanya halaman ini; untuk halaman berikutnya, panggil list() lagi dengan page: $shares->nextPage.
  foreach ($shares->getItems() as $share) {
      echo "plugin_id: {$share->pluginID}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  plugin_id = "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"
  page = client.organization.plugins.shares.list(plugin_id)

  page.auto_paging_each do |share|
    puts "plugin_id: #{share.plugin_id}"
  end
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let mut shares = client
      .organization()
      .plugins()
      .shares()
      .list("plugin_01Mr2wP7sU3aJ8vX5cY6nS9t")
      .auto_pager();

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  while let Some(share) = shares.try_next().await? {
      println!("plugin_id: {}", share.plugin_id);
  }
  ```
</CodeGroup>

```json
{
  "data": [
    {
      "type": "plugin_share",
      "plugin_id": "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t",
      "target": { "type": "organization_member", "user_id": "user_01WCz9BvGLdMYRUMmcAxMWvW" },
      "granted_at": "2026-08-20T15:12:00Z"
    }
  ],
  "next_page": null
}
```

## Marketplace plugin

API ini membaca [marketplace](https://platform.claude.com/docs/id/manage-claude/plugins-api#marketplaces) dan menetapkan pengaturan instalasi default marketplace organisasi; marketplace itu sendiri dibuat, dihubungkan ke repositori, dan dihapus di claude.ai.

```json
{
  "type": "plugin_marketplace",
  "id": "marketplace_01VbNcMxZaSdFgHjKlQwErTy",
  "name": "engineering-tools",
  "owner": { "type": "organization" },
  "source": "github",
  "sync_status": "success",
  "last_sync_ended_at": "2026-09-10T22:15:03Z",
  "last_sync_read_sha": "9fceb02d0ae598e95dc970b74767f19372d61af8",
  "default_installation_preference": "available",
  "created_at": "2026-06-12T08:45:00Z"
}
```

| Field | Deskripsi |
| ----- | ----- |
| `name` | Nama marketplace. Tetap sepanjang masa hidupnya. |
| `owner` | Bentuknya sama seperti pada plugin. |
| `source` | `manual`, `github`, `gitlab`, atau `public_git`. Lihat [Marketplace](https://platform.claude.com/docs/id/manage-claude/plugins-api#marketplaces). |
| `sync_status` | Hasil sinkronisasi terbaru: `success`, `in_progress`, `failed_content`, `failed_transient`, `failed_auth`, atau `failed_limits`. `null` sampai sinkronisasi pertama kali dicoba, yang tidak pernah terjadi untuk marketplace dengan source `manual`. |
| `last_sync_ended_at` | Waktu selesainya upaya sinkronisasi terbaru, apa pun hasilnya; untuk repositori terhubung yang belum pernah disinkronkan, waktu marketplace dibuat. `null` untuk marketplace yang tidak disinkronkan. |
| `last_sync_read_sha` | Commit yang dibaca dari repositori pada sinkronisasi terakhir. Belum tentu commit asal versi-versi yang disajikan. `null` untuk marketplace yang tidak disinkronkan. |
| `default_installation_preference` | Marketplace organisasi: nilai tingkat organisasi untuk setiap plugin di dalamnya yang tidak memiliki pengaturan sendiri (`not_available` jika belum pernah ditetapkan). Marketplace pribadi: `null`. |

`marketplace_id` yang tidak memiliki prefiks `marketplace_` mengembalikan `400`. Nilai yang memiliki prefiks tersebut tetapi tidak dapat diresolusikan, atau milik organisasi lain, mengembalikan `404`.

### Mencantumkan marketplace

`GET /v1/organizations/plugin_marketplaces` mencantumkan marketplace organisasi Anda dan marketplace pribadi anggota, diurutkan berdasarkan `created_at` secara menurun. Gunakan endpoint ini untuk menemukan ID marketplace, untuk memfilter daftar plugin berdasarkan marketplace tersebut atau untuk mengunggah ke dalamnya, sebelum marketplace itu berisi plugin apa pun. Marketplace library muncul setelah sesuatu pertama kali dibuat di dalamnya, di claude.ai atau melalui API ini. Filter berdasarkan `owner_type` (`organization` atau `user`) dan `source`. `limit` bernilai 1 hingga 1.000. Memerlukan scope `read:plugins`.

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/plugin_marketplaces?owner_type=organization" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization:plugin-marketplaces list --owner-type organization
  ```

  ```python Python
  client = anthropic.Anthropic()

  marketplaces = client.organization.plugin_marketplaces.list(owner_type="organization")

  # Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  for marketplace in marketplaces:
      print(f"{marketplace.id}: {marketplace.name}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const marketplaces = await client.organization.pluginMarketplaces.list({
    owner_type: "organization"
  });

  for await (const marketplace of marketplaces) {
    console.log(`${marketplace.id}: ${marketplace.name}`);
  }
  ```

  ```csharp C#
  using Anthropic.Models.Organization.Plugins;

  AnthropicClient client = new();

  var page = await client.Organization.PluginMarketplaces.List(
      new() { OwnerType = PluginOwnerType.Organization }
  );

  await foreach (var marketplace in page.Paginate())
  {
      Console.WriteLine($"{marketplace.ID}: {marketplace.Name}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  marketplaces := client.Organization.PluginMarketplaces.ListAutoPaging(
  	context.Background(),
  	anthropic.OrganizationPluginMarketplaceListParams{
  		OwnerType: anthropic.PluginOwnerTypeOrganization,
  	},
  )

  for marketplaces.Next() {
  	marketplace := marketplaces.Current()
  	fmt.Printf("%s: %s\n", marketplace.ID, marketplace.Name)
  }
  if err := marketplaces.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.organization.pluginmarketplaces.PluginMarketplaceListParams;
  import com.anthropic.models.organization.plugins.PluginOwnerType;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = PluginMarketplaceListParams.builder()
          .ownerType(PluginOwnerType.ORGANIZATION)
          .build();
      var marketplaces = client.organization().pluginMarketplaces().list(params);

      for (var marketplace : marketplaces.autoPager()) {
          IO.println(marketplace.id() + ": " + marketplace.name());
      }
  }
  ```

  ```php PHP
  use Anthropic\Organization\Plugins\PluginOwnerType;
  // ...

  $client = new Client();

  $marketplaces = $client->organization->pluginMarketplaces->list(
      ownerType: PluginOwnerType::ORGANIZATION,
  );

  // Hanya halaman ini; untuk halaman berikutnya, panggil list() lagi dengan page: $marketplaces->nextPage.
  foreach ($marketplaces->getItems() as $marketplace) {
      echo "{$marketplace->id}: {$marketplace->name}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  page = client.organization.plugin_marketplaces.list(owner_type: :organization)

  page.auto_paging_each do |marketplace|
    puts "#{marketplace.id}: #{marketplace.name}"
  end
  ```

  ```rust Rust
  use anthropic::types::organization::{
      plugin_marketplaces::PluginMarketplaceListParams, plugins::PluginOwnerType,
  };

  let client = anthropic::Client::from_env()?;

  let params = PluginMarketplaceListParams::new().owner_type(PluginOwnerType::Organization);
  let mut marketplaces = client
      .organization()
      .plugin_marketplaces()
      .list(params)
      .auto_pager();

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  while let Some(marketplace) = marketplaces.try_next().await? {
      println!("{}: {}", marketplace.id, marketplace.name);
  }
  ```
</CodeGroup>

### Mendapatkan marketplace

`GET /v1/organizations/plugin_marketplaces/{marketplace_id}` mengembalikan satu marketplace. Memerlukan scope `read:plugins`.

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/plugin_marketplaces/marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization:plugin-marketplaces retrieve \
    --marketplace-id marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r
  ```

  ```python Python
  client = anthropic.Anthropic()

  marketplace = client.organization.plugin_marketplaces.retrieve(
      "marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r"
  )

  print(f"id: {marketplace.id}")
  print(f"name: {marketplace.name}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const marketplace = await client.organization.pluginMarketplaces.retrieve(
    "marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r"
  );

  console.log(`id: ${marketplace.id}`);
  console.log(`name: ${marketplace.name}`);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var marketplace = await client.Organization.PluginMarketplaces.Retrieve(
      "marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r"
  );

  Console.WriteLine($"id: {marketplace.ID}");
  Console.WriteLine($"name: {marketplace.Name}");
  ```

  ```go Go
  client := anthropic.NewClient()

  marketplace, err := client.Organization.PluginMarketplaces.Get(
  	context.Background(),
  	"marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r",
  	anthropic.OrganizationPluginMarketplaceGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", marketplace.ID)
  fmt.Printf("name: %s\n", marketplace.Name)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var marketplace = client.organization().pluginMarketplaces()
      .retrieve("marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r");

  IO.println("id: " + marketplace.id());
  IO.println("name: " + marketplace.name());
  ```

  ```php PHP
  $client = new Client();

  $marketplace = $client->organization->pluginMarketplaces->retrieve(
      marketplaceID: 'marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r',
  );

  echo "id: {$marketplace->id}\n";
  echo "name: {$marketplace->name}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  marketplace_id = "marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r"
  marketplace = client.organization.plugin_marketplaces.retrieve(marketplace_id)

  puts "id: #{marketplace.id}"
  puts "name: #{marketplace.name}"
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let marketplace = client
      .organization()
      .plugin_marketplaces()
      .retrieve("marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r")
      .await?;

  println!("id: {}", marketplace.id);
  println!("name: {}", marketplace.name);
  ```
</CodeGroup>

### Menetapkan pengaturan instalasi default marketplace

`POST /v1/organizations/plugin_marketplaces/{marketplace_id}` menetapkan pengaturan instalasi default dari marketplace milik organisasi. Setiap plugin di marketplace yang tidak memiliki pengaturan tingkat organisasinya sendiri melaporkan default ini sebagai `organization_installation_preference`-nya, termasuk plugin yang ditambahkan kemudian. Endpoint ini berfungsi untuk marketplace `manual` maupun yang disinkronkan; marketplace pribadi milik anggota mengembalikan `403`. Satu-satunya field yang dapat diperbarui adalah `default_installation_preference`, dan field ini wajib. Nilainya tidak dapat dikembalikan ke `null`: setelah marketplace memiliki default, marketplace tersebut akan tetap memilikinya, seperti di claude.ai. Perubahan dicatat sebagai satu event `marketplace_updated` tanpa event per plugin, dan tidak mengubah `updated_at` plugin mana pun. Menetapkan nilai yang sudah ditetapkan tidak mengubah apa pun, dengan satu pengecualian: marketplace yang default-nya belum pernah ditetapkan melaporkan `not_available` tetapi tidak memiliki pengaturan, sehingga penulisan pertamanya (bahkan `not_available`) dihitung sebagai perubahan. Mengembalikan marketplace. Memerlukan scope `write:plugins`.

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/plugin_marketplaces/marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -d '{"default_installation_preference": "available"}'
  ```

  ```bash CLI
  ant organization:plugin-marketplaces update \
    --marketplace-id marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r \
    --default-installation-preference available
  ```

  ```python Python
  client = anthropic.Anthropic()

  marketplace = client.organization.plugin_marketplaces.update(
      "marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r",
      default_installation_preference="available",
  )

  print(f"id: {marketplace.id}")
  print(f"default_installation_preference: {marketplace.default_installation_preference}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const marketplace = await client.organization.pluginMarketplaces.update(
    "marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r",
    { default_installation_preference: "available" }
  );

  console.log(`id: ${marketplace.id}`);
  console.log(`default_installation_preference: ${marketplace.default_installation_preference}`);
  ```

  ```csharp C#
  using Anthropic.Models.Organization.Plugins;

  AnthropicClient client = new();

  var marketplace = await client.Organization.PluginMarketplaces.Update(
      "marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r",
      new() { DefaultInstallationPreference = PluginInstallationPreference.Available }
  );

  Console.WriteLine($"id: {marketplace.ID}");
  Console.WriteLine(
      $"default_installation_preference: {marketplace.DefaultInstallationPreference?.Raw()}"
  );
  ```

  ```go Go
  client := anthropic.NewClient()

  marketplace, err := client.Organization.PluginMarketplaces.Update(
  	context.Background(),
  	"marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r",
  	anthropic.OrganizationPluginMarketplaceUpdateParams{
  		DefaultInstallationPreference: anthropic.PluginInstallationPreferenceAvailable,
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", marketplace.ID)
  fmt.Printf("default_installation_preference: %s\n", marketplace.DefaultInstallationPreference)
  ```

  ```java Java
  import com.anthropic.models.organization.pluginmarketplaces.PluginMarketplaceUpdateParams;
  import com.anthropic.models.organization.plugins.PluginInstallationPreference;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = PluginMarketplaceUpdateParams.builder()
          .defaultInstallationPreference(PluginInstallationPreference.AVAILABLE)
          .build();
      var marketplace = client.organization().pluginMarketplaces()
          .update("marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r", params);

      IO.println("id: " + marketplace.id());
      IO.println("default_installation_preference: "
          + marketplace.defaultInstallationPreference().map(preference -> preference.asString()).orElse(null));
  }
  ```

  ```php PHP
  use Anthropic\Organization\Plugins\PluginInstallationPreference;
  // ...

  $client = new Client();

  $marketplace = $client->organization->pluginMarketplaces->update(
      marketplaceID: 'marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r',
      defaultInstallationPreference: PluginInstallationPreference::AVAILABLE,
  );

  echo "id: {$marketplace->id}\n";
  echo "default_installation_preference: {$marketplace->defaultInstallationPreference}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  marketplace_id = "marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r"
  marketplace = client.organization.plugin_marketplaces.update(
    marketplace_id,
    default_installation_preference: :available
  )

  puts "id: #{marketplace.id}"
  puts "default_installation_preference: #{marketplace.default_installation_preference}"
  ```

  ```rust Rust
  use anthropic::types::organization::{
      plugin_marketplaces::PluginMarketplaceUpdateParams, plugins::PluginInstallationPreference,
  };

  let client = anthropic::Client::from_env()?;

  let preference = PluginInstallationPreference::Available;
  let params = PluginMarketplaceUpdateParams::builder()
      .marketplace_id("marketplace_01Lp8uM5qS1yG6tV3aW4kQ7r")
      .default_installation_preference(preference)
      .build();
  let marketplace = client
      .organization()
      .plugin_marketplaces()
      .update(params)
      .await?;

  println!("id: {}", marketplace.id);
  println!(
      "default_installation_preference: {:?}",
      marketplace.default_installation_preference
  );
  ```
</CodeGroup>

### Memvalidasi konten marketplace

Dua endpoint melaporkan apa yang akan dilakukan oleh sinkronisasi konten marketplace Anda:

* `POST /v1/organizations/plugin_marketplaces/validate_repository` membaca repositori GitHub publik.
* `POST /v1/organizations/plugin_marketplaces/validate_archive` membaca `.zip` dari direktori marketplace yang Anda unggah. Gunakan endpoint ini untuk repositori yang tidak dapat dibaca oleh `validate_repository`, seperti repositori privat atau repositori di host lain.

Kedua endpoint tidak menghubungkan atau menyimpan apa pun. Keduanya mengembalikan laporan yang sama: apakah `marketplace.json` terbentuk dengan benar, plugin mana yang akan dilewati dan alasannya, serta plugin mana yang memiliki peringatan.

Masalah pada konten dikembalikan dalam laporan, bukan sebagai error HTTP. Permintaan berhasil dengan `valid: false` bahkan ketika repositori atau arsip sama sekali tidak dapat dibaca.

Kedua endpoint memiliki kesamaan berikut:

* **Scope:** Keduanya memerlukan scope `read:plugins` atau `write:plugins`. Kunci yang hanya memiliki `read:org_audit` atau `read:compliance_org_data` tidak dapat memanggilnya.
* **Batas laju:** Sebuah validasi dihitung sebagai operasi baca. Kedua endpoint tersebut secara bersama-sama juga dibatasi hingga 10 validasi per menit untuk setiap organisasi (lihat [Pembatasan laju](https://platform.claude.com/docs/id/manage-claude/plugins-api#rate-limiting)).
* **Durasi:** Sebuah validasi dapat berjalan hingga 120 detik, jadi atur timeout klien Anda jauh di atas 120 detik.
* **Activity Feed:** Validasi tidak mencatat apa pun di Activity Feed.

`validate_repository` membaca repositori secara anonim. Kedua endpoint melakukan hal yang sama untuk sumber plugin apa pun yang berada di GitHub tetapi di luar repositori. Akibatnya, validasi melaporkan repositori privat atau sumber plugin privat sebagai tidak ditemukan. Validasi juga dapat melaporkan bahwa login GitHub diperlukan, dengan kode laporan `marketplace_repo_sign_in_required`.

Validasi tidak mengambil sumber plugin di host selain GitHub. Plugin dengan sumber seperti itu biasanya mendapatkan peringatan `marketplace_validate_source_not_checked` dan diperiksa ketika marketplace benar-benar tersinkronisasi.

`validate_repository` menerima body JSON dengan dua field: `repository_url`, URL `https://` dari repositori publik di github.com (wajib), dan `ref`, nama branch atau SHA commit lengkap 40 karakter (opsional). Ketika `ref` dihilangkan atau `null`, nilainya default ke branch yang akan dibaca oleh sinkronisasi, biasanya branch default repositori. `validate_archive` menerima `multipart/form-data` dengan tepat satu bagian, `archive`, yang dikirim sebagai bagian file dengan nama file. File tersebut adalah `.zip` dari direktori marketplace, berukuran paling besar 32 MB, yang hanya menggunakan kompresi DEFLATE atau STORE. Isi arsip berada di root atau dibungkus dalam satu folder (seperti yang dihasilkan oleh unduhan dari host Git). Tidak ada field formulir lain yang diterima.

Memvalidasi repositori publik pada suatu branch:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/plugin_marketplaces/validate_repository" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -d '{"repository_url": "https://github.com/example-org/claude-plugins", "ref": "release-candidate"}'
  ```

  ```bash CLI
  ant organization:plugin-marketplaces validate-repository \
    --repository-url https://github.com/example-org/claude-plugins \
    --ref release-candidate
  ```

  ```python Python
  client = anthropic.Anthropic()

  report = client.organization.plugin_marketplaces.validate_repository(
      repository_url="https://github.com/example-org/claude-plugins",
      ref="release-candidate",
  )

  print(f"valid: {str(report.valid).lower()}")
  print(f"total_plugin_count: {report.total_plugin_count}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const report = await client.organization.pluginMarketplaces.validateRepository({
    repository_url: "https://github.com/example-org/claude-plugins",
    ref: "release-candidate"
  });

  console.log(`valid: ${report.valid}`);
  console.log(`total_plugin_count: ${report.total_plugin_count}`);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var report = await client.Organization.PluginMarketplaces.ValidateRepository(
      new()
      {
          RepositoryUrl = "https://github.com/example-org/claude-plugins",
          Ref = "release-candidate",
      }
  );

  Console.WriteLine($"valid: {report.Valid.ToString().ToLowerInvariant()}");
  Console.WriteLine($"total_plugin_count: {report.TotalPluginCount}");
  ```

  ```go Go
  client := anthropic.NewClient()

  report, err := client.Organization.PluginMarketplaces.ValidateRepository(
  	context.Background(),
  	anthropic.OrganizationPluginMarketplaceValidateRepositoryParams{
  		RepositoryURL: "https://github.com/example-org/claude-plugins",
  		Ref:           anthropic.String("release-candidate"),
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("valid: %t\n", report.Valid)
  fmt.Printf("total_plugin_count: %d\n", report.TotalPluginCount)
  ```

  ```java Java
  import com.anthropic.models.organization.pluginmarketplaces.PluginMarketplaceValidateRepositoryParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = PluginMarketplaceValidateRepositoryParams.builder()
          .repositoryUrl("https://github.com/example-org/claude-plugins")
          .ref("release-candidate")
          .build();
      var report = client.organization().pluginMarketplaces().validateRepository(params);

      IO.println("valid: " + report.valid());
      IO.println("total_plugin_count: " + report.totalPluginCount());
  }
  ```

  ```php PHP
  $client = new Client();

  $report = $client->organization->pluginMarketplaces->validateRepository(
      repositoryURL: 'https://github.com/example-org/claude-plugins',
      ref: 'release-candidate',
  );

  echo 'valid: ' . ($report->valid ? 'true' : 'false') . "\n";
  echo "total_plugin_count: {$report->totalPluginCount}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  report = client.organization.plugin_marketplaces.validate_repository(
    repository_url: "https://github.com/example-org/claude-plugins",
    ref: "release-candidate"
  )

  puts "valid: #{report.valid}"
  puts "total_plugin_count: #{report.total_plugin_count}"
  ```

  ```rust Rust
  use anthropic::types::organization::plugin_marketplaces::PluginMarketplaceValidateRepositoryParams;

  let client = anthropic::Client::from_env()?;

  let url = "https://github.com/example-org/claude-plugins";
  let params = PluginMarketplaceValidateRepositoryParams::new(url).git_ref("release-candidate");
  let report = client
      .organization()
      .plugin_marketplaces()
      .validate_repository(params)
      .await?;

  println!("valid: {}", report.valid);
  println!("total_plugin_count: {}", report.total_plugin_count);
  ```
</CodeGroup>

```json
{
  "type": "plugin_marketplace_validation_report",
  "valid": false,
  "ref": "release-candidate",
  "commit_sha": "9fceb02d0ae598e95dc970b74767f19372d61af8",
  "total_plugin_count": 3,
  "manifest_error": null,
  "manifest_error_code": null,
  "plugin_errors": [
    {
      "name": "deploy-helper",
      "error": "The plugin has a top-level bin/ directory.",
      "error_code": "marketplace_sync_bin_directory_not_allowed"
    }
  ],
  "plugin_warnings": [
    {
      "name": "release-notes",
      "warnings": [
        {
          "message": "plugin.json has unrecognized top-level keys: owners",
          "error_code": "marketplace_sync_plugin_unrecognized_keys"
        }
      ]
    }
  ]
}
```

| Field | Deskripsi |
| ----- | ----- |
| `valid` | `true` ketika `marketplace.json` terbentuk dengan benar dan `plugin_errors` kosong. Peringatan tidak membuatnya bernilai `false`. Untuk hal-hal yang tidak diperiksa oleh validasi, lihat [Kode laporan](https://platform.claude.com/docs/id/manage-claude/plugins-api#report-codes). |
| `ref` | Branch yang dibaca, berdasarkan nama; `null` ketika tidak ada branch yang disebutkan dan branch default yang dibaca, untuk SHA commit, atau untuk arsip. |
| `commit_sha` | Commit yang divalidasi. Untuk arsip yang diunduh dari host Git, commit yang dicatat host di field komentar file ZIP, jika ada (tidak diverifikasi). |
| `total_plugin_count` | Jumlah plugin yang dideklarasikan `marketplace.json`; `0` jika file tersebut tidak dapat dibaca. |
| `manifest_error`, `manifest_error_code` | Diisi ketika tidak ada yang dapat divalidasi: sumber tidak dapat dibaca, atau `marketplace.json` tidak ada, rusak, atau melebihi batas. Validasi yang tidak selesai dalam 120 detik melaporkan `manifest_error_code: "marketplace_validate_deadline_exceeded"`. |
| `plugin_errors` | Satu `{name, error, error_code}` untuk setiap plugin yang menurut validasi akan dilewati oleh sinkronisasi. |
| `plugin_warnings` | Satu `{name, warnings: [{message, error_code}]}` untuk setiap plugin yang memiliki peringatan (lihat [Kode laporan](https://platform.claude.com/docs/id/manage-claude/plugins-api#report-codes)). |

Sebagai alternatif, validasi salinan lokal direktori marketplace sebagai `.zip`; responsnya berupa laporan yang sama:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/plugin_marketplaces/validate_archive" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -F "archive=@marketplace.zip"
  ```

  ```bash CLI
  ant organization:plugin-marketplaces validate-archive --archive marketplace.zip
  ```

  ```python Python
  client = anthropic.Anthropic()

  with open("marketplace.zip", "rb") as archive:
      report = client.organization.plugin_marketplaces.validate_archive(archive=archive)

  print(f"valid: {str(report.valid).lower()}")
  print(f"total_plugin_count: {report.total_plugin_count}")
  ```

  ```typescript TypeScript
  import fs from "node:fs";

  const client = new Anthropic();

  const report = await client.organization.pluginMarketplaces.validateArchive({
    archive: fs.createReadStream("marketplace.zip")
  });

  console.log(`valid: ${report.valid}`);
  console.log(`total_plugin_count: ${report.total_plugin_count}`);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var report = await client.Organization.PluginMarketplaces.ValidateArchive(
      new() { Archive = File.OpenRead("marketplace.zip") }
  );

  Console.WriteLine($"valid: {report.Valid.ToString().ToLowerInvariant()}");
  Console.WriteLine($"total_plugin_count: {report.TotalPluginCount}");
  ```

  ```go Go
  client := anthropic.NewClient()

  archive, err := os.Open("marketplace.zip")
  if err != nil {
  	log.Fatal(err)
  }
  defer archive.Close()

  report, err := client.Organization.PluginMarketplaces.ValidateArchive(
  	context.Background(),
  	anthropic.OrganizationPluginMarketplaceValidateArchiveParams{
  		Archive: archive,
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("valid: %t\n", report.Valid)
  fmt.Printf("total_plugin_count: %d\n", report.TotalPluginCount)
  ```

  ```java Java
  import com.anthropic.models.organization.pluginmarketplaces.PluginMarketplaceValidateArchiveParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      // Teruskan Path agar bagian `archive` dikirim dengan nama file, yang diwajibkan oleh endpoint ini.
      var params = PluginMarketplaceValidateArchiveParams.builder()
          .archive(Path.of("marketplace.zip"))
          .build();
      var report = client.organization().pluginMarketplaces().validateArchive(params);

      IO.println("valid: " + report.valid());
      IO.println("total_plugin_count: " + report.totalPluginCount());
  }
  ```

  ```php PHP
  use Anthropic\Core\FileParam;

  $client = new Client();

  $archive = fopen('marketplace.zip', 'r')
      ?: throw new \RuntimeException('Could not open marketplace.zip');

  $report = $client->organization->pluginMarketplaces->validateArchive(
      archive: FileParam::fromResource($archive),
  );

  echo 'valid: ' . ($report->valid ? 'true' : 'false') . "\n";
  echo "total_plugin_count: {$report->totalPluginCount}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  report = client.organization.plugin_marketplaces.validate_archive(
    archive: Pathname("marketplace.zip")
  )

  puts "valid: #{report.valid}"
  puts "total_plugin_count: #{report.total_plugin_count}"
  ```

  ```rust Rust
  use anthropic::{
      Upload, types::organization::plugin_marketplaces::PluginMarketplaceValidateArchiveParams,
  };

  let client = anthropic::Client::from_env()?;

  let archive = Upload::from_path("marketplace.zip").await?;
  let params = PluginMarketplaceValidateArchiveParams::new(archive);
  let report = client
      .organization()
      .plugin_marketplaces()
      .validate_archive(params)
      .await?;

  println!("valid: {}", report.valid);
  println!("total_plugin_count: {}", report.total_plugin_count);
  ```
</CodeGroup>

Selain respons yang dimiliki bersama oleh setiap endpoint (lihat [Respons error](https://platform.claude.com/docs/id/manage-claude/plugins-api#error-responses) dan [Pembatasan laju](https://platform.claude.com/docs/id/manage-claude/plugins-api#rate-limiting)), permintaan itu sendiri dapat gagal dengan cara berikut:

| Status | Penyebab | Yang harus dilakukan |
| ----- | ----- | ----- |
| 400 | Pada `validate_repository`: body bukan objek JSON; `repository_url` tidak ada, lebih panjang dari 2.048 karakter, membawa kredensial, atau tidak berbentuk `https://github.com/{owner}/{repo}` (sufiks `.git` diterima; host lain, path yang lebih panjang seperti `/tree/main` dari halaman branch, atau port selain 443 atau 80 tidak diterima); `ref` kosong, lebih panjang dari 255 karakter, mengandung `..`, atau mengandung karakter selain huruf ASCII, digit, `.`, `_`, `-`, `+`, dan `/`; atau ada field lain. `ref` yang lolos pemeriksaan ini tetapi menyebutkan branch yang tidak dimiliki repositori tidak ditolak: permintaan berhasil dengan `valid: false` dan `manifest_error` menyatakan bahwa branch tidak ditemukan. Pada `validate_archive`: body bukan `multipart/form-data`, bagian `archive` tidak ada, berulang, atau tidak dikirim sebagai bagian file dengan nama file, atau ada field formulir lain. | Perbaiki permintaan dan kirim ulang. |
| 413 | Pada `validate_archive`: bagian `archive`, atau panjang body yang dideklarasikan pada permintaan, melebihi 32 MB. | Validasi repositori melalui URL sebagai gantinya, atau perkecil arsip. |

#### Kode laporan

Setiap temuan dalam laporan memiliki kode yang stabil: `manifest_error_code` ketika tidak ada yang dapat divalidasi, `error_code` pada setiap entri `plugin_errors`, dan `error_code` pada setiap peringatan. Ketika sebuah plugin memiliki beberapa masalah, `error_code` adalah kode masalah pertama dan `error` menggabungkan pesan-pesannya.

Kode baru dapat ditambahkan. Perlakukan kode yang tidak Anda kenali berdasarkan tempat kode tersebut muncul:

* **Di `manifest_error_code`:** Konten tidak dapat divalidasi.
* **Pada entri `plugin_errors`:** Plugin akan dilewati.
* **Pada peringatan:** Validasi tidak menemukan alasan untuk melewati plugin.

Kode-kode berikut menunjukkan kondisi sementara, sehingga permintaan yang sama mungkin berhasil nanti:

* `marketplace_host_rate_limited`
* `marketplace_host_server_error`
* `marketplace_host_timeout`
* `marketplace_host_unreachable`
* `marketplace_repo_access_denied`
* `marketplace_sync_transient_fetch_budget_exhausted`
* `marketplace_validate_network_error`
* `marketplace_validate_deadline_exceeded` (biasanya)

Validasi hanya melakukan pemeriksaan konten yang menjadi awal sinkronisasi, dan tidak menjalankan pemindaian konten. Jadi, plugin tanpa error dalam laporan tetap dapat gagal atau dilewati dalam sinkronisasi. Misalnya, validasi tidak melaporkan error untuk file yang tidak dapat diperiksa oleh pemindaian. Saat pemindaian konten aktif, sinkronisasi menangani file seperti itu sebagai berikut:

* **Pembaruan pada plugin yang sudah ada** dilewati jika sinkronisasi menemukan masalah tersebut. Versi yang disajikan tidak berubah.
* **Plugin yang baru di marketplace** disimpan, tetapi pemindaiannya berakhir `errored` dan menahannya dari anggota (lihat [Jika pemindaian berakhir dengan error](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#errored-scans)).

Peringatan `marketplace_sync_plugin_not_scannable` adalah perkiraan validasi bahwa file-file tersebut [terlalu berulang untuk dipindai](https://platform.claude.com/docs/id/manage-claude/plugins-api#repetitive-files). Laporan menyertakannya meskipun organisasi Anda tidak memindai plugin, dan pemindaian dapat berakhir `errored` tanpa peringatan tersebut.

## Persyaratan unggahan

Aturan berikut berlaku untuk [Membuat plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#create-a-plugin) dan [Membuat versi](https://platform.claude.com/docs/id/manage-claude/plugins-api#create-a-version). Ketika server menolak unggahan karena melanggar salah satunya, server mengembalikan `400` dan tidak menyimpan plugin atau versi apa pun, kecuali aturan tersebut menyatakan lain. `400` tersebut tidak memiliki `error_code` (lihat [Respons error](https://platform.claude.com/docs/id/manage-claude/plugins-api#error-responses)). `message`-nya menyatakan apa yang salah, tetapi mungkin tidak mencantumkan setiap masalah.

Unggahan memiliki bentuk berikut:

* Unggahan berupa satu arsip atau sekumpulan file individual.
* Arsip adalah file ZIP yang namanya berakhiran `.zip` atau `.plugin`. Arsip dapat membungkus semuanya dalam satu folder tingkat atas.
* Arsip harus menggunakan kompresi DEFLATE atau STORE. Arsip tidak boleh dienkripsi atau berisi tautan simbolik.
* Unggahan tidak boleh berisi file yang namanya berakhiran `.zip`. Server MCP terpaket (`.mcpb`, `.dxt`) diizinkan.

Manifest mengikuti aturan berikut:

* Unggahan harus berisi tepat satu manifest, di `.claude-plugin/plugin.json`, yang harus mendeklarasikan `name`.
* `name` dapat berisi huruf kecil (dari alfabet apa pun), angka, dan tanda hubung, hingga 64 karakter. Huruf besar, spasi, garis bawah, dan tanda baca lainnya ditolak.
* `displayName` paling banyak 64 karakter dan `description` paling banyak 500.

Skill, command, dan agent mengikuti aturan berikut. Aturan untuk skill mencakup skill di `skills/` atau di path yang dicantumkan manifest di bawah `skills`:

* Setiap `SKILL.md` memerlukan frontmatter YAML yang valid dengan `name` dan `description`, yang keduanya tidak boleh berisi tag XML seperti `<example>`.
* Dua skill tidak boleh memiliki nama yang sama. Begitu pula dua command atau dua agent. Command atau agent di subfolder `commands/` atau `agents/` memiliki nama subfolder tersebut dalam namanya. Pengecualiannya adalah file atau subfolder yang disebutkan langsung oleh manifest.

File dan path mengikuti aturan berikut:

* Tidak boleh ada file di bawah direktori `bin/` tingkat atas. Simpan executable di direktori lain, seperti yang dijelaskan [Keep executables out of the top-level bin directory](https://claude.com/docs/plugins/org-sync#keep-executables-out-of-the-top-level-bin-directory) dalam dokumentasi claude.ai.
* Path file harus relatif, tidak berisi `..`, dan hanya menggunakan huruf, angka, spasi, dan `_ . - / ( ) ,`.
* Dua file tidak boleh memiliki path yang hanya berbeda dalam huruf besar/kecil, normalisasi Unicode, atau titik dan spasi di akhir. Misalnya, `Read.md` dan `read.md` tidak dapat diunggah bersama-sama.

Batas-batas berikut berlaku:

| Yang dibatasi | Batas |
| ----- | ----- |
| Body permintaan | 200 MB. Body yang lebih besar mengembalikan `413` dengan jenis error `request_too_large`, bukan `400`. |
| Total ukuran file setelah didekompresi | 200 MB |
| Jumlah file | 5.000. Anthropic dapat menaikkan batas ini. |
| Kedalaman path | 12 tingkat, termasuk nama file dan folder tingkat atas yang membungkus arsip |
| Panjang path | 472 karakter, termasuk folder tingkat atas yang membungkus arsip |
| Panjang nama file | 255 karakter |
| Plugin dalam satu marketplace | 1.000, termasuk plugin yang tidak dicantumkan oleh API ini. Anthropic dapat menaikkan batas ini. |

Server juga melakukan pemeriksaan lain, sehingga unggahan yang mengikuti setiap aturan di bagian ini tetap dapat ditolak.

### File berulang

Pemindaian konten menolak versi yang file-filenya secara keseluruhan terekstrak menjadi lebih dari 50 kali ukuran arsip yang disimpan Anthropic untuknya. Anthropic dapat mengubah batas ini. Selama pemindaian konten aktif, unggahan file seperti itu mengembalikan `400`, dan `message`-nya menyatakan bahwa file-file tersebut terlalu berulang. Hapus atau persingkat file yang berulang, yang sering kali berupa file log atau file data.

### Nilai manifest dari file skill tingkat atas

`SKILL.md` tingkat atas menambahkan sesuatu ke manifest jika frontmatter-nya mendeklarasikan komponen plugin di bawah kunci manifest, seperti `commands` atau `mcpServers`:

* Server menggabungkan kunci-kunci tersebut ke dalam manifest, bersama dengan `description`, `version`, dan `license` dari frontmatter. Pengecualiannya adalah `hooks`, yang tetap berada pada skill.
* `name` dari frontmatter menjadi `displayName` manifest, dipotong menjadi 64 karakter pertamanya.
* `description` yang diambil manifest dari `SKILL.md` tersebut dipotong menjadi 500 karakter pertamanya.
* `plugin.json` yang berlaku di mana pun keduanya menetapkan nilai.

## Nilai yang tidak dikenali

Setiap nilai string di halaman ini dan di [Memecahkan masalah Plugins API](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting) (tipe komponen, `reach`, field pemindaian, `source` marketplace, kode error) dapat memperoleh nilai baru kapan saja. Perlakukan nilai yang tidak Anda kenali seperti string tak dikenal lainnya, alih-alih membuat proses gagal.

## Pembatasan laju

Batas-batas berikut berlaku untuk setiap organisasi:

| Permintaan | Batas |
| ----- | ----- |
| Baca: setiap endpoint `GET` di halaman ini dan validasi marketplace | **300 permintaan per menit** |
| Tulis: membuat plugin atau versi, mengubah versi yang disajikan, menghapus, mengatur atau menghapus pengaturan instalasi, dan memperbarui marketplace | **60 permintaan per menit** |
| Validasi marketplace, dihitung secara gabungan untuk kedua endpoint | 10 permintaan per menit, sebagai tambahan dari batas untuk operasi baca. Kedua batas diperiksa sebelum body permintaan dibaca. |

Batas-batas ini dihitung di seluruh kunci organisasi Anda dan terpisah dari batas Admin API lainnya milik organisasi Anda. Operasi baca yang meneruskan `organization_id` dihitung terhadap batas organisasi tempat kunci tersebut dibuat. Jika kunci tidak memiliki organisasi sendiri, operasi baca dihitung terhadap batas organisasi induk.

Permintaan yang melebihi batas mengembalikan **429 Too Many Requests** dengan header `retry-after`, yang memberikan jumlah detik untuk menunggu. Respons menyertakan header `anthropic-ratelimit-requests-*` untuk batas yang berlaku (pada validasi marketplace, batas 10 per menitnya; pada `429`, batas mana pun yang menolak permintaan tersebut).

Unggahan, perubahan versi yang disajikan, atau validasi juga dapat mengembalikan `429` dengan `retry-after` ketika layanan untuk sementara tidak memiliki kapasitas untuk permintaan lain, dan unggahan mengembalikan `429` ketika organisasi Anda telah melampaui laju pemindaian kontennya. Tangani semua kasus ini dengan cara yang sama: tunggu sesuai `retry-after`, lalu coba lagi. Terpisah dari batas-batas ini, kirim penulisan pengaturan instalasi untuk plugin yang sama satu per satu: ketika beberapa tiba bersamaan, sebagian dapat dijawab dengan `503` dan `x-should-retry: true`, dan permintaan tersebut aman untuk dikirim lagi setelah satu atau dua detik (lihat [Menetapkan pengaturan instalasi](https://platform.claude.com/docs/id/manage-claude/plugins-api#set-an-installation-setting)).

## Paginasi

Endpoint daftar menggunakan **kursor opak**. Permintaan pertama mengembalikan hingga `limit` baris ditambah kursor `next_page`. Teruskan kursor tersebut tanpa diubah sebagai parameter `page` pada permintaan berikutnya, dan ulangi hingga `next_page` bernilai `null`. Perlakukan string kursor sebagai opak: jangan mengurai, memodifikasi, atau membuatnya sendiri. [Mencantumkan plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#list-plugins) dapat mengembalikan halaman dengan baris yang lebih sedikit dari `limit` atau tanpa baris sama sekali sementara `next_page` masih terisi. Oleh karena itu, halaman yang pendek atau kosong belum tentu merupakan halaman terakhir. Di setiap SDK kecuali PHP, iterator daftar memperhitungkan hal ini. CLI juga memperhitungkan hal ini, kecuali dengan `--format raw`. Keduanya meminta halaman berikutnya selama `next_page` terisi. Di PHP dan cURL, minta setiap halaman sendiri dan teruskan `next_page`-nya sebagai `page`.

`limit` memiliki default 20 dan minimum 1. Maksimumnya adalah 100 untuk plugin, pengaturan instalasi, dan pembagian, serta 1.000 untuk versi dan marketplace. Setiap daftar diurutkan dari yang terbaru.

## Respons error

Respons error mengikuti bentuk standar yang didokumentasikan dalam [Error Claude API](https://platform.claude.com/docs/id/api/errors). Sertakan `request_id` dari body respons saat menghubungi dukungan.

| Status | Arti |
| ----- | ----- |
| 400 | Input tidak valid, atau operasi tidak berlaku untuk plugin atau marketplace ini (lihat bagian masing-masing endpoint). Juga dikembalikan untuk parameter kueri yang tidak dikenali oleh endpoint, dan untuk organisasi yang bukan organisasi Claude Enterprise (`this endpoint is not supported for this organization type`). Permintaan yang tidak mengirimkan beta `ce-plugins-2026-09-01` juga mengembalikan `400` jika header `anthropic-version`-nya tidak ada atau tidak valid. Permintaan seperti itu juga mengembalikan `400` jika mengirimkan beta yang tidak dikenali oleh API, beta yang tidak dapat diakses oleh organisasi Anda, atau dua beta yang saling bertentangan. |
| 401 | Header `x-api-key` tidak ada, atau kunci tidak dikenali. |
| 403 | Kunci tidak memiliki scope yang diperlukan, atau permintaan mengunggah ke plugin atau marketplace pribadi milik anggota, mengubah versi yang disajikannya, atau menetapkan default-nya. (Menghapus plugin milik anggota diizinkan.) |
| 404 | Sumber daya tidak ditemukan. Juga dikembalikan ketika API tidak diaktifkan untuk organisasi Anda, sehingga endpoint tampak seolah-olah tidak ada. |
| 409 | Sebuah nama sudah digunakan, `content_scan` suatu versi bernilai `processing`, atau ada unggahan yang bertentangan sedang berlangsung. |
| 413 | Body permintaan melebihi batas ukuran: 200 MB untuk unggahan, 32 MB untuk validasi marketplace. |
| 429 | “Rate limit” (batas laju) terlampaui. Lihat [Pembatasan laju](https://platform.claude.com/docs/id/manage-claude/plugins-api#rate-limiting). |
| 500 | Error internal. |
| 503 | Biasanya kegagalan sementara. Coba lagi dengan backoff, hingga batas yang Anda tentukan sendiri, jika permintaan aman untuk diulang (lihat daftar setelah tabel ini). Untuk penulisan pengaturan instalasi, lihat [Menetapkan pengaturan instalasi](https://platform.claude.com/docs/id/manage-claude/plugins-api#set-an-installation-setting). |

Setelah `500`, `503`, atau respons yang hilang, apa yang dapat Anda ulangi bergantung pada permintaannya:

* **Unggahan:** Unggahan tersebut mungkin sudah disimpan. Baca [Jika unggahan gagal](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#retrying-uploads) sebelum Anda mengirimkannya lagi.
* **Membaca, memvalidasi, mengubah versi yang disajikan, atau menetapkan pengaturan instalasi atau default marketplace:** Aman untuk diulang.
* **Menghapus plugin atau menghapus pengaturan instalasi:** Pengulangan mengembalikan `404` jika permintaan pertama berhasil. Perlakukan hal itu sebagai keberhasilan jika ID dalam permintaan sudah benar.

Ketika satu status memiliki beberapa penyebab yang perlu Anda tangani secara berbeda, error juga menyertakan `error.details.error_code`, serta `error.details.plugin_id` atau `error.details.plugin_version_id` ketika penyebabnya melibatkan salah satunya:

```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "...",
    "details": {
      "error_code": "plugin_name_taken",
      "plugin_id": "plugin_01Hq3vX8kZcN2mB7pR4tY9wL"
    }
  },
  "request_id": "req_018EeWyXxfu5pfWkrYcMdjWG"
}
```

| `error_code` | Status | Arti dan apa yang harus dilakukan |
| ----- | ----- | ----- |
| `plugin_name_taken` | 409 | Marketplace sudah memegang nama ini. `details.plugin_id` adalah plugin yang memegang nama tersebut, dan mungkin orang lain yang membuatnya. Untuk mengetahui siapa, [dapatkan plugin tersebut](https://platform.claude.com/docs/id/manage-claude/plugins-api#get-a-plugin) dan baca `created_by`-nya, yang bernilai `null` ketika tidak ada pembuat yang tercatat. Unggah versi ke plugin tersebut hanya jika itu adalah plugin yang ingin Anda perbarui. Jika tidak, atau ketika `plugin_id` tidak ada, unggah dengan nama lain. |
| `skill_name_taken` | 409 | Plugin berada di marketplace pustaka dan salah satu skill-nya memiliki nama yang sama dengan skill organisasi. `details.skill_name` menyebutkan namanya. Coba lagi dengan unggahan atau versi yang tidak memiliki skill dengan nama tersebut. Anda juga dapat menghapus skill organisasi di claude.ai. |
| `registration_pending` | 503 | File telah disimpan, tetapi skill plugin belum dapat disediakan untuk anggota. Lihat [Jika unggahan mengembalikan `registration_pending`](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#run-the-registration-again). |
| `scan_pending` | 409 | `content_scan` versi tersebut bernilai `processing`. Coba lagi setelah pemindaian selesai. |
| `scan_failed` | 400 | Pemindaian versi tersebut memblokirnya, sehingga versi tersebut tidak dapat disajikan (lihat [Pemindaian konten](https://platform.claude.com/docs/id/manage-claude/plugins-api#content-scanning)). Pilih versi lain atau lihat [Jika pemindaian memblokir suatu versi](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#if-the-scan-blocks-a-version). |
| `cmek_key_disabled`, `cmek_key_network_blocked` | 400 | Kunci enkripsi yang dikelola pelanggan milik organisasi Anda tidak tersedia. Lihat [Kunci enkripsi yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/plugins-api#customer-managed-encryption-keys). |
| `sandbox_egress_restricted` | 403 | Permintaan berasal dari sandbox tempat Claude menjalankan kode, dan sandbox tersebut memiliki akses jaringan yang dibatasi. Kirim permintaan dari luar sandbox. |
| `unsupported_charset` | 400 | Pada unggahan atau `validate_archive`, header `Content-Type` permintaan menyebutkan charset selain UTF-8, ISO-8859-1, atau US-ASCII. Kirim permintaan tanpa charset, atau dengan salah satu dari charset tersebut. |

Kode baru dapat ditambahkan. Perlakukan kode yang tidak Anda kenali sebagaimana Anda memperlakukan statusnya.

## Pemecahan masalah

Jika pemindaian konten memblokir suatu versi atau unggahan gagal, lihat [Memecahkan masalah Plugins API](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting).

## Event Activity Feed

Penulisan melalui API ini dicatat di Activity Feed Compliance API organisasi Anda (lihat [Mengkueri Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed)), dan diatribusikan ke kunci API sebagai `api_actor` yang membawa ID `apikey_`-nya. Aktor yang sama muncul di `created_by` pada plugin dan versi yang dibuat oleh kunci tersebut. Penulisan yang tidak mengubah field atau pengaturan apa pun tidak mencatat apa pun.

| Event | Dipancarkan ketika |
| ----- | ----- |
| `claude_plugin_created` | Plugin dibuat melalui unggahan (di sini atau di claude.ai) atau melalui permintaan publikasi yang diterima. Plugin yang dibuat melalui sinkronisasi Git hanya memancarkan `claude_plugin_version_created`. |
| `claude_plugin_version_created` | Sebuah versi disimpan. Versi yang disimpan melalui sinkronisasi Git diatribusikan ke `system_actor`. |
| `claude_plugin_updated` | Versi baru diunggah ke plugin yang sudah ada. |
| `claude_plugin_served_version_updated` | Versi yang disajikan berubah. |
| `claude_plugin_deleted` | Plugin dihapus secara tersendiri, di sini atau di claude.ai. |
| `plugin_installation_preference_updated` | Pengaturan instalasi ditetapkan atau dihapus. |
| `marketplace_created` | Unggahan pertama membuat marketplace pustaka. |
| `marketplace_updated` | Pengaturan instalasi default marketplace berubah, atau administrator atau pemilik memulai sinkronisasi di claude.ai. |
| `marketplace_deleted` | Marketplace dihapus di claude.ai bersama dengan plugin-pluginnya (tanpa event per plugin). |
| `claude_plugin_archive_accessed` | Arsip plugin milik anggota diunduh. Pencatatan tidak dijamin (lihat [Mengunduh file versi](https://platform.claude.com/docs/id/manage-claude/plugins-api#download-a-versions-files)). Tidak ada operasi baca lain melalui API ini yang dicatat. |
| `claude_plugin_security_scan_completed` | Pemindaian konten berakhir dengan `status: completed`, apa pun `assessment`-nya. Pemindaian yang berakhir `errored` tidak memancarkan event. |

ID plugin, versi, dan marketplace dalam event ini adalah ID yang sama dengan yang dikembalikan oleh API ini. Event juga dapat menyebutkan marketplace yang tidak dicantumkan oleh API ini, seperti marketplace berisi plugin yang dipublikasikan Anthropic. `plugin_installation_preference_updated` mengidentifikasi plugin berdasarkan `name` dan `marketplace_id`-nya, bukan `id`-nya. Dalam `claude_plugin_security_scan_completed`, `plugin_version` bukan ID versi, dan tidak ada field dari [versi plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#plugin-versions) yang sesuai dengannya.

Mengubah pengaturan instalasi default marketplace mencatat satu event `marketplace_updated`. Perubahan ini tidak mencatat event per plugin, meskipun nilai tingkat organisasi setiap plugin yang mewarisi default tersebut berubah.

Pembagian yang diberikan atau ditarik di claude.ai muncul di feed sebagai event `role_assignment_granted` dan `role_assignment_revoked`. API ini tidak melaporkan penghapusan: plugin yang dihapus tidak muncul di daftar berikutnya. Plugin yang dihapus melalui sinkronisasi Git, melalui penghapusan marketplace-nya (satu event `marketplace_deleted`), atau melalui penghapusan akun anggota atau organisasi tidak memancarkan event per plugin, jadi tampilkan ulang daftar inventaris lengkap secara berkala untuk mendeteksi penghapusan.

## Kunci enkripsi yang dikelola pelanggan

Jika organisasi Anda menggunakan [kunci enkripsi yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/cmek), file suatu versi dan lima field-nya dienkripsi dengan kunci tersebut: `display_name`, `description`, `manifest_version`, `release_notes`, dan `components`. Selama kunci tidak tersedia, hal-hal berikut berlaku:

* Pembacaan dan daftar biasanya tetap berhasil, dengan kelima field tersebut dikembalikan sebagai `null`. Field lainnya dikembalikan seperti biasa.
* Nilai `null` tersebut dapat muncul pada setiap plugin dan versi dalam respons, sehingga `null` di sana tidak menunjukkan bahwa tidak ada nilai yang dideklarasikan.
* Unduhan arsip, pembuatan, pembuatan versi, dan perubahan versi yang disajikan mengembalikan `400` dengan `cmek_key_disabled` atau `cmek_key_network_blocked`.
* Menghapus plugin di marketplace pustaka dapat mengembalikan `400 cmek_key_disabled`. Plugin tersebut kemudian tidak dihapus, karena skill-nya harus terlebih dahulu ditarik dari claude.ai dan hal itu memerlukan kunci tersebut. Pengaturan instalasi berfungsi seperti biasa.
* Permintaan mana pun di atas juga dapat mengembalikan `503` (lihat [Respons error](https://platform.claude.com/docs/id/manage-claude/plugins-api#error-responses)).

Memulihkan kunci akan menghilangkan semua kondisi ini.

## Lihat juga

<CardGroup cols={2}>
  <Card title="Kunci dan token Admin API" href="https://platform.claude.com/docs/id/manage-claude/admin-api-keys">
    Tempat pemilik utama Anda membuat kunci dengan scope tertentu.
  </Card>

  <Card title="Manajemen pengguna" href="https://platform.claude.com/docs/id/manage-claude/user-management">
    Endpoint grup yang menyediakan ID `rbac_group_` yang digunakan dalam pengaturan instalasi.
  </Card>

  <Card title="Activity Feed Compliance API" href="https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed">
    Tempat mengkueri event yang dipancarkan API ini.
  </Card>

  <Card title="API Analitik" href="https://platform.claude.com/docs/id/manage-claude/analytics-api">
    Pelaporan penggunaan plugin dan skill untuk Claude Enterprise.
  </Card>
</CardGroup>
