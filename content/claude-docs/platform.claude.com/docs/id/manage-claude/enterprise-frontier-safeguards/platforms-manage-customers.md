---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 35dd436a2dcec5ea29c1edd490831628c9d5dd30047d3ed5a12b7ef578eb65b5
---

---
title: Mengelola pelanggan di Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers
description: Lacak persetujuan, tinjau Safety Cases, telusuri catatan akses, dan tanggapi ketika kunci atau bucket pelanggan gagal.
---

Anthropic dapat menarik persetujuan pelanggan untuk [Enterprise Frontier Safeguards (EFS)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms), lalu menolak permintaan mereka di workspace yang EFS-nya aktif. Pemeriksaan rutin setelah Anda [melakukan onboarding pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard) dapat mendeteksi perubahan seperti itu lebih cepat daripada permintaan yang gagal.

## Lacak status persetujuan

Secara terjadwal, ambil [profil pengguna](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#how-it-works) setiap pelanggan dan baca `programs.efs` (csharp, go: `Programs.Efs`), seperti pada [Tunggu persetujuan Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-status). [Event perubahan status](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#receive-status-change-events) memungkinkan Anda memeriksa lebih cepat, tetapi tidak mencakup setiap perubahan, jadi tetap pertahankan jadwal tersebut.

| Yang Anda baca | Yang harus dilakukan |
| ----- | ----- |
| `programs.efs.status` (csharp, go: `Programs.Efs.Status`) bernilai `rejected` | [Pindahkan lalu lintas pelanggan dari EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-offboard#move-off-efs). |
| `programs.efs` (csharp, go: `Programs.Efs`) bernilai `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`) setelah Anda menghapus [tanda kelayakan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible) | Ini memang diharapkan. |
| `programs.efs` (csharp, go: `Programs.Efs`) bernilai `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`), dan Anda tidak menghapus tanda | Ikuti [Pelanggan tidak memiliki status](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting#no-status). |
| Sebuah [fitur yang Anda andalkan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events#programs-field) bernilai `inactive` | Jika Anda tidak menghapus tanda, tanyakan kepada tim akun Anthropic Anda. |

Untuk pelanggan yang mendapatkan zero data retention (ZDR) alih-alih EFS, ikuti [aturan untuk menghentikan ZDR](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-with-zdr) sebagai pengganti baris `rejected` dan `inactive`.

### Terima event perubahan status

Webhook organisasi hanya tersedia di Claude Platform, dan organisasi yang disetujui untuk menawarkan EFS biasanya tidak perlu meminta akses ke webhook tersebut. Langkah-langkah berikut memberi Anda event ketika status pelanggan mungkin telah berubah:

<Steps>
  <Step title="Berlangganan event">
    Daftarkan endpoint webhook organisasi untuk berlangganan **Status program diperbarui** di Claude Console, atau cantumkan `user_profile.program_status_updated` di `enabled_events` (java, php: `enabledEvents`; csharp, go: `EnabledEvents`) melalui API. Untuk mendaftarkan endpoint, memverifikasi tanda tangan, dan menangani event duplikat, ikuti [Webhook organisasi](https://platform.claude.com/docs/id/manage-claude/organization-webhooks).
  </Step>

  <Step title="Tangani setiap event">
    Pada setiap event, ambil profil pengguna yang disebutkan oleh `data.user_profile_id`, lalu tindak lanjuti `programs.efs` (csharp, go: `Programs.Efs`)-nya seperti pada [Lacak status persetujuan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#respond-to-status-changes). Status tersebut bisa lebih baru daripada event-nya. Error 404 pada permintaan itu berarti profil pengguna telah dihapus.
  </Step>
</Steps>

[Referensi event perubahan status](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events#status-change-events) mencantumkan field event tersebut dan perubahan yang tidak dilaporkannya. Jika pendaftaran endpoint mengembalikan error 403 atau 404, ikuti [perbaikan pendaftaran webhook](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting#webhook-errors).

## Gunakan daftar kelayakan terbaru

[Periksa apakah ada versi baru](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#when-theres-a-new-version) dari [daftar kelayakan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-eligibility), dan gunakan daftar tersebut untuk pelanggan yang belum Anda tandai.

Pelanggan yang memenuhi syarat saat pertama kali Anda melayani mereka dengan EFS tetap memenuhi syarat, meskipun mereka keluar dari daftar, kecuali Anthropic memberi tahu Anda sebaliknya.

## Tinjau Safety Cases pelanggan Anda

Ketika Anda [memegang bucket pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#choose-who-holds-keys-and-buckets), tim Anda mengikuti [Tinjau Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases). Untuk mempersempit [polling untuk Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#poll) Anda ke pelanggan tersebut, tambahkan ID profil pengguna mereka sebagai parameter kueri `user_profile_id` (java: `userProfileId`; php: `userProfileID`; csharp, go: `UserProfileID`). Filter tersebut dapat melewatkan sebuah Safety Case. Untuk memeriksanya, ambil daftarnya tanpa filter itu dan cocokkan `transcripts[].user_profile_id` (java: `transcripts[].userProfileId`; php: `transcripts[].userProfileID`; csharp, go: `Transcripts[].UserProfileID`).

Untuk menemukan pelanggan dari sebuah pesan, cari ID pesan tersebut di [log ID pesan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#name-the-customer) Anda.

<Warning>
  Safety Case yang menyebutkan profil pengguna satu pelanggan juga dapat mencantumkan pesan pelanggan lain. Sebelum Anda menunjukkannya kepada pelanggan tersebut, sisakan hanya pesan yang Anda kirim dengan profil pengguna mereka.
</Warning>

Pelanggan yang memegang bucket mereka sendiri meninjau Safety Cases mereka sendiri, dan Anda tidak dapat menanggapinya. Anda tetap menjadi kontak pelanggan Anda untuk Safety Cases, dan [FAQ Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq) tidak mencakup perusahaan yang mendapatkan EFS melalui Anda.

## Telusuri catatan Access Transparency hingga ke pelanggan

Catatan Access Transparency masuk ke [Activity Feed Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) Anda, bukan langsung ke pelanggan Anda. [Periksa Access Transparency](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#check-access-transparency) di sana.

Untuk menemukan pelanggan dari sebuah catatan, baca `user_profile_id`-nya. Jika tidak ada, cocokkan `resource_details.id`-nya, yaitu ID pesan, dengan log Anda. Catatan tanpa satu pun dari kedua field tersebut tidak menyebutkan pelanggan.

Di Claude Platform, saat ini tidak ada catatan [Access Transparency](https://platform.claude.com/docs/id/manage-claude/access-transparency) untuk data keselamatan di dalam bucket, sehingga [data keselamatan tersegel](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-owned-storage#what-is-stored) pelanggan Anda tidak memiliki catatan tersebut.

## Beri tahu pelanggan ketika kunci atau bucket mereka gagal

Ketika kunci dicabut atau dinonaktifkan, atau bucket gagal dalam [pemeriksaan harian](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage-manage#bucket-health)-nya, Anthropic biasanya mengirim email ke organisasi Anda, bukan ke pelanggan Anda. Beri tahu pelanggan yang memegang kunci atau bucket tersebut, agar mereka dapat memperbaiki kegagalan di akun cloud mereka. Jangan hanya mengandalkan email tersebut. Minta pelanggan yang memiliki bucket sendiri untuk memeriksa bahwa objek baru terus tiba.

Di Claude Platform, Anda juga dapat berlangganan [event kunci enkripsi](https://platform.claude.com/docs/id/manage-claude/organization-webhooks#encryption-key-events) dan [event penyimpanan milik pelanggan](https://platform.claude.com/docs/id/manage-claude/organization-webhooks#customer-owned-storage-events). Pemulihan berjalan sama seperti untuk [kunci yang gagal](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-managed-keys#if-your-key-stops-working) atau [bucket yang gagal](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage-manage#if-your-bucket-stops-working) lainnya.

## Referensi

<CardGroup cols={2}>
  <Card title="Field status dan event" icon="book" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events">
    Nilai status, fitur, dan event perubahan.
  </Card>

  <Card title="Pencarian bucket dan file penyiapan" icon="file" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files">
    Temukan bucket, gunakan kembali workspace yang ditautkan, dan tinjau file-nya.
  </Card>
</CardGroup>

## Topik terkait

<CardGroup cols={2}>
  <Card title="Mengakhiri EFS untuk pelanggan" icon="lock" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-offboard">
    Pindahkan lalu lintas, hapus tanda, atau hapus profil pengguna.
  </Card>

  <Card title="Pemecahan masalah" icon="wrench" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting">
    Perubahan yang ditolak, kontrol yang tidak ada, dan kode error.
  </Card>
</CardGroup>
