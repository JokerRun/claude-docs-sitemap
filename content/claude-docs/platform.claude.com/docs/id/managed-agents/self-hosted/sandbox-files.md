---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/sandbox-files
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: bcd274be7116769224b53c7aa07d03f8f543c259b7fad07769c7cd30414400f0
---

---
title: File sandbox dan batas waktu di Claude Managed Agents yang di-host sendiri
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/sandbox-files
description: Pindahkan file masuk dan keluar dari sesi, lihat berapa lama file tersebut bertahan, dan bersiap menghadapi batas 1 jam pada sandbox.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Agen menyimpan file-nya di direktori kerja sandbox-nya. Di Kubernetes dan Docker Compose, direktori tersebut adalah `/workspace`.

## Memindahkan data masuk dan keluar

Tidak ada API yang melayani direktori kerja, sehingga cara Anda memindahkan file bergantung pada apa yang menjalankan sandbox Anda.

| Sandbox | File masuk | File keluar |
| ----- | ----- | ----- |
| Kubernetes atau Docker Compose | Lampirkan [repositori Git](https://platform.claude.com/docs/id/managed-agents/self-hosted/git-repositories) ke sesi. | Minta agen mengunggah file atau menjalankan `git push`. |
| Worker yang Anda jalankan | Letakkan file di direktori kerja sebelum Anda mengirim pesan. | Baca file dari direktori tersebut setelahnya. |
| Container yang Anda jalankan untuk setiap sesi | [Siapkan file sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-per-session#stage-files-for-a-session) di sebuah direktori dan mount direktori tersebut sebagai direktori kerja. | Kumpulkan file setelah container keluar. |

Di Kubernetes dan Docker Compose, Anda juga dapat [menggunakan Files API](https://platform.claude.com/docs/id/managed-agents/self-hosted/files#what-works) untuk melampirkan file ke sesi dan mengunduh output-nya.

## Berapa lama file bertahan

Di Kubernetes dan Docker Compose, setiap sesi memiliki volume `/workspace` sendiri. Sandbox berhenti ketika sesinya idle, dan sandbox berikutnya menemukan file yang sama.

<Tabs>
  <Tab title="Docker Compose">
    Stack menghapus volume, beserta setiap file di dalamnya, dalam kasus-kasus berikut:

    | Sesi | Volume dihapus |
    | ----- | ----- |
    | Diarsipkan | Dalam waktu sekitar 1 jam |
    | Dihapus | Dalam waktu sekitar 2 jam |
    | Idle | 7 hari setelah giliran terakhirnya |
    | Berakhir karena kegagalan, bahkan jika Anda mengarsipkannya | 7 hari setelah giliran terakhirnya |

    Sesi yang berlanjut tanpa volumenya mendapatkan clone baru dari repositorinya dan tidak mendapatkan file lainnya.

    Dua variabel di `.env` mengontrol waktu idle:

    * **`CMA_SANDBOX_WORKSPACE_KEEP`:** Mengatur berapa lama sesi yang idle mempertahankan volumenya. Gunakan hari atau jam, seperti `30d` atau `12h`.
    * **`CMA_SANDBOX_MAX_IDLE`:** Mengatur berapa lama sandbox tetap berjalan setelah sebuah giliran. Defaultnya adalah 1 menit.
  </Tab>

  <Tab title="Kubernetes">
    Volume tetap ada hingga sesinya berakhir atau melewati batas idle yang Anda tetapkan. Untuk menghapus volume atau menetapkan batas tersebut, ikuti [Membebaskan volume sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#free-a-sessions-volume).
  </Tab>
</Tabs>

## Batas 1 jam

Di Kubernetes dan Docker Compose, sandbox berhenti setelah sekitar 1 jam, bahkan di tengah sebuah giliran. Tidak ada pengaturan yang mengubah batas ini. Giliran berlanjut di sandbox baru, dan klien Anda tidak menerima event untuk peralihan tersebut.

Sandbox baru biasanya dimulai dalam waktu sekitar 2 menit di Docker Compose dan 6 menit di Kubernetes. Hanya sebagian pekerjaan agen yang terbawa:

| Pekerjaan | Di sandbox baru |
| ----- | ----- |
| File di `/workspace` | Dipertahankan, termasuk file yang ditinggalkan oleh pemanggilan alat yang terinterupsi |
| File di `/tmp` | Hilang |
| Perubahan yang belum disimpan pada memory store | Hilang |
| Perintah latar belakang | Tidak dimulai ulang |
| Pemanggilan alat yang terinterupsi | Dijalankan lagi dari awal, atau mengembalikan error jika klien Anda telah menyetujuinya |

Dalam giliran yang panjang, minta agen mengunggah atau melakukan push pekerjaannya secara bertahap. Hindari perintah yang menimbulkan kerugian jika dijalankan dua kali.
