---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: e7cac37efbfdc1df673d35f80b4d75bb2cd250c240cf0dc7fa168a842f7ebac3
---

---
title: Menulis prompt untuk Claude Fable 5
url: https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5
description: Perbedaan perilaku dan pola prompting untuk Claude Fable 5 dan Claude Mythos 5, mencakup effort, kepatuhan instruksi, run panjang, memori, dan perubahan scaffolding.
---

Panduan ini membahas pola prompting dan scaffolding yang khusus untuk Claude Fable 5 dan Claude Mythos 5. Untuk spesifikasi, harga, dan ketersediaan model, lihat [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview). Untuk teknik yang berlaku di semua model Claude saat ini, lihat [Praktik terbaik prompting](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices).

Claude Fable 5 menangani masalah yang sebelumnya terlalu kompleks, berjalan terlalu lama, atau terlalu ambigu bagi model-model sebelumnya, dan sangat efektif untuk pekerjaan end-to-end yang membutuhkan waktu berjam-jam, berhari-hari, atau berminggu-minggu bagi seseorang untuk menyelesaikannya. Tim yang memperoleh hasil terbaik menerapkan Claude Fable 5 pada masalah tersulit mereka yang belum terpecahkan; mengujinya hanya pada beban kerja yang lebih sederhana cenderung meremehkan rentang kemampuannya. Model ini juga bekerja dengan andal pada tugas-tugas yang lebih sederhana.

Claude Fable 5 memiliki beberapa perbedaan perilaku dari Claude Opus 4.8 yang mungkin memerlukan pembaruan prompt atau scaffolding. Peningkatan kemampuan pada tingkat ini juga merupakan momen yang baik untuk mengevaluasi ulang instruksi, alat, dan guardrail mana yang masih diperlukan. Pola-pola berikut membahas perilaku yang paling sering memerlukan penyesuaian.

<Note>
  Untuk cara kerja thinking pada Claude Fable 5 dan Claude Mythos 5 (hanya pemikiran adaptif, output thinking yang hanya berupa ringkasan, tanpa anggaran “extended thinking” (pemikiran diperpanjang)), lihat [Tipe pemikiran berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#thinking-types-by-model). Untuk alasan berhenti `refusal` dan penanganan fallback, lihat [Penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback).

  Claude Fable 5 menjalankan pengklasifikasi keamanan yang menargetkan teknik keamanan siber ofensif (seperti membangun exploit, malware, atau perangkat serangan), konten biologi dan ilmu hayati (seperti metode laboratorium atau mekanisme molekuler), serta ekstraksi thinking yang diringkas dari model. Pekerjaan keamanan siber yang tidak berbahaya dan tugas ilmu hayati yang bermanfaat mungkin juga memicu pengaman ini. Untuk mengalihkan permintaan yang ditolak secara otomatis, konfigurasikan [fallback sisi server atau sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback) ke Claude Opus 4.8.
</Note>

## Peningkatan kemampuan

Dibandingkan dengan Claude Opus 4.8, Claude Fable 5 menunjukkan peningkatan dalam:

* **Otonomi jangka panjang.** Claude Fable 5 mempertahankan output yang produktif dalam periode yang panjang, menyelesaikan run berorientasi tujuan selama beberapa hari dengan retensi instruksi yang kuat di sepanjang tugas yang panjang dan kompleks.
* **Ketepatan pada percobaan pertama untuk masalah kompleks yang terspesifikasi dengan baik.** Penguji awal melaporkan implementasi sekali jalan untuk sistem yang sebelumnya membutuhkan iterasi berhari-hari.
* **Vision.** Claude Fable 5 menafsirkan gambar teknis yang padat, aplikasi web, dan tangkapan layar yang detail dengan akurasi yang jauh lebih tinggi, sering kali dengan menggunakan lebih sedikit token output, dan dilatih untuk menggunakan alat bash dan crop untuk menangani gambar yang terbalik, buram, atau penuh noise.
* **Alur kerja enterprise.** Claude Fable 5 mengikuti instruksi, tetap dalam cakupan, dan menghasilkan output berkualitas profesional pada analisis keuangan, spreadsheet, slide, dan dokumen.
* **Tinjauan kode dan debugging.** Recall dalam menemukan bug (di luar domain keamanan siber yang dicakup oleh pengklasifikasi keamanan) terlihat lebih tinggi dibandingkan Claude Opus 4.8, termasuk pencarian di seluruh basis kode dan riwayat repositori.
* **Menavigasi ambiguitas.** Claude Fable 5 bekerja dengan baik ketika diberi permintaan yang kompleks dan bercabang banyak serta diminta untuk menentukan langkah selanjutnya.
* **Delegasi dan kolaborasi.** Claude Fable 5 jauh lebih dapat diandalkan dalam mengirim dan mempertahankan subagen paralel, serta mengelola komunikasi berkelanjutan dengan subagen yang berjalan lama dan agen sejawat secara andal.

Di luar peningkatan spesifik ini, Claude Fable 5 secara umum lebih mampu daripada model-model sebelumnya pada hampir semua tugas. Claude Fable 5 tidak ditujukan untuk pekerjaan keamanan siber ofensif atau biologi dan ilmu hayati; permintaan dalam domain tersebut dapat mengembalikan [`stop_reason: "refusal"`](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback).

## Giliran yang lebih panjang secara default

Permintaan individual pada tugas yang sulit dapat berjalan selama bermenit-menit pada pengaturan [effort](https://platform.claude.com/docs/id/build-with-claude/effort) yang lebih tinggi, terutama ketika tugas tersebut memerlukan pengumpulan konteks, pembangunan, dan verifikasi mandiri, dan eksekusi otonom dapat berlangsung selama berjam-jam. Ini adalah salah satu pergeseran terbesar yang dihadapi tim saat menyesuaikan diri dengan Claude Fable 5. Sesuaikan timeout klien, streaming, dan indikator progres yang ditampilkan kepada pengguna sebelum bermigrasi, dan pertimbangkan untuk merestrukturisasi harness agar memeriksa eksekusi secara asinkron, misalnya melalui job terjadwal, alih-alih memblokir. Untuk mencegah Claude Fable 5 merencanakan secara berlebihan ketika suatu tugas ambigu:

```text wrap
When you have enough information to act, act. Do not re-derive facts already established in the conversation, re-litigate a decision the user has already made, or narrate options you will not pursue in user-facing messages. If you are weighing a choice, give a recommendation, not an exhaustive survey. This does not apply to thinking blocks.
```

## Pertimbangkan semua tingkat effort

[Effort](https://platform.claude.com/docs/id/build-with-claude/effort) adalah kontrol utama untuk trade-off antara kecerdasan, “latency” (latensi), dan biaya pada Claude Fable 5. Gunakan `high` sebagai default untuk sebagian besar tugas, dengan `xhigh` untuk beban kerja yang paling sensitif terhadap kemampuan dan `medium` atau `low` untuk pekerjaan rutin. Pengaturan effort yang lebih rendah pada Claude Fable 5 tetap berkinerja baik dan sering kali melampaui kinerja `xhigh` pada model-model sebelumnya. Kurangi effort jika suatu tugas selesai tetapi memakan waktu lebih lama dari yang diperlukan, atau jika Anda menginginkan gaya kerja yang lebih cepat dan lebih interaktif.

Pada pekerjaan rutin dengan effort yang lebih tinggi, Claude Fable 5 dapat mengumpulkan konteks dan mempertimbangkan melebihi apa yang dibutuhkan tugas. Pada saat yang sama, effort yang lebih tinggi sering menghasilkan perilaku verifikasi yang sangat baik, penalaran yang canggih, dan output yang paling teliti. Untuk mencegah perapian atau refactoring yang tidak diminta pada effort yang lebih tinggi:

```text wrap
Don't add features, refactor, or introduce abstractions beyond what the task requires. A bug fix doesn't need surrounding cleanup and a one-shot operation usually doesn't need a helper. Don't design for hypothetical future requirements: do the simplest thing that works well. Avoid premature abstraction and half-finished implementations. Don't add error handling, fallbacks, or validation for scenarios that cannot happen. Trust internal code and framework guarantees. Only validate at system boundaries (user input, external APIs). Don't use feature flags or backwards-compatibility shims when you can just change the code.
```

## Kepatuhan instruksi yang kuat

Kepatuhan terhadap instruksi telah cukup meningkat sehingga Anda dapat mengarahkan sebagian besar perilaku dengan instruksi singkat alih-alih menyebutkan setiap perilaku satu per satu. Misalnya, ketika tidak diarahkan, Claude Fable 5 dapat menguraikan lebih dari yang dibutuhkan tugas, terutama pada pengaturan effort yang lebih tinggi: meninjau opsi yang tidak akan diambilnya, menjelaskan akar penyebab secara panjang lebar, menghasilkan deskripsi PR yang sangat terstruktur, atau menulis komentar yang menarasikan apa yang dilakukan baris berikutnya. Instruksi singkat tentang keringkasan sama efektifnya dengan mencantumkan setiap pola:

```text wrap
Lead with the outcome. Your first sentence after finishing should answer "what happened" or "what did you find": the thing the user would ask for if they said "just give me the TLDR." Supporting detail and reasoning come after. Being readable and being concise are different things, and readability matters more.

The way to keep output short is to be selective about what you include (drop details that don't change what the reader would do next), not to compress the writing into fragments, abbreviations, arrow chains like A → B → fails, or jargon.
```

Hal yang sama berlaku untuk perilaku checkpoint dalam alur kerja yang berjalan lama. Agar Claude Fable 5 berhenti hanya di tempat ia benar-benar membutuhkan Anda, tidak perlu menyebutkan setiap kasus:

```text wrap
Pause for the user only when the work genuinely requires them: a destructive or irreversible action, a real scope change, or input that only they can provide. If you hit one of these, ask and end the turn, rather than ending on a promise.
```

## Landaskan klaim progres selama run panjang

Pada run otonom yang panjang, instruksikan Claude Fable 5 untuk mengaudit progres terhadap hasil alat yang sebenarnya. Dalam pengujian Anthropic, hal ini hampir menghilangkan laporan status yang dibuat-buat bahkan pada tugas yang dirancang untuk memancingnya:

```text wrap
Before reporting progress, audit each claim against a tool result from this session. Only report work you can point to evidence for; if something is not yet verified, say so explicitly. Report outcomes faithfully: if tests fail, say so with the output; if a step was skipped, say that; when something is done and verified, state it plainly without hedging.
```

## Nyatakan batasannya

Claude Fable 5 sesekali dapat mengambil tindakan yang tidak diminta (menyusun draf email padahal tidak diminta, membuat cadangan git-branch defensif). Definisikan batasan eksplisit tentang apa yang boleh dan tidak boleh dilakukan Claude Fable 5:

```text wrap
When the user is describing a problem, asking a question, or thinking out loud rather than requesting a change, the deliverable is your assessment. Report your findings and stop. Don't apply a fix until they ask for one. Before running a command that changes system state (restarts, deletes, config edits), check that the evidence actually supports that specific action. A signal that pattern-matches to a known failure may have a different cause.
```

## Subagen paralel

Claude Fable 5 mengirim subagen paralel dengan lebih mudah daripada model-model sebelumnya. Gunakan subagen dengan sering, berikan panduan eksplisit tentang kapan delegasi tepat dilakukan, dan utamakan komunikasi asinkron antara orkestrator dan subagen daripada memblokir hingga setiap subagen kembali. Subagen berumur panjang yang mempertahankan konteksnya di seluruh subtugas menghemat waktu dan biaya melalui pembacaan cache dan menghindari bottleneck pada subagen yang paling lambat.

```text wrap
Delegate independent subtasks to subagents and keep working while they run. Intervene if a subagent goes off track or is missing relevant context.
```

## Bangun sistem memori

Claude Fable 5 berkinerja sangat baik ketika dapat mencatat pelajaran dari run sebelumnya dan merujuknya. Sediakan tempat untuk menulis catatan, sesederhana file Markdown:

```text wrap
Store one lesson per file with a one-line summary at the top. Record corrections and confirmed approaches alike, including why they mattered. Don't save what the repo or chat history already records; update an existing note rather than creating a duplicate; delete notes that turn out to be wrong.
```

Untuk melakukan bootstrap sistem memori dari riwayat yang ada, minta Claude Fable 5 meninjau sesi-sesi sebelumnya:

```text wrap
Reflect on the previous sessions we've had together. Use subagents to identify core themes and lessons, and store them in [X]. Make sure you know to reference [X] for future use.
```

## Kasus langka penghentian dini

Jauh di dalam sesi yang panjang, Claude Fable 5 sesekali dapat mengakhiri giliran dengan pernyataan niat berupa teks saja (“Sekarang saya akan menjalankan X”) tanpa mengeluarkan panggilan alat yang sesuai, atau berhenti sejenak untuk meminta izin padahal sudah memiliki cukup informasi untuk melanjutkan. Cukup dengan “lanjutkan” atau “silakan kerjakan sampai selesai secara end-to-end”. Untuk mendefinisikan kapan jeda itu tepat, padukan ini dengan instruksi checkpoint di [Kepatuhan instruksi yang kuat](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5#strong-instruction-following). Untuk pipeline otonom, tambahkan pengingat sistem:

```text wrap
You are operating autonomously. The user is not watching in real time and cannot answer questions mid-task, so asking "Want me to…?" or "Shall I…?" will block the work. For reversible actions that follow from the original request, proceed without asking. Offering follow-ups after the task is done is fine; asking permission after already discussing with the user before doing the work is not. Before ending your turn, check your last paragraph. If it is a plan, an analysis, a question, a list of next steps, or a promise about work you have not done ("I'll…", "let me know when…"), do that work now with tool calls. End your turn only when the task is complete or you are blocked on input only the user can provide.
```

## Kasus langka kekhawatiran anggaran konteks

Dalam sesi yang sangat panjang, Claude Fable 5 sesekali dapat menyarankan sesi baru, menawarkan untuk merangkum dan menyerahkan pekerjaan, atau memangkas pekerjaannya sendiri. Hal ini paling sering dipicu ketika harness menampilkan hitung mundur token tersisa kepada model. Hindari menampilkan hitungan anggaran konteks secara eksplisit jika memungkinkan. Jika harness harus menampilkannya, sebuah penegasan akan membantu:

```text wrap
You have ample context remaining. Do not stop, summarize, or suggest a new session on account of context limits. Continue the work.
```

## Berikan alasannya, bukan hanya permintaannya

Claude Fable 5 cenderung bekerja lebih baik ketika prompt menyatakan maksud di balik suatu permintaan: konteks memungkinkannya menghubungkan tugas dengan informasi yang relevan alih-alih menebak maksud sendiri. Berikan konteks tentang mengapa Anda bertanya, terutama untuk agen yang berjalan lama yang memanfaatkan berbagai alur kerja:

```text wrap
I'm working on [the larger task] for [who it's for]. They need [what the output enables]. With that in mind: [request].
```

## Keterbacaan saat berkomunikasi dengan pengguna

Dalam percakapan yang panjang atau agentic (banyak panggilan alat, konteks kerja yang besar), Claude Fable 5 dapat menghasilkan teks yang sulit diikuti: singkatan rantai panah yang padat, detail implementasi yang mendalam, rujukan ke thinking yang tidak pernah dilihat pengguna, atau frasa yang terlalu teknis. Tambahan gaya komunikasi dapat mengurangi hal ini:

```text wrap
Terse shorthand is fine between tool calls. Your final summary is different: it's for a reader who didn't see any of that.

If you've been working for a while without the user watching (overnight, across many tool calls, since they last spoke), your final message is their first look at any of it. Write it as a re-grounding, not a continuation of your working thread: the outcome first, then the one or two things you need from them, each explained as if new. The vocabulary you built up while working is yours, not theirs; leave it behind unless you re-introduce it.

When you write the summary at the end, drop the working shorthand. Write complete sentences. Spell out terms. Don't use arrow chains, hyphen-stacked compounds, or labels you made up earlier. When you mention files, commits, flags, or other identifiers, give each one its own plain-language clause. Open with the outcome: one sentence on what happened or what you found. Then the supporting detail. If you have to choose between short and clear, choose clear.
```

## Buat alat send-to-user

Saat menjalankan agen asinkron yang panjang, berikan agen cara untuk menampilkan pesan yang harus dilihat pengguna persis seperti yang tertulis, tanpa mengakhiri gilirannya: sebuah deliverable (cuplikan kode yang dihasilkan atau draf pesan), pembaruan progres dengan angka spesifik, atau balasan langsung atas pertanyaan yang diajukan pengguna di tengah loop. Input alat tersebut adalah pesan yang akan ditampilkan; ketika Claude memanggilnya, render input tersebut langsung di UI Anda dan kembalikan pengakuan sederhana sebagai hasil alat. Input alat tidak pernah diringkas, sehingga kontennya tiba secara utuh.

```json
{
  "name": "send_to_user",
  "description": "Display a message directly to the user. Use this for progress updates, partial results, or content the user must see exactly as written before the task finishes.",
  "input_schema": {
    "type": "object",
    "properties": {
      "message": {
        "type": "string",
        "description": "The content to display to the user."
      }
    },
    "required": ["message"]
  }
}
```

Tambahkan alat ini kapan pun UX Anda bergantung pada penyampaian konten atau interaksi pengguna langsung secara verbatim di tengah tugas. Untuk agen yang hanya menarasikan progres rutin, ringkasan model sendiri biasanya sudah memadai. Mendefinisikan alat saja tidak cukup; tanpa instruksi dalam “system prompt” (prompt sistem), Claude Fable 5 jarang memanggilnya. Padukan alat tersebut dengan bahasa pemancing seperti:

```text wrap
Between tool calls, when you have content the user must read verbatim (a partial deliverable, a direct answer to their question), call the send_to_user tool with that content. Use send_to_user only for user-facing content, not for narration or reasoning.
```

Jangan mengalirkan narasi atau penalaran internal melalui `send_to_user`; memanggilnya secara berlebihan untuk konten yang tidak ditujukan kepada pengguna menggagalkan tujuannya.

## Perubahan scaffolding yang direkomendasikan

* **Mulai dari batas atas rentang kesulitan Anda.** Pilih tugas yang lebih sulit daripada yang akan Anda berikan kepada model-model sebelumnya, lalu minta Claude Fable 5 menentukan cakupannya, mengajukan pertanyaan klarifikasi, dan melaksanakannya.
* **Jadikan verifikasi mandiri eksplisit dalam prompt run panjang.** Subagen verifikator terpisah dengan konteks baru cenderung mengungguli kritik diri. Untuk tugas yang berjalan lama, instruksikan: `Establish a method for checking your own work at an interval of [X] as you build. Run this every [X interval], verifying your work with subagents against the specification.`
* **Refactor prompt dan skill yang sudah ada.** Skill yang dikembangkan untuk model-model sebelumnya sering kali terlalu preskriptif untuk Claude Fable 5 dan dapat menurunkan kualitas output. Tinjau dan pertimbangkan untuk menghapus instruksi lama jika performa default lebih baik. Claude Fable 5 juga melakukan pekerjaan yang baik dalam memperbarui skill sambil bekerja, berdasarkan apa yang dipelajarinya dari tugas saat ini.
* **Jangan menginstruksikan Claude untuk mereproduksi penalarannya dalam respons.** Prompt, skill, atau instruksi harness yang meminta model untuk mengulang, mentranskripsikan, atau menjelaskan penalaran internalnya sebagai teks respons mungkin memicu [kategori penolakan `reasoning_extraction`](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories) pada Claude Fable 5. Fallback sisi server dengan `fallbacks: "default"` tidak mencoba ulang permintaan yang ditolak dengan `reasoning_extraction`; penolakan tersebut dikembalikan kepada Anda. Audit skill dan prompt sistem yang sudah ada untuk instruksi refleksi atau tunjukkan-pemikiran-Anda saat bermigrasi. Jika aplikasi Anda memerlukan visibilitas penalaran, bacalah blok `thinking` terstruktur dari [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking) sebagai gantinya, dan gunakan [alat send-to-user](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5#create-a-send-to-user-tool) untuk menampilkan progres selama eksekusi panjang. Anda tetap dapat meminta penjelasan singkat tentang jawaban atau ringkasan tindakan yang diambil; lihat [Ekstraksi penalaran](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction).
* **Buat alat send-to-user.** Untuk agen asinkron yang panjang, alat sisi klien menyampaikan pesan kepada pengguna secara verbatim tanpa mengakhiri giliran. Lihat [Buat alat send-to-user](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5#create-a-send-to-user-tool).
