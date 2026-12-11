---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/project-tags/project-ids
fetched_at: 2026-12-11T02:15:53.901275Z
sha256: c584496cefb492afa329005cdae6b32e594b939bfb66fc0eaa7943dea3d3f628
---

---
title: ID proyek untuk tag proyek
url: https://platform.claude.com/docs/id/manage-claude/project-tags/project-ids
description: Tempat mendapatkan ID proyek claude.ai untuk endpoint tag proyek, serta cara kerja proyek yang dilindungi, di-upgrade, dan diarsipkan.
featureMetadata:
  status: beta
  betaHeader: ce-project-tags-2026-10-09
---

Halaman ini mencantumkan sumber ID proyek untuk [tag proyek](https://platform.claude.com/docs/id/manage-claude/project-tags) dan jenis proyek yang memerlukan penanganan khusus.

## Sumber ID proyek

<Warning>
  Jika Anda menggunakan Compliance API, simpan scope `read:compliance_user_data` miliknya pada kunci terpisah, bukan pada kunci yang mengatur tag proyek. Kunci dengan scope tersebut dapat membaca setiap chat, file, dan proyek di organisasi Anda.
</Warning>

Untuk ID proyek klasik atau untuk banyak ID sekaligus, gunakan salah satu sumber berikut:

* **Export CSV** pada halaman [pengeluaran berdasarkan proyek atau tag](https://claude.ai/admin-settings/usage/projects) di bawah **Pengaturan organisasi** di claude.ai

  * **Yang Anda perlukan:** Peran yang dapat melihat pengeluaran berdasarkan proyek
  * **Yang dicantumkan:** Proyek dari kedua jenis dengan pengeluaran dalam periode yang Anda pilih, hingga 30 hari terakhir
  * **Lokasi ID:** Kolom **Project ID** saat Anda mengelompokkan berdasarkan proyek

* [Get Chat Project Usage](https://platform.claude.com/docs/id/api/beta/organization/analytics/apps/chat/projects/list) untuk proyek klasik dan [`GET /v1/organizations/analytics/projects`](https://platform.claude.com/docs/id/manage-claude/analytics-api#how-metrics-are-defined) untuk pengalaman Projects baru, di [Claude Enterprise Analytics API](https://platform.claude.com/docs/id/manage-claude/analytics-api#get-access-to-the-claude-enterprise-analytics-api)

  * **Yang Anda perlukan:** Analytics API diaktifkan dan scope `read:analytics`
  * **Yang dicantumkan:** Proyek dengan aktivitas (untuk proyek klasik, aktivitas chat) dalam periode yang Anda minta
  * **Lokasi ID:** `project_id`

* [List projects](https://platform.claude.com/docs/id/api/compliance/apps/projects/list) di [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api)

  * **Yang Anda perlukan:** Compliance API diaktifkan dan scope `read:compliance_user_data`
  * **Yang dicantumkan:** Setiap proyek, termasuk proyek klasik yang telah dihapus dan proyek yang belum pernah digunakan siapa pun
  * **Lokasi ID:** `id`

File CSV menampilkan **Private project** sebagai pengganti nama proyek apa pun yang tidak terbuka untuk seluruh organisasi Anda.

Jika Anda tidak dapat memperoleh ID proyek klasik, seseorang yang dapat mengedit proyek tersebut dapat memberinya tag di claude.ai.

## ID dan kunci Admin API yang digunakan

Kasus-kasus berikut memengaruhi ID dan kunci Admin API mana yang diperlukan oleh sebuah permintaan:

* **Proyek dalam pengalaman Projects baru:** `claude_project_id` dalam respons berisi ID `chan_` milik proyek tersebut.
* **Proyek yang diarsipkan:** Proyek klasik yang diarsipkan mungkin merupakan proyek yang telah di-upgrade. Lihat [Proyek hasil upgrade](https://platform.claude.com/docs/id/manage-claude/project-tags/project-ids#upgraded-projects).
* **Proyek di organisasi tertaut:** Setiap organisasi Claude yang ditautkan di bawah organisasi induk memerlukan kunci Admin API-nya sendiri.

## Proyek yang dilindungi dengan perangkat tepercaya

Proyek dalam pengalaman Projects baru dapat dilindungi sehingga orang hanya dapat menggunakannya pada perangkat yang telah mereka daftarkan sebagai tepercaya. Hal ini memengaruhi tag proyek dengan cara berikut:

* Kunci Admin API tidak terikat pada perangkat. Permintaan untuk tag proyek semacam itu mengembalikan error `404` yang sama seperti untuk proyek yang telah dihapus.
* Proyek tetap mempertahankan tag-nya.
* Tidak ada API yang menunjukkan proyek mana yang dilindungi.

Jika **Require trusted devices** aktif, proyek pribadi yang dibuat seseorang pada perangkat tepercaya dapat langsung berstatus dilindungi sejak awal. Pengaturan ini berada di bawah **Remote sessions** pada halaman [Capabilities](https://claude.ai/admin-settings/capabilities) di bawah **Pengaturan organisasi** di claude.ai. Proyek tetap dilindungi jika organisasi Anda kemudian menonaktifkan pengaturan tersebut.

## Proyek hasil upgrade

Upgrade mengarsipkan proyek klasik dan membuat proyek hasil upgrade, yaitu proyek dalam pengalaman Projects baru dengan ID-nya sendiri. Hal ini memengaruhi tag proyek dengan cara berikut:

* **Kedua ID berfungsi:** Anda dapat menggunakan ID mana pun dengan endpoint ini.
* **Pekerjaan baru berjalan di proyek hasil upgrade:** Untuk memberi tag pada pekerjaan tersebut, gunakan ID proyek hasil upgrade. Tag yang diatur dengan ID klasik setelah upgrade tetap berada pada proyek klasik dan tidak sampai ke proyek hasil upgrade.
* **Tidak ada field yang menautkan kedua ID:** Salin ID proyek hasil upgrade dari URL claude.ai-nya setelah `/project/` dan sebelum tanda tanya apa pun, atau lihat [Sumber ID proyek](https://platform.claude.com/docs/id/manage-claude/project-tags/project-ids#sources-of-project-ids).
* **Tag biasanya ikut terbawa:** Proyek hasil upgrade biasanya mendapatkan tag dari proyek klasik. Proyek yang di-upgrade pada atau sebelum 30 November 2026 mungkin perlu ditambahkan tag-nya lagi.
* **Chat dan sesi lama tetap:** Penggunaan dari chat dan sesi yang dimulai sebelum upgrade tetap dihitung di bawah proyek klasik dan tag-nya.
