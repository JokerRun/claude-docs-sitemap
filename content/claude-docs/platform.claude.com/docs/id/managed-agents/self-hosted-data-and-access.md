---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted-data-and-access
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: c1f7a46dd5bcf4d15ebe063ae0f240526c33737c51cfa3e58c36f620cd90c515
---

---
title: Data dan akses dalam Claude Managed Agents yang di-host sendiri
url: https://platform.claude.com/docs/id/managed-agents/self-hosted-data-and-access
description: Apa yang dikirim oleh Claude Managed Agents yang di-host sendiri ke luar jaringan Anda, ke mana log, trace, dan metriknya dikirim, berapa lama data disimpan, siapa yang dapat menjangkau server, dan cara memisahkan tenant.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Dengan [Claude Managed Agents yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted), Anda menjalankan server, database-nya, dan sandbox. Program yang disebut worker mengambil pekerjaan dari server dan menjalankan alat shell dan file milik agen di sandbox tersebut. Halaman ini menjawab pertanyaan-pertanyaan dalam tinjauan keamanan.

Penyedia inferensi server adalah layanan yang menjawab panggilan modelnya. Server terhubung langsung ke Anthropic hanya ketika penyedia tersebut adalah Claude API. Dengan Microsoft Foundry sebagai penyedia, server terhubung ke Microsoft Foundry, dan Anthropic tetap mengoperasikan model serta memproses panggilan tersebut.

## Apa yang keluar dari jaringan Anda

### Setiap koneksi yang dibuat server

Server hanya terhubung ke tujuan-tujuan berikut:

* Penyedia inferensi Anda
* Database server
* Layanan-layanan yang menerbitkan kredensial server untuk panggilan model, jika server memperoleh kredensial tersebut dari suatu layanan
* Layanan penyedia cloud untuk mencantumkan model, jika penyedia inferensi Anda mencantumkan modelnya pada layanan terpisah
* Server MCP yang Anda izinkan
* Token endpoint yang memperbarui kredensial vault `mcp_oauth`, jika host-nya ada di `mcp.allowed_hostnames`
* Server otorisasi OAuth yang Anda cantumkan untuk [workload authorization grant](https://platform.claude.com/docs/id/managed-agents/self-hosted/workload-authorization-grants)
* Token endpoint yang disebutkan oleh server tersebut, pada host di `mcp.allowed_hostnames`
* Host Git yang Anda izinkan, untuk repositori yang digunakan sesi
* Collector OpenTelemetry, jika Anda mengonfigurasinya
* Penyedia identitas yang Anda cantumkan untuk single sign-on, jika Anda mengonfigurasinya
* Pengelola rahasia atau layanan manajemen kunci, jika Anda mengonfigurasinya
* Layanan yang menerbitkan kredensial server untuk pengelola rahasia atau layanan manajemen kunci tersebut
* Layanan lain apa pun yang Anda konfigurasi untuk dipanggil oleh server

Untuk memeriksa lalu lintas server, catat host mana yang digunakan deployment Anda untuk tujuan-tujuan ini, lalu cari host lain apa pun di log proxy egress atau firewall Anda.

Penyedia inferensi default adalah Claude API, dan Anda dapat [mengonfigurasi penyedia inferensi lain](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider).

Jika penyedia inferensi menyediakan alat pencarian web dan pengambilan web, penyedia tersebut yang menjalankannya. Server tidak membuat koneksi sendiri untuk alat-alat tersebut. Keduanya nonaktif sampai Anda [mengaktifkan alat web di pengaturan server](https://platform.claude.com/docs/id/managed-agents/self-hosted/web-tools#turn-on-web-tools).

### Apa yang dapat dijangkau worker

Daftar tujuan ini hanya mencakup server. [Egress gateway](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#environment-variable-credentials), jika Anda menjalankannya, terhubung ke host yang Anda cantumkan untuknya, dan mengirimkan kepada host tersebut nilai kredensial yang Anda simpan untuknya. Worker terpisah. Worker memiliki akses jaringan apa pun yang Anda izinkan untuk container, VM, atau sandbox lain tempat worker berjalan. Setiap perintah yang dijalankan agen melalui worker memiliki akses jaringan yang sama.

### Apa yang dikirim server ke penyedia inferensinya

Setiap panggilan model membawa percakapan sejauh ini, termasuk prompt, input alat, dan hasil alat.

Ketika Claude API menjadi penyedia inferensi, setiap panggilan model juga membawa hingga tiga header. Header tersebut berisi ID yang dihasilkan oleh server Anda:

| Header | Isinya |
| ----- | ----- |
| `anthropic-managed-agents-session-id` | ID sesi yang dilayani oleh panggilan tersebut |
| `anthropic-managed-agents-agent-id` | ID agen dari sesi tersebut |
| `anthropic-managed-agents-environment-id` | ID environment dari sesi tersebut |

Sebuah ID tidak berisi nama maupun konten, tetapi ID tersebut mengodekan waktu saat server Anda membuatnya. Dengan header ini, Anthropic dapat mengatribusikan penggunaan ke sesi, agen, atau environment. Tidak ada pengaturan yang dapat menonaktifkannya. Jika `ANTHROPIC_BASE_URL` menunjuk ke proxy atau gateway, header tersebut dikirim ke sana. Di bawah penyedia inferensi lain mana pun, server tidak pernah mengirimkannya.

Ketika Claude API menjadi penyedia inferensi, server juga memeriksa ke Claude API bahwa kredensialnya untuk panggilan model valid. Server memeriksanya saat startup lalu setiap 60 detik, kecuali Anda mengubah `health.check_interval`. Pemeriksaan ini tidak menjalankan inferensi, dan tidak membawa satu pun dari ketiga header tersebut.

### Field yang menyebutkan perangkat lunak server

Setiap panggilan model dan setiap permintaan untuk mencantumkan model memiliki header `User-Agent` yang menyebutkan perangkat lunak server dan versinya. Header itu sendiri tidak mengidentifikasi deployment Anda. Pada panggilan ke Claude API, kredensial server mengidentifikasi organisasi Anda. Untuk panggilan Microsoft Foundry, lihat [Pengenal akun pada Claude di Microsoft Foundry](https://platform.claude.com/docs/id/manage-claude/microsoft-foundry-data-handling#account-identifiers).

Jika header `User-Agent` mencapai Anthropic, seperti pada panggilan ke Claude API dan ke Microsoft Foundry, Anthropic dapat menggunakannya untuk menghitung penggunaan Managed Agents yang di-host sendiri.

Panggilan model juga dapat membawa label `cma-server`, di badan permintaan sebagai `metadata.user_id`. Label tersebut sama di setiap server, sehingga label itu sendiri tidak mengidentifikasi deployment Anda, pengguna Anda, atau sesi Anda. Ketika sebuah panggilan mencapai Anthropic, Anthropic dapat menggunakan label tersebut untuk menghitung penggunaan Managed Agents yang di-host sendiri, bahkan jika proxy telah menghapus header `User-Agent`.

Apakah sebuah panggilan membawa `metadata.user_id` bergantung pada tujuan panggilan:

* **Server mengirimkan `metadata.user_id` pada panggilan berikut:** panggilan ke Claude API, ke Microsoft Foundry, dan ke model gateway yang menerima permintaan yang sama seperti Claude API.
* **Server tidak pernah mengirimkan `metadata.user_id` pada panggilan berikut:** panggilan ke Amazon Bedrock, ke Claude Models on Google Cloud (Google managed), dan ke model gateway yang menggunakan format permintaan lain.

Jika server mengirimkan field tersebut, Anda dapat mengatur [`inference.metadata.user_id`](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#inference-provider) untuk mengirimkan pengenal yang Anda pilih sebagai pengganti label tersebut.

Jika model gateway atau proxy meneruskan panggilan ke penyedia lain, `metadata.user_id` dapat ikut terkirim bersamanya. Pada panggilan yang membawa `metadata.user_id`, proxy atau gateway milik Anda sendiri harus menerimanya di badan permintaan. Jika proxy atau gateway tersebut menolak field itu, setiap panggilan model akan gagal.

## Ke mana log, trace, dan metrik dikirim

Server menulis log-nya ke standard error. Ketika Anda menjalankan server di bawah Docker, Kubernetes, atau pengelola layanan, sistem tersebut mengumpulkan log dari standard error. Jika Anda mengatur `OTEL_LOGS_EXPORTER` ke `otlp`, server juga mengirimkan baris-baris log-nya, yang dapat mengidentifikasi orang, ke collector OpenTelemetry Anda.

Server tidak merekam trace atau metrik apa pun sampai Anda mengaktifkannya dengan variabel lingkungan OpenTelemetry standar. Server mengirimkannya hanya ke tujuan yang ditunjuk oleh variabel tersebut. Endpoint Prometheus juga dapat mengekspos metrik. Lihat [Tempat server mendengarkan](https://platform.claude.com/docs/id/managed-agents/self-hosted-data-and-access#where-the-server-listens).

## Berapa lama data disimpan

Pipeline log Anda, collector Anda, dan backend tracing Anda yang menentukan berapa lama log, trace, dan metrik disimpan. Server tidak menyimpan file log dan tidak menyimpan trace atau metrik apa pun.

Server menyimpan semua hal lainnya, seperti agen, sesi, dan riwayat sesi, di database Anda. Jika Anda tidak menyiapkan database, yang merupakan default, server menyimpan data tersebut di memori, dan restart akan menghapusnya. Jika Anda mengonfigurasi pengelola rahasia, server menyimpan rahasia setiap [kredensial vault](https://platform.claude.com/docs/id/managed-agents/vaults) baru di sana sebagai gantinya, bukan di database. Rahasia yang disimpannya sebelumnya tetap berada di database.

Jika Anda mengaktifkan [Files API](https://platform.claude.com/docs/id/managed-agents/self-hosted/files), server menyimpan konten setiap file di penyimpanan file Anda, yang berupa bucket atau direktori. Database menyimpan nama, ukuran, dan pemilik file tersebut.

Server juga menyimpan catatan setiap balasan model, secara default selama 45 hari, bahkan setelah Anda menghapus sesi. Administrator dapat menggunakannya untuk menemukan sesi dan orang-orang di balik sebuah balasan. Catatan tersebut tidak berisi konten percakapan. Catatan tersebut berisi ID dan, dengan single sign-on, pengenal orang-orang, yang dapat berupa alamat email.

Mengatur `store.model_request_retention_days` ke `0` menghentikan pencatatan tersebut, dan menghapus catatan tersebut secara permanen dari database Anda, biasanya dalam 2 jam setelah restart terakhir. Cadangan tetap menyimpan salinannya. Tanpa catatan tersebut, server tidak dapat menemukan sesi di balik sebuah balasan. Rilis sebelumnya gagal dimulai dengan pengaturan ini, jadi [tingkatkan setiap server](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade) ke rilis terbaru terlebih dahulu. Kemudian, atur pengaturan tersebut dan [restart server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file).

Sesi dan riwayatnya tetap tersimpan di database Anda sampai Anda menghapusnya. Server tidak menghapus sesi karena usianya, baik diarsipkan maupun tidak. Menghapus sesi melalui API akan menghapus sesi tersebut beserta riwayatnya dari database Anda, meskipun server tetap menyimpan ID sesi tersebut. Server dapat menolak penghapusan saat sesi sedang berjalan. Penghapusan tersebut tidak menjangkau salinan di tempat lain, seperti cadangan database, log dan trace yang diekspor, atau apa yang ditulis agen ke [memory store](https://platform.claude.com/docs/id/managed-agents/memory). Di Kubernetes, volume `/workspace` milik sesi dapat tetap ada setelah penghapusan, sebagaimana dijelaskan di [Membebaskan volume sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#free-a-sessions-volume).

Di Docker Compose, file `/workspace` milik setiap sesi tetap berada di volume pada host Docker hingga [stack menghapus volume tersebut](https://platform.claude.com/docs/id/managed-agents/self-hosted/sandbox-files#how-long-files-last). Stack yang dihentikan tidak menghapus volume apa pun. Setiap orang di grup `docker` milik host dapat membaca file tersebut, termasuk clone dari repositori privat.

### Ketentuan untuk panggilan model

Untuk apa yang dikirim server ke model dan apa yang dikembalikan model, ketentuan dan pengaturan retensi bergantung pada penyedia inferensi Anda:

* **Claude API:** Perjanjian dan pengaturan retensi data yang dimiliki organisasi Anda dengan Anthropic berlaku. Jika organisasi Anda memiliki pengaturan [legacy zero data retention (Legacy ZDR)](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope), pengaturan tersebut mencakup panggilan Claude API ini dengan cara yang sama seperti panggilan lain ke [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages). Untuk retensi standar Anthropic, lihat [kebijakan retensi data komersial](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data).
* **[Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed) atau Amazon Bedrock:** Perjanjian organisasi Anda dengan penyedia cloud tersebut berlaku, termasuk ketentuan retensi data dalam perjanjian tersebut.
* **Microsoft Foundry:** Di bawah kedua [opsi hosting](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry#hosting-options) Foundry, [ketentuan penggunaan data](https://www.anthropic.com/legal) Anthropic berlaku untuk panggilan ini, dan ketentuan Microsoft juga berlaku untuk penggunaan Foundry oleh Anda. Untuk dokumen, pengaturan retensi, Legacy ZDR, dan kontak, lihat [Penanganan data pada Claude di Microsoft Foundry](https://platform.claude.com/docs/id/manage-claude/microsoft-foundry-data-handling).
* **[Model gateway](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider#model-gateway):** Ketentuannya bergantung pada penyedia yang menerima panggilan tersebut dari gateway Anda. Lihat item penyedia tersebut dalam daftar ini. Untuk penyedia yang tidak tercantum, lihat [API dan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention), yang menyebutkan siapa pemroses data di setiap platform.

Beberapa model memiliki persyaratan retensi datanya sendiri, yang berlaku di mana pun model tersebut ditawarkan. Untuk model-model tersebut dan apa arti persyaratan tersebut bagi Legacy ZDR, lihat bagian [Persyaratan retensi data khusus model](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) dalam panduan retensi data Anthropic.

### Siapa yang menyimpan transkrip sesi

Dengan Managed Agents yang di-host sendiri, Anda sendiri yang menyimpan transkrip setiap sesi (riwayatnya). Panggilan model membawa percakapan ke penyedia inferensi Anda. Untuk apa yang disimpan dari panggilan tersebut, dan kapan Legacy ZDR mencakupnya, lihat bagian [Ketentuan untuk panggilan model](https://platform.claude.com/docs/id/managed-agents/self-hosted-data-and-access#terms-for-model-calls).

Ketika Anthropic yang menjalankan Claude Managed Agents, Anthropic menyimpan transkrip hingga Anda menghapusnya. Hal ini mencakup [sandbox yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes), di mana Anda hanya meng-host sandbox dan Anthropic yang menjalankan sisanya. Legacy ZDR tidak mencakup transkrip ini (lihat [Apa yang tidak dicakup Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#what-zdr-does-not-cover)).

### Grant dan token akses

[Workload authorization grant](https://platform.claude.com/docs/id/managed-agents/self-hosted/workload-authorization-grants) mengidentifikasi agen, bukan pengguna. Grant tersebut membawa ID agen, ID tenant, dan ID workspace. Dalam penyiapan yang dijelaskan di halaman-halaman tentang grant, ID tenant dan workspace selalu `default`. Grant tersebut juga membawa scope dan tenant server otorisasi (`aud_tenant`) apa pun yang diatur pada kredensial vault `wag`.

Server MCP dapat menulis token akses ke dalam sebuah jawaban, seperti hasil alat, dan server Managed Agents Anda tidak selalu menghapusnya. Token yang tertinggal dalam jawaban akan masuk ke riwayat sesi. Token tersebut kemudian menjangkau penyedia inferensi Anda, worker, database Anda, cadangannya, dan siapa pun yang dapat membaca sesi tersebut.

## Siapa yang dapat menjangkau server

Anthropic tidak memiliki akses jarak jauh ke server atau lognya. Aplikasi dan worker Anda terhubung ke server. Server tidak pernah terhubung ke worker.

### Kredensial yang diterima server

Anthropic tidak menerbitkan satu pun kredensial yang diterima server, dan tidak menyimpan satu pun darinya. Setiap kredensial yang diterima server adalah salah satu dari berikut ini:

* Kredensial yang Anda atur atau buat
* Kredensial yang diterbitkan oleh penyedia identitas Anda
* Kredensial yang dibuat oleh server itu sendiri, seperti token yang diberikannya kepada worker bersama setiap bagian pekerjaan

### Tempat server mendengarkan

Server menerima permintaan API pada satu alamat dan port. Server membuka dua listener lagi, masing-masing hanya jika Anda mengaktifkannya.

| Listener | Aktif secara default | Alamat default | Apa yang dimintanya |
| ----- | ----- | ----- | ----- |
| Permintaan API | Ya | `127.0.0.1:8400`, yang hanya dapat dijangkau oleh mesin yang sama. Untuk mengubah alamat dan port, atur `server.addr`. | Lihat [Kredensial yang diterima server](https://platform.claude.com/docs/id/managed-agents/self-hosted-data-and-access#credentials-that-the-server-accepts). |
| [Konsol di server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/console), sebuah halaman web | Ya. Untuk berhenti menyajikannya, lihat [Menonaktifkan konsol](https://platform.claude.com/docs/id/managed-agents/self-hosted/console#turn-off-the-console). | Alamat dan port yang sama dengan permintaan API | Tidak ada untuk memuat halaman, bagi siapa pun yang dapat menjangkaunya. Untuk melakukan apa pun di konsol, seseorang harus sign in melalui penyedia identitas Anda. |
| Endpoint metrik Prometheus | Tidak | `localhost:9464`, yang hanya dapat dijangkau oleh mesin yang sama | Tidak ada kredensial |
| Listener server untuk [egress gateway](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#environment-variable-credentials) | Tidak | Port 8410 pada setiap interface | Kunci gateway |

Detail lebih lanjut tentang dua listener terakhir:

* **Endpoint metrik Prometheus:** Endpoint ini tidak meminta kredensial, sehingga siapa yang dapat menjangkaunya bergantung pada tempat endpoint tersebut mendengarkan. Jika Anda mengatur `OTEL_METRICS_EXPORTER` ke `prometheus` dan tidak mengatur alamat, endpoint mendengarkan pada alamat default. Jika Anda mengaktifkannya melalui Helm chart server, endpoint mendengarkan pada port 9464 di setiap pod server. Apa pun yang memiliki rute ke alamat pod kemudian dapat menjangkaunya, kecuali NetworkPolicy memblokir lalu lintas tersebut.
* **Listener untuk egress gateway:** Egress gateway adalah proxy opsional antara sandbox Anda dan internet. Server mendengarkan gateway pada port terpisah. Listener ini menggunakan HTTP biasa, dan jawabannya membawa nilai kredensial yang tersimpan. Stack Compose dan Helm chart server hanya mengizinkan gateway untuk menjangkaunya. Jika Anda menjalankan server dengan cara lain, lakukan hal yang sama.

Stack Docker Compose memublikasikan port 8400 pada alamat loopback host Docker, `127.0.0.1`. Jalankan Docker Engine 28.3.3 atau yang lebih baru. Pada beberapa rilis sebelumnya, mesin di jaringan lokal host dapat menjangkau port yang dipublikasikan pada loopback. Untuk memublikasikan port pada alamat lain, atur `CMA_PUBLISH_ADDRESS` di `.env`.

## Multitenancy

Setiap deployment melayani satu tenant pada satu tingkat kepercayaan. Environment dalam satu deployment tidak memisahkan tingkat kepercayaan. Kunci API server menjangkau setiap environment. Setiap pemanggil yang memiliki role dapat menjalankan sesi di setiap environment, dengan jaringan dan file apa pun yang dapat dijangkau oleh worker environment tersebut.

| Yang dipisahkan | Lakukan ini |
| ----- | ----- |
| Tenant | Berikan setiap tenant deployment-nya sendiri, dengan database, kunci API server, dan worker-nya sendiri. |
| Beban kerja dengan tingkat kepercayaan berbeda | Berikan setiap tingkat kepercayaan deployment-nya sendiri, yang disiapkan seperti untuk tenant. Contohnya adalah kode tepercaya dan tidak tepercaya, atau worker yang menjangkau sistem yang hanya boleh digunakan oleh sebagian pemanggil. |
| Pemanggil dalam satu deployment | Aktifkan [single sign-on](https://platform.claude.com/docs/id/managed-agents/self-hosted/configure#single-sign-on), petakan grup ke role `developer` atau `user`, dan simpan kunci API server untuk administrator. [Apa yang dapat dilakukan setiap peran](https://platform.claude.com/docs/id/managed-agents/self-hosted/configure#what-each-role-can-do) menunjukkan apa yang dilihat oleh pemanggil tersebut. |

### Pengelola rahasia, single sign-on, dan model gateway

Jika deployment Anda menggunakan salah satu layanan ini, pisahkan juga deployment tersebut di sana:

* **Pengelola rahasia:** Pisahkan rahasia setiap deployment, sebagaimana dalam [batasan pengelola rahasia](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#limits).
* **Single sign-on:** Berikan setiap deployment entri `audiences` yang tidak dicantumkan oleh deployment lain mana pun, sehingga deployment tersebut menolak token deployment lain. Di deployment setiap tingkat kepercayaan, berikan role hanya kepada pemanggil yang diizinkan pada tingkat tersebut, dan jangan atur `default_role`.
* **[Model gateway](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider#model-gateway):** Untuk membedakan deployment-deployment tersebut, berikan masing-masing nilainya sendiri untuk header seperti `x-tenant-id` di bawah `inference.headers`.

### Apa yang tidak dibatasi oleh role

Role hanya membatasi permintaan yang dibuat pemanggil dengan token miliknya sendiri. Kode yang dijalankan agen dapat memanggil server dengan kredensial apa pun yang disimpan sandbox-nya. [Kunci environment](https://platform.claude.com/docs/id/managed-agents/self-hosted#the-three-credentials) dapat membaca event dan mengirimkan hasil alat di setiap sesi di environment-nya. Jadi, jalankan setiap sesi di sandbox-nya sendiri, dan jauhkan kunci environment dari sandbox tersebut. Stack di [Memulai dengan Claude Managed Agents yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted/quickstart) dan [Menerapkan di Kubernetes](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes) melakukan hal ini.
