---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: f9c163a2e814081238eef5cb6e8d6193feb2aa4040441b6b4ca8e5a570d5f0d0
---

---
title: Izinkan orang masuk dengan Claude
url: https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude
description: Izinkan pengguna Anda mendaftar atau masuk ke aplikasi Anda dengan Claude, dari konektor atau beranda Anda.
---

<Warning>
  Masuk dengan Claude adalah Beta Service: perangkat lunak prarilis yang disediakan berdasarkan perjanjian Anda dengan Anthropic, seperti [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms). Endpoint, parameter, dan perilaku dapat berubah selama masa beta. Perangkat lunak ini mungkin tidak cocok untuk penggunaan produksi.
</Warning>

Tambahkan Claude sebagai opsi masuk agar pengguna Claude dapat menjadi pengguna Anda. Mereka mendaftar atau masuk dengan akun Claude mereka, dari “connector” (konektor) Anda di Claude atau dari aplikasi atau situs web Anda. Anda menerima nama dan alamat email yang mereka setujui, tidak pernah kredensial Claude mereka.

## Mengapa menambahkan Claude sebagai opsi masuk

Masuk dengan Claude membantu Anda melakukan hal-hal berikut:

* **Mendapatkan pengguna baru:** Orang-orang mendaftar dari dalam Claude saat mereka menambahkan konektor dengan [Verified listing](https://claude.com/docs/connectors/verification#list-your-own-connector).
* **Mengurangi pengguna yang berhenti saat mendaftar:** Pengguna baru mendaftar dengan akun Claude mereka alih-alih membuat login terpisah.
* **Menawarkan satu login di mana saja:** Akun yang sama berfungsi dari konektor Anda dan dari aplikasi atau situs web Anda.

Agar pelanggan dapat membayar penggunaan Claude di produk Anda, gunakan [Linked billing](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing), sebuah fitur terpisah.

## Cara kerja masuk dengan Claude

Anda mendaftarkan satu aplikasi OAuth, dan konektor serta produk Anda sama-sama menggunakannya. Proses masuk berjalan seperti ini:

1. Pengguna Anda memilih Claude, dari konektor Anda atau dari halaman login Anda, dan masuk ke Claude.
2. Halaman persetujuan Claude menampilkan nama aplikasi Anda dan apa yang dimintanya: pengidentifikasi untuk akun pengguna dan, jika Anda memintanya, alamat email dan nama mereka.
3. Pengguna menyetujui permintaan tersebut, dan browser kembali ke server Anda.
4. Aplikasi Anda menerima “ID token” (token ID) bertanda tangan yang berisi detail tersebut.

Untuk proses masuk yang hanya meminta detail tersebut, pengguna [tidak memerlukan organisasi Claude](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#scopes) kecuali aplikasi dibatasi untuk organisasi Anda. Menyetujui proses masuk tersebut tidak memungkinkan aplikasi Anda menggunakan Claude atas nama pengguna atau menagih mereka.

Masuk dengan Claude menggunakan [Claude Platform OAuth](https://platform.claude.com/docs/id/manage-claude/oauth-apps/overview). Setiap proses masuk adalah alur kode otorisasi OpenID Connect (OIDC) dengan Proof Key for Code Exchange (PKCE), dan Anthropic adalah penyedia OpenID.

<Card title="Siapkan aplikasi masuk Anda" icon="settings" href="https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup">
  Daftarkan produk Anda sebagai aplikasi OAuth dan dapatkan client ID-nya
</Card>

## Izinkan orang mendaftar dari konektor Anda

Saat seseorang menambahkan konektor Anda dari listing-nya atau dari saran dalam chat, sebuah kotak dialog di Claude menawarkan **Continue with Claude**. Server otorisasi konektor Anda, yang menangani login-nya, kemudian memasukkan orang tersebut dengan Claude dan membuat akun mereka. Mereka kembali ke Claude dengan konektor sudah terhubung.

Kotak dialog tetap nonaktif untuk listing Anda sampai Anda [meminta Anthropic untuk mengaktifkannya](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test#turn-on-the-dialog-box).

Untuk manfaatnya dan apa yang dilihat pengguna Anda, baca [Menambahkan Claude sebagai opsi masuk untuk konektor Anda](https://claude.com/docs/connectors/building/sign-in-with-claude). Untuk membangun alurnya, ikuti [Izinkan orang mendaftar dari konektor Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector).

## Izinkan orang masuk dari produk Anda

Tambahkan [tombol masuk Claude](https://platform.claude.com/docs/id/manage-claude/oauth-apps/buttons#sign-in-with-claude) ke halaman login Anda. Untuk setiap klik, aplikasi Anda mengarahkan pengguna ke Claude, menukarkan kode yang dikembalikan dengan ID token, dan menemukan atau membuat akun mereka. Untuk langkah-langkah dan contoh kode, ikuti [Cara memasukkan pengguna](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow).

Untuk mendapatkan ID token baru nanti, misalnya untuk memeriksa bahwa akses pengguna belum berakhir, mintalah [akses offline](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#refresh-token). Proses masuk dengan akses offline membuat [koneksi masuk](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-connections), yang dapat diakhiri oleh Anda atau pengguna.

## Buka aplikasi Anda untuk semua pengguna Claude

Aplikasi baru dimulai dalam tahap pengujian, di mana hanya pengguna ujinya yang dapat masuk. Agar orang lain dapat masuk, Anda memublikasikan aplikasi dan Anthropic meninjaunya. Lihat [Publikasikan aplikasi untuk ditinjau](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#publish-the-app).

## Pertimbangan

Periksa poin-poin berikut sebelum Anda mulai membangun:

* **Organisasi Anda:** Anda memerlukan organisasi Claude Console pada Claude API pihak pertama (`api.anthropic.com`). Lihat [persyaratan penyiapan](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#prerequisites).
* **Pengguna Anda:** Sebagian orang di organisasi Claude Enterprise [tidak dapat masuk dengan Claude](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#errors), meskipun sebelumnya mereka mendaftar dengan cara tersebut. Berikan setiap akun cara lain untuk login.
* **Jangkauan konektor Anda:** Sebagian orang [tidak pernah melihat kotak dialog](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test#when-claude-doesnt-send-the-parameter), seperti anggota organisasi Claude Enterprise dan orang-orang yang menggunakan aplikasi seluler Claude.
* **Aplikasi Anda:** Jika aplikasi desktop, seluler, atau CLI [menunggu hasil proses masuk](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#if-an-app-starts-the-sign-in), jangan biarkan aplikasi tersebut mendapatkan hasilnya dari back end Anda, misalnya dengan polling. Orang lain dapat masuk sebagai pengguna Anda.

## Referensi

<CardGroup cols={2}>
  <Card title="Scope, token, dan klaim proses masuk" icon="book" href="https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims">
    Nilai-nilai yang digunakan oleh permintaan masuk dan ID token
  </Card>

  <Card title="Endpoint dan parameter OAuth" icon="book" href="https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters">
    Endpoint, autentikasi klien, dan error
  </Card>
</CardGroup>
