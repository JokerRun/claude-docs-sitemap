---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: c8dee8f118a8b20fccf63d69567dd1b6f5bc3055488f93ff1c323df7ae7c2ddd
---

---
title: Kelola Claude Tag dengan Terraform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform
description: Deklarasikan dan impor pengaturan channel dan workspace Slack, serta hentikan pengelolaan atau hapus channel.
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

Terraform adalah alat yang mengelola sistem dari file konfigurasi. Resource `anthropic_beta_claude_tag_*` dalam provider Terraform Anthropic memanggil [Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api) untuk Anda. Perubahan pada perilaku Claude di Slack kemudian melalui tinjauan yang sama dengan infrastruktur Anda.

## Kapan menggunakan Terraform untuk Claude Tag

Gunakan Terraform untuk Claude Tag ketika Anda:

* Menyimpan konfigurasi Anda yang lain di Terraform
* Ingin meninjau rencana sebelum pengaturan Claude berubah di Slack

Jika Anda menjalankan pipeline sendiri, [sinkronkan pengaturan dari version control](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/settings#sync) dengan API sebagai gantinya.

## Cara kerja Terraform untuk Claude Tag

Sebuah resource mendeklarasikan pengaturan lengkap dari satu channel atau workspace Slack. Terraform [mengosongkan pengaturan yang tidak Anda cantumkan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform-rules#what-terraform-clears), kecuali [mode balasan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#reply-mode) sebuah channel. [Nilai yang diwarisi](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#inheritance) kemudian berlaku, seperti nilai workspace pada sebuah channel.

## Sebelum Anda memulai

Anda memerlukan [prasyarat Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api#prerequisites) dan hal-hal berikut:

* **Sebuah kunci Admin API Enterprise:** Provider membaca kunci dari variabel lingkungan `ANTHROPIC_API_KEY`. Kunci tersebut memerlukan scope `read:claude_tag`, ditambah `write:claude_tag` untuk menerapkan perubahan.
* **Provider yang telah dikonfigurasi:** Instal [provider Terraform](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform). Di blok provider, atur `organization_id` ke ID organisasi Claude Enterprise Anda. [Konfigurasi provider](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform-rules#provider-configuration) menjelaskan di mana menemukan ID tersebut.

## Mengelola channel

Tambahkan resource channel untuk [menyiapkan channel di Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#set-up-and-ownership) dan mengelola pengaturannya. Pertama, [cari channel tersebut](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/settings#change-a-channel) dengan API:

* **Pencarian tidak mengembalikannya:** Tambahkan resource.
* **Pencarian mengembalikannya:** Channel sudah disiapkan. [Impor channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform#import), atau tulis setiap pengaturan yang ingin Anda pertahankan.

<Warning>
  Jika channel sudah disiapkan, apply pertama akan mengosongkan pengaturan tersimpan yang tidak dicantumkan dalam `settings`, dan Anda tidak dapat memulihkannya. Mengosongkannya dapat mengaktifkan atau menonaktifkan Claude.
</Warning>

Masukkan ID milik Slack sendiri ke dalam `slack` dan jalankan `terraform apply`. Blok ini mengaktifkan Claude di channel dan menyimpan instruksi:

```hcl
resource "anthropic_beta_claude_tag_slack_channel" "incidents" {
  slack = {
    workspace_id = "T01ABCD2EFG"
    channel_id   = "C0123456789"
  }

  settings = {
    enabled = true

    instructions = <<-EOT
      Answer in the thread of the alert or report you're asked about.
      Lead with what's broken and who's affected, then the next step.
    EOT
  }
}
```

Jangan mengubah `slack` ke channel lain di kemudian hari. Dengan perlindungan penghapusan dinonaktifkan, [penggantian channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform-rules#replace-the-channel) tersebut menghapus channel pertama beserta sesi dan memorinya. Anda tidak dapat membatalkannya.

## Mengelola workspace

Tambahkan resource workspace untuk mengelola pengaturan workspace Slack yang sudah disiapkan, seperti workspace yang dihubungkan oleh pemilik organisasi. Tulis setiap pengaturan yang ingin Anda pertahankan, atau [impor workspace](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform#import) sebagai gantinya.

Sebelum Anda mengaktifkan Claude di workspace yang baru dihubungkan, periksa [batas pengeluaran Claude Tag](https://claude.com/docs/claude-tag/admins/set-spend-limit). Claude Tag tidak memiliki batas bulanan sendiri sampai seseorang menyimpannya di claude.ai.

<Warning>
  Apply pertama workspace akan mengosongkan pengaturan tersimpan yang tidak dicantumkan dalam `settings`, dan Anda tidak dapat memulihkannya. Mengosongkannya dapat mengaktifkan atau menonaktifkan Claude.
</Warning>

Contoh ini mengaktifkan Claude di setiap channel yang tidak menetapkan nilainya sendiri. Data source menemukan [ID `slws_`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#ids) workspace dari ID milik Slack sendiri:

```hcl
data "anthropic_beta_claude_tag_slack_workspace" "main" {
  find_one_by = {
    slack_workspace_id = "T01ABCD2EFG"
  }
}

resource "anthropic_beta_claude_tag_slack_workspace" "main" {
  id = data.anthropic_beta_claude_tag_slack_workspace.main.id

  settings = {
    enabled = true
  }
}
```

Menghancurkan resource workspace akan tetap mempertahankan workspace dan pengaturannya.

## Mengimpor channel atau workspace

Untuk mengelola channel yang sudah disiapkan dan mempertahankan pengaturan tersimpannya, impor channel tersebut:

1. [Temukan ID `slch_` channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/settings#change-a-channel), yang bukan ID milik Slack sendiri.

2. Alih-alih menulis blok resource, tambahkan blok `import` dengan ID `slch_`:

   ```hcl
   import {
     to = anthropic_beta_claude_tag_slack_channel.incidents
     id = "slch_011CZkZmRt4vNq8sHbYw2KdX"
   }
   ```

3. Jalankan `terraform plan -generate-config-out=channel.tf`. Terraform menulis blok resource dengan pengaturan tersimpan ke `channel.tf`.

4. Tinjau pengaturan yang dihasilkan.

5. Jalankan `terraform apply`. Anda kemudian dapat menghapus blok `import`.

Impor workspace dengan cara yang sama, dengan alamat `anthropic_beta_claude_tag_slack_workspace` dan ID `slws_` yang dikembalikan oleh [Daftar Workspace Slack](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_workspaces/list).

## Berhenti mengelola channel

Gunakan blok `removed` untuk berhenti mengelola channel dan tetap mempertahankannya di Claude Tag.

<Steps>
  <Step title="Pertahankan channel">
    Ganti blok resource channel dengan blok `removed` yang mengatur `destroy = false`:

    ```hcl
    removed {
      from = anthropic_beta_claude_tag_slack_channel.incidents

      lifecycle {
        destroy = false
      }
    }
    ```
  </Step>

  <Step title="Pertahankan lampiran Bundle apa pun">
    Resource `anthropic_beta_claude_tag_bundle_target` melampirkan [Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles), dan menghancurkannya akan melepaskan lampiran tersebut. Jika channel memiliki resource seperti itu, ganti masing-masing dengan blok `removed` yang mengatur `destroy = false`.
  </Step>

  <Step title="Terapkan perubahan">
    Jalankan `terraform apply`.
  </Step>
</Steps>

## Menghapus channel

Hancurkan resource channel untuk [menghapus channel dari Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/remove-a-channel).

Channel yang dihapus mewarisi status aktif atau tidaknya Claude, sehingga Claude dapat kembali. Jika Anda hanya ingin Claude nonaktif, pertahankan resource dan atur `enabled = false`.

<Warning>
  Menghapus channel tidak dapat dibatalkan. Tindakan ini menghapus pengaturan, sesi, memori, dan [data Claude Tag lainnya](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/remove-a-channel#after-removal) milik channel, bahkan jika Terraform tidak menyiapkan channel tersebut.
</Warning>

Resource memiliki [perlindungan penghapusan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform-rules#deletion-protection), sehingga penghapusan memerlukan dua kali apply:

<Steps>
  <Step title="Nonaktifkan perlindungan dan Claude">
    Atur `deletion_protection = false` pada resource, di luar `settings`. API biasanya menolak penghapusan saat Claude aktif, bahkan melalui pewarisan, jadi atur juga `enabled = false` di `settings`.

    Dengan [konfigurasi kepatuhan terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform-rules#restricted-compliance), penghapusan berfungsi saat Claude aktif, jadi jangan ubah `enabled`.

    Jalankan `terraform apply`.
  </Step>

  <Step title="Hancurkan resource">
    Periksa channel di claude.ai terlebih dahulu, karena penghapusan juga menghapus konfigurasi yang tidak ditampilkan Terraform, seperti daftar plugin channel.

    Selanjutnya, [ekspor transkrip apa pun](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-remote-sessions) yang harus Anda simpan. Transkrip tersebut menyebut channel berdasarkan [ID agent](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/activity-feed-events#ids)-nya. Kemudian, hapus blok resource dan jalankan `terraform apply` lagi.
  </Step>
</Steps>

Jika apply gagal, periksa [kapan API menolak penghapusan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform-rules#removal-conditions) atau cari error tersebut di [pemecahan masalah Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting).

## Pertimbangan

Terraform membatalkan pengeditan manual. Apply berikutnya membatalkan sebagian besar [perubahan yang dibuat di luar Terraform](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform-rules#outside-changes). Untuk mencegah sebagian besar pengeditan manual sebelum terjadi, gunakan [mode hanya-baca Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode).

## Referensi

<CardGroup cols={2}>
  <Card title="Aturan Terraform Claude Tag" icon="code" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform-rules">
    Cari resource, data source, dan apa yang dikosongkan atau dihapus oleh apply
  </Card>

  <Card title="Nilai pengaturan dan pewarisan Claude Tag" icon="sliders" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values">
    Cari nilai, batas, dan aturan pewarisan setiap pengaturan
  </Card>
</CardGroup>
