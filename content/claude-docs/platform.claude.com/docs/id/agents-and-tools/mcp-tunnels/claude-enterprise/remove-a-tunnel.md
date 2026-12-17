---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/remove-a-tunnel
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: a22920729b172f74107c90144c5f56887c5aa2efba0c9649cc7136c794a68c07
---

---
title: Menghapus tunnel MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/remove-a-tunnel
description: Hapus konektor tunnel, hentikan stack-nya, arsipkan tunnel, dan hapus kredensialnya.
---

Sampai Anda menghapus tunnel, [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works) miliknya tetap berjalan, dan token serta otoritas sertifikat (CA) miliknya tetap berada di klaster atau host Anda.

Penghapusan bersifat permanen. Seorang Pemilik (Pemilik atau Pemilik utama) bekerja di claude.ai, dan Anda menjalankan perintah pada setiap instalasi stack. Selesaikan setiap langkah sebelum melanjutkan ke langkah berikutnya.

Jika Anda mencurigai adanya penyusupan, [lakukan respons terhadap tunnel MCP yang disusupi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise) sebagai gantinya. Jika klaster atau host lain tetap melayani tunnel tersebut, [hapus satu klaster atau host](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#remove-one-cluster-or-host).

Jika Anda sudah memiliki tunnel pratinjau riset di claude.ai, baca terlebih dahulu [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview). Halaman untuk tunnel tersebut menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi).

## Hapus tunnel

Kecuali jika suatu langkah menyatakan lain, aturan berikut berlaku:

* **Helm:** Perintah menggunakan `values.yaml` dan nama `mcp-tunnel`.
* **Docker Compose:** Perintah dijalankan di direktori deployment instalasi.
* **Instalasi dengan [nama instalasi lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name):** Gunakan nama tersebut sebagai pengganti `mcp-tunnel` di setiap langkah dan perintahnya, termasuk di halaman yang ditautkan.
* **Argo CD atau `kubectl apply` (termasuk Kustomize):** Ikuti petunjuk Helm jika alat Anda tidak memiliki petunjuknya sendiri.

<Steps>
  <Step title="Hapus konektor">
    Di [**Pengaturan organisasi > Konektor**](https://claude.ai/admin-settings/connectors), seorang Pemilik menghapus setiap konektor kustom yang mengarah ke domain tunnel.
  </Step>

  <Step title="Hentikan tunnel stack">
    Hentikan setiap instalasi. Gunakan konteks klaster, nama, dan direktori milik instalasi itu sendiri.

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

  <Step title="Arsipkan tunnel">
    <Warning>
      Pengarsipan bersifat permanen dan memutuskan koneksi klaster dan host tunnel tersebut.
    </Warning>

    Seorang Pemilik (Pemilik atau Pemilik utama) membuka halaman tunnel dari [**Pengaturan organisasi > Tunnels**](https://claude.ai/admin-settings/tunnels) di claude.ai. Untuk mencabut token dan mengarsipkan tunnel, minta Pemilik melakukan hal berikut di sana:

    1. Di bawah **Connect tokens** (Token koneksi) dan **Setup tokens** (Token setup), pilih **Cabut** di menu tiga titik setiap token, karena pengarsipan tidak mencabut token.
    2. Pilih **Arsipkan** di menu tiga titik di bagian atas halaman.
  </Step>

  <Step title="Hapus kredensial yang tersimpan">
    Lakukan ini pada setiap instalasi.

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

## Referensi

<CardGroup cols={2}>
  <Card title="Konfigurasi" icon="settings" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    Pengaturan proxy dan nilai chart.
  </Card>

  <Card title="Batas dan kredensial" icon="list" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits">
    Masa berlaku kredensial dan batas maksimum.
  </Card>
</CardGroup>
