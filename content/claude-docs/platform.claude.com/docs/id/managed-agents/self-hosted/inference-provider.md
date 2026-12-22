---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 818fd03282a64cb216448ed10e34997358b3531a06f79bdd9c1aac0cb4951683
---

---
title: Penyedia inferensi
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider
description: Kirim panggilan model dari server Claude Managed Agents yang Anda hosting sendiri ke Amazon Bedrock, Claude Models on Google Cloud (Google managed), Microsoft Foundry, atau model gateway yang Anda jalankan, alih-alih ke Claude API.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Secara default, server Anda mengirim panggilan model ke Claude API. Halaman ini menunjukkan cara mengirimnya ke penyedia cloud, atau ke model gateway yang Anda jalankan. Untuk mengubah penyedia:

1. Letakkan contoh dari bagian penyedia Anda di halaman ini di [file pengaturan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#where-settings-go) server.
2. Berikan kredensial penyedia kepada server, seperti yang ditunjukkan di bagian yang sama.
3. [Mulai ulang server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file). Di Docker Compose, jika langkah 2 mengubah `.env` atau `docker-compose.yml`, jalankan `docker compose up -d` sebagai gantinya, karena memulai ulang tidak membaca ulang file tersebut.
4. [Periksa penyedia](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider#check-the-provider).

Pengaturan `inference.provider` menerima nilai-nilai ini:

| `inference.provider` | Panggilan model dikirim ke | Server melakukan autentikasi dengan |
| ----- | ----- | ----- |
| `anthropic` (default) | Claude API | `ANTHROPIC_API_KEY` |
| `bedrock` | Amazon Bedrock | Kredensial AWS Anda |
| `vertex` | Claude Models on Google Cloud (Google managed) | Google Application Default Credentials |
| `foundry` | Microsoft Foundry | Kunci API Foundry, atau Microsoft Entra ID |
| `gateway` | Model gateway yang Anda jalankan | Kunci atau token yang diterima gateway Anda |

Untuk setiap nilai kecuali `anthropic`, server tidak memerlukan kunci API Claude. Server mengabaikan `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, dan `ANTHROPIC_BASE_URL`. Satu-satunya pengecualian adalah [model gateway](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider#model-gateway) yang kuncinya Anda minta untuk dibaca server dari salah satu variabel tersebut.

Agen menamai model berdasarkan ID Claude API-nya, seperti `claude-opus-5-6`. Server menerjemahkan ID tersebut, sehingga definisi agen tetap berfungsi tanpa perubahan di bawah penyedia mana pun yang menyediakan model tersebut. Jika model tersebut lebih baru daripada rilis server Anda, Anda mungkin perlu [menambahkannya ke pengaturan server](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider#use-a-newer-model).

Beberapa alat dan pengaturan agen bergantung pada penyedia. Sebelum Anda memilih salah satunya, periksa [Dukungan fitur berdasarkan penyedia inferensi](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider/feature-support).

## Memberikan kredensial cloud kepada server

Cara kredensial penyedia cloud sampai ke server bergantung pada instalasi Anda:

* **Docker Compose:** [Teruskan setiap variabel dan file ke server](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#pass-a-credential-to-the-compose-stack).
* **Kubernetes:** Chart server tidak meneruskan variabel AWS, Google Cloud, atau Azure apa pun, jadi gunakan workload identity milik cloud Anda. Buat service account dengan anotasi workload identity milik cloud Anda, lalu atur `server.serviceAccountName` ke nama service account tersebut. `values.yaml` milik chart menyebutkan anotasi tersebut. Di Azure Kubernetes Service, atur juga `server.azureWorkloadIdentity` ke `true`.

## Amazon Bedrock

```yaml
inference:
  provider: bedrock
  region: us-east-1
  #model_id_prefix: global.anthropic.
  #model_id_overrides:
  #  claude-opus-5-6: us.anthropic.claude-opus-5-6
```

Server menandatangani panggilannya dengan kredensial apa pun yang ditemukan oleh rantai kredensial default AWS SDK di host. Kredensial tersebut dapat berupa task role atau pod identity. Di workstation, kredensial tersebut dapat berupa `AWS_PROFILE` atau `AWS_ACCESS_KEY_ID`.

Aktifkan model yang Anda gunakan di akun. Identitas AWS yang digunakan server untuk menandatangani memerlukan izin berikut:

* `bedrock:InvokeModel` dan `bedrock:InvokeModelWithResponseStream` pada model dan inference profile yang Anda gunakan.
* `bedrock:ListFoundationModels` dan `bedrock:ListInferenceProfiles` pada resource `*`. Server membaca daftar model Amazon Bedrock, sehingga agen dapat menggunakan model yang lebih baru daripada rilis server Anda. Untuk melewati ini, atur `inference.list_models` ke `false`.

Secara default, server menambahkan `us.anthropic.` di depan setiap ID model, yang menyebutkan sebuah “cross-region inference profile” (profil inferensi lintas wilayah). Untuk menggunakan keluarga profil lain, hapus komentar pada `model_id_prefix`.

## Claude Models on Google Cloud (Google managed)

```yaml
inference:
  provider: vertex
  region: us-east5
  project_id: my-project
  #model_id_overrides:
  #  claude-haiku-4-5: claude-haiku-4-5@20251001
```

`region` wajib diisi. Nilainya adalah lokasi Google Cloud’s Agent Platform yang menawarkan model yang Anda gunakan, atau `global`. `project_id` adalah proyek tempat panggilan dilakukan dan ditagihkan.

Server menggunakan Google Application Default Credentials: file yang disebutkan oleh `GOOGLE_APPLICATION_CREDENTIALS`, atau service account yang dilampirkan oleh Compute Engine, Cloud Run, atau GKE. Identitas tersebut memerlukan role `roles/aiplatform.user` pada proyek. Proyek memerlukan API `aiplatform.googleapis.com` dan model Claude yang Anda gunakan dalam keadaan aktif.

## Microsoft Foundry

```yaml
inference:
  provider: foundry
  foundry:
    resource: my-resource
  #model_id_overrides:
  #  claude-opus-5-6: team-a-opus
```

`resource` adalah nama resource Foundry Anda, bagian pertama dari hostname-nya: `<resource>.services.ai.azure.com`.

Kredensial berasal dari environment server:

* **Kunci API Foundry:** Atur `ANTHROPIC_FOUNDRY_API_KEY`. Di stack Compose, [teruskan variabel tersebut ke server](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#pass-a-credential-to-the-compose-stack). Di Kubernetes, letakkan di Secret `cma-server-upstream`. Dengan `earlierNames: true` di file values server Anda, Secret tersebut memiliki nama lain. Temukan nama tersebut di [Nama objek dan perintah sebelumnya](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#object-names).
* **Microsoft Entra ID:** Biarkan `ANTHROPIC_FOUNDRY_API_KEY` tidak diatur. Server kemudian mendapatkan token untuk service principal, workload identity di Azure Kubernetes Service, atau managed identity. Identitas tersebut memerlukan role Azure pada resource Foundry yang mengizinkan panggilan ke deployment modelnya. Untuk service principal, atur `AZURE_TENANT_ID`, `AZURE_CLIENT_ID`, dan `AZURE_CLIENT_SECRET`.

Permintaan ke Foundry menyebutkan sebuah deployment, dan server mengirim ID model sebagai nama deployment. Jika sebuah deployment memiliki nama lain, petakan dengan [`model_id_overrides`](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider#map-a-model-id-that-differs).

## Memetakan ID model yang berbeda

Akun cloud Anda dapat memiliki model dengan ID yang berbeda dari ID yang dikirim server. Dalam hal ini, hapus komentar pada baris `model_id_overrides` di contoh penyedia tersebut, lalu petakan ID Claude API ke ID akun Anda. Kedua ID harus menyebutkan model yang sama, karena server membangun setiap permintaan untuk model yang disebutkan agen.

## Model gateway

Pertama, periksa permintaan mana yang diterima oleh gateway Anda:

* **Permintaan yang sama dengan Claude API, dengan satu kredensial berumur panjang:** Pertahankan penyedia default. Atur `ANTHROPIC_BASE_URL` ke alamat gateway, dan atur `ANTHROPIC_API_KEY` atau `ANTHROPIC_AUTH_TOKEN` ke kredensial yang diharapkan gateway.

  * Jika Anda menggunakan `ANTHROPIC_AUTH_TOKEN`, hapus `ANTHROPIC_API_KEY` dalam perubahan yang sama. Jika tidak, server akan mengirim kunci tersebut ke gateway sebagai gantinya. Kunci tersebut ada di `.env` pada Docker Compose. Di Kubernetes, kunci tersebut ada di Secret `cma-server-upstream`. Jika file values server Anda memiliki `earlierNames: true`, temukan nama Secret tersebut di [Nama objek dan perintah sebelumnya](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#object-names).
  * Di Docker Compose, atur variabel-variabel ini di `.env`, bukan di shell Anda. Nilai dari shell Anda menimpa nilai di `.env`, jadi letakkan `env -u ANTHROPIC_BASE_URL -u ANTHROPIC_API_KEY -u ANTHROPIC_AUTH_TOKEN` di depan setiap perintah `docker compose`.

* **Permintaan yang sama dengan Claude API, tetapi dengan token berumur pendek, kredensial di header lain, atau ID modelnya sendiri:** Atur `inference.provider` ke `gateway` dan `inference.gateway.format` ke `anthropic-messages`.

* **Format InvokeModel milik Amazon Bedrock:** Atur `inference.provider` ke `gateway` dan `inference.gateway.format` ke `bedrock-invoke`.

* **Format `rawPredict` milik Claude Models on Google Cloud (Google managed):** Atur `inference.provider` ke `gateway` dan `inference.gateway.format` ke `vertex-raw-predict`.

Sebelum Anda memulai ulang server Anda, konfigurasikan gateway Anda untuk menangani panggilan model sebagai berikut:

* **Thinking:** Dalam permintaan Claude API, teruskan seluruh header `anthropic-beta` dan field permintaan `thinking.block_binding`. Keduanya memungkinkan model mempertahankan [thinking sebelumnya](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#earlier-thinking).
* **Streaming:** Teruskan balasan yang di-stream seiring kedatangannya, atau [balasan panjang dapat gagal](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#long-replies-fail).
* **Caching:** Jangan tambahkan [breakpoint `cache_control`](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) jika Anda mempertahankan penyedia default. Tambahkan paling banyak satu jika Anda menggunakan penyedia `gateway`. Jika gateway Anda menambahkan lebih banyak, beberapa giliran dapat gagal.

Contoh ini mengatur `inference.provider` ke `gateway` dan `inference.gateway.format` ke `bedrock-invoke` untuk gateway yang menerima satu kunci berumur panjang. Letakkan kunci di variabel environment dan sebutkan nama variabelnya, jangan pernah nilainya:

```yaml
inference:
  provider: gateway
  gateway:
    url: "https://llm-gateway.example.com/v1/model/{model}/invoke"
    format: bedrock-invoke
    # Quote every model_map value.
    model_map:
      claude-opus-5-6: "us.anthropic.claude-opus-5-6"
      claude-sonnet-5: "us.anthropic.claude-sonnet-5"
  credentials:
    supplier: env
    env: { var: LLM_GATEWAY_KEY }
    send_as: { header: x-api-key }
```

* `url` adalah rute model gateway. `{model}` menandai tempat ID model dimasukkan. URL harus `https://` dan berakhiran `/invoke`.

* `model_map` memetakan setiap ID model yang dapat disebutkan agen ke ID yang diharapkan gateway. Server menolak model yang tidak memiliki entri.

* `send_as` menyebutkan header yang membawa kunci. Tanpanya, server mengirim `Authorization: Bearer <key>`.

* Di stack Compose, [teruskan variabel tersebut](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#pass-a-credential-to-the-compose-stack) ke server.

* Di Kubernetes, letakkan kunci di Secret `cma-server-upstream` sebelum Anda menjalankan `helm install` atau `helm upgrade`, karena pod server baru tidak akan dimulai selama Secret tersebut belum berisi kunci:

  * Dengan `earlierNames: true` di file values server Anda, Secret tersebut memiliki nama lain. Temukan nama tersebut di [Nama objek dan perintah sebelumnya](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#object-names).
  * Simpan kunci dengan nama yang diberikan oleh `env`. Dalam contoh ini, nama tersebut adalah `LLM_GATEWAY_KEY`. Chart server kemudian meneruskan variabel tersebut ke server.
  * Nama tersebut menerima huruf kapital, angka, dan garis bawah. Chart menolak nama yang digunakan oleh chart itu sendiri atau server untuk keperluan lain, seperti `HTTPS_PROXY`.

Untuk `format: anthropic-messages`, ganti blok `gateway` dengan blok ini:

```yaml
inference:
  gateway:
    url: "https://llm-gateway.example.com/v1/messages"
    format: anthropic-messages
    # Quote every model_map value.
    model_map:
      claude-opus-5-6: "corp-claude-opus"
      claude-sonnet-5: "corp-claude-sonnet"
```

Di sini, `url` adalah URL lengkap dari rute Messages gateway, tanpa `{model}`.

Untuk mempertahankan thinking sebelumnya dari suatu model dengan format ini, pertama periksa bahwa gateway Anda meneruskan `anthropic-beta` dan `thinking.block_binding`, atau giliran dapat gagal. Kemudian, atur `inference.thinking_binding` ke `true`.

Untuk `format: vertex-raw-predict`, ganti blok `gateway` dengan blok ini:

```yaml
inference:
  gateway:
    url: "https://llm-gateway.example.com/v1/projects/my-project/locations/global/publishers/anthropic/models/{model}:rawPredict"
    format: vertex-raw-predict
    # Quote every model_map value.
    model_map:
      claude-opus-5-6: "claude-opus-5-6"
      claude-sonnet-5: "claude-sonnet-5"
```

Di sini, `url` adalah rute `rawPredict` milik gateway, dan URL tersebut harus berakhiran `/{model}:rawPredict`. Nilai `model_map` tidak boleh berisi titik dua. Blok `credentials` tetap seperti apa adanya. Server mengirim kredensial milik gateway Anda sendiri dan tidak mendapatkan kredensial Google.

[Referensi konfigurasi](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#model-gateway) mencantumkan pengaturan gateway lainnya, seperti `streaming`, dan pengaturan `inference.headers`.

### Token berumur pendek

Jika gateway Anda menerima token berumur pendek, ganti blok `credentials` dengan blok ini:

```yaml
inference:
  credentials:
    supplier: oauth_exchange
    assertion:
      url: "https://app.example.com/assertion"
      auth: { type: mtls, cert_file: /etc/callback/client.pem, key_file: /etc/callback/client.key }
    exchange:
      token_url: "https://login.example.com/oauth2/token"
      grant_type: "urn:ietf:params:oauth:grant-type:jwt-bearer"
```

Server kemudian mendapatkan setiap token dalam dua langkah. Pertama, server memanggil callback HTTP yang Anda buat. Callback mengembalikan sebuah assertion, yaitu pernyataan bertanda tangan yang biasanya berupa “JSON Web Token” (token web JSON), atau JWT. Kemudian server menukar assertion tersebut di endpoint token OAuth Anda dengan access token yang dikirimkannya ke gateway.

* `auth` adalah cara server melakukan autentikasi ke callback. Contoh ini menggunakan sertifikat klien. Untuk menggunakan bearer token yang dibaca server dari file, atur `auth: { type: bearer_file, token_file: /etc/callback/token }`.
* `exchange` menyebutkan endpoint token OAuth Anda. Secara default, server hanya mengirim `grant_type` dan assertion ke endpoint tersebut. Jika endpoint memerlukan lebih banyak, tambahkan `client_id`, `scope`, `params`, atau `auth` ke `exchange`. Untuk nilai-nilainya, lihat [Token gateway berumur pendek](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#short-lived-gateway-tokens).
* Jika field-field tersebut tidak cukup, hilangkan `exchange`. Minta callback Anda mendapatkan access token itu sendiri dan mengembalikannya di field `assertion`, yang kemudian dikirim server ke gateway.
* Di Kubernetes, letakkan file sertifikat dan client secret apa pun di sebuah Secret, lalu sebutkan Secret tersebut di `server.extensionFiles.secretName` milik chart. Arahkan `cert_file`, `key_file`, dan `secret_file` ke path masing-masing di bawah `/run/cma-server/extension-files/`.

Server mengirim permintaan `POST` ke callback dengan body ini:

```json
{
  "version": 1,
  "purpose": "inference",
  "session": {
    "id": "sesn_011CZkZAtmR3yMPDzynEDxu7",
    "agent_id": "agent_011CYm1BLqPXpQRk5khsSXrs",
    "environment_id": "env_01595EKxaaTTGwwY3kyXdtbs"
  },
  "principal": {
    "issuer": "https://login.example.com/oauth2/default",
    "subject": "00u1a2b3c4d5e6f7g8h9"
  },
  "request_id": "req_011CSHoEeqs5C35K2UUqR7Fy"
}
```

`principal` adalah pemanggil yang membuat sesi. Untuk pemanggil [single sign-on](https://platform.claude.com/docs/id/managed-agents/self-hosted/configure#single-sign-on), `issuer` adalah `issuer_url` milik pemanggil tersebut, dan `subject` adalah subject pemanggil. Untuk kunci API server, `principal` adalah `{"issuer": "cma", "subject": "server"}`. Minta callback mengabaikan field yang tidak dikenalinya.

Callback menjawab dengan status `200` dan body ini:

```json
{ "assertion": "<signed JWT>", "reuse": "session" }
```

`reuse` menyatakan sesi mana yang dapat menggunakan token. Dengan `session`, nilai default, hanya sesi dalam permintaan yang dapat menggunakannya, yang cocok untuk token yang menyebutkan satu pengguna. Dengan `deployment`, sesi-sesi berbagi token, jadi kembalikan `deployment` hanya untuk token yang menyebutkan organisasi Anda dan bukan orang tertentu.

Jika callback atau endpoint token gagal, giliran berakhir dengan event `session.error` bertipe `model_request_failed_error`, dan sesi tetap dapat digunakan. Alasannya ada di log server, pada baris yang berisi `credential supplier failed`.

Jika balasan endpoint token tidak memiliki `expires_in` dan token tidak memiliki klaim `exp`, server mengirim token tetapi tidak menyimpannya. Server kemudian meminta token lain pada setiap panggilan model.

Untuk pengaturan lainnya, seperti `renew_before` dan `ca_file`, lihat tabel [pengaturan model gateway](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#model-gateway) dan [pengaturan token berumur pendek](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#short-lived-gateway-tokens) di Referensi konfigurasi.

### Token Microsoft Entra ID

Jika gateway Anda memeriksa token Microsoft Entra ID terhadap “app registration” (pendaftaran aplikasi) miliknya sendiri, ganti blok `credentials` dengan blok ini:

```yaml
inference:
  credentials:
    supplier: azure
    azure: { scope: "api://11111111-2222-3333-4444-555555555555/.default" }
```

`scope` adalah application ID URI atau application ID dari app registration gateway, diikuti dengan `/.default`. Sebutkan hanya registration milik gateway itu sendiri. Token untuk resource lain akan memungkinkan siapa pun yang menjalankan gateway bertindak sebagai server di sana.

Token diterbitkan untuk identitas Azure milik server sendiri, yang disiapkan seperti untuk Microsoft Entra ID di bawah [Microsoft Foundry](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider#microsoft-foundry). Jika registration tersebut memerlukan app role, tetapkan role tersebut ke identitas sebelum Anda memulai server. Penetapan yang dilakukan kemudian baru berlaku saat server mendapatkan token lain.

Token tersebut menyebutkan identitas itu dan bukan orang tertentu, sehingga gateway yang harus mengetahui orang mana yang memanggil memerlukan `oauth_exchange`. Jalankan satu giliran melalui gateway Anda, dengan identitas yang akan digunakan server Anda, sebelum Anda mengandalkan supplier ini.

## Memeriksa penyedia

Setelah Anda mengubah pengaturan dan [memulai ulang server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file), cari baris ini di log server. Baris ini menyatakan bahwa server menemukan kredensial untuk penyedia:

```text wrap
level=INFO msg="upstream credential resolved" provider=bedrock
```

Baris tersebut tidak membuktikan bahwa akun Anda telah mengaktifkan suatu model. Model yang tidak tersedia akan muncul sebagai `session.error` pada giliran pertama yang menggunakannya.

Gateway yang Anda sebutkan di `ANTHROPIC_BASE_URL` mungkin menolak field atau header [fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback). Jika setiap giliran gagal karena alasan tersebut, atur `inference.model_fallback` ke `false` di [file pengaturan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#where-settings-go).

## Menggunakan model yang lebih baru

Untuk menggunakan model yang lebih baru daripada rilis server Anda, ikuti baris untuk penyedia Anda. Jika Anda mengubah suatu pengaturan, [mulai ulang server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file).

| `inference.provider` | Yang perlu dilakukan |
| ----- | ----- |
| `anthropic` atau `bedrock` | Biasanya tidak ada. Server menemukan model di daftar model penyedia. |
| `vertex` atau `foundry` | Tambahkan model ke [`model_id_overrides`](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider#map-a-model-id-that-differs). Jika akun Anda menggunakan ID Claude API, petakan ID tersebut ke dirinya sendiri. |
| `gateway` | Tambahkan model ke [`model_map`](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider#model-gateway), seperti yang Anda lakukan untuk setiap model. |

Dengan `anthropic` atau `bedrock`, penyimpanan agen gagal dengan `model is not supported` jika server belum menemukan model tersebut. Periksa penyebab-penyebab berikut:

* **Server tidak dapat membaca daftar model:** Dengan `bedrock`, periksa [izin daftar dan `inference.list_models`](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider#amazon-bedrock). Dengan `anthropic`, gateway di `ANTHROPIC_BASE_URL` mungkin tidak menyediakan daftar tersebut. Untuk menggunakan model tanpa daftar, tambahkan [entri model](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#model-entries).
* **Amazon Bedrock mencantumkan model dengan ID lain:** Misalnya, model tidak memiliki [inference profile](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#api-model-ids) yang ID-nya diawali dengan `model_id_prefix` Anda. [Petakan ID model](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider#map-a-model-id-that-differs).

Dengan penyedia mana pun, event `system.message` dinonaktifkan secara default untuk model yang lebih baru. Sebelum Anda mengaktifkannya, lihat `system_message_supported` di [Entri model](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#model-entries).

Jika Anda menambahkan entri model, atur `effort_default`-nya. Jika tidak, model tersebut dapat mewarisi tingkat effort default dari model sebelumnya.
