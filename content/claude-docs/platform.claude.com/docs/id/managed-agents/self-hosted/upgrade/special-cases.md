---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 2d895a382e7ee0e771b5ce3e5e5acc6fe96624657ba8dfcbf6a624498b8c981a
---

---
title: Kasus khusus untuk peningkatan versi self-hosted
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases
description: Cari pekerjaan tambahan saat peningkatan versi untuk penyiapan Kubernetes, Docker Compose, database, proses masuk, dan jaringan tertentu pada Claude Managed Agents self-hosted.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Beberapa penyiapan memerlukan pekerjaan tambahan saat Anda [meningkatkan Claude Managed Agents yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade). Kecuali suatu bagian menyatakan lain, lakukan pekerjaan tersebut selagi rilis lama masih berjalan dan ubah pengaturan hanya di file rilis baru.

## Kubernetes dan Docker Compose

### Deployment yang disesuaikan

Setiap kustomisasi berikut menambahkan satu langkah ke setiap peningkatan versi:

* **Peran database terpisah untuk migrasi:** Server Anda memerlukan hak akses pada tabel baru agar dapat dimulai. Atur `migrate.grantTo` di file values server (Kubernetes) atau `store.migrate_grant_to` di `compose.config.yaml` (Docker Compose) ke peran yang digunakan server Anda.
* **Egress gateway di Kubernetes:** Build dan push [image egress gateway](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#turn-on-the-gateway-on-kubernetes) dengan tag yang sama seperti image lain dari rilis baru.
* **Image sandbox milik Anda sendiri di Kubernetes:** Bandingkan Dockerfile Anda dengan `kubernetes/sandbox/Dockerfile` di arsip baru. Kemudian, build ulang dan push [image sandbox milik Anda sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api#what-an-image-of-your-own-needs). Dengan image yang usang, sesi dapat kehilangan fitur atau gagal dimulai.
* **Files API di Kubernetes:** Jika Anda [menyalin file ke dalam dan ke luar sandbox](https://platform.claude.com/docs/id/managed-agents/self-hosted/files#copy-on-kubernetes), build dan push image `cma-filesync` dari arsip baru. Pod sandbox tidak dapat dimulai tanpa image tersebut.
* **Identitas agen di Docker Compose:** Salin direktori `agent-identity`, yang menyimpan kunci untuk menandatangani token agen, ke direktori Compose yang baru. Gunakan `cp -a` dan tambahkan `sudo` jika direktori tersebut dimiliki oleh root. Kemudian, ulangi pengeditan `volumes:` Anda di `docker-compose.yml` yang baru.

### Server dengan autoscaling

**Berlaku jika:** Anda menggunakan autoscaling untuk server Anda di Kubernetes, dan Anda menghentikannya untuk peningkatan versi, rollback, atau pemulihan.

Perintah `helm upgrade` yang biasa untuk server membiarkannya pada nol replika. Untuk memulainya, jalankan perintah tersebut dua kali berturut-turut:

1. Jalankan perintah dengan tambahan `--set server.autoscaling.enabled=false --set server.replicas=2`. Jika gagal, pertahankan opsi tersebut saat Anda mencoba lagi.
2. Saat server sudah siap, jalankan tanpa opsi tersebut untuk mengaktifkan kembali autoscaling. Jumlah server sempat turun menjadi satu.

Jika Helm melaporkan konflik, ikuti [perbaikan untuk konflik `.spec.replicas`](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#replicas-conflict).

### Volume dari sesi yang dihapus

**Berlaku jika:** Anda meningkatkan versi dari 0.16.0 atau lebih lama di Kubernetes.

Peningkatan versi dapat menghapus secara permanen volume `/workspace` dari sesi yang telah dihapus atau hilang dalam pemulihan. Untuk menyimpan file-filenya, salin selagi rilis lama masih berjalan:

1. Temukan sesi-sesi tersebut di log dispatcher, yang mengelola sandbox suatu environment. Jalankan perintah ini untuk setiap environment dengan namespace-nya sebagai pengganti `cma`:

   ```bash
   kubectl -n cma logs deployment/cma-dispatcher --since=6m \
     | grep "could not check the claim's session" | grep "403 Forbidden"
   ```

   Setiap baris menyebutkan sebuah sesi setelah `session_id`. Dispatcher menulis baris-baris ini setiap 5 menit, jadi jika sebuah sesi tidak ada, tunggu dan jalankan perintah lagi.

2. Salin file yang Anda perlukan dari volume sesi-sesi tersebut dengan alat Kubernetes Anda sendiri.

### Nama objek dan perintah sebelumnya

**Berlaku jika:** Anda pertama kali menginstal 0.15.0 atau lebih lama, yang menggunakan nama `cma-onprem` di mana rilis selanjutnya menggunakan `cma-server`.

#### Nama objek Kubernetes

Dengan `earlierNames: true` di file values server, objek Anda mempertahankan nama sebelumnya di setiap peningkatan versi. Saat sebuah perintah dalam dokumentasi ini menyebutkan salah satu objek berikut, gunakan nama Anda untuk objek tersebut:

| Objek | Nama dalam dokumentasi ini | Nama Anda |
| ----- | ----- | ----- |
| Deployment dan Service server | `cma-server` | `cma-onprem` |
| Job migrasi | `cma-server-migrate` | `cma-onprem-migrate` |
| Job setiap environment | `cma-server-environment-<name>` | `cma-onprem-environment-<name>` |
| Secret untuk kata sandi database | `cma-server-db` | `cma-onprem-db` |
| Secret untuk kredensial penyedia inferensi | `cma-server-upstream` | `cma-onprem-upstream` |
| Secret untuk kunci API server dan kunci enkripsi | `cma-server-keys` | `cma-onprem-server` |

Pengaturan ini tidak memengaruhi namespace `cma-server` atau image `cma-server-image`.

#### Nama Service untuk egress gateway

Setiap file values sandbox yang mengatur `egress.mode: gateway` harus menyebutkan dua Service server, atau `helm upgrade` akan gagal. Dengan `earlierNames: true`, tambahkan nilai-nilai ini:

```yaml
egress:
  gateway:
    serverService: cma-onprem
    serverEgressService: cma-onprem-egress
```

Dengan `earlierNames: false`, gunakan `cma-server` dan `cma-server-egress` sebagai gantinya.

#### Nama perintah saat rollback

Saat Anda melakukan rollback, gunakan nama dari rilis lama dalam perintah Anda:

* **0.15.0 atau lebih lama:** Service Compose `cma-server` bernama `cma-onprem`.
* **0.14.0 atau lebih lama:** Perintah `cma-server-admin` bernama `cma-onprem-admin`.

### Path Compose sebelumnya

**Berlaku jika:** Anda meningkatkan versi dari 0.15.0 atau lebih lama di Docker Compose, dan Anda menambahkan file Compose atau mount milik Anda sendiri.

Rilis baru menyimpan file Compose-nya satu tingkat lebih dalam di `compose` dan menggunakan path yang berbeda di dalam container. Lakukan perubahan ini di `.env`, `compose.config.yaml`, dan file Compose yang baru, atau server tidak dapat menemukan file Anda:

| Yang perlu diubah | Dari | Menjadi |
| ----- | ----- | ----- |
| Path relatif di file Compose milik Anda sendiri | `./bin`, misalnya | `../bin` |
| Service server di file Compose milik Anda sendiri | `cma-onprem` | `cma-server` |
| Path container di bawah `/etc` | `/etc/cma-onprem/` | `/etc/cma-server/` |
| Path container di bawah `/run` | `/run/cma-onprem/` | `/run/cma-server/` |

Dalam baris `volumes:`, path container muncul setelah titik dua pertama. Jangan mengganti nama path host sebelum titik dua tersebut, atau Docker akan me-mount direktori kosong.

## Database

### PgBouncer dalam mode transaksi

**Berlaku jika:** Server Anda menjangkau database melalui PgBouncer dalam mode transaksi, termasuk PgBouncer bawaan Azure.

Dalam mode transaksi, rilis 0.20.0 memerlukan PgBouncer 1.26 atau yang lebih baru, atau sesi agen dapat berakhir secara permanen. Namun, rilis lama dapat macet di belakang 1.26 atau yang lebih baru, jadi keluar dari mode transaksi sebelum Anda meningkatkan versi. Permintaan dapat gagal selama Anda beralih, jadi pilih waktu yang sepi.

Di database dan pool mana pun, izinkan 29 koneksi untuk setiap server di Docker Compose atau 58 di Kubernetes. Kemudian, beralih ke salah satu dari opsi berikut:

* **Koneksi langsung:** Arahkan connection string server Anda (`database.url` di Kubernetes) ke database itu sendiri. Ubah file kedua rilis sehingga rollback juga terhubung secara langsung. Kemudian, terapkan perubahan tersebut hanya pada rilis yang sedang berjalan saat ini.
* **Mode sesi:** Pertahankan PgBouncer dan ubah modenya.

Jika PgBouncer mengubah mode tanpa dimulai ulang, beberapa permintaan API gagal, dan sesi dapat berhenti merespons selama beberapa menit kecuali Anda memulai ulang server Anda. Untuk beralih ke mode sesi, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Atur mode">
    Atur `pool_mode` ke `session` di `pgbouncer.ini` atau di pengaturan penyedia Anda, termasuk override apa pun untuk database atau pengguna Anda.
  </Step>

  <Step title="Hubungkan kembali server Anda">
    Jika Anda menjalankan PgBouncer sendiri, hentikan dengan perintah `SHUTDOWN`-nya dan mulai lagi.

    Jika Anda memuat ulang PgBouncer sebagai gantinya atau penyedia Anda yang mengelolanya, mulai ulang server Anda tepat setelah perubahan:

    * **Kubernetes:** Jalankan `kubectl -n cma-server rollout restart deployment -l anthropic.com/role=server`.
    * **Docker Compose:** Di direktori stack yang sedang berjalan, jalankan `docker compose restart cma-server` (`cma-onprem` pada 0.15.0 atau lebih lama).
  </Step>
</Steps>

Setelah beralih dengan cara mana pun, tunggu hingga semua proses mulai ulang selesai. Kemudian, [mulai sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api#start-a-session) untuk memeriksa bahwa server Anda berfungsi.

Saat Anda yakin akan tetap menggunakan 0.20.0, Anda dapat kembali ke mode transaksi pada PgBouncer 1.26 atau yang lebih baru.

### Connection string

Periksa setiap connection string di [pengaturan database](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#database) Anda.

Dari rilis mana pun Anda meningkatkan versi, server hanya dapat dimulai jika string Anda mengikuti aturan berikut:

* **Host:** Sebutkan host di dalam string, di file layanan PostgreSQL-nya, atau di `PGHOST`.
* **Port:** Berikan satu port saja atau satu port untuk setiap host.
* **Nama pengguna:** Jangan gunakan `:` di dalamnya.
* **Kata sandi:** Letakkan hanya setelah nama pengguna dalam URL, di kunci `password`, atau di `PGPASSWORD`. Jangan letakkan `password=` di dalam nilai lain.
* **Tanda kutip dalam string `key=value`:** Jika ada kunci lain setelah `password` atau `sslpassword`, apit kata sandi dengan tanda kutip tunggal. Escape setiap tanda kutip atau backslash di dalamnya dengan backslash.
* **Nilai berulang dalam URL:** Query (bagian setelah `?`) tidak boleh menyebutkan pengguna, kata sandi, host, port, atau database yang berbeda dari bagian URL lainnya. Jika berbeda, pertahankan nilai query dan hapus nilai yang satunya.
* **TLS:** Gunakan parameter `sslmode` alih-alih `ssl`.
* **Channel binding:** Hapus `channel_binding=require` jika login menggunakan token atau metode lain selain kata sandi SCRAM.

Jika Anda meningkatkan versi dari 0.17.0 atau lebih lama, migrasi atau server juga gagal dalam kasus-kasus berikut:

* **Migrasi terhubung melalui pooler dalam mode transaksi:** Berikan koneksi langsung di `migrate.database.url` di file values server (Kubernetes) atau di `store.migrate_database_url` (Docker Compose).
* **String-string menjangkau database yang berbeda:** Jika Anda mengatur `store.control_database_url` atau `store.listen_database_url`, arahkan ke database yang sama dengan `store.database_url`.

## Proses masuk dan akses

### Layanan otorisasi milik Anda sendiri

**Berlaku jika:** Layanan otorisasi milik Anda sendiri, yang juga disebut policy engine, mengontrol akses sebagai pengganti peran bawaan.

Rilis 0.20.0 mengganti nama beberapa tindakan yang diizinkan atau ditolak oleh aturan Anda, dan memecah tindakan lainnya menjadi tindakan yang lebih sempit.

<Warning>
  Aturan yang ditulis untuk nama tindakan lama dapat secara diam-diam memberikan akses lebih banyak dari yang Anda maksudkan. Aturan yang menolak nama lama tidak menolak nama yang baru.
</Warning>

Untuk mempertahankan akses yang sama, perbarui layanan Anda sebelum Anda meningkatkan versi server:

1. Tambahkan nama tindakan baru ke aturan dan grant Anda. Untuk tabel nama, cari `authorizer@v1` di [dokumentasi dalam arsip baru](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start).
2. Tinjau setiap aturan yang mencocokkan tindakan berdasarkan pola. Misalnya, mengizinkan setiap tindakan `list` memungkinkan orang membaca memori satu sama lain di 0.20.0.
3. Di pengaturan rilis baru (`server.config` di Kubernetes), ubah `auth.server/authorizer@v1` menjadi `auth.server/authorizer@v2`. Rilis 0.20.0 tidak dapat dimulai dengan `@v1`, dan rilis lama hanya menerima `@v1`.
4. Jika layanan Anda atau proxy-nya memeriksa header `X-Cma-Extension-Interface`, buat agar menerima kedua versi.

Pertahankan nama tindakan lama di aturan Anda selama Anda mungkin melakukan rollback, karena rilis lama masih menggunakannya.

### Issuer yang digunakan bersama oleh organisasi lain

**Berlaku jika:** Anda meningkatkan versi dari 0.17.0 atau lebih lama, dan penyedia identitas Anda memiliki satu `issuer_url` untuk semua pelanggannya. Google dan GitHub Actions adalah contohnya.

Orang di luar organisasi Anda dapat memperoleh token yang valid dari penyedia seperti itu, sehingga hanya entri `roles` Anda yang mencegah mereka masuk. Rilis baru menolak untuk dimulai dengan beberapa entri yang tidak aman, tetapi tidak mendeteksi semuanya.

Ubah [entri issuer](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#issuer-entries) penyedia agar mengikuti aturan di [Penyedia yang digunakan bersama oleh organisasi lain](https://platform.claude.com/docs/id/managed-agents/self-hosted/configure#shared-issuer).

### Issuer tanpa HTTPS

**Berlaku jika:** Anda meningkatkan versi dari 0.17.0 atau lebih lama, dan sebuah `issuer_url` diawali dengan `http://`. [Penyedia masuk tiruan](https://platform.claude.com/docs/id/managed-agents/self-hosted/quickstart#try-the-console-on-your-server) dari quickstart dikecualikan.

Rilis baru tidak dapat dimulai sampai [penyedia identitas](https://platform.claude.com/docs/id/managed-agents/self-hosted/configure#single-sign-on) Anda menggunakan HTTPS. Server Anda mencatat siapa pemilik suatu sumber daya berdasarkan `name` entri issuer dan subject pemanggil, yaitu ID yang dipilih oleh `subject_claim`.

<Warning>
  Pertahankan penyedia, `name` entri, dan subject yang sama. Jika tidak, pemanggil dapat kehilangan akses ke sumber daya mereka sendiri atau mengambil alih milik orang lain.
</Warning>

Untuk memindahkan issuer ke HTTPS, ikuti langkah-langkah berikut:

1. Periksa bahwa setiap pemanggil memiliki subject yang sama di alamat HTTPS. Jika tidak, berhenti dan ikuti [dokumentasi dalam arsip baru](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start).

2. Di layanan Anda yang lain, tambahkan URL HTTPS ke setiap aturan yang mencocokkan URL issuer. Jika Anda melewatkan aturan penolakan, aturan tersebut secara diam-diam berhenti berlaku. Periksa tempat-tempat berikut:

   * Aturan dan grant layanan otorisasi milik Anda sendiri
   * Aturan pada claim `actor_iss` dari [token agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#agent-identity)
   * Aturan pada header yang Anda isi dengan `from: creator_issuer`
   * Aturan pada `principal.issuer` dalam permintaan callback untuk [token berumur pendek](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider#short-lived-tokens)

3. Ubah claim `iss` penyedia dan `issuer_url` rilis yang sedang berjalan secara bersamaan. Selama keduanya berbeda, server Anda menolak semua token dari penyedia tersebut.

4. Atur `issuer_url` yang sama di pengaturan rilis baru.

### Claim token agen

**Berlaku jika:** Anda meningkatkan versi dari 0.17.0 atau lebih lama, dan salah satu layanan Anda [memverifikasi token agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#agent-identity).

Claim `sub` memiliki format yang berbeda di rilis baru, sehingga aturan penolakan pada format lama secara diam-diam berhenti berlaku. Cocokkan berdasarkan `agent_id` sebagai gantinya. Jika layanan Anda memercayai beberapa issuer, cocokkan juga berdasarkan `iss`.

Jika sebuah aturan harus menggunakan `sub`, buat agar mencocokkan nilai saat ini dan format baru. Format baru diakhiri dengan `/issuers/<tenant>/agent/<agent-id>`, di mana `<tenant>` biasanya adalah `default`.

Rilis baru juga menambahkan claim `nbf`, yang diatur ke 15 detik sebelum `iat`. Jika layanan Anda membatasi masa berlaku token, ukur dari `iat`. Jangan wajibkan `nbf` selama Anda mungkin masih melakukan rollback, karena rilis lama tidak mengirimkannya.

## Kunci dan secret

### Secret yang dapat terekspos oleh rilis sebelumnya

Secret yang terekspos oleh rilis sebelumnya tetap valid sampai Anda menggantinya. Anda dapat memperbaiki kasus-kasus berikut sebelum meningkatkan versi:

* **Anda memberikan kunci environment kepada `cma-server-admin` sebagai pengganti ID:** Kunci tersebut mungkin ada di log server. Cari kunci environment (`sk-ant-oat01-...`) di log Anda dan [ganti setiap kunci environment](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#replace-an-environment-key-for-your-own-workers) yang Anda temukan.
* **Worker milik Anda sendiri memiliki kunci API server di variabel lingkungan:** Agen dapat membaca kunci tersebut. Hapus dari worker terlebih dahulu. Kemudian, ganti seperti Anda mengganti [kunci API server contoh](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#placeholder-key) dan ganti kunci environment Anda.
* **Worker milik Anda sendiri menggunakan skrip sandboxing `srt`:** Kode sandbox dapat membaca kunci environment. Siapkan kembali skrip dan kebijakannya dari [dokumentasi dalam arsip baru](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start). Kemudian, ganti kunci environment.

Jika Anda merotasi kunci enkripsi karena mungkin telah bocor, siapa pun yang memiliki kunci sebelumnya dan cadangan lama masih dapat menandatangani token worker. Ganti kunci penandatanganan selama peningkatan versi, tepat setelah Anda [mencadangkan database](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#back-up-the-database):

1. Pastikan setiap server telah berhenti. Di Docker Compose, tetap berada di direktori Compose lama dan jalankan `docker compose stop cma-server` (`cma-onprem` pada 0.15.0 atau lebih lama).

2. Jalankan `DELETE FROM store_config WHERE key = 'worker_token_key';` di database Anda. Rilis baru membuat kunci lain saat dimulai. Di Docker Compose, gunakan perintah ini:

   ```bash
   echo "DELETE FROM store_config WHERE key = 'worker_token_key';" \
     | docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
   ```

Jika Anda sudah meningkatkan versi, terlebih dahulu [hentikan pekerjaan yang berjalan](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#run-the-upgrade). Kemudian, ikuti kedua langkah tersebut dan [jalankan rilis baru](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#start-the-new-release) lagi. Di Docker Compose, gunakan direktori stack yang sedang berjalan di seluruh langkah.

Jika Anda menggunakan egress gateway, cari juga kredensial `environment_variable` yang nilainya berisi `%25` atau diakhiri dengan `%2`. Kode sandbox dapat membaca nilai-nilai tersebut. Ganti setelah Anda meningkatkan versi setiap egress gateway agar penggantinya juga tidak terekspos.

[Dokumentasi dalam arsip baru](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start) mencakup hal lain yang perlu diperiksa setelah terjadi kebocoran.

### Kunci API server contoh

**Berlaku jika:** Anda meningkatkan versi dari 0.17.0 atau lebih lama, dan kunci API server Anda adalah nilai contoh `<pick-a-strong-server-api-key>`.

Nilai tersebut diketahui publik, dan rilis baru tidak dapat dimulai dengannya. Ganti pada rilis yang sedang berjalan saat tidak ada sesi yang berjalan. Setelah Anda memulai ulang server, klien yang masih mengirimkan kunci contoh akan mendapatkan error `401`.

<Tabs>
  <Tab title="Kubernetes">
    Jika alat seperti Argo CD mengelola deployment Anda, nonaktifkan sinkronisasi otomatisnya, atau alat tersebut dapat membatalkan perubahan Anda dan memulai ulang apa yang Anda hentikan. Biarkan tetap nonaktif hingga semuanya berjalan kembali dan sumber alat tersebut sesuai dengan apa yang Anda deploy.

    Kemudian, ganti kuncinya:

    1. Hentikan klien Anda dan worker milik Anda sendiri, seperti pada langkah 1 dan 2 dari [Menghentikan pekerjaan yang berjalan](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#run-the-upgrade). Tunggu 1 menit lebih lama dari `sandbox.idleTimeout` agar sandbox menyimpan file memory store mereka. Secara default, waktu tunggunya adalah 6 menit (31 pada 0.15.0 atau lebih lama).
    2. Buat kunci dengan `openssl rand -hex 32`.
    3. Atur sebagai `CMA_SERVER__API_KEY` di Secret `cma-server-keys`. Ubah hanya nilai tersebut, karena Secret ini juga menyimpan kunci enkripsi Anda. Jika objek Anda memiliki [nama sebelumnya](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#object-names), Secret-nya adalah `cma-onprem-server`.
    4. Jalankan `kubectl -n cma-server logs -l anthropic.com/role=server --prefix --tail=-1 > incident.log`. Proses restart menghapus log, yang Anda perlukan untuk memeriksa penyalahgunaan.
    5. Skalakan Deployment server ke nol. Saat pod-nya sudah hilang, skalakan kembali.
    6. Berikan kunci tersebut kepada klien Anda. Kemudian, mulai kembali klien dan worker milik Anda sendiri.
  </Tab>

  <Tab title="Docker Compose">
    Siapkan terminal tempat Anda menjalankan perintah Compose:

    * Jalankan `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`. Jika tidak, Compose akan meneruskan nilai-nilai variabel tersebut ke server Anda, yang menggunakannya untuk panggilan model.
    * Jika stack Anda menggunakan file Compose tambahan, cantumkan setiap file dalam `COMPOSE_FILE`, termasuk `docker-compose.yml` dan `docker-compose.override.yml` jika ada. Misalnya, jalankan `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`.
    * Jika stack Anda memiliki nama proyek kustom, ekspor nama tersebut sebagai `COMPOSE_PROJECT_NAME`.

    Kemudian, ganti kuncinya:

    1. Hentikan klien Anda dan worker milik Anda sendiri, seperti pada langkah 1 dan 2 dari [Menghentikan pekerjaan yang berjalan](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#run-the-upgrade). Tunggu 1 menit lebih lama dari `CMA_SANDBOX_MAX_IDLE` di `.env` rilis yang sedang berjalan agar sandbox menyimpan file memory store mereka. Secara default, waktu tunggunya adalah 2 menit.
    2. Buat kunci dengan `openssl rand -hex 32`.
    3. Atur sebagai `CMA_SERVER__API_KEY` di `.env` lama maupun yang baru.
    4. Di terminal tempat Anda menjalankan perintah Compose, buka direktori Compose rilis yang sedang berjalan. Setelah peningkatan versi, itu adalah direktori yang baru. Jalankan `docker compose logs --no-color > incident.log`. Proses restart menghapus log, yang Anda perlukan untuk memeriksa penyalahgunaan.
    5. Jalankan `docker compose up -d` untuk memulai ulang server.
    6. Berikan kunci tersebut kepada klien Anda. Kemudian, mulai kembali klien dan worker milik Anda sendiri.
  </Tab>
</Tabs>

Untuk berjaga-jaga jika seseorang menggunakan kunci contoh, [cabut setiap kunci environment](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#replace-an-environment-key-for-your-own-workers) yang tidak Anda kenali. Periksa juga agen dan kredensial vault Anda untuk melihat adanya perubahan. [Dokumentasi dalam arsip baru](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start) memiliki pemeriksaan lebih lanjut untuk kunci yang bocor.

## Jaringan

### Proxy, firewall, dan model gateway

**Berlaku jika:** Anda meningkatkan versi dari 0.16.0 atau lebih lama, dan lalu lintas ke atau dari server Anda melewati proxy, firewall, atau model gateway.

#### Lalu lintas ke server Anda

<Warning>
  Di Kubernetes, dispatcher yang mengelola sandbox dapat menghapus file sesi jika Anda mengubah proxy-nya atau `ANTHROPIC_BASE_URL` selagi dispatcher berjalan.
</Warning>

Untuk mengubah proxy atau alamat dispatcher di Kubernetes, ikuti langkah-langkah berikut:

1. Ikuti [Menghentikan pekerjaan yang berjalan](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#run-the-upgrade) sampai dengan langkah 3, yang menghentikan dispatcher dan sandbox-nya. Biarkan server Anda tetap berjalan.
2. Siapkan proxy atau alamat baru dan baca sebuah sesi melaluinya. Lanjutkan hanya saat permintaan tersebut mengembalikan `200`.
3. Tambahkan pengaturan dispatcher apa pun ke file values sandbox kedua rilis. Terapkan dengan chart rilis yang sedang berjalan dan [selesaikan konflik `.spec.replicas` apa pun](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#replicas-conflict). Setelah diterapkan, mulai dispatcher setiap environment dengan `kubectl -n cma scale deployment cma-dispatcher --replicas=1`, dengan hanya mengubah namespace.
4. Mulai kembali worker milik Anda sendiri dan klien Anda.

Permintaan ke rilis baru dapat gagal dalam kasus-kasus berikut:

* **Proxy atau firewall Anda memiliki aturan untuk path `/cma-onprem/`:** Tambahkan aturan yang sama untuk `/cma-server/`, yang dipanggil oleh rilis baru. Pertahankan juga aturan lama, karena sandbox lama dan konsol di server Anda masih menggunakannya.
* **`ANTHROPIC_BASE_URL` dispatcher Kubernetes menjawab dengan redirect:** Atur ke alamat akhir server Anda, karena dispatcher baru tidak mengikuti redirect.

#### Lalu lintas ke penyedia inferensi Anda

Panggilan model dari rilis baru dapat gagal dalam kasus-kasus berikut:

* **Proxy menambahkan `cache_control` ke panggilan model:** Nonaktifkan perilaku tersebut.
* **Proxy memfilter permintaan ke Claude API:** Izinkan header `anthropic-beta` dan field `thinking.block_binding`. Jika tidak bisa, nonaktifkan pengaturan [thinking sebelumnya](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#earlier-thinking).
* **Model gateway `anthropic-messages` menolak streaming:** Atur `inference.gateway.streaming` ke `false`.
* **Model gateway `anthropic-messages` menolak alat web:** Hapus setiap pengaturan `web_tools`. Server Anda kemudian menolak agen yang menyebutkan alat web dan membiarkan alat tersebut aktif. Agen lain kehilangan alat tersebut tanpa error.

### Header kustom dan telemetri

Rilis 0.20.0 memperlakukan pengaturan berikut secara berbeda dari 0.18.0:

* **Header kustom:** Server membaca garis bawah dalam nama `inference.headers` sebagai tanda hubung, dan tidak dapat dimulai dengan nama yang dicadangkan atau berulang. Misalnya, hapus `x_api_key`, yang menjadi `x-api-key` yang dicadangkan. Jika dua nama hanya berbeda pada `_` dan `-`, pertahankan salah satunya.
* **Ekspor trace:** Jika Anda mengekspor trace, server meneruskan header `tracestate` pemanggil bersama dengan `traceparent`. Izinkan `tracestate` pada server MCP atau model gateway mana pun yang menolak header yang tidak dikenal.
* **Ekspor log:** Hapus pengaturan `OTEL_LOGS_EXPORTER`, yang diabaikan oleh 0.18.0, kecuali Anda ingin mengekspor log server. Dengan `otlp`, log dikirim ke OpenTelemetry collector Anda, dan baris-barisnya dapat mengidentifikasi orang. Dengan nilai selain `otlp`, `console`, atau `none`, server tidak dapat dimulai.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Meningkatkan Claude Managed Agents yang di-host sendiri" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade">
    Kembali ke langkah-langkah peningkatan versi.
  </Card>

  <Card title="Pemecahan masalah Claude Managed Agents yang di-host sendiri" icon="tool" href="https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting">
    Perbaiki peningkatan versi yang macet atau gagal.
  </Card>
</CardGroup>
