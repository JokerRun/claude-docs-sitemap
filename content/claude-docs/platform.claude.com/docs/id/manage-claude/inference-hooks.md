---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/inference-hooks
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: af545891cfa7fd36f2c111e148b29cffd9e6276684b3c3c6a5f05f97b2c0d5ef
---

---
title: Inference hooks
url: https://platform.claude.com/docs/id/manage-claude/inference-hooks
description: Kirim prompt dan panggilan alat yang diatur, serta, dalam beta, detail beberapa file yang diunggah, ke server keamanan AI organisasi Anda untuk mendapatkan putusan izinkan atau tolak sebelum Claude menindaklanjutinya.
---

<Note>
  Inference hooks hanya tersedia untuk organisasi Claude Enterprise. Mengonfigurasinya memerlukan izin `organization:manage` di claude.ai, yang hanya dimiliki oleh peran Pemilik dan Pemilik utama; lihat [Mengonfigurasi Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration).
</Note>

Inference hooks memungkinkan organisasi Claude Enterprise merutekan prompt yang diatur melalui “AI security server” (server keamanan AI), yaitu layanan HTTPS yang dioperasikan oleh organisasi atau vendor keamanannya, sebelum inferensi berjalan. Dalam beta, server juga dapat memeriksa beberapa file yang diunggah: detailnya dan, jika Pemilik mengaktifkan **Send file content**, seluruh file. Saat pengguna mengirimkan prompt, Anthropic mengirimkan transkrip percakapan ke server keamanan AI Anda dan menunggu putusan izinkan atau tolak; permintaan yang ditolak tidak pernah mencapai model. Tim keamanan dan kepatuhan menggunakan Inference hooks untuk menegakkan kebijakan data secara inline, dan pengembang membangun server keamanan AI yang mengevaluasi setiap permintaan.

Karena hook berjalan di server Anthropic, setelah permintaan meninggalkan klien dan sebelum model berjalan, hook ini berlaku secara seragam untuk setiap permintaan yang diatur, di semua produk Claude di organisasi Anda, tanpa perlu menginstal atau menerapkan apa pun di perangkat pengguna. [Pemeriksaan file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-file-checks), yang masih dalam beta, juga berjalan di server Anthropic, tetapi hanya mencakup sebagian unggahan di claude.ai.

Ada tiga event hook. `prompt` dipicu sekali untuk setiap permintaan inferensi yang diatur, sebelum inferensi dimulai. `tool_call` dipicu ketika respons Claude berisi panggilan alat, sebelum salah satunya berjalan, di organisasi yang mengaktifkan **Validate tool calls (validasi panggilan alat)**. Keduanya memerlukan **Check prompts and tool calls**, yang aktif secara default; lihat [Memilih apa yang diperiksa](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#choose-what-to-check). `file` dipicu untuk file yang dicakup oleh pemeriksaan file, sebelum file disimpan, di organisasi yang mengaktifkan **Check files**.

***

## Cara kerja Inference hooks

1. Pengguna mengirimkan prompt pada permukaan yang diatur.
2. Anthropic mengirimkan HTTPS `POST` ke endpoint server keamanan AI yang dikonfigurasi organisasi Anda. Body permintaan membawa transkrip percakapan, dan setiap permintaan ditandatangani sesuai spesifikasi [Standard Webhooks](https://www.standardwebhooks.com/) setelah organisasi Anda membuat signing secret-nya, sehingga server Anda dapat memverifikasi bahwa permintaan tersebut berasal dari Anthropic.
3. Server keamanan AI Anda mengevaluasi konten dan merespons dengan putusan dalam batas waktu putusan yang dikonfigurasi organisasi Anda (5 detik secara default).
4. Pada `allow`, inferensi berjalan normal. Pada `deny`, permintaan ditolak dan pengguna melihat pesan diblokir-oleh-kebijakan yang disusun dari dua bagian: alasan per permintaan yang diberikan server keamanan AI Anda di field `deny_reason` pada putusan, diikuti oleh pesan tetap yang dikonfigurasi administrator Anda (misalnya, siapa yang harus dihubungi atau di mana meminta pengecualian). Jika administrator Anda belum mengonfigurasinya, pesan default bawaan mengarahkan pengguna untuk menghubungi mereka. Setiap penolakan juga dicatat di [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) organisasi Anda.

Diagram berikut menelusuri satu contoh (permintaan Cowork di mana Claude juga memanggil alat O365) untuk mengilustrasikan bagian mana dari alur yang di-hook. Titik yang di-hook adalah langkah 1, 2, dan 3 pada diagram, yaitu saat prompt tiba, Claude memanggil alat, dan hasil alat kembali. Di setiap titik, server keamanan AI Anda mengembalikan putusan sebelum alur berlanjut. Langkah 2 hanya di-hook jika **Validate tool calls** aktif, dan satu putusannya mencakup semua panggilan alat dalam sebuah respons.

<Frame>
  ![Diagram alur: prompt, "tool call" (panggilan alat), dan "tool result" (hasil alat) masing-masing diperiksa oleh "AI security server" (server keamanan AI); "response" (respons) tidak diperiksa](https://platform.claude.com/docs/id/images/inference-hooks-flow-2.svg)

  * Alur yang di-hook, disorot
  * Alur yang disorot diperiksa oleh server keamanan Anda sebelum Inferensi Claude menggunakannya.
  * Keterangan
    * Disorot: di-hook. Dikirim ke server AI untuk validasi.
    * Abu-abu: saat ini tidak di-hook.
  * Komponen
    * Aplikasi / Harness Cowork
    * Inferensi Claude
      * Di-host Anthropic
    * Konektor MCP
      * O365
  * Langkah, secara berurutan
    * 1
      * Prompt
      * “Cari kalender saya untuk besok”
      * Di-hook: dari Aplikasi / Harness ke Inferensi Claude
    * 2 Panggilan alat
      * “Periksa kalender”
      * Baru
      * Memerlukan pengaturan panggilan alat
      * Di-hook: dari Inferensi Claude ke konektor MCP
    * 3
      * Hasil alat
      * “Kembalikan rapat”
      * Di-hook: dari konektor MCP ke Inferensi Claude
    * 4
      * Respons
      * “Jadwal untuk besok”
      * Saat ini tidak di-hook: dari Inferensi Claude ke Aplikasi / Harness
</Frame>

Putusan adalah objek JSON kecil: `{"action": "allow"}` memungkinkan permintaan dilanjutkan, dan penolakan membawa alasan yang ditampilkan kepada pengguna. Untuk skema putusan lengkap, lihat [Mengembalikan putusan](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#return-a-verdict).

Dalam frame prompt dan panggilan alat, server keamanan AI Anda dapat melihat teks pesan, panggilan alat beserta hasilnya, dan teks yang diekstrak dari lampiran. Frame ini tidak pernah memuat prompt sistem, byte file mentah, atau byte gambar mentah. Frame file memuat metadata dan label sensitivitas file, dan memuat seluruh file hanya jika Pemilik mengaktifkan **Send file content**.

Sistem Inference hooks tidak menyimpan salinan konten prompt atau respons sendiri. Sistem ini hanya menyimpan konfigurasi hook Anda dan metadata tentang aktivitas hook, seperti putusan, stempel waktu, dan pengidentifikasi permintaan. Produk Claude yang Anda gunakan menyimpan prompt dan respons berdasarkan aturan retensi datanya sendiri, baik hook aktif maupun tidak. Misalnya, pesan yang diblokir oleh hook di claude.ai tetap ada dalam percakapan.

Pemeriksaan file mengikuti aturan yang sama. Pemeriksaan file tidak menyimpan salinan file atau frame file-nya setelah putusan, dan catatan milik pemeriksaan file itu sendiri tidak memuat nama file, label, atau konten. Unggahan yang ditolak oleh pemeriksaan tidak disimpan.

Jika server keamanan AI Anda tidak dapat dijangkau, mengembalikan error, atau tidak merespons dalam batas waktu, pengaturan penanganan kegagalan organisasi Anda menentukan hasilnya: blokir permintaan, atau izinkan permintaan berlanjut tanpa inspeksi. Kegagalan berkelanjutan yang disebabkan oleh server Anda akan memicu circuit breaker. Anthropic kemudian berhenti menghubungi server Anda dan menerapkan pengaturan penanganan kegagalan Anda ke setiap permintaan. Breaker dapat direset secara otomatis saat server Anda kembali mengembalikan putusan; lihat [Circuit breaker](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#circuit-breaker).

Penegakan dapat diluncurkan sesuai kecepatan Anda, sehingga tidak ada yang harus diblokir pada hari pertama: “shadow mode” (mode bayangan) mengamati putusan pada lalu lintas langsung tanpa menindaklanjutinya, persentase peluncuran memeriksa sebagian permintaan sesuai proporsi yang Anda pilih, dan pengecualian hanya membebaskan anggota yang diatur ke **Peran khusus** dan diberi peran tertentu. Lihat [Mengonfigurasi Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration).

Untuk skema permintaan dan respons lengkap, verifikasi tanda tangan, dan detail operasional, lihat [Mengembangkan integrasi Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint).

***

## Melanjutkan percakapan setelah permintaan ditolak

Setiap permintaan menyertakan seluruh percakapan, sehingga pesan yang ditolak akan terkirim lagi bersama setiap pesan berikutnya. Jika server keamanan AI Anda mengevaluasi seluruh transkrip, permintaan-permintaan tersebut juga akan ditolak. Untuk melanjutkan, pengguna harus menghapus konten yang ditolak dari apa yang akan dikirim aplikasi berikutnya, termasuk file apa pun yang akan dibaca ulang oleh Claude.

Langkah-langkahnya bergantung pada aplikasi:

* **claude.ai, termasuk Claude Desktop dan aplikasi seluler.** Pengguna mengedit pesan yang ditolak atau pesan sebelumnya, alih-alih mengirim salinan yang sudah diperbaiki sebagai pesan baru. Di web dan di Claude Desktop, pengeditan akan mengirim ulang lampiran pesan kecuali pengguna menghapusnya. Memulai chat baru juga bisa menjadi solusi.
* **Claude Code.** Pengguna menjalankan `/rewind` dan memilih prompt yang pertama kali memasukkan konten tersebut. Jika diminta, pengguna memilih **Restore conversation**, lalu mengedit atau mengosongkan prompt yang kembali ke kolom input. Perintah `/clear` memulai dari awal. Lihat [Checkpointing](https://code.claude.com/docs/en/checkpointing).
* **Cowork.** Pengguna mengedit pesan yang ditolak jika pesan tersebut adalah pesan terakhirnya. Pengeditan akan mengirim ulang file yang dilampirkan, sedangkan **Restart from here** mengirim ulang seluruh pesan tanpa perubahan. Jika konten tersebut ada di dalam file atau pesan sebelumnya, pengguna memilih **Tugas baru**.
* **Claude Tag.** Di Slack, pengguna terlebih dahulu mengedit pesan yang ditolak, atau menghapusnya jika pesan tersebut berupa balasan. Setelah itu, pengguna mengirim `@Claude !restart` sebagai pesan tersendiri di tempat Claude sebelumnya menjawab, yaitu di thread tersebut atau di tingkat teratas channel. Sesi baru akan membaca ulang pesan-pesan yang masih ada di Slack, sehingga pengeditan atau penghapusan harus dilakukan lebih dulu. Lihat [perintah `!restart`](https://claude.com/docs/claude-tag/users/commands#restart-a-stuck-or-wrong-context-session).

***

## Kasus penggunaan

* **“Data loss prevention” (pencegahan kehilangan data), atau DLP.** Teruskan transkrip ke pemindai DLP Anda dan tolak prompt yang memuat materi yang diatur regulasi atau bersifat rahasia. Ini adalah penerapan yang paling umum.
* **Pemeriksaan label sensitivitas.** Izinkan atau tolak file yang diunggah berdasarkan label sensitivitas Microsoft Purview (label MIP), tanpa mengaktifkan **Send file content**. Lihat [Memeriksa label sensitivitas Microsoft Purview (label MIP) tanpa konten file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#check-labels-only).
* **Pengarsipan transkrip secara real-time.** Arsipkan setiap transkrip saat tiba dan selalu kembalikan `allow`. Cara ini menjadi alternatif berbasis push untuk polling [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api).
* **Telemetri prompt.** Ukur cara organisasi Anda menggunakan Claude, tepat pada saat penggunaan.
* **Mesin kebijakan.** Tegakkan aturan Anda sendiri sebelum inferensi, seperti allowlist model, pembatasan berbasis proyek, atau kontrol jam kerja.

***

## Keterbatasan saat ini

* Frame prompt dapat memuat metadata dan teks yang diekstrak dari lampiran, tanpa byte file atau gambar mentah. Jadi, pemeriksaan prompt tidak menginspeksi konten yang hanya berupa gambar, misalnya tangkapan layar dokumen.
* Pemeriksaan file tidak mencakup setiap unggahan atau setiap cara konten mencapai Claude; lihat [Apa yang tidak dicakup oleh pemeriksaan file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-file-checks#what-a-file-check-doesnt-cover).
* Transkrip mungkin hanya memuat bagian dokumen yang dibaca Claude sebagai teks.
* Prompt sistem tidak pernah dikirim. Konten yang diberikan pengguna di luar pesan, seperti preferensi tersimpan, instruksi proyek, dokumen proyek, atau kode yang dipilih, mungkin tidak diinspeksi.
* Putusan hanya berupa izinkan atau tolak. Penulisan ulang atau penyuntingan (redaksi) prompt tidak didukung.
* Organisasi Claude Platform (akses API melalui Platform) berada di luar cakupan.

***

## Ketersediaan

Inference hooks tersedia untuk organisasi Claude Enterprise. Mengonfigurasinya memerlukan izin `organization:manage`, yang hanya dimiliki oleh peran Pemilik dan Pemilik utama.

Satu hook mengatur percakapan di semua produk Claude di organisasi Claude Enterprise Anda, termasuk, namun tidak terbatas pada, claude.ai, Cowork, Claude Code, Claude for Microsoft 365, Claude Tag, dan Claude in Chrome, baik yang berjalan di web, di aplikasi desktop atau seluler, di CLI, maupun di Slack. Inference hooks tidak tersedia di Amazon Bedrock atau Google Cloud. Pemeriksaan file mencakup lebih sedikit dari ini; lihat [Apa yang dicakup oleh pemeriksaan file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-file-checks#what-a-file-check-covers).

Permintaan yang diatur adalah permintaan inferensi di balik percakapan atau sesi pengguna. Prompt sistem dan definisi alat tidak pernah disertakan dalam apa yang dikirim. Dalam mode suara, prompt dan panggilan alat juga dikirim ke endpoint Anda, meskipun sebagian kecil panggilan alat tidak dikirim, jadi jangan mengandalkan Inference hooks sebagai satu-satunya kontrol Anda untuk suara. Jika endpoint Anda menolak permintaan dalam mode suara, panggilan suara biasanya berakhir dengan pesan error umum, dan alasan penolakan Anda tidak ditampilkan.

Dengan **Validate tool calls** aktif, event `tool_call` mungkin tidak menyertakan panggilan ke beberapa alat milik claude.ai sendiri, seperti alat yang melakukan hal berikut:

* Mencantumkan, mencari, atau menyarankan konektor, plugin, atau skill
* Menyarankan untuk memulai riset atau mengaktifkan pencarian web
* Mencari alat lain
* Beralih ke model yang lebih besar
* Mengakhiri chat
* Memberi Claude waktu lokal pengguna
* Membaca chat lama dan memori tersimpan milik pengguna sendiri

Panggilan-panggilan ini beserta hasilnya tetap berada dalam percakapan, sehingga event `prompt` berikutnya dari percakapan tersebut, jika ada, akan menyertakannya.

Beberapa fitur yang dijalankan Anthropic untuk organisasi Anda melakukan pemanggilan model sendiri. Organisasi Anda melihat hasil pemanggilan tersebut tetapi tidak melihat transkripnya. Pemanggilan ini bukan permintaan yang diatur dan tidak dikirim ke endpoint Anda. Fitur-fitur tersebut meliputi:

* **Claude Approvals (beta).** [Claude Approvals](https://code.claude.com/docs/en/approvals) melakukan pemanggilan model untuk mengevaluasi pull request GitHub Anda, termasuk menjalankan [pengklasifikasi khusus](https://code.claude.com/docs/en/approvals-classifiers) yang didefinisikan oleh repositori Anda. Konten pull request, prompt pengklasifikasi, dan panggilan alat dalam pemanggilan ini tidak dikirim ke endpoint Anda.
* **Pemindaian Claude Security (beta).** [Claude Security](https://claude.com/product/claude-security) menjalankan pemindaian yang di-host pada repositori Anda yang terhubung. Sesi yang dibuka pengguna untuk memperbaiki temuan, serta plugin Claude Security di Claude Code, termasuk yang diatur.
* **Code Review (pratinjau riset).** [Code Review](https://code.claude.com/docs/en/code-review) menjalankan tinjauan pada pull request GitHub Anda. Tinjauan yang dijalankan pengguna secara lokal di Claude Code dengan `/code-review` termasuk yang diatur.
* **Laporan pintar.** Anthropic melakukan pemanggilan model untuk membangun [laporan pintar](https://support.claude.com/en/articles/16893491-get-started-with-smart-reports) organisasi Anda. Apa yang diketik atau diunggah pengguna saat membuat laporan termasuk yang diatur.

***

## Inference hooks dibandingkan dengan Compliance API

Kedua fitur ini melayani tim keamanan, hukum, dan kepatuhan di organisasi Claude Enterprise.

|  | Inference hooks | Compliance API |
| ----- | ----- | ----- |
| Kapan bertindak | Secara inline, sebelum inferensi berjalan | Setelah kejadian |
| Apa yang dilakukan | Mengizinkan atau menolak setiap permintaan yang diatur dan file yang dicakup secara real-time | Mengambil aktivitas, chat, file, proyek, transkrip sesi, dan pengguna untuk audit dan ekspor |
| Arah | Anthropic memanggil server keamanan AI Anda | Anda memanggil API Anthropic |

Gunakan Inference hooks untuk menghentikan permintaan sebelum mencapai model, dan [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) untuk mengaudit apa yang terjadi setelahnya.

***

## Di bagian ini

<CardGroup>
  <Card href="https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration" title="Mengonfigurasi Inference hooks">
    Izinkan Inference hooks untuk organisasi Anda, siapkan dan uji server keamanan AI Anda, pilih apa yang diperiksa dan cara kegagalan ditangani, dan tegakkan putusan.
  </Card>

  <Card href="https://platform.claude.com/docs/id/manage-claude/inference-hooks-file-checks" title="Pemeriksaan file (beta)">
    Periksa file yang diunggah anggota di claude.ai, dan pelajari apa yang dicakup dan tidak dicakup oleh pemeriksaan file.
  </Card>

  <Card href="https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint" title="Mengembangkan integrasi Inference hooks">
    Skema permintaan dan putusan, verifikasi tanda tangan, semantik operasional, dan pola integrasi untuk membangun server keamanan AI.
  </Card>
</CardGroup>
