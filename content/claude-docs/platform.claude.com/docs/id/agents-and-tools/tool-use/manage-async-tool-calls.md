---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-async-tool-calls
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: 7312d4545e868cc2c5c9c7de0c6a3cab58c2c3447dfb9ee09d2adcbe142b6b50
---

---
title: Mengelola panggilan alat asinkron
url: https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-async-tool-calls
description: Kirim pembaruan progres, tampilkan teks Claude kepada pengguna, dan akhiri panggilan alat asinkron lebih awal.
---

Sebuah build telah berjalan selama 10 menit. Pengguna bertanya sejauh mana progresnya, lalu membatalkannya.

Halaman ini membahas tugas-tugas yang muncul selagi panggilan [alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools) berjalan. Untuk istilah yang digunakannya, lihat [Istilah](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools#terms) di Alat asinkron.

## Sebelum Anda mulai

Anda memerlukan loop alat yang menjadikan panggilan alat asinkron, seperti yang dijelaskan di [Menjadikan panggilan alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async).

## Kirim pembaruan progres

[Hasil susulan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#send-a-late-result) dapat berupa hasil running, yang memungkinkan Anda mengirim output selagi pekerjaan berlanjut:

```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_01",
  "content": "Job 12: 120 of 228 tests done so far. FAILED test_login",
  "status": "running"
}
```

Dalam `content`, sebutkan bahwa pekerjaan masih berjalan. Selain ID job, kirim hanya output yang belum Anda kirim. Setiap pembaruan memerlukan satu request dan respons dari Claude, jadi kumpulkan apa yang tiba di antara request dan kirim sebagai satu blok.

Jika hasil running sudah membawa output terakhir, akhiri panggilan dengan hasil final yang memiliki `content` singkat, seperti `Job 12 has finished.` API menerima hasil `completed` tanpa `content`, tetapi Claude mungkin memanggil `wait` untuk menunggu output lebih lanjut.

## Tampilkan teks Claude kepada pengguna

Teks Claude tidak selalu sampai kepada Anda sebagai blok `text`. Pada beberapa model, teks yang ditulis Claude sebelum panggilan alat (termasuk `wait`) dapat kembali sebagai blok `thinking`. Pada `thinking.display` default di model-model tersebut, blok tersebut kosong. Untuk model dan pengaturannya, lihat [Pembaruan progres di antara panggilan alat](https://platform.claude.com/docs/id/build-with-claude/thinking#progress-updates) di halaman Thinking. Di sana, pembaruan progres adalah catatan Claude sendiri, bukan hasil yang Anda kirim.

Claude dapat melaporkan satu panggilan lalu menggunakan `wait` untuk panggilan lain, sehingga laporan tersebut merupakan teks sebelum panggilan alat. Jika aplikasi Anda harus menampilkan laporan semacam itu, berikan Claude alat yang mengirim pesan kepada pengguna:

* Dalam prompt sistem, instruksikan Claude untuk menggunakannya untuk laporan semacam itu dan bukan untuk membalas pesan pengguna.
* Seperti [alat wait](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#declare-the-wait-tool), deklarasikan alat ini di `tools` pada request pertama.

Untuk contoh alat, lihat [Buat alat send-to-user](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5#create-a-send-to-user-tool) di Prompting Claude Fable 5. Contoh alat di sana tidak khusus untuk model tersebut. Untuk Claude Opus 5.5 dan Claude Sonnet 5.5, lihat Pembaruan progres untuk pengguna di [Prompting Claude Opus 5.5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-5#user-facing-progress-updates) atau [Prompting Claude Sonnet 5.5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5#user-facing-progress-updates).

Alat ini dan teks yang direkomendasikan di [Jawab panggilan wait](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#answer-a-wait-call) membuat aplikasi Anda lebih mungkin mendapatkan balasan atau laporan Claude. Claude tetap dapat menulis teks lalu memanggil `wait`. Teks yang direkomendasikan kurang membantu pada Claude Fable 5 dibandingkan pada model lain.

## Akhiri panggilan lebih awal

Aplikasi Anda dapat menghentikan pekerjaan pada suatu percakapan selagi panggilan berjalan. Misalnya, aplikasi mungkin berhenti ketika pengguna membatalkan atau proses dimatikan. API tidak pernah mengharuskan suatu panggilan berakhir. Namun, jika Anda mengirim percakapan lagi di kemudian hari, hasil terbaru panggilan tersebut masih menyatakan `running`, dan Claude mungkin menunggu hasil yang tidak pernah tiba.

Kecuali Anda masih dapat mengirim hasil sebenarnya dari panggilan tersebut, akhiri panggilannya:

1. Tulis hasil `failed`. Awali `content`-nya dengan hal yang mengidentifikasi pekerjaan, seperti ID job. Kemudian, tambahkan output apa pun yang belum Anda kirim. Akhiri dengan `This tool call was stopped before it finished. Its outcome is unknown.`
2. Tambahkan hasil tersebut ke `messages`. Jika tidak ada respons dari Claude setelah hasil terakhir panggilan di `messages`, [ganti hasil terakhir](https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-async-tool-calls#after-a-response-that-you-leave-out) alih-alih menambahkan hasil kedua. Jika hasil tersebut adalah pembaruan progres, pertahankan output-nya dalam hasil baru, atau output tersebut akan hilang.
3. Jika respons terakhir di `messages` memiliki blok `tool_use` tanpa hasil, seperti panggilan wait yang ditahan, jawab dalam pesan yang sama. Seperti yang direkomendasikan di [Jawab panggilan wait](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#answer-a-wait-call), jawab panggilan wait dengan `A result arrived.`

Hasil `failed` hanya memberi tahu Claude bahwa panggilan telah berakhir. Hasil ini tidak menghentikan pekerjaan itu sendiri, jadi hentikan pekerjaan tersebut dalam kode Anda sendiri.

Jika Anda telah menghentikan pekerjaan pada percakapan, Anda tidak perlu mengirim request untuk hal ini. Hasil tersebut berlaku saat berikutnya Anda mengirim percakapan. Untuk mengakhiri satu panggilan selagi percakapan berlanjut, kirim hasilnya di request berikutnya. Jika respons terakhir memiliki panggilan server tool atau panggilan MCP connector tanpa hasil, ikuti [Dengan alat server dalam permintaan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#with-server-tools-in-the-request).

## Kasus khusus

### Setelah respons yang Anda hilangkan

Anda mungkin tidak memasukkan suatu respons ke `messages`. Misalnya, [responsnya kosong](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#if-the-response-is-empty), atau `max_tokens` memotongnya di tengah panggilan alat. Pesan `user` yang terakhir Anda kirim kemudian masih menjadi akhir dari `messages`, sehingga hasil baru masuk ke pesan yang sama itu. Sebuah pesan hanya dapat berisi satu hasil untuk setiap panggilan. Jadi, apa yang Anda lakukan dengan hasil baru suatu panggilan bergantung pada apa yang dimuat pesan tersebut untuk panggilan itu:

| Pesan berisi | Hasil baru berupa | Yang harus dilakukan |
| ----- | ----- | ----- |
| Tidak ada untuk panggilan tersebut | Running atau final | Tambahkan hasil baru ke pesan. |
| Hasil running pertama panggilan | Final | Ganti blok tersebut dengan hasil baru saja. Pertahankan hal yang mengidentifikasi pekerjaan, seperti ID job, dalam hasil baru. |
| Hasil running pertama panggilan | Running | Biarkan blok apa adanya dan jangan kirim output baru dulu. |
| Pembaruan progres | Running atau final | Ganti blok tersebut dengan blok yang berisi output keduanya dan `status` dari hasil baru. Jika tidak, output pembaruan tersebut akan hilang. |

Kedua jenis blok berbeda karena alasan berikut:

* **Hasil running pertama:** Output tidak seharusnya berada dalam [hasil running pertama](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#answer-a-call-with-a-running-result). Untuk hasil final, API menerima satu blok dengan teks keduanya. Namun, dalam blok ini, teks yang menyatakan bahwa pekerjaan masih berjalan dapat membuat Claude memanggil `wait` dan tidak melaporkan hasilnya.
* **Pembaruan progres:** Kata-kata seperti “sejauh ini” dapat tetap berada di blok karena API memberi tahu Claude `status` dari hasil susulan.

Jika pesan berisi hasil running pertama panggilan dan hasil baru juga berupa running, terus menunggu dan kirim output baru dalam hasil final panggilan. Untuk mengirimnya lebih cepat, kirim request lagi dan kirim output tersebut sebagai hasil susulan setelah respons Claude.

Biarkan blok lain dalam pesan apa adanya. Bahkan di samping hasil baru, jawaban panggilan wait tetap dipertahankan juga: jawaban tersebut menyatakan bagaimana penantian itu berakhir.

Misalnya, Claude menjawab hasil running pertama job 12 dengan respons kosong, lalu job tersebut selesai. Pesan terakhir menjadi:

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01",
      "content": "Job 12: 227 passed, 1 failed: test_login"
    }
  ]
}
```

Pada [thread pesan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#async-tools-on-a-message-thread), request berikutnya tidak dapat mengubah pesan sebelumnya. Sunting salinan Anda sendiri dan [putar ulang percakapan](https://platform.claude.com/docs/id/build-with-claude/message-threads#recover) di thread baru.
