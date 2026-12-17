---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificates
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 7042410de8a182b889479900a02d17bd636a9cf9224bffcd452aee4f67a715b5
---

---
title: Sertifikat Anda sendiri untuk tunnel MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificates
description: Gunakan otoritas sertifikat atau sertifikat server Anda sendiri dengan tunnel MCP.
---

Dengan sertifikat Anda sendiri, Anda membuat “certificate authority” (otoritas sertifikat), atau CA, dan, secara opsional, “server certificate” (sertifikat server) untuk proxy [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works). Seorang Pemilik (Pemilik atau Pemilik utama) menambahkan CA di claude.ai, sehingga stack memerlukan “connect token” (token koneksi) tetapi tidak memerlukan “setup token” (token setup) dan tidak memerlukan akses ke `api.anthropic.com`.

## Kapan menggunakan sertifikat Anda sendiri

Gunakan sertifikat Anda sendiri ketika Anda:

* Tidak dapat memberikan token setup kepada sebuah deployment, atau tidak dapat memberinya akses ke `api.anthropic.com`
* Harus menjaga kunci CA tetap di luar deployment, yang memerlukan sertifikat server Anda sendiri
* Melakukan deployment dengan `kubectl apply` atau Kustomize, yang juga memerlukan sertifikat server Anda sendiri
* Ingin beberapa klaster berbagi satu CA, yang tidak diizinkan oleh token setup

Gunakan [token setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials) jika tidak ada satu pun dari kondisi ini yang berlaku.

## Cara kerja sertifikat Anda sendiri

Opsi-opsi ini berbeda dalam hal apa yang Anda serahkan kepada komponen setup milik stack.

| Opsi | Siapa yang membuat dan menambahkan CA | Di mana kunci CA berada | Siapa yang menerbitkan dan memperbarui sertifikat server |
| ----- | ----- | ----- | ----- |
| Token setup | Komponen setup | Di dalam deployment | Komponen setup |
| CA Anda sendiri | Anda, lalu seorang Pemilik | Di dalam deployment | Komponen setup |
| Sertifikat server Anda sendiri | Anda, lalu seorang Pemilik | Di sistem sertifikat Anda sendiri | Anda |

Untuk instalasi baru, ikuti salah satu halaman penyiapan dari awal.

<CardGroup cols={2}>
  <Card title="Siapkan dengan Helm" icon="rocket" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup">
    Gunakan Helm, Argo CD, `kubectl apply`, atau Kustomize.
  </Card>

  <Card title="Siapkan dengan Docker Compose" icon="rocket" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose">
    Lakukan deployment di host Linux.
  </Card>
</CardGroup>

## Pertimbangan

* **Sertifikat server:** Jika Anda yang menerbitkannya, Anda yang [memeriksa dan memperbarui sertifikat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates).
* **Kedaluwarsa CA:** Pada opsi apa pun, Anda [mengganti CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca) tepat waktu. Untuk tenggat waktunya, lihat [Lacak tanggal kedaluwarsa](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#track-expiry-dates).
* **Instalasi yang berjalan:** Untuk [mengubah opsi sertifikat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#change-the-certificate-option), instalasi kedua menggantikan instalasi pertama.

## Ketersediaan

Sertifikat Anda sendiri memiliki [ketersediaan yang sama dengan tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#availability).

## Referensi

<CardGroup cols={2}>
  <Card title="Persyaratan sertifikat" icon="lock" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements">
    Aturan untuk CA dan sertifikat server Anda.
  </Card>

  <Card title="Batas dan kredensial" icon="list" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits">
    Masa berlaku kredensial dan batas maksimum.
  </Card>
</CardGroup>
