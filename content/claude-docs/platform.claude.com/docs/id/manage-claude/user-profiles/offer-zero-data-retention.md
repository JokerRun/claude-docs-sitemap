---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: bafd7799816d8b572fd11b5b00c2bb871503b9a444b3c5c6c37b711f3efa6a76
---

---
title: Menawarkan zero data retention kepada pelanggan akhir Anda
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention
description: Setujui ketentuan, periksa pelanggan akhir mana yang memenuhi syarat, dan pisahkan lalu lintas ke dalam workspace agar Anda dapat menawarkan zero data retention (ZDR) kepada mereka.
---

Beberapa perusahaan dapat menawarkan [zero data retention (ZDR)](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope) kepada pelanggan mereka (“pelanggan akhir”) pada [model tertentu](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Untuk menawarkannya dalam [penawaran promptable](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings), Anda harus menyetujui ketentuan dan memeriksa pelanggan akhir mana yang memenuhi syarat.

<Where cloud="claude" label="Claude Platform">

Di Claude Platform, ZDR berlaku untuk sebuah workspace. Untuk langkah-langkahnya, lihat [Menyiapkan ZDR untuk pelanggan akhir Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention#set-up-zdr).

</Where>

<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

Di Claude Platform on AWS and Claude Models on Google Cloud (Anthropic managed), ZDR berlaku untuk sebuah workspace. Untuk langkah-langkahnya, lihat [Menyiapkan ZDR untuk pelanggan akhir Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention#set-up-zdr).

</Where>

<Where cloud="aws_bedrock" label="Amazon Bedrock">

Di Amazon Bedrock, ZDR berlaku untuk seluruh akun AWS. Untuk langkah-langkahnya, lihat [Menyiapkan ZDR untuk pelanggan akhir Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention#set-up-zdr).

</Where>

<Where cloud="google_vertex_ai" label="Claude Models on Google Cloud (Google managed)">

Di Claude Models on Google Cloud (Google managed), ZDR dapat mencakup seluruh proyek Google Cloud. Untuk langkah-langkahnya, lihat [Menyiapkan ZDR untuk pelanggan akhir Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention#set-up-zdr).

</Where>

Jika Anthropic memberi tahu Anda bahwa pelanggan akhir Anda mengajukan permohonan langsung ke Anthropic, ikuti [Memungkinkan pelanggan akhir mengajukan permohonan zero data retention](https://platform.claude.com/docs/id/manage-claude/user-profiles/end-customer-applications) sebagai gantinya.

Selesaikan langkah-langkah di halaman ini sebelum Anda menawarkan ZDR kepada pelanggan akhir pada model-model ini. Jika Anthropic telah memberi Anda tanggal yang lebih lambat untuk model tertentu, selesaikan langkah-langkah tersebut untuk model itu paling lambat pada tanggal tersebut. Anda mungkin perlu menyetujui ketentuan sebelum tanggal tersebut.

## Kapan menawarkan ZDR

Tawarkan ZDR kepada pelanggan akhir yang memenuhi syarat ketika Anda menjalankan permintaan mereka pada [model yang memerlukan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Untuk mengetahui apakah perusahaan Anda dapat menawarkannya, mulailah dengan [Menyiapkan ZDR untuk pelanggan akhir Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention#set-up-zdr).

Jika orang-orang yang menggunakan produk Anda tidak dapat mengarahkan atau memberikan prompt kepada model, terlebih dahulu [periksa apakah Anda memerlukan ketentuan tersebut](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#if-your-end-users-cant-prompt-the-model).

## Cara kerja penawaran ZDR

Pada model yang dicakup oleh ketentuan Anda, tawarkan ZDR hanya kepada pelanggan bisnis yang memenuhi syarat. Tidak semua pelanggan akhir memenuhi syarat, dan memiliki profil pengguna tidak membuat mereka memenuhi syarat.

Untuk model tersebut, Anda [memisahkan permintaan ke dalam dua kelompok](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic), misalnya dengan workspace untuk masing-masing:

| Pelanggan akhir | Retensi data untuk permintaan mereka |
| ----- | ----- |
| Memenuhi syarat | ZDR |
| Tidak memenuhi syarat | Standar |

Jika pelanggan akhir menyediakan Claude kepada pelanggan mereka sendiri, hanya penggunaan internal mereka yang dapat memperoleh ZDR.

## Sebelum Anda memulai

Untuk menawarkan ZDR, Anda memerlukan hal-hal berikut. Anda dapat memperoleh ketentuannya sebelum menyelesaikan penyiapan dua hal pertama.

* **Organisasi untuk lalu lintas pelanggan akhir:** Untuk mengetahui apakah penggunaan Anda sendiri memerlukan organisasi terpisah, lihat [Pisahkan lalu lintas yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic).
* **ID profil pengguna pada permintaan:** Kirim ID profil pengguna pada permintaan untuk pelanggan akhir yang Anda tawari ZDR. Untuk melakukannya, [buat profil pengguna dan atribusikan permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests), lalu [periksa lalu lintas Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#check-your-traffic). Di platform cloud, periksa [apa yang perlu ditautkan terlebih dahulu](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms).
* **Admin yang dapat menyetujui ketentuan:** Cari tahu [siapa yang dapat menyetujui ketentuan](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#accept-the-terms) dan cara membuka Verification Portal.

## Menyiapkan ZDR untuk pelanggan akhir Anda

<Where cloud="claude aws gcp google_vertex_ai" label="Claude Platform or Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed) or Claude Models on Google Cloud (Google managed)">

Ikuti langkah-langkah berikut untuk menyetujui ketentuan, menandai pelanggan akhir yang memenuhi syarat, dan memindahkan lalu lintas mereka ke workspace dengan ZDR:

<Steps>
  <Step title="Dapatkan ketentuannya">
    Jika Anda telah menyetujui ketentuan ZDR sebelumnya, tanyakan kepada tim akun Anda apakah Anda perlu menyetujui ketentuan yang baru. Setelah itu, cari di bawah **Platform Zero Data Retention terms** di [Verification Portal](https://portal.anthropic.com/programs/platform-terms) ketentuan yang mencakup lalu lintas pelanggan akhir Anda. Untuk organisasi di Claude Models on Google Cloud (Anthropic managed) atau Claude Platform on AWS, [buka portal dari Claude Console](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#accept-the-terms).

    Jika portal tidak menampilkan ketentuannya, tanyakan kepada tim akun Anda apakah Anda dapat menawarkan ZDR, ketentuan mana yang berlaku, dan cara menyetujuinya. Jika Anda tidak memiliki tim akun, tanyakan kepada [tim penjualan Anthropic](https://claude.com/contact-sales).

    Di platform cloud mana pun, hubungi tim akun Anthropic Anda sebelum Anda menyetujui, karena mereka mungkin perlu menyiapkan akses. Jangan berasumsi bahwa ZDR sudah aktif di sana hingga mereka mengonfirmasinya. Di Amazon Bedrock, Claude Models on Google Cloud (Google managed), dan Microsoft Foundry, ZDR dapat mencakup seluruh akun, proyek, atau langganan.
  </Step>

  <Step title="Setujui ketentuan">
    <Warning>
      Dengan [Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope), menyetujui ketentuan di portal akan mengaktifkan akses dengan ZDR ke model yang dicakup oleh ketentuan Anda. Akses ini mencakup setiap workspace tanpa retensi 30 hari di organisasi yang melayani pelanggan akhir Anda. Sebelum Anda menyetujui, baca [Pisahkan lalu lintas yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic).
    </Warning>

    Di Claude Models on Google Cloud (Google managed), menyetujui ketentuan juga dapat memberikan ZDR ke seluruh proyek yang ditautkan: lihat [Kecualikan proyek Google Cloud dari ZDR](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#keep-zdr-off-a-google-cloud-project).

    Minta admin untuk menyetujui ketentuan di [setiap organisasi yang membutuhkannya](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#accept-the-terms).
  </Step>

  <Step title="Periksa kelayakan dan pindahkan lalu lintas">
    Ikuti [Memeriksa pelanggan akhir mana yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility) untuk memeriksa kelayakan, menandai pelanggan akhir yang memenuhi syarat, dan memindahkan lalu lintas mereka.

    Jangan memberi tahu pelanggan akhir bahwa ZDR berlaku hingga akses sudah aktif dan Anda telah mencatat bahwa mereka memenuhi syarat, menandai mereka, dan memindahkan lalu lintas mereka.
  </Step>
</Steps>

</Where>

<Where cloud="aws_bedrock" label="Amazon Bedrock">

Siapkan ZDR untuk setiap akun AWS yang melayani pelanggan akhir Anda.

Jika Anthropic memberi tahu Anda bahwa pelanggan akhir Anda mengajukan permohonan langsung ke Anthropic, mereka baru memenuhi syarat setelah Anthropic menyetujui mereka. Alih-alih memeriksa kelayakan sendiri, [kirimkan tautan pendaftaran kepada setiap pelanggan akhir dan periksa persetujuannya](https://platform.claude.com/docs/id/manage-claude/user-profiles/end-customer-applications#create-user-profiles).

Jika Anda telah menyetujui versi ketentuan yang ditampilkan Verification Portal, Anda tidak perlu menyetujuinya lagi. AWS mungkin juga telah mengaktifkan ZDR untuk beberapa akun Anda. Tanyakan kepada tim akun Anthropic Anda akun mana yang memilikinya:

* **Akun dengan ZDR:** Anda tidak perlu melakukan opt in. [Periksa pelanggan akhir mana yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility), dan pindahkan semua lalu lintas lainnya ke akun tanpa ZDR. Setelah itu, lanjutkan dengan **Periksa model dan atur mode retensi**.
* **Akun lainnya:** Mulailah dengan **Minta akses di AWS**, meskipun Anda telah menautkan akun tersebut di Verification Portal.

Sebelum Anda memulai, lakukan hal-hal berikut:

* **Tanyakan kepada tim akun Anthropic Anda:** Beri tahu mereka akun AWS mana yang akan Anda gunakan dan akun mana di antaranya yang melayani Claude Fable. Jika ada, tunggu jawaban mereka sebelum Anda melakukan opt in untuk akun tersebut. Tanyakan apakah Anda dapat menawarkan ZDR dan apakah ketentuan yang Anda setujui sebelumnya mencakupnya.
* **Pilih akun AWS:** Setelah Anda melakukan opt in untuk sebuah akun, ZDR mencakup semua yang dikirimkan akun tersebut ke model dalam program AWS. Program tersebut mungkin tidak mencakup setiap model yang dicakup oleh ketentuan Anda. Anda memeriksanya pada **Periksa model dan atur mode retensi**. [Gunakan akun lain](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic) untuk pelanggan akhir yang tidak memenuhi syarat dan untuk penggunaan perusahaan Anda sendiri, dan jangan lakukan opt in untuk akun tersebut di sini. Jika sebuah akun sudah melayani pelanggan akhir dengan [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock), pilih akun lain untuk ZDR.
* **Buat organisasi jika Anda belum memilikinya:** Perusahaan Anda mungkin tidak memiliki organisasi Anthropic jika hanya menggunakan Claude melalui Amazon Bedrock. Dalam hal ini, minta admin membuat akun gratis di [Verification Portal](https://portal.anthropic.com) sebelum Anda meminta akses. Admin memilih **Company or organization**. Nantinya, Anda membuat profil pengguna di organisasi tersebut.
* **Pilih organisasi Anthropic:** Gunakan organisasi di Claude API yang menyimpan profil pengguna Anda, karena Anda tidak dapat melepaskan tautan akun AWS sendiri. Jika profil pengguna Anda berada di Claude Platform on AWS, tanyakan kepada tim akun Anthropic Anda cara mendapatkan ZDR.
* **Periksa Legacy ZDR:** Jika organisasi tersebut memiliki [Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope) dan juga melayani pelanggan akhir di Claude Platform, menyetujui ketentuan juga akan mengaktifkan ZDR di sana. ZDR akan mencakup setiap workspace tanpa retensi 30 hari. [Pisahkan lalu lintas tersebut](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic) terlebih dahulu.
* **Siapkan admin:** Setelah AWS membuka Verification Portal, [admin yang dapat menyetujui ketentuan](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#accept-the-terms) memiliki waktu 10 menit untuk menautkan akun di browser tersebut. Jika admin tersebut adalah orang lain, gunakan AWS CLI pada langkah pertama. AWS CLI akan memberi Anda tautan untuk dikirimkan kepada mereka.

<Steps>
  <Step title="Minta akses di AWS">
    Lakukan ini sekali untuk setiap akun, bukan di setiap region, ketika admin sudah siap. Gunakan AWS CLI jika admin tersebut adalah orang lain, jika konsol tidak mengizinkan Anda meminta akses, atau jika Anda memiliki banyak akun.

    <Tabs>
      <Tab title="Konsol Amazon Bedrock">
        Masuk ke akun AWS yang sedang Anda siapkan. Di konsol Amazon Bedrock, buka [**Trusted access programs**](https://us-east-1.console.aws.amazon.com/bedrock-runtime/trusted-access-programs), lalu:

        1. Pada kartu **Zero Data Retention for Platforms**, klik **Request access**.
        2. Klik **Generate token**, salin token permohonan, lalu klik **Continue to Anthropic**. AWS akan membuka Anthropic Verification Portal.
        3. Ketika portal meminta token permohonan, tempelkan token tersebut lalu klik **Continue**.

        Jika halaman tersebut tidak menampilkan program ini atau tombol **Request access**, gunakan AWS CLI.
      </Tab>

      <Tab title="AWS CLI">
        Anda memerlukan AWS CLI 2.42.0 atau yang lebih baru. Anda juga memerlukan peran di akun tersebut yang dapat menjalankan perintah-perintah berikut. Peran tersebut harus memiliki izin `sts:GetWebIdentityToken` dan `sts:TagGetWebIdentityToken`. Sesi AWS Anda harus memiliki sisa waktu setidaknya satu jam, jadi gunakan peran yang mengizinkan sesi lebih dari satu jam. Untuk detailnya, lihat [panduan AWS tentang trusted access programs](https://docs.aws.amazon.com/bedrock/latest/userguide/trusted-access-programs.html).

        1. Aktifkan outbound identity federation di akun tersebut, yang memungkinkan AWS mengonfirmasi kepada Anthropic bahwa akun tersebut milik Anda. Jika AWS mengembalikan error `FeatureEnabled`, fitur tersebut sudah aktif.

           ```bash
           aws iam enable-outbound-web-identity-federation
           ```

        2. Minta akses. Respons akan menyertakan `applicationToken`. Jika AWS mengembalikan `ResourceNotFoundException`, AWS tidak menawarkan program tersebut untuk akun ini. Kirimkan ID akun AWS kepada tim akun Anthropic Anda.

           ```bash
           aws bedrock start-trusted-access-program-account-application \
             --program-identifier anthropic-zdr-platform \
             --region us-east-1
           ```

        3. Masukkan token ke dalam tautan ini dan kirimkan tautan tersebut kepada admin sebagai rahasia. Tautan ini berlaku selama satu jam. Kirimkan juga ID akun AWS, organisasi tempat masuk, dan instruksi pada langkah berikutnya.

           ```text wrap
           https://portal.anthropic.com/partner-login/aws#applicationToken=<application token>
           ```
      </Tab>
    </Tabs>
  </Step>

  <Step title="Tautkan akun dan setujui ketentuan">
    Setelah Verification Portal terbuka, admin melakukan hal-hal berikut dalam waktu 10 menit:

    1. Masuk ke organisasi yang Anda pilih, meskipun browser sudah dalam keadaan masuk.
    2. Tautkan akun AWS, meskipun akun tersebut sudah ditautkan ke organisasi ini. Jika portal menanyakan untuk apa akun tersebut digunakan, pilih **Customer use**.
    3. Setujui **Platform Zero Data Retention terms**. Jika perusahaan Anda telah menyetujuinya, menautkan akun saja sudah cukup.

    Jika terjadi masalah, temukan kasus Anda:

    * **Waktu 10 menit telah habis:** Minta akses di AWS lagi.
    * **Akun ditautkan ke organisasi lain:** Jika organisasi tersebut menyimpan profil pengguna Anda, minta akses di AWS lagi dan masuk ke organisasi tersebut. Jika tidak, hubungi tim akun Anthropic Anda.
    * **Portal tidak menampilkan ketentuannya:** Hubungi tim akun Anthropic Anda.
  </Step>

  <Step title="Periksa dan tandai pelanggan akhir Anda">
    Ikuti [Memeriksa pelanggan akhir mana yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility) untuk mendapatkan daftarnya dan menandai setiap pelanggan akhir yang memenuhi syarat. Setelah itu, pindahkan lalu lintas semua pelanggan lainnya keluar dari akun tersebut.
  </Step>

  <Step title="Lakukan opt in">
    Lakukan opt in hanya setelah semua lalu lintas yang tidak memenuhi syarat telah keluar dari akun. Pertama, tunggu hingga Anthropic menyetujui akun AWS tersebut. Persetujuan ini berkaitan dengan akun AWS Anda, bukan tentang pelanggan akhir Anda. Persetujuan ini dapat memerlukan beberapa menit setelah Anda menyetujui ketentuan. Jika memerlukan lebih dari satu jam, hubungi tim akun Anthropic Anda.

    <Tabs>
      <Tab title="Konsol Amazon Bedrock">
        Di akun AWS yang sama, kembali ke [**Trusted access programs**](https://us-east-1.console.aws.amazon.com/bedrock-runtime/trusted-access-programs). Setelah Anthropic menyetujui akun tersebut, kartu akan menampilkan **Opt in**. Klik tombol tersebut, lalu klik **Opt in** lagi untuk mengonfirmasi. Jika halaman tersebut tidak menampilkan tombolnya, gunakan AWS CLI.
      </Tab>

      <Tab title="AWS CLI">
        1. Periksa bahwa statusnya adalah `eligible`:

           ```bash
           aws bedrock get-trusted-access-program \
             --program-identifier anthropic-zdr-platform \
             --region us-east-1
           ```

        2. Lakukan opt in. Akun telah di-opt in ketika statusnya adalah `enabled`:

           ```bash
           aws bedrock put-trusted-access-program-account-enrollment \
             --program-identifier anthropic-zdr-platform \
             --opt-in enabled \
             --region us-east-1
           ```
      </Tab>
    </Tabs>
  </Step>

  <Step title="Periksa model dan atur mode retensi">
    Lakukan ini di setiap region AWS yang Anda gunakan, dan hanya di akun yang memiliki ZDR. Jika Anda menyiapkan akun atau proyek untuk [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock), tanyakan kepada tim akun Anthropic Anda sebelum Anda mengubah modenya.

    Pada langkah ini, Anda mengatur mode retensi akun ke `none`, sehingga Amazon Bedrock memblokir model apa pun yang akan menyimpan permintaan atau respons. Periksa model Anda terlebih dahulu:

    * **Jika akun atau proyek melayani Claude Fable:** Jangan ubah modenya, karena `none` dapat memblokir Claude Fable. Sebagai gantinya, hubungi tim akun Anthropic Anda.

    * **Untuk setiap model lain yang Anda gunakan:** Kirim permintaan di bawah “Check a model’s effective mode and allowed modes” dalam [panduan retensi data AWS](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html). Hanya endpoint `bedrock-mantle` yang memiliki permintaan ini.

      * Jika `allowed_modes` menyertakan `none`, akun Anda dapat menggunakan model tersebut dengan ZDR. Jika tidak, jangan ubah modenya, dan hubungi tim akun Anthropic Anda.
      * Jika permintaan tidak menemukan model tersebut, Amazon Bedrock mungkin hanya menawarkannya di endpoint `bedrock-runtime`. Anda mengujinya setelah mengatur mode.

    Setelah itu, atur modenya:

    1. Catat mode saat ini, agar Anda dapat mengaturnya kembali. Di `bedrock-runtime`, perintah ini menampilkannya:

       ```bash
       aws bedrock get-account-data-retention --region us-east-1
       ```

    2. Atur mode ke `none`. Setiap endpoint memiliki pengaturannya sendiri:

       * **`bedrock-runtime`:**

         ```bash
         aws bedrock put-account-data-retention --mode none --region us-east-1
         ```

       * **`bedrock-mantle`:** Kirim permintaan di bawah “Set account-wide data retention in a specific Region” dalam panduan yang sama, dengan mode `none`. Mode yang Anda atur pada sebuah proyek akan menggantikan mode akun, jadi ubah setiap proyek yang memiliki modenya sendiri.

    3. Kirim permintaan uji ke setiap model yang tidak ditemukan oleh pemeriksaan. Jika Amazon Bedrock menjawab, akun Anda dapat menggunakan model tersebut dengan ZDR. Jika Amazon Bedrock mengembalikan `ValidationException` tentang mode retensi, atur kembali mode sebelumnya dan hubungi tim akun Anthropic Anda.
  </Step>

  <Step title="Konfirmasi akses dan kirim lalu lintas">
    Minta tim akun Anthropic Anda untuk mengonfirmasi bahwa ZDR sudah aktif. Setelah itu, pindahkan lalu lintas pelanggan akhir yang memenuhi syarat ke akun tersebut, dengan [ID profil pengguna masing-masing di badan permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#send-the-id-on-amazon-bedrock). Jangan memberi tahu pelanggan akhir bahwa ZDR berlaku sebelum itu.
  </Step>
</Steps>

</Where>

## Pertimbangan

Perhatikan poin-poin berikut tentang profil pengguna:

* **Apa yang tidak dicakup ZDR:** ZDR tidak mencakup profil pengguna itu sendiri. Untuk mengetahui apa yang dilakukan Anthropic dengan profil pengguna, lihat [Apa isi profil pengguna dan bagaimana Anthropic menggunakannya](https://platform.claude.com/docs/id/manage-claude/user-profiles/how-user-profiles-work#what-a-profile-contains-and-how-anthropic-uses-it).
* **Apa yang tidak memerlukan ketentuan:** Anda dapat membuat profil pengguna dan mengirim ID-nya tanpa ketentuan tersebut.
* **Pelanggan akhir yang tidak memenuhi syarat:** Untuk mengetahui apakah permintaan mereka memerlukan ID profil pengguna, lihat [kapan menggunakan profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/how-user-profiles-work#when-to-use-it).

## Topik terkait

<CardGroup cols={2}>
  <Card title="Memeriksa pelanggan akhir mana yang memenuhi syarat" href="https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility">
    Periksa kelayakan, pisahkan lalu lintas, dan tandai pelanggan akhir yang memenuhi syarat.
  </Card>

  <Card title="Menggunakan profil pengguna di platform cloud" href="https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms">
    Temukan tempat membuat profil pengguna, apa yang perlu ditautkan, dan ke mana ID dikirim.
  </Card>
</CardGroup>
