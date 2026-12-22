---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs/later-models
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: ec877cdcdd04064216461c79fbd9c48081f01071240097a359abaf6aecb7ce7a
---

---
title: Output terstruktur pada model yang lebih baru
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs/later-models
description: Bagaimana skema, streaming, penghentian dini, dan penagihan berbeda untuk output terstruktur pada model yang lebih baru dari Claude 5.5.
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

Halaman ini menjelaskan model yang lebih baru dari Claude 5.5. Model yang lebih baru memiliki nomor versi di atas 5.5. Semua model lainnya, seperti Claude Fable 5.2 dan Claude Mythos Preview, adalah model yang lebih awal. Jika halaman output terstruktur lain menjelaskan bagaimana grammar menegakkan skema, penjelasan tersebut berlaku untuk Claude 5.5 dan model yang lebih awal.

Permintaan dengan skema berjalan pada model yang lebih baru hanya jika Anda menyebutkan model tersebut di `model` atau dalam entri `fallbacks` (lihat [Fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback)). Alias model atau `fallbacks: "default"` tidak memindahkannya ke sana dari model yang lebih awal.

## Respons

Rencanakan untuk perbedaan berikut dalam respons:

* **Output mungkin tidak pernah cocok:** Respons kemudian dapat berhenti dengan `stop_reason: "schema_enforcement_failed"`. Lihat [Menangani output yang tidak pernah cocok dengan skema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/output-that-never-matches).
* **Nilai yang hilang:** Claude mungkin mengarang sebuah nilai. Jika input Anda mungkin tidak memiliki nilai tersebut, tetap jadikan properti tersebut wajib dan izinkan `null`. Claude mungkin melewatkan properti opsional, bahkan ketika input Anda memiliki nilai untuk properti tersebut.
* **Array pendek:** Dalam output JSON, sebuah array mungkin berhenti setelah item pertamanya. Hal ini dapat terjadi ketika properti terakhir dari setiap item adalah teks bebas yang panjang, seperti catatan. Jadikan properti tersebut wajib, dengan mengizinkan `null` jika input Anda mungkin tidak memilikinya, dan cantumkan properti wajib yang pendek setelahnya.
* **Alat server:** Baca JSON dari blok `text` terakhir. Blok sebelumnya dapat berisi JSON atau teks yang ditulis Claude di sekitar pemanggilan alat, seperti pencarian web. Helper parse Python dan TypeScript membaca blok `text` pertama, jadi panggil `client.messages.create()` untuk permintaan ini.
* **Kutipan pencarian web:** Permintaan berhasil, tetapi JSON tidak membawa kutipan.
* **Nilai enum:** Nilai `enum` dan `const` cocok persis dengan skema Anda.
* **Urutan properti:** Baca nilai berdasarkan kunci, bukan berdasarkan posisi. Properti wajib dalam output JSON mempertahankan urutan `properties` pada skema Anda. Pada sebagian besar skema, properti opsional dapat muncul di posisi mana pun. Dalam input alat ketat, properti dapat muncul dalam urutan apa pun.

## Penghentian dini

Kasus-kasus berikut dapat mengakhiri respons lebih awal:

* **Batas token:** Sisakan ruang untuk sekitar dua kali output yang Anda harapkan, termasuk pemikiran. Output yang tidak dikembalikan oleh respons dapat dihitung terhadap `max_tokens`, sehingga `content` dapat pendek atau kosong. Respons dapat berhenti dengan `max_tokens` sebelum mencapai batas.
* **Stop sequence:** Stop sequence mengakhiri JSON lebih awal hanya di tempat di mana skema Anda mengizinkan teks tersebut, seperti di dalam string. Di tempat lain, hal itu dihitung sebagai output yang tidak cocok.
* **Pemanggilan alat yang terpotong:** Jalankan alat hanya ketika alasan berhenti adalah `tool_use`. Pada penghentian dini, pemanggilan alat ketat yang tidak cocok akan dihilangkan, beserta pemanggilan setelahnya. Pada stream, bloknya dapat tetap terbuka. Pada stop sequence, penolakan, atau batas jendela konteks, respons dapat mempertahankan pemanggilan yang terpotong jika cocok. Nilai di dalamnya dapat tidak lengkap.

## Streaming

Output terstruktur di-stream dalam potongan yang lebih besar, dan ukurannya mungkin berubah. Selama jeda panjang, API mengirimkan [event `ping`](https://platform.claude.com/docs/id/build-with-claude/streaming#ping-events). Event ini dapat berjarak 30 detik, jadi atur idle timeout lebih tinggi dari itu.

* **Output JSON** tiba satu kunci dan nilai pada satu waktu. Setelah 200 byte pertamanya, nilai string yang panjang biasanya tiba kata demi kata.
* **Input alat ketat** dapat tiba sekaligus di akhir pemanggilan atau satu parameter pada satu waktu. Lihat [Streaming pemanggilan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use#streaming-strict-tool-calls).

Dalam output JSON, nilai-nilai berikut dapat tiba sekaligus:

* Daftar string atau angka
* String dengan `enum`, `const`, `format`, atau `pattern`
* String panjang apa pun pada Claude Models on Google Cloud (Google managed) atau Amazon Bedrock

Stream dapat berakhir tanpa output yang cocok, jadi periksa alasan berhenti dalam event `message_delta` sebelum Anda menggunakan output.

## Kata kunci skema

[Fitur yang tidak didukung](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#unsupported-features) berlaku untuk semua model. Pada model yang lebih baru, sebagian besar kata kunci yang bukan bagian dari JSON Schema juga mengembalikan error 400 yang menyebutkan kata kunci tersebut:

* **Contoh:** `nullable` milik OpenAPI dan `x-order` kustom.
* **Sumber:** `json_schema_extra` milik Pydantic, `.meta()` milik Zod, `.configure()` milik ArkType, atau skema server MCP yang Anda kirim sebagai alat ketat. Helper Python dan TypeScript untuk output JSON memindahkan kata kunci ini ke `description`. Alat ketat dan skema mentah mempertahankannya, jadi hapus kata kunci tersebut di sana.
* **Sebagai pengganti `nullable`:** Gunakan daftar tipe dengan `null`, seperti `"type": ["string", "null"]`. Jika skema memiliki `enum`, `const`, atau `allOf`, jadikan skema itu sebagai satu cabang dari `anyOf` dan jadikan `{"type": "null"}` sebagai cabang lainnya.

Kata kunci berikut mengembalikan error 400 hanya pada objek atau di samping `anyOf` atau `$ref`. Di tempat lain, API menerimanya tetapi tidak menegakkannya:

* `example`
* `ge`, `gt`, `le`, dan `lt` milik Pydantic
* `multiple_of`, `max_digits`, dan `decimal_places` milik Pydantic

[Batas eksplisit](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#explicit-limits) pada kompleksitas skema juga berbeda.

## Kompilasi skema

API mengompilasi skema output JSON, yang menambah latensi. Kompilasi terjadi setelah setiap perubahan pada skema, termasuk `description`, dan dapat terjadi lagi dengan skema yang sama.

Permintaan dengan skema output JSON dapat mengembalikan salah satu error berikut sebelum Claude berjalan:

* **429 `rate_limit_error`** dengan kode error `schema_compilation_rate_limit_exceeded`. Organisasi Anda telah menghabiskan jatah waktu kompilasinya, misalnya dengan mengirim banyak skema yang berbeda. Skema yang telah dikompilasi sebelumnya kemudian juga dapat mendapatkan error ini. Coba lagi nanti, atau kirim lebih sedikit skema yang berbeda. Pada Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, kasus ini mengembalikan error 529.
* **529 `overloaded_error`** saat API sedang sibuk mengompilasi skema. Coba lagi nanti.

Dalam batch, API mencoba ulang permintaan hingga batch kedaluwarsa.

Permintaan berikut lebih mungkin mendapatkan error ini, bahkan dengan satu skema. Kirim permintaan tersebut dengan lebih lambat:

* Permintaan pada Claude Models on Google Cloud (Google managed) atau Amazon Bedrock
* Permintaan dari organisasi dengan [kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness) yang diaktifkan
* Permintaan dalam workspace dengan [kunci enkripsi yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/cmek)

## Penagihan

Rencanakan untuk biaya berikut:

* Anda dapat ditagih untuk output yang tidak dikembalikan oleh respons.
* Dengan output JSON, teks biasa yang ditulis Claude sebelum JSON atau pemanggilan alat tidak dikembalikan sebagai teks, dan dihitung sebagai token output.
* Anda ditagih untuk respons yang berhenti dengan `schema_enforcement_failed`, dan respons tersebut melaporkan `usage`, termasuk dalam batch.
* [Prompt sistem tambahan](https://platform.claude.com/docs/id/build-with-claude/structured-outputs#prompt-modification-and-token-costs) untuk output JSON biasanya juga mencantumkan kunci-kunci skema Anda.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Menangani output yang tidak pernah cocok dengan skema" icon="triangle-alert" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/output-that-never-matches">
    Deteksi alasan berhenti dan lakukan pemulihan.
  </Card>

  <Card title="Aturan skema output terstruktur" icon="check" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules">
    Fitur JSON Schema yang didukung, urutan properti, batas kompleksitas, dan caching.
  </Card>
</CardGroup>
