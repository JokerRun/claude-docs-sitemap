---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 45c71c14efae83c84087260fbe67caa33cec610ae9ab1d86616df5801f60c853
---

---
title: Menggunakan profil pengguna di platform cloud
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms
description: Tempat membuat profil pengguna, apa yang perlu ditautkan terlebih dahulu, dan cara mengirim ID profil pengguna di setiap platform cloud yang menawarkan Claude.
---

Jika Anda menggunakan Claude melalui platform cloud, penyiapan profil pengguna bergantung pada platform tersebut. Platform tersebut menentukan organisasi mana yang menyimpan profil pengguna Anda, apa yang Anda tautkan ke organisasi tersebut terlebih dahulu, dan tempat setiap permintaan membawa ID profil pengguna. Untuk mengetahui fungsi profil pengguna dan apakah Anda memerlukannya, lihat [Cara kerja profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/how-user-profiles-work). Untuk mengetahui siapa yang mendapatkan profil pengguna dan cara membuatnya, lihat [Membuat profil pengguna dan mengatribusikan permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests).

Agar Claude Code menambahkan profil pengguna ke kode Anda, lihat subperintah `/claude-api user-profiles` di [Membuat profil pengguna dan mengatribusikan permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests). Kode yang ditulisnya menempatkan setiap ID profil pengguna di tempat yang disebutkan halaman ini, tetapi subperintah tersebut tidak menautkan akun, proyek, atau organisasi untuk Anda.

## Organisasi mana yang menyimpan profil pengguna Anda

Untuk Amazon Bedrock, Claude Models on Google Cloud (Google managed), dan Microsoft Foundry, Anda membuat profil pengguna di organisasi Anthropic pada platform lain. Biasanya platform tersebut adalah Claude API. Kredensial organisasi tersebut hanya untuk mengelola profil pengguna, dan permintaan Anda ke Claude tetap menggunakan kredensial platform cloud Anda. Bagian setiap platform menyebutkan organisasi mana yang dapat digunakan.

Di ketiga platform ini, jika Anda juga melayani pelanggan akhir di Claude API, buat setiap profil pengguna di organisasi yang melayani mereka di sana. Jangan buat profil pengguna di organisasi baru untuk setiap platform. Jika Anda memiliki organisasi untuk penggunaan Anda sendiri yang terpisah, jangan buat profil pengguna di sana juga. Setiap pelanggan akhir kemudian memiliki satu profil pengguna dan satu ID di Claude API dan platform-platform ini.

Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, kedua [jenis akses](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#decide-who-gets-a-profile) dapat digunakan: `application` atau `passthrough`.

Pilih organisasi dengan cermat sebelum Anda menautkan apa pun ke organisasi tersebut, karena Anda tidak dapat membatalkan sendiri tautan akun atau proyek. Untuk batasan penautan, lihat [Jika Anda perlu memindahkan atau menambahkan tautan](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#if-you-need-to-move-or-add-a-link).

Jika Anda menawarkan zero data retention (ZDR) kepada pelanggan akhir, [rencanakan cara memisahkan lalu lintas](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic) bersama tim akun Anthropic Anda sebelum Anda menautkan apa pun.

## Jika Anda menggunakan Amazon Bedrock

* **Tempat Anda membuat profil pengguna:** Di organisasi di Claude API, kecuali jika Anda [membuatnya di Claude Platform on AWS sebagai gantinya](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#if-you-create-profiles-on-claude-platform-on-aws).
* **Apa yang Anda tautkan terlebih dahulu:** Setiap akun AWS yang mengirim permintaan dengan ID profil pengguna ke Amazon Bedrock. Tautkan masing-masing ke organisasi tempat Anda membuat profil pengguna sebelum Anda mengirim ID profil pengguna dari akun tersebut. Untuk langkah-langkahnya, lihat [Menautkan akun AWS atau proyek Google Cloud](https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal#link-an-aws-account-or-google-cloud-project). Kemudian, beri tahu tim akun Anda akun mana yang Anda tautkan. Anda tidak perlu menautkan akun yang hanya Anda gunakan untuk penggunaan Anda sendiri.
* **Tempat ID dikirim:** Di field `user_profile_id` pada tingkat teratas body permintaan, bukan di header `anthropic-user-profile-id`. Kirim ID tersebut hanya pada [permintaan yang dapat membawa ID profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#amazon-bedrock-models). Lihat [Cara setiap platform memeriksa ID](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#how-each-platform-checks-the-id).

### Permintaan yang dapat membawa ID profil pengguna

Profil pengguna berfungsi di [Claude di Amazon Bedrock (`bedrock-mantle`)](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock) dan dengan `InvokeModel` di [Claude di Amazon Bedrock (`bedrock-runtime`)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy), termasuk streaming dengan `InvokeModelWithResponseStream`. Kirim ID profil pengguna hanya pada permintaan untuk model-model berikut, meskipun tidak semuanya tersedia di kedua endpoint:

* Model Claude 4.7 dan yang lebih baru
* Claude Sonnet 4.6
* Claude Haiku 4.5

Jangan sertakan ID pada permintaan untuk model lain mana pun, karena permintaan yang membawanya dapat gagal dengan `400`. Jika klien SDK menetapkan ID pada setiap permintaan yang dikirimnya, kirim permintaan untuk model lain melalui klien kedua yang tidak melakukannya. Jangan sertakan juga ID tersebut pada job inferensi batch Amazon Bedrock.

Permintaan tanpa ID tidak diatribusikan ke pelanggan akhir.

Profil pengguna tidak tersedia dengan API `Converse`. Gunakan `InvokeModel` atau endpoint `bedrock-mantle` sebagai gantinya.

### Kirim ID di body permintaan

Amazon Bedrock tidak membaca header `anthropic-user-profile-id`, sehingga permintaan yang membawa ID hanya di header tidak diatribusikan. Jangan mengandalkan error untuk mendeteksi hal ini.

Berikut adalah tempat ID berada di body `bedrock-mantle`. Untuk body `bedrock-runtime`, lihat dua item terakhir dalam daftar berikut.

```json
{
  "model": "anthropic.claude-opus-5-5",
  "max_tokens": 1024,
  "user_profile_id": "uprof_011CZkZCu8hGbp5mYRQgUmz9",
  "messages": [{ "role": "user", "content": "Hello, Claude" }]
}
```

Cara ID dimasukkan ke body bergantung pada cara Anda memanggil Amazon Bedrock:

* **Klien SDK untuk Claude API:** Jangan kirim ID profil pengguna ke Amazon Bedrock melalui klien ini. Klien ini menempatkan ID di header, apa pun base URL yang Anda berikan kepadanya.
* **Klien SDK untuk `bedrock-mantle`:** Gunakan versi terbaru [klien `bedrock-mantle`](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock#install-an-sdk), yang Anda buat dengan `AnthropicBedrockMantle` (csharp: `AnthropicBedrockMantleClient`; go: `bedrock.NewMantleClient()`; java: `BedrockMantleBackend`; php: `MantleClient`; ruby: `Anthropic::BedrockMantleClient`). Teruskan ID di [argumen profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#attribute-each-request) milik SDK, dan klien akan menempatkannya di body.
* **Klien SDK untuk `bedrock-runtime`:** Jika Anda memanggil `InvokeModel` melalui `AnthropicBedrock` (csharp: `AnthropicBedrockClient`; go: `bedrock.WithLoadDefaultConfig()`; java: `BedrockBackend`; php: `Bedrock\Client`; ruby: `Anthropic::BedrockClient`), [versi terbaru SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview#latest-versions) akan menempatkan [argumen profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#attribute-each-request) di body permintaan untuk Anda. Versi sebelumnya tidak melakukannya, sehingga kecuali jika Anda sendiri yang menambahkan ID tersebut, permintaan tersebut tidak diatribusikan. Di TypeScript dan C#, versi yang diperhitungkan adalah versi paket Bedrock, yaitu `@anthropic-ai/bedrock-sdk` atau `Anthropic.Bedrock`. Untuk model bernomor 4.6 atau lebih rendah, atau untuk menambahkan ID dengan versi sebelumnya, lihat [Jika Anda menggunakan SDK versi sebelumnya di `bedrock-runtime`](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#if-you-use-an-earlier-sdk-on-bedrock-runtime).
* **`InvokeModel` yang dipanggil langsung:** Letakkan ID model di URL permintaan (`modelId` di AWS SDK) alih-alih di body. Body juga memerlukan field `anthropic_version`, seperti `"anthropic_version": "bedrock-2023-05-31"`.

Jika Anda memulai dari contoh di [Membuat permintaan](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#making-requests), ubah modelnya ke model yang [menerima ID profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#amazon-bedrock-models).

## Jika Anda menggunakan Claude Platform on AWS

* **Tempat Anda membuat profil pengguna:** Di organisasi Anda di [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), menggunakan base URL dan autentikasi platform tersebut. Principal yang memanggil memerlukan [tindakan IAM profil pengguna](https://platform.claude.com/docs/id/api/claude-platform-on-aws-iam-actions#user-profiles).
* **Apa yang Anda tautkan terlebih dahulu:** Tidak ada, jika Anda membuat profil pengguna di organisasi ini. Jika organisasi lain yang membuatnya, lihat [Jika permintaan mengembalikan `400`](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#if-a-request-returns-a-400).
* **Tempat ID dikirim:** Di header `anthropic-user-profile-id`, yang ditetapkan oleh [argumen profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#attribute-each-request) milik SDK.
* **Pembatasan dan pemblokiran:** Field penegakan tidak selalu melaporkannya. Untuk apa yang ditampilkan field ini, lihat [Mengelola profil pengguna di Claude Platform on AWS](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles#if-you-use-claude-platform-on-aws).

## Jika Anda menggunakan Claude Models on Google Cloud (Anthropic managed)

* **Tempat Anda membuat profil pengguna:** Di organisasi Anda di [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), tempat Anda dapat membuat, mengambil, mencantumkan, dan memperbaruinya. Lakukan autentikasi dengan kredensial Google Cloud, bukan kunci API, dan gunakan versi terbaru [klien SDK untuk Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#install-an-sdk) atau [base URL tingkat organisasi](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests).
* **Apa yang Anda tautkan terlebih dahulu:** Tidak ada, jika Anda membuat profil pengguna di organisasi ini. Jika organisasi lain yang membuatnya, lihat [Jika permintaan mengembalikan `400`](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#if-a-request-returns-a-400).
* **Tempat ID dikirim:** Di header `anthropic-user-profile-id`, yang ditetapkan oleh [argumen profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#attribute-each-request) milik SDK.

## Jika Anda menggunakan Claude Models on Google Cloud (Google managed)

* **Tempat Anda membuat profil pengguna:** Di organisasi di Claude API, kecuali jika Anda [membuatnya di Claude Platform on AWS sebagai gantinya](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#if-you-create-profiles-on-claude-platform-on-aws).
* **Apa yang Anda tautkan terlebih dahulu:** Setiap proyek Google Cloud yang mengirim permintaan dengan ID profil pengguna ke [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed). Tautkan masing-masing ke organisasi tempat Anda membuat profil pengguna sebelum Anda mengirim ID profil pengguna dari proyek tersebut. Untuk langkah-langkahnya, lihat [Menautkan akun AWS atau proyek Google Cloud](https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal#link-an-aws-account-or-google-cloud-project). Kemudian, beri tahu tim akun Anda proyek mana yang Anda tautkan. Anda tidak perlu menautkan proyek yang hanya Anda gunakan untuk penggunaan Anda sendiri.
* **Tempat ID dikirim:** Di header `anthropic-user-profile-id`, bukan di body permintaan. Lihat [Cara setiap platform memeriksa ID](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#how-each-platform-checks-the-id).

Dengan SDK, gunakan versi terbaru [klien SDK untuk Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed#install-an-sdk-for-accessing-vertex-ai), yang Anda buat dengan `AnthropicVertex` (csharp: `AnthropicVertexClient`; go: `vertex.WithGoogleAuth()`; java: `VertexBackend`; php: `Anthropic\Vertex\Client`; ruby: `Anthropic::VertexClient`). Teruskan ID di [argumen profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#attribute-each-request) miliknya, dan klien akan mengirim header tersebut.

Profil pengguna baru dapat memerlukan satu menit atau lebih untuk sampai ke Claude Models on Google Cloud (Google managed), jadi buatlah profil pengguna tersebut saat pelanggan akhir mendaftar, bukan tepat sebelum permintaan pertama mereka.

## Jika Anda menggunakan Microsoft Foundry

Detail berikut berlaku untuk deployment [Claude di Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry) yang [di-hosting di Anthropic](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#hosting-options). Jika deployment Anda di-hosting di Azure, hubungi tim akun Anda sebelum Anda mengirim ID profil pengguna.

* **Tempat Anda membuat profil pengguna:** Di organisasi di Claude API. Endpoint `/v1/user_profiles` tidak tersedia di Microsoft Foundry.
* **Apa yang Anda tautkan terlebih dahulu:** Organisasi yang menyimpan resource Foundry Anda. Organisasi tersebut harus ditautkan ke organisasi tempat Anda membuat profil pengguna. Untuk meminta penautan, hubungi tim akun Anda. Berikan kepada mereka ID organisasi tempat Anda membuat profil pengguna dan ID tenant Azure dari resource Foundry Anda. Lalu, tunggu hingga mereka mengonfirmasi penautan tersebut.
* **Tempat ID dikirim:** Di header `anthropic-user-profile-id`, setelah penautan tersedia. Sampai saat itu, permintaan yang membawa ID profil pengguna dari organisasi Claude API Anda mengembalikan `400`.

## Aturan dan kasus khusus

### Jika Anda membuat profil pengguna di Claude Platform on AWS untuk platform lain

Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, Anda dapat membuat profil pengguna di organisasi di Claude Platform on AWS alih-alih di organisasi di Claude API. Namun, profil pengguna di Claude Platform on AWS [tidak selalu melaporkan pembatasan atau pemblokiran](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#claude-platform-on-aws).

### Jika Anda menggunakan SDK versi sebelumnya di `bedrock-runtime`

Pada versi API yang dikirim SDK terbaru, permintaan `InvokeModel` dapat gagal dengan `400` untuk beberapa model. Model-model tersebut adalah model bernomor 4.6 atau lebih rendah dalam tabel model di [Claude di Amazon Bedrock (`bedrock-runtime`)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy). Untuk model-model ini, tetaplah menggunakan versi mayor SDK sebelumnya. Untuk menginstalnya, gunakan perintah di [Instal SDK untuk mengakses Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#install-an-sdk-for-accessing-bedrock).

Dengan versi sebelumnya, tambahkan `user_profile_id` ke body permintaan untuk [model yang menerimanya](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#amazon-bedrock-models), menggunakan `extra_body` (ruby: `request_options: {extra_body: {...}}`; typescript: `body`; php: `extraBodyParams`; java: `.putAdditionalBodyProperty()`; go: `option.WithJSONSet()`; csharp: `MessageCreateParams.FromRawUnchecked()`). Biarkan bagian lain body apa adanya, karena SDK membangun URL dari `model` pada body dan, jika Anda melakukan streaming, `stream: true`. Di SDK TypeScript dan C#, opsi tersebut menggantikan seluruh body, jadi sertakan setiap field permintaan bersama dengan `user_profile_id`.

### Jika Anda perlu memindahkan atau menambahkan tautan

Penautan dilakukan di [Verification Portal](https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal#link-an-aws-account-or-google-cloud-project) milik Anthropic, yang menolak akun atau proyek yang sudah ditautkan ke organisasi lain dan membatasi berapa banyak yang dapat Anda tautkan. Untuk memindahkan salah satunya atau menautkan lebih banyak, hubungi tim akun Anda.

### Cara setiap platform memeriksa ID

Beberapa platform memeriksa ID pada setiap permintaan. Untuk mengetahui platform mana, dan apa yang dikembalikannya, lihat [Jika permintaan mengembalikan `400`](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#if-a-request-returns-a-400).

Claude Models on Google Cloud (Google managed) menolak ID yang formatnya tidak valid dengan `400`. Begitu pula Amazon Bedrock, pada [permintaan yang dapat membawa ID profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms#amazon-bedrock-models). Kedua platform dapat menolak permintaan untuk profil pengguna yang memiliki [pembatasan atau pemblokiran](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles#check-whether-anthropic-has-restricted-or-banned-a-profile) yang masih berlaku. Di kedua platform ini, respons yang berhasil tidak mengonfirmasi bahwa ID tersebut cocok dengan salah satu profil pengguna Anda. Kirim hanya ID profil pengguna yang Anda buat, dan kirim ID tersebut hanya dari akun dan proyek yang Anda tautkan.
