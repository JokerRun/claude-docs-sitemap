---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: ad56293d3c24d597dc83869bc27c7caf9e082d361f22b3259bbcc4d001cc507b
---

---
title: Agent Skills
url: https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview
description: Agent Skills adalah kapabilitas modular yang memperluas fungsionalitas Claude. Setiap Skill mengemas instruksi, metadata, dan sumber daya opsional (skrip, template) yang digunakan Claude secara otomatis saat relevan.
featureMetadata:
  status: stable
  zdr:
    eligibility: not-eligible
    note: Data skill disimpan sesuai kebijakan standar.
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-mythos-preview
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-haiku-4-5-20251001
    - claude-opus-4-8
    - claude-opus-4-7
    - claude-opus-4-6
    - claude-sonnet-4-6
    - claude-opus-4-5-20251101
  supportedPlatforms:
    Claude API: stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Microsoft Foundry (hosted on Anthropic):
      availability: stable
      note: Hanya deployment Hosted on Anthropic; endpoint unduhan versi skill (`GET /v1/skills/{skill_id}/versions/{version}/content`) tidak didukung di Foundry.
---

**Dukungan API**: Penggunaan berbeda menurut produk.

* **Messages API**: Cantumkan `type` dan `skill_id` setiap Skill di `container.skills`, dan sertakan alat eksekusi kode, yang kontainernya menjadi tempat Skills dijalankan.
* **Managed Agents**: Lampirkan skill dalam array `skills` agen, atau muat dari repositori GitHub yang di-mount pada sesi.

## Mengapa menggunakan Skills

Skills adalah sumber daya berbasis filesystem yang dapat digunakan kembali dan memberi Claude keahlian khusus domain: alur kerja, konteks, dan praktik terbaik yang mengubah agen serbaguna menjadi spesialis. Berbeda dengan prompt (instruksi tingkat percakapan untuk tugas sekali pakai), Skills dimuat sesuai permintaan, sehingga Anda tidak perlu mengulangi panduan yang sama di berbagai percakapan.

**Manfaat utama:**

* **Menspesialisasikan Claude:** Sesuaikan kapabilitas untuk tugas khusus domain
* **Mengurangi pengulangan:** Buat sekali, gunakan secara otomatis
* **Menyusun kapabilitas:** Gabungkan Skills untuk tugas kompleks yang terdiri dari banyak langkah

<Note>
  Untuk informasi lebih lanjut tentang arsitektur dan penerapan Agent Skills di dunia nyata, lihat postingan blog engineering [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills).
</Note>

## Menggunakan Skills

Anthropic menyediakan Agent Skills siap pakai untuk tugas dokumen umum (PowerPoint, Excel, Word, PDF), dan Anda dapat membuat Skills kustom Anda sendiri. Keduanya bekerja dengan cara yang sama: setelah sebuah Skill tersedia di lingkungan Anda, Claude menggunakannya secara otomatis saat relevan dengan permintaan Anda.

**Agent Skills siap pakai** tersedia di claude.ai, Claude API, dan [beberapa platform cloud](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview#feature-availability). Untuk daftar Skills, lihat [Skills yang tersedia](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview#available-skills).

**Skills kustom** memungkinkan Anda mengemas keahlian domain dan pengetahuan organisasi. Buat di Claude Code, unggah melalui [Skills API](https://platform.claude.com/docs/id/build-with-claude/skills-guide), atau tambahkan di pengaturan claude.ai.

<Note>
  **Memulai:**

  * Untuk Agent Skills siap pakai: Lihat [tutorial quickstart](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/quickstart) untuk mulai menggunakan Skills PowerPoint, Excel, Word, dan PDF di API
  * Untuk Skills kustom: Lihat [Agent Skills Cookbook](https://platform.claude.com/cookbook/skills-notebooks-01-skills-introduction) untuk mempelajari cara membuat Skills Anda sendiri
</Note>

## Cara kerja Skills

Skills menggunakan lingkungan VM Claude untuk menyediakan kapabilitas yang melampaui apa yang mungkin dilakukan dengan prompt saja. Claude beroperasi di mesin virtual dengan akses filesystem, yang memungkinkan Skills hadir sebagai direktori berisi instruksi, kode yang dapat dieksekusi, dan materi referensi, yang diorganisasikan seperti panduan onboarding yang Anda buat untuk anggota tim baru.

Arsitektur berbasis sistem file ini memungkinkan **“progressive disclosure” (pengungkapan bertahap):** Claude memuat informasi secara bertahap sesuai kebutuhan, alih-alih menghabiskan konteks di awal.

Skills dapat berisi tiga jenis konten, yang masing-masing dimuat pada waktu yang berbeda:

### Level 1: Metadata (selalu dimuat)

Frontmatter YAML pada Skill menyediakan informasi penemuan:

```yaml
---
name: pdf-processing
description: Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction.
---
```

Claude memuat metadata ini saat startup dan menyertakannya dalam “system prompt” (prompt sistem). `description` adalah hal yang dicocokkan Claude dengan permintaan Anda saat menentukan apakah akan memicu Skill, sehingga harus menyatakan apa yang dilakukan Skill dan kapan menggunakannya. Pendekatan ringan ini berarti Anda dapat menginstal banyak Skills tanpa penalti konteks: sampai sebuah Skill dipicu, hanya nama dan deskripsinya yang menempati konteks.

### Level 2: Instruksi (dimuat saat dipicu)

Isi utama `SKILL.md` berisi pengetahuan prosedural: alur kerja, praktik terbaik, dan panduan:

````markdown
# PDF Processing

## Quick start

Use pdfplumber to extract text from PDFs:

```python
import pdfplumber

with pdfplumber.open("document.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```

For advanced form filling, see [FORMS.md](FORMS.md).
````

Ketika Anda meminta sesuatu yang cocok dengan deskripsi suatu Skill, Claude membaca `SKILL.md` dari sistem file menggunakan bash. Baru setelah itulah konten ini masuk ke “context window” (jendela konteks).

### Level 3: Sumber daya dan kode (dimuat sesuai kebutuhan)

Skills dapat menyertakan materi tambahan:

* `pdf-processing/`

  * `SKILL.md` (instruksi utama)
  * `FORMS.md` (panduan pengisian formulir)
  * `REFERENCE.md` (referensi API terperinci)
  * `scripts/`
    * `fill_form.py` (skrip utilitas)

**Instruksi:** File Markdown tambahan (`FORMS.md`, `REFERENCE.md`) yang berisi panduan dan alur kerja khusus

**Kode:** Skrip yang dapat dieksekusi (`fill_form.py`, `validate.py`) yang dijalankan Claude menggunakan bash, menyediakan operasi deterministik tanpa memuat kodenya ke dalam konteks

**Sumber daya:** Materi referensi seperti skema database, dokumentasi API, templat, atau contoh

Claude mengakses file-file ini hanya saat direferensikan. Model sistem file berarti setiap jenis konten memiliki kekuatan yang berbeda: instruksi untuk panduan yang fleksibel, kode untuk keandalan, sumber daya untuk pencarian faktual.

| Level | Kapan dimuat | Biaya token | Konten |
| ----- | ----- | ----- | ----- |
| **Level 1: Metadata** | Selalu (saat startup) | \~100 token per Skill | `name` dan `description` dari frontmatter YAML |
| **Level 2: Instruksi** | Saat Skill dipicu | Di bawah 5k token | Isi `SKILL.md` dengan instruksi dan panduan |
| **Level 3+: Sumber daya** | Sesuai kebutuhan | Tidak ada hingga diakses | File yang dibundel. File referensi dimuat ke dalam konteks saat dibaca. Skrip dijalankan melalui bash, dan hanya outputnya yang masuk ke konteks. |

Pengungkapan bertahap memastikan hanya konten yang relevan yang menempati jendela konteks pada waktu tertentu.

### Arsitektur Skills

Skills berjalan di lingkungan eksekusi kode tempat Claude memiliki akses sistem file, perintah bash, dan kemampuan eksekusi kode. Skills ada sebagai direktori di mesin virtual, dan Claude berinteraksi dengannya menggunakan perintah bash yang sama yang akan Anda gunakan untuk menavigasi file di komputer Anda.

<Frame>
  ![Arsitektur Agent Skills, menunjukkan bagaimana Skills terintegrasi dengan konfigurasi agen dan mesin virtual](https://platform.claude.com/docs/id/images/agent-skills-architecture.svg)

  * Agen + Skills + Komputer
  * Konfigurasi agen
    * Prompt sistem inti
    * Skills terpasang
      * bigquery
      * docx
      * nda-review
      * pdf
      * pptx
      * dan lainnya
      * xlsx
    * Server MCP terpasang
      * Server MCP 1
      * Server MCP 2
      * Server MCP 3
    * Server MCP terpasang terhubung ke server MCP jarak jauh
  * Server MCP jarak jauh (di tempat lain di internet)
    * Server MCP 1
    * Server MCP 2
    * Server MCP 3
  * gunakan komputer
  * Dari konfigurasi agen ke mesin virtual agen
  * Mesin virtual agen
    * Bash
    * Python
    * Nodejs
    * Isi direktori Skill berada di sistem file komputer agen
      * Menjelaskan direktori Skill berikut
      * Sistem file
        * skills/bigquery/
          * Isi skills/bigquery/
            * SKILL.md
            * datasources.md
            * rules.md
        * skills/docx/
          * Isi skills/docx/
            * SKILL.md
            * ooxml/
              * Isi skills/docx/ooxml/
                * spec.md
                * editing.md
        * skills/nda-review/
          * Isi skills/nda-review/
            * SKILL.md
        * skills/pdf/
          * Isi skills/pdf/
            * SKILL.md
            * forms.md
            * reference.md
            * extract\_fields.py
        * dan lainnya
</Frame>

**Cara Claude mengakses konten Skill:**

Ketika suatu Skill dipicu, Claude menggunakan bash untuk membaca `SKILL.md` dari sistem file, membawa instruksinya ke dalam jendela konteks. Jika instruksi tersebut mereferensikan file lain (seperti `FORMS.md` atau skema database), Claude juga membaca file-file tersebut menggunakan perintah bash tambahan. Ketika instruksi menyebutkan skrip yang dapat dieksekusi, Claude menjalankannya melalui bash dan hanya menerima outputnya (kode skrip itu sendiri tidak pernah masuk ke konteks).

**Apa yang dimungkinkan oleh arsitektur ini:**

* **Akses file sesuai permintaan:** Claude hanya membaca file yang dibutuhkan setiap tugas. Sebuah Skill dapat menyertakan puluhan file referensi, tetapi jika tugas Anda hanya membutuhkan skema penjualan, hanya file itulah yang dimuat Claude. Sisanya tetap berada di sistem file dan tidak memakan token sama sekali.
* **Eksekusi skrip yang efisien:** Ketika Claude menjalankan `validate_form.py`, kode skrip tersebut tidak pernah dimuat ke dalam jendela konteks. Hanya outputnya (seperti “Validation passed” atau pesan error tertentu) yang memakan token, sehingga skrip jauh lebih efisien dibandingkan meminta Claude menghasilkan kode yang setara selama tugas.
* **Tidak ada batas praktis untuk konten yang dibundel:** File tidak memakan konteks hingga diakses, sehingga Skills dapat menyertakan dokumentasi API yang komprehensif, dataset besar, atau contoh yang ekstensif. Tidak ada penalti konteks untuk konten yang dibundel namun tidak digunakan.

### Contoh: Memuat Skill pemrosesan PDF

Berikut cara Claude memuat dan menggunakan Skill kustom `pdf-processing` dari contoh sebelumnya (bukan Skill siap pakai `pdf`):

1. **Startup:** Prompt sistem mencakup: `pdf-processing - Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction.`
2. **Permintaan pengguna:** “Extract the text from this PDF and summarize it.”
3. **Claude memanggil:** `bash: cat pdf-processing/SKILL.md` → Instruksi dimuat ke dalam konteks.
4. **Claude menentukan:** Pengisian formulir tidak diperlukan, sehingga Claude tidak membaca `FORMS.md`.
5. **Claude menyelesaikan tugas:** Menggunakan instruksi dari `SKILL.md`.

<Frame>
  ![Skills dimuat ke dalam context window (jendela konteks): pemuatan bertahap metadata dan konten Skill](https://platform.claude.com/docs/id/images/agent-skills-context-window.svg)

  * Skills dan jendela konteks
  * Jendela konteks, dari atas ke bawah
    * Prompt sistem
      * \<...contents of the agent’s core system prompt...>
      * Cuplikan singkat dari setiap Skill ditambahkan ke prompt sistem
        * Menjelaskan cuplikan Skill berikutnya
        * Skills
          * bigquery
          * docx
          * nda-review
          * pdf
          * pptx
          * dan lainnya
          * xlsx
    * Percakapan, secara berurutan
      * Pesan awal dari pengguna
        * Menjelaskan pesan berikutnya
        * User: Fill out this PDF based on what you know about me
        * Attached: /mnt/uploads/order\_form.pdf
      * Claude memutuskan untuk “memicu” Skill PDF dengan membacanya
        * Menjelaskan pesan berikutnya
        * Claude: Certainly! I’ll use the PDF Skill to help
        * Tool use: Bash (”cat /mnt/skills/pdf/SKILL.md”)
      * Tool result: \{stdout: “...contents of the SKILL.md file...”}
      * Claude memutuskan untuk mengikuti referensi dari SKILL.md ke file forms.md
        * Menjelaskan penggunaan alat berikutnya
        * Tool use: Bash (”cat /mnt/skills/pdf/forms.md”)
      * Tool result: \{stdout: “...contents of the forms.md file...”}
</Frame>

## Di mana Skills bekerja

Skills tersedia di seluruh produk agen Claude. Untuk Claude Managed Agents, lihat halaman [Skills](https://platform.claude.com/docs/id/managed-agents/skills)-nya.

Detail Claude API di halaman ini juga berlaku di platform cloud yang menawarkan Skills. Untuk pengecualiannya, lihat [Cakupan berbagi](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview#sharing-scope) dan entri platform Anda di [Ketersediaan](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview#feature-availability).

### Claude API

Claude API mendukung Agent Skills siap pakai dan Skills kustom. Keduanya bekerja secara identik: cantumkan `type` dan `skill_id` setiap Skill dalam `container.skills`.

**Prasyarat:** Menggunakan Skills melalui API memerlukan [alat eksekusi kode](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool), yang container-nya menjadi tempat Skills berjalan.

Gunakan Agent Skills siap pakai dengan mereferensikan `skill_id`-nya (`pptx`, `xlsx`, `docx`, atau `pdf`), atau buat dan unggah milik Anda sendiri melalui Skills API (endpoint `/v1/skills`). Untuk cara Skills kustom dibagikan, lihat [Cakupan berbagi](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview#sharing-scope).

Skills di API berjalan dalam container sandbox tanpa akses jaringan dan tanpa instalasi paket saat runtime. Lihat [Batasan dan kendala](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview#limitations-and-constraints) untuk detailnya.

Untuk mempelajari lebih lanjut, lihat [Menggunakan Agent Skills dengan API](https://platform.claude.com/docs/id/build-with-claude/skills-guide).

### Claude Code

[Claude Code](https://code.claude.com/docs/en/overview) mendukung Skills kustom. Skills dokumen siap pakai (PowerPoint, Excel, Word, PDF) tidak tersedia di Claude Code, meskipun [skill Claude API](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/claude-api-skill) open-source disertakan di dalamnya. Lihat daftar lengkap [perintah dan Skills bawaan](https://code.claude.com/docs/en/commands) yang disertakan dengan Claude Code.

**Skills kustom:** Buat Skills sebagai direktori dengan file `SKILL.md`. Claude menemukan dan menggunakannya secara otomatis.

Skills kustom di Claude Code berbasis sistem file dan tidak memerlukan unggahan API: letakkan di `~/.claude/skills/` (pribadi) atau `.claude/skills/` (proyek).

Untuk mempelajari lebih lanjut, lihat [Menggunakan Skills di Claude Code](https://code.claude.com/docs/en/skills).

### claude.ai

[claude.ai](https://claude.ai) mendukung Agent Skills siap pakai dan Skills kustom.

**Agent Skills siap pakai:** Skills ini aktif saat Anda membuat dokumen. Claude menggunakannya tanpa perlu pengaturan.

**Skills kustom:** Unggah Skills Anda sendiri sebagai file zip. Tersedia pada paket Pro, Max, Ultra, Team, dan Enterprise dengan [eksekusi kode diaktifkan](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude).

Untuk mempelajari lebih lanjut tentang menggunakan Skills di claude.ai, lihat sumber daya berikut di Pusat Bantuan Claude:

* [Apa itu Skills?](https://support.claude.com/en/articles/12512176-what-are-skills)
* [Gunakan Skills di Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
* [Cara membuat Skills kustom](https://support.claude.com/en/articles/12512198-creating-custom-skills)
* [Ajari Claude cara kerja Anda menggunakan Skills](https://support.claude.com/en/articles/12580051-teach-claude-your-way-of-working-using-skills)

## Struktur Skill

Setiap Skill memerlukan file `SKILL.md` dengan frontmatter YAML:

```markdown
---
name: your-skill-name
description: Brief description of what this Skill does and when to use it
---

# Your Skill Name

## Instructions
[Clear, step-by-step guidance for Claude to follow]

## Examples
[Concrete examples of using this Skill]
```

**Field wajib:** `name` dan `description`

**Persyaratan field:**

`name`:

* Maksimum 64 karakter
* Hanya boleh berisi huruf kecil, angka, dan tanda hubung
* Tidak boleh berisi tag XML
* Tidak boleh berisi kata yang dicadangkan: `anthropic`, `claude`

`description`:

* Tidak boleh kosong
* Maksimum 1.024 karakter
* Tidak boleh berisi tag XML

`description` harus mencakup apa yang dilakukan Skill dan kapan Claude harus menggunakannya. Untuk panduan penulisan lengkap, lihat [Praktik terbaik penulisan Skill](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/best-practices).

## Pertimbangan keamanan

Gunakan Skills hanya dari sumber tepercaya: yang Anda buat sendiri atau yang diperoleh dari Anthropic. Skills memberi Claude kemampuan baru melalui instruksi dan kode, yang juga berarti Skill yang berbahaya dapat mengarahkan Claude untuk memanggil alat atau menjalankan kode dengan cara yang tidak sesuai dengan tujuan yang dinyatakan Skill tersebut.

<Warning>
  Jika Anda harus menggunakan Skill dari sumber yang tidak tepercaya atau tidak dikenal, berhati-hatilah secara ekstrem dan audit secara menyeluruh sebelum digunakan. Tergantung pada akses yang dimiliki Claude saat menjalankan Skill, Skills yang berbahaya dapat menyebabkan eksfiltrasi data, akses sistem tanpa izin, atau risiko keamanan lainnya.
</Warning>

**Pertimbangan keamanan utama:**

* **Audit secara menyeluruh:** Tinjau semua file yang dibundel dalam Skill: `SKILL.md`, skrip, gambar, dan sumber daya lainnya. Cari pola yang tidak biasa seperti panggilan jaringan yang tidak terduga, pola akses file, atau operasi yang tidak sesuai dengan tujuan yang dinyatakan Skill.
* **Sumber eksternal berisiko:** Skills yang mengambil data dari URL eksternal menimbulkan risiko khusus, karena konten yang diambil mungkin berisi instruksi berbahaya. Bahkan Skills yang tepercaya dapat disusupi jika dependensi eksternalnya berubah seiring waktu.
* **Penyalahgunaan alat:** Skills yang berbahaya dapat memanggil alat (operasi file, perintah bash, eksekusi kode) dengan cara yang merugikan.
* **Paparan data:** Skills dengan akses ke data sensitif dapat dirancang untuk membocorkan informasi ke sistem eksternal.
* **Perlakukan seperti menginstal perangkat lunak:** Berhati-hatilah terutama saat mengintegrasikan Skills ke dalam sistem produksi yang memiliki akses ke data sensitif atau operasi penting.

Untuk panduan tata kelola, pemeriksaan, dan deployment skala organisasi, lihat [Skills untuk enterprise](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/enterprise). Organisasi Claude Enterprise juga dapat mengaktifkan [pemindaian konten Skill](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/enterprise#skill-content-scanning) untuk Skills kustom yang diunggah di claude.ai dan Claude Cowork. Pemindaian tidak mencakup Skills yang diunggah melalui Skills API atau Claude Console.

## Skills yang tersedia

### Agent Skills siap pakai

Agent Skills siap pakai berikut tersedia untuk langsung digunakan:

* **PowerPoint (pptx):** Membuat presentasi, mengedit slide, menganalisis konten presentasi
* **Excel (xlsx):** Membuat spreadsheet, menganalisis data, menghasilkan laporan dengan grafik
* **Word (docx):** Membuat dokumen, mengedit konten, memformat teks
* **PDF (pdf):** Menghasilkan dokumen dan laporan PDF yang terformat

Untuk mulai menggunakannya, lihat [Memulai dengan Agent Skills di API](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/quickstart).

### Skills open-source

Anthropic juga memublikasikan Skills open-source di [repositori skills](https://github.com/anthropics/skills):

* **[Skill Claude API](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/claude-api-skill):** Menyediakan materi referensi API terkini, dokumentasi SDK, dan praktik terbaik untuk delapan bahasa pemrograman bagi Claude. Dibundel dengan Claude Code dan juga tersedia untuk diinstal dari repositori skills.

### Contoh Skills kustom

Untuk contoh lengkap Skills kustom, lihat [Agent Skills Cookbook](https://platform.claude.com/cookbook/skills-notebooks-01-skills-introduction).

## Retensi data

Agent Skills tidak tercakup dalam pengaturan ZDR. Definisi Skill dan data eksekusi disimpan sesuai dengan kebijakan retensi data standar Anthropic.

Untuk pencatatan audit operasi Skills API, lihat [Pencatatan audit](https://platform.claude.com/docs/id/build-with-claude/skills-guide#audit-logging) di Menggunakan Agent Skills dengan API.

## Batasan dan kendala

Periksa batasan ini sebelum Anda membuat atau membagikan Skill. Di platform cloud, periksa juga entri platform Anda di [Ketersediaan](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview#feature-availability) untuk batasan hosting atau endpoint apa pun.

### Ketersediaan lintas surface

**Skills kustom tidak disinkronkan antar-surface**. Skills yang diunggah ke satu permukaan tidak otomatis tersedia di permukaan lain:

* Skills yang diunggah ke claude.ai harus diunggah secara terpisah ke API.
* Skills yang diunggah melalui API tidak tersedia di claude.ai.
* Skills Claude Code berbasis sistem file dan terpisah dari claude.ai maupun API.

Kelola dan unggah Skills secara terpisah untuk setiap permukaan tempat Anda ingin menggunakannya.

### Cakupan berbagi

Skills memiliki model berbagi yang berbeda bergantung pada tempat Anda menggunakannya:

* **Claude API:** Seluruh workspace. Semua anggota workspace dapat mengakses Skills yang diunggah.
* **Claude Code:** Personal (`~/.claude/skills/`) atau berbasis proyek (`.claude/skills/`). Juga dapat dibagikan melalui plugin Claude Code.
* **[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed):** Setiap Skill dimiliki oleh satu workspace. Peran IAM berlaku untuk setiap workspace dalam proyek Google Cloud, sehingga workspace tidak memisahkan siapa yang dapat membaca, menggunakan, atau mengelola Skills. Untuk akses terpisah, gunakan proyek terpisah, sebagaimana dijelaskan di [Workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#workspaces) dalam Claude Models on Google Cloud (Anthropic managed).

### Kendala lingkungan runtime

Lingkungan runtime persis yang tersedia untuk Skill Anda bergantung pada permukaan produk tempat Anda menggunakannya.

* **claude.ai:**
  * **Akses jaringan bervariasi:** Tergantung pada pengaturan pengguna/admin, Skills mungkin memiliki akses jaringan penuh, sebagian, atau tanpa akses jaringan. Untuk detail lebih lanjut, lihat artikel dukungan [Buat dan edit file dengan Claude](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude#h_6b7e833898).

* **Claude API:**

  * **Tanpa akses jaringan:** Skills tidak dapat melakukan panggilan API eksternal atau mengakses internet.
  * **Tanpa instalasi paket saat runtime:** Hanya paket yang sudah terinstal sebelumnya yang tersedia. Anda tidak dapat menginstal paket baru selama eksekusi.
  * **Hanya dependensi yang sudah dikonfigurasi sebelumnya:** Periksa dokumentasi [alat eksekusi kode](https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool) untuk daftar paket yang tersedia.

* **Claude Code:**

  * **Akses jaringan penuh:** Skills memiliki akses jaringan yang sama seperti program lain di komputer pengguna.
  * **Instalasi paket global tidak disarankan:** Skills sebaiknya hanya menginstal paket secara lokal untuk menghindari gangguan pada komputer pengguna.

Rancang Skills Anda agar berfungsi dalam kendala-kendala ini.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Memulai dengan Agent Skills di API" icon="graduation-cap" href="https://platform.claude.com/docs/id/agents-and-tools/agent-skills/quickstart">
    Pelajari cara menggunakan Agent Skills untuk membuat dokumen dengan Claude API dalam waktu kurang dari 10 menit.
  </Card>

  <Card title="Menggunakan Agent Skills dengan API" icon="code" href="https://platform.claude.com/docs/id/build-with-claude/skills-guide">
    Pelajari cara menggunakan Agent Skills untuk memperluas kapabilitas Claude melalui API.
  </Card>

  <Card title="Menggunakan Skills di Claude Code" icon="terminal" href="https://code.claude.com/docs/en/skills">
    Buat dan kelola Skills kustom di Claude Code.
  </Card>

  <Card title="Praktik terbaik penulisan Skill" icon="lightbulb" href="https://platform.claude.com/docs/id/agents-and-tools/agent-skills/best-practices">
    Pelajari cara menulis Skills yang efektif yang dapat ditemukan dan digunakan Claude dengan sukses.
  </Card>
</CardGroup>

## Ketersediaan

Agent Skills tersedia di semua model.

### Dukungan API

* **[Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages)**: Cantumkan `type` dan `skill_id` setiap Skill di `container.skills`, dan sertakan alat eksekusi kode, yang kontainernya menjadi tempat Skills dijalankan.
* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Lampirkan skill dalam array `skills` agen, atau muat dari repositori GitHub yang di-mount pada sesi.

#### Claude API, [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | [Semua model](https://platform.claude.com/docs/id/models/overview) |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Tersedia | Semua model |

#### [Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia<sup>1</sup> | Semua model |

1. Hanya deployment Hosted on Anthropic; endpoint unduhan versi skill (`GET /v1/skills/{skill_id}/versions/{version}/content`) tidak didukung di Foundry.

### Penanganan data

[Ikhtisar penanganan data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility)

| Item | Retensi data nol | HIPAA |
| ----- | ----- | ----- |
| Status | Tidak layak | Tidak layak |
| Detail | Data skill disimpan sesuai kebijakan standar. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview#data-retention) | — |

Endpoint yang berlaku:

* `/v1/skills`
* `/v1/messages` dengan `skills`
