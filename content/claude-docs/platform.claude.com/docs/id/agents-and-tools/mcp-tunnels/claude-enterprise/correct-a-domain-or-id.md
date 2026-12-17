---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: d59dd1cca5f792f9a059c5253a7a376dcae62f2df86a7bcf85f3beee811c0739
---

---
title: Domain atau ID tunnel MCP yang salah di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id
description: Langkah-langkah untuk mengoreksi domain tunnel atau ID tunnel yang disimpan oleh setup.
---

“Setup component” (komponen setup) menyimpan “tunnel domain” (domain tunnel) dan ID tunnel saat pertama kali dijalankan, dan tidak dapat memeriksa domain tersebut. Ketika suatu perbaikan dari pemecahan masalah mengarahkan Anda ke sini, ikuti langkah-langkah ini secara berurutan.

Untuk tunnel pratinjau riset di claude.ai (halamannya menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi)), petunjuk ini hanya berlaku pada rilis 3.0.0 atau yang lebih baru. Pada rilis sebelumnya, ikuti [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview) atau hubungi tim akun Anthropic Anda.

Seorang Pemilik (Pemilik atau Pemilik utama) membuka halaman tunnel dari [**Pengaturan organisasi > Tunnels**](https://claude.ai/admin-settings/tunnels) di claude.ai.

Kecuali jika suatu langkah menyatakan lain, aturan berikut berlaku:

* **Helm:** Perintah menggunakan `values.yaml` dan nama `mcp-tunnel`.
* **Docker Compose:** Perintah dijalankan di direktori deployment instalasi.
* **Instalasi dengan [nama instalasi lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name):** Gunakan nama tersebut sebagai pengganti `mcp-tunnel` di setiap langkah dan perintahnya, termasuk di halaman yang ditautkan.
* **Argo CD atau `kubectl apply` (termasuk Kustomize):** Ikuti petunjuk Helm jika alat Anda tidak memiliki petunjuknya sendiri.

## Edit nilai

Dengan Argo CD, nonaktifkan sinkronisasi otomatis terlebih dahulu, karena sinkronisasi tersebut langsung men-deploy setiap pengeditan. Dengan Argo CD, catat juga `setup.skip`, lalu atur ke `false`.

Kemudian, minta Pemilik membaca nilai-nilai di halaman tunnel yang benar. Edit setiap nilai yang salah, dan jangan deploy dulu:

* **Helm:** `tunnel.domain` atau `tunnel.id` dalam nilai Anda
* **Docker Compose:** `TUNNEL_DOMAIN` atau `TUNNEL_ID` dalam `.env` milik [host pertama](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host)

## Dapatkan kredensial untuk tunnel yang benar

Lompat ke [Deploy nilai yang benar](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#deploy-the-correct-value) jika hanya domain yang salah. Lompat juga ke bagian tersebut jika semua hal berikut benar:

* Token koneksi instalasi ini ada di halaman tunnel yang benar.
* [Sidik jari otoritas sertifikat (CA)](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint) miliknya ada di sana, tidak dicabut.
* Setup tidak pernah berhasil dengan token setup milik tunnel lain.

### Simpan token koneksi

Lewati bagian ini jika token koneksi ada di halaman tunnel yang benar. Jika tidak, minta token koneksi untuk tunnel tersebut kepada Pemilik. Pada host tambahan, tunggu hingga langkah selanjutnya menautkan ke sini.

<Tabs>
  <Tab title="Helm">
    <Steps>
      <Step title="Catat nama Secret lama">
        Catat nama Secret lama dari `tunnel.connectTokenSecret`.
      </Step>

      <Step title="Buat Secret baru">
        Simpan token koneksi baru di Secret baru.

        ```bash
        (
          printf 'Connect token: '; read -rs TOKEN; echo
          [ -n "$TOKEN" ] && printf %s "$TOKEN" |
            kubectl -n mcp-tunnel create secret generic "tunnel-connect-$(date +%Y%m%d%H%M)" \
              --from-file=connect-token=/dev/stdin
        )
        ```

        `kubectl` mencetak nama Secret baru.
      </Step>

      <Step title="Beralih ke Secret baru">
        Atur `tunnel.connectTokenSecret` ke nama yang baru.
      </Step>
    </Steps>
  </Tab>

  <Tab title="Docker Compose">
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
  </Tab>
</Tabs>

### Buat agar tunnel yang benar memercayai CA Anda

Ikuti hanya langkah-langkah untuk CA Anda.

#### Dengan CA atau sertifikat server Anda sendiri

Jika Anda [menyediakan CA atau sertifikat server](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificates), minta Pemilik mencari CA tersebut di halaman tunnel yang benar:

* **CA dicabut di sana:** Jangan menambahkannya. [Ganti CA yang dicabut](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#if-the-ca-was-revoked), dan gunakan sidik jari lama pada langkah 2 dan 3 dari [Cabut kredensial yang tidak digunakan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#revoke-the-unused-credentials).
* **CA tidak ada di sana:** Minta Pemilik untuk [menambahkan CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#add-a-ca-to-the-tunnel).

Kemudian, [deploy nilai yang benar](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#deploy-the-correct-value).

#### Dengan CA yang dibuat oleh setup

Jika setup membuat CA, CA tersebut memerlukan ruang dalam [batas maksimum tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits) dan token setup pada tunnel yang benar. Untuk mendapatkan keduanya, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Sediakan ruang untuk CA jika diperlukan">
    Jika Pemilik menemukan dua CA lain yang tidak dicabut di bawah **Sertifikat**, [cabut sertifikat yang tidak digunakan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate) pada tunnel tersebut.
  </Step>

  <Step title="Dapatkan token setup">
    Minta token setup kepada Pemilik.
  </Step>

  <Step title="Di Helm, simpan token setup">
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
  </Step>
</Steps>

## Deploy nilai yang benar

Ikuti hanya langkah-langkah untuk sertifikat server Anda, lalu [uji tunnel dengan panggilan alat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call).

### Dengan sertifikat server Anda sendiri

Setup tidak berjalan dengan opsi ini. Instalasi yang dibuat dengan `kubectl apply` selalu menggunakan opsi ini. Untuk men-deploy nilai yang benar, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Periksa domain dalam sertifikat">
    [Periksa sertifikat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#check-a-server-certificate) terhadap domain yang benar.

    Di Docker Compose, cetak juga nama-nama setiap host dengan `sudo openssl x509 -in data/tls.crt -noout -ext subjectAltName`, dan bandingkan dengan domain tersebut.
  </Step>

  <Step title="Perbarui sertifikat jika pemeriksaan gagal">
    Jika pemeriksaan gagal, [perbarui sertifikat server Anda](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate) untuk domain tersebut.
  </Step>

  <Step title="Koreksi host tambahan jika ada">
    Di Docker Compose, koreksi `.env` pada setiap host tambahan yang memiliki nilai salah, karena host tersebut masih menerima panggilan dan menggagalkannya. Untuk ID baru, [simpan juga token koneksi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#store-a-connect-token) di sana.
  </Step>

  <Step title="Terapkan perubahan">
    [Terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change) di klaster atau, di Docker Compose, pada setiap host yang `.env` atau tokennya berubah, satu per satu.
  </Step>
</Steps>

### Dengan sertifikat server yang diterbitkan setup

Hapus domain yang tersimpan dan jalankan setup, meskipun hanya ID yang salah. Setup tidak memerlukan token setup yang valid kecuali Anda mendapatkannya untuk tunnel yang benar. Jika setup gagal, [koreksi error setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-errors) dan ulangi perintah atau sinkronisasi.

<Tabs>
  <Tab title="Helm">
    <Warning>
      Setelah Anda menghapus domain yang tersimpan, pod baru tidak dapat dimulai sampai setup berhasil.
    </Warning>

    Untuk menghapus domain yang tersimpan dan menjalankan setup, lakukan langkah-langkah ini secara berurutan:

    <Steps>
      <Step title="Siapkan perintah">
        Kecuali Anda menggunakan Argo CD, siapkan perintah ini tanpa menjalankannya. Gunakan [versi chart dan digest](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#helm-upgrade-options) yang telah Anda catat, dan tambahkan `--set setup.force=true` setelah `-f values.yaml`.

        ```bash
        helm upgrade mcp-tunnel \
          oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
          -n mcp-tunnel \
          -f values.yaml &&
          kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel &&
          kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway
        ```
      </Step>

      <Step title="Hapus domain yang tersimpan">
        ```bash
        kubectl -n mcp-tunnel patch secret mcp-tunnel -p '{"data":{"tunnel-domain":null}}'
        ```
      </Step>

      <Step title="Segera jalankan setup">
        Segera jalankan perintah yang telah disiapkan. Dengan Argo CD, mulai sinkronisasi penuh tanpa `setup.force` sebagai gantinya.
      </Step>

      <Step title="Tunggu rollout">
        Setelah setup berhasil, tunggu hingga rollout yang sedang berjalan, jika ada, selesai dan `kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway` tidak mencantumkan pod `Terminating`.
      </Step>

      <Step title="Mulai ulang pod">
        Jalankan `kubectl -n mcp-tunnel rollout restart deployment/mcp-tunnel`, karena upgrade tidak selalu mengganti pod.
      </Step>
    </Steps>
  </Tab>

  <Tab title="Docker Compose">
    Jika hanya host tambahan yang memiliki nilai salah, lewati langkah-langkah ini. Pada host tersebut, koreksi `.env` dan, untuk ID baru, [simpan token koneksi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#store-a-connect-token). Kemudian, [salin sertifikat host pertama](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate) hanya ke host tersebut, yang akan menerapkan perubahan.

    Dalam kasus lain, untuk menghapus domain yang tersimpan dan menjalankan setup, lakukan langkah-langkah ini secara berurutan:

    <Steps>
      <Step title="Hapus domain yang tersimpan">
        Pada host pertama, hapus domain yang tersimpan.

        ```bash
        sudo rm data/tunnel-domain
        ```
      </Step>

      <Step title="Segera jalankan setup">
        Segera jalankan setup. Tanpa token setup untuk tunnel yang benar, jalankan hanya `docker compose run --rm -T setup`. Jika Anda memiliki token tersebut, gunakan perintah berikut.

        Di direktori deployment, jalankan komponen setup, yang menulis CA-nya dan sertifikat server proxy ke `data/` serta mempertahankan CA yang ditemukannya di sana. Tempelkan token setup saat diminta.

        ```bash
        (
          printf 'Setup token: '; read -rs API_TOKEN; echo
          export API_TOKEN
          docker compose run --rm -T -e API_TOKEN setup </dev/null
        )
        ```

        Log diakhiri dengan `init completed successfully`.
      </Step>

      <Step title="Mutakhirkan host pertama">
        [Terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change).
      </Step>

      <Step title="Koreksi setiap host tambahan">
        Pada setiap host yang Anda tambahkan dari host ini, koreksi `.env` dan, untuk ID baru, [simpan token koneksi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#store-a-connect-token).
      </Step>

      <Step title="Salin sertifikat baru">
        [Salin sertifikat baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate) ke host-host tersebut, yang akan menerapkan perubahan.
      </Step>
    </Steps>
  </Tab>
</Tabs>

Jika Pemilik menemukan [sidik jari CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint) instalasi ini dicabut di bawah **Sertifikat** pada tunnel yang benar, [ganti CA yang dibuat setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-the-ca-that-setup-created) sekarang. Catat sidik jari lama, dan gunakan pada langkah 2 dan 3 dari [Cabut kredensial yang tidak digunakan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#revoke-the-unused-credentials).

## Cabut kredensial yang tidak digunakan

Selalu lakukan langkah 1. Lewati langkah 2 dan 3 kecuali ada tunnel lain (tunnel yang salah) yang terlibat: instalasi ini atau host tambahan menggunakan ID atau token tunnel tersebut, setup dijalankan untuk tunnel tersebut, atau tunnel tersebut mencantumkan CA.

<Warning>
  Saat CA dicabut, permintaan langsung gagal pada instalasi mana pun yang masih menggunakannya, hingga Pemilik menambahkannya kembali atau Anda menggantinya.
</Warning>

Cabut CA hanya pada tunnel yang salah, dan pertahankan setiap token atau CA yang masih digunakan oleh salah satu instalasinya.

<Steps>
  <Step title="Cabut token setup yang Anda dapatkan">
    Minta Pemilik mencabut setiap token setup yang Anda dapatkan untuk tunnel yang benar (di bawah **Setup tokens** (Token setup)), kecuali token tersebut sudah dicabut. Di Helm, hapus Secret `tunnel-setup` jika ada.
  </Step>

  <Step title="Bandingkan sidik jari CA">
    Cetak sidik jari CA dari instalasi ini dan dari instalasi-instalasi milik tunnel yang salah, termasuk yang dihentikan, dengan menggunakan nama instalasi masing-masing dalam perintah. Pertahankan CA instalasi ini pada tunnel yang salah jika instalasi lain di sana mencetak sidik jari yang sama.
  </Step>

  <Step title="Cabut kredensial pada tunnel yang salah">
    Di halaman tunnel yang salah, minta Pemilik mencabut token yang digunakan di sana oleh instalasi ini dan host tambahannya serta, kecuali Anda mempertahankannya, CA dengan sidik jari instalasi ini.
  </Step>

  <Step title="Hapus Secret lama jika Anda menggantinya">
    Jika Anda menyimpan token koneksi baru di Helm, hapus Secret lama yang telah Anda catat. Pertahankan Secret `mcp-tunnel`.
  </Step>

  <Step title="Pulihkan pengaturan Argo CD Anda">
    Dengan Argo CD, pulihkan `setup.skip` dan sinkronisasi otomatis.
  </Step>
</Steps>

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
</CardGroup>
