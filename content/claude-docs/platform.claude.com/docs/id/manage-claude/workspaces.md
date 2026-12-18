---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/workspaces
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 50702bd7b02681534f0522e49743f5d98c7c3e0081215b3cccc9c2f8a65d803a
---

---
title: Workspace
url: https://platform.claude.com/docs/id/manage-claude/workspaces
description: Atur kunci API, kelola akses tim, dan kendalikan biaya dengan workspaces.
---

Workspaces menyediakan cara untuk mengatur penggunaan API Anda dalam sebuah organisasi. Gunakan workspaces untuk memisahkan proyek, lingkungan, atau tim yang berbeda sambil mempertahankan penagihan dan administrasi terpusat.

## Cara kerja workspaces

Setiap organisasi memiliki **workspace default** yang tidak dapat diganti nama, diarsipkan, atau dihapus. Workspace ini tidak memiliki daftar anggota sendiri, karena akses ke workspace ini mengikuti peran organisasi setiap anggota. Ketika Anda membuat workspaces tambahan, Anda dapat menetapkan anggota, akun layanan, kunci API pengembang, dan batas sumber daya untuk masing-masing.

Karakteristik utama:

* **Pengidentifikasi workspace** menggunakan awalan `wrkspc_` (misalnya, `wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ`).

* **Maksimum 1.000 workspace** untuk setiap organisasi secara default (workspace yang diarsipkan dan workspace default tidak dihitung). Membuat workspace saat batas tercapai akan mengembalikan kesalahan `400` dengan pesan `Workspace limit reached`. Hubungi tim akun Anda jika Anda membutuhkan lebih banyak.

* **Workspace default** memiliki ID `wrkspc_` seperti workspace lainnya:

  * Respons API memuat ID tersebut dalam [header respons `anthropic-workspace-id`](https://platform.claude.com/docs/id/manage-claude/workspaces#identify-the-workspace-behind-an-api-response). [Dapatkan Workspace](https://platform.claude.com/docs/id/api/organization/workspaces/retrieve) dan [Perbarui Workspace](https://platform.claude.com/docs/id/api/organization/workspaces/update) menerimanya, tetapi Perbarui Workspace menolak nama baru untuk workspace default.
  * [Daftar Workspace](https://platform.claude.com/docs/id/api/organization/workspaces/list) menyertakan workspace default hanya ketika Anda meneruskan `include_default=true`.
  * [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api) melaporkan penggunaan dan biayanya di bawah ID tersebut. Laporan [API Penggunaan dan Biaya](https://platform.claude.com/docs/id/manage-claude/usage-cost-api) versi lama menampilkan `null` untuk `workspace_id`-nya.
  * Untuk kunci API pengembang yang dicakupkan ke workspace default, field `scope` pada kunci tersebut memuat ID itu.

* **Kunci API pengembang** dicakupkan ke satu workspace atau ke organisasi. Kunci yang dicakupkan ke workspace hanya dapat mengakses sumber daya di dalam workspace itu. Dengan kunci yang dicakupkan ke organisasi, kirimkan [header ID workspace](https://platform.claude.com/docs/id/manage-claude/api-keys#select-a-workspace) pada setiap permintaan Claude API untuk memilih workspace. Untuk jenis-jenis kunci, lihat [Jenis kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) di halaman kunci API pengembang.

### Workspace Claude Code

Ketika anggota organisasi Anda pertama kali masuk ke [Claude Code](https://code.claude.com/docs/en/overview) dengan akun Claude Console mereka, Anthropic secara otomatis membuat workspace **Claude Code** di organisasi dan menambahkan anggota tersebut ke dalamnya. Setiap anggota berikutnya yang masuk ke Claude Code ditambahkan dengan cara yang sama.

Workspace Claude Code menjaga lalu lintas Claude Code terpisah dari beban kerja API Anda yang lain:

* Claude Code membuat kunci API per-pengguna di workspace ini saat masuk. Anda tidak dapat membuat kunci di dalamnya secara manual dari Console.
* Kunci Claude Code berhenti bekerja jika pemiliknya dihapus dari workspace atau organisasi, tidak seperti kunci workspace.
* Penggunaan Claude Code dibatasi lajunya secara terpisah, dan admin dapat membatasi porsinya dari batas organisasi di bawah [Batas laju di Claude Console](https://platform.claude.com/spending/rate-limits).
* Ini adalah satu-satunya workspace yang mendukung batas pengeluaran bulanan per-pengguna.

<Warning>
  Mengarsipkan workspace Claude Code menonaktifkan masuk Claude Code melalui penagihan Console untuk seluruh organisasi.
</Warning>

## Peran dan izin workspace

Anggota dapat memiliki peran yang berbeda di setiap workspace, memungkinkan kontrol akses yang terperinci.

| Peran | Izin |
| ----- | ----- |
| Pengguna Ruang Kerja | Hanya menggunakan playground |
| Developer Terbatas Workspace | Membuat dan mengelola kunci API, menggunakan API (dengan beberapa batasan di Claude Console, yang tercantum setelah tabel ini) |
| Pengembang Ruang Kerja | Membuat dan mengelola kunci API, menggunakan API |
| Admin Ruang Kerja | Mengelola pengaturan dan anggota workspace (menambahkan akun layanan juga memerlukan peran developer atau admin organisasi) |
| Penagihan ruang kerja | Melihat informasi penagihan workspace (diwarisi dari peran penagihan organisasi) |

Batasan berikut hanya berlaku untuk antarmuka Claude Console, bukan untuk API. Di Console, Developer Terbatas Workspace tidak dapat:

* Membuka atau memulai sesi, membuka memory store, atau mengelola deployment untuk [Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)
* Mengunduh atau menghapus file di halaman [File](https://platform.claude.com/files)

Batasan ini membantu mencegah anggota melihat konten sesi secara tidak sengaja. Batasan ini bukan kontrol keamanan. Dengan kunci API atau [`ant auth login`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#interactive-login), Developer Terbatas Workspace memiliki akses yang sama dengan Pengembang Ruang Kerja. Di Admin API, peran Developer Terbatas Workspace adalah `workspace_restricted_developer`.

### Pewarisan peran

* **Admin organisasi** secara otomatis menerima akses Admin Ruang Kerja ke semua workspace.
* **Anggota penagihan organisasi** secara otomatis menerima akses Penagihan Ruang Kerja ke semua workspace.
* **Pengguna dan developer organisasi** harus ditambahkan secara eksplisit ke setiap workspace.
* **Akun layanan** ditambahkan ke workspace di halaman [Akun layanan](https://platform.claude.com/keys/service-accounts) (`platform.claude.com/keys/service-accounts`) di Claude Console: pilih **Tambahkan ke ruang kerja** di menu akun tersebut atau di halamannya sendiri. Untuk melihat akun-akun dalam satu workspace, filter daftar berdasarkan workspace. Untuk menambahkannya, Anda harus merupakan admin organisasi, atau developer organisasi yang merupakan Admin Ruang Kerja di workspace tersebut.

<Note>
  Peran Penagihan Ruang Kerja tidak dapat ditetapkan secara manual. Peran ini diwarisi dari memiliki peran penagihan organisasi.
</Note>

### Pembuatan kunci berdasarkan peran

Developer Terbatas Workspace, Pengembang Ruang Kerja, dan Admin Ruang Kerja dapat membuat dua [jenis kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) di workspace mereka: kunci pribadi dan kunci workspace lawas. [Workspace Claude Code](https://platform.claude.com/docs/id/manage-claude/workspaces#claude-code-workspace) merupakan pengecualian. [Peran organisasi](https://platform.claude.com/docs/id/manage-claude/admin-api#organization-roles-and-permissions) seorang anggota menentukan apakah mereka dapat membuat kunci akun layanan, kunci untuk workspace default, atau kunci yang dicakupkan ke organisasi. Lihat [Siapa yang dapat membuat kunci apa](https://platform.claude.com/docs/id/manage-claude/api-keys#who-can-create-which-key) di halaman kunci API pengembang.

### Akses di platform cloud

Di platform berikut, “identity and access management” (manajemen identitas dan akses), atau IAM, dari penyedia cloud Anda mengontrol siapa yang dapat memanggil API di sebuah workspace. Anda tidak menetapkan anggota atau [peran workspace](https://platform.claude.com/docs/id/manage-claude/workspaces#workspace-roles-and-permissions), bahkan di Claude Console.

* **Claude Platform on AWS:** Sebuah permintaan menyebutkan workspace-nya di header `anthropic-workspace-id`. Kebijakan IAM yang menyebutkan [Amazon Resource Name (ARN)](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#workspace-scoping) workspace tersebut memberikan atau menolak akses ke workspace itu.

  * Jika Anda menggunakan satu workspace untuk setiap pelanggan Anda, kebijakan ini dapat membatasi setiap principal IAM ke workspace milik satu pelanggan.
  * Sesi Claude Console mencakup seluruh organisasi, dan beberapa halaman Console [tidak melalui pemeriksaan IAM](https://platform.claude.com/docs/id/api/claude-platform-on-aws-iam-actions#console-access).

* **Claude Models on Google Cloud (Anthropic managed):** Sebuah permintaan menyebutkan workspace-nya di [base URL](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests). Anda memberikan [peran IAM](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles) pada proyek Google Cloud Anda, sehingga sebuah peran berlaku untuk setiap workspace di proyek tersebut.

  * Workspace di proyek tersebut memisahkan sumber daya, tetapi tidak membatasi siapa yang dapat membaca, menggunakan, atau mengelola sumber daya tersebut.
  * Ketika orang atau layanan tidak boleh menjangkau sumber daya tertentu, simpan sumber daya tersebut di proyek terpisah. Setiap proyek memiliki organisasi Anthropic sendiri, jadi ulangi [penyiapan akun](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#set-up-your-account) di setiap proyek, mulai dari langkah 2 (mengaktifkan layanan).
  * Jika Anda menggunakan satu workspace untuk setiap pelanggan Anda, pemisahan bergantung pada aplikasi Anda yang mengirimkan ID workspace yang benar.

## Mengelola workspaces

<Note>
  Hanya admin organisasi yang dapat membuat workspaces. Pengguna dan developer organisasi harus ditambahkan ke workspaces oleh admin.
</Note>

### Menggunakan Console

Buat dan kelola workspace di halaman [Ruang kerja](https://platform.claude.com/settings/workspaces) di Claude Console.

#### Membuat workspace

<Steps>
  <Step title="Buka pengaturan workspace">
    Di Claude Console, buka halaman [Ruang kerja](https://platform.claude.com/settings/workspaces) (`platform.claude.com/settings/workspaces`).
  </Step>

  <Step title="Buka halaman Buat ruang kerja">
    Klik **Buat ruang kerja** untuk membuka halaman [Buat ruang kerja](https://platform.claude.com/settings/workspaces/new) (`platform.claude.com/settings/workspaces/new`) di Console.
  </Step>

  <Step title="Konfigurasikan workspace">
    Masukkan nama workspace dan pilih warna untuk identifikasi visual.
  </Step>

  <Step title="Buat workspace">
    Klik **Buat ruang kerja** untuk menyelesaikan.
  </Step>
</Steps>

<Tip>
  Untuk beralih antar workspace di Console, buka halaman yang termasuk dalam sebuah workspace, seperti [File](https://platform.claude.com/files) (`platform.claude.com/files`), dan gunakan pemilih workspace di sidebar.
</Tip>

#### Mengedit detail workspace

Untuk mengubah nama atau warna workspace:

1. Pilih workspace dari daftar.
2. Buka menu **Tindakan lainnya** (tiga titik) dan pilih **Edit detail**.
3. Perbarui nama atau warna dan simpan perubahan Anda.

<Note>
  Workspace default tidak dapat diganti nama, diarsipkan, atau dihapus.
</Note>

#### Menambahkan anggota ke workspace

1. Di Claude Console, buka halaman [Anggota](https://platform.claude.com/settings/members) (`platform.claude.com/settings/members`).
2. Klik **Tambahkan ke ruang kerja**.
3. Pilih workspace, anggota organisasi yang akan ditambahkan, dan [peran workspace](https://platform.claude.com/docs/id/manage-claude/workspaces#workspace-roles-and-permissions) mereka.
4. Klik **Tambahkan ke ruang kerja** untuk mengonfirmasi.

#### Menghapus anggota dari workspace

1. Di halaman [Anggota](https://platform.claude.com/settings/members) di Claude Console, pilih workspace dari menu dropdown **Ruang kerja**. Jika menu tersebut menampilkan **Semua**, **Hapus anggota** justru akan menghapus anggota tersebut dari organisasi Anda.
2. Di ujung baris anggota, buka menu **Tindakan lainnya** (tiga titik) dan pilih **Hapus anggota**.
3. Klik **Hapus** untuk mengonfirmasi.

<Note>
  Admin organisasi dan anggota penagihan tidak dapat dihapus dari workspaces selama mereka memegang peran organisasi tersebut.
</Note>

#### Menetapkan batas workspace

Anda menetapkan batas pengeluaran dan batas laju workspace di halaman Console yang berbeda. Untuk langkah-langkahnya, lihat [Menetapkan batas workspace](https://platform.claude.com/docs/id/manage-claude/workspaces#setting-workspace-limits).

#### Mengarsipkan workspace

<Warning>
  Pengarsipan workspace tidak dapat dibatalkan. Dalam hitungan detik, tindakan ini mengarsipkan setiap kunci API pengembang yang dibuat untuk workspace tersebut. Kunci yang dicakupkan ke organisasi tidak dapat lagi bertindak di dalam workspace tersebut.
</Warning>

Jika Anda mengarsipkan workspace Claude Code, anggota organisasi Anda tidak dapat lagi masuk ke Claude Code melalui penagihan Console. Lihat bagian [Workspace Claude Code](https://platform.claude.com/docs/id/manage-claude/workspaces#claude-code-workspace) di halaman ini.

Untuk mengarsipkan workspace, buka menu **Tindakan lainnya** (tiga titik) miliknya dan pilih **Arsipkan ruang kerja**. Pengarsipan menonaktifkan workspace dan mempertahankan data historisnya untuk pelaporan.

Admin API tetap mencantumkan kunci-kunci workspace tersebut, ditandai sebagai diarsipkan.

### Menggunakan Admin API

Kelola workspaces secara terprogram menggunakan [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api).

<Check>
  **Kredensial Admin API diperlukan.** Endpoint ini merupakan bagian dari Admin API.
</Check>

Lakukan autentikasi dengan [kunci Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api-keys) atau token OAuth dengan cakupan `org:admin`. Anda juga dapat menggunakan kunci akun pribadi atau akun layanan yang dicakupkan ke organisasi. Kunci akun pribadi atau akun layanan memiliki izin dari pengguna atau akun layanannya. Kunci yang dicakupkan ke satu workspace, termasuk kunci workspace, tidak dapat digunakan. Lihat bagian [Autentikasi](https://platform.claude.com/docs/id/manage-claude/admin-api#authentication) di halaman Admin API.

Di Claude Models on Google Cloud (Anthropic managed) dan Claude Platform on AWS, gunakan base URL dan kredensial platform tersebut sebagai gantinya. Lihat bagian [Platform cloud](https://platform.claude.com/docs/id/manage-claude/admin-api#cloud-platforms) di halaman Admin API.

Contoh berikut membaca kunci Admin API dari variabel lingkungan `ANTHROPIC_API_KEY`. SDK mengekspos endpoint ini di bawah `client.organization.workspaces` (csharp, go: `client.Organization.Workspaces`; java, rust: `client.organization().workspaces()`; php: `$client->organization->workspaces`).

Membuat workspace:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/workspaces" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{"name": "Production"}'
  ```

  ```bash CLI
  ant organization:workspaces create --name Production
  ```

  ```python Python
  client = anthropic.Anthropic()

  workspace = client.organization.workspaces.create(name="Production")

  print(f"id: {workspace.id}")
  print(f"name: {workspace.name}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const workspace = await client.organization.workspaces.create({ name: "Production" });

  console.log(`id: ${workspace.id}`);
  console.log(`name: ${workspace.name}`);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var workspace = await client.Organization.Workspaces.Create(new()
  {
      Name = "Production"
  });

  Console.WriteLine($"id: {workspace.ID}");
  Console.WriteLine($"name: {workspace.Name}");
  ```

  ```go Go
  client := anthropic.NewClient()

  workspace, err := client.Organization.Workspaces.New(context.Background(), anthropic.OrganizationWorkspaceNewParams{
  	Name: "Production",
  })
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", workspace.ID)
  fmt.Printf("name: %s\n", workspace.Name)
  ```

  ```java Java
  import com.anthropic.models.organization.workspaces.WorkspaceCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = WorkspaceCreateParams.builder()
          .name("Production")
          .build();
      var workspace = client.organization().workspaces().create(params);

      IO.println("id: " + workspace.id());
      IO.println("name: " + workspace.name());
  }
  ```

  ```php PHP
  $client = new Client();

  $workspace = $client->organization->workspaces->create(
      name: 'Production',
  );

  echo "id: {$workspace->id}\n";
  echo "name: {$workspace->name}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  workspace = client.organization.workspaces.create(name: "Production")

  puts "id: #{workspace.id}"
  puts "name: #{workspace.name}"
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  let client = Client::from_env()?;

  let params = WorkspaceCreateParams::new("Production");
  let workspace = client.organization().workspaces().create(params).await?;

  println!("id: {}", workspace.id);
  println!("name: {}", workspace.name);
  ```
</CodeGroup>

Menampilkan daftar workspace:

<CodeGroup>
  ```bash cURL
  # Mengembalikan satu halaman.
  curl "https://api.anthropic.com/v1/organizations/workspaces?limit=10&include_archived=false" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization:workspaces list --limit 10 --include-archived=false
  ```

  ```python Python
  client = anthropic.Anthropic()

  workspaces = client.organization.workspaces.list(limit=10, include_archived=False)

  # Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menetapkan ukuran halaman, bukan total.
  for workspace in workspaces:
      print(f"{workspace.id}: {workspace.name}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const workspaces = await client.organization.workspaces.list({
    limit: 10,
    include_archived: false
  });

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
  for await (const workspace of workspaces) {
    console.log(`${workspace.id}: ${workspace.name}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var workspaces = await client.Organization.Workspaces.List(new()
  {
      Limit = 10,
      IncludeArchived = false
  });

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `Limit` menentukan ukuran halaman, bukan total.
  await foreach (var workspace in workspaces.Paginate())
  {
      Console.WriteLine($"{workspace.ID}: {workspace.Name}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  workspaces := client.Organization.Workspaces.ListAutoPaging(context.Background(), anthropic.OrganizationWorkspaceListParams{
  	Limit:           anthropic.Int(10),
  	IncludeArchived: anthropic.Bool(false),
  })

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `Limit` menentukan ukuran halaman, bukan total.
  for workspaces.Next() {
  	workspace := workspaces.Current()
  	fmt.Printf("%s: %s\n", workspace.ID, workspace.Name)
  }
  if err := workspaces.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.organization.workspaces.WorkspaceListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = WorkspaceListParams.builder()
          .limit(10)
          .includeArchived(false)
          .build();
      var workspaces = client.organization().workspaces().list(params);

      // Otomatis mengambil halaman tambahan sesuai kebutuhan, jadi `limit` menetapkan ukuran halaman, bukan jumlah total.
      for (var workspace : workspaces.autoPager()) {
          IO.println(workspace.id() + ": " + workspace.name());
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $workspaces = $client->organization->workspaces->list(
      limit: 10,
      includeArchived: false,
  );

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
  foreach ($workspaces->pagingEachItem() as $workspace) {
      echo "{$workspace->id}: {$workspace->name}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  workspaces = client.organization.workspaces.list(limit: 10, include_archived: false)

  # Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menetapkan ukuran halaman, bukan total.
  workspaces.auto_paging_each do |workspace|
    puts "#{workspace.id}: #{workspace.name}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = WorkspaceListParams::new().limit(10).include_archived(false);
  let mut workspaces = client.organization().workspaces().list(params).auto_pager();

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan jumlah total.
  while let Some(workspace) = workspaces.try_next().await? {
      println!("{}: {}", workspace.id, workspace.name);
  }
  ```
</CodeGroup>

Mengarsipkan workspace:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/workspaces/wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ/archive" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant organization:workspaces archive \
    --workspace-id wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ
  ```

  ```python Python
  client = anthropic.Anthropic()

  workspace = client.organization.workspaces.archive("wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ")

  print(f"id: {workspace.id}")
  print(f"archived_at: {workspace.archived_at}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const workspace = await client.organization.workspaces.archive(
    "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"
  );

  console.log(`id: ${workspace.id}`);
  console.log(`archived_at: ${workspace.archived_at}`);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var workspace = await client.Organization.Workspaces.Archive(
      "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"
  );

  Console.WriteLine($"id: {workspace.ID}");
  Console.WriteLine($"archived_at: {workspace.ArchivedAt:O}");
  ```

  ```go Go
  client := anthropic.NewClient()

  workspace, err := client.Organization.Workspaces.Archive(context.Background(), "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ")
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", workspace.ID)
  fmt.Printf("archived_at: %s\n", workspace.ArchivedAt)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var workspace = client.organization().workspaces()
      .archive("wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ");

  IO.println("id: " + workspace.id());
  IO.println("archived_at: " + workspace.archivedAt().orElseThrow());
  ```

  ```php PHP
  $client = new Client();

  $workspace = $client->organization->workspaces->archive(
      workspaceID: 'wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ',
  );

  echo "id: {$workspace->id}\n";
  echo "archived_at: {$workspace->archivedAt?->format(DATE_ATOM)}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  workspace_id = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"
  workspace = client.organization.workspaces.archive(workspace_id)

  puts "id: #{workspace.id}"
  puts "archived_at: #{workspace.archived_at}"
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let workspace = client
      .organization()
      .workspaces()
      .archive("wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ")
      .await?;

  println!("id: {}", workspace.id);
  if let Some(archived_at) = &workspace.archived_at {
      println!("archived_at: {archived_at}");
  }
  ```
</CodeGroup>

Untuk detail parameter lengkap dan skema respons, lihat [referensi API Workspaces](https://platform.claude.com/docs/id/api/organization/workspaces/retrieve).

### Mengelola anggota workspace

Menambahkan anggota ke workspace:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/workspaces/wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ/members" \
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

Memperbarui peran anggota:

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/workspaces/wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ/members/user_01WxYzAbCdEfGhJkMnPqRsTu" \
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

Menghapus anggota dari workspace:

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
      "user_01WxYzAbCdEfGhJkMnPqRsTu",
      workspace_id="wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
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

Untuk detail parameter lengkap, lihat [referensi API anggota workspace](https://platform.claude.com/docs/id/api/organization/workspaces/members/retrieve).

## Kunci API dan pencakupan sumber daya

Selain permintaan tingkat organisasi, seperti permintaan Admin API, setiap permintaan berjalan di tepat satu workspace. Permintaan tersebut hanya dapat mengakses sumber daya dalam workspace tersebut. Workspace tempat permintaan sebuah kunci berjalan bergantung pada jenis dan cakupan kunci tersebut: lihat [Jenis kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) di halaman kunci API pengembang.

Di Claude Models on Google Cloud (Anthropic managed) dan Claude Platform on AWS, jenis-jenis kunci ini tidak berlaku. Permintaan itu sendiri yang menyebutkan workspace, seperti yang dijelaskan di [Akses di platform cloud](https://platform.claude.com/docs/id/manage-claude/workspaces#access-on-cloud-platforms).

Sumber daya yang dicakupkan ke workspace meliputi:

* **File** yang dibuat melalui [Files API](https://platform.claude.com/docs/id/build-with-claude/files)
* **Message Batches** yang dibuat melalui [Batch API](https://platform.claude.com/docs/id/build-with-claude/batch-processing)
* **Skills** yang dibuat melalui [Skills API](https://platform.claude.com/docs/id/build-with-claude/skills-guide)

[Cache prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) juga diisolasi berdasarkan workspace di Claude API dan di [beberapa platform cloud](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#cache-storage-and-sharing).

Beberapa sumber daya dikelola secara berbeda:

* **[Tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/overview)** dikelola dengan token OAuth `workspace:manage_tunnels` yang diperoleh melalui [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation), bukan kunci API.

  * Tunnel dibuat di workspace. Daftar **Tunnel MCP** Console serta pemilih server MCP untuk Claude Managed Agents menampilkan tunnel di workspace saat ini saja.
  * Batas 10 tunnel aktif berlaku di seluruh organisasi.
  * Di Claude Console, pengelolaan tunnel memerlukan peran organisasi admin. Developer organisasi dapat melihat tunnel di sana tetapi tidak dapat mengubahnya.

* **Ruang kerja** itu sendiri dan **anggota organisasi** dikelola di tingkat organisasi melalui [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api). Untuk kredensial yang diterimanya, lihat [Menggunakan Admin API](https://platform.claude.com/docs/id/manage-claude/workspaces#using-the-admin-api).

Untuk menemukan ID workspace, gunakan salah satu dari cara berikut:

* Kolom **ID** di halaman [Ruang kerja](https://platform.claude.com/settings/workspaces) di Claude Console. Halaman tersebut juga mencantumkan workspace default.
* [Daftar Workspace](https://platform.claude.com/docs/id/api/organization/workspaces/list) di Admin API. Endpoint ini menyertakan workspace default hanya jika Anda meneruskan `include_default=true`.

## Mengidentifikasi workspace di balik respons API

Respons Claude API menyertakan header `anthropic-workspace-id` bersama dengan [header respons](https://platform.claude.com/docs/id/api/overview#response-headers) `request-id` dan `anthropic-organization-id`. Nilainya adalah ID berawalan `wrkspc_` dari workspace yang ditentukan oleh kunci API atau token akses permintaan, termasuk ketika workspace tersebut adalah workspace default. Misalnya, respons yang berhasil menyertakan header seperti ini:

```http
HTTP/1.1 200 OK
request-id: req_018EeWyXxfu5pfWkrYcMdjWG
anthropic-organization-id: 0d0e7a3b-52f1-4c7e-9a51-3f6f2f7c1b9e
anthropic-workspace-id: wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ
```

Header tidak ada ketika kredensial tidak mengarah ke workspace (misalnya, pada permintaan Admin API) atau ketika permintaan gagal sebelum autentikasi selesai, seperti kesalahan 401.

Contoh berikut mengirim permintaan Messages API dan membaca ID workspace dari header respons. Tetapkan `ANTHROPIC_API_KEY` ke kunci yang dicakupkan ke satu workspace (lihat [Cakupan kunci API pengembang](https://platform.claude.com/docs/id/manage-claude/api-keys#scope)), bukan ke kunci Admin API:

<CodeGroup>
  ```bash cURL
  # -i mencetak header respons, termasuk anthropic-workspace-id, sebelum body
  curl -sS -i https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-5",
      "max_tokens": 1024,
      "messages": [{"role": "user", "content": "Hello, Claude"}]
    }'
  ```

  ```bash CLI
  # --debug mencetak respons HTTP, termasuk header
  # Anthropic-Workspace-Id, ke stderr
  ant --debug messages create \
    --model claude-opus-5-5 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello, Claude"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  response = client.messages.with_raw_response.create(
      model="claude-opus-5-5",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
  )
  workspace_id = response.headers.get("anthropic-workspace-id")
  print(f"Workspace ID: {workspace_id}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const { response } = await client.messages
    .create({
      model: "claude-opus-5-5",
      max_tokens: 1024,
      messages: [{ role: "user", content: "Hello, Claude" }]
    })
    .withResponse();
  console.log("Workspace ID:", response.headers.get("anthropic-workspace-id"));
  ```

  ```csharp C#
  AnthropicClient client = new();

  using var response = await client.WithRawResponse.Messages.Create(new()
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello, Claude" }]
  });
  var workspaceId = response.GetHeaderValues("anthropic-workspace-id").First();
  Console.WriteLine($"Workspace ID: {workspaceId}");
  ```

  ```go Go
  client := anthropic.NewClient()

  var response *http.Response
  _, err := client.Messages.New(
  	context.Background(),
  	anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_5,
  		MaxTokens: 1024,
  		Messages: []anthropic.MessageParam{
  			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, Claude")),
  		},
  	},
  	option.WithResponseInto(&response),
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println("Workspace ID:", response.Header.Get("anthropic-workspace-id"))
  ```

  ```java Java
  import com.anthropic.client.AnthropicClient;
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.core.http.HttpResponseFor;
  import com.anthropic.models.messages.Message;
  import com.anthropic.models.messages.MessageCreateParams;
  import com.anthropic.models.messages.Model;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      HttpResponseFor<Message> response = client.messages().withRawResponse().create(
          MessageCreateParams.builder()
              .model(Model.CLAUDE_OPUS_5_5)
              .maxTokens(1024)
              .addUserMessage("Hello, Claude")
              .build()
      );

      String workspaceId = response.headers().values("anthropic-workspace-id").getFirst();
      IO.println("Workspace ID: " + workspaceId);
  }
  ```

  ```php PHP
  $client = new Client();

  $response = $client->messages->raw->create([
      'model' => Model::CLAUDE_OPUS_5_5,
      'maxTokens' => 1024,
      'messages' => [['role' => 'user', 'content' => 'Hello, Claude']],
  ]);
  echo 'Workspace ID: ' . $response->getHeaderLine('anthropic-workspace-id') . "\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  # Baca header respons di middleware per-permintaan, yang menerima
  # respons HTTP mentah sebelum SDK mem-parsing-nya
  workspace_id = nil
  read_workspace_id = lambda do |request, call_next|
    response = call_next.call(request)
    # Kunci di response.headers menggunakan huruf kecil
    workspace_id = response.headers["anthropic-workspace-id"]
    response
  end

  client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    request_options: { middleware: [read_workspace_id] }
  )
  puts "Workspace ID: #{workspace_id}"
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = MessageParam::user("Hello, Claude");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_5)
      .max_tokens(1024)
      .messages([question])
      .build();
  let message = client.messages().create(params).await?;
  if let Some(workspace_id) = message.request_workspace_id() {
      println!("Workspace ID: {workspace_id}");
  }
  ```
</CodeGroup>

```text Output wrap
Workspace ID: wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ
```

Accessor yang sama membaca header dari endpoint Claude API lainnya juga, termasuk API [Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview). Misalnya, baca `anthropic-workspace-id` dari respons yang [membuat sesi](https://platform.claude.com/docs/id/managed-agents/sessions) untuk mencatat workspace mana yang memiliki sesi tersebut.

Dengan ID workspace dari respons, Anda dapat:

* Mengonfirmasi penggunaan, biaya, dan [batas laju](https://platform.claude.com/docs/id/api/rate-limits) workspace mana yang memperhitungkan permintaan tersebut
* Mencocokkannya dengan field `workspace_id` pada baris [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api), yang memuat ID yang sama ini untuk workspace default
* Mencocokkannya dengan field `scope` pada kunci API pengembang di [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api), yang memuat ID workspace tempat kunci tersebut dicakupkan, termasuk workspace default
* Meneruskannya ke [Dapatkan Workspace](https://platform.claude.com/docs/id/api/organization/workspaces/retrieve) dengan [kunci Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api-keys) untuk memeriksa apakah itu workspace default Anda, yang dikembalikan dengan `"name": "Default"`
* Menemukan sumber daya permintaan, seperti sesi, file, batch pesan, dan skills: cari nama workspace di halaman [Ruang kerja](https://platform.claude.com/settings/workspaces) di Claude Console, lalu pilih workspace tersebut di pemilih workspace pada halaman seperti [File](https://platform.claude.com/files)

## Batas workspace

Anda dapat menetapkan batas pengeluaran dan batas laju khusus untuk setiap workspace untuk melindungi dari penggunaan berlebihan dan memastikan distribusi sumber daya yang adil.

### Menetapkan batas workspace

Batas workspace dapat menjaga workspace tetap di bawah batas organisasi Anda, tetapi tidak dapat menaikkan batas tersebut:

* **Batas pengeluaran:** Batasi pengeluaran bulanan untuk sebuah workspace. Untuk menetapkannya, buka [Batas pengeluaran di Claude Console](https://platform.claude.com/spending/spend-limits) (`platform.claude.com/spending/spend-limits`). Di bawah **Batas ruang kerja**, pilih workspace dari menu dropdown. Lalu klik **Tetapkan batas** atau **Sesuaikan batas** di samping **Batas pengeluaran bulanan**. Jika Anthropic menagih organisasi Anda secara langsung, Anda juga dapat menyiapkan peringatan email untuk saat pengeluaran mencapai jumlah yang Anda pilih: klik **Tambahkan notifikasi** atau **Edit** di samping **Notifikasi email**.
* **Batas laju:** Membatasi permintaan per menit, token input per menit, atau token output per menit. Untuk menetapkannya, buka [Batas laju di Claude Console](https://platform.claude.com/spending/rate-limits), pilih workspace dari menu dropdown **Ruang kerja**, dan klik **Edit** di samping model.

<Note>
  - Batas pengeluaran pada workspace default tidak tersedia di [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed) maupun [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws).
  - Jika tidak ditetapkan, batas workspace sama dengan batas organisasi.
  - Batas tingkat organisasi selalu berlaku, meskipun total batas workspace melebihinya.
</Note>

Batas pengeluaran pada workspace default mungkin tidak menghitung atau menghentikan sebagian penggunaan di workspace tersebut. Ini mencakup penggunaan dari Claude Console (seperti playground) dan dari sesi Claude Managed Agents. Ini juga mencakup penggunaan Claude Code atau Claude Desktop ketika anggota masuk dengan akun Claude Console dan menggunakan workspace default. [Batas pengeluaran](https://platform.claude.com/docs/id/api/rate-limits#setting-your-own-spend-limit) organisasi Anda berlaku untuk semua penggunaan ini.

Untuk informasi terperinci tentang “rate limit” (batas laju) dan cara kerjanya, lihat [Batas laju](https://platform.claude.com/docs/id/api/rate-limits). Anda juga dapat membaca batas laju organisasi dan workspace Anda saat ini serta menetapkan batas laju workspace secara terprogram dengan [Rate Limits API](https://platform.claude.com/docs/id/manage-claude/rate-limits-api), yang menyimpan nilai di atas batas organisasi tetapi tetap memberlakukan yang lebih rendah dari keduanya.

## Pelacakan penggunaan dan biaya

Lacak penggunaan dan biaya berdasarkan workspace menggunakan [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api):

<CodeGroup>
  ```bash cURL
  curl --globoff "https://api.anthropic.com/v1/organizations/analytics/usage?\
  starting_at=2026-09-01T00:00:00Z&\
  ending_at=2026-09-08T00:00:00Z&\
  workspace_ids[]=wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ&\
  group_by[]=workspace_id&\
  time_bucket_width=1d" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: analytics-usage-cost-2026-08-24" \
    -H "x-api-key: $ANTHROPIC_API_KEY"
  ```

  ```bash CLI
  ant beta:organization:analytics:usage list \
    --starting-at 2026-09-01T00:00:00Z \
    --ending-at 2026-09-08T00:00:00Z \
    --time-bucket-width 1d \
    --workspace-id wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ \
    --group-by workspace_id
  ```

  ```python Python
  client = anthropic.Anthropic()

  rows = client.beta.organization.analytics.usage.list(
      starting_at="2026-09-01T00:00:00Z",
      ending_at="2026-09-08T00:00:00Z",
      time_bucket_width="1d",
      workspace_ids=["wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"],
      group_by=["workspace_id"],
  )

  for row in rows:
      print(f"{row.starting_at} {row.group.workspace_id}: {row.usage.total_tokens}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const rows = await client.beta.organization.analytics.usage.list({
    starting_at: "2026-09-01T00:00:00Z",
    ending_at: "2026-09-08T00:00:00Z",
    time_bucket_width: "1d",
    workspace_ids: ["wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"],
    group_by: ["workspace_id"]
  });

  for await (const row of rows) {
    console.log(`${row.starting_at} ${row.group.workspace_id}: ${row.usage.total_tokens}`);
  }
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.Analytics;
  using Anthropic.Models.Beta.Organization.Analytics.Usage;

  AnthropicClient client = new();

  var page = await client.Beta.Organization.Analytics.Usage.List(
      new()
      {
          StartingAt = DateTimeOffset.Parse("2026-09-01T00:00:00Z"),
          EndingAt = DateTimeOffset.Parse("2026-09-08T00:00:00Z"),
          TimeBucketWidth = BetaAnalyticsTimeBucketWidth.Day,
          WorkspaceIds = ["wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"],
          GroupBy = [BetaAnalyticsUsageGroupBy.WorkspaceID],
      }
  );

  await foreach (var row in page.Paginate())
  {
      Console.WriteLine($"{row.StartingAt} {row.Group.WorkspaceID}: {row.Usage.TotalTokens}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  rows := client.Beta.Organization.Analytics.Usage.ListAutoPaging(context.Background(), anthropic.BetaOrganizationAnalyticsUsageListParams{
  	StartingAt:      time.Date(2026, time.September, 1, 0, 0, 0, 0, time.UTC),
  	EndingAt:        anthropic.Time(time.Date(2026, time.September, 8, 0, 0, 0, 0, time.UTC)),
  	TimeBucketWidth: anthropic.BetaAnalyticsTimeBucketWidthDay,
  	WorkspaceIDs:    []string{"wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"},
  	GroupBy:         []anthropic.BetaAnalyticsUsageGroupBy{anthropic.BetaAnalyticsUsageGroupByWorkspaceID},
  })

  for rows.Next() {
  	row := rows.Current()
  	fmt.Printf("%s %s: %d\n", row.StartingAt.Format(time.RFC3339), row.Group.WorkspaceID, row.Usage.TotalTokens)
  }
  if err := rows.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.organization.analytics.BetaAnalyticsTimeBucketWidth;
  import com.anthropic.models.beta.organization.analytics.usage.BetaAnalyticsUsageGroupBy;
  import com.anthropic.models.beta.organization.analytics.usage.UsageListParams;
  import java.time.OffsetDateTime;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = UsageListParams.builder()
          .startingAt(OffsetDateTime.parse("2026-09-01T00:00:00Z"))
          .endingAt(OffsetDateTime.parse("2026-09-08T00:00:00Z"))
          .timeBucketWidth(BetaAnalyticsTimeBucketWidth.DAY)
          .addWorkspaceId("wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ")
          .addGroupBy(BetaAnalyticsUsageGroupBy.WORKSPACE_ID)
          .build();
      var rows = client.beta().organization().analytics().usage().list(params);

      for (var row : rows.autoPager()) {
          IO.println(row.startingAt() + " " + row.group().workspaceId().orElse(null) + ": " + row.usage().totalTokens());
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $rows = $client->beta->organization->analytics->usage->list(
      startingAt: new \DateTimeImmutable('2026-09-01T00:00:00Z'),
      endingAt: new \DateTimeImmutable('2026-09-08T00:00:00Z'),
      timeBucketWidth: '1d',
      workspaceIDs: ['wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ'],
      groupBy: ['workspace_id'],
  );

  foreach ($rows->pagingEachItem() as $row) {
      $startingAt = $row->startingAt->format(\DateTimeInterface::ATOM);
      echo "{$startingAt} {$row->group->workspaceID}: {$row->usage->totalTokens}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  page = client.beta.organization.analytics.usage.list(
    starting_at: Time.utc(2026, 9, 1),
    ending_at: Time.utc(2026, 9, 8),
    time_bucket_width: :"1d",
    workspace_ids: ["wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"],
    group_by: [:workspace_id]
  )

  page.auto_paging_each do |row|
    puts "#{row.starting_at} #{row.group.workspace_id}: #{row.usage.total_tokens}"
  end
  ```

  ```rust Rust
  use anthropic::{
      Client, Timestamp,
      types::beta::organization::analytics::{
          BetaAnalyticsTimeBucketWidth,
          usage::{BetaAnalyticsUsageGroupBy, UsageListParams},
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let params = UsageListParams::builder()
          .starting_at(Timestamp::try_from("2026-09-01T00:00:00Z")?)
          .ending_at(Timestamp::try_from("2026-09-08T00:00:00Z")?)
          .time_bucket_width(BetaAnalyticsTimeBucketWidth::Day)
          .workspace_ids(["wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"])
          .group_by([BetaAnalyticsUsageGroupBy::WorkspaceId])
          .build();
      let mut rows = client
          .beta()
          .organization()
          .analytics()
          .usage()
          .list(params)
          .auto_pager();

      while let Some(row) = rows.try_next().await? {
          println!(
              "{} {}: {}",
              row.starting_at,
              row.group.workspace_id.as_deref().unwrap_or("none"),
              row.usage.total_tokens
          );
      }
      Ok(())
  }
  ```
</CodeGroup>

Penggunaan dan biaya di workspace default dilaporkan di bawah ID milik workspace default itu sendiri.

## Kasus penggunaan umum

### Pemisahan lingkungan

Buat workspaces terpisah untuk pengembangan, staging, dan produksi:

| Workspace | Tujuan |
| ----- | ----- |
| Pengembangan | Pengujian dan eksperimen dengan batas laju yang lebih rendah |
| Staging | Pengujian pra-produksi dengan batas seperti produksi |
| Produksi | Lalu lintas langsung dengan batas laju penuh dan pemantauan |

### Isolasi tim atau departemen

Tetapkan workspaces ke tim yang berbeda untuk alokasi biaya dan kontrol akses:

* **Tim engineering** dengan akses developer
* **Tim ilmu data** dengan kunci API mereka sendiri
* **Tim dukungan** dengan akses terbatas untuk alat pelanggan

Contoh-contoh ini bergantung pada [peran workspace](https://platform.claude.com/docs/id/manage-claude/workspaces#workspace-roles-and-permissions) dan kunci API, yang bekerja secara berbeda di Claude Models on Google Cloud (Anthropic managed) dan Claude Platform on AWS. Sebelum Anda merencanakan workspace Anda, baca [Akses di platform cloud](https://platform.claude.com/docs/id/manage-claude/workspaces#access-on-cloud-platforms).

### Organisasi berbasis proyek

Buat workspaces untuk proyek atau produk tertentu untuk melacak penggunaan dan biaya secara terpisah.

## Praktik terbaik

<Steps>
  <Step title="Rencanakan struktur workspace Anda">
    Pertimbangkan bagaimana Anda akan mengatur workspaces sebelum membuatnya. Pikirkan tentang kebutuhan penagihan, kontrol akses, dan pelacakan penggunaan.
  </Step>

  <Step title="Gunakan nama yang bermakna">
    Beri nama workspaces dengan jelas untuk menunjukkan tujuannya (misalnya, “Production - Customer Chatbot” atau “Dev - Internal Tools”).
  </Step>

  <Step title="Tetapkan batas yang sesuai">
    Konfigurasikan batas pengeluaran dan batas laju untuk mencegah biaya tak terduga dan memastikan distribusi sumber daya yang adil.
  </Step>

  <Step title="Audit akses secara teratur">
    Tinjau keanggotaan workspace secara berkala untuk memastikan hanya pengguna yang sesuai yang memiliki akses.
  </Step>

  <Step title="Pantau penggunaan">
    Gunakan [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api) untuk melacak konsumsi di tingkat workspace.
  </Step>
</Steps>

## FAQ

<AccordionGroup>
  <Accordion title="Apa itu workspace default?">
    Setiap organisasi memiliki workspace default yang tidak dapat diganti namanya, diarsipkan, atau dihapus. Untuk perbedaannya dengan workspace lain, lihat [Cara kerja workspaces](https://platform.claude.com/docs/id/manage-claude/workspaces#how-workspaces-work).
  </Accordion>

  <Accordion title="Apa itu workspace Claude Code?">
    Anthropic membuat workspace Claude Code secara otomatis pertama kali anggota organisasi Anda masuk ke Claude Code dengan akun Console mereka. Workspace ini mengisolasi kunci API, penggunaan, dan batas laju Claude Code dari beban kerja Anda yang lain. Lihat [workspace Claude Code](https://platform.claude.com/docs/id/manage-claude/workspaces#claude-code-workspace) untuk detailnya.
  </Accordion>

  <Accordion title="Apakah ada batas pada workspaces?">
    Ya. Setiap organisasi dapat memiliki hingga 1.000 workspace secara default, dan workspace yang diarsipkan serta workspace default tidak dihitung terhadap batas ini. Jika Anda membutuhkan lebih banyak, hubungi tim akun Anda.
  </Accordion>

  <Accordion title="Bagaimana peran organisasi memengaruhi akses workspace?">
    Admin organisasi secara otomatis mendapatkan peran Admin Ruang Kerja di semua workspaces. Anggota penagihan organisasi secara otomatis mendapatkan peran Penagihan Ruang Kerja. Pengguna dan developer organisasi harus ditambahkan secara manual ke setiap workspace.
  </Accordion>

  <Accordion title="Peran mana yang dapat ditetapkan di workspaces?">
    Pengguna dan developer organisasi dapat ditetapkan peran Admin Ruang Kerja, Pengembang Ruang Kerja, Developer Terbatas Workspace, atau Pengguna Ruang Kerja. Peran Penagihan Ruang Kerja tidak dapat ditetapkan secara manual; ia diwarisi dari memiliki peran `billing` organisasi.
  </Accordion>

  <Accordion title="Dapatkah peran workspace admin organisasi atau anggota penagihan diubah?">
    Tidak selama mereka memegang peran organisasi tersebut, dengan satu pengecualian: anggota penagihan dapat ditingkatkan ke peran Admin Ruang Kerja. Admin organisasi dan anggota penagihan juga tidak dapat dihapus dari workspaces selama mereka memegang peran tersebut. Untuk mengubah akses workspace mereka dengan cara lain, ubah peran organisasi mereka terlebih dahulu.
  </Accordion>

  <Accordion title="Apa yang terjadi pada akses workspace ketika peran organisasi berubah?">
    Jika admin organisasi atau anggota penagihan diturunkan menjadi pengguna atau developer, mereka kehilangan akses ke semua workspace kecuali workspace tempat peran mereka ditetapkan secara manual. Ketika pengguna dipromosikan ke peran admin atau penagihan, mereka mendapatkan akses otomatis ke semua workspace.
  </Accordion>

  <Accordion title="Apa yang terjadi pada kunci API ketika pengguna dihapus dari workspace?">
    Perilaku bergantung pada [jenis kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types).

    Kunci akun pribadi atau layanan berhenti bekerja di workspace segera setelah pengguna atau akun layanannya dihapus darinya. Kunci akun layanan tetap bekerja bahkan jika pengguna yang membuatnya dihapus. Kunci workspace (kunci lama tanpa pemilik) terus bekerja. Di [workspace Claude Code](https://platform.claude.com/docs/id/manage-claude/workspaces#claude-code-workspace), setiap kunci terikat ke anggota yang membuatnya dan berhenti bekerja ketika anggota tersebut dihapus.

    Kunci pribadi diarsipkan ketika penggunanya dihapus dari organisasi. Jika pengguna diundang kembali, mereka perlu membuat kunci baru; kunci yang diarsipkan tidak dipulihkan.
  </Accordion>
</AccordionGroup>

## Lihat juga

* [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api)
* [Referensi Admin API](https://platform.claude.com/docs/id/api/organization)
* [Batas laju](https://platform.claude.com/docs/id/api/rate-limits)
* [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api) dan [API Penggunaan dan Biaya](https://platform.claude.com/docs/id/manage-claude/usage-cost-api) lama
