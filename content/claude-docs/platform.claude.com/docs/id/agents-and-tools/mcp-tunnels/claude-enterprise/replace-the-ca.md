---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 801faf1cd80425957172cdd4090ce328ec02690f38a26260ddd29842bd7d9696
---

---
title: Mengganti CA tunnel MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca
description: Pindahkan tunnel yang sedang berjalan ke otoritas sertifikat baru, baik CA tersebut dibuat oleh setup maupun disediakan oleh Anda.
---

Permintaan akan gagal ketika “certificate authority” (otoritas sertifikat), atau CA, dari tunnel MCP Anda kedaluwarsa, dan [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works) tidak memperbaruinya. Selesaikan penggantian sebelum [tanggal kedaluwarsa](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#track-expiry-dates) CA atau, jika Anda menyediakan CA beserta kuncinya, lebih dari 90 hari sebelumnya. Jika kredensial bocor, periksa terlebih dahulu [kapan merespons kebocoran](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#choose-a-response).

Jika Anda sudah memiliki tunnel pratinjau riset di claude.ai, baca terlebih dahulu [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview). Halaman untuk tunnel tersebut menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi).

## Pilih prosedur Anda

Temukan apa yang Anda sediakan saat melakukan deployment. Setiap instalasi `kubectl apply` atau Kustomize menggunakan baris terakhir dan langkah-langkah Helm. Untuk CA yang dicabut, baca terlebih dahulu [Jika CA dicabut](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#if-the-ca-was-revoked).

| Yang Anda sediakan | Nilai Helm | Layanan `setup` Docker Compose | Prosedur |
| ----- | ----- | ----- | ----- |
| Tidak ada sertifikat | Tidak ada `caSecret` atau `serverCertSecret` | `--register-ca` | [Ganti CA yang dibuat setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-the-ca-that-setup-created) |
| CA dan kuncinya | `caSecret` | `--ca-dir` | [Ganti CA Anda sendiri](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-your-own-ca) |
| Sertifikat server | `serverCertSecret` | Tidak ada | [Ganti CA sertifikat server Anda](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-the-ca-of-your-server-certificate) |

### Jika CA dicabut

Ikuti [prosedur untuk apa yang Anda sediakan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#choose-your-procedure), dengan perubahan berikut:

* Jika token koneksi bocor, deploy token baru terlebih dahulu, seperti yang dijelaskan dalam [Lakukan respons terhadap token yang bocor](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#respond-to-a-leaked-token).
* Lewati pencabutan CA lama.
* Jika prosedur menggunakan token setup, tetap minta Pemilik mencabutnya. Di Helm, Anda tetap menghapus Secret `tunnel-setup`.

## Bersiap untuk penggantian

Setiap prosedur memerlukan hal berikut:

* Terminal dengan OpenSSL 3 dan akses ke setiap instalasi
* Untuk `helm upgrade`, versi chart dan digest dari catatan Anda atau [digest yang dipulihkan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#helm-upgrade-options)
* Seorang Pemilik
* Ruang untuk satu CA lagi di bawah [batas dua CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits) tunnel

Seorang Pemilik (Pemilik atau Pemilik utama) membuka halaman tunnel dari [**Pengaturan organisasi > Tunnels**](https://claude.ai/admin-settings/tunnels) di claude.ai. Jika **Sertifikat** mencantumkan dua sertifikat yang tidak dicabut, termasuk yang sudah kedaluwarsa, gunakan kasus pertama yang cocok:

| Kasus | Yang harus dilakukan |
| ----- | ----- |
| Penggantian sudah berjalan sebagian, dan setup tidak berhenti pada batas dua sertifikat | Lanjutkan penggantian dengan sidik jari lama dari catatan Anda, dan jangan sediakan ruang. |
| Dua klaster atau [host pertama](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host) masing-masing menggunakan salah satunya | [Hapus satu instalasi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#remove-one-install-to-make-room). |
| Kasus lainnya | [Cabut sertifikat yang tidak digunakan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate). |

Jika setup berhenti pada batas tersebut selama penggantian, jangan mulai prosedur itu lagi. Setelah Anda menyediakan ruang, lanjutkan di **Jalankan setup** dengan sidik jari lama dari catatan Anda.

Kecuali jika suatu langkah menyatakan lain, aturan berikut berlaku:

* **Helm:** Perintah menggunakan `values.yaml` dan nama `mcp-tunnel`.
* **Docker Compose:** Perintah dijalankan di direktori deployment instalasi.
* **Instalasi dengan [nama instalasi lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name):** Gunakan nama tersebut sebagai pengganti `mcp-tunnel` di setiap langkah dan perintahnya, termasuk di halaman yang ditautkan.
* **Argo CD atau `kubectl apply` (termasuk Kustomize):** Ikuti petunjuk Helm jika alat Anda tidak memiliki petunjuknya sendiri.

### Hapus satu instalasi untuk menyediakan ruang

[Hapus instalasi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#remove-one-cluster-or-host) yang CA-nya sudah kedaluwarsa atau akan kedaluwarsa lebih dulu, setelah Anda menghapus host yang Anda tambahkan ke instalasi tersebut. Kemudian, temukan kasus Anda:

* **CA lainnya tidak perlu diganti:** Tambahkan instalasi itu lagi, dan berhenti di situ.
* **Kasus lainnya:** Tambahkan instalasi itu hanya setelah langkah terakhir prosedur, karena CA baru mengambil ruang yang dibutuhkan prosedur.

Untuk menambahkannya, [tambahkan klaster](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-cluster) atau [tambahkan setiap host](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-host), dan jangan gunakan ulang CA yang telah dicabut. Untuk host yang tidak lagi memiliki host pertama, dapatkan token baru terlebih dahulu dan [siapkan host Docker Compose](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose) dengan tunnel dan rute yang sama, tetapi lewati bagian **Buat tunnel dan tokennya**.

## Ganti CA yang dibuat setup

Gunakan langkah-langkah ini hanya jika Anda tidak menyediakan sertifikat. Jika nilai Helm Anda mengatur `caSecret` atau `serverCertSecret`, [pilih prosedur lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#choose-your-procedure).

Komponen setup mempertahankan CA yang tersimpan saat dijalankan lagi, jadi Anda menghapus CA tersebut lalu menjalankan setup. Pertama, [bersiaplah untuk penggantian](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#prepare-for-the-replacement), dan jangan hapus CA sampai tunnel memiliki ruang untuk CA baru. Kemudian, periksa kondisi berikut, dan koreksi setiap nilai yang berbeda:

<Tabs>
  <Tab title="Helm">
    Periksa nilai-nilai ini di `values.yaml` atau, di Argo CD, di Application:

    * `tunnel.domain` telah diatur.
    * `certificates` hanya berisi `setupTokenSecret`, yang menyebutkan Secret `tunnel-setup`.
    * `setup.skip` bukan `true`.
  </Tab>

  <Tab title="Docker Compose">
    Layanan `setup` dan `.env` sesuai dengan [deployment referensi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#write-docker-compose-yaml), selain nilai Anda sendiri serta baris forward proxy dan baris `COMPOSE_PROJECT_NAME` jika ada.
  </Tab>
</Tabs>

Untuk mengganti CA, bekerjalah di klaster atau di [host pertama](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host), dan gunakan nama instalasi Anda jika bukan `mcp-tunnel`:

<Steps>
  <Step title="Catat sidik jari lama">
    [Cetak sidik jari CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint) lalu catat.
  </Step>

  <Step title="Dapatkan token setup">
    Minta Pemilik membuat [token setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials) untuk tunnel ini di bawah **Setup tokens** (Token setup).

    <Tabs>
      <Tab title="Helm">
        Buat Secret untuk token setup, lalu tempelkan token saat diminta.

        ```bash
        kubectl -n mcp-tunnel delete secret tunnel-setup --ignore-not-found
        (
          printf 'Setup token: '; read -rs TOKEN; echo
          [ -n "$TOKEN" ] && printf %s "$TOKEN" |
            kubectl -n mcp-tunnel create secret generic tunnel-setup \
              --from-file=setup-token=/dev/stdin
        )
        ```

        `kubectl` mencetak `secret/tunnel-setup created`.
      </Tab>

      <Tab title="Docker Compose">
        Siapkan token untuk ditempelkan.
      </Tab>
    </Tabs>
  </Step>

  <Step title="Hapus CA yang tersimpan">
    <Warning>
      Anda tidak dapat membatalkan penghapusan CA yang tersimpan, dan tidak ada yang dapat memperbarui sertifikat server sampai setup berhasil.
    </Warning>

    Hapus CA, lalu segera jalankan setup.

    <Tabs>
      <Tab title="Helm">
        ```bash
        kubectl -n mcp-tunnel patch secret mcp-tunnel \
          -p '{"data":{"ca.crt":null,"ca.key":null,"ca-pending.crt":null,"ca-pending.key":null}}'
        ```
      </Tab>

      <Tab title="Docker Compose">
        ```bash
        sudo rm data/ca.crt data/ca.key
        ```
      </Tab>
    </Tabs>
  </Step>

  <Step title="Jalankan setup">
    <Tabs>
      <Tab title="Helm">
        Lakukan upgrade pada versi chart dan digest yang Anda catat tanpa pengeditan lebih lanjut. Dengan Argo CD, mulai sinkronisasi manual sebagai gantinya.

        ```bash
        helm upgrade mcp-tunnel \
          oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
          -n mcp-tunnel \
          -f values.yaml &&
          kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel &&
          kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway
        ```
      </Tab>

      <Tab title="Docker Compose">
        Di direktori deployment, jalankan komponen setup, yang menulis CA-nya dan sertifikat server proxy ke `data/` serta mempertahankan CA yang ditemukannya di sana. Tempelkan token setup saat diminta.

        ```bash
        (
          printf 'Setup token: '; read -rs API_TOKEN; echo
          export API_TOKEN
          docker compose run --rm -T -e API_TOKEN setup </dev/null
        )
        ```

        Log diakhiri dengan `init completed successfully`.
      </Tab>
    </Tabs>

    Jika setup gagal, [koreksi error setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-errors) dan jalankan lagi sebelum Anda melanjutkan. Jika Anda melanjutkan tanpa melakukannya, kegagalan tersebut tetap tersembunyi: proxy menyajikan sertifikatnya saat ini sampai sertifikat itu kedaluwarsa. Pembaruan harian tidak melaporkan masalah tersebut sampai 30 hari sebelum tanggal itu.
  </Step>

  <Step title="Sajikan sertifikat baru">
    Periksa bahwa CA yang tersimpan menandatangani sertifikat server yang tersimpan. Lanjutkan hanya jika pemeriksaan mencetak `OK`. Jika tidak, jangan cabut apa pun.

    <Tabs>
      <Tab title="Helm">
        Perintah pertama menimpa `ca.crt` di direktori saat ini, jika ada.

        ```bash
        kubectl -n mcp-tunnel get secret mcp-tunnel -o jsonpath='{.data.ca\.crt}' | base64 -d > ca.crt
        kubectl -n mcp-tunnel get secret mcp-tunnel -o jsonpath='{.data.tls\.crt}' | base64 -d |
          openssl verify -no-CApath -no-CAstore -CAfile ca.crt &&
          kubectl -n mcp-tunnel rollout restart deployment/mcp-tunnel &&
          kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel
        ```
      </Tab>

      <Tab title="Docker Compose">
        Jalankan pemeriksaan.

        ```bash
        sudo openssl verify -no-CApath -no-CAstore -CAfile data/ca.crt data/tls.crt
        ```

        Di direktori deployment, jalankan ulang `docker compose logs --since 1h mcp-proxy` hingga menampilkan `TLS certificate reloaded` dengan waktu setelah setup berjalan. Jika baris tersebut tidak muncul setelah 2 menit, [buat ulang container proxy dan klien tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change) sebagai gantinya.

        Jika Anda menambahkan host, [salin sertifikat baru ke setiap host tersebut](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate).
      </Tab>
    </Tabs>
  </Step>

  <Step title="Periksa CA baru">
    Cetak sidik jari CA lagi, dan bandingkan dengan sidik jari yang lama. Jika tidak berubah, jangan cabut apa pun, periksa kondisi prosedur ini, dan mulai lagi dari **Hapus CA yang tersimpan**.

    Jika sebaliknya, tunggu hingga tidak ada pod lama yang tersisa (Helm) dan setiap host tambahan memiliki sertifikat server baru (Docker Compose). Kemudian, [uji tunnel dengan panggilan alat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call).
  </Step>

  <Step title="Cabut CA lama dan token setup">
    <Warning>
      Saat CA dicabut, permintaan langsung gagal pada instalasi mana pun yang masih menggunakannya, hingga Pemilik menambahkannya kembali atau Anda menggantinya.
    </Warning>

    Jika pengujian berhasil, minta Pemilik untuk mencabut CA yang memiliki sidik jari lama di bawah **Sertifikat**.

    Pertahankan juga token setup sampai pengujian berhasil. Minta Pemilik mencabut setiap token setup yang Anda dapatkan untuk penggantian ini (di bawah **Setup tokens** (Token setup)), kecuali token tersebut sudah dicabut. Di Helm, hapus Secret `tunnel-setup` jika ada.
  </Step>
</Steps>

## Ganti CA Anda sendiri

Gunakan langkah-langkah ini hanya jika Anda menyediakan CA dan kuncinya, karena langkah-langkah ini menempatkan kunci CA di deployment. Komponen setup menerbitkan setiap sertifikat server untuk 90 hari dan menolak CA yang kedaluwarsa lebih cepat.

Pertama, [bersiaplah untuk penggantian](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#prepare-for-the-replacement). Kemudian, ikuti langkah-langkah berikut untuk mengganti CA Anda:

<Steps>
  <Step title="Catat sidik jari CA lama">
    [Cetak sidik jari CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint) lalu catat.
  </Step>

  <Step title="Buat CA baru">
    <Warning>
      Jauhkan CA perusahaan Anda dari deployment. Siapa pun yang dapat membaca Secret di namespace (Kubernetes) atau `data/` (Docker Compose) dapat membaca kunci CA.
    </Warning>

    Di direktori baru yang kosong, buat CA khusus untuk tunnel ini.

    ```bash
    (umask 077; openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:secp384r1 \
      -pkeyopt ec_param_enc:named_curve -nodes -sha384 -days 1825 -keyout ca.key -out ca.crt \
      -config <(printf '%s\n' '[req]' prompt=no distinguished_name=dn x509_extensions=ca \
        '[dn]' 'CN=MCP Tunnel CA' '[ca]' basicConstraints=critical,CA:TRUE,pathlen:0 \
        keyUsage=critical,keyCertSign,cRLSign subjectKeyIdentifier=hash))
    ```
  </Step>

  <Step title="Tambahkan new CA ke tunnel">
    Bersama Pemilik, [tambahkan CA ke tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#add-a-ca-to-the-tunnel).
  </Step>

  <Step title="Terbitkan sertifikat server dari CA baru">
    <Tabs>
      <Tab title="Helm">
        <Warning>
          Langkah ini membuat sertifikat baru mulai digunakan, dan `helm rollback` tidak membatalkannya.
        </Warning>

        Untuk menerbitkan sertifikat, bekerjalah di setiap klaster, dan gunakan nama instalasi Anda jika bukan `mcp-tunnel`. Gunakan nama Secret baru sebagai pengganti `tunnel-ca`.

        Di direktori yang berisi `ca.crt` dan `ca.key` yang akan di-deploy, buat Secret CA.

        ```bash
        kubectl -n mcp-tunnel create secret generic tunnel-ca \
          --from-file=ca.crt --from-file=ca.key
        ```

        Catat nama Secret lama dari `certificates.caSecret`, lalu atur nilai tersebut ke nama baru.

        Untuk menjalankan setup, lakukan upgrade dengan `setup.force=true` pada versi chart dan digest yang Anda catat. Dengan Argo CD, jalankan satu sinkronisasi penuh dengan `setup.skip: false` sebagai gantinya, lalu atur kembali ke `true`.

        ```bash
        helm upgrade mcp-tunnel \
          oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
          -n mcp-tunnel \
          -f values.yaml \
          --set setup.force=true
        ```
      </Tab>

      <Tab title="Docker Compose">
        Perintah ini menimpa file CA lama di `data/own-ca/` sebelum menjalankan setup. Hanya sebelum Anda menjalankannya pertama kali, simpan `ca.crt` lama (`sudo cat data/own-ca/ca.crt`) di pengelola rahasia Anda bersama `ca.key` lama. Pertahankan keduanya sampai CA lama dicabut, karena Anda membutuhkannya untuk kembali.

        Jalankan perintah di direktori deployment (di [host pertama](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host) jika Anda menambahkan host). Ganti `/path/to` dengan direktori yang berisi CA baru.

        ```bash
        sudo install -m 0400 -o 65532 -g 65532 /path/to/ca.crt /path/to/ca.key data/own-ca/ &&
          docker compose run --rm -T setup
        ```
      </Tab>
    </Tabs>
  </Step>

  <Step title="Periksa sertifikat, lalu mulai ulang atau muat ulang proxy">
    Di direktori yang berisi `ca.crt` baru, periksa bahwa CA baru menandatangani sertifikat yang tersimpan. Jika pemeriksaan tidak mencetak `OK`, jangan cabut apa pun. Sebagai gantinya, [koreksi error setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-errors) jika ada, dan ulangi langkah sebelumnya, tetapi jangan timpa nama Secret lama dalam catatan Anda.

    <Tabs>
      <Tab title="Helm">
        Di setiap klaster, jalankan perintah berikut.

        ```bash
        kubectl -n mcp-tunnel get secret mcp-tunnel -o jsonpath='{.data.tls\.crt}' | base64 -d |
          openssl verify -no-CApath -no-CAstore -CAfile ca.crt &&
          kubectl -n mcp-tunnel rollout restart deployment/mcp-tunnel &&
          kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel
        ```

        Tunggu hingga rollout selesai dan `kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway` tidak lagi menampilkan pod lama.

        Untuk kembali selagi CA lama masih aktif dan memiliki sisa waktu lebih dari 90 hari, atur `certificates.caSecret` ke nama lama dan jalankan setup seperti pada langkah sebelumnya. Kemudian, ulangi langkah ini dengan `ca.crt` lama sebelum ada yang mencabut CA baru, dan jangan cabut CA lama. Terakhir, [cabut sertifikat yang tidak digunakan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate) dan hapus Secret baru.
      </Tab>

      <Tab title="Docker Compose">
        Di host yang sama, jalankan pemeriksaan. Ganti `/path/to/mcp-tunnel` dengan direktori deployment.

        ```bash
        sudo cat /path/to/mcp-tunnel/data/tls.crt | openssl verify -no-CApath -no-CAstore -CAfile ca.crt
        ```

        Di direktori deployment, jalankan ulang `docker compose logs --since 1h mcp-proxy` hingga menampilkan `TLS certificate reloaded` dengan waktu setelah setup berjalan. Jika baris tersebut tidak muncul setelah 2 menit, [buat ulang container proxy dan klien tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change) sebagai gantinya.

        Jika Anda menambahkan host, [salin sertifikat baru ke setiap host tersebut](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate).

        Untuk kembali selagi CA lama masih aktif dan memiliki sisa waktu lebih dari 90 hari, ulangi langkah sebelumnya dan langkah ini dengan file CA lama, termasuk penyalinan ke setiap host tambahan. Selesaikan sebelum ada yang mencabut CA baru, dan jangan cabut CA lama. Terakhir, [cabut sertifikat yang tidak digunakan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate).
      </Tab>
    </Tabs>
  </Step>

  <Step title="Amankan kunci CA baru">
    Pindahkan `ca.key` CA baru dari direktori tempat Anda membuatnya ke pengelola rahasia Anda.
  </Step>

  <Step title="Uji tunnel">
    Setelah semua instalasi menyajikan sertifikat baru, [uji tunnel dengan panggilan alat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call).
  </Step>

  <Step title="Cabut CA lama">
    <Warning>
      Saat CA dicabut, permintaan langsung gagal pada instalasi mana pun yang masih menggunakannya, hingga Pemilik menambahkannya kembali atau Anda menggantinya.
    </Warning>

    Jika pengujian berhasil, minta Pemilik untuk mencabut CA yang memiliki sidik jari lama di bawah **Sertifikat**.
  </Step>

  <Step title="Hapus Secret CA lama di Helm">
    Di setiap klaster, hapus Secret yang namanya Anda catat dan setiap Secret baru yang tidak digunakan dari langkah yang diulang, jika ada. Pertahankan Secret `mcp-tunnel` dan Secret yang disebutkan oleh `certificates.caSecret`.
  </Step>
</Steps>

## Ganti CA sertifikat server Anda

Jika Anda menyediakan sertifikat server, [bersiaplah untuk penggantian](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#prepare-for-the-replacement) terlebih dahulu. Kemudian, ikuti langkah-langkah berikut untuk mengganti CA-nya:

<Steps>
  <Step title="Catat sidik jari CA lama">
    Gunakan `ca.crt` dari CA yang menandatangani `tls.crt` yang di-deploy, dan catat hasilnya.

    Di direktori yang berisi `ca.crt`, cetak sidik jari SHA-256-nya.

    ```bash
    openssl x509 -in ca.crt -noout -fingerprint -sha256 | cut -d= -f2 | tr -d : | tr A-F a-f
    ```
  </Step>

  <Step title="Buat CA baru">
    Khususkan CA baru untuk tunnel, dan simpan sertifikatnya di direktori baru.

    Di sistem sertifikat Anda, buat CA root yang ditandatangani sendiri yang memenuhi semua [persyaratan sertifikat CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements#ca-certificate-requirements). Simpan sertifikatnya sebagai `ca.crt`.
  </Step>

  <Step title="Tambahkan new CA ke tunnel">
    Bersama Pemilik, [tambahkan CA ke tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#add-a-ca-to-the-tunnel).
  </Step>

  <Step title="Deploy sertifikat dari CA baru">
    [Perbarui sertifikat server Anda](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate) dari CA baru di setiap instalasi, dan gunakan `ca.crt` baru untuk memeriksanya.
  </Step>

  <Step title="Hentikan penyajian sertifikat lama">
    <Tabs>
      <Tab title="Helm">
        Di setiap klaster, jalankan `kubectl -n mcp-tunnel rollout restart deployment/mcp-tunnel`.

        Tunggu hingga rollout selesai dan `kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway` tidak lagi menampilkan pod lama.
      </Tab>

      <Tab title="Docker Compose">
        Lanjutkan hanya jika setiap host memenuhi salah satu kondisi berikut:

        * `docker compose logs --since 1h mcp-proxy` menampilkan `TLS certificate reloaded` dengan waktu setelah Anda menyalin file baru.
        * Anda membuat ulang container-nya setelah penyalinan tersebut.
      </Tab>
    </Tabs>
  </Step>

  <Step title="Uji tunnel">
    Setelah semua instalasi menyajikan sertifikat baru, [uji tunnel dengan panggilan alat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call).
  </Step>

  <Step title="Cabut CA lama">
    <Warning>
      Saat CA dicabut, permintaan langsung gagal pada instalasi mana pun yang masih menggunakannya, hingga Pemilik menambahkannya kembali atau Anda menggantinya.
    </Warning>

    Jika pengujian berhasil, minta Pemilik untuk mencabut CA yang memiliki sidik jari lama di bawah **Sertifikat**.
  </Step>
</Steps>

## Referensi

<CardGroup cols={2}>
  <Card title="Konfigurasi" icon="settings" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    Pengaturan proxy dan nilai chart.
  </Card>

  <Card title="Perbaikan setup" icon="tool" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs">
    Jalankan setup lagi atau cabut CA yang tidak digunakan.
  </Card>
</CardGroup>
