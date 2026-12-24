---
source: platform
url: https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: 3dd8f2715e386069579cfaa86ff9dd6339a5838af762f506f2c8081478860fcd
---

---
title: Yang baru di Claude Sonnet 5.6
url: https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6
description: "Apa yang berubah dari Claude Sonnet 5.5 ke Claude Sonnet 5.6: perubahan yang merusak kompatibilitas, perbedaan perilaku, dukungan fitur, dan penolakan."
---

Biarkan Claude memeriksa apa yang akan rusak

```text
/claude-api sebutkan apa saja yang rusak saat beralih ke claude-sonnet-5-6. Jangan edit kode.
```

Claude Sonnet 5.6 menawarkan kombinasi terbaik antara kecepatan dan kecerdasan untuk beban kerja coding, agen, dan enterprise dengan cakupan yang jelas. Model ini [menggunakan effort `medium` secara default](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#the-default-effort-is-medium), sedangkan Claude Sonnet 5.5 menggunakan `high` secara default.

Perubahan ini dapat merusak kode yang ditulis untuk Claude Sonnet 5.5:

* [Thinking tidak dapat dinonaktifkan](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#thinking-cant-be-disabled)
* [Respons dapat dimulai dengan blok thinking](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#responses-can-start-with-thinking-blocks)
* [Mengedit giliran sebelumnya mengembalikan error secara default](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#editing-earlier-turns)
* [Output terstruktur memiliki alasan berhenti baru untuk ketidaksesuaian skema yang jarang terjadi](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#schema-checks)
* [Sebagian besar kata kunci skema nonstandar mengembalikan error](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#schema-keywords)
* [Penggunaan komputer memerlukan toolset](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#computer-use-toolset)
* [Alat advisor menerima lebih sedikit advisor](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#advisor-tool)
* [Beberapa nama server MCP mengembalikan error](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#mcp-server-names)
* [Output batch yang diperpanjang tidak tersedia](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6#extended-batch-output)

Untuk memperbarui kode Anda, ikuti [panduan migrasi Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide). Jika Anda menggunakan platform cloud, periksa terlebih dahulu [ID model dan penyiapan platform Anda](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#use-the-claude-sonnet-5-6-model-id).

## Perubahan yang merusak kompatibilitas

### Thinking tidak dapat dinonaktifkan

Claude Sonnet 5.6 menjalankan setiap permintaan dengan [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking). Pengaturan yang menonaktifkan thinking pada Claude Sonnet 5.5, `thinking: {"type": "between_tools"}`, mengembalikan error 400. Pesannya dimulai dengan kalimat ini:

```text wrap
"thinking.type.between_tools" is not supported for this model.
```

Jika kode Anda berjalan dengan thinking nonaktif, periksa [saran untuk kasus penggunaan Anda](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#thinking-off-use-cases). Kemudian, [beralihlah ke pemikiran adaptif dengan effort `low`](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking). Untuk menggunakan pemikiran adaptif, hilangkan field `thinking` (csharp, go: `Thinking`) atau kirim `thinking: {"type": "adaptive"}`.

### Respons dapat dimulai dengan blok thinking

Setelah Anda beralih ke pemikiran adaptif, kode yang berjalan dengan thinking nonaktif masih dapat rusak, tanpa error API. Pada Claude Sonnet 5.6, respons dapat dimulai dengan blok `thinking`, dan thinking dihitung terhadap `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`). [Pembaruan progres di antara panggilan alat](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates) dari model dikembalikan kosong secara default.

Untuk menangani perubahan ini, [perbarui cara Anda membaca respons](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#thinking-in-responses).

### Mengedit giliran sebelumnya mengembalikan error secara default

Saat Anda mengirim kembali blok thinking, API memeriksa bahwa prompt sistem, alat, dan pesan sebelumnya tidak berubah. Pada Claude Sonnet 5.6, permintaan Messages API yang gagal dalam pemeriksaan ini mengembalikan [error 400 “bound to a different conversation”](https://platform.claude.com/docs/id/api/errors#thinking-block-conversation-mismatch) secara default. Menghilangkan blok thinking kosong dari riwayat dapat menyebabkan pemeriksaan gagal, begitu pula perubahan pada daftar alat server MCP.

Permintaan yang sama mungkin berhasil pada Claude Sonnet 5.5, jadi [periksa apakah kode Anda mengedit giliran sebelumnya](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#keep-earlier-turns-unchanged) sebelum Anda beralih. Jika perbaikan lain di halaman ini mengubah alat Anda, terapkan pada percakapan baru.

### Output terstruktur memiliki alasan berhenti baru untuk ketidaksesuaian skema yang jarang terjadi

Respons yang tidak sesuai dengan skema Anda dapat memiliki alasan berhenti `schema_enforcement_failed`, yang tidak dikembalikan oleh Claude Sonnet 5.5. Amazon Bedrock mengembalikan error sebagai gantinya. Hal ini berlaku untuk [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) dan [penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use). Untuk mempelajari lebih lanjut, lihat [Pemecahan masalah output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting#schema-enforcement-failed).

Sebelum Anda mem-parsing JSON atau menjalankan panggilan alat strict, [periksa alasan berhenti dan tangani kegagalan](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#schema-checks).

### Sebagian besar kata kunci skema nonstandar mengembalikan error

Dengan output terstruktur atau penggunaan alat ketat, Claude Sonnet 5.6 mengembalikan error 400 untuk sebagian besar kata kunci yang bukan bagian dari JSON Schema. [Hapus atau ganti kata kunci nonstandar](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#schema-keywords) seperti `nullable`, meskipun Claude Sonnet 5.5 menerimanya.

### Penggunaan komputer memerlukan toolset

Claude Sonnet 5.6 mengembalikan error 400 untuk alat `computer_20251124`, yang diterima Claude Sonnet 5.5 di Amazon Bedrock. Jika Anda menggunakan alat tersebut, [beralihlah ke toolset `computer_toolset_20260801`](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#computer-use-toolset) dan perbarui loop agen Anda.

### Alat advisor menerima lebih sedikit advisor

Dengan [alat advisor](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool), yang masih dalam beta, Claude Sonnet 5.6 mengembalikan error 400 jika advisor-nya adalah Claude Sonnet 5.5. Jika Anda menggunakan advisor tersebut, [beralihlah ke advisor yang didukung](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#advisor-tool), seperti Claude Sonnet 5.6 itu sendiri.

### Beberapa nama server MCP mengembalikan error

Dengan [konektor MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector), Claude Sonnet 5.6 mengembalikan error 400 untuk beberapa nama server yang diterima Claude Sonnet 5.5. Misalnya, `localhost:8080` gagal karena mengandung titik dua. Nama pendek yang terdiri dari huruf ASCII, angka, tanda hubung, dan garis bawah tidak perlu diubah. Uji nama lainnya, dan [ganti nama server jika API menolaknya](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#mcp-server-names).

### Output batch yang diperpanjang tidak tersedia

Pada Claude Sonnet 5.5, header beta `output-300k-2026-03-24` [menaikkan batas output untuk permintaan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing#extended-output-beta). Header tersebut tidak berpengaruh pada Claude Sonnet 5.6, sehingga permintaan dengan `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) di atas batas standar mengembalikan error. Jika Anda mengirim header tersebut, [jaga output batch tetap dalam batas standar](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#extended-batch-output).

## Perbedaan perilaku

Perbedaan ini dapat memengaruhi aplikasi Anda meskipun API tidak mengembalikan error:

* **Effort:** [Tingkat effort](https://platform.claude.com/docs/id/build-with-claude/effort#effort-levels) default adalah `high` pada Claude Sonnet 5.5 dan `medium` pada Claude Sonnet 5.6. Untuk tetap di `high`, atur secara eksplisit. Suatu tingkat tidak berarti jumlah thinking yang sama pada setiap model, jadi [uji beberapa tingkat pada tugas Anda sendiri](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#recommended-changes).
* **Ringkasan thinking:** Dengan `display: "summarized"`, Claude Sonnet 5.5 melakukan streaming setiap ringkasan selama penalaran. Claude Sonnet 5.6 mengembalikan setiap ringkasan setelah penalaran berakhir, dan sisa respons tetap di-streaming. Jika Anda menggunakan streaming, perbarui klien Anda untuk [menampilkan progres dan menghindari timeout](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream) selama menunggu.
* **Pergantian model:** Blok thinking Claude Sonnet 5.5 terbawa ke [beberapa model lain](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#which-model-switches-keep-reasoning). Blok Claude Sonnet 5.6 hanya terbawa ke Claude Opus 5.6, sehingga API menghapusnya dari permintaan ke model lain. [Tetap kirim riwayat lengkap](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#switching-models) agar Claude Sonnet 5.6 dapat membaca bloknya jika Anda beralih kembali.
* **Pengeditan konteks:** Fitur beta ini dapat [menghapus hasil alat lama](https://platform.claude.com/docs/id/build-with-claude/context-editing) dari percakapan. Claude Sonnet 5.5 mendapat peringatan terlebih dahulu. Claude Sonnet 5.6 tidak, jadi [pastikan agen Anda menyimpan hasil yang dibutuhkannya](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#context-editing-warning) tepat waktu.

### API menambahkan kecepatan model ke prompt sistem

API menambahkan catatan singkat ke prompt sistem yang memberi tahu Claude Sonnet 5.6 perkiraan kecepatan menulisnya. Model menggunakan kecepatan ini untuk membuat perkiraan waktu kasar. Untuk tugas yang Anda berikan, perkiraan biasanya mengasumsikan bahwa model yang mengerjakannya. Rencananya juga mungkin tidak mencantumkan linimasa dan periode tunggu, seperti untuk rollout. Jika Anda membutuhkan linimasa, mintalah dan sebutkan siapa yang akan mengerjakannya.

Model mendapatkan catatan tersebut meskipun Anda tidak mengirim prompt sistem, dan tidak ada parameter permintaan yang menonaktifkannya. Anda tidak ditagih untuk teks catatan tersebut, tetapi teks itu dihitung terhadap “context window” (jendela konteks) dan [anggaran tugas](https://platform.claude.com/docs/id/build-with-claude/task-budgets) apa pun. Model mungkin menyebutkan kecepatannya atau mengulangi catatan tersebut.

## Dukungan fitur

Penalaran terbawa dari lebih banyak model. Claude Sonnet 5.6 membaca blok thinking dari Claude Opus 5.5 dan Claude Opus 5. Claude Sonnet 5.5 tidak dapat membaca blok tersebut. Percakapan yang berpindah ke Claude Sonnet 5.6 dari salah satu model Opus tersebut atau dari Claude Sonnet 5.5 [mempertahankan penalarannya](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#switching-models). Percakapan yang berpindah dari Claude Opus 5.6 tidak mempertahankannya.

Claude Sonnet 5.6 memiliki [batas kompleksitas skema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#explicit-limits) yang lebih tinggi. Sebuah permintaan dapat memiliki 256 alat ketat, dibandingkan dengan 20 pada Claude Sonnet 5.5.

Dengan `display: "titles"`, Claude Sonnet 5.6 dapat melakukan streaming judul singkat yang menyatakan apa yang sedang dikerjakannya, sehingga antarmuka Anda dapat menampilkan progres. [Judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/titles) ini menggantikan ringkasan thinking dan masih dalam beta pada Claude 4 dan model yang lebih baru.

## Penolakan dan fallback

Saat pengklasifikasi keamanan menolak permintaan, Anda mendapatkan respons normal dengan `stop_reason: "refusal"`. Respons juga dapat menyebutkan [kategori penolakan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories). Antisipasi perbedaan berikut dari Claude Sonnet 5.5:

* **Biologi:** Claude Sonnet 5.6 dapat menolak lebih banyak permintaan biologi dibandingkan Claude Sonnet 5.5. Penolakan ini memiliki kategori `"bio"`, yang juga dapat dipicu oleh pekerjaan ilmu hayati yang bermanfaat. Jika penolakan ini menghambat pekerjaan organisasi Anda di Claude API, ajukan permohonan ke [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program).

* **Riset kriptografi dan matematika:** Pengaman Claude Sonnet 5.6 dapat menolak riset yang bertujuan membobol kriptografi yang banyak digunakan dan diterapkan dalam sistem dunia nyata, termasuk skema lama atau yang sudah usang.

  Pengaman tersebut juga dapat menolak [riset lain dalam kriptografi, matematika, dan ilmu komputer teoretis](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#math-research-refusals) yang mungkin secara tidak langsung membantu membobol kriptografi yang diterapkan. Ini mencakup sebagian riset yang tidak berbahaya dan tampak tidak berkaitan dengan kriptografi. Semua penolakan ini memiliki kategori `"cryptanalysis"`, yang tidak dikembalikan oleh Claude Sonnet 5.5.

[Fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback) dapat menggunakan Claude Sonnet 5.5, selain Claude Sonnet 5, untuk mencoba ulang permintaan yang ditolak. Fitur ini masih dalam beta di [platform yang mendukungnya](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback#feature-availability).

Dengan `fallbacks: "default"`, [kategori penolakan menentukan modelnya](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#safety-classifiers-and-fallback), dan beberapa kategori tidak memiliki model. Claude Sonnet 5.6 memiliki default untuk penolakan `"bio"` dan `"cryptanalysis"`, yang diarahkan ke Claude Sonnet 5.5. Jika Anda menentukan model fallback sendiri, Anda dapat menambahkan `claude-sonnet-5-5` ke daftar. Tidak satu pun dari kedua pengaturan tersebut yang mencoba ulang penolakan `"general_harms"` atau `"reasoning_extraction"`.

## Selengkapnya tentang Claude Sonnet 5.6

<CardGroup cols={3}>
  <Card title="Claude Sonnet 5.6" icon="book" href="https://platform.claude.com/docs/id/models/sonnet-5-6/overview">
    ID model, batas, dan harga.
  </Card>

  <Card title="Menulis prompt untuk Claude Sonnet 5.6" icon="lightbulb" href="https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6">
    Apa yang perlu diubah dalam prompt Anda.
  </Card>

  <Card title="Panduan migrasi Claude Sonnet 5.6" icon="arrows-left-right" href="https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide">
    Apa yang perlu diubah dalam kode Anda.
  </Card>
</CardGroup>
