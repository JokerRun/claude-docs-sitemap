---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/add-a-server
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: aa6f14f99d797a96feb1afa193deea94e787025c86846bbda9e77c0bd47b5ca6
---

---
title: Menambahkan server MCP ke tunnel di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/add-a-server
description: Tambahkan rute untuk server MCP lain ke tunnel yang sedang berjalan, dan tambahkan server tersebut sebagai konektor kustom.
---

Untuk melayani server MCP lain, Anda menambahkan rute ke [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works) Anda, dan seorang Pemilik (Pemilik atau Pemilik utama) menambahkan konektor di claude.ai. Jika server sudah memiliki rute tetapi belum memiliki konektor, cukup [tambahkan konektor](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/add-a-server#add-the-connector).

Jika Anda sudah memiliki tunnel pratinjau riset di claude.ai, baca terlebih dahulu [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview). Halaman untuk tunnel tersebut menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi).

## Tambahkan rute

Tunnel stack memerlukan setidaknya satu [rute ke server](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works). Setiap rute mengikuti aturan berikut:

* **Nama:** Gunakan huruf kecil, angka, dan tanda hubung.
* **URL internal:** Gunakan bentuk `scheme://host:port` tanpa path. URL `https://` juga memerlukan `include_system_cas` atau `ca_file` yang di-mount dari [pengaturan proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#proxy-settings).
* **Server:** Rutekan hanya ke server MCP yang [mewajibkan OAuth](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/security#require-authentication) dan, jika proses masuk memerlukannya, ke server otorisasinya. Server otorisasi tersebut memerlukan rute untuk [proses masuk OAuth melalui tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth) jika berada di dalam jaringan Anda atau daftar izin IP sumbernya memblokir Anthropic.

Dengan [lebih dari 100 rute](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits), klien tunnel tidak dapat terhubung, dan tidak ada satu pun rutenya yang berfungsi.

Untuk menambahkan rute, ikuti langkah-langkah berikut pada setiap klaster atau host yang menjalankan tunnel stack. Dengan Argo CD, nonaktifkan sinkronisasi otomatis untuk langkah-langkah ini.

<Steps>
  <Step title="Periksa sertifikat server proxy">
    Sertifikat wildcard, seperti sertifikat dari komponen setup, mencakup hostname baru rute tersebut. Dengan jenis lain apa pun, [perbarui sertifikat server Anda](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate) dengan sertifikat yang juga mencakupnya.
  </Step>

  <Step title="Petakan nama ke server">
    Rute terdiri dari satu baris, seperti `docs: http://docs-mcp.example.corp:8080`.

    <Warning>
      Sebuah rute mengekspos setiap path pada host dan port internalnya kepada Claude dan kepada proses apa pun yang dapat menjangkau proxy.
    </Warning>

    Tambahkan rute untuk deployment Anda:

    * **Helm, Argo CD, atau `kubectl apply`:** Tambahkan di bawah `gateway.config.routes` dalam nilai chart Anda.
    * **Docker Compose:** Tambahkan di bawah `routes` dalam `config/mcp-proxy.yaml`, dan tambahkan namanya di bawah `servers` dalam `config/tunnel-client.yaml`, seperti pada `- name: docs`.
  </Step>

  <Step title="Periksa pengaturan proxy">
    Semua rute berbagi [pengaturan proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#proxy-settings), jadi pertahankan apa yang dibutuhkan server Anda yang lain. Gunakan ulang kunci `upstream` yang sudah ada, dan baca titik sebagai kunci bertingkat. Buat setiap perubahan yang berlaku di bawah `gateway.config` dalam nilai chart Anda, atau di `config/mcp-proxy.yaml` di Docker Compose:

    | Jika rute menggunakan | Perubahan |
    | ----- | ----- |
    | `https://` dengan otoritas sertifikat (CA) publik atau CA yang Anda tambahkan ke image proxy | Atur `upstream.tls.include_system_cas` ke `true`. |
    | `https://` dengan CA privat lainnya | Atur `upstream.tls.ca_file` ke bundel yang memuat CA ini, yang di-mount di container proxy seperti yang ditunjukkan pengaturan proxy. Pertahankan setiap CA yang sudah ada di bundel. |
    | Alamat di luar rentang yang diizinkan (secara default, yang diizinkan adalah rentang privat RFC 1918) | Tambahkan rentang tersempit yang mencakupnya ke `upstream.allowed_ips`. Daftar ini menggantikan default, jadi sertakan rentang yang digunakan server Anda yang lain. |

    Jika [kebijakan egress](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#egress-policy) chart Helm aktif, nilai tingkat atas `networkPolicy.egress.mcpServers` juga memerlukan server tersebut. Entri pertama mengakhiri aturan default yang mengizinkan semua pod di namespace rilis Helm, jadi jika daftar tersebut kosong, tambahkan juga server Anda yang lain.
  </Step>

  <Step title="Terapkan perubahan">
    [Terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change) ke tunnel stack yang sedang berjalan.
  </Step>
</Steps>

## Tambahkan konektor

Setiap server MCP memerlukan satu konektor kustom. URL-nya menggabungkan nama rute, domain tunnel dari halaman tunnel, dan path server, seperti pada `https://docs.abc123.tunnel.anthropic.com/mcp`.

Jika server otorisasi OAuth berada di dalam jaringan Anda atau daftar izin IP sumbernya memblokir Anthropic, pertama-tama temukan kasusnya:

* **Tidak ada rute pada tunnel:** [Siapkan proses masuk OAuth](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth) sebagai pengganti langkah-langkah berikut.
* **Ada rute dan tidak ada [metadata terpisah](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#publish-split-metadata):** [Atur Tunnel OAuth configuration](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#set-the-tunnel-oauth-configuration) sebagai pengganti langkah-langkah berikut.
* **Ada rute dan metadata terpisah:** Periksa bahwa `authorization_servers` dalam `/.well-known/oauth-protected-resource` server MCP ini mencantumkan hostname rute tersebut, karena jika tidak, proses masuk dapat gagal. Jika sudah tercantum, lanjutkan. Jika belum, edit dokumen tersebut seperti yang ditunjukkan langkah 4 dari [Publikasikan metadata terpisah](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#publish-split-metadata).

Berikan kepada Pemilik URL konektor, [pengaturan autentikasi](https://claude.com/docs/connectors/custom/add-unlisted#choose-authentication-settings) yang harus dipilih, dan ID klien OAuth jika ada. Untuk menambahkan konektor, Pemilik kemudian mengikuti langkah-langkah berikut:

<Steps>
  <Step title="Mulai menambahkan konektor kustom">
    Di claude.ai, buka **Pengaturan organisasi > Konektor** lalu klik **Tambahkan** atau **Tambahkan konektor**. Pilih opsi konektor kustom. Jika dialog meminta jenis, pilih **Web**.
  </Step>

  <Step title="Masukkan URL, nama, dan pengaturan autentikasi">
    Masukkan URL konektor, periksa atau masukkan nama, lalu pilih pengaturan autentikasi.
  </Step>

  <Step title="Tambahkan konektor">
    Biarkan **Tunnel OAuth configuration** (Konfigurasi OAuth tunnel) nonaktif dan klik **Tambahkan**.
  </Step>
</Steps>

Untuk memastikan bahwa rute berfungsi, [uji tunnel dengan panggilan alat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call).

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
</CardGroup>
