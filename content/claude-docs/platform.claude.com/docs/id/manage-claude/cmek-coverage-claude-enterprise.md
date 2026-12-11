---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-enterprise
fetched_at: 2026-12-11T02:15:53.901275Z
sha256: 86fb8a9e0758e3d37484d7b9498df96b546dda21f13136827c833069e9942c34
---

---
title: Cakupan CMEK di Claude Enterprise
url: https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-enterprise
description: Cari tahu data Claude Enterprise mana yang dienkripsi oleh kunci Anda, apa yang dinonaktifkan atau berubah, dan apa yang tetap berada di bawah kunci Anthropic.
---

Untuk Claude Platform, lihat [Cakupan CMEK di Claude Platform](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-platform).

## Dienkripsi dengan kunci Anda

* Konten chat, termasuk skill dan plugin.
* Lampiran chat dan lampiran proyek.
* Konten artifact dalam percakapan dan tab **Artefak**. Ini mencakup Claude Design, Claude Slides, Claude Docs, dan Claude Data. Ini juga mencakup empat jenis yang masih dalam versi beta: sistem desain, Claude Motion, Claude Sheets, dan Claude Whiteboards. Untuk aplikasi Claude Design mandiri, lihat [Dienkripsi dengan kunci Anthropic](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-enterprise#encrypted-with-anthropics-key).
* Claude Code di CLI, termasuk konten pesan.
* Cowork di Claude Desktop.
* Chat dalam pengalaman Claude terpadu di web, di Claude Desktop, dan di aplikasi seluler. Pengalaman Claude terpadu menyatukan chat dan Cowork.
* Office agents, termasuk Claude for Outlook.
* Tugas terjadwal dalam pengalaman Claude terpadu: nama dan instruksi setiap tugas, serta konten eksekusinya.
* Claude in Chrome.
* Claude Science, yang masih dalam versi beta.
* Versi plugin di [Plugins API](https://platform.claude.com/docs/id/manage-claude/plugins-api#customer-managed-encryption-keys): deskripsi, catatan rilis, file, dan daftar komponen setiap versi, seperti skill dan perintahnya. Plugins API masih dalam versi beta.
* [Transkrip sesi lokal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions) Compliance API dari sesi di mesin pengguna. Jika kunci Anda tidak dapat digunakan, endpoint messages mengembalikan [503 Service Unavailable](https://platform.claude.com/docs/id/manage-claude/compliance-errors#local-sessions-temporarily-unavailable) alih-alih konten transkrip. Metadata sesi tetap dicantumkan.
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
| Aplikasi Claude Design mandiri (sedang dihentikan) | Tidak didukung. Lihat [Dienkripsi dengan kunci Anthropic](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-enterprise#encrypted-with-anthropics-key). |

## Dienkripsi dengan kunci Anthropic

Fitur yang menyimpan data ini tetap tersedia, tetapi data tersebut tidak dienkripsi dengan kunci Anda. Anda dapat menonaktifkan beberapa fitur ini di **Pengaturan**.

| Data | Detail |
| ----- | ----- |
| Data yang sudah ada sebelum penyiapan kunci | Ditulis sebelum [kunci Anda mulai berlaku](https://platform.claude.com/docs/id/manage-claude/cmek-how-it-works#when-your-key-takes-effect). |
| Aplikasi Claude Design mandiri (sedang dihentikan) | Aplikasi Claude Design mandiri di claude.ai/design tidak didukung dengan CMEK, dan datanya mungkin tidak dienkripsi dengan kunci Anda. Aplikasi mandiri ini akan ditutup. Konten Claude Design dalam percakapan dan tab **Artefak** dienkripsi dengan kunci Anda, sebagaimana tercantum di [Dienkripsi dengan kunci Anda](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-enterprise#encrypted-with-your-key). |
| Preferensi pribadi dan Instruksi global Cowork | **Instruksi global** Cowork dan bagian **Instruksi untuk Claude** di [Preferensi pribadi](https://claude.ai/new#settings/account). Keduanya diatur di tingkat akun dan dibagikan ke semua organisasi milik seorang pengguna. |
| Data akun untuk pengguna di organisasi Anda | Mencakup nama, alamat email, foto profil, dan nama perangkat. |
| Catatan yang dipreservasi | Anthropic dapat mempreservasi catatan tertentu [dalam tiga kasus sempit](https://platform.claude.com/docs/id/manage-claude/cmek-data-retention#limited-preservation-outside-your-key). |
| Telemetri Claude Code | Saat Claude Code terhubung melalui gateway atau proxy LLM (`ANTHROPIC_BASE_URL` kustom), CMEK tidak berlaku untuk telemetri operasional Claude Code. Untuk menonaktifkan telemetri ini, atur variabel lingkungan `DISABLE_TELEMETRY` ke `1`, sebagaimana dijelaskan di bagian [Layanan telemetri](https://code.claude.com/docs/id/data-usage#telemetry-services) dalam dokumentasi Claude Code. |
