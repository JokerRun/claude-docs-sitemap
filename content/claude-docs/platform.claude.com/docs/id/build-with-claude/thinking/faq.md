---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking/faq
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: cd46053bae83f46982c0301143c4afa91aa56fa367f470916201cbf3df481aee
---

---
title: FAQ pemikiran
url: https://platform.claude.com/docs/id/build-with-claude/thinking/faq
description: Jawaban singkat tentang apa yang ditampilkan pemikiran, berapa biayanya, serta apa yang perlu disimpan dan dikirim kembali.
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

## Apakah teks dalam blok pemikiran adalah apa yang sebenarnya dipikirkan Claude?

Tidak, itu adalah ringkasan. Model lain menulisnya dari pemikiran lengkap Claude, dan ringkasan tersebut mempertahankan ide-ide utamanya. Tidak ada nilai `display` yang mengembalikan pemikiran mentah. Dalam kasus langka ketika Anda membutuhkannya, [hubungi tim penjualan Anthropic](mailto:sales@anthropic.com).

## Apakah menyembunyikan pemikiran membuat respons lebih murah atau lebih cepat?

Lebih cepat dalam stream, tetapi tidak lebih murah. Anda membayar pemikiran lengkap dengan nilai `display` apa pun. Dengan `"omitted"`, API tidak mengirimkan teks pemikiran sebelum jawaban yang di-stream, sehingga jawaban dapat dimulai lebih cepat.

## Apakah Claude berpikir pada setiap permintaan?

Tidak. Dengan [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive), Claude menentukan untuk setiap permintaan apakah akan berpikir. Satu percakapan dapat memiliki giliran dengan pemikiran dan giliran tanpa pemikiran. Claude Fable 5.2 berpikir sebelum hampir setiap balasan pada effort `high` dan yang lebih tinggi.

## Apakah pemikiran membuat setiap jawaban lebih baik?

Tidak. Pemikiran paling membantu ketika jawaban bergantung pada langkah-langkah, seperti dalam matematika, pemrograman, analisis, dan pekerjaan agen. Pencarian sederhana atau label singkat hanya mendapat sedikit manfaat, dan Claude hanya sedikit berpikir tentang hal-hal tersebut. Pemikiran tidak menambahkan fakta yang tidak dimiliki Claude.

## Apakah saya masih perlu meminta Claude untuk berpikir langkah demi langkah?

Tidak. Mulailah tanpa instruksi tersebut, karena pemikiran sudah melakukan pekerjaan itu. Jika jawabannya dangkal, naikkan [effort](https://platform.claude.com/docs/id/build-with-claude/effort) terlebih dahulu. Kemudian, [arahkan pemikiran dari prompt](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive#steer-thinking-from-the-prompt).

## Apakah saya harus menyimpan blok pemikiran dan mengirimkannya kembali?

Ya, selama tool loop. Pada giliran lain, hal ini direkomendasikan, karena model yang mempertahankan blok sebelumnya menggunakan penalaran tersebut. [Kirim kembali blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#send-thinking-blocks-back), di Blok pemikiran, berisi aturannya.

## Dapatkah saya mengirim blok pemikiran ke model atau platform lain?

Ya, kirimkan tanpa perubahan. API membuang blok yang tidak dapat dibaca oleh model dan tidak menagihnya. [Beralih model dan kembali lagi](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#switching-models) menjelaskan peralihan mana yang mempertahankan penalaran.

## Apa perbedaan pemikiran dengan effort?

Pemikiran adalah pekerjaan yang dilakukan Claude sebelum menjawab. [Effort](https://platform.claude.com/docs/id/build-with-claude/effort) menetapkan berapa banyak token yang digunakan Claude untuk seluruh respons, termasuk seberapa sering dan seberapa dalam ia berpikir. `adaptive` adalah jenis pemikiran, bukan tingkat effort.

## Selengkapnya tentang pemikiran

<CardGroup cols={2}>
  <Card title="Pemikiran" icon="brain" href="https://platform.claude.com/docs/id/build-with-claude/thinking">
    Biarkan Claude bernalar melalui suatu masalah sebelum menjawab, dan pilih seberapa banyak penalaran tersebut yang Anda lihat.
  </Card>

  <Card title="Harga" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/thinking/pricing">
    Bagaimana token pemikiran ditagih, di mana respons melaporkannya, dan cara membatasi biaya pemikiran.
  </Card>

  <Card title="Pemecahan masalah" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting">
    Perbaiki blok pemikiran yang kosong atau hilang, jawaban yang terpotong, cache hit yang hilang, dan error tentang blok pemikiran.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Konfigurasi pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration">
    Field `thinking`, apa yang dilakukan setiap model dengan setiap nilai, default tampilan, dan batasan yang berlaku dengan pemikiran.
  </Card>

  <Card title="Blok pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks">
    Blok pemikiran dan blok pemikiran yang disamarkan dalam respons, ringkasan dan signature-nya, cara keduanya di-stream, dan cara mengirimkannya kembali.
  </Card>

  <Card title="Pemikiran dengan penggunaan alat" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/tool-use">
    Cara kerja pemikiran dalam tool loop, dengan blok yang perlu dikirim kembali, perubahan selama satu giliran, pilihan alat, dan di mana pemikiran muncul.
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
    Bangun agen inventaris kecil yang bernalar di antara panggilan alat dan mempertahankan penalarannya dari satu giliran ke giliran berikutnya.
  </Card>
</CardGroup>
