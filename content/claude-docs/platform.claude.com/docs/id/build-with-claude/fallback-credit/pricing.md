---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/fallback-credit/pricing
fetched_at: 2026-12-29T02:19:26.015953Z
sha256: 0c068022e9cf586d8e454f938c8640a0d4cb18f1fde31f436047debf6cfe8460
---

---
title: Harga kredit fallback
url: https://platform.claude.com/docs/id/build-with-claude/fallback-credit/pricing
description: Apa yang dikurangi oleh kredit dari tagihan percobaan ulang, dan di mana respons menunjukkannya.
featureMetadata:
  status: beta
  betaHeader: fallback-credit-2026-07-01
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
  supportedPlatforms:
    Claude API: beta
    Amazon Bedrock:
      availability: beta
      note: Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, token terikat pada identitas pemanggil Anda (tidak ada workspace).
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, token terikat pada identitas pemanggil Anda (tidak ada workspace).
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed):
      availability: beta
      note: Di Claude Models on Google Cloud (Google managed) dan Amazon Bedrock, token terikat pada identitas pemanggil Anda (tidak ada workspace).
    Microsoft Foundry: beta
---

## Tarif

“Fallback credit” (kredit fallback) tidak dikenakan biaya. Pada percobaan ulang, token yang dibaca oleh permintaan yang ditolak dari cache-nya ditagih dengan harga baca cache model fallback, bukan harga tulisnya. Semua hal lainnya ditagih dengan [harga model](https://platform.claude.com/docs/id/about-claude/pricing#model-pricing) yang biasa.

## Cara penggunaan dihitung

Kredit memindahkan token di antara dua field `usage` pada percobaan ulang. `cache_creation_input_tokens` menjadi lebih rendah, dan `cache_read_input_tokens` menjadi lebih tinggi dengan jumlah yang sama. Hanya tagihan yang berubah: cache tetap ditulis, sehingga giliran berikutnya pada model tersebut dapat membacanya.

* Jumlahnya diukur pada prompt sebagaimana model fallback menghitungnya dan tidak pernah melebihi apa yang dibaca oleh permintaan yang ditolak dari cache-nya.
* Jumlahnya bisa nol pada token yang ditukarkan, misalnya ketika cache model fallback sudah menyimpan prompt tersebut.
* Kredit menilai cache dengan harga tulis 5 menit.
* Respons parsial yang Anda kirim kembali ditagih sebagai input biasa.
* Kredit tidak mengembalikan biaya penolakan atau alat server yang dijalankan sebelumnya. [Harga penolakan dan fallback](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/pricing) menjelaskan penolakan mana yang ditagih.
* Percobaan ulang yang ditolak oleh API dengan error tidak ditagih. Percobaan ulang yang dilayani dengan harga normal tidak akan pernah dikreditkan di kemudian hari.

## Contoh perhitungan

Misalkan sebuah permintaan membaca 100.000 token dari cache Claude Opus 5.5 dan ditolak. Anda mencoba ulang pada Claude Opus 4.8, di mana prompt memiliki jumlah yang sama. Harga dalam USD.

| Percobaan ulang | Token yang di-cache ditagih sebagai | Biaya token tersebut |
| ----- | ----- | ----- |
| Tanpa token | Penulisan cache 5 menit, dengan $6,25 per juta | $0,625 |
| Dengan token | Pembacaan cache, dengan $0,50 per juta | $0,05 |

## Mengendalikan pengeluaran

* **Kirim beta pada setiap permintaan yang mungkin ditolak:** Penolakan hanya memiliki token jika permintaannya menyertakan beta.
* **Coba ulang dalam 5 menit:** Setelah itu, token kedaluwarsa dan percobaan ulang membayar harga tulis.
* **Lanjutkan jika memungkinkan:** Model fallback hanya menulis sisa jawaban, dan alat server yang sudah selesai tidak ditagih lagi.
* **Pantau percobaan ulang best-effort:** Percobaan ulang tersebut berhasil dengan harga normal ketika token gagal. Catat `usage.fallback_credit.status.reason` untuk menemukan penyebabnya.

## Selengkapnya tentang kredit fallback

<CardGroup cols={2}>
  <Card title="Kredit fallback" icon="scales" href="https://platform.claude.com/docs/id/build-with-claude/fallback-credit">
    Coba ulang permintaan yang ditolak pada model lain tanpa membayar untuk melakukan cache percakapan dua kali.
  </Card>

  <Card title="Pemecahan masalah kredit fallback" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/fallback-credit/troubleshooting">
    Perbaikan untuk token yang hilang, kredit yang tidak diterapkan, dan setiap error yang dapat dikembalikan oleh percobaan ulang.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Penukaran kredit fallback" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption">
    Kapan penolakan memiliki token kredit, apa yang harus dicocokkan oleh percobaan ulang, dan bagaimana setiap mode dan platform menanganinya.
  </Card>
</CardGroup>

## Contoh

<CardGroup cols={2}>
  <Card title="Memulihkan dari percobaan ulang kredit fallback yang ditolak" icon="scales" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/recovering-from-a-rejected-fallback-credit-retry">
    Turun bertahap melalui percobaan ulang yang lebih sederhana ketika API menolak token kredit, tanpa menjalankan alat server dua kali.
  </Card>
</CardGroup>
