---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls
fetched_at: 2026-12-12T02:15:17.858909Z
sha256: f308a679c74fc13e4520fa38c6891482b8f914803d581ddb7bdfed2756877c95
---

---
title: Pembatasan Claude API di sandbox terbatas
url: https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls
description: Periksa apakah Claude API menolak panggilan dari sandbox cloud terbatas Anda, seperti apa tampilan error-nya, dan apa yang harus dilakukan terhadapnya.
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

Misalkan agen Anda menjalankan skrip di sandbox cloud dengan jaringan `limited`, dan skrip tersebut memanggil Messages API dengan kunci dari organisasi Claude kedua milik perusahaan Anda. Panggilan tersebut gagal dengan error 403, meskipun kuncinya valid dan `api.anthropic.com` adalah host yang diizinkan.

Claude API menolak beberapa panggilan yang berasal dari sandbox cloud dengan [jaringan `limited`](https://platform.claude.com/docs/id/managed-agents/environments#networking). Agar panggilan tersebut tetap berfungsi, pindahkan panggilan tersebut keluar dari sandbox. Sebelum 14 Desember 2026, API menerima banyak dari panggilan ini, termasuk yang ada dalam contoh, jadi pindahkan panggilan tersebut sebelum tanggal itu.

## Kapan pembatasan Claude API memengaruhi Anda

Pembatasan Claude API berlaku jika `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) memungkinkan kode di sandbox Anda menjangkau `api.anthropic.com` dan kode tersebut memanggil Claude API. Pembatasan ini penting, misalnya, ketika Anda:

* Menggunakan kunci atau token dari organisasi Claude lain dalam kode sandbox
* Membuat atau memperbarui agen, sesi, environment, atau deployment dari kode sandbox
* Menyimpan kredensial vault atau mengubah memory store dengan panggilan API dari kode sandbox
* Menukarkan kredit fallback dari kode sandbox
* Menjalankan worker self-hosted di dalam sandbox

## Cara kerja pembatasan Claude API

Apakah suatu panggilan gagal bergantung pada apa yang dilakukannya dan organisasi Claude mana yang memiliki kunci API-nya:

* **Organisasi sesi:** Organisasi yang menjalankan sesi, termasuk semua workspace-nya.
* **Organisasi lain:** Organisasi Claude lainnya, termasuk organisasi kedua yang dimiliki perusahaan Anda.

Beberapa panggilan gagal dengan kunci dari organisasi mana pun. Panggilan lainnya gagal ketika organisasi lain memiliki kunci tersebut:

| Contoh panggilan dari sandbox | Kunci dari organisasi sesi | Kunci dari organisasi lain |
| ----- | ----- | ----- |
| Menghapus memory store | Gagal | Gagal |
| Membaca sesi | Tidak terpengaruh | Gagal |

Untuk daftar panggilan, error-nya, dan kapan error tersebut berlaku, lihat [Panggilan Claude API yang gagal dari sandbox terbatas](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/rejected-calls).

## Apa yang akan Anda lihat

Panggilan yang tercantum mengembalikan error 400, 403, atau 404. Panggilan Messages API dalam contoh pembuka mengembalikan error 403 dengan pesan berikut:

```text wrap
Access restricted by network policy. Contact IT Administrator.
```

Untuk mencocokkan pesan lain dengan panggilan dan perbaikannya, gunakan [Memecahkan masalah panggilan Claude API dari sandbox terbatas](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/troubleshooting).

## Apa yang harus dilakukan

<Warning>
  Jangan mengganti kunci organisasi lain dengan kunci API atau token akses dari organisasi sesi. Untuk alasannya, lihat langkah 4 dari [Temukan dan pindahkan panggilan](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/migration#find-and-move-the-calls).
</Warning>

Temukan panggilan yang terpengaruh oleh pembatasan dan pindahkan keluar dari sandbox. [Pindahkan panggilan Claude API keluar dari sandbox terbatas](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/migration) berisi langkah-langkah dan pengganti untuk setiap jenis panggilan.

## Pertimbangan

* **Panggilan yang berfungsi mungkin tetap perlu dipindahkan:** Beberapa error mencapai sandbox secara bertahap, seperti yang dijelaskan dalam [Kapan error berlaku](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/rejected-calls#when-the-errors-apply).
* **Kredensial lain juga dapat gagal:** Token akses Claude API dan kredensial Claude lainnya juga dapat gagal pada panggilan yang tercantum. Untuk setiap jenisnya, lihat [Kredensial selain kunci API](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/rejected-calls#credentials-other-than-api-keys).
* **Memory store yang di-mount tetap berfungsi:** Pembatasan memory store hanya berlaku untuk panggilan Claude API. Untuk hal yang masih dapat dilakukan agen, lihat [Panggilan yang tidak terpengaruh oleh error ini](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/rejected-calls#calls-that-these-errors-do-not-affect).

## Selengkapnya tentang pembatasan Claude API

<CardGroup cols={3}>
  <Card title="Pindahkan panggilan Claude API keluar dari sandbox terbatas" icon="arrow-right" href="https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/migration">
    Temukan panggilan dalam kode sandbox Anda dan pindahkan
  </Card>

  <Card title="Memecahkan masalah panggilan Claude API dari sandbox terbatas" icon="wrench" href="https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/troubleshooting">
    Cocokkan error dengan penyebab dan perbaikannya
  </Card>

  <Card title="Panggilan Claude API yang gagal dari sandbox terbatas" icon="list" href="https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/rejected-calls">
    Cari panggilan yang gagal, error-nya, dan kapan error tersebut berlaku
  </Card>
</CardGroup>
