---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools
fetched_at: 2026-12-19T02:10:55.234426Z
sha256: 5ac902ac0a824c37cd6de91d10482f6a943e4c266c79388b67c4fb59b7f0cd78
---

---
title: Alat asinkron
url: https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools
description: Jawab panggilan alat yang lambat di Messages API dengan segera, biarkan Claude terus bekerja, lalu kirim hasil alat tersebut saat sudah siap.
featureMetadata:
  status: stable
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Tanpa thread pesan, alat asinkron tidak menambahkan penyimpanan sendiri. Pada thread pesan, yang tidak memiliki kelayakan ZDR, retensi thread itu sendiri berlaku untuk seluruh percakapan, termasuk panggilan yang sedang berjalan.
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-opus-4-8
  supportedPlatforms:
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime):
      availability: stable
      note: Hanya melalui InvokeModel (bukan Converse). Tidak tersedia di AWS GovCloud.
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

Agen coding Anda memulai pengujian yang panjang, dan sesaat kemudian pengguna mengajukan pertanyaan singkat. Claude tidak dapat menjawab atau melakukan pekerjaan lain hingga pengujian selesai, sehingga pengguna menatap spinner selama beberapa menit.

Dengan “async tools” (alat asinkron) di Messages API, aplikasi Anda langsung menjawab panggilan yang lambat, dan Claude terus bekerja. Anda mengirim hasil alat tersebut saat sudah siap. Selama alat berjalan, Claude dapat memanggil alat Anda yang lain, memberi tahu pengguna apa yang sedang terjadi, dan menjawab pesan pengguna berikutnya. Lihat [Tampilkan teks Claude kepada pengguna](https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-async-tool-calls#show-claudes-text-to-the-user).

Alat asinkron ditujukan untuk [alat kustom](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools) yang memakan waktu beberapa menit, seperti menjalankan pengujian, build, atau pekerjaan di sistem lain. Tanpa alat asinkron, Claude tidak mendapatkan hasil apa pun hingga alat yang lambat kembali, bahkan dari alat yang lebih cepat yang dipanggilnya pada saat yang sama. Untuk alat yang kembali dalam hitungan detik, hasil biasa lebih sederhana karena mengirim hasil belakangan biasanya memerlukan satu request dan respons tambahan.

Agar Anthropic menjalankan loop alat untuk Anda, lihat [Alat asinkron di Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/async-tools).

Baca [Tangani output alat asinkron dengan aman](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-async-tool-output-safely) sebelum Anda mulai membangun. Hal ini paling penting jika suatu alat melakukan langkah berisiko, seperti deploy atau pembayaran.

## Cara kerja alat asinkron

Panggilan alat biasa mendapatkan satu hasil, dan percakapan berhenti hingga hasil tersebut tiba. Panggilan asinkron mendapatkan lebih dari satu hasil, sehingga percakapan berlanjut selama alat berjalan.

![Claude memanggil alat yang lambat, aplikasi Anda melaporkan bahwa alat sedang berjalan, dan percakapan berlanjut hingga hasilnya tiba.](https://platform.claude.com/docs/images/async-tool-call.svg)

A sequence between a slow tool, your app, and Claude, in this order. Claude calls the slow tool with a tool\_use block. Your app starts the work, which runs for minutes, and sends Claude a tool\_result block that says the call is still running. The conversation goes on: Claude can make other calls and reply to the user, and then it waits or ends its turn. When the tool returns its output, your app sends the outcome in another tool\_result block, and Claude answers.

Ketika Claude tidak memiliki hal lain untuk dilakukan atau disampaikan sampai suatu hasil tiba, Claude memanggil [alat wait](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#declare-the-wait-tool), yang dideklarasikan dan dijawab oleh aplikasi Anda. Claude juga dapat mengakhiri gilirannya, misalnya, untuk menjawab pengguna. Apa pun caranya, panggilan alat yang lambat tetap berjalan hingga hasilnya tiba dalam pesan berikutnya.

API tidak membiarkan koneksi tetap terbuka selama penantian, tidak mengukur timeout, dan tidak melaporkan panggilan mana yang sedang berjalan. API membaca status suatu panggilan hanya dari percakapan. Aplikasi Anda yang menjalankan pekerjaan, melacak panggilan yang sedang berjalan, melakukan penantian, dan mengirim setiap hasil saat sudah siap.

### Istilah

Hasil berbeda dalam dua hal: kapan Anda mengirimnya dan apakah hasil tersebut mengakhiri panggilan. Halaman-halaman tentang alat asinkron menggunakan istilah berikut:

* **Hasil pertama** dari suatu panggilan adalah hasil di pesan `user` tepat setelah panggilan. **Hasil susulan** adalah hasil apa pun berikutnya untuk panggilan yang sama.
* **Hasil running** adalah blok `tool_result` dengan `status: "running"`, dan hasil ini membiarkan panggilan tetap terbuka. **Hasil final** adalah blok `tool_result` lainnya, dan hasil ini mengakhiri panggilan.
* **Panggilan asinkron** adalah panggilan yang hasil pertamanya adalah hasil running. Panggilan tersebut **berjalan** hingga hasil finalnya ada di `messages`.
* **Pembaruan progres** adalah hasil susulan yang berupa hasil running.

## Pilih jalur Anda

* [Menjadikan panggilan alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async): Anda memiliki loop alat dan ingin panggilan alat yang lambat berjalan secara asinkron.
* [Membangun loop alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-loop): Anda ingin belajar dengan membangun satu program lengkap.
* [Tangani output alat asinkron dengan aman](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-async-tool-output-safely): Alat Anda mengembalikan teks dari sumber di luar kendali Anda, atau melakukan langkah berisiko.
* [Mengelola panggilan alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-async-tool-calls): Loop Anda sudah berfungsi, dan Anda ingin mengirim pembaruan progres, menampilkan teks Claude kepada pengguna, atau mengakhiri panggilan lebih awal.
* [Alat asinkron dengan fitur lain](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features): Anda menggunakan fitur lain, seperti caching prompt, compaction, atau thread pesan, dan ingin memeriksa cara kerjanya dengan alat asinkron.
* [Error alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors): Request yang menggunakan alat asinkron mengembalikan error 400.

## Ketersediaan

Alat asinkron tersedia di model tertentu dan layak untuk retensi data nol.

### Dukungan API

#### [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages)

* Ketersediaan: Tersedia
* Penggunaan: Jawab panggilan alat dengan blok `tool_result` yang `status`-nya bernilai `"running"` dan deklarasikan alat wait di `tools`.

| Status | Platform cloud | Model |
| ----- | ----- | ----- |
| Tersedia | Claude API, [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry) | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/id/models/mythos-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview) |
| Tersedia | [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock) | [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/id/models/mythos-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview) |
| Tersedia | [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws) | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview) |
| Tersedia | [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry) | [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview) |
| Tersedia<sup>1</sup> | [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy) | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview) |

1. Hanya melalui InvokeModel (bukan Converse). Tidak tersedia di AWS GovCloud.

Di Claude API, untuk memeriksa model dalam kode sebelum Anda mengirim request, baca nilai `capabilities.async_tools.supported`-nya dari Models API. [Menggunakan Models API](https://platform.claude.com/docs/id/models/overview#using-the-models-api) menjelaskan field tersebut.

### Penanganan data

[Ikhtisar penanganan data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility)

| Item | Retensi data nol | HIPAA |
| ----- | ----- | ----- |
| Status | Layak (pembatasan berlaku untuk [Model yang dicakup](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)) | Tidak layak |
| Detail | Tanpa thread pesan, alat asinkron tidak menambahkan penyimpanan sendiri. Pada thread pesan, yang tidak memiliki kelayakan ZDR, retensi thread itu sendiri berlaku untuk seluruh percakapan, termasuk panggilan yang sedang berjalan. | — |

Endpoint yang berlaku:

* `/v1/messages` dengan alat wait atau hasil alat `status: "running"`
