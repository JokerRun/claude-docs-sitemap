---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/how-user-profiles-work
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 66c4dc787c94c9da8499be26a0b921a4df52a8569f254b3cb0e68e5c6e4091a5
---

---
title: Cara kerja profil pengguna
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/how-user-profiles-work
description: Profil pengguna memungkinkan Anthropic membedakan lalu lintas pelanggan Anda dari lalu lintas Anda sendiri dan dari satu sama lain, tanpa memerlukan informasi identitas apa pun. Pelajari kapan Anda memerlukannya.
---

Profil pengguna memungkinkan Anthropic membedakan permintaan satu pelanggan dari permintaan Anda dan permintaan pelanggan lain, baik pelanggan tersebut perorangan maupun perusahaan. Hal ini penting ketika pelanggan Anda (“pelanggan akhir”) menggunakan Claude melalui produk atau platform Anda, karena permintaan mereka tiba di bawah organisasi Anda. Dengan profil pengguna untuk setiap pelanggan akhir, pembatasan atau pemblokiran keamanan dapat diterapkan pada satu profil pengguna, bukan pada seluruh organisasi Anda. Membuat dan menggunakan profil pengguna tidak memerlukan informasi identitas tentang pelanggan akhir.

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

Kedua permintaan tersebut mengembalikan profil pengguna beserta ID `uprof_`-nya, seperti pada [contoh respons](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#send-the-create-request). Untuk aturan tentang field-field ini, lihat [Detail yang dapat disimpan profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#what-to-tell-anthropic-about-an-end-customer).

## Kapan menggunakannya

Profil pengguna ditujukan untuk Anda jika Anda menawarkan Claude dalam produk atau layanan kepada orang-orang di luar perusahaan Anda. Ini juga berlaku untuk gateway, router, dan reseller.

Apakah Anda memerlukan profil pengguna bergantung pada untuk siapa permintaan tersebut ditujukan:

| Permintaan | Profil pengguna |
| ----- | ----- |
| Untuk pelanggan akhir yang mendapatkan [zero data retention (ZDR)](https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention) dari Anda pada [model tertentu](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) | Wajib |
| Untuk pelanggan akhir yang menggunakan program Anthropic, seperti Cyber Verification Program, melalui platform Anda | Wajib |
| Untuk pelanggan akhir Anda yang lain | Wajib jika Anthropic telah memberi tahu Anda bahwa platform Anda harus menggunakan profil pengguna |
| Untuk penggunaan Anda sendiri | Tidak diperlukan |

Pada [model tertentu](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements), Anda memerlukan ketentuan sebelum Anda menawarkan ZDR kepada pelanggan akhir dalam [penawaran promptable](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings). Tanyakan kepada tim akun Anda apakah hal ini berlaku untuk model yang Anda tawarkan dan paling lambat kapan profil pengguna harus disiapkan. Anda tidak memerlukan [ketentuan ZDR](https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention) untuk menawarkan model apa pun dengan retensi data standar.

Persetujuan yang diterima seorang pelanggan akhir untuk program Anthropic, seperti [Cyber Verification Program](https://support.claude.com/en/articles/14604842), adalah milik mereka, bukan milik platform Anda. Untuk mengetahui bagaimana persetujuan tersebut dapat berlaku melalui platform Anda, lihat [Kirim tautan ke Verification Portal kepada pelanggan akhir](https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal).

Jika Anthropic belum memberi tahu Anda bahwa platform Anda memerlukan profil pengguna, atau Anda tidak yakin tentang suatu bagian dari produk Anda, tanyakan kepada tim akun Anda. Jika Anda tidak memilikinya, tanyakan kepada [dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support).

Pengguna akhir adalah orang-orang di luar perusahaan Anda yang menggunakan produk atau layanan Anda. Jika pengguna akhir Anda tidak dapat mengarahkan atau memberikan prompt kepada model, tanyakan kepada tim akun Anda sebelum Anda membuat profil pengguna apa pun.

Jika Anda menawarkan [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) kepada pelanggan akhir atau menawarkan zero data retention kepada mereka pada [model tertentu](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements), terlebih dahulu [klasifikasikan setiap penawaran](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings#classify-an-offering). Klasifikasi tersebut menentukan berapa banyak profil pengguna yang Anda perlukan.
