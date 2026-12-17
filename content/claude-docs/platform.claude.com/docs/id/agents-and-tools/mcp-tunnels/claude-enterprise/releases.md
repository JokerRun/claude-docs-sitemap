---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/releases
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 5ca0f9fc947210bd58cf0a8803fe8abc5f34d81e74e2f21c7e4190c4553e0252
---

---
title: Rilis tunnel MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/releases
description: Rilis yang didukung beserta versi dan digest dari chart Helm, image klien tunnel, dan image proxy.
---

Setiap rilis [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works) dicantumkan berdasarkan versi chart-nya, yang ditampilkan oleh `helm list -n mcp-tunnel` untuk instalasi yang dibuat dengan `helm`. Di Docker Compose, temukan rilis Anda berdasarkan digest image dalam file `.env` di direktori deployment.

Sebelum melakukan deployment, [verifikasi rilis](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup#verify-the-release). Langkah tersebut sama di Helm dan Docker Compose. Untuk memindahkan instalasi ke rilis yang lebih baru, ikuti [Upgrade ke rilis baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrade-to-a-new-release).

Jika Anda sudah memiliki tunnel pratinjau riset di claude.ai, baca terlebih dahulu [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview). Halaman untuk tunnel tersebut menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi).

## Rilis yang didukung

Anthropic mendukung chart Helm 3.0.0 dan yang lebih baru. Anthropic juga mendukung image dari rilis-rilis tersebut. Anthropic memberikan pemberitahuan sebelum menaikkan batas minimum ini.

## 3.0.0

Dirilis pada 15 Desember 2026. Ini adalah rilis pertama yang dipublikasikan dari chart Helm 3 dan dari [file Docker Compose referensi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#write-docker-compose-yaml).

| Komponen | Nama | Versi | Digest |
| ----- | ----- | ----- | ----- |
| Chart Helm | `tunnel` | `3.0.0` | `sha256:0a37c8cdadc366611c92db24d0c13bb616484d036acf7454b1d275fe9d92aa17` |
| Image proxy, yang juga menjalankan komponen setup | `tunnel-gateway` | `v1.0.0` | `sha256:c146ff0fe686494319ef97252d598165e0ae04f75ab0be15b1639bb4db176593` |
| Image klien tunnel | `tunnel-client` | `v0.4.9` | `sha256:c2c8d7e0b49f5cd892d76e9912d87a7c543d929425637d7d2fa7a57d1444f94b` |

Image tersedia untuk `linux/amd64` dan `linux/arm64`. Otoritas sertifikat (CA) yang dibuat oleh komponen setup menggunakan ECDSA P-384.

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

  <Card title="Domain atau ID yang salah" icon="tool" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id">
    Koreksi nilai yang disimpan oleh setup.
  </Card>
</CardGroup>
