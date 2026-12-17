---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/web-tools
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 4bc4fd790d3c57bcb9c16ae77cb6192a43ab68d8614babbdec7b096b6cfdfa0a
---

---
title: Alat web untuk Claude Managed Agents yang di-host sendiri
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/web-tools
description: Aktifkan pencarian web dan pengambilan web untuk agen Anda serta batasi situs mana yang dapat mereka baca.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Alat `web_search` dan `web_fetch` memungkinkan agen mencari di web dan membaca halaman melalui penyedia inferensi Anda. Pada server Claude Managed Agents yang di-host sendiri, kedua alat tersebut nonaktif secara default.

## Kapan menggunakan alat web

Gunakan alat web ketika Anda:

* Ingin agen meriset suatu topik atau membaca dokumentasi terkini
* Ingin agen yang Anda pindahkan dari layanan yang di-host tetap memiliki akses web

Jika kueri pencarian dan URL harus tetap berada di bawah kendali Anda, berikan agen akses web melalui [server MCP](https://platform.claude.com/docs/id/managed-agents/self-hosted/mcp-servers) Anda sendiri sebagai gantinya.

## Mengaktifkan alat web

<Warning>
  Kueri pencarian dan URL yang diambil dapat membawa teks dari sebuah sesi ke layanan pencarian yang digunakan penyedia inferensi Anda dan ke situs yang dibaca oleh agen.
</Warning>

Untuk membuat alat web tersedia bagi agen Anda, ikuti langkah-langkah berikut:

1. Periksa apakah [penyedia inferensi Anda mendukung alat web](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider/feature-support#web-tools) yang Anda butuhkan.

2. Jika Anda menggunakan gateway model, minta pemiliknya untuk mengonfirmasi bahwa gateway tersebut meneruskan kedua definisi alat tanpa perubahan ke penyedia yang menjalankannya. Jika gateway menolaknya, setiap giliran akan gagal untuk agen dengan set alat default.

3. Di [file pengaturan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#where-settings-go) Anda, aktifkan alat-alat tersebut:

   ```yaml
   web_tools:
     enabled: true
   ```

4. [Terapkan perubahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file).

[Pembatasan pencarian web dan pengambilan web](https://platform.claude.com/docs/id/managed-agents/tools-web-restrictions) milik masing-masing agen kemudian menentukan apa yang dapat dibacanya, sama seperti pada layanan yang di-host.

## Membatasi apa yang dapat dibaca agen

Untuk menetapkan batasan bagi setiap agen di server Anda, tambahkan [pengaturan alat web](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#web-tools-and-skills) berikut dan [terapkan perubahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file). Menambahkan salah satu di antaranya juga akan mengaktifkan alat web.

| Pengaturan | Fungsinya |
| ----- | ----- |
| `web_tools.allowed_domains` | Membatasi agen pada domain yang Anda cantumkan beserta subdomainnya. |
| `web_tools.blocked_domains` | Memblokir domain yang Anda cantumkan. Anda tidak dapat menggabungkannya dengan domain yang diizinkan. |
| `web_tools.max_content_tokens` | Membatasi berapa banyak token dari setiap halaman yang diambil yang dibaca oleh model. |

Server Anda [menolak menyimpan agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#web-tools-refused) yang bertentangan dengan batasan ini, misalnya agen yang mencantumkan domain yang tidak Anda izinkan. Jika agen yang sudah ada bertentangan, perbarui agen tersebut sebelum Anda memulai sesi dengannya.

## Pertimbangan

* **Daftar domain tidak membatasi kueri pencarian:** Setiap kueri tetap dikirim ke layanan pencarian.
* **Alat web berjalan di luar sandbox Anda:** Penyedia inferensi Anda menjalankan setiap pencarian dan pengambilan, sehingga aturan jaringan sandbox tidak berlaku untuknya.
* **Agen hanya mengambil URL dari sumber tertentu:** URL harus berasal dari pesan pengguna, hasil alat kustom, hasil pencarian, atau halaman yang diambil. Jika URL hanya muncul di prompt sistem, file, atau hasil alat MCP, kirimkan dalam pesan pengguna.
* **Setiap pengambilan menambahkan permintaan model:** Penyedia inferensi Anda menagih Anda untuk permintaan tersebut.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Kebijakan izin" icon="shield" href="https://platform.claude.com/docs/id/managed-agents/permission-policies">
    Wajibkan persetujuan sebelum agen melakukan pencarian atau pengambilan.
  </Card>
</CardGroup>
