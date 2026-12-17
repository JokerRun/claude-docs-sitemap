---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/attestation-retention
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 9fad6a7e6651f756c68cf0e4e9f7fccf886a11057ede580510bf00c32fb330e1
---

---
title: Retensi dan enkripsi atestasi
url: https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/attestation-retention
description: Cari tahu apa yang disimpan Anthropic ketika seseorang melakukan atestasi di halaman Security posture, berapa lama disimpan, dan bagaimana pengaturan penanganan data Anda berlaku.
---

Halaman ini mencantumkan aturan penyimpanan untuk [atestasi Security posture](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview#attestations), yang mencatat posisi organisasi Anda terhadap suatu kontrol keamanan.

## Apa yang disimpan Anthropic

Anthropic menyimpan atestasi terbaru dari suatu kontrol dalam dua bagian: bidang-bidangnya dan komentarnya.

**Bidang-bidang** tersebut meliputi:

* Kontrol
* Nilai atestasi: Selesai, Risiko diterima, atau Gagal
* Kapan atestasi dibuat, dan tanggal berakhirnya jika ada
* Akun orang yang melakukan atestasi
* Dalam beberapa kasus, salinan nilai saat ini dari [kontrol otomatis atau khusus informasi](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview#controls), yang diambil ketika orang tersebut melakukan atestasi

Halaman Security posture di claude.ai dapat mengajukan pertanyaan ketika seseorang melakukan atestasi. **Komentar** adalah jawaban tertulis yang disimpan bersama atestasi.

## Berapa lama Anthropic menyimpan atestasi

Anthropic menyimpan bidang-bidang dan komentar hingga seseorang mencabut atestasi tersebut atau Anthropic menghapusnya saat menghapus organisasi Anda. Peristiwa lain memiliki efek berikut:

| Peristiwa | Bidang | Komentar |
| ----- | ----- | ----- |
| Seseorang melakukan atestasi lagi, kecuali [penyimpanan ditolak](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/refused-saves) | Diganti | Dipertahankan, diganti, atau dihapus |
| Atestasi [mencapai tanggal berakhirnya atau berhenti berlaku secara otomatis](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview#what-ends-an-attestation) | Dipertahankan | Dipertahankan |
| Periode retensi percakapan kustom organisasi Anda terlewati | Dipertahankan | Dipertahankan |
| Akun orang yang melakukan atestasi dihapus | Dipertahankan tanpa akun orang tersebut | Dipertahankan |
| Security posture [dinonaktifkan atau tidak tersedia untuk organisasi Anda](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview#availability) | Dipertahankan | Dipertahankan |

Selama Security posture dinonaktifkan atau tidak tersedia, tidak ada yang dapat melihat atau mencabut atestasi maupun komentar di halaman Security posture.

Jika terjadi kesalahan saat seseorang mencabut atau mengganti atestasi, komentarnya mungkin tetap tersimpan.

[Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed) dapat menyimpan catatan terpisah tentang siapa yang melakukan atestasi, yang [tidak pernah menyertakan komentar](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/events-reference#what-the-feed-does-not-record). Mencabut atau mengganti atestasi tidak menghapus catatan tersebut, begitu pula menghapus akun atau organisasi Anda. Untuk mengetahui berapa lama feed menyimpannya, lihat [Siapa yang dapat melihat siapa yang melakukan atestasi](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/overview#who-can-see-who-attested).

## Bagaimana pengaturan penanganan data berlaku

Anthropic menyimpan atestasi di bawah setiap pengaturan penanganan data berikut. Tidak satu pun dari pengaturan ini yang mempersingkat berapa lama Anthropic menyimpan bidang-bidang atau komentar yang tersimpan.

| Pengaturan | Bidang | Komentar |
| ----- | ----- | ----- |
| [Kunci enkripsi yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/cmek) (CMEK) | Disimpan, tidak dienkripsi dengan kunci Anda | Disimpan, dienkripsi dengan kunci Anda |
| [Zero data retention](https://code.claude.com/docs/en/zero-data-retention) (ZDR) untuk Claude Code | Disimpan | Disimpan |
| [Paket Enterprise siap HIPAA](https://support.claude.com/en/articles/13296973-hipaa-ready-enterprise-plans) | Disimpan | Biasanya [tidak dapat disimpan](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/attestation-retention#if-your-organization-cannot-save-comments). Komentar apa pun yang telah disimpan tetap tersimpan. |

Dengan CMEK, kunci Anda mungkin tidak langsung berlaku segera setelah Anda menyiapkannya. Komentar yang disimpan sebelum [kunci Anda berlaku](https://platform.claude.com/docs/id/manage-claude/cmek-how-it-works#when-your-key-takes-effect) tetap berada di bawah kunci Anthropic.

## Jika organisasi Anda tidak dapat menyimpan komentar

Jika organisasi Anda tidak dapat menyimpan komentar, halaman Security posture tidak menampilkan kotak komentar dan tidak meminta jawaban ketika seseorang melakukan atestasi. Beberapa pengaturan penanganan data, seperti pengaturan pada paket Enterprise siap HIPAA, dapat menimbulkan efek ini. Jika Anda memiliki pengaturan seperti itu, pengaturan tersebut tetap berlaku meskipun Anda juga menggunakan CMEK atau ZDR untuk Claude Code.

Komentar yang disimpan sebelum pengaturan tersebut berlaku tetap tersimpan, tetapi halaman menyembunyikannya. Untuk melindungi komentar yang tersembunyi, halaman [biasanya menolak penyimpanan](https://platform.claude.com/docs/id/manage-claude/compliance-security-posture/refused-saves#if-your-organization-cannot-see-the-comment) ketika seseorang melakukan atestasi lagi untuk kontrol tersebut.

<Warning>
  Atestasi yang dibuat sebelum pengaturan tersebut berlaku mungkin memiliki komentar tersembunyi. Mencabut atestasi akan menghapus komentar tersebut, dan melakukan atestasi lagi dapat menghapusnya jika penyimpanan tidak ditolak. Jika Anda mungkin memerlukan komentar tersebut, hubungi tim akun Anthropic Anda terlebih dahulu.
</Warning>
