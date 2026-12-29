---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade
fetched_at: 2026-12-29T02:19:26.015953Z
sha256: 6ef49b2723f542cb4e3d6e2bd1ac56b3f96184c28024a086091f58c3e9c9d659
---

---
title: Meningkatkan Claude Managed Agents yang di-host sendiri
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade
description: Tingkatkan deployment Claude Managed Agents yang di-host sendiri di Kubernetes atau Docker Compose ke rilis saat ini dari rilis sebelumnya mana pun.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

## Siapa yang perlu meningkatkan

Lakukan peningkatan jika Anda menjalankan rilis Claude Managed Agents yang di-host sendiri yang lebih lama dari 0.20.0. Nomor rilis Anda ada di nama arsip yang Anda gunakan untuk menginstal. Anda tidak perlu menginstal rilis-rilis di antaranya.

Rencanakan “maintenance window” (jendela pemeliharaan), karena server Anda tidak tersedia selama Anda beralih rilis.

Peningkatan mencakup migrasi, yaitu perubahan skema database yang tidak dapat Anda batalkan. Untuk [melakukan rollback upgrade](https://platform.claude.com/docs/id/managed-agents/self-hosted/roll-back), Anda mungkin harus memulihkan cadangan, yang menghilangkan semua yang ditulis setelah cadangan tersebut.

Rilis patch, yaitu rilis yang hanya mengubah angka ketiga, tidak memiliki migrasi. Anda dapat melewati bagian-bagian “Dari” dan pencadangan. Di Kubernetes, Anda juga dapat membiarkan server Anda tetap berjalan.

## Sebelum Anda memulai

Anda memerlukan hal-hal berikut di mesin tempat Anda menjalankan peningkatan:

* **Arsip rilis baru:** Setiap rilis tersedia sebagai file `.tar.gz`.
* **`age`:** Perintah pencadangan menggunakan [alat enkripsi `age`](https://age-encryption.org). Gunakan versi 1.4.0 atau yang lebih baru.
* **`pg_dump`, jika Anda melakukan deployment di Kubernetes:** Gunakan versi mayor yang sama dengan server database Anda (16 atau lebih baru), atau pemulihan dapat gagal. Periksa bahwa alat ini dapat terhubung ke database Anda. Instalasi default menyimpan kata sandi di Secret `cma-server-db`.

## Menyiapkan rilis baru

Sebelum jendela pemeliharaan, ekstrak rilis baru dan berikan salinan pengaturan Anda kepadanya. Simpan arsip, image, dan pengaturan lama untuk rollback.

<Tabs>
  <Tab title="Kubernetes">
    1. Ekstrak arsip baru.
    2. [Bangun dan dorong image](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#build-and-push-the-images) dari arsip baru. Beri tag dengan nomor rilisnya. Biarkan image sandbox lama tetap ada di registry Anda, karena beberapa sesi yang ada tetap menggunakannya.
    3. Salin file values server Anda (`cma-server-values.yaml`) dan setiap file values sandbox (seperti `cma-values.yaml`) ke direktori teratas arsip baru.
    4. Di setiap salinan, atur `release: 0.20.0` di tingkat teratas. Tanpa itu, `helm upgrade` gagal.
    5. Jika sebuah salinan mengatur `image.tag`, `image.reference`, atau `image.references`, arahkan ke image baru. Jika tidak, image lama tetap berjalan meskipun Helm melaporkan keberhasilan.
    6. Jika Anda menggunakan egress gateway, image sandbox Anda sendiri, Files API, atau role database terpisah untuk migrasi, ikuti [Deployment yang disesuaikan](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#customized-deployments).
  </Tab>

  <Tab title="Docker Compose">
    Siapkan terminal tempat Anda menjalankan perintah Compose:

    * Jalankan `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`. Jika tidak, Compose akan meneruskan nilai-nilai variabel tersebut ke server Anda, yang menggunakannya untuk panggilan model.
    * Jika stack Anda menggunakan file Compose tambahan, cantumkan setiap file dalam `COMPOSE_FILE`, termasuk `docker-compose.yml` dan `docker-compose.override.yml` jika ada. Misalnya, jalankan `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`.
    * Jika stack Anda memiliki nama proyek kustom, ekspor nama tersebut sebagai `COMPOSE_PROJECT_NAME`.

    Kemudian, siapkan file-filenya:

    1. Letakkan arsip baru di direktori permanen, karena stack baru berjalan dari sana.

    2. Jika umask Anda lebih ketat dari `022`, jalankan `umask 022`. Jika tidak, stack baru tidak akan dimulai.

    3. Dengan stack lama berjalan, buka direktori Compose-nya, yang berisi `docker-compose.yml`-nya.

    4. Ekstrak arsip dan salin pengaturan Anda ke direktori Compose baru. Ganti `<directory>` dengan path lengkap dari langkah 1 dan `<archive>` dengan nama file arsip tanpa `.tar.gz`:

       ```bash
       releases="<directory>"
       tar -xzf "$releases/<archive>.tar.gz" -C "$releases" &&
       sh "$releases/<archive>/compose/keep-names.sh" && cp .env compose.config.yaml "$releases/<archive>/compose/"
       ```

       Skrip `keep-names.sh` mencatat nama database dan volume Anda di `.env` sehingga stack baru menemukan data Anda. Jika sebuah perintah gagal, [selesaikan error tersebut](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#prepare-fails) sebelum Anda mengedit file baru.

    5. Jika Anda menggunakan identitas agen atau role database terpisah untuk migrasi, ikuti [Deployment yang disesuaikan](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#customized-deployments).

    6. Salin ke direktori baru semua file lain yang Anda tambahkan ke direktori Compose lama. Di file Compose milik Anda sendiri, periksa bahwa path relatif masih berfungsi.

    7. Jika Anda mengedit file lain dari arsip lama, ulangi edit tersebut di file baru. Menyalin file lama akan membuang perubahan rilis baru.
  </Tab>
</Tabs>

## Melakukan perubahan untuk rilis Anda

Mulailah dengan bagian “Dari” pertama dan berhenti setelah bagian untuk rilis Anda. Kecuali sebuah item menyatakan sebaliknya, lakukan tindakan sebelum jendela pemeliharaan dan edit hanya file rilis baru. Rilis lama tidak dimulai dengan pengaturan yang tidak didukungnya.

[Pengaturan server](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#where-settings-go) ditempatkan di bawah `server.config` di file values server (Kubernetes) atau di `compose.config.yaml` (Docker Compose). Item yang ditandai Kubernetes menyebutkan nilai chart, yang ditempatkan di luar `server.config`.

Untuk perubahan yang kurang umum, baca entri setiap rilis berikutnya di `CHANGELOG.md` arsip baru. Cari perbaikan keamanan yang mengharuskan penggantian kunci. Gunakan prosedur peningkatan di halaman ini sebagai pengganti prosedur di changelog.

### Dari 0.18.0

<Warning>
  [Alur kerja dinamis](https://platform.claude.com/docs/id/managed-agents/self-hosted/dynamic-workflows) aktif secara default di 0.20.0. Setelah run alur kerja pertama, Anda hanya dapat melakukan rollback dengan memulihkan cadangan, yang menghilangkan penulisan setelahnya. Atur `workflows.enabled` ke `false` sampai Anda yakin akan tetap menggunakan 0.20.0.
</Warning>

Beberapa permintaan yang berfungsi di 0.18.0 gagal di 0.20.0:

* **`web_fetch` menolak beberapa URL:** Alat ini [hanya mengambil URL dari sumber tertentu](https://platform.claude.com/docs/id/managed-agents/self-hosted/web-tools#considerations). Jika sebuah URL berasal dari tempat lain, seperti prompt sistem, kirimkan dalam pesan pengguna.

* **Nama skill harus unik:** Anda tidak dapat membuat sesi jika sebuah agen dan subagennya memiliki dua skill berbeda dengan `name` yang sama. Hapus atau ganti nama salah satunya.

* **Sebuah permintaan dapat mengirim paling banyak 50 event:** Batch yang lebih besar mengembalikan error `400`, jadi pecah batch tersebut.

* **Menghapus server MCP dari sebuah sesi memerlukan dua perubahan:** Hapus server MCP dan toolset-nya dalam pembaruan yang sama. Jika tidak, pembaruan mengembalikan error `400`, dan agen tetap memiliki aksesnya.

* **Empat rute di bawah `/cma-server/` memerlukan beta tambahan:** Tambahkan `self-hosted-2026-12-01` ke header `anthropic-beta` dari setiap permintaan tersebut, bukan ke default klien Anda. Jika Anda menjalankan 0.17.0 atau sebelumnya, tambahkan setelah peningkatan. Tanpa itu, pembacaan berikut mengembalikan error `400`:

  * `sessions/{id}/sandbox`
  * `sessions/{id}/egress`
  * `environments/{id}/sandbox_options`
  * `admin/model_requests/{message_id}`

* **Perintah `find-message` dari CLI admin lama gagal:** Gunakan `cma-server-admin` dari arsip baru.

Klien yang menjawab panggilan alat mungkin memerlukan perubahan:

* **Jawaban yang diulang mungkin tidak mendapatkan event idle:** Jangan menunggu `session.status_idle` setelah Anda menyetujui atau menolak panggilan yang sudah ditutup, atau mengirim hasil untuknya.

Agen juga dapat menghabiskan biaya lebih banyak:

* **Pengambilan lebih mahal:** Setiap panggilan `web_fetch` membuat permintaan model tambahan, yang ditagihkan oleh penyedia inferensi Anda.
* **Alat MCP dapat menghabiskan biaya lebih banyak:** Setiap permintaan model dapat membawa hingga 256 KiB lebih banyak dari skema input alat-alat tersebut. Permintaan yang melebihi jendela konteks mengakhiri sesi, jadi [aktifkan hanya alat MCP yang dibutuhkan agen](https://platform.claude.com/docs/id/managed-agents/mcp-connector#configure-which-mcp-tools-are-available).
* **Sebuah run alur kerja dapat memulai hingga 1.000 agen:** Agen yang tipe `multiagent`-nya adalah `multiagent_20261001` dapat memulai run tanpa diminta. Jika Anda membiarkan alur kerja aktif, [batasi pengeluaran sebuah run](https://platform.claude.com/docs/id/managed-agents/self-hosted/dynamic-workflows#limit-spend).
* **Giliran dapat berjalan tanpa batas:** Giliran yang memanggil alat sandbox atau alat kustom tidak berhenti pada 500 balasan model. Berikan [anggaran sesi](https://platform.claude.com/docs/id/managed-agents/budgets) kepada setiap sesi tanpa pengawasan.

Periksa risiko keamanan berikut:

* **Host palsu dapat mengumpulkan kata sandi database Anda:** Periksa bahwa setiap connection string yang menggunakan kata sandi memiliki `sslmode=verify-full` atau `require_auth=scram-sha-256`. Opsi kedua hanya berfungsi jika database Anda dan pooler apa pun mendukung autentikasi SCRAM. String milik stack Compose sendiri tidak perlu diubah.
* **Rilis sebelumnya dapat mengekspos rahasia:** [Periksa rahasia mana yang perlu diganti](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#exposed-secrets).
* **Di Kubernetes, sandbox mungkin dapat mengirim data keluar melalui ping:** Beberapa plugin jaringan membiarkan ping melewati network policy, jadi [periksa bahwa ping diblokir](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#check-pings).

Perubahan lainnya bergantung pada penyiapan Anda:

| Jika Anda memiliki | Yang harus dilakukan |
| ----- | ----- |
| PgBouncer dalam mode transaksi, termasuk yang bawaan Azure | [Ubah cara server Anda terhubung](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#pgbouncer) sebelum Anda meningkatkan, atau sesi dapat berakhir secara permanen. |
| Connection string database yang Anda tulis | [Periksa connection string Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#database-connections) untuk bentuk yang menghentikan server Anda agar tidak dimulai. |
| Layanan otorisasi milik Anda sendiri | [Perbarui aturan dan pengaturan Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#authorization-service). Jika tidak, server Anda tidak dimulai, atau aturan mengizinkan lebih dari yang Anda maksudkan. |
| Layanan yang memercayai metadata sesi di header atau token agen | Pertahankan peran `developer` hanya untuk orang yang Anda percayai. Di 0.20.0, seorang `developer` dapat mengatur metadata tersebut untuk menyamar sebagai orang lain. |
| Vault atau kredensial yang Anda arsipkan sebelum 0.20.0 | Hapus sebelum atau setelah peningkatan, atau rahasianya dapat tetap berada di database atau pengelola rahasia Anda. |
| Sesi dengan [repositori Git](https://platform.claude.com/docs/id/managed-agents/self-hosted/git-repositories) | Periksa siapa yang dapat melakukan commit, karena 0.20.0 memberi tahu agen untuk mengikuti skill di `.claude/skills` repositori. |
| Kode sandbox yang menggunakan egress gateway | Tulis nama host dalam huruf kecil, atau permintaannya dapat ditolak. |
| `inference.headers`, trace yang diekspor, atau `OTEL_LOGS_EXPORTER` | [Periksa header dan telemetri Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#headers-and-telemetry). Jika tidak, server Anda mungkin tidak dimulai, mungkin mengekspor log-nya, atau panggilan MCP dan model mungkin ditolak. |
| Rencana untuk menyimpan skill di bucket dengan `skills.store` | Tunggu sampai Anda yakin akan tetap menggunakan 0.20.0. Setelah server Anda berjalan dengannya, 0.18.0 dan sebelumnya tidak dapat dimulai pada database Anda. |
| Kubernetes dengan egress gateway yang certificate authority-nya tidak ditandatangani sendiri | Jika alat seperti cert-manager menulis sertifikat tersebut, hapus sertifikat itu dari alat tersebut secara permanen. Setelah langkah 3 dari [Menghentikan pekerjaan yang berjalan](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#run-the-upgrade), [perbarui sertifikat](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#renew-the-certificate), yang membuat authority yang ditandatangani sendiri. Jika tidak, egress gateway tidak dimulai. |
| Kubernetes dengan kuota atau kebijakan yang membatasi memori | Izinkan 6 GiB untuk setiap server, atau server tidak dimulai. Untuk mempertahankan batas lama pada memori dan ukuran sesi sebagai gantinya, atur `server.resources.limits.memory` ke `4Gi`. |
| Cluster Google Kubernetes Engine (GKE) atau chart sandbox yang [masih menggunakan `v1alpha1`](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#choose-your-path) | [Tahan peningkatan cluster](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#hold-upgrades), yang dapat merusak sandbox, dan latih langkah-langkah untuk versi GKE Anda. Di 1.36.3-gke.1767000 atau yang lebih baru, Anda menjalankannya di langkah 3 dari [Menjalankan rilis baru](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#start-the-new-release). Di versi yang lebih lama, lihat [kapan harus beralih ke `v1beta1`](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#move-to-v1beta1). |
| GKE 1.36.3-gke.1767000 atau yang lebih baru | Gunakan Helm 3 atau Helm 4.1.1 atau yang lebih baru. Chart sandbox dapat menolak Helm 4.0.0 hingga 4.1.0. |

Jika Anda menjalankan 0.18.0 atau rilis yang lebih baru, langsung ke [Menghentikan pekerjaan yang berjalan](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#run-the-upgrade).

### Dari 0.17.0

<Warning>
  Di Kubernetes, 0.17.0 dan sebelumnya dapat menghapus file yang masih dibutuhkan sebuah sesi jika `dispatcher.retentionDays` lebih dari `0`. Sebelum Anda meningkatkan, atur ke `0` dan terapkan perubahan tersebut ke rilis lama, melalui Argo CD atau alat serupa jika Anda menggunakannya.
</Warning>

Jika Anda telah menjeda agen di Kubernetes, pertahankan `dispatcher.retentionDays` pada `0` sampai sesi-sesi agen tersebut telah dijalankan lagi.

Rilis setelah 0.17.0 mengubah apa yang dapat dilakukan agen dan klien Anda:

* **Nama alat kustom tidak boleh diawali dengan `ant__`:** Agen dengan alat semacam itu tidak dapat memulai sesi. Ganti nama alat di versi agen baru dan arahkan coordinator dan klien ke versi tersebut. Minta klien menangani kedua nama sampai sesi yang ada berakhir.
* **Versi skill harus cocok:** Sesi tidak dimulai jika coordinator dan subagennya menulis versi satu skill secara berbeda. Bahkan `latest` berbeda dari nomor terbaru. Gunakan satu nilai dan arahkan coordinator ke subagen yang telah diperbarui.
* **Aliran event ditutup 1 menit setelah token single sign-on kedaluwarsa:** Giliran tetap berlanjut, dan klien tidak menerima error. Minta klien menyambung ulang dengan token baru dan [mencantumkan event sebelumnya](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#list-past-events) untuk mengisi celah.

Rilis baru tidak dimulai dengan pengaturan-pengaturan berikut:

| Jika Anda memiliki | Yang harus dilakukan |
| ----- | ----- |
| `admin` untuk semua orang melalui `default_role` atau pola grup seperti `*` | Berikan `admin` hanya kepada grup yang disebutkan namanya. Pemanggil dengan [peran yang lebih rendah](https://platform.claude.com/docs/id/managed-agents/self-hosted/configure#what-each-role-can-do) hanya melihat apa yang mereka buat. |
| `issuer_url` yang diawali dengan `http://` | Ikuti [langkah-langkah untuk memindahkan issuer ke HTTPS](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#issuer-https). |
| Alamat pengelola rahasia yang diawali dengan `http://` | Gunakan `https://`, termasuk di variabel seperti `AWS_ENDPOINT_URL`. |
| Contoh kunci API server, `<pick-a-strong-server-api-key>` | [Ganti contoh kunci](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#placeholder-key), yang diketahui publik. |

Perubahan lainnya bergantung pada penyiapan Anda:

| Jika Anda memiliki | Yang harus dilakukan |
| ----- | ----- |
| Issuer yang digunakan bersama oleh organisasi lain, seperti Google atau GitHub Actions | [Batasi siapa yang mendapatkan peran](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#shared-issuer). Jika tidak, server Anda mungkin tidak dimulai, atau orang asing mungkin dapat masuk. |
| Layanan yang memverifikasi token agen | [Perbarui aturannya untuk klaim baru](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#agent-token-claims). Jika tidak, aturan deny pada `sub` meloloskan token. |
| Connection pooler atau connection string yang Anda tulis | [Periksa connection string Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#database-connections) untuk bentuk yang menghentikan migrasi atau server Anda. |
| Model gateway, proxy, atau penyedia inferensi yang menolak permintaan compaction | Di bawah `compaction.summary_triggers`, cantumkan setiap ID model dengan jumlah token sebesar 60% dari jendela konteksnya. Jika tidak, sesi panjang gagal. |
| Kubernetes dengan `egress.gateway.internalCIDRs` | Hapus entri IPv6, yang ditolak oleh chart. Periksa bahwa egress gateway menjangkau Kubernetes API, DNS, dan server Anda tanpa daftar tersebut. |
| Kubernetes dengan egress gateway | Atur `egress.gateway.resources.limits.memory` ke `1Gi` jika Anda meneruskan `--reuse-values` atau jika file values sandbox Anda memiliki batas yang lebih rendah. Dengan batas yang lebih kecil, egress gateway dapat kehabisan memori dan memutus akses jaringan sandbox Anda. |
| Docker Compose dengan nama host tanpa titik, seperti `proxy`, di `issuer_url`, kredensial vault, atau URL yang digunakan oleh sesi yang ada | Nama tersebut tidak lagi dapat di-resolve. Pertahankan nama tersebut, karena token dan kredensial bergantung padanya. Di `docker-compose.yml`, petakan ke alamatnya di bawah `extra_hosts` untuk `cma-server`. Lakukan hal yang sama untuk layanan `cma-egress` apa pun. |
| Docker Compose dengan nama tanpa titik lainnya untuk host di luar | Gunakan nama yang sepenuhnya memenuhi syarat (fully qualified). |

Jika Anda menjalankan 0.17.0, langsung ke [Menghentikan pekerjaan yang berjalan](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#run-the-upgrade).

### Dari 0.16.0

<Warning>
  Di Kubernetes, peningkatan dapat menghapus secara permanen volume `/workspace` dari sesi yang telah dihapus atau hilang akibat pemulihan. Selagi rilis lama masih berjalan, [salin file apa pun yang Anda perlukan](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#deleted-sessions-volumes).
</Warning>

Rilis setelah 0.16.0 memerlukan perubahan berikut di klien Anda:

* **Outcome tidak tersedia:** Event `user.define_outcome` mengembalikan error `400`, jadi kirim tugas dalam `user.message`. Biarkan outcome yang terbuka selesai sebelum Anda meningkatkan, atau outcome tersebut tidak mendapatkan verdict.
* **Aliran event ditutup setelah 10 menit tanpa event:** Klien tidak menerima error, dan giliran mungkin masih berjalan. Minta klien menyambung ulang dan mencantumkan event sebelumnya. Sampai klien melakukannya, naikkan `limits.event_stream_idle_timeout`.
* **Angka untuk `access` memory store bertukar makna:** Klien yang mengirim angka mendapatkan izin yang lain tanpa error. Kirim `read_only` atau `read_write` sebagai gantinya.

Perubahan lainnya bergantung pada penyiapan Anda:

| Jika Anda memiliki | Yang harus dilakukan |
| ----- | ----- |
| Sesi dengan ratusan megabyte event (10.000 giliran memakan sekitar 140 MB) | Naikkan `limits.max_event_read_bytes` melebihi ukuran tersebut dan tambahkan memori server, atau sesi dapat berakhir secara permanen. |
| Agen yang menggunakan server MCP | Atur `mcp.max_result_bytes` ke `102400` untuk mempertahankan batas lama 100 KiB pada hasil yang disimpan. Setelah rollback, hasil yang lebih besar dapat mengakhiri sesinya secara permanen. Hapus pengaturan tersebut saat Anda yakin akan tetap menggunakan 0.20.0 dan server Anda memiliki cukup memori untuk hasil hingga 8 MiB. |
| Agen yang menggunakan “fast mode” (mode cepat) dengan Claude Opus 4.8 atau dengan model apa pun di Amazon Bedrock, Microsoft Foundry, atau model gateway `bedrock-invoke` | Perbarui agen tersebut agar memenuhi [persyaratan untuk mode cepat](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider/feature-support#fast-mode). Jika tidak, agen yang ada berjalan pada kecepatan standar tanpa error, dan Anda tidak dapat menyimpan agen semacam itu atau menimpa model sesi dengan mode cepat. |
| Proxy, firewall dengan aturan path, atau model gateway | Ikuti [Proxy, firewall, dan model gateway](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#proxies) sebelum Anda meningkatkan atau mengubah proxy. Jika tidak, permintaan dapat gagal, dan sesi dapat kehilangan file. |
| `@` setelah host di `ANTHROPIC_BASE_URL` server Anda, endpoint AWS, atau `base_url` profil kredensial | Tulis sebagai `%40`, atau server Anda tidak dimulai. |
| `@` setelah host di `issuer_url` | Dapatkan alamat tanpa `@` dari penyedia identitas Anda, atau server Anda tidak dimulai. |
| `claude-opus-4-6` atau `claude-opus-4-7` melalui model gateway atau Amazon Bedrock | Jika permintaan untuk 128.000 token output ditolak atau dibatasi di sana, atur `max_tokens: 64000` untuk model-model tersebut di bawah `models.settings`. |
| Kubernetes dengan `egress.mode` yang diatur ke `closed` atau `gateway` | [Jalankan sendiri pemeriksaan saat startup](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#test-an-address) dan tutup rute apa pun yang terbuka. Sandbox tidak dimulai jika dapat menjangkau internet melalui IPv6 atau menjangkau DNS tingkat node, seperti NodeLocal DNSCache. |
| Kubernetes dengan image yang dimuat sebelumnya di node | Atur `image.pullPolicy` ke `IfNotPresent` di setiap file values sandbox, atau sandbox tidak dimulai. |
| Docker Compose | Sisakan ruang disk untuk `/workspace` setiap sesi, yang biasanya tetap ada selama 7 hari idle. Untuk mempersingkatnya, atur `CMA_SANDBOX_WORKSPACE_KEEP` di `.env` ke nilai seperti `3d`. |

Jika Anda menjalankan 0.16.0, langsung ke [Menghentikan pekerjaan yang berjalan](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#run-the-upgrade).

### Dari 0.15.0 atau sebelumnya

Rilis setelah 0.15.0 menggunakan nama dan default yang berbeda:

* **`cma-onprem` menjadi `cma-server`:** Perbarui skrip, import, dan peringatan yang menyebutkan sebuah perintah atau paket helper SDK.
* **Di Kubernetes, `helm upgrade` memerlukan `earlierNames`:** Di file values server, atur ke `true` jika Deployment server Anda bernama `cma-onprem` atau `false` jika bernama `cma-server`. Pertahankan untuk peningkatan berikutnya. Dengan `true`, gunakan [nama objek sebelumnya](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#object-names) dalam perintah.

Perubahan lain bergantung pada penyiapan Anda:

| Jika Anda memiliki | Yang harus dilakukan |
| ----- | ----- |
| `inference.attribution` atau `CMA_INFERENCE__ATTRIBUTION` | Hapus, atau server Anda tidak dimulai. Setiap panggilan model ke Claude API [menyertakan ID sesi, agen, dan environment](https://platform.claude.com/docs/id/managed-agents/self-hosted-data-and-access#what-the-server-sends-to-its-inference-provider). |
| Kubernetes dengan `egress.mode: gateway` | [Sebutkan Service server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#gateway-services) di file values sandbox, atau `helm upgrade` gagal. |
| Kubernetes dengan agen yang membiarkan proses tetap berjalan | Atur `sandbox.idleTimeout` ke `30m`, default lama, di setiap file values sandbox. Jika tidak, sandbox yang idle dan prosesnya berakhir setelah sekitar 5 menit. |
| Docker Compose dengan file Compose milik Anda sendiri atau file yang di-mount | Perbarui [path Compose sebelumnya](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#compose-paths), atau stack baru tidak menemukan file Anda. |

Jika Anda menjalankan 0.14.0 atau sebelumnya, perubahan berikut juga berlaku:

* **Server Anda memerlukan kunci enkripsi untuk dimulai:** Atur `CMA_STORE__CREDENTIALS_ENCRYPTION_KEY`, salah satu [pengaturan database](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#database). Jika sebelumnya Anda tidak memiliki kunci enkripsi, kredensial yang tersimpan tidak berfungsi sampai Anda menjalankan `cma-server reseal` setelah peningkatan.
* **Alat web nonaktif secara default:** Jika agen menggunakan `web_search` atau `web_fetch`, [aktifkan alat web](https://platform.claude.com/docs/id/managed-agents/self-hosted/web-tools#turn-on-web-tools). Jika tidak, agen yang menyebutkan salah satu alat tersebut dan membiarkan alat itu aktif tidak dapat memulai sesi. Agen lainnya kehilangan alat tersebut tanpa error.
* **Sesi yang dijeda secara individual di 0.14.0 dapat berjalan lagi:** Untuk mempertahankan sebuah sesi tetap berhenti, [jeda agennya](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent) sebelum Anda meningkatkan. Itu menghentikan semua sesi agen tersebut.
* **Di Kubernetes, `helm upgrade` memerlukan `egress.mode`:** Atur di setiap file values sandbox. Untuk mempertahankan default lama, gunakan `publicInternet` dengan `egress.clusterCIDRs` dan `egress.cmaServer`, seperti di [Melakukan deployment di Kubernetes](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#install-the-stack).
* **Di Docker Compose, port 8400 hanya mendengarkan di `127.0.0.1`:** Untuk melayani klien jarak jauh, pasang proxy TLS di host Docker.

Jika rilis Anda lebih lama dari 0.13.0, ikuti juga `CHANGELOG.md` di arsip 0.13.0.

## Menghentikan pekerjaan yang berjalan

Jendela pemeliharaan Anda dimulai di sini. Hentikan sandbox selagi server Anda masih berjalan, atau sandbox kehilangan file [memory store](https://platform.claude.com/docs/id/managed-agents/memory) yang belum disimpannya.

<Tabs>
  <Tab title="Kubernetes">
    Jika alat seperti Argo CD mengelola deployment Anda, nonaktifkan sinkronisasi otomatisnya, atau alat tersebut dapat membatalkan perubahan Anda dan memulai ulang apa yang Anda hentikan. Biarkan tetap nonaktif hingga semuanya berjalan kembali dan sumber alat tersebut sesuai dengan apa yang Anda deploy.

    Atur `$server` ke nama Deployment server Anda:

    ```bash
    server=$(kubectl -n cma-server get deployment -l anthropic.com/role=server -o jsonpath='{.items[*].metadata.name}')
    echo "$server"
    ```

    Jika output kosong, periksa apakah `kubectl` mengarah ke cluster yang benar.

    Kemudian, biarkan sesi selesai dan hentikan rilis lama:

    1. Hentikan klien Anda agar tidak mengirim pesan. Di terminal kedua yang [mengarah ke server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api#point-your-client-at-your-server), jalankan `ant beta:sessions list --status running` sampai tidak ada sesi yang berjalan. Jika sebuah sesi tidak selesai, [interupsi agen](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#interrupt-the-agent).

    2. Jika Anda menjalankan worker di luar chart sandbox, [hentikan setiap sesinya dengan baik](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-operations#stop-a-session-gracefully). Kirim permintaan tersebut ke server Anda, bukan ke `api.anthropic.com`. Tunggu sampai tidak ada work item yang berstatus `stopping`.

    3. Di terminal pertama Anda, hentikan dispatcher, yang mengelola sandbox, dan akhiri pod sandbox. Ulangi untuk setiap environment, hanya dengan mengubah namespace setelah `-n`:

       ```bash
       kubectl -n cma scale deployment cma-dispatcher --replicas=0
       kubectl -n cma wait --for=delete pod -l anthropic.com/role=dispatcher \
         --field-selector=status.phase=Running --timeout=2m
       kubectl -n cma delete pod -l anthropic.com/role=sandbox
       ```

    4. Hentikan server Anda:

       ```bash
       kubectl -n cma-server scale deployment/$server --replicas=0
       kubectl -n cma-server wait --for=delete pod -l anthropic.com/role=server --timeout=90s
       ```
  </Tab>

  <Tab title="Docker Compose">
    Siapkan terminal tempat Anda menjalankan perintah Compose:

    * Jalankan `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`. Jika tidak, Compose akan meneruskan nilai-nilai variabel tersebut ke server Anda, yang menggunakannya untuk panggilan model.
    * Jika stack Anda menggunakan file Compose tambahan, cantumkan setiap file dalam `COMPOSE_FILE`, termasuk `docker-compose.yml` dan `docker-compose.override.yml` jika ada. Misalnya, jalankan `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`.
    * Jika stack Anda memiliki nama proyek kustom, ekspor nama tersebut sebagai `COMPOSE_PROJECT_NAME`.

    Kemudian, biarkan sesi selesai dan hentikan sandbox:

    1. Hentikan klien Anda agar tidak mengirim pesan. Di terminal kedua yang [mengarah ke server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api#point-your-client-at-your-server), jalankan `ant beta:sessions list --status running` sampai tidak ada sesi yang berjalan. Jika sebuah sesi tidak selesai, [interupsi agen](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#interrupt-the-agent).

    2. Jika Anda menjalankan worker di luar stack, [hentikan setiap sesinya dengan baik](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-operations#stop-a-session-gracefully). Kirim permintaan tersebut ke server Anda, bukan ke `api.anthropic.com`. Tunggu sampai tidak ada work item yang berstatus `stopping`.

    3. Biarkan sandbox yang idle menyimpan file memory store-nya. Tunggu 1 menit lebih lama dari `CMA_SANDBOX_MAX_IDLE` di `.env` lama. Secara default, waktu tunggunya 2 menit.

    4. Di terminal pertama Anda, buka direktori Compose lama dan jalankan `docker compose stop sandbox`. Jika Anda menggunakan egress gateway, tambahkan `cma-egress` ke perintah tersebut.

    Biarkan bagian stack lainnya tetap berjalan, karena pencadangan memerlukan database-nya.
  </Tab>
</Tabs>

## Mencadangkan database

Dump database menyimpan seluruh riwayat sesi dalam bentuk plaintext, sehingga Anda mengenkripsinya dengan kunci cadangan. Jika Anda belum memilikinya, buatlah:

```bash
age-keygen -o cma-backup.agekey
age-keygen -y cma-backup.agekey > cma-backup.agepub
```

Simpan kunci privat, `cma-backup.agekey`, terpisah dari cadangan Anda. Anda tidak dapat memulihkan tanpanya. Simpan kunci publik, `cma-backup.agepub`, di direktori Anda saat ini.

Kemudian, buat cadangan dengan nama file yang belum digunakan, karena `age` menimpa file yang sudah ada.

<Tabs>
  <Tab title="Kubernetes">
    Ambil connection string dari `migrate.database.url` di file values server Anda. Jika itu tidak diatur, gunakan `database.url`. Hilangkan kata sandi apa pun, karena perintah akan memintanya. Arahkan path sertifikat apa pun ke salinan di mesin ini.

    Jalankan perintah-perintah ini dengan nomor rilis lama sebagai pengganti `<old-version>`:

    ```bash
    set -o pipefail
    PGSSLMODE=require pg_dump -d '<connection-string>' -Fc \
      | age -r "$(cat cma-backup.agepub)" -o cma_server-<old-version>.dump.age
    ```
  </Tab>

  <Tab title="Docker Compose">
    Jalankan perintah-perintah ini di direktori Compose lama. Ganti `<old-version>` dengan nomor rilis lama dan biarkan variabel apa adanya:

    ```bash
    set -o pipefail
    docker compose exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' \
      | age -r "$(cat cma-backup.agepub)" -o cma_server-<old-version>.dump.age
    ```
  </Tab>
</Tabs>

Jika Anda melihat error apa pun, cadangan tidak dapat digunakan. Perbaiki penyebabnya dan buat cadangan lagi sebelum Anda melanjutkan. Untuk memastikan bahwa cadangan dapat dimuat, Anda dapat [menguji cadangan](https://platform.claude.com/docs/id/managed-agents/self-hosted/restore-a-backup#test-a-backup).

Jika Anda pernah merotasi kunci enkripsi karena kunci tersebut mungkin telah bocor, [ganti kunci penandatanganan](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#exposed-secrets) sekarang.

## Menjalankan rilis baru

Rilis baru memigrasikan database lalu memulai server Anda.

<Tabs>
  <Tab title="Kubernetes">
    1. Di database Anda, periksa bahwa `pg_stat_activity` tidak menampilkan kueri atau transaksi yang berjalan lama. Keduanya dapat memblokir migrasi.

    2. Dari direktori teratas arsip baru, tingkatkan chart server. Jika database Anda lebih besar dari beberapa gigabyte, tambahkan `--timeout 30m` agar Helm menunggu migrasi.

       Jika Anda menggunakan autoscaling, `helm upgrade` yang biasa tidak akan memulai server yang dihentikan. Untuk memulainya, ikuti dua langkah di [Server dengan autoscaling](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#autoscaling).

       ```bash
       helm upgrade cma-server kubernetes/server/chart --namespace cma-server -f cma-server-values.yaml --wait
       ```

    3. Setelah perintah tersebut berhasil, tingkatkan chart sandbox, yang memulai dispatcher lagi.

       Di GKE 1.36.3-gke.1767000 atau yang lebih baru dengan sandbox di API `v1alpha1`, ikuti [langkah-langkah untuk versi GKE Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#choose-your-path). Di cluster lainnya, jalankan perintah ini untuk setiap environment dengan nama rilis Helm, namespace, dan file values sandbox-nya:

       ```bash
       helm upgrade cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
       ```

    4. Jika Anda menjangkau server melalui `kubectl port-forward`, mulai ulang perintah tersebut.
  </Tab>

  <Tab title="Docker Compose">
    <Warning>
      Jangan tambahkan `-v` ke `docker compose down`. Opsi tersebut menghapus database Anda.
    </Warning>

    Untuk beralih stack, jalankan perintah-perintah ini dengan path lengkap direktori `compose` arsip baru sebagai `<new-directory>`:

    1. Dari direktori Compose lama, periksa bahwa `.env` baru ada dan hentikan stack lama:

       ```bash
       ls "<new-directory>/.env" && docker compose down
       ```

    2. Bangun dan jalankan stack baru. Perintah menunggu sampai server Anda sehat:

       ```bash
       cd "<new-directory>" && docker compose up --build -d
       ```
  </Tab>
</Tabs>

## Memeriksa hasilnya

[Mulai sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api#start-a-session) dan minta agen menjalankan sebuah perintah. Jika perintah berjalan, klien Anda dapat mengirim pesan lagi. Kemudian, selesaikan perubahan apa pun yang harus menunggu peningkatan, seperti mengganti rahasia yang terekspos.

Di Docker Compose, direktori lama dan baru mengontrol stack yang sama, sehingga `docker compose down -v` di direktori mana pun dari keduanya menghapus database Anda.

Jika rilis baru tidak dimulai atau perintah tidak berjalan, [pecahkan masalah peningkatan](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#upgrades). Jika Anda tidak dapat memperbaiki penyebabnya, [lakukan rollback upgrade](https://platform.claude.com/docs/id/managed-agents/self-hosted/roll-back).

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Perbedaan dari layanan yang di-hosting" icon="arrows-left-right" href="https://platform.claude.com/docs/id/managed-agents/self-hosted/differences">
    Lihat fitur mana yang bekerja secara berbeda di server Anda.
  </Card>
</CardGroup>
