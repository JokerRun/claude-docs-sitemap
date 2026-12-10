---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/accept-workload-authorization-grants-keycloak
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: 45289fd3562bf0e448e79fd58cc86a60e45dcca3e369b5b0b9cca30a660a8805
---

---
title: Menyiapkan Keycloak untuk workload authorization grant
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/accept-workload-authorization-grants-keycloak
description: Siapkan realm Keycloak sebagai server otorisasi untuk grant yang ditandatangani oleh deployment Claude Managed Agents yang di-host sendiri.
---

[Keycloak](https://www.keycloak.org) adalah server manajemen identitas dan akses open-source yang dapat Anda jalankan sebagai server otorisasi. Keycloak dapat [menerima workload authorization grant](https://platform.claude.com/docs/id/managed-agents/self-hosted/accept-workload-authorization-grants) dari deployment [Claude Managed Agents yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted), tetapi Keycloak tidak memeriksa `typ`, `agent_id`, atau `resource`. Langkah-langkah ini menggantikan pemeriksaan tersebut, jadi jangan lewati satu pun.

Sebagai administrator Keycloak, siapkan realm satu kali, lalu tambahkan scope dan agennya. Ulangi langkah-langkah tersebut untuk setiap scope atau agen baru. Pertahankan setiap nilai default yang tidak diubah oleh langkah-langkah di halaman ini.

## Sebelum Anda memulai

Pastikan Anda memiliki hal-hal berikut:

* Keycloak pada URL `https` tanpa redirect
* Jam pada Keycloak dan server deployment yang selisihnya kurang dari 30 detik
* URL issuer deployment dan file set kuncinya
* URL persis server MCP dan nama-nama scope-nya

## Menyiapkan realm

Lakukan langkah-langkah ini satu kali untuk setiap server MCP. Server MCP atau deployment lain memerlukan realm-nya sendiri.

<Warning>
  Dalam realm bersama, satu server MCP dapat memperoleh token yang diterima oleh server lain.
</Warning>

<Steps>
  <Step title="Buat realm">
    Sebagai pengganti pemeriksaan `resource`, buat realm hanya untuk agen-agen dari satu deployment dan satu server MCP dengan satu tenant.
  </Step>

  <Step title="Tambahkan identity provider">
    Tambahkan deployment sebagai identity provider **JWT Authorization Grant**, dengan URL issuer-nya. Matikan **Use JWKS URL**, dan tempelkan set kunci ke **Validating public key**.
  </Step>

  <Step title="Tambahkan client deployment">
    Tambahkan client yang ID-nya bukan URL issuer deployment, dengan **Client authentication** aktif dan **JWT Authorization Grant** sebagai satu-satunya flow. Izinkan provider yang telah Anda tambahkan, dan ubah tab-tab berikut:

    * **Credentials:** Pilih **Signed JWT**.
    * **Keys:** Impor set kunci sebagai **JSON Web Key Set**.
    * **Client scopes:** Hapus semua kecuali `basic`. Halaman kedua daftar tersebut memiliki dua lagi yang harus dihapus, `roles` dan `web-origins`. Pada dedicated scope, matikan **Full scope allowed**.
    * **Advanced:** Tambahkan **Custom audience mapping** dari provider ke URL issuer realm, misalnya `https://keycloak.example.com/realms/tickets`.
  </Step>

  <Step title="Wajibkan klaim platform">
    Sebagai pengganti pemeriksaan `typ`, wajibkan klaim `platform`, yang hanya dibawa oleh grant. Tambahkan client profile yang executor `jwt-claim-enforcer`-nya membatasinya ke `managed_agents`. Terapkan profile tersebut dengan client policy yang kondisi `identity-provider-alias`-nya mencantumkan provider tersebut.
  </Step>

  <Step title="Tambahkan client introspeksi, jika Anda memerlukannya">
    Jika server MCP melakukan introspeksi token, tambahkan client kedua dengan **Client authentication** aktif dan **Standard Token Exchange** nonaktif.
  </Step>

  <Step title="Beri tahu operator deployment">
    Ikuti langkah 7 dari [Percayai deployment](https://platform.claude.com/docs/id/managed-agents/self-hosted/accept-workload-authorization-grants#trust-the-deployment). Minta operator mencantumkan hanya URL lengkap server MCP ini untuk realm tersebut, tanpa server lain di bawah path-nya.
  </Step>

  <Step title="Minta pemilik menyiapkan server MCP">
    Minta pemilik server MCP mengikuti [Siapkan server MCP](https://platform.claude.com/docs/id/managed-agents/self-hosted/accept-workload-authorization-grants#set-up-the-mcp-server). Agen yang tidak memiliki role tetap mendapatkan token, yang hanya dihentikan oleh pemeriksaan audience dan scope.
  </Step>
</Steps>

## Menambahkan scope

Lakukan langkah-langkah ini untuk setiap scope server MCP, dan sekali lagi untuk setiap scope baru.

<Steps>
  <Step title="Tambahkan role">
    Tambahkan realm role yang tidak memuat role lain. Jangan masukkan ke default roles maupun ke grup mana pun.
  </Step>

  <Step title="Tambahkan client scope">
    Tambahkan client scope dengan nama scope tersebut, dan ubah tab-tab berikut:

    * **Settings:** Aktifkan **Include in token scope**.
    * **Mappers:** Tambahkan mapper **Audience** dengan URL server MCP pada **Included Custom Audience**. Jika Anda memiliki client introspeksi, tambahkan mapper **Audience** kedua dengan client tersebut pada **Included Client Audience**.
    * **Scope:** Tetapkan role tersebut. Scope tanpa role akan diberikan ke setiap agen.
  </Step>

  <Step title="Tambahkan scope ke client deployment">
    Tambahkan client scope ke client deployment sebagai opsional.
  </Step>

  <Step title="Berikan scope baru ke agen-agennya">
    Lewati langkah ini selama penyiapan pertama. Untuk setiap scope yang Anda tambahkan kemudian, tetapkan role tersebut ke user mana pun yang sudah dimiliki agen-agennya. Kemudian, jalankan [pengujian penghapusan role](https://platform.claude.com/docs/id/managed-agents/self-hosted/accept-workload-authorization-grants-keycloak#check-the-result).
  </Step>
</Steps>

## Menambahkan agen

Sebagai pengganti pemeriksaan `agent_id`, setiap agen dan subagen memiliki user-nya sendiri. Lakukan langkah-langkah ini untuk setiap agen dan subagen yang sudah ada, dengan ID dan scope-nya dari operator. Setelah operator [menyiapkan server mereka](https://platform.claude.com/docs/id/managed-agents/self-hosted/workload-authorization-grants#set-up-your-server), ulangi langkah-langkah tersebut untuk setiap agen dan subagen baru. Sampai saat itu, deployment dapat menolak menyimpan agen yang menyebutkan server MCP tersebut.

<Steps>
  <Step title="Tambahkan user">
    Tambahkan user tanpa grup.
  </Step>

  <Step title="Tetapkan role-nya">
    Pada tab **Role mapping**, tetapkan hanya role dari scope agen tersebut. Role `default-roles-` yang ditambahkan Keycloak boleh tetap ada.
  </Step>

  <Step title="Tautkan user ke agen">
    Pada tab **Identity provider links**, tautkan provider, dengan ID agen sebagai **Username** dan `sub` grant sebagai **User ID**. `sub` adalah URL issuer deployment dengan `wimse` menggantikan `https`, lalu `/issuers/default/agent/` dan ID agen. Jika operator memberi Anda ID tenant untuk agen tersebut, gunakan ID itu sebagai pengganti `default`.
  </Step>
</Steps>

## Memeriksa hasilnya

Sebelum digunakan, jalankan [pengujian untuk menerima grant](https://platform.claude.com/docs/id/managed-agents/self-hosted/accept-workload-authorization-grants#check-the-result), termasuk pengujian milik operator. Dalam pengujian scope operator, scope yang ditambahkan adalah `roles`, dan harus mendapatkan `invalid_scope`. Perubahan URL dalam tabel mencakup pengujian dengan audience lain.

Siapa pun yang dapat memulai sesi agen uji memiliki setiap scope, jadi hapus user agen uji tersebut setelah pengujian apa pun. Untuk menambahkannya, ikuti [Menambahkan agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/accept-workload-authorization-grants-keycloak#add-an-agent) dengan role dari setiap scope.

Untuk setiap baris, lakukan perubahan, minta agen tersebut memanggil alat, lalu batalkan perubahan. Setelah setiap pembatalan, panggilan yang sama harus berhasil. Setiap panggilan memerlukan sesi baru dan kredensial vault dengan setiap scope.

| Perubahan | Log deployment sesi harus memuat |
| ----- | ----- |
| Untuk setiap role, hapus hanya role tersebut dari user, dan panggil alat yang memerlukannya | `did not accept` |
| Ubah URL server MCP pada mapper setiap scope | `did not accept` |
| Ubah nilai **Custom audience mapping** | `answer` berupa `invalid_grant` |
| Ganti nama klaim executor dengan nama yang tidak dimiliki grant, misalnya `platform_test` | `answer` berupa `invalid_request` |

Jika panggilan yang seharusnya berhasil mendapatkan `answer` berupa `invalid_client` atau `invalid_grant`, penyebabnya bisa jadi jam. Jika suatu pengujian gagal, perbaiki pemeriksaan tersebut dan ulangi setiap pengujian. Ulangi juga pengujian tersebut setelah setiap peningkatan, saat tidak ada agen yang bekerja, karena setiap perubahan kecuali penghapusan role dapat menghentikan agen mana pun.

## Menangani perubahan lain

Tangani setiap perubahan sebagai berikut:

* **Perubahan pada role:** Ulangi pengujian penghapusan role.
* **Set kunci baru:** Segera ganti set tersebut di provider dan client deployment. Kemudian, klik **Save** pada tab **Settings** client tersebut, atau kunci yang telah dihapus dapat tetap berfungsi.
* **`sub` atau `platform` baru:** Grant akan gagal sampai Anda memperbarui tautan atau profile, jadi minta operator memberi tahu Anda [sebelum peningkatan](https://platform.claude.com/docs/id/managed-agents/self-hosted/workload-authorization-grants#if-you-upgrade).
* **Agen harus dihentikan:** Nonaktifkan setiap user yang disebutkan oleh operator. Token yang telah diterbitkan dapat tetap berfungsi selama 5 menit lagi, kecuali server MCP melakukan introspeksi setiap kali.
