---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/academy-enrollments/fields-and-rules
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 212df7ad8ffd5442c85d21ba59a510868800fb57a3df554b9061eb681a28bfc1
---

---
title: Field dan aturan pendaftaran Claude Academy
url: https://platform.claude.com/docs/id/manage-claude/academy-enrollments/fields-and-rules
description: Apa yang dimuat setiap field pendaftaran, pendaftaran mana yang dicantumkan oleh Admin API, apa yang dapat diatur oleh permintaan, dan cara memperbaiki error.
---

Halaman ini mencantumkan field, aturan, dan error yang berlaku saat Anda [membaca pendaftaran Claude Academy dengan Admin API](https://platform.claude.com/docs/id/manage-claude/academy-enrollments).

## Field pendaftaran

Ini adalah pendaftaran pada kursus yang belum diselesaikan oleh anggota:

```json Enrollment
{
  "type": "academy_enrollment",
  "id": "acen_01JABCDEFGHXYZ",
  "actor": {
    "type": "user_actor",
    "user_id": "user_01J3K4L5M6N7P8",
    "email_address": "sam@example.com"
  },
  "course_id": "acco_tk9do23ky8ac",
  "course_title": "Claude Code 101",
  "status": {
    "type": "in_progress"
  },
  "created_at": "2026-10-03T16:20:00Z",
  "updated_at": "2026-10-04T09:12:30.500000Z",
  "badge_issued_at": null
}
```

Pendaftaran memiliki field berikut. Waktu dinyatakan dalam UTC.

| Field | Deskripsi |
| ----- | ----- |
| `type` | `academy_enrollment` |
| `id` | ID pendaftaran. Seorang anggota memiliki paling banyak satu pendaftaran di setiap kursus. |
| `actor.type` | `user_actor`, untuk anggota. Anthropic dapat menambahkan jenis lain. |
| `actor.user_id` | Hanya untuk `user_actor`: ID pengguna anggota, yang juga dikembalikan oleh [Menampilkan daftar anggota](https://platform.claude.com/docs/id/manage-claude/user-management#list-members) |
| `actor.email_address` | Hanya untuk `user_actor`: alamat email terverifikasi anggota, atau `null` jika mereka tidak memilikinya |
| `course_id` | ID kursus |
| `course_title` | Judul kursus dalam bahasa Inggris, atau `null` jika kursus tidak ditawarkan kepada organisasi Anda |
| `status.type` | Sejauh mana kemajuan anggota. Lihat [Status pendaftaran](https://platform.claude.com/docs/id/manage-claude/academy-enrollments/fields-and-rules#statuses). |
| `status.completed_at` | Kapan anggota menyelesaikan kursus, atau `null` jika tanggalnya tidak diketahui. Hanya status `completed` yang memiliki field ini. |
| `created_at` | Kapan anggota pertama kali mendaftar. Pendaftaran yang berasal dari Skilljar, situs kursus sebelumnya, memiliki tanggal dari sana. |
| `updated_at` | Kapan Claude Academy mencatat pendaftaran, kapan status atau lencananya terakhir berubah, atau kapan anggota [memindahkannya ke organisasi Anda](https://platform.claude.com/docs/id/manage-claude/academy-enrollments/fields-and-rules#listed-enrollments), mana pun yang paling akhir |
| `badge_issued_at` | Kapan anggota memperoleh lencana kursus, atau `null` jika mereka tidak memilikinya |

Pendaftaran tidak mencakup skor, percobaan kuis, waktu yang dihabiskan, atau kemajuan melalui pelajaran kursus. Jangan gunakan `updated_at` (csharp, go: `UpdatedAt`; java: `updatedAt()`; php: `updatedAt`) untuk mengukur aktivitas, karena nilainya tidak berubah saat anggota menjalani pelajaran kecuali statusnya berubah.

## Status pendaftaran

Berikut adalah status-statusnya. Anthropic dapat menambahkan status lain, jadi perlakukan status yang tidak dikenali kode Anda sebagai belum selesai:

| `status.type` | Anggota |
| ----- | ----- |
| `enrolled` | Telah mendaftar, dan belum memulai pelajaran atau mengerjakan kuis di Claude Academy |
| `in_progress` | Telah memulai pelajaran atau mengerjakan kuis |
| `completed` | Telah menyelesaikan kursus. Status ini bersifat final. |
| `withdrawn` | Telah mengundurkan diri dari kursus |

## Parameter permintaan

`GET /v1/organizations/academy/enrollments` menerima parameter-parameter berikut. Semuanya opsional.

| Parameter | Deskripsi |
| ----- | ----- |
| `order_by` | `created_at` (default) atau `updated_at` |
| `order` | `desc` (default) atau `asc` |
| `limit` | Berapa banyak pendaftaran yang dimuat dalam satu halaman, dari 1 hingga 1.000. Default-nya adalah 20. |
| `page` | `next_page` dari respons sebelumnya. Kirimkan dengan filter dan urutan yang sama. Pada halaman terakhir, `next_page` bernilai `null`. |
| `updated_at[gte]`, `updated_at[gt]` | Waktu awal pembacaan. Parameter ini juga dapat mengembalikan pendaftaran yang terakhir berubah sedikit sebelum waktu tersebut. |
| `updated_at[lte]`, `updated_at[lt]` | Waktu akhir pembacaan |

Filter `updated_at` memerlukan `order_by=updated_at` dan waktu dengan zona waktu, seperti `2026-10-08T18:04:10Z`.

## Pendaftaran yang dicantumkan

Admin API mencantumkan pendaftaran anggota saat ini yang terhitung untuk organisasi Anda. Mana pun dari hal berikut yang terjadi lebih dulu menentukan di mana sebuah pendaftaran terhitung:

* **Anggota mendaftar kursus di Claude Academy:** Pendaftaran terhitung untuk organisasi atau akun pribadi tempat mereka masuk saat itu.
* **Anggota [memindahkan kursus dari Skilljar](https://academy.claude.com/help/faq#skilljar-progress):** Pendaftaran terhitung untuk organisasi atau akun pribadi tempat mereka masuk saat pertama kali memindahkan kursus. Jika salah satu kursus tersebut terhitung untuk organisasi Anda, kursus yang datang dari Skilljar di kemudian hari juga dapat terhitung.

Pendaftaran yang [dipindahkan anggota dari akun pribadi ke organisasi Anda](https://academy.claude.com/help/faq#move-course-to-organization) terhitung untuk organisasi Anda. Pendaftaran dihapus ketika anggota menghapus data Claude Academy mereka atau akun Claude mereka.

## Error

Error mengikuti format dalam [Error Claude API](https://platform.claude.com/docs/id/api/errors). Error berikut memerlukan solusi yang khusus untuk pendaftaran:

| Error | Penyebab | Solusi |
| ----- | ----- | ----- |
| 400 `this endpoint is not supported for this organization type` | Organisasi kunci bukan organisasi Claude Enterprise. | Gunakan kunci dari organisasi Claude Enterprise. |
| 401 | Kunci tersebut bukan kunci Admin API Enterprise, kunci telah dinonaktifkan atau dihapus, atau hanya sebagian kunci yang dikirim. | Kirim kunci Admin API Enterprise yang aktif secara utuh. Kunci Admin API Console atau kunci API pengembang tidak berfungsi. |
| 403 `Missing required scopes. Got: {scopes} Needed: {scopes}` | Kunci tidak memiliki scope `read:academy`. | [Buat kunci](https://platform.claude.com/docs/id/manage-claude/academy-enrollments#before-you-begin) dengan scope tersebut. |
| 404 | Kunci tersebut untuk [organisasi induk](https://platform.claude.com/docs/id/manage-claude/enterprise-admin-api-key-scopes#which-organizations-a-key-reaches). | Gunakan kunci yang dibuat di claude.ai dalam organisasi yang pendaftarannya Anda inginkan. |
| 404 | Organisasi Anda mengaktifkan kesiapan HIPAA. | Tidak ada. Endpoint tidak tersedia untuk organisasi Anda. |
| 429 | Organisasi Anda mengirim terlalu banyak permintaan. Endpoint ini memiliki batasnya sendiri selain [batas laju Admin API](https://platform.claude.com/docs/id/manage-claude/user-management#rate-limits). | Tunggu selama jumlah detik dalam header `retry-after` lalu coba lagi. Kirim satu permintaan dalam satu waktu. |

Kedua error 404 tersebut sama, jadi periksa kedua penyebabnya.
