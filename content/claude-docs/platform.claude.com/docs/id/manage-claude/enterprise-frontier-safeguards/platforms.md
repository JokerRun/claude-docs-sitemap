---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: b1544e17165464b9400dd616d265520a6557f684b953ffbb00be49348c8b1f97
---

---
title: Menawarkan Enterprise Frontier Safeguards kepada pelanggan Anda
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms
description: Jika Anda menyediakan Claude untuk pelanggan Anda sendiri, pilih cara menyiapkan Enterprise Frontier Safeguards untuk mereka.
featureMetadata:
  status: beta
  supportedModels:
    - claude-fable-5-2
    - claude-fable-5-1
    - claude-fable-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-haiku-4-5-20251001
    - claude-opus-4-8
    - claude-opus-4-7
    - claude-opus-4-6
    - claude-sonnet-4-6
    - claude-opus-4-5-20251101
  supportedPlatforms:
    Claude API: beta
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: Untuk memulai, ikuti [langkah penyiapan untuk Amazon Bedrock](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock).
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed):
      availability: beta
      note: Untuk memulai, ikuti [langkah penyiapan untuk platform ini](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud).
---

Bayangkan seorang pelanggan menginginkan [model Claude yang paling mumpuni](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) di produk Anda, tetapi tim keamanan mereka menanyakan di mana data keselamatan disimpan dan siapa yang meninjaunya. [Enterprise Frontier Safeguards (EFS)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) memungkinkan pelanggan Anda yang memenuhi syarat menggunakan [model yang didukung](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#feature-availability), dengan data keselamatan mereka disimpan di bucket yang Anda atau mereka pegang. Halaman-halaman ini melengkapi panduan EFS dan membahas apa yang berbeda untuk lalu lintas pelanggan Anda.

<Warning>
  Kemampuan untuk menawarkan Enterprise Frontier Safeguards kepada pelanggan Anda tersedia dalam beta. Fitur ini tersedia berdasarkan perjanjian Anda dengan Anthropic, seperti [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms) dan [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms).
</Warning>

## Kapan menggunakan EFS untuk pelanggan Anda

Gunakan EFS untuk pelanggan Anda ketika Anda:

* Menyediakan Claude untuk pelanggan yang menginginkan model yang [memerlukan retensi data 30 hari](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)
* Melayani pelanggan yang ingin memilih siapa yang memegang data keselamatan mereka
* Melayani pelanggan yang ingin tim Anda atau tim mereka, bukan tim Anthropic, yang meninjau temuan pemantauan keselamatan

Untuk menggunakan EFS bagi pekerjaan tim Anda sendiri, [dapatkan EFS untuk organisasi internal Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization). Jika Anda hanya menerima ketentuan zero data retention (ZDR), bukan ketentuan EFS, ikuti [Profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles) sebagai gantinya.

### Siapa yang dapat menawarkan EFS

Perusahaan Anda memerlukan persetujuan Anthropic untuk menawarkan EFS. Untuk menanyakan persetujuan, hubungi tim akun Anthropic Anda atau, jika Anda tidak memilikinya, [tim penjualan Anthropic](https://claude.com/contact-sales). Jika perusahaan Anda belum disetujui untuk menggunakan EFS sendiri, [ajukan permohonan EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply) terlebih dahulu.

Di Amazon Bedrock, ikuti [Menawarkan Enterprise Frontier Safeguards di Amazon Bedrock](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock) untuk mengajukan permohonan dan menyiapkan EFS.

Di Claude Models on Google Cloud (Google managed), ikuti [langkah-langkah penyiapan Google Cloud untuk platform](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud) alih-alih langkah-langkah penyiapan lain dalam panduan ini.

Di Claude Platform, menerima ketentuan memberikan akses ke EFS hanya kepada organisasi yang [tidak memproses “protected health information” (informasi kesehatan yang dilindungi), atau PHI](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#phi). Memiliki “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan Anthropic tidak mengubah hal tersebut. Jika Anda memiliki BAA, EFS saat ini tidak tersedia di Claude Models on Google Cloud (Google managed) atau Amazon Bedrock.

Jika perusahaan Anda memiliki “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan Anthropic sekaligus Legacy Zero Data Retention (ZDR), [gunakan EFS di organisasi baru](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#baa). Jangan mengonfirmasi bahwa organisasi Anda saat ini bebas dari PHI, baik di Verification Portal maupun melalui tim akun Anda.

## Cara kerja EFS untuk pelanggan Anda

Dengan EFS, [data keselamatan tersegel](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-owned-storage#what-is-stored) milik pelanggan (salinan terenkripsi dari prompt dan respons) beserta metadata terkait dikirim ke bucket yang Anda atau pelanggan pegang. Siapa pun yang memegang bucket meninjau [Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases), yang dapat dibuka Anthropic ketika pemantauan keselamatan otomatis menemukan potensi pelanggaran Kebijakan Penggunaan.

EFS berlaku untuk [setiap permintaan di workspace](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview#workspace-scope) yang EFS-nya aktif, dan [kunci yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-managed-keys) yang bersifat opsional mengenkripsi data workspace tersebut. Satu workspace dapat membawa permintaan dari banyak pelanggan, sehingga setiap permintaan membawa ID profil pengguna. Profil pengguna adalah catatan API yang memungkinkan Anthropic membedakan permintaan satu pelanggan atau aplikasi dari permintaan Anda dan dari permintaan pelanggan Anda yang lain.

<Frame>
  ![Permintaan dikirim ke workspace yang EFS-nya aktif, data keselamatan dikirim ke bucket, dan tim pemegang bucket meninjau Safety Cases](https://platform.claude.com/docs/id/images/efs-for-your-customers.svg)

  Dua baris menunjukkan alur yang sama dari kiri ke kanan. Ketika Anda memegang kunci dan bucket, permintaan yang masing-masing membawa ID profil pengguna dikirim ke workspace dengan Enterprise Frontier Safeguards (EFS) aktif, yang menggunakan kunci Anda jika Anda memilikinya. Data keselamatan tersegel dan Safety Cases dikirim ke bucket Anda, dan tim Anda meninjau Safety Cases. Ketika pelanggan memegang kunci dan bucket, permintaan dengan ID profil pengguna pelanggan tersebut dikirim ke workspace mereka yang ditautkan dengan EFS aktif, yang menggunakan kunci mereka jika mereka memilikinya. Data keselamatan tersegel dan Safety Cases dikirim ke bucket mereka, dan tim mereka meninjau Safety Cases.
</Frame>

<CardGroup cols={1}>
  <Card title="Menyiapkan organisasi Anda" icon="rocket" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up">
    Terima ketentuan, hubungkan bucket Anda, dan buat workspace Anda. Anda melakukannya sekali saja.
  </Card>
</CardGroup>

## Pilih jalur Anda

Setiap jalur dimulai dengan penyiapan satu kali tersebut, dan dua pertanyaan menentukan sisanya.

### Dapatkah pengguna akhir mengirim prompt terbuka dan mendapatkan output terbuka?

Jawabannya memengaruhi pelanggan mana yang harus memenuhi syarat untuk EFS. Untuk menjawabnya, gunakan pengujian di [Penawaran promptable dan non-promptable](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings#classify-an-offering). Ya berarti penawaran Anda promptable.

Tidak setiap perusahaan yang disetujui dapat menawarkan EFS untuk penawaran promptable. Jika penawaran Anda promptable dan Anda tidak yakin perusahaan Anda dapat melakukannya, tanyakan kepada Anthropic sebelum Anda memulai penyiapan. [Siapa yang dapat menawarkan EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#become-a-platform-provider) menjelaskan siapa yang perlu dihubungi.

### Siapa yang memegang kunci dan bucket?

Anthropic merekomendasikan agar Anda memegangnya kecuali jika seorang pelanggan memerlukan [bucket dan kunci mereka sendiri](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket). Pilihan ini juga menentukan [siapa yang terdampak oleh kegagalan kunci atau bucket](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket#how-it-works) dan apakah pelanggan mungkin [melihat bagian dari prompt Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket#what-your-customer-can-see).

Ketika Anda memegang bucket, tim Anda meninjau Safety Cases sebagaimana dijelaskan dalam ketentuan EFS. Jika tim Anda tidak menanggapi Safety Cases seorang pelanggan, Anthropic dapat menangguhkan akses pelanggan tersebut atau akses Anda.

### Pelanggan mana yang dapat memperoleh EFS

Jika pelanggan harus memenuhi syarat, Anda [memeriksa kelayakan setiap pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-eligibility) di sistem Anda sendiri dan menandai profil pengguna mereka sebagai memenuhi syarat. Anthropic kemudian menyetujui atau menolaknya. [Aturan kelayakan pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules) membahas kasus-kasus khusus.

Jika Anthropic memberi tahu Anda bahwa pelanggan Anda mengajukan permohonan secara langsung, Anda tidak memeriksa atau menandai mereka. Setiap pelanggan memegang bucket dan kunci mereka sendiri. Untuk langkah-langkahnya, lihat [Lakukan onboarding pelanggan yang mengajukan permohonan ke Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#customers-who-apply).

Pelanggan yang tidak memenuhi syarat tidak mendapatkan EFS melalui Anda. Permintaan mereka dikirim melalui [workspace terpisah](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs) dengan EFS nonaktif. Jika pelanggan Anda menyediakan Claude untuk pelanggan mereka sendiri, pelanggan dari pelanggan Anda itu tidak dapat memperoleh EFS melalui Anda.

### Jalur Anda

| Jawaban Anda | Jalur Anda |
| ----- | ----- |
| Ya, dan Anda memegang kunci dan bucket | Setiap pelanggan harus memenuhi syarat.<br />[Lakukan onboarding pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard). |
| Tidak, dan Anda memegang kunci dan bucket | Di Claude Platform, tidak ada pemeriksaan kelayakan.<br />Gunakan [satu profil pengguna untuk seluruh aplikasi Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-whole-application).<br />Di platform cloud, termasuk Claude Platform on AWS, tanyakan terlebih dahulu kepada tim akun Anda. |
| Ya atau Tidak, dan pelanggan memegangnya | Pelanggan tersebut harus memenuhi syarat.<br />[Lakukan onboarding pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard) hingga persetujuan Anthropic, lalu [siapkan bucket dan kunci yang dipegang pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up). |

## Selengkapnya tentang EFS untuk pelanggan Anda

<CardGroup cols={2}>
  <Card title="Menyiapkan organisasi Anda" icon="settings" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up">
    Ketentuan, bucket, dan workspace, cukup sekali.
  </Card>

  <Card title="Pemecahan masalah" icon="wrench" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting">
    Perubahan yang ditolak, kontrol yang tidak ada, dan kode error.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Aturan workspace dan platform" icon="sitemap" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules">
    Kredensial, Access Transparency, dan platform lain.
  </Card>

  <Card title="Field status dan event" icon="book" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events">
    Nilai status, fitur, dan event perubahan.
  </Card>
</CardGroup>

## Topik terkait

<CardGroup cols={2}>
  <Card title="Melakukan onboarding pelanggan" icon="check" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard">
    Dapatkan persetujuan untuk profil pengguna pelanggan.
  </Card>

  <Card title="Aturan kelayakan pelanggan" icon="list" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules">
    Kriteria yang disetujui, tanda, dan pelanggan tanpa EFS.
  </Card>

  <Card title="Menggunakan satu profil pengguna untuk seluruh aplikasi Anda" icon="fingerprint" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-whole-application">
    Untuk jalur tanpa pemeriksaan kelayakan.
  </Card>

  <Card title="Mengelola pelanggan" icon="sliders" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers">
    Persetujuan, Safety Cases, dan kegagalan.
  </Card>

  <Card title="Mengakhiri EFS untuk pelanggan" icon="lock" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-offboard">
    Pindahkan lalu lintas, hapus tanda, atau hapus profil pengguna.
  </Card>

  <Card title="Menggunakan bucket dan kunci yang dipegang pelanggan" icon="database" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket">
    Kapan cocok digunakan, dan apa yang dapat dilihat pelanggan Anda.
  </Card>
</CardGroup>

## Ketersediaan

Enterprise Frontier Safeguards untuk lalu lintas pelanggan dalam versi beta di model tertentu.

Langkah-langkah penyiapan utama dalam panduan ini ditujukan untuk Claude Platform. Di Amazon Bedrock, ikuti [Menawarkan Enterprise Frontier Safeguards di Amazon Bedrock](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock). Di Claude Models on Google Cloud (Anthropic managed) dan Claude Platform on AWS, ikuti [Penyiapan di platform lain](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#other-surfaces). Di Claude Models on Google Cloud (Google managed), ikuti [langkah-langkah penyiapan Google Cloud untuk platform](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud). Di platform lain mana pun tempat Anda dapat menawarkan EFS, hubungi tim akun penyedia cloud Anda.

### Dukungan API

#### Claude API, [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/id/models/opus-4-8/overview), [Claude Opus 4.7](https://platform.claude.com/docs/id/models/opus-4-7/overview), [Claude Opus 4.6](https://platform.claude.com/docs/id/models/opus-4-6/overview), [Claude Opus 4.5](https://platform.claude.com/docs/id/models/opus-4-5/overview), [Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/id/models/sonnet-5/overview), [Claude Sonnet 4.6](https://platform.claude.com/docs/id/models/sonnet-4-6/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview), [Claude Haiku 4.5](https://platform.claude.com/docs/id/models/haiku-4-5/overview) |

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5 |

1. Untuk memulai, ikuti [langkah penyiapan untuk Amazon Bedrock](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock).

#### [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | [Semua model](https://platform.claude.com/docs/id/models/overview) |

#### [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5 |

1. Untuk memulai, ikuti [langkah penyiapan untuk platform ini](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud).
