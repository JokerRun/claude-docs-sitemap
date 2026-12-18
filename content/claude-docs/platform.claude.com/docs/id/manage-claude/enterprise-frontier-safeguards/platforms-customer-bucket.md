---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 1f61cfcdfa2a9d3de781e7fc75a668bb7a2576cc030ae975015fdc06dff63d42
---

---
title: Menggunakan bucket dan kunci yang dipegang pelanggan
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket
description: Kapan pelanggan sebaiknya memegang bucket dan kunci mereka sendiri untuk Enterprise Frontier Safeguards, dan apa yang dapat dibaca tim mereka di bucket tersebut.
---

Dengan [Enterprise Frontier Safeguards (EFS)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms), pelanggan dapat memegang bucket mereka sendiri di Amazon S3 atau Google Cloud Storage. Kunci milik mereka sendiri bersifat opsional.

## Kapan menggunakan bucket dan kunci yang dipegang pelanggan

Gunakan bucket dan kunci yang dipegang pelanggan ketika Anda:

* Melayani pelanggan yang perlu menyimpan data keselamatan di akun cloud mereka
* Melayani pelanggan yang perlu dapat mencabut kunci mereka

## Cara kerja bucket yang dipegang pelanggan

Anda mengirimkan lalu lintas pelanggan melalui workspace yang Anda tautkan hanya kepada mereka, dan tim mereka meninjau [Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases) mereka.

Siapa pun yang memegang kunci dapat mencabutnya untuk lalu lintas yang menggunakannya. Kegagalan kunci atau bucket Anda memengaruhi setiap pelanggan yang lalu lintasnya menggunakannya. Kegagalan kunci atau bucket milik pelanggan biasanya hanya memengaruhi pelanggan tersebut.

Setelah sebuah workspace menggunakan bucket tersebut, Anda tidak dapat menghapus tujuan penyimpanannya. Pelanggan sebaiknya berencana untuk [mempertahankan bucket tersebut](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage-manage?cloud=claude#change-or-stop-using-your-bucket), kunci jika ada, dan akses Anthropic ke keduanya.

## Apa yang dapat dilihat pelanggan Anda

Prompt dan instruksi Anda dalam lalu lintas mereka disimpan, dalam keadaan terenkripsi, di bucket mereka sebagai [data keselamatan tersegel](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-owned-storage#what-is-stored), yang tidak dapat dibaca oleh tim mereka. Tim mereka dapat membaca Transkrip (salinan prompt dan respons yang dapat dibaca) dan Safety Cases di bucket tersebut, yang menampilkan sebagian dari teks itu.

<Warning>
  Pelanggan yang memegang bucket dan mengirimkan permintaan mungkin dapat menyimpulkan teks yang Anda tambahkan ke permintaan tersebut, bahkan tanpa adanya Safety Case. Ini mencakup prompt sistem, definisi alat, dan hasil alat Anda. Jauhkan rahasia dari teks tersebut.
</Warning>

Tiga aturan berlaku untuk Transkrip:

* Bucket mereka menerima Transkrip hanya untuk permintaan yang menghasilkan Safety Case.
* Transkrip menampilkan respons Claude, pemanggilan alat beserta hasilnya, dan pesan pengguna, termasuk teks yang Anda tambahkan ke dalamnya.
* Di Claude Platform, Transkrip tidak menyertakan prompt sistem, definisi alat, definisi server MCP, dan skema output Anda.

Agar prompt Anda tidak terlihat oleh pelanggan, pegang sendiri bucket tersebut.

<CardGroup cols={1}>
  <Card title="Menyiapkan bucket dan kunci yang dipegang pelanggan" icon="rocket" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up">
    Workspace yang ditautkan ke pelanggan Anda, dengan bucket mereka terlampir, beserta kunci mereka jika ada.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Pencarian bucket dan file penyiapan" icon="file" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files">
    Temukan bucket, gunakan kembali workspace yang ditautkan, dan tinjau file-nya.
  </Card>

  <Card title="Aturan workspace dan platform" icon="sitemap" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules">
    Kredensial, Access Transparency, dan platform lain.
  </Card>
</CardGroup>

## Topik terkait

<CardGroup cols={2}>
  <Card title="Melakukan onboarding pelanggan" icon="check" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard">
    Dapatkan persetujuan untuk profil pengguna pelanggan.
  </Card>

  <Card title="Mengelola pelanggan" icon="sliders" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers">
    Persetujuan, Safety Cases, dan kegagalan.
  </Card>
</CardGroup>
