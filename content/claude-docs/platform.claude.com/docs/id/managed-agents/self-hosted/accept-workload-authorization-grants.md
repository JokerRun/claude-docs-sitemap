---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/accept-workload-authorization-grants
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 9952a2d8d5585daf057770567cef145413ecb2d11fccef73b949d202b665452f
---

---
title: Menerima workload authorization grant
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/accept-workload-authorization-grants
description: Siapkan server otorisasi OAuth dan server MCP untuk grant yang ditandatangani oleh deployment Claude Managed Agents yang di-host sendiri.
---

Siapkan server otorisasi dan server MCP Anda untuk [workload authorization grant](https://platform.claude.com/docs/id/managed-agents/self-hosted/workload-authorization-grants) yang ditukarkan oleh deployment [Claude Managed Agents yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted) dengan token akses.

## Periksa apakah server otorisasi Anda sesuai

Grant tersebut adalah “JSON Web Token” (token web JSON), atau JWT, yang dikirim dengan tipe grant JWT bearer ([RFC 7523](https://www.rfc-editor.org/rfc/rfc7523)) beserta parameter `resource` dan `scope`. Nilai `typ`-nya mengikuti spesifikasi draf [Workload Authorization Grant](https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/).

Pengguna deployment membuat agen serta memilih server MCP, scope, dan tenant (`aud_tenant`), jadi lakukan setiap pemeriksaan pada setiap permintaan:

* Tanda tangannya adalah `RS256`, `ES256`, `ES384`, atau `ES512` di bawah set kunci yang Anda percayai untuk `iss`.
* Header `typ` pada grant adalah `oauth-wag+jwt`, `aud` berisi URL issuer Anda, `exp` belum lewat, dan `jti` masih baru.
* Klaim `iss` dan `agent_id` bersama-sama menyebutkan agen yang telah didaftarkan untuk Anda oleh operator deployment. Jangan berpatokan pada `sub`, yang dapat berubah, atau pada klaim yang digunakan bersama oleh beberapa agen.
* Agen tersebut boleh menggunakan server MCP di `resource`.
* Agen tersebut boleh memiliki apa yang diminta oleh parameter `scope`, atau nilai default Anda jika parameter tersebut tidak ada.

Jika Anda tidak dapat melakukan salah satu pemeriksaan, atau jika Anda atau server MCP melayani beberapa tenant, jangan terima grant. Untuk kasus-kasus tersebut, mintalah operator untuk terlebih dahulu menghubungi tim akun Anthropic mereka.

Satu-satunya pengecualian adalah Keycloak, server otorisasi “open-source” (sumber terbuka) yang tidak memiliki pemeriksaan `typ`, `agent_id`, dan `resource`. [Menyiapkan Keycloak untuk workload authorization grant](https://platform.claude.com/docs/id/managed-agents/self-hosted/accept-workload-authorization-grants-keycloak) menutupi kekurangan tersebut dan menggantikan langkah 1 sampai 6 di bagian berikutnya.

## Percayai deployment

Sebagai administrator server otorisasi, ikuti langkah-langkah berikut:

1. Dari operator, dapatkan URL issuer deployment dan set kunci di `jwks_uri`-nya.
2. Percayai keduanya untuk grant. Simpan set kunci yang diambil selama paling lama 5 menit. Segera ganti set kunci yang ditempelkan dengan setiap set baru yang lengkap, termasuk di klien terdaftar mana pun.
3. Terbitkan bearer token berumur pendek dan jangan terbitkan refresh token. Berikan kepada setiap token sebuah audience yang hanya diterima oleh server MCP di `resource`.
4. Jika Anda juga menerbitkan token single sign-on deployment, dapatkan `audiences` dari entri `auth.issuers`-nya, dan jauhkan audience tersebut dari token agen. Jika tidak, server MCP dapat memanggil API deployment.
5. Sajikan metadata [RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) atau OpenID Connect tanpa redirect. Metadata tersebut memerlukan `issuer` yang persis, tipe grant di `grant_types_supported`, dan `token_endpoint` `https` tanpa query. Token endpoint pada alamat privat harus memiliki host yang sama dengan URL issuer Anda.
6. Jika Anda mewajibkan klien, daftarkan satu klien dengan `private_key_jwt` di bawah set kunci tersebut dan ID yang berbeda dari URL issuer deployment. `aud` pada assertion-nya adalah URL issuer Anda, dan `exp`-nya adalah 150 detik setelah `iat`-nya. Izinkan hanya tipe grant ini, dan terima setiap `jti` hanya sekali.
7. Berikan kepada operator URL issuer, token endpoint, nama scope, dan client ID apa pun milik Anda secara persis. Beri tahu apakah ada layanan pada port tersebut atau port server MCP, seperti admin API, yang memercayai jaringan deployment.

## Siapkan server MCP

Sebagai pemilik server MCP, ikuti langkah-langkah berikut:

1. Sajikan metadata [RFC 9728](https://www.rfc-editor.org/rfc/rfc9728) di alamat well-known, dan di alamat `resource_metadata` mana pun dalam `401` Anda, tanpa redirect. Atur `resource` ke URL yang dipanggil agen, dan tambahkan URL issuer server otorisasi yang persis ke `authorization_servers`.
2. Sebelum Anda menindaklanjuti sebuah permintaan, verifikasi atau introspeksi tokennya. Periksa issuer, masa berlaku, scope, dan audience-nya.
3. Jawab dengan `401` untuk token yang tidak ada atau tidak valid, dan `403` untuk scope yang tidak ada. Namun, setelah sebuah alat mulai berjalan, laporkan kegagalan apa pun sebagai error alat. Jika tidak, deployment dapat mengirim ulang permintaan tersebut, dan alat tersebut berjalan dua kali.
4. Jauhkan token dari hasil dan deskripsi alat.

## Periksa hasilnya

[Pengujian operator](https://platform.claude.com/docs/id/managed-agents/self-hosted/workload-authorization-grants#check-the-result) hanya mencoba pemeriksaan `agent_id` dan `scope` Anda, dan mengharapkan `invalid_grant` dan `invalid_scope`. Konfirmasikan pemeriksaan yang tidak diuji dalam konfigurasi Anda. Grant atau client assertion yang ditandatangani sendiri harus gagal pada tanda tangannya. Kirimkan ke server MCP token yang berfungsi dengan dua huruf di dekat ujungnya ditukar, lalu token valid untuk audience lain. Masing-masing harus mendapatkan `401`.
