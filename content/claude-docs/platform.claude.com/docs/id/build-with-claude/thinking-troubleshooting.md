---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 2ab787203ad579fd6d89f8d5f2674a61064c4148fe72a08ce22034e3e50d1730
---

---
title: Pemecahan masalah thinking
url: https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting
description: "Diagnosis dan perbaiki kegagalan thinking: error 400 konfigurasi, blok thinking kosong atau hilang, penghentian max_tokens, dan cache miss."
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

<Note>
  Untuk mempelajari bagaimana “zero data retention” (retensi data nol), atau ZDR, berlaku untuk fitur ini, lihat [API dan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention).
</Note>

Halaman ini membahas kegagalan saat mengonfigurasi thinking atau melakukan round-trip blok thinking (mengirim kembali blok thinking yang dikembalikan dalam permintaan berikutnya). Bagian pertama memetakan setiap model ke konfigurasi thinking yang didukungnya dan yang ditolaknya. Setiap bagian setelahnya dimulai dari gejala yang Anda amati, sehingga Anda dapat mencocokkan pesan error atau respons yang tidak terduga langsung dengan penyebab dan perbaikannya. Untuk mempelajari cara kerja thinking, lihat ikhtisar [Pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking).

## Dukungan thinking, default, dan konfigurasi yang ditolak per model

Sebagian besar error konfigurasi thinking adalah ketidakcocokan antara nilai `thinking.type` dalam permintaan dan apa yang didukung model. Pada sebagian besar model, thinking berjalan sebagai `thinking: {type: "adaptive"}`, dan banyak model mengaktifkannya secara default. Beberapa model yang lebih lama justru menggunakan [“extended thinking” (pemikiran diperpanjang)](https://platform.claude.com/docs/id/build-with-claude/extended-thinking), mode manual lama yang dikonfigurasi sebagai `thinking: {type: "enabled", budget_tokens: N}`.

“Extended thinking” (pemikiran diperpanjang) (`thinking.type: "enabled"` dengan `budget_tokens`) sudah tidak digunakan lagi (deprecated) pada model Claude 4.6 (permintaan yang menggunakannya masih berhasil). Claude 4.7 dan model yang lebih baru tidak mendukungnya dan menolak permintaan yang menggunakannya, dengan mengembalikan error 400. Pada Claude 4.5 dan model sebelumnya yang mendukung thinking, pemikiran diperpanjang adalah satu-satunya mode thinking yang tersedia. Claude Mythos Preview mendukung kedua mode tersebut. Jika kedua mode tersedia, gunakan [adaptive thinking](https://platform.claude.com/docs/id/build-with-claude/thinking) (pemikiran adaptif) sebagai gantinya.

Tabel ini mencantumkan jenis thinking setiap model, nilai default-nya, dan nilai `thinking.type` yang ditolaknya dengan error 400. Setiap model kecuali Claude Sonnet 5.5 juga menolak `"between_tools"`. Untuk mengetahui fungsi setiap nilai yang diterima, lihat [Mengonfigurasi pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#configuring-thinking).

| Model | Jenis thinking | Default | Ditolak dengan 400 |
| ----- | ----- | ----- | ----- |
| Claude Fable 5.2 | Hanya adaptif | Selalu aktif | `"enabled"`, `"disabled"` |
| Claude Mythos 5.2 | Hanya adaptif | Selalu aktif | `"enabled"`, `"disabled"` |
| Claude Fable 5.1 | Hanya adaptif | Selalu aktif | `"enabled"`, `"disabled"` |
| Claude Mythos 5.1 | Hanya adaptif | Selalu aktif | `"enabled"`, `"disabled"` |
| Claude Fable 5 | Hanya adaptif | Selalu aktif | `"enabled"`, `"disabled"` |
| Claude Mythos 5 | Hanya adaptif | Selalu aktif | `"enabled"`, `"disabled"` |
| Claude Mythos Preview | Adaptif, diperpanjang | Selalu aktif | `"disabled"` |
| Claude Opus 5.6 | Hanya adaptif | Selalu aktif | `"enabled"`, `"disabled"` |
| Claude Opus 5.5 | Hanya adaptif | Selalu aktif | `"enabled"`, `"disabled"` |
| Claude Opus 5 | Hanya adaptif | Aktif | `"enabled"`, `"disabled"`<sup>2</sup> |
| Claude Opus 4.8 | Hanya adaptif | Nonaktif | `"enabled"` |
| Claude Opus 4.7 | Hanya adaptif | Nonaktif | `"enabled"` |
| Claude Sonnet 5.6 | Hanya adaptif | Selalu aktif | `"enabled"`, `"disabled"` |
| Claude Sonnet 5.5 | Adaptif, `between_tools`<sup>2</sup> | Aktif | `"enabled"`, `"disabled"` |
| Claude Sonnet 5 | Hanya adaptif | Aktif | `"enabled"` |
| Claude Haiku 5.5 | Hanya adaptif | Aktif | `"enabled"`, `"disabled"`<sup>2</sup> |
| Claude Opus 4.6 | Adaptif, diperpanjang (usang)<sup>1</sup> | Nonaktif | Tidak ada |
| Claude Sonnet 4.6 | Adaptif, diperpanjang (usang)<sup>1</sup> | Nonaktif | Tidak ada |
| Claude Opus 4.5 | Hanya diperpanjang | Nonaktif | `"adaptive"` |
| Claude Haiku 4.5 | Hanya diperpanjang | Nonaktif | `"adaptive"` |
| Claude Sonnet 4.5 | Hanya diperpanjang | Nonaktif | `"adaptive"` |

*<sup>1</sup> `enabled` dan `budget_tokens` masih berfungsi pada model-model ini tetapi sudah usang; gunakan pemikiran adaptif sebagai gantinya.*\
*<sup>2</sup> Model ini menerima nilai ini hanya pada [effort](https://platform.claude.com/docs/id/build-with-claude/effort) `high` atau lebih rendah. Saat thinking nonaktif, [perubahan effort per pesan](https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting#error-effort-cannot-change) dapat mengembalikan error 400.*

Anda tidak dapat menonaktifkan thinking pada model yang ditandai “Selalu aktif.” Untuk menonaktifkannya pada model yang ditandai “Aktif,” kirim `thinking: {type: "disabled"}`. Pengecualiannya adalah Claude Sonnet 5.5, yang menggunakan `thinking: {type: "between_tools"}` untuk menonaktifkan thinking di awal (thinking sebelum respons).

Claude Opus 4.1 hanya mendukung pemikiran diperpanjang. Lihat [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations) untuk ketersediaannya.

## Error 400 menyatakan `"thinking.type.enabled"` tidak didukung

Permintaan gagal dengan error 400 yang pesannya berbunyi:

```text wrap
"thinking.type.enabled" is not supported for this model. Use "thinking.type.adaptive" and "output_config.effort" to control thinking behavior.
```

Ini terjadi karena model yang Anda minta tidak mendukung pemikiran diperpanjang (lihat [tabel konfigurasi per model](https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting#rejected-configurations)).

Ubah permintaan ke `thinking: {type: "adaptive"}` dan arahkan kedalaman thinking dengan `effort` alih-alih `budget_tokens`. [Migrasi ke pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/extended-thinking#migrating-to-adaptive-thinking) memandu Anda melalui konversinya.

## Error 400 setelah mengirim `thinking: {type: "disabled"}`

Pesan error dan perbaikannya bergantung pada model.

**[Model dengan thinking yang selalu aktif](https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting#rejected-configurations)**, seperti Claude Opus 5.6 dan Claude Sonnet 5.6, mengembalikan pesan ini:

```text wrap
"thinking.type.disabled" is not supported for this model. Use "thinking.type.adaptive" and to minimize thinking, set "output_config.effort" to "low".
```

Hilangkan field `thinking` (csharp, go: `Thinking`). Untuk mengurangi biaya atau latensi, turunkan level [effort](https://platform.claude.com/docs/id/build-with-claude/effort). Jika tujuan Anda adalah menyembunyikan teks thinking, model-model ini sudah [menghilangkannya secara default](https://platform.claude.com/docs/id/build-with-claude/thinking#controlling-thinking-display).

Claude Mythos Preview menggunakan perbaikan yang sama, tetapi pesannya berbunyi:

```text wrap
"thinking.type.disabled" is not supported for this model. Thinking defaults to adaptive mode when not specified; use "thinking.type.enabled" with "budget_tokens" for extended thinking.
```

**Claude Sonnet 5.5** mengembalikan pesan ini di setiap level effort:

```text wrap
To turn thinking off on this model, send "thinking": {"type": "between_tools"} instead of {"type": "disabled"}. The model does not think before responding. The short updates it writes between tool calls come back as thinking blocks.
```

Untuk menonaktifkan thinking di awal, kirim `thinking: {type: "between_tools"}` pada effort `high` atau lebih rendah.

**Claude Opus 5 dan Claude Haiku 5.5** mengembalikan [pesan tentang level effort](https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting#error-effort-thinking-disabled) pada `xhigh` atau `max`. Turunkan effort ke `high` atau lebih rendah, atau kirim `thinking: {type: "adaptive"}`.

## Error 400 menyatakan `"thinking.type.between_tools"` tidak didukung

Permintaan gagal dengan error 400 yang pesannya diawali dengan:

```text wrap
"thinking.type.between_tools" is not supported for this model.
```

Hilangkan field `thinking` (csharp, go: `Thinking`) atau kirim [nilai yang diterima model Anda](https://platform.claude.com/docs/id/build-with-claude/thinking#configuring-thinking). Hanya Claude Sonnet 5.5 yang menerima `"between_tools"`.

Jika Anda beralih ke Claude Sonnet 5.6, antisipasi perubahan berikut:

* **Thinking selalu aktif.** Untuk membatasi biaya dan latensi yang dapat ditambahkannya, [mulailah pada effort `low`](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking).
* **Pembaruan progres yang lebih panjang dari satu atau dua kalimat disembunyikan secara default.** Pembaruan tersebut dikembalikan sebagai blok `thinking` kosong kecuali Anda [mengatur tampilan thinking untuk menampilkannya](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#show-thinking-text).

## Error 400 menyatakan level effort tidak didukung saat thinking dinonaktifkan

Permintaan gagal dengan error 400 yang pesannya menyebutkan level effort yang Anda kirim:

```text wrap
output_config.effort 'xhigh' is not supported when thinking is disabled on this model. Use effort 'high' or below, or enable thinking.
```

Turunkan [effort](https://platform.claude.com/docs/id/build-with-claude/effort) ke `high` atau lebih rendah. Batas tersebut berlaku saat Anda menonaktifkan thinking dengan `"disabled"` pada Claude Opus 5 dan Claude Haiku 5.5, atau dengan `"between_tools"` pada Claude Sonnet 5.5.

Untuk berjalan pada `xhigh` atau `max`, gunakan pemikiran adaptif: hilangkan field `thinking` (csharp, go: `Thinking`) atau kirim `thinking: {type: "adaptive"}`. Itulah yang dimaksud error tersebut dengan “enable thinking.” Jangan kirim `"enabled"`, yang ditolak oleh model-model ini.

## Error 400 menyatakan effort tidak dapat berubah saat thinking dinonaktifkan

Permintaan yang menetapkan [effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message) gagal dengan error 400 seperti ini:

```text wrap
messages.N: output_config.effort 'low' differs from the 'high' in effect before it; effort cannot change when thinking is disabled on this model. Use effort 'high', or enable thinking.
```

Hapus effort per pesan pada posisi `N` di `messages`, atau atur ke level yang sedang berlaku. [Beberapa model tidak dapat mengubah effort di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message#errors) selama `thinking.type` bernilai `"disabled"` atau `"between_tools"`.

Untuk memvariasikan effort pada setiap giliran, gunakan pemikiran adaptif: hilangkan field `thinking` (csharp, go: `Thinking`) atau kirim `thinking: {type: "adaptive"}`. Itulah yang dimaksud error tersebut dengan “enable thinking.”

## Error 400 menyatakan pemikiran adaptif tidak didukung

Permintaan gagal dengan error 400 yang pesannya berbunyi:

```text wrap
adaptive thinking is not supported on this model
```

Ini terjadi karena model tersebut hanya mendukung pemikiran diperpanjang (lihat [tabel konfigurasi per model](https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting#rejected-configurations)).

Gunakan `thinking: {type: "enabled", budget_tokens: N}` sebagai gantinya. Lihat [Pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking) untuk konfigurasinya. Untuk mendapatkan pemikiran adaptif, [bermigrasilah ke model yang lebih baru](https://platform.claude.com/docs/id/about-claude/models/migration-guide).

## Error 400 menyatakan blok thinking tidak dapat dimodifikasi

Permintaan yang mengembalikan hasil alat gagal dengan 400 `invalid_request_error` yang pesannya berisi:

```text wrap
`thinking` or `redacted_thinking` blocks in the latest assistant message cannot be modified
```

Dalam percakapan multi-giliran dan penggunaan alat, Anda mengirim pesan asisten sebelumnya kembali ke API, termasuk blok `thinking` dan `redacted_thinking`-nya. API memverifikasi signature-nya.

Error ini dapat berarti bahwa blok thinking dalam permintaan tidak cocok dengan yang dikembalikan API. Ketidakcocokan tersebut dapat terjadi di giliran asisten mana pun, meskipun pesan error menyebutkan “latest.”

Gemakan kembali giliran asisten secara verbatim, termasuk blok thinking. Lihat [Mempertahankan blok thinking](https://platform.claude.com/docs/id/build-with-claude/thinking#preserving-thinking-blocks) untuk aturannya, dan contoh perjalanan bolak-balik lengkap di [Thinking dalam alur kerja alat dan multi-giliran](https://platform.claude.com/docs/id/build-with-claude/thinking-tool-workflows#two-turn-tool-use-round-trip) untuk kode yang benar di setiap SDK.

## Error 400 menyatakan signature blok thinking tidak valid

Permintaan yang memutar ulang blok thinking ke [model dengan pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#outcomes) dapat gagal dengan 400 `invalid_request_error` yang pesannya diawali dengan:

```text wrap
messages.{i}.content.{j}: Invalid `signature` in `thinking` block. The block is bound to a different conversation. Remove the block, or set `thinking.block_binding.prefix_mismatch_behavior` to "drop_block".
```

Blok tersebut gagal dalam [pemeriksaan prefiks](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#prefix-check): prompt `system`, `tools`, atau pesan-pesan sebelumnya berubah di antara permintaan. Error ini akan terus berulang selama riwayat yang tersimpan masih memuat perubahan tersebut, bahkan setelah Anda memperbaiki kode Anda. Untuk melanjutkan percakapan, lakukan salah satu dari hal berikut:

* **Biarkan API membuang thinking yang tidak valid.** Pada percobaan ulang dan setiap permintaan berikutnya, kirimkan header beta `thinking-binding-controls-2026-08-01` dan atur `thinking.block_binding.prefix_mismatch_behavior` ke `"drop_block"`. Ini memerlukan `thinking: {type: "adaptive"}`, jadi gunakan opsi berikutnya untuk tetap menonaktifkan thinking.
* **Hapus sendiri thinking yang tidak valid.** Hapus blok yang disebutkan dalam error dan setiap blok `thinking` dan `redacted_thinking` setelahnya, dan jangan sertakan blok-blok tersebut dalam permintaan berikutnya. Pada beberapa riwayat, Anda perlu [menghapus semua blok thinking](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation#remove-by-hand).

Kemudian, perbaiki penyebabnya agar percakapan baru tidak mengalami error tersebut. Bagian selanjutnya dari pesan error dapat [menyebutkan apa yang berubah](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation#prefix-mismatch-error-details). Penyebabnya meliputi hal-hal berikut:

* Giliran yang diedit, diurutkan ulang, atau dihapus
* Pengingat per giliran yang disisipkan lalu kemudian dihapus
* Prompt `system` atau array `tools` yang dibangun ulang
* Compaction di sisi klien yang mempertahankan giliran terbaru beserta thinking-nya secara verbatim
* [Pemanggilan alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools) yang sedang berjalan selama [compaction pada ambang batas token](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold) dan kemudian diedit atau dihapus (lihat [Preserved thinking](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#preserved-thinking) dalam Alat asinkron dengan fitur lain)

Untuk pemanggilan seperti itu, error berasal dari pengeditan atau penghapusan yang Anda lakukan, bukan dari compaction. Setelah ringkasan, Claude tetap menerima pemanggilan yang sedang berjalan pada saat itu beserta hasil terbarunya. Biarkan pemanggilan tersebut dan hasil itu apa adanya di `messages`. Kirimkan hasil-hasil berikutnya dari pemanggilan tersebut dalam blok baru.

Untuk menghindari perubahan tersebut, jaga agar riwayat tetap append-only (hanya ditambah di akhir). Kirimkan kembali giliran sebelumnya persis seperti yang dikirim dan diterima, dan tambahkan instruksi dengan [pesan sistem di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages) alih-alih mengedit `system` atau `tools`. Untuk memangkas riwayat, gunakan [pengeditan konteks](https://platform.claude.com/docs/id/build-with-claude/context-editing) atau [compaction pada ambang batas token](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold) di sisi server, yang tidak pernah menyebabkan error ini. Jika Anda menggunakan [compaction sesuai permintaan](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand), giliran yang Anda pertahankan harus memenuhi [syarat untuk thinking yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/compaction-thinking-blocks#conditions-for-kept-thinking-to-stay-valid).

Dua masalah serupa bukan merupakan kegagalan pemeriksaan prefiks:

* **Signature yang rusak:** Jika pesan error berhenti setelah ``Invalid `signature` in `thinking` block``, signature terpotong, diubah, atau dikirim kembali dalam keadaan kosong. Kirim kembali signature persis seperti yang diterima. Pengaturan `"drop_block"` tidak menghilangkan error ini.
* **Blok yang tidak dapat dibaca model:** Setelah [peralihan model](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#switching-models), API membuang blok seperti itu tanpa error.

## Field thinking kosong dalam respons

Respons berisi blok `thinking`, tetapi field `thinking`-nya adalah string kosong dan hanya field `signature` yang terisi.

Ini memang diharapkan pada model Claude 4.7 dan yang lebih baru serta Claude Mythos Preview, di mana [`display` secara default bernilai `"omitted"`](https://platform.claude.com/docs/id/build-with-claude/thinking#controlling-thinking-display). Untuk menerima teks, atur `display` (ruby: `display_`; csharp, go: `Display`) dalam konfigurasi thinking Anda ke salah satu nilai berikut:

* `"summarized"` mengembalikan ringkasan penalaran Claude.
* `"updates"` masih dalam beta dan hanya mengembalikan [pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking#progress-updates) yang ditulis beberapa model di antara pemanggilan alat.
* `"titles"` masih dalam beta dan mengembalikan [judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-titles) singkat. Hanya permintaan streaming yang mendapatkannya, dan tidak setiap blok mendapatkannya.

Dengan `"summarized"`, Claude Opus 5.6 dan Claude Sonnet 5.6 tetap dapat [mengembalikan blok kosong](https://platform.claude.com/docs/id/build-with-claude/thinking#missing-summary), bahkan dalam respons yang berakhir secara normal. Periksa alasan berhenti untuk melihat apakah [penolakan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback) atau [batas token output](https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting#stopped-at-max-tokens) yang memotong penalaran tersebut.

Blok yang field `thinking` (csharp, go: `Thinking`)-nya kosong tetap valid jika memiliki signature. Saat Anda [mengirim kembali giliran tersebut](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/change-tools-or-instructions#append-assistant-turns-exactly-as-returned), sertakan blok tersebut seperti blok lainnya.

## Teks thinking datang terlambat saat streaming

Dengan `display: "summarized"`, blok `thinking` terbuka tetapi hanya men-stream delta kosong hingga Claude selesai bernalar.

Ini memang diharapkan pada Claude Opus 5.6 dan Claude Sonnet 5.6, di mana [setiap ringkasan tiba setelah penalaran berakhir](https://platform.claude.com/docs/id/build-with-claude/thinking#summaries-that-dont-stream). Tidak ada pengaturan permintaan yang dapat mengubah hal tersebut.

Biarkan stream tetap terbuka. Untuk menampilkan progres saat Claude berpikir, stream [perkiraan jumlah token](https://platform.claude.com/docs/id/build-with-claude/thinking#showing-progress), yang masih dalam beta. Untuk menampilkan apa yang sedang dikerjakan Claude, minta [judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-titles), yang juga masih dalam beta, sebagai pengganti ringkasan.

## Tidak ada blok thinking yang muncul pada beberapa giliran

Beberapa respons tidak berisi blok `thinking` sama sekali, meskipun thinking telah dikonfigurasi.

Ini normal dengan pemikiran adaptif: Claude melewati thinking ketika menilai bahwa ia dapat menjawab secara langsung. Untuk thinking yang lebih banyak, naikkan level effort atau [arahkan dengan prompting](https://platform.claude.com/docs/id/build-with-claude/thinking-steering-and-cost#tuning-thinking-behavior).

Pada model yang menerimanya, [penggunaan alat yang dipaksakan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools#forcing-tool-use) (pilihan alat bernilai `any` atau `tool`) juga melewati thinking. Agar Claude dapat berpikir terlebih dahulu, gunakan `tool_choice: {"type": "auto"}` dan sebutkan dalam prompt kapan harus menggunakan alat tersebut.

## Pemanggilan alat atau tag XML muncul dalam output teks

Respons sesekali menulis pemanggilan alat ke dalam teksnya alih-alih menghasilkan blok `tool_use`, atau menyertakan `<thinking>` atau tag XML internal lainnya dalam teks yang terlihat. Pemanggilan alat yang bocor tidak pernah dijalankan, dan dalam loop agentik teks yang bocor tetap berada dalam riwayat percakapan, sehingga giliran berikutnya juga terpengaruh.

Ini terjadi pada Claude Opus 5 ketika thinking dinonaktifkan, paling sering pada beban kerja yang banyak menggunakan alat seperti pencarian. Aturan prompt sistem yang menginstruksikan model untuk tidak berpikir atau tidak bernalar meningkatkan kebocoran tag.

Aktifkan kembali thinking (default) dan gunakan level `effort` yang lebih rendah untuk mengontrol biaya token sebagai gantinya. Jika integrasi Anda harus tetap menonaktifkan thinking, terapkan mitigasi prompting di [Menjalankan dengan thinking dinonaktifkan](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5#running-with-thinking-disabled).

## Respons berhenti dengan `stop_reason: "max_tokens"`

Respons berakhir dengan `stop_reason: "max_tokens"`, sering kali dengan blok teks yang terpotong atau hilang.

Ini terjadi karena token thinking dihitung dalam `max_tokens`, sehingga proses thinking yang panjang dapat menghabiskan anggaran sebelum respons teks selesai.

Naikkan `max_tokens` untuk menyisakan ruang bagi thinking dan teks, atau turunkan `effort` agar Claude menghabiskan lebih sedikit untuk thinking; lihat [Kontrol biaya](https://platform.claude.com/docs/id/build-with-claude/thinking-steering-and-cost#cost-control) dan [Thinking dan jendela konteks](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-and-the-context-window).

## Cache hit menurun setelah mengubah pengaturan thinking

`cache_read_input_tokens` turun menjadi nol pada permintaan yang sebelumnya mengenai cache.

Ini terjadi karena konfigurasi thinking dan level effort (atau defaultnya) merupakan bagian dari prefiks prompt yang di-cache, sehingga mengubah salah satunya memulai prefiks baru. Beralih mode thinking dan mengubah `budget_tokens` menginvalidasi breakpoint cache pesan, dan mengubah nilai effort dapat menginvalidasinya. Perubahan tersebut juga dapat menginvalidasi breakpoint alat dan prompt sistem, tergantung di mana model merender konfigurasi tersebut.

Jaga agar konfigurasi thinking dan level effort tetap konstan di seluruh permintaan yang berbagi percakapan; menetapkan parameter secara eksplisit ke nilai defaultnya setara dengan menghilangkannya dan tidak menginvalidasi. Lihat [Thinking dan caching prompt](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-and-prompt-caching).

## Menetapkan effort tidak mengubah thinking

Anda mengubah `effort` tetapi frekuensi atau kedalaman thinking tetap sama.

Ini terjadi karena effort adalah pengungkit thinking utama hanya dalam mode adaptive. Pada model yang hanya mendukung pemikiran diperpanjang, kedalaman thinking diatur oleh `budget_tokens` sebagai gantinya.

Sesuaikan `budget_tokens` pada model-model tersebut, atau periksa mode mana yang dijalankan model Anda; lihat [Thinking dan effort](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-and-effort). Pada Claude Opus 4.5, satu-satunya model khusus pemikiran diperpanjang yang mendukung effort, effort berpadu dengan anggaran; lihat [Aturan dan penyetelan anggaran](https://platform.claude.com/docs/id/build-with-claude/extended-thinking#budget-rules-and-tuning).

## Langkah selanjutnya

<CardGroup cols={3}>
  <Card title="Pemikiran" icon="brain" href="https://platform.claude.com/docs/id/build-with-claude/thinking">
    Ikhtisar: apa itu thinking, cara mengonfigurasinya, dan bagaimana interaksinya dengan alat, caching, dan streaming.
  </Card>

  <Card title="Error" icon="book" href="https://platform.claude.com/docs/id/api/errors">
    Referensi error lengkap, termasuk error 400 konfigurasi thinking dengan pesan server persisnya.
  </Card>

  <Card title="Migrasi ke pemikiran adaptif" icon="arrow-right" href="https://platform.claude.com/docs/id/build-with-claude/extended-thinking#migrating-to-adaptive-thinking">
    Konversi permintaan `budget_tokens` ke pemikiran adaptif dengan effort.
  </Card>
</CardGroup>
