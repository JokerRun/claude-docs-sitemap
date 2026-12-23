---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking/pricing
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 9f663f9f5fd67dff61a02055c195f315a55cd871492d08e341113bf9aa4e395d
---

---
title: Harga pemikiran
url: https://platform.claude.com/docs/id/build-with-claude/thinking/pricing
description: Cara token pemikiran ditagih, di mana respons melaporkannya, dan cara membatasi biaya pemikiran.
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

## Tarif

Pemikiran tidak memiliki harga terpisah. Token yang digunakan Claude untuk berpikir ditagih sebagai token output, baik respons menampilkannya maupun tidak. Blok pemikiran dari giliran sebelumnya yang tetap berada dalam konteks ditagih sebagai token input. Penulisan ringkasan pemikiran tidak dikenakan biaya.

Untuk harga token setiap model, lihat [Harga](https://platform.claude.com/docs/id/about-claude/pricing#model-pricing).

## Cara penggunaan dihitung

`usage.output_tokens` adalah angka yang ditagih untuk respons. Angka ini mencakup pemikiran secara penuh, sehingga tidak sesuai dengan teks yang dapat Anda lihat. `usage.output_tokens_details.thinking_tokens` adalah bagian dari total tersebut yang digunakan untuk pemikiran.

```json Response
{
  "usage": {
    "input_tokens": 64,
    "output_tokens": 505,
    "output_tokens_details": {
      "thinking_tokens": 163
    }
  }
}
```

* **Tampilan:** Tagihannya sama untuk setiap nilai `display`. Menyembunyikan teks tidak menurunkannya.
* **Giliran sebelumnya:** Blok pemikiran yang tetap berada dalam konteks dihitung sebagai input sepanjang pemikiran penuhnya, bukan sepanjang ringkasannya. [Blok yang dipertahankan berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/context-and-caching#blocks-kept-by-model), di Konteks dan caching pemikiran, mencantumkan model mana yang mempertahankannya.
* **Blok yang dibuang:** Blok yang dihapus atau dibuang oleh API tidak ditagih.
* **Prompt sistem:** Selama pemikiran aktif, API menambahkan “system prompt” (prompt sistem) yang mendukungnya.
* **Streaming:** `output_tokens_details` hanya tiba di event `message_delta` terakhir.
* **Panggilan model lainnya:** Kedua hitungan tidak menyertakan ringkasan compaction, panggilan advisor, dan percobaan sebelum fallback. Semua itu adalah entri di `usage.iterations`, yang tidak memiliki hitungan pemikiran sendiri. Lihat [Menghitung penggunaan compaction](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand#understanding-usage), [Penggunaan dan penagihan alat advisor](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool#usage-and-billing), dan [Harga fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/pricing).
* **Pembaruan progres:** [Pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates) dihitung dalam `output_tokens` sepanjang panjang penuhnya dan bukan bagian dari `thinking_tokens`.

## Contoh perhitungan

Misalkan Claude Opus 5.5 menerima prompt 2.000 token, berpikir selama 3.000 token, dan menulis jawaban 500 token. Tarifnya dalam USD adalah $4 per juta token input dan $20 per juta token output.

| Bagian | Token | Ditagih sebagai | Biaya dalam USD |
| ----- | ----- | ----- | ----- |
| Prompt | 2.000 | Input | $0,008 |
| Pemikiran | 3.000 | Output | $0,06 |
| Jawaban | 500 | Output | $0,01 |

Pemikiran adalah bagian terbesar dari tagihan ini. Pada giliran berikutnya, 3.000 token tersebut kembali sebagai input, bersama prompt dan jawabannya.

## Mengendalikan pengeluaran

* **Turunkan effort:** Claude berpikir lebih jarang dan lebih singkat pada level [effort](https://platform.claude.com/docs/id/build-with-claude/effort) yang lebih rendah. Tugas yang sulit dapat kehilangan kualitas, jadi bandingkan level-level tersebut pada prompt Anda sendiri.
* **Cache percakapan:** [Caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) menagih giliran sebelumnya, termasuk pemikiran, dengan tarif cache read. Pertahankan pengaturan pemikiran yang sama agar cache tetap cocok.
* **Hapus pemikiran sebelumnya:** [Pembersihan blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/context-editing#thinking-block-clearing) menghapus blok dari giliran sebelumnya. Claude kehilangan penalaran tersebut, dan cache miss mulai dari blok pertama yang dihapus.
* **Batasi setiap permintaan:** `max_tokens` adalah batas keras untuk pemikiran dan teks secara bersamaan. Batas yang terlalu rendah akan memotong jawaban, dan setiap permintaan dalam loop alat memiliki batasnya sendiri.
* **Atur laju seluruh tugas:** [Anggaran tugas](https://platform.claude.com/docs/id/build-with-claude/task-budgets) memberi tahu Claude berapa banyak token yang dimiliki sebuah loop agen. Ini adalah target, bukan batas.

## Lebih lanjut tentang pemikiran

<CardGroup cols={2}>
  <Card title="Pemikiran" icon="brain" href="https://platform.claude.com/docs/id/build-with-claude/thinking">
    Biarkan Claude menalar suatu masalah sebelum menjawab, dan pilih seberapa banyak penalaran tersebut yang Anda lihat.
  </Card>

  <Card title="Pemecahan masalah" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting">
    Perbaiki blok pemikiran yang kosong atau hilang, jawaban yang terpotong, cache hit yang hilang, dan error terkait blok pemikiran.
  </Card>

  <Card title="FAQ" icon="help" href="https://platform.claude.com/docs/id/build-with-claude/thinking/faq">
    Jawaban singkat tentang apa yang ditampilkan pemikiran, berapa biayanya, dan apa yang perlu disimpan dan dikirim kembali.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Konfigurasi pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration">
    Field `thinking`, apa yang dilakukan setiap model dengan setiap nilai, default tampilan, dan batas yang berlaku dengan pemikiran.
  </Card>

  <Card title="Blok pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks">
    Blok pemikiran dan pemikiran yang disamarkan dalam respons, ringkasan dan signature-nya, cara streaming-nya, dan cara mengirimkannya kembali.
  </Card>

  <Card title="Pemikiran dengan penggunaan alat" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/tool-use">
    Cara pemikiran bekerja dalam loop alat, dengan blok yang perlu dikirim kembali, perubahan selama satu giliran, pilihan alat, dan di mana pemikiran muncul.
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
    Bangun agen inventaris kecil yang menalar di antara panggilan alat dan mempertahankan penalarannya dari satu giliran ke giliran berikutnya.
  </Card>
</CardGroup>
