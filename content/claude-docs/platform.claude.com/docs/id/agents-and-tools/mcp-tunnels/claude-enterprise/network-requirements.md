---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 0f395f85f7230a1ceaff7f41e5cf6e3b9d38596a03de86e9a8a1865933a5787d
---

---
title: Persyaratan jaringan tunnel MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements
description: Koneksi keluar, perilaku daftar izin IP, dan pengaturan forward proxy yang dibutuhkan tunnel stack.
---

## Koneksi keluar

[Tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works) membutuhkan DNS dan koneksi keluar berikut, tetapi tidak memerlukan aturan firewall masuk.

| Komponen | Tujuan | Port dan protokol | Digunakan selama |
| ----- | ----- | ----- | ----- |
| `tunnel-client`, klien tunnel | `elm.relay.anthropic.com` dan `maple.relay.anthropic.com` | 443 TCP | Runtime (koneksi berumur panjang) |
| `setup`, komponen setup | `api.anthropic.com` | 443 TCP | Setiap proses dengan [token setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials), termasuk penggantian CA di kemudian hari |
| `mcp-proxy`, proxy stack | Server MCP Anda | Sesuai konfigurasi di rute Anda | Runtime |
| Helm, node klaster, dan Docker | `us-docker.pkg.dev` atau mirror registry Anda sendiri | 443 TCP | Instalasi dan upgrade |
| cosign | `us-docker.pkg.dev` dan `tuf-repo-cdn.sigstore.dev` | 443 TCP | Verifikasi sebelum instalasi atau upgrade |

Aturan Anda bergantung pada cara jaringan Anda memfilter lalu lintas:

* **Berdasarkan hostname:** Izinkan hostname yang digunakan deployment Anda. Anthropic memberikan pemberitahuan sebelum menambahkan hostname baru.
* **Berdasarkan wildcard:** Anda dapat mengizinkan `*.relay.anthropic.com` sebagai pengganti dua hostname klien tunnel, sehingga hostname yang ditambahkan tidak memerlukan perubahan firewall.
* **Berdasarkan alamat IP:** Untuk koneksi ke Anthropic, izinkan TCP 443 keluar ke rentang yang dicantumkan halaman [Alamat IP](https://platform.claude.com/docs/id/api/ip-addresses) sebagai alamat IP masuk.
* **Melalui forward proxy:** [Siapkan forward proxy untuk tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy). Hanya koneksi stack ke Anthropic yang menggunakannya.

## Daftar izin IP

Jika organisasi Anda memiliki [daftar izin IP Claude](https://support.claude.com/en/articles/13200993-restrict-access-to-claude-with-ip-allowlisting), daftar tersebut berlaku untuk token koneksi dan token setup. Seorang Pemilik (Pemilik atau Pemilik utama) menambahkan alamat egress setiap klaster, host, atau forward proxy.

Anthropic memeriksa alamat tersebut saat setup berjalan dan saat klien tunnel membuat koneksi. Untuk klien tunnel yang sudah terhubung, perubahan daftar izin berlaku pada koneksi berikutnya, yang terjadi dalam 24 jam. Jika suatu alamat tidak ada, [setup gagal dengan 403](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-fails-with-403) atau [klien tunnel mencatat log `HTTP 403 Forbidden`](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-client-logs-http-403-forbidden).

## Pengaturan forward proxy

Untuk forward proxy apa pun, minta tim jaringan Anda untuk mengizinkan [koneksi stack ke Anthropic](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#outbound-connections). Minta agar tidak ada batas waktu atau ukuran pada koneksi klien tunnel, karena menutup salah satunya akan mengakhiri panggilan di koneksi tersebut.

Jika forward proxy mengintersepsi TLS, [pilih apa yang diinspeksi forward proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#choose-what-it-inspects). Minta tim jaringan Anda menerapkan pengaturan di bawah judul pilihan Anda dan pengaturan berikut, yang berlaku untuk kedua pilihan:

* Teruskan header `anthropic-beta` tanpa perubahan dalam permintaan komponen setup ke `api.anthropic.com`.
* Jauhkan header `Authorization` dari log forward proxy.
* Jika Anda menggunakan [Tenant Restrictions](https://support.claude.com/en/articles/13198485-enforce-network-level-access-control-with-tenant-restrictions), tetap intersepsi `api.anthropic.com`, dan sertakan organisasi yang memiliki tunnel dalam daftar Tenant Restrictions.

### Jika Anda mengecualikan klien tunnel

Kecualikan `elm.relay.anthropic.com` dan `maple.relay.anthropic.com` dari intersepsi. Terapkan pengecualian hanya pada alamat egress tunnel stack, sehingga inspeksi dan Tenant Restrictions tetap mencakup mesin lain.

### Jika Anda menginspeksi semua koneksi

Dalam hal ini, forward proxy dapat membaca kedua token dan mengirim permintaannya sendiri ke server MCP Anda.

Klien tunnel terhubung melalui WebSocket ke `elm.relay.anthropic.com` dan `maple.relay.anthropic.com`, dan semua panggilan berbagi koneksi tersebut. Untuk hostname tersebut, forward proxy harus melakukan hal berikut:

* Mengizinkan upgrade WebSocket melalui HTTP/1.1.
* Meneruskan header `Authorization` dan `X-Relay-*` tanpa perubahan.
* Mengizinkan pesan biner hingga 128 KiB.
* Meneruskan setiap pesan biner, ping, dan pong tanpa penundaan tambahan.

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
</CardGroup>
