---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/agent-skills/claude-api-skill
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: 290e478d4894d1889706f21469248eb9e3c183088c7237fd268356a32e3e6e68
---

---
title: Skill Claude API
url: https://platform.claude.com/docs/id/agents-and-tools/agent-skills/claude-api-skill
description: Agent Skill open-source yang menyediakan materi referensi API terkini, dokumentasi SDK, dan praktik terbaik bagi Claude untuk membangun aplikasi dengan Claude API dan Claude Managed Agents.
---

Skill `claude-api` adalah [Agent Skill](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview) open-source yang menyediakan materi referensi yang terperinci dan terkini bagi Claude untuk membangun aplikasi di dua surface Anthropic:

* **Messages API:** Permukaan utama untuk permintaan tunggal, chat “streaming”, “tool use” (penggunaan alat), pemrosesan batch, “prompt caching” (caching prompt), “structured outputs” (output terstruktur), dan loop agen kustom
* **Claude Managed Agents (beta):** Permukaan yang di-host oleh Anthropic untuk agen stateful yang dikelola server dengan eksekusi alat yang di-host oleh Anthropic, konfigurasi agen persisten, dan sandbox per sesi

Skill ini mencakup delapan bahasa pemrograman untuk Messages API maupun Managed Agents: Python, TypeScript, C#, Go, Java, PHP, Ruby, dan cURL.

Skill ini disertakan bersama [Claude Code](https://code.claude.com/docs/en/overview) dan juga tersedia di [repositori skills Anthropic](https://github.com/anthropics/skills) open-source, tempat Anda dapat menginstalnya di lingkungan apa pun yang mendukung Agent Skills.

Skill ini menggunakan [progressive disclosure](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview#how-skills-work) (pengungkapan bertahap) agar konteks tetap efisien: Claude hanya memuat dokumentasi yang relevan dengan bahasa proyek Anda, permukaan (Messages API atau Managed Agents), dan tugas spesifik yang sedang dikerjakan (penggunaan alat, streaming, batch, dan sebagainya), alih-alih memuat semuanya sekaligus.

## Apa yang disediakan skill ini

Saat dipicu, skill ini membekali Claude dengan:

**Untuk Messages API:**

* **Dokumentasi SDK khusus bahasa:** Instalasi, panduan memulai cepat, pola umum, dan penanganan error untuk bahasa proyek Anda
* **Panduan penggunaan alat:** Contoh khusus bahasa dan [dasar-dasar konseptual](https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview) untuk “function calling” (pemanggilan fungsi), termasuk tool runner beta jika tersedia
* **Pola streaming:** Detail implementasi untuk membangun UI chat dan menangani tampilan inkremental
* **Pemrosesan batch:** Pemrosesan batch offline dengan biaya 50 persen
* **Caching prompt:** Desain stabilitas prefiks, penempatan breakpoint, dan audit terhadap penyebab invalidasi diam-diam
* **Migrasi model:** Panduan langkah demi langkah untuk bermigrasi ke model Claude yang lebih baru (termasuk perubahan yang merusak kompatibilitas dan pergeseran perilaku pada [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/migration-guide#migrating-from-claude-opus-5), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/migration-guide#migrating-from-claude-sonnet-5), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/migration-guide), dan [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/migration-guide))
* **Migrasi pemikiran yang dipertahankan:** Menemukan, mengukur, dan memperbaiki pengeditan riwayat yang membuat blok `thinking` tidak valid, tersedia melalui subperintah `/claude-api preserved-thinking-migration`
* **Penyiapan profil pengguna:** Mengubah kode Anda untuk [membuat profil pengguna dan mengatribusikan permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests) bagi pelanggan akhir yang menggunakan Claude melalui produk Anda, tersedia melalui subperintah `/claude-api user-profiles` dari skill yang disertakan bersama versi terbaru Claude Code
* **Kelayakan ZDR pelanggan:** Menulis kode untuk [memeriksa pelanggan akhir mana yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility) untuk “zero data retention” (retensi data nol), atau ZDR, tersedia melalui subperintah `/claude-api customer-zdr-eligibility`
* **Informasi model terkini:** ID model, ukuran “context window” (jendela konteks), dan harga
* **Kesalahan umum:** Panduan terperinci untuk menghindari kesalahan yang sering terjadi saat berintegrasi dengan API

Subperintah `customer-zdr-eligibility` memerlukan versi terbaru Claude Code. Subperintah ini tidak tersedia ketika Claude Code berjalan melalui platform cloud atau [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway), atau ketika telemetri dinonaktifkan.

**Untuk Managed Agents (beta):**

* **Alur onboarding:** Panduan berbasis wawancara untuk menyiapkan Managed Agent baru, tersedia melalui subperintah `/claude-api managed-agents-onboard`
* **Pemeriksaan panduan keamanan:** Pemeriksaan hanya-baca terhadap pengaturan agen berdasarkan [Amankan deployment Managed Agents Anda](https://platform.claude.com/docs/id/managed-agents/secure-deployment), tersedia melalui subperintah `/claude-api managed-agents-secure` dari skill yang disertakan bersama Claude Code
* **Dokumentasi Managed Agents khusus bahasa:** Membuat agen persisten, memulai sesi, streaming event, dan menangani konfirmasi alat untuk Python, TypeScript, C#, Go, Java, PHP, Ruby, dan cURL
* **Pola klien:** Penyambungan ulang stream tanpa kehilangan data, gerbang antrean/diproses `processed_at`, penanganan interupsi, jebakan file-mount, dan penanganan kredensial
* **Batasan deployment:** Platform mana saja yang mendukung Managed Agents, serta Messages API dengan penggunaan alat sebagai alternatif pada platform yang tidak mendukungnya

## Kapan skill ini aktif

Skill ini aktif dengan dua cara:

**Aktivasi otomatis** terjadi ketika:

* Kode Anda mengimpor SDK Anthropic (`anthropic` untuk Python, `@anthropic-ai/sdk` untuk TypeScript/JavaScript)
* Anda meminta Claude membantu membangun, men-debug, atau mengoptimalkan sesuatu dengan Claude API, SDK Anthropic, atau Managed Agents
* Anda menambahkan, memodifikasi, atau menyetel fitur Claude dalam sebuah file (caching prompt, pemikiran adaptif, compaction, penggunaan alat, batch, file, kutipan, memori) atau referensi model

**Pemanggilan manual** terjadi ketika Anda mengetik `/claude-api` (dengan subperintah atau teks opsional) di lingkungan mana pun tempat skill ini diinstal.

Skill ini tidak aktif untuk tugas pemrograman umum, pekerjaan ML/data-science, atau kode yang mengimpor SDK AI lain (seperti OpenAI).

## Bahasa yang didukung

Skill ini mendeteksi bahasa proyek Anda secara otomatis dengan memeriksa file proyek (misalnya, `requirements.txt` untuk Python, `tsconfig.json` untuk TypeScript, `go.mod` untuk Go) dan memuat dokumentasi yang sesuai.

| Bahasa | SDK Messages API | Tool runner | Managed Agents |
| ----- | ----- | ----- | ----- |
| Python | Ya | Ya (beta) | Ya (beta) |
| TypeScript | Ya | Ya (beta) | Ya (beta) |
| C# | Ya | Ya (beta) | Ya (beta) |
| Go | Ya | Ya (beta) | Ya (beta) |
| Java | Ya | Ya (beta) | Ya (beta) |
| PHP | Ya | Ya (beta) | Ya (beta) |
| Ruby | Ya | Ya (beta) | Ya (beta) |
| cURL | Ya | T/A | Ya (beta) |

Jika proyek Anda menggunakan beberapa bahasa, Claude akan menanyakan bahasa mana yang berlaku. Untuk bahasa yang tidak didukung (Rust, Swift, C++), skill ini menyediakan contoh cURL/HTTP mentah.

## Cara menggunakan skill ini

### Di Claude Code (disertakan)

Skill ini disertakan bersama [Claude Code](https://code.claude.com/docs/en/overview) dan tidak memerlukan instalasi. Saat Anda meminta Claude membantu membangun sesuatu dengan Claude API, atau saat proyek Anda sudah mengimpor SDK Anthropic, skill ini aktif secara otomatis.

Anda juga dapat memanggilnya secara langsung:

Gunakan skill ini di Claude Code

```text
/claude-api
```

Untuk informasi lebih lanjut tentang cara kerja skill bawaan di Claude Code, lihat [dokumentasi skills Claude Code](https://code.claude.com/docs/en/skills#bundled-skills).

### Dari repositori skills

Sumber skill ini tersedia di [repositori skills Anthropic](https://github.com/anthropics/skills). Anda dapat menginstalnya menggunakan perintah `npx`:

```bash
npx skills add https://github.com/anthropics/skills --skill claude-api
```

Atau minta Claude Code untuk menginstalnya sebagai [plugin Claude Code](https://code.claude.com/docs/en/plugins):

Biarkan Claude Code menginstalnya untuk Anda

```text
Instal plugin claude-api dari marketplace plugin anthropics/skills
```

<Accordion title="Perintah instalasi manual">
  ```text wrap
  /plugin marketplace add anthropics/skills
  /plugin install claude-api@anthropic-agent-skills
  ```
</Accordion>

## Bermigrasi ke model Claude yang lebih baru

Skill Claude API dapat melakukan migrasi model Claude di seluruh basis kode. Panggil secara langsung dengan subperintah `migrate`:

Biarkan Claude Code memigrasikan kode Anda

```text
/claude-api migrate proyek ini ke model Claude Opus terbaru
```

Anda juga dapat memberikan cakupan spesifik di awal untuk melewati pertanyaan konfirmasi cakupan:

Biarkan Claude Code memigrasikan kode Anda

```text
/claude-api migrate semua yang ada di bawah src/ ke model Claude Opus terbaru
```

Biarkan Claude Code memigrasikan kode Anda

```text
/claude-api migrate apps/api.py dan apps/worker.py ke model Claude Opus terbaru
```

Ketika cakupannya ambigu (misalnya, `/claude-api migrate to claude-opus-5-5` tanpa keterangan lain), skill ini meminta Anda memilih antara seluruh direktori kerja, subdirektori tertentu, atau daftar file eksplisit sebelum mengedit file apa pun. Ini berlaku untuk pemanggil Messages API maupun Managed Agents.

Skill ini menangani:

* **Penggantian ID model**, termasuk konstanta SDK bertipe (`Model.CLAUDE_OPUS_4_8` → `Model.CLAUDE_OPUS_5_5`) di semua bahasa yang didukung, serta mengklasifikasikan setiap file sebagai pemanggil, pendefinisi model, atau referensi string buram sebelum mengedit

* **Deteksi platform cloud**, mempertahankan format ID model khusus platform (misalnya, prefiks `anthropic.` di Amazon Bedrock) dan melewati perubahan untuk fitur yang tidak tersedia di platform yang dioperasikan mitra

* **Perubahan parameter yang merusak kompatibilitas**, seperti menghapus `temperature`, `top_p`, dan `top_k` untuk Claude Opus 4.8 dan Claude Opus 4.7, serta mengonversi `thinking: {type: "enabled", budget_tokens: N}` menjadi `thinking: {type: "adaptive"}`

* **Penggantian prefill**, mengonversi pola prefill pesan asisten menjadi [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) jika memungkinkan

* **Pembersihan header beta**, menghapus header beta yang tidak diperlukan oleh model target (misalnya, `effort-2025-11-24`, `fine-grained-tool-streaming-2025-05-14`, `interleaved-thinking-2025-05-14`) dan beralih kembali dari `client.beta.messages.create()` (go: `client.Beta.Messages.New()`; java: `client.beta().messages().create()`; csharp: `client.Beta.Messages.Create()`; php: `$client->beta->messages->create()`) ke `client.messages.create()` (go: `client.Messages.New()`; java: `client.messages().create()`; csharp: `client.Messages.Create()`; php: `$client->messages->create()`)

* **Kalibrasi effort**, merekomendasikan titik awal `output_config.effort` untuk model target (misalnya, nilai default `high` pada Claude Opus 5, dan `xhigh` untuk kasus penggunaan coding dan agentik pada Claude Opus 4.8 dan Claude Opus 4.7)

* **Penyetelan perilaku prompt**, menandai prompt pengendali panjang, pemicu alat, subagen, dan kepatuhan instruksi yang mungkin berperilaku berbeda pada model target

* **Penanganan default yang berubah diam-diam**, mengaktifkan kembali ringkasan pemikiran (`thinking.display: "summarized"`) ketika penalaran ditampilkan kepada pengguna pada Claude Opus 4.8 dan Claude Opus 4.7

* **Konfigurasi fallback penolakan**, dalam tiga bagian:

  * Menambahkan penanganan `stop_reason: "refusal"` sebelum membaca konten respons.

  * Memperbarui kode fallback yang ditulis berdasarkan bentuk pratinjau sebelumnya.

  * Menyiapkan [jalur percobaan ulang fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback) untuk enam model target. Model-model tersebut adalah Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, dan Claude Sonnet 5.5. Jalur tersebut menggunakan salah satu dari berikut ini:

    * [Fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#server-side-fallback): parameter `fallbacks`, biasanya dalam mode `"default"`.
    * [Fallback sisi klien dengan middleware SDK](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#client-side-fallback).
    * Percobaan ulang yang menukarkan [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit).

Saat mengedit, skill ini menjelaskan setiap perubahan dan motivasinya secara inline. Setelah selesai, skill ini menghasilkan daftar periksa item yang memerlukan verifikasi manual (biasanya tes integrasi, penyetelan prompt kontrol panjang, dan penetapan ulang baseline biaya/“rate limit” (batas laju)).

Untuk daftar lengkap perubahan khusus model yang diterapkan skill ini, lihat [Migrasi ke Claude Opus 5.5 dari Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5-5/migration-guide#migrating-from-claude-opus-5), [Migrasi ke Claude Opus 5.5 dari Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-5-5/migration-guide#migrating-from-claude-opus-4-8), [Migrasi ke Claude Sonnet 5.5 dari Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5-5/migration-guide#migrating-from-claude-sonnet-5), [panduan migrasi Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/migration-guide), dan [panduan migrasi Claude Fable 5.2 dan Claude Mythos 5.2](https://platform.claude.com/docs/id/models/fable-5-2/migration-guide).

## Memeriksa integrasi untuk pemikiran yang dipertahankan

[Pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking) menjaga blok `thinking` tetap valid hanya selama prompt `system`, `tools`, dan pesan-pesan sebelumnya tidak berubah. Untuk menemukan dan memperbaiki tempat-tempat di mana kode Anda mengedit riwayat tersebut, buka repositori yang membangun permintaan Anda dan panggil subperintah `preserved-thinking-migration`:

Biarkan Claude Code memeriksa kode Anda

```text
/claude-api preserved-thinking-migration
```

Skill ini bekerja melalui lima langkah:

1. **Cakupan:** Memeriksa apakah integrasi Anda terpengaruh, lalu mengirim tiga permintaan uji untuk mengonfirmasi bahwa API melaporkan pengeditan yang disengaja.
2. **Temukan:** Merekam beberapa sesi multi-giliran milik Anda sendiri, membandingkan (diff) permintaan yang berurutan, dan mencantumkan setiap tempat kode Anda mengedit prefiks.
3. **Ukur:** Memutar ulang sesi dengan `"drop_block"` dan melaporkan percakapan mana yang kehilangan blok `thinking`, pada giliran mana, dan mengapa.
4. **Perbaiki:** Mengganti setiap pengeditan dengan pola yang sesuai di [Ubah alat atau instruksi tanpa gagal dalam pemeriksaan prefiks](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/change-tools-or-instructions), dan mengukur lagi setelah setiap penggantian.
5. **Laporkan:** Merangkum setiap penyebab, perubahan yang dilakukan untuknya, serta jumlah sebelum dan sesudahnya.

Jika proyek Anda memiliki eval, skill ini juga membandingkan skor dan penggunaan token antara saat blok `thinking` disertakan dan saat tidak disertakan.

Permintaan uji dan pemutaran ulang adalah permintaan Messages API sungguhan, yang ditagih sesuai tarif normal model. Setiap pemutaran ulang hanya meminta beberapa token output dan menetapkan `tool_choice` ke `none`, sehingga tidak ada alat yang dijalankan. Skill ini menyebutkan biayanya dan meminta persetujuan Anda sebelum mengirimkannya.

## Menyiapkan Managed Agent

Untuk membuat kerangka Managed Agent baru, panggil subperintah `managed-agents-onboard`:

Biarkan Claude Code menyiapkan agen Anda

```text
/claude-api managed-agents-onboard
```

Skill ini menjalankan wawancara yang memandu Anda melalui model mental Managed Agents (konfigurasi Agent versus Session), membuat templat konfigurasi agen, mengonfigurasi lingkungan dan alat, menyiapkan loop sesi, dan menghasilkan kode yang dapat dijalankan untuk bahasa Anda. Skill ini juga mencakup alur wajib **Agent (sekali) → Session (setiap eksekusi)**: `model`, `system`, dan `tools` berada di agen, tidak pernah di sesi, dan Anda membuat setiap agen sekali lalu mereferensikannya berdasarkan ID.

Managed Agents memerlukan header beta `managed-agents-2026-04-01`, yang diatur SDK secara otomatis untuk semua panggilan `client.beta.agents.*`, `client.beta.environments.*`, `client.beta.sessions.*`, dan `client.beta.vaults.*`.

## Memeriksa deployment Managed Agents

Untuk membandingkan pengaturan agen dengan panduan [Amankan deployment Managed Agents Anda](https://platform.claude.com/docs/id/managed-agents/secure-deployment), panggil subperintah `managed-agents-secure` dari skill yang disertakan bersama Claude Code:

Biarkan Claude Code memeriksa agen Anda berdasarkan panduan keamanan

```text
/claude-api managed-agents-secure
```

Tambahkan ID agen setelah subperintah, atau skill ini akan menanyakannya. Skill ini mengambil panduan tersebut, lalu membaca agen, sesi-sesi terbarunya dan [deployment terjadwal](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments), serta lingkungan dan vault yang digunakannya. Kecuali Anda memintanya untuk tidak melakukannya, skill ini juga mencari teks yang tampak seperti kunci rahasia di file-file folder saat ini. Skill ini hanya mencantumkan nama file yang cocok. Skill ini tidak mengubah apa pun. Laporannya mencantumkan setiap pengaturan yang perlu diubah beserta nilai yang direkomendasikan, pertanyaan yang hanya dapat Anda jawab, dan apa saja yang tidak dibacanya.

Skill ini membaca agen dengan CLI `ant`, jadi siapkan terlebih dahulu CLI untuk workspace agen tersebut, seperti yang ditunjukkan dalam [panduan memulai cepat CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart). Skill ini memerlukan versi Claude Code terkini; jalankan `claude update` untuk memperbarui.

## Contoh penggunaan

Berikut adalah contoh tugas yang dibantu skill ini untuk ditangani Claude:

**Membangun aplikasi chat:**

Biarkan Claude Code membangunnya untuk Anda

```text
Bangun UI chat streaming dengan Claude API dalam TypeScript
```

**Memigrasikan proyek yang sudah ada:**

Biarkan Claude Code memigrasikan kode Anda

```text
/claude-api migrate basis kode ini ke model Claude Opus terbaru dan setel ulang effort
```

**Onboarding Managed Agent baru:**

Biarkan Claude Code menyiapkan agen Anda

```text
/claude-api managed-agents-onboard
```

Dalam setiap kasus, skill ini memuat dokumentasi khusus bahasa yang relevan dan memandu Claude melalui implementasi menggunakan pola API dan praktik terbaik terkini.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Agent Skills" icon="graduation-cap" href="https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview">
    Pelajari cara kerja Agent Skills dan model pengungkapan bertahap
  </Card>

  <Card title="SDK Klien" icon="code" href="https://platform.claude.com/docs/id/cli-sdks-libraries/overview">
    Jelajahi SDK resmi Anthropic untuk semua bahasa yang didukung
  </Card>

  <Card title="Repositori skills" icon="github-logo" href="https://github.com/anthropics/skills">
    Jelajahi repositori skills publik Anthropic di GitHub
  </Card>
</CardGroup>
