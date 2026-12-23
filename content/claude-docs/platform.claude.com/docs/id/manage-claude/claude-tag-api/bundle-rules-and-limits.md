---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 3c0118b0df25657cff8acc0549109e8dacaf127b9631fe4285bad02b71a4d258
---

---
title: Aturan dan batasan Claude Tag Bundle
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits
description: Aturan dan batasan untuk lampiran, instruksi, repositori, dan plugin Bundle, serta Bundle dan organisasi yang perubahannya ditolak oleh API.
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

Aturan ini berlaku saat Anda membaca atau mengubah [Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles). Untuk setiap kode error dan perbaikannya, gunakan [pemecahan masalah Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#errors).

Untuk kredensial dan entri domain, halaman ini hanya membahas [Bundle yang tidak dapat diubah oleh API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-ai-only) dan [organisasi dengan perubahan terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations). Untuk sisanya, lihat [Field dan aturan kredensial Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules) dan [Field dan aturan domain Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules).

## Objek Bundle

Objek Bundle menyimpan nama, deskripsi, dan instruksi Bundle. Objek ini tidak menyimpan akses yang diberikan oleh Bundle.

(See `beta_claude_tag_bundle` on `beta/organization/claude_tag/bundles` in [the API reference](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/bundles#beta_claude_tag_bundle).)

## Lampiran Bundle

Target Bundle mencatat satu Bundle yang dilampirkan ke satu channel Slack atau workspace Slack.

(See `beta_claude_tag_bundle_target` on `beta/organization/claude_tag/bundles/targets` in [the API reference](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/bundles/targets#beta_claude_tag_bundle_target).)

Aturan ini berlaku saat Anda [melampirkan Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#attach) atau [melepas Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#detach):

* **ID target:** ID ini bersifat opaque, dan tidak pernah sama dengan ID channel atau workspace itu sendiri. Bundle dan channel atau workspace yang sama selalu memiliki ID target yang sama, bahkan setelah Anda melepas dan melampirkannya kembali.
* **ID Bundle:** Target Bundle tidak menyimpan ID Bundle-nya, dan permintaan untuk target memerlukan kedua ID.
* **Melampirkan lagi:** Sebuah Bundle dilampirkan ke channel atau workspace paling banyak sekali. Permintaan berulang mengembalikan `200` dengan target Bundle yang sudah ada.
* **Melepas lagi:** Permintaan berulang mengembalikan `404`.
* **Pengaturan:** Tidak satu pun dari kedua permintaan mengubah pengaturan channel atau workspace.
* **Penyiapan on-call:** Kedua permintaan mengembalikan `400` untuk [Bundle on-call](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#on-call-bundle) dan untuk channel atau workspace yang dikelola oleh [penyiapan on-call](https://claude.com/docs/claude-tag/admins/setup-oncall).

Permintaan ini membaca satu target Bundle berdasarkan ID-nya dan ID Bundle-nya:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/targets/btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:targets retrieve \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --target-id btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH
  ```

  ```python Python
  client = anthropic.Anthropic()

  target = client.beta.organization.claude_tag.bundles.targets.retrieve(
      "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
      bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
  )

  print(target.type)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const target = await client.beta.organization.claudeTag.bundles.targets.retrieve(
    "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
    { bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  console.log(target.type);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var target = await client.Beta.Organization.ClaudeTag.Bundles.Targets.Retrieve(
      "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
      new() { BundleID = "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  Console.WriteLine(target.Type.Raw());
  ```

  ```go Go
  client := anthropic.NewClient()

  target, err := client.Beta.Organization.ClaudeTag.Bundles.Targets.Get(
  	context.Background(),
  	"btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
  	anthropic.BetaOrganizationClaudeTagBundleTargetGetParams{
  		BundleID: "capp_011CZkZjLP1cWxj5EtMmdgbq",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(target.Type)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.targets.TargetRetrieveParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = TargetRetrieveParams.builder()
          .bundleId("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .build();
      var target = client.beta().organization().claudeTag().bundles().targets()
          .retrieve("btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH", params);

      IO.println(target.type().asString());
  }
  ```

  ```php PHP
  $client = new Client();

  $target = $client->beta->organization->claudeTag->bundles->targets->retrieve(
      targetID: 'btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  echo "{$target->type}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  target_id = "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH"
  target = client.beta.organization.claude_tag.bundles.targets.retrieve(
    target_id,
    bundle_id: bundle_id
  )

  puts target.type
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  let client = Client::from_env()?;

  let params = TargetRetrieveParams::builder()
      .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .target_id("btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH")
      .build();
  let target = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .targets()
      .retrieve(params)
      .await?;

  println!("{}", target.kind());
  ```
</CodeGroup>

## Instruksi Bundle

Untuk mengubah instruksi Bundle, kirim `instructions` (csharp, go: `Instructions`) ke [Perbarui Bundle](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/bundles/update):

| Nilai dalam body JSON | Hasil |
| ----- | ----- |
| Teks | Mengganti instruksi tanpa pemangkasan |
| String kosong atau `null` | Mengosongkan instruksi |
| Tidak disertakan | Tidak mengubah apa pun |

Untuk mengosongkan instruksi, kirim string kosong, karena beberapa klien tidak menyertakan field `null` dalam permintaan.

Pembaruan mengembalikan `400` jika teks:

* Lebih panjang dari 10.000 byte (bukan karakter) UTF-8
* Tidak kosong tetapi tidak memiliki karakter yang terlihat, seperti teks yang hanya berisi spasi putih
* Berisi karakter tersembunyi, seperti karakter kontrol, karakter pemformatan arah, atau rangkaian karakter tak terlihat

Tab, line feed, dan carriage return tidak dihitung sebagai karakter tersembunyi.

API melewati pemeriksaan karakter terlihat dan tersembunyi jika teks identik dengan instruksi yang tersimpan.

[Sesi yang sedang berjalan](https://claude.com/docs/claude-tag/concepts/glossary#session) mempertahankan instruksi yang digunakan saat sesi dimulai.

Instruksi Bundle tidak pernah muncul dalam pengaturan channel atau workspace, bahkan saat Anda [membaca apa yang berlaku di sebuah channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/audit#read-what-applies).

Instruksi channel atau workspace memiliki [nilai yang diterima](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#accepted-values) yang berbeda. Misalnya, teks tanpa karakter yang terlihat akan mengosongkannya.

## Entri repositori

Daftar akses tulis Bundle ada di `repositories` (csharp, go: `Repositories`), dan daftar hanya-bacanya ada di `read_only_repositories` (java, php: `readOnlyRepositories`; csharp, go: `ReadOnlyRepositories`).

### Organisasi GitHub yang terhubung

Apa yang dianggap sebagai organisasi GitHub yang terhubung bergantung pada host-nya:

* **github.com:** Organisasi GitHub telah memasang GitHub App milik Claude dan terhubung di claude.ai.
* **Host GitHub Enterprise yang disiapkan di claude.ai:** Organisasi GitHub telah memasang GitHub App milik host tersebut.

Akun pribadi atau instalasi yang ditangguhkan tidak dihitung. Pada kedua host, GitHub App menjangkau repositori yang dicakup oleh instalasinya.

### Bentuk entri repositori

| Bentuk | Yang dirujuk | Daftar yang menerimanya |
| ----- | ----- | ----- |
| `owner/repo` | Satu repositori di github.com | Keduanya |
| `owner/*` | Setiap repositori yang dijangkau GitHub App di `owner` | Akses tulis |
| `host/owner/repo`, `host/owner/*` | Sama seperti `owner/repo` atau `owner/*`, di host GitHub Enterprise | Akses tulis |

Dalam bentuk-bentuk ini, `owner` adalah organisasi GitHub, dan `host` tidak pernah `github.com`. Entri `owner/*` juga mencakup repositori yang dijangkau GitHub App di organisasi GitHub tersebut di kemudian hari.

### Pembacaan repositori

[Ambil Repositori Bundle](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/bundles/repositories/retrieve) mengembalikan kedua daftar tanpa paginasi. Daftar tersebut mengikuti aturan berikut:

* Repositori dengan akses tulis hanya muncul di daftar akses tulis.
* Entri menggunakan nama yang dimiliki GitHub pada saat permintaan, sehingga entri berubah ketika repositori atau organisasi GitHub diganti namanya.
* Setiap daftar diurutkan berdasarkan code point Unicode, tanpa memperhatikan huruf besar/kecil.

### Pembaruan repositori

[Perbarui Repositori Bundle](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/bundles/repositories/update) menerima satu daftar atau keduanya. Permintaan ini menghapus setiap entri yang tidak Anda sertakan dalam daftar yang Anda kirim, termasuk entri yang ditambahkan di claude.ai. Jika Anda menyimpan salinan daftar sendiri, baca daftar saat ini terlebih dahulu dan gabungkan entri yang ingin dipertahankan.

| Nilai dalam body JSON | Hasil |
| ----- | ----- |
| Daftar entri | Mengganti daftar, mengabaikan urutan, huruf besar/kecil, dan pengulangan |
| Daftar kosong atau `null` | Mengosongkan daftar |
| Tidak disertakan | Tidak mengubah apa pun dalam daftar tersebut |

Untuk mengosongkan daftar, kirim daftar kosong milik klien Anda:

* **Daftar akses tulis:** `[]` (go: `[]string{}`; java: `List.of()`; cli: `--repository '[]'`)
* **Daftar hanya-baca:** `[]` (go: `[]string{}`; java: `List.of()`; cli: `--read-only-repository '[]'`)

Mengosongkan daftar tidak mengakhiri [akses yang tersisa setelah penghapusan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#access-that-a-removal-leaves). Pembaruan juga menjangkau sesi yang sedang berjalan, tetapi tidak seketika.

Entri yang ditambahkan adalah entri yang tidak dikembalikan oleh pembacaan saat ini dalam daftar yang sama. Mempersempit `acme/*` menjadi `acme/api` menambahkan sebuah entri. Begitu pula dengan mengirim nama yang hanya dikembalikan oleh pembacaan sebelumnya.

Jika API menolak entri mana pun, API tidak menyimpan apa pun. Entri harus mengikuti aturan berikut:

* Setiap entri yang ditambahkan harus berada di organisasi GitHub yang terhubung. Jika entri merujuk pada satu repositori, GitHub App harus menjangkau repositori tersebut.
* Daftar akses tulis tidak boleh berisi `owner/*` sekaligus repositori dari pemilik yang sama.
* Daftar hanya-baca tidak boleh merujuk repositori yang dicakup oleh daftar akses tulis dalam permintaan yang sama.
* Jika Anda hanya mengirim satu daftar, entri yang ditambahkan tidak boleh mencakup repositori yang disimpan Bundle di daftar lainnya. Untuk memindahkan repositori, kirim kedua daftar.

### Akses yang tersisa setelah penghapusan

Setelah Anda menghapus repositori dari sebuah daftar, Claude dapat mempertahankan akses dengan cara-cara berikut:

* **Kedua jenis akses:** Seseorang dapat memberikan akses tulis sekaligus hanya-baca ke repositori di claude.ai. Jika Anda menghapusnya hanya dari daftar akses tulis, repositori tersebut muncul di daftar hanya-baca. Untuk menghapus kedua jenis akses, kirim kedua daftar tanpa repositori tersebut.
* **Bundle lain:** Sesi dapat menulis ke repositori jika salah satu Bundle-nya memberikan akses tulis, bahkan ketika Bundle lain hanya memberikan akses hanya-baca. Hal ini termasuk [Bundle yang dikelola Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-tag-managed), seperti Bundle milik channel itu sendiri.
* **Sesi yang sedang berjalan:** Sesi mempertahankan apa yang telah disalinnya dari repositori.
* **Akses yang tidak tercantum:** Bundle mempertahankan setiap [akses yang tidak dicantumkan dalam daftar](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#unlisted-access).

### Akses yang tidak dicantumkan dalam daftar

Pembacaan repositori Bundle tidak mencantumkan jenis-jenis akses berikut:

| Akses | Mengapa penting |
| ----- | ----- |
| Ke repositori akun pribadi | Dapat berupa akses tulis |
| Melalui host GitHub Enterprise yang menggunakan port selain 443 atau disiapkan dua kali | Dapat berupa akses tulis |
| Ke organisasi GitHub yang telah diputuskan koneksinya | Dapat berfungsi dan dicantumkan lagi jika koneksi kembali |
| Ke repositori yang tidak lagi dijangkau GitHub App | Dapat berfungsi dan dicantumkan lagi jika repositori kembali |

Akses ini tetap ada di Bundle bahkan ketika Anda mengosongkan kedua daftar, jadi ubahlah di claude.ai. Satu-satunya pengecualian adalah menambahkan `owner/*` akan menghapus akses ke repositori yang tidak lagi dijangkau GitHub App di organisasi GitHub tersebut.

## Repositori yang diganti namanya

Salinan daftar yang Anda simpan sendiri dapat berisi nama yang telah berubah di GitHub. API menolak nama lama tersebut, dengan pengecualian jika ada hal lain yang telah mengambil nama itu. [Ketika nama lama diterima](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#old-name-not-refused), nama tersebut dapat memberikan akses ke repositori yang berbeda.

Error bergantung pada apa yang berubah:

* **Repositori diganti namanya:** Permintaan mengembalikan `400` dengan `repository_renamed`.
* **Repositori dipindahkan ke organisasi GitHub terhubung lainnya:** Permintaan dapat mengembalikan error yang sama.
* **Organisasi GitHub diganti namanya:** Entri `owner/*` lamanya mengembalikan `repository_not_available`.

Dengan `repository_renamed`, field `error.details.current_names` memetakan setiap nama lama ke nama saat ini. Perbarui daftar Anda dan kirim lagi.

### Nama yang tersimpan

Bundle menyimpan nama setiap repositori sesuai perubahan terakhir pada daftar yang memuatnya. Nama yang tersimpan tersebut memengaruhi [kapan nama lama diterima](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#old-name-not-refused). Permintaan berikut tidak memperbarui nama yang tersimpan:

* Permintaan yang tidak mengubah apa pun
* Permintaan yang hanya menghapus entri, jika organisasi Anda menyimpan data di luar AS
* Permintaan yang hanya menghapus entri, jika organisasi Anda menggunakan, mungkin menggunakan, atau tidak dapat diperiksa terkait penggunaan [customer-managed encryption key](https://platform.claude.com/docs/id/manage-claude/cmek) (CMEK)

### Ketika repositori lain mengambil nama tersebut

Misalkan Bundle berisi `acme/api`. Repositori tersebut diganti namanya menjadi `acme/api-v1`, dan repositori lain mengambil nama `acme/api`. Hasilnya bergantung pada daftar akses tulis yang Anda kirim:

| Daftar yang Anda kirim | Hasil |
| ----- | ----- |
| `["acme/api"]` | Mengembalikan `repository_renamed`, dengan `acme/api` dipetakan ke `acme/api-v1` |
| `["acme/api-v1"]` | Tidak mengubah apa pun |
| `["acme/api", "acme/api-v1"]` | Memberikan akses ke kedua repositori |

Untuk memberikan akses hanya ke repositori yang mengambil nama tersebut, kirim kedua entri dalam satu permintaan. Kemudian, kirim `["acme/api"]` pada permintaan berikutnya.

### Kapan nama lama diterima

Misalkan repositori atau organisasi GitHub lain telah mengambil nama lama, dan Anda diizinkan untuk menambahkannya. API menerima nama tersebut dalam kasus-kasus berikut:

* Anda juga mengirim nama saat ini dari repositori yang diganti namanya.
* Daftar yang memuat repositori berubah setelah penggantian nama, sehingga Bundle menyimpan nama baru.
* Repositori diganti namanya dua kali tanpa pembaruan pada [nama yang tersimpan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#stored-names) di antaranya, dan Anda mengirim nama tengahnya.
* Repositori dihapus atau dipindahkan.
* Entri berupa `owner/*`, dan organisasi GitHub terhubung lainnya mengambil nama tersebut.

Permintaan tersebut kemudian memiliki dua efek:

* Memberikan akses ke apa pun yang mengambil nama tersebut.
* Menghapus dari Bundle repositori atau organisasi GitHub yang diganti namanya yang tidak Anda sertakan.

## Entri plugin

Plugin Bundle ada di `plugin_ids` (java: `pluginIds`; csharp: `PluginIds`; php: `pluginIDs`; go: `PluginIDs`).

[Plugins API](https://platform.claude.com/docs/id/manage-claude/plugins-api) mengembalikan ID plugin organisasi Anda sebagai daftar berpaginasi. API ini tidak tersedia untuk organisasi yang mengaktifkan kesiapan HIPAA.

### Pembacaan plugin

[Ambil Plugin Bundle](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/bundles/plugins/retrieve) mengembalikan semua yang disimpan Bundle, tanpa paginasi. Permintaan ini tidak menunjukkan apakah plugin dimuat. Daftar dapat berisi entri-entri berikut, yang dapat Anda kirim kembali tanpa perubahan:

* Plugin yang disembunyikan dari anggota setelah ditambahkan
* Plugin yang berhenti dimuat karena dihapus, ditahan oleh pemindaian konten, atau disembunyikan bersama marketplace-nya
* Entri yang disimpan melalui claude.ai yang bukan ID plugin

### Pembaruan plugin

[Perbarui Plugin Bundle](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/bundles/plugins/update) menghapus setiap plugin yang tidak Anda sertakan, dan Anda tidak selalu dapat menambahkan kembali [plugin yang dihapus](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#removed-plugins).

Jika Anda menyimpan salinan daftar sendiri, baca daftar saat ini terlebih dahulu dan gabungkan plugin yang ditambahkan sejak permintaan terakhir Anda. Daftar dapat berubah di antara permintaan Anda dalam kasus-kasus seperti berikut:

* Seseorang mengeditnya di claude.ai, yang tidak dicegah oleh [mode hanya-baca](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode).
* Seseorang menghubungkan kredensial. Untuk beberapa layanan, claude.ai kemudian menambahkan plugin Anthropic untuk layanan tersebut.

Body permintaan hanya menerima `plugin_ids` (java: `pluginIds`; csharp: `PluginIds`; php: `pluginIDs`; go: `PluginIDs`), dan field lain apa pun mengembalikan `400`.

| Nilai dalam body JSON | Hasil |
| ----- | ----- |
| Daftar ID | Mengganti daftar, mengabaikan pengulangan |
| Daftar kosong atau `null` | Mengosongkan daftar |
| Tidak disertakan | Tidak mengubah apa pun |

Untuk mengosongkan daftar, kirim `[]` (go: `[]string{}`; java: `List.of()`; cli: `--plugin-id '[]'`).

Pembaruan tidak dapat mengubah urutan plugin. Plugin yang Anda pertahankan tetap dalam urutan yang ada, dan plugin yang ditambahkan mengikutinya sesuai urutan yang Anda kirim.

Sesi yang dimulai setelah pembaruan menggunakan daftar baru. Sesi yang tetap berjalan tidak mendapatkan plugin yang ditambahkan, dan mungkin mempertahankan plugin yang dihapus.

### Syarat untuk menambahkan plugin

Plugin yang ditambahkan adalah plugin yang belum dimiliki Bundle. API hanya memeriksa plugin yang ditambahkan, dan tidak menyimpan apa pun jika menolak salah satunya. [Organisasi dengan perubahan terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations) mungkin tidak dapat menambahkan plugin apa pun.

Permintaan mengembalikan `400` dengan `plugin_not_available` kecuali setiap plugin yang ditambahkan memenuhi semua syarat berikut:

* **Pemilik:** Organisasi Anda memiliki plugin tersebut, atau Anthropic menerbitkannya. Anda tidak dapat menambahkan plugin milik anggota sendiri.
* **Marketplace:** Jika plugin berasal dari marketplace yang diterbitkan Anthropic, organisasi Anda tidak menyembunyikan marketplace tersebut.
* **Persetujuan:** Beberapa plugin dari marketplace Anthropic juga memerlukan marketplace ditambahkan atau plugin disetujui di claude.ai terlebih dahulu.
* **Pemindaian:** [Pemindaian konten](https://platform.claude.com/docs/id/manage-claude/plugins-api#content-scanning) tidak menahan plugin tersebut.
* **Grup:** Tidak ada grup anggota yang memiliki [pengaturan instalasi](https://platform.claude.com/docs/id/manage-claude/plugins-api#installation-settings) sendiri untuk plugin tersebut.
* **Pengaturan plugin:** Tidak ada administrator yang menyetel plugin ke `not_available`.
* **Default marketplace:** Jika plugin tidak memiliki pengaturan tingkat organisasi, tidak ada administrator yang menyetel default marketplace-nya ke `not_available`.
* **Skill:** Organisasi Anda tidak menonaktifkan skill di claude.ai. Plugin yang diterbitkan Anthropic untuk Claude Tag dikecualikan.

Pengaturan plugin juga dapat menampilkan `not_available` karena tidak ada yang memilih pengaturan. Hal tersebut tidak mencegah Anda menambahkan plugin.

### Plugin yang dihapus

API dapat memulihkan plugin yang dihapus hanya jika organisasi Anda tidak memiliki [pembatasan perubahan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations). Plugin juga harus tetap memenuhi [syarat untuk menambahkan plugin](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#plugins-you-can-add).

Untuk memenuhinya, Anda mungkin perlu mengosongkan pengaturan `not_available` atau pengaturan grup plugin tersebut, yang dapat membuatnya tersedia bagi lebih banyak anggota. Catat pengaturan tersebut sebelum Anda mengosongkannya, dan pulihkan setelah plugin kembali ada di setiap Bundle.

## Batas Bundle

Batas-batas ini mencakup repositori dan plugin. Aturan untuk [instruksi Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#instructions) mencakup batas ukuran.

### Batas repositori

Batas-batas ini hanya berlaku untuk [pembaruan repositori](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#what-you-can-send) yang menambahkan entri. Permintaan yang melebihi salah satunya mengembalikan `400` dengan `repository_limit_exceeded`.

| Batas | Nilai |
| ----- | ----- |
| Entri berbeda dalam daftar yang Anda tambahi entri | 1.000 |
| Organisasi GitHub dan akun pribadi tempat Bundle memiliki akses | 32 |
| Repositori yang disebut secara individual dengan akses tulis dalam satu organisasi GitHub atau akun pribadi | 5.000 |
| Repositori hanya-baca dalam satu organisasi GitHub atau akun pribadi | 5.000 |

Entri `owner/*` dihitung satu kali terhadap batas 1.000. Batas lainnya juga menghitung [akses yang tidak dicantumkan dalam daftar](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#unlisted-access).

Bundle yang diisi di claude.ai dapat memiliki lebih dari 1.000 entri dalam sebuah daftar. Anda dapat membaca daftar tersebut, mengirimnya kembali, dan menghapus entri darinya. Untuk menambahkan entri, kurangi daftar menjadi 1.000 dalam permintaan yang sama.

### Batas plugin

| Batas | Nilai | Saat mencapai batas |
| ----- | ----- | ----- |
| ID berbeda dalam permintaan yang menambahkan plugin | 200 | Permintaan dengan jumlah lebih mengembalikan `400` dengan `plugin_limit_exceeded`. |
| Plugin yang dimuat sesi di seluruh Bundle-nya | 200 | Sesi tidak memuat plugin lagi. |

Anda tetap dapat mengirim kembali daftar yang lebih panjang dari 200 tanpa perubahan atau dalam bentuk yang dipersingkat.

## Bundle yang tidak dapat diubah oleh API

Isi Bundle adalah instruksi, repositori, plugin, kredensial, dan entri domainnya. Isi beberapa Bundle hanya dapat diubah di claude.ai, jadi mintalah bantuan seseorang [yang dapat mengubah Bundle di claude.ai](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#who-can-change).

### Bundle on-call

Bundle on-call adalah Bundle yang dilampirkan claude.ai sebagai bagian dari [penyiapan on-call](https://claude.com/docs/claude-tag/admins/setup-oncall). Anda dapat mencantumkan dan membacanya. Mengubah isinya mengembalikan `400` dengan `bundle_on_call`.

### Bundle dengan lampiran yang tidak didukung

API dapat mengubah Bundle yang dilampirkan ke channel, pesan langsung grup, workspace, atau default Slack Anda (halaman **Slack** Claude Tag di claude.ai). [Aturan channel](https://claude.com/docs/claude-tag/admins/attach-to-scope#attach-a-bundle-to-channels-by-name), yang menerapkan Bundle ke channel berdasarkan nama, juga tidak mencegah perubahan.

Sebagian besar lampiran lain tidak didukung, seperti lampiran ke proyek atau ke Enterprise Grid secara keseluruhan. Anda dapat menghapus kredensial Bundle semacam itu, tetapi perubahan lain apa pun pada isinya mengembalikan `400` dengan `bundle_attachment_not_supported`.

Sebagian besar lampiran yang tidak didukung tidak memiliki target Bundle, sehingga daftar target Bundle mungkin tidak menampilkannya.

### Bundle yang dikelola Claude Tag

API tidak mencantumkan Bundle yang dikelola Claude Tag untuk dirinya sendiri, dan permintaan untuk Bundle tersebut mengembalikan `404`. Salah satu contohnya adalah Bundle milik channel itu sendiri, yang dibuat Claude Tag untuk sebuah channel dan diubah orang-orang di claude.ai.

### Siapa yang dapat mengubah Bundle di claude.ai

Pemilik organisasi dan [admin Claude Tag](https://claude.com/docs/claude-tag/concepts/glossary#claude-tag-admin) membuat, mengedit, dan menghapus Bundle. Hanya pemilik organisasi yang dapat menghapus Bundle yang diterapkan oleh aturan channel. [Pengelola channel](https://claude.com/docs/claude-tag/concepts/glossary#channel-manager) dan anggota on-call dapat melakukan perubahan terbatas pada beberapa Bundle.

## Organisasi dengan perubahan terbatas

Beberapa organisasi Claude tidak dapat menambahkan repositori, plugin, kredensial, atau entri domain ke Bundle. Organisasi tersebut mungkin tidak dapat menambahkan kembali apa yang telah dihapus. Respons bergantung pada organisasi Anda dan pada permintaan:

* **Mengganti repositori atau plugin:** Gunakan kolom pada tabel berikut sesuai apakah permintaan menambahkan atau hanya menghapus.
* **Menambahkan atau memperbarui kredensial atau entri domain:** Gunakan kolom untuk permintaan yang menambahkan, bahkan jika permintaan mempersempit atau memblokir akses.
* **Menghapus kredensial atau entri domain:** Pembatasan ini tidak mencegahnya, meskipun organisasi yang menggunakan CMEK dapat menerima `403`.

Jika lebih dari satu baris menggambarkan organisasi Claude Anda, baris pertama yang cocok menentukan responsnya.

| Organisasi Anda | Permintaan yang menambahkan | Permintaan yang hanya menghapus |
| ----- | ----- | ----- |
| Memiliki konfigurasi kepatuhan yang dibatasi, seperti retensi data nol (zero data retention) | `403` `compliance_configuration_restricted` | `403` yang sama, seperti untuk setiap `POST` |
| Menggunakan [kunci enkripsi yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/cmek) (CMEK) | `403` `compliance_configuration_restricted`, `400` `cmek_operation_unsupported`, atau `400` `cmek_not_ruled_out` | Dapat mengembalikan `403` |
| Disetujui untuk CMEK atau memiliki penyiapan di mana Anthropic tidak dapat memastikan tidak adanya kunci semacam itu | `400` `cmek_not_ruled_out` | Diizinkan |
| Menyimpan datanya di luar AS | `503` pada setiap percobaan | Diizinkan |
| Tidak diaktifkan untuk menjalankan sesi Claude di cloud | Dapat mengembalikan `403` `remote_sessions_not_enabled` | Diizinkan |

Permintaan yang menambahkan sekaligus menghapus akan ditolak seluruhnya. Pemeriksaan ini tidak berlaku untuk pembacaan, tetapi organisasi yang menggunakan CMEK dapat menerima `403` tanpa `error_code` pada permintaan apa pun. Untuk mengetahui apa yang dapat diubah oleh organisasi Anda, tanyakan kepada tim akun Anthropic Anda.
