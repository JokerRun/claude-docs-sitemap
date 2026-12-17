---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/async-tools-run
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 4e64814a14ae8ddcddb6f8a6a9a4265272f9b1744a21b75fa9079b3eb022ec97
---

---
title: Menjalankan sesi dengan alat asinkron
url: https://platform.claude.com/docs/id/managed-agents/async-tools-run
description: Aktifkan alat asinkron saat Anda membuat sesi, dan jawab setiap panggilan alat ketika event-nya tiba.
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

Misalkan agen Anda terdiam selama beberapa menit setiap kali memanggil alat yang lambat. Pengguna Anda tidak dapat menanyakan apa pun kepadanya sampai alat tersebut mengembalikan hasil.

Dengan [alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools), agen dapat terus bekerja dan menanggapi pesan Anda selama panggilan alatnya berjalan. Agen membuat panggilan tersebut dari skrip pendek yang ditulisnya. Aktifkan alat asinkron saat Anda membuat sesi, lalu jawab setiap panggilan alat ketika event-nya tiba.

## Sebelum Anda mulai

Untuk menggunakan alat asinkron, Anda memerlukan hal-hal berikut:

* Sebuah [agen yang telah dikonfigurasi](https://platform.claude.com/docs/id/managed-agents/agent-setup) yang modelnya [mendukung alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools#availability-feature-support)
* Model yang didukung pada setiap [agen predefined](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#predefined-and-inline-agents) yang dicantumkan agen untuk subagen atau workflow
* Sebuah [lingkungan agen](https://platform.claude.com/docs/id/managed-agents/environments)
* [Versi terbaru](https://platform.claude.com/docs/id/cli-sdks-libraries/overview#latest-versions) dari SDK atau CLI

## Mengaktifkan alat asinkron

Atur `async_tools` (java, php: `asyncTools`; csharp, go: `AsyncTools`) ke `{"type": "enabled"}` saat Anda membuat sesi. Anda tidak dapat mengubah pengaturan ini setelahnya, dan pengaturan ini dapat menambah [biaya runtime dan token](https://platform.claude.com/docs/id/managed-agents/async-tools-run#cost-and-budgets). Untuk membatasi biaya, atur [anggaran sesi](https://platform.claude.com/docs/id/managed-agents/budgets) dalam permintaan yang sama, karena Anda tidak dapat menambahkannya nanti. Contoh berikut tidak mengatur anggaran:

<CodeGroup>
  <CodeGroupItem>
    Permintaan ini mengirimkan token akses dari proses [masuk melalui CLI](https://platform.claude.com/docs/id/manage-claude/authentication#sign-in-with-the-cli) Anda. Sebuah workload, seperti job CI, menggunakan token dari [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#authenticate-from-your-workload) sebagai gantinya. Jika Anda memiliki kunci API pengembang, [kirimkan kunci tersebut sebagai pengganti token](https://platform.claude.com/docs/id/manage-claude/api-keys#run-the-docs-samples-with-a-key).

    ```bash cURL
    curl -sS --fail-with-body https://api.anthropic.com/v1/sessions \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -H "anthropic-beta: managed-agents-2026-04-01" \
      -H "content-type: application/json" \
      -d '{
        "agent": "'"$AGENT_ID"'",
        "environment_id": "'"$ENVIRONMENT_ID"'",
        "async_tools": {"type": "enabled"}
      }'
    ```
  </CodeGroupItem>

  ```bash CLI
  ant beta:sessions create \
    --agent "$AGENT_ID" \
    --environment-id "$ENVIRONMENT_ID" \
    --async-tools '{type: enabled}'
  ```

  ```python Python
  session = client.beta.sessions.create(
      agent=agent.id,
      environment_id=environment.id,
      async_tools={"type": "enabled"},
  )
  print(session.id, session.async_tools.type)  # sesn_01... enabled
  ```

  ```typescript TypeScript
  const session = await client.beta.sessions.create({
    agent: agent.id,
    environment_id: environment.id,
    async_tools: { type: "enabled" }
  });
  console.log(session.id, session.async_tools.type); // sesn_01... enabled
  ```

  ```csharp C#
  var session = await client.Beta.Sessions.Create(new()
  {
      Agent = agent.ID,
      EnvironmentID = environment.ID,
      AsyncTools = new BetaManagedAgentsSessionAsyncToolsEnabledParams(),
  });
  Console.WriteLine($"{session.ID} {session.AsyncTools.Type.Raw()}");  // sesn_01... enabled
  ```

  ```go Go
  session, err := client.Beta.Sessions.New(ctx, anthropic.BetaSessionNewParams{
  	Agent: anthropic.BetaSessionNewParamsAgentUnion{
  		OfString: anthropic.String(agent.ID),
  	},
  	EnvironmentID: environment.ID,
  	AsyncTools: anthropic.BetaManagedAgentsSessionAsyncToolsParamsUnion{
  		OfEnabled: &anthropic.BetaManagedAgentsSessionAsyncToolsEnabledParams{},
  	},
  })
  if err != nil {
  	panic(err)
  }
  fmt.Println(session.ID, session.AsyncTools.Type) // sesn_01... enabled
  ```

  ```java Java
  var session = client.beta().sessions().create(SessionCreateParams.builder()
      .agent(agent.id())
      .environmentId(environment.id())
      .asyncTools(BetaManagedAgentsSessionAsyncToolsEnabledParams.builder().build())
      .build());
  IO.println(session.id() + " " + session.asyncTools().type().asString());  // sesn_01... enabled
  ```

  ```php PHP
  $session = $client->beta->sessions->create(
      agent: $agent->id,
      environmentID: $environment->id,
      asyncTools: ['type' => 'enabled'],
  );
  echo "{$session->id} {$session->asyncTools->type}\n"; // sesn_01... enabled
  ```

  ```ruby Ruby
  session = client.beta.sessions.create(
    agent: agent.id,
    environment_id: environment.id,
    async_tools: { type: :enabled }
  )
  puts "#{session.id} #{session.async_tools.type}" # sesn_01... enabled
  ```

  ```rust Rust
  let params = SessionCreateParams::builder()
      .agent(&agent.id)
      .environment_id(&environment.id)
      .async_tools(BetaManagedAgentsSessionAsyncToolsParams::enabled())
      .build();
  let session = client.beta().sessions().create(params).await?;
  let kind = session.async_tools.as_ref().map(|tools| tools.kind());
  println!("{} {}", session.id, kind.unwrap_or_default()); // sesn_01... enabled
  ```
</CodeGroup>

Pengaturan ini mencakup [thread utama dan subagen](https://platform.claude.com/docs/id/managed-agents/session-threads#primary-thread-and-session-threads) serta thread dari [eksekusi workflow](https://platform.claude.com/docs/id/managed-agents/workflow-runs).

Jika permintaan mengembalikan error 400, lihat [error saat membuat sesi](https://platform.claude.com/docs/id/managed-agents/async-tools-errors#while-you-create-a-session).

## Menjawab panggilan alat saat tiba

Biarkan sebuah [aliran event](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#stream-events) tetap terbuka, dan tindak lanjuti event milik setiap panggilan alat. Jangan menunggu `session.status_idle`. Sesi tetap `running` selama pekerjaan lain berlanjut, sehingga event idle atau webhook untuk panggilan tersebut mungkin tidak pernah datang. Ketika event idle memang datang, event tersebut dapat mencantumkan panggilan yang sudah Anda mulai, jadi jalankan setiap panggilan hanya sekali.

| Event | Yang harus dilakukan |
| ----- | ----- |
| `agent.custom_tool_use` | Jika [panggilan diizinkan](https://platform.claude.com/docs/id/managed-agents/permission-policies#act-on-the-outcome-of-each-call), mulai alat tersebut dan terus baca aliran. Kirim [event `user.custom_tool_result`](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#return-a-custom-tool-result) ketika alat selesai. |
| `agent.tool_use`, `agent.mcp_tool_use`, atau `agent.custom_tool_use` yang `evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`)-nya adalah `ask` | Tinjau panggilan tersebut dan terus baca aliran. Kirim [event `user.tool_confirmation`](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#confirm-a-tool-call) dengan keputusan Anda. |

Anda dapat mengirim jawaban ini selama sesi dalam status `running` dan dalam urutan apa pun. Pengecualiannya adalah panggilan alat kustom yang memerlukan konfirmasi: kirim konfirmasi sebelum hasil. Jika tidak, permintaan mendapatkan error 400. Server dapat menahan sebuah panggilan sampai Anda menjawab panggilan lainnya, jadi jawab setiap panggilan tanpa menunggu panggilan lain.

<Warning>
  Panggilan yang [menunggu Anda](https://platform.claude.com/docs/id/managed-agents/async-tools#terms) tidak menghentikan pekerjaan lain agen. Jika Anda mengandalkan persetujuan untuk menahan sebuah tindakan, baca [Persetujuan menahan satu panggilan](https://platform.claude.com/docs/id/managed-agents/async-tools-safety#approvals-hold-one-call) terlebih dahulu.
</Warning>

Tangani setiap alat kustom yang dimiliki agen, dan setiap panggilan yang dapat memerlukan konfirmasi. Untuk program lengkap yang menjawab panggilan alat kustom dengan cara ini, lihat [Membangun klien untuk alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools-tutorial).

## Memeriksa hasil

Kirim pesan selagi sebuah panggilan terbuka. Agen dapat merespons pesan tersebut sebelum hasil panggilan tiba. Berikut adalah salah satu kemungkinan urutan event utama pada aliran setelah Anda meminta deploy. Anda mengirim kedua event `user`, dan `E1` adalah ID event panggilan tersebut:

```text wrap
agent.custom_tool_use      E1, deploy
session.status_idle        requires_action, event_ids: [E1]
session.status_running
user.message               "While that runs, draft the release note."
agent.message              the draft
session.status_idle        requires_action, event_ids: [E1]
session.status_running
user.custom_tool_result    E1
agent.message              the outcome of the deploy
session.status_idle        end_turn
```

Sesi menjadi idle dengan `requires_action` di sini karena tidak ada hal lain yang berjalan selama alat Anda bekerja. Klien Anda dapat mengabaikan kedua event idle tersebut, karena klien sudah memulai `E1`.

Urutan lain juga benar, jadi jangan berasumsi bahwa respons akan datang sebelum hasil sebuah panggilan.

## Menangani kegagalan

Klien Anda juga harus menangani kasus-kasus berikut:

* **Hasil yang gagal dikirim:** Jika permintaan gagal dengan error jaringan, 429, atau status 5xx, kirim hasilnya lagi. Panggilan tetap menunggu sampai memiliki hasil, dan hasil kedua tidak berpengaruh pada panggilan tersebut.
* **Aliran yang berakhir lebih awal:** Aliran dapat terputus, dan server dapat mengakhirinya tanpa error setelah beberapa menit tanpa event. Di penyimpanan yang bertahan lebih lama daripada klien Anda, catat ID setiap panggilan sebelum Anda memulainya dan hasilnya sebelum Anda mengirimnya. Kemudian, ikuti [Menyambung ulang ke sesi](https://platform.claude.com/docs/id/managed-agents/async-tools-manage#reconnect-to-a-session).
* **Penolakan model atau error:** Agen dapat berhenti selagi [skripnya tetap terbuka](https://platform.claude.com/docs/id/managed-agents/async-tools#terms), dan skrip tersebut dapat mempertahankan sesi dalam status `running`. Lihat [Jika sebuah giliran berhenti saat skrip terbuka](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-a-turn-stops-while-scripts-are-open).
* **Panggilan yang ditutup server:** Server dapat [menutup sebuah panggilan](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-the-server-closes-a-call) saat kode Anda menjalankannya, misalnya pada saat interupsi. Server mengabaikan hasil Anda, tetapi kode Anda tetap berjalan, jadi [pantau hasil error dari server](https://platform.claude.com/docs/id/managed-agents/async-tools-errors#a-call-has-an-error-result-that-you-didnt-send). Worker self-hosted juga masih dapat menjalankan panggilan tersebut. Untuk panggilan subagen, lihat [tempat hasilnya muncul](https://platform.claude.com/docs/id/managed-agents/async-tools-features#subagents-workflow-runs-and-advisors).

## Memperbarui klien yang sudah ada

Periksa klien yang Anda tulis untuk sesi tanpa alat asinkron terhadap setiap baris berikut:

| Jika klien Anda | Dalam sesi dengan alat asinkron |
| ----- | ----- |
| Menjalankan panggilan yang dicantumkan oleh event idle | Tindak lanjuti event setiap panggilan. Beberapa event idle dapat mencantumkan panggilan yang sama, jadi jalankan setiap panggilan hanya sekali. |
| Menunggu webhook untuk menemukan panggilan | Biarkan aliran tetap terbuka, atau ambil juga daftar event dari sesi yang `running`. |
| Mengharapkan event hasil sebuah panggilan tepat setelah event panggilan tersebut | Cocokkan setiap hasil dengan panggilannya berdasarkan ID, karena event lain dapat datang di antara keduanya. |
| Menganggap setiap `user.custom_tool_result` pada aliran sebagai miliknya sendiri | Jangan berasumsi bahwa Anda yang mengirimnya. Server juga menulis event ini ketika server [menutup sebuah panggilan](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-the-server-closes-a-call), dan sebuah [skrip dapat mengirim event ini](https://platform.claude.com/docs/id/managed-agents/async-tools-safety#put-an-approval-on-the-action-itself). |
| Menganggap tidak ada yang berjalan pada `requires_action` sampai setiap panggilan memiliki jawaban | Antisipasi bahwa thread dapat menjadi `running` setelah hanya sebagian jawaban Anda atau tanpa input dari Anda. Lihat [Kapan sesi menjadi idle](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#when-the-session-goes-idle). |
| Melayani panggilan dengan `EnvironmentWorker` atau tool runner sesi | Perbarui ke versi terbaru sebelum Anda menggunakan alat asinkron. Untuk jumlah panggilan yang berjalan pada waktu yang sama, lihat [opsi `max_concurrent_calls` (typescript: `maxConcurrentCalls`; go: `MaxConcurrentCalls`)](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-reference#environment-worker) miliknya. |
| Menunda pesan pada `requires_action` | Kirim pesannya. Lihat [Mengirim pesan saat panggilan terbuka](https://platform.claude.com/docs/id/managed-agents/async-tools-manage#send-a-message-while-calls-are-open). |
| Mengonfirmasi panggilan `bash` | Antisipasi perubahan status shell selagi panggilan menunggu. Lihat [Persetujuan menahan satu panggilan](https://platform.claude.com/docs/id/managed-agents/async-tools-safety#approvals-hold-one-call). |
| Membaca penolakan atau giliran yang gagal dari `stop_reason` (java, php: `stopReason`; csharp, go: `StopReason`) | Baca juga `stop_details` (java, php: `stopDetails`; csharp, go: `StopDetails`) pada event idle, dan baca event `session.error`. Lihat [Bagaimana thread menjadi idle setelah penghentian](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#how-a-thread-goes-idle-after-a-stop). |
| Mengharapkan `agent.message` untuk semua teks agen | Jangan bergantung pada event tersebut. Lihat [Mendapatkan laporan dari agen](https://platform.claude.com/docs/id/managed-agents/async-tools-manage#get-a-report-from-the-agent). |
| Melewati event-event sebelumnya saat menyambung ulang | Jawab panggilan yang dibuat agen selama klien Anda tidak terhubung. Lihat [Menyambung ulang ke sesi](https://platform.claude.com/docs/id/managed-agents/async-tools-manage#reconnect-to-a-session). |

Sebuah panggilan memiliki paling banyak satu event hasil pada aliran thread yang membuat panggilan tersebut. Jika hasil panggilan alat kustom muncul sebelum Anda mengirim hasil Anda, hasil tersebut bukan milik Anda. Jika hasil tersebut muncul setelahnya, ID panggilan tidak menunjukkan siapa yang menulisnya.

## Biaya dan anggaran

[Runtime sesi](https://platform.claude.com/docs/id/about-claude/pricing#session-runtime) bertambah selama sesi dalam status `running`. Itu termasuk waktu ketika agen hanya menunggu skrip atau panggilan yang dijalankan server. Panggilan yang menunggu Anda tidak menambah runtime setelah tidak ada hal lain yang berjalan dan sesi menjadi idle. Setelah penolakan atau error [menghentikan agen](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#if-a-turn-stops-while-scripts-are-open), runtime bertambah selama skrip yang terbuka bekerja. Runtime juga dapat bertambah selagi [server telah menjeda skrip](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#how-a-thread-goes-idle-after-a-stop).

Agen menggunakan dua alat yang disediakan server, satu untuk memulai skrip dan satu untuk menunggu. Definisi kedua alat tersebut dihitung dalam token input setiap permintaan model. Setiap kali skrip memberikan output, agen dapat membacanya dalam permintaan model baru.

Jika [anggaran sesi](https://platform.claude.com/docs/id/managed-agents/budgets) diatur, server memeriksanya sebelum setiap permintaan model dan ketika skrip membuat panggilan. Pekerjaan yang terbuka dapat berlanjut saat batas anggaran tercapai, sehingga [biaya daftar](https://platform.claude.com/docs/id/managed-agents/budgets#how-list-cost-is-measured) sesi dapat melampaui anggaran. Untuk aturan pada batas tersebut, lihat [Anggaran sesi dengan alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools-features#session-budgets).

## Aturan

Untuk cara skrip berjalan dan kapan thread menjadi idle, lihat [Aturan skrip dan thread untuk alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools-rules).

### Untuk agen

* Ketika kode Anda menangani sesi yang tidak dibuatnya, periksa `async_tools` (java, php: `asyncTools`; csharp, go: `AsyncTools`) pada respons sesi untuk memilih cara menjawab panggilan.
* Toleransilah `type` (csharp, go: `Type`) atau field dalam `async_tools` (java, php: `asyncTools`; csharp, go: `AsyncTools`) yang tidak dikenali kode Anda.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Memeriksa sesi dan melacak penggunaan" icon="book" href="https://platform.claude.com/docs/id/managed-agents/session-observability">
    Lihat apa yang dilakukan sesi dan apa yang digunakannya.
  </Card>

  <Card title="Amankan deployment Managed Agents Anda" icon="lock" href="https://platform.claude.com/docs/id/managed-agents/secure-deployment">
    Batasi apa yang dapat dijangkau dan dilakukan agen Anda.
  </Card>
</CardGroup>
