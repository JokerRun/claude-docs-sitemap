---
source: platform
url: https://platform.claude.com/docs/id/api/errors
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 4161bb1eac347df792fca99021072d8229663339150e9300ec6947dfde669c97
---

---
title: Error Claude API
url: https://platform.claude.com/docs/id/api/errors
description: Pahami kode status HTTP, bentuk respons error, dan ID permintaan yang dikembalikan oleh Claude API, serta tangani error dengan exception bertipe dari SDK.
---

Untuk mengetahui error SDK yang dihasilkan oleh suatu error API, lihat [Tipe error SDK](https://platform.claude.com/docs/id/api/errors#sdk-error-types). Untuk menangkapnya dalam kode Anda, lihat [Menangani error](https://platform.claude.com/docs/id/api/handle-errors). Untuk kegagalan TLS, lihat [Error handshake TLS](https://platform.claude.com/docs/id/api/errors#tls-handshake-errors).

## Error HTTP

API mengikuti format kode error HTTP yang dapat diprediksi:

* 400 - `invalid_request_error`: Terdapat masalah pada format atau konten permintaan Anda. API mungkin juga menggunakan tipe error ini untuk kode status 4XX lain yang tidak tercantum di bagian ini. API juga mengembalikan 400 ketika penggunaan mencapai [batas pengeluaran yang Anda tetapkan](https://platform.claude.com/docs/id/api/rate-limits#setting-your-own-spend-limit) untuk organisasi atau workspace. Batas pada [workspace Claude Code](https://platform.claude.com/docs/id/manage-claude/workspaces#claude-code-workspace) merupakan pengecualian: batas tersebut dapat mengembalikan 429 sebagai gantinya. Jika pesannya menyebutkan masalah pada permintaan Anda, cari masalah tersebut di [Error validasi umum](https://platform.claude.com/docs/id/api/errors#common-validation-errors).

  Pada [model yang lebih baru dari Claude 5.5](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/later-models), output yang tidak pernah cocok dengan skema Anda biasanya mengembalikan 200 dengan `stop_reason: "schema_enforcement_failed"`. Beberapa permintaan mengembalikan error sebagai gantinya. Lihat [Di mana hasilnya berbeda](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/output-that-never-matches#where-the-result-differs).

* 401 - `authentication_error`: Terdapat masalah pada kredensial Anda (misalnya, kunci API yang formatnya salah, telah dicabut, atau kedaluwarsa; lihat [Kedaluwarsa kunci](https://platform.claude.com/docs/id/manage-claude/api-keys#key-expiration)). Di Claude Platform on AWS, ini juga dapat menunjukkan masalah pada kredensial AWS atau tanda tangan SigV4 Anda. Untuk kredensial yang dapat Anda kirim, lihat [Autentikasi](https://platform.claude.com/docs/id/manage-claude/authentication). Untuk membuat kunci, lihat [Dapatkan kunci API Claude Anda](https://platform.claude.com/docs/id/get-api-key).

  Di Claude Models on Google Cloud (Anthropic managed), error 401 dapat berarti ada masalah pada [kredensial Google Cloud](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#authentication) Anda.

  Error 401 yang pesannya diawali dengan `CORS requests are not allowed for this Organization` bukanlah masalah pada kredensial Anda. Permintaan tersebut menyertakan header `Origin`, yang ditambahkan oleh browser, dan sebuah pengaturan pada organisasi atau workspace Anda memblokir permintaan yang dikirim langsung dari browser. Pesan tersebut berlanjut dengan `because of custom retention settings` atau `because of its settings`. Akhiran pertama hanya muncul untuk pengaturan retensi data, seperti “zero data retention” (retensi data nol), atau ZDR. Akhiran kedua muncul untuk setiap pengaturan lain yang memblokir permintaan browser. Tidak ada perubahan pada permintaan browser yang dapat memperbaikinya, jadi kirimkan permintaan dari back end Anda sendiri; lihat [Aplikasi berbasis browser](https://platform.claude.com/docs/id/manage-claude/authentication#browser-based-applications).

* 402 - `billing_error`: Terdapat masalah pada informasi penagihan atau pembayaran Anda. Periksa detail pembayaran Anda di [Claude Console](https://platform.claude.com), atau di AWS Marketplace jika Anda menggunakan Claude Platform on AWS.

* 403 - `permission_error`: Kunci API Anda tidak memiliki izin untuk menggunakan sumber daya yang ditentukan. Periksa akses organisasi dan pengaturan workspace Anda di [Claude Console](https://platform.claude.com).

  Di Claude Code dan Claude Agent SDK, melanjutkan percakapan dari organisasi lain dapat menyebabkan error 403. Untuk perbaikannya, lihat [Error 403 untuk percakapan dari organisasi lain](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#another-organization-403).

  Di Claude Models on Google Cloud (Anthropic managed), Google Cloud memeriksa setiap permintaan sebelum meneruskannya ke Anthropic. Untuk memperbaiki error 403, lakukan hal berikut:

  * Pastikan `claude.googleapis.com` telah diaktifkan di proyek Anda.
  * Pastikan [peran IAM](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles) pemanggil mengizinkan permintaan tersebut.
  * Jika error 403 menyatakan `Permission 'UNKNOWN' denied`, periksa path permintaan. Google Cloud tidak menyediakan rute tersebut, sehingga tidak ada peran IAM yang dapat memperbaikinya.

* 404 - `not_found_error`: Sumber daya yang diminta tidak ditemukan. Periksa path endpoint dan ID sumber daya apa pun di URL permintaan.

* 409 - `conflict_error`: Permintaan bertentangan dengan status sumber daya saat ini. Misalnya, sumber daya dimodifikasi secara bersamaan, atau nilai yang harus unik sudah digunakan. Selesaikan konflik tersebut, lalu coba ulang permintaan.

* 413 - `request_too_large`: Permintaan melebihi jumlah byte maksimum yang diizinkan. Lihat [Batas ukuran permintaan](https://platform.claude.com/docs/id/api/errors#request-size-limits) untuk batas maksimum per endpoint.

* 429 - `rate_limit_error`: Organisasi Anda telah mencapai [“rate limit” (batas laju)](https://platform.claude.com/docs/id/api/rate-limits), mencapai batas pengeluaran bulanan tingkat penggunaannya, atau mencapai batas pengeluaran pada workspace Claude Code. Error 429 akibat batas pengeluaran tingkat tidak memiliki header `retry-after` dan akan terus gagal hingga akses dipulihkan; lihat [Mencapai batas pengeluaran Anda](https://platform.claude.com/docs/id/api/rate-limits#reaching-your-spend-cap) untuk cara mengenalinya. Peningkatan penggunaan yang tajam juga dapat menyebabkan error 429 meskipun Anda masih berada di bawah batas laju Anda; lihat [“Ramp limits” (batas ramp)](https://platform.claude.com/docs/id/api/rate-limits#ramp-limits).

  Untuk membedakan batas pengeluaran dari batas laju dalam kode, periksa [kode error](https://platform.claude.com/docs/id/api/errors#error-codes).

  Pada model yang lebih baru dari Claude 5.5, error 429 dapat memiliki kode error `schema_compilation_rate_limit_exceeded`. Ini berarti organisasi Anda telah menghabiskan jatah waktunya untuk mengompilasi skema output JSON. Coba ulang nanti, atau kirim lebih sedikit skema yang berbeda. Lihat [Kompilasi skema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/later-models#schema-compilation) di Output terstruktur pada model yang lebih baru.

* 500 - `api_error`: Terjadi error tak terduga di dalam sistem Anthropic. Jangan coba ulang jika header `x-should-retry` pada respons bernilai `false` (lihat [Percobaan ulang](https://platform.claude.com/docs/id/api/errors#retries)). Jika error berlanjut, hubungi dukungan dengan menyertakan [ID permintaan](https://platform.claude.com/docs/id/api/errors#request-id). Jika tipe error-nya justru `timeout_error`, lihat entri 504.

* 504 - `timeout_error`: Permintaan mengalami timeout saat diproses. API juga mengembalikan `timeout_error` dengan kode status lain, seperti 500 ketika permintaan mencapai batas waktu server sebelum respons dimulai. Untuk permintaan Messages API yang berjalan lama, gunakan [Messages API dengan streaming](https://platform.claude.com/docs/id/build-with-claude/streaming). Lihat [Permintaan panjang](https://platform.claude.com/docs/id/api/errors#long-requests) untuk opsi lainnya.

* 529 - `overloaded_error`: API sedang kelebihan beban untuk sementara.

  <Warning>
    Error 529 dapat terjadi ketika API mengalami lalu lintas tinggi di seluruh pengguna.
  </Warning>

  Pada model yang lebih baru dari Claude 5.5, error 529 juga dapat berarti bahwa API tidak dapat mengompilasi skema output JSON Anda saat ini. Coba ulang nanti. Lihat [Kompilasi skema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/later-models#schema-compilation) di Output terstruktur pada model yang lebih baru.

Saat menerima respons [streaming](https://platform.claude.com/docs/id/build-with-claude/streaming) melalui “server-sent events” (peristiwa yang dikirim server), atau SSE, error dapat terjadi setelah API mengembalikan respons 200. Dalam kasus tersebut, penanganan error tidak mengikuti mekanisme standar ini. Lihat [Event error](https://platform.claude.com/docs/id/build-with-claude/streaming#error-events) untuk bentuk error di tengah stream.

SDK tidak mencoba ulang error di dalam stream. Untuk menangkapnya, lihat [Menangani error dalam stream](https://platform.claude.com/docs/id/api/handle-errors#handle-an-error-in-a-stream).

### Percobaan ulang

Secara default, SDK mencoba ulang permintaan yang gagal hingga dua kali (total tiga percobaan). Untuk mengubah jumlah percobaan ulang, atur `max_retries` (typescript, php: `maxRetries`; java: `.maxRetries()`; csharp: `MaxRetries`; go: `option.WithMaxRetries()`; rust: `.max_retries()`) pada klien. Nilai `0` menonaktifkan percobaan ulang.

Untuk setiap percobaan yang gagal, SDK menentukan dua hal:

* **Apakah SDK mencoba ulang:** Jika respons memiliki header `x-should-retry` (`true` atau `false`), SDK mengikutinya. Jika tidak, SDK mencoba ulang error koneksi, timeout, serta status 408, 409, 429, dan 500 ke atas.
* **Berapa lama SDK menunggu:** Jika respons memiliki header `retry-after`, SDK menunggu selama yang dinyatakan oleh header tersebut. Jika tidak, SDK menggunakan exponential backoff dari 0,5 hingga 8 detik.

Go SDK mencoba ulang beberapa metode create dalam lebih sedikit kasus. Lihat [Percobaan ulang untuk metode create di Go SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/go#retries-for-create-methods).

Tanpa SDK, ikuti `x-should-retry` dan `retry-after` dalam kode Anda sendiri, serta gunakan backoff dan batas percobaan ulang.

## Batas ukuran permintaan

Claude API pihak pertama menerapkan batas ukuran permintaan berikut. Untuk platform lain, lihat [ikhtisar API](https://platform.claude.com/docs/id/api/overview#request-size-limits).

| Tipe endpoint | Ukuran permintaan maksimum |
| ----- | ----- |
| Messages API | 128 MB |
| Token Counting API | 128 MB |
| [Batch API](https://platform.claude.com/docs/id/build-with-claude/batch-processing) | 256 MB |
| [Files API](https://platform.claude.com/docs/id/build-with-claude/files) | 500 MB |

Jika Anda melebihi batas ini, Anda akan menerima error 413 `request_too_large`. Pada Claude API pihak pertama, Cloudflare mengembalikan error ini sebelum permintaan mencapai server API.

## Bentuk error

API selalu mengembalikan error sebagai JSON, dengan objek `error` tingkat atas yang selalu menyertakan nilai `type` dan `message`. Respons juga menyertakan field `request_id` untuk memudahkan pelacakan dan debugging. Misalnya:

```json JSON
{
  "type": "error",
  "error": {
    "type": "not_found_error",
    "message": "The requested resource could not be found."
  },
  "request_id": "req_011CSHoEeqs5C35K2UUqR7Fy"
}
```

Berdasarkan [kebijakan pembuatan versi API](https://platform.claude.com/docs/id/api/versioning), nilai dalam objek-objek ini dapat bertambah, dan nilai `type` baru dapat muncul.

### Kode error

Beberapa error juga memiliki kode error di `error.details.error_code`. Satu `type` dapat mencakup beberapa penyebab, dan sebuah kode menyebutkan salah satunya.

Misalnya, mencapai batas laju dan mencapai [batas pengeluaran bulanan](https://platform.claude.com/docs/id/api/rate-limits#reaching-your-spend-cap) Anda sama-sama menyebabkan 429 `rate_limit_error`. Pada Messages API, respons batas pengeluaran menambahkan sebuah kode:

```json JSON
{
  "type": "error",
  "error": {
    "type": "rate_limit_error",
    "message": "You have reached your API usage limits: ...",
    "details": { "error_code": "enforced_spend_limit_reached" }
  },
  "request_id": "req_018EeWyXxfu5pfWkrYcMdjWG"
}
```

API lain yang mengembalikan 429 ini, seperti Claude Managed Agents, tidak menambahkan kode tersebut. Di sana, hanya `message` yang membedakan kedua penyebab itu, dan Anda sebaiknya tidak mencocokkannya dalam kode. Error 429 akibat batas pengeluaran akan terus gagal hingga akses dipulihkan, jadi batasi percobaan ulang Anda setelah 429.

Kumpulan kode dapat bertambah. Jika sebuah error tidak memiliki kode atau memiliki kode yang tidak Anda kenali, tangani berdasarkan `type` atau status HTTP-nya.

Untuk daftar lengkap kode, lihat [`ErrorDetails`](https://platform.claude.com/docs/id/api/$shared#error_details) di referensi API. Untuk menemukan kode yang dapat dikembalikan oleh suatu metode, lihat [Menangani kode error tertentu](https://platform.claude.com/docs/id/api/handle-errors#handle-a-specific-error-code).

## Tipe error SDK

Bagian ini mencantumkan apa yang perlu ditangkap atau diperiksa di SDK untuk setiap jenis error. Untuk menulis handler, lihat [Menangani error](https://platform.claude.com/docs/id/api/handle-errors).

<Tabs>
  <Tab title="Python">
    Kelas-kelas ini berada dalam paket `anthropic` kecuali jika suatu baris menyebutkan yang lain. Sebuah kelas juga menangkap subclass-nya, jadi letakkan kelas yang lebih sempit terlebih dahulu. Misalnya, `RateLimitError` juga menangkap `EnforcedSpendLimitReachedError`.

    | Untuk menangani | Tangkap |
    | ----- | ----- |
    | Satu [kode error](https://platform.claude.com/docs/id/api/errors#error-codes) | Kelasnya sendiri, seperti `anthropic.EnforcedSpendLimitReachedError` (lihat [Menangani kode error tertentu](https://platform.claude.com/docs/id/api/handle-errors#handle-a-specific-error-code)) |
    | 400 | `BadRequestError` |
    | 401 | `AuthenticationError` |
    | 403 | `PermissionDeniedError` |
    | 404 | `NotFoundError` |
    | 409 | `ConflictError` |
    | 413 | `ContentTooLargeError` |
    | 422 | `UnprocessableEntityError` |
    | 429 | `RateLimitError` |
    | 504 | `GatewayTimeoutError` |
    | 529 | `OverloadedError` |
    | Setiap 5xx, seperti 500, 504, dan 529 | `InternalServerError` |
    | Setiap respons error | `APIStatusError` |
    | Event error di dalam stream | `APIStatusError` |
    | Timeout klien (SDK berhenti menunggu) | `APITimeoutError` |
    | Setiap kegagalan koneksi sebelum respons tiba (termasuk timeout klien) | `APIConnectionError` |
    | Koneksi yang terputus atau macet di tengah stream | `httpx2.TransportError` (`httpx2` adalah library HTTP yang digunakan SDK) |
    | Setiap error dalam tabel ini kecuali stream yang terputus | `APIError` |

    Untuk status yang tidak memiliki baris, seperti 402, tangkap `APIStatusError` dan bandingkan `status_code`-nya.

    Untuk mengakses exception yang mendasarinya atau respons mentah, lihat [Menangani error di Python](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/python#handling-errors).
  </Tab>

  <Tab title="TypeScript">
    Kelas-kelas ini adalah properti dari `Anthropic` kecuali jika suatu baris menyatakan lain. Sebuah kelas juga menangkap subclass-nya, jadi letakkan kelas yang lebih sempit terlebih dahulu. Misalnya, `RateLimitError` juga menangkap `EnforcedSpendLimitReachedError`.

    | Untuk menangani | Tangkap |
    | ----- | ----- |
    | Satu [kode error](https://platform.claude.com/docs/id/api/errors#error-codes) | Kelasnya sendiri, seperti `Anthropic.EnforcedSpendLimitReachedError` (lihat [Menangani kode error tertentu](https://platform.claude.com/docs/id/api/handle-errors#handle-a-specific-error-code)) |
    | 400 | `BadRequestError` |
    | 401 | `AuthenticationError` |
    | 403 | `PermissionDeniedError` |
    | 404 | `NotFoundError` |
    | 409 | `ConflictError` |
    | 413 | `ContentTooLargeError` |
    | 422 | `UnprocessableEntityError` |
    | 429 | `RateLimitError` |
    | 504 | `GatewayTimeoutError` |
    | 529 | `OverloadedError` |
    | Setiap 5xx, seperti 500, 504, dan 529 | `InternalServerError` |
    | Timeout klien (SDK berhenti menunggu) | `APIConnectionTimeoutError` |
    | Setiap kegagalan koneksi sebelum respons tiba (termasuk timeout klien) | `APIConnectionError` |
    | Koneksi yang terputus di tengah stream | `AnthropicError` dari `client.messages.stream()`. Dengan `stream: true`, tangkap error milik runtime itu sendiri, seperti `TypeError`. |
    | Event error di dalam stream | `APIError` |
    | Setiap error dalam tabel ini kecuali stream yang terputus | `APIError` |

    Untuk status yang tidak memiliki baris, seperti 402, tangkap `APIError` dan bandingkan `status`-nya.

    Untuk membaca header respons, lihat [Menangani error di TypeScript](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/typescript#handling-errors).
  </Tab>

  <Tab title="C#">
    Kelas-kelas ini berada dalam namespace `Anthropic.Exceptions` kecuali jika suatu baris menyebutkan yang lain. Sebuah kelas juga menangkap subclass-nya, jadi letakkan kelas yang lebih sempit terlebih dahulu. Misalnya, `AnthropicRateLimitException` juga menangkap `AnthropicEnforcedSpendLimitReachedException`.

    | Untuk menangani | Tangkap |
    | ----- | ----- |
    | Satu [kode error](https://platform.claude.com/docs/id/api/errors#error-codes) | Kelasnya sendiri, seperti `Anthropic.Models.AnthropicEnforcedSpendLimitReachedException` (lihat [Menangani kode error tertentu](https://platform.claude.com/docs/id/api/handle-errors#handle-a-specific-error-code)) |
    | 400 | `AnthropicBadRequestException` |
    | 401 | `AnthropicUnauthorizedException` |
    | 403 | `AnthropicForbiddenException` |
    | 404 | `AnthropicNotFoundException` |
    | 409 | `AnthropicConflictException` |
    | 413 | `AnthropicContentTooLargeException` |
    | 422 | `AnthropicUnprocessableEntityException` |
    | 429 | `AnthropicRateLimitException` |
    | 504 | `AnthropicGatewayTimeoutException` |
    | 529 | `AnthropicOverloadedException` |
    | Setiap 4xx | `Anthropic4xxException` |
    | Setiap 5xx, seperti 500, 504, dan 529 | `Anthropic5xxException` |
    | Setiap respons error | `AnthropicApiException` |
    | Event error di dalam stream | `AnthropicSseException` |
    | Setiap respons error dan setiap event error di dalam stream | `AnthropicServiceException` |
    | Kegagalan koneksi sebelum respons tiba | `AnthropicIOException` |
    | Koneksi yang terputus di tengah stream | `IOException` milik .NET sendiri, di `System.IO` |
    | Timeout klien (SDK berhenti menunggu) | `TaskCanceledException` milik .NET sendiri, di `System.Threading.Tasks` |
    | Setiap error dalam tabel ini kecuali timeout klien dan stream yang terputus | `AnthropicException` |

    Untuk status yang tidak memiliki barisnya sendiri, seperti 402, tangkap `Anthropic4xxException` dan bandingkan `StatusCode`-nya.
  </Tab>

  <Tab title="Go">
    Go SDK memiliki satu tipe error, yaitu `*anthropic.Error`. Anda membandingkan field-nya alih-alih menangkap sebuah kelas. Dalam tabel ini, `apierr` adalah variabel `*anthropic.Error` yang diisi oleh `errors.As()`.

    | Untuk menangani | Periksa |
    | ----- | ----- |
    | Satu [kode error](https://platform.claude.com/docs/id/api/errors#error-codes) | `apierr.ErrorCode() == anthropic.ErrorCodeEnforcedSpendLimitReached` |
    | Satu status HTTP | `apierr.StatusCode == http.StatusTooManyRequests` |
    | Setiap respons error | `errors.As(err, &apierr)` |
    | Event error di dalam stream | `errors.As(stream.Err(), &apierr)` |
    | Kegagalan koneksi, timeout klien, atau koneksi yang terputus di tengah stream | `err` lain apa pun yang bukan `nil` |

    Setiap kode error memiliki konstantanya sendiri (lihat [Menangani kode error tertentu](https://platform.claude.com/docs/id/api/handle-errors#handle-a-specific-error-code)).

    Untuk mencetak permintaan dan respons mentah dari `*anthropic.Error`, lihat [Penanganan error di Go](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/go#error-handling).
  </Tab>

  <Tab title="Java">
    Kelas-kelas ini berada dalam paket `com.anthropic.errors` kecuali jika suatu baris menyebutkan yang lain. Sebuah kelas juga menangkap subclass-nya, jadi letakkan kelas yang lebih sempit terlebih dahulu. Misalnya, `RateLimitException` juga menangkap `EnforcedSpendLimitReachedException`.

    | Untuk menangani | Tangkap |
    | ----- | ----- |
    | Satu [kode error](https://platform.claude.com/docs/id/api/errors#error-codes) | Kelasnya sendiri, seperti `com.anthropic.models.EnforcedSpendLimitReachedException` (lihat [Menangani kode error tertentu](https://platform.claude.com/docs/id/api/handle-errors#handle-a-specific-error-code)) |
    | 400 | `BadRequestException` |
    | 401 | `UnauthorizedException` |
    | 403 | `PermissionDeniedException` |
    | 404 | `NotFoundException` |
    | 409 | `ConflictException` |
    | 413 | `ContentTooLargeException` |
    | 422 | `UnprocessableEntityException` |
    | 429 | `RateLimitException` |
    | 504 | `GatewayTimeoutException` |
    | 529 | `OverloadedException` |
    | Setiap 5xx, seperti 500, 504, dan 529 | `InternalServerException` |
    | Event error di dalam stream | `SseException` |
    | Setiap respons error dan setiap event error di dalam stream | `AnthropicServiceException` |
    | Kegagalan koneksi, timeout klien, atau koneksi yang terputus di tengah stream | `AnthropicIoException` |
    | Setiap error dalam tabel ini | `AnthropicException` |

    Untuk status yang tidak memiliki baris, seperti 402, tangkap `AnthropicServiceException` dan bandingkan `statusCode()`-nya.

    `errorCode()` dan `type()` pada error masing-masing mengembalikan `Optional`.

    Untuk membaca header respons, lihat [Penanganan error di Java](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/java#error-handling).
  </Tab>

  <Tab title="PHP">
    Kelas-kelas ini berada dalam namespace `Anthropic\Core\Exceptions` kecuali jika suatu baris menyebutkan yang lain. Sebuah kelas juga menangkap subclass-nya, jadi letakkan kelas yang lebih sempit terlebih dahulu. Misalnya, `RateLimitException` juga menangkap `EnforcedSpendLimitReachedException`.

    | Untuk menangani | Tangkap |
    | ----- | ----- |
    | Satu [kode error](https://platform.claude.com/docs/id/api/errors#error-codes) | Kelasnya sendiri, seperti `Anthropic\EnforcedSpendLimitReachedException` (lihat [Menangani kode error tertentu](https://platform.claude.com/docs/id/api/handle-errors#handle-a-specific-error-code)) |
    | 400 | `BadRequestException` |
    | 401 | `AuthenticationException` |
    | 403 | `PermissionDeniedException` |
    | 404 | `NotFoundException` |
    | 409 | `ConflictException` |
    | 413 | `ContentTooLargeException` |
    | 422 | `UnprocessableEntityException` |
    | 429 | `RateLimitException` |
    | 504 | `GatewayTimeoutException` |
    | 529 | `OverloadedException` |
    | Setiap 5xx, seperti 500, 504, dan 529 | `InternalServerException` |
    | Setiap respons error | `APIStatusException` |
    | Event error di dalam stream | `APIStatusException` |
    | Kegagalan koneksi sebelum respons tiba atau timeout klien | `APIConnectionException` |
    | Koneksi yang terputus di tengah stream | Exception milik klien HTTP itu sendiri atau tidak ada (lihat paragraf setelah tabel ini). Dengan Guzzle 7, reset koneksi memunculkan `\RuntimeException` milik PHP. |
    | Setiap error dalam tabel ini kecuali stream yang terputus | `APIException` |

    Jika server menutup koneksi di tengah stream, stream berakhir tanpa error. Periksa apakah event `message_stop` telah tiba.

    Untuk status yang tidak memiliki baris, seperti 402, tangkap `APIStatusException` dan bandingkan `status`-nya.

    Untuk mengakses exception yang mendasarinya, lihat [Penanganan error di PHP](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/php#error-handling).
  </Tab>

  <Tab title="Ruby">
    Kelas-kelas ini berada dalam modul `Anthropic::Errors` kecuali jika suatu baris menyebutkan yang lain. Sebuah kelas juga menangkap subclass-nya, jadi letakkan kelas yang lebih sempit terlebih dahulu. Misalnya, `RateLimitError` juga menangkap `EnforcedSpendLimitReachedError`.

    | Untuk menangani | Tangkap |
    | ----- | ----- |
    | Satu [kode error](https://platform.claude.com/docs/id/api/errors#error-codes) | Kelasnya sendiri, seperti `Anthropic::EnforcedSpendLimitReachedError` (lihat [Menangani kode error tertentu](https://platform.claude.com/docs/id/api/handle-errors#handle-a-specific-error-code)) |
    | 400 | `BadRequestError` |
    | 401 | `AuthenticationError` |
    | 403 | `PermissionDeniedError` |
    | 404 | `NotFoundError` |
    | 409 | `ConflictError` |
    | 413 | `ContentTooLargeError` |
    | 422 | `UnprocessableEntityError` |
    | 429 | `RateLimitError` |
    | 504 | `GatewayTimeoutError` |
    | 529 | `OverloadedError` |
    | Setiap 5xx, seperti 500, 504, dan 529 | `InternalServerError` |
    | Setiap respons error | `APIStatusError` |
    | Event error di dalam stream | `APIStatusError` |
    | Timeout klien (SDK berhenti menunggu) | `APITimeoutError` |
    | Setiap kegagalan koneksi (termasuk timeout klien dan koneksi yang terputus di tengah stream) | `APIConnectionError` |
    | Setiap error dalam tabel ini | `APIError` |

    Untuk status yang tidak memiliki baris, seperti 402, tangkap `APIStatusError` dan bandingkan `status`-nya.

    `error_code` dan `type` pada error adalah simbol.

    Untuk mengakses exception yang mendasarinya, lihat [Menangani error di Ruby](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/ruby#handling-errors).
  </Tab>

  <Tab title="Rust">
    Panggilan yang gagal mengembalikan `CallError`, dan stream yang gagal setelah dimulai mengembalikan `StreamError`. Tipe-tipe ini berada di root crate `anthropic`, dan `ErrorCode` berada di `anthropic::error`. Arm pertama yang cocok yang berlaku, jadi letakkan pola yang lebih sempit terlebih dahulu.

    | Untuk menangani | Cocokkan |
    | ----- | ----- |
    | Satu [kode error](https://platform.claude.com/docs/id/api/errors#error-codes) | `CallError::Api(error) if error.error_code() == Some(&ErrorCode::EnforcedSpendLimitReached)` (lihat [Menangani kode error tertentu](https://platform.claude.com/docs/id/api/handle-errors#handle-a-specific-error-code)) |
    | Satu status HTTP, seperti 429 | `CallError::Api(error) if error.kind() == ApiErrorKind::RateLimit` |
    | Setiap 4xx | `CallError::Api(error) if error.is_client_error()` |
    | Setiap 5xx, seperti 500, 504, dan 529 | `CallError::Api(error) if error.is_server_error()` |
    | Setiap respons error | `CallError::Api(error)` |
    | Event error di dalam stream | `StreamError::Event(error)` |
    | Timeout klien (SDK berhenti menunggu) | `CallError::Timeout(error)`, atau `StreamError::Timeout(error)` di tengah stream |
    | Kegagalan koneksi | `CallError::Connection(error)`, atau `StreamError::Connection(error)` di tengah stream |

    Untuk status yang tidak memiliki varian `ApiErrorKind`, bandingkan `error.status()`.

    Untuk informasi lebih lanjut, lihat [Menangani error di Rust](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/rust#handling-errors).
  </Tab>
</Tabs>

Tabel ini didasarkan pada status HTTP dan kode error, bukan pada `error.type`:

* Error 503 dengan `overloaded_error` dihitung sebagai 5xx, bukan sebagai 529.
* Event error di dalam stream tidak pernah cocok dengan baris status atau kelas suatu kode. Status HTTP-nya adalah 200 milik stream atau tidak ada.

Untuk menangani berdasarkan `error.type`, periksa `type` (csharp: `Type`; go: `Type()`; java: `type()`; php: `getType()`; rust: `error_type()`) pada error, seperti dalam [Menangani error dalam stream](https://platform.claude.com/docs/id/api/handle-errors#handle-an-error-in-a-stream).

## ID permintaan

Setiap respons API menyertakan header `request-id` yang unik. Header ini berisi nilai seperti `req_018EeWyXxfu5pfWkrYcMdjWG`. Pengenal yang sama muncul sebagai field `request_id` dalam [body respons error](https://platform.claude.com/docs/id/api/errors#error-shapes). Saat menghubungi dukungan mengenai permintaan tertentu, sertakan ID ini untuk membantu menyelesaikan masalah Anda dengan cepat.

Pada [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), respons menyertakan dua ID permintaan: ID permintaan AWS (`x-amzn-requestid`, primer, diindeks di CloudTrail) dan ID permintaan Anthropic (`request-id`, sekunder). Gunakan ID permintaan AWS untuk pencarian CloudTrail dan ID permintaan Anthropic untuk tiket dukungan Anthropic.

Ketika API mengembalikan respons error, baca ID dari error SDK, di `request_id` (typescript: `requestID`; csharp, go: `RequestID`; java: `requestId()`; php: `getRequestID()`; rust: `request_id()`). Untuk contohnya, lihat [Menangkap error berdasarkan jenisnya](https://platform.claude.com/docs/id/api/handle-errors#catch-errors-by-kind). Ketika permintaan berhasil, baca ID dari respons.

SDK Python, TypeScript, dan Rust menyediakan ID permintaan pada objek respons tingkat teratas, sebagai `_request_id` (rust: `request_id()`). SDK C#, Go, Java, dan PHP menyediakannya melalui accessor respons mentah masing-masing, sedangkan SDK Ruby menyediakannya melalui [middleware](https://platform.claude.com/docs/id/cli-sdks-libraries/middleware). Di semua SDK kecuali Ruby, gunakan `with_raw_response` (typescript: `.withResponse()`; java: `.withRawResponse()`; csharp: `WithRawResponse`; go: `option.WithResponseInto()`; php: `->raw`; rust: `.with_response()`) untuk membaca [header respons](https://platform.claude.com/docs/id/api/overview#response-headers) lainnya, seperti `anthropic-organization-id` dan [`anthropic-workspace-id`](https://platform.claude.com/docs/id/manage-claude/workspaces#identify-the-workspace-behind-an-api-response). Di Ruby, gunakan middleware yang sama. Di Claude Platform on AWS, gunakan juga accessor respons mentah untuk membaca ID permintaan AWS (`x-amzn-requestid`):

<CodeGroup>
  ```bash cURL
  # -i mencetak header respons, termasuk request-id, sebelum body
  curl -sS -i https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-5",
      "max_tokens": 1024,
      "messages": [{"role": "user", "content": "Hello, Claude"}]
    }'
  ```

  ```bash CLI
  # Header request-id dicetak ke stderr dengan --debug:
  ant --debug messages create \
    --model claude-sonnet-5 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello, Claude"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  message = client.messages.create(
      model="claude-sonnet-5",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
  )
  print(f"Request ID: {message._request_id}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const message = await client.messages.create({
    model: "claude-sonnet-5",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }]
  });
  console.log("Request ID:", message._request_id);
  ```

  ```csharp C#
  AnthropicClient client = new();

  using var response = await client.WithRawResponse.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5,
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello, Claude" }]
  });
  Console.WriteLine($"Request ID: {response.RequestID}");
  ```

  ```go Go
  client := anthropic.NewClient()

  var response *http.Response
  _, err := client.Messages.New(
  	context.Background(),
  	anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeSonnet5,
  		MaxTokens: 1024,
  		Messages: []anthropic.MessageParam{
  			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, Claude")),
  		},
  	},
  	option.WithResponseInto(&response),
  )
  if err != nil {
  	panic(err)
  }

  fmt.Println("Request ID:", response.Header.Get("request-id"))
  ```

  ```java Java
  import com.anthropic.client.AnthropicClient;
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.core.http.HttpResponseFor;
  import com.anthropic.models.messages.Message;
  import com.anthropic.models.messages.MessageCreateParams;
  import com.anthropic.models.messages.Model;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      HttpResponseFor<Message> response = client.messages().withRawResponse().create(
          MessageCreateParams.builder()
              .model(Model.CLAUDE_SONNET_5)
              .maxTokens(1024)
              .addUserMessage("Hello, Claude")
              .build()
      );

      IO.println("Request ID: " + response.requestId().orElse(null));
  }
  ```

  ```php PHP
  $client = new Client();

  $response = $client->messages->raw->create([
      'model' => 'claude-sonnet-5',
      'maxTokens' => 1024,
      'messages' => [['role' => 'user', 'content' => 'Hello, Claude']],
  ]);
  echo 'Request ID: ' . $response->getHeaderLine('request-id') . "\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  # Baca header respons di middleware per-permintaan, yang menerima
  # respons HTTP mentah sebelum SDK mem-parsing-nya
  request_id = nil
  read_request_id = lambda do |request, call_next|
    response = call_next.call(request)
    # Kunci dalam response.headers menggunakan huruf kecil
    request_id = response.headers["request-id"]
    response
  end

  client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_5,
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    request_options: { middleware: [read_request_id] }
  )
  puts "Request ID: #{request_id}"
  ```

  ```python Python (Claude Platform on AWS)
  from anthropic import AnthropicAWS

  client = AnthropicAWS(aws_region="us-west-2")

  response = client.messages.with_raw_response.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
  )
  print(f"AWS request ID: {response.headers.get('x-amzn-requestid')}")
  message = response.parse()
  print(f"Anthropic request ID: {message._request_id}")
  ```

  ```typescript TypeScript (Claude Platform on AWS)
  import AnthropicAws from "@anthropic-ai/aws-sdk";

  const client = new AnthropicAws({ awsRegion: "us-west-2" });

  const { response: raw, request_id } = await client.messages
    .create({
      model: "claude-opus-5-6",
      max_tokens: 1024,
      messages: [{ role: "user", content: "Hello, Claude" }]
    })
    .withResponse();
  console.log("AWS request ID:", raw.headers.get("x-amzn-requestid"));
  console.log("Anthropic request ID:", request_id);
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = MessageParam::user("Hello, Claude");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet5)
      .max_tokens(1024)
      .messages([question])
      .build();
  let message = client.messages().create(params).await?;
  println!("Request ID: {}", message.request_id().unwrap_or_default());
  ```
</CodeGroup>

Untuk contoh ID permintaan Claude Platform on AWS dalam bahasa lain, lihat [ID permintaan](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#request-ids).

## Permintaan panjang

<Warning>
  Pertimbangkan untuk menggunakan [Messages API dengan streaming](https://platform.claude.com/docs/id/build-with-claude/streaming) atau [Message Batches API](https://platform.claude.com/docs/id/api/messages/batches/create) untuk permintaan yang berjalan lama, terutama yang lebih dari 10 menit.
</Warning>

Hindari menetapkan nilai `max_tokens` yang besar tanpa menggunakan [Messages API dengan streaming](https://platform.claude.com/docs/id/build-with-claude/streaming) atau [Message Batches API](https://platform.claude.com/docs/id/api/messages/batches/create):

* Beberapa jaringan mungkin memutus koneksi yang menganggur setelah periode waktu yang bervariasi, yang dapat menyebabkan permintaan gagal atau mengalami timeout tanpa menerima respons dari Anthropic.
* Keandalan jaringan berbeda-beda. [Message Batches API](https://platform.claude.com/docs/id/api/messages/batches/create) dapat membantu Anda mengelola risiko masalah jaringan dengan memungkinkan Anda melakukan polling untuk hasil alih-alih memerlukan koneksi jaringan yang tidak terputus.

Jika Anda membangun integrasi API langsung, menetapkan [TCP socket keep-alive](https://tldp.org/HOWTO/TCP-Keepalive-HOWTO/programming.html) dapat mengurangi dampak timeout koneksi idle pada beberapa jaringan.

[Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) memvalidasi bahwa permintaan Messages API non-streaming Anda tidak diperkirakan melebihi timeout 10 menit. SDK juga menetapkan opsi socket untuk TCP keep-alive.

Jika Anda tidak perlu memproses event secara bertahap, SDK dapat mengonsumsi stream untuk Anda dan mengembalikan objek `Message` lengkap, identik dengan yang dikembalikan oleh panggilan non-streaming:

<CodeGroup exclude="shell:cURL">
  <CodeGroupItem language="cURL">
    Permintaan curl mencetak event stream mentah dan tidak dapat menggabungkannya menjadi pesan akhir. Untuk mendapatkan objek `Message` lengkap dari stream, gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview).
  </CodeGroupItem>

  ```bash CLI
  # CLI melakukan streaming event; --format jsonl mengeluarkan satu event per baris
  ant messages create --stream --format jsonl <<'YAML'
  model: claude-sonnet-5
  max_tokens: 128000
  messages:
    - role: user
      content: Write a detailed analysis...
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  with client.messages.stream(
      max_tokens=128000,
      messages=[{"role": "user", "content": "Write a detailed analysis..."}],
      model="claude-sonnet-5",
  ) as stream:
      message = stream.get_final_message()

  print(next(block.text for block in message.content if block.type == "text"))
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const stream = client.messages.stream({
    max_tokens: 128000,
    messages: [{ role: "user", content: "Write a detailed analysis..." }],
    model: "claude-sonnet-5"
  });

  const message = await stream.finalMessage();
  const textBlock = message.content.find((block) => block.type === "text");
  if (textBlock && textBlock.type === "text") {
    console.log(textBlock.text);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5,
      MaxTokens = 128000,
      Messages = [new UserMessageParam { Content = "Write a detailed analysis..." }]
  };

  var message = await client.Messages.CreateStreaming(parameters).Aggregate();
  Console.WriteLine(message);
  ```

  ```go Go
  client := anthropic.NewClient()

  stream := client.Messages.NewStreaming(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet5,
  	MaxTokens: 128000,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Write a detailed analysis...")),
  	},
  })

  message := anthropic.Message{}
  for stream.Next() {
  	event := stream.Current()
  	if err := message.Accumulate(event); err != nil {
  		log.Fatal(err)
  	}
  }
  if err := stream.Err(); err != nil {
  	log.Fatal(err)
  }

  for _, block := range message.Content {
  	if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
  		fmt.Println(textBlock.Text)
  		break
  	}
  }
  ```

  ```java Java
  import com.anthropic.client.AnthropicClient;
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.helpers.MessageAccumulator;
  import com.anthropic.models.messages.ContentBlock;
  import com.anthropic.models.messages.Message;
  import com.anthropic.models.messages.MessageCreateParams;
  import com.anthropic.models.messages.Model;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_SONNET_5)
          .maxTokens(128000L)
          .addUserMessage("Write a detailed analysis...")
          .build();

      MessageAccumulator accumulator = MessageAccumulator.create();
      try (var streamResponse = client.messages().createStreaming(params)) {
          streamResponse.stream().forEach(accumulator::accumulate);
      }

      Message message = accumulator.message();
      message.content().stream()
          .filter(ContentBlock::isText)
          .findFirst()
          .flatMap(ContentBlock::text)
          .ifPresent(textBlock -> IO.println(textBlock.text()));
  }
  ```

  ```php PHP
  use Anthropic\Lib\Streaming\MessageAccumulator;

  $client = new Client();

  $stream = $client->messages->createStream(
      model: 'claude-sonnet-5',
      maxTokens: 128000,
      messages: [['role' => 'user', 'content' => 'Write a detailed analysis...']],
  );

  $accumulator = MessageAccumulator::forMessages();
  foreach ($stream as $event) {
      $accumulator->accumulate($event);
  }

  echo array_find($accumulator->message()->content, static fn ($block): bool => $block->type === 'text')->text;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.stream(
    model: Anthropic::Model::CLAUDE_SONNET_5,
    max_tokens: 128000,
    messages: [{ role: "user", content: "Write a detailed analysis..." }]
  ).accumulated_message

  puts message.content.find { it.type == :text }.text
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = MessageParam::user("Write a detailed analysis...");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet5)
      .max_tokens(128_000)
      .messages([question])
      .build();
  let stream = client.messages().create_stream(params).accumulate().await?;
  let message = stream.final_message().await?;

  println!("{}", message.text());
  ```
</CodeGroup>

Lihat [Mendapatkan pesan akhir tanpa menangani event](https://platform.claude.com/docs/id/build-with-claude/streaming#get-the-final-message-without-handling-events) untuk detail lebih lanjut.

Jika sebuah permintaan dapat mencapai batas waktu server, Anda dapat mengaktifkan Resumable Messages, yang masih dalam tahap beta. Permintaan yang mencapai batas tersebut kemudian berakhir dengan respons 200 dengan `stop_reason: "server_timeout"` alih-alih `timeout_error`. Untuk mengaktifkannya, lihat [Resumable Messages](https://platform.claude.com/docs/id/build-with-claude/resumption). Untuk batas dan pengecualiannya, lihat [Server timeout](https://platform.claude.com/docs/id/build-with-claude/resumption-requests#server-timeout).

## Error validasi umum

### Prefill tidak didukung

Model Claude 4.6 dan yang lebih baru serta [Claude Mythos Preview](https://anthropic.com/glasswing) tidak mendukung “prefill” (pengisian awal) pesan asisten. Mengirim permintaan dengan pesan asisten terakhir yang di-prefill ke salah satu model ini akan mengembalikan 400 `invalid_request_error`:

```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "This model does not support assistant message prefill. The conversation must end with a user message."
  }
}
```

Gunakan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) pada model yang mendukungnya, instruksi prompt sistem, atau [`output_config.format`](https://platform.claude.com/docs/id/build-with-claude/structured-outputs#usage) sebagai gantinya.

### Blok thinking tidak dapat dimodifikasi

Jika blok thinking dalam permintaan tidak cocok dengan yang dikembalikan oleh API, permintaan dapat mendapatkan 400 `invalid_request_error`. Pesan error dimulai dengan posisi blok yang bermasalah (misalnya, `messages.1.content.0`) dan berisi:

```text wrap
`thinking` or `redacted_thinking` blocks in the latest assistant message cannot be modified. These blocks must remain as they were in the original response.
```

Dengan “tool use” (penggunaan alat), kirim kembali setiap blok `thinking` dan `redacted_thinking` dari giliran asisten persis seperti yang diterima, termasuk blok yang field `thinking`-nya kosong. Jika aplikasi Anda menyaring blok konten berdasarkan tipe sebelum mengirim ulang, sertakan `thinking` dan `redacted_thinking`. Ini adalah kegagalan yang berbeda dari [pemeriksaan prefiks](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#prefix-check), yang error-nya menyatakan bahwa sebuah blok terikat ke percakapan lain. Mengatur `prefix_mismatch_behavior` mungkin tidak mengatasinya. Lihat [perbaikan untuk blok thinking yang dimodifikasi](https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting#error-thinking-blocks-modified) di Pemecahan masalah thinking.

### Pemikiran diperpanjang tidak didukung

Model Claude 4.7 dan yang lebih baru tidak mendukung “extended thinking” (pemikiran diperpanjang). Mengirim `thinking: {"type": "enabled"}` ke salah satu model ini akan mengembalikan 400 `invalid_request_error`:

```text wrap
"thinking.type.enabled" is not supported for this model. Use "thinking.type.adaptive" and "output_config.effort" to control thinking behavior.
```

Sebagai gantinya, gunakan [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive). Untuk pemetaan parameternya, lihat [Migrasi pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/migration). Untuk memperbaiki error berdasarkan gejalanya, lihat [Pemikiran diperpanjang tidak didukung](https://platform.claude.com/docs/id/build-with-claude/extended-thinking/troubleshooting#extended-thinking-not-supported) di Pemecahan masalah pemikiran diperpanjang.

### Pemikiran adaptif tidak didukung

Model yang hanya mendukung pemikiran diperpanjang (model Claude 4.5 dan yang lebih lama) menolak `thinking: {"type": "adaptive"}` dengan 400 `invalid_request_error`:

```text wrap
adaptive thinking is not supported on this model
```

Gunakan `thinking: {"type": "enabled", "budget_tokens": N}` pada model-model ini; lihat [Pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking) untuk konfigurasinya dan [perbaikan berbasis gejala untuk error pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting#error-thinking-type-adaptive) di Pemecahan masalah thinking.

### Thinking tidak dapat dinonaktifkan

Mengirim `thinking: {"type": "disabled"}` ke [model dengan thinking yang selalu aktif](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#thinking-types-by-model) akan mengembalikan 400 `invalid_request_error`:

```text wrap
"thinking.type.disabled" is not supported for this model. Use "thinking.type.adaptive" and to minimize thinking, set "output_config.effort" to "low".
```

Hilangkan field `thinking` (csharp, go: `Thinking`) untuk menggunakan pemikiran adaptif. Untuk mengurangi biaya atau latensi, turunkan level [effort](https://platform.claude.com/docs/id/build-with-claude/effort). Jika tujuan Anda adalah menyembunyikan teks thinking, model dengan thinking yang selalu aktif sudah [menghilangkannya secara default](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#display-defaults-by-model).

Pada [Claude Mythos Preview](https://anthropic.com/glasswing), satu-satunya model dengan thinking yang selalu aktif yang menerima pemikiran diperpanjang, perbaikannya sama, tetapi pesannya berbunyi:

```text wrap
"thinking.type.disabled" is not supported for this model. Thinking defaults to adaptive mode when not specified; use "thinking.type.enabled" with "budget_tokens" for extended thinking.
```

Claude Sonnet 5.5 juga menolak `"disabled"`, dengan pesan ini:

```text wrap
To turn thinking off on this model, send "thinking": {"type": "between_tools"} instead of {"type": "disabled"}. The model does not think before responding. The short updates it writes between tool calls come back as thinking blocks.
```

Untuk menonaktifkan thinking di awal pada Claude Sonnet 5.5, kirim `thinking: {"type": "between_tools"}` pada effort `high` atau lebih rendah.

### Effort tidak didukung saat thinking dinonaktifkan

[Beberapa model membatasi effort](https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off/troubleshooting#effort-too-high) saat Anda menonaktifkan thinking dengan `"disabled"` atau `"between_tools"`. Mengatur [effort](https://platform.claude.com/docs/id/build-with-claude/effort) ke `xhigh` atau `max` kemudian akan mengembalikan 400 `invalid_request_error`:

```text wrap
output_config.effort 'xhigh' is not supported when thinking is disabled on this model. Use effort 'high' or below, or enable thinking.
```

Pada model-model ini, [mengubah effort di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off/troubleshooting#effort-changed-during-the-conversation) saat thinking dinonaktifkan juga akan mengembalikan error 400. Error tersebut menyebutkan posisi pesan yang menetapkan level baru:

```text wrap
messages.N: output_config.effort 'low' differs from the 'high' in effect before it; effort cannot change when thinking is disabled on this model. Use effort 'high', or enable thinking.
```

Kedua error tersebut memiliki perbaikan yang sama:

* **Untuk tetap menonaktifkan thinking:** Tetap pada satu level effort, `high` atau lebih rendah.
* **Untuk menggunakan effort yang lebih tinggi atau mengubahnya antar giliran:** Hilangkan field `thinking` (csharp, go: `Thinking`) atau kirim `thinking: {"type": "adaptive"}`. Jangan kirim `"enabled"`, yang ditolak oleh model-model ini.

### `between_tools` tidak didukung

Mengirim `thinking: {"type": "between_tools"}` ke model apa pun selain Claude Sonnet 5.5 akan mengembalikan 400 `invalid_request_error` yang pesannya diawali dengan:

```text wrap
"thinking.type.between_tools" is not supported for this model.
```

Hilangkan field `thinking` (csharp, go: `Thinking`) atau kirim [nilai yang diterima oleh model Anda](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#thinking-types-by-model). Untuk meminimalkan thinking pada model dengan thinking yang selalu aktif, atur [effort](https://platform.claude.com/docs/id/build-with-claude/effort) ke `low`. Jika Anda beralih ke Claude Sonnet 5.6, lihat [error `between_tools`](https://platform.claude.com/docs/id/build-with-claude/thinking/turn-off/troubleshooting#between-tools-not-supported) di Pemecahan masalah menonaktifkan thinking.

### Penggunaan alat paksa tidak didukung

[Model yang tidak mendukung penggunaan alat paksa](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools#forcing-tool-use) menolak `tool_choice: {"type": "any"}` dan `tool_choice: {"type": "tool", "name": "..."}`, termasuk pada [endpoint penghitungan token](https://platform.claude.com/docs/id/build-with-claude/token-counting). Permintaan tersebut akan mengembalikan 400 `invalid_request_error`:

```text wrap
tool_choice: type "tool" and "any" are not supported for this model.
```

Model-model ini menerima `auto` (default) dan `none`. Untuk menggantikan panggilan paksa, gunakan `auto` dengan pendekatan yang sesuai dengan tujuan Anda:

* **Untuk mengarahkan Claude ke suatu alat:** Minta alat tersebut dalam pesan `user`, dan periksa apakah Claude memanggilnya.
* **Untuk menjaga input alat tetap valid sesuai skema:** Gunakan [penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use).
* **Untuk mendapatkan respons itu sendiri dalam bentuk JSON yang tetap:** Gunakan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs).

### Versi alat penggunaan komputer tidak didukung

Mengirim versi alat [penggunaan komputer](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool) yang tidak diterima model akan mengembalikan error 400, bahkan dengan header beta versi tersebut. Misalnya, dengan Claude Opus 5.5 di Claude API, pesan `invalid_request_error` diawali dengan:

```text wrap
'claude-opus-5-5' does not support tool types: computer_20251124.
```

Kirim versi yang diterima oleh model Anda:

* **Toolset penggunaan komputer:** Pada [model yang mendukungnya](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool#feature-availability), ganti `computer_20251124` atau `computer_20250124` dengan `computer_toolset_20260801`. Kemudian, lakukan perubahan lainnya di [Migrasi dari `computer_20251124`](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool#migrate-from-computer-20251124).
* **Versi sebelumnya:** Gunakan [versi alat sebelumnya](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool#earlier-tool-versions) yang tercantum untuk model dan platform Anda, jika ada.

Claude API mengembalikan pesan yang sama untuk setiap jenis alat yang didefinisikan Anthropic tetapi tidak didukung oleh model. Pesan tersebut mencantumkan jenis yang diterima setelah `Did you mean one of`.

### Blok thinking yang terikat ke percakapan yang berbeda

Error 400 `invalid_request_error` ini berarti blok thinking yang Anda kirim kembali gagal dalam [pemeriksaan prefiks](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#prefix-check). Bandingkan `system`, `tools`, dan pesan-pesan sebelum blok tersebut dengan yang Anda kirim ketika model menghasilkannya. Untuk mengetahui perubahan mana yang berpengaruh, lihat [Apa yang dihitung sebagai perubahan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#what-counts-as-an-edit). Pesan error diawali dengan posisi blok pertama yang gagal dalam pemeriksaan prefiks:

```text wrap
messages.{i}.content.{j}: Invalid `signature` in `thinking` block. The block is bound to a different conversation. Remove the block, or set `thinking.block_binding.prefix_mismatch_behavior` to "drop_block".
```

Mengirim ulang riwayat yang sama akan gagal dengan cara yang sama. Memperbaiki kode yang melakukan pengeditan tidak membantu percakapan ini jika pengeditan tersebut masih ada dalam riwayatnya. Untuk melanjutkan, lakukan salah satu dari berikut ini:

* Kirim header beta `thinking-binding-controls-2026-08-01` dan atur `thinking.block_binding.prefix_mismatch_behavior` ke `"drop_block"`, pada percobaan ulang dan pada setiap permintaan berikutnya dalam percakapan tersebut. Pada Claude Sonnet 5.5 dan Claude Haiku 5.5, `block_binding` hanya berfungsi dengan `thinking: {"type": "adaptive"}`.
* Hapus blok yang disebutkan oleh error tersebut serta setiap blok `thinking` dan `redacted_thinking` setelahnya, dalam pesan tersebut dan dalam setiap pesan berikutnya. Coba ulang, dan jangan sertakan blok yang dihapus dalam permintaan berikutnya.

Untuk mencegah percakapan baru gagal, [pertahankan riwayat agar bersifat append-only (hanya ditambahkan)](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#what-to-check). Lihat [perbaikan untuk tanda tangan blok thinking yang tidak valid](https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting#error-thinking-block-signature) di Pemecahan masalah thinking.

Mengirim `thinking.block_binding` tanpa [header beta](https://platform.claude.com/docs/id/api/beta-headers) `thinking-binding-controls-2026-08-01` akan mengembalikan 400 `invalid_request_error` yang pesannya diakhiri dengan:

```text wrap
block_binding: Extra inputs are not permitted
```

Tambahkan header tersebut, aktifkan thinking, atau hapus field-nya.

### Retensi data diperlukan

Beberapa [model memerlukan retensi data 30 hari](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Jika pengaturan [legacy zero data retention (Legacy ZDR)](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope) Anda tidak mencakup model yang Anda panggil, Claude API akan mengembalikan 400 `invalid_request_error`:

```text wrap
In order to access this model, your organization or workspace must have data retention enabled.
```

Untuk model Claude Mythos, error-nya adalah 404 `not_found_error` sebagai gantinya. Error 404 juga dapat berarti Anda tidak memiliki akses ke model tersebut, jadi minta tim akun Anda untuk mengonfirmasi akses Anda sebelum Anda mengaktifkan retensi.

Untuk menggunakan model dengan retensi data, panggil model tersebut dari [workspace dengan retensi 30 hari yang diaktifkan](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#enable-30-day-retention-for-a-workspace). Pengaturan tersebut mencakup permintaan workspace ke setiap model.

Untuk mempertahankan retensi data nol, lakukan salah satu dari berikut ini:

* Gunakan [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview), jika organisasi Anda memenuhi syarat untuknya.
* Untuk Claude Opus 5.6, periksa apakah organisasi Anda dapat [memenuhi syarat berdasarkan Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#legacy-zdr-eligibility).
* Gunakan model yang tidak memerlukan retensi data, seperti Claude Opus 5.5.

### Outbound web identity federation dinonaktifkan (Claude Platform on AWS)

Jika setiap permintaan ke [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws) mengembalikan `"Outbound web identity federation is disabled for your account"`, jalankan `aws iam enable-outbound-web-identity-federation` satu kali untuk setiap akun AWS. Lihat [Mengaktifkan outbound web identity federation](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#enable-outbound-web-identity-federation) untuk detailnya.

## Error handshake TLS

Sertifikat untuk `api.anthropic.com`, `platform.claude.com`, dan `claude.ai` sedang beralih ke kunci P-384. Sebagian besar klien tidak memerlukan perubahan. Periksa sekarang bahwa klien atau proxy Anda mendukung P-384, dan hapus semua pin sertifikat leaf atau intermediate.

### Menguji dukungan P-384

Kirim permintaan ke `https://code.claude.com/docs`, yang menggunakan P-384, dengan klien, proxy, dan pengaturan TLS yang sama dengan yang Anda gunakan untuk Claude. Jika handshake gagal dengan error seperti `wrong curve`, aktifkan TLS 1.3 (direkomendasikan) atau kurva P-384 (`secp384r1`). Claude API akan mewajibkan TLS 1.3 di masa mendatang.

Pada proxy atau gateway, terapkan salah satu perbaikan tersebut pada koneksi keluarnya. Tetap aktifkan versi TLS dan kurva yang sudah ada, karena menonaktifkannya dapat memutus koneksi.

## Langkah selanjutnya

<CardGroup cols={3}>
  <Card title="Pemecahan masalah thinking" icon="wrench" href="https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting">
    Perbaiki blok thinking yang kosong atau hilang, jawaban yang terpotong, cache hit yang hilang, dan error terkait blok thinking.
  </Card>

  <Card title="Batas laju" icon="gauge" href="https://platform.claude.com/docs/id/api/rate-limits">
    Untuk mengurangi penyalahgunaan dan mengelola kapasitas pada API, terdapat batasan seberapa banyak suatu organisasi dapat menggunakan Claude API.
  </Card>

  <Card title="Menangani error" icon="code" href="https://platform.claude.com/docs/id/api/handle-errors">
    Gunakan SDK untuk menangkap error Claude API berdasarkan kode error, status HTTP, atau kegagalan koneksi, dan untuk menangani error yang datang dalam stream.
  </Card>
</CardGroup>
