---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking/reference/tool-use
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 47b93b856c6d511c5722a15aadb7c5b82df30824f98ea0e5cad8129d9f116518
---

---
title: Pemikiran dengan penggunaan alat
url: https://platform.claude.com/docs/id/build-with-claude/thinking/reference/tool-use
description: Cara kerja pemikiran dalam loop alat, beserta blok yang harus dikirim kembali, perubahan selama satu giliran, pilihan alat, dan tempat pemikiran muncul.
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

## Satu giliran asisten

“Tool loop” (loop alat) adalah satu giliran asisten, berapa pun jumlah permintaan yang diperlukan. Giliran berakhir ketika Claude memberikan respons lengkapnya. Pesan pengguna yang berisi hasil alat melanjutkan giliran tersebut.

```text One turn in two requests wrap
User:      What's the weather in Paris?
Assistant: [thinking] [tool_use: get_weather]
User:      [tool_result: 20°C, sunny]
Assistant: [thinking] [text: It's 20°C and sunny in Paris.]
```

Masing-masing blok `thinking` dapat tidak ada, karena Claude menentukan kebutuhannya kembali untuk setiap permintaan.

## Blok yang harus dikirim kembali

Saat Anda mengembalikan hasil alat, kirim pesan asisten secara utuh, dengan setiap blok `thinking` dan `redacted_thinking` dalam urutan aslinya. Claude melanjutkan respons yang sama, sehingga ia membutuhkan penalaran yang mengarah ke pemanggilan tersebut.

```json Request
{
  "messages": [
    { "role": "user", "content": "What's the weather in Paris?" },
    {
      "role": "assistant",
      "content": [
        {
          "type": "thinking",
          "thinking": "",
          "signature": "EqMBCkYICxIM..."
        },
        {
          "type": "tool_use",
          "id": "toolu_01CswdEQBMshySk6Y9DFKrfq",
          "name": "get_weather",
          "input": { "location": "Paris" }
        }
      ]
    },
    {
      "role": "user",
      "content": [
        {
          "type": "tool_result",
          "tool_use_id": "toolu_01CswdEQBMshySk6Y9DFKrfq",
          "content": "20°C, sunny"
        }
      ]
    }
  ]
}
```

| Yang dilakukan kode Anda | Hasil |
| ----- | ----- |
| Mengirim pesan tanpa perubahan | Claude melanjutkan dari penalarannya. |
| Mengedit, mengubah urutan, atau membuang beberapa blok dari satu rangkaian | Error 400 |
| Membuang semua blok pemikiran | Claude kehilangan penalaran tersebut, bahkan ketika tidak ada error. |
| Mempertahankan `thinking` dan membuang `redacted_thinking` | Giliran menjadi tidak lengkap dan dapat mengembalikan error 400. |

[Kirim kembali blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#send-thinking-blocks-back), di Blok pemikiran, berisi aturan untuk giliran lainnya. Untuk kode yang berfungsi, ikuti [Membangun agen yang berpikir di seluruh panggilan alat](https://platform.claude.com/docs/id/build-with-claude/thinking/examples/think-with-tools-across-turns). [Tool runner](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner) mengirim blok tersebut kembali untuk Anda.

## Perubahan selama satu giliran

Satu giliran berjalan dengan satu pengaturan pemikiran. Selesaikan giliran, lalu ubah `thinking` untuk giliran berikutnya.

Jika pengaturan berubah antara pemanggilan alat dan hasilnya, API tidak mengembalikan error. API melayani permintaan tersebut dengan pemikiran nonaktif dan dapat menghapus blok pemikiran yang akan membuat giliran tidak valid. Untuk memastikan apakah Claude berpikir, cari blok `thinking` dalam respons. Perubahan juga membuat pesan yang di-cache mengalami miss.

## Pilihan alat

| `tool_choice` | Pemikiran adaptif | Pemikiran diperpanjang (deprecated) |
| ----- | ----- | ----- |
| `auto`, `none` | Berfungsi | Berfungsi |
| `any`, `tool` | Berfungsi, kecuali pada model yang tidak mendukung penggunaan alat paksa. Respons dimulai dengan pemanggilan dan tidak memiliki blok pemikiran. | Error 400 |

[Model yang tidak mendukung penggunaan alat paksa](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools#forcing-tool-use) menolaknya pada setiap permintaan. Agar Claude dapat berpikir sebelum pemanggilan, gunakan `auto` dan nyatakan dalam prompt kapan harus memanggil alat. Untuk menjamin bentuk input atau jawaban, gunakan [penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use) atau [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs).

## Tempat pemikiran muncul

| Jenis pemikiran | Sebelum pemanggilan pertama | Setelah hasil alat |
| ----- | ----- | ----- |
| Adaptif | Ketika permintaan membutuhkannya | Ketika hasil membutuhkannya, pada setiap model yang memiliki pemikiran adaptif |
| Diperpanjang, deprecated | Selalu | Hanya dengan beta. Lihat [Interleaving berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/reference#interleaving-by-model) di Referensi pemikiran diperpanjang. |
| `"between_tools"` | Tanpa penalaran | Tanpa penalaran. Pembaruan progres dikembalikan dengan berisi teks. |
| `"disabled"` | Tidak ada | Tidak ada |

* [“Interleaved thinking” (pemikiran berselang)](https://platform.claude.com/docs/id/build-with-claude/thinking/interleaved) mengubah tempat blok pemikiran muncul. Claude dapat merangkai pemanggilan alat dengan atau tanpanya.

* Pemikiran berselang mencakup alat klien dan [alat server](https://platform.claude.com/docs/id/agents-and-tools/tool-use/server-tools). Dengan alat server, satu respons dapat berisi blok pemikiran di antara pemanggilannya.

* Penalaran di antara pemanggilan alat selalu muncul dalam blok pemikiran pada model-model berikut:

  * Claude Fable 5.2, Claude Fable 5.1, dan Claude Fable 5
  * Claude Mythos 5.2, Claude Mythos 5.1, Claude Mythos 5, dan Claude Mythos Preview
  * Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, dan Claude Opus 4.7
  * Claude Sonnet 5.6 dan Claude Sonnet 5.5

* Komentar dari Claude sebelum pemanggilan adalah blok `text` atau, pada beberapa model, [pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates/reference) dalam blok `thinking`.

* Permintaan pertama setelah input pengguna biasanya berisi sebagian besar penalaran. Permintaan yang hanya memproses hasil alat dapat melewati pemikiran pada tingkat effort apa pun, termasuk `xhigh` dan `max`.

## Batas dan biaya dalam loop

* `max_tokens` berlaku untuk setiap permintaan, sehingga tidak membatasi seluruh giliran. [Anggaran tugas](https://platform.claude.com/docs/id/build-with-claude/task-budgets) memberi Claude target untuk giliran tersebut.
* Pemikiran dari permintaan sebelumnya dalam giliran tetap berada dalam konteks pada setiap model dan ditagih sebagai input.
* Blok pemikiran di-cache bersama hasil alat yang mengikutinya. [Caching prompt](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/context-and-caching#prompt-caching), di Konteks dan caching pemikiran, berisi aturannya.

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
    Field `thinking`, apa yang dilakukan setiap model dengan setiap nilai, default tampilan, dan batas yang berlaku dengan pemikiran.
  </Card>

  <Card title="Blok pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks">
    Blok pemikiran dan blok pemikiran yang disamarkan dalam respons, ringkasan dan signaturenya, cara streaming-nya, dan cara mengirimnya kembali.
  </Card>

  <Card title="Konteks dan caching pemikiran" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/thinking/reference/context-and-caching">
    Blok pemikiran sebelumnya mana yang disimpan setiap model, bagaimana pemikiran dihitung terhadap jendela konteks, dan apa yang membuat cache prompt tidak valid.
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
