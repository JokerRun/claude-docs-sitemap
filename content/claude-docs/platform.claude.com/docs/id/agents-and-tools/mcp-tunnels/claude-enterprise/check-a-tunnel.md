---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: f96bf930d97507c8461830cbd5bcf3cd3999d4f38d52b62c619ee4b848419fa3
---

---
title: Memeriksa tunnel MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel
description: Periksa koneksi tunnel, uji dengan panggilan alat, temukan di mana permintaan gagal, dan cetak sidik jari CA-nya.
---

Beberapa perintah pada setiap instalasi [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works) menunjukkan apakah kegagalan berasal dari koneksi, sertifikat, atau server MCP Anda.

Untuk tunnel pratinjau riset di claude.ai (halamannya menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi)), petunjuk ini hanya berlaku pada rilis 3.0.0 atau yang lebih baru. Pada rilis sebelumnya, ikuti [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview) atau hubungi tim akun Anthropic Anda.

Kecuali jika suatu langkah menyatakan lain, aturan berikut berlaku:

* **Helm:** Perintah menggunakan `values.yaml` dan nama `mcp-tunnel`.
* **Docker Compose:** Perintah dijalankan di direktori deployment instalasi.
* **Instalasi dengan [nama instalasi lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name):** Gunakan nama tersebut sebagai pengganti `mcp-tunnel` di setiap langkah dan perintahnya, termasuk di halaman yang ditautkan.
* **Argo CD atau `kubectl apply` (termasuk Kustomize):** Ikuti petunjuk Helm jika alat Anda tidak memiliki petunjuknya sendiri.

## Periksa koneksi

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
    ```bash
    docker compose logs tunnel-client | grep -E "relay authenticated|at capacity"
    ```

    Baris `relay authenticated` mencantumkan nama rute Anda, dan tidak ada baris `at capacity` yang muncul.
  </Tab>
</Tabs>

Jika output Anda berbeda, temukan kasus Anda:

* **Tidak ada baris log dalam beberapa detik pertama:** Jalankan pencarian lagi.
* **Masih tidak ada baris `relay authenticated`:** Ikuti [Klien tunnel tidak pernah terhubung](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-client-never-connects).
* **Ada baris `at capacity`:** Ikuti [Tunnel mencapai kapasitas](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-is-at-capacity), kecuali jika itu adalah baris lama dari pod Helm yang menampilkan `2/2`.
* **Pod yang tetap di bawah `2/2`:** Ikuti [Rollout tidak selesai](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#a-rollout-does-not-finish).
* **Nama rute yang hilang:** [Tambahkan rute](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/add-a-server#add-the-route).

Baris-baris tersebut tidak membuktikan adanya koneksi saat ini atau domain dan sertifikat yang benar. Ketika sebuah server memiliki konektor, [uji tunnel dengan panggilan alat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call).

## Uji tunnel dengan panggilan alat

Uji tunnel dengan seorang anggota organisasi Anda. Anggota tersebut menemukan konektor di pengaturan konektor miliknya di claude.ai lalu mengklik **Hubungkan** untuk masuk, seperti yang dijelaskan dalam [Menambahkan konektor melalui URL](https://claude.com/docs/connectors/custom/add-unlisted#add-a-connector-by-url). Kemudian, anggota tersebut meminta Claude menggunakan salah satu alat konektor.

Dalam waktu 2 menit setelah panggilan, jalankan perintah berikut.

<Tabs>
  <Tab title="Helm">
    ```bash
    kubectl -n mcp-tunnel logs -l app.kubernetes.io/component=gateway \
      -c mcp-proxy --prefix --tail=-1 --since=2m | grep "request completed"
    ```
  </Tab>

  <Tab title="Docker Compose">
    ```bash
    docker compose logs --since 2m mcp-proxy | grep "request completed"
    ```
  </Tab>
</Tabs>

Temukan baris dengan hostname konektor di `request_host`. Respons server MCP Anda ada di `status`:

* **`200` atau `202` pada saat permintaan:** Tunnel berfungsi.
* **`401` sebelum proses masuk:** Ini normal.
* **Tidak ada baris untuk panggilan tersebut, atau statusnya lain:** [Temukan di mana permintaan gagal](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#find-where-a-request-failed).

Dengan beberapa klaster atau host, baca log di masing-masing, dan ulangi panggilan hingga masing-masing menampilkan baris baru, kecuali prosedur Anda menyebutkan instalasi yang harus diuji.

## Temukan di mana permintaan gagal

Baca log klien tunnel dan log proxy dari 15 menit terakhir.

<Tabs>
  <Tab title="Helm">
    ```bash
    kubectl -n mcp-tunnel logs -l app.kubernetes.io/component=gateway -c tunnel-client --prefix --tail=-1 --since=15m
    kubectl -n mcp-tunnel logs -l app.kubernetes.io/component=gateway -c mcp-proxy --prefix --tail=-1 --since=15m
    ```
  </Tab>

  <Tab title="Docker Compose">
    ```bash
    docker compose logs --since 15m tunnel-client
    docker compose logs --since 15m mcp-proxy
    ```
  </Tab>
</Tabs>

Untuk menemukan di mana permintaan gagal, periksa setiap titik kegagalan secara berurutan:

<Steps>
  <Step title="Periksa koneksi klien tunnel ke Anthropic">
    * **Helm:** [Periksa bahwa setiap pod dalam status Ready](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#check-the-connection), yang memerlukan setidaknya satu koneksi.
    * **Docker Compose:** Jalankan perintah `doctor` di [Klien tunnel tidak pernah terhubung](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-client-never-connects), dan ikuti kasus untuk hasilnya, bahkan jika lolos.
  </Step>

  <Step title="Periksa handshake TLS antara Anthropic dan proxy">
    Ketika gagal, proxy mencatat log [`tls handshake failed`](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#proxy-logs-tls-handshake-failed) atau [`refused inner TLS handshake`](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#proxy-logs-refused-inner-tls-handshake).
  </Step>

  <Step title="Periksa perutean proxy ke server MCP Anda">
    Proxy mencatat log `request completed` dengan status server Anda atau salah satu [Error proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#routes-and-certificates), yang mencakup `421` dan pengalihan. Status `404` dapat berarti path yang salah di URL konektor.
  </Step>
</Steps>

Jika log tidak menampilkan apa pun untuk permintaan tersebut, lakukan pemeriksaan organisasi, sertifikat, dan rute di [Penambahan konektor gagal, atau tidak ada alat yang muncul](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#connector-fails).

## Cetak sidik jari CA

Pada rilis sebelum 3.0.0, mintalah sidik jari otoritas sertifikat (CA) kepada tim akun Anthropic Anda, dan jangan mencabut sertifikat apa pun sampai saat itu.

<Warning>
  Saat CA dicabut, permintaan langsung gagal pada instalasi mana pun yang masih menggunakannya, hingga Pemilik menambahkannya kembali atau Anda menggantinya.
</Warning>

Cetak sidik jari untuk setiap instalasi sebelum Anda meminta Pemilik (Pemilik atau Pemilik utama) untuk mencabut CA. Ke-64 karakter heksadesimal tersebut menunjukkan CA mana, di bawah **Sertifikat** pada halaman tunnel, yang merupakan milik instalasi tersebut. Dengan sertifikat server Anda sendiri, gunakan tab **Sertifikat server Anda sendiri** pada deployment apa pun.

<Tabs>
  <Tab title="Helm">
    ```bash
    kubectl -n mcp-tunnel get secret mcp-tunnel -o jsonpath='{.data.ca\.crt}' | base64 -d |
      openssl x509 -noout -fingerprint -sha256 | cut -d= -f2 | tr -d : | tr A-F a-f
    ```
  </Tab>

  <Tab title="Docker Compose">
    Jalankan perintah ini di direktori deployment (pada [host pertama](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host) jika Anda menambahkan host).

    ```bash
    sudo cat data/ca.crt | openssl x509 -noout -fingerprint -sha256 | cut -d= -f2 | tr -d : | tr A-F a-f
    ```
  </Tab>

  <Tab title="Sertifikat server Anda sendiri">
    Gunakan `ca.crt` dari CA yang menandatangani `tls.crt` yang di-deploy pada instalasi ini, yang mungkin bukan CA terbaru Anda.

    Di direktori yang berisi `ca.crt`, cetak sidik jari SHA-256-nya.

    ```bash
    openssl x509 -in ca.crt -noout -fingerprint -sha256 | cut -d= -f2 | tr -d : | tr A-F a-f
    ```
  </Tab>
</Tabs>

## Referensi

<CardGroup cols={2}>
  <Card title="Konfigurasi" icon="settings" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    Pengaturan proxy dan nilai chart.
  </Card>

  <Card title="Perbaikan setup" icon="tool" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs">
    Jalankan setup lagi atau cabut CA yang tidak digunakan.
  </Card>
</CardGroup>
