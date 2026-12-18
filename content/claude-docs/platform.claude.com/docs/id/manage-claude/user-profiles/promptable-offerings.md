---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 5e6a70cabc738c85bb5e058d07cc4a2cb334b15983656354f8eea2c4d52978e1
---

---
title: Penawaran promptable dan non-promptable
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings
description: Klasifikasikan penawaran sebagai promptable atau non-promptable sebelum Anda melayani pelanggan akhir dengan Enterprise Frontier Safeguards atau zero data retention.
---

Penawaran promptable memungkinkan pelanggan Anda sendiri (“pelanggan akhir”) memberikan instruksi terbuka kepada Claude dan mendapatkan output terbuka. Penawaran non-promptable secara andal membatasi instruksi, output, atau keduanya. Jika Anda menawarkan [Enterprise Frontier Safeguards (EFS)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) di Claude Platform melalui asisten pemrograman dan pemeriksaan penipuan, perbedaan tersebut akan menentukan siapa yang dapat dilayani oleh masing-masing. Dengan EFS, asisten pemrograman yang promptable hanya dapat melayani [pelanggan akhir yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#confirm-eligibility), sedangkan pemeriksaan penipuan yang non-promptable juga dapat melayani pelanggan lainnya.

## Kapan penawaran promptable memengaruhi Anda

Perbedaan antara penawaran promptable dan non-promptable menjadi penting ketika Anda menawarkan EFS kepada pelanggan Anda sendiri atau, pada [model tertentu](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements), zero data retention (ZDR). Perbedaan ini paling penting jika Anda:

* Ingin melayani pelanggan akhir yang tidak memenuhi syarat
* Memiliki produk yang menggunakan Claude dengan lebih dari satu cara, seperti rangkuman dan obrolan
* Berencana mengubah apa yang dapat dimasukkan atau dilihat oleh pelanggan akhir

## Cara kerja penawaran promptable

Dalam penawaran promptable, pelanggan akhir memiliki akses yang mendekati akses API umum ke Claude dan menentukan untuk apa Claude digunakan. Itulah sebabnya setiap pelanggan akhir harus [memenuhi syarat untuk EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#confirm-eligibility) saat Anda pertama kali melayani mereka dengan EFS. Aturan yang sama berlaku untuk [kelayakan untuk ZDR](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility). Anda tetap dapat melayani pelanggan akhir lainnya dengan retensi data standar dan peninjauan manusia, sebagaimana dijelaskan dalam [Covered models](https://support.claude.com/en/articles/15425695-covered-models).

Dalam penawaran non-promptable, produk Anda menentukan untuk apa Claude dapat digunakan. Siapa yang harus memenuhi syarat bergantung pada apa yang Anda tawarkan dan di mana:

* **EFS di Claude Platform:** Anda dapat melayani semua pelanggan akhir dari penawaran tersebut. Hanya pelanggan akhir yang [menyimpan data keselamatan mereka sendiri](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket) dan [meninjau Safety Cases mereka sendiri](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases) yang harus memenuhi syarat.
* **EFS di platform cloud, termasuk Claude Platform on AWS:** Mulailah dengan [persyaratan untuk setiap jenis penawaran](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/requirements).
* **ZDR:** Tanyakan kepada tim akun Anda [bagaimana pemeriksaan kelayakan berlaku](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#if-your-end-users-cant-prompt-the-model).

![Empat penawaran, dan apakah masing-masing membatasi instruksi kepada Claude, output dari Claude, atau keduanya](https://platform.claude.com/docs/id/images/promptable-offerings-limits.svg)

Dalam setiap penawaran, instruksi dikirim ke Claude dan output dikembalikan. Asisten pemrograman bersifat promptable: orang meminta apa saja dan mendapatkan kode yang ditulis Claude. Tiga penawaran bersifat non-promptable. Rangkuman rapat membatasi instruksi: Anda yang menulisnya, dan orang mendapatkan ringkasan. Asisten belanja membatasi output: orang bertanya dengan kata-kata mereka sendiri dan hanya mendapatkan entri katalog Anda. Pemeriksaan penipuan membatasi keduanya: orang melakukan pembelian dan melihat "disetujui" atau "ditolak".

Klasifikasi suatu penawaran menentukan pelanggan akhir mana yang dapat Anda layani dan berapa banyak [profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles) yang Anda perlukan. [Persyaratan untuk penawaran promptable dan non-promptable](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/requirements) memuat aturan untuk EFS.

## Mengklasifikasikan penawaran

Klasifikasikan setiap penawaran dalam suatu produk secara terpisah. Jika suatu produk memiliki rangkuman tetap dan obrolan terbuka, obrolan tersebut promptable meskipun rangkumannya tidak.

Untuk mengetahui apakah suatu penawaran promptable, ajukan dua pertanyaan tentang apa yang dapat dilakukan pelanggan akhir dalam penawaran tersebut:

<Steps>
  <Step title="Dapatkah mereka, dengan kata-kata mereka sendiri, memberi tahu Claude apa yang harus dilakukan?">
    * **Ya, instruksi bersifat terbuka:** Mereka dapat mengetik permintaan mereka sendiri, bahkan jika produk Anda menambahkan prompt sistem.
    * **Tidak, instruksi dibatasi:** Mereka mengklik tombol, memilih opsi, atau menyediakan konten, dan hanya Anda yang menulis instruksinya.
  </Step>

  <Step title="Dapatkah mereka mendapatkan apa pun yang mereka minta?">
    * **Ya, output bersifat terbuka:** Mereka dapat membuat Claude menghasilkan hampir apa saja, seperti kode, esai, atau video dari adegan apa pun.
    * **Tidak, output dibatasi:** Mereka hanya mendapatkan apa yang diizinkan produk Anda, seperti entri dari katalog Anda atau jawaban tentang pemesanan mereka sendiri.
  </Step>
</Steps>

Kedua jawaban tersebut memberikan klasifikasi penawaran:

* **Ya untuk keduanya:** Penawaran tersebut promptable.
* **Tidak untuk salah satu atau keduanya:** Penawaran tersebut non-promptable. Jawaban “tidak” hanya berlaku jika produk Anda menegakkannya.

Prompt sistem saja tidak cukup. Produk Anda memerlukan [guardrail yang membuat penawaran menjadi non-promptable](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/guardrails).

Asisten yang hanya mencakup satu bidang, seperti riset hukum, tetap promptable jika pelanggan akhir dapat bertanya dengan kata-kata mereka sendiri dan mendapatkan jawaban Claude sebagaimana ditulis.

Jika Anda tidak yakin, hubungi tim akun Anthropic Anda sebelum Anda meluncurkannya. Jelaskan apa yang dapat dimasukkan pelanggan akhir, apa yang mereka lihat, dan bagaimana Anda menegakkan batasan tersebut. Sampai Anda mendapatkan jawaban, perlakukan penawaran tersebut sebagai promptable.

## Pertimbangan

* **Perubahan produk:** Klasifikasikan kembali suatu penawaran sebelum Anda melakukan salah satu perubahan berikut:

  * Menambahkan kotak obrolan, kolom instruksi kustom, atau API
  * Menampilkan output Claude di tempat yang sebelumnya hanya menampilkan data Anda sendiri
  * Mengizinkan orang mengedit atau memperluas hasil dengan memberikan prompt
  * Menerima jenis konten baru, seperti tautan atau unggahan file

* **Kebijakan Penggunaan:** [Kebijakan Penggunaan](https://www.anthropic.com/legal/aup) berlaku untuk setiap penawaran, baik promptable maupun tidak.

## Referensi

<CardGroup cols={2}>
  <Card title="Contoh penawaran promptable dan non-promptable" icon="table" href="https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/examples">
    Penawaran umum dari setiap jenis.
  </Card>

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
