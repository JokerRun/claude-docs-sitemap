---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/end-customer-applications
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: bb1a99de4e51f5cd42a1626d55d82b867fe7439877e35a45d373389e49b5bf83
---

---
title: Memungkinkan pelanggan akhir mengajukan permohonan zero data retention
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/end-customer-applications
description: Kirimkan tautan kepada pelanggan akhir agar mereka dapat mengajukan permohonan zero data retention (ZDR) ke Anthropic, lalu pindahkan lalu lintas mereka setelah Anthropic menyetujuinya.
---

Ikuti langkah-langkah ini jika Anthropic memberi tahu Anda bahwa pelanggan Anda (“pelanggan akhir”) mengajukan permohonan langsung ke Anthropic untuk zero data retention (ZDR) pada [Covered Models](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Setiap pelanggan akhir mengajukan permohonan di [Verification Portal](https://portal.anthropic.com) melalui “enrollment link” (tautan pendaftaran) yang Anda kirimkan. Anthropic meninjau setiap permohonan, yang dapat memakan waktu beberapa minggu.

Pengaturan Legacy ZDR Anda menyediakan ZDR, dan ketentuan pada langkah 2 memperluasnya ke Covered Models yang dicakupnya. Persetujuan Anthropic menentukan pelanggan akhir mana yang dapat menggunakan ZDR pada model-model tersebut.

Anda melakukan langkah 1 dan 2 sekali, serta langkah 3–6 untuk setiap pelanggan akhir.

Beberapa kasus menempuh jalur yang berbeda:

* **Anda memeriksa dan menandai pelanggan akhir sendiri:** Ikuti [Memeriksa pelanggan akhir mana yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility) sebagai gantinya.
* **Pengguna akhir Anda tidak dapat mengarahkan atau memberikan prompt ke model:** Baca [Jika pengguna akhir Anda tidak dapat mengarahkan atau memberikan prompt ke model](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#if-your-end-users-cant-prompt-the-model) terlebih dahulu.
* **Anda menggunakan platform cloud:** Baca [Jika Anda menggunakan platform cloud](https://platform.claude.com/docs/id/manage-claude/user-profiles/end-customer-applications#cloud-platforms) terlebih dahulu.
* **Pelanggan akhir juga menginginkan Enterprise Frontier Safeguards:** Ikuti halaman ini untuk ZDR. Untuk Enterprise Frontier Safeguards, ikuti [Lakukan onboarding pelanggan yang mengajukan permohonan ke Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#customers-who-apply).

## Siapa yang dapat mengajukan permohonan

Rujuk hanya pelanggan akhir yang membutuhkan ZDR dan kemungkinan besar memenuhi syarat.

Permohonan ini ditujukan bagi pelanggan akhir yang memenuhi semua kondisi berikut:

* Merupakan perusahaan mapan yang dapat diverifikasi Anthropic dari catatan publik.
* Memiliki perjanjian langsung dengan Anda.
* Menggunakan produk Anda untuk penggunaan bisnis internalnya sendiri.

Perusahaan yang membeli akses API dari Anda (profil pengguna `passthrough`) tidak dapat memperoleh ZDR dengan cara ini. Lihat [Tentukan siapa yang mendapatkan profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#decide-who-gets-a-profile).

Pelanggan akhir mengisi permohonan Enterprise Frontier Safeguards di bawah **Program** di portal, meskipun mereka hanya membutuhkan ZDR.

## Sebelum Anda memulai

Anda memerlukan hal-hal berikut:

* **Pengaturan Legacy ZDR:** Organisasi yang melayani pelanggan akhir memerlukan [pengaturan Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope). Jika tidak memilikinya, tanyakan kepada tim akun Anda.
* **Persetujuan untuk perusahaan Anda:** Anthropic harus menyetujui perusahaan Anda untuk [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview). Anda tidak perlu menyiapkannya, dan Anda dapat menerima ketentuan pada langkah 2 sebelum Anda disetujui. Jika perusahaan Anda belum disetujui, [ajukan permohonan Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply).
* **Organisasi yang membuat profil pengguna dan tautan:** Organisasi ini berada di Claude API dan diatur ke [**Customer use**](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps) di portal. Biasanya ini adalah organisasi yang melayani pelanggan akhir. Jika Anda tidak memilikinya, tanyakan kepada tim akun Anda.
* **Admin yang dapat menerima ketentuan:** Cari tahu [siapa yang dapat menerima ketentuan](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#accept-the-terms) dan cara membuka Verification Portal.

## 1. Pisahkan lalu lintas Anda

Anda memerlukan dua workspace: satu dengan ZDR untuk pelanggan akhir yang disetujui, dan satu dengan retensi 30 hari untuk semua pelanggan lainnya. Buat dan uji keduanya dengan langkah-langkah di [Pisahkan lalu lintas yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic). Pada jalur ini, “memenuhi syarat” berarti Anthropic telah menyetujui pelanggan akhir tersebut.

Sampai Anthropic menyetujui pelanggan akhir, kirimkan semua permintaan mereka ke model yang dicakup ketentuan Anda melalui workspace dengan retensi 30 hari.

Jika Anthropic telah memberi Anda tanggal yang lebih lambat untuk model tertentu, pisahkan lalu lintas model tersebut paling lambat pada tanggal itu. Untuk menggunakan model tersebut dengan ZDR sebelum tanggal itu, terima ketentuan pada langkah 2. Jika Anda juga menggunakan model lain yang dicakup ketentuan, pisahkan lalu lintasnya sebelum Anda menerima ketentuan.

## 2. Terima ketentuan

<Warning>
  Selesaikan langkah 1 terlebih dahulu, kecuali Anda hanya menggunakan model yang memiliki tanggal lebih lambat. Menerima ketentuan akan mengaktifkan akses ZDR ke model yang dicakupnya di setiap workspace tanpa retensi 30 hari, termasuk Default Workspace. Pelanggan akhir yang belum disetujui akan mendapatkan ZDR di sana.
</Warning>

Minta admin untuk [menerima **Platform Zero Data Retention terms**](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#accept-the-terms) di Verification Portal. Ketentuan Enterprise Frontier Safeguards tidak menggantikannya. Jika ketentuan tidak muncul, tanyakan kepada tim akun Anda.

Kemudian, [periksa bahwa akses sudah aktif](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#check-access). Jangan pindahkan lalu lintas pelanggan akhir mana pun hingga langkah 6.

## 3. Buat profil pengguna

[Buat profil pengguna untuk setiap pelanggan akhir](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#create-a-profile-for-each-end-customer) dengan `access_type` (java, php: `accessType`; csharp, go: `AccessType`; cli: `--access-type`) diatur ke `application`, yaitu nilai default. Kemudian, [atribusikan setiap permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#attribute-each-request) untuk pelanggan akhir tersebut dengan ID profil pengguna.

## 4. Kirim tautan pendaftaran

Kirim tautan hanya kepada pelanggan akhir yang dijelaskan di [Siapa yang dapat mengajukan permohonan](https://platform.claude.com/docs/id/manage-claude/user-profiles/end-customer-applications#who-can-apply).

Pertama, kirimkan [Mengajukan permohonan dari tautan vendor](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply-from-a-link) kepada pelanggan akhir, agar mereka dapat mengumpulkan apa yang diminta dalam permohonan.

Setelah mereka siap, [buat tautan pendaftaran](https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal#create-the-link) untuk profil pengguna mereka. Hanya admin organisasi Anthropic mereka yang dapat mengajukan permohonan. Jika mereka tidak memiliki organisasi, mereka membuatnya dari tautan tersebut. Pelanggan akhir yang sudah disetujui Anthropic menautkan profil pengguna dan tidak mengajukan permohonan lagi.

Jika pembuatan tautan menghasilkan `404` dan ID profil pengguna sudah benar, periksa bahwa Anda telah menerima ketentuan dan organisasi diatur ke **Customer use**. Akses dapat memerlukan waktu beberapa menit. Jika kesalahan berlanjut, tanyakan kepada tim akun Anda.

## 5. Periksa persetujuan

Jangan kirimkan beta yang namanya diawali dengan `user-profiles-`, karena beberapa di antaranya tidak menyertakan status. [Ambil setiap profil pengguna](https://platform.claude.com/docs/id/api/user_profiles/retrieve) berdasarkan ID-nya, karena panggilan list tidak mengembalikan status:

<CodeGroup>
  <CodeGroupItem>
    Contoh ini mendapatkan token akses dari [masuk melalui CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication). Workload mengirimkan [token federasi](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#authenticate-from-your-workload) miliknya sebagai gantinya, dan pemegang kunci mengirimkan kunci API pengembang di header `x-api-key`.

    ```bash cURL
    curl "https://api.anthropic.com/v1/user_profiles/$PROFILE_ID" \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21"
    ```
  </CodeGroupItem>

  ```bash CLI
  ant user-profiles retrieve --user-profile-id "$PROFILE_ID"
  ```

  ```python Python
  client = anthropic.Anthropic()

  profile = client.user_profiles.retrieve(profile_id)

  print(profile.programs)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const profile = await client.userProfiles.retrieve(profileId);

  console.log(profile.programs);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var profile = await client.UserProfiles.Retrieve(profileId);

  Console.WriteLine(profile.Programs);
  ```

  ```go Go
  client := anthropic.NewClient()

  profile, err := client.UserProfiles.Get(
  	context.Background(),
  	profileID,
  	anthropic.UserProfileGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(profile.Programs.RawJSON())
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var profile = client.userProfiles().retrieve(profileId);

  IO.println(profile.programs());
  ```

  ```php PHP
  $client = new Client();

  $profile = $client->userProfiles->retrieve($profileId);

  echo json_encode($profile->programs, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  profile = client.user_profiles.retrieve(profile_id)

  puts profile.programs
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let profile = client.user_profiles().retrieve(&profile_id).await?;

  println!("{:#?}", profile.programs);
  ```
</CodeGroup>

Dalam respons, baca status pengecualian retensi data. Untuk pelanggan akhir yang disetujui, tampilannya seperti ini:

```json
{
  "programs": {
    "efs": {
      "features": {
        "data_retention_exemption": {
          "status": "active"
        }
      }
    }
  }
}
```

Kemudian, tindak lanjuti statusnya:

* **`active`:** Anthropic telah menyetujui pelanggan akhir. Lanjutkan ke langkah 6.
* **Status lain, atau tidak ada status:** Profil pengguna belum ditautkan, permohonan sedang ditinjau atau ditolak, atau persetujuan tidak lagi berlaku, dan respons tidak menyebutkan yang mana. Tetap kirimkan permintaan mereka melalui workspace dengan retensi 30 hari. Tanyakan kepada pelanggan akhir tentang status permohonan mereka.

## 6. Pindahkan lalu lintas

Saat statusnya `active`, kirimkan permintaan pelanggan akhir melalui workspace dengan ZDR. Jika pelanggan akhir menyediakan Claude kepada pelanggan mereka sendiri, hanya penggunaan internal mereka yang mendapatkan ZDR. Tetap kirimkan permintaan mereka yang lain melalui workspace dengan retensi 30 hari. Beri tahu pelanggan akhir bahwa ZDR baru berlaku setelah Anda memindahkan lalu lintas mereka.

## Terus periksa persetujuan

Anthropic dapat mencabut persetujuan, dan permintaan melalui workspace yang salah tidak menghasilkan kesalahan. Periksa setiap status secara terjadwal. Jika status tidak lagi `active`, pindahkan kembali permintaan pelanggan akhir ke workspace dengan retensi 30 hari.

## Berhenti menawarkan ZDR kepada pelanggan akhir

Beri tahu pelanggan akhir terlebih dahulu. Kemudian, pindahkan permintaan mereka ke workspace dengan retensi 30 hari.

## Jika Anda menggunakan platform cloud

Hubungi tim akun Anda sebelum langkah 2, karena mereka mungkin perlu menyiapkan akses terlebih dahulu. Anda tetap membuat profil pengguna dan tautan dari organisasi di Claude API. Di Claude Models on Google Cloud (Google managed), [kecualikan dari ZDR proyek](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#keep-zdr-off-a-google-cloud-project) yang melayani pelanggan akhir yang belum disetujui.

Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, Anda juga memerlukan proyek Google Cloud atau akun AWS yang ditautkan, yang tautannya tidak dapat Anda lepaskan sendiri. Tautkan proyek atau akun yang disebutkan di [Menggunakan profil pengguna di platform cloud](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms). Di Microsoft Foundry, minta tim akun Anda untuk [menautkan organisasi Foundry Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#microsoft-foundry). Di ketiga platform tersebut, ZDR dapat mencakup seluruh akun, proyek, atau langganan, jadi tanyakan kepada tim akun Anda cara mengirimkan lalu lintas yang disetujui. Untuk mengaktifkan ZDR di Amazon Bedrock, lihat [Menyiapkan ZDR untuk pelanggan akhir Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention?cloud=aws_bedrock#set-up-zdr).
