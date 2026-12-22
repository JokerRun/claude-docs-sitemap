---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/git-repositories
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: b65e95f8ab30976632010090e07c1fb686558f4df61f0464e807addc176d0064
---

---
title: Repositori Git untuk Claude Managed Agents yang di-host sendiri
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/git-repositories
description: Pilih host Git mana yang dapat di-clone oleh agen Anda dan branch mana yang dapat mereka push.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Sebuah sesi dapat dimulai dengan repositori Git Anda yang sudah di-clone di dalam sandbox-nya, sehingga agen dapat membaca kode Anda dan melakukan push perubahan. Server Claude Managed Agents yang Anda host sendiri meneruskan lalu lintas Git dan menambahkan token akses Anda di tengah jalan, sehingga token tersebut tidak pernah masuk ke sandbox. Sesi hanya dapat menggunakan host Git yang Anda izinkan.

## Kapan menggunakan repositori Git

Gunakan repositori Git ketika Anda:

* Ingin agen meninjau kode Anda atau menjawab pertanyaan tentangnya
* Ingin perubahan agen berada di sebuah branch yang dapat ditinjau oleh tim Anda

Untuk file yang tidak berada di dalam repositori, sebagai gantinya [pindahkan data masuk dan keluar dari sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted/sandbox-files#move-data).

## Mengizinkan host Git

<Warning>
  Agen dapat melakukan force push ke branch mana pun yang Anda izinkan, yang dapat menghapus riwayatnya. Hanya host Git Anda yang dapat memblokir force push, jadi lindungi branch penting di sana.
</Warning>

Untuk mengizinkan agen melakukan clone dari dan push ke GitHub atau host Git lainnya, ikuti langkah-langkah berikut:

1. Di [file pengaturan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#where-settings-go) Anda, cantumkan host dan branch yang dapat di-push oleh agen:

   ```yaml
   git:
     allowed_hostnames:
       - github.com
     allowed_push_refs:
       - refs/heads/agent/
   ```

   Entri yang diakhiri dengan `/` mencakup setiap branch di bawahnya, sehingga contoh ini mengizinkan `agent/fix-tests` tetapi tidak `main`. Untuk akses hanya-baca, hilangkan `allowed_push_refs`.

2. Jika hostname di-resolve ke alamat privat dan Anda mengendalikan catatan DNS-nya, tambahkan juga ke `git.private_hostnames` tanpa port. Jika pihak lain yang mengendalikannya, gunakan alamat IP host tersebut di langkah 1 dan di URL repositori.

3. Jika host menggunakan otoritas sertifikat privat, [percayai otoritas tersebut](https://platform.claude.com/docs/id/managed-agents/self-hosted/mcp-servers#private-certificate-authority).

4. [Terapkan perubahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file).

## Melampirkan repositori ke sesi

<Warning>
  Siapa pun yang dapat melakukan commit ke repositori dapat memberi instruksi kepada agen melalui skill di direktori `.claude/skills`-nya. Periksa siapa yang dapat melakukan commit sebelum Anda melampirkannya.
</Warning>

Saat Anda membuat sesi, tambahkan resource `github_repository` dengan URL HTTPS repositori dan token akses. Gunakan tipe resource ini untuk host Git apa pun. Permintaan di [Mengakses GitHub](https://platform.claude.com/docs/id/managed-agents/github), termasuk rotasi token, berfungsi di server Anda.

Di prompt Anda, beri tahu agen branch mana yang harus di-push. Server Anda menyebutkan branch yang diizinkan kepada agen hanya setelah server menolak sebuah push.

Server Anda tidak memperbarui clone milik sebuah sesi, jadi minta agen untuk mengambil commit yang lebih baru.

## Mengonfirmasi push

Periksa branch di host Git Anda sebelum Anda menganggap pekerjaan agen telah tersimpan. Baris log `git push ref` server Anda dapat menampilkan `outcome` bernilai `ok` untuk push yang ditolak oleh host.

## Pertimbangan

* **Agen selalu dapat membaca skill repositori:** Mengatur `git.repository_skills` ke `false` hanya menghentikan server Anda dari mengarahkan agen ke skill tersebut.
* **Server Anda terhubung langsung ke host Git:** Lalu lintas Git tidak menggunakan `HTTPS_PROXY`, jadi jaringan Anda harus mengizinkan koneksi tersebut.
* **Beberapa fitur Git tidak tersedia:** Agen tidak dapat menggunakan SSH atau Git LFS, melakukan push tag, atau menghapus branch. Periksa repositori Anda terhadap [pengaturan dan batasan Git](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#git-repositories).

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Mengakses GitHub" icon="github-logo" href="https://platform.claude.com/docs/id/managed-agents/github">
    Lampirkan repositori dan rotasi token dari klien Anda.
  </Card>

  <Card title="Pemecahan masalah Claude Managed Agents yang di-host sendiri" icon="tool" href="https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#repository-missing">
    Cari tahu mengapa sebuah repositori tidak ada di sandbox.
  </Card>
</CardGroup>
