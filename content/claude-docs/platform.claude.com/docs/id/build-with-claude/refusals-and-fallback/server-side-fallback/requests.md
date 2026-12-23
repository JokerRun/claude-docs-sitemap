---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/requests
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 909169f99fe21a37500de1f431b18fd5046c6b80b62572b180116bad5b735bbf
---

---
title: Permintaan fallback sisi server
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/requests
description: Aturan untuk field fallbacks, cara pengaturan setiap percobaan ditentukan, dan cara kerjanya dengan fitur lain.
featureMetadata:
  status: beta
  betaHeader: server-side-fallback-2026-07-01
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
  supportedPlatforms:
    Claude API: beta
    Claude Models on Google Cloud (Anthropic managed): beta
---

## Field `fallbacks`

(See `create.fallbacks` on `beta/messages/create` in [the API reference](https://platform.claude.com/docs/id/api/beta/messages/create#create.fallbacks).)

Hanya penolakan dari pengklasifikasi keamanan yang memicu fallback. Beta saja tidak mengubah apa pun: permintaan tanpa `fallbacks` tidak melakukan fallback.

## Perutean default

Dengan `"default"`, kategori penolakan menentukan modelnya. Anthropic menetapkan perutean untuk setiap model dan dapat mengubahnya.

* Perutean hanya satu tingkat. Jika model yang dipilih juga menolak, penolakannya menjadi respons.
* Kategori tanpa model yang direkomendasikan mengembalikan penolakan. `reasoning_extraction` tidak memilikinya.
* Model yang tidak dapat Anda akses dihapus tanpa error. Jika hal itu membuat kategori tidak memiliki model, penolakan tetap berlaku.
* Pada model tanpa model fallback, permintaan hanya berjalan pada model tersebut.
* Tidak ada entri yang dapat diatur, jadi sebutkan model Anda untuk mengontrol pengaturannya.

## Daftar

| Batas | Nilai | Saat mencapai batas |
| ----- | ----- | ----- |
| Entri | 1–3 | Error 400 |
| Percobaan untuk setiap entri | 1 | Entri berikutnya dijalankan |

* Entri berjalan secara berurutan. Masing-masing harus berbeda dari model yang diminta dan dari entri lainnya, setelah alias diresolusi.
* Masing-masing harus merupakan salah satu [model fallback yang diizinkan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models) untuk model yang diminta.
* Sebuah entri menerima `model`, `max_tokens`, `thinking`, `output_config`, dan `speed`. Kunci lain apa pun mengembalikan error 400.
* API memvalidasi permintaan terhadap setiap model yang disebutkan sebelum model pertama dijalankan. Permintaan harus valid sebagai permintaan langsung ke masing-masing model, setelah pengaturan ditentukan. API juga dapat menerima skema yang tidak dapat diberlakukannya pada model fallback. Dalam hal itu, tidak ada percobaan yang berjalan pada model tersebut atau pada entri berikutnya, dan Anda menerima penolakan. Lihat [Output terstruktur dan penggunaan alat ketat](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses#structured-outputs-and-strict-tool-use).
* Pada Claude Opus 5.6 dan Claude Sonnet 5.6, fallback sisi server tidak pernah mencoba ulang penolakan `general_harms` atau `reasoning_extraction`, bahkan ketika Anda menyebutkan model fallback. Untuk `reasoning_extraction`, [ubah prompt](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction) sebagai gantinya.
* `fallbacks` mencakup satu permintaan. Field ini tidak berlaku untuk panggilan model yang dilakukan oleh alat Anda.

## Pengaturan untuk setiap percobaan

Setiap percobaan dimulai dari permintaan asli, ditambah entrinya sendiri. Percobaan tidak pernah mewarisi satu sama lain. `messages`, `system`, `tools`, `tool_choice`, dan field lainnya dibawa tanpa perubahan.

Dengan beta `server-side-fallback-2026-07-01`, `output_config.effort`, `output_config.task_budget`, `thinking`, dan `speed` ditentukan dalam urutan berikut:

1. Nilai milik entri itu sendiri.
2. Nilai dari permintaan, jika model fallback mendukungnya.
3. Default model fallback, tanpa error.

Baris-baris pada [field `fallbacks`](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/requests#the-fallbacks-field) memberikan pengujian untuk setiap pengaturan.

* `null` pada sebuah entri melewati langkah 2, sehingga percobaan mendapatkan default model.
* `max_tokens` setiap percobaan hanya membatasi output-nya sendiri, sehingga total sebuah stream bisa lebih tinggi.
* Library klien yang mengirim field yang tidak diatur sebagai `null` akan menghapus pengaturan ini pada setiap entri. SDK tidak menyertakan field yang tidak diatur.
* `thinking` pada sebuah entri tidak boleh memiliki tipe `between_tools`.
* Ketika permintaan Claude Sonnet 5.5 dengan `between_tools` melakukan fallback ke Claude Sonnet 5, percobaan berjalan dengan `thinking: {"type": "disabled"}` dan tidak mengembalikan teks pemikiran.
* Nilai yang tidak valid pada field yang didukung tetap mengembalikan error 400, seperti `speed: "fast"` pada sebuah entri untuk model tanpa mode cepat.
* Respons tidak melaporkan hasil penentuan pengaturan sebuah percobaan, selain `usage.speed`. [Fallback dengan mode cepat](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fast-mode) membahas kecepatan.

## Beta

|  | `server-side-fallback-2026-07-01` | `server-side-fallback-2026-06-01` |
| ----- | ----- | ----- |
| `"default"` | Diterima | Error 400 |
| Daftar | Diterima | Diterima |
| `thinking`, effort, atau task budget yang tidak didukung | Beralih ke default model | Error 400. Atur seluruh field pada entri |
| `speed: "fast"` yang tidak didukung dari permintaan | Kecepatan standar | Kecepatan standar |
| `output_config` pada sebuah entri | Digabungkan per field | Menggantikan seluruh objek |
| `null` pada sebuah entri | Menghapus nilai. Untuk `max_tokens`, dianggap tidak diatur | Dianggap tidak diatur |

Dengan beta `server-side-fallback` lainnya, `fallbacks` mengembalikan error 400. Keduanya juga merupakan [beta kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption#betas), sehingga sebuah penolakan memiliki field token.

## Fitur lain

| Fitur | Dengan `fallbacks` |
| ----- | ----- |
| [Pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing) | Tidak diterima |
| Token [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) | Tidak diterima dalam permintaan yang sama. Penolakan tetap dapat mengembalikan token |
| [Fallback sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback) | SDK memunculkan error. Gunakan klien tanpa middleware |
| [Caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) | Cache dimiliki oleh satu model, sehingga model fallback tidak membaca cache model pertama |
| [Alat server](https://platform.claude.com/docs/id/agents-and-tools/tool-use/server-tools), [konektor MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector), [alat advisor](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool) | Dibawa. Model fallback dapat memanggilnya |
| [Penggunaan alat paksa](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools#forcing-tool-use) | Setiap model yang tercantum harus menerimanya |
| [Alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#fallback-models) | Setiap model yang tercantum harus mendukungnya. Perutean default melewati model yang tidak mendukungnya |
| [Perubahan di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#feature-availability) | Setiap model yang tercantum harus mendukung pesan `system`. Claude Sonnet 5 tidak mendukungnya |
| [Effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message) | Claude Opus 4.8 mengabaikannya, tanpa error. Ini adalah pesan `system`, sehingga aturan untuk perubahan di tengah percakapan berlaku |
| [Output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) | Format dibawa. Dengan `server-side-fallback-2026-07-01`, `output_config` atau `format` bernilai `null` pada sebuah entri akan menghapusnya. Dengan `server-side-fallback-2026-06-01`, `output_config` pada sebuah entri tanpa `format` akan menghapusnya. Setelah penolakan di tengah stream, JSON yang belum selesai dapat muncul sebelum blok `fallback`, jadi bacalah blok `text` terakhir. Permintaan dengan skema mungkin tidak mendapatkan fallback. Lihat [Output terstruktur dan penggunaan alat ketat](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses#structured-outputs-and-strict-tool-use) |
| [Tool runner](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner) | Berfungsi tanpa streaming. Sebuah stream dapat gagal setelah fallback |
| [Thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads#fallbacks) | Kirim `fallbacks` pada setiap permintaan dalam sebuah thread atau tidak sama sekali. Giliran yang ditulis oleh model fallback tidak disimpan. API mungkin melewati model fallback |
| [Compaction](https://platform.claude.com/docs/id/build-with-claude/compaction), [pengeditan konteks](https://platform.claude.com/docs/id/build-with-claude/context-editing) | Dibawa. Ringkasan yang ditolak tidak melakukan fallback |
| [Pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking) | Model fallback menjawab tanpa [blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models#thinking-blocks) yang tidak dapat dibacanya |
| Gambar dengan `"oversized_image": "error"` | Diperiksa di awal terhadap setiap model yang tercantum, dan ukuran target pada error sesuai untuk semuanya. Perutean default menghapus model yang akan [mengubah ukuran gambar](https://platform.claude.com/docs/id/build-with-claude/vision-coordinates#oversized-image-error) |
| [Penghitungan token](https://platform.claude.com/docs/id/build-with-claude/token-counting) | Tidak diterima. Hitung dengan ID setiap model |
| [Tingkat layanan](https://platform.claude.com/docs/id/api/service-tiers) | Setiap percobaan menggunakan `service_tier` dari permintaan |
| [Gambar dari alat MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector#handle-images-that-the-api-leaves-out) | Tidak disertakan setelah model fallback mengambil alih, tanpa error |
| [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals#server-side-fallback) | Model fallback memulai ulang teks yang terputus. Tidak ada fallback yang berjalan pada permintaan yang dilanjutkan setelah `max_tokens` atau batas waktu server |

## Selengkapnya tentang fallback sisi server

<CardGroup cols={2}>
  <Card title="Fallback sisi server" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback">
    Minta API mencoba ulang permintaan yang ditolak pada model lain dan mengembalikan satu respons.
  </Card>

  <Card title="Harga fallback sisi server" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/pricing">
    Cara setiap percobaan dari sebuah permintaan ditagih, dan di mana respons melaporkannya.
  </Card>

  <Card title="Pemecahan masalah fallback sisi server" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/troubleshooting">
    Perbaikan untuk permintaan yang tidak melakukan fallback, respons dari model yang tidak terduga, dan error pada field fallbacks.
  </Card>
</CardGroup>

## Referensi lainnya

<CardGroup cols={2}>
  <Card title="Respons fallback sisi server" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses">
    Isi respons setelah fallback, dengan dan tanpa streaming, serta apa yang harus dikirim kembali pada giliran berikutnya.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Streaming respons dengan fallback sisi server" icon="lightning" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/streaming-a-response-with-server-side-fallback">
    Tampilkan teks saat di-stream, tandai titik di mana model lain mengambil alih, dan temukan model yang menjawab.
  </Card>
</CardGroup>
