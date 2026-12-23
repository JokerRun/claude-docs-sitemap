---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 680864571d4b88ac3439f9c3fea36e91c6b48c626d7cbd96a5c29700b4bbdced
---

---
title: Claude Models on Google Cloud (Anthropic managed)
url: https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed
description: Claude Models on Google Cloud (Anthropic managed) adalah Claude API, yang dijalankan oleh Anthropic dan diakses melalui proyek Google Cloud Anda.
---

Google Cloud menangani akses dan penagihan untuk Claude Models on Google Cloud (Anthropic managed). Untuk membandingkan kedua penawaran Google Cloud, atau untuk memeriksa mana yang Anda gunakan, lihat [Claude Models on Google Cloud](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/overview).

## Menyiapkan akun Anda

Untuk menyiapkan akun Anda untuk Claude Models on Google Cloud (Anthropic managed), Anda memerlukan hal-hal berikut:

* Izin untuk melakukan pembelian di Google Cloud Marketplace pada akun penagihan Anda
* Izin untuk mengaktifkan layanan pada proyek
* [Peran IAM yang memungkinkan Anda membuka Claude Console](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console), yang Anda perlukan untuk langkah 4

Langkah-langkah ini membuat organisasi Anthropic baru untuk proyek Google Cloud Anda. Organisasi ini terpisah dari organisasi Anthropic mana pun yang sudah dimiliki perusahaan Anda. Itu termasuk organisasi Claude Enterprise. Untuk berpindah dari organisasi yang sudah ada, lihat [Berpindah dari organisasi Anthropic yang sudah ada](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#moving-from-an-existing-anthropic-organization).

Jika Anda memiliki diskon yang sudah ada, hubungi perwakilan akun Anthropic atau Google Cloud Anda sebelum memulai langkah-langkah ini. Diskon tidak dapat diterapkan pada penggunaan sebelumnya.

<Steps>
  <Step title="Berlangganan di Marketplace">
    1. Buka [Google Cloud Marketplace](https://console.cloud.google.com/marketplace) dan temukan listing **Claude Models on Google Cloud (Anthropic managed)**.
    2. Klik **Subscribe** dan selesaikan alur pembelian.
    3. Kembali ke listing dan klik **Manage on Console**. Ini akan membuka halaman Claude di Google Cloud console.

    Untuk kembali nanti, buka [halaman Claude di Google Cloud console](https://console.cloud.google.com/agent-platform/claude-platform). Pilih proyek Anda. Lalu, pilih **Anthropic managed**.
  </Step>

  <Step title="Mengaktifkan layanan">
    Aktifkan dua layanan pada setiap proyek yang memanggil Claude Models on Google Cloud (Anthropic managed):

    * `claude.googleapis.com` menyajikan API untuk Claude Models on Google Cloud (Anthropic managed). Layanan ini juga mendefinisikan izin IAM. Panggilan akan gagal tanpanya.
    * `anthropic-managed-claude.cloudpartnerservices.goog` adalah layanan Marketplace yang mengatribusikan penggunaan proyek ke langganan Anda.

    ```bash CLI
    gcloud services enable claude.googleapis.com \
      anthropic-managed-claude.cloudpartnerservices.goog \
      --project=my-project-id
    ```

    Ganti `my-project-id` dengan ID proyek Anda.

    Anda juga dapat mengaktifkan keduanya dari halaman Claude atau dari **APIs & Services**. Pengaktifan adalah langkah satu kali untuk setiap proyek. Untuk memeriksa bahwa kedua layanan telah diaktifkan, jalankan `gcloud services list --enabled --project=my-project-id` dan cari kedua nama tersebut.
  </Step>

  <Step title="Menyiapkan organisasi Anthropic Anda">
    1. Di halaman Claude, klik **Activate**.
    2. Dalam alur penyiapan Anthropic, masukkan alamat email kontak.
    3. Buka tautan penyiapan yang dikirim ke alamat tersebut.
    4. Isi nama organisasi, jenis entitas, negara, dan tujuan penggunaan.
    5. Terima Ketentuan Layanan Komersial dan Kebijakan Penggunaan Anthropic.

    Anthropic menggunakan alamat kontak untuk penyiapan dan pemberitahuan layanan. Jika Anda [mengaktifkan kesiapan HIPAA](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#hipaa-readiness), Anthropic juga mencatat alamat ini bersama penerimaan Anda atas “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA. Untuk cara orang membuka Claude Console setelah penyiapan, lihat [Menggunakan Claude Console](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console).
  </Step>

  <Step title="Membuka Claude Console">
    Ketika organisasi Anthropic Anda aktif, tombol di halaman Claude berubah menjadi **Open Claude Console**. Klik tombol tersebut. Google Cloud memeriksa akses IAM Anda. Kemudian browser Anda dialihkan ke `platform.claude.com`. Anda masuk ke organisasi baru tersebut.

    Jika Google meminta Anda untuk mengizinkan Claude Console, lihat [Mengizinkan Claude Console di Google Workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#allow-the-claude-console-in-google-workspace).

    Selagi Anda berada di Claude Console, [temukan ID workspace Anda](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#find-your-workspace-id) dan salin. Setiap orang yang memanggil Claude Models on Google Cloud (Anthropic managed) memerlukannya. Teruskan ID tersebut kepada developer Anda.
  </Step>
</Steps>

Untuk menambahkan proyek lain, ulangi langkah-langkah ini di proyek tersebut, mulai dari langkah 2.

### Pemecahan masalah penyiapan akun

Jika Anda mengalami salah satu masalah berikut saat menyiapkan Claude Models on Google Cloud (Anthropic managed), terapkan perbaikannya:

* **`gcloud services enable` tidak dapat menemukan `anthropic-managed-claude.cloudpartnerservices.goog`:** Jalankan perintah sebagai akun yang menyelesaikan pembelian Marketplace, atau hubungi perwakilan akun Anthropic Anda.
* **Error izin pada panggilan API pertama Anda:** Periksa bahwa `claude.googleapis.com` telah diaktifkan pada proyek yang Anda panggil. Periksa bahwa pemanggil memiliki `roles/claude.user` atau `roles/claude.admin` pada proyek tersebut. Untuk apa yang diizinkan setiap peran, lihat [Peran IAM](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles). Pemberian izin baru atau layanan yang baru diaktifkan dapat memerlukan waktu sejenak untuk berlaku.
* **“Sudah masuk dengan akun lain” setelah mengikuti tautan penyiapan:** Klik **Keluar dan lanjutkan**. Lalu gunakan alamat email yang Anda masukkan di langkah 3.
* **Tombol menampilkan “Finish Setup” alih-alih “Open Claude Console”:** Organisasi Anthropic Anda sudah ada, tetapi penyiapannya belum selesai. Seorang administrator harus menyelesaikan formulir detail organisasi.
* **“Access blocked” di halaman Google:** Minta administrator Google Workspace atau Cloud Identity Anda untuk mengikuti langkah-langkah di [Mengizinkan Claude Console di Google Workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#allow-the-claude-console-in-google-workspace).
* **Halaman Penggunaan tidak menampilkan data setelah panggilan API pertama Anda:** Data penggunaan dapat memerlukan beberapa menit untuk muncul di Claude Console.

## Mengelola akses

### Peran IAM

Claude Models on Google Cloud (Anthropic managed) memiliki tiga peran IAM yang telah ditentukan sebelumnya. Berikan peran pada proyek.

| Peran | Nama tampilan | Apa yang diizinkan |
| ----- | ----- | ----- |
| `roles/claude.viewer` | Claude Viewer | Setiap izin `get` dan `list` pada sumber daya workspace<br />Peran ini bersifat hanya-baca. |
| `roles/claude.user` | Claude User | Semua yang diizinkan `roles/claude.viewer`, ditambah membuat dan mengubah sumber daya workspace<br />Ini termasuk mengirim pesan dan menghitung token. Ini juga termasuk mengelola batch, file, skill, dan sumber daya Claude Managed Agents. |
| `roles/claude.admin` | Claude Admin | Semua yang diizinkan `roles/claude.user`, ditambah izin yang diperiksa pada organisasi Anthropic Anda<br />Rute tingkat organisasi bertindak pada organisasi Anthropic Anda secara keseluruhan, bukan pada satu workspace. |

Sebagai contoh, perintah berikut memungkinkan akun layanan memanggil Claude Models on Google Cloud (Anthropic managed):

```bash CLI
gcloud projects add-iam-policy-binding my-project-id \
  --member="serviceAccount:my-app@my-project-id.iam.gserviceaccount.com" \
  --role="roles/claude.user"
```

Untuk izin, peran yang telah ditentukan sebelumnya, dan jenis log audit, lihat [Izin IAM untuk Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/api/claude-models-on-google-cloud-anthropic-managed-iam-permissions).

Mengaktifkan `claude.googleapis.com` akan membuat service agent untuk proyek. Jangan hapus pemberian perannya. Menghapusnya akan menghentikan Claude Models on Google Cloud (Anthropic managed) agar tidak berfungsi di proyek tersebut.

### Menggunakan Claude Console

Dengan Claude Models on Google Cloud (Anthropic managed), Anda tidak dapat menggunakan alamat email untuk masuk ke organisasi Anthropic Anda. Sebagai gantinya, klik **Open Claude Console** di [halaman Claude](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#set-up-your-account) di Google Cloud console. Google Cloud IAM mengontrol siapa yang dapat membuka Claude Console. Dari tiga [peran IAM](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles) yang telah ditentukan sebelumnya, hanya `roles/claude.admin` pada proyek yang memungkinkan Anda membuka Claude Console.

#### Mengizinkan Claude Console di Google Workspace

Saat Anda membuka Claude Console, Google mungkin menampilkan layar persetujuan yang meminta Anda untuk mengizinkannya. Pilih akun Google yang Anda gunakan di Google Cloud console. Jika Google menampilkan kotak centang berlabel **See, create, edit, and delete your Anthropic-managed Claude Platform resources**, centang kotak tersebut, lalu klik **Continue**. Jika Anda tidak mencentangnya, Claude Console tidak dapat terhubung dan meminta Anda untuk mencoba lagi.

Layar persetujuan hanya berlaku untuk Claude Console, bukan untuk panggilan API dan SDK dari kode Anda sendiri. Jika Anda masuk dengan Workforce Identity Federation, Anda tidak akan mendapatkan layar persetujuan ini.

Google memperlakukan Claude Console sebagai aplikasi pihak ketiga. Administrator Google Workspace atau Cloud Identity Anda mengontrol pengaturan **Unconfigured third-party apps** di **Security > Access and data control > API controls > Settings** di Google Admin console. Jika pengaturan tersebut bukan **Allow users to access any third-party apps**, Google dapat memblokir orang alih-alih menampilkan layar persetujuan. Orang yang diblokir tidak dapat menggunakan Claude Console hingga administrator mengizinkannya. Administrator yang membatasi layanan Google mungkin juga perlu mengizinkannya.

Untuk mengizinkan Claude Console, administrator dengan hak istimewa **Service Settings** mengikuti langkah-langkah berikut di Google Admin console:

1. Buka **Security > Access and data control > API controls**.

2. Klik **Manage App Access**.

3. Di bawah **Configured apps**, klik **Configure new app**.

4. Masukkan ID klien berikut, lalu klik **Search**:

   ```text wrap
   713353885684-ipfv4m15r2hpjl35kb76napu1lghk3mc.apps.googleusercontent.com
   ```

5. Klik aplikasi tersebut di hasil pencarian.

6. Untuk **Scope**, pilih salah satu dari berikut ini, lalu klik **Continue**:

   * Untuk mencakup orang-orang dengan `roles/claude.admin`, klik **Select org units**, klik **Include organizations**, centang kotak untuk setiap unit organisasi tempat mereka berada, lalu klik **Select**.
   * Untuk mencakup semua orang, biarkan unit organisasi teratas tetap dipilih.

7. Untuk **Access to Google data**, pilih salah satu dari berikut ini, lalu klik **Continue**:

   * **Specific Google data:** Aplikasi hanya dapat meminta cakupan yang Anda tentukan. Tentukan semua cakupan berikut:

     * `openid`
     * `email` (juga ditulis `https://www.googleapis.com/auth/userinfo.email`)
     * `https://www.googleapis.com/auth/claude.api`

   * **Limited:** Aplikasi hanya dapat mengakses layanan Google yang tidak dibatasi. Pilih ini jika organisasi Anda tidak membatasi layanan Google apa pun.

   * **Trusted:** Aplikasi dapat mengakses semua layanan Google, baik yang dibatasi maupun yang tidak dibatasi. Pilih ini hanya jika Anda tidak dapat menggunakan satu pun dari opsi sebelumnya. Claude Console hanya meminta cakupan yang tercantum sebelumnya, tetapi **Trusted** tidak membatasinya pada cakupan tersebut.

8. Tinjau pengaturan, lalu klik **Finish**.

Jika aplikasi sudah tercantum di bawah **Configured apps**, ganti langkah 3–5: arahkan kursor ke aplikasi tersebut dan klik **Change access**. Jika seseorang telah meminta akses ke aplikasi tersebut, ganti langkah 2–5: klik **Apps pending review**, arahkan kursor ke aplikasi, dan klik **Configure access**. Lalu, buat pilihan yang sama seperti pada langkah 6 dan 7.

Perubahan dapat memerlukan waktu hingga 24 jam untuk berlaku. Untuk informasi lebih lanjut tentang pengaturan ini, lihat [Control which apps access Google Workspace data](https://knowledge.workspace.google.com/admin/apps/control-which-apps-access-google-workspace-data) di dokumentasi Google.

Google menampilkan halaman “Access blocked” kepada orang yang diblokir dengan kode error seperti `access_not_configured` atau `admin_policy_enforced`. Halaman tersebut dapat menampilkan pesan dari administrator atau menawarkan cara untuk meminta akses. Untuk menghapus pemblokiran, administrator mengikuti langkah-langkah di bagian ini.

### Workspace

Di Claude Models on Google Cloud (Anthropic managed), penyiapan membuat organisasi Anthropic Anda dengan satu workspace, yaitu Default Workspace. Untuk membuat lebih banyak workspace, [buka Claude Console](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console) dan buka **Pengaturan > Ruang kerja**. Di halaman yang sama, Anda dapat mengganti nama atau mengarsipkan workspace mana pun kecuali Default Workspace. Setiap workspace memiliki [ID workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#find-your-workspace-id) sendiri. File, skill, batch, sesi Claude Managed Agents, dan sumber daya workspace lainnya menjadi milik workspace yang ID-nya Anda [tetapkan untuk permintaan](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#project-location-and-workspace-resolution).

Anda memberikan [peran IAM](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles) pada proyek, sehingga sebuah peran berlaku untuk setiap workspace di proyek tersebut. Ketika tim memerlukan akses terpisah, berikan setiap tim proyek Google Cloud sendiri. Setiap proyek memiliki organisasi Anthropic sendiri, jadi ulangi [langkah-langkah penyiapan](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#set-up-your-account) di setiap proyek, mulai dari langkah 2.

## Sebelum melakukan panggilan API

Untuk memanggil Claude Models on Google Cloud (Anthropic managed), Anda memerlukan hal-hal berikut:

1. Proyek Google Cloud dengan langganan aktif dan organisasi Anthropic yang penyiapannya telah selesai. Lihat [Menyiapkan akun Anda](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#set-up-your-account).
2. [gcloud CLI](https://cloud.google.com/sdk/docs/install) yang terinstal, untuk pengembangan lokal.
3. Peran `roles/claude.user`, yang diberikan pada proyek kepada identitas yang melakukan panggilan.
4. Application Default Credentials untuk identitas tersebut. Lihat [Autentikasi](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#authentication).
5. ID proyek dan [ID workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#find-your-workspace-id) Anda.

Untuk memberikan peran tersebut ke akun Anda sendiri untuk pengembangan lokal, jalankan perintah berikut. Anda memerlukan izin untuk mengubah kebijakan IAM proyek.

```bash CLI
gcloud projects add-iam-policy-binding my-project-id \
  --member="user:you@example.com" \
  --role="roles/claude.user"
```

Ganti `my-project-id` dengan ID proyek Anda. Ganti `you@example.com` dengan alamat email akun Google Anda. Untuk melihat proyek yang digunakan gcloud, jalankan `gcloud config get-value project`. Untuk akun layanan dan peran lainnya, lihat [Peran IAM](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles).

### Menemukan ID workspace Anda

Untuk menemukan ID workspace Anda untuk Claude Models on Google Cloud (Anthropic managed), [buka Claude Console](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console) dan buka **Pengaturan > Ruang kerja**. ID tersebut diawali dengan `wrkspc_`. Jika Anda tidak dapat membuka Claude Console, minta seseorang yang dapat membukanya untuk mengirimkan ID tersebut kepada Anda.

Tetapkan proyek dan workspace sebagai variabel lingkungan agar klien SDK dan [CLI `ant`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart) dapat membacanya:

```bash CLI
export ANTHROPIC_GOOGLE_CLOUD_PROJECT="my-project-id"
export ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID="wrkspc_01AbCdEf23GhIj"
```

### Menginstal SDK

[Klien SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk Claude Models on Google Cloud (Anthropic managed) adalah `AnthropicGoogleCloud` (csharp: `AnthropicGoogleCloudClient`; go: `googlecloud.NewClient()`; java: `GoogleCloudBackend`; php: `Anthropic\GoogleCloud\Client`; ruby: `Anthropic::GoogleCloudClient`; rust: `google_cloud::Client`). Klien ini menyelesaikan kredensial Google Anda. Klien ini juga membangun base URL dari proyek, lokasi, dan ID workspace Anda.

<Note>
  Klien SDK untuk Claude Models on Google Cloud (Anthropic managed) masih dalam tahap beta.
</Note>

Instal paket yang menyediakan klien tersebut:

<Tabs>
  <Tab title="Python">
    ```bash
    pip install -U "anthropic[google_cloud]"
    ```
  </Tab>

  <Tab title="TypeScript">
    ```bash
    npm install @anthropic-ai/google-cloud-sdk
    ```
  </Tab>

  <Tab title="C#">
    ```bash
    dotnet add package Anthropic.GoogleCloud
    ```
  </Tab>

  <Tab title="Go">
    ```bash
    go get github.com/anthropics/anthropic-sdk-go/v2/googlecloud
    ```
  </Tab>

  <Tab title="Java">
    <Tabs>
      <Tab title="Gradle">
        ```kotlin
        implementation("com.anthropic:anthropic-java:3.27.0")
        implementation("com.anthropic:anthropic-java-google-cloud:3.27.0")
        ```
      </Tab>

      <Tab title="Maven">
        ```xml
        <dependency>
            <groupId>com.anthropic</groupId>
            <artifactId>anthropic-java</artifactId>
            <version>3.27.0</version>
        </dependency>
        <dependency>
            <groupId>com.anthropic</groupId>
            <artifactId>anthropic-java-google-cloud</artifactId>
            <version>3.27.0</version>
        </dependency>
        ```
      </Tab>
    </Tabs>
  </Tab>

  <Tab title="PHP">
    ```bash
    composer require anthropic-ai/sdk google/auth
    ```
  </Tab>

  <Tab title="Ruby">
    ```bash
    gem install anthropic googleauth
    ```
  </Tab>

  <Tab title="Rust">
    ```bash
    cargo add anthropic --features google-cloud
    cargo add tokio --features macros,rt-multi-thread
    ```
  </Tab>
</Tabs>

Untuk menggunakan `ant` CLI sebagai gantinya, [instal atau perbarui CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#installation) ke versi terbaru. Versi tanpa dukungan untuk Claude Models on Google Cloud (Anthropic managed) akan mengabaikan variabel `ANTHROPIC_GOOGLE_CLOUD_*`. Versi tersebut kemudian melakukan salah satu hal berikut:

* Mengirim permintaan ke Claude API dengan kredensial lain yang telah Anda siapkan
* Gagal dengan error autentikasi

## Melakukan permintaan

Claude Models on Google Cloud (Anthropic managed) menyajikan endpoint Claude API di bawah base URL yang menyebutkan proyek Anda, sebuah lokasi, dan workspace Anda:

```text wrap
https://claude.googleapis.com/v1/projects/{project}/locations/global/workspaces/{workspace}/invoke
```

[Rute tingkat organisasi](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles) di bawah `/v1/organizations/`, rute [profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles) di bawah `/v1/user_profiles`, dan rute di bawah `/v1/compliance/` menggunakan base URL tanpa workspace:

```text wrap
https://claude.googleapis.com/v1/projects/{project}/locations/global/claudeOrganization/invoke
```

Jika Anda tidak [menetapkan base URL](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#project-location-and-workspace-resolution), klien SDK versi terbaru akan memilih di antara keduanya untuk setiap permintaan.

Tambahkan path Claude API ke base URL. Sebagai contoh, [Messages API](https://platform.claude.com/docs/id/api/messages/create) berada di `.../invoke/v1/messages`. Tiga hal berbeda dari permintaan Claude API:

* **Base URL:** URL dengan cakupan proyek yang ditunjukkan sebelumnya, sebagai pengganti `https://api.anthropic.com`.
* **Autentikasi:** Header `Authorization: Bearer` dengan token akses Google. Jangan kirim header `x-api-key`.
* **Workspace:** ID workspace merupakan bagian dari URL. Jangan kirim header `anthropic-workspace-id`.

Semua hal lainnya sama seperti di Claude API, termasuk yang berikut:

* Header `anthropic-version` dan `anthropic-beta`
* Body permintaan
* Streaming
* Respons

Satu pengecualian adalah ukuran permintaan: permintaan Messages dan Token Counting memiliki batas yang lebih rendah. Untuk batas tersebut, lihat bagian [Batas ukuran permintaan](https://platform.claude.com/docs/id/api/overview#request-size-limits) di ikhtisar API.

Contoh kode di bagian lain dokumentasi ini membuat klien Claude API dan membaca kunci API. Untuk menjalankannya dengan Claude Models on Google Cloud (Anthropic managed), ganti impor dan konstruktor kliennya dengan yang ada di contoh berikut. Untuk contoh cURL, terapkan tiga perbedaan yang tercantum sebelumnya.

Sebelum menjalankan contoh-contoh ini, selesaikan langkah-langkah di [Sebelum melakukan panggilan API](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#before-making-api-calls). Jika Anda memiliki pengaturan zero data retention (ZDR), [periksa bahwa pengaturan tersebut berlaku untuk Claude Opus 5.6](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#data-retention) sebelum Anda memanggil model tersebut.

<CodeGroup>
  ```bash cURL
  curl "https://claude.googleapis.com/v1/projects/$ANTHROPIC_GOOGLE_CLOUD_PROJECT/locations/global/workspaces/$ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID/invoke/v1/messages" \
    -H "Authorization: Bearer $(gcloud auth application-default print-access-token)" \
    -H "content-type: application/json" \
    -H "anthropic-version: 2026-10-21" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [
        {"role": "user", "content": "Hello, Claude"}
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello, Claude"}'
  ```

  ```python Python
  from anthropic import AnthropicGoogleCloud

  client = AnthropicGoogleCloud()

  message = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
  )
  print(message)
  ```

  ```typescript TypeScript
  import { AnthropicGoogleCloud } from "@anthropic-ai/google-cloud-sdk";

  const client = new AnthropicGoogleCloud();

  const message = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }]
  });
  console.log(message);
  ```

  ```csharp C#
  using Anthropic.GoogleCloud;
  using Anthropic.Models.Messages;

  var client = new AnthropicGoogleCloudClient();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello, Claude" }]
  };

  var message = await client.Messages.Create(parameters);
  Console.WriteLine(message);
  ```

  ```go Go
  import (
  	"context"
  	"fmt"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  	"github.com/anthropics/anthropic-sdk-go/v2/googlecloud"
  )

  func main() {
  	client, err := googlecloud.NewClient(context.Background(), googlecloud.ClientConfig{})
  	if err != nil {
  		panic(err)
  	}

  	message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 1024,
  		Messages: []anthropic.MessageParam{
  			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, Claude")),
  		},
  	})
  	if err != nil {
  		panic(err)
  	}

  	fmt.Println(message)
  }
  ```

  ```java Java
  import com.anthropic.client.AnthropicClient;
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.googlecloud.backends.GoogleCloudBackend;
  import com.anthropic.models.messages.Message;
  import com.anthropic.models.messages.MessageCreateParams;
  import com.anthropic.models.messages.Model;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .backend(GoogleCloudBackend.fromEnv())
          .build();

      Message message = client.messages().create(
          MessageCreateParams.builder()
              .model(Model.CLAUDE_OPUS_5_6)
              .maxTokens(1024)
              .addUserMessage("Hello, Claude")
              .build()
      );

      IO.println(message);
  }
  ```

  ```php PHP
  use Anthropic\GoogleCloud\Client;
  use Anthropic\Messages\Model;

  $client = new Client();

  $message = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello, Claude']],
  );

  echo $message;
  ```

  ```ruby Ruby
  require "anthropic"

  client = Anthropic::GoogleCloudClient.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }]
  )

  puts message
  ```

  ```rust Rust
  use anthropic::{
      platforms::google_cloud,
      types::messages::{MessageCreateParams, MessageParam, Model},
  };

  let client = google_cloud::Client::from_env()?;

  let question = MessageParam::user("Hello, Claude");
  let params = MessageCreateParams::new(Model::ClaudeOpus5_6, [question], 1024);
  let message = client.messages().create(params).await?;
  println!("{message:#?}");
  ```
</CodeGroup>

Untuk memanggil API melalui HTTP mentah, kirim token akses dari Application Default Credentials. Di mesin yang memiliki gcloud CLI, `gcloud auth application-default print-access-token` akan mencetak satu token. Token akses berumur pendek, jadi buat token baru saat Anda membutuhkannya alih-alih menyimpannya. Untuk sumber kredensial lainnya, lihat [Autentikasi](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#authentication).

### ID model API

Claude Models on Google Cloud (Anthropic managed) menggunakan ID model yang sama dengan Claude API. Layanan ini menawarkan model-model berikut:

| Model | Model ID |
| :---- | :---- |
| Claude Fable 5.2 | `claude-fable-5-2` |
| Claude Mythos 5.2 ([limited availability](https://support.claude.com/articles/14604842)) | `claude-mythos-5-2` |
| Claude Fable 5.1 | `claude-fable-5-1` |
| Claude Mythos 5.1 ([limited availability](https://support.claude.com/articles/14604842)) | `claude-mythos-5-1` |
| Claude Fable 5 | `claude-fable-5` |
| Claude Mythos 5 ([limited availability](https://support.claude.com/articles/14604842)) | `claude-mythos-5` |
| Claude Opus 5.6 | `claude-opus-5-6` |
| Claude Opus 5.5 | `claude-opus-5-5` |
| Claude Opus 5 | `claude-opus-5` |
| Claude Opus 4.8 | `claude-opus-4-8` |
| Claude Opus 4.7 | `claude-opus-4-7` |
| Claude Opus 4.6 | `claude-opus-4-6` |
| Claude Opus 4.5 ([deprecated](https://platform.claude.com/docs/id/about-claude/model-deprecations)) | `claude-opus-4-5-20251101` |
| Claude Sonnet 5.6 | `claude-sonnet-5-6` |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` |
| Claude Sonnet 5 | `claude-sonnet-5` |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` |
| Claude Haiku 5.5 | `claude-haiku-5-5` |
| Claude Haiku 4.5 | `claude-haiku-4-5-20251001` |

Claude Models on Google Cloud (Anthropic managed) mengikuti jadwal siklus hidup Claude API. Untuk tanggal-tanggalnya, lihat [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations). Untuk membandingkan model, lihat [Ikhtisar model](https://platform.claude.com/docs/id/models/overview).

Permintaan untuk model yang tidak dapat diakses oleh organisasi Anthropic Anda akan mengembalikan [404 `not_found_error`](https://platform.claude.com/docs/id/api/errors#http-errors).

## Resolusi proyek, lokasi, dan workspace

Klien untuk Claude Models on Google Cloud (Anthropic managed) menerima pengaturan dalam tabel berikut. Nilai yang Anda berikan saat membuat klien lebih diutamakan daripada variabel lingkungan. Untuk menetapkan proyek dan ID workspace secara eksplisit, berikan `project` (go: `Project`; java, rust: `.project()`; csharp: `GoogleCloudClientOptions.Project`; cli: `--google-cloud-project`) dan `workspace_id` (typescript, php: `workspaceId`; go: `WorkspaceID`; java: `.workspaceId()`; csharp: `GoogleCloudClientOptions.WorkspaceId`; cli: `--google-cloud-workspace-id`; rust: `.workspace_id()`).

| Pengaturan | Variabel lingkungan | Jika tidak ditetapkan |
| ----- | ----- | ----- |
| ID proyek | `ANTHROPIC_GOOGLE_CLOUD_PROJECT`, lalu `GOOGLE_CLOUD_PROJECT` | Proyek yang dilaporkan Application Default Credentials, jika jenis kredensial membawanya |
| ID workspace | `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID` | Klien memunculkan error kecuali Anda menetapkan base URL. [Rute tingkat organisasi](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles), rute [profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles), dan rute di bawah `/v1/compliance/` tidak memerlukan ID workspace. |
| Lokasi | `ANTHROPIC_GOOGLE_CLOUD_LOCATION` | `global` |
| Base URL | `ANTHROPIC_GOOGLE_CLOUD_BASE_URL` | Diturunkan dari proyek, lokasi, dan ID workspace |

Biarkan lokasi tetap `global`. Lokasi terpisah dari tempat inferensi dijalankan, jadi untuk inferensi khusus AS, tetapkan `inference_geo: "us"` pada setiap permintaan, seperti yang dijelaskan di [Residensi data](https://platform.claude.com/docs/id/manage-claude/data-residency#inference-geo).

`ant` CLI menerima pengaturan yang sama sebagai flag:

* **ID proyek:** `--google-cloud-project`
* **ID workspace:** `--google-cloud-workspace-id`
* **Lokasi:** `--google-cloud-location`
* **Base URL:** `--google-cloud-base-url`

CLI menggunakan Claude Models on Google Cloud (Anthropic managed) ketika proyek, ID workspace, atau lokasi ditetapkan. Menetapkan `GOOGLE_CLOUD_PROJECT`, base URL, atau keduanya tidaklah cukup.

## Autentikasi

Setiap permintaan ke Claude Models on Google Cloud (Anthropic managed) membawa token akses Google OAuth 2.0 dalam header `Authorization: Bearer`. Token tersebut memiliki cakupan `https://www.googleapis.com/auth/cloud-platform`.

Google Cloud menangani akses. Gateway-nya di `claude.googleapis.com` melakukan hal berikut untuk setiap permintaan:

1. Memeriksa kredensial Google Cloud Anda.
2. Memeriksa bahwa pemanggil memiliki izin IAM yang diperlukan permintaan. Jika pemanggil tidak memilikinya, Google Cloud mengembalikan error HTTP 403.
3. Meneruskan permintaan ke Anthropic. Anthropic memvalidasi permintaan tersebut.

Untuk memberikan izin, lihat [Peran IAM](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles).

Klien SDK mendapatkan token dari [Application Default Credentials](https://cloud.google.com/docs/authentication/application-default-credentials) (ADC). Sumber kredensial apa pun yang didukung ADC dapat digunakan:

* **Pengembangan lokal:** Jalankan `gcloud auth application-default login`.
* **Di Google Cloud:** Klien secara otomatis menggunakan akun layanan yang terpasang pada workload, misalnya di Compute Engine, GKE, atau Cloud Run.
* **File kunci akun layanan:** Tetapkan `GOOGLE_APPLICATION_CREDENTIALS` ke path-nya.
* **Workload Identity Federation dan impersonasi akun layanan:** Konfigurasikan seperti yang Anda lakukan untuk Google Cloud API mana pun.

Periksa bahwa ADC berfungsi:

```bash CLI
gcloud auth application-default print-access-token
```

Claude Models on Google Cloud (Anthropic managed) tidak menggunakan kunci API. Di Claude Console, Anda tidak dapat membuat kunci API untuk organisasi Anthropic yang dibuat oleh penyiapan. Klien SDK untuk Claude Models on Google Cloud (Anthropic managed) mengabaikan variabel lingkungan berikut:

* `ANTHROPIC_API_KEY`
* `ANTHROPIC_AUTH_TOKEN`
* `ANTHROPIC_BASE_URL`

### Prioritas kredensial

Klien SDK untuk Claude Models on Google Cloud (Anthropic managed) memeriksa kredensial dalam urutan berikut. Klien menggunakan yang pertama kali ditemukannya:

1. Penyedia token yang Anda berikan sebagai `token_provider` (typescript: `bearerTokenProvider`; csharp: `GoogleCloudClientOptions.TokenProvider`; go: `TokenSource`; java: `.bearerTokenSupplier()`; php: `tokenProvider`; rust: `Auth::token_provider()`) saat Anda membuat klien. Ini adalah fungsi atau sumber token yang mengembalikan token akses. Klien meminta token darinya pada setiap permintaan. Caching dan penyegaran token menjadi tanggung jawab Anda.
2. Objek kredensial Google yang Anda berikan sebagai `credentials` (typescript: `googleAuth`; csharp: `GoogleCloudClientOptions.GoogleCredential`; java: `.googleCredentials()`; php: `googleCredentials`; ruby: `google_credentials`; rust: `.auth(credentials)`) saat Anda membuat klien. Go SDK tidak memiliki opsi ini.
3. Application Default Credentials.

Go dan Java berbeda dari SDK lainnya:

* **Go:** Untuk opsi 1, klien menerima `oauth2.TokenSource`. Klien melakukan caching token hingga token kedaluwarsa.
* **Java:** Gunakan `GoogleCloudBackend.fromEnv()` untuk membaca Application Default Credentials dan variabel lingkungan di [Resolusi proyek, lokasi, dan workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#project-location-and-workspace-resolution).

Klien tidak memiliki variabel lingkungan sendiri untuk kredensial. Gunakan `GOOGLE_APPLICATION_CREDENTIALS` milik ADC sebagai gantinya.

Jika permintaan Anda melewati proxy yang melampirkan token untuk Anda, tetapkan `skip_auth` (typescript, php: `skipAuth`; go: `SkipAuth`; java: `.skipAuth()`; csharp: `GoogleCloudClientOptions.SkipAuth`; rust: `.auth(Auth::None)`). Klien kemudian tidak mengirim header `Authorization`. Anda tidak dapat menggabungkan pengaturan ini dengan opsi kredensial sebelumnya.

Ketika `ant` CLI menggunakan Claude Models on Google Cloud (Anthropic managed), CLI selalu mendapatkan token dari Application Default Credentials. CLI tidak menerima penyedia token, objek kredensial, atau pengaturan untuk melewati autentikasi.

Sebelum Anda menggunakan `ant` dengan Claude Models on Google Cloud (Anthropic managed), pastikan tidak ada satu pun dari berikut ini yang ditetapkan:

* Kunci API

* Token autentikasi

* [Profil konfigurasi](https://platform.claude.com/docs/id/manage-claude/wif-reference#profile-configuration-file) yang disebutkan oleh `--profile` atau `ANTHROPIC_PROFILE`

* Salah satu variabel federasi Anthropic:

  * `ANTHROPIC_FEDERATION_RULE_ID`
  * `ANTHROPIC_ORGANIZATION_ID`
  * `ANTHROPIC_SERVICE_ACCOUNT_ID`
  * `ANTHROPIC_IDENTITY_TOKEN`
  * `ANTHROPIC_IDENTITY_TOKEN_FILE`

Jika salah satunya ditetapkan, CLI dapat menggunakannya alih-alih pengaturan Google Cloud dari [Menemukan ID workspace Anda](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#find-your-workspace-id). CLI juga dapat berhenti dengan error. Misalnya, CLI berhenti jika hanya sebagian variabel federasi yang ditetapkan atau profil tersebut tidak ada. Ketika lebih dari satu kredensial ditetapkan, CLI mencetak catatan yang menyebutkan kredensial yang digunakannya.

Biarkan juga `ANTHROPIC_WORKSPACE_ID` dan flag `--workspace-id` tidak ditetapkan. CLI tetap mengirim nilai tersebut sebagai header `anthropic-workspace-id`. Permintaan ke Claude Models on Google Cloud (Anthropic managed) tidak boleh membawa header tersebut. Tetapkan workspace dengan `--google-cloud-workspace-id` atau `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID` sebagai gantinya.

Seperti klien SDK, CLI tidak mengirim permintaan untuk Claude Models on Google Cloud (Anthropic managed) ke `--base-url` atau `ANTHROPIC_BASE_URL`.

## Dukungan fitur

Bagian-bagian berikut mencantumkan fitur yang tersedia di Claude Models on Google Cloud (Anthropic managed):

* **[Fitur Messages API](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#messages-api-features):** Kemampuan model, alat, manajemen konteks, file, dan skill
* **[Fitur Claude Managed Agents](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#claude-managed-agents):** Agen, sesi, sandbox, dan deployment terjadwal
* **[Claude Code](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#claude-code):** Penyiapan dan ketersediaan fitur
* **[Administrasi dan kepatuhan](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#administration-and-compliance):** Workspace, profil pengguna, API pelaporan dan kepatuhan, kunci enkripsi, dan opsi penanganan data

Untuk fitur yang tidak didukung, lihat bagian [Fitur yang tidak didukung](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#features-not-supported). Jika tidak ada satu pun dari bagian ini yang mencantumkan fitur yang Anda butuhkan, tanyakan kepada perwakilan akun Anthropic Anda apakah fitur tersebut tersedia.

Untuk memeriksa model mana yang mendukung suatu fitur, lihat bagian **Ketersediaan** di halaman fitur tersebut.

### Fitur Messages API

[Messages API](https://platform.claude.com/docs/id/api/messages/create), [Models API](https://platform.claude.com/docs/id/api/models/list), dan fitur-fitur berikut tersedia di Claude Models on Google Cloud (Anthropic managed):

* [Alat advisor](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool) (Beta)
* [Agent Skills](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview)
  * [Skill Kustom](https://platform.claude.com/docs/id/build-with-claude/skills-guide#managing-custom-skills)
  * [Agent Skills siap pakai](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview#pre-built-agent-skills)
* [Alat bash](https://platform.claude.com/docs/id/agents-and-tools/tool-use/bash-tool)
* [Pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing)
* [Toolset SDK penggunaan browser dan komputer](https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-sdk) (Beta)
* [Alat penggunaan browser](https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-tool)
* [Kutipan](https://platform.claude.com/docs/id/build-with-claude/citations)
* [Penolakan pengklasifikasi](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback)
  * [Fallback sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback) (Beta)
  * [Kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) (Beta)
  * [Fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback) (Beta)
* [Alat eksekusi kode](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool)
* [Alat penggunaan komputer](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool)
* [Pengeditan konteks](https://platform.claude.com/docs/id/build-with-claude/context-editing) (Beta)
* [Alat kustom](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools)
  * [Alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools)
* [Residensi data](https://platform.claude.com/docs/id/manage-claude/data-residency)
* [Effort](https://platform.claude.com/docs/id/build-with-claude/effort)
  * [Effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message) (Beta)
* [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) (Beta)
  * [Enterprise Frontier Safeguards untuk lalu lintas pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms) (Beta)
  * [API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api) (Beta)
* [Mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode)
* [Files API](https://platform.claude.com/docs/id/build-with-claude/files)
* [Penggunaan alat paksa](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools#forcing-tool-use)
* [Konektor MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector) (Beta)
  * [Helper MCP sisi klien](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector#client-side-mcp-helpers) (Beta)
* [Alat memori](https://platform.claude.com/docs/id/agents-and-tools/tool-use/memory-tool)
  * [Helper alat memori](https://platform.claude.com/docs/id/agents-and-tools/tool-use/memory-tool#implement-the-memory-handler) (Beta)
* [Streaming pesan](https://platform.claude.com/docs/id/build-with-claude/streaming)
  * [Streaming alat fine-grained](https://platform.claude.com/docs/id/agents-and-tools/tool-use/fine-grained-tool-streaming)
* [Thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads) (Beta)
* [Pesan sistem di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages)
  * [Perubahan alat di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#mid-conversation-tool-changes) (Beta)
  * [Pesan sistem lingkup giliran](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#turn-scoped-system-messages) (Beta)
* [Dukungan multibahasa](https://platform.claude.com/docs/id/build-with-claude/multilingual-support)
* [Compaction sesuai permintaan](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand) (Beta)
  * [Helper compaction tool runner](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand#compact-in-a-loop) (Beta)
* [OpenTelemetry](https://platform.claude.com/docs/id/manage-claude/opentelemetry)
  * [Tracing API](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api)
  * [Tracing SDK](https://platform.claude.com/docs/id/manage-claude/opentelemetry/sdk)
* [Penggunaan alat paralel](https://platform.claude.com/docs/id/agents-and-tools/tool-use/parallel-tool-use)
* [Dukungan PDF](https://platform.claude.com/docs/id/build-with-claude/pdf-support)
* [Pemanggilan alat secara programatik](https://platform.claude.com/docs/id/agents-and-tools/tool-use/programmatic-tool-calling)
* [Caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching)
  * [Durasi 1 jam](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#1-hour-cache-duration)
  * [Durasi 5 menit (default)](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#how-prompt-caching-works)
  * [Caching otomatis](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#automatic-caching)
  * [Diagnostik cache](https://platform.claude.com/docs/id/build-with-claude/cache-diagnostics)
  * [Breakpoint cache eksplisit](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#explicit-cache-breakpoints)
* [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption) (Beta)
* [Middleware SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/middleware)
* [Hasil pencarian](https://platform.claude.com/docs/id/build-with-claude/search-results)
* [Penolakan streaming](https://platform.claude.com/docs/id/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals)
* [Output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs)
  * [Penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use)
  * [Helper output terstruktur bertipe](https://platform.claude.com/docs/id/build-with-claude/structured-outputs#usage)
* [Anggaran tugas](https://platform.claude.com/docs/id/build-with-claude/task-budgets) (Beta)
* [Alat editor teks](https://platform.claude.com/docs/id/agents-and-tools/tool-use/text-editor-tool)
* [Pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking)
  * [Pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive)
  * [Pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking)
  * [Pemikiran berselang](https://platform.claude.com/docs/id/build-with-claude/thinking/interleaved)
  * [Pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking)
  * [Pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates) (Beta)
  * [Judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/titles) (Beta)
  * [Menonaktifkan pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off)
* [Compaction ambang batas](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold) (Beta)
* [Penghitungan token](https://platform.claude.com/docs/id/build-with-claude/token-counting)
* [Tool runner](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner) (Beta)
* [Alat pencarian alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-search-tool)
* [Vision (gambar)](https://platform.claude.com/docs/id/build-with-claude/vision)
* [Pembatasan domain web](https://platform.claude.com/docs/id/managed-agents/tools-web-restrictions)
* [Alat web fetch](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-fetch-tool)
  * [Pemfilteran dinamis](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-fetch-tool#dynamic-filtering)
* [Alat pencarian web](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-search-tool)
  * [Pemfilteran dinamis](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-search-tool#dynamic-filtering)

### Claude Managed Agents

[Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) tersedia melalui Claude Models on Google Cloud (Anthropic managed), termasuk [sesi](https://platform.claude.com/docs/id/managed-agents/sessions) dan fitur-fitur berikut:

* [Konfigurasi agen](https://platform.claude.com/docs/id/managed-agents/agent-setup) (Beta)
* [Alat asinkron di Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/async-tools) (Beta)
* [Sandbox cloud](https://platform.claude.com/docs/id/managed-agents/environments) (Beta)
* [Delta event](https://platform.claude.com/docs/id/managed-agents/event-deltas) (Beta)
* [Akses GitHub](https://platform.claude.com/docs/id/managed-agents/github) (Beta)
* [Memory store](https://platform.claude.com/docs/id/managed-agents/memory) (Beta)
* [Orkestrasi multiagen](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration) (Beta)
  * [Alur kerja dinamis](https://platform.claude.com/docs/id/managed-agents/workflow-runs) (Beta)
  * [Thread sesi](https://platform.claude.com/docs/id/managed-agents/session-threads) (Beta)
* [Outcome](https://platform.claude.com/docs/id/managed-agents/define-outcomes) (Beta)
* [Kebijakan izin](https://platform.claude.com/docs/id/managed-agents/permission-policies) (Beta)
* [Deployment terjadwal](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments) (Beta)
* [Sandbox yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes) (Beta)
* [Anggaran sesi](https://platform.claude.com/docs/id/managed-agents/budgets) (Beta)
* [Vault](https://platform.claude.com/docs/id/managed-agents/vaults) (Beta)

Beberapa [fitur Messages API](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#messages-api-features), seperti Files API dan konektor MCP, juga berfungsi dengan Claude Managed Agents. Untuk detailnya, lihat bagian **Ketersediaan** di halaman fitur tersebut.

Jika Anda berencana menggunakan sandbox self-hosted, baca entri tentang memory store dan worker di bagian [Fitur yang tidak didukung](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#features-not-supported).

#### Saat Anda mencabut akses

Akses diperiksa saat sesi atau deployment dibuat, bukan saat sedang berjalan:

* **Sesi yang sedang berjalan tetap berjalan.** Jika Anda mencabut akses Google Cloud dari identitas yang membuat sesi, sesi tersebut tidak berhenti.
* **Deployment terjadwal tetap berjalan.** Deployment tidak memeriksa ulang akses pembuatnya pada setiap eksekusi terjadwal. Untuk menghentikannya, jeda, perbarui, atau arsipkan deployment tersebut.

Untuk menghentikan sesi yang sedang berjalan, ikuti langkah-langkah berikut:

1. Kirimkan [event `user.interrupt`](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#interrupt-the-agent) ke sesi tersebut. Jangan kirim event `user.message` setelahnya.
2. Tunggu hingga status sesi menjadi `idle`.
3. Jika Anda tidak lagi membutuhkan sesi tersebut, arsipkan atau hapus sesi tersebut.

Ketika Anda menghapus pengguna atau merotasi akun layanan, tinjau sesi dan deployment yang dibuat oleh identitas tersebut.

### Claude Code

Anda dapat menggunakan Claude Code dengan proyek Google Cloud Anda. Untuk langkah-langkah penyiapan dan ketersediaan fitur, lihat [Claude Code dengan Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/en/claude-models-on-google-cloud-anthropic-managed).

### Administrasi dan kepatuhan

Hal-hal berikut juga tersedia di Claude Models on Google Cloud (Anthropic managed):

* [Workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#workspaces), di Claude Console dan melalui [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api#cloud-platforms)
* [Profil pengguna untuk atribusi pelanggan akhir](https://platform.claude.com/docs/id/manage-claude/user-profiles)
* [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api) (beta)
* [API Penggunaan dan Biaya](https://platform.claude.com/docs/id/manage-claude/usage-cost-api) (lama), hanya endpoint penggunaan
* [Rate Limits API](https://platform.claude.com/docs/id/manage-claude/rate-limits-api), untuk membaca batas
* [Batas pengeluaran organisasi dan workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#spend-limits) di Claude Console
* [Pengaturan Compliance API](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#compliance-api) di Claude Console
* [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) melalui API (lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access))
* [API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api?cloud=gcp#get-access) (beta)
* [Kunci enkripsi yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/cmek) (CMEK), dengan kunci Google Cloud KMS
* [Zero data retention](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#data-retention) (retensi data nol), atau ZDR, berdasarkan permintaan
* [Kesiapan HIPAA](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#hipaa-readiness)

Endpoint workspace, penggunaan, biaya, dan batas laju, Activity Feed, serta API Safety Cases menggunakan [base URL tanpa workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests). Dari tiga [peran IAM](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles) yang telah ditentukan sebelumnya, hanya `roles/claude.admin` yang mengizinkan panggilan penggunaan, biaya, dan API Safety Cases.

#### Compliance API

Selama [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) nonaktif, Compliance API tidak mencatat event aktivitas. Anda tidak dapat memulihkan event tersebut nanti. Untuk hal lain yang diubah oleh pengaturan ini, lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access).

Untuk mengubah pengaturan Compliance API untuk organisasi Anthropic yang dibuat oleh penyiapan, ikuti langkah-langkah berikut:

1. [Buka Claude Console](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console).
2. Buka [Kepatuhan di Claude Console](https://platform.claude.com/data-controls/compliance) (`platform.claude.com/data-controls/compliance`).
3. Gunakan toggle **Compliance API**.

#### Kunci enkripsi yang dikelola pelanggan

Untuk menggunakan kunci Google Cloud KMS Anda sendiri dengan organisasi Anthropic yang dibuat oleh penyiapan, ikuti langkah-langkah berikut:

1. Hubungi perwakilan akun Anthropic Anda untuk mengaktifkan CMEK bagi organisasi tersebut. Untuk detailnya, lihat [Siapa yang dapat menggunakan CMEK](https://platform.claude.com/docs/id/manage-claude/cmek#availability).
2. [Buka Claude Console](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console).
3. Ikuti [Menyiapkan CMEK dengan Google Cloud KMS](https://platform.claude.com/docs/id/manage-claude/cmek-google-cloud-kms) untuk membuat, menambahkan, memverifikasi, dan melampirkan kunci. Untuk langkah-langkah di Claude Console, gunakan tab **Claude Platform** di halaman tersebut.

#### Kesiapan HIPAA

Kesiapan HIPAA tersedia di Claude Models on Google Cloud (Anthropic managed). Untuk mengaktifkannya di Claude Console, Anda memerlukan hal-hal berikut:

* **Harga yang dinegosiasikan:** Organisasi Anda memerlukan harga yang dinegosiasikan dengan Anthropic yang masih aktif. Setelah harga Anda berlaku, kartu **Kepatuhan HIPAA** di Claude Console dapat memerlukan waktu satu hari atau lebih untuk muncul.
* **Organisasi tanpa ZDR:** Jika organisasi Anda memiliki pengaturan zero data retention (ZDR), siapkan organisasi terpisah di proyek Google Cloud lain. Organisasi terpisah tersebut juga memerlukan harga yang dinegosiasikan dengan Anthropic yang masih aktif.
* **Peran `roles/claude.admin`:** [Buka Claude Console](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console) dengan peran ini.

Jika organisasi Anda tidak memenuhi persyaratan ini atau kartu **Kepatuhan HIPAA** masih tidak muncul, hubungi perwakilan akun Anthropic Anda atau [tim penjualan Anthropic](https://claude.com/contact-sales).

Kesiapan HIPAA berlaku untuk seluruh organisasi Anda, dan tidak terbawa dari organisasi Anthropic lain. Sebelum Anda mengaktifkannya, periksa [tabel kelayakan fitur](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility) dan [Apa yang tidak dicakup kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#what-hipaa-readiness-does-not-cover). Untuk persyaratan, fitur yang tercakup, dan hal yang perlu dikonfirmasi dengan perwakilan akun Anthropic Anda, lihat [Panduan Implementasi HIPAA](https://trust.anthropic.com/resources).

<Warning>
  Setelah Anda mengaktifkan kesiapan HIPAA untuk organisasi Anda, konfigurasi tersebut bersifat permanen. Administrator tidak dapat menonaktifkannya.
</Warning>

Untuk menerima “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, milik Anthropic, ikuti langkah-langkah di [Aktifkan di Console (BAA standar)](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#enable-in-the-console-standard-baa).

Saat Anda menerima BAA, Anthropic mengirimkan catatan penerimaan Anda melalui email ke alamat email yang dimasukkan selama [penyiapan akun](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#set-up-your-account). Perhatikan hal-hal berikut:

* **Salinan untuk alamat kedua:** Sebelum Anda menerima BAA, Anda dapat memasukkan satu alamat lagi dalam domain yang sama dengan alamat penyiapan akun. Jika alamat penyiapan akun menggunakan penyedia email publik, Anda tidak dapat menambahkan alamat kedua.
* **Kunci enkripsi yang dikelola pelanggan:** Jika ada workspace yang memiliki [kunci enkripsi yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/cmek), Anthropic mungkin tidak mengirimkan catatan tersebut melalui email. Setelah Anda menerima perjanjian, unduh BAA dari kartu tersebut sebagai gantinya.

### Akses ke fitur beta

Beberapa fitur beta hanya terbuka untuk organisasi tertentu. Untuk menggunakannya, organisasi Anthropic yang dibuat oleh penyiapan memerlukan aksesnya sendiri.

### Fitur yang tidak didukung

Hal-hal berikut tidak didukung di Claude Models on Google Cloud (Anthropic managed):

* **Kunci API, termasuk kunci Admin API:** Lakukan autentikasi dengan [kredensial Google Cloud](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#authentication) sebagai gantinya.
* **Masuk dengan Claude (beta):** Untuk mendukung [masuk dengan Claude](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude), buat aplikasi Anda di organisasi pada Claude API pihak pertama sebagai gantinya.
* **Tunnel MCP:** [Tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/overview) tidak tersedia di Claude Models on Google Cloud (Anthropic managed).
* **[Memory store di sandbox self-hosted](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-memory):** Di Claude Models on Google Cloud (Anthropic managed), memory store tidak didukung di sandbox self-hosted. Untuk menggunakannya, jalankan sesi di [environment cloud](https://platform.claude.com/docs/id/managed-agents/environments).
* **Worker sandbox self-hosted yang sudah jadi:** [Worker self-hosted](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-workers) di `ant` CLI dan di SDK Python, TypeScript, dan Go tidak mendukung Claude Models on Google Cloud (Anthropic managed). Sebagai gantinya, implementasikan worker Anda sendiri yang memanggil [endpoint Environments Work](https://platform.claude.com/docs/id/api/beta/environments/work) secara langsung. Untuk peran dan izin yang dibutuhkan worker Anda, lihat [izin IAM untuk environment](https://platform.claude.com/docs/id/api/claude-models-on-google-cloud-anthropic-managed-iam-permissions#environments).
* **Linked billing (beta):** [Linked billing](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing) tidak tersedia di Claude Models on Google Cloud (Anthropic managed).
* **Workload authorization grants (beta):** [Workload authorization grants](https://platform.claude.com/docs/id/managed-agents/workload-authorization-grants) tidak tersedia di Claude Models on Google Cloud (Anthropic managed).

### Jendela konteks

Ukuran “context window” (jendela konteks) di Claude Models on Google Cloud (Anthropic managed) sama dengan di Claude API. Untuk batas setiap model, lihat [Jendela konteks](https://platform.claude.com/docs/id/build-with-claude/context-windows).

## Penagihan, batas laju, dan logging

### Batas laju

Anthropic mengelola “rate limit” (batas laju) untuk Claude Models on Google Cloud (Anthropic managed). Untuk cara batas laju diukur dan dilaporkan, lihat [Batas laju](https://platform.claude.com/docs/id/api/rate-limits).

Claude Models on Google Cloud (Anthropic managed) juga tunduk pada [“ramp limits” (batas ramp)](https://platform.claude.com/docs/id/api/rate-limits#ramp-limits), yang membatasi seberapa cepat penggunaan token organisasi Anthropic Anda pada sebuah model dapat bertambah.

Untuk melihat batas laju organisasi Anda, [buka Claude Console](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console) dan buka [Batas laju di Claude Console](https://platform.claude.com/spending/rate-limits) (`platform.claude.com/spending/rate-limits`). Badge di halaman tersebut menampilkan **Tingkat Custom** untuk setiap organisasi di Claude Models on Google Cloud (Anthropic managed), apa pun [tingkat penggunaannya](https://platform.claude.com/docs/id/api/rate-limits#about-rate-limits).

Untuk membaca batas Anda dari kode, gunakan [Rate Limits API](https://platform.claude.com/docs/id/manage-claude/rate-limits-api).

Untuk meminta batas yang lebih tinggi, gunakan formulir di Claude Console:

1. Di halaman **Batas laju**, klik **Minta batas lebih tinggi**.

   <Frame caption="Tombol tersebut berada di kanan atas halaman Rate limits (Batas laju).">
     ![Header halaman Rate limits di Claude Console, dengan badge Custom tier dan tombol Request higher limits.](https://platform.claude.com/docs/images/rate-limits/request-higher-limits-button.png)
   </Frame>

2. Isi setiap field. Perkiraan kasar sudah cukup untuk angka-angkanya:

   * Di **Model mana?**, pilih model yang memerlukan batas lebih tinggi.
   * Di bawah **Puncak token per menit**, masukkan puncak token **Input** dan **Output** Anda (bukan total harian). Di **Input**, jangan sertakan token yang dibaca dari cache. Untuk sebagian besar model, token tersebut tidak dihitung terhadap batas token input (lihat [ITPM yang sadar cache](https://platform.claude.com/docs/id/api/rate-limits#cache-aware-itpm)). Angka-angka tersebut berlaku untuk setiap model yang Anda pilih. Jika sebuah model memerlukan angka yang berbeda, tambahkan di field berikutnya.
   * Di **Apa yang Anda bangun, dan mengapa Anda memerlukan batas lebih tinggi?**, jelaskan kasus penggunaan Anda dan alasan Anda memerlukan batas lebih tinggi. Jika Anda memerlukan [batas pengeluaran bulanan](https://platform.claude.com/docs/id/api/rate-limits#spend-limits) yang lebih tinggi, sebutkan hal tersebut di sini.
   * Di **Perkiraan pengeluaran bulanan**, masukkan bilangan bulat dalam dolar AS.
   * Di **Email kontak**, masukkan satu alamat email untuk balasan.

   <Frame caption="Formulir, dengan contoh permintaan.">
     ![Formulir Request higher limits (Minta batas lebih tinggi) dengan field untuk model, puncak token per menit, alasan, pengeluaran bulanan, dan email kontak.](https://platform.claude.com/docs/images/rate-limits/request-higher-limits-form.png)
   </Frame>

3. Klik **Kirim permintaan**.

Dukungan Anthropic meninjau permintaan Anda dan membalas ke alamat email kontak tersebut. Organisasi Anda dapat mengirim satu permintaan setiap 24 jam.

Organisasi Anda tidak dapat menggunakan formulir jika telah mengaktifkan kesiapan HIPAA, memiliki pengaturan zero data retention (ZDR), atau telah [mengaktifkan kunci enkripsi yang dikelola pelanggan (CMEK)](https://platform.claude.com/docs/id/manage-claude/cmek#availability). Halaman tersebut menampilkan **Hubungi penjualan**, atau formulir menampilkan error saat Anda mengirim permintaan. Sebagai gantinya, hubungi perwakilan akun Anthropic Anda atau [hubungi tim penjualan](https://claude.com/contact-sales).

Organisasi lain mana pun juga dapat menghubungi perwakilan akunnya atau tim penjualan.

### Penagihan

Claude Models on Google Cloud (Anthropic managed) ditagih melalui Google Cloud Marketplace. Anthropic mengukur penggunaan Anda. Anthropic melaporkan penggunaan tersebut ke Google Cloud dalam satuan Claude Consumption Unit. Satu Claude Consumption Unit bernilai $0,01 USD. Biaya tersebut muncul pada tagihan Google Cloud Anda. Anthropic tidak mengirimkan faktur terpisah.

Lihat data penggunaan dan biaya di halaman **Penggunaan** dan **Biaya** di [Claude Console](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console), atau kueri data tersebut dengan [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api).

Jika Anda memiliki komitmen pembelanjaan Google Cloud, penggunaan dihitung terhadap komitmen tersebut seperti pembelian Marketplace lainnya.

### Batas pengeluaran

Tingkat penggunaan Start, Build, dan Scale masing-masing memiliki [“monthly spend cap” (batas atas pengeluaran bulanan)](https://platform.claude.com/docs/id/api/rate-limits#spend-limits). Saat batas atas tercapai, penggunaan API dijeda hingga bulan berikutnya, seperti yang dijelaskan di [Mencapai batas pengeluaran Anda](https://platform.claude.com/docs/id/api/rate-limits#reaching-your-spend-cap). Untuk menaikkan batas atas atau memulihkan akses lebih cepat, [minta batas yang lebih tinggi](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#rate-limits).

Untuk melihat batas atas tingkat Anda atau menetapkan batas yang lebih rendah, [buka Claude Console](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console) dan buka [Batas pengeluaran di Claude Console](https://platform.claude.com/spending/spend-limits) (`platform.claude.com/spending/spend-limits`). Sebuah batas memerlukan setidaknya satu penerima email batas pengeluaran, yang akan diminta oleh Claude Console jika Anda belum menambahkannya. Batas yang perlu ditetapkan bergantung pada pengeluaran siapa yang ingin Anda batasi:

* **Organisasi Anda:** Tetapkan **Batas pengeluaran bulanan**, seperti yang dijelaskan di [Menetapkan batas pengeluaran Anda sendiri](https://platform.claude.com/docs/id/api/rate-limits#setting-your-own-spend-limit). Sebelum Anda menetapkannya, pengaturan ini menampilkan batas atas tingkat Anda, atau **Tidak ada batas yang ditetapkan** jika tingkat Anda tidak memilikinya.
* **Satu workspace:** Tetapkan batas untuk workspace mana pun kecuali Default Workspace, seperti yang dijelaskan di [Menetapkan batas workspace](https://platform.claude.com/docs/id/manage-claude/workspaces#setting-workspace-limits).
* **Satu tim:** Berikan tim tersebut [proyek Google Cloud sendiri](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#workspaces) dan tetapkan batas untuk organisasi Anthropic milik proyek tersebut. Batas workspace saja tidak cukup, karena peran IAM yang diberikan pada proyek memungkinkan tim menggunakan setiap workspace di dalamnya.

Saat batas yang Anda tetapkan tercapai, permintaan mengembalikan [error batas pengeluaran](https://platform.claude.com/docs/id/api/rate-limits#setting-your-own-spend-limit). Pengeluaran dihitung berdasarkan harga daftar, sebelum diskon. Penggunaan terbaru dapat memerlukan waktu beberapa jam untuk dihitung, sehingga permintaan dapat tetap berhasil untuk sementara waktu setelah Anda melewati batas atas atau sebuah batas. Anda juga membayar untuk penggunaan tersebut.

### Retensi data

Anthropic adalah pemroses data untuk Claude Models on Google Cloud (Anthropic managed). Beberapa layanan pendukung, seperti sistem kepercayaan dan keamanan Anthropic, memproses data di luar Google Cloud.

Claude Models on Google Cloud (Anthropic managed) mengikuti [kebijakan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention) yang sama dengan Claude API, termasuk persyaratan khusus modelnya.

Untuk meminta “zero data retention” (retensi data nol), atau ZDR, hubungi perwakilan akun Anthropic Anda. Pengaturan ZDR pada organisasi Anthropic lain tidak berlaku untuk organisasi Anda untuk Claude Models on Google Cloud (Anthropic managed).

Pengaturan ZDR mungkin tidak berlaku untuk setiap model. [Covered Models](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements), termasuk Claude Opus 5.6, memerlukan retensi data selama 30 hari kecuali organisasi Anda memenuhi syarat untuk menggunakannya di bawah ZDR. Tanyakan kepada perwakilan akun Anda apakah Anda memenuhi syarat. Jika Anda tidak memenuhi syarat, jalankan beban kerja yang memerlukan ZDR pada model tanpa persyaratan ini, atau lihat [cara lain untuk menggunakan Covered Model](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).

### Pemantauan dan logging

[Cloud Audit Logs](https://cloud.google.com/logging/docs/audit) mencatat aktivitas API untuk Claude Models on Google Cloud (Anthropic managed) di proyek Anda. Entri muncul di bawah layanan `claude.googleapis.com`. Entri tersebut hanya mencakup permintaan yang melewati layanan tersebut. Entri tersebut menunjukkan kapan seseorang membuka Claude Console (di log Admin Activity), tetapi dapat melewatkan apa yang terjadi setelahnya. Untuk mencatat perubahan yang dibuat di Claude Console, [aktifkan Compliance API](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#compliance-api) dan baca [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed)-nya.

Setiap rute API termasuk dalam salah satu dari dua jenis log:

* **Log Data Access:** Log ini mencakup sebagian besar rute, termasuk pesan, batch, file, skill, model, dan sumber daya Claude Managed Agents seperti vault kredensial. Log ini nonaktif secara default.
* **Log Admin Activity:** Log ini mencakup rute kunci enkripsi dan beberapa [rute tingkat organisasi](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles) lain yang tidak dicantumkan di halaman izin IAM. Log Admin Activity selalu aktif.

Untuk menyimpan catatan permintaan, [aktifkan log Data Access](https://docs.cloud.google.com/logging/docs/audit/configure-data-access) untuk `claude.googleapis.com` di pengaturan log audit proyek Anda. Pilih semua jenis log Data Access, karena rute yang berbeda menggunakan jenis yang berbeda.

Untuk jenis log audit berdasarkan rute, lihat [Izin IAM untuk Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/api/claude-models-on-google-cloud-anthropic-managed-iam-permissions).

#### ID permintaan

Respons yang berhasil dari Claude Models on Google Cloud (Anthropic managed) membawa header [`request-id`](https://platform.claude.com/docs/id/api/errors#request-id).

## Berpindah dari organisasi Anthropic yang sudah ada

Anda tidak dapat mengonversi organisasi Anthropic yang sudah ada menjadi organisasi untuk Claude Models on Google Cloud (Anthropic managed). Itu termasuk organisasi yang Anda gunakan dengan Claude API secara langsung.

Rencanakan perpindahan sebagai cutover ke organisasi baru:

* **Buat organisasi baru terlebih dahulu.** Ikuti [Menyiapkan akun Anda](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#set-up-your-account).
* **Buat ulang akses dan konfigurasi.** Kunci API, workspace, dan pengaturan Claude Console tidak ikut terbawa. Berikan [peran IAM](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles) pada proyek alih-alih membuat kunci API. Untuk membuat ulang workspace Anda, lihat [Workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#workspaces). Untuk pengaturan ZDR, lihat [Retensi data](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#data-retention).
* **Rencanakan untuk sumber daya yang tersimpan.** File, skill, batch, dan sumber daya Claude Managed Agents tetap berada di organisasi yang sudah ada.
* **Perbarui integrasi Anda.** Untuk apa yang berubah dan apa yang tetap sama, lihat [Melakukan permintaan](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests). Untuk memeriksa fitur yang digunakan kode Anda, lihat bagian [Dukungan fitur](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#feature-support).
* **Lakukan cutover sesuai jadwal Anda sendiri.** Kedua organisasi bersifat independen dan dapat melayani lalu lintas secara paralel. Anda dapat memindahkan workload secara bertahap. Organisasi yang sudah ada tetap menggunakan penagihannya saat ini. Sebelum Anda mengalihkan lalu lintas produksi, periksa [batas laju untuk Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#rate-limits).

## Bermigrasi dari Claude Models on Google Cloud (Google managed)

Untuk beralih ke Claude Models on Google Cloud (Anthropic managed), selesaikan langkah-langkah berikut. Sebelum Anda memindahkan beban kerja yang bergantung pada pengaturan ZDR, lihat [Retensi data](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#data-retention). Untuk mengetahui apa yang berubah saat Anda beralih, lihat [Perbedaan kedua penawaran Google Cloud](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/overview#how-the-two-google-cloud-offerings-differ).

<Steps>
  <Step title="Siapkan akun Anda">
    Selesaikan setiap langkah di [Siapkan akun Anda](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#set-up-your-account).
  </Step>

  <Step title="Siapkan akses">
    Berikan `roles/claude.user` kepada setiap identitas yang memanggil Claude Models on Google Cloud (Anthropic managed). Tetapkan proyek dan ID workspace Anda sebagai variabel lingkungan. Untuk keduanya, lihat [Sebelum melakukan panggilan API](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#before-making-api-calls).
  </Step>

  <Step title="Instal paket SDK">
    Instal paket yang menyediakan klien untuk Claude Models on Google Cloud (Anthropic managed). Lihat [Instal SDK](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#install-an-sdk).
  </Step>

  <Step title="Ganti impor dan klien">
    Ubah kode yang mengimpor dan membuat klien Anda. Gunakan `AnthropicGoogleCloud` (csharp: `AnthropicGoogleCloudClient`; go: `googlecloud.NewClient()`; java: `GoogleCloudBackend`; php: `Anthropic\GoogleCloud\Client`; ruby: `Anthropic::GoogleCloudClient`; rust: `google_cloud::Client`) sebagai pengganti `AnthropicVertex` (csharp: `AnthropicVertexClient`; go: `vertex.WithGoogleAuth()`; java: `VertexBackend`; php: `Anthropic\Vertex\Client`; ruby: `Anthropic::VertexClient`; rust: `vertex::ClientBuilder`). Dalam permintaan cURL, ubah URL, header, dan body. Kode Anda saat ini membuat klien untuk Claude Models on Google Cloud (Google managed). Misalnya, kode berikut membuat klien tersebut dengan endpoint global:

    <CodeGroup exclude="shell:CLI">
      ```bash cURL
      curl https://aiplatform.googleapis.com/v1/projects/MY_PROJECT_ID/locations/global/publishers/anthropic/models/claude-opus-5-6:rawPredict \
        -H "Authorization: Bearer $(gcloud auth print-access-token)" \
        -H "Content-Type: application/json" \
        -d '{
          "anthropic_version": "2026-10-21",
          "messages": [{"role": "user", "content": "Hey Claude!"}],
          "max_tokens": 1024
        }'
      ```

      <CodeGroupItem language="CLI">
        CLI `ant` tidak mendukung Claude Models on Google Cloud (Google managed).
      </CodeGroupItem>

      ```python Python
      from anthropic import AnthropicVertex

      project_id = "MY_PROJECT_ID"
      region = "global"

      client = AnthropicVertex(project_id=project_id, region=region)
      ```

      ```typescript TypeScript
      import { AnthropicVertex } from "@anthropic-ai/vertex-sdk";

      const projectId = "MY_PROJECT_ID";
      const region = "global";

      const client = new AnthropicVertex({
        projectId,
        region
      });
      ```

      ```csharp C#
      using Anthropic.Vertex;

      var projectId = "MY_PROJECT_ID";
      var region = "global";

      var client = new AnthropicVertexClient(new AnthropicVertexCredentials(region, projectId));
      ```

      ```go Go
      import (
      	"context"

      	"github.com/anthropics/anthropic-sdk-go/v2"
      	"github.com/anthropics/anthropic-sdk-go/v2/vertex"
      )
      // ...
      	// Menggunakan kredensial default Google Cloud
      	client := anthropic.NewClient(
      		vertex.WithGoogleAuth(context.Background(), "global", "MY_PROJECT_ID"),
      	)
      ```

      ```java Java
      import com.anthropic.client.AnthropicClient;
      import com.anthropic.client.okhttp.AnthropicOkHttpClient;
      import com.anthropic.vertex.backends.VertexBackend;
      import com.google.auth.oauth2.GoogleCredentials;

      void main() throws Exception {
          AnthropicClient client = AnthropicOkHttpClient.builder()
              .backend(
                  VertexBackend.builder()
                      .googleCredentials(GoogleCredentials.getApplicationDefault())
                      .region("global")
                      .project("MY_PROJECT_ID")
                      .build()
              )
              .build();
      }
      ```

      ```php PHP
      use Anthropic\Vertex;

      $client = Vertex\Client::fromEnvironment(
          region: 'global',
          projectId: 'MY_PROJECT_ID',
      );
      ```

      ```ruby Ruby
      require "anthropic"

      client = Anthropic::VertexClient.new(
        region: "global",
        project_id: "MY_PROJECT_ID"
      )
      ```

      ```rust Rust
      use anthropic::platforms::vertex;

      let client = vertex::ClientBuilder::from_env()
          .region("global")
          .project("MY_PROJECT_ID")
          .build()?;
      ```
    </CodeGroup>

    Kode berikut membuat klien untuk Claude Models on Google Cloud (Anthropic managed):

    <CodeGroup>
      ```bash cURL
      curl "https://claude.googleapis.com/v1/projects/$ANTHROPIC_GOOGLE_CLOUD_PROJECT/locations/global/workspaces/$ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID/invoke/v1/messages" \
        -H "Authorization: Bearer $(gcloud auth application-default print-access-token)" \
        -H "content-type: application/json" \
        -H "anthropic-version: 2026-10-21" \
        -d '{
          "model": "claude-opus-5-6",
          "max_tokens": 1024,
          "messages": [
            {"role": "user", "content": "Hello, Claude"}
          ]
        }'
      ```

      ```bash CLI
      ant messages create \
        --model claude-opus-5-6 \
        --max-tokens 1024 \
        --message '{role: user, content: "Hello, Claude"}'
      ```

      ```python Python
      from anthropic import AnthropicGoogleCloud

      client = AnthropicGoogleCloud()
      ```

      ```typescript TypeScript
      import { AnthropicGoogleCloud } from "@anthropic-ai/google-cloud-sdk";

      const client = new AnthropicGoogleCloud();
      ```

      ```csharp C#
      using Anthropic.GoogleCloud;

      var client = new AnthropicGoogleCloudClient();
      ```

      ```go Go
      import (
      	"context"

      	"github.com/anthropics/anthropic-sdk-go/v2"
      	"github.com/anthropics/anthropic-sdk-go/v2/googlecloud"
      )
      // ...
      	client, err := googlecloud.NewClient(context.Background(), googlecloud.ClientConfig{})
      	if err != nil {
      		panic(err)
      	}
      ```

      ```java Java
      import com.anthropic.client.AnthropicClient;
      import com.anthropic.client.okhttp.AnthropicOkHttpClient;
      import com.anthropic.googlecloud.backends.GoogleCloudBackend;

      void main() {
          AnthropicClient client = AnthropicOkHttpClient.builder()
              .backend(GoogleCloudBackend.fromEnv())
              .build();
      }
      ```

      ```php PHP
      use Anthropic\GoogleCloud\Client;

      $client = new Client();
      ```

      ```ruby Ruby
      require "anthropic"

      client = Anthropic::GoogleCloudClient.new
      ```

      ```rust Rust
      use anthropic::platforms::google_cloud;

      let client = google_cloud::Client::from_env()?;
      ```
    </CodeGroup>

    Klien baru membaca proyek dan ID workspace Anda dari variabel lingkungan yang Anda tetapkan di [Temukan ID workspace Anda](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#find-your-workspace-id). Anda tidak meneruskannya saat membuat klien. Panggilan Messages API Anda tetap seperti semula, kecuali untuk ID model dan fitur pada langkah berikutnya.
  </Step>

  <Step title="Periksa ID model dan fitur">
    * **ID model:** Jika Anda menggunakan model yang lebih lama dari Claude 4.6, ganti `@` sebelum tanggal snapshot dalam ID-nya dengan tanda hubung. Misalnya, `claude-haiku-4-5@20251001` menjadi `claude-haiku-4-5-20251001`. Untuk model dan ID-nya, lihat [ID model API](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#api-model-ids).
    * **Fitur:** Periksa [Dukungan fitur](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#feature-support) untuk setiap fitur yang digunakan kode Anda.
    * **Lokasi:** Jika saat ini Anda menggunakan endpoint multi-region atau regional, periksa lokasi mana yang digunakan Claude Models on Google Cloud (Anthropic managed). Lihat [Resolusi proyek, lokasi, dan workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#project-location-and-workspace-resolution).
  </Step>

  <Step title="Jalankan permintaan uji">
    Jalankan permintaan di [Membuat permintaan](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests) untuk memeriksa bahwa penyiapan Anda berfungsi. Kemudian jalankan kode Anda sendiri. Jika panggilan gagal dengan kesalahan izin, lihat [Pemecahan masalah penyiapan akun](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#troubleshooting-account-setup). Sebelum Anda memindahkan lalu lintas produksi, periksa [batas laju untuk Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#rate-limits).
  </Step>
</Steps>

## Dukungan

[Dukungan Google Cloud](https://cloud.google.com/support) menangani akun, akses, dan penagihan Google Cloud Anda. [Dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support) menangani Claude itu sendiri, termasuk model, kesalahan API, dan batas laju. Untuk meminta batas yang lebih tinggi, lihat [batas laju untuk Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#rate-limits).

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Ikhtisar fitur" icon="stack" href="https://platform.claude.com/docs/id/build-with-claude/overview">
    Jelajahi fitur-fitur Claude.
  </Card>

  <Card title="Izin IAM" icon="lock" href="https://platform.claude.com/docs/id/api/claude-models-on-google-cloud-anthropic-managed-iam-permissions">
    Cari izin, peran, dan jenis log audit.
  </Card>

  <Card title="Penghentian model" icon="arrow-clockwise" href="https://platform.claude.com/docs/id/about-claude/model-deprecations">
    Seiring diluncurkannya model yang lebih aman dan lebih mumpuni, Anthropic secara berkala menghentikan model yang lebih lama. Lihat semua penghentian API, beserta pengganti yang direkomendasikan.
  </Card>

  <Card title="Google Cloud Marketplace" icon="coins" href="https://console.cloud.google.com/marketplace">
    Kelola langganan dan penagihan Anda.
  </Card>
</CardGroup>
