---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 25426bd9766b1b59393304eb39762b58ee86e75738f47764c2519ebcd359e67d
---

---
title: Izinkan orang mendaftar dari konektor Anda
url: https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector
description: Izinkan pengguna baru mendaftar ke aplikasi Anda saat mereka menambahkan konektor Anda di Claude.
---

<Warning>
  Masuk dengan Claude adalah Beta Service: perangkat lunak prarilis yang disediakan berdasarkan perjanjian Anda dengan Anthropic, seperti [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms). Endpoint, parameter, dan perilaku dapat berubah selama masa beta. Perangkat lunak ini mungkin tidak cocok untuk penggunaan produksi.
</Warning>

Pengguna baru dapat [mendaftar dengan Claude](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude) saat mereka menambahkan konektor Anda. Ketika seseorang menambahkannya dari [Connectors Directory](https://claude.com/docs/connectors/directory) atau [saran dalam obrolan](https://claude.com/docs/connectors/building/directory-vs-custom#suggested-connectors), sebuah kotak dialog menawarkan **Continue with Claude**.

Untuk manfaatnya dan apa yang dilihat pengguna Anda, mulailah dengan [Tambahkan Claude sebagai opsi masuk untuk konektor Anda](https://claude.com/docs/connectors/building/sign-in-with-claude). Halaman ini membahas apa yang Anda bangun.

## Cara kerja pendaftaran dari konektor Anda

Alur dimulai dengan pilihan orang tersebut di kotak dialog Claude:

* **Continue with Claude** menambahkan parameter `idp_hint=claude` ke permintaan yang dikirim Claude kepada Anda. Parameter ini meminta Anda untuk memasukkan orang tersebut dengan Claude dan melewati formulir login Anda.
* **Use a different login** tidak menyertakan parameter tersebut.

Masuk dengan Claude memerlukan dua permintaan terpisah, yang kedua berada di dalam yang pertama:

* **Permintaan Claude** dikirim ke “authorization server” (server otorisasi) Anda dan meminta akses ke akun orang tersebut di layanan Anda.
* **Permintaan masuk Anda** dikirim ke `auth.claude.com` dan menanyakan siapa orang tersebut. Mereka menyetujuinya di halaman persetujuan Claude.

Permintaan Claude sama dari [setiap tempat yang menampilkan kotak dialog](https://claude.com/docs/connectors/building/sign-in-with-claude#where-claude-offers-the-sign-in-option), sehingga satu implementasi mencakup semuanya.

## Sebelum Anda memulai

Anda memerlukan semua hal berikut:

* Konektor jarak jauh yang listing-nya memiliki **Authentication requirement** yang disetel ke **Always required**.
* Tidak ada formulir di Claude sebelum konektor terhubung, seperti pemilih wilayah atau kolom untuk URL server.
* [Listing Verified](https://claude.com/docs/connectors/verification#list-your-own-connector) untuk konektor tersebut, bukan listing Community. Listing harus sudah dipublikasikan dan memiliki satu alamat server.
* Peran Admin di [organisasi Claude Console](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#prerequisites).
* Halaman beranda di [domain yang dapat Anda buktikan berada di bawah kendali Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#check-the-app-first).
* Kendali atas endpoint otorisasi dan halaman login Anda, meskipun vendor yang meng-host-nya.
* Untuk “confidential client” (klien rahasia) ([lihat di sini](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#choose-a-client-type)), cara bagi server otorisasi Anda untuk [mengautentikasi sebagai aplikasi Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters#client-authentication), seperti client secret atau client assertion dari AWS, Google Cloud, atau Kubernetes.
* Layar izin: halaman tempat seseorang mengizinkan klien OAuth, seperti Claude, untuk mengakses akun mereka di layanan Anda.
* Server uji: salinan konektor Anda dan server otorisasinya yang tidak digunakan oleh listing Anda.
* Untuk pengujian dan peninjauan, seorang Admin Console yang [mengelola listing Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test#before-you-begin) di claude.ai dengan akun Claude yang sama.

## Langkah 1: Siapkan aplikasi OAuth Anda

Gunakan satu aplikasi OAuth di Claude Console untuk produk dan konektor Anda. Setiap aplikasi memberikan pengenal (`sub`) yang berbeda kepada seseorang, sehingga dua aplikasi dapat menghasilkan dua akun. Untuk menyiapkan aplikasi bagi konektor Anda, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Buka atau buat aplikasi">
    Gunakan kasus pertama yang sesuai:

    * Jika produk Anda sudah mendukung masuk dengan Claude, buka aplikasi tersebut, meskipun Anda memiliki aplikasi terpisah untuk Linked billing.
    * Jika tidak, [buat aplikasi yang merupakan confidential client](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup).
  </Step>

  <Step title="Tambahkan redirect URI">
    <Warning>
      Pada aplikasi yang sudah live, redirect URI baru dapat memulai peninjauan, yang dapat membatasi masuk hanya untuk pengguna uji. Pertama, lihat [Mengubah aplikasi yang sudah live](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#change-a-live-app).
    </Warning>

    Di tab **Settings**, tambahkan redirect URI yang mengarah ke server otorisasi Anda, kecuali jika sudah ada yang terdaftar. Klik **Save changes**.
  </Step>

  <Step title="Siapkan autentikasi klien">
    Untuk confidential client, [siapkan autentikasi klien](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#set-up-client-authentication) agar juga menerima server otorisasi Anda.
  </Step>

  <Step title="Tetapkan siapa yang dapat masuk">
    Periksa pengaturan **Who can link** di tab **Settings**:

    * **Limited to your organization:** Membuka aplikasi dapat mencegah anggota yang bukan pengguna uji untuk masuk hingga Anthropic menyetujuinya. Untuk melanjutkan, [buka aplikasi untuk orang lain](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#open-an-organization-app).
    * **Test users only:** [Tambahkan pengguna uji Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#manage-test-users).
  </Step>
</Steps>

### Buat aplikasi uji

Untuk server uji Anda, buat aplikasi terpisah dengan jenis klien yang sama dan siapkan dengan cara yang sama. Gunakan redirect URI server uji, dan berikan client ID aplikasi ini kepada server tersebut. Anda tidak perlu memublikasikan aplikasi uji.

## Langkah 2: Tambahkan tombol Claude ke halaman login Anda

Tambahkan [tombol masuk Claude](https://platform.claude.com/docs/id/manage-claude/oauth-apps/buttons#sign-in-with-claude) di samping opsi Anda yang lain. Orang yang mendaftar dengan Claude tidak memiliki kata sandi di layanan Anda, sehingga mereka memerlukan tombol ini saat kembali. [Beberapa orang tidak pernah melihat kotak dialog](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test#when-claude-doesnt-send-the-parameter), jadi pastikan halaman tetap berfungsi bagi mereka. Selain itu, [rencanakan untuk orang yang kehilangan akses ke Claude](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#lost-access).

### Opsional: Tambahkan halaman Continue with Claude

Ketika Claude mengirim `idp_hint=claude`, Anda dapat mengarahkan orang tersebut langsung ke halaman persetujuan Claude. Jika Anda ingin mereka melihat situs Anda terlebih dahulu, tampilkan halaman dengan satu tombol yang menggunakan salah satu [frasa yang diizinkan](https://platform.claude.com/docs/id/manage-claude/oauth-apps/buttons#sign-in-with-claude). Cantumkan nama produk Anda di halaman tersebut karena orang mungkin datang dari plugin (kumpulan konektor dan alat) yang tidak Anda publikasikan.

## Langkah 3: Tangani permintaan Claude

Jika orang tersebut mengklik **Continue with Claude**, Claude mengirim browser ke endpoint otorisasi Anda dengan `idp_hint=claude`. Di sini, `CLAUDE_CLIENT_ID` adalah client ID yang digunakan server Anda untuk Claude, bukan client ID aplikasi OAuth Anda:

```text wrap
https://auth.example.com/authorize?response_type=code&client_id=CLAUDE_CLIENT_ID&...&idp_hint=claude
```

Untuk memasukkan orang tersebut dan menyelesaikan koneksi, tangani setiap permintaan Claude dengan urutan berikut:

<Steps>
  <Step title="Simpan permintaan Claude">
    Validasi permintaan Claude seperti permintaan otorisasi lainnya. Simpan permintaan tersebut beserta waktu saat ini di sesi browser di bawah nilai acak baru. Bawa nilai tersebut di halaman-halaman Anda agar dua tab yang terbuka tidak tercampur.
  </Step>

  <Step title="Pilih apa yang terjadi terlebih dahulu">
    Gunakan kasus pertama yang sesuai:

    * Jika orang tersebut sudah login ke produk Anda, langsung lanjutkan ke layar izin Anda. Sebagai alternatif, Anda dapat memperlakukan mereka sebagai belum login.
    * Jika permintaan memiliki `idp_hint=claude`, segera kirim permintaan masuk Anda, atau tampilkan [halaman opsional](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector#continue-page) Anda terlebih dahulu. Tindak lanjuti parameter tersebut hanya sekali untuk setiap permintaan yang disimpan agar orang tersebut tidak terjebak dalam loop pengalihan.
    * Jika tidak, tampilkan halaman login Anda. Jika orang tersebut mengklik tombol Claude-nya, lanjutkan ke langkah berikutnya. Jika mereka login dengan cara lain, langsung lanjutkan ke layar izin Anda.
  </Step>

  <Step title="Kirim permintaan masuk Anda">
    Buat permintaan seperti yang dijelaskan di [Kirim pengguna Anda ke Claude untuk masuk](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#start-the-sign-in), dengan perubahan berikut:

    * Kirim redirect URI yang mengarah ke server otorisasi Anda.
    * Kirim nilai acak tersebut sebagai `state` Anda sebagai pengganti nilai yang dibuat oleh contoh.
    * Simpan `nonce` dan code verifier Anda di bawah nilai acak tersebut.
    * Jangan gunakan kembali nilai apa pun dari permintaan Claude.
    * Jangan sertakan `offline_access` dalam `scope` karena proses masuk baru dengannya dapat mengakhiri [refresh token produk Anda untuk orang tersebut](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#refresh-rules). Untuk mendapatkannya, mintalah saat orang tersebut masuk dari produk Anda.
  </Step>

  <Step title="Masukkan orang tersebut">
    Untuk mengidentifikasi orang tersebut saat mereka kembali, ikuti langkah-langkah berikut:

    1. Temukan permintaan Claude berdasarkan `state` Anda, dan [periksa `iss` pada callback](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#handle-the-callback).
    2. [Tukarkan kode](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#exchange-the-code-for-tokens) dan [validasi ID token](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#validate-the-id-token).
    3. [Cari akun mereka](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#map-the-user-to-your-own-account-data-model) berdasarkan `sub` lalu berdasarkan alamat email. Alamat yang cocok dapat [memerlukan login terlebih dahulu](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector#handle-other-outcomes).
    4. Jika mereka tidak memilikinya, [tampilkan kebijakan privasi dan ketentuan Anda sendiri](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#sign-in-data) sebelum Anda membuatnya.

    Jika server Anda mengatur ulang sesi saat login, bawa permintaan Claude ke sesi yang baru.
  </Step>

  <Step title="Tampilkan langkah pendaftaran Anda">
    Untuk akun baru, tampilkan langkah pendaftaran Anda, jika ada, dalam sesi browser yang sama. Buat tetap singkat karena permintaan Claude berlaku selama 30 menit.
  </Step>

  <Step title="Selalu tampilkan layar izin Anda">
    Siapa pun dapat menambahkan `idp_hint=claude` ke URL, sehingga parameter tersebut tidak membuktikan apa pun tentang orang tersebut atau klien OAuth yang mengirim permintaan. Layar ini adalah tempat orang tersebut dapat melihat klien mana yang meminta akses, jika ternyata bukan Claude. Tampilkan detail berikut:

    * Nama klien
    * Host dari `redirect_uri` klien
    * Alamat email akun orang tersebut di layanan Anda
  </Step>

  <Step title="Lindungi layar izin Anda">
    Seseorang dapat mengelabui browser agar login ke akun yang salah, misalnya dengan tautan masuk yang dikirim lewat email. Alamat email di layar memungkinkan orang tersebut menyadarinya. Untuk memastikan bahwa akun yang mereka lihat adalah akun yang terhubung, tambahkan perlindungan berikut:

    * Jadikan tombol izin sebagai formulir `POST` yang dilindungi oleh perlindungan “cross-site request forgery” (pemalsuan permintaan lintas situs), atau CSRF, Anda, dengan token yang terikat ke sesi.
    * Masukkan ID akun yang ditampilkan ke dalam formulir. Saat formulir diterima, lanjutkan hanya jika ID tersebut cocok dengan akun yang sedang login di sesi browser ini. Jika tidak, tampilkan halaman login Anda, atau tampilkan layar tersebut lagi untuk akun yang sedang login.
    * Jangan izinkan situs lain menampilkan layar tersebut di dalam frame.
  </Step>

  <Step title="Selesaikan permintaan Claude">
    Jika Anda menyimpan permintaan Claude kurang dari 30 menit yang lalu, alihkan ke `redirect_uri`-nya dengan kode otorisasi Anda dan `state` milik Claude. Gunakan status 302 atau 303 untuk pengalihan apa pun setelah formulir karena 307 mengirimkan isi formulir ke klien.
  </Step>
</Steps>

Halaman Anda mungkin terbuka di jendela browser kecil atau browser ponsel, jadi pastikan halaman tersebut berfungsi pada ukuran itu.

### Tangani hasil lainnya

Kecuali jika baris menyatakan lain, pengalihan dalam tabel ini menggunakan `redirect_uri` dan `state` dari permintaan Claude.

| Hasil | Yang harus dilakukan |
| ----- | ----- |
| Alamat email cocok dengan akun yang sudah ada, dan orang tersebut harus [login ke akun tersebut](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#map-the-user-to-your-own-account-data-model) terlebih dahulu | Simpan permintaan Claude dan minta login baru. Jika mereka login ke akun tersebut, tautkan akun itu dan lanjutkan di layar izin Anda. Jika mereka login ke akun lain, jangan tautkan akun tersebut. |
| Anda memperlakukan orang yang sedang login sebagai belum login, dan mereka masuk sebagai orang lain | Anda yang memutuskan akun mana yang digunakan. Loginkan orang tersebut ke akun itu, dan cantumkan namanya di layar izin Anda. Jangan simpan `sub` pada akun yang sebelumnya sudah login di browser. |
| Permintaan masuk Anda mengembalikan [`access_denied`](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#errors) | Simpan permintaan Claude dan tampilkan halaman login Anda dengan cara untuk membatalkan. Jika orang tersebut membatalkan, alihkan dengan `error=access_denied`. |
| Orang tersebut menolak di layar izin Anda | Alihkan dengan `error=access_denied`. |
| Permintaan masuk Anda gagal karena alasan lain | Simpan permintaan Claude dan tawarkan untuk mencoba lagi. Jika masih gagal, alihkan dengan `error=server_error`. |
| `state` yang dikembalikan tidak cocok dengan permintaan yang disimpan maupun alur yang dimulai oleh produk Anda, atau `iss` tidak ada atau salah | Alihkan ke halaman kesalahan di situs Anda sendiri, bukan ke `redirect_uri` milik Claude. |
| Anda menyimpan permintaan Claude lebih dari 30 menit sebelum pengalihan | Jangan alihkan, karena Claude akan menolaknya. Minta orang tersebut untuk menghubungkan lagi dari Claude. |

## Periksa hasilnya di server uji Anda

Deploy perubahan Anda ke server uji. Anda memerlukan hal-hal berikut:

* Browser yang belum login ke produk Anda
* Akun Claude yang alamat emailnya tidak memiliki akun di server uji dan ada di daftar **Test users** aplikasi uji

Untuk memeriksa alur, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Hubungkan server uji">
    Sebagai akun Claude tersebut, tambahkan server uji Anda ke Claude sebagai konektor kustom dan hubungkan.
  </Step>

  <Step title="Tambahkan parameter">
    Ketika browser mencapai endpoint otorisasi Anda, tambahkan `&idp_hint=claude` ke URL dan muat ulang. Jika endpoint langsung mengalihkan, salin URL-nya dari panel jaringan browser. Jika Anda memiliki halaman **Continue with Claude**, klik tombolnya.
  </Step>

  <Step title="Masuk dan setujui">
    Masuk dengan akun Claude tersebut. Anda akan melihat halaman persetujuan Claude. Setelah Anda menyetujui permintaan, Anda akan melihat langkah pendaftaran Anda, jika ada, lalu layar izin Anda. Periksa bahwa kebijakan privasi dan ketentuan Anda muncul sebelum akun dibuat.
  </Step>

  <Step title="Izinkan akses">
    Anda akan kembali ke Claude dengan konektor yang sudah terhubung. Kemudian, hapus konektor kustom tersebut.
  </Step>
</Steps>

Jika suatu langkah tidak memberikan hasil yang dijelaskan, lihat [Pemecahan masalah konektor](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test#troubleshooting).

Kotak dialog tetap nonaktif untuk listing Anda hingga Anda [mengujinya dan meminta Anthropic untuk mengaktifkannya](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test).

## Jika orang masuk dari produk Anda terlebih dahulu

Masuk ke produk Anda tidak menambahkan konektor Anda ke Claude. Untuk membantu pengguna Anda menambahkannya, letakkan tombol **Connect to Claude** di halaman yang muncul setelah masuk, dan tautkan ke URL listing Anda:

```text wrap
https://claude.ai/directory/connectors/SLUG
```

Ganti `SLUG` dengan slug listing Anda. Untuk informasi lebih lanjut tentang URL ini, lihat [Bagikan tautan instalasi](https://claude.com/docs/connectors/building/directory-vs-custom#share-an-install-link).

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Uji dan aktifkan pendaftaran dari konektor Anda" icon="check" href="https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test">
    Uji dengan listing Anda dan minta kotak dialog kepada Anthropic
  </Card>
</CardGroup>
