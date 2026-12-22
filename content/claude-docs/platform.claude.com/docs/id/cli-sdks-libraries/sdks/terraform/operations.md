---
source: platform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/operations
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 7666fb5a62d7c16529a4700abc2c8620718988aa037ef895044aeee56629da8f
---

---
title: Mengoperasikan provider Terraform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/operations
description: "Tugas setelah apply pertama: mengimpor sumber daya yang sudah ada, menjaga keamanan state dan plan, serta mengaktifkan log."
---

## Menyematkan rilis provider

`terraform init` memilih rilis terbaru dan mencatatnya di `.terraform.lock.hcl`. Commit file tersebut, agar setiap mesin menggunakan rilis yang sama hingga Anda menjalankan `terraform init -upgrade`.

## Menggunakan provider dalam modul

Setiap modul yang menggunakan sumber daya atau sumber data provider memerlukan `source = "anthropics/anthropic"` di blok `required_providers` miliknya sendiri. Tanpanya, Terraform mencari `hashicorp/anthropic`, dan `terraform init` gagal.

## Menghancurkan atau mengganti sumber daya yang dilindungi

Untuk menghancurkan atau mengganti sumber daya yang dilindungi, pertama-tama atur `deletion_protection = false` dan apply perubahan tersebut secara tersendiri.

Kemudian hancurkan atau ganti sumber daya tersebut. Setelah penggantian, atur kembali `deletion_protection = true`, lalu apply. [Perlindungan penghapusan](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#deletion-protection) menjelaskan mengapa menonaktifkan perlindungan memerlukan apply tersendiri.

## Refaktor tanpa pengarsipan

Ubah alamat sumber daya dengan blok `moved`, dan berhenti mengelola sumber daya dengan blok `removed` yang berisi `lifecycle { destroy = false }`. Tambahkan `lifecycle { prevent_destroy = true }` ke apa pun yang tidak boleh diarsipkan oleh plan yang keliru.

Blok `moved` tidak dapat mengubah tipe sumber daya: plan berhenti dengan `Unable to Move Resource State`. Untuk mengubah workspace dari `anthropic_workspace` menjadi `anthropic_beta_workspace`, ikuti langkah-langkah di halaman referensi [`anthropic_beta_workspace`](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs/resources/beta_workspace).

## Mengganti nama akun layanan

Mengganti nama akan menggantikan akun layanan. Untuk mengganti nama akun layanan yang menjadi target aturan federasi:

1. Tambahkan `lifecycle { create_before_destroy = true }` ke akun layanan.
2. Nonaktifkan [perlindungan penghapusan](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#deletion-protection) pada akun layanan, dan apply perubahan tersebut secara tersendiri.
3. Ubah nama akun, lalu apply.
4. Atur kembali `deletion_protection = true`, lalu apply.

Dengan `create_before_destroy`, Terraform membuat akun baru dan memperbarui aturan sebelum mengarsipkan akun lama.

## Memasang kunci enkripsi ke workspace

Setelah Anda memasang kunci ke workspace, Anda tidak dapat melepas atau menggantinya.

[Berikan Anthropic akses ke kunci](https://platform.claude.com/docs/id/manage-claude/cmek#set-it-up) sebelum Anda memasangnya ke workspace. Cara memasangnya bergantung pada platform yang digunakan blok provider Anda, bukan pada lokasi kunci tersebut:

* Di Claude API, apply sumber daya `anthropic_external_key` secara tersendiri dan [validasi kunci](https://platform.claude.com/docs/id/manage-claude/cmek-admin-api#create-validate-attach). Kemudian atur `external_key_id` pada `anthropic_workspace`.
* Di Claude Platform on AWS, deklarasikan sumber daya `anthropic_external_key`, dan atur `external_key_id` pada `anthropic_workspace`. Pemasangan akan memeriksa kunci, sebagaimana dijelaskan dalam [Menyiapkan CMEK di Claude Platform on AWS](https://platform.claude.com/docs/id/manage-claude/cmek-claude-platform-on-aws#register-the-key-with-anthropic).
* Di Claude Models on Google Cloud (Anthropic managed), apply sumber daya `anthropic_external_key`. Kemudian verifikasi kunci dan pasang di Claude Console, sebagaimana dijelaskan dalam [Menyiapkan CMEK dengan Google Cloud KMS](https://platform.claude.com/docs/id/manage-claude/cmek-google-cloud-kms#register-the-key-with-anthropic).

Setelah workspace mana pun menggunakan `anthropic_external_key`, Anda tidak dapat mengubah `provider_config` sumber daya tersebut. Untuk menggunakan kunci lain, buat workspace baru dengan kunci tersebut, sebagaimana dijelaskan dalam [Mengganti kunci atau berhenti menggunakan CMEK](https://platform.claude.com/docs/id/manage-claude/cmek-key-lifecycle#change-keys).

## Mengimpor sumber daya yang sudah ada

Anda dapat mengimpor setiap sumber daya yang tercantum dalam [Perilaku provider Terraform](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#resources-and-what-terraform-destroy-does). Halaman referensi setiap sumber daya di [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs) menampilkan ID impornya. Tambahkan blok `import`, lalu hasilkan blok sumber daya:

```hcl
import {
  to = anthropic_workspace.research
  id = "wrkspc_01AbCdEf23GhIj"
}
```

```bash
terraform plan -generate-config-out=generated.tf
```

Konfigurasi yang dihasilkan tidak memuat beberapa nilai di dalam sumber daya yang Anda impor:

* Secret, yang tidak dapat diimpor. Nilai ini dimasukkan ke argumen write-only pada kredensial vault dan pada repositori GitHub milik deployment. Nama argumen tersebut diakhiri dengan `_wo`.
* File skill, yang tidak dapat diimpor. Nilai ini dimasukkan ke blok `file` pada setiap skill.
* URL, yang bersifat sensitif, sehingga konfigurasi yang dihasilkan membiarkannya bernilai `null`. Nilai ini dimasukkan ke `mcp_servers` pada setiap agen, serta ke `mcp_server_url` dan `token_endpoint` pada kredensial vault.

Tambahkan nilai-nilai ini di `generated.tf`.

`anthropic_beta_telemetry_destination` yang diimpor tetap menyimpan header permintaan yang dikirimkannya ke platform observability Anda, seperti kunci API platform tersebut. Konfigurasi yang dihasilkan tidak memuat `headers_wo`, karena API tidak pernah mengembalikan nilai header tersebut. Untuk mengelolanya di Terraform, atur `headers_wo` dan `headers_wo_version` baru dalam apply yang sama.

Kemudian jalankan `terraform plan` untuk memeriksa hasilnya, dan jalankan `terraform apply` untuk menyelesaikan impor.

## Memulihkan setelah pembuatan gagal

Setelah terjadi error server atau koneksi terputus, provider tidak mencoba ulang sebagian besar operasi create, untuk menghindari duplikasi. Setelah salah satu dari keduanya, atau apply yang terinterupsi, objek tersebut mungkin sudah ada tetapi tidak tercatat di state Terraform.

Periksa keberadaan objek tersebut, dan jika ada, impor objek tersebut sebagaimana dijelaskan dalam [Mengimpor sumber daya yang sudah ada](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/operations#import-existing-resources). Jika Anda tidak mengimpornya, apply berikutnya dapat membuat duplikat atau gagal.

## Menjaga keamanan state dan plan

* Simpan state di backend jarak jauh yang terenkripsi, berversi, tercatat aksesnya, terkontrol aksesnya, dan mendukung locking, yang hanya dapat dibaca oleh pipeline yang melakukan apply. Misalnya, gunakan S3 dengan kunci KMS dan IAM dengan hak akses minimum, GCS dengan kunci yang dikelola pelanggan, atau HCP Terraform.
* Jangan pernah meng-commit file `.tfstate`, dan perlakukan plan yang disimpan, serta artefak state atau plan apa pun di CI, sebagai secret.
* Deklarasikan variabel yang menyuplai argumen write-only dengan `ephemeral = true`, karena plan yang disimpan mencatat nilai setiap variabel yang tidak bersifat ephemeral.

Panduan [Manage sensitive data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data) dari HashiCorp membahas hal lainnya.

## Memulai sesi dari output Terraform

Sesi bukanlah sumber daya. Untuk memulai sesi sesuai jadwal, gunakan [deployment terjadwal](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#deployments) sebagai gantinya.

Sebuah sesi memerlukan `id` agen dan `environment_id`. Sesi juga dapat menyebutkan `version` agen, `vault_ids`, dan memory store apa pun yang akan dipasang sebagai `resources`. Jadikan nilai-nilai tersebut output dari konfigurasi Anda.

Contoh [`managed-agents/coding-agent`](https://github.com/anthropics/terraform-provider-anthropic/tree/main/examples/managed-agents/coding-agent) merender seluruh body permintaan sebagai output `session_request`. Jalankan `terraform output -raw session_request` untuk mencetak body yang dapat Anda teruskan ke metode SDK untuk membuat sesi. Lihat [Memulai sesi](https://platform.claude.com/docs/id/managed-agents/sessions).

## Mendeteksi perubahan yang dibuat di luar Terraform

Jalankan `terraform plan` sesuai jadwal untuk mendeteksi drift. Jalankan juga `terraform plan -refresh-only` dengan jadwal yang sama. Perintah tersebut menampilkan [aturan federasi yang diaktifkan seseorang di workspace lain](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#federation-rules), tetapi hanya jika belum ada `terraform apply` yang dijalankan sejak perubahan tersebut.

## Mengaktifkan log

Untuk mencatat setiap permintaan dan respons, atur `TF_LOG_PROVIDER=DEBUG`:

```bash
TF_LOG_PROVIDER=DEBUG terraform apply 2> provider.log
```

Dalam permintaan dan respons API yang dicatat di log, provider menyamarkan kredensialnya sendiri dan setiap field yang ditandai sebagai sensitif oleh skema. Secret masih dapat muncul di tempat lain, seperti di field lain atau pesan error, jadi periksa log sebelum Anda membagikannya.
