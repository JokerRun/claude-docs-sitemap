---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 357f4ab8995cb7806eab23a5c4d00d6b3b07e94ac4a4eb2d20d86598285550f4
---

---
title: Tunnel MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview
description: Izinkan anggota organisasi Anda menggunakan server MCP privat Anda dari claude.ai.
---

Di Claude Enterprise, [tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/overview) memungkinkan Anda menambahkan server [Model Context Protocol (MCP)](https://claude.com/docs/connectors/building/mcp) privat sebagai [konektor kustom](https://claude.com/docs/connectors/custom/add-unlisted#add-a-connector-by-url). Untuk menggunakan server tersebut dari Messages API atau Claude Managed Agents, siapkan [tunnel MCP di Claude Platform](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-platform/overview) yang terpisah.

Jika Anda sudah memiliki tunnel pratinjau riset di claude.ai, baca terlebih dahulu [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview). Halaman untuk tunnel tersebut menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi).

## Dapatkan akses ke tunnel MCP

Anthropic mengaktifkan tunnel MCP untuk setiap organisasi secara terpisah. Tidak seorang pun di organisasi Anda dapat mengaktifkannya di claude.ai. Anda memerlukan paket Enterprise, dan beberapa konfigurasi kepatuhan [melarang tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#availability).

Satu-satunya cara untuk mendapatkan akses adalah memintanya kepada tim akun Anthropic Anda. Sertakan ID organisasi Anda dari [**Pengaturan organisasi > Organisasi dan Akses**](https://claude.ai/admin-settings/organization).

Di halaman-halaman ini, Pemilik adalah anggota dengan peran Pemilik atau Pemilik utama. Setelah organisasi Anda memiliki akses, Pemilik akan melihat **Tunnels** (Tunnel) di **Pengaturan organisasi**. Organisasi dalam pratinjau riset claude.ai sudah memiliki halaman tersebut. Organisasi tersebut tetap perlu meminta akses sebelum melakukan upgrade.

## Cara kerja tunnel MCP

Untuk menghubungkan server MCP, Pemilik membuat tunnel dan token-tokennya di claude.ai pada [**Pengaturan organisasi > Tunnels**](https://claude.ai/admin-settings/tunnels). Tim infrastruktur Anda menggunakan token tersebut untuk menjalankan tunnel stack di jaringan Anda: beberapa container dari image yang dipublikasikan Anthropic. Pemilik kemudian menambahkan konektor di **Pengaturan organisasi > Konektor**.

Setiap tunnel memiliki domain tunnel, seperti `abc123.tunnel.anthropic.com`. Stack memiliki rute ke setiap server MCP. Anda memberi setiap rute sebuah nama, yang menjadi subdomain dari domain tunnel. Rute tersebut mengarah ke URL HTTP atau HTTPS internal server. Dengan nama rute `docs` dan path server `/mcp`, URL konektornya adalah `https://docs.abc123.tunnel.anthropic.com/mcp`.

“Install” (instalasi) adalah satu deployment stack di klaster atau di host. Instalasi yang umum memiliki tiga bagian:

* **`tunnel-client`, klien tunnel:** Membuka koneksi keluar ke Anthropic dengan token koneksi.
* **`mcp-proxy`, proxy:** Mencocokkan hostname setiap permintaan dengan rute.
* **`setup`, komponen setup:** Membuat “server certificate” (sertifikat server) proxy dan “certificate authority” (otoritas sertifikat), atau CA, yang menandatanganinya. Komponen ini menambahkan CA ke tunnel dengan “setup token” (token setup), sehingga Anthropic dapat memverifikasi sertifikat tersebut. Proses terjadwal memperbarui sertifikat.

Kedua token, CA, dan sertifikat server adalah [kredensial tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials).

```mermaid
sequenceDiagram
  accTitle: How a request from Claude reaches an MCP server through a tunnel
  accDescr: The tunnel client connects out from your network to Anthropic. Claude's request then passes through the tunnel client and the proxy to the MCP server. The response returns along the same path.
  participant A as Claude<br/>(at Anthropic)
  participant C as Tunnel client
  participant P as Proxy
  participant M as MCP server

  note over C,M: Inside your network
  C->>A: Connects out and<br/>stays connected
  note over A: A member uses<br/>the connector
  A->>C: Encrypted request
  C->>P: Encrypted request
  note over P: Decrypts the request,<br/>finds the docs route
  P->>M: Request
  M-->>P: Response
  P-->>C: Encrypted response
  C-->>A: Encrypted response
```

Tunnel hanya melayani organisasi yang membuatnya. TLS mengenkripsi setiap permintaan dari Anthropic ke proxy. Rute `http://` tidak terenkripsi dari proxy ke server MCP.

Untuk menyiapkan tunnel, ikuti panduan untuk tempat Anda menjalankan stack:

<CardGroup cols={2}>
  <Card title="Siapkan dengan Helm" icon="rocket" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup">
    Tunnel dari Kubernetes dan konektor yang telah diuji.
  </Card>

  <Card title="Siapkan dengan Docker Compose" icon="rocket" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose">
    Tunnel dari host Linux Anda dan konektor yang telah diuji.
  </Card>
</CardGroup>

## Praktik terbaik

* **Wajibkan OAuth:** Tunnel tidak mengautentikasi pemanggil, jadi wajibkan [autentikasi pada setiap server MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/security#require-authentication). Jika server otorisasi Anda juga privat, [siapkan proses masuk OAuth](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth) melalui tunnel.
* **Antisipasi kedaluwarsa:** [Lacak tanggal kedaluwarsa](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#track-expiry-dates) untuk token dan sertifikat.
* **Ganti token ketika orang keluar:** Token tetap valid ketika orang yang membuatnya atau melakukan deployment-nya keluar. [Ganti token koneksi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token) yang mereka tangani. Minta Pemilik mencabut token setup, lalu [periksa CA tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/security#monitor-changes).
* **Buat alat yang berjalan lama aman untuk diulang:** [Batas untuk server MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#limits-to-design-for) mencakup panggilan yang terputus.

## Pertimbangan

* **Jaringan:** Stack memerlukan [koneksi keluar](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#outbound-connections) dan dapat menjangkau Anthropic melalui [forward proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy) HTTP.
* **Pengujian:** Hanya Claude yang dapat mengirim permintaan ke domain tunnel Anda, jadi ujilah dari Claude, bukan dari browser atau `curl`.
* **Sertifikat:** Komponen setup menggunakan [API sertifikat tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-certificate-api), yang berada dalam tahap beta, kecuali Anda menggunakan [sertifikat Anda sendiri](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificates).

## Ketersediaan

Tunnel MCP di claude.ai hanya tersedia pada paket Claude Enterprise. Anda dapat menggunakannya hanya setelah Anda [mendapatkan akses ke tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#get-access). Tunnel MCP tidak tersedia pada beberapa konfigurasi kepatuhan, seperti [konfigurasi HIPAA](https://claude.com/docs/cowork/hipaa-setup).

## Selengkapnya tentang tunnel MCP

<CardGroup cols={2}>
  <Card title="Siapkan dengan Helm" icon="rocket" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup">
    Deploy di Kubernetes dan uji panggilan alat.
  </Card>

  <Card title="Siapkan dengan Docker Compose" icon="rocket" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose">
    Deploy di host Linux dan uji panggilan alat.
  </Card>

  <Card title="Migrasi" icon="code" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration">
    Upgrade rilis atau tinggalkan pratinjau riset.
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
