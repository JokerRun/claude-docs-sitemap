---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console
fetched_at: 2026-12-19T02:10:55.234426Z
sha256: 806463afc9baa2c785310a00e32cca2f05d885efcbe2a5e6237d83086ae59d32
---

---
title: Menyiapkan Enterprise Frontier Safeguards di Claude Platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console
description: Aktifkan Enterprise Frontier Safeguards untuk workspace Claude Platform lalu pilih penyimpanan dan kuncinya.
---

<Warning>
  Enterprise Frontier Safeguards berada dalam tahap beta. Fitur ini tersedia berdasarkan perjanjian Anda dengan Anthropic, seperti ketentuan Internal use only, [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms).
</Warning>

Anda menyiapkan [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) (EFS) di Claude Console. EFS berlaku untuk setiap permintaan ke setiap model dalam [workspace](https://platform.claude.com/docs/id/manage-claude/workspaces) tempat Anda mengaktifkannya. Untuk menentukan workspace mana yang sebaiknya menggunakannya, lihat [Rencanakan penyiapan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#plan-your-setup).

Penyiapan terdiri dari lima bagian:

1. Dapatkan akses.
2. Tambahkan sumber daya cloud: bucket penyimpanan dan kunci enkripsi Anda.
3. Aktifkan EFS untuk workspace.
4. Secara opsional, tetapkan kebijakan untuk workspace baru.
5. Periksa penyiapan Anda.

## Rencanakan penyiapan Anda

Rencanakan penyiapan Anda terlebih dahulu, karena Anda tidak dapat membatalkan beberapa pilihan.

Pertama, tentukan [workspace](https://platform.claude.com/docs/id/manage-claude/workspaces) mana yang menggunakan Enterprise Frontier Safeguards. Di Claude Platform, EFS mencakup [setiap permintaan ke setiap model dalam sebuah workspace](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview#workspace-scope). Untuk menggunakan EFS hanya untuk sebagian lalu lintas, gunakan workspace terpisah. Workspace default tidak dapat menggunakan EFS.

### Jauhkan PHI dari EFS

Di Claude Platform, menerima ketentuan memberikan akses ke EFS hanya kepada organisasi yang tidak memproses “protected health information” (informasi kesehatan yang dilindungi), atau PHI. “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan Anthropic tidak mengubah hal tersebut.

<Warning>
  EFS bukan merupakan [layanan yang memenuhi syarat HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness) dan tidak tercakup dalam Business Associate Agreement (BAA) Anda. Jangan mengirimkan informasi kesehatan yang dilindungi (PHI) ke workspace yang menggunakan EFS.
</Warning>

Di [Verification Portal](https://portal.anthropic.com), Anda mengonfirmasi organisasi mana yang tidak memproses PHI. Membuat atau menautkan organisasi di sana biasanya mencakup konfirmasi tersebut. Anthropic menyimpan catatan konfirmasi tersebut, yang memiliki tiga dampak:

* **PHI harus dijauhkan dari seluruh organisasi.** Workspace terpisah tidak cukup, jadi jalankan beban kerja tersebut di organisasi yang tidak mendapatkan EFS.
* **Organisasi tersebut tidak dapat mengaktifkan [kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness).**
* **Hanya [dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support) yang dapat menghapus catatan tersebut.** Menghapusnya dapat mengakhiri akses organisasi ke EFS dan membuat permintaan API-nya gagal.

### Jika perusahaan Anda memiliki atau memerlukan BAA

Dengan BAA, tempat Anda menjalankan EFS dan beban kerja yang memproses PHI bergantung pada [Legacy Zero Data Retention (ZDR)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq#glossary). Untuk memeriksa apa yang dicakup oleh BAA Anda, lihat [Panduan Implementasi HIPAA](https://trust.anthropic.com/resources).

| Perusahaan Anda memiliki | Jalankan EFS di | Jalankan beban kerja yang memproses PHI di |
| ----- | ----- | ----- |
| Legacy ZDR yang menjadi dasar cakupan BAA Anda | Organisasi baru | Workspace Legacy ZDR Anda, di organisasi tanpa [catatan tidak memproses PHI](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#phi) |
| Legacy ZDR yang tidak menjadi dasar cakupan BAA Anda | Organisasi baru | Organisasi terpisah dengan kesiapan HIPAA yang diaktifkan |
| Tidak ada Legacy ZDR | Organisasi tanpa PHI di workspace mana pun | Organisasi terpisah dengan kesiapan HIPAA yang diaktifkan |

Dengan Legacy ZDR, hubungi tim akun Anthropic Anda mengenai organisasi baru tersebut sebelum Anda menerima ketentuan.

<Warning>
  Dengan BAA dan Legacy ZDR, organisasi Anda saat ini mungkin sudah menyimpan PHI, jadi jangan biarkan catatan tidak memproses PHI ada pada organisasi tersebut. Jangan menjawab **No** untuk pertanyaan tentang PHI bagi organisasi tersebut, jangan menautkannya dari organisasi lain, dan jangan meminta catatan tersebut.
</Warning>

Kesiapan HIPAA memerlukan BAA dengan Anthropic. Dengan BAA, EFS saat ini tidak tersedia di Claude Models on Google Cloud (Google managed) atau Amazon Bedrock. Jika Anda sudah menggunakan EFS di sana, tanyakan kepada tim akun Anthropic Anda sebelum Anda mengaktifkan kesiapan HIPAA.

### Periksa pilihan Anda yang lain

Kemudian, periksa langkah mana yang dapat Anda batalkan dan apa lagi yang diubah oleh setiap langkah. Hanya [kunci yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-managed-keys) yang bersifat opsional.

| Langkah | Dapatkah Anda membatalkannya? | Apa lagi yang diubahnya |
| ----- | ----- | ----- |
| Mendapatkan akses untuk sebuah organisasi | Tidak dapat Anda lakukan sendiri. Untuk menghapus akses organisasi Anda, hubungi tim akun Anthropic Anda. | Mengaktifkan [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) untuk organisasi Anda. Mendapatkan akses tidak mengaktifkan EFS untuk workspace mana pun. |
| [Melampirkan kunci yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-managed-keys#attach-a-customer-managed-key) | Tidak. Ini bersifat permanen. | Dapat mengaktifkan [Access Transparency](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#check-access-transparency) secara permanen. Juga menonaktifkan beberapa fitur. Lihat [apa yang berubah dengan kunci](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-platform#turned-off-or-changed). |
| Menggunakan [penyimpanan milik pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage) | Sebagian. Anda dapat [mengganti atau berhenti menggunakan bucket Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage-manage#change-or-stop-using-your-bucket), tetapi berhenti menggunakannya akan mengeluarkan workspace dari EFS. | Dapat mengaktifkan Access Transparency secara permanen. Memerlukan [Human Review](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review) oleh Anthropic dalam keadaan nonaktif, sehingga orang-orang di organisasi Anda harus meninjau [Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases#where-cases-arrive). Rencanakan untuk menggunakan bucket tersebut dengan [hanya satu organisasi Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage#before-you-begin). |

Terakhir, jawab pertanyaan-pertanyaan berikut:

<AccordionGroup>
  <Accordion title="Di mana seharusnya bucket saya berada, dan berapa biayanya?">
    Pilih akun cloud dan region untuk bucket Anda sebelum Anda memulai:

    * **Amazon S3:** Lihat [Buat dan hubungkan bucket Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage#create-the-bucket-and-roles) serta [region AWS yang didukung](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage#create-the-bucket). Anthropic merekomendasikan `us-east-1`.
    * **Google Cloud Storage:** Lihat [apa yang diperlukan oleh bucket dan proyeknya](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage#gcs-before-you-begin) serta [region yang didukung](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage#supported-regions).

    Jika organisasi AWS Anda memblokir akun luar dengan kebijakan kontrol sumber daya (RCP), mintalah sejak awal [pengecualian untuk akun AWS Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage#if-an-aws-organization-policy-blocks-anthropic).

    Anthropic tidak mengenakan biaya untuk EFS, tetapi penyedia cloud Anda akan menagih Anda untuk penyimpanan, pembacaan, penulisan, dan operasi kunci, ditambah transfer jaringan yang berlaku. Anthropic membaca dan menulis bucket Anda dari region milik Anthropic sendiri, yang dapat memengaruhi biaya transfer jaringan Anda.
  </Accordion>

  <Accordion title="Siapa di tim saya yang perlu dilibatkan?">
    Untuk menyiapkan EFS dan meninjau Safety Cases setelahnya, Anda memerlukan orang-orang berikut:

    | Siapa | Apa yang mereka lakukan |
    | ----- | ----- |
    | Admin cloud | Menjalankan file penyiapan dari Claude Console yang membuat bucket dan kunci serta memberikan akses kepada Anthropic, untuk [Amazon S3](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage#create-the-bucket-and-roles) atau [Google Cloud Storage](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage#gcs-create-the-bucket). |
    | Admin organisasi | Di Claude Console, menghubungkan bucket, mengaktifkan EFS untuk setiap workspace, dan melampirkan kunci apa pun. |
    | Peninjau Anda | [Tinjau Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases). |
  </Accordion>
</AccordionGroup>

## Sebelum Anda memulai

Untuk menyiapkan Enterprise Frontier Safeguards, Anda memerlukan hal-hal berikut:

* Peran Admin organisasi di Claude Console.

## 1. Dapatkan akses

Untuk mendapatkan akses di Claude Platform, seorang Admin organisasi menerima ketentuan untuk organisasi Anda. Menerima ketentuan juga memungkinkan Admin organisasi untuk menonaktifkan Anthropic Human Review. Jika tim akun Anthropic Anda telah memberikan akses kepada organisasi Anda, lewati bagian ini.

<Warning>
  Menerima ketentuan akan mengaktifkan Compliance API untuk organisasi Anda, dan untuk organisasi lain mana pun yang memenuhi syarat yang terhubung ke profil [Verification Portal](https://portal.anthropic.com) Anda.
</Warning>

### Apa yang berubah saat Anda mendapatkan akses

Hanya organisasi yang memenuhi syarat yang dapat memperoleh Enterprise Frontier Safeguards. Jika Anthropic belum menyetujui organisasi Anda, [ajukan permohonan Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply) terlebih dahulu. Batasan berikut berlaku:

* EFS hanya untuk penggunaan internal organisasi Anda, kecuali Anthropic menyetujui perusahaan Anda untuk [menawarkan EFS kepada pelanggan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms).
* Organisasi dengan [kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness) yang diaktifkan tidak dapat memperoleh EFS.
* Anda tidak dapat menggabungkan EFS dengan beberapa program akses Anthropic, jadi beri tahu tim akun Anthropic Anda atau [dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support) program mana yang digunakan oleh organisasi Anda. Anda dapat menggabungkannya dengan [Cyber Verification Program](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program).

Menerima ketentuan mengubah lebih dari sekadar workspace yang Anda rencanakan untuk digunakan. Bacalah perubahan utama berikut sebelum Anda menerima:

<AccordionGroup>
  <Accordion title="Anda tidak dapat menonaktifkan Access Transparency setelah aktif">
    [Access Transparency](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#check-access-transparency) mencatat akses personel Anthropic ke [data yang dicakup oleh Access Transparency](https://platform.claude.com/docs/id/manage-claude/access-transparency#what-access-transparency-covers). Kapan fitur ini menjadi aktif bergantung pada tempat Anda menggunakan Claude:

    * **Claude Platform atau Claude Models on Google Cloud (Anthropic managed):** Fitur ini menjadi aktif satu per satu untuk setiap workspace, saat Anda mengaktifkan EFS, melampirkan kunci yang dikelola pelanggan, atau menonaktifkan Anthropic Human Review untuk workspace tersebut.
    * **Claude Platform on AWS:** Fitur ini menjadi aktif satu per satu untuk setiap workspace, saat Anda mengaktifkan EFS untuk workspace tersebut atau melampirkan kunci yang dikelola pelanggan ke workspace tersebut.
    * **Salah satu dari platform ini, jika Anda menawarkan EFS kepada pelanggan Anda:** [Aturan Access Transparency yang berbeda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#when-it-turns-on) hanya berlaku di organisasi yang membawa lalu lintas pelanggan Anda, dan hanya setelah Anthropic menyiapkan organisasi tersebut.

    Untuk mengetahui organisasi dan workspace mana saja yang memiliki Access Transparency, tanyakan kepada tim akun Anthropic Anda.
  </Accordion>

  <Accordion title="Compliance API menjadi aktif dan mulai mencatat aktivitas">
    Anda tidak dapat menonaktifkan Compliance API sendiri di organisasi Claude Console yang memiliki Enterprise Frontier Safeguards. Organisasi yang terhubung ke profil [Verification Portal](https://portal.anthropic.com) Anda setelah Anda menerima ketentuan juga dapat memperoleh Compliance API.

    Jika organisasi Claude Console memiliki [organisasi induk](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#which-key-do-you-need), Compliance API tidak menyebar ke organisasi induk tersebut atau ke organisasi lain di bawahnya. Untuk mempelajari kunci mana yang membaca aktivitas organisasi tersebut, lihat [Organisasi Claude Console tertaut dengan Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#linked-organizations-with-efs).
  </Accordion>

  <Accordion title="Anthropic dapat menyalin data ke penyimpanan Anda">
    Mendapatkan akses juga berarti bahwa workspace yang dikonfigurasi untuk menyimpan data, baik di penyimpanan yang dikelola Anthropic maupun di bucket Anda sendiri, dapat menyimpan salinan permintaan dan respons API Anda. Tim Anda hanya dapat membaca salinan jika Anda menghubungkan **Safety Case and Transcript storage** atau jika Anthropic [menandainya untuk Anda tinjau](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases). Mengonfigurasi ulang pengaturan workspace atau organisasi di kemudian hari tidak menghapus salinan yang sudah disimpan.
  </Accordion>
</AccordionGroup>

### Bersiap untuk persyaratan program

Sebelum Anda menerima ketentuan, Verification Portal dapat meminta Anda mengonfirmasi bahwa perusahaan Anda akan memenuhi persyaratan berikut:

* Tanggapi peringatan Anthropic dalam 48 jam dan laporkan kembali dalam 7 hari.
* Gunakan autentikasi multifaktor yang tahan phishing.
* Pisahkan lalu lintas dengan workspace dalam 2 minggu. Untuk [**Customer use**](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps), pisahkan juga dengan [profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles).

Untuk memeriksa apa yang dicakup oleh suatu persyaratan, tanyakan kepada tim akun Anthropic Anda atau [hubungi dukungan](https://support.claude.com/en/articles/9015913-how-to-get-support) sebelum Anda menerima ketentuan.

### Terima ketentuan

Verification Portal dapat menanyakan bagaimana perusahaan Anda menggunakan organisasi Anda dan organisasi lain yang ditautkan dengannya, serta apakah masing-masing [memproses PHI](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#phi). Portal ini bertanya sebelum Anda menerima ketentuan. Jawaban Anda tentang penggunaan dapat langsung berlaku:

* **Internal use (Penggunaan internal):** Hanya tim Anda yang menggunakan Claude, misalnya untuk bantuan coding.
* **Customer use (Penggunaan oleh pelanggan):** Orang di luar bisnis Anda menggunakan produk atau layanan Anda, meskipun gratis atau pengguna akhir Anda tidak dapat memberikan prompt kepada model. Beralih ke **Customer use** mengakhiri akses yang hanya untuk penggunaan internal dan dapat memblokir beberapa permintaan.

<Warning>
  Anda tidak dapat beralih sendiri dari **Customer use** kembali ke **Internal use**, dan Anda tidak dapat menghapus catatan bahwa suatu organisasi tidak memproses PHI. [Hubungi dukungan](https://support.claude.com/en/articles/9015913-how-to-get-support).
</Warning>

Jika satu organisasi memiliki kedua penggunaan, pilih **Customer use**. Portal dapat membuat atau menautkan organisasi **Internal use** terpisah untuk Anda. Apa pun pilihannya, portal menautkan kedua organisasi tersebut, dan tautan itu tidak dapat dibatalkan. Kemudian, pindahkan lalu lintas internal ke organisasi **Internal use** tersebut.

Untuk menerima ketentuan, buka halaman [Program](https://platform.claude.com/settings/programs) di Claude Console dan klik **Terima ketentuan** pada kartu **Enterprise Frontier Safeguards**. Jika Anda tidak melihat **Terima ketentuan** di sana, masuk ke [Verification Portal](https://portal.anthropic.com), pilih organisasi Anda, lalu klik **Setujui ketentuan**.

Jika organisasi Anda memiliki akses, halaman [Program](https://platform.claude.com/settings/programs) menampilkan **Enterprise Frontier Safeguards** dengan tombol **Konfigurasikan**.

Beberapa kasus memerlukan langkah tambahan:

* Jika kartu **Enterprise Frontier Safeguards** di portal menampilkan **Terapkan**, buka [Mengajukan permohonan Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply).
* Jika kartu tersebut menampilkan **View**, perusahaan Anda sudah mengajukan permohonan, jadi lihat [Tunggu keputusan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply#wait-for-the-decision) di halaman tersebut.
* Jika organisasi yang ditautkan tidak memproses PHI tetapi tidak memiliki akses ke EFS, klik **Change** di akhir halaman **Enterprise Frontier Safeguards** pada portal dan jawab pertanyaan tentang PHI. Jika Anda tidak melihat **Change** atau pertanyaan tersebut, tanyakan kepada tim akun Anda. Jika Anda memiliki BAA dan Legacy ZDR, baca terlebih dahulu [Jika perusahaan Anda memiliki atau memerlukan BAA](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#baa).
* Tim dukungan menangani beberapa peralihan dari **Internal use** ke **Customer use**. Contohnya termasuk organisasi yang perusahaannya telah menerima ketentuan dan organisasi dengan akses [Cyber Verification Program](https://support.claude.com/en/articles/14604842) atau bentuk apa pun dari [zero data retention](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention).
* Jika Anda tidak dapat masuk ke portal atau tidak satu pun dari kasus ini menjelaskan mengapa Anda tidak memiliki akses, tanyakan kepada tim akun Anthropic Anda atau [hubungi dukungan](https://support.claude.com/en/articles/9015913-how-to-get-support).

## 2. Tambahkan sumber daya cloud

Untuk menggunakan Enterprise Frontier Safeguards, Anda memerlukan bucket Anda sendiri. Kunci enkripsi Anda sendiri bersifat opsional. Tanpa kunci tersebut, workspace menggunakan kunci yang dikelola Anthropic. Untuk menambahkan bucket dan kunci Anda, buka halaman [Retensi data](https://platform.claude.com/data-controls/retention) di Claude Console dan pilih **Organisasi** di bagian atas halaman.

Untuk menggunakan kunci Anda sendiri, buat [kunci yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-managed-keys) di layanan manajemen kunci Anda sendiri, lalu daftarkan kunci tersebut ke Anthropic di bawah **Kunci enkripsi**.

Untuk menyiapkan bucket Anda sebagai [penyimpanan milik pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage), ikuti langkah-langkah untuk penyedia cloud Anda:

* **Amazon S3:** Ikuti [Menyiapkan penyimpanan milik pelanggan di Amazon S3](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage#amazon-s3) hingga akhir [Membuat dan menghubungkan bucket Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage#create-the-bucket-and-roles).
* **Google Cloud Storage:** Ikuti [Menyiapkan penyimpanan milik pelanggan di Google Cloud Storage](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage#google-cloud-storage) hingga akhir [Membuat dan menguji bucket](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage#gcs-create-the-bucket).

Bucket Anda dapat digunakan oleh workspace setelah **Test setup** lulus.

## 3. Aktifkan EFS untuk workspace

Untuk mengaktifkan Enterprise Frontier Safeguards untuk workspace, buka halaman [Retensi data](https://platform.claude.com/data-controls/retention) di Claude Console. Pilih **Enterprise Frontier Safeguards** untuk workspace terlebih dahulu, lalu penyimpanan Anda, lalu kunci Anda sendiri jika Anda menginginkannya, lalu simpan.

Dengan EFS, Anthropic Human Review selalu nonaktif, sehingga organisasi Anda bertanggung jawab untuk meninjau setiap [Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases) yang dikirim Anthropic kepada Anda. Saat Anda menyimpan, Claude Console menonaktifkan [Anthropic Human Review](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review) untuk workspace tersebut.

Tentukan siapa di tim Anda yang meninjau Safety Cases. Untuk mempelajari bagaimana Safety Cases sampai ke tim Anda, lihat [Mendapatkan Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases#prepare).

Beberapa organisasi yang sudah memiliki akses ke EFS memiliki satu langkah tambahan. Langkah ini berlaku jika organisasi Anda memiliki pengaturan [Legacy Zero Data Retention (ZDR)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq#glossary) sekaligus Business Associate Agreement (BAA) dengan Anthropic. Setiap kali Anda mengaktifkan EFS untuk sebuah workspace, Claude Console menampilkan kotak centang wajib terkait informasi kesehatan yang dilindungi.

<Steps>
  <Step title="Pilih Enterprise Frontier Safeguards">
    Untuk memilih kartu **Enterprise Frontier Safeguards** saat Anda membuat workspace, baca terlebih dahulu sisa bagian ini. Kemudian, buat workspace di halaman [Ruang kerja](https://platform.claude.com/settings/workspaces) dan pilih **Enterprise Frontier Safeguards**, penyimpanan Anda, dan kunci Anda jika Anda menggunakannya. Kemudian, lanjutkan ke [Periksa penyiapan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#check-your-setup).

    Jika Anda tidak dapat memilih bucket Anda saat membuat workspace, pastikan bucket tersebut telah lulus **Test setup**. Jika itu tidak membantu, atau Claude Console tidak menyelesaikan pembuatan workspace, hubungi tim akun Anthropic Anda.

    Untuk memilih kartu tersebut untuk workspace yang sudah Anda miliki, beralihlah dari **Organisasi** ke workspace tersebut di bagian atas halaman [Retensi data](https://platform.claude.com/data-controls/retention). Anda tidak dapat memilih **Enterprise Frontier Safeguards** untuk workspace default.

    Jika workspace tersebut menangani PHI, jangan pindahkan ke EFS. Lihat [Jauhkan PHI dari EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#phi).

    Jika tidak, pilih kartu **Enterprise Frontier Safeguards**. Jika Claude Console menandai kartu tersebut sebagai **Ineligible**, tooltip pada lencana tersebut menjelaskan alasannya dan apa yang harus dilakukan.
  </Step>

  <Step title="Pilih penyimpanan Anda">
    <Warning>
      Hingga [pilihan bucket Anda berlaku](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage#how-long-changes-take), data keselamatan tersegel mungkin dikirim ke penyimpanan yang dikelola Anthropic, bahkan dari workspace baru, dan bahkan jika organisasi Anda memiliki pengaturan Legacy Zero Data Retention (ZDR). Kirim hanya permintaan uji tanpa data sensitif ke workspace ini hingga 10 menit setelah objek baru pertama masuk ke `slab/` atau `safeguards-data/slab/` di bucket Anda.
    </Warning>

    Satu pengecualian adalah workspace yang sudah ada pada **Legacy ZDR** yang mendapatkan bucket pertamanya pada langkah ini. Hingga pilihan bucket Anda berlaku, Anthropic tidak menyimpan data workspace tersebut lebih banyak daripada saat berada pada Legacy ZDR.

    Pilih bucket Anda di bawah **Sealed Safety Data storage**. Claude Console tidak dapat membuat workspace dengan **Enterprise Frontier Safeguards** tanpa bucket. Secara opsional, pilih bucket tersebut di bawah **Safety Case and Transcript storage** juga, sekarang atau nanti. Workspace memiliki dua pengaturan penyimpanan:

    * **Sealed Safety Data storage:** Menetapkan ke mana Anthropic mengirim [data keselamatan tersegel](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-owned-storage#what-is-stored): prompt, respons, dan penalaran model, yang dienkripsi dalam format Anthropic. Tim Anda tidak dapat membaca data keselamatan tersegel, bahkan di bucket milik Anda sendiri.
    * **Safety Case and Transcript storage:** Menetapkan ke mana Anthropic mengirim transkrip dan Safety Cases untuk dibaca tim Anda. Untuk menerimanya di bucket Anda, lihat [Transkrip dan Safety Cases di bucket Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage#case-and-transcript-bucket).

    Jika Anda membiarkan **Safety Case and Transcript storage** pada **Not copied to your storage**, tim Anda mendapatkan Safety Cases hanya jika organisasi Anda memiliki [akses ke Safety Cases API](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access).

    Setelah workspace menggunakan bucket Anda, bucket tersebut terikat ke organisasi ini. Anggap keterikatan tersebut bersifat permanen. Untuk bucket Google Cloud Storage, baca juga [Menggunakan bucket Cloud Storage Anda di workspace](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage#gcs-use-your-bucket-in-a-workspace) sebelum Anda menyimpan.

    <Warning>
      Pastikan Compliance API aktif sebelum Anda mengirim permintaan, dan biarkan tetap aktif. Permintaan yang Anda kirim saat Compliance API nonaktif tidak memiliki transkrip, sehingga tim Anda tidak dapat meninjaunya nanti. Untuk menemukan pengaturan tersebut, lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api).
    </Warning>
  </Step>

  <Step title="Lampirkan kunci yang dikelola pelanggan">
    Untuk mengenkripsi data Anda dengan kunci Anda sendiri, pilih kunci tersebut di bawah **Kunci enkripsi**. Anda dapat memilih kunci setelah Anda [membuat dan mendaftarkannya](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-managed-keys#attach-a-customer-managed-key). Melampirkan kunci bersifat permanen, jadi baca [batasan kunci yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/cmek#what-you-commit-to) sebelum Anda menyimpan.

    Pada workspace yang sudah melayani lalu lintas, kunci dapat memerlukan waktu hingga satu hari untuk berlaku setelah Anda menyimpan.

    Kunci juga menonaktifkan beberapa fitur. Lihat [apa yang berubah dengan kunci](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-platform#turned-off-or-changed).
  </Step>
</Steps>

## 4. Tetapkan kebijakan untuk workspace baru

Secara opsional, Anda dapat menetapkan kebijakan tingkat organisasi agar workspace baru menggunakan kontrol EFS. Dengan kebijakan, Anda memilih pengaturan untuk workspace baru. Anda dapat mewajibkan agar [Anthropic Human Review](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review) aktif atau nonaktif (di bawah **Who reviews flagged cases?**), mewajibkan penyimpanan milik pelanggan atau kunci yang dikelola pelanggan, atau menyebutkan bucket atau kunci tertentu.

[Daftarkan kunci](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#add-cloud-resources) atau [tambahkan bucket](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage) sebelum Anda mewajibkannya, atau tidak ada yang dapat membuat workspace yang menyimpan data keselamatan tersegel.

Untuk menetapkan atau mengubah kebijakan, pilih **Organisasi** di bagian atas halaman [Retensi data](https://platform.claude.com/data-controls/retention) di Claude Console, lalu temukan **Policy for new workspaces**.

Kebijakan ini berlaku untuk workspace baru dan tidak mengubah workspace yang sudah ada. Untuk mengubah workspace yang sudah ada, lihat [Aktifkan EFS untuk workspace](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#turn-on-efs-for-a-workspace). Jika permintaan untuk membuat atau mengubah workspace melanggar kebijakan, Anthropic menolaknya.

## 5. Periksa penyiapan Anda

Kirim permintaan uji tanpa data sensitif ke workspace. Objek baru muncul di `slab/` atau `safeguards-data/slab/` di bucket yang Anda pilih di bawah **Sealed Safety Data storage**, setelah [pilihan bucket Anda berlaku](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage#how-long-changes-take). Tunggu 10 menit setelah objek baru pertama sebelum Anda mengirim lalu lintas sungguhan. Jika workspace lain sudah mengirim data ke bucket ini, objek baru tidak menunjukkan bahwa perubahan ini telah berlaku, jadi tanyakan kepada tim akun Anthropic Anda sebelum Anda mengirim lalu lintas sungguhan.

## Periksa siapa yang mengakses bucket dan kunci Anda

Untuk melihat siapa yang mengakses bucket Amazon S3 dan kunci yang dikelola pelanggan milik Anda, periksa log Anda sendiri. Jika Anda menemukan pemanggil lain, hubungi tim akun Anthropic Anda.

* **Bucket Amazon S3:** Buka **Event history** di AWS CloudTrail di `us-east-2`, meskipun bucket Anda berada di region lain. Setiap panggilan `AssumeRole` ke peran IAM yang dibuat oleh penyiapan Anda harus berasal dari akun AWS Anthropic yang disebutkan dalam file penyiapan Anda. File penyiapan Claude Console menyebutkan akun `804820989669`. Untuk juga mencatat pembacaan, penulisan, dan penghapusan objek, lihat [Panggilan Anthropic di AWS CloudTrail](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage-manage#cloudtrail).
* **Kunci yang dikelola pelanggan:** Setelah [kunci Anda berlaku](https://platform.claude.com/docs/id/manage-claude/cmek-how-it-works#when-your-key-takes-effect), log audit kunci Anda menampilkan panggilan dari Anthropic, tetapi tidak satu panggilan untuk setiap permintaan. Setiap panggilan di luar tim Anda harus berasal dari identitas yang disebutkan oleh [halaman penyiapan untuk layanan kunci Anda](https://platform.claude.com/docs/id/manage-claude/cmek#set-it-up). Di AWS CloudTrail, identitas tersebut menampilkan `userIdentity.accountId` `915198916910` dan `userIdentity.principalId` yang diakhiri dengan `:anthropic-cmek`.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Tinjau Safety Cases" icon="file" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases">
    Terima, selidiki, dan tanggapi Safety Cases yang dikirim Anthropic.
  </Card>

  <Card title="Jika kunci Anda berhenti berfungsi" icon="lock" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-managed-keys#if-your-key-stops-working">
    Apa yang terjadi pada permintaan, dan apa yang harus dilakukan.
  </Card>

  <Card title="Jika bucket Anda berhenti berfungsi" icon="database" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage-manage#if-your-bucket-stops-working">
    Apa yang terjadi pada data Anda, dan cara melakukan pemulihan.
  </Card>

  <Card title="Mengubah atau berhenti menggunakan bucket Anda" icon="sliders" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage-manage#change-or-stop-using-your-bucket">
    Pindah ke bucket baru atau keluarkan workspace dari EFS.
  </Card>
</CardGroup>
