---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: 72f2bd4c1bf75e697724e90247ce8d73d92735d1c44ff187da437dfd084bf153
---

---
title: Aturan skema output terstruktur
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules
description: Fitur JSON Schema yang didukung output terstruktur, urutan properti, batas kompleksitas, dan kompilasi skema.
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

Beberapa aturan dan batas berbeda pada Claude 5.5 dan model yang lebih lama. Lihat [Output terstruktur pada Claude 5.5 dan sebelumnya](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/earlier-models).

## Batasan JSON Schema

Output terstruktur mendukung JSON Schema standar dengan beberapa batasan. Output JSON dan [penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use) berbagi batasan-batasan ini.

### Fitur yang didukung

Anda dapat menggunakan fitur-fitur berikut dalam skema:

* Semua tipe dasar: object, array, string, integer, number, boolean, null
* `enum` dan `const` (hanya string, angka, boolean, atau null), yang dicocokkan persis oleh output
* `anyOf` dan `allOf`, kecuali penggunaan yang tercantum di bawah [Fitur yang tidak didukung](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#unsupported-features)
* `$ref`, `$defs`, dan `definitions`
* Properti `default` untuk semua tipe yang didukung
* `required` dan `additionalProperties` (harus diatur ke `false` untuk objek)
* Format string: `date-time`, `time`, `date`, `duration`, `email`, `hostname`, `uri`, `ipv4`, `ipv6`, `uuid`
* `pattern`, dengan fitur yang tercantum di bawah [Pola regex](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#regex-patterns)
* `minItems` pada array (hanya nilai 0 dan 1 yang didukung)

### Fitur yang tidak didukung

Fitur-fitur berikut mengembalikan error 400 beserta detailnya:

* Skema rekursif yang menggunakan `$defs` atau `definitions`
* `oneOf` (gunakan `anyOf` sebagai gantinya)
* `not`
* `anyOf` dalam objek skema yang sama dengan kata kunci seperti `type` atau `properties` (anotasi seperti `title` dan `description` tidak masalah)
* `allOf` dengan skema yang saling bertentangan (misalnya, nilai `type` yang berbeda)
* `allOf` dengan dua skema atau lebih ketika salah satunya secara langsung berisi `$ref`, `anyOf`, atau `allOf`
* Tipe kompleks di dalam enum
* `$ref` eksternal (misalnya, `'$ref': 'http://...'`)
* Batasan numerik (seperti `minimum`, `maximum`, `multipleOf`)
* Batasan array selain `minItems` bernilai 0 atau 1
* `additionalProperties` yang diatur ke nilai apa pun selain `false` (lihat [Objek dengan kunci arbitrer](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#objects-with-arbitrary-keys))

Sebagian besar [kata kunci yang bukan bagian dari JSON Schema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#schema-keywords) juga mengembalikan error 400.

API menerima `minLength` dan `maxLength` tetapi tidak menerapkannya, jadi periksa panjang string dalam kode Anda sendiri.

API juga menerima referensi ke skema root (`"$ref": "#"`) di luar `$defs` dan `definitions`, tetapi skema rekursif tidak didukung. Untuk mengembalikan struktur pohon, gunakan array datar yang setiap itemnya menyebutkan induknya.

Sebagian besar helper SDK dapat [mentransformasi skema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/sdk-helpers#how-sdk-transformation-works) yang menggunakan batasan yang tidak didukung.

### Kata kunci nonstandar

Sebagian besar kata kunci yang bukan bagian dari JSON Schema mengembalikan error 400 yang menyebutkan nama kata kunci tersebut:

* **Contoh:** `nullable` dari OpenAPI dan `x-order` kustom.
* **Sumber:** `json_schema_extra` dari Pydantic, `.meta()` dari Zod, `.configure()` dari ArkType, atau skema dari server MCP yang Anda kirimkan sebagai alat ketat. Helper Python dan TypeScript untuk output JSON memindahkan kata kunci ini ke dalam `description`. Alat ketat dan skema mentah tetap mempertahankannya, jadi hapus kata kunci tersebut di sana.
* **Sebagai pengganti `nullable`:** Gunakan daftar tipe dengan `null`, seperti `"type": ["string", "null"]`. Jika skema memiliki `enum`, `const`, atau `allOf`, jadikan skema tersebut salah satu cabang dari `anyOf` dan jadikan `{"type": "null"}` cabang lainnya.

Kata kunci berikut mengembalikan error 400 hanya pada objek atau di samping `anyOf` atau `$ref`. Di tempat lain, API menerimanya tetapi tidak menerapkannya:

* `example`
* `ge`, `gt`, `le`, dan `lt` dari Pydantic
* `multiple_of`, `max_digits`, dan `decimal_places` dari Pydantic

### Pola regex

Kata kunci `pattern` mendukung fitur regex berikut:

* Pencocokan penuh (`^...$`) dan pencocokan parsial
* Kuantifier: `*`, `+`, `?`, kasus `{n,m}` sederhana
* Kelas karakter: `[]`, `.`, `\d`, `\w`, `\s`
* Grup: `(...)`

Kata kunci ini tidak mendukung fitur berikut:

* Referensi balik ke grup (misalnya, `\1`, `\2`)
* Asersi lookahead/lookbehind (misalnya, `(?=...)`, `(?!...)`)
* Batas kata: `\b`, `\B`
* Kuantifier `{n,m}` kompleks dengan rentang besar

Pola regex sederhana berfungsi dengan baik. Pola yang kompleks dapat menghasilkan error 400.

## Objek dengan kunci arbitrer

Cantumkan setiap kunci dari sebuah objek, baik di `properties` maupun sebagai field dari kelas atau skema yang Anda berikan ke SDK. Karena `additionalProperties` harus bernilai `false`, Claude hanya dapat mengembalikan kunci yang Anda cantumkan.

API menerima objek dengan `properties` yang kosong atau tidak ada, tetapi Claude hanya dapat mengembalikan `{}` untuknya. Tipe map, dictionary, atau record tidak mencantumkan kunci apa pun:

* **Python dan TypeScript:** SDK mengirimkan field `dict` atau `z.record()` sebagai objek dengan `properties` kosong. Jika Anda mengetahui kuncinya, gunakan model Pydantic bertingkat atau `z.object()`.
* **Java dan Ruby:** SDK memunculkan error.

Jika Anda tidak mengetahui kuncinya sebelumnya, gunakan array sebagai gantinya. Berikan setiap item sebuah `key` dan `value`, seperti dalam skema ini:

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "key": { "type": "string" },
      "value": { "type": "string" }
    },
    "required": ["key", "value"],
    "additionalProperties": false
  }
}
```

## Urutan properti

Baca nilai berdasarkan kunci, bukan berdasarkan posisi:

* **Properti wajib:** Dalam output JSON, properti ini mempertahankan urutan `properties` dalam skema Anda.
* **Properti opsional:** Pada sebagian besar skema, properti ini dapat muncul di posisi mana pun.
* **Input alat ketat:** Properti dapat muncul dalam urutan apa pun.

Agar tidak kehilangan nilai pada model mana pun, sebaiknya jadikan setiap properti wajib dan izinkan `null` untuk nilai yang mungkin tidak ada dalam input Anda. Pada Claude 5.5 dan model yang lebih lama, properti yang mengizinkan `null` dihitung terhadap [batas tipe union](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/earlier-models#complexity-limits). Lihat [Sebuah nilai dikarang atau hilang](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting#a-value-is-made-up-or-missing) dan [Array berhenti setelah item pertamanya](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting#an-array-stops-after-its-first-item) di Pemecahan masalah output terstruktur.

## Batas kompleksitas skema

API mengompilasi skema JSON Anda. Skema yang lebih kompleks membutuhkan waktu kompilasi lebih lama. Untuk mencegah waktu kompilasi yang berlebihan, API membatasi seberapa kompleks skema Anda.

### Batas eksplisit

Satu-satunya batas eksplisit adalah 256 alat dengan `strict: true` di setiap permintaan.

### Batas internal tambahan

Batas internal tambahan berlaku untuk ukuran skema yang dikompilasi. Fitur seperti parameter opsional, tipe union, objek bertingkat, dan jumlah alat saling berinteraksi dengan cara yang dapat membuat hasil kompilasi menjadi sangat besar secara tidak proporsional. Sebuah permintaan dapat melampaui batas ini meskipun memenuhi batas eksplisit.

Permintaan yang melampaui batas internal mengembalikan error 400 dengan pesan `Schema is too complex for compilation.` Error ini berarti kompleksitas gabungan skema Anda melebihi apa yang dapat dikompilasi secara efisien. Sebagai batas akhir, API juga menerapkan **batas waktu kompilasi 180 detik**. Skema yang lolos pemeriksaan eksplisit tetapi menghasilkan hasil kompilasi yang sangat besar mungkin mencapainya. Untuk memperbaiki keduanya, [kurangi kompleksitas skema Anda](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting#tips-for-reducing-schema-complexity).

## Kompilasi skema

API mengompilasi skema output JSON sebelum Claude berjalan, yang dapat menambah latensi untuk skema yang besar. Kompilasi terjadi setelah setiap perubahan pada skema, termasuk pada `description`, dan dapat terjadi lagi dengan skema yang sama.

Permintaan dengan skema output JSON dapat mengembalikan salah satu error berikut sebelum Claude berjalan:

* **429 `rate_limit_error`** dengan kode error `schema_compilation_rate_limit_exceeded`. Organisasi Anda telah menghabiskan jatah waktu kompilasinya, misalnya dengan mengirimkan banyak skema yang berbeda. Skema yang pernah dikompilasi sebelumnya kemudian juga dapat mendapatkan error ini. Coba lagi nanti, atau kirimkan lebih sedikit skema yang berbeda. Pada Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, kasus ini mengembalikan error 529.
* **529 `overloaded_error`** ketika API sedang sibuk mengompilasi skema. Coba lagi nanti.

Dalam sebuah batch, API mencoba ulang permintaan hingga batch tersebut kedaluwarsa.

Permintaan berikut lebih mungkin mendapatkan error ini, bahkan dengan satu skema. Kirimkan dengan lebih lambat:

* Permintaan pada Claude Models on Google Cloud (Google managed) atau Amazon Bedrock
* Permintaan dari organisasi yang mengaktifkan [kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness)
* Permintaan dalam workspace dengan [kunci enkripsi yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/cmek)

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Pemecahan masalah output terstruktur" icon="wrench" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting">
    Perbaiki JSON yang terpotong, kesalahan skema, dan nilai yang tidak terduga.
  </Card>

  <Card title="Helper SDK untuk output terstruktur" icon="terminal" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/sdk-helpers">
    Cara SDK mentransformasi skema, serta opsi untuk Java, PHP, dan Ruby.
  </Card>
</CardGroup>
