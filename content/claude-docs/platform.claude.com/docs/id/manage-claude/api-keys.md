---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/api-keys
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: d607d65ca151ddb8a8ffbb2c70f7ada7423d9d224a5e631c20256af2e396e533
---

---
title: Kunci API pengembang
url: https://platform.claude.com/docs/id/manage-claude/api-keys
description: Bandingkan jenis kunci API pengembang, gunakan kunci, pilih workspace, dan kelola masa kedaluwarsa.
---

“Developer API key” (kunci API pengembang) adalah rahasia yang Anda buat di Claude Console dan kirimkan bersama setiap permintaan. Kunci cocok untuk alat yang memerlukannya dan untuk server yang tidak memiliki [penyedia identitas](https://platform.claude.com/docs/id/manage-claude/authentication#workload-identity-federation).

**Apakah ini kunci yang Anda butuhkan?** Sebuah “Developer API key” (kunci API pengembang) digunakan untuk memanggil Claude, sedangkan sebuah [kunci Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api-keys) digunakan untuk mengelola organisasi. Untuk membandingkan keduanya, lihat [dua jenis kunci API](https://platform.claude.com/docs/id/manage-claude/authentication#api-keys).

**Anda mungkin tidak memerlukan kunci.** Untuk memilih metode yang tidak menggunakan kunci, lihat [Pilih jalur Anda](https://platform.claude.com/docs/id/manage-claude/authentication#choose-your-path) di halaman Autentikasi.

## Jenis kunci

Saat Anda membuat kunci, pengaturan **Akun tertaut** menentukan jenisnya. Pilih diri Anda sendiri untuk kunci pribadi atau akun layanan untuk kunci akun layanan. **Tidak terhubung** membuat kunci workspace lawas.

Jika alat yang hanya Anda jalankan meminta kunci, gunakan kunci pribadi. Jika beban kerja yang dibagikan atau berjalan tanpa pengawasan harus menggunakan kunci, berikan kunci akun layanan, yang tidak berhenti berfungsi ketika satu orang keluar.

Jenis kunci menentukan sebagai siapa kunci bertindak, di mana kunci berfungsi, dan kapan kunci berhenti berfungsi:

* **Kunci pribadi:** Bertindak sebagai Anda, dengan peran Anda. Berfungsi di satu workspace atau di workspace tempat peran Anda mengizinkan penggunaan API (lihat [Peran dan izin workspace](https://platform.claude.com/docs/id/manage-claude/workspaces#workspace-roles-and-permissions) di halaman Workspace). Berhenti berfungsi ketika Anda keluar dari organisasi atau dihapus dari organisasi.
* **Kunci akun layanan:** Bertindak sebagai sebuah [akun layanan](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#service-accounts). Berfungsi di satu workspace atau di workspace tempat peran akun layanan mengizinkan penggunaan API. Berhenti berfungsi ketika akun layanan diarsipkan.
* **Kunci workspace (lawas):** Tidak bertindak sebagai siapa pun. Berfungsi di workspace tempat kunci tersebut dibuat. Berhenti berfungsi ketika workspace tersebut diarsipkan.

Kunci pribadi dan kunci akun layanan terikat pada sebuah identitas, sehingga kunci tersebut tidak tetap aktif lebih lama dari orang atau akun layanan yang memilikinya.

Kunci workspace bersifat lawas, jadi gunakan kunci pribadi atau kunci akun layanan untuk integrasi baru. Untuk beralih dari kunci workspace, lihat [Mengganti kunci workspace](https://platform.claude.com/docs/id/manage-claude/api-keys#replacing-workspace-api-keys).

### Cakupan

Kunci pribadi atau kunci akun layanan dibatasi cakupannya ke satu workspace atau ke organisasi:

* **Dibatasi ke satu workspace:** Kunci hanya berfungsi di workspace tersebut. Kunci juga berhenti berfungsi ketika pemiliknya kehilangan akses ke workspace tersebut atau ketika workspace tersebut diarsipkan.
* **Dibatasi ke organisasi:** Kunci berfungsi di beberapa workspace, sehingga setiap permintaan Claude API menyebutkan salah satunya (lihat [Memilih workspace](https://platform.claude.com/docs/id/manage-claude/api-keys#select-a-workspace)).

## Kedaluwarsa kunci

Anda memilih masa kedaluwarsa kunci saat membuatnya di halaman [Kunci API](https://platform.claude.com/keys/api-keys) (`platform.claude.com/keys/api-keys`) di Claude Console, dan Anda tidak dapat mengubah masa kedaluwarsa tersebut setelahnya. Pilihannya adalah:

* Preset: 3 jam, 1 hari, 7 hari, atau 30 hari
* Tanggal dan waktu kustom
* **Tidak pernah**, untuk kunci yang Anda simpan di pengelola rahasia dan rotasi sendiri

Jika organisasi Anda memiliki kebijakan masa kedaluwarsa maksimum, Console membatasi preset dan tanggal kustom hingga batas maksimum tersebut dan tidak menawarkan **Tidak pernah**.

Jika kunci berlaku setidaknya 3 hari, Anthropic mengirim email kepada pembuat kunci sebelum kunci kedaluwarsa.

Setelah kunci kedaluwarsa, permintaan yang dibuat dengannya mengembalikan 401 `authentication_error`. Kunci yang kedaluwarsa hanya dapat dihapus, tidak dapat diaktifkan kembali, jadi buat kunci baru untuk memulihkan akses.

Tabel kunci API di Console menampilkan masa kedaluwarsa setiap kunci. [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api) melaporkan `expires_at` setiap kunci pada [Daftar Kunci API](https://platform.claude.com/docs/id/api/organization/api_keys/list) dan [Ambil Kunci API](https://platform.claude.com/docs/id/api/organization/api_keys/retrieve), sehingga Anda dapat merotasi kunci sebelum kedaluwarsa.

## Siapa yang dapat membuat kunci apa

| Kunci | Siapa yang dapat membuatnya |
| ----- | ----- |
| Kunci pribadi, dibatasi ke satu workspace | Workspace Developer, Workspace Limited Developer, atau Workspace Admin di workspace tersebut. Developer organisasi yang menjadi anggota workspace tersebut juga dapat membuatnya. Admin organisasi memiliki peran Workspace Admin di setiap workspace. |
| Kunci pribadi, dibatasi ke organisasi | Developer dan admin organisasi |
| Kunci akun layanan | Admin organisasi |
| Kunci workspace (lawas) | Workspace Developer, Workspace Limited Developer, atau Workspace Admin di workspace tersebut. Admin organisasi memiliki peran Workspace Admin di setiap workspace. |

Workspace default tidak memiliki daftar anggota, sehingga developer dan admin organisasi dapat membuat kunci pribadi dan kunci workspace di sana.

Untuk mengetahui apa yang diizinkan setiap peran, lihat [Peran dan izin organisasi](https://platform.claude.com/docs/id/manage-claude/admin-api#organization-roles-and-permissions) di halaman Admin API dan [Peran dan izin workspace](https://platform.claude.com/docs/id/manage-claude/workspaces#workspace-roles-and-permissions) di halaman Workspace.

Admin organisasi dapat menonaktifkan pembuatan kunci di halaman [Keamanan](https://platform.claude.com/settings/security) di Claude Console. **Izinkan pembuatan kunci API baru** mengontrol seluruh organisasi. **Izinkan pembuatan kunci API baru di ruang kerja default** hanya mengontrol kunci yang dibatasi ke workspace default.

Jika Anda tidak dapat membuat kunci yang Anda perlukan, apa yang harus dilakukan bergantung pada penyebabnya:

* **Anda memiliki peran user organisasi:** Gunakan workspace tempat Anda menjadi Workspace Developer, Workspace Limited Developer, atau Workspace Admin. Di halaman [Kunci API](https://platform.claude.com/keys/api-keys), klik **Buat kunci**. Jika dialog terlebih dahulu menawarkan cara lain untuk terhubung, klik **Di tempat lain** atau **Lanjutkan dengan kunci API**. Kemudian, atur **Cakupan** ke workspace tersebut.
* **Buat kunci tidak ada atau dinonaktifkan, atau Console menyatakan Anda tidak memiliki izin:** Minta bantuan admin organisasi. Mereka dapat mengubah peran Anda, mengubah pengaturan pembuatan kunci, atau membuat kunci akun layanan untuk beban kerja Anda.

## Membuat dan menggunakan kunci

Untuk membuat kunci langkah demi langkah, lihat [Dapatkan kunci API Claude Anda](https://platform.claude.com/docs/id/get-api-key).

SDK dan CLI membaca kunci dari variabel lingkungan `ANTHROPIC_API_KEY`. Permintaan HTTP langsung mengirimkan kunci di header `Authorization` setelah `Bearer`. Permintaan juga dapat mengirimkannya di header lawas `x-api-key` sebagai gantinya. Kirimkan hanya salah satunya. Dengan `Authorization`, permintaan terlihat seperti ini:

```http
POST /v1/messages
Authorization: Bearer YOUR_API_KEY
anthropic-version: 2026-10-21
content-type: application/json
```

Jauhkan kunci dari kontrol sumber, kode sisi klien, dan prompt. Untuk mengatur `ANTHROPIC_API_KEY` di shell Anda, termasuk di Windows, lihat [Kunci API](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#api-key) di halaman opsi autentikasi CLI.

Contoh berikut menunjukkan cara setiap alat menerima kunci:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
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
  export ANTHROPIC_API_KEY=sk-ant-...
  ```

  ```python Python
  client = Anthropic()  # reads ANTHROPIC_API_KEY
  # Atau teruskan kunci yang Anda muat dari pengelola rahasia:
  # client = Anthropic(api_key=key_from_your_secrets_manager)
  ```

  ```typescript TypeScript
  const client = new Anthropic(); // reads ANTHROPIC_API_KEY
  // Atau teruskan kunci yang Anda muat dari secrets manager (pengelola rahasia):
  // const client = new Anthropic({ apiKey: keyFromYourSecretsManager });
  ```

  ```csharp C#
  AnthropicClient client = new(); // reads ANTHROPIC_API_KEY
  // Atau teruskan kunci yang Anda muat dari pengelola rahasia (secrets manager):
  // AnthropicClient client = new() { ApiKey = keyFromYourSecretsManager };
  ```

  ```go Go
  client := anthropic.NewClient() // reads ANTHROPIC_API_KEY
  // Atau teruskan kunci yang Anda muat dari pengelola rahasia
  // (impor github.com/anthropics/anthropic-sdk-go/v2/option):
  // client := anthropic.NewClient(option.WithAPIKey(keyFromYourSecretsManager))
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv(); // reads ANTHROPIC_API_KEY
  // Atau teruskan kunci yang Anda muat dari pengelola rahasia:
  // AnthropicClient client = AnthropicOkHttpClient.builder()
  //     .apiKey(keyFromYourSecretsManager)
  //     .build();
  ```

  ```php PHP
  $client = new Client(); // reads ANTHROPIC_API_KEY
  // Atau teruskan kunci yang Anda muat dari pengelola rahasia:
  // $client = new Client(apiKey: $keyFromYourSecretsManager);
  ```

  ```ruby Ruby
  client = Anthropic::Client.new # reads ANTHROPIC_API_KEY
  # Atau teruskan kunci yang Anda muat dari pengelola rahasia:
  # client = Anthropic::Client.new(api_key: key_from_your_secrets_manager)
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?; // reads ANTHROPIC_API_KEY

  // Atau teruskan kunci yang Anda muat dari pengelola rahasia:
  // let client = anthropic::Client::new(key_from_your_secrets_manager)?;
  ```
</CodeGroup>

### Menjalankan contoh dokumentasi dengan kunci

Pertama, atur `ANTHROPIC_API_KEY` ke kunci Anda. Jika kunci dibatasi ke organisasi, setiap contoh Claude API juga harus menyebutkan workspace (lihat [Memilih workspace](https://platform.claude.com/docs/id/manage-claude/api-keys#select-a-workspace)). Hal lain yang perlu Anda ubah bergantung pada contohnya:

* **Contoh SDK dan CLI, serta contoh cURL yang mengirim `x-api-key`:** Tidak ada yang perlu diubah lagi. Contoh tersebut membaca `ANTHROPIC_API_KEY`.
* **Contoh cURL yang menggunakan masuk melalui CLI:** Contoh ini mengirim `Authorization: Bearer $(ant auth print-credentials --access-token)`. Ubah menjadi `Authorization: Bearer $ANTHROPIC_API_KEY`.

## Memilih workspace

Apakah permintaan menyebutkan workspace bergantung pada cakupan kunci:

* **Dibatasi ke satu workspace:** Permintaan dapat menghilangkan header `anthropic-workspace-id`. Jika Anda mengirim header tersebut, header harus menyebutkan workspace milik kunci itu sendiri.
* **Dibatasi ke organisasi:** Setiap permintaan Claude API harus menyebutkan workspace di header `anthropic-workspace-id`. Jangan sertakan header tersebut dalam permintaan Admin API, yang menolaknya.

Untuk menemukan ID workspace, gunakan salah satu dari cara berikut:

* Kolom **ID** di halaman [Ruang kerja](https://platform.claude.com/settings/workspaces) di Claude Console. Halaman tersebut juga mencantumkan workspace default.
* [Daftar Workspace](https://platform.claude.com/docs/id/api/organization/workspaces/list) di Admin API. Endpoint ini menyertakan workspace default hanya jika Anda meneruskan `include_default=true`.

Contoh berikut mengatur header pada satu permintaan. Dengan SDK, Anda juga dapat mengaturnya sekali untuk setiap permintaan dari sebuah klien:

<CodeGroup>
  ```bash cURL
  # Wajib pada setiap permintaan Claude API untuk kunci yang dicakup ke organisasi.
  # Hilangkan header anthropic-workspace-id untuk kunci yang dicakup ke satu workspace.
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-workspace-id: wrkspc_01AbCdEfGhJkLmNpQrStUvWx" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-5",
      "max_tokens": 1024,
      "messages": [{"role": "user", "content": "Hello, Claude"}]
    }'
  ```

  ```bash CLI
  # Wajib pada setiap permintaan Claude API untuk kunci yang cakupannya organisasi.
  # Hilangkan --workspace-id untuk kunci yang cakupannya satu workspace.
  ant messages create \
    --workspace-id wrkspc_01AbCdEfGhJkLmNpQrStUvWx \
    --model claude-opus-5-5 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello, Claude"}'
  ```

  ```python Python
  client = Anthropic()  # reads ANTHROPIC_API_KEY

  # Wajib pada setiap permintaan Claude API untuk kunci yang cakupannya organisasi.
  # Hilangkan extra_headers untuk kunci yang cakupannya satu workspace.
  message = client.messages.create(
      model="claude-opus-5-5",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
      extra_headers={"anthropic-workspace-id": "wrkspc_01AbCdEfGhJkLmNpQrStUvWx"},
  )
  print(message.content)

  # Atau atur sekali untuk setiap permintaan dari klien ini:
  workspace_client = Anthropic(
      default_headers={"anthropic-workspace-id": "wrkspc_01AbCdEfGhJkLmNpQrStUvWx"},
  )
  ```

  ```typescript TypeScript
  const client = new Anthropic(); // reads ANTHROPIC_API_KEY

  // Wajib pada setiap permintaan Claude API untuk kunci yang cakupannya organisasi.
  // Hilangkan argumen kedua untuk kunci yang cakupannya satu workspace.
  const message = await client.messages.create(
    {
      model: "claude-opus-5-5",
      max_tokens: 1024,
      messages: [{ role: "user", content: "Hello, Claude" }]
    },
    { headers: { "anthropic-workspace-id": "wrkspc_01AbCdEfGhJkLmNpQrStUvWx" } }
  );
  console.log(message.content);

  // Atau atur sekali untuk setiap permintaan dari klien ini:
  const workspaceClient = new Anthropic({
    defaultHeaders: { "anthropic-workspace-id": "wrkspc_01AbCdEfGhJkLmNpQrStUvWx" }
  });
  ```

  ```csharp C#
  AnthropicClient client = new(); // reads ANTHROPIC_API_KEY

  MessageCreateParams parameters = new()
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello, Claude" }],
  };

  // Wajib ada di setiap permintaan Claude API untuk kunci yang dicakup ke organisasi.
  // Panggil client.Messages.Create(parameters) secara langsung untuk kunci yang dicakup ke satu workspace.
  var message = await client
      .WithOptions(options =>
          options with
          {
              ExtraHeaders = new Dictionary<string, string>
              {
                  ["anthropic-workspace-id"] = "wrkspc_01AbCdEfGhJkLmNpQrStUvWx",
              },
          }
      )
      .Messages.Create(parameters);
  Console.WriteLine(message);

  // Atau atur sekali untuk setiap permintaan dari klien ini:
  AnthropicClient workspaceClient = new(new ClientOptions
  {
      ExtraHeaders = new Dictionary<string, string>
      {
          ["anthropic-workspace-id"] = "wrkspc_01AbCdEfGhJkLmNpQrStUvWx",
      },
  });
  ```

  ```go Go
  client := anthropic.NewClient() // reads ANTHROPIC_API_KEY

  // Wajib di setiap permintaan Claude API untuk kunci dengan cakupan organisasi.
  // Hilangkan opsi ini untuk kunci dengan cakupan satu workspace.
  message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_5,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, Claude")),
  	},
  }, option.WithHeader("anthropic-workspace-id", "wrkspc_01AbCdEfGhJkLmNpQrStUvWx"))
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(message.Content)

  // Atau atur sekali untuk setiap permintaan dari klien ini:
  workspaceClient := anthropic.NewClient(
  	option.WithHeader("anthropic-workspace-id", "wrkspc_01AbCdEfGhJkLmNpQrStUvWx"),
  )
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv(); // reads ANTHROPIC_API_KEY

  // Wajib di setiap permintaan Claude API untuk kunci yang dicakup ke organisasi.
  // Hilangkan putAdditionalHeader untuk kunci yang dicakup ke satu workspace.
  Message message = client.messages().create(MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_5)
      .maxTokens(1024)
      .addUserMessage("Hello, Claude")
      .putAdditionalHeader("anthropic-workspace-id", "wrkspc_01AbCdEfGhJkLmNpQrStUvWx")
      .build());

  IO.println(message.content());

  // Atau atur sekali untuk setiap permintaan dari klien ini:
  AnthropicClient workspaceClient = AnthropicOkHttpClient.builder()
      .fromEnv()
      .putHeader("anthropic-workspace-id", "wrkspc_01AbCdEfGhJkLmNpQrStUvWx")
      .build();
  ```

  ```php PHP
  use Psr\Http\Message\RequestInterface;
  use Psr\Http\Message\ResponseInterface;

  $client = new Client(); // reads ANTHROPIC_API_KEY

  // Wajib di setiap permintaan Claude API untuk kunci yang cakupannya organisasi.
  // Hilangkan workspaceID untuk kunci yang cakupannya satu workspace.
  $message = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_5,
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello, Claude']],
      workspaceID: 'wrkspc_01AbCdEfGhJkLmNpQrStUvWx',
  );

  echo json_encode($message->content), PHP_EOL;

  // Atau atur sekali untuk setiap permintaan dari klien ini:
  $workspaceMiddleware = function (RequestInterface $request, callable $next): ResponseInterface {
      if (!$request->hasHeader('anthropic-workspace-id')) {
          $request = $request->withHeader('anthropic-workspace-id', 'wrkspc_01AbCdEfGhJkLmNpQrStUvWx');
      }

      return $next($request);
  };

  $workspaceClient = new Client(requestOptions: ['middleware' => [$workspaceMiddleware]]);
  ```

  ```ruby Ruby
  client = Anthropic::Client.new # reads ANTHROPIC_API_KEY

  # Wajib pada setiap permintaan Claude API untuk kunci yang cakupannya organisasi.
  # Hilangkan workspace_id untuk kunci yang cakupannya satu workspace.
  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    workspace_id: "wrkspc_01AbCdEfGhJkLmNpQrStUvWx"
  )

  puts message.content

  # Atau atur sekali untuk setiap permintaan dari klien ini:
  workspace_middleware = lambda do |request, call_next|
    headers = { "anthropic-workspace-id" => "wrkspc_01AbCdEfGhJkLmNpQrStUvWx", **request.headers }
    call_next.call(request.with(headers:))
  end

  workspace_client = Anthropic::Client.new(middleware: [workspace_middleware])
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?; // reads ANTHROPIC_API_KEY

  let question = MessageParam::user("Hello, Claude");
  let params = MessageCreateParams::new(Model::ClaudeOpus5_5, [question], 1024);

  // Wajib pada setiap permintaan Claude API untuk kunci yang cakupannya organisasi.
  // Hilangkan header ini untuk kunci yang cakupannya satu workspace.
  let message = client
      .messages()
      .create(params)
      .header("anthropic-workspace-id", "wrkspc_01AbCdEfGhJkLmNpQrStUvWx")
      .await?;
  println!("{:?}", message.content);

  // Atau atur sekali untuk setiap permintaan dari klien ini:
  let workspace_client = anthropic::ClientBuilder::from_env()
      .default_header("anthropic-workspace-id", "wrkspc_01AbCdEfGhJkLmNpQrStUvWx")
      .build()?;
  ```
</CodeGroup>

Jika permintaan yang dibuat dengan kunci yang dibatasi ke organisasi menghilangkan header, API mengembalikan 400 `invalid_request_error`:

```json JSON
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "This API key is not scoped to a workspace, so this request must include the anthropic-workspace-id header with the ID of the workspace to use. Add the header, or use an API key that is scoped to a workspace."
  },
  "request_id": "req_011CSHoEeqs5C35K2UUqR7Fy"
}
```

Header itu sendiri juga dapat menyebabkan kesalahan:

* **Nilai yang bukan ID workspace yang valid:** API mengembalikan 400 `invalid_request_error` dengan pesan `anthropic-workspace-id header must be a valid workspace ID.`
* **Workspace di luar jangkauan kunci:** API mengembalikan 404 `not_found_error` dengan pesan ``Workspace `<uuid>` not found.``, yang menyebutkan workspace berdasarkan UUID-nya, bukan ID `wrkspc_`-nya. Misalnya, workspace tidak ada, atau kunci hanya berfungsi di workspace lain. Dengan kunci yang dibatasi ke organisasi, kesalahan ini juga dapat berarti pemilik kunci tidak dapat mengakses workspace tersebut.
* **Workspace tempat pemilik kunci memiliki peran yang tidak mengizinkan permintaan:** API mengembalikan 403 `permission_error` dengan pesan seperti `The account linked to this API key does not have permission for this endpoint.` Misalnya, peran Workspace User dan Workspace Billing tidak dapat mengirim permintaan Messages.

## Menjaga keamanan kunci

Simpan kunci API di pengelola rahasia, rotasikan secara berkala, dan nonaktifkan atau hapus kunci apa pun yang Anda curigai telah bocor. Halaman [Kunci API](https://platform.claude.com/keys/api-keys) di Claude Console memiliki dua cara untuk menghentikan kunci:

* **Nonaktifkan** dapat dibatalkan: **Aktifkan kembali** mengaktifkan kunci lagi. Anda tidak dapat mengaktifkan kembali kunci selama **Izinkan pembuatan kunci API baru** dinonaktifkan (lihat [Siapa yang dapat membuat kunci apa](https://platform.claude.com/docs/id/manage-claude/api-keys#who-can-create-which-key)).
* **Hapus** bersifat permanen.

Admin API melaporkan `status` kunci yang dinonaktifkan sebagai `"inactive"`, dan kunci yang diaktifkan kembali sebagai `"active"`. Kunci yang dihapus tetap muncul di [Daftar Kunci API](https://platform.claude.com/docs/id/api/organization/api_keys/list) dengan `status: "archived"`.

Untuk membatasi berapa lama kunci tetap dapat digunakan jika bocor, atur [kedaluwarsa kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#key-expiration) saat Anda membuatnya. Untuk membatasi di mana kunci yang bocor dapat berfungsi, aktifkan [Allowlist IP](https://platform.claude.com/docs/id/manage-claude/ip-allowlist), yang masih dalam tahap beta.

## Mengganti kunci workspace

Kunci workspace tetap berfungsi setelah orang-orang yang menyiapkannya telah meninggalkan organisasi. Menggantinya memberikan keamanan dan observabilitas yang lebih baik.

Pengganti kunci workspace bergantung pada tempat kode berjalan:

* **Beban kerja dengan penyedia identitas:** Gunakan Workload Identity Federation, yang tidak memerlukan kunci berumur panjang. Lihat [Migrasi dari kunci API](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#migrate-from-api-keys) di halaman Workload Identity Federation.
* **Kode yang Anda jalankan di komputer Anda sendiri:** Gunakan masuk melalui CLI. Lihat bagian [Masuk melalui CLI](https://platform.claude.com/docs/id/manage-claude/authentication#sign-in-with-the-cli) di halaman Autentikasi.
* **Kode lainnya:** Gunakan kunci pribadi atau kunci akun layanan.

Jika Anda memerlukan akun layanan baru, admin organisasi membuatnya di halaman [Akun layanan](https://platform.claude.com/keys/service-accounts) di Claude Console. Admin juga menambahkannya ke workspace.

Untuk mengganti kunci workspace dengan kunci pribadi atau kunci akun layanan:

1. **Tentukan jenis kunci.** Bagian [Jenis kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) di halaman ini menjelaskan mana yang harus digunakan.
2. **Buat kunci baru.** Batasi cakupannya ke workspace kunci lama kecuali integrasi memerlukan lebih dari satu workspace. Untuk kunci akun layanan, minta admin organisasi untuk membuatnya.
3. **Terapkan kunci baru.** Ganti kunci lama di mana pun integrasi membacanya, biasanya variabel lingkungan `ANTHROPIC_API_KEY` atau entri pengelola rahasia. Untuk kunci yang dibatasi ke organisasi, kirimkan juga header `anthropic-workspace-id` (lihat [Memilih workspace](https://platform.claude.com/docs/id/manage-claude/api-keys#select-a-workspace)).
4. **Pensiunkan kunci lama.** Nonaktifkan kunci workspace di halaman [Kunci API](https://platform.claude.com/keys/api-keys) di Claude Console. Pastikan permintaan masih berhasil, lalu hapus kunci tersebut.

## Mengelola kunci dengan Admin API

Admin organisasi yang mengotomatiskan pengelolaan kunci dapat menggunakan endpoint di [referensi Admin API](https://platform.claude.com/docs/id/api/organization), seperti [Daftar Kunci API](https://platform.claude.com/docs/id/api/organization/api_keys/list) dan [Ambil Kunci API](https://platform.claude.com/docs/id/api/organization/api_keys/retrieve). Untuk kredensial yang diterima endpoint ini, lihat [Autentikasi Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api#authentication). Untuk mendapatkan kunci Admin API Console, lihat [Membuat kunci untuk organisasi Claude Console](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#create-a-key-for-a-claude-console-organization).

Endpoint ini mengembalikan petunjuk rahasia kunci yang sebagian disembunyikan, tidak pernah mengembalikan rahasia itu sendiri. Untuk mendapatkan kunci, buat kunci di halaman [Kunci API](https://platform.claude.com/keys/api-keys) di Claude Console.

## Kasus khusus

### Jika Anda menggunakan Claude Platform on AWS

Claude Platform on AWS menggunakan kuncinya sendiri, yang Anda buat di AWS Console. Untuk mengirimkannya, lihat [Autentikasi kunci API](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#api-key-authentication) di halaman Claude Platform on AWS.
