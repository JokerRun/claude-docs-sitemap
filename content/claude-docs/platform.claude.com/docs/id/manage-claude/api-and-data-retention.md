---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/api-and-data-retention
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 5678b9ce78892aa8d97feb9cab89b7632b1b1484817a8224366e5b8abd514a61
---

---
title: API dan retensi data
url: https://platform.claude.com/docs/id/manage-claude/api-and-data-retention
description: Pelajari bagaimana API Anthropic dan fitur-fitur terkait menyimpan data, termasuk informasi tentang zero data retention (ZDR) dan akses API yang siap HIPAA.
---

Halaman ini mencakup Claude API (`api.anthropic.com`), Claude Platform on AWS, [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), dan [Claude di Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry), di mana Anthropic adalah pemroses data. Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, penyedia cloud adalah pemroses data; lihat dokumentasi retensi data dan kepatuhan platform tersebut untuk kontrol yang setara.

Anthropic kini menawarkan tiga pengaturan penanganan data untuk Claude API: [“legacy zero data retention” (retensi data nol lama), atau Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope), [kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness), dan [Enterprise Frontier Safeguards (EFS ZDR)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview). [Tabel kelayakan fitur](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility) mencantumkan fitur API mana yang dicakup oleh setiap pengaturan. Untuk kebijakan retensi standar Anthropic di luar pengaturan ini, lihat [kebijakan retensi data komersial](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data) dan [kebijakan retensi data konsumen](https://privacy.claude.com/en/articles/10023548-how-long-do-you-store-my-data).

<Warning>
  EFS ZDR dalam tahap beta. Selama EFS ZDR diluncurkan, jika Anda melihat referensi ke “ZDR” dalam Dokumentasi kami di luar panduan Enterprise Frontier Safeguards, referensi tersebut mengacu pada Legacy ZDR.
</Warning>

## Bagaimana Anthropic menangani retensi data

API dan fitur yang berbeda memiliki kebutuhan penyimpanan yang berbeda. Jika suatu fitur tidak memerlukan penyimpanan prompt atau respons pelanggan, fitur tersebut mungkin memenuhi syarat untuk ZDR. Jika suatu fitur memang harus menyimpan data, Anthropic merancangnya dengan jejak retensi sekecil mungkin berdasarkan komitmen berikut:

* Data yang disimpan tidak pernah digunakan untuk pelatihan model tanpa izin tegas dari Anda.
* Hanya data yang secara teknis diperlukan agar fitur berfungsi yang disimpan. Konten percakapan (prompt Anda dan output Claude) tidak disimpan secara default. Pengecualiannya adalah [Covered Models](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements), yang memerlukan retensi 30 hari kecuali organisasi Anda memenuhi syarat untuk menggunakannya dengan zero data retention.
* Data yang disimpan dihapus berdasarkan “time to live” (masa berlaku), atau TTL, sesingkat mungkin secara praktis, dan Anthropic berupaya memberikan kendali kepada pelanggan atas berapa lama data disimpan. Apa yang disimpan, dan durasi retensi jika TTL tertentu berlaku, didokumentasikan di halaman masing-masing fitur.

Beberapa model retensi berada di luar pengaturan Legacy ZDR dan HIPAA yang dijelaskan di halaman ini. Data yang dapat diakses melalui [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) mengikuti model retensinya sendiri:

* **[Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed):** Feed tersebut menyimpan data selama 6 tahun.
* **Konten obrolan, file, dan proyek dari claude.ai:** Konten ini mengikuti kebijakan retensi organisasi Anda, kecuali pengguna menghapusnya lebih awal. Kebijakan tersebut diatur di halaman [Data dan privasi](https://claude.ai/admin-settings/data-privacy-controls) di bawah **Pengaturan organisasi** di claude.ai.
* **[Transkrip sesi lokal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions):** Transkrip ini berasal dari sesi di mesin pengguna, dalam aplikasi seperti Cowork dan Claude Code. Transkrip ini disimpan selama 6 tahun secara default. Jika organisasi Anda menetapkan periode retensi percakapan kustom yang terbatas (pengaturan claude.ai yang sama), transkrip tersebut disimpan selama periode itu sebagai gantinya.
* **[Transkrip sesi jarak jauh](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-remote-sessions):** Transkrip dari Cowork di cloud dan Claude Tag tidak memiliki periode retensi default. Lihat [Retensi dan penghapusan](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retention-and-deletion).

Compliance API tidak merekam sesi lokal yang memberlakukan ZDR. Untuk organisasi yang mengaktifkan kesiapan HIPAA, Compliance API hanya merekam sesi lokal Cowork dan Claude Code serta menyimpan transkripnya selama 30 hari.

## Legacy zero data retention (Legacy ZDR)

Dalam pengaturan Legacy ZDR, Anthropic tidak menyimpan prompt atau respons pelanggan saat tidak aktif (at rest) setelah respons API dikembalikan, kecuali jika diperlukan untuk mematuhi hukum atau memerangi penyalahgunaan. Untuk mengetahui apa yang tetap disimpan Anthropic berdasarkan perjanjian ZDR, lihat [artikel zero data retention](https://privacy.claude.com/en/articles/8956058-i-have-a-zero-data-retention-agreement-with-anthropic-what-products-does-it-apply-to) Anthropic.

Pihak yang perlu dihubungi untuk ZDR bergantung pada platform Anda:

* **Claude API:** Hubungi [tim penjualan Anthropic](https://claude.com/contact-sales).
* **Claude Models on Google Cloud (Anthropic managed) dan Claude Platform on AWS:** Hubungi perwakilan akun Anthropic Anda.
* **Claude di Microsoft Foundry:** Lihat [Legacy ZDR di Claude di Microsoft Foundry](https://platform.claude.com/docs/id/manage-claude/microsoft-foundry-data-handling#legacy-zero-data-retention), yang juga menjelaskan di mana ZDR diaktifkan.

Di Claude API, Claude Platform on AWS, dan Claude Models on Google Cloud (Anthropic managed), ZDR diaktifkan untuk setiap organisasi. Tim akun Anthropic Anda harus mengaktifkannya untuk setiap organisasi baru. ZDR tidak otomatis berlaku untuk organisasi lain di bawah akun yang sama.

Organisasi dengan pengaturan ZDR tidak dapat memanggil Claude API secara langsung dari browser: API menolak permintaan lintas asal (CORS) mereka. Untuk memanggil API dari aplikasi web, kirim permintaan dari back end Anda sendiri. Lihat [Aplikasi berbasis browser](https://platform.claude.com/docs/id/manage-claude/authentication#browser-based-applications).

### Apa yang dicakup Legacy ZDR

* **Claude Messages API dan Token Counting API:** Legacy ZDR berlaku untuk endpoint ini bagi fitur yang memenuhi syarat yang tercantum dalam [tabel kelayakan fitur](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility). Fitur yang menggunakan `/v1/messages` tetapi ditandai “Tidak” dalam tabel (seperti eksekusi kode) tidak tercakup.
* **Claude Code dengan kunci API:** Legacy ZDR berlaku ketika Claude Code digunakan dengan kunci API dari organisasi Komersial (organisasi di bawah Ketentuan Layanan Komersial Anthropic, berbeda dari akun Claude konsumen). Jika pencatatan metrik diaktifkan di Claude Code, data produktivitas seperti statistik penggunaan dikecualikan dari Legacy ZDR dan dapat disimpan. Claude Code di Claude Enterprise tidak tercakup oleh pengaturan ini dan memiliki penawaran ZDR tersendiri; lihat [Apa yang tidak dicakup Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#what-zdr-does-not-cover).
* **Claude Platform on AWS:** [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws) mengikuti kebijakan retensi data yang sama dengan Claude API pihak pertama. ZDR tersedia berdasarkan permintaan.
* **Claude Models on Google Cloud (Anthropic managed):** [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed) mengikuti kebijakan retensi data yang sama dengan Claude API pihak pertama. ZDR tersedia berdasarkan permintaan.
* **Claude di Microsoft Foundry:** Legacy ZDR tersedia di [Claude di Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry) bagi pelanggan yang memenuhi syarat, berdasarkan permintaan dan dengan persetujuan Anthropic. Untuk detailnya, lihat [Legacy ZDR di Claude di Microsoft Foundry](https://platform.claude.com/docs/id/manage-claude/microsoft-foundry-data-handling#legacy-zero-data-retention).

### Apa yang tidak dicakup Legacy ZDR

* **Claude Console:** Setiap penggunaan di Claude Console, termasuk playground.
* **Claude Managed Agents:** Claude Managed Agents adalah sumber daya stateful; transkrip sesi tetap tersimpan hingga Anda menghapusnya. Pengecualiannya adalah Claude Managed Agents yang di-host sendiri, di mana Anda menyimpan transkrip sendiri, seperti yang dijelaskan dalam [Berapa lama data disimpan](https://platform.claude.com/docs/id/managed-agents/self-hosted-data-and-access#how-long-data-is-kept).
* **Produk konsumen Claude:** Paket Claude Free, Pro, Max, dan Ultra, termasuk ketika pelanggan pada paket tersebut menggunakan aplikasi web, desktop, atau seluler Claude atau Claude Code.
* **Antarmuka produk Claude Teams dan Claude Enterprise:** Antarmuka ini tidak memenuhi syarat ZDR. Satu-satunya pengecualian adalah Claude Code di Claude Enterprise, yang memiliki penawaran ZDR tersendiri, terpisah dari pengaturan Legacy ZDR yang dijelaskan di halaman ini. Penawaran tersebut hanya tersedia untuk akun yang memenuhi syarat di Claude Enterprise dan memerlukan pengaktifan terpisah oleh Anthropic. Lihat [dokumentasi ZDR Claude Code](https://code.claude.com/docs/en/zero-data-retention), yang hanya berlaku untuk organisasi Claude Enterprise.
* **Claude for Excel:** Saat ini tidak memenuhi syarat ZDR.
* **Covered Models:** Model-model ini memerlukan retensi data 30 hari kecuali organisasi Anda memenuhi syarat untuk menggunakannya dengan zero data retention. Untuk daftar model dan aturan Legacy ZDR untuk masing-masing, lihat [Persyaratan retensi data khusus model](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
* **Integrasi pihak ketiga:** Data yang diproses oleh situs web, alat, atau integrasi pihak ketiga lainnya tidak tercakup, meskipun beberapa mungkin memiliki penawaran serupa. Tinjau praktik penanganan data dari setiap layanan.
* **Konten yang ditandai dan penahanan hukum:** Lihat [Retensi terlepas dari pengaturan](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#retention-regardless-of-arrangement).

<Note>
  Untuk informasi terbaru tentang produk dan fitur mana yang memenuhi syarat ZDR, lihat ketentuan kontrak Anda atau hubungi perwakilan akun Anthropic Anda.
</Note>

## Kesiapan HIPAA

Claude API mendukung integrasi yang siap HIPAA untuk organisasi yang menangani “protected health information” (informasi kesehatan yang dilindungi), atau PHI. Dengan BAA yang telah ditandatangani dan organisasi yang mengaktifkan HIPAA, Anda dapat menggunakan fitur API yang didukung untuk memproses PHI sambil mendukung kepatuhan HIPAA organisasi Anda. Organisasi yang memenuhi syarat dapat meninjau dan menandatangani BAA serta mengaktifkan kesiapan HIPAA langsung dari Claude Console. Kesiapan HIPAA menerapkan serangkaian perlindungan privasi dan keamanan yang lebih luas daripada ZDR (enkripsi, kontrol akses, dan pencatatan audit yang melindungi PHI sepanjang siklus hidupnya) alih-alih mewajibkan penghapusan segera. Jika organisasi Anda menangani PHI, kesiapan HIPAA adalah pengaturan yang harus digunakan; Anda tidak memerlukan ZDR juga. Lihat [tabel kelayakan fitur](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility) untuk fitur mana yang dicakup oleh setiap pengaturan.

<Note>
  Halaman ini membahas kesiapan HIPAA untuk Claude API. Untuk Panduan Implementasi HIPAA lengkap yang mencakup Claude Enterprise dan persyaratan konfigurasi, lihat [Anthropic Trust Center](https://trust.anthropic.com/resources).
</Note>

### Apa yang dicakup kesiapan HIPAA

* **Claude API:** Kesiapan HIPAA berlaku untuk Claude API (`api.anthropic.com`) bagi fitur yang memenuhi syarat yang tercantum dalam [tabel kelayakan fitur](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility).
* **Claude Platform on AWS:** Kesiapan HIPAA berlaku untuk [fitur yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility) yang didukung oleh Claude Platform on AWS. Untuk persyaratan dan penyiapan, lihat [Kesiapan HIPAA di Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#hipaa-readiness).
* **Claude Models on Google Cloud (Anthropic managed):** Kesiapan HIPAA berlaku untuk [fitur yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility) yang didukung oleh Claude Models on Google Cloud (Anthropic managed). Untuk persyaratan dan penyiapan, lihat [Kesiapan HIPAA di Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#hipaa-readiness).
* **Claude di Microsoft Foundry:** [Claude di Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry) adalah layanan yang memenuhi syarat di kedua [opsi hosting](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#hosting-options) ketika Anda memenuhi persyaratan kesiapan HIPAA untuk Microsoft Foundry. Untuk persyaratan tersebut, pihak yang perlu dihubungi, dan tempat menemukan fitur yang tercakup, lihat [Kesiapan HIPAA di Claude di Microsoft Foundry](https://platform.claude.com/docs/id/manage-claude/microsoft-foundry-data-handling#hipaa-readiness).

### Apa yang tidak dicakup kesiapan HIPAA

* **Produk konsumen Claude:** Paket Claude Free, Pro, Max, dan Ultra.

* **Claude Console:** Penggunaan melalui antarmuka Claude Console (mengaktifkan kesiapan HIPAA dari pengaturan Console didukung; memproses PHI melalui Console tidak tercakup).

* **Platform yang dioperasikan mitra:** Claude Models on Google Cloud (Google managed) dan Amazon Bedrock. Lihat dokumentasi kepatuhan platform tersebut.

* **Integrasi pihak ketiga:** Data yang diproses oleh alat atau layanan eksternal yang terhubung ke aplikasi Anda.

* **Claude Code:** Claude Code tidak tercakup dalam kesiapan HIPAA.

* **[Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) (EFS):**

  EFS bukan merupakan [layanan yang memenuhi syarat HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness) dan tidak tercakup dalam Business Associate Agreement (BAA) Anda. Jangan mengirimkan informasi kesehatan yang dilindungi (PHI) ke workspace yang menggunakan EFS.

* **Fitur beta:** Fitur dalam tahap beta umumnya tidak tercakup dalam BAA kecuali secara eksplisit dicantumkan sebagai memenuhi syarat dalam [tabel kelayakan fitur](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility).

* **Konten yang ditandai dan penahanan hukum:** Lihat [Retensi terlepas dari pengaturan](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#retention-regardless-of-arrangement).

### Panduan penanganan PHI

Informasi kesehatan yang dilindungi (PHI) mencakup setiap informasi kesehatan yang dapat mengidentifikasi individu. Dalam konteks Claude API, PHI biasanya muncul dalam konten pesan (prompt dan respons Claude), file lampiran (gambar, PDF), serta nama file atau metadata yang terkait dengan konten pesan. Kolom-kolom berikut tidak diharapkan berisi PHI berdasarkan BAA: nama workspace, informasi pengguna (nama, email, nomor telepon), data penagihan, dan tiket dukungan.

Saat menggunakan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) atau alat dengan `strict: true`, API mengompilasi skema JSON menjadi grammar yang di-cache secara terpisah dari konten pesan. Skema yang di-cache ini tidak menerima perlindungan PHI yang sama dengan prompt dan respons. **Jangan sertakan PHI dalam definisi skema JSON.** Pembatasan ini berlaku untuk nama properti skema, nilai `enum`, nilai `const`, dan ekspresi reguler `pattern`. Informasi spesifik pasien sebaiknya hanya muncul dalam konten pesan, tempat informasi tersebut dilindungi oleh perlindungan HIPAA.

### Penanganan error HIPAA

BAA yang telah Anda tandatangani adalah sumber kebenaran resmi untuk fitur mana yang tercakup. API juga memberlakukan pembatasan ini secara otomatis. Ketika organisasi yang mengaktifkan HIPAA mengirim permintaan yang menyertakan fitur yang tidak memenuhi syarat, API mengembalikan error `400` untuk mencegah penggunaan fitur yang tidak tercakup oleh BAA Anda secara tidak sengaja:

```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "The requested features are not available for HIPAA-regulated organizations without Zero Data Retention: code_execution."
  }
}
```

Pesan error mencantumkan fitur tidak memenuhi syarat yang terdeteksi dalam permintaan; hapus fitur tersebut dan coba lagi. Frasa “without Zero Data Retention” adalah kata-kata API itu sendiri dan tidak mengubah penyelesaiannya. Alat sisi klien yang kolom Detailnya dalam [tabel kelayakan fitur](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility) menyatakan tidak diblokir akan diterima tetapi tetap berada di luar kesiapan HIPAA.

### Memulai dengan kesiapan HIPAA

Ada dua cara untuk menyiapkan akses API yang siap HIPAA. Organisasi yang memenuhi syarat dapat mengaktifkannya langsung di Claude Console dengan BAA standar Anthropic; organisasi yang memerlukan BAA hasil negosiasi sebaiknya bekerja sama dengan tim akun mereka.

Organisasi tidak dapat mengaktifkan kesiapan HIPAA melalui cara mana pun jika Anthropic memiliki [catatan bahwa organisasi tersebut tidak memproses PHI](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#phi). Anthropic menambahkan catatan tersebut ketika perusahaan Anda memberikan konfirmasi itu untuk mendapatkan EFS bagi organisasi tersebut.

#### Aktifkan di Console (BAA standar)

Konfigurasi HIPAA mandiri tidak tersedia untuk organisasi dengan pengaturan ZDR. Untuk cara BAA berlaku bagi organisasi dengan ZDR, lihat [Panduan Implementasi HIPAA](https://trust.anthropic.com/resources).

Untuk persyaratan tambahan di platform cloud, lihat [Kesiapan HIPAA di Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#hipaa-readiness) atau [Kesiapan HIPAA di Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#hipaa-readiness).

<Steps>
  <Step title="Buka pengaturan HIPAA organisasi Anda">
    Di Claude Console, buka halaman [Privasi data](https://platform.claude.com/data-controls/privacy) (`platform.claude.com/data-controls/privacy`). Admin organisasi dengan izin pengelolaan HIPAA akan melihat kartu **Kepatuhan HIPAA** di sana. Jika alamat tersebut justru membuka halaman lain, kartu tersebut ada di halaman itu. Jika halaman tersebut memiliki menu dropdown di bagian atas dan Anda tidak melihat kartu tersebut, pilih **Organisasi** dari menu itu. Jika organisasi Anda memenuhi syarat tetapi Anda tidak dapat membuka halaman tersebut atau menemukan opsinya, minta admin organisasi untuk menyelesaikan langkah-langkah ini.
  </Step>

  <Step title="Tinjau dan tandatangani BAA">
    <Warning>
      Setelah Anda mengaktifkan kesiapan HIPAA untuk organisasi Anda, konfigurasi tersebut bersifat permanen. Administrator tidak dapat menonaktifkannya.
    </Warning>

    Unduh Business Associate Agreement dan Panduan Implementasi HIPAA, lalu terima perjanjian tersebut sebagai perwakilan hukum resmi organisasi Anda. Setiap langkah menjadi tersedia setelah Anda mengunduh dokumen sebelumnya, dan pengaktifan Anda terikat pada versi BAA persis yang Anda unduh.
  </Step>

  <Step title="Tunggu hingga kesiapan HIPAA berlaku">
    Kontrol kesiapan HIPAA dapat memerlukan waktu hingga satu jam untuk berlaku setelah Anda menerima perjanjian. API secara otomatis memberlakukan pembatasan fitur, dengan mengembalikan error untuk permintaan yang menggunakan fitur yang tidak memenuhi syarat. Lihat [Penanganan error HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-error-handling) untuk error tersebut dan pengecualian alat sisi klien.
  </Step>
</Steps>

#### Dapatkan bantuan pengaktifan di Console

Jika Anda adalah admin organisasi, apa yang perlu dilakukan bergantung pada kartu **Kepatuhan HIPAA**:

* Jika tombol **Aktifkan** dinonaktifkan, hubungi [dukungan Anthropic](https://support.claude.com) atau tim akun Anda.
* Jika perusahaan Anda telah mengonfirmasi bahwa organisasi tersebut tidak memproses PHI, Claude Console menyembunyikan kartu tersebut. Gunakan organisasi terpisah untuk beban kerja yang memproses PHI.
* Jika Anda tidak dapat melihat kartu tersebut karena alasan lain, hubungi [tim penjualan Anthropic](https://claude.com/contact-sales). Anthropic menandatangani BAA dan mengaktifkan kesiapan HIPAA untuk organisasi Anda.

#### Hubungi tim penjualan (BAA kustom)

Jika organisasi Anda memerlukan BAA hasil negosiasi atau kustom, hubungi [tim penjualan Anthropic](https://claude.com/contact-sales). Anthropic menandatangani BAA dan mengaktifkan kesiapan HIPAA untuk organisasi Anda.

#### Bangun dengan fitur yang memenuhi syarat

Jalur mana pun yang Anda gunakan, pastikan fitur mana yang didukung dalam [tabel kelayakan fitur](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility) dan tinjau [panduan penanganan PHI](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#phi-handling-guidelines) untuk fitur yang membatasi di mana PHI dapat muncul. Untuk persyaratan konfigurasi dan kepatuhan yang mendetail, lihat [Panduan Implementasi HIPAA](https://trust.anthropic.com/resources).

<Warning>
  Kesiapan HIPAA diberlakukan di tingkat organisasi. Jika Anda memerlukan akses API yang siap HIPAA sekaligus akses API untuk keperluan umum, gunakan organisasi terpisah untuk masing-masing.
</Warning>

## Persyaratan retensi data khusus model

Covered Models memerlukan retensi data 30 hari kecuali organisasi Anda memenuhi syarat untuk menggunakannya dengan zero data retention. Lihat [artikel dukungan Covered Models](https://support.claude.com/en/articles/15425695). Model-model berikut ditetapkan sebagai Covered Models:

* Claude Fable 5.2, Claude Fable 5.1, dan Claude Fable 5
* Claude Mythos 5.2, Claude Mythos 5.1, dan Claude Mythos 5
* Claude Opus 5.6

Anda dapat menggunakan Covered Model dengan cara-cara berikut:

* **Dengan retensi 30 hari:** Jika organisasi Anda memiliki pengaturan Legacy ZDR, [aktifkan retensi untuk workspace](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#enable-30-day-retention-for-a-workspace).

* **Di bawah EFS ZDR:** Siapkan [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) jika organisasi Anda memenuhi syarat untuk itu. Jangan kirim informasi kesehatan yang dilindungi (PHI) ke workspace yang menggunakan EFS.

* **Di bawah Legacy ZDR:** Aturannya bergantung pada model:

  * Model Claude Fable dan Claude Mythos yang tercantum tidak tersedia kecuali diizinkan secara tegas oleh Anthropic.
  * Untuk Claude Opus 5.6, [periksa apakah organisasi Anda memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#legacy-zdr-eligibility).

Organisasi Claude API dengan retensi data standar sudah memenuhi persyaratan 30 hari.

Di Claude API, jika konfigurasi retensi data Anda tidak memenuhi persyaratan suatu Covered Model, permintaan ke model tersebut akan mengembalikan 400 `invalid_request_error`:

```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "In order to access this model, your organization or workspace must have data retention enabled."
  }
}
```

Untuk model Claude Mythos, error-nya adalah 404 `not_found_error`. Error 404 juga dapat berarti bahwa Anda tidak memiliki akses ke model tersebut, jadi minta tim akun Anda untuk mengonfirmasi akses Anda sebelum Anda mengaktifkan retensi.

Persyaratan retensi data 30 hari berlaku di mana pun Covered Models ditawarkan. Di Claude API (termasuk Claude Platform on AWS), Anthropic menangani data yang disimpan. Di Amazon Bedrock dan Google Cloud’s Agent Platform, data yang disimpan tetap berada di dalam lingkungan penyedia cloud Anda; tinjau dokumentasi setiap platform untuk langkah-langkah pengaktifan.

Organisasi yang sudah memiliki Legacy ZDR dapat [mengajukan permohonan pengecualian retensi data](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply) untuk menggunakan Covered Models yang didukung di bawah pengaturan tersebut untuk penggunaan internal. Permohonan ini mencakup Claude API, Claude Platform on AWS, dan Claude Models on Google Cloud (Anthropic managed).

### Aktifkan retensi 30 hari untuk workspace

Organisasi dengan pengaturan Legacy ZDR dapat menggunakan [Covered Models](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) di workspace dengan mengaktifkan retensi 30 hari untuk workspace tersebut. Pengaturan ini mencakup permintaan workspace tersebut ke setiap model, bukan hanya ke Covered Models. Workspace lain dalam organisasi tetap menggunakan Legacy ZDR.

Di beberapa organisasi, seperti yang disetujui untuk Enterprise Frontier Safeguards, opsi **Retensi data standar** dalam langkah-langkah ini bernama **Anthropic managed**.

<Steps>
  <Step title="Buka pengaturan retensi data workspace">
    Di Claude Console, buka halaman [Retensi data](https://platform.claude.com/data-controls/retention) (`platform.claude.com/data-controls/retention`) dan pilih workspace dari menu dropdown di bagian atas halaman.

    Di workspace default, retensi 30 hari juga dapat mencakup [permintaan dari orang-orang yang tidak memilih workspace](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#retention-in-the-default-workspace).
  </Step>

  <Step title="Aktifkan retensi data 30 hari">
    <Warning>
      Jika [Business Associate Agreement (BAA)](https://support.claude.com/en/articles/15455031) Anda mencakup “protected health information” (informasi kesehatan yang dilindungi), atau PHI, hanya saat Anda menggunakan ZDR, jangan kirim PHI melalui workspace dengan retensi 30 hari.
    </Warning>

    Pilih **Retensi data standar** (retensi 30 hari) lalu klik **Simpan**. Kotak dialog konfirmasi kemudian meminta Anda untuk meninjau dan menerima ketentuan yang berlaku untuk retensi data bagi workspace tersebut. Retensi data aktif untuk workspace hanya setelah Anda menerima ketentuan tersebut.

    Untuk menggunakan PHI dengan model yang memerlukan retensi 30 hari, hubungi [dukungan Anthropic](https://support.claude.com) atau tim akun Anda mengenai [organisasi terpisah yang siap HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness). Jangan kirim PHI hingga mereka mengonfirmasi bahwa organisasi tersebut sudah siap.
  </Step>

  <Step title="Verifikasi">
    Muat ulang halaman dan pastikan bahwa workspace tersebut memiliki **Retensi data standar** yang dipilih. Permintaan ke Covered Models dari workspace ini kemudian berhasil.
  </Step>
</Steps>

#### Retensi di workspace default

Beberapa aplikasi memungkinkan orang masuk dengan akun Claude Console tanpa memilih workspace. Permintaan mereka kemudian dialihkan ke [workspace default](https://platform.claude.com/docs/id/manage-claude/workspaces#how-workspaces-work). Jika Anda mengaktifkan retensi 30 hari di sana, retensi tersebut juga mencakup permintaan-permintaan itu. Agar permintaan tersebut tidak disimpan, aktifkan retensi 30 hari untuk workspace lain sebagai gantinya.

Jika Claude Console menyatakan bahwa retensi workspace default dikelola di tingkat organisasi, gunakan workspace lain.

### Gunakan Claude Opus 5.6 di bawah Legacy ZDR

Tidak setiap organisasi dengan pengaturan Legacy ZDR memenuhi syarat untuk menggunakan Claude Opus 5.6 di bawah pengaturan tersebut. Bagian ini tidak berlaku untuk [permintaan yang menggunakan EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview).

Ikuti kasus pertama yang sesuai dengan kondisi Anda:

* **Anda menjalankan platform yang menawarkan Claude kepada pelanggan Anda sendiri:** Minta tim akun Anda untuk mengonfirmasi kelayakan Anda. Anda juga harus menerima ketentuan Platform Zero Data Retention, kecuali ketentuan yang Anda tandatangani sebelumnya sudah mencakup model tersebut. Lihat [Periksa pelanggan akhir mana yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility). Jika tim akun Anda mengonfirmasi bahwa Anda hanya memiliki [penawaran non-promptable](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings), Anda tidak memerlukan ketentuan Platform Zero Data Retention untuk penawaran tersebut.
* **Anda menggunakan Claude melalui penyedia cloud:** Tanyakan kepada tim akun Anda apakah Anda dapat menggunakan model tersebut di sana dengan zero data retention. Kecuali Anthropic telah mengonfirmasi bahwa Anda memenuhi syarat, gunakan model tersebut dengan retensi 30 hari. Di Amazon Bedrock, [AWS juga dapat mengonfirmasi kelayakan Anda](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#data-retention). Jika tim akun Anthropic Anda mengonfirmasi bahwa Anda memenuhi syarat, Anda tidak perlu menandatangani ketentuan tambahan dengan Anthropic untuk penggunaan internal Anda sendiri atau untuk [penawaran non-promptable](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings). Untuk penawaran promptable, Anda harus terlebih dahulu menerima ketentuan Platform Zero Data Retention, kecuali ketentuan yang sudah Anda tandatangani mencakup model tersebut.
* **Anda memiliki tim akun Anthropic:** Minta mereka untuk mengonfirmasi kelayakan Anda. Anda dapat menggunakan model tersebut di bawah Legacy ZDR untuk penggunaan internal Anda sendiri dan untuk [penawaran non-promptable](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings) setelah mereka mengonfirmasi bahwa Anda memenuhi syarat. Anda tidak perlu menandatangani ketentuan tambahan untuk penggunaan ini. Untuk penawaran promptable, Anda harus terlebih dahulu menerima ketentuan Platform Zero Data Retention, kecuali ketentuan yang sudah Anda tandatangani mencakup model tersebut.
* **Anda tidak memiliki tim akun:** Kecuali Anda sudah memenuhi syarat untuk Enterprise Frontier Safeguards, [ajukan permohonan di Verification Portal](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply). Tidak setiap pemohon disetujui. Jika Anda perlu mengajukan permohonan, pengaturan Anda saat ini mencakup model tersebut hanya setelah Anthropic menyetujui permohonan Anda.

Kelayakan Anda mungkin tidak mencakup permintaan yang Anda buat di bawah Cyber Verification Program. Lihat [aturan program untuk Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#legacy-zdr).

## Kelayakan fitur

Tabel berikut mencantumkan fitur Claude API mana yang memenuhi syarat untuk pengaturan Legacy ZDR, [Enterprise Frontier Safeguards ZDR (EFS ZDR)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview), dan kesiapan HIPAA. Tabel-tabel ini membagi fitur dengan cara yang sama seperti [Ikhtisar fitur](https://platform.claude.com/docs/id/build-with-claude/overview).

Setiap kolom kelayakan menggunakan tiga nilai:

* **Ya:** Fitur sepenuhnya memenuhi syarat dalam pengaturan tersebut. Untuk Legacy ZDR, “Ya” berlaku untuk [Covered Model](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) hanya jika organisasi Anda memenuhi syarat untuk menggunakan model tersebut di bawah Legacy ZDR.

* **Ya (bersyarat):** Prompt Anda dan output Claude tidak disimpan, tetapi artefak teknis terbatas (disebutkan di kolom Detail) disimpan sebentar agar fitur dapat berfungsi. Lihat [Bagaimana Anthropic menangani retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#how-anthropic-approaches-data-retention) untuk komitmen yang mengatur fitur-fitur ini.

* **Tidak:** Fitur tidak memenuhi syarat. Aturan berikut berlaku, kecuali kolom Detail menyatakan sebaliknya:

  * Dalam kesiapan HIPAA, API memblokir permintaan yang menyertakan fitur tersebut dan mengembalikan error `400`.
  * Dalam Legacy ZDR dan EFS ZDR, jangan mengandalkan API untuk memblokir fitur tersebut. Setiap data yang ditangani fitur tersebut berada di luar pengaturan Anda dan mengikuti kebijakan retensi yang didokumentasikan untuk fitur itu.

Tabel-tabel ini mencakup EFS ZDR hanya di `api.anthropic.com`. Di bawah EFS ZDR, “tidak disimpan” berarti tidak disimpan oleh Anthropic: [Sealed Safety Data](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-owned-storage#what-is-stored) dikirim ke penyimpanan Anda sendiri. EFS ZDR berlaku setelah penyiapan Anda mulai berlaku. Lihat [Berapa lama perubahan berlaku](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq#how-long-changes-take).

Kelayakan ZDR tidak sama dengan cakupan berdasarkan BAA Anda. Misalnya, alat web fetch ditandai “Ya” untuk ZDR dan “Tidak” untuk HIPAA, dan [Panduan Implementasi HIPAA](https://trust.anthropic.com/resources) menandainya sebagai tidak tercakup. Pengaturan ZDR tidak memblokir fitur semacam itu, sehingga permintaan yang berhasil bukanlah bukti cakupan. Sebelum Anda mengirim PHI melalui suatu fitur, periksa panduan tersebut, bukan hanya tabel-tabel ini, untuk mengetahui apa yang dicakup oleh BAA Anda.

### Fitur platform

Bagian ini mencantumkan fitur yang terkait dengan [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) maupun [Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview). Beberapa hanya tersedia di salah satunya. Tabel ini memberikan kelayakan setiap fitur di Messages API. Di Claude Managed Agents, tidak ada fitur yang memenuhi syarat untuk Legacy ZDR atau kesiapan HIPAA, kecuali Managed Agents yang di-host sendiri di bawah Legacy ZDR. Lihat baris Claude Managed Agents di bawah [Fitur Managed Agents](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#managed-agents-features).

| Fitur | Endpoint | Layak ZDR (Legacy dan EFS) | Layak HIPAA | Detail |
| :---- | :---- | :---- | :---- | :---- |
| [Alat advisor](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool) | `/v1/messages` dengan alat `advisor` | Ya | Tidak | Output model advisor dikembalikan dalam respons API; tidak ada yang disimpan di sisi server setelah respons. |
| [Agent Skills](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview) | `/v1/skills`, `/v1/messages` dengan `skills` | Tidak | Tidak | Data skill disimpan sesuai kebijakan standar. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview#data-retention) |
| [Pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing) | `/v1/messages/batches` | Tidak | Tidak | Retensi 29 hari; penyimpanan asinkron diperlukan. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/build-with-claude/batch-processing#data-retention) Dengan EFS ZDR atau saat Anthropic Human Review nonaktif, Batch API menolak batch baru. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review) |
| [Alat penggunaan browser](https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-tool) | `/v1/messages` dengan toolset `browser` | Ya | Tidak | Alat sisi klien. Anthropic tidak menjalankan tindakan browser atau menyimpan konten halaman di luar penanganan API standar. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-tool#data-retention) Tidak tercakup dalam kesiapan HIPAA; permintaan yang menyertakan alat penggunaan browser tidak diblokir. |
| [Kutipan](https://platform.claude.com/docs/id/build-with-claude/citations) | `/v1/messages` | Ya | Ya |  |
| [Alat penggunaan komputer](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool) | `/v1/messages` dengan toolset atau alat `computer` | Ya | Ya | Alat sisi klien tempat screenshot dan file diambil dan disimpan di environment Anda, bukan oleh Anthropic. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool#data-retention) |
| [Residensi data](https://platform.claude.com/docs/id/manage-claude/data-residency) | `/v1/messages` dengan `inference_geo` | Ya | Ya |  |
| [Effort](https://platform.claude.com/docs/id/build-with-claude/effort) | `/v1/messages` dengan `effort` | Ya | Ya |  |
| [Mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) | `/v1/messages` dengan `speed: "fast"` | Ya | Ya | Endpoint Messages API yang sama dengan inferensi lebih cepat. ZDR berlaku terlepas dari pengaturan kecepatan. |
| [Files API](https://platform.claude.com/docs/id/build-with-claude/files) | `/v1/files` | Tidak | Tidak | File disimpan hingga dihapus secara eksplisit atau mencapai masa kedaluwarsa yang dikonfigurasi. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/build-with-claude/files#data-retention) |
| [Konektor MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector) | `/v1/messages` dengan `mcp_servers` | Tidak | Tidak | Data disimpan sesuai kebijakan standar. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector#data-retention) |
| [Tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-platform/overview) | `/v1/tunnels` | Tidak | Tidak | Pratinjau riset. Bagian Model keamanan di halaman Tunnel MCP di Claude Platform menjelaskan batas aliran data dan detail subprosesor. |
| [Pesan sistem di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages) | `/v1/messages` dengan pesan `role: "system"` | Ya | Ya | Kapabilitas bentuk permintaan dari Messages API; pesan sistem di tengah percakapan mengalir melalui jalur inferensi standar dan tidak ada yang disimpan di sisi server setelah respons. |
| [Dukungan PDF](https://platform.claude.com/docs/id/build-with-claude/pdf-support) | `/v1/messages` | Ya | Ya | Kelayakan HIPAA berlaku untuk PDF yang dikirim secara inline melalui Messages API, bukan melalui Files API. |
| [Pemanggilan alat secara programatik](https://platform.claude.com/docs/id/agents-and-tools/tool-use/programmatic-tool-calling) | `/v1/messages` dengan alat `code_execution` | Tidak | Tidak | Dibangun di atas kontainer eksekusi kode; data disimpan hingga 30 hari. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/agents-and-tools/tool-use/programmatic-tool-calling#data-retention) |
| [Caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) | `/v1/messages` | Ya | Ya | Prompt Anda dan output Claude tidak disimpan. Representasi cache KV dan hash kriptografis disimpan di memori selama TTL cache dan segera dihapus setelah kedaluwarsa. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#data-retention) |
| ↳ [Diagnostik cache](https://platform.claude.com/docs/id/build-with-claude/cache-diagnostics) | `/v1/messages` dengan `diagnostics` | Ya (bersyarat) | Tidak | Prompt Anda dan output Claude tidak disimpan. Fingerprint berupa hash kriptografis dan estimasi jumlah token disimpan sebentar untuk memungkinkan perbandingan dengan permintaan berikutnya. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/build-with-claude/cache-diagnostics#data-retention) |
| [Hasil pencarian](https://platform.claude.com/docs/id/build-with-claude/search-results) | `/v1/messages` dengan sumber `search_results` | Ya | Ya |  |
| [Output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) | `/v1/messages` | Ya (bersyarat) | Ya | Prompt Anda dan output Claude tidak disimpan. Hanya JSON schema yang di-cache, hingga 24 jam sejak terakhir digunakan. Ini juga mencakup penggunaan alat ketat (`strict: true` pada alat), yang menggunakan pipeline grammar yang sama. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/build-with-claude/structured-outputs#data-retention) Dengan EFS ZDR, kunci yang dikelola pelanggan menonaktifkan output terstruktur pada model Claude Fable dan Claude Mythos. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-platform#turned-off-or-changed) PHI tidak boleh disertakan dalam definisi JSON schema; lihat panduan penanganan PHI. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#phi-handling-guidelines) |
| [Pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking) | `/v1/messages` dengan `thinking` | Ya | Ya | Judul pemikiran tidak memiliki kelayakan HIPAA. Permintaan dari organisasi yang mengaktifkan HIPAA yang mengirim header beta `thinking-display-titles-2026-12-01` akan menghasilkan error 400. |
| ↳ [Pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive) | `/v1/messages` | Ya | Ya |  |
| ↳ [Thinking titles](https://platform.claude.com/docs/id/build-with-claude/thinking/titles) | `/v1/messages` with `display: "titles"` | Ya | Tidak | A request from a HIPAA-enabled organization that sends the beta header returns a 400 error. |
| [Compaction ambang batas](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold) | `/v1/messages` dengan `context_management` | Ya | Tidak | Hasil compaction sisi server dikembalikan dan dikirim bolak-balik secara stateless melalui respons API. |
| [Penghitungan token](https://platform.claude.com/docs/id/build-with-claude/token-counting) | `/v1/messages/count_tokens` | Ya | Ya | Hitung token sebelum mengirim permintaan. |
| [Alat pencarian alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-search-tool) | `/v1/messages` dengan alat `tool_search` | Ya | Tidak | Alat sisi server yang dijalankan oleh Anthropic; definisi alat dalam permintaan dicari di memori per panggilan dan tidak ada yang disimpan setelah respons. |
| [Alat web fetch](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-fetch-tool) | `/v1/messages` dengan alat `web_fetch` | Ya | Tidak | `web_fetch_20260209` dan versi yang lebih baru secara default tidak memiliki kelayakan Legacy ZDR atau EFS ZDR karena menggunakan pemfilteran dinamis. Untuk menonaktifkan pemfilteran dinamis, atur `"allowed_callers": ["direct"]` pada alat. Konten web yang diambil dikembalikan dalam respons API. Penerbit situs web mungkin menyimpan data permintaan (seperti URL yang diambil dan metadata permintaan) sesuai kebijakan mereka sendiri. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/agents-and-tools/tool-use/server-tools#zdr-and-allowed-callers) |
| ↳ [Pemfilteran dinamis](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-fetch-tool#dynamic-filtering) | `/v1/messages` dengan `web_fetch_20260209` atau yang lebih baru | Tidak | Tidak | Bergantung pada eksekusi kode. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool#data-retention) |
| [Alat pencarian web](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-search-tool) | `/v1/messages` dengan alat `web_search` | Ya | Ya | `web_search_20260209` dan versi yang lebih baru secara default tidak memiliki kelayakan Legacy ZDR, EFS ZDR, atau kesiapan HIPAA karena menggunakan pemfilteran dinamis. Untuk menonaktifkan pemfilteran dinamis, atur `"allowed_callers": ["direct"]` pada alat. Hasil pencarian web real-time dikembalikan dalam respons API. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/agents-and-tools/tool-use/server-tools#zdr-and-allowed-callers) |
| ↳ [Pemfilteran dinamis](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-search-tool#dynamic-filtering) | `/v1/messages` dengan `web_search_20260209` atau yang lebih baru | Tidak | Tidak | Bergantung pada eksekusi kode. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool#data-retention) |

### Fitur Messages API

| Fitur | Endpoint | Layak ZDR (Legacy dan EFS) | Layak HIPAA | Detail |
| :---- | :---- | :---- | :---- | :---- |
| [Alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools) | `/v1/messages` dengan alat wait atau hasil alat `status: "running"` | Ya | Tidak | Tanpa thread pesan, alat asinkron tidak menambahkan penyimpanan sendiri. Pada thread pesan, yang tidak memiliki kelayakan ZDR, retensi thread itu sendiri berlaku untuk seluruh percakapan, termasuk panggilan yang sedang berjalan. |
| [Alat bash](https://platform.claude.com/docs/id/agents-and-tools/tool-use/bash-tool) | `/v1/messages` dengan alat `bash` | Ya | Ya | Alat sisi klien yang dijalankan di environment Anda. |
| [Alat eksekusi kode](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool) | `/v1/messages` dengan alat `code_execution` | Tidak | Tidak | Data kontainer disimpan hingga 30 hari. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool#data-retention) |
| [Pengeditan konteks](https://platform.claude.com/docs/id/build-with-claude/context-editing) | `/v1/messages` dengan `context_management` | Ya | Tidak | Edit konteks (penghapusan penggunaan alat dan penghapusan pemikiran) diterapkan secara real time. |
| [Streaming alat fine-grained](https://platform.claude.com/docs/id/agents-and-tools/tool-use/fine-grained-tool-streaming) | `/v1/messages` | Ya | Ya |  |
| [Alat memori](https://platform.claude.com/docs/id/agents-and-tools/tool-use/memory-tool) | `/v1/messages` dengan alat `memory` | Ya | Ya | Penyimpanan memori sisi klien tempat Anda mengontrol retensi data. |
| [Thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads) | `/v1/messages` dengan `thread` | Tidak | Tidak | Isi thread (percakapan, prompt sistem, dan alat) disimpan di memori, dienkripsi dengan kunci yang dikelola server, tidak pernah ditulis ke penyimpanan permanen, dan dihapus paling lambat 1 jam setelah thread terakhir digunakan. Menggunakan fitur ini tidak memengaruhi penggunaan Anda atas fitur lain yang memiliki kelayakan ZDR. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/build-with-claude/message-threads#data-retention) Dengan Legacy ZDR dan EFS ZDR, API memblokir beberapa permintaan yang menyertakan `thread` dan mengembalikan error `400` `thread_unsupported_request`. Sebagai gantinya, kirim percakapan lengkap tanpa `thread`. |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | `/v1/messages` | Ya | Ya | Panggilan API standar untuk menghasilkan respons Claude. |
| [Alat editor teks](https://platform.claude.com/docs/id/agents-and-tools/tool-use/text-editor-tool) | `/v1/messages` dengan alat `text_editor` | Ya | Ya | Alat sisi klien yang dijalankan di environment Anda. |

### Fitur Managed Agents

| Fitur | Endpoint | Layak ZDR (Legacy dan EFS) | Layak HIPAA | Detail |
| :---- | :---- | :---- | :---- | :---- |
| [Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | `/v1/agents`, `/v1/sessions`, `/v1/environments` | Tidak | Tidak | Tidak memiliki kelayakan ZDR, kecuali untuk Managed Agents yang di-host sendiri di bawah Legacy ZDR. Sesi adalah sumber daya stateful; transkrip tetap tersimpan hingga Anda menghapusnya. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/managed-agents/self-hosted-data-and-access#how-long-data-is-kept) Dengan EFS ZDR atau saat Anthropic Human Review nonaktif, layanan Claude Managed Agents milik Anthropic tidak menjalankan sesi. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review) Tidak memiliki kelayakan HIPAA. Berlaku untuk semua subfitur Managed Agents. |

### Fitur lainnya

| Fitur | Endpoint | Layak ZDR (Legacy dan EFS) | Layak HIPAA | Detail |
| ----- | ----- | ----- | ----- | ----- |
| [“Context window” (jendela konteks) 1M token](https://platform.claude.com/docs/id/build-with-claude/context-windows) | `/v1/messages` | Ya | Ya |  |
| [Ekspor OpenTelemetry](https://platform.claude.com/docs/id/manage-claude/opentelemetry) | `/v1/messages` | Ya | Tidak | Span memiliki kelayakan ZDR yang sama dengan fitur yang menghasilkannya. Organisasi HIPAA dapat mengekspor metadata. Span SDK dikirim langsung dari lingkungan Anda ke exporter Anda. Setelah dikirim, data disimpan oleh layanan yang Anda pilih, di luar Anthropic, di bawah kontrol retensi dan akses layanan tersebut. |
| [Profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles) | `/v1/user_profiles` | Tidak | Tidak | Profil adalah metadata tentang pelanggan akhir Anda dan tidak berisi prompt atau output. Data profil yang Anda kirim disimpan sesuai kebijakan standar hingga Anda menghapus profil tersebut. Organisasi yang mengaktifkan HIPAA dapat menggunakan profil pengguna, tetapi API profil pengguna bukan layanan yang memenuhi syarat HIPAA dan PHI tidak boleh disertakan dalam data profil yang Anda kirim. Lihat [Apa isi profil dan bagaimana Anthropic menggunakannya](https://platform.claude.com/docs/id/manage-claude/user-profiles#what-a-profile-contains-and-how-anthropic-uses-it). |

## Retensi terlepas dari pengaturan

Bahkan dengan pengaturan ZDR atau HIPAA yang berlaku, Anthropic dapat menyimpan data jika diwajibkan oleh hukum atau jika data tersebut telah ditandai oleh sistem kepercayaan dan keamanan otomatis Anthropic. Akibatnya, jika suatu obrolan atau sesi ditandai, Anthropic dapat menyimpan input dan output hingga 2 tahun.

## Pertanyaan yang sering diajukan

<AccordionGroup>
  <Accordion title="Bagaimana saya tahu apakah organisasi saya memiliki pengaturan Legacy ZDR?">
    Periksa ketentuan kontrak Anda atau hubungi perwakilan akun Anthropic Anda untuk memastikan apakah organisasi Anda memiliki pengaturan Legacy ZDR.
  </Accordion>

  <Accordion title="Dapatkah saya menggunakan fitur yang memenuhi syarat ZDR (bersyarat) dalam pengaturan Legacy ZDR saya?">
    Ya. Fitur-fitur ini menyimpan sekumpulan data teknis yang minimal dan terdokumentasi, bukan prompt Anda atau output Claude. Lihat legenda [tabel kelayakan fitur](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility) untuk arti “Ya (bersyarat)” dan [Bagaimana Anthropic menangani retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#how-anthropic-approaches-data-retention) untuk komitmen yang mengatur fitur-fitur ini.
  </Accordion>

  <Accordion title="Apa yang terjadi jika saya menggunakan fitur yang ditandai &#x22;Tidak&#x22; di bawah Legacy ZDR?">
    Tidak ada yang memblokir permintaan tersebut, kecuali [tabel kelayakan fitur](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility) menyatakan sebaliknya. Fitur yang ditandai “Tidak” untuk Legacy ZDR pada dasarnya bersifat stateful: Batch API menyimpan job Anda, Files API menyimpan file Anda, dan eksekusi kode berjalan di container persisten. Data untuk fitur-fitur ini disimpan sesuai kebijakan yang didokumentasikan untuk fitur tersebut. Menggunakannya berarti memilih untuk keluar dari pengaturan Legacy ZDR Anda untuk data tertentu tersebut.
  </Accordion>

  <Accordion title="Dapatkah saya meminta penghapusan data dari fitur yang tidak memenuhi syarat ZDR?">
    Hubungi perwakilan akun Anthropic Anda untuk membahas opsi penghapusan untuk fitur non-ZDR.
  </Accordion>

  <Accordion title="Apa perbedaan kesiapan HIPAA dengan ZDR?">
    ZDR mencegah prompt dan respons pelanggan disimpan saat tidak aktif (at rest) setelah respons API dikembalikan, kecuali jika diperlukan untuk mematuhi hukum atau memerangi penyalahgunaan. Dalam [kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness), data dapat disimpan dengan perlindungan yang melindungi PHI. Kedua pengaturan mencakup kumpulan fitur yang berbeda. Lihat [tabel kelayakan fitur](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility).
  </Accordion>

  <Accordion title="Apakah saya masih memerlukan ZDR jika saya memiliki kesiapan HIPAA?">
    Tidak. Akses API yang siap HIPAA dirancang sebagai alternatif ZDR untuk organisasi yang menangani PHI. Dengan kesiapan HIPAA diaktifkan, Anda mendapatkan akses ke fitur API yang didukung sambil mempertahankan perlindungan privasi dan keamanan yang diwajibkan oleh HIPAA.
  </Accordion>

  <Accordion title="Apa yang terjadi jika saya menggunakan fitur yang tidak memenuhi syarat di bawah HIPAA?">
    API mengembalikan error `400` dengan tipe `invalid_request_error`, kecuali untuk alat sisi klien yang kolom Detailnya dalam [tabel kelayakan fitur](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility) menyatakan tidak diblokir (alat tersebut diterima tetapi tetap berada di luar kesiapan HIPAA). Pesan error mengidentifikasi fitur mana yang tidak tersedia. Hapus fitur tersebut dari permintaan Anda dan coba lagi. Lihat [Penanganan error HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-error-handling).
  </Accordion>

  <Accordion title="Dapatkah saya menggunakan organisasi yang sama untuk beban kerja HIPAA dan non-HIPAA?">
    Tidak. Kesiapan HIPAA diberlakukan di tingkat organisasi dan secara otomatis memblokir fitur yang tidak memenuhi syarat (alat sisi klien yang dicatat di kolom Detail tabel adalah pengecualiannya: alat tersebut tidak diblokir, tetapi tetap berada di luar kesiapan HIPAA). Gunakan organisasi terpisah untuk beban kerja yang tidak memerlukan kesiapan HIPAA.
  </Accordion>

  <Accordion title="Bagaimana cara meminta akses API yang siap HIPAA?">
    Organisasi yang memenuhi syarat dapat mengaktifkan kesiapan HIPAA langsung di Claude Console: admin organisasi meninjau dan menandatangani BAA standar Anthropic di halaman [Privasi data](https://platform.claude.com/data-controls/privacy) (`platform.claude.com/data-controls/privacy`). Jika Anda tidak dapat membuka halaman tersebut atau menemukan opsinya, minta admin organisasi untuk mengaktifkan kesiapan HIPAA untuk Anda. Untuk langkah-langkahnya, lihat [Memulai dengan kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#getting-started-with-hipaa-readiness). Jika organisasi Anda memerlukan BAA hasil negosiasi, hubungi [tim penjualan Anthropic](https://claude.com/contact-sales). Jika admin organisasi tidak dapat mengaktifkan kesiapan HIPAA di Console, lihat [Dapatkan bantuan pengaktifan di Console](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#get-help-enabling-in-the-console).
  </Accordion>

  <Accordion title="Apakah ini berlaku untuk Amazon Bedrock atau Google Cloud?">
    Hal ini bergantung pada siapa pemroses datanya:

    * **[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed):** Anthropic adalah pemroses data, dan kebijakan retensi datanya sama dengan Claude API pihak pertama. ZDR tersedia berdasarkan permintaan. Kesiapan HIPAA juga tersedia. Untuk persyaratannya, lihat [Kesiapan HIPAA di Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#hipaa-readiness).
    * **Claude Models on Google Cloud (Google managed) dan Amazon Bedrock:** Penyedia cloud adalah pemroses data. Lihat kebijakan retensi data dan kepatuhan platform tersebut untuk kontrol yang setara.
  </Accordion>

  <Accordion title="Apakah Claude Platform on AWS memenuhi syarat untuk ZDR atau kesiapan HIPAA?">
    Claude Platform on AWS mengikuti kebijakan retensi data yang sama dengan Claude API pihak pertama. ZDR tersedia berdasarkan permintaan; hubungi perwakilan akun Anthropic Anda untuk mengaktifkannya. Kesiapan HIPAA juga tersedia. Untuk persyaratannya, lihat [Kesiapan HIPAA di Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#hipaa-readiness).
  </Accordion>

  <Accordion title="Apakah Claude Code memenuhi syarat untuk ZDR?">
    Claude Code memenuhi syarat untuk ZDR melalui dua penawaran terpisah:

    * **Kunci API:** Claude Code yang digunakan dengan kunci API bayar sesuai penggunaan dari organisasi Komersial tercakup ketika organisasi tersebut memiliki pengaturan Legacy ZDR untuk Claude API, yang dijelaskan di halaman ini.
    * **Claude Enterprise:** Claude Code yang digunakan melalui Claude Enterprise tercakup oleh penawaran terpisah, yaitu ZDR untuk Claude Code di Claude Enterprise, ketika Anthropic telah mengaktifkannya untuk organisasi tersebut.

    ZDR diaktifkan berdasarkan per organisasi. Setiap organisasi baru memerlukan ZDR untuk diaktifkan secara terpisah oleh tim akun Anda. ZDR tidak otomatis berlaku untuk organisasi baru yang dibuat di bawah akun yang sama.

    Selain itu, jika Anda mengaktifkan pencatatan metrik di Claude Code, data produktivitas (seperti statistik penggunaan) dikecualikan dari ZDR dan dapat disimpan.

    Untuk detail lengkap tentang ZDR untuk Claude Code di Claude Enterprise, termasuk fitur yang dinonaktifkan dan cara meminta pengaktifan, lihat [dokumentasi ZDR Claude Code](https://code.claude.com/docs/en/zero-data-retention). Dokumentasi tersebut hanya berlaku untuk organisasi Claude Enterprise dan tidak menjelaskan pengaturan Legacy ZDR untuk Claude API.
  </Accordion>

  <Accordion title="Apakah Claude for Excel mendukung ZDR?">
    Tidak, Claude for Excel saat ini tidak memenuhi syarat ZDR.
  </Accordion>

  <Accordion title="Bagaimana cara meminta ZDR?">
    Di Claude API, hubungi [tim penjualan Anthropic](https://claude.com/contact-sales). Untuk platform lain, lihat [Legacy zero data retention (Legacy ZDR)](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope).
  </Accordion>
</AccordionGroup>

## Sumber daya terkait

* [Kebijakan Privasi](https://www.anthropic.com/legal/privacy)
* [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview)
* [Output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs)
* [Caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching)
* [Pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing)
* [Referensi Files API](https://platform.claude.com/docs/id/api/files/upload)
* [Trust Center](https://trust.anthropic.com/resources)
