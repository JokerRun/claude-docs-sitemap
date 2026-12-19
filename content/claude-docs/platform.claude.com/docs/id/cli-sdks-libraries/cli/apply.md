---
source: platform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/cli/apply
fetched_at: 2026-12-19T02:10:55.234426Z
sha256: a1cdedb9144043906d9200bb1ea268f049fe42bb4e987906630601e5115e9aba
---

---
title: Kelola sumber daya sebagai kode dengan ant apply
url: https://platform.claude.com/docs/id/cli-sdks-libraries/cli/apply
description: Deklarasikan agen, lingkungan, skill, penyimpanan memori, deployment, dan vault sebagai berkas di repositori Anda dan jaga agar sumber daya API tetap sinkron dengannya menggunakan ant apply.
---

`ant apply` membuat dan memperbarui sumber daya Claude API dari berkas: agen, lingkungan, skill, penyimpanan memori, deployment, dan vault. Semuanya berada di repositori Anda dan berubah melalui proses tinjauan yang sama dengan kode Anda. Anda mendeskripsikan setiap sumber daya dalam sebuah berkas, menjalankan `ant apply`, dan menyetujui rencana yang ditampilkannya. Kemudian Anda melakukan commit pada `claude-lock.json` yang ditulisnya, sehingga eksekusi berikutnya memperbarui sumber daya yang sama alih-alih membuat yang baru.

Untuk menginstal dan mengautentikasi CLI, lihat [panduan memulai cepat CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart). `ant apply` memerlukan CLI versi 1.30.0 atau yang lebih baru.

## Terapkan agen pertama Anda

Tulis agen sebagai berkas Markdown di bawah `agents/`, lalu terapkan:

<CodeGroup>
  <CodeGroupItem>
    ```bash CLI
    ant apply agents/summarizer.md
    ```

    <File filename="agents/summarizer.md">
      ```markdown
      ---
      name: Summarizer
      model: claude-opus-5-5
      ---

      You are a helpful assistant that writes concise summaries.
      ```
    </File>
  </CodeGroupItem>
</CodeGroup>

Frontmatter berisi konfigurasi agen (bidang-bidang dari [Definisikan agen Anda](https://platform.claude.com/docs/id/managed-agents/agent-setup)), sedangkan isi berkas menjadi “system prompt” (prompt sistem) agen tersebut. `ant apply` [menyimpulkan](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/apply#kind-inference) bahwa berkas tersebut adalah agen berdasarkan path-nya, dalam hal ini direktori `agents/`.

Di terminal interaktif, `ant apply` mencetak rencana dan menunggu persetujuan Anda:

```text Output wrap
First apply  ./claude-lock.json does not exist yet and will be created

Resources will be created with
  credentials   API key (ANTHROPIC_API_KEY)
  host          api.anthropic.com
  organization  1b0c2a4d-6c1f-4f0e-9a57-2e8d1c3b4a5f
  workspace     wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ

Preview  ./claude-lock.json (new)

± Name                    Plan
+ ./agents/summarizer.md  create

Resources  + 1 to create

Apply these changes? (y)es / (n)o / (d)etails y

Apply  ./claude-lock.json

± Name                    Status
+ ./agents/summarizer.md  created    agent_011CYm1BLqPXpQRk5khsSXrs

Resources  + 1 created

State written to ./claude-lock.json
```

Jawab `d` untuk melihat detailnya terlebih dahulu: bidang-bidang setiap sumber daya baru, atau diff per bidang untuk setiap pembaruan. `--dry-run` mencetak rencana terperinci tersebut dan keluar tanpa mengubah apa pun.

Untuk mengubah agen, edit berkas tersebut dan jalankan `ant apply` lagi. Rencana kemudian menampilkan pembaruan alih-alih pembuatan.

## Lakukan commit claude-lock.json

Eksekusi `ant apply` pertama menulis `claude-lock.json`, yaitu “lockfile” (berkas kunci), di direktori tempat Anda menjalankannya. Karena itu, jalankan perintah ini dari root repositori. Lockfile mencatat ID sumber daya yang dibuat oleh setiap berkas, serta organisasi dan workspace tempat sumber daya tersebut berada:

```json claude-lock.json
{
  "version": 1,
  "origin": {
    "base_url": "https://api.anthropic.com",
    "organization_id": "1b0c2a4d-6c1f-4f0e-9a57-2e8d1c3b4a5f",
    "workspace_id": "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"
  },
  "resources": {
    "./agents/summarizer.md": {
      "kind": "agent",
      "id": "agent_011CYm1BLqPXpQRk5khsSXrs",
      "version": "1",
      "hash": "d23251c8d99b3613a64f3f8d87f5fad4",
      "stamp": "1"
    }
  }
}
```

Commit berkas ini bersama berkas-berkas Anda. Inilah cara eksekusi berikutnya, di mesin Anda atau di CI, menemukan sumber daya ini alih-alih membuatnya lagi, dan di sinilah Anda membaca ID agen untuk [memulai sesi](https://platform.claude.com/docs/id/managed-agents/sessions).

Bidang `hash` menjadi sidik jari dari apa yang terakhir dikirim oleh `ant apply`, sehingga eksekusi selanjutnya dapat mendeteksi berkas yang diedit. Untuk mendeteksi edit yang dilakukan di luar berkas-berkas ini, perintah tersebut membandingkan versi agen atau skill yang tercatat dengan versi saat ini. Untuk sumber daya lainnya, perintah tersebut membandingkan stempel waktu `updated_at` yang tercatat di `stamp`.

## Kembangkan menjadi sebuah proyek

Anda juga dapat mendefinisikan sumber daya lain secara deklaratif sebagai berkas. Sebuah berkas berisi body permintaan yang akan Anda kirim ke endpoint pembuatan untuk jenis tersebut:

* Sebuah [lingkungan](https://platform.claude.com/docs/id/managed-agents/environments) adalah berkas YAML di `environments/`.
* Sebuah [penyimpanan memori](https://platform.claude.com/docs/id/managed-agents/memory) adalah berkas YAML di `memory_stores/`.
* Sebuah [deployment](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments) adalah berkas Markdown di `deployments/`: frontmatter adalah body permintaan, dan teks prosa menjadi pesan yang memulai setiap sesi.
* Sebuah [skill](https://platform.claude.com/docs/id/managed-agents/skills) adalah direktori dengan `SKILL.md` di root-nya, secara konvensional di bawah `skills/`, yang diunggah sebagai satu bundel.
* Sebuah [vault](https://platform.claude.com/docs/id/managed-agents/vaults) adalah berkas YAML di `vaults/` yang bidangnya hanya `display_name` dan, secara opsional, `metadata`. Berkas vault memerlukan CLI versi 1.34.0 atau yang lebih baru.

Sumber daya apa pun kecuali skill dapat ditulis sebagai YAML, JSON, atau Markdown. Dalam Markdown, frontmatter adalah body dan teks prosa mengisi bidang teks dari jenis tersebut: `system` milik agen, `description` milik lingkungan atau penyimpanan memori, pesan pertama milik deployment. Vault tidak memiliki bidang teks, sehingga `ant apply` menolak berkas Markdown vault yang memiliki prosa.

Sumber daya saling merujuk melalui path. Di mana pun API mengharapkan ID sumber daya lain, tuliskan path relatif ke berkas sumber daya tersebut sebagai gantinya. Dalam proyek ini, agen reviewer mencantumkan `../skills/pr-summary` di bawah `skills`, agen di `agents/lead.md` mencantumkan `./reviewer.md` di bawah `multiagent.subagents.predefined_agents`, dan deployment menyebutkan agen, lingkungan, dan penyimpanan memorinya melalui path. `ant apply` membuat semuanya sesuai urutan dependensi dan mengisi ID yang sebenarnya. Path di bawah `multiagent.subagents.predefined_agents` atau `multiagent.workflows.predefined_agents` memerlukan CLI versi 1.40.0 atau yang lebih baru. Proyek ini memiliki enam berkas:

<FileExplorer>
  <File filename="agents/reviewer.md">
    ```markdown
    ---
    name: Code reviewer
    model: claude-opus-5-5
    tools:
      - type: agent_toolset_20260401
        configs:
          - name: web_search
            enabled: false
          - name: web_fetch
            enabled: false
    skills:
      - ../skills/pr-summary
    ---

    You review pull requests for correctness, security, and readability.
    ```
  </File>

  <File filename="agents/lead.md">
    ```markdown
    ---
    name: Engineering lead
    model: claude-opus-5-5
    multiagent:
      type: multiagent_20261001
      subagents:
        type: enabled
        predefined_agents:
          - ./reviewer.md
    ---

    You coordinate engineering work. Delegate code review to the reviewer.
    ```
  </File>

  <File filename="skills/pr-summary/SKILL.md">
    ```markdown
    ---
    name: pr-summary
    description: Summarize a pull request's changes and risks in the team's review format.
    ---

    # PR summary

    List what changed, why, and anything a reviewer should look at closely, in three short sections.
    ```
  </File>

  <File filename="environments/cloud.yaml">
    ```yaml
    # yaml-language-server: $schema=https://platform.claude.com/schemas/ant/beta/environment.json
    name: review-env
    description: Cloud container with limited networking for review sessions.
    config:
      type: cloud
      networking:
        type: limited
        allow_package_managers: true
    ```
  </File>

  <File filename="memory_stores/review-notes.yaml">
    ```yaml
    # yaml-language-server: $schema=https://platform.claude.com/schemas/ant/beta/memory_store.json
    name: Review notes
    description: Recurring issues and house-style decisions the reviewer has recorded between runs.
    ```
  </File>

  <File filename="deployments/nightly.md">
    ```markdown
    ---
    name: Nightly review
    agent: ../agents/reviewer.md # the API's agent field: sent as {type: agent, id, version}
    environment_id: ../environments/cloud.yaml # sent as the environment's ID
    resources:
      - path: ../memory_stores/review-notes.yaml
        access: read_write
    schedule:
      type: cron
      expression: "0 3 * * *"
      timezone: America/Los_Angeles
    ---

    Review any open pull requests. Start with the oldest.
    ```
  </File>
</FileExplorer>

Terapkan seluruh direktori:

```bash CLI
ant apply .
```

`claude-lock.json` kemudian memiliki entri untuk setiap berkas dalam proyek.

Path relatif adalah cara berkas-berkas ini saling menunjuk. `ant apply` mengunci referensi agen dan skill ke versi yang baru saja diterapkannya, sehingga mengedit `reviewer.md` atau skill tersebut akan memperbarui semua yang mereferensikannya dalam eksekusi yang sama. Path juga berfungsi di dalam objek, seperti pada entri `resources` milik deployment, di mana kunci lain seperti `access` tetap dipertahankan.

Untuk menunjuk ke sumber daya yang tidak dikelola oleh berkas-berkas ini, tuliskan ID-nya (`agent_...`, `skill_...`) sebagai gantinya. Hal lain, seperti `{type: anthropic, skill_id: xlsx}`, dikirim ke API sebagaimana tertulis. Referensi skill juga dapat berupa URL GitHub dengan format `https://github.com/<owner>/<repo>/tree/<branch>/<dir>`, misalnya direktori dari [repositori skills](https://github.com/anthropics/skills) open-source milik Anthropic: `ant apply` mengunduh dan mengunggah direktori tersebut, dikunci ke commit yang telah di-resolve hingga Anda menjalankannya dengan `--upgrade` (atur `GITHUB_TOKEN` untuk repositori privat).

Sebuah path juga dapat berupa glob. Di bawah `skills`, sebuah glob mereferensikan setiap skill yang cocok dengannya dan melewati apa pun lainnya yang cocok, seperti README. Di bawah `tools` milik sebuah agen, path atau glob menunjuk ke berkas YAML atau JSON alih-alih sumber daya: `ant apply` menyisipkan isi setiap berkas, berupa satu alat atau daftar alat, ke dalam daftar pada posisi tersebut. Letakkan berkas-berkas tersebut di subdirektori seperti `agents/tools/`, karena `ant apply` menolak menyisipkan berkas yang juga akan dibacanya sebagai agen. Path atau glob yang tidak cocok dengan apa pun merupakan error.

```markdown agents/reviewer.md
---
name: Code reviewer
model: claude-opus-5-5
tools:
  - type: agent_toolset_20260401
    configs:
      - name: web_search
        enabled: false
      - name: web_fetch
        enabled: false
  - ./tools/*.json # the tools in these files are inserted here
skills:
  - ../skills/* # every skill under skills/
---

You review pull requests for correctness, security, and readability.
```

```json agents/tools/get_ci_status.json
{
  "type": "custom",
  "name": "get_ci_status",
  "description": "Get the CI status of a pull request",
  "input_schema": {
    "type": "object",
    "properties": {
      "pull_request": {
        "type": "integer",
        "description": "Pull request number"
      }
    },
    "required": ["pull_request"]
  }
}
```

### Cara ant apply menyimpulkan jenis berkas

Saat menelusuri sebuah direktori, `ant apply` menentukan jenis setiap berkas berdasarkan kriteria pertama yang cocok dari daftar berikut:

1. Bidang `type` di tingkat teratas dalam berkas.
2. Direktori tempat berkas berada secara langsung: `agents/`, `environments/`, `memory_stores/`, `deployments/`, atau `vaults/`.
3. Nama berkas yang diawali dengan jenisnya, seperti `environment_staging.md`.
   * Vault adalah pengecualian: `ant apply` tidak mengambil jenis dari nama seperti `vault_staging.yaml`, karena alat lain menamai berkas rahasia mereka `vault.yml`. Simpan berkas vault di `vaults/` atau berikan `type: vault`.

Berkas yang tidak cocok dengan kriteria mana pun, seperti README dan konfigurasi CI, akan dilewati kecuali Anda menyebutkannya di baris perintah. Berkas Markdown yang disebutkan secara eksplisit tetapi tidak cocok dengan kriteria mana pun diperlakukan sebagai agen. Sebaliknya, berkas YAML atau JSON yang disebutkan secara eksplisit tetapi tidak cocok akan menghasilkan error.

## Edit dan terapkan ulang

Menjalankan `ant apply` tanpa argumen akan merekonsiliasi setiap berkas yang dilacak oleh lockfile. Di terminal, perintah ini juga mencantumkan berkas sumber daya yang belum dilacak di bawah direktori lockfile dan menawarkan untuk menambahkannya. Menghapus sebuah bidang dari berkas akan mengosongkan bidang tersebut pada sumber daya, asalkan API mengizinkan bidang itu dikosongkan. Bidang yang tidak pernah Anda atur, atau yang tidak dapat dikosongkan oleh API, tetap mempertahankan nilainya saat ini.

Jika sebuah sumber daya diedit, diarsipkan, atau dihapus di luar berkas-berkas ini (misalnya di Claude Console), rencana akan diakhiri dengan `This plan cannot be applied:` beserta alasannya. Perintah kemudian keluar dengan `refusing to apply`. Gunakan `--force` untuk menimpa perubahan tersebut atau membuat sumber daya pengganti.

[Menjeda atau melanjutkan kembali deployment](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments#managing-deployment-lifecycle) dihitung sebagai edit di luar berkas-berkas ini. Hal ini termasuk [jeda otomatis setelah eksekusi yang gagal](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments#failure-behavior). Sebelum Anda memberikan `--force` untuk mengatasi penolakan tersebut, periksa bahwa tidak ada orang yang membuat perubahan lain, karena flag tersebut juga akan menimpa perubahan-perubahan itu. Flag ini tidak melanjutkan kembali deployment yang dijeda.

`ant apply` juga dapat menolak deployment yang tidak diedit oleh siapa pun, karena beberapa versi lama membaca field `async_tools` dalam respons deployment sebagai sebuah edit. Untuk menghindari hal ini, perbarui ke CLI versi 2.18.0 atau yang lebih baru. Mulai versi tersebut, perintah ini menolak deployment yang dijeda atau dilanjutkan kembali sejak apply terakhirnya, bahkan jika server menjedanya setelah eksekusi yang gagal. Setiap kali hal ini terjadi, periksa bahwa tidak ada orang yang membuat perubahan lain pada sumber daya Anda, lalu berikan `--force` hanya untuk apply tersebut.

Menghapus sebuah berkas tidak menghapus sumber dayanya, tetapi memunculkan peringatan, dan `--prune` akan menghapus sumber daya tersebut (sumber daya akan diarsipkan, atau dihapus jika berupa skill). Karena itu, mengganti nama berkas sama dengan mendeklarasikan sumber daya baru, sementara sumber daya lama tetap ada hingga Anda melakukan prune.

`ant apply` tidak dapat mengambil alih sumber daya yang Anda buat di Console atau dengan `ant beta:agents create`. Hanya sumber daya yang tercatat di lockfile yang dikelola, dan menerapkan berkas yang mendeskripsikan agen yang sudah ada akan membuat agen kedua. Jika Anda mengunduh agen dari Console dengan **Export as code**, unduhan tersebut sudah menyertakan `claude-lock.json` sendiri, sehingga menerapkannya akan memperbarui sumber daya yang Anda buat di sana.

## Jalankan ant apply di CI

Tanpa terminal, `ant apply` mencetak rencana lalu berhenti dengan pesan `cannot ask for confirmation without a terminal; re-run with --yes to apply, or --dry-run to see the plan only`. Siapkan CI sebagai berikut:

* Jalankan `ant apply --yes .` di branch default Anda setelah merge, dengan menyebutkan direktori proyek. Perintah `ant apply --yes` tanpa argumen hanya merekonsiliasi berkas yang sudah dilacak oleh lockfile dan melewati berkas yang baru ditambahkan.
* Pada pull request, jalankan `ant apply --dry-run .` untuk mencetak rencana bagi peninjau. Perintah ini hanya bersifat informatif dan tetap keluar dengan kode 0 meskipun rencananya terblokir.
* Commit `claude-lock.json` yang telah diperbarui ke branch default Anda di akhir job, bahkan jika langkah apply gagal di tengah jalan, karena apply yang hanya berjalan sebagian tetap mencatat sumber daya yang telah dibuatnya.
* Jalankan hanya satu apply dalam satu waktu. `ant apply` menghentikan eksekusi kedua hanya jika pengguna yang sama menjalankan keduanya di mesin yang sama dengan lockfile yang sama.
* Lakukan autentikasi dengan [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation), bukan dengan kunci API yang disimpan, menggunakan identitas yang memiliki akses ke organisasi dan workspace yang tercatat di `claude-lock.json`. `ant apply` menolak kredensial yang mengarah ke organisasi atau workspace lain.

Jika lockfile dari sebuah eksekusi tidak pernah sampai ke branch default Anda, eksekusi berikutnya akan membuat sumber daya baru tersebut lagi, termasuk deployment terjadwal. Jika eksekusi pertama juga memperbarui sebuah sumber daya, eksekusi berikutnya justru menolak untuk menerapkan perubahan. Hal ini terjadi di GitHub jika aturan Anda memblokir push langsung ke branch tersebut. Agar workflow dapat melakukan push, [tambahkan GitHub App ke daftar bypass ruleset Anda](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository#granting-bypass-permissions-for-your-branch-or-tag-ruleset) dan atur `token` pada langkah `actions/checkout` di workflow ke [installation token](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/making-authenticated-api-requests-with-a-github-app-in-a-github-actions-workflow) milik app tersebut.

Workflow GitHub Actions ini melakukan semua hal dalam daftar tersebut kecuali rencana untuk pull request. Workflow ini menerapkan perubahan pada setiap push ke `main`:

```yaml .github/workflows/ant-apply.yml
name: ant apply
on:
  push:
    branches: [main]
    paths-ignore: [claude-lock.json] # so the lockfile commit doesn't start this workflow again

jobs:
  apply:
    runs-on: ubuntu-latest
    environment: agents-prod # protect it in GitHub: required reviewers, main only
    concurrency: ant-apply # one apply at a time
    permissions:
      id-token: write # to request the identity token
      contents: write # to push the lockfile commit
    env:
      ANTHROPIC_FEDERATION_RULE_ID: fdrl_...
      ANTHROPIC_ORGANIZATION_ID: 00000000-0000-0000-0000-000000000000
      ANTHROPIC_SERVICE_ACCOUNT_ID: svac_...
      ANTHROPIC_IDENTITY_TOKEN_FILE: /tmp/gha-jwt
    steps:
      - uses: actions/checkout@v5
        with:
          ref: main # the tip of main, so a queued run has the previous run's lockfile commit
      - name: Install the ant CLI
        run: |
          VERSION=2.22.0
          curl -fsSL "https://github.com/anthropics/anthropic-cli/releases/download/v${VERSION}/ant_${VERSION}_linux_amd64.tar.gz" \
            | sudo tar -xz -C /usr/local/bin ant
      - name: Fetch GitHub OIDC token
        run: |
          curl -fsS -H "Authorization: Bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
            "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=https://api.anthropic.com" \
            | jq -r .value > "$ANTHROPIC_IDENTITY_TOKEN_FILE"
      - name: Apply
        run: ant apply --yes .
      - name: Commit the lockfile
        if: always() # a partial apply still records what it created
        run: |
          git diff --quiet claude-lock.json && exit 0 # nothing changed
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git commit -am "Update claude-lock.json [skip ci]"
          git pull --rebase # main can move during the apply, and a plain push would then be rejected
          git push
```

Jalankan `ant apply` pertama di mesin Anda dan commit `claude-lock.json` sebelum Anda mengaktifkan workflow. Langkah terakhir hanya meng-commit perubahan pada lockfile yang sudah dilacak oleh Git.

Untuk membuat aturan federasi dan akun layanan yang disebutkan dalam blok `env`, lihat [Menggunakan WIF dengan GitHub Actions](https://platform.claude.com/docs/id/manage-claude/wif-providers/github-actions). Aktifkan aturan tersebut untuk satu workspace saja, yaitu yang tercatat di `claude-lock.json`, sehingga pertukaran token tidak memerlukan ID workspace. Karena job tersebut menyebutkan sebuah lingkungan, klaim `sub` pada token identitasnya adalah `repo:<owner>/<repo>:environment:agents-prod`, sehingga itulah nilai yang harus dicocokkan oleh `subject_prefix` pada aturan tersebut.

## Flag

| Flag | Efek |
| ----- | ----- |
| `--dry-run` | Mencetak rencana lalu keluar tanpa menerapkan perubahan atau menulis lockfile. Tetap keluar dengan kode 0 meskipun rencananya terblokir. |
| `--yes` | Menerapkan perubahan tanpa meminta konfirmasi. Wajib digunakan jika tidak ada terminal. |
| `--force` | Tetap menerapkan perubahan meskipun ada sumber daya yang diubah, diarsipkan, atau dihapus di luar berkas-berkas ini. |
| `--prune` | Menghapus sumber daya yang ada di lockfile tetapi tidak lagi dideklarasikan dalam berkas. |
| `--upgrade` | Me-resolve ulang skill yang direferensikan melalui URL GitHub, yang jika tidak menggunakan flag ini akan tetap terkunci ke commit yang tercatat di lockfile. |
| `--lock-file <path>` | Menggunakan lockfile ini alih-alih mencarinya ke atas mulai dari direktori saat ini. Simpan satu lockfile untuk setiap organisasi atau workspace: `ant apply` menolak lockfile yang organisasi atau workspace-nya tidak cocok dengan kredensial Anda. |
| `--verbose`, `-v` | Menampilkan sumber daya yang tidak berubah dan nilai bidang secara lengkap dalam rencana. |

## Langkah selanjutnya

<CardGroup cols={3}>
  <Card title="Mulai sesi" icon="terminal" href="https://platform.claude.com/docs/id/managed-agents/sessions">
    Jalankan agen yang telah Anda terapkan, dari CLI atau SDK
  </Card>

  <Card title="Deployment terjadwal" icon="clock" href="https://platform.claude.com/docs/id/managed-agents/scheduled-deployments">
    Bidang deployment, riwayat eksekusi, dan penjedaan
  </Card>

  <Card title="Scripting dan otomatisasi CLI" icon="code" href="https://platform.claude.com/docs/id/cli-sdks-libraries/cli/scripting">
    Pola scripting dan penggunaan dari Claude Code
  </Card>
</CardGroup>
