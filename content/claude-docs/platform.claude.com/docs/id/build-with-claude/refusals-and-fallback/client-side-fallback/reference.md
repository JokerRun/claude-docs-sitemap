---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback/reference
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 9247efb5ea94a317266040ecb2d1c1ca7d74396ac48acc3728befb15b75726d7
---

---
title: Referensi fallback sisi klien
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback/reference
description: Nama dan opsi middleware di setiap SDK, aturan percobaan ulangnya, dan perbedaannya di setiap bahasa.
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

## Nama

| SDK | Middleware | State | Teruskan state dengan |
| ----- | ----- | ----- | ----- |
| Python | `BetaRefusalFallbackMiddleware` | `BetaFallbackState()` | `with state:` |
| TypeScript | `betaRefusalFallbackMiddleware()` | `new BetaFallbackState()` | Opsi permintaan `fallbackState` |
| C# | `BetaRefusalFallbackHandler` | `BetaFallbackState.Create()` | `using (state.Use())` |
| Go | `betafallback.BetaRefusalFallbackMiddleware()` | `&betafallback.BetaFallbackState{}` | `betafallback.WithBetaFallbackState(state)` |
| Java | `BetaRefusalFallbackInterceptor` | `BetaFallbackState.create()` | `RequestOptions.builder().fallbackState(state)` |
| PHP | `RefusalFallbackMiddleware` | `new BetaFallbackState()` | Opsi permintaan `fallbackState` atau `state` pada konstruktor |
| Ruby | `Anthropic::BetaRefusalFallbackMiddleware` | `Anthropic::BetaFallbackState.new` | `request_options: {fallback_state: state}` |

SDK Rust dan CLI `ant` tidak memiliki middleware ini.

## Opsi

| Opsi | SDK | Default | Deskripsi |
| ----- | ----- | ----- | ----- |
| Daftar fallback | Semua | Tidak ada | Entri dengan bentuk [entri `fallbacks`](https://platform.claude.com/docs/id/api/beta/messages/create#create.fallbacks), dicoba secara berurutan. Daftar kosong menonaktifkan middleware |
| `betas` | Python, TypeScript, C#, Java, Ruby | `fallback-credit-2026-07-01` | Beta yang ditambahkan ke setiap permintaan yang ditangani middleware. Daftar kosong tidak mengirim beta apa pun, dan penolakan kemudian tidak memiliki token kredit |
| `onError` | TypeScript | Mencatat error ke log | Dipanggil ketika penolakan yang di-stream mencapai kode Anda, dengan `kind` diatur ke `no_credit_token`, `chain_exhausted`, atau `request_failed` |
| `onFallback` | PHP | Tidak ada | Dipanggil sebelum setiap percobaan ulang, dengan pesan yang ditolak, entri, dan indeksnya |

SDK Go dan PHP selalu mengirim `fallback-credit-2026-07-01`.

## Permintaan yang ditanganinya

* Middleware menangani panggilan Create a Message melalui namespace beta, dengan atau tanpa streaming. Panggilan lain diteruskan tanpa diubah. Klien PHP untuk Amazon Bedrock (`bedrock-mantle`) dan Microsoft Foundry tidak memiliki namespace beta, jadi tulis sendiri percobaan ulangnya di sana.
* Middleware hanya mencoba ulang pada `stop_reason: "refusal"`, dalam kategori apa pun. Error pada permintaan pertama dikembalikan seperti biasa.
* Permintaan yang mengatur `fallbacks` memunculkan error SDK sebelum apa pun dikirim.
* Percobaan ulang hanya dijalankan melalui middleware yang didaftarkan setelah middleware ini. Daftarkan middleware pada klien agar menerima permintaan sebelum klien platform cloud menulis ulang permintaan tersebut.

## Entri

Setiap percobaan ulang dimulai dari permintaan asli Anda dan menerapkan satu entri. Entri tidak pernah dibangun di atas satu sama lain.

| Dalam entri | Dalam percobaan ulang |
| ----- | ----- |
| Field dengan nilai | Menggantikan nilai permintaan |
| Field yang diatur ke `null` | Dihapus |
| Field yang tidak disertakan | Nilai permintaan |
| `output_config` | Tiga aturan yang sama, untuk setiap subfield |

* Daftar tidak memiliki batas panjang dan dapat menyebutkan model apa pun. Model di luar [model fallback yang diizinkan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models) menjawab dengan harga normal, tanpa kredit.
* Middleware tidak menyesuaikan pengaturan untuk model fallback, sehingga tingkat effort atau `speed` yang tidak didukung mengembalikan error 400 dari model tersebut. Atur keduanya pada entri.
* `thinking: {"type": "between_tools"}` adalah pengecualian. Nilai ini dikirim sebagai `disabled`, kecuali `thinking` milik entri itu sendiri [berlaku](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback/reference#streaming).
* Permintaan yang tidak menyertakan `thinking` mendapatkan default model fallback, yaitu tanpa pemikiran pada Claude Opus 4.8. Untuk mempertahankan pemikiran, kirim `{"type": "adaptive"}` pada permintaan.
* Token kredit dikirim dengan `mode: "best_effort"`, sehingga token yang gagal tidak menggagalkan percobaan ulang.

## Non-streaming

Middleware mencoba ulang setiap penolakan, dengan atau tanpa token. Pesan yang Anda terima diawali dengan satu blok `fallback` untuk setiap perpindahan, dan `usage`-nya adalah milik permintaan terakhir. Ketika daftar habis, Anda menerima penolakan terakhir tanpa diubah.

| Ketika percobaan ulang mengembalikan error | SDK |
| ----- | ----- |
| Error dimunculkan | Python, TypeScript, Java |
| Error dimunculkan. Setelah error 400, percobaan ulang yang memiliki token terlebih dahulu dikirim sekali lagi tanpa token | Go, PHP |
| Entri berikutnya dijalankan, dan error entri terakhir dimunculkan. Setelah error 400, percobaan ulang dengan token dan field entri selain `model` terlebih dahulu dikirim sekali lagi tanpa token | C# |
| Entri berikutnya dijalankan, dan Anda menerima penolakan jika entri terakhir gagal | Ruby |

SDK PHP menambahkan blok `fallback` hanya untuk percobaan ulang yang membawa token, dan kemudian juga mengisi `usage.iterations`.

## Streaming

Middleware menambahkan event model fallback ke stream yang terbuka: satu `message_start`, blok `fallback` pada setiap perpindahan, dan `usage.iterations` di `message_delta` terakhir. Ketika penolakan mengizinkannya, model fallback melanjutkan output parsial. Jika API menolak bentuk tersebut, middleware mengirim percobaan ulang sekali tanpanya.

| Kasus | Python, Go, PHP | TypeScript, C#, Java, Ruby |
| ----- | ----- | ----- |
| Penolakan dengan token kredit | Dicoba ulang | Dicoba ulang |
| Penolakan tanpa token, sebelum ada output | Dicoba ulang | Dikembalikan kepada Anda |
| Penolakan tanpa token, di tengah jalan | Dikembalikan kepada Anda | Dikembalikan kepada Anda |
| Field entri yang berlaku | Semua | Hanya `model` dan `speed` |

[Kapan penolakan memiliki token](https://platform.claude.com/docs/id/build-with-claude/fallback-credit/redemption#when-a-refusal-has-a-token) mencantumkan kondisinya. Permintaan fallback yang gagal dilewati, dan token berpindah ke entri berikutnya. Jika setiap entri gagal, Anda menerima penolakan.

## Riwayat

Middleware menghapus blok `fallback` dari riwayat sebelum mengirim permintaan, sehingga Anda dapat menyimpan respons tanpa diubah. Klien tanpa middleware mengirimkannya apa adanya, dan API kemudian memerlukan beta `server-side-fallback`.

| SDK | Blok lain yang dihapus dari giliran yang memiliki blok `fallback` |
| ----- | ----- |
| C#, Go, Java | Sebelum blok `fallback` terakhir: blok pemikiran, `connector_text`, setiap `tool_use`, dan setiap `server_tool_use` tanpa hasil |
| Python, TypeScript, Ruby | Tidak ada. Setelah fallback di tengah stream, [hilangkan sendiri blok-blok tersebut](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/responses#send-the-turn-back) |
| PHP | Blok `tool_use` yang belum dijawab, pada permintaan streaming. Hilangkan sendiri blok lainnya |

Blok pemikiran di giliran lain diteruskan tanpa diubah, dan API membuang blok yang tidak dapat dibaca oleh model fallback, sebagaimana tercantum di [Peralihan model mana yang mempertahankan penalaran](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#which-model-switches-keep-reasoning).

## Thread pesan

Middleware mengubah `model` dan mempertahankan `thread`. Sebuah [thread pesan](https://platform.claude.com/docs/id/build-with-claude/message-threads) mempertahankan satu model, sehingga percobaan ulang dari permintaan lanjutan gagal dengan `thread_fingerprint_mismatch`. Kirim permintaan tanpa `thread`. [Tool runner](https://platform.claude.com/docs/id/agents-and-tools/tool-use/tool-runner) menggunakan thread secara default, jadi [nonaktifkan thread](https://platform.claude.com/docs/id/build-with-claude/message-threads#sdk-helper-more).

## State

* State menyimpan posisi entri yang mengambil alih. Permintaan yang berbagi state tersebut dimulai dari entri itu.
* Gunakan satu state untuk setiap percakapan atau untuk cakupan yang lebih luas yang harus berpindah bersama.
* Tanpa state, setiap permintaan dimulai dari model yang Anda minta. Setiap SDK kecuali Go mencatat satu peringatan ke log.
* State berada di memori. Untuk mempertahankannya lintas proses, simpan indeksnya dan atur pada state baru. Indeks ini adalah `index` di Python, TypeScript, PHP, dan Ruby, `Index` di C#, `Index()` dan `SetIndex()` di Go, serta `index()` di Java.
* Indeks adalah posisi, sehingga state yang digunakan dengan daftar yang lebih pendek memunculkan error.

## Selengkapnya tentang fallback sisi klien

<CardGroup cols={2}>
  <Card title="Fallback sisi klien" icon="code" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback">
    Biarkan SDK mencoba ulang permintaan yang ditolak pada model yang Anda cantumkan.
  </Card>

  <Card title="Pemecahan masalah fallback sisi klien" icon="tool" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/client-side-fallback/troubleshooting">
    Perbaikan untuk penolakan yang tidak dicoba ulang oleh middleware dan untuk error pada percobaan ulang.
  </Card>
</CardGroup>
