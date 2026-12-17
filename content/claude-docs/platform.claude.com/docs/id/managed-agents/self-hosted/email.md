---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/email
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 25b1984e3157d2a6a7e978f0c6fc0146db02124003e3179c4f26d8b4be468b13
---

---
title: Email
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/email
description: Hubungkan server Claude Managed Agents yang di-host sendiri ke server SMTP agar server tersebut dapat mengirim peringatan deteksi risiko dan memberi tahu Anda saat menjeda agen.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

[Deteksi risiko](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection) mengirimi Anda email saat pemeriksaan harian menemukan sesi berisiko tinggi yang baru dan saat fitur ini menjeda agen. Siapkan email sekali saja, di server, sebelum Anda mengaktifkan deteksi risiko.

## Sebelum Anda memulai

* **Rilis Claude Managed Agents yang di-host sendiri yang menyertakan deteksi risiko:** [Tingkatkan setiap server](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade) terlebih dahulu.
* **Server SMTP:** Server ini harus menawarkan STARTTLS dengan sertifikat yang dipercaya oleh server Anda. Anda dapat [memercayai otoritas sertifikat Anda sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted/email#trust-your-own-certificate-authority). Server Anda harus dapat menjangkaunya secara langsung di port 587 kecuali Anda menetapkan [port lain](https://platform.claude.com/docs/id/managed-agents/self-hosted/email#email-settings).

## Menyiapkan email

1. Tambahkan server SMTP Anda ke [file pengaturan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#where-settings-go). Setiap email dikirim ke semua alamat di `recipients`, dan setiap penerima dapat melihat penerima lainnya. Email berisi tautan ke alamat di `console.url`.

   ```yaml
   mail:
     host: smtp.example.com
     from: cma-server@example.com
     recipients:
       - alerts@example.com
     username: mailer
   console:
     url: https://cma.example.com
   ```

   Jika file sudah memiliki bagian `console`, tambahkan `url` ke bagian tersebut. Server tidak akan berjalan jika file memiliki dua bagian `console`. Di Kubernetes, letakkan pengaturan di bawah `config` dalam blok `server` yang sudah ada. Helm hanya mempertahankan blok terakhir dari dua blok dengan nama yang sama dan tidak menampilkan kesalahan. Dengan penyedia masuk tiruan dari quickstart, filenya adalah `compose.config.oidc.yaml`.

2. Tetapkan kata sandi sebagai `CMA_MAIL__PASSWORD` di lingkungan server. Jika server SMTP tidak memerlukan proses masuk, hapus `username` dan jangan tetapkan kata sandi.

   <Tabs>
     <Tab title="Docker Compose">
       Tambahkan kata sandi ke `.env` dalam tanda kutip tunggal. Tulis tanda kutip tunggal di dalam kata sandi sebagai `\'`. Kata sandi tidak boleh memiliki garis miring terbalik di bagian akhir atau tepat sebelum tanda kutip tunggal.

       ```text wrap
       CMA_MAIL__PASSWORD='your-password'
       ```
     </Tab>

     <Tab title="Kubernetes">
       Agar kata sandi tidak tersimpan di riwayat shell Anda, jalankan perintah ini secara terpisah, ketik kata sandi, lalu tekan Enter:

       ```bash
       IFS= read -rs SMTP_PASSWORD
       ```

       Kemudian, tambahkan ke Secret `cma-server-keys` dengan perintah ini, yang mempertahankan kunci lain dalam Secret tersebut. Jika `server.secretName` ditetapkan, gunakan nama tersebut sebagai gantinya. Jika file values Anda memiliki `earlierNames: true`, temukan nama yang harus Anda gunakan untuk halaman ini di [Nama objek dan perintah sebelumnya](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#object-names).

       ```bash
       [ -n "$SMTP_PASSWORD" ] && printf '{"data":{"CMA_MAIL__PASSWORD":"%s"}}' "$(printf %s "$SMTP_PASSWORD" | base64 | tr -d '\n')" \
         | kubectl -n cma-server patch secret cma-server-keys --type merge --patch-file /dev/stdin
       unset SMTP_PASSWORD
       ```

       Perintah ini mencetak `patched` jika berhasil.
     </Tab>
   </Tabs>

3. Mulai ulang server. Memulai ulang akan menggagalkan pemeriksaan yang sedang berjalan.

   <Tabs>
     <Tab title="Docker Compose">
       Gunakan terminal tanpa variabel `ANTHROPIC_`, `CMA_`, `SSL_CERT_`, atau variabel proxy yang ditetapkan. Gunakan nilai `COMPOSE_FILE` atau opsi `-f` yang sama dengan yang digunakan untuk memulai stack.

       Jalankan `docker compose up -d --force-recreate cma-server`, dan periksa bahwa `docker compose ps cma-server` menampilkan `healthy`. Jika tidak, jalankan `docker compose logs migrate cma-server`.
     </Tab>

     <Tab title="Kubernetes">
       Ikuti [Menerapkan perubahan pada file pengaturan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file).
     </Tab>
   </Tabs>

## Memeriksa hasilnya

Kirim email uji ke setiap penerima. Ganti `user@example.com` dengan alamat tersebut.

<Tabs>
  <Tab title="Docker Compose">
    Pada host Arm, ganti `linux_amd64` dengan `linux_arm64`.

    ```bash
    docker compose exec cma-server /opt/cma-server/bin/linux_amd64/cma-server check-mail \
      -config /etc/cma-server/config.yaml -to user@example.com
    ```
  </Tab>

  <Tab title="Kubernetes">
    ```bash
    kubectl -n cma-server exec deployment/cma-server -- /usr/local/bin/cma-server check-mail \
      -config /etc/cma-server/config.yaml -to user@example.com
    ```
  </Tab>
</Tabs>

Perintah ini memberi tahu apakah server SMTP menerima email tersebut. Jika gagal, lihat [Kesalahan pengaturan](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/troubleshooting#settings-errors). Untuk memastikan bahwa server menggunakan pengaturan tersebut, temukan `risk detection digest email: on` di log startup.

Kemudian, [aktifkan deteksi risiko untuk agen Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/setup).

## Detail teknis

### Memercayai otoritas sertifikat Anda sendiri

* **Docker Compose:** Jika `.env` sudah menetapkan `SSL_CERT_FILE`, tambahkan sertifikat ke file tersebut. Jika tidak, simpan sertifikat di samping `docker-compose.yml` sebagai `ca.pem`, lalu jalankan `chmod go+r ca.pem`. Hapus tanda komentar pada mount ke `/etc/cma-server/ca.pem` di `docker-compose.yml`, dan tetapkan `SSL_CERT_FILE=/etc/cma-server/ca.pem` di `.env`. Jika layanan `cma-server` memiliki daftar `volumes:` sendiri, tambahkan mount tersebut di sana juga. Pada setiap peningkatan versi, salin `ca.pem` dan ulangi pengeditan `docker-compose.yml` sebelum Anda memulai stack yang baru.
* **Kubernetes:** Jika `server.trustedCA.configMapName` ditetapkan, tambahkan sertifikat ke `ca.pem` milik ConfigMap tersebut karena koneksi lain dapat menggunakannya. Jika tidak, jalankan `kubectl -n cma-server create configmap cma-trusted-ca --from-file=ca.pem`, dan tetapkan nilai tersebut ke `cma-trusted-ca`.

Kemudian, mulai ulang server seperti pada [Menyiapkan email](https://platform.claude.com/docs/id/managed-agents/self-hosted/email#set-up-email).

### Pengaturan email

Untuk arti setiap label dalam tabel ini, lihat [Cara membaca tabel](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#how-settings-work). Di Docker Compose dan Kubernetes, letakkan setiap pengaturan kecuali kata sandi di file pengaturan. Jika Anda menetapkan pengaturan `mail` apa pun selain kata sandi, server tidak akan berjalan tanpa tiga pengaturan yang wajib.

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `mail.host`<br />`CMA_MAIL__HOST` | Tidak ada | Wajib. Hostname atau alamat IP server SMTP tanpa port. Sertifikat server SMTP harus cocok dengannya. Di Docker Compose, gunakan hostname lengkap. |
| `mail.port`<br />`CMA_MAIL__PORT` | `587` | Port server SMTP. Server Anda hanya terhubung dengan STARTTLS, dan tidak akan berjalan jika Anda menetapkan `465`. |
| `mail.from`<br />`CMA_MAIL__FROM` | Tidak ada | Wajib. Alamat pengirim email. Alamat ini tidak boleh menyertakan nama tampilan. |
| `mail.recipients`<br />`CMA_MAIL__RECIPIENTS` | Tidak ada | Wajib. Alamat yang menerima setiap peringatan, masing-masing tanpa nama tampilan. |
| `mail.username`<br />`CMA_MAIL__USERNAME` | Tidak ada | Nama yang digunakan server Anda untuk masuk ke server SMTP. Tetapkan pengaturan ini dan `mail.password` sekaligus, atau jangan tetapkan keduanya. Jika hanya salah satu yang ditetapkan, server Anda tidak dapat mengirim email. Untuk kondisi saat server juga tidak berjalan, lihat [pengaturan deteksi risiko](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/settings-and-limits#settings). |
| `mail.password`<br />`CMA_MAIL__PASSWORD`<br />Hanya lingkungan | Tidak ada | Kata sandi untuk `mail.username`. |
| `console.url`<br />`CMA_CONSOLE__URL` | Tidak ada | Alamat tempat orang membuka [konsol di server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/console). Alamat ini harus menggunakan `https` dan tidak memiliki path. `http` biasa hanya berfungsi untuk alamat loopback atau `localhost`. Peringatan berisi tautan ke alamat ini, dan tanpanya peringatan tidak memiliki tautan. |
