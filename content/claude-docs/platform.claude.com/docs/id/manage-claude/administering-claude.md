---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/administering-claude
fetched_at: 2026-12-09T02:13:11.405175Z
sha256: da08363b47e55dbbbc90999247929b776b964a7bf47b05faa781d4f607a2938e
---

---
title: Mengelola Claude
url: https://platform.claude.com/docs/id/manage-claude/administering-claude
description: Ketahui jenis organisasi Claude yang Anda miliki, bagaimana bagian-bagiannya saling terhubung, dan dari mana harus mulai mengelolanya.
---

Halaman admin ditujukan bagi orang-orang yang mengelola Claude untuk sebuah perusahaan atau tim. Organisasi Claude Console digunakan untuk membangun dengan Claude API, dan organisasi Claude Enterprise digunakan untuk memakai aplikasi Claude seperti claude.ai. Halaman-halaman ini membahas siapa yang dapat menggunakan organisasi Anda, apa yang dapat dilakukan setiap anggota, berapa yang dibelanjakan organisasi, dan apa yang terjadi pada datanya. Halaman ini menunjukkan bagaimana sebuah organisasi disusun dan dari mana harus memulai. Untuk menulis kode yang memanggil Claude, lihat [Memulai dengan Claude](https://platform.claude.com/docs/id/get-started).

## Organisasi mana yang Anda miliki

Halaman mana yang berlaku bagi Anda bergantung pada jenis organisasi yang Anda miliki:

* **Organisasi Claude Console:** Anda mengelolanya di [Claude Console](https://platform.claude.com/settings/organization).
* **Organisasi Claude Enterprise:** Anda mengelolanya dari [Pengaturan organisasi](https://claude.ai/admin-settings) di claude.ai.

Perusahaan dengan Claude Enterprise biasanya juga memiliki “parent organization” (**organisasi induk**). Organisasi induk ini menaungi “linked organizations” (organisasi tertaut), yang dapat berupa organisasi Claude Console atau Claude Enterprise. “Single sign-on” (masuk tunggal) disiapkan pada organisasi induk untuk semuanya. Beberapa fitur, seperti Compliance API, diaktifkan satu kali untuk organisasi induk dan berlaku untuk setiap organisasi tertaut. Organisasi Claude Console juga dapat berdiri sendiri, tanpa organisasi induk.

![Dengan Claude Enterprise, sebuah organisasi induk menaungi organisasi tertaut. Sebuah organisasi Claude Console menaungi workspace.](https://platform.claude.com/docs/id/images/admin-organization-structure.svg)

Kotak terluar adalah organisasi induk, yang disertakan dengan Claude Enterprise dan merupakan tempat masuk tunggal disiapkan. Kotak ini menaungi dua kotak: organisasi Claude Enterprise, dengan anggota, chat, proyek, dan file, serta organisasi Claude Console, dengan anggota, akun layanan, dan kunci API pengembang. Organisasi Claude Console menaungi dua kotak lagi: workspace default, dengan file, batch, dan batas, serta workspace lainnya, dengan anggota, file, batch, dan batas.

Pada platform cloud, kontrol akses akun cloud Anda, seperti “identity and access management” (manajemen identitas dan akses), atau IAM, menentukan siapa yang dapat menggunakan Claude. Lihat halaman platform Anda, yang tercantum di bagian [Claude API dibandingkan platform cloud](https://platform.claude.com/docs/id/api/overview#claude-api-vs-cloud-platforms) pada halaman ikhtisar API.

## Di organisasi Claude Console

* **Anggota dan peran:** Setiap anggota memiliki satu peran organisasi, seperti admin atau pengembang, dan satu peran di setiap workspace yang dapat mereka gunakan. Lihat bagian [Peran dan izin organisasi](https://platform.claude.com/docs/id/manage-claude/admin-api#organization-roles-and-permissions) di halaman Admin API serta [Peran dan izin workspace](https://platform.claude.com/docs/id/manage-claude/workspaces#workspace-roles-and-permissions).
* **Workspace:** “Workspace” (ruang kerja) default tersedia di setiap organisasi. Anda dapat menambahkan lebih banyak, misalnya satu untuk setiap tim atau lingkungan. Workspace yang Anda tambahkan dapat memiliki anggotanya sendiri serta batas pengeluaran dan batas laju sendiri. Setiap permintaan ke Claude berjalan di satu workspace, dan file serta batch yang dibuat oleh permintaan tersebut tetap berada di sana.
* **Kunci:** [Kunci API pengembang](https://platform.claude.com/docs/id/manage-claude/api-keys) memanggil Claude di satu atau beberapa workspace. Kunci Admin API Console mengelola seluruh organisasi, dan hanya admin yang dapat membuatnya. Lihat [Kunci dan token Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api-keys).
* **Akun layanan:** “Service account” (akun layanan) adalah identitas untuk sebuah program, bukan untuk seseorang. Kode yang menggunakan Workload Identity Federation atau kunci akun layanan bertindak sebagai akun layanan. Lihat bagian [Akun layanan](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#service-accounts) di halaman Workload Identity Federation.
* **Penggunaan dan biaya:** [Halaman Penggunaan](https://platform.claude.com/spending/api-usage) dan [halaman Biaya](https://platform.claude.com/spending/cost) di Claude Console menunjukkan apa yang digunakan dan dibelanjakan organisasi.
* **Kepatuhan:** Kunci Admin API Console yang dibuat setelah [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) diaktifkan dapat membaca catatan aktivitas melalui API tersebut. Lihat [Mengkueri Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed).
* **Data:** [Residensi data](https://platform.claude.com/docs/id/manage-claude/data-residency) menentukan di mana inferensi berjalan dan di mana data disimpan. Lihat [API dan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention) untuk mengetahui berapa lama Anthropic menyimpan data, termasuk “zero data retention” (retensi data nol).

Untuk menyiapkan organisasi Claude Console secara manual, mulailah dengan [Workspace](https://platform.claude.com/docs/id/manage-claude/workspaces). Untuk memilih cara kode Anda memanggil Claude, lihat [Autentikasi](https://platform.claude.com/docs/id/manage-claude/authentication).

## Di organisasi Claude Enterprise

* **Anggota dan peran:** Setiap anggota memiliki satu peran organisasi Claude Enterprise, seperti pemilik utama, pemilik organisasi, atau pengguna. Grup, yang menghubungkan anggota dengan peran kustom, dimiliki oleh organisasi induk. Lihat bagian [Peran organisasi](https://platform.claude.com/docs/id/manage-claude/user-management#organization-roles) dan [Grup dan peran](https://platform.claude.com/docs/id/manage-claude/user-management#groups-and-roles) di halaman Manajemen pengguna.
* **Penggunaan:** [Dasbor Analitik](https://claude.ai/analytics) di claude.ai menunjukkan bagaimana orang menggunakan Claude.
* **Kepatuhan:** [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api) membaca catatan untuk audit.
* **Kunci:** Kunci Admin API Enterprise mengelola organisasi melalui API yang tercakup dalam cakupannya. Lihat [Membuat kunci untuk organisasi Claude Enterprise](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization).

Untuk menyiapkan organisasi Claude Enterprise, mulailah di [Pengaturan organisasi](https://claude.ai/admin-settings) miliknya di claude.ai.

## Mengelola organisasi Anda dari kode

Pertama, dapatkan kredensial, lalu gunakan API yang sesuai untuk tugas tersebut:

<CardGroup cols={2}>
  <Card title="Kunci dan token Admin API" icon="key" href="https://platform.claude.com/docs/id/manage-claude/admin-api-keys">
    Dapatkan kredensial yang digunakan program untuk mengelola kedua jenis organisasi.
  </Card>

  <Card title="Usage and Cost Analytics API" icon="chart" href="https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api">
    Laporkan penggunaan token dan biaya untuk kedua jenis organisasi.
  </Card>

  <Card title="Admin API" icon="settings" href="https://platform.claude.com/docs/id/manage-claude/admin-api">
    Kelola anggota, workspace, dan kunci API pengembang organisasi Claude Console.
  </Card>

  <Card title="Manajemen pengguna" icon="building" href="https://platform.claude.com/docs/id/manage-claude/user-management">
    Kelola anggota dan grup organisasi Claude Enterprise dengan Admin API.
  </Card>

  <Card title="Analytics API" icon="gauge" href="https://platform.claude.com/docs/id/manage-claude/analytics-api">
    Laporkan penggunaan Claude Code atau bagaimana orang menggunakan Claude di Claude Enterprise.
  </Card>

  <Card title="Compliance API" icon="shield" href="https://platform.claude.com/docs/id/manage-claude/compliance-api">
    Baca catatan aktivitas. Di Claude Enterprise, baca juga chat dan file.
  </Card>
</CardGroup>
