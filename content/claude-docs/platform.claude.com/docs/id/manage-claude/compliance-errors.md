---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/compliance-errors
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 2900b2b4946bf11c8b6fca182a3c72fd4b40eeb7eccf68926e43bcf08ab79bdc
---

---
title: Menangani error Compliance API
url: https://platform.claude.com/docs/id/manage-claude/compliance-errors
description: Respons error Compliance API berdasarkan kode status HTTP, beserta penyebab dan perbaikan untuk masing-masing.
---

<Note>
  Untuk mengaktifkan Compliance API, lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access).
</Note>

Halaman ini mencantumkan respons error Compliance API yang umum berdasarkan kode status HTTP, beserta penyebab dan perbaikan untuk masing-masing.

Compliance API mengembalikan error dalam format standar yang dijelaskan di [Error Claude API](https://platform.claude.com/docs/id/api/errors): kode status non-2xx, header respons `request-id`, dan body JSON dengan objek `error` yang berisi `type` dan `message`. Sertakan nilai header `request-id` saat Anda mengeskalasi ke tim dukungan.

```json
{
  "error": {
    "type": "permission_error",
    "message": "Missing required scopes. Got: ['read:compliance_activities'] Needed one of: ['read:compliance_user_data', 'read:org_audit']"
  }
}
```

Di halaman ini, sesi lokal berjalan di mesin pengguna dan sesi jarak jauh berjalan di cloud; lihat [Mengambil transkrip sesi](https://platform.claude.com/docs/id/manage-claude/compliance-sessions).

Cocokkan berdasarkan kode status HTTP dan `error.type`, bukan berdasarkan string pesan. Pesan cukup stabil untuk disalin ke runbook tetapi mungkin diubah susunan katanya seiring waktu; kode status dan nilai type adalah bagian dari kontrak API. Beberapa respons yang memiliki kode status dan type yang sama dibedakan oleh kode error di `error.details.error_code` jika respons membawanya, dan jika tidak, oleh pesannya; masing-masing disebutkan di tempat yang relevan.

Tabel berikut memberi tahu Anda apakah perlu mencoba ulang. Setiap bagian berikutnya menunjukkan body error secara verbatim dan perbaikannya.

| Status | Coba ulang? | Kapan |
| ----- | ----- | ----- |
| [400 Bad Request](https://platform.claude.com/docs/id/manage-claude/compliance-errors#400-bad-request) | Tidak | Perbaiki permintaan, atau aktifkan Compliance API jika pesan menyatakan API tersebut tidak diaktifkan, lalu kirim ulang. Jika `error.details.error_code` adalah `transcript_page_read_limit_exceeded` (pesan menyatakan bahwa satu halaman transkrip sesi terlalu besar untuk dibaca), jangan kirim ulang permintaan yang sama; [Halaman transkrip terlalu besar](https://platform.claude.com/docs/id/manage-claude/compliance-errors#transcript-page-too-large) menjelaskan apa yang harus dilakukan sebagai gantinya. Jika kode tersebut adalah `api_key_not_restricted_to_organization`, buat kunci baru, seperti yang dijelaskan di [Kunci tidak dibatasi untuk organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-errors#key-not-restricted-to-the-organization). |
| [401 Unauthorized](https://platform.claude.com/docs/id/manage-claude/compliance-errors#401-unauthorized) | Tidak | Kunci tidak dikenali, telah dinonaktifkan, atau telah kedaluwarsa; aktifkan kembali atau ganti kunci tersebut, lalu kirim ulang. |
| [403 Forbidden](https://platform.claude.com/docs/id/manage-claude/compliance-errors#403-forbidden) | Tidak | Buat kunci yang membawa scope yang hilang atau gunakan jenis kunci yang tepat, lalu kirim ulang. Untuk 403 dari penghapusan proyek atau file, lihat juga [Penghapusan ditolak oleh pengaturan organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-errors#delete-refused-by-organization-settings). |
| [404 Not Found](https://platform.claude.com/docs/id/manage-claude/compliance-errors#404-not-found) | Biasanya tidak | Pesan yang menyebutkan nama sumber daya biasanya berarti sumber daya tersebut telah dihapus atau tidak pernah ada; hapus dari antrean Anda. Untuk pengecualiannya, lihat [404 yang memiliki arti lain](https://platform.claude.com/docs/id/manage-claude/compliance-errors#404-not-found). |
| [409 Conflict](https://platform.claude.com/docs/id/manage-claude/compliance-errors#409-conflict) | Tidak | Permintaan bertentangan dengan status sumber daya saat ini; selesaikan konflik tersebut (misalnya dengan melepaskan sumber daya turunan), lalu coba ulang. |
| [429 Too Many Requests](https://platform.claude.com/docs/id/manage-claude/compliance-errors#429-too-many-requests) | Ya, setelah `retry-after` | Tunggu selama jumlah detik di `retry-after`, lalu coba ulang; jangan majukan kursor Anda. |
| [500 Internal Server Error](https://platform.claude.com/docs/id/manage-claude/compliance-errors#500-internal-server-error) | Bergantung pada `x-should-retry` | Periksa header respons `x-should-retry` sebelum mencoba ulang. |
| [502, 503, 504, 529](https://platform.claude.com/docs/id/manage-claude/compliance-errors#500-internal-server-error) | Ya, dengan backoff | Error ini bersifat sementara. Coba ulang dengan exponential backoff, tetapi tidak ketika `x-should-retry` bernilai `false`. Untuk pengecualiannya, lihat [Sesi lokal untuk sementara tidak tersedia](https://platform.claude.com/docs/id/manage-claude/compliance-errors#local-sessions-temporarily-unavailable), [Penghapusan tidak dijalankan](https://platform.claude.com/docs/id/manage-claude/compliance-errors#delete-not-run), dan [Error Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/results-reference#handle-errors). |

## 400 Bad Request

Permintaan valid secara sintaksis, tetapi server menolak sebuah parameter atau sebuah header, atau Compliance API tidak diaktifkan untuk organisasi tersebut. Perbaiki penyebab yang disebutkan dalam pesan dan kirim ulang. Ada satu 400 yang berbeda: [Halaman transkrip terlalu besar](https://platform.claude.com/docs/id/manage-claude/compliance-errors#transcript-page-too-large). Endpoint messages sesi lokal dapat mengembalikannya untuk satu halaman dari sesi yang sangat besar, bahkan ketika setiap parameter valid. Entri untuk error tersebut menjelaskan apa yang harus dilakukan alih-alih mengirim ulang.

### Compliance API belum diaktifkan

**Tipe:** `invalid_request_error`

```text wrap
Compliance API is not enabled for this organization
```

**Penyebab:** Kunci valid, tetapi Compliance API belum diaktifkan untuk organisasi atau organisasi induk tempat kunci tersebut berada. Setiap endpoint mengembalikan respons ini hingga API diaktifkan, dan akan mengembalikannya lagi jika administrator menonaktifkan API tersebut.

Pengecualiannya adalah [organisasi Claude Console tertaut dengan Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#linked-organizations-with-efs). Selama Compliance API organisasi induknya nonaktif, endpoint yang tercantum di sana tetap berfungsi untuk organisasi tersebut.

**Perbaikan:** Aktifkan Compliance API dengan mengikuti [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api), lalu kirim ulang permintaan.

### Kunci tidak dibatasi untuk organisasi

**Tipe:** `invalid_request_error`

**Kode error:** `api_key_not_restricted_to_organization`, dikembalikan di `error.details.error_code`

```text wrap
The Compliance API is on for this organization and off for its parent organization, and this key is not restricted to this organization. Create a new key restricted to this organization.
```

**Penyebab:** Kunci dibuat di [organisasi Claude Console tertaut dengan Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#linked-organizations-with-efs) sebelum Compliance API diaktifkan khusus untuk organisasi tersebut. Kunci semacam itu dapat mencakup setiap organisasi di bawah organisasi induk.

**Perbaikan:** [Buat kunci Admin API Console baru](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#create-an-admin-api-key) di organisasi tersebut, lalu kirim ulang permintaan. Kunci baru tersebut dibatasi untuk organisasi tersebut.

### Header versi hilang atau tidak valid

**Tipe:** `invalid_request_error`

```text wrap
anthropic-version: header is required
```

```text wrap
anthropic-version: "2026-10" is not a valid version
```

**Penyebab:** Pesan pertama berarti bahwa permintaan tidak menyertakan header `anthropic-version`. Hanya beberapa endpoint yang mengembalikan pesan ini, seperti [endpoint Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/results-reference#request). Untuk perilaku endpoint lainnya, lihat [Pembuatan versi](https://platform.claude.com/docs/id/manage-claude/compliance-api#versioning). Pesan kedua berarti bahwa nilainya kosong atau bukan versi yang tersedia. Setiap endpoint mengembalikan pesan ini, yang menampilkan kembali nilai yang dikirim.

**Perbaikan:** Pada setiap permintaan, atur `anthropic-version` ke versi yang tercantum di [Versi API](https://platform.claude.com/docs/id/api/versioning).

### Parameter query tidak dikenal

**Tipe:** `invalid_request_error`

```text wrap
Unknown query parameter: 'created_at[gte]'. Did you mean 'created_at.gte'?
```

**Penyebab:** Permintaan menyertakan parameter query yang tidak didefinisikan oleh endpoint; Compliance API menolak parameter yang tidak dikenali alih-alih mengabaikannya. Pesan menyebutkan nama parameter tersebut dan, untuk kesalahan yang nyaris benar seperti notasi kurung siku sebagai pengganti titik atau akhiran `[]` yang hilang, menyarankan nama yang didefinisikan.

**Perbaikan:** Gunakan nama parameter yang ditampilkan di halaman [referensi Compliance API](https://platform.claude.com/docs/id/api/compliance) untuk endpoint tersebut. Filter rentang menggunakan notasi titik (misalnya, `created_at.gte`), filter array menggunakan akhiran `[]` (misalnya, `activity_types[]`), dan parameter paginasi adalah `after_id`, `before_id`, atau `page`, tergantung pada endpoint-nya. [API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api) adalah pengecualiannya: filter rentangnya menggunakan kurung siku (misalnya, `updated_at[gte]`).

### Nilai parameter tidak valid

**Tipe:** `invalid_request_error`

```text wrap
limit: Input should be less than or equal to 1000
```

```text wrap
created_at.gte: Input should be a valid datetime or date, invalid character in year
```

```text wrap
activity_types[].0: Input is not one of the permitted values.
```

**Penyebab:** Nilai sebuah parameter query gagal validasi. Pesan diawali dengan nama parameter (diikuti posisi elemen untuk parameter array), lalu menyatakan batasan yang gagal dipenuhi. Tiga kasus umum ditampilkan: `limit` di atas nilai maksimum endpoint (angka dalam pesan adalah nilai maksimum endpoint tersebut), nilai `created_at.*` atau `updated_at.*` yang tidak dapat di-parse sebagai tanggal atau timestamp, dan nilai `activity_types[]` yang bukan merupakan jenis aktivitas yang didukung.

**Perbaikan:** Perbaiki parameter yang disebutkan dalam pesan. Setiap endpoint list memiliki rentang `limit` sendiri; lihat batasan parameter di halaman [referensi Compliance API](https://platform.claude.com/docs/id/api/compliance) yang sesuai. Kirim timestamp dalam format RFC 3339 dengan offset UTC eksplisit, misalnya, `2024-03-01T00:00:00Z` atau `2024-03-01T00:00:00+00:00`; daftar sesi lokal menolak timestamp tanpa offset (`created_at.gte: Input should have timezone info`). Untuk nilai `activity_types[]` yang didukung, lihat [Mengkueri aktivitas kepatuhan](https://platform.claude.com/docs/id/api/compliance/activities/list).

Daftar sesi lokal (`GET /v1/compliance/apps/sessions/local`) juga mengembalikan 400 `invalid_request_error` ketika Anda memberikan batas bawah (`created_at.gte` atau `created_at.gt`) dan batas atas (`created_at.lt` atau `created_at.lte`) dan batas atas tidak lebih lambat dari batas bawah. Kedua batas hanya boleh bernilai sama untuk `created_at.gte` dengan `created_at.lte`. Pesan menyebutkan kedua parameter tersebut, misalnya:

```text wrap
created_at.lt must be strictly after created_at.gte.
```

```text wrap
created_at.lte must be at or after created_at.gte.
```

Kirim batas atas yang lebih lambat dari batas bawah, atau hilangkan salah satu batas.

Endpoint transkrip sesi (`GET /v1/compliance/apps/sessions/local/{session_id}/messages` dan `GET /v1/compliance/apps/sessions/remote/{session_id}/messages`) memvalidasi parameter pemotongannya dengan cara yang sama: `tool_use_input_max_bytes` dan `tool_result_max_bytes` masing-masing menerima jumlah byte positif atau `-1` (nilai maksimum server), sehingga nilai seperti `0` mengembalikan 400 `invalid_request_error` yang sama.

### Kursor paginasi tidak valid

**Tipe:** `invalid_request_error`

```text wrap
Invalid activity_id format: 'activity_invalid123'
```

```text wrap
Invalid pagination cursor for 'after_id'
```

**Penyebab:** Sebuah “pagination cursor” (kursor paginasi) tidak dapat didekode. Pada Activity Feed, nilai `after_id` atau `before_id` yang bukan kursor yang diterbitkan oleh API maupun ID aktivitas yang terbentuk dengan benar akan mengembalikan body pertama, yang menampilkan kembali nilai yang dikirim. Pada endpoint chat dan pesan chat, nilai `after_id` atau `before_id` yang tidak dapat didekode akan mengembalikan body kedua, yang menyebutkan nama parameternya.

**Perbaikan:** Perlakukan kursor paginasi sebagai string buram (opaque). Selalu salin nilai `first_id` atau `last_id` yang dikembalikan oleh halaman sebelumnya; berhenti ketika `has_more` bernilai `false`. Jangan membuat kursor dari ID objek.

Endpoint direktori, proyek, dan sesi (organisasi, pengguna, peran, izin peran, grup, anggota grup, proyek, lampiran proyek, sesi lokal dan jarak jauh, serta pesan sesi) melakukan paginasi dengan token `page` yang buram alih-alih `after_id` dan `before_id`. Saran yang sama berlaku: teruskan nilai `next_page` dari respons sebelumnya tanpa diubah, dan berhenti ketika `has_more` bernilai `false` (atau, pada endpoint sesi, yang tidak mengembalikan `has_more`, ketika `next_page` bernilai `null`). Token `page` yang salah bentuk mengembalikan 400 `invalid_request_error` yang sama seperti `after_id` atau `before_id` yang salah bentuk, dengan pesan yang spesifik untuk endpoint tersebut.

Dua endpoint sesi lokal yang berpaginasi (list dan endpoint messages) mengembalikan 400 `invalid_request_error` berikut untuk nilai `page` apa pun yang tidak dapat didekode. Contohnya termasuk token yang terpotong atau diubah setelah Anda menyimpannya, dan token yang diterbitkan oleh endpoint berbeda atau di bawah organisasi induk berbeda. Pada endpoint messages sesi lokal (`GET /v1/compliance/apps/sessions/local/{session_id}/messages`), setiap kursor `page` juga terikat pada sesi dan `order` yang menjadi dasar penerbitannya, sehingga kursor yang diterbitkan untuk sesi atau urutan pengurutan yang berbeda mengembalikan body yang sama:

```text wrap
The page parameter is not a valid cursor for this request.
```

Kursor pada endpoint messages juga kedaluwarsa 24 jam setelah penelusuran (satu kali lintasan melalui halaman-halaman) dimulai. Kursor yang kedaluwarsa mengembalikan:

```text wrap
The page cursor has expired. Restart the walk without a page parameter; results will reflect the current retention boundary.
```

Untuk body pertama, kirim ulang nilai `next_page` yang tidak dimodifikasi dari respons sebelumnya ke endpoint dan sesi yang menerbitkannya. Untuk kursor yang kedaluwarsa, mulai ulang tanpa parameter `page`; penelusuran baru mencerminkan batas retensi yang berlaku saat penelusuran dimulai, sehingga pesan yang telah melewati periode retensi dalam rentang waktu tersebut tidak lagi dikembalikan (lihat [Mengambil transkrip sesi lokal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-a-local-session-transcript)).

### Filter proyek tidak valid

**Tipe:** `invalid_request_error`

```text wrap
project_ids[] holds a value that is not a valid project id.
```

```text wrap
project_ids[] does not take this kind of project yet. Each session names its project in claude_project_id.
```

```text wrap
project_ids[] cannot be combined with user_ids[].
```

```text wrap
project_ids[] requires exactly one organization_ids[] value.
```

```text wrap
The projects in project_ids[] have too many sessions to list by project. Send fewer projects, or list without project_ids[]: each session names its project in claude_project_id.
```

**Penyebab:** `GET /v1/compliance/apps/sessions/remote` dipanggil dengan filter `project_ids[]` yang tidak dapat diterapkannya. Body kedua berarti bahwa sebuah nilai adalah ID proyek klasik. Filter ini hanya menerima ID proyek dalam pengalaman Projects baru. Body terakhir berarti bahwa proyek-proyek yang disebutkan secara keseluruhan berisi lebih dari 5.000 sesi. Ketika permintaan menyebutkan satu proyek, kalimat kedua dari body tersebut diawali dengan `List without project_ids[]`.

**Perbaikan:** Ikuti aturan di [Mencantumkan sesi proyek](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#list-a-projects-sessions). Dua dari body tersebut memiliki perbaikannya sendiri:

* Untuk body kedua, cantumkan tanpa filter. Cocokkan berdasarkan `claude_project_id` setiap sesi.
* Untuk body terakhir, lakukan hal yang sama, atau kirim lebih sedikit proyek.

Daftar tanpa filter tidak menyertakan beberapa sesi, seperti yang dijelaskan di bagian tersebut.

### Urutan atau filter sesi jarak jauh tidak valid

**Tipe:** `invalid_request_error`

```text wrap
order_by=updated_at requires updated_at.gte or updated_at.gt, and allows no other filter except organization_ids[].
```

```text wrap
With order_by=updated_at, updated_at.gte or updated_at.gt must be within the last 30 days. To read older sessions, use order_by=created_at.
```

```text wrap
updated_at filters require order_by=updated_at, which takes updated_at.gte and updated_at.gt.
```

**Penyebab:** `GET /v1/compliance/apps/sessions/remote` dipanggil dengan filter yang tidak diizinkan oleh nilai `order_by`-nya. Atau endpoint tersebut dipanggil dengan `order_by=updated_at` tanpa `updated_at.gte` atau `updated_at.gt`, atau dengan batas halaman pertama yang lebih dari 30 hari yang lalu.

**Perbaikan:** Ikuti aturan di [Melakukan polling sesi dengan aktivitas baru](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#poll-for-sessions-with-new-activity). Untuk membaca sesi yang lebih lama, cantumkan dalam urutan default. Batas atas (`updated_at.lt` dan `updated_at.lte`) tidak tersedia.

### ID file tidak valid

**Tipe:** `invalid_request_error`

```text wrap
Invalid claude_gen_file_id format: 'claude_file_01Qm7RzKdTgWnYbVx3HcLpE5'
```

```text wrap
Invalid claude_file_id format: 'claude_gen_file_01TbR8wAcCeFhJkLnPqStUvX'
```

**Penyebab:** ID di path tidak dalam bentuk yang diterima oleh endpoint. Endpoint file yang dihasilkan (`/v1/compliance/apps/chats/generated-files/*`) hanya menerima ID `claude_gen_file_...` dan mengembalikan body pertama untuk nilai lain apa pun. Endpoint file (`/v1/compliance/apps/chats/files/*`) hanya menerima ID `claude_file_...` dan ID `claude_proj_file_...` dari file dalam pengalaman Projects baru, dan mengembalikan body kedua untuk nilai lain apa pun. Array `generated_files` pada pesan chat dapat berisi ID `claude_gen_file_...` maupun `claude_file_...`.

**Perbaikan:** Pilih endpoint berdasarkan prefiks ID, bukan berdasarkan array asal ID tersebut; lihat [Mengambil file dan artifact](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#retrieve-files-and-artifacts). Jika prefiks sudah sesuai dengan endpoint, berarti ID telah terpotong atau diubah; salin kembali dari respons yang mengembalikannya.

### Halaman transkrip terlalu besar

**Tipe:** `invalid_request_error`

**Kode error:** `transcript_page_read_limit_exceeded`, dikembalikan di `error.details.error_code`

```text wrap
This page of the session's transcript is too large to read, and retrying will not help. If you are reading newest first (order=desc), read this session oldest first instead: omit the order and page parameters, then follow next_page.
```

**Penyebab:** `GET /v1/compliance/apps/sessions/local/{session_id}/messages` dapat mengembalikan error ini untuk satu halaman dari sesi yang sangat besar. Hanya endpoint ini yang mengembalikan error ini. Error ini berbagi tipe `invalid_request_error` dengan 400 lainnya, jadi identifikasi berdasarkan kode error-nya, bukan berdasarkan teks pesan, yang mungkin diubah susunan katanya.

**Perbaikan:** Jangan coba ulang permintaan. Jika permintaan menggunakan `order=desc`, baca sesi tersebut dari yang terlama terlebih dahulu:

* Mulai ulang penelusuran sesi tersebut (satu kali lintasan melalui halaman-halamannya; lihat [Mengambil transkrip sesi lokal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-a-local-session-transcript)) tanpa `order` (atau dengan `order=asc`) dan tanpa `page`, lalu ikuti `next_page` hingga bernilai `null`. Pesan yang sudah Anda simpan dari pembacaan terbaru-terlebih-dahulu mempertahankan `id` yang sama, jadi lakukan deduplikasi berdasarkan `id`.
* Atur timeout permintaan klien Anda setidaknya 5 menit untuk penelusuran ini.
* Menurunkan `limit` bukan cara yang andal untuk menghindari error ini.

Jika permintaan terlama-terlebih-dahulu mengembalikan error ini, jangan coba ulang juga. Simpan halaman yang sudah Anda baca, catat sesi tersebut sebagai tidak lengkap, lanjutkan dengan sisa ekspor Anda, dan hubungi perwakilan Anthropic Anda dengan menyertakan header respons `request-id`.

## 401 Unauthorized

Permintaan membawa Compliance Access Key (`sk-ant-api01-...`) atau kunci Admin API (`sk-ant-admin01-...`) yang tidak berhasil diautentikasi. Permintaan yang tidak membawa kunci, atau membawa kunci jenis lain, akan mengembalikan 404 ([Permintaan tidak terautentikasi](https://platform.claude.com/docs/id/manage-claude/compliance-errors#request-not-authenticated)) sebagai gantinya pada setiap endpoint kecuali pengaturan organisasi dan Security posture. Kunci valid dengan scope yang salah akan mengembalikan [403 Forbidden](https://platform.claude.com/docs/id/manage-claude/compliance-errors#403-forbidden).

Pembacaan pesan yang ditandai yang mengirimkan “access token” (token akses) tidak memerlukan kunci. Pembacaan tersebut mengembalikan error 401 ketika token tidak valid, kedaluwarsa, atau dicabut. Untuk perbaikannya, lihat [Pembacaan pesan mengembalikan error 401](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting#read-401).

### Kunci API tidak valid, dinonaktifkan, atau kedaluwarsa

**Tipe:** `authentication_error`

```text wrap
API key is invalid.
```

```text wrap
API key has been deactivated.
```

```text wrap
API key has expired.
```

**Penyebab:** `API key is invalid.` berarti nilai yang dikirim tidak cocok dengan kunci yang dapat digunakan, misalnya karena terpotong atau diubah saat disimpan. `API key has been deactivated.` berarti kunci telah dinonaktifkan atau dihapus. `API key has expired.` berarti tanggal kedaluwarsa kunci Admin API Console telah lewat; Compliance Access Key tidak dibuat dengan tanggal kedaluwarsa.

**Perbaikan:** Tangani setiap pesan sebagai berikut:

* Untuk `API key is invalid.`, bandingkan nilai yang dikirim klien Anda dengan secret yang Anda simpan saat kunci dibuat. Secret lengkap hanya ditampilkan sekali, jadi jika salinan yang Anda simpan salah, buat kunci baru.
* Untuk `API key has been deactivated.`, aktifkan kembali kunci jika kunci tersebut hanya dinonaktifkan. Aktifkan kembali Compliance Access Key di halaman [Pengaturan API](https://claude.ai/admin-settings/api-access) di claude.ai (**API** di bawah **Pengaturan organisasi**). Aktifkan kembali kunci Admin API Console di halaman [Kunci admin](https://platform.claude.com/keys/admin-keys) (`platform.claude.com/keys/admin-keys`) di Claude Console. Jika organisasi induk Anda terdaftar di [Centralized Management](https://support.claude.com/en/articles/18232924-get-started-with-centralized-management), pemilik organisasi induk mengaktifkan kembali kunci yang berlaku di semua organisasi. Pemilik melakukannya melalui [halaman Kunci API di admin.claude.com](https://admin.claude.com/api-keys). Kunci yang telah dihapus tidak dapat dipulihkan, jadi buat kunci baru.
* Untuk `API key has expired.`, buat kunci baru.

Untuk mengalihkan integrasi Anda ke kunci baru, lihat [Mengelola dan merotasi kunci](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#manage-and-rotate-keys).

## 403 Forbidden

Kunci di `x-api-key` valid tetapi tidak membawa scope yang diterima oleh endpoint. Pesan apa adanya menampilkan scope yang dibawa kunci dan scope yang diterima endpoint, sehingga Anda dapat memeriksanya tanpa membuka Claude Console atau claude.ai:

* **`Got:`** Kunci membawa scope-scope ini.
* **`Needed one of:`** Endpoint baca menerima salah satu dari scope-scope ini.
* **`Needed:`** Endpoint hapus memerlukan scope ini.

Pada endpoint baca, daftar `Needed one of:` juga mencakup `read:org_audit`. Scope audit hanya-baca ini mencakup setiap endpoint baca Compliance API (lihat [Scope kunci Admin API Enterprise](https://platform.claude.com/docs/id/manage-claude/enterprise-admin-api-key-scopes#across-several-apis)).

Scope Compliance Access Key tidak dapat diubah setelah dibuat. Untuk menambahkan scope, buat kunci baru.

Organisasi Claude Console mandiri adalah organisasi yang tidak memiliki organisasi induk. Organisasi tersebut tidak dapat membuat Compliance Access Key, sehingga perbaikan yang memerlukannya tidak berlaku untuk organisasi tersebut. Dengan kunci Admin API Console yang dibuat saat Compliance API diaktifkan, organisasi tersebut dapat mengkueri Activity Feed.

Pada API Safety Cases, perbaikannya bergantung pada apa yang Anda minta:

* **Safety Cases:** Buat [kunci Admin API Console](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#create-an-admin-api-key) saat API tersebut tersedia untuk organisasi Anda. Kunci yang dibuat sebelumnya akan mendapatkan error 403.
* **Pesan yang ditandai:** Error ini dapat memiliki penyebab dan pesan lain. Lihat [Pembacaan pesan mengembalikan error 403](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting#read-403).

Pada proyek dalam pengalaman Projects baru, penghapusan proyek dan file juga dapat mengembalikan 403 yang tidak berkaitan dengan scope. Respons ini biasanya membawa kode error. Lihat [Penghapusan ditolak oleh pengaturan organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-errors#delete-refused-by-organization-settings).

### Scope tidak memadai: Activity Feed

**Tipe:** `permission_error`

```text wrap
Missing required scopes. Got: ['read:compliance_user_data'] Needed one of: ['read:compliance_activities', 'read:org_audit']
```

**Penyebab:** Kunci tanpa `read:compliance_activities` digunakan untuk memanggil `GET /v1/compliance/activities`. Ada dua jalur umum yang menyebabkan error ini:

* Compliance Access Key (`sk-ant-api01-...`) dibuat tanpa scope `read:compliance_activities`.
* Kunci Admin API Console (`sk-ant-admin01-...`) dibuat saat Compliance API belum diaktifkan untuk organisasi. Kunci yang dibuat saat Compliance API belum diaktifkan tidak membawa scope tersebut; lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api).

**Perbaikan:** Scope Compliance Access Key tidak dapat diubah setelah dibuat. Buat kunci baru yang menyertakan `read:compliance_activities`, atau gunakan kunci Admin API Console. Lihat [Kunci mana yang Anda perlukan?](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#which-key-do-you-need) untuk kondisi di mana kunci Admin API membawa scope ini.

### Scope tidak memadai: data organisasi

**Tipe:** `permission_error`

```text wrap
Missing required scopes. Got: ['read:compliance_user_data'] Needed one of: ['read:compliance_org_data', 'read:org_audit']
```

**Penyebab:** Kunci tanpa `read:compliance_org_data` digunakan untuk memanggil endpoint organisasi, peran, grup, atau pengaturan efektif, atau endpoint Security posture. Ada dua jalur umum yang menyebabkan error ini:

* Compliance Access Key (`sk-ant-api01-...`) dibuat tanpa scope `read:compliance_org_data`.
* Kunci Admin API Console (`sk-ant-admin01-...`) digunakan. Kunci yang dibuat di halaman [Kunci admin](https://platform.claude.com/keys/admin-keys) di Claude Console tidak dapat memiliki `read:compliance_org_data`, sehingga tidak dapat membaca metadata organisasi.

**Perbaikan:** [Buat Compliance Access Key baru](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api) dengan `read:compliance_org_data` dipilih.

### Scope yang dihentikan: pengaturan organisasi

**Tipe:** `permission_error`

```text wrap
Missing required scopes. Got: ['read:compliance_org_settings'] Needed one of: ['read:compliance_org_data', 'read:org_audit']
```

**Penyebab:** Scope `read:compliance_org_settings` telah dihentikan dan tidak memberikan otorisasi untuk permintaan apa pun. `GET /v1/compliance/organizations/{organization_id}/settings` memerlukan `read:compliance_org_data`, scope yang sama dengan endpoint organisasi lainnya. Compliance Access Key yang hanya membawa `read:compliance_org_settings` mengembalikan error ini pada setiap panggilan ke endpoint pengaturan. Anda tidak dapat memilih atau memberikan scope yang dihentikan saat membuat kunci.

**Perbaikan:** Scope Compliance Access Key tidak dapat diubah setelah dibuat. [Buat Compliance Access Key baru](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api) dengan `read:compliance_org_data` dipilih, perbarui integrasi Anda agar menggunakannya, lalu hapus kunci lama. Kunci yang sudah membawa `read:compliance_org_data` tidak terpengaruh oleh penghentian ini.

### Scope tidak memadai: data pengguna

**Tipe:** `permission_error`

```text wrap
Missing required scopes. Got: ['read:compliance_activities'] Needed one of: ['read:compliance_user_data', 'read:org_audit']
```

**Penyebab:** Kunci tanpa `read:compliance_user_data` digunakan untuk memanggil endpoint chat, pesan, file, artifact, proyek, sesi, pengguna organisasi, preferensi pengguna, atau anggota grup. Ada dua jalur umum yang menyebabkan error ini:

* Compliance Access Key (`sk-ant-api01-...`) dibuat tanpa scope `read:compliance_user_data`.
* Kunci Admin API Console (`sk-ant-admin01-...`) digunakan. Kunci yang dibuat di halaman [Kunci admin](https://platform.claude.com/keys/admin-keys) di Claude Console tidak dapat memiliki `read:compliance_user_data`.

**Perbaikan:** Gunakan [Compliance Access Key](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api) yang dibuat di claude.ai dengan `read:compliance_user_data` dipilih. Jika permintaan memang seharusnya hanya untuk Activity Feed, arahkan kunci Admin API ke `GET /v1/compliance/activities` sebagai gantinya.

### Scope tidak memadai: hapus

**Tipe:** `permission_error`

```text wrap
Missing required scopes. Got: ['read:compliance_user_data'] Needed: ['delete:compliance_user_data']
```

**Penyebab:** Compliance Access Key tanpa `delete:compliance_user_data` digunakan untuk memanggil endpoint `DELETE` pada chat, file, proyek, atau artifact kode.

**Perbaikan:** [Buat Compliance Access Key baru](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api) dengan `delete:compliance_user_data` dipilih. Scope hapus terpisah dari `read:compliance_user_data` agar kunci audit hanya-baca tidak dapat menghapus konten.

### Penghapusan ditolak oleh pengaturan organisasi

**Tipe:** `permission_error`

**Kode error:** `organization_requires_own_api_key` atau `organization_compliance_restricted`, dikembalikan di `error.details.error_code`

```text wrap
The project's organization has compliance settings under which only an API key created in that organization can delete this kind of project. Nothing was deleted.
```

```text wrap
One of the organizations your API key reaches has compliance settings that do not allow this kind of project to be deleted through the Compliance API, so this request cannot tell whether the project exists. Nothing was deleted.
```

**Penyebab:** Pengaturan kepatuhan organisasi, bukan scope kunci, yang memblokir penghapusan. Hal ini dapat terjadi dengan salah satu panggilan berikut:

* `DELETE /v1/compliance/apps/projects/{project_id}` pada proyek dalam pengalaman Projects baru
* `DELETE /v1/compliance/apps/chats/files/{claude_file_id}` pada salah satu file proyek tersebut

Body yang ditampilkan adalah milik penghapusan proyek. Penghapusan file menyusun kata-katanya secara berbeda, jadi identifikasi setiap respons berdasarkan kode error-nya.

403 tanpa kode error dapat memiliki pesan yang diawali dengan `Your API key can delete this kind of`. Ini berarti bahwa kunci hanya dapat menghapus di organisasinya sendiri, yang tidak memuat proyek tersebut.

Di mana sebuah kunci dapat menghapus proyek dalam pengalaman Projects baru bergantung pada kuncinya:

* Compliance Access Key yang dibuat di claude.ai setelah Juni 2026 hanya menghapusnya di organisasi tempat kunci tersebut dibuat.
* Kunci yang [dibuat di admin.claude.com](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#keys-under-centralized-management) dan sebagian besar kunci lama yang berlaku di semua organisasi dapat menghapusnya di organisasi mana pun di bawah organisasi induk Anda.

**Perbaikan:** Tangani setiap respons sebagai berikut:

* Untuk `organization_requires_own_api_key`, kirim permintaan dengan [Compliance Access Key](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api) yang hanya mencakup organisasi proyek tersebut.
* Untuk `organization_compliance_restricted`, jangan coba ulang. Jika Anda memerlukan konten tersebut dihapus, hubungi perwakilan Anthropic Anda.
* Untuk 403 tanpa kode error, kirim permintaan dengan kunci yang hanya mencakup organisasi proyek tersebut.

Respons `organization_compliance_restricted` dan 403 tanpa kode error juga dapat muncul setelah panggilan sebelumnya telah menghapus proyek tersebut. Untuk memeriksa apakah proyek tersebut sudah hilang, lihat [Menghapus proyek atau file dalam pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience).

## 404 Not Found

404 yang pesannya menyebutkan nama sumber daya atau jenis sumber daya berarti ID di path tidak ada atau telah dihapus. Penghapusan melalui Compliance API bersifat permanen, sehingga 404 pada ID yang sebelumnya diketahui biasanya berarti konten telah hilang. Panggilan hapus Compliance API atau kebijakan retensi telah menghapusnya. Untuk file atau artifact, pengguna mungkin justru telah menghapus chat-nya di claude.ai.

404 berikut memiliki arti lain:

* **`Not found` polos:** Permintaan tidak terautentikasi, atau path tidak ada. Endpoint mana pun dapat mengembalikannya, termasuk endpoint list. Lihat [Permintaan tidak terautentikasi](https://platform.claude.com/docs/id/manage-claude/compliance-errors#request-not-authenticated).
* **`Not found` polos dari endpoint Security posture:** Ini tidak berarti bahwa permintaan tidak terautentikasi. [Referensi hasil Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/results-reference#handle-errors) mencantumkan penyebabnya.
* **`Local sessions are not available.`:** Setiap panggilan sesi lokal mengembalikannya, termasuk list, selama endpoint tersebut tidak tersedia untuk organisasi induk Anda. Pesan ini tidak bergantung pada ID sesi dan dapat bersifat sementara. Simpan ID yang ada di antrean Anda, dan lihat [Sesi lokal tidak ditemukan](https://platform.claude.com/docs/id/manage-claude/compliance-errors#local-session-not-found).
* **404 dari endpoint messages sesi jarak jauh yang berstatus `pending`:** Sesi yang masih dalam proses penyediaan belum memiliki transkrip. Endpoint messages-nya mengembalikan 404 hingga sesi dimulai. Lihat [Sesi jarak jauh tidak ditemukan](https://platform.claude.com/docs/id/manage-claude/compliance-errors#remote-session-not-found).
* **File dalam pengalaman Projects baru:** ID dari sebelum penyimpanan terakhir file biasanya mengembalikan 404 meskipun file tersebut masih ada. Lihat [File tidak ditemukan](https://platform.claude.com/docs/id/manage-claude/compliance-errors#file-not-found).
* **Proyek dalam pengalaman Projects baru:** Tidak semua proyek semacam itu dikembalikan oleh API, sehingga 404 tidak membuktikan bahwa proyek atau file-nya sudah hilang. Lihat [Menghapus proyek atau file dalam pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience).

String jenis aktivitas yang dikutip di setiap Perbaikan, seperti `claude_chat_created`, adalah nilai yang dapat Anda teruskan ke filter `activity_types[]` Activity Feed. Untuk setiap nilai yang didukung, lihat [Mengkueri aktivitas kepatuhan](https://platform.claude.com/docs/id/api/compliance/activities/list).

### Permintaan tidak terautentikasi

**Tipe:** `not_found_error`

```text wrap
Not found
```

**Penyebab:** Permintaan tidak membawa kredensial yang diterima oleh Compliance API. Anda tidak mengirim kunci API, atau kunci tersebut bukan Compliance Access Key (`sk-ant-api01-...`) atau kunci Admin API Console (`sk-ant-admin01-...`). Misalnya, kunci API pengembang (`sk-ant-api03-...`) tidak berfungsi.

Status, tipe, dan pesannya sama dengan path yang tidak ada. Semuanya tidak bergantung pada endpoint atau ID sumber daya apa pun. Endpoint list seperti `GET /v1/compliance/activities` juga mengembalikan body ini. Dua endpoint menjawab permintaan semacam ini dengan 401 `authentication_error`: `GET /v1/compliance/organizations/{organization_id}/settings` dan endpoint Security posture, `GET /v1/compliance/organizations/{organization_id}/security_posture`. Pada setiap endpoint, Compliance Access Key atau kunci Admin API Console yang tidak berhasil diautentikasi akan mengembalikan [401 Unauthorized](https://platform.claude.com/docs/id/manage-claude/compliance-errors#401-unauthorized) sebagai gantinya.

**Perbaikan:** Ikuti langkah untuk kasus Anda:

* **Kunci hilang atau salah:** Kirim kunci di header `x-api-key` dan periksa bahwa kunci tersebut diawali dengan `sk-ant-api01-` atau `sk-ant-admin01-`. Lihat [Kunci mana yang Anda perlukan?](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#which-key-do-you-need) untuk jenis-jenis kunci.
* **Pembacaan pesan yang ditandai:** Alih-alih kunci, kirim [token akses untuk pesan yang ditandai](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-a-message). Untuk penyebab lainnya, lihat [Setiap pembacaan pesan mengembalikan error 404](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting#every-read-404).
* **`Not found` pada satu path sementara path lain berhasil:** Jika header dan kunci sudah benar, periksa path tersebut terhadap [referensi Compliance API](https://platform.claude.com/docs/id/api/compliance).
* **Endpoint Security posture:** Lihat [Error di Referensi hasil Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/results-reference#handle-errors) sebagai gantinya.
* **Endpoint log transparansi:** Dengan kunci yang valid, `Not found` polos dapat berarti bahwa tidak ada log yang dapat dibaca oleh kunci ini. Lihat [Error di panduan log transparansi](https://platform.claude.com/docs/id/manage-claude/access-transparency-log#errors).
* **[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed) dan [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws):** Gunakan kredensial platform tersebut alih-alih kunci. Lihat [Cara kerja Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api#how-the-compliance-api-works).

### Chat tidak ditemukan

**Tipe:** `not_found_error`

```text wrap
Chat conversation not found: 'claude_chat_01H5CWunD7RpVJ5bHa8RCkja'
```

**Penyebab:** ID chat di path tidak cocok dengan chat yang dapat dibaca melalui Compliance API. Chat tersebut mungkin telah dihapus permanen melalui panggilan Compliance API sebelumnya atau dihapus oleh kebijakan retensi organisasi Anda, atau mungkin milik organisasi yang tidak dapat dibaca oleh kunci pemanggil. Chat yang dihapus pengguna di claude.ai tidak mengembalikan 404; chat tersebut tetap dapat dibaca, dengan `deleted_at` terisi, tetapi tanpa konten pesannya.

**Perbaikan:** Konfirmasikan ID chat terhadap aktivitas `claude_chat_created` atau `claude_chat_viewed` terbaru. Jika aktivitasnya baru dan pembacaan masih gagal, chat tersebut telah dihapus permanen (melalui API ini atau karena kedaluwarsa kebijakan retensi) atau milik organisasi di luar cakupan kunci Anda.

### File tidak ditemukan

**Tipe:** `not_found_error`

```text wrap
File not found: 0d3b8f72-6c1e-4a59-b2de-7f4c9a1e5b60
```

```text wrap
No file is found with the provided id.
```

**Penyebab:** ID file tidak ada di organisasi yang dapat dibaca oleh kunci Anda, atau file telah dihapus. Menghapus chat di claude.ai biasanya juga menghapus file yang dilampirkan padanya, meskipun chat itu sendiri tetap tercantum. Untuk pengecualiannya, lihat [Konten yang tersisa setelah penghapusan](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#content-that-remains-after-a-delete).

Endpoint metadata, konten, dan hapus mengembalikan body yang bergantung pada jenis ID:

* **ID `claude_file_...`:** Body pertama. Body tersebut mengidentifikasi file berdasarkan UUID dasarnya, bukan berdasarkan ID yang dikirim dalam permintaan.
* **ID `claude_proj_file_...`:** Body kedua. Setiap penyimpanan memberikan ID baru kepada file, sehingga ID dari sebelum penyimpanan terakhir biasanya mengembalikan body ini meskipun file tersebut masih ada.

**Perbaikan:** Ikuti langkah untuk jenis ID tersebut:

* **ID `claude_proj_file_...`:** Cantumkan lampiran proyek dengan `GET /v1/compliance/apps/projects/{project_id}/attachments` untuk menemukan ID file saat ini.
* **ID `claude_file_...`:** Lakukan rekonsiliasi terhadap aktivitas `claude_file_uploaded` atau `claude_file_deleted` terbaru.

Saat Anda melakukan rekonsiliasi, periksa juga aktivitas `claude_chat_deleted` milik chat tersebut, karena file yang dihapus bersama dengan sebuah chat tidak memiliki aktivitas `claude_file_deleted`. Ketika kebijakan retensi organisasi Anda menghapus sebuah chat, Activity Feed tidak mencatat aktivitas `claude_chat_deleted`.

Jika file telah dihapus, kontennya sudah hilang. Catatan aktivitasnya tetap ada di feed selama jangka waktu retensi 6 tahun.

### File yang dihasilkan atau artifact tidak ditemukan

**Tipe:** `not_found_error`

```text wrap
Generated file not found: 'claude_gen_file_01TbR8wAcCeFhJkLnPqStUvX'
```

```text wrap
Generated file content not found: 'claude_gen_file_01TbR8wAcCeFhJkLnPqStUvX'
```

```text wrap
Artifact version not found: 'claude_artifact_version_01KmNpQrSt3UvWxYz5AbCdEfG'
```

**Penyebab:** ID di path tidak cocok dengan file yang dihasilkan alat atau versi artifact yang dapat dibaca melalui Compliance API. Endpoint metadata file yang dihasilkan mengembalikan body pertama, endpoint konten mengembalikan body kedua, dan kedua endpoint artifact mengembalikan body ketiga. File yang dihasilkan dan artifact dihapus bersama chat tempat keduanya dibuat, termasuk ketika pengguna menghapus chat di claude.ai.

**Perbaikan:** Gunakan [Mendapatkan pesan chat](https://platform.claude.com/docs/id/api/compliance/apps/chats/messages/list) untuk mencari chat asal ID tersebut. Jika `deleted_at` milik chat terisi, atau ada aktivitas `claude_chat_deleted` yang menyebutkan chat tersebut, kontennya sudah hilang; hapus ID tersebut dari antrean Anda. Jika tidak, konfirmasikan ID tersebut terhadap array `generated_files` dan `artifacts` pada pesan-pesan chat tersebut. Ketika kebijakan retensi organisasi Anda menghapus sebuah chat, Activity Feed tidak mencatat aktivitas `claude_chat_deleted`.

### Proyek tidak ditemukan

**Tipe:** `not_found_error`

```text wrap
No project is found with the provided id.
```

```text wrap
No project found with provided id, or it has already been deleted.
```

**Penyebab:** ID proyek tidak ada atau telah dihapus. Endpoint detail proyek, lampiran, dan kolaborator mengembalikan body pertama; `DELETE /v1/compliance/apps/projects/{project_id}` mengembalikan body kedua.

Tidak semua proyek dalam pengalaman Projects baru dikembalikan oleh API, sehingga error ini juga dapat muncul untuk proyek yang masih ada.

**Perbaikan:** Lakukan rekonsiliasi terhadap aktivitas `claude_project_created` atau `claude_project_deleted` terbaru. Activity Feed tetap menampilkan peristiwa siklus hidup proyek bahkan setelah proyek itu sendiri sudah tidak ada. Ketika kebijakan retensi organisasi Anda menghapus sebuah proyek, Activity Feed tidak mencatat aktivitas `claude_project_deleted`.

### Dokumen proyek tidak ditemukan

**Tipe:** `not_found_error`

```text wrap
No project document found with the provided id.
```

```text wrap
No project document found with the provided id, or it has already been deleted.
```

**Penyebab:** ID dokumen proyek tidak ada atau telah dihapus. Endpoint konten dan metadata dokumen mengembalikan body pertama; `DELETE /v1/compliance/apps/projects/documents/{document_id}` mengembalikan body kedua. Error ini berlaku untuk dokumen proyek berupa teks (`claude_proj_doc_...`), bukan untuk file proyek.

**Perbaikan:** Gunakan `GET /v1/compliance/apps/projects/{project_id}/attachments` untuk mencantumkan lampiran saat ini. Jika dokumen tidak ada, dokumen tersebut telah dihapus; ambil melalui catatan aktivitas `claude_project_document_uploaded` jika Anda hanya memerlukan metadatanya. Catatan aktivitas menunjukkan siapa yang mengunggah dokumen, kapan, dan ke proyek mana, tetapi tidak menunjukkan namanya.

### Sesi lokal tidak ditemukan

**Tipe:** `not_found_error`

```text wrap
Local session not found.
```

**Penyebab:** ID sesi yang diteruskan ke `GET /v1/compliance/apps/sessions/local/{session_id}` atau `GET /v1/compliance/apps/sessions/local/{session_id}/messages` tidak cocok dengan sesi lokal yang dapat dibaca melalui Compliance API. Kedua endpoint mengembalikan pesan yang sama ini, tanpa membedakan penyebabnya, dalam salah satu kasus berikut:

* ID bukan sesi di organisasi yang dapat dibaca kunci Anda (termasuk ID yang milik organisasi induk lain).
* Sesi tidak pernah ada.
* [Zero data retention](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope) berlaku untuk sesi tersebut.
* Seluruh aktivitas sesi telah melewati periode retensi yang berlaku untuk organisasi yang menjalankannya.

Respons `Local session not found.` tidak memiliki bentuk sementara, karena sesi lokal tidak memiliki status penyediaan (`pending`); bandingkan dengan [Sesi jarak jauh tidak ditemukan](https://platform.claude.com/docs/id/manage-claude/compliance-errors#remote-session-not-found), di mana sesi `pending` mengembalikan 404 hingga dimulai. ID sesi yang bukan pengidentifikasi `clls_` yang berformat benar mengembalikan [400 Bad Request](https://platform.claude.com/docs/id/manage-claude/compliance-errors#400-bad-request) sebagai gantinya.

Endpoint sesi lokal, termasuk endpoint list, mengembalikan pesan 404 yang berbeda, `Local sessions are not available.`, selama endpoint itu sendiri tidak tersedia untuk organisasi induk Anda. Respons tersebut tidak bergantung pada ID sesi; tidak ada kunci, scope, atau pengaturan di sisi pelanggan yang dapat mengubahnya, dan respons tersebut dapat bersifat sementara. Kedua respons membawa tipe `not_found_error`; teks pesanlah yang membedakan keduanya.

**Perbaikan:** Konfirmasikan ID sesi terhadap `GET /v1/compliance/apps/sessions/local`; lihat [Sesi di mesin pengguna](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions). Jika sesi tidak lagi muncul di daftar, kontennya telah melewati masa retensi (atau sesi tersebut karena alasan lain tidak lagi berada di organisasi yang dapat dibaca oleh kunci Anda) dan transkripnya tidak dapat diambil; hapus ID dari antrean Anda. Jika setiap panggilan, termasuk list, mengembalikan `Local sessions are not available.`, simpan ID sesi yang ada di antrean Anda dan coba ulang pada eksekusi terjadwal berikutnya; jika respons tersebut terus muncul, hubungi perwakilan Anthropic Anda dan sertakan header respons `request-id`.

### Sesi jarak jauh tidak ditemukan

**Tipe:** `not_found_error`

```text wrap
Remote session not found.
```

**Penyebab:** ID sesi yang diteruskan ke `GET /v1/compliance/apps/sessions/remote/{session_id}/messages` tidak cocok dengan transkrip sesi yang dapat dibaca melalui Compliance API. Ini terjadi dalam salah satu kasus berikut:

* ID sesi (`cse_...`) tidak ada atau sesi telah dihapus.
* Sesi milik organisasi yang tidak dapat dibaca kunci Anda.
* `status` sesi masih `pending`: sesi yang tertunda belum memiliki transkrip, sehingga endpoint messages mengembalikan 404 hingga sesi dimulai.

ID sesi yang bukan pengidentifikasi `cse_` yang berformat benar mengembalikan [400 Bad Request](https://platform.claude.com/docs/id/manage-claude/compliance-errors#400-bad-request) sebagai gantinya.

**Perbaikan:** Konfirmasikan ID sesi dan `status`-nya terhadap `GET /v1/compliance/apps/sessions/remote`; lihat [Sesi di cloud](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-remote-sessions). Jika sesi berstatus `pending`, coba ulang setelah sesi keluar dari status tersebut. Jika sesi tidak lagi muncul di daftar, sesi tersebut telah dihapus dan transkripnya tidak dapat diambil.

### Organisasi, peran, atau grup tidak ditemukan

**Tipe:** `not_found_error`

```text wrap
The "ce86b5f3-7c16-48b3-a9f3-e1d2c4b8a0f1" organization does not exist or the requester is not authorized to access it.
```

Endpoint organisasi, peran, dan grup mengembalikan 404 `not_found_error` dalam format error standar. Pesan organisasi menyebutkan `org_uuid`; pesan peran dan grup bersifat generik (`Role not found.`, `Group not found.`). Hal ini terjadi ketika ID path (`org_uuid`, `role_id`, atau `group_id`) tidak ada atau tidak lagi termasuk dalam hierarki yang dapat dibaca oleh kunci pemanggil.

**Penyebab:** ID di path tidak cocok dengan catatan yang dapat dibaca melalui Compliance API. Peran dan grup dapat dihapus, dan organisasi dapat dilepaskan tautannya dari hierarki induk.

**Perbaikan:** Verifikasi ID terhadap endpoint list yang sesuai, dan rekonsiliasikan dengan aktivitas organisasi, peran, atau grup terbaru di [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed).

### Pengaturan organisasi tidak tersedia

**Tipe:** `not_found_error`

```text wrap
organization `91012d09-e48b-438e-a489-1bebfd8fa6f9` not found in this organization's hierarchy
```

**Penyebab:** `GET /v1/compliance/organizations/{organization_id}/settings` mengembalikan 404 ini dalam tiga kasus:

* `organization_id` bukan salah satu organisasi yang dicakup oleh kunci Anda.
* `organization_id` bukan UUID yang valid.
* Endpoint pengaturan tidak diaktifkan untuk organisasi induk Anda.

Endpoint sengaja mengembalikan body yang sama dalam ketiga kasus, sehingga 404 tidak mengungkapkan apakah suatu organisasi ada.

**Perbaikan:** Verifikasi ID terhadap [Mencantumkan organisasi](https://platform.claude.com/docs/id/api/compliance/organizations/list). Jika ID organisasi yang diketahui benar masih mengembalikan 404, endpoint pengaturan tidak diaktifkan untuk organisasi induk Anda; hubungi perwakilan Anthropic Anda.

## 409 Conflict

Permintaan terbentuk dengan benar dan terotorisasi, tetapi bertentangan dengan status sumber daya saat ini. Body membawa tipe `invalid_request_error`, yang juga digunakan oleh respons 400, jadi bedakan konflik berdasarkan kode status 409, bukan berdasarkan `error.type`.

### Proyek memiliki chat yang terlampir

**Tipe:** `invalid_request_error`

```text wrap
The "claude_proj_01KGp4eZNug9ri4kE35RSppq" project cannot be deleted as it has chats attached to it. Delete or detach all chats, and try deleting the project again.
```

**Penyebab:** `DELETE /v1/compliance/apps/projects/{project_id}` dipanggil pada proyek klasik (`is_coordinated` bernilai `false`) yang masih memiliki chat terlampir.

**Perbaikan:** Cantumkan chat proyek dengan `GET /v1/compliance/apps/chats?user_ids[]={user_id}&project_ids[]={project_id}` (filter `project_ids[]` memerlukan setidaknya satu nilai `user_ids[]`; enumerasikan ID melalui [Daftar pengguna organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#list-organization-users)), hapus masing-masing dengan `DELETE /v1/compliance/apps/chats/{claude_chat_id}`, lalu coba ulang penghapusan proyek.

### Proyek memiliki sesi yang tidak dapat dihapus oleh API ini

**Tipe:** `invalid_request_error`

```text wrap
The "chan_01Hq7ZkXw3Tn5vB8mRc2LdPy" project was not deleted as it has sessions attached to it that this API cannot delete.
```

**Penyebab:** `DELETE /v1/compliance/apps/projects/{project_id}` dipanggil pada proyek dalam pengalaman Projects baru. Salah satu dari hal berikut dapat menyebabkan error ini:

* Proyek memuat sesi yang tidak dapat dihapus oleh endpoint ini. Contohnya adalah thread yang terhubung ke komputer pemilik dan sesi thread yang dimiliki atau dimulai oleh pengguna lain.
* Sebuah chat terhubung ke komputer pemilik.
* Proyek memiliki lebih dari 5.000 sesi.

Permintaan ini tidak menghapus apa pun. Sesi yang telah dihapus oleh permintaan sebelumnya untuk proyek tersebut tetap terhapus.

**Perbaikan:** Percobaan ulang akan mengembalikan respons yang sama hingga penyebabnya dihilangkan. Untuk thread yang terhubung ke komputer pemilik, pemilik dapat melakukan salah satu hal berikut:

* Memutuskan koneksi komputer dari thread tersebut di Claude.
* Menyelesaikan thread tersebut.
* Menghapus thread tersebut.

Kemudian, kirim ulang penghapusan.

Dalam sebagian besar kasus, pemilik dapat menghapus proyek di Claude sebagai gantinya. Penghapusan tersebut juga dapat menyisakan beberapa sesi.

Jika keduanya tidak berhasil, hubungi perwakilan Anthropic Anda dan sertakan header respons `request-id`.

## 429 Too Many Requests

Permintaan ke Compliance API dibatasi hingga **600 permintaan per menit untuk setiap [organisasi induk](https://platform.claude.com/docs/id/manage-claude/compliance-api#how-the-compliance-api-works)**. Batas ini adalah satu anggaran yang dibagikan ke semua kunci di bawah organisasi induk (Compliance Access Key dan kunci Admin API dari semua organisasi yang tertaut) dan ke semua endpoint `/v1/compliance/*`. Beberapa permintaan juga dihitung terhadap batas lain untuk setiap organisasi induk. Endpoint sesi jarak jauh memiliki anggaran permintaan kedua, dan daftarnya memiliki batas yang lebih rendah untuk permintaan dengan `order_by=updated_at`. Endpoint Security posture memiliki batasnya sendiri yang lebih rendah. Untuk organisasi Claude Console mandiri, yang tidak memiliki organisasi induk, anggaran 600 permintaan berlaku untuk organisasi itu sendiri dan dibagikan ke semua kunci Admin API-nya. Hubungi perwakilan Anthropic Anda jika integrasi Anda memerlukan batas yang lebih tinggi.

Ada satu 429 yang berbeda: pada sesi yang sangat besar, endpoint pesan sesi lokal mungkin mengembalikan [Server sibuk membaca transkrip besar](https://platform.claude.com/docs/id/manage-claude/compliance-errors#server-busy-reading-large-transcripts), yang bukan merupakan “rate limit” (batas laju) dan bukan batas pada organisasi Anda. Entrinya, di akhir bagian ini, menjelaskan cara mengidentifikasinya dan apa yang harus dilakukan.

Setelah kunci API Anda terautentikasi, respons Compliance API melaporkan anggaran bersama, sehingga klien Anda dapat melakukan throttling secara proaktif alih-alih menunggu 429. Respons dari Security posture, dan dari daftar sesi jarak jauh dengan `order_by=updated_at`, dapat melaporkan batasnya sendiri sebagai gantinya, seperti yang dijelaskan nanti di bagian ini. Setiap respons menggunakan [header respons batas laju](https://platform.claude.com/docs/id/api/rate-limits#response-headers) standar:

* `anthropic-ratelimit-requests-limit` adalah anggaran permintaan per menit.
* `anthropic-ratelimit-requests-remaining` adalah sisa anggaran di jendela saat ini.
* `anthropic-ratelimit-requests-reset` adalah timestamp RFC 3339 saat jendela direset dan anggaran penuh dipulihkan.

Respons 429 juga membawa header `retry-after` dengan jumlah detik yang harus ditunggu sebelum mengirim permintaan berikutnya. Nilai ini mungkin menyertakan margin keamanan kecil di luar `anthropic-ratelimit-requests-reset`; patuhi `retry-after`.

```http
HTTP/1.1 429 Too Many Requests
date: Tue, 21 Apr 2026 14:38:02 GMT
retry-after: 25
anthropic-ratelimit-requests-limit: 600
anthropic-ratelimit-requests-remaining: 0
anthropic-ratelimit-requests-reset: 2026-04-21T14:38:25Z
```

```json
{
  "error": {
    "type": "rate_limit_error",
    "message": "Compliance API rate limit of 600 requests per minute per parent organization has been exceeded. Retry after the time indicated by the retry-after header. Quote the request-id response header when contacting Anthropic support."
  }
}
```

**Penyebab:** Permintaan Anda telah menghabiskan salah satu batas berikut:

* Batas bersama. Organisasi induk Anda (atau organisasi Claude Console mandiri) mengirim lebih dari 600 permintaan ke `/v1/compliance/*` dalam jendela 1 menit. Hitungan ini mencakup semua kunci yang berbagi anggarannya.
* Anggaran permintaan kedua dari endpoint sesi jarak jauh.
* Batas daftar sesi jarak jauh untuk `order_by=updated_at`.
* Batas tersendiri milik endpoint Security posture.
* Anggaran penghapusan terpisah untuk organisasi induk Anda. Penghapusan proyek atau file dalam pengalaman Projects baru dapat menghabiskannya.

Sisa bagian ini menjelaskan batas-batas setelah batas pertama.

**Perbaikan:** Tunggu sejumlah detik yang tertera di header `retry-after`, lalu coba lagi. Jika header tidak ada (misalnya, dihapus oleh perantara), gunakan “exponential backoff” (penundaan eksponensial) sebagai cadangan (mulai dari 1 detik, gandakan hingga 60 detik). Jangan majukan kursor paginasi Anda pada 429: permintaan yang gagal tidak mengembalikan data, sehingga kursor dari halaman terakhir yang berhasil masih benar.

Permintaan yang gagal autentikasi (kunci yang hilang atau tidak dikenali, atau kunci Claude API alih-alih Compliance Access Key atau kunci Admin API) ditolak sebelum pembatas laju dan tidak menggunakan kuota. Kunci valid yang tidak memiliki scope yang diperlukan endpoint menggunakan satu unit kuota sebelum 403 dikembalikan. Pada Security posture, scope diperiksa sebelum batas laju, sehingga 403 tersebut tidak menggunakan kuota. Endpoint tersebut juga memiliki batasnya sendiri yang lebih rendah, yang diidentifikasi berdasarkan organisasi induk Anda seperti batas bersama. Permintaan di sana yang diloloskan oleh batas bersama juga dihitung terhadap batas milik endpoint itu sendiri, sehingga permintaan yang ditolak oleh batas milik endpoint itu sendiri tetap telah menggunakan satu permintaan dari batas bersama. Header `anthropic-ratelimit-requests-*` milik endpoint tersebut menjelaskan batas yang menolak permintaan tersebut, atau jika tidak ada, batas dengan sisa permintaan yang lebih sedikit. 404 dihitung terhadap kedua batas jika Security posture tidak tersedia untuk organisasi yang diminta, jika halaman Security posture telah dinonaktifkan untuk organisasi tersebut, atau jika organisasi tersebut tidak dilayani endpoint.

[Endpoint sesi lokal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions) hanya dihitung terhadap batas bersama. [Endpoint sesi jarak jauh](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-remote-sessions) juga memiliki anggaran permintaan kedua, yang dikaitkan dengan organisasi induk Anda seperti batas bersama, sebagai tambahan dari batas tersebut. 429 dari anggaran tersebut membawa header `retry-after` yang selalu bernilai `1` (waktu tunggu minimum, bukan waktu reset sebenarnya). Header `anthropic-ratelimit-*` apa pun pada respons tersebut menjelaskan batas bersama, bukan anggaran ini, jadi lakukan backoff secara eksponensial jika 429 berulang. Permintaan daftar sesi jarak jauh dengan `order_by=updated_at` yang diloloskan oleh batas bersama juga dihitung terhadap batas yang lebih rendah untuk urutan tersebut. Header `anthropic-ratelimit-requests-*`-nya menjelaskan batas mana pun dari kedua batas ini yang menolak permintaan tersebut, atau jika tidak ada, batas di antara keduanya dengan sisa permintaan yang lebih sedikit. Ada satu 429 yang tidak berasal dari anggaran permintaan mana pun: [Server sibuk membaca transkrip besar](https://platform.claude.com/docs/id/manage-claude/compliance-errors#server-busy-reading-large-transcripts), yang hanya dikembalikan oleh endpoint pesan sesi lokal.

Penghapusan berikut dalam pengalaman Projects baru juga dihitung terhadap anggaran penghapusan untuk organisasi induk Anda, sebagai tambahan dari batas bersama:

* Penghapusan proyek (`DELETE /v1/compliance/apps/projects/{project_id}`) pada proyek dalam pengalaman Projects baru
* Penghapusan file (`DELETE /v1/compliance/apps/chats/files/{claude_file_id}`) pada salah satu filenya

429 dari anggaran tersebut membawa header `retry-after` bernilai `1`. Itu adalah waktu tunggu minimum, jadi lakukan backoff secara eksponensial jika 429 berulang. Untuk cara penghapusan proyek berlangsung melalui beberapa panggilan, lihat [Menghapus proyek atau file dalam pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience).

Jika Anda melakukan polling [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) secara terjadwal, anggarkan laju permintaan agregat Anda (di semua kunci, organisasi yang tertaut, dan worker yang berjalan bersamaan) di bawah batas bersama. Pantau `anthropic-ratelimit-requests-remaining` untuk memperlambat sebelum Anda mencapainya. Lihat [Merancang integrasi kepatuhan Anda](https://platform.claude.com/docs/id/manage-claude/compliance-integration-patterns#choose-a-feed-consumption-pattern) untuk memilih antara polling berbasis jendela dan ingesti berbasis kursor.

### Server sibuk membaca transkrip besar

**Tipe:** `rate_limit_error`

**Kode error:** `transcript_read_server_busy`, dikembalikan di `error.details.error_code`

```text wrap
Too many large session transcripts are being read at once. This is not a limit on your organization. Retry this request after the number of seconds in the retry-after header.
```

**Penyebab:** `GET /v1/compliance/apps/sessions/local/{session_id}/messages` mungkin mengembalikan 429 ini untuk halaman dari sesi yang sangat besar. Hanya endpoint ini yang mengembalikan error ini, dan error ini dapat terjadi dengan nilai `order` mana pun. Ini bukan batas laju dan bukan batas pada organisasi Anda: ini tidak berarti Anda melampaui batas bersama atau anggaran permintaan lainnya. Error ini berbagi kode status 429 dan tipe `rate_limit_error` dengan respons batas laju, jadi identifikasi berdasarkan kode errornya, bukan berdasarkan teks pesan, yang mungkin diubah susunan katanya.

**Perbaikan:** Tunggu sejumlah detik yang tertera di header `retry-after`, lalu kirim permintaan yang sama lagi tanpa perubahan: pertahankan nilai `page` yang sama, atau tanpa nilai jika permintaan sebelumnya tidak memilikinya. Jika percobaan ulang mengembalikan error ini lagi, tunggu dan coba lagi dengan cara yang sama. Jika header `retry-after` tidak ada, gunakan exponential backoff sebagai cadangan (mulai dari 1 detik, gandakan hingga 60 detik). Jika error ini terus berulang di beberapa proses, hubungi perwakilan Anthropic Anda dan sertakan header respons `request-id`.

## 500 Internal Server Error

500 dari Compliance API membawa header respons `x-should-retry: false` ketika kegagalannya bersifat deterministik. Anthropic SDK mematuhi header ini secara otomatis. Jika Anda menggunakan library percobaan ulang HTTP generik yang mencoba ulang pada setiap 5xx, nonaktifkan percobaan ulang ketika `x-should-retry` bernilai `false`; mencoba ulang error ini akan gagal dengan cara yang sama pada setiap percobaan.

500 tanpa header `x-should-retry: false` bersifat sementara. Coba ulang dengan backoff eksponensial (mulai dari 1 detik, gandakan hingga 60 detik). Hal yang sama berlaku untuk respons 502, 503, 504, dan 529, kecuali untuk 503 berikut:

* Sekumpulan kecil [503 sesi lokal](https://platform.claude.com/docs/id/manage-claude/compliance-errors#local-sessions-temporarily-unavailable). Error tersebut bergantung pada pengaturan atau kunci enkripsi organisasi, bukan pada beban.
* 503 yang `error.details.error_code`-nya adalah `deletion_not_run` dan yang membawa `x-should-retry: false`. Lihat [Penghapusan tidak dijalankan](https://platform.claude.com/docs/id/manage-claude/compliance-errors#delete-not-run).
* 503 yang kodenya adalah `organization_data_location_unknown`. Lihat [Penghapusan tidak dijalankan](https://platform.claude.com/docs/id/manage-claude/compliance-errors#delete-not-run).
* 503 dari Security posture, yang dapat terus berulang untuk satu organisasi. Lihat [Error Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/results-reference#handle-errors).

Pada penghapusan proyek dan file untuk pengalaman Projects baru, 503 tanpa kode error berarti bahwa penghapusan mungkin telah berjalan sebagian atau seluruhnya. Coba ulang seperti yang Anda lakukan setelah timeout. Lihat [Menghapus proyek atau file dalam pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience).

Lihat [Error Claude API](https://platform.claude.com/docs/id/api/errors) untuk semantik percobaan ulang di seluruh platform.

### Sesi lokal untuk sementara tidak tersedia

**Tipe:** `overloaded_error`

```text wrap
The local-sessions index is temporarily unavailable. Try again shortly.
```

```text wrap
Captured content is temporarily unavailable. Try again shortly.
```

```text wrap
The local-sessions index cannot currently evaluate retention overrides for this page. Try again later.
```

```text wrap
The tags of one or more sessions can't be read right now. Try again after the number of seconds in the `Retry-After` header.
```

**Penyebab:** [Endpoint sesi lokal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions) mengembalikan 503 dengan salah satu body berikut. Keempatnya memiliki tipe `overloaded_error` yang sama. Karena itu, ini adalah salah satu dari sedikit error di halaman ini yang mengharuskan Anda membaca teks pesan, bukan `error.type`, untuk membedakan kondisinya:

* Body `index is temporarily unavailable` berarti daftar sesi tidak tersedia untuk sementara karena beban atau kondisi backend. Kondisi ini bersifat sementara.
* Body `Captured content` berarti konten transkrip sebuah sesi tidak dapat dikembalikan saat ini. Kondisi ini biasanya juga bersifat sementara. Di organisasi yang menggunakan [“customer-managed encryption keys” (kunci enkripsi yang dikelola pelanggan)](https://platform.claude.com/docs/id/manage-claude/cmek), endpoint messages juga mengembalikan body ini untuk setiap halaman yang berisi konten yang tidak dapat didekripsi oleh kunci yang dikelola pelanggan milik Anda. Misalnya, Anda telah menonaktifkan, mencabut, atau menghancurkan kunci tersebut, atau kunci tersebut tidak dapat dijangkau. Dalam kasus ini, error akan terus muncul selama kunci tidak dapat digunakan. Teks pesannya sama dalam kedua kasus, sehingga satu-satunya tanda bahwa kunci adalah penyebabnya adalah error yang terus berulang untuk organisasi tersebut. Kunci yang tidak dapat digunakan tidak pernah dilaporkan sebagai `not_captured`.
* Body `retention overrides` berarti pengaturan “retention” (retensi) atau penanganan data yang berlaku untuk satu atau beberapa sesi dalam rentang yang diminta belum dapat dievaluasi. Pada endpoint pengambilan dan messages, body ini berbunyi `for this session`, bukan `for this page`. Kondisi ini bergantung pada data dan pengaturan organisasi yang menjalankan sesi, bukan pada beban, dan dapat berlangsung dalam waktu yang lama.
* Body `tags of one or more sessions` berarti API tidak dapat membaca [tag sesi](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#tags-on-a-local-session).

**Perbaikan:** Tangani setiap body sebagai berikut:

* Untuk kedua body `Try again shortly.`, coba lagi dengan “exponential backoff” (backoff eksponensial) dan jangan majukan kursor `page` Anda, karena permintaan yang gagal tidak mengembalikan data apa pun.
* Jika body `Captured content` terus berulang pada endpoint messages untuk organisasi yang menggunakan kunci yang dikelola pelanggan, anggap kondisi ini persisten. Hentikan penelusuran transkrip organisasi tersebut dan periksa status kunci di “key management service” (layanan manajemen kunci) Anda. Transkrip di organisasi tertaut lainnya, serta metadata sesi di semua organisasi, tidak terpengaruh. Jika Anda mencoba lagi pada proses berikutnya, mulai ulang penelusuran setiap sesi tanpa `page`, karena kursor halaman messages kedaluwarsa 24 jam setelah halaman pertama penelusuran.
* Untuk body `Try again later.`, jangan biarkan penelusuran tetap terbuka sambil menunggu kondisi ini pulih. Pada endpoint daftar, coba lagi nanti dengan memulai ulang tanpa parameter `page` (token halaman daftar yang berusia lebih dari 24 jam masih diterima, tetapi dievaluasi ulang terhadap batas retensi saat ini, sehingga penelusuran yang ditunda dapat melewatkan sesi), atau persempit jendela `created_at` hingga permintaan berhasil, lalu ekspor rentang yang terlewat secara terpisah pada proses berikutnya. Pada endpoint pengambilan dan messages, lewati ID sesi tersebut, lanjutkan sisa ekspor Anda, dan coba lagi sesi tersebut pada proses berikutnya. Kursor halaman messages kedaluwarsa 24 jam setelah halaman pertama penelusuran, jadi mulai ulang penelusuran sesi tersebut tanpa `page` saat Anda kembali ke sesi itu.
* Untuk body `tags of one or more sessions`, coba lagi dengan exponential backoff, dengan menunggu setidaknya sejumlah detik yang tertera di header `retry-after`. Jangan majukan kursor `page` Anda.

Jika salah satu kondisi ini terus berulang di beberapa proses, hubungi perwakilan Anthropic Anda dan sertakan header respons `request-id`. Untuk kasus kunci yang dikelola pelanggan, lakukan ini hanya jika error terus muncul saat kunci tersebut dapat digunakan.

Untuk insiden yang memengaruhi seluruh layanan, periksa [status.anthropic.com](https://status.anthropic.com).

### Penghapusan tidak dijalankan

**Tipe:** `overloaded_error`

**Kode error:** `deletion_not_run`, dikembalikan di `error.details.error_code`

```text wrap
The delete was not run, and nothing was deleted.
```

**Penyebab:** Salah satu penghapusan berikut tidak dapat dijalankan:

* `DELETE /v1/compliance/apps/projects/{project_id}` pada proyek dalam [pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#the-new-projects-experience)
* `DELETE /v1/compliance/apps/chats/files/{claude_file_id}` pada salah satu filenya

Permintaan ini tidak menghapus apa pun. Namun, permintaan sebelumnya untuk proyek yang sama mungkin telah menghapus sebagian sesinya.

Endpoint ini juga dapat mengembalikan 503 dengan kode error `organization_data_location_unknown` dan body berikut:

```text wrap
Anthropic cannot establish where an organization's data is stored, so nothing was deleted.
```

**Perbaikan:** Periksa header respons `x-should-retry`:

* Jika bernilai `true`, coba ulang dengan backoff eksponensial. Kondisi ini dapat berlangsung cukup lama.
* Jika bernilai `false`, jangan coba ulang, karena percobaan ulang akan mengembalikan respons yang sama. Header ini selalu bernilai `false` untuk `organization_data_location_unknown`.

Panggilan sebelumnya mungkin sudah menghapus proyek tersebut. Untuk memeriksanya, lihat [Menghapus proyek atau file dalam pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience). Jika Anda masih memerlukan konten tersebut dihapus, hubungi perwakilan Anthropic Anda dan sertakan header respons `request-id`.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="FAQ Compliance API" href="https://platform.claude.com/docs/id/manage-claude/compliance-faq">
    Pertanyaan umum tentang akses, cakupan, retensi, dan integrasi.
  </Card>

  <Card title="Error Claude API" href="https://platform.claude.com/docs/id/api/errors">
    Katalog error untuk seluruh platform dan semantik percobaan ulang.
  </Card>
</CardGroup>
