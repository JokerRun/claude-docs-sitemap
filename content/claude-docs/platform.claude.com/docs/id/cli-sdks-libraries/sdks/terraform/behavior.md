---
source: platform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 619bf650aff2a0439ff0c78a5655afae7c0ea757e39863b52c01f9b50a172a6c
---

---
title: Cara kerja provider Terraform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior
description: "Fakta yang perlu dicari tentang provider Terraform Anthropic: tempat provider menemukan kredensial, apa yang dilakukan destroy, dan apa yang disimpan dalam state."
---

## Urutan pencarian kredensial

Provider menggunakan kredensial pertama yang ditemukannya, dengan urutan berikut:

1. `profile`, `api_key`, atau `auth_token` di blok provider.
2. Variabel lingkungan `ANTHROPIC_API_KEY`.
3. Variabel lingkungan `ANTHROPIC_AUTH_TOKEN`.
4. Profil yang dinamai oleh `ANTHROPIC_PROFILE`.
5. [Variabel lingkungan federasi](https://platform.claude.com/docs/id/manage-claude/wif-reference#environment-variables).
6. Profil aktif.

## Penyematan organisasi

Di Claude API, setiap blok provider memerlukan `organization_id`. Platform cloud menggunakan argumen lain, seperti yang dijelaskan di [Platform cloud](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#cloud-platforms). Temukan ID tersebut di halaman [Pengaturan organisasi](https://platform.claude.com/settings/organization) di Claude Console, atau di output `ant auth status`.

Sebelum merencanakan atau menerapkan apa pun, provider memastikan bahwa kredensialnya milik organisasi tersebut, dan berhenti jika tidak:

```text wrap
the configured credentials belong to organization 11111111-..., but the
provider is pinned to organization_id = 00000000-...; refusing to plan or
apply. Use credentials for that organization or update organization_id
```

Jika Anda beralih organisasi, provider dapat berhenti dengan `Resource belongs to another organization`, tetapi jika plan akan membuat resource kembali, menerapkannya akan meninggalkan resource asli di luar Terraform.

Provider membaca argumen `organization_id` dan `workspace_id` miliknya hanya dari blok provider. [Variabel lingkungan federasi](https://platform.claude.com/docs/id/manage-claude/wif-reference#environment-variables) `ANTHROPIC_ORGANIZATION_ID` dan `ANTHROPIC_WORKSPACE_ID`, serta pengaturan dengan nama yang sama di file profil, merupakan milik kredensial. `workspace_id` milik profil, misalnya, menamai workspace tempat Anda masuk.

## Penyematan workspace

`workspace_id` bersifat opsional di Claude API, dan juga memeriksa workspace:

```hcl
provider "anthropic" {
  organization_id = "00000000-0000-0000-0000-000000000000"
  workspace_id    = "wrkspc_00000000000000000000000"
}
```

Temukan ID tersebut di bawah [Workspaces di Claude Console](https://platform.claude.com/settings/workspaces).

Kredensial menentukan workspace tempat provider bertindak, dan `workspace_id` hanya memeriksanya. Jika kredensial bertindak di workspace yang berbeda, provider berhenti dengan error. Pengecualiannya adalah [kunci pribadi atau kunci akun layanan](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) dengan cakupan organisasi, yang bertindak di workspace yang disebutkan oleh `workspace_id`. Jika kunci tersebut tidak dapat menggunakan workspace itu, provider berhenti dengan error.

Workspace tempat kredensial bertindak bergantung pada jenisnya dan [scope OAuth](https://platform.claude.com/docs/id/manage-claude/wif-reference#oauth-scopes)-nya:

| Kredensial | Workspace tempat kredensial bertindak |
| ----- | ----- |
| Profil federasi, kecuali satu-satunya cakupannya adalah `org:admin` | Workspace dari aturannya. Jika aturan mencakup semua workspace atau lebih dari satu, workspace di pengaturan `workspace_id` milik file profil itu sendiri, bukan milik blok provider. |
| Login, kecuali satu-satunya cakupannya adalah `org:admin` | Workspace yang Anda pilih saat masuk. Jika tidak, workspace default organisasi. Untuk menggunakan workspace lain, lihat [Beralih antar workspace](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#switch-between-workspaces). |
| [Kunci API pengembang](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) dengan cakupan workspace | Workspace yang menjadi cakupannya. |
| Token federasi atau login yang satu-satunya cakupannya adalah `org:admin` | Tidak ada. |
| Kunci Admin API | Tidak ada. |

Kredensial di dua baris terakhir adalah kredensial tingkat organisasi. Blok yang menggunakan salah satunya tidak dapat menetapkan `workspace_id`.

Beberapa [kunci pribadi dan kunci akun layanan](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) memiliki cakupan organisasi, bukan satu workspace. Provider memperlakukan kunci semacam itu sebagai kredensial tingkat organisasi kecuali blok menetapkan `workspace_id`. Dengan `workspace_id`, kunci tersebut juga dapat mengelola [resource organisasi yang menerimanya](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#credentials-for-each-resource).

Login yang hanya memiliki `org:admin` tidak terikat pada workspace. Token federasi yang hanya memiliki cakupan tersebut terikat pada satu workspace, tetapi Anda tidak dapat menyematkannya dengan `workspace_id`. Agar token semacam itu dapat mengelola [webhook organisasi](https://platform.claude.com/docs/id/manage-claude/organization-webhooks#before-you-begin), workspace tersebut harus merupakan [workspace default](https://platform.claude.com/docs/id/manage-claude/workspaces#how-workspaces-work) organisasi Anda. Baris pertama tabel menjelaskan bagaimana token federasi mendapatkan workspace-nya.

## Resource dan apa yang dilakukan `terraform destroy`

Untuk argumen dan atribut setiap resource, lihat halaman referensinya di [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs). Provider memiliki lebih banyak jenis resource daripada yang dibahas dalam dokumentasi ini, dan Registry mencantumkan semuanya. Beberapa resource memiliki [perlindungan penghapusan](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#deletion-protection), yang aktif secara default. Selama perlindungan tersebut aktif, `terraform destroy` berhenti dengan error alih-alih melakukan apa yang dijelaskan dalam tabel-tabel berikut.

### Resource organisasi

Resource organisasi mengelola [workspace](https://platform.claude.com/docs/id/manage-claude/workspaces) organisasi Anda beserta anggotanya, [akun layanan dan aturan federasi](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation)-nya, [kunci enkripsi](https://platform.claude.com/docs/id/manage-claude/cmek)-nya, dan [tujuan OpenTelemetry](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api)-nya. Resource ini memanggil [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api). Untuk bagian Admin API lainnya, seperti kunci API pengembang, undangan, dan laporan penggunaan, panggil API tersebut secara langsung. Untuk contoh lengkap, lihat [Contoh: workspace dan identitas CI sebuah tim](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#example-a-teams-workspace-and-ci-identity).

| Resource | `terraform destroy` |
| ----- | ----- |
| `anthropic_workspace` | Mengarsipkan workspace beserta kunci API pengembang di dalamnya secara permanen. |
| `anthropic_workspace_member` | Menghapus pengguna dari workspace. |
| `anthropic_service_account` | Mengarsipkan akun layanan secara permanen. |
| `anthropic_workspace_service_account` | Menghapus akun layanan dari workspace. Di [workspace default](https://platform.claude.com/docs/id/manage-claude/workspaces#how-workspaces-work), destroy hanya mengembalikan peran akun ke `workspace_user`. |
| `anthropic_federation_issuer` | Mengarsipkan issuer secara permanen. |
| `anthropic_federation_rule` | Mengarsipkan aturan secara permanen. |
| `anthropic_federation_rule_workspace` | Menonaktifkan aturan di workspace tersebut. Aturan dengan `applies_to_all_workspaces` yang ditetapkan ke `true` tetap aktif di sana, seperti yang dijelaskan di [Aturan federasi](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#federation-rules). |
| `anthropic_external_key` | Menghapus konfigurasi kunci, tetapi hanya selama tidak ada workspace, diarsipkan atau tidak, yang menggunakan kunci tersebut. Melampirkan kunci ke workspace bersifat satu arah. Untuk berhenti mengelola kunci, gunakan blok `removed` dengan `lifecycle { destroy = false }`. |
| `anthropic_telemetry_destination` | Menghapus tujuan. |

Gunakan `anthropic_workspace_member` untuk orang dengan peran organisasi seperti user atau developer. Admin dan anggota penagihan organisasi sudah memiliki peran di setiap workspace. API menolak penambahan mereka ke workspace maupun penghapusan mereka dari workspace.

Resource `anthropic_beta_claude_tag_*` mengelola Claude Tag di Slack untuk organisasi Claude Enterprise. Resource ini menggunakan kunci Admin API Enterprise, bukan kredensial di bawah [Kredensial untuk setiap resource](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#credentials-for-each-resource). Berikan resource ini konfigurasi atau blok provider tersendiri, yang disematkan ke organisasi Claude Enterprise. Jika blok provider lain berbagi konfigurasi tersebut, tetapkan `profile` di masing-masing blok. Jika tidak, blok-blok tersebut berisiko mengambil kunci Admin API Enterprise dari `ANTHROPIC_API_KEY` (lihat [Beberapa identitas](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#multiple-identities)). Lihat [Mengelola Claude Tag dengan Terraform](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform).

### Resource Managed Agents

Resource ini menyiapkan Claude Managed Agents di workspace tempat provider bertindak. Anda membuatnya sekali, dan resource tersebut bertahan di seluruh sesi. Untuk konsepnya, lihat [ikhtisar Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview).

| Resource | `terraform destroy` | Halaman yang menampilkannya di Terraform |
| ----- | ----- | ----- |
| `anthropic_beta_agent` | Mengarsipkan agent secara permanen, beserta deployment-nya. | [Definisikan agen Anda](https://platform.claude.com/docs/id/managed-agents/agent-setup), [Alat](https://platform.claude.com/docs/id/managed-agents/tools), [Konektor MCP](https://platform.claude.com/docs/id/managed-agents/mcp-connector), [Orkestrasi multiagen](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration) |
| `anthropic_beta_environment` | Menghapus environment. | [Penyiapan environment cloud](https://platform.claude.com/docs/id/managed-agents/environments) |
| `anthropic_beta_vault` | Menghapus vault. | [Autentikasi dengan vault](https://platform.claude.com/docs/id/managed-agents/vaults) |
| `anthropic_beta_vault_credential` | Menghapus kredensial. | [Autentikasi dengan vault](https://platform.claude.com/docs/id/managed-agents/vaults) |
| `anthropic_skill` | Menghapus skill dan semua versinya. | [Skills](https://platform.claude.com/docs/id/managed-agents/skills) |
| `anthropic_beta_memory_store` | Menghapus store. | [Menggunakan memori agen](https://platform.claude.com/docs/id/managed-agents/memory) |
| `anthropic_beta_memory` | Menghapus dokumen. | [Menggunakan memori agen](https://platform.claude.com/docs/id/managed-agents/memory) |
| `anthropic_beta_deployment` | Mengarsipkan deployment secara permanen, yang mengakhiri jadwalnya. | [Deployment terjadwal](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments) |

Setiap jenis `beta_` memanggil API beta. Provider mengirimkan setiap [header beta](https://platform.claude.com/docs/id/api/beta-headers) yang diperlukan oleh setiap panggilan ke API tersebut. Untuk mengirimkan header lain, seperti header yang diperlukan oleh satu argumen, cantumkan header tersebut di argumen `betas` milik jenis tersebut, jika jenis tersebut memilikinya.

## Kredensial untuk setiap resource

Tabel ini menunjukkan kredensial mana yang diterima oleh resource di halaman ini di Claude API.

| Resource | Profil federasi | Login | [Kunci API pengembang](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) dengan cakupan workspace | [Kunci Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api-keys) |
| ----- | ----- | ----- | ----- | ----- |
| [Resource Managed Agents](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#managed-agents-resources) | [Aturan dengan `workspace:developer`](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#run-terraform-from-a-pipeline). Tidak ada cakupan lain yang berfungsi. | Dengan cakupan default, seperti yang dijelaskan di [Menjalankan Terraform di terminal](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#run-terraform-at-a-terminal).<br />`--scope org:admin` menggantikannya. | Ya | Tidak |
| [Resource organisasi](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#organization-resources): workspace, anggota workspace, kunci eksternal, tujuan OpenTelemetry, dan data source pengguna organisasi | [Aturan dengan `org:admin`](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#organization-credentials) | [`--scope org:admin`](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#organization-credentials) | Tidak | Ya, kecuali untuk perubahan pada tujuan OpenTelemetry. |
| [Resource organisasi](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#organization-resources): akun layanan, akun layanan workspace, issuer federasi, aturan federasi, dan workspace aturan federasi | [Aturan dengan `org:admin`](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#organization-credentials) | [`--scope org:admin`](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#organization-credentials) | Tidak | Tidak. Endpoint ini memerlukan token `org:admin`. |

Dalam tabel ini, token dari [variabel lingkungan federasi](https://platform.claude.com/docs/id/manage-claude/wif-reference#environment-variables) dihitung sebagai profil federasi. Token di `ANTHROPIC_AUTH_TOKEN` atau `auth_token` milik blok dihitung sebagai kredensial asal token tersebut.

Login bertindak dengan peran Anda sendiri. Untuk membuat, mengubah, atau menghancurkan agent, deployment, vault, kredensial vault, atau environment, Anda memerlukan setidaknya peran developer. Peran tersebut dapat berada di organisasi atau di workspace tempat login bertindak, dan di workspace tersebut peran Workspace Limited Developer juga memenuhi syarat. Dengan peran yang lebih rendah, seperti user atau billing, Anda dapat membaca resource ini, tetapi API menolak perubahan tersebut. Login tidak memerlukan peran developer untuk memory store dan memori. Untuk skill, login memerlukan setidaknya peran developer, bahkan untuk membacanya. [Kunci pribadi](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) dengan cakupan workspace juga dibatasi oleh peran Anda, termasuk pada skill dan pada pembacaan environment.

Beberapa perubahan memerlukan Claude Console bahkan dengan `org:admin`, seperti mengelola aturan federasi yang memberikan cakupan tersebut. Untuk daftarnya, lihat [Izin dan batasan](https://platform.claude.com/docs/id/manage-claude/wif-admin-api#permissions-and-constraints).

Jika profil federasi atau login Anda tidak memiliki `org:admin`, API mengembalikan “not found” untuk akun layanan, akun layanan workspace, dan resource federasi. Anda mendapatkan jawaban yang sama jika login Anda memiliki `org:admin` tetapi orang pemilik login tersebut bukan lagi admin organisasi. Kunci API justru mendapatkan penolakan yang jelas.

Jika Terraform sudah mengelola salah satu resource tersebut, Terraform tidak dapat mengetahui apakah resource tersebut masih ada. `terraform plan`, `terraform apply`, dan `terraform destroy` berhenti dengan error seperti “Cannot tell whether the resource exists” dan mempertahankan resource di state.

Untuk memperbaiki error tersebut, berikan kredensial dengan `org:admin` kepada blok provider yang mengelola resource tersebut, lalu jalankan perintah lagi. Pengguna atau akun layanan milik kredensial tersebut memerlukan peran admin organisasi. Untuk petunjuknya, lihat [Kredensial organisasi](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#organization-credentials).

[Kunci pribadi atau kunci akun layanan](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) dengan cakupan organisasi tidak dapat mengelola resource Managed Agents melalui provider. Kunci tersebut juga tidak dapat mengelola akun layanan, akun layanan workspace, atau resource federasi. Untuk mengelola workspace, anggota workspace, dan kunci eksternal, pengguna atau akun layanannya memerlukan peran admin organisasi. Kunci tersebut dapat membaca tujuan OpenTelemetry, tetapi tidak dapat membuat, mengubah, atau menghancurkannya. Jika apply mencabut kredensial yang digunakan tujuan di platform observabilitas Anda, kunci tersebut tidak dapat memberikan kredensial baru kepada tujuan. Ekspor tujuan tersebut kemudian akan berhenti.

Batasan pada resource Managed Agents tidak berlaku jika blok provider menetapkan [`workspace_id`](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#workspace-pin).

## Resource di setiap platform cloud

Di Claude Models on Google Cloud (Anthropic managed) dan Claude Platform on AWS, `workspace_id` di blok provider menamai workspace tempat provider bertindak, sebagai pengganti `organization_id`. Workspace tersebut harus sudah ada sebelum Anda menjalankan `terraform plan`. IAM cloud Anda, bukan `workspace_id`, yang menentukan apa yang dapat dijangkau oleh kredensial cloud Anda.

### Claude Platform on AWS

Dari resource dalam tabel-tabel di bawah [Resource dan apa yang dilakukan `terraform destroy`](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#resources-and-what-terraform-destroy-does), Anda dapat menggunakan yang berikut di platform ini, beserta data source yang dimilikinya, jika ada:

* `anthropic_workspace`
* `anthropic_external_key`
* `anthropic_telemetry_destination`
* `anthropic_beta_agent`
* `anthropic_beta_environment`
* `anthropic_beta_vault`
* `anthropic_beta_vault_credential`
* `anthropic_skill`
* `anthropic_beta_memory_store`
* `anthropic_beta_memory`

Anda juga dapat menggunakan yang berikut:

* `anthropic_beta_skill`
* `anthropic_beta_telemetry_destination`
* `anthropic_beta_workspace`
* `anthropic_compliance_settings`
* Data source `anthropic_models`

### Claude Models on Google Cloud (Anthropic managed)

Dari resource dalam tabel-tabel di bawah [Resource dan apa yang dilakukan `terraform destroy`](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#resources-and-what-terraform-destroy-does), Anda dapat menggunakan yang berikut di platform ini, beserta data source yang dimilikinya, jika ada:

* `anthropic_workspace`
* `anthropic_external_key`
* `anthropic_telemetry_destination`
* `anthropic_beta_agent`
* `anthropic_beta_environment`
* `anthropic_beta_vault`
* `anthropic_beta_vault_credential`
* `anthropic_skill`
* `anthropic_beta_memory_store`
* `anthropic_beta_memory`
* `anthropic_beta_deployment`

Anda juga dapat menggunakan yang berikut:

* `anthropic_beta_skill`
* `anthropic_beta_telemetry_destination`
* `anthropic_beta_workspace`
* `anthropic_compliance_settings`
* Data source `anthropic_models`
* Data source `anthropic_rate_limits`
* Data source `anthropic_workspace_rate_limits`

### Claude Managed Agents on Amazon Bedrock

Di platform ini, Anda dapat menggunakan resource berikut beserta data source-nya:

* `anthropic_beta_bedrock_agent`
* `anthropic_beta_bedrock_memory_store`
* `anthropic_beta_bedrock_memory`

Di sini, `workspace_id` menyebutkan proyek Amazon Bedrock, seperti yang dijelaskan di [Claude Managed Agents on Amazon Bedrock](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#claude-managed-agents-on-amazon-bedrock). `terraform destroy` mengarsipkan agent secara permanen dan menghapus memory store atau memori. Agent dan memory store memiliki [perlindungan penghapusan](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#deletion-protection).

## Perlindungan penghapusan

Selama `deletion_protection` aktif, provider berhenti dengan error alih-alih menghancurkan atau mengganti resource. Jika `terraform destroy` atau blok resource yang dihapus akan menghancurkan resource yang dilindungi, plan gagal dan tidak ada yang dihancurkan. Resource seperti `anthropic_workspace`, `anthropic_service_account`, `anthropic_federation_rule`, dan `anthropic_skill` memiliki argumen ini, dan halaman masing-masing di [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs) menampilkannya. Nilai default-nya adalah `true`, termasuk untuk resource yang Anda impor atau yang dibuat oleh build provider sebelumnya.

Provider membaca pengaturan ini dari state, sehingga satu apply tidak dapat sekaligus menonaktifkan perlindungan dan menghancurkan resource. Karena alasan yang sama, dan tidak seperti `lifecycle { prevent_destroy = true }`, perlindungan tetap berlaku setelah Anda menghapus blok resource. Untuk langkah-langkahnya, lihat [Menghancurkan atau mengganti sumber daya yang dilindungi](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/operations#destroy-or-replace-a-protected-resource).

### Penggantian paksa

Beberapa perubahan pada konfigurasi Anda mengganti resource. Selama perlindungan aktif, plan yang menyertakan perubahan semacam itu akan gagal.

Terraform tidak memberi tahu provider saat memaksakan penggantian melalui `-replace`, `replace_triggered_by`, atau resource yang ditandai tainted. Selama perlindungan aktif, apply gagal meskipun plan berjalan tanpa error. Sebelum berhenti, apply dapat menghancurkan resource yang bergantung pada resource yang dilindungi. Untuk menonaktifkan perlindungan terlebih dahulu, lihat [Menghancurkan atau mengganti sumber daya yang dilindungi](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/operations#destroy-or-replace-a-protected-resource).

### Bentrok nama akun layanan

Dalam penggantian paksa akun layanan yang memiliki `create_before_destroy`, Terraform membuat akun baru sebelum mengarsipkan akun lama. Dua akun layanan yang tidak diarsipkan tidak dapat berbagi nama, sehingga pembuatan akun baru gagal. Berikan `name` yang berbeda untuk akun baru dalam apply yang menggantikan akun lama. Untuk mengganti nama akun, lihat [Mengganti nama akun layanan](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/operations#rename-a-service-account).

## Versi agent

Setiap perubahan pada agent menerbitkan versi baru. Atribut `version` dimulai dari 1 dan bertambah setiap kali apply mengubah agent. Sesi yang hanya menyebutkan ID agent menggunakan versi terbaru. Sesi yang juga menyebutkan versi tetap menggunakan versi tersebut.

## Pengaturan multiagent

Argumen `multiagent` milik agent menerima objek yang satu-satunya kuncinya adalah nama jenis bertanggal: `multiagent = { multiagent_20261001 = { ... } }`. Dengan jenis `multiagent_20261001`, agent dapat menyerahkan pekerjaan ke subagent, memulai workflow run, dan berkonsultasi dengan model advisor. Pengaturan jenis tersebut, `subagents`, `workflows`, dan `advisor`, ditempatkan di dalam objek `multiagent_20261001`. Lihat [Orkestrasi multiagen](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration) untuk mengetahui fungsi setiap pengaturan.

`subagents.enabled.predefined_agents` mencantumkan agent yang dapat menerima delegasi dari agent tersebut, dan `workflows.enabled.predefined_agents` mencantumkan agent yang dapat digunakan oleh workflow. Kedua pengaturan memiliki bentuk yang sama: `subagents = { enabled = { predefined_agents = [...] } }`.

Untuk menonaktifkan pengaturan, tulis `disabled = {}` di dalamnya, seperti pada `workflows = { disabled = {} }`. Jika Anda menghapus `subagents`, `workflows`, atau `advisor` dari konfigurasi Terraform Anda, agent mempertahankan nilai yang dimilikinya.

### Entri yang menyebutkan agent

Entri yang menyebutkan agent memiliki bentuk `{ agent = { id = ..., version = ... } }`. Setiap entri di salah satu daftar menentukan versi agent mana yang dijalankan:

* Entri seperti `{ agent = { id = anthropic_beta_agent.researcher.id, version = anthropic_beta_agent.researcher.version } }` melacak researcher, sehingga apply yang mengubah researcher juga memperbarui daftar.
* Entri yang hanya memiliki `id` mendapatkan versi terbaru agent saat Anda pertama kali menerapkan entri tersebut. Entri ini kembali mendapatkan versi terbaru setiap kali posisi entri dalam daftar berubah, seperti saat Anda menambahkan atau menghapus entri di atasnya. Entri tetap pada versinya saat agent mendapatkan versi baru.
* Entri dengan `version` literal tetap tersemat ke versi tersebut.

Entri `{ self = {} }` memungkinkan agent mendelegasikan ke salinan dirinya sendiri.

## File skill

`anthropic_skill` menerbitkan folder berisi file sebagai skill. Setiap blok `file` menetapkan `path`, jalur file di dalam skill, dan tepat salah satu dari berikut:

* `source`, jalur file di disk. File biner dapat digunakan.
* `content`, teks yang ditulis dalam konfigurasi.

`path` setiap blok `file` dimulai dengan folder tingkat atas yang sama, dan `SKILL.md` berada langsung di dalamnya, seperti pada `my-skill/SKILL.md`. Nama folder harus cocok dengan `name` di frontmatter `SKILL.md`.

Mengubah `display_name` atau `name` di `SKILL.md` akan mengganti skill, yang menghapus semua versinya. Nonaktifkan [perlindungan penghapusan](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#deletion-protection) sebelum Anda melakukan salah satu perubahan tersebut.

### Versi skill

Setiap apply yang mengubah file menerbitkan versi baru, dan `latest_version_id` menunjukkan versi terbaru. Agent yang mencantumkan skill di argumen `skills`-nya tanpa `version` menggunakan versi terbaru.

## Deployment

### Versi deployment

`agent` menyebutkan agent dan, secara opsional, versinya, seperti pada `agent = { agent = { id = anthropic_beta_agent.reporter.id, version = anthropic_beta_agent.reporter.version } }`. Dengan `version` ditetapkan seperti ini, apply yang mengubah agent juga memindahkan deployment ke versi baru. Tanpa `version`, deployment tetap pada versinya saat agent mendapatkan versi baru.

### Deployment yang dijeda

Run dari `anthropic_beta_deployment` dapat gagal dengan cara yang tidak akan teratasi dengan mencoba ulang, misalnya ketika environment atau vault-nya telah diarsipkan atau dihapus. API kemudian menjeda deployment, dan Terraform tidak melanjutkannya. `status` yang bersifat read-only menampilkan `paused`, dengan alasannya di `paused_reason`. Perbaiki penyebabnya, lalu lanjutkan deployment, seperti yang dijelaskan di [Mengelola siklus hidup deployment](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments#managing-deployment-lifecycle).

## Perubahan yang dibuat di luar Terraform

### Aturan federasi

`workspace_id` milik aturan itu sendiri mengaktifkan aturan di satu workspace. Setiap `anthropic_federation_rule_workspace` mengaktifkan aturan di satu workspace tambahan.

Selama `applies_to_all_workspaces` bernilai `true`, aturan aktif di setiap workspace, apa pun isi daftar `workspace_ids`-nya. Membuat atau menghancurkan `anthropic_federation_rule_workspace` kemudian hanya mengedit daftar tersebut, demikian pula perubahan dalam tabel berikut.

Untuk membatasi aturan ke workspace tertentu, tetapkan `applies_to_all_workspaces` ke `false` dan tetapkan `workspace_id` milik aturan itu sendiri dalam apply yang sama. Aturan kemudian hanya aktif di workspace yang ada dalam daftar `workspace_ids`-nya, yang dapat berisi workspace lain selain yang Anda tetapkan.

| Perubahan yang dibuat seseorang di luar Terraform | Apa yang dilakukan Terraform |
| ----- | ----- |
| Seseorang menonaktifkan aturan di workspace yang disebutkan oleh `anthropic_federation_rule_workspace`. | `terraform plan` berikutnya menampilkan perubahan tersebut. `terraform apply` berikutnya mengaktifkan kembali aturan di workspace tersebut. |
| Seseorang mengaktifkan aturan di workspace lain. | Terraform tidak melakukan apa pun, sehingga aturan tetap aktif di workspace tersebut. `terraform plan` biasa melaporkan tidak ada perubahan. `terraform plan -refresh-only` menampilkan workspace yang ditambahkan di atribut `workspace_ids` milik aturan. `terraform apply` berikutnya menyimpan daftar baru di state, sehingga tidak ada plan selanjutnya yang menampilkan perubahan tersebut. |

[Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) mencatat setiap perubahan ini dan siapa yang membuatnya.

### Versi skill yang diterbitkan di tempat lain

Jika seseorang menerbitkan versi skill di luar Terraform, plan berikutnya menampilkan peringatan “Skill changed outside Terraform”. Plan tidak dapat menampilkan apa yang berubah dalam file skill. Terraform mengusulkan penerbitan file yang Anda deklarasikan sebagai versi baru, dan apply berikutnya melakukannya. Lihat [Skills](https://platform.claude.com/docs/id/managed-agents/skills).

### Dokumen memori yang diedit agent

Karena agent mengedit dokumen selama sesi, konfigurasi yang juga mengelola konten dokumen dapat menimpa hasil edit mereka. Untuk dokumen yang dimiliki agent, tambahkan `lifecycle { ignore_changes = [content] }` ke resource `anthropic_beta_memory` mereka. Lihat [Menggunakan memori agen](https://platform.claude.com/docs/id/managed-agents/memory).

### Objek yang dihapus atau diarsipkan

Jika seseorang menghapus atau mengarsipkan objek di luar Terraform, plan berikutnya memperingatkan bahwa objek tersebut sudah tidak ada dan mengusulkan untuk membuatnya kembali. Untuk akun layanan, akun layanan workspace, dan resource federasi, profil federasi atau login tanpa `org:admin` justru mendapatkan error. Lihat [Kredensial untuk setiap resource](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#credentials-for-each-resource).

## State dan output plan

Terraform menyimpan semua yang Anda konfigurasikan dalam teks biasa di state-nya, dan output plan menampilkan nilai yang sama, termasuk di komentar pull request dan log CI. Menandai nilai sebagai sensitif menyembunyikannya dari output plan, tetapi Terraform tetap menyimpannya di state.

Untuk resource organisasi, state menyimpan:

* Tata letak workspace dan akun layanan Anda
* Issuer dan aturan federasi Anda
* Pengenal kunci enkripsi Anda
* URL endpoint dan nama header tujuan OpenTelemetry Anda
* Nama, email, dan peran anggota, jika Anda menggunakan data source `anthropic_organization_user` atau `anthropic_organization_users`

State tidak menyimpan rahasia, tetapi menunjukkan orang dan akun layanan mana yang dapat bertindak di organisasi Anda.

Untuk resource Managed Agents, state menyimpan prompt sistem agent, skema alat kustom, konten memori, dan file skill yang ditulis sebagai `content`. Untuk file skill yang diberikan sebagai `source`, state hanya menyimpan hash-nya. Rahasia kredensial vault dan token repositori GitHub milik deployment adalah pengecualian: keduanya merupakan argumen write-only.

### Argumen write-only

Argumen rahasia dari `anthropic_beta_vault_credential`, seperti `token_wo` dan `secret_value_wo`, bersifat write-only. Terraform mengirimkan nilai write-only ke API tetapi tidak pernah menyimpannya di state atau plan. Deklarasikan variabel yang menyediakan argumen ini dengan `ephemeral = true`, seperti yang dijelaskan di [Menjaga keamanan state dan plan](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/operations#keep-state-and-plans-safe).

Terraform tidak dapat mendeteksi saat nilai write-only berubah, dan API tidak pernah mengembalikan rahasia.

Setiap argumen write-only memiliki argumen pendamping `_wo_version`, seperti `token_wo_version`. Untuk mengirim nilai baru, misalnya setelah Anda merotasi rahasia, ubah `_wo_version`-nya.

### Kredensial vault

API mencocokkan kredensial vault dengan server MCP milik agent hanya berdasarkan URL, sehingga `mcp_server_url` kredensial harus berupa URL yang sama dengan entri `mcp_servers` milik agent. Jika layanan mendukung OAuth, utamakan kredensial `mcp_oauth` dengan refresh token daripada token statis yang berumur panjang.

## Pesan error

Saat API mengembalikan error, provider melaporkan pesannya, jenisnya, endpoint, dan ID permintaan. Untuk melaporkan masalah, [buka issue di repositori GitHub provider](https://github.com/anthropics/terraform-provider-anthropic/issues), dan sertakan ID permintaan.

## Semantic versioning

Provider umumnya mengikuti konvensi [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html). Beberapa perubahan yang tidak kompatibel ke belakang dapat dirilis dalam versi minor. Karena provider masih dalam tahap beta, jenis resource dan argumennya juga dapat berubah dengan cara yang memerlukan pembaruan pada konfigurasi Anda. [Commit file lock Anda](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/operations#pin-the-providers-release), sehingga Anda dapat memilih kapan akan menggunakan rilis baru.
