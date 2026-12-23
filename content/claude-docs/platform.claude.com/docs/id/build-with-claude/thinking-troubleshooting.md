---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 9efd52ac1126c69b403fa46e4a2cd92c63d06a71935601f5d9d1a643a5ef888e
---

---
title: Pemecahan masalah pemikiran
url: https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting
description: Perbaiki blok pemikiran yang kosong atau hilang, jawaban yang terpotong, cache hit yang hilang, dan error terkait blok pemikiran.
featureMetadata:
  status: stable
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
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

## Field thinking kosong

Atur `display` ke `"summarized"` di `thinking`. Banyak model secara default menggunakan `"omitted"`, yang mengembalikan blok pemikiran dengan signature dan tanpa teks. [Default display berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#display-defaults-by-model), dalam Konfigurasi pemikiran, mencantumkan model-model tersebut. Dengan `"titles"`, hanya permintaan streaming yang mendapatkan [judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/titles), dan tidak setiap blok mendapatkannya.

Dengan `"summarized"`, Claude Opus 5.6 dan Claude Sonnet 5.6 tetap dapat [mengembalikan blok kosong](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#missing-summary), bahkan dalam respons yang berakhir secara normal. Periksa alasan berhenti untuk melihat apakah [penolakan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback) atau [batas output](https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting#stopped-at-max-tokens) yang memotong penalaran tersebut.

Blok kosong tetap valid jika memiliki signature. Kirim kembali blok tersebut seperti blok lainnya.

## Teks pemikiran datang terlambat dalam stream

Biarkan stream tetap terbuka. Pada Claude Opus 5.6 dan Claude Sonnet 5.6, [setiap ringkasan tiba setelah penalaran berakhir](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream), dan tidak ada pengaturan permintaan yang dapat mengubah hal tersebut. Untuk menampilkan progres saat Claude berpikir, stream [perkiraan jumlah token](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#showing-progress), yang masih dalam beta. Untuk menampilkan apa yang sedang dikerjakan Claude, minta [judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/titles), yang juga masih dalam beta, sebagai pengganti ringkasan.

## Stream mengalami timeout saat Claude berpikir

Setel ulang timer klien atau proxy Anda pada setiap event, atau naikkan timeout-nya. [Menghindari timeout saat Claude berpikir](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#avoiding-timeouts), dalam Blok pemikiran, berisi langkah-langkahnya.

## Kode gagal pada blok konten pertama

Pilih blok berdasarkan `type` dan baca jawaban dari blok `text`. Respons yang menyertakan pemikiran dimulai dengan blok `thinking`, sehingga `content[0]` tidak memiliki field `text`.

## Beberapa respons tidak memiliki blok pemikiran

Naikkan [effort](https://platform.claude.com/docs/id/build-with-claude/effort) jika permintaan tersebut memerlukan lebih banyak penalaran. Periksa penyebab berikut, dimulai dari yang paling mungkin:

* **Claude tidak perlu berpikir:** Dengan [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive), Claude melewati pemikiran pada permintaan yang dapat dijawabnya secara langsung. Tidak ada level effort yang menjamin adanya blok.
* **Model tidak berpikir secara default:** Pada beberapa model, pemikiran nonaktif hingga Anda mengatur `thinking`. [Tipe pemikiran berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#thinking-types-by-model), dalam Konfigurasi pemikiran, menunjukkan model mana saja.
* **Anda memaksakan pemanggilan alat:** Dengan `tool_choice` diatur ke `any` atau alat bernama, respons dimulai dengan pemanggilan tersebut. Gunakan `auto` dan sebutkan dalam prompt kapan harus memanggil alat tersebut.
* **Pengaturan berubah selama loop alat:** API dapat membuang pemikiran untuk permintaan tersebut, tanpa error. Ubah pengaturan di antara giliran. [Perubahan selama satu giliran](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/tool-use#changes-during-a-turn), dalam Pemikiran dengan penggunaan alat, berisi aturannya.

## Agen diam di antara pemanggilan alat

Tampilkan [pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates). Pada model yang menulisnya, catatan di antara pemanggilan alat dikembalikan sebagai blok pemikiran, yang kosong secara default.

## Biaya naik setelah beralih model

Turunkan effort dan bandingkan `usage.output_tokens_details.thinking_tokens` sebelum dan sesudahnya. Model Claude 5 dan yang lebih baru berpikir secara default, dan pemikiran ditagih sebagai output. Kode dari model yang pemikirannya nonaktif secara default akan membayar pemikiran pada model-model ini.

## Respons berhenti sebelum jawaban selesai

Naikkan `max_tokens` jika permintaan tersebut memerlukan penalaran, atau turunkan effort jika tidak. `stop_reason` bernilai `max_tokens` berarti pemikiran dan teks bersama-sama mencapai batas. Batas yang cukup untuk jawaban saja sering kali terlalu kecil begitu Claude berpikir tentang permintaan yang sulit.

Saat pemikiran menggunakan seluruh `max_tokens`, [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption) memungkinkan Claude melanjutkan penalaran yang sama dalam permintaan lain.

## SDK menolak nilai `max_tokens` yang besar

Stream permintaan tersebut dan kumpulkan pesan akhir dengan helper SDK. SDK dapat menolak permintaan yang dapat berjalan lebih dari 10 menit tanpa streaming. [Permintaan panjang](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#long-requests) berisi ambang batas untuk setiap SDK.

## Cache hit menurun setelah perubahan pengaturan

Jaga agar `thinking.type` dan effort tingkat atas tetap sama untuk seluruh percakapan. Keduanya merupakan bagian dari prompt yang di-cache, sehingga perubahan dapat membuat konten yang di-cache tidak lagi cocok. Untuk mengubah effort di tengah jalan dan mempertahankan cache, gunakan [effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message).

## Token output lebih tinggi daripada teks yang terlihat

Baca `usage.output_tokens_details.thinking_tokens` untuk melihat porsi yang digunakan untuk pemikiran. Token output menghitung pemikiran secara penuh, sedangkan respons menampilkan ringkasan atau tidak menampilkan apa pun. [Harga pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/pricing#how-usage-is-counted) berisi contohnya.

## Claude menolak menulis penalarannya dalam jawaban

Baca ringkasan pemikiran alih-alih meminta penalaran dalam teks respons. Claude dapat menolak permintaan seperti itu, dengan `reasoning_extraction` sebagai `stop_details.category`. [Kategori penolakan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories) menjelaskan model mana yang melakukannya dan apa yang harus diminta.

## Error

Error tentang `"enabled"` ada di [Pemecahan masalah pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/troubleshooting), dan error tentang `"disabled"` dan `"between_tools"` ada di [Pemecahan masalah menonaktifkan pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off/troubleshooting). Untuk error yang menyertakan `The block is bound to a different conversation`, lihat [Perbaiki blok pemikiran yang terikat ke percakapan lain](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation).

Salah satu penyebab error tersebut adalah [pemanggilan alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools) yang sedang berjalan selama [compaction pada ambang batas token](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold) dan kemudian Anda edit atau hapus. Biarkan pemanggilan tersebut dan hasil terbarunya apa adanya di `messages` (csharp, go: `Messages`), dan kirimkan hasil-hasil berikutnya dalam blok baru. [Pemikiran yang dipertahankan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#preserved-thinking), dalam Alat asinkron dengan fitur lain, berisi aturannya.

Error-error ini merupakan respons 400 `invalid_request_error`.

### Blok pemikiran telah dimodifikasi

```text wrap
messages.{i}.content.{j}: `thinking` or `redacted_thinking` blocks in the latest assistant message cannot be modified. These blocks must remain as they were in the original response.
```

Sebuah blok pemikiran diedit, diurutkan ulang, atau dihapus dari rangkaian blok. Ini dapat terjadi di giliran asisten mana pun, meskipun pesan menyebutkan `latest`. Kirim kembali setiap giliran asisten persis seperti yang diterima, termasuk blok `redacted_thinking`.

### Signature tidak valid

```text wrap
messages.{i}.content.{j}: Invalid `signature` in `thinking` block
```

Signature terpotong, diubah, atau dikirim kosong. Simpan signature secara utuh. Saat Anda melakukan streaming, bangun pesan dengan helper SDK agar event `signature_delta` tetap disimpan.

### Signature hilang

```text wrap
messages.{i}.content.{j}.thinking.signature: Field required
```

Blok dibangun ulang tanpa signature-nya. Kirim kembali blok dari respons. Blok pemikiran tidak dapat ditulis secara manual.

### Blok pemikiran dalam pesan pengguna

```text wrap
messages.{i}.content: thinking blocks may only be in `assistant` messages
```

Sebuah blok pemikiran berada dalam pesan `user`. Pindahkan blok tersebut kembali ke pesan asisten asalnya.

### Breakpoint cache pada blok pemikiran

```text wrap
messages.{i}.content.{j}.thinking.cache_control: Extra inputs are not permitted
```

Sebuah blok pemikiran memiliki breakpoint cache. Letakkan `cache_control` pada blok yang lebih belakang. Pemikiran sebelumnya akan di-cache bersamanya.

### Permintaan diakhiri dengan pemikiran

```text wrap
messages.{i}: The final block in an assistant message cannot be `thinking`.
```

Permintaan diakhiri dengan pesan asisten yang blok terakhirnya adalah pemikiran, sering kali dari respons yang terpotong. Tambahkan pesan `user` setelahnya atau hapus pesan yang terpotong tersebut dan kirim ulang permintaan dengan `max_tokens` yang lebih tinggi.

### Pemikiran adaptif tidak didukung

```text wrap
adaptive thinking is not supported on this model
```

Model tersebut hanya memiliki pemikiran diperpanjang, yang sudah usang. Beralihlah ke model yang memiliki pemikiran adaptif atau gunakan [pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking) hingga Anda melakukannya.

### Anggaran dengan pemikiran adaptif

```text wrap
thinking.adaptive.budget_tokens: Extra inputs are not permitted
```

Pemikiran adaptif tidak menggunakan anggaran token. Hapus `budget_tokens` dan atur [effort](https://platform.claude.com/docs/id/build-with-claude/effort).

### Nilai display tidak diterima

```text wrap
thinking.{type}.display: Input should be 'summarized', 'omitted'
```

Nilai `display` tidak dikenal, atau bernilai `"updates"` dan permintaan tidak menyertakan beta. Kirim nilai yang tercantum, atau beta `thinking-display-updates-2026-08-18` untuk [pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates). Nilai `"titles"` memerlukan beta `thinking-display-titles-2026-12-01` untuk [judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/titles).

## Tips debugging

* **Lihat apakah Claude berpikir:** Cari blok `thinking` di `content` dan baca `usage.output_tokens_details.thinking_tokens`.
* **Baca penalarannya:** Kirim ulang permintaan dengan `display` diatur ke `"summarized"` untuk melihat di mana Claude salah membaca prompt.
* **Periksa model:** Baca `capabilities.thinking.types` dari [Models API](https://platform.claude.com/docs/id/models/overview#using-the-models-api) untuk melihat nilai mana yang diterimanya.
* **Minta bantuan:** Kirimkan kepada tim dukungan header `request-id` dari respons dan pesan error secara lengkap.

## Selengkapnya tentang pemikiran

<CardGroup cols={2}>
  <Card title="Pemikiran" icon="brain" href="https://platform.claude.com/docs/id/build-with-claude/thinking">
    Biarkan Claude bernalar melalui suatu masalah sebelum menjawab, dan pilih seberapa banyak penalaran tersebut yang Anda lihat.
  </Card>

  <Card title="Harga" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/thinking/pricing">
    Cara token pemikiran ditagih, di mana respons melaporkannya, dan cara membatasi biaya pemikiran.
  </Card>

  <Card title="FAQ" icon="help" href="https://platform.claude.com/docs/id/build-with-claude/thinking/faq">
    Jawaban singkat tentang apa yang ditampilkan pemikiran, berapa biayanya, dan apa yang harus disimpan dan dikirim kembali.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Konfigurasi pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration">
    Field `thinking`, apa yang dilakukan setiap model dengan setiap nilai, default display, dan batas yang berlaku dengan pemikiran.
  </Card>

  <Card title="Blok pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks">
    Blok pemikiran dan pemikiran yang disamarkan dalam respons, ringkasan dan signature-nya, cara di-stream, dan cara mengirimkannya kembali.
  </Card>

  <Card title="Pemikiran dengan penggunaan alat" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/tool-use">
    Cara kerja pemikiran dalam loop alat, dengan blok yang harus dikirim kembali, perubahan selama giliran, pilihan alat, dan di mana pemikiran muncul.
  </Card>

  <Card title="Konteks dan caching pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/context-and-caching">
    Blok pemikiran sebelumnya mana yang dipertahankan setiap model, bagaimana pemikiran dihitung terhadap jendela konteks, dan apa yang membatalkan cache prompt.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Streaming ringkasan pemikiran" icon="lightbulb" href="https://platform.claude.com/docs/id/build-with-claude/thinking/examples/streaming-thinking-summaries">
    Tampilkan ringkasan pemikiran Claude saat tiba, lalu jawabannya.
  </Card>

  <Card title="Membangun agen yang berpikir di seluruh panggilan alat" icon="graduation-cap" href="https://platform.claude.com/docs/id/build-with-claude/thinking/examples/think-with-tools-across-turns">
    Bangun agen inventaris kecil yang bernalar di antara pemanggilan alat dan mempertahankan penalarannya dari satu giliran ke giliran berikutnya.
  </Card>
</CardGroup>
