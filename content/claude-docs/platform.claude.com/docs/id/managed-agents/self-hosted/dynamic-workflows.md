---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/dynamic-workflows
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 2839b6136d0451aa6f5d8e066976e85dffa7c9ec0e0af5b3c589c510de9cc1a5
---

---
title: Alur kerja dinamis untuk Claude Managed Agents yang di-host sendiri
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/dynamic-workflows
description: Lihat di mana skrip alur kerja berjalan di server Anda, batasi pengeluaran sebuah run, akhiri run, atau nonaktifkan alur kerja dinamis.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Dengan [alur kerja dinamis](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#dynamic-workflows), sebuah agen menangani tugas besar dengan menulis skrip yang memulai banyak agen dan menggabungkan hasilnya. Server Claude Managed Agents yang Anda host sendiri menjalankan skrip tersebut di latar belakang sebagai “workflow run” (run alur kerja). Alur kerja dinamis masih dalam tahap beta.

## Kapan menyesuaikan alur kerja dinamis

Sesuaikan alur kerja dinamis ketika Anda:

* Perlu membatasi pengeluaran satu tugas untuk permintaan model
* Memiliki pekerjaan latar belakang yang perlu Anda hentikan
* Tidak mengizinkan kode yang ditulis agen berjalan di luar sandbox

Alur kerja dinamis aktif secara default. Biarkan tetap aktif jika organisasi Anda menerima kode yang ditulis agen yang berjalan di luar sandbox.

Agen yang tipe multiagennya `multiagent_20261001` memiliki alur kerja kecuali definisinya menonaktifkannya. Agen tersebut dapat memulai run tanpa diminta.

<Warning>
  Setelah run alur kerja pertama, bahkan yang gagal sekalipun, rilis yang lebih lama dari alur kerja dinamis tidak dapat dimulai pada database Anda. Untuk [melakukan rollback](https://platform.claude.com/docs/id/managed-agents/self-hosted/roll-back#choose-how-to-roll-back) ke salah satunya, Anda harus memulihkan cadangan dari sebelum run tersebut dan kehilangan perubahan setelahnya. Untuk mencegah run pertama, [nonaktifkan alur kerja dinamis](https://platform.claude.com/docs/id/managed-agents/self-hosted/dynamic-workflows#turn-off).
</Warning>

## Cara alur kerja berjalan di server Anda

Untuk meninjau ratusan dokumen, sebuah agen mungkin menulis skrip yang memulai satu agen untuk setiap dokumen. Skrip dan agen-agennya memiliki akses yang berbeda:

* **Skrip berjalan di dalam proses server Anda:** Ini satu-satunya kode yang ditulis agen yang melakukannya. Sebuah interpreter mencegahnya menjangkau file, jaringan, program lain, variabel lingkungan, kredensial, dan sesi lain. Tidak ada sandbox di sekitar interpreter.
* **Agen berjalan sebagai thread dari sesi yang sama:** Agen yang didefinisikan oleh skrip memiliki alat, kredensial, dan kebijakan izin dari agen sesi tersebut.

## Membatasi pengeluaran sebuah run

Secara default, satu run dapat memulai 1.000 agen, dan sebuah run dapat berlangsung sekitar satu hari. Untuk membatasi biaya, minta klien Anda menetapkan [anggaran sesi](https://platform.claude.com/docs/id/managed-agents/budgets) pada setiap sesi yang agennya memiliki alur kerja.

Ketika sebuah sesi mencapai anggarannya, setiap agen yang sedang berjalan menyelesaikan permintaan modelnya saat ini, sehingga sebuah run dapat menghabiskan beberapa kali lipat dari anggaran yang kecil.

Untuk membatasi pengeluaran lebih lanjut, turunkan [pengaturan alur kerja dinamis](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#dynamic-workflows-on-your-server) berikut di [file pengaturan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#where-settings-go) dan [terapkan perubahannya](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file):

* **Untuk kelebihan pengeluaran yang lebih kecil:** Biarkan lebih sedikit agen yang bekerja sekaligus. Turunkan `workflows.max_live_threads_per_run` untuk setiap run baru dan `workflows.max_live_threads` untuk semua run dari sebuah sesi.
* **Untuk run yang lebih kecil:** Turunkan `workflows.max_agents_per_run`, jumlah agen yang dapat dimulai oleh setiap run baru.

## Mengakhiri run

Run yang Anda akhiri tidak dapat dilanjutkan. Pertama, tampilkan daftar run yang terbuka untuk menemukan ID sesi dan ID run:

<Tabs>
  <Tab title="Kubernetes">
    ```bash
    kubectl -n cma-server exec deployment/cma-server -- /usr/local/bin/cma-server sched -config /etc/cma-server/config.yaml runs
    ```

    Jika file values server Anda menetapkan `earlierNames: true`, gunakan [nama objek sebelumnya](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#object-names) dalam perintah ini.
  </Tab>

  <Tab title="Docker Compose">
    Jalankan perintah ini dari direktori yang berisi `docker-compose.yml`:

    ```bash
    docker compose exec cma-server sh -ec '
      case "$(uname -m)" in x86_64) plat=linux_amd64 ;; aarch64) plat=linux_arm64 ;; esac
      exec "/opt/cma-server/bin/$plat/cma-server" sched -config /etc/cma-server/config.yaml runs'
    ```
  </Tab>
</Tabs>

Kemudian, jalankan perintah itu lagi dengan salah satu dari berikut ini sebagai pengganti `runs`:

* **Untuk mengakhiri satu run:** `end-run <session-id> <run-id>`
* **Untuk mengakhiri semua run dari sebuah sesi:** `end-run <session-id> --all`

Agen sesi tersebut masih dapat memulai run lain. Untuk mencegahnya, simpan file apa pun yang Anda perlukan lalu [arsipkan sesi tersebut](https://platform.claude.com/docs/id/managed-agents/session-operations#archiving-a-session).

## Menonaktifkan alur kerja dinamis

Selama alur kerja dinamis nonaktif, Anda tidak dapat memulai sesi dengan agen yang masih memilikinya. Untuk menonaktifkannya dan menjaga agen-agen tersebut tetap berfungsi, ikuti langkah-langkah berikut:

1. Tampilkan daftar agen Anda dan temukan agen yang tipe multiagennya `multiagent_20261001`. Minta pemiliknya menonaktifkan alur kerja di [pengaturan alur kerja agen](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#turn-on-dynamic-workflows).

2. Jika sebuah [deployment terjadwal](https://platform.claude.com/docs/id/managed-agents/self-hosted/scheduled-deployments) atau klien menggunakan versi sebelumnya dari salah satu agen tersebut, minta pembuatnya untuk beralih ke versi baru.

3. Tambahkan pengaturan ini ke [file pengaturan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#where-settings-go) (bukan ke `.env`) dan [terapkan perubahannya](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file):

   ```yaml
   workflows:
     enabled: false
   ```

4. Untuk memeriksa hasilnya, coba buat agen dengan konfigurasi multiagen ini:

   ```json
   { "type": "multiagent_20261001", "workflows": { "type": "enabled" } }
   ```

   Server Anda mengembalikan error `400` yang menyertakan `this server runs no workflows`.

Run yang sudah terbuka akan terus berjalan hingga selesai atau hingga Anda [mengakhiri setiap run](https://platform.claude.com/docs/id/managed-agents/self-hosted/dynamic-workflows#end-a-run).

## Pertimbangan

Dengan `scheduler.max_concurrent_turns` default, setiap server menjalankan hingga 128 agen alur kerja sekaligus, di samping 128 giliran lainnya. Jika run Anda sering mendekati angka tersebut, berikan setiap server 4 vCPU dan memori 8 GiB, ditambah 1 GiB jika Anda menggunakan Files API. Di Kubernetes, tetapkan `requests.cpu` dan `limits.memory` di bawah `server.resources` dalam file values server. Di Docker Compose, sesuaikan ukuran host.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Run alur kerja" icon="play" href="https://platform.claude.com/docs/id/managed-agents/workflow-runs">
    Ikuti status dan event sebuah run dari klien Anda.
  </Card>
</CardGroup>
