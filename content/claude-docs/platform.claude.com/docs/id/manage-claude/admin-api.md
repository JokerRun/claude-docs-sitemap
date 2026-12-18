---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/admin-api
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 80cc2fa7674b368a9436d85a2157ae739a2e7aa46ccf26389b5bee5a1685cf8e
---

---
title: Admin API
url: https://platform.claude.com/docs/id/manage-claude/admin-api
description: Kelola anggota organisasi, workspace, undangan, dan kunci API secara terprogram dengan Admin API, menggunakan kunci Admin API, token OAuth `org:admin`, atau kunci personal maupun kunci akun layanan.
---

[Admin API](https://platform.claude.com/docs/id/api/organization) memungkinkan Anda mengelola anggota, workspace, undangan, dan kunci API organisasi Anda secara terprogram, alih-alih secara manual di [Claude Console](https://platform.claude.com/).

## Ketersediaan

Admin API tersedia untuk organisasi Claude Console dan Claude Enterprise.

<Tip>
  Admin API tidak tersedia untuk organisasi pada paket Team claude.ai, dan akun Claude Console individu tidak dapat membuat kunci Admin API.
</Tip>

Jika perusahaan Anda memiliki organisasi Claude Console, Anda dapat menggunakan Admin API dengan organisasi tersebut; lihat halaman [Kunci dan token Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api-keys). Akun Console individu harus terlebih dahulu menyiapkan organisasi di halaman [Pengaturan organisasi](https://platform.claude.com/settings/organization) (`platform.claude.com/settings/organization`) di Claude Console.

Organisasi Claude Enterprise (claude.ai) memanggil Admin API dengan kunci Admin API Enterprise yang dibuat di claude.ai. Dari halaman ini, hanya endpoint anggota, undangan, dan [info organisasi](https://platform.claude.com/docs/id/manage-claude/admin-api#accessing-organization-info) yang berlaku untuk mereka. Di luar halaman ini, mereka juga dapat memanggil API dan endpoint berikut:

* [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api), yang masih dalam tahap beta dan memerlukan kunci dengan scope `read:analytics`.
* Endpoint khusus Enterprise: grup, pembacaan peran kustom, [Spend Limits API](https://platform.claude.com/docs/id/manage-claude/spend-limits-api), dan [API Plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api).
* [Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api), [endpoint tag proyek](https://platform.claude.com/docs/id/manage-claude/project-tags), dan [Claude Code Managed Settings API](https://platform.claude.com/docs/id/api/beta/organization/claude_code/managed_settings), yang khusus Enterprise dan masih dalam tahap beta.
* [Endpoint allowlist IP](https://platform.claude.com/docs/id/manage-claude/ip-allowlist-api), yang masih dalam tahap beta dan juga tersedia untuk organisasi Claude Console.

Untuk anggota, undangan, grup, dan peran kustom, lihat [Manajemen pengguna](https://platform.claude.com/docs/id/manage-claude/user-management).

[Platform cloud](https://platform.claude.com/docs/id/manage-claude/admin-api#cloud-platforms) mencantumkan endpoint yang dapat Anda panggil di Claude Models on Google Cloud (Anthropic managed) dan Claude Platform on AWS.

## Autentikasi

Admin API menerima salah satu dari tiga kredensial berikut:

* **Kunci Admin API Console** (diawali dengan `sk-ant-admin...`) yang dikirim dalam header `x-api-key` atau header `authorization: Bearer`. Hanya anggota organisasi dengan peran admin yang dapat membuatnya. Lihat [Kunci dan token Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api-keys).
* **Bearer token OAuth** dengan scope `org:admin` yang dikirim dalam header `authorization: Bearer`. Pengguna memerlukan peran admin untuk memperolehnya. Lihat [Token bearer OAuth](https://platform.claude.com/docs/id/manage-claude/admin-api#oauth-bearer-token). Untuk peran yang diperlukan akun layanan, lihat [Batas izin](https://platform.claude.com/docs/id/manage-claude/wif-reference#permission-boundaries) di halaman referensi Workload Identity Federation (WIF).
* **Kunci personal** atau **kunci akun layanan** dengan scope organisasi, yang dikirim dalam header `x-api-key` atau header `authorization: Bearer`. Kunci tersebut memiliki izin yang sama dengan akun yang tertaut. Lihat [Jenis kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) di halaman kunci API pengembang.

Kunci Admin API mencakup sebagian besar endpoint, tetapi endpoint akun layanan, penerbit federasi, dan aturan federasi hanya menerima token OAuth `org:admin`. Contoh berikut memanggil [endpoint info organisasi](https://platform.claude.com/docs/id/manage-claude/admin-api#accessing-organization-info) dengan token OAuth dan dengan kunci Admin API.

SDK mengekspos endpoint di halaman ini di bawah `client.organization` (csharp, go: `client.Organization`; java, rust: `client.organization()`; php: `$client->organization`), dan CLI `ant` di bawah `ant organization`. Contoh-contoh di halaman ini menggunakan klien default, yang membaca kunci Admin API dari `ANTHROPIC_API_KEY` atau token bearer OAuth dari `ANTHROPIC_AUTH_TOKEN`. Komentar di setiap contoh daftar menyatakan apakah contoh tersebut mengambil halaman berikutnya atau hanya membaca halaman pertama. Untuk parameter dan respons setiap endpoint, lihat [referensi Admin API](https://platform.claude.com/docs/id/api/organization).

### Token bearer OAuth

Anda memerlukan versi terbaru CLI `ant`. Untuk menginstalnya, lihat [Instalasi](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#installation) di panduan memulai cepat CLI.

Tidak seperti proses masuk biasa yang berlaku dalam satu workspace, proses masuk admin dapat membuat perubahan di seluruh organisasi Anda.

Perintah berikut mengubah variabel lingkungan, jadi jalankan perintah tersebut di shell yang Anda khususkan untuk administrasi. Perintah ini menampilkan daftar profil Anda, menghapus pengaturan `ANTHROPIC_API_KEY`, masuk dengan profil terpisah yang memiliki cakupan `org:admin`, lalu mengekspor token. Flag `--admin` pada perintah `ant auth login` menambahkan cakupan `org:admin` ke cakupan yang sudah diminta oleh proses masuk.

Proses masuk ini juga menjadikan profil `admin` sebagai profil aktif CLI. Shell Anda yang lain juga menggunakannya. Hingga Anda beralih kembali, klien di shell tersebut yang menggunakan profil aktif, seperti CLI `ant`, dapat berjalan sebagai admin.

```bash CLI
# Tampilkan daftar profil Anda. Tanda bintang menandai profil yang aktif.
# Catat profil tersebut agar Anda dapat beralih kembali nanti:
ant profile list

# Hapus variabel kunci API.
# Selama variabel tersebut disetel, SDK dan CLI menggunakan kunci tersebut, bukan token:
unset ANTHROPIC_API_KEY

ant auth login --profile admin --admin
export ANTHROPIC_AUTH_TOKEN=$(ant auth print-credentials \
  --profile admin --access-token)
```

Di shell ini, SDK dan CLI `ant` mengirimkan token yang diekspor pada setiap panggilan, apa pun profil yang aktif.

Untuk webhook organisasi, masuklah dengan cara lain, seperti yang dijelaskan di bagian [Masuk untuk webhook organisasi](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#sign-in-for-organization-webhooks).

Panggil Admin API dengan token yang telah diekspor:

<CodeGroup>
  ```bash cURL
  curl --fail-with-body -sS "https://api.anthropic.com/v1/organizations/me" \
    -H "authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization retrieve
  ```

  ```python Python
  client = anthropic.Anthropic()

  organization = client.organization.retrieve()

  print(f"id: {organization.id}")
  print(f"name: {organization.name}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const organization = await client.organization.retrieve();

  console.log(`id: ${organization.id}`);
  console.log(`name: ${organization.name}`);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var organization = await client.Organization.Retrieve();

  Console.WriteLine($"id: {organization.ID}");
  Console.WriteLine($"name: {organization.Name}");
  ```

  ```go Go
  client := anthropic.NewClient()

  organization, err := client.Organization.Get(context.Background())
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", organization.ID)
  fmt.Printf("name: %s\n", organization.Name)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var organization = client.organization().retrieve();

  IO.println("id: " + organization.id());
  IO.println("name: " + organization.name());
  ```

  ```php PHP
  $client = new Client();

  $organization = $client->organization->retrieve();

  echo "id: {$organization->id}\n";
  echo "name: {$organization->name}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  organization = client.organization.retrieve

  puts "id: #{organization.id}"
  puts "name: #{organization.name}"
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  let client = Client::from_env()?;

  let params = OrganizationRetrieveParams::new();
  let organization = client.organization().retrieve(params).await?;

  println!("id: {}", organization.id);
  println!("name: {}", organization.name);
  ```
</CodeGroup>

Token di `ANTHROPIC_AUTH_TOKEN` berumur pendek, dan tidak ada yang memperbaruinya di sana. Ketika permintaan mulai mengembalikan 401, ikuti langkah-langkah berikut:

1. Jalankan ulang perintah `export`, yang akan mendapatkan token baru jika token lama sudah kedaluwarsa.
2. Jika permintaan masih mengembalikan 401, masuk lagi dengan perintah `ant auth login` yang sama dengan yang Anda gunakan, lalu jalankan ulang perintah `export`.

Setelah Anda menyelesaikan pekerjaan admin, batalkan perubahan yang dibuat oleh perintah masuk. Apa yang harus dijalankan untuk profil aktif bergantung pada apakah Anda memiliki profil selain profil yang Anda gunakan untuk masuk:

* **Anda memiliki profil lain:** Beralih kembali ke profil yang aktif sebelum Anda masuk. Jika profil tersebut adalah `default`, jalankan `ant profile activate default`.
* **Anda tidak memiliki profil lain:** `ant auth logout --all` mencabut token di server dan menghapus setiap profil dan kredensial. Jalankan perintah ini agar profil yang Anda gunakan untuk masuk tidak tetap menjadi profil yang aktif.

Jika Anda beralih kembali, profil yang Anda gunakan untuk masuk tetap menyimpan kredensialnya di disk. Jika Anda tidak akan memerlukan kredensial tersebut untuk sesi admin berikutnya, jalankan `ant auth logout --profile` dengan nama profil tersebut, seperti `admin`. Perintah itu mencabut tokennya di server dan menghapus kredensialnya.

Perintah `unset` dan `export` hanya mengubah variabel lingkungan di shell tempat Anda menjalankannya. Untuk membatalkannya, lakukan salah satu dari berikut ini:

* Tutup shell tersebut.
* Untuk tetap menggunakan shell tersebut, hapus pengaturan `ANTHROPIC_AUTH_TOKEN`, dan atur kembali `ANTHROPIC_API_KEY` jika Anda menggunakannya.

Untuk CI dan beban kerja non-interaktif lainnya, buat token dengan Workload Identity Federation alih-alih login secara interaktif. Lihat [Mengelola WIF dengan Admin API](https://platform.claude.com/docs/id/manage-claude/wif-admin-api#workload-ci-and-automation).

### Kunci Admin API

Untuk membuat kunci Admin API sesuai jenis organisasi Anda, lihat [Kunci dan token Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api-keys).

<CodeGroup>
  ```bash cURL
  curl --fail-with-body -sS "https://api.anthropic.com/v1/organizations/me" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization retrieve
  ```

  ```python Python
  client = anthropic.Anthropic()

  organization = client.organization.retrieve()

  print(f"id: {organization.id}")
  print(f"name: {organization.name}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const organization = await client.organization.retrieve();

  console.log(`id: ${organization.id}`);
  console.log(`name: ${organization.name}`);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var organization = await client.Organization.Retrieve();

  Console.WriteLine($"id: {organization.ID}");
  Console.WriteLine($"name: {organization.Name}");
  ```

  ```go Go
  client := anthropic.NewClient()

  organization, err := client.Organization.Get(context.Background())
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", organization.ID)
  fmt.Printf("name: %s\n", organization.Name)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var organization = client.organization().retrieve();

  IO.println("id: " + organization.id());
  IO.println("name: " + organization.name());
  ```

  ```php PHP
  $client = new Client();

  $organization = $client->organization->retrieve();

  echo "id: {$organization->id}\n";
  echo "name: {$organization->name}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  organization = client.organization.retrieve

  puts "id: #{organization.id}"
  puts "name: #{organization.name}"
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = OrganizationRetrieveParams::new();
  let organization = client.organization().retrieve(params).await?;

  println!("id: {}", organization.id);
  println!("name: {}", organization.name);
  ```
</CodeGroup>

## Cara kerja Admin API

Lakukan autentikasi dengan kredensial apa pun dari [Autentikasi](https://platform.claude.com/docs/id/manage-claude/admin-api#authentication), lalu kelola sumber daya berikut:

* Anggota organisasi dan perannya
* Undangan organisasi
* Workspace dan anggotanya
* Kunci API
* Akun layanan, penerbit federasi, dan aturan federasi (hanya token OAuth `org:admin`)

Penggunaan umum mencakup otomatisasi onboarding dan offboarding, pengelolaan akses workspace, dan audit kunci API.

## Peran dan izin organisasi

Organisasi Claude Console memiliki lima peran tingkat organisasi. Untuk detailnya, lihat [Peran dan izin API Console](https://support.claude.com/en/articles/10186004-api-console-roles-and-permissions).

| Peran | Izin |
| ----- | ----- |
| user | Dapat menggunakan playground |
| claude\_code\_user | Dapat menggunakan playground dan [Claude Code](https://code.claude.com/docs/id/overview) |
| developer | Dapat menggunakan playground dan mengelola kunci API |
| billing | Dapat menggunakan playground dan mengelola detail penagihan |
| admin | Dapat melakukan semua hal di atas, ditambah mengelola pengguna |

Organisasi Claude Enterprise memiliki kumpulan peran yang berbeda, termasuk pemilik dan pemilik utama. Lihat [Peran organisasi](https://platform.claude.com/docs/id/manage-claude/user-management#organization-roles).

## Konsep utama

### Anggota organisasi

Tampilkan daftar [anggota organisasi](https://platform.claude.com/docs/id/api/organization/users/retrieve), perbarui peran mereka, dan hapus mereka.

Tampilkan daftar anggota organisasi Anda:

<CodeGroup>
  ```bash cURL
  # Mengembalikan satu halaman.
  curl "https://api.anthropic.com/v1/organizations/users?limit=10" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  # Di terminal, tampilan memuat lebih banyak halaman saat Anda menggulir. Saat di-pipe atau dengan `--format json`, `--limit` membatasi jumlah hasil.
  ant organization:users list --limit 10
  ```

  ```python Python
  client = anthropic.Anthropic()

  users = client.organization.users.list(limit=10)

  # Secara otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan jumlah total.
  for user in users:
      print(f"{user.id}: {user.email} ({user.role})")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const users = await client.organization.users.list({ limit: 10 });

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
  for await (const user of users) {
    console.log(`${user.id}: ${user.email} (${user.role})`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Organization.Users.List(new() { Limit = 10 });

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan jumlah total.
  await foreach (var user in page.Paginate())
  {
      Console.WriteLine($"{user.ID}: {user.Email} ({user.Role.Raw()})");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  users := client.Organization.Users.ListAutoPaging(context.Background(), anthropic.OrganizationUserListParams{
  	Limit: anthropic.Int(10),
  })

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
  for users.Next() {
  	user := users.Current()
  	fmt.Printf("%s: %s (%s)\n", user.ID, user.Email, user.Role)
  }
  if err := users.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.organization.users.UserListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = UserListParams.builder()
          .limit(10)
          .build();
      var users = client.organization().users().list(params);

      // Otomatis mengambil halaman tambahan sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
      for (var user : users.autoPager()) {
          IO.println(user.id() + ": " + user.email() + " (" + user.role().asString() + ")");
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $users = $client->organization->users->list(limit: 10);

  // Hanya membaca halaman pertama.
  foreach ($users->getItems() as $user) {
      echo "{$user->id}: {$user->email} ({$user->role})\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  users = client.organization.users.list(limit: 10)

  # Hanya membaca halaman pertama.
  users.data.each do |user|
    puts "#{user.id}: #{user.email} (#{user.role})"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = UserListParams::new().limit(10);
  let mut users = client.organization().users().list(params).auto_pager();

  // Secara otomatis mengambil halaman tambahan sesuai kebutuhan, jadi `limit` menetapkan ukuran halaman, bukan jumlah total.
  while let Some(user) = users.try_next().await? {
      println!("{}: {} ({})", user.id, user.email, user.role);
  }
  ```
</CodeGroup>

Perbarui peran anggota:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/users/user_01WxYzAbCdEfGhJkMnPqRsTu" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{"role": "developer"}'
  ```

  ```bash CLI
  ant organization:users update \
    --user-id user_01WxYzAbCdEfGhJkMnPqRsTu \
    --role developer
  ```

  ```python Python
  client = anthropic.Anthropic()

  user = client.organization.users.update(
      "user_01WxYzAbCdEfGhJkMnPqRsTu", role="developer"
  )

  print(f"id: {user.id}")
  print(f"role: {user.role}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const user = await client.organization.users.update("user_01WxYzAbCdEfGhJkMnPqRsTu", {
    role: "developer"
  });

  console.log(`id: ${user.id}`);
  console.log(`role: ${user.role}`);
  ```

  ```csharp C#
  using Anthropic.Models.Organization.Users;
  // ...

  AnthropicClient client = new();

  var user = await client.Organization.Users.Update(
      "user_01WxYzAbCdEfGhJkMnPqRsTu",
      new() { Role = Role.Developer }
  );

  Console.WriteLine($"id: {user.ID}");
  Console.WriteLine($"role: {user.Role.Raw()}");
  ```

  ```go Go
  client := anthropic.NewClient()

  user, err := client.Organization.Users.Update(
  	context.Background(),
  	"user_01WxYzAbCdEfGhJkMnPqRsTu",
  	anthropic.OrganizationUserUpdateParams{
  		Role: anthropic.OrganizationUserUpdateParamsRoleDeveloper,
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", user.ID)
  fmt.Printf("role: %s\n", user.Role)
  ```

  ```java Java
  import com.anthropic.models.organization.users.UserUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = UserUpdateParams.builder()
          .role(UserUpdateParams.Role.DEVELOPER)
          .build();
      var user = client.organization().users()
          .update("user_01WxYzAbCdEfGhJkMnPqRsTu", params);

      IO.println("id: " + user.id());
      IO.println("role: " + user.role().asString());
  }
  ```

  ```php PHP
  use Anthropic\Organization\Users\UserUpdateParams\Role;
  // ...

  $client = new Client();

  $user = $client->organization->users->update(
      userID: 'user_01WxYzAbCdEfGhJkMnPqRsTu',
      role: Role::DEVELOPER,
  );

  echo "id: {$user->id}\n";
  echo "role: {$user->role}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  user_id = "user_01WxYzAbCdEfGhJkMnPqRsTu"
  user = client.organization.users.update(user_id, role: :developer)

  puts "id: #{user.id}"
  puts "role: #{user.role}"
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::organization::users::{UserUpdateParams, UserUpdateRole},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let params = UserUpdateParams::builder()
          .user_id("user_01WxYzAbCdEfGhJkMnPqRsTu")
          .role(UserUpdateRole::Developer)
          .build();
      let user = client.organization().users().update(params).await?;

      println!("id: {}", user.id);
      println!("role: {}", user.role);
      Ok(())
  }
  ```
</CodeGroup>

Hapus anggota dari organisasi:

<CodeGroup>
  ```bash cURL
  curl -X DELETE "https://api.anthropic.com/v1/organizations/users/user_01WxYzAbCdEfGhJkMnPqRsTu" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization:users remove --user-id user_01WxYzAbCdEfGhJkMnPqRsTu
  ```

  ```python Python
  client = anthropic.Anthropic()

  removed_user = client.organization.users.remove("user_01WxYzAbCdEfGhJkMnPqRsTu")

  print(f"id: {removed_user.id}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const removedUser = await client.organization.users.remove("user_01WxYzAbCdEfGhJkMnPqRsTu");

  console.log(`id: ${removedUser.id}`);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var removedUser = await client.Organization.Users.Remove("user_01WxYzAbCdEfGhJkMnPqRsTu");

  Console.WriteLine($"id: {removedUser.ID}");
  ```

  ```go Go
  client := anthropic.NewClient()

  removedUser, err := client.Organization.Users.Remove(context.Background(), "user_01WxYzAbCdEfGhJkMnPqRsTu")
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", removedUser.ID)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var removedUser = client.organization().users()
      .remove("user_01WxYzAbCdEfGhJkMnPqRsTu");

  IO.println("id: " + removedUser.id());
  ```

  ```php PHP
  $client = new Client();

  $removedUser = $client->organization->users->remove(
      userID: 'user_01WxYzAbCdEfGhJkMnPqRsTu',
  );

  echo "id: {$removedUser->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  user_id = "user_01WxYzAbCdEfGhJkMnPqRsTu"
  removed_user = client.organization.users.remove(user_id)

  puts "id: #{removed_user.id}"
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let removed_user = client
      .organization()
      .users()
      .remove("user_01WxYzAbCdEfGhJkMnPqRsTu")
      .await?;

  println!("id: {}", removed_user.user_id);
  ```
</CodeGroup>

### Undangan organisasi

Undang pengguna ke organisasi Anda dan kelola [undangan](https://platform.claude.com/docs/id/api/organization/invites/retrieve) yang tertunda.

Undang pengguna ke organisasi Anda:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/invites" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "email": "user@example.com",
      "role": "developer"
    }'
  ```

  ```bash CLI
  ant organization:invites create --email user@example.com --role developer
  ```

  ```python Python
  client = anthropic.Anthropic()

  invite = client.organization.invites.create(email="user@example.com", role="developer")

  print(f"id: {invite.id}")
  print(f"email: {invite.email}")
  print(f"status: {invite.status}")
  print(f"expires_at: {invite.expires_at}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const invite = await client.organization.invites.create({
    email: "user@example.com",
    role: "developer"
  });

  console.log(`id: ${invite.id}`);
  console.log(`email: ${invite.email}`);
  console.log(`status: ${invite.status}`);
  console.log(`expires_at: ${invite.expires_at}`);
  ```

  ```csharp C#
  using Anthropic.Models.Organization.Invites;
  // ...

  AnthropicClient client = new();

  var invite = await client.Organization.Invites.Create(new()
  {
      Email = "user@example.com",
      Role = Role.Developer
  });

  Console.WriteLine($"id: {invite.ID}");
  Console.WriteLine($"email: {invite.Email}");
  Console.WriteLine($"status: {invite.Status.Raw()}");
  Console.WriteLine($"expires_at: {invite.ExpiresAt:O}");
  ```

  ```go Go
  client := anthropic.NewClient()

  invite, err := client.Organization.Invites.New(context.Background(), anthropic.OrganizationInviteNewParams{
  	Email: "user@example.com",
  	Role:  anthropic.OrganizationInviteNewParamsRoleDeveloper,
  })
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", invite.ID)
  fmt.Printf("email: %s\n", invite.Email)
  fmt.Printf("status: %s\n", invite.Status)
  fmt.Printf("expires_at: %s\n", invite.ExpiresAt.Format(time.RFC3339))
  ```

  ```java Java
  import com.anthropic.models.organization.invites.InviteCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = InviteCreateParams.builder()
          .email("user@example.com")
          .role(InviteCreateParams.Role.DEVELOPER)
          .build();
      var invite = client.organization().invites().create(params);

      IO.println("id: " + invite.id());
      IO.println("email: " + invite.email());
      IO.println("status: " + invite.status().asString());
      IO.println("expires_at: " + invite.expiresAt());
  }
  ```

  ```php PHP
  use Anthropic\Organization\Invites\InviteCreateParams\Role;
  // ...

  $client = new Client();

  $invite = $client->organization->invites->create(
      email: 'user@example.com',
      role: Role::DEVELOPER,
  );

  echo "id: {$invite->id}\n";
  echo "email: {$invite->email}\n";
  echo "status: {$invite->status}\n";
  echo "expires_at: {$invite->expiresAt->format(DATE_ATOM)}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  invite = client.organization.invites.create(email: "user@example.com", role: :developer)

  puts "id: #{invite.id}"
  puts "email: #{invite.email}"
  puts "status: #{invite.status}"
  puts "expires_at: #{invite.expires_at.iso8601}"
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::organization::invites::{InviteCreateParams, InviteCreateRole},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let params = InviteCreateParams::builder()
          .email("user@example.com")
          .role(InviteCreateRole::Developer)
          .build();
      let invite = client.organization().invites().create(params).await?;

      println!("id: {}", invite.id);
      println!("email: {}", invite.email);
      println!("status: {}", invite.status);
      println!("expires_at: {}", invite.expires_at);
      Ok(())
  }
  ```
</CodeGroup>

Tampilkan daftar undangan yang tertunda, diterima, dan kedaluwarsa:

<CodeGroup>
  ```bash cURL
  # Mengembalikan satu halaman.
  curl "https://api.anthropic.com/v1/organizations/invites?limit=10" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  # Di terminal, tampilan memuat lebih banyak halaman saat Anda menggulir. Saat di-pipe atau dengan `--format json`, `--limit` membatasi jumlah hasil.
  ant organization:invites list --limit 10
  ```

  ```python Python
  client = anthropic.Anthropic()

  invites = client.organization.invites.list(limit=10)

  # Secara otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan jumlah total.
  for invite in invites:
      print(f"{invite.id}: {invite.email} ({invite.status})")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const invites = await client.organization.invites.list({ limit: 10 });

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
  for await (const invite of invites) {
    console.log(`${invite.id}: ${invite.email} (${invite.status})`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Organization.Invites.List(new() { Limit = 10 });

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan jumlah total.
  await foreach (var invite in page.Paginate())
  {
      Console.WriteLine($"{invite.ID}: {invite.Email} ({invite.Status.Raw()})");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  invites := client.Organization.Invites.ListAutoPaging(context.Background(), anthropic.OrganizationInviteListParams{
  	Limit: anthropic.Int(10),
  })

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
  for invites.Next() {
  	invite := invites.Current()
  	fmt.Printf("%s: %s (%s)\n", invite.ID, invite.Email, invite.Status)
  }
  if err := invites.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.organization.invites.InviteListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = InviteListParams.builder()
          .limit(10)
          .build();
      var invites = client.organization().invites().list(params);

      // Otomatis mengambil halaman tambahan sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
      for (var invite : invites.autoPager()) {
          IO.println(invite.id() + ": " + invite.email() + " (" + invite.status().asString() + ")");
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $invites = $client->organization->invites->list(limit: 10);

  // Hanya membaca halaman pertama.
  foreach ($invites->getItems() as $invite) {
      echo "{$invite->id}: {$invite->email} ({$invite->status})\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  invites = client.organization.invites.list(limit: 10)

  # Hanya membaca halaman pertama.
  invites.data.each do |invite|
    puts "#{invite.id}: #{invite.email} (#{invite.status})"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = InviteListParams::new().limit(10);
  let mut invites = client.organization().invites().list(params).auto_pager();

  // Secara otomatis mengambil halaman tambahan sesuai kebutuhan, jadi `limit` menetapkan ukuran halaman, bukan jumlah total.
  while let Some(invite) = invites.try_next().await? {
      println!("{}: {} ({})", invite.id, invite.email, invite.status);
  }
  ```
</CodeGroup>

Hapus undangan:

<CodeGroup>
  ```bash cURL
  curl -X DELETE "https://api.anthropic.com/v1/organizations/invites/invite_015gWxHNr6h6TdRPZTmuCGnn" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization:invites delete --invite-id invite_015gWxHNr6h6TdRPZTmuCGnn
  ```

  ```python Python
  client = anthropic.Anthropic()

  deleted_invite = client.organization.invites.delete("invite_015gWxHNr6h6TdRPZTmuCGnn")

  print(f"id: {deleted_invite.id}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const deletedInvite = await client.organization.invites.delete(
    "invite_015gWxHNr6h6TdRPZTmuCGnn"
  );

  console.log(`id: ${deletedInvite.id}`);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var deletedInvite = await client.Organization.Invites.Delete(
      "invite_015gWxHNr6h6TdRPZTmuCGnn"
  );

  Console.WriteLine($"id: {deletedInvite.ID}");
  ```

  ```go Go
  client := anthropic.NewClient()

  deletedInvite, err := client.Organization.Invites.Delete(context.Background(), "invite_015gWxHNr6h6TdRPZTmuCGnn")
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", deletedInvite.ID)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var deletedInvite = client.organization().invites()
      .delete("invite_015gWxHNr6h6TdRPZTmuCGnn");

  IO.println("id: " + deletedInvite.id());
  ```

  ```php PHP
  $client = new Client();

  $deletedInvite = $client->organization->invites->delete(
      inviteID: 'invite_015gWxHNr6h6TdRPZTmuCGnn',
  );

  echo "id: {$deletedInvite->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  invite_id = "invite_015gWxHNr6h6TdRPZTmuCGnn"
  deleted_invite = client.organization.invites.delete(invite_id)

  puts "id: #{deleted_invite.id}"
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let deleted_invite = client
      .organization()
      .invites()
      .delete("invite_015gWxHNr6h6TdRPZTmuCGnn")
      .await?;

  println!("id: {}", deleted_invite.invite_id);
  ```
</CodeGroup>

### Workspace

Lihat [Workspace](https://platform.claude.com/docs/id/manage-claude/workspaces) untuk contoh Console dan API.

### Anggota workspace

Kelola [akses pengguna ke workspace tertentu](https://platform.claude.com/docs/id/api/organization/workspaces/members/retrieve).

Tambahkan anggota ke workspace:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/workspaces/wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ/members" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "user_id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
      "workspace_role": "workspace_developer"
    }'
  ```

  ```bash CLI
  ant organization:workspaces:members add \
    --workspace-id wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ \
    --user-id user_01WxYzAbCdEfGhJkMnPqRsTu \
    --workspace-role workspace_developer
  ```

  ```python Python
  client = anthropic.Anthropic()

  member = client.organization.workspaces.members.add(
      "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
      user_id="user_01WxYzAbCdEfGhJkMnPqRsTu",
      workspace_role="workspace_developer",
  )

  print(f"user_id: {member.user_id}")
  print(f"workspace_role: {member.workspace_role}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const member = await client.organization.workspaces.members.add(
    "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
    {
      user_id: "user_01WxYzAbCdEfGhJkMnPqRsTu",
      workspace_role: "workspace_developer"
    }
  );

  console.log(`user_id: ${member.user_id}`);
  console.log(`workspace_role: ${member.workspace_role}`);
  ```

  ```csharp C#
  using Anthropic.Models.Organization.Workspaces;

  AnthropicClient client = new();

  var member = await client.Organization.Workspaces.Members.Add(
      "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
      new()
      {
          UserID = "user_01WxYzAbCdEfGhJkMnPqRsTu",
          WorkspaceRole = NoBillingWorkspaceRole.WorkspaceDeveloper
      }
  );

  Console.WriteLine($"user_id: {member.UserID}");
  Console.WriteLine($"workspace_role: {member.WorkspaceRole.Raw()}");
  ```

  ```go Go
  client := anthropic.NewClient()

  member, err := client.Organization.Workspaces.Members.Add(
  	context.Background(),
  	"wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
  	anthropic.OrganizationWorkspaceMemberAddParams{
  		UserID:        "user_01WxYzAbCdEfGhJkMnPqRsTu",
  		WorkspaceRole: anthropic.NoBillingWorkspaceRoleWorkspaceDeveloper,
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("user_id: %s\n", member.UserID)
  fmt.Printf("workspace_role: %s\n", member.WorkspaceRole)
  ```

  ```java Java
  import com.anthropic.models.organization.workspaces.NoBillingWorkspaceRole;
  import com.anthropic.models.organization.workspaces.members.MemberAddParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = MemberAddParams.builder()
          .userId("user_01WxYzAbCdEfGhJkMnPqRsTu")
          .workspaceRole(NoBillingWorkspaceRole.WORKSPACE_DEVELOPER)
          .build();
      var member = client.organization().workspaces().members()
          .add("wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ", params);

      IO.println("user_id: " + member.userId());
      IO.println("workspace_role: " + member.workspaceRole().asString());
  }
  ```

  ```php PHP
  use Anthropic\Organization\Workspaces\NoBillingWorkspaceRole;
  // ...

  $client = new Client();

  $member = $client->organization->workspaces->members->add(
      workspaceID: 'wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ',
      userID: 'user_01WxYzAbCdEfGhJkMnPqRsTu',
      workspaceRole: NoBillingWorkspaceRole::WORKSPACE_DEVELOPER,
  );

  echo "user_id: {$member->userID}\n";
  echo "workspace_role: {$member->workspaceRole}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  workspace_id = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"
  member = client.organization.workspaces.members.add(
    workspace_id,
    user_id: "user_01WxYzAbCdEfGhJkMnPqRsTu",
    workspace_role: :workspace_developer
  )

  puts "user_id: #{member.user_id}"
  puts "workspace_role: #{member.workspace_role}"
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::organization::workspaces::{NoBillingWorkspaceRole, members::MemberAddParams},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let params = MemberAddParams::builder()
          .workspace_id("wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ")
          .user_id("user_01WxYzAbCdEfGhJkMnPqRsTu")
          .workspace_role(NoBillingWorkspaceRole::WorkspaceDeveloper)
          .build();
      let member = client
          .organization()
          .workspaces()
          .members()
          .add(params)
          .await?;

      println!("user_id: {}", member.user_id);
      println!("workspace_role: {}", member.workspace_role);
      Ok(())
  }
  ```
</CodeGroup>

Tampilkan daftar anggota workspace:

<CodeGroup>
  ```bash cURL
  # Mengembalikan satu halaman.
  curl "https://api.anthropic.com/v1/organizations/workspaces/wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ/members?limit=10" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  # Di terminal, tampilan memuat lebih banyak halaman saat Anda menggulir. Saat di-pipe atau dengan `--format json`, `--limit` membatasi jumlah hasil.
  ant organization:workspaces:members list \
    --workspace-id wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ \
    --limit 10
  ```

  ```python Python
  client = anthropic.Anthropic()

  members = client.organization.workspaces.members.list(
      "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ", limit=10
  )

  # Secara otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan jumlah total.
  for member in members:
      print(f"{member.user_id}: {member.workspace_role}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const members = await client.organization.workspaces.members.list(
    "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
    { limit: 10 }
  );

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
  for await (const member of members) {
    console.log(`${member.user_id}: ${member.workspace_role}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Organization.Workspaces.Members.List(
      "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
      new() { Limit = 10 }
  );

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan jumlah total.
  await foreach (var member in page.Paginate())
  {
      Console.WriteLine($"{member.UserID}: {member.WorkspaceRole.Raw()}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  members := client.Organization.Workspaces.Members.ListAutoPaging(
  	context.Background(),
  	"wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
  	anthropic.OrganizationWorkspaceMemberListParams{
  		Limit: anthropic.Int(10),
  	},
  )

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
  for members.Next() {
  	member := members.Current()
  	fmt.Printf("%s: %s\n", member.UserID, member.WorkspaceRole)
  }
  if err := members.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.organization.workspaces.members.MemberListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = MemberListParams.builder()
          .limit(10)
          .build();
      var members = client.organization().workspaces().members()
          .list("wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ", params);

      // Otomatis mengambil halaman tambahan sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
      for (var member : members.autoPager()) {
          IO.println(member.userId() + ": " + member.workspaceRole().asString());
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $members = $client->organization->workspaces->members->list(
      workspaceID: 'wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ',
      limit: 10,
  );

  // Hanya membaca halaman pertama.
  foreach ($members->getItems() as $member) {
      echo "{$member->userID}: {$member->workspaceRole}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  workspace_id = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"
  members = client.organization.workspaces.members.list(workspace_id, limit: 10)

  # Hanya membaca halaman pertama.
  members.data.each do |member|
    puts "#{member.user_id}: #{member.workspace_role}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = MemberListParams::new("wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ").limit(10);
  let mut members = client
      .organization()
      .workspaces()
      .members()
      .list(params)
      .auto_pager();

  // Secara otomatis mengambil halaman tambahan sesuai kebutuhan, jadi `limit` menetapkan ukuran halaman, bukan jumlah total.
  while let Some(member) = members.try_next().await? {
      println!("{}: {}", member.user_id, member.workspace_role);
  }
  ```
</CodeGroup>

Perbarui peran anggota workspace:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/workspaces/wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ/members/user_01WxYzAbCdEfGhJkMnPqRsTu" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{"workspace_role": "workspace_admin"}'
  ```

  ```bash CLI
  ant organization:workspaces:members update \
    --user-id user_01WxYzAbCdEfGhJkMnPqRsTu \
    --workspace-id wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ \
    --workspace-role workspace_admin
  ```

  ```python Python
  client = anthropic.Anthropic()

  member = client.organization.workspaces.members.update(
      "user_01WxYzAbCdEfGhJkMnPqRsTu",
      workspace_id="wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
      workspace_role="workspace_admin",
  )

  print(f"user_id: {member.user_id}")
  print(f"workspace_role: {member.workspace_role}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const member = await client.organization.workspaces.members.update(
    "user_01WxYzAbCdEfGhJkMnPqRsTu",
    {
      workspace_id: "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
      workspace_role: "workspace_admin"
    }
  );

  console.log(`user_id: ${member.user_id}`);
  console.log(`workspace_role: ${member.workspace_role}`);
  ```

  ```csharp C#
  using Anthropic.Models.Organization.Workspaces;

  AnthropicClient client = new();

  var member = await client.Organization.Workspaces.Members.Update(
      "user_01WxYzAbCdEfGhJkMnPqRsTu",
      new()
      {
          WorkspaceID = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
          WorkspaceRole = WorkspaceRole.WorkspaceAdmin
      }
  );

  Console.WriteLine($"user_id: {member.UserID}");
  Console.WriteLine($"workspace_role: {member.WorkspaceRole.Raw()}");
  ```

  ```go Go
  client := anthropic.NewClient()

  member, err := client.Organization.Workspaces.Members.Update(
  	context.Background(),
  	"user_01WxYzAbCdEfGhJkMnPqRsTu",
  	anthropic.OrganizationWorkspaceMemberUpdateParams{
  		WorkspaceID:   "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
  		WorkspaceRole: anthropic.WorkspaceRoleWorkspaceAdmin,
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("user_id: %s\n", member.UserID)
  fmt.Printf("workspace_role: %s\n", member.WorkspaceRole)
  ```

  ```java Java
  import com.anthropic.models.organization.workspaces.WorkspaceRole;
  import com.anthropic.models.organization.workspaces.members.MemberUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = MemberUpdateParams.builder()
          .workspaceId("wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ")
          .workspaceRole(WorkspaceRole.WORKSPACE_ADMIN)
          .build();
      var member = client.organization().workspaces().members()
          .update("user_01WxYzAbCdEfGhJkMnPqRsTu", params);

      IO.println("user_id: " + member.userId());
      IO.println("workspace_role: " + member.workspaceRole().asString());
  }
  ```

  ```php PHP
  use Anthropic\Organization\Workspaces\WorkspaceRole;
  // ...

  $client = new Client();

  $member = $client->organization->workspaces->members->update(
      userID: 'user_01WxYzAbCdEfGhJkMnPqRsTu',
      workspaceID: 'wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ',
      workspaceRole: WorkspaceRole::WORKSPACE_ADMIN,
  );

  echo "user_id: {$member->userID}\n";
  echo "workspace_role: {$member->workspaceRole}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  user_id = "user_01WxYzAbCdEfGhJkMnPqRsTu"
  member = client.organization.workspaces.members.update(
    user_id,
    workspace_id: "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
    workspace_role: :workspace_admin
  )

  puts "user_id: #{member.user_id}"
  puts "workspace_role: #{member.workspace_role}"
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::organization::workspaces::{WorkspaceRole, members::MemberUpdateParams},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let params = MemberUpdateParams::builder()
          .workspace_id("wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ")
          .user_id("user_01WxYzAbCdEfGhJkMnPqRsTu")
          .workspace_role(WorkspaceRole::WorkspaceAdmin)
          .build();
      let member = client
          .organization()
          .workspaces()
          .members()
          .update(params)
          .await?;

      println!("user_id: {}", member.user_id);
      println!("workspace_role: {}", member.workspace_role);
      Ok(())
  }
  ```
</CodeGroup>

Hapus anggota dari workspace:

<CodeGroup>
  ```bash cURL
  curl -X DELETE "https://api.anthropic.com/v1/organizations/workspaces/wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ/members/user_01WxYzAbCdEfGhJkMnPqRsTu" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization:workspaces:members remove \
    --user-id user_01WxYzAbCdEfGhJkMnPqRsTu \
    --workspace-id wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ
  ```

  ```python Python
  client = anthropic.Anthropic()

  removed_member = client.organization.workspaces.members.remove(
      "user_01WxYzAbCdEfGhJkMnPqRsTu", workspace_id="wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"
  )

  print(f"user_id: {removed_member.user_id}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const removedMember = await client.organization.workspaces.members.remove(
    "user_01WxYzAbCdEfGhJkMnPqRsTu",
    { workspace_id: "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ" }
  );

  console.log(`user_id: ${removedMember.user_id}`);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var removedMember = await client.Organization.Workspaces.Members.Remove(
      "user_01WxYzAbCdEfGhJkMnPqRsTu",
      new() { WorkspaceID = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ" }
  );

  Console.WriteLine($"user_id: {removedMember.UserID}");
  ```

  ```go Go
  client := anthropic.NewClient()

  removedMember, err := client.Organization.Workspaces.Members.Remove(
  	context.Background(),
  	"user_01WxYzAbCdEfGhJkMnPqRsTu",
  	anthropic.OrganizationWorkspaceMemberRemoveParams{
  		WorkspaceID: "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("user_id: %s\n", removedMember.UserID)
  ```

  ```java Java
  import com.anthropic.models.organization.workspaces.members.MemberRemoveParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = MemberRemoveParams.builder()
          .workspaceId("wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ")
          .build();
      var removedMember = client.organization().workspaces().members()
          .remove("user_01WxYzAbCdEfGhJkMnPqRsTu", params);

      IO.println("user_id: " + removedMember.userId());
  }
  ```

  ```php PHP
  $client = new Client();

  $removedMember = $client->organization->workspaces->members->remove(
      userID: 'user_01WxYzAbCdEfGhJkMnPqRsTu',
      workspaceID: 'wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ',
  );

  echo "user_id: {$removedMember->userID}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  user_id = "user_01WxYzAbCdEfGhJkMnPqRsTu"
  removed_member = client.organization.workspaces.members.remove(
    user_id,
    workspace_id: "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"
  )

  puts "user_id: #{removed_member.user_id}"
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = MemberRemoveParams::builder()
      .workspace_id("wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ")
      .user_id("user_01WxYzAbCdEfGhJkMnPqRsTu")
      .build();
  let removed_member = client
      .organization()
      .workspaces()
      .members()
      .remove(params)
      .await?;

  println!("user_id: {}", removed_member.user_id);
  ```
</CodeGroup>

### Kunci API

Pantau dan kelola [kunci API](https://platform.claude.com/docs/id/api/organization/api_keys/list). Setiap kunci dalam respons menyertakan field berikut:

* `expires_at`: waktu kunci kedaluwarsa. Nilainya `null` untuk kunci tanpa masa kedaluwarsa (lihat [Kedaluwarsa kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#key-expiration)).
* `principal`: identitas yang diwakili oleh kunci (lihat [Jenis kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types)). Nilainya `{"type": "user_actor", "user_id": "user_..."}` untuk kunci personal, `{"type": "service_account_actor", "service_account_id": "svac_..."}` untuk kunci akun layanan, dan `null` untuk kunci workspace.
* `scope`: tempat kunci dapat bekerja. Nilainya `{"type": "workspace", "workspace_id": "wrkspc_..."}` untuk kunci dengan scope satu workspace, dan `{"type": "organization"}` untuk kunci dengan scope organisasi, yang dapat bekerja di beberapa workspace.

Memfilter daftar berdasarkan `workspace_id` dengan ID workspace default hanya mengembalikan kunci dengan scope workspace default. Kunci dengan scope organisasi tidak dikembalikan di bawah filter `workspace_id` apa pun. Untuk menampilkan daftar kunci tersebut, hilangkan `workspace_id`: daftar kemudian mencakup setiap kunci API pengembang yang dapat ditampilkan oleh kredensial Anda (lihat [Kunci API pengembang](https://platform.claude.com/docs/id/manage-claude/api-keys)).

Tampilkan daftar kunci API aktif di sebuah workspace:

<CodeGroup>
  ```bash cURL
  # Mengembalikan satu halaman.
  curl "https://api.anthropic.com/v1/organizations/api_keys?limit=10&status=active&workspace_id=wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  # Di terminal, tampilan memuat lebih banyak halaman saat Anda menggulir. Saat di-pipe atau dengan `--format json`, `--limit` membatasi jumlah hasil.
  ant organization:api-keys list \
    --limit 10 \
    --status active \
    --workspace-id wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ
  ```

  ```python Python
  client = anthropic.Anthropic()

  api_keys = client.organization.api_keys.list(
      limit=10, status="active", workspace_id="wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"
  )

  # Secara otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan jumlah total.
  for api_key in api_keys:
      print(f"{api_key.id}: {api_key.name} ({api_key.status})")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const apiKeys = await client.organization.apiKeys.list({
    limit: 10,
    status: "active",
    workspace_id: "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"
  });

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
  for await (const apiKey of apiKeys) {
    console.log(`${apiKey.id}: ${apiKey.name} (${apiKey.status})`);
  }
  ```

  ```csharp C#
  using Anthropic.Models.Organization.ApiKeys;

  AnthropicClient client = new();

  var page = await client.Organization.ApiKeys.List(new()
  {
      Limit = 10,
      Status = ApiKeyListParamsStatus.Active,
      WorkspaceID = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"
  });

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan jumlah total.
  await foreach (var apiKey in page.Paginate())
  {
      Console.WriteLine($"{apiKey.ID}: {apiKey.Name} ({apiKey.Status.Raw()})");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  apiKeys := client.Organization.APIKeys.ListAutoPaging(context.Background(), anthropic.OrganizationAPIKeyListParams{
  	Limit:       anthropic.Int(10),
  	Status:      anthropic.OrganizationAPIKeyListParamsStatusActive,
  	WorkspaceID: anthropic.String("wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"),
  })

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
  for apiKeys.Next() {
  	apiKey := apiKeys.Current()
  	fmt.Printf("%s: %s (%s)\n", apiKey.ID, apiKey.Name, apiKey.Status)
  }
  if err := apiKeys.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.organization.apikeys.ApiKeyListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = ApiKeyListParams.builder()
          .limit(10)
          .status(ApiKeyListParams.Status.ACTIVE)
          .workspaceId("wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ")
          .build();
      var apiKeys = client.organization().apiKeys().list(params);

      // Otomatis mengambil halaman tambahan sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
      for (var apiKey : apiKeys.autoPager()) {
          IO.println(apiKey.id() + ": " + apiKey.name() + " (" + apiKey.status().asString() + ")");
      }
  }
  ```

  ```php PHP
  use Anthropic\Organization\APIKeys\APIKeyListParams\Status;
  // ...

  $client = new Client();

  $apiKeys = $client->organization->apiKeys->list(
      limit: 10,
      status: Status::ACTIVE,
      workspaceID: 'wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ',
  );

  // Hanya membaca halaman pertama.
  foreach ($apiKeys->getItems() as $apiKey) {
      echo "{$apiKey->id}: {$apiKey->name} ({$apiKey->status})\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  api_keys = client.organization.api_keys.list(
    limit: 10,
    status: :active,
    workspace_id: "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"
  )

  # Hanya membaca halaman pertama.
  api_keys.data.each do |api_key|
    puts "#{api_key.id}: #{api_key.name} (#{api_key.status})"
  end
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::organization::api_keys::{ApiKeyListParams, ApiKeyListStatus},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let params = ApiKeyListParams::new()
          .limit(10)
          .status(ApiKeyListStatus::Active)
          .workspace_id("wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ");
      let mut api_keys = client.organization().api_keys().list(params).auto_pager();

      // Secara otomatis mengambil halaman tambahan sesuai kebutuhan, jadi `limit` menetapkan ukuran halaman, bukan jumlah total.
      while let Some(api_key) = api_keys.try_next().await? {
          println!("{}: {} ({})", api_key.id, api_key.name, api_key.status);
      }
      Ok(())
  }
  ```
</CodeGroup>

Ganti nama atau nonaktifkan kunci API:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/api_keys/apikey_01Rj2N8SVvo6BePZj99NhmiT" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "status": "inactive",
      "name": "New Key Name"
    }'
  ```

  ```bash CLI
  ant organization:api-keys update \
    --api-key-id apikey_01Rj2N8SVvo6BePZj99NhmiT \
    --status inactive \
    --name "New Key Name"
  ```

  ```python Python
  client = anthropic.Anthropic()

  api_key = client.organization.api_keys.update(
      "apikey_01Rj2N8SVvo6BePZj99NhmiT", status="inactive", name="New Key Name"
  )

  print(f"id: {api_key.id}")
  print(f"name: {api_key.name}")
  print(f"status: {api_key.status}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const apiKey = await client.organization.apiKeys.update("apikey_01Rj2N8SVvo6BePZj99NhmiT", {
    status: "inactive",
    name: "New Key Name"
  });

  console.log(`id: ${apiKey.id}`);
  console.log(`name: ${apiKey.name}`);
  console.log(`status: ${apiKey.status}`);
  ```

  ```csharp C#
  using Anthropic.Models.Organization.ApiKeys;

  AnthropicClient client = new();

  var apiKey = await client.Organization.ApiKeys.Update(
      "apikey_01Rj2N8SVvo6BePZj99NhmiT",
      new()
      {
          Status = Status.Inactive,
          Name = "New Key Name"
      }
  );

  Console.WriteLine($"id: {apiKey.ID}");
  Console.WriteLine($"name: {apiKey.Name}");
  Console.WriteLine($"status: {apiKey.Status.Raw()}");
  ```

  ```go Go
  client := anthropic.NewClient()

  apiKey, err := client.Organization.APIKeys.Update(
  	context.Background(),
  	"apikey_01Rj2N8SVvo6BePZj99NhmiT",
  	anthropic.OrganizationAPIKeyUpdateParams{
  		Status: anthropic.OrganizationAPIKeyUpdateParamsStatusInactive,
  		Name:   anthropic.String("New Key Name"),
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", apiKey.ID)
  fmt.Printf("name: %s\n", apiKey.Name)
  fmt.Printf("status: %s\n", apiKey.Status)
  ```

  ```java Java
  import com.anthropic.models.organization.apikeys.ApiKeyUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = ApiKeyUpdateParams.builder()
          .status(ApiKeyUpdateParams.Status.INACTIVE)
          .name("New Key Name")
          .build();
      var apiKey = client.organization().apiKeys()
          .update("apikey_01Rj2N8SVvo6BePZj99NhmiT", params);

      IO.println("id: " + apiKey.id());
      IO.println("name: " + apiKey.name());
      IO.println("status: " + apiKey.status().asString());
  }
  ```

  ```php PHP
  use Anthropic\Organization\APIKeys\APIKeyUpdateParams\Status;
  // ...

  $client = new Client();

  $apiKey = $client->organization->apiKeys->update(
      apiKeyID: 'apikey_01Rj2N8SVvo6BePZj99NhmiT',
      status: Status::INACTIVE,
      name: 'New Key Name',
  );

  echo "id: {$apiKey->id}\n";
  echo "name: {$apiKey->name}\n";
  echo "status: {$apiKey->status}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  api_key_id = "apikey_01Rj2N8SVvo6BePZj99NhmiT"
  api_key = client.organization.api_keys.update(
    api_key_id,
    status: :inactive,
    name: "New Key Name"
  )

  puts "id: #{api_key.id}"
  puts "name: #{api_key.name}"
  puts "status: #{api_key.status}"
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::organization::api_keys::{ApiKeyUpdateParams, ApiKeyUpdateStatus},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let params = ApiKeyUpdateParams::new("apikey_01Rj2N8SVvo6BePZj99NhmiT")
          .status(ApiKeyUpdateStatus::Inactive)
          .name("New Key Name");
      let api_key = client.organization().api_keys().update(params).await?;

      println!("id: {}", api_key.id);
      println!("name: {}", api_key.name);
      println!("status: {}", api_key.status);
      Ok(())
  }
  ```
</CodeGroup>

### Akun layanan

Buat dan kelola akun layanan (`svac_...`), identitas non-manusia yang diwakili oleh [kunci akun layanan](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) dan token [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation). Endpoint ini, seperti endpoint penerbit federasi dan aturan federasi, memerlukan token OAuth `org:admin`. Lihat [Akun layanan di Mengelola WIF dengan Admin API](https://platform.claude.com/docs/id/manage-claude/wif-admin-api#service-accounts).

### Penerbit federasi

Daftarkan penyedia identitas OIDC (`fdis_...`) yang tokennya dapat menegaskan identitas beban kerja untuk organisasi Anda. Lihat [Penerbit federasi di Mengelola WIF dengan Admin API](https://platform.claude.com/docs/id/manage-claude/wif-admin-api#federation-issuers).

### Aturan federasi

Kelola aturan (`fdrl_...`) yang memetakan token penerbit ke akun layanan dan scope. Lihat [Aturan federasi di Mengelola WIF dengan Admin API](https://platform.claude.com/docs/id/manage-claude/wif-admin-api#federation-rules).

## Mengakses info organisasi

Endpoint `/v1/organizations/me` mengembalikan organisasi tempat kredensial Anda berada:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/me" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization retrieve
  ```

  ```python Python
  client = anthropic.Anthropic()

  organization = client.organization.retrieve()

  print(f"id: {organization.id}")
  print(f"name: {organization.name}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const organization = await client.organization.retrieve();

  console.log(`id: ${organization.id}`);
  console.log(`name: ${organization.name}`);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var organization = await client.Organization.Retrieve();

  Console.WriteLine($"id: {organization.ID}");
  Console.WriteLine($"name: {organization.Name}");
  ```

  ```go Go
  client := anthropic.NewClient()

  organization, err := client.Organization.Get(context.Background())
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", organization.ID)
  fmt.Printf("name: %s\n", organization.Name)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var organization = client.organization().retrieve();

  IO.println("id: " + organization.id());
  IO.println("name: " + organization.name());
  ```

  ```php PHP
  $client = new Client();

  $organization = $client->organization->retrieve();

  echo "id: {$organization->id}\n";
  echo "name: {$organization->name}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  organization = client.organization.retrieve

  puts "id: #{organization.id}"
  puts "name: #{organization.name}"
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = OrganizationRetrieveParams::new();
  let organization = client.organization().retrieve(params).await?;

  println!("id: {}", organization.id);
  println!("name: {}", organization.name);
  ```
</CodeGroup>

```json
{
  "id": "12345678-1234-5678-1234-567812345678",
  "type": "organization",
  "name": "Organization Name"
}
```

Untuk detail parameter dan skema respons, lihat [referensi API informasi organisasi](https://platform.claude.com/docs/id/api/organization/retrieve).

## Laporan penggunaan dan biaya

Lacak penggunaan dan biaya organisasi Anda dengan [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api). [API Penggunaan dan Biaya](https://platform.claude.com/docs/id/manage-claude/usage-cost-api) adalah API lama untuk data ini.

## Analitik Claude Code

Pantau produktivitas developer dan adopsi Claude Code dengan [Claude Code Analytics API](https://platform.claude.com/docs/id/manage-claude/claude-code-analytics-api).

## Batas laju

Baca “rate limit” (batas laju) yang dikonfigurasi untuk organisasi Anda dan workspace-nya, serta atur batas laju workspace, dengan [Rate Limits API](https://platform.claude.com/docs/id/manage-claude/rate-limits-api).

## Compliance API

Ambil data audit dan aktivitas untuk organisasi Anda dengan [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api). Kunci Admin API hanya dapat membaca Activity Feed. Pengecualiannya adalah [API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access): kunci Admin API yang Anda buat saat API tersebut tersedia untuk organisasi Anda juga dapat menjangkaunya. Melalui API tersebut, kunci dapat membaca pesan yang ditandai dan merespons Safety Cases. Untuk akses penuh, lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access).

## Webhook organisasi

Daftarkan endpoint webhook untuk peristiwa tentang tindakan penegakan pada profil pengguna organisasi Anda dengan [webhook organisasi](https://platform.claude.com/docs/id/manage-claude/organization-webhooks).

## Platform cloud

Di platform cloud berikut, kirim permintaan ke URL dasar platform tersebut. Gunakan kredensial platform tersebut alih-alih kredensial yang dijelaskan di [Autentikasi](https://platform.claude.com/docs/id/manage-claude/admin-api#authentication).

Di [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), hanya endpoint Admin API berikut yang tersedia:

* Endpoint workspace: pembuatan, pengambilan, daftar, pembaruan, dan pengarsipan pada `/v1/organizations/workspaces`.
* Endpoint kunci eksternal, untuk [“customer-managed encryption keys” (kunci enkripsi yang dikelola pelanggan), atau CMEK](https://platform.claude.com/docs/id/manage-claude/cmek-claude-platform-on-aws): pendaftaran, pengambilan, daftar, pembaruan, dan penghapusan pada `/v1/organizations/external_keys`. Melampirkan kunci ke workspace akan memvalidasinya.
* [Endpoint tujuan telemetri](https://platform.claude.com/docs/id/api/claude-platform-on-aws-iam-actions#telemetry-destinations).
* Endpoint pengaturan kepatuhan, untuk membaca dan mengubah pengaturan [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api): pengambilan dan pembaruan pada `/v1/organizations/compliance_settings`.
* Endpoint [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api), yang masih dalam tahap beta: `/v1/organizations/analytics/usage` dan `/v1/organizations/analytics/cost`.

Untuk URL dasar dan kredensial, lihat [Membuat permintaan di Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#making-requests).

Di [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), gunakan URL dasar tingkat organisasi yang dijelaskan di [Melakukan permintaan di Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests). Anda dapat memanggil endpoint Admin API berikut:

* Endpoint workspace: pembuatan, pengambilan, daftar, pembaruan, dan pengarsipan pada `/v1/organizations/workspaces`.
* [Endpoint kunci eksternal](https://platform.claude.com/docs/id/api/claude-models-on-google-cloud-anthropic-managed-iam-permissions#encryption-keys), untuk CMEK: pembuatan, pengambilan, daftar, pembaruan, dan penghapusan pada `/v1/organizations/external_keys`. Untuk memverifikasi dan melampirkan kunci, ikuti [Menyiapkan CMEK dengan Google Cloud KMS](https://platform.claude.com/docs/id/manage-claude/cmek-google-cloud-kms#register-the-key-with-anthropic).
* Endpoint [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api), yang masih dalam tahap beta: `/v1/organizations/analytics/usage` dan `/v1/organizations/analytics/cost`.
* Endpoint penggunaan dari [API Penggunaan dan Biaya](https://platform.claude.com/docs/id/manage-claude/usage-cost-api) versi lama: `/v1/organizations/usage_report/messages`.
* Endpoint [Rate Limits API](https://platform.claude.com/docs/id/manage-claude/rate-limits-api) yang membaca batas: `GET /v1/organizations/rate_limits` dan `GET /v1/organizations/workspaces/{workspace_id}/rate_limits`.
* Endpoint [API tujuan telemetri](https://platform.claude.com/docs/id/api/beta/organization/telemetry_destinations), untuk [mengirim trace OpenTelemetry](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api#admin-api-and-cli) ke platform observabilitas Anda.

## Praktik terbaik

* Gunakan nama dan deskripsi yang bermakna untuk workspace dan kunci API
* Tangani error dari operasi yang gagal
* Audit peran dan izin anggota secara berkala
* Arsipkan workspace yang tidak digunakan dan hapus undangan tertunda yang tidak lagi Anda perlukan
* Pantau penggunaan kunci API, audit `expires_at` setiap kunci (lihat [Kedaluwarsa kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#key-expiration)), dan rotasi kunci secara berkala

## FAQ

<AccordionGroup>
  <Accordion title="Izin apa yang diperlukan untuk menggunakan Admin API?">
    Di organisasi Claude Console, Anda memerlukan peran organisasi admin untuk membuat kunci Admin API Console atau untuk masuk dengan scope `org:admin`. Untuk setiap kredensial yang diterima Admin API dan cara peran berlaku untuk masing-masing kredensial, lihat bagian [Autentikasi](https://platform.claude.com/docs/id/manage-claude/admin-api#authentication). Organisasi Claude Enterprise menggunakan kunci Admin API Enterprise sebagai gantinya. Lihat halaman [Kunci dan token Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api-keys).
  </Accordion>

  <Accordion title="Bisakah Admin API membuat kunci API?">
    Tidak. Anda membuat kunci API di Claude Console. Admin API hanya dapat membaca, mengganti nama, dan mengubah status kunci yang sudah ada.
  </Accordion>

  <Accordion title="Apa yang terjadi pada kunci API saat menghapus pengguna?">
    Perilakunya bergantung pada [jenis kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types).

    Kunci personal berhenti berfungsi ketika penggunanya dihapus dari organisasi. Kunci akun layanan berhenti berfungsi jika akun layanannya diarsipkan, tetapi tetap berfungsi meskipun pengguna yang membuatnya dihapus. Kunci API workspace tetap berfungsi. Di [workspace Claude Code](https://platform.claude.com/docs/id/manage-claude/workspaces#claude-code-workspace), setiap kunci terikat pada anggota yang membuatnya dan berhenti berfungsi ketika anggota tersebut dihapus.
  </Accordion>

  <Accordion title="Bisakah admin organisasi dihapus melalui API?">
    Tidak. API tidak dapat menghapus anggota dengan peran admin.
  </Accordion>

  <Accordion title="Berapa lama undangan organisasi berlaku?">
    Undangan kedaluwarsa setelah 21 hari. Periode kedaluwarsa tidak dapat dikonfigurasi.
  </Accordion>
</AccordionGroup>

Untuk pertanyaan khusus workspace, lihat [FAQ Workspace](https://platform.claude.com/docs/id/manage-claude/workspaces#faq).
