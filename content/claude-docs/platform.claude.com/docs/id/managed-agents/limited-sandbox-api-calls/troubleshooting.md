---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/troubleshooting
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 72e92225f75e3a2a0c6eebfe4a7a5a341c3014a10ad7c3160344b621ba253069
---

---
title: Memecahkan masalah panggilan Claude API dari sandbox terbatas
url: https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/troubleshooting
description: Cocokkan error dari panggilan Claude API di sandbox cloud terbatas dengan penyebab dan perbaikannya.
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

Perbaikan ini berlaku untuk panggilan yang dilakukan kode di sandbox cloud `limited` ke Claude API. [Cara kerja pembatasan Claude API](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls#how-the-claude-api-restrictions-work) menjelaskan apa yang dianggap sebagai organisasi lain.

## Panggilan dengan kunci yang valid mengembalikan error 400 atau 403

Jika pesannya ada di [Pesan error](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/troubleshooting#error-messages), ikuti [Pindahkan panggilan Claude API keluar dari sandbox terbatas](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/migration). Error ini berasal dari Claude API, jadi menambahkan hostname ke `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) tidak memperbaikinya.

<Warning>
  Jangan beralih ke jaringan `unrestricted` untuk memperbaiki error ini, bahkan jika pesannya diakhiri dengan saran untuk menggunakan sandbox dengan akses jaringan penuh atau tidak terbatas. Sebaliknya, pindahkan panggilan keluar dari sandbox. Dengan jaringan `unrestricted`, apa pun di dalam sandbox dapat keluar darinya, seperti yang dijelaskan di [Risiko jaringan tanpa batasan](https://platform.claude.com/docs/id/managed-agents/environments#risks-of-unrestricted-networking).
</Warning>

## Unggahan atau unduhan file mengembalikan error 404

Periksa organisasi mana yang memiliki kunci tersebut, seperti pada langkah 2 di [Temukan dan pindahkan panggilan](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/migration#find-and-move-the-calls). Jika organisasi lain yang memilikinya, pindahkan panggilan keluar dari sandbox. Pesan tersebut tidak menyebutkan penyebabnya, sehingga error ini dapat terlihat seperti file yang hilang.

## Permintaan Messages API tidak dapat menukarkan kredit fallback

Pindahkan panggilan keluar dari sandbox. Setelah error 400 kredit fallback, Anda juga dapat mencoba ulang tanpa kredit tersebut. Untuk langkah-langkah percobaan ulang, lihat [Memulihkan dari percobaan ulang kredit fallback yang ditolak](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/recovering-from-a-rejected-fallback-credit-retry). Claude Code dan Claude Agent SDK mencoba ulang tanpa kredit tersebut untuk Anda.

Dalam [mode best-effort](https://platform.claude.com/docs/id/api/beta/messages#beta_fallback_credit_token_param.mode), API tidak mengembalikan error 400 ini, dan percobaan ulang tanpa pesan asisten yang ditambahkan berjalan dengan harga normal.

## Error 403 menyebutkan host yang diblokir

Periksa host mana yang diizinkan oleh environment, seperti yang dijelaskan di [Jaringan dalam Penyiapan environment cloud](https://platform.claude.com/docs/id/managed-agents/environments#networking). Error ini berbeda dari error yang ada di [Pesan error](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/troubleshooting#error-messages).

## Pesan error

[Panggilan Claude API yang gagal dari sandbox terbatas](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/rejected-calls) mengembalikan pesan-pesan berikut:

| Status | Pesan | Panggilan |
| ----- | ----- | ----- |
| 400 | Mengandung `cannot be redeemed from a sandbox with restricted network access; retry without it` | Permintaan Messages API yang menukarkan kredit fallback |
| 400 | Diawali dengan `Requests sent from a sandbox with restricted network access are not allowed to validate a credential.` | Permintaan yang memvalidasi kredensial vault `mcp_oauth` |
| 400 | Diawali dengan `Requests sent from a sandbox with restricted network access are not allowed to use this endpoint.` | Panggilan lain yang tercantum dengan 400 |
| 403 | Diawali dengan `The organization that sent this request is not allowed from this sandbox.` | Permintaan vault atau kredensial vault yang gagal karena organisasi lain memiliki kunci tersebut |
| 403 | Diawali dengan `Requests sent from a sandbox with restricted network access are not allowed to set` | Permintaan kredensial vault yang gagal karena apa yang diatur di `auth` (csharp, go: `Auth`) |
| 403 | Diawali dengan `Requests sent from a sandbox with restricted network access are not allowed to use this endpoint.` | Permintaan yang membuat atau memperbarui vault atau kredensial vault |
| 403 | Diawali dengan `This credential's organization is not allowed from this sandbox or network.` | Permintaan memory store, memori, atau versi memori yang gagal karena organisasi lain memiliki kunci tersebut |
| 403 | Diawali dengan `Requests sent from a sandbox with restricted network access are not allowed to create, change or delete memory stores or memories.` | Permintaan memory store, memori, atau versi memori lain yang melakukan perubahan |
| 403 | `Access restricted by network policy. Contact IT Administrator.` | Panggilan lain yang tercantum dengan 403 |
| 404 | Tidak menyebutkan penyebabnya | Permintaan unggah dan unduh file |

## Selengkapnya tentang pembatasan Claude API

<CardGroup cols={3}>
  <Card title="Pembatasan Claude API di sandbox terbatas" icon="shield" href="https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls">
    Periksa apakah pembatasan memengaruhi kode sandbox Anda
  </Card>

  <Card title="Pindahkan panggilan Claude API keluar dari sandbox terbatas" icon="arrow-right" href="https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/migration">
    Temukan panggilan dalam kode sandbox Anda dan pindahkan
  </Card>

  <Card title="Panggilan Claude API yang gagal dari sandbox terbatas" icon="list" href="https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/rejected-calls">
    Cari panggilan yang gagal, error-nya, dan kapan error tersebut berlaku
  </Card>
</CardGroup>
