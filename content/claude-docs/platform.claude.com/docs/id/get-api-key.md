---
source: platform
url: https://platform.claude.com/docs/id/get-api-key
fetched_at: 2026-12-01T02:18:06.133953Z
sha256: a9911d42e0b6c4bb18b2d494471855ae9ffb26eb219337883334eea870723e3e
---

---
title: Dapatkan kunci API Claude Anda
url: https://platform.claude.com/docs/id/get-api-key
description: Buat kunci API pengembang untuk Claude API di Claude Console, simpan dengan aman, dan atur di lingkungan Anda.
---

“Developer API key” (kunci API pengembang) adalah rahasia yang memungkinkan kode Anda memanggil Claude. Langkah-langkah ini membuat kunci tersebut di Claude Console dan mengaturnya di variabel lingkungan `ANTHROPIC_API_KEY`, yang dibaca oleh SDK dan CLI.

**Apakah ini kunci yang Anda butuhkan?** Sebuah “Developer API key” (kunci API pengembang) digunakan untuk memanggil Claude, sedangkan sebuah [kunci Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api-keys) digunakan untuk mengelola organisasi. Untuk membandingkan keduanya, lihat [dua jenis kunci API](https://platform.claude.com/docs/id/manage-claude/authentication#api-keys).

**Anda mungkin tidak memerlukan kunci.** Untuk memilih metode yang tidak menggunakan kunci, lihat [Pilih jalur Anda](https://platform.claude.com/docs/id/manage-claude/authentication#choose-your-path) di halaman Autentikasi.

## Sebelum Anda mulai

Peran Anda harus mengizinkan Anda membuat kunci. Untuk memeriksa peran mana yang dapat melakukannya, lihat [Siapa yang dapat membuat kunci apa](https://platform.claude.com/docs/id/manage-claude/api-keys#who-can-create-which-key) di halaman kunci API pengembang.

## Buat kunci API pengembang

<Steps>
  <Step title="Masuk ke Claude Console">
    Buka [Claude Console](https://platform.claude.com/) dan masuk, atau buat akun jika Anda belum memilikinya.
  </Step>

  <Step title="Buka halaman Kunci API">
    Di Claude Console, buka halaman [Kunci API](https://platform.claude.com/settings/keys) (`platform.claude.com/settings/keys`).
  </Step>

  <Step title="Buat kunci">
    Klik **Buat kunci**. Jika dialog terlebih dahulu menawarkan cara lain untuk terhubung, klik **Di tempat lain** atau **Lanjutkan dengan kunci API**. Kemudian, beri nama kunci dan pilih pengaturannya:

    * **Kedaluwarsa:** berapa lama kunci berlaku. Anda tidak dapat mengubahnya nanti (lihat [Kedaluwarsa kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#key-expiration) di halaman kunci API pengembang).

    * **Akun tertaut:** sebagai siapa kunci bertindak (lihat [Jenis kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) di halaman kunci API pengembang):

      * Nama Anda, ditandai **(Anda)**, untuk kunci pribadi.
      * Akun layanan, untuk kunci akun layanan. Hanya admin organisasi yang dapat memilihnya.
      * **Tidak terhubung**, untuk kunci workspace lama (legacy). Jangan gunakan untuk integrasi baru.

    * **Cakupan:** workspace tempat kunci berfungsi. Jika kunci memerlukan beberapa workspace, pilih **Organisasi**. Dengan pilihan tersebut, setiap permintaan Claude API harus menyebutkan workspace di header `anthropic-workspace-id` (lihat [Memilih workspace](https://platform.claude.com/docs/id/manage-claude/api-keys#select-a-workspace) di halaman kunci API pengembang).
  </Step>

  <Step title="Salin dan simpan kunci">
    Console menampilkan kunci lengkap hanya sekali. Salin dan simpan di tempat yang aman, seperti pengelola rahasia (secrets manager). Jika Anda kehilangan kunci, buat kunci baru.
  </Step>
</Steps>

Jika tombol **Buat kunci** tidak ada atau dinonaktifkan, peran Anda mungkin tidak mengizinkannya, atau admin organisasi mungkin telah menonaktifkan pembuatan kunci. Untuk mengetahui penyebabnya dan apa yang harus dilakukan, lihat [Siapa yang dapat membuat kunci apa](https://platform.claude.com/docs/id/manage-claude/api-keys#who-can-create-which-key) di halaman kunci API pengembang.

Langkah-langkah ini berlaku untuk Claude API. Jika Anda menggunakan Claude melalui [platform cloud](https://platform.claude.com/docs/id/api/overview#claude-api-vs-cloud-platforms), ikuti langkah-langkah autentikasi platform tersebut sebagai gantinya.

## Gunakan kunci API pengembang Anda

Tetapkan kunci tersebut sebagai variabel lingkungan untuk sesi shell Anda saat ini:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

SDK dan CLI membaca `ANTHROPIC_API_KEY` secara otomatis. Untuk menetapkannya bagi setiap shell baru atau di Windows, lihat [Kunci API](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#api-key) di halaman opsi autentikasi CLI.

Untuk menjalankan contoh cURL dalam dokumentasi dengan kunci Anda, lihat [Menjalankan contoh dokumentasi dengan kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#run-the-docs-samples-with-a-key) di halaman kunci API pengembang.

Untuk jenis kunci, masa kedaluwarsa, dan pengelolaan kunci dengan Admin API, lihat [Kunci API pengembang](https://platform.claude.com/docs/id/manage-claude/api-keys).

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Mulai dengan Claude" icon="code" href="https://platform.claude.com/docs/id/get-started">
    Buat permintaan pertama Anda ke Claude.
  </Card>
</CardGroup>
