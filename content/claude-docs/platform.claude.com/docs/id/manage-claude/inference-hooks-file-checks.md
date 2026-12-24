---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/inference-hooks-file-checks
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: c9538c4938054711bb829f5278de50e93915848ba361355ecf21dd3df00ffc74
---

---
title: Pemeriksaan file (beta)
url: https://platform.claude.com/docs/id/manage-claude/inference-hooks-file-checks
description: Periksa file yang diunggah anggota di claude.ai dengan server keamanan AI Anda sebelum file tersebut disimpan.
---

Pemeriksaan file mengirimkan detail file yang diunggah anggota di claude.ai ke server keamanan AI Anda. Server Anda dapat mengizinkan atau menolak unggahan tersebut sebelum file disimpan atau mencapai Claude. Permintaan tersebut, yang disebut frame file, memuat hal-hal berikut:

* Metadata dan label sensitivitas file tersebut, serta kontennya hanya jika **Send file content** aktif
* ID anggota, alamat email, dan [nama grup](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#user-groups), masing-masing jika tersedia
* Aplikasi yang digunakan anggota, dan ID percakapan jika aplikasi mengirimkannya

Pemeriksaan file tersedia dalam versi beta untuk organisasi Claude Enterprise, dan beberapa organisasi, seperti yang memiliki paket Enterprise yang siap HIPAA, tidak dapat menggunakannya; lihat [Memilih apa yang diperiksa](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#choose-what-to-check).

Tim keamanan dapat memeriksa label MIP tanpa memeriksa seluruh file. Lihat [Memeriksa label sensitivitas Microsoft Purview (label MIP) tanpa konten file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#check-labels-only).

## Cara kerja pemeriksaan file

Dengan **Check files** dan **Terapkan keputusan** aktif, di luar mode bayangan dan di dalam persentase peluncuran, unggahan yang dicakup melalui langkah-langkah berikut:

1. Anggota melampirkan file di claude.ai.
2. Jika file melebihi [batas ukuran](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#choose-what-to-check) organisasi Anda, Anthropic menolaknya secara default. Tidak ada frame file yang dikirim.
3. Anthropic membaca [label sensitivitas](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#check-labels-only) file tersebut.
4. Anthropic mengirimkan [frame file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-endpoint#the-file-frame) ke server keamanan AI Anda. Frame tersebut memuat seluruh file hanya jika **Send file content** aktif. Unggahan menunggu.
5. Server Anda mengembalikan putusan dalam **File verdict timeout (ms)** yang Anda atur.
6. Pada `allow`, file diteruskan seperti biasa. Pada `deny`, unggahan tersebut ditolak: Anthropic tidak menyimpan file tersebut atau meneruskan unggahan tersebut ke Claude.

```mermaid
---
config:
  flowchart:
    nodeSpacing: 20
    rankSpacing: 22
    wrappingWidth: 100
    padding: 10
---
flowchart LR
  accTitle: How a file check works
  accDescr: A member attaches a file. A file over the size limit gets no check and is refused by default. Otherwise, Anthropic reads its labels and sends a file frame to your server, which returns a verdict that allows or denies the upload.
  s1["1. A member attaches a file"] --> s2["2. Anthropic checks the size limit"]
  s2 --> s3["3. Anthropic reads the labels"]
  s3 --> s4["4. Anthropic sends a file frame, with content only if configured"]
  s4 --> s5["5. Your server returns a verdict"]
  s5 --> s6["6. Allow: proceeds. Deny: refused"]
  s2 --> refused["Over the limit: refused by default, no file frame sent"]
```

Langkah-langkah ini menunjukkan apa yang terjadi ketika server Anda menjawab. Jika server tidak menjawab, **Penanganan kegagalan** menentukan apa yang terjadi; lihat [Menyiapkan Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#set-up-inference-hooks). Pemeriksaan file menggunakan endpoint, signing secret, dan pengaturan **Penanganan kegagalan** yang sama dengan pemeriksaan prompt. [Mode bayangan](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#shadow-mode), persentase peluncuran, dan **Limit by role** juga berlaku untuknya.

Ketika file ditolak, anggota biasanya melihat pesan, dan file tersebut tidak dikirim. Mereka mungkin perlu menghapusnya sebelum dapat mengirim apa yang telah mereka ketik. Setelah penolakan, pesannya biasanya berupa `deny_reason` dari server Anda diikuti oleh [pesan kustom untuk prompt yang diblokir](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#custom-blocked-prompt-message). Beberapa layar dan versi aplikasi yang lebih lama dapat menampilkan kesalahan umum atau tidak menampilkan teks sama sekali.

Beri tahu anggota Anda bahwa detail file dikirim ke server Anda ketika mereka melampirkannya, bukan ketika mereka mengirim pesan.

## Apa yang dicakup pemeriksaan file

Pemeriksaan file mencakup unggahan berikut, termasuk di Claude Desktop dan aplikasi seluler, kecuali kasus-kasus di bawah [Apa yang tidak dicakup pemeriksaan file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-file-checks#what-a-file-check-doesnt-cover):

* File yang dilampirkan anggota dalam chat, termasuk chat di [pengalaman Claude terpadu](https://support.claude.com/en/articles/17444462-set-up-and-manage-the-new-unified-claude-experience-for-your-enterprise-organization), atau dalam proyek. File teks biasa atau file kode yang dibaca sendiri oleh aplikasi merupakan pengecualian. Untuk versi baru proyek, lihat bagian berikutnya.
* File yang dilampirkan anggota dari konektor dan disimpan sebagai file, seperti gambar.
* Dokumen proyek yang disimpan anggota, atau yang ditulis oleh Claude Code atau Cowork di komputer anggota selama masuk dengan akun anggota tersebut.
* File, seperti spreadsheet, yang disimpan Claude ke proyek dari lingkungan tempat Claude menjalankan kode. Ini tidak termasuk dokumen proyek yang ditulis Claude di sana.

Unggahan yang tidak tercantum di halaman ini mungkin tidak diperiksa. Zero data retention dan kunci yang dikelola pelanggan tidak mengubah cara kerja pemeriksaan file.

## Apa yang tidak dicakup pemeriksaan file

Pemeriksaan file mencakup sebagian unggahan di claude.ai, dan bukan batasan yang mutlak. Pemeriksaan ini tidak mencakup setiap produk Claude atau setiap cara konten mencapai Claude. Hal-hal berikut tidak diperiksa, atau tidak selalu diperiksa:

* **Produk dan layar selain chat dan proyek.** Claude Code, Cowork, sesi cloud (termasuk chat yang berlanjut sebagai sesi cloud), [versi baru proyek](https://support.claude.com/en/articles/9517075), Files API, Claude Tag, dan Claude in Chrome.
* **File besar.** File yang dicakup dan melebihi batas ukuran Anda tidak mendapatkan frame file, dan Anthropic tidak menolaknya dalam mode bayangan, di luar persentase peluncuran, atau dengan [**Allow with no check**](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#choose-what-to-check).
* **Konten yang tidak diunggah anggota di claude.ai.** File yang diambil atau dikirim Claude melalui konektor, atau dipindahkan dari komputer yang terhubung. Teks yang disinkronkan dari sumber yang terhubung, seperti Google Drive. File dari Slack, Microsoft Teams, Discord, atau email, serta konten rapat.
* **File yang dikirim aplikasi sebagai teks.** Aplikasi dapat membaca sendiri file teks biasa atau file kode dan mengirimkan teksnya bersama pesan, seperti yang biasanya dilakukan di pengalaman Claude terpadu. Teks yang ditempel dan teks suara diproses dengan cara yang sama. Teks ini tidak mendapatkan pemeriksaan file, dan dapat disimpan sebelum server Anda menjawab. Hanya pemeriksaan prompt yang dapat melihatnya, dan untuk teks yang panjang, pemeriksaan tersebut mungkin hanya melihat sebagian atau tidak sama sekali, jadi biarkan **Check prompts and tool calls** tetap aktif. Jika aplikasi juga mengunggah salinannya, penolakan atas salinan tersebut mungkin tidak menghentikan teksnya.

Anggota yang sengaja berupaya mengakali pemeriksaan ini dapat melakukannya.
