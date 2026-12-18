---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/requirements
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 1b779fa63ba2e156ceab61a4d0b6a756787e699250a54ab198698801679c7e64
---

---
title: Persyaratan untuk penawaran promptable dan non-promptable
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/requirements
description: Pelanggan akhir mana yang dapat dilayani oleh setiap jenis penawaran, berapa banyak profil pengguna yang dibutuhkan setiap jenis, dan aturan organisasi yang berlaku untuk keduanya.
---

Persyaratan ini berlaku ketika Anda menawarkan [Enterprise Frontier Safeguards (EFS)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) kepada pelanggan Anda sendiri (“pelanggan akhir”). Sebagian besar persyaratan ini bergantung pada apakah suatu penawaran bersifat promptable, sebagaimana dijelaskan dalam [Penawaran promptable dan non-promptable](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings). Untuk zero data retention (ZDR), mulailah dengan [Memeriksa pelanggan akhir mana yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility) sebagai gantinya.

Untuk penawaran non-promptable di [platform cloud](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms), termasuk Claude Platform on AWS, tanyakan kepada tim akun Anda persyaratan mana yang berlaku sebelum Anda membuat profil pengguna apa pun. [Ketersediaan EFS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#availability) menjelaskan dari mana harus memulai di platform Anda.

## Pelanggan akhir yang dapat Anda layani

Untuk setiap penawaran, klasifikasi menentukan pelanggan akhir mana yang dapat Anda layani dengan EFS:

* **Promptable:** Anda hanya dapat melayani [pelanggan akhir yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#confirm-eligibility). Mereka harus memenuhi syarat saat Anda pertama kali melayani mereka.
* **Non-promptable:** Di Claude Platform, Anda dapat melayani semua pelanggan akhir dari penawaran tersebut. Hanya pelanggan akhir yang [menyimpan data keselamatan mereka sendiri](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket) dan [meninjau Safety Cases mereka sendiri](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases) yang harus memenuhi syarat.

Anda tetap dapat melayani [pelanggan akhir lainnya](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms#other-customers) dari penawaran promptable dengan retensi data standar dan peninjauan manusia, sebagaimana dijelaskan dalam [Covered models](https://support.claude.com/en/articles/15425695-covered-models).

## Profil pengguna

Untuk setiap penawaran, klasifikasi menentukan berapa banyak [profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles) yang Anda butuhkan:

* **Promptable:** Gunakan hanya satu profil pengguna untuk setiap pelanggan akhir, atau [dua jika mereka menyediakan Claude kepada pelanggan mereka sendiri](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-who-serve-claude).
* **Non-promptable:** Di Claude Platform, [satu profil pengguna](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-whole-application) yang ditandai sebagai non-promptable dapat mencakup semua pelanggan akhir dari penawaran tersebut kecuali mereka yang [harus memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/requirements#end-customers). Buat profil pengguna terpisah untuk masing-masing dari mereka.

[Pembatasan atau pemblokiran](https://platform.claude.com/docs/id/manage-claude/user-profiles/how-user-profiles-work) pada profil pengguna bersama akan memengaruhi setiap pelanggan akhir yang dicakupnya. Jangan mengirim lalu lintas penawaran promptable di bawah profil pengguna bersama, bahkan jika satu produk memiliki kedua jenis penawaran.

Profil pengguna pelanggan akhir seharusnya tidak berubah. Jika Anda perlu mengubahnya, jangan mengubahnya lebih dari satu kali dalam periode 30 hari mana pun.

[Membuat profil pengguna dan mengatribusikan permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests) menunjukkan cara mengirim ID profil pengguna pada setiap permintaan.

## Organisasi

Gunakan organisasi eksternal untuk melayani semua pelanggan akhir Anda. Pisahkan organisasi tersebut dari organisasi yang Anda gunakan secara internal. Penawaran promptable dan non-promptable dapat berbagi organisasi eksternal tersebut.

Dalam kasus-kasus berikut, layani pelanggan akhir Anda dari proyek atau akun terpisah sebagai gantinya. Kedua jenis penawaran dapat berbagi proyek atau akun tersebut:

* **Claude Models on Google Cloud (Google managed):** Proyek terpisah
* **Amazon Bedrock:** Akun terpisah

[Menggunakan profil pengguna di platform cloud](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms) menjelaskan tempat untuk membuat profil pengguna dalam kasus-kasus ini.

## Referensi

<CardGroup cols={2}>
  <Card title="Contoh penawaran promptable dan non-promptable" icon="table" href="https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/examples">
    Penawaran umum dari setiap jenis.
  </Card>

  <Card title="Guardrail yang membuat penawaran menjadi non-promptable" icon="shield" href="https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings/guardrails">
    Tegakkan batasan penawaran non-promptable.
  </Card>
</CardGroup>
