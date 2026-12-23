---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 442290e00f5144e9ed2c3001138d3c187d08589c96d2e388b9dce2fdc5e744e8
---

---
title: Error alat asinkron
url: https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors
description: Temukan perbaikan dan penyebab error 400 yang dapat dikembalikan oleh permintaan Messages API dengan alat asinkron.
---

Halaman ini mencantumkan error yang dikembalikan oleh Messages API untuk permintaan yang menggunakan [alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools).

Untuk sesi Claude Managed Agents, lihat [Error dalam sesi dengan alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools-errors).

## Kesamaan dari error-error ini

Ingat poin-poin berikut saat Anda mencari suatu error:

* Setiap error yang memiliki judul di halaman ini adalah `invalid_request_error` 400. API mengembalikannya sebelum memanggil Claude.
* Setiap judul mengutip sebagian dari pesan error tersebut.
* Sebagian besar pesan diawali dengan path dari blok atau field yang menyebabkan error. Dalam contoh ini, itu adalah blok pertama dari pesan ketiga:

```text wrap
messages.2.content.0: a `tool_result` can set `status: "running"`, or follow an earlier result of the same call, only when the call's tool is a custom tool that the request defines.
```

Pada [thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads), permintaan yang mengirimkan hasil juga dapat menerima error 404, `thread_not_found`. Lihat [Alat asinkron pada thread pesan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#async-tools-on-a-message-thread).

[Pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing) tidak mendukung alat asinkron. Dalam batch, permintaan dengan alat wait atau field `status` pada blok `tool_result` berakhir dengan hasil `errored` alih-alih error 400. Kirim permintaan seperti itu di luar batch.

### Istilah

Untuk kata-kata yang digunakan halaman ini, lihat [Istilah](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools#terms) di Alat asinkron. Suatu permintaan menggunakan alat asinkron jika memiliki alat wait, hasil running, atau hasil susulan.

### Mengubah panggilan asinkron menjadi panggilan biasa

Beberapa perbaikan di halaman ini meminta Anda mengubah panggilan asinkron dalam percakapan menjadi panggilan biasa yang masing-masing memiliki satu hasil final. Jika suatu perbaikan menyebutkan satu panggilan, terapkan langkah-langkahnya pada panggilan itu saja. Pada [thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads), edit salinan Anda sendiri dan [putar ulang percakapan](https://platform.claude.com/docs/id/build-with-claude/message-threads#recover) dalam permintaan create yang baru.

Pengeditan berikut membatalkan cache prompt mulai dari pesan pertama yang diedit. Jika Anda menghapus alat wait, cache dibatalkan sejak awal. Jika respons memiliki blok thinking, pengeditan juga dapat menyebabkan pemeriksaan prefiks gagal: lihat [Preserved thinking](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#preserved-thinking) di Alat asinkron dengan fitur lain.

Untuk mengubah panggilan menjadi panggilan biasa, ikuti langkah-langkah berikut:

1. Akhiri setiap panggilan yang berjalan. Tunggu hasil finalnya atau [akhiri panggilan sendiri](https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-async-tool-calls#end-a-call-early).
2. Di `messages`, ganti hasil pertama setiap panggilan asinkron dengan satu hasil final yang berisi output yang harus dipertahankan Claude. Hilangkan teks yang menyatakan bahwa panggilan sedang berjalan.
3. Hapus hasil susulan dari panggilan tersebut dari `messages` dan buang pesan `user` apa pun yang menjadi kosong karenanya. Jika `messages` kemudian diakhiri dengan respons dari Claude, tambahkan pesan `user` setelahnya.
4. Jika perbaikan memintanya, hapus alat wait dari `tools`. Dalam hal ini, hapus juga blok `tool_addition` atau `tool_removal` apa pun yang merujuk padanya. Panggilan wait sebelumnya beserta hasilnya dapat tetap berada di `messages`.

## Alat, model, dan parameter

### `a request with a running or late result needs an entry for the wait tool`

Tambahkan alat wait ke `tools`: lihat [Deklarasikan alat wait](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#declare-the-wait-tool). Jika `tools` memiliki alat kustom bernama `wait`, pertama-tama ganti nama alat tersebut beserta panggilan-panggilan sebelumnya di `messages`. Alat itu tidak dihitung sebagai alat wait. Pada thread pesan, permintaan continue tidak dapat mengirim `tools`, jadi [putar ulang percakapan](https://platform.claude.com/docs/id/build-with-claude/message-threads#recover) dalam permintaan create baru yang mendeklarasikan alat wait.

**Penyebab:** `messages` berisi hasil running atau hasil susulan, dan `tools` tidak memiliki entri untuk alat wait.

### `must leave the wait tool available after its last message`

Perbaikannya bergantung pada [perubahan alat di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#mid-conversation-tool-changes) mana yang menghilangkan alat wait.

Jika blok `tool_removal` menarik alat wait, tambahkan kembali alat tersebut dengan blok `tool_addition` seperti pada contoh di bagian ini. Pada thread pesan, kirim blok tersebut dalam permintaan continue yang mengirimkan hasil.

Jika blok `tool_addition` mendefinisikan alat kustom bernama `wait`, yang menggantikan alat wait, perbaikan ini mengedit pesan `system`. Jika Anda sudah mengirimkannya, pengeditan tersebut [membatalkan cache prompt](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#combining-with-prompt-caching) mulai dari titik itu. Pengeditan ini juga dapat menyebabkan [pemeriksaan prefiks](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks) gagal untuk blok thinking selanjutnya. Ikuti langkah-langkah berikut:

1. Beri alat kustom tersebut nama lain di setiap blok yang mendefinisikannya dan ganti nama panggilan-panggilan sebelumnya di `messages`. Jika Claude tidak pernah memanggil alat tersebut, Anda dapat menghapus blok tersebut sebagai gantinya. Pesan error menyebutkan perbaikan tersebut. Sampai Anda mengganti nama alat atau menghapus blok, referensi selanjutnya ke `wait` tidak akan mengembalikan alat wait.
2. Jika blok `tool_removal` juga menarik alat wait, tambahkan juga kembali.
3. Pada thread pesan, [putar ulang percakapan](https://platform.claude.com/docs/id/build-with-claude/message-threads#recover) dalam permintaan create yang baru.

Untuk menambahkan kembali alat wait, letakkan blok tersebut dalam pesan `system` di akhir `messages` setelah pesan `user` terakhir:

```json
{
  "role": "system",
  "content": [
    {
      "type": "tool_addition",
      "tool": { "type": "tool_reference", "name": "wait" }
    }
  ]
}
```

Referensi tersebut menyebutkan entri alat wait di `tools`, jadi pertahankan entri itu: blok `tool_addition` tidak dapat mendefinisikan alat wait. Tanpa thread, pertahankan pesan ini di `messages` pada permintaan-permintaan berikutnya juga. [Batasan pesan sistem di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#limitations) mencantumkan di mana pesan `system` dapat ditempatkan.

**Penyebab:** Alat wait harus tersedia setelah pesan terakhir selama `messages` berisi hasil running atau hasil susulan. Ini berlaku bahkan setelah setiap panggilan berakhir.

### `Tool names must be unique`

Berikan setiap alat kustom namanya sendiri. Nama alat wait selalu `wait`, jadi ganti nama alat kustom yang memiliki nama tersebut. Jika Anda mengganti nama alat, ganti juga nama panggilan-panggilan sebelumnya di `messages`.

**Penyebab:** Dua alat di `tools` memiliki nama yang sama, misalnya, alat wait dan alat kustom bernama `wait`.

### `does not support async tools`

Gunakan [model yang mendukung alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools#availability-feature-support).

Untuk tetap menggunakan model tersebut, [ubah panggilan asinkron menjadi panggilan biasa](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors#turn-async-calls-into-ordinary-calls) dan hapus alat wait dari `tools`.

**Penyebab:** Permintaan menggunakan alat asinkron, dan modelnya tidak mendukungnya.

### `not available for HIPAA-configured organizations`

[Ubah panggilan asinkron menjadi panggilan biasa](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors#turn-async-calls-into-ordinary-calls) dan hapus alat wait dari `tools`.

**Penyebab:** Permintaan menggunakan alat asinkron, dan organisasinya mengaktifkan kesiapan HIPAA. Alat asinkron tidak tersedia untuk organisasi seperti itu.

### `uses async tools, which that model does not support`

Untuk setiap model dalam [daftar `fallbacks`](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback#name-your-own-fallback-models) yang tidak mendukung alat asinkron, hapus model tersebut atau ganti dengan [model yang mendukung alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools#availability-feature-support). Jika tidak ada yang tersisa, hilangkan `fallbacks`.

**Penyebab:** Permintaan menggunakan alat asinkron, dan salah satu model fallback-nya tidak mendukungnya.

### `cannot be used as an advisor in a request that uses async tools`

Atur `model` dari [alat advisor](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool) ke model advisor yang [mendukung alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools#availability-feature-support) atau hapus alat advisor dari `tools`. Jika `messages` memiliki blok thinking, kedua perubahan tersebut dapat menyebabkan [pemeriksaan prefiks](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks) gagal. Menghapus alat juga memiliki syarat tersendiri. Baca [Percakapan multi-giliran](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool#multi-turn-conversations) di halaman alat advisor terlebih dahulu.

**Penyebab:** Permintaan menggunakan alat asinkron, dan `model` alat advisor tidak mendukungnya.

### `` `compaction` cannot be used with a running or late `tool_result` ``

Hilangkan parameter `compaction`. Cara Anda tetap dapat mempersingkat percakapan bergantung pada apakah `messages` berisi blok `compaction` yang dikembalikan oleh [compaction sesuai permintaan](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand):

* **`messages` tidak berisi blok seperti itu:** Gunakan [compaction pada ambang batas token](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold). Ini adalah pengeditan `context_management`, dan berfungsi dengan alat asinkron.
* **`messages` berisi blok seperti itu:** API menolak compaction pada ambang batas token untuk permintaan seperti itu. Untuk menggunakan parameter `compaction` lagi, [ubah panggilan asinkron menjadi panggilan biasa](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors#turn-async-calls-into-ordinary-calls).

**Penyebab:** Permintaan mengatur parameter `compaction`, yang merupakan bagian dari compaction sesuai permintaan, dan `messages` berisi hasil running atau hasil susulan. Ini berlaku bahkan setelah setiap panggilan berakhir.

## Hasil

### `only when the call's tool is a custom tool that the request defines`

Perbaikannya bergantung pada alat dari panggilan tersebut:

* **Alat tersebut bukan alat kustom, seperti alat wait atau alat bash:** Di `messages`, ganti hasil-hasil panggilan tersebut dengan satu hasil final. Seperti untuk panggilan alat apa pun, kirimkan setelah alat selesai. Panggilan alat seperti itu [tidak dapat bersifat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#which-calls-can-be-async).
* **Anda menghapus definisi alat kustom dari permintaan:** Kembalikan definisinya. Pertahankan definisi tersebut di setiap permintaan berikutnya bahkan setelah panggilan berakhir. Hasil running juga memerlukan definisi tersebut, jadi membuang hanya hasil susulan tidak akan membantu.

Path menunjuk ke hasil running dari panggilan tersebut. Hasil itu bisa merupakan hasil lama bahkan dalam permintaan yang tidak mengirimkan hasil baru.

**Penyebab:** Panggilan yang memiliki hasil running memerlukan alatnya didefinisikan sebagai alat kustom selama hasil tersebut berada di `messages`.

Untuk menghentikan Claude memanggil alat kustom, lihat [cara menarik alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools-with-other-features#mid-conversation-tool-changes) di Alat asinkron dengan fitur lain.

### ``a `tool_result` for a call made by a program``

Kirim hasil final sebagai pengganti hasil running. Kode yang ditulis Claude membuat panggilan ini ([pemanggilan alat secara programatik](https://platform.claude.com/docs/id/agents-and-tools/tool-use/programmatic-tool-calling)). Kode tersebut menunggu sekitar 4 menit untuk hasilnya: lihat [Kedaluwarsa container selama panggilan alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/programmatic-tool-calling#container-expiration-during-tool-call) di halaman tersebut. Apa yang harus dikirim bergantung pada pekerjaannya:

* **Pekerjaan selesai dalam waktu tersebut:** Kirim satu hasil final saat pekerjaan selesai.
* **Pekerjaan memakan waktu lebih lama:** Kirim satu hasil final dalam waktu tersebut dan nyatakan di dalamnya bahwa pekerjaan masih berlanjut. Claude dapat memperoleh output dari panggilan alat berikutnya, misalnya, panggilan ke alat yang melaporkan status pekerjaan.

**Penyebab:** Hasil panggilan memiliki `status: "running"`. Panggilan yang dibuat oleh kode [tidak dapat bersifat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#which-calls-can-be-async).

Untuk menghindari error ini dengan alat yang lambat, atur [field `allowed_callers`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/programmatic-tool-calling#the-allowed-callers-field) alat tersebut ke `["direct"]` atau hilangkan field tersebut. Claude kemudian memanggil alat secara langsung, dan panggilan langsung dapat bersifat asinkron.

### ``a `tool_result` that holds a `tool_reference` block``

Perbaikannya bergantung pada hasil mana yang memiliki [blok `tool_reference`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-search-tool#custom-tool-search-implementation):

* **Hasil pertama suatu panggilan:** Kirim satu hasil final sebagai penggantinya setelah alat selesai. Masukkan hanya blok `tool_reference` di dalamnya. Jika ada konten lain di sampingnya, permintaan akan mengembalikan error [`cannot be mixed with other content`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors#cannot-be-mixed-with-other-content).
* **Pembaruan progres:** Hapus blok `tool_reference`. Jika hasil tersebut tidak memiliki konten lain, hapus juga hasilnya. Jika hal itu membuat pesan `user` menjadi kosong, jangan kirim permintaan tersebut. Kirim hasil berikutnya dari panggilan tersebut saat sudah siap.
* **Hasil susulan yang mengakhiri panggilan:** Hapus blok `tool_reference`. Jika hal itu membuat hasil tidak memiliki `content`, tambahkan teks singkat ke `content`-nya yang menyatakan bagaimana panggilan tersebut berakhir.

Dalam dua kasus terakhir, Claude mungkin memerlukan blok-blok tersebut. Jika demikian, [ubah panggilan tersebut menjadi panggilan biasa](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors#turn-async-calls-into-ordinary-calls) sebagai gantinya dan masukkan hanya blok-blok tersebut ke dalam satu hasil finalnya. Panggilan lain dapat tetap asinkron, dan alat wait tetap berada di `tools`.

Claude tidak menerima apa yang Anda hapus. [`was sent after the call ended`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors#was-sent-after-the-call-ended) menjelaskan bagaimana Claude tetap dapat memperoleh output tersebut.

**Penyebab:** Hasil running atau hasil susulan memiliki blok `tool_reference` dalam `content`-nya. Ini berlaku bahkan jika itu satu-satunya blok. Panggilan yang mengembalikan blok `tool_reference` hanya menerima satu hasil.

### `cannot be mixed with other content`

Hapus blok-blok lain dari `content` hasil sehingga hanya berisi [blok `tool_reference`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-search-tool#custom-tool-search-implementation).

[`was sent after the call ended`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors#was-sent-after-the-call-ended) menjelaskan bagaimana Claude tetap dapat memperoleh output yang Anda hapus.

**Penyebab:** Hasil alat tidak boleh memiliki teks, gambar, atau dokumen di samping blok `tool_reference`. Untuk hasil running atau hasil susulan, permintaan akan mengembalikan error [``a `tool_result` that holds a `tool_reference` block``](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors#a-tool-result-that-holds-a-tool-reference-block) sebagai gantinya.

Untuk menghindari error ini, jawab setiap panggilan ke alat yang dapat mengembalikan blok `tool_reference` dengan satu hasil final setelah alat selesai. Jangan masukkan blok lain ke dalam hasil tersebut.

### `` `status` and `is_error` cannot be sent together ``

Pertahankan `status` dan hapus `is_error` dari blok. Untuk hasil yang gagal, atur `status` ke `"failed"`. [Nilai-nilai `status`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#the-values-of-status) menjelaskan arti masing-masing nilai.

Jika helper SDK mengatur `is_error` untuk Anda, buat blok `tool_result` sendiri tanpa helper tersebut.

**Penyebab:** Satu blok memiliki kedua field tersebut. `is_error: false` tetap dihitung.

### ``content cannot be empty if `is_error` is true``

Nyatakan apa yang gagal di `content`.

**Penyebab:** Hasil dengan `status: "failed"` atau `is_error: true` tidak memiliki `content`, atau `content`-nya kosong.

### ``all content must be type `text` if `is_error` is true``

Kirim hanya teks di `content` hasil.

**Penyebab:** Hasil dengan `status: "failed"` atau `is_error: true` memiliki blok dengan tipe lain di `content`, seperti gambar.

### `Input should be 'running', 'completed' or 'failed'`

Atur `status` ke salah satu dari tiga nilai tersebut. [Nilai-nilai `status`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#the-values-of-status) menjelaskan arti masing-masing.

**Penyebab:** `status` blok memiliki nilai lain.

### `` `tool_use` ids were found without `tool_result` blocks immediately after ``

Dalam pesan tepat setelah respons Claude, jawab setiap panggilan dari respons tersebut sebelum konten lainnya. Panggilan wait juga memerlukan jawaban. Lihat [Jawab panggilan wait](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#answer-a-wait-call).

**Penyebab:** Sebuah panggilan dalam salah satu respons Claude tidak memiliki hasil dalam pesan tepat setelahnya atau memiliki konten lain sebelum hasilnya. Panggilan tersebut bisa berupa panggilan wait dalam respons terakhir.

## Hasil susulan

Sebagian besar [error di bagian Hasil](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors#results) juga berlaku untuk hasil susulan.

### `each tool_use must have a single result`

Temukan dua hasil untuk satu panggilan yang tidak memiliki respons dari Claude di antara keduanya di `messages`. Perbaikannya bergantung pada hasil yang lebih lama dari keduanya:

* **Itu adalah hasil running pertama dari panggilan:** Jika hasil yang lebih baru bersifat final, ganti kedua hasil tersebut dengan hasil yang lebih baru saja. Jika hasil yang lebih baru juga running, hapus hasil tersebut sebagai gantinya dan kirim output-nya setelah respons Claude berikutnya.
* **Itu adalah pembaruan progres:** Ganti kedua hasil tersebut dengan satu blok yang memiliki output dari keduanya dan `status` dari hasil yang lebih baru.
* **Itu adalah hasil final:** Buang hasil yang lebih baru. Panggilan tidak menerima hasil lagi setelah hasil finalnya.

[Setelah respons yang Anda hilangkan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-async-tool-calls#after-a-response-that-you-leave-out) di Mengelola panggilan alat asinkron memiliki detail lebih lanjut.

**Penyebab:** Dua hasil untuk satu panggilan tidak memiliki respons dari Claude di antara keduanya. Dua pembaruan progres berturut-turut dapat menyebabkan hal ini. Begitu pula respons yang Anda hilangkan karena kosong atau karena terpotong oleh `max_tokens`.

### `was sent after the call ended`

Buang hasil yang muncul setelah hasil final panggilan.

Claude tidak menerima output yang dibuang. Jika Claude masih memerlukannya, kembalikan dari panggilan alat berikutnya, misalnya, panggilan ke alat yang melaporkan status pekerjaan.

**Penyebab:** Panggilan memiliki hasil running lalu hasil final, dan hasil ini muncul setelah hasil final. Panggilan tidak menerima hasil lagi setelah hasil finalnya.

### ``unexpected `tool_use_id` found in `tool_result` blocks``

Cari di `messages` permintaan sebuah blok `tool_use` yang `id`-nya sama dengan `tool_use_id` hasil:

* **Anda menemukannya:** Hasil pertama panggilan tersebut bersifat final, sehingga panggilan tersebut tidak pernah asinkron, dan ini adalah hasil kedua untuknya. Hasil tanpa `status` bersifat final meskipun `content`-nya menyatakan bahwa pekerjaan baru saja dimulai. Buang hasil susulan tersebut. Untuk mengirim lebih dari satu hasil untuk suatu panggilan, jawab panggilan tersebut dengan hasil running terlebih dahulu.
* **Anda tidak menemukannya karena `tool_use_id` salah:** Perbaiki nilainya.
* **Anda tidak menemukannya karena thread pesan berisi panggilan tersebut:** Dalam pesan pertama permintaan continue, letakkan hasil susulan sebelum teks apa pun.
* **Anda tidak menemukannya karena pesan-pesan yang berisi panggilan tersebut sudah hilang:** Kembalikan pesan-pesan tersebut dari salinan Anda sendiri. Pesan-pesan tersebut harus mencakup panggilan dan hasil-hasilnya. Tanpa salinan, buang setiap hasil dari panggilan tersebut. Pesan bisa hilang, misalnya, saat Anda memangkas riwayat atau membuang pesan-pesan sebelum blok `compaction`. [Kirim hasil susulan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/make-tool-calls-async#send-a-late-result) menjelaskan apa yang harus dipertahankan.

[`was sent after the call ended`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tool-errors#was-sent-after-the-call-ended) menjelaskan bagaimana Claude tetap dapat memperoleh output dari hasil yang Anda buang.

**Penyebab:** Hasil tersebut bukan hasil pertama suatu panggilan, dan tidak ada panggilan asinkron di `messages` yang memiliki `tool_use_id`-nya.

### `` `tool_result` blocks must come before other content ``

Perbaikannya bergantung pada di mana konten lain tersebut berada:

* **Dalam pesan `user` yang sama dengan hasil susulan:** Pindahkan blok `tool_result` pesan tersebut ke depannya.
* **Dalam pesan `user` tersendiri tepat sebelum hasil susulan:** Pindahkan ke setelah hasil atau buang.

**Penyebab:** Konten lain, seperti teks atau gambar, muncul sebelum hasil susulan. API menggabungkan pesan `user` yang berurutan, sehingga konten dalam pesan sebelumnya juga dihitung.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Error Claude API" icon="info" href="https://platform.claude.com/docs/id/api/errors">
    Cari error yang tidak ada di halaman ini dan lihat error mana yang perlu dicoba ulang.
  </Card>
</CardGroup>
