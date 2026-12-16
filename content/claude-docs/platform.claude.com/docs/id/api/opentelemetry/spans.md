---
source: platform
url: https://platform.claude.com/docs/id/api/opentelemetry/spans
fetched_at: 2026-12-16T02:11:42.247658Z
sha256: cde041e6d17cc41ae8cab93792bf3f5442117fdf78852925d5ea01304c55707e
---

---
title: Referensi span OpenTelemetry
url: https://platform.claude.com/docs/id/api/opentelemetry/spans
description: Span OpenTelemetry dan atribut span yang dipancarkan oleh Claude API dan Anthropic SDK.
featureMetadata:
  topic:
    title: OpenTelemetry
    url: https://platform.claude.com/docs/en/manage-claude/opentelemetry
  status: beta
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-mythos-preview
    - claude-opus-5-5
    - claude-opus-5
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
    Amazon Bedrock: beta
    Amazon Bedrock (bedrock-runtime): beta
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

<Note>
  Ekspor OpenTelemetry sedang dalam tahap beta. Fitur ini disediakan berdasarkan perjanjian Anda dengan Anthropic, termasuk bagian Beta Services dari [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms). Nama span dan atribut dapat berubah selama masa beta.
</Note>

Untuk mendapatkan span, lihat [Menyiapkan OpenTelemetry dengan Anthropic SDK](https://platform.claude.com/docs/id/manage-claude/opentelemetry/sdk) dan [Menyiapkan OpenTelemetry dengan Claude API](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api).

## Nama dan jenis span

| Properti | Span SDK | Span API |
| ----- | ----- | ----- |
| `service.name` | `service.name` dari aplikasi | `claude-platform` |
| Cakupan instrumentasi | `com.anthropic.sdk.<language>` atau `com.anthropic.sdk.cli`, ditambah `.<platform>` pada klien platform cloud, beserta versi paketnya | `com.anthropic.claude-platform` |
| Jenis span | `CLIENT` pada span untuk sebuah permintaan, `INTERNAL` untuk lainnya | `SERVER` pada span untuk sebuah permintaan, `CLIENT` pada [span klien MCP](https://platform.claude.com/docs/id/api/opentelemetry/spans#mcp-client-spans), `INTERNAL` untuk lainnya |

* **Span untuk permintaan** memiliki nama metode API dari permintaan tersebut: `anthropic.` diikuti oleh path metode dalam referensi API, dengan titik sebagai pengganti garis miring dan tanpa `beta`. Misalnya, `client.beta.sessions.events.send()` (csharp, go: `client.Beta.Sessions.Events.Send()`; java: `client.beta().sessions().events().send()`; php: `$client->beta->sessions->events->send()`; ruby: `client.beta.sessions.events.send_()`) mengirim permintaan untuk [mengirim event sesi](https://platform.claude.com/docs/id/api/beta/sessions/events/send), dan span-nya memiliki nama [`anthropic.sessions.events.send`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-sessions-events-send).
* **Span alat** memiliki nama tetap, sebuah spasi, dan nama alat, misalnya [`anthropic.tool_use bash`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-tool-use-anthropic-mcp-tool-use-and-anthropic-custom-tool-use).

## Status span

* **`OK`:** Langkah selesai.
* **`ERROR`:** Langkah gagal.
* **Tidak diatur (unset):** Langkah berhenti tanpa selesai atau gagal, misalnya ketika aplikasi mengirim event [`user.interrupt`](https://platform.claude.com/docs/id/api/beta/sessions/events#beta_managed_agents_user_interrupt_event).

Span dari sebuah stream berakhir ketika stream berakhir. Jika aplikasi menutup stream sebelum API menutupnya, status span tidak diatur. Jika API menutup stream tanpa kegagalan, span API berstatus `OK`. Span SDK dari stream yang tidak pernah selesai, seperti [`anthropic.sessions.events.stream`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-sessions-method), memiliki status tidak diatur, atau `ERROR` jika stream gagal.

## Atribut

Atribut menggunakan [konvensi semantik OpenTelemetry untuk AI generatif](https://github.com/open-telemetry/semantic-conventions-genai) (`gen_ai.*`) jika tersedia. Atribut Anthropic diawali dengan `anthropic.`. Span mengikuti konvensi pada commit [`e57c543b`](https://github.com/open-telemetry/semantic-conventions-genai/tree/e57c543b4889619eb2a05702471937db5119165d) tanggal 24 September 2026. Konvensi tersebut masih dalam pengembangan.

### Atribut umum

Span dapat memiliki atribut berikut:

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `gen_ai.provider.name` | `string` | Platform yang melayani permintaan: `aws.bedrock` pada Amazon Bedrock, termasuk [Amazon Bedrock (`bedrock-mantle`)](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock), `gcp.vertex_ai` pada Claude Models on Google Cloud (Google managed), dan `anthropic` di tempat lainnya. Ada di setiap span. |
| `anthropic.organization.id` | `string` | ID organisasi. |
| `anthropic.workspace.id` | `string` | ID workspace tempat pekerjaan dijalankan. |
| `user.id` | `string` | ID pengguna akhir Anda, jika Anda mengirimkannya di header W3C `baggage` dari permintaan, seperti yang ditunjukkan di [Mengidentifikasi pengguna akhir Anda](https://platform.claude.com/docs/id/manage-claude/opentelemetry/sdk#identify-your-end-users). Atribut ini ada pada span API dari permintaan dan span API di bawahnya, dengan [pengecualian untuk giliran](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-session-turn).<br />**Jangan masukkan alamat email ke dalam nilai ini.** Untuk melindungi privasi pengguna, API membuang setiap `user.id` yang berisi alamat email. |

### Atribut span permintaan

Setiap span untuk sebuah permintaan juga memiliki atribut berikut, kecuali jika deskripsinya menyatakan lain:

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `anthropic.request.id` | `string` | Nilai header respons `request-id`. |
| `http.request.method` | `string` | Metode HTTP dari permintaan, misalnya `POST`. |
| `http.route` | `string` | Path dari endpoint, dengan placeholder untuk parameter path-nya, misalnya `/v1/sessions/{session_id}`. |
| `http.response.status_code` | `int` | Kode status HTTP dari respons akhir. Untuk stream, kode status yang dikirim bersama header. Tidak ada jika tidak ada respons. |
| `server.address` | `string` | Host tujuan pengiriman permintaan, misalnya `api.anthropic.com`. |
| `server.port` | `int` | Port dari URL permintaan, atau port default dari skemanya ketika URL tidak memilikinya. |
| `url.scheme` | `string` | Skema dari URL, misalnya `https`. |
| `url.path` | `string` | Path dari URL, misalnya `/v1/messages`. |
| `url.query` | `string` | Query string dari URL, hanya berisi parameter query yang didefinisikan oleh endpoint. Tidak disertakan ketika tidak ada parameter tersebut. |
| `url.full` | `string` | URL permintaan. |
| `error.type` | `string` | [Tipe error](https://platform.claude.com/docs/id/api/errors#http-errors) dari permintaan yang gagal, misalnya `rate_limit_error`.<br />**SDK:** Juga nilai-nilai lain dalam [span SDK untuk permintaan](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-resources-method).<br />**API:** `api_error` ketika kegagalan di API mengakhiri permintaan atau stream-nya tanpa respons error. |

Span API untuk permintaan yang dikirim melalui platform cloud, seperti Claude Platform on AWS, tidak memiliki `server.address`, `server.port`, atau `url.full`.

### Atribut sesi

Dalam sesi Managed Agents, span memiliki atribut berikut. Span dari sebuah sesi dapat berada di lebih dari satu trace, jadi untuk menyusun tampilan sesi, seperti transkrip, [kelompokkan span-nya berdasarkan ID ini](https://platform.claude.com/docs/id/manage-claude/opentelemetry#a-managed-agents-session).

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `anthropic.session.id` | `string` | ID sesi. Tidak ada pada span dari metode yang tidak bekerja pada satu sesi, seperti [`anthropic.sessions.list`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-sessions-method). |
| `gen_ai.conversation.id` | `string` | ID thread sesi tempat span berada. [Opsi `conversation_id` (typescript, java, php: `conversationId`; csharp: `ConversationId`; go: `option.WithOpenTelemetryConversationID()`)](https://platform.claude.com/docs/id/manage-claude/opentelemetry/sdk#configure-the-sdk) SDK menggantinya dengan ID percakapan Anda sendiri. Tidak ada pada span SDK tanpa thread kecuali Anda mengatur opsi tersebut, dan pada span API untuk permintaan Sessions API selain permintaan ke satu thread. |

### Atribut konten

Atribut yang ditandai dengan <Badge>Konten</Badge> hanya ada pada span dengan [Konten lengkap](https://platform.claude.com/docs/id/manage-claude/opentelemetry#choose-a-content-mode), baik dari SDK maupun API. Ketika konten ini terlalu besar, SDK dan API memperpendeknya agar sesuai dengan [batas konten](https://platform.claude.com/docs/id/manage-claude/opentelemetry#content-limits) dan mengatur `anthropic.content.truncated` ke `true`. Jika pengamanan Anthropic menahan konten dari respons, span API juga tidak menyertakannya.

Atribut pesan adalah string JSON dalam format pesan dari konvensi GenAI OpenTelemetry. Setiap blok konten Anthropic menjadi satu bagian pesan konvensi GenAI, pada Messages API dan dalam event pesan Managed Agents seperti `agent.message`:

| Blok konten Anthropic | Bagian pesan konvensi GenAI |
| ----- | ----- |
| `text` | `text` |
| `tool_use`, `server_tool_use` | `tool_call`, dengan `anthropic_toolset_name` untuk blok `tool_use` yang memiliki `toolset_name`, seperti `computer` |
| `mcp_tool_use` | `tool_call` dengan `anthropic_mcp_server_name` |
| `tool_result`, `mcp_tool_result`, blok hasil dari alat server seperti `web_search_tool_result` | `tool_call_response` |
| `thinking` | `reasoning`, tanpa signature dari blok `thinking`. Tidak ada dalam span Managed Agents, karena event `agent.thinking` tidak menyertakan konten pemikiran. |
| Blok lainnya, seperti `image` | `type` dari blok tersebut dengan awalan `anthropic_`, seperti `anthropic_image`. Bagian tersebut tidak memiliki field lain. |

Setiap event penggunaan alat atau hasil alat Managed Agents juga menjadi satu bagian pesan konvensi GenAI:

| Event Managed Agents | Bagian pesan konvensi GenAI |
| ----- | ----- |
| `agent.tool_use`, `agent.custom_tool_use` | `tool_call` |
| `agent.mcp_tool_use` | `tool_call` dengan `anthropic_mcp_server_name` |
| `user.tool_result`, `user.custom_tool_result`, `agent.tool_result`, `agent.mcp_tool_result` | `tool_call_response` |

### Penggunaan token

Span yang memiliki atribut berikut menyatakannya di bagiannya masing-masing. Nilainya adalah untuk langkah dari span itu sendiri, misalnya permintaan atau permintaan model. Untuk menghitung setiap token satu kali, lihat [cara menghitung token dalam panduan](https://platform.claude.com/docs/id/manage-claude/opentelemetry#count-tokens).

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `gen_ai.usage.input_tokens` | `int` | Token input, termasuk pembacaan dan penulisan cache. |
| `gen_ai.usage.output_tokens` | `int` | Token output. |
| `gen_ai.usage.cache_write.input_tokens` | `int` | Token yang ditulis ke cache prompt. |
| `anthropic.usage.cache_creation.ephemeral_5m_input_tokens` | `int` | Token yang ditulis ke cache 5 menit. Hanya pada span untuk permintaan Messages API. Pada span SDK dari respons streaming, hanya token yang ditulis sebelum token output pertama. |
| `anthropic.usage.cache_creation.ephemeral_1h_input_tokens` | `int` | Token yang ditulis ke cache 1 jam. Hanya pada span untuk permintaan Messages API. Pada span SDK dari respons streaming, hanya token yang ditulis sebelum token output pertama. |
| `gen_ai.usage.cache_read.input_tokens` | `int` | Token yang dibaca dari cache prompt. |

Untuk permintaan Messages API, jumlah token dapat berbeda antara span API dan span SDK:

* **Span API:** Jumlah token dapat mencakup token yang tidak ditagihkan. Misalnya, [penolakan sebelum output apa pun](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#how-refusals-are-billed) tidak ditagihkan dalam beberapa kategori, tetapi span-nya tetap memiliki token-tokennya. Jumlah tersebut tetap dipertahankan bahkan ketika aplikasi membatalkan permintaan.
* **Span SDK:** Jumlah token adalah yang dilaporkan oleh respons. Untuk permintaan yang gagal atau dibatalkan, jumlahnya bisa lebih rendah daripada pada span API, atau tidak ada.

## Span

Sebuah span dapat berasal dari SDK di aplikasi atau dari API, sehingga setiap span dalam referensi ini mencantumkan sumbernya. Deskripsi yang diawali dengan **Messages API:** atau **Managed Agents:** berlaku untuk span dari produk tersebut. Deskripsi atribut yang diawali dengan sumber, seperti **SDK:** atau **API:**, berlaku untuk span dari sumber tersebut.

### `anthropic.messages.create`

* **Sumber:** SDK dan API.

* **Jenis:** `CLIENT` dari SDK, `SERVER` dari API.

* **Induk dari span SDK:** Span yang sedang aktif di aplikasi ketika aplikasi memanggil metode tersebut. Jika tidak ada span yang aktif, tidak ada induk.

* **Induk dari span API:** Span dalam header `traceparent` dari permintaan, yang merupakan span SDK ketika permintaan berasal dari SDK. Tanpa header tersebut, span API tidak memiliki induk. Lihat [cara mengirim header `traceparent`](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api#connect-api-spans-to-your-own-traces).

* **Anak dari span SDK:** Span API untuk permintaan tersebut.

* **Anak dari span API:**

  * Span [`anthropic.model_request`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-model-request).
  * [Span alat](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-tool-use-anthropic-mcp-tool-use-and-anthropic-custom-tool-use) untuk setiap penggunaan alat server atau alat konektor MCP yang dijalankan API dalam permintaan tersebut.
  * [Span klien MCP](https://platform.claude.com/docs/id/api/opentelemetry/spans#mcp-client-spans), kecuali yang untuk panggilan alat.
  * Span [`anthropic.compaction`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-compaction) untuk setiap compaction.

SDK memancarkan span ini untuk setiap permintaan Messages, baik di-stream maupun tidak.

API memancarkan span ini untuk setiap permintaan [`POST /v1/messages`](https://platform.claude.com/docs/id/api/messages/create) yang diautentikasinya.

API memancarkan satu span untuk sebuah permintaan, bahkan ketika [model fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback) melayaninya.

Span ini memiliki [atribut span permintaan](https://platform.claude.com/docs/id/api/opentelemetry/spans#request-span-attributes) dan [atribut penggunaan token](https://platform.claude.com/docs/id/api/opentelemetry/spans#token-usage). Span SDK juga memiliki atribut dari setiap [span SDK untuk permintaan](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-resources-method).

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `gen_ai.operation.name` | `string` | `chat` |
| `gen_ai.request.model` | `string` | [`model`](https://platform.claude.com/docs/id/api/messages/create#create.model) dari permintaan. |
| `gen_ai.response.id` | `string` | [`id`](https://platform.claude.com/docs/id/api/messages/create#message) dari respons. |
| `gen_ai.response.model` | `string` | Model yang melayani permintaan. Berbeda dari model yang diminta ketika permintaan menggunakan alias model, atau ketika [model fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback) melayani permintaan. |
| `anthropic.message.stop_reason` | `string` | [`stop_reason`](https://platform.claude.com/docs/id/api/messages#stop_reason) dari respons, misalnya `end_turn`. |
| `anthropic.message.stop_details.category` | `string` | Kategori penolakan dari respons, [`stop_details.category`](https://platform.claude.com/docs/id/api/messages#refusal_stop_details.category), misalnya `cyber`. |
| `anthropic.response.service_tier` | `string` | Tingkat layanan yang melayani permintaan: [`usage.service_tier`](https://platform.claude.com/docs/id/api/messages#usage) dari respons. Lihat [bagaimana permintaan ditetapkan ke tingkat layanan](https://platform.claude.com/docs/id/api/service-tiers#how-requests-get-assigned-tiers). |
| `gen_ai.response.time_to_first_chunk` | `double` | Hanya pada span dari respons streaming. Jumlah detik hingga event `content_block_delta` pertama dari stream, jika ada. |
| `gen_ai.usage.reasoning.output_tokens` | `int` | Token thinking, yang merupakan bagian dari token output. Tidak ada jika token thinking tidak dihitung terpisah dari token output lainnya, misalnya pada model yang responsnya tidak memiliki rincian untuk token output. |
| `anthropic.usage.compaction.input_tokens` | `int` | Token input dari [compaction](https://platform.claude.com/docs/id/build-with-claude/compaction) permintaan, termasuk pembacaan dan penulisan cache. Bukan bagian dari `gen_ai.usage.input_tokens`. Tidak ada jika permintaan tidak memiliki compaction. |
| `anthropic.usage.compaction.output_tokens` | `int` | Token output dari compaction permintaan. Bukan bagian dari `gen_ai.usage.output_tokens`. Tidak ada jika permintaan tidak memiliki compaction. |
| `gen_ai.request.max_tokens` | `int` | [`max_tokens`](https://platform.claude.com/docs/id/api/messages/create#create.max_tokens) dari permintaan. |
| `gen_ai.request.stream` | `boolean` | `true` ketika permintaan mengatur [`stream: true`](https://platform.claude.com/docs/id/api/messages/create#create.stream). Tidak ada jika sebaliknya. |
| `gen_ai.request.reasoning.level` | `string` | [`effort`](https://platform.claude.com/docs/id/api/messages/create#create.output_config.effort) dalam [`output_config`](https://platform.claude.com/docs/id/api/messages/create#create.output_config) dari permintaan. Tidak ada jika permintaan tidak mengaturnya. |
| `gen_ai.output.type` | `string` | `json` ketika permintaan mengatur format output ke JSON. Tidak ada jika sebaliknya. |
| `anthropic.request.service_tier` | `string` | [`service_tier`](https://platform.claude.com/docs/id/api/messages/create#create.service_tier) dari permintaan. Tidak ada jika permintaan tidak mengaturnya. |
| `anthropic.thinking.type` | `string` | [`thinking.type`](https://platform.claude.com/docs/id/api/messages/create#create.thinking) dari permintaan. Tidak ada jika permintaan tidak mengaturnya. |
| `anthropic.thinking.budget_tokens` | `int` | [`budget_tokens`](https://platform.claude.com/docs/id/api/messages#thinking_config_enabled.budget_tokens) dalam objek [`thinking`](https://platform.claude.com/docs/id/api/messages/create#create.thinking) dari permintaan. Tidak ada jika permintaan tidak mengaturnya. |
| `anthropic.beta` | `string[]` | Nama-nama beta dalam header [`anthropic-beta`](https://platform.claude.com/docs/id/api/beta/messages/create#create.betas) dari permintaan. |
| `gen_ai.system_instructions` | `string` | <Badge>Konten</Badge> String JSON yang mengikuti skema OpenTelemetry [`SystemInstructions`](https://github.com/open-telemetry/semantic-conventions-genai/blob/e57c543b4889619eb2a05702471937db5119165d/model/gen-ai/gen-ai-system-instructions.json). Prompt [`system`](https://platform.claude.com/docs/id/api/messages/create#create.system) dari permintaan. |
| `gen_ai.input.messages` | `string` | <Badge>Konten</Badge> String JSON yang mengikuti skema OpenTelemetry [`InputMessages`](https://github.com/open-telemetry/semantic-conventions-genai/blob/e57c543b4889619eb2a05702471937db5119165d/model/gen-ai/gen-ai-input-messages.json). [`messages`](https://platform.claude.com/docs/id/api/messages/create#create.messages) dari permintaan. |
| `gen_ai.output.messages` | `string` | <Badge>Konten</Badge> String JSON yang mengikuti skema OpenTelemetry [`OutputMessages`](https://github.com/open-telemetry/semantic-conventions-genai/blob/e57c543b4889619eb2a05702471937db5119165d/model/gen-ai/gen-ai-output-messages.json). [`content`](https://platform.claude.com/docs/id/api/messages/create#message) dari respons, sebagai satu pesan `assistant`.<br />**SDK:** Pada stream, hanya ketika aplikasi membaca stream seperti yang dijelaskan dalam [Penelusuran stream](https://platform.claude.com/docs/id/manage-claude/opentelemetry/sdk#trace-a-stream).<br />**API:** Pada stream yang gagal atau yang dihentikan oleh aplikasi, hanya ketika API sudah menyelesaikan respons. |
| `gen_ai.request.stop_sequences` | `string[]` | <Badge>Konten</Badge> [`stop_sequences`](https://platform.claude.com/docs/id/api/messages/create#create.stop_sequences) dari permintaan. |

Span untuk sebuah permintaan tidak memiliki jumlah penggunaan alat server dari respons, seperti `web_search_requests`. Sebagai gantinya, API memancarkan [span alat](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-tool-use-anthropic-mcp-tool-use-and-anthropic-custom-tool-use) untuk setiap penggunaan alat server.

### `anthropic.messages.create` untuk permintaan dalam Message Batch

Sama seperti span [`anthropic.messages.create`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-messages-create) dari API, kecuali untuk perbedaan dan atribut tambahan berikut:

* **Sumber:** API, ketika memproses permintaan dalam [Message Batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing).
* **Induk:** Tidak ada.
* **Atribut yang tidak ada:** `user.id`, `anthropic.request.service_tier`, dan [atribut span permintaan](https://platform.claude.com/docs/id/api/opentelemetry/spans#request-span-attributes) selain `error.type`.

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `anthropic.message.batch.id` | `string` | ID dari batch tempat permintaan berada. |
| `anthropic.message.batch.request.custom_id` | `string` | [`custom_id`](https://platform.claude.com/docs/id/api/messages/batches/create#create.requests.custom_id) dari permintaan, yang juga melabeli entri permintaan tersebut dalam hasil batch. |

API dapat memproses sebuah permintaan lebih dari sekali, sehingga sebuah permintaan dapat memiliki lebih dari satu span, masing-masing dalam trace-nya sendiri. Jika sebuah percobaan gagal dan API mencobanya ulang, span dari percobaan tersebut dapat memiliki status `ERROR` meskipun permintaan berhasil kemudian. Hasil batch memuat hasil akhir dari setiap permintaan. Dengan [Konten lengkap](https://platform.claude.com/docs/id/manage-claude/opentelemetry#choose-a-content-mode), hanya trace untuk percobaan yang menghasilkan hasil tersebut yang memiliki balasan dan konten pada span alat.

Batch yang besar dapat mengirim banyak span. Jika tujuan Anda tidak dapat mengimbangi, API membuang span-span ini sebelum span untuk permintaan Anda yang lain. Untuk menonaktifkan span-span ini untuk sebuah batch, kirim permintaan pembuatannya dengan [header `traceparent`](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api#connect-api-spans-to-your-own-traces) dengan flag sampled dimatikan, misalnya `traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-00`. Di SDK, flag tersebut mengikuti sampler Anda.

### `anthropic.chat.completions.create`

Sama seperti span [`anthropic.messages.create`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-messages-create) dari API, kecuali untuk sumber, anak, dan atribut berikut:

* **Sumber:** API, untuk setiap permintaan terautentikasi ke [endpoint yang kompatibel dengan OpenAI](https://platform.claude.com/docs/id/cli-sdks-libraries/libraries/openai-sdk), `POST /v1/chat/completions`.
* **Anak:** Span [`anthropic.model_request`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-model-request) untuk setiap permintaan model.

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `gen_ai.response.finish_reasons` | `string[]` | `finish_reason` dari respons, misalnya `["stop"]`. Span memilikinya sebagai pengganti `anthropic.message.stop_reason` dan `anthropic.message.stop_details.category`. |
| `anthropic.request.id` | `string` | Nilai header respons `x-request-id`. |
| `gen_ai.response.time_to_first_chunk` | `double` | Hanya pada span dari respons streaming. Jumlah detik hingga chunk pertama yang memiliki konten atau penggunaan alat. |
| `gen_ai.output.messages` | `string` | <Badge>Konten</Badge> Sama seperti pada `anthropic.messages.create`, hanya dengan teks dan penggunaan alat yang dikembalikan oleh endpoint. |

Endpoint menerjemahkan permintaan Anda menjadi permintaan Messages API, sehingga apa yang dinyatakan halaman ini tentang permintaan Messages API juga berlaku di sini. Atribut lain yang berasal dari field permintaan atau respons memiliki nilai Messages API, yang dapat berbeda dari apa yang Anda kirim atau terima. Misalnya, `anthropic.thinking.type` bernilai `adaptive` ketika endpoint [mengonversi `enabled` menjadi adaptive thinking](https://platform.claude.com/docs/id/cli-sdks-libraries/libraries/openai-sdk#thinking-support).

### `anthropic.messages.count_tokens`

* **Sumber:** SDK dan API, untuk permintaan [`POST /v1/messages/count_tokens`](https://platform.claude.com/docs/id/api/messages/count_tokens).
* **Jenis dan induk:** Sama seperti untuk [`anthropic.messages.create`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-messages-create).
* **Anak dari span SDK:** Span API untuk permintaan tersebut.
* **Anak dari span API:** Tidak ada.

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `gen_ai.request.model` | `string` | Hanya pada span SDK. Model dari permintaan. |
| `anthropic.message.count_tokens.input_tokens` | `int` | Hanya pada span SDK. Jumlah token dalam respons. Jumlah ini bukan penggunaan. Jangan sertakan saat Anda menjumlahkan penggunaan token. |

### `anthropic.sessions.create`

Sama seperti [`anthropic.sessions.<method>`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-sessions-method), kecuali untuk anak dan atribut berikut:

* **Anak dari span SDK:** Span API untuk permintaan tersebut.
* **Anak dari span API:** Span [`anthropic.session.turn`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-session-turn) untuk giliran pertama dan setiap percobaan ulangnya, ketika permintaan memiliki [`initial_events`](https://platform.claude.com/docs/id/api/beta/sessions/create#create.initial_events) yang tidak kosong, ditambah [span klien MCP](https://platform.claude.com/docs/id/api/opentelemetry/spans#mcp-client-spans).

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `gen_ai.agent.id` | `string` | ID agen yang menjadi dasar pembuatan sesi. |
| `gen_ai.agent.name` | `string` | Nama agen tersebut.<br />**SDK:** Tidak ada jika permintaan gagal. |
| `gen_ai.request.model` | `string` | Model dari agen tersebut, yang menjalankan thread utama.<br />**SDK:** Tidak ada jika permintaan gagal. |
| `anthropic.session.environment.id` | `string` | ID environment dari sesi. |

### `anthropic.sessions.events.send`

Sama seperti [`anthropic.sessions.<method>`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-sessions-method), kecuali untuk anak dari span API.

* **Anak dari span SDK:** Span API untuk permintaan tersebut.
* **Anak dari span API:** Span [`anthropic.session.turn`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-session-turn) dari setiap giliran yang dimulai karena event dari permintaan tersebut, ditambah [span klien MCP](https://platform.claude.com/docs/id/api/opentelemetry/spans#mcp-client-spans).

### `anthropic.sessions.update`

Sama seperti [`anthropic.sessions.<method>`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-sessions-method), kecuali untuk anak dari span API.

* **Anak dari span SDK:** Span API untuk permintaan tersebut.
* **Anak dari span API:** Span [`anthropic.session.turn`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-session-turn) dari setiap giliran yang dilanjutkan karena permintaan menaikkan atau menghapus [anggaran sesi](https://platform.claude.com/docs/id/managed-agents/budgets#resume-a-session-at-its-budget), ditambah [span klien MCP](https://platform.claude.com/docs/id/api/opentelemetry/spans#mcp-client-spans).

### `anthropic.session.turn`

Sebuah giliran adalah pekerjaan yang dilakukan agen pada [thread sesi](https://platform.claude.com/docs/id/managed-agents/session-threads) untuk satu pemicu, seperti sebuah pesan. Giliran dimulai ketika thread-nya memasuki status `running` dan berakhir ketika thread meninggalkan status tersebut. Jika agen membaca pesan baru selama sebuah giliran, giliran tersebut berakhir dan giliran lain dimulai. Pada thread yang menggunakan [alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools), pesan tersebut justru bergabung ke giliran saat ini.

* **Sumber:** API, untuk sesi Managed Agents.

* **Jenis:** `INTERNAL`.

* **Induk:** Bergantung pada apa yang memulai giliran, seperti yang ditunjukkan tabel setelah daftar ini.

* **Anak:**

  * Span [`anthropic.model_request`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-model-request).
  * Span [`anthropic.compaction`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-compaction) untuk setiap compaction yang selesai dalam giliran.
  * Span alat setiap kali API menjalankan alat dalam giliran, kecuali dalam [kasus yang tercantum di bagian span alat](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-tool-use-anthropic-mcp-tool-use-and-anthropic-custom-tool-use).
  * [Span klien MCP](https://platform.claude.com/docs/id/api/opentelemetry/spans#mcp-client-spans), kecuali yang untuk panggilan alat.
  * Span `anthropic.session.turn` untuk setiap giliran pada thread lain yang dimulai oleh giliran ini atau balasannya.
  * Span [`anthropic.session.outcome_evaluation`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-session-outcome-evaluation) untuk setiap iterasi evaluasi hasil yang dimulai oleh giliran ini.

| Apa yang memulai giliran | Span induk |
| ----- | ----- |
| Permintaan yang membuat sesi dengan [`initial_events`](https://platform.claude.com/docs/id/api/beta/sessions/create#create.initial_events) | Span [`anthropic.sessions.create`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-sessions-create) untuk permintaan tersebut |
| Event yang dikirim oleh sebuah permintaan, seperti [`user.message`](https://platform.claude.com/docs/id/api/beta/sessions/events#beta_managed_agents_user_message_event) | Span [`anthropic.sessions.events.send`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-sessions-events-send) untuk permintaan tersebut. Jika giliran membaca beberapa pesan, span untuk permintaan dari pesan pertama. |
| Permintaan yang menaikkan atau menghapus anggaran sesi | Span [`anthropic.sessions.update`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-sessions-update) untuk permintaan tersebut |
| Giliran pada thread lain, yang memulai giliran ini atau yang balasannya memulainya | Span `anthropic.session.turn` untuk giliran tersebut |
| Percobaan ulang setelah event [`session.thread_status_rescheduled`](https://platform.claude.com/docs/id/api/beta/sessions/events#beta_managed_agents_session_thread_status_rescheduled_event) | Induk dari span giliran yang dicoba ulang |
| Hal lain apa pun, seperti berakhirnya [eksekusi workflow](https://platform.claude.com/docs/id/managed-agents/workflow-runs) | Tidak ada, sehingga span memulai trace baru |

Status tidak diatur ketika event `user.interrupt` mengakhiri giliran atau ketika pesan baru mengakhirinya sebelum agen memberikan respons akhirnya.

Span dari sebuah giliran mengikuti [flag sampled](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api#connect-api-spans-to-your-own-traces) dari permintaan yang mengarah ke giliran tersebut. API tetap memancarkan giliran yang dimulai ketika eksekusi workflow berakhir, bahkan ketika permintaan sesi tersebut memiliki flag yang dimatikan. Ketika pesan baru mengakhiri giliran yang tidak dipancarkan API, API juga tidak memancarkan giliran berikutnya.

Span dari sebuah giliran memiliki [`user.id`](https://platform.claude.com/docs/id/api/opentelemetry/spans#user.id) hanya jika semua pesan dalam giliran tersebut memiliki ID yang sama. Setelah pesan dengan ID yang berbeda, span di bawah giliran tersebut juga tidak memilikinya.

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `gen_ai.operation.name` | `string` | `invoke_agent` |
| `gen_ai.agent.id` | `string` | ID agen yang menjalankan thread dari giliran tersebut. Tidak ada pada thread [advisor](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#advisor-threads). |
| `gen_ai.agent.name` | `string` | Nama agen tersebut. `anthropic.advisor` pada thread advisor. |
| `gen_ai.agent.description` | `string` | Deskripsi agen tersebut. Tidak ada pada thread advisor atau ketika agen tidak memilikinya. |
| `gen_ai.request.model` | `string` | Model dari agen tersebut. Pada thread advisor, model dari advisor. |
| `anthropic.session.turn.stop_reason` | `string` | Alasan giliran berakhir: [`stop_reason.type`](https://platform.claude.com/docs/id/api/beta/sessions/events#beta_managed_agents_session_thread_status_idle_event) dari event [`session.thread_status_idle`](https://platform.claude.com/docs/id/api/beta/sessions/events#beta_managed_agents_session_thread_status_idle_event), misalnya `requires_action`. Tidak ada jika thread tidak menjadi idle. |
| `error.type` | `string` | [`error.type`](https://platform.claude.com/docs/id/api/beta/sessions/events#beta_managed_agents_session_error_event) dari event [`session.error`](https://platform.claude.com/docs/id/api/beta/sessions/events#beta_managed_agents_session_error_event) yang mengakhiri giliran, jika giliran gagal. |
| `gen_ai.system_instructions` | `string` | <Badge>Konten</Badge> String JSON yang mengikuti skema OpenTelemetry [`SystemInstructions`](https://github.com/open-telemetry/semantic-conventions-genai/blob/e57c543b4889619eb2a05702471937db5119165d/model/gen-ai/gen-ai-system-instructions.json). Prompt sistem yang berlaku untuk giliran tersebut. Hanya ada pada giliran pertama sebuah thread. Tidak ada pada thread advisor. |
| `gen_ai.input.messages` | `string` | <Badge>Konten</Badge> String JSON yang mengikuti skema OpenTelemetry [`InputMessages`](https://github.com/open-telemetry/semantic-conventions-genai/blob/e57c543b4889619eb2a05702471937db5119165d/model/gen-ai/gen-ai-input-messages.json). Event input dari giliran tersebut: pesan pengguna dan hasil alat, event [`system.message`](https://platform.claude.com/docs/id/api/beta/sessions/events#beta_managed_agents_system_message_event_params), dan pesan dari thread lain. Tidak ada pada thread advisor. |
| `gen_ai.output.messages` | `string` | <Badge>Konten</Badge> String JSON yang mengikuti skema OpenTelemetry [`OutputMessages`](https://github.com/open-telemetry/semantic-conventions-genai/blob/e57c543b4889619eb2a05702471937db5119165d/model/gen-ai/gen-ai-output-messages.json). Event output dari giliran tersebut: pesan, penggunaan alat, dan hasil alat dari agen. |

### `anthropic.model_request`

* **Sumber:** API, untuk permintaan Messages API dan sesi Managed Agents.

* **Jenis:** `INTERNAL`.

* **Induk:** Span dari langkah yang membuat permintaan model:

  * Span dari permintaan API, seperti [`anthropic.messages.create`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-messages-create).
  * Span [`anthropic.session.turn`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-session-turn).
  * Span [`anthropic.compaction`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-compaction).
  * [Span alat](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-tool-use-anthropic-mcp-tool-use-and-anthropic-custom-tool-use) pada Messages API, jika alat tersebut memanggil model, seperti [alat advisor](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool).

* **Anak:** Tidak ada.

Permintaan model adalah satu kali eksekusi model. Sebuah permintaan API dapat memiliki beberapa, misalnya satu sebelum dan satu setelah API menjalankan alat server.

Span ini memiliki [atribut penggunaan token](https://platform.claude.com/docs/id/api/opentelemetry/spans#token-usage). Pada span dari permintaan API, atribut-atribut ini adalah total hanya untuk permintaan model yang berada langsung di bawahnya.

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `gen_ai.operation.name` | `string` | `chat`. Tidak ada ketika induknya adalah span dari permintaan API, yang memilikinya sebagai gantinya. |
| `gen_ai.request.model` | `string` | Model yang diminta oleh permintaan model. |
| `gen_ai.response.model` | `string` | Hanya pada span untuk permintaan Messages API. Model yang menjalankan permintaan model. |
| `error.type` | `string` | [Tipe error](https://platform.claude.com/docs/id/api/errors#http-errors), jika permintaan model gagal, misalnya `rate_limit_error`. `api_error` jika gagal tanpa respons error.<br />**Alat advisor:** `error_code` dari [hasil error](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool#error-results) alat tersebut. |

### `anthropic.tool_use`, `anthropic.mcp_tool_use`, dan `anthropic.custom_tool_use`

* **Sumber:** SDK dan API.

* **Nama:** `anthropic.tool_use <tool>`, `anthropic.mcp_tool_use <tool>`, atau `anthropic.custom_tool_use <tool>`, dengan `<tool>` adalah nama alat.

* **Jenis:** `INTERNAL`.

* **Induk dari span SDK:** Span yang sedang aktif di aplikasi ketika alat dimulai, yang dalam Tool runner Messages adalah span [`anthropic.messages.tool_runner`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-messages-tool-runner). Jika tidak ada span yang aktif, tidak ada induk.

* **Induk dari span API:**

  * **Messages API:** Span [`anthropic.messages.create`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-messages-create) untuk permintaan tempat API menjalankan alat tersebut.
  * **Managed Agents tanpa alat asinkron:** Span [`anthropic.session.turn`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-session-turn) dari giliran tempat alat dijalankan. Untuk penggunaan alat yang menunggu event [`user.tool_confirmation`](https://platform.claude.com/docs/id/api/beta/sessions/events#beta_managed_agents_user_tool_confirmation_event), itu adalah giliran yang dimulai karena konfirmasi tersebut.
  * **Managed Agents dengan [alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools):** Span `anthropic.session.turn` dari giliran tempat alat dijalankan. Skrip yang ditulis agen untuk memanggil alat-alatnya tidak memiliki span. Jika thread berstatus `running` ketika membaca `user.tool_confirmation`, tidak ada span giliran yang dimulai. Penggunaan alat dan konfirmasinya kemudian dapat berada dalam satu span giliran. Jika konfirmasi membawa thread yang idle ke `running`, konfirmasi tersebut memulai span giliran, bahkan ketika panggilan lain masih menunggu aplikasi.
  * Untuk penggunaan alat dari kode yang dijalankan oleh alat lain, span alat dari alat tersebut. Pada Messages API, alat tersebut adalah [alat eksekusi kode](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool).

* **Anak dari span SDK:** Span yang dimulai oleh kode alat tersebut.

* **Anak dari span API:** Span untuk langkah-langkah di dalam penggunaan alat, seperti span alat untuk `web_search` ketika kode yang dijalankan oleh alat eksekusi kode menggunakannya, atau [span klien MCP](https://platform.claude.com/docs/id/api/opentelemetry/spans#mcp-client-spans) untuk panggilan alat MCP.

Awalan nama span bergantung pada jenis alat:

* `anthropic.tool_use <tool>` adalah span dari setiap penggunaan [alat server](https://platform.claude.com/docs/id/agents-and-tools/tool-use/server-tools) pada Messages API atau alat dari toolset agen Managed Agents. API menjalankan alat-alat toolset agen, kecuali dalam [sandbox yang di-host sendiri](https://platform.claude.com/docs/id/manage-claude/opentelemetry/sdk#trace-a-self-hosted-sandbox), tempat environment worker menjalankannya.
* `anthropic.mcp_tool_use <tool>` adalah span dari setiap penggunaan alat MCP, di SDK, pada Messages API, dan pada Managed Agents. Di SDK, ini adalah alat dari helper MCP yang dijalankan oleh [tool runner Messages](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner) atau [tool runner sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-reference#session-tool-runner). Pada Messages API, alat berasal dari [konektor MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector). Pada Managed Agents, jika [koneksi ke server MCP gagal](https://platform.claude.com/docs/id/managed-agents/mcp-connector#handle-connection-and-authentication-failures), nama span tidak menyertakan nama alat.
* `anthropic.custom_tool_use <tool>` adalah span dari setiap penggunaan alat yang didefinisikan oleh aplikasi dan dijalankan oleh tool runner. Hanya SDK yang memancarkan span ini.

API tidak memancarkan span alat dalam kasus berikut:

* Model meminta untuk menggunakan alat yang dijalankan oleh aplikasi, seperti [alat kustom](https://platform.claude.com/docs/id/managed-agents/tools). Jika tool runner di SDK menjalankan alat tersebut, tool runner yang memancarkan span-nya.
* **Managed Agents:** Agen menggunakan alat yang berjalan di sandbox yang di-host sendiri. Worker di SDK, yang menjalankan alat tersebut, memancarkan span-nya. Lihat [cara melacak sandbox yang di-host sendiri](https://platform.claude.com/docs/id/manage-claude/opentelemetry/sdk#trace-a-self-hosted-sandbox).
* **Managed Agents:** Agen menggunakan alat [multiagen](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration) atau [alat advisor](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#give-the-session-an-advisor).
* **Managed Agents:** Agen meminta untuk menggunakan alat, tetapi server menolak penggunaan tersebut berdasarkan [kebijakan izin `auto`](https://platform.claude.com/docs/id/managed-agents/permission-policies#let-the-server-evaluate-each-call-with-auto), atau aplikasi menolaknya dalam event [`user.tool_confirmation`](https://platform.claude.com/docs/id/api/beta/sessions/events#beta_managed_agents_user_tool_confirmation_event).

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `gen_ai.operation.name` | `string` | `execute_tool` |
| `gen_ai.tool.name` | `string` | Nama alat, misalnya `bash`. Pada span API, nama alat MCP tidak menyertakan nama server. Pada Managed Agents, jika koneksi ke server MCP gagal, nilainya adalah nama yang dihasilkan model dan hanya ada pada span dengan Konten lengkap. |
| `gen_ai.tool.call.id` | `string` | **Messages API:** `id` dari blok tempat model meminta untuk menggunakan alat: blok [`tool_use`](https://platform.claude.com/docs/id/api/messages#tool_use_block), [`server_tool_use`](https://platform.claude.com/docs/id/api/messages#server_tool_use_block), atau [`mcp_tool_use`](https://platform.claude.com/docs/id/api/beta/messages#beta_mcp_tool_use_block).<br />**Managed Agents:** ID event tempat agen meminta untuk menggunakan alat: event [`agent.tool_use`](https://platform.claude.com/docs/id/api/beta/sessions/events#beta_managed_agents_agent_tool_use_event), [`agent.mcp_tool_use`](https://platform.claude.com/docs/id/api/beta/sessions/events#beta_managed_agents_agent_mcp_tool_use_event), atau [`agent.custom_tool_use`](https://platform.claude.com/docs/id/api/beta/sessions/events#beta_managed_agents_agent_custom_tool_use_event). |
| `anthropic.mcp.server.name` | `string` | Hanya pada span API dari alat MCP. Nama server MCP dari alat tersebut. Pada Messages API, [`server_name`](https://platform.claude.com/docs/id/api/beta/messages#beta_mcp_tool_use_block.server_name) dari blok [`mcp_tool_use`](https://platform.claude.com/docs/id/api/beta/messages#beta_mcp_tool_use_block). |
| `anthropic.toolset.name` | `string` | `toolset_name` dari blok [`tool_use`](https://platform.claude.com/docs/id/api/messages#tool_use_block), seperti `computer`, jika ada. |
| `gen_ai.conversation.id` | `string` | ID thread sesi, seperti yang dijelaskan dalam [Atribut sesi](https://platform.claude.com/docs/id/api/opentelemetry/spans#session-attributes). Dalam Tool runner Messages, ID percakapan yang diteruskan dengan [opsi `conversation_id` (typescript, java, php: `conversationId`; csharp: `ConversationId`; go: `option.WithOpenTelemetryConversationID()`)](https://platform.claude.com/docs/id/manage-claude/opentelemetry/sdk#configure-the-sdk), dan tidak ada jika tidak diteruskan. Tidak ada pada span API untuk permintaan Messages API. |
| `anthropic.session.id` | `string` | ID sesi. Tidak ada untuk penggunaan alat di luar sesi Managed Agents, seperti pada Messages API atau dalam Tool runner Messages. |
| `anthropic.session.thread.id` | `string` | Hanya pada span SDK dari tool runner sesi. ID thread sesi. Tidak ada untuk penggunaan alat pada thread utama. |
| `anthropic.tool.evaluated_permission` | `string` | Hanya pada span yang dipancarkan API dalam sesi Managed Agents. Hasil evaluasi [kebijakan izin](https://platform.claude.com/docs/id/managed-agents/permission-policies) untuk penggunaan alat: `allow` atau `ask`. |
| `error.type` | `string` | Tipe error, jika penggunaan alat gagal: `tool_error` ketika kode alat memunculkan error atau ketika alat mengembalikan hasil error.<br />**API:** Pada Messages API, hasil error dari alat server sebagai gantinya memiliki [`error_code`](https://platform.claude.com/docs/id/api/messages#web_search_tool_result_error_code)-nya, misalnya `max_uses_exceeded`. Pada Managed Agents, jika koneksi ke server MCP gagal, `mcp_authentication_failed_error` ketika autentikasi gagal, selain itu `mcp_connection_failed_error`. Jika permintaan gagal selama penggunaan alat, [tipe error](https://platform.claude.com/docs/id/api/errors#http-errors) dari permintaan tersebut. |
| `gen_ai.tool.description` | `string` | Hanya pada span SDK. Deskripsi dalam definisi alat. Tidak ada jika deskripsi kosong. |
| `gen_ai.tool.type` | `string` | Hanya pada span SDK. `function` |
| `gen_ai.tool.call.arguments` | `string` | <Badge>Konten</Badge> String JSON yang mengikuti skema OpenTelemetry [`ToolCallArguments`](https://github.com/open-telemetry/semantic-conventions-genai/blob/e57c543b4889619eb2a05702471937db5119165d/model/gen-ai/gen-ai-tool-call-arguments.json). [`input`](https://platform.claude.com/docs/id/api/messages#tool_use_block) dari penggunaan alat. |
| `anthropic.tool_result.content` | `string` | <Badge>Konten</Badge> String JSON dengan array blok konten. `content` dari hasil alat yang dikembalikan ke model. Juga untuk hasil error, kecuali pada Managed Agents ketika koneksi ke server MCP gagal. `content` berupa string menjadi array dengan satu blok [`text`](https://platform.claude.com/docs/id/api/messages#text_block).<br />**API:** Pada Messages API, `content` hasil alat server yang berupa satu objek, seperti `code_execution_result`, menjadi array dengan objek tersebut. |

### Span klien MCP

* **Sumber:** API, untuk setiap permintaan atau notifikasi yang dikirimnya ke server MCP melalui [konektor MCP Messages API](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector) atau [konektor MCP Managed Agents](https://platform.claude.com/docs/id/managed-agents/mcp-connector).

* **Nama:** Metode MCP, misalnya `initialize` atau `tools/list`. Untuk panggilan alat, `tools/call <tool>`, dengan `<tool>` adalah nama alat.

* **Jenis:** `CLIENT`.

* **Induk:** Untuk permintaan `tools/call` dan pesan apa pun tentangnya, seperti pembatalannya, span [`anthropic.mcp_tool_use`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-tool-use-anthropic-mcp-tool-use-and-anthropic-custom-tool-use) untuk penggunaan alat tersebut. Untuk pesan lainnya:

  * **Messages API:** Span [`anthropic.messages.create`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-messages-create) untuk permintaan tersebut.
  * **Managed Agents, selama giliran:** Span [`anthropic.session.turn`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-session-turn).
  * **Managed Agents, saat giliran sedang dimulai:** Induk dari span giliran tersebut, jika ada.
  * **Managed Agents, sebelum event pertama sesi:** Span [`anthropic.sessions.create`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-sessions-create).
  * **Managed Agents, pada waktu lainnya:** Tidak ada.

* **Anak:** Tidak ada dari API. Server MCP Anda dapat [menambahkan span-nya sendiri](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api#trace-context-for-mcp-servers).

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `mcp.method.name` | `string` | Metode MCP, misalnya `tools/list`. |
| `mcp.protocol.version` | `string` | Versi MCP yang dikirim API bersama pesan. |
| `anthropic.mcp.server.name` | `string` | `name` server dalam `mcp_servers` (java, php: `mcpServers`; csharp: `McpServers`; go: `MCPServers`) dari permintaan atau agen. |
| `gen_ai.tool.name` | `string` | Hanya pada span `tools/call`. Nama alat, sama seperti pada span `anthropic.mcp_tool_use`-nya. |
| `jsonrpc.request.id` | `string` | `id` JSON-RPC dari pesan. Tidak ada pada notifikasi. |
| `server.address` | `string` | Host dalam `url` server. |
| `server.port` | `int` | Port dalam `url` server, atau port default dari skemanya. |
| `network.protocol.name` | `string` | `http` |
| `network.transport` | `string` | `tcp` |
| `rpc.status_code` | `string` | `code` dari error JSON-RPC, jika server mengembalikannya, misalnya `-32602`. |
| `error.type` | `string` | Jika pesan gagal, sebuah nilai dari tabel berikutnya. |

`error.type` dari pesan yang gagal berasal dari baris pertama yang berlaku:

| Apa yang gagal | `error.type` |
| ----- | ----- |
| Server mengembalikan error JSON-RPC | `code` dari error tersebut, misalnya `-32602` |
| Permintaan Messages API gagal lebih dulu | [Tipe error](https://platform.claude.com/docs/id/api/errors#http-errors) dari permintaan |
| Permintaan `tools/call` atau pesan tentangnya | `tool_error` |
| Menghubungkan ke server atau mencantumkan alat-alatnya | **Messages API:** `invalid_request_error`, atau `tool_error` ketika API terhubung untuk penggunaan alat.<br />**Managed Agents:** `mcp_authentication_failed_error` jika autentikasi gagal, selain itu `mcp_connection_failed_error`. |

Status permintaan `server/discover` tidak diatur ketika API kemudian terhubung dengan `initialize` sebagai gantinya, meskipun server mengembalikan error.

### `anthropic.compaction`

* **Sumber:** API, untuk permintaan Messages API dan sesi Managed Agents.
* **Jenis:** `INTERNAL`.
* **Induk:** Span dari permintaan atau giliran tempat API melakukan compaction pada konteks: [`anthropic.messages.create`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-messages-create) atau [`anthropic.session.turn`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-session-turn).
* **Anak:** Span [`anthropic.model_request`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-model-request) untuk setiap permintaan model dari compaction.

Model dan [penggunaan token](https://platform.claude.com/docs/id/api/opentelemetry/spans#token-usage) dari compaction berada di span `anthropic.model_request`-nya.

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `error.type` | `string` | Hanya pada span untuk permintaan Messages API. [Jenis error](https://platform.claude.com/docs/id/api/errors#http-errors) dari permintaan API, jika permintaan gagal selama compaction. |

### `anthropic.session.outcome_evaluation`

* **Sumber:** API, untuk sesi Managed Agents.
* **Jenis:** `INTERNAL`.
* **Induk:** Span [`anthropic.session.turn`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-session-turn) dari giliran yang memulai iterasi, bahkan jika giliran tersebut berakhir sebelum iterasi.
* **Anak:** Tidak ada.

Status tidak diatur ketika hasilnya `interrupted` dan `OK` untuk hasil lainnya.

Span ini memiliki empat [atribut penggunaan token](https://platform.claude.com/docs/id/api/opentelemetry/spans#token-usage) `gen_ai.usage.*`.

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `anthropic.session.outcome.id` | `string` | ID dari outcome yang dievaluasi oleh iterasi. |
| `anthropic.session.outcome_evaluation.result` | `string` | Hasil dari iterasi: `satisfied`, `needs_revision`, `max_iterations_reached`, `failed`, atau `interrupted`. |
| `anthropic.session.outcome_evaluation.iteration` | `int` | Nomor iterasi. |
| `anthropic.session.outcome_evaluation.explanation` | `string` | <Badge>Konten</Badge> Penjelasan hasil dari grader, sebagai teks biasa. |

### `anthropic.messages.tool_runner`

* **Sumber:** SDK.
* **Jenis:** `INTERNAL`.
* **Induk:** Span yang sedang aktif di aplikasi ketika loop dimulai, atau tidak ada jika tidak ada span yang aktif.
* **Anak:** Span [`anthropic.messages.create`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-messages-create) untuk setiap permintaan dalam loop dan [span alat](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-tool-use-anthropic-mcp-tool-use-and-anthropic-custom-tool-use) dari setiap penggunaan alat yang dijalankan oleh runner.

Span berakhir bersama loop. Jika aplikasi menghentikan runner, status tidak diatur. Jika kode sebuah alat memunculkan error, span alatnya memiliki status `ERROR` dan loop berlanjut. Span ini tidak memiliki atribut penggunaan, jadi bacalah penggunaan dari anak-anak [`anthropic.messages.create`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-messages-create)-nya.

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `gen_ai.operation.name` | `string` | `invoke_agent` |
| `gen_ai.request.model` | `string` | Model dari permintaan pertama dalam loop. |
| `gen_ai.conversation.id` | `string` | ID percakapan yang diteruskan dengan [opsi `conversation_id` (typescript, java, php: `conversationId`; csharp: `ConversationId`; go: `option.WithOpenTelemetryConversationID()`)](https://platform.claude.com/docs/id/manage-claude/opentelemetry/sdk#configure-the-sdk). Tidak ada jika opsi tersebut tidak diberikan. |
| `error.type` | `string` | [Jenis error](https://platform.claude.com/docs/id/api/errors#http-errors) dari permintaan yang mengakhiri loop, jika loop gagal. `client_error` ketika runner itu sendiri gagal. |
| `gen_ai.output.type` | `string` | `json` ketika permintaan mengatur format output ke JSON. Tidak ada jika sebaliknya. |

### `anthropic.messages.batches.<method>`

* **Sumber:** SDK dan API, untuk permintaan [Message Batches API](https://platform.claude.com/docs/id/build-with-claude/batch-processing#message-batches-api).
* **Jenis dan induk:** Sama seperti untuk [`anthropic.messages.create`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-messages-create).
* **Anak dari span SDK:** Span API untuk permintaan tersebut.
* **Anak dari span API:** Tidak ada.

Span SDK juga memiliki atribut dari setiap [span SDK untuk sebuah permintaan](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-resources-method).

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `anthropic.message.batch.id` | `string` | ID dari batch yang ditangani oleh metode, atau untuk `create`, ID dari batch baru. Tidak ada pada `list` dan pada `create` yang gagal. |
| `anthropic.message.batch.request_count` | `int` | Hanya pada `create`. Jumlah item dalam array [`requests`](https://platform.claude.com/docs/id/api/messages/batches/create#create.requests). |

### `anthropic.sessions.<method>`

* **Sumber:** SDK dan API.
* **Jenis:** `CLIENT` dari SDK, `SERVER` dari API.
* **Induk dari span SDK:** Span yang sedang aktif di aplikasi ketika aplikasi memanggil metode, atau tidak ada jika tidak ada span yang aktif.
* **Induk dari span API:** Span dalam [header `traceparent`](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api#connect-api-spans-to-your-own-traces) permintaan, yaitu span SDK ketika permintaan berasal dari SDK, atau tidak ada tanpa header tersebut.
* **Anak dari span SDK:** Span API untuk permintaan tersebut.
* **Anak dari span API:** Tidak ada.

API memancarkan span `anthropic.sessions.<method>` untuk setiap permintaan terautentikasi ke endpoint [Sessions API](https://platform.claude.com/docs/id/managed-agents/sessions). Permintaan yang dikirim platform atas nama pengguna, seperti pesan yang dikirim di Claude Console atau sesi yang dimulai oleh [deployment terjadwal](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments), juga memiliki span, masing-masing dalam trace baru.

<Accordion title="Nama span dan endpoint">
  | Span | Endpoint |
  | ----- | ----- |
  | `anthropic.sessions.create` | [`POST /v1/sessions`](https://platform.claude.com/docs/id/api/beta/sessions/create) |
  | `anthropic.sessions.list` | [`GET /v1/sessions`](https://platform.claude.com/docs/id/api/beta/sessions/list) |
  | `anthropic.sessions.retrieve` | [`GET /v1/sessions/{session_id}`](https://platform.claude.com/docs/id/api/beta/sessions/retrieve) |
  | `anthropic.sessions.update` | [`POST /v1/sessions/{session_id}`](https://platform.claude.com/docs/id/api/beta/sessions/update) |
  | `anthropic.sessions.delete` | [`DELETE /v1/sessions/{session_id}`](https://platform.claude.com/docs/id/api/beta/sessions/delete) |
  | `anthropic.sessions.archive` | [`POST /v1/sessions/{session_id}/archive`](https://platform.claude.com/docs/id/api/beta/sessions/archive) |
  | `anthropic.sessions.events.send` | [`POST /v1/sessions/{session_id}/events`](https://platform.claude.com/docs/id/api/beta/sessions/events/send) |
  | `anthropic.sessions.events.list` | [`GET /v1/sessions/{session_id}/events`](https://platform.claude.com/docs/id/api/beta/sessions/events/list) |
  | `anthropic.sessions.events.stream` | [`GET /v1/sessions/{session_id}/events/stream`](https://platform.claude.com/docs/id/api/beta/sessions/events/stream) |
  | `anthropic.sessions.resources.add` | [`POST /v1/sessions/{session_id}/resources`](https://platform.claude.com/docs/id/api/beta/sessions/resources/add) |
  | `anthropic.sessions.resources.list` | [`GET /v1/sessions/{session_id}/resources`](https://platform.claude.com/docs/id/api/beta/sessions/resources/list) |
  | `anthropic.sessions.resources.retrieve` | [`GET /v1/sessions/{session_id}/resources/{resource_id}`](https://platform.claude.com/docs/id/api/beta/sessions/resources/retrieve) |
  | `anthropic.sessions.resources.update` | [`POST /v1/sessions/{session_id}/resources/{resource_id}`](https://platform.claude.com/docs/id/api/beta/sessions/resources/update) |
  | `anthropic.sessions.resources.delete` | [`DELETE /v1/sessions/{session_id}/resources/{resource_id}`](https://platform.claude.com/docs/id/api/beta/sessions/resources/delete) |
  | `anthropic.sessions.threads.list` | [`GET /v1/sessions/{session_id}/threads`](https://platform.claude.com/docs/id/api/beta/sessions/threads/list) |
  | `anthropic.sessions.threads.retrieve` | [`GET /v1/sessions/{session_id}/threads/{thread_id}`](https://platform.claude.com/docs/id/api/beta/sessions/threads/retrieve) |
  | `anthropic.sessions.threads.archive` | [`POST /v1/sessions/{session_id}/threads/{thread_id}/archive`](https://platform.claude.com/docs/id/api/beta/sessions/threads/archive) |
  | `anthropic.sessions.threads.events.list` | [`GET /v1/sessions/{session_id}/threads/{thread_id}/events`](https://platform.claude.com/docs/id/api/beta/sessions/threads/events/list) |
  | `anthropic.sessions.threads.events.stream` | [`GET /v1/sessions/{session_id}/threads/{thread_id}/stream`](https://platform.claude.com/docs/id/api/beta/sessions/threads/events/stream) |
</Accordion>

Span ini memiliki [atribut sesi](https://platform.claude.com/docs/id/api/opentelemetry/spans#session-attributes). Span SDK juga memiliki atribut dari setiap [span SDK untuk sebuah permintaan](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-resources-method).

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `anthropic.session.thread.id` | `string` | ID thread sesi yang ditangani oleh metode. |
| `anthropic.session.resource.id` | `string` | ID resource sesi yang ditangani oleh metode, atau ID resource baru untuk `anthropic.sessions.resources.add`. |

### `anthropic.environment.work`

* **Sumber:** CLI dan SDK dalam Python, TypeScript, dan Go.
* **Jenis:** `INTERNAL`.
* **Induk:** Span yang sedang aktif di aplikasi ketika environment worker atau work poller mendapatkan item pekerjaan, atau tidak ada jika tidak ada span yang aktif. Dalam `ant beta:worker poll`, span ini adalah span root.
* **Anak:** Span untuk permintaan yang dikirim environment worker saat menangani item pekerjaan dan [span alat](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-tool-use-anthropic-mcp-tool-use-and-anthropic-custom-tool-use) dari setiap alat yang dijalankannya untuk item pekerjaan.

Environment worker dan work poller adalah [helper SDK](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-reference#sdk-helpers) yang mengklaim item pekerjaan dalam sandbox yang di-host sendiri. Keduanya memancarkan satu span `anthropic.environment.work` untuk setiap item pekerjaan, sejak polling mengembalikan item pekerjaan hingga penanganannya berakhir.

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `anthropic.environment.id` | `string` | ID dari environment. |
| `anthropic.environment.work.id` | `string` | ID dari item pekerjaan. |
| `anthropic.session.id` | `string` | ID dari sesi tempat item pekerjaan berada. |
| `error.type` | `string` | `error.type` dari span untuk permintaan yang gagal, jika sebuah permintaan mengakhiri penanganan. `client_error` untuk kegagalan lainnya. |

### `anthropic.<resources>.<method>`

* **Sumber:** SDK.
* **Jenis:** `CLIENT`.
* **Induk:** Span yang sedang aktif di aplikasi ketika aplikasi memanggil metode, atau tidak ada jika tidak ada span yang aktif.
* **Anak:** Tidak ada.

Setiap metode SDK yang mengirim permintaan dan tidak memiliki bagian di halaman ini memancarkan span `anthropic.<resources>.<method>`, misalnya `anthropic.models.list` atau `anthropic.files.upload`. Permintaan untuk setiap halaman berikutnya dari sebuah daftar memiliki span tersendiri.

Sebuah span mencakup seluruh permintaannya, termasuk percobaan ulang, dan memiliki setiap atribut dari span API dengan nama yang sama ketika SDK memiliki nilainya. SDK mengatur `http.request.method` dan `http.route` ketika memulai span, sehingga sampler dapat menggunakannya.

Setiap span SDK untuk sebuah permintaan, termasuk [`anthropic.messages.create`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-messages-create), [`anthropic.messages.count_tokens`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-messages-count-tokens), dan [`anthropic.messages.batches.<method>`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-messages-batches-method), memiliki atribut berikut:

| Atribut | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `gen_ai.conversation.id` | `string` | ID percakapan yang diteruskan dengan [opsi `conversation_id` (typescript, java, php: `conversationId`; csharp: `ConversationId`; go: `option.WithOpenTelemetryConversationID()`)](https://platform.claude.com/docs/id/manage-claude/opentelemetry/sdk#configure-the-sdk). Tanpa opsi tersebut, ID thread sesi tempat span berada, seperti di [Atribut sesi](https://platform.claude.com/docs/id/api/opentelemetry/spans#session-attributes), dan tidak ada pada span tanpa thread. |
| `anthropic.<resource>.id` | `string` | Satu atribut untuk setiap ID dalam path permintaan dan satu untuk ID objek yang dibuat oleh metode. Namanya berasal dari path, dalam bentuk tunggal, misalnya `anthropic.session.id` atau `anthropic.session.thread.id`. |
| `gen_ai.agent.id` | `string` | ID dari agent, pada metode agent. |
| `gen_ai.memory.store.id` | `string` | ID dari memory store, pada metode memory store. |
| `gen_ai.memory.record.id` | `string` | ID dari memori, pada metode memori. |
| `http.request.resend_count` | `int` | Berapa kali SDK mengirim ulang permintaan, karena alasan apa pun, seperti percobaan ulang. Tidak ada ketika SDK tidak mengirimnya ulang. |
| `error.type` | `string` | [Jenis error](https://platform.claude.com/docs/id/api/errors#http-errors) dari panggilan yang gagal, misalnya `rate_limit_error`. Kode status HTTP, misalnya `502`, ketika respons error tidak memiliki jenis error. `connection_error`, `client_timeout_error`, atau `client_error` ketika panggilan gagal di SDK. `api_error` ketika server mengakhiri stream Messages API lebih awal. |
| `server.address` | `string` | Host dari base URL klien, `api.anthropic.com` secara default. Pada klien platform cloud, host dari platform tersebut. |
| `url.query` | `string` | Query string dari URL, hanya dengan parameter query yang didefinisikan oleh endpoint. Tidak ada ketika tidak ada parameter tersebut. Dalam mode metadata-only, tidak ada ketika query memiliki parameter sensitif, seperti `email`. |
| `url.full` | `string` | URL, yang tersusun dari `url.scheme`, `server.address`, port ketika base URL memilikinya, `url.path`, dan `url.query`. Dalam mode metadata-only, tidak ada setiap kali mode tersebut menghilangkan `url.query`. |
