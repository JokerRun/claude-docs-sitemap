---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/guardrails
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 46523cff5a1404cb84c5bb0845e07c6422f857321a7caa7cbb2b10db9071d416
---

---
title: Guardrail yang membuat penawaran menjadi non-promptable
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/guardrails
description: Guardrail yang membatasi instruksi atau output dan menjaga agar batasan tersebut tetap berfungsi, sehingga penawaran tetap non-promptable.
---

Agar dianggap non-promptable, sebagaimana didefinisikan dalam [Penawaran promptable dan non-promptable](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings), sebuah penawaran memerlukan batasan yang ditegakkan oleh produk Anda. Prompt sistem membantu, tetapi prompt saja tidak cukup. Produk Anda juga harus membatasi apa yang dapat dikirim oleh pelanggan akhir, apa yang dapat mereka lihat, atau keduanya.

## Guardrail yang membatasi output

* **Kembalikan data Anda sendiri, bukan teks bebas:** Gunakan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) agar Claude mengembalikan nilai untuk dicari oleh kode Anda, seperti ID produk. Bidang teks terbuka dalam skema bukanlah batasan. Jika Anda menggunakan kunci yang dikelola pelanggan, periksa [apa yang dinonaktifkan atau diubah olehnya](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-platform#turned-off-or-changed), karena hal itu mencakup output terstruktur pada beberapa model.
* **Gunakan sumber yang Anda kendalikan:** Jika produk membalas dalam bentuk kalimat, pastikan Claude menjawab hanya dari konten Anda sendiri. Periksa setiap balasan terhadap konten tersebut dengan [kutipan](https://platform.claude.com/docs/id/build-with-claude/citations) sebelum Anda menampilkannya. Anda tidak dapat menggabungkan kutipan dengan output terstruktur dalam satu permintaan.

## Guardrail yang membatasi instruksi

* **Tulis sendiri setiap instruksi:** Jangan izinkan pelanggan akhir mengubah prompt sistem, memilih alat Claude, atau menambahkan “instruksi kustom”, bahkan sebagai opsi.
* **Lindungi dari instruksi tersembunyi:** File, transkrip, dan halaman web dapat membawanya. Ikuti panduan tentang [injeksi prompt tidak langsung](https://platform.claude.com/docs/id/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks#indirect-prompt-injection) dan hubungkan hanya alat dan data yang dibutuhkan oleh tugas.

## Guardrail yang menjaga batasan tetap berfungsi

* **Saring permintaan dan balasan:** Gunakan model ringan untuk memeriksa apa yang dikirim oleh pelanggan akhir dan apa yang dikembalikan oleh Claude. Tolak apa pun di luar tugas. [Memitigasi jailbreak dan injeksi prompt](https://platform.claude.com/docs/id/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks) menunjukkan cara memeriksa apa yang dikirim oleh pelanggan akhir.
* **Periksa cara untuk mengakali:** Periksa apakah ada cara lain untuk menjangkau Claude tanpa melalui batasan tersebut. Misalnya, jika aplikasi web Anda memiliki batasan tetapi API Anda tidak, penawaran tersebut mungkin masih promptable.
* **Uji batasan:** Cobalah untuk menembus batasan sebelum peluncuran dan sekali lagi ketika model, prompt, atau sebuah fitur berubah. Simpan catatan hasilnya.
* **Pantau batasan:** Awasi balasan yang melampaui batasan. Batasi atau blokir orang yang berulang kali mencoba mengakalinya.
* **Perbaiki celah dalam batasan:** Jika Anda tidak dapat segera memperbaiki suatu celah, perlakukan penawaran tersebut sebagai promptable. [Persyaratan untuk penawaran promptable dan non-promptable](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/requirements) mencantumkan apa yang disyaratkan oleh penawaran promptable.

## Referensi lainnya

<CardGroup cols={2}>
  <Card title="Contoh penawaran promptable dan non-promptable" icon="table" href="https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/examples">
    Penawaran umum dari setiap jenis.
  </Card>
</CardGroup>

## Topik terkait

<CardGroup cols={2}>
  <Card title="Persyaratan untuk penawaran promptable dan non-promptable" icon="list" href="https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/requirements">
    Apa yang disyaratkan setiap klasifikasi.
  </Card>

  <Card title="Agen dukungan pelanggan" icon="robot" href="https://platform.claude.com/docs/id/about-claude/use-case-guides/customer-support-chat">
    Bangun asisten dukungan yang tetap sesuai topik.
  </Card>
</CardGroup>
