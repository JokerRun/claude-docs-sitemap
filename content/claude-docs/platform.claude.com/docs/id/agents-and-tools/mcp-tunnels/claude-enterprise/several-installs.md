---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 9f1bcae67b5d2e8c1a4f60486e731d68d18890d9da9e3e12820abc01adfeecb5
---

---
title: Tunnel MCP di beberapa klaster atau host di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs
description: Layani satu tunnel dari lebih dari satu klaster atau host, dan tambahkan atau hapus instalasi.
---

Satu tunnel dapat berjalan di beberapa klaster atau host, masing-masing dengan instalasi [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works) sendiri.

## Kapan menggunakan beberapa klaster atau host

Gunakan beberapa klaster atau host ketika Anda:

* Ingin tunnel tetap melayani ketika satu klaster atau host berhenti
* Perlu memindahkan tunnel dengan menambahkan instalasi lalu menghapus yang lama

Jika Anda sudah memiliki tunnel pratinjau riset di claude.ai, baca terlebih dahulu [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview). Halaman untuk tunnel tersebut menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi).

## Cara kerja beberapa instalasi

Dengan dua instalasi, permintaan dapat tiba di salah satunya, karena klien tunnel mana pun yang terhubung dapat menerimanya. Setiap instalasi memerlukan rute yang sama, dan setiap server MCP harus menerima permintaan untuk sesi yang dimulai melalui instalasi lain.

Di Docker Compose, host pertama adalah host yang Anda siapkan pertama kali. Host tersebut menjalankan komponen setup, kecuali Anda menggunakan sertifikat server Anda sendiri. Host tambahan menggunakan sertifikat server dan otoritas sertifikat (CA) milik host pertama.

## Tambahkan klaster

Baca [praktik terbaik untuk beberapa instalasi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#best-practices), lalu deploy chart Helm:

<Steps>
  <Step title="Penuhi prasyarat">
    Penuhi [prasyarat Helm](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup#prerequisites), termasuk entri daftar izin IP dan koneksi keluar untuk klaster baru.
  </Step>

  <Step title="Pilih jumlah replika">
    Pilih `gateway.replicaCount` (2 secara default) untuk setiap klaster sehingga total semua instalasi paling banyak tiga klien tunnel, satu untuk setiap pod atau host. [Terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change) di setiap klaster yang sudah ada yang jumlahnya berubah.
  </Step>

  <Step title="Ikuti penyiapan dengan Helm">
    Di direktori baru, ikuti [penyiapan dengan Helm](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup) dari awal hingga akhir dengan jumlah dari langkah 2. Halaman tersebut menandai setiap langkah yang berbeda untuk instalasi lain dari tunnel yang sudah ada.
  </Step>
</Steps>

## Tambahkan host

Host Docker Compose tambahan menjalankan satu klien tunnel. Jalankan paling banyak tiga secara total di seluruh instalasi, sebagaimana dijelaskan dalam [batas tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits). Penuhi [prasyarat Docker Compose](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#prerequisites), termasuk entri daftar izin IP dan koneksi keluar untuk host tersebut.

Kemudian, untuk menambahkan host, lakukan langkah-langkah ini di host tersebut, dan jangan menjalankan setup atau menjadwalkan pembaruan di sana:

<Steps>
  <Step title="Siapkan direktori deployment">
    Ambil nilai `.env` dari file host pertama.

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
  </Step>

  <Step title="Salin file host pertama">
    Salin `docker-compose.yaml`, `config/`, `data/tls.crt`, dan `data/tls.key` dari host pertama.
  </Step>

  <Step title="Lindungi file TLS">
    Atur pemilik kedua file TLS ke `65532` dan modenya ke `0600`. Hapus setiap salinan transfer yang ada.
  </Step>

  <Step title="Simpan token koneksi">
    Minta Pemilik (Pemilik atau Pemilik utama) untuk membuat token koneksi yang diberi nama sesuai host ini.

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
  </Step>

  <Step title="Mulai stack">
    Jalankan `docker compose up -d` dan [periksa koneksi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#check-the-connection).

    [Uji tunnel dengan panggilan alat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call) hingga log `mcp-proxy` host ini menampilkan `request completed` dengan status `200` atau `202`.
  </Step>
</Steps>

Mulai sekarang, [salin setiap sertifikat baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate) ke host ini.

## Salin sertifikat baru ke host tambahan

Jika setup yang menerbitkan sertifikat server, hanya host pertama yang memperbaruinya (sekitar setiap 60 hari). Permintaan gagal ketika salinan kedaluwarsa, jadi buat peringatan untuk [tanggal kedaluwarsa sertifikat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#renew-the-server-certificate) di setiap host. Setelah setiap pembaruan atau CA baru, mutakhirkan satu host tambahan dalam satu waktu:

<Steps>
  <Step title="Salin file TLS">
    Salin `data/tls.crt` dan `data/tls.key` dari host pertama.
  </Step>

  <Step title="Lindungi file TLS">
    Atur pemilik kedua file TLS ke `65532` dan modenya ke `0600`. Hapus setiap salinan transfer yang ada.
  </Step>

  <Step title="Muat file baru">
    [Buat ulang kedua container](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change), karena proxy yang sedang berjalan tidak melihat file yang diganti oleh `mv` atau `install`.
  </Step>
</Steps>

Jika Anda yang menerbitkan sertifikat, [perbarui sertifikat server Anda](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate) di setiap host.

## Hapus satu klaster atau host

Untuk instalasi terakhir, [hapus tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/remove-a-tunnel) sebagai gantinya. Jika bukan instalasi terakhir, ikuti langkah-langkah ini untuk menghapus satu instalasi, dan biarkan tunnel beserta konektornya tetap ada.

Kecuali jika suatu langkah menyatakan lain, aturan berikut berlaku:

* **Helm:** Perintah menggunakan `values.yaml` dan nama `mcp-tunnel`.
* **Docker Compose:** Perintah dijalankan di direktori deployment instalasi.
* **Instalasi dengan [nama instalasi lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name):** Gunakan nama tersebut sebagai pengganti `mcp-tunnel` di setiap langkah dan perintahnya, termasuk di halaman yang ditautkan.
* **Argo CD atau `kubectl apply` (termasuk Kustomize):** Ikuti petunjuk Helm jika alat Anda tidak memiliki petunjuknya sendiri.

<Steps>
  <Step title="Cari tahu instalasi mana yang berbagi CA">
    [Cetak sidik jari CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint) dari setiap instalasi tunnel, termasuk yang dihentikan dan yang berbagi klaster atau host. Gunakan nama instalasi dan konteks klaster masing-masing instalasi di Helm atau direktori deployment masing-masing di Docker Compose. Host tambahan menggunakan CA dari host pertamanya.

    Catat sidik jari setiap instalasi. Dua kasus berikut berbeda:

    * **Host tambahan:** Catat setiap sidik jari host pertama yang sertifikatnya digunakan oleh host tersebut.
    * **Instalasi yang sedang dalam proses penggantian CA:** Gunakan sidik jari CA lama dari catatan Anda dan sidik jari baru yang dicetak oleh perintah, jika ada.

    Catat juga CA yang masih disajikan setelah kembali ke CA lama atau oleh instalasi yang tidak mencetak apa pun. **Tambahkan CA lama yang masih disajikan ke daftar** di [Cabut sertifikat yang tidak digunakan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate) menjelaskan kedua kasus tersebut.
  </Step>

  <Step title="Pindahkan CA jika host tambahan tetap ada">
    Lewati langkah ini kecuali Anda menghapus host pertama dan mempertahankan host tambahan yang menggunakan sertifikatnya.

    Untuk menjadikan host tambahan sebagai host pertama, salin semua isi `data/` kecuali `connect-token` ke host tersebut dari host pertama, dengan pemilik file dan mode yang sama. Hapus setiap salinan transfer yang ada, tetapi pertahankan [cadangan `data/`](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#protect-the-data-directory) Anda.

    Kemudian, pindahkan [pembaruan harian](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#schedule-certificate-renewal) ke host tersebut. Terakhir, [buat ulang kedua container](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change) di sana.
  </Step>

  <Step title="Uji instalasi yang tersisa">
    Lewati pengujian ini hanya jika panggilan sudah gagal di setiap instalasi. Ulangi pengujian hingga log `mcp-proxy` dari instalasi yang tersisa menampilkan `request completed` dengan status `200` atau `202`. Jalankan perintah dengan konteks klaster, nama, dan direktori milik instalasi tersebut.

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
  </Step>

  <Step title="Hentikan instalasi yang akan dihapus">
    Gunakan konteks klaster, nama, dan direktori milik instalasi itu sendiri.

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
        Hentikan klien tunnel dan hapus container.

        ```bash
        docker compose stop tunnel-client && docker compose down
        ```

        Hapus [pembaruan harian](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#schedule-certificate-renewal) untuk instalasi ini dari jadwal host, jika ada.

        Jika `docker compose ls -a` menampilkan project lain dari direktori ini, ulangi perintah penghentian untuk masing-masing project dengan `-p <name>` setelah kedua penggunaan `docker compose`.
      </Tab>
    </Tabs>
  </Step>

  <Step title="Cabut tokennya">
    Jika instalasi lain berbagi token koneksi, pertahankan token tersebut hingga Anda menggantinya setelah langkah terakhir.

    Minta Pemilik menemukan token-token ini berdasarkan nama di halaman tunnel dan mencabutnya: token koneksi milik instalasi ini sendiri dan setiap token setup yang didapatkannya, jika ada.
  </Step>

  <Step title="Cabut CA-nya jika tidak ada yang lain yang menggunakannya">
    <Warning>
      Saat CA dicabut, permintaan langsung gagal pada instalasi mana pun yang masih menggunakannya, hingga Pemilik menambahkannya kembali atau Anda menggantinya.
    </Warning>

    Biarkan setiap CA yang sidik jarinya Anda catat untuk instalasi yang tersisa atau host tambahan. Biarkan juga setiap CA baru yang masih menjadi tujuan peralihan salah satunya. Berikan kepada Pemilik sidik jari lain dari instalasi ini untuk dicocokkan dan dicabut di bawah **Sertifikat**.
  </Step>

  <Step title="Hapus kredensialnya">
    Kerjakan hanya pada instalasi yang akan dihapus. Jika Anda memindahkan CA, periksa bahwa CA tersebut sudah ada di host pertama yang baru sebelum Anda menghapus `data/`.

    Hapus kredensial agar instalasi baru tidak menggunakan CA tersebut lagi. Gunakan konteks klaster, nama, dan direktori milik instalasi itu sendiri.

    <Tabs>
      <Tab title="Helm">
        Dengan `kubectl -n mcp-tunnel get secrets`, temukan Secret `mcp-tunnel` dan setiap Secret yang Anda buat untuk token, CA, atau sertifikat.

        | Secret | Isinya |
        | ----- | ----- |
        | `mcp-tunnel` | CA dan sertifikat server, disimpan oleh setup |
        | `tunnel-connect` | Token koneksi |
        | `tunnel-setup` | Token setup |
        | `tunnel-ca` | CA Anda sendiri |
        | `tunnel-tls` | Sertifikat server Anda sendiri |

        Ubah perintah `delete secret` agar menyebutkan setiap Secret yang Anda temukan. Nama berubah saat Anda mengganti token koneksi atau CA Anda sendiri.

        ```bash
        kubectl -n mcp-tunnel delete secret mcp-tunnel tunnel-connect
        kubectl -n mcp-tunnel get pods,secrets
        ```

        Periksa bahwa daftar tidak menampilkan apa pun dari instalasi ini, kecuali pod pembaruan yang tetap ada di Argo CD. Jika Job setup yang gagal atau pod-nya masih ada, hapus Job tersebut beserta objeknya.

        ```bash
        kubectl delete job,sa,role,rolebinding,netpol -n mcp-tunnel \
          --field-selector metadata.name=mcp-tunnel-setup
        ```

        Dengan Argo CD, jika sebuah objek tetap ada, hapus finalizer `argocd.argoproj.io/hook-finalizer` miliknya, misalnya dengan `kubectl edit`.
      </Tab>

      <Tab title="Docker Compose">
        Hapus `data/` dengan path lengkapnya untuk melindungi direktori lain yang memiliki nama tersebut.

        ```bash
        sudo rm -r /path/to/mcp-tunnel/data
        ```
      </Tab>
    </Tabs>

    Saat tidak ada instalasi yang menggunakan CA tersebut, hapus setiap cadangan kredensial ini.
  </Step>
</Steps>

Jika instalasi lain berbagi token koneksi, selesaikan dengan [mengganti token koneksi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token) di sana.

## Praktik terbaik

* **Token koneksi:** Beri setiap instalasi tokennya sendiri, sehingga mencabut satu token membuat instalasi lain tetap terhubung.
* **CA:** Setiap instalasi dengan token setup menambahkan CA, dan satu tunnel menampung paling banyak dua. Untuk menyisakan ruang bagi penggantian CA, bagikan [CA Anda sendiri](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificates#choose-who-creates-the-certificates) antarklaster.

## Referensi

<CardGroup cols={2}>
  <Card title="Konfigurasi" icon="settings" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    Pengaturan proxy dan nilai chart.
  </Card>

  <Card title="Batas dan kredensial" icon="list" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits">
    Masa berlaku kredensial dan batas maksimum.
  </Card>
</CardGroup>
