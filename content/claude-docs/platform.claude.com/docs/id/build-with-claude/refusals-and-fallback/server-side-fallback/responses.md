---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: daa2e3c7734a35dc676696e0e9ae1a2632f24f311ebc9b997a700a3f3803adfb
---

---
title: Respons fallback sisi server
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses
description: Isi respons setelah fallback, dengan dan tanpa streaming, serta apa yang harus dikirim kembali pada giliran berikutnya.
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

Jika permintaan mengaktifkan Resumable Messages, aturan yang berbeda menentukan blok mana yang tetap berada di `content`. Lihat [Aturan fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals#server-side-fallback) di Penolakan dan fallback dengan Resumable Messages.

## Model mana yang menjawab

`model` tingkat atas menyebutkan model yang menghasilkan pesan yang dikembalikan. Entri `fallback_message` di `usage.iterations` adalah sinyal bahwa model fallback telah berjalan.

| Giliran | Blok `fallback` | `usage.iterations` |
| ----- | ----- | ----- |
| Model yang diminta menjawab | Tidak ada | Tidak ada entri `fallback_message` |
| Model fallback menjawab | Satu untuk setiap model yang menolak | Entri `message` untuk setiap model yang menolak, lalu `fallback_message` |
| Setiap model menolak | Satu untuk setiap penyerahan | Sama, dan `stop_reason` adalah `refusal` |
| Sticky routing melayaninya | Tidak ada | `fallback_message`, dan tidak ada entri untuk model yang diminta |

Percobaan yang menjalankan alat server memiliki lebih dari satu entri.

```json
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "model": "claude-opus-4-8",
  "content": [
    {
      "type": "fallback",
      "from": { "model": "claude-fable-5" },
      "to": { "model": "claude-opus-4-8" },
      "trigger": { "type": "refusal", "category": "cyber" }
    },
    {
      "type": "text",
      "text": "Start with bounds checks on every copy into a buffer."
    }
  ],
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "stop_details": null,
  "usage": {
    "input_tokens": 412,
    "output_tokens": 264,
    "iterations": [
      {
        "type": "message",
        "model": "claude-fable-5",
        "input_tokens": 535,
        "output_tokens": 0,
        "cache_read_input_tokens": 0,
        "cache_creation_input_tokens": 0
      },
      {
        "type": "fallback_message",
        "model": "claude-opus-4-8",
        "input_tokens": 412,
        "output_tokens": 264,
        "cache_read_input_tokens": 0,
        "cache_creation_input_tokens": 0
      }
    ]
  }
}
```

## Blok `fallback`

(See `beta_fallback_block` on `beta/messages` in [the API reference](https://platform.claude.com/docs/id/api/beta/messages#beta_fallback_block).)

## Respons non-streaming

Blok `fallback` muncul lebih dulu, lalu konten model fallback. Setelah penolakan di tengah jalan, respons tidak menyertakan output model pertama, dan model fallback memulai tanpa output tersebut. Output itu tetap ditampilkan di `usage.iterations` dan tetap ditagih.

## Respons streaming

Percobaan ulang berlanjut di stream yang sama, dan tidak ada yang sudah Anda terima yang ditarik kembali.

| Penolakan | `message_start` menyebutkan | Yang menyusul |
| ----- | ----- | ----- |
| Sebelum ada output | Model fallback | Blok `fallback`, lalu jawabannya. Event pertama menunggu percobaan fallback dimulai |
| Di tengah jalan | Model yang diminta | Blok yang terbuka ditutup, blok `fallback` tiba, dan model fallback melanjutkan |

* Blok `fallback` adalah sebuah `content_block_start` dan sebuah `content_block_stop`, tanpa delta.
* Model fallback melanjutkan hanya dari blok `text` milik model pertama. Blok lainnya tetap berada di `content`, dan model fallback tidak membacanya. Permintaan dengan skema mungkin tidak mendapatkan fallback pada titik ini. Lihat [Output terstruktur dan penggunaan alat ketat](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses#structured-outputs-and-strict-tool-use).
* Setelah penolakan di tengah jalan, baca model dari `to.model` pada blok `fallback` terakhir atau dari entri `fallback_message` di `message_delta` terakhir.
* `usage.service_tier`, `usage.inference_geo`, dan `usage.speed` berasal dari `message_start`, sehingga menggambarkan percobaan yang membuka stream.

## Penggunaan alat

Model fallback dapat memanggil alat, sebagaimana model yang diminta.

Penolakan dalam stream tidak dicoba ulang selama blok penggunaan alat masih terbuka, baik untuk alat klien, alat server, maupun alat MCP. Penolakan dikembalikan, dan input blok yang terbuka dapat terpotong. Penolakan tersebut tetap dapat memiliki token untuk percobaan ulang Anda sendiri, sebagaimana dijelaskan di [Kapan penolakan memiliki token](https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption#when-a-refusal-has-a-token). Permintaan non-streaming tanpa skema akan dicoba ulang pada titik ini.

## Output terstruktur dan penggunaan alat ketat

Dengan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) atau [penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use), Anda dapat menerima penolakan tanpa percobaan fallback lebih lanjut. Hal ini berlaku ketika model yang diminta atau model fallback lebih baru dari Claude 5.5.

Kasus-kasus berikut berlaku dengan atau tanpa streaming:

* Penolakan datang setelah output yang tidak cocok dengan skema Anda. Jika output tersebut adalah pemanggilan alat, penolakan tidak membawa token [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit). Jika output tersebut berupa JSON, menukarkan token dapat mengembalikan error 400. Jika itu terjadi dan tidak ada alat server yang berjalan, kirim permintaan tanpa token. Jika alat server telah berjalan, kembalikan error tersebut ke pemanggil Anda, karena percobaan ulang akan menjalankan dan menagih alat itu lagi.
* Model yang diminta menerima skema Anda, tetapi API tidak dapat menegakkannya pada model fallback. Misalnya, skema memiliki [kata kunci yang bukan bagian dari JSON Schema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#schema-keywords). Atau permintaan melebihi batas skema model tersebut, yang [lebih ketat pada model Claude 5.5 dan yang lebih lama](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/earlier-models#complexity-limits). API tidak menolak permintaan semacam itu di awal.

Kasus-kasus berikut hanya berlaku pada stream:

* Penolakan memotong pemanggilan alat strict.
* Stream telah mengirimkan teks, dan permintaan memiliki format output JSON.

Jika permintaan memiliki skema dan model yang diminta adalah [model Claude 5.5 atau yang lebih lama](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/earlier-models), aturan berikut juga berlaku:

* Permintaan beralih ke model yang lebih baru dari Claude 5.5 hanya jika Anda mencantumkan model tersebut di `fallbacks`. Percobaan itu mengikuti aturan model tersebut, sehingga dalam kasus yang jarang terjadi percobaan itu berhenti dengan [`schema_enforcement_failed`](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting#schema-enforcement-failed).
* Dengan `fallbacks: "default"`, API melewati model yang lebih baru dari Claude 5.5, sehingga penolakan dapat tetap berlaku.
* Jika Anda mencantumkan model yang lebih baru dari Claude 5.5 dan permintaan memiliki alat server strict selain eksekusi kode, API mengembalikan error 400.

## Saat tidak ada fallback yang berjalan

Dalam kasus-kasus ini, respons adalah penolakan dari model sebelumnya, dan tidak ada entri berikutnya yang berjalan.

| Penyebab | `stop_details.recommended_model` |
| ----- | ----- |
| Model fallback terkena batas laju atau kelebihan beban | Model tersebut |
| Batas laju workspace sebesar 0 memblokir model fallback | `null` |
| Perutean default tidak memiliki model untuk kategori tersebut | `null` |
| Blok penggunaan alat terbuka dalam stream | `null` |
| Ringkasan compaction ditolak | `null` |

Pada Claude Opus 5.6 dan Claude Sonnet 5.6, fallback sisi server tidak pernah mencoba ulang penolakan `general_harms` atau `reasoning_extraction`, bahkan ketika Anda menyebutkan model fallback. Pada thread pesan, API [mungkin melewati model fallback](https://platform.claude.com/docs/id/build-with-claude/message-threads#fallbacks).

[Output terstruktur dan penggunaan alat ketat](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses#structured-outputs-and-strict-tool-use) mencantumkan kasus-kasus untuk permintaan dengan skema.

Error 429 atau 529 dari model fallback tidak dikembalikan. Error server setelah percobaannya dimulai akan dikembalikan, seperti pada permintaan langsung.

## Kirim kembali giliran tersebut

Kirim kembali giliran asisten dengan perubahan berikut. Perubahan ini hanya relevan setelah penolakan di tengah stream, ketika ada blok sebelum blok `fallback` terakhir.

| Blok | Pada giliran berikutnya |
| ----- | ----- |
| `fallback` | Pertahankan di posisi kemunculannya |
| Blok apa pun setelah blok `fallback` terakhir | Pertahankan |
| `text` | Pertahankan |
| `server_tool_use` sebelum blok `fallback` terakhir | Pertahankan bersama hasilnya. Hilangkan jika tidak memiliki hasil |
| `tool_use` sebelum blok `fallback` terakhir | Hilangkan dan jangan kirim `tool_result` untuknya |
| `thinking`, `redacted_thinking`, atau `connector_text` sebelum blok `fallback` terakhir | Hilangkan |

* Blok `fallback` hanya diterima dengan beta `server-side-fallback`, bahkan pada permintaan yang tidak menetapkan `fallbacks`.
* API menggunakan posisi blok untuk memvalidasi pemikiran di sekitarnya. Permintaan yang mengirim pemikiran dari kedua sisi akan ditolak jika blok tersebut hilang atau dipindahkan.
* Blok `connector_text` berisi teks yang dimiliki beberapa respons di antara pemanggilan alat.

## Sticky routing

Setelah model fallback menjawab, permintaan berikutnya untuk percakapan tersebut yang menetapkan `fallbacks` langsung diarahkan ke model itu. Model yang diminta tidak berjalan dan tidak ditagih.

* **Kecocokan:** Permintaan harus dimulai dengan `system`, `tools`, dan pesan yang sama, serta harus menyebutkan model yang sama.
* **Entri:** Pengaturan entri model tersebut di `fallbacks` yang berlaku.
* **Cakupan:** Satu workspace.
* **Durasi:** Sekitar 1 jam sejak permintaan terakhir yang dilayaninya.
* **Penyimpanan:** Hash dari awal percakapan dan ID model. Kontennya tidak disimpan. Tidak ada yang dicatat di bawah “zero data retention” (retensi data nol), atau ZDR, maupun dengan kunci enkripsi yang dikelola pelanggan, sehingga permintaan tersebut tidak memiliki sticky routing.
* **Thread:** Permintaan yang melanjutkan thread pesan tidak pernah memulai atau menggunakannya.
* **Upaya terbaik:** Model yang diminta dapat berjalan lagi kapan saja, sehingga kode Anda harus menangani kedua kemungkinan.
* **Stream:** Routing diterapkan sebelum stream dibuka, sehingga `message_start` menyebutkan model fallback.

## Batas laju

Setiap percobaan yang berjalan dihitung terhadap batas modelnya sendiri, termasuk percobaan yang menolak. Giliran yang dilayani oleh sticky routing hanya dihitung terhadap batas model fallback. Percobaan yang diblokir oleh batas laju tidak menggunakan token dan dihitung sebagai satu permintaan.

## Selengkapnya tentang fallback sisi server

<CardGroup cols={2}>
  <Card title="Fallback sisi server" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback">
    Minta API mencoba ulang permintaan yang ditolak pada model lain dan mengembalikan satu respons.
  </Card>

  <Card title="Harga fallback sisi server" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/pricing">
    Cara setiap percobaan dari sebuah permintaan ditagih, dan di mana respons melaporkannya.
  </Card>

  <Card title="Pemecahan masalah fallback sisi server" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/troubleshooting">
    Perbaikan untuk permintaan yang tidak beralih ke fallback, respons dari model yang tidak terduga, dan error pada field fallbacks.
  </Card>
</CardGroup>

## Referensi lainnya

<CardGroup cols={2}>
  <Card title="Permintaan fallback sisi server" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/requests">
    Aturan untuk field fallbacks, cara pengaturan setiap percobaan ditentukan, dan cara kerjanya dengan fitur lain.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Streaming respons dengan fallback sisi server" icon="lightning" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/streaming-a-response-with-server-side-fallback">
    Tampilkan teks saat di-stream, tandai titik ketika model lain mengambil alih, dan temukan model yang menjawab.
  </Card>
</CardGroup>
