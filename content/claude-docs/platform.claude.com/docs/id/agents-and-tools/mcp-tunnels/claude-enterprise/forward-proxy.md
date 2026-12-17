---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 1e360ce43de70a098029ac80a8ac1122fd41190fbe7f5a40cdc9686b6c123404
---

---
title: Menyiapkan forward proxy untuk tunnel MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy
description: Kirim koneksi keluar tunnel stack melalui forward proxy HTTP jaringan Anda, termasuk forward proxy yang mengintersepsi TLS.
---

Komponen setup dan klien tunnel dari [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works) dapat terhubung ke Anthropic melalui “HTTP forward proxy” (proxy penerus HTTP) jaringan Anda. Proxy tersebut terpisah dari proxy milik stack itu sendiri, `mcp-proxy`.

## Prasyarat

Untuk instalasi baru, ikuti halaman ini sebelum Anda memulai [penyiapan dengan Helm](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup) atau [penyiapan dengan Docker Compose](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose). Untuk instalasi apa pun, Anda memerlukan hal berikut:

* Jika Anda sudah menulisnya, seperti untuk stack yang sedang berjalan atau setup yang gagal, [file `values.yaml`](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup#write-values-yaml) di Helm atau [file `docker-compose.yaml` dan `.env`](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#write-the-deployment-files) di Docker Compose
* Alamat forward proxy yang mengizinkan [koneksi stack ke Anthropic](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#outbound-connections)
* Jalur untuk koneksi keluar lainnya, seperti penarikan image
* Entri untuk alamat egress forward proxy pada [daftar izin IP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#ip-allowlist) organisasi Anda, jika organisasi Anda memilikinya
* Docker, [cosign 3 atau yang lebih baru](https://docs.sigstore.dev/cosign/system_config/installation/), registry container, pilihan [opsi sertifikat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificates#choose-who-creates-the-certificates) Anda, dan salinan sertifikat otoritas sertifikat (CA) root forward proxy dari tim jaringan Anda, jika Anda [mem-build image untuk intersepsi TLS](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#add-the-ca-to-the-images)

## Pilih apa yang diinspeksi forward proxy

Jika forward proxy tidak mengintersepsi TLS, Anda cukup [mengatur alamat forward proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#set-the-address), [mengonfigurasi forward proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#configure-the-forward-proxy), dan [melanjutkan deployment](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#continue-the-deployment).

Jika forward proxy mengintersepsi TLS, forward proxy dapat membaca token setup apa pun. Pemegang token setup dapat menambahkan atau mencabut CA pada tunnel.

<Warning>
  Jika forward proxy menginspeksi semua koneksi, forward proxy juga dapat membaca token koneksi dan hostname tunnel Anda. Pemegang kedua token dapat meniru identitas proxy stack, jadi cabut token setup setelah setup.
</Warning>

Pilih [token tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials) mana yang dapat dibacanya:

| Pilihan | Gunakan saat | Konsekuensi |
| ----- | ----- | ----- |
| Kecualikan klien tunnel | Anda ingin menyembunyikan token koneksi. Forward proxy hanya melihat permintaan komponen setup dan token setup-nya. | Dua hostname memerlukan pengecualian. [Tenant Restrictions](https://support.claude.com/en/articles/13198485-enforce-network-level-access-control-with-tenant-restrictions) tidak berlaku untuk koneksi yang dikecualikan, yang tidak membawa header Tenant Restrictions. |
| Inspeksi semua koneksi | Anda memercayakan kedua token kepada forward proxy. Jangan gunakan pilihan ini jika tidak demikian. | Forward proxy memerlukan pengaturan WebSocket. Setelah image klien tunnel memercayai CA forward proxy, forward proxy juga dapat mengirim permintaannya sendiri ke server MCP Anda, jadi [wajibkan OAuth pada setiap server](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/security#require-authentication). |

Inspeksi tidak memungkinkan forward proxy membaca permintaan atau respons MCP. Permintaan dan respons tersebut berjalan di dalam koneksi yang diinspeksi dalam sesi TLS kedua, antara Anthropic dan `mcp-proxy`.

## Atur alamat forward proxy

Jika Anda belum menulis file milik instalasi ini, lewati bagian ini.

Berikan alamat forward proxy kepada komponen setup dan klien tunnel dalam variabel lingkungan `HTTPS_PROXY`:

* Awali alamat dengan `http://`.
* Jangan atur `HTTP_PROXY`. Anda tidak memerlukan `NO_PROXY`, karena hanya koneksi ke Anthropic yang menggunakan forward proxy.
* Jika forward proxy memerlukan kredensial, utamakan aturan yang mengizinkan stack lewat tanpa kredensial tersebut.

<Tabs>
  <Tab title="Helm">
    Dengan Argo CD, nonaktifkan sinkronisasi otomatis pada stack yang berjalan hingga Anda memverifikasi hasilnya.

    Gabungkan nilai berikut ke dalam `values.yaml`, dan gunakan ulang kunci yang sudah ada, seperti `tunnel`. Jangan sertakan kredensial dalam alamat, karena spesifikasi pod dan riwayat Helm menyimpannya.

    Jangan sertakan `networkPolicy` kecuali Anda menggunakan [kebijakan egress chart](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#egress-policy). Jika Anda menggunakannya, cantumkan server MCP Anda sendiri, termasuk yang berada di namespace rilis Helm, karena entri `mcpServers` pertama mengakhiri aturan default yang mengizinkan pod di sana.

    Dengan kebijakan tersebut, izinkan juga forward proxy:

    * **Instalasi baru, seperti pada contoh:** Isi `anthropic` dengan rentang IP dan port forward proxy.
    * **Stack yang berjalan:** Biarkan `anthropic` tidak berubah hingga [perubahan kebijakan egress kedua](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#finish-the-egress-policy), karena nilai baru dapat memutus koneksi pod lama. Tambahkan forward proxy di bawah `mcpServers` dengan `cidr` dan `port`-nya.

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
  </Tab>

  <Tab title="Docker Compose">
    Di `docker-compose.yaml`, tambahkan baris seperti `HTTPS_PROXY: http://proxy.example.corp:3128` di bawah `environment` untuk setiap layanan berikut:

    * **`tunnel-client`:** Gunakan kunci `environment` yang sudah ada.
    * **`setup`:** Tambahkan kunci `environment`. Jika Anda menghapus layanan ini untuk menggunakan sertifikat server Anda sendiri, lewati layanan ini.
  </Tab>
</Tabs>

## Tambahkan CA forward proxy ke image

Image yang koneksinya diinspeksi harus memercayai CA forward proxy. Kepercayaan tersebut memungkinkan forward proxy membaca token, jadi build hanya image yang dibutuhkan oleh [pilihan inspeksi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#choose-what-it-inspects) Anda. Kedua image tersebut adalah `tunnel-client` dan `tunnel-gateway`. Image yang terakhir menjalankan komponen setup dan `mcp-proxy`.

Jika komponen setup membuat CA instalasi yang sedang berjalan, gunakan kolom token setup bahkan setelah Anda mencabut token tersebut. Proses setup berikutnya dapat gagal tanpa CA forward proxy.

| Pilihan Anda | Dengan token setup | Dengan [sertifikat Anda sendiri](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificates) dan tanpa token setup |
| ----- | ----- | ----- |
| Kecualikan klien tunnel | `tunnel-gateway` | Tidak ada, jadi langsung ke [Konfigurasikan forward proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#configure-the-forward-proxy) |
| Inspeksi semua koneksi | Kedua image | `tunnel-client` |

Anda bertanggung jawab untuk [menjaga image yang Anda build tetap terbaru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#keep-your-images-current). Untuk menambahkan CA ke image, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Verifikasi image yang dipublikasikan">
    Verifikasi rilis, dan simpan digest-nya. Image Anda tidak memiliki tanda tangan dari Anthropic, jadi pemeriksaan ini hanya mencakup image yang dipublikasikan.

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
  </Step>

  <Step title="Simpan sertifikat CA forward proxy">
    Di direktori kosong, simpan sertifikat dalam format PEM sebagai `forward-proxy-ca.crt`. Jangan sertakan kunci privat apa pun, dan jangan sertakan CA lain.
  </Step>

  <Step title="Tulis Dockerfile">
    Di direktori yang sama, buat file ini.

    ```dockerfile Dockerfile
    # check=skip=InvalidDefaultArgInFrom
    ARG IMAGE
    FROM ${IMAGE}
    COPY --chmod=644 forward-proxy-ca.crt /etc/ssl/certs/forward-proxy-ca.crt
    ```
  </Step>

  <Step title="Build dan push image">
    Salin hanya perintah yang Anda butuhkan, dan ganti nilai-nilai berikut:

    * `linux/amd64`: Platform node atau host Anda
    * `<gateway-digest>` dan `<client-digest>`: Digest yang Anda verifikasi
    * `registry.example.corp`: Registry Anda
    * `<chart-version>-1`: Tag baru pilihan Anda untuk setiap build

    ```bash
    docker build --platform linux/amd64 --build-arg IMAGE=us-docker.pkg.dev/anthropic-public-registry/images/tunnel-gateway@<gateway-digest> \
      -t registry.example.corp/tunnel-gateway:<chart-version>-1 . &&
      docker push registry.example.corp/tunnel-gateway:<chart-version>-1

    docker build --platform linux/amd64 --build-arg IMAGE=us-docker.pkg.dev/anthropic-public-registry/images/tunnel-client@<client-digest> \
      -t registry.example.corp/tunnel-client:<chart-version>-1 . &&
      docker push registry.example.corp/tunnel-client:<chart-version>-1
    ```
  </Step>

  <Step title="Sematkan digest Anda">
    Jika Anda belum menulis file milik instalasi ini, catat repositori dan digest setiap image, lalu lewati sisa langkah ini.

    Arahkan deployment ke setiap image yang Anda build untuk forward proxy, jika ada.

    <Tabs>
      <Tab title="Helm">
        Di `values.yaml`, gunakan ulang kunci `gateway` dan `tunnel` yang sudah ada. Atur `repository` dan `digest` di bawah kunci setiap image: `gateway.image` untuk `tunnel-gateway` dan `tunnel.client.image` untuk `tunnel-client`.

        Cantumkan pull Secret di bawah `imagePullSecrets`, dan buat Secret tersebut sebelum Anda melakukan deployment. Saat Anda merender chart, periksa bahwa image memiliki digest Anda.
      </Tab>

      <Tab title="Docker Compose">
        Di `.env`, atur `PROXY_IMAGE` untuk `tunnel-gateway` dan `TUNNEL_CLIENT_IMAGE` untuk `tunnel-client`, masing-masing sebagai `<repository>@<digest>`. Masuk ke registry Anda di setiap host.
      </Tab>
    </Tabs>
  </Step>
</Steps>

## Konfigurasikan forward proxy

Minta tim jaringan Anda menerapkan [pengaturan forward proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#forward-proxy-settings) yang diperlukan. Setiap forward proxy tidak boleh menetapkan batas waktu atau ukuran pada koneksi.

Jika stack sudah berjalan, minta juga mereka untuk tetap membuka jalur langsung ke Anthropic hingga Anda [memeriksa bahwa klien tunnel menggunakan forward proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#check-the-forward-proxy).

## Lanjutkan deployment

Untuk melanjutkan deployment, gunakan kasus pertama yang berlaku untuk instalasi ini:

| Kasus | Yang harus dilakukan |
| ----- | ----- |
| **Setup yang gagal** | [Jalankan setup lagi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-again). Segera setelah setup berhasil, lanjutkan dengan bagian-bagian berikut. |
| **Instalasi baru yang Anda mulai dengan langkah-langkah untuk menambahkan klaster atau host** | Lanjutkan [Tambahkan klaster](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-cluster) atau [Tambahkan host](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-host) dari tempat Anda berhenti, jadi Anda sudah selesai di sini. |
| **Instalasi baru** | Ikuti [Siapkan dengan Helm](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup) atau [Siapkan dengan Docker Compose](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose) dari awal atau, jika Anda sudah memulainya, dari tempat Anda berhenti. Halaman tersebut mencakup sisanya, termasuk mencabut token setup, jika ada, segera setelah setup berhasil, jadi Anda sudah selesai di sini. |
| **Stack yang berjalan** | [Terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change). Lalu, lanjutkan dengan bagian-bagian berikut. |

Jika instalasi Anda memiliki [nama instalasi lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name), gunakan nama tersebut sebagai pengganti `mcp-tunnel` dalam perintah-perintah berikut.

### Cabut token setup

Cabut token setup, jika ada, segera setelah setup berhasil, dan periksa CA tunnel. Di Docker Compose, lewati Secret dan perintahnya.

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

### Selesaikan yang gagal

Setelah setup gagal, selesaikan proses instalasi atau prosedur yang gagal, lalu selesaikan sisa perbaikan yang Anda ikuti.

### Periksa bahwa klien tunnel menggunakan forward proxy

Klien tunnel tanpa alamat forward proxy terhubung langsung ke Anthropic. Klien tersebut lolos [pemeriksaan koneksi di Verifikasi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#verify), tetapi kehilangan koneksinya saat kebijakan egress atau tim jaringan Anda menutup jalur langsung. Biarkan jalur tersebut tetap terbuka hingga pemeriksaan ini berhasil.

Jalankan perintah `doctor` milik klien tunnel, yang menunjukkan cara klien terhubung ke Anthropic.

<Tabs>
  <Tab title="Helm">
    Tunggu hingga rollout selesai dan `kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway` tidak lagi menampilkan pod lama.

    Lalu, jalankan perintah ini pada setiap pod dalam daftar tersebut. Ganti `<pod>` dengan nama pod.

    ```bash
    kubectl -n mcp-tunnel exec <pod> -c tunnel-client -- \
      /tunnel-client doctor --config /etc/tunnel-client/config/tunnel-client-config.yaml
    ```
  </Tab>

  <Tab title="Docker Compose">
    Jalankan perintah ini di direktori deployment.

    ```bash
    docker compose exec tunnel-client /tunnel-client doctor --config /etc/tunnel-client/config.yaml
    ```
  </Tab>
</Tabs>

Pemeriksaan berhasil jika masing-masing dari dua hostname `relay.anthropic.com` memiliki baris `path` yang menyebutkan forward proxy dan baris `auth` yang diawali dengan `OK`. Baris `path` diawali dengan `SKIP`, karena pemeriksaan `auth` menguji koneksi. Jika pemeriksaan tidak berhasil, berhentilah, perbaiki penyebabnya, lalu jalankan perintah lagi:

* **Sebuah hostname tidak memiliki baris `path` yang menyebutkan forward proxy:** [Atur alamat forward proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#set-the-address) untuk klien tunnel. Di Helm, alamat tersebut ditempatkan di bawah `tunnel.client.extraEnv`. Hapus setiap entri `NO_PROXY` yang cocok dengan hostname tersebut. Lalu, [terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change).
* **Sebuah baris `auth` diawali dengan `FAIL`:** Jalankan perintah lagi terlebih dahulu, karena deployment di Anthropic dapat menyebabkan kegagalan singkat. Jika gagal lagi, periksa alamat dan [pengaturan forward proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#forward-proxy-settings), dan cari pesannya di [Error klien tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#tunnel-client-connection).

### Selesaikan kebijakan egress pada stack yang berjalan

Jika Anda menambahkan forward proxy di bawah `mcpServers` dalam kebijakan egress chart, buat perubahan kedua, yang menghapus jalur langsung pod ke Anthropic. Lakukan hanya setelah pemeriksaan menunjukkan bahwa setiap pod [menggunakan forward proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#check-the-forward-proxy):

<Steps>
  <Step title="Arahkan aturan Anthropic ke forward proxy">
    Di `values.yaml`, isi `networkPolicy.egress.anthropic` dengan rentang IP dan port forward proxy.
  </Step>

  <Step title="Hapus entri sementara">
    Hapus hanya forward proxy dari `networkPolicy.egress.mcpServers`.
  </Step>

  <Step title="Terapkan perubahan">
    [Terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change) ke tunnel stack yang sedang berjalan.
  </Step>
</Steps>

## Verifikasi

Cari `relay authenticated` di log klien tunnel, yang menunjukkan bahwa Anthropic menerima [token koneksi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials).

<Tabs>
  <Tab title="Helm">
    ```bash
    kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway
    kubectl -n mcp-tunnel logs -l app.kubernetes.io/component=gateway -c tunnel-client --prefix --tail=-1 |
      grep -E "relay authenticated|at capacity"
    ```

    Setiap pod menampilkan `2/2` di bawah `READY`, baris `relay authenticated` mencantumkan nama rute Anda, dan tidak ada baris `at capacity` yang muncul.
  </Tab>

  <Tab title="Docker Compose">
    Jalankan perintah ini di direktori deployment.

    ```bash
    docker compose logs tunnel-client | grep -E "relay authenticated|at capacity"
    ```

    Baris `relay authenticated` mencantumkan nama rute Anda, dan tidak ada baris `at capacity` yang muncul.
  </Tab>
</Tabs>

Jika output Anda berbeda, temukan kasus Anda di [Periksa koneksi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#check-the-connection). Lalu, [uji tunnel dengan panggilan alat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call).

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
</CardGroup>
