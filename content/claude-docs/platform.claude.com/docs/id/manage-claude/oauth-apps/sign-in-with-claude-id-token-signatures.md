---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 6d65df8399a3396b0a6e2ce2628e93d828dc295b4e1404ae775dfd1675a5f010
---

---
title: Verifikasi tanda tangan ID token
url: https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures
description: Periksa bahwa ID token berasal dari Anthropic, dan perbaiki kesalahan algoritma.
---

<Warning>
  Masuk dengan Claude adalah Beta Service: perangkat lunak prarilis yang disediakan berdasarkan perjanjian Anda dengan Anthropic, seperti [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms). Endpoint, parameter, dan perilaku dapat berubah selama masa beta. Perangkat lunak ini mungkin tidak cocok untuk penggunaan produksi.
</Warning>

Anthropic menandatangani setiap ID token dari [sign-in with Claude](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude) agar aplikasi Anda dapat memeriksa bahwa token tersebut asli. “Signature” (tanda tangan) menggunakan salah satu dari dua algoritma, ES256 atau RS256. Anthropic menggunakan ES256 untuk aplikasi Anda hingga Anda mengalihkan aplikasi ke RS256 di Claude Console.

Jika library atau layanan Anda menolak ID token, bandingkan nilai `alg` di header token dengan algoritma yang diharapkannya. Jika keduanya berbeda, atau jika Anda tidak memiliki library, gunakan pendekatan pertama yang sesuai:

* **[Atur library atau layanan Anda ke ES256](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures#signing-algorithm):** Gunakan ini jika library atau layanan Anda mengharapkan RS256 tetapi dapat memverifikasi ES256.
* **[Alihkan aplikasi Anda ke RS256](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures#switch-to-rs256):** Gunakan ini jika library atau layanan Anda tidak dapat memverifikasi ES256.
* **[Verifikasi tanda tangan sendiri](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures#verify-the-signature):** Gunakan ini jika tidak ada library yang memilihkan kunci untuk Anda.

Setelah tanda tangan lolos, [periksa klaim ID token](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#validate-the-id-token).

## Atur library atau layanan Anda ke ES256

Temukan pengaturan algoritma di tabel ini atau di dokumentasi library atau layanan Anda:

| Library atau layanan | Pengaturan |
| ----- | ----- |
| `openid-client` v5 | Atur `id_token_signed_response_alg` ke `ES256` di metadata klien. |
| NextAuth.js v4 | Atur `id_token_signed_response_alg` ke `ES256` di opsi `client` milik provider. |
| Spring Security | Konfigurasikan resolver yang mengembalikan ES256 sebagai algoritma yang diharapkan. Lihat [Advanced Configuration](https://docs.spring.io/spring-security/reference/servlet/oauth2/login/advanced.html) untuk login OAuth 2.0. |
| WorkOS | Di **Advanced settings** koneksi OIDC, atur **ID token signing algorithm** WorkOS ke ES256. Lihat [ID token signing algorithm](https://workos.com/docs/integrations/oidc) di dokumentasi WorkOS. |

## Alihkan aplikasi Anda ke RS256

Peralihan berlaku dalam 2 menit. Hingga saat itu, ID token mungkin menggunakan salah satu algoritma, jadi terima keduanya jika Anda bisa. Library yang hanya menerima salah satunya mungkin menolak sign-in dalam rentang waktu tersebut.

Anda memerlukan peran Admin di organisasi Claude Console Anda. Buka aplikasi Anda dari halaman [OAuth apps](https://platform.claude.com/customers/oauth-apps). Di tab **Settings**, atur **ID token signing algorithm** ke **RS256** dan klik **Save changes**.

Hanya peralihan ini yang mengubah cara Anthropic menandatangani ID token Anda. Pengaturan di library atau layanan Anda hanya mengubah apa yang diterimanya.

Peralihan ini berlaku untuk sign-in dan refresh. Peralihan ini tidak mengubah `sub` atau mencabut refresh token. Untuk beralih kembali, atur **ID token signing algorithm** ke **ES256**.

## Verifikasi tanda tangan sendiri

Header ID token menyebutkan algoritma (`alg`) dan kunci (`kid`) yang menandatanganinya. Untuk jenis kunci, lihat [Signing algorithm and keys](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#signing-algorithm-and-keys). Untuk memverifikasi tanda tangan, ikuti langkah-langkah berikut:

1. Ambil kunci dari `jwks_uri` di [dokumen discovery](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#discovery-document-values).
2. Periksa bahwa `alg` adalah **ID token signing algorithm** di tab **Settings** aplikasi Anda di Claude Console. Tolak yang lain. Selama [peralihan algoritma](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures#switch-to-rs256), terima ES256 dan RS256.
3. Pilih kunci yang `kid` dan `alg`-nya cocok dengan header.
4. Jika tidak ada kunci yang cocok, ambil kunci lagi karena kunci tersebut dirotasi.
5. Jika masih tidak ada yang cocok, tolak ID token tersebut.
6. Verifikasi tanda tangan dengan kunci tersebut, menggunakan library kriptografi untuk bahasa pemrograman Anda.
