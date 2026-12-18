---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-whole-application
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 728f3d43f6823f51b7cefde485b06ed4081ab5189684644ce3e1be3cf181f6f1
---

---
title: Menggunakan satu profil pengguna untuk seluruh aplikasi Anda
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-whole-application
description: Dapatkan persetujuan untuk satu profil pengguna bagi seluruh aplikasi Anda, ketika jalur Anda tidak memerlukan pemeriksaan kelayakan, dan kirim ID-nya pada setiap permintaan.
---

Jika Anda menjawab Tidak pada [pertanyaan tentang pengguna akhir Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#who-must-be-eligible) dan Anda memegang kunci dan bucket, satu profil pengguna mencakup seluruh aplikasi Anda untuk [Enterprise Frontier Safeguards (EFS)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms). Anda tidak memerlukan pemeriksaan kelayakan maupun [tanda kelayakan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible). Gunakan profil pengguna tersebut hanya dengan kunci dan bucket itu.

Jalur ini untuk Claude Platform. Di [platform cloud](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms), termasuk Claude Platform on AWS, tanyakan kepada tim akun Anda sebelum Anda membuat profil pengguna apa pun. [Ketersediaan EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#availability) menjelaskan dari mana Anda perlu memulai di platform Anda.

## 1. Dapatkan persetujuan untuk profil pengguna

Pertama, [siapkan organisasi Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up). Anda memerlukan satu profil pengguna yang telah disetujui. Tetap gunakan profil yang sudah disetujui, meskipun penyiapan membuat profil lain.

Claude Console mungkin menanyakan tentang pengguna akhir Anda saat Anda [membuat workspace yang EFS-nya aktif](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#set-up-key-and-bucket) atau mengaktifkan EFS untuknya. Jika Anda belum memiliki profil pengguna yang disetujui, langkah berikutnya bergantung pada pertanyaan tersebut:

* **Jika menanyakan:** Menjawab **Tidak** dengan EFS dipilih akan membuat atau memilih profil pengguna, yang [ditandai sebagai non-promptable](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings). Salin ID yang ditampilkan Console, lalu [tunggu persetujuan Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-status).
* **Jika tidak menanyakan, atau Anda menggunakan Admin API:** [Buat profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#send-the-create-request) dan mintalah persetujuan EFS kepada tim akun Anthropic Anda.

## 2. Kirim ID profil pengguna pada setiap permintaan

Kirim ID di header `anthropic-user-profile-id`, melalui workspace yang EFS-nya aktif. [Tambahkan ID profil pengguna ke setiap permintaan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#name-the-customer) berisi detail API-nya.

Profil pengguna tidak membedakan pelanggan Anda satu sama lain, jadi catat ID yang Anda gunakan untuk pelanggan tersebut bersama setiap ID pesan.

## Verifikasi

Setelah persetujuan dan sebelum lalu lintas sungguhan, [kirim permintaan uji](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#test-your-setup) dan periksa bahwa objek baru muncul di bucket Anda.

## Referensi

<CardGroup cols={2}>
  <Card title="Aturan workspace dan platform" icon="sitemap" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules">
    Kredensial, Access Transparency, dan platform lain.
  </Card>

  <Card title="Field status dan event" icon="book" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events">
    Nilai status, fitur, dan event perubahan.
  </Card>
</CardGroup>
