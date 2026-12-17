---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: eeb0edea8b7611ca89c230e8acd4d3afb3c3072dbad40b469b28bc37f8aea1d3
---

---
title: Menyiapkan tunnel MCP di Claude Enterprise dengan Helm
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup
description: Buat tunnel di claude.ai, deploy tunnel stack ke Kubernetes dengan Helm, Argo CD, atau kubectl, dan tambahkan server MCP Anda sebagai konektor.
---

Anda, sebagai teknisi, men-deploy [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works) dengan Helm, Argo CD, `kubectl apply`, atau Kustomize. Seorang Pemilik (Pemilik atau Pemilik utama) melakukan langkah-langkah di claude.ai. Jalankan perintah di bash atau zsh. Untuk host Linux, [siapkan tunnel dengan Docker Compose](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose) sebagai gantinya.

Jika Anda sudah memiliki tunnel pratinjau riset di claude.ai, baca terlebih dahulu [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview). Halaman untuk tunnel tersebut menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi).

## Prasyarat

Anda memerlukan hal berikut untuk deployment:

* Klaster Kubernetes dengan ruang untuk tiga pod yang masing-masing meminta 1 CPU dan 1 GiB memori (dua berjalan, dan rollout menambahkan satu)
* `kubectl` dan Helm 3.19 atau yang lebih baru
* [cosign 3 atau yang lebih baru](https://docs.sigstore.dev/cosign/system_config/installation/)
* OpenSSL 3

Anda juga memerlukan hal-hal berikut di organisasi Anda dan jaringannya:

* [Akses ke tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#get-access), yang Anda minta dari tim akun Anthropic Anda
* Paket Enterprise, seorang Pemilik, dan lokasi di salah satu [wilayah yang didukung](https://platform.claude.com/docs/id/api/supported-regions)
* Pembuatan kunci API diaktifkan, karena Pemilik [tidak dapat membuat token tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#creating-tunnel-tokens-is-turned-off-for-this-organization) tanpanya
* Jika Anda memiliki [daftar izin IP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#ip-allowlist), alamat egress deployment atau forward proxy-nya, yang ditambahkan oleh Pemilik
* Firewall yang mengizinkan DNS dan [koneksi keluar](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#outbound-connections) pada TCP 443 ke hostname yang diperlukan

Server MCP Anda harus menggunakan transport Streamable HTTP, [mewajibkan OAuth](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/security#require-authentication), dan sesuai dengan [batas untuk server MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#limits-to-design-for).

Jika jaringan Anda memiliki forward proxy, terlebih dahulu [siapkan forward proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy). Lewati langkah tersebut jika Anda sudah melakukannya untuk instalasi ini, atau jika Anda mengikuti [Tambahkan host](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-host), yang menyalin file host pertama.

## Pilih siapa yang membuat sertifikat

Proxy milik stack (`mcp-proxy`) memerlukan sertifikat server dari otoritas sertifikat (CA) yang dipercayai oleh tunnel. Komponen setup milik stack dapat membuat keduanya dan menambahkan CA dengan token setup dari Pemilik melalui [API sertifikat tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-certificate-api), yang berada dalam tahap beta.

`kubectl apply` dan Kustomize memerlukan **Sertifikat server Anda sendiri**. Jika beberapa klaster berbagi satu CA, Anda memerlukan salah satu dari dua opsi pertama.

Pilih opsi pertama yang sesuai, dan beri tahu Pemilik apakah Anda memerlukan token setup.

| Opsi | Gunakan saat | Konsekuensi |
| ----- | ----- | ----- |
| Sertifikat server Anda sendiri | Kunci CA harus tetap berada di luar deployment | Anda membuat CA khusus, serta menerbitkan dan memperbarui sertifikat |
| CA Anda sendiri | Deployment tidak dapat memiliki token setup atau tidak dapat memiliki akses ke `api.anthropic.com` | Anda membuat CA, dan kuncinya berada di deployment |
| Token setup | Tidak ada opsi lain yang sesuai | Kunci CA berada di deployment |

Dua opsi pertama adalah [sertifikat Anda sendiri](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificates).

## Buat tunnel dan tokennya

Untuk instalasi lain dari tunnel yang sudah ada, Pemilik membuka halaman tunnel tersebut sebagai pengganti langkah 1 dan menamai token koneksi baru sesuai dengan nama instalasi ini.

Setelah organisasi Anda memiliki [akses ke tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#get-access), Pemilik membuat tunnel dan tokennya dengan langkah-langkah berikut:

<Steps>
  <Step title="Buat tunnel">
    Di claude.ai, buka [**Pengaturan organisasi > Tunnels**](https://claude.ai/admin-settings/tunnels) dan klik **Create tunnel** (Buat tunnel). Masukkan nama, yang tidak dapat diubah nanti.
  </Step>

  <Step title="Buat token koneksi">
    <Warning>
      Klien tunnel mana pun yang terhubung dengan token ini dapat menerima permintaan apa pun untuk tunnel tersebut.
    </Warning>

    Di halaman tunnel, di bawah **Connect tokens** (Token koneksi), klik **Create connect token** (Buat token koneksi). Masukkan nama dan pilih masa berlaku di bawah **Kedaluwarsa dalam**. Salin token, yang hanya ditampilkan sekali, dan catat kapan token tersebut kedaluwarsa untuk [melacak tanggal kedaluwarsa](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#track-expiry-dates).
  </Step>

  <Step title="Salin ID dan domain">
    Salin **Tunnel ID** (ID tunnel), yang diawali dengan `tnl_`, dan **Domain**, yang terlihat seperti `abc123.tunnel.anthropic.com`.
  </Step>

  <Step title="Buat token setup">
    <Warning>
      Pemegang token setup dapat menambahkan atau mencabut CA pada tunnel.
    </Warning>

    Lewati langkah ini jika teknisi menggunakan sertifikatnya sendiri.

    Di bawah **Setup tokens** (Token setup), klik **Create setup token** (Buat token setup) dan masukkan nama. Token kedaluwarsa setelah 1 hari kecuali Anda memilih 7 hari di bawah **Kedaluwarsa dalam**. Salin token, yang hanya ditampilkan sekali.
  </Step>

  <Step title="Serahkan nilai">
    Berikan ID dan domain kepada teknisi, dan kirimkan token melalui pengelola rahasia organisasi Anda.
  </Step>
</Steps>

## Verifikasi rilis

Jika Anda mem-build image untuk forward proxy pada rilis yang berbeda dari rilis yang Anda verifikasi di sini, [build ulang image tersebut](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#add-the-ca-to-the-images) pada rilis ini.

Alur kerja rilis Anthropic menandatangani chart Helm dan kedua image, `tunnel-gateway` (proxy) dan `tunnel-client`. Helm, Argo CD, dan Docker tidak memeriksa tanda tangan ini, jadi periksalah sebelum setiap instalasi atau upgrade.

Ambil versi chart dan ketiga digest dari [Rilis tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/releases), bukan dari registry, karena rilis lama yang ditandatangani juga lolos pemeriksaan tanda tangan. Gunakan versi dan digest tersebut sebagai pengganti placeholder di setiap perintah, di sini dan pada langkah-langkah berikutnya. Setiap digest diawali dengan `sha256:`. Jika identitas penandatanganan berubah, halaman rilis memberikan nilai baru untuk `--certificate-identity-regexp`.

Dengan cosign 3 atau yang lebih baru, periksa tanda tangan dan provenance.

```bash
(
  set -- \
    --certificate-identity-regexp '^https://github\.com/anthropics/(mcp-gateway|tunnel)/\.github/workflows/publish\.yml@refs/heads/main$' \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com
  for REF in \
    us-docker.pkg.dev/anthropic-public-registry/charts/tunnel@<chart-digest> \
    us-docker.pkg.dev/anthropic-public-registry/images/tunnel-gateway@<gateway-digest> \
    us-docker.pkg.dev/anthropic-public-registry/images/tunnel-client@<client-digest>
  do
    cosign verify "$@" "$REF" > /dev/null &&
      cosign verify-attestation --type slsaprovenance1 "$@" "$REF" > /dev/null &&
      echo "Verified $REF" || exit 1
  done
)
```

Hitung baris `Verified`:

* **Tiga:** Lakukan deployment berdasarkan digest ini. Untuk menggunakan [registry privat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-your-own-registry), salin rilis ke sana.
* **Kurang dari tiga:** Jangan deploy rilis tersebut. Temukan perbaikannya di [Verifikasi gagal](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#verification-fails).

## Siapkan instalasi

Untuk [beberapa klaster atau host](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs), siapkan yang pertama di sini, dan mulai setiap yang berikutnya dari halaman tersebut. Setiap pod menjalankan klien tunnel dan proxy, dan chart menyebut pod maupun proxy sebagai `gateway`.

### Tulis values.yaml

<Warning>
  Proxy tidak mengautentikasi pemanggilnya, sehingga setiap proses yang dapat menjangkaunya dapat menjangkau server MCP Anda.

  NetworkPolicy chart memblokir semua ingress ke pod hanya jika plugin jaringan klaster Anda memberlakukannya, jadi periksa bahwa plugin tersebut memberlakukannya.
</Warning>

Tunnel stack memerlukan setidaknya satu [rute ke server](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works). Setiap rute mengikuti aturan berikut:

* **Nama:** Gunakan huruf kecil, angka, dan tanda hubung.
* **URL internal:** Gunakan bentuk `scheme://host:port` tanpa path. URL `https://` juga memerlukan `include_system_cas` atau `ca_file` yang di-mount dari [pengaturan proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#proxy-settings).
* **Server:** Rutekan hanya ke server MCP yang [mewajibkan OAuth](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/security#require-authentication) dan, jika proses masuk memerlukannya, ke server otorisasinya. Server otorisasi tersebut memerlukan rute untuk [proses masuk OAuth melalui tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth) jika berada di dalam jaringan Anda atau daftar izin IP sumbernya memblokir Anthropic.

Untuk menulis `values.yaml`, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Pilih direktori">
    Jika Anda mempertahankan instalasi yang sudah ada, bekerjalah di direktori baru, agar instalasi tersebut mempertahankan filenya.
  </Step>

  <Step title="Buat file">
    Buat `values.yaml` dengan ID tunnel, domain tunnel, dan rute Anda. File ini tidak berisi token.

    Untuk instalasi lain dari tunnel yang sudah ada, gunakan ID, domain, dan rute yang sama, dan tambahkan `gateway.replicaCount` (2 secara default) yang menjaga jumlah total klien tunnel di semua instalasi paling banyak tiga.

    ```yaml values.yaml
    tunnel:
      id: tnl_01...
      domain: abc123.tunnel.anthropic.com
      connectTokenSecret: tunnel-connect
    certificates:
      setupTokenSecret: tunnel-setup
    gateway:
      config:
        routes:
          docs: http://docs-mcp.example.corp:8080
          search: http://10.0.12.7:9000
    ```
  </Step>

  <Step title="Batasi alamat yang dapat dijangkau proxy">
    Di samping `routes`, tambahkan kunci `upstream` dengan daftar `allowed_ips` di bawahnya, yang menggantikan [rentang privat default](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#proxy-settings). Untuk melindungi dari “server-side request forgery” (pemalsuan permintaan sisi server), cantumkan rentang IPv4 tersempit yang mencakup server yang menjadi tujuan rute Anda.
  </Step>

  <Step title="Periksa ID dan domain">
    Minta Pemilik untuk membandingkan ID tunnel dan domain di `values.yaml` (Helm) atau `.env` (Docker Compose) dengan halaman tunnel, karena komponen setup tidak dapat mendeteksi domain yang salah.
  </Step>

  <Step title="Tambahkan nilai chart lain">
    Tambahkan [nilai chart Helm](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#helm-chart-values) yang Anda perlukan untuk node yang memiliki taint, egress yang dibatasi, atau registry privat.
  </Step>
</Steps>

### Tambahkan nilai forward proxy

Lewati bagian ini kecuali jaringan Anda memiliki forward proxy.

<Steps>
  <Step title="Siapkan alamat forward proxy">
    Berikan alamat forward proxy kepada komponen setup dan klien tunnel dalam variabel lingkungan `HTTPS_PROXY`:

    * Awali alamat dengan `http://`.
    * Jangan atur `HTTP_PROXY`. Anda tidak memerlukan `NO_PROXY`, karena hanya koneksi ke Anthropic yang menggunakan forward proxy.
    * Jika forward proxy memerlukan kredensial, utamakan aturan yang mengizinkan stack lewat tanpa kredensial tersebut.
  </Step>

  <Step title="Gabungkan nilai">
    Gabungkan nilai berikut ke dalam `values.yaml`, dan gunakan ulang kunci yang sudah ada, seperti `tunnel`. Jangan sertakan kredensial dalam alamat, karena spesifikasi pod dan riwayat Helm menyimpannya.

    Jangan sertakan `networkPolicy` kecuali Anda menggunakan [kebijakan egress chart](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#egress-policy). Jika Anda menggunakannya, cantumkan server MCP Anda sendiri, termasuk yang berada di namespace rilis Helm, karena entri `mcpServers` pertama mengakhiri aturan default yang mengizinkan pod di sana.

    Dengan kebijakan tersebut, berikan juga rentang IP dan port forward proxy ke `anthropic`, seperti dalam contoh.

    ```yaml values.yaml
    setup:
      extraEnv:
        - {name: HTTPS_PROXY, value: "http://proxy.example.corp:3128"}
    tunnel:
      client:
        extraEnv:
          - {name: HTTPS_PROXY, value: "http://proxy.example.corp:3128"}
    networkPolicy:
      egress:
        enabled: true
        anthropic: {port: 3128, cidrs: [10.20.0.15/32]}
        mcpServers:
          - {labels: {app: docs-mcp}, namespace: docs, port: 8080}
          - {cidr: 10.0.12.7/32, port: 9000}
    ```
  </Step>

  <Step title="Gunakan image yang Anda build">
    Arahkan deployment ke setiap image yang Anda build untuk forward proxy, jika ada.

    Di `values.yaml`, gunakan ulang kunci `gateway` dan `tunnel` yang sudah ada. Atur `repository` dan `digest` di bawah kunci setiap image: `gateway.image` untuk `tunnel-gateway` dan `tunnel.client.image` untuk `tunnel-client`.

    Cantumkan pull Secret di bawah `imagePullSecrets`, dan buat Secret tersebut sebelum Anda melakukan deployment. Saat Anda merender chart, periksa bahwa image memiliki digest Anda.
  </Step>
</Steps>

### Simpan token koneksi

Langkah-langkah ini memberi instalasi nama `mcp-tunnel`. Biarkan instalasi yang sudah ada apa adanya, karena menggunakan ulang namanya dapat menggantikan stack yang sedang berjalan. Pilih [nama instalasi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name) lain yang mengandung `mcp-tunnel` dalam kasus berikut:

* Tunnel stack sudah berjalan di namespace `mcp-tunnel`.
* Dengan Argo CD, sebuah Application atau namespace instalasi sebelumnya sudah memiliki nama tersebut, kecuali Anda [menggunakan ulang file Anda setelah penyusupan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#if-you-reuse-your-files).
* Anda menginginkan nama rilis Helm yang berbeda.

Khusus untuk instalasi ini, gunakan nama tersebut di setiap langkah dan perintah, termasuk sebagai namespace dan di halaman yang ditautkan.

Buat namespace khusus dan Secret token koneksi, lalu tempelkan token saat diminta.

```bash
kubectl create namespace mcp-tunnel
(
  printf 'Connect token: '; read -rs TOKEN; echo
  [ -n "$TOKEN" ] && printf %s "$TOKEN" |
    kubectl -n mcp-tunnel create secret generic tunnel-connect \
      --from-file=connect-token=/dev/stdin
)
```

`kubectl` mencetak `secret/tunnel-connect created`.

Jika Anda menggunakan ulang namespace dari instalasi yang telah dihapus, `kubectl` melaporkan error `AlreadyExists` untuk namespace tersebut. Error itu tidak berbahaya hanya jika `kubectl -n mcp-tunnel get secrets` tidak menampilkan Secret instalasi tersebut yang berasal dari sebelum langkah ini. Setup mempertahankan CA yang ditemukannya di sana. Jika daftar menampilkan Secret seperti itu, gunakan [nama instalasi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name) lain dan ulangi langkah ini. Jika langkah ini membuat `tunnel-connect` di namespace lama, hapus Secret tersebut.

### Siapkan sertifikat

Jika Anda menggunakan sertifikat Anda sendiri dan tunnel sudah memiliki token setup, pertama-tama [cabut token setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup#revoke-the-setup-token) dan periksa CA tunnel. Kemudian, kembali ke sini, dan lewati langkah tersebut saat Anda mencapainya.

<Tabs>
  <Tab title="Token setup">
    Instalasi terlebih dahulu menjalankan komponen setup, yang menyimpan CA-nya dan sertifikat server di Secret `mcp-tunnel`. Siapa pun yang dapat membaca Secret di namespace tersebut dapat membaca kunci CA.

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

  <Tab title="CA Anda sendiri">
    Gunakan ulang CA yang sudah Anda buat untuk opsi ini, misalnya saat beberapa klaster berbagi CA tersebut, jika CA itu aktif pada tunnel dan setup belum menolaknya. Dalam hal itu, gunakan file-filenya (`ca.crt` dan `ca.key`) dan lewati dua langkah pertama.

    <Steps>
      <Step title="Buat CA">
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

      <Step title="Tambahkan CA ke tunnel">
        Bersama Pemilik, [tambahkan CA ke tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#add-a-ca-to-the-tunnel).
      </Step>

      <Step title="Berikan CA ke komponen setup">
        Di `values.yaml`, ganti blok `certificates` dengan blok ini.

        ```yaml values.yaml
        certificates:
          caSecret: tunnel-ca
        ```

        Di direktori yang berisi `ca.crt` dan `ca.key` yang akan di-deploy, buat Secret CA.

        ```bash
        kubectl -n mcp-tunnel create secret generic tunnel-ca \
          --from-file=ca.crt --from-file=ca.key
        ```
      </Step>

      <Step title="Amankan kunci CA">
        Pindahkan `ca.key` milik CA dari direktori tempat Anda membuatnya ke pengelola rahasia Anda. Jika Anda menggunakan ulang CA, hapus salinan kerja `ca.key` Anda.
      </Step>
    </Steps>

    CA berlaku selama 5 tahun, dan Anda [mengganti CA Anda sendiri](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-your-own-ca) lebih dari 90 hari sebelum CA tersebut kedaluwarsa.
  </Tab>

  <Tab title="Sertifikat server Anda sendiri">
    Deployment ini tidak menjalankan komponen setup maupun job pembaruan, jadi [perbarui sertifikat server Anda](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate) sebelum kedaluwarsa.

    <Warning>
      Khususkan CA untuk tunnel ini. Siapa pun yang memegang token koneksi dapat meniru identitas proxy Anda jika mereka bisa mendapatkan sertifikat untuk domain tunnel Anda dari CA Anda.
    </Warning>

    Jika Anda sudah membuat CA untuk opsi ini dan CA tersebut aktif pada tunnel, gunakan `ca.crt` miliknya dan lewati langkah 1 dan 3, karena CA baru akan mengambil salah satu dari dua tempat yang tersedia pada tunnel.

    Buat dan periksa sertifikat sebelum Anda melakukan deployment:

    <Steps>
      <Step title="Buat CA">
        Di sistem sertifikat Anda, buat CA root yang ditandatangani sendiri yang memenuhi semua [persyaratan sertifikat CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements#ca-certificate-requirements). Simpan sertifikatnya sebagai `ca.crt`.
      </Step>

      <Step title="Terbitkan sertifikat server">
        Langsung dari CA tersebut, terbitkan `tls.crt` dan `tls.key` yang memenuhi semua [persyaratan sertifikat server](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements#server-certificate-requirements). Dengan domain dari halaman tunnel, cantumkan salah satu dari berikut ini di sertifikat:

        * Wildcard `*.<your-tunnel-domain>`
        * Hostname setiap rute, seperti `docs.abc123.tunnel.anthropic.com`
      </Step>

      <Step title="Tambahkan CA ke tunnel">
        Bersama Pemilik, [tambahkan CA ke tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#add-a-ca-to-the-tunnel).
      </Step>

      <Step title="Periksa sertifikat server">
        [Periksa sertifikat server](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#check-a-server-certificate), dan lanjutkan hanya jika sertifikat tersebut lolos pemeriksaan.
      </Step>

      <Step title="Berikan sertifikat ke proxy">
        Di `values.yaml`, ganti blok `certificates` dengan blok ini.

        ```yaml values.yaml
        certificates:
          serverCertSecret: tunnel-tls
        ```

        Di direktori yang menyimpan sertifikat dan kuncinya, buat Secret tersebut.

        ```bash
        kubectl -n mcp-tunnel create secret generic tunnel-tls \
          --from-file=tls.crt --from-file=tls.key
        ```
      </Step>
    </Steps>
  </Tab>
</Tabs>

## Deploy chart

Langkah-langkah ini memberi Anda deployment referensi, dan Anda bertanggung jawab untuk menyesuaikannya dengan persyaratan keamanan organisasi Anda.

### Tinjau manifest yang dirender

Di direktori yang berisi `values.yaml`, render chart ke `rendered.yaml` dengan versi chart dan digest yang telah Anda verifikasi.

```bash
helm template mcp-tunnel \
  oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
  -n mcp-tunnel \
  -f values.yaml > rendered.yaml
```

Tinjau `rendered.yaml`, dan periksa bahwa setiap `image` memiliki digest yang telah Anda verifikasi. Image yang Anda build di atas image terverifikasi untuk forward proxy memiliki digest Anda sendiri.

### Instal chart

<Tabs>
  <Tab title="Helm">
    Pertahankan `mcp-tunnel` dalam nama rilis Helm. Jika sebuah skrip menyediakan digest, buat skrip berhenti pada nilai kosong, karena dengan nilai kosong Helm menginstal chart apa pun yang disajikan registry.

    ```bash
    helm install mcp-tunnel \
      oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
      -n mcp-tunnel \
      -f values.yaml &&
      kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel
    ```

    Jika instalasi gagal, temukan perbaikannya di bagian [Instalasi Helm gagal dengan error hook](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#helm-install-fails-with-a-hook-error).
  </Tab>

  <Tab title="Argo CD">
    <Steps>
      <Step title="Buat Application">
        <Warning>
          Menggunakan ulang Application dari tunnel stack yang sedang berjalan akan menggantikan stack tersebut.
        </Warning>

        Beri Application nama instalasi dari [Simpan token koneksi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup#store-the-connect-token), dan atur tujuannya ke namespace dengan nama tersebut.

        Jauhkan Secret token setup dari manifest Application, karena komponen setup berjalan sebelum Argo CD menerapkan manifest tersebut. Dengan CA Anda sendiri, jauhkan juga `tunnel-ca`, agar prune tidak dapat menghapusnya.
      </Step>

      <Step title="Sematkan chart yang Anda verifikasi">
        **Argo CD 3.1 atau yang lebih baru:** Gunakan sumber `oci://` ini, dan pertahankan digest chart di `targetRevision`. Jika diisi dengan versi, Argo CD men-deploy chart apa pun yang disajikan registry.

        ```yaml
        source:
          repoURL: oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel
          path: .
          targetRevision: <chart-digest>
        ```

        **Sebelum Argo CD 3.1:** Gunakan sumber dengan field `chart`, yang hanya menerima versi. Salin chart terverifikasi ke registry yang Anda kendalikan dan yang memiliki tag yang tidak dapat diubah, lalu atur versi persisnya.
      </Step>

      <Step title="Tambahkan nilai Anda dan sinkronkan">
        Tambahkan nilai Anda di bawah `helm.valuesObject` dalam blok `source`. Jika Anda menggunakan ulang nilai yang mengatur `setup.skip: true`, atur ke `false` untuk sinkronisasi ini. Lalu, lakukan sinkronisasi.

        Jika sinkronisasi gagal, temukan perbaikannya di bagian [Sinkronisasi Argo CD gagal saat setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#an-argo-cd-sync-fails-at-setup).
      </Step>

      <Step title="Selesaikan deployment">
        Dengan CA Anda sendiri, atur `setup.skip: true` setelah sinkronisasi pertama, lalu sinkronkan lagi. Tanpa nilai tersebut, [proses setup di Argo CD](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#argo-cd) berikutnya dapat memberi pod yang sedang berjalan sertifikat yang tidak dipercayai tunnel. Lanjutkan ketika pod sudah Ready.
      </Step>
    </Steps>
  </Tab>

  <Tab title="kubectl apply">
    Terapkan `rendered.yaml` dengan `kubectl apply -f rendered.yaml` atau Kustomize. Lalu, jalankan `kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel`.
  </Tab>
</Tabs>

Jika pod tidak menjadi Ready, temukan perbaikannya di bagian [Rollout tidak selesai](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#a-rollout-does-not-finish).

Catat versi dan digest chart di samping `values.yaml`, karena setiap perubahan berikutnya memerlukannya. Jangan hapus Secret berikut:

* `tunnel-connect`
* `tunnel-ca` atau `tunnel-tls`, selama `values.yaml` menyebutkannya
* Dengan token setup atau CA Anda sendiri, `mcp-tunnel`, yang menyimpan kunci CA yang [memperbarui sertifikat server](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#renew-the-server-certificate)

### Cabut token setup

Dengan opsi **Token setup**, cabut token segera setelah setup berhasil.

Instalasi yang sedang berjalan tidak memerlukan token tersebut. Jika Anda menyimpannya untuk instalasi ini, hapus terlebih dahulu Secret-nya. Penghapusan ini tidak mencabut token tersebut. Biarkan nilai `certificates.setupTokenSecret` instalasi tersebut tetap ada, karena upgrade dan sinkronisasi berikutnya tetap berfungsi tanpa Secret tersebut.

```bash
kubectl -n mcp-tunnel delete secret tunnel-setup
```

Jika tidak ada token setup yang dibuat untuk tunnel tersebut, lewati langkah-langkah berikut.

<Warning>
  Hingga token setup dicabut atau kedaluwarsa, pemegangnya dapat menambahkan atau mencabut CA pada tunnel.
</Warning>

Untuk mencabut token setup dan memeriksa CA tunnel, lakukan langkah-langkah ini satu kali untuk setiap token:

<Steps>
  <Step title="Cabut token">
    Jika token belum dicabut, minta Pemilik untuk mencabutnya di bawah **Setup tokens** (Token setup) pada halaman tunnel.
  </Step>

  <Step title="Cetak sidik jari CA">
    [Cetak sidik jari CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint) dari setiap instalasi tunnel, termasuk yang dihentikan dan yang berbagi klaster atau host. Gunakan nama instalasi dan konteks klaster masing-masing instalasi di Helm atau direktori deployment masing-masing di Docker Compose. Host tambahan menggunakan CA dari host pertamanya.
  </Step>

  <Step title="Bandingkan sidik jari dengan halaman tunnel">
    Minta Pemilik untuk membandingkan sidik jari dengan **Sertifikat** pada halaman tunnel, karena mencabut token tidak menghapus CA yang ditambahkannya. Jangan berharap menemukan CA forward proxy di antaranya.
  </Step>
</Steps>

Jika tidak ada seorang pun yang dapat menjelaskan CA yang tercantum, bekerja samalah dengan Pemilik untuk mengikuti [Cabut sertifikat yang tidak digunakan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate), yang terlebih dahulu memastikan bahwa CA tersebut bukan CA lama yang masih disajikan oleh suatu instalasi. Jika CA tersebut masih belum dapat dijelaskan setelah pemeriksaan itu, [lakukan juga respons terhadap tunnel MCP yang disusupi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise), bahkan jika Pemilik telah mencabutnya.

### Periksa koneksi

Cari `relay authenticated` di log klien tunnel, yang menunjukkan bahwa Anthropic menerima [token koneksi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials).

```bash
kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway
kubectl -n mcp-tunnel logs -l app.kubernetes.io/component=gateway -c tunnel-client --prefix --tail=-1 |
  grep -E "relay authenticated|at capacity"
```

Setiap pod menampilkan `2/2` di bawah `READY`, baris `relay authenticated` mencantumkan nama rute Anda, dan tidak ada baris `at capacity` yang muncul.

Jika output Anda berbeda, temukan kasus Anda di [Memeriksa tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#check-the-connection). Hanya panggilan alat di [Verifikasi tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup#verify) yang membuktikan bahwa domain dan sertifikat sudah benar.

## Tambahkan server Anda sebagai konektor

Untuk instalasi lain dari tunnel yang sudah ada, lewati setiap server yang sudah memiliki konektor.

Setiap server MCP memerlukan satu konektor kustom. URL-nya menggabungkan nama rute, domain tunnel dari halaman tunnel, dan path server, seperti pada `https://docs.abc123.tunnel.anthropic.com/mcp`.

Jika server otorisasi OAuth berada di dalam jaringan Anda atau daftar izin IP sumbernya memblokir Anthropic, pertama-tama temukan kasusnya:

* **Tidak ada rute pada tunnel:** [Siapkan proses masuk OAuth](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth) sebagai pengganti langkah-langkah berikut.
* **Ada rute dan tidak ada [metadata terpisah](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#publish-split-metadata):** [Atur Tunnel OAuth configuration](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#set-the-tunnel-oauth-configuration) sebagai pengganti langkah-langkah berikut.
* **Ada rute dan metadata terpisah:** Periksa bahwa `authorization_servers` dalam `/.well-known/oauth-protected-resource` server MCP ini mencantumkan hostname rute tersebut, karena jika tidak, proses masuk dapat gagal. Jika sudah tercantum, lanjutkan. Jika belum, edit dokumen tersebut seperti yang ditunjukkan langkah 4 dari [Publikasikan metadata terpisah](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#publish-split-metadata).

Berikan kepada Pemilik URL konektor, [pengaturan autentikasi](https://claude.com/docs/connectors/custom/add-unlisted#choose-authentication-settings) yang harus dipilih, dan ID klien OAuth jika ada. Untuk menambahkan konektor, Pemilik kemudian mengikuti langkah-langkah berikut:

<Steps>
  <Step title="Mulai menambahkan konektor kustom">
    Di claude.ai, buka **Pengaturan organisasi > Konektor** lalu klik **Tambahkan** atau **Tambahkan konektor**. Pilih opsi konektor kustom. Jika dialog meminta jenis, pilih **Web**.
  </Step>

  <Step title="Masukkan URL, nama, dan pengaturan autentikasi">
    Masukkan URL konektor, periksa atau masukkan nama, lalu pilih pengaturan autentikasi.
  </Step>

  <Step title="Tambahkan konektor">
    Biarkan **Tunnel OAuth configuration** (Konfigurasi OAuth tunnel) nonaktif dan klik **Tambahkan**.
  </Step>
</Steps>

## Verifikasi

Untuk instalasi lain dari tunnel yang sudah ada, ulangi pengujian hingga log `mcp-proxy` dari instalasi ini menampilkan `request completed` dengan status `200` atau `202`.

Uji tunnel dengan seorang anggota organisasi Anda. Anggota tersebut menemukan konektor di pengaturan konektor miliknya di claude.ai lalu mengklik **Hubungkan** untuk masuk, seperti yang dijelaskan dalam [Menambahkan konektor melalui URL](https://claude.com/docs/connectors/custom/add-unlisted#add-a-connector-by-url). Kemudian, anggota tersebut meminta Claude menggunakan salah satu alat konektor.

Dalam waktu 2 menit setelah panggilan, jalankan perintah berikut.

```bash
kubectl -n mcp-tunnel logs -l app.kubernetes.io/component=gateway \
  -c mcp-proxy --prefix --tail=-1 --since=2m | grep "request completed"
```

Temukan baris dengan hostname konektor di `request_host`. Respons server MCP Anda ada di `status`:

* **`200` atau `202` pada saat permintaan:** Tunnel berfungsi.
* **`401` sebelum proses masuk:** Ini normal.
* **Tidak ada baris untuk panggilan tersebut, atau statusnya lain:** [Temukan di mana permintaan gagal](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#find-where-a-request-failed).

Dengan beberapa klaster atau host, baca log di masing-masing, dan ulangi panggilan hingga masing-masing menampilkan baris baru, kecuali prosedur Anda menyebutkan instalasi yang harus diuji.

## Bersihkan

Hanya jika Anda tidak lagi membutuhkan tunnel tersebut, [hapus tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/remove-a-tunnel).

## Selengkapnya tentang tunnel MCP

<CardGroup cols={2}>
  <Card title="Cara kerja tunnel MCP" icon="link" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview">
    Dapatkan akses dan ikuti jalur sebuah permintaan.
  </Card>

  <Card title="Siapkan dengan Docker Compose" icon="rocket" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose">
    Deploy di host Linux dan uji panggilan alat.
  </Card>

  <Card title="Migrasi" icon="code" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration">
    Upgrade rilis atau tinggalkan pratinjau riset.
  </Card>

  <Card title="Pemecahan masalah" icon="tool" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting">
    Cocokkan gejala atau error dengan perbaikannya.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Konfigurasi" icon="settings" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    Pengaturan proxy dan nilai chart.
  </Card>

  <Card title="Persyaratan jaringan" icon="link" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements">
    Hostname, port, dan pengaturan forward proxy.
  </Card>

  <Card title="Batas dan kredensial" icon="list" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits">
    Masa berlaku kredensial dan batas maksimum.
  </Card>

  <Card title="Model keamanan" icon="shield" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/security">
    Apa yang dilindungi tunnel dan apa yang tersisa.
  </Card>

  <Card title="Perbaikan setup" icon="tool" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs">
    Jalankan setup lagi atau cabut CA yang tidak digunakan.
  </Card>

  <Card title="Rilis" icon="list" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/releases">
    Versi dan digest.
  </Card>

  <Card title="Domain atau ID yang salah" icon="tool" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id">
    Koreksi nilai yang disimpan oleh setup.
  </Card>

  <Card title="Persyaratan sertifikat" icon="lock" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements">
    Aturan untuk CA dan sertifikat server Anda.
  </Card>
</CardGroup>
