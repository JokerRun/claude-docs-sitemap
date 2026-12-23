---
source: platform
url: https://platform.claude.com/docs/id/models/haiku-5-5/whats-new-haiku-5-5
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 89bf249b1bb869d1411f518b3084707fdabe4fae433a0e4931ce79e093f2a0b5
---

---
title: Yang baru di Claude Haiku 5.5
url: https://platform.claude.com/docs/id/models/haiku-5-5/whats-new-haiku-5-5
description: Ikhtisar kemampuan baru, perubahan yang merusak kompatibilitas, dan perubahan perilaku di Claude Haiku 5.5, dengan tautan ke panduan setiap fitur dan ke panduan migrasi untuk perubahan kode.
---

Claude Haiku 5.5 dirancang untuk pekerjaan bervolume tinggi yang sensitif terhadap latensi seperti klasifikasi, perutean, ekstraksi, dan tugas subagen. Model ini mendukung “adaptive thinking” (pemikiran adaptif) dengan parameter effort, “context window” (jendela konteks) sebesar 1M token, dan hingga 128k token output. Model ini menggunakan tokenizer baru yang sama dengan Claude 4.7 dan model-model setelahnya, sehingga teks yang sama dihitung sebagai sekitar 30 persen lebih banyak token dibandingkan pada Claude Haiku 4.5. Blok pemikirannya hanya berfungsi di akun yang menghasilkannya, atau di akun yang terhubung dengannya.

Untuk perubahan kode, lihat [panduan migrasi](https://platform.claude.com/docs/id/models/haiku-5-5/migration-guide). Untuk ID model, harga, dan batasan, lihat [ikhtisar Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview). Untuk panduan prompting, lihat [Menulis prompt untuk Claude Haiku 5.5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5).

## Ringkasan perubahan dari Claude Haiku 4.5

Setiap baris menyebutkan satu perubahan, apakah perubahan tersebut baru, berubah, atau merusak kompatibilitas, dan apa yang harus dilakukan kode Anda.

| Perubahan | Jenis | Tindakan yang diperlukan |
| ----- | ----- | ----- |
| [Pemikiran adaptif dan upaya](https://platform.claude.com/docs/id/models/haiku-5-5/whats-new-haiku-5-5#adaptive-thinking-and-effort) | Baru | Opsional: atur `effort` untuk menyeimbangkan kualitas respons dengan kecepatan dan biaya. |
| [Jendela konteks dan output yang lebih besar](https://platform.claude.com/docs/id/models/haiku-5-5/whats-new-haiku-5-5#larger-context-window-and-output) | Baru | Tidak ada. Nilai `max_tokens` yang ada tetap valid, tetapi token pemikiran dihitung terhadapnya. Prompt yang panjang ditagih dengan harga lebih tinggi; lihat [Harga konteks panjang](https://platform.claude.com/docs/id/about-claude/pricing#long-context-pricing). |
| [Alat penggunaan browser](https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-tool) | Baru | Tidak ada. |
| [Pengklasifikasi keamanan dapat menolak permintaan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#refusal-response) | Baru | Tangani `stop_reason: "refusal"` di klien Anda. Fallback sisi server tidak tersedia. Hapus instruksi prompt yang meminta model untuk menuliskan penalarannya. |
| [Pemikiran diperpanjang manual mengembalikan error](https://platform.claude.com/docs/id/models/haiku-5-5/migration-guide#configure-thinking) | Merusak kompatibilitas | Ganti `budget_tokens` dengan pemikiran adaptif. |
| [Parameter sampling dapat mengembalikan error](https://platform.claude.com/docs/id/models/haiku-5-5/migration-guide#remove-sampling-parameters) | Merusak kompatibilitas | Hilangkan `temperature`, `top_p`, dan `top_k`. |
| [Prefill pesan asisten mengembalikan error](https://platform.claude.com/docs/id/models/haiku-5-5/migration-guide#replace-assistant-prefill) | Merusak kompatibilitas | Akhiri `messages` dengan giliran pengguna. |
| [`computer_20250124` mengembalikan error](https://platform.claude.com/docs/id/models/haiku-5-5/migration-guide#computer-use-toolset) | Merusak kompatibilitas | Ganti dengan `computer_toolset_20260801`. Di Amazon Bedrock, `computer_20251124` juga berfungsi. |
| [Mengubah giliran sebelumnya membatalkan blok pemikiran](https://platform.claude.com/docs/id/models/haiku-5-5/migration-guide#keep-earlier-turns-unchanged) | Merusak kompatibilitas | Pertahankan percakapan hanya-tambah (append-only) jika Anda mengirim kembali blok pemikiran. |
| [Respons dapat dimulai dengan blok pemikiran](https://platform.claude.com/docs/id/models/haiku-5-5/whats-new-haiku-5-5#responses-can-begin-with-thinking-blocks) | Berubah | Pilih blok konten berdasarkan `type`, bukan berdasarkan posisi. |
| [Teks pemikiran dihilangkan secara default](https://platform.claude.com/docs/id/models/haiku-5-5/migration-guide#configure-thinking) | Berubah | Untuk menerima ringkasan pemikiran, atur `thinking.display` ke `"summarized"`. |
| [Teks yang sama dihitung sebagai lebih banyak token](https://platform.claude.com/docs/id/models/haiku-5-5/whats-new-haiku-5-5#same-text-counts-as-more-tokens) | Berubah | Hitung ulang prompt dan tinjau kembali `max_tokens` serta estimasi biaya. |
| [Memutar ulang blok pemikiran lintas akun](https://platform.claude.com/docs/id/models/haiku-5-5/whats-new-haiku-5-5#replaying-thinking-blocks-across-accounts) | Berubah | Jika Anda memutar ulang percakapan tersimpan melalui akun yang berbeda, putar ulang masing-masing melalui akun yang menghasilkannya. |
| [Blok pemikiran sebelumnya tetap berada dalam konteks](https://platform.claude.com/docs/id/models/haiku-5-5/whats-new-haiku-5-5#earlier-thinking-blocks-stay-in-context) | Berubah | Perkirakan lebih banyak token input dalam percakapan multi-giliran. Untuk menghapus blok lama, gunakan [pembersihan blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/context-editing#thinking-block-clearing). |
| [Prompt yang lebih pendek dapat di-cache](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#cache-limitations) | Berubah | Tidak ada. Panjang prompt minimum yang dapat di-cache adalah 512 token, turun dari 4.096 pada Claude Haiku 4.5, sehingga prompt di antara keduanya yang mengatur `cache_control` akan di-cache pada Claude Haiku 5.5. |
| [Tag kesadaran konteks tidak disisipkan](https://platform.claude.com/docs/id/build-with-claude/context-windows#context-awareness) | Berubah | Untuk memberikan anggaran eksplisit kepada model untuk loop agentik, gunakan [anggaran tugas](https://platform.claude.com/docs/id/build-with-claude/task-budgets) (beta). |

## Kemampuan baru

### Pemikiran adaptif dan effort

Dengan [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking), Claude Haiku 5.5 menentukan kapan dan seberapa banyak berpikir. Pemikiran adaptif aktif secara default. Meskipun Anda masih dapat menonaktifkan pemikiran dengan `thinking: {"type": "disabled"}` pada effort `high` atau di bawahnya, cara yang lebih baik untuk menyeimbangkan kualitas respons dengan kecepatan dan biaya adalah menggunakan [parameter effort](https://platform.claude.com/docs/id/build-with-claude/effort).

### Jendela konteks dan output yang lebih besar

Claude Haiku 5.5 memiliki [jendela konteks](https://platform.claude.com/docs/id/build-with-claude/context-windows) sebesar 1M token dan mengembalikan hingga 128k token output, naik dari 200k dan 64k pada Claude Haiku 4.5. Nilai `max_tokens` yang ada tetap valid, tetapi token pemikiran dihitung terhadap `max_tokens`, sehingga batas yang kecil dapat berhenti setelah blok `thinking` dan sebelum teks apa pun. Lihat [Konfigurasikan thinking](https://platform.claude.com/docs/id/models/haiku-5-5/migration-guide#configure-thinking). Prompt panjang ditagih dengan harga lebih tinggi; lihat [Harga konteks panjang](https://platform.claude.com/docs/id/about-claude/pricing#long-context-pricing).

## Perubahan perilaku

### Respons dapat dimulai dengan blok pemikiran

Pemikiran adaptif aktif secara default, sehingga respons dapat dimulai dengan satu atau lebih blok `thinking` bahkan ketika permintaan tidak menyebutkan pemikiran. Kode yang membaca blok konten pertama sebagai jawaban perlu memilih blok berdasarkan field `type`-nya. Lihat [Mengonfigurasi pemikiran](https://platform.claude.com/docs/id/models/haiku-5-5/migration-guide#configure-thinking) di panduan migrasi.

### Blok pemikiran sebelumnya tetap berada dalam konteks

Claude Haiku 5.5 mempertahankan blok pemikiran dari semua giliran asisten sebelumnya dalam konteks, dan blok tersebut dihitung sebagai token input. Claude Haiku 4.5 hanya mempertahankan blok dari giliran terakhir. Oleh karena itu, percakapan multi-giliran membawa lebih banyak token input daripada yang dapat dijelaskan oleh perubahan tokenizer saja. Untuk menghapus blok yang lebih lama, gunakan [pembersihan blok pemikiran](https://platform.claude.com/docs/id/build-with-claude/context-editing#thinking-block-clearing). Lihat [Blok yang dipertahankan berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/context-and-caching#blocks-kept-by-model).

### Teks yang sama dihitung sebagai lebih banyak token

Claude Haiku 5.5 menggunakan tokenizer baru yang sama dengan Claude 4.7 dan model-model setelahnya. Seperti semua model yang menggunakan tokenizer ini, teks input yang sama menghasilkan sekitar 30 persen lebih banyak token pada Claude Haiku 5.5 dibandingkan pada Claude Haiku 4.5. Kenaikan pastinya bergantung pada konten. Bentuk permintaan dan respons tidak bergantung pada tokenizer, tetapi apa pun yang Anda ukur atau anggarkan dalam token akan berubah. Lihat [Menghitung ulang token](https://platform.claude.com/docs/id/models/haiku-5-5/migration-guide#recount-tokens) di panduan migrasi.

### Memutar ulang blok pemikiran lintas akun

Blok pemikiran dari Claude Haiku 5.5 hanya berfungsi di akun yang menghasilkannya, atau di akun yang terhubung dengannya. Hal ini hanya penting jika Anda menyimpan percakapan dan memutarnya ulang melalui akun yang berbeda. Lihat [Putar ulang blok thinking melalui akun yang menghasilkannya](https://platform.claude.com/docs/id/models/haiku-5-5/migration-guide#replay-thinking-blocks-through-the-producing-account).
