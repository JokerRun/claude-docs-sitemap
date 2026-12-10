---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/keep-a-pause-through-a-database-restore
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: 9a4d5229cae29a5cc7b0abacb82c595080b6d07464c3f7d5c3e6d3e7308f8755
---

---
title: Mempertahankan jeda selama pemulihan database
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/keep-a-pause-through-a-database-restore
description: Pelajari cara menjaga agen tetap dijeda saat Anda memulihkan database server Claude Managed Agents yang di-host sendiri.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Pemulihan membatalkan setiap jeda, penghentian paksa, pengarsipan, dan penghapusan yang terjadi setelah cadangan dibuat. Cegah sandbox dimulai hingga Anda mengulanginya.

Halaman ini mencakup rilis yang sama dengan [Menjeda agen di server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#pause-the-agent).

## Sebelum Anda memulai

Anda memerlukan kredensial administrator dan terminal, yang disiapkan seperti untuk [menjeda agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#before-you-begin).

## Mempertahankan jeda

Langkah-langkah ini memulihkan cadangan Anda dan menjeda kembali agen sebelum sandbox apa pun dimulai:

<Steps>
  <Step title="Hentikan apa yang memulai pekerjaan, dan cantumkan agen yang dijeda">
    Sebelum pemulihan, hentikan worker Anda sendiri, aplikasi yang memanggil server, dan apa pun yang memulai sandbox. Di Docker Compose, hentikan layanan `sandbox`. Di Kubernetes, skalakan setiap Deployment `cma-dispatcher` ke 0. Pod tetap berjalan, jadi [hentikan setiap sandbox](https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox) yang Anda curigai.

    Terakhir, baca setiap halaman [`GET /v1/agents?include_archived=true`](https://platform.claude.com/docs/id/api/beta/agents/list) di server Anda sebagai administrator, dan catat setiap agen yang memiliki `status`. Jika tidak ada server yang berjalan, jalankan terlebih dahulu server rilis baru seperti pada langkah 4. Jika server tidak dapat dimulai, tunggu hingga langkah 5 untuk membaca daftar tersebut.
  </Step>

  <Step title="Cabut kredensial yang tidak dapat menunggu">
    Jika agen tidak boleh menggunakan kredensial vault bahkan selama beberapa menit, cabut kredensial tersebut di layanan yang menerbitkannya. [Giliran yang belum selesai](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#end-unfinished-turns) dapat dimulai ulang segera setelah server dimulai, beserta panggilan model dan panggilan MCP-nya.
  </Step>

  <Step title="Pulihkan cadangan">
    Ikuti [Memulihkan cadangan di Kubernetes](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#restore-the-backup-on-kubernetes) atau [Memulihkan cadangan di Docker Compose](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#restore-the-backup-on-docker-compose) hingga Anda mencapai langkah yang memulai rilis lama. Di Kubernetes, baca daftar agen itu lagi tepat sebelum Anda menghentikan server.

    Baca langkah yang memulai rilis lama, tetapi jangan jalankan perintahnya dulu, karena perintah tersebut juga memulai sandbox. Langkah 4 dan 8 di sini menjelaskan apa yang harus dimulai.
  </Step>

  <Step title="Jalankan hanya server">
    Setelah pemulihan, jalankan hanya server:

    * **Docker Compose:** Jika Anda telah mengganti kunci API server, terlebih dahulu atur `CMA_SERVER__API_KEY` ke kunci baru di file `.env` rilis yang sedang Anda mulai. Jika tidak, kunci lama akan berfungsi lagi. Kemudian, jalankan layanan `cma-server`, bukan seluruh stack. Compose meneruskan `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, dan `ANTHROPIC_BASE_URL` ke layanan tersebut, jadi gunakan terminal tempat variabel-variabel tersebut tidak diatur. Jika Anda meng-export `COMPOSE_FILE` untuk stack tersebut, export juga di sana. Jika Anda menggunakan `docker-compose.scale.yml`, jalankan juga load balancer-nya, `lb`.
    * **Kubernetes:** Jalankan `helm upgrade` hanya pada chart server. Lewati perintah kedua, untuk chart sandbox, bahkan jika langkah di halaman Peningkatan atau [Jika pemeriksaan kunci gagal](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#if-the-key-check-fails) mengatakan untuk menjalankannya.
  </Step>

  <Step title="Jeda kembali agen">
    Sebagai administrator, [jeda agen lagi](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#pause-the-agent).

    * **Anda membaca daftar pada langkah 1:** Jeda setiap agen yang Anda catat.
    * **Anda tidak dapat membacanya:** Baca sekarang, dan catat setiap agen yang memiliki `status`. Daftar tersebut tidak memuat jeda yang terjadi setelah cadangan dibuat, jadi jeda setiap agen, termasuk agen yang diarsipkan. Nantinya, [lanjutkan agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#unpause-the-agent) yang tidak Anda catat hanya jika Anda yakin bahwa agen tersebut tidak dijeda sebelum pemulihan.

    Kemudian, dalam kedua kasus, [ulangi setiap penghentian paksa](https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox#stop-a-sandbox), dan [cabut kunci lagi](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#after-a-restore). Arsipkan setiap sesi yang berakhir setelah cadangan dibuat, dan hapus lagi setiap sesi yang telah Anda hapus.

    Sesi `running` menolak keduanya, dan sesi `idle` dengan pesan yang mengantre dapat menolak pengarsipan. Jeda agennya, lalu coba lagi saat agen sudah `paused`. Jika Anda menginterupsi sesi tersebut sebagai gantinya, agen dapat kembali menjawab pesan yang mengantre. Jika Anda membaca daftar pada langkah 1 dan tidak mencatat dan tidak mengarsipkan agen tersebut, [lanjutkan agen tersebut](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#unpause-the-agent) setelah pengarsipan dan penghapusan terakhir.

    Jangan jalankan aplikasi atau worker sebelum langkah 8.
  </Step>

  <Step title="Salin file">
    [Salin file `/workspace`](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#files-in-workspace) dari sesi-sesi yang baru saja Anda arsipkan dan dari sesi-sesi yang lebih baru dari cadangan. Sesi-sesi tersebut kehilangan file-file itu setelah sandbox dimulai.
  </Step>

  <Step title="Lindungi volume">
    Catat nilai biasa Anda untuk `CMA_SANDBOX_WORKSPACE_KEEP` di `.env` atau untuk `dispatcher.retentionDays` di setiap file values sandbox, jika Anda mengaturnya. Kasus-kasus berikut mengubah apa yang Anda catat:

    * Jika Anda kembali ke rilis lama, file rilis lama mungkin tidak memilikinya atau berisi nilai yang lebih lama. Jadi, baca nilainya di `.env` rilis yang lebih baru, atau jalankan `helm get values <release> --namespace <namespace>` untuk setiap rilis chart sandbox.
    * Jika Anda membaca `0` sementara, seperti untuk jeda, rollback, atau pemulihan, catat nilai sebelum itu.
    * Jika Anda tidak dapat menemukan nilainya, catat `0`, kecuali jika Anda yakin bahwa tidak ada yang mengaturnya.

    Kemudian, atur nilai tersebut ke `0` di file rilis yang sedang Anda mulai, bahkan jika file tersebut tidak memiliki barisnya. Jika tidak, sesi idle dapat kehilangan `/workspace` saat startup.

    Jika Anda meng-export variabel tersebut di terminal, variabel itu menimpa `.env`, jadi catat nilai tersebut sebagai gantinya, dan hapus pengaturannya di terminal langkah 4.
  </Step>

  <Step title="Jalankan semua yang lain">
    Jalankan kembali aplikasi dan worker Anda, dan mulai sandbox dengan cara yang menerapkan nilai tersebut:

    * **Docker Compose:** Jalankan `docker compose up --build -d` dari terminal langkah 4. `docker compose start` mempertahankan nilai lama.
    * **Kubernetes:** Jalankan `helm upgrade` pada setiap rilis chart sandbox, yang memulai dispatcher-nya. Jika perintah berhenti karena konflik hanya atas `.spec.replicas`, jalankan lagi dengan `--force-conflicts`. Jangan menskalakan dispatcher ke atas terlebih dahulu, dan jangan gunakan `helm rollback`, yang dapat menaikkan nilai tersebut lagi.
  </Step>

  <Step title="Selesaikan pemulihan">
    Kembali ke langkah-langkah pemulihan, dan lanjutkan dengan “Hapus database yang Anda sisihkan”.
  </Step>

  <Step title="Kembalikan nilai nanti">
    Kembalikan nilainya hanya setelah [batas biasa Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#files-in-workspace) telah berlalu sejak pemulihan. Di 0.17.x atau sebelumnya, tunggu juga hingga Anda melakukan peningkatan. Sesi yang telah idle lebih lama dari itu kemudian kehilangan `/workspace`, jadi terlebih dahulu [reset waktu idle](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#files-in-workspace) dari sesi-sesi yang Anda lanjutkan.

    Kemudian, di file rilis yang berjalan pada saat itu, atur setiap nilai yang Anda catat pada langkah 7. Jika Anda tidak mencatat apa pun, hapus pengaturan tersebut dari `.env`, sehingga default berlaku. Di Kubernetes, `0` adalah default, jadi biarkan saja.

    Terapkan perubahannya:

    * **Docker Compose:** Menerapkan nilai tersebut menghentikan sandbox yang sedang berjalan. Bekerjalah di direktori Compose rilis tersebut, di terminal tempat `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_BASE_URL`, dan `CMA_SANDBOX_WORKSPACE_KEEP` tidak diatur. Jika Anda meng-export `COMPOSE_FILE` untuk stack tersebut, export juga di sana. Kemudian, jalankan `docker compose up --build -d`.
    * **Kubernetes:** Dari direktori teratas arsip rilis tersebut, jalankan `helm upgrade` untuk chart sandbox dengan file values rilis tersebut, seperti pada langkah 8.
  </Step>
</Steps>
