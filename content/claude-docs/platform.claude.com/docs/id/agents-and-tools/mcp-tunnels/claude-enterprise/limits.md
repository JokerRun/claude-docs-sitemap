---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 7875c066c1988d205229785975fcd76c07dd81b3e94d380e3e64e42c2fc2e19e
---

---
title: Batas dan kredensial tunnel MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits
description: Kredensial yang digunakan tunnel, batas maksimumnya, dan batas yang harus dipenuhi server MCP.
---

## Kredensial tunnel

Pemilik (Pemilik atau Pemilik utama) membuat token koneksi dan token setup di claude.ai serta memilih masa berlakunya. Setiap token berlaku untuk satu tunnel. Tabel ini mengasumsikan bahwa komponen setup dari [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works) membuat sertifikat:

| Kredensial | Fungsinya | Masa berlaku | Pemeliharaan |
| ----- | ----- | ----- | ----- |
| Token koneksi | Memungkinkan klien tunnel terhubung ke tunnel dan menerima permintaannya | 90, 180, atau 365 hari | Pemilik membuat token baru, dan Anda [mengganti token koneksi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token). |
| Sertifikat server | Mengidentifikasi proxy Anda ke Anthropic | 90 hari | **Helm:** Chart menjadwalkan pembaruan. **Docker Compose:** Anda [menjadwalkan pembaruan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#schedule-certificate-renewal). |
| Otoritas sertifikat (CA) | Menandatangani sertifikat server | 5 tahun | Anda [mengganti CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca), dengan token setup baru dari Pemilik. |
| Token setup | Memungkinkan komponen setup menambahkan, melihat, dan mencabut CA tunnel | 1 atau 7 hari | Pemilik mencabutnya setelah setup. Instalasi yang sedang berjalan tidak memerlukannya. |

Permintaan gagal ketika token koneksi, sertifikat server, atau CA kedaluwarsa. Dengan [sertifikat Anda sendiri](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificates), Anda tidak memerlukan token setup, dan pemeliharaannya berbeda. [Lacak tanggal kedaluwarsa](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#track-expiry-dates) membahas setiap kasus.

### API sertifikat tunnel

Komponen setup menambahkan CA-nya melalui API sertifikat tunnel Anthropic, yang berstatus beta. Jika kode Anda memanggil API dengan token setup, kirimkan header `anthropic-beta: mcp-tunnels-2026-06-22` yang diwajibkan.

## Batas maksimum tunnel

| Batas | Nilai | Yang dihitung | Saat mencapai batas |
| ----- | ----- | ----- | ----- |
| Tunnel dalam organisasi | 10 | Tunnel yang tidak diarsipkan, termasuk setiap [tunnel pratinjau riset di claude.ai](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview) | claude.ai menampilkan [Batas 10 tunnel tercapai](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#limit-of-10-tunnels-reached). |
| Rute pada tunnel | 100 | Setiap rute, termasuk rute untuk server otorisasi OAuth | Di atas 100, klien tunnel milik stack tidak dapat terhubung, dan tidak ada rutenya yang berfungsi. |
| Klien tunnel pada tunnel | 4 sekaligus (jalankan paling banyak 3) | Setiap pod atau host yang menjalankan tunnel stack | Di atas 4, klien tunnel dapat terhubung pada awalnya dan ditolak saat terhubung ulang di kemudian waktu. |
| CA pada tunnel | 2 | Sertifikat CA yang tidak dicabut, termasuk yang sudah kedaluwarsa | claude.ai menampilkan [Batas 2 sertifikat tercapai](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#limit-of-2-certificates-reached), atau [setup gagal saat mencapai batas](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-fails-with-a-maximum-of-2-certificates). |

Jalankan paling banyak tiga klien tunnel secara total di seluruh klaster dan host, karena sebuah perubahan dapat menambahkan satu klien.

Batas maksimum token sebuah tunnel adalah 20 token koneksi dan 20 token setup. Setiap token dihitung hingga dicabut, bahkan setelah kedaluwarsa.

## Batas untuk server MCP

| Batas | Detail |
| ----- | ----- |
| Versi IP | Proxy terhubung ke server MCP hanya melalui IPv4. |
| Rentang alamat yang diizinkan | Proxy hanya terhubung ke alamat dalam rentang yang diizinkan dan mencatat log `IP validation failed` untuk alamat lainnya. Secara default, proxy hanya mengizinkan [rentang privat RFC 1918](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#proxy-settings), dan Anda dapat [mengizinkan rentang alamat lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#allowed-ips). |
| Durasi panggilan | Panggilan alat dapat berjalan hingga 240 detik sesuai [batas ukuran dan batas waktu untuk konektor](https://claude.com/docs/connectors/building/index#design-within-the-size-and-timeout-limits). |
| Panggilan yang terputus | Panggilan apa pun yang sedang berlangsung dapat gagal ketika koneksi klien tunnel ditutup, yang terjadi secara rutin kapan saja. Anggota atau Claude harus mengirim ulang panggilan yang gagal. Panggilan yang panjang memiliki risiko lebih besar, jadi buat alat yang berjalan lama aman untuk dipanggil lebih dari sekali. |
| Proses masuk OAuth | Setiap anggota masuk ke server MCP, karena koneksi otomatis dengan [Enterprise Managed Auth](https://claude.com/docs/connectors/building/enterprise-managed-auth) tidak berfungsi melalui tunnel. |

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
</CardGroup>
