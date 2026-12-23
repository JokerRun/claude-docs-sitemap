---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/activity-feed-events
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 35dc8cc2b140c85370ec9fce2cb9039fc6c315a68d5ea9541893b8d0487392fc
---

---
title: Peristiwa Activity Feed Claude Tag
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/activity-feed-events
description: Peristiwa yang dicatat oleh perubahan Claude Tag dan cara membaca field-fieldnya.
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

Perubahan pada Claude Tag mencatat peristiwa Activity Feed yang sama, baik dilakukan dengan [Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api) maupun di claude.ai. Beberapa perubahan, seperti [mengganti secret](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/activity-feed-events#replaced-secrets), merupakan pengecualian. [Kueri Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) satu kali untuk menemukan perubahan yang dilakukan di kedua tempat.

## Kapan perubahan dicatat

Activity Feed mencatat perubahan selama [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) aktif untuk organisasi Anda. Activity Feed tidak mencatat apa pun untuk hal-hal berikut:

* Perubahan yang dilakukan sebelum Compliance API pertama kali diaktifkan atau saat Compliance API nonaktif
* Permintaan `GET`
* Permintaan yang tidak mengubah apa pun, kecuali permintaan tersebut [mengirim secret](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/activity-feed-events#replaced-secrets)
* Permintaan yang ditolak sebelum apa pun disimpan

Jika permintaan untuk mengubah [Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles) mengembalikan `503`, feed mungkin tidak sesuai dengan apa yang disimpan:

* **Repositori:** Permintaan dapat mencatat peristiwa yang [daftar perubahan repositorinya](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/activity-feed-events#repository-changes) kosong.
* **Plugin:** Permintaan mungkin tidak mencatat peristiwa apa pun.
* **Kredensial dan entri domain:** Permintaan dapat mencatat peristiwa meskipun tidak ada yang disimpan.

Untuk memeriksanya, baca [daftar repositori](https://platform.claude.com/docs/id/manage-claude/claude-tag-bundle-repositories#read), [daftar plugin](https://platform.claude.com/docs/id/manage-claude/claude-tag-bundle-plugins#read), [daftar kredensial](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credentials#read), atau [entri domain](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domains#read) milik Bundle tersebut.

## Jenis peristiwa

Dalam nama peristiwa, agent adalah channel Slack atau workspace Slack, dan proxy profile adalah Bundle. Proxy rule adalah [entri domain](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domains) atau host dan path yang mendapatkan [kredensial Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credentials).

| Peristiwa | Dicatat ketika |
| ----- | ----- |
| `ccr_agent_created` | Channel atau workspace [disiapkan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#set-up-and-ownership) |
| `ccr_agent_slack_binding_created` | Channel atau workspace disiapkan dan dikaitkan dengan ID Slack-nya |
| `ccr_agent_updated` | Pengaturan berubah pada channel atau workspace |
| `ccr_agent_deleted` | Channel atau workspace dihapus |
| `ccr_agent_proxy_profile_bound` | Bundle dilampirkan |
| `ccr_agent_proxy_profile_unbound` | Bundle dilepas |
| `ccr_agent_proxy_profile_updated` | Instruksi, repositori, atau plugin Bundle berubah |
| `ccr_agent_proxy_credential_created` | Kredensial ditambahkan |
| `ccr_agent_proxy_credential_updated` | Nama, host, atau `auth` kredensial berubah |
| `ccr_agent_proxy_credential_rotated` | Secret kredensial diganti di luar API, sebagaimana tercantum dalam [Secret yang diganti](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/activity-feed-events#replaced-secrets) |
| `ccr_agent_proxy_credential_deleted` | Kredensial dihapus |
| `ccr_agent_proxy_rule_created` | Entri domain atau kredensial ditambahkan |
| `ccr_agent_proxy_rule_updated` | Entri domain berubah, atau host atau path kredensial berubah |
| `ccr_agent_proxy_rule_deleted` | Entri domain atau kredensial dihapus |

Aturan-aturan berikut juga berlaku:

* Permintaan yang menyiapkan channel mencatat kedua peristiwa penyiapan. Ini termasuk permintaan yang mengembalikan [error penyiapan channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/troubleshooting#setup-settings-refused), karena permintaan tersebut menyiapkan channel terlebih dahulu.
* Melampirkan Bundle dengan API hanya mencatat `ccr_agent_proxy_profile_bound`.
* Menambahkan atau menghapus kredensial, atau mengubah host-nya, mencatat peristiwa kredensial dan peristiwa rule.
* Menghapus channel juga melepas Bundle-nya, tanpa peristiwa untuk setiap Bundle. Anggap `ccr_agent_deleted` sebagai pelepasan semua Bundle tersebut.

Untuk semua field suatu peristiwa, lihat [Kueri aktivitas kepatuhan](https://platform.claude.com/docs/id/api/compliance/activities/list).

## ID dalam peristiwa

Dalam peristiwa dari Claude Tag API, aktornya adalah `api_actor` dengan ID `apikey_` dari [kunci Admin API Enterprise](https://platform.claude.com/docs/id/manage-claude/admin-api-keys) Anda.

Peristiwa mengidentifikasi channel atau workspace dengan ID agent, yang diawali `cagt_`. Tidak ada respons Claude Tag API yang memuat ID tersebut. Untuk mencocokkannya dengan ID milik Slack sendiri, temukan peristiwa `ccr_agent_slack_binding_created`-nya, jika feed mencatatnya.

Setiap peristiwa `ccr_agent_proxy_` di halaman ini memuat `id` Bundle dalam `profile_id`, kecuali untuk beberapa [secret yang diganti](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/activity-feed-events#replaced-secrets). Peristiwa juga memuat ID-ID berikut:

| Peristiwa | ID |
| ----- | ----- |
| `ccr_agent_created`, `ccr_agent_updated`, `ccr_agent_deleted` | ID agent dalam `agent_id` |
| `ccr_agent_slack_binding_created` | ID agent dalam `agent_id`, dan ID milik Slack sendiri dalam `slack_team_id` dan `slack_channel_id` (kosong untuk workspace) |
| `ccr_agent_proxy_profile_bound`, `ccr_agent_proxy_profile_unbound` | ID agent dalam `scope_id` |
| `ccr_agent_proxy_credential_created`, `ccr_agent_proxy_credential_updated`, `ccr_agent_proxy_credential_deleted` | `id` kredensial dalam `credential_id` |
| `ccr_agent_proxy_credential_rotated` | `id` kredensial setelah perubahan dalam `credential_id`, dan sebelum perubahan dalam `previous_credential_id` |
| Setiap peristiwa `ccr_agent_proxy_rule_` untuk entri domain | `id` entri dalam `rule_id` |
| `ccr_agent_proxy_rule_created` atau `ccr_agent_proxy_rule_updated` untuk kredensial | `id` kredensial dalam `injected_credential_id` |
| `ccr_agent_proxy_rule_deleted` untuk kredensial yang dihapus dengan API | `id` kredensial dalam `cascade_trigger_credential_id` |

Untuk mencocokkan peristiwa rule lainnya dengan kredensial, temukan peristiwa `ccr_agent_proxy_rule_created` dengan `rule_id` yang sama, jika feed mencatatnya, lalu baca `injected_credential_id`-nya. Peristiwa entri domain membiarkan field tersebut tidak diisi. Jika peristiwa `ccr_agent_proxy_credential_rotated` selanjutnya memiliki ID tersebut dalam `previous_credential_id`, `id` baru kredensial berada dalam `credential_id` peristiwa tersebut.

## Perubahan pengaturan

`ccr_agent_updated` mencantumkan [pengaturan Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#settings) mana yang berubah dalam `updated_fields`, menggunakan nama milik feed sendiri.

| Pengaturan | Nama dalam `updated_fields` |
| ----- | ----- |
| `enabled` | `slackbot_version` |
| `instructions` | `system_prompt_addendum` |
| `model` | `default_model` |
| `environment_id` | `default_environment_id` |
| `guest_policy` | `guest_policy` |
| `reply_mode` | `self_sleep` dan `wake_level` pada setiap perubahan |

### Nama `is_virtual`

`updated_fields` dapat memuat `is_virtual` di samping pengaturan yang berubah, meskipun nama ini tidak merujuk pada pengaturan apa pun. Artinya, belum ada yang menyimpan pengaturan atau melampirkan Bundle di sana sebelum permintaan API Anda. Nama ini muncul untuk hal-hal berikut:

* Channel yang tidak memiliki pengaturan saat disiapkan, misalnya, melalui penggunaan pertama Claude, seseorang yang menambahkan Claude, atau API
* Workspace tempat Claude tidak pernah digunakan, kecuali penghubungan Enterprise Grid-nya yang menyiapkannya

Untuk `is_virtual`, hal-hal berikut tidak dihitung sebagai pengaturan yang tersimpan:

* Model awal dari channel kode (channel yang dimulai dari channel lain)
* Mode balasan yang dipilih seseorang di Slack, bahkan ketika pembacaan mengembalikannya

## Perubahan Bundle

`ccr_agent_proxy_profile_updated` juga mencantumkan apa yang berubah dalam `updated_fields`.

| Bagian dari Bundle | Nama dalam `updated_fields` |
| ----- | ----- |
| Instruksi | `system_prompt_addendum` |
| Repositori | `github_installation_permissions` |
| Plugin | `plugin_ids` |

Peristiwa ini tidak memuat teks instruksi.

### Perubahan repositori

Field `github_access_changes` dari peristiwa ini memiliki satu item untuk setiap organisasi GitHub yang aksesnya berubah. Field-field item tersebut mencakup yang berikut:

| Field | Isinya |
| ----- | ----- |
| `repos_added`, `repos_removed` | Nama repositori yang mendapatkan atau kehilangan akses tulis |
| `repo_ids_added`, `repo_ids_removed` | ID GitHub dari repositori tersebut |
| `repos_truncated` | `true` ketika daftar panjang perubahan akses tulis dipotong |
| `read_only_repo_ids_added`, `read_only_repo_ids_removed` | ID GitHub dari repositori yang menjadi atau tidak lagi bersifat hanya-baca |
| `read_only_repo_ids_truncated` | `true` ketika daftar panjang perubahan hanya-baca dipotong |

Andalkan ID karena nama bisa saja sudah tidak mutakhir.

Ketika perubahan menambahkan atau menghapus [entri `owner/*`](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#entry-forms), item tersebut tidak mencantumkan repositori yang mendapatkan atau kehilangan akses tulis. Sebagai gantinya, baca `access_mode` dan `previous_access_mode`. Nilai `all` pada keduanya berarti `owner/*`.

Repositori yang dihapus dari Bundle hanya muncul berdasarkan ID dalam kasus-kasus berikut:

* Perubahan menggunakan API, dan organisasi Anda menyimpan data di luar AS.
* Organisasi Anda menggunakan, mungkin menggunakan, atau tidak dapat diperiksa terkait penggunaan [kunci enkripsi yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/cmek).

### Perubahan plugin

Field `plugin_ids_added` dan `plugin_ids_removed` dari peristiwa ini masing-masing mencantumkan hingga 100 plugin. `plugin_ids_incomplete` bernilai `true` ketika daftar tersebut mungkin tidak mencakup beberapa plugin, seperti dalam kasus-kasus berikut:

* Daftar dipotong pada 100 plugin.
* Entri yang dihapus dari Bundle bukan ID plugin yang valid.
* Organisasi Anda menggunakan kunci enkripsi yang dikelola pelanggan atau tidak dapat diperiksa terkait penggunaannya. Kedua daftar kemudian bisa kosong.

Peristiwa tanpa nilai `plugin_ids_incomplete` tidak menyebutkan plugin yang berubah.

## Perubahan kredensial dan entri domain

Tidak ada peristiwa kredensial atau peristiwa rule yang memuat secret atau teks dari prefiks path atau pola path.

Jika organisasi Anda menggunakan kunci enkripsi yang dikelola pelanggan atau tidak dapat diperiksa terkait penggunaannya, peristiwa-peristiwa ini tidak menyertakan detail perubahan. Peristiwa tersebut tetap menyimpan ID-nya, tetapi field seperti `updated_fields`, `hosts`, dan `methods` kosong, apa pun perubahannya.

### Perubahan kredensial

`ccr_agent_proxy_credential_updated` mencantumkan apa yang berubah dalam `updated_fields`.

| Field kredensial | Nama dalam `updated_fields` |
| ----- | ----- |
| `display_name` | `display_name` |
| `allowed_hosts` | `host_constraint` |
| `auth` | `auth` |

Perubahan pada `path_prefixes` saja hanya mencatat `ccr_agent_proxy_rule_updated`.

Seseorang dapat mengajukan kredensial untuk persetujuan melalui [tautan penyiapan](https://claude.com/docs/claude-tag/admins/add-connections#send-a-setup-link-to-another-admin) di claude.ai, yang juga mencatat peristiwa-peristiwa berikut:

* **Diajukan:** `ccr_agent_proxy_provisioning_link_submitted`
* **Disetujui:** `ccr_agent_proxy_provisioning_link_enabled`
* **Ditolak:** `ccr_agent_proxy_provisioning_credential_rejected`

### Secret yang diganti

Peristiwa untuk secret yang diganti bergantung pada apa yang menggantinya:

* **Permintaan ke Claude Tag API:** Feed mencatat `ccr_agent_proxy_credential_updated`, dan kredensial mempertahankan `id`-nya.
* **Seseorang yang memasukkan secret di claude.ai:** Feed mencatat `ccr_agent_proxy_credential_rotated`, dan kredensial mendapatkan `id` baru.
* **Proses masuk atau perpanjangan otomatis untuk kredensial `oauth2_authorization_code`:** Feed mencatat `ccr_agent_proxy_credential_rotated` tanpa ID Bundle, dan kredensial mempertahankan `id`-nya.
* **Proses masuk untuk kredensial `mcp_oauth`:** Feed mencatat bahwa satu kredensial dibuat dan kredensial lainnya dihapus.

### Perubahan entri domain

`ccr_agent_proxy_rule_created` dan `ccr_agent_proxy_rule_updated` menggambarkan entri domain sebagaimana adanya setelah perubahan. Untuk melihat apa yang berubah, bandingkan peristiwa tersebut dengan peristiwa sebelumnya yang memiliki `rule_id` yang sama. Peristiwa rule milik kredensial memiliki field yang sama.

| Field peristiwa | Isinya |
| ----- | ----- |
| `hosts` | Host entri |
| `ports`, `methods` | Port dan metode entri (kosong jika entri cocok dengan semuanya) |
| `hosts_truncated`, `ports_truncated` | `true` ketika daftar panjang dipotong |
| `path_pattern_count` | Jumlah pola path |
| `action` | `allow` untuk entri izin, `deny` untuk entri blokir, atau `require_approval` untuk entri yang memerlukan persetujuan |

Membandingkan peristiwa tidak menunjukkan suntingan pada teks pola path atau prefiks path. Untuk teks saat ini, [baca entri domain](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domains#read) atau [baca kredensial](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credentials#read). [Path kredensial hanya-baca](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credential-rules#read-only) hanya muncul di claude.ai.
