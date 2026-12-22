---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/compliance-content-data
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 0c0460b47ae3f413184e157b4c6794ee332ce466e4d09bc6432dd88e088e0b5b
---

---
title: Mengambil dan menghapus chat, file, dan proyek
url: https://platform.claude.com/docs/id/manage-claude/compliance-content-data
description: Akses konten chat, lampiran file, dan proyek untuk organisasi claude.ai melalui Compliance API.
---

<Note>
  Endpoint di halaman ini hanya tersedia untuk organisasi Claude Enterprise. Endpoint ini mengambil dan menghapus chat, file, dan proyek claude.ai; transkrip sesi di aplikasi seperti Cowork dan Claude Code dibahas di [Mengambil transkrip sesi](https://platform.claude.com/docs/id/manage-claude/compliance-sessions). Lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access).
</Note>

<Check>
  **Scope yang diperlukan:** `read:compliance_user_data` pada Compliance Access Key. Endpoint penghapusan juga memerlukan `delete:compliance_user_data`.

  **Prasyarat:** Tidak ada untuk mencantumkan chat di seluruh organisasi. Untuk memfilter daftar chat ke pengguna tertentu, Anda memerlukan ID pengguna dari [Mencantumkan pengguna organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#list-organization-users). Endpoint lain di halaman ini menerima ID sumber daya secara langsung.
</Check>

Endpoint di halaman ini mengekspos konten chat, unggahan file, proyek, dan lampiran proyek Claude Enterprise kepada peninjau kepatuhan. Endpoint ini mendukung ekspor “eDiscovery” (penemuan elektronik), penegakan “data loss prevention” (pencegahan kehilangan data), atau DLP, dan respons penghapusan akun. Konten chat, file, dan proyek disimpan selama kebijakan retensi organisasi Anda mengizinkan. Ketika pengguna menghapus chat di claude.ai, konten pesannya, file yang dilampirkan, file yang dihasilkan alat, dan artifact ikut terhapus, kecuali sebagaimana dijelaskan di [Konten yang tersisa setelah penghapusan](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#content-that-remains-after-a-delete). Compliance API tetap mencantumkan chat tersebut, dengan `deleted_at` terisi dan `name` kosong, serta mengembalikan pesannya tanpa konten. Chat yang telah di-hard-delete (melalui Compliance API itu sendiri, atau setelah jendela retensi organisasi berakhir) tidak dapat diambil.

Kedua scope hanya diberikan pada Compliance Access Key (`sk-ant-api01-...`) yang dibuat di claude.ai; lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access) untuk menyediakannya. Scope `read:compliance_user_data` mencakup pengambilan; `delete:compliance_user_data` hanya diperlukan untuk endpoint penghapusan. Endpoint chat, file, proyek, dan lampiran tidak tersedia untuk kunci Admin API (`sk-ant-admin01-...`); panggilan yang diautentikasi dengan kunci Admin API mengembalikan [403 Forbidden](https://platform.claude.com/docs/id/manage-claude/compliance-errors#403-forbidden).

Endpoint di halaman ini melakukan paginasi dengan dua cara; lihat [Memaginasi hasil](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed#paginate-results) untuk referensi lengkapnya. Setiap bagian mencatat skema mana yang berlaku.

## Mengambil chat dan pesan

Gunakan [Mencantumkan chat](https://platform.claude.com/docs/id/api/compliance/apps/chats/list) untuk menelusuri metadata chat per halaman, lalu [Mendapatkan pesan chat](https://platform.claude.com/docs/id/api/compliance/apps/chats/messages/list) untuk mengambil konten pesan lengkap dari satu chat.

Chat dalam pengalaman Claude terpadu dikembalikan oleh endpoint ini seperti chat lainnya: chat yang berlanjut dalam sesi di cloud dikembalikan sebagai satu chat. Pekerjaan yang dilakukan Claude di sana muncul di `content` setiap pesan sebagai blok `tool_use` (`name` dan `input` alat) dan blok `tool_result` (outputnya, dicocokkan dengan `tool_use_id`). Blok `tool_result` juga dapat memuat [teks konektor yang disimpan dalam file](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#connector-text-in-files). Untuk pengecualian, lihat [Apa yang tidak dikembalikan oleh pesan chat](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#what-chat-messages-do-not-return).

Endpoint daftar chat secara default menggunakan cakupan seluruh organisasi: hilangkan `user_ids[]` untuk menyertakan setiap chat yang dicakup oleh kunci Anda. Tambahkan `order_by=updated_at` untuk mengurutkan berdasarkan waktu pembaruan terakhir. Kombinasi ini adalah cara yang direkomendasikan untuk mengekspor chat dan menjaga ekspor tetap mutakhir, karena satu loop terpaginasi menangkap chat baru, chat dengan pesan baru, dan chat yang dihapus di claude.ai untuk setiap pengguna tanpa harus mengenumerasi pengguna terlebih dahulu. Permintaan berikut mencantumkan chat yang diperbarui sejak tanggal tertentu.

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/apps/chats" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21" \
  --data-urlencode "order_by=updated_at" \
  --data-urlencode "updated_at.gte=2025-06-01T00:00:00Z" \
  --data-urlencode "limit=100"
```

```json Response
{
  "data": [
    {
      "id": "claude_chat_01H5CWunD7RpVJ5bHa8RCkja",
      "name": "Product Requirements Discussion",
      "created_at": "2026-04-10T08:09:10Z",
      "updated_at": "2026-04-10T09:10:11Z",
      "deleted_at": null,
      "href": "https://claude.ai/chat/abcdef01-2345-6789-abcd-ef0123456789",
      "model": "claude-opus-5-6",
      "organization_uuid": "91012d09-e48b-438e-a489-1bebfd8fa6f9",
      "project_id": null,
      "user": {
        "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
        "email_address": "user@example.com"
      },
      "tags": {
        "cost_code": "CC-4410"
      }
    }
  ],
  "has_more": true,
  "first_id": "eyJrIjogInVwZGF0ZWRfYXQiLCAidCI6ICIyMDI2LTA0LTEwVDA5OjEwOjExKzAwOjAwIiwgImlkIjogImFiY2RlZjAxLS4uLiJ9",
  "last_id": "eyJrIjogInVwZGF0ZWRfYXQiLCAidCI6ICIyMDI2LTA0LTEwVDA5OjEwOjExKzAwOjAwIiwgImlkIjogImFiY2RlZjAxLS4uLiJ9"
}
```

Hasil diurutkan secara menaik berdasarkan bidang `order_by`, dari yang terlama, dengan nilai yang sama diurutkan berdasarkan `id`. Paginasi menggunakan bidang kursor standar `first_id`/`last_id`/`has_more` yang dijelaskan di [Memaginasi hasil](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed#paginate-results). Untuk bergerak maju menuju chat yang lebih baru, kirimkan `last_id` dari respons kembali sebagai `after_id` pada permintaan berikutnya.

Penelusuran maju tersebut juga merupakan cara Anda menjaga ekspor tetap mutakhir di antara eksekusi: simpan `last_id` dari halaman terakhir dan lanjutkan darinya sebagai `after_id` pada eksekusi berikutnya. Karena daftar diurutkan berdasarkan `updated_at`, sebuah chat muncul kembali di depan kursor yang Anda simpan ketika menerima pesan baru, dipindahkan ke dalam atau keluar dari proyek, atau dihapus di claude.ai. Oleh karena itu, setiap eksekusi inkremental mengembalikan chat yang benar-benar baru sekaligus chat lama yang telah berubah dengan salah satu cara tersebut. Pengeditan lain, seperti penggantian nama, tidak dijamin membuat chat muncul kembali. Proses hasil secara idempoten, dengan kunci `id` chat, untuk menangani kemunculan ulang tersebut. Chat yang kembali dengan `deleted_at` terisi tidak memiliki konten lagi untuk diambil, jadi perlakukan sebagai terhapus, bukan diperbarui.

Beberapa batasan berlaku untuk kueri seluruh organisasi ini. Kursor bersifat opak dan terikat pada kunci pengurutan, sehingga `after_id` yang diterbitkan di bawah satu nilai `order_by` ditolak dengan error 400 di bawah nilai lainnya. Batas filter waktu juga harus cocok dengan kunci pengurutan: pasangkan batas `updated_at.*` dengan `order_by=updated_at`, dan batas `created_at.*` dengan default `order_by=created_at`. Paginasi mundur dengan `before_id` tidak didukung, dan filter `project_ids[]` tidak tersedia. Lihat [Mencantumkan chat](https://platform.claude.com/docs/id/api/compliance/apps/chats/list) untuk referensi filter lengkap.

Untuk membatasi daftar ke pengguna tertentu (misalnya, penahanan hukum pada kustodian yang disebutkan namanya), kirimkan 1–10 nilai `user_ids[]`. Dapatkan ID dari [Mencantumkan pengguna organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#list-organization-users). Kueri yang difilter berdasarkan pengguna selalu diurutkan berdasarkan `created_at` (mengirimkan `order_by=updated_at` mengembalikan error 400) dan mendukung `after_id` maupun `before_id`. Pemfilteran berdasarkan `project_ids[]` hanya tersedia dalam bentuk yang difilter berdasarkan pengguna ini. Menggabungkan `user_ids[]` dengan batas `updated_at.*` apa pun sudah tidak digunakan lagi dan akan ditolak dengan error 400 setelah 22 September 2026. Untuk menjaga kumpulan kustodian tetap mutakhir berdasarkan waktu pembaruan, jalankan penelusuran `order_by=updated_at` seluruh organisasi tanpa `user_ids[]` dan pilih chat milik kustodian dari hasilnya. Gunakan daftar yang difilter berdasarkan pengguna untuk ekspor yang diurutkan berdasarkan `created_at`.

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/apps/chats" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21" \
  --data-urlencode "user_ids[]=user_01WxYzAbCdEfGhJkMnPqRsTu" \
  --data-urlencode "created_at.gte=2025-06-01T00:00:00Z" \
  --data-urlencode "limit=100"
```

Respons daftar hanya membawa metadata chat. Untuk menarik konten chat yang sebenarnya, file yang dilampirkan, dan artifact inline (dokumen terstruktur yang dihasilkan Claude di dalam chat), lanjutkan dengan endpoint pesan untuk setiap ID chat:

```bash cURL
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/apps/chats/claude_chat_01H5CWunD7RpVJ5bHa8RCkja/messages" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

Endpoint pesan mengembalikan metadata chat beserta array `chat_messages` yang diurutkan berdasarkan `created_at`. Ketika `limit` dihilangkan, seluruh kumpulan pesan dikembalikan dalam satu respons; kirimkan `limit`, `after_id`, atau `before_id` untuk menelusuri chat yang sangat panjang per halaman. Endpoint ini juga menerima batas rentang `created_at.*` dan `updated_at.*` (`gt`, `gte`, `lt`, `lte`) serta parameter `order` (`asc` atau `desc`). Lihat [Mendapatkan pesan chat](https://platform.claude.com/docs/id/api/compliance/apps/chats/messages/list) untuk daftar parameter lengkap. Untuk pesan pengguna, `created_at` adalah waktu pesan dikirim; untuk pesan asisten, itu adalah waktu Claude selesai menghasilkan pesan. Setiap pesan membawa konten teksnya dan, jika ada, file yang diunggah (biasanya pada pesan pengguna), file yang dihasilkan alat, dan artifact yang dihasilkan atau diperbarui asisten (biasanya pada pesan asisten):

```json Response
{
  "id": "claude_chat_01H5CWunD7RpVJ5bHa8RCkja",
  "name": "Product Requirements Discussion",
  "created_at": "2026-04-10T08:09:10Z",
  "updated_at": "2026-04-10T09:10:11Z",
  "deleted_at": null,
  "href": "https://claude.ai/chat/abcdef01-2345-6789-abcd-ef0123456789",
  "model": "claude-opus-5-6",
  "organization_uuid": "91012d09-e48b-438e-a489-1bebfd8fa6f9",
  "project_id": null,
  "user": {
    "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
    "email_address": "user@example.com"
  },
  "tags": {
    "cost_code": "CC-4410"
  },
  "chat_messages": [
    {
      "id": "claude_chat_msg_01VnBPkLmtj7YdW5QrXKEA8c",
      "role": "user",
      "created_at": "2026-04-10T08:09:10Z",
      "content": [
        {
          "type": "text",
          "text": "Can you help me draft requirements for our new dashboard feature?"
        }
      ],
      "files": [
        {
          "id": "claude_file_01UaT9wBcDfGhJkLmNpQrSv7",
          "filename": "dashboard_mockup_v1.pdf",
          "mime_type": "application/pdf",
          "size_bytes": 482133,
          "md5": "56367e4d2705cc9c025ad07424e944f0",
          "created_at": "2026-04-10T08:09:10Z"
        }
      ]
    },
    {
      "id": "claude_chat_msg_01M8tFcHwbQ2kY6NpEjRZv4D",
      "role": "assistant",
      "created_at": "2026-04-10T08:09:11Z",
      "content": [
        {
          "type": "text",
          "text": "I'd be happy to help you draft requirements for your dashboard feature..."
        }
      ],
      "generated_files": [
        {
          "id": "claude_gen_file_01TbR8wAcCeFhJkLnPqStUvX",
          "filename": "requirements_summary.csv",
          "mime_type": "text/csv",
          "size_bytes": 2048,
          "md5": "89968669461d95416549937168269d6b"
        },
        {
          "id": "claude_file_01Qm7RzKdTgWnYbVx3HcLpE5",
          "filename": "requirements_tracker.xlsx",
          "mime_type": "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
          "size_bytes": 18432,
          "md5": "5ccf4e7dd3bdfa729883d6764631ac60"
        }
      ],
      "artifacts": [
        {
          "id": "claude_artifact_01HqRsTuVwXyZa2BcDeFgH4J",
          "version_id": "claude_artifact_version_01KmNpQrSt3UvWxYz5AbCdEfG",
          "title": "Dashboard Requirements Draft",
          "artifact_type": "text/markdown"
        }
      ]
    }
  ],
  "has_more": false,
  "first_id": "eyJtc2dfdXVpZCI6ICIwZjcwYjA2Ni0uLi4ifQ==",
  "last_id": "eyJtc2dfdXVpZCI6ICJhNGUwYjE3Mi0uLi4ifQ=="
}
```

`files`, `generated_files`, dan `artifacts` masing-masing dapat bernilai `null` pada pesan tertentu. `files` adalah file dan lampiran teks (misalnya, PDF, gambar, spreadsheet, dokumen, dan teks yang ditempel) yang dilampirkan pengguna ke pesan, sebagaimana disimpan oleh claude.ai. Pada pesan asisten, `files` juga dapat menyertakan file yang diberikan Claude kepada pengguna dari sesi di cloud. `generated_files` adalah file biner yang dibuat asisten selama percakapan melalui penggunaan alat (misalnya, PDF, spreadsheet, atau slide deck). `artifacts` adalah dokumen berversi (misalnya, kode atau Markdown) yang dihasilkan atau diperbarui asisten dalam responsnya; sebuah artifact dapat direvisi di beberapa giliran asisten dalam chat yang sama, dan setiap revisi muncul sebagai `version_id` baru di bawah `id` artifact yang sama. Kirimkan `id` setiap entri (atau `version_id` untuk artifact) ke endpoint konten yang sesuai di [Mengambil file dan artifact](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#retrieve-files-and-artifacts) untuk mengunduhnya. `id` di `generated_files` diawali dengan `claude_gen_file_` atau `claude_file_`. Pilih endpoint berdasarkan prefiks, bukan berdasarkan array asal entri.

Sebagai gantinya, artifact yang dibuat Claude dalam chat dapat berupa artifact kode (prefiks ID `cart_`). Artifact kode tidak ada di `artifacts`. [Mencantumkan artifact kode](https://platform.claude.com/docs/id/api/compliance/apps/code/artifacts/list) mengembalikannya, tetapi tidak mengidentifikasi chat asal masing-masing artifact.

### Tag pada chat

Pengguna dapat menetapkan tag, seperti kode biaya, pada chat yang tidak berada dalam proyek. Tag tersedia untuk organisasi Claude Enterprise yang memenuhi syarat. Untuk mengetahui apakah organisasi Anda memenuhi syarat, lihat [Track spend by cost code with project tags](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags) di Pusat Bantuan Claude.

[Mencantumkan chat](https://platform.claude.com/docs/id/api/compliance/apps/chats/list) dan [Mendapatkan pesan chat](https://platform.claude.com/docs/id/api/compliance/apps/chats/messages/list) mengembalikan tag sebuah chat dalam objek `tags`. Objek tersebut memetakan kunci setiap tag ke nilai tag saat ini, seperti `{"cost_code": "CC-4410"}`.

`tags` tidak pernah bernilai `null`: chat tanpa tag memiliki `{}`. Sebuah chat juga memiliki `{}` dalam kasus-kasus seperti berikut:

* Chat berada dalam proyek. `tags` tidak pernah memuat [tag proyek](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#tags-on-a-project). Jika chat dipindahkan keluar dari proyek, `tags` kembali memuat tag milik chat itu sendiri.
* Chat telah dihapus, sehingga `deleted_at` terisi.
* Organisasi chat tidak memenuhi syarat untuk tag.

Jika API tidak dapat membaca tag sebuah chat, permintaan mengembalikan error 503. Ulangi permintaan dengan backoff, sebagaimana dijelaskan di [500 Internal Server Error](https://platform.claude.com/docs/id/manage-claude/compliance-errors#500-internal-server-error). Pada Mencantumkan chat, satu chat dengan tag yang tidak dapat dibaca menggagalkan seluruh halaman hasil.

Perubahan tag mungkin tidak mengubah `updated_at` sebuah chat, sehingga ekspor yang Anda jaga tetap mutakhir berdasarkan `updated_at` dapat melewatkan perubahan tag tersebut. Untuk mengikuti perubahan tag, baca aktivitas `claude_chat_tags_updated` di [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed). Aktivitas ini memiliki batasan berikut:

* Aktivitas mencantumkan ID (prefiks ID `tkey_`) dari kunci tag yang berubah, tidak pernah teks kunci tag atau nilainya. Untuk membaca teks kunci tag, [ambil kunci tag berdasarkan ID-nya](https://platform.claude.com/docs/id/manage-claude/project-tags/rules-and-limits#endpoints) dengan kunci Admin API Enterprise yang memiliki [scope `read:project_tags`](https://platform.claude.com/docs/id/manage-claude/enterprise-admin-api-key-scopes#admin-api-project-tags).
* Memindahkan chat ke dalam atau keluar dari proyek tidak mencatat aktivitas tersebut.

Pengguna juga dapat menetapkan tag pada sesi. Lihat [Tag pada sesi lokal](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#tags-on-a-local-session) dan [Tag pada sesi jarak jauh](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#tags-on-a-remote-session).

### Apa yang tidak dikembalikan oleh pesan chat

Ketika chat berlanjut dalam sesi di cloud, [Mendapatkan pesan chat](https://platform.claude.com/docs/id/api/compliance/apps/chats/messages/list) tidak mengembalikan semua yang terjadi dalam sesi tersebut:

* **File yang tidak diberikan Claude kepada pengguna:** Beberapa file tetap berada di sesi, seperti file perantara yang ditulis oleh skrip. File tersebut tidak ada di `files` atau `generated_files`, dan tidak ada endpoint yang mengunduhnya.
* **Panggilan alat subagen:** Ketika Claude mendelegasikan pekerjaan ke “subagent” (subagen), chat menyertakan delegasi tersebut, hasilnya, serta file dan artifact yang dibuat atau dikirim oleh subagen. Panggilan alat subagen lainnya, termasuk panggilan konektor dan web, ada di [transkrip sesi jarak jauh](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-a-remote-session-transcript), tempat panggilan tersebut tidak ditandai sebagai milik subagen. Panggilan di dalam skill atau subagen lain yang dijalankan oleh subagen tidak selalu dikembalikan.
* **Koneksi jaringan:** Tidak ada endpoint yang mencantumkan koneksi jaringan yang dicoba oleh sesi. Aktivitas jaringan hanya terlihat melalui panggilan alat dan hasil yang dikembalikan oleh endpoint.

## Mengambil file dan artifact

File dan artifact diunduh berdasarkan ID. File dan artifact tidak dicantumkan secara terpisah, kecuali artifact yang dikembalikan oleh [Mencantumkan artifact kode](https://platform.claude.com/docs/id/api/compliance/apps/code/artifacts/list), seperti dokumen Claude Docs (lihat akhir bagian ini). Semua ID lainnya berasal dari endpoint pesan chat di [Mengambil chat dan pesan](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#retrieve-chats-and-messages) (array `files`, `generated_files`, dan `artifacts` pada setiap pesan) atau, untuk unggahan tingkat proyek, dari [endpoint lampiran proyek](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#retrieve-projects-and-attachments).

Pilih endpoint yang cocok dengan prefiks ID Anda dan data yang Anda butuhkan. Endpoint konten file yang sama melayani file chat, file proyek, dan entri `generated_files` yang ID-nya diawali dengan `claude_file_`. Endpoint file dan endpoint file yang dihasilkan masing-masing menolak ID milik yang lain dengan error 400; lihat [ID file tidak valid](https://platform.claude.com/docs/id/manage-claude/compliance-errors#invalid-file-id).

| Anda memiliki | Anda menginginkan | Gunakan endpoint ini |
| ----- | ----- | ----- |
| ID `claude_file_*` atau `claude_proj_file_*` | Konten file | [Mengunduh konten file](https://platform.claude.com/docs/id/api/compliance/apps/chats/files/download) |
| ID `claude_file_*` atau `claude_proj_file_*` | Hanya metadata file | [Mendapatkan metadata file](https://platform.claude.com/docs/id/api/compliance/apps/chats/files/retrieve) |
| ID `claude_gen_file_*` | Konten biner file yang dihasilkan alat | [Mengunduh file yang dihasilkan Claude](https://platform.claude.com/docs/id/api/compliance/apps/chats/generated_files/download) |
| ID `claude_gen_file_*` | Hanya metadata file yang dihasilkan alat | [Mendapatkan metadata file yang dihasilkan](https://platform.claude.com/docs/id/api/compliance/apps/chats/generated_files/retrieve) |
| ID `claude_artifact_version_*` | Teks satu versi artifact | [Mengunduh konten artifact](https://platform.claude.com/docs/id/api/compliance/apps/artifacts/download) |
| ID `claude_artifact_version_*` | Hanya metadata versi artifact | [Mendapatkan metadata artifact](https://platform.claude.com/docs/id/api/compliance/apps/artifacts/retrieve) |
| ID `claude_proj_doc_*` | Konten teks biasa dokumen proyek | [Mendapatkan konten dokumen proyek](https://platform.claude.com/docs/id/api/compliance/apps/projects/documents/retrieve) |
| ID `claude_proj_doc_*` | Hanya metadata dokumen proyek | [Mendapatkan metadata dokumen proyek](https://platform.claude.com/docs/id/api/compliance/apps/projects/documents/metadata) |

Endpoint konten file melakukan streaming konten yang disimpan claude.ai untuk file tersebut sebagai respons biner chunked. Konten itu tidak selalu identik dengan file yang diunggah pengguna. Gambar dapat disajikan sebagai salinan yang telah diproses, bukan byte yang diunggah. Beberapa dokumen yang dilampirkan ke chat (misalnya, file Word, file PowerPoint, dan beberapa PDF) disimpan sebagai teks yang diekstrak claude.ai darinya. Untuk dokumen ini, endpoint mengembalikan teks yang diekstrak dengan nama file asli, dan dokumen asli tidak tersedia melalui Compliance API. Bidang `size_bytes` dan `md5` mendeskripsikan konten yang disimpan, bukan file yang diunggah. Nama file dan `mime_type` masih dapat menyebut format dokumen yang diunggah. Identifikasi format file dari byte yang dikembalikan, bukan dari nama atau tipe yang dideklarasikan.

Respons membawa header berikut:

* `Content-Disposition: attachment; filename*=utf-8''<percent-encoded filename>` membawa nama file dalam bentuk diperluas RFC 5987. Bentuk diperluas digunakan untuk setiap nama file, bukan hanya yang non-ASCII.
* `Content-Type` membawa tipe MIME yang dicatat untuk konten yang disimpan, yang untuk dokumen yang disimpan sebagai teks yang diekstrak masih dapat menyebut format dokumen asli.
* `Content-MD5` membawa digest MD5 dari byte yang disajikan, dienkode base64 sebagaimana ditentukan dalam RFC 1864.
* `Transfer-Encoding: chunked` selalu disetel.

```bash cURL
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/apps/chats/files/claude_file_01UaT9wBcDfGhJkLmNpQrSv7/content" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21" \
  --output "dashboard_mockup_v1.pdf"
```

Di curl, opsi `--remote-header-name` (`-J`), yang biasanya menyimpan unduhan dengan nama file `Content-Disposition`, tidak membaca bentuk `filename*`, jadi tentukan sendiri nama file yang disimpan dengan `--output`. Dalam skrip, ambil nama dari bidang `filename` file di respons pesan chat atau [Mendapatkan metadata file](https://platform.claude.com/docs/id/api/compliance/apps/chats/files/retrieve), atau dekode `filename*`. Apa pun caranya, perlakukan nama tersebut sebagai tidak tepercaya sebelum menggunakannya sebagai path output:

* Pertahankan hanya nama dasarnya.
* Izinkan hanya karakter yang aman di sistem file Anda.
* Tolak nama yang diawali dengan `-` atau `.`.

Tidak seperti endpoint konten file, endpoint konten artifact mengembalikan objek JSON. Kirimkan `version_id` dari salah satu entri dalam array `artifacts` pesan asisten, bukan `id` stabil artifact; setiap versi baru artifact memiliki `version_id` sendiri. Bidang `content` pada respons memuat tepat teks versi tersebut, dan bidang `title` serta `artifact_type` mendeskripsikan artifact. [Mendapatkan metadata artifact](https://platform.claude.com/docs/id/api/compliance/apps/artifacts/retrieve) menghitung `size_bytes` dan `md5` atas enkoding UTF-8 dari teks tersebut, jadi bandingkan dengan nilai `content`, bukan seluruh body respons.

Dokumen Claude Docs dicantumkan secara terpisah, oleh [Mencantumkan artifact kode](https://platform.claude.com/docs/id/api/compliance/apps/code/artifacts/list), dengan `artifact_type` disetel ke `claude_docs`. Daftar `versions` sebuah dokumen kosong dan `published_version_id`-nya bernilai `null`. Untuk mengunduh teks terkini dokumen, panggil `GET /v1/compliance/apps/code/artifacts/{artifact_id}/content?multi_file_format=zip`. Ini mengembalikan arsip ZIP dengan satu file Word (.docx) untuk setiap tab yang berisi teks. Komentar, file yang diunggah, dan riwayat pengeditan tidak disertakan. Mengunduh Claude Docs melalui Compliance API berada dalam tahap beta.

### Label sensitivitas Microsoft Purview (label MIP)

Tempat-tempat berikut di Compliance API dapat mengembalikan label sensitivitas yang dimiliki sebuah file saat diunggah:

* [Mendapatkan metadata file](https://platform.claude.com/docs/id/api/compliance/apps/chats/files/retrieve), untuk file di chat
* Entri `files` dari [Mendapatkan pesan chat](https://platform.claude.com/docs/id/api/compliance/apps/chats/messages/list)
* Aktivitas `claude_file_uploaded`, `claude_project_file_uploaded`, dan `claude_project_document_uploaded` di [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed)

Organisasi menggunakan Microsoft Purview Information Protection untuk mengklasifikasikan file dengan [label sensitivitas](https://learn.microsoft.com/purview/sensitivity-labels) (label MIP), seperti Confidential. Compliance API menampilkan “sensitivity labels” (label sensitivitas) dari file Word, Excel, PowerPoint, dan PDF yang diunggah anggota ke chat atau proyek. Anthropic membacanya dari file, sehingga Microsoft Purview tidak memerlukan penyiapan apa pun.

Label tersedia dalam versi beta untuk organisasi Claude Enterprise, tanpa perlu diaktifkan. Beberapa organisasi, seperti yang menggunakan paket Enterprise yang siap HIPAA atau dengan “zero data retention” (retensi data nol), tidak mendapatkannya.

Beberapa konten yang sampai ke Claude hanya sebagai teks tidak memiliki label di tempat-tempat ini. Contohnya antara lain:

* Teks dari [konektor Claude](https://claude.com/docs/connectors/getting-started)
* File Word dan PowerPoint dalam proyek di claude.ai
* File Word dan PowerPoint dalam chat dengan [eksekusi kode](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude) nonaktif

Setiap tempat dapat memiliki field ini:

```json
{
  "purview_sensitivity_labels": {
    "type": "found",
    "labels": [
      {
        "label_id": "1e5447a7-0548-4856-b1af-4c253c3ad016",
        "entra_tenant_id": "f44a5b26-9898-45b5-9cf1-e62a1a758d3c",
        "set_at": "2026-09-30T14:02:11Z",
        "has_protection": false
      }
    ]
  }
}
```

Field `type` menunjukkan apakah Anthropic membaca label tersebut:

| `type` | Artinya |
| ----- | ----- |
| `found` | `labels` mencantumkan hingga 16 label yang ditemukan Anthropic. Daftar tersebut bisa kosong atau tidak lengkap. |
| `unreadable` | Anthropic tidak dapat membaca label, misalnya dari file Office yang rusak, dilindungi kata sandi, atau berformat lama. |
| `not_applicable` | Anthropic tidak membaca label dari jenis file ini, seperti gambar. |
| `not_checked` | Anthropic tidak membaca label, seperti pada file berukuran lebih dari 30 MiB, atau pembacaan tidak selesai. |
| Tidak ada field, atau `null` | Anthropic tidak mencatat jawaban apa pun. Penyebabnya antara lain organisasi yang tidak mendapatkan label, unggahan dari sebelum label diaktifkan, dan beberapa cara menambahkan file. |

Perlakukan `type` yang tidak ada dalam tabel ini sebagai `not_checked`.

Di metadata file dan pesan chat, `purview_sensitivity_labels` selalu tidak ada atau bernilai `null` untuk file proyek. File tanpa field ini masih dapat memiliki label, dan Activity Feed mungkin menampilkannya.

Setiap entri di `labels` memiliki `label_id`, yaitu GUID label. Field lainnya dapat bernilai `null` atau tidak ada. Siapa pun yang dapat mengedit file dapat mengubah atau menghapus nilai-nilai ini sebelum diunggah. Untuk deskripsi field, lihat [Mendapatkan metadata file](https://platform.claude.com/docs/id/api/compliance/apps/chats/files/retrieve).

Entri di `labels` dapat menyertakan `label_name`, yaitu nama label yang disimpan di dalam file. Metadata file dan pesan chat dapat mengembalikannya, tetapi Activity Feed tidak. File yang diunggah sebelum 9 Desember 2026 tidak memiliki `label_name`, dan beberapa file yang lebih baru tidak menyimpannya.

`label_name` dapat berbeda dari nama tampilan label di Microsoft Purview. Untuk memetakan setiap `label_id` ke nama tampilannya, [tampilkan daftar label Anda di Microsoft Purview](https://learn.microsoft.com/purview/create-sensitivity-labels).

Untuk mengizinkan atau menolak unggahan berdasarkan label, lihat [pemeriksaan label di Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks-configuration#check-labels-only).

## Mengambil proyek dan lampiran

Proyek menggabungkan chat yang terkait bersama dengan instruksi kustom, konten basis pengetahuan, dan file atau dokumen teks yang dilampirkan. Compliance API mengekspos metadata proyek, detail proyek, dan daftar lampiran milik sebuah proyek.

* [Mencantumkan proyek](https://platform.claude.com/docs/id/api/compliance/apps/projects/list)
* [Mendapatkan detail proyek](https://platform.claude.com/docs/id/api/compliance/apps/projects/retrieve)
* [Mencantumkan lampiran proyek](https://platform.claude.com/docs/id/api/compliance/apps/projects/attachments/list)
* [Mendapatkan konten dokumen proyek](https://platform.claude.com/docs/id/api/compliance/apps/projects/documents/retrieve)

Endpoint yang sama juga mengembalikan proyek dalam pengalaman Projects baru, tempat Claude menjalankan pekerjaan dalam [sesi jarak jauh](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-remote-sessions). Lihat [Pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#the-new-projects-experience) untuk perbedaannya.

Hasil proyek diurutkan berdasarkan tanggal pembuatan secara menaik. Hasil lampiran diurutkan berdasarkan `created_at` secara menaik, dengan nilai yang sama diurutkan berdasarkan `id`. Respons daftar proyek dan daftar lampiran melakukan paginasi dengan token halaman `next_page` yang opak, alih-alih kursor `first_id`/`last_id` yang digunakan oleh chat dan Activity Feed. Kirimkan token kembali sebagai parameter kueri `page` pada permintaan berikutnya. Satu halaman dari kedua daftar tersebut dapat memuat lebih sedikit entri daripada `limit`, atau tidak ada sama sekali, bahkan ketika `has_more` bernilai `true`. Teruskan paginasi hingga `has_more` bernilai `false`. Untuk proyek dalam pengalaman Projects baru, hasil lampiran diurutkan berdasarkan path file, bukan `created_at`.

### Tag pada proyek

[Mendapatkan detail proyek](https://platform.claude.com/docs/id/api/compliance/apps/projects/retrieve) mengembalikan tag proyek dalam objek `tags`. [Mencantumkan proyek](https://platform.claude.com/docs/id/api/compliance/apps/projects/list) tidak mengembalikan tag.

Objek `tags` proyek bekerja seperti [objek `tags` chat](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#tags-on-a-chat). Objek tersebut tidak pernah bernilai `null`. Nilainya `{}` dalam kasus seperti proyek yang dihapus atau organisasi yang tidak memenuhi syarat untuk tag. Permintaan mengembalikan error 503 jika API tidak dapat membaca tag. Perubahan tag mungkin tidak mengubah `updated_at`.

Untuk mengikuti perubahan tag, baca aktivitas `claude_project_tags_updated` di [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed). Aktivitas mencantumkan ID dari kunci tag yang berubah, tidak pernah teks kunci tag atau nilainya. Untuk membaca teks kunci tag, lihat [Tag pada chat](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#tags-on-a-chat).

### File proyek versus dokumen proyek

Lampiran proyek memiliki salah satu dari dua bentuk. Bidang `type` pada setiap entri menunjukkan bentuk yang mana.

| `type` | Isinya | Prefiks ID | Endpoint konten |
| ----- | ----- | ----- | ----- |
| `project_file` | Unggahan file, seperti PDF, gambar, atau spreadsheet | `claude_file_`, atau `claude_proj_file_` dalam pengalaman Projects baru | [Mengunduh konten file](https://platform.claude.com/docs/id/api/compliance/apps/chats/files/download) |
| `project_doc` | Dokumen teks biasa (selalu `text/plain`). Ini termasuk dokumen, seperti file Word, yang dikonversi claude.ai menjadi teks saat ditambahkan ke proyek. | `claude_proj_doc_` | [Mendapatkan konten dokumen proyek](https://platform.claude.com/docs/id/api/compliance/apps/projects/documents/retrieve) |

Konsumen yang menelusuri daftar lampiran harus bercabang berdasarkan `type` dan memanggil endpoint konten yang sesuai untuk setiap entri. Permintaan berikut mencantumkan satu halaman lampiran; lakukan paginasi dengan mengirimkan `next_page` kembali sebagai parameter `page` hingga `has_more` bernilai `false`.

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/apps/projects/claude_proj_01KGp4eZNug9ri4kE35RSppq/attachments" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

```json Response
{
  "data": [
    {
      "id": "claude_file_01UaT9wBcDfGhJkLmNpQrSv7",
      "created_at": "2026-04-10T08:09:10Z",
      "filename": "dashboard_mockup_v1.pdf",
      "mime_type": "application/pdf",
      "size_bytes": 482133,
      "md5": "56367e4d2705cc9c025ad07424e944f0",
      "type": "project_file"
    },
    {
      "id": "claude_proj_doc_01YnT8sBcWvUtXzQpMkRfDgH",
      "created_at": "2026-04-10T08:09:11Z",
      "filename": "requirements.md",
      "mime_type": "text/plain",
      "type": "project_doc"
    }
  ],
  "has_more": false,
  "next_page": null
}
```

### Pengalaman Projects baru

Dalam pengalaman Projects baru, sebuah proyek adalah satu percakapan berkelanjutan tempat Claude mengoordinasikan pekerjaan terkait dan memulai thread untuk setiap tugas. Lihat [Biarkan Claude mengoordinasikan pekerjaan berkelanjutan dengan Projects](https://code.claude.com/docs/en/claude-projects). Proyek klasik mengelompokkan chat.

Endpoint proyek mengembalikan kedua jenis tersebut dalam satu daftar dan dengan bidang yang sama. `is_coordinated` menunjukkan jenis sebuah proyek: `true` untuk proyek dalam pengalaman Projects baru, `false` untuk proyek klasik.

Proyek dalam pengalaman Projects baru berbeda dari proyek klasik sebagai berikut:

* **ID:** ID-nya diawali dengan `chan_`, bukan `claude_proj_`. Perlakukan ID proyek sebagai string opak, dan baca `is_coordinated`, bukan prefiksnya, untuk membedakan kedua jenis tersebut. Setiap endpoint di halaman ini yang membaca proyek berdasarkan ID menerima kedua bentuk tersebut.
* **Percakapan:** Proyek ini memuat sesi jarak jauh, bukan chat. `chats_count`-nya menghitung sesi tersebut, hingga 5.000. Untuk mengambilnya, lihat [Mencantumkan sesi proyek](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#list-a-projects-sessions).
* **File:** Setiap kali file disimpan, file tersebut mendapatkan ID baru, dan ID sebelumnya kemudian mengembalikan 404. 404 tersebut tidak berarti file telah hilang. Untuk mendapatkan ID saat ini, panggil [Mencantumkan lampiran proyek](https://platform.claude.com/docs/id/api/compliance/apps/projects/attachments/list) lagi.
* **Proyek yang dihapus:** Ketika pengguna menghapus proyek dalam pengalaman Projects baru, API berhenti mengembalikan proyek tersebut beserta file-filenya, dan sesi-sesinya ikut terhapus bersamanya. Lihat [Retensi dan penghapusan](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retention-and-deletion). Proyek klasik yang dihapus pengguna tetap tercantum, dengan `deleted_at` terisi.
* **Permintaan penghapusan:** Lihat [Menghapus proyek atau file dalam pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience).

## Menghapus konten

<Warning>
  Setiap penghapusan yang berhasil bersifat permanen. Tidak ada jendela pemulihan. Penghapusan tidak selalu menghapus semua konten terkait. Lihat [Konten yang tersisa setelah penghapusan](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#content-that-remains-after-a-delete).
</Warning>

Compliance API memiliki endpoint penghapusan untuk chat, file, dokumen proyek, dan seluruh proyek. Chat yang dihapus dengan Menghapus chat tidak dapat dipulihkan, dan tidak lagi muncul di respons daftar setelahnya.

* [Menghapus chat](https://platform.claude.com/docs/id/api/compliance/apps/chats/delete): juga menghapus pesan chat dan file apa pun yang dilampirkan ke pesan tersebut.
* [Menghapus file](https://platform.claude.com/docs/id/api/compliance/apps/chats/files/delete): menangani file chat maupun file proyek.
* [Menghapus dokumen proyek](https://platform.claude.com/docs/id/api/compliance/apps/projects/documents/delete): menghapus satu dokumen proyek berdasarkan ID.
* [Menghapus proyek](https://platform.claude.com/docs/id/api/compliance/apps/projects/delete): untuk proyek klasik, lihat [Melepaskan chat sebelum menghapus proyek](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#detach-chats-before-deleting-a-project). Untuk proyek dalam pengalaman Projects baru, lihat [Menghapus proyek atau file dalam pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience).

Untuk chat dalam pengalaman Claude terpadu, [Menghapus chat](https://platform.claude.com/docs/id/api/compliance/apps/chats/delete) juga menghapus sesi di cloud yang dimulai untuk chat tersebut. Ini tidak menghapus sesi yang dimulai oleh sesi-sesi tersebut.

Keempat endpoint memerlukan scope `delete:compliance_user_data`, yang diberikan terpisah dari scope baca saat Compliance Access Key dibuat.

Permintaan berikut menghapus satu chat. Pola yang sama berlaku untuk endpoint penghapusan lainnya; hanya URL yang berubah.

```bash cURL
# PERINGATAN: Operasi ini menghapus chat secara PERMANEN, beserta semua pesannya,
# dan semua file terlampir. Penghapusan tidak dapat dibatalkan. Ini
# memerlukan scope `delete:compliance_user_data`, yang diberikan terpisah
# dari `read:compliance_user_data` saat Compliance Access Key dibuat.
# Pastikan Anda memiliki otorisasi eksplisit sebelum menjalankan ini.

curl --fail-with-body -sS -X DELETE \
  "https://api.anthropic.com/v1/compliance/apps/chats/claude_chat_01H5CWunD7RpVJ5bHa8RCkja" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

```json Response
{
  "id": "claude_chat_01H5CWunD7RpVJ5bHa8RCkja",
  "type": "claude_chat_deleted"
}
```

Setiap penghapusan yang berhasil mengembalikan envelope konfirmasi kecil dengan `id` dan diskriminator `type`. Endpoint chat mengembalikan `claude_chat_deleted`; periksa bidang `type` sebelum menganggap penghapusan telah dikonfirmasi. Lihat skema respons di halaman [referensi API](https://platform.claude.com/docs/id/api/compliance/apps) setiap endpoint penghapusan untuk nilai `type` persis yang dikembalikan endpoint lainnya.

### Konten yang tersisa setelah penghapusan

Beberapa konten dapat tetap tersisa setelah penghapusan:

* **File yang diberikan Claude kepada pengguna:** Dalam pengalaman Claude terpadu, hampir semua file yang diberikan Claude kepada pengguna ikut terhapus bersama chat, kecuali jika chat atau proyek lain di organisasi Anda menggunakannya. File yang diberikan Claude sebelum 8 Oktober 2026 dapat tetap tersisa, bagaimanapun cara chat dihapus.
* **Artifact kode:** Menghapus chat tidak menghapus artifact kode yang dibuat Claude di dalamnya. Hapus artifact tersebut dengan [Menghapus artifact kode](https://platform.claude.com/docs/id/api/compliance/apps/code/artifacts/delete).
* **Salinan file di cloud:** [Menghapus file](https://platform.claude.com/docs/id/api/compliance/apps/chats/files/delete) tidak menghapus salinan file di sesi chat di cloud. Menghapus chat akan menghapus sesi yang dimulai untuk chat tersebut, tetapi tidak menghapus sesi yang dimulai oleh sesi-sesi tersebut.
* **Salinan file untuk eksekusi kode:** Untuk file yang diunggah ke chat dengan eksekusi kode aktif, [Menghapus file](https://platform.claude.com/docs/id/api/compliance/apps/chats/files/delete) tidak menghapus salinan yang disimpan chat untuk menjalankan kode. Untuk menghapus salinan tersebut, hapus setiap chat yang menggunakan file tersebut.
* **Tugas terjadwal:** [Menghapus proyek](https://platform.claude.com/docs/id/api/compliance/apps/projects/delete) tidak menghapus tugas terjadwal Cowork di dalam proyek klasik, dan tidak ada endpoint Compliance API yang menghapusnya. Pengguna yang memiliki tugas dapat menghapusnya di claude.ai.
* **Proyek dalam pengalaman Projects baru:** Menghapus salah satu proyek ini atau file-filenya dapat menyisakan sebagian konten. Lihat [Konten yang dapat disisakan oleh penghapusan](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#content-the-delete-can-leave).

Setelah chat dihapus, tidak ada endpoint yang mencantumkan file yang tersisa berdasarkan chat. Untuk menghapus file yang diberikan Claude kepada pengguna:

1. Sebelum chat dihapus, panggil [Mendapatkan pesan chat](https://platform.claude.com/docs/id/api/compliance/apps/chats/messages/list) dan kumpulkan setiap ID `claude_file_` di `generated_files`, serta di `files` pada pesan asisten. Endpoint tidak mengembalikan ID ini setelah chat dihapus, dan mungkin tidak mencantumkan setiap file yang tersisa.
2. Sebelum atau setelah chat dihapus, kirimkan setiap ID ke [Menghapus file](https://platform.claude.com/docs/id/api/compliance/apps/chats/files/delete). Endpoint ini menghapus file meskipun chat atau proyek lain menggunakannya. Endpoint ini mengembalikan 404 untuk file yang sudah dihapus.

### Melepaskan chat sebelum menghapus proyek

Proyek klasik tidak dapat dihapus selama masih ada chat yang terlampir padanya. API mengembalikan 409 dengan body ini:

```json
{
  "error": {
    "type": "invalid_request_error",
    "message": "The \"claude_proj_01KGp4eZNug9ri4kE35RSppq\" project cannot be deleted as it has chats attached to it. Delete or detach all chats, and try deleting the project again."
  }
}
```

Untuk mengatasinya, cantumkan chat proyek dengan `GET /v1/compliance/apps/chats?user_ids[]={user_id}&project_ids[]={project_id}` (filter `project_ids[]` memerlukan setidaknya satu nilai `user_ids[]`; enumerasikan ID melalui [Mencantumkan pengguna organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#list-organization-users)), hapus masing-masing dengan `DELETE /v1/compliance/apps/chats/{claude_chat_id}` (atau pindahkan keluar dari proyek melalui claude.ai), lalu coba lagi penghapusan proyek.

### Menghapus proyek atau file dalam pengalaman Projects baru

Endpoint berikut menghapus proyek dalam pengalaman Projects baru atau salah satu lampirannya:

* [Menghapus proyek](https://platform.claude.com/docs/id/api/compliance/apps/projects/delete) menghapus proyek beserta sesi jarak jauhnya, lampirannya, dan memori yang disimpan Claude untuknya. Sesi yang sedang berjalan akan berhenti.
* [Menghapus file](https://platform.claude.com/docs/id/api/compliance/apps/chats/files/delete) menghapus salah satu lampiran proyek, dengan ID file saat ini. Ekspor file tersebut terlebih dahulu jika Anda harus menyimpannya.

Setelah salah satu panggilan tersebut berhasil, Compliance API tidak lagi mengembalikan apa yang telah dihapusnya. Setelah itu, konten yang tersimpan dihapus. Untuk apa yang dapat tersisa, lihat [Konten yang dapat disisakan oleh penghapusan](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#content-the-delete-can-leave).

Untuk menghapus proyek:

<Steps>
  <Step title="Ekspor apa yang harus Anda simpan">
    Ekspor dari sumber-sumber berikut:

    * [Sesi proyek](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#list-a-projects-sessions). Daftar sesi dapat tidak menyertakan beberapa sesi lama, dan penghapusan tetap dapat menghapusnya.
    * [Lampiran proyek](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#retrieve-projects-and-attachments).
    * Chat milik pemilik proyek. Untuk menemukannya, panggil [Mencantumkan chat](https://platform.claude.com/docs/id/api/compliance/apps/chats/list) dengan ID pemilik di `user_ids[]` dan tanpa `project_ids[]`. Lihat [Chat yang dapat terpengaruh oleh penghapusan](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#chats-the-delete-can-affect).
  </Step>

  <Step title="Hapus proyek">
    Panggil Menghapus proyek. Jika panggilan gagal, lihat bagian yang sesuai dengan responsnya:

    * **403:** [Penghapusan ditolak oleh pengaturan organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-errors#delete-refused-by-organization-settings)
    * **409:** [Sesi yang memblokir penghapusan](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#sessions-that-block-the-delete)
    * **Timeout, 429, atau 5xx:** [Penghapusan sebagian dan percobaan ulang](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#partial-deletes-and-retries)
  </Step>

  <Step title="Konfirmasi penghapusan">
    200 dari penghapusan berarti proyek telah hilang. Jika panggilan penghapusan terakhir Anda tidak mengembalikan 200, panggil [Mendapatkan detail proyek](https://platform.claude.com/docs/id/api/compliance/apps/projects/retrieve). Gunakan kunci yang memiliki scope baca dan mencakup organisasi proyek tersebut.

    | Mendapatkan detail proyek mengembalikan | Artinya |
    | ----- | ----- |
    | Proyek | Proyek belum dihapus. |
    | 404, jika pembacaan seperti [Mencantumkan proyek](https://platform.claude.com/docs/id/api/compliance/apps/projects/list) mengembalikan proyek tersebut tepat sebelum penghapusan | Proyek biasanya telah hilang. |
    | 403 atau 404 lainnya | Respons tidak menunjukkan apakah proyek telah hilang. |
  </Step>
</Steps>

#### Chat yang dapat terpengaruh oleh penghapusan

Menghapus proyek dapat memengaruhi dua jenis chat. Chat ini dapat berada di proyek mana pun atau tidak berada di proyek sama sekali, dan respons penghapusan tidak menyebutkannya.

* **Chat dari proyek klasik yang telah di-upgrade:** Chat ini dapat berlanjut dalam sesi di cloud. [Meng-upgrade proyek klasik](https://code.claude.com/docs/en/claude-projects#members-keep-classic-projects) memindahkan sebagian besar sesi pemilik di dalamnya ke proyek baru. Menghapus proyek dapat menghapus sebagian sesi tersebut.

  Chat yang sesinya dihapus tetap ada, dan [Mendapatkan pesan chat](https://platform.claude.com/docs/id/api/compliance/apps/chats/messages/list) masih mengembalikan pesannya. Chat tersebut dapat berhenti menerima pesan baru dan kehilangan [konten yang hanya disimpan oleh sesinya](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#what-chat-messages-do-not-return). Untuk menghapusnya, gunakan [Menghapus chat](https://platform.claude.com/docs/id/api/compliance/apps/chats/delete).

* **Chat yang dibuka dari sesi Cowork:** Jika pemilik proyek membuka chat dari sesi Cowork yang dihapus oleh penghapusan, chat tersebut dapat berhenti menerima pesan. Jangan mengandalkan chat semacam itu tetap ada setelah panggilan.

#### Konten yang dapat disisakan oleh penghapusan

Menghapus proyek dapat menyisakan konten berikut:

* **Sesi jarak jauh:** Sebagian sesi jarak jauh proyek dapat tetap tersisa.
* **Sesi dari sebelum upgrade:** Sesi dari sebelum [upgrade dari proyek klasik](https://code.claude.com/docs/en/claude-projects#members-keep-classic-projects) dapat tetap tersisa. Hingga penghapusan dilakukan, API mencantumkan sesi-sesi ini di bawah proyek baru.
* **Tugas terjadwal:** Penghapusan mengakhiri sebagian tugas terjadwal proyek, dan tugas lainnya dapat terus berjalan. Pengguna yang memiliki tugas dapat menghapusnya di claude.ai.
* **Artifact yang dipublikasikan dan file lokal:** Artifact yang dipublikasikan oleh sesi-sesi tersebut tetap ada. Begitu pula file yang ditinggalkan sesi-sesi tersebut di komputer pengguna atau di runner yang di-host sendiri.
* **Unggahan:** Ketika pengguna melampirkan file ke pesan di dalam proyek, proyek menyimpan salinannya sendiri. Menghapus proyek atau salinan tersebut dapat menyisakan file yang diunggah pengguna.
* **Chat:** Sebagian chat dapat tetap tersisa. Lihat [Chat yang dapat terpengaruh oleh penghapusan](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#chats-the-delete-can-affect).

#### Penghapusan sebagian dan percobaan ulang

Menghapus proyek dengan banyak sesi dapat memerlukan beberapa panggilan. Respons 429, atau respons 503 tanpa kode error, dapat muncul setelah sebagian sesinya dihapus. Sesi-sesi tersebut tetap terhapus.

Setelah panggilan yang tidak mengembalikan 200, gunakan baris pertama yang cocok:

| Hasil | Yang harus dilakukan |
| ----- | ----- |
| Header `x-should-retry: false` | Jangan ulangi panggilan. |
| Timeout atau respons 5xx | Ulangi panggilan dengan backoff. |
| 429 | Tunggu setidaknya `retry-after` detik, lalu ulangi panggilan. Lakukan backoff jika 429 terulang. |

#### Sesi yang memblokir penghapusan

Menghapus proyek mengembalikan 409 Conflict dan tidak menghapus apa pun ketika proyek memiliki sesi yang memblokir penghapusan. Salah satu contohnya adalah sesi dari thread yang terhubung ke komputer pemilik. Proyek dengan lebih dari 5.000 sesi juga dapat ditolak dengan cara ini. Lihat [Proyek memiliki sesi yang tidak dapat dihapus oleh API ini](https://platform.claude.com/docs/id/manage-claude/compliance-errors#project-has-sessions-this-api-cannot-delete).

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Referensi API" href="https://platform.claude.com/docs/id/api/compliance/apps">
    Skema permintaan dan respons lengkap untuk setiap endpoint chat, file, proyek, dan artifact.
  </Card>

  <Card title="Mengambil transkrip sesi" href="https://platform.claude.com/docs/id/manage-claude/compliance-sessions">
    Cantumkan sesi yang dijalankan pengguna Anda di aplikasi dan agen Claude, seperti Cowork dan Claude Code, dan ambil transkripnya.
  </Card>

  <Card title="Mencantumkan organisasi, pengguna, peran, grup, dan pengaturan" href="https://platform.claude.com/docs/id/manage-claude/compliance-org-data">
    Enumerasikan orang dan tim yang terkait dengan chat dan proyek di halaman ini.
  </Card>
</CardGroup>
