---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 1bb4d625d7abedef3973127307c68eafd097950132cd67c86a8cafbfefdc1eb1
---

---
title: Field status dan event Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events
description: Cari nilai status, fitur, dan event perubahan status pelanggan saat Anda menawarkan Enterprise Frontier Safeguards.
---

Halaman ini mencantumkan field dan event [profil pengguna](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#how-it-works) yang melaporkan status pelanggan Anda di [Enterprise Frontier Safeguards (EFS)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms).

## Field `programs.efs`

Status pelanggan ada di `programs.efs` (csharp, go: `Programs.Efs`) saat Anda mengambil profil pengguna mereka dengan `GET /v1/user_profiles/{id}`. Mencantumkan profil pengguna mengembalikan field tersebut sebagai `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`).

(See `user_profile_efs_program` on `user_profiles` in [the API reference](https://platform.claude.com/docs/id/api/user_profiles#user_profile_efs_program).)

Untuk profil pengguna yang disetujui, `programs.efs` terlihat seperti ini:

```json
{
  "status": "active",
  "features": {
    "data_retention_exemption": { "status": "active" },
    "cmek": { "status": "active" },
    "storage": { "status": "active" },
    "human_review_exemption": { "status": "active" }
  }
}
```

Field `status` bernilai `pending`, `active`, atau `rejected`, sebagaimana dijelaskan di [Tunggu persetujuan Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-status).

Field `features` menyatakan apa yang dicakup oleh persetujuan. `status` setiap fitur bernilai `active` atau `inactive`. Berikut adalah fitur-fitur tersebut dan apa yang dapat digunakan oleh lalu lintas pelanggan melalui masing-masing fitur:

* `data_retention_exemption`: Model yang biasanya [memerlukan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)
* `cmek`: [Kunci enkripsi yang dipegang oleh Anda atau pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-managed-keys)
* `storage`: [Bucket yang dipegang oleh Anda atau pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-owned-storage)
* `human_review_exemption`: Workspace dengan [Anthropic Human Review dinonaktifkan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review)

Aturan berikut berlaku untuk field ini:

* Untuk pelanggan yang Anda tandai, keempat fitur biasanya menjadi `active` dalam hitungan detik setelah persetujuan, meskipun bisa memakan waktu beberapa menit.
* Sebuah fitur dapat menjadi `inactive` sementara `programs.efs.status` (csharp, go: `Programs.Efs.Status`) tetap `active`.
* Perubahan status tidak selalu memperbarui `updated_at` (java, php: `updatedAt`; csharp, go: `UpdatedAt`) profil pengguna, sehingga field tersebut tidak menunjukkan pelanggan mana yang perlu diperiksa lagi.
* Field `programs.edc` tidak berlaku. Field ini melaporkan [Enterprise Data Controls](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#enterprise-data-controls), yang tidak dapat Anda tawarkan kepada pelanggan Anda.

## Event perubahan status

Event `user_profile.program_status_updated` menyatakan bahwa status EFS pelanggan mungkin telah berubah. Anthropic mengirimkannya, misalnya, saat menyetujui atau menarik persetujuan, saat sebuah fitur menjadi `inactive`, atau setelah Anda [mengakhiri EFS untuk pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-offboard#remove-a-mark). Untuk mendaftarkan endpoint webhook agar berlangganan dan menindaklanjuti setiap event, ikuti [Terima event perubahan status](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#receive-status-change-events).

Event ini tidak membawa status. `data.user_profile_id`-nya menyebutkan profil pengguna pelanggan:

```json
{
  "type": "event",
  "id": "whe_8c1d3e7a2f9b4d6e0a5c7f1b3d9e2a4c",
  "created_at": "2026-11-20T17:02:41Z",
  "data": {
    "type": "user_profile.program_status_updated",
    "user_profile_id": "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    "id": "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    "organization_id": "org_011CZkZBj9RsYd3wNcHvKq6t"
  }
}
```

Anda mungkin menerima beberapa event untuk satu perubahan, dengan nilai `id` tingkat atas yang berbeda, atau event tanpa perubahan yang terlihat di `programs.efs` (csharp, go: `Programs.Efs`).

Perubahan berikut tidak mengirimkan event, sehingga memerlukan [pemeriksaan terjadwal](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#respond-to-status-changes):

* Perubahan ke `pending` karena Anda [menandai pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible)
* Penolakan profil pengguna tanpa persetujuan EFS
* Perubahan sebelum Anda mendaftarkan endpoint webhook atau saat endpoint tersebut dinonaktifkan
* Perubahan yang percobaan ulang pengiriman terakhirnya gagal
* Penghapusan profil pengguna

## Selengkapnya tentang EFS untuk pelanggan Anda

<CardGroup cols={3}>
  <Card title="Menawarkan EFS kepada pelanggan Anda" icon="shield" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms">
    Cara kerjanya, dan jalur mana yang sesuai.
  </Card>

  <Card title="Menyiapkan organisasi Anda" icon="settings" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up">
    Ketentuan, bucket, dan workspace, cukup sekali.
  </Card>

  <Card title="Pemecahan masalah" icon="wrench" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting">
    Perubahan yang ditolak, kontrol yang tidak ada, dan kode error.
  </Card>
</CardGroup>

## Referensi lainnya

<CardGroup cols={2}>
  <Card title="Aturan workspace dan platform" icon="sitemap" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules">
    Kredensial, Access Transparency, dan platform lain.
  </Card>

  <Card title="Pencarian bucket dan file penyiapan" icon="file" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files">
    Temukan bucket, gunakan kembali workspace yang ditautkan, dan tinjau file-nya.
  </Card>
</CardGroup>
