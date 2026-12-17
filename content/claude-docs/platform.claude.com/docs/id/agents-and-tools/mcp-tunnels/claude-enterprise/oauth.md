---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 6d91d1adf1339a4203e924ab4b1fc2d0fd652155d00e93d0f554c86ed2054b57
---

---
title: Menyiapkan proses masuk OAuth melalui tunnel MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth
description: Buat proses masuk OAuth berfungsi untuk server MCP yang dijangkau melalui tunnel MCP ketika server otorisasi bersifat privat atau memblokir Anthropic.
---

Jika hanya jaringan Anda yang dapat menjangkau “authorization server” (server otorisasi) OAuth milik server MCP (penyedia identitas Anda), anggota tidak dapat masuk dari Claude. Agar proses masuk berfungsi, kirimkan juga panggilan Claude ke server otorisasi melalui tunnel.

Lewati penyiapan ini jika server otorisasi Anda bersifat publik, memublikasikan URL endpoint publik, dan tidak memiliki daftar izin IP sumber yang memblokir Anthropic.

## Prasyarat

Anda memerlukan hal berikut:

* Tunnel yang berjalan, [disiapkan dengan Helm](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup) atau [disiapkan dengan Docker Compose](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose), dengan konfigurasi yang dapat Anda edit dan rute ke server MCP
* Seorang Pemilik (Pemilik atau Pemilik utama) untuk menambahkan konektor server MCP
* Metadata server otorisasi, biasanya di `/.well-known/oauth-authorization-server` atau `/.well-known/openid-configuration`

## Daftarkan klien OAuth jika Anda membutuhkannya

Anda memerlukan [klien OAuth Anda sendiri](https://claude.com/docs/connectors/custom/add-unlisted#choose-authentication-settings) jika server otorisasi tidak mendukung “dynamic client registration” (pendaftaran klien dinamis) maupun klien OAuth Claude, yang menggunakan Client ID Metadata Document. Daftarkan klien tersebut pada server itu, atur [URL callback](https://claude.com/docs/connectors/building/authentication#callback-urls)-nya ke `https://claude.ai/api/mcp/auth_callback`, dan catat ID kliennya.

Dengan **Tunnel OAuth configuration** (Konfigurasi OAuth tunnel), gunakan pendaftaran klien dinamis atau klien OAuth Anda sendiri. Ketika Pemilik mengaktifkan pengaturan tersebut, formulir akan memilih **Klien OAuth Anda sendiri**.

## Pilih cara Claude menemukan endpoint

Proses masuk memiliki dua pemanggil:

* **Browser anggota** memanggil endpoint otorisasi, yang harus bersifat publik atau berada di jaringan perusahaan tempat perangkat tersebut terhubung.
* **Claude** memanggil metadata, endpoint token, dan endpoint pendaftaran klien dinamis jika ada. Masing-masing harus bersifat publik atau berada di hostname tunnel.

[Hostname tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#route-the-authorization-server-through-the-tunnel) hanya menerima koneksi dari Claude, sehingga browser tidak dapat memuatnya.

Secara default, Claude membaca URL dari dua dokumen metadata: metadata server otorisasi dan `/.well-known/oauth-protected-resource` milik server MCP. Proses masuk kemudian gagal jika server otorisasi privat mencantumkan hostname internal, yang merupakan hal umum. Proses masuk juga gagal jika daftar izin IP sumber milik server otorisasi publik memblokir [alamat IP keluar](https://platform.claude.com/docs/id/api/ip-addresses#outbound-ip-addresses) Anthropic. Dalam kedua kasus tersebut, pilih salah satu metode:

| Metode | Gunakan ketika | Konsekuensi |
| ----- | ----- | ----- |
| **Tunnel OAuth configuration:** Pengaturan konektor menyimpan URL, dan dokumen tetap apa adanya. | Klien di jaringan Anda sendiri membaca salah satu dokumen metadata untuk masuk, Anda tidak dapat mengedit salah satu atau kedua dokumen tersebut, atau Anda lebih memilih tidak ada hostname tunnel di dalamnya. Gunakan juga metode ini jika server otorisasi Anda menambahkan “issuer” (penerbit) miliknya sendiri ke pengalihan setelah proses masuk, seperti yang dilakukan Keycloak. | Anda memerlukan konektor baru, sehingga anggota yang sudah terhubung harus terhubung kembali. |
| **Metadata terpisah:** Dokumen mencantumkan satu hostname untuk browser dan hostname tunnel untuk Claude. | Tidak ada satu pun kasus tersebut yang berlaku. | `issuer` berubah untuk setiap aplikasi yang memvalidasinya, dan anggota yang sudah terhubung mungkin perlu terhubung kembali. |

## Rutekan server otorisasi melalui tunnel

Kedua metode memerlukan rute ini. Namanya ditambah domain tunnel dari halaman tunnel di claude.ai membentuk hostname tunnel, seperti `https://auth.abc123.tunnel.anthropic.com` untuk rute bernama `auth`. URL tersebut tidak memiliki port, dan rute tidak memerlukan konektor.

Untuk menambahkan rute, ikuti langkah-langkah berikut pada setiap klaster atau host yang menjalankan tunnel stack. Dengan Argo CD, nonaktifkan sinkronisasi otomatis untuk langkah-langkah ini.

<Steps>
  <Step title="Tambahkan rute">
    Jika memungkinkan, rutekan ke alamat yang hanya menyajikan endpoint OAuth.

    <Warning>
      Sebuah rute mengekspos setiap path pada host dan port internalnya kepada Claude dan kepada proses apa pun yang dapat menjangkau proxy.
    </Warning>

    Tambahkan rute untuk deployment Anda:

    * **Helm, Argo CD, atau `kubectl apply`:** Tambahkan di bawah `gateway.config.routes` dalam nilai chart Anda.
    * **Docker Compose:** Tambahkan di bawah `routes` dalam `config/mcp-proxy.yaml`, dan tambahkan namanya di bawah `servers` dalam `config/tunnel-client.yaml`, seperti pada `- name: auth`.

    Dalam kutipan ini, `docs` adalah server MCP dan `auth` adalah server otorisasi:

    ```yaml
    routes:
      docs: http://docs-mcp.example.corp:8080
      auth: https://sso.example.corp:8443
    ```
  </Step>

  <Step title="Izinkan proxy terhubung ke server otorisasi">
    Semua rute berbagi [pengaturan proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#proxy-settings), jadi pertahankan apa yang dibutuhkan server Anda yang lain. Gunakan ulang kunci `upstream` yang sudah ada, dan baca titik sebagai kunci bertingkat. Buat setiap perubahan yang berlaku di bawah `gateway.config` dalam nilai chart Anda, atau di `config/mcp-proxy.yaml` di Docker Compose:

    | Jika rute menggunakan | Perubahan |
    | ----- | ----- |
    | `https://` dengan otoritas sertifikat (CA) publik atau CA yang Anda tambahkan ke image proxy | Atur `upstream.tls.include_system_cas` ke `true`. |
    | `https://` dengan CA privat lainnya | Atur `upstream.tls.ca_file` ke bundel yang memuat CA ini, yang di-mount di container proxy seperti yang ditunjukkan pengaturan proxy. Pertahankan setiap CA yang sudah ada di bundel. |
    | Alamat di luar rentang yang diizinkan (secara default, yang diizinkan adalah rentang privat RFC 1918) | Tambahkan rentang tersempit yang mencakupnya ke `upstream.allowed_ips`. Daftar ini menggantikan default, jadi sertakan rentang yang digunakan server Anda yang lain. |

    Jika [kebijakan egress](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#egress-policy) chart Helm aktif, nilai tingkat atas `networkPolicy.egress.mcpServers` juga memerlukan server tersebut. Entri pertama mengakhiri aturan default yang mengizinkan semua pod di namespace rilis Helm, jadi jika daftar tersebut kosong, tambahkan juga server Anda yang lain.
  </Step>

  <Step title="Periksa sertifikat server proxy">
    Sertifikat wildcard, seperti sertifikat dari komponen setup, mencakup hostname baru rute tersebut. Dengan jenis lain apa pun, [perbarui sertifikat server Anda](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate) dengan sertifikat yang juga mencakupnya.
  </Step>

  <Step title="Terapkan perubahan">
    [Terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change) ke tunnel stack yang sedang berjalan.
  </Step>
</Steps>

Kemudian, selesaikan hanya metode yang Anda pilih: [atur Tunnel OAuth configuration](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#set-the-tunnel-oauth-configuration) atau [publikasikan metadata terpisah](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#publish-split-metadata).

## Atur Tunnel OAuth configuration

Setelah [server otorisasi memiliki rute](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#route-the-authorization-server-through-the-tunnel), kumpulkan nilai untuk seorang Pemilik:

<Steps>
  <Step title="Kumpulkan nilai">
    Salin path setiap endpoint, seperti `/oauth/token`, tanpa perubahan dari metadata server otorisasi.

    | Kolom | Yang dimasukkan |
    | ----- | ----- |
    | **Issuer** (Penerbit) | Pengidentifikasi penerbit `https://` dalam metadata dan token server. Nilai ini boleh internal, karena Claude menggunakannya untuk validasi dan tidak terhubung ke sana. Contoh: `https://sso.example.corp:8443` |
    | **Authorization endpoint** (Endpoint otorisasi) | URL proses masuk `https://`, publik atau di jaringan perusahaan Anda, dengan host dan port yang digunakan browser anggota. Nilai ini tidak boleh berada di bawah `tunnel.anthropic.com`. Contoh: `https://sso.example.corp/authorize` |
    | **Token endpoint** (Endpoint token) | URL `https://` endpoint tersebut pada hostname tunnel rute. Contoh: `https://auth.abc123.tunnel.anthropic.com/oauth/token` |
    | **Registration endpoint (optional)** (Endpoint pendaftaran (opsional)) | Jenis URL yang sama dengan **Token endpoint**. Kolom ini wajib untuk pendaftaran klien dinamis dan harus dikosongkan jika menggunakan klien OAuth Anda sendiri. Contoh: `https://auth.abc123.tunnel.anthropic.com/oauth/register` |
    | **Requested scopes** (Cakupan yang diminta) | Cakupan yang diminta Claude saat proses masuk, dipisahkan dengan spasi. Sertakan `offline_access` jika metadata server otorisasi mencantumkannya, agar anggota tetap terhubung. Dengan pendaftaran klien dinamis, Claude mendaftarkan cakupan yang disebutkan oleh respons `401` server MCP. Jika respons tersebut tidak menyebutkan cakupan apa pun, Claude mendaftarkan cakupan yang dicantumkan dokumen protected-resource milik server MCP di `scopes_supported`. Setiap cakupan di sini harus termasuk di antaranya. Jika tidak, gunakan klien OAuth Anda sendiri. Contoh: `openid docs:read docs:write offline_access` |

    Kolom token dan pendaftaran dapat juga menerima URL `https://` publik yang dapat dijangkau Claude. URL tersebut harus memiliki origin yang sama (skema, host, dan port) dengan **Authorization endpoint**. Kolom tersebut hanya menerima URL pada origin itu atau di bawah `tunnel.anthropic.com`, karena Claude mengirimkan pertukaran token dan kredensial klien ke sana.
  </Step>

  <Step title="Serahkan nilai kepada Pemilik">
    Periksa nilai-nilainya, karena nilai tersebut tidak dapat diubah setelah Pemilik menambahkan konektor. Kemudian, serahkan nilai tersebut.

    Berikan kepada seorang Pemilik URL konektor, [pengaturan autentikasi](https://claude.com/docs/connectors/custom/add-unlisted#choose-authentication-settings) yang harus dipilih, dan ID klien OAuth jika ada. URL konektor adalah hostname tunnel server MCP ditambah path-nya.
  </Step>
</Steps>

Untuk menambahkan konektor dengan nilai-nilai ini, Pemilik mengikuti langkah-langkah berikut:

<Steps>
  <Step title="Hapus konektor yang sudah ada">
    <Warning>
      Setelah Anda menghapus konektor, setiap anggota harus terhubung kembali.
    </Warning>

    Jika server MCP sudah memiliki konektor, hapus konektor tersebut di [**Pengaturan organisasi > Konektor**](https://claude.ai/admin-settings/connectors).
  </Step>

  <Step title="Mulai menambahkan konektor kustom">
    Di claude.ai, buka **Pengaturan organisasi > Konektor** lalu klik **Tambahkan** atau **Tambahkan konektor**. Pilih opsi konektor kustom. Jika dialog meminta jenis, pilih **Web**.
  </Step>

  <Step title="Masukkan URL, nama, dan pengaturan autentikasi">
    Masukkan URL konektor, periksa atau masukkan nama, lalu pilih pengaturan autentikasi.
  </Step>

  <Step title="Aktifkan pengaturan">
    Jika dialog memiliki **Lanjutan**, buka bagian tersebut. Dengan OAuth sebagai **Metode masuk**, aktifkan **Tunnel OAuth configuration** di bawah **Klien OAuth**.
  </Step>

  <Step title="Masukkan nilai">
    <Warning>
      Anda tidak dapat mengubah nilai-nilai ini nanti. Untuk mengoreksi salah satunya, hapus konektor dan tambahkan kembali.
    </Warning>

    Masukkan nilai-nilai tersebut dan ID klien jika ada. Kemudian, klik **Tambahkan** dan [verifikasi proses masuk](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#verify).
  </Step>
</Steps>

## Publikasikan metadata terpisah

Setelah [server otorisasi memiliki rute](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#route-the-authorization-server-through-the-tunnel), edit kedua dokumen metadata untuk mengarahkan Claude ke rute tersebut.

<Steps>
  <Step title="Periksa apa yang terpengaruh oleh pengeditan">
    <Warning>
      Setelah pengeditan ini, setiap klien yang membaca kedua dokumen tersebut akan mendapatkan hostname tunnel. Klien di jaringan Anda sendiri, seperti Claude Code di komputer anggota, kemudian tidak dapat masuk.
    </Warning>

    Jika Anda memiliki klien seperti itu, [atur Tunnel OAuth configuration](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#set-the-tunnel-oauth-configuration) sebagai pengganti langkah-langkah ini. Pengeditan ini juga mengubah `issuer` menjadi hostname tunnel rute, jadi periksa setiap aplikasi lain yang memvalidasinya.
  </Step>

  <Step title="Bersiap untuk penerbit baru">
    Untuk bersiap menghadapi `issuer` baru, lakukan setiap perubahan yang berlaku:

    * **Server MCP:** Jika server otorisasi menyertakan `issuer` dalam tokennya, buat server MCP menerima nilai lama maupun nilai baru.
    * **Pengalihan setelah proses masuk:** Buat nilai `iss` ([RFC 9207](https://www.rfc-editor.org/rfc/rfc9207)) di dalamnya, jika ada, sama persis dengan `issuer` baru; jika tidak, Claude akan menolak proses masuk.
  </Step>

  <Step title="Edit dokumen server otorisasi">
    Edit `/.well-known/oauth-authorization-server`. Jika server hanya memublikasikan `/.well-known/openid-configuration`, edit dokumen itu sebagai gantinya. Jika `issuer` baru memiliki path, seperti `/realms/example`, edit `/.well-known/oauth-authorization-server/realms/example`. Pilih setiap hostname berdasarkan siapa yang memanggilnya:

    * **Claude:** Gunakan hostname tunnel rute untuk `issuer`, endpoint token dan pendaftaran, serta endpoint revocation atau userinfo jika ada.
    * **Browser:** Untuk `authorization_endpoint`, gunakan hostname yang dapat dijangkau browser.
    * **Server MCP:** Pertahankan `jwks_uri` dan endpoint introspection, jika ada, pada hostname yang dapat dijangkau server MCP.

    Pertahankan `S256` di `code_challenge_methods_supported`, seperti dalam kutipan ini:

    ```json
    {
      "issuer": "https://auth.abc123.tunnel.anthropic.com",
      "authorization_endpoint": "https://sso.example.corp/authorize",
      "token_endpoint": "https://auth.abc123.tunnel.anthropic.com/oauth/token",
      "registration_endpoint": "https://auth.abc123.tunnel.anthropic.com/oauth/register",
      "code_challenge_methods_supported": ["S256"]
    }
    ```
  </Step>

  <Step title="Edit dokumen server MCP">
    Di `/.well-known/oauth-protected-resource`, arahkan `authorization_servers` ke hostname tunnel yang sama. Gunakan `issuer` baru secara persis, termasuk path-nya jika ada, seperti dalam kutipan ini:

    ```json
    {
      "resource": "https://docs.abc123.tunnel.anthropic.com/mcp",
      "authorization_servers": ["https://auth.abc123.tunnel.anthropic.com"]
    }
    ```
  </Step>

  <Step title="Minta Claude membaca dokumen">
    Temukan kasus yang sesuai untuk konektor server MCP:

    * **Tidak ada konektor:** Minta seorang Pemilik untuk [menambahkan konektor](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/add-a-server#add-the-connector) dengan **Tunnel OAuth configuration** nonaktif.
    * **Konektor dengan Tunnel OAuth configuration aktif:** Anggota harus terhubung kembali setelah perubahan ini. Minta seorang Pemilik untuk menghapus konektor dan menambahkannya kembali dengan pengaturan tersebut nonaktif.
    * **Konektor lainnya:** Tunggu 5 menit, agar Claude [membaca metadata lagi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#metadata-changes) pada proses masuk berikutnya.
  </Step>
</Steps>

## Verifikasi

Pada perangkat yang dapat menjangkau endpoint otorisasi, [hubungkan konektor](https://claude.com/docs/connectors/custom/add-unlisted#add-a-connector-by-url) dari pengaturan konektor Anda sendiri di claude.ai. Setelah Anda masuk dan menyetujui akses, konektor akan ditampilkan sebagai terhubung. Jika tidak, temukan gejalanya di [entri pemecahan masalah proses masuk](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#oauth-sign-in).

Untuk memeriksa alat server juga, [uji tunnel dengan panggilan alat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call).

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
