---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 25ab03764558010a3b4a5ff9cf183b72b22a4155d50e78944d720b43aed189e8
---

---
title: Perbaikan setup tunnel MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs
description: Langkah-langkah untuk menjalankan setup lagi atau dengan token baru, mencabut CA yang tidak digunakan, dan beralih ke CA yang ditambahkan setup.
---

Jalankan setup atau cabut “certificate authority” (otoritas sertifikat), atau CA, hanya jika suatu langkah atau perbaikan mengarahkan Anda ke sini. Pemilik (Pemilik atau Pemilik utama) membuka halaman tunnel dari [**Pengaturan organisasi > Tunnels**](https://claude.ai/admin-settings/tunnels) di claude.ai.

Untuk tunnel pratinjau riset di claude.ai (halamannya menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi)), petunjuk ini hanya berlaku pada rilis 3.0.0 atau yang lebih baru. Pada rilis sebelumnya, ikuti [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview) atau hubungi tim akun Anthropic Anda.

Kecuali jika suatu langkah menyatakan lain, aturan berikut berlaku:

* **Helm:** Perintah menggunakan `values.yaml` dan nama `mcp-tunnel`.
* **Docker Compose:** Perintah dijalankan di direktori deployment instalasi.
* **Instalasi dengan [nama instalasi lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name):** Gunakan nama tersebut sebagai pengganti `mcp-tunnel` di setiap langkah dan perintahnya, termasuk di halaman yang ditautkan.
* **Argo CD atau `kubectl apply` (termasuk Kustomize):** Ikuti petunjuk Helm jika alat Anda tidak memiliki petunjuknya sendiri.

## Buat ulang direktori data Docker Compose yang hilang

Jika seluruh `data/` hilang, cara Anda memulihkannya bergantung pada apakah Anda memiliki cadangan terkini.

### Pulihkan cadangan

Jika seluruh `data/` hilang di Docker Compose dan Anda memiliki [cadangan `data/`](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#protect-the-data-directory) yang terkini, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Pulihkan direktori">
    Pulihkan `data/` dengan pemilik file dan mode yang sama.
  </Step>

  <Step title="Mutakhirkan sertifikat server">
    Sertifikat server yang dipulihkan mungkin sudah kedaluwarsa, jadi gunakan kasus pertama yang cocok:

    * **Sertifikat server Anda sendiri:** Salin sertifikat terkini dengan perintah salin di [Siapkan sertifikat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#set-up-the-certificates).
    * **Host tambahan:** [Salin sertifikat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate) dari host pertama.
    * **Host pertama:** Di direktori deployment, jalankan [perintah pembaruan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#schedule-certificate-renewal), `docker compose run --rm -T setup renew-cert --output=dir:/data --renew-before=720h`.
  </Step>

  <Step title="Buat ulang container">
    [Buat ulang kedua container](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change).
  </Step>
</Steps>

### Bangun ulang tanpa cadangan

Tanpa cadangan terkini, ikuti langkah-langkah berikut untuk membangun ulang `data/`:

<Steps>
  <Step title="Buat direktori">
    Jalankan `sudo install -d -m 0700 -o 65532 -g 65532 data`.
  </Step>

  <Step title="Simpan token koneksi">
    [Simpan token koneksi Anda lagi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#start-the-stack), tetapi jangan mulai stack.
  </Step>

  <Step title="Kembalikan sertifikat">
    Gunakan kasus yang sesuai:

    * Di host pertama, salin CA Anda sendiri dengan perintah di [Siapkan sertifikat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#set-up-the-certificates).
    * Dengan sertifikat server Anda sendiri, gunakan perintah salin di [Siapkan sertifikat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#set-up-the-certificates) pada host mana pun.
    * Dengan CA yang dibuat oleh setup, [jalankan setup dengan token baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-with-a-new-token) di host pertama.
    * Di host tambahan, kecuali Anda menggunakan sertifikat server Anda sendiri, [salin sertifikat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate) dari host pertama sebagai gantinya.
  </Step>

  <Step title="Buat ulang container">
    Lewati langkah ini jika [Beralih ke CA yang ditambahkan setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#switch-to-a-new-ca) sudah melakukannya. Jika belum, setelah setup berhasil atau setelah penyalinan, [buat ulang kedua container](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change).
  </Step>

  <Step title="Cabut token koneksi yang diganti">
    Jika token tersebut baru, minta Pemilik [mencabut token lama](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token#revoke-the-old-token).
  </Step>
</Steps>

## Jalankan setup lagi

Setup tidak berjalan jika [opsi sertifikat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificates#choose-who-creates-the-certificates) Anda adalah sertifikat server Anda sendiri, yang diwajibkan oleh `kubectl apply`. Jika setup memerlukan token, misalnya untuk menambahkan CA-nya ke tunnel, dan tidak memiliki token yang valid, [jalankan setup dengan token baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-with-a-new-token) sebagai gantinya.

<Warning>
  Pertahankan Secret `mcp-tunnel` di Helm dan Argo CD, dan pertahankan `data/` di Docker Compose. Keduanya dapat berisi CA yang sudah ada di tunnel, yang dipertahankan oleh setup.
</Warning>

Untuk menjalankan setup lagi, ikuti tab untuk alat deployment Anda.

<Tabs>
  <Tab title="Helm">
    * **Proses instalasi pertama gagal:** Jika `helm history mcp-tunnel -n mcp-tunnel` hanya menampilkan revisi 1 yang gagal, jalankan `helm uninstall mcp-tunnel -n mcp-tunnel`, yang mempertahankan Secret tersebut. Kemudian, [instal chart](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup#install-the-chart) lagi.
    * **Upgrade gagal:** Biarkan rilis Helm tetap terinstal, dan jalankan `helm upgrade` yang sama lagi.
    * **Kasus lainnya:** Biarkan rilis Helm tetap terinstal, dan [terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change). Dengan CA Anda sendiri, tambahkan `--set setup.force=true` setelah `-f values.yaml` untuk menjalankan setup.
  </Tab>

  <Tab title="Argo CD">
    1. Atur `setup.skip: false`.
    2. Mulai sinkronisasi penuh. Setelah sinkronisasi gagal, mulai sinkronisasi seperti pada [Sinkronisasi Argo CD gagal saat setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#an-argo-cd-sync-fails-at-setup).
    3. Dengan CA Anda sendiri, atur `setup.skip` kembali ke `true`.
  </Tab>

  <Tab title="Docker Compose">
    Jalankan setup hanya di [host pertama](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host). Di host tambahan, setup dapat menambahkan CA kedua ke tunnel dan mengganti sertifikat host tersebut.

    Jika setup tidak memerlukan token, seperti dengan CA Anda sendiri, jalankan hanya `docker compose run --rm -T setup`. Jika setup memerlukan token, atau jika Anda mendapatkan token setup baru, gunakan perintah berikut.

    Di direktori deployment, jalankan komponen setup, yang menulis CA-nya dan sertifikat server proxy ke `data/` serta mempertahankan CA yang ditemukannya di sana. Tempelkan token setup saat diminta.

    ```bash
    (
      printf 'Setup token: '; read -rs API_TOKEN; echo
      export API_TOKEN
      docker compose run --rm -T -e API_TOKEN setup </dev/null
    )
    ```

    Log diakhiri dengan `init completed successfully`.
  </Tab>
</Tabs>

Setelah setup berhasil, selesaikan proses instalasi atau prosedur yang terinterupsi olehnya, jika ada. Jika setup berhasil dan tidak menginterupsi apa pun, periksa apakah Anda perlu [beralih ke CA yang ditambahkan setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#switch-to-a-new-ca).

## Jalankan setup dengan token baru

Untuk mengganti token setup yang tidak ada atau yang digunakan saat setup gagal, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Dapatkan token setup">
    Minta Pemilik membuat [token setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials) untuk tunnel ini di bawah **Setup tokens** (Token setup).
  </Step>

  <Step title="Simpan token di Helm">
    Lewati langkah ini di Docker Compose, tempat setup meminta token. Jika Secret lama menyimpan kredensial yang salah, catat terlebih dahulu kredensial yang mana.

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

  <Step title="Jalankan setup">
    Setup tidak berjalan jika [opsi sertifikat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificates#choose-who-creates-the-certificates) Anda adalah sertifikat server Anda sendiri, yang diwajibkan oleh `kubectl apply`. Jika token baru gagal dengan cara yang sama, hubungi tim akun Anthropic Anda.

    <Warning>
      Pertahankan Secret `mcp-tunnel` di Helm dan Argo CD, dan pertahankan `data/` di Docker Compose. Keduanya dapat berisi CA yang sudah ada di tunnel, yang dipertahankan oleh setup.
    </Warning>

    Untuk menjalankan setup lagi, ikuti tab untuk alat deployment Anda.

    <Tabs>
      <Tab title="Helm">
        * **Proses instalasi pertama gagal:** Jika `helm history mcp-tunnel -n mcp-tunnel` hanya menampilkan revisi 1 yang gagal, jalankan `helm uninstall mcp-tunnel -n mcp-tunnel`, yang mempertahankan Secret tersebut. Kemudian, [instal chart](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup#install-the-chart) lagi.
        * **Upgrade gagal:** Biarkan rilis Helm tetap terinstal, dan jalankan `helm upgrade` yang sama lagi.
        * **Kasus lainnya:** Biarkan rilis Helm tetap terinstal, dan [terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change). Dengan CA Anda sendiri, tambahkan `--set setup.force=true` setelah `-f values.yaml` untuk menjalankan setup.
      </Tab>

      <Tab title="Argo CD">
        1. Atur `setup.skip: false`.
        2. Mulai sinkronisasi penuh. Setelah sinkronisasi gagal, mulai sinkronisasi seperti pada [Sinkronisasi Argo CD gagal saat setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#an-argo-cd-sync-fails-at-setup).
        3. Dengan CA Anda sendiri, atur `setup.skip` kembali ke `true`.
      </Tab>

      <Tab title="Docker Compose">
        Jalankan setup hanya di [host pertama](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host). Di host tambahan, setup dapat menambahkan CA kedua ke tunnel dan mengganti sertifikat host tersebut.

        Jika setup tidak memerlukan token, seperti dengan CA Anda sendiri, jalankan hanya `docker compose run --rm -T setup`. Jika setup memerlukan token, atau jika Anda mendapatkan token setup baru, gunakan perintah berikut.

        Di direktori deployment, jalankan komponen setup, yang menulis CA-nya dan sertifikat server proxy ke `data/` serta mempertahankan CA yang ditemukannya di sana. Tempelkan token setup saat diminta.

        ```bash
        (
          printf 'Setup token: '; read -rs API_TOKEN; echo
          export API_TOKEN
          docker compose run --rm -T -e API_TOKEN setup </dev/null
        )
        ```

        Log diakhiri dengan `init completed successfully`.
      </Tab>
    </Tabs>

    Setelah setup berhasil, selesaikan proses instalasi atau prosedur yang terinterupsi olehnya, jika ada. Lalu, lakukan langkah berikutnya.
  </Step>

  <Step title="Cabut token">
    Lakukan langkah ini setelah setup berhasil.

    Minta Pemilik mencabut setiap token setup yang Anda dapatkan untuk instalasi ini (di bawah **Setup tokens** (Token setup)), kecuali token tersebut sudah dicabut. Di Helm, hapus Secret `tunnel-setup` jika ada.

    Jika setup menambahkan CA, atau prosedur yang mengarahkan Anda ke sini selanjutnya menyajikan sertifikat baru, [periksa CA tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/security#monitor-changes) setelah sertifikat tersebut disajikan. Jika tidak, periksa sekarang.
  </Step>
</Steps>

Kunci API atau token yang Anda simpan secara keliru tetap valid. Jika itu adalah token koneksi yang digunakan oleh suatu instalasi, [ganti token koneksi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token) alih-alih mencabutnya. Jika bukan, mencabutnya akan memutus penggunaan lainnya, jadi periksa penggunaan tersebut, lalu minta agar kredensial itu dicabut. Token setup milik tunnel lain ada di halaman tunnel tersebut.

Kemudian, kecuali setup menginterupsi penggantian CA, periksa apakah Anda perlu [beralih ke CA yang ditambahkan setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#switch-to-a-new-ca).

## Cabut sertifikat yang tidak digunakan

Cabut CA hanya setelah Anda memastikan bahwa tidak ada instalasi yang menggunakannya:

<Steps>
  <Step title="Cantumkan CA yang digunakan">
    [Cetak sidik jari CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint) dari setiap instalasi tunnel, termasuk yang dihentikan dan yang berbagi klaster atau host. Gunakan nama instalasi dan konteks klaster masing-masing instalasi di Helm atau direktori deployment masing-masing di Docker Compose. Host tambahan menggunakan CA dari host pertamanya.
  </Step>

  <Step title="Tambahkan CA lama yang masih disajikan ke daftar">
    Proxy dapat menggunakan CA lama yang tidak dicetak oleh perintah tersebut. Tambahkan sidik jari lama dari catatan Anda ke daftar jika salah satu kasus berikut berlaku:

    * Penggantian CA gagal atau belum selesai, atau CA hilang, dan proxy, termasuk proxy pada host tambahan, mungkin masih menyajikan sertifikat server lama.
    * Instalasi yang pernah terhubung ke tunnel ini tidak mencetak apa pun atau mencetak sidik jari yang tidak ditemukan oleh Pemilik di bawah **Sertifikat**.

    Jika Anda kembali ke CA lama, dan proxy, termasuk proxy pada host tambahan, mungkin masih menyajikan sertifikat dari CA baru, tambahkan sidik jari CA baru tersebut ke daftar.

    Alih-alih menambahkan sidik jari CA baru ke daftar, Anda dapat terlebih dahulu menyelesaikan peralihan kembali ke CA lama di setiap host.

    Jika suatu kasus berlaku dan Anda tidak memiliki catatannya, jangan cabut apa pun dan hubungi tim akun Anthropic Anda.
  </Step>

  <Step title="Bandingkan dan cabut">
    <Warning>
      Saat CA dicabut, permintaan langsung gagal pada instalasi mana pun yang masih menggunakannya, hingga Pemilik menambahkannya kembali atau Anda menggantinya.
    </Warning>

    Cabut CA hanya jika tidak ada penggantian yang sedang berlangsung dan setiap instalasi lolos [uji panggilan alat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call) pada CA yang dipertahankan. Jika CA suatu instalasi dicabut atau kedaluwarsa, atau instalasi tersebut tidak melayani permintaan, instalasi itu tidak memerlukan pengujian, tetapi CA-nya tetap ada di daftar Anda. Penggantian yang berhenti pada [batas dua CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits) tidak dianggap sedang berlangsung.

    Minta Pemilik membandingkan daftar Anda dengan CA di bawah **Sertifikat** yang belum dicabut:

    * **Ada CA yang tidak ada di daftar Anda:** Pemilik mencabutnya.
    * **Semuanya ada di daftar Anda:** Jangan cabut apa pun.

    Untuk menyediakan ruang ketika semuanya ada di daftar Anda, [hapus klaster atau host](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#remove-one-cluster-or-host) yang CA-nya tidak dibagikan dengan instalasi lain. Jika tidak ada yang sesuai, atau tunnel hanya memiliki satu instalasi, hubungi tim akun Anthropic Anda.
  </Step>
</Steps>

Jika tidak ada yang dapat menjelaskan suatu CA di bawah **Sertifikat**, [lakukan juga respons terhadap tunnel yang disusupi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise), meskipun Pemilik telah mencabutnya. Satu entri untuk CA yang hilang dari suatu instalasi dianggap dapat dijelaskan, kecuali kuncinya mungkin terekspos.

## Beralih ke CA yang ditambahkan setup

Jika instalasi sebelumnya berfungsi dan Pemilik mendapati bahwa setup menambahkan CA baru di bawah **Sertifikat**, berarti CA yang tersimpan telah hilang. Dengan OpenSSL 3, beralihlah ke CA baru di klaster atau di [host pertama](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host):

<Steps>
  <Step title="Sajikan sertifikat baru">
    Periksa bahwa CA yang tersimpan menandatangani sertifikat server yang tersimpan. Lanjutkan hanya jika pemeriksaan mencetak `OK`. Jika tidak, jangan cabut apa pun.

    <Tabs>
      <Tab title="Helm">
        Perintah pertama menimpa `ca.crt` di direktori saat ini, jika ada.

        ```bash
        kubectl -n mcp-tunnel get secret mcp-tunnel -o jsonpath='{.data.ca\.crt}' | base64 -d > ca.crt
        kubectl -n mcp-tunnel get secret mcp-tunnel -o jsonpath='{.data.tls\.crt}' | base64 -d |
          openssl verify -no-CApath -no-CAstore -CAfile ca.crt &&
          kubectl -n mcp-tunnel rollout restart deployment/mcp-tunnel &&
          kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel
        ```
      </Tab>

      <Tab title="Docker Compose">
        Jalankan pemeriksaan.

        ```bash
        sudo openssl verify -no-CApath -no-CAstore -CAfile data/ca.crt data/tls.crt
        ```

        Di direktori deployment, jalankan ulang `docker compose logs --since 1h mcp-proxy` hingga menampilkan `TLS certificate reloaded` dengan waktu setelah setup berjalan. Jika baris tersebut tidak muncul setelah 2 menit, [buat ulang container proxy dan klien tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change) sebagai gantinya.

        Jika Anda menambahkan host, [salin sertifikat baru ke setiap host tersebut](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate).
      </Tab>
    </Tabs>
  </Step>

  <Step title="Periksa CA baru">
    [Cetak sidik jari CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint), lalu minta Pemilik membandingkannya dengan CA yang ditambahkan setup. Jika tidak cocok, jangan cabut apa pun, dan [ganti CA yang dibuat setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-the-ca-that-setup-created).

    Jika sebaliknya, tunggu hingga tidak ada pod lama yang tersisa (Helm) dan setiap host tambahan memiliki sertifikat server baru (Docker Compose). Kemudian, [uji tunnel dengan panggilan alat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call).
  </Step>

  <Step title="Cabut CA lama dan token setup">
    Setelah pengujian berhasil, ikuti [Cabut sertifikat yang tidak digunakan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate), dengan CA lama sebagai CA yang tidak ada di daftar Anda.

    Minta Pemilik mencabut setiap token setup yang Anda dapatkan untuk instalasi ini (di bawah **Setup tokens** (Token setup)), kecuali token tersebut sudah dicabut. Di Helm, hapus Secret `tunnel-setup` jika ada.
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

  <Card title="Rilis" icon="list" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/releases">
    Versi dan digest.
  </Card>

  <Card title="Domain atau ID yang salah" icon="tool" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id">
    Koreksi nilai yang disimpan oleh setup.
  </Card>
</CardGroup>
