---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/troubleshooting
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: 07eb7c8cacfba77518ea564fe8282ec44f25505911957212dc5807e5297735e5
---

---
title: Pemecahan masalah deteksi risiko
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/troubleshooting
description: Perbaiki pemeriksaan deteksi risiko yang tidak berjalan atau tidak selesai, serta email yang tidak terkirim.
---

Halaman ini mencantumkan apa yang ditampilkan oleh konsol di server Anda, email, dan log server ketika [deteksi risiko](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection) tidak berfungsi.

## Sebelum Anda mengubah apa pun

Cari di log server sebelum Anda memulai ulang server. Di Docker Compose, jalankan `docker compose logs migrate cma-server`. Di Kubernetes, jalankan `kubectl -n cma-server logs -l anthropic.com/role=server --tail=-1 --prefix`.

Jalankan `docker compose up` hanya di terminal yang tidak memiliki variabel `ANTHROPIC_`, `CMA_`, `SSL_CERT_`, atau variabel proxy yang disetel. Gunakan nilai `COMPOSE_FILE` atau opsi `-f` yang sama dengan yang digunakan untuk memulai stack.

## Pemeriksaan

### Deteksi risiko tidak ada di konsol

Periksa penyebab berikut:

* **Layanan otorisasi:** Deteksi risiko nonaktif jika Anda menggunakan layanan otorisasi Anda sendiri.
* **Tenant:** Deteksi risiko nonaktif pada server yang disiapkan untuk beberapa tenant atau untuk menolak panggilan tanpa workspace. Log startup berisi `risk_detection.serve stays off`.
* **Rilis:** [Tingkatkan server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade) ke rilis yang menyertakan deteksi risiko.
* **Pengaturan:** Jika `risk_detection.serve` bernilai `false`, hapus dari file pengaturan, lalu [terapkan perubahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file). Di Docker Compose, jika `.env` menyetel `CMA_RISK_DETECTION__SERVE`, hapus baris tersebut, lalu ikuti [langkah mulai ulang Docker Compose](https://platform.claude.com/docs/id/managed-agents/self-hosted/email#set-up-email).
* **Tabel database:** Jika log startup berisi `the database has not applied`, jalankan migrasi lagi. Di Kubernetes, [terapkan perubahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file), yang akan menjalankannya. Di Docker Compose, jalankan `docker compose up -d` lalu `docker compose restart cma-server`. Jika tidak, jalankan `cma-server migrate`, lalu mulai ulang server.
* **Hak akses database:** Jika log startup berisi `lacks privileges` atau `could not be checked`, peran database milik server memerlukan hak akses pada tabel baru. Di Kubernetes, setel `migrate.grantTo` di file values Anda ke nama peran tersebut, lalu [terapkan perubahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file). Jika Anda menjalankan `cma-server migrate` sendiri, setel `CMA_STORE__MIGRATE_GRANT_TO` ke peran milik server, lalu jalankan perintah sebagai peran yang memiliki tabel tersebut. Kemudian, mulai ulang server.
* **Proxy:** Pastikan setiap proxy meneruskan `/cma-server/console/features` beserta header `Authorization` milik pemanggil.

### Halaman menampilkan “Last check couldn’t start”

Cari alasannya di log server. Penyiapan server menghentikan pemeriksaan, misalnya karena `inference.provider` bernilai `gateway`. Lihat [detail ketersediaan](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/settings-and-limits#availability-details). Jika pemeriksaan sebelumnya telah selesai, halaman akan menampilkan **Failed** sebagai gantinya.

### Halaman menampilkan “Failed” atau “Last check didn’t finish”

Klik **Run check**, atau tunggu pemeriksaan berikutnya. Jika gagal lagi, cari `call failed` di log server, tempat `status` berisi jawaban dari penyedia inferensi Anda. Pastikan kredensial inferensi server dapat memanggil `claude-haiku-5-5`, dan bahwa Anda telah memenuhi [persyaratan penyedia](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/settings-and-limits#availability-details).

Pemeriksaan juga gagal jika server dimatikan saat pemeriksaan berjalan. Jika tooltip label **Failed** menyatakan bahwa penyiapan server menghentikan pemeriksaan, cari alasannya di log server.

### Halaman menampilkan “Risk detection limit reached”

Tunggu hingga pukul 00.00 UTC, saat [batas pengeluaran harian](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/pricing#controlling-spend) diatur ulang. Kemudian, klik **Run check**, atau tunggu pemeriksaan harian. Halaman juga dapat menampilkan **Couldn’t check any sessions**. Agar tetap di bawah batas, administrator dapat memilih lebih sedikit agen.

### Pemeriksaan tidak pernah selesai

Tunggu hingga pemeriksaan tersebut dibersihkan. Jika server crash selama pemeriksaan, pemeriksaan tersebut akan memblokir pemeriksaan baru dan dibersihkan 20 jam setelah dimulai. Menonaktifkan lalu mengaktifkan kembali deteksi risiko tidak akan membersihkannya. Hingga saat itu, log server dapat menampilkan `waits for an open run`.

### Beberapa sesi tidak ditinjau

Cari `call failed`, `no usable reply`, `session not reviewed`, dan `session left out` di log server. Baris-baris ini menyebutkan sesi-sesi tersebut. Halaman hanya menampilkan jumlah, seperti **Last checked 6 of 9 sessions**. Jika selisihnya bertambah, server mungkin telah kehilangan akses ke model. Sesi juga dilewati jika terlalu besar atau pemeriksaan mencapai batas.

## Email

### Tidak ada email yang masuk untuk sesi yang ditandai

Deteksi risiko mengirim email tentang sesi yang ditandai hanya ketika pemeriksaan harian menemukan sesi berisiko tinggi yang baru. Pemeriksaan yang gagal atau mencapai batas pengeluaran tidak mengirim email. Deteksi risiko tidak pernah mengirim email tentang sesi yang ditemukan pemeriksaan harian saat server tidak memiliki pengaturan `mail`. Deteksi risiko mengirim email tentang sesi yang telah Anda abaikan hanya jika tinjauan berikutnya menandainya lagi. Setelah mulai ulang menyebabkan pemeriksaan harian gagal, email akan menunggu pemeriksaan harian berikutnya. Jika seharusnya ada email yang terkirim, [kirim email uji](https://platform.claude.com/docs/id/managed-agents/self-hosted/email#check-the-result), lalu cari `risk detection email` dan `refused some addresses` di log server.

### Email tidak memiliki tautan ke konsol

Setel `console.url`, lalu [terapkan perubahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file). Lihat [Pengaturan email](https://platform.claude.com/docs/id/managed-agents/self-hosted/email#email-settings).

## Agen yang dijeda

### Agen dijeda lagi setelah Anda melanjutkannya

Agen tersebut masih memenuhi aturan di [Menjeda agen secara otomatis](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection#pause-agents-automatically), sehingga pemeriksaan berikutnya dapat menjedanya lagi.

### Anda tidak dapat melanjutkan agen

Tanyakan kepada administrator. Hanya administrator yang dapat melanjutkan agen yang dijeda oleh deteksi risiko atau oleh administrator. Jika halaman agen tidak memiliki **Resume**, deteksi risiko mungkin nonaktif di server. Lihat [Deteksi risiko tidak ada di konsol](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/troubleshooting#risk-detection-isnt-in-the-console).

## Kesalahan pengaturan

Log server menampilkan pesan yang berisi teks berikut. Perintah `check-mail` juga menampilkan pesan yang terkait dengan email. Setelah perbaikan, mulai ulang server seperti pada [Menyiapkan email](https://platform.claude.com/docs/id/managed-agents/self-hosted/email#set-up-email).

| Pesan | Perbaikan |
| ----- | ----- |
| `mail.port: 465 is a port for TLS from the first byte` | Gunakan port `587`. |
| `mail.username is set and the mail password is not` | Setel `CMA_MAIL__PASSWORD`, atau hapus `mail.username`. |
| `the CMA_MAIL__PASSWORD environment variable is set and mail.username is not` | Setel `mail.username`, atau hapus variabel tersebut. |
| `must be one plain email address` | Tulis `local@domain` tanpa nama tampilan. |
| `the server does not offer the upgrade` | Gunakan server email atau port yang menawarkan STARTTLS. |
| `the certificate is signed by an authority this host does not trust` | Gunakan sertifikat dari otoritas yang dipercaya oleh server Anda. Untuk memercayai otoritas Anda sendiri, lihat [Memercayai otoritas sertifikat Anda sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted/email#trust-your-own-certificate-authority). |
| `the certificate is not valid for the configured host` | Setel `mail.host` ke nama yang ada di sertifikat. |
| `the server offers no sign-in form this sender can use` | Aktifkan metode masuk `PLAIN` atau `LOGIN` di server email. |
| `the server answered 535` | Perbaiki `mail.username` atau kata sandinya. |
| `i/o timeout`, `connection refused`, atau `lookup` | Periksa `mail.host` dan `mail.port`, serta pastikan server Anda dapat menjangkaunya secara langsung. |
| `a key is written twice` | Gabungkan dua bagian dengan nama yang sama di file pengaturan. |
| `console.url is not an https URL` | Gunakan alamat `https`. |
| `console.url carries a path` | Berikan hanya skema, host, dan port. |
