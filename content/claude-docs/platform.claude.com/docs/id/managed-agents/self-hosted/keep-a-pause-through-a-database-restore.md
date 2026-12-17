---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/keep-a-pause-through-a-database-restore
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 0b06362edbaea28c45642bc9e1a93435aca65b06060e007319f76f4322b53070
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

## Sebelum Anda memulai

Anda memerlukan kredensial administrator dan terminal, yang disiapkan seperti untuk [menjeda agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#before-you-begin).

## Mempertahankan jeda

Langkah-langkah ini memulihkan cadangan Anda dan menjeda kembali agen sebelum sandbox apa pun dimulai:

<Steps>
  <Step title="Hentikan apa yang memulai pekerjaan, dan cantumkan agen yang dijeda">
    Jika alat seperti Argo CD mengelola deployment Anda, nonaktifkan sinkronisasi otomatisnya, atau alat tersebut dapat membatalkan perubahan Anda dan memulai ulang apa yang Anda hentikan. Biarkan tetap nonaktif hingga semuanya berjalan kembali dan sumber alat tersebut sesuai dengan apa yang Anda deploy.

    Sebelum pemulihan, hentikan worker Anda sendiri, aplikasi yang memanggil server, dan apa pun yang memulai sandbox. Di Docker Compose, hentikan layanan `sandbox`. Di Kubernetes, skalakan setiap Deployment `cma-dispatcher` ke 0. Pod tetap berjalan, jadi [hentikan setiap sandbox](https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox) yang Anda curigai.

    Terakhir, baca setiap halaman [`GET /v1/agents?include_archived=true`](https://platform.claude.com/docs/id/api/beta/agents/list) di server Anda sebagai administrator, dan catat setiap agen yang `status.type`-nya adalah `pausing` atau `paused`. Jika tidak ada server yang berjalan, jalankan terlebih dahulu server rilis baru seperti pada langkah 4. Jika server tidak dapat dimulai, tunggu hingga langkah 5 untuk membaca daftar tersebut.
  </Step>

  <Step title="Cabut kredensial yang tidak dapat menunggu">
    Jika agen tidak boleh menggunakan kredensial vault bahkan selama beberapa menit, cabut kredensial tersebut di layanan yang menerbitkannya. [Giliran yang belum selesai](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#end-unfinished-turns) dapat dimulai ulang segera setelah server dimulai, beserta panggilan model dan panggilan MCP-nya.
  </Step>

  <Step title="Pulihkan cadangan">
    Ikuti [Memulihkan cadangan database](https://platform.claude.com/docs/id/managed-agents/self-hosted/restore-a-backup) tetapi berhentilah sebelum langkah “Menjalankan server lama”. Di Kubernetes, baca daftar agen itu lagi tepat sebelum Anda menghentikan server.
  </Step>

  <Step title="Jalankan hanya server">
    Jika Anda telah merotasi kunci enkripsi sejak cadangan dibuat, [berikan kedua kunci kepada server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#encryption-key). Kemudian, jalankan hanya server:

    * **Docker Compose:** Jika Anda telah mengganti kunci API server, terlebih dahulu atur `CMA_SERVER__API_KEY` ke kunci baru di file `.env` rilis yang sedang Anda mulai. Jika tidak, kunci lama akan berfungsi lagi. Kemudian, jalankan layanan `cma-server`, bukan seluruh stack. Compose meneruskan `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, dan `ANTHROPIC_BASE_URL` ke layanan tersebut, jadi gunakan terminal tempat variabel-variabel tersebut tidak diatur. Jika Anda meng-export `COMPOSE_FILE` untuk stack tersebut, export juga di sana. Jika Anda menggunakan `docker-compose.scale.yml`, jalankan juga load balancer-nya, `lb`.

    * **Kubernetes:** Jangan tingkatkan chart sandbox hingga langkah 8, karena hal itu memulai sandbox.

      Jika Anda menggunakan autoscaling, `helm upgrade` yang biasa tidak akan memulai server yang dihentikan. Untuk memulainya, ikuti dua langkah di [Server dengan autoscaling](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#autoscaling).

      Jalankan `helm upgrade` pada chart server. Jika [`helm upgrade` gagal meskipun server sudah siap](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#if-the-key-check-fails), perbaiki hal itu sebelum Anda melanjutkan.
  </Step>

  <Step title="Jeda kembali agen">
    Sebagai administrator, [jeda agen lagi](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#pause-the-agent).

    * **Anda membaca daftar pada langkah 1:** Jeda setiap agen yang Anda catat.
    * **Anda tidak dapat membacanya:** Baca sekarang, dan catat setiap agen yang `status.type`-nya adalah `pausing` atau `paused`. Daftar tersebut tidak memuat jeda yang terjadi setelah cadangan dibuat, jadi jeda setiap agen, termasuk agen yang diarsipkan. Nantinya, [lanjutkan agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#unpause-the-agent) yang tidak Anda catat hanya jika Anda yakin bahwa agen tersebut tidak dijeda sebelum pemulihan.

    Kemudian, dalam kedua kasus, [ulangi setiap penghentian paksa](https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox#stop-a-sandbox) dan [ulangi perubahan Anda yang lain setelahnya](https://platform.claude.com/docs/id/managed-agents/self-hosted/restore-a-backup#after-a-restore), seperti mencabut kunci. Arsipkan setiap sesi yang berakhir setelah cadangan dibuat dan hapus lagi setiap sesi yang telah Anda hapus.

    Sesi `running` menolak keduanya, dan sesi `idle` dengan pesan yang mengantre dapat menolak pengarsipan. Jeda agennya, lalu coba lagi saat agen sudah `paused`. Jika Anda menginterupsi sesi tersebut sebagai gantinya, agen dapat kembali menjawab pesan yang mengantre. Jika Anda membaca daftar pada langkah 1 dan tidak mencatat dan tidak mengarsipkan agen tersebut, [lanjutkan agen tersebut](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#unpause-the-agent) setelah pengarsipan dan penghapusan terakhir.

    Biarkan worker Anda tetap berhenti hingga langkah 8 dan aplikasi Anda tetap berhenti hingga langkah 9.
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

  <Step title="Jalankan worker dan sandbox">
    Jalankan kembali worker Anda. Kemudian, mulai sandbox dengan cara yang menerapkan nilai tersebut:

    * **Docker Compose:** Jalankan `docker compose up --build -d` dari terminal langkah 4. `docker compose start` mempertahankan nilai lama.
    * **Kubernetes:** Jalankan `helm upgrade` pada setiap rilis chart sandbox, yang memulai dispatcher-nya. Jika perintah berhenti karena konflik hanya atas `.spec.replicas`, jalankan lagi dengan `--force-conflicts`. Jangan menskalakan dispatcher ke atas terlebih dahulu, dan jangan gunakan `helm rollback`, yang dapat menaikkan nilai tersebut lagi.
  </Step>

  <Step title="Selesaikan pemulihan">
    Mulai sesi dengan agen yang tidak dijeda. Jika sesi tersebut dapat menjalankan perintah, jalankan kembali aplikasi Anda. Minta pembuat deployment terjadwal yang Anda jeda untuk melanjutkan deployment yang masih mereka inginkan. Jika Anda menggunakan Files API, cantumkan file yang isinya sudah hilang. Jalankan `cma-server files audit` seperti yang ditunjukkan [dokumentasi di arsip baru](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start).

    Database yang namanya berakhiran `_upgraded` masih menyimpan apa yang ditulis klien setelah cadangan dibuat. Hapus database tersebut setelah Anda tidak lagi membutuhkannya.
  </Step>

  <Step title="Kembalikan nilai nanti">
    Kembalikan nilainya hanya setelah [batas biasa Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#files-in-workspace) telah berlalu sejak pemulihan. Di [beberapa rilis lama](https://platform.claude.com/docs/id/managed-agents/self-hosted/roll-back#turn-idle-cleanup-back-on), tunggu juga hingga Anda melakukan peningkatan lagi. Sesi yang telah idle lebih lama dari itu kemudian kehilangan `/workspace`, jadi terlebih dahulu [reset waktu idle](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#files-in-workspace) dari sesi-sesi yang Anda lanjutkan.

    Kemudian, di file rilis yang berjalan pada saat itu, atur setiap nilai yang Anda catat pada langkah 7. Jika Anda tidak mencatat apa pun, hapus pengaturan tersebut dari `.env`, sehingga default berlaku. Di Kubernetes, `0` adalah default, jadi biarkan saja.

    Terapkan perubahannya:

    * **Docker Compose:** Menerapkan nilai tersebut menghentikan sandbox yang sedang berjalan. Bekerjalah di direktori Compose rilis tersebut, di terminal tempat `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_BASE_URL`, dan `CMA_SANDBOX_WORKSPACE_KEEP` tidak diatur. Jika Anda meng-export `COMPOSE_FILE` untuk stack tersebut, export juga di sana. Kemudian, jalankan `docker compose up --build -d`.
    * **Kubernetes:** Dari direktori teratas arsip rilis tersebut, jalankan `helm upgrade` untuk chart sandbox dengan file values rilis tersebut, seperti pada langkah 8.
  </Step>
</Steps>
