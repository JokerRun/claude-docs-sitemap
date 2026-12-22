---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/roll-back
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 057c9d30f3eae386e036795821e0c2db3c14da5b7c0693bf2c0c26881e33718a
---

---
title: Melakukan rollback upgrade
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/roll-back
description: Kembalikan deployment Claude Managed Agents yang di-host sendiri ke rilis yang dijalankannya sebelum upgrade, dengan atau tanpa memulihkan cadangan database.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

## Siapa yang perlu melakukan rollback

Lakukan “rollback” (pembatalan ke versi sebelumnya) ketika upgrade Claude Managed Agents yang di-host sendiri menyebabkan masalah yang tidak dapat Anda perbaiki. Anda kembali dari rilis baru ke rilis lama, yaitu rilis yang Anda jalankan sebelumnya. Jika upgrade itu sendiri gagal, [atasi masalah upgrade](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#upgrades) terlebih dahulu, karena Anda mungkin dapat menyelesaikannya.

Jika Anda menggunakan workload authorization grants, baca [aturan rollback untuk grants](https://platform.claude.com/docs/id/managed-agents/self-hosted/workload-authorization-grants#if-you-roll-back-an-upgrade) sebelum melanjutkan. Rollback dapat menghilangkan kredensialnya atau mengembalikan akses yang telah Anda hapus.

## Memilih cara melakukan rollback

Anda tidak dapat membalikkan migrasi dari sebuah upgrade, sehingga cara Anda melakukan rollback bergantung pada apakah rilis lama dapat berjalan pada database yang telah dimigrasi.

| Metode | Gunakan ketika | Efek pada database Anda |
| ----- | ----- | ----- |
| **Deploy ulang** rilis lama | Rilis lama menerima database yang telah dimigrasi. | Anda mempertahankan setiap catatan. |
| **Pulihkan** cadangan Anda | Rilis lama menolak database yang telah dimigrasi. | Anda kehilangan semua yang ditulis sejak pencadangan dimulai. |

Jika Anda tidak yakin, coba deploy ulang. Rilis lama yang menolak database akan membiarkannya tidak berubah, sehingga Anda masih dapat melakukan pemulihan.

<Warning>
  Jika Anda men-deploy ulang 0.16.x atau yang lebih lama, sesi yang dilayani oleh rilis baru dapat [gagal atau berakhir setelah rollback](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#sessions-fail-after-rollback) dan dapat kehilangan file `/workspace`-nya.
</Warning>

Jika sandbox Anda berjalan di Google Kubernetes Engine (GKE), kembalilah ke 0.16.x atau yang lebih lama hanya jika cluster masih menggunakan GKE 1.35. Hal ini berlaku untuk metode mana pun yang Anda gunakan.

Rilis 0.18.0 dan yang lebih lama menolak database setelah salah satu dari peristiwa berikut:

* Sebuah agen telah memulai run [alur kerja dinamis](https://platform.claude.com/docs/id/managed-agents/self-hosted/dynamic-workflows), bahkan yang gagal sekalipun. Untuk mencegah run pertama, [atur `workflows.enabled` ke `false`](https://platform.claude.com/docs/id/managed-agents/self-hosted/dynamic-workflows#turn-off) sekarang.
* Semua server Anda pernah memiliki pengaturan `skills.store` pada saat yang sama, meskipun Anda menghapusnya kemudian.

Rilis 0.17.0 dan yang lebih lama dapat menolak beta `self-hosted-2026-12-01`. Jika Anda kembali ke salah satunya, hapus beta tersebut dari klien Anda selagi klien tersebut dihentikan.

Periksa `CHANGELOG.md` di arsip baru untuk pekerjaan tambahan yang diperlukan untuk kembali dari setiap rilis. Tambahkan pekerjaan tersebut ke dua langkah berikutnya, yang digunakan oleh kedua metode.

## Menyiapkan file rilis lama

Jika Anda telah menambahkan pengaturan sejak upgrade, cari langkah rollback untuk masing-masing pengaturan di [dokumentasi dalam arsip baru](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start). Anda harus membatalkan beberapa di antaranya, seperti TLS untuk egress gateway, selagi rilis baru masih berjalan. Catat apa yang Anda batalkan.

Server lama tidak dapat dimulai dengan pengaturan dari rilis yang lebih baru, jadi kembalilah ke file yang dimilikinya sebelum upgrade:

<Tabs>
  <Tab title="Kubernetes">
    1. Simpan salinan file values rilis baru, karena mengulangi upgrade akan menimpanya.
    2. Letakkan file values server lama dan setiap file values sandbox lama di direktori teratas arsip rilis lama.
  </Tab>

  <Tab title="Docker Compose">
    1. Simpan salinan `.env` dan `compose.config.yaml` dari direktori Compose baru. Mengulangi upgrade akan menimpanya, dan file tersebut mungkin menyimpan satu-satunya salinan rahasia Anda.
    2. Buka kedua file yang sama di direktori Compose lama, tempat stack berjalan sebelum upgrade.
  </Tab>
</Tabs>

File lama dapat mengembalikan akses yang kemudian Anda cabut, jadi ulangi perubahan berikut di dalamnya:

* **Penerbit sign-in:** Ganti `auth.issuers` dengan nilainya saat ini. Jika tidak, seseorang mungkin dapat menyamar sebagai orang lain.
* **Akses yang dihapus:** Hapus akses apa pun yang tidak diizinkan oleh file baru, seperti peran grup atau host yang diizinkan.
* **Kredensial yang diganti:** Perbarui setiap kredensial yang Anda ganti selama atau setelah upgrade.
* **Egress gateway:** Jika Anda mengaktifkannya setelah upgrade, aktifkan juga di sini. Jika tidak, sandbox akan mendapatkan kembali akses jaringan sebelumnya.

Sesi yang telah melampaui batas rilis lama akan berakhir secara permanen pada giliran berikutnya, jadi bawa juga batas-batas berikut:

* **Memori server:** Terapkan kembali batas memori apa pun yang dimiliki server Anda saat ini. Atur di `server.resources.limits.memory` (Kubernetes) atau pada layanan server di `docker-compose.yml` lama (Docker Compose).
* **Ukuran sesi:** Jika Anda menaikkan `limits.max_event_read_bytes` atau `limits.max_model_request_bytes`, salin nilainya. Lewati ini untuk 0.16.x atau yang lebih lama, yang tidak dapat dimulai dengan salah satu pengaturan tersebut.

Rilis 0.18.0 dan yang lebih lama juga dapat memerlukan perubahan di luar file tersebut:

* **Batas akses:** Rilis tersebut mengabaikan daftar host milik environment sendiri dan setiap perubahan pada apa yang boleh dilakukan suatu peran. Terapkan batasan tersebut di firewall atau penyedia identitas Anda.
* **Layanan otorisasi Anda sendiri:** Rilis tersebut menanyakan tentang suatu sumber daya secara utuh, seperti memory store, dan tidak pernah tentang bagian-bagiannya. Jika aturan Anda hanya menolak salah satu bagiannya, tolak sumber daya tersebut secara utuh sebelum Anda melakukan rollback.
* **PgBouncer:** Rilis tersebut dapat macet di belakang PgBouncer 1.26 atau yang lebih baru dalam mode transaksi, jadi [keluar dari mode transaksi](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#pgbouncer).

## Mematikan pembersihan idle

“Idle cleanup” (pembersihan idle) menghapus file `/workspace` sebuah sesi setelah sesi tersebut idle selama waktu yang ditentukan. Pada 0.17.x atau yang lebih lama dan setelah pemulihan apa pun, fitur ini dapat menghapus file yang masih Anda perlukan.

Matikan fitur ini untuk setiap rollback, karena deploy ulang dapat berakhir dengan pemulihan. Ubah file kedua rilis agar fitur ini tetap mati, rilis mana pun yang Anda jalankan.

<Tabs>
  <Tab title="Kubernetes">
    Catat nilai `dispatcher.retentionDays` apa pun di file values sandbox baru. Kemudian, ubah menjadi `0` di setiap file lama dan baru yang mengaturnya.
  </Tab>

  <Tab title="Docker Compose">
    Catat nilai `CMA_SANDBOX_WORKSPACE_KEEP` apa pun di `.env` baru. Kemudian, atur `CMA_SANDBOX_WORKSPACE_KEEP=0` di kedua file `.env`, yang aman pada rilis tanpa pembersihan idle. Tambahkan baris tersebut jika belum ada, karena batas default-nya adalah 7 hari.
  </Tab>
</Tabs>

**Jika Anda melakukan pemulihan, lanjutkan dengan [Memulihkan cadangan database](https://platform.claude.com/docs/id/managed-agents/self-hosted/restore-a-backup).** Jika Anda melakukan deploy ulang, lanjutkan ke langkah berikutnya.

## Berhenti menggunakan apa yang tidak dimiliki rilis lama

Jika Anda telah menggunakan salah satu fitur berikut di 0.20.0, lakukan perubahan berikut selagi rilis tersebut masih berjalan:

* **Advisor:** Hapus [advisor sesi](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#give-the-session-an-advisor) dari setiap agen yang memilikinya. Rilis lama tidak dapat memulai sesi untuk agen-agen tersebut.
* **Sesi Claude Haiku 4.5 yang panjang:** Sebelum Anda kembali ke 0.16.x atau yang lebih lama, selesaikan tugas apa pun yang Anda perlukan dari sesi-sesi ini. Pada rilis tersebut, sesi dengan riwayat lebih dari 200.000 token akan berakhir secara permanen pada giliran berikutnya.
* **Tipe `multiagent_20261001`:** Ubah tipe `multiagent` agen menjadi `coordinator`, atau rilis lama akan menolak sesinya atau menghapus subagennya. Jika agen tidak memiliki subagen, hapus `multiagent` sebagai gantinya.
* **Alat asinkron:** Biarkan setiap sesi yang menggunakan alat asinkron selesai, lalu arsipkan. Giliran-gilirannya dapat gagal pada rilis lama.
* **Files API:** Berhenti memberikan pekerjaan kepada agen, biarkan sesi selesai, dan [unduh output](https://platform.claude.com/docs/id/managed-agents/self-hosted/files#download-outputs) yang Anda perlukan, karena rilis lama tidak dapat menyajikannya. Kemudian, minta klien berhenti mengirim beta `self-hosted-files-2026-12-09`, yang dapat ditolak oleh rilis lama.

Anda dapat membiarkan [deployment terjadwal](https://platform.claude.com/docs/id/managed-agents/self-hosted/scheduled-deployments) apa adanya, tetapi deployment tersebut tidak berjalan sampai Anda melakukan upgrade lagi.

## Men-deploy ulang rilis lama

Rencanakan waktu henti. Hentikan klien Anda dan biarkan sesi yang sedang berjalan selesai jika memungkinkan. Kemudian, hentikan worker apa pun yang Anda jalankan sendiri.

Jika rilis lama adalah 0.16.x atau yang lebih lama, [salin file yang Anda perlukan](https://platform.claude.com/docs/id/managed-agents/self-hosted/restore-a-backup#copy-files) sekarang, karena sesi dapat kehilangannya saat rilis tersebut dimulai. Anda dapat [memulihkan file tersebut hanya di Docker Compose](https://platform.claude.com/docs/id/managed-agents/self-hosted/roll-back#files-missing).

<Tabs>
  <Tab title="Kubernetes">
    Pertama, atur `server.resources.limits.memory` di file values server lama ke batas yang Anda jalankan sekarang, yaitu `6Gi` kecuali Anda mengubahnya. Dengan batas 4 GiB dari chart lama, sesi yang memiliki thread lebih besar dari 512 MiB akan berakhir secara permanen.

    Jika alat seperti Argo CD mengelola deployment Anda, nonaktifkan sinkronisasi otomatisnya, atau alat tersebut dapat membatalkan perubahan Anda dan memulai ulang apa yang Anda hentikan. Biarkan tetap nonaktif hingga semuanya berjalan kembali dan sumber alat tersebut sesuai dengan apa yang Anda deploy.

    Atur `$server` ke nama Deployment server Anda:

    ```bash
    server=$(kubectl -n cma-server get deployment -l anthropic.com/role=server -o jsonpath='{.items[*].metadata.name}')
    echo "$server"
    ```

    Jika output kosong, periksa apakah `kubectl` mengarah ke cluster yang benar.

    Kemudian, ganti rilis baru dengan rilis lama:

    1. Hentikan dispatcher, yang mengelola sandbox, dan akhiri pod sandbox. Untuk setiap environment, jalankan perintah berikut dengan namespace-nya setelah `-n`:

       ```bash
       kubectl -n cma scale deployment cma-dispatcher --replicas=0
       kubectl -n cma wait --for=delete pod -l anthropic.com/role=dispatcher \
         --field-selector=status.phase=Running --timeout=2m
       kubectl -n cma delete pod -l anthropic.com/role=sandbox
       ```

    2. Hentikan server Anda:

       ```bash
       kubectl -n cma-server scale deployment/$server --replicas=0
       kubectl -n cma-server wait --for=delete pod -l anthropic.com/role=server --timeout=90s
       ```

    3. Di terminal kedua, deploy chart server dari direktori teratas arsip lama.

       Jika Anda menggunakan autoscaling, `helm upgrade` yang biasa tidak akan memulai server yang dihentikan. Untuk memulainya, ikuti dua langkah di [Server dengan autoscaling](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#autoscaling).

       ```bash
       helm upgrade cma-server kubernetes/server/chart --namespace cma-server -f cma-server-values.yaml --wait
       ```

    4. Selagi Helm menunggu, baca log migrasi di terminal pertama Anda. Log dari migrasi yang gagal akan hilang, jadi ulangi langkah 3 jika Anda melewatkannya.

       ```bash
       kubectl -n cma-server logs job/$server-migrate
       ```

       Log yang benar menampilkan nomor rilis lama setelah `binary:`. Jika Anda melihat nomor rilis baru, jalankan perintah lagi.

       Jika log berisi `cannot downgrade`, tunggu hingga Helm gagal. Kemudian, lewati sisa halaman ini dan [pulihkan cadangan database](https://platform.claude.com/docs/id/managed-agents/self-hosted/restore-a-backup).

    5. Setelah Helm berhasil, deploy chart sandbox di terminal kedua. Jalankan perintah ini untuk setiap environment dengan nama rilis Helm, namespace, dan file values sandbox miliknya sendiri:

       ```bash
       helm upgrade cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
       ```
  </Tab>

  <Tab title="Docker Compose">
    Siapkan terminal tempat Anda menjalankan perintah Compose:

    * Jalankan `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`. Jika tidak, Compose akan meneruskan nilai-nilai variabel tersebut ke server Anda, yang menggunakannya untuk panggilan model.
    * Jika stack Anda menggunakan file Compose tambahan, cantumkan setiap file dalam `COMPOSE_FILE`, termasuk `docker-compose.yml` dan `docker-compose.override.yml` jika ada. Misalnya, jalankan `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`.
    * Jika stack Anda memiliki nama proyek kustom, ekspor nama tersebut sebagai `COMPOSE_PROJECT_NAME`.

    Kemudian, ganti stack baru dengan stack lama:

    1. Jalankan `unset CMA_SANDBOX_WORKSPACE_KEEP`, karena nilai di terminal Anda menimpa `0` di `.env`.

    2. Biarkan sandbox yang idle menyimpan file memory store-nya. Tunggu 1 menit lebih lama dari `CMA_SANDBOX_MAX_IDLE` di `.env` baru. Secara default, waktu tunggunya adalah 2 menit.

    3. Di direktori Compose baru, hentikan sandbox lalu sisa stack:

       ```bash
       docker compose stop sandbox
       docker compose down
       ```

    4. Di direktori Compose lama, mulai stack. Perintah ini menunggu hingga server siap.

       ```bash
       docker compose up --build -d
       ```

       Jika gagal, jalankan `docker compose logs`. Jika log berisi `cannot downgrade`, berhenti di sini dan [pulihkan cadangan database](https://platform.claude.com/docs/id/managed-agents/self-hosted/restore-a-backup).
  </Tab>
</Tabs>

## Memeriksa hasilnya

Mulai ulang port-forward dan worker apa pun yang Anda hentikan. Kemudian, [mulai sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api#start-a-session) dan minta agen untuk menjalankan perintah. Jika perintah berjalan, mulai kembali klien Anda. Jika pemeriksaan ini atau langkah sebelumnya gagal, [atasi masalah deployment Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting).

## Mengaktifkan kembali pembersihan idle nanti

Selama pembersihan idle dimatikan, sesi yang idle tetap menyimpan filenya, jadi pantau ruang disk Anda. Biarkan fitur ini mati selama salah satu kondisi berikut berlaku:

* **Anda menjalankan 0.17.x atau yang lebih lama:** Tunggu hingga Anda melakukan upgrade lagi.
* **Anda baru saja memulihkan cadangan:** Tunggu hingga batas idle Anda yang biasa, seperti 7 hari, telah berlalu sejak pemulihan.

<Warning>
  Hari-hari selama pembersihan dimatikan dihitung sebagai waktu idle. Dalam beberapa menit setelah menerapkan batas tersebut, Anda dapat kehilangan file `/workspace` dari setiap sesi yang telah melewatinya.
</Warning>

Jika tidak ada kondisi yang berlaku, [salin file yang ingin Anda simpan](https://platform.claude.com/docs/id/managed-agents/self-hosted/restore-a-backup#copy-files). Kemudian, kembalikan batas Anda:

<Tabs>
  <Tab title="Kubernetes">
    Di file values sandbox rilis yang sedang berjalan, atur `dispatcher.retentionDays` ke nilai-nilai yang Anda catat. Untuk menerapkannya, jalankan `helm upgrade` chart sandbox untuk setiap environment dari arsip rilis tersebut.
  </Tab>

  <Tab title="Docker Compose">
    Siapkan terminal tempat Anda menjalankan perintah Compose:

    * Jalankan `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`. Jika tidak, Compose akan meneruskan nilai-nilai variabel tersebut ke server Anda, yang menggunakannya untuk panggilan model.
    * Jika stack Anda menggunakan file Compose tambahan, cantumkan setiap file dalam `COMPOSE_FILE`, termasuk `docker-compose.yml` dan `docker-compose.override.yml` jika ada. Misalnya, jalankan `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`.
    * Jika stack Anda memiliki nama proyek kustom, ekspor nama tersebut sebagai `COMPOSE_PROJECT_NAME`.

    Kemudian, ubah batasnya dan terapkan:

    1. Di `.env` rilis yang sedang berjalan, atur `CMA_SANDBOX_WORKSPACE_KEEP` ke nilai yang Anda catat. Jika Anda menambahkan baris tersebut, hapus baris itu sebagai gantinya.
    2. Tunggu hingga tidak ada sesi yang berjalan, karena perintah berikutnya menghentikan sandbox yang sedang berjalan.
    3. Di direktori Compose rilis tersebut, jalankan `docker compose up --build -d`.
  </Tab>
</Tabs>

## Memulihkan file di Docker Compose

Rilis 0.16.x dan yang lebih lama tidak me-mount volume sesi. File sebelumnya tidak ada di `/workspace`, dan file baru hanya bertahan hingga sandbox berhenti. Volume tersebut masih ada di disk, sehingga Anda dapat [menyalin file tersebut](https://platform.claude.com/docs/id/managed-agents/self-hosted/restore-a-backup#copy-files).

<Warning>
  Sebelum Anda melakukan upgrade lagi, salin volume milik sesi yang telah diarsipkan, dihapus, atau hilang dalam pemulihan. Upgrade akan menghapus volume tersebut, bahkan ketika pembersihan idle dimatikan.
</Warning>

Untuk sesi lainnya, melakukan upgrade lagi akan mengembalikan file ke `/workspace` seperti sebelum rollback.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Memulihkan cadangan database" icon="stack" href="https://platform.claude.com/docs/id/managed-agents/self-hosted/restore-a-backup">
    Selesaikan rollback ketika rilis lama menolak database Anda.
  </Card>

  <Card title="Meningkatkan Claude Managed Agents yang di-host sendiri" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade">
    Lakukan upgrade lagi setelah Anda memperbaiki masalahnya.
  </Card>
</CardGroup>
