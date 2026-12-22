---
source: platform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/cli/using
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 7e85de65b5e9c8a65d7c2cc9af3e9868ee24b84f346e670fc3b13b885e3db9c1
---

---
title: Menggunakan CLI
url: https://platform.claude.com/docs/id/cli-sdks-libraries/cli/using
description: Struktur perintah, format output, transformasi GJSON, body permintaan, dan debugging untuk CLI ant.
---

Halaman ini membahas mekanisme input dan output CLI `ant` yang berlaku di setiap endpoint. Untuk menginstal dan melakukan autentikasi, lihat [Mulai cepat CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart). Untuk merangkai perintah dan mengelola versi sumber daya, lihat [Scripting dan otomatisasi CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/scripting).

## Struktur perintah

Perintah mengikuti pola `resource action`. Sumber daya bersarang menggunakan titik dua:

```text wrap
ant <resource>[:<subresource>] <action> [flags]
```

Jalankan `ant --help` untuk daftar sumber daya lengkap, atau tambahkan `--help` ke subperintah mana pun untuk melihat flag-nya.

Sumber daya dalam beta (termasuk agen, sesi, deployment, dan lingkungan) berada di bawah prefiks `beta:`. Perintah dalam namespace ini secara otomatis mengirimkan header `anthropic-beta` yang sesuai untuk sumber daya tersebut, sehingga Anda tidak perlu meneruskannya sendiri. Gunakan `--beta <header>` hanya untuk menimpa default (misalnya, untuk memilih versi skema yang berbeda).

```bash
ant models list
ant messages create --model claude-opus-5-6 --max-tokens 1024 ...
ant beta:agents retrieve --agent-id agent_01...
ant beta:sessions:events list --session-id session_01...
```

### Flag global

| Flag | Deskripsi |
| ----- | ----- |
| `--profile` | Profil bernama yang digunakan untuk perintah ini. Dengan [versi terbaru `ant`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#installation), flag ini lebih diutamakan daripada `ANTHROPIC_API_KEY` dan `ANTHROPIC_AUTH_TOKEN`. Lihat [Beralih antar workspace](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#switch-between-workspaces) di Opsi autentikasi CLI. |
| `--api-key-stdin` | Membaca kunci API dari standard input. Flag ini membaca seluruh standard input, jadi teruskan body permintaan dengan [flag](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/using#flags). |
| `--auth-token-stdin` | Membaca bearer token dari standard input. Flag ini membaca seluruh standard input, jadi teruskan body permintaan dengan [flag](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/using#flags). |
| `--format` | Format output: `auto`, `json`, `jsonl`, `yaml`, `pretty`, `raw`, `explore` |
| `--transform` | Memfilter atau membentuk ulang respons dengan path GJSON. Lihat [Mentransformasi output dengan GJSON](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/using#transform-output-with-gjson). |
| `-r`, `--raw-output` | Mencetak hasil string tanpa tanda kutip di sekelilingnya, seperti `jq -r` |
| `--base-url` | Menimpa URL dasar API |
| `--workspace-id` | ID workspace (`wrkspc_...`) yang dikirim sebagai header `anthropic-workspace-id`, untuk [kunci API yang dibatasi pada organisasi](https://platform.claude.com/docs/id/manage-claude/api-keys#select-a-workspace). Sama dengan mengatur `ANTHROPIC_WORKSPACE_ID`. Perintah [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api) menerima `--workspace-id` tersendiri, yang menyebutkan workspace yang dikelolanya. |
| `--debug` | Mencetak permintaan dan respons HTTP lengkap ke stderr |
| `--color`, `--no-color` | Mengaktifkan atau menonaktifkan output berwarna. Secara default, standard output hanya berwarna saat ditulis ke terminal. Kedua flag ini menimpa variabel lingkungan `NO_COLOR`, tetapi tidak menimpa `FORCE_COLOR`. |
| `--format-error`, `--transform-error` | Sama seperti `--format` dan `--transform` tetapi diterapkan pada [respons error](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/scripting#inspect-errors) |
| `--google-cloud-*` | Pengaturan untuk [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed). Gunakan flag ini sebagai pengganti `--workspace-id` dan `--base-url`. Flag-flag tersebut adalah `--google-cloud-project`, `--google-cloud-workspace-id`, `--google-cloud-location`, dan `--google-cloud-base-url`. Untuk nilai default dan variabel lingkungan, lihat bagian [Resolusi proyek, lokasi, dan workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#project-location-and-workspace-resolution) di halaman tersebut. |

## Format output

`auto` dan `json` mencetak JSON dengan indentasi. `pretty` menggambar kotak di sekeliling respons agar mudah dibaca orang, dan output-nya bukan JSON.

Perintah yang membuat atau memodifikasi sumber daya secara default menggunakan `auto`. Perintah list dan retrieve secara default menggunakan [penjelajah interaktif](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/using#interactive-explorer) saat menulis ke terminal, dan JSON dengan indentasi saat di-pipe. Timpa salah satu default tersebut dengan `--format`:

```bash
ant models retrieve --model-id claude-opus-5-6 --format yaml
```

```yaml Output
type: model
id: claude-opus-5-6
...
```

Endpoint list melakukan paginasi otomatis. Untuk mem-parsing output list dalam skrip, gunakan `--format jsonl`. Setiap item adalah satu baris JSON, sehingga `head` dan `grep` mengembalikan item secara utuh. Dengan `--format yaml`, item dari sebuah list atau event dari sebuah stream membentuk satu list YAML yang dapat dibaca oleh parser YAML. Dengan `--format yaml --raw-output`, string yang dipilih oleh `--transform` justru dicetak sebagai baris biasa, bukan sebagai list YAML.

### Penjelajah interaktif

Penjelajah adalah TUI lipat-dan-cari untuk menelusuri respons berukuran besar. Tombol panah memperluas dan menciutkan node, `/` melakukan pencarian, dan `q` keluar. Perintah list dan retrieve membukanya secara default saat terhubung ke terminal. Teruskan `--format explore` untuk membukanya secara eksplisit:

```bash
ant models list --format explore
```

## Mentransformasi output dengan GJSON

Gunakan `--transform` untuk membentuk ulang respons sebelum dicetak. Ekspresinya adalah [path GJSON](https://github.com/tidwall/gjson/blob/master/SYNTAX.md). Untuk endpoint list, transformasi dijalankan terhadap setiap item secara individual, bukan terhadap envelope:

```bash
ant beta:agents list --transform "{id,name,model}" --format jsonl
```

```jsonl Output
{"id": "agent_011CYm1BLqPX...", "name": "Docs CLI Test Agent", "model": "claude-opus-5-6"}
{"id": "agent_011CYkVwfaEt...", "name": "Coffee Making Assistant", "model": "claude-opus-5-6"}
{"id": "agent_011CYixHhtUP...", "name": "Coding Assistant", "model": "claude-opus-5-6"}
```

Apa yang terjadi ketika ekspresi tidak cocok dengan apa pun bergantung pada objek yang menjadi sasarannya:

* **Body respons:** Perintah gagal. Perintah mencetak error dan body ke stderr, tidak mencetak apa pun ke stdout, dan keluar dengan kode 1. CLI sudah mengirimkan permintaan, sehingga perintah yang membuat atau mengubah sumber daya tetap melakukannya. Kasus ini mencakup perintah yang mengembalikan satu sumber daya dan perintah list dengan `--format raw`.
* **Setiap item dari list atau stream:** Item dicetak secara utuh, dan perintah tidak gagal.

### Mengekstrak nilai skalar

Untuk menangkap satu field sebagai string tanpa tanda kutip (misalnya, ID dari sumber daya yang baru dibuat), pasangkan `--transform` dengan `--raw-output`. Hasilnya dicetak tanpa tanda kutip JSON dan siap ditetapkan ke variabel shell:

```bash
AGENT_ID=$(ant beta:agents create \
  --name "My Agent" \
  --model '{id: claude-opus-5-6}' \
  --transform id --raw-output)
```

<Note>
  `--raw-output` berbeda dari `--format raw`. `--raw-output` menghapus tanda kutip JSON dari hasil string, seperti `jq -r`. `--format raw` mencetak byte JSON mentah dari body respons tanpa paginasi otomatis; pada endpoint list, opsi ini menerapkan `--transform` ke envelope paginasi, bukan ke setiap item.
</Note>

## Meneruskan body permintaan

Mekanisme input yang tepat bergantung pada bentuk datanya. Gunakan **flag** untuk field skalar dan nilai terstruktur yang pendek. Teruskan dokumen melalui **stdin** untuk body bersarang atau multibaris. Gunakan **referensi `@file`** untuk memasukkan isi file ke field string atau biner.

### Flag

Field skalar dipetakan langsung ke flag. Field terstruktur menerima sintaks longgar mirip YAML (kunci tanpa tanda kutip, tanda kutip opsional di sekitar string) atau JSON ketat:

```bash
ant beta:sessions create \
  --agent '{type: agent, id: agent_011CYm1BLqPXpQRk5khsSXrs, version: 1}' \
  --environment-id env_01595EKxaaTTGwwY3kyXdtbs \
  --title "CLI docs test session"
```

Flag yang dapat diulang membangun array. Setiap `--tool` atau `--event` menambahkan satu elemen:

```bash
ant beta:agents create \
  --name "Research Agent" \
  --model '{id: claude-opus-5-6}' \
  --tool '{type: agent_toolset_20260401}' \
  --tool '{type: custom, name: search_docs, description: Search the documentation, input_schema: {type: object, properties: {query: {type: string}}}}'
```

### Stdin

Untuk menyediakan body permintaan lengkap, teruskan dokumen JSON atau YAML melalui stdin. CLI mengirimkan setiap field dari dokumen tersebut, termasuk field bersarang yang tidak cocok dengan flag mana pun. CLI menggabungkan field dokumen dengan flag Anda, dengan flag yang diutamakan. Heredoc praktis digunakan untuk YAML multibaris. Beri tanda kutip pada delimiter (seperti pada `<<'YAML'`) untuk menonaktifkan ekspansi variabel di dalam body.

```bash
ant beta:agents create <<'YAML'
name: Research Agent
model: claude-opus-5-6
system: |
  You are a research assistant. Cite sources for every claim.
tools:
  - type: agent_toolset_20260401
YAML
```

Jika dokumen dihasilkan oleh perintah lain, simpan dokumen tersebut ke file, lalu redirect file tersebut, seperti pada `< body.json`. Jangan mem-pipe-nya. Jika dokumen datang terlambat, CLI dapat mengirimkan permintaan tanpa dokumen tersebut dan tanpa memberikan peringatan.

CLI memperluas [referensi file](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/using#file-references), seperti `@./notes.txt`, dalam dokumen stdin: CLI membaca file yang disebutkan oleh dokumen tersebut dan mengirimkan isinya dalam permintaan.

<Warning>
  Dokumen stdin dapat menyebutkan file apa pun yang dapat Anda baca. Gunakan dokumen tersebut hanya jika Anda memercayai sumbernya sama seperti Anda memercayai baris perintah Anda sendiri.
</Warning>

### Referensi file

Flag yang menerima path file, seperti `--file` pada perintah upload, menerima path biasa:

```bash
ant files upload --file ./report.pdf
```

Untuk menyisipkan isi file ke dalam field bernilai string di dalam dokumen stdin, beri prefiks `@` pada path dan bungkus path tersebut dengan tanda kutip:

```bash
ant beta:agents create \
  --name "Researcher" --model '{id: claude-opus-5-6}' <<'YAML'
system: "@./prompts/researcher.txt"
YAML
```

Nilai flag terstruktur bekerja dengan cara yang sama. Untuk mengirim PDF ke Messages API:

```bash
ant messages create \
  --model claude-opus-5-6 \
  --max-tokens 1024 \
  --message '{role: user, content: [
    {type: document, source: {type: base64, media_type: application/pdf, data: "@./scan.pdf"}},
    {type: text, text: "Extract the text from this scanned document."}
  ]}'
```

CLI mendeteksi jenis file dan mengenkode file biner sebagai base64 secara otomatis. Untuk memaksakan encoding tertentu, gunakan `@file://` untuk teks biasa atau `@data://` untuk base64.

Dalam dokumen stdin atau nilai flag terstruktur, seperti nilai `--message`, escape `@` di awal untuk mengirimkannya sebagai teks. Escape bergantung pada tanda kutip di dalam YAML atau JSON itu sendiri, bukan pada tanda kutip shell:

* **YAML atau JSON dengan tanda kutip ganda:** `"\\@username"`
* **YAML dengan tanda kutip tunggal atau tanpa tanda kutip:** `\@username`

## Header kustom

Untuk menambahkan header HTTP Anda sendiri ke permintaan API dari CLI, atur variabel lingkungan `ANTHROPIC_CUSTOM_HEADERS`. Misalnya, proxy atau gateway di antara CLI dan API mungkin memerlukan sebuah header. Tulis setiap header sebagai `Name: value`, dengan satu header di setiap baris. Untuk menggunakan variabel ini, jalankan [versi terbaru `ant`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#installation).

```bash
ANTHROPIC_CUSTOM_HEADERS="X-Team: docs
X-Environment: staging" ant models list
```

Untuk melihat header yang dikirim oleh sebuah perintah, jalankan perintah tersebut dengan [flag `--debug`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/using#debugging).

CLI mengirimkan kunci API Anda di [header `Authorization`](https://platform.claude.com/docs/id/api/migration-2026-10-21#sdk-authorization-bearer). Jika proxy atau gateway memerlukan kunci tersebut di `X-Api-Key`, tambahkan baris `X-Api-Key: <key>` ke `ANTHROPIC_CUSTOM_HEADERS`. Kemudian, hapus pengaturan `ANTHROPIC_API_KEY` dan `ANTHROPIC_AUTH_TOKEN` agar CLI tidak juga mengirimkan `Authorization`.

Dengan `--profile`, permintaan mengabaikan `ANTHROPIC_BASE_URL` serta baris `Authorization` atau `X-Api-Key` apa pun di `ANTHROPIC_CUSTOM_HEADERS`, kecuali Anda mem-pipe kunci atau token ke perintah tersebut. Tentukan proxy atau gateway dengan `--base-url` atau `base_url` milik profil. Untuk aturan lainnya, lihat [Beralih antar workspace](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#switch-between-workspaces) di Opsi autentikasi CLI.

Jika Anda mengekspor `ANTHROPIC_CUSTOM_HEADERS`, program lain yang membacanya di terminal yang sama juga akan mengirimkan header tersebut. Ini termasuk Claude Code dan program yang menggunakan SDK.

Pada [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), CLI mengabaikan `ANTHROPIC_CUSTOM_HEADERS`, sehingga header kustom tidak tersedia.

## Debugging

Tambahkan `--debug` ke perintah mana pun untuk mencetak permintaan dan respons HTTP yang persis (header dan body) ke stderr. Kunci API disamarkan.

```bash
ant --debug beta:agents list
```

```text Output wrap
GET /v1/agents HTTP/1.1
Host: api.anthropic.com
Anthropic-Beta: managed-agents-2026-04-01
Anthropic-Version: 2026-10-21
Authorization: Bearer <REDACTED>
...
```

## Sumber daya yang tersedia

Setiap sumber daya API yang diekspos oleh CLI didokumentasikan dalam [referensi API](https://platform.claude.com/docs/id/api/cli/messages/create). Untuk daftar lokal, jalankan `ant --help`, dan tambahkan `--help` ke subperintah mana pun untuk melihat flag dan parameternya.

## Langkah selanjutnya

<CardGroup cols={3}>
  <Card title="Scripting dan otomatisasi CLI" icon="code" href="https://platform.claude.com/docs/id/cli-sdks-libraries/cli/scripting">
    Kontrol versi untuk sumber daya API, pola scripting, dan penggunaan dari Claude Code
  </Card>

  <Card title="Referensi API" icon="book" href="https://platform.claude.com/docs/id/api/cli/messages/create">
    Parameter khusus endpoint, field permintaan, dan skema respons
  </Card>

  <Card title="Opsi autentikasi CLI" icon="lock" href="https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication">
    Kunci API, host headless, beberapa workspace, dan profil bernama
  </Card>
</CardGroup>
