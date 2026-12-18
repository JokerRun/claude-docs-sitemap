---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 88d634c7c72e142d189f980ee7dbce6be15d073c1a1e8d9c67b67cdf154d8219
---

---
title: Melakukan onboarding pelanggan ke Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard
description: Periksa bahwa pelanggan memenuhi syarat, buat dan tandai profil pengguna mereka, tunggu persetujuan, lalu kirim permintaan mereka.
---

Onboarding meminta Anthropic untuk menyetujui [profil pengguna](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#how-it-works) pelanggan untuk [Enterprise Frontier Safeguards (EFS)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms). Hingga persetujuan tersebut diberikan, Anthropic dapat menolak permintaan pelanggan di workspace yang EFS-nya aktif.

Jika Anthropic memberi tahu Anda bahwa pelanggan Anda mengajukan permohonan secara langsung, Anda tidak memerlukan daftar kelayakan atau skrip pencocokan. Ikuti [Lakukan onboarding pelanggan yang mengajukan permohonan ke Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#customers-who-apply) sebagai pengganti langkah 1–3.

## Prasyarat

Anda memerlukan empat hal:

* **Penyiapan:** Organisasi Anda telah [disiapkan untuk menawarkan EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up).
* **Daftar kelayakan:** Versi terbaru dari [daftar kelayakan Anthropic](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#download-with-the-api). Unduh setiap versi sekali dan simpan ID-nya. Permintaannya sama seperti untuk zero data retention (ZDR). Anda mendapatkan akses setelah Anda disetujui dan telah menerima ketentuan EFS.
* **Skrip pencocokan:** Skrip dan instruksinya, dari tim akun Anthropic Anda.
* **Kredensial:** Sebuah [kredensial untuk panggilan onboarding](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#credentials) dari organisasi yang membawa lalu lintas pelanggan Anda, dengan [peran developer atau lebih tinggi](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#which-role-a-credential-needs).

## 1. Periksa bahwa pelanggan memenuhi syarat

Hanya pelanggan yang memiliki perjanjian langsung dengan Anda yang dapat memenuhi syarat. Perlakukan pelanggan lainnya sebagai [pelanggan tanpa EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs).

Jika Anda memiliki [kriteria yang disetujui Anthropic secara tertulis](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#approved-criteria), terapkan kriteria tersebut sebelum daftar.

Cocokkan pelanggan dengan daftar di sistem Anda sendiri. Gunakan skrip pencocokan, atau terapkan aturan dalam instruksinya dengan alat Anda sendiri. Pemeriksaan ini tidak mengirimkan daftar pelanggan Anda atau nama pelanggan mana pun kepada Anthropic.

Untuk pelanggan dengan perjanjian langsung, pencocokan memiliki dua hasil:

* **Ada di daftar:** Mereka memenuhi syarat, sehingga Anda dapat menandai mereka. Mereka [tidak perlu menyelesaikan apa pun dengan Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#verify-with-anthropic).
* **Tidak ada di daftar:** Tanyakan kepada tim akun Anda. Hingga Anthropic menyetujui mereka, perlakukan mereka sebagai [pelanggan tanpa EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs).

Daftar ini bersifat rahasia berdasarkan Perjanjian Anda dengan Anthropic: gunakan hanya untuk memeriksa kelayakan, dan bagikan hanya kepada orang-orang di organisasi Anda yang perlu melihatnya untuk melakukan pekerjaan tersebut.

## 2. Buat dan tandai profil pengguna

Buat hanya satu profil pengguna untuk setiap pelanggan. Tandai sebagai memenuhi syarat, karena berada di daftar tidak memberikan persetujuan EFS. Jika pelanggan menyediakan Claude untuk pelanggan mereka sendiri, [gunakan dua profil pengguna](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-who-serve-claude) sebagai gantinya.

Tanda Anda hanya mencakup pelanggan tersebut, jadi jangan gunakan kembali profil pengguna tersebut untuk pelanggan lain. Profil pengguna pelanggan seharusnya tidak berubah. Jika Anda perlu mengubahnya, jangan ubah lebih dari sekali dalam periode 30 hari mana pun.

Dengan menandai pelanggan, Anda memberi tahu Anthropic bahwa Anda telah menetapkan kelayakan mereka sebagaimana diwajibkan oleh ketentuan EFS, dan bahwa Anda menyimpan catatan yang diperlukan. Anthropic dapat mengaudit catatan tersebut.

Untuk pelanggan yang [membeli akses API dari Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#decide-who-gets-a-profile), buat profil pengguna dengan API, karena Claude Console tidak dapat mengatur `access_type` (java, php: `accessType`; csharp, go: `AccessType`).

<Tabs>
  <Tab title="Claude Console">
    Sebagai Admin Organisasi, ikuti **Tambahkan profil pengguna** di halaman [Profil pengguna](https://platform.claude.com/user-profiles), atau buka profil pengguna yang sudah ada dan aktifkan **Memenuhi syarat EFS**. Jika Anda mencocokkan dengan versi daftar yang lebih lama, pilih versi tersebut di bawah **Versi daftar kelayakan**, karena versi terbaru sudah dipilih sebelumnya.

    Jika suatu kontrol tidak muncul, ikuti [perbaikan untuk kontrol yang tidak ada](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting#missing-controls).
  </Tab>

  <Tab title="API">
    Jika pelanggan belum memilikinya, [buat profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#send-the-create-request). Kemudian, [tandai profil pengguna sebagai memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer) dengan permintaan yang sama seperti untuk ZDR.

    Anda juga dapat [membuat dan menandai dalam satu permintaan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#create-and-mark).
  </Tab>
</Tabs>

Simpan ID profil pengguna bersama catatan pelanggan Anda.

## 3. Tunggu persetujuan Anthropic

Anthropic biasanya memutuskan dalam hitungan detik dan tetap dapat menolak pelanggan yang telah Anda tandai. Console menampilkan **Tertunda** atau **Ditolak** tetapi tidak menampilkan apa pun untuk persetujuan. Untuk melihat persetujuan, ambil profil pengguna dengan `GET /v1/user_profiles/{id}` dan baca `programs.efs` (csharp, go: `Programs.Efs`):

<CodeGroup>
  <CodeGroupItem>
    Contoh ini mendapatkan token akses dari [masuk melalui CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication). Sebuah workload, seperti server, mengirimkan [token federasi](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#authenticate-from-your-workload) miliknya di header `Authorization` sebagai gantinya.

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

Kemudian, tindak lanjuti `programs.efs.status` (csharp, go: `Programs.Efs.Status`):

| Status | Yang harus dilakukan |
| ----- | ----- |
| `pending` | Belum diputuskan.<br />Jauhkan permintaan mereka dari workspace yang EFS-nya aktif.<br />Periksa lagi nanti. Jika tetap `pending`, lihat [perbaikan untuk tanda berdasarkan ketentuan ZDR](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting#feature-stays-inactive). |
| `active` | Disetujui.<br />Lanjutkan setelah [fitur `storage` dan `human_review_exemption`](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events#programs-field) berstatus `active`. |
| `rejected` | Ditolak atau ditarik.<br />Perlakukan mereka sebagai [pelanggan tanpa EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs).<br />Menandai lagi tidak mengubah hal ini. |

Jika `programs.efs` (csharp, go: `Programs.Efs`) bernilai `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`) atau suatu fitur tetap `inactive`, ikuti perbaikan untuk [pelanggan yang tidak memiliki status](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting#no-status) atau [fitur yang tetap inactive](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting#feature-stays-inactive).

Jika pelanggan memegang kunci dan bucket mereka sendiri, [siapkan bucket dan kunci pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up) selanjutnya.

## 4. Tambahkan ID profil pengguna ke setiap permintaan

Jangan pernah mengirimkan [informasi kesehatan yang dilindungi](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#set-up-key-and-bucket) ke workspace yang EFS-nya aktif. Untuk pelanggan pertama Anda, [verifikasi penyiapan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#test-your-setup) sebelum Anda mengirimkan permintaan sungguhan.

[Kirim ID profil pengguna pelanggan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#attribute-each-request) di header `anthropic-user-profile-id`, melalui [workspace untuk permintaan tersebut](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#choose-the-workspace):

| Permintaan untuk | Kirim melalui |
| ----- | ----- |
| Pelanggan yang bucket-nya Anda pegang | Workspace yang EFS-nya aktif |
| Pelanggan yang memegang bucket mereka sendiri | [Workspace yang ditautkan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#link-a-workspace) milik pelanggan |
| [Pelanggan yang mendapatkan ZDR alih-alih EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-with-zdr) | [Workspace untuk lalu lintas ZDR](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic) |
| [Pelanggan tanpa EFS maupun ZDR](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs) | Workspace tanpa EFS |
| Penggunaan Anda sendiri | [Organisasi internal](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization) Anda, tanpa ID profil pengguna |

Untuk setiap respons dengan ID pesan `msg_...`, catat ID tersebut bersama ID profil pengguna. Log ini dapat membantu Anda menelusuri [Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#your-customers-safety-cases) dan [catatan Access Transparency](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#access-transparency) hingga ke pelanggan.

## Verifikasi

Jika Anda memegang bucket, kirimkan permintaan uji dengan ID profil pengguna pelanggan melalui workspace yang EFS-nya aktif. Anthropic mengatribusikan permintaan tersebut kepada pelanggan itu, jadi gunakan konten uji yang tidak berbahaya.

Penyiapan berfungsi ketika objek baru muncul di bawah `slab/` atau `safeguards-data/slab/` di bucket Anda. Tunggu 10 menit setelah objek baru pertama sebelum Anda mengirimkan lalu lintas sungguhan. Jika tidak ada yang muncul, ikuti pemeriksaan untuk [bucket Amazon S3](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude#how-long-changes-take) atau [bucket Cloud Storage](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs#confirm-that-objects-arrive).

Dua kasus menggunakan pemeriksaan lain:

* **Workspace lain sudah mengirimkan data ke bucket Anda:** Ikuti bagian [Periksa penyiapan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#check-your-setup) dalam panduan penyiapan EFS.
* **Pelanggan memegang bucket mereka sendiri:** Gunakan [pemeriksaan untuk workspace yang ditautkan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#check-the-result).

## Lakukan onboarding pelanggan yang mengajukan permohonan ke Anthropic

Untuk [pelanggan yang mengajukan permohonan ke Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-who-apply), langkah-langkah ini menggantikan langkah 1–3. Saat Anda [menyiapkan organisasi Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up), terima ketentuan EFS, meskipun Anda sudah menerima ketentuan ZDR.

Untuk [penawaran non-promptable](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings), periksa [pelanggan mana yang dapat Anda layani dengan EFS](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/requirements#end-customers) sebelum Anda mengirimkan tautan apa pun.

Hingga langkah terakhir, layani pelanggan sebagai [pelanggan tanpa EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs). Langkah-langkah ini melakukan onboarding satu pelanggan:

1. Jika pelanggan belum memilikinya, [buat profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#send-the-create-request) dengan `access_type` (java, php: `accessType`; csharp, go: `AccessType`; cli: `--access-type`) diatur ke `application`. Jika mereka menyediakan Claude untuk pelanggan mereka sendiri, [gunakan dua profil pengguna](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-who-serve-claude).
2. Kirimkan kepada pelanggan [Mengajukan permohonan dari tautan vendor](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply-from-a-link). Kecuali mereka memberi tahu Anda bahwa mereka sudah menautkan profil pengguna untuk penggunaan internal mereka, [buat tautan pendaftaran](https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal#create-the-link) untuknya ketika mereka siap.
3. Secara terjadwal, [ambil profil pengguna](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-status) dan periksa [status fitur](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events#programs-field) `storage`, `cmek`, dan `human_review_exemption` miliknya. Ketiganya menjadi `active` setelah Anthropic menyetujui pelanggan dan pelanggan menerima ketentuan EFS di Verification Portal. Respons mungkin tidak menampilkan penolakan, jadi tanyakan kepada pelanggan bagaimana status permohonan mereka.
4. [Siapkan bucket dan kunci pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up).
5. Lanjutkan di [Tambahkan ID profil pengguna ke setiap permintaan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#name-the-customer).

Terus periksa ketiga fitur tersebut. Gunakan EFS untuk pelanggan hanya selama fitur-fitur tersebut tetap `active`. Untuk mengakhiri EFS, [pindahkan lalu lintas](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-offboard#move-off-efs).

## Referensi

<CardGroup cols={2}>
  <Card title="Aturan workspace dan platform" icon="sitemap" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules">
    Kredensial, Access Transparency, dan platform lain.
  </Card>

  <Card title="Field status dan event" icon="book" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events">
    Nilai status, fitur, dan event perubahan.
  </Card>
</CardGroup>

## Topik terkait

<CardGroup cols={3}>
  <Card title="Aturan kelayakan pelanggan" icon="list" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules">
    Kriteria yang disetujui, tanda, dan pelanggan tanpa EFS.
  </Card>

  <Card title="Mengelola pelanggan" icon="sliders" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers">
    Persetujuan, Safety Cases, dan kegagalan.
  </Card>

  <Card title="Menggunakan bucket dan kunci yang dipegang pelanggan" icon="database" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket">
    Kapan cocok digunakan, dan apa yang dapat dilihat pelanggan Anda.
  </Card>
</CardGroup>
