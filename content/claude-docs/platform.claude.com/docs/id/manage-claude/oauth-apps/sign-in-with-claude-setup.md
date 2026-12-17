---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: c7d2ec25019c56bcf7ba69875dcc83e3b75c89e6b9ae36f24b06bea995c271a8
---

---
title: Siapkan dan publikasikan aplikasi masuk Anda
url: https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup
description: Buat aplikasi OAuth Anda, uji, dan buka untuk pengguna Anda.
---

<Warning>
  Masuk dengan Claude adalah Beta Service: perangkat lunak prarilis yang disediakan berdasarkan perjanjian Anda dengan Anthropic, seperti [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms). Endpoint, parameter, dan perilaku dapat berubah selama masa beta. Perangkat lunak ini mungkin tidak cocok untuk penggunaan produksi.
</Warning>

Untuk mendukung [masuk dengan Claude](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude), buat aplikasi OAuth di Claude Console (Langkah 1–3), lalu [tulis kode masuk](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#write-the-code) yang menggunakannya (Langkah 4). Setelah itu, uji aplikasi tersebut (Langkah 5) dan publikasikan (Langkah 6).

## Sebelum Anda memulai

Anda membuat aplikasi di organisasi [Claude Console](https://platform.claude.com/), bukan di organisasi claude.ai. Organisasi tersebut harus menggunakan Claude API pihak pertama (`api.anthropic.com`). Jika Anda menggunakan Claude hanya melalui platform cloud, buat organisasi terpisah di Claude API untuk aplikasi tersebut.

Anda juga memerlukan hal-hal berikut:

* Peran Admin di organisasi tersebut.
* Untuk aplikasi dengan back end, cara untuk [mengautentikasi sebagai aplikasi Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters#client-authentication): salah satu dari “client secret” (rahasia klien) yang Anda buat di Console atau JWT yang ditandatangani. JWT tersebut berasal dari [penyedia identitas](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#set-up-client-authentication) seperti AWS, Google Cloud, atau Kubernetes.

## Langkah 1: Pilih jenis klien

Jenisnya bergantung pada apakah aplikasi Anda memiliki back end, yaitu server yang Anda jalankan:

* **Aplikasi Anda memiliki back end:** Pilih “confidential client” (klien rahasia). Back end Anda mengautentikasi aplikasi Anda dengan JWT yang ditandatangani, yang disebut “client assertion” (asersi klien) (`private_key_jwt`), atau dengan client secret. Anda menyiapkannya di Langkah 3. Hanya jenis ini yang dapat menambahkan Linked billing.
* **Aplikasi Anda hanya berjalan di browser:** Tambahkan back end dan pilih confidential client, meskipun Console mencantumkan browser di bawah **Public client**. Endpoint token tidak mendukung CORS.
* **Aplikasi desktop, seluler, atau CLI Anda tidak memiliki back end:** Pilih “public client” (klien publik). Jenis ini tidak mengirimkan kredensial, sehingga melewati Langkah 3. Lihat [Public clients](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#public-clients).

## Langkah 2: Buat aplikasi

<Warning>
  Setiap aplikasi menerima pengidentifikasi pengguna (`sub`) yang berbeda untuk orang yang sama, sehingga dua aplikasi dapat menghasilkan dua akun. Pertahankan fitur masuk pada satu aplikasi produksi selama masa pakai integrasi Anda.
</Warning>

Untuk membuat aplikasi, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Isi formulir">
    Buka halaman [OAuth apps](https://platform.claude.com/customers/oauth-apps) di Claude Console dan klik **Create**. Masukkan nilai-nilai berikut:

    * **App name:** Nama yang dilihat pengguna Anda saat menyetujui proses masuk.
    * **What the app can do:** Hanya **Sign in with Claude for individuals**.
    * **Authentication mode:** [Jenis klien yang Anda pilih](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#choose-a-client-type).
    * **Redirect URI:** Alamat di produk Anda atau di server otorisasi konektor Anda yang menjadi tujuan kembalinya browser setelah masuk. Lihat [aturan redirect URI](https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters#redirect-uri-rules).
  </Step>

  <Step title="Terima ketentuan">
    Centang kotak untuk menerima [Linked Identity Terms](https://www.anthropic.com/legal/linked-identity-terms) (ketentuan untuk masuk dengan Claude) atas nama organisasi Anda.
  </Step>

  <Step title="Selesaikan formulir">
    Klik terakhir bergantung pada jenis klien Anda:

    * **Confidential client:** Klik **Continue**, lalu klik **Skip for now**. Anda menyiapkan autentikasi klien di Langkah 3.
    * **Public client:** Klik **Create**.
  </Step>

  <Step title="Salin ID klien">
    ID klien ada di halaman aplikasi baru tersebut, dan bersifat publik.
  </Step>

  <Step title="Tambahkan beranda dan logo Anda">
    Di tab **Appearance**, tambahkan beranda aplikasi Anda dan klik **Save changes**. Kemudian, unggah logonya.
  </Step>

  <Step title="Tambahkan redirect URI lainnya">
    Jika produk dan konektor Anda menggunakan redirect URI yang berbeda, tambahkan yang lainnya di tab **Settings** dan klik **Save changes**.
  </Step>
</Steps>

## Langkah 3: Siapkan autentikasi klien

Public client melewati langkah ini. Confidential client menggunakan salah satu metode berikut.

### Gunakan client secret

Klik **Create client secret** di tab **Client authentication** aplikasi dan ikuti petunjuknya. Salin secret tersebut karena Console hanya menampilkannya sekali. Simpan di back end Anda dan jauhkan dari kode sumber Anda.

Kirimkan di badan permintaan sebagai `client_secret`, sebagai pengganti kolom `client_assertion_type` dan `client_assertion`. Autentikasi HTTP Basic tidak didukung.

### Gunakan JWT yang ditandatangani

Back end Anda membuktikan bahwa permintaan ke `auth.claude.com` berasal dari aplikasi Anda dengan mengirimkan “client assertion” (asersi klien). Client assertion adalah JWT berumur pendek yang diterbitkan oleh penyedia identitas Anda untuk back end Anda. Untuk menyiapkan autentikasi klien, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Pilih penyedia identitas Anda">
    Pada tab **Client authentication** aplikasi, pilih **Identity provider** Anda, yaitu penerbit yang menandatangani token back end Anda, seperti AWS, Google Cloud, atau Kubernetes. Untuk menambahkannya, klik **Register a new issuer**, isi detailnya, lalu klik **Register**, atau lihat [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation).
  </Step>

  <Step title="Atur token mana yang cocok">
    Atur **Subject pattern** yang harus dicocokkan oleh klaim `sub` pada token back end Anda, atau atur kondisi klaim di bawah **Advanced match options**. `auth.claude.com` menerima token apa pun dari penyedia identitas Anda yang cocok dengan pola atau kondisi tersebut, jadi buatlah sesempit yang dimungkinkan oleh back end Anda. Untuk sintaks pola, lihat [Semantik pencocokan aturan](https://platform.claude.com/docs/id/manage-claude/wif-reference#rule-matching-semantics).
  </Step>

  <Step title="Simpan pengaturan">
    Klik **Save**. Tab tersebut kemudian menampilkan **Expected audience**.
  </Step>

  <Step title="Terbitkan client assertion">
    Pastikan penyedia identitas Anda menerbitkan client assertion untuk back end Anda dengan audiens tersebut secara persis pada klaim `aud`. Jaga agar masa berlakunya singkat, dalam batas [masa berlaku maksimum](https://platform.claude.com/docs/id/manage-claude/wif-reference#jwt-verification) penerbit Anda, yaitu 1 jam secara default: siapa pun yang mencegat client assertion dapat menggunakannya hingga kedaluwarsa.
  </Step>
</Steps>

Untuk setiap klaim yang harus dimuat oleh client assertion, lihat [Klaim client assertion](https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters#client-assertion-claims).

Untuk cara setiap penyedia menerbitkan token, lihat panduan di [Penyedia identitas](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#identity-providers). Penyedia OpenID Connect (OIDC) lain dapat berfungsi sebagai [penerbit federasi](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#federation-issuers) jika penyedia tersebut memungkinkan Anda mengatur audience JWT.

## Langkah 4: Tulis kode masuk

Tambahkan kode yang mengarahkan pengguna ke Claude dan memasukkan mereka:

* **Dari aplikasi atau situs web Anda:** Ikuti [Cara memasukkan pengguna](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow).
* **Dari konektor Anda:** Ikuti [Izinkan orang mendaftar dari konektor Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector), yang dibangun berdasarkan langkah-langkah tersebut.

## Langkah 5: Tambahkan pengguna uji dan lakukan pengujian

Aplikasi baru dimulai dalam mode pengujian, di mana hanya pengguna ujinya yang dapat masuk. Orang yang membuat aplikasi sudah menjadi salah satunya. Untuk menambahkan orang lain, termasuk rekan kerja, temukan **Test users** di tab **Settings** aplikasi. Masukkan alamat email akun Claude setiap orang dan klik **Add**. Kemudian, klik **Save changes**. Untuk batasan daftar tersebut, lihat [Aturan pengguna uji](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#test-user-rules).

Untuk menguji, masuklah sebagai salah satu dari mereka. Halaman persetujuan Claude seharusnya menampilkan nama aplikasi Anda, dan respons token seharusnya berisi `id_token`.

## Langkah 6: Publikasikan aplikasi untuk ditinjau

Setelah Anda menguji fitur masuk, publikasikan aplikasi agar pengguna Claude mana pun dapat masuk. Untuk Linked billing, aplikasi khusus organisasi, penagihan berbasis faktur, atau workspace default di UE, lihat terlebih dahulu [Aplikasi yang bekerja secara berbeda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#other-ways-to-publish).

### Periksa aplikasi terlebih dahulu

Proses publikasi dapat meminta Anda untuk menambahkan “DNS record” (catatan DNS) yang membuktikan bahwa Anda mengendalikan domain aplikasi Anda. Perubahan DNS dapat memerlukan waktu hingga 48 jam untuk berlaku, jadi mulailah jauh sebelum Anda membutuhkan aplikasi untuk aktif. Untuk menetapkan halaman beranda dan mendapatkan catatan tersebut lebih awal, gunakan langkah **Prove your domain** di daftar periksa pada halaman aplikasi.

Sebelum Anda memublikasikan, periksa halaman beranda:

* Halaman beranda telah ditetapkan pada langkah tersebut atau di tab **Appearance**.
* Halaman beranda berada di domain milik Anda sendiri. Domain bersama dari layanan hosting tidak memenuhi syarat.
* Anda dapat mengubah catatan DNS dari domainnya, kecuali organisasi Anda telah membuktikannya.

Periksa juga hal-hal berikut:

* Hostname beranda sudah final, dan setiap redirect URI yang Anda perlukan sudah terdaftar. [Perubahan di kemudian hari](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#change-a-live-app) dapat memulai peninjauan dan membatasi proses masuk, dan redirect URI baru kemudian harus berada di [domain yang telah dibuktikan](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#domain-rules).
* Confidential client sudah menyiapkan [autentikasi klien](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#set-up-client-authentication).
* Anda berada di [workspace default](https://platform.claude.com/docs/id/manage-claude/workspaces#how-workspaces-work) organisasi Anda. Console tidak dapat mengirimkan peninjauan dari workspace lain.

### Kirim aplikasi untuk ditinjau

Untuk memublikasikan aplikasi, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Mulai pengajuan">
    Simpan setiap perubahan yang belum disimpan pada tab aplikasi karena Console tidak mengizinkan Anda memublikasikan sampai Anda melakukannya. Kemudian, klik **Submit for review** pada halaman aplikasi.
  </Step>

  <Step title="Buktikan domain Anda">
    Jika kotak dialog menampilkan **Prove your domain**, tambahkan catatan TXT yang diberikannya di tempat Anda mengelola DNS domain Anda. Kemudian, klik **Check**. Ketika domain menunjukkan **Proven**, klik **Continue**.
  </Step>

  <Step title="Pilih apakah akan menyertakan konektor">
    Jika kotak dialog menampilkan **Include your connectors**, lihat [Ajukan konektor bersama peninjauan aplikasi](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test#include-connectors) sebelum Anda memilih konektor apa pun.
  </Step>

  <Step title="Ajukan aplikasi">
    Jika kotak dialog menampilkan kotak centang untuk menerima ketentuan, pilih kotak centang tersebut. Kemudian, klik **Submit for review**.
  </Step>
</Steps>

Jika domain tidak menampilkan **Proven**, lihat bagian Linked billing [Jika Anda tidak dapat membuktikan domain](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing/test-and-publish#if-you-cant-prove-the-domain), yang juga berlaku untuk aplikasi Anda.

Status aplikasi kemudian menjadi **In review**, kecuali Anthropic langsung menyetujuinya. Pengguna uji Anda tetap dapat masuk. Anthropic biasanya mengirimkan hasilnya melalui email kepada orang yang memublikasikan aplikasi:

* **Active:** Pengguna Claude mana pun dapat masuk.
* **Not approved:** Hanya pengguna uji yang dapat masuk. Untuk meminta peninjauan ulang, hubungi [dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support).

## Mengubah aplikasi yang sudah aktif

Perubahan berikut langsung tersimpan dan mengembalikan aplikasi yang sudah aktif ke peninjauan:

* Nama, logo, atau beranda baru
* Redirect URI baru, kecuali [aturan domain](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#domain-rules) mengecualikannya

Selama peninjauan, orang biasanya masih dapat masuk, tetapi mereka melihat hostname beranda Anda sebagai pengganti nama dan logo aplikasi.

<Warning>
  Hostname beranda baru membatasi proses masuk hanya untuk pengguna uji hingga Anthropic menyetujuinya.
</Warning>

Hanya pengguna uji yang dapat masuk jika salah satu hal berikut terjadi:

* Anda menambahkan, menghapus, atau mengubah hostname beranda, termasuk `www.` atau subdomain lainnya. Mengubahnya kembali tidak mencabut pembatasan tersebut.
* Hostname beranda mengandung atau meniru `claude` atau `anthropic`.
* Anthropic menolak perubahan atau belum menyetujuinya setelah 14 hari. Perubahan lain tidak memulai ulang hitungan 14 hari tersebut.

## Membatasi aplikasi untuk organisasi Anda atau membukanya

Aplikasi untuk anggota organisasi Claude Console Anda tidak memerlukan peninjauan. Di tab **Settings**, di bawah **Who can link**, pilih organisasi Anda dan simpan. Status kemudian menampilkan **Active**, tetapi tidak ada orang lain yang dapat masuk.

<Warning>
  Membuka aplikasi untuk orang lain di kemudian hari dapat menghentikan anggota untuk masuk hingga Anthropic menyetujuinya.
</Warning>

Untuk membuka aplikasi, pilih opsi mana pun yang tersedia di bawah **Who can link**:

* **Any Claude user:** Tersedia jika Anthropic telah menyetujui aplikasi. Beranda harus berada di domain yang telah dibuktikan.
* **Test users only:** Tersedia jika belum disetujui. Tambahkan hingga 10 anggota di bawah **Test users** sebelum Anda menyimpan, lalu [publikasikan aplikasi](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#publish-the-app).

## Aturan dan kasus khusus

### Aplikasi yang bekerja secara berbeda

Publikasi dan perubahan bekerja secara berbeda dalam kasus-kasus berikut:

| Kasus | Apa yang berbeda |
| ----- | ----- |
| Aplikasi juga menawarkan Linked billing | Ikuti [Uji dan publikasikan aplikasi Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing/test-and-publish) untuk Linked billing. Aturan masuk di halaman ini tetap berlaku. |
| Hanya anggota organisasi Anda yang masuk | Aplikasi [tidak memerlukan peninjauan untuk aktif](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#open-an-organization-app), dan anggota dapat masuk selama peninjauan perubahan. |
| Anthropic menagih organisasi Anda melalui faktur | Aplikasi langsung aktif begitu Anda memublikasikannya, dan perubahan tidak memerlukan peninjauan. Lihat [Jika organisasi Anda menggunakan penagihan berbasis faktur](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing/test-and-publish#with-invoiced-billing). |
| Workspace default Anda berada di UE | Console tidak dapat mengirimkan aplikasi atau perubahan untuk ditinjau. Hubungi [dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support). |

### Aturan pengguna uji

Daftar **Test users** memiliki aturan berikut:

* Daftar ini dapat menampung hingga 10 orang.
* Alamat harus sama persis dengan alamat akun, tetapi huruf besar/kecil tidak berpengaruh. `name+test@example.com` adalah alamat yang berbeda dari `name@example.com`.
* Siapa pun yang tidak ada dalam daftar akan melihat pesan bahwa aplikasi sedang dalam pengujian. Jika mereka kembali ke aplikasi Anda, aplikasi menerima `access_denied`.
* Setelah Anda menghapus sebuah alamat, token yang dimiliki aplikasi Anda untuk orang tersebut mungkin tetap berfungsi hingga kedaluwarsa.

### Aturan domain

Domain adalah hostname tanpa awalan `www.`, sehingga halaman beranda di `https://www.example.com` memiliki domain `example.com`. Domain aplikasi Anda adalah domain dari halaman berandanya. Domain yang telah terbukti mencakup dirinya sendiri beserta subdomainnya, dan akan tetap berstatus terbukti.

Untuk memublikasikan, Anda hanya perlu membuktikan domain beranda. Redirect URI dapat berada di domain lain, seperti domain vendor autentikasi. Untuk mengirimkan perubahan untuk ditinjau, beranda Anda harus berada di domain yang telah dibuktikan, kecuali Anda hanya menghapus beranda atau logo.

Setelah aplikasi aktif, aturan berikut berlaku untuk perubahan redirect URI:

| Perubahan | Harus berada di domain yang telah dibuktikan | Memulai peninjauan aplikasi yang sudah aktif |
| ----- | ----- | ----- |
| Menambahkan URI di `localhost`, `127.0.0.1`, atau `[::1]` | Tidak ada | Tidak |
| Menambahkan URI di bawah domain terbukti yang sama dengan beranda atau redirect URI yang terdaftar | URI baru dan beranda | Tidak |
| Menambahkan URI di domain lain | URI baru dan beranda | Ya |
| Menghapus atau mengubah urutan URI | Tidak ada | Tidak |

Selama peninjauan, setiap perubahan redirect URI memerlukan beranda yang berada di domain yang telah dibuktikan. Begitu pula setiap URI baru yang bukan lokal. URI yang sudah terdaftar tidak memerlukan pembuktian.
