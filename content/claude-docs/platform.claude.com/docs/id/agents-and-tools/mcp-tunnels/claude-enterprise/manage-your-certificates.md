---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 03ca25d5e494f93edeca9397f47553008aa187c4472b9cececa38495a04a190a
---

---
title: Menambahkan, memeriksa, dan memperbarui sertifikat tunnel MCP Anda sendiri di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates
description: Tambahkan CA ke tunnel MCP, periksa dan perbarui sertifikat server, atau ubah opsi sertifikat.
---

Tugas-tugas ini ditujukan untuk [sertifikat Anda sendiri](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificates). Tidak ada job yang memperbarui sertifikat server yang Anda terbitkan, dan permintaan akan gagal saat sertifikat tersebut kedaluwarsa.

Jika komponen setup yang menerbitkan sertifikat server, [periksa bahwa pembaruan berjalan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#renew-the-server-certificate) sebagai gantinya.

## Tambahkan CA ke tunnel

Tambahkan “certificate authority” (otoritas sertifikat), atau CA, milik Anda sebelum Anda melakukan deployment sertifikat dari CA tersebut, karena permintaan akan gagal kecuali CA tersebut aktif pada tunnel.

Anda memerlukan OpenSSL 3, seorang Pemilik, dan `ca.crt` dari CA yang dikhususkan untuk tunnel dan memenuhi [persyaratan sertifikat CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements#ca-certificate-requirements). Untuk menambahkan CA, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Cetak sidik jari">
    Di direktori yang berisi `ca.crt`, cetak sidik jari SHA-256-nya.

    ```bash
    openssl x509 -in ca.crt -noout -fingerprint -sha256 | cut -d= -f2 | tr -d : | tr A-F a-f
    ```
  </Step>

  <Step title="Minta Pemilik menambahkan sertifikat">
    Kirim `ca.crt` kepada seorang Pemilik, dan jaga kerahasiaan kunci CA. Seorang Pemilik (Pemilik atau Pemilik utama) membuka halaman tunnel dari [**Pengaturan organisasi > Tunnels**](https://claude.ai/admin-settings/tunnels) di claude.ai. Di sana, Pemilik menambahkan file tersebut dengan **Tambahkan sertifikat**.
  </Step>

  <Step title="Bandingkan sidik jari">
    Minta Pemilik menyalin sidik jari lengkap dari baris yang baru ditambahkan. Mencabut CA yang sedang digunakan membuat permintaan gagal, jadi jika sidik jarinya berbeda, Pemilik mencabut hanya baris tersebut dan menambahkan file itu lagi.
  </Step>

  <Step title="Tunggu sebelum melakukan deployment">
    Tunggu 1 menit, karena CA baru dapat memerlukan waktu untuk diterapkan. Lalu, lanjutkan tugas Anda.
  </Step>
</Steps>

## Periksa sertifikat server

Periksa setiap sertifikat server yang Anda terbitkan sebelum Anda melakukan deployment. Proxy tidak dapat mendeteksi sertifikat yang tidak dipercayai tunnel, sehingga tunnel stack tampak sehat sementara [setiap permintaan gagal](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#proxy-logs-tls-handshake-failed).

<Steps>
  <Step title="Pastikan CA aktif">
    Lewati langkah ini hanya jika Anda telah menambahkan CA sebelumnya dalam tugas yang sama, karena langkah berikutnya hanya membandingkan file lokal.

    Di direktori yang berisi `ca.crt`, cetak sidik jari SHA-256-nya.

    ```bash
    openssl x509 -in ca.crt -noout -fingerprint -sha256 | cut -d= -f2 | tr -d : | tr A-F a-f
    ```

    Minta seorang Pemilik menemukan sidik jari di bawah **Sertifikat** pada halaman tunnel. Jika CA tersebut tidak aktif, temukan kasus Anda:

    * **Belum pernah ditambahkan:** [Tambahkan CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#add-a-ca-to-the-tunnel).
    * **Dicabut atau kedaluwarsa:** [Ganti CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca).
  </Step>

  <Step title="Periksa sertifikat dan kuncinya">
    Dengan OpenSSL 3, jalankan perintah-perintah ini di tempat Anda menyimpan `ca.crt`, `tls.crt`, dan `tls.key`. Ganti `docs.abc123.tunnel.anthropic.com` dengan salah satu hostname rute Anda.

    ```bash
    openssl verify -CAfile ca.crt -no-CApath -no-CAstore -x509_strict -purpose sslserver \
      -auth_level 2 -verify_hostname docs.abc123.tunnel.anthropic.com tls.crt
    openssl x509 -in tls.crt -noout -ext subjectAltName
    [ "$(openssl x509 -in tls.crt -noout -pubkey)" = "$(openssl pkey -in tls.key -pubout)" ] && echo "key matches"
    ```

    Sertifikat lolos hanya jika Anda melihat ketiga hasil berikut:

    * **Kepercayaan:** Perintah pertama mencetak `tls.crt: OK`.
    * **Hostname:** Perintah kedua menampilkan hostname setiap rute atau wildcard untuk domain tunnel Anda sebagai entri `DNS:`.
    * **Kunci:** Perintah ketiga mencetak `key matches` tanpa prompt passphrase.
  </Step>
</Steps>

Jika ada hasil yang tidak muncul, bandingkan kedua sertifikat dengan [persyaratan sertifikat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements), dan terbitkan sertifikat server yang lolos.

## Perbarui sertifikat server Anda

Perbarui sertifikat server Anda sendiri sebelum [tanggal kedaluwarsanya](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#track-expiry-dates) atau untuk menambahkan hostname. Proxy memuat sertifikat baru tanpa perlu dimulai ulang.

Kecuali jika suatu langkah menyatakan lain, aturan berikut berlaku:

* **Helm:** Perintah menggunakan `values.yaml` dan nama `mcp-tunnel`.
* **Docker Compose:** Perintah dijalankan di direktori deployment instalasi.
* **Instalasi dengan [nama instalasi lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name):** Gunakan nama tersebut sebagai pengganti `mcp-tunnel` di setiap langkah dan perintahnya, termasuk di halaman yang ditautkan.
* **Argo CD atau `kubectl apply` (termasuk Kustomize):** Ikuti petunjuk Helm jika alat Anda tidak memiliki petunjuknya sendiri.

Untuk memperbarui sertifikat, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Terbitkan sertifikat baru">
    Dari CA Anda, terbitkan `tls.crt` dan `tls.key` baru yang memenuhi [persyaratan sertifikat server](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements#server-certificate-requirements).
  </Step>

  <Step title="Periksa sertifikat baru">
    [Periksa sertifikat server](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#check-a-server-certificate), dan lanjutkan hanya jika sertifikat tersebut lolos pemeriksaan.
  </Step>

  <Step title="Tulis kedua file ke setiap instalasi">
    <Tabs>
      <Tab title="Helm">
        Di direktori yang menyimpan file-file baru, mutakhirkan Secret `tunnel-tls` yang disebutkan oleh `serverCertSecret`.

        ```bash
        kubectl -n mcp-tunnel create secret generic tunnel-tls \
          --from-file=tls.crt --from-file=tls.key --dry-run=client -o yaml |
          kubectl -n mcp-tunnel patch secret tunnel-tls --patch-file /dev/stdin
        ```
      </Tab>

      <Tab title="Docker Compose">
        Di direktori deployment, salin file-file baru untuk menimpa yang lama. Ganti `/path/to` dengan direktori yang menyimpannya. Gunakan `cp`, karena proxy tidak melihat file yang diganti oleh `mv` atau `install`.

        ```bash
        sudo cp /path/to/tls.key data/tls.key && sudo cp /path/to/tls.crt data/tls.crt
        ```
      </Tab>
    </Tabs>
  </Step>

  <Step title="Periksa bahwa proxy memuat sertifikat">
    Jika pod berada dalam status `Init` di Helm, hapus pod tersebut agar dimulai ulang, dan lewati pemeriksaan ini.

    Pada setiap instalasi, [baca log `mcp-proxy`](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#find-where-a-request-failed). Log tersebut menampilkan `TLS certificate reloaded` dalam waktu 2 menit setelah file ditulis.
  </Step>
</Steps>

Jika baris tersebut tidak ada, temukan apa yang ditampilkan log:

* **`reload cert failed` tanpa pemuatan ulang setelahnya:** Proxy masih menyajikan sertifikat lama, jadi koreksi file-file tersebut.
* **Tidak ada kegagalan, dan Anda menggunakan `mv` atau `install` di Docker Compose:** [Buat ulang kedua container](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change). Container tersebut dimulai dengan file-file baru.
* **Tidak ada kegagalan dalam kasus lain:** Proxy tidak melihat file-file tersebut, jadi periksa bahwa Anda menulisnya ke instalasi ini.

## Ubah opsi sertifikat

Ganti instalasi yang sedang berjalan dengan instalasi kedua yang menggunakan [opsi sertifikat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificates#choose-who-creates-the-certificates) baru. Keduanya dihitung terhadap [batas tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits), dan masing-masing dapat menerima permintaan apa pun selama keduanya terhubung. Selesaikan [penggantian CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca) yang sedang berlangsung, jika ada, sebelum Anda mulai.

### Tambahkan instalasi kedua

Untuk menambahkan instalasi dengan opsi baru, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Tetap dalam batas tiga klien tunnel">
    Jika ada dua [host tambahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host), [hapus satu host tambahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#remove-one-cluster-or-host) terlebih dahulu.

    Di Helm, pilih `gateway.replicaCount` instalasi kedua sehingga total semua instalasi paling banyak tiga klien tunnel (pod dan host); jika tidak, salah satunya dapat ditolak. Di samping satu instalasi default, yang memiliki dua, gunakan `1`. Jika tiga sudah berjalan, turunkan jumlah pada satu instalasi dan [terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change) terlebih dahulu.
  </Step>

  <Step title="Pilih nama dan direktori">
    Pilih [nama instalasi lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name) untuk instalasi kedua, dan gunakan nama tersebut di setiap langkah dan perintah untuk instalasi itu. Bekerjalah di direktori baru, sehingga file-file instalasi pertama tidak tertimpa.
  </Step>

  <Step title="Periksa apakah instalasi pertama perlu dihapus lebih awal">
    Lewati langkah ini kecuali semua hal berikut benar:

    * Instalasi kedua memerlukan CA yang belum ada di tunnel.
    * Instalasi lain menggunakan CA kedua tunnel.
    * Tidak ada instalasi lain, kecuali host tambahan, yang berbagi CA instalasi pertama.

    Untuk menghapus instalasi pertama lebih awal, pertama-tama [hapus setiap host tambahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#remove-one-cluster-or-host) milik instalasi pertama. Lalu, [hapus instalasi pertama](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#remove-one-cluster-or-host), menggunakan nama dan direktorinya sendiri. Di sana, seorang Pemilik mencabut CA-nya jika tidak ada yang lain yang menggunakannya.
  </Step>

  <Step title="Siapkan instalasi kedua">
    Siapkan instalasi kedua dengan opsi baru dan jumlah dari langkah 1, jika ada. Ikuti [penyiapan dengan Helm](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup) atau [penyiapan dengan Docker Compose](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose) dari awal hingga akhir sebagai instalasi lain dari tunnel yang sudah ada.
  </Step>
</Steps>

### Hapus instalasi pertama

Lanjutkan hanya jika instalasi kedua lolos uji panggilan alat di halaman penyiapan. Untuk memindahkan host tambahan dan menghapus instalasi pertama, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Pindahkan host tambahan">
    Jika Anda [menambahkan host Docker Compose](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host), host tersebut masih menggunakan CA instalasi pertama. Dengan nama dan direktori masing-masing host, [hapus host tersebut](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#remove-one-cluster-or-host) dan [tambahkan host tersebut lagi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-host) dari instalasi kedua, yang kini menjadi host pertama.
  </Step>

  <Step title="Hapus instalasi pertama jika belum">
    Kecuali Anda telah menghapusnya lebih awal, [hapus instalasi pertama](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#remove-one-cluster-or-host), menggunakan nama dan direktorinya sendiri. Di sana, seorang Pemilik mencabut CA-nya jika tidak ada yang lain yang menggunakannya.
  </Step>

  <Step title="Tambahkan kembali host yang Anda hapus">
    Jika instalasi kedua telah lolos ujinya, [tambahkan setiap host](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-host) yang Anda hapus pada langkah 1 atau 3 dari [Tambahkan instalasi kedua](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#add-the-second-install), dan gunakan instalasi kedua sebagai host pertamanya.
  </Step>

  <Step title="Opsional: Naikkan jumlah replika di Helm">
    Di Helm, Anda dapat menaikkan `gateway.replicaCount` instalasi kedua ke nilai instalasi pertama dan [menerapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change).
  </Step>
</Steps>

## Referensi

<CardGroup cols={2}>
  <Card title="Persyaratan sertifikat" icon="lock" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements">
    Aturan untuk CA dan sertifikat server Anda.
  </Card>

  <Card title="Batas dan kredensial" icon="list" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits">
    Masa berlaku kredensial dan batas maksimum.
  </Card>
</CardGroup>
