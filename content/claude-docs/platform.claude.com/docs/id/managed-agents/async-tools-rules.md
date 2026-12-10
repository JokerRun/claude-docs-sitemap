---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/async-tools-rules
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: e7eac326e03c3933a1e62defa3ee0602521a41310c8286ebd45c1f198b3705e7
---

---
title: Aturan skrip dan thread untuk alat asinkron
url: https://platform.claude.com/docs/id/managed-agents/async-tools-rules
description: Pelajari cara kerja skrip, perintah shell, status thread, panggilan yang ditutup, dan penghentian dalam sesi dengan alat asinkron.
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

Halaman ini mencantumkan aturan untuk skrip, panggilannya, dan thread dalam sesi dengan [alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools). Untuk arti “terbuka”, “penghentian”, dan “menunggu Anda”, lihat [istilah alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools#terms).

## Cara skrip berjalan

Aturan berikut berlaku untuk skrip dan panggilannya:

* Skrip menjangkau file, jaringan, dan kredensial hanya melalui panggilan.
* Jika agen memanggil salah satu alatnya di luar skrip, panggilan tersebut tidak berjalan dan tidak memiliki event, dan agen mendapatkan error. Hal yang sama berlaku ketika agen atau skrip memanggil alat yang tidak dimiliki sesi, seperti alat yang telah Anda hapus. Panggilan ke alat dari [server MCP yang tidak dapat digunakan API](https://platform.claude.com/docs/id/managed-agents/mcp-connector#handle-connection-and-authentication-failures) juga gagal, tetapi panggilan tersebut dapat memiliki event.
* Agen menunggu setelah setiap respons yang hanya memulai skrip atau yang tidak menggunakan alat. Penantian berakhir ketika sebuah skrip memberikan output, sebuah skrip berakhir, atau sebuah pesan tiba. Penantian juga dapat berakhir ketika sebuah panggilan menjadi [MCP Task](https://platform.claude.com/docs/id/managed-agents/async-tools-features#mcp-tasks).
* Pesan dapat datang dari Anda atau dari dalam sesi. Pesan dari dalam sesi adalah balasan subagen, tindak lanjut dari thread utama, atau pemberitahuan bahwa eksekusi workflow telah berakhir.
* Agen langsung melanjutkan jika respons yang memulai skrip terpotong atau sebuah skrip gagal dimulai.
* Alat asinkron tidak mengubah nilai batas apa pun, kecuali batas waktu untuk panggilan yang menjadi [MCP Task](https://platform.claude.com/docs/id/managed-agents/async-tools-features#mcp-tasks). Batas pada output skrip dan pada hasil panggilannya dihitung sepanjang seluruh masa hidup skrip.
* Panggilan tetap memiliki batas waktunya: sekitar 5 menit untuk `bash` dan sekitar 4 menit untuk alat MCP (sekitar 5 menit jika server MCP terus melakukan streaming responsnya). Dalam versi terbaru SDK, batasnya adalah 325 detik untuk alat lain yang dijalankan oleh [`EnvironmentWorker`](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-reference#environment-worker) atau tool runner sesi. Panggilan alat kustom yang dijawab oleh kode Anda tanpa menggunakan satu pun dari kedua helper tersebut tidak memiliki batas waktu sendiri.
* Server dapat menunda sebuah panggilan selagi panggilan lain berjalan atau menunggu Anda. Server juga dapat menundanya selagi agen merespons, melihat daftar skrip thread, atau mengakhiri salah satunya.
* Server dapat menjeda skrip selagi agen memiliki banyak output yang belum dibaca.
* Server membatasi total memori yang digunakan oleh skrip-skrip terbuka sebuah thread. Setiap skrip, datanya, dan panggilan terbukanya dihitung terhadap batas tersebut. Batas dapat lebih rendah selagi thread atau sesi lain menggunakan banyak memori. Setelah melewati batas, server mengakhiri satu atau lebih skrip dan [menutup panggilan terbukanya](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-the-server-closes-a-call), dan agen mendapatkan error. Skrip yang diakhiri mungkin bukan skrip yang melewati batas.
* Saat “rate limit” (batas laju) untuk sesi organisasi Anda tercapai, server mencoba ulang panggilan skrip nanti. Thread tidak melakukan hal lain sampai saat itu.

## Perintah shell

Panggilan dapat berjalan pada waktu yang sama, bahkan ketika panggilan-panggilan tersebut mengubah file yang sama. API tidak menjamin bahwa dua panggilan mana pun akan tumpang tindih.

Dalam [lingkungan cloud](https://platform.claude.com/docs/id/managed-agents/cloud-sandboxes-reference), semua skrip sebuah thread berbagi shell thread tersebut:

* **Urutan:** Server dapat menunda panggilan `bash` sampai panggilan `bash` thread yang sedang berjalan berakhir, bahkan ketika skrip lain yang membuat panggilan tersebut. Panggilan yang menunggu konfirmasi Anda tidak menahan shell, sehingga panggilan yang lebih belakangan dapat berjalan lebih dulu.
* **Status bersama:** Direktori kerja dan variabel lingkungan dapat terbawa dari satu panggilan ke panggilan berikutnya, bahkan antarskrip. Shell dapat dimulai ulang kapan saja, jadi jangan mengandalkan direktori kerja dan variabel lingkungan tersebut.
* **Proses latar belakang:** Proses yang ditinggalkan sebuah panggilan di latar belakang tidak mempertahankan thread dalam status `running`, dan proses tersebut dapat bertahan melewati timeout panggilan atau interupsi. Proses tersebut dapat berhenti ketika sandbox tidak menerima panggilan selama beberapa menit, bahkan selagi sebuah skrip terbuka.
* **Skrip yang diakhiri agen:** Server juga mengakhiri perintah skrip yang sedang berjalan dan proses latar belakang yang dimulai perintah tersebut. Perintah tidak dapat melakukan pembersihan, sehingga dapat meninggalkan lock atau file yang baru sebagian ditulis. Hal yang sama terjadi ketika server mengakhiri skrip pada [batas memori](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#how-scripts-run).

Dalam [sandbox yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes), beberapa panggilan `bash` dapat terbuka pada waktu yang sama, dan worker menentukan shell mana yang menjalankan masing-masing panggilan.

## Kapan sesi menjadi idle

Alat asinkron tidak menambahkan status, alasan berhenti, atau jenis event. Alat asinkron mengubah titik-titik di mana status thread berubah. Sesi menjadi idle hanya ketika tidak ada thread yang `running`.

| Status thread | Kapan |
| ----- | ----- |
| Tetap `running` | Agen merespons, skrip melakukan komputasi, atau server menjalankan panggilan. Ini berlaku bahkan ketika panggilan lain menunggu Anda. |
| Menjadi idle dengan `requires_action` | Sebuah panggilan menunggu Anda, dan tidak ada hal lain yang dapat berlanjut tanpa jawaban. Array `stop_reason.event_ids` menyebutkan setiap panggilan yang menunggu Anda pada saat itu. |
| Berubah dari `requires_action` menjadi `running` | Anda menjawab panggilan terakhir yang menunggu Anda. Input lain dapat melakukannya lebih cepat. |
| Menjadi idle dengan `end_turn` | Agen menunggu tanpa skrip yang terbuka dan tidak ada yang tersisa untuk dibaca, atau Anda menginterupsinya. |
| Menjadi idle setelah penghentian, seperti anggaran | Lihat [Bagaimana thread menjadi idle setelah penghentian](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#how-a-thread-goes-idle-after-a-stop). |

Sebuah jawaban dapat mengubah thread dari `requires_action` menjadi `running` bahkan selagi panggilan lain menunggu Anda. Begitu pula pesan yang diterima, pesan dari dalam sesi, atau pembaruan yang [menghapus alat yang digunakan oleh panggilan yang sedang menunggu](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-the-server-closes-a-call). Thread dapat menjadi idle lagi tanpa respons dari agen.

Sebuah giliran dapat mencakup beberapa pesan. Kecuali jika sebuah penghentian mengakhirinya, giliran berlangsung sampai tidak ada skrip yang terbuka. Sampai giliran berakhir, pesan yang dibaca agen melanjutkan giliran tersebut, sehingga batas pada giliran terus dihitung di seluruh pesan.

## Jika server menutup panggilan

Server menutup panggilan dengan menulis hasil dengan `is_error` (java, php: `isError`; csharp, go: `IsError`) diatur ke `true`. Jenis event hasil bergantung pada panggilannya:

| Panggilan | Event hasil |
| ----- | ----- |
| Panggilan ke salah satu alat kustom agen | `user.custom_tool_result` |
| Panggilan alat MCP | `agent.mcp_tool_result` |
| Panggilan alat bawaan | `agent.tool_result` |

Server menutup panggilan terbuka skrip ketika mengakhiri skrip tersebut, bahkan panggilan yang menunggu Anda. Server mengakhiri skrip dalam kasus seperti berikut:

* Anda menginterupsi agen.
* Agen mengakhiri skrip.
* Server tidak dapat melanjutkan skrip.
* Skrip-skrip terbuka thread melewati [batas memorinya](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#how-scripts-run).
* Sesi telah mencapai anggarannya, dan salah satu [aturan pada batas tersebut](https://platform.claude.com/docs/id/managed-agents/async-tools-features#session-budgets) mengakhiri skrip.
* [Error mengakhiri skrip](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-an-error-ends-the-scripts), atau penghentian selain anggaran [menggagalkan thread eksekusi workflow](https://platform.claude.com/docs/id/managed-agents/async-tools-features#subagents-workflow-runs-and-advisors).

Pada thread utama, Anda dapat [memperbarui alat agen](https://platform.claude.com/docs/id/managed-agents/session-operations#updating-the-agent-configuration) dan menghapus alat yang digunakan oleh panggilan yang menunggu Anda. Server kemudian menutup panggilan tersebut, dan skripnya mendapatkan error lalu berlanjut, sehingga sesi dapat menjadi `running` tanpa event dari Anda. Penutupan dapat menunggu sampai thread berjalan lagi, misalnya setelah `user.message` Anda berikutnya. Selama waktu itu, konfirmasi tidak mengizinkan panggilan tersebut.

Jawaban untuk panggilan yang sudah ditutup tidak berpengaruh pada panggilan tersebut. Thread masih dapat menjadi `running` lalu idle lagi.

Dalam sandbox yang di-host sendiri, worker masih dapat menjalankan panggilan yang telah ditutup server, misalnya ketika worker tersebut berikutnya mengklaim sesi. Jangan mengandalkan panggilan yang ditutup untuk mencegah suatu tindakan di sana.

## Jika sebuah giliran berhenti saat skrip terbuka

Setelah sebagian besar penghentian, skrip agen tetap terbuka. Skrip tersebut berlanjut tanpa batas waktu, dan thread tetap `running` selama skrip tersebut bekerja, sehingga runtime bertambah. Untuk mengakhiri skrip tersebut, [interupsi agen](https://platform.claude.com/docs/id/managed-agents/async-tools-manage#interrupt-the-agent). Saat anggaran tercapai, server [mengakhiri sendiri sebagian skrip](https://platform.claude.com/docs/id/managed-agents/async-tools-features#session-budgets).

Tabel berikut menunjukkan apa yang dilakukan setiap penghentian pada thread utama. Error `exhausted` adalah event `session.error` yang `retry_status` (java, php: `retryStatus`; csharp, go: `RetryStatus`)-nya memiliki tipe `exhausted`. [Sebagian dari error ini mengakhiri skrip](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-an-error-ends-the-scripts) dan bukan merupakan penghentian.

| Penghentian | Panggilan baru | Pesan Anda berikutnya |
| ----- | ----- | ----- |
| Anggaran | Gagal | Mendapatkan error 400 |
| Penolakan | Gagal | Membiarkan skrip tetap terbuka |
| `billing_error` | Dapat berjalan | Membiarkan skrip tetap terbuka |
| Batas penggunaan alat atau batas compaction | Dapat berjalan | Membiarkan skrip tetap terbuka |
| Error `exhausted` lain dari permintaan model | Dapat berjalan | Membiarkan skrip tetap terbuka |
| Error `exhausted` lain dari luar permintaan model | Dapat berjalan | Mengakhiri skrip |

Aturan berikut juga berlaku setelah penghentian:

* **Batas penggunaan alat dan batas compaction:** Error-nya adalah `tool_use_limit_reached_error` dan `compaction_limit_reached_error`.
* **Panggilan baru yang gagal:** Panggilan tersebut tidak memiliki event. Setelah penolakan, panggilan tersebut gagal sampai agen memberikan respons yang bukan penolakan.
* **Panggilan baru setelah `billing_error`:** [Kebijakan izin](https://platform.claude.com/docs/id/managed-agents/permission-policies) `auto` dapat menolak panggilan karena error tersebut.
* **Pesan yang membiarkan skrip tetap terbuka:** Agen dapat membacanya sebelum skrip berakhir.
* **Pesan saat anggaran tercapai:** Pesan yang diterima API tepat sebelum batas tercapai akan menunggu setidaknya sampai Anda menaikkan atau menghapus anggaran.
* **Pesan selagi workspace tidak mengizinkan geografi inferensi sesi:** API [menolak pesan tersebut](https://platform.claude.com/docs/id/managed-agents/async-tools-errors#while-you-send-a-message).
* **Pesan yang mengakhiri skrip:** Pesan tersebut melakukannya hanya jika datang sebelum thread menjadi idle. Skrip yang hanya menunggu Anda tetap terbuka. Aturan ini tidak berlaku untuk error yang datang [saat thread mulai berjalan lagi](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-an-error-comes-as-a-thread-starts-to-run-again).
* **Thread subagen:** Setelah penghentian apa pun selain anggaran, pesan berikutnya ke thread tersebut mengakhiri skrip. Ketentuan untuk pesan yang mengakhiri skrip juga berlaku di sini.
* **Thread eksekusi workflow:** Lihat [aturan untuk thread sebuah eksekusi](https://platform.claude.com/docs/id/managed-agents/async-tools-features#subagents-workflow-runs-and-advisors).

### Bagaimana thread menjadi idle setelah penghentian

Jika tidak ada pesan yang datang, thread menjadi idle setelah setiap skrip telah berakhir atau memerlukan jawaban. Pengecualiannya adalah error yang datang [saat thread mulai berjalan lagi](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-an-error-comes-as-a-thread-starts-to-run-again).

Jika tidak ada skrip yang terbuka, event idle memiliki alasan penghentian itu sendiri, seperti `budget_reached` atau `retries_exhausted`. Setelah penolakan, event idle dapat memiliki `end_turn`, dan `stop_details` (java, php: `stopDetails`; csharp, go: `StopDetails`) dalam hal ini melaporkan penolakan hanya jika penolakan tersebut memberikan kategori atau penjelasan. Jika sebuah panggilan menunggu Anda, event idle memiliki `requires_action` sebagai gantinya:

* **Saat anggaran tercapai:** Setelah jawaban Anda, skrip berlanjut atau [server mengakhirinya](https://platform.claude.com/docs/id/managed-agents/async-tools-features#session-budgets). `budget_reached` menyusul setelah tidak ada skrip yang terbuka.
* **Pada penghentian lainnya:** Tidak ada event idle berikutnya yang memiliki alasan penghentian itu sendiri, dan thread subagen tidak diterminasi. Agen dapat melanjutkan setelah jawaban atau pesan Anda.

Setelah penghentian selain anggaran, server masih dapat menjeda skrip karena agen memiliki banyak output yang belum dibaca. Kecuali jika ada panggilan yang menunggu Anda, thread utama kemudian tetap `running` sampai Anda mengirim pesan atau interupsi. Jika Anda tidak mengirim pesan maupun interupsi selama beberapa jam, server mengirim event `session.error` dan thread menjadi idle dengan `retries_exhausted`. Pada thread subagen, server mengakhiri skrip yang dijeda sebagai gantinya. Server melakukan hal yang sama pada thread utama setelah penghentian di mana sebuah [pesan mengakhiri skrip](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-a-turn-stops-while-scripts-are-open). Untuk skrip yang sedang dijeda saat anggaran tercapai, lihat [Anggaran sesi dengan alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools-features#session-budgets).

Hanya event idle yang melaporkan penolakan, sehingga tidak ada yang melaporkannya selagi skrip bekerja. Jika agen membaca pesan terlebih dahulu, tidak ada event yang melaporkan penolakan tersebut.

Setelah penolakan, event idle `requires_action` melaporkan penolakan di `stop_details` (java, php: `stopDetails`; csharp, go: `StopDetails`), bahkan ketika penolakan tersebut tidak memberikan kategori atau penjelasan. Event idle berikutnya dapat mengulanginya sampai permintaan model berikutnya, jadi jangan hitung setiap event sebagai penolakan baru.

### Jika error datang saat thread mulai berjalan lagi

Pada thread utama, sebuah [pesan mengakhiri skrip](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-a-turn-stops-while-scripts-are-open) pada satu jenis penghentian, yaitu yang terakhir dalam tabel penghentian. Jenis penghentian tersebut juga dapat datang saat server mulai menjalankan thread apa pun lagi. Itu bisa terjadi tepat setelah jawaban atau pesan Anda. Thread kemudian menjadi idle dengan salah satu cara berikut:

* **Pada `requires_action` dengan panggilan yang masih menunggu Anda:** Event idle memiliki `requires_action` lagi, dan skrip tetap terbuka. Pesan atau jawaban yang Anda kirim tetap belum dibaca sampai thread mendapatkan input berikutnya.
* **Setelah Anda menjawab panggilan terakhir yang menunggu Anda atau setelah server melanjutkan pekerjaannya pada thread yang `running`:** Event idle memiliki `retries_exhausted`, meskipun skrip terbuka. Server mengakhiri semua skrip tersebut ketika thread berjalan lagi, bahkan yang menunggu Anda.

## Jika error mengakhiri skrip

Beberapa error bukan penghentian. Pada error seperti berikut, server mengakhiri skrip thread tersebut dan menutup panggilannya:

* Event `session.error` yang mengakhiri giliran karena pemeriksaan keamanan oleh Anthropic
* Error `exhausted` yang terjadi karena thread tidak diizinkan untuk berjalan atau menggunakan modelnya
* Pada thread subagen, error `exhausted` yang terjadi karena Messages API tidak dapat menerima gambar, dokumen, URL, atau file

Pada thread utama, error tentang gambar, dokumen, URL, atau file adalah penghentian. Begitu pula [dua penyebab `model_request_failed_error`](https://platform.claude.com/docs/id/managed-agents/async-tools-errors#while-the-session-runs) yang dicantumkan halaman error, karena masing-masing adalah error `exhausted` dari permintaan model.
