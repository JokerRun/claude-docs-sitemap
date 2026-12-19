---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules
fetched_at: 2026-12-19T02:10:55.234426Z
sha256: 5b68bf94e8b8d1863925d42a370d732a17ff4ab6d56d4d81426a90c2f3e44009
---

---
title: Aturan workspace dan platform untuk menawarkan Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules
description: Temukan informasi tentang kredensial, pilihan workspace, Access Transparency, workspace yang sudah ada, dan platform lain saat Anda menawarkan Enterprise Frontier Safeguards.
---

Halaman ini mencantumkan aturan kredensial, workspace, dan platform untuk menawarkan [Enterprise Frontier Safeguards (EFS)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms) kepada pelanggan Anda.

## Kredensial untuk panggilan onboarding

Panggilan onboarding adalah panggilan profil pengguna dan daftar kelayakan yang [melakukan onboarding pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard). Panggilan ini berfungsi dengan kredensial untuk workspace mana pun di organisasi yang membawa lalu lintas pelanggan Anda.

Gunakan salah satu kredensial berikut:

* **Di mesin Anda sendiri:** [Masuk melalui CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication)
* **Untuk workload:** Token [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#set-up-federation) dengan scope `workspace:developer`

## Workspace untuk sebuah permintaan

Permintaan Messages API melewati workspace tempat kredensialnya bertindak. Permintaan melalui workspace yang salah dapat berhasil tanpa EFS. Pilih workspace tersebut berdasarkan jenis kredensial:

* **Masuk melalui CLI:** [Masuk dengan profil CLI untuk workspace tersebut](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#switch-between-workspaces), aktifkan dengan `ant profile activate <profile>`, lalu periksa dengan `ant auth status`.
* **Token federasi:** Jika aturan federasi Anda mencakup lebih dari satu workspace, tetapkan `workspace_id` dalam [pertukaran token federasi](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#authenticate-from-your-workload).
* **Kredensial untuk lebih dari satu workspace:** Pilih workspace dengan header `anthropic-workspace-id`.
* **Kunci API pengembang untuk satu workspace:** [Scope kunci tersebut](https://platform.claude.com/docs/id/manage-claude/api-keys#scope) menentukan workspace-nya.

## Kapan dan di mana Access Transparency aktif

Access Transparency adalah catatan Compliance API tentang akses ke data Anda oleh personel Anthropic, untuk [semua yang dicakup Access Transparency](https://platform.claude.com/docs/id/manage-claude/access-transparency#what-access-transparency-covers). Jika terdapat perbedaan, aturan di bagian ini menggantikan aturan di halaman [Access Transparency](https://platform.claude.com/docs/id/manage-claude/access-transparency) dan di bagian [Periksa Access Transparency](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#check-access-transparency) dalam panduan EFS.

Aturan ini berlaku di Claude Platform, Claude Platform on AWS, dan Claude Models on Google Cloud (Anthropic managed). Setelah [penyiapan oleh Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#anthropic-setup), Access Transparency aktif secara permanen untuk satu workspace dalam satu waktu di organisasi yang membawa lalu lintas pelanggan Anda:

| Topik | Aturan |
| ----- | ----- |
| Yang mengaktifkannya | Mengaktifkan EFS atau menonaktifkan [Anthropic Human Review](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review) untuk sebuah workspace, baik baru maupun yang sudah ada. Mendaftarkan bucket tidak mengaktifkan apa pun. |
| Di mana aktif | Hanya di workspace tersebut. Workspace Anda yang lain tidak mendapatkan catatan kecuali Access Transparency sudah aktif untuk seluruh organisasi Anda. |
| Kapan mulai mencatat | Hingga 2 jam setelah diaktifkan, termasuk di workspace baru. Akses selama jam-jam tersebut mungkin tidak tercatat. |
| Workspace baru | Workspace yang Anda buat dengan EFS aktif sudah memiliki Access Transparency aktif sebelum permintaan pertamanya, tetapi pencatatan tetap dapat dimulai hingga 2 jam kemudian. |
| Workspace yang sudah membawa lalu lintas | Permintaan yang dikirim segera setelah Access Transparency aktif dapat tetap tidak tercakup selama permintaan tersebut disimpan. Memindahkan lalu lintas tersebut ke workspace baru akan menghindari celah yang berkepanjangan ini. |

## Workspace yang sudah ada dan Legacy ZDR

Jika workspace tersebut ditautkan ke satu pelanggan, ikuti [aturan untuk workspace yang ditautkan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files#existing-linked-workspace). Jika workspace tersebut menggunakan [Legacy zero data retention (Legacy ZDR)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq#glossary), Anda tidak dapat mengaktifkan EFS untuknya, jadi [buat workspace baru](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#set-up-key-and-bucket).

Jika tidak, langkah-langkah berikut mengaktifkan EFS di workspace mana pun yang sudah ada, kecuali Workspace Default:

<Steps>
  <Step title="Periksa apa yang berubah">
    Baca [apa yang berubah saat EFS diaktifkan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#set-up-key-and-bucket). Jika workspace tersebut membawa lalu lintas, baca juga [kapan Access Transparency aktif](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#when-it-turns-on).
  </Step>

  <Step title="Dapatkan persetujuan untuk profil pengguna">
    Jika workspace tersebut membawa lalu lintas, dapatkan persetujuan untuk profil pengguna pelanggannya dan [kirim ID mereka](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#name-the-customer). Pindahkan lalu lintas lainnya keluar. Setelah EFS aktif, Anthropic dapat menolak permintaan tanpa ID yang disetujui.
  </Step>

  <Step title="Aktifkan EFS">
    Di halaman **Retensi data** workspace tersebut di Claude Console, pilih **Enterprise Frontier Safeguards**, bucket Anda untuk [kedua pengaturan penyimpanan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-owned-storage#the-two-storage-settings), dan kunci Anda jika Anda menggunakannya. Kemudian, simpan. Jika halaman tersebut menanyakan tentang pengguna akhir Anda, jawab seperti pada [Buat workspace](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up?method=console#console-workspace).

    Dengan Admin API, aktifkan EFS dalam satu permintaan yang [melampirkan bucket dan menonaktifkan Human Review](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-attach). Dalam permintaan tersebut, [sebutkan bucket yang sama di kedua field penyimpanan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-attach-transcripts), `safeguards_storage` (java, php: `safeguardsStorage`; csharp, go: `SafeguardsStorage`) dan `transcripts_storage` (java, php: `transcriptsStorage`; csharp, go: `TranscriptsStorage`).
  </Step>
</Steps>

## Lalu lintas yang mencakup PHI

Untuk [menjauhkan informasi kesehatan yang dilindungi (PHI) dari EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#phi), gunakan dua organisasi untuk lalu lintas pelanggan Anda:

* **Organisasi saat ini:** Terus membawa lalu lintas yang mencakup PHI dan tidak mendapatkan EFS.
* **Organisasi kedua:** Membawa lalu lintas tanpa PHI. Organisasi ini diatur ke **Customer use** dan terpisah dari organisasi internal Anda.

Jika Verification Portal menawarkan organisasi untuk penggunaan pelanggan, buat atau tautkan organisasi kedua di sana. Jika tidak, tanyakan kepada tim akun Anthropic Anda. Setelah Anda menerima ketentuan, siapkan EFS dan lakukan onboarding pelanggan di organisasi kedua.

## Penyiapan di platform lain

Di Claude Models on Google Cloud (Anthropic managed) dan Claude Platform on AWS, [perusahaan yang disetujui](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#become-a-platform-provider) tidak perlu meminta akses ke EFS. Langkah-langkah berikut memulai penyiapan:

<Steps>
  <Step title="Terima ketentuan">
    Sebagai admin, buka halaman [Program](https://platform.claude.com/settings/programs) di Console dan klik **Buka Portal Verifikasi**. Kemudian, ikuti [Terima ketentuan di Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-claude-models-on-google-cloud-anthropic-managed#accept-the-terms) atau [Terima ketentuan di Claude Platform on AWS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-claude-platform-on-aws#accept-the-terms).
  </Step>

  <Step title="Tunggu tim akun Anda">
    Hubungi tim akun Anthropic Anda untuk langkah penyiapan berikutnya. Jangan memulainya sampai tim tersebut mengonfirmasi [penyiapan oleh Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#anthropic-setup).
  </Step>
</Steps>

Empat hal lain berbeda di platform ini:

* Untuk menggunakan EFS bagi pekerjaan tim Anda sendiri di [organisasi internal](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization), hubungi tim akun Anda alih-alih menggunakan portal.
* Untuk [menggunakan satu profil pengguna untuk seluruh aplikasi Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-whole-application), tanyakan kepada tim akun Anda sebelum Anda membuat profil pengguna apa pun.
* Untuk menyiapkan [bucket dan kunci yang dipegang pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket), tanyakan langkah-langkahnya kepada tim akun Anda sebelum pelanggan membuat apa pun.
* Untuk mendapatkan [daftar kelayakan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-eligibility), unduh dengan API dari organisasi Claude Platform yang telah disetujui untuk menawarkan EFS dan telah menerima ketentuan EFS. Tim akun Anda juga dapat mengirimkan file tersebut.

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
  <Card title="Field status dan event" icon="book" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events">
    Nilai status, fitur, dan event perubahan.
  </Card>

  <Card title="Pencarian bucket dan file penyiapan" icon="file" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files">
    Temukan bucket, gunakan kembali workspace yang ditautkan, dan tinjau file-nya.
  </Card>
</CardGroup>
