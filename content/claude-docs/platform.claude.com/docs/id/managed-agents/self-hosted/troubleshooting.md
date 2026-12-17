---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: a49e0c7bcc64b011f8bc104477a20f585bc19e556620aafa6c4718f083e071a3
---

---
title: Pemecahan masalah Claude Managed Agents yang di-host sendiri
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting
description: Perbaiki peningkatan versi dan rollback yang gagal, sesi yang macet, serta alat yang hilang di Claude Managed Agents yang di-host sendiri.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Kecuali Anda sedang berada di tengah proses peningkatan versi atau rollback, pertama-tama pastikan bahwa Anda [menjalankan rilis terbaru](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade) dari Claude Managed Agents yang di-host sendiri. Jika Anda masih dalam tahap penyiapan, mulailah dengan [pemecahan masalah quickstart](https://platform.claude.com/docs/id/managed-agents/self-hosted/quickstart#troubleshooting) atau [perbaikan untuk proses masuk yang gagal](https://platform.claude.com/docs/id/managed-agents/self-hosted/configure#if-sign-in-fails).

## Membaca log

Log migrasi mencakup perubahan skema database yang berjalan sebelum server Anda dimulai. Log server mencakup apa yang terjadi setelahnya.

<Tabs>
  <Tab title="Kubernetes">
    Atur `$server` ke nama Deployment server Anda:

    ```bash
    server=$(kubectl -n cma-server get deployment -l anthropic.com/role=server -o jsonpath='{.items[*].metadata.name}')
    echo "$server"
    ```

    Jika output kosong, periksa apakah `kubectl` mengarah ke cluster yang benar.

    Di terminal yang sama, cetak log migrasi dan bagian akhir log setiap server:

    ```bash
    kubectl -n cma-server logs job/$server-migrate
    kubectl -n cma-server logs -l anthropic.com/role=server --prefix --tail=20
    ```

    Untuk menelusuri seluruh log server, gunakan `--tail=-1` sebagai gantinya.

    Selama peningkatan versi atau rollback, baca log migrasi saat `helm upgrade` masih menunggu. Log tersebut dapat hilang ketika Job migrasi berhenti mencoba ulang.
  </Tab>

  <Tab title="Docker Compose">
    Di direktori Compose, tempat `docker-compose.yml` berada, cetak kedua log:

    ```bash
    docker compose logs migrate cma-server
    ```
  </Tab>
</Tabs>

## Peningkatan versi

Ketika peningkatan versi gagal, [baca log](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#read-the-logs), perbaiki penyebabnya, dan [jalankan rilis baru](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#start-the-new-release) lagi. Migrasi aman untuk diulang. Jika log-nya sudah hilang di Kubernetes, jalankan ulang `helm upgrade` dan baca log saat Helm menunggu.

### `helm upgrade` macet atau kehabisan waktu

Periksa migrasi sebelum Anda menjalankan `helm upgrade` lagi. Job-nya tetap berjalan setelah Helm kehabisan waktu, dan percobaan lain akan memulai ulang pembangunan indeks yang belum selesai.

[Baca log](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#read-the-logs) lalu periksa status Job dengan `kubectl -n cma-server get job $server-migrate` di terminal yang sama. Jika log tidak menunjukkan masalah, database yang besar mungkin hanya memerlukan lebih banyak waktu. Tunggu hingga Job selesai lalu jalankan `helm upgrade` lagi.

Jika log migrasi berulang kali menampilkan `a migration still waits for {lock}` atau `the database ended a migration's wait for {lock}`, transaksi lain sedang memblokir migrasi. Biarkan transaksi tersebut selesai jika memungkinkan, karena mengakhirinya akan membuang pekerjaannya yang belum di-commit.

Untuk mengakhirinya, jalankan `SELECT pg_terminate_backend(<pid>);` dengan `pid` dari baris log tersebut. Jika baris tersebut tidak memilikinya, dapatkan dari `pg_blocking_pids(pid)` pada baris migrasi yang sedang menunggu di `pg_stat_activity`. Setelah Job selesai atau gagal, jalankan `helm upgrade` lagi.

### Log menampilkan `servers of another release are still running`

Ulangi peningkatan versi dari [Menghentikan pekerjaan yang berjalan](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#run-the-upgrade) dan pastikan setiap server berhenti. Jika sebuah server tidak dimatikan dengan bersih, tunggu 20 detik, karena server tersebut dianggap masih berjalan hingga saat itu. Migrasi yang ditolak membuat database Anda tidak berubah.

### Log menampilkan `has invalid keys`

Hapus pengaturan yang disebutkan dalam pesan dan jalankan perintah yang sama lagi. Pesan seperti `'server' has invalid keys: {setting}` berarti rilis yang Anda mulai tidak memiliki pengaturan tersebut. Di Kubernetes, pengaturan berada di bawah `server.config` dalam file values server.

### Helm melaporkan konflik pada `.spec.replicas`

Jika `.spec.replicas` adalah satu-satunya field yang berkonflik, jalankan perintah yang sama lagi dengan `--force-conflicts`. Konflik tersebut berarti sesuatu selain Helm yang terakhir mengubah jumlah replika.

### Compose menyatakan bahwa `CMA_PG_USER` tidak ada

Jalankan `keep-names.sh` lagi untuk mencatat nama database dan volume Anda di `.env`. Tanpa nama-nama tersebut, Compose berhenti dengan `required variable CMA_PG_USER is missing a value`.

<Warning>
  Selama peningkatan versi, jangan menambahkan `CMA_PG_USER` secara manual. Dengan hanya variabel tersebut, stack dimulai dengan database kosong.
</Warning>

Untuk mencatat nama-nama tersebut, gunakan terminal yang disiapkan seperti di [Menyiapkan rilis baru](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#before-you-upgrade):

1. Masuk ke direktori Compose lama dan jalankan `docker compose up -d`, karena skrip membaca container lama.

2. Jalankan skrip dan timpa `.env` yang baru dengan hasilnya. Ganti `<new-directory>` dengan path lengkap direktori Compose yang baru:

   ```bash
   sh "<new-directory>/keep-names.sh" && cp .env "<new-directory>/"
   ```

3. Jika skrip gagal atau tidak berjalan pada percobaan pertama, jalankan juga `cp compose.config.yaml "<new-directory>/"`. Tanpa file pengaturan Anda, server dimulai dengan pengaturan default tanpa peringatan.

4. Ulangi suntingan Anda untuk rilis baru di setiap file yang Anda timpa.

5. Dari direktori Compose lama, lanjutkan dengan [Menjalankan rilis baru](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#start-the-new-release), yang terlebih dahulu menghentikan stack lama.

## Rollback dan pemulihan

### Log menampilkan `sealed under a different encryption key`

Berikan server lama kunci dari rotasi kunci enkripsi Anda dan mulai lagi. Atur variabel-variabel ini di Secret `cma-server-keys` (Kubernetes) atau `.env` lama (Docker Compose):

* **`CMA_STORE__CREDENTIALS_ENCRYPTION_KEY`:** Gunakan kunci enkripsi terbaru Anda.
* **`CMA_STORE__CREDENTIALS_ENCRYPTION_KEYS_RETIRING`:** Untuk deploy ulang, gunakan nilai dari rilis baru jika ada. Untuk pemulihan, gunakan kunci enkripsi yang dimiliki server Anda saat Anda membuat cadangan.

### Log Compose menampilkan `no encryption key is configured`

Berikan rilis lama kunci enkripsi yang Anda tambahkan selama peningkatan versi. Server yang memiliki kunci tidak dapat menggunakan secret yang tidak terenkripsi, sehingga langkah-langkah ini juga mengenkripsi secret yang tersisa:

1. Salin baris `CMA_STORE__CREDENTIALS_ENCRYPTION_KEY` dari `.env` yang baru ke yang lama.

2. Di direktori Compose lama, jalankan `docker compose down`.

3. Di direktori Compose baru, mulai server dan enkripsi secret:

   ```bash
   docker compose up --build -d cma-server
   docker compose exec cma-server sh -ec '
     case "$(uname -m)" in x86_64) plat=linux_amd64 ;; aarch64) plat=linux_arm64 ;; esac
     exec "/opt/cma-server/bin/$plat/cma-server" reseal -config /etc/cma-server/config.yaml'
   ```

4. [Deploy ulang rilis lama](https://platform.claude.com/docs/id/managed-agents/self-hosted/roll-back#deploy-the-old-release-again).

### `helm upgrade` gagal meskipun server sudah siap

Periksa apakah Anda perlu mengganti kunci environment. Setelah server dimulai, sebuah Job memeriksa kunci setiap environment terhadap database. Kunci yang dibuat setelah pencadangan tidak ada di database yang dipulihkan, sehingga Job gagal.

Untuk memastikan penyebabnya dan mengganti kunci, ikuti langkah-langkah berikut:

1. Di terminal kedua, atur `$server` seperti di [Membaca log](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#read-the-logs).
2. Jalankan `helm upgrade` server lagi. Sambil menunggu, jalankan `kubectl -n cma-server logs job/$server-environment-<environment-name>` di terminal kedua. Ambil nama dari `environments` di file values server Anda.
3. Jika log menampilkan `Secret {namespace}/{name} records key {key}`, hapus Secret tersebut dengan `kubectl -n <namespace> delete secret <name>`. Jika log menunjukkan error lain, pertahankan Secret dan perbaiki error tersebut sebagai gantinya.
4. Jalankan `helm upgrade` server sekali lagi. Perintah ini membuat ulang Secret yang dihapus dengan kunci environment baru.

## Sesi dan alat

### Sesi macet pada pemanggilan alat

Periksa bahwa sebuah worker, yaitu proses yang menjalankan alat seperti `bash`, sedang melakukan polling pada environment sesi. Tanpa worker, Claude tetap membalas, tetapi sesi menunggu tanpa error pada pemanggilan pertama yang memerlukan worker. Sesi berlanjut ketika worker menjalankan pemanggilan tersebut.

Sesi juga macet ketika [memory store-nya gagal di-mount](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-operations#memory-stores-fail-to-mount).

### Alat MCP milik agen hilang

Hubungkan kembali server MCP, karena sesi tetap berlanjut tanpa alat dari server yang tidak dapat dijangkaunya:

1. Perbaiki [kegagalan koneksi atau autentikasi](https://platform.claude.com/docs/id/managed-agents/mcp-connector#handle-connection-and-authentication-failures). Untuk server MCP di dalam jaringan Anda, periksa bahwa server Anda diizinkan untuk [menjangkau alamat pribadi](https://platform.claude.com/docs/id/managed-agents/self-hosted/mcp-servers#private-addresses).
2. Kirim pesan ke sesi. Server Anda mencoba ulang sebagian besar koneksi yang gagal pada setiap giliran.
3. Jika alat masih hilang, mulai sesi baru, karena server Anda tidak pernah mencoba ulang beberapa kegagalan. Setelah error `401`, berikan sesi baru sebuah vault yang menyimpan kredensial server MCP.

### Repositori tidak ada di sandbox

Cari event `session.error` di sesi dan perbaiki penyebab yang disebutkannya. Clone yang gagal menghasilkan event tersebut.

Jika tidak ada error dan Anda [membangun image sandbox sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api#build-your-own-sandbox-image), periksa bahwa image tersebut menjalankan `cma-with-repositories` sebelum worker. Skrip tersebut meng-clone repositori sesi.

### Agen dengan alat web ditolak

Ubah agen agar sesuai dengan pengaturan `web_tools` server Anda atau ubah pengaturan tersebut. Hingga keduanya sesuai, menyimpan agen atau memulai sesi dengannya akan mengembalikan error `400`. Bagian akhir pesan menunjukkan penyebabnya:

* **Alat web dinonaktifkan:** Pesan diakhiri dengan frasa seperti `web_search is turned off`. [Aktifkan alat web](https://platform.claude.com/docs/id/managed-agents/self-hosted/web-tools#turn-on-web-tools) atau atur `"enabled": false` di entri agen untuk alat tersebut.
* **Agen melampaui batas Anda:** Pesan menyebutkan domain yang tidak diizinkan atau ukuran konten maksimum. Perbarui agen agar tetap berada dalam [batas atas apa yang dapat dibaca agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/web-tools#limit-web-tools).

### `web_fetch` menolak URL

Jika error alat tersebut adalah `url_not_in_prior_context`, minta klien Anda mengirim URL dalam pesan pengguna. Alat ini hanya mengambil [URL dari sumber tertentu](https://platform.claude.com/docs/id/managed-agents/self-hosted/web-tools#considerations).

Jika pengambilan masih gagal, periksa apakah halaman dialihkan ke situs lain. Jika ya, kirim URL akhir sebagai gantinya.

### Deployment terjadwal berhenti memulai sesi

[Periksa run deployment terjadwal](https://platform.claude.com/docs/id/managed-agents/self-hosted/scheduled-deployments#check-runs) untuk menemukan error. Perbaikannya bergantung pada status deployment terjadwal:

* **Dijeda:** Minta pembuatnya memperbaiki error dan melanjutkannya kembali. Server Anda menjedanya ketika sesuatu yang digunakannya, seperti environment atau vault, diarsipkan atau hilang. Host server MCP yang diblokir memiliki efek yang sama.
* **Diarsipkan:** Buat deployment terjadwal lain dengan agen yang aktif. Server Anda mengarsipkan deployment terjadwal yang agennya diarsipkan.
* **Aktif:** Perbaiki error yang dilaporkan oleh run. Jadwal tetap berlanjut, tetapi setiap run gagal hingga Anda memperbaikinya.

Jika tidak ada error, periksa penyebab berikut:

* **Server Anda sibuk atau mati:** Hal ini menyebabkan [run yang terlambat dan dilewati](https://platform.claude.com/docs/id/managed-agents/self-hosted/scheduled-deployments#late-and-skipped-runs).
* **Anda menggunakan layanan otorisasi Anda sendiri:** Jadwal tidak berjalan di server seperti itu.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Melakukan rollback upgrade" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/managed-agents/self-hosted/roll-back">
    Kembali ke rilis lama jika Anda tidak dapat memperbaiki rilis yang baru.
  </Card>

  <Card title="Perbedaan dari layanan yang di-hosting" icon="arrows-left-right" href="https://platform.claude.com/docs/id/managed-agents/self-hosted/differences">
    Periksa apakah suatu fitur bekerja secara berbeda di server Anda.
  </Card>
</CardGroup>
