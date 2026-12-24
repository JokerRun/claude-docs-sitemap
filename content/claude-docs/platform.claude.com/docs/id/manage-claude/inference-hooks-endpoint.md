---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: a122eb363a975b01bcbd6c1099740498725eed8b05e8a427eb744775f721b523
---

---
title: Mengembangkan integrasi Inference hooks
url: https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint
description: Bangun server keamanan AI yang menerima permintaan Inference hooks bertanda tangan, memverifikasinya, dan mengembalikan putusan allow atau deny.
---

<Note>
  Inference hooks hanya tersedia untuk organisasi Claude Enterprise.
</Note>

Integrasi Inference hooks adalah server keamanan AI, yaitu layanan HTTPS yang dipanggil oleh Anthropic. Untuk setiap permintaan yang diatur, server Anda menerima `POST` bertanda tangan yang berisi transkrip percakapan, lalu merespons dengan “verdict” (putusan) allow atau deny. Dengan [pemeriksaan file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-file-checks) aktif, server Anda menerima frame file dengan cara yang sama. Halaman ini mendokumentasikan protokol untuk membangun server tersebut: skema permintaan dan putusan, verifikasi tanda tangan, serta kontrak operasional.

Untuk mengaktifkan Inference hooks dan mengarahkannya ke endpoint Anda, lihat [Mengonfigurasi Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration). Untuk mempelajari apa itu Inference hooks dan kapan menggunakannya, lihat [ikhtisar Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks).

## Mendapatkan putusan pertama secara bolak-balik

Integrasi terkecil yang berfungsi adalah server yang membaca setiap permintaan dan mengizinkannya. Jalankan salah satu server berikut dan ekspos pada URL `https://` publik. Misalnya, tempatkan di belakang reverse proxy yang melakukan terminasi TLS pada host yang Anda kendalikan, bukan layanan reverse-tunnel (lihat [Menerima permintaan](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#receive-a-request)). Kemudian minta administrator Anda untuk [menetapkannya sebagai endpoint dan menguji koneksi](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration). Hasil **Uji koneksi** melaporkan verdict allow yang dikembalikan server Anda.

<CodeGroup exclude="shell">
  ```python Python
  # Jalankan dengan: python server.py
  from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer


  class VerdictHandler(BaseHTTPRequestHandler):
      protocol_version = "HTTP/1.1"  # keep the connection open between verdicts

      def do_POST(self):
          # Kuras isi body; transkrip bisa berukuran megabyte.
          self.rfile.read(int(self.headers.get("Content-Length", 0)))
          verdict = b'{"action": "allow"}'
          self.send_response(200)
          self.send_header("Content-Type", "application/json")
          self.send_header("Content-Length", str(len(verdict)))
          self.end_headers()
          self.wfile.write(verdict)


  ThreadingHTTPServer(("", 8000), VerdictHandler).serve_forever()
  ```

  ```typescript TypeScript
  // Jalankan dengan: node server.ts
  import { createServer } from "node:http";

  createServer((request, response) => {
    // Kuras body sebelum menjawab; transkrip bisa berukuran megabyte.
    request.resume();
    request.on("end", () => {
      response.writeHead(200, { "Content-Type": "application/json" });
      response.end('{"action": "allow"}');
    });
  }).listen(8000);
  ```

  ```csharp C#
  #:sdk Microsoft.NET.Sdk.Web
  #:property PublishAot=false
  // Jalankan dengan: dotnet run server.cs

  var app = WebApplication.Create();

  app.MapPost("/{**path}", async (HttpRequest request) =>
  {
      // Kuras isi body; transkrip bisa berukuran megabyte.
      await request.Body.CopyToAsync(Stream.Null);
      return Results.Text("""{"action": "allow"}""", "application/json");
  });

  app.Run("http://0.0.0.0:8000");
  ```

  ```go Go
  // Jalankan dengan: go run server.go
  package main

  import (
  	"io"
  	"log"
  	"net/http"
  )

  func main() {
  	http.HandleFunc("POST /", func(writer http.ResponseWriter, request *http.Request) {
  		// Kuras body agar koneksi dapat digunakan ulang; transkrip bisa berukuran megabyte.
  		io.Copy(io.Discard, request.Body)
  		writer.Header().Set("Content-Type", "application/json")
  		writer.Write([]byte(`{"action": "allow"}`))
  	})
  	log.Fatal(http.ListenAndServe(":8000", nil))
  }
  ```

  ```java Java
  // Jalankan dengan: java VerdictServer.java
  import com.sun.net.httpserver.HttpServer;

  void main() throws IOException {
      HttpServer server = HttpServer.create(new InetSocketAddress(8000), 0);
      server.createContext("/", exchange -> {
          // Kuras body tanpa mem-buffer-nya; transkrip bisa berukuran megabyte.
          exchange.getRequestBody().transferTo(OutputStream.nullOutputStream());
          byte[] verdict = "{\"action\": \"allow\"}".getBytes(StandardCharsets.UTF_8);
          exchange.getResponseHeaders().set("Content-Type", "application/json");
          exchange.sendResponseHeaders(200, verdict.length);
          try (OutputStream responseBody = exchange.getResponseBody()) {
              responseBody.write(verdict);
          }
      });
      server.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
      server.start();
  }
  ```

  ```php PHP
  <?php
  // Jalankan dengan: php -S 0.0.0.0:8000 server.php

  // Baca habis body; transkrip bisa berukuran megabyte.
  file_get_contents('php://input');

  http_response_code(200);
  header('Content-Type: application/json');
  echo '{"action": "allow"}';
  ```

  ```ruby Ruby
  # webrick adalah gem biasa di Ruby 3.4: gem install webrick, atau tambahkan gem "webrick".
  # Jalankan dengan: ruby server.rb
  require "webrick"

  server = WEBrick::HTTPServer.new(Port: 8000)
  server.mount_proc("/") do |request, response|
    request.body # Drain the body; transcripts can be megabytes.
    response.status = 200
    response["Content-Type"] = "application/json"
    response.body = '{"action": "allow"}'
  end
  server.start
  ```

  ```rust Rust
  // Jalankan dengan: cargo run
  // Kuras body-nya; transkrip bisa berukuran megabita.
  async fn verdict(_body: Bytes) -> Json<Value> {
      Json(json!({ "action": "allow" }))
  }

  #[tokio::main]
  async fn main() -> std::io::Result<()> {
      let app = Router::new()
          .fallback(post(verdict))
          .layer(DefaultBodyLimit::max(64 * 1024 * 1024));
      let listener = TcpListener::bind("0.0.0.0:8000").await?;
      axum::serve(listener, app).await
  }
  ```
</CodeGroup>

<Note>
  Server-server ini menerima setiap permintaan, termasuk yang tidak bertanda tangan. Tambahkan [verifikasi tanda tangan](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#verify-the-signature) sebelum Anda menerapkan penegakan.
</Note>

## Menerima permintaan

Anthropic mengirimkan HTTPS `POST` ke URL yang dikonfigurasi oleh administrator Anda. Seluruh URL yang dikonfigurasi adalah endpoint-nya: tidak ada sufiks path tetap, jadi pilih path apa pun yang sesuai dengan server Anda.

Host server keamanan AI Anda di tempat yang dapat dijangkau Anthropic: URL `https://` pada port 443, pada host yang dapat dirutekan secara publik. Rentang privat, loopback, dan carrier-grade NAT ditolak saat koneksi. Server harus memiliki sertifikat yang tervalidasi terhadap trust store CA publik, dan harus merespons tanpa redirect. Host harus memiliki alamat IPv4, yang digunakan Anthropic bahkan ketika host juga memiliki alamat IPv6; URL yang host-nya adalah `localhost` atau alamat IPv6 akan ditolak. URL yang dikonfigurasi harus menjadi tujuan akhir. Host reverse-tunnel (ngrok dan layanan tunnel serupa) tidak didukung: kebijakan jaringan Anthropic memblokirnya. Host server Anda pada domain yang Anda kendalikan. [Mengonfigurasi Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration) menjelaskan cara administrator Anda menetapkan dan menguji URL.

Setiap permintaan membawa header tetap berikut, bersama dengan [header permintaan kustom](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration) apa pun yang dikonfigurasi administrator Anda dan, setelah organisasi Anda memiliki signing secret, header tanda tangan `webhook-*` yang dijelaskan di [Memverifikasi tanda tangan](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#verify-the-signature):

| Header | Nilai |
| ----- | ----- |
| `Content-Type` | `application/json` |
| `User-Agent` | `anthropic-dlp/1` |
| `Accept-Encoding` | `identity` |

Ada tiga event hook, yang dibedakan oleh field `type` tingkat atas. Frame prompt dikirim sekali untuk setiap permintaan inferensi yang diatur, sebelum inferensi dimulai. Frame panggilan alat dikirim ketika respons model berisi panggilan alat, sebelum salah satunya dijalankan, di organisasi yang mengaktifkan **Validate tool calls (validasi panggilan alat)**. [Frame file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#the-file-frame) dikirim untuk file yang dicakup oleh pemeriksaan file, sebelum file disimpan, di organisasi yang mengaktifkan **Check files (periksa file)**. Dalam setiap kasus, Anthropic menunggu hingga server keamanan AI Anda merespons atau timeout verdict berakhir. Sebuah organisasi dapat menerima sebagian frame tetapi tidak yang lain, jadi jangan berasumsi bahwa Anda menerima setiap jenis frame.

## Frame prompt

Body permintaan adalah objek JSON dengan field berikut:

| Field | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `type` | string | Event hook: `"prompt"`, `"tool_call"` (lihat [Frame panggilan alat](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#the-tool-call-frame)), atau `"file"` (lihat [Frame file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#the-file-frame)). Tangani nilai yang tidak dikenali dengan baik (lihat [Kompatibilitas ke depan](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#forward-compatibility)). |
| `request_id` | string | Pengidentifikasi opaque per frame untuk korelasi. Sama dengan header `webhook-id`. |
| `tenant_id` | string atau null | Pengidentifikasi opaque untuk organisasi pemilik permintaan. |
| `actor` | object | Principal yang menjadi atribusi permintaan, dibedakan berdasarkan `type` (`"user"`; untuk nilai baru, lihat [Kompatibilitas ke depan](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#forward-compatibility)). Objek ini memuat `id`, `email_address`, dan `groups` (lihat [Grup pengguna](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#user-groups)) milik pengguna, yang masing-masing dapat bernilai null. `id` adalah pengidentifikasi bertag, seperti `user_01AbCd...`, yang stabil di seluruh permintaan untuk akun yang sama. |
| `source` | object | Asal permintaan: produk Claude (`application`) dan jenis aplikasi (`client`). Lihat [Nilai source](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#source-values). |
| `messages` | array | Transkrip percakapan hingga panggilan model saat ini. Lihat [Blok konten](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#content-blocks). |
| `session_id` | string atau null | Pengidentifikasi percakapan opaque, jika ada. Jangan mem-parse-nya. Untuk Claude Code, ini adalah pengidentifikasi sesi best-effort yang dinyatakan oleh klien. |
| `model` | string atau null | Pengidentifikasi model publik untuk permintaan ini, jika tersedia. |
| `metadata` | object | Map ekstensi cadangan dari kunci string ke nilai string, yang saat ini dikirim kosong. Jangan mengandalkan isinya, dan pastikan server Anda tetap berfungsi baik saat field ini tidak ada, saat ada, maupun saat berisi kunci apa pun. |

Contoh body permintaan:

```json
{
  "type": "prompt",
  "request_id": "req_abc123",
  "tenant_id": "11111111-1111-1111-1111-111111111111",
  "actor": {
    "type": "user",
    "id": "user_01AbCdEfGhIjKlMnOpQrStUv",
    "email_address": "alice@example.com",
    "groups": [{ "name": "Finance" }]
  },
  "source": {
    "application": "claude-ai",
    "client": "web"
  },
  "session_id": "22222222-2222-2222-2222-222222222222",
  "model": "claude-sonnet-4-5",
  "messages": [
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "Summarize the attached report."
        },
        {
          "type": "attachment",
          "file_name": "q2-report.txt",
          "media_type": "text/plain",
          "size_bytes": null,
          "text": "Q2 revenue grew 14% quarter over quarter..."
        }
      ]
    }
  ],
  "metadata": {}
}
```

### Grup pengguna

`actor.groups` menyebutkan [grup](https://platform.claude.com/docs/id/manage-claude/user-management#groups-and-roles) tempat pengguna berada, baik yang dibuat di claude.ai maupun yang disediakan oleh penyedia identitas Anda. Tangani setiap kasus berikut:

* **Daftar objek:** Setiap objek memberikan `name` dari satu grup.
* **Daftar kosong:** Pengguna tidak berada dalam grup mana pun.
* **Null atau tidak ada:** Grup tidak diketahui. Harapkan hal ini pada setiap permintaan yang `actor.id`-nya bernilai null, seperti uji koneksi dan banyak permintaan dari Claude Tag. Hal ini juga terjadi ketika Anthropic tidak dapat mencari grup tersebut. Jangan menganggapnya sebagai daftar kosong, dan berikan kebijakan default untuk kasus ini pada server Anda.

Dua grup dapat memiliki nama yang sama, dan nama dapat berubah. Aturan yang mencocokkan nama berlaku untuk setiap grup dengan nama tersebut, dan berhenti berlaku untuk grup yang namanya diubah.

### Blok konten

Setiap entri di `messages` memiliki `role` berupa `user` atau `assistant` (hasil alat muncul di bawah peran `user`, sesuai dengan model konten Messages API publik) dan array `content` berisi blok yang dibedakan berdasarkan `type`:

| Blok `type` | Field |
| ----- | ----- |
| `text` | `text`: konten teks. |
| `tool_use` | `id`: pengidentifikasi yang dirujuk oleh hasil alat yang cocok. `tool_name`: nama alat. `input`: argumen yang diteruskan model ke alat. `tool_info`: hanya pada frame panggilan alat (dihilangkan di tempat lain, tidak pernah `null`), objek yang menyatakan siapa yang menjalankan atau menyediakan alat; lihat [Frame panggilan alat](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#the-tool-call-frame). |
| `tool_result` | `content`: output alat sebagai teks, dengan bagian-bagian digabungkan oleh baris baru; bagian biner seperti gambar diganti dengan penanda placeholder, dan byte mentah tidak pernah dikirim. `is_error`: apakah panggilan alat gagal. `tool_name`: nama alat, sehingga kebijakan dapat mengondisikan pada identitas alat tanpa merujuk silang ke blok sebelumnya. `tool_use_id`: `id` dari blok `tool_use` yang cocok. |
| `attachment` | `file_name`: nama file atau path asli. `media_type`: tipe media lampiran. `size_bytes`: ukuran file asli. `text`: konten teks lampiran jika tersedia, seperti teks dokumen yang diekstrak, transkrip audio, atau metadata tautan. Frame prompt tidak pernah berisi byte mentah lampiran. |

Selain `type`, `text` pada blok `text`, serta `content` dan `is_error` pada blok `tool_result`, field mana pun dapat bernilai `null` ketika nilainya tidak diketahui; misalnya, gambar tiba sebagai blok `attachment` dengan `file_name` dan `text` bernilai `null`.

Blok dengan `type` yang tidak Anda kenali adalah tambahan yang kompatibel ke depan. Satu-satunya field yang dijamin adalah `type`; kebijakan Anda boleh memeriksa field lain apa pun yang ada, tetapi tidak boleh menolak permintaan karena tipe yang tidak dikenali.

### Isi transkrip

Transkrip adalah percakapan hingga panggilan model saat ini. Isinya meliputi teks pesan, panggilan alat beserta hasilnya, teks lampiran yang diekstrak, dan giliran sebelumnya. Transkrip tidak pernah menyertakan “system prompt” (prompt sistem), definisi alat, penalaran tersembunyi Claude, atau byte file mentah. Hanya [frame file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#the-file-frame) yang dapat berisi byte sebuah file. Jika Claude hanya mendapatkan path file sebuah lampiran, transkrip hanya berisi teks yang dikembalikan alat dari file tersebut.

Teks dokumen dapat tiba dalam blok `attachment`, `text`, atau `tool_result`, jadi periksa ketiganya. Untuk konten yang tidak dikirim, lihat [Keterbatasan Inference hooks saat ini](https://platform.claude.com/docs/id/manage-claude/inference-hooks#current-limitations).

Giliran yang seluruh bloknya dikecualikan akan dihilangkan sepenuhnya. Karena itu, jangan berasumsi bahwa giliran user dan assistant selalu bergantian secara ketat.

Dengan [alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools), sebuah aplikasi dapat langsung menjawab panggilan alat dan mengirimkan output alat setelah percakapan melanjutkan dari panggilan tersebut. Masing-masing tiba sebagai blok `tool_result`, sehingga beberapa blok dapat memiliki `tool_use_id` yang sama. API dapat menambahkan teks singkat untuk Claude ke transkrip (lihat [Teks yang ditambahkan API](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#text-that-the-api-adds)). Contohnya adalah header dalam hasil dan prefiks pada setiap baris output yang terlambat. Aturan yang bergantung pada awal baris atau yang mencakup beberapa baris dapat melewatkan output tersebut. Lakukan pencocokan di dalam satu baris jika memungkinkan.

Transkrip dikirim tanpa dipotong, sehingga percakapan panjang dengan lampiran besar menghasilkan body permintaan yang besar. Dalam praktiknya, “context window” (jendela konteks) model menjaga body di bawah sekitar 10 MB, tetapi protokol mengizinkan hingga 64 MiB. Beberapa default umum jauh lebih kecil, termasuk nginx `client_max_body_size` sebesar 1 MB dan Express `express.json()` sebesar 100 kB, dan body yang ditolak dihitung sebagai kegagalan webhook, sehingga dengan penanganan kegagalan **Izinkan permintaan**, prompt yang terlalu besar akan mencapai model tanpa diperiksa.

### Nilai source

`source.application` menyebutkan produk Claude, dan `source.client` menyebutkan jenis aplikasi tempat produk tersebut digunakan. Misalnya, Claude Code dapat digunakan di alat baris perintah atau aplikasi desktop.

`source.application` adalah string terbuka, bukan enum tertutup. Nilai umum adalah `claude-ai`, `claude-code`, dan `cowork`; [uji koneksi](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration) dan [pemeriksaan pemulihan](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#circuit-breaker) circuit breaker otomatis menggunakan `config-test`. Nilai baru dapat muncul, dan server Anda tidak boleh menolak permintaan karena nilai yang tidak dikenalinya.

Dalam frame prompt dan frame panggilan alat, `source.client` biasanya menjelaskan aplikasi yang mengirim pesan terbaru pengguna dalam percakapan. Dalam frame file, nilai ini menjelaskan aplikasi yang mengunggah file. Nilainya adalah salah satu dari berikut ini:

| `source.client` | Arti |
| ----- | ----- |
| `"mobile"` | Aplikasi di ponsel atau tablet. |
| `"desktop"` | Aplikasi desktop. |
| `"web"` | Halaman di browser, termasuk browser ponsel. |
| `"cli"` | Alat baris perintah. |
| `"ide"` | Ekstensi editor kode. |
| `null` atau tidak ada | Aplikasi tidak diketahui atau bukan salah satu dari ini. |

Saat Anda menulis aturan berdasarkan `source.client`, bersiaplah untuk kasus-kasus berikut:

* **Nilainya dapat berupa `null` atau tidak ada untuk aplikasi apa pun, termasuk aplikasi seluler.** Nilainya juga dapat berupa `null` atau tidak ada untuk uji koneksi, skrip, dan eksekusi terjadwal. Berikan kebijakan default pada server Anda untuk nilai yang `null` atau tidak ada.
* **Nilai baru dapat muncul.** Perlakukan nilai yang tidak Anda kenali sebagai `null`.
* **Pengguna dapat mengendalikan sesi di komputernya dari ponsel.** Nilainya kemudian dapat berupa nilai milik komputer tersebut, seperti `"cli"`.

Perlakukan `source.application` dan `source.client` sebagai metadata perutean yang bersifat saran, bukan batas kepercayaan. Keduanya dapat bergantung pada apa yang dilaporkan aplikasi tentang dirinya sendiri, yang tidak diverifikasi oleh Anthropic. Jangan mendasarkan keputusan kebijakan yang kritis bagi keamanan hanya pada keduanya.

## Frame panggilan alat

Ketika Claude menghasilkan panggilan alat, Anthropic mengirimkan satu frame panggilan alat yang mencantumkannya. Satu putusan mencakup seluruh frame: Anda tidak dapat mengizinkan sebagian panggilan alat dan menolak yang lain. Frame dikirim ke endpoint yang sama dengan frame prompt, dengan header, tanda tangan, dan field tingkat atas yang sama. Kode yang dijalankan Claude di alat eksekusi kode juga dapat membuat panggilan alat. Anthropic mengirimkan panggilan tersebut dalam frame panggilan alat terpisah sebelum dijalankan.

Beberapa panggilan alat mungkin dihilangkan, dan respons yang hanya berisi panggilan seperti itu tidak menghasilkan frame panggilan alat. Lihat [Ketersediaan di ikhtisar Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks#availability).

Frame ini berbeda dari frame prompt dalam tiga hal:

* `type` adalah `"tool_call"`.
* `messages` hanya berisi pesan terbaru, yaitu pesan `assistant` yang baru saja dihasilkan Claude: blok `text` apa pun dan satu blok `tool_use` untuk setiap panggilan alat yang dicantumkan frame, dalam urutan yang dihasilkan model. Percakapan sebelumnya dihilangkan, karena frame prompt yang dikirim sebelum panggilan model tersebut sudah membawanya. Bacalah entri terakhir dari `messages`, karena protokol nantinya dapat menambahkan pesan sebelumnya di depannya.
* Setiap blok `tool_use` membawa objek `tool_info` yang menyatakan siapa yang menjalankan atau menyediakan alat.

Jika `session_id` ditetapkan, nilainya sama pada kedua frame. Frame panggilan alat memiliki `request_id` sendiri, yang bersifat opaque seperti milik frame prompt.

Frame ini berisi argumen setiap panggilan, bukan hasilnya. Hasil hanya mencapai server Anda ketika dikirim kembali ke Claude pada frame prompt yang dikirim kemudian, biasanya dalam blok `tool_result`. Di Claude Code dan Cowork, hasil yang tiba saat Claude sedang mengerjakan hal lain dapat datang dalam blok `text` dari pesan `user` sebagai gantinya. Beberapa hasil diganti dengan placeholder atau dihilangkan.

### Apa yang disampaikan `tool_info` kepada Anda

`tool_info` menyatakan siapa yang menjalankan atau menyediakan alat, bukan apa yang dapat dijangkau alat tersebut. Hanya `type` yang ada pada setiap alat. Field yang tidak berlaku atau tidak diketahui akan dihilangkan, tidak pernah `null`, sehingga `tool_info` bisa hanya berupa `{"type": "client"}`.

| Field | Ada pada | Deskripsi |
| ----- | ----- | ----- |
| `type` | Setiap alat | Salah satu nilai dalam tabel berikutnya. Nilai baru dapat muncul. Kembalikan putusan, bukan error, untuk nilai yang tidak Anda kenali. Jangan mengharapkan field lain bersamanya. |
| `tool_type` | Setiap alat platform dan sebagian alat klien | Tipe berversi dari alat yang didefinisikan Anthropic, seperti `web_search_20250305`. Cocokkan secara persis; jangan mem-parse nama atau tanggal darinya. |
| `toolset_name` | Sebagian alat | Nama untuk server atau grup alat tempat alat tersebut berada. Nama ini bukan pengidentifikasi yang stabil. |
| `origin` | Sebagian alat pihak ketiga | Skema, host, dan port non-default dari URL server. Ini dapat berupa alamat privat atau lokal, termasuk `localhost`. `origin` yang tidak ada berarti tidak diketahui, bukan aman. |
| `verified_origin` | Setiap alat yang memiliki `origin` | `true` hanya ketika Anthropic sendiri yang terhubung ke server tersebut. `false` hanya berarti Anthropic belum mengonfirmasi origin tersebut. |

`type` memiliki salah satu nilai berikut:

| Nilai | Arti |
| ----- | ----- |
| `"platform"` | Claude API menjalankan alat saat melayani permintaan. |
| `"application"` | Anthropic menjalankan alat sebagai bagian dari aplikasi yang membuat permintaan. |
| `"third_party"` | Alat berada pada server yang diketahui Anthropic, seperti konektor atau server MCP. Ini tidak berarti Anthropic telah memeriksa server tersebut. |
| `"client"` | Alat lainnya, biasanya alat yang dijalankan oleh aplikasi yang memanggil Claude. |

Contoh blok `tool_use` untuk alat pada server MCP:

```json
{
  "type": "tool_use",
  "id": "toolu_01GhIjKlMnOpQrStUvWxYzAb",
  "tool_name": "crm_search",
  "input": {
    "query": "accounts renewing in Q4"
  },
  "tool_info": {
    "type": "third_party",
    "toolset_name": "crm",
    "origin": "https://mcp.crm.example.com",
    "verified_origin": true
  }
}
```

### Tulis aturan yang tetap berfungsi

Protokol mendefinisikan field di halaman ini. Protokol tidak mendefinisikan nilai apa yang dibawa oleh alat tertentu. `tool_name`, field `input`, dan nilai `tool_info` suatu alat dapat berbeda antar produk Claude dan antar percakapan, serta dapat berubah seiring waktu. Praktik berikut menjaga aturan Anda tetap berfungsi:

* **Pindai seluruh `input` untuk konten sensitif.** Cara ini berfungsi apa pun label alatnya.
* **Tolak ketika salah satu nilai cocok.** Aturan yang memerlukan beberapa nilai untuk cocok akan meloloskan panggilan ketika salah satunya berbeda atau tidak ada.
* **Jangan mengizinkan hanya berdasarkan nama atau `tool_info.type`.** Alat lain dapat memiliki nilai yang sama. Hanya `origin` dengan `verified_origin` bernilai `true` yang mengonfirmasi alamat server.
* **Pilih putusan untuk panggilan yang tidak cocok dengan aturan mana pun.** Bersiaplah menerima nama yang belum pernah Anda lihat.
* **Periksa aturan Anda terhadap lalu lintas Anda sendiri.** Catat nilai `tool_name` dan `tool_info` yang Anda terima dan tinjau secara berkala.

## Frame file

Ketika seorang anggota mengunggah file yang dicakup oleh [pemeriksaan file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-file-checks), Anthropic mengirimkan frame file sebelum file disimpan atau mencapai Claude. Frame dikirim ke endpoint yang sama dengan frame lainnya, dengan header dan tanda tangan yang sama, dan satu putusan menentukan unggahan tersebut. Pemeriksaan file masih dalam tahap beta, dan hanya organisasi yang mengaktifkan **Check files** yang menerima frame file. **Uji koneksi** tidak mengirimkan frame file.

Frame ini berbeda dari frame prompt dalam hal-hal berikut:

* `type` adalah `"file"`.
* Frame ini memiliki objek `file`, dan tidak memiliki `messages` maupun `model`.
* `session_id` adalah pengidentifikasi percakapan yang dikirim aplikasi atau `null` jika tidak ada sesi. Nilai ini bukan bukti bahwa percakapan tersebut ada atau milik anggota tersebut, jadi jangan mendasarkan aturan padanya.

Objek `file` memiliki field berikut:

| Field | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `file_name` | string | Nama yang diberikan pemanggil, atau nama yang ditetapkan jalur unggahan sebagai gantinya. Nama yang panjang dapat dipotong, biasanya dengan mempertahankan ekstensi, jadi jangan mengandalkan karakter terakhir sebelum ekstensi. |
| `media_type` | string | Best effort: dibaca dari byte file jika memungkinkan, jika tidak, tipe yang diklaim pemanggil. `application/octet-stream` jika keduanya tidak memberikan tipe. |
| `size_bytes` | integer atau null | Ukuran file. Nilainya dapat berupa nilai yang dilaporkan pemanggil, dan bernilai `null` jika Anthropic tidak mengetahui ukurannya saat mengirim frame. |
| `sensitivity_labels` | object | Apa yang ditemukan Anthropic saat mencari label. Selalu ada. Lihat [Label sensitivitas](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#file-frame-sensitivity-labels). |
| `content` | object | File itu sendiri, atau alasan file tidak dikirim. Selalu ada. Lihat [Konten file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#file-frame-content). |

Contoh body permintaan, dengan **Send file content** nonaktif:

```json
{
  "type": "file",
  "request_id": "req_def456",
  "tenant_id": "11111111-1111-1111-1111-111111111111",
  "session_id": "22222222-2222-2222-2222-222222222222",
  "actor": {
    "type": "user",
    "id": "user_01AbCdEfGhIjKlMnOpQrStUv",
    "email_address": "alice@example.com",
    "groups": [{ "name": "Finance" }]
  },
  "source": {
    "application": "claude-ai",
    "client": "web"
  },
  "metadata": {},
  "file": {
    "file_name": "q2-report.docx",
    "media_type": "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
    "size_bytes": 48213,
    "sensitivity_labels": {
      "type": "found",
      "labels": [
        {
          "type": "mip",
          "label_id": "33333333-3333-3333-3333-333333333333",
          "entra_tenant_id": "44444444-4444-4444-4444-444444444444"
        }
      ]
    },
    "content": {
      "type": "not_sent",
      "reason": "not_enabled"
    }
  }
}
```

### Label sensitivitas Microsoft Purview (label MIP)

`sensitivity_labels` memiliki `type` berupa `found`, `unreadable`, `not_applicable`, atau `not_checked`. `found` menambahkan `labels`, yaitu daftar berisi 0 hingga 16 label. `unreadable` dan `not_checked` menambahkan `reason`.

| `type` | Artinya | Nilai `reason` |
| ----- | ----- | ----- |
| `found` | `labels` mencantumkan hingga 16 label, tanpa urutan tertentu. Daftar kosong berarti Anthropic tidak menemukan label. | Tidak ada field `reason` |
| `unreadable` | File dapat memuat label, tetapi Anthropic tidak dapat membacanya, karena alasan yang terletak pada file. | `encrypted`, `legacy_binary`, `damaged`, `too_large`, atau `null` |
| `not_applicable` | Anthropic tidak membaca label dari jenis file ini, seperti gambar atau file teks. | Tidak ada field `reason` |
| `not_checked` | Anthropic tidak membaca label, atau pembacaan tidak selesai. | `time_limit`, `failed`, `not_supported`, atau `null` |

Setiap `reason` memiliki arti berikut:

| Alasan | Artinya |
| ----- | ----- |
| `encrypted` | File dienkripsi atau dilindungi hak akses. Tidak setiap file seperti itu menghasilkan alasan ini. |
| `legacy_binary` | File berformat Office biner lama dan tidak ada label yang dapat dibaca. File lama dengan label yang dapat dibaca menghasilkan `found`. |
| `damaged` | File rusak. |
| `too_large` | Data label file, atau struktur yang memuatnya, melebihi batas yang diizinkan oleh pembacaan. Hal ini tidak berkaitan dengan batas ukuran file Anda. |
| `time_limit` | Waktu pembacaan habis. Anthropic menunggu 1 detik untuk label. |
| `failed` | Pembacaan gagal, Anthropic melewatinya, atau Anthropic tidak dapat mengandalkan jawabannya. |
| `not_supported` | Jalur unggahan tidak membaca label. |
| `null` | Tidak ada alasan lain yang sesuai. |

[Memeriksa label sensitivitas Microsoft Purview (label MIP) tanpa konten file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#check-labels-only) menjelaskan hal-hal yang perlu dipertimbangkan dalam sebuah aturan.

Label dengan `type` `mip` memiliki field berikut:

| Field | Tipe | Deskripsi |
| ----- | ----- | ----- |
| `type` | string | `"mip"`, label Microsoft Purview Information Protection. |
| `label_id` | string | GUID label, dalam huruf kecil, tanpa kurung kurawal. |
| `entra_tenant_id` | string atau null | GUID tenant yang disebutkan oleh label, dalam bentuk yang sama. `null` jika label tidak menyebutkan tepat satu tenant sebagai GUID. |

### Konten file

`content` adalah salah satu dari berikut ini:

| `type` | Field |
| ----- | ----- |
| `base64` | `data`: seluruh file sebagaimana diterima jalur unggahan, dalam base64 (RFC 4648 bagian 4, dengan padding). |
| `not_sent` | `reason`: `not_supported` jika jalur unggahan tidak mengirimkan konten, `not_enabled` jika organisasi Anda belum mengaktifkan konten, atau `null` jika keduanya tidak sesuai. |

`sensitivity_labels` tidak bergantung pada apakah `content` berisi file. Dengan `not_sent`, buat keputusan berdasarkan bagian frame lainnya, sesuai kebijakan Anda sendiri. Untuk membuat keputusan hanya berdasarkan label, lihat [Memeriksa label sensitivitas Microsoft Purview (label MIP) tanpa konten file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#check-labels-only).

### Ukuran permintaan

Frame jenis apa pun tidak pernah melebihi 64 MiB. Sebelum Pemilik mengaktifkan **Send file content**, server Anda harus menerima body permintaan hingga batas tersebut. Jika tidak, Pemilik harus menurunkan **Largest file size (MB)** sehingga frame file tetap di bawah batas yang dapat diterima server Anda. Frame dengan konten berukuran sekitar sepertiga lebih besar daripada file, sehingga dengan batas ukuran default 30 MiB, frame dapat mencapai sekitar 40 MiB. Menurunkan batas tersebut tidak membuat frame prompt lebih kecil. Permintaan tidak dikompresi. Frame file tanpa konten berukuran kecil.

Batas default banyak server jauh lebih rendah, seperti yang dijelaskan di [Isi transkrip](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#what-the-transcript-contains). Frame file yang ditolak adalah [kegagalan webhook](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#webhook-failures), sehingga dengan **Izinkan permintaan**, file tersebut berlanjut tanpa diperiksa, dan HTTP `413` dari server Anda adalah kegagalan seperti yang lainnya. Di luar mode bayangan, kegagalan ini dihitung terhadap [circuit breaker](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#circuit-breaker), dan pemicuan breaker juga menghentikan pemeriksaan prompt.

### Perlakukan frame file sebagai tidak tepercaya

* Pemanggil dapat memilih `file_name` dan dapat memengaruhi `media_type` serta `size_bytes`. Nilai-nilai tersebut belum tentu sesuai dengan file. Anthropic juga dapat membersihkan atau memperpendek `file_name`.
* File di `data` adalah apa yang dikirim pemanggil, tanpa diperiksa. File tersebut dapat memiliki format yang salah atau dibuat untuk merusak parser.
* `sensitivity_labels` melaporkan apa yang dinyatakan oleh file. Label hanyalah teks di dalam file, sehingga siapa pun yang dapat mengedit file dapat mengubah atau menghapus label tersebut.
* `actor`, `file_name`, dan `content` dapat berisi data pribadi. Jangan masukkan ke log serbaguna.

### Frame dan file

Jangan menghitung frame sebagai file. Satu file dapat mencapai server Anda lebih dari sekali, dalam frame terpisah, masing-masing dengan `request_id` dan putusannya sendiri. Misalnya, dokumen yang dilampirkan anggota dalam chat atau proyek dapat menghasilkan dua frame, dan tidak ada yang menghubungkan keduanya. Unggahan baru dari file yang sama juga merupakan frame baru. Dasarkan setiap putusan hanya pada isi frame, sehingga file yang sama mendapatkan jawaban yang sama.

Ketika sebuah unggahan menggantikan file yang tersimpan, `file_name` adalah nama file yang tersimpan, dan bagian `file` lainnya menjelaskan file baru. Tidak ada apa pun dalam frame yang membedakan penggantian dari unggahan baru.

Tidak setiap file mencapai server Anda. Anthropic dapat menolak file tanpa mengirim frame, misalnya file yang melebihi batas ukuran Anda, dan dapat membiarkan file berlanjut tanpa frame, misalnya file yang tidak dicakup oleh pemeriksaan file. Jika Anthropic harus mengirim konten tetapi tidak dapat membaca file, Anthropic tidak mengirim frame, dan pengaturan **Penanganan kegagalan** Anda yang menentukan nasib file tersebut.

## Mengembalikan putusan

Respons dengan HTTP 200 dan body putusan JSON untuk kedua hasil; field `action` yang membedakannya. Untuk mengizinkan permintaan:

```json
{
  "action": "allow"
}
```

Untuk menolaknya:

```json
{
  "action": "deny",
  "deny_reason": "This prompt appears to contain customer payment card data, which your organization's policy does not allow.",
  "reference_id": "scan_01HXPT4R9V"
}
```

| Field | Batasan | Semantik |
| ----- | ----- | ----- |
| `action` | `"allow"` atau `"deny"`; wajib | `allow` membiarkan inferensi atau file berlanjut; `deny` menolak inferensi atau file tersebut. |
| `deny_reason` | string atau null; maksimal 500 karakter, nilai yang lebih panjang dipotong | Ditampilkan kepada pengguna akhir ketika `action` adalah `deny`, meskipun pada frame file pesan ini mungkin tidak sampai kepada mereka; diabaikan pada `allow`. |
| `reference_id` | string atau null; maksimal 50 karakter dari `[A-Za-z0-9._:/-]` | Pengidentifikasi Anda sendiri untuk evaluasi ini. Dicatat pada [aktivitas kepatuhan](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) `inference_hooks_request_denied` milik penolakan tersebut dan tidak pernah ditampilkan kepada pengguna akhir. Jaga agar tetap opaque: tanpa konten permintaan dan tanpa data pribadi. |

Deny tidak pernah dibuang karena masalah format: `deny_reason` yang terlalu panjang dipotong, `reference_id` yang salah format dibuang secara diam-diam, dan `action` tetap dihormati.

Kebalikannya tidak berlaku. Apa pun selain HTTP 200 dengan putusan yang dapat di-parse adalah kegagalan webhook, dan [penanganan kegagalan](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration) organisasi Anda yang berlaku alih-alih putusan. Secara khusus:

* Jangan menandakan deny dengan status error. Respons non-200 adalah kegagalan, bukan deny.
* Nilai `action` apa pun selain `allow` atau `deny` diperlakukan sebagai kegagalan webhook.

Anthropic membaca maksimal 64 KiB dari body respons, dan body harus tidak terkompresi. Redirect tidak diikuti, dan cookie diabaikan. Field yang tidak dikenal dalam body verdict diabaikan, sehingga Anda dapat mengembalikan objek yang lebih kaya bersama field yang didokumentasikan di sini.

Frame panggilan alat menggunakan body putusan yang sama, dan setiap aturan di bagian ini berlaku untuknya tanpa perubahan. `allow` membiarkan panggilan alat berjalan dan respons berlanjut; `deny` menghentikan semuanya dan mengakhiri respons dengan error yang sama seperti prompt yang ditolak, termasuk `deny_reason` Anda. Teks yang sudah dikirim sebelum panggilan alat pertama tidak ditarik kembali.

Frame file juga menggunakan body putusan yang sama. `allow` membiarkan file berlanjut. `deny` menolak unggahan tersebut: Anthropic tidak menyimpan file atau meneruskan salinan tersebut ke Claude. Deny mungkin tidak menghentikan teks yang dibaca sendiri oleh aplikasi dan dikirim bersama pesan; lihat [Apa yang tidak dicakup pemeriksaan file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-file-checks#what-a-file-check-doesnt-cover). Tidak seperti pada frame lainnya, `deny_reason` mungkin tidak sampai kepada anggota; lihat [Cara kerja pemeriksaan file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-file-checks#how-a-file-check-works).

## Memverifikasi tanda tangan

Permintaan ditandatangani sesuai dengan spesifikasi [Standard Webhooks](https://www.standardwebhooks.com/), menggunakan tiga header. Anthropic mengirimkan nama header dalam huruf kecil, dan proxy bebas mengubah kapitalisasinya, jadi cari header secara case-insensitive.

| Header | Isi |
| ----- | ----- |
| `webhook-id` | Pengidentifikasi unik untuk pengiriman ini. Nilainya sama dengan `request_id` pada body. Gunakan sebagai “idempotency key” (kunci idempotensi) dan sebagai komponen pertama dari payload yang ditandatangani. |
| `webhook-timestamp` | Waktu Unix dalam detik, sebagai string desimal, saat permintaan ditandatangani. Tolak timestamp yang berselisih lebih dari 5 menit dari jam server Anda, ke arah mana pun. |
| `webhook-signature` | Satu atau beberapa nilai `v1,<base64>` yang dipisahkan spasi. Setiap nilai adalah HMAC-SHA256 atas `{webhook-id}.{webhook-timestamp}.{raw body bytes}`. Terima permintaan jika ada nilai yang cocok dengan milik Anda, menggunakan perbandingan waktu-konstan. |

Dua detail berikut menjadi penyebab sebagian besar bug verifikasi:

* **Verifikasi byte mentah.** Hitung HMAC atas body persis seperti yang diterima, sebelum parsing JSON atau pengodean ulang apa pun.
* **Dekode secret dengan dekoder base64 standar.** “Signing secret” (rahasia penandatanganan) adalah nilai setelah prefiks `whsec_`. Nilai ini dikodekan dengan alfabet base64 standar (`+` dan `/`), sama seperti tanda tangan di header. Dekoder yang aman untuk URL akan menghasilkan byte kunci yang salah setiap kali secret mengandung `+` atau `/`, dan hal ini hampir selalu terjadi.

Setelah organisasi Anda memiliki rahasia penandatanganan, setiap permintaan yang dikirim Anthropic akan ditandatangani, termasuk uji koneksi. Hal ini karena alur penyiapan membuat secret sebelum uji pertama dijalankan. [Mengaktifkan Inference hooks memerlukan secret](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration), jadi tolak setiap permintaan yang datang tanpa tanda tangan. Ada satu pengecualian. Organisasi yang mengaktifkan Inference hooks sebelum secret diwajibkan akan terus mengirim permintaan tanpa tanda tangan hingga administratornya membuat secret. Terima permintaan tanpa tanda tangan hanya sampai administrator Anda mengonfirmasi bahwa secret sudah ada, lalu tolak permintaan tersebut.

[Merotasi secret](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#rotate-your-signing-secret) berlaku seketika. Namun, permintaan yang ditandatangani dengan secret sebelumnya masih dapat tiba selama sekitar satu menit setelahnya, ditambah permintaan yang sudah dalam perjalanan. Konfigurasikan server keamanan AI Anda agar menerima tanda tangan dari kedua secret selama masa peralihan, sehingga permintaan yang terlambat tersebut tidak ditolak.

Contoh-contoh berikut adalah implementasi server. Server keamanan AI adalah layanan HTTPS yang berjalan lama, bukan permintaan sekali jalan. Jika pustaka standar suatu bahasa menyediakan HMAC, contoh tersebut tidak menggunakan pustaka lain. Proyek [Standard Webhooks](https://www.standardwebhooks.com/) juga menerbitkan pustaka verifikasi untuk sebagian besar bahasa.

<CodeGroup exclude="shell">
  ```python Python
  import base64
  import hashlib
  import hmac
  import time

  TOLERANCE_SECONDS = 300


  def verify(secret: str, headers: dict[str, str], body: bytes) -> bool:
      """Return True if the body was signed by Anthropic for this organization.

      Anthropic sends header names in lowercase, but proxies are free to
      re-case them, so normalize the lookup to lowercase.
      """
      lowercased = {name.lower(): value for name, value in headers.items()}
      try:
          message_id = lowercased["webhook-id"]
          timestamp = lowercased["webhook-timestamp"]
          signatures = lowercased["webhook-signature"]
      except KeyError:
          return False  # unsigned request: not from Anthropic

      try:
          signed_at = int(timestamp)
      except ValueError:
          return False
      if abs(time.time() - signed_at) > TOLERANCE_SECONDS:
          return False  # replayed, or the clocks disagree

      try:
          key = base64.b64decode(secret.removeprefix("whsec_"), validate=True)
      except ValueError:
          return False  # misconfigured secret: reject rather than crash
      if not key:
          return False  # empty key: anyone could forge a signature

      payload = f"{message_id}.{timestamp}.".encode() + body
      expected = b"v1," + base64.b64encode(
          hmac.new(key, payload, hashlib.sha256).digest()
      )

      # Bandingkan byte: compare_digest pada str memunculkan error untuk input non-ASCII.
      return any(
          hmac.compare_digest(expected, candidate.encode())
          for candidate in signatures.split()
      )
  ```

  ```typescript TypeScript
  import { createHmac, timingSafeEqual } from "node:crypto";
  import type { IncomingHttpHeaders } from "node:http";

  const TOLERANCE_SECONDS = 300;

  /**
   * Returns true if the body was signed by Anthropic for this organization.
   *
   * Node lowercases incoming header names, matching how Anthropic sends
   * them, so look them up in lowercase.
   */
  export function verify(secret: string, headers: IncomingHttpHeaders, body: Buffer): boolean {
    const messageId = headers["webhook-id"];
    const timestamp = headers["webhook-timestamp"];
    const signatures = headers["webhook-signature"];
    if (
      typeof messageId !== "string" ||
      typeof timestamp !== "string" ||
      typeof signatures !== "string"
    ) {
      return false; // unsigned request: not from Anthropic
    }

    const signedAt = Number(timestamp);
    if (
      !Number.isFinite(signedAt) ||
      Math.abs(Date.now() / 1000 - signedAt) > TOLERANCE_SECONDS
    ) {
      return false; // replayed, or the clocks disagree
    }

    const key = Buffer.from(secret.replace(/^whsec_/, ""), "base64");
    if (key.length === 0) {
      return false; // empty key: anyone could forge a signature
    }

    const payload = Buffer.concat([Buffer.from(`${messageId}.${timestamp}.`), body]);
    const expected = Buffer.from(
      "v1," + createHmac("sha256", key).update(payload).digest("base64")
    );

    return signatures.split(" ").some((candidate) => {
      const candidateBytes = Buffer.from(candidate);
      return (
        candidateBytes.length === expected.length && timingSafeEqual(candidateBytes, expected)
      );
    });
  }
  ```

  ```csharp C#
  using System.Security.Cryptography;
  using System.Text;

  static class InferenceHooks
  {
      private const int ToleranceSeconds = 300;

      /// <summary>
      /// Mengembalikan true jika body ditandatangani oleh Anthropic untuk organisasi ini.
      /// Anthropic mengirim nama header dalam huruf kecil, tetapi proxy bebas
      /// mengubah kapitalisasinya, jadi cocokkan tanpa membedakan huruf besar/kecil.
      /// </summary>
      public static bool Verify(string secret, IReadOnlyDictionary<string, string> headers, byte[] body)
      {
          // TryAdd mempertahankan nilai pertama jika proxy mengirim nama duplikat beda kapitalisasi;
          // konstruktor penyalin justru akan melempar exception untuk kasus tersebut.
          var lookup = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase);
          foreach (var (name, value) in headers)
          {
              lookup.TryAdd(name, value);
          }

          if (!lookup.TryGetValue("webhook-id", out var messageId) ||
              !lookup.TryGetValue("webhook-timestamp", out var timestamp) ||
              !lookup.TryGetValue("webhook-signature", out var signatures))
          {
              return false; // unsigned request: not from Anthropic
          }

          if (!long.TryParse(timestamp, out var signedAt) ||
              Math.Abs(DateTimeOffset.UtcNow.ToUnixTimeSeconds() - signedAt) > ToleranceSeconds)
          {
              return false; // replayed, or the clocks disagree
          }

          // Alfabet base64 standar: decoder yang aman untuk URL menghasilkan byte kunci yang salah.
          var encodedKey = secret.StartsWith("whsec_") ? secret["whsec_".Length..] : secret;
          byte[] key;
          try
          {
              key = Convert.FromBase64String(encodedKey);
          }
          catch (FormatException)
          {
              return false; // misconfigured secret: reject rather than crash
          }
          if (key.Length == 0)
          {
              return false; // empty key: anyone could forge a signature
          }

          byte[] payload = [.. Encoding.UTF8.GetBytes($"{messageId}.{timestamp}."), .. body];
          var expected = Encoding.UTF8.GetBytes(
              "v1," + Convert.ToBase64String(HMACSHA256.HashData(key, payload)));

          // FixedTimeEquals berjalan dalam waktu konstan dan mengembalikan false jika panjangnya tidak sama.
          return signatures.Split(' ', StringSplitOptions.RemoveEmptyEntries).Any(candidate =>
              CryptographicOperations.FixedTimeEquals(Encoding.UTF8.GetBytes(candidate), expected));
      }
  }
  ```

  ```go Go
  package hooks

  import (
  	"crypto/hmac"
  	"crypto/sha256"
  	"encoding/base64"
  	"net/http"
  	"strconv"
  	"strings"
  	"time"
  )

  const toleranceSeconds = 300

  // verify melaporkan apakah body ditandatangani oleh Anthropic untuk organisasi ini.
  // net/http mengkanonikalisasi nama header saat pencarian, jadi nama dengan huruf besar/kecil berbeda tetap cocok.
  func verify(secret string, header http.Header, body []byte) bool {
  	messageID := header.Get("webhook-id")
  	timestamp := header.Get("webhook-timestamp")
  	signatures := header.Get("webhook-signature")
  	if messageID == "" || timestamp == "" || signatures == "" {
  		return false // unsigned request: not from Anthropic
  	}

  	signedAt, err := strconv.ParseInt(timestamp, 10, 64)
  	if err != nil {
  		return false
  	}
  	age := time.Now().Unix() - signedAt
  	if age > toleranceSeconds || age < -toleranceSeconds {
  		return false // replayed, or the clocks disagree
  	}

  	// Alfabet base64 standar: decoder yang aman untuk URL akan menghasilkan byte kunci yang salah.
  	key, err := base64.StdEncoding.DecodeString(strings.TrimPrefix(secret, "whsec_"))
  	if err != nil {
  		return false
  	}
  	if len(key) == 0 {
  		return false // empty key: anyone could forge a signature
  	}

  	mac := hmac.New(sha256.New, key)
  	mac.Write([]byte(messageID + "." + timestamp + "."))
  	mac.Write(body)
  	expected := "v1," + base64.StdEncoding.EncodeToString(mac.Sum(nil))

  	for _, candidate := range strings.Fields(signatures) {
  		if hmac.Equal([]byte(candidate), []byte(expected)) { // constant-time
  			return true
  		}
  	}
  	return false
  }
  ```

  ```java Java
  import java.nio.charset.StandardCharsets;
  import java.security.GeneralSecurityException;
  import java.security.MessageDigest;
  import java.time.Instant;
  import java.util.Base64;
  import java.util.HashMap;
  import java.util.Locale;
  import java.util.Map;
  import javax.crypto.Mac;
  import javax.crypto.spec.SecretKeySpec;

  public final class InferenceHookVerifier {
      private static final long TOLERANCE_SECONDS = 300;

      /**
       * Returns true if the body was signed by Anthropic for this organization.
       *
       * <p>Anthropic sends header names in lowercase, but proxies are free to
       * re-case them, so normalize the lookup to lowercase.
       */
      public static boolean verify(String secret, Map<String, String> headers, byte[] body) {
          Map<String, String> lowercased = new HashMap<>();
          headers.forEach((name, value) -> lowercased.put(name.toLowerCase(Locale.ROOT), value));

          String messageId = lowercased.get("webhook-id");
          String timestamp = lowercased.get("webhook-timestamp");
          String signatures = lowercased.get("webhook-signature");
          if (messageId == null || timestamp == null || signatures == null) {
              return false; // unsigned request: not from Anthropic
          }

          long signedAt;
          try {
              signedAt = Long.parseLong(timestamp);
          } catch (NumberFormatException _) {
              return false;
          }
          if (Math.abs(Instant.now().getEpochSecond() - signedAt) > TOLERANCE_SECONDS) {
              return false; // replayed, or the clocks disagree
          }

          // Alfabet base64 standar: decoder yang aman untuk URL akan menghasilkan byte kunci yang salah.
          byte[] key;
          try {
              key = Base64.getDecoder().decode(
                  secret.startsWith("whsec_") ? secret.substring("whsec_".length()) : secret);
          } catch (IllegalArgumentException _) {
              return false; // misconfigured secret: reject rather than crash
          }

          byte[] expected;
          try {
              Mac mac = Mac.getInstance("HmacSHA256");
              mac.init(new SecretKeySpec(key, "HmacSHA256"));
              mac.update((messageId + "." + timestamp + ".").getBytes(StandardCharsets.UTF_8));
              expected = ("v1," + Base64.getEncoder().encodeToString(mac.doFinal(body)))
                  .getBytes(StandardCharsets.UTF_8);
          } catch (GeneralSecurityException impossible) {
              // Setiap JVM menyertakan HmacSHA256, jadi ini tidak pernah terpicu saat runtime.
              throw new IllegalStateException(impossible);
          }

          for (String candidate : signatures.split(" ")) {
              if (MessageDigest.isEqual(candidate.getBytes(StandardCharsets.UTF_8), expected)) {
                  return true; // MessageDigest.isEqual is constant-time
              }
          }
          return false;
      }
  }
  ```

  ```php PHP
  const TOLERANCE_SECONDS = 300;

  /**
   * Returns true if the body was signed by Anthropic for this organization.
   *
   * Anthropic sends header names in lowercase, but proxies are free to
   * re-case them, so normalize the lookup to lowercase.
   */
  function verify(string $secret, array $headers, string $body): bool
  {
      $lowercased = array_change_key_case($headers, CASE_LOWER);
      $messageId = $lowercased['webhook-id'] ?? null;
      $timestamp = $lowercased['webhook-timestamp'] ?? null;
      $signatures = $lowercased['webhook-signature'] ?? null;
      if ($messageId === null || $timestamp === null || $signatures === null) {
          return false; // unsigned request: not from Anthropic
      }

      $signedAt = filter_var($timestamp, FILTER_VALIDATE_INT);
      if ($signedAt === false || abs(time() - $signedAt) > TOLERANCE_SECONDS) {
          return false; // replayed, or the clocks disagree
      }

      // Alfabet base64 standar: decoder yang aman untuk URL akan menghasilkan byte kunci yang salah.
      $encodedKey = str_starts_with($secret, 'whsec_') ? substr($secret, strlen('whsec_')) : $secret;
      $key = base64_decode($encodedKey, strict: true);
      if ($key === false) {
          return false;
      }
      if ($key === '') {
          return false; // empty key: anyone could forge a signature
      }

      $payload = "{$messageId}.{$timestamp}." . $body;
      $expected = 'v1,' . base64_encode(hash_hmac('sha256', $payload, $key, binary: true));

      foreach (explode(' ', $signatures) as $candidate) {
          if (hash_equals($expected, $candidate)) { // constant-time
              return true;
          }
      }
      return false;
  }
  ```

  ```ruby Ruby
  # base64 adalah gem bawaan (bundled gem) di Ruby 3.4: aplikasi yang dikelola Bundler menambahkan gem "base64".
  require "base64"
  require "openssl"

  TOLERANCE_SECONDS = 300

  # Mengembalikan true jika body ditandatangani oleh Anthropic untuk organisasi ini.
  #
  # Anthropic mengirim nama header dalam huruf kecil, tetapi proxy bebas
  # mengubah kapitalisasinya, jadi normalisasikan pencarian ke huruf kecil.
  def verify(secret, headers, body)
    lowercased = headers.transform_keys(&:downcase)
    message_id = lowercased["webhook-id"]
    timestamp = lowercased["webhook-timestamp"]
    signatures = lowercased["webhook-signature"]
    if message_id.nil? || timestamp.nil? || signatures.nil?
      return false # unsigned request: not from Anthropic
    end

    signed_at = Integer(timestamp, exception: false)
    if signed_at.nil? || (Time.now.to_i - signed_at).abs > TOLERANCE_SECONDS
      return false # replayed, or the clocks disagree
    end

    # Alfabet base64 standar: dekoder yang aman untuk URL menghasilkan byte kunci yang salah.
    begin
      key = Base64.strict_decode64(secret.delete_prefix("whsec_"))
    rescue ArgumentError
      return false # misconfigured secret: reject rather than crash
    end
    return false if key.empty? # empty key: anyone could forge a signature

    # Masukkan body secara terpisah agar encoding-nya tidak perlu cocok dengan encoding prefiks.
    hmac = OpenSSL::HMAC.new(key, "SHA256")
    hmac.update("#{message_id}.#{timestamp}.")
    hmac.update(body)
    expected = "v1," + Base64.strict_encode64(hmac.digest)

    signatures.split(" ").any? do |candidate|
      # fixed_length_secure_compare memunculkan error jika panjang tidak cocok, jadi periksa panjang terlebih dahulu.
      candidate.bytesize == expected.bytesize &&
        OpenSSL.fixed_length_secure_compare(candidate, expected)
    end
  end
  ```

  ```rust Rust
  use std::time::{SystemTime, UNIX_EPOCH};

  use base64::prelude::*;
  use hmac::{Hmac, KeyInit, Mac};
  use http::HeaderMap;
  use sha2::Sha256;

  const TOLERANCE_SECONDS: u64 = 300;

  /// Mengembalikan true jika body ditandatangani oleh Anthropic untuk organisasi ini.
  fn verify(secret: &str, headers: &HeaderMap, body: &[u8]) -> bool {
      // HeaderMap mencari nama tanpa membedakan huruf besar/kecil.
      let header = |name| headers.get(name)?.to_str().ok();
      let (Some(message_id), Some(timestamp), Some(signatures)) = (
          header("webhook-id"),
          header("webhook-timestamp"),
          header("webhook-signature"),
      ) else {
          return false; // unsigned request: not from Anthropic
      };

      let now = SystemTime::now().duration_since(UNIX_EPOCH);
      let (Ok(now), Ok(signed_at)) = (now, timestamp.parse()) else {
          return false;
      };
      if now.as_secs().abs_diff(signed_at) > TOLERANCE_SECONDS {
          return false; // replayed, or the clocks disagree
      }

      let key = match BASE64_STANDARD.decode(secret.trim_prefix("whsec_")) {
          Ok(key) if !key.is_empty() => key,
          _ => return false, // misconfigured secret: reject rather than crash
      };

      let mac = Hmac::<Sha256>::new_from_slice(&key)
          .expect("HMAC takes a key of any length")
          .chain_update(format!("{message_id}.{timestamp}."))
          .chain_update(body);

      // verify_slice() membandingkan dalam waktu konstan.
      signatures
          .split_whitespace()
          .filter_map(|candidate| BASE64_STANDARD.decode(candidate.strip_prefix("v1,")?).ok())
          .any(|signature| mac.clone().verify_slice(&signature).is_ok())
  }
  ```
</CodeGroup>

## Semantik operasional

### Batas waktu dan percobaan ulang

Administrator Anda menetapkan batas waktu putusan antara 1 dan 10.000ms (default 5.000ms). Anggaran waktu ini mencakup seluruh pertukaran: koneksi, TLS handshake, permintaan, dan respons. Batas waktu yang sama berlaku untuk frame panggilan alat. Frame file memiliki batas waktunya sendiri, **File verdict timeout (ms)**: juga 1 hingga 10.000ms, dengan default 10.000ms. Batas waktu ini juga mencakup pengiriman frame, sehingga frame besar pada koneksi lambat dapat mengalami timeout.

Anthropic melakukan percobaan ulang tepat satu kali, setelah jeda 100ms, dan hanya ketika upaya koneksi gagal. Percobaan ulang berbagi anggaran timeout yang sama dan membawa `webhook-id` serta tanda tangan yang sama. Setelah server keamanan AI Anda merespons, pertukaran tidak pernah dicoba ulang.

### Kegagalan webhook

Timeout, status non-200 (termasuk redirect), body respons yang tidak dapat di-parse atau terlalu besar, dan endpoint yang tidak dapat dijangkau semuanya merupakan kegagalan webhook. Kegagalan webhook tidak pernah menjadi deny; sebaliknya, pengaturan [penanganan kegagalan](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration) organisasi Anda menentukan apakah permintaan atau file yang terdampak diblokir atau berlanjut tanpa pemeriksaan.

### Circuit breaker

Kegagalan webhook berkelanjutan yang disebabkan oleh server keamanan AI Anda akan memicu circuit breaker yang menghentikan penegakan: Anthropic berhenti menghubungi server Anda, dan penanganan kegagalan berlaku untuk setiap permintaan.

Mulai 3 menit setelah pemicuan, Anthropic memeriksa apakah server Anda telah pulih. Paling banyak sekitar sekali per menit, Anthropic mengirimkan ke server Anda prompt uji sintetis yang sama dengan yang dikirim **Uji koneksi** (`source.application` adalah `config-test`). Prompt tersebut ditandatangani seperti permintaan lainnya dan tidak membawa konten pengguna. Tanggapi seperti biasa. Putusan yang valid, allow atau deny, mereset breaker dan penegakan dilanjutkan; kegagalan webhook membuat breaker tetap terpicu, dan pemeriksaan berlanjut. Jawab prompt tersebut meskipun server Anda hanya menangani file. Pemilik dapat mengaktifkan kembali **Terapkan keputusan** kapan saja. Perubahan konfigurasi oleh Pemilik menghentikan pemeriksaan otomatis; lihat [Circuit breaker di Mengonfigurasi Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#circuit-breaker).

Frame prompt, frame panggilan alat, dan frame file berbagi satu circuit breaker, dan kegagalan pada salah satunya dihitung terhadapnya. Jadi, frame file yang gagal dapat menghentikan semua pemeriksaan, termasuk pemeriksaan pada prompt dan panggilan alat. Prompt uji dari **Uji koneksi** tidak dihitung.

Setiap pemicuan dicatat sebagai aktivitas `inference_hooks_circuit_breaker_tripped` di [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed), satu aktivitas untuk setiap pemicuan. Selama breaker terpicu, tidak ada aktivitas Inference hooks per permintaan yang dicatat, sehingga aktivitas pemicuan adalah satu-satunya catatan feed untuk jendela waktu saat breaker terpicu.

### Latensi

Penegakan menambahkan waktu bolak-balik server keamanan AI Anda ke “latency” (latensi) setiap permintaan yang diatur di organisasi Anda. Dengan **Validate tool calls** aktif, respons yang menghasilkan frame panggilan alat juga menunggu putusannya, termasuk dalam mode bayangan. Dengan pemeriksaan file aktif, setiap unggahan yang diperiksa juga menunggu putusannya, termasuk dalam mode bayangan. Jaga agar putusan tetap cepat, dan lakukan uji beban pada server Anda sebelum meluncurkannya ke organisasi besar.

### Alamat IP sumber

Permintaan ke server keamanan AI Anda berasal dari `160.79.104.0/21` atau `153.61.216.0/21`, yang merupakan bagian dari [rentang IP keluar](https://platform.claude.com/docs/id/api/ip-addresses#outbound-ip-addresses) yang dipublikasikan Anthropic. Masukkan blok-blok tersebut ke allowlist, bukan rentang masuk di halaman yang sama, karena rentang masuk tidak mencakup semua blok ini. Allowlist mempersempit paparan server Anda, tetapi tidak menggantikan verifikasi tanda tangan, karena blok-blok tersebut juga membawa lalu lintas keluar Anthropic di luar Inference hooks.

## Kompatibilitas ke depan

Protokol berkembang tanpa merusak server yang ditulis dengan benar. Server Anda harus mengabaikan:

* Field yang tidak dikenal di mana pun dalam frame. Argumen alat di `input` bukan field protokol, jadi jangan lewati argumen tersebut saat Anda memindai.
* Kunci yang tidak dikenal di `metadata`.
* Nilai `source.application` baru.
* Nilai `source.client` baru. Perlakukan sebagai `null`.
* Nilai `actor.type` baru. `actor` adalah union yang dibedakan berdasarkan `type`, dan `"user"` adalah satu-satunya jenis yang dikirim saat ini; jenis di masa mendatang hanya menjamin bahwa `type` ada.
* Blok konten dengan `type` yang tidak dikenali.
* Objek `sensitivity_labels` atau `content` dengan `type` yang tidak dikenali. Perlakukan yang pertama sebagai `not_checked` dan yang kedua sebagai `not_sent`.
* Label dengan `type` yang tidak dikenali. Hanya `type` yang dijamin ada.
* Nilai `reason` yang tidak Anda kenali. Perlakukan sebagai `null`.
* Pesan dengan `role` selain `user` atau `assistant`, yang mungkin ditambahkan pada revisi berikutnya.

Jangan pernah menolak permintaan karena tipe blok atau field yang tidak dikenali; baca field yang Anda ketahui dan lewati sisanya.

Frame dengan tipe event baru adalah tambahan yang tidak dapat ditangani server Anda dengan sekadar melewati field: permintaan tetap memerlukan putusan. Ketika `type` tingkat atas adalah nilai yang tidak Anda kenali, kembalikan putusan allow alih-alih status error; respons error adalah [kegagalan webhook](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#webhook-failures), dan kegagalan berkelanjutan memicu [circuit breaker](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#circuit-breaker).

Server yang mengizinkan frame yang tidak dikenal akan mengizinkan setiap file hingga Anda menambahkan aturan untuk frame file, jadi perbarui server tersebut sebelum Pemilik mengaktifkan **Check files**.

## Merancang integrasi Anda

Server keamanan AI untuk produksi memerlukan beberapa keputusan desain di luar protokol komunikasi.

**Deduplikasi berdasarkan `webhook-id`.** Header `webhook-id` unik untuk setiap pengiriman dan sama dengan `request_id` pada body, dan percobaan ulang akibat kegagalan koneksi menggunakannya kembali, sehingga header ini berfungsi sebagai kunci idempotensi. Jika Anda mencatat putusan, gunakan header ini sebagai kunci catatan.

**Catat putusan dan gabungkan data penolakan.** Simpan setiap putusan yang Anda kembalikan beserta `reference_id`-nya. Setiap penolakan dicatat sebagai aktivitas kepatuhan `inference_hooks_request_denied` yang membawa `reference_id` yang dikembalikan server Anda. Dengan begitu, Anda dapat menggabungkan data penolakan di [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) dengan catatan yang bersesuaian di sistem Anda sendiri.

**Arsipkan dengan server yang selalu mengizinkan.** Untuk merekam transkrip secara real-time tanpa mengawasinya, kembalikan `{"action": "allow"}` tanpa syarat dan simpan frame setelah merespons. Ini adalah alternatif berbasis push untuk polling [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api). Dengan menjawab sebelum menyimpan, waktu bolak-balik Anda tidak berada di jalur kritis pengguna.

**Tulis `deny_reason` untuk pengguna akhir.** Teks yang Anda kembalikan adalah pesan yang dilihat pengguna saat permintaannya diblokir, dan dipotong pada 500 karakter. Beri tahu pengguna apa yang perlu diubah, misalnya jenis konten yang harus dihapus, alih-alih menampilkan kode pemindai yang hanya dapat dipahami oleh tim Anda.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Mengonfigurasi Inference hooks" href="https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration">
    Aktifkan Inference hooks, hubungkan dan uji endpoint Anda, serta kendalikan penegakan, penanganan kegagalan, dan peluncuran.
  </Card>

  <Card title="Ikhtisar Inference hooks" href="https://platform.claude.com/docs/id/manage-claude/inference-hooks">
    Apa itu Inference hooks, cara kerja putusan secara bolak-balik, dan kapan menggunakannya.
  </Card>
</CardGroup>
