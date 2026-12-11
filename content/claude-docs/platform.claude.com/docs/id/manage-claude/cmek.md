---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/cmek
fetched_at: 2026-12-11T02:15:53.901275Z
sha256: 9af7af9ed55016a0f9e71feae0a9b88e9534fb8f83672e4c61d8112a1741ea2d
---

---
title: Kunci enkripsi yang dikelola pelanggan
url: https://platform.claude.com/docs/id/manage-claude/cmek
description: Gunakan kunci yang Anda pegang di cloud Anda sendiri untuk mengenkripsi data yang disimpan oleh Claude.
---

Tanyakan Claude tentang fitur ini

```text
Baca https://platform.claude.com/docs/id/manage-claude/cmek dan jelaskan kunci enkripsi yang dikelola pelanggan
```

Dengan “customer-managed encryption keys” (kunci enkripsi yang dikelola pelanggan), atau CMEK, Anda membuat kunci di AWS KMS, Google Cloud KMS, atau Azure Key Vault milik Anda sendiri. Anthropic menggunakannya untuk mengenkripsi data tertentu saat diam (at rest). Kunci tersebut tetap berada di bawah kendali Anda, sehingga Anda dapat merotasinya, mengaudit penggunaannya, dan mencabut akses Anthropic.

## Pilih halaman penyiapan Anda

Pilih layanan yang menyimpan kunci Anda. [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed) menggunakan kunci Google Cloud KMS. Claude Platform on AWS menggunakan AWS KMS tetapi memiliki halamannya sendiri.

<CardGroup cols={2}>
  <Card title="AWS KMS" href="https://platform.claude.com/docs/id/manage-claude/cmek-aws-kms">
    Untuk Claude Platform dan Claude Enterprise.
  </Card>

  <Card title="Google Cloud KMS" href="https://platform.claude.com/docs/id/manage-claude/cmek-google-cloud-kms">
    Untuk Claude Platform, Claude Enterprise, dan Claude Models on Google Cloud (Anthropic managed).
  </Card>

  <Card title="Azure Key Vault" href="https://platform.claude.com/docs/id/manage-claude/cmek-azure-key-vault">
    Untuk Claude Platform dan Claude Enterprise.
  </Card>

  <Card title="Claude Platform on AWS" href="https://platform.claude.com/docs/id/manage-claude/cmek-claude-platform-on-aws">
    Untuk organisasi yang sidebar Claude Console-nya menampilkan **Akun dikelola oleh AWS**.
  </Card>
</CardGroup>

Di Claude Platform, Anda juga dapat [menambahkan dan melampirkan kunci enkripsi dengan Admin API](https://platform.claude.com/docs/id/manage-claude/cmek-admin-api).

## Pahami CMEK sebelum Anda menyiapkannya

Produk yang Anda gunakan menentukan apa yang dienkripsi oleh kunci Anda, apa yang tetap berada di bawah kunci Anthropic, dan fitur mana yang dinonaktifkan atau berubah.

<CardGroup cols={2}>
  <Card title="Cara kerja CMEK" href="https://platform.claude.com/docs/id/manage-claude/cmek-how-it-works">
    Bagaimana kunci Anda melindungi data, kapan kunci tersebut mulai berlaku, dan apa yang dapat Anda lihat.
  </Card>

  <Card title="CMEK, retensi data, dan ZDR" href="https://platform.claude.com/docs/id/manage-claude/cmek-data-retention">
    Menggunakan kunci dengan tanpa retensi data (ZDR), dan apa yang dapat dipreservasi oleh Anthropic di luar kunci Anda.
  </Card>

  <Card title="Apa yang dicakup CMEK di Claude Platform" href="https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-platform">
    Cari fitur atau jenis data.
  </Card>

  <Card title="Apa yang dicakup CMEK di Claude Enterprise" href="https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-enterprise">
    Cari fitur, dan lihat apa yang akan diperhatikan oleh pengguna Anda.
  </Card>
</CardGroup>

## Apa yang Anda sepakati

* Setelah Anda melampirkan kunci, Anda [tidak dapat melepas atau menggantinya](https://platform.claude.com/docs/id/manage-claude/cmek-key-lifecycle#what-each-action-does).
* Kunci Anda hanya melindungi data yang ditulis [setelah kunci tersebut mulai berlaku](https://platform.claude.com/docs/id/manage-claude/cmek-how-it-works#when-your-key-takes-effect).
* Jika kunci Anda dihapus, Anthropic tidak dapat memulihkan data yang dilindungi kunci tersebut. Dalam waktu sekitar satu jam setelah menonaktifkan kunci Anda, Anthropic tidak dapat lagi mendekripsi data tersebut. Lihat [Apa yang dilakukan setiap tindakan](https://platform.claude.com/docs/id/manage-claude/cmek-key-lifecycle#what-each-action-does).
* Di Claude Platform, workspace yang memiliki kunci [wajib menerapkan retensi data](https://platform.claude.com/docs/id/manage-claude/cmek-data-retention#data-retention).
* Saat Anthropic menyetujui seluruh organisasi Anda untuk CMEK, Anthropic juga mengaktifkan [Access Transparency](https://platform.claude.com/docs/id/manage-claude/access-transparency#access-transparency-with-customer-managed-keys) untuk organisasi tersebut. Di Claude Platform atau Claude Models on Google Cloud (Anthropic managed), jika Anda mendapatkan akses melalui [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) atau Enterprise Data Controls, melampirkan kunci pertama Anda akan mengaktifkan Access Transparency sebagai gantinya, kecuali jika fitur tersebut sudah aktif. Organisasi dengan Access Transparency tidak dapat memanggil Claude API secara langsung dari browser.
* Di Claude Platform on AWS, dengan akses melalui Enterprise Frontier Safeguards, melampirkan kunci ke workspace akan mengaktifkan Access Transparency hanya untuk workspace tersebut.

## Siapa yang dapat menggunakan CMEK

CMEK bersifat opsional. Untuk mengaktifkannya bagi organisasi yang memenuhi syarat, hubungi tim akun Anthropic Anda. Anda memerlukan salah satu peran berikut untuk menyiapkannya:

* Claude Platform: Admin organisasi
* Claude Platform on AWS: Admin
* Claude Models on Google Cloud (Anthropic managed): [Claude Admin](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles) (`roles/claude.admin`)
* Claude Enterprise: Pemilik atau Pemilik utama

## Setelah penyiapan

* [Apa yang terjadi saat Anda merotasi, menonaktifkan, atau menghapus kunci enkripsi Anda](https://platform.claude.com/docs/id/manage-claude/cmek-key-lifecycle)
* [Memecahkan masalah CMEK](https://platform.claude.com/docs/id/manage-claude/cmek-troubleshooting)
