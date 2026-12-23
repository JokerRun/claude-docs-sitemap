---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/preserved-thinking
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 39bca55e52da5a6c0fc41866ba2ae0b817ddfa78ae18f723f78057e06333b6aa
---

---
title: Pemikiran yang dipertahankan
url: https://platform.claude.com/docs/id/build-with-claude/preserved-thinking
description: Pada model Claude yang menjalankan pemeriksaan prefiks, pemikiran yang dipertahankan menentukan apakah model dapat menggunakan blok pemikiran yang Anda kirim kembali dari giliran sebelumnya.
featureMetadata:
  status: stable
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-haiku-5-5
  supportedPlatforms:
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

Claude dapat melanjutkan penalarannya dari giliran sebelumnya ketika kode Anda mengirim kembali “thinking block” (blok pemikiran). *Preserved thinking* (pemikiran yang dipertahankan) menentukan blok mana yang dapat digunakan Claude. Pada [model dengan pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#outcomes), blok yang dapat digunakan tetap berada dalam konteks dan ditagih sebagai input. [Kirim kembali giliran asisten persis apa adanya](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/change-tools-or-instructions#append-assistant-turns-exactly-as-returned) seperti yang dikembalikan API.

Jika sebuah permintaan sudah gagal dengan `The block is bound to a different conversation`, mulailah dari [Perbaiki blok pemikiran yang terikat ke percakapan lain](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation).

## Blok pemikiran terikat pada apa

Pada model-model ini, sebuah blok pemikiran terikat pada hal-hal berikut:

* **Apa yang ada sebelumnya:** `system`, `tools`, dan setiap pesan sebelumnya. Jika salah satunya berubah, blok tersebut gagal dalam [“prefix check” (pemeriksaan prefiks)](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#prefix-check), dan permintaan dapat menerima error 400. Jadi, hanya tambahkan ke percakapan (lihat [Ubah alat atau instruksi tanpa gagal dalam pemeriksaan prefiks](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/change-tools-or-instructions)).
* **Model:** sebuah model hanya membaca blok pemikiran dari sebagian model lain (lihat [Peralihan model mana yang mempertahankan penalaran](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#which-model-switches-keep-reasoning)).
* **Akun:** blok dari beberapa model terikat pada sebuah akun (lihat [Akun dan platform cloud](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#account-bound-thinking)).

[`prefix_mismatch_behavior`](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#preserved-thinking-controls) memilih apakah permintaan yang gagal dalam pemeriksaan prefiks mendapatkan error 400 atau API tidak menyertakan blok yang gagal dalam pemeriksaan prefiks. [`input_transformations`](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation#input-transformations) pada respons mencantumkan blok pemikiran yang tidak disertakan atau diloloskan oleh API. Tidak menyertakan pemikiran memiliki biaya (lihat [Biaya tidak menyertakan pemikiran](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation#drop-block-cost)).

## Beralih model dan kembali lagi

Ubah ID model dan tetap kirim seluruh percakapan. Jangan hapus pemikiran, dan jangan simpan riwayat terpisah untuk setiap model.

Blok pemikiran yang tidak dapat digunakan oleh model baru tidak pernah menyebabkan error. API tidak menyertakannya dalam permintaan tersebut dan tidak menagihnya, dan Claude menjawab tanpa penalaran tersebut. Misalnya, Claude Opus 5.5 tidak dapat membaca blok Claude Fable 5.1:

<Frame>
  ![Satu riwayat dikirim ke Claude Fable 5.1, Claude Opus 5.5, lalu Claude Fable 5.1: bloknya tidak disertakan sekali, lalu dibaca lagi](https://platform.claude.com/docs/id/images/preserved-thinking-switch-and-back.svg)

  * Tiga permintaan
    * Pada Claude Fable 5.1
      * Pada Claude Fable 5.1
        * pesan 1
          * pemikiran 1, dibaca
        * pesan 2
          * pemikiran 2, baru
    * Beralih ke Claude Opus 5.5
      * Beralih ke Claude Opus 5.5
        * pesan 1
          * pemikiran 1, tidak dibaca
        * pesan 2
          * pemikiran 2, tidak dibaca
        * pesan 3
          * pemikiran 3, baru
      * tidak dibaca, tanpa error
    * Kembali ke Claude Fable 5.1
      * Kembali ke Claude Fable 5.1
        * pesan 1
          * pemikiran 1, dibaca
        * pesan 2
          * pemikiran 2, dibaca
        * pesan 3
          * pemikiran 3, dibaca
        * pesan 4
          * pemikiran 4, baru
      * dibaca lagi
  * Keterangan
    * pesan Anda
    * pemikiran, dibaca
    * baru pada giliran ini
    * pemikiran, tidak dibaca
</Frame>

Saat Anda beralih kembali, Claude Fable 5.1 membaca bloknya lagi, karena API tidak pernah mengubah pesan Anda. Blok yang tidak disertakan tidak dihitung sebagai perubahan pada percakapan, sehingga blok dari kedua model tetap valid. Peralihan menghilangkan penalaran secara permanen hanya jika kode Anda menghapusnya.

Saat Anda merencanakan peralihan, lakukan hal berikut:

* **Cari kedua model tersebut.** Bahkan peralihan ke model yang lebih mampu dapat membuat penalaran tidak disertakan, jadi periksa [tabel peralihan model](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#which-model-switches-keep-reasoning).
* **Periksa pengaturan pemikiran Anda.** [Jenis pemikiran yang tidak diterima oleh model baru](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#thinking-type-on-switch) menyebabkan error 400.
* **Pertahankan prompt sistem, alat, dan pesan sebelumnya tetap sama.** Pengecualiannya adalah [model yang tidak menerima pesan sistem](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#unchosen-switches-details). Pada [model dengan pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#outcomes), permintaan yang gagal dalam [pemeriksaan prefiks](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#prefix-check) dapat menerima error 400.

## Peralihan yang tidak dilakukan oleh kode Anda

Router, [fallback setelah penolakan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#after-a-refusal), atau fallback sisi server dapat mengalihkan model untuk Anda, dan [model dari penyedia lain dapat mengambil satu giliran](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#other-provider-turns). Tetap kirim seluruh percakapan. Giliran yang memuat blok `fallback` memiliki aturannya sendiri. Untuk blok mana yang tidak perlu disertakan, lihat [Kirim kembali giliran tersebut](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses#send-the-turn-back).

Peralihan apa pun dapat memilih model yang tidak menerima pesan sistem. Lihat [Ketika model tidak menerima pesan sistem](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#unchosen-switches-details).

## Akun dan platform cloud

Perpindahan ke akun atau platform cloud lain bekerja seperti peralihan model: tetap kirim riwayat lengkap. Di Claude Code dan Claude Agent SDK, percakapan dari organisasi lain [dapat menerima error 403](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#another-organization-403).

Blok pemikiran dari model berikut hanya berfungsi di akun yang menghasilkannya atau di akun yang tertaut dengannya:

* Claude Fable 5.2
* Claude Mythos 5.2
* Claude Opus 5.6
* Claude Sonnet 5.6
* Claude Sonnet 5.5
* Claude Haiku 5.5

Di akun lain mana pun, API tidak menyertakan blok tersebut dan tidak menagihnya. Tidak disertakannya blok tersebut tidak membuat permintaan gagal. [Apa yang dihitung sebagai akun Anda](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#accounts-by-platform) bergantung pada platform.

API juga dapat tidak menyertakan [blok dari akun yang tidak dalam status baik](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#good-standing).

## Rahasia dan teks yang tidak tepercaya

Kirim [file yang tidak akan diharapkan pengguna Anda untuk dipercaya oleh Claude](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/change-tools-or-instructions#untrusted-text) hanya dalam blok `tool_result`. Ketika Anda [menghapus rahasia, data pribadi, atau teks yang disuntikkan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/change-tools-or-instructions#remove-sensitive-content) dari riwayat Anda, hapus juga setiap blok pemikiran setelah tempat pertama kemunculannya. Claude kemudian bekerja tanpa penalaran tersebut.

## Minta agen memeriksa kode Anda

Di Claude Code, jalankan `claude update`, lalu prompt ini di repositori yang membangun permintaan Anda:

Biarkan Claude Code memeriksa kode Anda untuk Anda

```text
/claude-api preserved-thinking-migration
```

Dengan agen lain, berikan [Ubah alat atau instruksi tanpa gagal dalam pemeriksaan prefiks](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/change-tools-or-instructions) kepadanya, dan minta agen tersebut memperbaiki setiap tempat di mana kode Anda mengubah `system`, `tools`, atau pesan sebelumnya di antara permintaan.

## Detail teknis

### Peralihan model mana yang mempertahankan penalaran

Peralihan model bekerja dengan cara yang sama di setiap platform. Dalam tabel berikut, tanda centang berarti model tujuan membaca blok tersebut, dan tanda pisah berarti model tujuan tidak dapat membacanya. Setelah beberapa kali peralihan, baca satu baris untuk setiap model dalam riwayat Anda.

| Dari model Claude | Ke model Claude | Ke model Claude | Ke model Claude | Ke model Claude | Ke model Claude | Ke model Claude | Ke model Claude |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| Dari model Claude | Fable 5.2,<br />Mythos 5.2 | Fable 5.1,<br />Mythos 5.1 | Opus<br />5.6 | Opus<br />5.5 | Sonnet<br />5.6 | Sonnet<br />5.5 | Haiku<br />5.5 |
| Fable 5.2, Mythos 5.2 | ✅ | — | ✅ | — | — | — | — |
| Fable 5.1, Mythos 5.1 | ✅ | ✅ | — | — | — | — | — |
| Fable 5, Mythos 5 | ✅ | ✅ | — | — | — | — | — |
| Opus 5.6 | — | — | ✅ | — | — | — | — |
| Opus 5.5 | ✅ | ✅ | ✅ | ✅ | ✅ | — | — |
| Opus 5 | ✅ | ✅ | ✅ | ✅ | ✅ | — | — |
| Sonnet 5.6 | — | — | ✅ | — | ✅ | — | — |
| Sonnet 5.5 | ✅ | — | ✅ | ✅ | ✅ | ✅ | — |
| Haiku 5.5 | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ |

Jika sebuah model tidak memiliki baris atau kolom, gunakan [Model sebelumnya](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#earlier-models). Untuk memindahkan percakapan antarplatform, lihat [Akun dan platform cloud](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#account-bound-thinking).

### Model sebelumnya, seperti Claude Opus 5 dan Claude Sonnet 5

Setiap model Claude membaca blok dari Claude Opus 4.8, Claude Sonnet 5, Claude Haiku 4.5, serta model Claude Opus, Claude Sonnet, dan Claude Haiku sebelumnya.

Untuk peralihan ke model sebelumnya, gunakan tabel berikut:

| Ke model Claude | Hanya membaca blok dari |
| ----- | ----- |
| Opus 4.8, Sonnet 5, Haiku 4.5, serta model Opus, Sonnet, dan Haiku sebelumnya | Satu sama lain |
| Opus 5 | Dirinya sendiri, dan model-model di baris pertama |
| Fable 5 dan Mythos 5 | Satu sama lain, Mythos Preview, Opus 5, dan model-model di baris pertama |

Peralihan dari Claude Mythos Preview mempertahankan penalaran hanya jika Anda beralih ke Claude Fable 5 atau Claude Mythos 5.

### Pengaturan pemikiran pada model baru

[Model dengan pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#outcomes) menolak `thinking: {"type": "enabled"}` dengan error 400. Ketika Anda memindahkan percakapan ke salah satu model tersebut dari model yang permintaannya menetapkan `"enabled"`, kirim `"adaptive"` sebagai gantinya. Tidak menyertakan `thinking` juga memberikan pemikiran adaptif pada model-model ini.

Jika permintaan Anda menetapkan `"disabled"` atau `"between_tools"`, periksa [jenis pemikiran mana yang diterima oleh model baru](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#thinking-types-by-model).

### Ketika model tidak menerima pesan sistem

Hanya [model tertentu](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#feature-availability) yang menerima pesan `role: "system"`. Claude Opus 4.7, misalnya, menolaknya dengan error 400. Tetap simpan pesan-pesan tersebut dalam riwayat tersimpan Anda, dan bangun setiap permintaan di kode yang memilih model, seperti router Anda:

* **Pada model yang tidak menerimanya:** Jangan sertakan pesan-pesan tersebut. Pindahkan instruksi atau perubahan alat apa pun yang dibutuhkan model ke prompt sistem dan alat tingkat atas dari permintaan tersebut.
* **Kembali ke model yang menerimanya:** Kirim lagi riwayat tersimpan lengkap, dengan prompt sistem dan alat yang asli. Jika tidak, permintaan dapat gagal dalam [pemeriksaan prefiks](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#prefix-check) dan mendapatkan error 400.

Di Claude API, perubahan sementara ini aman pada model tanpa pemikiran yang dipertahankan, karena pemeriksaan [melewati model-model tersebut dan bloknya](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#enforcement).

### Setelah penolakan

Tidak satu pun dari [model fallback yang diizinkan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models) dapat membaca pemikiran model yang menolak, sehingga model fallback menjawab tanpa pemikiran tersebut. Kembali ke model yang Anda minta, Claude membaca pemikiran dari kedua model.

### Giliran dari model penyedia lain

Giliran dari model penyedia lain ditempatkan di akhir, sebagai konten `text` dan `tool_use`. Pemikiran Claude sebelumnya tetap valid.

### Apa yang dihitung sebagai akun Anda di setiap platform

| Tempat Anda memanggil Claude | Akun Anda |
| ----- | ----- |
| Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), atau Microsoft Foundry | Organisasi Anda |
| Amazon Bedrock | Akun AWS Anda |
| Claude Models on Google Cloud (Google managed) | Proyek Google Cloud Anda |

### Error 403 untuk percakapan dari organisasi lain

Di Claude Code dan Claude Agent SDK, melanjutkan percakapan dari organisasi lain dapat menyebabkan error 403 pada model apa pun. Untuk melanjutkannya, gunakan kredensial dari organisasi asal percakapan tersebut.

Pertama, hapus pengaturan kunci atau token apa pun dari organisasi lain, karena kunci atau token tersebut dapat menimpa kredensial Anda yang lain (lihat [Urutan prioritas autentikasi](https://code.claude.com/docs/id/authentication#authentication-precedence)). Lalu gunakan salah satu dari berikut ini:

* **Di mesin Anda sendiri:** [Masuk](https://code.claude.com/docs/id/authentication#log-in-to-claude-code) ke organisasi tersebut.
* **Dalam workload, seperti job CI atau server:** Gunakan pengaturan [Workload Identity Federation](https://code.claude.com/docs/id/authentication#anthropic-profiles-and-federation-credentials) milik organisasi tersebut.
* **Tanpa pengaturan masuk atau federasi untuk organisasi tersebut:** Gunakan salah satu [kunci API pengembang](https://platform.claude.com/docs/id/manage-claude/api-keys) milik organisasi tersebut.

Jika Anda tidak dapat mengakses organisasi asal percakapan tersebut, mulailah percakapan baru.

### Blok dari akun yang tidak dalam status baik

API dapat tidak menyertakan blok pemikiran yang dihasilkan oleh akun lain jika akun tersebut tidak lagi dalam status baik. Tidak disertakannya blok tersebut tidak membuat permintaan gagal, dan model menjawab tanpa penalaran dari blok tersebut.

Aturan ini berlaku untuk permintaan ke model berikut:

* Model Claude Fable dan Claude Mythos
* Claude Opus 5.6
* Claude Opus 5.5
* Claude Opus 5
* Claude Sonnet 5.6
* Claude Sonnet 5.5
* Claude Haiku 5.5

## Ketersediaan

Pemikiran yang dipertahankan tersedia di model tertentu.

### Dukungan API

Model dengan pemikiran yang dipertahankan tercantum di [Apa yang dilakukan setiap model ketika pemeriksaan prefiks gagal](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#outcomes).

* **[Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages)**: Selalu aktif.
* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Selalu aktif.

#### Claude API, [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview) |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Opus 5.6, Claude Opus 5.5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.1, Claude Opus 5.5, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Opus 5.6, Claude Opus 5.5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Fable 5.1, Claude Opus 5.6, Claude Opus 5.5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Tersedia | Claude Fable 5.2, Claude Fable 5.1, Claude Opus 5.6, Claude Opus 5.5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Opus 5.5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Pemeriksaan prefiks pada blok pemikiran" icon="shield" href="https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks">
    Apa yang dibandingkan oleh pemeriksaan prefiks, apa yang terjadi ketika sebuah permintaan gagal dalam pemeriksaan prefiks, dan cara menangani kedua kasus.
  </Card>

  <Card title="Ubah alat atau instruksi tanpa gagal dalam pemeriksaan prefiks" icon="edit" href="https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/change-tools-or-instructions">
    Apa yang harus dikirim sebagai pengganti setiap perubahan yang dilakukan kode Anda pada percakapan.
  </Card>

  <Card title="Perbaiki blok pemikiran yang terikat ke percakapan lain" icon="wrench" href="https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation">
    Pulihkan percakapan yang gagal, dan lihat biaya tidak menyertakan pemikiran.
  </Card>
</CardGroup>
