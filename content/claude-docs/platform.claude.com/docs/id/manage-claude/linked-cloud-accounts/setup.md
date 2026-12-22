---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/setup
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 13a8b2f3ebe43b23f70cafe8d6bbd065d6ea184fbcf3048513bc6cbfd6a487db
---

---
title: Menautkan akun cloud
url: https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/setup
description: Identifikasi akun AWS, proyek Google Cloud, atau langganan Azure di Verification Portal, berikan akses verifikasi di cloud Anda, lalu verifikasi.
---

Anda bekerja di Verification Portal, dan admin akun cloud menjalankan penyiapan singkat di cloud Anda. Hasilnya adalah [akun cloud tertaut](https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts), yang tidak dapat Anda batalkan penautannya sendiri.

Jangan menautkan dengan langkah-langkah ini dalam dua kasus berikut:

* Jika pelanggan Anda sendiri menggunakan Claude melalui produk Anda di Claude di Microsoft Foundry, jangan menautkan langganan Azure sendiri. Sebagai gantinya, tim akun Anthropic Anda yang menautkan organisasi Foundry Anda. Untuk informasi tentang apa yang perlu dikirimkan kepada mereka, lihat [Jika Anda menggunakan Microsoft Foundry](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#microsoft-foundry) di Menggunakan profil pengguna di platform cloud.
* Untuk mendapatkan Enterprise Frontier Safeguards (EFS) atau zero data retention (ZDR) di Amazon Bedrock, mulailah penautan dari AWS. Untuk EFS, ikuti [Enterprise Frontier Safeguards di Amazon Bedrock](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock). Untuk ZDR bagi pelanggan akhir Anda, ikuti [Menyiapkan ZDR untuk pelanggan akhir Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention?cloud=aws_bedrock#set-up-zdr). Untuk ZDR bagi penggunaan perusahaan Anda sendiri, tanyakan kepada tim akun Anda cara memulainya.

## Sebelum Anda memulai

Anda memerlukan hal-hal berikut:

* **Peran yang dapat menautkan akun:** Admin di Claude Console, atau Pemilik atau Pemilik utama pada paket Claude Team atau Claude Enterprise. Anda memerlukannya di setiap organisasi yang ditautkan ke organisasi Anda di portal.
* **Admin akun cloud:** Admin akun AWS, pemilik proyek Google Cloud, atau admin direktori dan pemilik langganan Azure.
* **Akun terpisah, jika Anda memiliki kedua penggunaan:** Pisahkan penggunaan internal dan penggunaan oleh pelanggan di akun yang berbeda.
* **Untuk Azure, model Claude:** Model tersebut harus sudah [di-deploy di Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-claude) dalam langganan tersebut.

## 1. Periksa alasan untuk menunggu

Jika salah satu kasus berikut berlaku, hubungi tim akun Anda sebelum menautkan:

* Akun tersebut sudah memiliki ZDR atau pengecualian retensi data.
* Anda menawarkan ZDR kepada pelanggan akhir. Rencanakan cara [memisahkan lalu lintas yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic) sebelum Anda menautkan apa pun.
* Organisasi Anthropic Anda yang lain menggunakan akun tersebut, seperti organisasi di balik Claude Models on Google Cloud (Anthropic managed) atau Claude Platform on AWS.
* Anda ingin menautkan akun AWS GovCloud (US) atau akun standar yang terkait dengannya.

Jika Anda menawarkan EFS kepada pelanggan Anda, jangan buka portal dari organisasi internal Anda dulu, dan jangan beralih ke organisasi tersebut di portal. Hingga organisasi itu ditautkan ke organisasi yang melayani pelanggan Anda, salah satu dari kedua tindakan tersebut dapat memblokir penautan. [Mendapatkan Enterprise Frontier Safeguards untuk organisasi internal Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization) menjelaskan urutan yang harus diikuti.

## 2. Buka portal di organisasi yang tepat

<Warning>
  Periksa organisasi mana yang sedang Anda masuki, karena Anda tidak dapat memindahkan akun ke organisasi lain sendiri.
</Warning>

Masuk ke [Verification Portal](https://portal.anthropic.com). Jika Anda masuk ke Claude Console melalui AWS atau Google Cloud, klik **Buka Portal Verifikasi** di halaman [Hibah atau Program](https://platform.claude.com/settings/grants) Console sebagai gantinya. Jika perusahaan Anda tidak memiliki organisasi Anthropic, buat akun gratis di portal, lalu pilih **Perusahaan atau organisasi**.

Nama organisasi saat ini ada di bagian bawah bilah sisi portal, dan Anda dapat mengkliknya untuk memilih organisasi lain. Organisasi mana yang digunakan untuk menautkan bergantung pada alasan Anda menautkan:

* **Untuk sebuah program:** Organisasi yang memiliki program tersebut atau sedang mengajukannya
* **Untuk mengirim ID profil pengguna:** Organisasi yang membuat profil pengguna Anda, sebagaimana dijelaskan di [Menggunakan profil pengguna di platform cloud](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms)
* **Untuk keduanya, dari dua organisasi:** Tanyakan kepada tim akun Anda organisasi mana yang harus digunakan

## 3. Masukkan ID akun

Buka [akun tertaut Anda](https://portal.anthropic.com/linked-accounts) dan klik **Link account** (Tautkan akun). Pilih cloud Anda, masukkan ID akun, lalu klik **Berikutnya**:

* **AWS:** ID akun 12 digit. Kemudian, jawab **Which kind of AWS account is this?** (Jenis akun AWS apa ini?)
* **Google Cloud:** ID proyek, bukan nomor proyek.
* **Microsoft Azure:** ID langganan dan ID direktori (tenant).

Portal menampilkan penyiapan untuk akun tersebut.

## 4. Berikan akses verifikasi

Di akun yang Anda masukkan, jalankan penyiapan persis seperti yang ditampilkan portal, karena verifikasi memeriksa penyiapan yang persis sama. Penyiapan ini memberi Anthropic akses berikut:

* **AWS:** Peran bernama `AnthropicVerification`, yang satu-satunya izinnya adalah membaca definisinya sendiri
* **Google Cloud:** Akses baca-saja ke detail dasar proyek dan kebijakan IAM-nya
* **Microsoft Azure:** Peran Reader pada langganan, yang dapat melihat sumber daya dan pengaturannya, serta beberapa data seperti log

Jika admin cloud Anda adalah orang lain, kirimkan perintah-perintah tersebut kepadanya. Untuk AWS, klik **Or use the AWS CLI** (Atau gunakan AWS CLI) untuk melihatnya. Untuk Azure, kirimkan juga ID direktori (tenant), dan berikan perintah pertama kepada seseorang dengan peran Microsoft Entra seperti Cloud Application Administrator. Pemilik langganan menjalankan perintah kedua.

Setelah penyiapan selesai, klik **I’ve granted access** (Saya telah memberikan akses). Sejak saat itu, portal menyimpan upaya tersebut, tetapi hanya di browser itu.

## 5. Sebutkan untuk apa akun tersebut digunakan

Untuk akun AWS atau proyek Google Cloud, portal dapat menanyakan untuk apa akun tersebut digunakan. Beberapa tingkat akses hanya berfungsi dengan **Internal use** (Penggunaan internal), dan Anda memerlukan dukungan Anthropic untuk mengubah jawabannya nanti:

* **Internal use (Penggunaan internal):** Asisten, bantuan coding, atau analisis data untuk Anda atau tim Anda
* **Customer use (Penggunaan oleh pelanggan):** Produk atau layanan yang digunakan oleh orang di luar bisnis Anda, meskipun gratis atau pengguna akhir Anda tidak dapat memberikan prompt ke model

## 6. Verifikasi tautan

Klik **Verify** (Verifikasi). Saat portal menyatakan bahwa akun telah ditautkan, ikuti petunjuk lanjutan yang muncul di layar, jika ada, lalu klik **Done** (Selesai).

**Done** membuka halaman akun, tempat statusnya adalah **Linked** (Tertaut). Portal mencantumkan proyek Google Cloud berdasarkan nomor proyeknya, bukan berdasarkan ID proyek yang Anda masukkan. Untuk status lain atau error, temukan perbaikannya di [Pemecahan masalah akun cloud tertaut](https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/troubleshooting).

## Setelah Anda menautkan

Penautan mungkin menyisakan satu hal lagi yang harus dilakukan:

* **Untuk Cyber Verification Program, pada akun AWS atau proyek Google Cloud:** [Aktifkan akses program untuk akun tertaut](https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts#turn-on-program-access).
* **Untuk mengirim ID profil pengguna:** Beri tahu tim akun Anda akun atau proyek mana yang Anda tautkan.

## Hapus akses atau batalkan penautan akun

Anda dapat menghapus akses yang Anda berikan di langkah 4 kapan saja. Halaman akun di portal menjelaskan caranya, di bawah **How to revoke** (Cara mencabut). Akun tetap tertaut. Untuk akun AWS atau proyek Google Cloud, Anda tidak dapat [menyegarkan akun tertaut](https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts#refresh-a-linked-account) hingga Anda memberikan akses itu lagi.

Untuk membatalkan penautan akun atau memindahkannya ke organisasi lain, hubungi tim akun Anda atau [dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support).

## Selengkapnya tentang akun cloud tertaut

<CardGroup cols={2}>
  <Card title="Akun cloud tertaut" icon="link" href="https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts">
    Putuskan apakah akan menautkan, dan aktifkan akses program
  </Card>

  <Card title="Pemecahan masalah akun cloud tertaut" icon="wrench" href="https://platform.claude.com/docs/id/manage-claude/linked-cloud-accounts/troubleshooting">
    Cocokkan apa yang Anda lihat di portal dengan perbaikannya
  </Card>
</CardGroup>
