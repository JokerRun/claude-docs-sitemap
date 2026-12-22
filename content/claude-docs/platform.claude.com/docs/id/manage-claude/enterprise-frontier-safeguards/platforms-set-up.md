---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: bceb7193a9b203c715eb9e33c3288bd5c627c9b5333711813002909389563636
---

---
title: Menyiapkan organisasi Anda untuk menawarkan Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up
description: Terima ketentuan, hubungkan bucket Anda, dan buat workspace yang membawa lalu lintas pelanggan Anda. Anda melakukannya sekali saja.
---

Langkah-langkah ini menyiapkan organisasi Anda untuk [menawarkan Enterprise Frontier Safeguards (EFS) kepada pelanggan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms) di Claude Platform. Beberapa pengaturan tidak dapat dibatalkan, sehingga urutannya penting.

Di Amazon Bedrock, ikuti [Menawarkan Enterprise Frontier Safeguards di Amazon Bedrock](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock) sebagai gantinya. Untuk platform lain, mulailah dari [ketersediaan EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#availability).

## Prasyarat

Sebagai Admin Organisasi, lakukan setiap langkah di organisasi yang membawa lalu lintas pelanggan Anda. Anda memerlukan:

* **Persetujuan:** Anthropic telah menyetujui perusahaan Anda untuk [menawarkan EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#become-a-platform-provider). Tidak semua perusahaan yang disetujui dapat menawarkannya untuk [penawaran promptable](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#who-must-be-eligible).
* **Jalur Anda:** Anda telah [memilih jalur](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#choose-your-path), karena langkah 3 dan 4 bergantung pada siapa yang memegang kunci dan bucket.

<Where method="api" label="Admin API">

Langkah 3 dan 4 mengikuti [langkah Admin API untuk penyimpanan milik pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api). Gunakan kredensial dari [Autentikasi permintaan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-authenticate), bukan kredensial untuk [panggilan onboarding](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#credentials).

</Where>

## 1. Terima ketentuan EFS

Sebelum Anda menerima, baca [apa yang berubah saat Anda mendapatkan akses ke EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#what-getting-access-changes) dan [hal yang dapat menghalangi EFS untuk organisasi internal Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization#what-can-block-efs-for-the-internal-organization). Jika lalu lintas pelanggan Anda mencakup informasi kesehatan yang dilindungi (PHI), rencanakan terlebih dahulu untuk [memisahkan lalu lintas yang mencakup PHI](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#traffic-with-phi).

Jika perusahaan Anda memiliki “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan Anthropic sekaligus Legacy Zero Data Retention (ZDR), [gunakan EFS di organisasi baru](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#baa). Jangan mengonfirmasi bahwa organisasi Anda saat ini bebas dari PHI, baik di Verification Portal maupun melalui tim akun Anda.

Tempatkan lalu lintas pelanggan Anda di satu organisasi dan penggunaan Claude internal Anda sendiri di organisasi lain. Workspace terpisah dalam satu organisasi tidaklah cukup.

Di [Verification Portal](https://portal.anthropic.com), pilihan-pilihan berikut sulit atau tidak mungkin dibatalkan:

* **Customer use:** Kartu **Enterprise Frontier Safeguards** di bawah **Programs** seharusnya menyebutkan pelanggan Anda. Jika tidak, pilih **Customer use** saat portal menanyakannya, sebelum Anda menerima. Anda tidak dapat [beralih kembali dari Customer use](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps) sendiri. Jika pilihan tersebut tidak ditawarkan, berhentilah dan [tanyakan kepada tim akun Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#become-a-platform-provider).
* **Organisasi internal:** Langkah penyiapan di kartu tersebut dapat [membuat atau menautkan organisasi internal Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization#create-or-link-the-internal-organization), dan tautan tersebut tidak dapat dibatalkan.
* **PHI:** Mengonfirmasi bahwa sebuah organisasi tidak memproses informasi kesehatan yang dilindungi (PHI) [menutup kemungkinan kesiapan HIPAA](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#phi) untuk organisasi tersebut. Organisasi yang memproses PHI tidak mendapatkan EFS. Jika portal membuat atau menautkan organisasi lain untuk penggunaan pelanggan, lakukan langkah-langkah selanjutnya di organisasi tersebut. Jika organisasi Anda memproses PHI dan portal tidak menawarkan organisasi lain, berhentilah dan tanyakan kepada tim akun Anda.

Jika Anda belum melakukannya, terima ketentuan terkini di kartu **Enterprise Frontier Safeguards** pada portal. Ketentuan tersebut mencakup penggunaan EFS oleh Anda sendiri dan oleh pelanggan Anda. Kartu ketentuan lainnya ditujukan untuk ketentuan yang terpisah. Ikuti langkah penyiapan di kartu EFS hingga langkah tersebut mengarahkan Anda ke Claude Console.

## 2. Periksa akses Anda

Di Claude Console, pilih organisasi yang membawa lalu lintas pelanggan Anda. Di halaman [Program](https://platform.claude.com/settings/programs), cari tombol **Konfigurasikan** pada **Enterprise Frontier Safeguards**. Tombol tersebut berarti organisasi tersebut memiliki akses ke EFS. Jika tombol tersebut tidak ada, muat ulang halaman setelah beberapa menit.

[Kunci yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-managed-keys) bersifat opsional, dan akses ke kunci tersebut dapat memakan waktu satu hari lebih lama. Untuk menggunakan kunci Anda atau milik pelanggan, pilih **Organisasi** di halaman [Retensi data](https://platform.claude.com/data-controls/retention). Tunggu hingga **Kunci enkripsi** muncul di sana sebelum Anda mendaftarkan kunci atau membuat workspace.

Sebelum Anda melanjutkan, periksa kasus-kasus berikut:

| Kasus | Yang harus dilakukan |
| ----- | ----- |
| **Konfigurasikan** masih tidak ada. | Periksa [kasus yang memerlukan langkah lain](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps). |
| Organisasi tersebut memiliki atau pernah memiliki EFS hanya untuk penggunaan Anda sendiri. | Minta tim akun Anthropic Anda untuk mengonfirmasi bahwa Anda dapat menawarkan EFS kepada pelanggan Anda.<br />Jika Anda tidak memiliki tim akun, hubungi [tim penjualan Anthropic](https://claude.com/contact-sales). |
| Anda ingin menggunakan kunci, dan **Kunci enkripsi** masih tidak ada setelah satu hari. | Tanyakan kepada tim akun Anda atau [hubungi dukungan](https://support.claude.com/en/articles/9015913-how-to-get-support). |

## 3. Hubungkan bucket Anda

Lewati langkah 3 dan 4 jika semua pelanggan Anda [memegang kunci dan bucket mereka sendiri](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket).

Gunakan bucket yang dapat menerima [Transkrip dan Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude#case-and-transcript-bucket). Transkrip adalah salinan prompt dan respons yang dapat dibaca. Tanpa bucket seperti itu, Anda tidak mendapatkan Safety Cases untuk permintaan yang membawa ID profil pengguna.

<Where method="console" label="Claude Console">

Dengan **Organisasi** dipilih di bagian atas halaman [Retensi data](https://platform.claude.com/data-controls/retention) pada Console, ikuti **Hubungkan penyimpanan** di bawah **Tujuan penyimpanan** bersama tim cloud Anda. [Menyiapkan penyimpanan milik pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude) membahas bagian yang ada di akun cloud Anda. [Buat dan daftarkan kunci yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-managed-keys) jika Anda menggunakannya.

</Where>

<Where method="api" label="Admin API">

[Menyiapkan penyimpanan milik pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude) membahas bagian yang ada di akun cloud Anda. Dalam langkah Admin API, gunakan pengaturan berikut:

* **[Daftarkan bucket](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-register):** Jangan kirim ID profil pengguna.
* **[Buat dan validasi kunci Anda](https://platform.claude.com/docs/id/manage-claude/cmek-admin-api#create-validate-attach):** Jika Anda menggunakannya, berhentilah sebelum langkah melampirkan.

</Where>

## 4. Buat workspace yang EFS-nya aktif

Mengaktifkan EFS untuk workspace baru atau yang sudah ada akan menonaktifkan Anthropic Human Review, yaitu peninjauan oleh tim Anthropic atas temuan pemantauan keselamatan. Hal ini juga memiliki efek berikut:

| Area | Efek |
| ----- | ----- |
| Batch dan agen | Dengan [Human Review nonaktif](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review), workspace menolak beberapa fitur, seperti message batch baru dan sesi Claude Managed Agents baru.<br />Sesi yang sudah ada berhenti menerima pesan baru. |
| Access Transparency | [Access Transparency aktif](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#when-it-turns-on) secara permanen untuk workspace tersebut.<br />Access Transparency mencatat kapan personel Anthropic mengakses [data yang dicakup](https://platform.claude.com/docs/id/manage-claude/access-transparency#what-access-transparency-covers). Access Transparency mungkin tidak mencatat apa pun hingga 2 jam setelah aktif. |
| Berbagi data Claude Code | Menonaktifkan Human Review mengakhiri berbagi data Claude Code dalam [Development Partner Program](https://code.claude.com/docs/en/data-usage#development-partner-program) untuk seluruh organisasi Anda. |
| Bucket dan kunci | Setelah Anda melampirkan bucket Anda, tidak ada organisasi Anthropic lain yang dapat menggunakannya untuk penyimpanan milik pelanggan.<br />Melampirkan kunci yang dikelola pelanggan bersifat permanen. |

### Buat workspace

<Warning>
  EFS bukan merupakan [layanan yang memenuhi syarat HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness) dan tidak tercakup dalam Business Associate Agreement (BAA) Anda. Jangan mengirimkan informasi kesehatan yang dilindungi (PHI) ke workspace yang menggunakan EFS.
</Warning>

Aturan ini mencakup PHI yang Anda kirim atas nama pelanggan Anda. [Rencanakan penyiapan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#plan-your-setup) menjelaskan di mana menjalankan workload yang mencakup PHI.

Untuk menggunakan workspace yang sudah ada, ikuti [Workspace yang sudah ada dan Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#existing-workspaces) sebagai gantinya. Jika workspace tersebut membawa lalu lintas, beberapa permintaan dapat tetap tidak dicakup oleh Access Transparency selama permintaan tersebut disimpan.

<Where method="console" label="Claude Console">

Ikuti **Buat ruang kerja** di halaman [Ruang kerja](https://platform.claude.com/settings/workspaces). Pilih **Enterprise Frontier Safeguards**, bucket Anda untuk [kedua pengaturan penyimpanan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-owned-storage#the-two-storage-settings), dan kunci Anda jika Anda menggunakannya.

Jika halaman tersebut mengajukan pertanyaan tentang pengguna akhir Anda, jawablah dengan pengujian di [Penawaran promptable dan non-promptable](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings#classify-an-offering). Jika Anda menjawab **Tidak**, pilih [profil pengguna untuk seluruh aplikasi Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-whole-application) atau biarkan penyiapan membuatnya, yang akan mengirimkan jawaban Anda kepada Anthropic.

</Where>

<Where method="api" label="Admin API">

Claude Console dapat meminta persetujuan atas [profil pengguna untuk seluruh aplikasi Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-whole-application). Jika Anda memerlukan persetujuan tersebut, [buat workspace di Console](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#console-workspace).

Jika tidak, [buat workspace dengan Admin API](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-create-workspace-attached) dan atur `safeguards_storage` (java, php: `safeguardsStorage`; csharp, go: `SafeguardsStorage`) dan `transcripts_storage` (java, php: `transcriptsStorage`; csharp, go: `TranscriptsStorage`) keduanya ke bucket Anda. Jika Anda menggunakan kunci, atur juga `external_key_id` (java: `externalKeyId`; php: `externalKeyID`; csharp, go: `ExternalKeyID`). Jika permintaan mengembalikan `baa_confirmation_required`, [buat workspace di Claude Console](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#console-workspace) sebagai gantinya.

Jika kedua field penyimpanan merujuk ke bucket yang berbeda, Transkrip dan Safety Cases mungkin tidak tiba, jadi [gunakan bucket yang sama](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-attach-transcripts).

</Where>

## 5. Opsional: Buat workspace untuk pelanggan tanpa EFS

Sebelum Anda melayani pelanggan yang [tidak memenuhi syarat untuk EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#confirm-eligibility), buat workspace terpisah dengan EFS nonaktif dan [Human Review](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency) aktif. Di sana, model yang [memerlukan retensi data 30 hari](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) memerlukan kartu **Dikelola Anthropic** (Anthropic managed), yaitu opsi Console untuk penyimpanan yang dijalankan oleh Anthropic.

## Verifikasi

Di panel samping workspace pada halaman [Ruang kerja](https://platform.claude.com/settings/workspaces), periksa bahwa **Peninjauan kasus oleh** menampilkan **Organisasi saya** atau **Organisasi saya (hanya profil pengguna yang disetujui)**.

Sebelum Anda mengirim lalu lintas sungguhan, [pastikan perubahan bucket telah berlaku](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude#how-long-changes-take). Hingga saat itu, data keselamatan tersegel mungkin dikirim ke penyimpanan yang dikelola Anthropic.

Kirim [permintaan uji](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard#test-your-setup) hanya setelah Anthropic menyetujui profil pengguna pertama Anda. Untuk mendapatkan persetujuan tersebut, [lakukan onboarding pelanggan pertama Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-onboard) atau [gunakan satu profil pengguna untuk seluruh aplikasi Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-whole-application).

## Selengkapnya tentang EFS untuk pelanggan Anda

<CardGroup cols={2}>
  <Card title="Menawarkan EFS kepada pelanggan Anda" icon="shield" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms">
    Cara kerjanya, dan jalur mana yang sesuai.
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
