---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/restore-a-backup
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 7cf9be9310bf6127182c7ec5788672acd8c961acacb6b1b7da2a0c143404e1c3
---

---
title: Memulihkan cadangan database
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/restore-a-backup
description: Ganti database dari deployment Claude Managed Agents yang di-host sendiri dengan cadangan dan jalankan rilis asal cadangan tersebut.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

## Siapa yang perlu memulihkan cadangan

Pulihkan cadangan ketika Anda [melakukan rollback atas upgrade](https://platform.claude.com/docs/id/managed-agents/self-hosted/roll-back) Claude Managed Agents yang di-host sendiri dan rilis lama menolak database yang telah dimigrasikan.

Anda juga dapat memulihkan tanpa mengganti rilis. Dalam hal ini, “lama” dan “baru” dalam langkah-langkah ini sama-sama berarti rilis yang Anda jalankan.

<Warning>
  Pemulihan membuang semua yang telah ditulis klien sejak cadangan dimulai.
</Warning>

Pemulihan memengaruhi pekerjaan agen Anda dengan cara-cara berikut:

* **File workspace:** Sesi yang dibuat sejak pencadangan kehilangan file `/workspace` mereka kecuali Anda [menyalin file tersebut](https://platform.claude.com/docs/id/managed-agents/self-hosted/restore-a-backup#copy-files).
* **Output Files API:** Output yang ditulis setelah pencadangan akan hilang, jadi [unduh output yang Anda perlukan](https://platform.claude.com/docs/id/managed-agents/self-hosted/files#download-outputs) selagi rilis baru masih berjalan.
* **Giliran yang belum selesai:** Giliran tersebut akan dijalankan lagi, sehingga pemanggilan alatnya dapat terulang.

Pemulihan juga mencabut jeda agen yang dilakukan kemudian, termasuk yang berasal dari deteksi risiko. Kecuali Anda yakin bahwa tidak ada agen yang dijeda dan tidak ada sandbox yang dihentikan paksa sejak pencadangan, ikuti [Mempertahankan jeda selama pemulihan database](https://platform.claude.com/docs/id/managed-agents/self-hosted/keep-a-pause-through-a-database-restore). Halaman tersebut akan mengarahkan Anda kembali ke sini untuk langkah-langkah pemulihan.

Jika Anda menggunakan workload authorization grants, pemulihan dapat menghapus kredensialnya. Baca [aturan rollback untuk grants](https://platform.claude.com/docs/id/managed-agents/self-hosted/workload-authorization-grants#if-you-roll-back-an-upgrade) terlebih dahulu.

## Sebelum Anda memulai

Untuk memulihkan cadangan, Anda memerlukan hal-hal berikut:

* **Cadangan dan kunci cadangannya:** Anda membuat keduanya saat Anda [mencadangkan database](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#back-up-the-database). Dalam perintah, ganti `cma_server-<old-version>.dump.age` dan `cma-backup.agekey` dengan path keduanya.
* **`age`:** Perintah yang memuat cadangan akan mendekripsinya dengan [alat enkripsi `age`](https://age-encryption.org). Gunakan versi 1.4.0 atau yang lebih baru.
* **Arsip dan pengaturan rilis lama:** Jika belum, [siapkan file rilis lama](https://platform.claude.com/docs/id/managed-agents/self-hosted/roll-back#prepare-the-old-files) dan [matikan pembersihan idle](https://platform.claude.com/docs/id/managed-agents/self-hosted/roll-back#turn-off-idle-cleanup).
* **Ruang disk untuk dua database:** Database Anda saat ini tetap ada hingga Anda menghapusnya.
* **Login administrator database, jika Anda melakukan deployment di Kubernetes:** Anda menggunakannya untuk membuat, mengganti nama, dan menghapus database.

## Memuat cadangan ke database kedua

Hentikan klien Anda dan worker apa pun yang Anda jalankan sendiri. Kemudian, muat cadangan ke database tersendiri sehingga pemuatan yang gagal tidak dapat merusak database Anda saat ini.

Setiap role PostgreSQL dapat terhubung ke database baru dan membaca teks sesi aktifnya. Jika database Anda saat ini membatasi `CONNECT` atau memiliki default privileges, ulangi pengaturan tersebut segera setelah Anda membuat database kedua.

<Tabs>
  <Tab title="Kubernetes">
    1. Temukan connection string (string koneksi) Anda, yang menyebutkan `<database>` dan `<role>`, di `migrate.database.url` dalam file nilai server. Jika nilai tersebut tidak diatur, gunakan `database.url`. Hilangkan kata sandi apa pun, karena perintah akan memintanya. Arahkan setiap jalur sertifikat ke salinan yang ada di mesin ini.

    2. Hubungkan ke database `postgres` sebagai administrator database dan buat database kedua:

       ```sql
       CREATE DATABASE <database>_restored OWNER <role>;
       ```

    3. Muat cadangan dengan `pg_restore` yang memiliki versi mayor yang sama dengan server database Anda. Dalam connection string, ubah database menjadi `<database>_restored`.

       ```bash
       age -d -i cma-backup.agekey cma_server-<old-version>.dump.age \
         | PGSSLMODE=require pg_restore -d '<connection-string-for-restored-database>' --no-owner --exit-on-error
       ```

    Jika Anda mendapatkan error, perbaiki penyebabnya, jalankan `DROP DATABASE <database>_restored;`, lalu ulangi langkah 2 dan 3.
  </Tab>

  <Tab title="Docker Compose">
    Siapkan terminal tempat Anda menjalankan perintah Compose:

    * Jalankan `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`. Jika tidak, Compose akan meneruskan nilai-nilai variabel tersebut ke server Anda, yang menggunakannya untuk panggilan model.
    * Jika stack Anda menggunakan file Compose tambahan, cantumkan setiap file dalam `COMPOSE_FILE`, termasuk `docker-compose.yml` dan `docker-compose.override.yml` jika ada. Misalnya, jalankan `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`.
    * Jika stack Anda memiliki nama proyek kustom, ekspor nama tersebut sebagai `COMPOSE_PROJECT_NAME`.

    Gunakan terminal ini untuk setiap perintah `docker compose` dalam pemulihan. Agar hanya database yang tetap berjalan, ikuti langkah-langkah berikut:

    1. Jalankan `unset CMA_SANDBOX_WORKSPACE_KEEP`, karena nilai di terminal Anda dapat menyalakan kembali pembersihan idle.
    2. Jalankan `docker compose down` di direktori Compose tempat Anda terakhir kali menjalankan stack. Setelah deploy ulang yang gagal, itu adalah direktori lama.
    3. Buka direktori Compose lama dan tetap di sana selama sisa proses pemulihan.
    4. Jalankan database dengan `docker compose up -d --wait postgres`.

    Buat database kedua dan muat cadangan ke dalamnya. Biarkan `$POSTGRES_USER` dan `$POSTGRES_DB` apa adanya, karena container yang menetapkannya.

    ```bash
    docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d postgres \
        -c "DROP DATABASE IF EXISTS ${POSTGRES_DB}_restored" -c "CREATE DATABASE ${POSTGRES_DB}_restored"' \
      && age -d -i cma-backup.agekey cma_server-<old-version>.dump.age \
      | docker compose exec -T postgres sh -c 'pg_restore -U "$POSTGRES_USER" -d "${POSTGRES_DB}_restored" --no-owner --exit-on-error'
    ```

    Pemuatan yang berhasil akan mencetak `DROP DATABASE` dan `CREATE DATABASE` tanpa error setelahnya. Jika Anda mendapatkan error, perbaiki penyebabnya dan jalankan perintah tersebut lagi.

    Sampai Anda menukar database, Anda dapat kembali ke rilis baru. Jalankan `docker compose down` di sini lalu `docker compose up --build -d` di direktori Compose baru.
  </Tab>
</Tabs>

## Menukar database

Berikan nama database Anda saat ini kepada database yang dipulihkan sehingga pengaturan koneksi Anda tetap berfungsi. Database saat ini tetap ada di disk dengan `_upgraded` ditambahkan ke namanya.

<Tabs>
  <Tab title="Kubernetes">
    Jika alat seperti Argo CD mengelola deployment Anda, nonaktifkan sinkronisasi otomatisnya, atau alat tersebut dapat membatalkan perubahan Anda dan memulai ulang apa yang Anda hentikan. Biarkan tetap nonaktif hingga semuanya berjalan kembali dan sumber alat tersebut sesuai dengan apa yang Anda deploy.

    Atur `$server` ke nama Deployment server Anda:

    ```bash
    server=$(kubectl -n cma-server get deployment -l anthropic.com/role=server -o jsonpath='{.items[*].metadata.name}')
    echo "$server"
    ```

    Jika output kosong, periksa apakah `kubectl` mengarah ke cluster yang benar.

    Hentikan semuanya sebelum Anda menukar, atau sesi yang dibuat sejak pencadangan dapat kehilangan file-nya sebelum Anda menyalinnya:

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

    3. Hubungkan ke database `postgres` sebagai administrator database dan ganti nama kedua database:

       ```sql
       ALTER DATABASE <database> RENAME TO <database>_upgraded;
       ALTER DATABASE <database>_restored RENAME TO <database>;
       ```

       Jika sebuah database sedang digunakan, tutup koneksi yang dicantumkan oleh `pg_stat_activity`, seperti koneksi milik connection pooler. Kemudian, jalankan ulang setiap pernyataan yang gagal.

    4. Hubungkan ke `<database>` sebagai `<role>` dan jalankan `ANALYZE;` untuk membangun ulang statistik yang digunakan PostgreSQL untuk merencanakan kueri. Anda dapat mengabaikan peringatan tentang tabel sistem.
  </Tab>

  <Tab title="Docker Compose">
    1. Ganti nama kedua database:

       ```bash
       docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d postgres \
           -c "ALTER DATABASE $POSTGRES_DB RENAME TO ${POSTGRES_DB}_upgraded" \
           -c "ALTER DATABASE ${POSTGRES_DB}_restored RENAME TO $POSTGRES_DB"'
       ```

    2. Bangun ulang statistik yang digunakan PostgreSQL untuk merencanakan kueri:

       ```bash
       docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c ANALYZE'
       ```
  </Tab>
</Tabs>

## Mencabut kredensial yang sudah usang

Database yang dipulihkan menyimpan rahasia yang Anda miliki saat Anda mengambil cadangan, dan server Anda dapat menggunakannya segera setelah dimulai. Jika Anda telah mengganti atau menghapus kredensial vault sejak saat itu, cabut kredensial sebelumnya di layanan yang menerbitkannya.

Database juga menyimpan kunci yang menandatangani token worker. Jika Anda telah mengganti kunci tersebut sejak pencadangan, hapus kunci yang dipulihkan sehingga server Anda membuat kunci baru saat dimulai:

<Tabs>
  <Tab title="Kubernetes">
    Hubungkan ke `<database>` sebagai `<role>` dan jalankan pernyataan berikut:

    ```sql
    DELETE FROM store_config WHERE key = 'worker_token_key';
    ```
  </Tab>

  <Tab title="Docker Compose">
    Jalankan perintah berikut di direktori Compose lama:

    ```bash
    echo "DELETE FROM store_config WHERE key = 'worker_token_key';" \
      | docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
    ```
  </Tab>
</Tabs>

## Menghentikan jadwal dan alur kerja

Cadangan yang diambil pada 0.20.0 atau lebih baru dapat menyimpan pekerjaan yang dimulai ulang segera setelah server dimulai. Jika cadangan Anda berasal dari rilis yang lebih lama, lewati langkah ini.

### Menjeda deployment terjadwal

[Deployment terjadwal](https://platform.claude.com/docs/id/managed-agents/self-hosted/scheduled-deployments) berjalan sesuai jadwal di dalam cadangan, bahkan jika seseorang mengarsipkan, menjeda, atau mengeditnya kemudian. Untuk mencegahnya, jeda semuanya:

<Tabs>
  <Tab title="Kubernetes">
    Hubungkan ke `<database>` sebagai `<role>` dan jalankan pernyataan berikut:

    ```sql
    UPDATE deployments SET paused = TRUE, next_run_at = NULL
      WHERE archived_at IS NULL AND NOT paused RETURNING id;
    ```
  </Tab>

  <Tab title="Docker Compose">
    Jalankan perintah berikut di direktori Compose lama:

    ```bash
    docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
        -c "UPDATE deployments SET paused = TRUE, next_run_at = NULL WHERE archived_at IS NULL AND NOT paused RETURNING id"'
    ```
  </Tab>
</Tabs>

Simpan output-nya, yang mencantumkan ID yang Anda jeda.

### Mengakhiri run alur kerja

Server Anda melanjutkan setiap run [alur kerja dinamis](https://platform.claude.com/docs/id/managed-agents/self-hosted/dynamic-workflows) yang masih terbuka saat Anda mengambil cadangan, sehingga sebuah run dapat mengulangi tindakannya. Akhiri setiap run yang tidak boleh dilanjutkan. [Dokumentasi dalam arsip baru](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start) menunjukkan cara mencantumkan dan mengakhiri run dengan `cma-server sched` saat tidak ada server yang berjalan.

## Menjalankan server lama

Jika Anda telah merotasi kunci enkripsi sejak pencadangan, server Anda memerlukan kedua kunci di Secret atau `.env`-nya. Atur `CMA_STORE__CREDENTIALS_ENCRYPTION_KEY` ke kunci terbaru dan `CMA_STORE__CREDENTIALS_ENCRYPTION_KEYS_RETIRING` ke kunci yang dimiliki server Anda saat Anda mengambil cadangan.

Jalankan server tanpa sandbox-nya sehingga Anda dapat mengoreksi catatan yang dipulihkan terlebih dahulu. Jika rilis lama lebih awal dari 0.16.0, gunakan [nama layanan dan perintah sebelumnya](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#object-names) mulai dari sini.

<Tabs>
  <Tab title="Kubernetes">
    Jika Anda menggunakan autoscaling, `helm upgrade` yang biasa tidak akan memulai server yang dihentikan. Untuk memulainya, ikuti dua langkah di [Server dengan autoscaling](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#autoscaling).

    Dari direktori teratas arsip lama, lakukan deployment hanya untuk chart server:

    ```bash
    helm upgrade cma-server kubernetes/server/chart --namespace cma-server -f cma-server-values.yaml --wait
    ```

    Jika perintah gagal padahal server sudah siap, [periksa kunci environment dispatcher](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#if-the-key-check-fails), yang mungkin lebih baru daripada cadangan.
  </Tab>

  <Tab title="Docker Compose">
    Jalankan hanya layanan server. Jika stack Anda menggunakan `docker-compose.scale.yml`, tambahkan `lb` di akhir perintah untuk menjalankan load balancer juga.

    ```bash
    docker compose up --build -d cma-server
    ```
  </Tab>
</Tabs>

## Mengulangi perubahan yang dilakukan kemudian

Agen, environment, kredensial vault, dan sesi Anda kembali seperti saat di dalam cadangan. Demikian pula kunci environment yang digunakan worker untuk autentikasi: kunci yang Anda cabut kemudian berfungsi lagi, dan kunci yang Anda buat kemudian hilang.

Untuk memperbaruinya, hubungkan terlebih dahulu ke server Anda:

<Tabs>
  <Tab title="Kubernetes">
    Teruskan port server dan biarkan perintah tetap berjalan:

    ```bash
    kubectl -n cma-server port-forward --address 127.0.0.1 svc/$server 8400:8400
    ```

    Di terminal kedua, [arahkan klien Anda ke server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api#point-your-client-at-your-server). Gunakan terminal tersebut mulai dari sini.
  </Tab>

  <Tab title="Docker Compose">
    Di terminal kedua, [arahkan klien Anda ke server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api#point-your-client-at-your-server). Jangan jalankan `docker compose` di sana, karena perintah tersebut akan meneruskan variabel klien Anda ke server.
  </Tab>
</Tabs>

Kemudian, koreksi catatan di terminal kedua:

1. Ulangi perubahan yang Anda buat setelah pencadangan. Misalnya, jika Anda telah mengarsipkan sebuah agen, arsipkan lagi.

2. Dari direktori teratas arsip lama, cantumkan kunci setiap environment. Teruskan setiap ID dari `ant beta:environments list` sebagai `-env`:

   ```bash
   echo "$ANTHROPIC_API_KEY" | ./cma-server-admin list-keys \
     -base-url http://127.0.0.1:8400 -env env_01595EKxaaTTGwwY3kyXdtbs \
     -key-file - -all
   ```

3. Cabut setiap kunci yang telah Anda cabut sebelumnya. Teruskan ID-nya sebagai `-key-id`:

   ```bash
   echo "$ANTHROPIC_API_KEY" | ./cma-server-admin revoke-key \
     -base-url http://127.0.0.1:8400 -env env_01595EKxaaTTGwwY3kyXdtbs \
     -key-id etok_01AbCdEfGhIjKlMnOpQrStUv -key-file -
   ```

4. Jika kunci yang Anda buat untuk worker Anda sendiri hilang, berikan kunci baru kepada mereka:

   ```bash
   echo "$ANTHROPIC_API_KEY" | ./cma-server-admin mint-key \
     -base-url http://127.0.0.1:8400 -env env_01595EKxaaTTGwwY3kyXdtbs -key-file -
   ```

## Menyalin file yang Anda perlukan

Simpan file `/workspace` yang ingin Anda pertahankan ke file `.tar` untuk setiap sesi. Dalam pemulihan, sesi yang berisiko adalah sesi yang dibuat sejak pencadangan. Dalam deploy ulang 0.16.x atau lebih lama, sesi yang berisiko adalah semua sesi yang berjalan setelah upgrade, kapan pun sesi tersebut dibuat.

<Tabs>
  <Tab title="Kubernetes">
    1. Cantumkan setiap sandbox beserta sesi dan waktu pembuatannya. Gunakan namespace environment setelah `-n`. Di Google Kubernetes Engine (GKE), tulis `sandboxes` sebagai pengganti `sandboxclaims`.

       ```bash
       kubectl -n cma get sandboxclaims -o 'custom-columns=NAME:.metadata.name,SESSION:.metadata.labels.anthropic\.com/session-id,SANDBOX:.status.sandbox.name,CREATED:.metadata.creationTimestamp'
       ```

    2. Atur `$SANDBOX` ke nama di kolom `SANDBOX` (`NAME` di GKE) dan salin file-nya:

       ```bash
       SANDBOX=<sandbox-name>
       kubectl -n cma exec "$SANDBOX" -c worker -- tar -C /workspace -cf - . > "$SANDBOX.tar"
       ```

    3. Jika `kubectl` tidak menemukan pod, instal `jq` dan salin file melalui pod sementara:

       ```bash
       kubectl -n cma get sandbox "$SANDBOX" -o json | jq --arg volume "workspace-$SANDBOX" '{
         apiVersion: "v1", kind: "Pod", metadata: {name: ("copy-" + $volume)},
         spec: (.spec.podTemplate.spec | {
           runtimeClassName, nodeSelector, tolerations, imagePullSecrets, securityContext,
           automountServiceAccountToken: false, restartPolicy: "Never", terminationGracePeriodSeconds: 1,
           containers: [.containers[] | select(.name == "worker") | {
             name: "copy", image, resources, securityContext, command: ["sleep", "3600"],
             volumeMounts: [.volumeMounts[] | select(.mountPath == "/workspace") | .readOnly = true]}],
           volumes: [{name: "workspace", persistentVolumeClaim: {claimName: $volume, readOnly: true}}]})}' \
         | kubectl -n cma create -f - &&
         kubectl -n cma wait "pod/copy-workspace-$SANDBOX" --for=condition=Ready --timeout=5m &&
         kubectl -n cma exec "copy-workspace-$SANDBOX" -- tar -C /workspace -cf - . > "$SANDBOX.tar"
       kubectl -n cma delete pod "copy-workspace-$SANDBOX"
       ```
  </Tab>

  <Tab title="Docker Compose">
    1. Cantumkan volume sesi. Setiap volume `/workspace` diberi nama `<project>-ws-<session-id>`.

       ```bash
       docker volume ls --filter label=cma-server.workspace=true
       ```

       Untuk melihat kapan sebuah volume dibuat, jalankan `docker volume inspect <name>`.

    2. Salin file sebuah sesi. Ambil kedua nilai dari nama volumenya:

       ```bash
       project=<project>
       session=<session-id>
       docker volume inspect "$project-ws-$session" >/dev/null &&
       docker run --rm --pull never --user 0 --entrypoint tar \
         --mount "type=volume,source=$project-ws-$session,target=/workspace,readonly" \
         "$project-sandbox" -C /workspace -cf - . > "workspace-$session.tar"
       ```
  </Tab>
</Tabs>

Periksa bahwa `tar -tf` mencantumkan file yang Anda harapkan. File tersebut ditulis oleh agen, jadi perlakukan sebagai tidak tepercaya. Ekstrak file tersebut di direktori kosong dan jangan jalankan `git` di sana, bahkan melalui editor atau prompt shell.

Jika Anda melakukan deploy ulang, kembali ke [Men-deploy ulang rilis lama](https://platform.claude.com/docs/id/managed-agents/self-hosted/roll-back#deploy-the-old-release-again).

## Menjalankan sandbox

<Warning>
  Langkah ini menghapus secara permanen file `/workspace` dari sesi yang dibuat sejak pencadangan, bahkan ketika pembersihan idle dimatikan.
</Warning>

Jalankan kembali worker apa pun yang Anda hentikan. Kemudian, jalankan sandbox:

<Tabs>
  <Tab title="Kubernetes">
    Dari direktori teratas arsip lama, lakukan deployment chart sandbox, yang memulai ulang dispatcher. Jalankan perintah berikut untuk setiap environment dengan nama rilis Helm, namespace, dan file values sandbox-nya sendiri:

    ```bash
    helm upgrade cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
    ```
  </Tab>

  <Tab title="Docker Compose">
    Di terminal pertama Anda, jalankan sisa stack:

    ```bash
    docker compose up --build -d
    ```
  </Tab>
</Tabs>

## Memeriksa hasil dan membersihkan

Uji deployment dan kembalikan ke layanan:

1. [Mulai sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api#start-a-session) dan minta agen untuk menjalankan sebuah perintah.
2. Jika perintah berjalan, jalankan kembali klien Anda. Jika tidak, biarkan klien tetap berhenti dan [lakukan troubleshooting deployment Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting).
3. Periksa kapan aman untuk [menyalakan kembali pembersihan idle](https://platform.claude.com/docs/id/managed-agents/self-hosted/roll-back#turn-idle-cleanup-back-on).
4. Jika Anda menjeda deployment terjadwal, minta pembuatnya untuk melanjutkan kembali yang masih mereka inginkan.
5. Jika deployment yang dipulihkan menggunakan Files API, cantumkan file yang isinya telah hilang. Jalankan `cma-server files audit` seperti yang ditunjukkan dalam [dokumentasi di arsip baru](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start).

Database `_upgraded` masih menyimpan apa yang ditulis klien antara pencadangan dan pemulihan. Menghapusnya bersifat permanen, jadi tunggu hingga Anda yakin bahwa Anda tidak memerlukan catatan tersebut.

<Tabs>
  <Tab title="Kubernetes">
    Untuk menghapusnya, hubungkan ke database `postgres` sebagai administrator database dan jalankan pernyataan berikut:

    ```sql
    DROP DATABASE <database>_upgraded;
    ```
  </Tab>

  <Tab title="Docker Compose">
    Untuk menghapusnya, jalankan perintah berikut di direktori Compose lama:

    ```bash
    docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d postgres -c "DROP DATABASE ${POSTGRES_DB}_upgraded"'
    ```
  </Tab>
</Tabs>

## Menguji cadangan

Untuk memeriksa cadangan sebelum Anda mengandalkannya, muat cadangan ke database kedua lalu hapus database tersebut. Deployment Anda tetap berjalan, dan cadangan dinyatakan lolos jika berhasil dimuat tanpa error.

<Warning>
  Jangan jalankan server pada database kedua. Server tersebut akan menjalankan lagi giliran yang belum selesai dari cadangan dan memanggil penyedia inferensi serta server MCP Anda. Jika Anda menggunakan [Files API](https://platform.claude.com/docs/id/managed-agents/self-hosted/files), server tersebut juga dapat menghapus file yang Anda simpan.
</Warning>

Dalam perintah, ganti `cma_server-<old-version>.dump.age` dan `cma-backup.agekey` dengan path cadangan Anda dan kunci cadangannya.

<Tabs>
  <Tab title="Kubernetes">
    1. Temukan connection string (string koneksi) Anda, yang menyebutkan `<database>` dan `<role>`, di `migrate.database.url` dalam file nilai server. Jika nilai tersebut tidak diatur, gunakan `database.url`. Hilangkan kata sandi apa pun, karena perintah akan memintanya. Arahkan setiap jalur sertifikat ke salinan yang ada di mesin ini.

    2. Hubungkan ke database `postgres` sebagai administrator database dan buat database kedua:

       ```sql
       CREATE DATABASE <database>_restored OWNER <role>;
       ```

    3. Muat cadangan dengan `pg_restore` yang memiliki versi mayor yang sama dengan server database Anda. Dalam connection string, ubah database menjadi `<database>_restored`.

       ```bash
       age -d -i cma-backup.agekey cma_server-<old-version>.dump.age \
         | PGSSLMODE=require pg_restore -d '<connection-string-for-restored-database>' --no-owner --exit-on-error
       ```

    Jika Anda mendapatkan error, perbaiki penyebabnya, jalankan `DROP DATABASE <database>_restored;`, lalu ulangi langkah 2 dan 3.

    Setelah selesai, hapus database kedua sebagai administrator database:

    ```sql
    DROP DATABASE <database>_restored;
    ```
  </Tab>

  <Tab title="Docker Compose">
    Biarkan stack tetap berjalan dan buka direktori Compose-nya.

    Buat database kedua dan muat cadangan ke dalamnya. Biarkan `$POSTGRES_USER` dan `$POSTGRES_DB` apa adanya, karena container yang menetapkannya.

    ```bash
    docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d postgres \
        -c "DROP DATABASE IF EXISTS ${POSTGRES_DB}_restored" -c "CREATE DATABASE ${POSTGRES_DB}_restored"' \
      && age -d -i cma-backup.agekey cma_server-<old-version>.dump.age \
      | docker compose exec -T postgres sh -c 'pg_restore -U "$POSTGRES_USER" -d "${POSTGRES_DB}_restored" --no-owner --exit-on-error'
    ```

    Pemuatan yang berhasil akan mencetak `DROP DATABASE` dan `CREATE DATABASE` tanpa error setelahnya. Jika Anda mendapatkan error, perbaiki penyebabnya dan jalankan perintah tersebut lagi.

    Setelah selesai, hapus database kedua:

    ```bash
    docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d postgres -c "DROP DATABASE ${POSTGRES_DB}_restored"'
    ```
  </Tab>
</Tabs>

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Meningkatkan Claude Managed Agents yang di-host sendiri" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade">
    Lakukan upgrade lagi setelah Anda memperbaiki masalahnya.
  </Card>
</CardGroup>
