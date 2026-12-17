---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: c74187fc6a9ded1e3e9a4c67f1bfaf9bd27f634f5c11ef6b535595011e1bb03d
---

---
title: Mengganti token koneksi tunnel MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token
description: Alihkan setiap instalasi tunnel ke token koneksi baru sebelum Pemilik mencabut token yang lama.
---

Klien tunnel dalam [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works) Anda membaca [token koneksi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials) saat startup dan terputus tidak lama setelah token tersebut kedaluwarsa.

Jika token bocor, [lakukan respons terhadap kredensial yang bocor](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak) sebagai gantinya, bahkan pada tunnel pratinjau riset.

Jika Anda sudah memiliki tunnel pratinjau riset di claude.ai, baca terlebih dahulu [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview). Halaman untuk tunnel tersebut menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi).

## Alihkan setiap instalasi ke token baru

Pemilik (Pemilik atau Pemilik utama) membuka halaman tunnel dari [**Pengaturan organisasi > Tunnels**](https://claude.ai/admin-settings/tunnels) di claude.ai. Untuk mendapatkan token baru, minta Pemilik melakukan hal berikut di sana:

<Steps>
  <Step title="Buat token baru">
    Buat token di bawah **Connect tokens** (Token koneksi). Setiap token memerlukan namanya sendiri, jadi tambahkan tanggal.
  </Step>

  <Step title="Serahkan token">
    Kirim token, yang hanya ditampilkan sekali, melalui pengelola rahasia Anda.
  </Step>

  <Step title="Biarkan token lama tetap aktif">
    Pertahankan token lama, karena instalasi stack akan terputus ketika tokennya dicabut.
  </Step>
</Steps>

Kemudian, catat kapan token baru kedaluwarsa, dan alihkan setiap instalasi yang menggunakan token lama.

Kecuali jika suatu langkah menyatakan lain, aturan berikut berlaku:

* **Helm:** Perintah menggunakan `values.yaml` dan nama `mcp-tunnel`.
* **Docker Compose:** Perintah dijalankan di direktori deployment instalasi.
* **Instalasi dengan [nama instalasi lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name):** Gunakan nama tersebut sebagai pengganti `mcp-tunnel` di setiap langkah dan perintahnya, termasuk di halaman yang ditautkan.
* **Argo CD atau `kubectl apply` (termasuk Kustomize):** Ikuti petunjuk Helm jika alat Anda tidak memiliki petunjuknya sendiri.

<Tabs>
  <Tab title="Helm">
    Jika Anda sendiri yang membuat Secret token, gunakan Secret baru:

    <Steps>
      <Step title="Simpan token di Secret baru">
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
        Lihat `tunnel.connectTokenSecret` di nilai Anda, lalu catat nama lamanya. Atur nama baru pada kunci tersebut.

        [Terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change), lalu tunggu hingga tidak ada pod lama yang tersisa dan setiap pod baru berstatus Ready (terhubung ke Anthropic).

        Jika pod baru tidak menjadi Ready, pertahankan token lama, atur kembali nama lama, dan terapkan perubahan tersebut.
      </Step>

      <Step title="Periksa Secret yang digunakan">
        Cetak Secret token koneksi yang dibaca oleh setiap pod.

        ```bash
        kubectl -n mcp-tunnel get pods -l app.kubernetes.io/instance=mcp-tunnel,app.kubernetes.io/component=gateway \
          -o jsonpath='{..env[?(@.name=="TUNNEL_TOKEN")].valueFrom.secretKeyRef.name}'
        ```

        Lanjutkan hanya jika output berisi nama baru dan tidak ada nama lain.
      </Step>
    </Steps>
  </Tab>

  <Tab title="Helm dengan alat rahasia">
    Jika alat rahasia menulis token ke dalam Secret, pertahankan Secret tersebut dan mulai ulang pod:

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
    Anda menjalankan klien tunnel kedua untuk sementara, jadi tunnel harus berada di bawah [batas klien tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits)-nya. Untuk mengalihkan host ke token baru, jalankan semua langkah dalam satu shell.

    <Steps>
      <Step title="Simpan token baru">
        Langkah ini mengganti token yang tersimpan, jadi pastikan terlebih dahulu bahwa pengelola rahasia Anda menyimpan token lama. Pertahankan di sana sampai token tersebut dicabut.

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

      <Step title="Mulai klien tunnel kedua">
        Klien tunnel kedua membaca token baru.

        ```bash
        OLD=$(docker compose ps -aq tunnel-client)
        docker compose up -d --no-deps --no-recreate --scale tunnel-client=2 tunnel-client
        NEW=$(docker compose ps -aq tunnel-client | grep -v "$OLD")
        ```
      </Step>

      <Step title="Hentikan klien tunnel lama">
        Perintah ini menghapus klien tunnel lama hanya jika klien yang baru telah terautentikasi.

        ```bash
        sleep 5; docker logs "${NEW:?}" 2>&1 | grep "at capacity" ||
          { docker logs "$NEW" 2>&1 | grep "relay authenticated" && docker stop "$OLD" && docker rm "$OLD"; }
        ```

        Cocokkan output-nya:

        * **`relay authenticated`:** Lanjutkan.
        * **Tidak ada:** Jalankan perintah lagi.
        * **Tidak ada untuk kedua kalinya atau `at capacity`:** [Hapus klien tunnel kedua](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token#if-the-second-tunnel-client-fails).
      </Step>
    </Steps>
  </Tab>
</Tabs>

## Cabut token lama

Tunggu hingga tidak ada instalasi yang menggunakan token lama. Setelah Pemilik mencabutnya, jangan melakukan rollback ke revisi yang menyebutkan Secret lama. Untuk mencabut token dan menghapus Secret lama, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Minta Pemilik mencabutnya">
    Minta Pemilik menemukan token berdasarkan sebagian nilai **Token** dan memilih **Cabut** di menu tiga titiknya.
  </Step>

  <Step title="Hapus Secret lama">
    Di setiap klaster yang memiliki Secret baru, hapus Secret yang namanya telah Anda catat.
  </Step>
</Steps>

## Jika klien tunnel kedua gagal

Di Docker Compose, klien tunnel lama tetap melayani, tetapi akan membaca token yang tersimpan jika dimulai ulang. Lakukan pemulihan di shell yang sama:

<Steps>
  <Step title="Hapus klien tunnel kedua">
    Baca penyebabnya dengan `docker logs "$NEW"`, lalu jalankan `docker rm -f "$NEW"`.
  </Step>

  <Step title="Pulihkan token lama jika diperlukan">
    Jika Anda tidak dapat segera mengoreksi penyebabnya, simpan kembali token lama dengan perintah di **Simpan token baru**.
  </Step>

  <Step title="Koreksi yang gagal">
    Koreksi penyebabnya. Untuk `at capacity`, ikuti [Tunnel mencapai kapasitas](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-is-at-capacity).
  </Step>

  <Step title="Ulangi peralihan">
    Mulai lagi dari **Simpan token baru**.
  </Step>
</Steps>

## Referensi

<CardGroup cols={2}>
  <Card title="Konfigurasi" icon="settings" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    Pengaturan proxy dan nilai chart.
  </Card>

  <Card title="Batas dan kredensial" icon="list" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits">
    Masa berlaku kredensial dan batas maksimum.
  </Card>
</CardGroup>
