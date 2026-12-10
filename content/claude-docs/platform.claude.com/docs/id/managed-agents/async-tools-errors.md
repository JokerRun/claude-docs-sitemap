---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/async-tools-errors
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: 8e00c3d2993ee03f9f95b64cf2ecdf2de74ee365595208881e0a7c22cb4ec021
---

---
title: Error dalam sesi dengan alat asinkron
url: https://platform.claude.com/docs/id/managed-agents/async-tools-errors
description: Temukan perbaikan dan penyebab error yang dapat Anda dapatkan dalam sesi dengan alat asinkron.
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

Halaman ini mencantumkan error yang dikembalikan atau dilaporkan API untuk sesi dengan [alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools). Untuk arti “terbuka”, “penghentian”, dan “menunggu Anda”, lihat [istilah alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools#terms).

## Saat Anda membuat sesi

Setiap error ini memiliki status 400. Dua yang pertama memiliki kode error `async_tools_unsupported`, dan judulnya mengutip sebagian dari pesannya.

### `does not support async tools`

Pilih model yang [mendukung alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools#availability-feature-support), atau hilangkan `async_tools` (java, php: `asyncTools`; csharp, go: `AsyncTools`).

**Penyebab:** Model yang disebutkan dalam pesan tidak mendukung alat asinkron. API memeriksa model agen setelah [penimpaan konfigurasi](https://platform.claude.com/docs/id/managed-agents/sessions#override-agent-configuration-for-a-session) apa pun. API juga memeriksa model setiap [agen predefined](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#predefined-and-inline-agents) yang dicantumkan agen, bahkan agen yang tidak pernah dimulai oleh sesi. API tidak memeriksa model advisor.

### `is not available for this session`

Hilangkan `async_tools` (java, php: `asyncTools`; csharp, go: `AsyncTools`), atau hubungi dukungan.

**Penyebab:** Anthropic tidak menawarkan alat asinkron kepada pemanggil atau untuk konfigurasi sesi, atau telah berhenti menawarkannya. Jika Anthropic berhenti menawarkan alat asinkron untuk sesi baru, sesi yang sudah ada tetap memilikinya.

### Permintaan mengatur field ke `null`

Untuk membuat sesi tanpa alat asinkron, hilangkan field tersebut atau atur ke `{"type": "disabled"}`. Respons kemudian berisi `{"type": "disabled"}`.

**Penyebab:** API tidak menerima `"async_tools": null`.

## Saat Anda mengirim pesan

API dapat menolak event `user.message` dalam kasus seperti berikut:

| Penyebab | Status | Perbaikan |
| ----- | ----- | ----- |
| Permintaan juga memiliki event `user.interrupt` atau `user.define_outcome` selagi sesi dalam status `requires_action`. | 400 | Kirim interupsi dalam permintaan tersendiri. Jawab panggilan sebelum Anda mendefinisikan outcome. |
| Sesi telah mencapai anggarannya. | 400 | [Naikkan atau hapus anggaran](https://platform.claude.com/docs/id/managed-agents/budgets#resume-a-session-at-its-budget). |
| Permintaan menggunakan kredensial yang diterbitkan Anthropic untuk lingkungan agen atau yang dibatasi untuk satu sesi. | 403 atau 400 | Kirim pesan dari aplikasi Anda sebagai gantinya. |
| Workspace tidak mengizinkan [geografi inferensi](https://platform.claude.com/docs/id/manage-claude/data-residency) sesi. Jawaban untuk panggilan juga mungkin mendapatkan error ini. | 400 | Izinkan geografi tersebut lagi. Anda masih dapat menginterupsi agen. |

## Saat sesi berjalan

Error ini muncul sebagai event pada aliran sesi.

### Sesi tetap `running` setelah event `session.error`

Hal ini wajar selagi skrip terbuka. Untuk mengakhiri skrip tersebut, [interupsi agen](https://platform.claude.com/docs/id/managed-agents/async-tools-manage#interrupt-the-agent).

**Penyebab:** Banyak error [menghentikan agen tetapi membiarkan skripnya tetap terbuka](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-a-turn-stops-while-scripts-are-open).

### `model_request_failed_error`

Permintaan model lain yang gagal juga memiliki tipe ini. Dengan alat asinkron, periksa juga penyebab berikut:

* **Messages API menolak alat asinkron untuk model thread atau untuk organisasi Anda:** Interupsi agen untuk mengakhiri skrip terbukanya. Kemudian, buat sesi baru tanpa alat asinkron atau, jika modelnya adalah penyebabnya, dengan model yang didukung.
* **Workspace tidak mengizinkan geografi inferensi sesi:** Izinkan geografi tersebut lagi, lalu kirim pesan. Pesan error tidak menyebutkan geografi tersebut.

Untuk mengetahui apa yang dilakukan error ini terhadap skrip yang terbuka, lihat [Jika error mengakhiri skrip](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-an-error-ends-the-scripts).

### Sebuah panggilan memiliki hasil error yang tidak Anda kirim

Hentikan pekerjaan panggilan tersebut di kode Anda sendiri jika pekerjaan itu tidak boleh berlanjut.

**Penyebab:** Server [menutup panggilan tersebut](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-the-server-closes-a-call), misalnya pada saat interupsi. Panggilan yang ditolak juga mendapatkan hasil error, begitu pula panggilan bawaan atau MCP yang gagal.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Error Claude API" icon="info" href="https://platform.claude.com/docs/id/api/errors">
    Cari error yang tidak khusus untuk alat asinkron.
  </Card>
</CardGroup>
