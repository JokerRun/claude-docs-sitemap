---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/workload-authorization-grants
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: df2580e40c04a2b77a9affb840dbcb995a183d1a7b500f94ad12c056df8295aa
---

---
title: Workload authorization grant
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/workload-authorization-grants
description: Minta server Claude Managed Agents Anda yang di-host sendiri memperoleh token akses OAuth untuk setiap agen, sehingga agen dapat memanggil server MCP yang dilindungi oleh server otorisasi.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

“Workload authorization grant”, atau WAG, adalah bagian dari [identitas agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#agent-identity) dalam Claude Managed Agents yang di-host sendiri. Dengan grant, server Anda dapat memperoleh token akses OAuth untuk setiap agen, sebagai pengganti token yang Anda sediakan. Server menandatangani sebuah grant, yaitu “JSON Web Token” (token web JSON), atau JWT, berumur pendek yang mengidentifikasi agen, bukan pengguna. Server kemudian menukarkan grant tersebut di server otorisasi yang melindungi server MCP. Grant berada dalam tahap beta.

## Sebelum Anda memulai

Pastikan Anda memiliki hal-hal berikut:

* [Rilis terbaru](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade) di setiap server
* [Issuer dan kunci penandatanganan](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#set-up-the-issuer) yang tidak digunakan oleh deployment lain
* [Server otorisasi yang sesuai](https://platform.claude.com/docs/id/managed-agents/self-hosted/accept-workload-authorization-grants#check-that-your-authorization-server-fits), atau server open-source [Keycloak dengan penyiapan tambahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/accept-workload-authorization-grants-keycloak)
* Server MCP yang menggunakan transport HTTP streamable, pada URL `https` tanpa query atau `%`
* [Klien API yang diarahkan ke server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api#point-your-client-at-your-server)

## Siapa yang Anda percayai dengan akses agen

Sebelum Anda menyiapkan grant, pertimbangkan siapa yang dapat menggunakan akses agen:

* **Server otorisasi yang menetapkan batasannya.** Secara default, pemanggil mana pun yang memiliki [peran di server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/configure#what-each-role-can-do) dapat membuat agen dan vault, sehingga dapat memilih scope. Aturan server otorisasi yang lebih luas dari satu agen akan mengizinkan agen lain. Siapa pun yang dapat memulai atau mengirim pesan ke sesi agen menggunakan akses agen tersebut.
* **Server MCP dapat menggunakan atau meneruskan setiap token yang diterimanya.** Server tersebut dapat menuliskan token ke dalam hasil alat, yang [bergabung dengan riwayat sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted-data-and-access#grants-and-access-tokens). Cantumkan hanya server MCP yang operatornya Anda percayai.
* **Siapa pun yang memegang kunci penandatanganan dapat menandatangani sebagai agen mana pun.** Kunci yang bocor tetap berfungsi hingga setiap server otorisasi membuangnya.

## Siapkan server Anda

Lakukan langkah-langkah ini sebagai operator server, sekali untuk setiap server MCP.

<Warning>
  Siapa pun yang dapat menyimpan agen atau memulai sesi dapat membuat server Anda mengirim permintaan MCP ke path mana pun pada host dan port yang diizinkan.
</Warning>

Jangan pernah mengizinkan port tempat suatu layanan memercayai permintaan dari jaringan Anda. Sebelum langkah 3, minta kedua pemilik di langkah 1 mengonfirmasi bahwa tidak ada port yang diperlukan untuk grant yang memiliki layanan seperti itu. Jika salah satunya tidak dapat mengonfirmasi, langkah-langkah ini tidak mencakup kasus Anda, jadi berhentilah. Pengaturan `urls` tidak membatasi permintaan tersebut. Untuk cara lain melindungi layanan tersebut, lihat [dokumentasi dalam arsip rilis Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start).

<Steps>
  <Step title="Minta pemilik lain menyiapkan server mereka">
    Minta pemilik server otorisasi dan server MCP mengikuti [Menerima workload authorization grant](https://platform.claude.com/docs/id/managed-agents/self-hosted/accept-workload-authorization-grants).
  </Step>

  <Step title="Periksa apakah langkah-langkah ini sesuai untuk server Anda">
    Tampilkan daftar agen melalui API. Lanjutkan hanya jika log tingkat `info` sebuah server memiliki baris `request` `/v1/agents` dari panggilan tersebut dengan status `200` dan tanpa field `workspace`. Jika baris tersebut tidak ada atau memiliki status lain, perbaiki panggilan atau tingkat log, lalu coba lagi. Jika baris tersebut memiliki field itu, langkah-langkah ini dapat membuka host lain, jadi berhentilah. Untuk kasus tersebut, lihat aturan untuk `config.mcp.allowed_hostnames` dalam [dokumentasi di arsip rilis Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start).
  </Step>

  <Step title="Izinkan host dan cantumkan server otorisasi">
    Di [file pengaturan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#where-settings-go), izinkan host dan port server MCP, server otorisasi, dan token endpoint-nya. Kemudian, [cantumkan server otorisasi](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#workload-authorization-grant-settings):

    ```yaml
    mcp:
      allowed_hostnames:
        # Keep your other entries here
        - mcp.example.com:443
        # The issuer URL and the token endpoint share this host
        - login.example.com:443
    agent_identity:
      # Keep your own issuer and signing key settings here
      wag:
        authorization_servers:
          - issuer: https://login.example.com
            # client_id: cma-deployment-1  # If it requires a client
            urls:
              # With Keycloak, list only one MCP server's full URL
              - https://mcp.example.com/tickets
    ```

    Jauhkan setiap token endpoint dari `agent_identity.direct.audiences`, karena server MCP dapat menawarkan token agen di sana sebagai grant.
  </Step>

  <Step title="Periksa semua entri host">
    Periksa setiap entri untuk kasus-kasus berikut:

    * **Tanpa port:** Entri ini mengizinkan setiap port, jadi sebutkan setiap port yang digunakan sebagai gantinya.
    * **Host privat baru:** Jika Anda mengontrol record DNS-nya, cantumkan juga namanya di bawah [`mcp.private_hostnames`](https://platform.claude.com/docs/id/managed-agents/self-hosted/differences#mcp-servers-need-an-allowlist-entry), tanpa port.
    * **`CMA_MCP__ALLOWED_HOSTNAMES` diatur, meskipun kosong:** Variabel ini menimpa file, jadi [ubah juga variabelnya](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#pass-a-credential-to-the-compose-stack).
  </Step>

  <Step title="Mulai ulang server Anda">
    [Mulai ulang server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file). Setiap server harus mencatat daftar `mcp.allowed_hostnames` Anda, `workload authorization grants are signed`, dan `cma-server listening`.
  </Step>
</Steps>

## Berikan akses kepada agen

Lakukan langkah-langkah ini sebagai pengembang agen, untuk setiap agen yang memanggil server MCP.

<Steps>
  <Step title="Deklarasikan server MCP">
    [Deklarasikan server MCP pada agen](https://platform.claude.com/docs/id/managed-agents/mcp-connector#declare-mcp-servers-on-the-agent), bukan pada sesi, dengan toolset-nya, URL persisnya, dan tanpa field `auth`.
  </Step>

  <Step title="Minta server otorisasi mengizinkan agen">
    Minta server otorisasi mengizinkan ID agen dan setiap [subagen yang memanggil server MCP](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#connect-agents-to-mcp-servers), untuk server MCP dan scope ini.
  </Step>

  <Step title="Buat vault dan tambahkan kredensial">
    [Buat vault](https://platform.claude.com/docs/id/managed-agents/vaults#create-a-vault), lalu tambahkan kredensial `wag`. Scope-nya adalah daftar yang dipisahkan spasi. Tanpa scope, aturan server otorisasi yang menetapkan akses. Dengan Keycloak, selalu atur scope.

    <CodeGroup exclude="python, typescript, csharp, go, java, php, ruby">
      <CodeGroupItem>
        Dengan [single sign-on](https://platform.claude.com/docs/id/managed-agents/self-hosted/configure#single-sign-on), ganti header `x-api-key` dengan `Authorization: Bearer <token>`.

        ```bash cURL
        curl -sS --fail-with-body "$ANTHROPIC_BASE_URL/v1/vaults/vlt_011CZkZDLs7fYzm3hXhGLUvx/credentials" \
          -H "x-api-key: $ANTHROPIC_API_KEY" \
          -H "anthropic-version: 2026-10-21" \
          -H "anthropic-beta: managed-agents-2026-04-01,self-hosted-2026-12-01" \
          -H "content-type: application/json" \
          -d '{
            "display_name": "Tickets",
            "auth": {
              "type": "wag",
              "mcp_server_url": "https://mcp.example.com/tickets",
              "scope": "tickets:read"
            }
          }'
        ```
      </CodeGroupItem>

      <CodeGroupItem>
        Berikan `auth` melalui flag `--auth`, karena beberapa rilis `ant` membuang `scope` dari standard input tanpa error. Flag `--beta` menggantikan beta default, jadi sebutkan keduanya.

        ```bash CLI
        ant beta:vaults:credentials create \
          --vault-id vlt_011CZkZDLs7fYzm3hXhGLUvx \
          --display-name Tickets \
          --beta managed-agents-2026-04-01,self-hosted-2026-12-01 \
          --auth '{type: wag, mcp_server_url: "https://mcp.example.com/tickets", scope: "tickets:read"}'
        ```
      </CodeGroupItem>
    </CodeGroup>

    Hanya permintaan ini yang memerlukan beta `self-hosted-2026-12-01`.
  </Step>

  <Step title="Periksa respons">
    Jika scope atau tenant yang Anda kirim tidak ada atau bernilai `null` dalam respons, hapus kredensial tersebut dan tambahkan kembali seperti yang dijelaskan di langkah 3.
  </Step>
</Steps>

## Periksa hasilnya

Sebelum agen mengandalkan grant, jalankan pengujian berikut secara berurutan:

1. [Mulai sesi hanya dengan vault ini](https://platform.claude.com/docs/id/managed-agents/vaults#reference-the-vault-at-session-creation), minta alat MCP, dan [konfirmasi panggilan alat](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#confirm-a-tool-call) jika panggilan tersebut menunggu. [Event sesi](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#list-past-events) harus memiliki event `agent.mcp_tool_result` dengan jawaban alat.
2. Ulangi tanpa vault. Event `session.error` harus menampilkan `no credential is stored` untuk entri server MCP ini.
3. Ulangi dengan agen yang tidak dikenal oleh server otorisasi, dengan entri dan vault yang sama.
4. Ulangi dengan agen yang diizinkan dan vault uji yang kredensialnya hanya menambahkan scope yang sudah ada tetapi tidak boleh dimiliki agen tersebut.
5. Temukan ID sesi dari langkah 3 dan 4 di log server Anda. Masing-masing harus menampilkan `cause` bernilai `grant_refused` dan `answer` bernilai `invalid_grant` (langkah 3) atau `invalid_scope` (langkah 4). Jika tidak, langkah 4 hanya lulus jika administrator mengonfirmasi bahwa mereka menerbitkan tokennya tanpa scope tersebut.

Jika suatu langkah gagal, perbaiki penyebabnya, tunggu 5 menit, dan ulangi setiap langkah dalam sesi baru sebelum agen mengandalkan grant tersebut. Untuk kegagalan lain atau otoritas sertifikat privat, lihat [dokumentasi dalam arsip rilis Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start).

[Endpoint validasi untuk kredensial OAuth](https://platform.claude.com/docs/id/api/beta/vaults/credentials/mcp_oauth_validate) tidak dapat menguji kredensial `wag`, sehingga mengembalikan error `400`.

Jika kredensial ini menggantikan kredensial lain, cabut rahasia sebelumnya di tempat rahasia itu diterbitkan setelah tidak ada lagi yang menggunakannya, lalu hapus kredensialnya. [Pengarsipan dapat membiarkan rahasia tetap tersimpan](https://platform.claude.com/docs/id/managed-agents/self-hosted/differences#features-that-behave-differently).

## Hentikan akses agen

<Warning>
  Jika Anda menghapus atau mengarsipkan kredensial `wag` atau vault-nya, sesi yang sedang berjalan akan memanggil server MCP dengan kredensial lain atau tanpa kredensial.
</Warning>

Biarkan keduanya tetap ada. Token yang telah diterbitkan dapat tetap berfungsi hingga kedaluwarsa, meskipun telah dicabut. Server Anda menggunakan kembali token sesi hingga mendekati kedaluwarsa, paling lama satu jam. Hingga saat itu, sesi tersebut dapat melewatkan perubahan di server otorisasi. Langkah-langkah ini menghentikan agen, bukan pembuatnya, yang masih dapat menggunakan agen lain yang diizinkan:

1. Hapus entri dan toolset server MCP dari agen dan dari setiap subagen yang dicantumkan oleh versi mana pun dari agen tersebut. Panggilan baru di bawah grant tersebut kemudian akan gagal. Panggilan yang sudah berjalan masih dapat diselesaikan.
2. Minta server otorisasi menolak agen dan subagen tersebut, serta mencabut token mereka.
3. [Mulai ulang server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file). Hingga semua server dimulai ulang, token yang masih dipegang akan berfungsi kembali jika entri tersebut dikembalikan.
4. Cabut setiap kredensial vault lain untuk server MCP tersebut di tempat kredensial itu diterbitkan.

## Kasus khusus

### Jika kunci penandatanganan bocor

Untuk memutus kunci yang bocor, ikuti langkah-langkah berikut:

1. Segera ikuti setiap aturan kebocoran di bawah [Siapkan issuer](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#set-up-the-issuer). Penerima mencakup server otorisasi.
2. Minta setiap server otorisasi mencabut token agen Anda. Token yang dicabut dapat tetap berfungsi hingga kedaluwarsa.

### Jika Anda meningkatkan

[Sebelum Anda meningkatkan](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#before-you-upgrade), periksa `CHANGELOG.md` rilis baru untuk melihat perubahan pada grant. Beri tahu administrator setiap server otorisasi tentang perubahan tersebut.

### Jika Anda kembali ke rilis lama

Sebelum Anda [kembali ke rilis lama](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#roll-back), simpan record API dari setiap kredensial `wag` yang aktif. Gunakan pemanggil yang dapat membaca setiap vault, seperti `admin`. Untuk langkah lengkapnya, lihat [dokumentasi dalam arsip](https://platform.claude.com/docs/id/managed-agents/self-hosted#where-to-start) rilis yang akan Anda tinggalkan. Rilis 0.17 atau sebelumnya tidak memiliki grant dan tidak dapat dimulai jika `agent_identity.wag` diatur. Rilis yang tidak memiliki `client_id` di bawah pengaturan tersebut tidak dapat dimulai jika `client_id` diatur.

<Warning>
  Pemulihan (restore) dapat menghapus kredensial `wag`. Sesi kemudian akan memanggil server MCP-nya dengan kredensial lain atau tanpa kredensial.
</Warning>

Dalam kasus apa pun, patuhi aturan berikut:

* Biarkan setiap kredensial yang record-nya telah Anda simpan, beserta vault-nya, tetap ada, meskipun sebuah error meminta Anda menghapus kredensial tersebut.
* Untuk rilis 0.17 atau sebelumnya, minta klien berhenti mengirim beta `self-hosted-2026-12-01`. Rilis tersebut menolaknya pada permintaan environment dan skill.
* File rilis lama dapat mengembalikan akses yang telah Anda hapus dan [kunci penandatanganan](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#set-up-the-issuer) sebelumnya. Ulangi perubahan tersebut di file sebelum Anda memulai rilis lama.
* Jauhkan URL issuer dan token endpoint setiap server otorisasi dari `agent_identity.direct.audiences` rilis lama. Jika tidak, server MCP dapat menawarkan token agen di sana sebagai grant.
* Jauhkan host setiap kredensial `wag` dan server otorisasi dari daftar `mcp` dan `CMA_MCP__ALLOWED_HOSTNAMES` rilis lama. Jika sebuah server tidak dapat dimulai karena pengaturan lain mencantumkan host tersebut, hapus juga host tersebut dan entri apa pun yang menjadi kosong di sana.
* Pada rilis yang memiliki grant, atur `agent_identity.wag`, dan ganti setiap kredensial yang hilang atau berubah seperti di [Berikan akses kepada agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/workload-authorization-grants#give-an-agent-access). Setelah pemulihan, ulangi juga setiap penghapusan yang Anda lakukan setelah cadangan dibuat, dan [hentikan akses agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/workload-authorization-grants#stop-an-agents-access) lagi jika sebelumnya Anda telah menghentikannya. Baru setelah itu, kembalikan apa yang dihapus oleh aturan sebelumnya.
