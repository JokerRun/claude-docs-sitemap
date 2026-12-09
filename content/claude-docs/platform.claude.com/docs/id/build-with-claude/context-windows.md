---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/context-windows
fetched_at: 2026-12-09T02:13:11.405175Z
sha256: bf36c6ed30b88db0eb9f713e90e758a7e11796c19a0f6afc6750bc707124b8a5
---

---
title: Jendela konteks
url: https://platform.claude.com/docs/id/build-with-claude/context-windows
description: Pahami cara kerja jendela konteks, bagaimana pemikiran diperpanjang dan penggunaan alat diperhitungkan terhadapnya, dan cara mengelola konteks seiring percakapan bertambah panjang.
---

Seiring percakapan bertambah panjang, Anda pada akhirnya akan mendekati batas jendela konteks. Untuk percakapan yang berjalan lama dan alur kerja agentik, [compaction sisi server](https://platform.claude.com/docs/id/build-with-claude/compaction) adalah strategi utama untuk manajemen konteks.

## Cara kerja jendela konteks

“Context window” (jendela konteks) mengacu pada semua teks yang dapat direferensikan oleh model bahasa saat menghasilkan respons, termasuk respons itu sendiri. Ini berbeda dari korpus data besar tempat model bahasa dilatih, dan sebaliknya mewakili “memori kerja” untuk model. Jendela konteks yang lebih besar memungkinkan model menangani prompt yang lebih kompleks dan panjang, tetapi lebih banyak konteks tidak otomatis lebih baik. Seiring jumlah token bertambah, akurasi dan recall menurun, sebuah fenomena yang dikenal sebagai *context rot* (pembusukan konteks). Hal ini membuat kurasi isi konteks sama pentingnya dengan seberapa banyak ruang yang tersedia.

<Tip>
  Untuk informasi lebih lanjut tentang mengapa konteks panjang menurun kualitasnya dan cara merekayasa solusinya, lihat [Rekayasa konteks yang efektif](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents).
</Tip>

Diagram berikut mengilustrasikan perilaku jendela konteks standar untuk permintaan API<sup>1</sup>:

<Frame>
  ![Diagram giliran yang terakumulasi dalam "context window" (jendela konteks) hingga percakapan mendekati batas token](https://platform.claude.com/docs/id/images/context-window.svg)

  * 0 token
  * Jendela konteks dimulai kosong; blok setiap giliran mengisinya dari sini ke bawah
  * Giliran
    * Giliran 1
      * Input giliran 1
        * Pesan pengguna
      * Output giliran 1
        * Respons teks
      * Input dan output giliran 1 menjadi bagian dari input giliran 2
    * Giliran 2
      * Input giliran 2
        * Pesan pengguna
        * Respons teks
        * Pesan pengguna
      * Output giliran 2
        * Respons teks
      * Input dan output giliran 2 menjadi bagian dari input giliran 3
    * Giliran 3
      * Input giliran 3
        * Pesan pengguna
        * Respons teks
        * Pesan pengguna
        * Respons teks
        * Pesan pengguna
      * Output giliran 3
        * Respons teks
  * Jendela konteks
  * 1M (atau 200k) token
  * Batas jendela konteks memotong output giliran 3
</Frame>

*<sup>1</sup> Antarmuka chat seperti [claude.ai](https://claude.ai/) juga dapat mengelola jendela konteks secara bergulir dengan prinsip “first in, first out” (masuk pertama, keluar pertama).*

* **Akumulasi token progresif:** Seiring percakapan berlanjut melalui giliran-giliran, setiap pesan pengguna dan respons asisten terakumulasi dalam jendela konteks, dan giliran sebelumnya dipertahankan sepenuhnya.

* **Kapasitas jendela konteks:** Jendela konteks ([hingga 1M token, tergantung modelnya](https://platform.claude.com/docs/id/build-with-claude/context-windows#context-window-sizes-by-model)) menampung riwayat percakapan ditambah output baru yang dihasilkan Claude.

* **Alur input-output:** Setiap giliran terdiri dari:

  * **Fase input:** Berisi semua riwayat percakapan sebelumnya ditambah pesan pengguna saat ini
  * **Fase output:** Menghasilkan respons teks yang menjadi bagian dari input untuk giliran berikutnya

Semua yang ada dalam permintaan diperhitungkan terhadap jendela konteks: prompt sistem, setiap pesan dalam `messages` (termasuk hasil alat, gambar, dan dokumen), dan definisi alat Anda. Output yang dihasilkan Claude untuk giliran tersebut, termasuk pemikiran diperpanjangnya, juga diperhitungkan. Setiap respons melaporkan apa yang dikonsumsi permintaan dalam field `usage`-nya. Jika Anda menggunakan [caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching), jumlah input dibagi ke dalam `input_tokens`, `cache_read_input_tokens`, dan `cache_creation_input_tokens`, dan ketiganya diperhitungkan terhadap jendela. Untuk memperkirakan permintaan sebelum Anda mengirimnya, gunakan [API penghitungan token](https://platform.claude.com/docs/id/build-with-claude/token-counting).

## Ukuran jendela konteks berdasarkan model

Model-model berikut memiliki jendela konteks 1M token:

* Claude Fable 5.2, Claude Fable 5.1, dan Claude Fable 5
* Claude Mythos 5.2, Claude Mythos 5.1, Claude Mythos 5, dan [Claude Mythos Preview](https://anthropic.com/glasswing)
* Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, dan Claude Opus 4.6
* Claude Sonnet 5.5, Claude Sonnet 5, dan Claude Sonnet 4.6
* Claude Haiku 5.5

Model Claude lainnya memiliki jendela konteks 200k token.

Satu permintaan Messages API ke model dengan jendela konteks 1M token dapat menghasilkan hingga 128k token output (`max_tokens`).

Untuk setiap model dengan jendela konteks 1M token, 1M adalah nilai default: Anda tidak memerlukan header beta, dan permintaan konteks panjang ditagih dengan [harga standar](https://platform.claude.com/docs/id/about-claude/pricing#long-context-pricing), kecuali pada Claude Haiku 5.5, di mana prompt lebih dari 100.000 token dikenakan biaya lebih tinggi.

Satu permintaan dapat menyertakan hingga 600 gambar atau halaman PDF (100 untuk model dengan jendela konteks 200k token). Jika Anda mengirim banyak gambar atau dokumen besar, Anda mungkin mencapai [batas ukuran permintaan](https://platform.claude.com/docs/id/api/overview#request-size-limits) sebelum batas token.

Lihat tabel [Semua model](https://platform.claude.com/docs/id/models/overview#all-models) untuk ukuran jendela konteks dan batas output berdasarkan model.

## Jendela konteks dengan thinking

Dengan [thinking](https://platform.claude.com/docs/id/build-with-claude/thinking) (pemikiran), semua token input dan output, termasuk token thinking, diperhitungkan terhadap batas jendela konteks, dengan beberapa nuansa dalam situasi multi-giliran.

Token thinking adalah bagian dari parameter `max_tokens` Anda, ditagih sebagai token output, dan diperhitungkan terhadap batas laju. Dengan [adaptive thinking](https://platform.claude.com/docs/id/build-with-claude/thinking) (pemikiran adaptif), Claude menentukan alokasi pemikirannya secara dinamis, sehingga penggunaan token thinking bervariasi dari satu permintaan ke permintaan lainnya.

Apakah blok thinking dari giliran asisten sebelumnya tetap berada di jendela konteks bergantung pada modelnya.

API mempertahankan blok thinking sebelumnya secara default pada model-model berikut, di mana blok tersebut dihitung terhadap jendela konteks seperti token input lainnya:

* Claude Opus 4.5 dan model Opus yang lebih baru
* Claude Sonnet 4.6 dan model Sonnet yang lebih baru
* Claude Haiku 5.5
* Claude Fable 5.2, Claude Fable 5.1, dan Claude Fable 5
* Claude Mythos 5.2, Claude Mythos 5.1, Claude Mythos 5, dan Claude Mythos Preview

Pada model Opus dan Sonnet yang lebih lama serta semua model Haiku hingga Claude Haiku 4.5, API secara otomatis menghapus blok thinking sebelumnya dari riwayat percakapan saat Anda mengirimkannya kembali. Hal ini menghemat kapasitas token untuk konten percakapan. Untuk default per model, lihat [preservasi blok pemikiran berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-block-preservation-by-model). Untuk mengganti default ke arah mana pun, gunakan [pembersihan blok thinking](https://platform.claude.com/docs/id/build-with-claude/context-editing#thinking-block-clearing).

Diagram berikut menunjukkan bagaimana token dikelola saat thinking diaktifkan pada model yang menghapus blok thinking sebelumnya:

<Frame>
  ![Pemikiran pada model yang menghapus pemikiran sebelumnya: pemikiran setiap giliran dihasilkan tetapi tidak dibawa ke input giliran berikutnya](https://platform.claude.com/docs/id/images/context-window-thinking.svg)

  * 0 token
  * Jendela konteks dimulai kosong; blok setiap giliran mengisinya dari sini ke bawah
  * Giliran
    * Giliran 1
      * Input giliran 1
        * Sistem
        * Pesan pengguna
      * Output giliran 1
        * Pemikiran
        * Respons teks
      * Input dan respons teks giliran 1 menjadi bagian dari input giliran 2; blok pemikiran tidak
    * Giliran 2
      * Input giliran 2
        * Sistem
        * Pesan pengguna
        * Respons teks
        * Pesan pengguna
      * Output giliran 2
        * Pemikiran
        * Respons teks
      * Input dan respons teks giliran 2 menjadi bagian dari input giliran 3; blok pemikiran tidak
    * Giliran 3
      * Input giliran 3
        * Sistem
        * Pesan pengguna
        * Respons teks
        * Pesan pengguna
        * Respons teks
        * Pesan pengguna
      * Output giliran 3
        * Pemikiran
        * Respons teks
  * Jendela konteks
  * 1M (atau 200k) token
  * Batas jendela konteks memotong output giliran 3
</Frame>

* **Penghapusan blok thinking:** Pada model yang menghapus blok thinking sebelumnya, blok thinking (ditampilkan dalam warna abu-abu gelap) dihasilkan selama fase output setiap giliran tetapi tidak dibawa ke depan sebagai token input untuk giliran berikutnya. Anda tidak perlu menghapus blok thinking sendiri: jika Anda mengirimkannya kembali, Claude API menghapusnya secara otomatis.
* **Penagihan:** Token thinking ditagih sebagai token output satu kali, saat dihasilkan. Pada model yang mempertahankan blok thinking sebelumnya, blok yang dipertahankan kemudian menjadi bagian dari input permintaan berikutnya dan ditagih sebagai token input, seperti riwayat percakapan lainnya.

<Note>
  Anda dapat membaca lebih lanjut tentang jendela konteks dan thinking dalam panduan [Pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking).
</Note>

## Jendela konteks dengan thinking dan penggunaan alat

Diagram berikut mengilustrasikan bagaimana token dikelola saat Anda menggabungkan thinking dengan “tool use” (penggunaan alat) pada model yang menghapus blok thinking sebelumnya:

<Frame>
  ![Pemikiran dengan alat pada model yang menghapus pemikiran sebelumnya: pemikiran tetap bersama hasil alatnya hingga giliran pengguna berikutnya](https://platform.claude.com/docs/id/images/context-window-thinking-tools.svg)

  * 0 token
  * Jendela konteks dimulai kosong; blok setiap giliran mengisinya dari sini ke bawah
  * Giliran
    * Giliran 1
      * Input giliran 1
        * Alat
        * Pesan pengguna
      * Output giliran 1
        * Pemikiran
        * Respons teks
        * Penggunaan alat
      * Input dan output giliran 1, termasuk blok pemikiran, menjadi bagian dari input giliran 2
    * Giliran 2
      * Input giliran 2
        * Alat
        * Pesan pengguna
        * Pemikiran
        * Respons teks
        * Penggunaan alat
        * Hasil alat
      * Output giliran 2
        * Respons teks
      * Input dan output giliran 2, tanpa blok pemikiran, menjadi bagian dari input giliran 3
    * Giliran 3
      * Input giliran 3
        * Alat
        * Pesan pengguna
        * Respons teks
        * Penggunaan alat
        * Hasil alat
        * Respons teks
        * Pesan pengguna
      * Output giliran 3
        * Pemikiran
        * Terpotong: tidak ada respons teks
  * Jendela konteks 1M (atau 200k) token
  * Batas jendela konteks memotong output giliran 3 selama blok pemikirannya
</Frame>

<Steps>
  <Step title="Arsitektur giliran pertama">
    * **Komponen input:** Konfigurasi alat dan pesan pengguna
    * **Komponen output:** Thinking + respons teks + permintaan penggunaan alat
    * **Perhitungan token:** Semua komponen input dan output diperhitungkan terhadap jendela konteks, dan semua komponen output ditagih sebagai token output.
  </Step>

  <Step title="Penanganan hasil alat (giliran 2)">
    * **Komponen input:** Setiap blok pada giliran pertama dan `tool_result`. Kembalikan blok thinking bersama hasil alat yang bersesuaian.
    * **Komponen output:** Setelah hasil alat dikirimkan kembali ke Claude, Claude merespons hanya dengan teks (tanpa thinking tambahan hingga pesan `user` berikutnya, kecuali [pemikiran berselang](https://platform.claude.com/docs/id/build-with-claude/thinking#interleaved-thinking) diaktifkan).
    * **Perhitungan token:** Semua komponen input dan output diperhitungkan terhadap jendela konteks, dan semua komponen output ditagih sebagai token output.
  </Step>

  <Step title="Giliran pengguna baru (giliran 3)">
    * **Komponen input:** Semua input dan output dari giliran sebelumnya dibawa ke depan. Blok thinking dari siklus penggunaan alat yang telah selesai tidak lagi harus tetap berada dalam konteks: pada model yang menghapus blok thinking sebelumnya, API secara otomatis tidak menyertakannya saat Anda mengirimkannya kembali, dan pada model yang mempertahankan blok thinking sebelumnya, blok tersebut tetap ada kecuali Anda membersihkannya dengan [pembersihan blok thinking](https://platform.claude.com/docs/id/build-with-claude/context-editing#thinking-block-clearing). Di sini juga Anda menambahkan giliran `user` berikutnya.
    * **Komponen output:** Karena ada giliran `user` baru di luar siklus penggunaan alat, Claude menghasilkan blok thinking baru dan melanjutkan dari sana.
    * **Perhitungan token:** Pada model yang menghapus blok thinking sebelumnya, token thinking sebelumnya tidak lagi diperhitungkan terhadap jendela konteks. Semua blok sebelumnya yang lain masih diperhitungkan terhadap jendela konteks, begitu pula blok thinking pada giliran `assistant` saat ini.
  </Step>
</Steps>

* **Pertimbangan untuk penggunaan alat dengan thinking:**

  * Saat Anda mengirim hasil alat, sertakan seluruh blok thinking yang tidak dimodifikasi yang menyertai permintaan alat tersebut, termasuk signature-nya.
  * API menggunakan signature kriptografis untuk memverifikasi keaslian blok thinking.

<Note>
  [Pemikiran berselang](https://platform.claude.com/docs/id/build-with-claude/thinking#interleaved-thinking) memungkinkan Claude berpikir di antara pemanggilan alat, termasuk setelah menerima hasil alat. Fitur ini otomatis ketika permintaan menggunakan pemikiran adaptif. Dengan pemikiran diperpanjang manual, dukungannya bergantung pada model: lihat [Pemikiran berselang-seling dalam mode manual](https://platform.claude.com/docs/id/build-with-claude/extended-thinking#interleaved-thinking).
</Note>

Untuk informasi lebih lanjut tentang menggunakan alat dengan thinking, lihat [Thinking dengan penggunaan alat](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-with-tool-use).

Untuk mengurangi konteks yang dikonsumsi oleh definisi alat itu sendiri, lihat [Mengelola konteks alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/manage-tool-context), atau tunda definisi alat dengan [alat pencarian alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-search-tool).

## Kesadaran konteks

Hanya Claude Sonnet 4.5 dan Claude Haiku 4.5 yang memiliki **“context awareness” (kesadaran konteks):** model-model ini melacak sisa jendela konteks mereka sepanjang percakapan. Hal ini memungkinkan model mengelola tugas yang berjalan lama berdasarkan ruang yang tersisa alih-alih menebak berapa banyak token yang tersisa. Kesadaran konteks bersifat otomatis: tidak ada yang perlu Anda aktifkan, dan Anda tidak pernah mengirimkan sendiri tag yang ditampilkan di bagian ini. API yang menyisipkannya.

Tidak ada model lain yang menerima tag ini. Untuk memberi model anggaran yang eksplisit, gunakan [anggaran tugas](https://platform.claude.com/docs/id/build-with-claude/task-budgets) pada [model yang mendukungnya](https://platform.claude.com/docs/id/build-with-claude/task-budgets#feature-support). Anggaran tugas tersedia dalam beta.

Claude Sonnet 4.5 telah dipensiunkan di [platform yang dioperasikan Anthropic](https://platform.claude.com/docs/id/about-claude/model-deprecations#overview). Untuk tanggal pensiun dan pengganti yang direkomendasikan, lihat [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations#2026-09-30-claude-sonnet-4-5-model). [Platform yang dioperasikan mitra](https://platform.claude.com/docs/id/about-claude/model-deprecations#overview) menetapkan jadwal pensiun mereka sendiri.

### Cara kerjanya

Dalam prompt sistem setiap permintaan, API memberi Claude total jendela konteksnya:

```xml
<budget:token_budget>200000</budget:token_budget>
```

Anggaran token ini sesuai dengan jendela konteks yang tersedia untuk permintaan Anda: 200k token pada kedua model.

Setelah setiap pemanggilan alat, API memberi Claude pembaruan tentang kapasitas yang tersisa:

```xml
<system_warning>Token usage: 35000/200000; 165000 remaining</system_warning>
```

Token gambar termasuk dalam anggaran ini.

<Tip>
  Untuk agen yang mencakup beberapa sesi, rancang artefak state Anda agar pemulihan konteks berlangsung cepat saat sesi baru dimulai. [Pola multisesi alat memori](https://platform.claude.com/docs/id/agents-and-tools/tool-use/memory-tool#multisession-software-development-pattern) menjelaskan pendekatan konkret langkah demi langkah. Lihat juga [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents).
</Tip>

Untuk panduan prompting tentang penggunaan kesadaran konteks, lihat [Praktik terbaik prompting](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices#context-awareness-and-multiwindow-workflows).

## Mengelola konteks dengan compaction

Jika percakapan Anda secara rutin mendekati batas jendela konteks, gunakan [compaction sisi server](https://platform.claude.com/docs/id/build-with-claude/compaction). “Compaction” (pemadatan) secara otomatis merangkum bagian-bagian awal percakapan di server, sehingga percakapan dapat berlanjut melampaui batas jendela konteks. Fitur ini tersedia dalam beta untuk model Claude 4.6 dan yang lebih baru serta [Claude Mythos Preview](https://anthropic.com/glasswing).

Untuk kebutuhan yang lebih khusus, [pengeditan konteks](https://platform.claude.com/docs/id/build-with-claude/context-editing) menawarkan strategi tambahan:

* **Pembersihan hasil alat:** Bersihkan hasil alat lama dalam alur kerja agentik
* **Pembersihan blok thinking:** Kelola blok thinking dari giliran sebelumnya

Prefiks prompt yang di-cache tetap menempati jendela konteks: [caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) mengubah berapa yang Anda bayar untuk token tersebut, bukan apakah token tersebut diperhitungkan.

## Perilaku overflow jendela konteks

Jika input saja sudah melebihi jendela konteks model, API mengembalikan 400 `invalid_request_error` (“prompt is too long”) pada setiap model.

Pada model Claude 4.5 dan yang lebih baru, jika token input ditambah `max_tokens` melebihi ukuran jendela konteks, API menerima permintaan tersebut. Jika generasi kemudian mencapai batas jendela konteks, generasi berhenti dengan `stop_reason: "model_context_window_exceeded"`. Pada model yang lebih lama, API mengembalikan [error validasi](https://platform.claude.com/docs/id/api/errors) sebagai gantinya. Untuk ikut serta dalam perilaku `model_context_window_exceeded` pada model-model tersebut, gunakan header beta `model-context-window-exceeded-2025-08-26`. Lihat [Alasan berhenti dan fallback](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons) untuk detailnya.

Untuk tetap berada dalam batas jendela konteks, gunakan [API penghitungan token](https://platform.claude.com/docs/id/build-with-claude/token-counting) untuk memperkirakan penggunaan token sebelum mengirim pesan ke Claude.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Compaction" icon="stack" href="https://platform.claude.com/docs/id/build-with-claude/compaction">
    Compaction konteks sisi server untuk mengelola percakapan panjang yang mendekati batas jendela konteks.
  </Card>

  <Card title="Pengeditan konteks" icon="edit" href="https://platform.claude.com/docs/id/build-with-claude/context-editing">
    Kelola konteks percakapan secara otomatis seiring pertumbuhannya dengan pengeditan konteks.
  </Card>

  <Card title="Tabel Semua model" icon="scales" href="https://platform.claude.com/docs/id/models/overview#all-models">
    Lihat tabel Semua model untuk daftar ukuran jendela konteks dan harga token input/output berdasarkan model.
  </Card>

  <Card title="Pemikiran" icon="settings" href="https://platform.claude.com/docs/id/build-with-claude/thinking">
    Berikan Claude penalaran yang ditingkatkan untuk tugas kompleks dan kendalikan bagaimana konten thinking dikembalikan.
  </Card>
</CardGroup>
