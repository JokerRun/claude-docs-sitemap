---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 7eb6125f7582d5fd543c72b35eeebcd0661110a9db4c23e9105ced754462786f
---

---
title: Persyaratan sertifikat tunnel MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements
description: Persyaratan yang harus dipenuhi oleh CA dan sertifikat server Anda sendiri.
---

Persyaratan ini berlaku untuk [sertifikat Anda sendiri](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificates). Unggahan yang berhasil tidak membuktikan bahwa otoritas sertifikat (CA) Anda memenuhi semuanya, jadi [periksa juga setiap sertifikat server](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#check-a-server-certificate) yang Anda terbitkan darinya.

## Persyaratan sertifikat CA

Baris yang menyebutkan [opsi sertifikat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificates#choose-who-creates-the-certificates) hanya berlaku untuk opsi tersebut. Untuk CA baru, gunakan ECDSA P-384.

| Item | Persyaratan |
| ----- | ----- |
| File | Satu sertifikat berenkode PEM berukuran paling besar 8 kB |
| Jenis | Root privat yang ditandatangani sendiri |
| Penggunaan | Khusus untuk tunnel |
| Masa berlaku | Dalam masa berlakunya |
| Masa berlaku, **CA Anda sendiri** | Tersisa lebih dari 90 hari (lihat [Ganti CA Anda sendiri](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-your-own-ca)) |
| Tanda tangan | SHA-256 atau yang lebih kuat |
| Kunci, **CA Anda sendiri** | Hanya ECDSA (tanpa passphrase) |
| Kunci, **Sertifikat server Anda sendiri** | RSA (2.048 bit atau lebih besar) atau ECDSA |
| Kurva ECDSA | Kurva bernama P-256, P-384, atau P-521 |
| `BasicConstraints` | `CA:TRUE`, ditandai kritis |
| `KeyUsage` | Menyertakan `keyCertSign` |
| `SubjectKeyIdentifier` | Ada |

Dua jenis CA tidak memenuhi persyaratan jenis:

* **CA perantara:** CA ini terunggah tanpa error, tetapi setiap permintaan gagal ketika tunnel tidak memiliki CA lain.
* **Root yang dipercayai publik:** Anthropic menolaknya.

## Persyaratan sertifikat server

Persyaratan ini hanya berlaku ketika Anda yang menerbitkan sertifikat server.

| Item | Persyaratan |
| ----- | ----- |
| File | `tls.crt` dan `tls.key`, keduanya berenkode PEM |
| Penerbit | Ditandatangani langsung oleh CA yang aktif pada tunnel (telah ditambahkan, tidak dicabut, dan tidak kedaluwarsa) |
| Masa berlaku | Dalam masa berlakunya |
| Tanda tangan | SHA-256 atau yang lebih kuat |
| Kunci | RSA (2.048 bit atau lebih besar) atau ECDSA pada kurva bernama P-256, P-384, atau P-521 |
| Passphrase kunci | Tidak ada |
| `AuthorityKeyIdentifier` | Ada dan cocok dengan `SubjectKeyIdentifier` milik CA |
| Subject Alternative Name | Nama DNS untuk setiap [hostname rute](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works), atau wildcard `*.<your-tunnel-domain>` yang mencakup semua rute |
| `ExtendedKeyUsage` | Menyertakan `serverAuth`, jika ekstensi tersebut ada |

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

  <Card title="Perbaikan setup" icon="tool" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs">
    Jalankan setup lagi atau cabut CA yang tidak digunakan.
  </Card>

  <Card title="Rilis" icon="list" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/releases">
    Versi dan digest.
  </Card>
</CardGroup>
