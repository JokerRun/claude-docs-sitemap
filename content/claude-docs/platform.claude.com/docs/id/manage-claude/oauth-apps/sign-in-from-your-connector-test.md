---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 8ff27f96c6a4b73f71f2b392a6816e120c71fc3c17bb29106e578381628baa2d
---

---
title: Uji dan aktifkan pendaftaran dari konektor Anda
url: https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test
description: Uji pendaftaran dari konektor Anda, aktifkan untuk pengguna Anda, dan perbaiki masalah umum.
---

<Warning>
  Masuk dengan Claude adalah Beta Service: perangkat lunak prarilis yang disediakan berdasarkan perjanjian Anda dengan Anthropic, seperti [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms). Endpoint, parameter, dan perilaku dapat berubah selama masa beta. Perangkat lunak ini mungkin tidak cocok untuk penggunaan produksi.
</Warning>

Dengan [pendaftaran dari konektor Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector), sebuah kotak dialog di Claude menawarkan **Continue with Claude** kepada orang-orang yang menambahkan konektor Anda. Fitur ini tetap nonaktif untuk listing Anda hingga Anda meminta Anthropic untuk mengaktifkannya. Di halaman ini, aplikasi yang dimaksud adalah aplikasi OAuth yang digunakan server live Anda, bukan aplikasi pengujian Anda.

## Sebelum Anda memulai

Pertama, [siapkan pendaftaran dari konektor Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector) dan periksa hasilnya di server pengujian Anda.

Untuk menemukan konektor di Claude Console dan meminta peninjauannya, Anda memerlukan satu akun Claude dengan dua peran:

* **Di organisasi Console:** Peran Admin.
* **Di organisasi claude.ai yang memiliki listing Anda:** Peran yang mengelola listing. Pada paket Team atau Enterprise, gunakan Owner atau Primary owner. Peran Admin claude.ai tidak dapat mengelola listing, dan peran kustom mungkin tidak berfungsi.

## Uji konektor Anda

Halaman pengujian konektor Anda di claude.ai menampilkan kotak dialog setiap kali Anda mengklik **Connect** atau **Test again**. Gunakan halaman ini terlebih dahulu karena Anda tidak dapat membatasi kotak dialog hanya untuk penguji setelah Anthropic mengaktifkannya. Pengujian tidak memulai peninjauan.

Untuk pengujian itu sendiri, Anda memerlukan semua hal berikut:

* Akun Claude yang dapat menambahkan konektor. Jika memungkinkan, gunakan akun dengan paket Free, Pro, Max, atau Ultra. Pada paket Team atau Enterprise, pengujian mungkin diblokir atau konektor ditambahkan untuk seluruh organisasi.
* Tidak ada akun di produk Anda dengan alamat email akun Claude tersebut, sehingga pengujian membuat akun baru.
* Browser yang tidak sedang masuk ke produk Anda.

Jika **Who can link** di tab **Settings** aplikasi bertuliskan **Test users only**, lakukan hal-hal berikut sebelum Anda melakukan deploy:

* Tambahkan alamat email akun tersebut ke daftar **Test users**.
* Tampilkan tombol masuk hanya kepada pengguna uji Anda, misalnya dengan memeriksa cookie. Jika tidak, semua orang yang mengunjungi halaman login Anda akan melihat tombol yang gagal bagi mereka.
* Pastikan halaman login Anda mengenali browser tersebut sebagai milik penguji.

Untuk menjalankan pengujian, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Deploy perubahan Anda">
    Deploy ke server otorisasi yang digunakan listing Anda.
  </Step>

  <Step title="Buka halaman pengujian">
    Di tab **Settings** aplikasi di Console, temukan konektor Anda di bawah **Connectors**. Buka halaman pengujian sebagai akun yang Anda pilih untuk pengujian:

    * **Akun yang Anda gunakan di Console:** Pada baris konektor, klik **Test sign-in**.
    * **Akun lain:** Pilih **Copy test link** dari menu baris tersebut, lalu buka tautannya sebagai akun tersebut.
  </Step>

  <Step title="Daftar sebagai pengguna baru">
    Di halaman pengujian, klik **Connect**. Di kotak dialog Claude, klik **Continue with Claude**, lalu selesaikan koneksi. Anda seharusnya melihat halaman yang sama seperti di server pengujian Anda.
  </Step>

  <Step title="Masuk kembali">
    Keluar dari produk Anda dan kembali ke halaman pengujian. Klik **Test again**, klik **Continue with Claude**, lalu selesaikan koneksi. Anda seharusnya masuk ke akun yang sama seperti sebelumnya.
  </Step>

  <Step title="Masuk dari halaman login Anda">
    Keluar lagi dari produk Anda dan kembali ke halaman pengujian. Klik **Test again**, lalu klik **Use a different login**. Anda seharusnya melihat halaman login Anda. Klik tombol masuk Claude Anda dan selesaikan koneksi. Anda seharusnya masuk ke akun yang sama seperti sebelumnya.
  </Step>

  <Step title="Bersihkan">
    Hapus konektor dari Claude, hapus akun yang dibuat oleh pengujian di produk Anda, lalu keluar.
  </Step>
</Steps>

Jika suatu langkah tidak memberikan hasil yang dijelaskannya, lihat [Pemecahan masalah konektor](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test#troubleshooting).

## Aktifkan kotak dialog

Anthropic meninjau konektor sebelum mengaktifkan kotak dialog. Biasanya, Anda meminta peninjauan tersebut saat aplikasi berstatus **Active**, terbuka untuk semua pengguna Claude, dan tidak memiliki peninjauan lain yang sedang berlangsung. Permintaan konektor sebelumnya dihitung sebagai peninjauan yang sedang berlangsung.

Untuk meminta peninjauan setelah Anda [menguji konektor](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test#test-your-connector), ikuti langkah-langkah berikut:

<Steps>
  <Step title="Buka aplikasi untuk semua pengguna Claude">
    Jika status aplikasi adalah **Testing**, [publikasikan untuk ditinjau](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#publish-the-app). Jika aplikasi terbatas pada organisasi Anda, [buka untuk orang lain](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#open-an-organization-app). Lanjutkan saat statusnya **Active** dan **Who can link** bertuliskan **Any Claude user**.
  </Step>

  <Step title="Tampilkan tombol masuk kepada semua orang">
    Orang-orang yang mendaftar melalui kotak dialog memerlukan tombol tersebut untuk masuk kembali.
  </Step>

  <Step title="Mulai permintaan">
    Beralihlah ke [workspace default](https://platform.claude.com/docs/id/manage-claude/workspaces#how-workspaces-work) organisasi Anda di Console karena permintaan dari workspace lain akan gagal. Di tab **Settings** aplikasi, di bawah **Connectors**, klik **Submit for review**.
  </Step>

  <Step title="Pilih konektor Anda">
    Di kotak dialog **Submit connectors for review**, pilih hingga 10 konektor yang servernya menggunakan client ID aplikasi ini. Kemudian, klik **Submit for review**.
  </Step>
</Steps>

Anthropic tidak mengirimkan hasilnya melalui email, jadi periksa kolom **Sign-up with Claude** di baris konektor:

| Status | Artinya |
| ----- | ----- |
| **Test link only** | Kotak dialog hanya muncul di halaman pengujian. |
| **In review** | Anthropic sedang meninjau konektor. |
| **Live** | Kotak dialog menjangkau pengguna Anda dalam waktu sekitar 2 jam. Segera setelah kotak dialog muncul, [uji dari listing Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test#test-from-your-listing). |
| **Not approved** | Untuk mengetahui alasannya, hubungi [dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support). Anda dapat meminta peninjauan lagi. |

Konektor yang disetujui bertuliskan **Test link only** hingga Anthropic mengaktifkan kotak dialog, jadi jangan kirimkan lagi. Untuk mengetahui apakah Anthropic telah menyetujui konektor Anda, hubungi dukungan Anthropic.

Untuk menonaktifkan kotak dialog, hubungi dukungan Anthropic. Menonaktifkannya juga memerlukan waktu sekitar 2 jam.

Console mungkin memungkinkan Anda untuk [mengirimkan konektor bersama peninjauan aplikasi](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test#include-connectors). Beberapa perubahan dan pengaturan data [memblokir atau membatalkan permintaan](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test#if-you-cant-request-a-review).

## Uji dari listing Anda

Gunakan akun Claude dengan paket Free, Pro, Max, atau Ultra yang belum memiliki konektor Anda maupun akun di produk Anda. Gunakan browser yang tidak sedang masuk ke produk Anda.

Tambahkan konektor dari listing Anda. Di kotak dialog Claude, klik **Continue with Claude** dan selesaikan koneksi. Anda seharusnya melihat halaman yang sama seperti di halaman pengujian.

Jika pengujian gagal, minta dukungan Anthropic untuk menonaktifkan kotak dialog selagi Anda memperbaiki penyebabnya.

Untuk menemukan penyebab hasil yang tidak terduga, lihat [Pemecahan masalah konektor](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test#troubleshooting). Untuk mengulangi pengujian sebagai pengguna baru, hapus konektor dari Claude, hapus akun pengujian di produk Anda, lalu keluar.

## Pemecahan masalah

Untuk kesalahan yang dikembalikan oleh `auth.claude.com`, lihat [Kesalahan masuk](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#errors).

### Tidak ada kotak dialog yang muncul

Pertama, periksa apakah Anthropic telah [mengaktifkan kotak dialog](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test#turn-on-the-dialog-box). Jika baru diaktifkan kurang dari 2 jam yang lalu, tunggu dan coba lagi.

Claude tidak menampilkan kotak dialog dalam kasus-kasus seperti berikut. Beberapa bergantung pada akun orang tersebut:

* Orang tersebut sudah memiliki konektor dan telah menyelesaikan proses masuk ke produk Anda. Untuk melihat kotak dialog lagi, hapus konektor dan tambahkan lagi.
* Orang tersebut berada di organisasi Claude Enterprise.
* Orang tersebut menambahkan konektor untuk seluruh organisasi Team mereka. Anggota akan melihat kotak dialog saat pertama kali terhubung.
* Admin mengelola cara anggota masuk ke konektor Anda.

Beberapa bergantung pada konektor:

* Sebelum terhubung, konektor Anda menampilkan formulir di Claude, seperti pemilih wilayah, kolom untuk URL server, atau kolom wajib lainnya.
* Orang tersebut menambahkan server Anda sebagai konektor kustom.
* Tombol konektor bertuliskan **Reconnect** atau **Re-authorize**, misalnya setelah koneksi gagal.

Beberapa bergantung pada tempat orang tersebut terhubung:

* Orang tersebut menggunakan Claude untuk iOS atau Claude untuk Android.
* Orang tersebut menambahkan plugin (kumpulan konektor dan alat) yang menyertakan konektor Anda bersama konektor lainnya. Kotak dialog masih dapat muncul kemudian, selama penyiapan plugin.

[Halaman pengujian](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test#test-your-connector) merupakan pengecualian: halaman ini juga dapat menampilkan kotak dialog untuk akun Enterprise.

### Kedua opsi dalam kotak dialog bekerja dengan cara yang sama

Untuk menemukan penyebabnya, periksa hal-hal berikut secara berurutan:

1. **Browser sedang masuk ke produk Anda:** Server Anda mungkin langsung melompat ke layar izin Anda untuk kedua opsi. Keluar dan coba lagi.
2. **URL otorisasi Anda memiliki nilai `idp_hint` sendiri:** Claude tidak menambahkan `idp_hint=claude`. Beri tahu dukungan Anthropic bahwa URL Anda memiliki nilainya sendiri.
3. **Server Anda tidak membaca parameter:** Periksa kode yang menangani `idp_hint`.

### Konektor Anda tidak ada atau tidak memiliki tombol pengujian

Periksa penyebab-penyebab berikut:

* Akun Claude Anda tidak memiliki [kedua peran](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test#before-you-begin): Admin Console dan peran yang mengelola listing.
* Listing belum dipublikasikan, belum **Verified**, atau memiliki lebih dari satu alamat server.
* **Authentication requirement** listing bukan **Always required**, atau konektor menampilkan formulir di Claude sebelum terhubung.

### Halaman persetujuan Claude bertuliskan Can’t sign in to Example

<Warning>
  Jika Anthropic belum menyetujui aplikasi, anggota yang bukan pengguna uji akan kehilangan akses masuk saat Anda membukanya. Anda dapat mempertahankan hingga 10 anggota sebagai pengguna uji dengan menambahkan mereka dalam penyimpanan yang sama.
</Warning>

[Buka aplikasi untuk orang lain](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#open-an-organization-app). Hasilnya bergantung pada persetujuan aplikasi:

* **Anthropic telah menyetujui aplikasi:** Siapa pun dapat masuk setelah beberapa menit.
* **Anthropic belum menyetujui aplikasi:** Hanya pengguna uji yang dapat masuk hingga aplikasi disetujui.

Orang-orang di luar organisasi Claude Console Anda melihat pesan ini saat **Who can link** dibatasi pada organisasi Anda.

### Penguji tidak dapat masuk, dan Who can link bertuliskan Test users only

Tambahkan alamat email penguji ke daftar **Test users** aplikasi. Lihat [Tambahkan pengguna uji](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#manage-test-users).

### Permintaan Claude hilang saat orang tersebut kembali

Jika cookie sesi Anda adalah `SameSite=Strict`, ubah menjadi `SameSite=Lax`. Jika server Anda mengatur ulang sesi saat login, bawa permintaan tersebut ke sesi baru.

### Browser tetap berada di halaman Anda setelah form post

Jika Content Security Policy Anda memiliki direktif `form-action`, direktif tersebut dapat memblokir pengalihan. Tambahkan `https://auth.claude.com` dan origin dari `redirect_uri` Claude ke direktif tersebut.

## Kasus khusus

### Kirimkan konektor bersama peninjauan aplikasi

Saat Anda memublikasikan aplikasi, kotak dialog Console mungkin menampilkan **Include your connectors**. Anthropic kemudian dapat mengaktifkan kotak dialog di Claude segera setelah menyetujui aplikasi. Sertakan konektor hanya jika Anda dapat menampilkan tombol masuk kepada semua orang pada saat itu. Untuk menyertakannya, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Uji setiap konektor">
    Ikuti [Uji konektor Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test#test-your-connector) untuk masing-masing konektor.
  </Step>

  <Step title="Sertakan konektor saat Anda memublikasikan">
    Mulai [publikasikan aplikasi untuk ditinjau](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#publish-the-app). Sebelum Anda mengirimkan, di bawah **Include your connectors**, pilih hingga 10 konektor yang servernya menggunakan client ID aplikasi ini. Console mengirimkannya tepat setelah aplikasi.
  </Step>

  <Step title="Tampilkan tombol kepada semua orang">
    Lakukan ini segera setelah status aplikasi menjadi **Active**.
  </Step>

  <Step title="Periksa status setiap konektor">
    Lihat [status konektor](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector-test#turn-on-the-dialog-box). Anthropic dapat menyetujui aplikasi tanpa menyetujui konektor.
  </Step>
</Steps>

Jika aplikasi sudah dalam peninjauan, **Submit for review** di bawah **Connectors** pada tab **Settings** mungkin tersedia. Sebagai pengganti langkah 2, gunakan opsi tersebut dari workspace default Anda untuk menambahkan konektor ke peninjauan yang sama. Langkah-langkah lainnya tetap sama.

### Jika permintaan peninjauan diblokir atau dibatalkan

Dua kasus menghentikan atau membatalkan permintaan peninjauan konektor:

* **Perubahan pada aplikasi memulai peninjauan:** Hal ini membatalkan permintaan yang sedang berlangsung, dan konektornya kembali ke **Test link only** atau **Not approved**. Minta peninjauan lagi setelah peninjauan aplikasi selesai.
* **Organisasi Console Anda memiliki pengaturan data seperti zero data retention, kesiapan HIPAA, atau kunci enkripsi yang dikelola pelanggan:** Anda tidak dapat mengirimkan konektor di Console. Hubungi dukungan Anthropic sebagai gantinya.
