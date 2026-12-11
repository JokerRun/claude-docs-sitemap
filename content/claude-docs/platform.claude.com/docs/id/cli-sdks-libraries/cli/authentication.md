---
source: platform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication
fetched_at: 2026-12-11T02:15:53.901275Z
sha256: fade972bcd08c9f09f1e138256dc10b73e7b82361539c129d30170a6a0edc729
---

---
title: Opsi autentikasi CLI
url: https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication
description: Autentikasi CLI ant dengan login interaktif, kunci API, profil bernama, dan Workload Identity Federation.
---

CLI `ant` mendukung beberapa sumber kredensial. [Mulai cepat CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#authentication) membahas login satu perintah (`ant auth login`). Halaman ini membahas setiap opsi secara lengkap.

## Login interaktif

`ant auth login` memungkinkan Anda memanggil API tanpa membuat atau mengelola kunci API. Ini membuka alur OAuth berbasis browser dengan Claude Console dan menyimpan kredensial yang dihasilkan di bawah `$ANTHROPIC_CONFIG_DIR` (lihat [Direktori konfigurasi](https://platform.claude.com/docs/id/manage-claude/wif-reference#configuration-directory) untuk default spesifik OS). Pada host jarak jauh atau di lingkungan apa pun tanpa browser lokal, berikan `--no-browser` untuk mencetak URL otorisasi dan tempel kode yang dikembalikan kembali ke terminal.

```bash CLI
ant auth login

# Pada host jarak jauh tanpa browser:
ant auth login --no-browser

# Pilih workspace tertentu dan lewati pemilih di browser:
ant auth login --workspace-id wrkspc_01...

# Jika profil yang Anda sebutkan dengan --profile tidak ada,
# proses masuk akan membuatnya.
ant auth login --profile work
```

CLI menyimpan setiap login di bawah sebuah profil. Saat pertama kali Anda login di bawah sebuah profil, Anda memilih [workspace](https://platform.claude.com/docs/id/manage-claude/workspaces) di browser. Jika Anda tergabung dalam lebih dari satu organisasi Claude Console, Anda memilih organisasi terlebih dahulu. Token yang diterbitkan [dibatasi ke workspace tersebut](https://platform.claude.com/docs/id/manage-claude/workspaces#api-keys-and-resource-scoping), sehingga CLI hanya dapat melihat sumber daya milik workspace tersebut. Berikan `--workspace-id` untuk memilih workspace secara langsung dan melewati pemilih workspace.

Profil tersebut menyimpan organisasi dan workspace itu untuk login berikutnya. Untuk bekerja di organisasi atau workspace lain, login di bawah profil baru (lihat [Beralih antar workspace](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#switch-between-workspaces)). Anda juga dapat mengubah organisasi atau workspace profil tersebut lalu login kembali (lihat [Kelola profil](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#manage-profiles)).

Login interaktif ditujukan untuk pengembangan lokal dan scripting di mesin Anda sendiri. Untuk beban kerja non-interaktif seperti CI, server, dan kontainer, gunakan [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation) sebagai gantinya.

Login menulis kredensial ke `credentials/<profile>.json`. Login pertama untuk sebuah profil juga membuat `configs/<profile>.json`.

Login yang menyebutkan sebuah profil, dengan `--profile` atau `ANTHROPIC_PROFILE`, menjadikan profil tersebut sebagai [profil aktif](https://platform.claude.com/docs/id/manage-claude/wif-reference#active-profile). Setiap perintah yang tidak menyebutkan profil, termasuk login, menggunakan profil aktif. Sampai Anda mengaktifkan profil lain, profil aktif tersebut adalah `default`.

Untuk menghapus kredensial tersimpan milik profil aktif, jalankan `ant auth logout`. Profil tersebut tetap menyimpan organisasi dan workspace-nya. Untuk membersihkan setiap profil, termasuk pengaturan tersebut, jalankan `ant auth logout --all`.

## Akses admin

Untuk mengelola organisasi Anda, misalnya dengan perintah organisasi untuk [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api), Anda memerlukan versi terbaru `ant`. Untuk menginstal `ant`, lihat [Instalasi](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#installation) di mulai cepat CLI. Untuk login dengan scope `org:admin`, Anda memerlukan peran admin (lihat bagian [Peran dan izin organisasi](https://platform.claude.com/docs/id/manage-claude/admin-api#organization-roles-and-permissions) di halaman Admin API).

Tidak seperti proses masuk biasa yang berlaku dalam satu workspace, proses masuk admin dapat membuat perubahan di seluruh organisasi Anda.

Perintah berikut mengubah variabel lingkungan, jadi jalankan perintah tersebut di shell yang Anda khususkan untuk administrasi. Perintah ini menampilkan daftar profil Anda, menghapus pengaturan `ANTHROPIC_API_KEY`, masuk dengan profil terpisah yang memiliki cakupan `org:admin`, lalu mengekspor token. Flag `--admin` pada perintah `ant auth login` menambahkan cakupan `org:admin` ke cakupan yang sudah diminta oleh proses masuk.

Proses masuk ini juga menjadikan profil `admin` sebagai profil aktif CLI. Shell Anda yang lain juga menggunakannya. Hingga Anda beralih kembali, klien di shell tersebut yang menggunakan profil aktif, seperti CLI `ant`, dapat berjalan sebagai admin.

```bash CLI
# Tampilkan daftar profil Anda. Tanda bintang menandai profil yang aktif.
# Catat profil tersebut agar Anda dapat beralih kembali nanti:
ant profile list

# Hapus variabel kunci API.
# Selama variabel tersebut disetel, SDK dan CLI menggunakan kunci tersebut, bukan token:
unset ANTHROPIC_API_KEY

ant auth login --profile admin --admin
export ANTHROPIC_AUTH_TOKEN=$(ant auth print-credentials \
  --profile admin --access-token)
```

Di shell ini, SDK dan CLI `ant` mengirimkan token yang diekspor pada setiap panggilan, apa pun profil yang aktif.

Untuk webhook organisasi, masuklah dengan cara lain, seperti yang dijelaskan di bagian [Masuk untuk webhook organisasi](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#sign-in-for-organization-webhooks).

Di shell ini, jalankan perintah organisasi. Misalnya, `ant organization:users list` menampilkan daftar anggota organisasi Anda.

Token di `ANTHROPIC_AUTH_TOKEN` berumur pendek, dan tidak ada yang memperbaruinya di sana. Ketika permintaan mulai mengembalikan 401, ikuti langkah-langkah berikut:

1. Jalankan ulang perintah `export`, yang akan mendapatkan token baru jika token lama sudah kedaluwarsa.
2. Jika permintaan masih mengembalikan 401, masuk lagi dengan perintah `ant auth login` yang sama dengan yang Anda gunakan, lalu jalankan ulang perintah `export`.

Setelah Anda menyelesaikan pekerjaan admin, batalkan perubahan yang dibuat oleh perintah masuk. Apa yang harus dijalankan untuk profil aktif bergantung pada apakah Anda memiliki profil selain profil yang Anda gunakan untuk masuk:

* **Anda memiliki profil lain:** Beralih kembali ke profil yang aktif sebelum Anda masuk. Jika profil tersebut adalah `default`, jalankan `ant profile activate default`.
* **Anda tidak memiliki profil lain:** `ant auth logout --all` mencabut token di server dan menghapus setiap profil dan kredensial. Jalankan perintah ini agar profil yang Anda gunakan untuk masuk tidak tetap menjadi profil yang aktif.

Jika Anda beralih kembali, profil yang Anda gunakan untuk masuk tetap menyimpan kredensialnya di disk. Jika Anda tidak akan memerlukan kredensial tersebut untuk sesi admin berikutnya, jalankan `ant auth logout --profile` dengan nama profil tersebut, seperti `admin`. Perintah itu mencabut tokennya di server dan menghapus kredensialnya.

Perintah `unset` dan `export` hanya mengubah variabel lingkungan di shell tempat Anda menjalankannya. Untuk membatalkannya, lakukan salah satu dari berikut ini:

* Tutup shell tersebut.
* Untuk tetap menggunakan shell tersebut, hapus pengaturan `ANTHROPIC_AUTH_TOKEN`, dan atur kembali `ANTHROPIC_API_KEY` jika Anda menggunakannya.

## Kunci API

CLI juga membaca kunci API Anda dari variabel lingkungan `ANTHROPIC_API_KEY`. Dapatkan kunci dari [Claude Console](https://platform.claude.com/keys/api-keys).

<Tabs>
  <Tab title="zsh">
    ```bash
    echo 'export ANTHROPIC_API_KEY=sk-ant-api03-...' >> ~/.zshrc
    source ~/.zshrc
    ```
  </Tab>

  <Tab title="bash">
    ```bash
    echo 'export ANTHROPIC_API_KEY=sk-ant-api03-...' >> ~/.bashrc
    source ~/.bashrc
    ```
  </Tab>

  <Tab title="Windows">
    ```powershell
    setx ANTHROPIC_API_KEY "sk-ant-api03-..."
    ```

    Buka terminal baru agar perubahan berlaku.
  </Tab>
</Tabs>

Untuk menimpa kunci untuk satu kali eksekusi, berikan [`--api-key-stdin`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/using#global-flags) dan alirkan (pipe) kunci ke perintah. Untuk mengarahkan ke host API yang berbeda, atur `ANTHROPIC_BASE_URL` atau berikan `--base-url`.

Jika Anda menggunakan [kunci akun pribadi atau akun layanan](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) yang dibatasi ke organisasi, [tentukan workspace](https://platform.claude.com/docs/id/manage-claude/api-keys#select-a-workspace) tempat perintah Anda dijalankan. Atur variabel lingkungan `ANTHROPIC_WORKSPACE_ID`, yang dibaca CLI secara otomatis, atau gunakan [flag `--workspace-id`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/using#global-flags). Nilainya harus berupa ID `wrkspc_...`.

```bash CLI
ant messages create \
  --workspace-id wrkspc_01... \
  --model claude-opus-5-5 \
  --max-tokens 1024 \
  --message '{role: user, content: "Hello, Claude"}'
```

## Claude Models on Google Cloud (Anthropic managed)

Untuk memanggil [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), CLI menggunakan Google Application Default Credentials alih-alih `ant auth login` atau kunci API. Untuk menyiapkan CLI, ikuti langkah-langkah berikut:

1. **Siapkan kredensial:** Lihat [Autentikasi pada Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#authentication).
2. **Atur ID proyek dan ID workspace Anda:** Berikan `--google-cloud-project` dan `--google-cloud-workspace-id`, atau atur `ANTHROPIC_GOOGLE_CLOUD_PROJECT` dan `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID`. Untuk pengaturan lainnya beserta nilai default-nya, lihat [Resolusi proyek, lokasi, dan workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#project-location-and-workspace-resolution).
3. **Biarkan pengaturan yang bersaing tidak diatur:** Kunci API, token autentikasi, profil konfigurasi, atau variabel federasi Anthropic dapat lebih diprioritaskan daripada pengaturan ini. Sebelum Anda menjalankan perintah, periksa [pengaturan mana yang harus dibiarkan tidak diatur](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#credential-precedence).
4. **Pastikan bahwa CLI menggunakan pengaturan ini:** Jalankan `ant auth status` dan periksa bahwa baris `Google Cloud` ditandai `(active)`. Jika Anda mengaturnya dengan flag, berikan flag yang sama ke `ant auth status`.

## Periksa status autentikasi

`ant auth status` mencetak sumber kredensial yang dipilih CLI (variabel lingkungan kunci API, login OAuth, federasi, Google Cloud, atau profil), profil aktif, workspace tempat token aktif terikat, dan jalur direktori konfigurasi. Gunakan untuk mendiagnosis mengapa beban kerja memilih kredensial atau workspace yang salah.

```bash CLI
ant auth status
```

```text
Active profile:  default
Config dir:      ~/.config/anthropic
Profile config:  ~/.config/anthropic/configs/default.json
Credentials:     ~/.config/anthropic/credentials/default.json

Credentials
  (active) * Profile (user_oauth) [via active_config]       sk-ant-oat01-EXA...
...

Workspace
  (active) * Workspace                                      wrkspc_01... (Engineering)
```

Baca baris `(active)` untuk melihat sumber kredensial dan workspace mana yang menang. Perintah ini melaporkan status daripada melakukan pemeriksaan kesehatan, jadi jangan mengandalkan status keluar dalam skrip. Untuk urutan lengkap sumber kredensial, lihat [Prioritas kredensial](https://platform.claude.com/docs/id/manage-claude/wif-reference#credential-precedence).

## Beralih antar workspace

Token dari proses masuk interaktif terikat ke paling banyak satu workspace. Untuk menggunakan CLI dengan lebih dari satu workspace, masuk ke masing-masing di bawah profil bernama sendiri, lalu beralih di antaranya:

```bash CLI
# 1. Buat profil (interaktif; pilih workspace lain di
#    browser, atau berikan --workspace-id untuk melewati pemilih):
# ant auth login --profile other-ws

# 2. Proses masuk tersebut membuat other-ws aktif. Beralih kembali ke profil
#    sehari-hari Anda, misalnya default:
ant profile activate default

# 3. Gunakan other-ws untuk satu perintah; perintah berikutnya tetap memakai default:
ant --profile other-ws models list
ANTHROPIC_PROFILE=other-ws ant models list
```

Jalankan [`ant auth status`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#check-authentication-status) untuk mengonfirmasi profil dan workspace mana yang aktif.

<Note>
  `ANTHROPIC_API_KEY` atau `ANTHROPIC_AUTH_TOKEN` di lingkungan Anda lebih diprioritaskan daripada profil aktif dan daripada profil yang disebutkan oleh `ANTHROPIC_PROFILE` (lihat [Prioritas kredensial](https://platform.claude.com/docs/id/manage-claude/wif-reference#credential-precedence)). Permintaan API kemudian menggunakan kredensial tersebut, dan `ant` mencetak pesan ke stderr yang menyatakan hal tersebut.
</Note>

Dengan [versi terbaru `ant`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#installation), permintaan API mengikuti aturan berikut kecuali Anda mengalirkan (pipe) kunci atau token ke perintah:

* **`--profile` dan kredensial:** Permintaan mengabaikan `ANTHROPIC_API_KEY` dan `ANTHROPIC_AUTH_TOKEN`, jadi berikan `--profile` untuk menggunakan profil saat salah satu variabel tersebut diatur. Permintaan juga membuang baris `Authorization` atau `X-Api-Key` apa pun di `ANTHROPIC_CUSTOM_HEADERS`. Lihat [Header kustom](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/using#custom-headers) di Menggunakan CLI.
* **`--profile` dan URL dasar:** Permintaan mengabaikan `ANTHROPIC_BASE_URL`. Permintaan dikirim ke `--base-url` jika Anda memberikannya. Jika tidak, permintaan dikirim ke `base_url` milik profil. Jika profil tidak memilikinya, permintaan dikirim ke `https://api.anthropic.com`.
* **Profil yang sudah logout:** Permintaan gagal jika Anda memberikan profil tersebut dengan `--profile` dan profil tersebut tidak memiliki pengaturan federasi.
* **Profil yang tidak ada:** Permintaan gagal jika `--profile` menyebutkan profil tersebut. Jika `ANTHROPIC_PROFILE` yang menyebutkannya, permintaan gagal kecuali `ANTHROPIC_API_KEY` atau `ANTHROPIC_AUTH_TOKEN` diatur.

## Kelola profil

Subperintah `ant profile` memeriksa dan mengedit status profil secara langsung:

```bash CLI
ant profile list
ant profile get --profile other-ws
ant profile set workspace_id wrkspc_01... --profile other-ws
```

Kunci yang dapat ditulis untuk `ant profile set` adalah `workspace_id`, `base_url`, `organization_id`, `scope`, `client_id`, dan `console_url`. Mengatur `workspace_id` mencatat workspace target dalam konfigurasi profil tetapi tidak mengikat ulang kredensial yang sudah diterbitkan; jalankan `ant auth login` lagi di bawah profil tersebut untuk menerbitkan token untuk workspace baru.

Untuk skema file profil dan blok federasi, lihat [File konfigurasi profil](https://platform.claude.com/docs/id/manage-claude/wif-reference#profile-configuration-file). Untuk Workload Identity Federation, lihat [Autentikasi](https://platform.claude.com/docs/id/manage-claude/authentication) dan [referensi WIF](https://platform.claude.com/docs/id/manage-claude/wif-reference).

## Langkah selanjutnya

<CardGroup cols={3}>
  <Card title="Menggunakan CLI" icon="terminal" href="https://platform.claude.com/docs/id/cli-sdks-libraries/cli/using">
    Struktur perintah, format output, transformasi GJSON, dan body permintaan
  </Card>

  <Card title="Scripting dan otomatisasi CLI" icon="code" href="https://platform.claude.com/docs/id/cli-sdks-libraries/cli/scripting">
    Kontrol versi untuk sumber daya API, pola scripting, dan penggunaan dari Claude Code
  </Card>

  <Card title="Workload Identity Federation" icon="cloud" href="https://platform.claude.com/docs/id/manage-claude/workload-identity-federation">
    Autentikasi non-interaktif untuk CI, server, dan kontainer
  </Card>
</CardGroup>
