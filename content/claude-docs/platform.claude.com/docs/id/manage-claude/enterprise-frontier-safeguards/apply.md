---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: d947e19a2088c2e6d3b53869ddf9134b95209340fae765317ffd0f4a37ecdd70
---

---
title: Mengajukan permohonan Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply
description: Ajukan permohonan Enterprise Frontier Safeguards dan Enterprise Data Controls, atau pengecualian untuk menggunakan Covered Models di bawah Legacy zero data retention, dalam satu permohonan.
---

Hanya perusahaan yang disetujui oleh Anthropic yang dapat mengaktifkan [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) (EFS). Jika vendor perangkat lunak meminta Anda untuk mengajukan permohonan, ikuti [Mengajukan permohonan dari tautan vendor](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply-from-a-link) alih-alih halaman ini.

<Where cloud="aws_bedrock" label="Amazon Bedrock">

Di Amazon Bedrock, Anda mendapatkan akses melalui AWS. Untuk memulai, lihat [Enterprise Frontier Safeguards di Amazon Bedrock](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock).

</Where>

<Where cloud="google_vertex_ai" label="Claude Models on Google Cloud (Google managed)">

Di Claude Models on Google Cloud (Google managed), Anda mendapatkan akses melalui tim akun Anthropic Anda. Jika Anda tidak memiliki tim akun, hubungi [tim penjualan Anthropic](https://claude.com/contact-sales). Sebelum Anda menghubungi mereka, baca [Enterprise Frontier Safeguards di Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform).

</Where>

<Where cloud="claude aws gcp" label="Claude Platform or Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

Untuk mendapatkan persetujuan, ajukan permohonan di Verification Portal, situs Anthropic untuk mengajukan permohonan ke program. Program ini ditujukan bagi organisasi mapan yang dapat diverifikasi oleh Anthropic dari catatan publik. Peninjauan dapat memakan waktu beberapa minggu.

Di Claude Platform, permohonan ini juga mencakup [Enterprise Data Controls](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview#enterprise-data-controls). Untuk organisasi yang sudah memiliki [Legacy zero data retention (Legacy ZDR)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq#glossary), permohonan ini juga mencakup [pengecualian retensi data](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply#exemption) untuk [Covered Models](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements), yaitu model-model yang memerlukan retensi data.

Jika halaman [Program](https://platform.claude.com/settings/programs) di Claude Console menampilkan **Enterprise Frontier Safeguards**, perusahaan Anda sudah memenuhi syarat. Lanjutkan ke [langkah 5, Selesaikan penyiapan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply#accept-the-terms).

<Warning>
  Enterprise Frontier Safeguards berada dalam tahap beta. Fitur ini tersedia berdasarkan perjanjian Anda dengan Anthropic, seperti ketentuan Internal use only, [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms).
</Warning>

## Pilih organisasi yang mengajukan permohonan

Ajukan permohonan satu kali untuk seluruh perusahaan Anda, dari organisasi tempat Anda berencana menggunakan EFS atau pengecualian tersebut. Jika perusahaan Anda sudah mengajukan permohonan, jangan mengajukan lagi. Setiap lembaga pemerintah mengajukan permohonan secara terpisah.

<Where cloud="claude" label="Claude Platform">

Anda dapat menautkan organisasi Claude Anda yang lain setelah persetujuan. Jika perusahaan Anda melayani pelanggan melalui organisasi terpisah, ajukan permohonan dari organisasi tersebut dan tautkan organisasi internal Anda setelah persetujuan. Sampai saat itu, jangan membuka portal dari organisasi internal, karena hal itu dapat memblokir penautan, seperti yang dijelaskan di [Mendapatkan Enterprise Frontier Safeguards untuk organisasi internal Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization).

</Where>

<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

Jika perusahaan Anda melayani pelanggan melalui organisasi terpisah, ajukan permohonan dari organisasi tersebut sebagai gantinya. Untuk menggunakan EFS di organisasi internal Anda, hubungi tim akun Anda alih-alih membuka portal dari organisasi tersebut.

</Where>

## Sebelum Anda memulai

Untuk mengajukan permohonan, Anda memerlukan hal-hal berikut:

<Where cloud="claude" label="Claude Platform">

* Peran Admin organisasi di organisasi yang mengajukan permohonan (akun individu tidak dapat mengajukan permohonan)
* Peran Admin organisasi di setiap organisasi yang sudah ditautkan ke organisasi tersebut di portal
* Akses masuk dengan alamat email kantor pada domain perusahaan Anda

</Where>

<Where cloud="aws" label="Claude Platform on AWS">

* Peran Admin di Claude Console, yang Anda pilih saat masuk dari AWS Console
* Peran Admin organisasi di setiap organisasi Claude yang sudah ditautkan oleh perusahaan Anda di portal

</Where>

<Where cloud="gcp" label="Claude Models on Google Cloud (Anthropic managed)">

* [`roles/claude.admin`](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console) pada proyek Google Cloud yang organisasi Claude-nya mengajukan permohonan, yang memungkinkan Anda membuka Console dari Google Cloud
* Peran Admin organisasi di setiap organisasi Claude yang sudah ditautkan oleh perusahaan Anda di portal

</Where>

## 1. Periksa batasannya

Portal dapat menerima permohonan dari organisasi yang tidak dapat menggunakan apa yang dimohonkannya, jadi periksa batasannya terlebih dahulu.

### Batasan EFS dan Enterprise Data Controls

* EFS hanya untuk penggunaan internal organisasi Anda, kecuali Anthropic menyetujui perusahaan Anda untuk [menawarkan EFS kepada pelanggan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms).
* Organisasi dengan [kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness) yang diaktifkan tidak dapat memperoleh EFS.
* Anda tidak dapat menggabungkan EFS dengan beberapa program akses Anthropic, jadi beri tahu tim akun Anthropic Anda atau [dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support) program mana yang digunakan oleh organisasi Anda. Anda dapat menggabungkannya dengan [Cyber Verification Program](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program).

Di Claude Platform, menerima ketentuan memberikan akses ke EFS hanya kepada organisasi yang [tidak memproses “protected health information” (informasi kesehatan yang dilindungi), atau PHI](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#phi). Memiliki “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan Anthropic tidak mengubah hal tersebut. Jika Anda memiliki BAA, EFS saat ini tidak tersedia di Claude Models on Google Cloud (Google managed) atau Amazon Bedrock.

Jika perusahaan Anda memiliki “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan Anthropic sekaligus Legacy Zero Data Retention (ZDR), [gunakan EFS di organisasi baru](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#baa). Jangan mengonfirmasi bahwa organisasi Anda saat ini bebas dari PHI, baik di Verification Portal maupun melalui tim akun Anda.

<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

Batasan yang sama terkait PHI berlaku di Claude Platform on AWS and Claude Models on Google Cloud (Anthropic managed).

</Where>

Anda tetap dapat mengajukan permohonan jika orang di luar perusahaan Anda menggunakan produk yang Anda bangun di atas Claude. Permohonan akan memberi tahu Anda jika persetujuan tidak mencakup lalu lintas tersebut.

### Batasan pengecualian retensi data

Dengan pengecualian ini, organisasi yang sudah memiliki Legacy ZDR dapat menggunakan Covered Models yang didukung di bawah Legacy ZDR. Batasan berikut berlaku:

* Pengecualian ini tidak mengaktifkan Legacy ZDR.
* Pengecualian ini memiliki batas waktu pada beberapa model.
* Pengecualian ini hanya mencakup organisasi untuk penggunaan internal tanpa kesiapan HIPAA.
* Jika diperoleh dari permohonan ini, pengecualian ini tidak mencakup [permintaan yang menggunakan Cyber Verification Program](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#legacy-zdr).

Untuk menawarkan zero data retention kepada pelanggan produk Anda, Anda [menerima ketentuan terpisah](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#before-you-begin). Permohonan ini tidak menggantikan ketentuan tersebut.

## 2. Kumpulkan detail perusahaan Anda

Sebagian besar jawaban berasal dari tim lain, jadi tanyakan kepada mereka sejak awal.

| Siapa yang memilikinya | Apa yang perlu dikumpulkan |
| ----- | ----- |
| Anda | Tanda pengenal resmi pemerintah dan swafoto, jika Anda belum memverifikasi identitas Anda di portal |
| Hukum | Nama resmi dan alamat<br />Negara, nomor, dan tanggal pendaftaran<br />Pemilik mayoritas, beserta catatan kepemilikan apa pun |
| Keuangan | Setidaknya satu angka yang tersedia untuk publik (pendapatan, valuasi, pendanaan yang dihimpun, atau jumlah karyawan), beserta sumbernya |
| Admin cloud | ID organisasi Claude Anda yang lain, akun AWS, proyek Google Cloud, dan langganan Azure yang menggunakan Claude (nomor proyek untuk Google Cloud) |
| Produk | Apakah orang di luar perusahaan Anda menggunakan produk yang Anda bangun di atas Claude<br />Apakah mereka dapat memberikan prompt ke model<br />Tautan ke produk tersebut, beserta deskripsi singkat |
| Keamanan | Kontak keamanan yang dapat dihubungi 24/7 |

<Where cloud="claude" label="Claude Platform">

Kontak keamanan harus berada pada domain email Anda.

</Where>

### Badan publik dan universitas

Universitas dan badan publik, seperti lembaga pemerintah, memberikan detail yang berbeda:

| Jenis | Juga kumpulkan | Anda dapat melewati |
| ----- | ----- | ----- |
| Badan publik | Halaman web pemerintah yang menyebutkan nama Anda | Angka keuangan<br />Pemilik mayoritas<br />Detail pendaftaran |
| Universitas swasta | ID akreditasi | Nomor pendaftaran |
| Universitas negeri | ID akreditasi<br />Halaman web pemerintah yang menyebutkan nama Anda | Angka keuangan<br />Pemilik mayoritas<br />Nomor pendaftaran |

Entitas hukum yang terpisah, atau laboratorium, perusahaan, atau dana yang dimiliki atau dikendalikan pemerintah, tetap memberikan detail pendaftarannya.

Jika portal meminta pemeriksaan bisnis untuk lembaga pemerintah Anda, tanyakan kepada tim akun Anda atau [hubungi dukungan](https://support.claude.com/en/articles/9015913-how-to-get-support) sebelum Anda memulainya.

## 3. Kirimkan permohonan

Saat Anda menautkan akun cloud dalam permohonan, portal dapat menanyakan apakah akun tersebut untuk [penggunaan internal atau penggunaan oleh pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps). Mengubah jawaban tersebut di kemudian hari dapat memerlukan permintaan dukungan.

Untuk mengirimkan permohonan, ikuti langkah-langkah berikut:

<Where cloud="claude" label="Claude Platform">

1. Buka [permohonan Enterprise Frontier Safeguards](https://portal.anthropic.com/programs/efs-application) dan masuk dengan akun Console Anda. Jika Anda membuat akun, pilih **Perusahaan atau organisasi**.
2. Pilih organisasi yang mengajukan permohonan.
3. Klik **Mulai pendaftaran** dan ikuti petunjuknya.

</Where>

<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

1. Di halaman [Hibah atau Program](https://platform.claude.com/settings/grants) pada Console, klik **Buka Portal Verifikasi**. Anda hanya dapat masuk ke portal dari Console.
2. Masuk dan klik **Terapkan** pada kartu **Enterprise Frontier Safeguards**.
3. Klik **Mulai pendaftaran** dan ikuti petunjuknya.

</Where>

Jika portal menampilkan tombol penyiapan seperti **Setujui ketentuan** sebagai pengganti permohonan, perusahaan Anda sudah memenuhi syarat. Lanjutkan ke [langkah 5, Selesaikan penyiapan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply#accept-the-terms).

Setelah Anda mengirimkannya, halaman permohonan menampilkan **Sedang ditinjau**. Jika sebaliknya muncul pesan bahwa organisasi Anda belum memenuhi syarat, portal tidak mengirimkan permohonan tersebut, sehingga tidak akan ada keputusan.

## 4. Tunggu keputusan

Halaman permohonan menampilkan kapan keputusan dapat diharapkan serta apa pun yang perlu Anda jawab atau coba lagi.

Ada dua hal yang penting selama Anda menunggu:

* Jika Anda berencana menerima ketentuan EFS, bersiaplah untuk [persyaratan program](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#program-requirements), yang dapat memerlukan waktu untuk dipenuhi.
* Kecuali organisasi Anda sudah memiliki pengecualian, Anda hanya dapat menggunakan Covered Models dengan retensi data. Dengan Legacy ZDR, Anda dapat [mengaktifkan retensi 30 hari untuk workspace](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#enable-30-day-retention-for-a-workspace), di mana Anthropic menyimpan prompt dan respons. Pengaturan tersebut tetap aktif setelah persetujuan hingga Anda mengubahnya di halaman [Retensi data](https://platform.claude.com/data-controls/retention) pada Console.

Anthropic mengirimkan keputusan kepada Anda melalui email<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">, tetapi email tersebut mungkin tidak sampai kepada Anda, jadi periksa juga portal</Where>. Langkah Anda selanjutnya bergantung pada apa yang ditampilkan halaman tersebut:

| Yang Anda lihat | Yang harus dilakukan |
| ----- | ----- |
| **Disetujui**, dengan **Finish setup** | Lanjutkan ke [langkah 5, Selesaikan penyiapan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply#accept-the-terms). |
| **You’re approved**, dengan **Set up organizations** | Ketentuan EFS tidak terbuka untuk perusahaan Anda. Jika Legacy ZDR berlaku, Anda tetap dapat memperoleh pengecualian retensi data di [langkah 5, Selesaikan penyiapan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply#accept-the-terms).<br />Untuk EFS, klik **Contact support**. |
| **Setup isn’t open for this organization yet** | Anda telah disetujui, tetapi organisasi ini tidak dapat menerima ketentuan. Klik **Hubungi dukungan**. |
| **Not eligible yet** | Anthropic tidak menyetujui permohonan tersebut, atau persetujuannya telah berakhir. Jika halaman menyebutkan kapan Anda dapat mengajukan permohonan lagi, tunggu hingga saat itu lalu klik **Apply again**.<br />Jika tidak, klik **Hubungi dukungan**. |

## 5. Selesaikan penyiapan

<Where cloud="claude" label="Claude Platform">

<Warning>
  Anda tidak dapat membatalkan sendiri beberapa pilihan penyiapan, seperti menautkan organisasi atau memilih **Customer use**.
</Warning>

</Where>

Persetujuan membuat perusahaan Anda memenuhi syarat, tetapi EFS belum aktif sampai Anda menerima ketentuan dan menyiapkan workspace.

<Where cloud="claude" label="Claude Platform">

Sebelum memulai, baca [Rencanakan penyiapan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#plan-your-setup) dalam panduan penyiapan dan tentukan hal berikut:

* **Apakah akan menerima ketentuan:** Terima ketentuan untuk EFS atau Enterprise Data Controls. Anda tidak memerlukannya untuk [pengecualian retensi data](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply#exemption), yang tetap diperoleh organisasi **Internal use** yang memenuhi syarat.
* **Bagaimana setiap organisasi digunakan:** Jawab berdasarkan penggunaan sebenarnya, dengan definisi [penggunaan internal dan penggunaan oleh pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps) dari panduan penyiapan.
* **Organisasi mana yang akan ditautkan atau dibuat:** Sebuah organisasi tidak dapat menggunakan EFS sampai ditautkan ke perusahaan Anda di portal. Portal hanya membuat organisasi baru saat Anda menerima ketentuan.

Di [Verification Portal](https://portal.anthropic.com), buka **Enterprise Frontier Safeguards** di bawah **Program**. Klik tombol penyiapan yang ditampilkan, seperti **Finish setup**, dan ikuti petunjuknya. Petunjuk tersebut menanyakan bagaimana setiap organisasi digunakan dan apakah organisasi tersebut [memproses PHI](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#phi). Jika petunjuk tersebut tidak menawarkan untuk menautkan organisasi yang Anda perlukan dan tidak menjelaskan alasannya, [hubungi dukungan](https://support.claude.com/en/articles/9015913-how-to-get-support).

Berhentilah pada bagian ketentuan dan ikuti bagian yang sesuai dengan apa yang telah Anda putuskan.

</Where>

<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

Portal tidak menanyakan bagaimana organisasi Anda digunakan, jadi mintalah bantuan tim akun Anda atau [hubungi dukungan](https://support.claude.com/en/articles/9015913-how-to-get-support) agar organisasi Anda diatur ke [penggunaan internal atau penggunaan oleh pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps). Kemudian, ikuti bagian yang sesuai dengan kebutuhan Anda.

</Where>

### Terima ketentuan EFS

<Where cloud="claude" label="Claude Platform">

Satu set ketentuan mencakup EFS dan Enterprise Data Controls. Anda tidak dapat membatalkan sendiri penerimaan ketentuan tersebut, jadi baca terlebih dahulu [apa yang berubah saat Anda mendapatkan akses](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#what-getting-access-changes) untuk organisasi Anda yang tertaut. Konfirmasikan persyaratan program dan terima ketentuan.

Saat halaman [Program](https://platform.claude.com/settings/programs) pada Console menampilkan **Konfigurasikan**, Anda sudah memiliki akses. Langkah Anda selanjutnya bergantung pada apa yang Anda gunakan:

* **EFS:** Lanjutkan ke [Tambahkan sumber daya cloud](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#add-cloud-resources) dalam panduan penyiapan.
* **Hanya Enterprise Data Controls:** Anda tidak memerlukan bucket penyimpanan sendiri. Lihat [Enterprise Data Controls](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview#enterprise-data-controls) dalam ikhtisar.

Jika halaman tersebut tidak menampilkan **Konfigurasikan**, periksa kasus-kasus di akhir bagian [Terima ketentuan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps) dalam panduan penyiapan.

</Where>

<Where cloud="aws" label="Claude Platform on AWS">

Untuk menggunakan EFS, ikuti [Menyiapkan Enterprise Frontier Safeguards di Claude Platform on AWS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-claude-platform-on-aws).

</Where>

<Where cloud="gcp" label="Claude Models on Google Cloud (Anthropic managed)">

Untuk menggunakan EFS, ikuti [Menyiapkan Enterprise Frontier Safeguards di Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-claude-models-on-google-cloud-anthropic-managed).

</Where>

### Selesaikan tanpa ketentuan untuk hanya mendapatkan pengecualian

<Where cloud="claude" label="Claude Platform">

Organisasi yang memenuhi syarat yang Anda tandai sebagai **Internal use** mendapatkan [pengecualian retensi data](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply#exemption). Jika portal menampilkan ketentuan EFS, klik **Finish without terms**, atau **Batal** jika tombol tersebut tidak ada. Kedua tombol tersebut mempertahankan penggunaan yang Anda tandai, dan Anda dapat menerima ketentuan di kemudian hari.

</Where>

<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

Setelah organisasi yang memenuhi syarat diatur ke penggunaan internal, organisasi tersebut mendapatkan [pengecualian retensi data](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply#exemption).

</Where>

Untuk memeriksanya, [kirim permintaan](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) ke Covered Model yang didukung dari workspace Legacy ZDR di organisasi penggunaan internal. Dengan pengecualian, permintaan berhasil. Tanpa pengecualian, permintaan gagal dengan [kesalahan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Model yang tidak didukung oleh pengecualian akan gagal dengan cara yang sama.

</Where>
