---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/oauth-apps/overview
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: f5f895e08b57f2053247428a883fc8731cb299e54777776c31e6b5fa9db7ca99
---

---
title: Claude Platform OAuth
url: https://platform.claude.com/docs/id/manage-claude/oauth-apps/overview
description: Izinkan pengguna Anda masuk atau membayar penggunaan dengan akun Claude mereka.
---

<Warning>
  Claude Platform OAuth adalah Beta Service: perangkat lunak prarilis yang disediakan berdasarkan perjanjian Anda dengan Anthropic, seperti [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms). Endpoint, parameter, dan perilaku dapat berubah selama beta. Ini mungkin tidak cocok untuk penggunaan produksi.
</Warning>

Jika pengguna Anda sudah menggunakan Claude, Anda mungkin ingin mereka mendaftar tanpa kata sandi baru atau membayar penggunaan melalui organisasi mereka sendiri. Dengan Claude Platform OAuth, orang menggunakan akun Claude mereka untuk menyetujui apa yang diminta oleh produk Anda. Fitur ini menjadi dasar fitur-fitur seperti berikut:

* [Masuk dengan Claude](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude) memungkinkan pengguna Anda mendaftar dan masuk ke produk Anda dengan akun Claude mereka.
* [Linked billing](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing) memungkinkan pelanggan Anda membayar penggunaan Claude di produk Anda melalui organisasi Claude mereka sendiri.

Untuk memanggil Claude bagi produk Anda sendiri dengan kredensial organisasi Anda, Anda tidak memerlukan aplikasi OAuth: lihat [Autentikasi](https://platform.claude.com/docs/id/manage-claude/authentication).

Bagian selanjutnya dari halaman ini, hingga [Pilih jalur Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/overview#choose-your-path), menggunakan Linked billing untuk menjelaskan aplikasi OAuth. Untuk alur masuk, lihat [Cara kerja masuk dengan Claude](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude#how-it-works).

Untuk menawarkan Linked billing, Anda memerlukan aplikasi OAuth dan [penyedia identitas](https://platform.claude.com/docs/id/manage-claude/oauth-apps/overview#no-client-secret) yang menerbitkan token ke back end Anda. Pelanggan Anda memerlukan organisasi Claude yang membayar Anthropic secara langsung: lihat [Pelanggan yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing#eligible-customers).

## Cara kerjanya

Pelanggan menyetujui aplikasi Anda satu kali. Hal itu membuat sebuah koneksi, yang mengikat organisasi Claude mereka ke aplikasi Anda hingga mereka atau Anda mengakhirinya.

Seorang pengguna di perusahaan pelanggan Anda mengklik [tombol Link your Claude organization](https://platform.claude.com/docs/id/manage-claude/oauth-apps/buttons#linked-billing) di produk Anda. Back end Anda mengarahkan mereka ke halaman persetujuan Claude di `auth.claude.com`. Jika mereka memiliki peran Admin atau Billing di organisasi pelanggan, mereka menyetujui aplikasi Anda, dan browser kembali dengan kode sekali pakai. Back end Anda menukarkan kode tersebut dengan ID koneksi dan token OAuth. Setelah itu, Anthropic dapat menagih organisasi pelanggan untuk permintaan yang dibuat back end Anda atas nama mereka.

<Frame>
  ![Diagram urutan: orang tersebut menyetujui aplikasi Anda di auth.claude.com, lalu back end Anda menukarkan kode sekali pakai](https://platform.claude.com/docs/id/images/linked-billing-round-trip.svg)

  Tiga peserta berdampingan: browser pelanggan, back end Anda, dan auth.claude.com, dengan waktu berjalan ke bawah. Orang tersebut mengklik tombol tautan, dan browser mengirimkan klik itu ke back end Anda. Back end Anda mengarahkan browser ke halaman persetujuan Claude. Di browser, orang tersebut masuk ke auth.claude.com dan menyetujui aplikasi Anda. Kemudian, auth.claude.com mengarahkan browser kembali dengan kode sekali pakai, dan browser mengantarkan kode tersebut ke back end Anda. Back end Anda mengirimkan kode tersebut ke auth.claude.com dalam penukaran kode dan menerima kembali ID koneksi dan token OAuth.
</Frame>

Seseorang yang tidak memiliki salah satu peran tersebut tidak dapat memberikan persetujuan: lihat [Apa yang dilihat pelanggan Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing/what-your-customers-see#approving-the-link). Jika Anda mengenal OAuth, ini adalah “authorization code flow” (alur kode otorisasi) dengan PKCE.

### Aplikasi OAuth Anda

Aplikasi OAuth Anda adalah pendaftaran produk Anda di Anthropic. Seorang Admin organisasi Claude Anda membuatnya di Claude Console, dan aplikasi tersebut memberikan client ID kepada produk Anda. Di halaman persetujuan, pelanggan melihat nama, logo, dan apa yang diminta oleh aplikasi tersebut.

### Penyedia identitas untuk back end Anda

Back end Anda dapat mengautentikasi permintaannya ke `auth.claude.com` dengan token dari penyedia identitas Anda, melalui [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation). Penerbit OpenID Connect apa pun dapat digunakan, dan tersedia [panduan untuk penyedia identitas umum](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#identity-providers).

## Pilih jalur Anda

Mulailah dengan tugas yang Anda hadapi sekarang. Untuk membangun integrasi Linked billing, [siapkan aplikasi Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing/set-up-your-app), [tautkan dan tagih pelanggan uji](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing/link-and-bill-a-customer), lalu [uji dan publikasikan aplikasi Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing/test-and-publish). Sampai aplikasi Anda aktif, hanya pengguna ujinya yang dapat menautkannya, jadi terlebih dahulu [tambahkan pemberi persetujuan pelanggan uji Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing/test-and-publish#add-test-users).

Untuk mendukung masuk dengan Claude, [siapkan aplikasi Anda untuk masuk](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup), lalu izinkan orang [mendaftar dari konektor Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector) atau [masuk dari produk Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow). Untuk membuka aplikasi bagi pengguna Claude mana pun, [publikasikan untuk ditinjau](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#publish-the-app).

<CardGroup cols={2}>
  <Card title="Linked billing" icon="coins" href="https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing">
    Tentukan apakah Linked billing sesuai untuk produk dan pelanggan Anda
  </Card>

  <Card title="Siapkan aplikasi Anda untuk Linked billing" icon="settings" href="https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing/set-up-your-app">
    Daftarkan aplikasi Anda, lalu lanjutkan untuk menautkan dan menagih pelanggan
  </Card>

  <Card title="Kelola pelanggan tertaut" icon="list" href="https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing/manage-customers">
    Dukung pelanggan tertaut, periksa apakah mereka masih tertaut, atau tautkan mereka kembali
  </Card>

  <Card title="Error Linked billing" icon="triangle-alert" href="https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing/errors">
    Perbaiki error yang dikembalikan oleh penautan atau penagihan
  </Card>

  <Card title="Apa yang dilihat pelanggan Anda" icon="browser" href="https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing/what-your-customers-see">
    Untuk tim produk dan dukungan: halaman persetujuan, batas atas pengeluaran, dan email yang dilihat pelanggan Anda
  </Card>

  <Card title="Endpoint dan parameter OAuth" icon="book" href="https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters">
    Cari endpoint, parameter, scope, field token OAuth, atau error yang tepat
  </Card>

  <Card title="Izinkan orang masuk dengan Claude" icon="fingerprint" href="https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude">
    Tentukan apakah masuk dengan akun Claude sesuai untuk produk Anda
  </Card>

  <Card title="Tambahkan Claude sebagai opsi masuk untuk konektor Anda" icon="link" href="https://claude.com/docs/connectors/building/sign-in-with-claude">
    Untuk pengembang konektor: manfaat, persyaratan, dan apa yang dilihat pengguna Anda
  </Card>
</CardGroup>
