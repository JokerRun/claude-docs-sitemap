---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 900a026e5107f2c3af4a95844b46245bb15de55623dda0e93ebe3c0e12ff4678
---

---
title: Menyiapkan tunnel MCP di Claude Enterprise dengan Docker Compose
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose
description: Buat tunnel di claude.ai, deploy tunnel stack pada host Linux dengan Docker Compose, dan tambahkan server MCP Anda sebagai konektor.
---

Anda, sebagai teknisi, melakukan deployment [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works) pada host Linux. Seorang Pemilik (Pemilik atau Pemilik utama) melakukan langkah-langkah di claude.ai. Jalankan perintah di bash atau zsh. Untuk Kubernetes, [siapkan tunnel dengan Helm](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup) sebagai gantinya.

Jika Anda sudah memiliki tunnel pratinjau riset di claude.ai, baca terlebih dahulu [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview). Halaman untuk tunnel tersebut menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi).

## Prasyarat

Anda memerlukan hal berikut untuk deployment:

* Host atau VM Linux dengan Docker Compose 2.24 atau yang lebih baru
* Pengguna dengan akses ke Docker dan `sudo`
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

Pilih opsi pertama yang sesuai, dan beri tahu Pemilik apakah Anda memerlukan token setup.

| Opsi | Gunakan saat | Konsekuensi |
| ----- | ----- | ----- |
| Sertifikat server Anda sendiri | Kunci CA harus tetap berada di luar deployment | Anda membuat CA khusus, serta menerbitkan dan memperbarui sertifikat |
| CA Anda sendiri | Deployment tidak dapat memiliki token setup atau tidak dapat memiliki akses ke `api.anthropic.com` | Anda membuat CA, dan kuncinya berada di deployment |
| Token setup | Tidak ada opsi lain yang sesuai | Kunci CA berada di deployment |

Dua opsi pertama adalah [sertifikat Anda sendiri](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificates).

## Buat tunnel dan tokennya

Jika Anda hanya memerlukan satu host lagi di samping instalasi Docker Compose yang sedang berjalan, [tambahkan host](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-host) alih-alih mengikuti halaman ini.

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

## Tulis file deployment

Langkah-langkah ini memberi Anda deployment referensi, dan Anda bertanggung jawab untuk menyesuaikannya dengan persyaratan keamanan organisasi Anda.

Untuk lebih banyak host, siapkan host pertama di sini, lalu [tambahkan host](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-host).

### Siapkan direktori deployment

Untuk instalasi lain dari tunnel yang sudah ada, gunakan ID dan domain tunnel yang sama. Untuk instalasi apa pun, jika Anda menyalin rilis ke registry privat, gunakan alamat salinan Anda di `PROXY_IMAGE` dan `TUNNEL_CLIENT_IMAGE`.

<Warning>
  Jika host sudah menjalankan tunnel stack dari direktori bernama `mcp-tunnel`, gunakan [nama instalasi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name) lain. Nama yang sama akan menggantikan container stack tersebut dan dapat menimpa file-filenya.
</Warning>

Buat direktori beserta file `.env`-nya dengan ID tunnel, domain tunnel, dan digest image Anda.

```bash
mkdir -p mcp-tunnel/config && cd mcp-tunnel
cat > .env <<'EOF'
TUNNEL_ID=tnl_01...
TUNNEL_DOMAIN=abc123.tunnel.anthropic.com
PROXY_IMAGE=us-docker.pkg.dev/anthropic-public-registry/images/tunnel-gateway@<gateway-digest>
TUNNEL_CLIENT_IMAGE=us-docker.pkg.dev/anthropic-public-registry/images/tunnel-client@<client-digest>
EOF
sudo install -d -m 0700 -o 65532 -g 65532 data
```

Jalankan perintah-perintah selanjutnya di direktori ini.

Minta Pemilik untuk membandingkan ID tunnel dan domain di `values.yaml` (Helm) atau `.env` (Docker Compose) dengan halaman tunnel, karena komponen setup tidak dapat mendeteksi domain yang salah.

### Tulis docker-compose.yaml

<Warning>
  Proxy tidak mengautentikasi pemanggilnya, sehingga setiap proses yang dapat menjangkaunya dapat menjangkau server MCP Anda.
</Warning>

Jauhkan proses lain dari proxy:

* Pastikan file Compose tidak memiliki entri `ports`.
* Jauhkan container lain dari jaringan Docker yang dibuat oleh Compose.
* Batasi siapa yang dapat menjalankan proses di host.

Buat file Compose.

```bash
cat > docker-compose.yaml <<'EOF'
x-hardening: &hardening
  user: "65532:65532"
  read_only: true
  security_opt:
    - no-new-privileges:true
  cap_drop:
    - ALL
  logging:
    options:
      max-size: "10m"
      max-file: "3"

services:
  setup:
    <<: *hardening
    image: ${PROXY_IMAGE:?}
    entrypoint: ["/setup"]
    command:
      - init
      - --api-url=https://api.anthropic.com
      - --output=dir:/data
      - --transport=relay
      - --tunnel-id=${TUNNEL_ID:?}
      - --tunnel-domain=${TUNNEL_DOMAIN:?}
      - --skip-token
      - --register-ca
    volumes:
      - ./data:/data
    profiles: ["setup"]

  mcp-proxy:
    <<: *hardening
    image: ${PROXY_IMAGE:?}
    command: ["-config=/etc/mcp-gateway/config.yaml", "-tunnel-domain=${TUNNEL_DOMAIN:?}"]
    # Hanya file ini: proxy tidak boleh membaca kunci CA atau token koneksi.
    volumes:
      - {type: bind, source: ./config/mcp-proxy.yaml, target: /etc/mcp-gateway/config.yaml, read_only: true, bind: {create_host_path: false}}
      - {type: bind, source: ./data/tls.crt, target: /data/tls.crt, read_only: true, bind: {create_host_path: false}}
      - {type: bind, source: ./data/tls.key, target: /data/tls.key, read_only: true, bind: {create_host_path: false}}
    restart: unless-stopped
    # Lebih lama dari shutdown_timeout dalam konfigurasi proxy
    stop_grace_period: 35s

  tunnel-client:
    <<: *hardening
    image: ${TUNNEL_CLIENT_IMAGE:?}
    command: ["connect", "--config=/etc/tunnel-client/config.yaml"]
    environment:
      TUNNEL_ID: ${TUNNEL_ID:?}
    # Compose menghentikan klien sebelum proxy, dan memulai ulang klien bersama proxy.
    depends_on:
      mcp-proxy: {condition: service_started, restart: true}
    volumes:
      - {type: bind, source: ./config/tunnel-client.yaml, target: /etc/tunnel-client/config.yaml, read_only: true, bind: {create_host_path: false}}
      - {type: bind, source: ./data/connect-token, target: /etc/tunnel-client/connect-token, read_only: true, bind: {create_host_path: false}}
    restart: unless-stopped
    # Lebih lama dari drain_timeout dalam konfigurasi klien
    stop_grace_period: 70s
EOF
```

### Tambahkan nilai forward proxy

Lewati bagian ini kecuali jaringan Anda memiliki forward proxy.

<Steps>
  <Step title="Siapkan alamat forward proxy">
    Berikan alamat forward proxy kepada komponen setup dan klien tunnel dalam variabel lingkungan `HTTPS_PROXY`:

    * Awali alamat dengan `http://`.
    * Jangan atur `HTTP_PROXY`. Anda tidak memerlukan `NO_PROXY`, karena hanya koneksi ke Anthropic yang menggunakan forward proxy.
    * Jika forward proxy memerlukan kredensial, utamakan aturan yang mengizinkan stack lewat tanpa kredensial tersebut.
  </Step>

  <Step title="Tambahkan alamat ke file Compose">
    Di `docker-compose.yaml`, tambahkan baris seperti `HTTPS_PROXY: http://proxy.example.corp:3128` di bawah `environment` untuk setiap layanan berikut:

    * **`tunnel-client`:** Gunakan kunci `environment` yang sudah ada.
    * **`setup`:** Tambahkan kunci `environment`. Jika Anda menghapus layanan ini untuk menggunakan sertifikat server Anda sendiri, lewati layanan ini.
  </Step>

  <Step title="Gunakan image yang Anda build">
    Arahkan deployment ke setiap image yang Anda build untuk forward proxy, jika ada.

    Di `.env`, atur `PROXY_IMAGE` untuk `tunnel-gateway` dan `TUNNEL_CLIENT_IMAGE` untuk `tunnel-client`, masing-masing sebagai `<repository>@<digest>`. Masuk ke registry Anda di setiap host.
  </Step>
</Steps>

### Tulis konfigurasi proxy dan klien

Tunnel stack memerlukan setidaknya satu [rute ke server](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works). Setiap rute mengikuti aturan berikut:

* **Nama:** Gunakan huruf kecil, angka, dan tanda hubung.
* **URL internal:** Gunakan bentuk `scheme://host:port` tanpa path. URL `https://` juga memerlukan `include_system_cas` atau `ca_file` yang di-mount dari [pengaturan proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#proxy-settings).
* **Server:** Rutekan hanya ke server MCP yang [mewajibkan OAuth](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/security#require-authentication) dan, jika proses masuk memerlukannya, ke server otorisasinya. Server otorisasi tersebut memerlukan rute untuk [proses masuk OAuth melalui tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth) jika berada di dalam jaringan Anda atau daftar izin IP sumbernya memblokir Anthropic.

Untuk instalasi lain dari tunnel yang sudah ada, gunakan rute yang sama.

Di direktori deployment, buat file konfigurasi dengan pengeditan berikut:

* Ganti `docs` dan `search` dengan rute Anda. Cantumkan masing-masing dua kali: di bawah `routes` dalam konfigurasi proxy dan berdasarkan nama di bawah `servers` dalam konfigurasi klien tunnel.
* Untuk melindungi dari “server-side request forgery” (pemalsuan permintaan sisi server), atur `upstream.allowed_ips` ke rentang tersempit yang mencakup server yang menjadi tujuan rute Anda.
* Biarkan `${TUNNEL_ID}` seperti yang tertulis.

```bash
cat > config/mcp-proxy.yaml <<'EOF'
listen_addr: ":8080"
log_level: info
shutdown_timeout: 30s
# Dengan ini, proxy menolak kunci yang tidak dikenal dalam file ini.
local_tunnel_client: true
tls:
  cert_file: /data/tls.crt
  key_file: /data/tls.key
routes:
  docs: http://docs-mcp.example.corp:8080
  search: http://10.0.12.7:9000
upstream:
  allowed_ips:
    - 10.0.0.0/8
EOF

cat > config/tunnel-client.yaml <<'EOF'
relay:
  tunnel_id: ${TUNNEL_ID}
  token_file: /etc/tunnel-client/connect-token
proxy:
  url: http://mcp-proxy:8080
  allow_non_loopback: true
drain_timeout: 60s
servers:
  - name: docs
  - name: search
EOF

chmod 644 config/*.yaml
```

## Siapkan sertifikat

Jika Anda menggunakan sertifikat Anda sendiri dan tunnel sudah memiliki token setup, pertama-tama [cabut token setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#revoke-the-setup-token) dan periksa CA tunnel. Kemudian, kembali ke sini, dan lewati langkah tersebut saat Anda mencapainya.

<Tabs>
  <Tab title="Token setup">
    Di direktori deployment, jalankan komponen setup, yang menulis CA-nya dan sertifikat server proxy ke `data/` serta mempertahankan CA yang ditemukannya di sana. Tempelkan token setup saat diminta.

    ```bash
    (
      printf 'Setup token: '; read -rs API_TOKEN; echo
      export API_TOKEN
      docker compose run --rm -T -e API_TOKEN setup </dev/null
    )
    ```

    Log diakhiri dengan `init completed successfully`.

    Jika setup gagal, pertahankan `data/`, koreksi [error setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-errors), dan jalankan perintah lagi.
  </Tab>

  <Tab title="CA Anda sendiri">
    CA berlaku selama 5 tahun, dan Anda [mengganti CA Anda sendiri](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-your-own-ca) lebih dari 90 hari sebelum CA tersebut kedaluwarsa.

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

      <Step title="Arahkan komponen setup ke CA">
        Di `docker-compose.yaml`, ganti baris `--register-ca` dengan baris ini.

        ```yaml docker-compose.yaml
              - --ca-dir=/data/own-ca
        ```
      </Step>

      <Step title="Salin CA dan jalankan setup">
        Di direktori deployment, salin CA ke `data/` dan jalankan setup.

        ```bash
        sudo install -d -m 0700 -o 65532 -g 65532 data/own-ca &&
          sudo install -m 0400 -o 65532 -g 65532 /path/to/ca.crt /path/to/ca.key data/own-ca/ &&
          docker compose run --rm -T setup
        ```

        Log diakhiri dengan `init completed successfully`. Jika tidak, koreksi [error setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-errors).
      </Step>

      <Step title="Amankan kunci CA">
        Pindahkan `ca.key` milik CA dari direktori tempat Anda membuatnya ke pengelola rahasia Anda. Jika Anda menggunakan ulang CA, hapus salinan kerja `ca.key` Anda.

        Pertahankan salinan di `data/own-ca`, yang dibaca oleh setup.
      </Step>
    </Steps>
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

      <Step title="Hapus komponen setup">
        Hapus layanan `setup` dari `docker-compose.yaml`.
      </Step>

      <Step title="Berikan sertifikat ke proxy">
        Di direktori deployment, salin sertifikat dan kuncinya ke `data/`.

        ```bash
        sudo install -m 0600 -o 65532 -g 65532 /path/to/tls.crt /path/to/tls.key data/
        ```
      </Step>
    </Steps>
  </Tab>
</Tabs>

### Cabut token setup

Dengan opsi **Token setup**, cabut token segera setelah setup berhasil. Instalasi yang sedang berjalan dan pembaruannya tidak memerlukannya.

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

## Mulai stack

Di direktori deployment, simpan token koneksi di `data/connect-token`.

```bash
(
  sudo -v && printf 'Connect token: ' && read -rs TOKEN; echo
  [ -n "$TOKEN" ] && printf %s "$TOKEN" |
    sudo install -m 0400 -o 65532 -g 65532 /dev/stdin data/connect-token &&
    sudo ls -l data/connect-token
)
```

Daftar tersebut menampilkan waktu saat ini dan ukuran di atas nol.

Lalu, mulai stack.

```bash
docker compose up -d
```

### Jadwalkan pembaruan sertifikat

Lewati bagian ini hanya jika Anda menggunakan sertifikat server Anda sendiri.

Sebuah perintah harian [memperbarui sertifikat server](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#renew-the-server-certificate), yang berlaku selama 90 hari, saat tersisa 30 hari atau kurang. Untuk menguji dan menjadwalkan perintah, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Uji perintah">
    Masukkan path direktori deployment ke dalam perintah ini dan jalankan sekali.

    ```bash
    cd /path/to/mcp-tunnel && docker compose run --rm -T setup renew-cert --output=dir:/data --renew-before=720h
    ```

    Pada instalasi baru, log menampilkan `server certificate not yet due for renewal; skipping`.
  </Step>

  <Step title="Jadwalkan perintah">
    Jadwalkan perintah setiap hari sebagai pengguna dengan akses ke Docker, misalnya dengan cron, dan buat peringatan saat perintah gagal.
  </Step>
</Steps>

### Lindungi direktori data

Direktori `data/` menyimpan kunci TLS, token koneksi, dan, kecuali Anda menggunakan sertifikat server Anda sendiri, kunci CA. Lindungi direktori ini dengan kontrol izin file dan enkripsi saat disimpan (encryption-at-rest) Anda. Perlakukan akses ke Docker sebagai akses root, dan simpan cadangan terenkripsi. Perbarui cadangan setelah setiap CA atau token baru.

### Periksa koneksi

Cari `relay authenticated` di log klien tunnel, yang menunjukkan bahwa Anthropic menerima [token koneksi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials).

```bash
docker compose logs tunnel-client | grep -E "relay authenticated|at capacity"
```

Baris `relay authenticated` mencantumkan nama rute Anda, dan tidak ada baris `at capacity` yang muncul.

Jika output Anda berbeda, temukan kasus Anda di [Memeriksa tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#check-the-connection). Hanya panggilan alat di [Verifikasi tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#verify) yang membuktikan bahwa domain dan sertifikat sudah benar.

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
docker compose logs --since 2m mcp-proxy | grep "request completed"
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

  <Card title="Siapkan dengan Helm" icon="rocket" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup">
    Deploy di Kubernetes dan uji panggilan alat.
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
