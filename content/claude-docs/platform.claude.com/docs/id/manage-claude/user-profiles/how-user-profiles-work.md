---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/how-user-profiles-work
fetched_at: 2026-12-09T02:13:11.405175Z
sha256: 500a1f3cd45bf649004f93571d7ac90724a662fd8de8d854ca585b1d1fe27a65
---

---
title: Cara kerja profil pengguna
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/how-user-profiles-work
description: Profil pengguna memberi tahu Anthropic untuk pelanggan Anda yang mana sebuah permintaan ke Claude ditujukan. Pelajari mengapa hal itu penting dan kapan Anda memerlukannya.
---

Profil pengguna memberi tahu Anthropic untuk pelanggan Anda yang mana sebuah permintaan ke Claude ditujukan, baik itu perorangan maupun perusahaan. Hal ini penting ketika pelanggan Anda (“pelanggan akhir”) menggunakan Claude melalui produk atau platform Anda, karena permintaan mereka tiba di bawah organisasi Anda. Dengan profil pengguna untuk setiap pelanggan akhir, pembatasan atau pemblokiran keamanan dapat diterapkan pada satu pelanggan akhir tersebut, bukan pada seluruh organisasi Anda.

## Cara kerjanya

Misalkan platform Anda melayani dua perusahaan melalui organisasi Anda. Anda membuat profil pengguna untuk masing-masing perusahaan dan mengirim ID profil pengguna tersebut pada permintaan perusahaan itu. Jika permintaan salah satu perusahaan menyebabkan tindakan penegakan keamanan, seperti [pembatasan atau pemblokiran](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles#check-whether-anthropic-has-restricted-or-banned-a-profile), tindakan tersebut dapat diterapkan pada profil pengguna perusahaan itu. Ketika hal itu terjadi, permintaan perusahaan lainnya tidak terpengaruh.

Tanpa profil pengguna, semua permintaan tersebut tiba di bawah organisasi Anda, dan paling banyak hanya [`metadata.user_id`](https://platform.claude.com/docs/id/api/messages/create) berupa teks bebas yang dapat membedakan permintaan-permintaan itu. Anthropic menjalankan “safety classifier” (pengklasifikasi keamanan) otomatis pada lalu lintas API, sehingga satu pelanggan akhir kemudian dapat memicu tindakan penegakan yang berlaku untuk seluruh organisasi Anda.

Anda membuat profil pengguna satu kali untuk setiap pelanggan akhir, dan Anthropic memberi profil pengguna tersebut ID “opaque” (buram) yang tidak memuat detail apa pun yang Anda berikan. Anda mengirim ID itu pada setiap permintaan yang Anda buat untuk pelanggan akhir tersebut. Detail apa pun yang Anda tambahkan, seperti nama atau metadata, bersifat opsional. Untuk memulai, lihat [Membuat profil pengguna dan mengatribusikan permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests).

Dengan sendirinya, profil pengguna tidak mengubah penagihan atau harga. Jika Anda menggunakan [Linked billing](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing), profil pengguna juga merupakan cara Anda mengidentifikasi pelanggan yang akan ditagih.

### Apa isi profil pengguna dan bagaimana Anthropic menggunakannya

Profil pengguna hanya berisi apa yang Anda kirim tentang pelanggan akhir, ditambah [status program](https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal#after-the-end-customer-links-the-profile) atau status penegakan apa pun yang ditetapkan Anthropic. Profil pengguna tidak berisi konten percakapan. Anthropic menggunakan detail yang Anda kirim untuk mengatribusikan permintaan, memantau penyalahgunaan, menegakkan [Kebijakan Penggunaan](https://www.anthropic.com/legal/aup), serta memungkinkan pengajuan dan akses ke program akses tepercaya. Anthropic tidak memverifikasi detail tersebut.

Anthropic memproses profil pengguna sesuai dengan [Kebijakan Privasi](https://www.anthropic.com/legal/privacy). [Tabel kelayakan fitur](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility) menjelaskan berapa lama Anthropic menyimpan data profil pengguna.

Seberapa banyak yang Anda kirim terserah Anda, karena setiap field bersifat opsional. Permintaan [`POST /v1/user_profiles`](https://platform.claude.com/docs/id/api/user_profiles/create) bahkan dapat mengirim objek JSON kosong, `{}`. Tanpa `access_type`, permintaan tersebut membuat [profil pengguna `application`](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#decide-who-gets-a-profile), yaitu jenis untuk pelanggan akhir yang menggunakan produk Anda. Permintaan yang lebih lengkap menambahkan detail lainnya:

```json
{
  "external_user_details": {
    "entity_type": "individual",
    "country": "ES",
    "reference_id": "user-4821",
    "onboarded_at": "2026-03-15T10:00:00Z",
    "account_status": "active",
    "email_hash": "8fac453d04351152e705c17d1ce2a0f079400e2a0edf662e97d803427fd608c9"
  },
  "metadata": {
    "plan": "pro"
  }
}
```

Kedua permintaan tersebut mengembalikan profil pengguna beserta ID `uprof_`-nya, seperti pada [contoh respons](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#send-the-create-request). Untuk aturan tentang field-field ini, lihat [Apa yang perlu diberitahukan kepada Anthropic tentang pelanggan akhir](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#what-to-tell-anthropic-about-an-end-customer).

## Kapan menggunakannya

Gunakan profil pengguna jika Anda mengoperasikan platform, mengoperasikan gateway, atau menjual kembali akses API. Permintaan yang Anda kirim untuk pelanggan akhir Anda tiba di bawah organisasi Anda. Penggunaan Anda sendiri tidak memerlukan profil pengguna.
