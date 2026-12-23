---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 2b7a41f26bb02e74f6dc1f1c56f1ad38027ecc36e4f2030eea1f9a6eba260073
---

---
title: Membuat profil pengguna dan mengatribusikan permintaan
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests
description: Buat profil pengguna untuk setiap pelanggan akhir dan kirim ID profil pengguna tersebut pada setiap permintaan untuk mereka. Pembatasan atau pemblokiran keamanan kemudian dapat diterapkan pada satu profil pengguna tersebut.
---

Profil pengguna memungkinkan Anthropic membedakan lalu lintas API setiap pelanggan akhir dari penggunaan Anda sendiri dan dari lalu lintas pelanggan akhir Anda yang lain. Dengan begitu, tindakan penegakan keamanan, seperti pembatasan atau pemblokiran, dapat diterapkan pada satu profil pengguna alih-alih pada seluruh organisasi Anda. Anda tidak perlu memberikan informasi identitas tentang pelanggan akhir kepada Anthropic untuk membuat atau menggunakan profil pengguna. Jika Anda tidak yakin bahwa Anda memerlukan profil pengguna, lihat [Cara kerja profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/how-user-profiles-work).

Dalam kode yang melayani pelanggan akhir Anda, Anda membuat profil pengguna untuk setiap pelanggan akhir dengan `POST /v1/user_profiles`. Anda menyimpan ID `uprof_` yang bersifat “opaque” (buram) yang dikembalikannya dan mengirimkannya pada setiap permintaan yang Anda buat untuk mereka. Kemudian, Anda memeriksa bahwa permintaan mereka membawa ID tersebut.

Jika Anda menggunakan Claude melalui platform cloud, platform tersebut menentukan organisasi mana yang menyimpan profil pengguna Anda dan bagaimana Anda mengirim ID-nya. Baca [Menggunakan profil pengguna di platform cloud](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms) sebelum Anda membuat profil pengguna pertama Anda.

Alih-alih menulis kode sendiri, Anda dapat menggunakan subperintah `user-profiles` dari [skill Claude API](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/claude-api-skill) yang disertakan bersama Claude Code. Subperintah ini mengedit kode Anda setelah Anda menyetujui rencananya dan meminta izin sebelum mengirim permintaan API untuk menguji perubahan. Minta seorang engineer untuk meninjau kode baru tersebut. Kode tersebut tidak mengirim ID sampai Anda mengaktifkan pengaturan yang disebutkan oleh subperintah dalam laporan akhirnya.

Setelah Anda memiliki hal-hal yang tercantum di [Sebelum Anda memulai](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#before-you-begin), jalankan `claude update`. Kemudian, jalankan subperintah di Claude Code di repositori yang membangun permintaan Anda:

Biarkan Claude Code menambahkan profil pengguna ke kode Anda

```text
/claude-api user-profiles
```

## Sebelum Anda memulai

Anda memerlukan hal-hal berikut:

* **Organisasi untuk lalu lintas pelanggan akhir:** Anda membuat profil pengguna di organisasi yang melayani pelanggan akhir Anda. Untuk mengetahui apakah penggunaan Anda sendiri memerlukan organisasi tersendiri, tanyakan kepada tim akun Anda atau, jika Anda tidak memilikinya, [dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support).
* **Kredensial untuk membuat dan mengelola profil pengguna:** Gunakan token [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation) atau token OAuth milik organisasi tersebut dengan scope `workspace:developer`. Kredensial tersebut juga memerlukan [peran developer atau yang lebih tinggi](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#which-role-a-credential-needs). Anda tidak memerlukan kunci Admin API.
* **Kredensial untuk mengirim ID profil pengguna:** Kredensial apa pun dari organisasi tersebut yang dapat memanggil Messages API dapat digunakan.

## Tentukan siapa yang mendapatkan profil pengguna

Setiap pelanggan akhir mendapatkan satu profil pengguna, sehingga sebuah perusahaan mendapatkan satu profil pengguna saja, bukan satu profil pengguna untuk setiap orang di perusahaan tersebut. Kirim ID profil pengguna tersebut pada setiap permintaan yang Anda buat untuk siapa pun di perusahaan tersebut. Agar Anthropic juga dapat membedakan permintaan dari orang-orang yang berbeda di satu perusahaan, lihat [Identifikasi satu orang dalam sebuah perusahaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#identify-individual-users-within-a-company).

`access_type` yang Anda tetapkan bergantung pada apakah pelanggan akhir menggunakan produk Anda atau membeli akses API dari Anda, misalnya melalui gateway Anda:

| Pelanggan akhir | `access_type` |
| ----- | ----- |
| Menggunakan produk Anda | `application` (default, ditetapkan saat Anda menghilangkan `access_type`) |
| Merupakan perusahaan yang membeli akses API dari Anda | `passthrough` (bukan default, sehingga Anda harus mengirimkannya) |

Penggunaan Anda sendiri tidak memerlukan profil pengguna.

Jangan buat profil pengguna untuk workspace. Profil pengguna dimiliki oleh seluruh organisasi Anda, sehingga ID-nya berfungsi pada permintaan melalui workspace mana pun di organisasi tersebut. Pengecualiannya adalah [workspace yang memiliki profil pengguna berbeda yang dilampirkan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#if-a-workspace-has-a-profile-attached). Anda tidak dapat mengganti atau menghapus lampiran tersebut.

## Buat profil pengguna untuk setiap pelanggan akhir

Buat satu profil pengguna untuk setiap pelanggan akhir sebelum permintaan pertama yang Anda kirim dengan ID profil pengguna tersebut. Onboarding adalah tempat yang umum untuk melakukannya. Karena `POST /v1/user_profiles` tidak “idempotent” (idempoten), setiap panggilan membuat profil pengguna baru, bahkan ketika `reference_id` (ID Anda sendiri untuk pelanggan akhir) cocok dengan profil pengguna yang sudah ada. Simpan ID yang dikembalikannya dan gunakan kembali.

Jika Anda sudah memiliki pelanggan akhir tanpa profil pengguna, lihat [Daftarkan basis pelanggan yang sudah ada](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#register-existing-end-customers).

### Detail yang dapat disimpan profil pengguna

Setiap field bersifat opsional, kecuali bahwa pelanggan akhir yang membeli akses API dari Anda memerlukan `access_type` yang ditetapkan ke `passthrough`. Selain `access_type`, Anda dapat mengirim `name`, `metadata`, dan field-field berikut di `external_user_details`: `entity_type`, `country`, `reference_id`, `onboarded_at`, `account_status`, `name_hash`, dan `email_hash`. Untuk tipe, format, dan batas panjang setiap field, lihat referensi [Membuat profil pengguna](https://platform.claude.com/docs/id/api/user_profiles/create).

Ikuti aturan berikut saat Anda mengisinya:

* **Nama:** Jika Anda mengirim `name`, gunakan nama asli pelanggan akhir. Untuk perusahaan, itu adalah nama resminya, jika Anda mengetahuinya.
* **Nama yang tidak dapat Anda bagikan:** Hilangkan `name` dan kirim `external_user_details.name_hash` sebagai gantinya.
* **Alamat email:** Kirim `external_user_details.email_hash`, karena profil pengguna tidak memiliki field untuk alamat email itu sendiri.
* **Hash:** Hitung hash sendiri dengan fungsi yang Anda pilih. Hash tersebut memungkinkan Anthropic melihat profil pengguna mana milik Anda yang memiliki nama atau alamat email yang sama. Karena hanya nilai yang dihitung dengan cara yang sama yang akan cocok, gunakan fungsi yang sama untuk setiap profil pengguna dan tangani huruf besar-kecil dan spasi dengan cara yang sama.
* **Negara:** `country` adalah negara pelanggan akhir, bukan negara Anda.
* **ID Anda sendiri:** `reference_id` berisi pengidentifikasi stabil Anda sendiri untuk pelanggan akhir, dan nilai ini tidak harus unik.
* **Informasi kesehatan:** Jangan sertakan “protected health information” (informasi kesehatan yang dilindungi), atau PHI, dalam profil pengguna, karena API profil pengguna [bukan layanan yang memenuhi syarat HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility).

Untuk informasi lebih lanjut, lihat [Apa isi profil pengguna dan bagaimana Anthropic menggunakannya](https://platform.claude.com/docs/id/manage-claude/user-profiles/how-user-profiles-work#what-a-profile-contains-and-how-anthropic-uses-it).

<Warning>
  Jika Anda tidak mengetahui suatu nilai, hilangkan alih-alih mengirim placeholder. Anda dapat mengganti nilai di `external_user_details` nanti, tetapi Anda tidak dapat mengosongkannya.
</Warning>

### Kirim permintaan pembuatan

Contoh ini membuat profil pengguna untuk perusahaan yang membeli akses API dari Anda, sehingga contoh ini menetapkan `access_type` ke `passthrough`. Untuk profil pengguna `application`, hilangkan `access_type`.

<CodeGroup>
  <CodeGroupItem>
    Contoh ini dan contoh serupa lainnya di halaman ini mengirim token akses dari `ANTHROPIC_AUTH_TOKEN`, seperti [token Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#authenticate-from-your-workload). Tetapkan variabel tersebut hanya di shell tempat Anda menjalankannya. SDK dan CLI juga membacanya, dan variabel tersebut lebih diutamakan daripada variabel lingkungan federasi dan profil federasi.

    ```bash cURL
    curl https://api.anthropic.com/v1/user_profiles \
      -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
      -H "anthropic-version: 2026-10-21" \
      -H "content-type: application/json" \
      -d '{
        "access_type": "passthrough",
        "external_user_details": {
          "reference_id": "cust-8f2a1c",
          "country": "US"
        }
      }'
    ```
  </CodeGroupItem>

  ```bash CLI
  ant user-profiles create \
    --access-type passthrough \
    --external-user-details '{reference_id: cust-8f2a1c, country: US}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  profile = client.user_profiles.create(
      access_type="passthrough",
      external_user_details={"reference_id": "cust-8f2a1c", "country": "US"},
  )

  print(profile.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const profile = await client.userProfiles.create({
    access_type: "passthrough",
    external_user_details: { reference_id: "cust-8f2a1c", country: "US" }
  });

  console.log(profile.id);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var profile = await client.UserProfiles.Create(new()
  {
      AccessType = UserProfileAccessType.Passthrough,
      ExternalUserDetails = new()
      {
          ReferenceID = "cust-8f2a1c",
          Country = "US"
      }
  });

  Console.WriteLine(profile.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  profile, err := client.UserProfiles.New(context.Background(), anthropic.UserProfileNewParams{
  	AccessType: anthropic.UserProfileAccessTypePassthrough,
  	ExternalUserDetails: anthropic.UserProfileExternalUserDetailsParams{
  		ReferenceID: anthropic.String("cust-8f2a1c"),
  		Country:     anthropic.String("US"),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(profile.ID)
  ```

  ```java Java
  import com.anthropic.models.userprofiles.UserProfileAccessType;
  import com.anthropic.models.userprofiles.UserProfileCreateParams;
  import com.anthropic.models.userprofiles.UserProfileExternalUserDetailsParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = UserProfileCreateParams.builder()
          .accessType(UserProfileAccessType.PASSTHROUGH)
          .externalUserDetails(UserProfileExternalUserDetailsParams.builder()
              .referenceId("cust-8f2a1c")
              .country("US")
              .build())
          .build();
      var profile = client.userProfiles().create(params);

      IO.println(profile.id());
      // ...
  }
  ```

  ```php PHP
  $client = new Client();

  $profile = $client->userProfiles->create(
      accessType: 'passthrough',
      externalUserDetails: ['referenceID' => 'cust-8f2a1c', 'country' => 'US'],
  );

  echo $profile->id, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  profile = client.user_profiles.create(
    access_type: :passthrough,
    external_user_details: { reference_id: "cust-8f2a1c", country: "US" }
  )

  puts profile.id
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let details = UserProfileExternalUserDetailsParams::new()
      .reference_id("cust-8f2a1c")
      .country("US");
  let params = UserProfileCreateParams::new()
      .access_type(UserProfileAccessType::Passthrough)
      .external_user_details(details);
  let profile = client.user_profiles().create(params).await?;

  println!("{}", profile.id);
  ```
</CodeGroup>

Anda menerima profil pengguna baru sebagai respons, yang diringkas di sini:

```json
{
  "type": "user_profile",
  "id": "uprof_011CZkZCu8hGbp5mYRQgUmz9",
  "name": null,
  "access_type": "passthrough",
  "external_user_details": {
    "reference_id": "cust-8f2a1c",
    "onboarded_at": null,
    "account_status": null,
    "entity_type": null,
    "country": "US",
    "name_hash": null,
    "email_hash": null
  },
  "metadata": {},
  "programs": {
    "cyber": null
  },
  "enforcement_status": "unrestricted",
  "enforcement_actions": [],
  "created_at": "2026-03-15T10:00:00Z",
  "updated_at": "2026-03-15T10:00:00Z"
}
```

Simpan `id` pada catatan pelanggan Anda dan minta instance layanan Anda membacanya dari sana, alih-alih masing-masing membuat profil pengguna sendiri.

Anthropic menetapkan field berikut sendiri, jadi hilangkan field tersebut dari permintaan Anda:

* `programs`: Status pelanggan akhir di setiap program Anthropic yang dilaporkan API, seperti Cyber Verification Program. Atribusi tidak menggunakan field ini. Untuk arti nilai-nilainya, lihat [status program profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal#after-the-end-customer-links-the-profile).
* `enforcement_status` dan `enforcement_actions`: Pembatasan atau pemblokiran dari Anthropic yang masih terbuka terhadap profil pengguna. Lihat [Periksa apakah Anthropic telah membatasi atau memblokir sebuah profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles#check-whether-anthropic-has-restricted-or-banned-a-profile).

### Daftarkan basis pelanggan yang sudah ada

Sebuah organisasi dapat menyimpan profil pengguna dalam jumlah berapa pun, tetapi pembuatan profil pengguna dikenai “rate limit” (batas laju). Jika Anda melampaui batas tersebut, API mengembalikan error `429` dengan header `retry-after`. Sebelum Anda mendaftarkan basis pelanggan yang sudah ada secara massal, hubungi tim akun Anthropic Anda, yang dapat menaikkan batas tersebut untuk keperluan itu.

## Atribusikan setiap permintaan

Kirim ID `uprof_` milik profil pengguna, bukan ID Anda sendiri untuk pelanggan akhir, di header `anthropic-user-profile-id` pada setiap permintaan yang Anda buat untuk mereka. SDK dan [CLI `ant`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart) menambahkan header tersebut untuk Anda saat Anda menetapkan `user_profile_id` (java: `.userProfileId()`; php: `userProfileID`; csharp, go: `UserProfileID`; cli: `--user-profile-id`).

Ambil ID dari catatan Anda sendiri tentang pelanggan akhir yang sedang masuk, jangan pernah dari nilai yang dikirim oleh aplikasi klien mereka. Jika tidak, satu pelanggan akhir dapat mengirim permintaan di bawah profil pengguna milik pelanggan lain. Tetapkan ID di satu tempat bersama, seperti gateway atau wrapper klien API Anda.

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-user-profile-id: $PROFILE_ID" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [
        {"role": "user", "content": "Hello, Claude"}
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello, Claude"}' \
    --user-profile-id "$PROFILE_ID"
  ```

  ```python Python
  client = anthropic.Anthropic()

  message = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
      user_profile_id=profile_id,
  )

  print(message)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const message = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    user_profile_id: profileId
  });

  console.log(message);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello, Claude" }],
      UserProfileID = profileId
  };
  var message = await client.Messages.Create(parameters);

  Console.WriteLine(message);
  ```

  ```go Go
  client := anthropic.NewClient()

  message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, Claude")),
  	},
  	UserProfileID: anthropic.String(profileID),
  })
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(message)
  ```

  ```java Java
  import com.anthropic.models.messages.MessageCreateParams;
  import com.anthropic.models.messages.Model;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024L)
          .addUserMessage("Hello, Claude")
          .userProfileId(profileId)
          .build();
      var message = client.messages().create(params);

      IO.println(message);
  }
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello, Claude']],
      model: Model::CLAUDE_OPUS_5_6,
      userProfileID: $profileId,
  );

  echo json_encode($message, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    user_profile_id: profile_id
  )

  puts message
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = MessageParam::user("Hello, Claude");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      .messages([question])
      .user_profile_id(&profile_id)
      .build();
  let message = client.messages().create(params).await?;

  println!("{message:#?}");
  ```
</CodeGroup>

Kirim header dengan cara yang sama pada permintaan [penghitungan token](https://platform.claude.com/docs/id/build-with-claude/token-counting), [Message Batches](https://platform.claude.com/docs/id/build-with-claude/batch-processing), dan [kompatibilitas OpenAI SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/libraries/openai-sdk). Pada `/v1/chat/completions`, API mengabaikan `user_profile_id` di body permintaan, jadi gunakan header di sana juga. Header sebuah batch berlaku untuk setiap permintaan di dalamnya, jadi masukkan hanya permintaan dari satu pelanggan akhir di setiap batch.

Di Amazon Bedrock, [ID diletakkan di body permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#amazon-bedrock) sebagai gantinya. Untuk platform cloud lainnya, lihat [Menggunakan profil pengguna di platform cloud](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms). Untuk mengirim ID dari Claude Agent SDK atau Claude Code, lihat [Jika Anda menggunakan Claude Agent SDK atau Claude Code](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#if-you-use-the-agent-sdk-or-claude-code). Sesi Claude Managed Agents [mengabaikan ID profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#if-you-use-claude-managed-agents).

Berikut cara API menangani ID:

* **Tanpa ID:** Permintaan tidak diatribusikan ke pelanggan akhir mana pun.
* **ID yang formatnya tidak valid atau tidak dikenali:** Claude API menolak permintaan dengan `400`. Lihat [Jika permintaan mengembalikan `400`](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#if-a-request-returns-a-400).
* **Peralihan ke atau dari ID `passthrough` di tengah percakapan:** Percakapan dapat kehilangan blok thinking sebelumnya. Lihat [Jika ID berubah selama percakapan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#if-the-id-changes-during-a-conversation).

Untuk menagihkan permintaan suatu profil pengguna ke organisasi Claude milik pelanggan tersebut, lihat [Linked billing](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing).

### Identifikasi satu orang dalam sebuah perusahaan

Profil pengguna perusahaan mewakili perusahaan tersebut, bukan orang yang menjadi asal sebuah permintaan. Jika sebuah permintaan berasal dari satu orang yang dapat Anda identifikasi, tetapkan juga [`metadata.user_id`](https://platform.claude.com/docs/id/api/messages/create) pada permintaan Messages ke pengidentifikasi untuk orang tersebut. Field ini berada di objek `metadata` milik permintaan itu sendiri, bukan di field `metadata` pada profil pengguna. Pengidentifikasi ini bersifat opsional.

## Periksa bahwa permintaan pelanggan akhir Anda membawa ID profil pengguna

Respons yang berhasil tidak membuktikan bahwa ID profil pengguna sampai ke API, karena respons tidak mengulang ID tersebut. Jalur kode yang terlewat dapat menghilangkan ID, dan proxy atau gateway dapat membuang header tersebut.

Di Claude API dan Claude Models on Google Cloud (Anthropic managed), Anda dapat mengukur apa yang diterima Anthropic dengan laporan penggunaan. Panggil [endpoint penggunaan](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api#usage-endpoint) dengan `group_by[]=user_profile_id`, `limit=1000`, tanpa `time_bucket_width`, dan rentang waktu yang singkat dan baru, seperti satu hari. [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api) masih dalam beta, jadi periksa halamannya untuk header beta dan kredensial yang harus dikirim.

Laporan tersebut memiliki satu baris untuk setiap profil pengguna yang memiliki penggunaan. Satu baris lagi, yang `user_profile_id`-nya `null`, mencakup penggunaan yang tidak menyebutkan profil pengguna apa pun. Telusuri seluruh halaman laporan, lalu bandingkan `requests` pada baris tersebut dengan total di semua baris. Sebelum Anda memercayai hasilnya, lihat [Jika Anda mengukur dengan laporan penggunaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#if-you-measure-with-the-usage-report).

Anda juga dapat memeriksa dengan cara-cara berikut, yang tidak memerlukan laporan penggunaan:

* **Hitung di log Anda sendiri:** Catat ID bersama setiap permintaan, lalu hitung permintaan pelanggan akhir yang terkirim tanpa ID tersebut. Namun, log Anda menunjukkan apa yang Anda kirim, bukan apa yang sampai.
* **Uji setiap jalur kode:** Kirim satu permintaan dengan ID yang formatnya tidak valid, seperti `not-a-profile`, dan permintaan yang sama dengan ID yang asli. Jika yang pertama mengembalikan `400` dan yang kedua berhasil, API membaca ID pada jalur tersebut. Jika yang pertama berhasil, API tidak membacanya.
* **Periksa satu permintaan secara acak:** Di Claude API, buka sebuah permintaan di halaman [**Logs**](https://platform.claude.com/messages/logs) di Claude Console. Jika permintaan tersebut membawa ID profil pengguna, ID tersebut ditampilkan sebagai **User profile (Profil pengguna)**. Halaman tersebut mencantumkan permintaan Messages API dari 30 hari terakhir, tetapi tidak mencantumkan permintaan batch, Claude Code, Claude Agent SDK, atau Claude Managed Agents.
* **Minta konfirmasi:** Tanyakan kepada tim akun Anda berapa persentase permintaan pelanggan akhir Anda yang membawa ID profil pengguna.

Jika Anda ingin menawarkan “zero data retention” (retensi data nol), lanjutkan dengan [Menawarkan zero data retention kepada pelanggan akhir Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention).

## Aturan dan kasus khusus

### Peran yang diperlukan kredensial

Aturan ini berlaku untuk kredensial yang membuat atau mengelola profil pengguna. Jika kredensial tersebut milik seseorang, orang tersebut memerlukan peran developer, admin, owner, atau primary owner di organisasi. Jika kredensial tersebut milik akun layanan, peran developer atau admin di organisasi atau workspace dapat digunakan.

### Jika workspace memiliki profil pengguna yang dilampirkan

Setelah workspace memiliki profil pengguna yang dilampirkan, setiap permintaan inferensi melalui workspace tersebut harus membawa ID profil pengguna tersebut. API menolak permintaan dengan ID lain atau tanpa ID.

Untuk [menghapus profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles#delete-a-profile), Anda harus mengarsipkan workspace terlebih dahulu, dan pengarsipan tidak dapat dibatalkan. Lihat [Jika profil pengguna dilampirkan ke sebuah workspace](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles#if-the-user-profile-is-attached-to-a-workspace).

Anda melampirkan profil pengguna dengan menetapkan `user_profile_id` di [Buat Workspace](https://platform.claude.com/docs/id/api/organization/workspaces/create) atau [Perbarui Workspace](https://platform.claude.com/docs/id/api/organization/workspaces/update).

### Jika ID berubah selama percakapan

Kirim ID profil pengguna `passthrough` yang sama pada setiap permintaan dalam satu percakapan. Peralihan antara ID tersebut dan ID lain mana pun, atau tanpa ID, memiliki efek berikut:

* **Blok thinking:** API dapat membuang blok sebelumnya, seperti halnya [blok dari akun lain](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#account-bound-thinking). Claude kemudian menjawab tanpa penalaran tersebut.
* **Penghitungan token:** Hitungan dapat tidak menyertakan blok-blok tersebut, jadi kirim ID juga saat Anda menghitung token.
* **Thread pesan:** Jika Anda menggunakan [thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads), permintaan untuk melanjutkannya mengembalikan error `404`. Helper thread SDK kemudian [memutar ulang percakapan di thread baru](https://platform.claude.com/docs/id/build-with-claude/message-threads#recover).

Saat Anda pertama kali mulai mengirim ID `passthrough` milik pelanggan akhir, perkirakan efek-efek ini pada percakapan mereka yang sudah berlangsung. Tetap kirim ID tersebut.

### Jika permintaan mengembalikan `400`

Claude API dan Claude Platform on AWS memeriksa ID pada setiap permintaan. Begitu pula Claude Models on Google Cloud (Anthropic managed) dan deployment Microsoft Foundry yang [di-hosting di Anthropic](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#hosting-options). Jika pemeriksaan gagal, platform-platform ini mengembalikan error `400` bertipe `invalid_request_error`. Pemeriksaan dapat gagal dalam kasus seperti berikut:

* Format ID tidak valid.
* Di luar Microsoft Foundry, permintaan dan profil pengguna berasal dari organisasi yang berbeda. Keduanya bisa saja milik Anda, seperti satu di Claude API dan satu di Claude Platform on AWS. Tim akun Anthropic Anda dapat membuat salah satunya berbagi profil penggunanya dengan yang lain.
* Pada deployment Microsoft Foundry yang di-hosting di Anthropic, [organisasi yang menyimpan resource Foundry Anda tidak ditautkan](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#microsoft-foundry) ke organisasi yang membuat profil pengguna tersebut.

Untuk Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, lihat [Cara setiap platform memeriksa ID](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#how-each-platform-checks-the-id).

### Jika Anda mengirim batch

Kecuali jika workspace memiliki [profil pengguna yang dilampirkan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#if-a-workspace-has-a-profile-attached), pembuatan message batch hanya memeriksa format ID. Jika ID yang formatnya valid akan gagal dalam [sisa pemeriksaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#if-a-request-returns-a-400), batch tetap dibuat. Setiap permintaan di dalamnya kemudian gagal dengan hasil `errored` yang berisi `invalid_request_error`.

### Jika panggilan pembuatan mengalami timeout

Karena SDK dapat mencoba ulang permintaan yang mengalami timeout, satu panggilan pembuatan dapat menghasilkan dua profil pengguna. Simpan dan kirim hanya ID yang dikembalikan oleh respons. Profil pengguna yang lain tidak berbahaya, dan Anda dapat menghapusnya.

### Jika Anda mengukur dengan laporan penggunaan

Perhatikan batasan laporan berikut:

* **Hanya baris `null`:** Laporan mungkin tidak menyertakan profil pengguna Anda, jadi [gunakan pemeriksaan lainnya](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#check-your-traffic).
* **Penggunaan lain di baris `null`:** Baris ini juga menghitung penggunaan yang bukan permintaan, seperti waktu container eksekusi kode. Untuk memisahkannya, kelompokkan juga berdasarkan `product` dan abaikan baris yang `product`-nya `null`.
* **Rentang:** Rentang yang panjang dapat menyebabkan timeout, dan juga menghitung lalu lintas dari sebelum Anda mulai mengirim ID profil pengguna.
* **Penundaan:** Data biasanya muncul dalam 4 jam dan dapat memakan waktu hingga 24 jam. Lihat [Kesegaran data](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api#data-freshness).

### Jika Anda menggunakan Claude Managed Agents

Sesi [Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) mengabaikan header ID profil pengguna, sehingga penggunaannya tidak diatribusikan ke pelanggan akhir. Jika Anda menggunakannya untuk melayani pelanggan akhir, hubungi tim akun Anda.

### Jika Anda menggunakan Claude Agent SDK atau Claude Code

Tambahkan `anthropic-user-profile-id` sebagai [header kustom](https://code.claude.com/docs/en/env-vars) pada permintaan yang dibuat oleh Claude Agent SDK atau Claude Code. Header kustom berlaku untuk seluruh proses, jadi jalankan proses terpisah untuk setiap pelanggan akhir. Gunakan kredensial dari organisasi yang membuat profil pengguna tersebut, bukan login claude.ai. Di Amazon Bedrock, hubungi tim akun Anda sebagai gantinya.
