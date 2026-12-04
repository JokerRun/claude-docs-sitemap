---
source: platform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform
fetched_at: 2026-12-04T02:15:15.330594Z
sha256: 04878da3a8e140eabae24fcf96964ee402489b13a555f29788d3fd005f838ce9
---

---
title: Provider Terraform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform
description: Instal provider Terraform Anthropic, masuk, dan terapkan konfigurasi pertama.
---

Provider Terraform Anthropic mengelola sumber daya Claude Platform sebagai kode. Perubahan pada sumber daya tersebut melewati alur kerja tinjauan, plan, dan apply yang sama dengan infrastruktur Anda lainnya.

<Note>
  Provider Terraform sedang dalam tahap beta. Jenis sumber daya dan argumennya dapat berubah selama beta. [Commit file lock Anda](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/operations#pin-the-providers-release) untuk memilih kapan Anda mengadopsi perubahan tersebut.
</Note>

## Persyaratan

* [Terraform 1.11 atau lebih baru](https://developer.hashicorp.com/terraform/install)
* [CLI `ant`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#installation)
* Untuk sumber daya Managed Agents, organisasi dengan akses ke [Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)

## Tambahkan blok provider

`terraform init` menginstal provider dari [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs).

Di direktori kosong, buat `main.tf` dengan blok `terraform` dan blok provider:

```hcl
terraform {
  required_providers {
    anthropic = {
      source = "anthropics/anthropic"
    }
  }
}

variable "organization_id" {
  type = string
}

# Mengunci konfigurasi ini ke satu organisasi. Setiap plan memverifikasi
# bahwa kredensial milik organisasi tersebut, dan menolak melanjutkan jika tidak.
provider "anthropic" {
  organization_id = var.organization_id
}
```

`anthropics/anthropic` adalah satu-satunya alamat sumber resmi untuk provider ini. Provider berjalan dengan akses ke kredensial Anthropic Anda, dan provider yang diinstal dari alamat lain mana pun dapat membacanya.

## Tambahkan environment dan agent

Tambahkan blok berikut ke `main.tf`.

Contoh ini didasarkan pada contoh [`managed-agents/quickstart`](https://github.com/anthropics/terraform-provider-anthropic/tree/main/examples/managed-agents/quickstart) di repositori provider. Contoh ini membuat environment dengan [jaringan terbatas](https://platform.claude.com/docs/id/managed-agents/environments#networking), agent dengan pencarian web dan pengambilan web dinonaktifkan, serta output untuk ID yang dibutuhkan sebuah sesi:

```hcl
# Tempat alat agen dijalankan: container cloud yang terisolasi. Jaringan terbatas
# dengan manajer paket diizinkan memungkinkannya menjangkau registri
# paket dan host kode saja.
resource "anthropic_beta_environment" "sandbox" {
  name        = "quickstart"
  description = "Cloud sandbox for the quickstart agent."

  config = {
    cloud = {
      networking = {
        limited = {
          allow_package_managers = true
        }
      }
    }
  }
}

# Agen menggabungkan model, prompt sistem, dan alat. Setiap perubahan
# menerbitkan versi baru di sisi server, dan `version` diekspor untuk
# pinning.
resource "anthropic_beta_agent" "assistant" {
  name        = "quickstart-assistant"
  description = "General-purpose assistant with the built-in toolset."

  model = {
    id = "claude-opus-5-5"
  }

  system = "You are a concise, careful assistant."

  # Jaringan terbatas lingkungan ini juga berlaku untuk pencarian web dan
  # pengambilan web. Tanpa `allowed_hosts`, keduanya tidak akan mengembalikan halaman atau
  # hasil pencarian, sehingga dinonaktifkan.
  tools = [
    {
      agent_toolset_20260401 = {
        configs = [
          { web_search = { enabled = false } },
          { web_fetch = { enabled = false } },
        ]
      }
    },
  ]
}

output "agent_id" {
  value = anthropic_beta_agent.assistant.id
}

output "environment_id" {
  value = anthropic_beta_environment.sandbox.id
}
```

## Masuk dan jalankan apply

Di terminal, masuk dengan `ant auth login`. Perintah ini menyimpan login Anda di sebuah profil, yaitu file konfigurasi bernama. Provider menggunakan profil tersebut. Jika shell Anda mengekspor `ANTHROPIC_API_KEY` atau `ANTHROPIC_AUTH_TOKEN`, hapus variabel tersebut dari shell Anda dengan `unset`. Salah satu variabel tersebut mengesampingkan login, seperti yang ditunjukkan oleh [urutan pencarian](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#credential-lookup-order).

Temukan ID organisasi Anda di halaman [Pengaturan organisasi](https://platform.claude.com/settings/organization) di Claude Console, atau di output `ant auth status`.

```bash
ant auth login
export TF_VAR_organization_id="00000000-0000-0000-0000-000000000000"

terraform init
terraform plan
terraform apply
```

## Periksa bahwa tidak ada perubahan

Setelah apply, jalankan `terraform plan` sekali lagi. Hasilnya seharusnya melaporkan `No changes`. Jika plan mengusulkan perubahan yang tidak Anda buat, [laporkan sebagai bug](https://github.com/anthropics/terraform-provider-anthropic/issues).

## Pembersihan

[Perlindungan penghapusan](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#deletion-protection) aktif secara default, sehingga `terraform destroy` berhenti dengan error hingga Anda menonaktifkannya. Untuk menghapus apa yang Anda buat:

1. Tambahkan `deletion_protection = false` ke kedua blok sumber daya, lalu jalankan `terraform apply`.
2. Jalankan `terraform destroy`. Perintah ini menghapus environment dan [mengarsipkan agent](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#managed-agents-resources).

## Sumber daya tambahan

* [Mengautentikasi provider Terraform](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication): pipeline, terminal, dan beberapa identitas
* [Contoh: workspace tim dan identitas CI](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#example-a-teams-workspace-and-ci-identity): sumber daya organisasi, dan proses masuk yang dibutuhkannya
* [Sumber daya organisasi](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#organization-resources): setiap sumber daya, dan apa yang dilakukan destroy terhadapnya
* [Resource Managed Agents](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#managed-agents-resources): setiap sumber daya, dan halaman Managed Agents yang menampilkannya di Terraform
* [Mengoperasikan provider Terraform](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/operations): tugas setelah apply pertama, seperti impor, state yang aman, dan log
* [Perilaku provider Terraform](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior): kredensial, apa yang dilakukan destroy, dan apa yang disimpan state
* [Repositori GitHub](https://github.com/anthropics/terraform-provider-anthropic)
* [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs)
