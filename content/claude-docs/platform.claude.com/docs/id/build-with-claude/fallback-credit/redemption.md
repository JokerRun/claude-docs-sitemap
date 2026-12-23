---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 6ff8c3e754b2bbbb354e8453cee6d27cd75510ec5df1366364502d0aed48757e
---

---
title: Penukaran kredit fallback
url: https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption
description: Kapan penolakan memiliki token kredit, apa yang harus dicocokkan oleh percobaan ulang, dan bagaimana setiap mode dan platform menanganinya.
featureMetadata:
  status: beta
  betaHeader: fallback-credit-2026-07-01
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
    Amazon Bedrock:
      availability: beta
      note: Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, token terikat pada identitas pemanggil Anda (tidak ada workspace).
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, token terikat pada identitas pemanggil Anda (tidak ada workspace).
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed):
      availability: beta
      note: Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, token terikat pada identitas pemanggil Anda (tidak ada workspace).
    Microsoft Foundry: beta
---

## Beta

Kirim salah satu dari beta ini pada permintaan yang mungkin ditolak dan satu pada percobaan ulang. Keduanya tidak harus sama. Hasilnya adalah objek `usage.fallback_credit`.

| Beta | Field token pada penolakan | Bentuk objek dan hasil |
| ----- | ----- | ----- |
| `fallback-credit-2026-07-01` | Ya | Ya |
| `fallback-credit-2026-06-01` | Ya | Tidak |
| `server-side-fallback-2026-07-01` | Ya | Tidak |
| `server-side-fallback-2026-06-01` | Ya | Tidak |

Amazon Bedrock dan Claude Models on Google Cloud (Google managed) mengembalikan error 400 untuk `server-side-fallback-2026-07-01`.

## Kapan penolakan memiliki token

`stop_details.fallback_credit_token` memiliki nilai hanya jika semua kondisi berikut terpenuhi. Jika tidak, field tersebut dan `fallback_has_prefill_claim` bernilai `null`.

* Model mendukung [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit#feature-availability).
* Permintaan membaca token dari cache atau menghasilkan output yang dapat dilanjutkan oleh model lain.
* Permintaan bukan bagian dari batch.
* Penolakan tidak terjadi setelah pemanggilan alat yang tidak cocok dengan skema Anda, seperti yang dijelaskan dalam [Output terstruktur dan penggunaan alat ketat](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses#structured-outputs-and-strict-tool-use).
* Permintaan tidak mengaktifkan `resumption`. Jika mengaktifkannya, [lanjutkan pada model lain](https://platform.claude.com/docs/id/build-with-claude/resumption-refusals#retry-on-another-model).

Dalam stream, kedua field tiba di `message_delta` terakhir. Token yang hanya berasal dari output parsial memungkinkan percobaan ulang untuk melanjutkan, tetapi tidak memberikan kredit apa pun. Percobaan ulang yang juga ditolak dapat mengembalikan token baru.

## Field token

(See `create.fallback_credit_token` on `beta/messages/create` in [the API reference](https://platform.claude.com/docs/id/api/beta/messages/create#create.fallback_credit_token).)

## Bentuk percobaan ulang

(See `beta_refusal_stop_details.fallback_has_prefill_claim` on `beta/messages` in [the API reference](https://platform.claude.com/docs/id/api/beta/messages#beta_refusal_stop_details.fallback_has_prefill_claim).)

* Dengan `true`, permintaan yang tidak diubah juga dapat menukarkan token, kecuali alat server atau MCP berjalan sebelum penolakan.
* `output_format` juga mewakili `output_config.format`, dan `tool_choice` yang dipaksakan memiliki tipe `any` atau `tool`.
* Field ini bisa tidak ada meskipun token memiliki nilai. [Platform cloud](https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption#cloud-platforms) menjelaskan di mana hal ini terjadi, dan bentuk mana yang harus dikirim.
* Pemikiran tetap aktif untuk respons yang dilanjutkan hanya jika output parsial berakhir dengan hasil alat server atau MCP. Jika tidak, model langsung melanjutkan teks.

### Konten yang dikirim kembali

Jika token dapat melanjutkan respons, `content` hanya berisi output model, dan penjelasannya ada di `stop_details.explanation`. Lakukan perubahan berikut, secara berurutan:

1. Hilangkan setiap blok `tool_use` klien yang tidak memiliki `tool_result`.
2. Hilangkan blok `fallback` dari server-side fallback sebelumnya. Untuk mempertahankannya, kirim beta `server-side-fallback`, yang dibutuhkan oleh blok tersebut.
3. Jika blok terakhir adalah `text`, hapus spasi kosong di akhirnya.

## Field yang harus cocok

API membandingkan permintaan yang telah di-parse, sehingga urutan kunci dan spasi kosong tidak berpengaruh.

| Aturan | Field |
| ----- | ----- |
| Harus cocok | `system`, `messages`, `tools`, `tool_choice`, `thinking`, `cache_control`, `output_config`, `mcp_servers`, `context_management`, dan `container` |
| Dapat diubah | `model`, `max_tokens`, `stop_sequences`, `stream`, `metadata`, `service_tier` |
| Dapat dihapus, tidak dapat ditambahkan | `speed: "fast"`. Hanya dapat dipertahankan jika model fallback memiliki mode cepat |
| Harus dihapus | `fallbacks` |

* Jangan hapus blok `thinking`, `redacted_thinking`, atau `connector_text` dari giliran sebelumnya. API menanganinya.
* Pada Claude API, Claude Platform on AWS, dan Microsoft Foundry, percobaan ulang dapat mengubah, menambahkan, atau menghapus `output_config.effort` tingkat atas, kecuali token berasal dari thread pesan atau percobaan ulang juga harus menghilangkan `thinking` atau `output_config.task_budget`.
* Jika permintaan yang ditolak tidak menyertakan `thinking`, percobaan ulang dapat mengirim `{"type": "disabled"}`, kecuali percobaan ulang juga menghilangkan field berdasarkan aturan berikutnya.
* Token dari permintaan dengan `server-side-fallback-2026-07-01` juga memungkinkan percobaan ulang untuk menghilangkan `thinking`, `output_config.effort`, atau `output_config.task_budget` ketika model fallback menolak nilai tersebut. Hapus field tersebut. Jangan ganti dengan nilai lain.
* Dengan token lainnya, pengaturan yang ditolak oleh model fallback membuat tidak ada percobaan ulang yang valid, selain effort dan speed. Lakukan percobaan ulang tanpa token.

### Beta yang harus cocok

Kirim beta yang sama pada kedua permintaan. Jangan menambahkan atau menghapus beta karena modelnya. Beta berikut dikecualikan:

* Beta `server-side-fallback` dan `fallback-credit`. Percobaan ulang tetap membutuhkan salah satunya.
* `fast-mode-2026-02-01`, pada Claude API. Pada Claude Models on Google Cloud (Google managed), percobaan ulang harus menghilangkannya.
* `thinking-binding-controls-2026-08-01`, kecuali pada Amazon Bedrock dan Claude Models on Google Cloud (Google managed).

`context-1m-2025-08-07` tidak berpengaruh pada model yang “context window” (jendela konteks)-nya sebesar 1M token, jadi jangan sertakan pada kedua permintaan.

## Mode penukaran

|  | `strict` | `best_effort` |
| ----- | ----- | ----- |
| Pemeriksaan token gagal | Error 400, dan tidak ada yang ditagih | Percobaan ulang dilayani dengan harga normal |
| Penukaran tidak tersedia | Error 529 | Percobaan ulang dilayani dengan harga normal |
| Token harus melanjutkan respons, tetapi percobaan ulang tidak melakukannya | Error 400 | Dilayani, sehingga alat server berjalan dan ditagih lagi |
| Respons yang dilanjutkan dengan token yang gagal | Error 400 | Error 400 pada model yang menolak prefill |

Selain dua kegagalan yang dicantumkan oleh `mode`, respons yang dilanjutkan untuk permintaan yang tidak dapat dilanjutkan mengembalikan error 400 di kedua mode.

## Hasil

(See `beta_fallback_credit_usage` on `beta/messages` in [the API reference](https://platform.claude.com/docs/id/api/beta/messages#beta_fallback_credit_usage).)

Dalam stream, objek ini tiba di `message_start` dan lagi di `message_delta` terakhir. Objek ini hanya menjelaskan respons tersebut.

| `reason` | Arti | Untuk menukarkan dalam 5 menit |
| ----- | ----- | ----- |
| `body_mismatch` | Sebuah field, pesan, atau beta berbeda dari permintaan yang ditolak | Pulihkan atau hilangkan pesan asisten yang Anda tambahkan |
| `variant_fields_present` | Model fallback tidak menerima beberapa pengaturan | Hapus field di `remove_to_redeem` |
| `continuation_only` | Alat server berjalan, dan percobaan ulang tidak melanjutkan respons | Tambahkan `content` yang ditolak |
| `invalid_target_model` | Model bukan model fallback yang diizinkan untuk penolakan ini | Gunakan [model yang diizinkan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models) |
| `wrong_organization`, `wrong_workspace`, `wrong_platform` | Token diterbitkan di tempat lain | Lakukan percobaan ulang dari tempat asal penolakan |
| `temporarily_unavailable` | Token tidak dapat diperiksa | Kirim permintaan yang sama lagi |
| `expired` | 5 menit telah berlalu, atau token sekali pakai tidak dapat digunakan | Tidak mungkin |
| `reprice_unavailable`, `not_enabled` | Permintaan dilayani tanpa kredit. Keduanya muncul di mode mana pun | Tidak ada yang perlu diubah |
| `continuation_excluded` | Tidak dikembalikan, karena kasus tersebut merupakan error 400 di kedua mode | Tidak ada yang perlu ditangani |

## Cakupan dan masa berlaku

| Batas | Nilai | Saat mencapai batas |
| ----- | ----- | ----- |
| Masa berlaku | 5 menit sejak penolakan | Error 400, atau `expired` |
| Cakupan | Organisasi dan workspace yang menerima penolakan | Error 400, atau `wrong_organization` atau `wrong_workspace` |
| Penggunaan | Berapa pun dalam masa berlaku. 1 untuk token dari thread pesan | Error 400, atau `expired` |

Di luar thread pesan, token bersifat stateless: API tidak menyimpan apa pun tentangnya. Tidak ada endpoint yang membaca atau mencabut token. Penghitungan token menolak field ini.

## Thread pesan

Dengan [thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads), permintaan yang ditolak mengembalikan token sekali pakai. Lakukan percobaan ulang dengan permintaan yang membuat thread atau tidak menggunakan thread. Kirim seluruh percakapan dengan `system` dan `tools` yang berlaku. Permintaan lanjutan tidak dapat menukarkan token. Kegagalan seperti timeout dapat menghabiskan token tanpa pemberitahuan.

## Platform cloud

| Platform | Perbedaan |
| ----- | ----- |
| Amazon Bedrock | Token terikat pada identitas pemanggil Anda dan hanya dapat ditukarkan dengan permintaan yang tidak diubah |
| Claude Models on Google Cloud (Google managed) | Token terikat pada identitas pemanggil Anda dan hanya dapat ditukarkan dengan permintaan yang tidak diubah |
| Microsoft Foundry | Token terikat pada organisasi dan workspace, seperti pada Claude API |

Pada platform ini, `fallback_has_prefill_claim` bisa tidak ada meskipun token memiliki nilai. Pada Microsoft Foundry, coba lanjutkan respons terlebih dahulu, lalu permintaan yang tidak diubah. Pada dua platform lainnya, kirim permintaan yang tidak diubah. Token dari Amazon Bedrock atau Claude Models on Google Cloud (Google managed) hanya dapat ditukarkan pada platform yang menerbitkannya.

## Selengkapnya tentang kredit fallback

<CardGroup cols={2}>
  <Card title="Kredit fallback" icon="scales" href="https://platform.claude.com/docs/id/build-with-claude/fallback-credit">
    Coba ulang permintaan yang ditolak pada model lain tanpa membayar dua kali untuk menyimpan percakapan di cache.
  </Card>

  <Card title="Harga kredit fallback" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/fallback-credit/pricing">
    Apa yang dikurangi kredit dari tagihan percobaan ulang, dan di mana respons menunjukkannya.
  </Card>

  <Card title="Pemecahan masalah kredit fallback" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/fallback-credit/troubleshooting">
    Perbaikan untuk token yang tidak ada, kredit yang tidak diterapkan, dan setiap error yang dapat dikembalikan oleh percobaan ulang.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Memulihkan dari percobaan ulang kredit fallback yang ditolak" icon="scales" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/recovering-from-a-rejected-fallback-credit-retry">
    Turun bertahap melalui percobaan ulang yang lebih sederhana ketika API menolak token kredit, tanpa menjalankan alat server dua kali.
  </Card>
</CardGroup>
