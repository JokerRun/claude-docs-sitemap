---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 489bd1a709234f71f32bd5292e9af2f7522595ac96c369b16236e4b41d77523f
---

---
title: Aturan kelayakan pelanggan untuk Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules
description: Cara kerja kriteria tertulis dan tanda Anda, serta cara melayani pelanggan yang tidak mendapatkan Enterprise Frontier Safeguards.
---

Tidak setiap pelanggan dapat memperoleh [Enterprise Frontier Safeguards (EFS)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms) melalui Anda. Saat Anda [melakukan onboarding pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard), aturan ini menentukan cara Anda menetapkan kelayakan mereka dan cara Anda melayani mereka tanpa EFS.

## Kriteria yang disetujui Anthropic secara tertulis

Jika Anthropic menyetujui kriteria kelayakan Anda secara tertulis, terapkan kriteria tersebut pada pelanggan terlebih dahulu. Catat kriterianya, tanggalnya, dan hasilnya. Jika pelanggan memenuhinya dan memiliki [perjanjian langsung dengan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-eligibility), [tandai pelanggan sebagai memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible) tanpa daftar. Jika mereka tidak memenuhi kriteria tersebut, periksa juga [daftar kelayakan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-eligibility) Anthropic.

## Tanda Anda dan tautan verifikasi

Untuk pelanggan yang Anda tandai, Anthropic menerima tanda Anda sebagai pengganti verifikasinya sendiri. Di Claude Platform, Anda tidak membuat atau mengirimkan tautan verifikasi untuk EFS kepada pelanggan tersebut. Anda juga tidak memerlukan tautan [Verification Portal](https://portal.anthropic.com) yang mungkin ditampilkan Claude Console saat Anda menambahkan atau menandai profil pengguna.

## Pelanggan yang mengajukan permohonan ke Anthropic

Jika Anthropic memberi tahu Anda bahwa pelanggan Anda mengajukan permohonan secara langsung, Anda tidak mendapatkan daftar kelayakan atau menandai pelanggan. Pada jalur ini, setiap pelanggan harus memegang bucket dan kunci mereka sendiri. Setiap pelanggan juga meninjau Safety Cases mereka sendiri.

Untuk langkah-langkahnya, lihat [Lakukan onboarding pelanggan yang mengajukan permohonan ke Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#customers-who-apply).

## Satu permintaan untuk membuat dan menandai

Untuk membuat dan menandai [profil pengguna](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#how-it-works) sekaligus, tambahkan dua hal ke [permintaan pembuatan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#send-the-create-request):

* Beta `platform-efs-attestation-2026-11-05`
* `policy_attestations` (java, php: `policyAttestations`; csharp, go: `PolicyAttestations`) dari [Tandai setiap pelanggan akhir yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer)

Keduanya sama untuk EFS seperti untuk zero data retention (ZDR). Di SDK dan CLI, panggil metode pembuatan beta dan teruskan beta tersebut.

## Pelanggan tanpa EFS

Untuk pelanggan yang tidak memenuhi syarat atau tidak mendapatkan EFS maupun ZDR dari Anda, buat profil pengguna jika mereka belum memilikinya, tetapi jangan menandainya. Permintaan mereka membawa ID profil tersebut dan melewati [workspace tanpa EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#workspace-without-efs).

<Warning>
  Jika [Access Transparency](https://platform.claude.com/docs/id/manage-claude/access-transparency) aktif untuk workspace tanpa EFS atau untuk seluruh organisasi Anda, Anthropic dapat menolak permintaan ini, karena profil pengguna tersebut belum disetujui. Sebelum Anda mengirimkannya, tanyakan kepada tim akun Anthropic Anda cara melayani pelanggan ini.
</Warning>

Jangan pernah menggunakan workspace yang EFS-nya aktif, karena EFS berlaku untuk setiap permintaan di sana dan bucket Anda menyimpan data keselamatannya. Untuk pelanggan yang sudah menggunakan EFS, ikuti [Pindahkan lalu lintas pelanggan dari EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-offboard#move-off-efs).

## Pelanggan yang mendapatkan ZDR alih-alih EFS

ZDR menggunakan tanda yang sama dengan EFS, tetapi memiliki ketentuan dan workspace-nya sendiri. Untuk menyiapkannya dan menandai pelanggan yang memenuhi syarat, ikuti [Memeriksa pelanggan akhir mana yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility). Jika pelanggan Anda mengajukan permohonan ke Anthropic secara langsung, ikuti [Memungkinkan pelanggan akhir mengajukan permohonan zero data retention](https://platform.claude.com/docs/id/manage-claude/user-profiles/end-customer-applications) sebagai gantinya.

Anthropic dapat menolak atau menarik ZDR untuk pelanggan yang Anda tandai, dan workspace untuk lalu lintas ZDR mungkin tetap melayani mereka tanpa error. Karena tandanya digunakan bersama, status mereka ada di `programs.efs.status` (csharp, go: `Programs.Efs.Status`). [Lacak status secara terjadwal](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#respond-to-status-changes), dan tindak lanjuti hasil berikut:

| Status | Yang harus dilakukan |
| ----- | ----- |
| `rejected` | Hentikan ZDR, [hapus tanda mereka](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#remove-a-mark), dan perlakukan mereka sebagai [pelanggan tanpa EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs). |
| `active`, tetapi [fitur `data_retention_exemption`](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events#programs-field) tetap `inactive` selama lebih dari beberapa menit | Hentikan ZDR.<br />Pertahankan tanda, karena menghapusnya akan mengakhiri persetujuan EFS mereka. |
| `pending` setelah sebelumnya `active` | Hentikan ZDR. |

Untuk menghentikan ZDR, pindahkan permintaan mereka untuk model yang berada di bawah ketentuan ZDR Anda ke [retensi 30 hari](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic). Status tidak menampilkan setiap penolakan, jadi lakukan hal yang sama setiap kali Anthropic meminta Anda melakukannya.

## Pelanggan yang menyediakan Claude untuk pelanggan mereka sendiri

Jika pelanggan menyediakan Claude untuk pelanggan mereka sendiri, [langkah-langkah onboarding](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard) hanya dapat memberikan EFS untuk penggunaan internal pelanggan tersebut. Jika mereka memenuhi syarat dan menginginkannya, minta mereka memberi tahu Anda permintaan mana yang bersifat internal. Untuk menanyakan tentang EFS bagi pelanggan mereka sendiri, hubungi tim akun Anthropic Anda.

Gunakan dua profil pengguna untuk pelanggan ini, dan catat mana yang mana:

* **Penggunaan internal:** Kirim permintaan ini melalui workspace yang EFS-nya aktif, dengan profil pengguna yang disiapkan oleh langkah-langkah onboarding khusus untuk penggunaan ini.
* **Pelanggan mereka sendiri:** Kirim permintaan ini melalui workspace tanpa EFS, dengan profil pengguna yang lain. Perlakukan pelanggan-pelanggan tersebut bersama-sama sebagai satu [pelanggan tanpa EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs).

## Referensi

<CardGroup cols={2}>
  <Card title="Aturan workspace dan platform" icon="sitemap" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules">
    Kredensial, Access Transparency, dan platform lain.
  </Card>

  <Card title="Field status dan event" icon="book" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events">
    Nilai status, fitur, dan event perubahan.
  </Card>
</CardGroup>

## Topik terkait

<CardGroup cols={2}>
  <Card title="Melakukan onboarding pelanggan" icon="check" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard">
    Dapatkan persetujuan untuk profil pengguna pelanggan.
  </Card>

  <Card title="Mengakhiri EFS untuk pelanggan" icon="lock" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-offboard">
    Pindahkan lalu lintas, hapus tanda, atau hapus profil pengguna.
  </Card>
</CardGroup>
