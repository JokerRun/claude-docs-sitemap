---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 644bfd04c34828ad58b81648be149dfad658b64a19c1cd0a1161bc8188e9d558
---

---
title: Menawarkan Enterprise Frontier Safeguards di Amazon Bedrock
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock
description: Jadilah platform Enterprise Frontier Safeguards di Amazon Bedrock, lakukan onboarding setiap pelanggan akhir, kirim permintaan mereka, dan tinjau Safety Cases.
---

[Enterprise Frontier Safeguards (EFS)](https://www.anthropic.com/news/enterprise-frontier-safeguards) menyimpan prompt dan respons yang dipertahankan di penyimpanan yang dikendalikan oleh pelanggan. Panduan ini ditujukan untuk platform: perusahaan yang menyediakan Claude kepada pelanggan mereka sendiri (“pelanggan akhir”) melalui Amazon Bedrock. Langkah-langkah ini berlaku untuk [model yang dicakup oleh EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#availability). Untuk latar belakang, lihat [Menawarkan Enterprise Frontier Safeguards kepada pelanggan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms) dan [apa yang berbeda di Amazon Bedrock](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#differences).

Setiap pelanggan akhir yang menggunakan EFS diisolasi dalam proyek Bedrock mereka sendiri di akun AWS Anda. Anda menautkan proyek tersebut ke “user profile” (profil pengguna), yang mengidentifikasi pelanggan akhir kepada Anthropic. Dengan begitu, Anthropic dapat mengisolasi masalah pada satu pelanggan akhir dari pelanggan lainnya.

<Frame>
  ![Dua pelanggan akhir, masing-masing dengan profil pengguna mereka sendiri yang ditautkan ke proyek Bedrock mereka sendiri di akun AWS Anda](https://platform.claude.com/docs/id/images/efs-for-your-customers-amazon-bedrock.svg)

  Dua pelanggan akhir, A dan B, berdampingan. Masing-masing memiliki profil pengguna sendiri di organisasi Anthropic Anda, yang ditautkan ke proyek Bedrock mereka sendiri di akun AWS Anda. Enterprise Frontier Safeguards (EFS) aktif untuk setiap proyek dan nonaktif untuk akun.
</Frame>

## Prasyarat

Anda memerlukan hal-hal berikut:

* Akun AWS untuk lalu lintas pelanggan Anda
* Peran AWS yang izinnya mencakup `sts:GetWebIdentityToken` dan `sts:TagGetWebIdentityToken`
* AWS CLI 2.42.0 atau yang lebih baru
* Organisasi Anthropic, dengan [`ant` CLI yang sudah masuk](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication) sebagai Admin Organisasi
* Izin untuk mengajukan permohonan sebagai platform, dari tim akun Anthropic dan AWS Anda

Jangan gunakan EFS untuk lalu lintas yang mencakup “protected health information” (informasi kesehatan yang dilindungi), atau PHI, meskipun Anda memiliki “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan penyedia cloud Anda. Jika perusahaan Anda memiliki BAA dengan Anthropic, EFS saat ini tidak tersedia untuk organisasi Anda di platform ini.

<Warning>
  Jangan gunakan akun AWS yang memiliki EFS untuk lalu lintas Anda sendiri atau akun yang memiliki “zero data retention” (retensi data nol). Langkah-langkah ini menonaktifkan EFS dan Enterprise Data Controls untuk akun tersebut, yang juga dapat mengakhiri zero data retention akun itu.
</Warning>

## 1. Menjadi platform EFS

### Mengajukan permohonan

Aktifkan federasi identitas keluar (outbound identity federation) di akun AWS Anda, yang memungkinkan AWS mengonfirmasi kepada Anthropic bahwa akun tersebut milik Anda:

```bash
aws iam enable-outbound-web-identity-federation
```

Kemudian, mulai permohonan:

```bash
aws bedrock start-trusted-access-program-account-application \
  --program-identifier anthropic-efs-platform \
  --region us-east-1
```

Dalam waktu satu jam, buka tautan ini dengan `applicationToken` dari respons. Perlakukan tautan ini sebagai rahasia.

```text wrap
https://portal.anthropic.com/partner-login/aws#applicationToken=<application token>
```

Tautan tersebut membuka Verification Portal. Setelah akun AWS ditautkan ke organisasi Anthropic di sana, Anda tidak dapat melepaskan tautannya sendiri.

1. Masuk ke organisasi Anthropic yang akan menampung profil pengguna Anda.
2. Tautkan akun AWS Anda dan ajukan permohonan untuk menjadi platform.
3. [Terima ketentuan EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#sign-the-terms) untuk penggunaan pelanggan, lalu kembali ke halaman ini.

### Menunggu persetujuan

Anthropic meninjau permohonan Anda. Anda disetujui ketika perintah ini mengembalikan status `eligible`:

```bash
aws bedrock get-trusted-access-program \
  --program-identifier anthropic-efs-platform \
  --region us-east-1
```

### Menonaktifkan EFS dan Enterprise Data Controls untuk akun

EFS seharusnya hanya aktif untuk proyek milik pelanggan akhir yang memenuhi syarat. Setiap pelanggan akhir harus diisolasi dalam proyek mereka sendiri, dan Anda menyatakan kelayakan masing-masing secara terpisah. Mengaktifkan EFS untuk seluruh akun atau organisasi AWS Anda akan meniadakan isolasi tersebut. Hal ini juga dapat menyebabkan permintaan yang tidak menyebutkan proyek tertaut gagal dengan error 400.

Nonaktifkan EFS dan [Enterprise Data Controls](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview#enterprise-data-controls) agar akun Anda tidak mewarisinya jika organisasi AWS Anda mendaftar:

```bash
aws bedrock put-trusted-access-program-account-enrollment \
  --program-identifier anthropic-efs \
  --opt-in disabled \
  --region us-east-1

aws bedrock put-trusted-access-program-account-enrollment \
  --program-identifier anthropic-edc \
  --opt-in disabled \
  --region us-east-1
```

### Mendaftar sebagai platform

Daftarkan akun AWS Anda dalam program platform:

```bash
aws bedrock put-trusted-access-program-account-enrollment \
  --program-identifier anthropic-efs-platform \
  --opt-in enabled \
  --region us-east-1
```

## 2. Menyiapkan bucket dan kunci

Untuk setiap [pelanggan akhir yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#check-eligibility), tentukan siapa yang memegang bucket S3 dan kunci KMS. Siapa pun yang memegangnya juga [meninjau Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#review-safety-cases).

| Pelanggan akhir | Tempat data mereka disimpan | Siapa yang meninjau Safety Cases |
| ----- | ----- | ----- |
| Memenuhi syarat, Anda memegang bucket dan kunci | Bucket Anda | Anda |
| Memenuhi syarat, mereka memegang bucket dan kunci | Bucket mereka | Pelanggan akhir |
| [Tidak memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#without-efs) | Penyimpanan Amazon | Amazon |

### Membuat bucket dan kunci

Siapa pun yang memegang bucket dan kunci mengikuti [instruksi bucket dan kunci dari AWS](https://docs.aws.amazon.com/bedrock/latest/userguide/anthropic-efs-enterprise-data-controls.html#efs-edc-setup) dengan pengaturan berikut:

* **Akun:** Jika Anda memegang bucket, gunakan akun AWS yang membuat permintaan. Di akun lain mana pun, transkrip Anda mungkin tidak menyertakan prompt sistem dan definisi alat Anda.
* **Region:** Gunakan Region tempat Anda akan membuat proyek pelanggan akhir.
* **Kebijakan:** Atur `aws:SourceAccount` dalam kebijakan bucket dan kunci ke ID akun AWS platform Anda, bukan milik pelanggan akhir.
* **Notifikasi:** Siapkan notifikasi event S3 untuk `review-cases/` dan `review-notices/` agar tidak ada Safety Case yang terlewat.

Jangan atur satu pun dari dua hal berikut. AWS menerima bucket seperti itu, tetapi pengiriman ke bucket tersebut gagal.

* Retensi default Object Lock
* Kebijakan bucket yang menolak unggahan tanpa header enkripsi

### Jika pelanggan akhir memegang bucket dan kunci

Pelanggan akhir memberikan akses ini kepada peran AWS Anda agar Anda dapat [menyimpan bucket pada proyek mereka](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#save-bucket-and-key):

* `s3:GetObject` dan `s3:PutObject`, hanya pada `amazon-bedrock-retention-storage-validation/*`
* `kms:GenerateDataKey` dan `kms:Decrypt` pada kunci

Transkrip yang diterima pelanggan akhir tidak menyertakan prompt sistem dan definisi alat Anda. Jangan masukkan konten pengguna mereka ke dalam prompt sistem, karena peninjau mereka tidak akan melihatnya. Untuk informasi lebih lanjut, baca [Apa yang dapat dilihat pelanggan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket#what-your-customer-can-see).

## 3. Melakukan onboarding pelanggan akhir

Ulangi langkah ini untuk setiap pelanggan akhir yang menggunakan EFS, setelah Anda memilih atau [menyiapkan bucket dan kunci mereka](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#bucket-and-key). Jika mereka sudah memiliki profil pengguna, membeli akses API dari Anda, atau menyediakan Claude kepada pelanggan mereka sendiri, baca terlebih dahulu [Jenis pelanggan akhir lainnya](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#other-end-customers).

### Memeriksa bahwa mereka memenuhi syarat

[Pemeriksaan kelayakan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-eligibility) sama seperti di Claude Platform. Dapatkan ID daftar kelayakan terbaru dari Anthropic, yang diawali dengan `elst_`:

<CodeGroup>
  <CodeGroupItem>
    Contoh cURL yang memanggil Claude API mendapatkan token akses dari [masuk melalui CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication). Sebuah workload, seperti server, mengirimkan [token federasi](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#authenticate-from-your-workload) miliknya di header `Authorization` sebagai gantinya.

    ```bash cURL
    curl "https://api.anthropic.com/v1/user_profiles/eligibility_lists?policy=efs_edc_20261119&limit=1" \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -H "anthropic-beta: platform-efs-attestation-2026-11-05"
    ```
  </CodeGroupItem>

  ```bash CLI
  ant beta:user-profiles:eligibility-lists list \
    --policy efs_edc_20261119 \
    --limit 1 \
    --max-items 1
  ```

  ```python Python
  client = anthropic.Anthropic()

  page = client.beta.user_profiles.eligibility_lists.list(
      policy="efs_edc_20261119",
      limit=1,
  )

  for version in page.data:
      print(version.id, version.file.size_bytes, version.file.sha256)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const page = await client.beta.userProfiles.eligibilityLists.list({
    policy: "efs_edc_20261119",
    limit: 1
  });

  for (const version of page.data) {
    console.log(version.id, version.file.size_bytes, version.file.sha256);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.UserProfiles.EligibilityLists.List(
      new() { Policy = "efs_edc_20261119", Limit = 1 }
  );

  foreach (var version in page.Items)
  {
      Console.WriteLine($"{version.ID} {version.File.SizeBytes} {version.File.Sha256}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  page, err := client.Beta.UserProfiles.EligibilityLists.List(
  	context.Background(),
  	anthropic.BetaUserProfileEligibilityListListParams{
  		Policy: "efs_edc_20261119",
  		Limit:  anthropic.Int(1),
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for _, version := range page.Data {
  	fmt.Println(version.ID, version.File.SizeBytes, version.File.Sha256)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.userprofiles.eligibilitylists.EligibilityListListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = EligibilityListListParams.builder()
          .policy("efs_edc_20261119")
          .limit(1)
          .build();
      var page = client.beta().userProfiles().eligibilityLists().list(params);

      for (var version : page.data()) {
          IO.println(version.id() + " " + version.file().sizeBytes() + " " + version.file().sha256());
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $page = $client->beta->userProfiles->eligibilityLists->list(
      policy: 'efs_edc_20261119',
      limit: 1,
  );

  foreach ($page->getItems() as $version) {
      echo "{$version->id} {$version->file->sizeBytes} {$version->file->sha256}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  page = client.beta.user_profiles.eligibility_lists.list(
    policy: "efs_edc_20261119",
    limit: 1
  )

  page.data.each do |version|
    puts "#{version.id} #{version.file.size_bytes} #{version.file.sha256}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = EligibilityListListParams::new("efs_edc_20261119").limit(1);
  let lists = client.beta().user_profiles().eligibility_lists();
  let page = lists.list(params).await?;

  for version in page.data {
      let file = version.file;
      println!("{} {} {}", version.id, file.size_bytes, file.sha256);
  }
  ```
</CodeGroup>

[Unduh daftar tersebut](https://platform.claude.com/docs/id/api/beta/user_profiles/eligibility_lists/download) ke sistem Anda sendiri dan [cari pelanggan akhir di dalamnya](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#match-your-end-customers). Tim akun Anthropic Anda memiliki skrip untuk ini. Jika pelanggan akhir tidak ada dalam daftar, tanyakan kepada tim akun Anda.

### Membuat profil pengguna mereka

Buat profil dan nyatakan bahwa pelanggan akhir ada dalam daftar. Gunakan ID daftar dari langkah sebelumnya:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/user_profiles \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: platform-efs-attestation-2026-11-05" \
    -H "content-type: application/json" \
    -d '{
      "name": "Example Co",
      "policy_attestations": {
        "efs_edc_20261119": {
          "type": "list",
          "eligibility_list_id": "elst_011CZkZEw1jJdr7oATSiWoB2"
        }
      }
    }'
  ```

  ```bash CLI
  ant beta:user-profiles create \
    --name "Example Co" \
    --beta platform-efs-attestation-2026-11-05 <<YAML
  policy_attestations:
    efs_edc_20261119:
      type: list
      eligibility_list_id: elst_011CZkZEw1jJdr7oATSiWoB2
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  profile = client.beta.user_profiles.create(
      name="Example Co",
      policy_attestations={
          "efs_edc_20261119": {
              "type": "list",
              "eligibility_list_id": "elst_011CZkZEw1jJdr7oATSiWoB2",
          },
      },
      betas=["platform-efs-attestation-2026-11-05"],
  )

  print(profile.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const profile = await client.beta.userProfiles.create({
    name: "Example Co",
    policy_attestations: {
      efs_edc_20261119: {
        type: "list",
        eligibility_list_id: "elst_011CZkZEw1jJdr7oATSiWoB2"
      }
    },
    betas: ["platform-efs-attestation-2026-11-05"]
  });

  console.log(profile.id);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.UserProfiles;

  AnthropicClient client = new();

  var profile = await client.Beta.UserProfiles.Create(
      new()
      {
          Name = "Example Co",
          PolicyAttestations = new Dictionary<string, BetaUserProfilePolicyAttestationParams?>
          {
              ["efs_edc_20261119"] = new BetaUserProfilePolicyAttestationListMatch(
                  "elst_011CZkZEw1jJdr7oATSiWoB2"
              ),
          },
          Betas = ["platform-efs-attestation-2026-11-05"],
      }
  );

  Console.WriteLine(profile.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  profile, err := client.Beta.UserProfiles.New(
  	context.Background(),
  	anthropic.BetaUserProfileNewParams{
  		Name: anthropic.String("Example Co"),
  		PolicyAttestations: map[string]anthropic.BetaUserProfilePolicyAttestationParamsUnion{
  			"efs_edc_20261119": anthropic.BetaUserProfilePolicyAttestationParamsOfList(
  				"elst_011CZkZEw1jJdr7oATSiWoB2",
  			),
  		},
  		Betas: []anthropic.AnthropicBeta{"platform-efs-attestation-2026-11-05"},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(profile.ID)
  ```

  ```java Java
  import com.anthropic.core.JsonValue;
  import com.anthropic.models.beta.userprofiles.UserProfileCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var attestations = UserProfileCreateParams.PolicyAttestations.builder()
          .putAdditionalProperty("efs_edc_20261119", JsonValue.from(Map.of(
              "type", "list",
              "eligibility_list_id", "elst_011CZkZEw1jJdr7oATSiWoB2")))
          .build();
      var params = UserProfileCreateParams.builder()
          .name("Example Co")
          .policyAttestations(attestations)
          .addBeta("platform-efs-attestation-2026-11-05")
          .build();
      var profile = client.beta().userProfiles().create(params);

      IO.println(profile.id());
  }
  ```

  ```php PHP
  use Anthropic\Beta\UserProfiles\BetaUserProfilePolicyAttestationListMatch;

  $client = new Client();

  $profile = $client->beta->userProfiles->create(
      name: 'Example Co',
      policyAttestations: [
          'efs_edc_20261119' => BetaUserProfilePolicyAttestationListMatch::with(
              eligibilityListID: 'elst_011CZkZEw1jJdr7oATSiWoB2',
          ),
      ],
      betas: ['platform-efs-attestation-2026-11-05'],
  );

  echo $profile->id, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  profile = client.beta.user_profiles.create(
    name: "Example Co",
    policy_attestations: {
      efs_edc_20261119: {
        type: :list,
        eligibility_list_id: "elst_011CZkZEw1jJdr7oATSiWoB2"
      }
    },
    betas: ["platform-efs-attestation-2026-11-05"]
  )

  puts profile.id
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::{
          AnthropicBeta,
          user_profiles::{BetaUserProfilePolicyAttestationParams, UserProfileCreateParams},
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let attestation = BetaUserProfilePolicyAttestationParams::list("elst_011CZkZEw1jJdr7oATSiWoB2");
      let params = UserProfileCreateParams::new()
          .name("Example Co")
          .policy_attestations([("efs_edc_20261119", attestation)])
          .add_beta(AnthropicBeta::PlatformEfsAttestation2026_11_05);
      let profile = client.beta().user_profiles().create(params).await?;

      println!("{}", profile.id);
      Ok(())
  }
  ```
</CodeGroup>

Simpan ID profil, yang diawali dengan `uprof_`, sebagai `PROFILE_ID`. Sebelum melanjutkan, [tunggu hingga Anthropic menyetujui profil tersebut](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-status). Ambil profil tersebut dan periksa bahwa `programs.efs.status` (csharp, go: `Programs.Efs.Status`) bernilai `active`:

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/user_profiles/$PROFILE_ID" \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21"
  ```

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

### Membuat proyek mereka

Buat proyek Bedrock khusus untuk pelanggan akhir ini saja:

```bash
aws bedrock create-project \
  --name example-co \
  --data-retention mode=aws_review \
  --region us-east-1
```

Simpan ID proyek (`PROJECT_ID`) dan ARN dari respons.

Jangan pernah menggunakan kembali proyek atau profil pengguna untuk pelanggan akhir lain.

### Menautkan proyek ke profil

Dapatkan token permohonan baru untuk proyek tersebut. Token ini berlaku sekitar satu jam.

```bash
aws bedrock start-trusted-access-program-project-application \
  --program-identifier anthropic-efs \
  --project-identifier "$PROJECT_ID" \
  --region us-east-1
```

Simpan `applicationToken` dari respons di variabel lingkungan `APPLICATION_TOKEN`.

Kemudian, tautkan proyek dan profil dengan kredensial milik Admin Organisasi. SDK tidak memiliki metode untuk endpoint ini, jadi kirimkan permintaan kustom. Masukkan ID profil di path, dan atur `workspace_arn` ke ARN proyek, persis seperti yang dikembalikan oleh AWS:

<CodeGroup exclude="shell:CLI">
  ```bash cURL
  curl "https://api.anthropic.com/v1/user_profiles/$PROFILE_ID/providers/aws/bedrock_workspaces" \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: user-profiles-bedrock-workspaces-2026-10-21" \
    -H "content-type: application/json" \
    -d @- <<JSON
  {
    "workspace_arn": "arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456",
    "application_token": "$APPLICATION_TOKEN"
  }
  JSON
  ```

  <CodeGroupItem language="CLI">
    `ant` CLI tidak memiliki perintah untuk permintaan ini. Gunakan cURL, yang berfungsi dengan masuk melalui CLI Anda.
  </CodeGroupItem>

  ```python Python
  client = anthropic.Anthropic()

  profile_id = "uprof_011CZkZCu8hGbp5mYRQgUmz9"

  link = client.post(
      f"/v1/user_profiles/{profile_id}/providers/aws/bedrock_workspaces",
      cast_to=object,
      body={
          "workspace_arn": "arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456",
          "application_token": os.environ["APPLICATION_TOKEN"],
      },
      options={
          "headers": {"anthropic-beta": "user-profiles-bedrock-workspaces-2026-10-21"},
      },
  )

  print(link)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const profileId = "uprof_011CZkZCu8hGbp5mYRQgUmz9";

  const response = await client.post(
    `/v1/user_profiles/${profileId}/providers/aws/bedrock_workspaces`,
    {
      headers: { "anthropic-beta": "user-profiles-bedrock-workspaces-2026-10-21" },
      body: {
        workspace_arn: "arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456",
        application_token: process.env.APPLICATION_TOKEN
      }
    }
  );

  console.log(response);
  ```

  ```csharp C#
  using System.Text;
  using System.Text.Json.Nodes;

  var profileId = "uprof_011CZkZCu8hGbp5mYRQgUmz9";
  // Atur ANTHROPIC_AUTH_TOKEN ke output dari `ant auth print-credentials --access-token`
  var authToken = Environment.GetEnvironmentVariable("ANTHROPIC_AUTH_TOKEN");

  using HttpClient http = new();
  http.DefaultRequestHeaders.Authorization = new("Bearer", authToken);
  http.DefaultRequestHeaders.Add("anthropic-version", "2026-10-21");
  http.DefaultRequestHeaders.Add("anthropic-beta", "user-profiles-bedrock-workspaces-2026-10-21");

  JsonObject body = new()
  {
      ["workspace_arn"] = "arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456",
      ["application_token"] = Environment.GetEnvironmentVariable("APPLICATION_TOKEN"),
  };

  using var response = await http.PostAsync(
      $"https://api.anthropic.com/v1/user_profiles/{profileId}/providers/aws/bedrock_workspaces",
      new StringContent(body.ToJsonString(), Encoding.UTF8, "application/json")
  );

  Console.WriteLine(await response.Content.ReadAsStringAsync());
  ```

  ```go Go
  client := anthropic.NewClient()

  var response []byte
  err := client.Post(
  	context.Background(),
  	"/v1/user_profiles/uprof_011CZkZCu8hGbp5mYRQgUmz9/providers/aws/bedrock_workspaces",
  	map[string]string{
  		"workspace_arn":     "arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456",
  		"application_token": os.Getenv("APPLICATION_TOKEN"),
  	},
  	&response,
  	option.WithHeader("anthropic-beta", "user-profiles-bedrock-workspaces-2026-10-21"),
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(string(response))
  ```

  ```java Java
  import com.anthropic.core.http.HttpMethod;
  import com.anthropic.core.http.HttpRequest;
  import com.anthropic.core.http.HttpRequestBody;

  void main() throws IOException {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();
      var options = client.options();

      var request = HttpRequest.builder()
          .method(HttpMethod.POST)
          .baseUrl(options.baseUrl())
          .addPathSegments("v1", "user_profiles", "uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .addPathSegments("providers", "aws", "bedrock_workspaces")
          .headers(options.headers())
          .putHeader("anthropic-version", "2026-10-21")
          .putHeader("anthropic-beta", "user-profiles-bedrock-workspaces-2026-10-21")
          .body(HttpRequestBody.ofJson(Map.of(
              "workspace_arn", "arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456",
              "application_token", System.getenv("APPLICATION_TOKEN"))))
          .build();

      try (var response = options.httpClient().execute(request)) {
          IO.println(new String(response.body().readAllBytes()));
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $response = $client->request(
      method: 'post',
      path: '/v1/user_profiles/uprof_011CZkZCu8hGbp5mYRQgUmz9/providers/aws/bedrock_workspaces',
      headers: ['anthropic-beta' => 'user-profiles-bedrock-workspaces-2026-10-21'],
      body: [
          'workspace_arn' => 'arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456',
          'application_token' => getenv('APPLICATION_TOKEN'),
      ],
  );

  echo $response->getBody(), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new
  profile_id = "uprof_011CZkZCu8hGbp5mYRQgUmz9"

  response = client.request(
    method: :post,
    path: "/v1/user_profiles/#{profile_id}/providers/aws/bedrock_workspaces",
    headers: { "anthropic-beta" => "user-profiles-bedrock-workspaces-2026-10-21" },
    body: {
      workspace_arn: "arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456",
      application_token: ENV.fetch("APPLICATION_TOKEN")
    }
  )

  puts response
  ```

  ```rust Rust
  use anthropic::Client;
  use serde_json::{Value, json};

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let profile_id = "uprof_011CZkZCu8hGbp5mYRQgUmz9";
      let token = std::env::var("APPLICATION_TOKEN").expect("APPLICATION_TOKEN must be set");

      let path = format!("/v1/user_profiles/{profile_id}/providers/aws/bedrock_workspaces");
      let beta = "user-profiles-bedrock-workspaces-2026-10-21";
      let response: Value = client
          .post(path)
          .header("anthropic-beta", beta)
          .json_body(&json!({
              "workspace_arn": "arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456",
              "application_token": token,
          }))
          .await?;

      println!("{response:#}");
      Ok(())
  }
  ```
</CodeGroup>

Respons yang berhasil memiliki ID yang diawali dengan `bewo_`.

### Menyimpan bucket dan kunci pada proyek

Simpan keduanya pada setiap proyek, bukan pada akun Anda. Gunakan ARN kunci, ARN bucket, dan ID akun yang memiliki bucket:

```bash
aws bedrock put-project-data-retention-storage \
  --project-identifier "$PROJECT_ID" \
  --model-provider anthropic \
  --storage-destination customer_managed \
  --storage-configuration "kmsKeyArn=arn:aws:kms:us-east-1:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab,s3BucketArn=arn:aws:s3:::amzn-s3-demo-bucket,s3BucketOwner=111122223333" \
  --region us-east-1
```

Jika AWS mengembalikan `ConflictException`, persetujuan Anthropic belum sampai ke AWS. Coba lagi dalam beberapa menit.

### Mengaktifkan EFS untuk proyek

Daftarkan proyek dalam EFS:

```bash
aws bedrock put-trusted-access-program-project-enrollment \
  --program-identifier anthropic-efs \
  --project-identifier "$PROJECT_ID" \
  --opt-in enabled \
  --region us-east-1
```

## 4. Mengirim permintaan

Kirim setiap permintaan EFS ke endpoint `bedrock-runtime` di Region proyek, dan sebutkan baik proyek maupun profil pengguna yang tertaut dengannya. Jika profil tidak ada atau berbeda, permintaan gagal dengan error 400. Permintaan yang tidak menyebutkan proyek dapat dilayani tanpa EFS dan tanpa error.

Dengan Anthropic SDK, [instal versi terbaru beserta paket Bedrock-nya](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#install-an-sdk). Klien `bedrock-runtime`-nya memanggil `InvokeModel`, jadi kirimkan ID proyek di header `X-Amzn-Bedrock-ProjectIdentifier`. Argumen ID workspace pada SDK tidak menyebutkan proyek.

<CodeGroup exclude="shell:CLI">
  ```bash cURL
  curl https://bedrock-runtime.us-east-1.amazonaws.com/anthropic/v1/messages \
    --aws-sigv4 "aws:amz:us-east-1:bedrock" \
    -u "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
    -H "content-type: application/json" \
    -H "anthropic-version: 2023-06-01" \
    -H "anthropic-workspace-id: proj_abc123def456" \
    -d '{
      "model": "us.anthropic.claude-fable-5-2",
      "max_tokens": 128,
      "messages": [{"role": "user", "content": "Hello"}],
      "user_profile_id": "uprof_011CZkZCu8hGbp5mYRQgUmz9"
    }'
  ```

  <CodeGroupItem language="CLI">
    `ant` CLI tidak dapat menyebutkan proyek Bedrock pada permintaan ini. Gunakan cURL atau SDK.
  </CodeGroupItem>

  ```python Python
  from anthropic import AnthropicBedrock

  client = AnthropicBedrock(aws_region="us-east-1")

  message = client.messages.create(
      model="us.anthropic.claude-fable-5-2",
      max_tokens=128,
      messages=[{"role": "user", "content": "Hello"}],
      user_profile_id="uprof_011CZkZCu8hGbp5mYRQgUmz9",
      extra_headers={"X-Amzn-Bedrock-ProjectIdentifier": "proj_abc123def456"},
  )

  print(message.content)
  ```

  ```typescript TypeScript
  import { AnthropicBedrock } from "@anthropic-ai/bedrock-sdk";

  const client = new AnthropicBedrock({ awsRegion: "us-east-1" });

  const message = await client.messages.create(
    {
      model: "us.anthropic.claude-fable-5-2",
      max_tokens: 128,
      messages: [{ role: "user", content: "Hello" }],
      user_profile_id: "uprof_011CZkZCu8hGbp5mYRQgUmz9"
    },
    { headers: { "X-Amzn-Bedrock-ProjectIdentifier": "proj_abc123def456" } }
  );

  console.log(message);
  ```

  ```csharp C#
  using Anthropic.Bedrock;
  using Anthropic.Models.Messages;

  // Atur AWS_REGION ke us-east-1
  AnthropicBedrockClient client = new(
      await AnthropicBedrockCredentialsHelper.FromEnv()
          ?? throw new InvalidOperationException("AWS credentials not configured.")
  );

  var message = await client
      .WithOptions(options =>
          options with
          {
              ExtraHeaders = new Dictionary<string, string>
              {
                  ["X-Amzn-Bedrock-ProjectIdentifier"] = "proj_abc123def456",
              },
          }
      )
      .Messages.Create(
          new()
          {
              Model = "us.anthropic.claude-fable-5-2",
              MaxTokens = 128,
              Messages = [new UserMessageParam { Content = "Hello" }],
              UserProfileID = "uprof_011CZkZCu8hGbp5mYRQgUmz9",
          }
      );

  Console.WriteLine(message);
  ```

  ```go Go
  import (
  	"context"
  	"fmt"
  	"log"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  	"github.com/anthropics/anthropic-sdk-go/v2/bedrock"
  	"github.com/anthropics/anthropic-sdk-go/v2/option"
  	"github.com/aws/aws-sdk-go-v2/config"
  )

  func main() {
  	ctx := context.Background()
  	client := anthropic.NewClient(
  		bedrock.WithLoadDefaultConfig(ctx, config.WithRegion("us-east-1")),
  	)

  	message, err := client.Messages.New(
  		ctx,
  		anthropic.MessageNewParams{
  			Model:     "us.anthropic.claude-fable-5-2",
  			MaxTokens: 128,
  			Messages: []anthropic.MessageParam{
  				anthropic.NewUserMessage(anthropic.NewTextBlock("Hello")),
  			},
  			UserProfileID: anthropic.String("uprof_011CZkZCu8hGbp5mYRQgUmz9"),
  		},
  		option.WithHeader("X-Amzn-Bedrock-ProjectIdentifier", "proj_abc123def456"),
  	)
  	if err != nil {
  		log.Fatal(err)
  	}

  	fmt.Println(message.RawJSON())
  }
  ```

  ```java Java
  import com.anthropic.bedrock.backends.BedrockBackend;
  import com.anthropic.models.messages.MessageCreateParams;
  import software.amazon.awssdk.auth.credentials.DefaultCredentialsProvider;
  import software.amazon.awssdk.regions.Region;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .backend(BedrockBackend.builder()
              .awsCredentialsProvider(DefaultCredentialsProvider.builder().build())
              .region(Region.US_EAST_1)
              .build())
          .build();

      var params = MessageCreateParams.builder()
          .model("us.anthropic.claude-fable-5-2")
          .maxTokens(128L)
          .addUserMessage("Hello")
          .userProfileId("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .putAdditionalHeader("X-Amzn-Bedrock-ProjectIdentifier", "proj_abc123def456")
          .build();
      var message = client.messages().create(params);

      IO.println(message.content());
  }
  ```

  ```php PHP
  use Anthropic\Bedrock\Client as BedrockClient;

  $client = BedrockClient::fromEnvironment(region: 'us-east-1');

  $message = $client->messages->create(
      maxTokens: 128,
      messages: [['role' => 'user', 'content' => 'Hello']],
      model: 'us.anthropic.claude-fable-5-2',
      userProfileID: 'uprof_011CZkZCu8hGbp5mYRQgUmz9',
      requestOptions: [
          'extraHeaders' => [
              'X-Amzn-Bedrock-ProjectIdentifier' => 'proj_abc123def456',
          ],
      ],
  );

  echo json_encode($message, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  # Memerlukan gem aws-sdk-bedrockruntime
  client = Anthropic::BedrockClient.new(aws_region: "us-east-1")

  message = client.messages.create(
    model: "us.anthropic.claude-fable-5-2",
    max_tokens: 128,
    messages: [{ role: "user", content: "Hello" }],
    user_profile_id: "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    request_options: {
      extra_headers: { "X-Amzn-Bedrock-ProjectIdentifier" => "proj_abc123def456" }
    }
  )

  puts message
  ```

  ```rust Rust
  // cargo add anthropic --features bedrock
  use anthropic::{
      platforms::bedrock,
      types::messages::{MessageCreateParams, MessageParam},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = bedrock::ClientBuilder::from_env()
          .region("us-east-1")
          .build()?;

      let model = "us.anthropic.claude-fable-5-2";
      let params = MessageCreateParams::builder()
          .model(model)
          .max_tokens(128)
          .messages([MessageParam::user("Hello")])
          .user_profile_id("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .build();
      let message = client
          .messages()
          .create(params)
          .header("X-Amzn-Bedrock-ProjectIdentifier", "proj_abc123def456")
          .await?;

      println!("{}", message.text());
      Ok(())
  }
  ```
</CodeGroup>

Setiap API, termasuk versi streaming-nya, menerima kedua ID tersebut dengan caranya sendiri:

| API | ID proyek | `user_profile_id` |
| ----- | ----- | ----- |
| Messages | Header `anthropic-workspace-id` | Body |
| `InvokeModel` | Header `X-Amzn-Bedrock-ProjectIdentifier` | Body |
| `Converse` | `projectIdentifier` di body | `additionalModelRequestFields` |

Di AWS SDK, teruskan ID proyek sebagai `projectIdentifier`. Permintaan yang menyebutkan proyek pelanggan akhir tidak dapat menggunakan profil inferensi aplikasi.

## Meninjau Safety Cases

Ketika tinjauan otomatis menemukan kemungkinan penyalahgunaan, file Safety Case muncul di bucket di bawah `review-cases/`. File tersebut mencantumkan transkrip yang ditandai. Siapa pun yang memegang bucket harus:

1. Membaca transkrip dan [menyelidiki Safety Case](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases#investigate).
2. Dalam waktu 7 hari kalender sejak Safety Case tiba, menyimpan respons sebagai `review-responses/CASE_ID.json`, dengan ID Safety Case sebagai `CASE_ID`. Gunakan hanya field berikut, karena respons dengan field lain akan dibuang.

```json
{
  "schema_version": 1,
  "case_id": "<id from the Case file>",
  "submitted_at": "2026-12-17T19:12:40Z",
  "determination": "no_violation",
  "policy_categories": [],
  "verdicts": []
}
```

Untuk pelanggaran, atur `determination` ke `violation` dan salin hingga empat `policy_categories` yang Anda konfirmasi dari Safety Case tersebut. Jika tidak ada yang sesuai, gunakan kategori `other`.

Jika Safety Cases milik pelanggan akhir tidak dijawab dan Anthropic tidak dapat menghubungi Anda, pelanggan akhir tersebut mungkin kehilangan akses ke [model yang dicakup oleh EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#availability). Untuk meminta akses kembali, hubungi tim akun Anthropic Anda.

## Menjaga akses tetap berfungsi

[Lacak status persetujuan setiap pelanggan akhir](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#respond-to-status-changes), dan [gunakan daftar kelayakan terbaru](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#check-for-new-versions) untuk pelanggan akhir baru.

Jika kunci atau bucket menjadi tidak tersedia, pulihkan akses dalam waktu 24 jam. Setelah itu, pelanggan akhir yang menggunakan bucket dan kunci tersebut dapat kehilangan akses ke [model yang dicakup oleh EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#availability).

## Menonaktifkan EFS untuk pelanggan akhir

Tanpa EFS, Amazon menyimpan dan meninjau permintaan pelanggan akhir yang dipertahankan. Ketika pelanggan akhir keluar dari EFS atau kehilangan persetujuan, lakukan hal berikut:

1. [Kirim permintaan mereka tanpa proyek](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#without-efs).
2. Ulangi [Mengaktifkan EFS untuk proyek](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#turn-on-efs) dengan `--opt-in disabled`.

Setelah itu, permintaan yang masih menyebutkan proyek dapat gagal dengan error 400.

## Jenis pelanggan akhir lainnya

Beberapa pelanggan akhir memerlukan perubahan pada profil pengguna mereka:

| Pelanggan akhir | Yang harus dilakukan |
| ----- | ----- |
| Memiliki profil pengguna dan mempertahankannya | [Tandai profil tersebut sebagai memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible) alih-alih membuat profil baru. |
| Memerlukan profil pengguna yang berbeda | Profil seharusnya tidak berubah, tetapi jika Anda perlu mengubahnya, jangan mengubahnya lebih dari sekali dalam periode 30 hari mana pun.<br />Proyek yang ditautkan tidak dapat dipindahkan ke profil lain, jadi ulangi [Melakukan onboarding pelanggan akhir](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#onboard) dengan profil baru dan proyek baru. |
| Membeli akses API dari Anda | [Atur jenis akses profil](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#decide-who-gets-a-profile) ke `passthrough`. |
| Menyediakan Claude kepada pelanggan mereka sendiri | [Gunakan dua profil pengguna](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-who-serve-claude), karena hanya penggunaan internal mereka yang mendapatkan EFS. |

### Jika pelanggan akhir tidak menggunakan EFS

Pelanggan akhir tanpa EFS tidak memerlukan proyek. [Buat profil pengguna mereka](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#send-the-create-request) tanpa pernyataan, dan kirimkan hanya [ID profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#amazon-bedrock-models) mereka. Jika permintaan mereka dipertahankan, Amazon menyimpan dan meninjaunya.

Untuk menyediakan model Claude Fable atau Claude Opus 5.6 kepada mereka, atur mode retensi akun Anda di setiap Region yang Anda gunakan:

```bash
aws bedrock put-account-data-retention --mode aws_review --region us-east-1
```

## Apa yang berbeda di Amazon Bedrock

Halaman EFS yang ditautkan dari halaman ini menjelaskan Claude Platform. Bacalah dengan perubahan berikut:

| Bagian halaman yang menjelaskan | Di Amazon Bedrock |
| ----- | ----- |
| Workspace dengan EFS aktif | Gunakan proyek pelanggan akhir. |
| Workspace tanpa EFS | [Kirim permintaan tanpa proyek](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#without-efs). |
| Menyiapkan penyimpanan | [Siapkan melalui AWS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#bucket-and-key). |
| Mendapatkan Safety Cases | Safety Cases datang [hanya sebagai file](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#review-safety-cases). |
| Peringatan untuk Safety Cases baru | Gunakan [notifikasi event S3](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#create-bucket-and-key). |

## Selengkapnya tentang EFS untuk pelanggan Anda

<CardGroup cols={1}>
  <Card title="Menawarkan EFS kepada pelanggan Anda" icon="shield" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms">
    Cara kerjanya, dan jalur mana yang sesuai.
  </Card>
</CardGroup>
