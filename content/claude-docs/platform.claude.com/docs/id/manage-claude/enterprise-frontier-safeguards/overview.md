---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: cdd46e7ea55c23a416d5739290ccdddd75162ec213ed3821a764b3e68b1c2c04
---

---
title: Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview
description: Zero Data Retention (ZDR) bagi organisasi yang memenuhi syarat yang menggunakan model Claude yang paling mumpuni, dengan data keselamatan tersegel di akun cloud Anda sendiri.
---

<Warning>
  Enterprise Frontier Safeguards berada dalam tahap beta. Fitur ini tersedia berdasarkan perjanjian Anda dengan Anthropic, seperti ketentuan Internal use only, [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms).
</Warning>

Enterprise Frontier Safeguards (EFS) adalah [Zero Data Retention (ZDR)](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention) bagi organisasi yang memenuhi syarat yang menggunakan [model Claude yang paling mumpuni](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements), seperti Claude Fable 5.2. Anthropic tidak menyimpan prompt dan respons Anda. [Data keselamatan tersegel](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq#glossary) ditulis ke penyimpanan milik Anda. EFS memerlukan bucket Anda sendiri. Workspace yang menggunakan [penyimpanan yang dikelola Anthropic](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq#glossary) tidak menggunakan EFS, karena Anthropic menyimpan salinan terenkripsi dari prompt dan respons workspace tersebut.

Gunakan EFS saat Anda menginginkan model Claude yang paling mumpuni, tetapi perlu menyimpan data keselamatan tersegel Anda di akun cloud Anda sendiri. Dengan EFS, orang-orang di organisasi Anda, bukan peninjau di Anthropic, yang meninjau [Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases). EFS mencakup keduanya:

* [Penyimpanan milik pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-owned-storage): Bucket yang menerima data keselamatan tersegel Anda (prompt, respons, dan penalaran model, yang dienkripsi dalam format Anthropic). Tim Anda tidak dapat membaca data keselamatan tersegel, bahkan di bucket Anda sendiri.
* [Tim Anda meninjau Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases): Anthropic Human Review selalu nonaktif, sehingga tim Anda sendiri yang meninjau kasus yang ditandai yang ditemukan oleh pemantauan keselamatan otomatis.

<Frame>
  ![Perbandingan EFS, Anthropic managed, dan Legacy ZDR. Enterprise Data Controls mencakup peninjauan dan kunci pada Anthropic managed.](https://platform.claude.com/docs/id/images/efs-how-it-works-enterprise-data-controls.svg)

  * Ketiga kartu
    * Enterprise Frontier Safeguards
      * ZDR
    * Anthropic managed
      * Bawaan
    * Legacy ZDR
  * Perbedaan kartu-kartu
    * Model
      * Model Claude yang paling mumpuni
      * Model Claude yang paling mumpuni
      * Akses model dan kemampuan terbatas
    * Diperiksa oleh
      * Pemantauan keselamatan otomatis, dijalankan oleh Anthropic
      * Pemantauan keselamatan otomatis, dijalankan oleh Anthropic
      * Tanpa pemantauan keselamatan otomatis
    * Data keselamatan tersegel Disimpan di
      * Bucket Anda Di akun cloud Anda
      * Penyimpanan yang dikelola Anthropic
      * Tidak disimpan
    * Siapa yang meninjau Safety Cases
      * Tim Anda
      * Enterprise Data Controls
      * Tim kecil yang terspesialisasi di Anthropic atau tim Anda
    * Dienkripsi dengan
      * Kunci Anda (Direkomendasikan) atau kunci yang dikelola Anthropic
      * Kunci yang dikelola Anthropic atau kunci Anda
</Frame>

Claude Opus 5.6 memerlukan retensi data 30 hari kecuali organisasi Anda memenuhi syarat untuk menggunakannya dengan ZDR. Jika Anda memenuhi syarat untuk EFS, Anda dapat menggunakan EFS untuk model ini. Dengan [pengaturan Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope), Anda mungkin tidak perlu melakukannya. Periksa apakah Anda dapat [menggunakan Claude Opus 5.6 di bawah Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#legacy-zdr-eligibility).

Amazon Bedrock berbeda. Di sana, EFS mungkin tidak menulis data model ini ke bucket Anda, dan pelanggan yang memenuhi syarat dapat [memperoleh ZDR pada model ini tanpa bucket](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy#data-retention).

Claude Models on Google Cloud (Google managed) juga berbeda. Di sana, EFS mungkin tidak menulis data Claude Opus 5.6 ke bucket Anda, dan [pelanggan yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#legacy-zdr-eligibility) dapat memperoleh ZDR pada model ini tanpa bucket. Bahkan jika Anda memiliki bucket, minta tim akun Anthropic Anda untuk mengonfirmasi ZDR untuk model ini sebelum Anda mengandalkannya.

Anthropic tidak mengenakan biaya untuk EFS, dan EFS tidak mengubah perilaku model, harga API, atau batas laju. Penyedia cloud Anda menagih Anda untuk penyimpanan Anda seperti biasa, termasuk operasi baca, operasi tulis, dan data egress.

EFS mencakup permintaan ke Messages API dalam workspace yang dikonfigurasi untuk EFS, apa pun modelnya. EFS tidak mencakup data yang disimpan oleh fitur Claude Platform untuk penggunaannya sendiri, bahkan dalam permintaan Messages API. Contohnya adalah container eksekusi kode, unggahan Files API, hasil Batch API, dan sesi Claude Managed Agents. Lihat [Data dan retensi](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq#data-and-retention) di FAQ.

<Warning>
  EFS bukan merupakan [layanan yang memenuhi syarat HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness) dan tidak tercakup dalam Business Associate Agreement (BAA) Anda. Jangan mengirimkan informasi kesehatan yang dilindungi (PHI) ke workspace yang menggunakan EFS.
</Warning>

## Dapatkan akses

Di Claude Platform, menerima ketentuan memberikan akses ke EFS hanya kepada organisasi yang [tidak memproses “protected health information” (informasi kesehatan yang dilindungi), atau PHI](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#phi). Memiliki “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan Anthropic tidak mengubah hal tersebut. Jika Anda memiliki BAA, EFS saat ini tidak tersedia di Claude Models on Google Cloud (Google managed) atau Amazon Bedrock.

Jika perusahaan Anda memiliki “Business Associate Agreement” (Perjanjian Rekanan Bisnis), atau BAA, dengan Anthropic sekaligus Legacy Zero Data Retention (ZDR), [gunakan EFS di organisasi baru](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#baa). Jangan mengonfirmasi bahwa organisasi Anda saat ini bebas dari PHI, baik di Verification Portal maupun melalui tim akun Anda.

Untuk mendapatkan EFS untuk penggunaan organisasi Anda sendiri, ikuti langkah-langkah berikut:

1. Jika halaman [Program](https://platform.claude.com/settings/programs) di Claude Console tidak menampilkan **Enterprise Frontier Safeguards**, [ajukan permohonan Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/apply).
2. Setelah Anthropic mengonfirmasi bahwa organisasi Anda memenuhi syarat, seorang Admin organisasi menerima ketentuan dari halaman [Program](https://platform.claude.com/settings/programs) di Claude Console.
3. Untuk menyiapkan EFS, ikuti [panduan penyiapan EFS untuk platform Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console).

Di [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform), Anda mendapatkan akses melalui tim akun Anthropic Anda.

Di Amazon Bedrock, Anda mendapatkan akses melalui AWS. Lihat [Enterprise Frontier Safeguards di Amazon Bedrock](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock).

Untuk menawarkan EFS kepada pelanggan Anda sendiri, mulailah dengan [Menawarkan Enterprise Frontier Safeguards kepada pelanggan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms).

## Di Claude Platform, EFS berlaku untuk seluruh workspace

Setelah EFS mulai berlaku untuk sebuah workspace, EFS berlaku untuk setiap permintaan ke setiap model dalam workspace tersebut, termasuk model yang tidak memerlukan retensi data.

Untuk menggunakan EFS hanya bagi sebagian lalu lintas, gunakan workspace yang terpisah. [Kunci API pengembang](https://platform.claude.com/docs/id/manage-claude/workspaces#api-keys-and-resource-scoping) atau ID workspace yang Anda kirim menentukan workspace mana yang digunakan oleh sebuah permintaan. Workspace baru membiarkan workspace Anda yang sudah ada beserta kunci API pengembangnya tetap seperti semula.

## Enterprise Data Controls

Di Claude Platform, menerima [ketentuan EFS dan Enterprise Data Controls](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#get-access) memberi Anda keduanya. Dengan Enterprise Data Controls, Anda dapat [menggunakan kunci yang dikelola pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-managed-keys) atau [menonaktifkan Anthropic Human Review](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review) pada penyimpanan yang dikelola Anthropic. Masing-masing dapat mengaktifkan [Access Transparency](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#check-access-transparency).

## Lihat juga

<CardGroup cols={2}>
  <Card title="Siapkan penyimpanan milik pelanggan" icon="database" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage">
    Simpan data keselamatan tersegel Anda di penyimpanan di akun cloud Anda sendiri.
  </Card>

  <Card title="Tinjau Safety Cases" icon="file" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases">
    Terima, selidiki, dan tanggapi Safety Cases yang dikirimkan Anthropic.
  </Card>

  <Card title="Gunakan kunci yang dikelola pelanggan" icon="lock" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/customer-managed-keys">
    Enkripsi data Anda dengan kunci yang Anda simpan di layanan manajemen kunci Anda sendiri, dengan EFS atau dengan penyimpanan yang dikelola Anthropic.
  </Card>

  <Card title="Gunakan Cyber Verification Program" icon="shield" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/cyber-verification-program">
    Temukan di mana program ini berfungsi dengan EFS, dan apa yang dibutuhkannya.
  </Card>
</CardGroup>

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Panduan penyiapan" icon="settings" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console">
    Dapatkan akses dan siapkan EFS di platform yang Anda gunakan.
  </Card>

  <Card title="FAQ Enterprise Frontier Safeguards" icon="book" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq">
    Jawaban atas pertanyaan umum tentang EFS.
  </Card>
</CardGroup>
