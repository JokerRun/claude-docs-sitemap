---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/cmek-key-lifecycle
fetched_at: 2026-12-09T02:13:11.405175Z
sha256: fae7928437f1572e4b8cd90bb9e6930c6d868becb696fc5108fcec2a085882e5
---

---
title: Apa yang terjadi saat Anda merotasi, menonaktifkan, atau menghapus kunci enkripsi Anda
url: https://platform.claude.com/docs/id/manage-claude/cmek-key-lifecycle
description: Apa dampak setiap tindakan pada kunci Anda terhadap data Anda, seberapa cepat dampaknya terjadi, dan apakah Anda dapat membatalkannya.
---

Dengan “customer-managed encryption keys” (kunci enkripsi yang dikelola pelanggan), atau CMEK, kunci Anda berada di “key management service” (layanan manajemen kunci), atau KMS, milik Anda, dan Claude menyimpan catatan yang merujuk ke kunci tersebut. Menghapus kunci dan menghapus catatannya adalah dua tindakan yang berbeda.

## Apa yang dilakukan setiap tindakan

<Frame>
  ![Status kunci: melampirkan bersifat satu arah, kunci yang dinonaktifkan dapat diaktifkan kembali, dan Anthropic tidak dapat memulihkan data setelah kunci dihapus.](https://platform.claude.com/docs/id/images/cmek/key-states.svg)

  * Status kunci
    * Tidak dilampirkan
    * Digunakan Claude membaca dan menulis data Anda
    * Tidak tersedia Permintaan gagal
    * Dihapus Anthropic tidak dapat memulihkan data Anda
  * Apa yang memindahkan kunci antarstatus
    * Lampirkan
      * Dari Tidak dilampirkan ke Digunakan: lampirkan
    * Nonaktifkan kunci atau cabut akses (dalam 1 jam)
      * Dari Digunakan ke Tidak tersedia: nonaktifkan kunci atau cabut akses (dalam 1 jam)
    * Aktifkan kembali kunci atau pulihkan akses
      * Dari Tidak tersedia ke Digunakan: aktifkan kembali kunci atau pulihkan akses
    * Hapus kunci
      * Dari Digunakan ke Dihapus: hapus kunci
    * Hapus kunci
      * Dari Tidak tersedia ke Dihapus: hapus kunci
</Frame>

| Tindakan | Apa yang terjadi | Dapatkah Anda membatalkannya? |
| ----- | ----- | ----- |
| Lampirkan kunci ke workspace (di Claude Enterprise, tambahkan ke organisasi) | Kunci Anda melindungi data yang ditulis [setelah kunci tersebut mulai berlaku](https://platform.claude.com/docs/id/manage-claude/cmek-how-it-works#when-your-key-takes-effect). Di Claude Platform, melampirkan kunci juga mengunci [pengaturan retensi data](https://platform.claude.com/docs/id/manage-claude/cmek-data-retention#data-retention) workspace tersebut. | Tidak. Kunci tidak dapat dilepas atau diganti. |
| Rotasi material kunci di dalam kunci yang sama | Anda merotasinya di KMS Anda, sesuai jadwal Anda sendiri. Rotasi tidak memerlukan tindakan apa pun di Claude. | Tidak ada yang perlu dibatalkan. Biarkan versi kunci sebelumnya tetap aktif. |
| Nonaktifkan kunci, atau hapus (cabut) akses Anthropic ke kunci Anda | Perubahan dapat memerlukan waktu hingga 1 jam untuk diterapkan, dan permintaan yang sedang berjalan selama jam tersebut mungkin masih berhasil. Setelah itu, permintaan gagal. Dalam waktu sekitar satu jam setelah menonaktifkan kunci Anda, Anthropic tidak dapat lagi mendekripsi data yang dilindungi oleh kunci Anda. | Aktifkan kembali kunci atau pulihkan akses Anthropic. Ada dua batasan. Lihat bagian [Apa dampak menonaktifkan kunci, dan apa yang kembali](https://platform.claude.com/docs/id/manage-claude/cmek-key-lifecycle#restore-access). |
| Hapus kunci di KMS Anda, jadwalkan penghapusannya, atau musnahkan material kuncinya | Anthropic tidak dapat memulihkan data yang dilindungi kunci tersebut. | Tidak oleh Anthropic. Anthropic tidak menyimpan salinan kunci Anda. |
| Hapus catatan kunci di Claude (**Hapus kunci enkripsi** di Claude Console) | Anda hanya dapat melakukan ini selama tidak ada workspace, termasuk workspace yang diarsipkan, yang menggunakan kunci tersebut. | Tidak. |

## Apa dampak menonaktifkan kunci, dan apa yang kembali

Selama kunci dinonaktifkan, permintaan Messages API di workspace yang menggunakan kunci tersebut mengembalikan [error 400 dengan kode `cmek_key_disabled`](https://platform.claude.com/docs/id/manage-claude/cmek-troubleshooting#cmek-key-disabled).

Mengaktifkan kembali kunci, atau memulihkan akses Anthropic ke kunci Anda, akan mengembalikan akses ke data yang dilindungi kunci tersebut. Ada dua batasan. Permintaan yang gagal selama kunci dinonaktifkan tidak dicoba ulang. Menonaktifkan kunci tidak menjeda periode retensi.

Di Claude API, organisasi dengan [webhook organisasi](https://platform.claude.com/docs/id/manage-claude/organization-webhooks#encryption-key-events) (beta) dapat menerima event setelah seseorang menonaktifkan kunci atau menghapus akses Anthropic. Organisasi tersebut menerima event lain saat kunci berfungsi kembali. Untuk kasus yang tidak mengirimkan event, lihat [Kapan event kunci enkripsi mungkin tidak tiba](https://platform.claude.com/docs/id/manage-claude/organization-webhooks#when-an-encryption-key-event-might-not-arrive).

## Jika Anthropic tidak dapat menjangkau kunci Anda

Gangguan pada KMS Anda, misalnya, dapat menghalangi Anthropic untuk menjangkau kunci Anda. Saat hal itu terjadi, permintaan yang menyimpan data di bawah kunci Anda mungkin masih berhasil hingga 1 jam. Setelah itu, permintaan tersebut gagal hingga Anthropic dapat menjangkau kunci Anda lagi. Di Claude Enterprise, permintaan ini mencakup pesan di chat dan di mode suara.

Di Messages API, permintaan yang gagal dengan cara ini mengembalikan error 503 dengan kode `cmek_key_unreachable`, dan Anda dapat mencobanya ulang. Message Batches API mencobanya ulang untuk Anda hingga kunci Anda tersedia atau batch kedaluwarsa.

## Mengganti kunci atau berhenti menggunakan CMEK

Workspace atau organisasi tidak dapat beralih ke kunci lain atau kembali tanpa kunci. Di Claude Platform, Anda dapat membuat workspace baru dengan kunci lain, atau tanpa kunci, lalu memindahkan lalu lintas Anda ke workspace tersebut. Di Claude Enterprise, tidak ada cara untuk mengganti kunci atau berhenti menggunakan CMEK di dalam organisasi.
