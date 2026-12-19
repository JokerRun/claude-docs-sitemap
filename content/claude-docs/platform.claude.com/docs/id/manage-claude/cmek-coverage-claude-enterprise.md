---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-enterprise
fetched_at: 2026-12-19T02:10:55.234426Z
sha256: a769461122a41930cde0fa87e34f68f166df132407a29736edd51e27dbb15146
---

---
title: Cakupan CMEK di Claude Enterprise
url: https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-enterprise
description: Cari tahu data Claude Enterprise mana yang dienkripsi oleh kunci Anda, apa yang dinonaktifkan atau berubah, dan apa yang tetap berada di bawah kunci Anthropic.
---

Untuk Claude Platform, lihat [Cakupan CMEK di Claude Platform](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-platform).

## Dienkripsi dengan kunci Anda

* Konten chat, termasuk skill dan plugin. Skill yang disediakan oleh konektor Anda memiliki dua pengecualian: daftar skill yang di-cache dan persetujuan skill yang disimpan. Lihat [Dienkripsi dengan kunci Anthropic](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-enterprise#encrypted-with-anthropics-key).

* Lampiran chat dan lampiran proyek.

* Konten artifact dalam percakapan dan tab **Artefak**. Untuk aplikasi Claude Design mandiri, lihat [Dienkripsi dengan kunci Anthropic](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-enterprise#encrypted-with-anthropics-key). Konten artifact mencakup jenis-jenis berikut:

  * Claude Design
  * Claude Slides
  * Claude Docs
  * Claude Data
  * Claude Motion
  * Claude Sheets
  * Claude Whiteboards
  * Sistem desain, yang masih dalam versi beta

* Claude Code di CLI, termasuk konten pesan.

* Cowork di Claude Desktop.

* Chat dalam pengalaman Claude terpadu di web, di Claude Desktop, dan di aplikasi seluler. Pengalaman Claude terpadu menyatukan chat dan Cowork.

* Office agents, termasuk Claude for Outlook.

* Tugas terjadwal dalam pengalaman Claude terpadu: nama dan instruksi setiap tugas, serta konten eksekusinya.

* Claude in Chrome.

* Claude Science, yang masih dalam versi beta.

* Versi plugin di [Plugins API](https://platform.claude.com/docs/id/manage-claude/plugins-api#customer-managed-encryption-keys): nama tampilan, deskripsi, nomor versi, catatan rilis, file, dan daftar komponen setiap versi, seperti skill dan perintahnya.

* [Transkrip sesi lokal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions) Compliance API dari sesi di mesin pengguna. Jika kunci Anda tidak dapat digunakan, endpoint messages mengembalikan [503 Service Unavailable](https://platform.claude.com/docs/id/manage-claude/compliance-errors#local-sessions-temporarily-unavailable) alih-alih konten transkrip. Metadata sesi tetap dicantumkan.

* [Komentar pada atestasi Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/attestation-retention#data-handling-settings), tetapi tidak termasuk bagian lain dari setiap atestasi.

* Backup dan snapshot, yang mewarisi kunci tersebut.

## Dinonaktifkan atau berubah

Fitur beta dan pratinjau riset mungkin tidak dilindungi oleh “customer-managed encryption keys” (kunci enkripsi yang dikelola pelanggan), atau CMEK, dan dapat mengalami gangguan di organisasi CMEK.

Daftar ini tidak lengkap. Tinjau daftar ini bersama tim Anda sebelum Anda menyiapkan CMEK.

| Fitur | Yang dilihat pengguna |
| ----- | ----- |
| Claude Code di web | Nonaktif. Anggota tidak dapat memulai sesi baru, meskipun pemilik mengaktifkan produk tersebut. |
| Claude Code Desktop | Nonaktif secara default. Pemilik dapat mengaktifkan Claude Code Desktop untuk sesi lokal di halaman [Claude Code](https://claude.ai/admin-settings/claude-code) di bawah **Pengaturan organisasi** di claude.ai. |
| [Code Review](https://code.claude.com/docs/id/code-review) | Nonaktif. Code Review tidak berjalan pada pull request. |
| Publikasi dan berbagi artifact | Berubah. Artifact dapat dibagikan di dalam organisasi Anda, tetapi tidak secara publik. |
| Analitik: skill dan konektor | Berubah. Analitik admin untuk skill dan konektor tidak mencakup penggunaan di chat, termasuk chat dalam pengalaman Claude terpadu. Analitik ini juga menyembunyikan nama konektor kustom dan mengganti nama skill kustom serta plugin kustom dengan placeholder. Perubahan ini berlaku di dasbor analitik claude.ai dan melalui [Claude Enterprise Analytics API](https://platform.claude.com/docs/id/manage-claude/analytics-api). |
| Penilaian respons: jempol ke atas dan jempol ke bawah | Nonaktif. Anggota tidak dapat menilai respons Claude. |
| [Pemindaian keamanan skill dan plugin](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/enterprise#skill-content-scanning) | Nonaktif. Anda tidak dapat mengaktifkan pengaturan ini, dan skill serta plugin diinstal tanpa pemindaian. |
| [Ekspor OpenTelemetry](https://support.claude.com/en/articles/14477985-monitor-claude-cowork-activity-with-opentelemetry) dari sesi Cowork di cloud | Nonaktif. Dalam pengalaman Claude terpadu, ini mencakup eksekusi tugas terjadwal di cloud dan bagian chat yang berjalan di cloud. |
| Computer access | Nonaktif. Anda tidak dapat mengaktifkan pengaturan ini. Pengaturan ini memungkinkan Claude menggunakan komputer anggota dalam eksekusi tugas terjadwal di cloud serta dalam chat di web atau di aplikasi seluler. Pengaturan ini tidak mengatur chat di Claude Desktop pada komputer tersebut. Claude in Chrome memungkinkan Claude menggunakan browser anggota. Anda dapat membuka pengaturannya dari item [Claude in Chrome](https://claude.ai/admin-settings/browser-extension) di bawah **Pengaturan organisasi** di claude.ai. |
| Claude in Slack | Nonaktif. Claude menolak permintaan, meskipun admin mengaktifkan produk tersebut. |
| Analitik: laporan pintar dan metrik kontribusi | Nonaktif, terlepas dari pengaturan organisasi Anda: [laporan pintar Claude](https://claude.ai/analytics/insights) dan [metrik kontribusi Claude Code](https://claude.ai/analytics/claude-code) dari GitHub. Metrik kontribusi masih dalam versi beta. |
| Claude Security (beta) | Nonaktif, terlepas dari pengaturan organisasi Anda. |

## Dienkripsi dengan kunci Anthropic

Data ini tidak dienkripsi dengan kunci Anda. Fitur yang menyimpannya tetap tersedia, kecuali aplikasi Claude Design mandiri, yang telah dipensiunkan. Anda dapat menonaktifkan beberapa fitur ini di **Pengaturan**.

| Data | Detail |
| ----- | ----- |
| Data yang sudah ada sebelum penyiapan kunci | Ditulis sebelum [kunci Anda mulai berlaku](https://platform.claude.com/docs/id/manage-claude/cmek-how-it-works#when-your-key-takes-effect). |
| Indeks pencarian dari sebelum penyiapan kunci | Konten yang diindeks sebelum kunci Anda mulai berlaku tetap berada di bawah kunci Anthropic hingga konten tersebut diperbarui atau dihapus. Mencabut kunci Anda tidak menguncinya. Lihat [Pencarian dan kunci Anda](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-enterprise#search-and-your-key). |
| Aplikasi Claude Design mandiri (dipensiunkan) | Data dari aplikasi Claude Design mandiri di claude.ai/design mungkin tidak dienkripsi dengan kunci Anda. Untuk mengetahui apa yang terjadi pada data tersebut, lihat [Pindah dari Claude Design mandiri ke Claude](https://support.claude.com/en/articles/17440474-move-from-standalone-claude-design-to-claude). Konten Claude Design dalam percakapan dan tab **Artefak** dienkripsi dengan kunci Anda, sebagaimana tercantum di [Dienkripsi dengan kunci Anda](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-enterprise#encrypted-with-your-key). |
| Preferensi pribadi dan Instruksi global Cowork | **Instruksi global** Cowork dan bagian **Instruksi untuk Claude** di [Preferensi pribadi](https://claude.ai/new#settings/account). Keduanya diatur di tingkat akun dan dibagikan ke semua organisasi milik seorang pengguna. |
| Data akun untuk pengguna di organisasi Anda | Mencakup nama, alamat email, foto profil, dan nama perangkat. |
| Daftar skill dari konektor yang di-cache | Jika pemilik [mengaktifkan skill dari konektor](https://code.claude.com/docs/id/mcp#turn-on-skills-for-an-organization), Anthropic meng-cache daftar skill setiap konektor. Daftar tersebut memuat frontmatter setiap skill, seperti nama dan deskripsinya, serta path, ukuran, dan hash file-filenya. |
| Persetujuan tersimpan untuk skill dari konektor | Jika skill dari konektor diaktifkan, pengguna dapat memilih **Selalu izinkan** agar Claude dapat memuat salah satunya. Anthropic menyimpan pilihan tersebut untuk pengguna, beserta ID konektor serta nama dan versi skill tersebut. |
| Catatan yang dipreservasi | Anthropic dapat mempreservasi catatan tertentu [dalam tiga kasus sempit](https://platform.claude.com/docs/id/manage-claude/cmek-data-retention#limited-preservation-outside-your-key). |
| Kata kunci pencarian di URL permintaan | [Beberapa pencarian](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-enterprise#search-and-your-key) mengirimkan kata kunci yang diketik di URL permintaan, sehingga kata kunci tersebut mungkin tercatat di log di luar kunci Anda. |
| Telemetri Claude Code | Saat Claude Code terhubung melalui gateway atau proxy LLM (`ANTHROPIC_BASE_URL` kustom), CMEK tidak berlaku untuk telemetri operasional Claude Code. Untuk menonaktifkan telemetri ini, atur variabel lingkungan `DISABLE_TELEMETRY` ke `1`, sebagaimana dijelaskan di bagian [Layanan telemetri](https://code.claude.com/docs/id/data-usage#telemetry-services) dalam dokumentasi Claude Code. |

### Pencarian dan kunci Anda

Kunci Anda mulai berlaku hingga satu hari setelah Anda menambahkannya. Chat dan file proyek yang ditambahkan atau diperbarui setelah itu diindeks dengan kunci Anda.

Konten berikut mungkin tidak muncul di hasil pencarian hingga konten tersebut diperbarui berikutnya:

* Konten yang ditambahkan pada hari Anda menambahkan kunci.
* Konten yang ditambahkan antara penyiapan kunci dan 10 Desember 2026, jika Anda menambahkan kunci sebelum tanggal tersebut.

Sesi Cowork di cloud, termasuk eksekusi tugas terjadwal di cloud, tidak diindeks, sehingga pencarian hanya mencocokkan judulnya.

Pencarian yang mengirimkan kata kunci yang diketik di URL permintaan mencakup:

* Kotak pencarian yang mencari item seperti proyek, artifact, atau anggota berdasarkan nama, di web dan di aplikasi. Panel pencarian di menu samping aplikasi seluler adalah salah satunya.
* Pencarian chat di Claude for iOS sebelum versi 1.260916 dan Claude for Android sebelum versi 1.261123. Perbarui aplikasi tersebut agar kata kunci pencarian chat tidak dimasukkan ke URL.
