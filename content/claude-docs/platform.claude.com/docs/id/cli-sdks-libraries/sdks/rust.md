---
source: platform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/rust
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 177cd627da3699e5eeed8668a7c7efaf83a5afb526ebbb6b07868d1ad1906a72
---

---
title: Rust SDK
url: https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/rust
description: Instal dan konfigurasikan Anthropic Rust SDK dengan panggilan async, permintaan dan respons bertipe, serta helper streaming
---

Pustaka Anthropic Rust menyediakan akses yang mudah ke Claude API dari aplikasi Rust. Pustaka ini bersifat async, dan setiap permintaan serta respons memiliki tipe.

<Info>
  Rust SDK masih dalam tahap beta. Rilis minor sebelum versi 1.0 dapat menyertakan perubahan yang merusak kompatibilitas (breaking changes).
</Info>

## Instalasi

Tambahkan SDK dan [runtime Tokio](https://tokio.rs) ke proyek Anda:

```bash
cargo add anthropic
cargo add tokio --features macros,rt-multi-thread
```

## Persyaratan

Rust 1.94.1 atau yang lebih baru.

## Penggunaan

```rust
use anthropic::Client;
use anthropic::types::messages::{MessageCreateParams, MessageParam};

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let params = MessageCreateParams::new(
        "claude-opus-5-6",
        [MessageParam::user("Hello, Claude")],
        1024, // max_tokens
    );
    let message = client.messages().create(params).await?;
    println!("{}", message.text());
    Ok(())
}
```

Untuk mengonfigurasi klien di dalam kode, gunakan `ClientBuilder::from_env()`:

```rust
let client = anthropic::ClientBuilder::from_env()
    .api_key("my-anthropic-api-key")
    .build()?;
```

Untuk opsi autentikasi, termasuk “Workload Identity Federation” (federasi identitas beban kerja), lihat [Autentikasi](https://platform.claude.com/docs/id/manage-claude/authentication). Jika kunci API Anda adalah [kunci akun pribadi atau akun layanan](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) yang dibatasi pada tingkat organisasi, atur ID workspace di header permintaan `anthropic-workspace-id`. Untuk opsi per permintaan pada SDK ini, lihat [Memilih workspace](https://platform.claude.com/docs/id/manage-claude/api-keys#select-a-workspace) di halaman kunci API pengembang.

### Parameter permintaan

`new()` menerima parameter yang wajib. Atur parameter opsional dengan metode yang bernama sama:

```rust
use anthropic::types::messages::{EffortLevel, OutputConfig, ThinkingConfigAdaptive};

let question = MessageParam::user("Hello, Claude");
let params = MessageCreateParams::new("claude-opus-5-6", [question], 1024)
    .system("Be brief.")
    .thinking(ThinkingConfigAdaptive::new())
    .output_config(OutputConfig::new().effort(EffortLevel::High));
let message = client.messages().create(params).await?;
```

### Blok konten

`text()` mengembalikan teks dari sebuah balasan. Untuk membaca konten lainnya, lakukan pencocokan (match) pada blok-bloknya:

```rust
use anthropic::types::messages::ContentBlock;

let message = client.messages().create(params).await?;
for block in &message.content {
    match block {
        ContentBlock::Thinking(block) => println!("Thinking: {}", block.thinking),
        ContentBlock::Text(block) => println!("{}", block.text),
        _ => {}
    }
}
```

### Percakapan

Untuk melanjutkan percakapan, tambahkan balasan dan pesan Anda berikutnya ke parameter:

```rust
let reply = client.messages().create(&params).await?;
let params = params
    .add_message(reply)
    .add_message(MessageParam::user("Tell me more."));
let reply = client.messages().create(&params).await?;
```

### Gambar dan dokumen

Buat gambar dan dokumen dari byte, URL, data base64, atau [file yang diunggah](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/rust#file-uploads):

```rust
use anthropic::types::messages::{
    Base64ImageSourceMediaType, ContentBlockParam, DocumentBlockParam, ImageBlockParam,
    MessageParam,
};

let chart = std::fs::read("chart.png")?;
let question = MessageParam::user([
    ImageBlockParam::from_bytes(chart, Base64ImageSourceMediaType::Png).into(),
    ImageBlockParam::from_url("https://example.com/photo.jpg").into(),
    ImageBlockParam::from_base64("iVBORw0KGgo=", Base64ImageSourceMediaType::Png).into(),
    DocumentBlockParam::from_file_id("file_abc123").into(),
    ContentBlockParam::text("How do these compare?"),
]);
```

## Streaming

`create_stream()` mengembalikan event saat event tersebut tiba. Panggil `accumulate()` sebelum `.await` untuk juga membangun pesannya:

```rust
let mut stream = client.messages().create_stream(params).accumulate().await?;
while let Some(event) = stream.try_next().await? {
    if let Some(text) = event.text_delta() {
        print!("{text}");
    }
}
let message = stream.final_message().await?;
println!("\n{} output tokens", message.usage.output_tokens);
```

Untuk membatalkan stream, atau permintaan lain yang belum selesai, lakukan drop pada permintaan tersebut.

Gunakan streaming untuk balasan dengan nilai `max_tokens` yang besar, karena SDK mengembalikan error jika balasan tersebut tidak di-stream. Untuk mendapatkan hanya pesan yang sudah selesai, lewati loop-nya:

```rust
let call = client.messages().create_stream(params.max_tokens(64_000));
let message = call.accumulate().await?.final_message().await?;
```

## Penggunaan alat

Definisikan input alat sebagai tipe Rust alih-alih menulis skema JSON secara manual. [`schemars`](https://docs.rs/schemars) menurunkan skema dari tipe tersebut beserta komentar dokumentasinya, dan `parse_input()` memberikan input setiap pemanggilan alat kepada Anda sebagai tipe tersebut:

```rust
use anthropic::types::messages::{StopReason, Tool, ToolInputSchema};

#[derive(serde::Deserialize, schemars::JsonSchema)]
struct GetWeather {
    /// The city to look up
    city: String,
}

let schema = ToolInputSchema::try_from(schemars::schema_for!(GetWeather).to_value())?;
let tool = Tool::new("get_weather", schema).description("Get the weather in a city");

let question = MessageParam::user("What's the weather in Paris?");
let mut params =
    MessageCreateParams::new("claude-opus-5-6", [question], 1024).add_tool(tool);
let mut reply = client.messages().create(&params).await?;

// Jawab panggilan alat hingga Claude selesai
while reply.stop_reason == Some(StopReason::ToolUse) {
    let results: Vec<_> = reply
        .tool_uses()
        .map(|call| match call.parse_input::<GetWeather>() {
            Ok(input) => call.result(format!("It's sunny in {}", input.city)),
            Err(error) => call.error_result(error.to_string()),
        })
        .collect();
    params = params
        .add_message(reply)
        .add_message(MessageParam::user(results));
    reply = client.messages().create(&params).await?;
}
println!("{}", reply.text());
```

## Output terstruktur

Dengan [fitur Cargo](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/rust#cargo-features) `schemars`, `parse()` membuat Claude membalas dengan JSON yang sesuai dengan tipe Rust Anda, lalu melakukan deserialisasi terhadapnya:

```rust
#[derive(serde::Deserialize, schemars::JsonSchema)]
struct Order {
    product: String,
    /// Unit price in dollars
    price: f64,
}

let question = MessageParam::user("Extract the order: one notebook for $4.50");
let params = MessageCreateParams::new("claude-opus-5-6", [question], 1024);
let reply = client.messages().parse::<Order>(params).await?;

let order = reply.parsed_output?;
println!("{}: ${}", order.product, order.price);
```

Untuk informasi lebih lanjut tentang output terstruktur, lihat [Output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs).

## Menangani error

Panggilan yang gagal mengembalikan `CallError`. Lakukan pencocokan pada `CallError::Api` untuk menangani [error dari API](https://platform.claude.com/docs/id/api/errors), seperti “rate limit” (batas laju):

```rust
use anthropic::{ApiErrorKind, CallError};

match client.messages().create(params).await {
    Ok(message) => println!("{}", message.text()),
    Err(CallError::Api(error)) if error.kind() == ApiErrorKind::RateLimit => {
        eprintln!("Rate limited: {error}");
    }
    Err(error) => return Err(error.into()),
}
```

### Validasi respons

Jika respons tidak cocok dengan tipenya, panggilan mengembalikan error `Decode`. Panggil `unvalidated()` pada error tersebut untuk membaca respons satu field demi satu field:

```rust
use anthropic::CallError;
use anthropic::types::messages::Message;

match client.messages().create(params).await {
    Ok(message) => println!("{}", message.id),
    Err(CallError::Decode(error)) => {
        eprintln!("{error}");
        if let Some(message) = error.unvalidated::<Message>() {
            println!("{}", message.id()?);
        }
    }
    Err(error) => return Err(error.into()),
}
```

## Percobaan ulang

Secara default, SDK mencoba ulang error tertentu hingga dua kali (total tiga percobaan). SDK mencoba ulang error koneksi, timeout, 408 Request Timeout, 409 Conflict, 429 Too Many Requests, dan error server 5xx.

Jika respons memiliki header `x-should-retry` (`true` atau `false`), SDK mengikuti header tersebut alih-alih status. Di antara percobaan, SDK menunggu selama yang ditentukan oleh header `retry-after`, atau menggunakan “exponential backoff” (penundaan eksponensial) yang singkat.

Untuk menghindari sumber daya duplikat, SDK mencoba ulang beberapa metode create, seperti `client.messages().batches().create()`, hanya setelah 429 atau jika tidak dapat terhubung.

Gunakan `max_retries()` untuk mengonfigurasi atau menonaktifkan percobaan ulang:

```rust
use anthropic::ClientBuilder;

// Konfigurasikan nilai default untuk semua permintaan:
let client = ClientBuilder::from_env().max_retries(0).build()?;
// Atau, konfigurasikan per permintaan:
let message = client.messages().create(params).max_retries(5).await?;
```

## Timeout

Secara default, permintaan akan timeout setelah 10 menit. Gunakan `timeout()` untuk mengubahnya pada klien atau pada satu permintaan:

```rust
use anthropic::ClientBuilder;
use std::time::Duration;

// Konfigurasikan nilai default untuk semua permintaan:
let client = ClientBuilder::from_env()
    .timeout(Duration::from_secs(60))
    .build()?;
// Atau, konfigurasikan per permintaan:
let message = client
    .messages()
    .create(params)
    .timeout(Duration::from_secs(20))
    .await?;
```

## Paginasi

Metode list mengembalikan satu halaman dalam satu waktu. Gunakan `auto_pager()` untuk membaca setiap item, dan SDK akan mengambil halaman berikutnya sesuai kebutuhan:

```rust
use anthropic::types::models::ModelListParams;

let mut models = client.models().list(ModelListParams::new()).auto_pager();
while let Some(model) = models.try_next().await? {
    println!("{}", model.id);
}
```

## Unggah file

Unggah file dari disk atau dari memori, lalu gunakan ID-nya dalam pesan:

```rust
use anthropic::Upload;
use anthropic::types::messages::DocumentBlockParam;

// Dari disk:
let upload = Upload::from_path("report.pdf")
    .await?
    .content_type("application/pdf");
// Atau, dari memori:
let upload = Upload::from_bytes("Crabs walk sideways.", "notes.txt").content_type("text/plain");

let file = client.files().upload(upload).await?;
let document = DocumentBlockParam::from_file_id(&file.id);
```

## Header respons

Tambahkan `with_response()` ke sebuah panggilan untuk mendapatkan status, header, dan body:

```rust
let response = client.messages().create(params).with_response().await?;
println!("{} {:?}", response.status(), response.headers());
println!("{}", response.into_body().text());
```

## Middleware

Middleware menjalankan kode Anda di sekitar setiap permintaan, misalnya untuk mencatatnya ke log. Untuk informasi lebih lanjut, lihat [Middleware SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/middleware).

```rust
use anthropic::{ClientBuilder, middleware};

let log = middleware::from_fn(|request, next| async move {
    let response = next.run(request).await?;
    println!("{}", response.status());
    Ok(response)
});
let client = ClientBuilder::from_env().middleware(log).build()?;
```

## Logging

SDK mencatat log melalui [crate `tracing`](https://docs.rs/tracing). Untuk melihat setiap permintaan dan respons, tambahkan subscriber, seperti `tracing_subscriber::fmt::init()`, dan jalankan program Anda dengan `RUST_LOG=anthropic=debug`.

## Tracing OpenTelemetry

Dengan [fitur Cargo](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/rust#cargo-features) `opentelemetry-0_33`, SDK memancarkan span untuk setiap permintaan ke tracer provider OpenTelemetry yang didaftarkan oleh aplikasi Anda. [Referensi docs.rs](https://docs.rs/anthropic) untuk `telemetry` menunjukkan cara penyiapannya.

## Pengujian

Dengan [fitur Cargo](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/rust#cargo-features) `test-util`, Anda dapat menguji kode Anda terhadap klien tiruan (mock client). Antrekan respons pada mock, dan periksa permintaan yang direkamnya:

```rust
use anthropic::transport::mock::MockHttpClient;
use anthropic::types::messages::Message;

let api = MockHttpClient::new();
api.push_message(Message::mock("Hi!"));

let message = api.client().messages().create(params).await?;
assert_eq!(message.text(), "Hi!");
assert_eq!(api.last_request().json()["max_tokens"], 1024);
```

## Fitur beta

Untuk menggunakan fitur API beta, panggil `client.beta()` dengan tipe-tipe di `anthropic::types::beta`, dan sebutkan nama beta tersebut dengan `add_beta()`:

```rust
use anthropic::types::beta::AnthropicBeta;
use anthropic::types::beta::messages::{BetaMessageParam, MessageCreateParams};

let question = BetaMessageParam::user("Hello, Claude");
let params = MessageCreateParams::new("claude-opus-5-6", [question], 1024)
    .add_beta(AnthropicBeta::ContextManagement2025_06_27);
let message = client.beta().messages().create(params).await?;
```

## Kompatibilitas ke depan

Anda dapat menggunakan fitur API yang belum memiliki tipe di SDK. Kirim parameter dengan `extra_field()`. Untuk membaca field respons, ubah respons menjadi JSON dengan crate `serde_json` (`cargo add serde_json`):

```rust
let message = client
    .messages()
    .create(params.extra_field("new_parameter", true))
    .await?;
let fields = serde_json::to_value(&message)?;
println!("{}", fields["new_field"]); // null if the response has no such field
```

Untuk memanggil endpoint yang belum memiliki metode di SDK, gunakan `get()`, `post()`, dan metode HTTP lainnya dari klien:

```rust
let body = serde_json::json!({"name": "my-widget"});
let widget: serde_json::Value = client.post("/v1/widgets").json_body(&body).await?;
```

## Integrasi platform

SDK memiliki klien untuk setiap platform cloud. Aktifkan [fitur Cargo](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/rust#cargo-features) platform tersebut, lalu impor modulnya dari `anthropic::platforms`:

| Platform | Fitur | Modul |
| ----- | ----- | ----- |
| [Amazon Bedrock (`bedrock-mantle`)](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock) | `bedrock` | `bedrock_mantle` |
| [Amazon Bedrock (`bedrock-runtime`)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy) | `bedrock` | `bedrock` |
| [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws) | `aws` | `aws` |
| [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed) | `vertex` | `vertex` |
| [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed) | `google-cloud` | `google_cloud` |
| [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry) | `foundry` | `foundry` |

Sebagai contoh, dengan fitur `vertex`:

```rust
use anthropic::platforms::vertex;

let client = vertex::ClientBuilder::from_env()
    .region("global")
    .project("my-project")
    .build()?;
```

## Fitur Cargo

Untuk mengaktifkan sebuah fitur, jalankan `cargo add anthropic --features <feature>`.

| Fitur | Yang ditambahkan |
| ----- | ----- |
| `admin` | [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api) |
| `schemars` | Skema JSON yang diturunkan dari tipe Anda, untuk [output terstruktur](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/rust#structured-outputs) |
| `bedrock`, `aws`, `vertex`, `google-cloud`, `foundry` | Klien untuk [platform cloud](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/rust#platform-integrations) |
| `opentelemetry-0_33` | [Span OpenTelemetry](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/rust#open-telemetry-tracing) |
| `test-util` | [Klien tiruan](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/rust#testing) untuk pengujian Anda |
| `native-tls` | Pustaka TLS sistem sebagai pengganti rustls |

[Referensi docs.rs](https://docs.rs/anthropic) mencantumkan fitur lainnya.

## Semantic versioning

SDK mengikuti [SemVer sebagaimana didefinisikan oleh Cargo](https://doc.rust-lang.org/cargo/reference/semver.html).

Setiap permintaan ke Claude API menggunakan sebuah versi API. Versi SDK ini mengirimkan `2026-10-21`.

Untuk mengajukan pertanyaan, melaporkan bug, atau memberikan saran, [buka issue di GitHub](https://github.com/anthropics/anthropic-sdk-rust/issues).

## Sumber daya tambahan

* [Repositori GitHub](https://github.com/anthropics/anthropic-sdk-rust)
* [Referensi di docs.rs](https://docs.rs/anthropic)
* [Ikhtisar API](https://platform.claude.com/docs/id/api/overview)
* [Streaming pesan](https://platform.claude.com/docs/id/build-with-claude/streaming)
