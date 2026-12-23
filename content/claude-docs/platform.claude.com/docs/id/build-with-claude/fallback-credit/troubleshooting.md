---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/fallback-credit/troubleshooting
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: fd798cf6085557e925107085d505dd0430837620047386d9d1fe7d6e09f228bc
---

---
title: Pemecahan masalah kredit fallback
url: https://platform.claude.com/docs/id/build-with-claude/fallback-credit/troubleshooting
description: Perbaikan untuk token yang hilang, kredit yang tidak diterapkan, dan setiap error yang dapat dikembalikan oleh percobaan ulang.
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

## Penolakan tidak memiliki token

Coba ulang tanpa token. Jika field tersebut tidak ada, kirim beta `fallback-credit-2026-07-01` pada permintaan pertama. Jika nilainya `null`, penolakan tersebut tidak memiliki apa pun untuk dikreditkan, paling sering karena permintaan tidak membaca apa pun dari cache. [Kapan penolakan memiliki token](https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption#when-a-refusal-has-a-token) mencantumkan kondisinya.

## Percobaan ulang berhasil, tetapi cache tetap ditagih sebagai penulisan

Baca `usage.fallback_credit.status`. Dengan `not_applied`, `reason` menyebutkan pemeriksaan yang gagal, dan percobaan ulang yang telah diperbaiki sering kali masih dapat menukarkan kredit dalam 5 menit. Dengan `redeemed`, hanya bagian yang dibaca model pertama dari cache-nya yang dikreditkan.

## Body-nya cocok, tetapi API menyatakan tidak cocok

Kirim beta yang sama pada kedua permintaan. Beta yang hanya ada pada salah satunya dapat menggagalkan pencocokan dengan pesan yang sama seperti perbedaan body. Selain itu, periksa bahwa kode Anda tidak menghapus blok pemikiran.

## Kedua bentuk percobaan ulang ditolak

Buang token tersebut. Token tidak dapat ditukarkan ketika alat server dijalankan dan permintaan juga menetapkan format output atau memaksa sebuah alat. Percobaan ulang tanpa token akan menjalankan dan menagih alat-alat tersebut lagi, jadi tampilkan biaya atau error tersebut kepada pemanggil Anda.

## Error

Setiap error token diawali dengan `fallback_credit_token:`. Error 400 tanpa awalan tersebut merupakan validasi milik model fallback itu sendiri.

Kecuali suatu entri menyatakan lain, ini adalah respons 400 `invalid_request_error`.

### Permintaan tidak cocok

```text wrap
fallback_credit_token: request body (including render-shaping fields such as tool_choice/thinking) does not match the original refused request
```

* Anda menambahkan respons parsial, dan respons tersebut tidak cocok atau tidak diterima. Kirim ulang permintaan tanpa pesan asisten, tetap dengan token.
* Sebuah field, pesan, atau beta berbeda dari permintaan yang ditolak. Pulihkan atau coba ulang tanpa token.

### Token kedaluwarsa

```text wrap
fallback_credit_token: has expired; retry without it
```

Lebih dari 5 menit telah berlalu. Coba ulang tanpa token.

### Model tidak diizinkan

```text wrap
fallback_credit_token: is not valid for model `{model}`
```

Model percobaan ulang bukan model fallback yang diizinkan untuk penolakan ini. Gunakan salah satu [model fallback yang diizinkan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models) atau hapus token.

### Respons harus dilanjutkan

```text wrap
fallback_credit_token: this token must be redeemed by continuing the partial response (append the assistant content from the refusal)
```

Server tools dijalankan sebelum penolakan. [Lanjutkan respons parsial](https://platform.claude.com/docs/id/build-with-claude/fallback-credit#continue-a-partial-response).

### Format output mencegah pelanjutan

```text wrap
fallback_credit_token: the appended-assistant retry form is not available for requests with output_format set; resend the original request body (without the appended assistant message) to redeem this token.
```

Permintaan menetapkan `output_config.format`. Kirim ulang tanpa pesan asisten.

### Pilihan alat yang dipaksakan mencegah pelanjutan

```text wrap
fallback_credit_token: the appended-assistant retry form is not available for requests with a forced tool_choice; resend the original request body (without the appended assistant message) to redeem this token.
```

`tool_choice` pada permintaan adalah `any` atau `tool`. Kirim ulang tanpa pesan asisten.

### Field harus dihilangkan

```text wrap
fallback_credit_token: {fields} must be omitted from the retry to redeem the token
```

Model fallback tidak menerima pengaturan yang digunakan oleh permintaan yang ditolak. Hapus field yang tercantum dan kirim ulang dengan token yang sama.

### Digabungkan dengan `fallbacks`

```text wrap
fallback_credit_token: cannot be combined with `fallbacks`
```

Percobaan ulang menetapkan `fallbacks`. Hapus `fallbacks`.

### Token tidak valid

```text wrap
fallback_credit_token: invalid or malformed
```

Token telah diubah atau terpotong. Kirim persis seperti yang diterima atau coba ulang tanpa token.

### Workspace salah

```text wrap
fallback_credit_token: does not belong to this workspace
```

Percobaan ulang berasal dari workspace lain. Kirim dari workspace yang menerima penolakan.

### Organisasi salah

```text wrap
fallback_credit_token: does not belong to this organization
```

Percobaan ulang berasal dari organisasi lain. Pada Amazon Bedrock dan Claude Models on Google Cloud (Google managed), pesan diakhiri dengan `this account`. Kirim dengan kredensial yang sama seperti permintaan yang ditolak.

### Platform salah

```text wrap
fallback_credit_token: was issued on a different platform
```

Token berasal dari platform lain. Coba ulang di platform tersebut atau hapus token.

### Sudah ditukarkan

```text wrap
fallback_credit_token: has already been redeemed; retry without it
```

Token dari sebuah thread pesan hanya berfungsi sekali. Coba ulang tanpa token.

### Sandbox terbatas

```text wrap
fallback_credit_token: cannot be redeemed from a sandbox with restricted network access; retry without it
```

Kode dalam sandbox dengan jaringan terbatas mengirim percobaan ulang. Coba ulang tanpa token.

### Bentuk objek memerlukan beta

```text wrap
fallback_credit_token: Input should be a valid string
```

Token berupa objek, dan permintaan tidak menyertakan `fallback-credit-2026-07-01`. Kirim beta tersebut atau kirim token sebagai string.

### Penukaran tidak tersedia

Ini adalah respons 529 `overloaded_error`.

```text wrap
fallback_credit_token: redemption temporarily unavailable
```

Token tidak dapat diperiksa saat ini. Kirim permintaan yang sama dengan token yang sama dalam 5 menit tersebut. SDK akan mencoba ulang status ini untuk Anda.

## Tips debugging

* **Bandingkan permintaan:** Catat kedua body dan kedua header `anthropic-beta`. Urutan key dan spasi tidak berpengaruh.
* **Dapatkan alasannya:** Kirim token dengan `mode: "best_effort"` dalam pengujian dan baca `reason` di respons. Permintaan tersebut ditagih.
* **Minta bantuan:** Kirimkan kepada dukungan [ID permintaan](https://platform.claude.com/docs/id/api/errors#request-id) dari penolakan dan percobaan ulang.

## Selengkapnya tentang kredit fallback

<CardGroup cols={2}>
  <Card title="Kredit fallback" icon="scales" href="https://platform.claude.com/docs/id/build-with-claude/fallback-credit">
    Coba ulang permintaan yang ditolak pada model lain tanpa membayar untuk melakukan cache percakapan dua kali.
  </Card>

  <Card title="Harga kredit fallback" icon="coins" href="https://platform.claude.com/docs/id/build-with-claude/fallback-credit/pricing">
    Apa yang dikurangi kredit dari tagihan percobaan ulang, dan di mana respons menampilkannya.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Penukaran kredit fallback" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption">
    Kapan penolakan memiliki token kredit, apa yang harus dicocokkan oleh percobaan ulang, dan bagaimana setiap mode dan platform menanganinya.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Memulihkan dari percobaan ulang kredit fallback yang ditolak" icon="scales" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/recovering-from-a-rejected-fallback-credit-retry">
    Turun bertahap melalui percobaan ulang yang lebih sederhana ketika API menolak token kredit, tanpa menjalankan alat server dua kali.
  </Card>
</CardGroup>
