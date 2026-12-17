---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/files
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 037e12af557e57acb777d836c5d9d0b588992fefbaad1fbee122755a81a7a13f
---

---
title: Files API untuk Claude Managed Agents yang di-host sendiri
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/files
description: Berikan server Anda penyimpanan file agar klien dapat memberikan file kepada agen dan mengunduh file yang ditulisnya.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Files API memungkinkan klien Anda mengunggah gambar atau dokumen sekali dan menampilkannya kepada agen dalam pesan apa pun berdasarkan ID-nya. Pada server Claude Managed Agents yang di-host sendiri, Files API berstatus pratinjau, dan nonaktif hingga Anda menyediakan “file store” (penyimpanan file). Penyimpanan itu berupa bucket atau, untuk server pada satu host, sebuah direktori.

## Kapan menggunakan Files API

Gunakan Files API ketika Anda:

* Memiliki gambar atau dokumen yang ingin Anda minta agen untuk membacanya
* Ingin agen mengerjakan file di sandbox-nya dan mengembalikan hasilnya
* Ingin menggunakan kembali file di berbagai pesan atau sesi tanpa mengunggahnya lagi

## Apa yang berfungsi di server Anda

Klien dapat mengunggah file, mencantumkannya, membaca metadatanya, dan menghapusnya, tetapi mereka tidak dapat mengunduh unggahan. Ketika sebuah pesan menggunakan file dalam blok `image` atau `document`, server Anda menyertakan file tersebut dalam permintaan model sesi.

Server Anda juga dapat menyalin file masuk dan keluar dari sandbox:

* **File masuk:** File yang Anda lampirkan sebagai sumber daya sesi muncul di bawah `/mnt/session/uploads`, dengan status hanya-baca.
* **File keluar:** Klien dapat [mengunduh file](https://platform.claude.com/docs/id/managed-agents/self-hosted/files#download-outputs) yang ditulis agen di bawah `/mnt/session/outputs`. Server Anda memberi tahu agen tentang direktori tersebut.

Di Docker Compose, penyalinan dimulai saat Anda mengaktifkan Files API. Di Kubernetes, Anda juga perlu [mengaktifkan penyalinan](https://platform.claude.com/docs/id/managed-agents/self-hosted/files#copy-on-kubernetes). Worker yang Anda jalankan sendiri memerlukan cara lain untuk [memindahkan data masuk dan keluar](https://platform.claude.com/docs/id/managed-agents/self-hosted/sandbox-files#move-data).

## Mengaktifkan Files API

Penyimpanan file menyimpan konten setiap file. Cadangan database tidak menyertakannya, dan server Anda tidak mengenkripsinya. Cadangkan dan enkripsi penyimpanan tersebut sendiri.

Berikan akses ke penyimpanan hanya kepada deployment ini. Server yang berjalan pada salinan database Anda, misalnya untuk staging, dapat menghapus file Anda.

<Tabs>
  <Tab title="Kubernetes">
    Untuk menyimpan file dalam bucket, ikuti langkah-langkah berikut:

    1. Buat bucket privat yang tidak menyimpan apa pun selain itu. Jangan berikan aturan yang menghapus, mengarsipkan, atau mengunci objek. Di AWS, buat bucket tersebut di akun yang sama dengan identitas server Anda.

    2. Berikan [workload identity](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider#give-the-server-a-cloud-credential) server Anda akses berikut ke bucket:

       * **Amazon S3:** Izin untuk mengambil, menaruh, menghapus, dan mencantumkan objek, serta untuk membatalkan unggahan multipart
       * **Google Cloud Storage:** Peran Storage Object User
       * **Azure Blob Storage:** Peran Storage Blob Data Contributor

    3. Di blok `server` pada file values server Anda, beri nama penyimpanan dan tambahkan memori 1 GiB. Contoh ini menggunakan Azure Blob Storage dan dimulai dari memori default chart:

       ```yaml
       server:
         resources:
           requests: {memory: 2560Mi}
           limits: {memory: 7Gi}
         config:
           files:
             store:
               backend: azure
               azure: {account: acmecmafiles, container: files}
       ```

       Untuk cloud lain, ganti nilai `store`:

       * **Amazon S3:** `{backend: s3, s3: {bucket: <bucket>, region: <region>}}`
       * **Google Cloud Storage:** `{backend: gcs, gcs: {bucket: <bucket>}}`

    4. [Terapkan perubahan](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file).

    5. Cetak hasil pengujian penyimpanan yang dijalankan setiap server saat dimulai:

       ```bash
       kubectl -n cma-server logs -l anthropic.com/role=server --tail=-1 | grep 'file store'
       ```
  </Tab>

  <Tab title="Docker Compose">
    Siapkan terminal tempat Anda menjalankan perintah Compose:

    * Jalankan `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`. Jika tidak, Compose akan meneruskan nilai-nilai variabel tersebut ke server Anda, yang menggunakannya untuk panggilan model.
    * Jika stack Anda menggunakan file Compose tambahan, cantumkan setiap file dalam `COMPOSE_FILE`, termasuk `docker-compose.yml` dan `docker-compose.override.yml` jika ada. Misalnya, jalankan `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`.
    * Jika stack Anda memiliki nama proyek kustom, ekspor nama tersebut sebagai `COMPOSE_PROJECT_NAME`.

    Untuk menyimpan file dalam volume `files` milik stack, ikuti langkah-langkah berikut:

    1. Pastikan host memiliki memori cadangan sebesar 1 GiB.

    2. Tambahkan pengaturan ini ke `compose.config.yaml`:

       ```yaml
       files:
         store: {backend: directory, directory: {path: /srv/files}}
       ```

    3. Hentikan klien Anda. Dari terminal terpisah, pastikan tidak ada sesi yang berstatus `running`. Kemudian, tunggu 1 menit lebih lama dari `CMA_SANDBOX_MAX_IDLE` agar sandbox yang idle menyimpan file memory store mereka. Jika Anda belum menyetel variabel tersebut, tunggu 2 menit.

    4. Di terminal Compose Anda, mulai ulang server dan layanan sandbox:

       ```bash
       docker compose stop sandbox
       docker compose up -d --force-recreate cma-server sandbox
       ```

    5. Cetak hasil pengujian penyimpanan yang dijalankan server Anda saat dimulai:

       ```bash
       docker compose logs cma-server | grep 'file store'
       ```

    6. Pastikan `docker compose logs sandbox` menampilkan `sessions get their files under /mnt/session`.

    Setelah kedua pemeriksaan lolos, jalankan kembali klien Anda. Ulangi langkah 3–6 setiap kali Anda mengubah `files.store`. Menjalankan `docker compose down -v` akan menghapus volume `files` beserta setiap file di dalamnya.
  </Tab>
</Tabs>

Jika penyimpanan sudah siap, log menampilkan `the file store works: the server wrote, read and deleted an object`. Jika log menampilkan `the file store failed its check`, field `error` pada baris tersebut memberikan penyebabnya. Jika tidak ada satu pun baris tersebut yang muncul, [baca log](https://platform.claude.com/docs/id/managed-agents/self-hosted/troubleshooting#read-the-logs) untuk memastikan server Anda telah dimulai.

## Mengaktifkan penyalinan di Kubernetes

Jika sandbox Anda berjalan di Kubernetes, setiap pod sandbox memerlukan container tambahan untuk menyalin file masuk dan keluar. Container tersebut menambahkan 0,5 CPU dan memori 128 MiB ke batas pod.

<Warning>
  Sebelum Anda mengaktifkan penyalinan, build setiap image sandbox, termasuk image milik Anda sendiri, dengan skrip dan versi `ant` dalam arsip rilis Anda. Dengan image yang lebih lama, pod sandbox baru tidak dapat menjalankan sesi apa pun.
</Warning>

Untuk menambahkan container, ikuti langkah-langkah berikut di direktori teratas arsip untuk rilis yang sedang Anda jalankan:

<Steps>
  <Step title="Setel variabel build">
    Setel `$REGISTRY`, `$TAG`, dan `$PLATFORM` seperti yang Anda lakukan untuk [mem-build image lainnya](https://platform.claude.com/docs/id/managed-agents/self-hosted/kubernetes#build-and-push-the-images).
  </Step>

  <Step title="Build image">
    Build dan push image container tersebut:

    ```bash
    docker buildx build --platform "$PLATFORM" -f kubernetes/filesync/Dockerfile -t "$REGISTRY/cma-filesync:$TAG" --push .
    ```
  </Step>

  <Step title="Aktifkan penyalinan di file values">
    Di file values sandbox setiap environment, setel `sandbox.files.enabled` ke `true`. Setel `sandbox.workspace.size` cukup tinggi untuk menampung file yang dilampirkan, output, dan direktori kerja sebuah sesi.
  </Step>

  <Step title="Upgrade chart sandbox">
    Untuk setiap environment, jalankan perintah ini dengan nama rilis Helm, namespace, file values, dan opsi `--set` apa pun miliknya:

    ```bash
    helm upgrade cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
    ```
  </Step>
</Steps>

Sesi yang sudah memiliki sandbox tidak mendapatkan penyalinan, jadi mulai sesi baru untuk menggunakannya. Pada setiap upgrade, build image tersebut lagi dari arsip baru, karena pod sandbox tidak dapat dimulai tanpanya.

## Mengunggah file

Klien [mengunggah file](https://platform.claude.com/docs/id/managed-agents/files#uploading-files) seperti yang mereka lakukan pada layanan yang di-host dan menambahkan beta `self-hosted-files-2026-12-09`. Server Anda mengembalikan error `400` jika sebuah permintaan mengunggah, mencantumkan, membaca, mengunduh, atau menggunakan file tanpa beta tersebut.

Kirim beta tersebut hanya ke server Anda, karena layanan yang di-host menolaknya. Cara Anda mengirimnya bergantung pada klien:

* **cURL:** Tambahkan ke header `anthropic-beta`.
* **SDK:** Teruskan bersama setiap panggilan alih-alih menyetelnya sekali pada klien. Panggilan sesi menambahkan beta Managed Agents untuk Anda.
* **CLI `ant`:** Teruskan dengan `--beta`. Pada perintah sesi, teruskan juga `--beta managed-agents-2026-04-01`.

## Mengunduh file agen

<Note>
  Event file seperti `session.files_synced` berstatus pratinjau dan dapat berubah. Event tersebut memerlukan beta `self-hosted-files-2026-12-09` di header `anthropic-beta`.
</Note>

Sebuah sesi dapat menjadi idle sebelum server Anda menyimpan output-nya, dan menghapus sesi akan menghapus output tersebut. Untuk mengunduh semuanya, [arahkan klien Anda ke server Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api#point-your-client-at-your-server) dan ikuti langkah-langkah berikut setelah giliran agen berakhir:

<Steps>
  <Step title="Tunggu output tersinkronisasi">
    Server Anda mengirimkan event `session.files_synced` ketika selesai menyalin output sebuah giliran. Ulangi permintaan ini hingga mengembalikan event tersebut alih-alih hasil alat terakhir. Setel batas waktu, misalnya 5 menit, karena event tersebut tidak akan tiba jika giliran tidak mengubah output apa pun.

    <CodeGroup>
      ```bash cURL
      # Ulangi hingga type event adalah session.files_synced, hingga maksimal 5 menit
      curl -sS --fail-with-body -G "$ANTHROPIC_BASE_URL/v1/sessions/sesn_local_011CZkZAtmR3yMPDzynEDxu7/events" \
        -H "x-api-key: $ANTHROPIC_API_KEY" \
        -H "anthropic-version: 2026-10-21" \
        -H "anthropic-beta: managed-agents-2026-04-01,self-hosted-files-2026-12-09" \
        -d "types[]=user.tool_result" \
        -d "types[]=session.files_synced" \
        -d "order=desc" \
        -d "limit=1"
      ```

      ```bash CLI
      # Ulangi hingga tipe event adalah session.files_synced, maksimal selama 5 menit
      ant beta:sessions:events list --session-id sesn_local_011CZkZAtmR3yMPDzynEDxu7 \
        --type user.tool_result --type session.files_synced \
        --order desc --max-items 1 \
        --beta managed-agents-2026-04-01 \
        --beta self-hosted-files-2026-12-09
      ```

      ```python Python
      client = Anthropic()
      session_id = os.environ["SESSION_ID"]
      betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"]
      # SDK tidak memiliki tipe untuk session.files_synced
      event_types: list = ["user.tool_result", "session.files_synced"]

      # Periksa setiap 5 detik hingga maksimal 5 menit
      for _ in range(60):
          events = client.beta.sessions.events.list(
              session_id, types=event_types, order="desc", limit=1, betas=betas
          )
          if events.data and events.data[0].type == "session.files_synced":
              print("Files synced")
              break
          time.sleep(5)
      ```

      ```typescript TypeScript
      const client = new Anthropic();
      const sessionId = process.env.SESSION_ID!;
      const betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"];
      // SDK tidak memiliki tipe untuk session.files_synced
      const filesSynced =
        "session.files_synced" as Anthropic.Beta.Sessions.BetaManagedAgentsSessionEventType;

      // Periksa setiap 5 detik hingga maksimal 5 menit
      for (let attempt = 0; attempt < 60; attempt++) {
        const events = await client.beta.sessions.events.list(sessionId, {
          types: ["user.tool_result", filesSynced],
          order: "desc",
          limit: 1,
          betas
        });
        if (events.data[0]?.type === filesSynced) {
          console.log("Files synced");
          break;
        }
        await new Promise((resolve) => setTimeout(resolve, 5000));
      }
      ```

      ```csharp C#
      AnthropicClient client = new();
      var sessionId = Environment.GetEnvironmentVariable("SESSION_ID")!;
      string[] betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"];

      // Periksa setiap 5 detik hingga maksimal 5 menit
      for (var attempt = 0; attempt < 60; attempt++)
      {
          var events = await client.Beta.Sessions.Events.List(sessionId, new()
          {
              Types = ["user.tool_result", "session.files_synced"],
              Order = "desc",
              Limit = 1,
              Betas = [.. betas],
          });
          if (events.Items is [var latest] && latest.Type.Raw() == "session.files_synced")
          {
              Console.WriteLine("Files synced");
              break;
          }
          await Task.Delay(TimeSpan.FromSeconds(5));
      }
      ```

      ```go Go
      client := anthropic.NewClient()
      ctx := context.Background()
      sessionID := os.Getenv("SESSION_ID")
      betas := []anthropic.AnthropicBeta{"managed-agents-2026-04-01", "self-hosted-files-2026-12-09"}

      // Periksa setiap 5 detik hingga maksimal 5 menit
      for range 60 {
      	events, err := client.Beta.Sessions.Events.List(ctx, sessionID, anthropic.BetaSessionEventListParams{
      		Types: []anthropic.BetaManagedAgentsSessionEventType{"user.tool_result", "session.files_synced"},
      		Order: anthropic.BetaSessionEventListParamsOrderDesc,
      		Limit: anthropic.Int(1),
      		Betas: betas,
      	})
      	if err != nil {
      		panic(err)
      	}
      	if len(events.Data) > 0 && events.Data[0].Type == "session.files_synced" {
      		fmt.Println("Files synced")
      		break
      	}
      	time.Sleep(5 * time.Second)
      }
      ```

      ```java Java
      import com.anthropic.models.beta.AnthropicBeta;
      import com.anthropic.models.beta.sessions.events.BetaManagedAgentsSessionEventType;
      import com.anthropic.models.beta.sessions.events.EventListParams;

      void main() throws Exception {
          AnthropicClient client = AnthropicOkHttpClient.fromEnv();
          var sessionId = System.getenv("SESSION_ID");
          var betas = List.of(
              AnthropicBeta.of("managed-agents-2026-04-01"),
              AnthropicBeta.of("self-hosted-files-2026-12-09")
          );

          // Periksa setiap 5 detik hingga maksimal 5 menit
          for (var attempt = 0; attempt < 60; attempt++) {
              var events = client.beta().sessions().events().list(sessionId, EventListParams.builder()
                  .addType(BetaManagedAgentsSessionEventType.USER_TOOL_RESULT)
                  .addType(BetaManagedAgentsSessionEventType.of("session.files_synced"))
                  .order(EventListParams.Order.DESC)
                  .limit(1)
                  .betas(betas)
                  .build()).data();
              if (!events.isEmpty() && events.getFirst().type().asString().equals("session.files_synced")) {
                  IO.println("Files synced");
                  break;
              }
              Thread.sleep(Duration.ofSeconds(5));
          }
      }
      ```

      ```php PHP
      $client = new Client();
      $sessionId = (string) getenv('SESSION_ID');
      $betas = ['managed-agents-2026-04-01', 'self-hosted-files-2026-12-09'];

      // Periksa setiap 5 detik hingga maksimal 5 menit
      for ($attempt = 0; $attempt < 60; $attempt++) {
          $events = $client->beta->sessions->events->list(
              $sessionId,
              types: ['user.tool_result', 'session.files_synced'],
              order: 'desc',
              limit: 1,
              betas: $betas,
          )->getItems();
          if ($events && $events[0]->type === 'session.files_synced') {
              echo "Files synced\n";
              break;
          }
          sleep(5);
      }
      ```

      ```ruby Ruby
      client = Anthropic::Client.new
      session_id = ENV.fetch("SESSION_ID")
      betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"]

      # Periksa setiap 5 detik hingga maksimal 5 menit
      60.times do
        events = client.beta.sessions.events.list(
          session_id,
          types: ["user.tool_result", "session.files_synced"],
          order: :desc,
          limit: 1,
          betas:
        )
        # SDK tidak memiliki tipe untuk session.files_synced
        if events.data.first&.type.to_s == "session.files_synced"
          puts "Files synced"
          break
        end
        sleep 5
      end
      ```

      ```rust Rust
      use anthropic::types::beta::sessions::{
          BetaManagedAgentsListOrder,
          events::{BetaManagedAgentsSessionEventType, EventListParams},
      };

      let client = anthropic::Client::from_env()?;
      let session_id = std::env::var("SESSION_ID")?;
      let betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"];

      // Periksa setiap 5 detik hingga maksimal 5 menit
      for _ in 0..60 {
          let params = EventListParams::new(&session_id)
              .types([
                  BetaManagedAgentsSessionEventType::UserToolResult,
                  BetaManagedAgentsSessionEventType::from_raw("session.files_synced"),
              ])
              .order(BetaManagedAgentsListOrder::Desc)
              .limit(1)
              .betas(betas);
          let events = client.beta().sessions().events().list(params).await?;
          if let Some(event) = events.data.first()
              && event.kind() == "session.files_synced"
          {
              println!("Files synced");
              break;
          }
          tokio::time::sleep(Duration::from_secs(5)).await;
      }
      ```
    </CodeGroup>
  </Step>

  <Step title="Periksa error">
    [Cantumkan event sesi](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#list-past-events) dengan dua beta yang sama dan tipe `session.error`. Event ini melaporkan output apa pun yang tidak dapat disimpan oleh server Anda.
  </Step>

  <Step title="Cantumkan dan unduh file">
    Daftar tersebut juga mencakup unggahan Anda sendiri, yang tidak dapat Anda unduh. Nama file dapat berulang, jadi simpan setiap output berdasarkan ID-nya:

    <CodeGroup>
      ```bash cURL
      # Tampilkan daftar file sesi. Jika next_page tidak null, ulangi dengan &page=<next_page>
      curl -sS --fail-with-body "$ANTHROPIC_BASE_URL/v1/files?scope_id=sesn_local_011CZkZAtmR3yMPDzynEDxu7" \
        -H "x-api-key: $ANTHROPIC_API_KEY" \
        -H "anthropic-version: 2026-10-21" \
        -H "anthropic-beta: managed-agents-2026-04-01,self-hosted-files-2026-12-09"

      # Ulangi untuk setiap file yang dapat diunduh, dengan ID-nya
      curl -fsS "$ANTHROPIC_BASE_URL/v1/files/file_local_011CfRCGw1uK5pYh3mVb8TqD/content" \
        -H "x-api-key: $ANTHROPIC_API_KEY" \
        -H "anthropic-version: 2026-10-21" \
        -H "anthropic-beta: managed-agents-2026-04-01,self-hosted-files-2026-12-09" \
        -o file_local_011CfRCGw1uK5pYh3mVb8TqD
      ```

      ```bash CLI
      # Daftar file dalam sesi
      ant beta:files list --scope-id sesn_local_011CZkZAtmR3yMPDzynEDxu7 \
        --beta managed-agents-2026-04-01 \
        --beta self-hosted-files-2026-12-09

      # Ulangi untuk setiap file yang dapat diunduh, beserta ID-nya
      ant beta:files download --file-id file_local_011CfRCGw1uK5pYh3mVb8TqD \
        --output file_local_011CfRCGw1uK5pYh3mVb8TqD \
        --beta managed-agents-2026-04-01 \
        --beta self-hosted-files-2026-12-09
      ```

      ```python Python
      client = Anthropic()
      session_id = os.environ["SESSION_ID"]
      betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"]

      for file in client.beta.files.list(scope_id=session_id, betas=betas):
          if file.downloadable:
              with client.beta.files.with_streaming_response.download(
                  file.id, betas=betas
              ) as content:
                  content.stream_to_file(file.id)
              print(f"Saved {file.filename} as {file.id}")
      ```

      ```typescript TypeScript
      import { writeFile } from "node:fs/promises";

      const client = new Anthropic();
      const sessionId = process.env.SESSION_ID!;
      const betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"];

      for await (const file of client.beta.files.list({ scope_id: sessionId, betas })) {
        if (file.downloadable) {
          const content = await client.beta.files.download(file.id, { betas });
          await writeFile(file.id, content.body!);
          console.log(`Saved ${file.filename} as ${file.id}`);
        }
      }
      ```

      ```csharp C#
      AnthropicClient client = new();
      var sessionId = Environment.GetEnvironmentVariable("SESSION_ID")!;
      string[] betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"];

      var files = await client.Beta.Files.List(new() { ScopeID = sessionId, Betas = [.. betas] });
      await foreach (var file in files.Paginate())
      {
          if (file.Downloadable is true)
          {
              using var content = await client.Beta.Files.Download(file.ID, new() { Betas = [.. betas] });
              await using var output = File.Create(file.ID);
              await (await content.ReadAsStream()).CopyToAsync(output);
              Console.WriteLine($"Saved {file.Filename} as {file.ID}");
          }
      }
      ```

      ```go Go
      client := anthropic.NewClient()
      ctx := context.Background()
      sessionID := os.Getenv("SESSION_ID")
      betas := []anthropic.AnthropicBeta{"managed-agents-2026-04-01", "self-hosted-files-2026-12-09"}

      files := client.Beta.Files.ListAutoPaging(ctx, anthropic.BetaFileListParams{
      	ScopeID: anthropic.String(sessionID),
      	Betas:   betas,
      })
      for file := range files.All() {
      	if !file.Downloadable {
      		continue
      	}
      	resp, err := client.Beta.Files.Download(ctx, file.ID, anthropic.BetaFileDownloadParams{Betas: betas})
      	if err != nil {
      		panic(err)
      	}
      	out, err := os.Create(file.ID)
      	if err != nil {
      		panic(err)
      	}
      	if _, err := io.Copy(out, resp.Body); err != nil {
      		panic(err)
      	}
      	resp.Body.Close()
      	out.Close()
      	fmt.Printf("Saved %s as %s\n", file.Filename, file.ID)
      }
      if err := files.Err(); err != nil {
      	panic(err)
      }
      ```

      ```java Java
      import com.anthropic.models.beta.AnthropicBeta;
      import com.anthropic.models.beta.files.FileDownloadParams;
      import com.anthropic.models.beta.files.FileListParams;

      void main() throws Exception {
          AnthropicClient client = AnthropicOkHttpClient.fromEnv();
          var sessionId = System.getenv("SESSION_ID");
          var betas = List.of(
              AnthropicBeta.of("managed-agents-2026-04-01"),
              AnthropicBeta.of("self-hosted-files-2026-12-09")
          );

          var files = client.beta().files().list(FileListParams.builder()
              .scopeId(sessionId)
              .betas(betas)
              .build());
          for (var file : files.autoPager()) {
              if (file.downloadable().orElse(false)) {
                  var params = FileDownloadParams.builder()
                      .betas(betas)
                      .build();
                  try (var content = client.beta().files().download(file.id(), params)) {
                      Files.copy(content.body(), Path.of(file.id()), StandardCopyOption.REPLACE_EXISTING);
                  }
                  IO.println("Saved " + file.filename() + " as " + file.id());
              }
          }
      }
      ```

      ```php PHP
      $client = new Client();
      $sessionId = (string) getenv('SESSION_ID');
      $betas = ['managed-agents-2026-04-01', 'self-hosted-files-2026-12-09'];

      $files = $client->beta->files->list(scopeID: $sessionId, betas: $betas);
      foreach ($files->pagingEachItem() as $file) {
          if ($file->downloadable) {
              $content = $client->beta->files->download($file->id, betas: $betas);
              file_put_contents($file->id, $content);
              echo "Saved {$file->filename} as {$file->id}\n";
          }
      }
      ```

      ```ruby Ruby
      client = Anthropic::Client.new
      session_id = ENV.fetch("SESSION_ID")
      betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"]

      client.beta.files.list(scope_id: session_id, betas:).auto_paging_each do |file|
        if file.downloadable
          content = client.beta.files.download(file.id, betas:)
          IO.copy_stream(content, file.id)
          puts "Saved #{file.filename} as #{file.id}"
        end
      end
      ```

      ```rust Rust
      use anthropic::types::beta::files::{FileDownloadParams, FileListParams};

      let client = anthropic::Client::from_env()?;
      let session_id = std::env::var("SESSION_ID")?;
      let betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"];

      let params = FileListParams::new().scope_id(&session_id).betas(betas);
      let mut files = client.beta().files().list(params).auto_pager();
      while let Some(file) = files.try_next().await? {
          if file.downloadable == Some(true) {
              let params = FileDownloadParams::new(&file.id).betas(betas);
              let content = client.beta().files().download(params).await?;
              content.save_to(&file.id).await?;
              println!("Saved {} as {}", file.filename, file.id);
          }
      }
      ```
    </CodeGroup>
  </Step>
</Steps>

Jika penantian mencapai batas waktunya, server Anda mungkin masih menyalin output. Pastikan Anda memiliki setiap file sebelum menghapus sesi.

## Pertimbangan

* **Jika Anda menggunakan bucket di Docker Compose, bucket memerlukan kredensialnya sendiri:** [Berikan kredensial kepada server](https://platform.claude.com/docs/id/managed-agents/self-hosted/configuration-reference#pass-a-credential-to-the-compose-stack) alih-alih menggunakan peran cloud milik host. Kode dalam sesi dapat mengambil peran tersebut dan menjangkau setiap file.
* **Akses bergantung pada peran:** Administrator dan kunci API server menjangkau setiap file. Orang dengan peran `developer` atau `user` hanya menjangkau unggahan mereka sendiri dan file dari sesi yang dapat mereka baca. Jika Anda menggunakan [layanan otorisasi milik Anda sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted/upgrade/special-cases#authorization-service), layanan tersebut memerlukan aturan untuk tindakan `file:`, seperti `file:get` dan `file:attach`.
* **File tetap berada di penyimpanan pertamanya:** Jika Anda mengganti penyimpanan, pertahankan penyimpanan sebelumnya. Server Anda masih dapat membaca bucket sebelumnya yang dapat diaksesnya. File dalam direktori sebelumnya mengembalikan error `500` hingga Anda menggantinya kembali.
* **Proxy harus mengizinkan unggahan yang besar dan lambat:** Untuk `POST /v1/files`, izinkan body sebesar 500 MB dan permintaan selama 50 menit. Nonaktifkan buffering dan setel idle timeout lebih lama dari 10 menit.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Memanggil API pada server yang di-host sendiri" icon="code" href="https://platform.claude.com/docs/id/managed-agents/self-hosted/call-the-api">
    Mulai sesi dan kirimkan pesan kepadanya.
  </Card>
</CardGroup>
