---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/mcp-servers
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 916ac03c6b303f3ac6ecad949326dbe9611b6c9f3f8b120e0cea82e22b7f7118
---

---
title: Server MCP untuk Claude Managed Agents yang di-host sendiri
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/mcp-servers
description: Pilih server MCP mana yang dapat dihubungkan oleh agen Anda, termasuk server MCP di jaringan pribadi Anda.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Server “Model Context Protocol”, atau MCP, memberi agen alat untuk bekerja di sistem lain, seperti pelacak isu. Server Claude Managed Agents yang Anda host sendiri terhubung ke server tersebut dari dalam jaringan Anda, sehingga agen dapat menggunakan alat internal tanpa [MCP tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/overview). Server hanya terhubung ke host yang ada di allowlist (daftar izin) Anda, yang awalnya kosong.

## Kapan menggunakan server MCP

Gunakan server MCP saat Anda:

* Ingin agen membaca atau memperbarui data di layanan yang digunakan tim Anda
* Memiliki alat internal yang hanya dapat dijangkau dari jaringan Anda

## Mengizinkan server MCP

Untuk memberikan alat dari server MCP kepada agen, izinkan host tersebut sebelum Anda menyimpan agen:

1. Di [file pengaturan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#where-settings-go) Anda, tambahkan hostname persis dari server MCP. Sebuah hostname tidak mencakup subdomainnya. Jika file tersebut sudah memiliki bagian `mcp`, edit bagian tersebut.

   ```yaml
   mcp:
     allowed_hostnames:
       - mcp.example.com
   ```

2. Jika host menjalankan layanan lain, tambahkan port ke entri tersebut, seperti pada `mcp.example.com:443`. Tanpa port, siapa pun yang dapat menyimpan agen dapat mengarahkannya ke port mana pun di host tersebut.

3. [Terapkan perubahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file).

4. Tambahkan URL server MCP ke agen dengan [konektor MCP](https://platform.claude.com/docs/id/managed-agents/mcp-connector). URL harus menggunakan HTTPS kecuali host tersebut adalah alamat loopback.

Jika host tidak ada di allowlist, menyimpan agen akan mengembalikan error `400` dengan `MCP server URL host "{host}" is not allowed`.

## Menjangkau alamat pribadi

Secara default, server Anda terhubung ke hostname yang diizinkan hanya pada alamat publik. Jika nama tersebut hanya di-resolve ke alamat pribadi, Anda dapat menyimpan agen, tetapi [alat MCP-nya tidak tersedia](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#mcp-tools-missing).

### Memercayai certificate authority pribadi

Jika certificate authority (otoritas sertifikat) milik Anda sendiri menandatangani sertifikat host, simpan sertifikat otoritas tersebut sebagai `ca.pem` dan berikan ke server Anda terlebih dahulu. Kemudian, izinkan host tersebut dan terapkan perubahan itu.

<Tabs>
  <Tab title="Kubernetes">
    Jika file values server Anda sudah menetapkan `server.trustedCA.configMapName`, tambahkan sertifikat ke `ca.pem` milik ConfigMap tersebut. Jika tidak, tetapkan nilai tersebut ke `cma-trusted-ca` dan buat ConfigMap:

    ```bash
    kubectl -n cma-server create configmap cma-trusted-ca --from-file=ca.pem
    ```
  </Tab>

  <Tab title="Docker Compose">
    Jika `.env` sudah menetapkan `SSL_CERT_FILE`, tambahkan sertifikat ke file yang disebutkannya. Jika tidak, mount sertifikat di container server Anda:

    1. Letakkan `ca.pem` di samping `docker-compose.yml` dan jalankan `chmod go+r ca.pem`.
    2. Di `docker-compose.yml`, hapus komentar pada mount ke `/etc/cma-server/ca.pem`. Jika layanan `cma-server` memiliki daftar `volumes:` sendiri, tambahkan mount tersebut di sana juga.
    3. Di `.env`, tetapkan `SSL_CERT_FILE=/etc/cma-server/ca.pem`.
    4. Di terminal tanpa variabel `ANTHROPIC_`, `CMA_`, `SSL_CERT_`, atau proxy yang ditetapkan, jalankan `docker compose up -d --force-recreate cma-server`. Gunakan nilai `COMPOSE_FILE` atau opsi `-f` yang sama dengan yang digunakan untuk memulai stack.
  </Tab>
</Tabs>

### Mengizinkan hostname pribadi

Gunakan hostname ketika hostname tersebut di-resolve ke alamat dalam `10.0.0.0/8`, `172.16.0.0/12`, atau `192.168.0.0/16`.

<Warning>
  Cantumkan hostname sebagai pribadi hanya jika Anda mengendalikan record DNS-nya. Siapa pun yang mengendalikannya dapat mengarahkan server Anda ke alamat pribadi lain di jaringan Anda.
</Warning>

Tambahkan hostname ke `mcp.allowed_hostnames` dan, tanpa port, ke `mcp.private_hostnames`:

```yaml
mcp:
  allowed_hostnames:
    - mcp.internal.example.com
  private_hostnames:
    - mcp.internal.example.com
```

Kemudian, [terapkan perubahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file).

### Mengizinkan alamat IP pribadi

Gunakan alamat IP ketika server MCP berada di rentang alamat lain atau Anda tidak mengendalikan record DNS-nya. Cantumkan alamat tersebut hanya jika Anda memercayai server MCP lain yang diizinkan, karena server tersebut dapat mengalihkan permintaan ke alamat itu.

Tambahkan alamat ke `mcp.allowed_hostnames`, terapkan perubahan, dan gunakan alamat tersebut di URL server MCP agen. Sertifikat server MCP harus mencakup alamat tersebut.

## Menggunakan kredensial OAuth

Jika server MCP menggunakan OAuth, simpan token-nya dalam [kredensial vault](https://platform.claude.com/docs/id/managed-agents/vaults) `mcp_oauth`. Server Anda memerlukan hal berikut untuk menyimpan dan memperbaruinya:

* **Penyimpanan terenkripsi:** Server Anda menolak kredensial kecuali server tersebut memiliki kunci enkripsi atau [pengelola rahasia](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#secret-manager). Instalasi Kubernetes dan Docker Compose menetapkan kunci enkripsi.
* **Akses ke token endpoint:** Tambahkan hostname persis dari token endpoint ke `mcp.allowed_hostnames`. Jika tidak, server Anda tidak dapat memperbarui access token, dan agen kehilangan akses saat token tersebut kedaluwarsa.

## Pertimbangan

* **Respons lebih dari 8 MiB ditolak:** Model membaca error alih-alih hasil alat.
* **Hasil yang panjang dipersingkat:** Server Anda menyimpan hingga 8 MiB, tetapi model mungkin hanya membaca sebagian darinya. Untuk menyimpan lebih sedikit, turunkan `mcp.max_result_bytes` di [pengaturan server MCP](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#mcp-servers).

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Autentikasi dengan vault" icon="lock" href="https://platform.claude.com/docs/id/managed-agents/vaults">
    Simpan kredensial yang diperlukan oleh server MCP Anda.
  </Card>
</CardGroup>
