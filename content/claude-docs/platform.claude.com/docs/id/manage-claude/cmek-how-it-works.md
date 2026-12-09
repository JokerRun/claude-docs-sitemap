---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/cmek-how-it-works
fetched_at: 2026-12-09T02:13:11.405175Z
sha256: 139e4c1720a4fd7be6ae74f1f3dd2f69b65ef4097112a97150a8e53e56fa3369
---

---
title: Cara kerja CMEK
url: https://platform.claude.com/docs/id/manage-claude/cmek-how-it-works
description: Bagaimana kunci Anda melindungi data yang tersimpan, apa yang dicakup oleh satu kunci, kapan kunci tersebut mulai berlaku, dan apa yang dapat Anda lihat.
---

## Kunci Anda membungkus kunci yang mengenkripsi data Anda

Anthropic mengenkripsi data Anda yang tersimpan dengan kunci data. Dengan “customer-managed encryption keys” (kunci enkripsi yang dikelola pelanggan), atau CMEK, kunci Anda mengenkripsi, atau membungkus, kunci data tersebut. Ini adalah enkripsi amplop (envelope encryption). Untuk menulis atau membaca data, Anthropic meminta “key management service” (layanan manajemen kunci), atau KMS, Anda untuk membungkus atau membuka bungkus sebuah kunci data.

Kunci data berpindah antara Anthropic dan cloud Anda. Kunci Anda tidak pernah meninggalkan KMS Anda. Data Anda tidak pernah dikirim ke sana.

<Frame>
  ![Kunci Anda tetap berada di KMS cloud Anda dan membungkus kunci data milik Anthropic, yang mengenkripsi data Anda. Cloud Anda dapat mencatat setiap panggilan.](https://platform.claude.com/docs/id/images/cmek/key-wrapping.svg)

  * Di mana setiap bagian berada
    * Cloud Anda
      * Di cloud Anda
        * Kunci milik Anda di KMS Anda
        * Log audit
    * Anthropic
      * Di Anthropic
        * Kunci data
        * Data Anda yang disimpan
  * Apa yang berpindah di antaranya
    * membungkus dan membuka bungkus
      * Dari kunci milik Anda ke kunci data
    * mengenkripsi dan mendekripsi
      * Dari kunci data ke data Anda yang disimpan
    * panggilan dapat dicatat
      * Dari kunci milik Anda ke log audit
</Frame>

Anthropic tidak menyimpan salinan kunci Anda. Lihat [Apa yang dilakukan setiap tindakan](https://platform.claude.com/docs/id/manage-claude/cmek-key-lifecycle#what-each-action-does).

## Apa yang dilindungi oleh satu kunci

Apa yang dilindungi oleh satu kunci bergantung pada produk Anda:

* **Claude Platform, Claude Platform on AWS, dan Claude Models on Google Cloud (Anthropic managed):** Sebuah kunci melindungi sebuah workspace, dan satu kunci dapat melayani beberapa workspace.
* **Claude Enterprise:** Sebuah kunci melindungi seluruh organisasi, yang hanya dapat memiliki satu kunci.

[Data mana yang dilindungi oleh kunci Anda](https://platform.claude.com/docs/id/manage-claude/cmek#what-cmek-protects) juga bergantung pada produk Anda.

Kebijakan kunci AWS KMS dapat [menyebutkan workspace](https://platform.claude.com/docs/id/manage-claude/cmek-aws-kms-workspaces) berdasarkan ID kompartemennya. ID kompartemen adalah UUID yang diberikan Anthropic kepada setiap workspace untuk enkripsi, bukan ID workspace yang diawali dengan `wrkspc_`.

## Bagaimana kunci Anda terikat dengan organisasi Anda

Kunci Anda membawa ID organisasi Anthropic Anda, yang mengikat kunci tersebut dengan organisasi Anda. Bergantung pada KMS Anda, ID tersebut ditempatkan dalam kondisi kebijakan kunci, label, atau tag. [Halaman penyiapan Anda](https://platform.claude.com/docs/id/manage-claude/cmek#set-it-up) menunjukkan tempatnya. Di Claude Platform dan Claude Enterprise, kunci yang digunakan bersama oleh beberapa organisasi membawa ID setiap organisasi.

Kunci tanpa ID tersebut gagal dalam pemeriksaan Anthropic saat Anda mengklik **Verifikasi** (**Tambahkan** di Claude Enterprise).

Di Claude Platform on AWS, [kebijakan kunci](https://platform.claude.com/docs/id/manage-claude/cmek-claude-platform-on-aws#prepare-the-key-policy) menyebutkan akun AWS Anda, bukan ID organisasi Anda.

## Tempat kunci Anda berada

Kunci Anda berada di AWS KMS, Google Cloud KMS, atau Azure Key Vault. Penyedia Anda mungkin mengenakan biaya untuk kunci tersebut.

Di Claude Platform dan Claude Enterprise, Anthropic memproses semua operasi enkripsi di region AS. Kunci Anda dapat berada di luar AS, dengan konsekuensi berupa tambahan latensi. [Setiap halaman penyiapan](https://platform.claude.com/docs/id/manage-claude/cmek#set-it-up) menyebutkan region dengan latensi terendah.

## Kapan kunci Anda mulai berlaku

Kunci Anda hanya melindungi data yang ditulis setelah kunci tersebut mulai berlaku. Data yang sudah ada (obrolan, file, dan sesi sebelumnya) tetap berada di bawah kunci milik Anthropic dan tidak dienkripsi ulang.

Di Claude Platform dan Claude Platform on AWS, kunci yang dilampirkan ke sebuah workspace sebelum permintaan pertamanya mulai berlaku pada permintaan tersebut. Pada workspace yang sedang digunakan, kunci Anda dapat memerlukan waktu hingga satu hari untuk mulai berlaku, dan data yang ditulis selama itu tetap berada di bawah kunci milik Anthropic. Itulah sebabnya Anthropic merekomendasikan workspace baru.

## Apa yang dapat Anda lihat

Log audit cloud Anda dapat mencatat setiap operasi yang dilakukan Anthropic dengan kunci Anda. Jika Anda harus mengaktifkan pencatatan tersebut, halaman penyiapan Anda mencantumkannya sebagai prasyarat. Di AWS CloudTrail, beberapa entri merupakan [error yang diharapkan](https://platform.claude.com/docs/id/manage-claude/cmek-troubleshooting#cloudtrail).

Perubahan pada konfigurasi CMEK Anda muncul di [Activity Feed Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed). Operasi kunci tidak muncul di sana.

## Latensi dan standar

Setiap operasi membungkus atau membuka bungkus merupakan perjalanan pulang-pergi ke KMS Anda, yang dapat menambah sedikit latensi pada pembacaan dan penulisan data yang tersimpan. Untuk standar kriptografi seperti FIPS, lihat whitepaper CMEK di [Trust Center](https://trust.anthropic.com/resources).

Selanjutnya, baca [apa yang dilakukan setiap tindakan kunci](https://platform.claude.com/docs/id/manage-claude/cmek-key-lifecycle#what-each-action-does).
