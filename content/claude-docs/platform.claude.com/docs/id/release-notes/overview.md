---
source: platform
url: https://platform.claude.com/docs/id/release-notes/overview
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: 167a75d8e932f1bb91029fab9e42e7baf81e3f74e1775c89d23ad8e03e7a2e07
---

---
title: Catatan rilis Claude Platform
url: https://platform.claude.com/docs/id/release-notes/overview
description: Pembaruan untuk Claude Platform, termasuk Claude API, SDK klien, dan Claude Console.
---

Catatan rilis Claude Platform mencantumkan perubahan pada Claude API, SDK klien, dan Claude Console, dengan yang terbaru di urutan pertama.

<Tip>
  Untuk catatan rilis Claude Apps, lihat [Catatan rilis untuk Claude Apps di Pusat Bantuan Claude](https://support.claude.com/en/articles/12138966-release-notes).

  Untuk pembaruan Claude Code, lihat [CHANGELOG.md lengkap](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) di repositori `claude-code`.
</Tip>

### 22 Desember 2026

* Claude Enterprise cost and usage reports can now have `null` in `model`, `product`, and `context_window`. This applies to data from November 1, 2026 (UTC), in the [Usage and Cost Analytics API](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api) and the [Claude Enterprise Analytics API](https://platform.claude.com/docs/en/manage-claude/analytics-api). Update your integration to accept these values. See [Working with the API](https://platform.claude.com/docs/en/manage-claude/analytics-api#working-with-the-api).
* These reports now show some costs during the month instead of after it closes. They aren’t new charges. November and December 2026 totals can be higher than in reports that you saved earlier. Request both months again and replace your saved rows.
* [Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api) kini dapat mengelola kredensial layanan serta domain yang diizinkan atau diblokir untuk sebuah Claude Tag Bundle. Endpoint ini tersedia dalam beta untuk organisasi Claude Enterprise dan memerlukan header beta `experimental-claude-tag-2026-10-21`. Kunci Admin API Enterprise yang sudah ada dengan scope `write:claude_tag` dapat melakukan perubahan ini. Lihat [Mengelola kredensial Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/credentials) dan [Mengelola domain Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-api/domains).
* Kami telah meluncurkan Resumable Messages dalam versi beta dengan header beta `resumption-2026-10-08`. Respons yang berhenti pada `max_tokens`, pada “server timeout” (batas waktu server), atau dengan `pause_turn` dapat mengembalikan “resumption token” (token pelanjutan). Klien dapat mengirim kembali blok yang sudah lengkap bersama token tersebut, dan Claude akan melanjutkan dari titik ia berhenti. Lihat [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption).

### 21 Desember 2026

* Kami telah meluncurkan **[Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview)** (`claude-opus-5-6`), yang dibangun untuk coding agentik dan pekerjaan pengetahuan yang berjalan lama. Biayanya $4 USD per MTok input dan $20 USD per MTok output. Model ini tersedia di Claude API, [Amazon Bedrock (`bedrock-runtime`)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy), [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), dan [Claude in Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry). Untuk memulai, lihat [Yang baru di Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6) dan [Menulis prompt untuk Claude Opus 5.6](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6).
* Claude Opus 5.6 memerlukan retensi data 30 hari kecuali organisasi Anda memenuhi syarat untuk menggunakannya dengan “zero data retention” (retensi data nol), atau ZDR. Jika Anda menggunakan ZDR atau platform cloud, [periksa apakah Anda memenuhi persyaratan retensi data](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#data-retention).
* Kode yang ditulis untuk Claude Opus 5.5 dapat rusak di Claude Opus 5.6, misalnya, jika kode tersebut mengedit prompt sistem, alat, atau pesan sebelumnya dalam sebuah percakapan. Pada model baru, [ringkasan pemikiran tiba setelah penalaran selesai](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream), jadi jika Anda menampilkannya secara langsung, tambahkan indikator kemajuan lain. Sebelum Anda beralih, ikuti [daftar periksa migrasi Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/migration-guide#migration-checklist).
* Kami telah meluncurkan **[Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/overview)** (`claude-sonnet-5-6`), yang dibuat untuk beban kerja coding, agen, dan enterprise dengan cakupan yang jelas. Biayanya $2 USD per MTok input dan $10 USD per MTok output. Model ini tersedia di Claude API, [Amazon Bedrock (`bedrock-runtime`)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy), [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), dan [Claude in Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry). Untuk memulai, lihat [Yang baru di Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6) dan [Menulis prompt untuk Claude Sonnet 5.6](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6).
* Pada Claude Sonnet 5.6, thinking selalu aktif dan [effort](https://platform.claude.com/docs/id/build-with-claude/effort) default-nya adalah `medium`. Jika Anda mengandalkan default `high` dari Claude Sonnet 5.5, uji beberapa level dan tetapkan salah satunya secara eksplisit.
* Kode yang ditulis untuk Claude Sonnet 5.5 dapat rusak pada Claude Sonnet 5.6, misalnya, jika kode tersebut menonaktifkan thinking atau mengedit prompt sistem, alat, atau pesan sebelumnya dalam sebuah percakapan. Pada model baru, [ringkasan thinking tiba setelah penalaran selesai](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream), jadi jika Anda menampilkannya secara langsung, tambahkan indikator kemajuan lain. Sebelum Anda beralih, ikuti [daftar periksa migrasi Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/migration-guide#migration-checklist).
* Dalam kasus yang jarang terjadi pada model yang lebih baru dari Claude 5.5, respons dengan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) atau [pemanggilan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use) dapat berhenti dengan alasan berhenti baru [`schema_enforcement_failed`](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons#schema-enforcement-failed). Ini berarti output tidak cocok dengan skema Anda. Sebelum Anda beralih model, tangani alasan berhenti ini dalam kode Anda, perbarui SDK Anda, dan lihat [Pemecahan masalah output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting) dan [Kata kunci nonstandar](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#schema-keywords).
* Organisasi Claude Enterprise kini dapat menggunakan Admin API untuk membaca anggota mana yang mengikuti kursus [Claude Academy](https://academy.claude.com) mana dan siapa yang telah menyelesaikannya. Endpoint ini menggunakan kunci Admin API Enterprise dengan scope `read:academy`. Fitur ini tidak tersedia untuk organisasi yang mengaktifkan kesiapan HIPAA. Lihat [Membaca pendaftaran Claude Academy dengan Admin API](https://platform.claude.com/docs/id/manage-claude/academy-enrollments).
* Di [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), kami telah meluncurkan [“fast mode” (mode cepat)](https://platform.claude.com/docs/id/build-with-claude/fast-mode) untuk Claude Opus 5.6. Untuk mendapatkan output yang lebih cepat dengan [harga premium](https://platform.claude.com/docs/id/about-claude/pricing#fast-mode-pricing), atur `speed: "fast"`.
* Di [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), kami telah meluncurkan [mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) untuk Claude Opus 5.6. Untuk mendapatkan output yang lebih cepat dengan harga premium, atur `speed: "fast"` pada permintaan Messages API. [Google Cloud menetapkan harganya](https://platform.claude.com/docs/id/about-claude/pricing#cloud-platform-pricing).
* Kami telah meluncurkan [judul pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking/titles) dalam versi beta pada Claude 4 dan model yang lebih baru. Baris status singkat ini menunjukkan kepada pengguna Anda apa yang sedang dikerjakan Claude saat sedang berpikir. Untuk mendapatkannya sebagai pengganti ringkasan pemikiran, atur `thinking.display` ke `"titles"` pada permintaan streaming dengan header beta `thinking-display-titles-2026-12-01`.

### 18 Desember 2026

* Kami telah meluncurkan gambar dari alat MCP dalam versi beta untuk konektor MCP. Dengan header beta `mcp-client-2026-11-21`, Claude menerima gambar yang dikembalikan oleh alat, dan respons menyertakannya dalam blok `mcp_tool_result`. Lihat [Mendapatkan gambar dari alat MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector#mcp-tool-images).
* Sertifikat TLS untuk Claude API, Claude Console, dan claude.ai sedang beralih ke kunci P-384. Sebagian besar klien tidak memerlukan perubahan apa pun. Jika klien atau proxy Anda menggunakan TLS 1.2 tanpa P-384, aktifkan TLS 1.3 (direkomendasikan) atau P-384 sekarang. Claude API akan mewajibkan TLS 1.3 di masa mendatang. Jika Anda melakukan “certificate pinning” (penyematan sertifikat) terhadap sertifikat kami, periksa pin Anda. Lihat [Error handshake TLS](https://platform.claude.com/docs/id/api/errors#tls-handshake-errors).
* Pembaruan yang disinkronkan dengan Git untuk plugin milik organisasi kini dapat menunggu pemindaian kontennya sementara anggota tetap menggunakan versi yang mereka miliki. Perubahan ini diterapkan ke organisasi secara bertahap. Perbarui kode [API Plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api) apa pun yang memperlakukan versi terbaru sebagai versi yang disajikan. Lihat [Versi dan versi yang disajikan](https://platform.claude.com/docs/id/manage-claude/plugins-api#versions-and-the-served-version).

### 17 Desember 2026

* Perusahaan yang disetujui kini dapat menawarkan [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) (EFS) kepada pelanggan mereka sendiri yang memenuhi syarat. Kemampuan untuk menawarkan EFS tersedia dalam versi beta. Lihat [Menawarkan Enterprise Frontier Safeguards kepada pelanggan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms) dan [platform tempat fitur ini tersedia](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#feature-availability).

### 16 Desember 2026

* [Ekspor OpenTelemetry](https://platform.claude.com/docs/id/manage-claude/opentelemetry) kini tidak lagi dalam tahap beta, dan API tujuan telemetri tidak lagi memerlukan header beta `telemetry-destinations-2026-08-11`. Lihat [Bermigrasi dari beta](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api#moving-from-the-beta).
* Dalam [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) Compliance API, aktivitas `platform_telemetry_destination_created` dan `platform_telemetry_destination_updated` kini hanya mencatat skema, host, dan port (jika ada) dari setiap URL tujuan, seperti `https://collector.example.com`. Aktivitas yang dicatat sebelum perubahan ini tetap menyimpan URL lengkapnya.
* Kami telah meluncurkan dukungan untuk [masuk dengan Claude](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude) dalam versi beta. Pengguna Anda dapat mendaftar atau masuk dengan akun Claude mereka dari konektor, aplikasi, atau situs web Anda.
* Anda kini dapat membuat aplikasi untuk masuk dengan Claude di Claude Console tanpa meminta akses. Uji aplikasi tersebut dengan hingga 10 pengguna uji, lalu publikasikan untuk ditinjau. Lihat [Siapkan dan publikasikan aplikasi masuk Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup).
* [Penelusuran API](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api) kini mencakup panggilan [alat advisor](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool) ke modelnya. Setiap panggilan memiliki span [`anthropic.model_request`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-model-request) yang berisi model advisor dan penggunaan token.
* [Penelusuran API](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api) kini mencakup kompaksi dalam sesi Managed Agents. Model dan penggunaan token dari sebuah kompaksi kini berada pada span untuk permintaan modelnya, jadi perbarui setiap kueri yang membacanya dari span kompaksi. Lihat [`anthropic.compaction`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-compaction).
* Kami telah meluncurkan [Rust SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/rust) dalam beta publik. Anda dapat memanggil Claude API dari Rust dengan permintaan dan respons bertipe, streaming, “structured outputs” (output terstruktur), percobaan ulang, paginasi, dan tracing OpenTelemetry. Untuk menginstalnya dari [crates.io](https://crates.io/crates/anthropic), jalankan `cargo add anthropic`. Anda dapat melakukan autentikasi dengan kunci API, [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation), atau profil CLI `ant`. SDK ini juga berfungsi dengan Amazon Bedrock, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed dan Google managed), serta Microsoft Foundry. Hingga versi 1.0, rilis minor dapat menyertakan perubahan yang merusak kompatibilitas.
* Usage and Cost Analytics API kini dapat merinci penggunaan dan biaya berdasarkan tag, seperti kode biaya, di seluruh proyek serta chat dan sesi di luarnya. Fitur ini tersedia dalam versi beta untuk organisasi Claude Enterprise yang memenuhi syarat. Lihat [Sertakan tag chat dan sesi dalam laporan](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags).

### 15 Desember 2026

* Claude API mulai menolak lebih banyak panggilan dari sandbox cloud Claude Managed Agents dengan akses jaringan `limited`, seperti panggilan yang menggunakan kunci API atau token milik organisasi lain. Error ini diberlakukan ke sandbox secara bertahap. Untuk daftar panggilan tersebut dan cara memindahkannya, lihat [Pembatasan Claude API di sandbox terbatas](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls).
* [Tracing API](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api) kini tersedia di [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed). Dengan peran `roles/claude.admin`, tambahkan tujuan OpenTelemetry di Claude Console atau dengan Admin API, dan API akan mengekspor span untuk permintaan Anda ke tujuan tersebut. Lihat [tracing OpenTelemetry untuk Claude API](https://platform.claude.com/docs/id/manage-claude/opentelemetry).
* [Penelusuran API](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api) kini mencakup permintaan ke [endpoint yang kompatibel dengan OpenAI](https://platform.claude.com/docs/id/cli-sdks-libraries/libraries/openai-sdk), `POST /v1/chat/completions`, dengan span [`anthropic.chat.completions.create`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-chat-completions-create). Tujuan yang diatur ke [Konten lengkap](https://platform.claude.com/docs/id/manage-claude/opentelemetry#choose-a-content-mode) juga menerima prompt dan respons dari permintaan-permintaan ini.
* [Tracing API](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api) kini mencakup permintaan dan notifikasi yang dikirim API ke server MCP Anda, seperti `initialize`, `tools/list`, dan `tools/call`. Masing-masing memiliki [span klien MCP](https://platform.claude.com/docs/id/api/opentelemetry/spans#mcp-client-spans) pada Messages API dan dalam sesi Managed Agents. `traceparent` yang diterima server Anda mereferensikan span tersebut.
* Rilis terbaru [Provider Terraform](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform) menyertakan perubahan yang merusak kompatibilitas (breaking changes): beberapa argumen dan atribut kini berupa objek. Menetapkan salah satunya sebagai string akan menghentikan `terraform plan`. Membandingkan salah satunya dengan string tidak menghasilkan error dan dapat menyebabkan Terraform mengubah, menghapus, atau membuat sumber daya. Lihat [changelog provider](https://github.com/anthropics/terraform-provider-anthropic/blob/main/CHANGELOG.md) untuk daftar lengkap dan langkah-langkahnya.

### 14 Desember 2026

* [API Plugin](https://platform.claude.com/docs/id/manage-claude/plugins-api) telah keluar dari beta dan tidak lagi memerlukan header beta `ce-plugins-2026-09-01`. Permintaan tanpa header tersebut harus menyertakan header `anthropic-version` yang valid. Responsnya memiliki nilai `content_scan.reason` dengan garis bawah sebagai pengganti tanda hubung, seperti `credential_exposure` untuk `credential-exposure`. Rilis SDK dan CLI `ant` yang mengirimkan header tersebut mendapatkan tanda hubung, jadi periksa kode yang membandingkan nilai-nilai ini sebelum Anda melakukan upgrade. Organisasi Claude Enterprise dapat menggunakan API ini untuk menginventarisasi plugin mereka, memublikasikan versi baru dari pipeline mereka sendiri, dan mengontrol siapa yang dapat menggunakan setiap plugin.

### 11 Desember 2026

* [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) dapat menghapus proyek dalam pengalaman Projects baru beserta file-filenya. Menghapus proyek semacam itu juga akan menghapus sesi jarak jauhnya, yang dapat memengaruhi chat yang berlanjut di dalamnya. Ekspor terlebih dahulu apa pun yang harus Anda simpan. Lihat [Menghapus proyek atau file dalam pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience).

### 10 Desember 2026

* Anda kini dapat menggunakan Admin API untuk mengelola “project tags” (tag proyek) yang mengklasifikasikan penggunaan dan biaya organisasi Claude Enterprise Anda. Cantumkan “tag keys” (kunci tag) Anda, tambahkan nilai ke daftar milik suatu kunci tag, dan atur tag pada proyek claude.ai dari sistem Anda sendiri. Admin API untuk tag proyek masih dalam tahap beta. Lihat [Mengklasifikasikan penggunaan dan biaya Claude Enterprise dengan tag proyek](https://platform.claude.com/docs/id/manage-claude/project-tags).
* API memancarkan span [`anthropic.messages.create`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-messages-create-in-a-message-batch) untuk permintaan dalam [Message Batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing) saat memprosesnya. Batch yang besar dapat mengirim banyak span. Dengan Konten lengkap, span ini menyertakan prompt dan balasan dari permintaan tersebut. Untuk menonaktifkan span ini untuk suatu batch, kirim permintaan pembuatannya dengan header `traceparent` yang flag sampled-nya dinonaktifkan.
* Anda kini dapat merinci penggunaan dan biaya berdasarkan proyek claude.ai dan “project tag” (tag proyek) di Usage and Cost Analytics API. Fitur ini tersedia dalam versi beta untuk organisasi Claude Enterprise yang memiliki akses ke tag proyek. Lihat [Melaporkan penggunaan dan biaya berdasarkan proyek dan tag proyek](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api/projects-and-project-tags).

### 9 Desember 2026

* Kami telah menambahkan “permission policies” (kebijakan izin) ke alat kustom di Claude Managed Agents. Gunakan `auto` agar server memeriksa setiap panggilan, atau `always_ask` untuk menyetujui setiap panggilan sendiri. Di aplikasi Anda, jalankan hanya panggilan yang diizinkan. Respons API kini menampilkan `always_allow` pada alat kustom yang tidak memiliki kebijakan, jadi [perbarui `ant`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#installation) sebelum `ant apply` Anda berikutnya. Lihat [Alat kustom](https://platform.claude.com/docs/id/managed-agents/permission-policies#custom-tools).
* Anda kini dapat membaca dan mengganti allowlist IP organisasi Claude Console atau Claude Enterprise (claude.ai) Anda dengan Admin API. Kemampuan ini masih dalam tahap beta. Lihat [Mengelola allowlist IP dengan Admin API](https://platform.claude.com/docs/id/manage-claude/ip-allowlist-api) untuk kredensial, header beta, dan batasannya.
* Kami telah meluncurkan [alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools) di Messages API. Aplikasi Anda kini dapat langsung menjawab panggilan alat yang lambat dengan blok `tool_result` yang `status`-nya adalah `"running"`. Claude tetap bekerja, dan Anda mengirimkan hasil alat tersebut saat sudah siap. Deklarasikan alat wait yang baru di `tools`, dan Claude akan memanggilnya ketika tidak ada lagi yang perlu dilakukan atau disampaikan hingga hasil tiba. Lihat [dukungan API untuk alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools#availability-feature-support) untuk platform dan model yang mendukungnya. Untuk memeriksa suatu model dalam kode di Claude API, baca nilai `capabilities.async_tools.supported` miliknya dari [Models API](https://platform.claude.com/docs/id/api/models/list). Untuk mendapatkan tipe-tipenya, perbarui ke [versi terbaru SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview#latest-versions).
* Compliance Access Key dengan cakupan `read:compliance_org_data` kini dapat membaca konektor dan permintaan konektor organisasi Anda melalui Connectors API dari Admin API. Connectors API tersedia dalam versi beta untuk organisasi Claude Enterprise. [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) mencatat persetujuan, penolakan, dan blokir yang dilakukan oleh kunci Admin API Enterprise. Lihat [Membaca konektor dan permintaan konektor](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#read-connectors-and-connector-requests).
* [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) Compliance API kini menampilkan “sensitivity labels” (label sensitivitas) Microsoft Purview (label MIP) dari file yang diunggah anggota ke chat atau proyek. Endpoint metadata file dan pesan chat juga dapat mengembalikan label dari file dalam chat. Label tersedia dalam versi beta untuk organisasi Claude Enterprise. Lihat [Label sensitivitas Microsoft Purview (label MIP)](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#sensitivity-labels).
* Kami telah meluncurkan “async tools” (alat asinkron) dalam versi beta untuk Claude Managed Agents. Dengan alat asinkron, agen dapat terus bekerja dan merespons pesan Anda saat panggilan alatnya berjalan. Untuk mengaktifkannya, atur `async_tools` ke `{"type": "enabled"}` saat Anda membuat sesi. Alat asinkron mengubah cara klien Anda menjawab panggilan alat, jadi bacalah [Alat asinkron di Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/async-tools) terlebih dahulu.
* Kunci API dari Claude Console, termasuk kunci Admin API, kini hanya dapat melihat dan menguji tujuan telemetri. Untuk menambahkan, mengubah, menonaktifkan, atau menghapus tujuan telemetri, gunakan Console, masuk ke CLI `ant` sebagai admin, atau gunakan token `org:admin` milik akun layanan. Saat menggunakan proses masuk atau token, biarkan `ANTHROPIC_API_KEY` tidak disetel. Lihat [Admin API dan CLI](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api#admin-api-and-cli).
* Security center telah keluar dari beta untuk organisasi Claude Enterprise. Lihat [Security posture di Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview).
* Anda kini dapat [menjeda agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent) di Claude Managed Agents yang di-host sendiri. Satu permintaan menginterupsi sesi agen yang sedang berjalan dan menolak pekerjaan baru hingga Anda melanjutkan agen tersebut. Sebagian pekerjaan dapat tetap berlanjut selama jeda.
* Kami telah menambahkan [workload authorization grant](https://platform.claude.com/docs/id/managed-agents/self-hosted/workload-authorization-grants) dalam versi beta ke Claude Managed Agents yang di-host sendiri, sebagai bagian dari identitas agen. Server Anda dapat memperoleh token akses OAuth untuk setiap agen, sebagai pengganti token yang Anda berikan. Agen kemudian dapat memanggil server MCP yang dilindungi oleh server otorisasi.

### 8 Desember 2026

* [Centralized Management](https://support.claude.com/en/articles/18232924-get-started-with-centralized-management) telah keluar dari beta. Setelah organisasi induk Anda terdaftar dan mencakup organisasi Claude Enterprise, Anda dapat membuat kunci Admin API di admin.claude.com yang berfungsi di semua organisasinya. Kunci Admin API baru dari claude.ai dan Claude Console mencakup satu organisasi. Kunci yang sudah ada tetap mempertahankan aksesnya. Lihat [Kunci di bawah Centralized Management](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#keys-under-centralized-management).
* Kunci Compliance API yang dibatasi pada satu organisasi kini dapat membaca lebih banyak isi [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed). Kunci tersebut mengembalikan aktivitas masuk, keluar, dan perubahan pada pengaturan keamanan organisasi induk. Perubahan ini diterapkan ke organisasi induk secara bertahap. Kunci untuk organisasi induk mengembalikan aktivitas yang sama seperti sebelumnya. Sebuah halaman dapat berisi aktivitas yang lebih sedikit dari `limit`, jadi teruslah melakukan paging hingga `has_more` bernilai `false`. Lihat [Aktivitas yang disalin ke setiap organisasi](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed#activities-copied-to-each-organization).
* Kami telah meluncurkan [workload authorization grant](https://platform.claude.com/docs/id/managed-agents/workload-authorization-grants) dalam versi beta untuk Claude Managed Agents di Claude API, sebagai bagian dari identitas agen. Sebuah agen dapat memanggil server MCP yang dilindungi OAuth sebagai dirinya sendiri, tanpa rahasia yang perlu Anda simpan. Untuk menggunakannya, [minta akses](https://claude.com/form/workload-authorization-grants).

### 4 Desember 2026

* [Pemeriksaan file](https://platform.claude.com/docs/id/manage-claude/inference-hooks-file-checks) untuk Inference hooks tersedia dalam versi beta untuk organisasi Claude Enterprise. Server keamanan AI Anda dapat mengizinkan atau menolak beberapa file yang diunggah anggota di claude.ai sebelum file tersebut disimpan.

### 3 Desember 2026

* [Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api) kini dapat membaca dan mengganti repositori GitHub serta plugin dalam Paket akses. Endpoint ini tersedia dalam versi beta untuk organisasi Claude Enterprise, dengan header beta `experimental-claude-tag-2026-10-21`. Lihat [Mengelola repositori Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-bundle-repositories) dan [Mengelola plugin Claude Tag Bundle](https://platform.claude.com/docs/id/manage-claude/claude-tag-bundle-plugins).
* [Daftar sesi jarak jauh](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-remote-sessions) pada Compliance API kini dapat mengembalikan hanya sesi yang memiliki aktivitas sejak waktu tertentu: gunakan `order_by=updated_at` bersama `updated_at.gte` atau `updated_at.gt`. Lihat [Melakukan polling sesi dengan aktivitas baru](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#poll-for-sessions-with-new-activity).
* Kami telah meluncurkan [provider Terraform](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform) dalam versi beta, sehingga Anda dapat mengelola sumber daya Claude Platform sebagai kode. Provider ini mengelola sumber daya organisasi, seperti workspace, service account, issuer Workload Identity Federation, dan aturan federasi. Provider ini juga mengelola sumber daya Claude Managed Agents, seperti agen, environment, vault, dan skill. Di [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#claude-models-on-google-cloud-anthropic-managed) dan [Claude Platform on AWS](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#claude-platform-on-aws), Anda dapat mengelola [banyak dari sumber daya ini](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/behavior#resources-on-each-cloud-platform). Di [Claude Managed Agents on Amazon Bedrock](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform/authentication#claude-managed-agents-on-amazon-bedrock), Anda dapat mengelola agen, memory store, dan memori. Instal dari Terraform Registry dengan alamat sumber `anthropics/anthropic`.

### 1 Desember 2026

* Kami telah meluncurkan [Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) dalam versi beta di Amazon Bedrock. AWS mengoperasikannya dan menagih penggunaan Anda, dan AWS IAM mengontrol akses. Lihat [Claude Managed Agents untuk Amazon Bedrock](https://platform.claude.com/docs/id/managed-agents/amazon-bedrock).

### 30 November 2026

* [Claude Enterprise Analytics API](https://platform.claude.com/docs/id/manage-claude/analytics-api) kini melaporkan penggunaan harian dari pengalaman Projects baru, yang sedang dalam tahap beta untuk organisasi Claude Enterprise, di `GET /v1/organizations/analytics/projects`. Endpoint penggunaan proyek klasik hanya melaporkan proyek klasik. Lihat [Bagaimana metrik didefinisikan](https://platform.claude.com/docs/id/manage-claude/analytics-api#how-metrics-are-defined).
* Kami telah memensiunkan model Claude Sonnet 4.5 (`claude-sonnet-4-5-20250929` dan `claude-sonnet-4-5`) di Claude API. Semua permintaan ke model ini di Claude API sekarang akan mengembalikan error. Kami merekomendasikan untuk beralih ke Claude Sonnet 5.5. Untuk memeriksa tanggal yang berlaku di platform lain, lihat [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations).
* [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) kini mencakup pengalaman Projects baru, dalam versi beta untuk organisasi Claude Enterprise. Endpoint proyek mengembalikan proyek-proyek ini dengan `is_coordinated` diatur ke `true` dan ID yang diawali dengan `chan_`, dan endpoint sesi jarak jauh mengembalikan sesi-sesinya. Filter `project_ids[]` baru pada daftar sesi jarak jauh mengembalikan sesi dari proyek yang Anda sebutkan, dan hanya menerima ID dari proyek-proyek ini. Lihat [Pengalaman Projects baru](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#the-new-projects-experience).
* Kami telah menghapus [mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) untuk Claude Opus 4.8. Permintaan ke `claude-opus-4-8` dengan `speed: "fast"` kini mengembalikan error. Claude Opus 4.8 sendiri tetap tersedia. Untuk tetap menggunakannya, hapus `speed` dari permintaan Anda ke model tersebut. Untuk terus menggunakan mode cepat, bermigrasilah ke Claude Opus 5.5 dan pertahankan `speed: "fast"`. Lihat [Ketersediaan mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode#feature-availability).
* Di Claude Managed Agents, perbarui setiap agen yang mengatur `speed: "fast"` pada Claude Opus 4.8 (lihat [Semantik pembaruan](https://platform.claude.com/docs/id/managed-agents/agent-setup#update-semantics)). Untuk tetap menggunakan model tersebut, kirim objek `model` yang tidak menyertakan `speed` dan mengulangi pengaturan yang ingin Anda pertahankan. Pembaruan ini membuat versi agen baru. Untuk menggunakan versi tersebut, lakukan perubahan yang sama seperti pada [Ketika model dipensiunkan](https://platform.claude.com/docs/id/managed-agents/migration#when-a-model-is-retired).
* Jika permintaan mode cepat Anda dapat beralih (fallback) ke Claude Opus 4.8, periksa entri fallback untuk model tersebut. [Fallback dengan mode cepat](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fast-mode) menjelaskan apa yang perlu diatur untuk `speed` dengan fallback sisi server dan dengan middleware SDK.

### 24 November 2026

* Kami telah menambahkan API kontrol data, dalam versi beta. API ini mengatur bucket Cloud Storage dan kunci Cloud KMS yang digunakan oleh Enterprise Frontier Safeguards untuk proyek Anda di Google Cloud’s Agent Platform. Mengatur kunci atau bucket memerlukan persetujuan Anthropic. Lihat [Mengatur kunci dan bucket proyek](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform#set-a-projects-keys-and-buckets).

### 23 November 2026

* Perbaikan kini telah diterapkan untuk jumlah pencarian web yang kurang terhitung di endpoint [List User Activity](https://platform.claude.com/docs/id/api/beta/organization/analytics/users/list) pada [Claude Enterprise Analytics API](https://platform.claude.com/docs/id/manage-claude/analytics-api). `web_search_count` tingkat atas tidak menghitung setiap alat pencarian yang digunakan Claude dalam chat, sehingga beberapa pencarian tidak terhitung. Sekarang pencarian tersebut sudah disertakan, sehingga jumlahnya bisa lebih tinggi. Sebagian besar pencarian yang ditambahkan berasal dari [Chat and Cowork unified](https://platform.claude.com/docs/id/manage-claude/analytics-api#how-metrics-are-defined).
* Perbaikan pencarian web ini berlaku untuk data tanggal 17 November 2026 (UTC) dan seterusnya, sehingga jumlah yang sudah Anda ambil untuk hari-hari tersebut dapat berubah. Perbaikan ini tidak menghitung ulang hari-hari sebelumnya.
* Perbaikan telah diterapkan untuk penghitungan yang terlalu rendah di endpoint [Get Connector Usage](https://platform.claude.com/docs/id/api/beta/organization/analytics/connectors/list) pada [Claude Enterprise Analytics API](https://platform.claude.com/docs/id/manage-claude/analytics-api). Dalam chat yang terdampak oleh [perubahan penghitungan sesi](https://platform.claude.com/docs/id/release-notes/overview#analytics-api-chat-session-counting), `individual_auth_distinct_user_count` dan `managed_auth_distinct_user_count` tidak menyertakan pengguna yang menggunakan konektor. Untuk sebagian besar organisasi, jumlah ini sekarang menyertakan sebagian besar pengguna tersebut. Jumlahnya bisa lebih tinggi, dan dapat menampilkan angka di tempat yang sebelumnya bernilai `null`.
* Perbaikan konektor ini berlaku untuk data tanggal 19 November 2026 (UTC) dan seterusnya, sehingga jumlah yang sudah Anda ambil untuk hari-hari tersebut dapat berubah. Perbaikan ini tidak menghitung ulang hari-hari sebelumnya.
* Pada 24 November 2026, perbaikan untuk penghitungan aktivitas proyek yang kurang dari seharusnya di [Claude Enterprise Analytics API](https://platform.claude.com/docs/id/manage-claude/analytics-api) akan mulai berlaku. Endpoint [Get Chat Project Usage](https://platform.claude.com/docs/id/api/beta/organization/analytics/apps/chat/projects/list) tidak menyertakan sebagian pesan dalam chat proyek. Salah satu contohnya adalah pesan yang dikirim setelah chat berpindah ke sesi cloud Cowork. Setelah perbaikan, endpoint ini akan menghitung sebagian besar pesan tersebut. `message_count`, `distinct_conversation_count`, dan `distinct_user_count` kemudian dapat menjadi lebih tinggi, dan lebih banyak proyek dapat muncul dalam hasil.
* Endpoint [List User Activity](https://platform.claude.com/docs/id/api/beta/organization/analytics/users/list) akan berubah dengan cara yang sama saat Anda memfilter berdasarkan `project_id`. `message_count` dan `distinct_conversation_count` dapat menjadi lebih tinggi, `last_activity_date` dapat menjadi lebih akhir, dan lebih banyak pengguna dapat muncul. Tanpa filter tersebut, sebagian pesan ini dihitung dalam `chat_cowork_unified_metrics.sessions.message_count`. Jadi, `message_count` chat seorang pengguna dapat lebih tinggi dengan filter dibandingkan tanpa filter.
* Perbaikan untuk proyek ini akan berlaku untuk data tanggal 20 November 2026 (UTC) dan seterusnya, sehingga jumlah yang sudah Anda ambil untuk hari-hari tersebut dapat berubah. Perbaikan ini tidak menghitung ulang hari-hari sebelumnya.
* Kami telah mengumumkan penghentian model Claude Opus 4.5 (`claude-opus-4-5-20251101` dan `claude-opus-4-5`), yang dijadwalkan dipensiunkan di Claude API pada 22 Januari 2027. Kami menyarankan untuk bermigrasi ke Claude Opus 5.5. Untuk memeriksa tanggal yang berlaku di platform lain, lihat [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations).
* Kami telah meluncurkan [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) (EFS) dalam versi beta di Claude Platform, Claude Platform on AWS, dan Claude Models on Google Cloud (Anthropic managed). EFS adalah “Zero Data Retention” (retensi data nol), atau ZDR, untuk organisasi yang memenuhi syarat yang menggunakan [model Claude yang paling mumpuni](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Anthropic tidak menyimpan prompt dan respons Anda. Salinan terenkripsi dari prompt dan respons tersebut, yang disebut “Sealed Safety Data” (data keselamatan tersegel), dikirim ke sebuah bucket di akun cloud Anda sendiri. Workspace yang menggunakan penyimpanan yang dikelola Anthropic tidak termasuk EFS, karena Anthropic menyimpan data keselamatan tersegel milik workspace tersebut. Untuk mendapatkan akses, lihat [Panduan penyiapan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console).
* Kami telah menambahkan dua jenis event ke [webhook organisasi](https://platform.claude.com/docs/id/manage-claude/organization-webhooks#customer-owned-storage-events), yang berstatus beta. Kami mengirim `external_storage.failed` ketika bucket yang Anda gunakan sebagai [penyimpanan milik pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-owned-storage) gagal dalam pemeriksaan harian kami, dan `external_storage.recovered` ketika bucket tersebut kembali lolos pemeriksaan.

### 20 November 2026

* [Claude Enterprise Analytics API](https://platform.claude.com/docs/id/manage-claude/analytics-api) memiliki aturan baru tentang kapan sebuah chat di [Chat and Cowork unified](https://platform.claude.com/docs/id/manage-claude/analytics-api#how-metrics-are-defined) dihitung sebagai sesi.

  * **Aturan baru:** Sebuah sesi dimulai pada saat pertama kali dalam satu hari UTC ketika Claude berhasil menjalankan perintah Bash, membuat file, atau mengedit file di dalam chat tersebut. Sesi berakhir ketika hari tersebut berakhir.
  * **Aturan sebelumnya:** Sebuah chat dihitung sebagai sesi setelah chat tersebut berpindah ke sesi cloud Cowork (sandbox tempat Claude menjalankan kode), termasuk pada hari-hari berikutnya. Mengunggah beberapa jenis file dapat menyebabkan perpindahan tersebut.
  * **Peluncuran:** Perubahan ini menjangkau chat secara bertahap, dan chat yang sudah ada dapat berubah lebih lambat daripada chat yang baru. Hingga saat itu, sebuah chat mengikuti aturan sebelumnya. Aktivitas dari sebelum saat itu tidak dihitung ulang. API tidak menunjukkan aturan mana yang diikuti oleh sebuah chat.

* Di [List User Activity](https://platform.claude.com/docs/id/api/beta/organization/analytics/users/list), jumlah-jumlah berikut dapat berubah. `chat` dan `sessions` adalah objek di dalam `chat_cowork_unified_metrics`.

  * **Sesi:** `sessions.distinct_session_count` dapat menjadi lebih tinggi, atau lebih rendah untuk sebagian pengguna.
  * **Pesan:** Pesan dihitung di `chat` sebelum sesi dimulai dan di `sessions` sesudahnya. `message_count` dapat menjadi lebih tinggi atau lebih rendah di masing-masing objek.
  * **Chat:** `chat.distinct_conversation_count` dapat menjadi lebih tinggi. Sebuah chat dihitung di sana pada setiap hari chat tersebut menerima pesan, bahkan pesan yang dihitung di `sessions`.
  * **Tindakan alat dan edit file:** Keduanya dihitung di `sessions` selama sesi berlangsung. `action_count` dan `file_edit_count` dapat menjadi lebih tinggi atau lebih rendah.
  * **Konektor:** Di sebagian besar chat, `connectors_used_count` dan `distinct_connectors_used_count` terbagi dengan cara yang sama seperti pesan. Jika dijumlahkan di kedua objek, masing-masing dapat menjadi lebih tinggi atau lebih rendah.
  * **Skill dan plugin:** Penggunaannya dihitung di `sessions`, bahkan pada hari tanpa sesi.
  * **Artifacts:** Jumlahnya dapat berpindah antara `chat` dan `sessions`.

* Untuk chat yang telah dijangkau oleh perubahan ini, API tidak mendapatkan nama beberapa skill dan plugin yang tidak dibuat oleh Anthropic, seperti milik Anda sendiri.

  * **List User Activity:** `distinct_skills_used_count` dapat tidak menyertakan skill ini. Jika dijumlahkan di kedua objek, nilainya dapat menjadi lebih rendah.
  * **[Get Skill Usage](https://platform.claude.com/docs/id/api/beta/organization/analytics/skills/list):** Pengeluaran untuk skill ini dapat tidak menyertakan chat tersebut. `estimated_overage_spend` dapat menjadi lebih rendah, dan `attributed_list_price` dapat menjadi lebih rendah atau `null`.
  * **[Get Plugin Usage](https://platform.claude.com/docs/id/api/beta/organization/analytics/plugins/list):** Plugin ini dapat muncul di bawah nilai `plugin_name` `third-party`.

* Di [Get Connector Usage](https://platform.claude.com/docs/id/api/beta/organization/analytics/connectors/list), `individual_auth_distinct_user_count` dan `managed_auth_distinct_user_count` dapat tidak menyertakan sebagian pengguna chat yang telah dijangkau oleh perubahan ini, sehingga nilainya dapat menjadi lebih rendah.

* Jumlah lain dari endpoint penggunaan konektor, skill, dan plugin dapat menjadi lebih tinggi atau lebih rendah.

### 17 November 2026

* Kami telah meluncurkan [Linked billing](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing) dalam versi beta dengan beta header `user-profiles-billing-2026-10-01`. Pelanggan Anda kini dapat membayar penggunaan Claude di aplikasi Anda melalui organisasi Claude mereka sendiri. Setelah pelanggan menautkan organisasinya, atur `billing_policy` pada setiap permintaan `/v1/messages` atau `/v1/chat/completions` untuk memilih siapa yang membayar. Di Claude Console, pelanggan dapat menetapkan batas pengeluaran untuk aplikasi Anda atau membatalkan tautan aplikasi Anda. Linked billing berfungsi untuk pelanggan yang organisasinya membayar Anthropic secara langsung untuk penggunaan API.

### 16 November 2026

* Teks yang dihasilkan oleh Claude Opus 4.6, Claude Opus 4.5, Claude Sonnet 4.5, dan Claude Haiku 4.5 membawa watermark teks Anthropic pada platform yang didukung. [Bagaimana Claude menandai konten yang dihasilkan AI](https://support.claude.com/en/articles/16266773-how-claude-marks-ai-generated-content) mencantumkan platform-platform tersebut. Jika permintaan ke salah satu model ini menetapkan `temperature`, `top_p`, atau `top_k` ke nilai non-default, teks tersebut mungkin tidak membawa watermark. Lihat [Watermark teks](https://platform.claude.com/docs/id/build-with-claude/text-watermark).
* Kami telah menambahkan dua jenis event ke [webhook organisasi](https://platform.claude.com/docs/id/manage-claude/organization-webhooks#encryption-key-events), yang berstatus beta. Kami mengirim `external_key.failed` ketika layanan manajemen kunci Anda terus menolak kunci enkripsi yang dikelola pelanggan, dan `external_key.recovered` ketika kunci tersebut berfungsi kembali.

### 13 November 2026

* [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) pada Compliance API tidak lagi mencatat aktivitas yang dimiliki oleh akun anggota untuk setiap anggota. Feed ini hanya mencatatnya ketika alamat email anggota tersebut berada pada domain yang telah diverifikasi oleh organisasi induk Anda. Aktivitas ini mencakup proses keluar, penghapusan akun, serta proses masuk melalui tautan email atau login sosial. Aktivitas yang dicatat sebelum perubahan ini tetap ada di feed, dan proses masuk SSO tetap dicatat seperti sebelumnya. Untuk mencatat aktivitas ini bagi anggota pada domain lain, verifikasi domain-domain tersebut. Lihat [Aktivitas yang dimiliki oleh akun](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed#activities-that-belong-to-an-account) untuk daftar lengkapnya dan untuk mengetahui bagaimana verifikasi domain dapat memengaruhi SSO.

### 12 November 2026

* Kami telah meluncurkan [Claude Managed Agents yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted). Anda menjalankan seluruh layanan Managed Agents, bukan hanya [sandbox yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes), di infrastruktur Anda sendiri, dan Anda menyimpan agen, sesi, serta riwayat sesi di sana. Server mengirimkan permintaan model ke penyedia yang Anda pilih, yaitu Anthropic secara default. Untuk meminta akses, hubungi tim akun Anthropic Anda.

### 9 November 2026

* Kami telah meluncurkan **Claude Fable 5.2** (`claude-fable-5-2`) dan **Claude Mythos 5.2** (`claude-mythos-5-2`), yang dibangun untuk penalaran yang menuntut dan pekerjaan agentik berjangka panjang. Claude Mythos 5.2 hanya tersedia bagi organisasi yang telah diverifikasi melalui program verifikasi Anthropic, seperti [Cyber Verification Program](https://support.claude.com/en/articles/14604842). Biaya keduanya $8 USD per MTok input dan $40 USD per MTok output. Claude Fable 5.2 tersedia di Claude API, [Amazon Bedrock (`bedrock-runtime`)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy), [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), dan [Claude in Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry). Lihat [Yang baru di Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/whats-new-fable-5-2), [panduan migrasi Claude Fable 5.2 dan Claude Mythos 5.2](https://platform.claude.com/docs/id/models/fable-5-2/migration-guide), dan [Prompting Claude Fable 5.2](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5-2).
* Empat perubahan dari Claude Fable 5.1 dapat merusak kode pada model-model ini. Jika `prefix_mismatch_behavior` tidak diatur, permintaan yang gagal dalam [“prefix check” (pemeriksaan prefiks)](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#outcomes) akan mendapatkan error 400 di setiap akun. Sebelum Anda beralih, [periksa apakah kode Anda mengubah `system`, `tools`, atau pesan sebelumnya](https://platform.claude.com/docs/id/models/fable-5-2/migration-guide#fable-5-2-preserved-thinking). Tidak ada model lain yang membaca blok pemikiran dari kedua model ini, jadi API [tidak menyertakan blok-blok tersebut saat terjadi perpindahan model](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#switching-models), tanpa error. Tool `computer_20251124` yang lebih lama mengembalikan error 400 di mana pun kecuali Amazon Bedrock, jadi [beralihlah ke toolset “computer use” (penggunaan komputer)](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool#migrate-from-computer-20251124). Sebagai executor [alat advisor](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool#model-compatibility), keduanya hanya menerima Claude Fable 5.2 atau Claude Mythos 5.2 sebagai advisor, dan advisor lainnya akan mengembalikan error 400.
* Blok pemikiran dari kedua model [hanya berfungsi di akun yang menghasilkannya](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#account-bound-thinking) atau di akun yang terhubung dengannya. Kedua model memerlukan [retensi data 30 hari](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) dan tidak tersedia di bawah “zero data retention” (retensi data nol) kecuali secara tegas diizinkan oleh Anthropic.
* [Dreams](https://platform.claude.com/docs/id/managed-agents/dreams) (“research preview” (pratinjau riset)) kini mendukung Claude Fable 5.2. Lihat [Model yang didukung](https://platform.claude.com/docs/id/managed-agents/dreams#feature-availability).
* Kami telah meluncurkan [mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) untuk Claude Fable 5.2 dalam permintaan Messages API di Claude API. Mode cepat memberikan token output per detik hingga 2,5x lebih tinggi, dengan harga $16 USD per MTok input dan $80 USD per MTok output. Atur `speed: "fast"` pada permintaan Anda, tanpa header beta.

### 5 November 2026

* [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) kini menyertakan data Security posture, dalam versi beta untuk organisasi Claude Enterprise. [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) mencatat perubahan pada atestasi di halaman **Security posture** dalam **Pengaturan organisasi** claude.ai. Endpoint `GET /v1/compliance/organizations/{organization_id}/security_posture` mengembalikan hasil Security posture terkini dari sebuah organisasi. Lihat [Security posture di Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview).
* Anda sekarang dapat menyiapkan “IP allowlist” (daftar izin IP) untuk organisasi Anda di Claude Console, dalam beta. Permintaan ke layanan yang tercakup dari alamat yang tidak ada dalam daftar Anda akan ditolak, sehingga membatasi tempat kunci API yang bocor dapat digunakan. Tambahkan alamat IPv4 dan IPv6 atau rentang CIDR, hingga 1.000 per organisasi. Lihat [Allowlist IP](https://platform.claude.com/docs/id/manage-claude/ip-allowlist) untuk mengetahui apa saja yang tercakup dan cara menyiapkannya.
* Anda sekarang dapat mengeluarkan anggota organisasi Claude Enterprise (claude.ai) Anda dari sesi mereka di Claude di mana saja dengan Admin API. Kemampuan ini tersedia dalam versi beta. Lihat [referensi Admin API](https://platform.claude.com/docs/id/api/beta/organization). Anggota tetap berada di organisasi dan dapat masuk kembali. Lihat [Mengeluarkan anggota dari semua sesi di mana saja](https://platform.claude.com/docs/id/manage-claude/user-management#sign-a-member-out-everywhere) untuk header beta dan untuk apa yang tidak diakhiri oleh permintaan tersebut.

### 4 November 2026

* Kami telah menambahkan [kode error](https://platform.claude.com/docs/id/api/errors#error-codes) ke SDK sehingga Anda dapat menangani satu penyebab error tanpa mengurai body respons. Setiap error API kini membawa kode error, pesan, dan detail dari API, dan setiap kode error memiliki kelas exception tersendiri (di Go, sebuah konstanta). Untuk menggunakan kode error, perbarui ke [versi terbaru SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview#latest-versions). Lihat [Menangani error](https://platform.claude.com/docs/id/api/handle-errors).

### 3 November 2026

* Teks yang dihasilkan oleh Claude Mythos 5, Claude Opus 4.7, dan Claude Sonnet 4.6 membawa watermark teks Anthropic pada platform yang tercantum di [Bagaimana Claude menandai konten yang dihasilkan AI](https://support.claude.com/en/articles/16266773-how-claude-marks-ai-generated-content). Pada Claude Sonnet 4.6, teks yang dihasilkan untuk permintaan yang menetapkan `temperature`, `top_p`, atau `top_k` ke nilai non-default mungkin tidak membawanya. Lihat [Watermark teks](https://platform.claude.com/docs/id/build-with-claude/text-watermark).

### 2 November 2026

* Percakapan panjang dan loop agen pada Messages API kini dapat mengirim permintaan yang lebih kecil dan mendapatkan waktu hingga token pertama yang lebih rendah dengan [thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads), dalam versi beta dengan header beta `message-threads-2026-08-12`. API menyimpan percakapan di server, sehingga setiap permintaan berikutnya hanya mengirim pesan baru. Thread kedaluwarsa 5 menit setelah permintaan terakhirnya dan dihapus paling lambat 1 jam setelah penggunaan terakhirnya. Thread pesan tersedia di Claude API, [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), Claude Models on Google Cloud (Anthropic managed), dan [Claude di Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry).

### 30 Oktober 2026

* Kami telah menghentikan penggunaan (deprecate) [mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) untuk Claude Opus 4.8, dengan penghapusan pada 30 November 2026. Setelah penghapusan, permintaan ke `claude-opus-4-8` dengan `speed: "fast"` akan mengembalikan error. Untuk terus menggunakan mode cepat, bermigrasilah ke [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview). Baca selengkapnya di [Ketersediaan model mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode#supported-models).

### 29 Oktober 2026

* Kami telah meluncurkan [Usage and Cost Analytics API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api) dalam versi beta dengan header beta `analytics-usage-cost-2026-08-24`. Endpoint `/v1/organizations/analytics/usage` dan `/v1/organizations/analytics/cost` miliknya melaporkan penggunaan token dan biaya untuk organisasi Claude Console dan Claude Enterprise. Anda dapat memfilter dan mengelompokkan hasil berdasarkan dimensi seperti model, workspace, kunci API, serta pengguna atau akun layanan di balik setiap permintaan.
* [API Penggunaan dan Biaya](https://platform.claude.com/docs/id/manage-claude/usage-cost-api) kini menjadi API lama (legacy), begitu pula endpoint `usage_report`, `cost_report`, `user_usage_report`, dan `user_cost_report` dari [Claude Enterprise Analytics API](https://platform.claude.com/docs/id/manage-claude/analytics-api). Semuanya tetap didukung. Untuk memindahkan integrasi yang sudah ada, lihat [Migrasi dari Usage and Cost API](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api#migrate-from-usage-cost-api) atau [Migrasi dari laporan penggunaan dan biaya Claude Enterprise](https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api#migrate-from-enterprise-analytics-reports).

### 28 Oktober 2026

* Kami telah menaikkan [ukuran permintaan maksimum](https://platform.claude.com/docs/id/api/overview#request-size-limits) untuk Messages API dan Token Counting API dari 32 MB menjadi 128 MB di Claude API pihak pertama.

### 23 Oktober 2026

* [Claude Tag API](https://platform.claude.com/docs/id/manage-claude/claude-tag-api) tersedia dalam beta untuk organisasi Claude Enterprise dengan header beta `experimental-claude-tag-2026-10-21`. Endpoint `/v1/organizations/claude_tag/` dari API ini membaca dan mengubah pengaturan [Claude Tag](https://claude.com/docs/claude-tag/overview) pada channel Slack dan workspace Slack, menampilkan pengaturan mana yang berlaku di sebuah channel dan dari mana masing-masing berasal, serta melampirkan Paket akses. Panggil API ini dengan kunci Admin API yang dibuat oleh pemilik utama Anda di claude.ai dengan scope `read:claude_tag` atau `write:claude_tag`. API ini tidak tersedia untuk organisasi Claude Platform (Claude Console).

### 22 Oktober 2026

* Kami telah meluncurkan [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), yaitu Claude API yang dioperasikan oleh Anthropic dan diakses melalui proyek Google Cloud Anda. Google Cloud IAM mengontrol akses. Google Cloud Marketplace menangani penagihan.
* [Mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) tersedia untuk Claude Opus 5.5 di Claude Models on Google Cloud (Anthropic managed).

### 21 Oktober 2026

* Kami telah merilis versi API `2026-10-21`. [Migrasi ke versi API 2026-10-21](https://platform.claude.com/docs/id/api/migration-2026-10-21) menunjukkan cara melakukan upgrade.
* Kami telah merilis versi baru dari [SDK klien](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) dan [CLI `ant`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart) yang mengirimkan versi API `2026-10-21` secara default: Python SDK 2.0.0, TypeScript SDK 1.0.0, C# SDK 13.0.0, Go SDK 2.0.0, Java SDK 3.0.0, PHP SDK 1.0.0, Ruby SDK 2.0.0, dan CLI `ant` 2.0.0. Lihat [Beralih ke 2026-10-21](https://platform.claude.com/docs/id/api/migration-2026-10-21#upgrade).
* Versi SDK dan CLI yang baru juga memiliki “breaking changes” (perubahan yang merusak kompatibilitas) yang tidak bergantung pada versi API, dan dilisensikan di bawah Apache 2.0, bukan Lisensi MIT. Lihat [Perubahan SDK dan CLI](https://platform.claude.com/docs/id/api/migration-2026-10-21#sdk-changes).
* Kami telah menambahkan field `enforcement_status` dan `enforcement_actions` ke [profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles), sehingga Anda dapat melihat apakah Anthropic telah membatasi atau memblokir salah satu pelanggan akhir Anda. Untuk menemukan profil yang memiliki pembatasan atau pemblokiran yang masih aktif, [tampilkan daftar profil Anda](https://platform.claude.com/docs/id/api/user_profiles/list) dengan filter `enforcement_status[]` yang baru. Lihat [Memeriksa apakah Anthropic telah membatasi atau memblokir sebuah profil](https://platform.claude.com/docs/id/manage-claude/user-profiles#check-whether-anthropic-has-restricted-or-banned-a-profile).

### 20 Oktober 2026

* [Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks) telah keluar dari beta untuk organisasi Claude Enterprise.
* Kami telah meluncurkan [profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles), sehingga Anda dapat memberi tahu Anthropic untuk pelanggan akhir mana setiap permintaan API ditujukan. Jika Anda mengoperasikan platform atau gateway, atau menjual kembali akses API, “safety enforcement action” (tindakan penegakan keamanan) dengan begitu dapat diterapkan pada satu pelanggan akhir alih-alih seluruh organisasi Anda. SDK dan CLI `ant` mendukung [endpoint `/v1/user_profiles`](https://platform.claude.com/docs/id/api/user_profiles) yang baru.
* Kami telah menambahkan [webhook organisasi](https://platform.claude.com/docs/id/manage-claude/organization-webhooks) ke [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api), dalam beta dengan header beta `webhooks-2026-10-07`. [Endpoint `/v1/organizations/webhooks`](https://platform.claude.com/docs/id/api/beta/organization/webhooks) mendaftarkan endpoint webhook untuk dua jenis event: satu untuk saat Anthropic membatasi atau memblokir salah satu profil pengguna organisasi Anda, dan satu untuk saat pembatasan atau pemblokiran tersebut berakhir. Untuk meminta akses, hubungi tim akun Anthropic Anda.
* Admin organisasi kini dapat menonaktifkan web fetch untuk organisasi mereka di halaman [**Kemampuan**](https://platform.claude.com/settings/capabilities) pada Claude Console. Saat web fetch nonaktif, permintaan Messages API yang menyertakan alat web fetch gagal dengan error 400. Dalam sesi Claude Managed Agents, panggilan `web_fetch` justru mengembalikan hasil error kepada agen. Saat web fetch aktif, admin juga dapat menetapkan domain yang diizinkan atau diblokir untuk web fetch di halaman yang sama. Lihat [Cara menggunakan web fetch](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-fetch-tool#how-to-use-web-fetch) dan [Pemfilteran domain](https://platform.claude.com/docs/id/agents-and-tools/tool-use/server-tools#domain-filtering).
* Di Claude Managed Agents, [alat `web_fetch`](https://platform.claude.com/docs/id/managed-agents/tools#available-tools) kini mengikuti pembatasan domain web fetch organisasi Anda yang ditetapkan di halaman [**Kemampuan**](https://platform.claude.com/settings/capabilities) pada Claude Console. Sebuah URL, termasuk URL yang dicapai melalui pengalihan, harus lolos daftar organisasi sekaligus daftar `allowed_domains` atau `blocked_domains` pada alat `web_fetch` milik agen. Lihat [Membatasi domain pencarian web dan web fetch](https://platform.claude.com/docs/id/managed-agents/tools-web-restrictions).
* Di Claude Managed Agents, sesi mengikuti pengaturan pencarian web organisasi Anda di halaman [**Kemampuan**](https://platform.claude.com/settings/capabilities) pada Claude Console: pengaturan **Izinkan pencarian web** sejak 6 Oktober, dan pembatasan domain pencarian web-nya sejak 14 Oktober. Agen hanya menerima hasil pencarian yang diizinkan oleh pembatasan domain organisasi sekaligus daftar `allowed_domains` atau `blocked_domains` pada [alat `web_search`](https://platform.claude.com/docs/id/managed-agents/tools#available-tools) milik agen. Lihat [Membatasi domain pencarian web dan web fetch](https://platform.claude.com/docs/id/managed-agents/tools-web-restrictions).

### 15 Oktober 2026

* Kami telah menambahkan `capabilities.thinking.types.between_tools` ke [Models API](https://platform.claude.com/docs/id/api/models/list). `GET /v1/models` dan `GET /v1/models/{model_id}` kini melaporkan apakah setiap model menerima `thinking: {type: "between_tools"}`, yang menonaktifkan pemikiran di awal. Lihat [Menggunakan Models API](https://platform.claude.com/docs/id/models/overview#using-the-models-api).
* [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) kini mengembalikan teks yang disimpan setiap anggota organisasi sebagai **Instruksi untuk Claude** di claude.ai dan sebagai **Instruksi global** di Cowork, dalam beta untuk organisasi Claude Enterprise. Panggil `GET /v1/compliance/organizations/{org_uuid}/user_preferences` dengan Compliance Access Key Anda yang sudah ada dan scope `read:compliance_user_data`. Lihat [Mencantumkan preferensi pengguna](https://platform.claude.com/docs/id/manage-claude/compliance-org-data#list-user-preferences).
* [Mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) telah keluar dari pratinjau riset untuk Claude Opus 5.5, dan Anda tidak perlu lagi meminta akses. Permintaan ke Claude Opus 5.5 tidak lagi memerlukan header beta `fast-mode-2026-02-01`, dan permintaan yang masih mengirimkannya tetap berfungsi. Claude Opus 5.5 kini memiliki “rate limit” (batas laju) mode cepat default di tingkat penggunaan Start, Build, dan Scale. Mode cepat untuk Claude Opus 5 dan Claude Opus 4.8 tetap dalam pratinjau riset. Tetap kirimkan header beta dengan permintaan mode cepat ke model-model tersebut.
* [Mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) untuk Claude Opus 5.5 kini tersedia di [Claude di Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry) untuk deployment yang di-hosting di Azure.

### 14 Oktober 2026

* Kami telah meluncurkan [ekspor OpenTelemetry](https://platform.claude.com/docs/id/manage-claude/opentelemetry) dalam beta, sehingga Anda dapat melacak permintaan Messages API dan sesi Claude Managed Agents di platform observabilitas Anda. Claude SDK memancarkan span dalam Python, TypeScript, C#, Go, Java, PHP, dan Ruby. Untuk mendapatkan span dari API, [tambahkan tujuan OpenTelemetry](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api#add-a-destination) di Claude Console.
* [Deployment terjadwal](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments) Claude Managed Agents kini [tersedia di Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#claude-managed-agents).

### 9 Oktober 2026

* Anda kini dapat mengizinkan agen Claude Managed Agents menggunakan [alur kerja dinamis](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#dynamic-workflows), dalam versi beta dengan header beta `managed-agents-2026-04-01`. Untuk pekerjaan yang terdiri dari banyak bagian, seperti meninjau ratusan dokumen, agen dapat menulis sebuah workflow. Workflow adalah program yang menjalankan banyak agen dalam beberapa fase dan menggabungkan hasilnya. Server menjalankannya di latar belakang sebagai sebuah workflow run (eksekusi workflow). Untuk [mengaktifkan alur kerja dinamis](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#turn-on-dynamic-workflows), atur field `multiagent` milik agen ke `{"type": "multiagent_20261001", "workflows": {"type": "enabled"}}`. Untuk memandu agen, beri tahu agen dalam prompt sistemnya kapan harus memulai sebuah eksekusi. Ikuti setiap eksekusi melalui event `workflow_run.*` pada aliran event sesi. Lihat [Eksekusi workflow](https://platform.claude.com/docs/id/managed-agents/workflow-runs).

### 8 Oktober 2026

* Endpoint chat [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) kini juga mengembalikan chat dari pengalaman Claude terpadu, dalam beta untuk organisasi Claude Enterprise, dengan Compliance Access Key Anda yang sudah ada. Lihat [Mengambil dan menghapus chat, file, dan proyek](https://platform.claude.com/docs/id/manage-claude/compliance-content-data).
* Compliance API kini dapat mengunduh dokumen Claude Docs sebagai file Word, dalam beta. Lihat [Mengambil file dan artifact](https://platform.claude.com/docs/id/manage-claude/compliance-content-data#retrieve-files-and-artifacts).

### 7 Oktober 2026

* Kami telah menurunkan harga pembacaan cache prompt pada Claude Sonnet 5.5 dari $0,20 USD menjadi $0,10 USD per juta token: 0,05x harga input dasar, bukan 0,1x. Penulisan cache dan semua harga lainnya tidak berubah. Lihat [Harga “prompt caching” (caching prompt)](https://platform.claude.com/docs/id/about-claude/pricing#prompt-caching).
* Kami telah meluncurkan **Claude Haiku 5.5** (`claude-haiku-5-5`), model kami yang paling mumpuni yang disetel untuk pekerjaan bervolume tinggi dan sensitif terhadap latensi. Model ini memiliki [“context window” (jendela konteks) 1M token](https://platform.claude.com/docs/id/build-with-claude/context-windows), maksimum 128k token output, dan [“adaptive thinking” (pemikiran adaptif)](https://platform.claude.com/docs/id/build-with-claude/thinking) dengan [parameter effort](https://platform.claude.com/docs/id/build-with-claude/effort). Model ini tersedia di Claude API, [Claude di Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock), [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), dan [Claude di Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry). Lihat [Yang baru di Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/whats-new-haiku-5-5).
* Kode yang ditulis untuk Claude Haiku 4.5 dapat rusak pada Claude Haiku 5.5. “Extended thinking” (pemikiran diperpanjang) manual (`budget_tokens`), parameter sampling `temperature`, `top_p`, dan `top_k`, serta prefill pesan asisten masing-masing dapat mengembalikan error 400. `computer_20250124` juga mengembalikan error 400: gunakan toolset `computer_toolset_20260801` di Claude API dan Google Cloud, atau `computer_20251124` di Amazon Bedrock. Permintaan yang mengirim kembali blok pemikiran setelah ada perubahan pada `system`, `tools`, atau giliran sebelumnya juga dapat mengembalikan error 400. Pemikiran adaptif aktif secara default, sehingga respons dapat diawali dengan blok `thinking`, dan teksnya dihilangkan kecuali Anda mengatur `thinking.display` ke `"summarized"`. Claude Haiku 5.5 juga menggunakan tokenizer yang menghasilkan lebih banyak token untuk teks yang sama. Lihat [panduan migrasi Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/migration-guide) untuk setiap perubahan. Untuk pola prompting khusus model, lihat [Menulis prompt untuk Claude Haiku 5.5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5).
* Python SDK 1.12.0 dan TypeScript SDK 0.132.0 menambahkan kelas, dalam versi beta, untuk [alat penggunaan browser](https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-tool) dan [alat penggunaan komputer](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool). Anda membuat subclass dari salah satunya dan menulis satu metode per alat untuk otomatisasi browser atau desktop Anda sendiri. SDK menjalankan loop alat, kebijakan URL dan file yang Anda tetapkan untuk browser, serta callback persetujuan Anda. Lihat [Penggunaan browser dan komputer dengan toolset SDK](https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-sdk).
* Paket Claude Max, Ultra, dan Team kini menyertakan kredit API bulanan. Untuk mempelajari cara mengklaimnya, lihat [Kredit API untuk paket Max, Ultra, dan Team](https://platform.claude.com/docs/id/about-claude/api-credits-for-subscribers).
* Di Claude Managed Agents, environment cloud dengan jaringan `limited` kini juga menerapkan `allowed_hosts`-nya pada alat `web_search` dan `web_fetch`. Panggilan `web_fetch` untuk URL pada host yang tidak cocok dengan `allowed_hosts` mengembalikan hasil error `url_not_allowed` kepada agen. `web_search` menghilangkan hasil dari host semacam itu. Ketika `allowed_hosts` tidak mencantumkan host apa pun, kedua alat tersebut tidak mengembalikan halaman maupun hasil pencarian. `allow_package_managers` dan `allow_mcp_servers` tidak menambahkan host untuk alat-alat ini. Agar alat dapat menjangkau suatu host, tambahkan host tersebut ke `allowed_hosts`, yang juga membukanya untuk sandbox. Jaringan `unrestricted` dan environment self-hosted tidak membatasi alat-alat ini. Lihat [Jaringan environment](https://platform.claude.com/docs/id/managed-agents/environments#networking).
* Dengan jaringan `limited`, pembuatan sesi gagal dengan error 400 ketika `allowed_domains` dari alat web yang diaktifkan memiliki entri yang tidak berada dalam `allowed_hosts`. Hal yang sama berlaku untuk pembaruan sesi yang menambahkan entri semacam itu. Entri `allowed_hosts` cocok dengan satu host persis kecuali diawali dengan `*.`, sehingga `docs.example.com` tidak berada dalam `["example.com"]`. Untuk memperbaiki error tersebut, tambahkan host ke `allowed_hosts` atau hapus entri dari `allowed_domains`. Lihat [Membatasi domain pencarian web dan web fetch](https://platform.claude.com/docs/id/managed-agents/tools-web-restrictions).
* Di Claude Managed Agents, [alat `web_fetch`](https://platform.claude.com/docs/id/managed-agents/tools#available-tools) kini hanya mengambil URL yang sudah muncul dalam sesi, misalnya dalam teks pesan pengguna, dalam hasil `web_search`, atau dalam halaman yang dikembalikan `web_fetch` sebelumnya. Hal ini mengurangi risiko eksfiltrasi data. URL yang hanya muncul dalam output Claude sendiri, prompt sistem agen, dokumen terlampir, atau output alat seperti `bash`, `read`, atau alat MCP tidak dihitung: panggilan `web_fetch` untuk URL tersebut mengembalikan hasil error `url_not_in_prior_context` kepada agen. Agar agen dapat mengambil suatu URL, kirimkan URL tersebut dalam teks event `user.message`.

### 6 Oktober 2026

* Kami telah menambahkan `capabilities.server_tools` ke [Models API](https://platform.claude.com/docs/id/api/models/list). `GET /v1/models` dan `GET /v1/models/{model_id}` kini melaporkan apakah setiap model menerima alat pencarian web dan eksekusi kode. Untuk memeriksa apakah suatu model menerima alat eksekusi kode, baca `capabilities.server_tools.code_execution`. `capabilities.code_execution` tingkat atas melaporkan apakah kode dapat memanggil alat lain dalam permintaan Anda. Lihat [Menggunakan Models API](https://platform.claude.com/docs/id/models/overview#using-the-models-api).

### 5 Oktober 2026

* Kami telah menambahkan `capabilities.thinking.types.disabled` ke [Models API](https://platform.claude.com/docs/id/api/models/list). `GET /v1/models` dan `GET /v1/models/{model_id}` kini melaporkan apakah setiap model menerima `thinking: {type: "disabled"}`, yang menonaktifkan pemikiran. Lihat [Menggunakan Models API](https://platform.claude.com/docs/id/models/overview#using-the-models-api).

### 1 Oktober 2026

* Kami telah menambahkan field `line` ke [Models API](https://platform.claude.com/docs/id/api/models/list). `GET /v1/models` dan `GET /v1/models/{model_id}` kini mengembalikan lini model tempat setiap model berada. Misalnya, Claude Opus 4.5 dan Claude Opus 4.6 sama-sama melaporkan `opus`. Gunakan `line` untuk mengelompokkan model tanpa mengurai ID-nya. `line` bernilai `null` untuk model yang tidak termasuk dalam lini mana pun. Lihat [Menggunakan Models API](https://platform.claude.com/docs/id/models/overview#using-the-models-api).
* [Dreams](https://platform.claude.com/docs/id/managed-agents/dreams) (pratinjau riset) kini mendukung Claude Opus 5.5, Claude Fable 5.1, dan Claude Sonnet 5.5. Lihat [Model yang didukung](https://platform.claude.com/docs/id/managed-agents/dreams#feature-availability).

### 30 September 2026

* Di Python SDK 1.10.0, TypeScript SDK 0.130.0, C# SDK 12.52.0, Go SDK 1.77.0, Java SDK 2.67.0, PHP SDK 0.53.0, Ruby SDK 1.75.0, dan CLI `ant` versi 1.37.0, metode [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api) untuk info organisasi, anggota, undangan, workspace, kunci API, batas laju, akun layanan, workload identity federation, kunci enkripsi yang dikelola pelanggan, dan pengaturan kepatuhan telah keluar dari beta: panggil metode tersebut di bawah `client.organization` dan `ant organization`. Rilis-rilis ini juga tetap mempertahankan `client.beta.organization` dan `ant beta:organization`.
* Kami mengumumkan penghentian model Claude Sonnet 4.5 (`claude-sonnet-4-5-20250929`), dengan penonaktifan di Claude API dijadwalkan pada 30 November 2026. Kami merekomendasikan migrasi ke [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview). Baca selengkapnya di [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations).

### 28 September 2026

* Kami telah meluncurkan **Claude Sonnet 5.5** (`claude-sonnet-5-5`). Model ini tersedia di Claude API, [Claude di Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock), [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), dan [Claude di Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry). Untuk jendela konteks, batas output, dan harganya, lihat [halaman model Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview).
* Kode yang ditulis untuk Claude Sonnet 5 dapat rusak pada Claude Sonnet 5.5 dalam lima cara. Untuk menonaktifkan pemikiran di awal, kirimkan `thinking: {"type": "between_tools"}` alih-alih `"disabled"`, pada effort `high` atau lebih rendah. Penggunaan alat paksa (`tool_choice` dengan tipe `any` dan `tool`) mengembalikan error 400. Blok pemikiran terikat pada model dan percakapan. Di Claude API dan Claude Models on Google Cloud (Google managed), alat penggunaan komputer `computer_20251124` yang lebih lama tidak diterima. Alat advisor menolak Claude Opus 4.8, Claude Opus 4.7, dan Claude Sonnet 5 sebagai advisor. Lihat [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview) untuk spesifikasi. Untuk pola prompting khusus model, lihat [Prompting untuk Claude Sonnet 5.5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5).
* Blok pemikiran yang dihasilkan Claude Sonnet 5.5 hanya berfungsi di akun yang menghasilkannya, atau di akun yang terhubung dengannya. Ketika akun lain mengirim salah satu blok ini, API membuang blok tersebut sebelum model melihatnya, dan permintaan berhasil. Blok dari model sebelumnya tidak terpengaruh. Lihat [Blok pemikiran tetap berada di akun yang menghasilkannya](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#account-bound-thinking).
* Activity Feed pada [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) kini mencatat `system_actor` pada aktivitas memori dari migrasi massal yang dilakukan Anthropic dari [pengalaman memori lama (legacy memory experience)](https://support.claude.com/en/articles/11817273). Nilai `service` milik aktor tersebut adalah `memory-migration`. Sebelumnya, aktivitas memori ini memiliki `user_actor` untuk pengguna yang memiliki memori tersebut. Perubahan ini tidak memberi label ulang pada aktivitas yang sudah tercatat. Lihat [Memahami objek Activity](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed#understand-the-activity-object).

### 24 September 2026

* Kami melanjutkan kembali penagihan untuk penolakan (refusal) yang terjadi sebelum output apa pun ketika `stop_details.category` bernilai `"bio"`, `"frontier_llm"`, atau `"reasoning_extraction"`, yaitu kategori tempat kami mengukur volume false positive yang rendah. Penolakan di tengah stream sudah ditagih sebelumnya. Penolakan yang ditagih berdasarkan perubahan ini dikenakan biaya seperti permintaan lainnya, sesuai tarif model yang menjalankannya. Penolakan sebelum output apa pun dalam kategori lain tetap tidak ditagih, dan kredit fallback tidak berubah. Perubahan ini berlaku di semua platform. Lihat [Harga penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/pricing).
* Endpoint sesi lokal [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) telah keluar dari beta untuk sesi Claude for Microsoft 365 di Excel, PowerPoint, Word, dan Outlook (nilai `product_surface` yang diawali dengan `office_agents`). Lihat [Sesi di mesin pengguna](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions).
* [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) dari [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) tidak lagi mengembalikan nama file, nama dokumen proyek, atau judul artifact. Field `filename` dan `title` pada aktivitas file, dokumen proyek, dan artifact kini selalu kosong atau dihilangkan, termasuk pada aktivitas yang tercatat sebelum perubahan ini. Untuk mencari nama atau judul berdasarkan ID pada aktivitas, gunakan Compliance Access Key dengan scope `read:compliance_user_data`. Lihat [Memahami objek Activity](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed#understand-the-activity-object).

### 23 September 2026

* [Diagnostik cache](https://platform.claude.com/docs/id/build-with-claude/cache-diagnostics) telah keluar dari beta di Claude API dan tidak lagi memerlukan header beta `cache-diagnosis-2026-04-07`. Sertakan objek `diagnostics` pada permintaan Messages untuk ikut serta; permintaan yang masih mengirim header tersebut tetap berfungsi seperti sebelumnya. Respons dari `POST /v1/messages` kini selalu menyertakan field `diagnostics`, yang bernilai `null` ketika permintaan tidak menyertakan objek `diagnostics`.

### 22 September 2026

* Kami telah meluncurkan **Claude Opus 5.5** (`claude-opus-5-5`), model untuk pekerjaan coding agentik dan pekerjaan pengetahuan yang berjalan lama. Model ini memiliki [jendela konteks 1M token](https://platform.claude.com/docs/id/build-with-claude/context-windows), token output maksimum 128k, dan [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking) yang selalu aktif, dengan harga $4 / $20 USD per MTok (Claude Opus 5 seharga $5 / $25 USD). Claude Opus 5.5 tersedia di Claude API, [Claude di Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock), [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), dan [Claude di Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry). Lihat [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview) untuk spesifikasi.
* Pada Claude Opus 5.5, pemikiran tidak dapat dinonaktifkan: `thinking: {"type": "disabled"}` dan `thinking: {"type": "enabled", ...}` mengembalikan error 400. Hilangkan field `thinking` dan kontrol kedalaman pemikiran dengan [parameter effort](https://platform.claude.com/docs/id/build-with-claude/effort). `tool_choice` dengan tipe `any` dan `tool` juga mengembalikan error 400, seperti pada Claude Fable 5.1; gunakan `auto` dengan [penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use). Di Claude API dan Claude Models on Google Cloud (Google managed), [penggunaan komputer](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool) pada model ini memerlukan toolset `computer_toolset_20260801`. Alat `computer_20251124` yang lebih lama mengembalikan error 400 di sana. Di Amazon Bedrock, `computer_20251124` tetap berfungsi.
* [Mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) (pratinjau riset) tersedia untuk Claude Opus 5.5 di Claude API.
* Alat kini dapat didefinisikan di dalam [pesan sistem di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#define-tools-in-a-message-beta), dalam beta di Claude API dengan header beta `inline-tools-2026-09-15`. Blok `tool_addition` dapat membawa definisi lengkap alat (`tool: {"type": "tool_definition", "definition": {...}}`), sehingga Anda dapat menambahkan alat, mengubah skemanya, atau memindahkan alat server ke versi yang lebih baru tanpa mengedit `tools` atau membatalkan cache prompt. Header yang sama mencakup penambahan dan penghapusan alat berdasarkan referensi. Dengan header beta `mcp-client-2026-09-15` dari konektor MCP juga, definisi tersebut dapat berupa toolset MCP, dan respons mencatat daftar alat yang diambil dari setiap server dalam blok `mcp_tool_listing`, yang mengunci daftar tersebut saat Anda mengirimkannya kembali.

### 18 September 2026

* Untuk [diagnostik cache](https://platform.claude.com/docs/id/build-with-claude/cache-diagnostics), respons terhadap permintaan yang mengirim header beta `cache-diagnosis-2026-04-07` kini selalu menyertakan field `diagnostics`. Field tersebut bernilai `null` ketika permintaan tidak menyertakan objek `diagnostics`. Sebelumnya field tersebut dihilangkan dalam kasus itu.
* Endpoint sesi lokal [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) kini juga mengembalikan transkrip sesi Claude in Chrome (nilai `product_surface` `claude_in_chrome`), dalam beta untuk organisasi Claude Enterprise, dengan Compliance Access Key Anda yang sudah ada dan scope `read:compliance_user_data`. Lihat [Sesi di mesin pengguna](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions).

### 14 September 2026

* Messages API kini dapat [memadatkan percakapan sesuai permintaan](https://platform.claude.com/docs/id/build-with-claude/compaction-on-demand) di Claude API, dalam beta dengan header beta `compact-2026-09-04`. Kirim parameter tingkat atas `compaction`, dan API mengembalikan blok `compaction` bertanda tangan yang merangkum pesan yang Anda kirim. Pada permintaan berikutnya, kirim blok tersebut terlebih dahulu, sebagai pengganti pesan-pesan tersebut. Anda memilih kapan melakukan pemadatan, permintaan dapat berjalan di latar belakang, dan Anda dapat mempertahankan giliran terbaru kata demi kata setelah ringkasan. Pada model dengan pemikiran yang dipertahankan, pemikiran dalam giliran yang dipertahankan tersebut dapat tetap valid.
* Dengan header beta `thinking-binding-controls-2026-08-01`, `input_transformations` mendapatkan tipe entri kedua, `thinking_mismatch_allowed`. Entri ini menyebutkan blok pemikiran yang gagal dalam [pemeriksaan prefiks](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#prefix-check) tetapi tetap mencapai model tanpa perubahan, karena API tidak memberlakukan pemeriksaan tersebut pada permintaan itu. Catat entri-entri ini untuk menemukan pengeditan pada `system`, `tools`, atau pesan sebelumnya sebelum Anda memberlakukan pemeriksaan tersebut dengan [`prefix_mismatch_behavior`](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#preserved-thinking-controls). Lihat [Pantau lalu lintas produksi](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#watch-production-traffic).

### 10 September 2026

* Kebijakan izin Claude Managed Agents kini menyertakan `auto`: server mengevaluasi setiap panggilan alat agen atau MCP dan menjalankannya, menolaknya, atau menjeda untuk menunggu persetujuan Anda. Event `agent.tool_use` dan `agent.mcp_tool_use` melaporkan bagaimana setiap panggilan dievaluasi dalam field `evaluation` di samping `evaluated_permission`. Lihat [Biarkan server mengevaluasi setiap panggilan dengan `auto`](https://platform.claude.com/docs/id/managed-agents/permission-policies#let-the-server-evaluate-each-call-with-auto).
* Versi 1.32.0 dari CLI `ant` menambahkan `ant beta:sessions connect`, yang menghubungkan terminal Anda ke sesi Claude Managed Agents. Anda dapat mengikuti sesi secara langsung, mengirim pesan, dan mengizinkan atau menolak panggilan alat yang sedang menunggu persetujuan. Berikan `--web` untuk menyajikan penampil sesi Claude Console secara lokal dan membuka sesi di sana sebagai gantinya. Lihat [Terhubung ke sesi Managed Agents dari terminal Anda](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/sessions-connect).

### 9 September 2026

* Untuk [diagnostik cache](https://platform.claude.com/docs/id/build-with-claude/cache-diagnostics), API kini menyimpan fingerprint permintaan hanya ketika permintaan menyertakan objek `diagnostics`. Permintaan yang hanya mengirim header beta `cache-diagnosis-2026-04-07` tetap diterima, tetapi tidak ada fingerprint yang disimpan. Giliran berikutnya yang mengarahkan `previous_message_id` ke permintaan tersebut melaporkan `previous_message_not_found`. Sertakan `diagnostics` pada setiap giliran, dengan `"previous_message_id": null` pada giliran pertama.

### 3 September 2026

* Versi 1.30.0 dari CLI `ant` menambahkan `ant apply`, yang membuat dan memperbarui agen, environment, skill, memory store, dan deployment dari file di repositori Anda. Deskripsikan setiap sumber daya dalam sebuah file, jalankan `ant apply`, dan setujui rencana yang dicetaknya. Commit lockfile `claude-lock.json` yang ditulisnya agar eksekusi berikutnya, di mesin Anda atau di CI, memperbarui sumber daya yang sama alih-alih membuat yang baru. Lihat [Mengelola sumber daya sebagai kode dengan ant apply](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/apply).
* Perubahan [effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort#change-effort-mid-conversation-beta), dalam beta, juga tersedia di [Google Cloud](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed) untuk Claude Fable 5.1, Claude Mythos 5.1, dan Claude Opus 5, dengan header beta `mid-conversation-output-config-2026-07-01` yang sama.

### 1 September 2026

* Kami telah meluncurkan **Claude Fable 5.1** (`claude-fable-5-1`), penerus Claude Fable 5 untuk coding agentik yang berjalan lama, pekerjaan berbasis pengetahuan, dan riset. Untuk peserta Project Glasswing, kami juga telah meluncurkan **Claude Mythos 5.1** (`claude-mythos-5-1`). Kedua model mendukung [“context window” (jendela konteks) 1M token](https://platform.claude.com/docs/id/build-with-claude/context-windows) secara default, maksimum 128k token output, dan [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking) yang selalu aktif. Harganya $10 / $50 USD per MTok, sama seperti Claude Fable 5, dengan biaya pembacaan cache dipangkas menjadi $0,25 USD per MTok. Claude Fable 5.1 tersedia di Claude API, [Claude di Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock), dan [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws). Model ini juga tersedia di [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed) dan [Claude di Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry). Lihat [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview) untuk spesifikasi.
* Pembacaan cache pada caching prompt di Claude Fable 5.1 dan Claude Mythos 5.1 berbiaya $0,25 USD per juta token: 0,025x harga input dasar, dibandingkan dengan 0,1x pada model lain. Penulisan cache tidak berubah. Lihat [Harga caching prompt](https://platform.claude.com/docs/id/about-claude/pricing#prompt-caching).
* Pada Claude Fable 5.1 dan Claude Mythos 5.1, tipe `tool_choice` `any` dan `tool` tidak didukung dan mengembalikan error 400. `auto` dan `none` tidak berubah. Untuk menjamin input alat yang sesuai skema, gunakan [penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use) atau [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs).
* Blok pemikiran dari Claude Fable 5.1 dan Claude Mythos 5.1 [dipertahankan antargiliran](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking) hanya untuk model yang menghasilkannya atau model yang lebih baru. API tidak menyertakan blok yang dikirim kembali ke model yang lebih lama. Pada Claude Fable 5.1, API juga [memeriksa bahwa tidak ada yang berubah sebelum sebuah blok](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#prefix-check). Jika `system`, `tools`, atau pesan sebelumnya berubah, mengirim kembali blok tersebut akan mengembalikan error 400 untuk akun yang baru pada atau setelah 31 Agustus 2026. Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, hal ini [ditentukan berdasarkan penggunaan pertama model Claude apa pun di sana](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#outcomes). Header beta `thinking-binding-controls-2026-08-01` melaporkan blok yang tidak disertakan melalui field respons `input_transformations`. Header ini juga memungkinkan Anda [mengatur `prefix_mismatch_behavior`](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#preserved-thinking-controls) untuk menolak atau tidak menyertakan blok yang gagal dalam pemeriksaan tersebut.
* Perubahan effort per pesan tersedia dalam beta pada Claude Fable 5.1, Claude Mythos 5.1, dan Claude Opus 5 di Claude API. Tambahkan pesan `role: "system"` dengan `output_config.effort` di dalam `messages` untuk mengubah effort pada giliran berikutnya sambil mempertahankan cache dari caching prompt. Sertakan header beta `mid-conversation-output-config-2026-07-01` dalam permintaan Anda. Lihat [Effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort#change-effort-mid-conversation-beta).
* [Pesan sistem berlingkup giliran](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#turn-scoped-system-messages) tersedia dalam beta (header `mid-conversation-system-clear-at-2026-08-21`). Atur `clear_at: "next_user_message"` pada pesan `role: "system"` di tengah percakapan, dan pesan tersebut dirender hanya untuk giliran saat ini, lalu tetap berada dalam riwayat tanpa biaya token. Pengingat per giliran tidak menumpuk dan tidak membatalkan cache dari caching prompt atau blok pemikiran berikutnya.
* `thinking.display` menerima nilai ketiga, `"updates"`, dalam beta (header `thinking-display-updates-2026-08-18`). Penalaran dikembalikan dengan field `thinking` kosong, seperti pada `"omitted"`, dan pembaruan progres singkat yang ditulis Claude Fable 5.1, Claude Mythos 5.1, dan Claude Fable 5 di antara panggilan alat dikembalikan sebagai teks, paling banyak satu blok `thinking` sebelum panggilan alat. Lihat [Pembaruan progres](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates).
* Teks yang dihasilkan oleh Claude Fable 5.1 dan Claude Mythos 5.1 membawa watermark teks Anthropic, dan file gambar, video, dan audio yang didukung yang dihasilkan Claude melalui [alat eksekusi kode](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool) membawa C2PA Content Credentials saat Anda mengambilnya melalui [Files API](https://platform.claude.com/docs/id/build-with-claude/files) di Claude API. Penandaan ini tidak memerlukan perubahan apa pun pada permintaan atau penanganan respons Anda.
* Seperti Claude Fable 5, kedua model memerlukan retensi data 30 hari dan tidak tersedia di bawah zero data retention kecuali diizinkan secara tegas oleh Anthropic. Lihat [Persyaratan retensi data khusus model](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
* Panduan untuk [endpoint Claude Enterprise dari Admin API](https://platform.claude.com/docs/id/api/beta/organization) ([manajemen pengguna](https://platform.claude.com/docs/id/manage-claude/user-management) dan [batas pengeluaran](https://platform.claude.com/docs/id/manage-claude/spend-limits-api)), [Claude Enterprise Analytics API](https://platform.claude.com/docs/id/manage-claude/analytics-api), dan [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) kini menampilkan header `anthropic-version`; kirimkan header tersebut pada setiap permintaan ke endpoint ini, seperti di bagian lain Claude API. Lihat [Versi API](https://platform.claude.com/docs/id/api/versioning).

### 27 Agustus 2026

* Di Python SDK 1.2.0, TypeScript SDK 0.122.0, Go SDK 1.68.0, Java SDK 2.59.0, Ruby SDK 1.67.0, dan C# SDK 12.44.0, `client.beta.files` dan `client.beta.skills` tidak lagi mengirim header beta `files-api-2025-04-14` dan `skills-2025-10-02` dan mengembalikan bentuk yang sama seperti `client.files` dan `client.skills`. Dengan perubahan ini, `client.beta.skills.delete()` menghapus Skill beserta semua versinya, dan tipe Messages beta `BetaSkill` (referensi Skill container) diganti namanya menjadi `BetaContainerSkill`. Permintaan yang masih mengirim header beta tetap menerima bentuk beta. Lihat [Migrasi dari `files-api-2025-04-14`](https://platform.claude.com/docs/id/build-with-claude/files#migrate-from-files-api-2025-04-14) dan [Migrasi dari `skills-2025-10-02`](https://platform.claude.com/docs/id/build-with-claude/skills-guide#migrate-from-skills-2025-10-02).
* Anda kini dapat membuat **kunci personal** dan **kunci akun layanan** di Claude Console. Kunci tersebut bertindak sebagai Anda atau sebagai [akun layanan](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#service-accounts), dengan izin akun tersebut. Kunci tersebut berhenti berfungsi saat Anda keluar dari organisasi atau saat akun layanan diarsipkan. Kunci ini memudahkan admin organisasi melacak penggunaan untuk setiap akun dan memastikan penggunaan kunci sah. Anda dapat membatasi salah satu kunci ini ke satu workspace atau ke organisasi. Kunci yang dibatasi ke organisasi [berfungsi pada endpoint admin dan di workspace mana pun](https://platform.claude.com/docs/id/manage-claude/api-keys#select-a-workspace) tempat akunnya menjadi anggota dan dapat menggunakan API. Kunci API workspace tetap didukung sebagai opsi lama. Lihat [Jenis kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) di halaman kunci API pengembang.

### 26 Agustus 2026

* Endpoint sesi [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) telah keluar dari beta untuk sesi Cowork dan Claude Code. Lihat [Mengambil transkrip sesi](https://platform.claude.com/docs/id/manage-claude/compliance-sessions).
* Endpoint sesi lokal [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) kini juga mengembalikan transkrip sesi Claude Science (nilai `product_surface` `claude_science`) dan sesi Claude for Microsoft 365 di Excel, PowerPoint, Word, dan Outlook (nilai `product_surface` yang diawali dengan `office_agents`), dalam beta untuk organisasi Claude Enterprise, dengan Compliance Access Key Anda yang sudah ada dan scope `read:compliance_user_data`. Lihat [Sesi di mesin pengguna](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions).
* [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api) kini tersedia di CLI `ant` dan SDK Python, TypeScript, C#, Go, Java, PHP, dan Ruby di bawah `client.beta.organization`. Cakupannya meliputi info organisasi, anggota, undangan, workspace dan anggota workspace, kunci API, batas laju, akun layanan, penerbit dan aturan workload identity federation, serta kunci enkripsi yang dikelola pelanggan. Laporan penggunaan dan biaya serta endpoint manajemen pengguna dan analitik Claude Enterprise tetap hanya tersedia melalui curl. CLI dan SDK membaca kunci Admin API dari `ANTHROPIC_API_KEY` atau token OAuth `org:admin` dari `ANTHROPIC_AUTH_TOKEN`.

### 20 Agustus 2026

* Kami telah merilis **v1.0 dari [Python SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/python)**. Lapisan HTTP SDK berpindah dari `httpx` ke [httpx2](https://httpx2.pydantic.dev), sebuah fork yang terpelihara dan kompatibel secara API: buat objek `http_client`, `Timeout`, dan transport kustom dari `httpx2` (helper `DefaultHttpxClient` tidak berubah), dan panggil `httpx2.alias_httpx()` saat startup jika Anda mengandalkan library tracing atau mocking yang mem-patch `httpx`. v1.0 memerlukan Python 3.10 atau lebih baru dan menghapus permukaan yang sudah lama deprecated, termasuk Text Completions API lama, parameter `temperature`, `top_p`, dan `top_k` pada metode Messages, serta `compaction_control` sisi klien pada tool runner. Pada klien async, hasil `.with_raw_response` kini memerlukan `await response.parse()`, dan `AnthropicBedrock` kini memunculkan error ketika tidak ada region AWS yang dikonfigurasi alih-alih menggunakan `us-east-1` secara default. Lihat [panduan migrasi v1](https://github.com/anthropics/anthropic-sdk-python/blob/main/MIGRATION.md) untuk setiap perubahan beserta cuplikan sebelum dan sesudah.
* Toolset [penggunaan komputer](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool) dan [penggunaan browser](https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-tool) (`computer_toolset_20260801` dan `browser_toolset_20260801`) kini tersedia di [Google Cloud](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed) untuk Claude Fable 5, Claude Mythos 5, Claude Opus 5, Claude Sonnet 5, dan Claude Opus 4.8. Permintaan menggunakan entri `tools` yang sama seperti di Claude API.

### 19 Agustus 2026

* [Alat penggunaan komputer](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool) telah keluar dari beta di Claude API sebagai toolset `computer_toolset_20260801`: tanpa header beta, aksi batch (beberapa aksi dalam satu giliran), `zoom` diaktifkan secara default, dan konfigurasi per anggota melalui `configs`. Versi beta sebelumnya tetap tersedia. Meningkatkan integrasi yang sudah ada akan mengubah bentuk permintaan dan penanganan alat; lihat [Migrasi dari `computer_20251124`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool#migrate-from-computer-20251124).
* Kami telah meluncurkan [alat penggunaan browser](https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-tool) (`browser_toolset_20260801`), toolset klien untuk mengendalikan browser yang di-host oleh aplikasi Anda. Alat ini bekerja di dalam viewport browser alih-alih seluruh desktop, membaca halaman itu sendiri (accessibility tree, elemen, formulir, dan tab-nya) serta menambahkan referensi elemen, input formulir, manajemen tab, pelaporan unduhan, dan unggahan file opsional di atas kontrol screenshot-dan-klik.
* Kedua toolset tersedia untuk Claude Fable 5, Claude Mythos 5, Claude Opus 5, Claude Sonnet 5, dan Claude Opus 4.8 di Claude API.
* [Files API](https://platform.claude.com/docs/id/build-with-claude/files) telah keluar dari beta di Claude API. Permintaan ke endpoint `/v1/files`, dan permintaan Messages API yang mereferensikan file yang diunggah, tidak lagi memerlukan header beta `files-api-2025-04-14`. Permintaan yang dikirim tanpa header menggunakan format respons saat ini: [kedaluwarsa file](https://platform.claude.com/docs/id/build-with-claude/files#file-expiration) (atur `expires_in_seconds` saat Anda mengunggah file; objek file melaporkan `expires_at`), serta [paginasi](https://platform.claude.com/docs/id/api/overview#pagination) `page` dan `next_page` ditambah filter `ids[]` saat Anda mengambil [daftar file](https://platform.claude.com/docs/id/build-with-claude/files#list-files). Permintaan `/v1/files` yang masih mengirim header beta tetap berfungsi dan mengembalikan format respons sebelumnya. Untuk memindahkan integrasi yang sudah ada agar tidak lagi menggunakan header tersebut, lihat [Migrasi dari `files-api-2025-04-14`](https://platform.claude.com/docs/id/build-with-claude/files#migrate-from-files-api-2025-04-14).
* [Agent Skills](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview) dan Skills API (`/v1/skills`) telah keluar dari beta di Claude API. Permintaan tidak lagi memerlukan header beta `skills-2025-10-02`, termasuk permintaan Messages API yang memuat Skills melalui parameter `container`. Permintaan yang masih mengirim header tersebut tetap berfungsi tanpa perubahan. Lihat [Menggunakan Agent Skills dengan API](https://platform.claude.com/docs/id/build-with-claude/skills-guide). Untuk memindahkan integrasi yang sudah ada agar tidak lagi menggunakan header tersebut, lihat [Migrasi dari `skills-2025-10-02`](https://platform.claude.com/docs/id/build-with-claude/skills-guide#migrate-from-skills-2025-10-02).
* [Endpoint manajemen pengguna Admin API](https://platform.claude.com/docs/id/api/beta/organization) untuk organisasi **Claude Enterprise** (claude.ai) (anggota, undangan, grup, dan peran kustom) telah keluar dari beta. Header `anthropic-beta: ce-user-management-2026-07-13` tidak lagi diperlukan pada permintaan grup dan peran kustom; permintaan yang masih mengirimkannya diterima tanpa perubahan. Lihat [Manajemen pengguna](https://platform.claude.com/docs/id/manage-claude/user-management).
* Anda kini dapat membatasi situs mana yang dapat dijangkau oleh alat `web_search` dan `web_fetch` milik agen Claude Managed Agents. Atur `allowed_domains` atau `blocked_domains` pada entri alat tersebut di array `configs` milik `agent_toolset_20260401`; `web_fetch` juga menerima `max_content_tokens` dan `web_search` menerima `user_location`. Setiap entri `configs` diidentifikasi oleh `name`-nya dan diberi tipe oleh `type` opsional, dan permintaan yang hanya memberikan `name`, `enabled`, dan `permission_policy` tetap berfungsi; di SDK bertipe, entri `configs` menjadi [tipe per alat](https://platform.claude.com/docs/id/managed-agents/tools#config-entry-types-in-the-sdks). Lihat [Membatasi domain pencarian web dan web fetch](https://platform.claude.com/docs/id/managed-agents/tools-web-restrictions).
* Sesi Claude Managed Agents yang berjalan di [sandbox self-hosted](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes) kini dapat melampirkan [memory store](https://platform.claude.com/docs/id/managed-agents/memory). Worker SDK Python, TypeScript, dan Go mengunduh setiap store yang dilampirkan ke dalam sandbox pada `mount_path`-nya dan menyinkronkan perubahan agen kembali ke store. Lihat [Memory store di sandbox self-hosted](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-memory).
* Penampil sesi di Claude Console telah didesain ulang dengan minimap timeline, transkrip yang dikelompokkan berdasarkan permintaan model, dan panel Inspector untuk detail dan biaya sesi, event mentah, statistik per alat, sumber daya yang di-mount, dan aktivitas per thread. Lihat [Memeriksa sesi di Console](https://platform.claude.com/docs/id/managed-agents/session-observability#inspect-a-session-in-the-console).

### 18 Agustus 2026

* Workbench kini menjadi [**playground**](https://platform.claude.com/playground) di Claude Console. Playground mendukung setiap parameter Messages API dan menyertakan template yang mendemonstrasikan fitur API seperti eksekusi kode dan pencarian web. Playground menampilkan permintaan SDK lengkap dan respons API untuk setiap eksekusi, untuk membantu Anda memahami API dan membangun dengannya. Untuk informasi lebih lanjut, lihat [Pusat Bantuan Claude](https://support.claude.com/en/articles/8606378-how-do-i-use-playground) atau coba di [platform.claude.com/playground](https://platform.claude.com/playground).

### 11 Agustus 2026

* [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) kini mengembalikan transkrip sesi Cowork dan Claude Code yang berjalan di mesin pengguna Anda, dalam beta untuk organisasi Claude Enterprise. `GET /v1/compliance/apps/sessions/local` mencantumkan sesi di seluruh organisasi Anda, `GET /v1/compliance/apps/sessions/local/{session_id}` mengambil metadata satu sesi, dan `GET /v1/compliance/apps/sessions/local/{session_id}/messages` mengembalikan transkripnya, semuanya dengan Compliance Access Key Anda yang sudah ada dan scope `read:compliance_user_data`. Lihat [Sesi di mesin pengguna](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-local-sessions).
* Kami telah menambahkan header respons `anthropic-workspace-id` ke Claude API. Header ini membawa ID berawalan `wrkspc_` dari workspace yang menjadi hasil resolusi kunci API atau token akses pada permintaan, termasuk workspace default organisasi Anda. Lihat [Mengidentifikasi workspace di balik respons API](https://platform.claude.com/docs/id/manage-claude/workspaces#identify-the-workspace-behind-an-api-response).

### 10 Agustus 2026

* Harga perkenalan untuk **Claude Sonnet 5** ($2 / $10 USD per MTok) kini menjadi harga standar: kenaikan yang sebelumnya dijadwalkan menjadi $3 / $15 USD per MTok pada 1 September 2026 tidak akan terjadi. Lihat [Harga](https://platform.claude.com/docs/id/about-claude/pricing).

### 7 Agustus 2026

* Anda kini dapat menetapkan anggaran pada sesi Claude Managed Agents: batas keras untuk pengeluaran sesi, dihitung berdasarkan tarif daftar publik. Sesi yang mencapai anggarannya akan dijeda dengan alasan berhenti `budget_reached` alih-alih memulai permintaan model baru; mengubah atau menghapus anggaran akan melanjutkannya. Deployment menerima anggaran yang sama dan menerapkannya ke setiap sesi yang dimulainya. Lihat [Anggaran sesi](https://platform.claude.com/docs/id/managed-agents/budgets).
* Anda kini dapat memberikan advisor pada sesi Claude Managed Agents: model yang setidaknya sama mampunya dengan model milik agen itu sendiri, yang dapat dikonsultasikan oleh thread utama sesi di tengah giliran untuk mendapatkan panduan strategis. Konfigurasikan sebagai entri `{"type": "advisor"}` dalam roster multiagen agen, dengan menyebutkan `model` yang akan dikonsultasikan. Lihat [Memberikan advisor pada sesi](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#give-the-session-an-advisor).
* Anda kini dapat mengontrol di mana inferensi model berjalan untuk agen Claude Managed Agents. Atur `inference_geo` di dalam objek `model` saat Anda membuat agen (lihat [Sematkan geo inferensi](https://platform.claude.com/docs/id/managed-agents/agent-setup#pin-the-inference-geo)), atau [menimpanya untuk satu sesi](https://platform.claude.com/docs/id/managed-agents/sessions#pin-the-inference-geo-for-a-session). Lihat [Residensi data](https://platform.claude.com/docs/id/manage-claude/data-residency) untuk geo yang tersedia dan harganya.
* Sesi Claude Managed Agents kini dapat [memuat skill dari repositori GitHub](https://platform.claude.com/docs/id/managed-agents/skills#load-skills-from-a-github-repository). Ketika sesi [me-mount repositori](https://platform.claude.com/docs/id/managed-agents/github), skill apa pun di direktori root `.claude/skills`-nya ditemukan secara otomatis saat sesi dimulai dan tersedia bagi agen untuk sesi tersebut.

### 5 Agustus 2026

* **Inference hooks** kini tersedia dalam beta untuk organisasi Claude Enterprise. Arahkan Claude ke server keamanan AI organisasi Anda, dan setiap prompt yang diatur di claude.ai, Cowork, dan Claude Code akan ditahan untuk menunggu putusan izinkan atau tolak dari server sebelum inferensi dilanjutkan. Permintaan ditandatangani, penanganan kegagalan dapat dikonfigurasi, dan setiap penolakan dicatat dalam [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) kepatuhan. Lihat [Inference hooks](https://platform.claude.com/docs/id/manage-claude/inference-hooks).
* Kami telah menghentikan model Claude Opus 4.1 (`claude-opus-4-1-20250805`). Semua permintaan ke model ini di Claude API kini akan mengembalikan error. Kami merekomendasikan untuk meningkatkan ke [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview). Peneliti dapat meminta akses berkelanjutan melalui [External Researcher Access Program](https://support.claude.com/en/articles/9125743-what-is-the-external-researcher-access-program).

### 3 Agustus 2026

* [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) kini mengembalikan transkrip sesi Cowork yang dimulai di claude.ai web atau seluler, dalam beta untuk organisasi Claude Enterprise. `GET /v1/compliance/apps/sessions/remote` mencantumkan sesi dan `GET /v1/compliance/apps/sessions/remote/{session_id}/messages` mengembalikan transkrip satu sesi, menggunakan Compliance Access Key Anda yang sudah ada dengan scope `read:compliance_user_data`. Lihat [Sesi di cloud](https://platform.claude.com/docs/id/manage-claude/compliance-sessions#retrieve-remote-sessions).

### 1 Agustus 2026

* [Dreams](https://platform.claude.com/docs/id/managed-agents/dreams) (pratinjau riset) kini mendukung Claude Opus 5. Lihat [Model yang didukung](https://platform.claude.com/docs/id/managed-agents/dreams#feature-availability).

### 24 Juli 2026

* Kami telah meluncurkan **Claude Opus 5** (`claude-opus-5`), peningkatan besar dibandingkan Claude Opus 4.8. Claude Opus 5 mendukung [jendela konteks 1M token](https://platform.claude.com/docs/id/build-with-claude/context-windows) (sebagai nilai default sekaligus maksimum), maksimum 128k token output, dan [“thinking” (pemikiran)](https://platform.claude.com/docs/id/build-with-claude/thinking) yang aktif secara default. Harganya $5 / $25 USD per MTok, sama dengan Claude Opus 4.8. Model ini tersedia di Claude API, [Claude di Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock), [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), dan [Claude di Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry). Lihat [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview) dan [ikhtisar model](https://platform.claude.com/docs/id/models/overview) untuk spesifikasi lengkap.
* Pada Claude Opus 5, menonaktifkan pemikiran hanya diizinkan pada effort `high` atau lebih rendah: `thinking: {"type": "disabled"}` dengan effort `xhigh` atau `max` mengembalikan error 400, sebuah “breaking change” (perubahan yang merusak kompatibilitas) dari Claude Opus 4.8. Lihat [Effort dengan pemikiran](https://platform.claude.com/docs/id/build-with-claude/effort#effort-with-thinking).
* [“Effort” (upaya)](https://platform.claude.com/docs/id/build-with-claude/effort) adalah kontrol utama untuk mengarahkan Claude Opus 5: model ini mendukung seluruh tingkatan (`low`, `medium`, `high`, `xhigh`, `max`), dengan `max` untuk pekerjaan yang sangat menuntut kapabilitas.
* Perubahan alat di tengah percakapan kini tersedia dalam beta di Claude Fable 5, Claude Mythos 5, Claude Opus 4.8, dan Claude Opus 5: tambahkan atau hapus alat di antara giliran percakapan sambil mempertahankan cache dari “prompt caching” (caching prompt). Sertakan “beta header” (header beta) `mid-conversation-tool-changes-2026-07-01` dalam permintaan Anda.
* Parameter `fallbacks` kini mendukung mode `"default"`, yang menerapkan model “fallback” (cadangan) yang direkomendasikan Anthropic berdasarkan kategori penolakan. Fallback sisi server masih dalam beta, dan mode `"default"` memerlukan header beta `server-side-fallback-2026-07-01`. Lihat [Penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback).
* Kami telah menghapus [mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) untuk Claude Opus 4.7. Permintaan ke `claude-opus-4-7` dengan `speed: "fast"` kini mengembalikan error; tidak seperti Claude Opus 4.6, permintaan tersebut tidak beralih ke kecepatan standar. Claude Opus 4.7 sendiri tetap tersedia pada kecepatan standar. Untuk terus menggunakan mode cepat, migrasikan ke [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview) atau Claude Opus 4.8. Baca selengkapnya di [Ketersediaan model mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode#supported-models).

### 22 Juli 2026

* Anda kini dapat menetapkan tingkat `effort` pada konfigurasi model agen Claude Managed Agents. Teruskan `effort` di dalam objek `model` saat Anda [membuat agen](https://platform.claude.com/docs/id/managed-agents/agent-setup#create-an-agent). Lihat [Tingkat effort](https://platform.claude.com/docs/id/build-with-claude/effort#effort-levels) untuk mengetahui fungsi setiap tingkat.
* Webhook untuk Claude Managed Agents kini mencakup siklus hidup environment dan memory store: empat tipe event `environment.*` dan tiga tipe event `memory_store.*`. Anda dapat bereaksi terhadap perubahan siklus hidup environment dan memory store tanpa polling. Lihat tab Event lingkungan dan Event memory store di [Jenis event yang didukung](https://platform.claude.com/docs/id/managed-agents/webhooks#supported-event-types).
* Saat membuat sesi Claude Managed Agents, Anda kini dapat [mengisinya dengan event awal](https://platform.claude.com/docs/id/managed-agents/sessions#seed-the-session-with-initial-events). Teruskan `initial_events` pada `POST /v1/sessions` dengan hingga 50 event `user.message` dan `user.define_outcome`. Daftar yang tidak kosong akan memulai loop agen dalam panggilan yang sama, sehingga Anda tidak memerlukan permintaan send-events terpisah untuk memulai pekerjaan.
* Field `version` kini bersifat opsional saat [memperbarui agen Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/agent-setup#update-an-agent). Berikan field ini untuk konkurensi optimistis (ketidakcocokan mengembalikan error 409), atau hilangkan untuk menerapkan pembaruan tanpa syarat. Lihat [Semantik pembaruan](https://platform.claude.com/docs/id/managed-agents/agent-setup#update-semantics).
* Stream event thread sesi Claude Managed Agents kini mendukung [event delta](https://platform.claude.com/docs/id/managed-agents/event-deltas). `GET /v1/sessions/{session_id}/threads/{thread_id}/stream` menerima parameter kueri `event_deltas[]` yang sama dengan stream tingkat sesi, sehingga Anda dapat melihat pratinjau teks subagen saat model menghasilkannya. Sebuah koneksi hanya menampilkan pratinjau thread yang sedang dibacanya. Lihat [Pratinjau event thread sesi](https://platform.claude.com/docs/id/managed-agents/event-deltas#preview-session-thread-events).

### 17 Juli 2026

* **Workbench** lama ([platform.claude.com/workbench](https://platform.claude.com/workbench)) di Claude Console akan dihentikan, dan aksesnya berakhir pada 17 Agustus 2026. Prompt, variabel, dan eval yang tersimpan tidak didukung di [Workbench](https://platform.claude.com/playground) versi terbaru di Console. Anda dapat mengekspor data yang ingin disimpan melalui banner dan di bagian **Pengaturan organisasi**. Untuk informasi lebih lanjut, lihat [Bagaimana cara menggunakan Workbench?](https://support.claude.com/en/articles/8606378-how-do-i-use-the-workbench) di Pusat Bantuan Claude.
* API alat prompt eksperimental untuk membuat, menyempurnakan, dan mengubah prompt menjadi template (`/v1/experimental/generate_prompt`, `/v1/experimental/improve_prompt`, dan `/v1/experimental/templatize_prompt`) akan dihentikan bersama Workbench pada 17 Agustus 2026. Setelah dihapus, permintaan ke endpoint ini akan mengembalikan error.

### 15 Juli 2026

* [Pesan sistem di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages) tersedia di Claude Fable 5, Claude Mythos 5, dan Claude Opus 4.8, melalui Claude API, [Claude di Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock), dan [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed). Header beta tidak diperlukan. Informasi ini mengoreksi catatan ketersediaan sebelumnya.

### 14 Juli 2026

* Anda kini dapat mengelola anggota organisasi **Claude Enterprise** (claude.ai) Anda dengan Admin API (lihat [referensi Admin API](https://platform.claude.com/docs/id/api/beta/organization)), dalam beta untuk semua organisasi Claude Enterprise: mencantumkan anggota dan mencarinya berdasarkan alamat email, mengubah peran anggota, menghapus anggota, mengirim dan menarik undangan, mengelola grup beserta keanggotaannya, dan membaca peran kustom. Permintaan untuk grup dan peran kustom memerlukan header beta `anthropic-beta: ce-user-management-2026-07-13`, sedangkan permintaan untuk anggota dan undangan tidak memerlukan header beta. “Admin API key” (kunci Admin API) dengan scope `read:org_audit` juga dapat memanggil semua endpoint `GET` manajemen pengguna. Lihat [Manajemen pengguna](https://platform.claude.com/docs/id/manage-claude/user-management).

### 10 Juli 2026

* [Dreams](https://platform.claude.com/docs/id/managed-agents/dreams) (pratinjau riset) kini mendukung Claude Fable 5 dan Claude Sonnet 5. Lihat [Model yang didukung](https://platform.claude.com/docs/id/managed-agents/dreams#feature-availability).
* Kami telah memperluas dokumentasi [Access Transparency](https://platform.claude.com/docs/id/manage-claude/access-transparency) tentang event `cmek_preserve` dengan contoh filter, contoh payload event, dan dua kode alasan preservasi (`policy_violation_investigation`, `csae_report`). Dokumentasi kini juga menjelaskan bahwa event preservasi tetap dicatat, baik preservasi dimulai oleh peninjau manusia maupun oleh pipeline keamanan otomatis. Lihat [Preservasi konten CMEK](https://platform.claude.com/docs/id/manage-claude/access-transparency#cmek-content-preservation).

### 8 Juli 2026

* Anda kini dapat menetapkan masa kedaluwarsa saat membuat “API key” (kunci API) atau kunci Admin API. Anda membuatnya di halaman [Kunci API](https://platform.claude.com/settings/keys) dan [Kunci admin](https://platform.claude.com/settings/admin-keys) pada Claude Console. Pilih preset, durasi kustom, atau **Tidak pernah**. Untuk kunci dengan masa berlaku minimal 7 hari, Anthropic akan mengirim email kepada pembuatnya sebelum kunci kedaluwarsa. Kunci yang sudah ada tidak terpengaruh. Admin API melaporkan masa kedaluwarsa setiap kunci di field `expires_at` pada [Mencantumkan Kunci API](https://platform.claude.com/docs/id/api/beta/organization/api_keys/list). Lihat [Kedaluwarsa kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#key-expiration) di panduan kunci API pengembang.

### 2 Juli 2026

* Kami telah menambahkan header beta `agent-memory-2026-07-22`, yang mengubah perilaku [pencantuman memori](https://platform.claude.com/docs/id/managed-agents/memory#list-memories) (`GET /v1/memory_stores/{memory_store_id}/memories`): hasil dikembalikan dalam urutan stabil yang ditentukan server dan parameter `order_by` serta `order` diabaikan; `depth` hanya menerima `0`, `1`, atau tidak disertakan (nilai lain mengembalikan error `400`); dan `path_prefix` harus diakhiri dengan `/` dan dicocokkan per segmen path secara utuh, bukan sebagai substring. Kursor halaman yang diterbitkan tanpa header ini tidak valid jika digunakan bersama header tersebut, jadi mulailah lagi dari halaman pertama saat Anda mulai menggunakannya. Pada endpoint memory store, `agent-memory-2026-07-22` menggantikan `managed-agents-2026-04-01`; mengirim keduanya sekaligus mengembalikan error `400`. Pada 22 Juli 2026, header `managed-agents-2026-04-01` menerapkan perilaku pencantuman yang sama. Lihat [Header beta](https://platform.claude.com/docs/id/api/beta-headers#endpoint-specific-headers).
* “Software development kit” (kit pengembangan perangkat lunak), atau SDK, untuk Python (0.116.0), TypeScript (0.110.0), Go (1.56.0), Java (2.48.0), Ruby (1.55.0), PHP (0.36.0), dan C# (12.35.0), serta “command-line interface” (antarmuka baris perintah), atau CLI (1.16.0), kini mengirim `agent-memory-2026-07-22` pada semua panggilan memory store, menggantikan `managed-agents-2026-04-01`. Jika kode Anda meneruskan `betas` secara eksplisit pada panggilan memory store, ganti `managed-agents-2026-04-01` dengan `agent-memory-2026-07-22` di sana, alih-alih menambahkan nilai kedua.

### 1 Juli 2026

* Kami telah memulihkan akses ke Claude Fable 5 dan Claude Mythos 5. Lihat [pernyataan kami](https://www.anthropic.com/news/redeploying-fable-5) untuk informasi lebih lanjut.

### 30 Juni 2026

* Kami telah meluncurkan **Claude Sonnet 5** (`claude-sonnet-5`), generasi berikutnya dari keluarga model Sonnet kami, dengan harga perkenalan $2 / $10 USD per MTok (dijadikan harga standar pada 10 Agustus 2026). Claude Sonnet 5 mendukung [jendela konteks 1M token](https://platform.claude.com/docs/id/build-with-claude/context-windows), maksimum 128k token output, serta kumpulan alat dan fitur platform yang sama dengan Claude Sonnet 4.6, kecuali [Priority Tier](https://platform.claude.com/docs/id/api/service-tiers#supported-models), yang tidak tersedia di Claude Sonnet 5. Tiga perubahan perilaku berlaku saat migrasi: [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking) kini aktif secara default; “extended thinking” (pemikiran diperpanjang) manual (`thinking: {type: "enabled", budget_tokens: N}`) dihapus dan mengembalikan error 400 (fitur ini telah deprecated di Sonnet 4.6); dan mengatur parameter sampling (`temperature`, `top_p`, `top_k`) ke nilai non-default mengembalikan error 400. Claude Sonnet 5 juga menggunakan tokenizer baru yang menghasilkan sekitar 30% lebih banyak token untuk teks yang sama. Peningkatan pastinya bergantung pada konten dan bentuk beban kerja. Lihat [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview) untuk detail. Untuk perbedaan perilaku dan pola prompting khusus model, lihat [Menulis prompt untuk Claude Sonnet 5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5).
* Stream event sesi Claude Managed Agents kini mendukung [event delta](https://platform.claude.com/docs/id/managed-agents/event-deltas). Aktifkan dengan parameter kueri `event_deltas[]` pada `GET /v1/sessions/{session_id}/events/stream`. Event `event_start` dan `event_delta` menampilkan pratinjau teks pesan agen saat dihasilkan, sebelum event `agent.message` lengkap tiba.
* [Pencantuman sesi](https://platform.claude.com/docs/id/managed-agents/session-operations#listing-sessions) untuk Claude Managed Agents kini mendukung paginasi mundur. `GET /v1/sessions` mengembalikan kursor `prev_page` bersama `next_page`; teruskan sebagai parameter `page` untuk kembali ke halaman sebelumnya. Lihat [Paginasi](https://platform.claude.com/docs/id/api/overview#pagination).
* Saat membuat sesi Claude Managed Agents, Anda kini dapat [menimpa konfigurasi agen untuk sesi tersebut](https://platform.claude.com/docs/id/managed-agents/sessions#override-agent-configuration-for-a-session). Teruskan `agent` dengan `type: "agent_with_overrides"` untuk mengganti model, prompt sistem, alat, server MCP, atau skill untuk satu sesi. Agen itu sendiri tidak berubah.
* Vault Claude Managed Agents kini mendukung pengaturan `injection_location` pada [kredensial variabel lingkungan](https://platform.claude.com/docs/id/managed-agents/vaults#add-a-credential) (tab Variabel lingkungan). Pengaturan ini mengontrol apakah nilai kredensial disubstitusikan, saat egress, ke header permintaan keluar agen, body permintaan, atau keduanya.
* Webhook untuk Claude Managed Agents kini mencakup siklus hidup agen, deployment, dan eksekusi deployment. Anda dapat bereaksi terhadap versi agen yang baru dipublikasikan, deployment yang dijeda, atau eksekusi terjadwal yang gagal tanpa polling. Lihat tab Event agen, Event deployment, dan Event eksekusi deployment di [Jenis event yang didukung](https://platform.claude.com/docs/id/managed-agents/webhooks#supported-event-types).

### 29 Juni 2026

* Kami telah menghapus [mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) untuk Claude Opus 4.6. Permintaan ke `claude-opus-4-6` dengan `speed: "fast"` tidak lagi berjalan pada kecepatan cepat atau harga premium: permintaan tersebut berjalan pada kecepatan standar, ditagih dengan tarif standar, dan tidak mengembalikan error. Field `usage.speed` pada respons melaporkan kecepatan yang digunakan. Untuk terus menggunakan mode cepat, migrasikan ke [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview). Baca selengkapnya di [Ketersediaan model mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode#supported-models).

### 26 Juni 2026

* Kami telah menaikkan [“rate limits” (batas laju)](https://platform.claude.com/docs/id/api/rate-limits) di seluruh Claude API. Batas laju Claude Sonnet dan Claude Haiku kini setara dengan Claude Opus di setiap tingkat penggunaan. Tingkat penggunaan juga telah disederhanakan menjadi tiga: Start, Build, dan Scale. Sebagian besar organisasi naik ke tingkat yang lebih tinggi, tidak ada organisasi yang mendapat batas lebih rendah dari sebelumnya, dan Anda tidak perlu melakukan tindakan apa pun. Anda dapat [melihat tingkat dan batas Anda saat ini](https://platform.claude.com/settings/limits) di Claude Console.

### 25 Juni 2026

* Kami telah menandai [mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) untuk Claude Opus 4.7 sebagai usang (deprecated), dengan penghapusan pada 24 Juli 2026. Setelah penghapusan, permintaan ke `claude-opus-4-7` dengan `speed: "fast"` akan mengembalikan error. Migrasikan ke mode cepat untuk Claude Opus 4.8. Baca selengkapnya di [Ketersediaan model mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode#supported-models).

### 22 Juni 2026

* **Tunnel MCP** (pratinjau riset): API manajemen telah dipindahkan dari `/v1/organizations/tunnels` di Admin API ke `/v1/tunnels` di Claude API. Antarmuka baru ini menggunakan header `anthropic-beta: mcp-tunnels-2026-06-22` dan scope `workspace:manage_tunnels` dari “Workload Identity Federation”, atau WIF. Antarmuka lama tetap tersedia selama masa migrasi. Lihat [Referensi Tunnels API](https://platform.claude.com/docs/id/api/beta/tunnels).

### 18 Juni 2026

* SDK Python, TypeScript, Go, Java, Ruby, PHP, dan C# kini mendukung `code_execution_20260120`. Versi [alat eksekusi kode](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool) ini menambahkan persistensi status “read-eval-print loop” (loop baca-evaluasi-cetak), atau REPL, dan merupakan versi minimum untuk [“programmatic tool calling” (pemanggilan alat secara programatik)](https://platform.claude.com/docs/id/agents-and-tools/tool-use/programmatic-tool-calling). Untuk menggunakannya, tetapkan `type` alat ke `code_execution_20260120`. Header beta tidak diperlukan. Versi ini tersedia di Claude Fable 5, Claude Mythos 5, Claude Opus 4.5 dan yang lebih baru, serta Claude Sonnet 4.5 dan yang lebih baru. Lihat bagian [Dukungan API](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool#availability-feature-support) pada alat eksekusi kode.

### 15 Juni 2026

* Kami telah menghentikan model Claude Sonnet 4 (`claude-sonnet-4-20250514`) dan model Claude Opus 4 (`claude-opus-4-20250514`). Semua permintaan ke model-model ini di Claude API kini akan mengembalikan error. Kami merekomendasikan untuk beralih masing-masing ke [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/overview#latest-models-comparison) dan [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview). Peneliti dapat mengajukan akses berkelanjutan melalui [External Researcher Access Program](https://support.claude.com/en/articles/9125743-what-is-the-external-researcher-access-program).

### 11 Juni 2026

* [Alat eksekusi kode](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool) kini mendukung `code_execution_20260521`. Versi ini mencantumkan batas waktu eksekusi 90 detik per sel dalam deskripsi alat, sehingga Claude dapat memperhitungkan waktu untuk sel yang berjalan lama. Header beta tidak diperlukan.
* [Alat pencarian web](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-search-tool) dan [alat web fetch](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-fetch-tool) kini mendukung `web_search_20260318` dan `web_fetch_20260318`. Versi ini menambahkan parameter `response_inclusion` untuk menghapus blok hasil yang sudah digunakan dari respons API dalam alur kerja agentik. Header beta tidak diperlukan.

### 10 Juni 2026

* Endpoint `GET /v1/environments/{id}/work`, yang mencantumkan pekerjaan tertunda untuk [sandbox yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes), kini tersedia di [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws). Lihat [Tindakan IAM untuk Claude Platform on AWS](https://platform.claude.com/docs/id/api/claude-platform-on-aws-iam-actions) untuk tindakan `GetEnvironment` yang memberikan otorisasi ke endpoint ini.

### 9 Juni 2026

* Kami telah meluncurkan **Claude Fable 5** (`claude-fable-5`), model paling mumpuni kami yang terbuka untuk semua pelanggan, bersama dengan **Claude Mythos 5** (`claude-mythos-5`) untuk peserta Project Glasswing. Kedua model mendukung [“context window” (jendela konteks) 1M token](https://platform.claude.com/docs/id/build-with-claude/context-windows) secara default, maksimum 128k token output, dan [“adaptive thinking” (pemikiran adaptif)](https://platform.claude.com/docs/id/build-with-claude/thinking) yang selalu aktif. Lihat [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview) untuk spesifikasi, harga, dan ketersediaan.
* Claude Fable 5 dan Claude Mythos 5 menggunakan tokenizer yang diperkenalkan bersama Claude Opus 4.7. Dibandingkan model sebelum Claude Opus 4.7, teks yang sama menghasilkan sekitar 30% lebih banyak token. Besar peningkatannya bergantung pada konten dan karakteristik beban kerja. Gunakan API penghitungan token dengan `model: "claude-fable-5"` untuk mengukur prompt Anda dengan tokenizer baru. Lihat [Jumlah token pada model Claude Fable dan Claude Mythos](https://platform.claude.com/docs/id/build-with-claude/token-counting#token-counts-on-claude-fable-5).
* Claude Fable 5 menjalankan “safety classifiers” (pengklasifikasi keamanan) pada permintaan dan selama respons dihasilkan. Jika pengklasifikasi menolak suatu permintaan, Messages API mengembalikan `stop_reason: "refusal"`. Anda tidak ditagih untuk permintaan yang ditolak sebelum output apa pun dihasilkan. Parameter opsional `fallbacks` dapat menjalankan ulang permintaan yang ditolak pada model lain, dengan tagihan sesuai tarif model fallback tersebut. Parameter ini tersedia dalam beta di Claude API dan Claude Platform on AWS, tetapi tidak didukung di Message Batches API. Lihat [Menangani alasan berhenti](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons).
* Field [`stop_details.category`](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories) pada respons penolakan kini dapat berisi `"reasoning_extraction"` di Claude Fable 5. Nilai ini dikembalikan ketika permintaan diblokir berdasarkan larangan dalam Ketentuan Layanan Anthropic terkait rekayasa balik atau penggandaan output model. Kategori `"cyber"` dan `"bio"` yang sudah ada tidak berubah. Header beta tidak diperlukan.
* Pada Claude Fable 5 dan Claude Mythos 5, [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking) adalah satu-satunya mode pemikiran: `thinking: {"type": "disabled"}` tidak didukung, dan anggaran pemikiran diperpanjang manual serta prefill asisten tidak didukung (keduanya mengembalikan error 400).
* Pada Claude Fable 5 dan Claude Mythos 5, `thinking.display` bernilai default `"omitted"`, sama seperti Claude Opus 4.8, Claude Opus 4.7, dan Claude Mythos Preview. Tetapkan `display: "summarized"` untuk menerima ringkasan pemikiran yang mudah dibaca. “Chain of thought” (rantai pemikiran) mentah tidak pernah dikembalikan. Dalam percakapan multi-giliran pada model yang sama, kirimkan kembali blok pemikiran tanpa perubahan. Lihat [Nilai default display berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#display-defaults-by-model).
* Claude Fable 5 memerlukan retensi data selama 30 hari dan tidak tersedia dengan “zero data retention” (retensi data nol). Lihat [Persyaratan retensi data khusus model](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
* Claude Managed Agents kini mendukung [deployment terjadwal](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments), sehingga Anda dapat menjalankan sesi berdasarkan jadwal cron tanpa perlu mengelola penjadwal sendiri.
* Vault Claude Managed Agents kini mendukung [kredensial variabel lingkungan](https://platform.claude.com/docs/id/managed-agents/vaults#add-a-credential). Dengan fitur ini, Anda dapat menyisipkan secret secara aman ke sandbox agen untuk CLI, SDK, dan layanan lain yang melakukan autentikasi melalui variabel lingkungan.
* [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) (`GET /v1/compliance/activities`) kini tersedia di [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws). Lihat [Tindakan IAM Kepatuhan untuk Claude Platform on AWS](https://platform.claude.com/docs/id/api/claude-platform-on-aws-iam-actions#compliance) untuk tindakan `ListComplianceActivities` yang mengotorisasinya.
* Event webhook `session.thread_*` kini menyertakan field `session_thread_id` yang mengidentifikasi thread multiagen pemicu event tersebut.
* Kami telah merilis [paket Swift](https://platform.claude.com/docs/id/cli-sdks-libraries/libraries/apple-foundation-models) dalam beta yang menambahkan Claude sebagai `LanguageModel` sisi server dalam framework Foundation Models milik Apple. Anda dapat memanggil Claude melalui API `LanguageModelSession` yang sama dengan model on-device Apple di iOS 27, macOS 27, visionOS 27, dan watchOS 27 (beta).

### 5 Juni 2026

* Kami mengumumkan bahwa model Claude Opus 4.1 (`claude-opus-4-1-20250805`) kini berstatus deprecated, dan model ini dijadwalkan dihentikan di Claude API pada 5 Agustus 2026. Kami merekomendasikan migrasi ke [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview). Baca selengkapnya di [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations).

### 2 Juni 2026

* [Alat advisor](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool) kini mendukung parameter `max_tokens` untuk membatasi output model advisor pada setiap panggilan, mengurangi latensi dan biaya token output untuk beban kerja yang tidak memerlukan respons advisor dengan panjang penuh. Atur `tools[].max_tokens` pada definisi alat advisor; lihat [Membatasi output advisor](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool#capping-advisor-output).
* Di Claude API, Anda tidak lagi ditagih untuk permintaan yang mengembalikan `stop_reason: "refusal"` jika Claude belum menghasilkan output apa pun. Lihat [Penolakan saat streaming](https://platform.claude.com/docs/id/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals) untuk cara mendeteksi dan menangani penolakan.

### 29 Mei 2026

* [Webhook](https://platform.claude.com/docs/id/managed-agents/webhooks), [orkestrasi multiagen](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration), dan [sandbox yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes) untuk Claude Managed Agents kini tersedia di [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws). Lihat [Tindakan IAM untuk Claude Platform on AWS](https://platform.claude.com/docs/id/api/claude-platform-on-aws-iam-actions) untuk tindakan IAM baru dan kebijakan terkelola `AnthropicSelfHostedEnvironmentAccess`.

### 28 Mei 2026

* Kami telah meluncurkan **Claude Opus 4.8** (claude-opus-4-8), model kami yang paling mumpuni. Claude Opus 4.8 mendukung [jendela konteks 1M token](https://platform.claude.com/docs/id/build-with-claude/context-windows) secara default di Claude API, Amazon Bedrock, Google Cloud, dan Microsoft Foundry. Model ini juga mendukung maksimum 128k token output, serta alat dan fitur platform yang sama dengan Claude Opus 4.7. Lihat [panduan migrasi](https://platform.claude.com/docs/id/about-claude/models/migration-guide) untuk pengaturan dasar, fitur, dan panduan migrasi.
* Kami telah meluncurkan [pesan sistem di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages). Pada Claude Opus 4.8, Anda dapat mengirim pesan `role: "system"` setelah giliran pengguna dalam array `messages`, sesuai [aturan penempatan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages#limitations). Dengan begitu, prompt yang sudah di-cache tetap dapat digunakan meskipun instruksi berubah selama sesi yang berjalan lama. Header beta tidak diperlukan.
* Field [`stop_details`](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#refusal-response) pada respons penolakan kini didokumentasikan secara publik. Field ini mengembalikan `category` (`cyber`, `bio`, atau `null`) dan `explanation` yang mudah dibaca, sehingga aplikasi Anda dapat menangani setiap jenis penolakan dengan langkah lanjutan yang sesuai. Header beta tidak diperlukan.
* Pada Claude Opus 4.8, [parameter effort](https://platform.claude.com/docs/id/build-with-claude/effort) bernilai default `high` di semua antarmuka, termasuk Claude Code dan Messages API.
* Pada Claude Opus 4.8, panjang prompt minimum yang dapat di-cache untuk [“prompt caching” (caching prompt)](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) adalah 1.024 token, lebih rendah daripada di Claude Opus 4.7.
* Dengan [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking) diaktifkan, Claude Opus 4.8 hanya melakukan penalaran ketika suatu giliran memerlukannya. Hasilnya, token pemikiran yang terbuang lebih sedikit dibandingkan Claude Opus 4.7 pada tingkat effort yang sama.
* Claude Opus 4.8 mendukung [input gambar resolusi tinggi](https://platform.claude.com/docs/id/build-with-claude/vision#high-resolution-image-support-on-claude-opus-4-7) (hingga 2.576 piksel pada sisi terpanjang), sama seperti Claude Opus 4.7.
* [Anggaran tugas](https://platform.claude.com/docs/id/build-with-claude/task-budgets) kini mendukung Claude Opus 4.8.
* [Alat advisor](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool) kini mendukung Claude Opus 4.8.
* [“Computer use” (penggunaan komputer)](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool) kini mendukung Claude Opus 4.8.
* [Mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) untuk Claude Opus 4.8 tersedia sebagai pratinjau riset, khusus di Claude API.
* Menetapkan parameter sampling `temperature`, `top_p`, atau `top_k` ke nilai non-default mengembalikan error 400 di Claude Opus 4.8, sama seperti di Claude Opus 4.7. Lihat [panduan migrasi](https://platform.claude.com/docs/id/about-claude/models/migration-guide) untuk detailnya.
* Di Claude Code, kami telah memperluas ketersediaan mode Auto ke lebih banyak pengguna untuk tugas yang berjalan lama. Lihat [dokumentasi Claude Code](https://code.claude.com/docs).
* Di Claude Code, pengguna paket Max kini menggunakan [mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) secara default di Claude Opus 4.8. Lihat [dokumentasi Claude Code](https://code.claude.com/docs).
* Di Claude Code, Workflows tersedia sebagai pratinjau riset, sehingga Anda dapat mendefinisikan dan menjalankan rencana agentik multilangkah. Lihat [dokumentasi Claude Code](https://code.claude.com/docs).
* Kami telah menghentikan (deprecate) [mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) untuk Claude Opus 4.6, dengan penghapusan sekitar 30 hari setelah peluncuran. Migrasikan ke mode cepat untuk Claude Opus 4.8 atau Claude Opus 4.7. Baca selengkapnya di [Ketersediaan model mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode#supported-models).
* Untuk pembaruan claude.ai, Cowork, Claude for Microsoft 365, dan aplikasi Claude lainnya dalam rilis ini, lihat [catatan rilis untuk Claude Apps](https://support.claude.com/en/articles/12138966-release-notes).

### 27 Mei 2026

* Respons Messages API kini menyertakan [`usage.output_tokens_details.thinking_tokens`](https://platform.claude.com/docs/id/build-with-claude/thinking/pricing#how-usage-is-counted), yang menunjukkan berapa banyak token output yang ditagih berasal dari pemikiran diperpanjang. Saat streaming, rincian ini hanya muncul pada event `message_delta` terakhir. Header beta tidak diperlukan.

### 19 Mei 2026

* [Tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/overview) kini tersedia sebagai pratinjau riset, sehingga Anda dapat terhubung ke server MCP di jaringan privat Anda.
* Sandbox yang di-host sendiri kini tersedia untuk Claude Managed Agents sebagai alternatif dari menjalankan eksekusi alat di infrastruktur Anthropic. Lihat [Sandbox yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes).
* Dengan Claude Managed Agents, Anda kini dapat memperbarui konfigurasi server MCP dan alat milik agen pada sesi yang sedang aktif.
* Dengan Claude Managed Agents, output besar dari `agent_toolset` dan alat MCP yang melebihi 100k karakter (sekitar 25k token) kini otomatis disimpan ke file di sandbox. Model menerima pratinjau yang dipotong beserta path file tersebut, lalu dapat membaca konten lengkapnya dari sana.

### 18 Mei 2026

* [Alat pencarian web](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-search-tool) kini mengembalikan data dokumen pengajuan SEC yang lebih lengkap. Ini memudahkan agen riset keuangan, analisis laba, dan alur kerja uji tuntas untuk berlandaskan sumber primer yang disertai sitasi.

### 13 Mei 2026

* Kami telah meluncurkan [diagnostik cache](https://platform.claude.com/docs/id/build-with-claude/cache-diagnostics) dalam beta. Kirimkan `diagnostics.previous_message_id` pada permintaan Messages dan API akan melaporkan `cache_miss_reason` yang menjelaskan di mana prefiks cache prompt menyimpang dari giliran sebelumnya. Sertakan header beta `cache-diagnosis-2026-04-07` dalam permintaan Anda.

### 12 Mei 2026

* [Mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) (pratinjau riset) kini mendukung Claude Opus 4.7. Tetapkan `speed: "fast"` dengan `model: "claude-opus-4-7"` dan header beta `fast-mode-2026-02-01` untuk menghasilkan token output jauh lebih cepat dengan harga premium. Harga, batas laju, dan akses daftar tunggunya sama dengan mode cepat Claude Opus 4.6.

### 11 Mei 2026

* Kami telah meluncurkan **Claude Platform on AWS**, yang menghadirkan Claude API di infrastruktur yang dikelola Anthropic dan dapat diakses melalui AWS, dengan penagihan AWS dan autentikasi IAM. Anda dapat mengakses Messages API, Files API, Message Batches API, Claude Managed Agents, Agent Skills, eksekusi kode, dan “tool use” (penggunaan alat) secara lengkap melalui endpoint AWS native. Pelajari lebih lanjut di [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws).

### 6 Mei 2026

* [Orkestrasi multiagen](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration) dan [Outcome](https://platform.claude.com/docs/id/managed-agents/define-outcomes) kini dalam beta di bawah header beta standar `managed-agents-2026-04-01`.
* Refresh otomatis di latar belakang untuk kredensial vault Claude Managed Agents kini didukung untuk kredensial `mcp_oauth`. Lihat [Autentikasi dengan vault](https://platform.claude.com/docs/id/managed-agents/vaults).
* Webhook untuk Claude Managed Agents kini didukung. Jenis event webhook mencakup event siklus hidup sesi dan vault. Lihat [Berlangganan webhook](https://platform.claude.com/docs/id/managed-agents/webhooks).
* Claude Managed Agents kini mendukung opsi pemfilteran dan pengurutan tambahan. Sesi dapat difilter berdasarkan status, sedangkan event dapat difilter berdasarkan jenis. Event kini juga dapat difilter berdasarkan waktu pembuatan.
* [Dreams](https://platform.claude.com/docs/id/managed-agents/dreams) untuk Claude Managed Agents kini tersedia sebagai pratinjau riset. Dream membaca memory store yang sudah ada beserta transkrip sesi sebelumnya, lalu menghasilkan memory store baru yang telah ditata ulang: duplikat digabungkan, entri usang diganti, dan wawasan baru dimunculkan. Endpoint dream hanya dapat diakses dengan header beta `dreaming-2026-04-21`. [Minta akses](https://claude.com/form/claude-managed-agents) untuk mencobanya.

### 4 Mei 2026

* Kami telah meluncurkan [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation). Anda dapat mengautentikasi beban kerja ke Claude API menggunakan token “OpenID Connect”, atau OIDC, berumur pendek dari penyedia identitas Anda sendiri, alih-alih kunci API statis berumur panjang. Penyedia yang didukung antara lain AWS IAM, Google Cloud, GitHub Actions, Kubernetes, Microsoft Entra ID, Okta, dan SPIFFE. Konfigurasikan issuer dan aturan federasi di Claude Console, dan SDK akan menangani pertukaran serta penyegaran token secara otomatis. Lihat [Autentikasi](https://platform.claude.com/docs/id/manage-claude/authentication).

### 30 April 2026

* Kami telah menghentikan beta jendela konteks 1M token (`context-1m-2025-08-07`) untuk Claude Sonnet 4.5 dan Claude Sonnet 4. Header beta tersebut kini tidak berpengaruh pada kedua model ini, dan permintaan yang melebihi jendela konteks standar 200k token akan mengembalikan error. Untuk menggunakan jendela konteks 1M, migrasikan ke [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/overview#latest-models-comparison) atau [Claude Opus 4.6](https://platform.claude.com/docs/id/models/overview#latest-models-comparison). Pada kedua model tersebut, fitur ini sudah termasuk dalam harga standar dan tidak memerlukan header beta.

### 29 April 2026

* Kami telah merilis [skill Claude API](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/claude-api-skill), sebuah [Agent Skill](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview) open-source yang memberi Claude materi referensi terkini untuk membangun aplikasi dengan Messages API dan Claude Managed Agents dalam delapan bahasa. Skill ini sudah disertakan dalam Claude Code dan tersedia di [repositori skill Anthropic](https://github.com/anthropics/skills/tree/main/skills/claude-api).

### 24 April 2026

* Kami telah merilis [Rate Limits API](https://platform.claude.com/docs/id/manage-claude/rate-limits-api), yang memungkinkan administrator mengkueri batas laju yang dikonfigurasi untuk organisasi dan workspace mereka secara terprogram.

### 23 April 2026

* Memori untuk Claude Managed Agents kini tersedia dalam beta di bawah header standar `managed-agents-2026-04-01`. Lihat [Menggunakan memori agen](https://platform.claude.com/docs/id/managed-agents/memory) untuk panduan integrasi lengkap.

### 20 April 2026

* Kami telah menghentikan model Claude Haiku 3 (`claude-3-haiku-20240307`). Semua permintaan ke model ini kini akan mengembalikan error. Kami merekomendasikan untuk beralih ke [Claude Haiku 4.5](https://platform.claude.com/docs/id/models/overview#latest-models-comparison).

### 16 April 2026

* Kami telah [meluncurkan Claude Opus 4.7](https://www.anthropic.com/news/claude-opus-4-7), model kami yang paling mumpuni untuk penalaran kompleks dan coding agentik, dengan harga yang sama $5 / $25 USD per MTok seperti Claude Opus 4.6. Lihat [Claude Opus 4.7](https://platform.claude.com/docs/id/models/opus-4-7/overview) untuk spesifikasinya. Opus 4.7 menyertakan tokenizer yang diperbarui dan perubahan API yang merusak kompatibilitas dibandingkan Opus 4.6; lihat [Panduan migrasi](https://platform.claude.com/docs/id/about-claude/models/migration-guide) sebelum meningkatkan.
* [Claude di Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock) kini terbuka untuk semua pelanggan Amazon Bedrock. Claude Opus 4.7 dan Claude Haiku 4.5 tersedia secara swalayan dari konsol Bedrock melalui endpoint Messages API di `/anthropic/v1/messages`, di 27 region AWS dengan endpoint global dan regional.
* Kami telah meluncurkan [anggaran tugas](https://platform.claude.com/docs/id/build-with-claude/task-budgets) dalam versi beta di Claude Opus 4.7. Berikan Claude anggaran token yang bersifat anjuran untuk satu loop agentik penuh (pemikiran, pemanggilan alat, hasil alat, dan output), dan model akan melihat hitung mundur yang terus berjalan, lalu menggunakannya untuk memprioritaskan pekerjaan dan menyelesaikan tugas dengan baik seiring anggaran terpakai. Sertakan header beta `task-budgets-2026-03-13` dalam permintaan Anda.
* Claude Opus 4.7 mendukung [input gambar resolusi tinggi](https://platform.claude.com/docs/id/build-with-claude/vision#high-resolution-image-support-on-claude-opus-4-7), yang menaikkan resolusi gambar maksimum dari 1.568 menjadi 2.576 piksel pada sisi terpanjang untuk kinerja yang lebih baik pada penggunaan komputer, pemahaman tangkapan layar, dan analisis dokumen. Dukungan resolusi tinggi bersifat otomatis dan tidak memerlukan header beta; gambar mungkin menggunakan hingga sekitar 3x lebih banyak token gambar dibandingkan pada model sebelumnya.
* Kami telah menambahkan level [effort](https://platform.claude.com/docs/id/build-with-claude/effort) `xhigh` di Claude Opus 4.7. `xhigh` berada di antara `high` dan `max` dan disetel untuk tugas agentik dan pengodean yang berjalan lama (lebih dari 30 menit) dengan anggaran token hingga jutaan. Tidak diperlukan header beta.

### 14 April 2026

* Kami mengumumkan penghentian (deprecation) model Claude Sonnet 4 (`claude-sonnet-4-20250514`) dan model Claude Opus 4 (`claude-opus-4-20250514`), dengan penonaktifan di Claude API dijadwalkan pada 15 Juni 2026. Kami menyarankan untuk bermigrasi masing-masing ke [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/overview#latest-models-comparison) dan [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview). Baca selengkapnya di [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations).

### 9 April 2026

* Kami telah meluncurkan [alat advisor](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool) dalam beta. Pasangkan model eksekutor yang lebih cepat dengan model advisor berkecerdasan lebih tinggi yang memberikan panduan strategis di tengah pembuatan, sehingga beban kerja agentik jangka panjang mendekati kualitas advisor saja sementara sebagian besar pembuatan token terjadi dengan tarif model eksekutor. Sertakan header beta `advisor-tool-2026-03-01` dalam permintaan Anda.

### 8 April 2026

* Kami telah meluncurkan **Claude Managed Agents** dalam beta, sebuah harness agen yang dikelola sepenuhnya untuk menjalankan Claude sebagai agen otonom dengan sandboxing yang aman, alat bawaan, dan streaming server-sent event. Buat agen, konfigurasikan container, dan jalankan sesi melalui API. Semua endpoint memerlukan header beta `managed-agents-2026-04-01`. Pelajari lebih lanjut di [Ikhtisar Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview).
* Kami telah meluncurkan **CLI `ant`**, klien baris perintah untuk Claude API yang memungkinkan interaksi lebih cepat dengan Claude API, integrasi native dengan Claude Code, dan pembuatan versi sumber daya API dalam file YAML. Pelajari lebih lanjut di [panduan memulai cepat CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart).

### 7 April 2026

* Kami mengumumkan bahwa [Claude Mythos Preview](https://anthropic.com/glasswing) tersedia sebagai pratinjau riset terbatas untuk pekerjaan keamanan siber defensif sebagai bagian dari [Project Glasswing](https://anthropic.com/glasswing). Akses hanya melalui undangan.
* [Messages API](https://platform.claude.com/docs/id/api/messages) kini tersedia di Amazon Bedrock sebagai pratinjau riset. Endpoint baru Claude di Amazon Bedrock di `/anthropic/v1/messages` menggunakan bentuk permintaan yang sama dengan Claude API pihak pertama dan berjalan di infrastruktur yang dikelola AWS tanpa akses operator. Tersedia di `us-east-1`. Hubungi account executive Anthropic Anda untuk meminta akses. Pelajari lebih lanjut di [Claude di Amazon Bedrock (`bedrock-mantle`)](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock).

### 30 Maret 2026

* Kami telah menaikkan batas `max_tokens` menjadi [300k di Message Batches API](https://platform.claude.com/docs/id/build-with-claude/batch-processing#extended-output-beta) untuk Claude Opus 4.6 dan Sonnet 4.6. Sertakan header beta `output-300k-2026-03-24` untuk menghasilkan output satu giliran yang lebih panjang untuk konten panjang, data terstruktur, dan tugas pembuatan kode berskala besar.
* Kami akan menghentikan beta jendela konteks 1M token untuk Claude Sonnet 4.5 dan Claude Sonnet 4 pada **30 April 2026**. Setelah tanggal tersebut, header beta `context-1m-2025-08-07` tidak akan berpengaruh pada model-model ini, dan permintaan yang melebihi jendela konteks standar 200k token akan mengembalikan error. Untuk terus menggunakan jendela konteks 1M, bermigrasilah ke [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/overview#latest-models-comparison) atau [Claude Opus 4.6](https://platform.claude.com/docs/id/models/overview#latest-models-comparison), yang mendukung jendela konteks 1M token penuh dengan harga standar tanpa memerlukan header beta.

### 18 Maret 2026

* Kami telah menambahkan field kemampuan model ke [Models API](https://platform.claude.com/docs/id/api/models/list). `GET /v1/models` dan `GET /v1/models/{model_id}` kini mengembalikan `max_input_tokens`, `max_tokens`, dan objek `capabilities`. Lakukan kueri ke API untuk mengetahui apa yang didukung oleh setiap model.

### 16 Maret 2026

* Kami telah meluncurkan field `display` untuk “extended thinking” (pemikiran diperpanjang), yang memungkinkan Anda menghilangkan konten pemikiran dari respons untuk streaming yang lebih cepat. Atur `thinking.display: "omitted"` untuk menerima blok pemikiran dengan field `thinking` yang kosong dan `signature` yang tetap dipertahankan untuk kesinambungan multi-giliran. Penagihan tidak berubah. Pelajari lebih lanjut di [Nilai display](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#display-values).

### 13 Maret 2026

* [Jendela konteks 1M token](https://platform.claude.com/docs/id/build-with-claude/context-windows) telah keluar dari beta untuk Claude Opus 4.6 dan Sonnet 4.6, dengan harga standar. Permintaan di atas 200k token berfungsi secara otomatis untuk model-model ini tanpa memerlukan header beta. Jendela konteks 1M token tetap dalam beta untuk Claude Sonnet 4.5 dan Sonnet 4.
* Kami telah menghapus batas laju khusus 1M untuk semua model yang didukung. Batas akun standar Anda kini berlaku di setiap panjang konteks.
* Kami telah menaikkan batas media dari 100 menjadi 600 gambar atau halaman PDF untuk setiap permintaan saat menggunakan jendela konteks 1M token.

### 19 Februari 2026

* Kami telah meluncurkan **caching otomatis** untuk Messages API. Tambahkan satu field `cache_control` ke body permintaan Anda dan sistem secara otomatis melakukan cache pada blok terakhir yang dapat di-cache, memindahkan titik cache ke depan seiring bertambahnya percakapan. Tidak diperlukan pengelolaan breakpoint manual. Bekerja bersama kontrol cache tingkat blok yang ada untuk optimasi yang lebih terperinci. Tersedia di Claude API dan Microsoft Foundry. Pelajari lebih lanjut di [Caching otomatis](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#automatic-caching).
* Kami telah menonaktifkan model Claude Sonnet 3.7 (`claude-3-7-sonnet-20250219`) dan model Claude Haiku 3.5 (`claude-3-5-haiku-20241022`). Semua permintaan ke Claude Sonnet 3.7 kini akan mengembalikan error. Permintaan ke Claude Haiku 3.5 di Claude API kini akan mengembalikan error; model ini tetap tersedia di Amazon Bedrock dan Google Cloud. Kami menyarankan untuk melakukan upgrade masing-masing ke [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/overview#latest-models-comparison) dan [Claude Haiku 4.5](https://platform.claude.com/docs/id/models/overview#latest-models-comparison). Peneliti dapat meminta akses berkelanjutan melalui [External Researcher Access Program](https://support.claude.com/en/articles/9125743-what-is-the-external-researcher-access-program).
* Kami mengumumkan penghentian model Claude Haiku 3 (`claude-3-haiku-20240307`), dengan penonaktifan dijadwalkan pada 20 April 2026. Kami menyarankan untuk bermigrasi ke [Claude Haiku 4.5](https://platform.claude.com/docs/id/models/overview#latest-models-comparison). Baca selengkapnya di [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations).

### 17 Februari 2026

* Kami telah [meluncurkan Claude Sonnet 4.6](https://www.anthropic.com/news/claude-sonnet-4-6), model seimbang terbaru kami yang menggabungkan kecepatan dan kecerdasan untuk tugas sehari-hari. Sonnet 4.6 memberikan peningkatan kinerja pencarian agentik sambil mengonsumsi lebih sedikit token. Sonnet 4.6 mendukung [pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking) dan [jendela konteks 1M token](https://platform.claude.com/docs/id/build-with-claude/context-windows), yang masih dalam beta. Lihat [Ikhtisar model](https://platform.claude.com/docs/id/models/overview) untuk detailnya.
* [Eksekusi kode](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool) API kini **gratis saat digunakan bersama pencarian web atau web fetch**. Eksekusi kode dalam sandbox meningkatkan kemampuan model dan efisiensi token. Lihat [detail harga](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool#usage-and-pricing) untuk penggunaan mandiri.
* [Alat pencarian web](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-search-tool) dan [pemanggilan alat secara programatik](https://platform.claude.com/docs/id/agents-and-tools/tool-use/programmatic-tool-calling) tersedia tanpa memerlukan header beta. Pencarian web dan web fetch kini mendukung [pemfilteran dinamis](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-search-tool#dynamic-filtering), yang menggunakan eksekusi kode untuk memfilter hasil sebelum mencapai jendela konteks demi kinerja yang lebih baik dan biaya token yang lebih rendah.
* [Alat eksekusi kode](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool), [alat web fetch](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-fetch-tool), [alat pencarian alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-search-tool), [contoh penggunaan alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools#providing-tool-use-examples), dan [alat memori](https://platform.claude.com/docs/id/agents-and-tools/tool-use/memory-tool) tidak lagi memerlukan header beta.

### 7 Februari 2026

* Kami telah meluncurkan [mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode) dalam pratinjau riset untuk Claude Opus 4.6, yang memberikan generasi token output yang jauh lebih cepat melalui parameter `speed`. Mode cepat hingga 2,5x lebih cepat dengan harga premium. Akses saat peluncuran tersedia melalui daftar tunggu.

### 5 Februari 2026

* Kami telah [meluncurkan Claude Opus 4.6](https://www.anthropic.com/news/claude-opus-4-6), model kami yang paling cerdas untuk tugas agentik kompleks dan pekerjaan jangka panjang. Untuk Opus 4.6, kami merekomendasikan [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking) (`thinking: {type: "adaptive"}`); pemikiran manual (`type: "enabled"` dengan `budget_tokens`) sudah tidak digunakan lagi (deprecated). Opus 4.6 tidak mendukung prefill pesan asisten. Pelajari lebih lanjut di [Claude Opus 4.6](https://platform.claude.com/docs/id/models/opus-4-6/overview).
* [Parameter effort](https://platform.claude.com/docs/id/build-with-claude/effort) tidak lagi memerlukan header beta dan kini mendukung Claude Opus 4.6. Effort menggantikan `budget_tokens` untuk mengontrol kedalaman pemikiran pada model-model baru.
* Kami telah meluncurkan [API compaction](https://platform.claude.com/docs/id/build-with-claude/compaction-threshold) dalam beta, yang menyediakan peringkasan konteks di sisi server untuk percakapan yang secara efektif tanpa batas. Tersedia di Opus 4.6.
* Kami telah memperkenalkan [kontrol residensi data](https://platform.claude.com/docs/id/manage-claude/data-residency), yang memungkinkan Anda menentukan lokasi inferensi model dijalankan dengan parameter `inference_geo`. Inferensi khusus AS tersedia dengan harga 1,1x untuk model yang dirilis setelah 1 Februari 2026.
* [Jendela konteks 1M token](https://platform.claude.com/docs/id/build-with-claude/context-windows) kini tersedia dalam beta untuk Claude Opus 4.6, selain Sonnet 4.5 dan Sonnet 4. [Harga konteks panjang](https://platform.claude.com/docs/id/about-claude/pricing#long-context-pricing) berlaku untuk permintaan yang melebihi 200k token input.
* [Streaming alat fine-grained](https://platform.claude.com/docs/id/agents-and-tools/tool-use/fine-grained-tool-streaming) tidak lagi memerlukan header beta di model atau platform mana pun.

### 29 Januari 2026

* [Output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) telah keluar dari beta di Claude API untuk Claude Sonnet 4.5, Claude Opus 4.5, dan Claude Haiku 4.5. Rilis ini mencakup dukungan skema yang diperluas, latensi kompilasi grammar yang lebih baik, dan jalur integrasi yang disederhanakan tanpa memerlukan header beta. Parameter `output_format` telah dipindahkan ke `output_config.format`. Pengguna beta yang ada dapat terus menggunakan header beta selama masa transisi. Output terstruktur tetap dalam beta di Amazon Bedrock dan Microsoft Foundry.

### 12 Januari 2026

* `console.anthropic.com` kini dialihkan ke `platform.claude.com`. Claude Console telah pindah ke rumah barunya sebagai bagian dari konsolidasi merek Claude kami. Bookmark dan tautan yang sudah ada akan tetap berfungsi melalui pengalihan otomatis. Untuk detail lebih lanjut, lihat [pengumuman 16 September 2025](https://platform.claude.com/docs/id/release-notes/overview#september-16-2025).

### 5 Januari 2026

* Kami telah menonaktifkan model Claude Opus 3 (`claude-3-opus-20240229`). Semua permintaan ke model ini kini akan mengembalikan error. Kami menyarankan untuk melakukan upgrade ke [Claude Opus 4.5](https://platform.claude.com/docs/id/models/overview#latest-models-comparison), yang menawarkan kecerdasan yang jauh lebih baik dengan sepertiga biaya. Peneliti dapat meminta akses berkelanjutan ke Claude Opus 3 di API melalui [External Researcher Access Program](https://support.claude.com/en/articles/9125743-what-is-the-external-researcher-access-program).

### 19 Desember 2025

* Kami mengumumkan penghentian model Claude Haiku 3.5. Baca selengkapnya di [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations).

### 4 Desember 2025

* [Output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) kini mendukung Claude Haiku 4.5.

### 24 November 2025

* Kami telah [meluncurkan Claude Opus 4.5](https://www.anthropic.com/news/claude-opus-4-5), model kami yang paling cerdas yang menggabungkan kemampuan maksimum dengan kinerja praktis. Ideal untuk tugas khusus yang kompleks, rekayasa perangkat lunak profesional, dan agen tingkat lanjut. Menghadirkan peningkatan signifikan dalam vision, coding, dan penggunaan komputer dengan harga yang lebih terjangkau dibandingkan model Opus sebelumnya. Pelajari lebih lanjut di [Ikhtisar model](https://platform.claude.com/docs/id/models/overview).
* Kami telah meluncurkan [pemanggilan alat secara programatik](https://platform.claude.com/docs/id/agents-and-tools/tool-use/programmatic-tool-calling) dalam versi beta, yang memungkinkan Claude memanggil alat dari dalam eksekusi kode untuk mengurangi latency (latensi) dan penggunaan token dalam alur kerja multi-alat.
* Kami telah meluncurkan [alat pencarian alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-search-tool) dalam versi beta, yang memungkinkan Claude menemukan dan memuat alat secara dinamis sesuai permintaan dari katalog alat yang besar.
* Kami telah meluncurkan [parameter effort](https://platform.claude.com/docs/id/build-with-claude/effort) dalam versi beta untuk Claude Opus 4.5, yang memungkinkan Anda mengontrol penggunaan token dengan menyeimbangkan antara ketelitian respons dan efisiensi.
* Kami telah menambahkan [pemadatan sisi klien](https://platform.claude.com/docs/id/build-with-claude/context-editing#client-side-compaction-sdk) ke SDK Python dan TypeScript kami, yang secara otomatis mengelola konteks percakapan melalui peringkasan saat menggunakan `tool_runner`.

### 21 November 2025

* Blok konten hasil pencarian kini tersedia di Amazon Bedrock tanpa memerlukan header beta. Pelajari lebih lanjut di [Hasil pencarian](https://platform.claude.com/docs/id/build-with-claude/search-results).

### 19 November 2025

* Kami telah meluncurkan **platform dokumentasi baru** di [platform.claude.com/docs](https://platform.claude.com/docs). Dokumentasi kami kini berada berdampingan dengan Claude Console, memberikan pengalaman developer yang terpadu. Situs dokumentasi sebelumnya di docs.claude.com akan dialihkan ke lokasi baru.

### 18 November 2025

* Kami telah meluncurkan **Claude di Microsoft Foundry**, yang menghadirkan model Claude kepada pelanggan Azure dengan penagihan Azure dan autentikasi OAuth. Akses Messages API secara lengkap termasuk pemikiran diperpanjang, caching prompt (5 menit dan 1 jam), dukungan PDF, Files API, Agent Skills, dan penggunaan alat. Pelajari lebih lanjut di [Claude di Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry).

### 14 November 2025

* Kami telah meluncurkan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) dalam versi beta, yang memberikan jaminan kesesuaian skema untuk respons Claude. Gunakan output JSON untuk respons data terstruktur atau penggunaan alat strict untuk input alat yang tervalidasi. Tersedia untuk Claude Sonnet 4.5 dan Claude Opus 4.1. Untuk mengaktifkannya, gunakan header beta `structured-outputs-2025-11-13`.

### 28 Oktober 2025

* Kami mengumumkan penghentian model Claude Sonnet 3.7. Baca selengkapnya di [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations).
* Kami telah menonaktifkan model-model Claude Sonnet 3.5. Semua permintaan ke model-model ini kini akan mengembalikan error.
* Kami telah memperluas pengeditan konteks dengan pembersihan blok pemikiran (`clear_thinking_20251015`), yang memungkinkan pengelolaan blok pemikiran secara otomatis. Pelajari lebih lanjut di [Pengeditan konteks](https://platform.claude.com/docs/id/build-with-claude/context-editing).

### 16 Oktober 2025

* Kami telah [meluncurkan Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) (beta `skills-2025-10-02`), cara baru untuk memperluas kemampuan Claude. Skills adalah folder terorganisir berisi instruksi, skrip, dan sumber daya yang dimuat Claude secara dinamis untuk melakukan tugas khusus. Rilis awal mencakup:

  * **Skills yang dikelola Anthropic:** Skills siap pakai untuk bekerja dengan file PowerPoint (.pptx), Excel (.xlsx), Word (.docx), dan PDF.
  * **Skills kustom:** Unggah Skills Anda sendiri melalui Skills API (endpoint `/v1/skills`) untuk mengemas keahlian domain dan alur kerja organisasi.
  * Skills memerlukan [alat eksekusi kode](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool) yang diaktifkan.
  * Pelajari lebih lanjut di [Agent Skills](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview) dan referensi API [Buat Skill](https://platform.claude.com/docs/id/api/skills/create).

### 15 Oktober 2025

* Kami telah [meluncurkan Claude Haiku 4.5](https://www.anthropic.com/news/claude-haiku-4-5), model Haiku kami yang tercepat dan paling cerdas dengan kinerja mendekati frontier. Ideal untuk aplikasi real-time, pemrosesan volume tinggi, dan deployment yang sensitif terhadap biaya yang memerlukan penalaran yang kuat. Pelajari lebih lanjut di [Ikhtisar model](https://platform.claude.com/docs/id/models/overview).

### 29 September 2025

* Kami telah meluncurkan [Claude Sonnet 4.5](https://www.anthropic.com/news/claude-sonnet-4-5), model terbaik kami untuk agen kompleks dan pengodean, dengan kecerdasan tertinggi di sebagian besar tugas. Pelajari lebih lanjut di [Ikhtisar model](https://platform.claude.com/docs/id/models/overview).
* Kami telah memperkenalkan [harga endpoint global](https://platform.claude.com/docs/id/about-claude/pricing#cloud-platform-pricing) untuk Amazon Bedrock dan Vertex AI. Harga Claude API tidak terpengaruh.
* Kami telah memperkenalkan alasan berhenti (stop reason) baru `model_context_window_exceeded` yang memungkinkan Anda meminta token maksimum yang memungkinkan tanpa menghitung ukuran input. Pelajari lebih lanjut di [Alasan berhenti dan fallback](https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons).
* Kami telah meluncurkan alat memori dalam beta, yang memungkinkan Claude menyimpan dan merujuk informasi lintas percakapan. Pelajari lebih lanjut di [Alat memori](https://platform.claude.com/docs/id/agents-and-tools/tool-use/memory-tool).
* Kami telah meluncurkan pengeditan konteks dalam beta, yang menyediakan strategi untuk mengelola konteks percakapan secara otomatis. Rilis awal mendukung pembersihan hasil dan pemanggilan alat yang lebih lama saat mendekati batas token. Pelajari lebih lanjut di [Pengeditan konteks](https://platform.claude.com/docs/id/build-with-claude/context-editing).

### 17 September 2025

* Kami telah meluncurkan helper alat dalam beta untuk SDK Python dan TypeScript, yang menyederhanakan pembuatan dan eksekusi alat dengan validasi input yang type-safe serta tool runner untuk penanganan alat secara otomatis dalam percakapan. Untuk detailnya, lihat dokumentasi untuk [helper alat SDK Python](https://github.com/anthropics/anthropic-sdk-python/blob/main/tools.md) dan [helper alat SDK TypeScript](https://github.com/anthropics/anthropic-sdk-typescript/blob/main/helpers.md#tool-helpers).

### 16 September 2025

* Kami telah menyatukan penawaran developer kami di bawah merek Claude. Anda akan melihat penamaan dan URL yang diperbarui di seluruh platform dan dokumentasi kami, tetapi **antarmuka developer kami akan tetap sama**. Berikut beberapa perubahan penting:

  * Anthropic Console ([console.anthropic.com](https://console.anthropic.com)) → Claude Console ([platform.claude.com](https://platform.claude.com)). Claude Console akan tersedia di kedua URL hingga 12 Januari 2026. Setelah tanggal tersebut, [console.anthropic.com](https://console.anthropic.com) akan secara otomatis dialihkan ke [platform.claude.com](https://platform.claude.com).
  * Anthropic Docs ([docs.anthropic.com](https://docs.anthropic.com)) → Claude Docs ([docs.claude.com](https://docs.claude.com)).
  * Anthropic Help Center ([support.anthropic.com](https://support.anthropic.com)) → Claude Help Center ([support.claude.com](https://support.claude.com)).
  * Endpoint API, header, variabel lingkungan, dan SDK tetap sama. Integrasi Anda yang sudah ada akan terus berfungsi tanpa perubahan apa pun.

### 10 September 2025

* Kami telah meluncurkan alat web fetch dalam beta, yang memungkinkan Claude mengambil konten lengkap dari halaman web dan dokumen PDF yang ditentukan. Pelajari lebih lanjut di [Alat web fetch](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-fetch-tool).
* Kami telah meluncurkan [Claude Code Analytics API](https://platform.claude.com/docs/id/manage-claude/claude-code-analytics-api), yang memungkinkan organisasi mengakses secara terprogram metrik penggunaan harian teragregasi untuk Claude Code, termasuk metrik produktivitas, statistik penggunaan alat, dan data biaya.

### 8 September 2025

* Kami meluncurkan versi beta dari [SDK C#](https://github.com/anthropics/anthropic-sdk-csharp).

### 5 September 2025

* Kami telah meluncurkan [grafik batas laju](https://platform.claude.com/docs/id/api/rate-limits#monitoring-your-rate-limits-in-the-console) di halaman [Penggunaan](https://console.anthropic.com/settings/usage) Console, yang memungkinkan Anda memantau penggunaan batas laju API dan tingkat caching Anda dari waktu ke waktu.

### 3 September 2025

* Kami telah meluncurkan dukungan untuk dokumen yang dapat dikutip dalam hasil alat sisi klien. Pelajari lebih lanjut di [Menangani pemanggilan alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-tool-calls).

### 2 September 2025

* Kami telah meluncurkan v2 dari [alat eksekusi kode](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool) dalam versi beta, menggantikan alat asli yang hanya mendukung Python dengan eksekusi perintah Bash dan kemampuan manipulasi file langsung, termasuk menulis kode dalam bahasa lain.

### 27 Agustus 2025

* Kami meluncurkan versi beta dari [SDK PHP](https://github.com/anthropics/anthropic-sdk-php).

### 26 Agustus 2025

* Kami telah meningkatkan batas laju pada [jendela konteks 1M token](https://platform.claude.com/docs/id/build-with-claude/context-windows) untuk Claude Sonnet 4 di Claude API.
* Jendela konteks 1M token kini tersedia di Vertex AI. Untuk informasi lebih lanjut, lihat [Claude di Vertex AI](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed).

### 19 Agustus 2025

* ID permintaan kini disertakan langsung dalam body respons error di samping header `request-id` yang sudah ada. Pelajari lebih lanjut di [Bentuk error](https://platform.claude.com/docs/id/api/errors#error-shapes).

### 18 Agustus 2025

* Kami telah merilis [API Penggunaan dan Biaya](https://platform.claude.com/docs/id/manage-claude/usage-cost-api), yang memungkinkan administrator memantau data penggunaan dan biaya organisasi mereka secara terprogram.
* Kami telah menambahkan endpoint baru ke Admin API untuk mengambil informasi organisasi. Untuk detailnya, lihat [referensi Admin API informasi organisasi](https://platform.claude.com/docs/id/api/beta/organization/retrieve).

### 13 Agustus 2025

* Kami mengumumkan penghentian model-model Claude Sonnet 3.5 (`claude-3-5-sonnet-20240620` dan `claude-3-5-sonnet-20241022`). Model-model ini akan dinonaktifkan pada 28 Oktober 2025. Kami menyarankan untuk bermigrasi ke Claude Sonnet 4.5 (`claude-sonnet-4-5-20250929`) untuk kinerja dan kemampuan yang lebih baik. Baca selengkapnya di [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations).
* Durasi cache 1 jam untuk caching prompt tidak lagi memerlukan header beta. Pelajari lebih lanjut di [Durasi cache 1 jam](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#1-hour-cache-duration).

### 12 Agustus 2025

* Kami telah meluncurkan dukungan beta untuk [jendela konteks 1M token](https://platform.claude.com/docs/id/build-with-claude/context-windows) di Claude Sonnet 4 pada Claude API dan Amazon Bedrock.

### 11 Agustus 2025

* Beberapa pelanggan mungkin mengalami [error 429 (`rate_limit_error`)](https://platform.claude.com/docs/id/api/errors) setelah peningkatan tajam dalam penggunaan API karena batas akselerasi pada API. Sebelumnya, error 529 (`overloaded_error`) akan terjadi dalam skenario serupa.

### 8 Agustus 2025

* Blok konten hasil pencarian telah keluar dari beta di Claude API dan Vertex AI. Fitur ini memungkinkan kutipan alami untuk aplikasi RAG dengan atribusi sumber yang tepat. Header beta `search-results-2025-06-09` tidak lagi diperlukan. Pelajari lebih lanjut di [Hasil pencarian](https://platform.claude.com/docs/id/build-with-claude/search-results).

### 5 Agustus 2025

* Kami telah meluncurkan [Claude Opus 4.1](https://www.anthropic.com/news/claude-opus-4-1), pembaruan inkremental untuk Claude Opus 4 dengan kemampuan yang ditingkatkan dan peningkatan kinerja. Pada Opus 4.1, Anda dapat menentukan `temperature` atau `top_p`, tetapi tidak keduanya. Pelajari lebih lanjut di [Ikhtisar model](https://platform.claude.com/docs/id/models/overview).

### 28 Juli 2025

* Kami telah merilis `text_editor_20250728`, alat editor teks yang diperbarui yang memperbaiki beberapa masalah dari versi-versi sebelumnya dan menambahkan parameter opsional `max_characters` yang memungkinkan Anda mengontrol panjang pemotongan saat melihat file berukuran besar.

### 24 Juli 2025

* Kami telah meningkatkan [batas laju](https://platform.claude.com/docs/id/api/rate-limits) untuk Claude Opus 4 di Claude API untuk memberi Anda lebih banyak kapasitas dalam membangun dan melakukan scaling dengan Claude. Bagi pelanggan dengan [batas laju tingkat penggunaan 1–4](https://platform.claude.com/docs/id/api/rate-limits#rate-limits), perubahan ini langsung berlaku untuk akun Anda: tidak perlu tindakan apa pun.

### 21 Juli 2025

* Kami telah menonaktifkan model Claude 2.0, Claude 2.1, dan Claude Sonnet 3. Semua permintaan ke model-model ini kini akan mengembalikan error. Baca selengkapnya di [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations).

### 17 Juli 2025

* Kami telah meningkatkan [batas laju](https://platform.claude.com/docs/id/api/rate-limits) untuk Claude Sonnet 4 di Claude API untuk memberi Anda lebih banyak kapasitas dalam membangun dan melakukan scaling dengan Claude. Bagi pelanggan dengan [batas laju tingkat penggunaan 1–4](https://platform.claude.com/docs/id/api/rate-limits#rate-limits), perubahan ini langsung berlaku untuk akun Anda: tidak perlu tindakan apa pun.

### 3 Juli 2025

* Kami telah meluncurkan blok konten hasil pencarian dalam beta, yang memungkinkan kutipan alami untuk aplikasi RAG. Alat kini dapat mengembalikan hasil pencarian dengan atribusi sumber yang tepat, dan Claude akan secara otomatis mengutip sumber-sumber ini dalam responsnya, menyamai kualitas kutipan pencarian web. Hal ini menghilangkan kebutuhan akan solusi alternatif berbasis dokumen dalam aplikasi basis pengetahuan kustom. Pelajari lebih lanjut di [Hasil pencarian](https://platform.claude.com/docs/id/build-with-claude/search-results). Untuk mengaktifkan fitur ini, gunakan header beta `search-results-2025-06-09`.

### 30 Juni 2025

* Kami mengumumkan penghentian model Claude Opus 3. Baca selengkapnya di [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations).

### 23 Juni 2025

* Di Console, pengguna dengan peran Developer kini dapat mengakses halaman [Biaya](https://console.anthropic.com/settings/cost). Sebelumnya, peran Developer mengizinkan akses ke halaman [Penggunaan](https://console.anthropic.com/settings/usage), tetapi tidak ke halaman Biaya.

### 11 Juni 2025

* Kami telah meluncurkan [streaming alat fine-grained](https://platform.claude.com/docs/id/agents-and-tools/tool-use/fine-grained-tool-streaming) dalam versi beta, fitur yang memungkinkan Claude melakukan streaming parameter penggunaan alat tanpa buffering atau validasi JSON. Untuk mengaktifkan streaming alat fine-grained, gunakan [header beta](https://platform.claude.com/docs/id/api/beta-headers) `fine-grained-tool-streaming-2025-05-14`.

### 22 Mei 2025

* Kami telah meluncurkan [Claude Opus 4 dan Claude Sonnet 4](https://www.anthropic.com/news/claude-4), model terbaru kami dengan kemampuan pemikiran diperpanjang. Pelajari lebih lanjut di [Ikhtisar model](https://platform.claude.com/docs/id/models/overview).
* Perilaku default [pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking) pada model Claude 4 mengembalikan ringkasan dari proses pemikiran lengkap Claude, dengan pemikiran lengkap dienkripsi dan dikembalikan dalam field `signature` pada output blok `thinking`.
* Kami telah meluncurkan [pemikiran berselang](https://platform.claude.com/docs/id/build-with-claude/thinking/interleaved) dalam versi beta, fitur yang memungkinkan Claude berpikir di antara panggilan alat. Untuk mengaktifkan pemikiran berselang, gunakan [header beta](https://platform.claude.com/docs/id/api/beta-headers) `interleaved-thinking-2025-05-14`.
* Kami telah meluncurkan [Files API](https://platform.claude.com/docs/id/build-with-claude/files) dalam versi beta, yang memungkinkan Anda mengunggah file dan mereferensikannya di Messages API dan alat eksekusi kode.
* Kami telah meluncurkan [alat eksekusi kode](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool) dalam versi beta, alat yang memungkinkan Claude menjalankan kode Python dalam lingkungan sandbox yang aman.
* Kami telah meluncurkan [konektor MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector) dalam versi beta, fitur yang memungkinkan Anda terhubung ke server MCP jarak jauh langsung dari Messages API.
* Untuk meningkatkan kualitas jawaban dan mengurangi error alat, kami telah mengubah nilai default untuk parameter [nucleus sampling](https://en.wikipedia.org/wiki/Top-p_sampling) `top_p` di Messages API dari 0.999 menjadi 0.99 untuk semua model. Untuk membatalkan perubahan ini, atur `top_p` ke 0.999. Selain itu, saat pemikiran diperpanjang diaktifkan, Anda kini dapat mengatur `top_p` ke nilai antara 0.95 dan 1.
* [SDK Go](https://github.com/anthropics/anthropic-sdk-go) kami telah beralih dari beta ke rilis stabil pertamanya.
* Kami telah menambahkan granularitas tingkat menit dan jam ke halaman [Penggunaan](https://console.anthropic.com/settings/usage) Console di samping tingkat error 429 di halaman Penggunaan.

### 21 Mei 2025

* [SDK Ruby](https://github.com/anthropics/anthropic-sdk-ruby) kami telah beralih dari beta ke rilis stabil pertamanya.

### 7 Mei 2025

* Kami telah meluncurkan alat pencarian web di API, yang memungkinkan Claude mengakses informasi terkini dari web. Pelajari lebih lanjut di [Alat pencarian web](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-search-tool).

### 1 Mei 2025

* Anda kini harus menentukan kontrol cache langsung di blok `content` induk dari `tool_result` dan `document.source`. Untuk kompatibilitas mundur, jika API mendeteksi kontrol cache pada blok terakhir di `tool_result.content` atau `document.source.content`, API akan secara otomatis menerapkan kontrol cache tersebut ke blok induk sebagai gantinya. Kontrol cache pada blok lain mana pun di dalam `tool_result.content` dan `document.source.content` akan menghasilkan error validasi.

### 9 April 2025

* Kami meluncurkan [SDK Ruby](https://github.com/anthropics/anthropic-sdk-ruby) dalam versi beta.

### 31 Maret 2025

* [SDK Java](https://github.com/anthropics/anthropic-sdk-java) kami telah beralih dari beta ke rilis stabil pertamanya.
* Kami telah memindahkan [SDK Go](https://github.com/anthropics/anthropic-sdk-go) kami dari alpha ke beta.

### 27 Februari 2025

* Kami telah menambahkan blok sumber URL untuk gambar dan PDF di Messages API. Anda kini dapat mereferensikan gambar dan PDF secara langsung melalui URL alih-alih harus melakukan encoding base64. Pelajari lebih lanjut di [Vision](https://platform.claude.com/docs/id/build-with-claude/vision) dan [Dukungan PDF](https://platform.claude.com/docs/id/build-with-claude/pdf-support).
* Kami telah menambahkan dukungan untuk opsi `none` pada parameter `tool_choice` di Messages API yang mencegah Claude memanggil alat apa pun. Selain itu, Anda tidak lagi diwajibkan menyediakan `tools` apa pun saat menyertakan blok `tool_use` dan `tool_result`.
* Kami telah meluncurkan endpoint API yang kompatibel dengan OpenAI, yang memungkinkan Anda menguji model Claude hanya dengan mengubah kunci API, base URL, dan nama model dalam integrasi OpenAI yang sudah ada. Lapisan kompatibilitas ini mendukung fungsionalitas inti chat completions. Pelajari lebih lanjut di [Kompatibilitas OpenAI SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/libraries/openai-sdk).

### 24 Februari 2025

* Kami telah meluncurkan [Claude Sonnet 3.7](https://www.anthropic.com/news/claude-3-7-sonnet), model kami yang paling cerdas sejauh ini. Claude Sonnet 3.7 dapat menghasilkan respons yang hampir instan atau menunjukkan pemikiran diperpanjangnya langkah demi langkah. Satu model, dua cara berpikir. Pelajari lebih lanjut tentang semua model Claude di [Ikhtisar model](https://platform.claude.com/docs/id/models/overview).

* Kami telah menambahkan dukungan vision ke Claude Haiku 3.5, yang memungkinkan model menganalisis gambar.

* Kami telah merilis implementasi penggunaan alat yang hemat token, yang meningkatkan kinerja keseluruhan saat menggunakan alat dengan Claude. Pelajari lebih lanjut di [Penggunaan alat dengan Claude](https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview).

* Kami telah mengubah temperature default di [Console](https://console.anthropic.com/workbench) untuk prompt baru dari 0 menjadi 1 agar konsisten dengan temperature default di API. Prompt tersimpan yang sudah ada tidak berubah.

* Kami telah merilis versi terbaru dari alat-alat kami yang memisahkan alat editor teks dan bash dari “system prompt” (prompt sistem) penggunaan komputer:

  * `bash_20250124`: Fungsionalitas sama dengan versi sebelumnya, tetapi independen dari penggunaan komputer. Tidak memerlukan header beta.
  * `text_editor_20250124`: Fungsionalitas sama dengan versi sebelumnya, tetapi independen dari penggunaan komputer. Tidak memerlukan header beta.
  * `computer_20250124`: Alat penggunaan komputer yang diperbarui dengan opsi perintah baru termasuk `hold_key`, `left_mouse_down`, `left_mouse_up`, `scroll`, `triple_click`, dan `wait`. Alat ini memerlukan header beta `computer-use-2025-01-24`.

  Pelajari lebih lanjut di [Penggunaan alat dengan Claude](https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview).

### 10 Februari 2025

* Kami telah menambahkan header respons `anthropic-organization-id` ke semua respons API. Header ini menyediakan ID organisasi yang terkait dengan kunci API yang digunakan dalam permintaan.

### 31 Januari 2025

* Kami telah memindahkan [Java SDK](https://github.com/anthropics/anthropic-sdk-java) kami dari alpha ke beta.

### 23 Januari 2025

* Kami telah meluncurkan kemampuan “citations” (kutipan) di API, yang memungkinkan Claude memberikan atribusi sumber untuk informasi. Pelajari lebih lanjut di [Kutipan](https://platform.claude.com/docs/id/build-with-claude/citations).
* Kami telah menambahkan dukungan untuk dokumen teks biasa dan dokumen konten kustom di Messages API.

### 21 Januari 2025

* Kami mengumumkan penghentian model Claude 2, Claude 2.1, dan Claude Sonnet 3. Baca selengkapnya di [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations).

### 15 Januari 2025

* Kami telah memperbarui [“prompt caching” (caching prompt)](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) agar lebih mudah digunakan. Sekarang, saat Anda menetapkan breakpoint cache, kami akan secara otomatis membaca dari prefiks terpanjang Anda yang sebelumnya telah di-cache.
* Anda sekarang dapat menentukan awal respons Claude saat menggunakan alat.

### 10 Januari 2025

* Kami telah mengoptimalkan dukungan untuk [caching prompt di Message Batches API](https://platform.claude.com/docs/id/build-with-claude/batch-processing#using-prompt-caching-with-message-batches) untuk meningkatkan tingkat cache hit.

### 19 Desember 2024

* Kami telah menambahkan dukungan untuk [endpoint delete](https://platform.claude.com/docs/id/api/messages/batches/delete) di Message Batches API.

### 17 Desember 2024

* Fitur-fitur berikut sekarang tersedia di Claude API tanpa header beta:

  * [Models API](https://platform.claude.com/docs/id/api/models/list): Kueri model yang tersedia, validasi ID model, dan selesaikan [alias model](https://platform.claude.com/docs/id/about-claude/models/model-ids-and-versions) ke ID model kanoniknya.
  * [Message Batches API](https://platform.claude.com/docs/id/build-with-claude/batch-processing): Proses batch pesan dalam jumlah besar secara asinkron dengan biaya 50 persen dari biaya API standar.
  * [Token counting API](https://platform.claude.com/docs/id/build-with-claude/token-counting): Hitung jumlah token untuk pesan sebelum mengirimkannya ke Claude.
  * [Caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching): Kurangi biaya hingga 90 persen dan “latency” (latensi) hingga 80 persen dengan melakukan caching dan menggunakan kembali konten prompt.
  * [Dukungan PDF](https://platform.claude.com/docs/id/build-with-claude/pdf-support): Proses PDF untuk menganalisis konten teks maupun visual di dalam dokumen.

* Kami juga merilis SDK resmi baru:

  * [Java SDK](https://github.com/anthropics/anthropic-sdk-java) (alpha)
  * [Go SDK](https://github.com/anthropics/anthropic-sdk-go) (alpha)

### 4 Desember 2024

* Kami telah menambahkan kemampuan untuk mengelompokkan berdasarkan “API key” (kunci API) di halaman [Penggunaan](https://console.anthropic.com/settings/usage) dan [Biaya](https://console.anthropic.com/settings/cost) pada [Developer Console](https://console.anthropic.com).
* Kami telah menambahkan dua kolom baru, **Terakhir digunakan pada** dan **Biaya**, serta kemampuan untuk mengurutkan berdasarkan kolom apa pun di halaman [Kunci API](https://platform.claude.com/settings/keys) pada [Developer Console](https://platform.claude.com/).

### 21 November 2024

* Kami telah merilis [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api), yang memungkinkan pengguna mengelola sumber daya organisasi mereka secara terprogram.

### 20 November 2024

* Kami telah memperbarui “rate limit” (batas laju) untuk Messages API. Kami telah mengganti batas laju token per menit dengan batas laju token input dan token output per menit yang baru. Baca selengkapnya di [Batas laju](https://platform.claude.com/docs/id/api/rate-limits).
* Kami telah menambahkan dukungan untuk [“tool use” (penggunaan alat)](https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview) di [Workbench Console](https://console.anthropic.com/workbench).

### 13 November 2024

* Kami telah menambahkan dukungan PDF untuk semua model Claude Sonnet 3.5. Baca selengkapnya di [Dukungan PDF](https://platform.claude.com/docs/id/build-with-claude/pdf-support).

### 6 November 2024

* Kami telah memensiunkan model Claude 1 dan Instant. Baca selengkapnya di [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations).

### 4 November 2024

* [Claude Haiku 3.5](https://www.anthropic.com/claude/haiku) sekarang tersedia di Claude API sebagai model khusus teks.

### 1 November 2024

* Kami telah menambahkan dukungan PDF untuk digunakan dengan Claude Sonnet 3.5 yang baru. Baca selengkapnya di [Dukungan PDF](https://platform.claude.com/docs/id/build-with-claude/pdf-support).
* Kami juga telah menambahkan penghitungan token, yang memungkinkan Anda menentukan jumlah total token dalam sebuah Message sebelum mengirimkannya ke Claude. Baca selengkapnya di [Penghitungan token](https://platform.claude.com/docs/id/build-with-claude/token-counting).

### 22 Oktober 2024

* Kami telah menambahkan alat penggunaan komputer yang ditentukan oleh Anthropic ke API kami untuk digunakan dengan Claude Sonnet 3.5 yang baru. Baca selengkapnya di [Alat penggunaan komputer](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool).
* Claude Sonnet 3.5, model kami yang paling cerdas sejauh ini, baru saja mendapatkan peningkatan dan sekarang tersedia di Claude API. Baca selengkapnya di [dokumentasi Claude Sonnet](https://www.anthropic.com/claude/sonnet).

### 8 Oktober 2024

* Message Batches API sekarang tersedia dalam versi beta. Proses batch kueri dalam jumlah besar secara asinkron di Claude API dengan biaya 50 persen lebih rendah. Baca selengkapnya di [Pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing).
* Kami telah melonggarkan batasan pada urutan giliran `user`/`assistant` di Messages API kami. Pesan `user`/`assistant` yang berurutan akan digabungkan menjadi satu pesan alih-alih menghasilkan error, dan kami tidak lagi mengharuskan pesan input pertama berupa pesan `user`.
* Kami telah menghentikan paket Build dan Scale dan menggantinya dengan rangkaian fitur standar (sebelumnya disebut Build), beserta fitur tambahan yang tersedia melalui tim penjualan. Baca selengkapnya di [informasi harga API](https://claude.com/platform/api) kami.

### 3 Oktober 2024

* Kami telah menambahkan kemampuan untuk menonaktifkan penggunaan alat paralel di API. Tetapkan `disable_parallel_tool_use: true` di field `tool_choice` untuk memastikan bahwa Claude menggunakan paling banyak satu alat. Baca selengkapnya di [Penggunaan alat paralel](https://platform.claude.com/docs/id/agents-and-tools/tool-use/parallel-tool-use).

### 10 September 2024

* Kami telah menambahkan Workspaces ke [Developer Console](https://console.anthropic.com). Workspaces memungkinkan Anda menetapkan batas pengeluaran atau batas laju kustom, mengelompokkan kunci API, melacak penggunaan per proyek, dan mengontrol akses dengan peran pengguna. Baca selengkapnya di [postingan blog Workspaces](https://www.anthropic.com/news/workspaces) kami.

### 4 September 2024

* Kami mengumumkan penghentian model Claude 1. Baca selengkapnya di [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations).

### 22 Agustus 2024

* Kami telah menambahkan dukungan untuk penggunaan SDK di browser dengan mengembalikan header CORS dalam respons API. Tetapkan `dangerouslyAllowBrowser: true` saat instansiasi SDK untuk mengaktifkan fitur ini.

### 19 Agustus 2024

* Output 8.192 token pada Claude Sonnet 3.5 telah keluar dari beta dan tidak lagi memerlukan header `max-tokens-3-5-sonnet-2024-07-15`.

### 14 Agustus 2024

* [Caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching) sekarang tersedia sebagai fitur beta di Claude API. Lakukan caching dan gunakan kembali prompt untuk mengurangi latensi hingga 80 persen dan biaya hingga 90 persen.

### 15 Juli 2024

* Hasilkan output dengan panjang hingga 8.192 token dari Claude Sonnet 3.5 dengan header baru `anthropic-beta: max-tokens-3-5-sonnet-2024-07-15`.

### 9 Juli 2024

* Buat kasus uji untuk prompt Anda secara otomatis menggunakan Claude di [Developer Console](https://console.anthropic.com).
* Bandingkan output dari berbagai prompt secara berdampingan dalam mode perbandingan output yang baru di [Developer Console](https://console.anthropic.com).

### 27 Juni 2024

* Lihat penggunaan API dan penagihan yang dirinci berdasarkan jumlah dolar, jumlah token, dan kunci API di tab [Penggunaan](https://console.anthropic.com/settings/usage) dan [Biaya](https://console.anthropic.com/settings/cost) yang baru di [Developer Console](https://console.anthropic.com).
* Lihat batas laju API Anda saat ini di [tab Batas laju](https://console.anthropic.com/settings/limits) yang baru di [Developer Console](https://console.anthropic.com).

### 20 Juni 2024

* [Claude Sonnet 3.5](https://www.anthropic.com/news/claude-3-5-sonnet), model kami yang paling cerdas sejauh ini, sekarang tersedia di Claude API, Amazon Bedrock, dan Vertex AI.

### 30 Mei 2024

* [Penggunaan alat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview) telah keluar dari beta di Claude API, Amazon Bedrock, dan Vertex AI, tanpa memerlukan header beta.

### 10 Mei 2024

* Alat generator prompt kami kini tersedia di [Developer Console](https://console.anthropic.com). Generator prompt membantu Anda memandu Claude untuk menghasilkan prompt berkualitas tinggi yang disesuaikan dengan tugas spesifik Anda. Baca selengkapnya di [postingan blog generator prompt](https://www.anthropic.com/news/prompt-generator) kami.
