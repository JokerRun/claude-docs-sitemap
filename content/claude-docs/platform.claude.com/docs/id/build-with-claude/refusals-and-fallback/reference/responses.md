---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/responses
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: e7d0bf848ccc1b0f58c2c99ddb31c7889a99157d0e4ba8ba0c7293b6b42ab337
---

---
title: Respons penolakan
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/responses
description: Field-field dalam penolakan, kapan penolakan tiba, dan bagaimana penolakan muncul dalam batch, thread, compaction, dan Managed Agents.
featureMetadata:
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-haiku-5-5
  supportedPlatforms:
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

## Detail penghentian

Penolakan adalah respons 200 dengan `stop_reason: "refusal"`.

(See `refusal_stop_details.category` on `messages` in [the API reference](https://platform.claude.com/docs/id/api/messages#refusal_stop_details.category).)

(See `refusal_stop_details.explanation` on `messages` in [the API reference](https://platform.claude.com/docs/id/api/messages#refusal_stop_details.explanation).)

(See `beta_refusal_stop_details.recommended_model` on `beta/messages` in [the API reference](https://platform.claude.com/docs/id/api/beta/messages#beta_refusal_stop_details.recommended_model).)

* Untuk mendeteksi penolakan, periksa `stop_reason`, bukan `content`, `category`, atau `explanation`.
* `category` dan `explanation` keduanya bernilai `null` ketika penolakan tidak dipetakan ke kategori bernama apa pun. Itu adalah nilai final, bukan placeholder.
* `explanation` digunakan untuk ditampilkan. Jangan melakukan parsing terhadapnya.
* `category` digunakan untuk kode Anda. Terima nilai yang tidak Anda kenali. [Kategori penolakan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories) menjelaskan cara menangani masing-masing.
* `stop_details` bernilai `null` untuk setiap alasan berhenti lainnya.
* `fallback_credit_token` dan `fallback_has_prefill_claim` ada jika menggunakan salah satu [beta kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption#betas).
* `recommended_model` hanya ada pada permintaan yang menetapkan `fallbacks`. Ini adalah petunjuk, dan permintaan tersebut mungkin tidak valid untuk model itu.

Dengan [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption) diaktifkan, setiap respons memiliki `stop_details`, dan `type`-nya mengulang `stop_reason`. [Respons dan stream Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption-responses#stop-reasons) berisi field-fieldnya.

## Kapan penolakan tiba

| Tiba | `content` | Apa yang harus dilakukan |
| ----- | ----- | ----- |
| Sebelum output apa pun | Kosong | Tidak ada yang perlu disimpan |
| Di tengah jalan | Blok yang dihasilkan sebelum penolakan | Buang blok tersebut. Blok tersebut tidak lengkap |

* Jangan jalankan pemanggilan alat dari respons yang ditolak. Penolakan dapat muncul setelah blok `tool_use` yang lengkap, dan kemudian menggantikan `stop_reason: "tool_use"`.
* Dalam stream, `stop_reason` dan `stop_details` tiba di `delta` dari event `message_delta`.
* Permintaan yang ditolak dihitung terhadap “rate limit” (batas laju) dalam kedua kasus. [Harga penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/pricing) menjelaskan mana yang ditagih.

## Jenis-jenis penolakan

| Jenis | Respons | Memicu fallback |
| ----- | ----- | ----- |
| Classifier keamanan menolak | 200, dengan `stop_reason: "refusal"` | Ya |
| Claude menolak dengan kata-katanya sendiri | 200, dengan teks biasa | Tidak |
| Validasi input atau hak cipta menolak permintaan | Error 400 | Tidak |
| Batas laju, kelebihan beban, atau error server | Error 429, 529, atau 500 | Tidak |

## Melanjutkan setelah penolakan

Mengirim permintaan yang sama ke model yang sama biasanya menghasilkan penolakan lagi. Begitu juga dengan menambahkan giliran ke percakapan yang masih memuat giliran yang ditolak. Lakukan salah satu dari berikut:

* Hapus giliran yang ditolak, ubah susunan kalimatnya, atau bersihkan riwayat.
* Kirim permintaan ke salah satu [model fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models) dan pertahankan percakapan pada model yang memberikan jawaban.

Penolakan `reasoning_extraction` hanya dapat menggunakan opsi pertama. Anggarkan percobaan ulang untuk setiap permintaan, karena satu giliran pengguna dapat menghasilkan beberapa penolakan, misalnya dari agen dan subagennya.

## Permintaan batch

* Permintaan yang ditolak memiliki `result.type: "succeeded"`, dan pesannya memiliki `stop_reason: "refusal"` serta objek `stop_details` yang sama.
* Batch tidak menerima `fallbacks`. Dengan beta `server-side-fallback`, pembuatan batch gagal dengan error 400 yang menyebutkan permintaan tersebut. Tanpa beta itu, permintaan tersebut kembali sebagai hasil error.

[Penukaran kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption#when-a-refusal-has-a-token) membahas token kredit, dan [Mencoba ulang permintaan batch yang ditolak](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-refused-batch-requests) menunjukkan cara mencoba ulang.

## Thread pesan

Mulai thread lain setelah penolakan. Helper thread SDK melakukan ini untuk Anda. [Thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads#after-a-refusal) berisi aturannya, pengecualian untuk ringkasan yang ditolak, dan fallback sisi server dalam thread.

## Compaction

Safeguard berlaku untuk panggilan yang menulis ringkasan. Ketika safeguard menolaknya, `stop_reason` bernilai `refusal` dan tidak ada ringkasan, jadi simpan pesan-pesan aslinya. Dengan [compaction ambang batas](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold), respons memiliki blok `compaction` yang `content`-nya bernilai `null`. Tidak ada fallback yang dijalankan untuk ringkasan yang ditolak.

## Output terstruktur

Penolakan lebih diutamakan daripada skema, sehingga output mungkin tidak sesuai dengan skema tersebut. Periksa `stop_reason` sebelum Anda melakukan parsing. Field skema yang meminta penalaran Claude dapat menyebabkan penolakan karena [ekstraksi penalaran](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction).

## Managed Agents

Penolakan mengakhiri giliran, dan sesi menjadi idle. [Event `session.status_idle`](https://platform.claude.com/docs/id/api/beta/sessions/events/stream) melaporkannya.

(See `beta_managed_agents_session_refusal` on `beta/sessions/events` in [the API reference](https://platform.claude.com/docs/id/api/beta/sessions/events#beta_managed_agents_session_refusal).)

(See `beta_managed_agents_session_refusal_stop_details` on `beta/sessions/events` in [the API reference](https://platform.claude.com/docs/id/api/beta/sessions/events#beta_managed_agents_session_refusal_stop_details).)

* Anggap giliran ditolak ketika `stop_reason.type` atau `stop_details.type` bernilai `refusal`. Salah satunya bisa menjadi satu-satunya tanda.
* `stop_details` bernilai `null` pada setiap giliran yang tidak ditolak.
* Pada Managed Agents yang di-host sendiri, server Anda dapat meminta model fallback untuk Anda, seperti yang dijelaskan di [Fallback model](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider/feature-support#model-fallback).
* Dengan alat asinkron, event idle berikutnya dapat mengulang penolakan. [Aturan skrip dan thread untuk alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools-rules) berisi aturan tersebut.

## Selengkapnya tentang penolakan dan fallback

<CardGroup cols={2}>
  <Card title="Penolakan dan fallback" icon="shield" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback">
    Seperti apa permintaan yang ditolak, dan cara mendapatkan jawaban dari model lain.
  </Card>

  <Card title="Harga penolakan dan fallback" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/pricing">
    Penolakan mana yang ditagih, dan apa yang ditambahkan oleh percobaan ulang pada model lain.
  </Card>

  <Card title="Pemecahan masalah penolakan dan fallback" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/troubleshooting">
    Perbaikan untuk respons kosong, penolakan berulang, dan penolakan yang tidak dicoba ulang oleh fallback mana pun.
  </Card>
</CardGroup>

## Referensi lainnya

<CardGroup cols={2}>
  <Card title="Kategori penolakan" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories">
    Apa yang dicakup oleh setiap nilai kategori penolakan, model mana yang mengembalikannya, dan cara menanganinya.
  </Card>

  <Card title="Model fallback" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models">
    Model mana yang dapat mengambil alih permintaan yang ditolak, dan apa yang perlu diubah dalam permintaan ketika hal itu terjadi.
  </Card>

  <Card title="Fallback dengan mode cepat" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fast-mode">
    Pada kecepatan berapa upaya fallback dijalankan, dan apa yang harus diatur untuk setiap cara fallback.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Mencoba ulang permintaan yang ditolak pada model lain" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model">
    Deteksi penolakan dalam kode Anda sendiri, kirim permintaan ke model kedua, dan pertahankan percakapan di sana.
  </Card>
</CardGroup>
