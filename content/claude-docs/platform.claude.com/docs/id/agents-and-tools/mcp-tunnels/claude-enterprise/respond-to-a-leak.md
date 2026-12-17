---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: c4668f0f920b92c8683980a82b441a2fa7b763d5dfa574e16d9d62fc3aa2af5b
---

---
title: Merespons kredensial tunnel MCP yang bocor di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak
description: Cabut token setup atau token koneksi yang bocor, periksa perubahan pada tunnel, dan deploy token baru.
---

Siapa pun yang menyalin “connect token” (token koneksi) dapat mengambil permintaan yang ditujukan untuk server MCP Anda.

Untuk memutus akses tersebut, seorang Pemilik segera memulai di halaman tunnel. Teknisi yang menjalankan [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works) melakukan langkah-langkah yang tidak menyebutkan Pemilik.

Seorang Pemilik (Pemilik atau Pemilik utama) membuka halaman tunnel dari [**Pengaturan organisasi > Tunnels**](https://claude.ai/admin-settings/tunnels) di claude.ai.

## Kapan merespons kebocoran

Lakukan respons terhadap kebocoran ketika Anda:

* Menemukan [token koneksi atau token setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials) di tempat yang dapat dibaca orang lain
* Menduga bahwa seseorang telah menyalinnya

Untuk memilih respons Anda, periksa terlebih dahulu kasus-kasus berikut secara berurutan:

* Jika halaman tunnel menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi), mulailah dari [Lakukan respons untuk tunnel pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#if-you-have-a-research-preview-tunnel).
* Jika kedua jenis token atau hal lain mungkin terekspos, seperti kunci yang tersimpan, host, atau akun Pemilik, periksa [kapan merespons penyusupan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#when-to-respond-to-a-compromise).

## Lakukan respons terhadap token yang bocor

Langkah-langkah ini mencakup satu jenis token yang terekspos. Langkah terakhir hanya berlaku untuk token koneksi.

### Cabut token (Pemilik)

<Warning>
  Setiap klaster atau host yang menggunakan token koneksi yang dicabut akan terputus hingga mendapatkan token baru.
</Warning>

Temukan token di bawah **Setup tokens** (Token setup) atau **Connect tokens** berdasarkan nilai **Token** parsialnya, lalu pilih **Cabut** di menu tiga titiknya. Jika pencabutan gagal dua kali, [lakukan respons terhadap tunnel MCP yang disusupi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise). Jika pencabutan berhasil, lanjutkan, dan jangan menunggu [koneksi terbuka](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#considerations) milik token koneksi berakhir.

### Periksa sertifikat dan token

Sampai Anda mencabut token setup, pemegangnya dapat menambahkan atau mencabut “certificate authority” (otoritas sertifikat), atau CA. CA yang ditambahkan tetap aktif setelah token dicabut.

Kecuali jika suatu langkah menyatakan lain, aturan berikut berlaku:

* **Helm:** Perintah menggunakan `values.yaml` dan nama `mcp-tunnel`.
* **Docker Compose:** Perintah dijalankan di direktori deployment instalasi.
* **Instalasi dengan [nama instalasi lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name):** Gunakan nama tersebut sebagai pengganti `mcp-tunnel` di setiap langkah dan perintahnya, termasuk di halaman yang ditautkan.
* **Argo CD atau `kubectl apply` (termasuk Kustomize):** Ikuti petunjuk Helm jika alat Anda tidak memiliki petunjuknya sendiri.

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

### Deploy token koneksi baru

Untuk setiap klaster atau host yang menggunakan token yang bocor, Pemilik membuat token di bawah **Connect tokens** dan mengirimkannya melalui pengelola rahasia Anda. Teknisi men-deploy masing-masing token. Di Helm, pod yang Ready berarti sudah terhubung.

<Tabs>
  <Tab title="Helm">
    Jika Anda sendiri yang menyimpan token, beralihlah ke Secret baru:

    <Steps>
      <Step title="Catat nama Secret lama">
        Lihat `tunnel.connectTokenSecret` di nilai Anda, lalu catat nama lamanya.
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
        Atur `tunnel.connectTokenSecret` ke nama baru. Jangan mengatur nama lama lagi atau melakukan rollback ke revisi yang menyebutkannya, karena Secret tersebut menyimpan token yang bocor.

        [Terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change), lalu tunggu hingga tidak ada pod lama yang tersisa dan setiap pod baru berstatus Ready (terhubung ke Anthropic).
      </Step>

      <Step title="Periksa Secret yang digunakan">
        Cetak Secret token koneksi yang dibaca oleh setiap pod.

        ```bash
        kubectl -n mcp-tunnel get pods -l app.kubernetes.io/instance=mcp-tunnel,app.kubernetes.io/component=gateway \
          -o jsonpath='{..env[?(@.name=="TUNNEL_TOKEN")].valueFrom.secretKeyRef.name}'
        ```

        Lanjutkan hanya jika output berisi nama baru dan tidak ada nama lain.
      </Step>

      <Step title="Hapus Secret lama">
        Hapus Secret yang Anda catat. Pertahankan Secret `mcp-tunnel`.
      </Step>
    </Steps>
  </Tab>

  <Tab title="Helm dengan alat rahasia">
    Jika alat rahasia menulis token, pertahankan Secret yang sudah ada, dan jangan pernah menulis kembali token yang bocor:

    <Steps>
      <Step title="Tulis token baru">
        Minta alat tersebut menulis token baru, dan pastikan bahwa Secret menyimpannya.
      </Step>

      <Step title="Mulai ulang pod">
        Ubah `tunnel.tokenVersion` ke nilai baru apa pun dan [terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change). Tunggu hingga tidak ada pod lama yang tersisa dan setiap pod baru dalam status Ready.
      </Step>
    </Steps>
  </Tab>

  <Tab title="Docker Compose">
    <Steps>
      <Step title="Simpan token baru">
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

      <Step title="Buat ulang klien tunnel">
        Jalankan `docker compose up -d --force-recreate --no-deps tunnel-client`.
      </Step>

      <Step title="Periksa log">
        Periksa bahwa `docker compose logs tunnel-client` menampilkan `relay authenticated` dan tidak ada baris `at capacity`. Jika tidak demikian, temukan penyebabnya di [Error klien tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#tunnel-client-connection).
      </Step>
    </Steps>
  </Tab>
</Tabs>

Jika CA Anda dicabut, [ganti CA yang dicabut](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#if-the-ca-was-revoked) sekarang.

## Lakukan respons untuk tunnel pratinjau riset

Untuk [tunnel pratinjau riset di claude.ai](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview), berpeganglah pada banner atau token di halamannya, bukan lencana **Beta**.

Jika organisasi Anda tidak memiliki [akses ke tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#get-access), halaman tunnel menampilkan **Tunnel token** (Token tunnel) alih-alih banner atau **Beta token** (Token beta). Pilih langkah Anda berdasarkan apa yang dapat Anda lakukan dengan token tersebut:

* **Anda dapat menampilkan nilainya:** Ikuti langkah-langkah untuk “This is a beta tunnel” (Ini adalah tunnel beta).
* **Anda hanya dapat merotasinya:** Ikuti langkah-langkah untuk **Beta token**.

### Jika banner menampilkan “This is a beta tunnel”

Untuk memutus akses tunnel setelah kebocoran apa pun, ikuti langkah-langkah berikut, yang akan mengarsipkannya secara permanen:

<Steps>
  <Step title="Cabut kunci Tunnels API (Pemilik)">
    Di halaman **Tunnels** (Tunnel), Pemilik mencabut setiap kunci Tunnels API yang aktif dengan **Manage keys** (Kelola kunci) di bawah **Tunnels API**.
  </Step>

  <Step title="Hapus konektor (Pemilik)">
    Di [**Pengaturan organisasi > Konektor**](https://claude.ai/admin-settings/connectors), seorang Pemilik menghapus setiap konektor kustom yang mengarah ke domain tunnel.
  </Step>

  <Step title="Arsipkan tunnel (Pemilik)">
    <Warning>
      Pengarsipan tunnel bersifat permanen.
    </Warning>

    Pemilik mengarsipkan tunnel.
  </Step>

  <Step title="Beri tahu Anthropic">
    Hubungi tim akun Anthropic Anda. Jika halaman tunnel tidak menampilkan banner, mintalah juga [akses ke tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#get-access). Anda memerlukan akses ini untuk menyiapkan tunnel baru.
  </Step>
</Steps>

Untuk menyelesaikan respons, ikuti juga kasus pertama yang berlaku, jika ada:

* **Kunci privat, klaster, atau host mungkin terekspos:** [Lakukan respons terhadap tunnel MCP yang disusupi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise). Masing-masing dihitung sebagai salah satu kasusnya, dan halaman tersebut juga mencakup akun Pemilik yang mungkin terekspos.
* **Akun Pemilik mungkin terekspos:** Amankan akun tersebut dan [periksa setiap tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#if-an-owners-account-could-be-compromised).

### Jika halaman menampilkan “Use connect tokens for this tunnel” atau Beta token

Jika Anda harus memeriksa tunnel pada rilis sebelum 3.0.0, mintalah pemeriksaan tersebut kepada tim akun Anthropic Anda, dan jangan mencabut sertifikat apa pun sampai saat itu.

Untuk merespons kebocoran, ikuti setiap kasus yang berlaku:

<Steps>
  <Step title="Jika Beta token mungkin terekspos">
    Token ini tidak memiliki **Cabut**, jadi Pemilik merotasinya, yang akan memutus koneksi klien tunnel yang menggunakannya. Pemilik juga menghubungi tim akun Anthropic Anda.
  </Step>

  <Step title="Jika kunci Tunnels API, klaster, host, atau akun Pemilik mungkin terekspos">
    Di halaman **Tunnels**, Pemilik mencabut setiap kunci yang aktif dengan **Manage keys** di bawah **Tunnels API**. Kemudian, secara berurutan, ikuti setiap kasus yang berlaku:

    * **Klaster, host, atau akun Pemilik:** [Lakukan respons terhadap tunnel MCP yang disusupi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise), yang mencakup pemeriksaan setiap tunnel.
    * **Kunci:** Perlakukan Beta token setiap tunnel sebagai terekspos, seperti pada **Jika Beta token mungkin terekspos**. Untuk tunnel yang bertanda “This is a beta tunnel” (Ini adalah tunnel beta), ikuti [langkah-langkah tunnel beta](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#beta-tunnel). Kemudian, [periksa setiap tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#if-an-owners-account-could-be-compromised).
  </Step>

  <Step title="Jika hal lain mungkin terekspos">
    Jika [kasus penyusupan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#when-to-respond-to-a-compromise) berlaku, ikuti halaman tersebut. Jika tidak, [lakukan respons terhadap token yang bocor](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#respond-to-a-leaked-token).
  </Step>
</Steps>

## Pertimbangan

Token koneksi yang dicabut tidak dapat membuka koneksi baru. Koneksinya yang sudah terbuka akan berakhir dalam waktu sekitar 5 menit atau, selama gangguan pada pemeriksaan token Anthropic, dalam waktu 1 jam. Sampai saat itu, pemegang token dapat mengambil permintaan Anda, yang dapat gagal, tetapi tidak dapat membacanya hanya dengan token tersebut.

## Referensi

<CardGroup cols={2}>
  <Card title="Konfigurasi" icon="settings" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    Pengaturan proxy dan nilai chart.
  </Card>

  <Card title="Model keamanan" icon="shield" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/security">
    Apa yang dilindungi tunnel dan apa yang tersisa.
  </Card>
</CardGroup>
