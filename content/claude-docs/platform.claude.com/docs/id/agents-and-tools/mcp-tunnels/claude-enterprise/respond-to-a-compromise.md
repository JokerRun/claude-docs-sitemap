---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 5d1640ccdd3875bd42343c30c33083a7e56693bf9a3f1544901e642c9d9f1807
---

---
title: Merespons tunnel MCP yang disusupi di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise
description: Arsipkan dan ganti tunnel yang disusupi, atau periksa setiap tunnel setelah akun Pemilik disusupi.
---

Penyusup yang memiliki token koneksi dan kunci privat sertifikat dari [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works) Anda dapat menjalankan proxy yang dipercayai Anthropic dan membaca permintaan Anda.

Respons terhadap penyusupan akan menghentikan tunnel dan menggantinya.

## Kapan merespons penyusupan

Lakukan respons terhadap penyusupan jika Anda:

* Mungkin telah mengekspos baik [token koneksi maupun token setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials)
* Mungkin telah mengekspos kunci privat otoritas sertifikat (CA) atau sertifikat server Anda, atau Secret `mcp-tunnel` atau direktori `data/` yang dapat menyimpannya
* Mencurigai adanya penyusup di klaster atau host yang menjalankan stack, atau di akun atau sesi Pemilik
* Telah memeriksa sidik jari CA setiap instalasi, dan tidak ada yang dapat menjelaskan suatu CA atau token pada tunnel
* Gagal dua kali mencabut token yang bocor

Jika Anda mencurigai adanya penyusup di klaster atau host, lakukan respons untuk setiap tunnel yang memiliki instalasi di sana.

Jika halaman tunnel menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi), terlebih dahulu [lakukan respons untuk tunnel pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#if-you-have-a-research-preview-tunnel). Lewati langkah ini jika langkah-langkah tersebut yang mengarahkan Anda ke sini. Jika tidak ada kasus dalam daftar di atas yang berlaku, [lakukan respons terhadap token yang bocor](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#respond-to-a-leaked-token) sebagai gantinya.

Jika salah satu kasus dalam daftar tersebut berlaku, dua orang memulai respons bersama-sama:

* **Seorang Pemilik (Pemilik atau Pemilik utama)** memulai dari [Arsipkan tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#archive-the-tunnel) dan melakukan langkah-langkah yang menyebutkan Pemilik.
* **Teknisi yang menjalankan stack** memulai dari [Simpan log](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#save-the-logs), melakukan langkah-langkah lainnya, dan menjalankan perintah di setiap klaster dan host. Setelah **Simpan log**, lanjutkan hanya untuk tunnel yang telah diarsipkan, kecuali untuk pemeriksaan setiap tunnel.

Jika organisasi Anda tidak memiliki [akses ke tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#get-access), halaman tunnel menampilkan **Tunnel token** (Token tunnel) alih-alih banner atau **Beta token** (Token beta). Pilih langkah Anda berdasarkan apa yang dapat Anda lakukan dengan token tersebut:

* **Anda dapat menampilkan nilainya:** Ikuti langkah-langkah untuk “This is a beta tunnel” (Ini adalah tunnel beta).
* **Anda hanya dapat merotasinya:** Ikuti langkah-langkah untuk **Beta token**.

## Arsipkan tunnel (Pemilik)

<Warning>
  Pengarsipan bersifat permanen, dan Anda menambahkan konektor Anda lagi setelahnya dengan URL baru.
</Warning>

Jika hanya akun Pemilik yang mungkin disusupi, [periksa setiap tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#if-an-owners-account-could-be-compromised) terlebih dahulu, dan arsipkan hanya tunnel yang memiliki sertifikat atau token yang tidak dikenal. Jika tidak ada tunnel yang memilikinya, berhenti di sini dan beri tahu teknisi. Lakukan langkah-langkah berikutnya hanya untuk tunnel yang telah diarsipkan.

Kecuali tunnel sudah diarsipkan, buka [**Pengaturan organisasi > Tunnels**](https://claude.ai/admin-settings/tunnels) dan pilih **Arsipkan** di menu tiga titik tunnel tersebut, yang akan menutup koneksinya. Kemudian, beri tahu teknisi.

Jika salah satu kasus berikut berlaku, [periksa setiap tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#if-an-owners-account-could-be-compromised) sebelum Anda melanjutkan:

* Akun Pemilik juga mungkin disusupi. Amankan akun tersebut terlebih dahulu.
* Klaster atau host mungkin terekspos, dan halaman tunnel menampilkan “Use connect tokens for this tunnel” (Gunakan token koneksi untuk tunnel ini) atau **Beta token**. Jika Anda harus memeriksa tunnel pada rilis sebelum 3.0.0, mintalah pemeriksaan tersebut kepada tim akun Anthropic Anda, dan jangan mencabut sertifikat apa pun sampai saat itu.

## Cabut token tunnel (Pemilik)

Lewati langkah ini untuk tunnel yang banner-nya menampilkan “This is a beta tunnel” (Ini adalah tunnel beta).

Pengarsipan tidak mencabut token. Di halaman **Tunnels** (Tunnel), atur **Status** ke **Semua** dan buka tunnel yang diarsipkan. Cabut setiap token di bawah **Setup tokens** (Token setup) dan **Connect tokens**. Jika pencabutan gagal, beri tahu teknisi.

## Simpan log

Simpan log ke `~/tunnel-logs.txt`. Gunakan nama file lain untuk setiap instalasi atau project berikutnya. Habiskan paling lama 1 menit.

Kecuali jika suatu langkah menyatakan lain, aturan berikut berlaku:

* **Helm:** Perintah menggunakan `values.yaml` dan nama `mcp-tunnel`.
* **Docker Compose:** Perintah dijalankan di direktori deployment instalasi.
* **Instalasi dengan [nama instalasi lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name):** Gunakan nama tersebut sebagai pengganti `mcp-tunnel` di setiap langkah dan perintahnya, termasuk di halaman yang ditautkan.
* **Argo CD atau `kubectl apply` (termasuk Kustomize):** Ikuti petunjuk Helm jika alat Anda tidak memiliki petunjuknya sendiri.

<Tabs>
  <Tab title="Helm">
    ```bash
    for p in false true; do
      (umask 077; kubectl logs -n mcp-tunnel -l app.kubernetes.io/instance=mcp-tunnel --previous=$p \
        --all-containers --prefix --timestamps --tail=-1 --ignore-errors --request-timeout=20s >> ~/tunnel-logs.txt)
    done
    ```
  </Tab>

  <Tab title="Docker Compose">
    ```bash
    (umask 077; docker compose logs --timestamps > ~/tunnel-logs.txt)
    ```

    Jika `docker compose ls -a` menampilkan project lain dari direktori deployment, ulangi perintah untuk masing-masing dengan `-p <name>` sebelum `logs`.
  </Tab>
</Tabs>

Salin setiap file, yang dapat berisi data sensitif, ke sistem yang aman, tetapi jangan menunda langkah berikutnya.

## Segera hentikan tunnel stack

Jalankan perintah-perintah ini, yang memutus panggilan yang sedang terbuka, segera setelah Pemilik mengarsipkan tunnel dan tidak sebelumnya. Jika Anda menghentikan stack lebih dulu, klien tunnel milik penyerang bisa menjadi satu-satunya yang terhubung.

<Tabs>
  <Tab title="Helm">
    Dengan Argo CD, nonaktifkan sinkronisasi otomatis terlebih dahulu. Dengan Argo CD atau `kubectl apply`, hilangkan baris `helm uninstall`.

    ```bash
    kubectl delete deployment,replicaset -n mcp-tunnel -l app.kubernetes.io/instance=mcp-tunnel --cascade=orphan
    kubectl delete pod -n mcp-tunnel --grace-period=1 \
      -l app.kubernetes.io/instance=mcp-tunnel,app.kubernetes.io/component=gateway
    helm uninstall mcp-tunnel -n mcp-tunnel
    kubectl -n mcp-tunnel get pods
    ```

    Jika perintah terakhir mencantumkan pod tunnel, jalankan perintah-perintah tersebut lagi. Hanya yang berikut yang boleh tetap ada:

    * Pod `mcp-tunnel-setup` dari Job setup yang gagal, sampai Anda menghapus kredensial yang tersimpan
    * Dengan Argo CD, pod yang telah selesai dari CronJob `mcp-tunnel-cert-renew`
  </Tab>

  <Tab title="Docker Compose">
    ```bash
    docker compose down -t 0
    ```

    Hentikan setiap project lain dari direktori deployment dengan `docker compose -p <name> down -t 0`.
  </Tab>
</Tabs>

Jika Anda belum menyalin file log, salin sekarang.

## Hapus konektor (Pemilik)

Lewati langkah ini jika konektor tunnel ini sudah dihapus. Di [**Pengaturan organisasi > Konektor**](https://claude.ai/admin-settings/connectors), Pemilik menghapus setiap konektor kustom yang mengarah ke domain tunnel.

## Beri tahu Anthropic dan selidiki insiden

Laporkan dan selidiki insiden tersebut:

<Steps>
  <Step title="Beri tahu Anthropic">
    Hubungi tim akun Anthropic Anda, dan laporkan setiap pencabutan yang gagal.
  </Step>

  <Step title="Rotasikan token dan secret OAuth">
    Untuk setiap server yang menjadi tujuan rute tunnel, termasuk server otorisasi jika ada, rotasikan token dan secret OAuth yang diterbitkannya.
  </Step>

  <Step title="Tinjau log">
    Tinjau log yang tersimpan dan log server MCP Anda untuk mencari aktivitas yang tidak dikenali.
  </Step>
</Steps>

## Hapus kredensial yang tersimpan

Untuk menghapus kredensial, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Tentukan apa yang dipertahankan dan apa yang dihapus">
    Jika tim keamanan Anda membutuhkan bukti, terlebih dahulu simpan satu salinan di penyimpanan offline terenkripsi, dan pertahankan salinan tersebut. Sertakan CA Anda sendiri, jika Anda men-deploy-nya, dan setiap cadangan lainnya dalam apa yang Anda hapus.
  </Step>

  <Step title="Tangani yang masih dapat berjalan">
    Jika banner tunnel menampilkan “This is a beta tunnel”, Anda tidak menggunakan ulang nilai Helm atau direktori Docker Compose-nya. Tangani yang masih dapat berjalan:

    * **Docker Compose:** Hapus [pembaruan harian](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#schedule-certificate-renewal) kecuali Anda menggunakan ulang direktori tersebut.
    * **Argo CD:** Jika Anda tidak menggunakan ulang Application, hapus Application tersebut, karena sinkronisasi otomatis akan memunculkan kembali Deployment.
    * **`kubectl apply`:** Hapus resource dalam manifest instalasi ini dari klaster.
  </Step>

  <Step title="Hapus kredensial">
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

    Pertahankan salinan bukti jika ada.
  </Step>
</Steps>

## Siapkan tunnel baru

Untuk memulihkan layanan, Pemilik dan teknisi mengikuti langkah-langkah berikut:

<Steps>
  <Step title="Bangun ulang yang mungkin disusupi">
    Jika klaster atau host mungkin disusupi, bangun ulang atau ganti klaster atau host tersebut.
  </Step>

  <Step title="Pilih file Anda">
    Ikuti kasus pertama yang berlaku, jika ada:

    * **Banner tunnel lama menampilkan “This is a beta tunnel”:** Gunakan file baru. Di Helm, mulai dari `values.yaml` baru, karena chart 3 menolak nilai dan image dari chart 2 pratinjau riset. Di Docker Compose, gunakan direktori baru, karena `.env` lama dapat berisi token atau kunci lama.
    * **Anda mempertahankan nilai Helm atau `.env` Anda:** Baca [Mutakhirkan file yang Anda gunakan ulang](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#if-you-reuse-your-files).
  </Step>

  <Step title="Siapkan tunnel baru">
    Ikuti [penyiapan dengan Helm](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup) atau [penyiapan dengan Docker Compose](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose). Gunakan token baru dan CA baru, lalu tambahkan konektor lagi.
  </Step>
</Steps>

### Mutakhirkan file yang Anda gunakan ulang

Setelah Pemilik membuat tunnel baru dan sebelum Anda melakukan instalasi, masukkan ID dan domain tunnel tersebut ke file Anda.

<Tabs>
  <Tab title="Helm">
    Ubah `tunnel.id` dan `tunnel.domain`, dan atur `tunnel.connectTokenSecret` ke Secret token baru.

    Dengan Argo CD, buat perubahan di Application dan pertahankan namanya, yang aman untuk digunakan ulang karena stack-nya telah dihentikan. Catat [nilai `setup.skip`](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#argo-cd) Anda, lalu atur `setup.skip: false`. Setelah sinkronisasi pertama berhasil, pulihkan nilai Anda sebelumnya dan sinkronisasi otomatis.
  </Tab>

  <Tab title="Docker Compose">
    Ubah `TUNNEL_ID` dan `TUNNEL_DOMAIN` di `.env`. Alih-alih perintah di [Siapkan direktori deployment](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#prepare-the-deployment-directory), jalankan `sudo install -d -m 0700 -o 65532 -g 65532 data` di direktori Anda.
  </Tab>
</Tabs>

## Periksa setiap tunnel

Lakukan pemeriksaan ini ketika suatu langkah mengarahkan Anda ke sini. Jika akun Pemilik mungkin disusupi, amankan akun tersebut terlebih dahulu. Kemudian, periksa setiap tunnel yang aktif.

<Warning>
  Saat CA dicabut, permintaan langsung gagal pada instalasi mana pun yang masih menggunakannya, hingga Pemilik menambahkannya kembali atau Anda menggantinya.
</Warning>

Jangan pernah menambahkan kembali suatu CA jika kuncinya mungkin terekspos.

Untuk memeriksa sertifikat dan token tunnel, teknisi mencantumkan CA yang seharusnya ada, dan Pemilik membandingkannya:

<Steps>
  <Step title="Cantumkan CA yang digunakan">
    [Cetak sidik jari CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint) dari setiap instalasi tunnel, termasuk yang dihentikan dan yang berbagi klaster atau host. Gunakan nama instalasi dan konteks klaster masing-masing instalasi di Helm atau direktori deployment masing-masing di Docker Compose. Host tambahan menggunakan CA dari host pertamanya.
  </Step>

  <Step title="Tambahkan CA lain yang mungkin masih disajikan proxy ke daftar">
    Pemilik membantu dalam langkah ini.

    Proxy dapat menggunakan CA lama yang tidak dicetak oleh perintah tersebut. Tambahkan sidik jari lama dari catatan Anda ke daftar jika salah satu kasus berikut berlaku:

    * Penggantian CA gagal atau belum selesai, atau CA hilang, dan proxy, termasuk proxy pada host tambahan, mungkin masih menyajikan sertifikat server lama.
    * Instalasi yang pernah terhubung ke tunnel ini tidak mencetak apa pun atau mencetak sidik jari yang tidak ditemukan oleh Pemilik di bawah **Sertifikat**.

    Jika Anda kembali ke CA lama, dan proxy, termasuk proxy pada host tambahan, mungkin masih menyajikan sertifikat dari CA baru, tambahkan sidik jari CA baru tersebut ke daftar.
  </Step>

  <Step title="Perhitungkan CA yang tidak Anda catat">
    CA dari langkah sebelumnya, baik lama maupun baru, menjelaskan satu sertifikat di langkah berikutnya hanya jika semua hal berikut benar:

    * Salah satu kasus di langkah sebelumnya berlaku, termasuk kembali ke CA lama.
    * Proxy yang sedang berjalan mungkin masih menyajikan CA tersebut.
    * Anda tidak memiliki catatan sidik jarinya.

    Jika ketiganya benar, Pemilik tidak mencabut sertifikat apa pun pada tunnel, tetapi menghubungi tim akun Anthropic Anda dan tetap memeriksa token.
  </Step>

  <Step title="Bandingkan daftar dengan halaman tunnel (Pemilik)">
    Teknisi memberikan daftar tersebut kepada Pemilik, yang membandingkan **Sertifikat** dengannya dan memeriksa setiap token. Ikuti kasus pertama yang berlaku, jika ada:

    * **Sertifikat atau token tidak dikenal:** Tidak ada klaster atau host yang menggunakannya, dan tidak ada Pemilik yang mengenalinya. Cabut sertifikat atau token tersebut kecuali langkah sebelumnya melarangnya. Dalam kedua kasus, [lakukan respons terhadap tunnel MCP yang disusupi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise).
    * **CA Anda dicabut:** Panggilan gagal hingga CA diganti. Jika token koneksi bocor, terlebih dahulu minta agar [token koneksi baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#deploy-new-connect-tokens) di-deploy. Kemudian, minta teknisi mengikuti [Jika CA dicabut](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#if-the-ca-was-revoked).
  </Step>
</Steps>

Kemudian, kembali ke langkah yang mengarahkan Anda ke sini. Tunnel yang gagal dalam pemeriksaan tidak memerlukan pemeriksaan kedua.

## Referensi

<CardGroup cols={2}>
  <Card title="Konfigurasi" icon="settings" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    Pengaturan proxy dan nilai chart.
  </Card>

  <Card title="Model keamanan" icon="shield" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/security">
    Apa yang dilindungi tunnel dan apa yang tersisa.
  </Card>
</CardGroup>
