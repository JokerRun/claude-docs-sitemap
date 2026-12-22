---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: c8b9f427fa09b1fa4146e9e612fd2a91f1985dd4669338f22057760d2735a1ee
---

---
title: Aturan skema output terstruktur
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules
description: Fitur JSON Schema yang didukung output terstruktur, urutan properti, batas kompleksitas, dan caching skema.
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

## Batasan JSON Schema

Output terstruktur mendukung JSON Schema standar dengan beberapa batasan. Output JSON dan [penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use) berbagi batasan-batasan ini.

### Fitur yang didukung

Anda dapat menggunakan fitur-fitur berikut dalam skema:

* Semua tipe dasar: object, array, string, integer, number, boolean, null
* `enum` dan `const` (hanya string, angka, boolean, atau null), dengan [catatan tentang kapitalisasi](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting#enum-value-casing)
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

Pada model yang lebih baru dari Claude 5.5, [lebih banyak kata kunci yang mengembalikan error](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/later-models#schema-keywords).

API menerima `minLength` dan `maxLength` tetapi tidak menerapkannya, jadi periksa panjang string dalam kode Anda sendiri.

API juga menerima referensi ke skema root (`"$ref": "#"`) di luar `$defs` dan `definitions`. Pada Claude 5.5 dan model sebelumnya, Claude tidak dapat menyarangkan nilai di sana, sehingga output memiliki nilai yang kosong atau tidak valid, tanpa error. Untuk mengembalikan struktur pohon, gunakan array datar yang setiap itemnya menyebutkan induknya.

Sebagian besar helper SDK dapat [mentransformasi skema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/sdk-helpers#how-sdk-transformation-works) yang menggunakan batasan yang tidak didukung.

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

Bagian ini menjelaskan Claude 5.5 dan model sebelumnya. Untuk model yang lebih baru, lihat [Respons](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/later-models#responses) di Output terstruktur pada model yang lebih baru.

Claude menulis properti sesuai urutan yang dicantumkan dalam skema Anda, baik properti tersebut wajib maupun opsional. Claude dapat melewati properti opsional, dan tidak dapat kembali ke properti tersebut setelah menulis properti yang muncul setelahnya.

Dalam skema ini, `notes` yang opsional muncul sebelum properti wajib:

```json
{
  "type": "object",
  "properties": {
    "notes": { "type": "string" },
    "name": { "type": "string" },
    "email": { "type": "string" },
    "age": { "type": "integer" }
  },
  "required": ["name", "email"],
  "additionalProperties": false
}
```

Jika Claude memulai dengan `name`, output tidak dapat menyertakan `notes`, bahkan ketika input Anda memiliki nilai untuknya. Permintaan tetap berhasil:

```json
{
  "name": "John Smith",
  "email": "john@example.com",
  "age": 35
}
```

Untuk menghindari nilai yang hilang, tandai semua properti sebagai wajib, dan izinkan `null` untuk nilai yang mungkin tidak ada dalam input Anda. Jika Anda tetap menggunakan properti opsional, cantumkan setelah properti wajib.

## Batas kompleksitas skema

Output terstruktur bekerja dengan mengompilasi skema JSON Anda menjadi sebuah “grammar” (tata bahasa). Skema yang lebih kompleks menghasilkan grammar yang lebih besar dan membutuhkan waktu kompilasi lebih lama. Untuk mencegah waktu kompilasi yang berlebihan, API menerapkan beberapa batas kompleksitas.

### Batas eksplisit

Batas berikut berlaku untuk Claude 5.5 dan model sebelumnya. Pada model yang lebih baru, satu-satunya batas kompleksitas adalah 256 alat ketat per permintaan dan [batas internal tambahan](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#additional-internal-limits).

| Batas | Nilai | Deskripsi |
| ----- | ----- | ----- |
| Alat ketat per permintaan | 20 | Jumlah maksimum alat dengan `strict: true`. Alat yang tidak ketat tidak dihitung dalam batas ini. |
| Parameter opsional | 24 | Total parameter opsional di seluruh skema alat ketat dan skema output JSON. Setiap parameter yang tidak tercantum dalam `required` dihitung dalam batas ini. |
| Parameter dengan tipe union | 16 | Total parameter yang menggunakan `anyOf` atau array tipe (misalnya, `"type": ["string", "null"]`) di seluruh skema ketat. Parameter ini sangat mahal karena menimbulkan biaya kompilasi eksponensial. |

Batas-batas ini berlaku untuk total gabungan di seluruh skema ketat dalam satu permintaan. Misalnya, empat alat ketat yang masing-masing memiliki enam parameter opsional mencapai batas 24 parameter, meskipun tidak ada satu alat pun yang tampak kompleks.

### Batas internal tambahan

Batas internal tambahan berlaku untuk ukuran grammar yang dikompilasi. Fitur seperti parameter opsional, tipe union, objek bertingkat, dan jumlah alat saling berinteraksi dengan cara yang dapat membuat grammar yang dikompilasi menjadi sangat besar secara tidak proporsional. Sebuah permintaan dapat melampaui batas ini meskipun memenuhi setiap batas eksplisit.

Permintaan yang melampaui batas internal mengembalikan error 400 dengan pesan `Schema is too complex for compilation.` Error ini berarti kompleksitas gabungan skema Anda melebihi apa yang dapat dikompilasi secara efisien. Sebagai batas akhir, API juga menerapkan **batas waktu kompilasi 180 detik**. Skema yang lolos semua pemeriksaan eksplisit tetapi menghasilkan grammar terkompilasi yang sangat besar mungkin mencapainya. Untuk memperbaiki keduanya, [kurangi kompleksitas skema Anda](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting#tips-for-reducing-schema-complexity).

## Kompilasi dan caching grammar

Bagian ini menjelaskan Claude 5.5 dan model sebelumnya. Untuk model yang lebih baru, lihat [Kompilasi skema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/later-models#schema-compilation) di Output terstruktur pada model yang lebih baru.

API mengompilasi setiap skema menjadi grammar dan menyimpannya dalam cache:

* **Latensi permintaan pertama:** Pertama kali Anda menggunakan skema tertentu, terdapat latensi tambahan selama grammar dikompilasi.
* **Caching otomatis:** Grammar yang telah dikompilasi disimpan dalam cache selama 24 jam sejak penggunaan terakhir, sehingga permintaan berikutnya jauh lebih cepat.
* **Invalidasi cache:** Mengubah struktur skema JSON akan menginvalidasi cache grammar. Ketika sebuah permintaan menggunakan output terstruktur dan penggunaan alat sekaligus, mengubah kumpulan alatnya juga akan menginvalidasinya. Mengubah hanya field `description` tidak menginvalidasinya.
* **Status grammar:** Status grammar direset di antara bagian, sehingga [pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking) tetap bebas dari skema.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Pemecahan masalah output terstruktur" icon="wrench" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting">
    Perbaiki error skema dan output yang tidak sesuai dengan skema Anda.
  </Card>

  <Card title="Helper SDK untuk output terstruktur" icon="terminal" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/sdk-helpers">
    Cara SDK mentransformasi skema, serta opsi untuk Java, PHP, dan Ruby.
  </Card>
</CardGroup>
