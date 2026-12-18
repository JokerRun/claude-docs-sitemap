---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply-from-a-link
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 80dbf088957dacf76aab86bc1f78808d224d228d19eaa1540ebcc4a6d77bf4ce
---

---
title: Mengajukan permohonan dari tautan vendor
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply-from-a-link
description: Tautkan organisasi Anda ke vendor dan ajukan permohonan ke Anthropic untuk zero data retention atau Enterprise Frontier Safeguards pada permintaan yang Anda kirim melalui produknya.
---

Halaman ini ditujukan untuk Anda jika perusahaan Anda menggunakan Claude di dalam produk vendor perangkat lunak, seperti asisten coding atau alat dukungan pelanggan. Gunakan halaman ini jika vendor tersebut meminta Anda untuk mengajukan permohonan zero data retention atau Enterprise Frontier Safeguards. Jika tidak ada vendor yang meminta Anda, lihat [Mengajukan permohonan Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply) sebagai gantinya.

Vendor Anda memberi Anda tautan yang membuka Verification Portal, situs Anthropic untuk mengajukan permohonan ke program. Portal menyebut vendor Anda sebagai platform atau mitra. Permohonan ini ditujukan untuk organisasi mapan yang dapat diverifikasi Anthropic dari catatan publik. Anthropic meninjau setiap permohonan, yang dapat memakan waktu beberapa minggu.

Jika Anthropic menyetujui perusahaan Anda, permintaan Anda melalui vendor dapat memperoleh hal-hal berikut:

* **Pengecualian retensi data:** [Covered Models](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements), yaitu model yang memerlukan retensi data, berjalan di bawah [Legacy zero data retention (Legacy ZDR)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq#glossary) milik vendor.
* **[Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) (EFS):** Permintaan Anda mendapatkan EFS jika vendor mendukungnya.

Jika Anthropic sudah menyetujui perusahaan Anda, tautkan organisasi Anda di [langkah 3, Tautkan organisasi Anda dan ajukan permohonan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply-from-a-link#submit), dan lewati permohonan. Kemudian, lanjutkan ke [langkah 5, Selesaikan penyiapan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply-from-a-link#accept-the-terms).

<Warning>
  Enterprise Frontier Safeguards berada dalam tahap beta. Fitur ini tersedia berdasarkan perjanjian Anda dengan Anthropic, seperti ketentuan Internal use only, [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms).
</Warning>

## Sebelum Anda memulai

Untuk mengajukan permohonan, Anda memerlukan hal-hal berikut:

* Peran Admin organisasi di organisasi perusahaan Anda pada Claude API (akun individu tidak dapat mengajukan permohonan)
* Peran Admin organisasi di setiap organisasi yang sudah ditautkan ke organisasi tersebut di portal
* Akses masuk dengan alamat email kantor pada domain perusahaan Anda

## 1. Periksa batasannya

Melalui vendor, persetujuan hanya mencakup penggunaan internal perusahaan Anda, dan permohonan meminta Anda untuk mengonfirmasi hal tersebut.

### Batasan pengecualian retensi data

* Pengecualian ini hanya berlaku jika vendor memiliki Legacy ZDR dan telah menyelesaikan langkah-langkahnya sendiri dengan Anthropic.
* Pengecualian ini memiliki batas waktu pada beberapa model.
* Pengecualian ini tidak mencakup [permintaan yang menggunakan Cyber Verification Program](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#legacy-zdr).

### Batasan EFS

* EFS hanya untuk penggunaan internal organisasi Anda, kecuali Anthropic menyetujui perusahaan Anda untuk [menawarkan EFS kepada pelanggan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms).
* Organisasi dengan [kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness) yang diaktifkan tidak dapat memperoleh EFS.
* Anda tidak dapat menggabungkan EFS dengan beberapa program akses Anthropic, jadi beri tahu tim akun Anthropic Anda atau [dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support) program mana yang digunakan oleh organisasi Anda. Anda dapat menggabungkannya dengan [Cyber Verification Program](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program).

Di Claude Platform, menerima ketentuan memberikan akses ke EFS hanya kepada organisasi yang [tidak memproses “protected health information” (informasi kesehatan yang dilindungi), atau PHI](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#phi). Memiliki “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan Anthropic tidak mengubah hal tersebut. Jika Anda memiliki BAA, EFS saat ini tidak tersedia di Claude Models on Google Cloud (Google managed) atau Amazon Bedrock.

Jika perusahaan Anda memiliki “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan Anthropic sekaligus Legacy Zero Data Retention (ZDR), [gunakan EFS di organisasi baru](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#baa). Jangan mengonfirmasi bahwa organisasi Anda saat ini bebas dari PHI, baik di Verification Portal maupun melalui tim akun Anda.

Melalui vendor, Anda memegang bucket dan kunci Anda sendiri, yang penyiapannya dibantu oleh vendor. Tim Anda juga meninjau setiap Safety Case. Enterprise Data Controls tidak mencakup permintaan melalui vendor.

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

Kontak keamanan harus berada pada domain email Anda.

### Badan publik dan universitas

Universitas dan badan publik, seperti lembaga pemerintah, memberikan detail yang berbeda:

| Jenis | Juga kumpulkan | Anda dapat melewati |
| ----- | ----- | ----- |
| Badan publik | Halaman web pemerintah yang menyebutkan nama Anda | Angka keuangan<br />Pemilik mayoritas<br />Detail pendaftaran |
| Universitas swasta | ID akreditasi | Nomor pendaftaran |
| Universitas negeri | ID akreditasi<br />Halaman web pemerintah yang menyebutkan nama Anda | Angka keuangan<br />Pemilik mayoritas<br />Nomor pendaftaran |

Entitas hukum yang terpisah, atau laboratorium, perusahaan, atau dana yang dimiliki atau dikendalikan pemerintah, tetap memberikan detail pendaftarannya.

Jika portal meminta pemeriksaan bisnis untuk lembaga pemerintah Anda, tanyakan kepada tim akun Anda atau [hubungi dukungan](https://support.claude.com/en/articles/9015913-how-to-get-support) sebelum Anda memulainya.

## 3. Tautkan organisasi Anda dan ajukan permohonan

Tautan berlaku sekitar satu jam, jadi mintalah tautan baru kepada vendor saat Anda siap. Ajukan permohonan satu kali untuk seluruh perusahaan Anda. Jika perusahaan Anda memiliki lebih dari satu organisasi Claude, [pilih organisasi yang mengajukan permohonan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply#choose-organization) sebelum Anda membuka tautan.

Saat Anda menautkan akun cloud dalam permohonan, portal dapat menanyakan apakah akun tersebut untuk [penggunaan internal atau penggunaan oleh pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps). Mengubah jawaban tersebut di kemudian hari dapat memerlukan permintaan dukungan.

Untuk menautkan organisasi Anda dan mengajukan permohonan, ikuti langkah-langkah berikut:

1. Buka tautan dan masuk ke organisasi perusahaan Anda. Jika perusahaan Anda belum memilikinya, buat organisasi dan pilih **Perusahaan atau organisasi**.
2. Klik **Tautkan profil** untuk menautkan organisasi ke [profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles) Anda di vendor.
3. Dari program yang ditawarkan portal, buka **Enterprise Frontier Safeguards** dan mulai permohonan.
4. Ikuti petunjuknya. Jika formulir menanyakan cara Anda mengajukan permohonan, pilih **From a platform’s link**.

Setelah Anda mengirimkannya, halaman permohonan menampilkan **Sedang ditinjau**. Jika sebaliknya muncul pesan bahwa organisasi Anda belum memenuhi syarat, portal tidak mengirimkan permohonan tersebut, sehingga tidak akan ada keputusan.

## 4. Tunggu keputusan

Halaman permohonan menampilkan kapan keputusan dapat diharapkan serta apa pun yang perlu Anda jawab atau coba lagi.

Jika Anda berencana menggunakan EFS, bersiaplah untuk [persyaratan program](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#program-requirements), yang dapat memerlukan waktu untuk dipenuhi.

Anthropic mengirimkan keputusan kepada Anda melalui email. Langkah Anda selanjutnya bergantung pada apa yang ditampilkan halaman tersebut:

| Yang Anda lihat | Yang harus dilakukan |
| ----- | ----- |
| **Disetujui**, dengan **Finish setup** | Lanjutkan ke [langkah 5, Selesaikan penyiapan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply-from-a-link#accept-the-terms). |
| **You’re approved**, dengan **Set up organizations** | Ketentuan EFS tidak terbuka untuk perusahaan Anda. Jika Legacy ZDR berlaku, Anda tetap dapat memperoleh pengecualian retensi data di [langkah 5, Selesaikan penyiapan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply-from-a-link#accept-the-terms).<br />Untuk EFS, klik **Contact support**. |
| **Setup isn’t open for this organization yet** | Anda telah disetujui, tetapi organisasi ini tidak dapat menerima ketentuan. Klik **Hubungi dukungan**. |
| **Not eligible yet** | Anthropic tidak menyetujui permohonan tersebut, atau persetujuannya telah berakhir. Jika halaman menyebutkan kapan Anda dapat mengajukan permohonan lagi, tunggu hingga saat itu lalu klik **Apply again**.<br />Jika tidak, klik **Hubungi dukungan**. |

## 5. Selesaikan penyiapan

Ikuti bagian yang sesuai dengan kebutuhan Anda.

### Dapatkan pengecualian retensi data

Anda tidak perlu menerima ketentuan apa pun untuk pengecualian ini. Beri tahu vendor bahwa Anda telah disetujui. Pengecualian berlaku setelah vendor memindahkan permintaan Anda, jadi tanyakan kepada vendor kapan hal itu selesai.

### Aktifkan EFS

<Warning>
  Anda tidak dapat membatalkan sendiri beberapa pilihan penyiapan, seperti menautkan organisasi Anda yang lain, memilih **Customer use**, atau menerima ketentuan.
</Warning>

Untuk mengaktifkan EFS, ikuti langkah-langkah berikut:

1. Baca [apa yang berubah saat Anda mendapatkan akses](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#what-getting-access-changes).
2. Di [Verification Portal](https://portal.anthropic.com), buka **Enterprise Frontier Safeguards** di bawah **Program**. Klik tombol penyiapan yang ditampilkan, seperti **Finish setup**. Jawab bagaimana setiap organisasi digunakan, dengan definisi [penggunaan internal dan penggunaan oleh pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps) dari panduan penyiapan.
3. Konfirmasikan persyaratan program dan terima ketentuan.
4. Tanyakan kepada vendor cara menyiapkan bucket dan kunci Anda. Vendor menghubungkannya dan mengaktifkan EFS di produknya. Jangan menambahkan sumber daya cloud di Claude Console untuk permintaan ini.

Persetujuan yang sama mencakup permintaan yang Anda kirim sendiri ke Anthropic. Untuk menyiapkannya, lihat [Selesaikan penyiapan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply#accept-the-terms) di halaman utama pengajuan permohonan.
