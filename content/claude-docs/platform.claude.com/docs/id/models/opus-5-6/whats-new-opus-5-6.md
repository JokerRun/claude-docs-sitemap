---
source: platform
url: https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: 8a481bd6dcb25863dfc5a0e8d9182dd879b30fe3971ccdb17c572920e3f5f23e
---

---
title: Yang baru di Claude Opus 5.6
url: https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6
description: "Apa saja yang berubah dari Claude Opus 5.5 ke Claude Opus 5.6: perubahan yang merusak kompatibilitas, perbedaan perilaku, kemampuan baru, dukungan fitur, dan penolakan."
---

Biarkan Claude memeriksa apa yang akan rusak

```text
/claude-api sebutkan apa saja yang rusak saat beralih ke claude-opus-5-6. Jangan ubah kode.
```

Claude Opus 5.6 dibuat untuk pekerjaan coding agentik dan pekerjaan pengetahuan yang berjalan lama. Model ini menerima pengaturan thinking, effort, dan tool choice yang sama dengan Claude Opus 5.5.

Perubahan berikut dapat merusak kode yang ditulis untuk Claude Opus 5.5:

* [Retensi data 30 hari diwajibkan, kecuali untuk organisasi yang memenuhi syarat](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#data-retention)
* [Mengedit giliran sebelumnya mengembalikan error secara default](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#editing-earlier-turns)
* [Output terstruktur memiliki alasan berhenti baru untuk ketidaksesuaian skema yang jarang terjadi](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#schema-checks)
* [Sebagian besar kata kunci skema nonstandar mengembalikan error](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#schema-keywords)
* [Penggunaan komputer di Amazon Bedrock memerlukan toolset](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#computer-use-toolset)
* [Beberapa nama server MCP mengembalikan error](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#mcp-server-names)
* [Permintaan mode cepat dapat mengembalikan error](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#fast-mode)
* [Output batch yang diperpanjang tidak tersedia](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#extended-batch-output)

Untuk memperbarui kode Anda, ikuti [panduan migrasi Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide). Jika Anda menggunakan platform cloud, periksa terlebih dahulu [ID model dan penyiapan platform Anda](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#use-the-claude-opus-5-6-model-id).

## Perubahan yang merusak kompatibilitas

### Retensi data 30 hari diwajibkan, kecuali untuk organisasi yang memenuhi syarat

Claude Opus 5.6 mewajibkan retensi data 30 hari kecuali organisasi Anda memenuhi syarat untuk menggunakannya dengan “zero data retention” (retensi data nol), atau ZDR. Di Claude API, permintaan yang tidak memenuhi persyaratan ini mengembalikan error 400. Di Claude Models on Google Cloud (Google managed), permintaan seperti itu mengembalikan error 403 hingga Anda [mengaktifkan berbagi data](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed#data-sharing). Claude Opus 5.5 tidak memiliki persyaratan seperti itu.

Jika Anda menggunakan [Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope) atau platform cloud, [periksa apakah Anda perlu mengaktifkan retensi](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#data-retention) sebelum beralih.

### Mengedit giliran sebelumnya mengembalikan error secara default

Saat Anda mengirim kembali blok thinking, API memeriksa bahwa “system prompt” (prompt sistem), alat, dan pesan sebelumnya tidak berubah. Di Claude Opus 5.6, permintaan Messages API yang gagal dalam pemeriksaan ini mengembalikan [error 400 “bound to a different conversation”](https://platform.claude.com/docs/id/api/errors#thinking-block-conversation-mismatch) secara default. Menghilangkan blok thinking kosong dari riwayat dapat menyebabkan pemeriksaan gagal, begitu pula perubahan dalam daftar alat server MCP.

Permintaan yang sama mungkin berhasil di Claude Opus 5.5, jadi [periksa apakah kode Anda mengedit giliran sebelumnya](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#keep-earlier-turns-unchanged) sebelum beralih. Jika perbaikan lain di halaman ini mengubah prompt sistem atau alat Anda, terapkan perbaikan tersebut di percakapan baru.

### Output terstruktur memiliki alasan berhenti baru untuk ketidaksesuaian skema yang jarang terjadi

Respons yang tidak sesuai dengan skema Anda dapat memiliki alasan berhenti `schema_enforcement_failed`, yang tidak dikembalikan oleh Claude Opus 5.5. Amazon Bedrock mengembalikan error sebagai gantinya. Hal ini berlaku untuk [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) dan [penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use). Untuk mempelajari lebih lanjut, lihat [Pemecahan masalah output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting#schema-enforcement-failed).

Sebelum Anda mem-parsing JSON atau menjalankan panggilan alat strict, [periksa alasan berhenti dan tangani kegagalan](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#schema-checks).

### Sebagian besar kata kunci skema nonstandar mengembalikan error

Dengan output terstruktur atau penggunaan alat ketat, Claude Opus 5.6 mengembalikan error 400 untuk sebagian besar kata kunci yang bukan bagian dari JSON Schema. [Hapus atau ganti kata kunci nonstandar](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#schema-keywords) seperti `nullable`, meskipun Claude Opus 5.5 menerimanya.

### Penggunaan komputer di Amazon Bedrock memerlukan toolset

Claude Opus 5.6 mengembalikan error 400 untuk alat `computer_20251124`, yang diterima Claude Opus 5.5 di Amazon Bedrock. Jika Anda menggunakan alat tersebut, [pindah ke toolset `computer_toolset_20260801`](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#computer-use-on-amazon-bedrock) dan perbarui loop agen Anda.

### Beberapa nama server MCP mengembalikan error

Dengan [konektor MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector), Claude Opus 5.6 mengembalikan error 400 untuk beberapa nama server yang diterima Claude Opus 5.5. Misalnya, `localhost:8080` gagal karena mengandung titik dua. Nama pendek yang terdiri dari huruf ASCII, angka, tanda hubung, dan garis bawah tidak perlu diubah. Uji nama lainnya, dan [ganti nama server jika API menolaknya](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#mcp-server-names).

### Permintaan mode cepat dapat mengembalikan error

Jika mode cepat tidak tersedia untuk permintaan Claude Opus 5.6 Anda, mengatur `speed: "fast"` akan mengembalikan error. Periksa [ketersediaan mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode#feature-availability) sebelum beralih, dan [perbarui permintaan yang memintanya](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#fast-mode).

### Output batch yang diperpanjang tidak tersedia

Di Claude Opus 5.5, header beta `output-300k-2026-03-24` [menaikkan batas output untuk permintaan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing#extended-output-beta). Header tersebut tidak berpengaruh pada Claude Opus 5.6, sehingga permintaan dengan `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) di atas batas standar mengembalikan error. Jika Anda mengirim header tersebut, [jaga output batch tetap dalam batas standar](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#batch-output).

## Perbedaan perilaku

Perbedaan berikut dapat memengaruhi aplikasi Anda bahkan ketika API tidak mengembalikan error:

* **Effort:** Claude Opus 5.6 dan Claude Opus 5.5 memiliki lima [tingkat effort](https://platform.claude.com/docs/id/build-with-claude/effort#effort-levels) yang sama, tetapi suatu tingkat tidak berarti jumlah thinking yang sama pada masing-masing model. Mulailah dari `medium`, default pada keduanya, dan [uji beberapa tingkat pada tugas Anda sendiri](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#calibrate-effort).
* **Ringkasan thinking:** Dengan `display: "summarized"`, Claude Opus 5.5 melakukan streaming setiap ringkasan selama penalaran. Claude Opus 5.6 mengembalikan setiap ringkasan setelah penalaran selesai, dan bagian respons lainnya tetap di-streaming. Jika Anda menggunakan streaming, perbarui klien Anda untuk [menampilkan progres dan menghindari timeout](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream) selama menunggu. Saat model berpikir, API mengirim event `thinking_delta` kosong sekitar sekali per detik. Jika klien Anda memiliki idle timeout, reset timeout tersebut pada event apa pun.
* **Pergantian model:** Blok thinking Claude Opus 5.5 terbawa ke [beberapa model lain](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#which-model-switches-keep-reasoning). Blok Claude Opus 5.6 tidak terbawa, sehingga API menghapusnya dari permintaan ke model lain. [Tetap kirim riwayat lengkap](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#switching-models) agar Claude Opus 5.6 dapat membaca bloknya jika Anda beralih kembali.
* **Akun:** Blok thinking Claude Opus 5.5 tidak terikat pada akun. Blok Claude Opus 5.6 hanya berfungsi di [akun yang menghasilkannya](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#accounts-by-platform) atau akun yang ditautkan, dan API menghapusnya di tempat lain. Jika Anda menggunakan beberapa akun (organisasi, di Claude API), [lanjutkan setiap percakapan di tempat percakapan itu dimulai](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#replay-thinking-blocks-through-the-producing-account).
* **Compaction:** Claude Opus 5.6 menulis ringkasan yang lebih panjang daripada Claude Opus 5.5 untuk [compaction](https://platform.claude.com/docs/id/build-with-claude/compaction), yang masih dalam beta. Dengan `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) yang rendah, ringkasan dapat terpotong atau hilang, jadi [sisakan ruang untuk ringkasan](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#compaction-max-tokens).
* **Pengeditan konteks:** Fitur beta ini dapat [menghapus hasil alat lama](https://platform.claude.com/docs/id/build-with-claude/context-editing) dari percakapan. Claude Opus 5.5 mendapat peringatan terlebih dahulu. Claude Opus 5.6 tidak, jadi [pastikan agen Anda menyimpan hasil yang dibutuhkannya](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#context-editing-warning) tepat waktu.
* **Panggilan alat:** Claude Opus 5.6 lebih sering memanggil alat server dan alat klien dalam respons yang sama dibandingkan Claude Opus 5.5. Jika Anda menggunakan kedua jenis alat, [periksa loop alat Anda](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#recommended-changes-from-claude-opus-5-5).

Gaya kerja model juga berbeda. Anda dapat menyesuaikannya dengan prompt di percakapan baru, yang menghindari [pengeditan giliran sebelumnya](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#editing-earlier-turns):

* **Riset:** Dengan alat pencarian atau dokumen, Claude Opus 5.6 mungkin membaca lebih banyak daripada Claude Opus 5.5, dan terkadang lebih banyak daripada yang dibutuhkan tugas. Jika pembacaan tambahan tersebut menaikkan biaya Anda, [jaga agar risetnya tetap terfokus](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#keep-research-focused).
* **Penulisan:** Claude Opus 5.6 menulis lebih ringkas daripada Claude Opus 5.5. Dalam kasus yang jarang terjadi, tulisannya terlalu singkat untuk pekerjaan yang mendetail seperti tinjauan hukum. Untuk pekerjaan tersebut, [minta detail lengkap](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#full-detail-in-written-work).
* **Rencana:** Dalam coding agentik, Claude Opus 5.6 mungkin mulai memanggil alat sebelum menyatakan apa yang direncanakannya. Jika pengguna Anda membutuhkan rencana terlebih dahulu, [minta pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#user-facing-progress-updates).

### API menambahkan kecepatan model ke prompt sistem

API menambahkan catatan singkat ke prompt sistem yang memberi tahu Claude Opus 5.6 perkiraan kecepatan menulisnya. Model menggunakan kecepatan ini untuk membuat perkiraan waktu kasar. Untuk tugas yang Anda berikan, perkiraan tersebut biasanya mengasumsikan bahwa model yang mengerjakannya. Rencananya juga mungkin tidak menyertakan linimasa dan periode tunggu, misalnya untuk rollout. Jika Anda membutuhkan linimasa, mintalah dan sebutkan siapa yang akan mengerjakan pekerjaan tersebut.

Model mendapat catatan ini meskipun Anda tidak mengirim prompt sistem, dan tidak ada parameter permintaan yang dapat menonaktifkannya. Anda tidak ditagih untuk teks catatan tersebut, tetapi teks itu dihitung dalam “context window” (jendela konteks) dan [anggaran tugas](https://platform.claude.com/docs/id/build-with-claude/task-budgets) apa pun. Model mungkin menyebutkan kecepatannya atau mengulangi catatan tersebut.

## Kemampuan baru

Claude Opus 5.6 dapat membangun adegan 3D, simulasi, dan penjelasan animasi dengan menulis kode. Model ini juga dapat bernalar tentang bagaimana bagian-bagian fisik saling cocok dan bekerja bersama.

## Dukungan fitur

Claude Opus 5.6 membaca blok thinking dari Claude Sonnet 5.6, Claude Fable 5.2, dan Claude Mythos 5.2. Claude Opus 5.5 tidak dapat membaca blok tersebut. Percakapan yang berpindah ke Claude Opus 5.6 dari salah satu model ini atau dari Claude Opus 5.5 [mempertahankan penalarannya](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#switching-models).

Claude Opus 5.6 memiliki [batas kompleksitas skema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#explicit-limits) yang lebih tinggi. Satu permintaan dapat memiliki 256 alat strict, dibandingkan dengan 20 di Claude Opus 5.5.

Dengan `display: "titles"`, Claude Opus 5.6 dapat melakukan streaming judul singkat yang menyatakan apa yang sedang dikerjakannya, sehingga antarmuka Anda dapat menampilkan progres. [Judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/titles) ini menggantikan ringkasan thinking dan tersedia dalam beta pada model Claude 4 dan yang lebih baru.

## Penolakan dan fallback

Ketika pengklasifikasi keamanan menolak suatu permintaan, Anda mendapatkan respons normal dengan `stop_reason: "refusal"`. Respons juga dapat menyebutkan [kategori penolakan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories). Antisipasi perbedaan berikut dari Claude Opus 5.5:

* **Biologi:** Claude Opus 5.6 mungkin menolak beberapa permintaan biologi yang dijawab oleh Claude Opus 5.5. Penolakan ini memiliki kategori `"bio"`, yang juga dapat dipicu oleh pekerjaan ilmu hayati yang bermanfaat. Jika penolakan tersebut menghambat pekerjaan organisasi Anda di Claude API, ajukan permohonan ke [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program).
* **Pengembangan LLM:** Kategori penolakan `"frontier_llm"` mencakup permintaan yang mungkin melibatkan pekerjaan yang dapat mempercepat pengembangan AI frontier. Dalam kategori ini, Claude Opus 5.6 menolak lebih banyak permintaan daripada Claude Opus 5.5 tentang [aspek spesifik pengembangan LLM](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#safeguard-refusals), seperti riset pretraining.
* **Riset kriptografi dan matematika:** Kedua model dapat menolak riset yang bertujuan membobol kriptografi yang banyak digunakan. Claude Opus 5.6 lebih mungkin daripada Claude Opus 5.5 untuk menolak riset yang mungkin secara tidak langsung membantu membobol kriptografi tersebut. Riset tersebut mencakup [kriptografi, matematika, dan ilmu komputer teoretis](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#math-research-refusals), termasuk sebagian pekerjaan tidak berbahaya yang tampak tidak berkaitan. Semua penolakan ini memiliki kategori `"cryptanalysis"`.
* **Penolakan yang dipersoalkan:** Jika aplikasi Anda memberi tahu Claude Opus 5.6 tentang suatu penolakan lalu melanjutkan, model mungkin mengatakan bahwa penolakan tersebut tampak keliru. Untuk mengurangi komentar semacam itu, [jelaskan penolakan dengan kata-kata yang disarankan](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#after-a-classifier-stop).

[Fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback) dapat menggunakan Claude Opus 5.5, selain Claude Opus 5 dan Claude Opus 4.8, untuk mencoba ulang permintaan yang ditolak. Fitur ini tersedia dalam beta di [platform yang mendukungnya](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback#feature-availability).

Dengan `fallbacks: "default"`, [kategori penolakan menentukan modelnya](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#fallback-models), dan beberapa kategori tidak memiliki model fallback. Jika Anda menentukan model fallback sendiri, Anda dapat menambahkan `claude-opus-5-5` ke daftar. Jika Anda menulis sendiri logika percobaan ulang, [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit), yang masih dalam beta, berlaku untuk ketiga model. Fallback sisi server tidak pernah mencoba ulang penolakan `"general_harms"` atau `"reasoning_extraction"`.

## Selengkapnya tentang Claude Opus 5.6

<CardGroup cols={3}>
  <Card title="Claude Opus 5.6" icon="book" href="https://platform.claude.com/docs/id/models/opus-5-6/overview">
    ID model, batas, dan harga.
  </Card>

  <Card title="Menulis prompt untuk Claude Opus 5.6" icon="lightbulb" href="https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6">
    Apa yang perlu diubah dalam prompt Anda.
  </Card>

  <Card title="Panduan migrasi Claude Opus 5.6" icon="arrows-left-right" href="https://platform.claude.com/docs/id/models/opus-5-6/migration-guide">
    Apa yang perlu diubah dalam kode Anda.
  </Card>
</CardGroup>
