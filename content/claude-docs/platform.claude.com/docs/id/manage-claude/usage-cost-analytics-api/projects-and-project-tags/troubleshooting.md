---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 62cbf2502264b9bdddef95dd711fc13664cea925415191d60e71184ce9d988a7
---

---
title: Memecahkan masalah laporan berdasarkan proyek dan tag proyek
url: https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting
description: Perbaiki error dari permintaan yang mengelompokkan atau memfilter berdasarkan proyek atau tag proyek, dan cari tahu mengapa baris bernilai null, berubah, atau jumlahnya tidak sesuai.
featureMetadata:
  status: beta
  betaHeader: analytics-usage-cost-2026-08-24
---

Halaman ini mencantumkan error `400` dari Usage and Cost Analytics API untuk [laporan berdasarkan proyek dan tag proyek](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags) serta baris yang dapat tampak keliru.

## Memulai dengan versi terbaru

Jika Anda menggunakan SDK atau CLI `ant`, pastikan bahwa Anda memiliki versi terbaru. Lihat [SDK klien](https://platform.claude.com/docs/id/cli-sdks-libraries/overview#client-sdks) atau [Instalasi CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#installation).

## Permintaan mengembalikan error `400`

Temukan penyebab yang sesuai dengan permintaan Anda:

| Penyebab | Perbaikan |
| ----- | ----- |
| Organisasi Anda tidak memiliki akses ke tag proyek. | Periksa siapa yang memiliki akses di [Track spend by cost code with project tags](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags). |
| Permintaan mengelompokkan berdasarkan kunci tag yang belum dibuat oleh organisasi Anda. | Periksa kunci tag terhadap nama tag di [halaman tag](https://claude.ai/admin-settings/tags) di claude.ai. |
| Permintaan melanggar batasan pengelompokan. Pesannya menyebutkan batasan tersebut. | Ubah permintaan agar sesuai dengan [batasan pengelompokan berdasarkan proyek atau tag proyek](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#limits-on-grouping). |
| Permintaan memfilter berdasarkan lebih dari total 20 nilai tag. | Kirim lebih sedikit nilai dalam setiap permintaan. |
| Permintaan mengelompokkan atau memfilter berdasarkan tag proyek dengan kunci organisasi induk. | Gunakan kunci Analytics API masing-masing organisasi anak sebagai gantinya. |
| Permintaan mengelompokkan atau memfilter berdasarkan proyek dengan kunci organisasi induk, dan salah satu organisasi yang dibacanya tidak memiliki akses ke tag proyek. | Cantumkan organisasi lainnya dalam `organization_ids` (curl: `organization_ids[]`; java: `organizationIds`; php: `organizationIDs`; csharp: `OrganizationIds`; go: `OrganizationIDs`). [Aturan lain untuk organisasi induk](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#if-you-use-a-parent-organizations-key) tetap berlaku. |

## Setiap baris tidak memiliki proyek atau nilai tag

Periksa penyebab berikut:

* **Permintaan tidak mengelompokkan berdasarkan dimensi tersebut:** `claude_project_id` (java: `claudeProjectId`; php: `claudeProjectID`; csharp, go: `ClaudeProjectID`) bernilai `null` (python: `None`; ruby: `nil`; java: `Optional.empty()`; go: `""`) di setiap baris kecuali Anda mengelompokkan berdasarkan parameter tersebut. `tags` (csharp, go: `Tags`) bernilai `null` (python: `None`; ruby, go: `nil`; java: `Optional.empty()`) di setiap baris kecuali Anda mengelompokkan berdasarkan sebuah tag.
* **Kode Anda membaca nilai dengan ejaan lain:** Gunakan [kunci tag sebagaimana disimpan](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#project-tag-keys-and-values), yaitu ejaan yang ditampilkan baris.

Jika tidak ada penyebab yang sesuai, lihat [Sebagian baris tidak memiliki proyek atau nilai tag](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting#rows-with-no-project-or-tag-value).

## Sebagian baris tidak memiliki proyek atau nilai tag

Jika laporan Anda menyertakan tag chat dan sesi, lihat [Nilai `tags.claude_apps` bernilai `null`](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting#claude-apps-value-is-null) sebagai gantinya.

Baris-baris ini memang wajar. Ada dua jenis, dan laporan yang dikelompokkan berdasarkan proyek dan tag proyek sekaligus akan menampilkannya secara terpisah.

Dalam laporan tersebut, baris tanpa ID proyek juga tidak memiliki nilai tag. Baris tersebut berisi penggunaan dan biaya berikut:

* **Di luar proyek:** Penggunaan di luar proyek, meskipun [chat atau sesinya memiliki tag](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags#h_bad620a140).
* **Produk lain:** Penggunaan dari [produk yang tidak mencatat proyek](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags).
* **Sebelum pelaporan berdasarkan proyek:** Sebagian besar penggunaan dari sebelum pelaporan berdasarkan proyek tersedia untuk organisasi Anda.
* **Tidak ada proyek yang ditetapkan saat itu:** Sebagian [penggunaan yang tidak memiliki proyek saat terjadi](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#which-usage-can-change-projects), meskipun sesinya memiliki proyek.
* **Proyek yang tidak dapat dibuka seseorang:** Sebagian penggunaan dari Claude Code atau Cowork di komputer milik seseorang, jika penggunaan tersebut untuk proyek yang tidak dapat dibukanya. Proyek tersebut mungkin telah dihapus, berada di luar organisasi Anda, atau merupakan proyek privat milik orang lain.
* **Research:** Sebagian biaya dari setiap proses Research claude.ai. Pesan chat itu sendiri tetap dihitung di bawah proyeknya.

Baris dengan ID proyek dan tanpa nilai tag berisi penggunaan dalam proyek yang tidak memiliki nilai untuk tag tersebut saat penggunaan terjadi. Salah satu contohnya adalah [proyek hasil upgrade yang tag-nya tidak disalin](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#if-a-project-was-upgraded).

Untuk mencantumkan hanya baris yang tidak memiliki nilai tag, [filter penggunaan tanpa nilai](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#project-tag-keys-and-values).

## Proyek yang diberi tag menampilkan nilai sebelumnya atau tanpa nilai

Jika Anda baru saja mengubah tag proyek, periksa laporan lagi nanti. Panduan tag proyek mencantumkan penyebab lainnya ketika [laporan menampilkan nilai sebelumnya atau tidak ada nilai](https://platform.claude.com/docs/id/manage-claude/project-tags/troubleshooting#report-shows-previous-value).

## Jumlah baris tidak sesuai dengan total

Total berasal dari [permintaan yang sama tanpa nilai group-by-nya](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags#check-the-result). Perbedaan pada beberapa digit desimal terakhir disebabkan oleh pembulatan. Untuk menemukan penyebab perbedaan yang lebih besar, periksa hal-hal berikut secara berurutan:

1. Periksa bahwa Anda telah menjumlahkan baris tanpa proyek atau tanpa nilai tag.
2. Bandingkan timestamp `data_refreshed_at` (java, php: `dataRefreshedAt`; csharp, go: `DataRefreshedAt`) dari laporan dan total. Setiap respons memiliki timestamp ini di samping `data` (csharp, go: `Data`). Jika timestamp berbeda, data diperbarui di antara kedua permintaan, jadi kirim keduanya lagi.
3. Jika timestamp sama, periksa bahwa Anda telah membaca setiap halaman.
4. Jika sudah, kirim kedua permintaan lagi, karena hasil dapat berubah di antara halaman.

Timestamp tidak menunjukkan perubahan di antara halaman. Setiap halaman laporan mengulang timestamp dari halaman pertama.

## Baris suatu bulan yang telah berlalu berubah

Perubahan memang wajar, karena tidak ada tanggal tetap yang menandai suatu bulan sebagai final. Mulailah dengan penyebab berikut. Jika total organisasi Anda juga berubah, penyebab pertamalah yang berlaku:

* **Penggunaan dan biaya berubah:** Keduanya dapat berubah di kemudian hari sesuai aturan [kesegaran data](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api#data-freshness) API. Data suatu bulan dapat belum lengkap meskipun jumlah baris-barisnya sesuai dan `data_refreshed_at` (java, php: `dataRefreshedAt`; csharp, go: `DataRefreshedAt`) berada setelah akhir bulan tersebut.
* **Penggunaan berpindah antarproyek:** Sebagian penggunaan dari sebelum 15 Desember 2026 (UTC) [dapat berpindah proyek](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#which-usage-can-change-projects). Perpindahan tidak mengubah total organisasi Anda.

## Filter tag proyek tidak mengembalikan baris apa pun atau mengembalikan semua penggunaan

Periksa nilai dan kunci tag filter terhadap [aturan untuk kunci dan nilai](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#project-tag-keys-and-values):

* **Tidak ada baris:** Sesuaikan huruf besar/kecil nilai, karena nilai peka terhadap huruf besar/kecil. Nilai pada kunci tag yang belum dibuat oleh organisasi Anda tidak cocok dengan apa pun.
* **Semua penggunaan:** Entri kosong pada kunci tag yang belum dibuat oleh organisasi Anda cocok dengan semua penggunaan.

## Sebuah proyek muncul di lebih dari satu baris

Hal ini memang wajar. Bandingkan ID dan nilai tag baris-baris tersebut:

* **ID sama, nilai sama:** Permintaan menetapkan `time_bucket_width` (java, php: `timeBucketWidth`; csharp, go: `TimeBucketWidth`) atau mengelompokkan berdasarkan dimensi lain, sehingga setiap periode atau kombinasi mendapatkan barisnya sendiri.
* **ID sama, nilai berbeda:** Nilai tag proyek ditetapkan, diubah, atau dihapus selama rentang tersebut. Setiap nilai yang memiliki penggunaan atau biaya mendapatkan barisnya sendiri.
* **ID berbeda:** Proyek tersebut [telah di-upgrade](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#if-a-project-was-upgraded), sehingga laporan dapat mencantumkannya di bawah ID `claude_proj_` dan ID `chan_`.

## Sebuah proyek tidak memiliki nama

Periksa ID proyek:

* **ID yang diawali dengan `chan_`:** Panggil [Get Project Usage](https://platform.claude.com/docs/id/api/beta/organization/analytics/projects/list), bukan Get Chat Project Usage. `project_name` (java, php: `projectName`; csharp, go: `ProjectName`)-nya bernilai `null` (python: `None`; ruby: `nil`; java: `Optional.empty()`; go: `""`) untuk proyek privat, proyek yang dihapus, atau proyek tanpa nama. Anda mungkin tidak dapat mencocokkan ID tersebut dengan nama.
* **ID yang diawali dengan `claude_proj_`:** [Get Chat Project Usage](https://platform.claude.com/docs/id/api/beta/organization/analytics/apps/chat/projects/list) tidak menyertakan proyek tanpa aktivitas chat dalam rentang dari `starting_date` (java, php: `startingDate`; csharp, go: `StartingDate`) hingga `ending_date` (java, php: `endingDate`; csharp, go: `EndingDate`). Jika sebuah proyek memiliki aktivitas chat di luar rentang, rentang yang lebih luas dapat mengembalikan namanya. Rentang dapat dimulai paling awal pada 1 Januari 2026.

## Nilai `tags.claude_apps` bernilai `null`

Jika setiap baris tidak memiliki nilai, periksa bahwa permintaan mengelompokkan berdasarkan `tags.claude_apps[<key>]` dan bahwa kode Anda membaca nilai dari `claude_apps` dengan [kunci tag sebagaimana disimpan](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#project-tag-keys-and-values). Periksa juga bahwa tag tersebut [diizinkan pada chat dan sesi](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags#before-you-begin).

Baris tanpa nilai memang wajar, meskipun tag tersebut wajib. Baris tersebut berisi penggunaan dan biaya berikut:

* Penggunaan dalam proyek yang tidak memiliki nilai untuk tag tersebut, meskipun chat atau sesinya memiliki nilai sebelum dipindahkan ke sana
* Penggunaan dalam chat atau sesi yang tidak memiliki nilai untuk tag tersebut, termasuk setiap chat incognito
* Penggunaan dari [aplikasi tempat anggota tidak dapat menetapkan tag](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags)
* Penggunaan yang terjadi dalam proyek tetapi tidak memiliki proyek yang tercatat
* Sebagian penggunaan dalam chat atau sesi yang diberi tag, karena aplikasi tidak mengirimkan tag bersamanya
* Sebagian biaya dari setiap proses Research claude.ai, meskipun chat-nya memiliki tag

## Nilai `tags.claude_apps` diawali dengan `anthropic:unknown`

Untuk mengetahui siapa yang perlu ditanya tentang nilai yang benar, filter berdasarkan teks yang ditampilkan baris tersebut dan kelompokkan berdasarkan `actor` sebagai pengganti tag. Teks ini muncul ketika aplikasi Claude milik seorang anggota mengirimkan nilai yang tidak cocok dengan nilai mana pun dari tag tersebut.
