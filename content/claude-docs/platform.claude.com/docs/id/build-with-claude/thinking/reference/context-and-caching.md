---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking/reference/context-and-caching
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 6add0f938784446780e7ca43b95352c116f9901e2daab86cffaef8653606c051
---

---
title: Konteks dan caching pemikiran
url: https://platform.claude.com/docs/id/build-with-claude/thinking/reference/context-and-caching
description: Blok pemikiran sebelumnya mana yang dipertahankan setiap model, bagaimana pemikiran dihitung terhadap jendela konteks, dan apa yang membatalkan cache prompt.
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

## Blok yang dipertahankan berdasarkan model

Saat Anda mengirim kembali blok pemikiran, model menentukan blok mana yang tetap berada dalam konteks. Anda tidak perlu menghapus blok apa pun sendiri.

| Default | Model |
| ----- | ----- |
| Mempertahankan pemikiran dari semua giliran sebelumnya | Claude Fable 5.2, Claude Mythos 5.2, Claude Opus 5.6, Claude Sonnet 5.6, Claude Opus 5.5, Claude Sonnet 5.5, Claude Haiku 5.5, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Mythos Preview, Claude Opus 5, Claude Sonnet 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 4.6, Claude Opus 4.5 |
| Hanya mempertahankan giliran yang sedang berlangsung | Claude Haiku 4.5 dan, pada platform yang masih menyediakannya, Claude Sonnet 4.5, Claude Opus 4.1, Claude Opus 4, dan Claude Sonnet 4 |

* Untuk mengubah default ke arah mana pun, gunakan [pembersihan blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/context-editing#thinking-block-clearing). Pembersihan juga mencakup pembaruan progres.
* Mempertahankan blok memungkinkan cache hit di sepanjang percakapan dan tidak berdampak negatif pada kinerja model. Hal ini menggunakan lebih banyak jendela konteks.
* Model yang hanya mempertahankan giliran yang sedang berlangsung akan menghapus blok sebelumnya begitu Anda mengirim pesan pengguna yang bukan hasil alat.
* Dengan pemikiran dinonaktifkan, blok dari giliran sebelumnya masih dapat tetap berada dalam konteks dan ditagih sebagai input.
* Sebuah blok juga dapat dibuang setelah pergantian model atau pengeditan riwayat. [Pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking) memuat aturan tersebut.

## Jendela konteks

| Pemikiran dari | Dihitung terhadap `max_tokens` | Menggunakan jendela konteks | Ditagih sebagai |
| ----- | ----- | ----- | ----- |
| Permintaan saat ini | Ya | Ya | Output |
| Permintaan sebelumnya dalam giliran yang sedang berlangsung | Tidak | Ya | Input |
| Giliran sebelumnya, pada model yang mempertahankannya | Tidak | Ya | Input |
| Giliran sebelumnya, pada model yang menghapusnya | Tidak | Tidak | Tidak ditagih |

Blok yang dipertahankan dihitung sepanjang pemikiran lengkapnya, bahkan ketika teks `thinking`-nya kosong. Sebagai contoh, permintaan pertama pada Claude Opus 5.5 memiliki 64 token input dan 505 token output, 163 di antaranya adalah pemikiran tersembunyi. Permintaan lanjutan memiliki 583 token input.

Jika input ditambah `max_tokens` lebih besar dari jendela, API tetap menerima permintaan tersebut. Pembuatan yang mencapai batas akan berhenti dengan `stop_reason` berupa `model_context_window_exceeded`. [Perilaku overflow jendela konteks](https://platform.claude.com/docs/id/build-with-claude/context-windows#context-window-overflow-behavior) mencantumkan setiap kasus luapan, dan [penghitungan token](https://platform.claude.com/docs/id/build-with-claude/token-counting) mengukur percakapan sebelum Anda mengirimkannya.

## Caching prompt

Pengaturan pemikiran dan tingkat effort merupakan bagian dari prompt, sehingga mengubahnya akan mengubah apa yang di-cache.

| Perubahan antar permintaan | Alat dan prompt sistem | Pesan |
| ----- | ----- | ----- |
| Tidak ada, atau nilai yang disetel ke default-nya | Dipertahankan | Dipertahankan |
| `display` | Dipertahankan | Dipertahankan |
| `thinking.type` atau `budget_tokens` | Dapat miss, tergantung pada model | Miss |
| Effort tingkat atas, pada Claude Opus 5, Claude Sonnet 5, Claude Fable 5, Claude Mythos 5, dan model sebelumnya | Dapat miss | Dapat miss |
| Effort tingkat atas, pada model lain | Dipertahankan | Dapat miss |
| [Effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message), ditambahkan | Dipertahankan | Dipertahankan |
| Panduan yang ditambahkan ke pesan pengguna terbaru | Dipertahankan | Dipertahankan |
| Blok pemikiran yang dibuang atau dibersihkan | Dipertahankan | Miss mulai dari blok tersebut |

Rencanakan seolah-olah setiap perubahan pada jenis pemikiran, anggaran, atau effort tingkat atas akan membatalkan seluruh cache.

### Bagaimana blok pemikiran di-cache

* Blok pemikiran tidak dapat memiliki `cache_control`. Blok tersebut di-cache sebagai bagian dari konten sebelum breakpoint berikutnya.
* Dalam loop alat, riwayat di-cache saat Anda mengirim permintaan yang berisi hasil alat, dan itu mencakup blok pemikirannya.
* Blok pemikiran yang di-cache dihitung sebagai token input saat dibaca, meskipun Anda tidak melihatnya lagi.
* Pemikiran berselang menempatkan blok di antara pemanggilan alat, sehingga penghapusan atau pembuangan dapat membatalkan lebih banyak bagian cache.
* Tugas dengan pemikiran panjang dapat melampaui cache 5 menit. [Durasi cache 1 jam](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#1-hour-cache-duration) mempertahankan hit di sepanjang tugas tersebut.

### Pada model yang menghapus pemikiran sebelumnya

Pesan pengguna yang bukan hasil alat akan menghapus semua blok pemikiran sebelumnya, sehingga cache miss mulai dari blok pertama di antaranya. Misalkan Anda mengirim permintaan ini.

```text As sent wrap
User:      What's the weather in Paris?
Assistant: [thinking 1] [tool_use]
User:      [tool_result, cache breakpoint]
Assistant: [thinking 2] [text]
User:      [text, cache breakpoint]
```

API memprosesnya seolah-olah blok tersebut tidak pernah ada.

```text As processed wrap
User:      What's the weather in Paris?
Assistant: [tool_use]
User:      [tool_result, cache breakpoint]
Assistant: [text]
User:      [text, cache breakpoint]
```

## Selengkapnya tentang pemikiran

<CardGroup cols={2}>
  <Card title="Pemikiran" icon="brain" href="https://platform.claude.com/docs/id/build-with-claude/thinking">
    Biarkan Claude menalar suatu masalah sebelum menjawab, dan pilih seberapa banyak penalaran tersebut yang Anda lihat.
  </Card>

  <Card title="Harga" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/thinking/pricing">
    Bagaimana token pemikiran ditagih, di mana respons melaporkannya, dan cara membatasi biaya pemikiran.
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
    Field `thinking`, apa yang dilakukan setiap model dengan setiap nilai, default tampilan, dan batasan yang berlaku dengan pemikiran.
  </Card>

  <Card title="Blok pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks">
    Blok pemikiran dan pemikiran yang disamarkan dalam respons, ringkasan dan signature-nya, cara blok tersebut di-stream, dan cara mengirimkannya kembali.
  </Card>

  <Card title="Pemikiran dengan penggunaan alat" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/tool-use">
    Cara kerja pemikiran dalam loop alat, dengan blok yang harus dikirim kembali, perubahan selama giliran, pilihan alat, dan tempat pemikiran muncul.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Streaming ringkasan pemikiran" icon="lightbulb" href="https://platform.claude.com/docs/id/build-with-claude/thinking/examples/streaming-thinking-summaries">
    Tampilkan ringkasan pemikiran Claude saat tiba, lalu jawabannya.
  </Card>

  <Card title="Membangun agen yang berpikir di seluruh panggilan alat" icon="graduation-cap" href="https://platform.claude.com/docs/id/build-with-claude/thinking/examples/think-with-tools-across-turns">
    Bangun agen inventaris kecil yang menalar di antara pemanggilan alat dan mempertahankan penalarannya dari satu giliran ke giliran berikutnya.
  </Card>
</CardGroup>
