---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-offboard
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: e7e1ac1abf8d5a9b0b851809f8541f692ad0467dd07d02d00226df34386bac0f
---

---
title: Mengakhiri Enterprise Frontier Safeguards untuk pelanggan
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-offboard
description: Pindahkan lalu lintas pelanggan, akhiri Enterprise Frontier Safeguards untuk mereka, atau hapus profil pengguna mereka.
---

Untuk mengakhiri [Enterprise Frontier Safeguards (EFS)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms) untuk pelanggan, pindahkan lalu lintas mereka dari EFS. Lalu, kecuali Anda akan melayani mereka dengan zero data retention (ZDR), hapus [tanda kelayakan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible) dari [profil pengguna](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#how-it-works) mereka. Menghapus profil pengguna juga akan menghapus tanda tersebut.

## Pindahkan lalu lintas pelanggan dari EFS

[Workspace tanpa EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#workspace-without-efs) tidak menggunakan bucket atau kunci milik pelanggan. Workspace tersebut menerapkan pengaturan penyimpanan, retensi, dan [Anthropic Human Review](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review) miliknya sendiri. Untuk pelanggan dengan [bucket yang dipegang pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#choose-who-holds-keys-and-buckets), bucket tersebut beserta kuncinya, jika ada, tetap terlampir ke [workspace yang ditautkan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#link-a-workspace) milik mereka.

Langkah-langkah berikut memindahkan lalu lintas pelanggan:

<Steps>
  <Step title="Periksa penolakan">
    Periksa [cara melayani pelanggan tanpa EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs). Workspace tanpa EFS juga dapat menolak permintaan mereka setelah persetujuan mereka berakhir.
  </Step>

  <Step title="Tanyakan kepada pelanggan">
    Jika pelanggan memegang bucket mereka sendiri, tanyakan kepada mereka sebelum Anda memindahkan lalu lintas mereka.
  </Step>

  <Step title="Pindahkan permintaan">
    Kirim permintaan mereka melalui workspace tanpa EFS, dan tetap kirimkan ID profil pengguna mereka. Untuk pelanggan yang beralih ke ZDR, gunakan [workspace untuk lalu lintas ZDR](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic) kecuali [aturan untuk menghentikan ZDR](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-with-zdr) berlaku.
  </Step>
</Steps>

## Hapus tanda dan pertahankan profil pengguna

Tanda yang sama juga mencakup ZDR. Jika Anda akan melayani pelanggan dengan ZDR, pertahankan tanda tersebut dan cukup [pindahkan lalu lintas mereka dari EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-offboard#move-off-efs).

Untuk pelanggan lainnya, langkah-langkah berikut mengakhiri EFS:

<Steps>
  <Step title="Pindahkan lalu lintas">
    Ikuti [Pindahkan lalu lintas pelanggan dari EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-offboard#move-off-efs).
  </Step>

  <Step title="Hapus tanda">
    Nonaktifkan **Memenuhi syarat EFS** pada profil pengguna mereka di Claude Console, atau [hapus tanda dengan API](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#remove-a-mark). Bagian tersebut ditulis untuk ZDR, tetapi permintaan untuk EFS sama.
  </Step>

  <Step title="Periksa status">
    Ambil profil pengguna mereka. `programs.efs` (csharp, go: `Programs.Efs`) biasanya menjadi `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`) dalam hitungan detik. Jika field tersebut masih memiliki nilai setelah 10 menit, beberapa fitur mungkin masih berlaku, jadi hubungi tim akun Anthropic Anda.

    Jika Anthropic juga menyetujui [permohonan milik pelanggan sendiri](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-who-apply), `programs.efs` (csharp, go: `Programs.Efs`) dapat mempertahankan atau mendapatkan kembali nilainya, karena menghapus tanda Anda tidak mengakhiri persetujuan tersebut. Dalam hal ini, memindahkan lalu lintaslah yang mengakhiri EFS melalui Anda.
  </Step>
</Steps>

## Hapus profil pengguna pelanggan

API menolak untuk [menghapus profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles#delete-a-profile) hingga Anda mengarsipkan setiap [workspace yang ditautkan ke profil pengguna tersebut](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#link-a-workspace).

Jika Anda masih melayani pelanggan tersebut, profil pengguna mereka seharusnya tidak berubah. Jika Anda perlu menggantinya, tetaplah dalam [batas perubahan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible). Menghapus profil pengguna juga akan menghapus tanda, jadi terlebih dahulu pindahkan pelanggan yang tetap mendapatkan ZDR ke profil pengguna baru yang telah disetujui.

<Warning>
  Pengarsipan tidak dapat dibatalkan. Pengarsipan menghentikan permintaan, meskipun tidak selalu seketika. Pengarsipan tidak menghapus file atau hasil message batch milik workspace, dan setelahnya Anda tidak dapat mengunduh atau menghapusnya.
</Warning>

Langkah-langkah berikut menghapus profil pengguna yang memiliki workspace yang ditautkan:

<Steps>
  <Step title="Hentikan permintaan dan tutup Safety Cases">
    Hentikan setiap permintaan yang membawa ID profil pengguna tersebut. Lalu, minta pelanggan untuk [menanggapi Safety Cases yang masih terbuka](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases#respond-to-a-case) dan tunggu hingga Safety Cases tersebut ditutup. Setelah bucket dilepaskan, Anthropic mungkin tidak membaca tanggapan.
  </Step>

  <Step title="Simpan atau hapus file">
    Unduh file dan hasil yang Anda perlukan, dan hapus yang harus Anda hilangkan.
  </Step>

  <Step title="Arsipkan workspace">
    [Arsipkan setiap workspace yang ditautkan](https://platform.claude.com/docs/id/manage-claude/workspaces#archive-a-workspace), dengan mengikuti [langkah-langkah untuk profil pengguna yang dilampirkan](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles#if-the-user-profile-is-attached-to-a-workspace). Pengarsipan melepaskan bucket milik workspace tersebut.
  </Step>

  <Step title="Tunggu bucket">
    Jika ada bucket yang terlampir, tunggu 3 jam. API menolak penghapusan hingga saat itu.
  </Step>

  <Step title="Hapus profil pengguna">
    Kirim permintaan penghapusan.
  </Step>
</Steps>

Minta pelanggan untuk mempertahankan bucket, kunci jika ada, dan akses Anthropic ke keduanya, seperti yang dijelaskan di [Ubah atau berhenti menggunakan bucket Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage-manage?cloud=claude#change-or-stop-using-your-bucket). Sebelum mereka menghapus akses tersebut, bicarakan dengan tim akun Anthropic Anda.

## Topik terkait

<CardGroup cols={3}>
  <Card title="Aturan kelayakan pelanggan" icon="list" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules">
    Kriteria yang disetujui, tanda, dan pelanggan tanpa EFS.
  </Card>

  <Card title="Mengelola pelanggan" icon="sliders" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers">
    Persetujuan, Safety Cases, dan kegagalan.
  </Card>

  <Card title="Pemecahan masalah" icon="wrench" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting">
    Perubahan yang ditolak, kontrol yang tidak ada, dan kode error.
  </Card>
</CardGroup>
