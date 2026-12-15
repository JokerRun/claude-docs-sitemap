---
source: platform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/python
fetched_at: 2026-12-15T02:16:10.680746Z
sha256: b8c9f0eebada7c21689d9841806fb2ff99aade749a619001bea092bfd00c6aff
---

---
title: Python SDK
url: https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/python
description: Instal dan konfigurasikan Anthropic Python SDK dengan dukungan klien sinkron dan asinkron
---

Anthropic Python SDK menyediakan akses yang mudah ke Claude API dari aplikasi Python. SDK ini mendukung operasi sinkron maupun asinkron, “streaming” (streaming), serta integrasi dengan Amazon Bedrock, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Claude Models on Google Cloud (Google managed), dan Microsoft Foundry.

<Info>
  Halaman ini membahas hal-hal yang khusus untuk Python SDK. Untuk menggunakan fitur Claude, seperti alat dan output terstruktur, lihat panduan di [Ikhtisar fitur](https://platform.claude.com/docs/id/build-with-claude/overview). Untuk setiap metode dan parameter API, lihat [Referensi API Python](https://platform.claude.com/docs/id/api/python).
</Info>

## Instalasi

```bash
pip install anthropic
```

Untuk integrasi khusus platform atau performa async yang lebih baik, instal dengan extras:

```bash
# Untuk dukungan Amazon Bedrock
pip install "anthropic[bedrock]"

# Untuk dukungan Claude Models on Google Cloud (Google managed)
pip install "anthropic[vertex]"

# Untuk dukungan Claude Platform on AWS
pip install "anthropic[aws]"

# Dukungan Microsoft Foundry sudah termasuk dalam paket dasar

# Untuk performa async yang lebih baik dengan aiohttp
pip install "anthropic[aiohttp]"
```

Untuk menggunakan Claude Models on Google Cloud (Anthropic managed), jalankan `pip install "anthropic[google_cloud]"`.

## Persyaratan

Diperlukan Python 3.10 atau yang lebih baru. Jika Anda melakukan upgrade dari rilis 0.x SDK, lihat [panduan migrasi v1](https://github.com/anthropics/anthropic-sdk-python/blob/main/MIGRATION.md) untuk daftar perubahan yang merusak kompatibilitas.

## Penggunaan

```python
import os
from anthropic import Anthropic

client = Anthropic(
    # Ini adalah nilai default dan dapat dihilangkan
    api_key=os.environ.get("ANTHROPIC_API_KEY"),
)

message = client.messages.create(
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": "Hello, Claude",
        }
    ],
    model="claude-opus-5-5",
)

for block in message.content:
    if block.type == "text":
        print(block.text)
```

<Tip>
  Pertimbangkan untuk menggunakan [python-dotenv](https://pypi.org/project/python-dotenv/) untuk menambahkan `ANTHROPIC_API_KEY="my-anthropic-api-key"` ke file `.env` Anda agar “API key” (kunci API) Anda tidak tersimpan di kontrol sumber.
</Tip>

Untuk opsi autentikasi, termasuk “Workload Identity Federation” (federasi identitas beban kerja), lihat [Autentikasi](https://platform.claude.com/docs/id/manage-claude/authentication). Jika kunci API Anda adalah [kunci akun pribadi atau akun layanan](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) yang dibatasi pada tingkat organisasi, atur ID workspace di header permintaan `anthropic-workspace-id`. Untuk opsi per permintaan pada SDK ini, lihat [Memilih workspace](https://platform.claude.com/docs/id/manage-claude/api-keys#select-a-workspace) di halaman kunci API pengembang.

## Penggunaan async

```python
import os
import asyncio
from anthropic import AsyncAnthropic

client = AsyncAnthropic(
    api_key=os.environ.get("ANTHROPIC_API_KEY"),
)


async def main() -> None:
    message = await client.messages.create(
        max_tokens=1024,
        messages=[
            {
                "role": "user",
                "content": "Hello, Claude",
            }
        ],
        model="claude-opus-5-5",
    )
    print(message.content)


asyncio.run(main())
```

### Menggunakan aiohttp untuk konkurensi yang lebih baik

Untuk performa async yang lebih baik, Anda dapat menggunakan backend HTTP `aiohttp` sebagai pengganti `httpx2` default:

```python
import os
import asyncio
from anthropic import AsyncAnthropic, DefaultAioHttpClient


async def main() -> None:
    async with AsyncAnthropic(
        api_key=os.environ.get("ANTHROPIC_API_KEY"),
        http_client=DefaultAioHttpClient(),
    ) as client:
        message = await client.messages.create(
            max_tokens=1024,
            messages=[
                {
                    "role": "user",
                    "content": "Hello, Claude",
                }
            ],
            model="claude-opus-5-5",
        )
        print(message.content)


asyncio.run(main())
```

## Respons streaming

SDK menyediakan dukungan untuk respons streaming menggunakan “Server-Sent Events” (peristiwa yang dikirim server), atau SSE.

```python
client = Anthropic()

stream = client.messages.create(
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": "Hello, Claude",
        }
    ],
    model="claude-opus-5-5",
    stream=True,
)
for event in stream:
    print(event.type)
```

Klien async menggunakan antarmuka yang persis sama:

```python
client = AsyncAnthropic()

stream = await client.messages.create(
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": "Hello, Claude",
        }
    ],
    model="claude-opus-5-5",
    stream=True,
)
async for event in stream:
    print(event.type)
```

### Helper streaming

SDK juga menyediakan helper streaming yang menggunakan context manager dan memberikan akses ke teks yang terakumulasi serta pesan akhir:

```python
async def main() -> None:
    async with client.messages.stream(
        max_tokens=1024,
        messages=[
            {
                "role": "user",
                "content": "Say hello there!",
            }
        ],
        model="claude-opus-5-5",
    ) as stream:
        async for text in stream.text_stream:
            print(text, end="", flush=True)
        print()

        message = await stream.get_final_message()
        print(message.to_json())


asyncio.run(main())
```

Streaming dengan `client.messages.stream(...)` menyediakan berbagai helper termasuk akumulasi dan event khusus SDK.

Sebagai alternatif, Anda dapat menggunakan `client.messages.create(..., stream=True)`, yang hanya mengembalikan iterable dari event dalam stream dan menggunakan lebih sedikit memori (tidak membangun objek pesan akhir untuk Anda).

## Penghitungan token

Anda dapat melihat penggunaan yang tepat untuk suatu permintaan melalui properti respons `usage`:

```python
message = client.messages.create(...)
print(message.usage)
# Usage(input_tokens=25, output_tokens=13)
```

Anda juga dapat menghitung token sebelum membuat permintaan:

```python
count = client.messages.count_tokens(
    model="claude-opus-5-5",
    messages=[{"role": "user", "content": "Hello, world"}],
)
print(count.input_tokens)  # 10
```

## Penggunaan alat

SDK ini menyediakan dukungan untuk “tool use” (penggunaan alat), yang juga dikenal sebagai function calling. Untuk detail lebih lanjut, lihat [Penggunaan alat dengan Claude](https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview).

### Helper alat

SDK menyediakan helper untuk mendefinisikan dan menjalankan alat sebagai fungsi Python murni. Decorator `@beta_tool` menghasilkan skema alat dari signature fungsi dan docstring:

```python
import json
from anthropic import Anthropic, beta_tool

client = Anthropic()


@beta_tool
def get_weather(location: str) -> str:
    """Get the weather for a given location.

    Args:
        location: The city and state, for example, San Francisco, CA
    Returns:
        A JSON-encoded string with the location, temperature, and weather condition.
    """
    return json.dumps(
        {
            "location": location,
            "temperature": "68°F",
            "condition": "Sunny",
        }
    )


# Gunakan tool_runner untuk menangani panggilan alat secara otomatis
runner = client.beta.messages.tool_runner(
    max_tokens=1024,
    model="claude-opus-5-5",
    tools=[get_weather],
    messages=[
        {"role": "user", "content": "What is the weather in SF?"},
    ],
)
for message in runner:
    print(message)
```

Pada setiap iterasi, runner mengirimkan permintaan API. Jika respons menyertakan panggilan ke salah satu alat yang diberikan, runner memanggil alat tersebut dan mengembalikan hasilnya ke model pada iterasi berikutnya.

Untuk menjalankan alat penggunaan browser atau alat penggunaan komputer dengan SDK ini, lihat [Penggunaan browser dan komputer dengan toolset SDK](https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-sdk).

## Batch pesan

SDK ini menyediakan dukungan untuk [Pemrosesan batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing) di bawah `client.messages.batches`.

### Membuat batch

Message Batches menerima array permintaan, di mana setiap objek memiliki pengenal `custom_id` dan `params` permintaan yang sama dengan Messages API standar:

```python
client.messages.batches.create(
    requests=[
        {
            "custom_id": "my-first-request",
            "params": {
                "model": "claude-opus-5-5",
                "max_tokens": 1024,
                "messages": [{"role": "user", "content": "Hello, world"}],
            },
        },
        {
            "custom_id": "my-second-request",
            "params": {
                "model": "claude-opus-5-5",
                "max_tokens": 1024,
                "messages": [{"role": "user", "content": "Hi again, friend"}],
            },
        },
    ]
)
```

### Mendapatkan hasil dari batch

Setelah Message Batch selesai diproses, yang ditandai dengan `.processing_status == 'ended'`, Anda dapat mengakses hasilnya dengan `.batches.results()`:

```python
client = anthropic.Anthropic()
batch_id = "batch_abc123"
result_stream = client.messages.batches.results(batch_id)
for entry in result_stream:
    if entry.result.type == "succeeded":
        print(entry.result.message.content)
```

## Unggahan file

Parameter permintaan yang berkaitan dengan unggahan file dapat diberikan dalam berbagai bentuk:

* Objek `PathLike` (misalnya, `pathlib.Path`)
* Tuple `(filename, content, content_type)`
* Objek mirip file `BinaryIO`

```python
from pathlib import Path
from anthropic import Anthropic

client = Anthropic()

# Unggah menggunakan path file
client.files.upload(
    file=Path("/path/to/file"),
)

# Unggah menggunakan bytes
client.files.upload(
    file=("file.txt", b"my bytes", "text/plain"),
)
```

Klien async menggunakan antarmuka yang persis sama. Jika Anda memberikan instance `PathLike`, isi file akan dibaca secara asinkron secara otomatis.

## Menangani error

SDK memunculkan subclass dari `anthropic.APIError` ketika tidak dapat terhubung ke API atau ketika API mengembalikan respons error (4xx atau 5xx). [Tipe error SDK](https://platform.claude.com/docs/id/api/errors#sdk-error-types) mencantumkan kelas-kelasnya, dan [Menangani error](https://platform.claude.com/docs/id/api/handle-errors) menunjukkan cara menangkapnya.

Dua dari kelas tersebut menyimpan detail lebih lanjut tentang suatu kegagalan:

| Kelas | Dimunculkan ketika | Letak detailnya |
| ----- | ----- | ----- |
| `APIConnectionError` | SDK tidak dapat menjangkau API, atau permintaan mengalami timeout (subclass `APITimeoutError`) | `__cause__` menyimpan exception yang mendasarinya |
| `APIStatusError` | API mengembalikan respons error | `status_code` menyimpan status, dan `response` menyimpan `httpx2.Response` mentah beserta header-nya |

## ID permintaan

Sebagian besar metode, seperti `client.messages.create()`, mengembalikan objek dengan properti `_request_id`. SDK menetapkannya dari header respons `request-id`. Sertakan properti tersebut saat Anda melaporkan permintaan ke Anthropic.

```python
message = client.messages.create(
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello, Claude"}],
    model="claude-opus-5-5",
)
print(message._request_id)  # for example, req_018EeWyXxfu5pfWkrYcMdjWG
```

Meskipun memiliki awalan `_`, `_request_id` bersifat publik. Kecuali didokumentasikan sebaliknya, properti, metode, dan modul lain dengan awalan `_` bersifat privat.

Baca `_request_id` pada objek tingkat atas. Pada objek bersarang atau pesan yang dibangun dari stream, membacanya akan memunculkan `AttributeError`. Dalam blok `with client.messages.stream(...) as stream`, baca `stream.request_id` sebagai gantinya. Untuk `stream=True`, error, dan hasil lainnya, lihat bagian [ID permintaan](https://platform.claude.com/docs/id/api/errors#request-id) di halaman error API.

## Percobaan ulang

Secara default, SDK mencoba ulang error tertentu hingga dua kali (total tiga percobaan). SDK mencoba ulang error koneksi, timeout, 408 Request Timeout, 409 Conflict, 429 Too Many Requests, dan error server 5xx.

Jika respons memiliki header `x-should-retry` (`true` atau `false`), SDK mengikuti header tersebut alih-alih status. Di antara percobaan, SDK menunggu selama yang ditentukan oleh header `retry-after`, atau SDK menggunakan exponential backoff yang singkat.

Gunakan opsi `max_retries` untuk mengonfigurasi atau menonaktifkan percobaan ulang:

```python
# Konfigurasikan default untuk semua permintaan:
client = Anthropic(
    max_retries=0,  # default is 2
)

# Atau, konfigurasikan per permintaan:
client.with_options(max_retries=5).messages.create(
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello, Claude"}],
    model="claude-opus-5-5",
)
```

## Timeout

Secara default, permintaan non-streaming akan timeout setelah 10 menit. Anda dapat mengonfigurasi ini dengan opsi `timeout`, yang menerima float atau objek `httpx2.Timeout`:

```python
import httpx2
from anthropic import Anthropic

# Konfigurasikan nilai default untuk semua permintaan:
client = Anthropic(
    timeout=20.0,  # 20 seconds (default is 10 minutes)
)

# Kontrol yang lebih terperinci:
client = Anthropic(
    timeout=httpx2.Timeout(60.0, read=5.0, write=10.0, connect=2.0),
)

# Timpa per permintaan:
client.with_options(timeout=5.0).messages.create(
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello, Claude"}],
    model="claude-opus-5-5",
)
```

Saat timeout, SDK akan memunculkan `APITimeoutError`.

Perhatikan bahwa permintaan yang timeout akan [dicoba ulang dua kali secara default](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/python#retries).

Secara default, stream yang telah dimulai akan gagal setelah 5 menit tanpa data. Untuk mengubah batas tersebut, berikan `timeout` ke `with_options()` untuk permintaan streaming (`None` untuk tanpa batas). `timeout` yang ditetapkan pada klien juga mengubah batas untuk permintaan non-streaming.

## Permintaan panjang

<Warning>
  Pertimbangkan untuk menggunakan [Messages API streaming](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/python#streaming-responses) untuk permintaan yang berjalan lebih lama.
</Warning>

Hindari menetapkan nilai `max_tokens` yang besar tanpa menggunakan streaming. Beberapa jaringan mungkin memutus koneksi yang idle setelah periode waktu tertentu, yang dapat menyebabkan permintaan gagal atau [timeout](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/python#timeouts) tanpa menerima respons dari Anthropic.

SDK akan memunculkan `ValueError` jika permintaan non-streaming diperkirakan memakan waktu lebih dari sekitar 10 menit. Memberikan `stream=True` atau menimpa opsi `timeout` di tingkat klien atau permintaan akan menonaktifkan error ini.

Perkiraan latensi permintaan yang lebih lama dari [timeout](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/python#timeouts) untuk permintaan non-streaming akan menyebabkan klien mengakhiri koneksi dan mencoba ulang tanpa menerima respons.

SDK menetapkan opsi [TCP socket keep-alive](https://tldp.org/HOWTO/TCP-Keepalive-HOWTO/overview.html) untuk mengurangi dampak timeout koneksi idle pada beberapa jaringan. Ini dapat ditimpa dengan memberikan opsi `http_client` kustom ke klien.

## Paginasi otomatis

Metode list di Claude API dipaginasi. Anda dapat menggunakan sintaks `for` untuk melakukan iterasi item di semua halaman:

```python
client = Anthropic()

all_batches = []
# Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
for batch in client.messages.batches.list(limit=20):
    all_batches.append(batch)
print(all_batches)
```

Untuk iterasi async:

```python
async def main() -> None:
    all_batches = []
    async for batch in client.messages.batches.list(limit=20):
        all_batches.append(batch)
    print(all_batches)


asyncio.run(main())
```

Sebagai alternatif, Anda dapat menggunakan metode `.has_next_page()`, `.next_page_info()`, atau `.get_next_page()` untuk kontrol yang lebih terperinci saat bekerja dengan halaman:

```python
first_page = await client.messages.batches.list(limit=20)

if first_page.has_next_page():
    print(
        f"will fetch next page using these details: {first_page.next_page_info()}"
    )
    next_page = await first_page.get_next_page()
    print(f"number of items on the next page: {len(next_page.data)}")

# Hapus `await` untuk penggunaan non-async.
```

Atau bekerja langsung dengan data yang dikembalikan:

```python
first_page = await client.messages.batches.list(limit=20)

print(f"next page cursor: {first_page.last_id}")
for batch in first_page.data:
    print(batch.id)

# Hapus `await` untuk penggunaan non-async.
```

## Header default

SDK secara otomatis mengirimkan header `anthropic-version` yang diatur ke versi API untuk versi mayor SDK ini (lihat [Pembuatan versi semantik](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/python#semantic-versioning)).

Jika perlu, Anda dapat menimpanya dengan menetapkan header default pada objek klien atau per permintaan.

<Warning>
  Menimpa header default dapat mengakibatkan tipe yang salah dan perilaku lain yang tidak terduga atau tidak terdefinisi dalam SDK.
</Warning>

```python
# Atur header default untuk semua permintaan pada klien
client = Anthropic(
    default_headers={"anthropic-version": "My-Custom-Value"},
)

# Atau timpa per permintaan
client.messages.with_raw_response.create(
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello, Claude"}],
    model="claude-opus-5-5",
    extra_headers={"anthropic-version": "My-Custom-Value"},
)
```

## Sistem tipe

### Parameter permintaan

Parameter permintaan bersarang adalah [TypedDicts](https://docs.python.org/3/library/typing.html#typing.TypedDict). Respons adalah [model Pydantic](https://docs.pydantic.dev), yang juga memiliki metode helper untuk hal-hal seperti serialisasi kembali ke JSON ([Pydantic `v1`](https://docs.pydantic.dev/1.10/usage/models/), [Pydantic `v2`](https://docs.pydantic.dev/latest/concepts/serialization/)).

Permintaan dan respons bertipe menyediakan auto-complete dan dokumentasi di dalam editor Anda. Jika Anda ingin melihat error tipe di VS Code untuk membantu menemukan bug lebih awal, atur `python.analysis.typeCheckingMode` ke `basic`.

### Model respons

Untuk mengonversi model Pydantic menjadi dictionary, gunakan metode helper:

```python
message = client.messages.create(...)

# Konversi ke string JSON
json_str = message.to_json()

# Konversi ke dictionary
data = message.to_dict()
```

### Menangani field null versus field yang hilang

Field respons yang terdokumentasi bernilai `None` baik ketika bernilai `null` maupun ketika API tidak mengembalikannya (tidak ada). Untuk membedakan keduanya, periksa `model_fields_set`:

```python
client = Anthropic()

response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}],
)
if response.stop_sequence is None:
    if "stop_sequence" not in response.model_fields_set:
        print("field was not in the response")
    else:
        print("field was null")
```

## Penggunaan lanjutan

### Mengakses data respons mentah (misalnya, header)

Untuk mengakses respons HTTP mentah, panggil metode melalui properti `.with_raw_response` dari sebuah sumber daya atau dari klien. Ini berguna untuk mengakses header respons atau metadata lainnya:

```python
client = Anthropic()

response = client.messages.with_raw_response.create(
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello, Claude"}],
    model="claude-opus-5-5",
)

print(response.headers.get("request-id"))
message = (
    response.parse()
)  # get the object that `messages.create()` would have returned
print(message.content)
```

Metode-metode ini mengembalikan objek `APIResponse`, yang atribut `.http_response`-nya menyimpan `httpx2.Response`. Pada klien async, metode-metode ini mengembalikan `AsyncAPIResponse`, dan Anda harus melakukan await pada `.parse()`, `.read()`, `.text()`, dan `.json()`.

### Streaming body respons

Untuk melakukan streaming body respons sendiri, gunakan `.with_streaming_response` sebagai context manager:

```python
with client.messages.with_streaming_response.create(
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello, Claude"}],
    model="claude-opus-5-5",
) as response:
    print(response.headers.get("request-id"))

    for line in response.iter_lines():
        print(line)
```

Context manager diperlukan agar respons ditutup dengan andal.

`.with_streaming_response` hanya membaca body saat Anda memanggil metode seperti salah satu berikut:

* **Sekaligus:** `.read()`, `.text()`, atau `.json()`
* **Secara bertahap:** `.iter_bytes()`, `.iter_text()`, atau `.iter_lines()`
* **Sebagai objek yang dikembalikan oleh metode:** `.parse()`

Pada klien async, gunakan `async with`, lakukan loop pada metode `iter_` dengan `async for`, dan lakukan await pada metode lainnya.

Sebaliknya, `.with_raw_response` membaca seluruh body saat Anda membuat permintaan, kecuali jika metode tersebut melakukan streaming hasilnya, seperti dengan `stream=True`. Untuk melakukan streaming output Claude sebagai event, lihat bagian [Respons streaming](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/python#streaming-responses).

### Logging

SDK menggunakan modul `logging` dari library standar.

Anda dapat mengaktifkan logging dengan mengatur variabel lingkungan `ANTHROPIC_LOG` ke `debug` atau `info`. Pada level `info`, SDK mencatat satu baris untuk setiap permintaan. Pada level `debug`, SDK juga mencatat body permintaan, sehingga prompt Anda muncul di log Anda. Log debug dapat menyertakan kredensial, jadi jaga agar log tersebut tetap privat.

Perintah berikut mengatur level ke `debug`:

```bash
export ANTHROPIC_LOG=debug
```

### Tracing OpenTelemetry

Saat aplikasi Anda mendaftarkan tracer provider OpenTelemetry, SDK memancarkan span untuk setiap permintaan yang dikirimnya. Untuk mengirim span ke platform observabilitas Anda, lihat [Menyiapkan OpenTelemetry dengan Anthropic SDK](https://platform.claude.com/docs/id/manage-claude/opentelemetry/sdk).

### Membuat permintaan kustom/tidak terdokumentasi

Library ini memiliki tipe untuk akses yang mudah ke API yang terdokumentasi. Jika Anda perlu mengakses endpoint, parameter, atau properti respons yang tidak terdokumentasi, library ini tetap dapat digunakan.

#### Endpoint tidak terdokumentasi

Untuk membuat permintaan ke endpoint yang tidak terdokumentasi, Anda dapat menggunakan `client.get`, `client.post`, dan verb HTTP lainnya. Opsi pada klien, seperti percobaan ulang, tetap diterapkan saat membuat permintaan ini.

```python
import httpx2

response = client.post(
    "/foo",
    cast_to=httpx2.Response,
    body={"my_param": True},
)

print(response.json())
```

#### Parameter permintaan tidak terdokumentasi

Jika Anda ingin mengirim parameter tambahan secara eksplisit, Anda dapat melakukannya dengan opsi permintaan `extra_query`, `extra_body`, dan `extra_headers`.

<Warning>
  Parameter `extra_` menimpa parameter terdokumentasi dengan nama yang sama. Demi alasan keamanan, gunakan metode ini hanya dengan data input yang tepercaya.
</Warning>

#### Properti respons tidak terdokumentasi

Untuk mengakses properti respons yang tidak terdokumentasi, Anda dapat mengakses field tambahan seperti `response.unknown_prop`. Anda juga bisa mendapatkan semua field tambahan pada model Pydantic sebagai dict dengan `response.model_extra`.

### Mengonfigurasi klien HTTP

SDK mengirimkan permintaan dengan [httpx2](https://httpx2.pydantic.dev), sebuah fork dari `httpx` yang kompatibel secara API. Untuk menyesuaikan klien HTTP, termasuk proxy dan transport, berikan [klien httpx2](https://httpx2.pydantic.dev/api/#client) Anda sendiri sebagai `http_client`:

```python
from anthropic import Anthropic, DefaultHttpxClient

client = Anthropic(
    # Atau gunakan variabel lingkungan `ANTHROPIC_BASE_URL`
    base_url="http://my.test.server.example.com:8083",
    http_client=DefaultHttpxClient(
        proxy="http://my.test.proxy.example.com",
    ),
)
```

Jika Anda memberikan `proxy` dan `transport` sekaligus ke `DefaultHttpxClient`, permintaan akan melewati proxy dan tidak menggunakan transport.

Anda juga dapat menyesuaikan klien per permintaan dengan menggunakan `with_options()`:

```python
client.with_options(http_client=DefaultHttpxClient(...))
```

<Note>
  Gunakan `DefaultHttpxClient` dan `DefaultAsyncHttpxClient` alih-alih `httpx2.Client` dan `httpx2.AsyncClient` mentah untuk memastikan konfigurasi default SDK (seperti timeout dan batas koneksi) tetap dipertahankan. Argumen `http_client` harus berupa klien `httpx2`. Memberikan klien dari paket `httpx` yang terpisah akan memunculkan `TypeError`.
</Note>

Alat tracing dan mocking yang mem-patch `httpx` itu sendiri, seperti `HTTPXClientInstrumentor` dari OpenTelemetry, integrasi `httpx` dari Sentry, `respx`, atau `pytest-httpx`, secara default tidak melihat permintaan SDK. Untuk menggunakannya, panggil `httpx2.alias_httpx()` sekali saat startup, sebelum ada yang mengimpor `httpx`. Ini membuat `import httpx` di-resolve ke `httpx2` untuk seluruh proses.

Di `pytest`, panggilan di `conftest.py` berjalan terlambat untuk `respx` dan `pytest-httpx` karena plugin keduanya mengimpor `httpx` terlebih dahulu. Panggil `httpx2.alias_httpx()` di modul Anda sendiri, lalu jalankan `python -m pytest -p <module>` untuk memuat modul tersebut terlebih dahulu.

### Mengelola sumber daya HTTP

Secara default, library menutup koneksi HTTP yang mendasarinya setiap kali klien di-[garbage collect](https://docs.python.org/3/reference/datamodel.html#object.__del__). Anda dapat menutup klien secara manual menggunakan metode `.close()` jika diinginkan, atau dengan context manager yang menutup saat keluar.

```python
with Anthropic() as client:
    message = client.messages.create(...)

# Klien HTTP ditutup secara otomatis
```

## Fitur beta

Fitur beta memungkinkan Anda mencoba fungsionalitas baru dan memberikan umpan balik awal. Anda dapat memeriksa ketersediaan semua kemampuan dan alat Claude di [Ikhtisar fitur](https://platform.claude.com/docs/id/build-with-claude/overview).

Anda dapat mengakses sebagian besar fitur API beta melalui properti `beta` pada klien. Untuk mengaktifkan fitur beta tertentu, Anda perlu menambahkan [header beta](https://platform.claude.com/docs/id/api/beta-headers) yang sesuai ke field `betas` saat membuat pesan.

Misalnya, untuk mengaktifkan [pengeditan konteks](https://platform.claude.com/docs/id/build-with-claude/context-editing):

```python
client = Anthropic()

response = client.beta.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello, Claude"}],
    betas=["context-management-2025-06-27"],
)
```

## Integrasi platform

<Note>
  Untuk panduan penyiapan platform terperinci beserta contoh kode, lihat:

  * [Amazon Bedrock (`bedrock-mantle`)](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock)
  * [Amazon Bedrock (`bedrock-runtime`)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy)
  * [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws)
  * [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed)
  * [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

  Lihat juga [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed).
</Note>

Keenam kelas klien disertakan dalam paket dasar `anthropic`:

| Penyedia | Klien | Dependensi tambahan |
| ----- | ----- | ----- |
| Claude Models on Google Cloud (Google managed) | `from anthropic import AnthropicVertex` | `pip install "anthropic[vertex]"` |
| Bedrock | `from anthropic import AnthropicBedrockMantle` | `pip install "anthropic[bedrock]"` |
| Bedrock (jalur `bedrock-runtime`) | `from anthropic import AnthropicBedrock` | `pip install "anthropic[bedrock]"` |
| Claude Platform on AWS | `from anthropic import AnthropicAWS` | `pip install "anthropic[aws]"` |
| Claude Models on Google Cloud (Anthropic managed) | `from anthropic import AnthropicGoogleCloud` | `pip install "anthropic[google_cloud]"` |
| Foundry | `from anthropic import AnthropicFoundry` | Tidak ada |

Klien `AnthropicAWS` masih dalam tahap beta. Berikan `workspace_id` ke konstruktor atau atur variabel lingkungan `ANTHROPIC_AWS_WORKSPACE_ID`. Klien `AnthropicGoogleCloud` juga masih dalam tahap beta. Berikan `workspace_id` ke konstruktor atau atur variabel lingkungan `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID`. Lihat [Resolusi proyek, lokasi, dan workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#project-location-and-workspace-resolution) untuk mengetahui cara klien menentukan ID workspace.

Gunakan `AnthropicBedrockMantle` dengan endpoint `bedrock-mantle`, dan `AnthropicBedrock` dengan API `InvokeModel` pada endpoint `bedrock-runtime`.

## Pembuatan versi semantik

Paket ini umumnya mengikuti konvensi [SemVer](https://semver.org/spec/v2.0.0.html), meskipun perubahan tertentu yang tidak kompatibel ke belakang dapat dirilis sebagai versi minor:

1. Perubahan yang hanya memengaruhi tipe statis, tanpa merusak perilaku runtime.
2. Perubahan pada internal library yang secara teknis bersifat publik tetapi tidak dimaksudkan atau didokumentasikan untuk penggunaan eksternal.
3. Perubahan yang tidak diperkirakan akan berdampak pada sebagian besar pengguna dalam praktiknya.

Setiap permintaan ke Claude API menggunakan versi API. Dengan SDK ini, permintaan Anda menggunakan versi API yang berlaku saat versi mayor SDK Anda dirilis, sehingga Anda beralih ke versi API baru dengan melakukan upgrade ke versi mayor baru. Versi 2.0.0 adalah yang pertama menggunakan `2026-10-21`. Lihat [Migrasi ke versi API 2026-10-21](https://platform.claude.com/docs/id/api/migration-2026-10-21#upgrade) untuk cara melakukan upgrade.

### Menentukan versi yang terinstal

Jika Anda telah melakukan upgrade ke versi terbaru tetapi tidak melihat fitur baru yang Anda harapkan, kemungkinan lingkungan Python Anda masih menggunakan versi yang lebih lama. Anda dapat menentukan versi yang digunakan saat runtime dengan:

```python
print(anthropic.__version__)
```

## Sumber daya tambahan

* [Repositori GitHub](https://github.com/anthropics/anthropic-sdk-python)
* [Referensi API Python](https://platform.claude.com/docs/id/api/python)
* [Streaming pesan](https://platform.claude.com/docs/id/build-with-claude/streaming)
* [Penggunaan alat dengan Claude](https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview)
