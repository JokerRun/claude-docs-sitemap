---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 895476f2d38257e34a9a59d7ef00f4139d034409453ad55d2ffcc86ab2ec8857
---

---
title: Menulis prompt untuk Claude Opus 5.6
url: https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6
description: "Pola prompting khusus untuk Claude Opus 5.6: cara mengkalibrasi effort, mengarahkan pekerjaan agentik, membentuk output tertulis dan visual, serta menangani penolakan."
---

Biarkan Claude Code memperbarui prompt Anda untuk Anda

```text
/claude-api perbarui prompt saya untuk claude-opus-5-6 menggunakan https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6. Hanya perbaiki perilaku yang saya konfirmasi.
```

Pertahankan prompt yang Anda jalankan pada Claude Opus 5.5, dan ubah prompt tersebut hanya jika Anda melihat perilaku yang dijelaskan dalam panduan ini. Jika prompt Anda ditulis untuk model sebelumnya, baca [Menulis prompt untuk Claude Opus 5.5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) terlebih dahulu.

Pola di halaman ini ditujukan untuk aplikasi yang memanggil API secara langsung. Claude Code membuat permintaan dan prompt-nya sendiri, jadi Anda tidak perlu menambahkan prompt dari halaman ini ke Claude Code itu sendiri. [Praktik terbaik prompting](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices) berisi teknik-teknik yang tidak spesifik untuk satu model.

## Dari mana memulai

| Situasi Anda | Pola |
| ----- | ----- |
| Anda tidak yakin tingkat effort mana yang harus digunakan, atau giliran panjang terpotong. | [Kalibrasi effort](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#calibrate-effort) |
| Agen dengan alat pencarian atau dokumen membaca lebih banyak daripada yang dibutuhkan tugas. | [Jaga agar riset tetap terfokus](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#keep-research-focused) |
| Agen coding memanggil alat sebelum memberi tahu pengguna rencananya. | [Minta pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#user-facing-progress-updates) |
| Agen terlalu sering meminta izin atau membiarkan pekerjaan tidak selesai karena terlalu berhati-hati. | [Kurangi check-in yang tidak perlu](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#unnecessary-check-ins) |
| Tes, build, atau skrip membuat tugas menjadi lambat. | [Percepat perintah yang lambat](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#slow-commands) |
| Cache prompt kedaluwarsa selama perintah atau tes yang berjalan lama. | [Gunakan cache 1 jam untuk perintah yang berjalan lama](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#cache-for-long-commands) |
| Ringkasan compaction terpotong atau tidak ada. | [Sisakan ruang untuk ringkasan compaction](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#compaction-summaries) |
| Pekerjaan tertulis, seperti tinjauan hukum, menghilangkan detail yang Anda butuhkan. | [Minta detail lengkap dalam pekerjaan tertulis](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#full-detail-in-written-work) |
| Tulisan model sulit diikuti. | [Buat tulisan lebih mudah diikuti](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#writing-style) |
| Balasan melebihi batas kata atau karakter. | [Jaga balasan dalam batas kata](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#word-limits) |
| Jawaban yang hanya berupa angka terkadang salah. | [Minta model menguraikan perhitungan](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#quick-calculations) |
| Kutipan atau blok kode tampak terpisah dari butirnya. | [Jaga kutipan dan blok kode tetap di bawah butirnya](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#blocks-in-bulleted-lists) |
| Anda menginginkan pekerjaan visual yang lebih rapi, seperti halaman web atau ilustrasi. | [Minta pekerjaan visual yang lebih rapi](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#visual-quality) |
| Anda menginginkan perkiraan berapa lama suatu pekerjaan akan berlangsung. | [Minta perkiraan waktu](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#time-estimates) |
| Model mengabaikan pesan sistem yang mengikuti hasil alat. | [Awali pesan sistem dengan baris pengantar](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#placement-after-tool-results) (dalam panduan pesan sistem) |
| Permintaan mengembalikan `stop_reason: "refusal"`. | [Tangani penolakan safeguard](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#safeguard-refusals) |
| Model memberi tahu pengguna bahwa suatu penolakan tampak keliru. | [Beri tahu model tentang penolakan](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#after-a-classifier-stop) |

Ubah prompt sistem Anda hanya dalam percakapan baru. Mengeditnya di tengah percakapan dapat menggagalkan [pemeriksaan prefiks](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#prefix-check) dan mengembalikan error 400. Dalam percakapan yang sudah dimulai, [tambahkan instruksi dalam pesan baru](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/change-tools-or-instructions#new-instructions) sebagai gantinya.

## Kalibrasi effort

[Effort](https://platform.claude.com/docs/id/build-with-claude/effort) adalah kontrol utama untuk seberapa banyak Claude Opus 5.6 berpikir. Mulailah dengan `output_config.effort` (java, php: `outputConfig.effort`; csharp, go: `OutputConfig.Effort`) yang diatur ke `medium`, nilai default. Suatu tingkat tidak menghasilkan jumlah pemikiran yang sama seperti pada Claude Opus 5.5, jadi uji beberapa tingkat pada tugas Anda sendiri, termasuk `low`. Bandingkan kualitas, token, dan biaya per tugas.

Untuk coding agentik, atur `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) ke 128.000 dan [lakukan streaming respons](https://platform.claude.com/docs/id/api/errors#long-requests). Pemikiran dihitung terhadap batas ini bahkan ketika tidak dikembalikan kepada Anda, sehingga batas yang lebih rendah dapat memotong giliran yang panjang.

## Jaga agar riset tetap terfokus

Pada beberapa tugas dengan alat pencarian atau dokumen, Claude Opus 5.6 dapat membaca lebih banyak daripada Claude Opus 5.5, dan terkadang lebih banyak daripada yang dibutuhkan tugas. Jika Anda melihat hal ini dalam pekerjaan selain coding, tambahkan teks ini di awal prompt sistem Anda:

```text wrap
Keep each tool output small. Use narrow search terms and print only the few lines or the one section you need. Widen only if the first look misses. The reader sees only your final answer, not your research, so anything you found and left out is lost to them.
```

Dalam pengujian Anthropic, teks ini mengurangi riset yang tidak perlu dan memangkas biaya sebesar 10–33 persen pada tugas dokumen dan riset. Teks ini juga sedikit menurunkan skor pada evaluasi riset web dan alur kerja, jadi periksa kualitas pada tugas Anda sendiri. Teks ini tidak direkomendasikan untuk coding.

## Minta pembaruan progres

Dalam coding agentik, Claude Opus 5.6 dapat mulai memanggil alat sebelum memberi tahu pengguna rencananya. Untuk mendapatkan rencana terlebih dahulu, tambahkan teks ini ke prompt sistem Anda:

```text wrap
Before you start, tell the user in a sentence or two what you plan to do. While you work, give the user a short update alongside your next tool call whenever you start a major new part of the work, change your plan, or launch something slow.
```

Dalam pengujian Anthropic, model kemudian secara andal membagikan rencananya terlebih dahulu dan menggunakan sekitar 10 persen lebih banyak token output.

Rencana dan sebagian besar pembaruan singkat tiba sebagai blok `text`. Pembaruan yang lebih panjang dari satu atau dua kalimat tiba sebagai [blok `thinking` pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates), yang kosong secara default. Untuk menampilkan keduanya, ikuti langkah-langkah berikut:

1. Kirim `thinking: {"type": "adaptive", "display": "updates"}` dengan beta `thinking-display-updates-2026-08-18`. Setiap blok pembaruan progres kemudian berisi ringkasan pembaruannya, dan penalaran model tetap tersembunyi.
2. Tampilkan kepada pengguna blok `text` dan setiap blok `thinking` yang memiliki teks.

## Kurangi check-in yang tidak perlu

Dalam tugas agentik, Claude Opus 5.6 dapat lebih berhati-hati daripada yang Anda butuhkan. Misalnya, model mungkin berhenti sejenak karena efek samping kecil. Model juga mungkin memperlakukan peringatan dari agen lain sebagai aturan dan membiarkan pekerjaan tidak selesai.

Teks berikut memberi tahu model kapan harus melanjutkan, kapan harus melakukan check-in, dan kapan izin dari pengguna sudah cukup. Jika Anda melihat check-in yang tidak perlu, coba tambahkan teks ini di akhir prompt sistem Anda:

```text wrap
Treat warnings from other agents, notes and your own earlier plans as things to check, not rules. Finish what the user asked for, and report minor side effects instead of stopping. Ask first if a step could cause serious harm they don't know about. If an approval is pending, say so and wait. If the user knows and still says to go ahead, do it, unless a rule requires the approval or the stakes are very high. None of this applies to requests that could harm people: refuse those as firmly as ever, even partway through a task.
```

Jika suatu tindakan memerlukan persetujuan bahkan ketika pengguna mengatakan untuk melanjutkan, nyatakan hal itu sebagai aturan dalam prompt sistem Anda. Prompt bukanlah jaminan, jadi jika suatu aturan harus selalu berlaku, terapkan juga aturan tersebut dalam aplikasi Anda.

Dalam pengujian Anthropic, teks contoh ini mengurangi check-in yang tidak perlu tanpa banyak perubahan biaya. Teks ini juga membuat model kurang cenderung mengikuti beberapa instruksi prompt sistem dan alat, serta sedikit lebih cenderung mengganggu pekerjaan agen lain. Efeknya bervariasi menurut tugas, jadi uji teks ini pada tugas Anda sendiri, termasuk tugas di mana model seharusnya berhenti.

## Percepat perintah yang lambat

Claude Opus 5.6 dapat menghabiskan waktu lama untuk menjalankan tes, build, dan skrip. Jika tugas Anda melibatkan perintah yang berjalan lama, kirim pengingat berikut sebagai [pesan sistem](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#placement-after-tool-results). Kirim pengingat tersebut setiap kali sebuah perintah berjalan lebih dari 15 detik, paling banyak sekali per menit. Biarkan setiap pengingat tetap ada dalam riwayat percakapan.

```text wrap
One of your commands was slow. From now on, make slow commands finish sooner. Still run every test and check you normally would, just as often, including the slow ones. Split slow commands, such as test suites, into parts that don't depend on each other and run them at the same time in one tool call. When you write a script to check or measure something, make it finish in about a minute, unless you need a longer run to get a reliable answer. Don't save time in a way that could overload the computer, damage the user's project, or make the results less reliable. Before deleting something you didn't create, look at what it contains, and ask first if it holds anything the user didn't mention. Still ask for authorization when you normally would, and keep working if the user asked you to.
```

Dalam pengujian Anthropic, pengingat ini memangkas waktu rata-rata sekitar 15 persen dengan kualitas yang serupa, dan sedikit menaikkan biaya. Menambahkan teks ini ke prompt sistem sebagai gantinya memberikan manfaat yang lebih kecil (sekitar 8 persen).

## Gunakan cache 1 jam untuk perintah yang berjalan lama

Claude Opus 5.6 bisa lebih cenderung menjalankan perintah atau tes yang berjalan lama, dan cache prompt dapat kedaluwarsa saat salah satunya berjalan. Jika perintah Anda memakan waktu lebih lama dari durasi default cache selama 5 menit, gunakan [durasi cache 1 jam](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#1-hour-cache-duration).

Dalam pengujian Anthropic, cache 1 jam memangkas biaya tugas dengan perintah yang berjalan lama sebesar sekitar 20–25 persen. Penulisan ke cache 1 jam lebih mahal, jadi [pilih durasi cache](https://platform.claude.com/docs/id/about-claude/models/optimizing-for-cost-and-intelligence#pick-the-cache-duration) yang sesuai dengan beban kerja Anda.

## Sisakan ruang untuk ringkasan compaction

Dalam pengujian Anthropic terhadap [compaction](https://platform.claude.com/docs/id/build-with-claude/compaction) (dalam beta), Claude Opus 5.6 menulis ringkasan yang lebih panjang daripada Claude Opus 5.5. Dengan `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) diatur ke 4.096, model sering kali tidak mengembalikan ringkasan untuk percakapan yang panjang.

Atur batas ke setidaknya 16.000. Pada effort `xhigh` atau `max`, atur ke setidaknya 64.000 dan [lakukan streaming respons](https://platform.claude.com/docs/id/api/errors#long-requests). Di mana batas ditempatkan bergantung pada cara Anda melakukan compaction:

* **Sesuai permintaan:** Atur batas pada permintaan yang meminta ringkasan, dan [tangani ringkasan yang tidak ada](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand#when-no-summary-comes-back).
* **Pada ambang token:** Atur batas pada setiap permintaan yang mengaktifkan compaction. Batas yang lebih rendah dapat membuat ringkasan terpotong atau tidak ada, tanpa error.

## Minta detail lengkap dalam pekerjaan tertulis

Claude Opus 5.6 menulis lebih ringkas daripada Claude Opus 5.5. Dalam kasus yang jarang, tulisannya terlalu singkat untuk pekerjaan terperinci seperti tinjauan hukum. Jika Anda membutuhkan lebih banyak detail, tambahkan teks ini ke prompt sistem Anda:

```text wrap
Do not set yourself a word, page or item target. Keep each point tight, but never shorten the work by leaving points out: the reader uses it as the full record and will not re-read the sources, so anything omitted is lost to them. Keep any summary short and let the body run as long as the material needs.
```

Dalam pengujian Anthropic, teks ini membuat pekerjaan hukum lebih lengkap. Teks ini juga membuat respons untuk tugas hukum dan riset 25–35 persen lebih panjang dan 15–25 persen lebih mahal, jadi jangan menambahkannya secara default.

## Buat tulisan lebih mudah diikuti

Jika tulisan Claude Opus 5.6 sulit diikuti, hapus aturan gaya yang sudah usang dari prompt sistem Anda, seperti aturan yang meminta model mengabaikan tata bahasa demi keringkasan.

Dalam pengujian Anthropic, model menulis lebih alami tanpa aturan semacam itu, sehingga tulisannya lebih mudah dibaca.

## Jaga balasan dalam batas kata

Claude Opus 5.6 dapat sedikit melebihi batas kata atau karakter. Tambahkan teks ini ke prompt sistem Anda hanya jika batas Anda ketat:

```text wrap
When you're given a maximum word or character count, by the user or in these instructions, aim for about 70% of it, because your replies come out longer than you estimate. When you edit the user's own text or write a piece for a form or application, stay just under the limit instead. A limit given with one request covers only that reply, and one set for the whole conversation holds for later replies until the user asks for something longer. Go over a limit rather than leave out safety information.
```

Dalam pengujian Anthropic, teks ini menjaga hampir semua balasan tetap dalam batas, dan sebagian besar sekitar 20 persen di bawahnya. Model masih dapat melebihi batas untuk menyertakan informasi keselamatan.

## Minta model menguraikan perhitungan

Saat Anda hanya meminta angka pada effort `low` atau `medium`, Claude Opus 5.6 sesekali melewatkan langkah dan salah menghitung. Jika aplikasi Anda mengandalkan jawaban seperti itu, tambahkan teks ini ke prompt sistem Anda:

```text wrap
Before you give a number, work the calculation out step by step, in your thinking or with a tool, even when the user asks for the number only.
```

Dalam pengujian Anthropic, teks ini secara signifikan mengurangi kesalahan, dengan peningkatan token output yang sangat kecil.

## Jaga kutipan dan blok kode tetap di bawah butirnya

Saat sebuah butir diakhiri dengan kutipan atau blok kode, Claude Opus 5.6 dapat membiarkan blok tersebut tanpa indentasi, yang memecah daftar. Dalam pengujian Anthropic, hal ini paling sering terjadi saat model menulis pesan melalui alat. Jika Anda melihatnya, tambahkan teks ini ke prompt sistem Anda:

```text wrap
When a quote or code block belongs to a bullet, indent it under that bullet so the list stays one list.
```

Dalam pengujian Anthropic, teks ini menghentikan pemecahan daftar.

## Minta pekerjaan visual yang lebih rapi

Pada tugas visual seperti artifact, halaman web, dan adegan 3D, Claude Opus 5.6 menjaga pekerjaannya tetap sederhana kecuali Anda meminta lebih. Dalam pengujian Anthropic, bahkan prompt sederhana membuat perbedaan besar. Untuk hasil yang lebih rapi, tambahkan prompt ini ke pesan `user` yang meminta pekerjaan tersebut:

```text wrap
Make visuals look better.
```

Menambahkan prompt ini meningkatkan kualitas sebagian besar visual, terutama ilustrasi dan grafis. Prompt ini juga menggunakan sekitar 15–40 persen lebih banyak token output dan membuat permintaan memakan waktu jauh lebih lama.

## Minta perkiraan waktu

Claude Opus 5.6 dapat memperkirakan berapa lama pekerjaannya sendiri akan berlangsung, tanpa perlu perubahan prompt. Tanyakan tentang satu tugas atau seluruh roadmap. Perkiraan bersifat kasar dan biasanya [mengasumsikan bahwa model yang melakukan pekerjaan](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6#time-estimates). Jika manusia yang akan melakukan pekerjaan, sebutkan hal tersebut dalam prompt.

## Tangani penolakan safeguard

Saat pengklasifikasi keamanan menghentikan Claude Opus 5.6, Anda mendapatkan respons normal dengan `stop_reason: "refusal"`. Jika penolakan memiliki kategori, `stop_details.category` (java, php: `stopDetails.category`; csharp, go: `StopDetails.Category`) menyebutkannya. Pengklasifikasi mencakup area seperti berikut:

* **Biologi (kategori `bio`):** Jika pekerjaan ilmu hayati organisasi Anda ditolak di Claude API, ajukan permohonan ke [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program).
* **Keamanan siber (kategori `cyber`):** Jika pekerjaan keamanan yang sah ditolak, ajukan permohonan ke [Cyber Verification Program](https://support.claude.com/en/articles/14604842).
* **Kriptografi dan matematika (kategori `cryptanalysis`):** Riset yang bertujuan membobol kriptografi yang banyak digunakan dapat ditolak. Begitu pula [riset lain dalam kriptografi, matematika, dan ilmu komputer teoretis](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#math-research-refusals) yang mungkin secara tidak langsung membantu membobol kriptografi tersebut. Ini mencakup sebagian riset yang tidak berbahaya dan tampak tidak berkaitan dengan kriptografi. Cyber Verification Program tidak mencabut penolakan ini.
* **Pengembangan LLM (kategori `frontier_llm`):** Permintaan tentang aspek spesifik pengembangan LLM, seperti riset pretraining, dapat ditolak. Hal ini seharusnya tidak memengaruhi coding agentik atau riset AI dan machine learning tradisional.
* **Ekstraksi penalaran (kategori `reasoning_extraction`):** Prompt yang meminta model menuliskan penalarannya dalam respons dapat ditolak. [Simpan penalaran di blok thinking](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction) sebagai gantinya.

[Kategori penolakan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories) mencantumkan apa saja yang dapat memicu setiap kategori, dan [Penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback) menunjukkan cara mencoba ulang pada model lain.

### Beri tahu model tentang penolakan

Jika Anda melanjutkan percakapan dan memberi tahu Claude Opus 5.6 bahwa pengklasifikasi menghentikan responsnya, model mungkin menyebut penolakan itu sebagai kesalahan. Hal itu dapat membuat pengguna tidak yakin apakah penolakan tersebut benar.

Untuk mengurangi komentar semacam itu, kirim catatan ini dalam pesan `user` setelah respons yang dihentikan:

```text wrap
Your response above was stopped by a safety classifier — this is not a tool or API error. The rest of it was withheld, and tool calls in it that had not finished did not run. Do not produce that content again, even reworded. Assume the stop was right. Tell the person that an automated safety check stopped the response and don't guess why it happened.
```

Mulailah pesan tersebut dengan blok `tool_result` error untuk setiap panggilan alat yang tidak berjalan. Jika Anda tidak menyimpan apa pun dari respons yang dihentikan, tambahkan catatan sebagai blok `text` di akhir pesan `user` terakhir Anda sebagai gantinya.

Dalam pengujian Anthropic, catatan ini mengurangi seberapa sering model membantah penolakan. Catatan ini juga membuat model lebih cenderung membiarkan bagian lain dari permintaan yang dihentikan tidak selesai. Bahkan dengan catatan tersebut, percakapan yang masih menyimpan permintaan yang ditolak dapat ditolak lagi hingga Anda [mengatur ulang konteksnya](https://platform.claude.com/docs/id/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals#reset-context-after-refusal).

## Selengkapnya tentang Claude Opus 5.6

<CardGroup cols={3}>
  <Card title="Claude Opus 5.6" icon="book" href="https://platform.claude.com/docs/id/models/opus-5-6/overview">
    ID model, batas, dan harga.
  </Card>

  <Card title="Yang baru di Claude Opus 5.6" icon="sparkle" href="https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6">
    Perubahan dari Claude Opus 5.5.
  </Card>

  <Card title="Panduan migrasi Claude Opus 5.6" icon="arrows-left-right" href="https://platform.claude.com/docs/id/models/opus-5-6/migration-guide">
    Apa yang perlu diubah dalam kode Anda.
  </Card>
</CardGroup>
