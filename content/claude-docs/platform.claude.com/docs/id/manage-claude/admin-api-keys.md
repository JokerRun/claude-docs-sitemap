---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/admin-api-keys
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: 6bac784c83c8389501fc823c0f284396cc179205a4b156681d68e5610da2930a
---

---
title: Kunci dan token Admin API
url: https://platform.claude.com/docs/id/manage-claude/admin-api-keys
description: "Dapatkan kredensial yang digunakan program untuk mengelola organisasi Claude Console atau Claude Enterprise Anda: kunci Admin API atau token dengan scope org:admin."
---

**Apakah ini kunci yang Anda butuhkan?** Kunci dan token Admin API digunakan untuk mengelola organisasi. Untuk memanggil Claude, misalnya untuk mengirim pesan, lihat [Autentikasi](https://platform.claude.com/docs/id/manage-claude/authentication).

Program yang memegang kunci atau token Admin API dapat mengelola organisasi Anda. Bergantung pada kredensialnya, program tersebut dapat mengelola anggota, undangan, dan workspace melalui [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api), membaca catatan aktivitas melalui [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api), atau melaporkan penggunaan dan biaya melalui [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api). Halaman ini membantu Anda memilih kredensial dan mendapatkannya.

Kredensial yang Anda gunakan bergantung pada tempat Anda mengelola organisasi Anda: di Claude Console (`platform.claude.com`) atau di Claude Enterprise (`claude.ai`).

| Organisasi | Gunakan | Yang dijangkaunya |
| ----- | ----- | ----- |
| Organisasi Claude Console | Kunci Admin API Console atau token dengan “scope” (cakupan) `org:admin` | Seluruh organisasi |
| Organisasi Claude Enterprise | Kunci Admin API Enterprise | Apa yang diizinkan oleh scope-nya |

Di Claude Models on Google Cloud (Anthropic managed) atau Claude Platform on AWS, gunakan kredensial platform tersebut alih-alih kunci Admin API. Untuk endpoint Admin API yang dapat Anda panggil di platform tersebut, lihat [Platform cloud](https://platform.claude.com/docs/id/manage-claude/admin-api#cloud-platforms) di halaman Admin API. Untuk Activity Feed di platform tersebut, lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api).

Ada dua jenis kunci API, masing-masing dinamai berdasarkan tugas utamanya:

| Kunci | Digunakan dengan |
| ----- | ----- |
| **Kunci API pengembang** | API yang memanggil Claude, seperti Messages, Files, dan Managed Agents |
| **Kunci Admin API** | API yang mengelola dan membuat laporan tentang organisasi, seperti [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api) dan [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) |

Kunci Admin API tidak dapat memanggil Claude. Claude Console menyebut kunci API pengembang sebagai “API key” (kunci API) dan mencantumkan kunci-kunci ini di halaman **Kunci API**.

## Organisasi Claude Console

Akun Console individual tidak dapat membuat kunci Admin API. Untuk menggunakan Admin API, siapkan organisasi, sebagaimana dijelaskan di bagian [Ketersediaan](https://platform.claude.com/docs/id/manage-claude/admin-api#availability) pada halaman Admin API. Di dalam organisasi, gunakan salah satu dari dua kredensial untuk mengelola seluruh organisasi:

* **Kunci Admin API Console** cocok untuk pekerjaan otomatis tanpa “[identity provider](https://platform.claude.com/docs/id/manage-claude/authentication#workload-identity-federation)” (penyedia identitas) atau untuk alat yang hanya menerima kunci. Kunci ini adalah secret tersimpan yang dimiliki oleh organisasi, bukan oleh seseorang. Lihat [Membuat kunci untuk organisasi Claude Console](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#create-a-key-for-a-claude-console-organization).
* **Token dengan scope `org:admin`** cocok untuk seseorang di terminal atau pekerjaan otomatis yang platformnya memiliki penyedia identitas. Token ini berumur pendek dan bertindak sebagai seseorang atau “service account” (akun layanan). Dengan hanya scope ini, token tidak dapat memanggil Claude. Lihat [Mendapatkan token akses dengan scope `org:admin`](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#get-a-token-with-the-org-admin-scope).

Keduanya berbeda di beberapa hal:

* Hanya kunci Admin API Console, bukan token, yang dapat membaca Activity Feed Compliance API. Lihat [Mengkueri Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed).
* Hanya token dengan scope `org:admin` yang dapat mengelola akun layanan dan federasi.

## Membuat kunci untuk organisasi Claude Console

Sebelum Anda memulai:

* Anda memerlukan peran admin di organisasi Claude Console. Lihat bagian [Peran dan izin organisasi](https://platform.claude.com/docs/id/manage-claude/admin-api#organization-roles-and-permissions) pada halaman Admin API.
* Jika kunci perlu membaca Activity Feed, aktifkan Compliance API sebelum Anda membuat kunci, sebagaimana dijelaskan di [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api). Kunci yang dibuat sebelum itu tidak dapat membaca feed, jadi ganti dengan kunci baru.

<Steps>
  <Step title="Buka pengaturan Kunci admin">
    Masuk ke Claude Console dan buka halaman [Kunci admin](https://platform.claude.com/keys/admin-keys) (`platform.claude.com/keys/admin-keys`).
  </Step>

  <Step title="Buat kunci">
    <Warning>
      Kunci yang Anda buat selama [API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access) tersedia untuk organisasi Anda juga dapat membaca pesan yang ditandai milik organisasi tersebut dan merespons Safety Cases-nya. Anda tidak dapat mengecualikan akses ini, jadi batasi siapa yang dapat membuat dan memegang kunci.
    </Warning>

    Klik **Buat kunci admin**, beri nama kunci, pilih [kedaluwarsa kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#key-expiration), lalu klik **Tambahkan**.
  </Step>

  <Step title="Salin dan simpan secret">
    Salin secret yang ditampilkan, yang diawali dengan `sk-ant-admin01-`, dan simpan di pengelola secret Anda. Secret lengkap hanya ditampilkan satu kali.
  </Step>
</Steps>

### Apa saja yang dapat digunakan dengan kunci Admin API Console

Kunci Admin API Console mengelola organisasi Claude Console tempat kunci tersebut dibuat. Kunci ini tidak memiliki scope untuk dipilih, sehingga program yang memegangnya dapat memanggil API berikut:

| API | Gunakan untuk |
| ----- | ----- |
| [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api) | Mengelola anggota, undangan, workspace, dan [kunci API pengembang](https://platform.claude.com/docs/id/manage-claude/api-keys) |
| [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api) | Melaporkan penggunaan token dan biaya |
| [API Penggunaan dan Biaya](https://platform.claude.com/docs/id/manage-claude/usage-cost-api) (lama) | Melaporkan penggunaan dan biaya |
| [Rate Limits API](https://platform.claude.com/docs/id/manage-claude/rate-limits-api) | Membaca batas laju organisasi Anda dan menetapkan batas workspace |
| [Claude Code Analytics API](https://platform.claude.com/docs/id/manage-claude/claude-code-analytics-api) | Melaporkan produktivitas Claude Code |
| [Activity Feed Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) | Membaca peristiwa aktivitas di seluruh organisasi |

Kunci Admin API Console juga dapat membaca dan mengganti allowlist IP melalui endpoint yang masih dalam tahap beta. Lihat [Mengelola allowlist IP dengan Admin API](https://platform.claude.com/docs/id/manage-claude/ip-allowlist-api).

Kunci yang Anda buat selama [API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access) tersedia untuk organisasi Anda juga menjangkau API tersebut.

## Mendapatkan token akses dengan scope `org:admin`

Cara Anda mendapatkan token bergantung pada siapa yang melakukan panggilan:

* **Seseorang di terminal:** Masuk dengan CLI `ant` dan scope `org:admin`, seperti yang ditunjukkan oleh perintah berikut.
* **Pekerjaan otomatis yang platformnya memiliki penyedia identitas:** Gunakan [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation). Seorang admin membuat aturan federasi yang memberikan scope `org:admin`. Lihat bagian [Bootstrap workload untuk mengelola WIF](https://platform.claude.com/docs/id/manage-claude/wif-admin-api#bootstrap-a-workload-to-manage-wif) pada halaman Mengelola WIF dengan Admin API.

Seseorang memerlukan peran admin untuk masuk dengan scope `org:admin`. Untuk peran yang diperlukan akun layanan, lihat [Batas izin](https://platform.claude.com/docs/id/manage-claude/wif-reference#permission-boundaries) di halaman referensi WIF.

Anda memerlukan versi terbaru CLI `ant`. Untuk memeriksa versi Anda, bandingkan output `ant --version` dengan rilis terbaru di [halaman rilis GitHub](https://github.com/anthropics/anthropic-cli/releases) CLI tersebut. Untuk menginstal versi terbaru, gunakan salah satu metode berikut:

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

### Memperbarui token akses dan membersihkan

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

### Masuk untuk webhook organisasi

Endpoint [webhook organisasi](https://platform.claude.com/docs/id/manage-claude/organization-webhooks) menerima token `org:admin`. Token harus dicakup ke workspace default atau tidak ke workspace mana pun. Lihat bagian [Sebelum Anda memulai](https://platform.claude.com/docs/id/manage-claude/organization-webhooks#before-you-begin) pada halaman tersebut. Untuk mendapatkan token yang tidak dicakup ke workspace, jalankan perintah masuk yang ada sebelumnya di halaman ini dengan dua perubahan:

* Pada perintah `ant auth login`, berikan `--scope "org:admin"` sebagai pengganti `--admin`.
* Gunakan nama profil lain, seperti `webhooks`, pada perintah `ant auth login` dan `ant auth print-credentials`.

Dengan hanya scope `org:admin`, profil tersebut tidak dapat memanggil Claude atau menjalankan perintah Anda yang biasa.

## Organisasi Claude Enterprise

Di organisasi Claude Enterprise, Admin API dan Compliance API menerima kunci Admin API Enterprise. Begitu pula setiap API lain yang tercantum di halaman [Scope kunci Admin API Enterprise](https://platform.claude.com/docs/id/manage-claude/enterprise-admin-api-key-scopes).

## Membuat kunci untuk organisasi Claude Enterprise

Kunci yang hanya memiliki scope Compliance API juga disebut Compliance Access Key. Kunci yang hanya memiliki `read:analytics` juga disebut kunci Analytics API.

Sebelum Anda memulai:

* Anda memerlukan peran pemilik utama atau pemilik organisasi di organisasi Claude Enterprise. Lihat bagian [Peran organisasi](https://platform.claude.com/docs/id/manage-claude/user-management#organization-roles) pada halaman Manajemen pengguna.
* Pemilik utama dapat memilih scope apa pun. Pemilik organisasi hanya dapat memilih scope Compliance API dan hanya pada kunci untuk organisasinya sendiri. Lihat [Siapa yang dapat memilih scope mana](https://platform.claude.com/docs/id/manage-claude/enterprise-admin-api-key-scopes#who-can-select-which-scopes) di halaman Scope kunci Admin API Enterprise.
* Jika kunci memerlukan scope Compliance API, aktifkan Compliance API terlebih dahulu, sebagaimana dijelaskan di [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api).
* Jika kunci memerlukan `read:analytics`, dapatkan akses ke Claude Enterprise Analytics API terlebih dahulu. Lihat [Mendapatkan akses ke Claude Enterprise Analytics API](https://platform.claude.com/docs/id/manage-claude/analytics-api#get-access-to-the-claude-enterprise-analytics-api).

### Akses kunci

Kunci yang Anda buat di claude.ai hanya untuk organisasi Anda. Untuk kunci yang berfungsi di semua organisasi di bawah organisasi induk Anda, lihat [Kunci di bawah Centralized Management](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#keys-under-centralized-management).

### Membuat kunci di claude.ai

<Steps>
  <Step title="Pilih scope">
    Buat daftar setiap scope yang dibutuhkan program Anda. Untuk apa yang diizinkan oleh suatu scope, lihat [Scope kunci Admin API Enterprise](https://platform.claude.com/docs/id/manage-claude/enterprise-admin-api-key-scopes). Anda tidak dapat menambahkan scope ke kunci di kemudian hari.
  </Step>

  <Step title="Buka pengaturan API">
    Masuk ke claude.ai dan buka [pengaturan API](https://claude.ai/admin-settings/api-access) organisasi Anda, di **Pengaturan organisasi** > **API**. Temukan bagian **Kunci**.
  </Step>

  <Step title="Beri nama kunci dan pilih scope-nya">
    Klik **Buat kunci**, beri nama kunci, dan pilih scope-nya.
  </Step>

  <Step title="Buat kunci">
    Klik **Buat**. Jika kunci memiliki scope `delete:compliance_user_data`, klik juga **Konfirmasi dan buat kunci**.
  </Step>

  <Step title="Salin dan simpan secret">
    Salin secret yang ditampilkan, yang diawali dengan `sk-ant-api01-`, dan simpan di pengelola secret Anda. Secret lengkap hanya ditampilkan satu kali.
  </Step>
</Steps>

## Kunci di bawah Centralized Management

Untuk membuat kunci yang berfungsi di semua organisasi di bawah organisasi induk Anda, organisasi induk Anda harus terdaftar di [Centralized Management](https://support.claude.com/en/articles/18232924-get-started-with-centralized-management) dan mencakup organisasi Claude Enterprise. Jika tidak, buat kunci di setiap organisasi. Kunci yang sudah ada dari claude.ai atau Claude Console yang berfungsi di semua organisasi tetap mempertahankan akses tersebut.

Buat dan hapus kunci ini di [halaman Kunci API admin.claude.com](https://admin.claude.com/api-keys), di bawah **Identitas dan akses**. Peran yang Anda perlukan bergantung pada scope kunci:

* **Scope Compliance API:** pemilik organisasi induk
* **Hanya scope grup:** pemilik atau admin organisasi induk

Jika kunci menggantikan kunci dengan scope `read:org_audit`, pilih `read:compliance_activities`, `read:compliance_user_data`, `read:compliance_org_data`, dan `read:rbac_groups` sebagai gantinya. Untuk membaca anggota, undangan, atau peran kustom, buat juga kunci `read:members` di setiap organisasi.

## Membuat kunci untuk organisasi induk

Kunci `read:analytics` di tingkat organisasi induk hanya tersedia dengan Centralized Management. Organisasi induk juga memerlukan setidaknya satu organisasi dengan paket Claude Enterprise.

Seorang pemilik atau admin organisasi induk membuat kunci di bawah **Identitas dan akses** pada halaman [Kunci API](https://admin.claude.com/api-keys) di admin.claude.com. Klik **Buat kunci**, beri nama kunci, dan pilih scope `read:analytics` untuk [melaporkan penggunaan dan biaya di tingkat organisasi induk](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api#report-across-a-parent-organization).

## Menggunakan kunci atau token akses

Kirim kunci atau token dalam header `Authorization` sebagai `Bearer <credential>`. Kunci juga berfungsi dalam header `x-api-key`. Halaman masing-masing API memiliki contoh permintaan lengkap.

Jika kunci tidak memiliki scope yang diperlukan endpoint, panggilan gagal dengan `403 Forbidden`. Pesan kesalahan menyebutkan scope yang diterima endpoint.

## Mengganti kunci Admin API

Kunci Admin API Enterprise tidak kedaluwarsa. Untuk mengganti kunci dari jenis mana pun, ikuti langkah-langkah berikut:

1. **Buat kunci baru.** Ikuti langkah-langkah di halaman ini untuk jenis organisasi Anda. Untuk mengganti kunci yang juga membaca organisasi lain, lihat [Kunci di bawah Centralized Management](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#keys-under-centralized-management).

2. **Alihkan program Anda ke kunci baru.** Periksa bahwa panggilannya berhasil.

3. **Hapus kunci lama.** Tempat Anda menghapusnya bergantung pada jenisnya:

   * **Kunci Admin API Console:** Hapus di halaman [Kunci admin](https://platform.claude.com/keys/admin-keys) di Claude Console.
   * **Kunci Admin API Enterprise:** Hapus di [pengaturan API](https://claude.ai/admin-settings/api-access) organisasi Anda di claude.ai, di **Pengaturan organisasi** > **API**.
