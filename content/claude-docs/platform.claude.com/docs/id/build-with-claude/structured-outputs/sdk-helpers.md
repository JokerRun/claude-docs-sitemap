---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs/sdk-helpers
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: 989f94b2fdbb81df6627048df62e411b49f633f155af62200496cc631fc0eeae
---

---
title: Helper SDK untuk output terstruktur
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs/sdk-helpers
description: Cara SDK mentransformasi skema untuk output terstruktur, serta opsi skema di Java, PHP, dan Ruby.
featureMetadata:
  status: stable
  zdr:
    eligibility: qualified
    note: "Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Prompt Anda dan output Claude tidak disimpan. Hanya JSON schema yang di-cache, hingga 24 jam sejak terakhir digunakan. Ini juga mencakup penggunaan alat ketat (`strict: true` pada alat), yang menggunakan pipeline grammar yang sama."
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-mythos-preview
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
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
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

## Cara kerja transformasi SDK

Sebagian besar helper SDK mentransformasi skema yang menggunakan fitur yang tidak didukung, dengan langkah-langkah berikut:

1. **Menghapus batasan yang tidak didukung** (misalnya, `minimum`, `maximum`, `minLength`, `maxLength`).
2. **Memperbarui deskripsi** dengan menambahkan setiap batasan yang tidak didukung ke deskripsi field (misalnya, `{minimum: 100}`).
3. **Menambahkan `additionalProperties: false`** ke semua objek.
4. **Memfilter format string** hanya ke daftar yang didukung.
5. **Memvalidasi respons** terhadap skema asli Anda beserta semua batasannya, jika helper tersebut memvalidasi respons.

Claude menerima skema yang disederhanakan. Misalnya, field dengan `minimum: 100` menjadi integer biasa dalam skema yang dikirim, dan SDK menambahkan `{minimum: 100}` ke deskripsi field tersebut. Helper yang memvalidasi respons tetap memeriksa respons terhadap `minimum: 100` di kode Anda.

SDK Java tidak mentransformasi skema. [Validasi skema lokal](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/sdk-helpers#local-schema-validation)-nya menolak batasan yang tidak didukung.

## Java

Deklarasikan kelas skema Anda sebagai kelas tingkat atas atau kelas bersarang `static`. SDK menggunakan pustaka Jackson Databind (`com.fasterxml.jackson.databind`) untuk melakukan deserialisasi respons JSON menjadi instance kelas Anda, dan Jackson tidak dapat membuat instance dari kelas inner non-static.

### Generic type erasure

Java menyimpan informasi tipe generik untuk field dalam metadata kelas, tetapi “generic type erasure” (penghapusan tipe generik) berlaku dalam cakupan lain. Meskipun skema JSON dapat diturunkan dari field `BookList.books` dengan tipe `List<Book>`, skema JSON yang valid tidak dapat diturunkan dari variabel lokal dengan tipe yang sama.

### Kesalahan konversi

Jika terjadi kesalahan saat mengonversi respons JSON menjadi instance kelas Java, pesan kesalahan menyertakan respons JSON untuk membantu diagnosis. Jika respons JSON Anda mungkin berisi informasi sensitif, hindari mencatatnya secara langsung, atau pastikan Anda menyamarkan detail sensitif apa pun dari pesan kesalahan.

### Validasi skema lokal

Output terstruktur mendukung [subset dari bahasa JSON Schema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#json-schema-limitations). SDK menghasilkan skema secara otomatis dari kelas agar selaras dengan subset ini. Metode `outputConfig(Class<T>)` melakukan pemeriksaan validasi pada skema yang diturunkan dari kelas yang ditentukan.

* **Validasi lokal:** SDK memvalidasi skema tanpa mengirim permintaan.
* **Validasi jarak jauh:** API juga memvalidasi skema JSON saat menerima permintaan.
* **Kompatibilitas versi:** Jika versi SDK sudah usang, validasi lokal mungkin menolak skema yang diterima oleh validasi jarak jauh.
* **Menonaktifkan validasi lokal:** Berikan `JsonSchemaLocalValidation.NO` jika Anda mengalami masalah kompatibilitas:

```java
import com.anthropic.core.JsonSchemaLocalValidation;
// ...

static class BookList {
    public List<String> books;
}

void main() {
    StructuredMessageCreateParams<BookList> createParams = MessageCreateParams.builder()
        .model(Model.CLAUDE_OPUS_5_6)
        .maxTokens(2048)
        .outputConfig(BookList.class, JsonSchemaLocalValidation.NO)
        .addUserMessage("List some famous late twentieth century novels.")
        .build();
}
```

### Streaming

Output terstruktur juga berfungsi dengan streaming. Karena respons tiba dalam event stream, Anda perlu mengakumulasi respons lengkap sebelum melakukan deserialisasi JSON.

Gunakan `MessageAccumulator` untuk mengumpulkan string JSON dari stream. Setelah terakumulasi, panggil `MessageAccumulator.message(Class<T>)` untuk mengonversi `Message` yang terakumulasi menjadi `StructuredMessage`, yang secara otomatis melakukan deserialisasi JSON ke dalam kelas Java Anda.

### Properti skema JSON

Saat SDK menurunkan skema JSON dari kelas Java Anda, secara default SDK menyertakan semua properti yang direpresentasikan oleh field `public` atau metode getter `public` dan mengecualikan field serta metode getter non-`public`.

Untuk mengubah apa yang disertakan, gunakan [anotasi Jackson](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/sdk-helpers#annotations-jackson-and-swagger).

Jika Anda mendefinisikan field `private` dengan metode getter `public`, SDK menurunkan nama properti dari getter (misalnya, field `private` `myValue` dengan metode `public` `getMyValue()` menghasilkan properti `"myValue"`). Untuk menggunakan nama getter yang tidak konvensional, beri anotasi pada metode tersebut dengan `@JsonProperty`.

Setiap kelas harus mendefinisikan setidaknya satu properti untuk skema JSON. Kesalahan validasi terjadi jika tidak ada field atau metode getter yang dapat menghasilkan properti skema, seperti ketika:

* Tidak ada field atau metode getter di dalam kelas
* Semua anggota `public` diberi anotasi `@JsonIgnore`
* Semua anggota non-`public` tidak memiliki anotasi `@JsonProperty`
* Sebuah field menggunakan tipe `Map`, yang menghasilkan field `"properties"` kosong (untuk menghindari hal ini, lihat [Objek dengan kunci arbitrer](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#objects-with-arbitrary-keys))

### Komposisi dan pewarisan

Kelas Java Anda dapat menggunakan komposisi dan pewarisan untuk berbagi struktur saat mendefinisikan skema JSON. Setiap pola memengaruhi struktur output secara berbeda.

**Komposisi** menghasilkan output JSON bersarang. Menurunkan skema dari kelas `Composed` yang menyusun `A` dan `B`:

```java
static class A {
    public String a;
}

static class B {
    public String b;
}

static class Composed {
    public A composedA;
    public B composedB;
}
```

Output JSON memiliki struktur bersarang ini:

```json Output
{
  "composedA": { "a": "hello" },
  "composedB": { "b": "world" }
}
```

**Pewarisan** menghasilkan output JSON datar. Menurunkan skema dari kelas `Derived` yang memperluas `Base`:

```java
static class Base {
    public String a;
}

static class Derived extends Base {
    public String b;
}
```

Output JSON memiliki struktur datar ini:

```json Output
{
  "a": "hello",
  "b": "world"
}
```

### Anotasi (Jackson dan Swagger)

Anda dapat menggunakan anotasi Jackson Databind untuk memperkaya skema JSON yang diturunkan dari kelas Java Anda:

```java
import com.fasterxml.jackson.annotation.JsonClassDescription;
import com.fasterxml.jackson.annotation.JsonIgnore;
import com.fasterxml.jackson.annotation.JsonPropertyDescription;

static class Person {

    @JsonPropertyDescription("The first name and surname of the person")
    public String name;

    public int birthYear;

    @JsonPropertyDescription("The year the person died, or 'present' if the person is living.")
    public String deathYear;
}

@JsonClassDescription("The details of one published book")
static class Book {

    public String title;
    public Person author;

    @JsonPropertyDescription("The year in which the book was first published.")
    public int publicationYear;

    @JsonIgnore
    public String genre;
}

static class BookList {
    public List<Book> books;
}
```

Ringkasan anotasi:

* `@JsonClassDescription`: Menambahkan deskripsi ke kelas
* `@JsonPropertyDescription`: Menambahkan deskripsi ke field atau metode getter
* `@JsonIgnore`: Mengecualikan field atau getter `public` dari skema
* `@JsonProperty`: Menyertakan field atau getter non-`public` dalam skema

Jika Anda menggunakan `@JsonProperty(required = false)`, SDK mengabaikan nilai `false`. Skema yang diturunkan dari kelas selalu menandai semua properti sebagai wajib.

Anda juga dapat menggunakan anotasi Swagger Core (OpenAPI 3) `@Schema` dan `@ArraySchema` untuk batasan khusus tipe:

```java
import io.swagger.v3.oas.annotations.media.ArraySchema;
import io.swagger.v3.oas.annotations.media.Schema;

static class Article {

    @ArraySchema(minItems = 1)
    public List<String> authors;

    public String title;

    @Schema(format = "date")
    public String publicationDate;

    public int pageCount;
}
```

Validasi lokal memeriksa bahwa Anda tidak menggunakan kata kunci batasan yang tidak didukung, tetapi nilai batasan tidak divalidasi secara lokal. Misalnya, nilai `"format"` yang tidak didukung mungkin lolos validasi lokal tetapi menyebabkan kesalahan jarak jauh.

Jika Anda menggunakan anotasi Jackson dan Swagger untuk mengatur field skema yang sama, anotasi Jackson yang diutamakan.

## PHP

### Inferensi tipe

SDK memetakan tipe properti native PHP 8 ke JSON Schema:

| Tipe PHP | JSON Schema |
| ----- | ----- |
| `string` | `"string"` |
| `int` | `"integer"` |
| `float` | `"number"` |
| `bool` | `"boolean"` |
| `array` | `"array"` (lihat paragraf setelah tabel ini) |
| `?type` (nullable) | Field opsional |
| Kelas yang mengimplementasikan `StructuredOutputModel` | Objek bersarang |

Untuk properti `array`, SDK menambahkan skema `items` hanya jika tipe elemennya adalah `StructuredOutputModel` bersarang, yang dideklarasikan dengan `#[Constrained(itemClass: MyModel::class)]` atau docblock `/** @var MyModel[] */`. Array skalar (`string[]`, `int[]`) menghasilkan `{"type":"array"}` tanpa batasan.

Semua properti non-nullable menjadi field wajib.

### Batasan

Tambahkan batasan dengan atribut `#[Constrained]`:

```php
use Anthropic\Lib\Attributes\Constrained;
use Anthropic\Lib\Concerns\StructuredOutputModelTrait;
use Anthropic\Lib\Contracts\StructuredOutputModel;

class Address implements StructuredOutputModel { use StructuredOutputModelTrait; public string $street; }

class Profile implements StructuredOutputModel
{
    use StructuredOutputModelTrait;

    #[Constrained(description: 'Age in years', minimum: 0, maximum: 150)]
    public int $age;

    #[Constrained(format: 'email')]
    public string $email;

    #[Constrained(itemClass: Address::class, minItems: 1)]
    public array $addresses;
}
```

**Batasan yang diberlakukan API** (dikirim dalam skema): `description`, `format`, `const`, `itemClass`, `minItems` (hanya 0 atau 1).

**Batasan yang divalidasi SDK** (dihapus dari skema yang dikirim, ditambahkan ke deskripsi, dan divalidasi terhadap respons): `minimum`, `maximum`, `multipleOf`, `minLength`, `maxLength`.

## Ruby

SDK Ruby mendukung fitur definisi model tambahan untuk skema yang lebih kaya:

* **Kata kunci `doc:`:** Menambahkan deskripsi ke field untuk output skema yang lebih informatif
* **`Anthropic::ArrayOf[T]`:** Array bertipe. Berikan batasan tingkat array (`min_items:`, `max_items:`) sebagai kata kunci pada `required`/`optional`, bukan pada `ArrayOf` itu sendiri
* **`Anthropic::EnumOf[:a, :b]`:** Field enum dengan nilai yang dibatasi
* **`Anthropic::UnionOf[T1, T2]`:** Tipe union yang dipetakan ke `anyOf`

```ruby
class FamousNumber < Anthropic::BaseModel
  required :value, Float
  optional :reason, String, doc: "why is this number mathematically significant?"
end

class Output < Anthropic::BaseModel
  required :numbers, Anthropic::ArrayOf[FamousNumber], min_items: 3, max_items: 5
end

message = client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 1024,
  messages: [{ role: "user", content: "give me some famous numbers" }],
  output_config: { format: Output }
)

message.parsed_output
# => #<Output numbers=[#<FamousNumber value=3.14159... reason="Pi adalah...">...]>
```

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Aturan skema output terstruktur" icon="check" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules">
    Fitur JSON Schema yang didukung, urutan properti, batas kompleksitas, dan kompilasi skema.
  </Card>

  <Card title="Menggunakan skema JSON mentah untuk output terstruktur" icon="code-brackets" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/raw-json-schema">
    Kirim skema dari file, spesifikasi OpenAPI, atau kode.
  </Card>
</CardGroup>
