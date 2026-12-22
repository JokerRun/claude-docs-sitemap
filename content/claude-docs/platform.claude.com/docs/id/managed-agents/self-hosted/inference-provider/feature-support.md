---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider/feature-support
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 63e52f68830f1e5608f3aa7b888d7f3af9f973d6ba0a01558b4a411048b0b155
---

---
title: Dukungan fitur berdasarkan penyedia inferensi
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider/feature-support
description: Periksa penyedia inferensi mana yang mendukung alat web, wilayah inferensi, fallback model, dan mode cepat di Claude Managed Agents yang di-hosting sendiri.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Beberapa fitur Claude Managed Agents yang di-hosting sendiri bergantung pada [penyedia inferensi](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider) yang menjawab panggilan model dari server Anda. Periksa fitur-fitur tersebut sebelum Anda memilih atau beralih penyedia, karena fitur yang tidak tersedia tidak selalu menyebabkan error.

Halaman ini menyebut penyedia berdasarkan nilai `inference.provider` mereka: `anthropic` (Claude API), `bedrock`, `vertex`, `foundry`, atau `gateway` (gateway model Anda sendiri, yang juga memiliki [pengaturan `format`](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#model-gateway)). Dukungan juga dapat bervariasi berdasarkan model dan wilayah, jadi periksa juga dokumentasi penyedia Anda.

## Alat web

Setelah Anda [mengaktifkan alat web](https://platform.claude.com/docs/id/managed-agents/self-hosted/web-tools#turn-on-web-tools), setiap alat tersedia dengan penyedia berikut:

| Alat | Penyedia yang didukung |
| ----- | ----- |
| `web_search` | `anthropic`, `vertex`, `foundry`, dan `gateway` dengan format `anthropic-messages` |
| `web_fetch` | `anthropic`, `foundry`, dan `gateway` dengan format `anthropic-messages` |

Dengan penyedia atau format lain, agen berjalan tanpa alat tersebut. Anda tidak mendapatkan error, dan definisi agen tetap mencantumkan alat tersebut. Untuk memberikan akses web kepada agen-agen tersebut, gunakan [alat kustom](https://platform.claude.com/docs/id/managed-agents/tools#custom-tools) atau [server MCP](https://platform.claude.com/docs/id/managed-agents/self-hosted/mcp-servers).

## Wilayah inferensi

Dengan `anthropic`, agen dapat [menetapkan wilayah tempat inferensi dijalankan](https://platform.claude.com/docs/id/managed-agents/agent-setup#pin-the-inference-geo) dengan mengatur `inference_geo` (java, php: `inferenceGeo`; csharp, go: `InferenceGeo`). Dengan penyedia lain, server Anda menolak permintaan yang mengatur field tersebut.

<Warning>
  Sebelum Anda beralih dari `anthropic`, pastikan penyedia baru berjalan di wilayah yang ditetapkan oleh agen Anda. Agen yang sudah ada tetap berjalan dan masih menampilkan wilayahnya, tetapi server Anda mengabaikannya tanpa peringatan.
</Warning>

## Fallback model

Dengan `anthropic`, model Claude lain dapat menjawab permintaan yang ditolak oleh pengklasifikasi keamanan. Server Anda meminta [fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback) ini secara default, kecuali untuk agen yang menetapkan wilayah. Anthropic memilih model fallback, yang mungkin kurang mampu dibandingkan model milik agen itu sendiri.

Tidak ada event yang melaporkan fallback. Jika model fallback menulis balasan terakhir, pengambilan sesi menampilkan ID model tersebut sebagai ganti ID model milik agen.

Untuk hanya mengizinkan model yang disebutkan oleh agen Anda, atur `inference.model_fallback` ke `false` dan [terapkan perubahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file). Permintaan yang ditolak kemudian mengakhiri giliran dengan penolakan, seperti yang terjadi pada setiap penyedia lainnya. Hapus pengaturan ini sebelum Anda beralih penyedia, karena hanya `anthropic` yang menerimanya.

## Mode cepat

Agen meminta [mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) dengan mengatur `speed` (csharp, go: `Speed`) ke `"fast"`. Jangan sertakan field tersebut kecuali kedua hal berikut terpenuhi:

* **Server Anda menerima mode cepat untuk model tersebut:** Jika tidak, penyimpanan agen gagal dengan `fast speed not supported for model`. Jika server Anda berhenti menerimanya, misalnya setelah beralih penyedia, agen yang sudah ada berjalan pada kecepatan standar tanpa error.
* **Penyedia Anda menyajikan model tersebut dalam mode cepat:** Jika tidak, Anda dapat menyimpan agen, tetapi gilirannya dapat gagal.

### Model yang menerima mode cepat

Dengan `anthropic` atau gateway model yang menggunakan format `anthropic-messages`, server Anda menerima mode cepat untuk model-model berikut secara default:

* Claude Fable 5.2
* Claude Opus 5.5
* Claude Opus 5

Claude Opus 4.6 juga menerima pengaturan ini tetapi [berjalan pada kecepatan standar](https://platform.claude.com/docs/id/build-with-claude/fast-mode#checking-which-speed-was-used). Server Anda menolaknya untuk Claude Opus 4.8, sebagaimana Claude API.

Dengan `bedrock` atau dengan gateway model dalam format lain, mode cepat nonaktif secara default. Jika penyedia Anda menyajikannya untuk suatu model, atur `fast_supported` ke `true` dalam [entri model tersebut](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#model-entries). Mode cepat tidak tersedia dengan `vertex`.

### Mode cepat di Microsoft Foundry

Dengan `foundry`, mode cepat adalah model terpisah. Setiap permintaan ke model tersebut berjalan dalam mode cepat dan biayanya lebih tinggi dari harga standar. Jangan atur `fast_supported` pada model standar `claude-opus-5-5`, atau setiap giliran akan gagal untuk agen yang meminta mode cepat.

Untuk menjalankan Claude Opus 5.5 dalam mode cepat, ikuti langkah-langkah berikut:

1. Di Microsoft Foundry, deploy model `claude-opus-5-5-fast` dengan nama tersebut.

2. Tambahkan ID model ke [file pengaturan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#where-settings-go) Anda dan [terapkan perubahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file):

   ```yaml
   models:
     settings:
       claude-opus-5-5-fast: {}
   ```

3. Atur model setiap agen ke `claude-opus-5-5-fast` dan jangan sertakan `speed` (csharp, go: `Speed`).

## Fitur lainnya

Alat kustom, alat MCP, dan alat yang dijalankan oleh worker Anda tersedia dengan setiap penyedia.

[Alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools) tersedia dengan `anthropic`, `bedrock`, `vertex`, dan `foundry`. Dengan `gateway` atau di AWS GovCloud, jangan sertakan `async_tools` (java, php: `asyncTools`; csharp, go: `AsyncTools`) saat Anda membuat sesi.

Jika Anda berencana menggunakan deteksi risiko, periksa penyedia Anda terhadap [detail ketersediaan deteksi risiko](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/settings-and-limits#availability-details).

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Penyedia inferensi" icon="cloud" href="https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider">
    Hubungkan server Anda ke penyedia cloud atau gateway model.
  </Card>
</CardGroup>
