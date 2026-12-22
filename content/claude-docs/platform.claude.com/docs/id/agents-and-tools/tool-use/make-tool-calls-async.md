---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 24747c8409f2e490ecd5f0fc97148bdabe1b9522927a74c74a385bcac6d5a81b
---

---
title: Menjadikan panggilan alat asinkron
url: https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async
description: Deklarasikan alat wait, jawab panggilan alat yang lambat dengan hasil running, dan kirim hasil alat tersebut saat sudah siap.
---

Salah satu alat Anda memakan waktu 5 menit, dan agen Anda diam setiap kali Claude memanggilnya. Dengan [alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools), aplikasi Anda langsung menjawab panggilan alat yang lambat dan mengirim hasil alat tersebut saat sudah siap. Gunakan alat asinkron untuk alat kustom yang memakan waktu beberapa menit. Halaman ini memberikan perubahan yang diperlukan setiap loop alat. Untuk mengirim pembaruan progres atau mengakhiri panggilan lebih awal, lihat [Mengelola panggilan alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-async-tool-calls).

[Cara kerja alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools#how-async-tools-work) menunjukkan bagaimana suatu panggilan berjalan dan apa yang dilakukan aplikasi Anda sementara itu. Halaman tersebut juga mendefinisikan [istilah yang digunakan halaman ini](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools#terms). Beberapa fitur memiliki batasan dengan alat asinkron atau tidak tersedia: lihat [Alat asinkron dengan fitur lain](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features).

## Sebelum Anda mulai

Anda memerlukan model yang [mendukung alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools#availability-feature-support) dan loop alat milik Anda sendiri. Untuk mengirim request dengan SDK atau CLI, gunakan [versi terbaru](https://platform.claude.com/docs/id/cli-sdks-libraries/overview#latest-versions).

## Deklarasikan alat wait

Alat wait memberi Claude cara untuk menunggu suatu hasil. Tanpanya, Claude hanya bisa memeriksa pekerjaan berulang kali atau mengakhiri gilirannya tanpa ada yang disampaikan.

Tambahkan alat wait ke `tools` pada request pertama percakapan dan pertahankan di setiap request berikutnya yang mengirim `tools`:

```json
{ "type": "wait_20261101", "name": "wait", "max_wait_seconds": 600 }
```

API memberi tahu Claude nilai `max_wait_seconds` dan tidak memberlakukannya, sehingga aplikasi Anda yang menerapkan batas tersebut. [Field alat wait](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#the-wait-tools-fields) menjelaskan setiap field.

Request yang `messages`-nya berisi hasil running atau hasil susulan harus memiliki entri untuk alat wait. Hal ini berlaku bahkan setelah setiap panggilan berakhir. Menambahkan entri belakangan akan mengubah `tools`, yang memengaruhi [caching prompt](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#prompt-caching) dan [preserved thinking](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#preserved-thinking).

Dengan alat wait di `tools`, Claude dapat memanggil `wait` dalam respons apa pun bahkan ketika tidak ada panggilan yang sedang berjalan. Aplikasi Anda harus [menjawab panggilan wait](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#answer-a-wait-call). Alat wait dihitung sebagai salah satu alat request. Jadi, jika [penggunaan alat secara paksa](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools#forcing-tool-use) diizinkan, `tool_choice` bernilai `any` dapat memilihnya, dan yang bernilai `tool` dapat menyebut namanya.

Alat kustom bernama `wait` tidak dihitung sebagai alat wait, dan `tools` tidak boleh memiliki keduanya. Berikan nama lain untuk alat semacam itu.

## Jawab panggilan dengan hasil running

Selama suatu panggilan berjalan, Claude dapat memanggil alat berisiko, seperti deploy atau pembayaran, sebelum persetujuan atau pemeriksaan lolos. [Tegakkan persetujuan atau pemeriksaan semacam itu dalam kode Anda sendiri](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-async-tool-output-safely#enforce-risky-steps-in-your-own-code).

Untuk menjadikan panggilan asinkron, kirim hasil running sebagai hasil pertamanya:

```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_01",
  "content": "Started job 12. The tests are still running.",
  "status": "running"
}
```

Seperti biasa, jawab panggilan lain dalam respons tersebut di pesan yang sama. Hanya panggilan ke alat kustom yang dapat menjadi asinkron: lihat [Panggilan mana yang dapat menjadi asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#which-calls-can-be-async). Untuk nilai `status` lainnya, lihat [Nilai-nilai `status`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#the-values-of-status).

Dalam `content` hasil running, sebutkan bahwa pekerjaan masih berjalan. Sertakan hal yang mengidentifikasi pekerjaan tersebut, seperti ID job. Claude memerlukan ID tersebut jika alat Anda yang lain menerimanya. Misalnya, suatu alat mungkin menggunakannya untuk membatalkan pekerjaan. Dengan beberapa panggilan berjalan sekaligus, ulangi ID tersebut di setiap hasil susulan. Hal itu dapat membantu Claude mengetahui output mana milik panggilan mana.

Buat hasil running pertama suatu panggilan tetap singkat karena konten yang terbaca seperti hasil akhir dapat membuat Claude menganggap panggilan sudah selesai. Kirim output pekerjaan dalam [hasil susulan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#send-a-late-result). Jangan sertakan [teks dari sumber di luar kendali Anda](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-async-tool-output-safely#treat-tool-output-as-untrusted) dalam hasil pertama tersebut.

Tidak ada yang menandai suatu alat sebagai asinkron dalam definisinya, jadi Anda memilih untuk setiap panggilan apakah akan menjawabnya dengan cara ini. Misalnya:

* Jawab setiap panggilan dari alat yang lambat dengan hasil running.
* Jawab dengan hasil running hanya jika alat belum selesai setelah beberapa detik.
* Biarkan Claude memilih melalui input alat milik Anda sendiri, seperti `run_in_background`.

## Jawab panggilan wait

Claude memanggil alat wait seperti alat lain yang dijalankan aplikasi Anda. Respons memiliki `stop_reason` bernilai `tool_use` dan sebuah blok `tool_use`:

```json
{ "type": "tool_use", "id": "toolu_02", "name": "wait", "input": { "timeout_seconds": 120 } }
```

`timeout_seconds` bersifat opsional. Claude mengaturnya untuk membatasi penantian yang satu ini, dan API tidak bertindak berdasarkan nilai tersebut.

Anda dapat menahan panggilan wait, artinya membiarkannya tidak dijawab selama beberapa waktu. Pertama, putuskan apakah akan menahannya:

* Jika tidak ada panggilan yang berjalan, jangan menahannya: tidak ada hasil yang bisa tiba.
* Jika respons juga memanggil alat lain, jangan menahannya. Satu pesan menjawab setiap panggilan dalam suatu respons, sehingga menahannya akan menunda hasil pertama alat tersebut. Hal ini termasuk panggilan server tool atau panggilan MCP connector tanpa hasil: lihat [Dengan alat server dalam permintaan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#with-server-tools-in-the-request).
* Jika tidak, tahan hingga panggilan yang berjalan memiliki hasil untuk dikirim, pengguna mengirim pesan, atau batas waktu terlewati, mana pun yang lebih dulu.

Batas waktunya adalah nilai yang lebih kecil antara `timeout_seconds` dan `max_wait_seconds`. Jika keduanya tidak diatur, tidak ada batas, jadi pertimbangkan untuk menetapkan batas Anda sendiri. Batas ini mencakup satu penantian, dan Claude dapat memanggil `wait` lagi. Untuk menyerah pada panggilan yang tidak pernah selesai, [akhiri panggilan tersebut](https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-async-tool-calls#end-a-call-early). Penantian yang melebihi masa berlaku cache akan kehilangan cache: lihat [apa yang memengaruhi cache](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#prompt-caching).

Kemudian, jawab panggilan wait dengan blok `tool_result` biasa di pesan `user` berikutnya dan letakkan hasil susulan di pesan yang sama. Jawabannya tidak boleh berupa hasil running.

Anthropic merekomendasikan kata-kata berikut untuk jawaban tersebut, yang memberi tahu Claude bagaimana penantian berakhir. API tidak memeriksanya.

| Pesan yang berisi jawaban | `content` |
| ----- | ----- |
| Memiliki hasil susulan, running atau final | `A result arrived.` |
| Tidak memilikinya, dan menyisakan panggilan yang berjalan | `No news. The wait ended after {seconds} seconds.` |
| Tidak memilikinya, dan tidak menyisakan panggilan yang berjalan | `No call is running.` |

`{seconds}` adalah jumlah detik penuh selama Anda menahan panggilan wait. Jika Anda tidak menahannya, nilainya `0`.

Jika pengguna mengirim pesan selagi Anda menahan panggilan wait, berhentilah menahannya. Jawab panggilan tersebut dan letakkan teks pengguna sendiri di bagian akhir pesan yang sama, setelah hasil susulan apa pun. Jika suatu panggilan tetap berjalan, Anthropic merekomendasikan agar Anda menambahkan spasi lalu teks berikut ke akhir `content` jawaban:

```text wrap
If a message from the user follows that you have not answered and it needs a tool call, make that call now. Otherwise write your reply in a response with no call, even if you can only say that the work is still running. Do not call wait in that response.
```

Pesan pengguna juga dapat tiba selagi Claude sedang memanggil alat lain. Karena tidak ada panggilan wait yang perlu dijawab, teks ini tidak memiliki tempat untuk diletakkan, dan balasan Claude sering kali tidak sampai kepada Anda. Jika pesan tersebut dapat menunggu, simpan hingga Claude hanya memanggil `wait` atau mengakhiri gilirannya.

Teks Claude sebelum panggilan `wait` tidak selalu sampai kepada Anda sebagai blok `text`: lihat [Tampilkan teks Claude kepada pengguna](https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-async-tool-calls#show-claudes-text-to-the-user).

## Kirim hasil susulan

Untuk mengirim hasil susulan, tambahkan blok `tool_result` dengan `tool_use_id` dari panggilan sebelumnya ke pesan `user` berikutnya. Pesan berikut menjawab panggilan wait lalu mengirim hasil susulan. Hasil final tidak memerlukan `status`, jadi hasil ini tidak memilikinya:

```json
{
  "role": "user",
  "content": [
    { "type": "tool_result", "tool_use_id": "toolu_02", "content": "A result arrived." },
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01",
      "content": "227 passed, 1 failed: test_login"
    }
  ]
}
```

Ikuti aturan berikut saat Anda mengirim hasil susulan:

* **Tunggu respons dari Claude.** Dua hasil untuk satu panggilan memerlukan respons dari Claude di antara keduanya. Jika suatu hasil siap selagi request sedang diproses, kirim hasil tersebut di pesan setelah respons terhadap request itu. API menggabungkan pesan `user` yang berurutan, sehingga pesan `user` kedua tidak memisahkan dua hasil.
* **Kirim satu hasil untuk setiap panggilan dalam satu pesan.** Jika suatu panggilan memiliki beberapa output susulan untuk dikirim, gabungkan menjadi satu blok dengan `status` dari yang terbaru. Untuk menggabungkan teks, letakkan baris baru di antara output. Jangan menggabungkan output susulan dengan hasil running pertama panggilan: lihat [Setelah respons yang Anda hilangkan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-async-tool-calls#after-a-response-that-you-leave-out).
* **Gunakan `content` yang sama seperti hasil alat apa pun.** Hasil running atau hasil susulan mengikuti [aturan untuk blok `tool_result` apa pun](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-tool-calls#handling-results-from-client-tools). Satu aturan berbeda: hasil running atau hasil susulan tidak boleh berisi [blok `tool_reference`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-search-tool#custom-tool-search-implementation). Kirim blok tersebut dalam satu hasil final sebagai hasil pertama panggilan, setelah alat selesai.
* **Letakkan hasil sebelum teks apa pun.** Seperti dalam setiap pesan `user`, blok `tool_result` diletakkan lebih dulu. Di antara sesamanya, urutannya bebas.
* **Jangan kirim apa pun setelah hasil final.** Buang output apa pun yang tiba belakangan.
* **Pertahankan panggilan di `messages`.** Pertahankan panggilan dan semua hasilnya selama panggilan berjalan. Setelah panggilan berakhir, pertahankan panggilan dan hasil pertamanya selama `messages` berisi hasil berikutnya dari panggilan tersebut.
* **Pertahankan definisi alat.** Pertahankan definisi alat di setiap request berikutnya dalam percakapan bahkan setelah panggilan berakhir. Jika tidak, request akan mengembalikan error 400. Untuk menghentikan Claude agar tidak memanggil alat tersebut, lihat [Perubahan alat di tengah percakapan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#mid-conversation-tool-changes).

Isi lain dari pesan yang berisi hasil susulan bergantung pada respons terakhir Claude:

* Setelah respons dengan panggilan alat, hasil susulan masuk ke pesan yang menjawab panggilan tersebut.
* Setelah respons yang mengakhiri giliran, hasil susulan dapat menjadi seluruh isi pesan kecuali [responsnya kosong](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#if-the-response-is-empty).
* Setelah respons dengan panggilan server tool atau panggilan MCP connector yang belum memiliki hasil, lihat [Dengan alat server dalam permintaan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#with-server-tools-in-the-request).

Hasil susulan adalah output alat bahkan ketika mengulang ID job, jadi [tangani hasil susulan sebagai tidak tepercaya](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-async-tool-output-safely#treat-tool-output-as-untrusted).

## Lanjutkan setelah Claude mengakhiri gilirannya

Claude dapat mengakhiri gilirannya selagi suatu panggilan berjalan. Misalnya, Claude dapat melakukannya untuk melaporkan satu panggilan selagi panggilan lain berjalan atau untuk menjawab pengguna. Mengakhiri giliran adalah bagian normal dari percakapan, bukan akhir dari pekerjaan. Respons memiliki `stop_reason` bernilai `end_turn` dan tidak ada panggilan alat. Loop yang berhenti di situ tidak akan pernah mengirim hasil panggilan, jadi teruskan hingga tidak ada panggilan yang berjalan:

1. Tunggu hingga salah satu panggilan yang berjalan memiliki hasil untuk dikirim. Tidak ada panggilan wait yang perlu dijawab di sini.
2. Kirim pesan `user` berisi hasil susulan. Respons Claude dapat memanggil alat atau mengakhiri giliran lagi. [Jangan anggap pesan tersebut sebagai persetujuan pengguna](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-async-tool-output-safely#check-what-arrives-in-user-messages) atas panggilan berisiko.

Tetapkan batas Anda sendiri untuk berapa lama menunggu. Buat lebih lama daripada waktu yang dibutuhkan alat paling lambat Anda. Ketika batas tersebut terlewati, [akhiri panggilan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-async-tool-calls#end-a-call-early).

Dalam kasus yang jarang, Claude memanggil alat yang sama lagi dan tidak menggunakan hasil susulan. Jika eksekusi kedua akan memakan biaya atau mengubah sesuatu, buat panggilan berulang aman. Misalnya, kembalikan job yang sudah berjalan atau hasil yang tersimpan, dan jangan memulai pekerjaan lagi.

Jika pengguna mengirim pesan selagi Anda menunggu, apa yang Anda kirim bergantung pada hasilnya:

* Jika tidak ada hasil yang siap, kirim pesan pengguna seperti biasa. Panggilan tetap berjalan.
* Jika ada hasil yang siap, letakkan sebelum teks pengguna dalam pesan yang sama.

Pada Claude Haiku 5.5, kirim hasil yang siap dalam request tersendiri, dan kirim teks pengguna setelah respons Claude. Model ini lebih sering mengabaikan hasil susulan ketika teks pengguna berada dalam pesan yang sama.

[Membangun loop alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-loop) berisi program lengkap dan tabel tentang apa yang dilakukan loop setelah setiap jenis respons. [Error alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors) mencantumkan daftar error.

### Jika responsnya kosong

Respons yang mengakhiri giliran dapat kosong: `content`-nya tidak memiliki blok. Loop yang menyimpan setiap respons memerlukan pemeriksaan untuk hal ini. Jangan masukkan respons kosong ke `messages`. Saat suatu hasil siap, ikuti [Setelah respons yang Anda hilangkan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-async-tool-calls#after-a-response-that-you-leave-out).

API menerima respons kosong di `messages` dengan hasil susulan setelahnya, tetapi Claude kemudian mungkin memanggil `wait` dan tidak melaporkan hasilnya.

## Teks yang ditambahkan API

API menambahkan teks singkatnya sendiri ke hasil running dan hasil susulan. Teks ini dihitung sebagai input token. Dalam hasil susulan, API menambahkan satu atau dua token untuk setiap baris output Anda. Dengan alat wait di `tools`, API mungkin juga menambahkan paragraf singkat ke prompt sistem. Paragraf tersebut tidak dihitung sebagai input token, tetapi menggunakan sebagian jendela konteks. Anda tidak menulis atau mem-parsing teks ini sama sekali.

Teks yang ditambahkan API ke hasil memberi setiap panggilan asinkron sebuah referensi singkat. Hanya Claude yang menggunakan referensi tersebut: referensi ini bukan `id` panggilan, dan Anda tidak mengirim atau mem-parsing-nya. Referensi ini tetap dapat muncul dalam respons atau thinking Claude. Siapa pun yang dapat membacanya, seperti pengguna Anda, dapat melihatnya. Referensi ini tidak membuktikan bahwa suatu hasil asli.

## Detail teknis dan aturan

### Field alat wait

Entri alat wait memiliki field berikut:

| Field | Deskripsi |
| ----- | ----- |
| `type` | Selalu `wait_20261101`. |
| `name` | Selalu `wait`. |
| `max_wait_seconds` | Opsional. Durasi terlama satu penantian, sebagai bilangan bulat detik dari `1` hingga `86400`. |
| `cache_control` | Opsional, seperti pada alat apa pun. |

### Nilai-nilai `status`

`status` dapat memiliki salah satu dari tiga nilai:

| Nilai | Arti |
| ----- | ----- |
| `running` | Panggilan masih berjalan dan menerima hasil tambahan. |
| `completed` | Panggilan telah berakhir. Blok tanpa `status` maupun `is_error` memiliki arti yang sama. |
| `failed` | Panggilan telah berakhir dengan error. Artinya sama dengan `is_error: true`. |

Apa pun nilainya, sebuah blok tidak boleh memiliki `status` dan `is_error` sekaligus. Seperti halnya `is_error: true`, `content` dari hasil `failed` harus berupa teks dan tidak boleh kosong.

Apa pun isi `content`-nya, hasil pertama tanpa `status` adalah hasil final, sehingga panggilan tidak menerima hasil susulan. Hasil pertama dari alat apa pun yang dijalankan aplikasi Anda dapat membawa `completed` atau `failed`, dan panggilan semacam itu tidak memerlukan alat wait.

### Panggilan mana yang dapat menjadi asinkron

Suatu panggilan dapat menjadi asinkron hanya jika alatnya adalah alat kustom yang didefinisikan oleh request. Panggilan berikut tidak dapat menjadi asinkron:

* Panggilan ke [server tool](https://platform.claude.com/docs/id/agents-and-tools/tool-use/server-tools) atau ke alat dari [Konektor MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector)
* Panggilan ke [client tool berskema Anthropic](https://platform.claude.com/docs/id/agents-and-tools/tool-use/how-tool-use-works#anthropic-schema-tools-client-executed), seperti alat bash, text editor, memory, atau computer use
* Panggilan ke alat wait
* Panggilan yang dibuat oleh kode Claude ([pemanggilan alat secara programatik](https://platform.claude.com/docs/id/agents-and-tools/tool-use/programmatic-tool-calling))
* Panggilan yang alatnya tidak lagi didefinisikan oleh request (lihat “Pertahankan definisi alat” di [Kirim hasil susulan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#send-a-late-result))
* Panggilan yang hasilnya memiliki [blok `tool_reference`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-search-tool#custom-tool-search-implementation)

Jika agen Anda menjalankan perintah lambat melalui client tool berskema Anthropic, seperti alat bash, berikan alat kustom untuk perintah tersebut.

### Seluruh percakapan dalam satu permintaan

Dalam contoh ini, sebuah agen coding memiliki alat `run_tests` yang memakan waktu 4 menit. Percakapan memerlukan tiga request:

| Request | Apa yang ditambahkan aplikasi Anda ke `messages` | Bagaimana Claude merespons |
| ----- | ----- | ----- |
| 1 | Tugas dari pengguna | Memanggil `run_tests` |
| 2 | Segera, hasil untuk `run_tests` dengan `status: "running"` | Mengatakan bahwa pengujian sedang berjalan lalu memanggil `wait` |
| 3 | Saat pengujian selesai 4 menit kemudian, hasil untuk `wait` dan hasil kedua untuk `run_tests` yang berisi hasil akhirnya | Melaporkan pengujian mana yang gagal |

Di antara request 2 dan 3, aplikasi Anda membiarkan panggilan `wait` tidak dijawab hingga pengujian selesai.

Permintaan berikut adalah request 3 dan berisi seluruh percakapan. Loop Anda membangun riwayat ini satu permintaan demi satu permintaan seperti di [Membangun loop alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-loop).

<CodeGroup>
  <CodeGroupItem>
    Permintaan ini mengirim token akses dari [masuk melalui CLI](https://platform.claude.com/docs/id/manage-claude/authentication#sign-in-with-the-cli) Anda. Sebuah workload, seperti job CI, menggunakan token dari [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#authenticate-from-your-workload) sebagai gantinya. Jika Anda memiliki kunci API pengembang, [kirim kunci tersebut sebagai pengganti token](https://platform.claude.com/docs/id/manage-claude/api-keys#run-the-docs-samples-with-a-key). [Autentikasi](https://platform.claude.com/docs/id/manage-claude/authentication) mencantumkan kredensial lainnya.

    ```bash cURL
    curl https://api.anthropic.com/v1/messages \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -H "content-type: application/json" \
      -d '{
        "model": "claude-opus-5-6",
        "max_tokens": 1024,
        "tools": [
          {
            "name": "run_tests",
            "description": "Run the test suite of one package. A run takes minutes.",
            "input_schema": {
              "type": "object",
              "properties": {"package": {"type": "string"}},
              "required": ["package"]
            }
          },
          {"type": "wait_20261101", "name": "wait"}
        ],
        "messages": [
          {"role": "user", "content": "Run the tests of the api package and tell me what failed."},
          {"role": "assistant", "content": [
            {"type": "tool_use", "id": "toolu_01", "name": "run_tests", "input": {"package": "api"}}
          ]},
          {"role": "user", "content": [
            {
              "type": "tool_result",
              "tool_use_id": "toolu_01",
              "content": "Started job 12. The tests are still running.",
              "status": "running"
            }
          ]},
          {"role": "assistant", "content": [
            {"type": "text", "text": "The tests are running."},
            {"type": "tool_use", "id": "toolu_02", "name": "wait", "input": {}}
          ]},
          {"role": "user", "content": [
            {"type": "tool_result", "tool_use_id": "toolu_02", "content": "A result arrived."},
            {
              "type": "tool_result",
              "tool_use_id": "toolu_01",
              "content": "227 passed, 1 failed: test_login"
            }
          ]}
        ]
      }'
    ```
  </CodeGroupItem>

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 1024
  tools:
    - name: run_tests
      description: Run the test suite of one package. A run takes minutes.
      input_schema:
        type: object
        properties:
          package:
            type: string
        required:
          - package
    - type: wait_20261101
      name: wait
  messages:
    - role: user
      content: Run the tests of the api package and tell me what failed.
    - role: assistant
      content:
        - type: tool_use
          id: toolu_01
          name: run_tests
          input:
            package: api
    - role: user
      content:
        - type: tool_result
          tool_use_id: toolu_01
          content: Started job 12. The tests are still running.
          status: running
    - role: assistant
      content:
        - type: text
          text: The tests are running.
        - type: tool_use
          id: toolu_02
          name: wait
          input: {}
    - role: user
      content:
        - type: tool_result
          tool_use_id: toolu_02
          content: A result arrived.
        - type: tool_result
          tool_use_id: toolu_01
          content: "227 passed, 1 failed: test_login"
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      tools=[
          {
              "name": "run_tests",
              "description": "Run the test suite of one package. A run takes minutes.",
              "input_schema": {
                  "type": "object",
                  "properties": {"package": {"type": "string"}},
                  "required": ["package"],
              },
          },
          {"type": "wait_20261101", "name": "wait"},
      ],
      messages=[
          {
              "role": "user",
              "content": "Run the tests of the api package and tell me what failed.",
          },
          {
              "role": "assistant",
              "content": [
                  {
                      "type": "tool_use",
                      "id": "toolu_01",
                      "name": "run_tests",
                      "input": {"package": "api"},
                  }
              ],
          },
          # Hasil pertama, langsung dikirim: panggilan sedang berjalan
          {
              "role": "user",
              "content": [
                  {
                      "type": "tool_result",
                      "tool_use_id": "toolu_01",
                      "content": "Started job 12. The tests are still running.",
                      "status": "running",
                  }
              ],
          },
          {
              "role": "assistant",
              "content": [
                  {"type": "text", "text": "The tests are running."},
                  {"type": "tool_use", "id": "toolu_02", "name": "wait", "input": {}},
              ],
          },
          # Dikirim saat pengujian selesai: jawaban untuk wait dan hasil yang terlambat
          {
              "role": "user",
              "content": [
                  {
                      "type": "tool_result",
                      "tool_use_id": "toolu_02",
                      "content": "A result arrived.",
                  },
                  {
                      "type": "tool_result",
                      "tool_use_id": "toolu_01",
                      "content": "227 passed, 1 failed: test_login",
                  },
              ],
          },
      ],
  )

  for block in response.content:
      if block.type == "text":
          print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    tools: [
      {
        name: "run_tests",
        description: "Run the test suite of one package. A run takes minutes.",
        input_schema: {
          type: "object",
          properties: { package: { type: "string" } },
          required: ["package"]
        }
      },
      { type: "wait_20261101", name: "wait" }
    ],
    messages: [
      { role: "user", content: "Run the tests of the api package and tell me what failed." },
      {
        role: "assistant",
        content: [
          { type: "tool_use", id: "toolu_01", name: "run_tests", input: { package: "api" } }
        ]
      },
      // Hasil pertama, dikirim segera: panggilan sedang berjalan
      {
        role: "user",
        content: [
          {
            type: "tool_result",
            tool_use_id: "toolu_01",
            content: "Started job 12. The tests are still running.",
            status: "running"
          }
        ]
      },
      {
        role: "assistant",
        content: [
          { type: "text", text: "The tests are running." },
          { type: "tool_use", id: "toolu_02", name: "wait", input: {} }
        ]
      },
      // Dikirim saat pengujian selesai: jawaban untuk wait dan hasil yang terlambat
      {
        role: "user",
        content: [
          { type: "tool_result", tool_use_id: "toolu_02", content: "A result arrived." },
          {
            type: "tool_result",
            tool_use_id: "toolu_01",
            content: "227 passed, 1 failed: test_login"
          }
        ]
      }
    ]
  });

  for (const block of response.content) {
    if (block.type === "text") {
      console.log(block.text);
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var response = await client.Messages.Create(
      new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 1024,
          Tools =
          [
              new Tool
              {
                  Name = "run_tests",
                  Description = "Run the test suite of one package. A run takes minutes.",
                  InputSchema = new()
                  {
                      Properties = new Dictionary<string, JsonElement>
                      {
                          ["package"] = JsonSerializer.SerializeToElement(new { type = "string" }),
                      },
                      Required = ["package"],
                  },
              },
              new WaitTool20261101(),
          ],
          Messages =
          [
              new UserMessageParam
              {
                  Content = "Run the tests of the api package and tell me what failed.",
              },
              new AssistantMessageParam
              {
                  Content = new List<ContentBlockParam>
                  {
                      new ToolUseBlockParam
                      {
                          ID = "toolu_01",
                          Name = "run_tests",
                          Input = new Dictionary<string, JsonElement>
                          {
                              ["package"] = JsonSerializer.SerializeToElement("api"),
                          },
                      },
                  },
              },
              // Hasil pertama, dikirim segera: panggilan sedang berjalan
              new UserMessageParam
              {
                  Content = new List<ContentBlockParam>
                  {
                      new ToolResultBlockParam("toolu_01")
                      {
                          Content = "Started job 12. The tests are still running.",
                          Status = ToolResultBlockParamStatus.Running,
                      },
                  },
              },
              new AssistantMessageParam
              {
                  Content = new List<ContentBlockParam>
                  {
                      new TextBlockParam("The tests are running."),
                      new ToolUseBlockParam
                      {
                          ID = "toolu_02",
                          Name = "wait",
                          Input = new Dictionary<string, JsonElement>(),
                      },
                  },
              },
              // Dikirim saat pengujian selesai: jawaban untuk menunggu dan hasil yang terlambat
              new UserMessageParam
              {
                  Content = new List<ContentBlockParam>
                  {
                      new ToolResultBlockParam("toolu_02") { Content = "A result arrived." },
                      new ToolResultBlockParam("toolu_01")
                      {
                          Content = "227 passed, 1 failed: test_login",
                      },
                  },
              },
          ],
      }
  );

  foreach (var block in response.Content)
  {
      if (block.TryPickText(out var textBlock))
      {
          Console.WriteLine(textBlock.Text);
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Tools: []anthropic.ToolUnionParam{
  		{OfTool: &anthropic.ToolParam{
  			Name:        "run_tests",
  			Description: anthropic.String("Run the test suite of one package. A run takes minutes."),
  			InputSchema: anthropic.ToolInputSchemaParam{
  				Properties: map[string]any{"package": map[string]any{"type": "string"}},
  				Required:   []string{"package"},
  			},
  		}},
  		{OfWaitTool20261101: &anthropic.WaitTool20261101Param{}},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(
  			anthropic.NewTextBlock("Run the tests of the api package and tell me what failed."),
  		),
  		anthropic.NewAssistantMessage(
  			anthropic.NewToolUseBlock("toolu_01", map[string]any{"package": "api"}, "run_tests"),
  		),
  		// Hasil pertama, langsung dikirim: panggilan sedang berjalan
  		anthropic.NewUserMessage(
  			anthropic.ContentBlockParamUnion{OfToolResult: &anthropic.ToolResultBlockParam{
  				ToolUseID: "toolu_01",
  				Content: []anthropic.ToolResultBlockParamContentUnion{
  					{OfText: &anthropic.TextBlockParam{Text: "Started job 12. The tests are still running."}},
  				},
  				Status: anthropic.ToolResultBlockParamStatusRunning,
  			}},
  		),
  		anthropic.NewAssistantMessage(
  			anthropic.NewTextBlock("The tests are running."),
  			anthropic.NewToolUseBlock("toolu_02", map[string]any{}, "wait"),
  		),
  		// Dikirim saat pengujian selesai: jawaban untuk wait dan hasil yang terlambat
  		anthropic.NewUserMessage(
  			anthropic.ContentBlockParamUnion{OfToolResult: &anthropic.ToolResultBlockParam{
  				ToolUseID: "toolu_02",
  				Content: []anthropic.ToolResultBlockParamContentUnion{
  					{OfText: &anthropic.TextBlockParam{Text: "A result arrived."}},
  				},
  			}},
  			anthropic.ContentBlockParamUnion{OfToolResult: &anthropic.ToolResultBlockParam{
  				ToolUseID: "toolu_01",
  				Content: []anthropic.ToolResultBlockParamContentUnion{
  					{OfText: &anthropic.TextBlockParam{Text: "227 passed, 1 failed: test_login"}},
  				},
  			}},
  		),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }

  for _, block := range response.Content {
  	if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
  		fmt.Println(textBlock.Text)
  	}
  }
  ```

  ```java Java
  import com.anthropic.models.messages.ContentBlockParam;
  // ...
  import com.anthropic.models.messages.Tool;
  import com.anthropic.models.messages.ToolResultBlockParam;
  import com.anthropic.models.messages.ToolUseBlockParam;
  import com.anthropic.models.messages.WaitTool20261101;
  // ...

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      Message response = client.messages().create(MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024)
          .addTool(Tool.builder()
              .name("run_tests")
              .description("Run the test suite of one package. A run takes minutes.")
              .inputSchema(Tool.InputSchema.builder()
                  .properties(Tool.InputSchema.Properties.builder()
                      .putAdditionalProperty("package", JsonValue.from(Map.of("type", "string")))
                      .build())
                  .addRequired("package")
                  .build())
              .build())
          .addTool(WaitTool20261101.builder().build())
          .addUserMessage("Run the tests of the api package and tell me what failed.")
          .addAssistantMessageOfContentBlockParams(List.of(
              ContentBlockParam.ofToolUse(ToolUseBlockParam.builder()
                  .id("toolu_01")
                  .name("run_tests")
                  .input(ToolUseBlockParam.Input.builder()
                      .putAdditionalProperty("package", JsonValue.from("api"))
                      .build())
                  .build())))
          // Hasil pertama, dikirim segera: panggilan sedang berjalan
          .addUserMessageOfContentBlockParams(List.of(
              ContentBlockParam.ofToolResult(ToolResultBlockParam.builder()
                  .toolUseId("toolu_01")
                  .content("Started job 12. The tests are still running.")
                  .status(ToolResultBlockParam.Status.RUNNING)
                  .build())))
          .addAssistantMessageOfContentBlockParams(List.of(
              ContentBlockParam.ofText("The tests are running."),
              ContentBlockParam.ofToolUse(ToolUseBlockParam.builder()
                  .id("toolu_02")
                  .name("wait")
                  .input(ToolUseBlockParam.Input.builder().build())
                  .build())))
          // Dikirim saat pengujian selesai: jawaban untuk wait dan hasil yang terlambat
          .addUserMessageOfContentBlockParams(List.of(
              ContentBlockParam.ofToolResult(ToolResultBlockParam.builder()
                  .toolUseId("toolu_02")
                  .content("A result arrived.")
                  .build()),
              ContentBlockParam.ofToolResult(ToolResultBlockParam.builder()
                  .toolUseId("toolu_01")
                  .content("227 passed, 1 failed: test_login")
                  .build())))
          .build());

      response.content().stream()
          .flatMap(block -> block.text().stream())
          .forEach(textBlock -> IO.println(textBlock.text()));
  }
  ```

  ```php PHP
  use Anthropic\Messages\Model;
  use Anthropic\Messages\TextBlock;
  use Anthropic\Messages\TextBlockParam;
  use Anthropic\Messages\Tool;
  use Anthropic\Messages\ToolResultBlockParam;
  use Anthropic\Messages\ToolResultBlockParam\Status;
  use Anthropic\Messages\ToolUseBlockParam;
  use Anthropic\Messages\WaitTool20261101;

  $client = new Client();

  $response = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 1024,
      tools: [
          Tool::with(
              name: 'run_tests',
              description: 'Run the test suite of one package. A run takes minutes.',
              inputSchema: [
                  'type' => 'object',
                  'properties' => ['package' => ['type' => 'string']],
                  'required' => ['package'],
              ],
          ),
          WaitTool20261101::with(),
      ],
      messages: [
          ['role' => 'user', 'content' => 'Run the tests of the api package and tell me what failed.'],
          [
              'role' => 'assistant',
              'content' => [
                  ToolUseBlockParam::with(id: 'toolu_01', name: 'run_tests', input: ['package' => 'api']),
              ],
          ],
          // Hasil pertama, langsung dikirim: panggilan sedang berjalan
          [
              'role' => 'user',
              'content' => [
                  ToolResultBlockParam::with(
                      toolUseID: 'toolu_01',
                      content: 'Started job 12. The tests are still running.',
                      status: Status::RUNNING,
                  ),
              ],
          ],
          [
              'role' => 'assistant',
              'content' => [
                  TextBlockParam::with(text: 'The tests are running.'),
                  ToolUseBlockParam::with(id: 'toolu_02', name: 'wait', input: []),
              ],
          ],
          // Dikirim saat pengujian selesai: jawaban untuk wait dan hasil yang terlambat
          [
              'role' => 'user',
              'content' => [
                  ToolResultBlockParam::with(toolUseID: 'toolu_02', content: 'A result arrived.'),
                  ToolResultBlockParam::with(toolUseID: 'toolu_01', content: '227 passed, 1 failed: test_login'),
              ],
          ],
      ],
  );

  foreach ($response->content as $block) {
      if ($block instanceof TextBlock) {
          echo $block->text, PHP_EOL;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    tools: [
      {
        name: "run_tests",
        description: "Run the test suite of one package. A run takes minutes.",
        input_schema: {
          type: "object",
          properties: {package: {type: "string"}},
          required: ["package"]
        }
      },
      {type: "wait_20261101", name: "wait"}
    ],
    messages: [
      {role: "user", content: "Run the tests of the api package and tell me what failed."},
      {
        role: "assistant",
        content: [
          {type: "tool_use", id: "toolu_01", name: "run_tests", input: {package: "api"}}
        ]
      },
      # Hasil pertama, dikirim segera: panggilan sedang berjalan
      {
        role: "user",
        content: [
          {
            type: "tool_result",
            tool_use_id: "toolu_01",
            content: "Started job 12. The tests are still running.",
            status: "running"
          }
        ]
      },
      {
        role: "assistant",
        content: [
          {type: "text", text: "The tests are running."},
          {type: "tool_use", id: "toolu_02", name: "wait", input: {}}
        ]
      },
      # Dikirim saat tes selesai: jawaban untuk wait dan hasil yang terlambat
      {
        role: "user",
        content: [
          {type: "tool_result", tool_use_id: "toolu_02", content: "A result arrived."},
          {
            type: "tool_result",
            tool_use_id: "toolu_01",
            content: "227 passed, 1 failed: test_login"
          }
        ]
      }
    ]
  )

  response.content.each do |block|
    puts block.text if block.is_a?(Anthropic::Models::TextBlock)
  end
  ```

  ```rust Rust
  // cargo add anthropic schemars --features anthropic/schemars
  #[derive(JsonSchema)]
  struct RunTests {
      package: String,
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let run_tests = Tool::for_type::<RunTests>("run_tests")
          .description("Run the test suite of one package. A run takes minutes.");
      let tools: [ToolUnion; 2] = [run_tests.into(), WaitTool20261101::new().into()];

      let run_tests_call = ToolUseBlockParam::builder()
          .id("toolu_01")
          .name("run_tests")
          .input(json!({ "package": "api" }))
          .build();
      // Hasil pertama, dikirim segera: panggilan sedang berjalan
      let first_result = ToolResultBlockParam::new("toolu_01")
          .content("Started job 12. The tests are still running.")
          .status(ToolResultBlockParamStatus::Running);
      let wait_call = ToolUseBlockParam::builder()
          .id("toolu_02")
          .name("wait")
          .input(json!({}))
          .build();
      let wait_turn: [ContentBlockParam; 2] = [
          TextBlockParam::new("The tests are running.").into(),
          wait_call.into(),
      ];
      // Dikirim saat pengujian selesai: jawaban untuk wait dan hasil yang terlambat
      let late_results = [
          ToolResultBlockParam::new("toolu_02").content("A result arrived."),
          ToolResultBlockParam::new("toolu_01").content("227 passed, 1 failed: test_login"),
      ];

      let messages = [
          MessageParam::user("Run the tests of the api package and tell me what failed."),
          MessageParam::assistant([run_tests_call]),
          MessageParam::user([first_result]),
          MessageParam::assistant(wait_turn),
          MessageParam::user(late_results),
      ];
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(1024)
          .messages(messages)
          .tools(tools)
          .build();
      let response = client.messages().create(params).await?;

      println!("{}", response.text());
      Ok(())
  }
  ```
</CodeGroup>

Respons Claude melaporkan pengujian mana yang gagal.

## Langkah selanjutnya

<CardGroup cols={3}>
  <Card title="Pemecahan masalah penggunaan alat" icon="wrench" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/troubleshooting-tool-use">
    Perbaiki error penggunaan alat yang tidak spesifik untuk alat asinkron.
  </Card>

  <Card title="Penggunaan alat paralel" icon="grid" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/parallel-tool-use">
    Tangani respons di mana Claude memanggil beberapa alat, yang sebagian di antaranya dapat bersifat asinkron.
  </Card>

  <Card title="Mengelola konteks alat" icon="hammer" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-tool-context">
    Pilih cara agar alat tidak memenuhi jendela konteks dalam percakapan yang panjang.
  </Card>
</CardGroup>
