---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/migration
fetched_at: 2026-12-12T02:15:17.858909Z
sha256: ef71f3dfcef18604f18d14c4a55ddd159e11cad121a6f2c038c232836eed652c
---

---
title: Pindahkan panggilan Claude API keluar dari sandbox terbatas
url: https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/migration
description: Temukan kunci dan panggilan Claude API di sandbox cloud terbatas Anda, pindahkan panggilan tersebut keluar, dan hapus kunci milik organisasi lain.
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

## Siapa yang perlu bermigrasi

Ikuti langkah-langkah ini jika kode di sandbox cloud `limited` Anda memanggil Claude API, yang menolak sebagian panggilan tersebut. Sebelum 14 Desember 2026, Claude API menerima banyak [Panggilan Claude API yang gagal dari sandbox terbatas](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/rejected-calls), jadi pindahkan panggilan tersebut sebelum tanggal itu.

Sertakan token akses Claude API dan kredensial Claude lainnya saat Anda mengikuti langkah-langkah ini. [Kredensial selain kunci API](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/rejected-calls#credentials-other-than-api-keys) juga dapat gagal pada panggilan yang tercantum.

## Temukan dan pindahkan panggilan

<Steps>
  <Step title="Temukan kunci dan kode yang menggunakannya">
    Telusuri file, repositori, prompt agen, dan deployment yang digunakan sesi Anda:

    | Kredensial | Cari |
    | ----- | ----- |
    | Kunci API dan token routine Claude Code | `ANTHROPIC_API_KEY`, `sk-ant-`, `claude_code/routines` |
    | Token akses Claude API | `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_PROFILE`, `fdrl_` |
    | Kredensial worker self-hosted | `ANTHROPIC_ENVIRONMENT_KEY`, `ANTHROPIC_WORK_SECRET` |

    Untuk lokasi SDK membaca token akses, lihat [Prioritas kredensial](https://platform.claude.com/docs/id/manage-claude/wif-reference#credential-precedence).

    Selain itu, periksa [kredensial vault](https://platform.claude.com/docs/id/managed-agents/vaults) Anda untuk kunci API dari organisasi Claude mana pun. Kemudian, temukan kode yang memanggil Claude API dari sandbox dengan setiap kunci.
  </Step>

  <Step title="Periksa organisasi mana yang memiliki setiap kunci">
    <Warning>
      Jangan menguji token yang dikirim kode Anda ke URL `/v1/claude_code/routines/`. Itu adalah token routine Claude Code, dan permintaan yang valid akan memulai sebuah run.
    </Warning>

    Temukan ID organisasi yang memiliki setiap kunci:

    * **Token routine:** Token ini milik organisasi claude.ai yang memiliki routine tersebut. Beralihlah ke organisasi tersebut dan temukan **Organization ID** di [claude.ai > Settings > Account](https://claude.ai/settings/account), atau tanyakan kepada pemilik routine.
    * **Kunci lainnya:** Panggil Claude API dari luar sandbox dan baca [header respons](https://platform.claude.com/docs/id/api/overview#response-headers) `anthropic-organization-id`.

    Di Claude Console, temukan **Organization ID** dari organisasi sesi, yaitu organisasi yang menjalankan sesi, di [Pengaturan organisasi](https://platform.claude.com/settings/organization). Jika kedua nilai berbeda, kunci tersebut dimiliki oleh organisasi lain.
  </Step>

  <Step title="Buat daftar panggilan yang akan dipindahkan">
    Sertakan panggilan berikut dari sandbox, meskipun panggilan tersebut masih berfungsi:

    * Setiap panggilan yang menggunakan kunci organisasi lain
    * Setiap panggilan di [Panggilan yang gagal dengan kunci dari organisasi mana pun](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/rejected-calls#calls-that-fail-with-a-key-from-any-organization)
  </Step>

  <Step title="Pindahkan panggilan keluar dari sandbox">
    <Warning>
      Jangan mengganti kunci organisasi lain dengan kunci API atau token akses dari organisasi sesi. Pengaturan alat, persetujuan, dan anggaran agen tidak berlaku untuk panggilan yang dibuat kode sandbox dengan kredensial semacam itu.
    </Warning>

    Cara Anda mengganti panggilan bergantung pada fungsinya:

    * **Panggilan yang hasilnya dibutuhkan agen selama sesi:** Lakukan panggilan tersebut dari [alat kustom](https://platform.claude.com/docs/id/managed-agents/tools#custom-tools) yang sempit yang dijalankan aplikasi Anda dan yang inputnya diperiksa oleh aplikasi Anda. Untuk informasi lebih lanjut tentang alat semacam itu, lihat bagian [Jauhkan input tidak tepercaya dari alat yang kuat](https://platform.claude.com/docs/id/managed-agents/secure-deployment#keep-untrusted-input-away-from-powerful-tools) di panduan keamanan.
    * **Panggilan yang meneruskan pekerjaan antar agen:** Anda dapat menggunakan [orkestrasi multiagen](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#how-it-works) sebagai gantinya jika agen dapat berjalan di organisasi sesi dan dapat dengan aman berbagi satu sandbox, file-nya, dan kredensial vault-nya. Jika tidak, gunakan opsi lain dalam daftar ini.
    * **Panggilan dari worker self-hosted:** Jalankan [worker self-hosted](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-workers) di infrastruktur Anda sendiri.
    * **Semua panggilan lainnya, termasuk panggilan yang menyimpan kredensial vault:** Lakukan panggilan tersebut dari mesin, CI, atau server Anda sendiri. Dari sandbox, jangan mengarsipkan atau menghapus vault atau kredensial vault untuk menggantinya. Jika panggilan tersebut berhasil, kredensial vault lama tidak dapat digunakan lagi, meskipun panggilan yang menyimpan penggantinya gagal.
  </Step>

  <Step title="Hapus kunci milik organisasi lain">
    Dari tempat-tempat yang Anda periksa di langkah 1, hapus setiap kunci API yang dimiliki organisasi lain.
  </Step>

  <Step title="Periksa hasilnya">
    Ulangi pencarian dari langkah 1. Pastikan tidak ada kode sandbox yang melakukan panggilan dari daftar Anda dan tidak ada kunci API organisasi lain yang tersisa.
  </Step>
</Steps>

## Hapus kunci milik organisasi sesi

Langkah-langkah di atas membiarkan kunci dari organisasi sesi tetap di tempatnya. Sebagai pekerjaan terpisah, pindahkan panggilan yang tersisa keluar dan hapus juga kunci-kunci ini, meskipun kunci tersebut berada di vault. Untuk alasannya, lihat bagian [Simpan kredensial di vault](https://platform.claude.com/docs/id/managed-agents/secure-deployment#keep-credentials-in-vaults) di panduan keamanan.

## Selengkapnya tentang pembatasan Claude API

<CardGroup cols={3}>
  <Card title="Pembatasan Claude API di sandbox terbatas" icon="shield" href="https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls">
    Periksa apakah pembatasan memengaruhi kode sandbox Anda
  </Card>

  <Card title="Memecahkan masalah panggilan Claude API dari sandbox terbatas" icon="wrench" href="https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/troubleshooting">
    Cocokkan error dengan penyebab dan perbaikannya
  </Card>

  <Card title="Panggilan Claude API yang gagal dari sandbox terbatas" icon="list" href="https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/rejected-calls">
    Cari panggilan yang gagal, error-nya, dan kapan error tersebut berlaku
  </Card>
</CardGroup>
