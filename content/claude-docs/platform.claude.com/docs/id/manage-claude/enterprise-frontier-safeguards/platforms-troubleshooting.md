---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 5015d9fce04020c26b2a7a7887cb4b5e17b96e874533d4810274aeeeed449084
---

---
title: Memecahkan masalah Enterprise Frontier Safeguards untuk pelanggan Anda
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting
description: Perbaiki perubahan yang ditolak, kontrol yang tidak ada, profil pengguna yang belum disetujui, dan error pada bucket atau kunci pelanggan.
---

Perbaikan ini berlaku ketika Anda [menawarkan Enterprise Frontier Safeguards (EFS) kepada pelanggan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms). Pertama, pastikan Anda menggunakan versi terbaru [SDK klien](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) atau [CLI `ant`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart). Contoh daftar kelayakan dan contoh penandaan memerlukannya.

## Anthropic menolak perubahan pada workspace

| Yang ditolak Anthropic | Perbaikan |
| ----- | ----- |
| Mengaktifkan EFS atau menonaktifkan [Anthropic Human Review](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review) saat Compliance API tidak aktif | [Aktifkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api). |
| Mengaktifkan EFS atau menonaktifkan Human Review pada Workspace Default | Gunakan workspace selain Workspace Default. |
| Melampirkan bucket atau kunci saat Human Review masih aktif | Dengan Admin API, lampirkan bucket dan nonaktifkan Human Review dalam satu permintaan yang [mengatur kedua field penyimpanan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-attach-transcripts). |

## Anda tidak dapat mengunduh daftar kelayakan atau menandai pelanggan

Jika pelanggan Anda [mengajukan permohonan langsung ke Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-who-apply), Anda tidak mendapatkan daftar tersebut atau menandai pelanggan. Error 404 pada versi daftar terbaru dan error 403 pada penandaan memang diharapkan dan tidak memerlukan perbaikan.

| Yang Anda lihat | Perbaikan |
| ----- | ----- |
| Error 404 pada permintaan untuk versi daftar terbaru, atau daftar `data` yang kosong | Periksa bahwa kredensial tersebut bukan berasal dari [organisasi internal](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization) Anda dan bahwa organisasi Anda telah disetujui untuk menawarkan EFS serta telah [menerima ketentuan EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#sign-the-terms). Pengunduhan memerlukan keduanya.<br />Jika error tetap muncul atau daftar kosong, tanyakan kepada tim akun Anthropic Anda. |
| Error 403 pada permintaan yang menandai pelanggan | Tanyakan kepada tim akun Anda. |
| Anda tidak dapat menggunakan API | Mintalah daftar dan setiap versi barunya kepada tim akun Anda.<br />Mereka mengirimkan masing-masing sebagai file CSV dengan ID versi tersebut. |
| Error 400, 429, atau 503 pada salah satu permintaan, atau error 404 saat Anda mengunduh file daftar | Ikuti [Unduh daftar dengan API](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#download-with-the-api) atau [Tandai setiap pelanggan akhir yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer). |

## Kontrol tidak ada di Claude Console

| Kontrol yang tidak ada | Perbaikan |
| ----- | ----- |
| **Tambahkan profil pengguna** | [Buat profil pengguna dengan API](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#create-a-profile-for-each-end-customer). |
| **Konfigurasikan** di halaman **Program** | [Periksa akses Anda ke EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#anthropic-setup). |
| **Memenuhi syarat EFS** | Periksa bahwa Anda memiliki peran Admin Organisasi dan bahwa organisasi Anda telah [menerima ketentuan EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#sign-the-terms).<br />Jika keduanya benar, tanyakan kepada tim akun Anda. |
| **Kunci enkripsi** | Periksa bahwa Anda memiliki peran Admin Organisasi dan bahwa **Organisasi** dipilih di halaman **Retensi data**.<br />Jika kontrol tersebut masih tidak ada satu hari setelah Anda mendapatkan [akses ke EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#anthropic-setup), tanyakan kepada tim akun Anda atau [hubungi dukungan](https://support.claude.com/en/articles/9015913-how-to-get-support). |
| **Versi daftar kelayakan** | Console tidak dapat mencatat kecocokan daftar.<br />Untuk pelanggan yang Anda temukan di daftar, [tandai pelanggan dengan API](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible). |
| Versi yang Anda gunakan untuk pencocokan, di bawah **Versi daftar kelayakan** | Pertama, cocokkan pelanggan dengan [daftar kelayakan terbaru](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#check-for-new-versions). |
| Unduhan untuk daftar kelayakan | Console tidak menyediakannya.<br />[Unduh daftar dengan API](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#download-with-the-api). |
| **Gunakan ruang kerja ini khusus untuk salah satu pelanggan Anda** | Buat profil pengguna pelanggan terlebih dahulu, karena kotak centang ini memerlukan setidaknya satu profil pengguna.<br />Jika kotak centang masih tidak ada, tanyakan kepada tim akun Anda. |

## Pelanggan tidak memiliki status

[Status EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events#programs-field) pelanggan, `programs.efs` (csharp, go: `Programs.Efs`), bernilai `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`) jika organisasi Anda belum disiapkan untuk program atau pelanggan belum ditandai sebagai memenuhi syarat. Nilai `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`) tidak menunjukkan apakah Anthropic menolak profil pengguna tersebut. Untuk profil pengguna yang telah ditandai, penolakan biasanya terbaca sebagai `rejected`.

Pelanggan yang [mengajukan permohonan langsung ke Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-who-apply) tidak memiliki tanda, sehingga hanya langkah pertama dari langkah-langkah berikut yang berlaku. Sampai Anthropic menyetujui mereka, status mereka dapat kosong. Jika status masih kosong setelah langkah tersebut, tanyakan kepada pelanggan bagaimana status permohonan mereka.

Jika Anda mengharapkan adanya status, langkah-langkah berikut membantu menemukan penyebabnya:

<Steps>
  <Step title="Baca status lagi">
    Ambil profil pengguna individual tersebut tanpa beta apa pun yang namanya diawali dengan `user-profiles-`, karena beberapa beta tersebut tidak menyertakan `programs` (csharp, go: `Programs`).
  </Step>

  <Step title="Cari tanda">
    Ambil lagi profil tersebut dengan beta `platform-efs-attestation-2026-11-05` dan baca `policy_attestations` (java, php: `policyAttestations`; csharp, go: `PolicyAttestations`). Tanpa beta tersebut, `policy_attestations` (java, php: `policyAttestations`; csharp, go: `PolicyAttestations`) mungkin kosong, sehingga respons tidak dapat memastikan adanya tanda. Tanda yang dibuat di Console mungkin memiliki tipe `unspecified`, dan tanda tersebut tetap dihitung.
  </Step>

  <Step title="Tandai pelanggan jika diperlukan">
    Jika pelanggan tidak memiliki tanda dan Anda mendapati mereka memenuhi syarat, ikuti [Buat dan tandai profil pengguna](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible). Jangan menandai [profil pengguna untuk seluruh aplikasi Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-whole-application).
  </Step>

  <Step title="Tanyakan kepada tim akun Anda">
    Jika `programs.efs` (csharp, go: `Programs.Efs`) masih bernilai `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`) untuk pelanggan yang telah ditandai, tanyakan kepada tim akun Anda.
  </Step>
</Steps>

## Fitur pelanggan tetap `inactive`

Sebuah [fitur yang dicakup oleh persetujuan pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events#programs-field), seperti `storage`, dapat tetap `inactive`. Periksa apakah Anda menandai pelanggan saat Anda hanya memiliki ketentuan zero data retention (ZDR). Tanda tersebut membuat `storage` tetap bernilai `inactive`, dan status dapat tetap `pending`.

Untuk memindahkan pelanggan tersebut ke EFS, ikuti langkah-langkah berikut:

1. Selesaikan [penyiapan organisasi Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up), termasuk ketentuan EFS.
2. Mintalah tim akun Anda untuk memastikan bahwa Anda dapat menandai pelanggan ini untuk EFS. Tunggu jawabannya, karena langkah-langkah berikutnya mengakhiri ZDR pelanggan tersebut.
3. Pindahkan permintaan ZDR pelanggan ke [retensi 30 hari](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic) atau jeda permintaan tersebut.
4. [Hapus tanda](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#remove-a-mark).
5. [Tandai pelanggan lagi](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible).
6. [Periksa status mereka](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-status). Tunggu hingga Anthropic menyetujui profil pengguna tersebut sebelum Anda memindahkan permintaan mereka ke workspace yang EFS-nya aktif.

Untuk penyebab lainnya, tanyakan kepada tim akun Anda. Jika Anda tidak memilikinya, hubungi [tim penjualan Anthropic](https://claude.com/contact-sales).

## Aktivasi bucket ditolak setelah Anda menghapus profil pengguna pelanggan

Hapus pendaftaran bucket tersebut, lalu [daftarkan bucket pelanggan lagi](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#connect-the-bucket) dengan profil pengguna mereka saat ini dan nama bucket baru. Berikan kepada pelanggan Anda file dan perintah baru dari **Selesaikan penyiapan**.

## Anda tidak dapat menanggapi Safety Case atau membaca pesan

| Yang Anda lihat | Perbaikan |
| ----- | ----- |
| Error 403 saat Anda menanggapi [Safety Case](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases) | Jika pelanggan Anda meninjau Safety Case tersebut dari bucket mereka sendiri, serahkan tanggapannya kepada mereka. |
| Error 404 saat Anda [membaca pesan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-a-message) | Jika Anda memegang bucket tersebut, cari [Transkrip pesan tersebut](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-case-files#transcript) di sana.<br />Jika pelanggan Anda yang memegangnya, merekalah yang meninjaunya. |

Mencoba ulang tidak akan memperbaiki error 404 dalam dua kasus:

* Token akses tidak dapat membaca pesan di organisasi yang membawa lalu lintas pelanggan Anda.
* Tidak ada kunci atau token akses yang dapat membaca pesan dari workspace yang sedang atau pernah ditautkan ke profil pengguna.

## Pendaftaran endpoint webhook mengembalikan error 403 atau 404

Periksa [error webhook organisasi](https://platform.claude.com/docs/id/manage-claude/organization-webhooks#errors). Jika bagian tersebut tidak menjelaskan error-nya, tanyakan kepada tim akun Anthropic Anda.

## Error

### `storage_not_approved` dan error persetujuan lainnya

Di workspace yang EFS-nya aktif, Anthropic dapat menolak permintaan dengan error 400. `error.details.error_code`-nya adalah salah satu dari berikut ini:

* `storage_not_approved`
* `human_review_exemption_not_approved`
* `access_transparency_not_approved`

Periksa penyebab-penyebab berikut. Dua di antaranya melibatkan fitur `storage` dan `human_review_exemption`.

| Penyebab | Perbaikan |
| ----- | ----- |
| Tidak ada ID profil pengguna yang disetujui | Periksa bahwa permintaan membawa [ID profil pengguna yang disetujui](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-status). |
| Permintaan Anda sendiri | Jangan mengirim permintaan Anda sendiri melalui workspace tersebut. |
| Fitur yang tidak aktif | Jika salah satu fitur masih `inactive` setelah beberapa menit, ikuti [perbaikan untuk fitur yang tidak aktif](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting#feature-stays-inactive). |
| Penolakan yang terus berlanjut | Jika penolakan terus berlanjut beberapa menit setelah kedua fitur berstatus `active`, tanyakan kepada tim akun Anda. |

Jangan gunakan error ini untuk menemukan profil pengguna yang belum disetujui, karena beberapa permintaan mereka mungkin tidak ditolak. EFS tetap berlaku untuk permintaan tersebut, dan bucket workspace menyimpan data keselamatan mereka.

Workspace tanpa EFS juga dapat mengembalikan `access_transparency_not_approved`. Untuk permintaan tersebut, ikuti [Pelanggan tanpa EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs).

### `storage_not_ready`

Jika permintaan Messages API mengembalikan error 503 ini setelah sebuah workspace mendapatkan bucket, coba lagi dalam satu menit. Sebelum Anda mengirim lalu lintas yang sebenarnya, [verifikasi penyiapan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#test-your-setup).

### `grant_required`

Anda dapat menerima error ini saat Anda mendaftarkan bucket pelanggan dengan ID profil pengguna mereka. Hubungi tim akun Anthropic Anda. Jangan mencoba ulang tanpa ID profil pengguna tersebut.

### `key_profile_mismatch`

Anda dapat menerima error ini saat Anda melampirkan kunci pelanggan. Jika `user_profile_id` (java: `userProfileId`; php: `userProfileID`; csharp, go: `UserProfileID`) milik external key salah atau tidak ada dan tidak ada workspace yang menggunakan kunci tersebut, Anda dapat [menghapus external key](https://platform.claude.com/docs/id/api/organization/external_keys/delete) dan [menambahkan kunci pelanggan lagi](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#add-the-key).

## Selengkapnya tentang EFS untuk pelanggan Anda

<CardGroup cols={2}>
  <Card title="Menawarkan EFS kepada pelanggan Anda" icon="shield" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms">
    Cara kerjanya, dan jalur mana yang sesuai.
  </Card>

  <Card title="Menyiapkan organisasi Anda" icon="settings" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up">
    Ketentuan, bucket, dan workspace, cukup sekali.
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
