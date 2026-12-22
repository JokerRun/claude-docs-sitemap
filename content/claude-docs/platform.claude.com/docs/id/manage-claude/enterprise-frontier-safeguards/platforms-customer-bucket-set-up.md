---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 05776f36e21f7c4de3c7dda28430374129938a3d2c1c9c85070427c9983d7da2
---

---
title: Menyiapkan bucket dan kunci yang dipegang pelanggan
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up
description: Hubungkan bucket dan kunci yang dipegang pelanggan Anda, dan tautkan workspace dengan Enterprise Frontier Safeguards ke pelanggan tersebut.
---

Ketika pelanggan memegang bucket mereka sendiri dengan [Enterprise Frontier Safeguards (EFS)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms), Anda mendaftarkan bucket <Where bucket="s3" label="Amazon S3">Amazon S3</Where> <Where bucket="gcs" label="Google Cloud Storage">Google Cloud Storage</Where> mereka, dan mereka membuat bucket tersebut beserta kuncinya, jika ada. Kemudian, Anda menautkan workspace ke pelanggan tersebut.

## Prasyarat

Anda memerlukan:

* **Platform:** Claude Platform. Untuk platform lain, mulailah dari [ketersediaan EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#availability).
* **Profil pengguna yang disetujui:** Anda telah [melakukan onboarding pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard), dan Anthropic telah menyetujui profil pengguna mereka.
* **Akses:** Anda telah [memeriksa akses organisasi Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#anthropic-setup) ke EFS dan, jika Anda mendaftarkan kunci pelanggan, ke kunci yang dikelola pelanggan.
* **Peran:** Admin Organisasi.
* **Detail bucket:** Dari pelanggan Anda, nama bucket baru, region-nya, serta <Where bucket="s3" label="Amazon S3">ID akun AWS</Where> <Where bucket="gcs" label="Google Cloud Storage">nomor proyek dan ID proyek Google Cloud</Where> mereka.

<Where bucket="s3" label="Amazon S3">

Sebelum pelanggan Anda memilih region, kirimkan kepada mereka [region AWS yang didukung](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude#create-the-bucket) dan pemeriksaan untuk [kebijakan organisasi AWS yang memblokir Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude#if-an-aws-organization-policy-blocks-anthropic).

</Where>

<Where bucket="gcs" label="Google Cloud Storage">

Sebelum pelanggan Anda memilih region, kirimkan kepada mereka [region Cloud Storage yang didukung](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs#supported-regions) dan [kebijakan organisasi yang perlu diperiksa](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs#check-your-policies).

</Where>

<Where method="api" label="Admin API">

Panggilan yang digunakan adalah panggilan dalam [langkah Admin API untuk penyimpanan milik pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api), dengan pengaturan di halaman ini. Gunakan kredensial dari <Where bucket="s3" label="Amazon S3">[Autentikasi permintaan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-authenticate)</Where> <Where bucket="gcs" label="Google Cloud Storage">[Autentikasi permintaan Cloud Storage Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs\&method=api#gcs-api-authenticate)</Where>, bukan kredensial untuk [panggilan onboarding](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#credentials). Kunci Admin API Console dapat mendaftarkan bucket, tetapi tidak dapat melampirkan penyimpanan atau membuat workspace dengan penyimpanan terlampir.

</Where>

## 1. Hubungkan bucket pelanggan

<Warning>
  Tetapkan profil pengguna pelanggan saat Anda menghubungkan bucket. Anda tidak dapat menambahkannya nanti, dan tanpa profil tersebut, data pelanggan lain dapat berakhir di bucket ini.
</Warning>

Sebelum Anda menghubungkan bucket, baca [apa yang dapat dilihat pelanggan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket#what-your-customer-can-see). Selama masa beta, bicarakan dengan tim akun Anthropic Anda sebelum Anda melampirkan bucket pelanggan atau mendaftarkan kunci mereka. Pelampiran ini dapat memengaruhi apakah Transkrip dan Safety Cases tiba di bucket organisasi Anda, termasuk bucket Anda sendiri.

<Where method="console" label="Claude Console">

Dengan **Organisasi** dipilih di bagian atas halaman [Retensi data](https://platform.claude.com/data-controls/retention) di Claude Console, ikuti **Hubungkan penyimpanan** di bawah **Tujuan penyimpanan**. Untuk bucket pelanggan, kotak dialog memerlukan dua hal lagi:

* Pilih **Gunakan tujuan penyimpanan ini secara eksklusif untuk salah satu pelanggan Anda** dan profil pengguna mereka. Jika kotak centang tidak muncul, batalkan dan [daftarkan bucket dengan Admin API](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#api-register).
* Pada <Where bucket="s3" label="Amazon S3">**Buat di AWS**</Where> <Where bucket="gcs" label="Google Cloud Storage">**Buat di Google Cloud**</Where>, berikan kepada pelanggan Anda apa yang ditampilkan pada langkah tersebut.

</Where>

<Where method="api" label="Admin API">

Panggil `POST /v1/organizations/external_storage` dan tetapkan `user_profile_id` (java: `userProfileId`; php: `userProfileID`; csharp, go: `UserProfileID`) ke ID profil pengguna pelanggan. <Where bucket="gcs" label="Google Cloud Storage">Kirim permintaan contoh ini, tetapi ganti `provider_config` (java, php: `providerConfig`; csharp, go: `ProviderConfig`)-nya dengan yang `gcp` dari [Daftarkan bucket Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs\&method=api#gcs-api-register).</Where>

<CodeGroup>
  <CodeGroupItem>
    Permintaan ini mengirimkan kunci Admin API Console dari `$ANTHROPIC_ADMIN_KEY`.

    ```bash cURL
    curl https://api.anthropic.com/v1/organizations/external_storage \
      -H "x-api-key: $ANTHROPIC_ADMIN_KEY" \
      -H "anthropic-version: 2026-10-21" \
      -H "anthropic-beta: efs-2026-10-01" \
      -H "content-type: application/json" \
      -d '{
        "display_name": "Example Co retention",
        "user_profile_id": "uprof_011CZkZCu8hGbp5mYRQgUmz9",
        "provider_config": {
          "type": "aws",
          "account_id": "444455556666",
          "bucket_name": "exampleco-claude-retention",
          "region": "us-east-1"
        }
      }'
    ```
  </CodeGroupItem>

  ```bash CLI
  ant beta:organization:external-storage create \
    --display-name "Example Co retention" \
    --user-profile-id uprof_011CZkZCu8hGbp5mYRQgUmz9 \
    --provider-config '{type: aws, account_id: "444455556666", bucket_name: exampleco-claude-retention, region: us-east-1}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  storage = client.beta.organization.external_storage.create(
      display_name="Example Co retention",
      user_profile_id="uprof_011CZkZCu8hGbp5mYRQgUmz9",
      provider_config={
          "type": "aws",
          "account_id": "444455556666",
          "bucket_name": "exampleco-claude-retention",
          "region": "us-east-1",
      },
  )

  print(f"id: {storage.id}")
  print(f"status: {storage.status.type}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const storage = await client.beta.organization.externalStorage.create({
    display_name: "Example Co retention",
    user_profile_id: "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    provider_config: {
      type: "aws",
      account_id: "444455556666",
      bucket_name: "exampleco-claude-retention",
      region: "us-east-1"
    }
  });

  console.log(`id: ${storage.id}`);
  console.log(`status: ${storage.status.type}`);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ExternalStorage;

  AnthropicClient client = new();

  var storage = await client.Beta.Organization.ExternalStorage.Create(new()
  {
      DisplayName = "Example Co retention",
      UserProfileID = "uprof_011CZkZCu8hGbp5mYRQgUmz9",
      ProviderConfig = new BetaAwsExternalStorageConfigParam
      {
          AccountID = "444455556666",
          BucketName = "exampleco-claude-retention",
          Region = "us-east-1",
      },
  });

  Console.WriteLine($"id: {storage.ID}");
  Console.WriteLine($"status: {storage.Status.Type.Raw()}");
  ```

  ```go Go
  client := anthropic.NewClient()

  storage, err := client.Beta.Organization.ExternalStorage.New(
  	context.Background(),
  	anthropic.BetaOrganizationExternalStorageNewParams{
  		DisplayName:   anthropic.String("Example Co retention"),
  		UserProfileID: anthropic.String("uprof_011CZkZCu8hGbp5mYRQgUmz9"),
  		ProviderConfig: anthropic.BetaOrganizationExternalStorageNewParamsProviderConfigUnion{
  			OfAWS: &anthropic.BetaAWSExternalStorageConfigParam{
  				AccountID:  "444455556666",
  				BucketName: "exampleco-claude-retention",
  				Region:     "us-east-1",
  			},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", storage.ID)
  fmt.Printf("status: %s\n", storage.Status.Type)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.externalstorage.BetaAwsExternalStorageConfigParam;
  import com.anthropic.models.beta.organization.externalstorage.ExternalStorageCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = ExternalStorageCreateParams.builder()
          .displayName("Example Co retention")
          .userProfileId("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .providerConfig(BetaAwsExternalStorageConfigParam.builder()
              .accountId("444455556666")
              .bucketName("exampleco-claude-retention")
              .region("us-east-1")
              .build())
          .build();
      var storage = client.beta().organization().externalStorage().create(params);

      IO.println("id: " + storage.id());
      IO.println("status: " + storage.status().type());
  }
  ```

  ```php PHP
  $client = new Client();

  $storage = $client->beta->organization->externalStorage->create(
      displayName: 'Example Co retention',
      userProfileID: 'uprof_011CZkZCu8hGbp5mYRQgUmz9',
      providerConfig: [
          'type' => 'aws',
          'accountID' => '444455556666',
          'bucketName' => 'exampleco-claude-retention',
          'region' => 'us-east-1',
      ],
  );

  echo "id: {$storage->id}\n";
  echo "status: {$storage->status->type}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  storage = client.beta.organization.external_storage.create(
    display_name: "Example Co retention",
    user_profile_id: "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    provider_config: {
      type: :aws,
      account_id: "444455556666",
      bucket_name: "exampleco-claude-retention",
      region: "us-east-1"
    }
  )

  puts "id: #{storage.id}"
  puts "status: #{storage.status.type}"
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  use anthropic::{
      Client,
      types::beta::organization::external_storage::{
          BetaAwsExternalStorageConfigParam, ExternalStorageCreateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let provider_config = BetaAwsExternalStorageConfigParam::builder()
          .account_id("444455556666")
          .bucket_name("exampleco-claude-retention")
          .region("us-east-1")
          .build();
      let params = ExternalStorageCreateParams::new(provider_config)
          .display_name("Example Co retention")
          .user_profile_id("uprof_011CZkZCu8hGbp5mYRQgUmz9");
      let external_storage = client.beta().organization().external_storage();
      let storage = external_storage.create(params).await?;

      println!("id: {}", storage.id);
      println!("status: {}", storage.status.kind());
      Ok(())
  }
  ```
</CodeGroup>

Kemudian, <Where bucket="s3" label="Amazon S3">[dapatkan file penyiapan dan perintahnya](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#get-the-setup-file)</Where> <Where bucket="gcs" label="Google Cloud Storage">[dapatkan file Terraform dan perintahnya](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs\&method=api#gcs-api-get-the-setup-file)</Where> dari Claude Console untuk dijalankan oleh pelanggan Anda.

</Where>

<Where bucket="gcs" label="Google Cloud Storage">

Berikan kepada pelanggan Anda [langkah penyiapan Cloud Storage](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs), file Terraform, dan dua perintah `terraform` dari Console, yang memuat ID profil pengguna mereka. Beri tahu mereka dua hal:

* Mereka hanya melakukan langkah Google Cloud, dengan file dan perintah yang Anda berikan. Bagian lain dari halaman tersebut adalah tugas Anda, dan mereka menyampaikan kegagalan kepada Anda.
* Folder mereka berada di bawah `<organization ID>/<user profile ID>/`, bukan `<organization ID>/` seperti yang ditunjukkan halaman EFS lainnya. Ini mencakup akses yang mereka berikan kepada peninjau, `safeguards-data/slab/`, dan `review-responses/`, tempat Anthropic membaca tanggapan mereka terhadap Safety Cases.

</Where>

<Where method="console" label="Claude Console">

<Where bucket="s3" label="Amazon S3">Untuk meninjau file terlebih dahulu, baca [file penyiapan Amazon S3](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files#review-only). </Where>Setelah pelanggan Anda mengonfirmasi bahwa mereka telah menjalankan penyiapan,<Where bucket="gcs" label="Google Cloud Storage"> tunggu 10 menit hingga pemberian akses berlaku, lalu</Where> klik **Uji penyiapan**. Jika Anda telah menutup kotak dialog, klik **Selesaikan penyiapan** di samping bucket terlebih dahulu. Anda tidak dapat memilih bucket untuk workspace hingga pengujian berhasil.

</Where>

<Where method="api" label="Admin API">

<Where bucket="s3" label="Amazon S3">Untuk meninjau file terlebih dahulu, baca [file penyiapan Amazon S3](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files#review-only). </Where>Setelah pelanggan Anda mengonfirmasi bahwa mereka telah menjalankan penyiapan,<Where bucket="gcs" label="Google Cloud Storage"> tunggu 10 menit hingga pemberian akses berlaku, lalu</Where> <Where bucket="s3" label="Amazon S3">[aktifkan bucket](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-activate)</Where> <Where bucket="gcs" label="Google Cloud Storage">[aktifkan bucket pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs\&method=api#gcs-api-activate)</Where> seperti yang Anda lakukan untuk bucket Anda sendiri.

</Where>

## 2. Opsional: Kirim instruksi penyiapan kunci

Kunci pelanggan [terpisah dari kunci bucket](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-managed-keys#if-you-use-your-own-bucket) dan hanya melindungi data yang ditulis setelah [kunci mulai berlaku](https://platform.claude.com/docs/id/manage-claude/cmek-how-it-works#when-your-key-takes-effect).

Salin atau unduh `customer-key-setup.md`:

<File filename="customer-key-setup.md" size="sm">
  ````markdown
  # Set up your own encryption key for Claude

  Create a key in your own cloud account, and send its details to the company that
  gave you these instructions. That company registers the key with Anthropic, and
  Anthropic uses it to encrypt certain data at rest. To learn what the key
  protects and what happens if you disable or delete it, see this page:
  https://platform.claude.com/docs/en/manage-claude/cmek

  Use these two IDs, which tie the key to your account with that company:

  - Organization ID: <ORGANIZATION_UUID>
  - User profile ID: <USER_PROFILE_ID>

  Create a new key with the guide for your cloud. Skip the parts headed "In
  Claude" and anything about the Claude Console, because that company handles
  those. Wherever the guide asks for your Anthropic organization ID, use the
  organization ID above, even if your company has its own. If the guide says to
  contact Anthropic, contact that company.

  ## AWS KMS

  1. Follow this guide, with two changes:
     https://platform.claude.com/docs/en/manage-claude/cmek-aws-kms
     - Don't limit the key to specific workspaces.
     - In the key policy, replace the `StringEquals` block with this one:

       ```json
       "StringEquals": {
         "kms:EncryptionContext:anthropic:org_uuid": ["<ORGANIZATION_UUID>"],
         "kms:EncryptionContext:anthropic:user_profile_id": ["<USER_PROFILE_ID>"]
       }
       ```

  2. Send back the key's ARN.

  ## Google Cloud KMS

  1. Follow this guide:
     https://platform.claude.com/docs/en/manage-claude/cmek-google-cloud-kms
     Where the guide adds the organization label, also add the label
     `anthropic-efs-user-profile`, set to the user profile ID in lowercase.
  2. Send back the key's full resource name.

  ## Azure Key Vault

  1. Follow this guide:
     https://platform.claude.com/docs/en/manage-claude/cmek-azure-key-vault
     Where the guide adds the organization tag, also add the tag
     `anthropic-efs-user-profile`, set to the user profile ID with its capitals
     kept.
  2. Send back the vault URI, key name, and tenant ID.
  ````
</File>

Edit file tersebut di tiga tempat sebelum Anda mengirimkannya kepada pelanggan Anda:

* Ganti setiap `<ORGANIZATION_UUID>` dengan ID organisasi yang membawa lalu lintas pelanggan Anda, bukan [organisasi internal](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization) Anda. ID ini adalah UUID di halaman [pengaturan organisasi](https://platform.claude.com/settings/organization), tanpa awalan `org_`.
* Ganti setiap `<USER_PROFILE_ID>` dengan ID profil pengguna pelanggan.
* Tambahkan ke mana detailnya harus dikirim.

## 3. Opsional: Periksa dan tambahkan kunci pelanggan

<Where method="api" label="Admin API">

<Warning>
  Hanya terima huruf, angka, `:`, `/`, `.`, `-`, dan `_` dalam nilai kunci yang dikirim kembali oleh pelanggan. CLI `ant` memperlakukan nilai seperti `@.env` sebagai nama file dan mengirimkan isi file tersebut.
</Warning>

</Where>

Anthropic tidak memeriksa siapa pemilik kunci, dan siapa pun pemiliknya mengendalikan enkripsi data pelanggan Anda. Pertama, pastikan bahwa akun AWS, proyek Google Cloud, atau tenant Azure dalam nilai yang dikirim kembali oleh pelanggan Anda adalah milik mereka. Gunakan catatan Anda sendiri atau kontak yang sudah Anda percayai.

<Where method="console" label="Claude Console">

Ikuti **Tambahkan kunci** di bawah **Kunci enkripsi** pada halaman [Retensi data](https://platform.claude.com/data-controls/retention), dan pilih **Gunakan kunci ini khusus untuk salah satu pelanggan Anda**. Jika kotak centang tersebut tidak muncul, tutup kotak dialog dan [tambahkan kunci dengan Admin API](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#api-key).

</Where>

<Where method="api" label="Admin API">

[Buat dan validasi external key](https://platform.claude.com/docs/id/manage-claude/cmek-admin-api#create-validate-attach), dan tetapkan juga `user_profile_id` (java: `userProfileId`; php: `userProfileID`; csharp, go: `UserProfileID`). Berhenti sebelum langkah pelampiran.

</Where>

## 4. Buat workspace yang ditautkan

Sebelum Anda membuat workspace, baca [apa yang diubah EFS dan aturan yang melarang informasi kesehatan yang dilindungi](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#set-up-key-and-bucket). Salah satu perubahannya adalah [Access Transparency](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#when-it-turns-on) diaktifkan secara permanen untuk workspace tersebut. Ingat tiga hal lagi:

* Anda tidak dapat mengubah atau menghapus pelanggan workspace tersebut. Jangan pernah menggunakan kembali workspace dan profil penggunanya untuk pelanggan lain, atau data keselamatan pelanggan baru akan masuk ke bucket dan kunci pelanggan yang pertama.
* Bucket <Where bucket="s3" label="Amazon S3">[terikat ke organisasi Anthropic Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude#before-you-begin)</Where> <Where bucket="gcs" label="Google Cloud Storage">[terikat ke organisasi Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs#gcs-use-your-bucket-in-a-workspace)</Where> sejak pelampiran pertamanya yang berhasil.
* Melampirkan kunci bersifat permanen. Anda tidak dapat menghapus catatan Anthropic tentang kunci tersebut, bahkan setelah Anda mengarsipkan workspace dan menghapus profil pengguna.

Jika pelanggan sudah memiliki workspace yang ditautkan, ikuti [Workspace yang sudah ditautkan ke pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files#existing-linked-workspace). Jika tidak, buat workspace baru dan pindahkan lalu lintas yang sudah ada, jika ada, ke workspace tersebut.

### Buat workspace

<Where method="console" label="Claude Console">

Ikuti **Buat ruang kerja** di halaman [Ruang kerja](https://platform.claude.com/settings/workspaces). Pilih **Gunakan ruang kerja ini khusus untuk salah satu pelanggan Anda**, **Enterprise Frontier Safeguards**, bucket mereka untuk [kedua pengaturan penyimpanan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-owned-storage#the-two-storage-settings), dan kunci, jika ada.

</Where>

<Where method="api" label="Admin API">

<Where bucket="s3" label="Amazon S3">[Buat workspace](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-create-workspace-attached)</Where> <Where bucket="gcs" label="Google Cloud Storage">[Buat workspace](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs\&method=api#gcs-api-create-workspace-attached)</Where> dengan kredensial yang dapat melampirkan penyimpanan, dan tetapkan field berikut:

| Field | Nilai |
| ----- | ----- |
| `user_profile_id` (java: `userProfileId`; php: `userProfileID`; csharp, go: `UserProfileID`) | ID profil pengguna pelanggan, yang [menautkan workspace](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#if-a-workspace-has-a-profile-attached) |
| `safeguards_storage` (java, php: `safeguardsStorage`; csharp, go: `SafeguardsStorage`)<br />`transcripts_storage` (java, php: `transcriptsStorage`; csharp, go: `TranscriptsStorage`) | Bucket yang Anda daftarkan, di keduanya |
| `external_key_id` (java: `externalKeyId`; php: `externalKeyID`; csharp, go: `ExternalKeyID`) | Kunci, jika Anda mendaftarkannya |

Jika permintaan mengembalikan `baa_confirmation_required`, [buat workspace di Claude Console](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#console-workspace) sebagai gantinya.

</Where>

## 5. Beri tahu pelanggan Anda apa yang dapat diharapkan

Beri tahu pelanggan Anda empat hal:

* Anthropic tidak memberi tahu mereka tentang Safety Case, dan Anda tidak dapat menanggapi atas nama mereka. Mereka menyiapkan [peringatan untuk file baru](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-case-files#alerts) dan menjawab dengan [file respons](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-case-files#response-file)<Where bucket="gcs" label="Google Cloud Storage">, di [folder milik pelanggan sendiri](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#gcs-folders)</Where>.
* Objek baru <Where bucket="s3" label="Amazon S3">[dapat memerlukan waktu cukup lama untuk muncul](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude#how-long-changes-take)</Where> <Where bucket="gcs" label="Google Cloud Storage">[dapat memerlukan waktu untuk muncul](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs#confirm-that-objects-arrive)</Where> di bucket mereka.
* Jika mereka memerlukan lebih banyak waktu untuk sebuah Safety Case, mereka memberi tahu Anda sebelum periode tanggapan 7 harinya berakhir, seperti dalam [Menghubungi untuk mendapatkan bantuan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases#get-help).
* Di Claude Platform, Transkrip mereka tidak menyertakan prompt sistem, definisi alat, definisi server MCP, dan skema output Anda.

## Verifikasi

Sebelum Anda mengirim lalu lintas sungguhan, kirim permintaan uji dengan ID profil pengguna pelanggan melalui workspace yang ditautkan untuk <Where bucket="s3" label="Amazon S3">[memastikan bahwa pelampiran telah berlaku](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude#how-long-changes-take)</Where> <Where bucket="gcs" label="Google Cloud Storage">[memastikan bahwa objek tiba](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs#confirm-that-objects-arrive)</Where>. Pelanggan Anda memeriksa bucket mereka untuk melihat objek baru<Where bucket="gcs" label="Google Cloud Storage">, di [folder milik pelanggan sendiri](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#gcs-folders)</Where>.

Kemudian, kirim permintaan mereka melalui workspace yang ditautkan, dengan [ID profil pengguna pada setiap permintaan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#name-the-customer). Workspace yang tidak ditautkan juga menerima permintaan mereka, tetapi menerapkan pengaturan kunci, bucket, dan retensinya sendiri pada data mereka.

## Referensi

<CardGroup cols={2}>
  <Card title="Pencarian bucket dan file penyiapan" icon="file" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files">
    Temukan bucket, gunakan kembali workspace yang ditautkan, dan tinjau file-nya.
  </Card>

  <Card title="Aturan workspace dan platform" icon="sitemap" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules">
    Kredensial, Access Transparency, dan platform lain.
  </Card>
</CardGroup>

## Topik terkait

<CardGroup cols={2}>
  <Card title="Menggunakan bucket dan kunci yang dipegang pelanggan" icon="database" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket">
    Kapan cocok digunakan, dan apa yang dapat dilihat pelanggan Anda.
  </Card>

  <Card title="Mengelola pelanggan" icon="sliders" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers">
    Persetujuan, Safety Cases, dan kegagalan.
  </Card>
</CardGroup>
