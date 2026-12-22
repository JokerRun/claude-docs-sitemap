---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 885ccc7dcc5611f2f1854a016692349959cdff88e8bf8bf2d03fc34ad7f578f1
---

---
title: Referensi konfigurasi
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference
description: Lihat tempat pengaturan server Claude Managed Agents yang di-host sendiri disimpan, dan cari kunci, variabel lingkungan, default, dan tujuan setiap pengaturan.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Halaman ini menunjukkan tempat pengaturan server Claude Managed Agents yang di-host sendiri disimpan, dan mencantumkannya. Untuk menyiapkan fitur, lihat [Single sign-on](https://platform.claude.com/docs/id/managed-agents/self-hosted/configure), [Identitas dan kredensial agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity), dan [Penyedia inferensi](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider).

## Tempat pengaturan disimpan

Server membaca pengaturannya dari satu file YAML, dan kredensialnya dari lingkungannya.

* **Docker Compose:** File tersebut adalah `compose.config.yaml`, di samping `docker-compose.yml` di dalam arsip yang diekstrak.
* **Kubernetes:** File tersebut adalah nilai `server.config` dari Helm chart server. Edit nilai tersebut di file values Anda. Lihat [Menerapkan di Kubernetes](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes).

Jika server menolak pengaturan yang ditunjukkan oleh halaman-halaman yang di-host sendiri, [upgrade server](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade). `cma-server.example.yaml`, di tingkat teratas arsip, memberi anotasi pada kunci-kunci umum.

Kredensial tidak pernah dimasukkan ke dalam file. Server membacanya dari variabel lingkungan, atau dari identitas yang dilekatkan cloud Anda ke host.

### Menerapkan perubahan pada file pengaturan

Setelah Anda mengedit file, restart server Anda dan periksa bahwa server tersebut telah dimulai:

<Tabs>
  <Tab title="Docker Compose">
    1. Dari direktori yang berisi file tersebut, jalankan `docker compose restart cma-server`.
    2. Periksa bahwa `docker compose ps cma-server` menampilkan `healthy`. Restart tetap berhasil meskipun server tidak dapat dimulai.
  </Tab>

  <Tab title="Kubernetes">
    1. Gunakan arsip dari rilis yang terinstal, bukan arsip yang lebih baru. Kecuali values Anda menetapkan `image.tag` atau `image.reference`, chart menerapkan image dari rilisnya sendiri. Oleh karena itu, arsip yang lebih baru dapat meng-upgrade server dan database Anda tanpa cadangan yang diwajibkan oleh [Meningkatkan Claude Managed Agents yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade). Helm juga dapat menghapus file values atau nilai `--set` apa pun yang tidak Anda sertakan. Dari direktori teratas arsip, jalankan `helm upgrade cma-server kubernetes/server/chart --namespace cma-server --wait` dengan setiap file values dan nilai `--set` yang digunakan server Anda saat ini.
    2. Restart server dengan `kubectl -n cma-server rollout restart deployment -l anthropic.com/role=server`.
    3. Periksa hasilnya dengan `kubectl -n cma-server rollout status deployment -l anthropic.com/role=server --timeout=5m`, dan segera perbaiki kegagalan. Jika server baru tidak dapat dimulai, server lama mempertahankan pengaturan lama hanya sampai server tersebut di-restart.
  </Tab>
</Tabs>

### Meneruskan kredensial ke stack Compose

Kecuali sebuah halaman menyatakan demikian, jangan tetapkan variabel untuk pengaturan yang seharusnya berada di file pengaturan. Jika file bergantung pada pengaturan tersebut, `docker compose up` dapat gagal dan membuat server tidak berjalan.

Di stack Compose, container server hanya menerima variabel yang ada di daftar `environment:` dari layanan `cma-server` di `docker-compose.yml`. Untuk meneruskan variabel lain:

1. Tambahkan namanya ke daftar tersebut, dan tetapkan nilainya di `.env`.
2. Jika kredensial berupa file, letakkan file tersebut di samping `docker-compose.yml`, dan tambahkan baris seperti `- ./gcp-key.json:/etc/cma-server/gcp-key.json:ro` ke daftar `x-server-mounts` di `docker-compose.yml`. Path setelah titik dua pertama adalah path file di dalam container. Gunakan path tersebut sebagai nilai variabel di `.env`, atau sebagai nilai pengaturan yang menyebutkan file tersebut.
3. Jalankan `docker compose up -d`. Restart tidak membaca ulang `.env`.

Upgrade menggantikan `docker-compose.yml`, jadi ulangi pengeditan ini di file rilis baru sebelum Anda memulai stack-nya.

## Cara membaca tabel

Setiap pengaturan memiliki kunci di [file pengaturan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#where-settings-go), dan sebagian besar pengaturan juga memiliki “environment variable” (variabel lingkungan). Variabel menimpa file, dan file menimpa default. Server tidak akan dimulai jika file pengaturannya memiliki kunci yang tidak dikenal, dan pesan kesalahannya menyebutkan lokasi kunci tersebut.

* **Kunci:** Setiap titik dalam kunci adalah satu tingkat penyarangan di dalam file. Misalnya, `server.addr` adalah kunci `addr` di bagian `server`.
* **Variabel:** Nama variabel adalah `CMA_` lalu kunci dalam huruf kapital, dengan dua garis bawah sebagai pengganti setiap titik.
* **Hanya file:** Pengaturan tidak memiliki variabel.
* **Hanya lingkungan:** Server tidak akan dimulai jika pengaturan ada di dalam file.
* **Hanya `bedrock`, dan label serupa:** Pengaturan hanya berfungsi dengan penyedia, store, atau pengelola rahasia tersebut. Jika Anda menetapkannya saat menggunakan yang lain, server tidak akan dimulai.
* **Daftar:** Daftar adalah daftar YAML di dalam file, dan string yang dipisahkan koma di dalam variabel.
* **Durasi:** Durasi adalah angka dengan satuan, seperti `30s`, `5m`, atau `1h`.
* **Bilangan bulat:** Bilangan bulat adalah digit biasa, tanpa tanda, nol di depan, atau garis bawah.
* **Teks:** Di dalam file, beri tanda kutip pada teks yang terlihat seperti angka atau boolean, seperti `"0123"`. Jika tidak, server mungkin tidak akan dimulai, atau Helm mungkin mengubah nilainya tanpa pesan kesalahan.

Saat startup, server mencatat di log pengaturan yang Anda tetapkan dan sebagian besar default, masing-masing beserta asal nilainya, seperti `server.addr=0.0.0.0:8400 (file)`. Server mencatat `***` sebagai pengganti rahasia.

## Server dan logging

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `server.addr`<br />`CMA_SERVER__ADDR` | `127.0.0.1:8400` | Alamat tempat server mendengarkan. |
| `server.api_key`<br />`CMA_SERVER__API_KEY` | Tidak ada | [Kunci API server](https://platform.claude.com/docs/id/managed-agents/self-hosted#the-three-credentials). Wajib dengan `store.backend: postgres`, kecuali `auth.refuse_server_api_key` bernilai `true`. Dengan `memory`, jika Anda tidak menetapkan kunci, server membuatnya, menyimpannya di sebuah file, dan mencatat path file tersebut di log. |
| `server.id_marker`<br />`CMA_SERVER__ID_MARKER` | `local` | Apa yang mengikuti prefiks di setiap ID yang dibuat server. `local` menghasilkan `sesn_local_01…`, dan `none` menghasilkan `sesn_01…`, seperti pada layanan yang di-host. |
| `server.shutdown_delay`<br />`CMA_SERVER__SHUTDOWN_DELAY` | `0s` | Berapa lama server tetap melayani setelah sinyal berhenti, sementara probe kesiapannya menjawab `not_ready`. Maksimumnya adalah `5m`. |
| `server.max_connections`<br />`CMA_SERVER__MAX_CONNECTIONS` | `0` | Jumlah koneksi terbanyak yang dibuka server sekaligus pada `server.addr`. `0` berarti tanpa batas. Saat mencapai batas, koneksi baru menunggu hingga koneksi lain ditutup atau kliennya menyerah. Event stream, poll worker, dan probe kesehatan semuanya dihitung. Di Kubernetes, kubelet me-restart pod yang probe-nya menunggu terlalu lama. |
| `logging.format`<br />`CMA_LOGGING__FORMAT` | `text` | Format log, `text` atau `json`. |
| `logging.level`<br />`CMA_LOGGING__LEVEL` | `info` | Tingkat terendah yang dicatat server di log. Nilainya adalah `debug`, `info`, `warn`, dan `error`. |
| `logging.errors`<br />`CMA_LOGGING__ERRORS` | `false` | Apakah log menyertakan pesan kesalahan dari respons `4xx` dan `5xx`. Sebuah pesan dapat mengutip nilai yang dikirim klien. |
| `health.check_interval`<br />`CMA_HEALTH__CHECK_INTERVAL` | `60s` | Seberapa sering server memeriksa kredensial inferensinya untuk probe kesiapan. Minimumnya adalah `5s`. |
| `health.upstream_affects_readiness`<br />`CMA_HEALTH__UPSTREAM_AFFECTS_READINESS` | `true` | Apakah probe kesiapan menjawab `503` selama penyedia inferensi menolak kredensial server. |

## Database

Setiap pengaturan dalam tabel ini kecuali `store.backend` hanya berlaku dengan `store.backend: postgres`.

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `store.backend`<br />`CMA_STORE__BACKEND` | `memory` | Tempat server menyimpan datanya. Nilainya adalah `memory`, yang terhapus saat restart, dan `postgres`. |
| `store.database_url`<br />`CMA_STORE__DATABASE_URL` | Tidak ada | String koneksi PostgreSQL. Wajib dengan `postgres`. Jika Anda menulisnya sendiri, ikuti [aturan string koneksi](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#database-connections). |
| `store.control_database_url`<br />`CMA_STORE__CONTROL_DATABASE_URL` | Nilai dari `store.database_url` | String koneksi untuk koneksi pemeliharaan milik server sendiri, seperti heartbeat-nya. |
| `store.listen_database_url`<br />`CMA_STORE__LISTEN_DATABASE_URL` | Nilai dari `store.database_url` | String koneksi untuk satu koneksi tempat server mendengarkan notifikasi. Connection pooler dalam mode transaksi tidak dapat membawa koneksi tersebut. |
| `store.migrate_database_url`<br />`CMA_STORE__MIGRATE_DATABASE_URL` | Nilai dari `store.database_url` | String koneksi yang digunakan perintah `migrate` server. Connection pooler dalam mode transaksi tidak dapat membawa koneksi tersebut. |
| `store.migrate_grant_to`<br />`CMA_STORE__MIGRATE_GRANT_TO` | Tidak ada | Peran database yang digunakan server Anda jika peran lain menjalankan `migrate`. Setiap migrasi memberikan hak akses yang diperlukan kepada peran server Anda. Di Kubernetes, tetapkan `migrate.grantTo` milik chart sebagai gantinya. |
| `store.pool_max_conns`<br />`CMA_STORE__POOL_MAX_CONNS` | `24` | Jumlah koneksi database terbanyak yang dibuka pool satu server. Minimumnya adalah `4`. |
| `store.event_poll_interval`<br />`CMA_STORE__EVENT_POLL_INTERVAL` | `25ms` | Seberapa sering setiap server meminta event terbaru kepada database untuk sesi yang sedang di-streaming oleh kliennya. Event yang dicatat oleh server lain menunggu paling lama sekitar selama durasi ini untuk mencapai stream. |
| `store.credentials_encryption_key`<br />`CMA_STORE__CREDENTIALS_ENCRYPTION_KEY`<br />Hanya lingkungan | Tidak ada | Kunci yang mengenkripsi kredensial tersimpan di database, sebagai 32 byte acak dalam base64. Instalasi Docker Compose dan Kubernetes menetapkannya. Server tidak akan dimulai tanpanya, kecuali `store.allow_unencrypted_credentials` bernilai `true`. |
| `store.allow_unencrypted_credentials`<br />`CMA_STORE__ALLOW_UNENCRYPTED_CREDENTIALS` | `false` | Apakah server dapat dimulai tanpa `store.credentials_encryption_key`. Tanpa kunci tersebut, server menyimpan kredensial di database dalam teks biasa. Beberapa deployment [selalu memerlukan kunci tersebut](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#encryption-key). |
| `store.credentials_encryption_keys_retiring`<br />`CMA_STORE__CREDENTIALS_ENCRYPTION_KEYS_RETIRING`<br />Hanya lingkungan | Tidak ada | Kunci enkripsi sebelumnya yang masih dapat digunakan server untuk mendekripsi selama rotasi kunci. Pengaturan ini memerlukan `store.credentials_encryption_key`. |

### Kunci enkripsi

Jika Anda kehilangan atau menimpa satu-satunya salinan kunci enkripsi Anda, Anda kehilangan kredensial yang dienkripsinya. Bahkan dengan `store.allow_unencrypted_credentials`, Anda memerlukan kunci dalam kasus berikut:

* Database pernah memiliki kunci.
* Anda menggunakan Docker Compose.
* Anda menetapkan `git.allowed_hostnames`.
* Anda menyimpan [kredensial OAuth](https://platform.claude.com/docs/id/managed-agents/self-hosted/mcp-servers#oauth) tanpa pengelola rahasia.

Di Kubernetes, Secret yang menyimpan kunci-kunci server Anda harus memiliki entri `CMA_STORE__CREDENTIALS_ENCRYPTION_KEY`, bahkan entri yang kosong.

## Penyedia inferensi

Untuk menyiapkan penyedia, lihat [Penyedia inferensi](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider).

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `inference.provider`<br />`CMA_INFERENCE__PROVIDER` | `anthropic` | Tempat server mengirim panggilan model. Nilainya adalah `anthropic`, `bedrock`, `vertex`, `foundry`, dan `gateway`. |
| `inference.headers`<br />Hanya file | Tidak ada | Header permintaan yang ditambahkan server ke setiap panggilan model, sebagai map dari nama header ke nilai. Beri tanda kutip pada setiap nilai tetap. Server menolak untuk dimulai pada nilai tanpa tanda kutip yang tidak dibaca YAML sebagai teks, seperti `true` atau `0042`. Nilai juga dapat [mengidentifikasi panggilan atau sesinya](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#request-headers). |
| `inference.model_fallback`<br />`CMA_INFERENCE__MODEL_FALLBACK` | `true` | Hanya `anthropic`. Apakah panggilan model meminta [fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback). Panggilan tersebut membawa field `fallbacks` dan header `anthropic-beta: server-side-fallback-2026-07-01`. Proxy yang Anda sebutkan di `ANTHROPIC_BASE_URL` mungkin menolak field atau header tersebut. Jika proxy menjawab dengan `400` atau `422`, server mengirim panggilan tersebut lagi tanpa keduanya. |
| `inference.metadata.user_id`<br />`CMA_INFERENCE__METADATA__USER_ID` | Tidak ada | Hanya `anthropic` dan `foundry`, atau `gateway` dengan `format: anthropic-messages`. Satu pengidentifikasi yang dikirim server sebagai `metadata.user_id` bersama setiap panggilan model. Log startup mencetaknya. Tanpa pengaturan ini, server mengirim label `cma-server`. Anda tidak dapat menonaktifkan `metadata.user_id`. Jika penyedia atau proxy menolaknya, setiap panggilan model akan gagal. Lihat [Apa yang keluar dari jaringan Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted-data-and-access#what-leaves-your-network). |

### Header permintaan

Untuk mengukur penggunaan berdasarkan agen atau orang, tulis nilai di `inference.headers` sebagai `{ from: <source> }`. Sumbernya mencakup yang berikut:

| Sumber | Nilai |
| ----- | ----- |
| `request_id` | ID panggilan model |
| `session_id` | ID sesi |
| `agent_id` | ID agen sesi, bahkan pada panggilan subagen |
| `environment_id` | ID environment sesi |
| `creator_subject` | Subjek single sign-on dari pembuat sesi (`server` untuk kunci API server) |
| `creator_issuer` | `issuer_url` dari penyedia identitas pembuat (`cma` untuk kunci API server) |

Kedua sumber pembuat ditujukan untuk pengukuran di gateway model Anda sendiri, bukan untuk memberikan akses. Server menghilangkannya dari panggilan ke hostname milik penyedia inferensi itu sendiri. Subjek dapat berupa alamat email, jadi minta gateway model Anda menghapus kedua header tersebut sebelum meneruskan panggilan.

### Thinking sebelumnya

Server dapat mengirim kembali thinking sebelumnya dari suatu model bersama setiap panggilan sehingga model [mempertahankan penalarannya](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#outcomes).

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `inference.thinking_binding`<br />`CMA_INFERENCE__THINKING_BINDING` | `true` (`false` dengan `gateway`) | Hanya `anthropic` dan `bedrock`, atau `gateway` dengan `format: anthropic-messages`. Apakah server mengirim field `thinking.block_binding` dan beta `thinking-binding-controls-2026-08-01`. |

Jika pengaturan ini nonaktif atau tidak tersedia, [model yang menghilangkan teks thinking secara default](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#display-defaults-by-model) kehilangan penalaran sebelumnya tanpa pesan kesalahan.

Ubah default dalam kasus berikut:

* **Gateway model Anda [meneruskan field dan beta tersebut](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider#model-gateway):** Aktifkan pengaturan untuk penyedia `gateway`.
* **Giliran gagal karena penyedia atau gateway model Anda menolak field atau beta tersebut:** Nonaktifkan pengaturan. Beberapa penolakan tidak menggagalkan giliran, karena server mengirim ulang panggilan tanpa field dan beta tersebut.

### Penyedia cloud

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `inference.region`<br />`CMA_INFERENCE__REGION` | Tidak ada | Hanya `bedrock` dan `vertex`. AWS Region, atau lokasi di Google Cloud’s Agent Platform. Wajib dengan `vertex`. Tanpanya, `bedrock` menggunakan Region yang ditemukan oleh rantai default AWS SDK. |
| `inference.project_id`<br />`CMA_INFERENCE__PROJECT_ID` | Tidak ada | Hanya `vertex`. Proyek Google Cloud tempat panggilan dilakukan. Wajib kecuali kredensial Google menyebutkan sebuah proyek. |
| `inference.api`<br />`CMA_INFERENCE__API` | `invoke_model` | Hanya `bedrock`. API Amazon Bedrock yang membawa panggilan, `invoke_model` atau `messages`. `messages` adalah endpoint yang dijelaskan di [Claude di Amazon Bedrock (`bedrock-mantle`)](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock). Dengannya, peran AWS server memerlukan `bedrock-mantle:CreateInference` sebagai pengganti `bedrock:InvokeModel` dan `bedrock:InvokeModelWithResponseStream`. |
| `inference.list_models`<br />`CMA_INFERENCE__LIST_MODELS` | `true` | Hanya `bedrock`. Apakah server membaca daftar model Claude dari Amazon Bedrock. Dengan daftar tersebut, agen dapat menggunakan model yang dirilis setelah rilis server Anda. |
| `inference.model_id_prefix`<br />`CMA_INFERENCE__MODEL_ID_PREFIX` | `us.anthropic.` | Hanya `bedrock`. Teks yang ditempatkan server sebelum setiap ID model. Dengan `inference.api: messages`, defaultnya adalah `anthropic.`. |
| `inference.model_id_overrides`<br />Hanya file | Tidak ada | Hanya `bedrock`, `vertex`, dan `foundry`. Map dari ID model ke ID persis yang diharapkan penyedia. Dengan `foundry`, ID tersebut adalah nama deployment. |
| `inference.foundry.resource`<br />`CMA_INFERENCE__FOUNDRY__RESOURCE` | Tidak ada | Hanya `foundry`. Nama resource Foundry. Tetapkan ini atau `inference.foundry.base_url`, bukan keduanya. |
| `inference.foundry.base_url`<br />`CMA_INFERENCE__FOUNDRY__BASE_URL` | Tidak ada | Hanya `foundry`. Secara default, panggilan dikirim ke `https://<resource>.services.ai.azure.com/anthropic`. Untuk menjangkau resource di alamat lain, seperti proxy, tetapkan URL tersebut di sini sebagai gantinya. URL tersebut diakhiri dengan `/anthropic`. |

### Gateway model

Pengaturan ini hanya berlaku dengan `inference.provider: gateway`. Lihat [Model gateway](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider#model-gateway).

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `inference.gateway.url`<br />`CMA_INFERENCE__GATEWAY__URL` | Tidak ada | Wajib. URL yang menerima panggilan model. Dengan `bedrock-invoke` dan `vertex-raw-predict`, `{model}` menandai tempat ID model ditempatkan. Dengan `vertex-raw-predict`, URL harus diakhiri dengan `/{model}:rawPredict`. |
| `inference.gateway.format`<br />`CMA_INFERENCE__GATEWAY__FORMAT` | Tidak ada | Wajib. Format permintaan yang diterima gateway: `bedrock-invoke`, `anthropic-messages`, atau `vertex-raw-predict`. |
| `inference.gateway.model_map`<br />Hanya file | Tidak ada | Wajib. Map dari setiap ID model yang dapat disebutkan agen ke ID yang diharapkan gateway. Beri tanda kutip pada setiap nilai, seperti untuk `inference.headers`. |
| `inference.gateway.streaming`<br />`CMA_INFERENCE__GATEWAY__STREAMING` | `true` dengan `anthropic-messages` dan `false` dengan format lain | Apakah server mengirim panggilan streaming dari format tersebut, sehingga balasan tiba saat model menghasilkannya. Dengan `bedrock-invoke`, panggilan tersebut dikirim ke URL yang sama dengan tambahan `-with-response-stream` di akhirnya. Dengan `vertex-raw-predict`, panggilan tersebut dikirim ke URL yang sama dengan `:streamRawPredict` sebagai pengganti `:rawPredict`. Biarkan `:rawPredict` tetap di `inference.gateway.url`. |
| `inference.credentials.supplier`<br />`CMA_INFERENCE__CREDENTIALS__SUPPLIER` | Tidak ada | Wajib. Asal kredensial gateway. `env` berarti satu kunci berumur panjang, `oauth_exchange` berarti token berumur pendek, dan `azure` berarti token Microsoft Entra ID yang diterbitkan untuk identitas Azure milik server sendiri. |
| `inference.credentials.env.var`<br />`CMA_INFERENCE__CREDENTIALS__ENV__VAR` | Tidak ada | Wajib dengan `env`. Nama variabel lingkungan yang menyimpan kunci. |
| `inference.credentials.azure.scope`<br />`CMA_INFERENCE__CREDENTIALS__AZURE__SCOPE` | Tidak ada | Wajib dengan `azure`. Cakupan yang digunakan server untuk meminta token: URI ID aplikasi atau ID aplikasi dari pendaftaran aplikasi gateway Anda, diikuti dengan `/.default`. |
| `inference.credentials.send_as.header`<br />`CMA_INFERENCE__CREDENTIALS__SEND_AS__HEADER` | `Authorization` | Header permintaan yang membawa kredensial. |
| `inference.credentials.send_as.scheme`<br />`CMA_INFERENCE__CREDENTIALS__SEND_AS__SCHEME` | `Bearer` | Kata yang mendahului kredensial di dalam header. Pada header apa pun selain `Authorization`, defaultnya adalah tanpa skema. |
| `inference.credentials.renew_before`<br />`CMA_INFERENCE__CREDENTIALS__RENEW_BEFORE` | `90s` | Dengan `oauth_exchange`, seberapa awal server mengganti token. Server berhenti menggunakan token dalam cache selama durasi ini sebelum token kedaluwarsa, dan memperoleh token lain untuk panggilan model berikutnya. Jaga nilai ini tetap di bawah masa berlaku token Anda. Server menolak token apa pun yang berlaku kurang dari nilai ini. |

### Token gateway berumur pendek

Pengaturan ini hanya berlaku dengan `inference.credentials.supplier: oauth_exchange`. Lihat [Token berumur pendek](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider#short-lived-tokens). Pengaturan `exchange` bersifat opsional sebagai satu kelompok. Tanpanya, server mengirim ke gateway apa yang dikembalikan callback.

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `inference.credentials.assertion.url`<br />`CMA_INFERENCE__CREDENTIALS__ASSERTION__URL` | Tidak ada | Wajib. URL callback HTTP yang mengembalikan assertion yang ditandatangani. |
| `inference.credentials.assertion.auth.type`<br />`CMA_INFERENCE__CREDENTIALS__ASSERTION__AUTH__TYPE` | Tidak ada | Wajib. Cara server mengautentikasi ke callback, `mtls` atau `bearer_file`. |
| `inference.credentials.assertion.auth.cert_file`<br />`CMA_INFERENCE__CREDENTIALS__ASSERTION__AUTH__CERT_FILE` | Tidak ada | Wajib dengan `mtls`. Path sertifikat klien milik server. |
| `inference.credentials.assertion.auth.key_file`<br />`CMA_INFERENCE__CREDENTIALS__ASSERTION__AUTH__KEY_FILE` | Tidak ada | Wajib dengan `mtls`. Path kunci privat sertifikat klien. |
| `inference.credentials.assertion.auth.token_file`<br />`CMA_INFERENCE__CREDENTIALS__ASSERTION__AUTH__TOKEN_FILE` | Tidak ada | Wajib dengan `bearer_file`. Path file yang menyimpan bearer token. |
| `inference.credentials.assertion.auth.ca_file`<br />`CMA_INFERENCE__CREDENTIALS__ASSERTION__AUTH__CA_FILE` | Tidak ada | Path file PEM berisi otoritas sertifikat yang dipercaya server untuk callback. |
| `inference.credentials.assertion.forward_metadata`<br />`CMA_INFERENCE__CREDENTIALS__ASSERTION__FORWARD_METADATA` | Tidak ada | Kunci metadata sesi yang nilainya dikirim server ke callback. Nilai tersebut tiba sebagai `session.metadata` di body permintaan. Nilainya adalah apa pun yang ditulis pemanggil API, jadi periksa nilai tersebut terhadap catatan Anda sendiri. |
| `inference.credentials.exchange.token_url`<br />`CMA_INFERENCE__CREDENTIALS__EXCHANGE__TOKEN_URL` | Tidak ada | Wajib untuk pertukaran. Endpoint token OAuth tempat server menukar assertion dengan token. |
| `inference.credentials.exchange.grant_type`<br />`CMA_INFERENCE__CREDENTIALS__EXCHANGE__GRANT_TYPE` | Tidak ada | Wajib untuk pertukaran. `grant_type` yang dikirim server, seperti `urn:ietf:params:oauth:grant-type:jwt-bearer`. |
| `inference.credentials.exchange.client_id`<br />`CMA_INFERENCE__CREDENTIALS__EXCHANGE__CLIENT_ID` | Tidak ada | Wajib dengan `exchange.auth`. ID klien OAuth milik server. |
| `inference.credentials.exchange.scope`<br />`CMA_INFERENCE__CREDENTIALS__EXCHANGE__SCOPE` | Tidak ada | Cakupan yang diminta server, dipisahkan dengan spasi. |
| `inference.credentials.exchange.params`<br />Hanya file | Tidak ada | Hingga 16 parameter permintaan tambahan, sebagai map dari nama parameter ke nilai. |
| `inference.credentials.exchange.auth.type`<br />`CMA_INFERENCE__CREDENTIALS__EXCHANGE__AUTH__TYPE` | Tidak ada | Cara server mengautentikasi ke endpoint token. Untuk client secret, gunakan `client_secret_basic` atau `client_secret_post`. |
| `inference.credentials.exchange.auth.secret_file`<br />`CMA_INFERENCE__CREDENTIALS__EXCHANGE__AUTH__SECRET_FILE` | Tidak ada | Wajib dengan `client_secret_basic` atau `client_secret_post`. Path file yang menyimpan client secret. |
| `inference.credentials.exchange.encoding`<br />`CMA_INFERENCE__CREDENTIALS__EXCHANGE__ENCODING` | `form` | Cara server mengenkode permintaan pertukaran, `form` atau `multipart`. |
| `inference.credentials.exchange.expiry`<br />`CMA_INFERENCE__CREDENTIALS__EXCHANGE__EXPIRY` | `expires_in` | Tempat server membaca masa berlaku token. `expires_in` berarti yang lebih awal antara `expires_in` dari respons dan klaim `exp` token. `jwt_exp` berarti hanya klaim `exp`. |
| `inference.credentials.exchange.headers`<br />Hanya file | Tidak ada | Header permintaan tambahan untuk endpoint token, sebagai map dari nama header ke nilai. Beri tanda kutip pada setiap nilai, seperti untuk `inference.headers`. |
| `inference.credentials.exchange.ca_file`<br />`CMA_INFERENCE__CREDENTIALS__EXCHANGE__CA_FILE` | Tidak ada | Path file PEM berisi otoritas sertifikat yang dipercaya server untuk endpoint token. |

## Single sign-on

Untuk menyiapkan proses masuk, lihat [Single sign-on](https://platform.claude.com/docs/id/managed-agents/self-hosted/configure).

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `auth.issuers`<br />Hanya file | Tidak ada | Penerbit OpenID Connect yang tokennya diterima server. Lihat [Entri penerbit](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#issuer-entries). |
| `auth.refuse_server_api_key`<br />Hanya file | `false` | Apakah server menolak kunci API server di setiap rute. `true` memerlukan setidaknya satu penerbit. Setiap perintah CLI admin yang menggunakan kunci tersebut kemudian akan gagal. |

### Entri penerbit

Setiap entri `auth.issuers` menerima field berikut:

| Field | Default | Deskripsi |
| ----- | ----- | ----- |
| `name` | Tidak ada | Wajib. Label untuk penerbit di baris log. Server juga mencatatnya sebagai bagian dari pembuat setiap resource. |
| `issuer_url` | Tidak ada | Wajib. URL penerbit, persis seperti di klaim `iss` pada token-tokennya. Server mengambil kunci penandatanganan dari host ini dan dari host `jwks_uri` yang disebutkan dalam dokumen discovery penerbit. Jika jaringan Anda membatasi koneksi keluar, izinkan kedua host tersebut. |
| `audiences` | Tidak ada | Wajib. Nilai yang dapat dibawa oleh klaim `aud` token. Untuk menerima token yang sudah dimiliki sebuah aplikasi, cantumkan ID kliennya. Lakukan ini hanya jika token-tokennya tidak dikirim ke tempat lain, karena server menerimanya dari siapa pun yang memegangnya. |
| `roles` | Tidak ada | Daftar pasangan `group` dan `role`. Grup cocok secara persis, atau sebagai pola dengan `*` mewakili rangkaian karakter apa pun dan `?` mewakili satu karakter. Peran adalah `admin`, `developer`, atau `user`. Peran tertinggi yang cocok yang berlaku. Tetapkan `roles`, `default_role`, atau keduanya. |
| `default_role` | Tidak ada | Peran pemanggil yang grupnya tidak cocok dengan entri `roles` mana pun. Tetapkan hanya jika setiap orang yang dapat memperoleh token untuk audience ini seharusnya memiliki akses. |
| `subject_claim` | `sub` | Klaim yang mengidentifikasi pemanggil. Nama yang diawali dengan `/` adalah JSON Pointer ke dalam klaim bersarang. |
| `stable_subject` | `false` | Hanya berlaku jika `subject_claim` menyebutkan klaim selain `sub` atau `oid`. Tetapkan `true` untuk mengonfirmasi bahwa penyedia Anda tidak pernah mengubah nilai klaim tersebut milik seseorang dan tidak pernah memberikannya kepada orang lain. Server tidak memeriksa hal ini. Dengan `false`, [token agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#agent-identity) menghilangkan klaim `actor_sub` dan `actor_iss`. |
| `groups_claim` | `groups` | Klaim yang mencantumkan grup pemanggil. Nama yang diawali dengan `/` adalah JSON Pointer ke dalam klaim bersarang. |
| `jwks_file` | Tidak ada | Path file JSON Web Key Set. Server membaca kunci penandatanganan darinya dan tidak pernah menghubungi penerbit. |
| `login_client_id` | Tidak ada | ID klien aplikasi yang digunakan oleh [login terminal](https://platform.claude.com/docs/id/managed-agents/self-hosted/configure#let-developers-log-in-from-a-terminal). Hanya satu penerbit yang dapat menetapkannya. |
| `login_scopes` | `[openid]` | Cakupan yang diminta oleh login. Field ini memerlukan `login_client_id`. |

## Pengelola rahasia

Untuk menyiapkan store, lihat [Pengelola rahasia](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#secret-manager).

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `secret_store.type`<br />`CMA_SECRET_STORE__TYPE` | Tidak ada | Pengelola rahasia yang menyimpan kredensial vault. Nilainya adalah `aws_secrets_manager`, `gcp_secret_manager`, `azure_key_vault`, dan `hashicorp_vault`. Tanpanya, kredensial vault tetap berada di database. |
| `secret_store.prefix`<br />`CMA_SECRET_STORE__PREFIX` | Tidak ada | Wajib dengan `secret_store.type`. Awal nama setiap rahasia yang dibuat server. Awalan ini harus diakhiri dengan `/` untuk `aws_secrets_manager` dan `hashicorp_vault`, dengan `-` atau `_` untuk `gcp_secret_manager`, dan dengan `-` untuk `azure_key_vault`. |
| `secret_store.region`<br />`CMA_SECRET_STORE__REGION` | Tidak ada | Hanya `aws_secrets_manager`, dan wajib di sana. AWS Region yang menyimpan rahasia. |
| `secret_store.project`<br />`CMA_SECRET_STORE__PROJECT` | Tidak ada | Hanya `gcp_secret_manager`, dan wajib di sana. ID proyek Google Cloud yang menyimpan rahasia. |
| `secret_store.vault_url`<br />`CMA_SECRET_STORE__VAULT_URL` | Tidak ada | Hanya `azure_key_vault`, dan wajib di sana. URL key vault, seperti `https://my-vault.vault.azure.net`. |

### HashiCorp Vault

Pengaturan ini hanya berlaku dengan `secret_store.type: hashicorp_vault`. Tetapkan tepat satu metode login: `token_file`, `kubernetes`, atau `approle`.

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `secret_store.address`<br />`CMA_SECRET_STORE__ADDRESS` | Tidak ada | Wajib. URL `https://` server Vault. |
| `secret_store.namespace`<br />`CMA_SECRET_STORE__NAMESPACE` | Tidak ada | Namespace Vault Enterprise yang menampung mount dan metode login. |
| `secret_store.mount`<br />`CMA_SECRET_STORE__MOUNT` | `secret` | Path mesin rahasia KV versi 2. |
| `secret_store.ca_cert_file`<br />`CMA_SECRET_STORE__CA_CERT_FILE` | Tidak ada | Path file PEM berisi otoritas sertifikat yang menandatangani sertifikat Vault. |
| `secret_store.token_file`<br />`CMA_SECRET_STORE__TOKEN_FILE` | Tidak ada | Path file berisi token Vault yang dijaga tetap terbaru oleh proses lain, seperti Vault Agent. |
| `secret_store.kubernetes.role`<br />`CMA_SECRET_STORE__KUBERNETES__ROLE` | Tidak ada | Wajib dengan `kubernetes`. Peran Vault yang digunakan server untuk login. Ikat peran tersebut ke service account server. |
| `secret_store.kubernetes.mount_path`<br />`CMA_SECRET_STORE__KUBERNETES__MOUNT_PATH` | `kubernetes` | Tempat Vault memasang metode login Kubernetes. |
| `secret_store.kubernetes.service_account_token_file`<br />`CMA_SECRET_STORE__KUBERNETES__SERVICE_ACCOUNT_TOKEN_FILE` | `/var/run/secrets/kubernetes.io/serviceaccount/token` | Path token service account yang diberikan server pada setiap login. |
| `secret_store.approle.role_id`<br />`CMA_SECRET_STORE__APPROLE__ROLE_ID` | Tidak ada | Wajib dengan `approle`. ID peran AppRole yang digunakan server untuk login. |
| `secret_store.approle.secret_id_file`<br />`CMA_SECRET_STORE__APPROLE__SECRET_ID_FILE` | Tidak ada | Wajib dengan `approle`. Path file berisi `secret_id` peran tersebut. |
| `secret_store.approle.mount_path`<br />`CMA_SECRET_STORE__APPROLE__MOUNT_PATH` | `approle` | Tempat Vault memasang metode login AppRole. |

## Identitas agen

Untuk menyiapkan token agen, lihat [Identitas agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#agent-identity). Pengaturan apa pun dalam tabel ini mengaktifkan fitur tersebut. Server kemudian memerlukan `agent_identity.issuer` dan tepat satu tempat untuk kunci penandatanganan: `key_file`, `key_secret`, atau `kms_key`.

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `agent_identity.issuer`<br />`CMA_AGENT_IDENTITY__ISSUER` | Tidak ada | URL `https://` yang dibawa token agen sebagai klaim `iss`-nya. |
| `agent_identity.key_file`<br />`CMA_AGENT_IDENTITY__KEY_FILE` | Tidak ada | Path kunci privat PEM yang menandatangani token. |
| `agent_identity.key_secret`<br />`CMA_AGENT_IDENTITY__KEY_SECRET` | Tidak ada | Nama rahasia yang menyimpan kunci privat PEM di pengelola rahasia Anda, tanpa `secret_store.prefix`. |
| `agent_identity.kms_key.provider`<br />`CMA_AGENT_IDENTITY__KMS_KEY__PROVIDER` | Tidak ada | Layanan manajemen kunci yang menyimpan kunci penandatanganan, `aws_kms` atau `gcp_kms`. |
| `agent_identity.kms_key.key`<br />`CMA_AGENT_IDENTITY__KMS_KEY__KEY` | Tidak ada | Wajib dengan `kms_key.provider`. ARN kunci untuk `aws_kms`, atau nama resource dari satu versi kunci untuk `gcp_kms`. |
| `agent_identity.published_key_files`<br />`CMA_AGENT_IDENTITY__PUBLISHED_KEY_FILES` | Tidak ada | Path kunci publik PEM tambahan untuk set kunci. Mencantumkan sebuah kunci tidak membuat server menandatangani dengannya. Daftar tersebut baru mencapai host web Anda setelah Anda memberikannya ke `export-issuer` dan memublikasikan file-filenya lagi. Gunakan pengaturan ini saat Anda [merotasi kunci penandatanganan](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#set-up-the-issuer). |
| `agent_identity.token_lifetime`<br />`CMA_AGENT_IDENTITY__TOKEN_LIFETIME` | `5m` | Waktu dari klaim `iat` token hingga klaim `exp`-nya. Token yang sudah dikirim tetap berlaku hingga `exp`-nya. Minimumnya adalah `limits.mcp_call_timeout` ditambah `1m`, dan maksimumnya adalah `15m`. |
| `agent_identity.jwks_uri`<br />`CMA_AGENT_IDENTITY__JWKS_URI` | `<issuer>/.well-known/jwks.json` | URL yang diberikan dokumen discovery issuer untuk set kunci. Tetapkan hanya jika Anda meng-host set kunci di tempat lain selain di bawah URL issuer. Berikan juga ke `export-issuer`. Setelah setiap perubahan kunci, perbarui set kunci di setiap URL yang menyajikan kunci Anda. |
| `agent_identity.direct.audiences`<br />Hanya file | Tidak ada | Penerima yang dapat memperoleh token. Setiap entri memiliki URL `audience` dan `urls`, yaitu prefiks URL server MCP penerima tersebut. |
| `agent_identity.actor.enabled`<br />`CMA_AGENT_IDENTITY__ACTOR__ENABLED` | `true` | Apakah server menambahkan klaim `actor_sub` dan `actor_iss` ke token panggilan alat. `actor_sub` adalah subjek pemanggil yang membuat sesi. `actor_iss` adalah `issuer_url` dari entri `auth.issuers` yang digunakan pemanggil untuk masuk. Tidak satu pun dari klaim tersebut berarti bahwa pemanggil menyetujui panggilan tersebut. |

## Gateway egress

Untuk menyiapkan gateway, lihat [Kredensial variabel lingkungan](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#environment-variable-credentials). Tetapkan pengaturan lain dalam tabel ini hanya dengan `egress.gateway_enabled: true`. Tanpanya, server tidak akan dimulai jika salah satu pengaturan tersebut ditetapkan.

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `egress.gateway_enabled`<br />`CMA_EGRESS__GATEWAY_ENABLED` | `false` | Apakah server bekerja dengan gateway egress dan menerima kredensial vault `environment_variable`. |
| `egress.allowed_hostnames`<br />`CMA_EGRESS__ALLOWED_HOSTNAMES` | Tidak ada | Hostname publik persis yang dapat dijangkau sandbox melalui gateway. Entri tanpa port, seperti `api.example.com`, mengizinkan port 443 untuk URL `https` dan port 80 untuk URL `http`. Entri dengan port, seperti `api.example.com:8443`, hanya mengizinkan port tersebut. |
| `egress.swap_header_names`<br />`CMA_EGRESS__SWAP_HEADER_NAMES` | `Authorization` | Header permintaan tempat gateway dapat memasukkan nilai kredensial. Daftar Anda sendiri menggantikan default, jadi sertakan `Authorization` di dalamnya. |
| `egress.gateway_listen`<br />`CMA_EGRESS__GATEWAY_LISTEN` | `:8410` | Alamat listener kedua server, yang hanya melayani gateway. Default mendengarkan di setiap antarmuka. |
| `egress.gateway_key_file`<br />`CMA_EGRESS__GATEWAY_KEY_FILE` | Tidak ada | Wajib. Path file berisi kunci yang diberikan gateway ke server. |
| `egress.ca_cert_file`<br />`CMA_EGRESS__CA_CERT_FILE` | Tidak ada | Wajib. Path sertifikat PEM dari otoritas sertifikat gateway. |
| `egress.gateway_proxy_address`<br />`CMA_EGRESS__GATEWAY_PROXY_ADDRESS` | Tidak ada | Wajib. `host:port` tempat sandbox menjangkau port proxy gateway. |

## Server MCP

Untuk mengizinkan server MCP, lihat [Server MCP untuk Claude Managed Agents yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted/mcp-servers).

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `mcp.allowed_hostnames`<br />`CMA_MCP__ALLOWED_HOSTNAMES` | Tidak ada | Hostname persis server MCP yang dapat dihubungi server. Tanpanya, server tidak terhubung ke server MCP mana pun. Cantumkan host tanpa port, yang mengizinkan setiap port, atau sebagai satu entri `host:port` untuk setiap port. Server tidak akan dimulai jika Anda mencantumkan sebuah host dengan kedua cara tersebut. |
| `mcp.private_hostnames`<br />Hanya file | Tidak ada | Hostname dari `mcp.allowed_hostnames` yang dapat di-resolve ke alamat privat. |
| `mcp.max_result_bytes`<br />`CMA_MCP__MAX_RESULT_BYTES` | `8388608` (8 MiB) | Jumlah byte terbanyak dari satu hasil alat MCP yang disimpan sesi. Server membuang sisanya. Minimumnya adalah `1024`. Bahkan dengan nilai yang lebih tinggi, server menolak respons yang lebih dari 8 MiB. |

## Pengaturan workload authorization grant

Untuk menyiapkan grant, lihat [Workload authorization grant](https://platform.claude.com/docs/id/managed-agents/self-hosted/workload-authorization-grants). Grant juga memerlukan [pengaturan identitas agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#agent-identity) dan entri di [`mcp.allowed_hostnames`](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#mcp-servers).

Pengaturan hanya-file `agent_identity.wag.authorization_servers` mencantumkan server otorisasi OAuth yang dimintai token akses agen. Tanpanya, server Anda tidak menerima kredensial vault baru bertipe `wag`, dan panggilan di bawah kredensial bertipe tersebut yang sudah tersimpan akan gagal. Setiap entri menerima field berikut:

| Field | Default | Deskripsi |
| ----- | ----- | ----- |
| `issuer` | Tidak ada | Wajib. URL issuer persis di metadata server otorisasi. |
| `urls` | Tidak ada | Wajib. Prefiks URL server MCP yang dilindunginya. Sebuah prefiks mencocokkan segmen path utuh pada skema, host, dan port yang sama. Prefiks tanpa path mencakup setiap path. |
| `client_id` | Tidak ada | ID klien OAuth, jika server otorisasi memerlukan klien terdaftar. Kunci penandatanganan identitas agen mengautentikasi klien, sehingga tidak ada client secret. |
| `allowed_step_up_scopes` | Tidak ada | Daftar nilai di luar scope kredensial yang dapat diminta server MCP dengan kesalahan `insufficient_scope`. Jika server otorisasi mengizinkannya, server MCP mana pun di bawah entri tersebut kemudian dapat menambahkannya ke token agen mana pun tanpa persetujuan siapa pun. |

## Repositori Git

Untuk mengizinkan host Git, lihat [Repositori Git untuk Claude Managed Agents yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted/git-repositories).

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `git.allowed_hostnames`<br />`CMA_GIT__ALLOWED_HOSTNAMES` | Tidak ada | Host Git tempat repositori sesi dapat berada. Hostname dicocokkan secara persis, tanpa wildcard, dan sebuah entri tidak mencakup subdomainnya. Sebuah entri mengizinkan port 443, atau satu port yang disebutkannya, seperti pada `git.example.com:8443`. Tanpa pengaturan ini, server tidak menerima repositori apa pun. |
| `git.private_hostnames`<br />Hanya file | Tidak ada | Hostname dari `git.allowed_hostnames` yang di-resolve ke alamat privat, ditulis tanpa port. Untuk hostname lain mana pun, server hanya terhubung ke alamat publiknya. |
| `git.allowed_push_refs`<br />`CMA_GIT__ALLOWED_PUSH_REFS` | Tidak ada | Branch tempat agen dapat melakukan push, masing-masing di bawah `refs/heads/`. Entri yang diakhiri dengan `/` mengizinkan setiap branch di bawahnya. Entri lainnya mengizinkan satu branch tersebut. Tanpa pengaturan ini, agen tidak dapat melakukan push. |
| `git.commit_author_name`<br />`CMA_GIT__COMMIT_AUTHOR_NAME` | `Claude` | Nama penulis pada commit agen. Tetapkan bersama dengan `git.commit_author_email`. |
| `git.commit_author_email`<br />`CMA_GIT__COMMIT_AUTHOR_EMAIL` | `noreply@anthropic.com` | Alamat email penulis pada commit agen. Tetapkan bersama dengan `git.commit_author_name`. |
| `git.max_concurrent_transfers`<br />`CMA_GIT__MAX_CONCURRENT_TRANSFERS` | `32` | Jumlah permintaan Git terbanyak yang dibawa satu server sekaligus. Minimumnya adalah `1`. |
| `git.max_session_transfer_bytes`<br />`CMA_GIT__MAX_SESSION_TRANSFER_BYTES` | `8589934592` (8 GiB) | Jumlah lalu lintas Git terbanyak, dalam byte, yang dibawa satu server untuk satu sesi, unggahan dan unduhan digabungkan. Hitungan dimulai ulang dari nol setiap kali sandbox mengambil sesi. Saat mencapai batas, server menolak permintaan Git berikutnya dari sesi tersebut dengan `403`. `0` berarti tanpa batas. Jika tidak, minimumnya adalah `1048576`. |
| `git.max_push_bytes`<br />`CMA_GIT__MAX_PUSH_BYTES` | `2147483648` (2 GiB) | Jumlah byte terbanyak yang dapat dikirim satu push. Minimumnya adalah `1048576`. |

Batasan berikut berlaku untuk repositori Git:

* **Protokol:** Server tidak mendukung SSH atau Git LFS, dan server menolak redirect, seperti redirect untuk repositori yang diganti namanya.
* **Token:** Host Git harus menerima token sebagai kata sandi autentikasi HTTP Basic, dengan nama pengguna `x-access-token`.
* **URL:** URL repositori memiliki satu pemilik dan satu nama repositori, sehingga Anda tidak dapat menggunakan repositori di subgrup GitLab.
* **Host:** Untuk URL di host yang tidak dicantumkan oleh `git.allowed_hostnames`, server mengembalikan `400`. Pesan kesalahannya menyatakan bahwa URL harus berada di `github.com`, bahkan jika Anda mencantumkan host lain.
* **Push:** Server selalu menolak push yang menghapus branch, atau yang mengubah apa pun selain branch, seperti tag.

### Skill di repositori

Agen dapat mengikuti skill di direktori `.claude/skills` pada repositori sesinya, sehingga siapa pun yang dapat melakukan commit di sana dapat memberi instruksi kepada agen.

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `git.repository_skills`<br />`CMA_GIT__REPOSITORY_SKILLS` | `true` | Apakah server memberi tahu agen sesi untuk mencari skill di direktori tersebut. Dengan `false`, agen yang mencantumkan file-file repositori tetap dapat menemukan skill dan mengikutinya. |

## Alat web dan skill

Untuk mengaktifkan alat web, lihat [Alat web untuk Claude Managed Agents yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted/web-tools).

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `web_tools.enabled`<br />`CMA_WEB_TOOLS__ENABLED` | `false` | Apakah agen dapat menggunakan alat `web_search` dan `web_fetch`. Jika Anda menetapkan pengaturan `web_tools` lainnya, defaultnya adalah `true`. |
| `web_tools.allowed_domains`<br />`CMA_WEB_TOOLS__ALLOWED_DOMAINS` | Tidak ada | Satu-satunya domain yang dapat dibaca agen melalui alat web. Sebuah entri mencakup subdomainnya. |
| `web_tools.blocked_domains`<br />`CMA_WEB_TOOLS__BLOCKED_DOMAINS` | Tidak ada | Domain yang tidak dapat dibaca agen mana pun melalui alat web. Tetapkan ini atau `web_tools.allowed_domains`, bukan keduanya. |
| `web_tools.max_content_tokens`<br />`CMA_WEB_TOOLS__MAX_CONTENT_TOKENS` | Tidak ada | Jumlah token terbanyak dari satu halaman yang diambil yang dikembalikan `web_fetch` ke model. |
| `skills.max_name_chars`<br />`CMA_SKILLS__MAX_NAME_CHARS` | `64` | `name` terpanjang yang dapat dimiliki file `SKILL.md`. Maksimumnya adalah `255`. |
| `skills.max_description_chars`<br />`CMA_SKILLS__MAX_DESCRIPTION_CHARS` | `1024` | `description` terpanjang yang dapat dimiliki file `SKILL.md`. |

## Alur kerja dinamis

Untuk membatasi, mengakhiri, atau menonaktifkan run alur kerja, lihat [Alur kerja dinamis untuk Claude Managed Agents yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted/dynamic-workflows).

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `workflows.enabled`<br />`CMA_WORKFLOWS__ENABLED` | `true` | Apakah agen dapat memulai run alur kerja. Sebelum Anda menetapkan `false`, baca [Menonaktifkan alur kerja dinamis](https://platform.claude.com/docs/id/managed-agents/self-hosted/dynamic-workflows#turn-off), karena agen yang memiliki alur kerja kemudian tidak dapat memulai sesi. |
| `workflows.max_agents_per_run`<br />`CMA_WORKFLOWS__MAX_AGENTS_PER_RUN` | `1000` | Jumlah agen terbanyak yang dapat dimulai satu run secara total. Run yang meminta lebih banyak akan berakhir dengan kesalahan. Minimumnya adalah `1`. Maksimumnya adalah `10000` dengan `store.backend: postgres` dan `2000` dengan `memory`. |
| `workflows.max_live_threads_per_run`<br />`CMA_WORKFLOWS__MAX_LIVE_THREADS_PER_RUN` | `64` | Jumlah agen terbanyak yang dapat dimiliki satu run sekaligus. Agen lainnya menunggu. Minimumnya adalah `1`. Maksimumnya adalah `2000` dengan `store.backend: postgres` dan `128` dengan `memory`. |
| `workflows.max_live_threads`<br />`CMA_WORKFLOWS__MAX_LIVE_THREADS` | `128` | Jumlah agen terbanyak yang dapat dimiliki semua run dari satu sesi sekaligus. Agen tersebut tidak dihitung terhadap `limits.max_live_subagent_threads`. Rentangnya sama seperti untuk `workflows.max_live_threads_per_run`. |
| `workflows.max_open_runs`<br />`CMA_WORKFLOWS__MAX_OPEN_RUNS` | `10` | Jumlah run terbanyak yang dapat terbuka dalam satu sesi. Saat mencapai batas, server menolak untuk memulai run lain. Minimumnya adalah `1`, dan maksimumnya adalah `10`. |

## Penyimpanan file

Untuk menyiapkan penyimpanan file, lihat [Files API untuk Claude Managed Agents yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted/files).

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `files.store.backend`<br />`CMA_FILES__STORE__BACKEND` | Tidak ada | Tempat server menyimpan isi file. Tanpanya, Files API nonaktif. Nilainya adalah `azure`, `gcs`, `s3`, dan `directory`. Tiga yang pertama memerlukan `store.backend: postgres`, dan `directory` ditujukan untuk server di satu host. |
| `files.store.azure.account`<br />`CMA_FILES__STORE__AZURE__ACCOUNT` | Tidak ada | Hanya `azure`. Akun penyimpanan. |
| `files.store.azure.container`<br />`CMA_FILES__STORE__AZURE__CONTAINER` | Tidak ada | Hanya `azure`. Container di akun penyimpanan tersebut. |
| `files.store.gcs.bucket`<br />`CMA_FILES__STORE__GCS__BUCKET` | Tidak ada | Hanya `gcs`. Nama bucket. |
| `files.store.s3.bucket`<br />`CMA_FILES__STORE__S3__BUCKET` | Tidak ada | Hanya `s3`. Nama bucket. |
| `files.store.s3.region`<br />`CMA_FILES__STORE__S3__REGION` | Nilai dari `AWS_REGION` | Hanya `s3`. AWS Region bucket. Wajib kecuali `AWS_REGION` ditetapkan. |
| `files.store.directory.path`<br />`CMA_FILES__STORE__DIRECTORY__PATH` | Tidak ada | Hanya `directory`. Path direktori yang sudah ada. |

## Batas, timeout, dan penjadwalan

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `limits.max_active_sessions`<br />`CMA_LIMITS__MAX_ACTIVE_SESSIONS` | `64` | Hanya `store.backend: memory`. Jumlah sesi terbanyak yang menjalankan giliran sekaligus. `0` berarti tanpa batas. |
| `limits.max_live_subagent_threads`<br />`CMA_LIMITS__MAX_LIVE_SUBAGENT_THREADS` | `25` | Jumlah thread subagen terbanyak yang dapat dimiliki satu sesi sekaligus. Sebuah thread dihitung hingga diarsipkan atau dihentikan, sehingga thread yang idle tetap dihitung. Saat mencapai batas, agen tidak dapat memulai subagen lain. Minimumnya adalah `1`, dan maksimumnya adalah `4000`. |
| `limits.max_streams_per_session`<br />`CMA_LIMITS__MAX_STREAMS_PER_SESSION` | `64` | Jumlah event stream terbanyak yang dapat dibuka klien sekaligus di setiap server untuk satu sesi beserta thread-nya. Saat mencapai batas, membuka stream lain mengembalikan kesalahan `429`. `0` berarti tanpa batas. |
| `scheduler.max_concurrent_turns`<br />`CMA_SCHEDULER__MAX_CONCURRENT_TURNS` | `128` | Hanya `store.backend: postgres`. Jumlah giliran terbanyak yang dijalankan satu server sekaligus. Minimumnya adalah `1`. Server menyediakan slot tambahan khusus untuk giliran subagen. Jumlahnya seperempat dari nilai ini, dan setidaknya `4`. Dengan default, satu server dapat menjalankan 128 giliran ditambah 32 giliran subagen. Agen alur kerja memiliki batas terpisah dengan ukuran yang sama seperti pengaturan ini. |
| `scheduler.claim_poll_interval`<br />`CMA_SCHEDULER__CLAIM_POLL_INTERVAL` | `1s` | Hanya `store.backend: postgres`. Seberapa sering server dengan slot giliran kosong mencari pekerjaan yang menunggu di database. Minimumnya adalah `50ms`. |
| `scheduler.sandbox_claim`<br />`CMA_SCHEDULER__SANDBOX_CLAIM` | `immediate` | Kapan worker dapat memulai sandbox sesi. `immediate` berarti segera setelah sesi dibuat, sehingga panggilan alat pertama menunggu paling singkat. `tool_call` berarti pada panggilan alat pertama sesi yang memerlukan sandbox, sehingga sesi yang tidak melakukan panggilan semacam itu tidak menggunakan sandbox. |
| `limits.event_stream_idle_timeout`<br />`CMA_LIMITS__EVENT_STREAM_IDLE_TIMEOUT` | `10m` | Berapa lama event stream klien dapat berlangsung tanpa event sebelum server menutupnya. Nilainya harus lebih besar dari nol. |
| `limits.model_call_timeout`<br />`CMA_LIMITS__MODEL_CALL_TIMEOUT` | `20m` | Berapa lama satu panggilan model dapat berjalan, termasuk percobaan ulang, sebelum server membatalkannya. |
| `limits.stream_idle_timeout`<br />`CMA_LIMITS__STREAM_IDLE_TIMEOUT` | `5m` | Berapa lama respons panggilan model dapat tidak mengirimkan apa pun sebelum server menghentikan percobaan tersebut. |
| `limits.mcp_call_timeout`<br />`CMA_LIMITS__MCP_CALL_TIMEOUT` | `4m` | Berapa lama satu panggilan alat MCP dapat berjalan sebelum server menghentikannya. |

### Ukuran sesi

Dua batas dapat mengakhiri sesi yang sangat panjang atau besar secara permanen. Jika Anda mengubah salah satunya dari default, gunakan setidaknya 1 MiB.

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `limits.max_event_read_bytes`<br />`CMA_LIMITS__MAX_EVENT_READ_BYTES` | `0` (berdasarkan memori) | Jumlah byte terbanyak dari event satu thread yang dibaca server ke dalam memori. Jika sebuah giliran membaca thread yang lebih besar, sesi akan berakhir. |
| `limits.max_model_request_bytes`<br />`CMA_LIMITS__MAX_MODEL_REQUEST_BYTES` | `67108864` (64 MiB) | Jumlah byte pesan terbanyak yang dapat dimuat satu panggilan model. Jika membuang gambar dan PDF lalu merangkum tidak membuat pesan muat, sesi akan berakhir. Naikkan batas ini hanya untuk gateway model yang menerima panggilan yang lebih besar. |

Secara default, `limits.max_event_read_bytes` bergantung pada batas memori container. Baris `event read limit` di log startup menunjukkan nilai yang berlaku.

Menaikkan pengaturan saja dapat membuat server kehabisan memori. Untuk sesi yang lebih panjang, naikkan batas memori sebagai gantinya. Batas memori 6 GiB memberikan batas baca 1 GiB, dan 10 GiB memberikan 2 GiB.

<Tabs>
  <Tab title="Docker Compose">
    Secara default, container `cma-server` tidak memiliki batas memori, sehingga batas bacanya adalah 512 MiB. Untuk menaikkan batas baca:

    1. Di `docker-compose.yml`, berikan layanan `cma-server` batas memori 6 GiB atau lebih.

    2. Tunggu hingga sesi menjadi idle dan [sandbox-nya berhenti](https://platform.claude.com/docs/id/managed-agents/self-hosted/sandbox-files#how-long-files-last), agar Anda tidak mengganggu sesi atau kehilangan memori yang belum disimpan.

    3. Di terminal tanpa variabel `ANTHROPIC_`, `CMA_`, `SSL_CERT_`, atau proxy yang ditetapkan, jalankan perintah berikut. Gunakan nilai `COMPOSE_FILE` atau opsi `-f` yang sama yang digunakan untuk memulai stack:

       ```bash
       docker compose up -d --force-recreate cma-server
       ```

    4. Periksa bahwa `docker compose ps cma-server` menampilkan `healthy`.
  </Tab>

  <Tab title="Kubernetes">
    Naikkan `server.resources.limits.memory` milik chart dari default 6 GiB. Jika Anda menetapkan `server.goMemLimit`, naikkan juga. Kemudian, [terapkan perubahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file).
  </Tab>
</Tabs>

## Model dan compaction

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `models.settings`<br />Hanya file | Tidak ada | Perubahan pada katalog model bawaan server, dengan kunci ID model. Lihat [Entri model](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#model-entries). |
| `compaction.triggers`<br />Hanya file | Sekitar 90% dari jendela konteks setiap model | Ukuran konteks, dalam token, saat sebuah giliran pada suatu model memadatkan riwayatnya, dengan kunci ID model. Minimumnya adalah `50000`. Setiap model harus mendukung compaction. |

### Entri model

Setiap entri `models.settings` mengubah model di katalog atau menambahkan model baru. Untuk model di katalog, field yang Anda hilangkan mempertahankan nilai bawaannya.

| Field | Deskripsi |
| ----- | ----- |
| `fast_supported` | Apakah model menerima `speed: "fast"`. Wajib untuk model yang Anda tambahkan, kecuali ID-nya adalah ID model yang dikenal diikuti tanda hubung dan teks lain. |
| `inference_geo_supported` | Apakah model menerima `inference_geo`. |
| `forced_tool_choice_supported` | Apakah model menerima permintaan yang memaksanya memanggil satu alat. Server mengirim permintaan semacam itu hanya untuk menjalankan panggilan `web_search` atau `web_fetch`. Dengan `false`, server tidak pernah memaksakan alat pada model ini. |
| `system_message_supported` | Apakah sesi pada model ini menerima event `system.message`. Tetapkan `true` hanya setelah Anda memastikan bahwa penyedia inferensi Anda menerima pesan dengan peran `system` pada model ini. Jika penyedia menolaknya, setiap giliran berikutnya dari sesi yang menerima event tersebut akan gagal, bahkan setelah Anda menetapkan `false`. |
| `effort_supported` | Apakah model menerima tingkat effort. |
| `effort_levels` | Tingkat effort yang diterima model, dari `low`, `medium`, `high`, `xhigh`, dan `max`. Wajib dengan `effort_supported: true` pada model tanpa tingkat bawaan. |
| `effort_default` | Tingkat effort sesi yang agennya tidak menyebutkan tingkat apa pun. Harus salah satu dari `effort_levels`. Wajib dengan `effort_supported: true` pada model tanpa default bawaan. |
| `thinking` | Mode thinking yang diminta server, `enabled` atau `adaptive`. |
| `thinking_budget` | Anggaran thinking, dalam token, yang dikirim server dengan `thinking: enabled`. |
| `max_tokens` | Nilai `max_tokens` dari setiap panggilan model, yang tidak boleh melebihi batas output model. Untuk model yang Anda tambahkan, defaultnya adalah `64000`, kecuali ID-nya adalah ID model yang dikenal diikuti tanda hubung dan teks lain. |

### Harga

Server menggunakan harga ini untuk menghitung biaya sesi untuk [anggaran sesi](https://platform.claude.com/docs/id/managed-agents/budgets). Di file pengaturan, beri tanda kutip pada setiap harga.

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `pricing.models`<br />Hanya file | Harga daftar Anthropic pada saat rilis server Anda | Map dari ID model ke harga `input` dan `output`-nya, dalam dolar AS per satu juta token. Model yang Anda hilangkan mempertahankan default-nya. |
| `pricing.session_runtime_per_hour`<br />`CMA_PRICING__SESSION_RUNTIME_PER_HOUR` | `"0"` | Harga dalam dolar AS per jam selama sesi berjalan. |

Anda tidak dapat memberikan anggaran kepada sesi jika salah satu modelnya tidak memiliki harga. Jika ID yang Anda tambahkan atau petakan tidak diawali dengan ID model yang dikenal, berikan harga untuknya:

```yaml
pricing:
  models:
    acme-sonnet:
      input: "3"
      output: "15"
```

## Konsol di server Anda

| Pengaturan<br />Variabel lingkungan | Default | Deskripsi |
| ----- | ----- | ----- |
| `console.serve`<br />`CMA_CONSOLE__SERVE` | `true` | Apakah akan menyajikan [konsol di server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/console). |
