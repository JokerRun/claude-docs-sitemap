---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/examples
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 7361b263e9e9a6afc7be4f935424580b7255543446649b6327f3889c4858023e
---

---
title: Contoh penawaran promptable dan non-promptable
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/examples
description: Penawaran promptable dan non-promptable yang umum serta produk serupa yang mendapatkan klasifikasi berbeda.
---

Setiap contoh di sini adalah versi umum dari produknya, yang diklasifikasikan dengan pengujian dalam [Penawaran promptable dan non-promptable](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings). Produk Anda mungkin bekerja secara berbeda, jadi klasifikasikan produk tersebut berdasarkan apa yang dapat dilakukan oleh pelanggan akhir Anda.

## Penawaran promptable

| Penawaran | Apa yang dapat dilakukan pelanggan akhir | Apa yang mereka dapatkan |
| ----- | ----- | ----- |
| Asisten pemrograman | Mendeskripsikan fitur, perbaikan, atau skrip apa pun | Kode dan penjelasan |
| Asisten serbaguna | Menanyakan apa pun, termasuk dalam asisten yang dibuat untuk satu profesi | Jawaban Claude sebagaimana ditulis |
| Gateway model atau akses API yang dijual kembali | Mengirim prompt mereka sendiri | Respons Claude, diteruskan apa adanya |
| Pembuat agen atau aplikasi | Menulis instruksi untuk agen milik mereka sendiri | Apa pun yang dihasilkan agen tersebut |
| Alat penyusunan draf terbuka | Meminta dokumen, lalu mengarahkan pengeditan pada bagian mana pun darinya | Teks tentang subjek apa pun yang mereka tentukan |
| Generator video | Mendeskripsikan adegan apa pun | Video tentang apa pun yang mereka deskripsikan |

## Penawaran non-promptable

| Penawaran | Apa yang dapat dilakukan pelanggan akhir | Apa yang mereka dapatkan | Alasan |
| ----- | ----- | ----- | ----- |
| Deskripsi produk | Menjelajahi katalog | Deskripsi yang ditulis dari data produk Anda | Output tetap |
| Kategorisasi pengeluaran | Mengirimkan transaksi | Kategori dari daftar Anda | Output tetap |
| Rangkuman rapat | Mengadakan rapat | Ringkasan rapat | Instruksi terbatas |
| Asisten belanja ritel | Mendeskripsikan apa yang mereka inginkan dengan kata-kata mereka sendiri | Entri yang cocok dari katalog Anda | Output terbatas |
| Pencarian perjalanan | Mendeskripsikan perjalanan dengan kata-kata mereka sendiri | Hotel atau penerbangan dari inventaris Anda | Output terbatas |
| Asisten dukungan maskapai | Mengajukan pertanyaan dengan kata-kata mereka sendiri | Jawaban yang diambil hanya dari data penerbangan dan kebijakan Anda, serta pemesanan mereka | Output terbatas, dengan setiap jawaban diperiksa terhadap sumber-sumber tersebut sebelum ditampilkan dan permintaan lain ditolak |
| Pemeriksaan penipuan | Melakukan pembelian | “Disetujui” atau “ditolak” | Instruksi dan output terbatas |

## Produk serupa, klasifikasi berbeda

Keputusan produk yang kecil dapat mengubah jawabannya.

| Produk | Non-promptable | Promptable |
| ----- | ----- | ----- |
| Asisten dukungan | Jika hanya menjawab dari konten bantuan Anda dan menolak semua hal lainnya | Jika pelanggan akhir juga dapat membuatnya menulis kode atau esai |
| Asisten bidang tertentu atau data perusahaan | Hanya jika menjawab semata-mata dari sumber yang Anda kendalikan, memeriksa setiap balasan terhadap sumber tersebut, dan menolak semua hal lainnya | Jika pelanggan akhir dapat bertanya dengan kata-kata mereka sendiri dan mendapatkan jawaban Claude sebagaimana ditulis, bahkan ketika asisten mencakup satu bidang atau hanya dokumen perusahaan mereka |
| Rangkuman rapat | Jika hanya Anda yang menulis instruksinya, dan pelanggan akhir tidak dapat menambahkan atau mengubahnya | Jika pelanggan akhir dapat memperoleh output terbuka dengan menyesuaikan instruksi dengan kata-kata mereka sendiri, meminta pengeditan pada rangkuman melalui prompt, atau membuka obrolan |
| Asisten belanja | Jika mengembalikan entri katalog | Jika mengembalikan balasan Claude yang tidak dibatasi bersama entri katalog |
| Peringkas dokumen atau podcast | Jika meringkas apa pun yang ditautkan pelanggan akhir dan tidak ada yang lain | Jika pelanggan akhir dapat memasukkan instruksi ke dalam file atau episode, dan Claude mengikutinya |

## Referensi lainnya

<CardGroup cols={2}>
  <Card title="Guardrail yang membuat penawaran menjadi non-promptable" icon="shield" href="https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/guardrails">
    Tegakkan batasan penawaran non-promptable.
  </Card>
</CardGroup>

## Topik terkait

<CardGroup cols={2}>
  <Card title="Persyaratan untuk penawaran promptable dan non-promptable" icon="list" href="https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/requirements">
    Apa yang disyaratkan setiap klasifikasi.
  </Card>
</CardGroup>
