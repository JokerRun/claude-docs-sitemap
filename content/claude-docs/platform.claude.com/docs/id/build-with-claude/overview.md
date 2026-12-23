---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/overview
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 2005bec9bdd26c22ffcf96ad3b3ded104fcab4d8fab7d53a716f45a383663f62
---

---
title: Ikhtisar fitur
url: https://platform.claude.com/docs/id/build-with-claude/overview
description: Jelajahi fitur dan kemampuan lanjutan Claude.
---

Untuk kelayakan setiap fitur di bawah “zero data retention” (retensi data nol), atau ZDR, dan kesiapan HIPAA, lihat [API dan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility).

Untuk administrasi dan tata kelola, lihat [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api), [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api), dan [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api).

## Fitur platform

Fitur-fitur Claude Platform yang berfungsi di seluruh API-nya. Halaman setiap fitur menjelaskan di mana Anda dapat menggunakannya.

<Tip>
  Anda dapat mengetahui kemampuan apa saja yang didukung suatu model secara terprogram. [Models API](https://platform.claude.com/docs/id/api/models/list) mengembalikan `max_input_tokens`, `max_tokens`, dan objek `capabilities` untuk setiap model yang tersedia.
</Tip>

| Fitur | Deskripsi |
| :---- | :---- |
| [Alat advisor](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool) | Memungkinkan model executor yang lebih cepat berkonsultasi dengan model advisor yang lebih mumpuni di tengah pembuatan respons untuk mendapatkan rencana atau koreksi arah. |
| [Agent Skills](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview) | Paket instruksi, metadata, dan skrip opsional yang dapat digunakan ulang, yang digunakan Claude secara otomatis saat relevan dengan suatu tugas. |
| ↳ [Skill Kustom](https://platform.claude.com/docs/id/build-with-claude/skills-guide#managing-custom-skills) | Skill yang Anda tulis dan unggah ke workspace Anda. |
| ↳ [Agent Skills siap pakai](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview#pre-built-agent-skills) | Skill siap pakai dari Anthropic untuk file PowerPoint, Excel, Word, dan PDF. |
| [Pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing) | Memproses banyak permintaan Messages API secara asinkron dalam satu batch, dengan setengah harga standar. |
| [Toolset SDK penggunaan browser dan komputer](https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-sdk) | Kelas dalam SDK Python dan TypeScript yang menghubungkan alat penggunaan browser atau alat penggunaan komputer ke browser atau desktop yang Anda sediakan. |
| [Alat penggunaan browser](https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-tool) | Memungkinkan Claude bernavigasi, membaca, dan berinteraksi dengan halaman web di environment browser Anda sendiri. |
| [Kutipan](https://platform.claude.com/docs/id/build-with-claude/citations) | Jawaban Claude tentang dokumen Anda mengutip bagian persis yang mendukung setiap klaim. |
| [Penolakan pengklasifikasi](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback) | Classifier keamanan pada beberapa model dapat menolak permintaan; penolakan dikembalikan sebagai respons normal, bukan error. |
| ↳ [Fallback sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback) | Middleware di Anthropic SDK yang mencoba ulang permintaan yang ditolak pada model fallback yang Anda cantumkan. |
| ↳ [Kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) | Menagih percobaan ulang permintaan yang ditolak pada model lain seolah-olah percakapan telah menggunakan model tersebut sejak awal, sehingga Anda tidak membayar penulisan cache prompt dua kali. |
| ↳ [Fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback) | API mencoba ulang permintaan yang ditolak pada model fallback dalam panggilan yang sama dan mengembalikan satu respons. |
| [Alat penggunaan komputer](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool) | Memberi Claude kendali tangkapan layar, mouse, dan keyboard atas environment desktop. |
| [Alat kustom](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools) | Alat yang Anda definisikan dengan nama, deskripsi, dan skema input. Claude meminta untuk memanggilnya; kode Anda menjalankannya dan mengembalikan hasilnya. |
| [Residensi data](https://platform.claude.com/docs/id/manage-claude/data-residency) | Kontrol untuk lokasi inferensi model dijalankan (geo inferensi) dan lokasi data disimpan saat tidak aktif (geo workspace). |
| [Effort](https://platform.claude.com/docs/id/build-with-claude/effort) | Pengaturan yang mengontrol berapa banyak token yang digunakan Claude untuk sebuah respons, dengan menyeimbangkan ketelitian dan efisiensi token. |
| ↳ [Effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message) | Mengubah level effort untuk giliran percakapan berikutnya dengan `output_config` per pesan, yang mempertahankan cache prompt. |
| [Mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) | Hingga 2,5 kali lebih banyak token output per detik dari model yang didukung, dengan harga premium. |
| [Files API](https://platform.claude.com/docs/id/build-with-claude/files) | Unggah file sekali dan rujuk dengan `file_id` dalam permintaan berikutnya, serta unduh file yang dibuat oleh skill atau alat eksekusi kode. |
| [Konektor MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector) | Hubungkan Claude ke server MCP jarak jauh agar Claude dapat memanggil alatnya, tanpa menjalankan klien MCP Anda sendiri. |
| ↳ [Helper MCP sisi klien](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector#client-side-mcp-helpers) | Helper SDK yang mengonversi antara tipe MCP dan tipe Claude API, untuk saat Anda menjalankan klien MCP sendiri, misalnya untuk server lokal, prompt, atau resource. |
| [Tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-platform/overview) | Hubungkan Claude ke server MCP di dalam jaringan privat Anda melalui koneksi khusus keluar, tanpa port masuk yang terbuka. |
| [Pesan sistem di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages) | Instruksi sistem yang ditambahkan di tengah percakapan, tanpa mengubah prompt sistem level teratas atau prefiks yang di-cache sebelumnya. |
| ↳ [Perubahan alat di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#mid-conversation-tool-changes) | Tawarkan atau tarik alat di tengah percakapan tanpa mengubah array tools, sehingga prefiks yang di-cache tetap valid. |
| ↳ [Pesan sistem lingkup giliran](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#turn-scoped-system-messages) | Pesan sistem di tengah percakapan yang hanya berlaku hingga pesan pengguna berikutnya, lalu tetap ada dalam riwayat tetapi tidak merender apa pun dan tidak memakan token input. |
| [Dukungan multibahasa](https://platform.claude.com/docs/id/build-with-claude/multilingual-support) | Claude bekerja dalam banyak bahasa, dengan performa yang kuat dibandingkan bahasa Inggris. |
| [OpenTelemetry](https://platform.claude.com/docs/id/manage-claude/opentelemetry) | Melacak permintaan Messages API, penggunaan alat, dan sesi Managed Agents Anda dengan span OpenTelemetry dari Anthropic SDK dan Claude API. |
| ↳ [Tracing API](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api) | Span OpenTelemetry yang dikirim Claude API ke platform observabilitas Anda untuk setiap permintaan model dan penggunaan alat yang dijalankannya. |
| ↳ [Tracing SDK](https://platform.claude.com/docs/id/manage-claude/opentelemetry/sdk) | Span OpenTelemetry yang dipancarkan Anthropic SDK di aplikasi Anda untuk setiap permintaan yang dikirimnya dan setiap alat yang dijalankan oleh tool runner-nya. |
| [Penggunaan alat paralel](https://platform.claude.com/docs/id/agents-and-tools/tool-use/parallel-tool-use) | Claude dapat memanggil beberapa alat dalam satu respons. |
| [Dukungan PDF](https://platform.claude.com/docs/id/build-with-claude/pdf-support) | Kirim PDF ke Claude agar Claude dapat membaca teks, gambar, diagram, dan tabel di dalamnya. |
| [Pemanggilan alat secara programatik](https://platform.claude.com/docs/id/agents-and-tools/tool-use/programmatic-tool-calling) | Memungkinkan Claude memanggil alat Anda dari kode di kontainer eksekusi kode, alih-alih satu perjalanan bolak-balik model untuk setiap panggilan. |
| [Caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) | Menggunakan ulang prefiks prompt yang di-cache dari permintaan terbaru untuk mengurangi waktu pemrosesan dan biaya. |
| ↳ [Durasi 1 jam](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#1-hour-cache-duration) | Masa berlaku cache prompt 1 jam, dengan harga penulisan cache lebih tinggi daripada default 5 menit. |
| ↳ [Durasi 5 menit (default)](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#how-prompt-caching-works) | Masa berlaku cache prompt default. Setiap penggunaan konten yang di-cache memperbaruinya tanpa biaya tambahan. |
| ↳ [Caching otomatis](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#automatic-caching) | Caching prompt dengan satu field `cache_control` di level teratas: breakpoint cache ditempatkan pada blok terakhir yang dapat di-cache dan bergerak maju seiring percakapan bertambah. |
| ↳ [Diagnostik cache](https://platform.claude.com/docs/id/build-with-claude/cache-diagnostics) | Membandingkan permintaan dengan permintaan Anda sebelumnya dan melaporkan di mana prefiks prompt berubah, untuk menjelaskan cache miss. |
| ↳ [Breakpoint cache eksplisit](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#explicit-cache-breakpoints) | Caching prompt dengan `cache_control` pada blok konten individual, untuk memilih dengan tepat apa yang di-cache. |
| [Middleware SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/middleware) | Hook di Anthropic SDK yang menjalankan kode Anda sebelum setiap permintaan dikirim dan setelah responsnya diterima. |
| [Hasil pencarian](https://platform.claude.com/docs/id/build-with-claude/search-results) | Blok konten yang memuat hasil pencarian Anda sendiri, dengan sumber dan judul, sehingga Claude dapat mengutipnya dengan cara yang sama seperti mengutip hasil pencarian web. |
| [Tingkat layanan](https://platform.claude.com/docs/id/api/service-tiers) | Memungkinkan permintaan menggunakan kapasitas Priority Tier organisasi Anda. |
| [Anggaran sesi](https://platform.claude.com/docs/id/managed-agents/budgets) | Batas pengeluaran tetap dalam dolar AS untuk satu sesi, diukur berdasarkan harga daftar publik. |
| [Penolakan streaming](https://platform.claude.com/docs/id/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals) | Respons yang di-stream berakhir dengan `stop_reason` `"refusal"` saat classifier streaming menghentikannya karena kemungkinan pelanggaran kebijakan. |
| [Output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) | Membuat respons Claude mengikuti JSON schema yang Anda berikan. |
| [Anggaran tugas](https://platform.claude.com/docs/id/build-with-claude/task-budgets) | Memberi tahu Claude berapa banyak token yang dimilikinya untuk satu loop agentik penuh, sehingga Claude dapat merencanakan pekerjaannya dan selesai sebelum anggaran habis. |
| [Pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking) | Claude memproses masalah dalam blok pemikiran sebelum menulis jawabannya. |
| ↳ [Pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive) | Mode pemikiran tempat Claude memutuskan, untuk setiap permintaan, apakah akan berpikir dan seberapa banyak. |
| ↳ [Pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking) | Mode pemikiran manual tempat Anda mengatur anggaran token pemikiran tetap (`budget_tokens`) pada setiap permintaan. |
| ↳ [Pemikiran berselang](https://platform.claude.com/docs/id/build-with-claude/thinking/interleaved) | Claude berpikir di antara panggilan alat, tentang setiap hasil, sebelum bertindak. |
| ↳ [Pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking) | Claude menggunakan blok pemikiran dari giliran sebelumnya hanya jika model saat ini dapat membacanya dan tidak ada yang berubah sebelumnya (prompt sistem, alat, pesan sebelumnya). |
| ↳ [Pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates) | Catatan singkat yang ditulis Claude di antara panggilan alat, dikembalikan sebagai teks sementara penalarannya tetap tersembunyi. |
| ↳ [Judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/titles) | Baris status singkat yang menyebutkan apa yang sedang dikerjakan Claude, di-stream selama Claude berpikir. |
| ↳ [Menonaktifkan pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off) | Menjawab tanpa pemikiran di awal, pada model yang mengizinkannya. |
| [Compaction ambang batas](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold) | Compaction otomatis: saat percakapan mencapai ambang batas token, API meringkas konteks lama di dalam permintaan. |
| [Penghitungan token](https://platform.claude.com/docs/id/build-with-claude/token-counting) | Menghitung token dalam pesan sebelum Anda mengirimkannya ke Claude. |
| [Tool runner](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner) | Helper SDK yang menjalankan loop penggunaan alat untuk Anda: menjalankan alat Anda saat Claude memanggilnya dan mengirimkan hasilnya kembali. |
| [Alat pencarian alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-search-tool) | Memungkinkan Claude mencari katalog alat Anda dan hanya memuat definisi alat yang dibutuhkannya. |
| [Vision (gambar)](https://platform.claude.com/docs/id/build-with-claude/vision) | Claude dapat membaca dan menganalisis gambar yang Anda kirimkan. |
| [Pembatasan domain web](https://platform.claude.com/docs/id/managed-agents/tools-web-restrictions) | Daftar domain yang diizinkan atau diblokir yang mengontrol situs mana yang dapat dijangkau oleh alat pencarian web dan alat web fetch. |
| [Alat web fetch](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-fetch-tool) | Alat server yang memungkinkan Claude mengambil konten lengkap halaman web dan dokumen PDF pada URL yang diberikan. |
| ↳ [Pemfilteran dinamis](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-fetch-tool#dynamic-filtering) | Claude menulis dan menjalankan kode yang memfilter konten yang diambil sebelum konten tersebut mencapai jendela konteks. |
| [Alat pencarian web](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-search-tool) | Alat server yang memungkinkan Claude mencari informasi terkini di web. |
| ↳ [Pemfilteran dinamis](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-search-tool#dynamic-filtering) | Claude menulis dan menjalankan kode yang memfilter hasil pencarian sebelum hasil tersebut mencapai jendela konteks. |

## Fitur Messages API

| Fitur | Deskripsi |
| :---- | :---- |
| [Apple Foundation Models](https://platform.claude.com/docs/id/cli-sdks-libraries/libraries/apple-foundation-models) | Paket Swift yang menyediakan Claude sebagai model bahasa dalam framework Foundation Models milik Apple. |
| [Alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools) | Jawab panggilan alat yang lambat dengan segera, biarkan Claude terus bekerja, dan kirim hasil alat saat sudah siap. |
| [Alat bash](https://platform.claude.com/docs/id/agents-and-tools/tool-use/bash-tool) | Memungkinkan Claude meminta perintah shell, yang dijalankan dalam sesi bash yang mempertahankan state-nya di antara perintah. |
| [Alat eksekusi kode](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool) | Memungkinkan Claude menjalankan kode Python dan Bash dalam kontainer sandbox. |
| [Pengeditan konteks](https://platform.claude.com/docs/id/build-with-claude/context-editing) | Menghapus konten tertentu, seperti hasil alat lama atau blok pemikiran lama, dari riwayat percakapan seiring bertambahnya riwayat. |
| [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) | Zero Data Retention (ZDR) untuk organisasi yang memiliki kelayakan dan menggunakan model Claude yang paling mumpuni. Data keselamatan tersegel, yaitu salinan terenkripsi dari prompt dan respons Anda, ditulis ke penyimpanan milik Anda. Anthropic Human Review selalu nonaktif, sehingga tim Anda sendiri yang meninjau kasus yang ditandai oleh pemantauan keselamatan otomatis. |
| ↳ [Enterprise Frontier Safeguards untuk lalu lintas pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms) | Memungkinkan perusahaan yang disetujui menawarkan Enterprise Frontier Safeguards kepada pelanggannya sendiri yang memenuhi syarat. |
| ↳ [API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api) | Memungkinkan alat Anda sendiri mencantumkan Safety Cases, membaca pesan yang ditandai di dalamnya, dan mengirimkan respons tim Anda. |
| [Penggunaan alat paksa](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools#forcing-tool-use) | Membuat Claude memanggil alat, atau satu alat tertentu, alih-alih menjawab langsung. |
| [Linked billing](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing) | Memungkinkan pelanggan Anda membayar penggunaan Claude di produk Anda melalui organisasi Claude mereka sendiri. |
| [Alat memori](https://platform.claude.com/docs/id/agents-and-tools/tool-use/memory-tool) | Memungkinkan Claude menyimpan dan membaca informasi lintas percakapan dalam direktori file memori. |
| ↳ [Helper alat memori](https://platform.claude.com/docs/id/agents-and-tools/tool-use/memory-tool#implement-the-memory-handler) | Helper SDK yang menangani antarmuka alat memori dan loop penggunaan alat, sehingga kode Anda hanya perlu menyediakan penyimpanan. |
| [Streaming pesan](https://platform.claude.com/docs/id/build-with-claude/streaming) | Menerima respons Messages API secara bertahap, sebagai server-sent event, selama respons dihasilkan. |
| ↳ [Streaming alat fine-grained](https://platform.claude.com/docs/id/agents-and-tools/tool-use/fine-grained-tool-streaming) | Melakukan streaming input alat ke klien Anda saat Claude menulisnya, tanpa server terlebih dahulu melakukan buffering dan memeriksa JSON. Pada model yang lebih baru dari Claude 5.5, input alat ketat dapat tiba dalam bagian yang lebih besar atau sekaligus. |
| [Thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads) | Berikan agen yang berjalan lama waktu hingga token pertama yang lebih cepat, terutama dalam percakapan panjang, dengan hanya mengirim pesan baru pada setiap permintaan. |
| [Compaction sesuai permintaan](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand) | Mengganti pesan-pesan awal percakapan dengan ringkasan yang ditulis Claude saat aplikasi Anda memintanya. |
| ↳ [Compaction latar belakang](https://platform.claude.com/docs/id/build-with-claude/compaction-background) | Menjalankan permintaan compaction on-demand sementara percakapan berlanjut dengan riwayat lengkapnya, lalu menggantinya dengan ringkasan saat ringkasan tiba. |
| ↳ [Compaction dan pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/compaction-thinking-blocks) | Blok pemikiran dalam giliran yang Anda pertahankan setelah compaction on-demand dapat tetap valid, dengan ketentuan tertentu, pada model yang mendukung pemikiran yang dipertahankan. |
| ↳ [Compaction dengan ekor dipertahankan](https://platform.claude.com/docs/id/build-with-claude/compaction-keep-recent-turns) | Compaction on-demand yang meringkas giliran lama dan mempertahankan beberapa giliran terakhir kata demi kata setelah ringkasan. |
| ↳ [Helper compaction tool runner](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand#compact-in-a-loop) | Metode pada tool runner SDK yang mengirimkan permintaan compaction untuk Anda setelah giliran saat ini dan panggilan alatnya selesai. |
| [Kompatibilitas OpenAI SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/libraries/openai-sdk) | Lapisan kompatibilitas yang memungkinkan Anda memanggil Claude API dengan OpenAI SDK, ditujukan untuk menguji dan membandingkan model. |
| [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption) | Melanjutkan respons panjang dari titik terhentinya, dengan token pelanjutan. |
| [Penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use) | Membuat input alat Claude mengikuti JSON Schema alat tersebut. |
| [Alat editor teks](https://platform.claude.com/docs/id/agents-and-tools/tool-use/text-editor-tool) | Memungkinkan Claude melihat, membuat, dan mengedit file teks dengan alat yang didefinisikan Anthropic. |
| [Helper output terstruktur bertipe](https://platform.claude.com/docs/id/build-with-claude/structured-outputs#usage) | Helper SDK yang membangun JSON schema dari tipe dalam kode Anda dan mem-parse respons Claude ke tipe tersebut. |

## Fitur Managed Agents

| Fitur | Deskripsi |
| :---- | :---- |
| [Konfigurasi agen](https://platform.claude.com/docs/id/managed-agents/agent-setup) | Konfigurasi model, prompt sistem, alat, server MCP, dan skill yang dapat digunakan ulang dan berversi, yang dijalankan oleh sesi. |
| [Toolset agen](https://platform.claude.com/docs/id/managed-agents/tools) | Kumpulan alat bawaan (bash, read, write, edit, glob, grep, web fetch, dan pencarian web) yang digunakan agen di sandbox-nya. |
| [Alat asinkron di Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/async-tools) | Memungkinkan agen terus bekerja dan merespons pesan Anda selama panggilan alatnya berjalan. |
| [Sandbox cloud](https://platform.claude.com/docs/id/managed-agents/environments) | Kontainer Linux terisolasi pada infrastruktur yang dikelola Anthropic tempat alat dan kode sesi dijalankan. |
| [Pembuat agen Console](https://platform.claude.com/docs/id/managed-agents/onboarding) | Antarmuka visual di Claude Console untuk membuat, mengonfigurasi, dan menguji agen. |
| [Dreams](https://platform.claude.com/docs/id/managed-agents/dreams) | Job yang membaca memory store dan transkrip sesi sebelumnya, lalu menulis memory store baru yang telah ditata ulang. |
| [Delta event](https://platform.claude.com/docs/id/managed-agents/event-deltas) | Pratinjau langsung teks respons agen pada stream event sesi saat model masih menghasilkannya. |
| [Akses GitHub](https://platform.claude.com/docs/id/managed-agents/github) | Akses ke GitHub dari sesi: repositori yang di-mount di sandbox, dan server MCP GitHub untuk pull request. |
| [Memory store](https://platform.claude.com/docs/id/managed-agents/memory) | Kumpulan dokumen teks yang dibaca dan ditulis oleh agen, sehingga informasi tetap tersimpan lintas sesi. |
| [Orkestrasi multiagen](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration) | Memungkinkan agen dalam sesi menyerahkan pekerjaan ke agen lain, sebagai subagen atau dalam workflow, dan berkonsultasi dengan model advisor. |
| ↳ [Alur kerja dinamis](https://platform.claude.com/docs/id/managed-agents/workflow-runs) | Program yang ditulis agen untuk menjalankan banyak agen di latar belakang dan menggabungkan hasilnya. |
| ↳ [Thread sesi](https://platform.claude.com/docs/id/managed-agents/session-threads) | Thread tempat setiap agen dalam sesi multiagen bekerja, yang dapat Anda daftar, stream, interupsi, dan arsipkan. |
| [Outcome](https://platform.claude.com/docs/id/managed-agents/define-outcomes) | Hasil target untuk sesi, dengan rubrik yang digunakan oleh penilai terpisah untuk memeriksa pekerjaan agen hingga target tercapai. |
| [Kebijakan izin](https://platform.claude.com/docs/id/managed-agents/permission-policies) | Pengaturan yang mengontrol apakah setiap panggilan ke alat bawaan, alat MCP, dan alat kustom agen diizinkan, menunggu persetujuan Anda, atau diperiksa oleh server. |
| [Deployment terjadwal](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments) | Menjalankan agen berdasarkan jadwal cron, sehingga agen memulai sesi dengan sendirinya. |
| [Claude Managed Agents yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted) | Seluruh layanan Managed Agents pada infrastruktur Anda sendiri: Anda yang meng-host API, loop agen, penyimpanan, dan sandbox. |
| [Sandbox yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes) | Sandbox pada infrastruktur Anda sendiri yang menjalankan panggilan alat agen, sementara Claude tetap berjalan di sisi Anthropic. |
| ↳ [Memory store di sandbox self-hosted](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-memory) | Memory store yang diunduh worker Anda ke sandbox yang di-host sendiri dan disinkronkan kembali ke store. |
| ↳ [Worker self-hosted siap pakai](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-workers) | Worker di CLI `ant` serta SDK Python, TypeScript, dan Go yang mengklaim sesi dari environment yang di-host sendiri dan menjalankan panggilan alatnya. |
| [Penampil sesi](https://platform.claude.com/docs/id/managed-agents/session-observability) | Penampil sesi di Claude Console dan total penggunaan per sesi, untuk melihat apa yang dilakukan agen dan apa yang digunakannya. |
| [Vault](https://platform.claude.com/docs/id/managed-agents/vaults) | Penyimpanan kredensial per pengguna untuk layanan pihak ketiga yang Anda daftarkan sekali dan rujuk berdasarkan ID saat membuat sesi. |
| ↳ [Workload authorization grants](https://platform.claude.com/docs/id/managed-agents/workload-authorization-grants) | Grant bertanda tangan berumur pendek yang memungkinkan agen memanggil server MCP yang dilindungi OAuth atas nama dirinya sendiri, tanpa secret yang perlu Anda simpan. |
| [Webhook](https://platform.claude.com/docs/id/managed-agents/webhooks) | Notifikasi ke endpoint HTTPS Anda saat terjadi peristiwa pada sumber daya Managed Agents Anda, seperti perubahan status sesi. |
