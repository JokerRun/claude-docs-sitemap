---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/security
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 4634e1e0df7150f166ceec421c9dbb9b2f55c9652009b1da9e808165abc21678
---

---
title: Model keamanan tunnel MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/security
description: Apa yang melindungi permintaan melalui tunnel MCP, ancaman mana yang tersisa, dan apa yang menjadi tanggung jawab organisasi Anda.
---

Tunnel MCP melindungi lalu lintas antara Anthropic dan [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works) di jaringan Anda.

## Jalur data dan lapisan perlindungan

Saat seorang anggota menggunakan server MCP dari Claude, data melewati tiga lompatan:

1. **Antara aplikasi anggota dan Anthropic:** Argumen dan hasil alat melewati “content delivery network” (jaringan pengiriman konten), atau CDN, milik Anthropic seperti permintaan atau respons Claude lainnya.
2. **Antara Anthropic dan proxy Anda:** Permintaan melintasi CDN dan mencapai proxy Anda melalui koneksi klien tunnel.
3. **Antara proxy Anda dan server MCP:** Proxy mendekripsi permintaan dan meneruskannya melalui sebuah rute. Rute `http://` membuat lompatan ini tidak terenkripsi.

Lapisan-lapisan berikut melindungi permintaan:

| Lapisan | Apa itu | Melindungi dari |
| ----- | ----- | ----- |
| Koneksi keluar | TLS dari klien tunnel, diautentikasi dengan token koneksi | Penerimaan permintaan tunnel Anda oleh klien tanpa token yang valid |
| Sesi TLS | Enkripsi dari Anthropic ke proxy Anda melalui tunnel | Pembacaan atau pengubahan payload MCP oleh jaringan dan sistem antara Anthropic dan proxy Anda |
| OAuth | Proses masuk pada setiap server MCP | Penggunaan alat MCP tanpa otorisasi oleh lalu lintas yang telah mencapai server |

Anthropic juga membatasi akses tunnel, yang menghentikan pemanggil dari internet. [Ancaman peniruan identitas](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/security#impersonation-threats-that-remain) dan [ancaman lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/security#other-threats-that-remain) tetap ada.

Dalam sesi TLS, Anthropic memverifikasi sertifikat server proxy Anda terhadap sertifikat “certificate authority” (otoritas sertifikat), atau CA, milik tunnel, yaitu sertifikat yang tidak dicabut dan tidak kedaluwarsa. Anthropic tidak terhubung ke tunnel yang tidak memiliki sertifikat CA. Kunci privat CA dan kunci privat sertifikat server tetap berada pada Anda.

Setelah setup, cabut token setup ([pencabutan di Helm](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup#revoke-the-setup-token) atau [pencabutan di Docker Compose](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#revoke-the-setup-token)). [Kredensial tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials) mencantumkan pemeliharaan token koneksi dan token setup serta apa yang diizinkan masing-masing.

## Autentikasi pada setiap server

Wajibkan OAuth pada setiap server MCP, seperti yang dijelaskan dalam [spesifikasi otorisasi MCP](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization). Periksa apakah Anda juga perlu [menyiapkan proses masuk OAuth](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth) melalui tunnel.

Tunnel tidak melakukan autentikasi ke server MCP Anda, dan Claude dapat memanggil rute atas nama anggota mana pun. Untuk membatasi anggota mana yang menggunakan suatu server, batasi akses pada server tersebut. Proxy tidak mengautentikasi pemanggilnya, sehingga setiap proses yang dapat menjangkaunya dapat menjangkau server MCP Anda.

Sebuah rute mengekspos setiap path pada host dan port internalnya. Wajibkan autentikasi pada setiap path. Jika sebuah endpoint harus berfungsi tanpa autentikasi, tempatkan sesuai jenisnya:

* **Endpoint metadata, token, atau pendaftaran OAuth:** Endpoint ini dapat tetap terbuka pada port rute.
* **Endpoint lainnya, seperti health, metrik, atau server MCP tanpa proses masuk:** Tempatkan pada port yang tidak memiliki rute.

## Apa yang dilindungi sesi TLS

Sesi TLS hanya melindungi lompatan antara Anthropic dan proxy Anda, yang membawa permintaan MCP beserta kredensial di dalamnya. Pada lompatan tersebut, sesi TLS mencegah ancaman berikut:

* **Pembacaan dengan token koneksi curian:** Seseorang yang hanya memiliki token koneksi tidak dapat membaca permintaan Anda tetapi dapat mengalihkannya.
* **Pembacaan saat transit:** Sistem yang hanya meneruskan atau mencatat log lompatan ini, seperti CDN, tidak dapat membaca permintaan atau kredensialnya di sana. CDN tetap dapat [membaca data alat pada lompatan pertama](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/security#other-threats-that-remain).
* **Pengiriman ke pelanggan lain:** Kesalahan perutean tidak dapat mengirim permintaan ke proxy pelanggan lain.

### Ancaman peniruan identitas yang tersisa

Sesi TLS tidak menghentikan penyerang yang meniru identitas proxy Anda. Dengan salah satu set kredensial berikut, penyerang dapat menjalankan proxy yang dipercayai Anthropic dan membaca permintaan Anda, termasuk token OAuth:

| Kredensial | Mengapa sudah cukup |
| ----- | ----- |
| Token koneksi dan token setup | Penyerang dapat menambahkan CA miliknya sendiri. |
| Token koneksi dan kunci privat | Kunci tersebut dapat berupa kunci CA Anda atau kunci sertifikat server Anda. |
| Akun Pemilik | Seorang Pemilik (Pemilik atau Pemilik utama) dapat membuat kedua token, sehingga sesi claude.ai miliknya saja sudah cukup. |

CDN yang disusupi dapat mencuri kedua token saat transit atau mencuri sesi claude.ai milik Pemilik. Sesi TLS tidak mencegah CDN tersebut menambahkan CA miliknya sendiri dan menerima permintaan Anda.

<Warning>
  Jika satu jenis token mungkin terekspos, [lakukan respons terhadap kebocoran](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak). Untuk kedua token, kunci privat, atau akun Pemilik, [lakukan respons terhadap penyusupan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise).
</Warning>

### Ancaman lain yang tersisa

Sesi TLS tidak mencegah ancaman berikut:

| Ancaman | Detail |
| ----- | ----- |
| Pembacaan data alat | CDN dapat membaca argumen dan hasil alat antara aplikasi anggota dan Anthropic. |
| Pembacaan kredensial | CDN juga dapat membaca kredensial yang Anda kirim ke Anthropic, seperti token untuk server MCP Anda atau secret klien OAuth. |
| Permintaan yang dibuang | Sistem antara Anthropic dan proxy Anda dapat membuang lalu lintas. |
| Permintaan yang dialihkan | Seseorang yang hanya memiliki token koneksi dapat mengalihkan permintaan ke klien tunnel miliknya sendiri, dan permintaan tersebut dapat gagal. |
| Permintaan yang disisipkan | Sistem antara Anthropic dan proxy Anda dapat mengirim permintaannya sendiri ke proxy, meskipun ada pembatasan akses tunnel. Sesi TLS tidak membuktikan bahwa suatu permintaan berasal dari Anthropic, sehingga setiap server MCP harus mengautentikasi pemanggilnya. |
| Pemanggil di jaringan Anda | Proxy [tidak mengautentikasi pemanggilnya](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/security#require-authentication). |
| Rute tidak terenkripsi | Jika jaringan Anda memerlukan enkripsi setelah proxy, gunakan rute `https://`, yang memerlukan pengaturan CA di [pengaturan proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#proxy-settings). |

## Pemantauan perubahan tunnel

Waspadai CA yang tidak Anda tambahkan, karena Anthropic tidak mengirim email tentang perubahan CA. CA tetap dipercayai setelah Anda mencabut token yang menambahkannya, sampai seorang Pemilik mencabut CA tersebut.

CA yang ditambahkan muncul di halaman tunnel di [**Pengaturan organisasi > Tunnels**](https://claude.ai/admin-settings/tunnels), dan di [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) jika fitur tersebut diaktifkan. Kedua catatan tersebut sampai kepada Anda melalui CDN.

Dengan Compliance API, buat peringatan untuk aktivitas berikut:

| Aktivitas | Perubahan |
| ----- | ----- |
| `tunnel_certificate_added`, `tunnel_certificate_revoked` | CA ditambahkan atau dicabut |
| `tunnel_token_minted`, `tunnel_token_revoked` | Token dari jenis mana pun dibuat atau dicabut |
| `tunnel_archived` | Tunnel diarsipkan |

Jangan hanya mengandalkan peringatan. Setelah setup dan secara terjadwal, periksa CA tunnel:

<Steps>
  <Step title="Cantumkan CA yang digunakan">
    [Cetak sidik jari CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint) dari setiap instalasi tunnel, termasuk yang dihentikan dan yang berbagi klaster atau host. Gunakan nama instalasi dan konteks klaster masing-masing instalasi di Helm atau direktori deployment masing-masing di Docker Compose. Host tambahan menggunakan CA dari host pertamanya.
  </Step>

  <Step title="Bandingkan daftar dengan halaman tunnel">
    Bandingkan sidik jari dengan **Sertifikat** di halaman tunnel.
  </Step>

  <Step title="Tangani CA yang tidak dapat dijelaskan siapa pun">
    Jika tidak ada seorang pun yang dapat menjelaskan CA yang tercantum, bekerja samalah dengan Pemilik untuk mengikuti [Cabut sertifikat yang tidak digunakan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate), yang terlebih dahulu memastikan bahwa CA tersebut bukan CA lama yang masih disajikan oleh suatu instalasi. Jika CA tersebut masih belum dapat dijelaskan setelah pemeriksaan itu, [lakukan juga respons terhadap tunnel MCP yang disusupi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise), bahkan jika Pemilik telah mencabutnya.
  </Step>
</Steps>

## Tanggung jawab bersama

Anthropic bertanggung jawab atas tugas-tugas berikut:

* Membatasi akses tunnel sehingga hanya Anthropic yang dapat mengirim permintaan
* Memvalidasi sertifikat server Anda terhadap CA Anda sebelum mengirim permintaan ke proxy Anda
* Mengirim permintaan Claude hanya ke tunnel yang dimiliki organisasi Anda

Organisasi Anda bertanggung jawab atas semua konten dan lalu lintas yang melewati tunnel Anda serta atas tugas-tugas berikut:

* Mengamankan token koneksi, token setup, dan kunci privat TLS dengan kontrol pengelolaan rahasia Anda
* Mengganti token koneksi, sertifikat server, dan CA tepat waktu, sebagaimana dicantumkan di [Lacak tanggal kedaluwarsa](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#track-expiry-dates)
* Mewajibkan OAuth pada setiap server MCP
* Membatasi setiap server MCP pada alat yang dibutuhkan sesuai tujuannya
* Membatasi akses jaringan ke proxy dan server MCP
* Memberi tahu tim akun Anthropic Anda jika Anda mencurigai adanya penyusupan

## Data tunnel dan kunci enkripsi

Saat klien tunnel terhubung, klien tersebut mengirim data berikut ke Anthropic:

* ID tunnel
* Nama yang Anda berikan untuk rute Anda, seperti `docs`
* Versi klien tunnel dan proxy
* Versi chart, jika Anda melakukan deployment dengan Helm

Jika Anda menggunakan [kunci enkripsi yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/cmek), kunci Anda mengenkripsi nama tunnel dan sertifikat CA yang Anda tambahkan selama kunci tersebut aktif. Kunci Anthropic mengenkripsi data berikut:

* Nama token Anda
* Sidik jari sertifikat
* [URL konektor](https://claude.com/docs/connectors/custom/add-unlisted#add-a-connector-by-url)

Permintaan dan respons MCP mengikuti [cakupan kunci produk Claude](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-enterprise) yang mengirimkannya.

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
