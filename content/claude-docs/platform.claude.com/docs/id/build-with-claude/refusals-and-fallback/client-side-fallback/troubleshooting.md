---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback/troubleshooting
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: b5a63bde5f923f9dc65fbc5895c2b154b3a46e3fa0fbb2c8858c1faced83cd1d
---

---
title: Pemecahan masalah fallback sisi klien
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback/troubleshooting
description: Perbaikan untuk penolakan yang tidak dicoba ulang oleh middleware dan untuk error pada percobaan ulang.
featureMetadata:
  status: beta
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-haiku-5-5
  supportedPlatforms:
    Claude API: beta
    Amazon Bedrock: beta
    Amazon Bedrock (bedrock-runtime): beta
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

## Middleware tidak pernah mencoba ulang

Panggil metode Messages beta, seperti `client.beta.messages.create`. Panggilan di luar namespace beta diteruskan tanpa diubah. Daftar fallback yang kosong juga menonaktifkan middleware.

## Stream berakhir dengan penolakan, sementara masih ada model fallback tersisa

Coba ulang permintaan tanpa streaming atau tangani penolakan tersebut sendiri. Dalam stream, middleware memerlukan token kredit untuk melanjutkan, dan beberapa penolakan tidak memilikinya. [Referensi fallback sisi klien](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback/reference#streaming) mencantumkan kasus-kasus untuk setiap SDK.

## Setiap giliran kembali ke model pertama

Teruskan objek state yang sama pada setiap permintaan dalam percakapan. Tanpanya, tidak ada yang mencatat model mana yang menjawab.

## SDK menyatakan bahwa `fallbacks` tidak didukung dengan middleware

Hapus `fallbacks` dari permintaan atau kirimkan dari klien tanpa middleware. Keduanya melakukan tugas yang sama, sehingga SDK memunculkan error sebelum mengirim permintaan.

## Percobaan ulang gagal dengan error 400

Pada entri fallback, berikan nilai lain untuk field yang disebutkan oleh error, atau `null` untuk menghapusnya. Percobaan ulang mengirimkan pengaturan asli Anda, dan model fallback mungkin tidak menerimanya. `speed: "fast"` adalah penyebab umum, dan [Fallback dengan mode cepat](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fast-mode#client-side-fallback) memiliki perbaikannya. Untuk `thread_fingerprint_mismatch`, ikuti [Thread pesan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback/reference#message-threads) di Referensi fallback sisi klien.

## Pengaturan entri diabaikan dalam stream

Tetapkan nilai pada permintaan atau nonaktifkan streaming untuk permintaan tersebut. SDK TypeScript, C#, Java, dan Ruby hanya menerapkan `model` dan `speed` dari sebuah entri dalam stream.

## SDK menyatakan bahwa indeks state berada di luar batas

Gunakan state terpisah untuk setiap klien. State tersebut dibagikan dengan middleware yang memiliki daftar lebih panjang.

## Tips debugging

* **Baca respons:** `model` dan blok `fallback` menunjukkan model mana yang dijalankan.
* **Baca penggunaan:** Untuk [memeriksa bahwa kredit telah diterapkan](https://platform.claude.com/docs/id/build-with-claude/fallback-credit#check-that-the-credit-applied), baca `usage.fallback_credit` pada respons non-streaming.
* **Catat setiap percobaan:** [Middleware SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/middleware) yang didaftarkan setelah middleware ini melihat setiap permintaan.

## Selengkapnya tentang fallback sisi klien

<CardGroup cols={2}>
  <Card title="Fallback sisi klien" icon="code" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback">
    Minta SDK mencoba ulang permintaan yang ditolak pada model-model yang Anda cantumkan.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Referensi fallback sisi klien" icon="file" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback/reference">
    Nama dan opsi middleware di setiap SDK, aturan percobaan ulangnya, dan perbedaannya menurut bahasa.
  </Card>
</CardGroup>
