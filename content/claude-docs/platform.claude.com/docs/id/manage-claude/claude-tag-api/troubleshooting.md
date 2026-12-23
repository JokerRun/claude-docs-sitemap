---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 00d532977f845eb8001051d4bf7495e160e27ff7aac9ddb1ec1f54516c083849
---

---
title: Pemecahan masalah Claude Tag API
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting
description: Perbaiki permintaan Claude Tag API yang gagal berdasarkan status HTTP atau kode errornya.
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

Jika Anda memanggil [Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api) dengan SDK atau CLI `ant`, instal terlebih dahulu versi terbaru dari [SDK klien](https://platform.claude.com/docs/id/cli-sdks-libraries/overview#client-sdks) atau [Instalasi CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#installation).

Error mengikuti bentuk standar dalam [Error Claude API](https://platform.claude.com/docs/id/api/errors). Jika satu status memiliki beberapa penyebab, respons dapat berisi `error.details.error_code`. Cari kode tersebut di [daftar kode error](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#errors) pada halaman ini. Jika tidak ada kode, gunakan statusnya sebagai acuan.

## Permintaan mengembalikan `404` tanpa kode error

Jika permintaan menyiapkan channel, periksa terlebih dahulu [syarat penyiapan channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#setup-404).

[Tampilkan daftar workspace Anda](https://platform.claude.com/docs/id/manage-claude/claude-tag-api#basic-usage) dengan kunci dan header yang sama serta tanpa filter. Permintaan tersebut tidak menyebutkan resource apa pun, sehingga statusnya menunjukkan penyebabnya:

* **`200`:** Perbaiki ID dalam permintaan yang gagal. Sebuah ID di path, body, atau query-nya merujuk pada sesuatu yang tidak ditemukan atau bukan milik organisasi Anda. ID untuk [workspace Enterprise Grid yang belum disiapkan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#grid-workspaces-not-set-up) juga mengembalikan `404`.

* **`404`:** Setiap endpoint mengembalikan `404` karena salah satu alasan berikut:

  * Beta tidak disertakan. Kirim `anthropic-beta: experimental-claude-tag-2026-10-21`.
  * API tidak diaktifkan untuk organisasi Anda. Pastikan organisasi Anda adalah [organisasi Claude Enterprise](https://platform.claude.com/docs/id/manage-claude/claude-tag-api#availability).

* **Status lainnya:** Perbaiki error tersebut terlebih dahulu.

### ID channel atau workspace yang tersimpan mengembalikan `404`

Cari ID saat ini: temukan workspace di daftar workspace Anda, atau [temukan channel berdasarkan ID milik Slack sendiri](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/settings#change-a-channel). Channel atau workspace tersebut telah dihapus atau mendapatkan ID lain, seperti yang dijelaskan dalam [Ketika sebuah ID berubah](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#id-changes).

Jika menampilkan daftar workspace Anda juga gagal, ID tersebut mungkin masih valid. Simpan ID tersebut dan perbaiki error itu terlebih dahulu.

### ID kredensial mengembalikan `404`

[Tampilkan daftar kredensial Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credentials#read) dan cari kredensial dengan nama dan host yang sama. Kredensial mendapatkan ID lain ketika seseorang mengganti secret-nya di claude.ai, sehingga `404` tidak berarti kredensial tersebut telah dihapus.

### Menyiapkan channel mengembalikan `404`

Periksa syarat-syarat berikut di Slack. Permintaan penyiapan ([Siapkan Channel Slack](https://platform.claude.com/docs/id/api/beta/organization/claude_tag/slack_channels/create)) mengonfirmasinya terlebih dahulu:

* Channel berada di workspace tersebut.
* Channel tidak diarsipkan.
* Channel terlihat oleh aplikasi Slack milik Claude.
* Workspace telah menginstal aplikasi tersebut. Jika organisasi Anda memiliki workspace melalui [Enterprise Grid](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#enterprise-grid), aplikasi harus diinstal di Grid.

## Permintaan mengembalikan `401`

Kirim [kunci Admin API Enterprise](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization) di header `x-api-key`. Header tersebut tidak ada, atau API tidak mengenali kuncinya.

## Permintaan mengembalikan `403`

Cari kode respons di [Error akses](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#access-errors). Penyebabnya adalah jenis kunci, scope-nya, atau perubahan yang tidak dapat dilakukan oleh organisasi Anda.

Jika respons tidak memiliki kode, periksa penyebab-penyebab berikut:

* **Permintaan berasal dari sandbox Claude dengan akses jaringan terbatas:** Kirim dari luar sandbox.
* **Organisasi Anda menggunakan [kunci enkripsi yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/cmek) (CMEK):** Setiap permintaan untuk repositori, plugin, kredensial, atau entri domain dari [Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles) dapat mengembalikan `403`, bahkan permintaan baca. Tanyakan kepada tim akun Anthropic Anda [pembatasan perubahan Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations) mana yang berlaku.

## Permintaan mengembalikan `400` tanpa kode error

Perbaiki hal yang disebutkan dalam pesan. Input tidak valid, atau operasi tidak berlaku untuk channel, workspace, Bundle, atau organisasi ini.

Misalnya, hal-hal berikut tidak valid dalam permintaan Bundle:

* Entri repositori yang tidak menggunakan satu pun [bentuk entri repositori](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#entry-forms)
* Field yang tidak dikenal dalam permintaan plugin
* Entri plugin yang ditambahkan yang bukan ID plugin

## Perubahan mengembalikan `409`

Jika respons memiliki kode error, cari di [daftar kode error](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#errors).

Jika tidak, baca resource tersebut lagi, dan kirim ulang perubahan jika Anda masih memerlukannya. Sesuatu yang lain mengubah atau menghapus resource tersebut saat permintaan Anda berjalan.

Perubahan yang selesai di antara pembacaan dan penulisan Anda tidak menyebabkan `409`, seperti yang dijelaskan dalam [Perubahan berulang dan tumpang tindih](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#repeats).

Setelah `409`, API tidak melakukan satu pun perubahan yang Anda minta, dengan dua pengecualian:

* Permintaan penyiapan mungkin telah menyiapkan channel, dalam hal ini permintaan tersebut mengembalikan [`slack_channel_set_up_settings_conflict`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#slack-channel-set-up-settings-conflict).
* Pada channel yang dibagikan di seluruh workspace dari Enterprise Grid, perubahan pada [mode balasan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#reply-mode-rules) mungkin telah berlaku. Baca channel tersebut untuk memeriksanya.

## Permintaan mengembalikan `429`

Tunggu selama jumlah detik di header `retry-after`, lalu kirim ulang permintaan. Organisasi Anda melebihi salah satu [batas laju Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#rate-limits), atau Slack membatasi pencarian channel dari permintaan penyiapan.

## Permintaan mengembalikan `500`

Ikuti [Permintaan mengembalikan `503`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#503). `500` adalah error internal.

## Permintaan mengembalikan `503`

Kirim ulang permintaan yang tidak diubah dengan exponential backoff kecuali permintaan tersebut [membuat Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#repeats) atau ditujukan untuk [repositori atau plugin Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#503-bundle-lists). `503` biasanya bersifat sementara.

Respons tidak menyatakan apakah perubahan telah disimpan:

* **Pada permintaan penyiapan:** Respons tidak memiliki kode error, dan channel mungkin sudah disiapkan.
* **Pada permintaan yang menambahkan kredensial atau entri domain:** Jika permintaan pertama telah disimpan, pengiriman ulang mengembalikan [`credential_already_exists`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#credential-already-exists) atau [`domain_already_exists`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#domain-already-exists).
* **Pada permintaan `DELETE`:** Jika pengiriman ulang mengembalikan `404`, resource sudah tidak ada. Untuk kredensial, [pastikan ID-nya tidak berubah](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#credential-id-404) terlebih dahulu.

Batasi percobaan ulang Anda. Jika semuanya gagal, lihat [`503` tidak kunjung hilang](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#503-persists).

### `503` pada repositori atau plugin

Baca daftar lagi untuk melihat apa yang telah disimpan. Jika Anda masih memerlukan perubahan tersebut, coba lagi dengan exponential backoff. Batasi percobaan ulang Anda, karena beberapa penyebab bersifat menetap.

Jika permintaan yang gagal menambahkan banyak plugin, pecah menjadi beberapa permintaan. Setiap permintaan menggantikan daftar, jadi kirim daftar saat ini ditambah beberapa plugin lagi.

Penyebabnya bergantung pada daftar:

| Daftar | Penyebab | Apa yang mungkin telah disimpan API |
| ----- | ----- | ----- |
| Repositori | GitHub gagal atau menolak permintaan Claude, atau Anthropic tidak dapat menyelesaikan pemeriksaan. | Sebagian atau seluruh perubahan |
| Plugin | Anthropic tidak dapat membaca daftar atau menyelesaikan pemeriksaan. | Perubahan tersebut |

### `503` tidak kunjung hilang

Hentikan percobaan ulang dan periksa penyebab-penyebab berikut:

* **Permintaan menambahkan atau memperbarui sesuatu di Bundle:** Tanyakan kepada tim akun Anthropic Anda apakah organisasi Anda menyimpan data di luar AS. Organisasi seperti itu mendapatkan `503` setiap kali menambahkan repositori atau plugin. Hal yang sama berlaku untuk menambahkan atau memperbarui kredensial atau entri domain.
* **Permintaan ditujukan untuk repositori:** Pastikan tidak ada organisasi GitHub dalam Bundle yang memblokir GitHub App milik Claude, misalnya dengan allowlist IP.

Jika keduanya tidak berlaku, hubungi dukungan.

## Error

Tangani kode yang tidak tercantum berdasarkan status HTTP-nya.

Dalam pesan, kurung kurawal menandai bagian yang bervariasi, dan “place” berarti channel atau workspace.

### Error akses

Error akses memiliki status `403`.

#### `organization_level_scoped_api_key_required`

```text wrap
this API takes a scoped API key that is bound at the organization level
```

Yang Anda kirim bukan kunci Admin API Enterprise milik organisasi secara keseluruhan. Mintalah satu kepada pemilik utama Anda.

#### `api_key_scope_missing`

```text wrap
the API key lacks the scope this request needs: `read:claude_tag` for a read, `write:claude_tag` for a change
```

Kunci tidak memiliki scope yang diperlukan oleh endpoint. Gunakan kunci dengan [scope Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits#scopes) yang tepat.

#### `claude_tag_writes_not_enabled`

```text wrap
changes through the Claude Tag API are not enabled for this organization
```

Organisasi Anda hanya dapat membaca melalui API ini. Tanyakan kepada tim akun Anthropic Anda apa yang dapat diubah oleh organisasi Anda.

#### `claude_tag_credentials_not_enabled`

```text wrap
Bundle Credentials are not enabled for this organization; an organization owner can delete the credential in claude.ai
```

Anda mencoba menghapus kredensial, tetapi organisasi Anda tidak dapat menggunakan endpoint kredensial. Minta pemilik organisasi untuk menghapusnya di claude.ai.

#### `compliance_configuration_restricted`

```text wrap
this organization's compliance configuration does not let Claude Tag store anything new
```

Kode ini memiliki dua penyebab:

* **Konfigurasi kepatuhan terbatas, seperti zero data retention:** API menolak setiap permintaan `POST`, bahkan yang hanya mengosongkan sebuah nilai.
* **Kunci enkripsi yang dikelola pelanggan:** API dapat menolak beberapa permintaan, seperti yang tercantum untuk [organisasi dengan perubahan terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations).

Dalam kedua kasus, tanyakan kepada tim akun Anthropic Anda apa yang dapat diubah oleh organisasi Anda.

Di bawah konfigurasi kepatuhan terbatas, API tetap menerima permintaan `DELETE`. Tidak seperti organisasi lain, organisasi Anda dapat [menghapus channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/remove-a-channel#remove) saat Claude aktif di dalamnya.

#### `remote_sessions_not_enabled`

```text wrap
adding {repositories, Plugins, credentials, or domains} through the Claude Tag API is not enabled for this organization
```

Organisasi Anda tidak diaktifkan untuk menjalankan sesi Claude di cloud, sehingga tidak dapat menambahkan repositori atau plugin. Organisasi Anda juga tidak dapat menambahkan atau memperbarui kredensial atau entri domain. Tanyakan kepada tim akun Anthropic Anda apa yang dapat diubah oleh organisasi Anda.

### Error pengaturan dan channel

Error pengaturan dan channel memiliki status `400`, kecuali `environment_not_found`, yang memiliki status `404`.

#### `environment_not_found`

```text wrap
settings.environment_id: names no environment the organization can use
```

Pengaturan environment tidak merujuk pada [environment atau runner pool](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#accepted-values) mana pun yang dapat digunakan organisasi Anda di sini. Perbaiki pengaturan tersebut, bukan ID di path.

#### `environment_archived`

```text wrap
settings.environment_id: the environment is archived
```

Pengaturan environment merujuk pada environment yang diarsipkan. Sebutkan environment yang aktif.

#### `runner_pool_restricted`

Pesannya adalah salah satu dari berikut:

```text wrap
settings.environment_id: names a restricted runner pool, which an organization owner chooses in claude.ai
```

```text wrap
settings.environment_id: this place runs on a restricted runner pool, which an organization owner changes in claude.ai
```

Permintaan tersebut akan menempatkan channel atau workspace pada [runner pool terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#restricted-pools) atau mengeluarkannya dari runner pool tersebut. Minta pemilik organisasi untuk melakukan perubahan di claude.ai.

#### `slack_channel_enabled`

```text wrap
id: Claude is on in this channel; set `enabled` to false on the channel and then remove it
```

Anda mencoba menghapus channel yang pengaturannya sendiri atau yang diwarisi mengaktifkan Claude. Nonaktifkan Claude di channel tersebut, lalu hapus channel.

### Error penyiapan channel

Permintaan penyiapan menyiapkan channel lalu menerapkan pengaturannya. Error penyiapan channel berarti hanya langkah pertama yang berhasil. Respons berisi ID channel baru di `error.details.slack_channel_id`:

```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "settings.model: must be a model the organization is offered",
    "details": {
      "error_code": "slack_channel_set_up_settings_refused",
      "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX"
    }
  },
  "request_id": "req_018EeWyXxfu5pfWkrYcMdjWG"
}
```

Pada channel yang sudah disiapkan, permintaan penyiapan bekerja seperti pembaruan dan mengembalikan error pembaruan. Setelah penolakan, channel mempertahankan apa yang telah disimpannya, kecuali [pengecualian mode balasan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#409) setelah `409`.

#### `slack_channel_set_up_settings_refused`

```text wrap
settings.{setting}: {reason}
```

API menolak sebuah pengaturan dengan status `400`, dan channel tetap disiapkan tanpa ada yang disimpan. Perbaiki pengaturan tersebut, lalu [ubah pengaturan channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/settings#change-a-channel) atau kirim permintaan penyiapan lagi.

#### `slack_channel_set_up_environment_not_found`

```text wrap
settings.environment_id: names no environment the organization can use
```

API tidak menemukan environment dan mengembalikan status `404`. Channel tetap disiapkan tanpa ada yang disimpan. Perbaiki pengaturan environment, lalu ubah pengaturan channel atau kirim permintaan penyiapan lagi.

#### `slack_channel_set_up_settings_conflict`

Pesannya adalah salah satu dari berikut:

```text wrap
the settings changed while this request ran; read them again and retry
```

```text wrap
the place was removed while this request ran; read it again and retry
```

```text wrap
the channel changed while this request ran
```

Perubahan lain tumpang tindih dengan permintaan Anda, yang mengembalikan status `409` dan tidak menyimpan pengaturan apa pun, kecuali [pengecualian mode balasan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#409). Perubahan tersebut mungkin telah menghapus atau mengganti channel, jadi jangan mengandalkan ID yang dikembalikan. Kirim permintaan penyiapan lagi jika Anda masih memerlukannya.

### Error Bundle

Error Bundle memiliki status `400`. Error ini berasal dari permintaan untuk mengubah instruksi, repositori, plugin, kredensial, atau entri domain dari sebuah Bundle. [Organisasi dengan perubahan terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations) menunjukkan organisasi mana yang mendapatkan setiap kode CMEK.

#### `bundle_on_call`

```text wrap
bundle_id: the on-call bundle is edited in claude.ai
```

Bundle tersebut termasuk dalam [penyiapan on-call](https://claude.com/docs/claude-tag/admins/setup-oncall) organisasi Anda, sehingga API menolak bahkan permintaan yang tidak akan mengubah apa pun. Ubah Bundle di claude.ai.

#### `bundle_attachment_not_supported`

Pesannya adalah salah satu dari berikut:

```text wrap
bundle_id: the bundle has an attachment this API doesn't support editing, such as the organization, an environment, a member's account, a project, a member's one-to-one chat with Claude or an Enterprise Grid as a whole; it is edited in claude.ai
```

```text wrap
bundle_id: the bundle has an attachment this API doesn't support editing; its {plugins or credentials} are edited in claude.ai
```

Bundle memiliki [lampiran yang tidak didukung](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#unsupported-attachments), sehingga API menolak bahkan permintaan yang tidak akan mengubah apa pun. Anda tetap dapat menghapus kredensialnya dengan API. Lakukan perubahan lainnya di claude.ai.

#### `cmek_operation_unsupported`

Pesannya adalah salah satu dari berikut:

```text wrap
{field}: entries cannot be added through this API for an organization that uses customer-managed encryption keys
```

```text wrap
this API stores no {credential or domain} for an organization that uses customer-managed encryption keys
```

Organisasi Anda menggunakan CMEK, sehingga tidak dapat menambahkan repositori atau plugin. Organisasi Anda juga tidak dapat menambahkan atau memperbarui kredensial atau entri domain. Tanyakan kepada tim akun Anthropic Anda apa yang dapat diubah oleh organisasi Anda.

#### `cmek_not_ruled_out`

Pesannya adalah salah satu dari berikut:

```text wrap
{field}: entries cannot be added through this API for an organization that may use customer-managed encryption keys
```

```text wrap
this API stores no {credential or domain} for an organization that may use customer-managed encryption keys
```

Organisasi Anda menggunakan CMEK, telah disetujui untuk menggunakannya, atau memiliki penyiapan yang membuat Anthropic tidak dapat memastikan bahwa CMEK tidak digunakan. API menolak perubahan yang sama seperti untuk [`cmek_operation_unsupported`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#cmek-operation-unsupported). Tanyakan kepada tim akun Anthropic Anda apa yang dapat diubah oleh organisasi Anda.

### Error repositori

Error repositori memiliki status `400`. Error ini berasal dari permintaan dengan [entri repositori yang ditambahkan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#what-you-can-send). Sebuah entri dianggap ditambahkan jika tidak ada dalam daftar yang sama pada pembacaan saat ini.

#### `repository_not_available`

```text wrap
an entry names nothing that Claude's GitHub App reaches in a GitHub organization connected in claude.ai; `details.repositories` lists each one
```

Sebuah entri yang ditambahkan tidak merujuk pada apa pun yang dapat dijangkau GitHub App di [organisasi GitHub yang terhubung](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#connected-organizations). Periksa setiap entri di `error.details.repositories` terhadap koneksi di claude.ai dan instalasi App.

#### `repository_read_only`

```text wrap
repositories: an entry would raise read-only access that the bundle grants; send `read_only_repositories` too; `details.repositories` lists each one
```

Anda hanya mengirim `repositories` (csharp, go: `Repositories`), yaitu daftar akses tulis. Sebuah entri yang ditambahkan mencakup repositori yang bersifat hanya-baca di Bundle. Lakukan salah satu dari berikut:

* [Kirim kedua daftar](https://platform.claude.com/docs/id/manage-claude/claude-tag-bundle-repositories#change-access) untuk memberikan akses tulis.
* Hapus entri di `error.details.repositories` untuk mempertahankan akses hanya-baca.

#### `repository_writable`

```text wrap
read_only_repositories: the bundle grants write access to what an entry names; send `repositories` too; `details.repositories` lists each one
```

Anda hanya mengirim `read_only_repositories` (java, php: `readOnlyRepositories`; csharp, go: `ReadOnlyRepositories`). Sebuah entri yang ditambahkan merujuk pada repositori yang diberi akses tulis oleh Bundle. Lakukan salah satu dari berikut:

* [Kirim kedua daftar](https://platform.claude.com/docs/id/manage-claude/claude-tag-bundle-repositories#change-access) untuk menjadikannya hanya-baca.
* Hapus entri di `error.details.repositories` untuk mempertahankan akses tulis.

#### `repository_renamed`

```text wrap
an entry is a repository's former name; `details.current_names` gives the entry to send
```

Sebuah entri yang ditambahkan adalah nama lama dari [repositori yang diganti namanya](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#renamed-repositories). Ganti dengan namanya di `error.details.current_names`, lalu kirim daftar tersebut lagi.

#### `repository_limit_exceeded`

Pesannya adalah salah satu dari berikut:

```text wrap
a list to which the update adds an entry holds at most 1000 entries; `owner/*` in `repositories` grants a whole GitHub organization
```

```text wrap
the bundle would hold access in more GitHub accounts, or to more repositories in one, than a bundle can
```

Permintaan melebihi salah satu [batas repositori](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#repository-limits). Kirim daftar yang berada dalam batas tersebut.

### Error plugin

Error plugin memiliki status `400`. Error ini berasal dari permintaan yang menambahkan plugin ke Bundle.

#### `plugin_not_available`

```text wrap
plugin_ids: names a Plugin that is not available to the organization
```

Sebuah ID yang ditambahkan tidak merujuk pada plugin yang dapat Anda tambahkan. Periksa setiap ID di `error.details.plugin_ids` terhadap [Syarat untuk menambahkan plugin](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#plugins-you-can-add).

Jika Anda mendapatkan error ini tepat setelah mengunggah plugin, coba lagi setelah [pemindaian konten](https://platform.claude.com/docs/id/manage-claude/plugins-api#content-scanning)-nya selesai.

#### `plugin_limit_exceeded`

```text wrap
plugin_ids: must hold at most 200 distinct entries when it adds one
```

Permintaan menambahkan plugin dan berisi lebih dari 200 ID berbeda. Kirim 200 ID atau kurang.

### Error kredensial

Error kredensial berasal dari permintaan untuk mengubah [kredensial Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credentials). Error ini memiliki status `400`, dengan pengecualian berikut:

* **Status `409`:** `credential_already_exists` dan `credential_host_in_use`
* **Status `503`:** `create_outcome_unknown`

#### `credential_already_exists`

```text wrap
another credential of the bundle has the same allowed_hosts and path_prefixes
```

Bundle sudah memiliki kredensial dengan host dan prefiks path ini. ID-nya ada di `error.details.credential_id`.

Jika Anda mengirim ulang permintaan untuk menambahkan kredensial, ini biasanya kredensial yang ditambahkan oleh permintaan pertama Anda, sehingga Anda tidak perlu melakukan apa pun lagi. Jika tidak, baca kredensial tersebut sebelum Anda mengubahnya, karena kredensial itu mungkin berisi secret milik orang lain, yang tidak dapat Anda pulihkan.

Jika kredensial Anda seharusnya menggantikannya, bandingkan tipenya:

* **Kredensial Anda memiliki tipe yang sama:** [Perbarui kredensial yang ada](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credentials#update) dengan secret dan pengaturan Anda, serta `null` untuk setiap field opsional yang tidak digunakan. Jika Anda sedang memperbarui kredensial lain, Anda dapat menghapus kredensial lain itu.
* **Kredensial Anda memiliki tipe lain:** [Hapus kredensial yang ada](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credentials#delete), yang tidak dapat Anda batalkan, lalu kirim ulang permintaan Anda. Permintaan tersebut masih dapat gagal dengan error lain.

Setelah pembaruan ditolak, kredensial Anda mempertahankan host dan path lamanya.

#### `credential_host_in_use`

```text wrap
allowed_hosts: covers a host that a read-only credential of the bundle also covers
```

Sebuah [kredensial hanya-baca](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules#read-only) di Bundle mencakup salah satu host Anda. Hapus host tersebut dari permintaan Anda, atau hapus host itu dari kredensial tersebut di claude.ai. ID-nya ada di `error.details.credential_id`.

#### `credential_auth_required`

```text wrap
auth: must include the secret in an update that lets the credential match more requests or changes another field of auth
```

Anda mengirim [pembaruan kredensial](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules#updates) yang memerlukan secret. Kirim lagi dengan secret di `auth` (csharp, go: `Auth`).

#### `credential_read_only`

```text wrap
the credential is read-only; it is changed in claude.ai
```

Anda mencoba memperbarui atau menghapus [kredensial hanya-baca](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules#read-only). Lakukan perubahan di claude.ai.

#### `credential_host_not_allowed`

```text wrap
{allowed_hosts or auth.token_endpoint}: includes a host that no credential may reach
```

Permintaan mencakup host yang tidak dapat dijangkau oleh kredensial apa pun, seperti salah satu host milik Anthropic sendiri. Hapus host tersebut.

#### `credential_host_restricted`

```text wrap
{allowed_hosts or auth.token_endpoint}: a network rule of the organization blocks requests to a host, or holds them for approval
```

Jika permintaan ditujukan untuk entri domain, lihat [`credential_host_restricted` pada entri domain](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#domain-host-restricted).

Sebuah entri domain, yang disebut network rule dalam pesan, memblokir salah satu host kredensial atau token endpoint-nya. Entri tersebut dapat berada di Bundle mana pun, bahkan yang dilampirkan di tempat lain. Entri tersebut tetap dihitung meskipun hanya memblokir beberapa metode atau path.

Hapus host tersebut jika Anda tidak memerlukannya. Jika tidak, temukan dan ubah entri tersebut:

1. [Tampilkan daftar Bundle Anda](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles#list-bundles) dan [baca entri domain setiap Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domains#read).
2. Cari entri blokir yang cocok dengan host tersebut. Entri yang memerlukan persetujuan juga muncul sebagai entri blokir.
3. Jika aman untuk mencabut blokir di mana pun Bundle dari entri tersebut berlaku, perbarui entri tersebut. Cantumkan hanya host yang harus tetap diblokir, dengan mengganti wildcard apa pun yang mencakup host Anda. Jika tidak ada host yang harus tetap diblokir, hapus entri tersebut. Jika API menolak, lakukan perubahan di claude.ai.

Jika Anda tidak menemukan entri tersebut, cari di claude.ai, karena API tidak mencantumkan [Bundle yang dikelola Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-tag-managed). Jika entri tersebut juga tidak ada di sana, tanyakan kepada tim akun Anthropic Anda.

#### `credential_limit_exceeded`

```text wrap
the bundle holds as many credentials as it can
```

Bundle telah mencapai [batas kredensial](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules#limits)-nya. Hapus kredensial terlebih dahulu, atau gunakan Bundle lain.

#### `create_outcome_unknown`

```text wrap
the credential may or may not have been stored; send the request again, which adds no duplicate
```

API tidak dapat mengonfirmasi bahwa API telah menambahkan kredensial. Kirim ulang permintaan, seperti yang dijelaskan dalam [Permintaan mengembalikan `503`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#503).

### Error domain

Error domain berasal dari permintaan untuk mengubah [entri domain Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domains), yang disebut Bundle Domains dalam pesan. Error ini memiliki status `400`, kecuali `domain_already_exists`, yang memiliki status `409`.

#### `domain_already_exists`

```text wrap
another Bundle Domain of the bundle has the same match and action
```

Bundle sudah memiliki entri domain dengan `match` (csharp, go: `Match`; rust: `request_match`) dan `action` (csharp, go: `Action`) yang sama. Urutan daftar dalam `match` (csharp, go: `Match`; rust: `request_match`) tidak berpengaruh. ID entri tersebut ada di `error.details.domain_id`. Apa yang harus dilakukan bergantung pada permintaan Anda:

* **Anda menambahkan entri:** Gunakan entri yang ada, yang memiliki efek yang sama.
* **Anda memperbarui entri:** Entri tersebut tetap mengizinkan atau memblokir apa yang sebelumnya diizinkan atau diblokir. Jika entri yang ada menggantikannya, hapus entri yang Anda coba perbarui.

#### `domain_read_only`

```text wrap
the Bundle Domain is read-only
```

Anda mencoba memperbarui atau menghapus [entri hanya-baca](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#read-only). Edit atau hapus entri tersebut di claude.ai. Jika entri tersebut tidak tercantum di sana, tanyakan kepada tim akun Anthropic Anda.

#### `domain_limit_exceeded`

```text wrap
the bundle holds as many Bundle Domains as it can
```

Bundle telah mencapai [batas domain](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domain-rules#limits)-nya. Hapus entri terlebih dahulu, atau tambahkan host ke entri yang ada yang memiliki action, port, metode, dan path yang Anda inginkan.

#### `credential_host_restricted` pada entri domain

```text wrap
match.hosts: a network rule of the organization that this API cannot change blocks requests to a host
```

Anda mencoba [mengizinkan host](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domains#allow) yang diblokir oleh organisasi Anda dengan entri yang tidak dapat diubah oleh API. Contohnya adalah entri hanya-baca dan entri di salah satu [Bundle yang tidak dapat diubah oleh API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-ai-only).

Hapus host tersebut, atau ubah entri blokir di claude.ai. Jika entri tersebut tidak tercantum di sana, tanyakan kepada tim akun Anthropic Anda.

## Tips debugging

* **Periksa apa yang berlaku:** [Baca apa yang berlaku di channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/audit#read-what-applies) untuk melihat setiap pengaturan dan asalnya.
* **Periksa apa yang berubah:** [Peristiwa Activity Feed Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/activity-feed-events) menunjukkan pengaturan mana yang tersentuh oleh sebuah perubahan.
* **Sertakan ID permintaan:** Saat Anda menghubungi dukungan, sertakan `request_id` dari body respons.

## Referensi

<CardGroup cols={2}>
  <Card title="Aturan dan batasan Claude Tag API" icon="list" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/rules-and-limits">
    Cari scope, ID, paginasi, dan batas laju
  </Card>

  <Card title="Aturan dan batasan Claude Tag Bundle" icon="stack" href="https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits">
    Cari tahu mengapa perubahan Bundle diterima atau ditolak
  </Card>
</CardGroup>
