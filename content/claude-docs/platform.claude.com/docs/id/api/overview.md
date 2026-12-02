---
source: platform
url: https://platform.claude.com/docs/id/api/overview
fetched_at: 2026-12-02T02:18:14.112616Z
sha256: 51f9af3f5aa5cb83bcd4e656ad6a07cdfa029b40124a410f34123b6e065ca166
---

---
title: Ikhtisar API
url: https://platform.claude.com/docs/id/api/overview
description: Pahami endpoint yang tersedia pada Claude API, header autentikasi, SDK klien, paginasi, batas laju, dan opsi akses platform cloud.
---

Claude API adalah RESTful API di `https://api.anthropic.com` yang memungkinkan kode Anda sendiri menggunakan model Claude dan Claude Managed Agents. Misalnya, kode Anda dapat mengirim pesan ke Claude atau menjalankan sesi agen di sandbox cloud terkelola.

<Note>
  **Baru mengenal Claude?** Untuk akses model langsung, mulailah dengan [Memulai dengan Claude](https://platform.claude.com/docs/id/get-started) dan [Menggunakan Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages). Untuk infrastruktur agen terkelola, lihat [Memulai dengan Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/quickstart).
</Note>

## Prasyarat

Untuk menggunakan Claude API, Anda memerlukan:

* Sebuah [akun Claude Console](https://platform.claude.com/)
* Cara untuk melakukan autentikasi (lihat [Autentikasi](https://platform.claude.com/docs/id/manage-claude/authentication))

Untuk instruksi penyiapan langkah demi langkah, lihat [Memulai dengan Claude](https://platform.claude.com/docs/id/get-started). Untuk mencoba API di browser Anda terlebih dahulu, gunakan [playground di Claude Console](https://platform.claude.com/playground) (`platform.claude.com/playground`).

## API yang tersedia

Claude API mencakup API berikut:

* **[Messages API](https://platform.claude.com/docs/id/api/messages/create):** Kirim pesan ke Claude untuk interaksi percakapan (`POST /v1/messages`)
* **[Message Batches API](https://platform.claude.com/docs/id/api/messages/batches/create):** Proses permintaan Messages dalam volume besar secara asinkron dengan pengurangan biaya 50 persen (`POST /v1/messages/batches`)
* **[Token Counting API](https://platform.claude.com/docs/id/api/messages/count_tokens):** Hitung token dalam pesan sebelum mengirimnya untuk mengelola biaya dan batas laju (`POST /v1/messages/count_tokens`)
* **[Models API](https://platform.claude.com/docs/id/api/models/list):** Tampilkan daftar model Claude yang tersedia beserta detailnya (`GET /v1/models`)
* **[Files API](https://platform.claude.com/docs/id/api/files/upload):** Unggah dan kelola file untuk digunakan di beberapa panggilan API (`POST /v1/files`, `GET /v1/files`)
* **[Skills API](https://platform.claude.com/docs/id/api/skills/create):** Buat dan kelola skill agen kustom (`POST /v1/skills`, `GET /v1/skills`)

API berikut berada dalam tahap beta:

* **[Agents API](https://platform.claude.com/docs/id/managed-agents/agent-setup):** Tentukan konfigurasi agen yang dapat digunakan kembali dan berversi untuk Claude Managed Agents (`POST /v1/agents`, `GET /v1/agents`)
* **[Sessions API](https://platform.claude.com/docs/id/managed-agents/sessions):** Jalankan sesi agen stateful di sandbox cloud terkelola (`POST /v1/sessions`, `GET /v1/sessions/{id}/events/stream`)
* **[Environments API](https://platform.claude.com/docs/id/managed-agents/environments):** Konfigurasikan template sandbox untuk sesi agen (`POST /v1/environments`, `GET /v1/environments`)

Untuk referensi API lengkap dengan semua endpoint, parameter, dan skema respons, jelajahi halaman referensi API yang tercantum dalam navigasi. Untuk mengakses fitur beta, lihat [Header beta](https://platform.claude.com/docs/id/api/beta-headers).

## Autentikasi

Pilih cara autentikasi berdasarkan tempat kode Anda berjalan:

* **Di komputer Anda sendiri:** [Masuk melalui CLI](https://platform.claude.com/docs/id/manage-claude/authentication#sign-in-with-the-cli) dengan menjalankan `ant auth login`. Untuk permintaan HTTP langsung, bagian tersebut di halaman Autentikasi menunjukkan cara mendapatkan token akses dan mengirimkannya.
* **Di CI atau di server dengan penyedia identitas:** Gunakan [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation). Untuk permintaan HTTP langsung, bagian [Membuat klien SDK](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#construct-the-sdk-client) di halaman tersebut menunjukkan cara mendapatkan token akses dan mengirimkannya.
* **Di tempat lain:** Untuk metode lain, seperti App Attest untuk aplikasi iOS atau macOS atau kunci API pengembang, lihat [Autentikasi](https://platform.claude.com/docs/id/manage-claude/authentication). Untuk membuat kunci, lihat [Dapatkan kunci API Claude Anda](https://platform.claude.com/docs/id/get-api-key).

Untuk mengelola organisasi melalui Admin API atau Compliance API, lihat [Kunci dan token Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api-keys).

Untuk permintaan HTTP langsung yang memanggil Claude, kirim header berikut:

| Header | Nilai | Wajib |
| ----- | ----- | ----- |
| `Authorization` | `Bearer <token>`, di mana `<token>` adalah token akses atau kunci API pengembang | Ya, kecuali `x-api-key` diatur |
| `x-api-key` | Kunci API pengembang. Fallback lama untuk `Authorization`. Token akses tidak dimasukkan ke header ini. | Tidak |
| `anthropic-workspace-id` | ID workspace tempat permintaan dijalankan (misalnya, `wrkspc_01AbCdEfGhJkLmNpQrStUvWx`). Lihat [Memilih workspace](https://platform.claude.com/docs/id/manage-claude/api-keys#select-a-workspace) di halaman kunci API pengembang. | Dengan kunci API pengembang yang dibatasi pada organisasi |
| `anthropic-version` | Versi API (misalnya, `2026-10-21`) | Ya |
| `content-type` | `application/json` | Ya |

Jika Anda menggunakan [SDK klien](https://platform.claude.com/docs/id/api/overview#client-sdks), SDK mengirim header autentikasi, versi, dan content-type untuk Anda. Dengan kunci API pengembang yang dibatasi pada organisasi, teruskan `anthropic-workspace-id` sendiri.

Untuk detail versi API, lihat [Versi API](https://platform.claude.com/docs/id/api/versioning).

Di [platform cloud](https://platform.claude.com/docs/id/api/overview#claude-api-vs-cloud-platforms), gunakan kredensial milik platform tersebut.

## SDK Klien

Anthropic menyediakan SDK resmi yang menyederhanakan integrasi API dengan menangani autentikasi, pemformatan permintaan, penanganan kesalahan, dan lainnya.

**Manfaat:**

* Manajemen header otomatis (autentikasi, `anthropic-version`, `content-type`)
* Penanganan permintaan dan respons yang aman tipe
* Logika percobaan ulang dan penanganan kesalahan bawaan
* Dukungan streaming
* Timeout permintaan dan manajemen koneksi

Untuk daftar SDK klien, lihat [SDK, CLI, dan library](https://platform.claude.com/docs/id/cli-sdks-libraries/overview).

## Claude API dibandingkan platform cloud

Claude tersedia melalui Claude API pihak pertama dan melalui platform cloud. Pilih berdasarkan infrastruktur, ketersediaan fitur, persyaratan kepatuhan, dan preferensi harga Anda.

### Claude API

* **Akses langsung** ke model dan fitur terbaru
* **Penagihan dan dukungan Anthropic**
* **Terbaik untuk:** Integrasi baru, akses fitur penuh, hubungan langsung dengan Anthropic

### API platform cloud

Akses Claude melalui AWS, Google Cloud, atau Microsoft Azure:

* **Terintegrasi** dengan penagihan dan IAM penyedia cloud
* **Ketersediaan fitur bervariasi menurut platform:** Platform yang dioperasikan Anthropic mencakup [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), dan [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry); platform yang dioperasikan mitra mencakup Claude Models on Google Cloud (Google managed) dan Amazon Bedrock. Lihat halaman setiap platform untuk ketersediaan dan waktu fitur.
* **Terbaik untuk:** Komitmen cloud yang sudah ada, persyaratan kepatuhan tertentu, penagihan cloud terkonsolidasi

| Platform | Penyedia | Dokumentasi |
| ----- | ----- | ----- |
| Claude Models on Google Cloud (Google managed) | Google Cloud | [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed) |
| Amazon Bedrock | AWS | [Claude di Amazon Bedrock (`bedrock-mantle`)](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock) dan [Claude di Amazon Bedrock (`bedrock-runtime`)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy) |
| Claude Platform on AWS | AWS (dioperasikan Anthropic) | [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws) |
| Claude Models on Google Cloud (Anthropic managed) | Google Cloud (dioperasikan Anthropic) | [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed) |
| Microsoft Foundry | Microsoft Azure (dioperasikan Anthropic) | [Claude di Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry) |

<Note>
  Claude Managed Agents tersedia melalui Claude API pihak pertama, [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#claude-managed-agents), [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), dan [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed). Untuk ketersediaan fitur di seluruh platform, lihat [Ikhtisar fitur](https://platform.claude.com/docs/id/build-with-claude/overview).
</Note>

## Format permintaan dan respons

### Batas ukuran permintaan

Claude API pihak pertama menerapkan batas ukuran permintaan berikut:

| Endpoint | Ukuran permintaan maksimum |
| ----- | ----- |
| Pesan, Penghitungan token | 128 MB |
| Message Batches API (lihat [Pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing)) | 256 MB |
| [Files API](https://platform.claude.com/docs/id/build-with-claude/files) | 500 MB |
| Sesi, Agen, Lingkungan | 32 MB |

Jika Anda melampaui batas ini, Anda akan menerima kesalahan 413 `request_too_large`.

<Note>
  Platform yang dioperasikan mitra memiliki batas ukuran permintaan sendiri: Bedrock membatasi permintaan hingga 20 MB, dan Claude Models on Google Cloud (Google managed) membatasi permintaan hingga 30 MB. Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), dan Microsoft Foundry mendukung permintaan Messages dan Token Counting hingga 32 MB. Periksa dokumentasi platform Anda untuk nilai terkini.
</Note>

### Header respons

Claude API menyertakan header berikut dalam responsnya:

| Header | Deskripsi |
| ----- | ----- |
| `request-id` | Pengidentifikasi unik global untuk permintaan, seperti `req_018EeWyXxfu5pfWkrYcMdjWG`. Sertakan saat Anda menghubungi dukungan tentang permintaan tertentu. Lihat [ID permintaan](https://platform.claude.com/docs/id/api/errors#request-id). |
| `anthropic-organization-id` | ID organisasi tempat kredensial permintaan tersebut berada. |
| `anthropic-workspace-id` | ID workspace yang dirujuk oleh kredensial permintaan, seperti `wrkspc_01AbCdEfGhJkLmNpQrStUvWx`. |

Header `anthropic-workspace-id` tetap ada bahkan ketika workspace tersebut adalah workspace default organisasi Anda.

Untuk header batas laju, lihat [Header respons](https://platform.claude.com/docs/id/api/rate-limits#response-headers) di Batas laju. Untuk contoh yang membaca header respons berdasarkan nama dengan setiap SDK, lihat [Mengidentifikasi workspace di balik respons API](https://platform.claude.com/docs/id/manage-claude/workspaces#identify-the-workspace-behind-an-api-response) di halaman Workspace.

<Note>
  Claude Platform on AWS menambahkan ID permintaan AWS (`x-amzn-requestid`) di samping header `request-id` standar. Lihat [ID permintaan](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#request-ids) untuk pola penanganan ID ganda.
</Note>

## Paginasi

Endpoint daftar mengembalikan hasil dalam halaman. Setiap respons memuat satu halaman hasil dalam array `data`. Banyak endpoint daftar menggunakan kursor `page` dan `next_page` yang dijelaskan dalam tabel berikut.

| Nama | Lokasi | Deskripsi |
| ----- | ----- | ----- |
| `limit` | Parameter kueri | Jumlah maksimum item yang dikembalikan per halaman. |
| `page` | Parameter kueri | Kursor buram dari respons sebelumnya. Teruskan nilai `next_page` atau `prev_page` di sini untuk mengambil halaman yang berdekatan. |
| `order` | Parameter kueri | Arah pengurutan untuk hasil (`asc` atau `desc`), pada endpoint daftar yang mendukung pengurutan. Kursor `page` hanya valid dengan `order` yang digunakan saat dibuat. |
| `next_page` | Bidang respons | Kursor untuk halaman berikutnya atau `null` jika tidak ada hasil lagi. |
| `prev_page` | Bidang respons | Kursor untuk halaman sebelumnya atau `null` di halaman pertama. Hanya `GET /v1/sessions` yang mengembalikan bidang ini. |

Untuk contoh yang menelusuri halaman maju dan mundur melalui `GET /v1/sessions`, lihat [Mendaftar sesi](https://platform.claude.com/docs/id/managed-agents/session-operations#listing-sessions).

SDK menyediakan iterator paginasi otomatis yang mengikuti `next_page` untuk Anda. Misalnya, `for session in client.beta.sessions.list()` (typescript: `for await (const session of client.beta.sessions.list())`; go: `client.Beta.Sessions.ListAutoPaging()`; java: `client.beta().sessions().list().autoPager()`; csharp: `(await client.Beta.Sessions.List()).Paginate()`; php: `$client->beta->sessions->list()->pagingEachItem()`; ruby: `client.beta.sessions.list.auto_paging_each`) menelusuri setiap sesi. Paginasi otomatis SDK hanya bergerak maju; untuk kembali ke halaman sebelumnya, baca `prev_page` dari respons dan teruskan sendiri sebagai parameter `page`. Lihat [SDK, CLI, dan library](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk detailnya.

<Note>
  Beberapa endpoint daftar menggunakan skema kursor yang berbeda. Message Batches API (lihat [Pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing)), [Models API](https://platform.claude.com/docs/id/api/models/list), dan beberapa endpoint [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api) menerima parameter kueri `after_id` dan `before_id` alih-alih `page`. Responsnya mengembalikan `has_more`, `first_id`, dan `last_id` alih-alih `next_page`. Lihat halaman referensi setiap endpoint untuk field paginasi yang tepat.
</Note>

## Batas laju dan ketersediaan

### Batas laju

API menerapkan batas laju dan batas pengeluaran untuk mencegah penyalahgunaan dan mengelola kapasitas. Batas diatur ke dalam tingkatan penggunaan; organisasi Anda ditempatkan pada tingkatan secara otomatis dan dapat berpindah ke tingkatan yang lebih tinggi seiring waktu. Setiap tingkatan memiliki:

* **Batas pengeluaran:** Biaya bulanan maksimum untuk penggunaan API
* **Batas laju:** Jumlah maksimum permintaan per menit (RPM) dan token per menit (TPM)

Untuk memeriksa atau menaikkan batas Anda:

* **Lihat batas laju:** Buka [Batas laju di Claude Console](https://platform.claude.com/usage/limits).
* **Lihat batas pengeluaran:** Buka [Batas pengeluaran di Claude Console](https://platform.claude.com/settings/spend-limits).
* **Minta batas yang lebih tinggi:** Lihat [Meminta batas yang lebih tinggi](https://platform.claude.com/docs/id/api/rate-limits#requesting-higher-limits).

Untuk informasi terperinci tentang batas, tingkatan, dan algoritma token bucket yang digunakan untuk pembatasan laju, lihat [Batas laju](https://platform.claude.com/docs/id/api/rate-limits).

### Ketersediaan

Claude API tersedia di [banyak negara dan wilayah](https://platform.claude.com/docs/id/api/supported-regions) di seluruh dunia. Periksa halaman wilayah yang didukung untuk mengonfirmasi ketersediaan di lokasi Anda.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Referensi Messages API" icon="book" href="https://platform.claude.com/docs/id/api/messages/create">
    Spesifikasi API lengkap untuk interaksi model langsung
  </Card>

  <Card title="Referensi Claude Managed Agents" icon="brain" href="https://platform.claude.com/docs/id/managed-agents/sessions">
    Endpoint Agen, Sesi, dan Lingkungan
  </Card>

  <Card title="SDK Klien" icon="code" href="https://platform.claude.com/docs/id/cli-sdks-libraries/overview">
    Python, TypeScript, C#, Go, Java, PHP, dan Ruby
  </Card>

  <Card title="Batas laju" icon="gauge" href="https://platform.claude.com/docs/id/api/rate-limits">
    Tingkatan penggunaan, meminta batas yang lebih tinggi, dan algoritma token bucket
  </Card>
</CardGroup>
