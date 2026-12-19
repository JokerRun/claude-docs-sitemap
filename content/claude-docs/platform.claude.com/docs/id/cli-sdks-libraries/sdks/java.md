---
source: platform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java
fetched_at: 2026-12-19T02:10:55.234426Z
sha256: 2e45dc7200532c967a3594c646d5bcfb9aa9dcbc79de772d152682d625ae4317
---

---
title: Java SDK
url: https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java
description: Instal dan konfigurasikan Anthropic Java SDK dengan pola builder dan dukungan async
---

Anthropic Java SDK menyediakan akses yang mudah ke Claude API dari aplikasi yang ditulis dalam Java. SDK ini menggunakan pola builder untuk membuat permintaan dan mendukung operasi sinkron maupun asinkron.

<Info>
  Halaman ini membahas hal-hal yang khusus untuk Java SDK. Untuk menggunakan fitur Claude, seperti alat dan output terstruktur, lihat panduan di [Ikhtisar fitur](https://platform.claude.com/docs/id/build-with-claude/overview). Untuk setiap metode dan parameter API, lihat [Referensi API Java](https://platform.claude.com/docs/id/api/java).
</Info>

## Instalasi

<Tabs>
  <Tab title="Gradle">
    ```kotlin
    implementation("com.anthropic:anthropic-java:3.25.0")
    ```
  </Tab>

  <Tab title="Maven">
    ```xml
    <dependency>
        <groupId>com.anthropic</groupId>
        <artifactId>anthropic-java</artifactId>
        <version>3.25.0</version>
    </dependency>
    ```
  </Tab>
</Tabs>

### Add-on

Integrasi platform cloud dan helper MCP sisi klien tersedia sebagai artefak add-on terpisah. Instal add-on bersama `anthropic-java`, yang menyediakan `AnthropicOkHttpClient`. Gunakan versi yang sama untuk keduanya. Contoh ini menambahkan helper MCP sisi klien:

<Tabs>
  <Tab title="Gradle">
    ```kotlin
    implementation("com.anthropic:anthropic-java:3.25.0")
    implementation("com.anthropic:anthropic-java-mcp:3.25.0")
    ```
  </Tab>

  <Tab title="Maven">
    ```xml
    <dependency>
        <groupId>com.anthropic</groupId>
        <artifactId>anthropic-java</artifactId>
        <version>3.25.0</version>
    </dependency>
    <dependency>
        <groupId>com.anthropic</groupId>
        <artifactId>anthropic-java-mcp</artifactId>
        <version>3.25.0</version>
    </dependency>
    ```
  </Tab>
</Tabs>

Untuk add-on lain, ganti `anthropic-java-mcp` dengan nama artefaknya. [Integrasi platform](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java#platform-integrations) mencantumkan artefak untuk setiap platform cloud. [Helper MCP sisi klien](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector#client-side-mcp-helpers) membahas `anthropic-java-mcp` dan versi Java yang diperlukannya.

## Persyaratan

Library ini memerlukan Java 8 atau yang lebih baru.

<Note>
  SDK ini mendukung Java 8 dan yang lebih baru. Contoh kode dalam dokumentasi ini ditulis sebagai [file sumber ringkas JDK 25](https://openjdk.org/jeps/512), menggunakan titik masuk `void main()` polos dan `IO.println()` untuk output. Panggilan API itu sendiri identik di setiap JDK yang didukung; untuk mengompilasi contoh pada versi yang lebih lama, ganti `IO.println(...)` dengan `System.out.println(...)` dan tempatkan isinya di dalam `public static void main(String[] args)` di dalam sebuah kelas.
</Note>

## Mulai cepat

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import com.anthropic.models.messages.Message;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.Model;

// Mengonfigurasi menggunakan properti sistem `anthropic.apiKey`, `anthropic.authToken`, dan `anthropic.baseUrl`
// Atau mengonfigurasi menggunakan variabel lingkungan `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, dan `ANTHROPIC_BASE_URL`
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

MessageCreateParams params = MessageCreateParams.builder()
    .maxTokens(1024L)
    .addUserMessage("Hello, Claude")
    .model(Model.CLAUDE_OPUS_5_5)
    .build();

Message message = client.messages().create(params);

message.content().forEach(contentBlock ->
    contentBlock.text().ifPresent(textBlock -> IO.println(textBlock.text())));
```

## Konfigurasi klien

### Penyiapan kunci API

Konfigurasikan klien menggunakan properti sistem atau variabel lingkungan:

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;

// Mengonfigurasi menggunakan properti sistem `anthropic.apiKey`, `anthropic.authToken`, dan `anthropic.baseUrl`
// Atau mengonfigurasi menggunakan variabel lingkungan `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, dan `ANTHROPIC_BASE_URL`
AnthropicClient client = AnthropicOkHttpClient.fromEnv();
```

Atau konfigurasikan secara manual:

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;

AnthropicClient client = AnthropicOkHttpClient.builder()
    .apiKey("my-anthropic-api-key")
    .build();
```

Atau gunakan kombinasi kedua pendekatan:

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;

AnthropicClient client = AnthropicOkHttpClient.builder()
    // Mengonfigurasi menggunakan properti sistem atau variabel lingkungan
    .fromEnv()
    .apiKey("my-anthropic-api-key")
    .build();
```

Untuk opsi autentikasi, termasuk “Workload Identity Federation” (federasi identitas beban kerja), lihat [Autentikasi](https://platform.claude.com/docs/id/manage-claude/authentication). Jika kunci API Anda adalah [kunci akun pribadi atau akun layanan](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) yang dibatasi pada tingkat organisasi, atur ID workspace di header permintaan `anthropic-workspace-id`. Untuk opsi per permintaan pada SDK ini, lihat [Memilih workspace](https://platform.claude.com/docs/id/manage-claude/api-keys#select-a-workspace) di halaman kunci API pengembang.

### Opsi konfigurasi

Opsi dalam tabel ini menetapkan kredensial dan base URL. Bagian lain membahas opsi lainnya, seperti [timeout permintaan](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java#timeouts) dan [pengaturan percobaan ulang](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java#retries).

| Metode builder | Properti sistem | Variabel lingkungan | Nilai default |
| ----- | ----- | ----- | ----- |
| `apiKey()` | `anthropic.apiKey` | `ANTHROPIC_API_KEY` | Tidak ada |
| `authToken()` | `anthropic.authToken` | `ANTHROPIC_AUTH_TOKEN` | Tidak ada |
| `baseUrl()` | `anthropic.baseUrl` | `ANTHROPIC_BASE_URL` | `"https://api.anthropic.com"` |

Setiap properti sistem lebih diutamakan daripada variabel lingkungan pada baris yang sama. Jika Anda menetapkan kredensial di luar kode Anda, gunakan variabel lingkungannya alih-alih flag `-D`. Pengguna lain di komputer yang sama mungkin dapat membaca baris perintah tersebut.

Untuk memanggil API, klien memerlukan kredensial. Tanpa kredensial, API mengembalikan error 401. `fromEnv()` dapat menemukan kredensial dari [masuk melalui CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication) atau [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation), sehingga Anda tidak perlu menetapkannya dengan opsi-opsi ini.

Untuk meneruskan kredensial sendiri, berikan token akses ke `authToken()`, seperti token yang diterbitkan oleh federasi, atau berikan [kunci API pengembang](https://platform.claude.com/docs/id/manage-claude/api-keys) ke `apiKey()`. Untuk mengetahui sumber mana yang diutamakan, lihat [prioritas kredensial](https://platform.claude.com/docs/id/manage-claude/wif-reference#credential-precedence) SDK.

<Tip>
  Jangan membuat lebih dari satu klien dalam aplikasi yang sama. Setiap klien memiliki connection pool dan thread pool, yang lebih efisien jika dibagikan antar permintaan.
</Tip>

### Memodifikasi konfigurasi

Untuk sementara menggunakan konfigurasi klien yang dimodifikasi sambil tetap menggunakan kembali connection pool dan thread pool yang sama, panggil `withOptions()` pada klien atau layanan apa pun:

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;

AnthropicClient client = AnthropicOkHttpClient.fromEnv();

AnthropicClient clientWithOptions = client.withOptions(optionsBuilder -> {
    optionsBuilder.baseUrl("https://example.com");
    optionsBuilder.maxRetries(42);
});
```

Metode `withOptions()` tidak memengaruhi klien atau layanan aslinya.

## Penggunaan async

Klien default bersifat sinkron. Untuk beralih ke eksekusi asinkron, panggil metode `async()`:

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import com.anthropic.models.messages.Message;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.Model;
import java.util.concurrent.CompletableFuture;

AnthropicClient client = AnthropicOkHttpClient.fromEnv();

MessageCreateParams params = MessageCreateParams.builder()
    .maxTokens(1024L)
    .addUserMessage("Hello, Claude")
    .model(Model.CLAUDE_OPUS_5_5)
    .build();

CompletableFuture<Message> message = client.async().messages().create(params);
```

Atau buat klien asinkron sejak awal:

```java
import com.anthropic.client.AnthropicClientAsync;
import com.anthropic.client.okhttp.AnthropicOkHttpClientAsync;
import com.anthropic.models.messages.Message;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.Model;
import java.util.concurrent.CompletableFuture;

AnthropicClientAsync client = AnthropicOkHttpClientAsync.fromEnv();

MessageCreateParams params = MessageCreateParams.builder()
    .maxTokens(1024L)
    .addUserMessage("Hello, Claude")
    .model(Model.CLAUDE_OPUS_5_5)
    .build();

CompletableFuture<Message> message = client.messages().create(params);
```

Klien asinkron mendukung opsi yang sama dengan klien sinkron, kecuali sebagian besar metode mengembalikan `CompletableFuture`.

Pada Java 9 atau yang lebih baru, membatalkan future dari suatu panggilan juga akan menghentikan permintaan HTTP-nya dan menghentikan percobaan ulang apa pun.

### Memilih tempat callback async dijalankan

Setiap klien memiliki “completion executor” (eksekutor penyelesaian), yang memulai permintaan async dan memproses responsnya. Saat suatu panggilan selesai, executor tersebut juga menjalankan callback yang Anda rangkaikan ke future-nya dengan metode seperti `thenApply`. Callback yang Anda tambahkan setelah future selesai akan berjalan pada thread yang menambahkannya. Metode dengan akhiran `Async`, seperti `thenApplyAsync`, tidak menggunakan completion executor. Handler untuk [stream async](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java#asynchronous-streaming) berjalan pada `streamHandlerExecutor` sebagai gantinya.

Secara default, completion executor memiliki hingga 64 thread. Saat ke-64 thread tersebut sibuk, misalnya dengan callback yang memblokir, pekerjaan dijalankan pada thread yang mengirimkannya. Hal ini dapat memblokir thread yang melakukan panggilan atau salah satu thread milik klien HTTP.

Jika callback Anda memblokir, misalnya untuk melakukan query ke database, teruskan executor Anda sendiri dengan metode `completionExecutor`, yang tersedia di [versi terbaru Java SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java#installation):

```java
import com.anthropic.client.AnthropicClientAsync;
import com.anthropic.client.okhttp.AnthropicOkHttpClientAsync;
import java.util.concurrent.Executors;

AnthropicClientAsync client = AnthropicOkHttpClientAsync.builder()
    .fromEnv()
    .completionExecutor(Executors.newVirtualThreadPerTaskExecutor())
    .build();
```

Virtual thread memerlukan Java 21 atau yang lebih baru. Pada versi yang lebih lama, gunakan `Executors.newCachedThreadPool()`.

Jangan meneruskan executor terbatas yang sama ke `completionExecutor` dan `streamHandlerExecutor`. Setiap stream async menahan satu thread `streamHandlerExecutor` hingga stream tersebut berakhir, sehingga beberapa stream dapat mengambil semua thread dan menunda semua panggilan async lainnya.

Jika executor Anda adalah `ExecutorService`, menutup klien akan mematikannya. Jangan bagikan executor tersebut dengan klien lain atau dengan bagian lain dari aplikasi Anda.

Tunggu hingga panggilan async selesai sebelum Anda menutup klien. Jika tidak, panggilan dapat gagal dengan `RejectedExecutionException`.

## Streaming

SDK mendefinisikan metode yang mengembalikan stream “chunk” respons, di mana setiap chunk dapat diproses secara individual segera setelah tiba alih-alih menunggu respons lengkap.

### Streaming sinkron

Metode streaming ini mengembalikan `StreamResponse` untuk klien sinkron:

```java
import com.anthropic.core.http.StreamResponse;
import com.anthropic.models.messages.RawMessageStreamEvent;

try (StreamResponse<RawMessageStreamEvent> streamResponse = client.messages().createStreaming(params)) {
    streamResponse.stream().forEach(chunk -> {
        IO.println(chunk);
    });
    IO.println("No more chunks!");
}
```

### Streaming asinkron

Untuk klien asinkron, metode ini mengembalikan `AsyncStreamResponse`:

```java
import com.anthropic.core.http.AsyncStreamResponse;
import com.anthropic.models.messages.RawMessageStreamEvent;
import java.util.Optional;

client.async().messages().createStreaming(params).subscribe(chunk -> {
    IO.println(chunk);
});

// Jika Anda perlu menangani error atau penyelesaian stream
client.async().messages().createStreaming(params).subscribe(new AsyncStreamResponse.Handler<>() {
    @Override
    public void onNext(RawMessageStreamEvent chunk) {
        IO.println(chunk);
    }

    @Override
    public void onComplete(Optional<Throwable> error) {
        if (error.isPresent()) {
            IO.println("Something went wrong!");
            throw new RuntimeException(error.get());
        } else {
            IO.println("No more chunks!");
        }
    }
});

// Atau gunakan futures
client.async().messages().createStreaming(params)
    .subscribe(chunk -> {
        IO.println(chunk);
    })
    .onCompleteFuture()
    .whenComplete((unused, error) -> {
        if (error != null) {
            IO.println("Something went wrong!");
            throw new RuntimeException(error);
        } else {
            IO.println("No more chunks!");
        }
    });
```

Streaming async menggunakan `Executor` thread pool ter-cache khusus per klien untuk melakukan streaming tanpa memblokir thread saat ini. Untuk menggunakan `Executor` yang berbeda:

```java
import java.util.concurrent.Executor;
import java.util.concurrent.Executors;

Executor executor = Executors.newFixedThreadPool(4);
client.async().messages().createStreaming(params).subscribe(
    chunk -> IO.println(chunk), executor
);
```

Atau konfigurasikan klien secara global menggunakan metode `streamHandlerExecutor`:

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import java.util.concurrent.Executors;

AnthropicClient client = AnthropicOkHttpClient.builder()
    .fromEnv()
    .streamHandlerExecutor(Executors.newFixedThreadPool(4))
    .build();
```

### Streaming dengan akumulator pesan

`MessageAccumulator` dapat merekam stream event dalam respons saat event tersebut diproses dan mengakumulasi objek `Message` yang serupa dengan yang akan dikembalikan oleh API non-streaming.

Untuk respons sinkron, tambahkan panggilan `Stream.peek()` ke pipeline stream untuk mengakumulasi setiap event:

```java
import com.anthropic.core.http.StreamResponse;
import com.anthropic.helpers.MessageAccumulator;
import com.anthropic.models.messages.Message;
import com.anthropic.models.messages.RawMessageStreamEvent;

MessageAccumulator messageAccumulator = MessageAccumulator.create();

try (StreamResponse<RawMessageStreamEvent> streamResponse =
         client.messages().createStreaming(createParams)) {
    streamResponse.stream()
        .peek(messageAccumulator::accumulate)
        .flatMap(event -> event.contentBlockDelta().stream())
        .flatMap(deltaEvent -> deltaEvent.delta().text().stream())
        .forEach(textDelta -> IO.print(textDelta.text()));
}

Message message = messageAccumulator.message();
```

Untuk respons asinkron, tambahkan `MessageAccumulator` ke panggilan `subscribe()`:

```java
import com.anthropic.helpers.MessageAccumulator;
import com.anthropic.models.messages.Message;

MessageAccumulator messageAccumulator = MessageAccumulator.create();

client.async().messages()
    .createStreaming(createParams)
    .subscribe(event -> messageAccumulator.accumulate(event).contentBlockDelta().stream()
        .flatMap(deltaEvent -> deltaEvent.delta().text().stream())
        .forEach(textDelta -> IO.print(textDelta.text())))
    .onCompleteFuture()
    .join();

Message message = messageAccumulator.message();
```

`BetaMessageAccumulator` juga tersedia untuk mengakumulasi objek `BetaMessage`. Cara penggunaannya sama dengan `MessageAccumulator`.

## Output terstruktur

Untuk contoh pertama, lihat [Output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs). Untuk opsi lainnya, lihat [Helper SDK Java](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/sdk-helpers#java).

## Penggunaan alat

[“Tool use” (penggunaan alat) dengan Claude](https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview) memungkinkan Anda mengintegrasikan alat dan fungsi eksternal langsung ke dalam respons model AI. Alih-alih menghasilkan teks biasa, model dapat mengeluarkan instruksi (beserta parameter) untuk memanggil alat atau fungsi bila sesuai. Anda mendefinisikan skema JSON untuk alat, dan model menggunakan skema tersebut untuk menentukan kapan dan bagaimana menggunakan alat-alat ini.

Fitur penggunaan alat mendukung mode ketat yang menjamin bahwa output JSON dari model AI sesuai dengan skema JSON yang Anda berikan dalam parameter input.

SDK dapat menurunkan alat dan parameternya secara otomatis dari struktur kelas Java apa pun: nama kelas (dikonversi ke snake case) menjadi nama alat, dan field kelas mendefinisikan parameter alat.

<Note>
  Deklarasikan kelas alat Anda sebagai kelas tingkat atas atau kelas bersarang `static`. Persyaratan ini berasal dari library Jackson Databind (`com.fasterxml.jackson.databind`), yang digunakan SDK untuk melakukan deserialisasi input alat ke dalam instance kelas Anda dan tidak dapat membuat instance dari inner class non-static.
</Note>

### Mendefinisikan alat dengan anotasi

```java
import com.fasterxml.jackson.annotation.JsonClassDescription;
import com.fasterxml.jackson.annotation.JsonPropertyDescription;

enum Unit {
    CELSIUS,
    FAHRENHEIT;

    public String toString() {
        return switch (this) {
            case CELSIUS -> "C";
            case FAHRENHEIT -> "F";
        };
    }

    public double fromKelvin(double temperatureK) {
        return switch (this) {
            case CELSIUS -> temperatureK - 273.15;
            case FAHRENHEIT -> (temperatureK - 273.15) * 1.8 + 32.0;
        };
    }
}

@JsonClassDescription("Get the weather in a given location")
static class GetWeather {

    @JsonPropertyDescription("The city and state, e.g. San Francisco, CA")
    public String location;

    @JsonPropertyDescription("The unit of temperature")
    public Unit unit;

    public Weather execute() {
        double temperatureK = switch (location) {
            case "San Francisco, CA" -> 300.0;
            case "New York, NY" -> 310.0;
            case "Dallas, TX" -> 305.0;
            default -> 295;
        };
        return new Weather(String.format("%.0f%s", unit.fromKelvin(temperatureK), unit));
    }
}

static class Weather {

    public String temperature;

    public Weather(String temperature) {
        this.temperature = temperature;
    }
}
```

### Memanggil alat

Setelah Anda mendefinisikan kelas alat, tambahkan ke parameter pesan menggunakan `MessageCreateParams.Builder.addTool(Class<T>)` lalu panggil jika diminta dalam respons model AI. `BetaToolUseBlock.input(Class<T>)` dapat digunakan untuk mengurai parameter alat dalam bentuk JSON menjadi instance kelas pendefinisi alat Anda.

Setelah memanggil alat, gunakan `BetaToolResultBlockParam.Builder.contentAsJson(Object)` untuk mengirimkan hasil alat kembali ke model AI:

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import com.anthropic.models.beta.messages.*;
import com.anthropic.models.messages.Model;
import java.util.List;

AnthropicClient client = AnthropicOkHttpClient.fromEnv();

MessageCreateParams.Builder createParamsBuilder = MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_5_5)
    .maxTokens(2048)
    .addTool(GetWeather.class)
    .addUserMessage("What's the temperature in New York?");

BetaMessage response = client.beta().messages().create(createParamsBuilder.build());

// Claude dapat meminta alat tambahan setelah menerima hasil alat, jadi teruskan perulangan.
while (response.stopReason().map(BetaStopReason.TOOL_USE::equals).orElse(false)) {
    List<BetaContentBlockParam> toolResults = response.content().stream()
        .flatMap(contentBlock -> contentBlock.toolUse().stream())
        .map(toolUseBlock -> BetaContentBlockParam.ofToolResult(BetaToolResultBlockParam.builder()
            .toolUseId(toolUseBlock.id())
            .contentAsJson(callTool(toolUseBlock))
            .build()))
        .toList();

    createParamsBuilder
        // Tambahkan respons Claude tanpa diubah, termasuk blok thinking apa pun.
        .addMessage(response)
        // Tambahkan satu pesan pengguna dengan satu tool_result per blok tool_use.
        .addUserMessageOfContentBlockParams(toolResults);

    response = client.beta().messages().create(createParamsBuilder.build());
}

response.content().stream()
    .flatMap(contentBlock -> contentBlock.text().stream())
    .forEach(textBlock -> IO.println(textBlock.text()));

private static Object callTool(BetaToolUseBlock toolUseBlock) {
    if (!"get_weather".equals(toolUseBlock.name())) {
        throw new IllegalArgumentException("Unknown tool: " + toolUseBlock.name());
    }

    GetWeather tool = toolUseBlock.input(GetWeather.class);
    return tool != null ? tool.execute() : new Weather("unknown");
}
```

Jika Anda tidak memerlukan kontrol kustom atas eksekusi alat, gunakan “tool runner” (penjalan alat) dari SDK, yang menjalankan alat Anda dan mengirimkan hasilnya untuk Anda. Lihat [Tool runner (SDK)](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner).

### Konversi nama alat

Nama setiap alat berasal dari nama sederhana kelas alat Anda. Panggilan alat dari Claude membawa nama ini, dan `toolUseBlock.name()` mengembalikannya. SDK mengonversi camel case ke snake case, sehingga `GetWeather` menjadi `get_weather`. Setiap huruf menjadi huruf kecil. Karakter di sekitar setiap huruf kapital menentukan apakah garis bawah ditambahkan sebelum huruf tersebut:

* Setelah huruf kecil, SDK menambahkan satu: `ParseJSON` menjadi `parse_json`.
* Setelah huruf kapital dan sebelum huruf kecil, SDK menambahkan satu: `MyJSONParser` menjadi `my_json_parser`.
* Dalam semua kasus lainnya, seperti setelah digit, SDK tidak menambahkan apa pun: `S3Upload` menjadi `s3upload`.

Untuk menggunakan nama yang berbeda, beri anotasi pada kelas dengan `@JsonTypeName`. SDK menggunakan nilai tersebut persis seperti yang ditulis.

### Validasi skema JSON alat secara lokal

Builder dari kelas beta `MessageCreateParams` memiliki metode `addTool()` yang menerima kelas alat. Secara default, metode ini memeriksa skema JSON yang diturunkan SDK dari kelas tersebut. Metode ini melempar `IllegalArgumentException` untuk apa pun yang tidak diizinkan oleh pemeriksaan, seperti `minimum` atau field `Map`. Pemeriksaan ini mendekati [subset JSON Schema yang didukung](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#json-schema-limitations) oleh API, tetapi tidak sama. Misalnya, pemeriksaan ini menolak `pattern` dan `default`. Untuk menyerahkan pemeriksaan kepada API untuk satu alat, teruskan juga `JsonSchemaLocalValidation.NO`:

```java
import com.anthropic.core.JsonSchemaLocalValidation;
import com.anthropic.models.beta.messages.MessageCreateParams;
import com.anthropic.models.messages.Model;

MessageCreateParams.Builder createParamsBuilder = MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_5_5)
    .maxTokens(2048)
    .addTool(GetWeather.class, JsonSchemaLocalValidation.NO)
    .addUserMessage("What's the temperature in New York?");
```

### Menganotasi kelas alat

Anda dapat menggunakan anotasi untuk menambahkan informasi lebih lanjut tentang alat ke skema JSON:

* `@JsonClassDescription` - Menambahkan deskripsi ke kelas alat yang merinci kapan dan bagaimana menggunakan alat tersebut.
* `@JsonTypeName` - Menetapkan nama alat menjadi sesuatu selain nama sederhana kelas yang dikonversi ke snake case.
* `@JsonPropertyDescription` - Menambahkan deskripsi terperinci ke parameter alat.
* `@JsonIgnore` - Mengecualikan field atau metode getter `public` dari skema JSON yang dihasilkan untuk parameter alat.
* `@JsonProperty` - Menyertakan field atau metode getter non-`public` dalam skema JSON yang dihasilkan untuk parameter alat.

## Batch pesan

SDK menyediakan dukungan untuk [Pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing) di bawah namespace `client.messages().batches()`. Lihat [Paginasi](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java#pagination) untuk cara menampilkan daftar dan melakukan paginasi melalui batch.

## Unggahan file

SDK mendefinisikan metode yang menerima file melalui kelas `MultipartField`:

```java
import com.anthropic.core.MultipartField;
import com.anthropic.models.files.FileMetadata;
import com.anthropic.models.files.FileUploadParams;
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Paths;

FileUploadParams params = FileUploadParams.builder()
    .file(
        MultipartField.<InputStream>builder()
            .value(Files.newInputStream(Paths.get("/path/to/file.pdf")))
            .contentType("application/pdf")
            .build()
    )
    .build();

FileMetadata fileMetadata = client.files().upload(params);
```

Atau dari `InputStream`:

```java
import com.anthropic.core.MultipartField;
import com.anthropic.models.files.FileMetadata;
import com.anthropic.models.files.FileUploadParams;
import java.io.InputStream;
import java.net.URI;

FileUploadParams params = FileUploadParams.builder()
    .file(
        MultipartField.<InputStream>builder()
            .value(URI.create("https://example.com/path/to/file").toURL().openStream())
            .filename("document.pdf")
            .contentType("application/pdf")
            .build()
    )
    .build();

FileMetadata fileMetadata = client.files().upload(params);
```

Atau dari byte di memori:

```java
import com.anthropic.core.MultipartField;
import com.anthropic.models.files.FileMetadata;
import com.anthropic.models.files.FileUploadParams;
import java.io.ByteArrayInputStream;
import java.io.InputStream;

FileUploadParams params = FileUploadParams.builder()
    .file(
        MultipartField.<InputStream>builder()
            .value(new ByteArrayInputStream("content".getBytes()))
            .filename("document.txt")
            .contentType("text/plain")
            .build()
    )
    .build();

FileMetadata fileMetadata = client.files().upload(params);
```

### Respons biner

SDK mendefinisikan metode yang mengembalikan respons biner untuk respons API yang tidak selalu diurai sebagai JSON:

```java
import com.anthropic.core.http.HttpResponse;

HttpResponse response = client.files().download("file_abc123");
```

Untuk menyimpan konten respons ke file:

```java
import com.anthropic.core.http.HttpResponse;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.nio.file.StandardCopyOption;

try (HttpResponse response = client.files().download(params)) {
    Files.copy(
        response.body(),
        Paths.get(path),
        StandardCopyOption.REPLACE_EXISTING
    );
} catch (Exception e) {
    IO.println("Something went wrong!");
    throw new RuntimeException(e);
}
```

Atau transfer konten respons ke `OutputStream` apa pun:

```java
import com.anthropic.core.http.HttpResponse;
import java.nio.file.Files;
import java.nio.file.Paths;

try (HttpResponse response = client.files().download(params)) {
    response.body().transferTo(Files.newOutputStream(Paths.get(path)));
} catch (Exception e) {
    IO.println("Something went wrong!");
    throw new RuntimeException(e);
}
```

## Penanganan error

SDK melempar subclass dari `AnthropicException` saat permintaan gagal. Penyebabnya antara lain kegagalan koneksi dan respons error dari API. Exception ini bersifat unchecked. [Tipe error SDK](https://platform.claude.com/docs/id/api/errors#sdk-error-types) mencantumkan kasus-kasusnya (termasuk error dalam stream), dan [Menangani error](https://platform.claude.com/docs/id/api/handle-errors) menunjukkan cara menangkap exception ini.

Setiap exception untuk respons error merupakan turunan dari `AnthropicServiceException`. Untuk membaca header respons, tangkap kelas tersebut lalu panggil `headers()`. Misalnya, `e.headers().values("retry-after")` mengembalikan nilai-nilai header tersebut sebagai list.

## ID permintaan

Saat menggunakan [respons mentah](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java#raw-response-access), Anda dapat mengakses header respons `request-id` menggunakan metode `requestId()`:

```java
import com.anthropic.core.http.HttpResponseFor;
import com.anthropic.models.messages.Message;
import java.util.Optional;

HttpResponseFor<Message> message = client.messages().withRawResponse().create(params);

Optional<String> requestId = message.requestId();
```

Sertakan ID ini saat Anda melaporkan suatu permintaan ke Anthropic. Untuk informasi lebih lanjut tentang debugging permintaan, lihat bagian [ID permintaan](https://platform.claude.com/docs/id/api/errors#request-id) pada halaman error API.

## Percobaan ulang

Secara default, SDK mencoba ulang error tertentu hingga dua kali (total tiga percobaan).

SDK mencoba ulang tipe error berikut:

* Error koneksi dan timeout
* 408 Request Timeout
* 409 Conflict
* 429 Too Many Requests
* Error server 5xx

Jika respons memiliki header `x-should-retry` (`true` atau `false`), SDK mengikuti header tersebut alih-alih status. Di antara percobaan, SDK menunggu selama yang ditentukan oleh header `retry-after`, atau SDK menggunakan exponential backoff yang singkat.

Untuk menetapkan jumlah percobaan ulang kustom, konfigurasikan klien menggunakan metode `maxRetries`:

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;

AnthropicClient client = AnthropicOkHttpClient.builder()
    .fromEnv()
    .maxRetries(4)
    .build();
```

## Timeout

Permintaan non-streaming mengalami timeout setelah 10 menit secara default.

Untuk menetapkan timeout kustom per permintaan:

```java
import com.anthropic.core.RequestOptions;
import com.anthropic.models.messages.Message;
import java.time.Duration;

Message message = client
    .messages()
    .create(params, RequestOptions.builder()
        .timeout(Duration.ofSeconds(30))
        .build());
```

Atau konfigurasikan default untuk semua panggilan metode di tingkat klien:

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import java.time.Duration;

AnthropicClient client = AnthropicOkHttpClient.builder()
    .fromEnv()
    .timeout(Duration.ofSeconds(30))
    .build();
```

Stream yang telah dimulai akan gagal setelah 5 menit tanpa data. Untuk mengubah batas tersebut, teruskan `Timeout.builder().read(Duration.ofMinutes(15)).build()` sebagai `timeout` dari permintaan streaming (`Duration.ZERO` berarti tanpa batas). `timeout` untuk keseluruhan permintaan, seperti `Duration.ofSeconds(30)`, juga mengakhiri stream apa pun yang berjalan lebih lama dari itu.

## Permintaan panjang

<Warning>
  Pertimbangkan untuk menggunakan [streaming](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java#streaming) untuk permintaan yang berjalan lebih lama.
</Warning>

Hindari menetapkan nilai `maxTokens` yang besar tanpa menggunakan streaming. Beberapa jaringan mungkin memutus koneksi yang idle setelah periode waktu tertentu, yang dapat menyebabkan permintaan gagal atau [timeout](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java#timeouts) tanpa menerima respons dari Anthropic. SDK secara berkala melakukan ping ke API untuk menjaga koneksi tetap hidup dan mengurangi dampak dari jaringan-jaringan ini.

## Paginasi

SDK menyediakan cara yang mudah untuk mengakses hasil yang dipaginasi, baik satu halaman sekaligus maupun item demi item di seluruh halaman.

### Paginasi otomatis

Untuk melakukan iterasi melalui semua hasil di seluruh halaman, gunakan metode `autoPager()`, yang secara otomatis mengambil lebih banyak halaman sesuai kebutuhan.

```java
import com.anthropic.models.messages.batches.BatchListPage;
import com.anthropic.models.messages.batches.MessageBatch;

BatchListPage page = client.messages().batches().list();

// Proses sebagai Iterable
for (MessageBatch batch : page.autoPager()) {
    IO.println(batch);
}

// Proses sebagai Stream
page.autoPager()
    .stream()
    .limit(50)
    .forEach(batch -> IO.println(batch));
```

Saat menggunakan klien asinkron, metode ini mengembalikan `AsyncStreamResponse`:

```java
import com.anthropic.core.http.AsyncStreamResponse;
import com.anthropic.models.messages.batches.BatchListPageAsync;
import com.anthropic.models.messages.batches.MessageBatch;
import java.util.Optional;
import java.util.concurrent.CompletableFuture;

CompletableFuture<BatchListPageAsync> pageFuture = client.async().messages().batches().list();

pageFuture.thenAccept(page -> page.autoPager().subscribe(batch -> {
    IO.println(batch);
}));

// Jika Anda perlu menangani error atau penyelesaian stream
pageFuture.thenAccept(page -> page.autoPager().subscribe(new AsyncStreamResponse.Handler<>() {
    @Override
    public void onNext(MessageBatch batch) {
        IO.println(batch);
    }

    @Override
    public void onComplete(Optional<Throwable> error) {
        if (error.isPresent()) {
            IO.println("Something went wrong!");
            throw new RuntimeException(error.get());
        } else {
            IO.println("No more!");
        }
    }
}));

// Atau gunakan futures
pageFuture.thenAccept(page -> page.autoPager()
    .subscribe(batch -> {
        IO.println(batch);
    })
    .onCompleteFuture()
    .whenComplete((unused, error) -> {
        if (error != null) {
            IO.println("Something went wrong!");
            throw new RuntimeException(error);
        } else {
            IO.println("No more!");
        }
    }));
```

### Paginasi manual

Untuk mengakses item halaman individual dan meminta halaman berikutnya secara manual:

```java
import com.anthropic.models.messages.batches.BatchListPage;
import com.anthropic.models.messages.batches.MessageBatch;

BatchListPage page = client.messages().batches().list();
while (true) {
    for (MessageBatch batch : page.items()) {
        IO.println(batch);
    }

    if (!page.hasNextPage()) {
        break;
    }

    page = page.nextPage();
}
```

## Sistem tipe

### Imutabilitas dan builder

Objek permintaan dan respons tidak memiliki setter. Sebagian besar kelasnya memiliki builder dan metode `toBuilder()`, yang mengonversi instance kembali menjadi builder untuk membuat salinan yang dimodifikasi. Union dan kelas mirip enum tidak memiliki keduanya. Untuk membuat union, panggil salah satu metode statisnya, seperti `ContentBlockParam.ofText()`. Untuk kelas mirip enum, seperti `Model`, gunakan konstantanya, atau panggil `of()` untuk nilai yang tidak memiliki konstanta.

```java
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.Model;

MessageCreateParams params = MessageCreateParams.builder()
    .maxTokens(1024L)
    .addUserMessage("Hello, Claude")
    .model(Model.CLAUDE_OPUS_5_5)
    .build();

// Buat salinan yang dimodifikasi menggunakan toBuilder()
MessageCreateParams modified = params.toBuilder()
    .maxTokens(2048L)
    .build();
```

Mengubah builder tidak mengubah objek yang sudah Anda bangun, sehingga `params` mempertahankan nilai aslinya.

### Permintaan dan respons

Untuk mengirim permintaan ke Claude API, bangun instance dari suatu kelas `Params` dan teruskan ke metode klien yang sesuai. Saat respons diterima, respons tersebut dideserialisasi menjadi instance kelas Java.

Misalnya, `client.messages().create(...)` menerima instance `MessageCreateParams` dan mengembalikan instance `Message`.

### Parameter yang tidak terdokumentasi

Untuk menetapkan parameter yang tidak terdokumentasi, panggil metode `putAdditionalHeader()`, `putAdditionalQueryParam()`, atau `putAdditionalBodyProperty()` pada builder dari kelas params, seperti `MessageCreateParams`:

```java
import com.anthropic.core.JsonValue;
import com.anthropic.models.messages.MessageCreateParams;

MessageCreateParams params = MessageCreateParams.builder()
    .putAdditionalHeader("Secret-Header", "42")
    .putAdditionalQueryParam("secret_query_param", "42")
    .putAdditionalBodyProperty("secretProperty", JsonValue.from("42"))
    .build();
```

Nilai-nilai ini dapat diakses pada objek yang telah dibangun nanti menggunakan metode `_additionalHeaders()`, `_additionalQueryParams()`, dan `_additionalBodyProperties()`.

<Warning>
  Nilai yang Anda teruskan ke metode `putAdditional` dapat menggantikan nilai yang ditetapkan oleh klien, seperti header. Jika Anda sudah menetapkan nama tersebut pada builder, SDK dapat mengirim kedua nilai. Demi alasan keamanan, gunakan metode ini hanya dengan data input yang tepercaya.
</Warning>

Untuk menetapkan parameter yang tidak didokumentasikan pada kelas header, parameter query, atau body yang bersarang:

```java
import com.anthropic.core.JsonValue;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.Metadata;

MessageCreateParams params = MessageCreateParams.builder()
    .metadata(
        Metadata.builder()
            .putAdditionalProperty("secretProperty", JsonValue.from("42"))
            .build()
    )
    .build();
```

Properti-properti ini dapat diakses pada objek bersarang yang telah dibangun nanti menggunakan metode `_additionalProperties()`.

Untuk menetapkan parameter atau properti body JSON yang terdokumentasi ke nilai yang tidak terdokumentasi atau tidak didukung oleh SDK, teruskan objek `JsonValue` ke metode builder-nya:

```java
import com.anthropic.core.JsonValue;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.Model;

MessageCreateParams params = MessageCreateParams.builder()
    .maxTokens(1024L)
    .addUserMessage("Hello, Claude")
    .model(Model.CLAUDE_OPUS_5_5)
    // Sebagai ilustrasi: string sebagai pengganti list yang didokumentasikan
    .stopSequences(JsonValue.from("STOP"))
    .build();
```

Hal ini tidak berfungsi untuk `model`, `maxTokens`, atau nilai `thinking` yang tidak null pada permintaan Messages. SDK membaca nilai-nilai ini sebelum mengirim permintaan, sehingga `create()` dan `createStreaming()` melempar `AnthropicInvalidDataException`. Untuk model yang tidak memiliki konstanta, lihat [Nilai enum baru atau yang belum dirilis](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java#new-or-unreleased-enum-values).

### Pembuatan JsonValue

Cara paling mudah untuk membuat `JsonValue` adalah menggunakan metode `from(...)`:

```java
import com.anthropic.core.JsonValue;
import java.util.List;
import java.util.Map;

// Buat nilai JSON primitif
JsonValue nullValue = JsonValue.from(null);

JsonValue booleanValue = JsonValue.from(true);

JsonValue numberValue = JsonValue.from(42);

JsonValue stringValue = JsonValue.from("Hello World!");

// Buat nilai array JSON yang setara dengan `["Hello", "World"]`
JsonValue arrayValue = JsonValue.from(List.of("Hello", "World"));

// Buat nilai objek JSON yang setara dengan `{ "a": 1, "b": 2 }`
JsonValue objectValue = JsonValue.from(Map.of("a", 1, "b", 2));

// Buat JSON bersarang sembarang yang setara dengan:
// { "a": [1, 2], "b": [3, 4] }
JsonValue complexValue = JsonValue.from(Map.of("a", List.of(1, 2), "b", List.of(3, 4)));
```

### Menghilangkan parameter wajib secara paksa

Biasanya, metode `build()` dari suatu builder melempar `IllegalStateException` jika ada parameter atau properti body wajib yang tidak ditetapkan. Untuk menghilangkannya secara paksa, teruskan `JsonMissing.of()` ke metode builder-nya:

```java
import com.anthropic.core.JsonMissing;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.Model;

MessageCreateParams params = MessageCreateParams.builder()
    .maxTokens(1024L)
    .model(Model.CLAUDE_OPUS_5_5)
    // Sebagai ilustrasi: messages dihilangkan, sehingga create() menerima error dari API
    .messages(JsonMissing.of())
    .build();
```

Hal ini hanya berfungsi untuk sebagian parameter wajib. Pada permintaan Messages, `create()` dan `createStreaming()` melempar exception jika Anda menghilangkan `model` atau `maxTokens`. `createStreaming()` juga melempar exception jika Anda menghilangkan `messages`.

### Properti respons

Untuk mengakses properti respons yang tidak terdokumentasi, panggil metode `_additionalProperties()`:

```java
import com.anthropic.core.JsonValue;
import java.util.Map;

Map<String, JsonValue> additionalProperties = client
    .messages()
    .create(params)
    ._additionalProperties();

JsonValue secretPropertyValue = additionalProperties.get("secretProperty");

String result = secretPropertyValue.accept(new JsonValue.Visitor<>() {
    @Override
    public String visitNull() {
        return "It's null!";
    }

    @Override
    public String visitBoolean(boolean value) {
        return "It's a boolean!";
    }

    @Override
    public String visitNumber(Number value) {
        return "It's a number!";
    }

    // Metode lain mencakup `visitMissing`, `visitString`, `visitArray`, dan `visitObject`
    // Implementasi default dari setiap metode yang tidak diimplementasikan mendelegasikan ke `visitDefault`,
    // yang secara default melempar exception, tetapi juga dapat di-override
});
```

Untuk mengakses nilai JSON mentah dari suatu properti, panggil metodenya yang berawalan `_`:

```java
import java.util.Optional;
import com.anthropic.core.JsonField;

JsonField<String> id = client.messages().create(params)._id();

if (id.isMissing()) {
    // Properti tidak ada dalam respons JSON
} else if (id.isNull()) {
    // Properti diatur ke null literal
} else {
    // Periksa apakah nilai diberikan sebagai string
    // Metode lainnya termasuk `asNumber()` dan `asBoolean()`.
    Optional<String> jsonString = id.asString();

    // Jika nilai bukan tipe yang didokumentasikan, coba deserialisasi ke tipe kustom
    Optional<MyClass> myObject = id.asUnknown().map(value -> value.convert(MyClass.class));
}
```

### Validasi respons

Secara default, SDK tidak melempar exception saat API mengembalikan respons yang tidak sesuai dengan tipe yang diharapkan. SDK melempar `AnthropicInvalidDataException` hanya jika Anda mengakses properti tersebut secara langsung.

Untuk memeriksa sejak awal bahwa respons sepenuhnya bertipe dengan benar, panggil `validate()`:

```java
import com.anthropic.models.messages.Message;

Message message = client.messages().create(params).validate();
```

Atau konfigurasikan per permintaan:

```java
import com.anthropic.core.RequestOptions;
import com.anthropic.models.messages.Message;

Message message = client
    .messages()
    .create(params, RequestOptions.builder()
        .responseValidation(true)
        .build());
```

Atau konfigurasikan default untuk semua panggilan metode di tingkat klien:

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;

AnthropicClient client = AnthropicOkHttpClient.builder()
    .fromEnv()
    .responseValidation(true)
    .build();
```

## Kustomisasi klien HTTP

### Konfigurasi proxy

Secara default, klien menggunakan pengaturan proxy JVM, seperti `-Dhttps.proxyHost`. Untuk menetapkan proxy dalam kode Anda, teruskan objek `Proxy` dengan hostname dan port proxy ke `proxy()`:

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import java.net.InetSocketAddress;
import java.net.Proxy;

AnthropicClient client = AnthropicOkHttpClient.builder()
    .fromEnv()
    .proxy(new Proxy(Proxy.Type.HTTP, new InetSocketAddress("proxy.example.com", 8080)))
    .build();
```

`Proxy.Type.HTTP` juga membawa permintaan HTTPS. Jika proxy memerlukan kata sandi, panggil juga `proxyAuthenticator()` pada builder.

### Konfigurasi HTTPS / SSL

<Note>
  Sebagian besar aplikasi sebaiknya tidak memanggil metode-metode ini, dan sebagai gantinya menggunakan default sistem. Default tersebut mencakup optimasi khusus yang dapat hilang jika implementasinya dimodifikasi.
</Note>

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;

AnthropicClient client = AnthropicOkHttpClient.builder()
    .fromEnv()
    .sslSocketFactory(yourSSLSocketFactory)
    .trustManager(yourTrustManager)
    .hostnameVerifier(yourHostnameVerifier)
    .build();
```

### Klien HTTP kustom

SDK terdiri dari tiga artefak:

* `anthropic-java-core` - Berisi logika inti SDK dan tidak bergantung pada OkHttp. Mengekspos `AnthropicClient`, `AnthropicClientAsync`, dan kelas implementasinya, yang semuanya dapat bekerja dengan klien HTTP apa pun.
* `anthropic-java-client-okhttp` - Bergantung pada OkHttp. Mengekspos `AnthropicOkHttpClient` dan `AnthropicOkHttpClientAsync`.
* `anthropic-java` - Bergantung pada dan mengekspos API dari `anthropic-java-core` dan `anthropic-java-client-okhttp`. Tidak memiliki logika sendiri.

Struktur ini memungkinkan penggantian klien HTTP default SDK tanpa menarik dependensi yang tidak perlu.

#### OkHttpClient yang dikustomisasi

<Tip>
  Coba [opsi jaringan](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java#retries) yang tersedia sebelum mengganti klien default.
</Tip>

Untuk menggunakan `OkHttpClient` yang dikustomisasi:

1. Ganti dependensi `anthropic-java` Anda dengan `anthropic-java-core`.
2. Salin kelas `OkHttpClient` dari `anthropic-java-client-okhttp` ke dalam kode Anda dan kustomisasikan.
3. Bangun `AnthropicClientImpl` atau `AnthropicClientAsyncImpl` menggunakan klien yang telah Anda kustomisasi.

#### Klien HTTP yang sepenuhnya kustom

Untuk menggunakan klien HTTP yang sepenuhnya kustom:

1. Ganti dependensi `anthropic-java` Anda dengan `anthropic-java-core`.
2. Tulis kelas yang mengimplementasikan interface `HttpClient`.
3. Bangun `AnthropicClientImpl` atau `AnthropicClientAsyncImpl` menggunakan kelas klien baru Anda.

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

Java SDK mendukung platform berikut melalui dependensi terpisah yang menyediakan implementasi `Backend` khusus platform:

* **Claude Models on Google Cloud (Google managed):** `com.anthropic:anthropic-java-vertex`: Gunakan `VertexBackend.builder()` atau `VertexBackend.fromEnv()`. `fromEnv()` membaca `CLOUD_ML_REGION` dan `ANTHROPIC_VERTEX_PROJECT_ID` serta menggunakan Application Default Credentials.
* **Bedrock:** `com.anthropic:anthropic-java-bedrock`: Gunakan `BedrockMantleBackend.fromEnv()` atau `BedrockMantleBackend.builder()` untuk endpoint `bedrock-mantle`, atau `BedrockBackend.fromEnv()` atau `BedrockBackend.builder()` untuk API `InvokeModel` pada endpoint `bedrock-runtime`.
* **Claude Platform on AWS:** `com.anthropic:anthropic-java-aws`: Gunakan `AwsBackend.fromEnv()` (membaca `ANTHROPIC_AWS_WORKSPACE_ID` serta region/rantai kredensial default AWS) atau `AwsBackend.builder()`. Tersedia dalam beta.
* **Foundry:** `com.anthropic:anthropic-java-foundry`: Gunakan `FoundryBackend.fromEnv()` atau `FoundryBackend.builder()`.

Java SDK juga mendukung Claude Models on Google Cloud (Anthropic managed) melalui `GoogleCloudBackend`, dari dependensi `com.anthropic:anthropic-java-google-cloud`. Backend ini masih dalam tahap beta. Buat backend ini dengan `GoogleCloudBackend.builder()` atau `GoogleCloudBackend.fromEnv()`. `fromEnv()` membaca `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID`, `ANTHROPIC_GOOGLE_CLOUD_PROJECT`, dan Google Application Default Credentials. Lihat [Resolusi proyek, lokasi, dan workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#project-location-and-workspace-resolution).

Instal setiap artefak platform bersama dependensi dasar `anthropic-java`, seperti yang ditunjukkan di [Add-on](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java#add-ons). Setiap implementasi `Backend` diteruskan ke klien dengan `.backend()` pada `AnthropicOkHttpClient.builder()`.

## Penggunaan lanjutan

### Akses respons mentah

Untuk mengakses header HTTP, kode status, dan body respons mentah, awali panggilan metode HTTP apa pun dengan `withRawResponse()`:

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import com.anthropic.core.http.Headers;
import com.anthropic.core.http.HttpResponseFor;
import com.anthropic.models.messages.Message;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.Model;

AnthropicClient client = AnthropicOkHttpClient.fromEnv();

MessageCreateParams params = MessageCreateParams.builder()
    .maxTokens(1024L)
    .addUserMessage("Hello, Claude")
    .model(Model.CLAUDE_OPUS_5_5)
    .build();

HttpResponseFor<Message> message = client.messages().withRawResponse().create(params);

int statusCode = message.statusCode();

Headers headers = message.headers();
```

Anda tetap dapat melakukan deserialisasi respons menjadi instance kelas Java jika diperlukan:

```java
import com.anthropic.models.messages.Message;

Message parsedMessage = message.parse();
```

### Logging

Aktifkan logging dengan menetapkan variabel lingkungan `ANTHROPIC_LOG` ke `info`:

```bash
export ANTHROPIC_LOG=info
```

Atau ke `debug` untuk logging yang lebih verbose:

```bash
export ANTHROPIC_LOG=debug
```

<Accordion title="Kompatibilitas Jackson">
  SDK bergantung pada Jackson untuk serialisasi/deserialisasi JSON. SDK kompatibel dengan versi 2.13.4 atau lebih tinggi, tetapi secara default bergantung pada versi 2.19.4.

  SDK melempar exception jika mendeteksi versi Jackson yang tidak kompatibel saat runtime (misalnya, jika versi default ditimpa dalam konfigurasi Maven atau Gradle Anda).

  Jika SDK melempar exception, tetapi Anda yakin versinya kompatibel, nonaktifkan pemeriksaan versi menggunakan `checkJacksonVersionCompatibility` pada `AnthropicOkHttpClient` atau `AnthropicOkHttpClientAsync`.

  <Warning>
    Tidak ada jaminan bahwa SDK berfungsi dengan benar saat pemeriksaan versi Jackson dinonaktifkan.
  </Warning>

  Ada juga bug pada versi Jackson yang lebih lama yang dapat memengaruhi SDK. SDK tidak mengatasi semua bug Jackson dan mengharapkan pengguna untuk meningkatkan versi Jackson sebagai gantinya.
</Accordion>

<Accordion title="Konfigurasi ProGuard/R8">
  Meskipun SDK menggunakan reflection, SDK tetap dapat digunakan dengan ProGuard dan R8 karena `anthropic-java-core` dipublikasikan dengan file konfigurasi yang berisi aturan keep.

  ProGuard dan R8 seharusnya secara otomatis mendeteksi dan menggunakan aturan yang dipublikasikan, tetapi Anda juga dapat menyalin aturan keep secara manual jika diperlukan.
</Accordion>

### Tracing OpenTelemetry

Saat aplikasi Anda mendaftarkan tracer provider OpenTelemetry, SDK memancarkan span untuk setiap permintaan yang dikirimnya. Untuk mengirim span ke platform observabilitas Anda, lihat [Menyiapkan OpenTelemetry dengan Anthropic SDK](https://platform.claude.com/docs/id/manage-claude/opentelemetry/sdk).

### Fungsionalitas API yang tidak terdokumentasi

SDK diberi tipe untuk kemudahan penggunaan API yang terdokumentasi. Namun, SDK juga mendukung bekerja dengan bagian API yang tidak terdokumentasi atau belum didukung.

#### Parameter permintaan yang tidak terdokumentasi

Untuk menetapkan parameter permintaan yang tidak terdokumentasi, gunakan metode `putAdditionalHeader`, `putAdditionalQueryParam`, atau `putAdditionalBodyProperty` seperti yang dijelaskan dalam [Parameter yang tidak terdokumentasi](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java#undocumented-parameters).

#### Properti respons yang tidak terdokumentasi

Untuk mengakses properti respons yang tidak terdokumentasi, gunakan metode `_additionalProperties()` seperti yang dijelaskan dalam [Properti respons](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java#response-properties).

#### Nilai enum baru atau yang belum dirilis

Kelas mirip enum dalam SDK, seperti `Model` dan `AnthropicBeta`, bukan tipe `enum` Java yang tertutup. Masing-masing menyediakan metode factory `of(String)` yang menerima string apa pun, sehingga Anda dapat menggunakan nilai yang belum ditambahkan ke SDK, seperti model atau header beta yang dirilis setelah versi SDK Anda:

```java
import com.anthropic.models.beta.AnthropicBeta;
import com.anthropic.models.messages.Model;

Model model = Model.of("some-new-model");
AnthropicBeta beta = AnthropicBeta.of("some-new-beta-2026-01-01");
```

Metode builder yang menerima tipe-tipe ini sering kali juga menyediakan overload `String` yang memanggil `of(...)` untuk Anda:

```java
import com.anthropic.models.messages.MessageCreateParams;

MessageCreateParams params = MessageCreateParams.builder()
    .model("some-new-model") // same as .model(Model.of("some-new-model"))
    .maxTokens(1024L)
    .addUserMessage("Hello, Claude")
    .build();
```

Utamakan konstanta yang bertipe dengan baik (misalnya, `Model.CLAUDE_OPUS_5`) agar Anda mendapatkan auto-complete dan peringatan penghentian. Overload `String` dan `of(...)` terutama ditujukan untuk menetapkan field ke nilai yang tidak didokumentasikan atau belum didukung sambil menunggu rilis SDK yang menyertakannya.

## Fitur beta

Fitur beta tersedia sebelum rilis umum untuk mendapatkan umpan balik awal dan menguji fungsionalitas baru. Anda dapat memeriksa ketersediaan semua kemampuan dan alat Claude di [Ikhtisar fitur](https://platform.claude.com/docs/id/build-with-claude/overview).

Anda dapat mengakses sebagian besar fitur API beta melalui metode `beta()` pada klien. Untuk mengaktifkan fitur beta tertentu, tambahkan [header beta](https://platform.claude.com/docs/id/api/beta-headers) yang sesuai dengan `.addBeta()` saat membangun parameter pesan.

Misalnya, untuk mengaktifkan [pengeditan konteks](https://platform.claude.com/docs/id/build-with-claude/context-editing):

```java
import com.anthropic.models.beta.AnthropicBeta;
import com.anthropic.models.beta.messages.BetaMessage;
import com.anthropic.models.beta.messages.MessageCreateParams;
// ...
void main() {
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    BetaMessage message = client.beta().messages().create(
        MessageCreateParams.builder()
            .model(Model.CLAUDE_OPUS_5_5)
            .maxTokens(1024L)
            .addBeta(AnthropicBeta.CONTEXT_MANAGEMENT_2025_06_27)
            .addUserMessage("Hello, Claude")
            .build());
}
```

## Pertanyaan yang sering diajukan

<AccordionGroup>
  <Accordion title="Mengapa SDK tidak menggunakan kelas enum biasa?">
    Kelas `enum` Java tidak mudah kompatibel ke depan. Menggunakannya dalam SDK dapat menyebabkan exception saat runtime jika API diperbarui untuk merespons dengan nilai enum baru.

    Karena kelas-kelas ini terbuka, Anda juga dapat membangunnya dengan nilai string apa pun melalui metode factory `of(String)`. Lihat [Nilai enum baru atau yang belum dirilis](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java#new-or-unreleased-enum-values) jika Anda perlu menggunakan nilai yang belum ada di versi SDK Anda.
  </Accordion>

  <Accordion title="Mengapa field direpresentasikan menggunakan JsonField<T> alih-alih T biasa?">
    Menggunakan `JsonField<T>` memungkinkan beberapa fitur:

    * Memungkinkan penggunaan fungsionalitas API yang tidak terdokumentasi
    * Memvalidasi respons API secara lazy terhadap bentuk yang diharapkan
    * Merepresentasikan nilai yang tidak ada versus nilai null secara eksplisit
  </Accordion>

  <Accordion title="Mengapa SDK tidak menggunakan data class?">
    Menambahkan field baru ke data class tidak kompatibel ke belakang, dan SDK menghindari memperkenalkan perubahan yang merusak kompatibilitas setiap kali field ditambahkan ke suatu kelas.
  </Accordion>

  <Accordion title="Mengapa SDK tidak menggunakan checked exception?">
    Checked exception secara luas dianggap sebagai kesalahan dalam bahasa pemrograman Java. Bahkan, checked exception dihilangkan dari Kotlin karena alasan ini.

    Checked exception:

    * Bertele-tele untuk ditangani
    * Mendorong penanganan error pada tingkat abstraksi yang salah, di mana tidak ada yang dapat dilakukan terhadap error tersebut
    * Merepotkan untuk dipropagasi karena masalah function coloring
    * Tidak bekerja dengan baik dengan lambda (juga karena masalah function coloring)
  </Accordion>
</AccordionGroup>

## Pembuatan versi semantik

Paket ini umumnya mengikuti konvensi [SemVer](https://semver.org/spec/v2.0.0.html), meskipun perubahan tertentu yang tidak kompatibel ke belakang dapat dirilis sebagai versi minor:

1. Perubahan pada internal library yang secara teknis bersifat publik tetapi tidak dimaksudkan atau didokumentasikan untuk penggunaan eksternal.
2. Perubahan yang tidak diperkirakan akan berdampak pada sebagian besar pengguna dalam praktiknya.

Setiap permintaan ke Claude API menggunakan versi API. Dengan SDK ini, permintaan Anda menggunakan versi API yang berlaku saat versi mayor SDK Anda dirilis, sehingga Anda beralih ke versi API baru dengan melakukan upgrade ke versi mayor baru. Versi 3.0.0 adalah yang pertama menggunakan `2026-10-21`. Lihat [Migrasi ke versi API 2026-10-21](https://platform.claude.com/docs/id/api/migration-2026-10-21#upgrade) untuk cara melakukan upgrade.

## Sumber daya tambahan

* [Repositori GitHub](https://github.com/anthropics/anthropic-sdk-java)
* [Javadocs](https://javadoc.io/doc/com.anthropic/anthropic-java)
* [Referensi API Java](https://platform.claude.com/docs/id/api/java)
* [Streaming pesan](https://platform.claude.com/docs/id/build-with-claude/streaming)
* [Penggunaan alat dengan Claude](https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview)
