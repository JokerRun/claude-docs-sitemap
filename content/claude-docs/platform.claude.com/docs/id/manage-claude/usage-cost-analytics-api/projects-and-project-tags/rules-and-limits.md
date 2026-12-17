---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: d62058f54cebf1392a560f6b63a6bdbb9735e28b33e280f03ff1df138a1b7523
---

---
title: Aturan dan batasan untuk laporan berdasarkan proyek dan tag proyek
url: https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits
description: Parameter, batasan, dan aturan untuk mengelompokkan dan memfilter penggunaan dan biaya berdasarkan proyek dan tag proyek, termasuk organisasi induk dan proyek hasil upgrade.
featureMetadata:
  status: beta
  betaHeader: analytics-usage-cost-2026-08-24
---

Aturan dan batasan ini berlaku saat Anda [melaporkan penggunaan dan biaya berdasarkan proyek dan tag proyek](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags).

## Parameter grup dan filter

[Endpoint penggunaan](https://platform.claude.com/docs/id/api/beta/organization/analytics/usage/list) dan [endpoint biaya](https://platform.claude.com/docs/id/api/beta/organization/analytics/cost/list) sama-sama menerima parameter berikut.

<Warning>
  Kunci dan nilai filter tag proyek merupakan bagian dari URL, sehingga dapat muncul dalam log permintaan. Lihat [cara agar suatu nilai tidak masuk ke URL](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#project-tag-filters-in-request-logs).
</Warning>

Ganti `cost_code` dan `CC-4410` dengan kunci dan nilai tag Anda sendiri, dan pertahankan `claude_project` sebagaimana tertulis:

| Untuk mendapatkan | Kirim |
| ----- | ----- |
| Satu baris untuk setiap proyek | `group_by[]=claude_project_id` |
| Satu baris untuk setiap nilai tag | `group_by[]=tags.claude_project[cost_code]` |
| Hanya proyek yang Anda sebutkan | `claude_project_ids[]=claude_proj_...` |
| Hanya penggunaan yang memiliki nilai tersebut untuk tag itu | `tags[claude_project][cost_code][]=CC-4410` |

Aturan berikut berlaku untuk bentuk-bentuk dalam tabel:

* **Bentuk tag:** Keduanya berbeda. Nilai group-by diawali dengan `tags.`, dan filter diawali dengan `tags[`.
* **ID proyek:** Gunakan `claude_project_id` (java: `claudeProjectId`; php: `claudeProjectID`; csharp, go: `ClaudeProjectID`) dari baris laporan, atau [temukan ID proyek](https://platform.claude.com/docs/id/manage-claude/project-tags#find-a-projects-id) dalam panduan tag proyek. Untuk [proyek hasil upgrade](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#if-a-project-was-upgraded), tambahkan entri untuk setiap ID-nya.
* **Karakter khusus:** Jika kunci atau nilai memilikinya, ikuti [aturan untuk kunci dan nilai](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#project-tag-keys-and-values).
* **Tanda kurung siku di cURL:** Gunakan opsi `-g` agar cURL mengirimkannya sebagaimana tertulis.

Tabel menunjukkan bentuk untuk URL. SDK dan CLI `ant` menempatkan bentuk yang sama di URL dari parameter berikut:

* **Mengelompokkan berdasarkan proyek atau tag proyek:** `group_by` (cli: `--group-by`; java, php: `groupBy`; csharp, go: `GroupBy`) menerima teks setelah `group_by[]=`.
* **Memfilter berdasarkan proyek:** `claude_project_ids` (cli: `--claude-project-id`; java: `claudeProjectIds`; php: `claudeProjectIDs`; csharp: `ClaudeProjectIds`; go: `ClaudeProjectIDs`) menerima ID.
* **Memfilter berdasarkan tag proyek:** `tags` (cli: `--tags`; csharp, go: `Tags`) menempatkan setiap kunci beserta nilainya di bawah `claude_project` (java, php: `claudeProject`; csharp, go: `ClaudeProject`). Dalam JSON, bentuknya adalah `{"claude_project": {"cost_code": ["CC-4410"]}}`.

## Filter tag proyek dalam log permintaan

Agar nilai filter tidak masuk ke URL dan log permintaan, kelompokkan berdasarkan tag dalam [batasan pengelompokan](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#limits-on-grouping) dan gunakan baris-baris untuk nilai tersebut. Pengelompokan tetap menempatkan kunci tag di URL.

## Kunci dan nilai tag proyek

Aturan berikut berlaku untuk kunci dan nilai dalam permintaan dan dalam baris:

* **Huruf besar/kecil:** Dalam permintaan laporan, nilai peka terhadap huruf besar/kecil, sedangkan kunci tidak.
* **Kunci di baris:** Baris menampilkan kunci sebagaimana disimpan, yang dapat berbeda dari ejaan yang Anda kirim. Untuk membaca nilai dari baris dalam kode Anda, gunakan kunci sebagaimana disimpan. Jika Anda memiliki kunci Admin API Enterprise dengan cakupan `read:project_tags`, Anda dapat [mencantumkan kunci tag Anda](https://platform.claude.com/docs/id/manage-claude/project-tags#list-your-tag-keys) sebagaimana disimpan.
* **Filter dengan beberapa nilai atau kunci:** Nilai untuk kunci yang sama digabungkan dengan OR, dan kunci yang berbeda digabungkan dengan AND.
* **Nilai dalam filter:** Sebuah permintaan dapat memfilter hingga total 20 nilai tag. Permintaan dengan lebih banyak nilai mengembalikan error `400`.
* **Karakter khusus:** Lakukan URL-encode pada nilai yang memiliki spasi atau karakter khusus lainnya, seperti `+` atau `&`. Lakukan URL-encode pada `+` atau `=` di dalam kunci. Lakukan ini hanya pada URL yang Anda tulis sendiri. SDK dan CLI `ant` melakukan encode pada nilai dan kunci untuk Anda.
* **Penggunaan tanpa nilai untuk suatu tag:** Untuk memfilternya, tambahkan entri kosong: `tags[claude_project][cost_code][]=`. Dengan SDK atau CLI `ant`, berikan string kosong sebagai nilainya.
* **Kunci yang belum dibuat oleh organisasi Anda:** Dalam filter, nilai pada kunci seperti itu tidak cocok dengan apa pun, dan entri kosong cocok dengan semua penggunaan.

## Batasan pengelompokan berdasarkan proyek atau tag proyek

Batasan ini berlaku untuk permintaan yang mengelompokkan berdasarkan proyek, berdasarkan tag proyek, atau keduanya. Batasan ini tidak berlaku untuk permintaan yang hanya memfilter berdasarkan proyek atau tag proyek. Untuk laporan yang menyertakan tag chat dan sesi, lihat [Batasan pengelompokan berdasarkan `tags.claude_apps`](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#limits-on-grouping-by-claude-apps).

Batasan bergantung pada apakah permintaan juga mengelompokkan berdasarkan dimensi lain, seperti `model`. Setiap dimensi dihitung sebagai dimensi lain kecuali `claude_project_id`, tag proyek, `cost_type`, dan `token_type`.

| [Dimensi lain dalam `group_by[]`](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api#how-results-are-shaped) | `time_bucket_width` | Rentang terpanjang | Tag proyek dalam `group_by[]` |
| ----- | ----- | ----- | ----- |
| Tidak ada | `1d` atau tidak ditetapkan | 31 hari | Hingga 5 |
| Tidak ada | `1h` | 3 hari | Hingga 1 |
| Tidak ada | `1m` | 6 jam | Hingga 1 |
| Satu atau lebih, seperti `model` | `1d` atau tidak ditetapkan | 3 hari | Hingga 5 |
| Satu atau lebih | `1h` atau `1m` | Tidak didukung | Tidak didukung |

Aturan berikut juga berlaku:

* **Batas API sebanyak lima dimensi dalam `group_by` (curl: `group_by[]`; java, php: `groupBy`; csharp, go: `GroupBy`):** `claude_project_id` dihitung dalam batas tersebut, sedangkan tag proyek tidak.
* **Akhir rentang:** `ending_at` (java, php: `endingAt`; csharp, go: `EndingAt`) wajib diisi jika permintaan menetapkan `time_bucket_width` (java, php: `timeBucketWidth`; csharp, go: `TimeBucketWidth`) atau memiliki dimensi lain.
* **`rbac_group_id`:** Anda tidak dapat juga mengelompokkan berdasarkan dimensi ini atau memfilter dengan `rbac_group_ids` (curl: `rbac_group_ids[]`; java: `rbacGroupIds`; php: `rbacGroupIDs`; csharp: `RbacGroupIds`; go: `RBACGroupIDs`).

Permintaan yang melanggar batasan akan mengembalikan error `400`.

## Kunci organisasi induk

[Kunci organisasi induk](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api#report-across-a-parent-organization) melaporkan data di seluruh organisasi anaknya. Dengan kunci tersebut, aturan berikut berlaku:

* **Tag proyek:** Permintaan yang mengelompokkan atau memfilter berdasarkan tag proyek mengembalikan error `400` karena setiap organisasi memiliki tag-nya sendiri. Gunakan kunci Analytics API masing-masing organisasi anak sebagai gantinya.
* **Proyek:** Mengelompokkan berdasarkan `claude_project_id` dan memfilter berdasarkan `claude_project_ids` (curl: `claude_project_ids[]`; java: `claudeProjectIds`; php: `claudeProjectIDs`; csharp: `ClaudeProjectIds`; go: `ClaudeProjectIDs`) berfungsi jika setiap organisasi yang dibaca oleh permintaan memiliki akses ke tag proyek. Jika tidak, permintaan mengembalikan error `400`. Untuk mengecualikan organisasi yang tidak memiliki akses, cantumkan organisasi lainnya dalam `organization_ids` (curl: `organization_ids[]`; java: `organizationIds`; php: `organizationIDs`; csharp: `OrganizationIds`; go: `OrganizationIDs`).
* **Batasan:** Mengelompokkan berdasarkan `claude_project_id` juga dibatasi pada baris pertama dari [tabel batasan](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#limits-on-grouping).
* **Nama proyek:** Anda tidak dapat memanggil [Get Chat Project Usage](https://platform.claude.com/docs/id/api/beta/organization/analytics/apps/chat/projects/list) atau [Get Project Usage](https://platform.claude.com/docs/id/api/beta/organization/analytics/projects/list), jadi dapatkan nama dengan kunci Analytics API masing-masing organisasi anak.

## Cara penggunaan ditetapkan ke proyek

Penggunaan yang ditetapkan ke suatu proyek saat terjadi akan tetap berada di proyek tersebut. Sebagian penggunaan dapat tidak memiliki proyek saat terjadi:

* Penggunaan dalam beberapa sesi, seperti sesi Cowork yang dimulai di claude.ai atau chat di [Chat and Cowork unified](https://platform.claude.com/docs/id/manage-claude/analytics-api#how-metrics-are-defined). Chat and Cowork unified menghadirkan fitur-fitur Cowork ke dalam chat claude.ai.
* Penggunaan dari sebelum sesi ditambahkan ke proyek.

Penggunaan tanpa proyek ini tetap berada di baris tanpa proyek, kecuali jika berasal dari sebelum 15 Desember 2026 (UTC). Penggunaan tanpa proyek dari sebelum tanggal tersebut diperlakukan sebagai berikut:

* **Tempat penggunaan dicantumkan:** Penggunaan dapat dicantumkan di bawah proyek yang dimiliki sesinya saat data terakhir kali dihitung. Hal ini terjadi hanya jika ID proyek tersebut diawali dengan `claude_proj_`. Jika tidak, penggunaan tersebut berada di baris tanpa proyek.
* **Cara penggunaan dapat berpindah:** Pembagian berdasarkan proyek untuk suatu bulan yang telah berlalu dapat dihitung ulang. Penggunaan tersebut kemudian dapat masuk ke suatu proyek untuk pertama kalinya, pindah ke proyek lain, atau pindah ke baris tanpa proyek.
* **Nilai tag-nya:** Setelah berpindah, nilai tag-nya menjadi nilai yang dimiliki proyek barunya saat penggunaan terjadi.

## Proyek hasil upgrade dalam laporan

Meng-upgrade proyek klasik, yang mengelompokkan chat, akan membuat proyek dengan ID `chan_` sendiri. Proyek klasik tetap mempertahankan ID `claude_proj_`-nya, sehingga laporan dapat mencantumkan proyek tersebut di bawah kedua ID. Aturan panduan tag proyek untuk [proyek hasil upgrade](https://platform.claude.com/docs/id/manage-claude/project-tags/project-ids#upgraded-projects) menjelaskan kapan upgrade menyalin tag dan cara mendapatkan ID proyek hasil upgrade.

Dalam laporan berdasarkan tag proyek, upgrade memiliki efek berikut:

* **Jika upgrade menyalin tag proyek klasik:** Penggunaan kedua ID berada di bawah nilai tag yang sama hingga tag berubah pada salah satunya.
* **Jika tidak:** Penggunaan di bawah ID `chan_` dari sebelum tag ditetapkan pada ID tersebut tidak memiliki nilai tag.

## Tag chat dan sesi

Untuk [menyertakan tag chat dan sesi](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags), gunakan `claude_apps` sebagai pengganti `claude_project` saat Anda [mengelompokkan atau memfilter berdasarkan tag](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#group-and-filter-parameters). Misalnya, filter dalam URL adalah `tags[claude_apps][cost_code][]=CC-4410`. Dengan SDK atau CLI `ant`, filter `tags` (cli: `--tags`; csharp, go: `Tags`) menempatkan setiap kunci beserta nilainya di bawah `claude_apps` (java, php: `claudeApps`; csharp, go: `ClaudeApps`).

Aturan untuk [log permintaan](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#project-tag-filters-in-request-logs), [kunci dan nilai](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#project-tag-keys-and-values), dan [kunci organisasi induk](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#if-you-use-a-parent-organizations-key) juga berlaku untuk tag ini.

Anggota dapat menambahkan tag ke chat dan sesi jika `allow_on_chats_and_sessions` (java, php: `allowOnChatsAndSessions`; csharp, go: `AllowOnChatsAndSessions`) miliknya bernilai `true` dalam [Daftar Kunci Tag Proyek](https://platform.claude.com/docs/id/api/beta/organization/apps/project_tag_keys/list). Permintaan tersebut memerlukan kunci Admin API Enterprise dengan cakupan `read:project_tags`.

### Batasan pengelompokan berdasarkan `tags.claude_apps`

`tags.claude_apps[<key>]` memiliki [batasan pengelompokan berdasarkan tag proyek](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#limits-on-grouping), dengan perbedaan berikut:

* **Dengan `claude_project_id`:** `time_bucket_width` (java, php: `timeBucketWidth`; csharp, go: `TimeBucketWidth`) harus `1d` atau tidak ditetapkan.
* **Dengan tag lain apa pun, termasuk tag proyek:** Batasan untuk pengelompokan dengan dimensi lain berlaku, sehingga rentang terpanjang adalah 3 hari. Kedua jenis tag dihitung dalam batas lima tag, dan keduanya tidak dihitung dalam batas lima dimensi.
