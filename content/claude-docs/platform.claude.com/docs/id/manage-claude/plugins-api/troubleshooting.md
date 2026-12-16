---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting
fetched_at: 2026-12-16T02:11:42.247658Z
sha256: c3bb8b4d479f08331aa36d0227d17db9aae43ca0f83276d90610a33da318a43e
---

---
title: Memecahkan Masalah Plugins API
url: https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting
description: Apa yang harus dilakukan ketika pemindaian konten memblokir versi plugin, ketika pemindaian berakhir dengan error, atau ketika unggahan melalui Plugins API gagal dan Anda perlu mengetahui apakah unggahan tersebut tersimpan.
---

Gunakan halaman ini ketika pemindaian konten memblokir versi plugin atau unggahan melalui [Plugins API](https://platform.claude.com/docs/id/manage-claude/plugins-api) gagal. Mulailah dengan bagian yang sesuai dengan apa yang Anda lihat:

* **Anggota kehilangan plugin, atau Anda tidak dapat menyajikan suatu versi, karena pemindaiannya:** [Jika pemindaian memblokir suatu versi](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#if-the-scan-blocks-a-version)
* **`content_scan.status` bernilai `errored`:** [Jika pemindaian berakhir dengan error](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#errored-scans)
* **Unggahan gagal, atau responsnya hilang:** [Jika unggahan gagal](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#retrying-uploads)
* **Unggahan mengembalikan `registration_pending`, atau anggota tidak dapat menggunakan skill plugin:** [Jika unggahan mengembalikan `registration_pending`](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#run-the-registration-again)

Untuk arti setiap status HTTP dan `error_code`, lihat [Respons error](https://platform.claude.com/docs/id/manage-claude/plugins-api#error-responses) dalam panduan Plugins API.

## Jika pemindaian memblokir suatu versi

Gunakan bagian ini ketika [pemindaian konten](https://platform.claude.com/docs/id/manage-claude/plugins-api#content-scanning) suatu versi memiliki hasil selain `pass` atau `warn`, atau masih `processing` pada batas waktu yang Anda tetapkan sendiri, misalnya 15 menit.

Tidak ada field dalam API ini yang menunjukkan apakah pemindaian konten aktif, jadi ikuti bagian ini kecuali Anda tahu bahwa pemindaian tersebut nonaktif. Selama nonaktif, pemindaian biasanya tidak memblokir apa pun dan Anda dapat melanjutkan dengan versi tersebut. Jika seseorang mengaktifkannya nanti, hasil yang tersimpan berlaku sejak saat itu.

Jika plugin yang ditahan adalah [milik organisasi](https://platform.claude.com/docs/id/manage-claude/plugins-api#organization-owned-and-member-owned-plugins) dan berada di marketplace `manual`, Anda dapat mengembalikannya kepada anggota terlebih dahulu. Untuk melakukannya, jadikan versi sebelumnya sebagai [versi yang disajikan](https://platform.claude.com/docs/id/manage-claude/plugins-api#versions-and-the-served-version). Ini akan [menyematkan](https://platform.claude.com/docs/id/manage-claude/plugins-api#pins) plugin secara permanen, sehingga perbaikan Anda hanya disajikan ketika seseorang memilihnya. [Atur `served_version_id`](https://platform.claude.com/docs/id/manage-claude/plugins-api#change-the-served-version) ke versi sebelumnya yang pemindaiannya tidak menahan plugin. Setelah pemindaian versi perbaikan Anda bernilai `pass` atau `warn`, atur `served_version_id` ke versi tersebut.

| Hasil | Apa yang harus dilakukan |
| ----- | ----- |
| Masih `processing` | Jangan unggah file yang sama lagi. Periksa pemindaian lagi nanti. Jika masih `processing` setelah Anda mencapai batas waktu Anda beberapa kali, hubungi dukungan. |
| `errored` | Ikuti [Jika pemindaian berakhir dengan error](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#errored-scans), yang menjelaskan apakah harus mengunggah file yang sama, file yang diubah, atau tidak mengunggah apa pun. |
| `completed` dengan `fail` | Baca `reason` untuk kekhawatiran utama (lihat [objek `content_scan`](https://platform.claude.com/docs/id/manage-claude/plugins-api#content-scan-object)). Ubah file dan [simpan versi baru](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#store-a-new-version). Untuk menerima kekhawatiran tersebut, lihat [Pemindaian gagal yang diizinkan di claude.ai](https://platform.claude.com/docs/id/manage-claude/plugins-api#failed-scans-allowed-in-claude-ai). |
| `completed` dengan `unknown` | [Simpan versi baru](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#store-a-new-version). Jika hasilnya juga `unknown` dan tidak ada yang perlu Anda ubah dalam file, hubungi dukungan. |

Jika pembacaan berikutnya menunjukkan hasil yang berbeda, bertindaklah berdasarkan hasil tersebut.

Dalam [pipeline rilis](https://platform.claude.com/docs/id/manage-claude/plugins-api#publish-each-build-from-a-release-pipeline), cara Anda memeriksa ulang dan cara Anda mengunggah bergantung pada posisi Anda: [selama penyiapan](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#during-the-setup) atau pada [build baru](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#for-a-new-build).

### Selama penyiapan

Untuk memeriksa ulang, ulangi langkah pipeline **Periksa pemindaian versi yang ingin Anda sajikan**. Selama pemindaian masih `processing`, Anda juga dapat beralih ke versi lain, tetapi tidak dengan mengunggah file yang sama.

Jika plugin belum disematkan, anggota dapat kehilangannya setelah unggahan (lihat [Pemindaian konten](https://platform.claude.com/docs/id/manage-claude/plugins-api#content-scanning)). Untuk beralih ke versi lain, ambil kasus pertama di bawah ini yang sesuai. Versi yang Anda tuju menjadi versi yang ingin Anda sajikan.

1. **Versi tersimpan lain memiliki konten yang ingin Anda sajikan:** Ulangi langkah tersebut untuk versi itu.
2. **Plugin belum disematkan, dan pemindaian tidak menahan versi yang disajikannya:** Selesaikan penyiapan dengan versi yang disajikan. Kemudian, unggah versi baru melalui langkah-langkah pipeline untuk setiap build baru.
3. **Kasus lainnya:** [Unggah versi baru](https://platform.claude.com/docs/id/manage-claude/plugins-api#create-a-version) dan ulangi langkah tersebut untuknya. Jika mendapatkan hasil yang sama dan tidak ada lagi yang perlu Anda ubah dalam file, jangan unggah lagi. Hubungi dukungan.

### Untuk build baru

Plugin sudah disematkan, sehingga anggota tetap mendapatkan versi yang disajikan untuk sementara. Lakukan setiap unggahan sebagai build berikutnya.

Untuk memeriksa ulang, lewati unggahan pada run berikutnya dan mulai dari langkah pipeline **Periksa pemindaian versi baru** dengan ID yang Anda simpan. Anda tetap dapat mengunggah build berikutnya. Berhentilah memeriksa build ini setelah Anda mempromosikan build yang lebih baru.

## Jika pemindaian berakhir dengan error

Ketika `status` bernilai `errored`, [objek `content_scan`](https://platform.claude.com/docs/id/manage-claude/plugins-api#content-scan-object) tidak memiliki `assessment`, dan `reason` menjelaskan penyebabnya. `reason` tersebut bukan kekhawatiran yang ditemukan pemindaian, jadi baca `status` sebelum Anda bertindak berdasarkannya.

| `reason` | Arti | Apa yang harus dilakukan |
| ----- | ----- | ----- |
| `scan_invalid_archive` | Pemindaian menolak atau tidak dapat memproses arsip versi tersebut, sehingga tidak pernah memeriksa isi file. Menjalankan pemindaian lagi tidak membantu. | [Perbaiki arsip](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#fix-an-archive-that-the-scan-refused). |
| `scan_did_not_finish` | Pemindaian tidak selesai, atau hasilnya sudah tidak tersedia. | [Dapatkan pemindaian baru](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#get-a-new-scan). |
| `scan_unavailable` | Pemindaian tidak dapat berjalan, atau hasilnya sedang tidak tersedia. | [Periksa hasil yang tidak tersedia](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#check-an-unavailable-result) sebelum Anda melakukan hal lain. |
| `null` | Konfigurasi kepatuhan, seperti kunci enkripsi yang dikelola pelanggan atau retensi data nol, mencegah pemindaian. | Selama konfigurasi tersebut berlaku, tidak ada pemindaian baru yang dapat berjalan: [simpan versi baru](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#store-a-new-version), yang tidak dipindai dan bernilai `content_scan: null`. Setelah konfigurasi tersebut dihapus, [dapatkan pemindaian baru](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#get-a-new-scan). |

Permintaan yang mengirimkan beta `ce-plugins-2026-09-01` mendapatkan nilai-nilai ini dengan tanda hubung sebagai pengganti garis bawah (lihat [Prasyarat Plugins API](https://platform.claude.com/docs/id/manage-claude/plugins-api#prerequisites)).

Jika pemindaian baru atas file yang sama berakhir `errored` dengan `reason` yang sama, jangan unggah file tersebut lagi. Hubungi dukungan.

### Memperbaiki arsip yang ditolak pemindaian

Ubah file lalu [simpan versi baru](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#store-a-new-version). Penyebab `scan_invalid_archive` antara lain sebagai berikut:

* **Konten yang sangat berulang:** Lihat [File berulang](https://platform.claude.com/docs/id/manage-claude/plugins-api#repetitive-files) untuk batas dan perbaikannya.
* **Dua path file yang hanya berbeda dalam huruf besar/kecil, normalisasi Unicode, atau titik dan spasi di akhir:** Ganti nama salah satu file. Ini dapat terjadi pada plugin yang disinkronkan dari Git, misalnya dengan `Read.md` dan `read.md`.

### Menyimpan versi baru

Tempat Anda menyimpan versi baru bergantung pada pemilik plugin dan [marketplace](https://platform.claude.com/docs/id/manage-claude/plugins-api#marketplaces)-nya:

* **Plugin milik organisasi di marketplace `manual`:** [Unggah versi](https://platform.claude.com/docs/id/manage-claude/plugins-api#create-a-version). Jika plugin belum disematkan, anggota dapat kehilangannya (lihat [Pemindaian konten](https://platform.claude.com/docs/id/manage-claude/plugins-api#content-scanning)).
* **Plugin milik anggota di marketplace `manual`:** Pemiliknya menyimpan versi baru di claude.ai. API ini tidak dapat mengunggah ke plugin tersebut.
* **Plugin di marketplace yang disinkronkan dari Git:** Ubah file di repositori. Sinkronisasi berikutnya akan menyimpan versi baru. Seseorang yang mengelola marketplace dapat memulai sinkronisasi di claude.ai, tetapi API ini tidak bisa.

### Mendapatkan pemindaian baru

API ini tidak memiliki permintaan untuk pemindaian baru, dan membaca versi melaluinya tidak pernah memulai pemindaian. Ada dua cara untuk mendapatkan pemindaian baru atas file yang sama:

* **Unggah file yang sama lagi:** Untuk plugin milik organisasi di marketplace `manual`, [unggah file tersebut sebagai versi baru](https://platform.claude.com/docs/id/manage-claude/plugins-api#create-a-version). Versi baru mendapatkan pemindaiannya sendiri.
* **Coba ulang pemindaian di claude.ai:** Jika claude.ai menawarkan percobaan ulang, ia memindai [versi yang menunggu](https://platform.claude.com/docs/id/manage-claude/plugins-api#versions-and-the-served-version) atau, jika tidak ada, versi yang disajikan. Ia tidak dapat memindai versi lain, seperti build baru dari pipeline.

Jika tidak ada cara yang tersedia bagi Anda, hubungi dukungan.

### Memeriksa hasil yang tidak tersedia

Ketika hasil pemindaian tidak tersedia, setiap versi yang dipindai dalam respons bernilai `scan_unavailable`, bahkan versi yang pemindaiannya `completed`. Untuk mengetahui apakah itu yang terjadi atau pemindaian versi ini tidak dapat berjalan, ikuti langkah-langkah berikut:

1. Baca versi tersebut lagi setelah beberapa menit. Jika hasilnya berubah, bertindaklah berdasarkan hasil baru.
2. Jika tidak, [cantumkan versi-versi plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#list-a-plugins-versions). Jika versi ini menunjukkan hasil yang berbeda di sana, bertindaklah berdasarkan hasil tersebut.
3. Jika versi lain yang dipindai dalam respons tersebut tidak bernilai `scan_unavailable`, pemindaian versi ini tidak dapat berjalan. [Dapatkan pemindaian baru](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#get-a-new-scan).
4. Jika tidak, hasil mungkin masih tidak tersedia, jadi jangan mengunggah. Kembali ke langkah 1.

Berhentilah pada batas yang Anda tetapkan sendiri, misalnya 1 jam. Jika belum pernah ada versi plugin yang mendapatkan pemindaian `pass` atau `warn`, dapatkan pemindaian baru saat itu. Jika sudah pernah, coba lagi nanti.

## Jika unggahan gagal

Bagian ini berlaku untuk [Membuat plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#create-a-plugin) dan [Membuat versi](https://platform.claude.com/docs/id/manage-claude/plugins-api#create-a-version). Tidak ada endpoint yang menerima `Idempotency-Key`. Oleh karena itu, unggahan berulang dapat menyimpan file yang sama dua kali, dan versi tidak dapat dihapus satu per satu. Sebelum Anda mengirim ulang unggahan yang gagal, gunakan respons untuk mengetahui apakah unggahan tersebut tersimpan:

| Respons terhadap unggahan | Apakah tersimpan? | Apa yang harus dilakukan |
| ----- | ----- | ----- |
| `400`, `401`, `403`, atau `413` | Tidak | Perbaiki penyebabnya (lihat bagian endpoint dan [Respons error](https://platform.claude.com/docs/id/manage-claude/plugins-api#error-responses)). |
| `409` | Hampir tidak pernah | Untuk `plugin_name_taken`, pertama-tama [periksa apakah percobaan Anda sebelumnya telah membuat plugin tersebut](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#find-out-whether-an-upload-was-stored). Jika tidak, ikuti tabel kegagalan di [Membuat plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#create-a-plugin) atau [Membuat versi](https://platform.claude.com/docs/id/manage-claude/plugins-api#create-a-version). |
| `429` | Tidak | Tunggu selama waktu dalam `retry-after` lalu kirim ulang unggahan (lihat [Pembatasan laju](https://platform.claude.com/docs/id/manage-claude/plugins-api#rate-limiting)). |
| `503` dengan `error_code: "registration_pending"` | Ya | [Jalankan registrasi lagi](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#run-the-registration-again). |
| `404` | Hampir tidak pernah | Periksa ID yang Anda kirim dan penyebab lain dari `404` di [Respons error](https://platform.claude.com/docs/id/manage-claude/plugins-api#error-responses). Jika tidak ada yang sesuai, perlakukan respons tersebut sebagai `5xx`. |
| `5xx` lainnya atau tidak ada respons | Mungkin saja | [Cari tahu apakah unggahan tersimpan](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#find-out-whether-an-upload-was-stored). |

Tabel ini mencakup satu permintaan, sementara SDK dapat mengirim beberapa permintaan (lihat [Percobaan ulang oleh SDK](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#retries-by-the-sdk)). Pemeriksaan di bagian ini berupa pembacaan, sehingga kunci memerlukan scope baca dan `write:plugins` (lihat [Cakupan](https://platform.claude.com/docs/id/manage-claude/plugins-api#scopes)).

### Percobaan ulang oleh SDK

Secara default, SDK dan [CLI `ant`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart) mengirim ulang permintaan yang gagal dengan sendirinya (lihat [Percobaan ulang](https://platform.claude.com/docs/id/api/errors#retries) dalam error Claude API). Satu panggilan dapat mengirim unggahan hingga tiga kali, dan kode Anda hanya melihat respons terakhir. Percobaan sebelumnya mungkin telah menyimpan unggahan, bahkan ketika respons terakhir menunjukkan bahwa tidak ada yang tersimpan. Jika respons terakhir adalah `429` atau `409` tanpa `error_code`, [cari tahu apakah unggahan tersimpan](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#find-out-whether-an-upload-was-stored) sebelum Anda mengirimnya lagi.

Untuk mengirim satu permintaan untuk setiap panggilan, atur `max_retries` (typescript, php: `maxRetries`; java: `.maxRetries()`; csharp: `MaxRetries`; go: `option.WithMaxRetries()`) ke `0` pada klien yang mengunggah. CLI tidak memiliki opsi untuk menonaktifkan percobaan ulang.

### Jika unggahan mengembalikan `registration_pending`

`registration_pending` berarti file telah tersimpan, tetapi server belum selesai mendaftarkan skill versi baru ke claude.ai. Langkah tersebut membuat skill dapat digunakan oleh anggota. Hanya unggahan ke plugin yang belum [disematkan](https://platform.claude.com/docs/id/manage-claude/plugins-api#pins) yang dapat mengembalikan error ini.

Mengunggah file yang sama sekali lagi akan menjalankan registrasi lagi. Ini juga menyimpan satu versi identik lagi, yang biasanya langsung disajikan. Anggota kemudian dapat kehilangan plugin tersebut (lihat [Pemindaian konten](https://platform.claude.com/docs/id/manage-claude/plugins-api#content-scanning)).

1. Unggah file yang sama lagi. Lakukan ini bahkan jika respons memiliki `x-should-retry: false`, dan bahkan jika pemindaian versi pertama masih `processing`. Cara Anda mengunggah bergantung pada endpoint yang mengembalikan error:

   * **Membuat plugin:** Plugin telah dibuat, jadi jangan kirim permintaan pembuatan lagi. Pengiriman ulang akan mengembalikan `409 plugin_name_taken`. Sebagai gantinya, unggah file sebagai versi dari `details.plugin_id`.
   * **Membuat versi:** Versi telah disimpan sebagai `details.plugin_version_id`. Kirim permintaan yang sama lagi. Jika respons memiliki header `retry-after`, tunggu selama itu terlebih dahulu.

2. Jika unggahan baru berhasil, lanjutkan dengan versi dalam responsnya.

3. Jika unggahan baru juga mengembalikan `registration_pending`, baca header `x-should-retry` dari respons tersebut:

   * **`true`:** Server menganggap kegagalan ini bersifat sementara. Tunggu selama waktu dalam `retry-after` lalu ulangi langkah 1. Setiap unggahan menyimpan satu versi lagi, jadi berhentilah pada batas yang Anda tetapkan sendiri.
   * **`false`:** Berhenti dan hubungi dukungan dengan `request_id`.

Jika Anda berhenti dan versi sebelumnya berfungsi, Anda dapat menyajikan versi tersebut lagi. Ini akan menyematkan plugin, yang tidak dapat dibatalkan. [Atur `served_version_id`](https://platform.claude.com/docs/id/manage-claude/plugins-api#change-the-served-version) ke versi tersebut, dan server akan mendaftarkan skill-nya lagi.

Tidak ada field yang menunjukkan apakah unggahan yang tersimpan telah menyelesaikan registrasinya. Unggahan yang gagal dengan cara lain juga dapat membuatnya tidak lengkap. Jika anggota tidak dapat menggunakan skill plugin, pertama-tama pastikan penyebabnya bukan pemindaian versi dan [pengaturan instalasi](https://platform.claude.com/docs/id/manage-claude/plugins-api#installation-settings) plugin. Langkah selanjutnya bergantung pada penyematan:

* **Plugin belum disematkan:** Ikuti langkah-langkah di bagian ini.
* **Plugin sudah disematkan:** Unggah file sebagai versi baru lalu atur `served_version_id` ke versi tersebut. Selama plugin disematkan, baik unggahan maupun pengaturan ke versi yang sudah disajikan tidak mendaftarkan apa pun.

### Mencari tahu apakah unggahan tersimpan

Setelah `5xx`, respons yang hilang, atau error yang mungkin terjadi setelah percobaan ulang Anda sendiri, periksa apa yang disimpan oleh percobaan pertama.

Plugin atau versi adalah milik Anda jika `created_by`-nya adalah `api_actor` dengan `api_key_id` kunci Anda. Anda dapat membaca ID tersebut pada unggahan sebelumnya dengan kunci yang sama. Jika Anda tidak mengetahui ID tersebut, atau beberapa run berbagi kunci yang sama, bandingkan juga `release_notes` versi dengan apa yang Anda unggah. Berikan setiap build nilainya sendiri di sana. Untuk plugin, baca versi yang dirujuk oleh `latest_version_id`-nya. Jika `release_notes` bernilai `null` atau Anda tidak dapat memastikannya karena alasan lain, perlakukan plugin atau versi tersebut sebagai bukan milik Anda.

**Setelah Membuat plugin**, kirim permintaan pembuatan lagi. Sebuah marketplace biasanya hanya memuat satu plugin dengan nama tertentu, sehingga responsnya menjadi pemeriksaan:

* **Berhasil:** Percobaan pertama hampir pasti tidak menyimpan apa pun. Lanjutkan dengan respons ini.
* **`409 plugin_name_taken`:** Jika respons memiliki `details.plugin_id`, [ambil plugin tersebut](https://platform.claude.com/docs/id/manage-claude/plugins-api#get-a-plugin). Jika plugin tersebut milik Anda dan `created_at`-nya tidak lebih awal dari percobaan pertama Anda, lanjutkan dengannya. Perhitungkan perbedaan antara jam Anda dan jam server. Dalam kasus lainnya, lihat `plugin_name_taken` di [Respons error](https://platform.claude.com/docs/id/manage-claude/plugins-api#error-responses).
* **Respons lainnya:** Kembali ke tabel di [Jika unggahan gagal](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#retrying-uploads).

**Setelah Membuat versi**, bandingkan versi-versi plugin dengan `latest_version_id` yang Anda catat sebelum unggahan:

1. [Cantumkan versi-versi plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api#list-a-plugins-versions) dan lihat versi yang lebih baru daripada yang Anda catat. Jika Anda tidak mencatat apa pun, lihat versi yang dibuat sejak percobaan pertama Anda.
2. Jika salah satunya milik Anda, lanjutkan dengannya.
3. Jika tidak, kirim unggahan lagi. Jika ternyata percobaan pertama tersimpan, plugin akan memiliki dua versi identik.

Jika unggahan Anda tersimpan tetapi anggota tidak dapat menggunakan skill plugin, lihat [Jika unggahan mengembalikan `registration_pending`](https://platform.claude.com/docs/id/manage-claude/plugins-api/troubleshooting#run-the-registration-again).

Kedua pemeriksaan berlaku bahkan jika respons memiliki `x-should-retry: false`, yang hanya memperingatkan agar tidak mengulangi permintaan tanpa pemeriksaan. Tunggu dengan backoff di antara unggahan. Pada batas yang Anda tetapkan sendiri, berhenti dan hubungi dukungan dengan `request_id`.
