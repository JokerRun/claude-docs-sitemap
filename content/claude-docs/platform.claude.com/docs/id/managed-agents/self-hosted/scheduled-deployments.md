---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/scheduled-deployments
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 0693aefbfd3bb566d47f8e23907ee7afae8dde145fc0f6b050e54d9676c63f43
---

---
title: Deployment terjadwal untuk Claude Managed Agents yang di-host sendiri
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/scheduled-deployments
description: Periksa bahwa run terjadwal dimulai di server Anda, lihat akses siapa yang digunakan, dan hentikan run milik seseorang yang keluar.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

“Scheduled deployment” (deployment terjadwal) menjalankan agen pada waktu yang ditentukan, sehingga pekerjaan berulang terjadi tanpa ada yang memulainya. Untuk setiap run, server Claude Managed Agents yang di-host sendiri milik Anda memulai sesi baru.

## Kapan menggunakan deployment terjadwal

Gunakan deployment terjadwal ketika Anda:

* Memiliki pekerjaan yang berulang, seperti laporan setiap malam
* Ingin agen berjalan sesuai jadwal tanpa memelihara penjadwal sendiri

Jika layanan otorisasi Anda sendiri menggantikan peran bawaan, deployment terjadwal tidak tersedia, dan deployment yang sudah ada berhenti berjalan tanpa peringatan. Sebagai gantinya, gunakan penjadwal seperti cron untuk [memulai setiap sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api#start-a-session).

## Membuat deployment terjadwal

<Warning>
  Server Anda tidak mengarsipkan sesi dari run yang telah selesai. Di Kubernetes, masing-masing menyimpan volume 10 GiB kecuali Anda mengubah `sandbox.workspace.size`. Pada 10 GiB, jadwal per jam menambahkan 240 GiB per hari hingga Anda [mengosongkan volume sesi tersebut](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#free-a-sessions-volume).
</Warning>

[Arahkan klien Anda ke server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api#point-your-client-at-your-server) lalu [buat deployment terjadwal](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments#create-a-scheduled-deployment) seperti yang Anda lakukan pada layanan yang di-host. Server Anda hanya menerima pesan pengguna sebagai event awal dan hanya memory store sebagai resource. Oleh karena itu, deployment terjadwal tidak dapat menggunakan repositori atau file yang diunggah.

Kredensial yang Anda gunakan untuk membuat deployment terjadwal menentukan apa yang dapat diakses oleh run-nya:

* **Sign-in seseorang:** Run bertindak sebagai orang tersebut dengan akses default dari peran `user`, bahkan jika orang tersebut adalah administrator. Jika run memerlukan subagen, skill, atau memory store milik orang lain, server Anda menyimpan deployment terjadwal tersebut tetapi menolak setiap run.
* **Kunci API server:** Run memiliki akses administrator, dan tetap berjalan setelah Anda mengganti kunci tersebut.

Hanya pembuat yang dapat memperbarui deployment terjadwal, melanjutkannya kembali dari jeda, atau menjalankannya secara manual. Administrator dapat membaca, menjeda, atau mengarsipkan milik siapa pun.

## Memeriksa bahwa run dimulai

Ketika sesuatu yang digunakan oleh jadwal diarsipkan atau hilang, seperti vault, server Anda menolak run tersebut dan menjeda jadwalnya. Dengan kunci API server, [tampilkan daftar run yang mengalami error](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments#deployment-runs). Gunakan setiap error untuk [memperbaiki deployment terjadwal yang berhenti memulai sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#scheduled-runs-fail).

Untuk mendapatkan peringatan ketika run terjadwal tidak memulai sesi apa pun, pertama-tama [kirim metrik server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted-data-and-access#where-the-log-traces-and-metrics-go) ke Prometheus. Kemudian, muat aturan `CMAScheduledRunsMissed` dari `monitoring/prometheus-alerts.yaml` di arsip rilis Anda. Ketika peringatan muncul, cari `deployment_id` di log server untuk menemukan deployment terjadwal tersebut.

Sebuah run dihitung sebagai berhasil segera setelah sesinya dimulai, bahkan jika panggilan model kemudian gagal. Untuk memastikan bahwa agen telah menyelesaikan pekerjaannya, baca riwayat sesi.

## Menghentikan run milik seseorang yang keluar

Ketika seseorang keluar atau kehilangan perannya, deployment terjadwal miliknya tetap memulai sesi atas namanya. Untuk menghentikan run secara permanen, ikuti langkah-langkah berikut sebagai administrator:

1. Di penyedia identitas Anda, cari subject orang tersebut. Ini adalah klaim `sub` miliknya kecuali Anda [mengatur `subject_claim`](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#issuer-entries) ke klaim lain.
2. [Tampilkan daftar deployment terjadwal](https://platform.claude.com/docs/id/api/beta/deployments) dengan subject yang di-percent-encode dalam parameter query `created_by_ids[]`. Kirim beta `managed-agents-2026-04-01` dan `self-hosted-2026-12-01` sekaligus, atau server Anda akan menampilkan daftar deployment milik semua orang.
3. Periksa bahwa setiap hasil menyebutkan orang tersebut sebagai pembuatnya.
4. [Arsipkan setiap deployment terjadwal](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments#managing-deployment-lifecycle) yang dibuat oleh orang tersebut.

Jika orang tersebut juga memiliki kunci API server, tinjau deployment terjadwal yang dibuat dengan kunci tersebut. Untuk menampilkan daftarnya, gunakan `server` sebagai subject.

## Run yang terlambat dan dilewati

Sebuah run dapat dimulai terlambat atau tidak dimulai sama sekali dalam situasi berikut:

| Situasi | Apa yang terjadi |
| ----- | ----- |
| Setiap server sedang sibuk | Run menunggu hingga 30 menit agar pesan dari orang-orang diproses lebih dulu, lalu dimulai. Jadwal yang jatuh tempo beberapa kali selama itu hanya berjalan sekali. |
| Run mengalami error sementara, seperti batas laju | Server Anda mencoba ulang setiap 2 menit hingga satu jam. Jadwal yang berjalan lebih sering dari per jam tidak mendapatkan percobaan ulang. |
| Setiap server sedang mati | Setelah gangguan, hanya run terlewat yang terbaru yang dimulai, dan hanya jika keterlambatannya kurang dari satu jam. |

Untuk menemukan run yang dilewati, cari `skipped a deployment's scheduled runs` di log server. Jika server yang sibuk sering menunda run, tambahkan server atau naikkan `scheduler.max_concurrent_turns`.

## Pertimbangan

* **Run dapat berhenti untuk menunggu seseorang:** Menunggu persetujuan dapat menahan worker selama satu jam. Berikan agen alat yang tidak memerlukan persetujuan dan sebutkan dalam pesan pertama run bahwa tidak ada orang yang akan menjawab pertanyaan.
* **Memulihkan cadangan dapat memulai ulang jadwal:** Pemulihan membatalkan jeda dan pengarsipan yang dilakukan setelahnya, jadi [jeda jadwal yang dipulihkan](https://platform.claude.com/docs/id/managed-agents/self-hosted/restore-a-backup#schedules-and-workflows) sebelum Anda memulai server.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Deployment terjadwal" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/managed-agents/scheduled-deployments">
    Tulis jadwal, tetapkan anggaran untuk setiap run, dan mulai run secara manual.
  </Card>
</CardGroup>
