---
source: platform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/typescript
fetched_at: 2026-12-15T02:16:10.680746Z
sha256: 4de7f75294d0a914923b4ab7f0d1fb4ef4b5787a22713cece2f149d3fc2e6676
---

---
title: TypeScript SDK
url: https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/typescript
description: Instal dan konfigurasikan Anthropic TypeScript SDK untuk lingkungan Node.js, Deno, Bun, dan browser
---

Library ini menyediakan akses yang mudah ke Claude API dari TypeScript atau JavaScript.

<Info>
  Halaman ini membahas hal-hal yang khusus untuk TypeScript SDK. Untuk menggunakan fitur Claude, seperti alat dan output terstruktur, lihat panduan di [Ikhtisar fitur](https://platform.claude.com/docs/id/build-with-claude/overview). Untuk setiap metode dan parameter API, lihat [Referensi API TypeScript](https://platform.claude.com/docs/id/api/typescript).
</Info>

## Instalasi

```bash
npm install @anthropic-ai/sdk
```

## Persyaratan

TypeScript >= 5.0 didukung.

Runtime berikut didukung:

* Node.js 20 LTS atau versi yang lebih baru ([non-EOL](https://endoflife.date/nodejs)).
* Deno v1.28.0 atau lebih tinggi.
* Bun 1.0 atau lebih baru.
* Cloudflare Workers.
* Vercel Edge Runtime.
* Jest 28 atau lebih tinggi dengan lingkungan `"node"` (`"jsdom"` saat ini tidak didukung).
* Nitro v2.6 atau lebih tinggi.
* Browser web: dinonaktifkan secara default untuk menghindari terpaparnya kredensial API Anda (lihat [Penggunaan browser](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/typescript#runtime-support)).

Perhatikan bahwa React Native saat ini tidak didukung.

Jika Anda tertarik dengan lingkungan runtime lain, buka atau berikan upvote pada issue di [repositori GitHub](https://github.com/anthropics/anthropic-sdk-typescript).

## Penggunaan

```typescript
const client = new Anthropic({
  apiKey: process.env["ANTHROPIC_API_KEY"] // This is the default and can be omitted
});

const message = await client.messages.create({
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello, Claude" }],
  model: "claude-opus-5-5"
});

for (const block of message.content) {
  if (block.type === "text") {
    console.log(block.text);
  }
}
```

Untuk opsi autentikasi, termasuk “Workload Identity Federation” (federasi identitas beban kerja), lihat [Autentikasi](https://platform.claude.com/docs/id/manage-claude/authentication). Jika kunci API Anda adalah [kunci akun pribadi atau akun layanan](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) yang dibatasi pada tingkat organisasi, atur ID workspace di header permintaan `anthropic-workspace-id`. Untuk opsi per permintaan pada SDK ini, lihat [Memilih workspace](https://platform.claude.com/docs/id/manage-claude/api-keys#select-a-workspace) di halaman kunci API pengembang.

## Tipe permintaan dan respons

Library ini menyertakan definisi TypeScript untuk semua parameter permintaan dan field respons. Anda dapat mengimpor dan menggunakannya sebagai berikut:

```typescript
const client = new Anthropic({
  apiKey: process.env["ANTHROPIC_API_KEY"] // This is the default and can be omitted
});

const params: Anthropic.MessageCreateParams = {
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello, Claude" }],
  model: "claude-opus-5-5"
};
const message: Anthropic.Message = await client.messages.create(params);
```

Dokumentasi untuk setiap metode, parameter permintaan, dan field respons tersedia dalam docstring dan muncul saat kursor diarahkan ke atasnya di sebagian besar editor modern.

## Menghitung token

Anda dapat melihat penggunaan yang tepat untuk permintaan tertentu melalui properti respons `usage`, misalnya:

```typescript
const message = await client.messages.create({
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello, Claude" }],
  model: "claude-opus-5-5"
});
console.log(message.usage);
// { input_tokens: 25, output_tokens: 13 }
```

## Respons streaming

SDK menyediakan dukungan untuk streaming response menggunakan “Server-Sent Events” (peristiwa yang dikirim server), atau SSE.

```typescript
const client = new Anthropic();

const stream = await client.messages.create({
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello, Claude" }],
  model: "claude-opus-5-5",
  stream: true
});
for await (const messageStreamEvent of stream) {
  console.log(messageStreamEvent.type);
}
```

Jika Anda perlu membatalkan stream, Anda dapat melakukan `break` dari loop atau memanggil `stream.controller.abort()`.

## Helper streaming

Library ini menyediakan beberapa kemudahan untuk streaming pesan, misalnya:

```typescript
const anthropic = new Anthropic();

const stream = anthropic.messages
  .stream({
    model: "claude-opus-5-5",
    max_tokens: 1024,
    messages: [
      {
        role: "user",
        content: "Say hello there!"
      }
    ]
  })
  .on("text", (text) => {
    console.log(text);
  });

const message = await stream.finalMessage();
console.log(message);
```

Streaming dengan `client.messages.stream(...)` menyediakan berbagai helper untuk kemudahan Anda, termasuk event handler dan akumulasi.

Sebagai alternatif, Anda dapat menggunakan `client.messages.create({ ..., stream: true })`, yang hanya mengembalikan async iterable dari event dalam stream sehingga menggunakan lebih sedikit memori (metode ini tidak membangun objek pesan final untuk Anda).

## Helper alat

SDK ini menyediakan helper untuk membuat dan menjalankan alat di Messages API. Anda dapat menggunakan skema Zod atau JSON Schema untuk mendeskripsikan input ke sebuah alat. Kemudian Anda dapat menjalankan alat tersebut menggunakan metode `client.beta.messages.toolRunner()`. Metode ini menangani penerusan input yang dihasilkan oleh model yang dipilih ke alat yang tepat dan mengembalikan hasilnya ke model.

Untuk detail lebih lanjut tentang penggunaan alat, lihat [Penggunaan alat dengan Claude](https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview). Untuk menjalankan alat penggunaan browser atau alat penggunaan komputer dengan SDK ini, lihat [Penggunaan browser dan komputer dengan toolset SDK](https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-sdk).

```typescript
import { betaZodTool } from "@anthropic-ai/sdk/helpers/beta/zod";
import { z } from "zod";

const anthropic = new Anthropic();

const weatherTool = betaZodTool({
  name: "get_weather",
  inputSchema: z.object({
    location: z.string()
  }),
  description: "Get the current weather in a given location",
  run: (input) => {
    return `The weather in ${input.location} is foggy and 60°F`;
  }
});

const finalMessage = await anthropic.beta.messages.toolRunner({
  model: "claude-opus-5-5",
  max_tokens: 1000,
  messages: [{ role: "user", content: "What is the weather in San Francisco?" }],
  tools: [weatherTool]
});

console.log(finalMessage.content);
```

### Error alat

Untuk melaporkan error dari sebuah alat kembali ke model, lemparkan `ToolError` dari fungsi `run`. Teruskan string atau blok teks ke dalamnya karena API menolak hasil error dengan konten lain apa pun:

```typescript
import { betaZodTool } from "@anthropic-ai/sdk/helpers/beta/zod";
import { ToolError } from "@anthropic-ai/sdk/resources/beta/messages";
import { z } from "zod";

const screenshotTool = betaZodTool({
  name: "take_screenshot",
  inputSchema: z.object({ url: z.string() }),
  description: "Take a screenshot of a webpage",
  run: async (input) => {
    if (!isValidUrl(input.url)) {
      throw new ToolError(`Invalid URL: ${input.url}`);
    }
    const result = await takeScreenshot(input.url);
    if (result.error) {
      throw new ToolError(`Failed to load page: ${result.error}`);
    }
    return [
      {
        type: "image",
        source: { type: "base64", data: result.screenshot, media_type: "image/png" }
      }
    ];
  }
});
```

Jika `Error` biasa yang dilemparkan, pesannya akan dikonversi menjadi blok konten teks.

Untuk menunjukkan gambar suatu kegagalan kepada model, kembalikan gambar tersebut dari `run` alih-alih melemparkan error.

## Penggunaan alat

SDK ini menyediakan dukungan untuk penggunaan alat, yang juga dikenal sebagai “function calling” (pemanggilan fungsi). Untuk detail lebih lanjut, lihat [Penggunaan alat dengan Claude](https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview).

## Helper MCP

SDK ini menyediakan helper untuk integrasi dengan server [Model Context Protocol (MCP)](https://modelcontextprotocol.io/). Helper ini mengonversi tipe MCP ke tipe Claude API, mengurangi boilerplate saat bekerja dengan alat, prompt, dan resource MCP.

<Tip>
  Claude API juga mendukung [parameter `mcp_servers`](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector) yang memungkinkan Claude terhubung langsung ke server MCP jarak jauh. Gunakan `mcp_servers` ketika Anda memiliki server jarak jauh yang dapat diakses melalui URL dan hanya memerlukan dukungan alat. Gunakan helper MCP ketika Anda memerlukan server MCP lokal, prompt, resource, atau kontrol lebih atas koneksi MCP.
</Tip>

```typescript
import {
  mcpTools,
  mcpMessages,
  mcpResourceToContent,
  mcpResourceToFile
} from "@anthropic-ai/sdk/helpers/beta/mcp";
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js";

const anthropic = new Anthropic();

// Hubungkan ke server MCP
const transport = new StdioClientTransport({ command: "mcp-server", args: [] });
const mcpClient = new Client({ name: "my-client", version: "1.0.0" });
await mcpClient.connect(transport);

// Gunakan prompt MCP
const { messages } = await mcpClient.getPrompt({ name: "my-prompt" });
const response = await anthropic.beta.messages.create({
  model: "claude-opus-5-5",
  max_tokens: 1024,
  messages: mcpMessages(messages)
});
console.log(response.content);

// Gunakan alat MCP dengan toolRunner
const { tools } = await mcpClient.listTools();
const finalMessage = await anthropic.beta.messages.toolRunner({
  model: "claude-opus-5-5",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Use the available tools" }],
  tools: mcpTools(tools, mcpClient)
});
console.log(finalMessage.content);

// Gunakan resource MCP sebagai konten
const resource = await mcpClient.readResource({ uri: "file:///path/to/doc.txt" });
await anthropic.beta.messages.create({
  model: "claude-opus-5-5",
  max_tokens: 1024,
  messages: [
    {
      role: "user",
      content: [
        mcpResourceToContent(resource),
        { type: "text", text: "Summarize this document" }
      ]
    }
  ]
});

// Unggah resource MCP sebagai file
const fileResource = await mcpClient.readResource({ uri: "file:///path/to/data.json" });
await anthropic.files.upload({ file: mcpResourceToFile(fileResource) });
```

### Penanganan error MCP

`mcpMessages()` dan `mcpResourceToContent()` melemparkan `UnsupportedMCPValueError` jika Claude API tidak mendukung suatu nilai, seperti tautan resource atau tipe MIME yang tidak didukung. Jika alat dari `mcpTools()` mengembalikan nilai seperti itu, `toolRunner()` justru mengirimkan hasil alat dengan `is_error: true` kepada Claude. `mcpResourceToFile()` menerima tipe MIME apa pun.

## Batch pesan

SDK ini menyediakan dukungan untuk [Pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing) di bawah namespace `client.messages.batches`.

### Membuat batch

Message Batches menerima array permintaan, di mana setiap objek memiliki pengidentifikasi `custom_id`, dan `params` permintaan yang sama persis dengan Messages API standar:

```typescript
const batch = await client.messages.batches.create({
  requests: [
    {
      custom_id: "my-first-request",
      params: {
        model: "claude-opus-5-5",
        max_tokens: 1024,
        messages: [{ role: "user", content: "Hello, world" }]
      }
    },
    {
      custom_id: "my-second-request",
      params: {
        model: "claude-opus-5-5",
        max_tokens: 1024,
        messages: [{ role: "user", content: "Hi again, friend" }]
      }
    }
  ]
});
```

### Mendapatkan hasil dari batch

Setelah Message Batch selesai diproses, yang ditandai dengan `.processing_status === 'ended'`, Anda dapat mengakses hasilnya dengan `.batches.results()`:

```typescript
const results = await client.messages.batches.results(batch.id);
for await (const entry of results) {
  if (entry.result.type === "succeeded") {
    console.log(entry.result.message.content);
  }
}
```

## Unggahan file

Parameter permintaan yang berkaitan dengan unggahan file dapat diteruskan dalam berbagai bentuk:

* sebuah `File`
* sebuah `Response` dari `fetch` bawaan
* sebuah `fs.ReadStream`
* nilai kembalian dari helper `toFile`

Untuk `File` atau `Response` yang Anda teruskan secara langsung, SDK mengirimkan tipe konten yang sudah dimiliki objek tersebut. SDK mengirimkan unggahan yang tidak memiliki tipe, seperti stream, sebagai `application/octet-stream`. Untuk memilih tipe sendiri, atur `type` di `toFile()` atau `new File()`, seperti yang dilakukan sebagian besar unggahan dalam contoh ini:

```typescript
import fs from "node:fs";
import Anthropic, { toFile } from "@anthropic-ai/sdk";

const client = new Anthropic();

// Jika Anda memiliki akses ke Node `fs`, gunakan `fs.createReadStream()`:
await client.files.upload({
  file: await toFile(fs.createReadStream("/path/to/file"), undefined, {
    type: "application/json"
  })
});

// Atau jika Anda memiliki API web `File`, Anda dapat meneruskan instans `File`:
await client.files.upload({
  file: new File(["my bytes"], "file.txt", { type: "text/plain" })
});
// Anda juga dapat meneruskan `Response` dari `fetch`:
await client.files.upload({
  file: await fetch("https://somesite/file")
});

// Atau `Buffer` / `Uint8Array`
await client.files.upload({
  file: await toFile(Buffer.from("my bytes"), "file", { type: "text/plain" })
});
await client.files.upload({
  file: await toFile(new Uint8Array([0, 1, 2]), "file", { type: "text/plain" })
});
```

## Menangani error

SDK melempar subclass dari `Anthropic.APIError` ketika tidak dapat terhubung ke API atau ketika API mengembalikan respons error (4xx atau 5xx). [Tipe error SDK](https://platform.claude.com/docs/id/api/errors#sdk-error-types) mencantumkan kelas-kelasnya, dan [Menangani error](https://platform.claude.com/docs/id/api/handle-errors) menunjukkan cara menangkapnya.

Properti `status` dan `headers` pada error berisi status dan header respons (misalnya, `err.headers?.get("retry-after")`). Keduanya bernilai `undefined` jika tidak ada respons.

Dua error tidak berasal dari koneksi yang gagal atau respons error. Pemeriksaan terhadap `APIError` cocok dengan yang pertama tetapi tidak dengan yang kedua:

* **`APIUserAbortError`:** Anda membatalkan permintaan dengan opsi permintaan `signal` (sebuah `AbortSignal`) atau memanggil `abort()` pada [stream `client.messages.stream()`](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/typescript#streaming-helpers).
* **`AnthropicError`:** SDK itu sendiri gagal. Misalnya, SDK menolak permintaan non-streaming yang panjang (lihat [Request panjang](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/typescript#long-requests)). `AnthropicError` adalah kelas induk dari `APIError`.

## ID permintaan

Sebagian besar metode, seperti `client.messages.create()`, mengembalikan objek dengan properti `_request_id`. SDK mengaturnya dari header respons `request-id`. Sertakan properti ini saat Anda melaporkan suatu permintaan ke Anthropic.

```typescript
const message = await client.messages.create({
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello, Claude" }],
  model: "claude-opus-5-5"
});
console.log(message._request_id); // req_018EeWyXxfu5pfWkrYcMdjWG
```

Baca `_request_id` pada objek tingkat atas. Objek bersarang dan pesan yang dibangun dari stream tidak memilikinya. Untuk stream dari `client.messages.stream()`, baca `stream.request_id` di dalam event handler `text` atau setelah `await stream.finalMessage()`. Untuk `stream: true`, error, dan hasil lainnya, lihat bagian [ID permintaan](https://platform.claude.com/docs/id/api/errors#request-id) di halaman error API.

## Percobaan ulang

Secara default, SDK mencoba ulang error tertentu hingga dua kali (total tiga percobaan). SDK mencoba ulang error koneksi, timeout, 408 Request Timeout, 409 Conflict, 429 Too Many Requests, dan error server 5xx.

Jika respons memiliki header `x-should-retry` (`true` atau `false`), SDK mengikuti header tersebut alih-alih status. Di antara percobaan, SDK menunggu selama yang ditentukan oleh header `retry-after`, atau SDK menggunakan exponential backoff yang singkat.

Gunakan opsi `maxRetries` untuk mengonfigurasi atau menonaktifkan percobaan ulang:

```typescript
// Konfigurasikan default untuk semua permintaan:
const client = new Anthropic({
  maxRetries: 0 // default is 2
});

// Atau, konfigurasikan per permintaan:
await client.messages.create(
  {
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    model: "claude-opus-5-5"
  },
  { maxRetries: 5 }
);
```

## Timeout

Secara default, request akan timeout setelah 10 menit. Anda dapat mengonfigurasi ini dengan opsi `timeout`:

```typescript
// Konfigurasikan default untuk semua permintaan:
const client = new Anthropic({
  timeout: 60 * 1000 // 1 minute for each attempt
});

// Timpa per permintaan:
await client.messages.create(
  {
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    model: "claude-opus-5-5"
  },
  { timeout: 120 * 1000 }
);
```

Opsi `timeout` menerima nilai dalam milidetik dan membatasi berapa lama setiap percobaan dapat berlangsung. Cakupannya bergantung pada permintaan:

* **Permintaan non-streaming:** API mengirimkan header ketika respons sudah selesai, sehingga batas ini mencakup seluruh waktu yang dibutuhkan Claude untuk merespons. Batas ini juga mencakup pembacaan body respons.
* **Permintaan streaming atau unduhan file:** Batas ini hanya mencakup waktu tunggu untuk header respons. Batas ini tidak mengakhiri stream yang sudah dimulai. Untuk membatalkan stream, lihat bagian [Respons streaming](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/typescript#streaming-responses).

Jika suatu percobaan melebihi `timeout`, SDK [mencoba ulang permintaan](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/typescript#retries), dua kali secara default. Jika percobaan terakhir juga mengalami timeout, SDK melemparkan `APIConnectionTimeoutError`, yang merupakan subclass dari `APIConnectionError`.

Mengatur `timeout` juga menonaktifkan pemeriksaan SDK untuk [request panjang](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/typescript#long-requests).

Secara default, stream yang telah dimulai akan gagal setelah 5 menit tanpa data. Untuk mengubah batas tersebut, atur `streamIdleTimeout` (dalam milidetik, atau `null` untuk tanpa batas) pada klien atau permintaan.

Di Node.js, `fetch` memiliki batas 5 menitnya sendiri, sehingga contoh ini menaikkan keduanya:

```typescript
import { Agent } from "undici"; // version 7

const client = new Anthropic({
  streamIdleTimeout: 15 * 60 * 1000, // 15 minutes
  fetchOptions: { dispatcher: new Agent({ bodyTimeout: 15 * 60 * 1000 }) } // Node's own limit
});
```

## Request panjang

<Warning>
  Pertimbangkan untuk menggunakan [Messages API streaming](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/typescript#streaming-responses) untuk request yang berjalan lebih lama.
</Warning>

Hindari mengatur nilai `max_tokens` yang besar tanpa menggunakan streaming. Beberapa jaringan mungkin memutus koneksi idle setelah periode waktu tertentu, yang dapat menyebabkan permintaan gagal atau [timeout](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/typescript#timeouts) tanpa menerima respons dari Anthropic.

SDK menggunakan `max_tokens` untuk memperkirakan berapa lama permintaan Messages non-streaming dapat berlangsung. Jika `max_tokens` lebih besar dari 21.333, perkiraannya melebihi 10 menit. SDK kemudian melemparkan `AnthropicError` dan tidak mengirimkan permintaan tersebut. Untuk menghindari error ini, lakukan salah satu hal berikut:

* **Lakukan streaming respons (disarankan):** Untuk mendapatkan pesan lengkap, panggil `client.messages.stream()` lalu `finalMessage()` (lihat bagian [Helper streaming](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/typescript#streaming-helpers)). Untuk membaca event sendiri, teruskan `stream: true` sebagai gantinya.
* **Turunkan `max_tokens`:** Gunakan 21.333 atau kurang.
* **Atur timeout:** Nilai `timeout` apa pun, pada klien atau permintaan, akan menonaktifkan pemeriksaan ini. Pilih opsi ini hanya jika Anda tidak dapat melakukan streaming atau menurunkan `max_tokens`.

## Paginasi otomatis

Metode list di Claude API menggunakan paginasi. Anda dapat menggunakan sintaks `for await ... of` untuk melakukan iterasi item di semua halaman:

```typescript
async function fetchAllMessageBatches() {
  const allMessageBatches = [];
  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
  for await (const messageBatch of client.messages.batches.list({ limit: 20 })) {
    allMessageBatches.push(messageBatch);
  }
  return allMessageBatches;
}
```

Sebagai alternatif, Anda dapat meminta satu halaman pada satu waktu:

```typescript
let page = await client.messages.batches.list({ limit: 20 });
for (const messageBatch of page.data) {
  console.log(messageBatch);
}

// Metode praktis disediakan untuk melakukan paginasi secara manual:
while (page.hasNextPage()) {
  page = await page.getNextPage();
  // ...
}
```

## Header default

SDK secara otomatis mengirimkan header `anthropic-version` yang diatur ke versi API untuk versi mayor SDK ini (lihat [Pembuatan versi semantik](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/typescript#semantic-versioning)).

Jika perlu, Anda dapat meng-override-nya dengan mengatur header default per request.

Perlu diketahui bahwa melakukan hal ini dapat mengakibatkan tipe yang salah dan perilaku tak terduga atau tidak terdefinisi lainnya di SDK.

```typescript
const client = new Anthropic();

const message = await client.messages.create(
  {
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    model: "claude-opus-5-5"
  },
  { headers: { "anthropic-version": "My-Custom-Value" } }
);
```

## Penggunaan lanjutan

### Mengakses data Response mentah (misalnya, header)

Sebagian besar metode mengembalikan promise (sebuah `APIPromise`). Untuk mendapatkan `Response` mentah dari `fetch()`, panggil salah satu metode berikut padanya:

* **`.asResponse()`:** Langsung kembali segera setelah header dari respons yang sukses diterima. Metode ini tidak membaca body, sehingga Anda dapat menulis logika parsing atau streaming kustom.
* **`.withResponse()`:** Mengembalikan `Response` mentah beserta data yang telah di-parse. Sebelum kembali, metode ini membaca dan mem-parse body, kecuali untuk `stream: true` atau unduhan file, di mana `data` adalah stream atau `Response` yang belum dibaca.

```typescript
const client = new Anthropic();

const response = await client.messages
  .create({
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    model: "claude-opus-5-5"
  })
  .asResponse();
console.log(response.headers.get("X-My-Header"));
console.log(response.statusText); // access the underlying Response object

const { data: message, response: raw } = await client.messages
  .create({
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    model: "claude-opus-5-5"
  })
  .withResponse();
console.log(raw.headers.get("X-My-Header"));
console.log(message.content);
```

Untuk status error, kedua metode melemparkan `APIError`.

Helper seperti `client.messages.stream()` dan `client.beta.messages.toolRunner()` tidak mengembalikan `APIPromise`, sehingga Anda tidak dapat memanggil `.asResponse()` padanya. Untuk membaca header respons dari `client.messages.stream()`, panggil `.withResponse()` pada stream tersebut. Untuk `client.beta.messages.toolRunner()`, gunakan [middleware SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/middleware).

### Logging

<Warning>
  Semua pesan log ditujukan hanya untuk debugging. Format dan konten pesan log dapat berubah antar rilis.
</Warning>

#### Level log

Anda dapat mengonfigurasi level log dengan dua cara:

1. Melalui variabel lingkungan `ANTHROPIC_LOG`
2. Melalui opsi klien `logLevel` (meng-override variabel lingkungan jika diatur)

```typescript
const client = new Anthropic({
  logLevel: "debug" // Show all log messages
});
```

Level log yang tersedia, dari yang paling verbose hingga paling sedikit:

* `'debug'` - Menampilkan pesan debug, info, peringatan, dan error
* `'info'` - Menampilkan pesan info, peringatan, dan error
* `'warn'` - Menampilkan peringatan dan error (default)
* `'error'` - Hanya menampilkan error
* `'off'` - Tidak menampilkan pesan log apa pun

Pada level `'debug'`, SDK mencatat permintaan dan respons HTTP, termasuk header dan sebagian besar body. SDK tidak mencatat body berikut:

* Unggahan dan unduhan file
* Respons yang di-stream, kecuali event yang tidak dapat di-parse oleh SDK
* Respons error yang dicoba ulang oleh SDK

SDK menyamarkan beberapa header terkait autentikasi, seperti `authorization` dan `x-api-key`, tetapi data sensitif dalam body permintaan dan respons mungkin masih terlihat.

Peringatan deprecation dapat muncul di level mana pun, termasuk `'off'`. SDK menggunakan `console.warn` untuk peringatannya tentang model atau pengaturan `thinking` yang sudah deprecated, bahkan jika Anda mengatur logger kustom.

#### Logger kustom

Secara default, library ini mencatat log ke `globalThis.console`. Anda juga dapat menyediakan logger kustom. Sebagian besar library logging didukung, termasuk [pino](https://www.npmjs.com/package/pino), [winston](https://www.npmjs.com/package/winston), [bunyan](https://www.npmjs.com/package/bunyan), [consola](https://www.npmjs.com/package/consola), [signale](https://www.npmjs.com/package/signale), dan [@std/log](https://jsr.io/@std/log). Jika logger Anda tidak berfungsi, buka issue.

Opsi `logLevel` tetap menyaring pesan yang dikirim SDK ke logger Anda, dan level milik logger itu sendiri dapat menyembunyikan lebih banyak pesan.

Apakah Anda melihat header dan body bergantung pada logger-nya:

* **Beberapa logger, seperti pino:** Logger ini hanya mencetak teks pesan.
* **Logger default:** Logger ini mencetak header dan body, tetapi Node.js dan Bun mempersingkat nilai bersarang. Misalnya, `messages` ditampilkan sebagai `[Array]`.

```typescript
import pino from "pino";

const logger = pino({ level: "debug" }); // The default level, "info", hides debug messages

const client = new Anthropic({
  logger: logger.child({ name: "Anthropic" }),
  logLevel: "debug" // Send all messages to pino
});
```

### Tracing OpenTelemetry

Saat aplikasi Anda mendaftarkan tracer provider OpenTelemetry, SDK memancarkan span untuk setiap permintaan yang dikirimnya. Untuk mengirim span ke platform observabilitas Anda, lihat [Menyiapkan OpenTelemetry dengan Anthropic SDK](https://platform.claude.com/docs/id/manage-claude/opentelemetry/sdk).

### Membuat request kustom/tidak terdokumentasi

Library ini diberi tipe untuk akses yang mudah ke API yang terdokumentasi. Jika Anda perlu mengakses endpoint, parameter, atau properti respons yang tidak terdokumentasi, library ini tetap dapat digunakan.

#### Endpoint tidak terdokumentasi

Untuk membuat permintaan ke endpoint yang tidak terdokumentasi, Anda dapat menggunakan `client.get`, `client.post`, dan verb HTTP lainnya. Opsi pada klien, seperti percobaan ulang, tetap dihormati saat membuat permintaan ini.

```typescript
await client.post("/some/path", {
  body: { some_prop: "foo" },
  query: { some_query_arg: "bar" }
});
```

#### Parameter permintaan tidak terdokumentasi

Untuk membuat permintaan menggunakan parameter yang tidak terdokumentasi, Anda dapat menggunakan `// @ts-expect-error` pada parameter yang tidak terdokumentasi tersebut. Library ini tidak memvalidasi saat runtime bahwa permintaan sesuai dengan tipenya.

```typescript
client.messages.create({
  // ...
  // @ts-expect-error baz is not yet public
  baz: "undocumented option"
});
```

Parameter tambahan biasanya ditempatkan di query pada request `GET` atau di body pada request `POST`. SDK secara diam-diam membuang parameter tersebut pada request `DELETE` dan pada panggilan yang tidak memiliki parameter query atau body sendiri, seperti `client.messages.batches.retrieve()`.

Untuk panggilan tersebut, teruskan opsi permintaan `query` atau `body` sebagai argumen terakhir, seperti pada `client.messages.batches.retrieve(id, {}, { query: { baz: "value" } })`. `query` menggantikan parameter query apa pun yang dikirim oleh metode, jadi sertakan juga parameter tersebut. `body` menggantikan seluruh body, sehingga pada `client.messages.create()` opsi ini membuang `model` dan `messages`. Untuk menambahkan header, gunakan opsi `headers`.

#### Properti respons tidak terdokumentasi

Untuk mengakses properti respons yang tidak terdokumentasi, gunakan `// @ts-expect-error` pada objek respons atau lakukan cast objek tersebut ke tipe yang diperlukan. SDK tidak memvalidasi atau menghapus properti tambahan dari respons API.

### Menyesuaikan klien fetch

Secara default, library ini memerlukan fungsi `fetch` global yang telah didefinisikan.

Jika Anda ingin menggunakan fungsi `fetch` yang berbeda, Anda dapat melakukan polyfill pada global:

```typescript
import fetch from "my-fetch";

globalThis.fetch = fetch;
```

Atau meneruskannya ke klien:

```typescript
import fetch from "my-fetch";

const client = new Anthropic({ fetch });
```

### Opsi fetch

Jika Anda ingin mengatur opsi `fetch` kustom tanpa meng-override fungsi `fetch`, Anda dapat menyediakan objek `fetchOptions` saat membuat klien atau membuat permintaan. (Opsi khusus permintaan meng-override opsi klien.)

```typescript
const client = new Anthropic({
  fetchOptions: {
    // Opsi `RequestInit`
  }
});
```

### Mengonfigurasi proxy

Untuk mengubah perilaku proxy, Anda dapat menyediakan `fetchOptions` kustom yang menambahkan opsi proxy khusus runtime ke request:

<Tabs>
  <Tab title="Node.js">
    Instal `undici` 7, yang menyediakan `ProxyAgent`:

    ```bash
    npm install undici@7
    ```

    ```typescript
    import * as undici from "undici";

    const proxyAgent = new undici.ProxyAgent("http://localhost:8888");
    const client = new Anthropic({
      fetchOptions: {
        dispatcher: proxyAgent
      }
    });
    ```

    Di Node.js 22 dan 24, `ProxyAgent` dari `undici` 8 tidak berfungsi dengan `fetch` bawaan yang digunakan oleh SDK.
  </Tab>

  <Tab title="Bun">
    ```typescript
    const client = new Anthropic({
      fetchOptions: {
        proxy: "http://localhost:8888"
      }
    });
    ```
  </Tab>

  <Tab title="Deno">
    ```typescript
    import Anthropic from "npm:@anthropic-ai/sdk";

    const httpClient = Deno.createHttpClient({ proxy: { url: "http://localhost:8888" } });
    const client = new Anthropic({
      fetchOptions: {
        client: httpClient
      }
    });
    ```
  </Tab>
</Tabs>

## Fitur beta

Fitur beta tersedia sebelum rilis umum untuk mendapatkan umpan balik awal dan menguji fungsionalitas baru. Anda dapat memeriksa ketersediaan semua kemampuan dan alat Claude di [Ikhtisar fitur](https://platform.claude.com/docs/id/build-with-claude/overview).

Anda dapat mengakses sebagian besar fitur API beta melalui properti `beta` dari klien. Untuk mengaktifkan fitur beta tertentu, Anda perlu menambahkan [header beta](https://platform.claude.com/docs/id/api/beta-headers) yang sesuai ke field `betas` saat membuat pesan.

Misalnya, untuk mengaktifkan [pengeditan konteks](https://platform.claude.com/docs/id/build-with-claude/context-editing):

```typescript
const client = new Anthropic();
const response = await client.beta.messages.create({
  model: "claude-opus-5-5",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello, Claude" }],
  betas: ["context-management-2025-06-27"]
});
```

## Penggunaan browser

Panggil Claude API dari back end Anda sendiri, bukan dari kode yang berjalan di browser, bahkan untuk alat internal. Siapa pun yang dapat membuka halaman web Anda dapat menyalin kredensial dari kodenya, lalu menggunakannya untuk apa pun yang diizinkan oleh kredensial tersebut (lihat [praktik terbaik kunci API](https://support.claude.com/en/articles/9767949-api-key-best-practices-keeping-your-keys-safe-and-secure)).

Untuk mengembangkan atau melakukan debugging di browser pada komputer Anda sendiri, gunakan kunci API pengembang yang [dibatasi ke satu workspace](https://platform.claude.com/docs/id/manage-claude/api-keys#scope) yang tidak menyimpan data produksi, dan atur [kedaluwarsa kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#key-expiration) yang singkat saat Anda membuat kunci tersebut.

Untuk mengaktifkan dukungan browser, atur opsi klien `dangerouslyAllowBrowser` ke `true`. Beberapa pengaturan organisasi dan workspace, seperti “zero data retention” (retensi data nol), atau ZDR, tetap memblokir permintaan browser dengan error 401. Lihat [Aplikasi berbasis browser](https://platform.claude.com/docs/id/manage-claude/authentication#browser-based-applications) di halaman Autentikasi.

## Integrasi platform

<Note>
  Untuk panduan penyiapan platform terperinci beserta contoh kode, lihat:

  * [Amazon Bedrock (`bedrock-mantle`)](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock)
  * [Amazon Bedrock (`bedrock-runtime`)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy)
  * [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws)
  * [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed)
  * [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

  Lihat juga [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed).
</Note>

TypeScript SDK mendukung platform berikut:

* **Claude Models on Google Cloud (Google managed):** `npm install @anthropic-ai/vertex-sdk`: Menyediakan klien `AnthropicVertex`
* **Bedrock:** `npm install @anthropic-ai/bedrock-sdk`: Menyediakan klien `AnthropicBedrockMantle`, dan `AnthropicBedrock` untuk jalur `bedrock-runtime`
* **Claude Platform on AWS:** `npm install @anthropic-ai/aws-sdk`: Menyediakan klien `AnthropicAws`. Teruskan `workspaceId` ke constructor atau atur variabel lingkungan `ANTHROPIC_AWS_WORKSPACE_ID`. Tersedia dalam beta.
* **Foundry:** `npm install @anthropic-ai/foundry-sdk`: Menyediakan klien `AnthropicFoundry`

Gunakan `AnthropicBedrockMantle` dengan endpoint `bedrock-mantle`, dan `AnthropicBedrock` dengan `InvokeModel` API pada endpoint `bedrock-runtime`.

TypeScript SDK juga mendukung Claude Models on Google Cloud (Anthropic managed) melalui klien `AnthropicGoogleCloud`. Klien ini masih dalam tahap beta. Untuk menginstalnya, jalankan `npm install @anthropic-ai/google-cloud-sdk`. Teruskan `workspaceId` ke konstruktor atau atur variabel lingkungan `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID`. Lihat [Resolusi proyek, lokasi, dan workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#project-location-and-workspace-resolution) untuk mengetahui cara klien menentukan ID workspace.

## Pembuatan versi semantik

Paket ini umumnya mengikuti konvensi [SemVer](https://semver.org/spec/v2.0.0.html), meskipun perubahan tertentu yang tidak kompatibel ke belakang dapat dirilis sebagai versi minor:

1. Perubahan yang hanya memengaruhi tipe statis, tanpa merusak perilaku runtime.
2. Perubahan pada internal library yang secara teknis bersifat publik tetapi tidak dimaksudkan atau didokumentasikan untuk penggunaan eksternal.
3. Perubahan yang tidak diperkirakan akan berdampak pada sebagian besar pengguna dalam praktiknya.

Kompatibilitas ke belakang ditangani dengan serius untuk memastikan Anda dapat mengandalkan pengalaman upgrade yang lancar.

Setiap permintaan ke Claude API menggunakan versi API. Dengan SDK ini, permintaan Anda menggunakan versi API yang berlaku saat versi mayor SDK Anda dirilis, sehingga Anda beralih ke versi API baru dengan melakukan upgrade ke versi mayor baru. Versi 1.0.0 adalah yang pertama menggunakan `2026-10-21`. Lihat [Migrasi ke versi API 2026-10-21](https://platform.claude.com/docs/id/api/migration-2026-10-21#upgrade) untuk cara melakukan upgrade.

## Pertanyaan yang sering diajukan

Lihat [repositori GitHub](https://github.com/anthropics/anthropic-sdk-typescript) untuk FAQ, issue, dan dukungan komunitas.

## Sumber daya tambahan

* [Repositori GitHub](https://github.com/anthropics/anthropic-sdk-typescript)
* [Referensi API TypeScript](https://platform.claude.com/docs/id/api/typescript)
* [Streaming pesan](https://platform.claude.com/docs/id/build-with-claude/streaming)
* [Penggunaan alat dengan Claude](https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview)
