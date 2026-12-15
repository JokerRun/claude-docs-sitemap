---
source: platform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/cli/sessions-connect
fetched_at: 2026-12-15T02:16:10.680746Z
sha256: de941a04386d66a173b4648fd66b8b6234452539829485c6f3827c4745e7b267
---

---
title: Terhubung ke sesi Managed Agents dari terminal Anda
url: https://platform.claude.com/docs/id/cli-sdks-libraries/cli/sessions-connect
description: Hubungkan CLI ant ke sesi Claude Managed Agents untuk mengikuti transkripnya secara langsung, mengirim pesan, mengizinkan atau menolak panggilan alat, atau membuka penampil sesi di browser Anda.
---

`ant beta:sessions connect` menghubungkan terminal Anda ke [sesi](https://platform.claude.com/docs/id/managed-agents/sessions) Claude Managed Agents yang sudah ada. Perintah ini memuat transkrip sesi dan mengikutinya secara langsung saat agen bekerja. Anda juga dapat turun tangan: mengirim pesan, menginterupsi agen, atau mengizinkan maupun menolak “tool call” (panggilan alat) yang sedang menunggu persetujuan. Dengan `--web`, perintah ini justru membuka sesi di penampil sesi Claude Console di browser Anda.

Perintah ini memerlukan CLI versi 1.32.0 atau yang lebih baru. Untuk menginstal atau memperbarui CLI dan melakukan autentikasi, lihat [panduan memulai cepat CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart).

## Terhubung ke sesi

Berikan ID sesi di workspace Anda. Anda dapat menyalinnya dari respons pembuatan, dari `ant beta:sessions list`, atau dari Console.

```bash CLI
ant beta:sessions connect sesn_011CZkZAtmR3yMPDzynEDxu7
```

Tanpa `--web`, perintah ini memerlukan terminal interaktif. Dalam skrip, gunakan `ant beta:sessions:events stream` dan `ant beta:sessions:events send` sebagai gantinya. Lihat [Skrip dan otomatisasi CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/scripting).

Tekan Ctrl+C untuk memutuskan koneksi. Sesi tetap berjalan, dan menghubungkan kembali akan memuat seluruh riwayatnya.

## Mengikuti dan mengarahkan sesi

Tampilan terminal menampilkan percakapan secara langsung: pesan dan panggilan alat, beserta durasi dan hasil setiap panggilan. Bilah status menunjukkan apakah sesi sedang berjalan, idle, atau menunggu persetujuan Anda. Dalam sesi [multiagen](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration), tampilan mengikuti thread utama sesi, yang mencakup pesan yang dipertukarkan antara agen yang dijalankan oleh sesi dan agen-agen yang menerima delegasi darinya.

| Tombol | Tindakan |
| ----- | ----- |
| Enter | Kirim input Anda sebagai event `user.message`. Alt+Enter atau Ctrl+J memulai baris baru. |
| Esc | Interupsi agen saat sedang berjalan (`user.interrupt`). |
| Ctrl+O | Tampilkan atau sembunyikan detail: input dan hasil alat, penggunaan token, dan event status. `--verbose` (`-v`) memulai dengan detail ditampilkan. |
| Page Up, Page Down | Gulir transkrip. Menggulir ke atas menjeda pengikutan; End melanjutkannya. |
| Ctrl+C | Putuskan koneksi. Ctrl+D pada baris input kosong juga memutuskan koneksi. |

Ketika pemanggilan alat sedang menunggu persetujuan Anda, baris input berubah menjadi **Allow tool call?** Hal ini terjadi di bawah kebijakan `always_ask`, atau di bawah `auto` ketika server tidak mencapai keputusan. Pilih **Yes**, **No**, atau **No, and tell the agent why**. CLI mengirimkan pilihan Anda sebagai event [`user.tool_confirmation`](https://platform.claude.com/docs/id/managed-agents/permission-policies#respond-to-confirmation-requests), dengan alasan apa pun yang Anda ketik sebagai `deny_message`-nya.

Jika sesi berstatus `terminated` atau telah dihapus, tampilan bersifat hanya-baca.

## Membuka penampil sesi di browser Anda

```bash CLI
ant beta:sessions connect sesn_011CZkZAtmR3yMPDzynEDxu7 --web
```

`--web` menyajikan penampil sesi Console dari server lokal di `127.0.0.1`, mencetak URL-nya, dan membukanya di browser Anda. Tambahkan `--no-browser` untuk melewati pembukaan browser. Anda juga dapat mengirim pesan, menginterupsi agen, dan mengizinkan atau menolak panggilan alat dari browser. Tidak seperti tampilan terminal, penampil browser mengikuti setiap thread dari sesi multiagen.

URL hanya dapat dibuka sekali, dalam waktu 2 menit setelah dicetak. Memuat ulang tab tersebut tetap berfungsi, tetapi untuk membuka penampil di tempat lain, jalankan perintah lagi. Kredensial Anda tidak pernah meninggalkan CLI: halaman hanya mengirim permintaan ke proses `ant` lokal, yang melakukan permintaan API. Server berjalan sampai Anda menekan Ctrl+C.

Jika penampil tidak terbuka atau tab browser menampilkan error, ikuti langkah-langkah berikut secara berurutan di mesin yang menjalankan CLI:

1. Tempel URL dari terminal Anda ke bilah alamat browser dalam waktu 2 menit setelah CLI mencetak URL tersebut. Jika mesin tersebut tidak memiliki browser, langsung ke langkah 3: server lokal tidak menerima koneksi dari mesin lain.
2. Jika penampil masih tidak terbuka atau 2 menit tersebut telah berlalu, tekan Ctrl+C, jalankan perintah lagi dengan `--no-browser`, lalu tempel URL yang baru.
3. Jika URL yang baru juga gagal, tekan Ctrl+C, jalankan perintah tanpa `--web`, dan gunakan tampilan terminal.

[Versi terbaru `ant`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#installation) membuka penampil melalui sebuah file di direktori sementara sistem Anda, dan file tersebut mengarahkan browser ke URL. Browser yang tidak dapat mengakses direktori tersebut akan menampilkan error seperti “File not found” atau `ERR_FILE_NOT_FOUND` alih-alih penampil. Upaya yang gagal tersebut tidak dihitung sebagai membuka URL, sehingga langkah 1 tetap berfungsi.
