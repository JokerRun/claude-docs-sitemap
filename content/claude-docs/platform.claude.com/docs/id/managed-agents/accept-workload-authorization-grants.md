---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/accept-workload-authorization-grants
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 22351d0acb14ffe774a39897cb4a120e66a767a85282ae67f24c194c7233f415
---

---
title: Menerima workload authorization grant
url: https://platform.claude.com/docs/id/managed-agents/accept-workload-authorization-grants
description: Siapkan server otorisasi OAuth dan server MCP untuk memberikan akses kepada Claude Managed Agents melalui workload authorization grant.
featureMetadata:
  status: beta
  betaHeader: managed-agents-2026-04-01
  zdr:
    eligibility: not-eligible
    note: Tidak memiliki kelayakan ZDR, kecuali untuk Managed Agents yang di-host sendiri di bawah Legacy ZDR. Sesi adalah sumber daya stateful; transkrip tetap tersimpan hingga Anda menghapusnya.
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-mythos-preview
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-haiku-4-5-20251001
    - claude-opus-4-8
    - claude-opus-4-7
    - claude-opus-4-6
    - claude-sonnet-4-6
    - claude-opus-4-5-20251101
  supportedPlatforms:
    Claude API: beta
---

<Note>
  Workload authorization grant masih dalam tahap beta dan tersedia berdasarkan permintaan. [Minta akses](https://claude.com/form/workload-authorization-grants) untuk menguji server Anda.
</Note>

Konfigurasikan server otorisasi OAuth Anda agar agen di [Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) dapat memperoleh token akses untuk server MCP Anda dengan identitas mereka sendiri. Anthropic mengirimkan ke endpoint token Anda sebuah [workload authorization grant](https://platform.claude.com/docs/id/managed-agents/workload-authorization-grants), yaitu “JSON Web Token” (token web JSON), atau JWT, berumur pendek yang mengidentifikasi sebuah agen dan organisasinya. Anda memverifikasi grant tersebut dan mengembalikan token akses.

Halaman ini ditujukan untuk tim yang menjalankan server MCP beserta server otorisasinya. Format grant ini didasarkan pada [draf spesifikasi Workload Authorization Grant](https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/).

Halaman ini hanya membahas Claude Managed Agents. Token Claude Tag memiliki format yang berbeda dan tidak lolos pemeriksaan di halaman ini. Untuk menerima token tersebut, lihat [Menghubungkan server otorisasi](https://claude.com/docs/claude-tag/admins/federated-access/authorization-server).

Halaman ini merujuk pada dua URL issuer. **Issuer pelanggan** adalah URL Anthropic yang mengidentifikasi pelanggan, yaitu organisasi yang menjalankan agen. **Issuer server Anda** adalah URL yang mengidentifikasi server otorisasi Anda.

## Sebelum Anda memulai

Anda memerlukan hal-hal berikut:

* **Server MCP:** Server harus mengimplementasikan [otorisasi MCP](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization), menggunakan transport HTTP yang dapat di-stream, dan memiliki URL `https` publik pada port default.
* **Server otorisasi OAuth:** Server harus menerima permintaan token JWT bearer ([RFC 7523](https://www.rfc-editor.org/rfc/rfc7523)) tanpa autentikasi klien dan memungkinkan Anda memeriksa header dan claim JWT.

## Perbarui metadata Anda

Anthropic menemukan endpoint token Anda melalui metadata yang didefinisikan oleh [otorisasi MCP](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization). Tambahkan nilai-nilai berikut ke metadata server otorisasi Anda:

* **`grant_types_supported`:** Tambahkan `urn:ietf:params:oauth:grant-type:jwt-bearer`.
* **`authorization_grant_profiles_supported` (opsional):** Tambahkan `urn:ietf:params:oauth:grant-profile:wag` untuk menyatakan dukungan terhadap workload authorization grant.

Jika metadata sumber daya terlindungi Anda mencantumkan beberapa server otorisasi, Anthropic menggunakan yang pertama.

## Percayai issuer pelanggan

Selesaikan langkah-langkah berikut satu kali untuk setiap pelanggan:

1. Beri tahu pelanggan scope mana yang harus diminta. Jika pelanggan dapat memiliki beberapa akun, berikan juga pengidentifikasi untuk setiap akun, seperti `acme-prod`, untuk ditetapkan sebagai `aud_tenant`.
2. Dapatkan URL issuer dari pelanggan melalui saluran tempat Anda dapat mengonfirmasi identitas mereka. Periksa bahwa URL tersebut diawali dengan `https://identity.anthropic.com/issuers/`.
3. Simpan URL lengkap tersebut bersama akun atau akun-akun pelanggan itu.
4. Berikan pelanggan cara untuk menentukan apa yang boleh dilakukan oleh agen mereka. Izinkan mereka menerapkan satu kebijakan untuk semua agen mereka atau mempersempit akses berdasarkan workspace atau ID agen.

## Verifikasi setiap grant

Anthropic mengirimkan grant dalam parameter `assertion`, tanpa ID klien atau secret. Parameter `resource` berisi nilai dari metadata sumber daya terlindungi Anda, dan parameter `scope` mungkin tidak ada. Contoh berikut menyertakan jeda baris agar mudah dibaca:

```http
POST /token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Ajwt-bearer
&assertion=eyJhbGciOiJFUzI1NiIs...
&resource=https%3A%2F%2Fmcp.example.com%2Fmcp
&scope=tickets%3Aread
```

Sebelum Anda menerbitkan token, jalankan semua pemeriksaan berikut pada [header dan claim grant](https://platform.claude.com/docs/id/managed-agents/accept-workload-authorization-grants#grant-claims):

1. **Issuer:** Periksa bahwa `iss` sama persis dengan issuer pelanggan yang Anda simpan. Pertimbangkan juga untuk mewajibkan claim `tenant` cocok dengan pelanggan tersebut. Claude Managed Agents menggunakan URL issuer yang unik untuk setiap pelanggan, tetapi beberapa issuer lain melayani banyak pelanggan dan membedakan mereka berdasarkan `tenant`.
2. **Tanda tangan:** Verifikasi tanda tangan dengan [kunci issuer yang diidentifikasi oleh `kid`](https://platform.claude.com/docs/id/managed-agents/accept-workload-authorization-grants#how-to-get-the-signing-keys). `alg` pada grant harus sama dengan `alg` kunci tersebut (saat ini `ES256`). Jangan pernah menerima `none` atau algoritma HMAC.
3. **Tipe:** Periksa bahwa header `typ` adalah `oauth-wag+jwt`.
4. **Audiens:** Periksa bahwa `aud` sama persis dengan issuer server Anda, baik sebagai string maupun sebagai satu-satunya item dalam array.
5. **Waktu:** Periksa bahwa waktu saat ini berada di antara `nbf` dan `exp`. Jika server Anda juga memeriksa `iat` (waktu penandatanganan), berikan toleransi selisih jam beberapa detik.
6. **Sumber daya:** Periksa bahwa parameter `resource` mengidentifikasi server MCP yang boleh digunakan oleh pelanggan ini.
7. **Pengidentifikasi Anda:** Jika Anda menggunakan `aud_tenant`, tolak grant yang tidak menyertakannya. Periksa bahwa akun yang diidentifikasinya milik pelanggan yang diidentifikasi oleh `iss`, lalu terbitkan token untuk akun tersebut.
8. **Pemanggil:** Terapkan kebijakan pelanggan pada agen. Jika Anda hanya memeriksa issuer, setiap agen di organisasi pelanggan dapat memperoleh akses. Anda dapat mempersempit akses berdasarkan `workspace` atau `agent_id`. Identifikasi agen berdasarkan kombinasi `iss` dan `sub`, dan jangan gunakan `nickname` untuk otorisasi.
9. **Scope:** Periksa bahwa pemanggil diizinkan menggunakan scope dalam parameter `scope`, atau scope default Anda jika parameter tersebut tidak ada.
10. **Replay:** Periksa bahwa Anda belum pernah menerima grant dengan `jti` ini.

## Tanggapi permintaan token

Jika semua pemeriksaan lolos, kembalikan bearer token dengan audiens yang dibatasi pada nilai `resource`. Selalu sertakan `expires_in` agar Anthropic dapat memperbarui token sebelum kedaluwarsa. Jangan terbitkan refresh token. Untuk memperbarui token, Anthropic menandatangani grant baru.

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIs...",
  "token_type": "Bearer",
  "expires_in": 300,
  "scope": "tickets:read"
}
```

Jika suatu pemeriksaan gagal, kembalikan error OAuth standar seperti `invalid_grant` atau `invalid_scope`.

Di server MCP, validasi token akses seperti Anda memvalidasi token lainnya.

## Detail teknis dan aturan

### Claim grant

Grant kedaluwarsa paling lama 45 detik setelah diterbitkan. Abaikan claim apa pun yang tidak Anda kenali. Contoh berikut menunjukkan header yang telah didekode:

```json
{
  "alg": "ES256",
  "typ": "oauth-wag+jwt",
  "kid": "key-..."
}
```

Contoh berikut menunjukkan claim yang telah didekode:

```json
{
  "iss": "https://identity.anthropic.com/issuers/iss_abcdefghijklmnopqrstuv",
  "sub": "wimse://identity.anthropic.com/issuers/iss_abcdefghijklmnopqrstuv/agent/agent_011CYm1BLqPXpQRk5khsSXrs",
  "aud": ["https://auth.example.com"],
  "iat": 1796745600,
  "nbf": 1796745585,
  "exp": 1796745645,
  "jti": "K7QZ3M2XVBN4WJ5RT6YHCD2PLE",
  "tenant": "iss_abcdefghijklmnopqrstuv",
  "workspace": "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
  "agent_id": "agent_011CYm1BLqPXpQRk5khsSXrs",
  "nickname": "Ticket triage",
  "platform": "managed_agents",
  "scope": "tickets:read"
}
```

| Claim | Ditetapkan oleh | Nilai |
| ----- | ----- | ----- |
| `iss` | Anthropic | URL issuer pelanggan. ID di bagian akhirnya bersifat opaque. |
| `sub` | Anthropic | Pengidentifikasi untuk agen, dibentuk dari `tenant` dan `agent_id` |
| `aud` | Metadata Anda | Array yang hanya berisi URL issuer server Anda, persis seperti yang tercantum dalam metadata Anda |
| `iat`, `nbf`, `exp`, `jti` | Anthropic | Waktu penerbitan, waktu not-before, waktu kedaluwarsa, dan ID unik |
| `tenant` | Anthropic | ID di bagian akhir `iss` |
| `workspace` | Anthropic | ID workspace tempat sesi berjalan |
| `agent_id` | Anthropic | ID agen yang melakukan panggilan. Untuk agen inline atau evaluasi hasil, ini adalah ID agen sesi tersebut. |
| `platform` | Anthropic | `managed_agents` |
| `nickname` | Pelanggan | Nama agen, dipotong hingga 64 karakter. Claim ini mungkin tidak ada. |
| `scope` | Pelanggan | Scope yang dikonfigurasi pada kredensial pelanggan, jika ada |
| `aud_tenant` | Pelanggan | Pengidentifikasi Anda untuk akun pelanggan, jika kredensial menyertakannya |

### Cara mendapatkan kunci penandatanganan

Ambil kunci penandatanganan hanya setelah `iss` cocok dengan issuer pelanggan yang Anda simpan. Baca `/.well-known/openid-configuration` di bawah URL tersebut, periksa bahwa `issuer`-nya sama dengan URL tersebut, lalu ambil kunci di `jwks_uri`-nya. Anthropic merotasi kunci-kunci ini, jadi segarkan set kunci secara berkala dan setiap kali sebuah grant memiliki `kid` yang tidak Anda kenali.
