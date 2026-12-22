---
source: platform
url: https://platform.claude.com/docs/id/about-claude/models/choosing-a-model
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 2cd3a7f8930665014af0f25ef128852f307cca867e5c2ba1b5784c42ec87dd9b
---

---
title: Memilih model yang tepat
url: https://platform.claude.com/docs/id/about-claude/models/choosing-a-model
description: Memilih model Claude berarti menyeimbangkan kemampuan, kecepatan, dan biaya. Panduan ini membahas pertanyaan yang perlu diajukan, dua cara untuk memilih model awal, dan cara menguji pilihan tersebut.
---

## Tetapkan kriteria utama

Sebelum Anda memilih model Claude, pertimbangkan faktor-faktor berikut:

* **Kemampuan:** Fitur dan kemampuan apa yang dibutuhkan aplikasi Anda?
* **Kecepatan:** Seberapa cepat model perlu merespons dalam aplikasi Anda? [Fast mode](https://platform.claude.com/docs/id/build-with-claude/fast-mode) (mode cepat) memberikan kecepatan output hingga 2,5x lebih tinggi dengan harga premium pada [model yang didukung](https://platform.claude.com/docs/id/build-with-claude/fast-mode#supported-models).
* **Biaya:** Berapa anggaran Anda untuk penggunaan pengembangan maupun produksi?

[Beberapa model Claude](https://platform.claude.com/docs/id/build-with-claude/effort#feature-availability) mendukung parameter [effort](https://platform.claude.com/docs/id/build-with-claude/effort) yang menukar kecerdasan dengan kecepatan dan biaya. Menyetel effort sering kali lebih efektif daripada berganti model. Mulailah dari [tingkat effort yang direkomendasikan](https://platform.claude.com/docs/id/build-with-claude/effort#recommended-effort-levels) untuk model Anda, lalu sesuaikan berdasarkan eval Anda.

***

## Pilih model terbaik untuk memulai

Ada dua pendekatan umum yang dapat Anda gunakan untuk mulai menguji model Claude mana yang paling sesuai dengan kebutuhan Anda.

### Opsi 1: Mulai dengan mengutamakan efisiensi

Untuk banyak aplikasi, memulai dengan model yang lebih cepat dan lebih hemat biaya seperti Claude Haiku 5.5 dapat menjadi pendekatan yang optimal:

1. Mulai implementasi dengan Claude Haiku 5.5.
2. Uji kasus penggunaan Anda secara menyeluruh.
3. Evaluasi apakah kinerjanya memenuhi kebutuhan Anda.
4. Tingkatkan hanya jika diperlukan untuk kesenjangan kemampuan tertentu.

Pendekatan ini memungkinkan iterasi yang cepat dan biaya pengembangan yang lebih rendah, serta sering kali sudah memadai untuk banyak aplikasi umum. Pendekatan ini paling cocok untuk:

* Pembuatan prototipe dan pengembangan awal
* Aplikasi dengan persyaratan latensi yang ketat
* Implementasi yang sensitif terhadap biaya
* Tugas bervolume tinggi yang sederhana

### Opsi 2: Mulai dengan mengutamakan kemampuan

Untuk tugas kompleks di mana kecerdasan paling penting, mulailah dengan model yang sangat mumpuni, lalu optimalkan untuk efisiensi:

1. Implementasikan dengan Claude Opus 5.6.
2. Optimalkan prompt Anda dengan panduan di [Menulis prompt untuk Claude Opus 5.6](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6).
3. Evaluasi apakah kinerjanya memenuhi kebutuhan Anda.
4. Seiring Anda menyempurnakan alur kerja, cobalah tingkat [effort](https://platform.claude.com/docs/id/build-with-claude/effort) yang lebih rendah atau model yang lebih efisien.
5. Jika eval Anda pada effort `xhigh` atau `max` masih kurang memadai untuk penalaran yang menuntut atau pekerjaan agentik jangka panjang, beralihlah ke [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview).

Pendekatan ini paling cocok untuk:

* Tugas penalaran yang kompleks
* Aplikasi ilmiah atau matematis
* Tugas yang memerlukan pemahaman bernuansa
* Aplikasi di mana akurasi lebih penting daripada pertimbangan biaya
* Coding tingkat lanjut dan pekerjaan agentik dengan otonomi tinggi

Model-model berikut cocok untuk pendekatan ini:

* **Claude Opus 5.6** (`claude-opus-5-6`) dibangun untuk coding agentik dan pekerjaan pengetahuan yang berjalan lama.
* **Claude Fable 5.2** (`claude-fable-5-2`) adalah model Anthropic paling mumpuni yang terbuka untuk semua pelanggan. Model ini dibangun untuk penalaran yang menuntut dan pekerjaan agentik jangka panjang.
* **Claude Mythos 5.2** (`claude-mythos-5-2`) memiliki kemampuan yang sama dengan Claude Fable 5.2. Model ini hanya tersedia bagi organisasi yang telah diverifikasi melalui program verifikasi Anthropic, seperti [Cyber Verification Program](https://support.claude.com/en/articles/14604842).

Ketiga model tersebut memiliki [adaptive thinking](https://platform.claude.com/docs/id/build-with-claude/thinking) (pemikiran adaptif) yang selalu aktif. Untuk jendela konteks, batas output, dan harganya, lihat tabel [Semua model](https://platform.claude.com/docs/id/models/overview#all-models).

Sebelum Anda memindahkan kode yang sudah ada ke salah satu model ini, periksa [Panduan migrasi](https://platform.claude.com/docs/id/about-claude/models/migration-guide) untuk perubahan yang merusak kompatibilitasnya. Jika organisasi Anda memiliki perjanjian “zero data retention” (retensi data nol), atau ZDR, periksa [persyaratan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) model tersebut sebelum Anda menggunakannya.

## Matriks pemilihan model

Sebagian besar beban kerja dimulai dengan Claude Opus 5.6.

| Ketika Anda membutuhkan... | Pertimbangkan untuk memulai dengan... | Contoh kasus penggunaan |
| ----- | ----- | ----- |
| Kemampuan tertinggi yang tersedia | Claude Fable 5.2 | Sesi agen yang berjalan berjam-jam, riset mendalam multilangkah, analisis yang dituntaskan hingga menjadi dokumen, spreadsheet, atau deck yang selesai |
| Coding agentik yang kompleks dan pekerjaan enterprise | Claude Opus 5.6 | Agen coding otonom yang berjalan berjam-jam, refactoring skala besar, rekayasa sistem yang kompleks, alur kerja yang banyak melibatkan visi, penggunaan komputer |
| Kecepatan dan kemampuan untuk beban kerja coding, agen, dan enterprise dengan cakupan yang jelas | Claude Sonnet 5.6 | Perbaikan bug, pembuatan kode yang terarah, analisis data, pembuatan konten, pemahaman visual, penggunaan alat agentik |
| Latensi dan harga terendah | Claude Haiku 5.5 | Aplikasi real-time, pemrosesan cerdas bervolume tinggi, deployment yang sensitif terhadap biaya yang membutuhkan penalaran kuat, tugas subagen |

***

## Putuskan apakah perlu meningkatkan atau mengganti model

Untuk memutuskan apakah perlu meningkatkan atau mengganti model:

1. [Buat tes benchmark](https://platform.claude.com/docs/id/test-and-evaluate/develop-tests) yang spesifik untuk kasus penggunaan Anda. Memiliki set evaluasi yang baik adalah langkah terpenting dalam proses ini.

2. Menguji dengan prompt dan data aktual Anda.

3. Membandingkan kinerja antarmodel untuk:

   * Akurasi respons
   * Kualitas respons
   * Penanganan kasus tepi (edge case)

4. Menimbang tradeoff antara kinerja dan biaya.

## Gabungkan model

Strategi multimodel memasangkan model berbiaya lebih rendah dengan model frontier sehingga sebagian besar token ditagih dengan tarif yang lebih rendah. Dua pola yang umum adalah eksekutor yang mengeskalasi keputusan sulit ke penasihat, dan orkestrator yang mendelegasikan pekerjaan massal ke pekerja berbiaya lebih rendah. Lihat [Mengoptimalkan biaya dan kecerdasan](https://platform.claude.com/docs/id/about-claude/models/optimizing-for-cost-and-intelligence) untuk kedua strategi tersebut, contoh terukur, dan opsi implementasi.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Bagan perbandingan model" icon="settings" href="https://platform.claude.com/docs/id/models/overview">
    Lihat spesifikasi dan harga terperinci untuk model Claude terbaru
  </Card>

  <Card title="Yang baru di Claude Fable 5.2" icon="sparkle" href="https://platform.claude.com/docs/id/models/fable-5-2/whats-new-fable-5-2">
    Model Fable terbaru: perubahan yang merusak kompatibilitas, dukungan fitur, dan harga
  </Card>

  <Card title="Yang baru di Claude Opus 5.6" icon="sparkle" href="https://platform.claude.com/docs/id/models/opus-5-6/whats-new-opus-5-6">
    Model Opus terbaru: perubahan yang merusak kompatibilitas, perbedaan perilaku, dan dukungan fitur
  </Card>

  <Card title="Yang baru di Claude Sonnet 5.6" icon="sparkle" href="https://platform.claude.com/docs/id/models/sonnet-5-6/whats-new-sonnet-5-6">
    Model Sonnet terbaru: perubahan yang merusak kompatibilitas, perbedaan perilaku, dan dukungan fitur
  </Card>

  <Card title="Yang baru di Claude Haiku 5.5" icon="sparkle" href="https://platform.claude.com/docs/id/models/haiku-5-5/whats-new-haiku-5-5">
    Model Haiku terbaru: perubahan yang merusak kompatibilitas, fitur baru, dan perbedaan perilaku
  </Card>

  <Card title="Mulai membangun" icon="code" href="https://platform.claude.com/docs/id/get-started">
    Mulai dengan panggilan API pertama Anda
  </Card>
</CardGroup>
