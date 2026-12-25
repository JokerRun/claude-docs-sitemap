---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration
fetched_at: 2026-12-25T02:12:23.857902Z
sha256: fc5143eef5fba214ff3daa1bacc9033c503b8931915ad255db25230ef2ff1304
---

---
title: Mengonfigurasi Inference hooks
url: https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration
description: Hubungkan server keamanan AI Anda, kendalikan penegakan dan peluncuran bertahap, serta, dalam beta, periksa file yang diunggah beserta label sensitivitas Microsoft Purview (label MIP)-nya.
---

<Note>
  Inference hooks hanya tersedia untuk organisasi Claude Enterprise. Untuk mengonfigurasinya, Anda memerlukan izin `organization:manage`, yang hanya dimiliki oleh peran Pemilik dan Pemilik utama.
</Note>

Inference hooks mengirimkan apa yang Anda pilih untuk diperiksa ke server keamanan AI pilihan Anda. Setiap item ditahan hingga server tersebut memberikan putusan izinkan atau tolak, sebelum Claude memprosesnya. Secara default, yang dikirim adalah prompt dan panggilan alat. Halaman ini menjelaskan cara mengaktifkan fitur ini, menghubungkan server Anda, memilih apa yang diperiksa, dan mengendalikan penegakan. Untuk mempelajari apa itu Inference hooks dan kapan menggunakannya, lihat [ikhtisar Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks). Untuk membangun server keamanan AI itu sendiri, lihat [Mengembangkan integrasi Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint).

## Sebelum Anda mulai

Anda memerlukan:

* Izin `organization:manage` di claude.ai, yang hanya dimiliki oleh peran **Pemilik** dan **Pemilik utama**. Peran **Admin** tidak memilikinya.
* Endpoint HTTPS server keamanan AI yang menerima permintaan putusan. Endpoint ini harus berupa URL `https://` pada port 443, berada di host yang dapat dirutekan secara publik, dan dapat dijangkau tanpa pengalihan. Host “reverse tunnel” (terowongan balik), seperti ngrok dan layanan terowongan serupa, tidak didukung karena diblokir oleh kebijakan jaringan Anthropic. Jangan melakukan pengujian melalui terowongan; hosting server Anda di domain yang Anda kendalikan. Untuk [persyaratan hosting](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#receive-a-request) selengkapnya, serta cara membangun server dan memverifikasi permintaan yang ditandatangani, lihat [Mengembangkan integrasi Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint).

## Menyiapkan Inference hooks

Ada tiga status penegakan:

* **Mati:** Dengan **Terapkan keputusan** dimatikan, server keamanan AI Anda tidak pernah dihubungi dan tidak ada yang diperiksa.
* **Bayangan:** Dengan **Terapkan keputusan** diaktifkan dan **Mode** diatur ke **Mode bayangan**, server keamanan AI Anda menerima apa yang Anda pilih untuk diperiksa dan mengembalikan putusan, dan putusan tolak tidak memblokir apa pun.
* **Menegakkan:** Dengan **Terapkan keputusan** diaktifkan dan **Mode** diatur ke **Izinkan permintaan** atau **Blokir permintaan**, putusan tolak akan memblokir permintaan.

Langkah-langkah berikut membawa konfigurasi baru dari mati hingga menegakkan.

<Steps>
  <Step title="Izinkan Inference hooks untuk organisasi Anda">
    Di claude.ai, buka halaman **Data dan privasi** di bawah **Pengaturan organisasi** dan temukan bagian **Inference hooks**. Aktifkan **Izinkan untuk organisasi Anda**.

    Mengaktifkan ini akan membuka halaman pengaturan Inference hooks dan selalu memaksa **Terapkan keputusan** nonaktif, sehingga mengizinkan fitur ini tidak pernah memulai pemeriksaan dengan sendirinya: bahkan konfigurasi yang sebelumnya memiliki penegakan aktif tetap tidak diperiksa hingga Anda mengaktifkan kembali **Terapkan keputusan** pada langkah terakhir.
  </Step>

  <Step title="Buka halaman pengaturan Inference hooks">
    Masih di **Data dan privasi**, buka bagian **Inference hooks** untuk menuju halaman pengaturan Inference hooks. Halaman ini berada di bawah **Data dan privasi** alih-alih sebagai entri tersendiri di navigasi pengaturan, sehingga breadcrumb-nya berbunyi **Data dan privasi / Inference hooks**. Hingga Anda menyimpan endpoint, halaman tersebut memperingatkan bahwa prompt belum diperiksa, dan **Terapkan keputusan** tetap mati dengan lencana **Memerlukan endpoint**.
  </Step>

  <Step title="Konfigurasikan endpoint Anda">
    Klik **Konfigurasikan** untuk membuka kotak dialog **Siapkan endpoint** dan masukkan **URL endpoint**: URL `https://` yang menerima permintaan putusan. Hanya URL `https://` yang diterima.

    Kotak dialog tidak meminta hal lain pada tahap ini: header permintaan kustom ada di langkah 5, dan penanganan kegagalan di langkah 6. Klik **Berikutnya** untuk menyimpan. Setelah endpoint disimpan, tombol tersebut berbunyi **Edit**.
  </Step>

  <Step title="Simpan signing secret Anda">
    Penyimpanan pertama menghasilkan webhook signing secret Anda dan menampilkannya satu kali. Salin dan simpan dengan aman sebelum mengklik **Berikutnya**: secret tidak dapat diambil kembali nanti, hanya dapat [dirotasi](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#rotate-your-signing-secret).

    Server keamanan AI Anda menggunakan secret ini untuk memverifikasi tanda tangan pada setiap permintaan yang diterimanya, termasuk uji koneksi pada langkah berikutnya. Untuk prosedur verifikasi, lihat [Memverifikasi tanda tangan](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#verify-the-signature).
  </Step>

  <Step title="Tambahkan header permintaan dan uji koneksi">
    Mengklik **Berikutnya** pada kotak dialog signing secret akan membuka kembali kotak dialog endpoint, kini dengan dua kontrol tambahan:

    * **Header permintaan kustom:** hingga 16 header statis yang dikirim bersama setiap permintaan putusan agar server keamanan AI Anda dapat mengautentikasi pemanggil. Nilai header disimpan dalam keadaan terenkripsi dan tidak pernah ditampilkan lagi; setelah disimpan, hanya nama header yang ditampilkan. Karena nilainya hanya dapat ditulis, menyimpan perubahan apa pun pada header mengharuskan Anda memasukkan ulang setiap nilai. Mengubah URL endpoint akan menghapus semua nilai header yang tersimpan sehingga kredensial Anda tidak pernah dikirim ke tujuan baru; masukkan ulang nilai tersebut setelah perubahan URL. Nama header harus menggunakan karakter token HTTP standar dengan `-` alih-alih `_`, dan tidak boleh bertabrakan dengan nama yang dicadangkan (header pembingkaian permintaan seperti `Content-*` dan `Host`, header proxy dan cookie, header alamat klien seperti `X-Forwarded-*`, header tanda tangan `webhook-*`, dan prefiks `X-Anthropic-*`). Nilai harus berupa ASCII yang dapat dicetak.
    * **Uji koneksi:** Claude mengirimkan prompt uji sintetis ke URL dan header yang saat ini ada di formulir, bukan nilai yang tersimpan, jadi masukkan ulang nilai header yang tersimpan sebelum menguji. Jika berhasil, hasilnya melaporkan apakah server keamanan AI Anda mengembalikan putusan izinkan atau tolak untuk prompt uji tersebut, yang akan mengungkap default tolak-semua sebelum Anda mulai menegakkan. Hasil ini juga menampilkan waktu bolak-balik yang diukur Anthropic untuk satu permintaan uji tersebut, pada koneksi baru, termasuk handshake koneksi. Uji ini tidak mengirimkan frame file. Putusan hanya menunjukkan bahwa server Anda menjawab, bukan bahwa server tersebut memeriksa frame file atau menerima body permintaan yang besar; lihat langkah **Aktifkan pemeriksaan file (beta)**.

    Klik **Simpan** untuk menyimpan header yang Anda masukkan.

    Hasil kegagalan yang umum:

    | Hasil | Yang perlu diperiksa |
    | ----- | ----- |
    | URL ditolak | URL gagal dalam pemeriksaan struktural. Gunakan URL `https://` pada port 443. |
    | IP privat atau internal | Host URL adalah alamat IP privat atau internal, alamat IPv6, atau `localhost`. Gunakan host yang dapat dirutekan secara publik. |
    | Timeout | Server keamanan AI tidak mengembalikan putusan dalam batas waktu. |
    | Kesalahan transport | Resolusi DNS, TLS handshake, atau koneksi gagal, atau hostname di-resolve ke alamat privat. |
    | Status non-200 | Server keamanan AI merespons dengan status selain 200. Putusan harus dikembalikan sebagai HTTP 200; pengalihan tidak diikuti dan dihitung sebagai kegagalan. |
    | Respons tidak dapat diurai | Server keamanan AI merespons, tetapi body-nya bukan putusan yang valid. |
    | Signing secret diperlukan | Organisasi Anda tidak memiliki signing secret, sehingga uji akan dikirim tanpa tanda tangan. Klik **Buat kunci rahasia** di bawah **Penandatanganan permintaan**, lalu uji lagi. |
  </Step>

  <Step title="Pilih penanganan kegagalan dan batas waktu">
    Di bawah **Penanganan kegagalan**, atur **Mode** untuk memilih apa yang terjadi ketika server keamanan AI tidak dapat dijangkau atau putusan mengalami timeout:

    * **Blokir permintaan:** hentikan inferensi ketika server keamanan AI Anda tidak dapat memberikan putusan (“fail closed”, gagal tertutup).
    * **Izinkan permintaan:** biarkan permintaan diteruskan ke model tanpa pemeriksaan (“fail open”, gagal terbuka).

    Untuk file, **Blokir permintaan** menolak file tersebut dan **Izinkan permintaan** membiarkannya diteruskan. Dalam beberapa kegagalan, file dapat ditolak dengan pengaturan mana pun, bahkan ketika pemeriksaan file nonaktif. Jika Anthropic tidak dapat membaca apakah organisasi Anda boleh menggunakan Inference hooks, file diteruskan tanpa diperiksa di bawah **Blokir permintaan**, dan batas ukuran Anda tidak berlaku.

    Opsi ketiga pada menu dropdown, **Mode bayangan**, adalah alat peluncuran alih-alih kebijakan kegagalan; lihat [Mode bayangan](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#shadow-mode).

    Kemudian atur **Batas waktu keputusan prompt (ms)**, di bawah sakelar **Check prompts and tool calls**: 1 hingga 10.000ms, dengan default 5.000ms. Jika halaman tidak menampilkan sakelar tersebut, batas waktu berada di bawah **Penanganan kegagalan**. Anggaran waktu ini mencakup seluruh pertukaran, dan putusan yang lebih lambat dihitung sebagai server yang tidak dapat dijangkau, jadi atur nilai terendah yang dapat dipenuhi server Anda secara andal. Anda dapat mengubahnya selama **Check prompts and tool calls** nonaktif, karena **Uji koneksi** dan pemeriksaan pemulihan circuit breaker juga menggunakannya. Pemeriksaan file memiliki batas waktunya sendiri; lihat [Memilih apa yang diperiksa](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#choose-what-to-check).

    **Mode** tersimpan saat Anda memilih opsi. Untuk menyimpan batas waktu baru, klik **Simpan perubahan**. Saat Anda pertama kali menyimpan endpoint, default-nya adalah **Izinkan permintaan** dan 5.000ms.
  </Step>

  <Step title="Aktifkan pemeriksaan file (beta)">
    <Warning>
      Server yang belum diperbarui untuk frame file biasanya menjawab `allow` untuk frame tersebut, karena protokol memintanya untuk mengizinkan jenis frame yang tidak dikenalinya. Server tersebut akan mengizinkan setiap file, apa pun pengaturan **Penanganan kegagalan** Anda; lihat [Kompatibilitas ke depan](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#forward-compatibility).
    </Warning>

    Pertama, tambahkan aturan Anda untuk [frame file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#the-file-frame). Buat server Anda juga mengembalikan putusan untuk prompt, meskipun server tersebut hanya menangani file: **Uji koneksi** hanya mengirimkan prompt uji, dan setelah [circuit breaker](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#circuit-breaker) terpicu, pemeriksaan pemulihan hanya mengirimkan prompt. Jika server Anda tidak menjawabnya, breaker tetap terpicu hingga Anda mengaktifkan kembali **Terapkan keputusan**.

    Untuk mencoba aturan Anda terlebih dahulu, catat **Mode** Anda, lalu gunakan [mode bayangan](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#shadow-mode). Tidak ada mode bayangan khusus untuk file saja, sehingga mode ini juga menghentikan pemblokiran prompt dan panggilan alat. Untuk tetap menegakkan keduanya, kembalikan `allow` untuk setiap frame file, dan catat putusan yang akan Anda kembalikan. Frame file yang gagal kemudian dihitung untuk circuit breaker, dan pemicuan juga menghentikan pemeriksaan prompt.

    Kemudian, aktifkan **Check files** dan konfirmasikan. Ubah **Largest file size (MB)** atau **File verdict timeout (ms)** jika perlu, lalu klik **Simpan perubahan**; lihat [Memilih apa yang diperiksa](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#choose-what-to-check). Aktifkan **Send file content** hanya jika server Anda memerlukan byte file dan menerima [body permintaan hingga 64 MiB](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#request-size), atau turunkan **Largest file size (MB)** agar frame file muat.
  </Step>

  <Step title="Pilih persentase peluncuran">
    Di bawah **Rollout**, atur **Permintaan yang diinspeksi (%)** untuk menjalankan pemeriksaan pada sebagian persentase permintaan selama Anda menyiapkan server keamanan AI Anda. Nilainya berkisar dari 0 hingga 100: 100 memeriksa semuanya, dan 0 menonaktifkan pemeriksaan.

    Setiap permintaan diundi satu kali untuk seluruh giliran percakapannya, sehingga satu percakapan dapat diperiksa sebagian di berbagai giliran. Permintaan dan file di luar persentase sampel diteruskan tanpa pemeriksaan, bahkan ketika penanganan kegagalan diatur ke **Blokir permintaan**.
  </Step>

  <Step title="Aktifkan opsi Terapkan keputusan">
    Untuk mengevaluasi putusan terhadap lalu lintas langsung tanpa memblokir siapa pun pada awalnya, atur **Mode** ke **Mode bayangan** (langkah 6) sebelum mengaktifkan penegakan; lihat [Mode bayangan](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#shadow-mode).

    Aktifkan **Terapkan keputusan** agar Claude bergantung pada putusan server keamanan AI Anda untuk setiap pemeriksaan yang Anda aktifkan, lalu konfirmasikan di kotak dialog, yang menyatakan ulang pilihan penanganan kegagalan Anda. Beri waktu sekitar satu menit agar perubahan mencapai setiap server Anthropic; permintaan yang sudah berjalan diselesaikan dengan pengaturan lama. Mematikannya akan menghentikan semua pemeriksaan, juga dalam waktu sekitar satu menit; konfigurasi Anda tetap disimpan.

    **Validate tool calls (validasi panggilan alat)** mengirimkan panggilan alat dalam setiap respons Claude ke server keamanan AI Anda dan menunggu putusannya sebelum panggilan alat tersebut dijalankan; lihat [Frame panggilan alat](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#the-tool-call-frame). Opsi ini aktif secara default pada konfigurasi baru. Opsi ini tidak berpengaruh selama **Terapkan keputusan** nonaktif. Selama **Check prompts and tool calls** nonaktif, opsi ini ditampilkan nonaktif dan Anda tidak dapat mengubahnya. Perubahan padanya memerlukan sekitar satu menit untuk mencapai setiap server Anthropic, sama seperti **Terapkan keputusan**.

    Jika Anda mengaktifkan pemeriksaan file dan catatan server Anda tampak benar, atur **Mode** kembali ke mode yang Anda catat, atau, jika Anda tetap menggunakan **Mode** Anda, kembalikan putusan Anda yang sebenarnya. Setelah Anda menegakkan, tunggu sekitar satu menit. Kemudian, dalam chat di claude.ai, unggah satu file yang ditolak oleh aturan Anda, dan pastikan file tersebut ditolak. Jangan gunakan file teks biasa atau file kode, karena file tersebut mungkin tidak mendapatkan pemeriksaan file. Pastikan catatan server Anda menunjukkan penolakan tersebut. Jika file berhasil lolos, periksa **Error terbaru**, aturan Anda, **Terapkan keputusan**, **Mode**, **Permintaan yang diinspeksi (%)**, dan **Who is inspected**.
  </Step>
</Steps>

## Memilih apa yang diperiksa

Di halaman pengaturan Inference hooks, pilih apa yang dikirim ke server keamanan AI Anda. **Terapkan keputusan** adalah kontrol utama, sehingga tidak satu pun sakelar ini mengirimkan apa pun selama kontrol tersebut nonaktif.

* **Check prompts and tool calls (periksa prompt dan panggilan alat):** mengirimkan setiap prompt ke server Anda. Sakelar ini aktif secara default.
* **Validate tool calls (validasi panggilan alat):** juga mengirimkan setiap panggilan alat. Sakelar ini aktif secara default, dan hanya berfungsi selama **Check prompts and tool calls** aktif.
* **Check files (periksa file):** mengirimkan frame file untuk setiap file yang dicakup oleh pemeriksaan file, dan menunggu putusannya. Sakelar ini nonaktif secara default.
* **Send file content (kirim konten file):** menambahkan seluruh file ke frame file, jika jalur unggahan dapat mengirimkannya. Seluruh file tersebut dapat mencakup bagian yang tidak ditampilkan oleh aplikasi. Sakelar ini nonaktif secara default, dan Anda hanya dapat mengaktifkannya selama **Check files** aktif. Lihat [Konten file dalam frame file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#file-frame-content).

Setiap sakelar meminta Anda mengonfirmasi, lalu tersimpan dengan sendirinya.

Sebelum Anda mengaktifkan **Check files**, perbarui server Anda: server yang mengizinkan frame yang tidak dikenal akan mengizinkan setiap file. Langkah **Aktifkan pemeriksaan file (beta)** di [Menyiapkan Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#set-up-inference-hooks) menjelaskan caranya. Pemeriksaan file tidak mencakup setiap unggahan; lihat [Apa yang dicakup pemeriksaan file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-file-checks#what-a-file-check-covers). Organisasi dengan paket Enterprise yang siap HIPAA, dan beberapa jenis organisasi lainnya, tidak dapat menggunakan pengaturan file, yang tidak ditampilkan untuk mereka, atau menonaktifkan **Check prompts and tool calls**. Organisasi yang beralih ke paket tersebut kehilangan pemeriksaan filenya, tanpa pemberitahuan di halaman pengaturan.

Anda dapat mengatur nilai-nilai berikut di bawah **Check files**, bahkan selama sakelar tersebut nonaktif:

* **File verdict timeout (ms) (batas waktu putusan file)**: 1 hingga 10.000ms, dengan default 10.000ms. Batas waktu ini mencakup seluruh pertukaran, termasuk pengiriman frame, dan putusan yang lebih lambat dihitung sebagai server yang tidak dapat dijangkau.
* **Largest file size (MB) (ukuran file terbesar)**: bilangan bulat dari 1 hingga 30, dengan default 30. Anda dapat menurunkan batas ini, dan Anda tidak dapat menaikkannya di atas 30. File yang dicakup dan melebihi batas Anda akan ditolak, kecuali dalam kasus-kasus di bawah [Apa yang tidak dicakup pemeriksaan file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-file-checks#what-a-file-check-doesnt-cover). Di sini 1 MB berarti 1.048.576 byte.

Untuk menyimpan perubahan pada salah satunya, klik **Simpan perubahan** atau tekan Enter. **Buang** membatalkan suntingan Anda.

Juga di bawah **Check files**, **Files over the limit (file yang melebihi batas)** langsung menyimpan pilihan Anda dan menentukan apa yang terjadi pada file yang dicakup dan melebihi batas ukuran Anda:

* **Block (default) (blokir):** menolak file tersebut, kecuali dalam mode bayangan atau di luar persentase peluncuran.
* **Allow with no check (izinkan tanpa pemeriksaan):** meneruskan file tanpa frame file, sehingga anggota dapat melewati pemeriksaan dengan membuat file lebih besar dari batas.

Menonaktifkan **Check files** juga menonaktifkan **Send file content**, dan batas ukuran file Anda tidak lagi berlaku. Jika Anda mengaktifkannya kembali, **Send file content** tetap nonaktif hingga Anda mengaktifkannya lagi.

Perubahan pada sakelar atau nilai di sini memerlukan sekitar satu menit untuk mencapai setiap server Anthropic.

### Memeriksa label sensitivitas Microsoft Purview (label MIP) tanpa konten file

Server keamanan AI Anda dapat memberikan putusan atas sebuah file hanya berdasarkan “sensitivity labels” (label sensitivitas) file tersebut. Dengan **Send file content** nonaktif, yang merupakan default, frame file tidak memuat byte atau teks file tersebut sama sekali.

Hal itu hanya berlaku untuk frame file. Selama **Check prompts and tool calls** aktif, yang merupakan default, Anthropic juga mengirimkan frame prompt ke server Anda, dan frame tersebut dapat memuat teks yang diekstrak dari file yang Anda izinkan.

Dengan sakelar tersebut nonaktif, server Anda tidak mendapatkan teks tersebut. Server Anda juga tidak mendapatkan prompt anggota, panggilan alat, maupun [teks yang dimasukkan aplikasi ke dalam pesan](https://platform.claude.com/docs/id/manage-claude/inference-hooks-file-checks#what-a-file-check-doesnt-cover), sehingga server Anda tidak memeriksa satu pun dari hal tersebut.

Ikuti langkah **Aktifkan pemeriksaan file (beta)** di [Menyiapkan Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#set-up-inference-hooks). Bersama aturan Anda, tambahkan aturan yang membaca `file.sensitivity_labels.type` di setiap [frame file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#the-file-frame). Anthropic membaca label Microsoft Purview Information Protection dari file Word, Excel, PowerPoint, dan PDF. Anthropic membacanya dari byte file itu sendiri, baik **Send file content** aktif maupun nonaktif. Frame memberikan salah satu dari empat jawaban, di `sensitivity_labels.type`. Apa yang dilakukan aturan Anda terhadap setiap jawaban adalah kebijakan Anda, dan aturan tersebut harus menyatakan apa yang dilakukan terhadap `not_checked` dan `unreadable`. Perlakukan nilai yang tidak Anda kenal sebagai `not_checked`.

| Jawaban | Artinya | Yang perlu dipertimbangkan |
| ----- | ----- | ----- |
| `found` | `labels` mencantumkan label yang ditemukan Anthropic, hingga 16. | Bandingkan setiap `label_id` dengan GUID label yang diblokir oleh aturan Anda, dan tolak jika cocok. Sebuah file hanya menyebutkan label yang diterapkan, jadi cantumkan juga setiap sublabel. [Membuat dan mengonfigurasi label sensitivitas serta kebijakannya](https://learn.microsoft.com/purview/create-sensitivity-labels) dari Microsoft menunjukkan cara mencantumkannya. Daftar tersebut bisa kosong atau tidak lengkap, sehingga tidak adanya kecocokan tidak menunjukkan bahwa file tersebut tidak memiliki satu pun label Anda. Jika `labels` kosong, terapkan kebijakan Anda untuk file tanpa label. |
| `unreadable` | File dapat memuat label, tetapi Anthropic tidak dapat membacanya. | Jika aturan Anda menolak jawaban ini, aturan tersebut memblokir file Office lama tanpa label. Aturan tersebut juga memblokir file Office versi baru yang terenkripsi dan file PDF yang memerlukan kata sandi atau kunci, jika tidak memiliki label yang dapat dibaca, serta file dengan alasan `unreadable` lainnya, seperti file yang rusak. Jika aturan tersebut mengizinkan jawaban ini, sebuah file dapat lolos dari aturan label, karena seseorang dapat menyebabkan jawaban ini, misalnya dengan mengenkripsi file tersebut. |
| `not_applicable` | Anthropic tidak membaca label dari jenis file ini, seperti gambar atau file teks. | Label tidak memberi tahu Anda apa pun tentang file tersebut. Seseorang dapat menyebabkan jawaban ini, misalnya dengan memasukkan file berlabel ke dalam file ZIP. Pilih izinkan atau tolak berdasarkan bidang lain dalam frame, dan kontennya jika Anda mengirimkannya. |
| `not_checked` | Anthropic tidak membaca label, atau pembacaan tidak selesai. Pembacaan label merupakan bagian dari beta, dan selama Anthropic menjedanya, file yang dapat memuat label memberikan jawaban ini. | Jika aturan Anda menolak jawaban ini, aturan tersebut terkadang memblokir file yang tidak berbahaya, karena Anthropic dapat melewati pembacaan, dan pembacaan dapat lambat atau gagal. Jika aturan tersebut mengizinkan jawaban ini, file berlabel akan lolos setiap kali pembacaan dilewati atau gagal, seperti yang terjadi selama jeda. File juga dapat dibuat sedemikian rupa agar pembacaan gagal. |

Aturan yang menolak `unreadable` tidak memblokir setiap file terenkripsi: file PDF yang terbuka tanpa kata sandi biasanya memberikan `found`, dan file ZIP terenkripsi biasanya memberikan `not_applicable`. Untuk setiap jawaban, alasan, dan bidang, lihat [Label sensitivitas dalam frame file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#file-frame-sensitivity-labels).

Sebelum Anda mengandalkan aturan Anda, ujilah dengan file yang telah diberi label oleh organisasi Anda.

Label hanyalah teks di dalam file. Siapa pun yang dapat menyunting file dapat mengubah atau menghapus labelnya. Jadi, aturan label menangkap kesalahan, bukan anggota yang sengaja berupaya mengakalinya. Jangan mengizinkan file hanya karena tidak ditemukan label.

## Mode bayangan

Mode bayangan menjalankan hook Anda terhadap lalu lintas langsung sehingga Anda dapat melihat putusannya. Server keamanan AI Anda menerima apa yang Anda pilih untuk diperiksa dan mengembalikan putusan persis seperti saat menegakkan, tetapi putusan tolak tidak memblokir apa pun: permintaan diteruskan ke model, bahkan ketika server Anda menolaknya atau tidak dapat dijangkau. Gunakan mode ini untuk menyetel kebijakan Anda terhadap lalu lintas nyata organisasi Anda sebelum mulai menegakkan. Dengan **Validate tool calls** aktif, server Anda juga menerima frame panggilan alat dalam mode bayangan, dan tidak ada panggilan alat yang diblokir.

Dengan **Check files** aktif, beberapa file tetap ditolak dalam mode bayangan, misalnya jika Anthropic tidak dapat membaca pengaturan organisasi Anda.

Untuk menggunakan mode bayangan, atur **Mode** ke **Mode bayangan** di bawah **Penanganan kegagalan**, lalu aktifkan **Terapkan keputusan** agar prompt mengalir ke server keamanan AI Anda. Selama aktif, halaman pengaturan menampilkan lencana **Mode bayangan — tidak memblokir**. Untuk keluar dari mode bayangan, atur **Mode** kembali ke **Izinkan permintaan** atau **Blokir permintaan**; putusan ditegakkan kembali setelah penegakan aktif.

## Pengecualian

Di bawah **Who is inspected (Siapa yang diperiksa)**, dengan **Limit by role (batasi berdasarkan peran)** diaktifkan, pilih peran yang akan dikecualikan dari Inference hooks. Anggota yang diberi peran yang dikecualikan hanya dikecualikan dari pemeriksaan jika anggota tersebut diatur ke **Peran khusus**. Dengan **Check files** aktif, anggota yang dikecualikan juga tidak mendapatkan pemeriksaan file, dan [batas ukuran](https://platform.claude.com/docs/id/manage-claude/inference-hooks-file-checks#what-a-file-check-doesnt-cover) Anda tidak berlaku untuk anggota tersebut. Hanya peran kustom yang dibuat oleh organisasi Anda yang dapat dikecualikan; peran bawaan tidak ditawarkan. Pilih peran tersebut di pemilih peran, yang placeholder-nya berbunyi **Pilih peran untuk dikecualikan**, dan kelola siapa yang memegang setiap peran dari halaman admin peran (**Kelola peran**); mengubah pengecualian memerlukan izin manajemen identitas. Daftar ini kosong secara default, dan tanpa peran yang dikecualikan, setiap permintaan yang diatur akan diperiksa, kecuali **Periksa** diatur ke **Only selected roles (hanya peran yang dipilih)**.

Pengecualian berlaku untuk sesi interaktif pengguna. Perubahan pada daftar pengecualian dicatat di [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) organisasi Anda sebagai perubahan izin peran (`rbac_role_permission_added` dan `rbac_role_permission_removed`).

### Memeriksa hanya peran yang dipilih

Semua yang ada di bagian **Who is inspected** berada di balik satu sakelar, **Limit by role**. Ketika Anda mengaktifkan sakelar, **Periksa** dimulai pada **Everyone except excluded roles**, dan peran yang dikecualikan dipilih di bawahnya seperti dijelaskan di atas.

Untuk mencoba Inference hooks pada sebagian organisasi Anda terlebih dahulu, aktifkan **Limit by role**, atur **Periksa** ke **Only selected roles**, dan pilih peran di kotak dialog yang terbuka. Sejak saat itu, hanya anggota yang diatur ke **Peran khusus** dan diberi peran yang dipilih yang akan diperiksa. Anggota yang diatur ke peran lain, seperti **Pengguna** atau **Pemilik**, tidak diperiksa, meskipun mereka diberi peran yang dipilih. Itu termasuk Anda jika Anda diatur ke **Pemilik** atau **Pemilik utama**. Hapus setiap peran yang dikecualikan sebelum Anda beralih: sebuah organisasi menggunakan pengecualian atau peran yang dipilih, bukan keduanya. Setelah beralih, tambahkan atau hapus peran di pemilih peran di bawah **Periksa**. Untuk kembali memeriksa semua orang, matikan **Limit by role**: setelah Anda mengonfirmasi, tindakan ini menghapus setiap peran yang dikecualikan dan mematikan **Only selected roles**.

Selama **Only selected roles** diatur:

* Peran kustom yang **Akses kemampuan**-nya adalah **Semua kemampuan** atau **Semua tersedia secara umum** hanya dihitung jika Anda memilihnya, seperti peran lainnya.
* Jika tidak ada anggota yang diatur ke **Peran khusus** yang diberi peran yang dipilih, tidak ada anggota yang diperiksa.
* Permintaan yang tidak memiliki anggota di baliknya tidak diperiksa, seperti permintaan yang dibuat dengan kunci API, dan percakapan Claude Tag di Slack.

Perubahan pada **Periksa** dan pada peran yang diperiksa dicatat di [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) organisasi Anda.

## Pesan kustom untuk prompt yang diblokir

Di bawah **Pesan kustom untuk prompt yang diblokir**, atur teks kustom hingga 500 karakter yang ditambahkan ke pesan kesalahan yang dilihat pengguna akhir ketika server keamanan AI Anda menolak permintaan atau file (biasanya berisi siapa yang harus dihubungi atau di mana mengajukan pengecualian). Pesan akhir terdiri dari `deny_reason` per permintaan dari server keamanan AI Anda (jika ada), satu baris kosong, lalu teks ini. Jika tidak ada teks kustom yang dikonfigurasi, pesan default bawaan akan mengarahkan pengguna untuk menghubungi administrator mereka; Anda juga dapat menonaktifkan pesan tambahan ini sepenuhnya sehingga pengguna hanya melihat `deny_reason`.

## Memantau server keamanan AI Anda

Area kesehatan endpoint pada halaman pengaturan Inference hooks menampilkan:

* **Status endpoint:** Sehat, Terpicu, Penegakan nonaktif, atau Belum dikonfigurasi sebelum endpoint disimpan.
* **Kegagalan per menit:** kegagalan webhook selama 2 menit terakhir, dirata-ratakan.
* **Tingkat pemblokiran:** penolakan sebagai proporsi dari putusan server keamanan AI Anda, ditampilkan selama persentase peluncuran di bawah 100.
* **Circuit breaker terpicu:** kapan breaker terakhir kali terpicu, jika pernah.
* **Error terbaru:** setiap entri menunjukkan kapan kegagalan terjadi, jenis kesalahan, dan kategori. Kategorinya adalah `webhook_error` untuk masalah pada endpoint Anda atau koneksi ke endpoint tersebut, atau `relay_error` untuk kegagalan di dalam sistem Anthropic. Entri `DlpWebhookStatusError` juga dapat menampilkan status HTTP yang dikembalikan server keamanan AI Anda dan ukuran body permintaan yang dikirim Anthropic, seperti `HTTP 413` · `1.3 MB`. Entri tidak pernah menyertakan konten permintaan atau URL endpoint Anda. Daftar ini menyimpan 10 kegagalan terbaru dan dikosongkan satu jam setelah kegagalan terakhir.

Jenis kesalahan di **Error terbaru** berarti:

| Kesalahan yang ditampilkan | Artinya | Dihitung untuk circuit breaker |
| ----- | ----- | ----- |
| `DlpWebhookTimeoutError` · `webhook_error` | Server keamanan AI Anda tidak mengembalikan putusan dalam batas waktu yang Anda atur. | Ya |
| `DlpWebhookStatusError` · `webhook_error` | Server keamanan AI Anda menjawab dengan status HTTP selain 200, seperti pengalihan. | Ya |
| `DlpWebhookResponseError` · `webhook_error` | Server keamanan AI Anda menjawab 200, tetapi body-nya bukan putusan yang valid atau lebih besar dari 64 KiB. | Ya |
| `DlpWebhookTransportError` · `webhook_error` | Koneksi gagal atau terputus sebelum jawaban lengkap tiba: misalnya, hostname tidak dapat di-resolve atau di-resolve ke alamat privat, koneksi ditolak atau di-reset, atau TLS handshake gagal. Masalah jaringan di sisi Anthropic juga dapat muncul dengan cara ini. | Tidak |
| `DlpWebhookDisallowedAddressError` · `webhook_error` | Host URL endpoint adalah alamat IP privat atau internal, alamat IPv6, atau `localhost`. Hostname yang di-resolve ke alamat seperti itu ditampilkan sebagai kesalahan transport. | Ya |
| `DlpWebhookBlockedError` · `webhook_error` | URL endpoint bukan URL `https://` pada port 443, atau tidak dapat diurai, sehingga tidak ada permintaan yang dikirim. | Tidak |
| `DlpWebhookRelayError` · `relay_error` | Kegagalan terjadi di dalam sistem Anthropic, dan server keamanan AI Anda biasanya tidak dihubungi. | Tidak |

Dalam mode bayangan, tidak ada kesalahan yang dihitung untuk circuit breaker.

Panel ini bersifat upaya terbaik (best-effort): jika Anthropic tidak dapat membaca penghitung, panel menampilkan nol kegagalan dan tidak ada kesalahan alih-alih menampilkan kesalahannya sendiri, sehingga panel yang tampak sehat bukanlah bukti tersendiri bahwa server keamanan AI Anda sehat. **Kegagalan per menit** menghitung setiap kegagalan, termasuk kesalahan jaringan dan DNS yang tidak pernah memicu circuit breaker, sehingga nilainya bisa tinggi sementara **Circuit breaker terpicu** tetap kosong.

## Circuit breaker

Kegagalan webhook berkelanjutan yang disebabkan oleh server keamanan AI Anda akan memicu “circuit breaker” (pemutus sirkuit), yang menghentikan penegakan. Server Anda tidak lagi dihubungi, dan pilihan **Penanganan kegagalan** Anda berlaku untuk setiap permintaan yang diperiksa. Jika **Blokir permintaan** dipilih, pengguna di organisasi Anda akan diblokir hingga pemutus sirkuit diatur ulang. Saat pemutus sirkuit terpicu, administrator juga diberi tahu melalui pusat notifikasi claude.ai.

Pemeriksaan file yang gagal dihitung untuk breaker yang sama dengan pemeriksaan prompt dan panggilan alat yang gagal, dan pemicuan menghentikan pemeriksaan dari semua jenis. HTTP `413` dari server Anda adalah kegagalan. Jadi, jika **Send file content** aktif dan server Anda menolak body permintaan yang besar, unggahan besar yang berulang dapat memicu breaker. Prompt dan file kemudian gagal atau diteruskan tanpa diperiksa, tergantung pada pengaturan **Penanganan kegagalan** Anda. Buat server Anda [menerima ukuran permintaan penuh](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#request-size). Jika tidak bisa, turunkan **Largest file size (MB)** agar frame file tetap di bawah batas yang diterimanya.

Setiap pemicuan juga dicatat di [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) organisasi Anda sebagai aktivitas `inference_hooks_circuit_breaker_tripped`, sehingga tim keamanan atau vendor Anda dapat memberi peringatan atas pemicuan dari pemantauan yang sudah mereka jalankan, seperti SIEM yang menyerap feed tersebut. Satu aktivitas dicatat untuk setiap pemicuan, bukan satu untuk setiap permintaan yang terdampak. Pencatatan memerlukan Compliance API diaktifkan untuk organisasi Anda; lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access).

Untuk memulihkan, perbaiki server, lalu aktifkan kembali **Terapkan keputusan** untuk mengatur ulang pemutus sirkuit.

Breaker juga dapat di-reset dengan sendirinya. Mulai 3 menit setelah pemicuan, Anthropic memeriksa apakah server Anda telah pulih. Paling banyak sekitar sekali per menit, Anthropic mengirimkan permintaan uji ke server Anda di latar belakang. Tidak ada permintaan pengguna yang terlibat. Jika server Anda merespons dengan putusan yang valid, izinkan atau tolak, breaker di-reset dan penegakan dilanjutkan. Jika tidak, breaker tetap terpicu dan pemeriksaan berlanjut. Permintaan tersebut berupa prompt, sehingga server yang hanya menangani file juga harus menjawabnya; lihat langkah **Aktifkan pemeriksaan file (beta)** di [Menyiapkan Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#set-up-inference-hooks).

Pemulihan otomatis hanya berjalan selama pengaturan Inference hooks Anda tidak berubah sejak pemicuan. Jika Anda mengubah pengaturan Inference hooks apa pun setelah pemicuan, termasuk merotasi signing secret, pemeriksaan berhenti dan breaker tidak lagi di-reset dengan sendirinya; aktifkan kembali **Terapkan keputusan** ketika server Anda sudah diperbaiki. Pemulihan otomatis hanya berlaku untuk pemicuan: jika Anda sendiri mematikan **Terapkan keputusan**, penegakan tetap mati hingga Anda mengaktifkannya kembali.

## Merotasi signing secret Anda

Klik **Rotasi secret** di bawah **Penandatanganan permintaan** untuk mengganti signing secret Anda. Jika organisasi Anda belum memiliki rahasia, tombol yang sama bertuliskan **Buat kunci rahasia** dan akan membuat rahasia pertama. Rotasi berlaku seketika: rahasia baru dibuat dan ditampilkan satu kali saja, rahasia lama tidak dapat diambil kembali, dan tidak ada permintaan yang pernah ditandatangani dengan kedua rahasia sekaligus, sehingga tidak ada periode tumpang tindih yang dapat diandalkan.

Permintaan yang ditandatangani dengan rahasia sebelumnya masih dapat tiba sesaat setelah rotasi; [Memverifikasi tanda tangan](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#verify-the-signature) menjelaskan bagaimana server keamanan AI Anda sebaiknya menangani peralihan ini.

## Jejak audit

Aktivitas Inference hooks dicatat di [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) organisasi Anda: perubahan konfigurasi, penolakan, pemicuan circuit breaker, dan permintaan yang diteruskan tanpa pemeriksaan karena tidak ada putusan yang dapat diperoleh. Jenis terakhir tersebut hanya dicatat selama **Terapkan keputusan** aktif dan **Mode** adalah **Izinkan permintaan**. Alasannya adalah `endpoint_timeout`, `endpoint_error` untuk masalah lain apa pun saat memanggil server keamanan AI Anda, atau `internal_error` untuk kegagalan di sisi Anthropic. Di bawah **Blokir permintaan** atau **Mode bayangan**, permintaan yang gagal tidak dicatat secara individual. Pemulihan otomatis circuit breaker tidak dicatat dalam mode apa pun. Selama circuit breaker terpicu, tidak ada aktivitas Inference hooks per permintaan yang dicatat; aktivitas pemicuan adalah catatan feed untuk rentang waktu tersebut. Catatan penolakan membawa pengidentifikasi yang memungkinkan Anda menggabungkan setiap penolakan dengan catatan yang sesuai di sistem Anda sendiri. Pemeriksaan file menambahkan catatan yang sama untuk file yang ditolak dan untuk file yang diteruskan karena tidak ada putusan yang dapat diperoleh. Catatan semacam itu menyatakan bahwa catatan tersebut menyangkut sebuah file dan tidak memuat data file lainnya. File yang ditolak karena ukurannya, atau ditolak tanpa putusan, tidak menambahkan catatan. Begitu pula file yang diteruskan karena Anthropic tidak dapat membaca apakah organisasi Anda boleh menggunakan Inference hooks.

## Menonaktifkan Inference hooks

Ada dua tingkat penonaktifan:

* **Terapkan keputusan** dimatikan, pada halaman pengaturan Inference hooks: dalam waktu sekitar satu menit, semua pemeriksaan berhenti dan tidak ada lagi yang dikirim ke server keamanan AI Anda; permintaan yang sudah berjalan diselesaikan dengan pengaturan lama. Halaman pengaturan tetap tersedia, jadi gunakan ini untuk menjeda penegakan selagi Anda mengerjakan server keamanan AI Anda.
* **Izinkan untuk organisasi Anda** dinonaktifkan, di pengaturan **Data dan privasi**: semua pemeriksaan berhenti, dan pengaturan Inference hooks tidak tersedia hingga Anda mengaktifkannya kembali. Konfigurasi endpoint, header kustom, dan signing secret Anda tetap tersimpan dalam kedua kasus; mengaktifkannya kembali akan memaksa **Terapkan keputusan** dalam keadaan nonaktif dan menghapus status pemutus sirkuit yang terpicu, jadi aktifkan kembali penegakan saat Anda siap.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Pemeriksaan file (beta)" href="https://platform.claude.com/docs/id/manage-claude/inference-hooks-file-checks">
    Apa yang dicakup pemeriksaan file.
  </Card>

  <Card title="Mengembangkan integrasi Inference hooks" href="https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint">
    Bangun server keamanan AI: skema permintaan dan putusan, verifikasi tanda tangan, serta semantik operasional.
  </Card>

  <Card title="Ikhtisar Inference hooks" href="https://platform.claude.com/docs/id/manage-claude/inference-hooks">
    Apa itu Inference hooks, cara kerja alur pertukaran putusan, dan apa saja yang dikirim ke server keamanan AI Anda.
  </Card>
</CardGroup>
