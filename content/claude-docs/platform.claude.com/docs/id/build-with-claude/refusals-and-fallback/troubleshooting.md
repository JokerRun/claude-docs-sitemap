---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/troubleshooting
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: ab9b09bb8168cfd4ee9ae63c4c91538d465fc315a65cf689b83d99dfb0006c5d
---

---
title: Pemecahan masalah penolakan dan fallback
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/troubleshooting
description: Perbaikan untuk respons kosong, penolakan berulang, dan penolakan yang tidak dicoba ulang oleh fallback apa pun.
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

## Respons kosong, dan tidak ada error yang muncul

Periksa apakah `stop_reason` bernilai `refusal` sebelum Anda membaca `content`. Penolakan adalah respons 200, dan penolakan yang terjadi sebelum ada output memiliki array `content` yang kosong.

## Permintaan yang tidak berbahaya ditolak

Coba ulang permintaan tersebut pada model lain, dengan [fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback), [fallback sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback), atau kode Anda sendiri, seperti dalam [Mencoba ulang permintaan yang ditolak pada model lain](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model). Pekerjaan yang tidak berbahaya di bidang keamanan, ilmu hayati, machine learning, dan matematika dapat termasuk dalam salah satu [kategori penolakan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories). Jika hal itu menghambat pekerjaan organisasi Anda, [Pekerjaan keamanan dan ilmu hayati](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#security-and-life-sciences-work) menautkan program tempat Anda dapat mengajukan permohonan. Untuk matematika, lihat [Penolakan riset matematika](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#math-research-refusals).

## Setiap giliran percakapan berikutnya ditolak

Hapus giliran yang ditolak, ubah kata-katanya, atau lanjutkan pada model yang menjawab percobaan ulang. Percakapan yang masih memuat giliran yang ditolak akan terus mendapatkan penolakan dari model yang sama. Dalam thread pesan, mulailah thread lain, seperti yang dijelaskan dalam [Thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads#after-a-refusal).

## Permintaan ditolak dengan `reasoning_extraction`

Hapus instruksi yang meminta Claude untuk menuliskan penalarannya di dalam respons, lalu baca ringkasan [pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking) sebagai gantinya. Periksa prompt sistem, Skills, deskripsi alat, skema output, dan contoh. [Ekstraksi penalaran](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction) mencantumkan kata-kata yang menyebabkan kategori ini.

## `category` dan `explanation` bernilai `null`

Buat percabangan berdasarkan `stop_reason` dan tampilkan pesan Anda sendiri. Penolakan yang tidak dipetakan ke kategori bernama mana pun memiliki `null` di kedua field, dan hal itu tidak berubah saat dicoba ulang.

## Fallback sudah disiapkan, tetapi penolakan tetap dikembalikan

Temukan penyebabnya dalam respons, lalu coba ulang sendiri pada model lain jika kategorinya mengizinkan. Kemungkinan penyebabnya, dari yang paling umum:

* **Setiap model menolak:** Respons tersebut adalah penolakan dari model terakhir, dan `model` menyebutkan model tersebut.
* **Tidak ada fallback yang melayani kategori tersebut:** Dengan fallback sisi server disetel ke `"default"`, beberapa kategori tidak memiliki model yang direkomendasikan. Pada Claude Opus 5.6 dan Claude Sonnet 5.6, fallback sisi server tidak pernah mencoba ulang penolakan `general_harms` atau `reasoning_extraction`, bahkan ketika Anda menyebutkan model fallback.
* **Model fallback tidak dapat berjalan:** `stop_details.recommended_model` menyebutkan sebuah model ketika model tersebut terkena batas laju atau kelebihan beban. [Saat tidak ada fallback yang berjalan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses#when-no-fallback-runs) mencantumkan kasus-kasus lainnya.
* **Permintaan melewati fallback:** Handler percobaan ulang, background worker, atau subagent mengirimkannya tanpa fallback. Middleware sisi klien hanya menangani panggilan ke metode Messages beta.

## Hasil batch tidak menunjukkan error, tetapi beberapa tidak memiliki jawaban

Periksa `stop_reason` pada setiap hasil yang berhasil. Permintaan batch yang ditolak memiliki tipe hasil `succeeded`. [Mencoba ulang permintaan batch yang ditolak](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-refused-batch-requests) menunjukkan cara mengumpulkan dan mengirim ulang permintaan tersebut.

## Tips debugging

* **Catat kategorinya:** Rekam `stop_details.category` (java, php: `stopDetails.category`; csharp, go: `StopDetails.Category`) dan `model` untuk setiap penolakan, untuk melihat prompt dan model mana yang menghasilkannya.
* **Baca trace:** Dengan [API tracing](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api), span suatu permintaan memuat kategori penolakan dan model yang melayani permintaan tersebut.
* **Minta bantuan:** Jika permintaan yang sudah diubah kata-katanya masih ditolak, [hubungi dukungan](https://support.claude.com/en/articles/9015913-how-to-get-support) dan sertakan [ID permintaan](https://platform.claude.com/docs/id/api/errors#request-id).

## Selengkapnya tentang penolakan dan fallback

<CardGroup cols={2}>
  <Card title="Penolakan dan fallback" icon="shield" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback">
    Seperti apa permintaan yang ditolak, dan cara mendapatkan jawaban dari model lain.
  </Card>

  <Card title="Harga penolakan dan fallback" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/pricing">
    Penolakan mana yang ditagih, dan apa yang ditambahkan oleh percobaan ulang pada model lain.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Respons penolakan" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/responses">
    Field-field dari sebuah penolakan, kapan penolakan tiba, dan bagaimana penolakan ditampilkan dalam batch, thread, compaction, dan Managed Agents.
  </Card>

  <Card title="Kategori penolakan" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories">
    Apa yang dicakup oleh setiap nilai kategori penolakan, model mana yang mengembalikannya, dan cara menanganinya.
  </Card>

  <Card title="Model fallback" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models">
    Model mana yang dapat mengambil alih permintaan yang ditolak, dan apa yang perlu diubah dalam permintaan ketika hal itu terjadi.
  </Card>

  <Card title="Fallback dengan mode cepat" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fast-mode">
    Kecepatan apa yang digunakan oleh percobaan fallback, dan apa yang perlu disetel untuk setiap cara fallback.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Mencoba ulang permintaan yang ditolak pada model lain" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model">
    Deteksi penolakan dalam kode Anda sendiri, kirim permintaan ke model kedua, dan lanjutkan percakapan di sana.
  </Card>
</CardGroup>
