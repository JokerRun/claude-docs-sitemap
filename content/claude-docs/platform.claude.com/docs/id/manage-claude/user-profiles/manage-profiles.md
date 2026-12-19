---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles
fetched_at: 2026-12-19T02:10:55.234426Z
sha256: b8139d53bbe83d4288331270795b7acbf73f5fada365619471af3ab1e4cab3e1
---

---
title: Mengelola profil pengguna
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles
description: Periksa apakah Anthropic telah membatasi atau memblokir sebuah profil pengguna, perbarui profil pengguna ketika detail pelanggan akhir berubah, dan hapus profil pengguna.
---

Setelah Anda [membuat profil pengguna untuk setiap pelanggan akhir](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#create-a-profile-for-each-end-customer), Anda dapat memeriksa apakah Anthropic telah membatasi atau memblokir salah satu dari profil pengguna tersebut. Anda juga dapat memperbarui profil pengguna ketika detail pelanggan akhir berubah. Anda dapat menghapus profil pengguna tersebut ketika mereka pergi atau meminta Anda menghapus data mereka.

## Sebelum Anda memulai

Anda memerlukan dua hal:

* **ID profil pengguna:** ID `uprof_` yang Anda simpan saat membuat profil pengguna. Contoh-contoh di halaman ini membacanya dari sebuah variabel.
* **Kredensial untuk organisasi yang membuat profil pengguna:** Gunakan kredensial yang Anda gunakan untuk membuat profil pengguna (lihat [Membuat profil pengguna dan mengatribusikan permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#before-you-begin)).

## Periksa apakah Anthropic telah membatasi atau memblokir sebuah profil pengguna

Anthropic dapat membatasi atau memblokir salah satu profil pengguna Anda. “Enforcement action” (tindakan penegakan, selanjutnya disebut “tindakan”) adalah pembatasan atau pemblokiran pada sebuah profil pengguna. Selama sebuah tindakan terbuka, Anthropic dapat menolak sebagian atau seluruh permintaan inferensi yang membawa ID profil pengguna tersebut. Permintaan pelanggan akhir Anda yang lain tidak terpengaruh.

* **Pembatasan** membatasi cara Anthropic melayani pelanggan akhir hingga pembatasan tersebut berakhir, dan sebagian permintaan mereka mungkin masih berhasil.
* **Pemblokiran** berarti Anthropic telah berhenti melayani pelanggan akhir di tempat pemblokiran tersebut berlaku dan tidak berencana melayani mereka di sana lagi. Pemblokiran tidak memiliki tanggal berakhir, dan mereka tidak dapat mencabutnya.

### Temukan profil pengguna yang memiliki tindakan terbuka

Ada dua cara untuk memeriksa:

* **Satu profil pengguna:** Ambil profil pengguna tersebut dengan [`GET /v1/user_profiles/{id}`](https://platform.claude.com/docs/id/api/user_profiles/retrieve).
* **Setiap profil pengguna yang memiliki tindakan terbuka:** [Tampilkan daftar profil pengguna Anda](https://platform.claude.com/docs/id/api/user_profiles/list) dengan `enforcement_status[]=restricted` dan `enforcement_status[]=banned`.

Respons daftar mungkin tidak berisi profil pengguna sama sekali atau berisi lebih sedikit profil pengguna daripada `limit` sebelum daftar berakhir, jadi terus minta halaman berikutnya hingga `next_page` bernilai `null`.

Untuk mengetahui kapan sebuah tindakan dibuka atau berakhir, tampilkan daftar profil pengguna Anda secara berkala. Bandingkan `enforcement_status` dan `enforcement_actions` dengan apa yang Anda lihat terakhir kali. Jika sebuah profil pengguna keluar dari daftar, profil pengguna tersebut tidak menunjukkan tindakan terbuka atau telah dihapus.

Anthropic tidak mengirimkan event webhook untuk perubahan ini.

### Baca field penegakan

Setiap profil pengguna dalam respons pembuatan, pengambilan, pembaruan, atau daftar membawa dua field, `enforcement_status` dan `enforcement_actions`.

Contoh berikut menunjukkan kedua field ini pada profil pengguna yang diambil dan menghilangkan sebagian besar field lainnya:

```json
{
  "type": "user_profile",
  "id": "uprof_011CZkZCu8hGbp5mYRQgUmz9",
  "enforcement_status": "restricted",
  "enforcement_actions": [
    {
      "type": "restriction",
      "id": "enac_011CZkZEq4TnWb7xLfRgPm2v",
      "reason": "fraud_or_abuse",
      "action": null,
      "opened_at": "2026-10-02T19:30:00Z",
      "expires_at": null
    }
  ]
}
```

`enforcement_status` merangkum tindakan yang terbuka dalam satu nilai:

* `unrestricted`: Profil pengguna tidak menunjukkan tindakan yang terbuka.
* `restricted`: Setidaknya satu tindakan terbuka dan tidak ada satu pun yang merupakan pemblokiran. Jika sebuah pembatasan memiliki tanggal berakhir, Anda tidak perlu berhenti melayani pelanggan akhir. Pembatasan seperti itu mungkin hanya mencakup sebagian model.
* `banned`: Sebuah pemblokiran sedang terbuka.

`enforcement_actions` mencantumkan tindakan yang terbuka dan kosong jika tidak ada. Setiap tindakan memiliki field berikut:

* `type`: `restriction` atau `ban`.
* `id`: ID tindakan, yang diawali dengan `enac_`.
* `reason`: Alasan Anthropic membuka tindakan tersebut. Nilainya salah satu dari `unsupported_region`, `fraud_or_abuse`, `high_harm`, `usage_policy_violation`, `account_compromise`, atau `unspecified`.
* `action`: Apa yang dapat dilakukan pelanggan akhir untuk mencabut tindakan tersebut. Nilainya selalu `null`.
* `opened_at`: Kapan Anthropic membuka tindakan tersebut.
* `expires_at`: Kapan tindakan tersebut berakhir dengan sendirinya. Nilainya `null` jika tindakan tersebut tidak memiliki tanggal berakhir.

Anthropic dapat menambahkan nilai ke field-field ini, jadi pastikan kode Anda dapat menangani [nilai yang tidak dikenalinya](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles#if-a-field-has-a-value-that-you-dont-recognize). Sebuah tindakan keluar dari daftar `enforcement_actions` setelah berakhir, jadi jika Anda memerlukan riwayat, simpan tindakan yang Anda baca.

Bahkan ketika `enforcement_status` bernilai `unrestricted`, Anthropic dapat menolak permintaan yang membawa ID profil pengguna tersebut karena alasan yang tidak ditunjukkan oleh field penegakan. Jika Anda bertanya kepada Anthropic tentang permintaan yang ditolak, sertakan [ID permintaan](https://platform.claude.com/docs/id/api/errors#request-id)-nya dan ID profil pengguna tersebut.

Di Claude Platform on AWS, field penegakan tidak selalu melaporkan tindakan (lihat [Jika Anda menggunakan Claude Platform on AWS](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles#if-you-use-claude-platform-on-aws)). Jika sebuah respons tidak memiliki `enforcement_status` maupun `enforcement_actions`, lihat [Jika field penegakan tidak ada](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles#if-the-enforcement-fields-are-missing).

## Perbarui profil pengguna

Perbarui profil pengguna ketika detail atau status akun pelanggan akhir berubah, misalnya ketika perusahaan melakukan rebranding atau Anda menangguhkan akun. [`POST /v1/user_profiles/{id}`](https://platform.claude.com/docs/id/api/user_profiles/update) hanya mengubah field yang Anda kirim:

* `name` dan [`access_type`](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#decide-who-gets-a-profile) menggantikan nilai yang tersimpan.
* Setiap field yang Anda kirim di [`external_user_details`](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#what-to-tell-anthropic-about-an-end-customer) menggantikan nilai yang tersimpan. Anda tidak dapat mengosongkan nilai, karena API menolak `null` dengan `400`.
* `metadata` digabungkan per kunci. Kunci yang Anda kirim menimpa nilai yang tersimpan, string kosong menghapus kunci tersebut, dan kunci yang tidak Anda kirim tetap seperti semula.

Contoh berikut menandai akun sebagai ditangguhkan dan menghapus kunci metadata `trial_cohort`:

<CodeGroup>
  <CodeGroupItem>
    Contoh ini dan contoh serupa lainnya di halaman ini mengirim token akses dari `ANTHROPIC_AUTH_TOKEN`, seperti token [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#authenticate-from-your-workload). Tetapkan variabel tersebut hanya di shell tempat Anda menjalankannya. SDK dan CLI juga membacanya, dan variabel tersebut lebih diutamakan daripada variabel lingkungan federasi dan profil federasi.

    ```bash cURL
    curl "https://api.anthropic.com/v1/user_profiles/$PROFILE_ID" \
      -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
      -H "anthropic-version: 2026-10-21" \
      -H "content-type: application/json" \
      -d '{
        "external_user_details": {"account_status": "suspended"},
        "metadata": {"trial_cohort": ""}
      }'
    ```
  </CodeGroupItem>

  ```bash CLI
  ant user-profiles update \
    --user-profile-id "$PROFILE_ID" \
    --external-user-details '{account_status: suspended}' \
    --metadata '{trial_cohort: ""}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  profile = client.user_profiles.update(
      profile_id,
      external_user_details={"account_status": "suspended"},
      metadata={"trial_cohort": ""},
  )

  print(profile)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const profile = await client.userProfiles.update(profileId, {
    external_user_details: { account_status: "suspended" },
    metadata: { trial_cohort: "" }
  });

  console.log(profile);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var profile = await client.UserProfiles.Update(profileId, new()
  {
      ExternalUserDetails = new()
      {
          AccountStatus = UserProfileExternalUserAccountStatus.Suspended
      },
      Metadata = new Dictionary<string, string> { ["trial_cohort"] = "" }
  });

  Console.WriteLine(profile);
  ```

  ```go Go
  client := anthropic.NewClient()

  profile, err := client.UserProfiles.Update(
  	context.Background(),
  	profileID,
  	anthropic.UserProfileUpdateParams{
  		ExternalUserDetails: anthropic.UserProfileExternalUserDetailsParams{
  			AccountStatus: anthropic.UserProfileExternalUserAccountStatusSuspended,
  		},
  		Metadata: map[string]string{"trial_cohort": ""},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(profile)
  ```

  ```java Java
  import com.anthropic.core.JsonValue;
  import com.anthropic.models.userprofiles.UserProfileExternalUserAccountStatus;
  import com.anthropic.models.userprofiles.UserProfileExternalUserDetailsParams;
  import com.anthropic.models.userprofiles.UserProfileUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = UserProfileUpdateParams.builder()
          .userProfileId(profileId)
          .externalUserDetails(UserProfileExternalUserDetailsParams.builder()
              .accountStatus(UserProfileExternalUserAccountStatus.SUSPENDED)
              .build())
          .metadata(UserProfileUpdateParams.Metadata.builder()
              .putAdditionalProperty("trial_cohort", JsonValue.from(""))
              .build())
          .build();
      var profile = client.userProfiles().update(params);

      IO.println(profile);
  }
  ```

  ```php PHP
  $client = new Client();

  $profile = $client->userProfiles->update(
      $profileId,
      externalUserDetails: ['accountStatus' => 'suspended'],
      metadata: ['trial_cohort' => ''],
  );

  echo json_encode($profile, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  profile = client.user_profiles.update(
    profile_id,
    external_user_details: { account_status: :suspended },
    metadata: { trial_cohort: "" }
  )

  puts profile
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let details = UserProfileExternalUserDetailsParams::new()
      .account_status(UserProfileExternalUserAccountStatus::Suspended);
  let params = UserProfileUpdateParams::new(&profile_id)
      .external_user_details(details)
      .metadata([("trial_cohort", "")]);
  let profile = client.user_profiles().update(params).await?;

  println!("{profile:#?}");
  ```
</CodeGroup>

`enforcement_status` terpisah dari `external_user_details.account_status`, yang mencatat keputusan Anda sendiri tentang akun tersebut. Anthropic yang menetapkan `enforcement_status` dan `enforcement_actions`, sehingga jika permintaan pembuatan atau pembaruan menyertakan salah satu dari field tersebut, API mengembalikan `400`.

## Hapus profil pengguna

[`DELETE /v1/user_profiles/{id}`](https://platform.claude.com/docs/id/api/user_profiles/delete) menghapus profil pengguna beserta detail yang Anda berikan untuknya, termasuk `name`, `external_user_details`, dan `metadata`. Operasi ini tidak menghapus catatan kepercayaan dan keamanan yang disimpan Anthropic tentang ID profil pengguna tersebut.

Penghapusan tidak menghapus workspace Anda atau data yang tersimpan di dalamnya, seperti file dan hasil message batch.

Hapus profil pengguna ketika pelanggan akhir menutup akunnya atau meminta Anda menghapus datanya:

* **Pelanggan akhir pergi:** Berhentilah mengirim ID profil pengguna pada permintaan mereka, lalu hapus profil pengguna tersebut.
* **Pelanggan akhir tetap bersama Anda setelah permintaan penghapusan data:** Jika Anda menawarkan “zero data retention” (retensi data nol), atau ZDR, kepada mereka, pertama-tama lihat [Jika Anda mengganti profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#replace-a-user-profile). Buat profil pengguna baru, alihkan permintaan mereka ke ID profil pengguna baru tersebut, lalu hapus profil pengguna yang lama.

Jika profil pengguna dilampirkan ke sebuah workspace, API menolak penghapusan dengan `400` hingga Anda mengarsipkan workspace tersebut. Pengarsipan workspace tidak dapat dibatalkan. Pengarsipan menghentikan semua permintaan melalui workspace tersebut, dan Anda tidak dapat lagi mengakses file atau hasil batch-nya. Sebelum Anda mengganti ID atau menghapus, lihat [Jika profil pengguna dilampirkan ke sebuah workspace](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles#if-the-user-profile-is-attached-to-a-workspace).

<Warning>
  Anda tidak dapat membatalkan penghapusan.
</Warning>

Contoh berikut menghapus sebuah profil pengguna:

<CodeGroup>
  ```bash cURL
  curl -X DELETE "https://api.anthropic.com/v1/user_profiles/$PROFILE_ID" \
    -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant user-profiles delete --user-profile-id "$PROFILE_ID"
  ```

  ```python Python
  client = anthropic.Anthropic()

  deleted = client.user_profiles.delete(profile_id)

  print(deleted.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const deleted = await client.userProfiles.delete(profileId);

  console.log(deleted.id);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var deleted = await client.UserProfiles.Delete(profileId);

  Console.WriteLine(deleted.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  deleted, err := client.UserProfiles.Delete(
  	context.Background(),
  	profileID,
  	anthropic.UserProfileDeleteParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(deleted.ID)
  ```

  ```java Java
  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var deleted = client.userProfiles().delete(profileId);

      IO.println(deleted.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $deleted = $client->userProfiles->delete($profileId);

  echo $deleted->id, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  deleted = client.user_profiles.delete(profile_id)

  puts deleted.id
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let deleted = client.user_profiles().delete(profile_id).await?;

  println!("{}", deleted.id);
  ```
</CodeGroup>

Respons mengulang ID dengan `"type": "user_profile_deleted"`. Jika penghapusan mengembalikan error server, coba lagi. Jika percobaan ulang mengembalikan `404`, penghapusan pertama telah berhasil.

Setelah penghapusan, endpoint profil pengguna mengembalikan `404` untuk ID tersebut. Hingga sekitar 10 menit, permintaan inferensi yang membawa ID yang telah dihapus masih dapat berhasil. Setelah itu, [platform yang memeriksa ID pada setiap permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#if-a-request-returns-a-400) menolak permintaan tersebut dengan `400`. Di setiap platform, berhentilah mengirim ID yang telah dihapus.

## Aturan dan kasus khusus

### Jika profil pengguna dilampirkan ke sebuah workspace

Arsipkan setiap workspace yang dilampiri profil pengguna tersebut, lalu hapus profil pengguna tersebut. Langkah-langkah berikut menggunakan [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api), yang memerlukan akses admin. Anda juga dapat mengarsipkan workspace di Claude Console.

Jika pelanggan akhir tetap bersama Anda, pertama-tama siapkan workspace baru untuk profil pengguna baru mereka dan pindahkan permintaan mereka ke workspace tersebut. Anda tidak dapat mengubah [profil pengguna yang dilampirkan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#if-a-workspace-has-a-profile-attached) pada sebuah workspace, dan file serta data lainnya tidak berpindah antar-workspace. Kemudian, ikuti langkah-langkah berikut untuk profil pengguna yang lama.

1. [Tampilkan daftar workspace Anda](https://platform.claude.com/docs/id/api/organization/workspaces/list), baca setiap halaman, dan cari ID profil pengguna tersebut di `user_profile_id`. Di Claude Platform on AWS, tampilkan daftar workspace di setiap akun AWS dan region yang Anda gunakan.
2. Ambil apa yang masih Anda perlukan dari setiap workspace, dan hapus apa pun yang harus Anda musnahkan. Pengarsipan tidak menghapus file atau hasil message batch milik workspace, dan setelahnya Anda tidak dapat mengunduh atau menghapusnya.
3. Anda tidak dapat membatalkan langkah ini, dan langkah ini menghentikan semua permintaan melalui workspace tersebut. [Arsipkan setiap workspace](https://platform.claude.com/docs/id/manage-claude/workspaces#archive-a-workspace).
4. Hapus profil pengguna tersebut. Kirim permintaan melalui workspace yang tidak diarsipkan. Jika API mengembalikan `400`, ikuti pesannya, yang dapat memberikan waktu tunggu sebelum Anda mencoba lagi.

Setelah penghapusan, setiap workspace yang diarsipkan tetap menampilkan ID yang telah dihapus di field `user_profile_id`-nya, dan Anda tidak dapat mengosongkannya.

### Jika sebuah field memiliki nilai yang tidak Anda kenali

Perlakukan nilai yang tidak Anda kenali sebagai berikut:

| Field | Perlakukan nilai sebagai |
| ----- | ----- |
| `enforcement_status` | `restricted` |
| `enforcement_actions[].type` | `restriction` |
| `enforcement_actions[].reason` | `unspecified` |
| `enforcement_actions[].action` | `null` |

### Jika Anda memeriksa `updated_at` untuk mendeteksi perubahan

Jangan mengandalkan `updated_at` untuk mendeteksi perubahan, karena perubahan pada `enforcement_status` dan `enforcement_actions` tidak selalu memperbaruinya. Untuk mengetahui apa yang sebaiknya dibandingkan, lihat [Temukan profil pengguna yang memiliki tindakan terbuka](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles#find-profiles-that-have-an-open-action).

### Jika field penegakan tidak ada

Jika sebuah respons tidak memiliki `enforcement_status` maupun `enforcement_actions`, periksa header `anthropic-beta` pada permintaan. Beta `user-profiles-2026-09-04` dan beta profil pengguna mana pun yang lebih awal menghilangkan kedua field tersebut dan membuat filter daftar `enforcement_status[]` mengembalikan `400`. Hapus beta tersebut, tetapi pertahankan beta lainnya.

Dengan SDK atau CLI, panggil `client.user_profiles` (typescript: `client.userProfiles`; csharp, go: `client.UserProfiles`; java: `client.userProfiles()`; php: `$client->userProfiles`; cli: `ant user-profiles`; rust: `client.user_profiles()`) alih-alih `client.beta.user_profiles` (typescript: `client.beta.userProfiles`; csharp, go: `client.Beta.UserProfiles`; java: `client.beta().userProfiles()`; php: `$client->beta->userProfiles`; cli: `ant beta:user-profiles`; rust: `client.beta().user_profiles()`). Beberapa rilis namespace beta menambahkan beta profil pengguna ke header dengan sendirinya.

### Jika Anda menggunakan Claude Platform on AWS

Di [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), jangan mengandalkan field penegakan untuk melaporkan tindakan. Profil pengguna di sana dapat menunjukkan tindakan yang terbuka, atau dapat menunjukkan `unrestricted` dan `enforcement_actions` yang kosong meskipun ada tindakan yang terbuka.
