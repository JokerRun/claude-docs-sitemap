---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 734ee739598390cb64848f9c39436fc1092bc034357fdf06972f0ffb5cab6294
---

---
title: Migrasi tunnel MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration
description: Upgrade tunnel ke rilis baru, atau pindah dari tunnel pratinjau riset di claude.ai.
---

Langkah-langkah untuk memindahkan tunnel ke rilis saat ini bergantung pada apa yang dijalankannya sekarang, dan langkah yang salah dapat memutus tunnel tersebut.

## Siapa yang perlu bermigrasi

Lakukan migrasi jika tunnel tidak menjalankan salah satu [rilis yang didukung](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/releases#supported-releases) atau memerlukan rilis yang lebih baru. Halaman tunnel di [**Pengaturan organisasi > Tunnels**](https://claude.ai/admin-settings/tunnels) menunjukkan titik awal Anda.

| Halaman tunnel menampilkan | Titik awal | Yang perlu dilakukan |
| ----- | ----- | ----- |
| Bagian **Connect tokens** (Token koneksi), tanpa lencana **Beta**, dan tanpa **Beta token** (Token beta) | Rilis 3.0.0 atau yang lebih baru | [Upgrade ke rilis baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrade-to-a-new-release) |
| Tanpa bagian **Connect tokens** dan tanpa banner | Pratinjau riset, di organisasi tanpa akses | Mintalah [akses ke tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#get-access) kepada tim akun Anda, lalu periksa halaman tunnel lagi |
| Banner “This is a beta tunnel” (Ini adalah tunnel beta) | Chart Helm 2 (atau yang lebih lama) atau file Docker Compose pratinjau riset | [Ganti tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#replace-a-research-preview-tunnel) |
| “Use connect tokens for this tunnel” (Gunakan token koneksi untuk tunnel ini) atau **Beta token** | Rilis chart `3.0.0-alpha` | [Upgrade rilis alfa](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrade-an-alpha-release) |
| Sama | Rilis 3.0.0 atau yang lebih baru, di-upgrade dari alfa | [Upgrade ke rilis baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrade-to-a-new-release) |

Untuk tiga baris terakhir, pilih berdasarkan banner atau token, bukan lencana, dan baca terlebih dahulu [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview).

## Upgrade ke rilis baru

Untuk melakukan upgrade, lakukan langkah-langkah ini untuk setiap instalasi [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works), dan jangan ubah file apa pun sampai rilis lolos verifikasi.

Jika Anda sudah memiliki tunnel pratinjau riset di claude.ai, baca terlebih dahulu [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview). Halaman untuk tunnel tersebut menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi).

Kecuali jika suatu langkah menyatakan lain, aturan berikut berlaku:

* **Helm:** Perintah menggunakan `values.yaml` dan nama `mcp-tunnel`.
* **Docker Compose:** Perintah dijalankan di direktori deployment instalasi.
* **Instalasi dengan [nama instalasi lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name):** Gunakan nama tersebut sebagai pengganti `mcp-tunnel` di setiap langkah dan perintahnya, termasuk di halaman yang ditautkan.
* **Argo CD atau `kubectl apply` (termasuk Kustomize):** Ikuti petunjuk Helm jika alat Anda tidak memiliki petunjuknya sendiri.

<Steps>
  <Step title="Verifikasi rilis">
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

  <Step title="Build ulang image yang Anda build">
    Jika Anda menambahkan CA forward proxy ke image, [build ulang image tersebut](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#keep-your-images-current) pada rilis baru dan sematkan digest yang baru.
  </Step>

  <Step title="Siapkan rilis baru">
    <Tabs>
      <Tab title="Helm">
        <Warning>
          Jangan deploy chart 3 di atas instalasi chart 2 pratinjau riset. Dengan Argo CD atau output `helm template` yang diterapkan, tidak ada yang mencegahnya menggantikan instalasi tersebut, jadi periksa instalasi yang Anda sebutkan terhadap [Versi sebelumnya](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#earlier-versions).
        </Warning>

        Di direktori yang berisi `values.yaml`, render chart ke `rendered.yaml` dengan versi chart dan digest yang telah Anda verifikasi.

        ```bash
        helm template mcp-tunnel \
          oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
          -n mcp-tunnel \
          -f values.yaml > rendered.yaml
        ```

        Lanjutkan hanya jika setiap `image` di `rendered.yaml` memiliki digest yang Anda verifikasi atau build untuk rilis ini.
      </Tab>

      <Tab title="Docker Compose">
        Gunakan hanya digest yang Anda verifikasi atau build, karena pembaruan harian juga menjalankan image di `PROXY_IMAGE`. Untuk `PROXY_IMAGE` dan `TUNNEL_CLIENT_IMAGE` di `.env`, temukan kasus setiap image:

        * **Image yang Anda sematkan pada langkah sebelumnya:** Pertahankan.
        * **Image lainnya:** Atur digest yang baru.
      </Tab>
    </Tabs>
  </Step>

  <Step title="Terapkan perubahan">
    Di Kubernetes, gunakan dan catat versi dan digest chart dari rilis baru, yang diperlukan untuk perubahan selanjutnya.

    Agar satu host Docker Compose tetap melayani, [terapkan perubahan tanpa jeda](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change-with-no-gap). Dalam kasus lain, [terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change).
  </Step>

  <Step title="Uji tunnel">
    [Uji tunnel dengan panggilan alat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call).
  </Step>
</Steps>

## Upgrade dari pratinjau riset

Tunnel pratinjau riset di claude.ai tetap berfungsi. Sebelum Anda mengikuti barisnya di [Siapa yang perlu bermigrasi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#who-needs-to-migrate), periksa poin-poin berikut:

<Steps>
  <Step title="Periksa akses Anda">
    Jika organisasi Anda memiliki akses, halaman tunnel menampilkan lencana **Beta** atau **Beta token**. Jika Anda tidak melihat satu pun dari keduanya, mintalah [akses ke tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#get-access) kepada tim akun Anthropic Anda. Akses pratinjau riset tidak terbawa.
  </Step>

  <Step title="Periksa apakah ada kunci Tunnels API">
    Jika Anda melakukan instalasi dengan kunci ini, minta Pemilik (Pemilik atau Pemilik utama) untuk mencabutnya sebelum Anda mulai dan setelah setiap penggunaan kunci semacam itu selanjutnya. Pemilik mengklik **Manage keys** (Kelola kunci) di bawah **Tunnels API** di **Pengaturan organisasi > Tunnels**.

    Helm mencatat kunci tersebut di Secret riwayat rilis Helm, sehingga kunci tetap dapat dipulihkan dari klaster sampai dicabut.
  </Step>

  <Step title="Periksa daftar izin IP">
    [Daftar izin IP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#ip-allowlist) organisasi Anda berlaku untuk token koneksi, sehingga instalasi yang menggunakan token koneksi memerlukan entri. Daftar izin ini tidak membatasi di mana token tunnel pratinjau riset berfungsi.
  </Step>

  <Step title="Periksa apakah ada Beta token">
    Pada rilis 3.0.0 atau yang lebih baru, jangan merotasinya untuk upgrade, karena hal itu memutus klien tunnel yang menggunakannya.
  </Step>
</Steps>

### Ganti tunnel yang bertanda “This is a beta tunnel”

Anda tidak dapat meng-upgrade tunnel ini di tempat, jadi gantilah tunnel tersebut, dan [jaga agar tunnel lama tetap berfungsi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#until-you-replace-the-tunnel) sampai saat itu. Jangan pernah mengubah chart instalasi lama, karena dengan Argo CD atau `helm template` tidak ada yang mencegah chart 3 menggantikannya.

<Steps>
  <Step title="Siapkan tunnel baru">
    Khusus untuk instalasi baru, gunakan [nama `mcp-tunnel-3`](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name) sebagai pengganti `mcp-tunnel` di setiap langkah dan perintah, dan simpan file-filenya di direktorinya sendiri. Di samping instalasi lama, ikuti [penyiapan dengan Helm](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup) atau [penyiapan dengan Docker Compose](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose) sampai dengan pengujian menggunakan panggilan alat.
  </Step>

  <Step title="Tambahkan konektor baru">
    Domain baru memberi setiap konektor URL baru, sehingga langkah ini dan dua langkah berikutnya memindahkan anggota ke konektor baru. Minta Pemilik untuk [menambahkan setiap konektor](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/add-a-server#add-the-connector) yang tidak Anda tambahkan selama penyiapan. Pertahankan konektor lama sampai langkah 4.
  </Step>

  <Step title="Pindahkan anggota ke konektor baru">
    Minta anggota untuk terhubung kembali.
  </Step>

  <Step title="Hapus konektor lama">
    Tunggu sampai anggota terhubung, lalu minta agar konektor lama dihapus. Di [**Pengaturan organisasi > Konektor**](https://claude.ai/admin-settings/connectors), Pemilik menghapus setiap konektor kustom yang mengarah ke domain lama.
  </Step>

  <Step title="Hentikan instalasi lama">
    <Warning>
      Perintah penghapusan yang menyebutkan `mcp-tunnel-3` atau dijalankan di direktori instalasi baru akan berdampak pada instalasi baru tersebut.
    </Warning>

    Lakukan ini untuk setiap instalasi tunnel lama, dan gunakan nama instalasi itu sendiri (`mcp-tunnel` secara default).

    <Tabs>
      <Tab title="Helm">
        Di Argo CD, nonaktifkan sinkronisasi otomatis terlebih dahulu. Di Argo CD atau `kubectl apply`, hilangkan `helm uninstall` dan `&&` sebelumnya.

        ```bash
        kubectl -n mcp-tunnel scale deployment/mcp-tunnel --replicas=0
        kubectl -n mcp-tunnel wait --for=delete pod --timeout=330s \
          -l app.kubernetes.io/instance=mcp-tunnel,app.kubernetes.io/component=gateway &&
          helm uninstall mcp-tunnel -n mcp-tunnel
        ```

        Jika waktu tunggu habis, periksa `kubectl -n mcp-tunnel get pods` untuk menemukan pod yang macet sebelum Anda menjalankan perintah tersebut lagi.

        Tanpa `helm uninstall`, selesaikan penghapusan setelah pod hilang:

        * **Argo CD:** Hapus Application instalasi ini.
        * **`kubectl apply`:** Hapus resource dalam manifest instalasi ini dari klaster.
      </Tab>

      <Tab title="Docker Compose">
        Di direktori instalasi lama, jalankan `docker compose down`. Kemudian, hapus job pembaruannya dari jadwal host.
      </Tab>
    </Tabs>
  </Step>

  <Step title="Arsipkan tunnel lama">
    <Warning>
      Pengarsipan bersifat permanen.
    </Warning>

    Minta Pemilik untuk membuka tunnel dengan domain lama dan memilih **Arsipkan** di menu tiga titiknya. Tunnel ini tidak memiliki token koneksi atau token setup yang perlu dicabut terlebih dahulu.
  </Step>

  <Step title="Hapus kredensial lama">
    Untuk setiap instalasi tunnel lama, hapus kredensial dengan perintah yang tidak menyebutkan `mcp-tunnel-3`:

    * **Helm:** Hapus Secret instalasi lama, yang secara default adalah `mcp-tunnel` di namespace `mcp-tunnel`.
    * **Docker Compose:** Hapus direktori `data/` instalasi lama berdasarkan path lengkapnya.
  </Step>
</Steps>

#### Sampai Anda mengganti tunnel

Sertifikat server tunnel lama kedaluwarsa setelah 90 hari, jadi periksa bahwa [pembaruan di Helm](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/deploy-helm#certificate-renewal) atau [pembaruan di Docker Compose](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/deploy-compose#certificate-renewal) berjalan. Jika token atau kunci bocor, [lakukan respons untuk tunnel pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#if-you-have-a-research-preview-tunnel).

### Upgrade rilis alfa

Rilis `3.0.0-alpha` menggunakan nilai dan nama image yang berbeda, jadi hubungi tim akun Anthropic Anda untuk mendapatkan langkah-langkahnya sebelum Anda membuat token atau melakukan upgrade. Tunnel tetap mempertahankan ID, domain, dan konektornya, tetapi upgrade dapat memutus panggilan yang panjang.

## Versi sebelumnya

Chart 2 pratinjau riset bernama `mcp-tunnel`, image proxy-nya adalah `mcp-proxy`, dan tidak memiliki image klien tunnel.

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
