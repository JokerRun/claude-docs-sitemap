---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/authentication
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: f1e7d210b00abf44745c768783ecba8b97961642eca5d150c097e7e6f9427575
---

---
title: Autentikasi
url: https://platform.claude.com/docs/id/manage-claude/authentication
description: "Pilih cara kode Anda melakukan autentikasi untuk memanggil Claude: masuk melalui CLI, Workload Identity Federation, App Attest, atau kunci API pengembang."
---

Setiap permintaan ke Claude API membawa kredensial, yang memberi tahu API siapa yang memanggil, seperti Anda atau “service account” (akun layanan) di organisasi Anda. Halaman ini membantu Anda memilih kredensial yang digunakan kode Anda untuk memanggil Claude, misalnya untuk mengirim pesan. Metode di halaman ini ditujukan untuk akun dan organisasi di Claude Console (`platform.claude.com`).

Untuk mengelola organisasi, seperti mengundang anggota atau membaca penggunaan, lihat [Kunci dan token Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api-keys).

## Pilih jalur Anda

Pilih berdasarkan tempat kode Anda berjalan:

<CardGroup cols={2}>
  <Card title="Masuk melalui CLI" image="https://platform.claude.com/docs/images/authentication/cli-sign-in.svg" imageHeight={32} href="https://platform.claude.com/docs/id/manage-claude/authentication#sign-in-with-the-cli">
    Di komputer Anda sendiri, saat Anda bekerja

    Dibatasi cakupannya ke satu workspace, sebagai Anda
  </Card>

  <Card title="Workload Identity Federation" image="https://platform.claude.com/docs/images/authentication/workload-identity-federation.svg" imageHeight={32} href="https://platform.claude.com/docs/id/manage-claude/workload-identity-federation">
    Di CI atau di server atau klaster yang memiliki penyedia identitas

    Dibatasi cakupannya ke satu workspace, sebagai akun layanan
  </Card>

  <Card title="App Attest" image="https://platform.claude.com/docs/images/authentication/app-attest.svg" imageHeight={32} href="https://platform.claude.com/docs/id/manage-claude/app-attest">
    Di aplikasi iOS atau macOS

    Menjangkau Messages dan penghitungan token di satu workspace
  </Card>

  <Card title="Kunci API pengembang" image="https://platform.claude.com/docs/images/authentication/developer-api-key.svg" imageHeight={32} href="https://platform.claude.com/docs/id/manage-claude/api-keys">
    Di server tanpa penyedia identitas atau di alat yang meminta kunci

    Menjangkau satu workspace atau beberapa
  </Card>
</CardGroup>

Masuk melalui CLI, Workload Identity Federation, dan App Attest memberikan kode Anda token akses berumur pendek untuk satu workspace di organisasi Anda (lihat [Workspace](https://platform.claude.com/docs/id/manage-claude/workspaces)). Tidak ada kunci yang perlu dibuat, disalin, atau dirotasi.

Dengan Workload Identity Federation, kode Anda bertindak sebagai akun layanan: identitas bernama di organisasi Anda yang bukan seseorang. Untuk informasi lebih lanjut, lihat [Akun layanan](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#service-accounts) di halaman Workload Identity Federation.

Untuk aplikasi web, lihat [Aplikasi berbasis browser](https://platform.claude.com/docs/id/manage-claude/authentication#browser-based-applications) di halaman ini.

Di platform cloud, gunakan kredensial platform tersebut:

* [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws)
* [Claude Models on Google Cloud](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/overview)
* [Claude di Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)
* [Claude di Amazon Bedrock (`bedrock-mantle`)](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock), untuk Messages API di `/anthropic/v1/messages`
* [Claude di Amazon Bedrock (`bedrock-runtime`)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy), untuk API `InvokeModel` dan `Converse` serta untuk klien SDK seperti `AnthropicBedrock`

## Masuk melalui CLI

Di komputer Anda sendiri, Anda dapat masuk dengan CLI `ant` alih-alih membuat kunci.

<Steps>
  <Step title="Instal CLI">
    <Tabs noDeepLinks>
      <Tab title="Homebrew (macOS)">
        ```bash
        brew install anthropics/tap/ant
        ```
      </Tab>

      <Tab title="curl (Linux/WSL)">
        Untuk lingkungan Linux, unduh biner rilis secara langsung.

        ```bash
        VERSION=2.18.0
        OS=$(uname -s | tr '[:upper:]' '[:lower:]')
        case $(uname -m) in
          x86_64) ARCH=amd64 ;;
          aarch64) ARCH=arm64 ;;
        esac
        curl -fsSL "https://github.com/anthropics/anthropic-cli/releases/download/v${VERSION}/ant_${VERSION}_${OS}_${ARCH}.tar.gz" \
          | sudo tar -xz -C /usr/local/bin ant
        ```

        Anda dapat menemukan semua rilis di [halaman rilis GitHub](https://github.com/anthropics/anthropic-cli/releases).
      </Tab>

      <Tab title="go install">
        Anda juga dapat menginstal CLI dari kode sumber menggunakan `go install`, yang memerlukan Go 1.26.10 atau yang lebih baru.

        ```bash
        go install github.com/anthropics/anthropic-cli/v2/cmd/ant@latest
        ```

        `go install` menempatkan biner di `$(go env GOPATH)/bin`. Tambahkan direktori tersebut ke `PATH` Anda jika belum ada:

        ```bash
        export PATH="$PATH:$(go env GOPATH)/bin"
        ```
      </Tab>
    </Tabs>

    Di Windows, Anda dapat menginstal CLI di dalam [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/windows/wsl/install) dengan langkah-langkah Linux. Jika Anda masuk melalui CLI di dalam WSL, jalankan juga kode Anda di sana agar kode tersebut dapat menemukan sesi masuk Anda.
  </Step>

  <Step title="Masuk">
    ```bash CLI
    ant auth login
    ```

    Browser Anda akan terbuka. Saat pertama kali masuk, pilih organisasi jika Anda tergabung dalam lebih dari satu organisasi, lalu pilih workspace.
  </Step>
</Steps>

CLI kemudian menyimpan token akses di komputer Anda untuk workspace yang Anda pilih. Cara kode Anda mengirim token bergantung pada alatnya:

* **SDK dan CLI:** Keduanya menemukan token dengan sendirinya. Klien yang dibuat tanpa argumen akan menggunakannya (di Java, dengan `fromEnv()`).
* **cURL:** Tambahkan `-H "Authorization: Bearer $(ant auth print-credentials --access-token)"` ke setiap permintaan. Setiap kali dijalankan, `ant auth print-credentials` memperbarui token terlebih dahulu jika token sudah kedaluwarsa atau akan segera kedaluwarsa. Untuk contohnya, lihat [Mengautentikasi permintaan curl dengan kredensial CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/scripting#authenticate-curl-requests-with-cli-credentials) di halaman pembuatan skrip dan otomatisasi CLI.

Jika `ant auth print-credentials` memperingatkan bahwa token tidak dapat diperbarui, jalankan `ant auth login` lagi.

Jika kredensial lain juga diatur, lihat [Kredensial mana yang digunakan](https://platform.claude.com/docs/id/manage-claude/authentication#which-credential-is-used).

Untuk berganti workspace atau organisasi, lihat [Opsi autentikasi CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication). Halaman tersebut juga membahas cara masuk di komputer tanpa browser.

## Workload Identity Federation

“Workload Identity Federation” (federasi identitas workload), atau WIF, memungkinkan kode di CI, di server, atau di klaster memanggil API tanpa rahasia yang disimpan. WIF memerlukan “identity provider” (penyedia identitas): layanan yang memberikan workload Anda token bertanda tangan yang menyatakan identitasnya. GitHub Actions, AWS, Google Cloud, dan Kubernetes semuanya melakukan ini, dan banyak platform menyebut token ini sebagai token OIDC. Untuk cara WIF menggunakan token ini, lihat halaman [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation).

Jika host Anda tidak memberikan token semacam itu kepada kode Anda, gunakan [kunci API pengembang](https://platform.claude.com/docs/id/manage-claude/api-keys).

Admin organisasi menyiapkan WIF di Claude Console. Untuk menyiapkannya, ikuti panduan untuk penyedia identitas Anda, seperti [Menggunakan WIF dengan GitHub Actions](https://platform.claude.com/docs/id/manage-claude/wif-providers/github-actions). Untuk penyedia lainnya, lihat [Penyedia identitas](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#identity-providers). Untuk fungsi setiap bagian penyiapan, lihat [Menyiapkan federasi](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#set-up-federation).

## App Attest

App Attest memungkinkan aplikasi iOS atau macOS memanggil Claude langsung dari perangkat, tanpa kunci di dalam aplikasi.

Untuk mendaftarkan aplikasi Anda dan mempelajari cara kerja App Attest, lihat [App Attest untuk aplikasi iOS dan macOS](https://platform.claude.com/docs/id/manage-claude/app-attest).

## Kunci API

Kunci API adalah rahasia yang Anda buat dan kirim bersama setiap permintaan.

Ada dua jenis kunci API, masing-masing dinamai berdasarkan tugas utamanya:

| Kunci | Digunakan dengan |
| ----- | ----- |
| **Kunci API pengembang** | API yang memanggil Claude, seperti Messages, Files, dan Managed Agents |
| **Kunci Admin API** | API yang mengelola dan membuat laporan tentang organisasi, seperti [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api) dan [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) |

Kunci Admin API tidak dapat memanggil Claude. Claude Console menyebut kunci API pengembang sebagai “API key” (kunci API) dan mencantumkan kunci-kunci ini di halaman **Kunci API**.

Untuk membuat kunci API pengembang, lihat [Dapatkan kunci API Claude Anda](https://platform.claude.com/docs/id/get-api-key). Untuk jenis-jenis kunci API pengembang, seperti kunci pribadi dan kunci akun layanan, serta cara mengirimkannya, lihat [Kunci API pengembang](https://platform.claude.com/docs/id/manage-claude/api-keys).

## Kredensial mana yang digunakan

Jika `ANTHROPIC_API_KEY` diatur, SDK dan CLI akan menggunakannya dan tidak mencari kredensial masuk melalui CLI atau Workload Identity Federation. Kredensial yang diteruskan kode Anda ke SDK didahulukan daripada variabel tersebut.

Untuk berhenti menggunakan kunci, ikuti langkah-langkah berikut:

1. Hapus pengaturan `ANTHROPIC_API_KEY` di mana pun kode Anda berjalan.
2. Untuk memeriksa kredensial mana yang sekarang digunakan CLI, jalankan `ant auth status` (lihat [Periksa status autentikasi](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#check-authentication-status) di halaman opsi autentikasi CLI).

Untuk urutan semua kredensial, termasuk `ANTHROPIC_AUTH_TOKEN` dan kredensial yang diteruskan dalam kode, lihat [Prioritas kredensial](https://platform.claude.com/docs/id/manage-claude/wif-reference#credential-precedence) di halaman referensi WIF.

## Aplikasi berbasis browser

Panggil Claude API dari back end Anda sendiri, bukan dari kode yang berjalan di browser pengguna Anda. Siapa pun yang menggunakan halaman web dapat membaca kredensial di dalam kode halaman tersebut. Biasanya, front end web Anda memanggil back end Anda, yang menyimpan kredensial tersebut dan memanggil Claude API.

### Permintaan yang dikirim dari browser

Permintaan yang dikirim langsung dari browser adalah permintaan “cross-origin” (lintas asal), atau CORS. API hanya menerima permintaan tersebut jika permintaan itu menyertakan header `anthropic-dangerous-direct-browser-access: true`. TypeScript SDK mengirim header ini saat Anda mengatur `dangerouslyAllowBrowser` ke `true`. Untuk kasus di mana mengekspos kunci dengan cara ini dapat diterima, lihat [Dukungan runtime](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/typescript#runtime-support) dalam panduan TypeScript SDK.

Beberapa pengaturan organisasi dan workspace memblokir permintaan browser, bahkan dengan header tersebut. Pengaturan ini mencakup hal-hal berikut:

* [“Zero data retention” (retensi data nol), atau ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope)
* [Kunci enkripsi yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/cmek) yang terpasang pada workspace

Tidak ada pengaturan Claude Console yang dapat mengesampingkan pemblokiran ini. Untuk permintaan yang diblokir, API mengembalikan 401 `authentication_error`, meskipun kredensial tersebut valid. Pesan kesalahannya diawali dengan `CORS requests are not allowed for this Organization`.

Aturan header `anthropic-dangerous-direct-browser-access` dan pemblokiran tersebut hanya berlaku untuk permintaan yang menyertakan header `Origin`. Browser menambahkan header tersebut, dan klien HTTP sisi server biasanya tidak.

Jika back end Anda meneruskan permintaan yang berasal dari browser, buat back end Anda membuat permintaan baru ke Claude API. Permintaan yang diteruskan apa adanya tetap membawa header `Origin` dari browser, sehingga API memperlakukannya sebagai permintaan dari browser.
