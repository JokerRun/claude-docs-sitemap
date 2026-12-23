---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: cf51b9f48ee314ee3ebeda3f2c561f591f92c872efe1b14118f63338601399c2
---

---
title: Pemecahan masalah output terstruktur
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting
description: Perbaiki respons yang tidak cocok dengan skema Anda, nilai yang tidak terduga, dan kesalahan skema.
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

Output terstruktur menjamin kepatuhan terhadap skema dalam sebagian besar kasus. Parsing output JSON hanya ketika `stop_reason` bernilai `end_turn`, dan input alat ketat hanya ketika bernilai `tool_use`. Dengan alasan berhenti lainnya, output mungkin tidak cocok dengan skema Anda.

## JSON terpotong

Coba lagi dengan nilai `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) yang lebih tinggi untuk mendapatkan output terstruktur yang lengkap. Sisakan ruang untuk pemikiran maupun JSON: token pemikiran dihitung terhadap batas tersebut, dan [pemikiran aktif secara default untuk banyak model](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#thinking-types-by-model).

Respons yang mencapai batas memiliki `stop_reason: "max_tokens"`. Output-nya mungkin tidak lengkap dan tidak cocok dengan skema Anda.

Pada model yang lebih baru dari Claude 5.5, respons dapat berhenti sebelum mencapai batas. Lihat [Penghentian dini](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/later-models#early-stops) di Output terstruktur pada model yang lebih baru.

## Alasan berhenti adalah `schema_enforcement_failed`

Buang respons tersebut, dan jangan jalankan pemanggilan alatnya. Hanya model yang lebih baru dari Claude 5.5 yang mengembalikan alasan berhenti ini. Untuk langkah lengkapnya, lihat [Menangani output yang tidak pernah cocok dengan skema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/output-that-never-matches).

## Permintaan mengembalikan kesalahan 429 atau 529 sebelum Claude berjalan

Coba lagi nanti. Model yang lebih baru dari Claude 5.5 dapat mengembalikan kesalahan ini saat API mengompilasi skema output JSON. Untuk penyebabnya, lihat [Kompilasi skema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/later-models#schema-compilation) di Output terstruktur pada model yang lebih baru.

## Claude menolak permintaan

Jika sebuah properti meminta pemikiran model atau penalaran langkah demi langkah, mintalah penjelasan singkat sebagai gantinya. Properti seperti itu dapat menyebabkan penolakan `reasoning_extraction`. Untuk detailnya, lihat [Ekstraksi penalaran](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction) di Kategori penolakan.

Claude mempertahankan properti keamanan dan kebermanfaatannya dengan output terstruktur. Jika Claude menolak permintaan karena alasan keamanan:

* Respons memiliki kode status 200 dan `stop_reason: "refusal"`.
* Anda ditagih untuk token yang dihasilkan.
* Output mungkin tidak cocok dengan skema Anda, karena pesan penolakan lebih diutamakan daripada batasan skema.

## Nilai enum memiliki kapitalisasi yang berbeda

Bagian ini menjelaskan Claude 5.5 dan model sebelumnya. Pada model yang lebih baru, nilai [cocok persis dengan skema Anda](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/later-models#responses).

Bandingkan nilai enum tanpa membedakan huruf besar-kecil, dan hindari nilai enum yang hanya berbeda dalam kapitalisasi.

Output terstruktur tidak menjamin kapitalisasi nilai string `enum` dan `const`. Claude mungkin mengembalikan nilai yang berbeda dari skema Anda hanya dalam kapitalisasi, biasanya pada huruf pertama kata yang mengikuti spasi. Misalnya, dengan skema ini:

```json
{
  "type": "string",
  "enum": ["Conversation Topic 1", "Conversation Topic 2", "Conversation topic 3"]
}
```

Output mungkin berisi `"Conversation Topic 3"` (“T” kapital) meskipun nilai persis tersebut tidak ada dalam enum. Respons selesai secara normal, tanpa kesalahan dan tanpa `stop_reason` khusus. Ini berlaku untuk output JSON maupun penggunaan alat ketat.

## Sebuah field dikembalikan sebagai objek kosong

Cantumkan kunci objek tersebut, atau gunakan array jika Anda tidak mengetahuinya. Lihat [Objek dengan kunci arbitrer](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#objects-with-arbitrary-keys) di Aturan skema output terstruktur.

## API menolak skema dengan kesalahan 400

Hapus [fitur yang tidak didukung](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#unsupported-features) dari skema Anda. Pada model yang lebih baru dari Claude 5.5, hapus juga [kata kunci yang disebutkan oleh kesalahan](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/later-models#schema-keywords). Sebagian besar helper SDK dapat [mentransformasi skema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/sdk-helpers#how-sdk-transformation-works) yang menggunakan batasan yang tidak didukung.

## Skema terlalu kompleks

Jika permintaan mencapai [batas kompleksitas](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#schema-complexity-limits) atau mengembalikan `Schema is too complex for compilation.`, coba strategi berikut secara berurutan (saran tentang parameter opsional menjelaskan Claude 5.5 dan model sebelumnya):

1. **Tandai hanya alat penting sebagai ketat.** Jika Anda memiliki banyak alat, khususkan penggunaan alat ketat untuk alat yang pelanggaran skemanya menimbulkan masalah nyata, dan andalkan kepatuhan alami Claude untuk alat yang lebih sederhana.
2. **Kurangi parameter opsional.** Jadikan parameter `required` jika memungkinkan. Setiap parameter opsional kira-kira menggandakan sebagian ruang state grammar. Jika sebuah parameter selalu memiliki nilai default yang wajar, pertimbangkan untuk menjadikannya wajib dan meminta Claude memberikan nilai default tersebut secara eksplisit.
3. **Sederhanakan struktur bersarang.** Objek yang bersarang dalam dengan field opsional memperbesar kompleksitas. Ratakan struktur jika memungkinkan.
4. **Pisahkan menjadi beberapa permintaan.** Jika Anda memiliki banyak alat ketat, pertimbangkan untuk membaginya ke beberapa permintaan atau subagen terpisah.

Untuk masalah yang terus berlanjut dengan skema yang valid, [hubungi dukungan](https://support.claude.com/en/articles/9015913-how-to-get-support) dengan menyertakan definisi skema Anda.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Aturan skema output terstruktur" icon="check" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules">
    Fitur JSON Schema yang didukung, urutan properti, batas kompleksitas, dan caching.
  </Card>

  <Card title="Output terstruktur" icon="book" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs">
    Apa itu output terstruktur, kapan menggunakannya, dan permintaan pertama.
  </Card>
</CardGroup>
