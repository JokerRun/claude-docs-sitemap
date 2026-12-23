---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: d348cf8ca456a48ce61249907beb727e2c20fc673848e2c519377fdc3944c751
---

---
title: Blok pemikiran
url: https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks
description: Blok pemikiran dan pemikiran yang disamarkan dalam respons, ringkasan dan signaturenya, cara blok tersebut di-streaming, dan cara mengirimkannya kembali.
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

## Field blok

(See `thinking_block` on `messages` in [the API reference](https://platform.claude.com/docs/id/api/messages#thinking_block).)

* Ketika Claude berpikir, blok pemikiran muncul pertama di `content`, sebelum blok `text` dan `tool_use`. Dengan alat server, blok pemikiran tambahan dapat menyusul setelah hasil alat dalam respons yang sama.
* Sebuah respons dapat tidak memiliki blok pemikiran, memiliki satu, atau beberapa secara berurutan.
* Sebuah blok berisi penalaran atau satu [pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates).
* `thinking` dapat berupa string kosong dengan nilai `display` apa pun. Blok tersebut tetap valid jika memiliki signature.

## Ringkasan

Dengan `display` diatur ke `"summarized"`, `thinking` berisi ringkasan, bukan pemikiran mentah.

* Model yang berbeda menulis ringkasan tersebut, dan model yang berpikir tidak pernah menerimanya.
* Ringkasan mempertahankan ide-ide utama. Tergantung pada modelnya, ringkasan di-streaming saat Claude berpikir atau [tiba setelah penalaran selesai](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream).
* Pada Claude Opus 4.6, Claude Sonnet 4.6, Claude Opus 4.5, dan Claude Haiku 4.5, beberapa baris pertama lebih detail daripada sisanya.
* Token output menghitung pemikiran lengkap, bukan ringkasannya. [Harga pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/pricing#how-usage-is-counted) menunjukkan field penggunaan.

## Signature

`signature` berisi pemikiran lengkap dalam bentuk terenkripsi. API menggunakannya untuk memverifikasi bahwa Claude yang menulis blok tersebut dan untuk memulihkan penalaran pada permintaan berikutnya.

* Nilainya buram (opaque), jadi jangan mem-parsing-nya atau bergantung pada panjangnya.
* Nilainya sama untuk setiap nilai `display`.
* Signature berfungsi lintas platform. Blok dari beberapa model hanya berfungsi di akun yang menghasilkannya atau akun yang ditautkan, seperti yang dijelaskan dalam [Pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking).

## Blok pemikiran yang disamarkan

Ketika sebagian penalaran disamarkan demi keamanan, API dapat mengembalikan blok `redacted_thinking`, dengan data terenkripsi dan tanpa teks.

(See `redacted_thinking_block` on `messages` in [the API reference](https://platform.claude.com/docs/id/api/messages#redacted_thinking_block).)

Kirimkan kembali seperti blok pemikiran lainnya. Kode yang hanya menyimpan blok bertipe `thinking` akan membuang blok ini tanpa peringatan, yang merusak giliran. Blok yang disamarkan tidak sama dengan blok `thinking` kosong dari `display: "omitted"`.

## Kirim kembali blok pemikiran

Tambahkan `content` dari respons ke `messages` sebagai satu pesan asisten, tanpa diubah.

| Kasus | Aturan |
| ----- | ----- |
| Mengembalikan hasil alat | Wajib. Kirim setiap blok pemikiran dari giliran yang sedang berlangsung. |
| Giliran pengguna berikutnya | Disarankan. API menyimpan atau menghapus blok berdasarkan model dan hanya menagih blok yang disimpannya. |
| Menghilangkan pemikiran dari giliran sebelumnya | Diizinkan di luar loop alat, tetapi tidak untuk blok di antara dua blok yang Anda simpan |
| Mengedit, mengubah urutan, atau membuang sebagian dari rangkaian blok | Error 400 |
| Teks yang ditambahkan ke blok kosong | Diabaikan |
| Pesan asisten tanpa blok pemikiran | Valid dengan pemikiran adaptif, termasuk riwayat dari model atau pengaturan yang tidak berpikir |
| Blok pemikiran dalam pesan `user` | Error 400 |
| `cache_control` pada blok pemikiran | Error 400 |
| Permintaan yang diakhiri dengan blok pemikiran | Error 400 |
| Blok yang terpotong oleh `max_tokens`, dengan pesan `user` setelahnya | Diterima |
| Blok dari model lain | Kirimkan. API membuang blok yang tidak dapat dibaca model, tanpa biaya. Menghapusnya sendiri juga menghilangkan [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit). |

Pada model dengan [Pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking), sebuah blok juga terikat pada prompt sistem, alat, dan pesan sebelumnya. [Pemeriksaan prefiks pada blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#what-counts-as-an-edit) menjelaskan apa yang dianggap sebagai perubahan, dan [Peralihan model mana yang mempertahankan penalaran](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#which-model-switches-keep-reasoning) mencantumkan model mana yang dapat membaca blok satu sama lain.

## Streaming

Blok pemikiran dibuka dengan string `thinking` kosong, men-streaming peristiwa `thinking_delta`, mengirim satu `signature_delta`, lalu ditutup. Blok `redacted_thinking` tiba secara utuh dalam `content_block_start`, dan [perkiraan jumlah token](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#showing-progress) dapat menyusul setelahnya. [Jenis event](https://platform.claude.com/docs/id/build-with-claude/streaming#event-types) berisi urutan semua peristiwa.

(See `thinking_delta` on `messages` in [the API reference](https://platform.claude.com/docs/id/api/messages#thinking_delta).)

(See `signature_delta` on `messages` in [the API reference](https://platform.claude.com/docs/id/api/messages#signature_delta).)

| `display` | Isi peristiwa `thinking_delta` |
| ----- | ----- |
| `"summarized"` | Teks ringkasan, yang pada beberapa model [tiba setelah penalaran selesai](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream) |
| `"omitted"` | String kosong, dalam setidaknya satu peristiwa |
| `"updates"` | Teks dalam blok pembaruan progres, dan string kosong dalam blok penalaran |
| `"titles"` | Satu [judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/titles) di setiap peristiwa yang memiliki teks |

```sse Stream with display summarized wrap
event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"thinking","thinking":"","signature":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"Compare both orders, then add tax."}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"signature_delta","signature":"EqQBCgIYAhIM1gbcDa9GJwZA2b..."}}

event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: content_block_start
data: {"type":"content_block_start","index":1,"content_block":{"type":"text","text":""}}
```

* Bangun pesan akhir dengan helper SDK, agar setiap blok mempertahankan signaturenya. [Mendapatkan pesan akhir tanpa menangani event](https://platform.claude.com/docs/id/build-with-claude/streaming#get-the-final-message-without-handling-events) menyebutkan helper untuk setiap bahasa.
* Teks pemikiran dapat tiba dalam potongan besar di antara potongan yang lebih kecil, karena stream memproses konten secara batch.
* `thinking_delta` kosong dapat tiba dalam blok yang juga berisi teks, jadi hal itu tidak berarti bahwa blok tersebut kosong.

## Ringkasan yang tidak di-streaming

Pada Claude Opus 5.6 dan Claude Sonnet 5.6, ringkasan setiap blok `thinking` tiba setelah penalaran dalam blok tersebut selesai. Tidak ada pengaturan permintaan yang membuatnya di-streaming saat Claude berpikir.

Jika Anda melakukan streaming dengan `display: "summarized"`, antisipasi jeda tanpa teks, lalu ringkasan dalam peristiwa `thinking_delta`. Sisa respons di-streaming seperti biasa, termasuk [pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates).

### Tampilkan kemajuan saat Claude berpikir

Untuk menampilkan apa yang sedang dikerjakan Claude, minta [judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/titles) sebagai pengganti ringkasan.

Untuk menampilkan seberapa banyak Claude telah berpikir sejauh ini, streaming perkiraan jumlah token (dalam beta). Kirim header beta `thinking-token-count-2026-05-13` ([cara mengirimkannya di platform cloud](https://platform.claude.com/docs/id/api/beta-headers#beta-features-on-other-platforms)). Header ini menambahkan field `estimated_tokens` ke peristiwa `thinking_delta`:

```sse Output wrap
event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"","estimated_tokens":150}}
```

Setiap nilai adalah perkiraan jumlah token penalaran sejak perkiraan terakhir, atau `null` jika peristiwa tidak memiliki perkiraan. Jumlahkan nilai-nilainya untuk total berjalan. Untuk token yang ditagih, baca `usage` sebagai gantinya. Jika Anda membangun blok dari stream sendiri, perhitungkan peristiwa ini dalam blok `redacted_thinking`, yang tidak memiliki field teks.

Perkiraan tiba pada interval yang tidak teratur, jadi jeda tidak berarti bahwa respons macet. Pada Claude Opus 5.6 dan Claude Sonnet 5.6, Anda mendapatkannya dengan nilai display apa pun. Pada model lain, Anda mendapatkannya dengan nilai apa pun kecuali `"summarized"`.

### Hindari timeout saat Claude berpikir

Saat Claude berpikir, API menjaga stream tetap terbuka dengan peristiwa yang tidak berisi teks, seperti peristiwa `thinking_delta` kosong. Jika klien atau proxy Anda mengalami timeout saat menunggu teks, reset timer-nya pada setiap peristiwa atau naikkan batas timeout-nya.

Jika Anda menggunakan gateway LiteLLM, rute format OpenAI-nya, seperti `/chat/completions`, membuang peristiwa kosong. Pemikiran yang panjang kemudian dapat menyebabkan timeout, bahkan jika Anda tidak pernah menampilkan ringkasan. Untuk menghindarinya, lakukan salah satu hal berikut:

* Naikkan batas timeout klien Anda.
* Gunakan rute `/v1/messages` dari LiteLLM.
* Pada proxy LiteLLM, atur `sse_keepalive_ping_interval_seconds` ke `15` di bawah `litellm_settings` dalam file konfigurasinya.

### Tangani ringkasan yang hilang

[Ringkasan yang tidak di-streaming](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream) tiba setelah penalaran selesai. Jika penolakan, error, atau batas seperti `max_tokens` memotong penalaran, blok tersebut tidak memiliki ringkasan. Hal ini berlaku untuk permintaan streaming maupun non-streaming. Untuk menangani kasus tersebut, lihat [Alasan berhenti dan fallback](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons) dan [Event error](https://platform.claude.com/docs/id/build-with-claude/streaming#error-events).

Ringkasan juga dapat hilang dari respons yang berakhir secara normal, jadi selalu perhitungkan field `thinking` yang kosong. Jika blok memiliki signature, [kirimkan kembali](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#send-thinking-blocks-back) seperti biasa.

## Selengkapnya tentang pemikiran

<CardGroup cols={2}>
  <Card title="Pemikiran" icon="brain" href="https://platform.claude.com/docs/id/build-with-claude/thinking">
    Biarkan Claude menalar suatu masalah sebelum menjawab, dan pilih seberapa banyak penalaran tersebut yang Anda lihat.
  </Card>

  <Card title="Harga" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/thinking/pricing">
    Cara token pemikiran ditagih, di mana respons melaporkannya, dan cara membatasi biaya pemikiran.
  </Card>

  <Card title="Pemecahan masalah" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting">
    Perbaiki blok pemikiran yang kosong atau hilang, jawaban yang terpotong, cache hit yang hilang, dan error terkait blok pemikiran.
  </Card>

  <Card title="FAQ" icon="help" href="https://platform.claude.com/docs/id/build-with-claude/thinking/faq">
    Jawaban singkat tentang apa yang ditampilkan pemikiran, berapa biayanya, dan apa yang harus disimpan dan dikirim kembali.
  </Card>
</CardGroup>

## Referensi lainnya

<CardGroup cols={2}>
  <Card title="Konfigurasi pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration">
    Field `thinking`, apa yang dilakukan setiap model dengan setiap nilai, default display, dan batasan yang berlaku dengan pemikiran.
  </Card>

  <Card title="Pemikiran dengan penggunaan alat" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/tool-use">
    Cara pemikiran bekerja dalam loop alat, dengan blok yang harus dikirim kembali, perubahan selama giliran, pilihan alat, dan di mana pemikiran muncul.
  </Card>

  <Card title="Konteks dan caching pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/context-and-caching">
    Blok pemikiran sebelumnya mana yang disimpan setiap model, bagaimana pemikiran dihitung terhadap jendela konteks, dan apa yang membatalkan cache prompt.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Streaming ringkasan pemikiran" icon="lightbulb" href="https://platform.claude.com/docs/id/build-with-claude/thinking/examples/streaming-thinking-summaries">
    Tampilkan ringkasan pemikiran Claude saat tiba, lalu jawabannya.
  </Card>

  <Card title="Membangun agen yang berpikir di seluruh panggilan alat" icon="graduation-cap" href="https://platform.claude.com/docs/id/build-with-claude/thinking/examples/think-with-tools-across-turns">
    Bangun agen inventaris kecil yang menalar di antara panggilan alat dan mempertahankan penalarannya dari satu giliran ke giliran berikutnya.
  </Card>
</CardGroup>
