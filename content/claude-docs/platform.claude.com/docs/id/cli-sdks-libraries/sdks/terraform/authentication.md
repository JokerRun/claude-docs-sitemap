---
source: platform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication
fetched_at: 2026-12-19T02:10:55.234426Z
sha256: 1edea81198b54847d7c0c3918c4ade8b28871892008435fac4849009fa4167db
---

---
title: Mengautentikasi provider Terraform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication
description: Berikan kredensial kepada provider Terraform di pipeline atau di terminal, dan gunakan lebih dari satu identitas.
---

Sebelum Anda menyiapkan kredensial, periksa [Kredensial untuk setiap resource](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#credentials-for-each-resource) untuk mengetahui scope yang dibutuhkan sumber daya Anda. Gunakan [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation) untuk pipeline dan otomatisasi lainnya. Gunakan profil `ant auth login` saat Anda menjalankan Terraform sendiri di terminal. Blok provider dan kredensial di halaman ini ditujukan untuk Claude API, kecuali yang ada di bagian [Platform cloud](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#cloud-platforms).

## Menjalankan Terraform dari pipeline

1. [Siapkan federasi](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#set-up-federation) untuk membuat akun layanan, issuer, dan aturan. Untuk membuat ketiganya dengan Terraform sebagai gantinya, masuklah terlebih dahulu dengan `ant auth login --profile admin --scope org:admin`. Kemudian terapkan [Contoh: workspace dan identitas CI sebuah tim](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#example-a-teams-workspace-and-ci-identity) sekali di terminal.
2. Di dalam job, simpan token identitas workload ke sebuah file. Panduan untuk [penyedia identitas](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#identity-providers) Anda menunjukkan dari mana token tersebut berasal.
3. Tulis [profil federasi](https://platform.claude.com/docs/id/manage-claude/wif-reference#federation-profile-example) yang menyebutkan aturan, akun layanan, organisasi, dan file token Anda. Jika aturan mencakup semua workspace atau lebih dari satu workspace, pengaturan `workspace_id` di file profil menyebutkan workspace yang akan digunakan. Simpan sebagai `configs/<name>.json` di [direktori konfigurasi](https://platform.claude.com/docs/id/manage-claude/wif-reference#configuration-directory).
4. Atur `ANTHROPIC_PROFILE` ke `<name>`.

Jika job atau shell Anda mengekspor `ANTHROPIC_API_KEY` atau `ANTHROPIC_AUTH_TOKEN`, hapus variabel tersebut dari job atau shell. Kecuali blok provider mengatur `profile`, variabel yang telah diatur akan mengalahkan profil, dan provider tidak menampilkan peringatan apa pun.

Gunakan profil alih-alih [variabel lingkungan federasi](https://platform.claude.com/docs/id/manage-claude/wif-reference#environment-variables), atau `terraform apply` akan gagal di GitHub Actions. `terraform apply` terhubung dua kali, sekali untuk plan dan sekali untuk apply. Secara default, API hanya menerima token identitas GitHub Actions satu kali (lihat [verifikasi JWT](https://platform.claude.com/docs/id/manage-claude/wif-reference#jwt-verification)), sehingga koneksi kedua memerlukan token akses yang disimpan oleh profil.

## Menjalankan Terraform di terminal

Di terminal, jalankan [`ant auth login`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#interactive-login). Setiap login menjadikan profilnya sebagai profil aktif, sehingga provider menemukannya tanpa perlu mengatur variabel apa pun. Variabel yang muncul lebih awal dalam [urutan pencarian](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#credential-lookup-order), seperti `ANTHROPIC_API_KEY`, akan mengalahkan login, jadi hapus variabel tersebut.

Jika Anda tidak dapat menggunakan federasi maupun login, lihat [Autentikasi](https://platform.claude.com/docs/id/manage-claude/authentication) untuk cara lain mengautentikasi.

## Menyematkan provider ke satu kredensial

Untuk urutan provider mencari kredensial, lihat [Urutan pencarian kredensial](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#credential-lookup-order).

Agar konfigurasi selalu menggunakan satu profil, atur `profile` di blok provider. Blok tersebut kemudian mengabaikan semua kredensial lain di lingkungan.

Jangan menulis kunci atau token di blok provider, karena apa pun yang Anda tulis di sana juga akan berakhir di file plan.

## Kredensial organisasi

Di Claude API, [profil Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/wif-reference#profile-configuration-file) dapat mengelola [sumber daya organisasi](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#organization-resources), dalam batas yang dijelaskan di [Izin dan batasan](https://platform.claude.com/docs/id/manage-claude/wif-admin-api#permissions-and-constraints). Aturan federasi profil tersebut harus memberikan scope `org:admin`, dan harus menargetkan akun layanan yang `organization_role`-nya adalah `admin`. `developer`, nilai default-nya, tidak cukup. Buat aturan `org:admin` di Claude Console, seperti yang dijelaskan di [Bootstrap workload untuk mengelola WIF](https://platform.claude.com/docs/id/manage-claude/wif-admin-api#bootstrap-a-workload-to-manage-wif).

Di terminal, admin organisasi dapat masuk dengan `ant auth login --profile admin --scope org:admin` (lihat [Akses admin](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#admin-access)). Hal itu menjadikan `admin` sebagai profil aktif. Untuk beralih kembali, jalankan `ant profile activate default`.

Jangan simpan kredensial admin organisasi berumur panjang di runner bersama. Provisioner, sumber data eksternal, dan provider lain dalam konfigurasi yang sama dapat membaca kredensial dari lingkungan.

### Contoh: workspace dan identitas CI sebuah tim

Contoh ini didasarkan pada [`organization/federated-ci`](https://github.com/anthropics/terraform-provider-anthropic/tree/main/examples/organization/federated-ci) di repositori provider. Contoh ini menyiapkan sebuah tim: sebuah workspace, akun layanan dengan peran developer di sana, issuer federasi, dan aturan federasi. Issuer dan aturan tersebut memungkinkan alur kerja GitHub Actions tim bertindak sebagai akun layanan, tanpa kredensial yang disimpan.

Deklarasikan dan atur variabel `github_repository_id` dan `github_repository_owner_id` sebagai string yang berisi ID numerik repositori GitHub tim dan pemiliknya. Untuk menemukan kedua ID tersebut, jalankan `gh api repos/example-org/research-agents --jq '.id, .owner.id'`, dengan mengganti `example-org/research-agents` dengan nama lengkap repositori Anda. Perintah tersebut mencetak ID repositori, lalu ID pemiliknya.

Blok sumber daya dalam contoh ini menggunakan blok provider default, jadi masuklah dengan `ant auth login --profile admin --scope org:admin` sebelum Anda menerapkannya. Anda memerlukan blok beralias dari [Mengelola sumber daya organisasi dan workspace secara bersamaan](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#manage-organization-and-workspace-resources-together) hanya jika konfigurasi Anda juga mengelola [resource Managed Agents](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#managed-agents-resources) di workspace yang sudah ada. Untuk workspace yang dibuat oleh Terraform, lihat [Menggunakan workspace yang dibuat oleh Terraform](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#use-a-workspace-that-terraform-creates).

Jika organisasi Anda sudah memiliki issuer untuk GitHub Actions, jangan membuat yang baru. Bawa issuer tersebut ke dalam pengelolaan Terraform seperti yang dijelaskan di [Mengimpor sumber daya yang sudah ada](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/operations#import-existing-resources), dan atur `name` ke nama yang dimilikinya. Jika issuer tersebut mendukung aturan dengan scope `org:admin`, lakukan setiap perubahan selanjutnya pada issuer di Claude Console.

Tambahkan blok sumber daya berikut ke konfigurasi dari [Menambahkan blok provider](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform#add-the-provider-block):

```hcl
resource "anthropic_workspace" "research" {
  name = "research"
}

resource "anthropic_service_account" "ci" {
  name        = "research-ci"
  description = "Deploys the research team's agents from CI."

  # Mengganti nama akan menggantikan akun, dan API tidak akan mengarsipkan akun lama selama
  # aturan federasi di bagian selanjutnya dari contoh ini masih menargetkannya.
  lifecycle {
    create_before_destroy = true
  }
}

resource "anthropic_workspace_service_account" "ci" {
  workspace_id       = anthropic_workspace.research.id
  service_account_id = anthropic_service_account.ci.id
  workspace_role     = "workspace_developer"
}

# Issuer OIDC milik GitHub. Kunci penandatanganannya berasal dari OIDC discovery.
resource "anthropic_federation_issuer" "github" {
  name       = "github-actions"
  issuer_url = "https://token.actions.githubusercontent.com"
}

# Aturan ini berlaku ketika push ke branch main repositori memulai run
# alur kerja. Run tersebut menukar token OIDC-nya dengan token akses berumur pendek
# yang bertindak sebagai akun layanan di workspace. Aturan ini mencocokkan
# claim, bukan subject token, karena GitHub Actions menulis subject
# dalam lebih dari satu format.
resource "anthropic_federation_rule" "deploy" {
  name      = "research-deploy"
  issuer_id = anthropic_federation_issuer.github.id
  match = {
    claims = {
      repository_id       = var.github_repository_id
      repository_owner_id = var.github_repository_owner_id
      ref                 = "refs/heads/main"
      event_name          = "push"
    }
  }
  oauth_scope = "workspace:developer"
  target = {
    service_account = { service_account_id = anthropic_service_account.ci.id }
  }
  workspace_id = anthropic_workspace.research.id
}

# Alur kerja melakukan autentikasi dengan aturan ini.
output "federation_rule_id" {
  value = anthropic_federation_rule.deploy.id
}
```

Akun layanan hanyalah sebuah identitas. Apa yang dapat dilakukannya berasal dari keanggotaan workspace-nya dan dari aturan federasi yang menargetkannya. Sebuah token hanya mendapatkan apa yang diizinkan oleh `oauth_scope` aturan sekaligus `organization_role` akun layanan. `organization_role` adalah argumen opsional yang mengatur peran akun di organisasi. Contoh ini tidak mengaturnya, sehingga akun mendapatkan nilai default, yaitu `developer`. Untuk detailnya, lihat [Batas izin](https://platform.claude.com/docs/id/manage-claude/wif-reference#permission-boundaries).

Untuk menjalankan Terraform dari alur kerja tim, ikuti langkah-langkah di [Menjalankan Terraform dari pipeline](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#run-terraform-from-a-pipeline). Scope aturan tersebut adalah `workspace:developer`, sehingga alur kerja itu dapat mengelola sumber daya di dalam workspace, tetapi tidak dapat mengelola sumber daya organisasi seperti yang ada dalam contoh ini.

### Mengelola sumber daya organisasi dan workspace secara bersamaan

Berikan setiap blok provider hanya akses yang dibutuhkannya. [Kredensial untuk setiap resource](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#credentials-for-each-resource) menunjukkan kredensial mana yang diterima setiap sumber daya. Untuk mengelola sumber daya organisasi dan [resource Managed Agents](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#managed-agents-resources) dalam satu konfigurasi, gunakan dua blok provider:

* Blok provider default dari [Menambahkan blok provider](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform#add-the-provider-block) tidak memiliki alias. Setiap sumber daya tanpa baris `provider` menggunakan blok ini. Di terminal, blok ini menggunakan profil aktif, jadi jadikan profil tersebut sebagai login workspace. Jalankan `ant profile activate default`. Jika Anda tidak memiliki profil bernama `default`, jalankan `ant auth login --profile default` sebagai gantinya.
* Blok kedua memiliki alias, dan argumen `profile`-nya menyebutkan profil tingkat organisasi. Blok ini tidak dapat mengatur `workspace_id`. Setiap sumber daya atau sumber data organisasi menyebutkan blok ini di baris `provider`-nya.

Contoh ini menunjukkan blok kedua, dan sebuah sumber daya yang menggunakannya:

```hcl
# Profil dari `ant auth login --profile admin --scope org:admin`.
provider "anthropic" {
  alias           = "admin"
  organization_id = var.organization_id
  profile         = "admin"
}

resource "anthropic_workspace" "research" {
  provider = anthropic.admin
  name     = "research"
}
```

Resource Managed Agents pada blok default ditempatkan di workspace tempat kredensialnya bertindak. Workspace tersebut harus sudah ada sebelum Anda membuat plan. Untuk workspace yang dibuat oleh Terraform, lihat [Menggunakan workspace yang dibuat oleh Terraform](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#use-a-workspace-that-terraform-creates).

## Menggunakan workspace yang dibuat oleh Terraform

Untuk mengelola [resource Managed Agents](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#managed-agents-resources) di workspace yang dibuat oleh Terraform, gunakan dua konfigurasi. Satu `terraform apply` tidak dapat sekaligus membuat workspace dan mengelola sumber daya tersebut, karena provider mengautentikasi sebelum membuat plan, dan kredensial menentukan workspace-nya. Konfigurasi pertama membuat workspace dan aturan federasi untuknya, seperti yang dilakukan [Contoh: workspace dan identitas CI sebuah tim](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#example-a-teams-workspace-and-ci-identity). Konfigurasi kedua berjalan dengan kredensial untuk workspace tersebut.

Atur `workspace_id` di blok provider konfigurasi kedua, sehingga provider berhenti jika kredensial bertindak di workspace lain. Untuk kunci pribadi atau kunci akun layanan yang memiliki scope organisasi, `workspace_id` yang menentukan workspace-nya, bukan kredensial.

## Beberapa identitas

Untuk bekerja sebagai lebih dari satu identitas dalam satu konfigurasi, berikan setiap identitas tambahan blok provider beraliasnya sendiri. Sebuah sumber daya kemudian memilih blok dengan `provider`, dan sebuah modul dengan `providers`:

```hcl
# Identitas 1: apa pun yang disediakan lingkungan, seperti profil federasi
# di ANTHROPIC_PROFILE atau profil `ant auth login` yang aktif.
provider "anthropic" {
  organization_id = var.organization_id
}

# Identitas 2: hanya profil `ant auth login --profile research`,
# tidak ada yang lain, di organisasi yang berbeda.
provider "anthropic" {
  alias           = "research"
  organization_id = var.research_organization_id
  profile         = "research"
}

module "research" {
  source    = "./modules/research"
  providers = { anthropic = anthropic.research }
}
```

Contoh [`managed-agents/multiple-identities`](https://github.com/anthropics/terraform-provider-anthropic/tree/main/examples/managed-agents/multiple-identities) di repositori provider menunjukkan pola lengkapnya, termasuk sebuah modul yang digunakan dua kali.

Setelah `ant auth login --profile research`, blok pertama juga menggunakan profil research, kecuali ada variabel lingkungan yang muncul lebih awal dalam [urutan pencarian](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#credential-lookup-order). Profil tersebut milik organisasi yang berbeda, sehingga provider berhenti dengan error sebelum plan atau apply apa pun. Untuk beralih kembali, jalankan `ant profile activate default`.

## Menyematkan aturan federasi ke workload-nya

* Cocokkan berdasarkan `claims` yang mengidentifikasi workload, seperti repositori, pemiliknya, branch atau environment, dan event yang memulai run. Utamakan claim yang berisi ID daripada nama, karena seseorang dapat menggunakan kembali sebuah nama setelah penggantian nama atau penghapusan.
* Beberapa issuer melayani banyak pelanggan, seperti issuer dari layanan CI yang di-hosting. Di sana, setiap aturan harus menyebutkan organisasi, proyek, atau repositori Anda sendiri di platform tersebut. Jika tidak, aturan tersebut akan menerima token dari setiap pelanggan issuer itu.
* API menolak aturan semacam itu pada issuer bersama tertentu, seperti GitHub Actions dan GitLab.com. Jangan mengandalkan pemeriksaan tersebut untuk issuer lain. Di GitHub Actions, gunakan claim `repository_id` untuk mengidentifikasi repositori Anda.
* Gunakan `subject_prefix` jika issuer Anda selalu menulis subject dalam format yang sama. Prefiks tersebut harus menyebutkan organisasi atau proyek Anda, serta branch atau environment. Tanpa `*` di akhir, `subject_prefix` harus sama dengan keseluruhan subject.
* Atur `audience` hanya jika workload Anda mencetak token dengan audience kustom.
* Utamakan `workspace_id` daripada `applies_to_all_workspaces`, kecuali aturan tersebut harus berlaku untuk setiap workspace di organisasi.
* Biarkan issuer menemukan kunci penandatanganannya melalui OIDC discovery. Hindari mengatur kunci inline di atribut `jwks` issuer. Kunci inline hanya dirotasi saat Anda mengubah konfigurasi.

Untuk cara kerja setiap field pencocokan, lihat [Semantik pencocokan aturan](https://platform.claude.com/docs/id/manage-claude/wif-reference#rule-matching-semantics).

Melalui API, `oauth_scope` sebuah aturan hanya dapat berupa `workspace:developer` atau `workspace:inference`. Kelola aturan dengan scope lain, seperti `org:admin`, di Claude Console. Lihat [Izin dan batasan](https://platform.claude.com/docs/id/manage-claude/wif-admin-api#permissions-and-constraints).

Atur `issuer_id` dan `target.service_account.service_account_id` sebuah aturan melalui referensi, seperti pada `issuer_id = anthropic_federation_issuer.github.id`, bukan sebagai string literal. Dengan begitu, Terraform menghancurkan aturan sebelum issuer atau akun layanan. API tidak dapat mengarsipkan issuer atau akun layanan selama masih ada aturan yang belum diarsipkan yang merujuk kepadanya.

## Platform cloud

Untuk mengelola sumber daya di platform cloud, atur `platform` di blok provider. [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs) mencantumkan setiap argumen. Untuk sumber daya setiap platform, lihat [Resource di setiap platform cloud](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#resources-on-each-cloud-platform).

### Claude Platform on AWS

Buat workspace pertama Anda di AWS Console. Untuk menemukan ID-nya, lihat [Mendapatkan ID workspace Anda](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#obtain-your-workspace-id). Atur `aws_region` ke [region AWS workspace](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#workspace-scoping).

Semua argumen berikut wajib diisi:

```hcl
provider "anthropic" {
  platform       = "aws"
  aws_region     = "us-west-2"
  aws_account_id = "123456789012"
  workspace_id   = "wrkspc_01AbCdEf23GhIj"
}
```

Provider menandatangani permintaan dengan kredensial AWS dari [rantai penyedia kredensial AWS default](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#sig-v4-authentication), atau dari profil di `aws_profile`. Provider berhenti kecuali kredensial tersebut milik akun di `aws_account_id`. Kredensial tersebut juga memerlukan izin di [kebijakan IAM](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#iam-policies).

`anthropic_workspace` membuat workspace di `aws_region` milik blok tersebut. Untuk menggunakan workspace itu, terapkan sumber daya tersebut dalam satu konfigurasi. Kemudian masukkan ID workspace ke blok provider konfigurasi kedua.

### Claude Models on Google Cloud (Anthropic managed)

Gunakan Default Workspace, atau [buat workspace lain](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#workspaces) di Claude Console atau dengan `anthropic_workspace` dalam konfigurasi terpisah. Untuk menemukan ID sebuah workspace, lihat [Menemukan ID workspace Anda](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#find-your-workspace-id).

Semua argumen berikut wajib diisi:

```hcl
provider "anthropic" {
  platform             = "google_cloud"
  google_cloud_project = "my-project-id"
  workspace_id         = "wrkspc_01AbCdEf23GhIj"
}
```

Provider mengautentikasi dengan [Application Default Credentials](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#authentication). Akun di baliknya memerlukan [peran IAM](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles) pada proyek. Sumber daya yang bertindak pada seluruh organisasi Anda, seperti `anthropic_external_key` dan `anthropic_workspace`, memerlukan `roles/claude.admin`.

### Claude Managed Agents on Amazon Bedrock

Untuk menyiapkan akun AWS Anda, lihat [Claude Managed Agents untuk Amazon Bedrock](https://platform.claude.com/docs/id/managed-agents/amazon-bedrock#set-up-your-aws-account). Atur `aws_region` ke salah satu [region AWS tempat Claude Managed Agents tersedia](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#claude-managed-agents-regions).

Semua argumen berikut wajib diisi kecuali `workspace_id`:

```hcl
provider "anthropic" {
  platform       = "bedrock"
  aws_region     = "us-east-1"
  aws_account_id = "123456789012"
  workspace_id   = "proj_01AbCdEf23GhIj"
}
```

`workspace_id` menyebutkan proyek Amazon Bedrock: `default`, atau ID yang diawali dengan `proj_`. Nilai default-nya adalah `default`, dan provider tidak memeriksa apakah proyek tersebut ada. Provider tidak membuat peran IAM atau proyek Amazon Bedrock.

Provider menandatangani permintaan dengan kredensial AWS dari rantai penyedia kredensial AWS default, atau dari profil di `aws_profile`. Provider berhenti kecuali kredensial tersebut milik akun di `aws_account_id`. Hapus `AWS_BEARER_TOKEN_BEDROCK`: Claude Managed Agents tidak menerima kunci API Amazon Bedrock, sehingga provider berhenti jika variabel tersebut diatur.

Jika akun AWS Anda tidak memiliki Claude Managed Agents di `aws_region`, run yang membaca atau menghapus sebuah sumber daya akan berhenti dengan `Cannot tell whether the resource exists`. Hal yang sama terjadi jika proyek tersebut tidak ada. Dalam kedua kasus, sumber daya tersebut tetap berada di state. Periksa `aws_region` dan `workspace_id`, lalu jalankan kembali perintah tersebut. Jalankan `terraform state rm` hanya jika sumber daya tersebut sudah tidak ada.

Argumen berikut tidak tersedia di platform ini:

* `organization_id`
* `profile`
* `api_key`
* `auth_token`
* `base_url`
