---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 24cc6a935b592e03c2af880b58880f6114d5ad475b18f6540163fe8e145ae6dc
---

---
title: Menawarkan Enterprise Frontier Safeguards di Claude Models on Google Cloud (Google managed)
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud
description: Siapkan proyek Google Cloud Anda sebagai platform Enterprise Frontier Safeguards, lakukan onboarding setiap pelanggan akhir, dan kirim permintaan mereka.
---

Panduan ini ditujukan untuk platform: perusahaan yang menyediakan Claude kepada pelanggan mereka sendiri (“pelanggan akhir”) dari proyek Google Cloud. Dengan [Enterprise Frontier Safeguards (EFS)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview), prompt dan respons yang dipertahankan disimpan di bucket Cloud Storage di proyek Anda sendiri. EFS masih dalam tahap beta, yang oleh Google Cloud disebut Preview. Untuk latar belakang, lihat [Menawarkan Enterprise Frontier Safeguards kepada pelanggan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms).

Setiap pelanggan akhir memiliki [profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles) sendiri, dan Anda mengirimkan ID-nya pada setiap permintaan yang Anda buat untuk mereka. Dengan begitu, masalah pada satu pelanggan akhir dapat diisolasi dari yang lain.

<Frame>
  ![Dua pelanggan akhir, masing-masing dengan profil pengguna sendiri, yang permintaannya melewati proyek Google Cloud Anda](https://platform.claude.com/docs/id/images/efs-for-your-customers-claude-on-google-cloud.svg)

  Dua pelanggan akhir, A dan B, berdampingan. Masing-masing memiliki profil pengguna sendiri di organisasi Anthropic Anda. Permintaan untuk keduanya melewati proyek Google Cloud Anda, yang mengaktifkan Enterprise Frontier Safeguards (EFS) dan menyimpan data yang dipertahankan di bucket Anda.
</Frame>

Anda melakukan langkah 1 hingga 3 sekali, dan langkah 4 untuk setiap pelanggan akhir.

## Prasyarat

Anda memerlukan empat hal:

* **Organisasi Anthropic:** Satu organisasi di [Claude Console](https://platform.claude.com), yang dibuat sebagai perusahaan dan bukan melalui Google Cloud Marketplace.
* **Proyek Google Cloud:** Satu proyek tanpa lalu lintas produksi, khusus untuk pelanggan akhir dengan EFS, tempat Anda memiliki peran Owner.
* **Peran:** Admin Organisasi di organisasi Anthropic tersebut.
* **Alat:** gcloud CLI (sudah masuk dengan `gcloud auth login`), [`ant` CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#installation), `jq`, dan Terraform 1.9 atau yang lebih baru.

Jika Anda menggunakan [berbagi terbatas domain atau VPC Service Controls](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#google-cloud-restrictions), bicarakan terlebih dahulu dengan tim akun Anthropic Anda.

Jangan gunakan EFS untuk lalu lintas yang mencakup “protected health information” (informasi kesehatan yang dilindungi), atau PHI, meskipun Anda memiliki “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan penyedia cloud Anda. Jika perusahaan Anda memiliki BAA dengan Anthropic, EFS saat ini tidak tersedia untuk organisasi Anda di platform ini.

## 1. Dapatkan akses

Tautkan proyek Anda terlebih dahulu, lalu mintalah persetujuan Anthropic.

### Tautkan proyek Google Cloud Anda

<Warning>
  Anda tidak dapat melepaskan sendiri tautan proyek, jadi periksa organisasi Anthropic mana yang sedang Anda gunakan untuk masuk di Verification Portal.
</Warning>

Jangan gunakan proyek yang sudah melayani lalu lintas produksi, karena permintaannya dapat ditolak selama penyiapan. Jika organisasi Anthropic Anda yang lain menggunakan proyek tersebut, tanyakan terlebih dahulu kepada tim akun Anda.

Bucket dan kunci enkripsi Anda dapat berada di proyek yang memanggil Claude atau di proyek lain. Tautkan setiap proyek yang akan Anda gunakan:

1. Di [Verification Portal](https://portal.anthropic.com), buka **Linked accounts** dan klik **Link account**.
2. Pilih **Google Cloud** dan masukkan ID proyek Anda.
3. Jalankan perintah gcloud yang ditampilkan portal dan klik **I’ve granted access**.
4. Pilih **Customer use** dan klik **Verify**.

### Dapatkan persetujuan

Mintalah tim akun Anthropic Anda untuk menyetujui organisasi Anda sebagai platform EFS. Beri tahu mereka nama organisasi Anda, apakah Anda akan menggunakan kunci enkripsi sendiri, dan nomor setiap proyek yang akan memanggil Claude dengan EFS:

```bash
gcloud projects describe PROJECT_ID --format='value(projectNumber)'
```

Saat mereka meminta, [terima ketentuan EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#sign-the-terms) untuk penggunaan pelanggan.

Setelah Anda disetujui, mereka akan mengirimkan modul Terraform untuk bucket Anda. Ekstrak modul tersebut, lalu periksa file-filenya seperti yang dijelaskan di `module/cms-setup/README.md`:

```bash
mkdir module && tar -xf download.tar -C module
```

## 2. Siapkan penyimpanan

Anda membuat bucket dan, secara opsional, sebuah kunci di Google Cloud, lalu memberi tahu Anthropic untuk menggunakannya.

### Pilih region Anda

Region adalah sekelompok endpoint. Setiap region yang Anda gunakan memerlukan bucket sendiri di lokasi yang ditunjukkan:

| Region | Endpoint yang dicakup | Lokasi bucket |
| ----- | ----- | ----- |
| `us` | Multi-region AS | `us-west3` |
| `eu` | Multi-region UE | `europe-west4` |
| `global` | Global | `us-east4` |

Untuk menggunakan endpoint regional, tanyakan terlebih dahulu kepada tim akun Anda. EFS tidak mencakup “batch prediction” (prediksi batch), dan [batasan EFS lainnya](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform) juga berlaku. Google mencantumkan [model yang dicakup EFS](https://docs.cloud.google.com/gemini/platform/models/partner-models/claude/enterprise-frontier-safeguards).

### Buat bucket Anda

<Note>
  Nama bucket harus unik secara global, dan Anda tidak dapat mengubah nama atau lokasinya di kemudian hari.
</Note>

Aktifkan layanan berikut di setiap proyek yang akan menampung bucket atau kunci:

```bash
gcloud services enable \
  storage.googleapis.com cloudkms.googleapis.com iam.googleapis.com \
  --project=BUCKET_PROJECT_ID
```

Simpan ini sebagai `main.tf` di samping folder `module`, dengan bucket untuk [setiap region yang Anda pilih](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#choose-regions). ID organisasi Anda ada di [pengaturan organisasi](https://platform.claude.com/settings/organization) Console.

<File filename="main.tf">
  ```hcl
  module "anthropic_cms" {
    source           = "./module/cms-setup"
    project_id       = "BUCKET_PROJECT_ID"
    anthropic_org_id = "YOUR_ANTHROPIC_ORGANIZATION_ID"
    contents         = "records_transcripts_cases"

    buckets = {
      us = {
        name           = "YOUR_BUCKET_US"
        location       = "us-west3"
        endpoint_group = "us"
      }
    }
  }

  output "anthropic_enrollment" { value = module.anthropic_cms.enrollment }
  ```
</File>

Pertahankan baris `contents` agar Anda dapat [meninjau kemungkinan penyalahgunaan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#review-safety-cases). Bucket Anda kemudian akan menyimpan catatan (salinan terenkripsi dari prompt dan respons), Safety Cases, serta salinan teks yang dapat dibaca dari prompt dan respons yang ditandai.

Buat bucket:

```bash
gcloud auth application-default login
terraform init
terraform plan -out=efs.plan
terraform apply efs.plan
```

### Siapkan notifikasi bucket

Siapkan [notifikasi Pub/Sub](https://cloud.google.com/storage/docs/pubsub-notifications) pada setiap bucket agar Anda tidak melewatkan [Safety Case yang perlu ditinjau](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#review-safety-cases) atau [Safety Notice](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-case-files#notice):

```bash
gcloud services enable pubsub.googleapis.com --project=BUCKET_PROJECT_ID

gcloud storage buckets notifications create gs://YOUR_BUCKET \
  --topic=efs-cases --event-types=OBJECT_FINALIZE \
  --object-prefix=review-cases/ --project=BUCKET_PROJECT_ID

gcloud storage buckets notifications create gs://YOUR_BUCKET \
  --topic=efs-cases --event-types=OBJECT_FINALIZE \
  --object-prefix=review-notices/ --project=BUCKET_PROJECT_ID
```

Setiap file baru atau yang diperbarui kini mengirimkan pesan ke topik `efs-cases`. Untuk mendapatkan peringatan, [buat langganan](https://cloud.google.com/pubsub/docs/create-subscription) untuk alat ticketing atau on-call Anda.

### Masuk sebagai admin

Sisa langkah ini memanggil Admin API. Kunci Admin API Console tidak dapat digunakan untuk menyimpan pengaturan bucket atau kunci, jadi masuklah dengan [akses admin](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#admin-access):

```bash
unset ANTHROPIC_API_KEY
ant auth login --profile admin --admin
export ANTHROPIC_AUTH_TOKEN=$(ant auth print-credentials \
  --profile admin --access-token)
```

Token ini berumur pendek. Jika suatu panggilan mengembalikan error 401, jalankan perintah `export` lagi.

### Opsional: Buat kunci enkripsi Anda sendiri

Dengan kunci Anda sendiri, Anda dapat memutus akses ke catatan terenkripsi dengan menonaktifkan kunci tersebut, yang juga akan [menghentikan permintaan pelanggan akhir](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#keep-access-working). Kunci ini tidak melindungi salinan teks yang dapat dibaca dan Safety Cases, yang menggunakan enkripsi bucket itu sendiri.

Satu kunci dapat melayani beberapa region. Buat key ring dan kunci di `LOCATION` yang sesuai dengan aturan residensi data Anda:

```bash
gcloud kms keyrings create KEY_RING \
  --project=KEY_PROJECT_ID --location=LOCATION

gcloud kms keys create KEY \
  --project=KEY_PROJECT_ID --keyring=KEY_RING --location=LOCATION \
  --purpose=encryption --protection-level=hsm
```

Berikan layanan kunci EFS akses ke kunci tersebut. Jalankan perintah berikut untuk setiap region yang dilayani kunci, dengan `ar-us`, `ar-eu`, atau `ar-global` di alamatnya:

```bash
gcloud kms keys add-iam-policy-binding KEY \
  --project=KEY_PROJECT_ID --keyring=KEY_RING --location=LOCATION \
  --member=serviceAccount:cmek-service@pinnacle-antfort-ar-us.iam.gserviceaccount.com \
  --role=roles/cloudkms.cryptoKeyEncrypterDecrypter

gcloud kms keys add-iam-policy-binding KEY \
  --project=KEY_PROJECT_ID --keyring=KEY_RING --location=LOCATION \
  --member=serviceAccount:cmek-service@pinnacle-antfort-ar-us.iam.gserviceaccount.com \
  --role=roles/cloudkms.viewer
```

Kemudian, daftarkan kunci tersebut dan simpan ID dari respons, yang diawali dengan `ekey_`:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/organizations/external_keys \
    -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "display_name": "efs-google-cloud-us",
      "provider_config": {
        "type": "gcp",
        "key_name": "projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY"
      }
    }'
  ```

  ```bash CLI
  ant organization:external-keys create <<'YAML'
  display_name: efs-google-cloud-us
  provider_config:
    type: gcp
    key_name: projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  external_key = client.organization.external_keys.create(
      display_name="efs-google-cloud-us",
      provider_config={
          "type": "gcp",
          "key_name": "projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY",
      },
  )

  print(external_key.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const externalKey = await client.organization.externalKeys.create({
    display_name: "efs-google-cloud-us",
    provider_config: {
      type: "gcp",
      key_name: "projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY"
    }
  });

  console.log(externalKey.id);
  ```

  ```csharp C#
  using Anthropic.Models.Organization.ExternalKeys;

  AnthropicClient client = new();

  var externalKey = await client.Organization.ExternalKeys.Create(new()
  {
      DisplayName = "efs-google-cloud-us",
      ProviderConfig = new GcpExternalKeyConfig
      {
          KeyName = "projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY",
      },
  });

  Console.WriteLine(externalKey.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  externalKey, err := client.Organization.ExternalKeys.New(
  	context.Background(),
  	anthropic.OrganizationExternalKeyNewParams{
  		DisplayName: anthropic.String("efs-google-cloud-us"),
  		ProviderConfig: anthropic.OrganizationExternalKeyNewParamsProviderConfigUnion{
  			OfGCP: &anthropic.GCPExternalKeyConfigParam{
  				KeyName: "projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY",
  			},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(externalKey.ID)
  ```

  ```java Java
  import com.anthropic.models.organization.externalkeys.ExternalKeyCreateParams;
  import com.anthropic.models.organization.externalkeys.GcpExternalKeyConfig;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = ExternalKeyCreateParams.builder()
          .displayName("efs-google-cloud-us")
          .providerConfig(GcpExternalKeyConfig.builder()
              .keyName("projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY")
              .build())
          .build();
      var externalKey = client.organization().externalKeys().create(params);

      IO.println(externalKey.id());
  }
  ```

  ```php PHP
  use Anthropic\Organization\ExternalKeys\GCPExternalKeyConfig;

  $client = new Client();

  $externalKey = $client->organization->externalKeys->create(
      displayName: 'efs-google-cloud-us',
      providerConfig: GCPExternalKeyConfig::with(
          keyName: 'projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY',
      ),
  );

  echo $externalKey->id, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  external_key = client.organization.external_keys.create(
    display_name: "efs-google-cloud-us",
    provider_config: {
      type: :gcp,
      key_name: "projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY"
    }
  )

  puts external_key.id
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  use anthropic::{
      Client,
      types::organization::external_keys::{ExternalKeyCreateParams, GcpExternalKeyConfig},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let key_name = "projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY";
      let params = ExternalKeyCreateParams::new(GcpExternalKeyConfig::new(key_name))
          .display_name("efs-google-cloud-us");
      let external_key = client.organization().external_keys().create(params).await?;

      println!("{}", external_key.id);
      Ok(())
  }
  ```
</CodeGroup>

### Simpan bucket dan kunci Anda

Beri tahu Anthropic bucket dan kunci mana yang akan digunakan melalui [API kontrol data](https://platform.claude.com/docs/id/api/beta/organization/providers/google/projects/data_controls). Panggilan ini memerlukan tiga hal:

* **Proyek:** Nomor proyek yang memanggil Claude.
* **Bucket:** Nama bucket dan nomor proyek setiap region, dari output Terraform.
* **Kunci:** ID kunci Anda untuk setiap region. Jika Anda tidak membuatnya, hilangkan pengaturan kunci enkripsi yang dikelola pelanggan (CMEK).

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/providers/google/projects/123456789012/data_controls" \
    -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: google-managed-data-controls-2026-09-01" \
    -H "content-type: application/json" \
    -d '{
      "cmek": {
        "type": "enabled",
        "external_key_ids": {"us": "ekey_011CZkZFr7KpXc4nMgSvQh3w"}
      },
      "storage": {
        "type": "enabled",
        "buckets": {
          "us": {
            "project_number": "BUCKET_PROJECT_NUMBER",
            "bucket_name": "YOUR_BUCKET_US"
          }
        }
      }
    }'
  ```

  ```bash CLI
  ant beta:organization:providers:google:projects:data-controls update \
    --project-number 123456789012 <<YAML
  cmek:
    type: enabled
    external_key_ids:
      us: ekey_011CZkZFr7KpXc4nMgSvQh3w
  storage:
    type: enabled
    buckets:
      us:
        project_number: "BUCKET_PROJECT_NUMBER"
        bucket_name: YOUR_BUCKET_US
  YAML
  ```

  ```python Python
  project_number = "123456789012"

  client = anthropic.Anthropic()

  controls = client.beta.organization.providers.google.projects.data_controls.update(
      project_number,
      cmek={
          "type": "enabled",
          "external_key_ids": {"us": "ekey_011CZkZFr7KpXc4nMgSvQh3w"},
      },
      storage={
          "type": "enabled",
          "buckets": {
              "us": {
                  "project_number": "BUCKET_PROJECT_NUMBER",
                  "bucket_name": "YOUR_BUCKET_US",
              },
          },
      },
  )

  print(controls)
  ```

  ```typescript TypeScript
  const projectNumber = "123456789012";

  const client = new Anthropic();

  const controls = await client.beta.organization.providers.google.projects.dataControls.update(
    projectNumber,
    {
      cmek: { type: "enabled", external_key_ids: { us: "ekey_011CZkZFr7KpXc4nMgSvQh3w" } },
      storage: {
        type: "enabled",
        buckets: {
          us: { project_number: "BUCKET_PROJECT_NUMBER", bucket_name: "YOUR_BUCKET_US" }
        }
      }
    }
  );

  console.log(JSON.stringify(controls, null, 2));
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.Providers.Google.Projects.DataControls;

  var projectNumber = "123456789012";

  AnthropicClient client = new();

  var controls = await client.Beta.Organization.Providers.Google.Projects.DataControls.Update(
      projectNumber,
      new()
      {
          Cmek = new BetaGoogleManagedProjectCmekEnabledParams
          {
              ExternalKeyIds = new Dictionary<string, string?> { ["us"] = "ekey_011CZkZFr7KpXc4nMgSvQh3w" },
          },
          Storage = new BetaGoogleManagedProjectStorageEnabledParams
          {
              Buckets = new Dictionary<string, BetaGoogleManagedProjectBucketReference?>
              {
                  ["us"] = new()
                  {
                      ProjectNumber = "BUCKET_PROJECT_NUMBER",
                      BucketName = "YOUR_BUCKET_US",
                  },
              },
          },
      }
  );

  Console.WriteLine(controls);
  ```

  ```go Go
  projectNumber := "123456789012"

  client := anthropic.NewClient()

  controls, err := client.Beta.Organization.Providers.Google.Projects.DataControls.Update(
  	context.Background(),
  	projectNumber,
  	anthropic.BetaOrganizationProviderGoogleProjectDataControlUpdateParams{
  		CMEK: anthropic.BetaGoogleManagedProjectCMEKControlParamsUnion{
  			OfEnabled: &anthropic.BetaGoogleManagedProjectCMEKEnabledParams{
  				ExternalKeyIDs: map[string]string{"us": "ekey_011CZkZFr7KpXc4nMgSvQh3w"},
  			},
  		},
  		Storage: anthropic.BetaGoogleManagedProjectStorageControlParamsUnion{
  			OfEnabled: &anthropic.BetaGoogleManagedProjectStorageEnabledParams{
  				Buckets: map[string]anthropic.BetaGoogleManagedProjectBucketReferenceParam{
  					"us": {ProjectNumber: "BUCKET_PROJECT_NUMBER", BucketName: "YOUR_BUCKET_US"},
  				},
  			},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(controls.RawJSON())
  ```

  ```java Java
  import com.anthropic.core.JsonValue;
  import com.anthropic.models.beta.organization.providers.google.projects.datacontrols.BetaGoogleManagedProjectCmekEnabledParams;
  import com.anthropic.models.beta.organization.providers.google.projects.datacontrols.BetaGoogleManagedProjectStorageEnabledParams;
  import com.anthropic.models.beta.organization.providers.google.projects.datacontrols.DataControlUpdateParams;

  void main() {
      var projectNumber = "123456789012";

      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var keys = BetaGoogleManagedProjectCmekEnabledParams.ExternalKeyIds.builder()
          .putAdditionalProperty("us", JsonValue.from("ekey_011CZkZFr7KpXc4nMgSvQh3w"))
          .build();
      var buckets = BetaGoogleManagedProjectStorageEnabledParams.Buckets.builder()
          .putAdditionalProperty("us", JsonValue.from(Map.of(
              "project_number", "BUCKET_PROJECT_NUMBER",
              "bucket_name", "YOUR_BUCKET_US")))
          .build();
      var params = DataControlUpdateParams.builder()
          .cmek(BetaGoogleManagedProjectCmekEnabledParams.builder()
              .externalKeyIds(keys)
              .build())
          .storage(BetaGoogleManagedProjectStorageEnabledParams.builder()
              .buckets(buckets)
              .build())
          .build();
      var controls = client.beta().organization().providers().google().projects()
          .dataControls().update(projectNumber, params);

      IO.println(controls);
  }
  ```

  ```php PHP
  use Anthropic\Beta\Organization\Providers\Google\Projects\DataControls\BetaGoogleManagedProjectBucketReference;
  use Anthropic\Beta\Organization\Providers\Google\Projects\DataControls\BetaGoogleManagedProjectCMEKEnabledParams;
  use Anthropic\Beta\Organization\Providers\Google\Projects\DataControls\BetaGoogleManagedProjectStorageEnabledParams;

  $projectNumber = '123456789012';

  $client = new Client();

  $controls = $client->beta->organization->providers->google->projects->dataControls->update(
      $projectNumber,
      cmek: BetaGoogleManagedProjectCMEKEnabledParams::with(
          externalKeyIDs: ['us' => 'ekey_011CZkZFr7KpXc4nMgSvQh3w'],
      ),
      storage: BetaGoogleManagedProjectStorageEnabledParams::with(
          buckets: [
              'us' => BetaGoogleManagedProjectBucketReference::with(
                  projectNumber: 'BUCKET_PROJECT_NUMBER',
                  bucketName: 'YOUR_BUCKET_US',
              ),
          ],
      ),
  );

  echo json_encode($controls, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  project_number = "123456789012"

  client = Anthropic::Client.new

  controls = client.beta.organization.providers.google.projects.data_controls.update(
    project_number,
    cmek: { type: :enabled, external_key_ids: { us: "ekey_011CZkZFr7KpXc4nMgSvQh3w" } },
    storage: {
      type: :enabled,
      buckets: {
        us: { project_number: "BUCKET_PROJECT_NUMBER", bucket_name: "YOUR_BUCKET_US" }
      }
    }
  )

  puts controls
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  use anthropic::{
      Client,
      types::beta::organization::providers::google::projects::data_controls::{
          BetaGoogleManagedProjectBucketReference, BetaGoogleManagedProjectCmekEnabledParams,
          BetaGoogleManagedProjectStorageEnabledParams, DataControlUpdateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let project_number = "123456789012";

      let client = Client::from_env()?;

      let cmek = BetaGoogleManagedProjectCmekEnabledParams::new()
          .external_key_ids([("us", "ekey_011CZkZFr7KpXc4nMgSvQh3w")]);
      let bucket = BetaGoogleManagedProjectBucketReference::builder()
          .project_number("BUCKET_PROJECT_NUMBER")
          .bucket_name("YOUR_BUCKET_US")
          .build();
      let storage = BetaGoogleManagedProjectStorageEnabledParams::new().buckets([("us", bucket)]);
      let params = DataControlUpdateParams::new(project_number)
          .cmek(cmek)
          .storage(storage);

      let projects = client.beta().organization().providers().google().projects();
      let controls = projects.data_controls().update(params).await?;

      println!("{controls:#?}");
      Ok(())
  }
  ```
</CodeGroup>

Anthropic kemudian memeriksa setiap bucket dan kunci, yang biasanya memakan waktu sekitar setengah jam. Ambil pengaturan tersebut berulang kali hingga masing-masing berstatus `active`. Jika pemeriksaan gagal, perbaiki hal yang disebutkan dalam respons dan simpan pengaturan lagi.

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/providers/google/projects/123456789012/data_controls" \
    -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: google-managed-data-controls-2026-09-01"
  ```

  ```bash CLI
  ant beta:organization:providers:google:projects:data-controls retrieve \
    --project-number 123456789012
  ```

  ```python Python
  project_number = "123456789012"

  client = anthropic.Anthropic()

  controls = client.beta.organization.providers.google.projects.data_controls.retrieve(
      project_number
  )

  print(controls)
  ```

  ```typescript TypeScript
  const projectNumber = "123456789012";

  const client = new Anthropic();

  const controls =
    await client.beta.organization.providers.google.projects.dataControls.retrieve(
      projectNumber
    );

  console.log(JSON.stringify(controls, null, 2));
  ```

  ```csharp C#
  var projectNumber = "123456789012";

  AnthropicClient client = new();

  var controls = await client.Beta.Organization.Providers.Google.Projects.DataControls.Retrieve(
      projectNumber
  );

  Console.WriteLine(controls);
  ```

  ```go Go
  projectNumber := "123456789012"

  client := anthropic.NewClient()

  controls, err := client.Beta.Organization.Providers.Google.Projects.DataControls.Get(
  	context.Background(),
  	projectNumber,
  	anthropic.BetaOrganizationProviderGoogleProjectDataControlGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(controls.RawJSON())
  ```

  ```java Java
  void main() {
      var projectNumber = "123456789012";

      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var controls = client.beta().organization().providers().google().projects()
          .dataControls().retrieve(projectNumber);

      IO.println(controls);
  }
  ```

  ```php PHP
  $projectNumber = '123456789012';

  $client = new Client();

  $controls = $client->beta->organization->providers->google->projects->dataControls->retrieve(
      $projectNumber,
  );

  echo json_encode($controls, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  project_number = "123456789012"

  client = Anthropic::Client.new

  controls = client.beta.organization.providers.google.projects.data_controls.retrieve(
    project_number
  )

  puts controls
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  let project_number = "123456789012";

  let client = Client::from_env()?;

  let projects = client.beta().organization().providers().google().projects();
  let controls = projects.data_controls().retrieve(project_number).await?;

  println!("{controls:#?}");
  ```
</CodeGroup>

## 3. Aktifkan EFS

Setelah penyimpanan Anda aktif, periksa dua pengaturan Google dan daftarkan proyek.

### Nonaktifkan pengaturan retensi dan berbagi data Google

<Warning>
  Pengaturan retensi data dan berbagi data Google harus dinonaktifkan untuk model Claude di setiap proyek yang Anda tautkan. Jika tidak, Anthropic dapat menyimpan permintaan proyek tersebut di luar bucket Anda.
</Warning>

Jika proyek Anda baru, lewati bagian ini, karena kedua pengaturan tersebut awalnya nonaktif.

Jika Anda menggunakan [Cyber Verification Program](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#agent-platform), tanyakan kepada tim akun Anda sebelum mengubah salah satu pengaturan tersebut.

Perintah ini menonaktifkan keduanya untuk satu model. Jalankan untuk setiap proyek, model, dan endpoint tempat salah satunya aktif, dengan `HOST` dan `LOCATION` endpoint tersebut, seperti `aiplatform.us.rep.googleapis.com` dan `us`:

```bash
curl "https://HOST/v1beta1/projects/PROJECT_ID/locations/LOCATION/publishers/anthropic/models/MODEL:setPublisherModelConfig" \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "content-type: application/json" \
  -d '{
    "publisherModelConfig": {
      "claudeFeatureConfig": {"advancedAiEnabled": false},
      "dataSharingEnabledProvider": "MODEL_PROVIDER_UNSPECIFIED"
    },
    "updateMask": "claudeFeatureConfig.advancedAiEnabled,dataSharingEnabledProvider"
  }'
```

### Daftarkan proyek Anda

Untuk proyek yang memanggil Claude, aktifkan EFS di Anthropic, lalu di Google:

1. Di Verification Portal, buka **Enterprise Frontier Safeguards** di bawah **Programs**. Di bawah **Google Cloud projects**, aktifkan proyek Anda. Jika proyek tidak tercantum, tanyakan kepada tim akun Anda.
2. Mintalah tim akun Anthropic Anda agar Google mendaftarkan proyek Anda di EFS.
3. Setelah tim tersebut mengonfirmasi, aktifkan layanan `aiplatform.googleapis.com` dan aktifkan model yang akan Anda gunakan di Model Garden.
4. Tunggu 15 menit sebelum Anda mengirim permintaan.

## 4. Lakukan onboarding pelanggan akhir

Langkah-langkah ini ditujukan untuk pelanggan akhir baru yang menggunakan produk Anda dan bucket Anda. Untuk pihak lain, baca [Kasus khusus](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#special-cases) terlebih dahulu.

Sebelum pelanggan akhir pertama, hapus variabel lingkungan `ANTHROPIC_AUTH_TOKEN` dan [keluar dari profil admin](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#admin-access). Kemudian, [masuk dengan CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication) ke workspace default Anda atau gunakan [kredensial lain untuk panggilan onboarding](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#credentials).

### Periksa kelayakan mereka

[Unduh daftar kelayakan Anthropic](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#download-with-the-api) dan [cocokkan pelanggan akhir dengan daftar tersebut](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#match-your-end-customers). Simpan ID daftar tersebut, yang diawali dengan `elst_`. Jika mereka tidak ada dalam daftar, tanyakan kepada tim akun Anda.

Sebagian besar halaman yang ditautkan ditulis untuk Claude Platform, tempat workspace memisahkan lalu lintas EFS dari lalu lintas lainnya. Di sini, proyek Google Cloud Anda yang memisahkannya.

### Buat profil pengguna mereka

Panggilan berikut membuat profil dan menandainya sebagai memenuhi syarat, seperti yang dijelaskan di [Buat dan tandai profil pengguna](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible). Teruskan ID daftar dan [ID workspace default Anda](https://platform.claude.com/docs/id/manage-claude/workspaces#how-workspaces-work).

<CodeGroup>
  <CodeGroupItem>
    Contoh ini mendapatkan token akses dari [masuk melalui CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication). Workload mengirimkan [token federasinya](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#authenticate-from-your-workload) sebagai gantinya.

    ```bash cURL
    curl https://api.anthropic.com/v1/user_profiles \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -H "anthropic-beta: platform-efs-attestation-2026-11-05" \
      -H "anthropic-workspace-id: wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ" \
      -H "content-type: application/json" \
      -d '{
        "name": "Example Co",
        "policy_attestations": {
          "efs_edc_20261119": {"type": "list", "eligibility_list_id": "elst_011CZkZEw1jJdr7oATSiWoB2"}
        }
      }'
    ```
  </CodeGroupItem>

  ```bash CLI
  ant beta:user-profiles create \
    --name "Example Co" \
    --workspace-id wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ \
    --beta platform-efs-attestation-2026-11-05 <<YAML
  policy_attestations:
    efs_edc_20261119:
      type: list
      eligibility_list_id: elst_011CZkZEw1jJdr7oATSiWoB2
  YAML
  ```

  ```python Python
  workspace_id = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"

  client = anthropic.Anthropic()

  profile = client.beta.user_profiles.create(
      name="Example Co",
      policy_attestations={
          "efs_edc_20261119": {
              "type": "list",
              "eligibility_list_id": "elst_011CZkZEw1jJdr7oATSiWoB2",
          },
      },
      workspace_id=workspace_id,
      betas=["platform-efs-attestation-2026-11-05"],
  )

  print(profile.id)
  ```

  ```typescript TypeScript
  const workspaceId = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ";

  const client = new Anthropic();

  const profile = await client.beta.userProfiles.create({
    name: "Example Co",
    policy_attestations: {
      efs_edc_20261119: { type: "list", eligibility_list_id: "elst_011CZkZEw1jJdr7oATSiWoB2" }
    },
    workspace_id: workspaceId,
    betas: ["platform-efs-attestation-2026-11-05"]
  });

  console.log(profile.id);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.UserProfiles;

  var workspaceId = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ";

  AnthropicClient client = new();

  var profile = await client.Beta.UserProfiles.Create(new()
  {
      Name = "Example Co",
      PolicyAttestations = new Dictionary<string, BetaUserProfilePolicyAttestationParams?>
      {
          ["efs_edc_20261119"] = new BetaUserProfilePolicyAttestationListMatch("elst_011CZkZEw1jJdr7oATSiWoB2"),
      },
      WorkspaceID = workspaceId,
      Betas = ["platform-efs-attestation-2026-11-05"],
  });

  Console.WriteLine(profile.ID);
  ```

  ```go Go
  workspaceID := "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"

  client := anthropic.NewClient()

  profile, err := client.Beta.UserProfiles.New(
  	context.Background(),
  	anthropic.BetaUserProfileNewParams{
  		Name: anthropic.String("Example Co"),
  		PolicyAttestations: map[string]anthropic.BetaUserProfilePolicyAttestationParamsUnion{
  			"efs_edc_20261119": anthropic.BetaUserProfilePolicyAttestationParamsOfList("elst_011CZkZEw1jJdr7oATSiWoB2"),
  		},
  		WorkspaceID: anthropic.String(workspaceID),
  		Betas:       []anthropic.AnthropicBeta{"platform-efs-attestation-2026-11-05"},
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
      var workspaceId = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ";

      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var attestations = UserProfileCreateParams.PolicyAttestations.builder()
          .putAdditionalProperty("efs_edc_20261119", JsonValue.from(Map.of(
              "type", "list",
              "eligibility_list_id", "elst_011CZkZEw1jJdr7oATSiWoB2")))
          .build();
      var params = UserProfileCreateParams.builder()
          .name("Example Co")
          .policyAttestations(attestations)
          .workspaceId(workspaceId)
          .addBeta("platform-efs-attestation-2026-11-05")
          .build();
      var profile = client.beta().userProfiles().create(params);

      IO.println(profile.id());
  }
  ```

  ```php PHP
  use Anthropic\Beta\UserProfiles\BetaUserProfilePolicyAttestationListMatch;

  $workspaceId = 'wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ';

  $client = new Client();

  $profile = $client->beta->userProfiles->create(
      name: 'Example Co',
      policyAttestations: [
          'efs_edc_20261119' => BetaUserProfilePolicyAttestationListMatch::with(
              eligibilityListID: 'elst_011CZkZEw1jJdr7oATSiWoB2',
          ),
      ],
      workspaceID: $workspaceId,
      betas: ['platform-efs-attestation-2026-11-05'],
  );

  echo $profile->id, PHP_EOL;
  ```

  ```ruby Ruby
  workspace_id = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"

  client = Anthropic::Client.new

  profile = client.beta.user_profiles.create(
    name: "Example Co",
    policy_attestations: {
      efs_edc_20261119: { type: :list, eligibility_list_id: "elst_011CZkZEw1jJdr7oATSiWoB2" }
    },
    workspace_id: workspace_id,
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
      let workspace_id = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ";

      let client = Client::from_env()?;

      let attestation = BetaUserProfilePolicyAttestationParams::list("elst_011CZkZEw1jJdr7oATSiWoB2");
      let params = UserProfileCreateParams::new()
          .name("Example Co")
          .policy_attestations([("efs_edc_20261119", attestation)])
          .workspace_id(workspace_id)
          .add_beta(AnthropicBeta::PlatformEfsAttestation2026_11_05);
      let profile = client.beta().user_profiles().create(params).await?;

      println!("{}", profile.id);
      Ok(())
  }
  ```
</CodeGroup>

### Periksa status mereka

Simpan ID profil, yang diawali dengan `uprof_`, sebagai `PROFILE_ID`. Sebelum Anda mengirim permintaan, ambil profil tersebut dan periksa bahwa `programs.efs.status` (csharp, go: `Programs.Efs.Status`) bernilai `active`:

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

Jika statusnya `pending`, periksa lagi nanti. Jika statusnya `rejected`, pelanggan akhir tersebut tidak dapat menggunakan EFS. Untuk setiap status, lihat [Tunggu persetujuan Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-status).

### Kirim permintaan mereka

Kirim ID profil di header `anthropic-user-profile-id`, yang diatur oleh SDK dari sebuah parameter. Jika Anda meneruskan header pelanggan akhir, timpa header ini.

Jika Anda menggunakan SDK, [instal dukungan Google Cloud-nya](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed#install-an-sdk-for-accessing-vertex-ai) terlebih dahulu. Gunakan ID proyek Anda dan endpoint di region yang pengaturan bucket-nya telah Anda simpan, seperti `us`. Jadikan permintaan pertama sebagai uji coba, dan [periksa bahwa permintaan tersebut mencapai bucket Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#verify) sebelum Anda mengirim lalu lintas sungguhan.

<CodeGroup exclude="shell:CLI">
  ```bash cURL
  curl "https://aiplatform.us.rep.googleapis.com/v1/projects/my-project/locations/us/publishers/anthropic/models/claude-fable-5-2:rawPredict" \
    -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    -H "anthropic-user-profile-id: uprof_011CZkZCu8hGbp5mYRQgUmz9" \
    -H "content-type: application/json" \
    -d '{
      "anthropic_version": "2026-10-21",
      "max_tokens": 256,
      "messages": [{"role": "user", "content": "Hello"}]
    }'
  ```

  <CodeGroupItem language="CLI">
    `ant` CLI tidak mendukung Claude Models on Google Cloud (Google managed).
  </CodeGroupItem>

  ```python Python
  from anthropic import AnthropicVertex

  project_id = "my-project"
  profile_id = "uprof_011CZkZCu8hGbp5mYRQgUmz9"

  client = AnthropicVertex(project_id=project_id, region="us")

  message = client.messages.create(
      model="claude-fable-5-2",
      max_tokens=256,
      messages=[{"role": "user", "content": "Hello"}],
      user_profile_id=profile_id,
  )

  print(message)
  ```

  ```typescript TypeScript
  import { AnthropicVertex } from "@anthropic-ai/vertex-sdk";

  const projectId = "my-project";
  const profileId = "uprof_011CZkZCu8hGbp5mYRQgUmz9";

  const client = new AnthropicVertex({ projectId, region: "us" });

  const message = await client.messages.create({
    model: "claude-fable-5-2",
    max_tokens: 256,
    messages: [{ role: "user", content: "Hello" }],
    user_profile_id: profileId
  });

  console.log(message);
  ```

  ```csharp C#
  using Anthropic.Models.Messages;
  using Anthropic.Vertex;

  var projectId = "my-project";
  var profileId = "uprof_011CZkZCu8hGbp5mYRQgUmz9";

  AnthropicVertexClient client = new(new AnthropicVertexCredentials("us", projectId));

  var message = await client.Messages.Create(new()
  {
      Model = Model.ClaudeFable5_2,
      MaxTokens = 256,
      Messages = [new UserMessageParam { Content = "Hello" }],
      UserProfileID = profileId,
  });

  Console.WriteLine(message);
  ```

  ```go Go
  import (
  	"context"
  	"fmt"
  	"log"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  	"github.com/anthropics/anthropic-sdk-go/v2/vertex"
  )

  func main() {
  	projectID := "my-project"
  	profileID := "uprof_011CZkZCu8hGbp5mYRQgUmz9"

  	client := anthropic.NewClient(
  		vertex.WithGoogleAuth(context.Background(), "us", projectID),
  	)

  	message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeFable5_2,
  		MaxTokens: 256,
  		Messages: []anthropic.MessageParam{
  			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello")),
  		},
  		UserProfileID: anthropic.String(profileID),
  	})
  	if err != nil {
  		log.Fatal(err)
  	}

  	fmt.Println(message.RawJSON())
  }
  ```

  ```java Java
  import com.anthropic.models.messages.MessageCreateParams;
  import com.anthropic.models.messages.Model;
  import com.anthropic.vertex.backends.VertexBackend;
  import com.google.auth.oauth2.GoogleCredentials;

  void main() throws IOException {
      var projectId = "my-project";
      var profileId = "uprof_011CZkZCu8hGbp5mYRQgUmz9";

      AnthropicClient client = AnthropicOkHttpClient.builder()
          .backend(VertexBackend.builder()
              .googleCredentials(GoogleCredentials.getApplicationDefault()
                  .createScoped("https://www.googleapis.com/auth/cloud-platform"))
              .region("us")
              .project(projectId)
              .build())
          .build();

      var params = MessageCreateParams.builder()
          .model(Model.CLAUDE_FABLE_5_2)
          .maxTokens(256)
          .addUserMessage("Hello")
          .userProfileId(profileId)
          .build();
      var message = client.messages().create(params);

      IO.println(message);
  }
  ```

  ```php PHP
  use Anthropic\Messages\Model;
  use Anthropic\Vertex\Client;

  $projectId = 'my-project';
  $profileId = 'uprof_011CZkZCu8hGbp5mYRQgUmz9';

  $client = Client::fromEnvironment(region: 'us', projectId: $projectId);

  $message = $client->messages->create(
      model: Model::CLAUDE_FABLE_5_2,
      maxTokens: 256,
      messages: [['role' => 'user', 'content' => 'Hello']],
      userProfileID: $profileId,
  );

  echo json_encode($message, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  project_id = "my-project"
  profile_id = "uprof_011CZkZCu8hGbp5mYRQgUmz9"

  client = Anthropic::VertexClient.new(region: "us", project_id: project_id)

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_FABLE_5_2,
    max_tokens: 256,
    messages: [{ role: :user, content: "Hello" }],
    user_profile_id: profile_id
  )

  puts message
  ```

  ```rust Rust
  // cargo add anthropic --features vertex
  use anthropic::{
      platforms::vertex,
      types::messages::{MessageCreateParams, MessageParam, Model},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let project_id = "my-project";
      let profile_id = "uprof_011CZkZCu8hGbp5mYRQgUmz9";

      let client = vertex::ClientBuilder::from_env()
          .region("us")
          .project(project_id)
          .build()?;

      let messages = [MessageParam::user("Hello")];
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeFable5_2)
          .max_tokens(256)
          .messages(messages)
          .user_profile_id(profile_id)
          .build();
      let message = client.messages().create(params).await?;

      println!("{message:#?}");
      Ok(())
  }
  ```
</CodeGroup>

## Verifikasi

Dalam beberapa menit setelah permintaan uji coba Anda, file baru seharusnya muncul di bucket Anda:

```bash
gcloud storage ls --long --recursive gs://YOUR_BUCKET_US/slab/
```

### Jika permintaan gagal

Periksa error-nya:

* **`storage_bucket_required`:** Periksa bahwa bucket region tersebut aktif dan bahwa Anda telah [mengaktifkan EFS untuk proyek](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#turn-on-efs).
* **`storage_not_approved`:** Periksa bahwa permintaan menyebutkan profil yang aktif. Profil baru dapat memerlukan satu menit atau lebih untuk sampai ke Google Cloud.

## Tinjau Safety Cases

Saat tinjauan otomatis menemukan kemungkinan penyalahgunaan, sebuah [Safety Case](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases) akan muncul di `gs://YOUR_BUCKET/review-cases/`. Tanggapi dalam 7 hari kalender, atau [Anthropic dapat mengambil tindakan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases#enforcement). Untuk menanggapi:

1. [Selidiki Safety Case tersebut](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases#investigate).
2. Simpan [file respons](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-case-files#response-file) di bucket yang sama, di `gs://YOUR_BUCKET/review-responses/CASE_ID.json`, dengan `CASE_ID` adalah `id` Safety Case tersebut.

Claude Models on Google Cloud (Google managed) berbeda dari halaman yang ditautkan dalam tiga hal:

* Path-nya adalah yang ditunjukkan di sini, tanpa ID organisasi.
* ID Safety Case adalah UUID yang tidak diawali dengan `rvc_`.
* API Safety Cases tidak tersedia.

## Jaga agar akses tetap berfungsi

Semua pelanggan akhir di proyek Anda berbagi bucket dan kunci proyek tersebut untuk setiap region. Jika salah satunya tidak tersedia, hal itu memengaruhi setiap pelanggan akhir yang menggunakannya, tetapi tidak memengaruhi pihak lain.

* **Bucket tidak tersedia:** Pulihkan akses dan segera beri tahu tim akun Anda. Setelah masa tenggang hingga 24 jam, permintaan pelanggan akhir tersebut ke [model yang dicakup EFS](https://docs.cloud.google.com/gemini/platform/models/partner-models/claude/enterprise-frontier-safeguards) akan ditolak. Catatan yang tidak dapat ditulis dalam 72 jam akan hilang.
* **Kunci tidak tersedia:** Dalam waktu sekitar satu jam, permintaan pelanggan akhir tersebut ke model Claude mana pun dapat ditolak, hingga kunci berfungsi kembali.

### Ganti bucket atau kunci

<Warning>
  Setelah Anda mengganti kunci atau bucket, [jaga agar yang lama tetap berfungsi](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform#keep-an-old-key-or-bucket-working) hingga kedaluwarsa. Anthropic masih memerlukannya untuk data yang sudah disimpan.
</Warning>

Untuk mengganti bucket:

1. Tanggapi Safety Cases yang masih terbuka di bucket tersebut dan tunggu hingga ditutup.
2. Tambahkan blok modul dan output kedua ke `main.tf` dengan nama baru, lalu [jalankan perintah Terraform lagi](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#create-buckets).
3. [Siapkan notifikasi bucket baru](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#set-up-notifications).
4. [Masuk sebagai admin](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#sign-in) dan [simpan bucket baru](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#save-buckets-and-keys).

Untuk mengganti kunci, [buat kunci lain](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#create-key) dan simpan dengan cara yang sama.

## Kasus khusus

Onboarding berubah dalam kasus-kasus berikut:

| Kasus | Yang harus dilakukan |
| ----- | ----- |
| Pelanggan akhir sudah memiliki profil pengguna | [Tandai profil tersebut sebagai memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer) alih-alih membuat yang baru. |
| Mereka [membeli akses API dari Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#decide-who-gets-a-profile) | Buat profil mereka dengan `access_type` (java, php: `accessType`; csharp, go: `AccessType`) diatur ke `passthrough`. |
| Mereka menyediakan Claude kepada pelanggan mereka sendiri | Ikuti [aturan kelayakan pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules). |
| Mereka memerlukan bucket sendiri | Ikuti [Jika pelanggan akhir memegang kunci dan bucket](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#end-customer-keys-and-buckets). |
| Orang yang menggunakan produk Anda tidak dapat memberikan prompt ke model | Ikuti [aturan untuk produk tersebut](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#if-your-end-users-cant-prompt-the-model). |

### Jika Anda menggunakan berbagi terbatas domain atau VPC Service Controls

Berbagi terbatas domain dan VPC Service Controls dapat memblokir penyiapan. Jika Anda menggunakan salah satunya, bicarakan terlebih dahulu dengan tim akun Anthropic Anda. Tim akun Google Cloud Anda juga dapat membantu.

Perimeter VPC Service Controls harus mengizinkan akun layanan EFS. Akun-akun tersebut tercantum di `cms-setup/accounts.tf` di [modul Terraform](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#get-approved), serta dalam perintah untuk [menautkan proyek](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#link-projects) dan [memberikan akses ke kunci Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#create-key).

### Jika permintaan tidak boleh menggunakan EFS

Pada [model yang dicakup EFS](https://docs.cloud.google.com/gemini/platform/models/partner-models/claude/enterprise-frontier-safeguards), proyek EFS Anda menolak permintaan tanpa profil aktif. Gunakan proyek lain untuk lalu lintas Anda sendiri dan untuk pelanggan akhir tanpa EFS.

### Jika pelanggan akhir memegang kunci dan bucket

Mintalah langkah lengkapnya kepada tim akun Anda terlebih dahulu. Anda mengatur kunci dan bucket pada profil pengguna pelanggan akhir dengan API kontrol data, yang masih dalam tahap beta. Safety Cases mereka akan masuk ke bucket mereka.

Aturan berikut berlaku saat pelanggan akhir memegang kunci dan bucket mereka sendiri:

* **Sebelum Anda mengatur kunci atau bucket:** Pelanggan akhir membuktikan bahwa mereka memiliki proyek Google Cloud yang menampungnya, dan Anthropic menyetujui pelanggan akhir tersebut. Sebelum itu, pengaturannya akan mengembalikan error 400.
* **Proyek yang mengirim permintaan:** Jangan gunakan proyek tempat Anda menyimpan pengaturan bucket Anda. Mintalah tim akun Anda untuk menyiapkan proyek yang mengirim permintaan Messages API pelanggan akhir. Proyek tersebut tidak boleh memiliki bucket EFS yang diatur, dan tidak ada organisasi lain yang boleh menggunakannya untuk EFS. Jika tidak, permintaan mungkin gagal, atau data pelanggan akhir mungkin tidak pernah sampai ke bucket mereka.
* **Proyek yang menampung bucket:** Sebuah proyek hanya dapat menampung bucket EFS untuk satu organisasi, dan bucket yang Anda atur pada profil dihitung sebagai milik Anda. Jika organisasi lain pernah memiliki bucket EFS di sana dalam 33 hari terakhir, minta pelanggan akhir menggunakan proyek terpisah. Organisasi tersebut mungkin milik pelanggan akhir sendiri atau milik platform lain.

<Warning>
  Setelah Anda mengganti, menghapus, atau menonaktifkan pengaturan kunci atau bucket melalui API ini, pemegang kunci atau bucket tersebut harus menjaganya tetap berfungsi di Google Cloud. Anthropic masih memerlukannya untuk data yang sudah disimpan. [Menjaga kunci atau bucket lama tetap berfungsi](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform#keep-an-old-key-or-bucket-working) menjelaskan berapa lama.
</Warning>

Untuk memperbarui pengaturan, gunakan kredensial pengguna atau akun layanan yang memiliki peran admin di organisasi Anthropic Anda. [Referensi API](https://platform.claude.com/docs/id/api/beta/user_profiles/providers/google/data_controls) berisi panggilan-panggilannya. Jika panggilan tersebut mengembalikan error 404, tanyakan kepada tim akun Anda.

## Selengkapnya tentang EFS untuk pelanggan Anda

<CardGroup cols={2}>
  <Card title="Menawarkan EFS kepada pelanggan Anda" icon="shield" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms">
    Cara kerja EFS untuk pelanggan Anda.
  </Card>

  <Card title="Lacak status persetujuan" icon="sliders" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#respond-to-status-changes">
    Ketahui kapan persetujuan pelanggan akhir berubah.
  </Card>

  <Card title="Gunakan daftar kelayakan terbaru" icon="list" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#check-for-new-versions">
    Arti versi baru bagi pelanggan akhir Anda.
  </Card>

  <Card title="Mengakhiri EFS untuk pelanggan" icon="lock" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-offboard#remove-a-mark">
    Pindahkan lalu lintas mereka dan hapus tanda kelayakan.
  </Card>
</CardGroup>
