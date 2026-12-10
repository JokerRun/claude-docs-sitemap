---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/async-tools
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: b96e5c9afebe4bab59a8ff08b96c62b1ec069247e0ca82c0197782e12ac52648
---

---
title: Alat asinkron di Claude Managed Agents
url: https://platform.claude.com/docs/id/managed-agents/async-tools
description: Biarkan agen terus bekerja dan menanggapi pesan Anda selama panggilan alatnya berjalan.
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
  zdr:
    eligibility: not-eligible
    note: Tidak memiliki kelayakan ZDR, kecuali untuk Managed Agents yang di-host sendiri di bawah Legacy ZDR. Sesi adalah sumber daya stateful; transkrip tetap tersimpan hingga Anda menghapusnya.
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-opus-4-8
  supportedPlatforms:
    Claude API: beta
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
---

Misalkan agen Anda memulai deploy yang memakan waktu beberapa menit, dan Anda ingin agen tersebut menyusun catatan rilis selagi deploy berjalan. Secara default, agen tidak dapat menjawab Anda atau melakukan hal lain sampai deploy berakhir.

Dengan “async tools” (alat asinkron), agen dapat terus bekerja dan menanggapi pesan Anda selama panggilan alatnya berjalan. Anda mengaktifkan alat asinkron untuk satu sesi saat Anda membuatnya. Jika semua panggilan alat agen Anda singkat, sesi tanpa alat asinkron lebih sederhana. Jika Anda menjalankan loop alat Anda sendiri, lihat [alat asinkron di Messages API](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools) sebagai gantinya.

Klien Anda harus menjawab setiap panggilan alat yang menunggu Anda saat event-nya tiba. Anda mungkin perlu [memperbarui klien yang sudah ada](https://platform.claude.com/docs/id/managed-agents/async-tools-run#update-an-existing-client). Baca [Menggunakan alat asinkron dengan aman](https://platform.claude.com/docs/id/managed-agents/async-tools-safety) sebelum Anda membangun. Hal itu paling penting jika sebuah alat melakukan langkah berisiko, seperti deploy atau pembayaran.

## Cara kerja alat asinkron

Panggilan alat biasa menahan agen sampai hasilnya tiba. Dengan alat asinkron, skriplah yang menunggu hasil tersebut, sehingga percakapan terus berlanjut selama alat berjalan.

![Agen memulai skrip yang memanggil alat lambat, dan terus menjawab aplikasi Anda sampai skrip memberikan output-nya.](https://platform.claude.com/docs/id/images/async-tools-session.svg)

Diagram urutan. Aplikasi Anda memberi agen sebuah tugas. Agen memulai skrip, dan skrip memanggil alat lambat yang berjalan selama beberapa menit. Sementara itu, percakapan terus berlanjut: aplikasi Anda mengirim pesan lain, dan agen membalas. Kemudian alat mengembalikan hasilnya ke skrip, skrip memberikan output-nya ke agen, dan agen menjawab aplikasi Anda.

Dalam sesi dengan alat asinkron, agen tidak dapat memanggil alat bawaan, alat MCP, dan alat kustomnya secara langsung. Agen menulis **scripts** (skrip) pendek yang memanggil alat-alat tersebut, dan server Anthropic menjalankan skrip tersebut. Hasil sebuah alat dikirim ke skrip yang melakukan panggilan, dan agen membaca output skrip tersebut. Panggilan ke ketiga jenis alat tersebut dapat berjalan selagi agen melanjutkan pekerjaannya.

Agen menunggu sampai sebuah skrip memberikan output, sebuah skrip berakhir, atau sebuah pesan tiba. Setelah itu agen dapat merespons, memulai lebih banyak skrip, atau menunggu lagi. Setiap panggilan tetap memiliki [batas waktunya](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#how-scripts-run), kecuali panggilan yang berjalan sebagai [MCP Tasks](https://platform.claude.com/docs/id/managed-agents/async-tools-features#mcp-tasks).

Panggilan yang berjalan memancarkan jenis event yang sama seperti pada sesi lainnya, dan tidak ada event yang menampilkan skrip atau output-nya. Urutannya berubah, karena event dari pekerjaan lain agen dapat datang di antara sebuah panggilan dan hasilnya.

### Istilah

Halaman-halaman alat asinkron menggunakan istilah-istilah berikut untuk status pekerjaan:

* Sebuah panggilan **menunggu Anda** selama panggilan tersebut memerlukan konfirmasi atau hasil dari aplikasi Anda atau, dalam [sandbox yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes), dari worker Anda.
* Sebuah panggilan **terbuka** sampai panggilan tersebut memiliki hasil.
* Sebuah skrip **terbuka** sampai server mengakhirinya atau sampai kodenya selesai dan tidak ada panggilannya yang terbuka.
* Sebuah **penghentian** menghentikan agen dan biasanya membiarkan skripnya tetap terbuka. Anggaran, penolakan, dan banyak error menyebabkan penghentian.

## Pilih jalur Anda

* [Menjalankan sesi dengan alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools-run): Anda ingin mengaktifkan alat asinkron dan menjawab panggilan alat, di klien baru atau klien yang sudah ada.
* [Membangun klien untuk alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools-tutorial): Anda ingin belajar dengan membangun satu program lengkap.
* [Menggunakan alat asinkron dengan aman](https://platform.claude.com/docs/id/managed-agents/async-tools-safety): Agen Anda melakukan langkah berisiko, atau Anda mengandalkan persetujuan.
* [Mengelola sesi dengan alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools-manage): Klien Anda sudah berfungsi, dan Anda ingin mengirim pesan selagi panggilan berjalan, mengakhiri pekerjaan lebih awal, atau menyambung ulang.
* [Alat asinkron dengan fitur sesi lainnya](https://platform.claude.com/docs/id/managed-agents/async-tools-features): Anda menggunakan fitur lain, seperti subagen, outcome, atau deployment terjadwal.
* [Aturan skrip dan thread untuk alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools-rules): Anda memerlukan aturan yang tepat, seperti batas waktu sebuah panggilan, kapan thread menjadi idle, atau apa yang terjadi pada skrip ketika agen berhenti.
* [Error dalam sesi dengan alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools-errors): Sebuah permintaan gagal, atau sesi melaporkan error.

## Ketersediaan

Alat asinkron di Claude Managed Agents dalam versi beta di model tertentu.

### Dukungan API

#### [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)

* Ketersediaan: Tersedia
* Penggunaan: Atur `async_tools` ke `{"type": "enabled"}` saat Anda membuat sesi.

| Status | Platform cloud | Model |
| ----- | ----- | ----- |
| Beta | Claude API, [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed) | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/id/models/mythos-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview) |
| Beta | [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws) | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview) |

### Header beta yang diperlukan

[Ikhtisar header beta](https://platform.claude.com/docs/id/api/beta-headers)

Header beta memungkinkan Anda mengakses fitur eksperimental dan kemampuan model baru sebelum menjadi bagian dari API standar.

* `managed-agents-2026-04-01`

### Penanganan data

[Ikhtisar penanganan data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility)

| Item | Retensi data nol | HIPAA |
| ----- | ----- | ----- |
| Status | Tidak layak | Tidak layak |
| Detail | Tidak memiliki kelayakan ZDR, kecuali untuk Managed Agents yang di-host sendiri di bawah Legacy ZDR. Sesi adalah sumber daya stateful; transkrip tetap tersimpan hingga Anda menghapusnya. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/managed-agents/self-hosted-data-and-access#how-long-data-is-kept) | Tidak memiliki kelayakan HIPAA. Berlaku untuk semua subfitur Managed Agents. |

Endpoint yang berlaku:

* `/v1/agents`
* `/v1/sessions`
* `/v1/environments`
