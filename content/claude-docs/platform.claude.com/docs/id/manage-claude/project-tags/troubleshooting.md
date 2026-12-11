---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/project-tags/troubleshooting
fetched_at: 2026-12-11T02:15:53.901275Z
sha256: fd5e0dec474339c0c9e54cd8fe5709c1f6a07a5476e94fe1762145c493087c3c
---

---
title: Pemecahan masalah tag proyek
url: https://platform.claude.com/docs/id/manage-claude/project-tags/troubleshooting
description: Perbaiki error dari Admin API untuk tag proyek, dan cari tahu mengapa laporan menampilkan penggunaan di bawah nilai yang tidak terduga.
featureMetadata:
  status: beta
  betaHeader: ce-project-tags-2026-10-09
---

Halaman ini mencantumkan error yang dikembalikan Admin API untuk [tag proyek](https://platform.claude.com/docs/id/manage-claude/project-tags) dan hasil tidak terduga yang dapat Anda lihat di laporan.

## Setiap permintaan mengembalikan error `404`

[Cantumkan kunci tag Anda](https://platform.claude.com/docs/id/manage-claude/project-tags#list-your-tag-keys) dengan kunci Admin API dan header yang sama. Error `404` di sana berarti endpoint tidak tersedia untuk permintaan tersebut. Periksa penyebab berikut:

* **Header beta tidak ada:** Kirimkan header tersebut pada setiap permintaan. Lihat [Sebelum Anda memulai](https://platform.claude.com/docs/id/manage-claude/project-tags#before-you-begin).
* **Kunci Admin API berasal dari organisasi induk:** Gunakan kunci dari organisasi yang memiliki proyek tersebut.
* **Organisasi Anda tidak memiliki akses:** Lihat [Ketersediaan tag proyek](https://platform.claude.com/docs/id/manage-claude/project-tags#availability).

## Permintaan untuk satu proyek atau kunci tag mengembalikan error `404`

Periksa ID-nya, karena API tidak dapat menemukan kunci tag atau proyek tersebut. Lihat [Proyek mana yang dapat memiliki tag](https://platform.claude.com/docs/id/manage-claude/project-tags#which-projects-can-have-tags).

Untuk proyek yang baru saja dibuat, permintaan dapat mengembalikan error `404` untuk waktu singkat, jadi kirimkan lagi. SDK tidak mencobanya ulang. Jangan mencoba ulang error `404` lainnya untuk proyek.

## Permintaan mengembalikan error `400` atau `403` dengan kode error

Error memiliki [bentuk error standar](https://platform.claude.com/docs/id/api/errors#error-shapes). Banyak error `400` dan `403` menyebutkan apa yang salah di `error.details.error_code`:

```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "tags: every key must name a tag key defined in claude.ai's settings",
    "details": {
      "error_code": "unknown_tag_key"
    }
  },
  "request_id": "req_018EeWyXxfu5pfWkrYcMdjWG"
}
```

Berikut adalah nilai `error_code` yang paling mungkin Anda dapatkan:

| `error_code` | Status | Arti dan apa yang harus dilakukan |
| ----- | ----- | ----- |
| `unknown_tag_key` | `400` | Sebuah nama di `tags` bukan salah satu kunci tag organisasi Anda. [Cantumkan kunci tag Anda](https://platform.claude.com/docs/id/manage-claude/project-tags#list-your-tag-keys), dan cocokkan `key` dengan tepat. |
| `invalid_tag_value` | `400` | Sebuah nilai melanggar salah satu [aturan untuk nilai](https://platform.claude.com/docs/id/manage-claude/project-tags/rules-and-limits#rules-for-tag-key-names-and-values). Kirimkan nilai yang mengikuti aturan tersebut. |
| `tag_value_not_on_list` | `400` | Kunci tag hanya menerima nilai yang ada di daftarnya, dan nilai ini tidak aktif di sana. Tambahkan nilai tersebut, atau jika diarsipkan, minta pemilik untuk memulihkannya. |
| `tag_value_archived` | `400` | Kunci tag menerima nilai apa pun, tetapi nilai ini diarsipkan di daftar yang disimpannya. Gunakan nilai lain. |
| `tag_key_archived` | `400` | Kunci tag diarsipkan. Lihat [Jika kunci tag atau nilai diarsipkan](https://platform.claude.com/docs/id/manage-claude/project-tags/rules-and-limits#if-a-tag-key-or-a-value-is-archived). |
| `tag_key_not_list` | `400` | Kunci tag menerima nilai apa pun, sehingga Anda tidak dapat mencantumkan nilainya atau menambahkan nilai lain. Atur nilai pada proyek tanpa menambahkannya. |
| `too_many_listed_tag_values` | `400` | Daftar telah mencapai [batas nilai aktif](https://platform.claude.com/docs/id/manage-claude/project-tags/rules-and-limits#limits). Pemilik dapat mengarsipkan nilai di claude.ai. |
| `ip_not_in_allowed_range` | `403` | Permintaan berasal dari luar [allowlist IP](https://platform.claude.com/docs/id/manage-claude/ip-allowlist#claude-enterprise) organisasi Anda. Kirimkan dari alamat yang diizinkan. |

Error ini tidak menyebutkan tag mana yang menyebabkannya. Untuk mengetahuinya, kirimkan tag satu per satu. Setiap permintaan yang diterima API langsung berlaku, sehingga proyek dapat berakhir hanya dengan sebagian tag.

## Permintaan mengembalikan error `400` atau `403` tanpa kode error

Sebagian besar error lainnya, termasuk error `404`, tidak memiliki objek `details`. Untuk error `400` atau `403`, periksa penyebab berikut:

* **`400`:** Body atau parameter query tidak valid, atau permintaan melanggar [batas kunci tag](https://platform.claude.com/docs/id/manage-claude/project-tags/rules-and-limits#limits) dalam satu permintaan atau tag pada satu proyek. ID tanpa prefiks yang diharapkan endpoint, seperti ID di URL proyek klasik, juga mengembalikan error `400`.
* **`403`:** Kunci Admin API tidak memiliki scope yang dibutuhkan permintaan.

## Permintaan mengembalikan error `429` atau `503`

Coba ulang error ini sebagai berikut:

* **Error `429`:** Tunggu selama jumlah detik di header `retry-after`, lalu kirimkan permintaan lagi.
* **Error `503`:** Kirimkan permintaan lagi. Setelah error `503` pada permintaan `POST`, perubahan mungkin sudah diterapkan, dan pengulangan akan menghasilkan hasil yang sama.

## Laporan menampilkan nilai sebelumnya atau tidak ada nilai

Jika Anda baru saja mengubah tag proyek, periksa laporan lagi nanti. Lihat [Kapan laporan menampilkan tag proyek](https://platform.claude.com/docs/id/manage-claude/project-tags/rules-and-limits#when-reports-show-a-tag). Jika tidak, periksa penyebab berikut:

* **Penggunaan terjadi sebelum tag:** Lihat [Mengatur tag proyek](https://platform.claude.com/docs/id/manage-claude/project-tags#set-a-projects-tags).
* **Penggunaan tidak memiliki proyek:** Lihat [Pertimbangan tag proyek](https://platform.claude.com/docs/id/manage-claude/project-tags#considerations).
* **Proyek telah di-upgrade:** Lihat [Proyek hasil upgrade](https://platform.claude.com/docs/id/manage-claude/project-tags/project-ids#upgraded-projects).
