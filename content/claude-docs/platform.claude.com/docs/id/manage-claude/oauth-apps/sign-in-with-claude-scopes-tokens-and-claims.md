---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: be0231a0b246af9b48512cf4a09f5b357bf5bee70dd4a72cbf0bf6c8b21cc8e1
---

---
title: Scope, token, dan klaim masuk
url: https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims
description: Cari scope, token, klaim, dan error untuk masuk dengan Claude.
---

<Warning>
  Masuk dengan Claude adalah Beta Service: perangkat lunak prarilis yang disediakan berdasarkan perjanjian Anda dengan Anthropic, seperti [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms). Endpoint, parameter, dan perilaku dapat berubah selama masa beta. Perangkat lunak ini mungkin tidak cocok untuk penggunaan produksi.
</Warning>

Halaman ini mencantumkan nilai dan aturan yang khusus untuk [masuk dengan Claude](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude).

[Endpoint dan parameter OAuth](https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters) berisi hal-hal yang sama antara proses masuk dan [Linked billing](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing): endpoint, autentikasi klien, permintaan token, masa berlaku, aturan URI pengalihan, dan [definisi istilah](https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters#terms). Jika kedua halaman berbeda, ikuti halaman ini untuk permintaan masuk.

## Dokumen discovery

Dokumen discovery berada di `https://identity.anthropic.com/users/.well-known/openid-configuration`. Ambil kunci penandatanganan dari `jwks_uri`-nya alih-alih melakukan hardcode. Jika dokumen ini tidak mencantumkan endpoint yang Anda perlukan, gunakan [URL endpoint](https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters#endpoints) di Endpoint dan parameter OAuth.

Dokumen ini mencakup nilai-nilai berikut:

| Field | Nilai |
| ----- | ----- |
| `issuer` | `https://identity.anthropic.com/users` |
| `authorization_endpoint` | `https://auth.claude.com/oauth/authorize` |
| `pushed_authorization_request_endpoint` | `https://auth.claude.com/v1/oauth/par` |
| `token_endpoint` | `https://auth.claude.com/v1/oauth/token` |
| `jwks_uri` | `https://identity.anthropic.com/users/jwks.json` |
| `response_types_supported` | `code` |
| `response_modes_supported` | `query` |
| `grant_types_supported` | `authorization_code`, `refresh_token` |
| `code_challenge_methods_supported` | `S256` |
| `token_endpoint_auth_methods_supported` | `private_key_jwt`, `client_secret_post`, `none` |
| `id_token_signing_alg_values_supported` | `ES256`, `RS256`. Aplikasi Anda menggunakan salah satunya: lihat [Algoritma dan kunci penandatanganan](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#signing-algorithm-and-keys). |
| `token_endpoint_auth_signing_alg_values_supported` | `ES256`, `ES384`, `ES512`, `ML-DSA-44`, `ML-DSA-65`, `ML-DSA-87`, `PS256`, `PS384`, `PS512`, `RS256`, `RS384`, `RS512` |
| `scopes_supported` | `openid`, `email`, `profile`, `offline_access` |
| `claims_supported` | Klaim di [Klaim ID token](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#id-token-claims) |
| `subject_types_supported` | `public`, `pairwise`. Aplikasi Anda selalu menerima [`sub` yang bersifat pairwise](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#id-token-claims). |
| `authorization_response_iss_parameter_supported` | `true` |
| `request_uri_parameter_supported` | `false` |

`request_uri_parameter_supported` bernilai `false` karena `auth.claude.com` tidak mengambil permintaan otorisasi dari URL yang Anda hosting. [Pushed authorization request](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#pushed-authorization-request) tetap berfungsi: masukkan `request_uri` yang dikembalikannya ke dalam URL otorisasi.

## Klien publik

“[Public client](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#choose-a-client-type)” (klien publik) tidak mengirimkan client assertion. Dari parameter [autentikasi klien](https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters#client-authentication), klien publik hanya mengirimkan `client_id`. Klien publik dapat menggunakan permintaan otorisasi standar maupun pushed authorization request.

## URI pengalihan lokal

Aplikasi desktop atau CLI dengan jenis klien mana pun dapat menerima callback di `localhost`, `127.0.0.1`, atau `[::1]`. Untuk menerima port mana pun, daftarkan tanda bintang sebagai port, seperti `http://localhost:*/callback`. Kemudian, kirim port sebenarnya di `redirect_uri`. Lihat [Aturan redirect URI](https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters#redirect-uri-rules).

## Parameter permintaan otorisasi

Kirim [parameter permintaan otorisasi](https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters#authorization-request-parameters) dalam query string permintaan otorisasi standar atau dalam body dari “pushed authorization request” (permintaan otorisasi yang didorong). Parameter berikut berbeda untuk proses masuk:

| Parameter | Wajib | Deskripsi |
| ----- | ----- | ----- |
| `scope` | Wajib | Satu atau lebih [scope masuk](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#scopes), misalnya, `openid email`. Sertakan `openid` untuk mendapatkan ID token. |
| `nonce` | Disarankan | Nilai acak, hingga 512 karakter, yang dikembalikan `auth.claude.com` dalam ID token. Jika Anda mengirimkannya, periksa nilai tersebut. |
| `request_uri` | Hanya setelah pushed authorization request | Nilai yang dikembalikan oleh endpoint pushed authorization request (PAR) |

Jangan sertakan `connection_type`, `connection_auth_target`, dan `user_profile_id`: proses masuk tidak menggunakannya.

Parameter `prompt=login` dan `max_age` tidak membuat orang tersebut masuk ke Claude lagi. Untuk mengetahui kapan terakhir kali mereka masuk, baca klaim `auth_time`.

## Scope

Kedua jenis klien dapat meminta scope ini. Aplikasi yang Anda buat untuk proses masuk dimulai dengan `openid`, `email`, dan `profile` dalam keadaan aktif. Untuk Linked billing, lihat [scope penagihan](https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters#scopes) di Endpoint dan parameter OAuth.

| Scope | Deskripsi |
| ----- | ----- |
| `openid` | ID token yang mengidentifikasi orang yang masuk |
| `email` | Alamat email orang tersebut dalam ID token. Memerlukan `openid`. |
| `profile` | Nama orang tersebut dalam ID token. Memerlukan `openid`. |
| `offline_access` | Memberi aplikasi refresh token yang mewakili scope lain yang diminta. Aktifkan terlebih dahulu **Offline access** pada tab **Permissions** aplikasi. |

Permintaan yang hanya memiliki scope ini dan tidak memiliki `connection_type` tidak memerlukan organisasi, sehingga halaman persetujuan tidak meminta orang tersebut untuk memilih organisasi. Semua permintaan lain, seperti permintaan untuk Linked billing, memerlukan salah satu organisasi Claude milik orang tersebut. Pengaturan **Who can link** aplikasi tetap dapat membatasi proses masuk hanya untuk anggota organisasi Anda.

## Respons token

Respons terhadap [permintaan token](https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters#token-request-and-response) berisi field berikut:

| Field respons | Nilai |
| ----- | ----- |
| `access_token` | Token akses yang kedaluwarsa setelah 1 jam. Proses masuk tidak menggunakannya: ID token membawa detail orang tersebut. |
| `token_type` | `Bearer` |
| `expires_in` | `3600` |
| `scope` | Scope yang diberikan |
| `id_token` | Satu-satunya field yang mengidentifikasi orang tersebut. Dikembalikan hanya jika `scope` menyertakan `openid`. Lihat [Klaim ID token](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#id-token-claims). |
| `refresh_token` | Dikembalikan hanya jika proses masuk menyertakan `offline_access` |
| `refresh_token_expires_in` | Detik hingga `refresh_token` kedaluwarsa. Tidak ada jika tidak ada `refresh_token`. Lihat [masa berlaku token](https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters#lifetimes). |

## Algoritma dan kunci penandatanganan

ID token aplikasi Anda menggunakan ES256 kecuali Anda [mengalihkan aplikasi Anda ke RS256](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures#switch-to-rs256) di Claude Console. Dokumen discovery mencantumkan kedua algoritma. Terima hanya algoritma yang diatur untuk aplikasi Anda, kecuali selama peralihan.

Refresh mengikuti pengaturan yang sama. Setelah peralihan berlaku, refresh mengembalikan ID token dengan algoritma baru, bahkan untuk orang yang masuk sebelumnya.

Set kunci di `jwks_uri` berisi kunci kurva eliptik P-256 untuk ES256 dan kunci RSA untuk RS256. Setiap kunci memiliki `kid` dan `alg`. Header ID token berisi `kid` dan `alg` dari kunci yang menandatanganinya. Gunakan keduanya untuk [memilih kunci](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures#verify-the-signature).

## Aturan refresh

Lakukan refresh ketika aplikasi Anda memerlukan ID token terkini, misalnya, untuk memeriksa bahwa akses orang tersebut belum berakhir. Kirim refresh sebagai [permintaan token](https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters#token-request-and-response) dengan `grant_type` diatur ke `refresh_token` dan `refresh_token` Anda.

Aturan ini menggantikan aturan refresh di Endpoint dan parameter OAuth dan di [Segarkan token OAuth](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing/credential-for-each-customer#refresh-the-tokens), yang hanya membahas koneksi penagihan.

* **Setiap refresh menggantikan token.** `refresh_token` dalam respons menggantikan yang lama, yang langsung berhenti berfungsi tanpa masa tenggang.
* **Kirim satu refresh dalam satu waktu.** Setelah sebuah respons menggantikan `refresh_token`, jangan kirim yang lama lagi: hal itu juga dapat mengakhiri token terbaru Anda.
* **Jika Anda tidak menerima respons, menerima 429, atau 5xx, coba lagi dengan `refresh_token` yang sama.** Tunggu setidaknya selama yang dinyatakan oleh header `retry-after` apa pun. Jika permintaan sebelumnya telah selesai, Anda akan mendapatkan `invalid_grant`: minta orang tersebut masuk kembali.
* **Proses masuk baru dapat mengakhiri token sebelumnya.** Hal ini berlaku jika kedua proses masuk memiliki `offline_access` dan hanya [scope masuk](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#scopes). Refresh token sebelumnya milik orang tersebut berhenti berfungsi saat pertukaran kode, dan token akses sebelumnya dalam beberapa menit. Hal ini termasuk token di perangkat lain.
* **Refresh dapat mengirimkan `scope` yang lebih sempit.** Kirim hanya scope yang disetujui orang tersebut. Untuk mendapatkan setiap scope yang disetujui yang masih aktif untuk aplikasi Anda, hilangkan `scope`. Cara ini juga berfungsi setelah refresh yang lebih sempit.

## Klaim ID token

ID token adalah JWT yang ditandatangani. Sebelum Anda menggunakan klaimnya, [validasi ID token](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#validate-the-id-token). [ID token dari refresh](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#id-tokens-from-a-refresh) memiliki lebih sedikit klaim daripada yang dicantumkan tabel ini.

| Klaim | Nilai |
| ----- | ----- |
| `iss` | `https://identity.anthropic.com/users` |
| `sub` | Pengidentifikasi stabil untuk akun Claude orang tersebut dalam aplikasi OAuth Anda. Nilai ini bersifat pairwise: setiap aplikasi, termasuk aplikasi Anda yang lain, menerima `sub` yang berbeda untuk akun yang sama. |
| `aud` | ID klien Anda |
| `iat`, `exp` | Waktu penerbitan dan kedaluwarsa. ID token kedaluwarsa 10 menit setelah diterbitkan. |
| `nbf` | Waktu mulai berlakunya ID token; sebelum waktu ini, ID token tidak valid |
| `jti` | ID unik untuk ID token |
| `auth_time` | Waktu terakhir orang tersebut melakukan autentikasi ke Claude |
| `nonce` | `nonce` yang Anda kirim dalam permintaan otorisasi. Tidak ada jika Anda tidak mengirimkannya. |
| `email` | Alamat email pada akun Claude orang tersebut. Hanya ada jika permintaan otorisasi Anda menyertakan scope `email`. |
| `email_verified` | Bernilai `true` atau tidak ada, tidak pernah `false`. Saat masuk, perlakukan klaim yang tidak ada sebagai belum terverifikasi. Memerlukan scope `email`. Lihat [Klaim `email_verified`](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#email-verified). |
| `name` | Nama lengkap pada akun Claude orang tersebut. Hanya ada jika permintaan otorisasi Anda menyertakan scope `profile` dan akun tersebut memiliki nama. |
| `amr` | Cara orang tersebut masuk ke Claude, sebagai array dengan satu nilai. `otp` berarti tautan masuk yang dikirim melalui email, kode masuk, atau tautan undangan organisasi. `fed` berarti Google, Apple, Microsoft, atau single sign-on. Tidak ada dalam kasus lain. |

Perlakukan `sub` sebagai string buram (opaque) yang peka huruf besar-kecil dengan panjang hingga 255 karakter ASCII, dan jangan mengurainya.

Klaim `email` dapat berupa alamat relay Apple di `privaterelay.appleid.com` atau `private.icloud.com`. Pesan yang Anda kirim mungkin tidak sampai ke alamat tersebut, jadi mintalah alamat kontak kepada orang tersebut.

### Klaim `email_verified`

Dengan scope `email`, ID token dari proses masuk memiliki `email_verified` yang diatur ke `true` jika orang tersebut masuk ke Claude dengan salah satu cara berikut:

* **Google:** Google melaporkan alamat tersebut sebagai terverifikasi.
* **Single sign-on (SSO) organisasi mereka:** Alamat tersebut berada di salah satu domain terverifikasi milik organisasi.
* **Tautan atau kode masuk yang dikirim melalui email:** Anthropic mengirimkannya ke alamat tersebut, dan orang tersebut menggunakannya untuk masuk.

### ID token dari refresh

Refresh mengembalikan ID token jika scope-nya menyertakan `openid`. Token tersebut memiliki `sub` yang sama tetapi tidak memiliki `nonce`, `auth_time`, `email_verified`, maupun `amr`. Jangan periksa `nonce` pada token tersebut.

Jika scope refresh menyertakan `email`, ID token berisi alamat akun saat ini. `email_verified` yang tidak ada tidak menunjukkan apakah alamat tersebut terverifikasi. Pada setiap proses masuk ke aplikasi Anda, simpan alamat tersebut dan apakah ID token menyertakan `email_verified`. Setelah refresh, bandingkan kedua alamat:

* **Alamat sama:** Perlakukan seperti saat proses masuk.
* **Alamat berbeda:** Perlakukan alamat baru sebagai belum terverifikasi.

## Pencabutan

Dalam [permintaan pencabutan](https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters#revocation), kirim `token`: proses masuk tidak memiliki profil pengguna, dan respons tokennya tidak memiliki `connection_id`. Klien publik hanya mengirimkan `client_id` dan `token`.

Proses masuk yang menyertakan `offline_access` membuat [koneksi masuk](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-connections) antara orang tersebut dan aplikasi Anda. Untuk mengakhiri koneksi tersebut beserta semua token akses dan refresh token-nya, kirim refresh token terbarunya atau token akses yang menyertainya. Token dari sebelum proses masuk terakhir orang tersebut dengan `offline_access` tidak mengakhiri koneksi. Untuk mengetahui apa yang terjadi selanjutnya, lihat [Tangani koneksi masuk yang berakhir](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-connections#handle-an-ended-connection).

Proses masuk tanpa `offline_access` tidak membuat koneksi. Mengirim token aksesnya hanya mengakhiri token tersebut, dan `revoked_connection_ids` dalam respons kosong.

## Error

[Error protokol](https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters#errors) di Endpoint dan parameter OAuth juga berlaku untuk proses masuk, kecuali yang terkait penagihan. Kasus-kasus berikut berbeda:

| Error | Kapan | Apa yang harus dilakukan |
| ----- | ----- | ----- |
| `access_denied` pada pengalihan | Orang tersebut menolak atau tidak dapat menyetujui permintaan ini. | Jelaskan bahwa proses masuk tidak selesai, dan jangan berasumsi bahwa orang tersebut menolak. Tawarkan cara lain untuk login. |
| Halaman error tanpa pengalihan | Permintaan otorisasi standar memiliki parameter yang hilang atau tidak valid. | Perbaiki permintaan di kode Anda. |
| Halaman error tanpa pengalihan | Permintaan otorisasi standar meminta scope yang tidak diizinkan untuk aplikasi Anda. | Aktifkan scope tersebut dari tab **Permissions** aplikasi, atau jangan memintanya. |
| `invalid_scope` dari endpoint PAR atau token | Scope yang diminta tidak diizinkan untuk aplikasi Anda. | Aktifkan scope tersebut dari tab **Permissions** aplikasi, atau jangan memintanya. |
| `invalid_scope` pada refresh | Refresh meminta scope yang tidak disetujui orang tersebut. | Hilangkan `scope` atau kirim hanya scope yang telah disetujui. |
| `invalid_grant` pada refresh | Refresh token telah kedaluwarsa atau tidak lagi valid. | Minta orang tersebut masuk kembali. |
| `invalid_client` pada refresh | Selain client assertion yang gagal, **Offline access** mungkin dinonaktifkan pada tab **Permissions** aplikasi. | Jika dinonaktifkan, aktifkan kembali **Offline access**. Refresh token yang masih valid akan berfungsi kembali. |
| `unauthorized_client` pada pertukaran kode | **Offline access** dinonaktifkan setelah orang tersebut menyetujui permintaan dengan `offline_access`. | Aktifkan kembali **Offline access**. Penolakan ini tidak menghabiskan kode, jadi kirim kode lagi sebelum kedaluwarsa. |
| `unauthorized_client` pada pertukaran kode | Penyebab lainnya. | Hubungi tim akun Anthropic Anda. |
| `unauthorized_client` dari endpoint pencabutan | Klien publik mengirimkan `connection_id` atau `user_profile_id`. | Kirim `token`. |

Sebagian orang tidak dapat menyetujui permintaan masuk apa pun. Misalnya, seseorang tidak dapat menyetujui jika mereka hanya tergabung dalam organisasi Claude Enterprise dan salah satu organisasi tersebut telah memverifikasi domain email mereka.

## Standar

Alur masuk dan ID token mengikuti [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html), dan dokumen discovery mengikuti [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html). Berikut adalah pengecualian yang diketahui:

* ID token [secara default menggunakan ES256](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#signing-algorithm-and-keys), tetapi default OpenID Connect adalah RS256. Lihat [Verifikasi tanda tangan ID token](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures).
* Aplikasi Anda [tidak dapat mewajibkan proses masuk baru](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#authorization-request-parameters).

[Pushed authorization requests (RFC 9126)](https://www.rfc-editor.org/rfc/rfc9126) bersifat opsional. Untuk standar lainnya, lihat [daftar standar](https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters#standards) di Endpoint dan parameter OAuth.
