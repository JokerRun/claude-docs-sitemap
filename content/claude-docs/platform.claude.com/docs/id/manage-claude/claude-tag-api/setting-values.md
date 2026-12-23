---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 04d935d0c71eaa163f4ea5443e22a5ed519af7ba3f684aa979ed9429566abfef
---

---
title: Nilai pengaturan dan pewarisan Claude Tag
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values
description: Nilai setiap pengaturan Claude Tag, namanya di claude.ai, aturan untuk perubahan, pewarisan, dan sumber.
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

## Pengaturan

[Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api) memiliki enam pengaturan. Masing-masing bersifat opsional dalam permintaan, dan respons selalu memuat keenamnya.

(See `update.settings` on `beta/organization/claude_tag/slack_channels/update` in [the API reference](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_channels/update#update.settings).)

Pemilik organisasi mengubah pengaturan yang sama di [pengaturan Claude Tag](https://claude.ai/admin-settings/claude-tag), pada **Pengaturan organisasi > Claude Tag** di claude.ai. Halaman sebuah channel di sana menggunakan nama-nama berikut:

| Pengaturan | Nama di claude.ai | Mengontrol |
| ----- | ----- | ----- |
| `enabled` (csharp, go: `Enabled`) | **Enable Claude Tag in this channel** | Apakah Claude aktif |
| `instructions` (csharp, go: `Instructions`) | **Channel instructions** | Panduan tetap yang dibaca Claude di setiap sesi |
| `model` (csharp, go: `Model`) | **Model** | Model default untuk sesi baru dan sesi yang sedang berjalan |
| `environment_id` (java: `environmentId`; php: `environmentID`; csharp, go: `EnvironmentID`) | **Environment** | Tempat sesi dijalankan |
| `guest_policy` (java, php: `guestPolicy`; csharp, go: `GuestPolicy`) | **How should Claude work in channels with guests** | Apa yang dilakukan Claude saat ada tamu Slack di channel |
| `reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`) | **How Claude participates** | Bagaimana Claude berpartisipasi di channel |

[Instruksi Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#instructions) (**Instructions** di claude.ai) terpisah dari pengaturan-pengaturan ini.

### Nilai yang diterima

| Pengaturan | Menerima |
| ----- | ----- |
| `enabled` (csharp, go: `Enabled`) | Sebuah boolean |
| `instructions` (csharp, go: `Instructions`) | Teks maksimal 8.192 karakter, setelah spasi kosong di awal dan akhir dipangkas |
| `model` (csharp, go: `Model`) | Sebuah [ID model](https://platform.claude.com/docs/id/models/overview) atau lini model (seperti `opus`) yang dapat digunakan organisasi Anda dengan Claude Tag, maksimal 128 karakter |
| `environment_id` (java: `environmentId`; php: `environmentID`; csharp, go: `EnvironmentID`) | ID dari environment aktif (`env_`) atau self-hosted runner pool (`ccpool_`) |
| `guest_policy` (java, php: `guestPolicy`; csharp, go: `GuestPolicy`) | Objek [kebijakan tamu](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#guest-policy) |
| `reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`) | Objek [mode balasan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#reply-mode) |

Environment atau pool yang tidak dimiliki organisasi Anda mengembalikan `404`, dan environment yang diarsipkan mengembalikan `400`. Aturan terpisah berlaku untuk [pool terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#restricted-pools).

API memeriksa model dan environment hanya ketika Anda menuliskannya. Jika salah satunya berubah kemudian, respons tetap mengembalikan nilai yang tersimpan.

### Aturan untuk perubahan

[Perbarui Channel Slack](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_channels/update) dan [Perbarui Workspace Slack](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_workspaces/update) memerlukan objek `settings` (csharp, go: `Settings`), dan [Siapkan Channel Slack](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_channels/create) menerimanya. Aturan berikut berlaku untuknya:

* **Tidak disertakan:** Pengaturan tidak berubah.
* **Dikirim sebagai `null`:** API mengosongkan pengaturan tersebut, sehingga channel atau workspace mewarisinya kembali. [Mode balasan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#reply-mode) dan [pool terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#restricted-pools) memiliki aturannya sendiri.
* **Instruksi yang kosong atau hanya terdiri dari spasi:** API mengosongkannya.
* **Ada nilai yang ditolak:** API tidak menyimpan pengaturan apa pun dalam permintaan tersebut. Channel yang disiapkan oleh permintaan tetap tersiapkan.
* **Ada perubahan lain yang dibuat saat permintaan Anda berjalan:** API dapat mengembalikan [error konflik `409`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#409), yang biasanya berarti API tidak menyimpan pengaturan apa pun.

Untuk perbaikan, lihat [Error pengaturan dan channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#settings-errors) di pemecahan masalah Claude Tag API.

## Bagaimana setiap pengaturan diwariskan

Pengaturan ada di tiga tingkat berikut, dari yang terdekat hingga yang terluas:

* Channel
* Workspace-nya
* Default Slack organisasi Anda, yang diubah oleh pemilik organisasi di claude.ai (sebagian besar di [halaman **Slack**](https://claude.ai/admin-settings/claude-tag/channels/slack)), bukan melalui API

[Channel kode](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#code-channels) atau [channel yang dibagikan di seluruh Enterprise Grid](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#grid-inheritance) dapat memiliki satu tingkat tambahan. Dokumentasi Claude Tag menyebut sebuah tingkat sebagai [cakupan Claude Tag](https://claude.com/docs/claude-tag/admins/customize).

Setiap pengaturan diwariskan secara terpisah. Misalnya, sebuah channel dapat mengaktifkan Claude di workspace yang menonaktifkannya dan tetap mewarisi model workspace tersebut.

| Pengaturan | Nilai yang berlaku | Jika tidak ada tingkat yang mengaturnya |
| ----- | ----- | ----- |
| `enabled` | Milik tingkat terdekat | `true` |
| `instructions` | Teks dari setiap tingkat, digabungkan mulai dari yang terluas dengan baris kosong di antaranya | `null` |
| `model` | Milik tingkat terdekat | `null` (model default produk) |
| `environment_id` | Milik tingkat terdekat | `null` |
| `guest_policy` | Milik tingkat terdekat | `{"type": "restrict"}` |
| `reply_mode` | Hanya milik channel itu sendiri | `null` (lihat [Ketika channel tidak menyimpan mode balasan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#no-reply-mode)) |

### Channel kode

Channel kode adalah channel yang dimulai dari channel lain, yaitu induknya. Selama induknya adalah channel publik di workspace yang sama, induk tersebut menjadi tingkat di antara channel kode dan workspace. Induk hanya menyumbangkan instruksi dan environment.

### Channel yang dibagikan di seluruh Enterprise Grid

Channel Slack yang sama dapat disiapkan di bawah workspace lain dari [Enterprise Grid](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#enterprise-grid)-nya. Jika baik channel maupun workspace-nya sendiri tidak mengatur `enabled` (csharp, go: `Enabled`), nilai `true` yang disimpan untuk channel tersebut di bawah workspace lain itu akan menimpa default Slack Anda. Tidak ada pengaturan lain yang diwariskan dengan cara ini.

Pembacaan dengan nilai warisan mengembalikan `true` tersebut. Namun di [channel yang dibagikan di seluruh workspace](https://claude.com/docs/claude-tag/admins/restrict-access#channels-shared-across-workspaces-in-your-enterprise-grid), Claude mungkin hanya mengikuti default Slack Anda, yang tidak ditampilkan oleh respons mana pun.

## Nilai tersimpan dan nilai warisan

Setiap permintaan `GET` yang mengembalikan channel atau workspace menerima parameter query `include_inherited` (java, php: `includeInherited`; csharp, go: `IncludeInherited`). Nilainya menentukan apa yang dimuat respons JSON di `settings`:

| Nilai | Respons memuat |
| ----- | ----- |
| `false` (default) | Apa yang disimpan channel atau workspace, dengan `null` untuk setiap pengaturan yang tidak disimpannya |
| `true` | [Nilai yang berlaku setelah pewarisan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/audit#read-what-applies), sehingga `enabled` dan `guest_policy` tidak pernah `null` |

Respons untuk penyiapan atau pembaruan selalu memuat nilai tersimpan. Parameter ini dapat menyebabkan error berikut:

* **`400`:** Nilainya bukan boolean, atau Anda mengirimkannya dengan penyiapan atau pembaruan.
* **`503`:** Nilainya `true` dan API tidak dapat membaca suatu tingkat. Kirim ulang permintaan.

## Sumber

Objek channel atau workspace selalu memuat `sources` (csharp, go: `Sources`), yang menyebutkan tingkat asal nilai setiap pengaturan. [Audit pengaturan Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/audit#read-what-applies) menampilkan respons lengkap.

Untuk setiap pengaturan kecuali instruksi, sumbernya bergantung pada pembacaan:

| Pembacaan | Sumber pengaturan yang diatur | Sumber pengaturan yang tidak diatur |
| ----- | ----- | ----- |
| Nilai tersimpan | Channel atau workspace itu sendiri | `null` |
| Yang berlaku | Tingkat yang mengaturnya | `{"type": "default"}` |

### Jenis sumber

Sumber adalah objek seperti `{"type": "slack_workspace", "slack_workspace_id": "slws_011CZkZnWa7xPc3uJfZe5LgT"}`. Jika suatu jenis memiliki field ID, field tersebut tidak pernah `null`.

| `type` | Nilai berasal dari | Field ID |
| ----- | ----- | ----- |
| `slack_channel` | Channel | `slack_channel_id` |
| `slack_workspace` | Workspace atau [pengaturan yang disimpan di Grid-nya](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#grid-settings) | `slack_workspace_id` |
| `slack_parent_channel` | Induk dari [channel kode](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#code-channels) | `slack_channel_id` |
| `slack_grid_channel` | Channel yang sama [di bawah workspace Grid lain](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#grid-inheritance) | `slack`, dengan `workspace_id` dan `channel_id` milik Slack sendiri |
| `slack_default` | Default Slack Anda | Tidak ada |
| `default` | Default bawaan | Tidak ada |

### Sumber instruksi

Sumber untuk instruksi adalah daftar setiap tingkat yang menyumbangkan teks, mulai dari yang terluas. Daftar ini kosong jika tidak ada. Dalam pembacaan nilai tersimpan, daftar ini hanya dapat menyebutkan channel atau workspace itu sendiri.

Daftar ini menunjukkan teks siapa yang muncul lebih dulu, bukan di mana teks suatu tingkat berakhir. Untuk mendapatkan teks milik satu tingkat saja, baca nilai tersimpannya. Untuk default Slack, lihat di claude.ai.

## Kebijakan tamu

Kebijakan tamu berlaku untuk semua orang di channel selama ada tamu Slack di dalamnya.

| Nilai | Nama di claude.ai | Apa yang dilakukan Claude |
| ----- | ----- | ----- |
| `{"type": "allow"}` | **Full access** | Menjawab |
| `{"type": "restrict"}` | **Restrict** | Tidak menjawab |
| `{"type": "channel_only"}` | **Channel only** | Menjawab hanya dengan Bundle yang terlampir pada channel itu sendiri |

Aturan berikut berlaku:

* **Perubahan pada channel:** Dapat mengakhiri sesi channel yang sedang berjalan, bahkan ketika Siapkan Channel Slack yang membuat perubahan. Sesi berakhir di latar belakang, dan respons tidak menunggunya.
* **Perubahan pada workspace:** Tidak langsung mengakhiri sesi apa pun. Di channel yang mewarisi kebijakan tersebut, sesi dapat berakhir ketika menerima pesan berikutnya.
* **Ketersediaan:** Jika `channel_only` tidak tersedia untuk organisasi Anda, permintaan yang mengaturnya mengembalikan `400`.
* **Channel bersama:** Di channel yang dibagikan melalui Slack Connect atau di seluruh Enterprise Grid, [pembatasan tamu](https://claude.com/docs/claude-tag/admins/restrict-access#restrict-guest-channels) dari kebijakan dapat berlaku meskipun tidak ada tamu.

## Mode balasan

Mode balasan adalah objek seperti `{"type": "mention_only"}`. [Mengontrol kapan Claude Tag merespons](https://claude.com/docs/claude-tag/users/when-claude-responds) berisi detail setiap mode.

| `type` | Nama di claude.ai | Apa yang dilakukan Claude |
| ----- | ----- | ----- |
| `automatic` | **Respond automatically** | Membaca channel dan membalas ketika dapat membantu, tetapi dapat berhenti membaca channel yang sepi atau sibuk dengan sendirinya |
| `mention_only` | **Only when @-mentioned** | Membalas ketika seseorang @-mention Claude |
| `always_awake` | **Always awake** | Bertindak seperti pada `automatic` tetapi tidak berhenti membaca channel dengan sendirinya |
| `thread` | **Start a thread session for every top-level message** | Memulai sesi dalam thread di bawah setiap pesan tingkat atas baru dari anggota workspace |

Dua mode memiliki pengecualian:

* **`mention_only`:** Claude dapat membalas tanpa mention di thread yang sudah diikutinya. Di [channel kode](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#code-channels), Claude juga membalas pesan seseorang tanpa mention.
* **`thread`:** Beberapa pesan tidak memulai sesi.

### Ketersediaan mode balasan

Mode `always_awake` mungkin tidak tersedia di suatu channel.

Mode `thread` mungkin tidak tersedia untuk organisasi Anda, dan tidak pernah tersedia di channel-channel berikut:

* Channel tempat Claude belum pernah digunakan, bahkan channel yang disiapkan oleh permintaan Anda
* Channel kode
* Channel yang dibagikan dengan organisasi lain atau di seluruh workspace

Beberapa channel tidak dapat menyimpan mode balasan apa pun, yang dapat mencakup [channel yang disimpan di bawah ID Grid](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#grid-channels). Channel-channel tersebut mempertahankan mode yang dipilih orang di Slack.

### Perbedaan mode balasan dari pengaturan lain

Mode balasan berbeda dalam tiga hal:

* **Hanya channel yang menyimpannya:** Nilainya selalu `null` dalam JSON workspace.
* **Anda tidak dapat mengosongkannya:** Untuk memulihkan perilaku default Claude, simpan `automatic`.
* **Orang juga mengubahnya:** Mode yang dipilih seseorang di Slack atau claude.ai menggantikan mode yang tersimpan, bahkan dalam [mode hanya-baca Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode).

### Ketika channel tidak menyimpan mode balasan

Channel yang tidak menyimpan mode balasan memiliki `null` dalam JSON-nya, dengan sumber `default` dalam pembacaan nilai yang berlaku. Perilaku Claude kemudian bergantung pada apa yang dilakukan orang:

* **Seseorang memilih mode di Slack yang tidak tersimpan, misalnya sebelum channel disiapkan:** Mode tersebut tetap berlaku, dan pembacaan berikutnya dapat mengembalikannya sebagai pengganti `null`.
* **Seseorang melampirkan channel ke [penyiapan on-call](https://claude.com/docs/claude-tag/admins/setup-oncall) sebelum penggunaan pertama Claude:** Channel dapat dimulai dengan `always_awake`, dan orang tersebut dapat memilih mode lain.
* **Tidak keduanya:** Claude menggunakan `automatic`.

### Apa yang dikembalikan permintaan mode balasan

| Anda mengirim | Ke | Hasil |
| ----- | ----- | ----- |
| `null` | Workspace atau channel yang tidak menyimpan mode balasan | Tidak ada perubahan |
| `null` | Channel yang menyimpan mode balasan | `400` |
| Nilai selain `null` | Workspace atau channel yang tidak dapat menyimpan mode balasan | `400` |
| String, atau objek tanpa `type` atau dengan `type` yang tidak dikenal | Channel atau workspace | `400` |
| `always_awake` atau `thread` | Channel tempat mode tersebut tidak tersedia | `400`, kecuali channel sudah menyimpan mode tersebut |

Jika permintaan yang ditolak juga menyiapkan channel, `error_code`-nya adalah [`slack_channel_set_up_settings_refused`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#slack-channel-set-up-settings-refused). Jika tidak, respons `400` tidak memiliki `error_code`.

## Runner pool terbatas

Pool terbatas adalah self-hosted runner pool yang hanya boleh digunakan oleh sebagian anggota. Pemilik organisasi memindahkan channel atau workspace ke atau dari pool tersebut di claude.ai.

| Permintaan | Hasil |
| ----- | ----- |
| Membaca tingkat yang berada di pool terbatas | ID `ccpool_` milik pool, seperti pool lainnya |
| Mengirim ulang ID tersebut ke tingkat yang menyimpannya | Tidak ada perubahan pada environment |
| Menempatkan tingkat pada pool yang boleh digunakan setiap anggota | Diizinkan |
| Menempatkan tingkat pada pool terbatas | `400` dengan `runner_pool_restricted` |
| Mengubah atau mengosongkan environment dari tingkat yang berada di pool terbatas | `400` dengan `runner_pool_restricted` |

Jika permintaan yang ditolak juga menyiapkan channel, `error_code`-nya adalah `slack_channel_set_up_settings_refused`.
