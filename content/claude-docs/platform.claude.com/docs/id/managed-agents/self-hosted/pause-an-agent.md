---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 9a7fc09f28c6f85920288d662aae3e842c61c7d5c009a609424ad0e966ddbea2
---

---
title: Menjeda agen di server Anda
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent
description: Pelajari cara menjeda dan melanjutkan agen di server Claude Managed Agents yang di-host sendiri, dan apa yang tidak dihentikan oleh jeda.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Agen yang seharusnya hanya memperbarui dependensi mulai menghapus file dan melakukan push ke branch lain, dan beberapa sesinya masih berjalan. Anda perlu menghentikannya sekarang, sebelum Anda tahu penyebabnya.

Di server Claude Managed Agents yang di-host sendiri milik Anda, Anda dapat menjeda agen tersebut. Jeda menginterupsi sesi agen yang sedang berjalan dan menolak pekerjaan baru hingga Anda melanjutkan agen tersebut. Jeda tidak dapat menghentikan sandbox yang telah disusupi, jadi Anda mungkin juga perlu [menghentikan sandbox](https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox) sendiri.

SDK dan CLI `ant` tidak memiliki metode untuk menjeda agen, jadi contoh menjeda dan melanjutkan agen berupa permintaan HTTP.

## Sebelum Anda memulai

Untuk mengirim permintaan di halaman ini, Anda memerlukan hal-hal berikut:

* Token single sign-on milik [administrator atau pembuat agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/configure#what-each-role-can-do). Perintah [login terminal](https://platform.claude.com/docs/id/managed-agents/self-hosted/configure#let-developers-log-in-from-a-terminal) mencetak token jika Anda menambahkan `-print-env`. Berikan perintah tersebut alamat `https://` server atau port forward ke `127.0.0.1`.
* Kunci API server sebagai pengganti token, jika server Anda tidak memiliki [single sign-on](https://platform.claude.com/docs/id/managed-agents/self-hosted/configure) atau Anda tidak dapat memperoleh token. [Pengaturan single sign-on](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#single-sign-on) Anda dapat menolak kunci tersebut.
* Terminal yang [mengarah ke server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api#point-your-client-at-your-server). Jika Anda menggunakan token, hapus pengaturan `ANTHROPIC_API_KEY` di sana, dan atur `ANTHROPIC_AUTH_TOKEN` ke token tersebut.

## Menjeda agen

<Warning>
  Jeda mengakhiri sandbox dari sesi-sesi agen, termasuk yang idle, dan dari sesi coordinator tempat agen sedang menjalankan perintah. Melanjutkan agen tidak mengembalikan proses, log, atau file mereka di luar volume `/workspace`.
</Warning>

Jika konsol di server Anda menampilkan [deteksi risiko](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection), Anda dapat menggunakan konsol sebagai gantinya untuk agen yang tidak diarsipkan dan tidak dijeda. Di bagian **Agents**, buka agen tersebut dan periksa ID-nya di URL. Kemudian, klik **Pause agent** lalu konfirmasi.

Kirim permintaan dengan ID agen Anda. Header `x-api-key` dalam contoh berisi kunci API server, karena server tidak memiliki single sign-on secara default. Dengan token, kirim `Authorization: Bearer $ANTHROPIC_AUTH_TOKEN` alih-alih header tersebut, di sini dan pada permintaan-permintaan berikutnya:

```bash
curl "$ANTHROPIC_BASE_URL/v1/agents/agent_local_011CYm1BLqPXpQRk5khsSXrs/pause" \
  -sS \
  --fail-with-body \
  -X POST \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"
```

Respons-nya adalah agen dengan objek `status`, yang dipersingkat di sini:

```json
{
  "id": "agent_local_011CYm1BLqPXpQRk5khsSXrs",
  "type": "agent",
  "status": {
    "type": "pausing",
    "paused_reason": {
      "type": "manual",
      "paused_by": { "type": "api_actor", "api_key_id": "server" },
      "paused_at": "2026-11-30T19:47:31.371070Z"
    }
  }
}
```

Selama jeda, klien Anda melihat perubahan seperti berikut:

* **Permintaan:** Sesi baru, pesan, dan konfirmasi alat mendapatkan error `400` yang `error.details.error_code`-nya adalah `agent_paused`. Begitu pula sesi baru dari coordinator yang [mencantumkan agen sebagai subagen](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#predefined-and-inline-agents). Server tetap menerima hasil alat kecuali jika permintaan tersebut juga memiliki interupsi.
* **Status sesi:** Untuk setiap sesi yang belum berakhir, field `status` (csharp, go: `Status`) dalam respons adalah objek seperti milik agen, bukan string. SDK C#, Java, PHP, Ruby, dan Rust dapat melempar error saat kode Anda membacanya. Contoh berikutnya membacanya dengan aman.

Kunci API server dianggap sebagai administrator. Dengan peran bawaan, hanya administrator yang dapat mencabut jeda yang ditetapkan oleh administrator. Jika administrator menjeda agen yang sudah dijeda oleh non-administrator, jeda tersebut menjadi milik administrator.

### Memeriksa hasilnya

Jalankan contoh ini hingga `status.type` agen adalah `paused`, biasanya dalam 30 detik. Contoh ini juga mencantumkan sesi-sesi agen, tetapi hanya administrator yang melihat semuanya:

<CodeGroup>
  ```bash cURL
  curl "$ANTHROPIC_BASE_URL/v1/agents/agent_local_011CYm1BLqPXpQRk5khsSXrs" \
    -sS \
    --fail-with-body \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01"

  # Teruskan next_page kembali sebagai parameter kueri page untuk mengambil halaman berikutnya.
  curl "$ANTHROPIC_BASE_URL/v1/sessions?agent_id=agent_local_011CYm1BLqPXpQRk5khsSXrs&include_archived=true" \
    -sS \
    --fail-with-body \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01"
  ```

  ```bash CLI
  ant beta:agents retrieve --agent-id agent_local_011CYm1BLqPXpQRk5khsSXrs

  ant beta:sessions list --agent-id agent_local_011CYm1BLqPXpQRk5khsSXrs --include-archived
  ```

  ```python Python
  client = Anthropic()

  agent = client.beta.agents.retrieve("agent_local_011CYm1BLqPXpQRk5khsSXrs")
  print(agent.to_dict().get("status"))

  for session in client.beta.sessions.list(agent_id=agent.id, include_archived=True):
      print(session.id, session.environment_id, session.status)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const agent = await client.beta.agents.retrieve("agent_local_011CYm1BLqPXpQRk5khsSXrs");
  console.log(agent);

  for await (const session of client.beta.sessions.list({
    agent_id: agent.id,
    include_archived: true
  })) {
    console.log(session.id, session.environment_id, session.status);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var agent = await client.Beta.Agents.Retrieve("agent_local_011CYm1BLqPXpQRk5khsSXrs");
  Console.WriteLine(agent.RawData.GetValueOrDefault("status"));

  var sessions = await client.Beta.Sessions.List(
      new() { AgentID = agent.ID, IncludeArchived = true }
  );
  await foreach (var session in sessions.Paginate())
  {
      Console.WriteLine($"{session.ID} {session.EnvironmentID} {session.RawData["status"]}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()
  ctx := context.Background()

  agent, err := client.Beta.Agents.Get(
  	ctx,
  	"agent_local_011CYm1BLqPXpQRk5khsSXrs",
  	anthropic.BetaAgentGetParams{},
  )
  if err != nil {
  	panic(err)
  }
  fmt.Println(agent.RawJSON())

  sessions := client.Beta.Sessions.ListAutoPaging(ctx, anthropic.BetaSessionListParams{
  	AgentID:         anthropic.String(agent.ID),
  	IncludeArchived: anthropic.Bool(true),
  })
  for sessions.Next() {
  	session := sessions.Current()
  	fmt.Println(session.ID, session.EnvironmentID, session.JSON.Status.Raw())
  }
  if err := sessions.Err(); err != nil {
  	panic(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.sessions.SessionListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var agent = client.beta().agents().retrieve("agent_local_011CYm1BLqPXpQRk5khsSXrs");
      IO.println(agent);

      var params = SessionListParams.builder()
          .agentId(agent.id())
          .includeArchived(true)
          .build();
      for (var session : client.beta().sessions().list(params).autoPager()) {
          IO.println(session.id() + " " + session.environmentId() + " " + session._status());
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $agent = $client->beta->agents->retrieve('agent_local_011CYm1BLqPXpQRk5khsSXrs');
  echo json_encode($agent) . "\n";

  $sessions = $client->beta->sessions->list(agentID: $agent->id, includeArchived: true);
  foreach ($sessions->pagingEachItem() as $session) {
      $status = json_encode($session->toProperties()['status']);
      echo "{$session->id} {$session->environmentID} {$status}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  agent = client.beta.agents.retrieve("agent_local_011CYm1BLqPXpQRk5khsSXrs")
  puts agent[:status].inspect

  sessions = client.beta.sessions.list(agent_id: agent.id, include_archived: true)
  sessions.auto_paging_each do |session|
    puts "#{session.id} #{session.environment_id} #{session[:status]}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let agents = client.beta().agents();
  let agent = agents
      .retrieve("agent_local_011CYm1BLqPXpQRk5khsSXrs")
      .await?;
  println!("{}", serde_json::to_value(&agent)?["status"]);

  let params = SessionListParams::new()
      .agent_id(&agent.id)
      .include_archived(true);
  let call = client.beta().sessions().list(params);
  // unvalidated() menerima sesi yang status-nya bukan string.
  let mut sessions = call.unvalidated().auto_pager();
  while let Some(session) = sessions.try_next().await? {
      let status = serde_json::to_value(&session)?["status"].take();
      println!("{} {} {status}", session.id()?, session.environment_id()?);
  }
  ```
</CodeGroup>

Konsol di server Anda dapat menampilkan sesi-sesi agen sebagai **Idle**, bahkan saat konsol memberi label agen **Pausing…** atau **Paused**.

`paused` hanya mencakup apa yang telah dicatat server tentang sesi-sesi milik agen itu sendiri. [Sebagian pekerjaan dapat berlanjut](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#what-a-pause-doesnt-stop), jadi periksa container atau pod mana yang masih berjalan. Sandbox dapat bertahan lebih lama dari `paused` dalam kasus-kasus berikut:

* Sesinya dihentikan, diarsipkan, atau dihapus.
* Worker-nya kehilangan kontak dengan server.
* Seseorang [menghentikan paksa work item-nya](https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox#stop-a-sandbox), yang dapat dilakukan oleh kode di dalam sandbox.

Untuk kapan dan cara menghentikannya sendiri, lihat [Menghentikan sandbox di server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox).

## Melanjutkan agen

Saat Anda mengikuti halaman yang ditautkan, kirim permintaannya ke `$ANTHROPIC_BASE_URL`, bukan ke `https://api.anthropic.com`. Jika tidak, Anda mengirim token Anda atau kunci server Anda ke Anthropic.

Periksa poin-poin berikut terlebih dahulu:

* **Status:** Tunggu hingga `paused`. Jika tidak, worker dapat menjalankan panggilan alat yang terbuka tanpa pesan dari klien Anda, atau agen dapat menjawab pesan sebelumnya. Panggilan alat kustom dan panggilan yang menunggu persetujuan dapat tetap terbuka pada `paused`.
* **Sandbox:** [Hentikan setiap sandbox](https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox) yang Anda curigai. Sandbox yang masih berjalan dapat memperoleh kembali akses Git dan gateway.
* **Panggilan berulang:** Setelah pesan berikutnya, panggilan yang terinterupsi dapat berjalan lagi di sandbox dengan `/workspace` yang sama.
* **Alat:** Sesi yang sudah ada mempertahankan alat yang digunakannya saat dimulai. Jika Anda mengubah alat agen, [perbarui alat setiap sesi](https://platform.claude.com/docs/id/managed-agents/session-operations#updating-the-agent-configuration) selama agen dalam status `paused`, atau [arsipkan sesi](https://platform.claude.com/docs/id/managed-agents/session-operations#archiving-a-session).
* **Pengarsipan:** Mengarsipkan sesi mencegah panggilan berulang, tetapi Anda tidak dapat membatalkan pengarsipan, dan sesi dapat kehilangan `/workspace` pada pemeriksaan stack berikutnya, yang dapat terjadi seketika. Untuk melakukannya, ikuti [semua langkah penghentian](https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox), salin file-nya, dan [arsipkan sesi](https://platform.claude.com/docs/id/managed-agents/session-operations#archiving-a-session). Dengan peran bawaan, hanya administrator yang dapat mengarsipkannya selama jeda administrator.
* **Giliran yang belum selesai:** Jika panggilan model terakhir suatu sesi gagal atau kembali kosong, pesan berikutnya dapat membuat server mengulanginya. Agen kemudian dapat memanggil alat sebelum membaca pesan tersebut. Hasil alat yang terlambat atau berulang juga dapat memulai ulang panggilan model yang gagal. Mengarsipkan sesi mencegah keduanya. Jika tidak, tahan aplikasi dan worker Anda sendiri hingga Anda [mengakhiri giliran tersebut](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#end-unfinished-turns).
* **Deployment terjadwal:** [Deployment terjadwal](https://platform.claude.com/docs/id/managed-agents/self-hosted/scheduled-deployments) milik agen memulai sesi lagi setelah Anda melanjutkan agen. Jeda atau arsipkan deployment yang tidak ingin Anda jalankan.
* **Run alur kerja:** Jika suatu run berakhir setelah Anda melanjutkan agen, misalnya pada batas waktunya, agen dapat memulai giliran tanpa pesan. Untuk mencegahnya, [akhiri run setiap sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted/dynamic-workflows#end-a-run) dan tunggu hingga run tersebut keluar dari daftar run yang terbuka.
* **File:** Sesi yang telah melewati batas idle-nya dapat kehilangan `/workspace` tidak lama setelah Anda melanjutkan agen. [Reset waktu idle-nya](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#files-in-workspace) terlebih dahulu.
* **Deteksi risiko:** Hanya administrator yang dapat mencabut [jeda otomatis](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection#pause-agents-automatically), dan pemeriksaan berikutnya dapat menjeda agen lagi. Konsol menyebut tindakan melanjutkan sebagai **Resume**.

Kemudian, kirim permintaan:

```bash
curl "$ANTHROPIC_BASE_URL/v1/agents/agent_local_011CYm1BLqPXpQRk5khsSXrs/unpause" \
  -sS \
  --fail-with-body \
  -X POST \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"
```

Respons-nya adalah agen dengan `status.type` bernilai `active`. Setiap sesi milik agen itu sendiri menunggu pesan atau jawaban atas panggilan yang terbuka kecuali salah satu run alur kerja sesi tersebut berakhir. Sesi coordinator dapat langsung menjalankan pekerjaan agen.

Run alur kerja yang dijeda bersama agen tetap dijeda, dan waktu tersebut dihitung terhadap batas waktunya. Untuk melanjutkan suatu run, kirim pesan ke sesinya yang meminta agen untuk melanjutkannya.

### Mengakhiri giliran yang belum selesai

Setelah Anda melanjutkan agen, ikuti langkah-langkah ini sebagai administrator untuk [setiap sesi agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#check-the-result) yang belum berakhir. Sertakan sesi-sesi coordinator yang menggunakan agen tersebut dan tidak dijeda.

<Steps>
  <Step title="Interupsi sesi">
    Kirim [event `user.interrupt`](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#interrupt-the-agent) secara tersendiri. Event ini menutup panggilan alat yang terbuka, tetapi agen kemudian dapat menjawab pesan sebelumnya dan memanggil alat.
  </Step>

  <Step title="Baca status dan event">
    Tunggu beberapa detik, lalu baca status sesi. [Cantumkan event-event-nya](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#list-past-events) dengan `order` (csharp, go: `Order`) diatur ke `desc`, yang menempatkan yang terbaru di urutan pertama.
  </Step>

  <Step title="Ulangi sesuai kebutuhan">
    Ulangi langkah-langkah ini hingga sesi `idle` dan tidak ada event `session.thread_status_running` yang lebih baru dari interupsi terakhir. Berhenti juga jika sesi `idle` dan `stop_reason.type` dari event `session.status_idle` terbarunya adalah `budget_reached`.
  </Step>
</Steps>

Sesi yang mencapai anggarannya [dapat melanjutkan gilirannya](https://platform.claude.com/docs/id/managed-agents/budgets#resume-a-session-at-its-budget) saat seseorang menaikkan atau menghapus anggaran. Pengarsipan mencegah hal itu dan tidak memerlukan jeda baru, tetapi Anda tidak dapat membatalkannya, dan sesi dapat kehilangan `/workspace`. Jika giliran tersebut tidak boleh berlanjut, [salin file sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#files-in-workspace), lalu [arsipkan sesi](https://platform.claude.com/docs/id/managed-agents/session-operations#archiving-a-session). Setelah sesi terakhir, jalankan kembali aplikasi dan worker Anda.

## Apa yang tidak dihentikan oleh jeda

Dalam kasus-kasus berikut, pekerjaan dapat berlanjut setelah jeda:

| Kasus | Apa yang dapat berlanjut | Apa yang harus dilakukan |
| ----- | ----- | ----- |
| Perintah yang sedang berjalan | Image sandbox rilis biasanya mengakhirinya seketika, atau dalam sekitar 30 detik jika worker masih merespons. Worker lain dapat menyelesaikannya. | [Hentikan sandbox](https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox), dan periksa apakah panggilan alat terakhir telah berlaku. |
| Perintah dan penulisan file yang mengantre | Selama agen `pausing`, worker mana pun dapat memulai perintah atau penulisan file yang mengantre, bahkan yang ditampilkan sebagai terinterupsi dalam riwayat sesi. | Hentikan sandbox, dan periksa apakah panggilan alat terakhir telah berlaku. |
| Proses latar belakang | Proses ini berjalan hingga container atau pod sesi berakhir. Jika worker berjalan di luar container atau pod, proses tersebut dapat terus berjalan setelah worker berakhir. | Hentikan sandbox. |
| Panggilan alat MCP dan alat kustom | Panggilan yang sudah terkirim dapat selesai, bahkan jika riwayat sesi menampilkannya sebagai terinterupsi. Aplikasi Anda dapat memulai panggilan alat kustom, bahkan pada `paused`. | Hentikan aplikasi Anda, dan periksa catatan milik alat tersebut. |
| Daftar alat dan alat web | Daftar alat MCP dapat mencoba ulang. Pencarian dan fetch web dapat berjalan tanpa muncul di riwayat. | Periksa catatan milik alat tersebut. |
| Transfer Git | Transfer melalui server berakhir dalam sekitar 10 detik. | Hentikan sandbox untuk mengakhirinya lebih cepat. |
| Lalu lintas [gateway egress](https://platform.claude.com/docs/id/managed-agents/self-hosted/agent-identity#environment-variable-credentials) | Gateway dapat mengirim kredensial selama 1 menit dan mempertahankan koneksi selama 2 menit. | Hentikan sandbox untuk mengakhiri lalu lintasnya lebih cepat. |
| Penulisan memory store | Token worker dapat menulis hingga satu jam, bahkan pada `paused`. | Lakukan [semua langkah untuk menghentikan sandbox](https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox), dan [audit perubahan memori](https://platform.claude.com/docs/id/managed-agents/memory#audit-memory-changes). |
| Bekerja sebagai subagen | Sesi coordinator tidak dijeda. Sandbox-nya dapat mempertahankan aksesnya, dan panggilan subagen dapat dimulai atau selesai, bahkan pada `paused`. | Jeda setiap coordinator yang sesinya memiliki agen tersebut di `agent.multiagent` (csharp, go: `Agent.Multiagent`). |
| Pemulihan database | Permintaan jeda atau penghentian paksa yang lebih baru dari cadangan akan hilang, sehingga agen dapat bekerja lagi. | Lihat [Mempertahankan jeda selama pemulihan database](https://platform.claude.com/docs/id/managed-agents/self-hosted/keep-a-pause-through-a-database-restore). |

[Daftar sesi agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#check-the-result) tidak mencantumkan sesi-sesi dari coordinator yang menggunakan agen tersebut sebagai subagen.

## File di `/workspace`

Jika sesi tidak memiliki volume `/workspace`, file-nya ikut hilang bersama sandbox-nya. Jeda tidak melindungi volume dari sesi yang dihentikan, diarsipkan, dan dihapus, yang dapat kehilangan volume tersebut kapan saja. Jeda juga tidak melindungi coordinator yang tidak Anda jeda.

Salin file dari container atau pod yang sedang berjalan, atau mount volume secara read-only. Di Docker Compose, nama volume-nya adalah `<project>-ws-<session-id>`, dan di Kubernetes, namanya `workspace-<sandbox-name>`. Gunakan alat yang tidak mengikuti symbolic link, seperti `tar`. Periksa bahwa proses penyalinan tidak mencetak error dan bahwa `tar -tf` mencantumkan file-file yang Anda harapkan. Ekstrak di folder kosong.

Waktu idle dapat terus dihitung selama jeda:

* **Docker Compose:** Pemeriksaan berikutnya setelah Anda melanjutkan agen, setiap jam atau saat restart, dapat menghapus volume yang telah melewati batas idle. `CMA_SANDBOX_WORKSPACE_KEEP` di `.env` mengaturnya, dan default-nya adalah 7 hari.
* **Kubernetes:** Hari-hari dari [`dispatcher.retentionDays`](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#free-a-sessions-volume) dimulai ulang dari nol hanya jika dispatcher mencatat jeda tersebut. Dispatcher memeriksa setiap 5 menit, dan mencatat jeda hanya selama pengaturan tersebut di atas `0`. Jika Anda tidak menjalankan rilis terbaru, periksa [apakah pengaturan ini dapat menghapus file selama jeda](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade#from-0-17-0).

Untuk mereset waktu idle, sebagai administrator, kirim [permintaan pembaruan sesi](https://platform.claude.com/docs/id/api/beta/sessions/update) tanpa perubahan ke setiap sesi yang idle atau `paused`. Untuk agen yang dijeda, tunggu hingga `paused`, dan kirim permintaan tepat sebelum Anda melanjutkan agen:

<CodeGroup>
  <CodeGroupItem>
    Kirim permintaan ini sekali untuk setiap sesi:

    ```bash cURL
    curl "$ANTHROPIC_BASE_URL/v1/sessions/sesn_local_011CZkZAtmR3yMPDzynEDxu7" \
      -sS \
      --fail-with-body \
      -H "x-api-key: $ANTHROPIC_API_KEY" \
      -H "anthropic-version: 2026-10-21" \
      -H "anthropic-beta: managed-agents-2026-04-01" \
      -H "content-type: application/json" \
      -d '{}'
    ```
  </CodeGroupItem>

  <CodeGroupItem>
    Kirim permintaan ini sekali untuk setiap sesi:

    ```bash CLI
    ant beta:sessions update --session-id sesn_local_011CZkZAtmR3yMPDzynEDxu7
    ```
  </CodeGroupItem>

  ```python Python
  client = Anthropic()

  for session in client.beta.sessions.list(
      agent_id="agent_local_011CYm1BLqPXpQRk5khsSXrs", statuses=["idle"]
  ):
      print(session.id, client.beta.sessions.update(session.id).updated_at)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  for await (const session of client.beta.sessions.list({
    agent_id: "agent_local_011CYm1BLqPXpQRk5khsSXrs",
    statuses: ["idle"]
  })) {
    const updated = await client.beta.sessions.update(session.id, {});
    console.log(updated.id, updated.updated_at);
  }
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Sessions;

  AnthropicClient client = new();

  var sessions = await client.Beta.Sessions.List(
      new() { AgentID = "agent_local_011CYm1BLqPXpQRk5khsSXrs", Statuses = [Status.Idle] }
  );
  await foreach (var session in sessions.Paginate())
  {
      var updated = await client.Beta.Sessions.Update(session.ID);
      Console.WriteLine($"{updated.ID} {updated.UpdatedAt:O}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()
  ctx := context.Background()

  sessions := client.Beta.Sessions.ListAutoPaging(ctx, anthropic.BetaSessionListParams{
  	AgentID:  anthropic.String("agent_local_011CYm1BLqPXpQRk5khsSXrs"),
  	Statuses: []string{"idle"},
  })
  for sessions.Next() {
  	updated, err := client.Beta.Sessions.Update(
  		ctx,
  		sessions.Current().ID,
  		anthropic.BetaSessionUpdateParams{},
  	)
  	if err != nil {
  		panic(err)
  	}
  	fmt.Println(updated.ID, updated.UpdatedAt)
  }
  if err := sessions.Err(); err != nil {
  	panic(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.sessions.SessionListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = SessionListParams.builder()
          .agentId("agent_local_011CYm1BLqPXpQRk5khsSXrs")
          .addStatus(SessionListParams.Status.IDLE)
          .build();
      for (var session : client.beta().sessions().list(params).autoPager()) {
          var updated = client.beta().sessions().update(session.id());
          IO.println(updated.id() + " " + updated.updatedAt());
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $sessions = $client->beta->sessions->list(
      agentID: 'agent_local_011CYm1BLqPXpQRk5khsSXrs',
      statuses: ['idle'],
  );
  foreach ($sessions->pagingEachItem() as $session) {
      $updated = $client->beta->sessions->update($session->id);
      echo "{$updated->id} {$updated->updatedAt->format('c')}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  sessions = client.beta.sessions.list(
    agent_id: "agent_local_011CYm1BLqPXpQRk5khsSXrs",
    statuses: [:idle]
  )
  sessions.auto_paging_each do |session|
    updated = client.beta.sessions.update(session.id)
    puts "#{updated.id} #{updated.updated_at}"
  end
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::sessions::{BetaManagedAgentsSessionStatus, SessionListParams},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let sessions = client.beta().sessions();
      let params = SessionListParams::new()
          .agent_id("agent_local_011CYm1BLqPXpQRk5khsSXrs")
          .add_status(BetaManagedAgentsSessionStatus::Idle);
      // unvalidated() menerima sesi yang status-nya bukan string.
      let mut idle = sessions.list(params).unvalidated().auto_pager();
      while let Some(session) = idle.try_next().await? {
          let updated = sessions.update(session.id()?).unvalidated().await?;
          println!("{} {}", updated.id()?, updated.updated_at()?);
      }
      Ok(())
  }
  ```
</CodeGroup>
