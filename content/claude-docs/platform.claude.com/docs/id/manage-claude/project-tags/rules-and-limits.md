---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/project-tags/rules-and-limits
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 7a8b29ee737f83dd86025077b5cdba7a64b5fbf003b0f32f3fbb13e4370dc08f
---

---
title: Aturan dan batasan tag proyek
url: https://platform.claude.com/docs/id/manage-claude/project-tags/rules-and-limits
description: Endpoint, batasan, dan aturan Admin API untuk tag proyek, termasuk pengarsipan dan waktu laporan.
featureMetadata:
  status: beta
  betaHeader: ce-project-tags-2026-10-09
---

Halaman ini mencantumkan aturan dan batasan yang berlaku saat Anda mengelola [tag proyek](https://platform.claude.com/docs/id/manage-claude/project-tags) melalui Admin API.

## Endpoint tag proyek

Referensi API memuat parameter dan respons setiap endpoint. Semua path berada di bawah `https://api.anthropic.com/v1/organizations/apps`:

| Endpoint | Permintaan |
| ----- | ----- |
| [Daftar Kunci Tag Proyek](https://platform.claude.com/docs/id/api/beta/organization/apps/project_tag_keys/list) | `GET /project_tag_keys` |
| [Ambil Kunci Tag Proyek](https://platform.claude.com/docs/id/api/beta/organization/apps/project_tag_keys/retrieve) | `GET /project_tag_keys/{project_tag_key_id}` |
| [Daftar Nilai Tag Proyek](https://platform.claude.com/docs/id/api/beta/organization/apps/project_tag_keys/values/list) | `GET /project_tag_keys/{project_tag_key_id}/values` |
| [Tambah Nilai Tag Proyek](https://platform.claude.com/docs/id/api/beta/organization/apps/project_tag_keys/values/create) | `POST /project_tag_keys/{project_tag_key_id}/values` |
| [Ambil Tag Proyek](https://platform.claude.com/docs/id/api/beta/organization/apps/projects/tags/retrieve) | `GET /projects/{claude_project_id}/tags` |
| [Perbarui Tag Proyek](https://platform.claude.com/docs/id/api/beta/organization/apps/projects/tags/update) | `POST /projects/{claude_project_id}/tags` |

## Batasan

Tag proyek memiliki batasan berikut:

| Apa | Batas |
| ----- | ----- |
| Kunci tag aktif dalam suatu organisasi | 64 |
| Tag pada suatu proyek setelah permintaan, termasuk tag yang kunci tag-nya diarsipkan | 16 |
| Kunci tag dalam satu permintaan untuk mengatur tag, termasuk penghapusan | 64 |
| Nilai aktif dalam daftar suatu kunci tag | 250.000 |

## Aturan untuk nama kunci tag dan nilai

Aturan berikut berlaku untuk nama dan nilai yang Anda kirim:

* **Kecocokan persis:** Nama dalam `tags` harus cocok persis dengan `key` suatu kunci tag, termasuk huruf besar/kecil. API membandingkan nilai dengan cara yang sama. Teks yang sama dalam dua bentuk Unicode dihitung sebagai dua nilai.

* **Karakter:** Suatu nilai harus memenuhi aturan berikut:

  * Memiliki 1–256 karakter dan dapat berisi spasi dan koma.
  * Tidak boleh diawali atau diakhiri dengan whitespace atau diawali dengan `anthropic:`, tanpa membedakan huruf besar/kecil.
  * Tidak boleh berisi tab, baris baru, karakter kontrol lainnya, atau karakter tak terlihat, seperti spasi lebar-nol atau penggabung di dalam emoji gabungan.

## Jika kunci tag atau nilai diarsipkan

Pengarsipan tidak mengubah proyek apa pun: proyek tetap memiliki tag yang sudah dimilikinya, dan API tetap mengembalikannya. Apa yang masih dapat Anda lakukan bergantung pada apa yang diarsipkan:

* **Nilai yang sudah dimiliki suatu proyek:** Mengirimkannya lagi tidak mengubah apa pun dan selalu berhasil, bahkan jika kunci tag atau nilainya diarsipkan.
* **Kunci tag yang diarsipkan:** Anda dapat menghapus nilainya dari suatu proyek. Anda tidak dapat memberi proyek nilai baru untuk kunci tag tersebut atau menambahkan nilai ke daftarnya.
* **Nilai yang diarsipkan:** Anda tidak dapat mengaturnya pada proyek yang belum memilikinya.
* **Kunci tag yang dialihkan ke nilai apa pun:** Kunci tag tersebut tetap mempertahankan daftarnya, tetapi API tidak mengembalikan daftar itu. Nilai yang diarsipkan dalam daftar tetap ditolak.

## Kapan laporan menampilkan tag proyek

Suatu perubahan dapat memerlukan beberapa jam untuk muncul di laporan. Sampai saat itu, laporan dapat menampilkan penggunaan selanjutnya di bawah nilai sebelumnya atau tanpa nilai. Laporan biasanya memperbaikinya dalam 1 atau 2 hari.

## Apa yang dapat diubah oleh kunci Admin API

Kunci Admin API dengan scope tag proyek tidak terikat pada batasan yang dimiliki pengguna di claude.ai:

* **Proyek yang tidak dapat Anda edit:** Kunci Admin API membaca dan mengatur tag pada proyek di seluruh organisasinya, termasuk proyek pribadi, kecuali [proyek yang mengembalikan error `404`](https://platform.claude.com/docs/id/manage-claude/project-tags#which-projects-can-have-tags). Di claude.ai, hanya orang yang dapat mengedit suatu proyek yang dapat mengatur tag-nya.
* **Kunci tag wajib:** Kunci Admin API dapat menghapus nilai dari kunci tag yang diwajibkan organisasi Anda pada proyek yang baru dibuat. Di claude.ai, pengguna dapat mengubah nilai tersebut tetapi tidak dapat menghapusnya. API tidak menyebutkan kunci tag mana yang wajib.

Kunci Admin API yang hanya memiliki `write:project_tags` tetap dapat melihat tag suatu proyek, karena setiap permintaan yang mengatur atau menghapus tag mengembalikan semua tag tersebut.

## Apa yang tetap di claude.ai

Admin API tidak dapat membuat kunci tag atau proyek. Pemilik organisasi juga melakukan tugas-tugas berikut dari [halaman tag](https://claude.ai/admin-settings/tags) di claude.ai:

* Mengarsipkan atau memulihkan kunci tag
* Mengarsipkan atau memulihkan nilai dalam daftar suatu kunci tag
* Mengalihkan kunci tag antara **Predefined values only** dan **Any value**
* Menjadikan kunci tag wajib pada proyek yang baru dibuat
* Mengizinkan kunci tag pada chat dan sesi atau mewajibkannya pada chat dan sesi baru

## Batas laju

Endpoint ini diperhitungkan dalam [“rate limit” (batas laju) Admin API](https://platform.claude.com/docs/id/manage-claude/user-management#rate-limits) organisasi Anda. Setiap permintaan menyebutkan satu proyek atau menambahkan satu nilai, jadi perhitungkan batas tersebut saat Anda merencanakan pekerjaan massal.

Untuk mengetahui error mana yang permintaannya perlu dikirim ulang, lihat [Permintaan mengembalikan error `429` atau `503`](https://platform.claude.com/docs/id/manage-claude/project-tags/troubleshooting#retryable-errors). Untuk proyek yang baru saja dibuat, lihat [Permintaan untuk satu proyek atau kunci tag mengembalikan error `404`](https://platform.claude.com/docs/id/manage-claude/project-tags/troubleshooting#one-request-returns-404).

## Aktivitas Activity Feed

Setiap permintaan yang mengubah sesuatu menambahkan satu aktivitas ke [Compliance API Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) organisasi Anda. `type`-nya adalah `claude_project_tag_key_values_updated` saat Anda menambahkan nilai dan `claude_project_tags_updated` saat Anda mengatur atau menghapus tag. Untuk field-nya, lihat [Kueri aktivitas kepatuhan](https://platform.claude.com/docs/id/api/compliance/activities/list).

Jika suatu permintaan mengembalikan error `503` tetapi tetap melakukan perubahan, Activity Feed mungkin tidak memiliki aktivitas untuknya.

## Aturan untuk kode yang memanggil endpoint ini

Ikuti aturan berikut dalam kode yang memanggil endpoint tag proyek:

* Cantumkan kunci tag Anda di awal setiap eksekusi. Jika permintaan tersebut mengembalikan error `404`, hentikan eksekusi (lihat [Setiap permintaan mengembalikan error `404`](https://platform.claude.com/docs/id/manage-claude/project-tags/troubleshooting#every-request-returns-404)).
* Jangan menyimpan `allow_any_value` di antara eksekusi. Pemilik dapat mengubahnya kapan saja.
* Perlakukan ID proyek sebagai string buram (opaque), dan kirimkan tanpa diubah.
