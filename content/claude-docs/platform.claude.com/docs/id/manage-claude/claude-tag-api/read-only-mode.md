---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 635cb44e037428a1e482af361b69d192d5a9f400e5ebebc7fed6c0213d3ddb71
---

---
title: Mode hanya-baca Claude Tag
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode
description: Hentikan sebagian besar perubahan manual di claude.ai dan Slack agar pipeline Anda menjadi sumber utama pengaturan.
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

Mode hanya-baca adalah pengaturan organisasi yang membatasi perubahan manual pada Claude Tag di claude.ai dan Slack. Mode ini membantu menjaga Claude tetap berperilaku sesuai yang ditetapkan oleh pipeline Anda: skrip atau [konfigurasi Terraform](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/terraform) yang memanggil [Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api).

## Kapan menggunakan mode hanya-baca

Gunakan mode hanya-baca ketika Anda:

* Ingin perubahan pada pengaturan Claude melalui pipeline Anda
* Menemukan bahwa perubahan yang dilakukan orang membatalkan apa yang telah ditetapkan pipeline Anda

## Cara kerja mode hanya-baca

Misalkan pipeline Anda menonaktifkan Claude di sebuah channel, lalu seseorang mengaktifkan Claude di claude.ai. Selama mode hanya-baca nonaktif, perubahan orang tersebut tetap berlaku hingga pipeline Anda menetapkan nilainya lagi. Selama mode ini aktif, claude.ai menolak perubahan tersebut.

Mode hanya-baca membuat claude.ai dan Slack menolak jenis-jenis perubahan berikut oleh seseorang, bahkan oleh pemilik organisasi:

* Mengaktifkan atau menonaktifkan Claude
* Mengubah [nilai pengaturan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#settings) lainnya, seperti instruksi dan model
* Melampirkan dan melepas [Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles), yang memberi Claude akses ke hal-hal seperti repositori
* Menyiapkan atau menghapus channel di pengaturan administratif claude.ai
* Memutuskan koneksi workspace Slack di claude.ai

[Aturan mode hanya-baca Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode-rules) mencantumkan pengecualiannya. Misalnya, orang masih dapat mengedit isi sebuah Bundle.

Setiap endpoint API merespons dengan cara yang sama, baik mode hanya-baca aktif maupun nonaktif.

## Mengaktifkan mode hanya-baca

Minta pemilik organisasi untuk mengaktifkan **API / Terraform read-only mode** di claude.ai. Opsi ini ada di [tab **Advanced** pada halaman **Slack** Claude Tag](https://claude.ai/admin-settings/claude-tag/channels/slack?scopeTab=advanced). Terlepas dari labelnya, mode ini membatasi orang, bukan API atau Terraform.

Tidak ada endpoint yang membaca atau mengubah mode ini, sehingga pemilik juga memeriksanya atau menonaktifkannya di sana.

## Pertimbangan

Mode hanya-baca memiliki dua batasan yang perlu diantisipasi:

* **Orang masih dapat memperluas akses Claude:** Mode hanya-baca mengizinkan beberapa [perubahan Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode-rules#bundle-changes). Untuk mendeteksi sebagian di antaranya, minta pipeline Anda membandingkan repositori, plugin, kredensial, dan domain setiap Bundle dengan yang telah ditetapkannya.
* **Beberapa perubahan yang ditolak tidak memiliki endpoint:** Untuk [perubahan yang juga tidak dapat dilakukan oleh API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode-rules#needs-mode-off), seperti memutuskan koneksi workspace, pemilik harus menonaktifkan mode hanya-baca. Mode ini tidak menolak apa pun hingga pemilik mengaktifkannya kembali.

## Referensi

<CardGroup cols={2}>
  <Card title="Aturan mode hanya-baca Claude Tag" icon="lock" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode-rules">
    Cari tahu perubahan manual mana yang ditolak dan diizinkan oleh mode ini
  </Card>

  <Card title="Nilai pengaturan dan pewarisan Claude Tag" icon="sliders" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values">
    Cari tahu nilai, batasan, dan aturan pewarisan setiap pengaturan
  </Card>
</CardGroup>
