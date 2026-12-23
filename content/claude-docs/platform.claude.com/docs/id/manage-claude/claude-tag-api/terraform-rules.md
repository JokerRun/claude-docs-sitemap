---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform-rules
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: a0df92831937555635c2615c81feed394f93c088de7381f9bc103633ba9ef47f
---

---
title: Aturan Terraform Claude Tag
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform-rules
description: Resource dan data source Claude Tag di Terraform, serta aturan tentang apa yang dikosongkan, dipertahankan, dan dihapus oleh sebuah apply.
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

Aturan ini berlaku saat Anda [mengelola Claude Tag dengan Terraform](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform). Provider mengirimkan header beta untuk Anda. [Nilai pengaturan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values), [batas laju](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#rate-limits), dan [kode error](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#errors) dari Claude Tag API juga berlaku.

## Konfigurasi provider

Blok provider menerima ID organisasi Claude Enterprise Anda di `organization_id`. Selama organisasi tersebut aktif di claude.ai, halaman [Account settings](https://claude.ai/settings/account) (**Settings > Account**) menampilkannya sebagai **Organization ID**.

Provider memerlukan [kunci Admin API Enterprise](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization) untuk organisasi tersebut. [Penyematan organisasi](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#organization-pin) menghentikan provider jika kunci tersebut milik organisasi lain.

Organisasi Claude Console terpisah dari organisasi Claude Enterprise. Untuk mengelola keduanya, gunakan [beberapa identitas](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#multiple-identities) provider, dengan satu blok provider untuk masing-masing.

## Resource

[Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs) mencantumkan argumen dan atribut setiap resource. Periksa registry tersebut untuk pengaturan yang berupa objek di API, seperti `guest_policy`. Pengaturan tersebut memiliki bentuk yang berbeda di Terraform.

Provider memiliki resource berikut:

* **`anthropic_beta_claude_tag_slack_channel`:** Penyiapan, pengaturan, dan penghapusan sebuah channel
* **`anthropic_beta_claude_tag_slack_workspace`:** Pengaturan sebuah workspace Slack
* **`anthropic_beta_claude_tag_bundle_target`:** Sebuah [target Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#how), yang melampirkan Bundle ke channel atau workspace

Resource channel menerima ID workspace dan channel milik Slack sendiri di `slack`. Resource workspace menerima [ID Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#ids) `slws_` di `id`.

Tidak ada resource yang membuat Bundle atau menghubungkan workspace. Anda dapat melakukan keduanya di claude.ai.

Resource `anthropic_workspace` tidak berkaitan. Resource tersebut mengelola workspace Claude Platform.

## Data source

Provider memiliki data source berikut:

* **`anthropic_beta_claude_tag_slack_channel`:** Satu channel
* **`anthropic_beta_claude_tag_slack_channels`:** Channel yang disiapkan di sebuah workspace
* **`anthropic_beta_claude_tag_slack_workspace`:** Satu workspace
* **`anthropic_beta_claude_tag_slack_workspaces`:** Workspace Anda yang telah disiapkan
* **`anthropic_beta_claude_tag_bundle`:** Satu Bundle
* **`anthropic_beta_claude_tag_bundles`:** Bundle milik organisasi Anda
* **`anthropic_beta_claude_tag_bundle_target`:** Satu target Bundle
* **`anthropic_beta_claude_tag_bundle_targets`:** Target dari sebuah Bundle

Argumen data source untuk satu channel atau workspace meliputi:

* **`find_one_by`:** Menemukan ID `slch_` atau `slws_` dari ID milik Slack sendiri, seperti di [Mengelola workspace](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform#manage-a-workspace).
* **`include_inherited = true`:** Membaca pengaturan yang berlaku setelah pewarisan, alih-alih pengaturan yang tersimpan.

## Apa yang dikosongkan Terraform

Resource channel dan workspace memerlukan `settings`. Permintaan API langsung membiarkan pengaturan yang dihilangkan tetap tidak berubah, tetapi Terraform mengosongkan setiap pengaturan dari lima pengaturan berikut yang tidak Anda cantumkan:

* `enabled`
* `instructions`
* `model`
* `environment_id`
* `guest_policy`

Channel atau workspace kemudian [mewarisi pengaturan tersebut](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#inheritance). Anda tidak dapat memulihkan nilai yang tersimpan. Menerapkan `settings = {}` mengosongkan kelimanya.

Mengosongkan `guest_policy` yang bernilai `restrict` dapat membuat Claude menjawab saat ada tamu Slack di channel.

[Mode balasan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#reply-mode) (`reply_mode`) sebuah channel mempertahankan nilainya saat Anda tidak mencantumkannya.

### Apply pertama

Apply pertama resource workspace selalu mengosongkan pengaturan yang tidak Anda cantumkan. Apply pertama resource channel melakukannya jika channel tersebut [sudah disiapkan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#set-up-and-ownership).

Plan memperingatkan bahwa apply akan mengosongkan pengaturan, tetapi tidak mencantumkan nilai yang tersimpan. Untuk melihat dan mempertahankannya, [impor channel atau workspace](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform#import) terlebih dahulu.

### Jika Anda tidak mencantumkan `enabled`

Claude aktif jika tidak ada [tingkat pengaturan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#inheritance) yang menetapkan `enabled`. Efek dari tidak mencantumkannya bergantung pada nilai yang tersimpan:

* **Tersimpan `false`:** Mengosongkannya akan mengaktifkan Claude kecuali nilai yang diwarisi adalah `false`. Agar Claude tetap nonaktif, tetapkan `enabled = false`.
* **Tersimpan `true`:** Mengosongkannya akan menonaktifkan Claude jika nilai yang diwarisi adalah `false`.

## Perubahan yang dibuat di luar Terraform

Apply berikutnya membatalkan perubahan yang dibuat di claude.ai atau Slack pada [lima pengaturan yang dikosongkan Terraform](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform-rules#what-terraform-clears). Apply tersebut memulihkan pengaturan yang Anda deklarasikan dan mengosongkan pengaturan yang tidak Anda cantumkan. Anda dapat mencegah perubahan tersebut atau mempertahankannya:

* **Mencegah sebagian besar perubahan:** Minta pemilik organisasi untuk mengaktifkan [mode hanya-baca Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode), yang tidak memblokir provider.
* **Mempertahankan perubahan pada suatu pengaturan:** Tambahkan pengaturan tersebut ke `ignore_changes` di blok `lifecycle` resource, seperti `ignore_changes = [settings.instructions]`.

`ignore_changes` tidak berpengaruh pada [apply pertama](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform-rules#first-apply), yang tetap mengosongkan pengaturan yang tidak Anda cantumkan.

## Runner pool terbatas

Jika channel atau workspace menyimpan [runner pool terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#restricted-pools), tetapkan `environment_id` ke ID `ccpool_` milik pool tersebut. Data source channel atau workspace mengembalikannya di `settings.environment_id`.

Apply yang akan mengubah atau mengosongkan ID tersebut gagal dengan [`runner_pool_restricted`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#runner-pool-restricted) dan tidak menyimpan satu pun perubahan resource tersebut. Ini termasuk apply pertama dan apply `settings = {}`.

Setelah pemilik organisasi memindahkan channel atau workspace ke pool terbatas, setiap apply gagal sampai `environment_id` menyebutkan pool tersebut.

## Konfigurasi kepatuhan terbatas

[Konfigurasi kepatuhan terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#compliance-configuration-restricted), seperti zero data retention, membatasi apa yang dapat dilakukan oleh sebuah apply:

* **Menyiapkan channel, melampirkan Bundle, atau mengubah pengaturan:** API menolak permintaan tersebut.
* **Menghapus channel:** API menghapusnya bahkan saat Claude aktif. Jangan ubah `enabled` terlebih dahulu.

## Apa yang terjadi saat menghancurkan resource

| Resource | Hasil |
| ----- | ----- |
| Channel | [Menghapus channel dari Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/remove-a-channel), termasuk sesi dan memorinya, yang tidak dapat Anda batalkan |
| Workspace | Berhenti mengelola workspace, yang tetap mempertahankan pengaturannya |
| Target Bundle | Melepaskan Bundle |

Untuk mengosongkan pengaturan workspace, terapkan `settings = {}` sebelum Anda menghancurkan resource. Apply tersebut [dapat mengaktifkan atau menonaktifkan Claude](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform-rules#cleared-enabled) di seluruh workspace, dan gagal pada [pool terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform-rules#restricted-pools).

Untuk mempertahankan channel atau target Bundle, gunakan blok `removed`, seperti di [Berhenti mengelola channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform#stop-managing). Sebagai alternatif, Anda dapat menjalankan `terraform state rm` sebelum menghapus blok resource.

### Perlindungan penghapusan

Tindakan berikut menghancurkan resource channel:

* Menjalankan `terraform destroy`
* Menghapus blok resource
* Mengubah argumen `slack`

Selama argumen `deletion_protection` pada resource channel bernilai `true`, plan untuk masing-masing tindakan tersebut gagal. Perlindungan mengikuti aturan berikut:

* Satu apply tidak dapat sekaligus menonaktifkannya dan menghapus channel. Provider membaca argumen tersebut dari state, bukan dari konfigurasi Anda.
* Perlindungan aktif secara default, termasuk untuk channel yang diimpor.
* Perlindungan tidak mencegah blok `removed` atau `terraform state rm`.

Aturan [perlindungan penghapusan](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#deletion-protection) provider menjelaskan apa lagi yang dicakupnya.

### Saat API menolak penghapusan

Perbaikannya bergantung pada penyebabnya:

* **Claude aktif di channel:** Kode error-nya adalah [`slack_channel_enabled`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#slack-channel-enabled). Terapkan `enabled = false` terlebih dahulu. Untuk memeriksa apakah Claude aktif, baca `settings.enabled` dari data source channel dengan `include_inherited = true`.
* **Channel memiliki [pengaturan yang mencegah API menghapusnya](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#cannot-remove):** Error-nya adalah `400` tanpa kode, dan menonaktifkan Claude tidak membantu. [Berhenti mengelola channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform#stop-managing) dan minta pemilik organisasi untuk menghapusnya di claude.ai.

### Penggantian channel

Mengubah argumen `slack` akan mengganti resource, yang memengaruhi kedua channel:

* **Channel lama:** Apply [menghapus channel dari Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/remove-a-channel), yang tidak dapat Anda batalkan. Sebelum Anda melakukan apply, periksa channel di claude.ai untuk konfigurasi yang tidak ditampilkan Terraform, seperti daftar plugin-nya. Channel baru tidak mendapatkan konfigurasi tersebut maupun sesi atau memori channel lama, jadi [ekspor juga transkrip apa pun](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-remote-sessions) yang harus Anda simpan. Transkrip tersebut menyebut channel berdasarkan [ID agent](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/activity-feed-events#ids)-nya.
* **Channel baru:** Jika sudah disiapkan, apply mengosongkan pengaturan seperti yang dilakukan [apply pertama](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform-rules#first-apply) mana pun.

Penggantian memerlukan tiga apply. Jika apply pertama menetapkan `enabled = false`, Claude nonaktif di channel baru antara apply kedua dan ketiga. Lakukan perubahan berikut:

| Apply | Perubahan pada blok resource |
| ----- | ----- |
| Pertama | `deletion_protection = false`, ditambah `enabled = false` jika Claude aktif di channel lama |
| Kedua | ID channel baru di `slack` |
| Ketiga | `deletion_protection = true` dan nilai `enabled` yang dibutuhkan channel baru |
