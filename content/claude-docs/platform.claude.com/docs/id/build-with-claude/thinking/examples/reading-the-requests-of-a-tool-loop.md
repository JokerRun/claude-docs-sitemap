---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking/examples/reading-the-requests-of-a-tool-loop
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 4f04bc786c252056287ac4021fe3cae6fedbb3ca5b1e408395a5f215bdbc59c7
---

---
title: Membaca permintaan dari loop alat Messages API
url: https://platform.claude.com/docs/id/build-with-claude/thinking/examples/reading-the-requests-of-a-tool-loop
description: Ikuti dua permintaan dan respons di balik satu panggilan alat, field demi field.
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

[Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) menerima sebuah percakapan dan mengembalikan pesan Claude berikutnya. Ketika Claude memanggil alat, satu jawaban memerlukan dua permintaan, dan kode Anda menyusun permintaan kedua dari respons pertama. Bacalah isi permintaan dan respons ini ketika Anda memanggil API tanpa SDK, atau ketika Anda men-debug apa yang dikirim oleh kode Anda.

## Permintaan pertama dan panggilan alat

Permintaan ini mendefinisikan alat dan mengajukan pertanyaan.

```json Request
{
  "model": "claude-opus-5-6",
  "max_tokens": 4096,
  "tools": [
    {
      "name": "get_weather",
      "description": "Get the weather forecast for a city.",
      "input_schema": {
        "type": "object",
        "properties": { "city": { "type": "string" } },
        "required": ["city"]
      }
    }
  ],
  "messages": [{ "role": "user", "content": "What should I pack for Lands End today?" }]
}
```

Claude berpikir, memanggil alat, lalu berhenti.

```json Response
{
  "id": "msg_014p7gG3wDgGV9EUtLvnow3U",
  "role": "assistant",
  "content": [
    { "type": "thinking", "thinking": "", "signature": "EosnCkYICxIMMb3L" },
    {
      "type": "tool_use",
      "id": "toolu_01T1x1fJ34qAmk2tNTrN7Up6",
      "name": "get_weather",
      "input": { "city": "San Francisco" }
    }
  ],
  "model": "claude-opus-5-6",
  "stop_reason": "tool_use",
  "usage": { "input_tokens": 610, "output_tokens": 74 }
}
```

## Permintaan kedua dan jawabannya

Permintaan ini mengulang semuanya, lalu menambahkan konten respons dan hasil dari alat.

```json Request
{
  "model": "claude-opus-5-6",
  "max_tokens": 4096,
  "tools": [
    {
      "name": "get_weather",
      "description": "Get the weather forecast for a city.",
      "input_schema": {
        "type": "object",
        "properties": { "city": { "type": "string" } },
        "required": ["city"]
      }
    }
  ],
  "messages": [
    { "role": "user", "content": "What should I pack for Lands End today?" },
    {
      "role": "assistant",
      "content": [
        { "type": "thinking", "thinking": "", "signature": "EosnCkYICxIMMb3L" },
        {
          "type": "tool_use",
          "id": "toolu_01T1x1fJ34qAmk2tNTrN7Up6",
          "name": "get_weather",
          "input": { "city": "San Francisco" }
        }
      ]
    },
    {
      "role": "user",
      "content": [
        {
          "type": "tool_result",
          "tool_use_id": "toolu_01T1x1fJ34qAmk2tNTrN7Up6",
          "content": "Morning fog, then sun. High of 64°F, wind 15 mph."
        }
      ]
    }
  ]
}
```

```json Response
{
  "id": "msg_018gCsTGsXkYJVqYPxTgDHBU",
  "role": "assistant",
  "content": [{ "type": "text", "text": "Bring a windbreaker, sunglasses, and water." }],
  "model": "claude-opus-5-6",
  "stop_reason": "end_turn",
  "usage": { "input_tokens": 720, "output_tokens": 41 }
}
```

## Yang akan Anda perhatikan

* **“Stop reason” (alasan berhenti) menggerakkan loop:** `tool_use` memerlukan permintaan berikutnya, dan `end_turn` mengakhirinya. [Alasan berhenti](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons) mencantumkan sisanya.
* **Blok pemikiran dikirim kembali:** Teksnya kosong, dan blok ini tetap diperlukan selama penggunaan alat. [Pemikiran dengan penggunaan alat](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/tool-use) memuat aturannya.
* **ID-nya cocok:** `tool_use_id` mengulang `id` dari panggilan, dan hasilnya berada dalam pesan `user`. [Menangani panggilan alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-tool-calls) memuat field-fieldnya.
* **Input bertambah:** Permintaan kedua ditagih untuk alat, pertanyaan, panggilan, dan hasilnya.
