---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs/earlier-models
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: 1b8ac41fa97e43651b2455121b8a269f0054441d23d628ae7c7a081387131279
---

---
title: Output terstruktur pada Claude 5.5 dan sebelumnya
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs/earlier-models
description: Bagaimana respons, aturan skema, batas kompleksitas, dan caching skema berbeda untuk output terstruktur pada model Claude 5.5 dan yang lebih lama.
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

Halaman ini membahas Claude Mythos Preview dan setiap model dengan nomor versi 5.5 atau lebih rendah, seperti Claude Haiku 5.5 dan Claude Fable 5.2.

## Respons

Respons berbeda dalam hal-hal berikut:

* **Alasan berhenti:** Model-model ini tidak mengembalikan `schema_enforcement_failed`.
* **Nilai enum:** Kapitalisasi suatu nilai dapat berbeda dari skema Anda. Lihat [Kapitalisasi nilai enum](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/earlier-models#enum-value-casing).
* **Properti opsional:** Claude dapat [melewati properti opsional](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/earlier-models#property-ordering) yang dicantumkan skema Anda sebelum properti wajib, bahkan ketika input Anda memiliki nilai untuknya.
* **Streaming:** Output terstruktur di-stream dalam potongan yang lebih kecil dibandingkan pada model yang lebih baru.

### Kapitalisasi nilai enum

Bandingkan nilai enum tanpa memperhatikan huruf besar/kecil, dan hindari nilai enum yang hanya berbeda dalam kapitalisasi.

Output terstruktur tidak menjamin kapitalisasi nilai string `enum` dan `const`. Claude mungkin mengembalikan nilai yang berbeda dari skema Anda hanya dalam kapitalisasi, biasanya pada huruf pertama kata yang mengikuti spasi. Misalnya, dengan skema ini:

```json
{
  "type": "string",
  "enum": ["Conversation Topic 1", "Conversation Topic 2", "Conversation topic 3"]
}
```

Output mungkin berisi `"Conversation Topic 3"` (huruf kapital “T”) meskipun nilai persis tersebut tidak ada di enum. Respons selesai secara normal, tanpa error dan tanpa `stop_reason` khusus. Ini berlaku untuk output JSON maupun penggunaan alat ketat.

### Urutan properti

Claude menulis properti sesuai urutan yang dicantumkan skema Anda, baik properti tersebut wajib maupun opsional. Claude dapat melewati properti opsional, dan tidak dapat kembali ke properti tersebut setelah menulis properti berikutnya.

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

Untuk menghindari nilai yang hilang, tandai semua properti sebagai wajib, dan izinkan `null` untuk nilai yang mungkin tidak ada di input Anda. Setiap properti yang mengizinkan `null` dihitung terhadap [batas tipe union](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/earlier-models#complexity-limits). Jika Anda mempertahankan properti opsional, cantumkan setelah properti wajib.

## Aturan skema

[Batasan JSON Schema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#json-schema-limitations) berlaku, dengan perbedaan berikut:

* **Kata kunci nonstandar:** Model-model ini menerima sebagian besar [kata kunci yang bukan bagian dari JSON Schema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#schema-keywords), seperti `nullable` milik OpenAPI. Jangan mengandalkannya, karena model yang lebih baru mengembalikan error.
* **Nilai enum:** Output dapat berbeda dari nilai `enum` atau `const` dalam hal [kapitalisasi](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/earlier-models#enum-value-casing).
* **Referensi ke skema root:** API menerima `"$ref": "#"` di luar `$defs` dan `definitions`, tetapi Claude tidak dapat menyarangkan nilai di sana. Output memiliki nilai kosong atau tidak valid, tanpa error.

### Batas kompleksitas

Batas-batas ini berlaku bersama dengan [batas internal tambahan](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#additional-internal-limits):

| Batas | Nilai | Deskripsi |
| ----- | ----- | ----- |
| Alat ketat per permintaan | 20 | Jumlah maksimum alat dengan `strict: true`. Alat yang tidak ketat tidak dihitung terhadap batas ini. |
| Parameter opsional | 24 | Total parameter opsional di semua skema alat ketat dan skema output JSON. Setiap parameter yang tidak tercantum di `required` dihitung terhadap batas ini. |
| Parameter dengan tipe union | 16 | Total parameter yang menggunakan `anyOf` atau array tipe (misalnya, `"type": ["string", "null"]`) di semua skema ketat. Parameter ini sangat mahal karena menimbulkan biaya kompilasi eksponensial. |

Batas-batas ini berlaku untuk total gabungan di semua skema ketat dalam satu permintaan. Misalnya, empat alat ketat dengan masing-masing enam parameter opsional mencapai batas 24 parameter, meskipun tidak ada satu alat pun yang tampak kompleks.

Jika permintaan mencapai batas parameter opsional atau mengembalikan `Schema is too complex for compilation.`, jadikan parameter `required` jika memungkinkan. Setiap parameter opsional kira-kira menggandakan sebagian ruang state grammar. Jika suatu parameter selalu memiliki nilai default yang wajar, pertimbangkan untuk menjadikannya wajib dan meminta Claude memberikan nilai default tersebut secara eksplisit. Untuk cara lain menyederhanakan skema, lihat [Skema terlalu kompleks](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting#tips-for-reducing-schema-complexity).

## Kompilasi dan caching grammar

API mengompilasi setiap skema menjadi grammar dan menyimpannya dalam cache:

* **Latensi permintaan pertama:** Pertama kali Anda menggunakan skema tertentu, ada latensi tambahan saat grammar dikompilasi.
* **Caching otomatis:** Grammar yang telah dikompilasi disimpan dalam cache selama 24 jam sejak penggunaan terakhir, sehingga permintaan berikutnya jauh lebih cepat.
* **Invalidasi cache:** Mengubah struktur skema JSON akan menginvalidasi cache grammar. Ketika permintaan menggunakan output terstruktur dan penggunaan alat sekaligus, mengubah kumpulan alatnya juga akan menginvalidasinya. Mengubah hanya field `description` tidak menginvalidasinya.
* **State grammar:** State grammar direset di antara bagian, sehingga [pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking) tetap bebas dari skema.

## Alias dan fallback

Permintaan dengan skema berpindah dari salah satu model ini ke model yang lebih baru hanya jika Anda menyebutkan model yang lebih baru tersebut di `model` atau di entri `fallbacks` (lihat [Fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback)). Alias model atau `fallbacks: "default"` tidak memindahkannya.

## Bagian khusus model yang lebih baru

Halaman dan bagian berikut hanya menjelaskan model yang lebih baru dari Claude 5.5:

* [Streaming output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs#streaming-structured-outputs), serta catatan tentang kutipan dengan pencarian web di [Output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs#feature-compatibility)
* [Panggilan alat ketat hilang atau terpotong](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting#a-strict-tool-call-is-missing-or-cut-off) di Pemecahan masalah output terstruktur, kecuali saran untuk menjalankan alat hanya pada `tool_use`
* Catatan di [JSON terpotong](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting#the-json-is-cut-off) tentang menyisakan ruang untuk dua kali lipat output, tentang output yang tidak dikembalikan oleh respons, dan tentang berhenti sebelum batas
* [Ketika pemanggilan tidak sesuai](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use#when-a-call-does-not-match) dan [Streaming pemanggilan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use#streaming-strict-tool-calls) di Penggunaan alat ketat. Peringatan di sana tentang kapan menjalankan panggilan alat berlaku untuk semua model.
* Catatan tentang input alat ketat di [Streaming pesan](https://platform.claude.com/docs/id/build-with-claude/streaming#input-json-delta) dan [Streaming alat fine-grained](https://platform.claude.com/docs/id/agents-and-tools/tool-use/fine-grained-tool-streaming)
* Urutan properti di [Urutan properti](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#property-ordering), serta [Kompilasi skema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#schema-compilation) di Aturan skema output terstruktur, kecuali error 429, yang berlaku untuk semua model

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Output terstruktur" icon="book" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs">
    Apa itu output terstruktur, kapan menggunakannya, dan permintaan pertama.
  </Card>

  <Card title="Panduan migrasi" icon="list" href="https://platform.claude.com/docs/id/about-claude/models/migration-guide">
    Beralih ke model Claude lain.
  </Card>
</CardGroup>
