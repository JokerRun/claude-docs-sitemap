---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/differences
fetched_at: 2026-12-25T02:12:23.857902Z
sha256: 5fffebd4b5727e053a8a9bdaf1b682e73bf81fede5ec6f045fc1492cdc1b658e
---

---
title: Perbedaan dari layanan yang di-hosting
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/differences
description: Lihat fitur mana yang hanya dimiliki Claude Managed Agents yang di-host sendiri, fitur layanan yang di-hosting mana yang tidak dimilikinya, mana yang berperilaku berbeda, dan mana yang memerlukan pengaturan server terlebih dahulu.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Server Claude Managed Agents yang di-host sendiri menggunakan rute, aliran event, dan format error yang sama dengan [layanan yang di-hosting](https://platform.claude.com/docs/id/managed-agents/overview), sehingga SDK berfungsi dengan keduanya. Sebelum Anda memindahkan aplikasi ke server Anda, periksa aplikasi tersebut terhadap perbedaan-perbedaan utama berikut.

Fitur seperti alat web dan mode cepat juga [bergantung pada penyedia inferensi Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider/feature-support).

## Fitur yang tidak tersedia

| Fitur | Di server Anda | Apa yang dilakukan sebagai gantinya |
| ----- | ----- | ----- |
| [Environment cloud](https://platform.claude.com/docs/id/managed-agents/environments) | Membuatnya mengembalikan error `400`. | Buat environment `self_hosted` dan [deploy worker](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-workers) untuknya. |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) dan API lain di luar Managed Agents | Permintaan mengembalikan error `404`. | Gunakan klien SDK kedua yang memanggil Claude API atau penyedia inferensi Anda. |
| [Notifikasi webhook](https://platform.claude.com/docs/id/managed-agents/webhooks) | Tidak ada webhook yang dikirim. | Ikuti sesi melalui [aliran event](https://platform.claude.com/docs/id/managed-agents/events-and-streaming) dan biarkan worker melakukan polling untuk pekerjaan. |
| [Outcome sesi](https://platform.claude.com/docs/id/managed-agents/define-outcomes) | Mendefinisikannya mengembalikan error `400`. | Jelaskan tugas dalam event `user.message`. |
| [Skill bawaan](https://platform.claude.com/docs/id/managed-agents/skills) (`docx`, `pdf`, `pptx`, dan `xlsx`) | Agen yang menyebutkan salah satunya ditolak. | Unggah [sumber skill tersebut](https://github.com/anthropics/skills) sebagai [skill kustom](https://platform.claude.com/docs/id/managed-agents/skills#create-a-custom-skill). |
| [Workload authorization grant](https://platform.claude.com/docs/id/managed-agents/workload-authorization-grants) yang ditandatangani Anthropic | Server Anda adalah issuer token-nya sendiri. | Minta server Anda [menandatangani token untuk setiap agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#agent-identity). |
| [Dreams](https://platform.claude.com/docs/id/managed-agents/dreams) | Permintaan mengembalikan error `404`. | Hapus panggilan ini dari klien Anda. |

## Fitur yang memerlukan pengaturan server

Fitur-fitur ini nonaktif setelah Anda menginstal server. Siapkan fitur yang digunakan aplikasi Anda sebelum Anda membuat agen-agennya.

| Fitur | Sampai Anda menyiapkannya |
| ----- | ----- |
| [Server MCP](https://platform.claude.com/docs/id/managed-agents/self-hosted/mcp-servers) | Anda tidak dapat menyimpan agen yang menyebutkan server MCP. |
| [Repositori Git](https://platform.claude.com/docs/id/managed-agents/self-hosted/git-repositories) | Anda tidak dapat membuat sesi dengan resource `github_repository`. |
| [Alat web](https://platform.claude.com/docs/id/managed-agents/self-hosted/web-tools) | Agen dengan toolset default berjalan tanpa alat web, dan Anda tidak mendapatkan error. Anda tidak dapat menyimpan agen yang menyebutkan alat web dan membiarkan alat tersebut tetap aktif. |
| [Kredensial variabel lingkungan](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#environment-variable-credentials) | Anda tidak dapat membuat kredensial `environment_variable`. |
| [Files API](https://platform.claude.com/docs/id/managed-agents/self-hosted/files) | Anda tidak dapat mengunggah file. Bahkan setelah penyiapan, klien tidak dapat mengunduh unggahan, dan [worker yang Anda mulai sendiri tidak mendapatkan file](https://platform.claude.com/docs/id/managed-agents/self-hosted/files#what-works). Di Kubernetes, sandbox hanya mendapatkan file setelah Anda juga [mengaktifkan penyalinan](https://platform.claude.com/docs/id/managed-agents/self-hosted/files#copy-on-kubernetes). |

## Fitur yang berperilaku berbeda

### Resource dan worker

Server Anda memiliki database dan worker sendiri:

* **Server Anda dimulai dalam keadaan kosong:** Anda tidak dapat mengimpor resource atau sesi sebelumnya dari layanan yang di-hosting. Buat kembali agen, skill, kredensial vault, dan memory store Anda, lalu perbarui ID di klien Anda.
* **Resource tidak muncul di Claude Console:** Lihat resource tersebut di [konsol di server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/console).
* **Worker yang sudah ada perlu dikonfigurasi ulang:** Jika Anda sudah menjalankan sandbox yang di-host sendiri dengan layanan yang di-hosting, Anda dapat [mengarahkan worker yang sama ke server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api#move-workers-from-the-hosted-service).
* **Sesi dimulai bahkan tanpa worker:** [Sesi terhenti](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#session-stalls) tanpa error pada panggilan pertama yang memerlukan worker, jadi pastikan ada satu worker yang melakukan polling pada setiap environment. Alat MCP dan alat web tidak memerlukan worker.

### Sesi dan event

Periksa kode yang mengirim event dan memantau sesi terhadap perbedaan-perbedaan berikut:

* **Setiap konfirmasi alat memerlukan permintaannya sendiri:** Server Anda mengembalikan error `400` jika Anda mengirim event `user.tool_confirmation` bersama konfirmasi lain, pesan, atau hasil alat. Batasan ini tidak berlaku untuk sesi dengan alat async.
* **Sesi tetap `running` selama percobaan ulang:** Status `rescheduling` tidak pernah muncul, sehingga memfilter berdasarkan status tersebut tidak mengembalikan apa pun. Sebagai gantinya, perhatikan event `session.error` yang `retry_status` (java, php: `retryStatus`; csharp, go: `RetryStatus`)-nya memiliki jenis `retrying`.
* **Agen dapat dijeda:** Selama [agen dijeda](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent), `status` (csharp, go: `Status`) dari sesi-sesinya yang masih terbuka berupa objek, bukan string. Sesi baru, pesan, dan konfirmasi alat mengembalikan error `400`.
* **Permintaan daftar dapat mengalami timeout di bawah beban:** Server Anda menahan permintaan hingga 60 detik lalu mengembalikan error `529`. Coba lagi setelah waktu yang tertera di header `retry-after-ms`. Untuk mengurangi beban, minta halaman yang lebih kecil atau kirim lebih sedikit permintaan sekaligus.
* **Metadata sesi yang diteruskan tidak dapat diubah:** Jika server Anda meneruskan kunci metadata untuk mendapatkan [token gateway berumur pendek](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#short-lived-gateway-tokens), atur kunci-kunci tersebut saat Anda membuat sesi. Pembaruan yang menambah, mengubah, atau menghapus salah satunya mengembalikan error `400`.

### Anggaran sesi

[“Session budgets” (anggaran sesi)](https://platform.claude.com/docs/id/managed-agents/budgets) menggunakan harga server Anda, yang secara default mengikuti daftar harga Anthropic pada saat rilis Anda. Untuk menghitung waktu berjalan atau menggunakan anggaran dengan ID model Anda sendiri, [tetapkan harga Anda sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#prices).

### Pesan dan hasil alat

Gambar, dokumen, dan hasil alat yang panjang berfungsi secara berbeda dengan cara-cara berikut:

* **Gambar dan dokumen yang dikirim melalui URL mungkin tidak dimuat:** Sumber `url` dalam pesan pengguna dimuat jika server Anda memanggil Claude API tanpa gateway model. Jika tidak, model hanya mendapatkan URL-nya. Gunakan sumber `base64` atau, untuk dokumen, sumber `text`.
* **Pengaturan web dan MCP di server Anda tidak mencakup gambar dan dokumen yang dikirim melalui URL:** Claude API dapat memuatnya dari situs mana pun, bahkan saat alat web nonaktif. URL dapat membawa data ke situs yang disebutkannya. Periksa URL dalam pesan dari sumber yang tidak tepercaya sebelum Anda mengirimkannya ke sesi. Admin organisasi juga dapat [menonaktifkan gambar dan PDF melalui URL](https://platform.claude.com/docs/id/build-with-claude/vision#turn-off-images-and-pdfs-by-url) di Claude Console. Lakukan ini di organisasi tempat kunci API pengembang server Anda berada. Pengaturan ini berlaku untuk setiap aplikasi di organisasi tersebut.
* **Worker tidak dapat mengembalikan gambar atau dokumen melalui URL:** Server Anda mengembalikan error `400` untuk hasil alat dari worker yang memiliki sumber `url`.
* **Teks panjang dalam hasil alat kustom dipotong tanpa peringatan:** Kembalikan hanya apa yang dibutuhkan agen.
* **Dokumen dan hasil pencarian yang besar dapat mengakhiri sesi:** Jaga agar ukurannya cukup kecil untuk muat dalam “context window” (jendela konteks) model.
* **Hasil alat MCP yang besar ditolak:** Di atas [batas 8 MiB](https://platform.claude.com/docs/id/managed-agents/self-hosted/mcp-servers#considerations), model membaca error sebagai ganti hasilnya.

### Kredensial vault

Di layanan yang di-hosting, [mengarsipkan vault atau kredensial](https://platform.claude.com/docs/id/managed-agents/vaults#other-operations) akan membersihkan rahasianya. Di server Anda, rahasia dapat tetap tersimpan dalam kasus-kasus berikut:

* **Anda menggunakan [pengelola rahasia](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#secret-manager), dan penghapusan di sana gagal:** Permintaan untuk mengarsipkan atau menghapus tetap berhasil. Periksa log server Anda untuk penghapusan yang gagal beserta ID kredensialnya, lalu hapus sendiri rahasia tersebut.
* **Pengelola rahasia Anda menyimpan rahasia yang dihapus:** Di AWS Secrets Manager dan Azure Key Vault, Anda dapat memulihkan rahasia yang dihapus hingga periode pemulihannya berakhir.

### Fitur agen

Periksa perbedaan untuk setiap fitur yang digunakan agen Anda:

* **Worker Anda menyinkronkan memory store:** Siapkan worker seperti yang Anda lakukan untuk [memory store di sandbox self-hosted](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-memory).
* **Beberapa koneksi MCP yang gagal tidak dicoba ulang:** Anda mungkin memerlukan sesi baru untuk [mendapatkan kembali alat MCP yang hilang](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#mcp-tools-missing).
* **Pembaruan token OAuth memerlukan host yang diizinkan:** [Izinkan host endpoint token](https://platform.claude.com/docs/id/managed-agents/self-hosted/mcp-servers#oauth), atau agen kehilangan akses saat token-nya kedaluwarsa.
* **Alur kerja dinamis menjalankan skrip agen di dalam server Anda:** Fitur beta ini aktif secara default, jadi putuskan apakah akan [membiarkan alur kerja dinamis tetap aktif](https://platform.claude.com/docs/id/managed-agents/self-hosted/dynamic-workflows).
* **Deployment terjadwal memiliki batasan tambahan:** Periksa [apa yang dapat digunakan oleh deployment terjadwal](https://platform.claude.com/docs/id/managed-agents/self-hosted/scheduled-deployments#create) dan kapan [run terlambat atau dilewati](https://platform.claude.com/docs/id/managed-agents/self-hosted/scheduled-deployments#late-and-skipped-runs).
* **Agen memanggil alat async secara langsung:** Di server Anda, agen dengan [alat async](https://platform.claude.com/docs/id/managed-agents/async-tools) melakukan setiap panggilan sendiri alih-alih menulis skrip. Dengan gateway model atau Amazon Bedrock di AWS GovCloud, buat sesi tanpa alat async.

## Fitur yang hanya dimiliki server Anda

| Fitur opsional | Apa yang dapat Anda lakukan |
| ----- | ----- |
| [Pilihan penyedia inferensi](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider) | Kirim panggilan model ke Claude API, penyedia cloud, atau gateway model Anda sendiri. |
| [Single sign-on](https://platform.claude.com/docs/id/managed-agents/self-hosted/configure#single-sign-on) | Terima token dari penyedia identitas OpenID Connect Anda dan berikan peran berdasarkan grup. Kunci API server tetap berfungsi. |
| [Pengelola rahasia](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#secret-manager) | Simpan rahasia dari kredensial vault baru di pengelola rahasia Anda sendiri sebagai pengganti database. |
| [Token agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#agent-identity) | Kirim token bertanda tangan berumur pendek bersama panggilan MCP agen agar penerima dapat memverifikasi agen mana yang memanggil. |

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Memanggil API pada server yang di-host sendiri" icon="code-brackets" href="https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api">
    Arahkan klien Anda ke server Anda dan mulai sesi.
  </Card>
</CardGroup>
