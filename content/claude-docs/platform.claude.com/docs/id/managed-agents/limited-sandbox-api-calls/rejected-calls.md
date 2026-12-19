---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/rejected-calls
fetched_at: 2026-12-19T02:10:55.234426Z
sha256: 1ca6c414a17664becc109f16cd95c0afb3ba7383f70232de3cf2834c5470942d
---

---
title: Panggilan Claude API yang gagal dari sandbox terbatas
url: https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/rejected-calls
description: Panggilan Claude API yang gagal dari sandbox cloud terbatas, error-nya, kapan error tersebut berlaku, dan panggilan terkait yang tidak terpengaruh.
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

Panggilan dalam tabel-tabel berikut gagal dari sandbox cloud `limited`. Tabel-tabel tersebut tidak mencantumkan setiap panggilan yang ditolak oleh API. [Cara kerja pembatasan Claude API](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls#how-the-claude-api-restrictions-work) mendefinisikan organisasi sesi dan organisasi lain.

## Kapan error berlaku

Sebelum 14 Desember 2026, hanya error yang ditandai “sudah gagal” yang berlaku. Error lainnya diterapkan ke sandbox secara bertahap mulai tanggal tersebut, jadi pindahkan panggilan yang tercantum meskipun panggilan tersebut masih berfungsi.

## Panggilan yang gagal dengan kunci dari organisasi mana pun

Jika sebuah sel mencantumkan dua error, panggilan tersebut dapat mengembalikan salah satunya.

| Apa yang dilakukan panggilan | Error dengan kunci dari organisasi sesi | Error dengan kunci dari organisasi lain |
| ----- | ----- | ----- |
| Menukarkan [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) (beberapa permintaan Messages API) | 400 | 400 atau 403 |
| Membuat atau memperbarui agen, sesi, environment, atau [deployment](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments) | 400 | 400 atau 403 |
| Mengirim event sesi, atau menjalankan atau melanjutkan (unpause) deployment | 400 | 400 atau 403 |
| [Menambahkan file](https://platform.claude.com/docs/id/managed-agents/files#managing-files-on-a-running-session) ke sesi atau [merotasi token repositori](https://platform.claude.com/docs/id/managed-agents/github#managing-repositories-on-a-running-session) | 400 | 400 atau 403 |
| Membuat atau memperbarui [kredensial vault](https://platform.claude.com/docs/id/managed-agents/vaults) `mcp_oauth` dan menyertakan blok `refresh` (csharp, go: `Refresh`) | 403 (sudah gagal) | 403 (sudah gagal) |
| Membuat kredensial vault `mcp_oauth` atau `static_bearer` atau memperbarui `auth` (csharp, go: `Auth`)-nya, tanpa blok `refresh` (csharp, go: `Refresh`) | 403 (dimulai pada tanggal yang lebih kemudian) | 403 |
| Membuat kredensial vault `environment_variable` atau memperbarui `auth` (csharp, go: `Auth`)-nya | 403 (dimulai pada tanggal yang lebih kemudian) | 403 |
| Membuat atau memperbarui vault, atau membuat atau memperbarui kredensial vault dengan cara lain apa pun, seperti perubahan hanya pada `display_name` (java, php: `displayName`; csharp, go: `DisplayName`) atau `metadata` (csharp, go: `Metadata`)-nya | 403 (dimulai pada tanggal yang lebih kemudian) | 403 |
| [Memvalidasi kredensial vault `mcp_oauth`](https://platform.claude.com/docs/id/managed-agents/vaults#diagnose-an-o-auth-refresh-failure) | 400 (sudah gagal) | 400 atau 403 (sudah gagal) |
| Membuat, memperbarui, atau menghapus [memory store](https://platform.claude.com/docs/id/managed-agents/memory) atau memori, mengarsipkan memory store, atau meredaksi versi memori | 403 (sudah gagal) | 403 (sudah gagal) |

## Panggilan yang gagal dengan kunci dari organisasi lain

Panggilan-panggilan ini juga gagal ketika organisasi lain memiliki kunci tersebut. “Lainnya” berarti panggilan yang tidak tercantum di baris sebelumnya.

| Panggilan dari sandbox | Error |
| ----- | ----- |
| Permintaan unggah dan unduh file | 404 |
| Permintaan Files API lainnya, serta permintaan Messages API, Message Batches API, Models API, dan sejenisnya | 403 |
| Permintaan lainnya untuk agen, sesi, environment, atau deployment, termasuk pembacaan | 403 |
| Permintaan yang membaca atau mengarsipkan vault atau kredensial vault | 403 |
| Permintaan yang membaca memory store, memori, atau versi memori | 403 |
| Permintaan yang [memicu routine Claude Code](https://platform.claude.com/docs/id/api/claude-code/routines-fire) (token routine dihitung sebagai kunci) | 403 |

## Panggilan yang tidak terpengaruh oleh error ini

Dengan kunci dari organisasi sesi, panggilan yang tidak terpengaruh oleh error dalam tabel-tabel tersebut meliputi:

* Permintaan yang membaca atau mengarsipkan agen, sesi, environment, atau deployment
* Permintaan yang menghapus sesi atau environment
* Permintaan yang membaca atau menghapus sumber daya sesi
* Permintaan yang membaca, mengarsipkan, atau menghapus vault atau kredensial vault

<Warning>
  Dari sandbox, jangan mengarsipkan atau menghapus vault atau kredensial vault untuk menggantinya. Setelah panggilan tersebut, kredensial itu, atau setiap kredensial di dalam vault, tidak dapat digunakan lagi, dan pembuatan penggantinya [dapat gagal dengan kunci apa pun](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/rejected-calls#calls-that-fail-with-a-key-from-any-organization). Lakukan kedua panggilan dari mesin, CI, atau server Anda sendiri.
</Warning>

Baris memory store dalam tabel hanya berlaku untuk panggilan Claude API. Agen tetap dapat membaca dan menulis file di memory store yang di-mount di bawah `/mnt/memory/`, sesuai dengan mode akses masing-masing store. Untuk cara kerja mount, lihat [Bagaimana agen mengakses memori](https://platform.claude.com/docs/id/managed-agents/memory#how-the-agent-accesses-memory).

## Kredensial selain kunci API

Hasil untuk panggilan dalam tabel bergantung pada jenis kredensial:

* **Token akses Claude API:** Token ini gagal dalam kasus yang sama dengan kunci API.
* **Kredensial worker self-hosted:** [Worker self-hosted](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-workers) yang berjalan di dalam sandbox cloud `limited` mengirimkan hasil alatnya sebagai event sesi. Panggilan ini gagal sebagaimana ditunjukkan oleh baris event sesi di [Panggilan yang gagal dengan kunci dari organisasi mana pun](https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/rejected-calls#calls-that-fail-with-a-key-from-any-organization).
* **Kredensial Claude lainnya dari organisasi lain:** Kredensial ini juga gagal pada setiap panggilan dalam tabel.

## Selengkapnya tentang pembatasan Claude API

<CardGroup cols={3}>
  <Card title="Pembatasan Claude API di sandbox terbatas" icon="shield" href="https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls">
    Periksa apakah pembatasan memengaruhi kode sandbox Anda
  </Card>

  <Card title="Pindahkan panggilan Claude API keluar dari sandbox terbatas" icon="arrow-right" href="https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/migration">
    Temukan panggilan dalam kode sandbox Anda dan pindahkan
  </Card>

  <Card title="Memecahkan masalah panggilan Claude API dari sandbox terbatas" icon="wrench" href="https://platform.claude.com/docs/id/managed-agents/limited-sandbox-api-calls/troubleshooting">
    Cocokkan error dengan penyebab dan perbaikannya
  </Card>
</CardGroup>
