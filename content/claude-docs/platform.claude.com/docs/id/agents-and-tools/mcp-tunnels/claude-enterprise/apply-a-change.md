---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: cb34cb47cfdb26d4315a340f8c8278333c1431f589e70a09efa6b1f8e261ab78
---

---
title: Menerapkan perubahan ke tunnel MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change
description: Deploy nilai atau file konfigurasi yang telah diedit ke tunnel MCP yang sedang berjalan, dan hindari jeda pada satu host Docker Compose.
---

Menerapkan perubahan akan melakukan rollout atas suatu pengeditan ke [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works) yang sedang berjalan, dengan sesedikit mungkin panggilan yang terputus.

## Deploy perubahan

Jika Anda sudah memiliki tunnel pratinjau riset di claude.ai, baca terlebih dahulu [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview). Halaman untuk tunnel tersebut menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi).

Untuk rilis baru, mulailah dari [Upgrade ke rilis baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrade-to-a-new-release), yang memverifikasi dan menyiapkan rilis sebelum mengarahkan Anda ke sini.

<Warning>
  Di Kubernetes, perubahan pada [kebijakan egress](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#egress-policy) atau nilai `networkPolicy` lainnya langsung berlaku pada pod yang sedang berjalan. Aturan egress yang salah akan memutus koneksi pod tersebut sebelum pemeriksaan rollout apa pun, jadi periksa perubahan terlebih dahulu.
</Warning>

Klien tunnel yang sedang berhenti tidak menerima permintaan baru dan memberi waktu hingga 60 detik bagi panggilan yang terbuka untuk selesai.

Kecuali jika suatu langkah menyatakan lain, aturan berikut berlaku:

* **Helm:** Perintah menggunakan `values.yaml` dan nama `mcp-tunnel`.
* **Docker Compose:** Perintah dijalankan di direktori deployment instalasi.
* **Instalasi dengan [nama instalasi lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name):** Gunakan nama tersebut sebagai pengganti `mcp-tunnel` di setiap langkah dan perintahnya, termasuk di halaman yang ditautkan.
* **Argo CD atau `kubectl apply` (termasuk Kustomize):** Ikuti petunjuk Helm jika alat Anda tidak memiliki petunjuknya sendiri.

<Tabs>
  <Tab title="Helm">
    Lakukan pengeditan yang diperlukan di `values.yaml`, lalu upgrade dengan versi chart dan digest yang Anda catat. Berikan file lengkap, karena dengan `--reuse-values` Helm dapat mempertahankan rute yang telah Anda hapus.

    ```bash
    helm upgrade mcp-tunnel \
      oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
      -n mcp-tunnel \
      -f values.yaml &&
      kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel &&
      kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway
    ```

    [Opsi upgrade Helm](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#helm-upgrade-options) membahas digest yang hilang dan waktu tambahan untuk panggilan yang terbuka.
  </Tab>

  <Tab title="Argo CD">
    <Steps>
      <Step title="Edit Application">
        Edit nilai di Application. Untuk rilis baru, atur chart hanya setelah pemeriksaan upgrade lolos:

        * **Argo CD 3.1 atau yang lebih baru:** Atur digest-nya di `targetRevision`.
        * **Versi sebelumnya:** Salin chart yang telah diverifikasi ke registry yang Anda kendalikan dan yang memiliki tag yang tidak dapat diubah, lalu atur versi persisnya.
      </Step>

      <Step title="Sinkronkan Application">
        Mulai sinkronisasi manual.
      </Step>

      <Step title="Pantau rollout">
        Jalankan `kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel`.

        Lalu, jalankan `kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway`.
      </Step>
    </Steps>
  </Tab>

  <Tab title="kubectl apply">
    <Steps>
      <Step title="Edit nilai">
        Lakukan pengeditan yang diperlukan di `values.yaml`.
      </Step>

      <Step title="Render chart">
        Di direktori yang berisi `values.yaml`, render chart ke `rendered.yaml` dengan versi chart dan digest yang telah Anda verifikasi.

        ```bash
        helm template mcp-tunnel \
          oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
          -n mcp-tunnel \
          -f values.yaml > rendered.yaml
        ```
      </Step>

      <Step title="Deploy output">
        Jalankan `kubectl apply -f rendered.yaml`, atau gunakan Kustomize.
      </Step>

      <Step title="Pantau rollout">
        Jalankan `kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel`.

        Lalu, jalankan `kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway`.
      </Step>
    </Steps>
  </Tab>

  <Tab title="Docker Compose">
    Host tidak menerima permintaan baru hingga panggilan yang terbuka selesai dan klien tunnel baru terhubung, kecuali Anda [menerapkan perubahan tanpa jeda](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change-with-no-gap).

    <Steps>
      <Step title="Buat ulang kedua container">
        Lakukan pengeditan yang diperlukan di `config/`, lalu buat ulang container proxy dan klien tunnel secara bersamaan, karena memulai ulang proxy saja dapat memutus panggilan yang terbuka.

        ```bash
        docker compose stop tunnel-client &&
          docker compose up -d --force-recreate mcp-proxy tunnel-client &&
          sleep 5 && docker compose logs mcp-proxy
        ```
      </Step>

      <Step title="Periksa log proxy">
        Periksa bahwa log proxy dalam output menampilkan `mcp-proxy listening`. Jika tidak, jalankan `docker compose stop tunnel-client` agar host ini tidak menerima permintaan. Kemudian, koreksi error tersebut dan ulangi perintah lengkap di langkah 1.
      </Step>

      <Step title="Periksa log klien tunnel">
        Periksa bahwa `docker compose logs tunnel-client` menampilkan `relay authenticated` dan tidak ada baris `at capacity`. Jika tidak demikian, temukan penyebabnya di [Error klien tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#tunnel-client-connection).
      </Step>
    </Steps>
  </Tab>
</Tabs>

Di Kubernetes, perubahan selesai ketika tidak ada pod lama yang tersisa dan setiap pod baru berstatus Ready (terhubung ke Anthropic). Jika pod baru tidak menjadi Ready, segera [koreksi apa yang menghambat rollout](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#a-rollout-does-not-finish), karena pod lama yang tersisa hanya melayani hingga dimulai ulang.

Setelah perubahan, [uji tunnel dengan panggilan alat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call), kecuali jika Anda diarahkan ke sini oleh langkah-langkah di halaman lain.

## Terapkan perubahan tanpa jeda di Docker Compose

Agar satu host tetap melayani, mulai project Compose kedua dari direktori yang sama sebelum Anda menghentikan project pertama. Keempat kondisi berikut harus terpenuhi:

* Tunnel berada di bawah [batas klien tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits)-nya.
* `docker-compose.yaml` tidak memiliki layanan selain `setup`, `mcp-proxy`, dan `tunnel-client`.
* File tersebut tidak memiliki `name`, `networks`, `ports`, `container_name`, atau named volume.
* Server MCP Anda tidak menggunakan jaringan Docker milik project pertama, karena project baru mendapatkan jaringannya sendiri.

Jika ada kondisi yang tidak terpenuhi, [deploy perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change) dengan jeda.

Jika pemeriksaan di langkah 2–4 gagal, hapus project baru dengan `docker compose -p "${NEW:?}" down` sebelum Anda mencoba lagi. Segera batalkan atau koreksi pengeditan tersebut, karena project pertama membaca file yang sama saat dimulai ulang.

Untuk memindahkan host ke project Compose kedua tanpa jeda, jalankan semua langkah dalam satu shell di direktori deployment instalasi.

<Steps>
  <Step title="Buat perubahan">
    Jika belum, edit file di `config/`. Untuk image baru, mulailah dari [Upgrade ke rilis baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrade-to-a-new-release), yang mengaturnya sebelum mengarahkan Anda ke sini.
  </Step>

  <Step title="Mulai proxy baru">
    Catat nama project sebagai `OLD` dan `NEW`, lalu mulai proxy.

    ```bash
    OLD=$(docker compose config | sed -n 's/^name: //p'); NEW=mcp-tunnel-$(date +%s)
    docker compose -p "$NEW" up -d mcp-proxy && sleep 5 && docker compose -p "$NEW" logs mcp-proxy
    ```

    Lanjutkan hanya jika log menampilkan `mcp-proxy listening`.
  </Step>

  <Step title="Mulai klien tunnel baru">
    Saat klien tunnel baru terhubung, kedua project dapat menerima panggilan anggota.

    ```bash
    docker compose -p "${NEW:?}" up -d && sleep 5 && docker compose -p "$NEW" logs tunnel-client
    ```

    Lanjutkan hanya jika log menampilkan `relay authenticated` dan tidak ada baris `at capacity`.
  </Step>

  <Step title="Uji project baru">
    Lakukan panggilan alat dari Claude hingga `docker compose -p "${NEW:?}" logs mcp-proxy` menampilkan `request completed` dengan status `200` atau `202`. Lanjutkan hanya jika tidak ada panggilan yang gagal.
  </Step>

  <Step title="Hentikan project pertama">
    Perintah ini juga menghapus project tersebut dan mencatat nama project baru di `.env`.

    ```bash
    docker compose -p "${OLD:?}" stop tunnel-client && docker compose -p "${OLD:?}" down &&
      sed -i."${NEW:?}" '/^COMPOSE_PROJECT_NAME=/d' .env && rm ".env.$NEW" &&
      printf '\nCOMPOSE_PROJECT_NAME=%s\n' "$NEW" >> .env && unset OLD NEW
    ```

    `docker compose ps` kemudian mencantumkan container project baru.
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

  <Card title="Rilis" icon="list" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/releases">
    Versi dan digest.
  </Card>

  <Card title="Pemecahan masalah" icon="tool" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting">
    Cocokkan gejala atau error dengan perbaikannya.
  </Card>
</CardGroup>
