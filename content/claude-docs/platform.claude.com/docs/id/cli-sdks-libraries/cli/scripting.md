---
source: platform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/cli/scripting
fetched_at: 2026-12-11T02:15:53.901275Z
sha256: 0c6372021e5b8ad6b686638a7765e510b1dc6f23e35e0401e9f34a3fecb9b59d
---

---
title: Scripting dan otomatisasi CLI
url: https://platform.claude.com/docs/id/cli-sdks-libraries/cli/scripting
description: Kelola versi sumber daya API sebagai file dengan ant apply, rangkai perintah CLI ant dalam skrip, operasikan sumber daya dari Claude Code, dan autentikasi panggilan curl dengan kredensial CLI.
---

Halaman ini membahas alur kerja berorientasi tugas yang dibangun di atas CLI `ant`. Untuk flag dan opsi output yang mendasarinya, lihat [Menggunakan CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/using).

## Mengelola versi sumber daya API

Untuk menyimpan agen, lingkungan, dan sumber daya Claude Managed Agents lainnya sebagai file di repositori Anda, lihat [Kelola sumber daya sebagai kode dengan ant apply](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/apply).

### Menjalankan agen yang telah diterapkan dari shell

Setelah agen dan lingkungan tersedia, Anda dapat menjalankan sesi dari shell:

<Steps>
  <Step title="Mulai sesi">
    Berikan ID agen dan ID lingkungan ke perintah pembuatan sesi. Setelah `ant apply`, baca ID tersebut dari `claude-lock.json`: setiap entri di bawah `resources` memiliki `id`, dan untuk proyek di [Kelola sumber daya sebagai kode dengan ant apply](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/apply) entrinya adalah `./agents/summarizer.md` dan `./environments/cloud.yaml`.

    ```bash
    ant beta:sessions create \
      --agent agent_011CYm1BLqPXpQRk5khsSXrs \
      --environment-id env_01595EKxaaTTGwwY3kyXdtbs \
      --title "Summarization task"
    ```

    ```json Output
    {
      "id": "session_01JZCh78XvmxJjiXVy3oSi7K",
      "status": "running"
      /* ... */
    }
    ```
  </Step>

  <Step title="Kirim pesan pengguna">
    Salin `id` sesi dari output sebelumnya ke `--session-id`:

    ```bash
    ant beta:sessions:events send \
      --session-id session_01JZCh78XvmxJjiXVy3oSi7K \
      --event '{type: user.message, content: [{type: text, text: "Summarize the benefits of type safety in one sentence."}]}'
    ```
  </Step>

  <Step title="Baca percakapan">
    Setelah agen membalas, tampilkan daftar event. `--transform` dijalankan terhadap setiap event dalam daftar, sehingga perintah ini mencetak teks dari setiap pesan secara berurutan. `--format auto` menggantikan penjelajah interaktif yang secara default dibuka oleh perintah list di terminal:

    ```bash
    ant beta:sessions:events list \
      --session-id session_01JZCh78XvmxJjiXVy3oSi7K \
      --transform 'content.0.text' \
      --raw-output \
      --format auto
    ```

    ```text Output wrap
    Summarize the benefits of type safety in one sentence.
    Type safety catches errors at compile time rather than runtime, reducing bugs, improving code clarity, enabling better tooling support, and making codebases easier to maintain and refactor with confidence.
    ```

    <Tip>
      Untuk memantau sesi saat berjalan, gunakan `ant beta:sessions:events stream --session-id session_01JZCh78XvmxJjiXVy3oSi7K --format jsonl`, yang menulis setiap event ke stdout saat event tersebut tiba.
    </Tip>
  </Step>
</Steps>

## Pola scripting

CLI dirancang agar dapat dikombinasikan dengan perangkat shell standar.

### Merangkai output list ke perintah kedua

`--transform id --raw-output` pada endpoint list menghasilkan satu ID polos di setiap baris, sehingga alat standar seperti `head` dan `xargs` dapat langsung digunakan. Ambil hasil pertama, lalu berikan ke perintah berikutnya:

```bash
FIRST_AGENT=$(ant beta:agents list --transform id --raw-output | head -1)

ant beta:agents:versions list --agent-id "$FIRST_AGENT" --format jsonl
```

### Memeriksa error

Ketika API mengembalikan error, CLI mencetak metode, URL, dan status respons, lalu body respons. Semuanya dikirim ke stderr, dan perintah keluar dengan kode 1.

Flag `--transform-error` dan `--format-error` bekerja seperti `--transform` dan `--format`, tetapi pada respons error. Dalam contoh ini, `--transform-error` memangkas respons hingga tersisa field `error.message`-nya saja, dan `--raw-output` mencetak field tersebut tanpa tanda kutip:

```bash
# Tidak ada agen dengan ID ini, sehingga API mengembalikan error
ant beta:agents retrieve --agent-id agent_011CZZVDfwpymJkThABEftc3 \
  --transform-error error.message --raw-output
```

```text Output wrap
GET "https://api.anthropic.com/v1/agents/agent_011CZZVDfwpymJkThABEftc3": 404 Not Found
Agent not found.
```

Jika `--transform-error` tidak cocok dengan apa pun, CLI mencetak seluruh body respons.

## Menggunakan CLI dari Claude Code

[Claude Code](https://code.claude.com/docs/id/overview) dapat menjalankan CLI `ant` untuk Anda. Dengan CLI yang sudah [terinstal dan terautentikasi](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart), Anda dapat meminta Claude Code untuk mengoperasikan sumber daya API Anda secara langsung. Misalnya:

* “Tampilkan daftar sesi agen terbaru saya dan rangkum mana saja yang mengalami error.”
* “Unggah setiap PDF di `./reports` ke Files API dan cetak ID yang dihasilkan.”
* “Ambil event untuk sesi `session_01...` dan beri tahu saya di mana agen tersebut macet.”

Claude Code menjalankan perintah `ant`, mengurai output terstruktur, dan menggunakan hasilnya untuk menyelesaikan permintaan Anda (tanpa memerlukan kode integrasi khusus).

## Mengautentikasi permintaan curl dengan kredensial CLI

Untuk memanggil API dengan `curl` atau klien HTTP lain, gunakan kredensial [`ant auth login`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#authentication) Anda alih-alih [kunci API pengembang](https://platform.claude.com/docs/id/manage-claude/api-keys). Token akses OAuth ditempatkan di header `Authorization` sebagai bearer token, dan `x-api-key` hanya untuk kunci API. Di CI, gunakan [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation).

`ant auth print-credentials --access-token` mencetak token akses profil aktif, dengan memperbaruinya terlebih dahulu jika sudah kedaluwarsa atau hampir kedaluwarsa:

```bash cURL
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-5",
    "max_tokens": 256,
    "messages": [{"role": "user", "content": "hi"}]
  }'
```

Jalankan [`ant auth status`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#check-authentication-status) untuk memastikan organisasi dan workspace mana yang sedang Anda gunakan untuk login; perintah ini memberi peringatan ketika sebuah variabel lingkungan menimpa login Anda. Untuk urutan lengkap sumber kredensial, lihat [Prioritas kredensial](https://platform.claude.com/docs/id/manage-claude/wif-reference#credential-precedence).
