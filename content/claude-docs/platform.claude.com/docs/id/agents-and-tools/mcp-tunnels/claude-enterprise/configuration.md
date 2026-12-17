---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 8c9c9d15f3bce3c3133c921d80ab1a0aaaec7bdff4a9c2b1ee6b7dc586647185
---

---
title: Konfigurasi tunnel stack MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration
description: Pengaturan proxy, nilai chart Helm, opsi upgrade, registry dan image, nama instalasi, serta perilaku Argo CD untuk tunnel stack.
---

Setelah Anda mengedit pengaturan pada instalasi [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works) yang sedang berjalan, [terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change) tersebut. Di Argo CD atau `kubectl apply`, ikuti petunjuk Helm kecuali suatu bagian atau tab menyebutkan alat Anda.

Jika Anda sudah memiliki tunnel pratinjau riset di claude.ai, baca terlebih dahulu [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview). Halaman untuk tunnel tersebut menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi).

## Pengaturan proxy

Field ini mengonfigurasi `mcp-proxy`, bukan [forward proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy). Hanya `routes` yang wajib. Titik menandai kunci bertingkat. Proxy tidak akan dimulai jika konfigurasinya memuat kunci yang tidak dikenali.

| Field | Default | Deskripsi |
| ----- | ----- | ----- |
| `routes` | Tidak ada | Pemetaan dari nama rute ke `scheme://host:port` tanpa path |
| `upstream.allowed_ips` | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Alamat atau rentang IPv4 yang dapat dihubungi proxy (menggantikan seluruh daftar default) |
| `upstream.tls.ca_file` | Tidak ada | Path bundel CA yang memverifikasi rute `https://` |
| `upstream.tls.include_system_cas` | `false` | Untuk rute `https://`, apakah proxy memercayai CA publik dan setiap CA yang Anda tambahkan ke image |
| `log_level` | `info` | `debug`, `info`, `warn`, atau `error` |

Rute `https://` memerlukan `include_system_cas: true` atau `ca_file`, yang bundelnya Anda mount di container proxy.

| Deployment | Tempat mengatur field | Cara me-mount bundel |
| ----- | ----- | ----- |
| Helm | Di bawah `gateway.config` dalam `values.yaml` | `gateway.extraVolumes` dan `gateway.extraVolumeMounts` |
| Docker Compose | Dalam `config/mcp-proxy.yaml` | Bind mount read-only pada layanan `mcp-proxy` |

### Izinkan rentang alamat lain

Jika proxy mencatat log [`IP validation failed`](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#proxy-logs-ip-validation-failed) untuk server MCP, izinkan alamat tersebut hanya jika sah, seperti alamat dalam rentang Kubernetes Service di luar RFC 1918.

<Warning>
  Validasi IP adalah perlindungan proxy terhadap “server-side request forgery” (pemalsuan permintaan sisi server), dan `0.0.0.0/0` atau `disable_ip_validation` menghapus perlindungan tersebut.
</Warning>

Biarkan validasi IP tetap aktif, dan izinkan alamat tersebut di `upstream.allowed_ips`:

<Steps>
  <Step title="Cantumkan rentang">
    Masukkan rentang tersempit yang mencakupnya ke dalam baris-baris ini. Cantumkan juga setiap rentang privat yang digunakan server Anda yang lain, seperti `10.0.0.0/8`, karena daftar ini menggantikan rentang default.

    ```yaml
    upstream:
      allowed_ips:
        - 10.0.0.0/8
        - 100.64.12.0/22   # example: a cluster Service range outside RFC 1918
    ```
  </Step>

  <Step title="Tambahkan baris ke konfigurasi Anda">
    Gabungkan baris-baris tersebut tanpa menambahkan kunci `upstream` kedua:

    * **Helm:** Diindentasi di bawah `gateway.config` dalam `values.yaml`
    * **Docker Compose:** Di tingkat teratas `config/mcp-proxy.yaml`
  </Step>

  <Step title="Gunakan rentang tersebut">
    [Terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change).
  </Step>
</Steps>

## Nilai chart Helm

Untuk membaca semua nilai, jalankan `helm show values` dengan alamat chart dari [Instal chart](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup#install-the-chart). Jangan mengulang kunci di `values.yaml`, karena Helm hanya mempertahankan blok terakhirnya dan tidak memberikan peringatan.

| Kasus | Nilai |
| ----- | ----- |
| Node dengan taint | `tolerations` dan, agar pod tetap berada di node tersebut, `nodeSelector` |
| Egress terbatas atau default-deny | [Kebijakan egress](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#egress-policy) |
| Registry Anda sendiri | [Registry privat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-your-own-registry) |

### Kebijakan egress

Untuk membatasi egress pod tunnel, atur `networkPolicy.egress.enabled: true`. Daftar `networkPolicy.egress.mcpServers` yang kosong mengizinkan semua pod di namespace rilis Helm, dan entri pertama mengakhiri default tersebut. Cantumkan setiap server yang menjadi tujuan rute Anda, termasuk yang berada di namespace tersebut. Kebijakan ini hanya berlaku jika plugin jaringan Anda memberlakukan NetworkPolicy.

Contoh di [Atur alamat forward proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#set-the-address) menunjukkan entri `mcpServers`. Salin nilai-nilai lainnya hanya jika berada di belakang forward proxy.

Dengan egress default-deny di klaster, tulis juga aturan Anda sendiri untuk pod lain milik chart, berdasarkan label `app.kubernetes.io/component`-nya:

| Label | Koneksi yang diizinkan |
| ----- | ----- |
| `setup` | DNS, server API Kubernetes, dan `api.anthropic.com` pada port 443 atau forward proxy Anda |
| `cert-renew` | DNS dan server API Kubernetes |

## Opsi upgrade Helm

`gateway.drainSeconds` mengatur berapa lama klien tunnel yang sedang berhenti memberi waktu bagi panggilan yang terbuka untuk selesai: 60 detik secara default, maksimum 300.

Jika Anda kehilangan digest chart, temukan versi yang terinstal beserta digest-nya dengan [Rilis tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/releases). Atau, [upgrade ke rilis baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrade-to-a-new-release).

### Strategi rollout pada batas klien tunnel

Jika Anda harus beroperasi pada [batas klien tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits) di Helm, gunakan strategi yang menghentikan pod lama sebelum memulai pod baru.

<Warning>
  Dengan strategi ini dan satu replika, klaster tidak memiliki koneksi selama rollout, dan tetap terputus jika pod baru tidak dapat terhubung.
</Warning>

Tambahkan `strategy` di bawah kunci `gateway` yang sudah ada, lalu [terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change).

```yaml values.yaml
gateway:
  strategy:
    type: RollingUpdate
    rollingUpdate: {maxSurge: 0, maxUnavailable: 1}
```

## Registry privat

Untuk menjalankan tunnel stack dari registry Anda sendiri, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Verifikasi sebelum menyalin">
    [Verifikasi rilis](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup#verify-the-release) di alamat publik.
  </Step>

  <Step title="Salin rilis">
    Salin rilis berdasarkan digest dengan alat yang mempertahankan digest, seperti `crane copy`.
  </Step>

  <Step title="Gunakan salinannya">
    Arahkan deployment Anda ke salinan tersebut:

    * **Docker Compose:** Atur `PROXY_IMAGE` dan `TUNNEL_CLIENT_IMAGE` di `.env`.
    * **Helm:** Cantumkan pull Secret Anda di bawah `imagePullSecrets`. Di bawah `gateway.image` dan `tunnel.client.image`, atur hanya `repository`, agar digest chart berlaku. Untuk image yang Anda [build untuk forward proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#add-the-ca-to-the-images), atur juga `digest`.
  </Step>
</Steps>

Salin image baru sebelum setiap upgrade.

## Jaga image forward proxy tetap terbaru

Jika Anda mem-build image untuk forward proxy, ulangi hanya kelima langkah di [Tambahkan CA forward proxy ke image](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#add-the-ca-to-the-images), termasuk menyematkan digest, pada waktu-waktu berikut:

* **Sebelum setiap upgrade:** Build di atas rilis baru, karena upgrade mempertahankan digest yang Anda sematkan.
* **Sebelum CA forward proxy berubah:** Masukkan sertifikat lama dan baru ke `forward-proxy-ca.crt`, satu-satunya saat file tersebut memuat dua CA. Setelah Anda menyematkan digest, [terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change).
* **Setelah CA forward proxy berubah:** Build, sematkan, dan terapkan lagi hanya dengan sertifikat baru.

## Nama instalasi

Jika instalasi yang sudah ada bernama `mcp-tunnel`, biarkan saja, karena menggunakan ulang namanya dapat menggantikan stack yang sedang berjalan. Beri instalasi baru nama seperti `mcp-tunnel-3`.

Pertahankan `mcp-tunnel` dalam nama rilis Helm. Jika tidak, nama Deployment, Secret, dan Job akan diawali dengan `<release-name>-mcp-tunnel`, dan perintah di halaman-halaman ini tidak akan menemukannya.

Khusus untuk instalasi baru, gunakan namanya sebagai pengganti `mcp-tunnel` di setiap langkah dan perintah (saat penyiapan dan sesudahnya):

* **Helm:** Gunakan untuk rilis Helm dan namespace. Secret sertifikat menggunakan nama yang sama. Bekerjalah di direktori baru, agar instalasi yang sudah ada tetap mempertahankan `values.yaml` dan `rendered.yaml`-nya.
* **Argo CD:** Gunakan untuk Application dan namespace-nya.
* **Docker Compose:** Gunakan untuk direktori deployment, yang memuat `docker-compose.yaml`, karena Compose menamai project berdasarkan direktorinya.

## Proses setup di Argo CD

Setiap sinkronisasi penuh menjalankan komponen setup, kecuali `setup.skip` bernilai `true` atau Anda menggunakan sertifikat server Anda sendiri. Komponen tersebut menyimpan sertifikat dalam Secret yang namanya sama dengan nama Application.

Sinkronisasi berikutnya bergantung pada [siapa yang membuat sertifikat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificates#choose-who-creates-the-certificates):

* **Token setup:** Setelah berhasil berjalan untuk pertama kalinya, komponen tidak melakukan panggilan API, sehingga sinkronisasi berjalan tanpa token.
* **CA Anda sendiri:** Jauhkan Secret CA dari manifest Application, tempat prune atau penghapusan berantai dapat menghapusnya. Setelah sinkronisasi pertama, atur `setup.skip: true` di nilai chart Anda, lalu sinkronkan lagi. Komponen tidak dapat memeriksa CA atau domain Anda terhadap tunnel. Akibatnya, proses setup setelah perubahan pada Secret CA atau `tunnel.domain` dapat memberi pod yang sedang berjalan sertifikat yang tidak dipercayai tunnel.

Dengan CA Anda sendiri, jalankan satu sinkronisasi penuh dengan `setup.skip: false` dalam setiap kasus berikut, lalu atur kembali ke `true`:

* CA baru (pada sinkronisasi di [Ganti CA Anda sendiri](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-your-own-ca))
* Klaster baru
* Hilangnya Secret yang dibuat oleh komponen
* ID atau domain tunnel yang baru (pada sinkronisasi yang mengoreksi [domain atau ID tunnel MCP yang salah](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#correct-a-wrong-tunnel-domain-or-id))

## Selengkapnya tentang tunnel MCP

<CardGroup cols={2}>
  <Card title="Cara kerja tunnel MCP" icon="link" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview">
    Dapatkan akses dan ikuti jalur sebuah permintaan.
  </Card>

  <Card title="Siapkan dengan Helm" icon="rocket" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup">
    Deploy di Kubernetes dan uji panggilan alat.
  </Card>

  <Card title="Siapkan dengan Docker Compose" icon="rocket" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose">
    Deploy di host Linux dan uji panggilan alat.
  </Card>

  <Card title="Kedaluwarsa dan pembaruan" icon="clock" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/maintain">
    Lacak kapan token dan sertifikat kedaluwarsa.
  </Card>

  <Card title="Migrasi" icon="code" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration">
    Upgrade rilis atau tinggalkan pratinjau riset.
  </Card>

  <Card title="Pemecahan masalah" icon="tool" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting">
    Cocokkan gejala atau error dengan perbaikannya.
  </Card>
</CardGroup>

## Referensi lainnya

<CardGroup cols={2}>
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
</CardGroup>
