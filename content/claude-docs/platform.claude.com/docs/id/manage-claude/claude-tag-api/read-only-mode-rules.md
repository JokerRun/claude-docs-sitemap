---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode-rules
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 157380de6b6a334ca07b102d297918bb275de870c854da416d56bce23963c810
---

---
title: Aturan mode hanya-baca Claude Tag
url: https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode-rules
description: Perubahan manual yang ditolak oleh claude.ai dan Slack saat mode hanya-baca aktif, serta perubahan yang diizinkan.
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API hanya tersedia untuk organisasi Claude Enterprise.

Aturan ini berlaku untuk perubahan yang dilakukan orang di claude.ai dan Slack saat [mode hanya-baca Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode) aktif. Perubahan yang ditolak tetap ditolak bahkan untuk pemilik organisasi.

Perubahan yang diizinkan dapat menggantikan apa yang Anda tetapkan melalui API karena perubahan yang lebih akhir yang berlaku. Saat mode ini nonaktif, orang dapat mengganti pengaturan atau lampiran Bundle apa pun.

## Perubahan pengaturan

Aturan untuk [pengaturan Claude Tag](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#settings) mencakup channel, pesan langsung grup, workspace, dan default Slack (halaman **Slack** Claude Tag di claude.ai).

| Pengaturan | Hasil perubahan |
| ----- | ----- |
| Apakah Claude aktif (`enabled`) | Ditolak |
| [Kebijakan tamu](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#guest-policy) (`guest_policy`) | Ditolak |
| `instructions` atau `model` | Ditolak, kecuali dilakukan di Slack pada [pesan langsung grup](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#group-direct-messages) |
| Environment (`environment_id`) | Ditolak, kecuali untuk mulai atau berhenti menggunakan [pool runner yang di-host sendiri](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#accepted-values) |
| [Mode balasan](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/setting-values#reply-mode) (`reply_mode`) | Diizinkan |
| Pengaturan Claude Tag yang tidak dikelola oleh API | Diizinkan untuk pemilik organisasi dan untuk orang lain yang dapat menyimpannya pada channel |

## Perubahan channel

| Perubahan | Hasil |
| ----- | ----- |
| Menyiapkan channel di pengaturan administratif claude.ai | Ditolak |
| Menghapus channel dari Claude Tag | Ditolak, kecuali channel tersebut memiliki [pengaturan yang mencegah API menghapusnya](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#cannot-remove) |
| Menghapus channel di Slack, yang juga menghapusnya dari Claude Tag | Diizinkan |

### Tindakan yang tetap menyiapkan channel

Tindakan yang diizinkan berikut dapat [menyiapkan channel](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#set-up-and-ownership) sebagai efek samping, sehingga channel tersebut muncul dalam daftar channel API:

* Menggunakan Claude di channel untuk pertama kalinya
* Menyimpan pengaturan yang diizinkan pada channel
* Menambahkan Claude ke channel di Slack, kecuali Claude nonaktif di sana

Menambahkan Claude dapat menyiapkan channel Slack Connect (channel yang dibagikan dengan organisasi lain) bahkan di tempat Claude nonaktif. Hal itu terjadi jika Claude tidak dapat memastikan bahwa anggota penuh organisasi Anda yang menambahkannya. Channel tersebut kemudian menyimpan kebijakan tamu `restrict`.

## Perubahan workspace

Aturan ini mencakup workspace Slack dan [Enterprise Grid](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/channel-rules#enterprise-grid).

| Perubahan | Hasil |
| ----- | ----- |
| Membuat koneksi baru ke workspace atau Grid | Diizinkan untuk pemilik organisasi |
| Menambahkan secara manual workspace dari Grid yang terhubung | Ditolak |
| Menggunakan Claude di workspace Grid untuk pertama kalinya, yang menyiapkannya secara otomatis | Diizinkan |
| Memutuskan koneksi workspace atau Grid di claude.ai | Ditolak |
| Menghapus instalasi aplikasi Slack Claude, yang dapat memutuskan koneksi workspace dan [menghapus data workspace](https://claude.com/docs/claude-tag/concepts/data-lifecycle#actions-in-slack) | Diizinkan |

## Perubahan Bundle

Mode hanya-baca tidak sepenuhnya mengunci akses yang diberikan oleh [Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundles). Setiap perubahan yang diizinkan di bagian ini dapat memengaruhi apa yang dapat digunakan Claude di suatu channel.

### Isi sebuah Bundle

Di claude.ai, orang mengubah isi sebuah Bundle, termasuk instruksi, repositori, plugin, kredensial, dan domainnya.

| Perubahan | Hasil |
| ----- | ----- |
| Membuat Bundle atau mengubah isinya | Diizinkan untuk pemilik organisasi atau [admin Claude Tag](https://claude.com/docs/claude-tag/concepts/glossary#claude-tag-admin). [Beberapa orang lain dapat melakukan perubahan terbatas](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#who-can-change). |
| Mengubah isi [Bundle milik channel sendiri](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-tag-managed) | Juga diizinkan untuk orang yang dapat mengedit channel tersebut |
| Mengubah Bundle menjadi [Bundle on-call](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/bundle-rules-and-limits#on-call-bundle) atau mengembalikannya menjadi Bundle biasa | Ditolak |

### Tempat Bundle dilampirkan

Orang dapat melampirkan, melepaskan, dan menghapus Bundle on-call serta Bundle milik channel sendiri, di mana pun keduanya dilampirkan. Aturan berikut berlaku untuk setiap Bundle lainnya:

| Perubahan | Hasil |
| ----- | ----- |
| Melampirkan atau melepaskannya pada channel, pesan langsung grup, atau workspace | Ditolak |
| Menghapusnya saat dilampirkan ke channel, pesan langsung grup, atau workspace | Ditolak |
| Melampirkan atau melepaskannya di tempat lain, seperti pada default Slack | Diizinkan |

Mode hanya-baca tidak mencakup [aturan channel](https://claude.com/docs/claude-tag/admins/attach-to-scope#attach-a-bundle-to-channels-by-name), yang menerapkan Bundle di banyak channel sekaligus. Dengan menetapkan aturan tersebut, seseorang tetap dapat memberikan akses Bundle kepada Claude di suatu channel.

## Perubahan yang juga tidak dapat dilakukan oleh API

Beberapa perubahan yang ditolak tidak tersedia melalui API, baik mode aktif maupun nonaktif. Untuk melakukannya, pemilik organisasi harus [menonaktifkan mode hanya-baca](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/read-only-mode#turn-on) terlebih dahulu. Contohnya meliputi:

* Melakukan perubahan pengaturan yang ditolak pada default Slack
* Memutuskan koneksi workspace atau Grid
* Melampirkan Bundle ke pesan langsung grup
