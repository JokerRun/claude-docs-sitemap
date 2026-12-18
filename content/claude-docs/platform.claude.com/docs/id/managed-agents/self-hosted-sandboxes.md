---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 0aa12e311a10edb6e01222816aa712f6133c665dfef115ff4fa2671e1a38ed76
---

---
title: Sandbox yang di-host sendiri
url: https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes
description: Jalankan sesi Claude Managed Agents di sandbox yang di-host sendiri, sehingga eksekusi alat, file, dan lalu lintas jaringan keluar tetap berada di infrastruktur Anda sendiri.
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
  zdr:
    eligibility: not-eligible
    note: Tidak memiliki kelayakan ZDR, kecuali untuk Managed Agents yang di-host sendiri di bawah Legacy ZDR. Sesi adalah sumber daya stateful; transkrip tetap tersimpan hingga Anda menghapusnya.
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-mythos-preview
    - claude-opus-5-5
    - claude-opus-5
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
    Claude API: beta
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed):
      availability: beta
      note: Anda menulis worker Anda sendiri, yang memanggil endpoint Environments Work.
---

“Self-hosted sandboxes” (sandbox yang di-host sendiri) memindahkan eksekusi alat agen dari sandbox cloud yang dikelola Anthropic ke infrastruktur yang Anda kendalikan, sementara Anthropic tetap menjalankan agen. Untuk mempelajari apa artinya dan memutuskan apakah ini cocok untuk agen Anda, lihat [Memilih lingkungan agen](https://platform.claude.com/docs/id/managed-agents/choosing-an-environment).

Untuk menjalankan seluruh layanan Managed Agents di infrastruktur Anda sendiri, bukan hanya sandbox-nya, lihat [Claude Managed Agents yang di-host sendiri](https://platform.claude.com/docs/id/managed-agents/self-hosted).

## Cara kerjanya

Lingkungan `self_hosted` berfungsi sebagai antrean kerja. Anda menjalankan **environment worker** (worker lingkungan), yaitu proses di infrastruktur Anda sendiri yang melayani antrean tersebut:

1. Anda membuat [sesi](https://platform.claude.com/docs/id/managed-agents/sessions) yang menargetkan lingkungan tersebut. Anthropic memasukkan sesi ke antrean sebagai item pekerjaan.
2. Worker Anda mengklaim item pekerjaan dan mengunduh [skill](https://platform.claude.com/docs/id/managed-agents/skills) milik agen serta [memory store](https://platform.claude.com/docs/id/managed-agents/memory) milik sesi.
3. Claude berjalan di sisi Anthropic dan meminta pemanggilan alat. Worker Anda menjalankan setiap pemanggilan secara lokal dan mengirimkan hasilnya kembali.

Input dan output alat tetap mengalir ke Managed Agents di sisi Anthropic, sehingga model dapat menerima hasil dan menentukan apa yang harus dilakukan selanjutnya. Anthropic menyimpan skill dan memory store. Sandbox Anda menyimpan salinannya untuk sesi tersebut. Untuk mengetahui di mana setiap bagian sesi berjalan, lihat [Apa yang dapat dan tidak dapat dilakukan oleh sandbox](https://platform.claude.com/docs/id/managed-agents/secure-deployment-risks#what-the-sandbox-can-and-cannot-do).

Sandbox yang di-host sendiri mendukung setiap model Claude yang tersedia di Managed Agents. Anda mengonfigurasi model pada agen, bukan pada lingkungan.

CLI `ant` serta SDK Python, TypeScript, dan Go menyertakan worker siap pakai. Penyedia sandbox seperti Cloudflare, Daytona, dan Modal juga menerbitkan [panduan platform](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes#platform-guides) mereka sendiri.

## Mulai cepat

Panduan mulai cepat ini menjalankan satu worker yang selalu aktif dengan CLI `ant`, mengirimkan sebuah sesi kepadanya, dan memastikan bahwa pemanggilan alat agen berjalan di host Anda.

### Prasyarat

Langkah-langkah ini menggunakan Claude API dan worker `ant`. Untuk mengetahui apa yang berubah di platform cloud, lihat [Autentikasi worker di platform cloud](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes#worker-authentication-on-cloud-platforms).

* **Sebuah agen:** Jika Anda belum memilikinya, selesaikan [Memulai dengan Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/quickstart) terlebih dahulu dan catat ID agen tersebut.
* **Host Linux atau macOS:** Host memerlukan `/bin/bash` tepat di path tersebut. Worker hanya memerlukan HTTPS keluar.
* **Kunci API Claude:** Anda menggunakannya dari mesin Anda sendiri untuk membuat sesi dan membaca statistik antrean. Jauhkan kunci ini dari host worker, tempat panggilan alat agen dapat membacanya.
* **CLI `ant` atau SDK di mesin Anda sendiri:** Langkah statistik dan sesi dalam quickstart ini dijalankan di sana, bukan di host worker. Instal CLI dengan cara yang sama seperti Anda menginstalnya di host worker pada [Jalankan sesi pertama Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes#run-your-first-session), atau instal SDK seperti yang dijelaskan di [SDK, CLI, dan library](https://platform.claude.com/docs/id/cli-sdks-libraries/overview).

<Note>
  Di macOS, alat bash milik worker menjalankan Bash 3.2 bawaan sistem di `/bin/bash`, meskipun Anda menginstal Bash yang lebih baru dengan Homebrew. Untuk menggunakan memory store di macOS, terlebih dahulu [siapkan host macOS](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-memory#prepare-a-macos-host).
</Note>

### Jalankan sesi pertama Anda

<Steps>
  <Step title="Buat lingkungan self-hosted">
    Di Claude Console, buka halaman [Lingkungan](https://platform.claude.com/environments) (`platform.claude.com/environments`), klik **Buat lingkungan**, lalu di bawah **Hosting** pilih **Dihosting sendiri**.

    Atau melalui API:

    <CodeGroup defaultLanguage="CLI">
      ```bash cURL
      curl -sS --fail-with-body https://api.anthropic.com/v1/environments \
        -H "x-api-key: $ANTHROPIC_API_KEY" \
        -H "anthropic-version: 2026-10-21" \
        -H "anthropic-beta: managed-agents-2026-04-01" \
        -H "content-type: application/json" \
        -d '{
          "name": "self-hosted",
          "config": {"type": "self_hosted"}
        }'
      ```

      <CodeGroupItem>
        ```bash CLI
        ant apply environment.yaml
        ```

        <File filename="environment.yaml">
          ```yaml
          # yaml-language-server: $schema=https://platform.claude.com/schemas/ant/beta/environment.json
          name: self-hosted
          config:
            type: self_hosted
          ```
        </File>
      </CodeGroupItem>

      ```python Python
      client = anthropic.Anthropic()

      environment = client.beta.environments.create(
          name="self-hosted", config={"type": "self_hosted"}
      )
      print(environment.id)
      ```

      ```typescript TypeScript
      const client = new Anthropic();

      const environment = await client.beta.environments.create({
        name: "self-hosted",
        config: { type: "self_hosted" }
      });
      console.log(environment.id);
      ```

      ```csharp C#
      using Anthropic.Models.Beta.Environments;

      var client = new AnthropicClient();

      var environment = await client.Beta.Environments.Create(
          new EnvironmentCreateParams
          {
              Name = "self-hosted",
              Config = new BetaSelfHostedConfigParams(),
          }
      );
      Console.WriteLine(environment.ID);
      ```

      ```go Go
      client := anthropic.NewClient()

      environment, err := client.Beta.Environments.New(context.Background(), anthropic.BetaEnvironmentNewParams{
      	Name: "self-hosted",
      	Config: anthropic.BetaEnvironmentNewParamsConfigUnion{
      		OfSelfHosted: &anthropic.BetaSelfHostedConfigParams{},
      	},
      })
      if err != nil {
      	panic(err)
      }
      fmt.Println(environment.ID)
      ```

      ```java Java
      import com.anthropic.models.beta.environments.BetaSelfHostedConfigParams;
      import com.anthropic.models.beta.environments.EnvironmentCreateParams;

      void main() {
          var client = AnthropicOkHttpClient.fromEnv();

          var environment = client.beta().environments().create(
              EnvironmentCreateParams.builder()
                  .name("self-hosted")
                  .config(BetaSelfHostedConfigParams.builder().build())
                  .build()
          );
          IO.println(environment.id());
      }
      ```

      ```php PHP
      $client = new Client();

      $environment = $client->beta->environments->create(
          name: 'self-hosted',
          config: ['type' => 'self_hosted'],
      );
      echo $environment->id, PHP_EOL;
      ```

      ```ruby Ruby
      client = Anthropic::Client.new

      environment = client.beta.environments.create(
        name: "self-hosted",
        config: {type: :self_hosted}
      )
      puts environment.id
      ```

      ```rust Rust
      use anthropic::{
          Client,
          types::beta::environments::{BetaSelfHostedConfigParams, EnvironmentCreateParams},
      };

      #[tokio::main]
      async fn main() -> anthropic::Result<()> {
          let client = Client::from_env()?;

          let config = BetaSelfHostedConfigParams::new();
          let params = EnvironmentCreateParams::new("self-hosted").config(config);
          let environment = client.beta().environments().create(params).await?;
          println!("{}", environment.id);
          Ok(())
      }
      ```

      ```hcl Terraform
      resource "anthropic_beta_environment" "self_hosted" {
        name = "self-hosted"
        config = {
          self_hosted = {}
        }
      }
      ```
    </CodeGroup>
  </Step>

  <Step title="Buat kunci lingkungan">
    Di Console, buka lingkungan tersebut dan klik **Buat kunci lingkungan**. Kunci lingkungan mengautentikasi worker ke antreannya. Anda hanya dapat membuatnya di Console, bahkan untuk lingkungan yang Anda buat melalui API.

    Ekspor ID lingkungan dan kunci di host worker:

    ```bash
    export ANTHROPIC_ENVIRONMENT_KEY="sk-ant-oat01-..."
    export ANTHROPIC_ENVIRONMENT_ID="env_..."
    ```
  </Step>

  <Step title="Instal CLI ant">
    Jalankan ini di host worker.

    <Tabs noDeepLinks>
      <Tab title="Homebrew (macOS)">
        ```bash
        brew install anthropics/tap/ant
        ```
      </Tab>

      <Tab title="curl (Linux/WSL)">
        Untuk lingkungan Linux, unduh biner rilis secara langsung.

        ```bash
        VERSION=2.21.0
        OS=$(uname -s | tr '[:upper:]' '[:lower:]')
        case $(uname -m) in
          x86_64) ARCH=amd64 ;;
          aarch64) ARCH=arm64 ;;
        esac
        curl -fsSL "https://github.com/anthropics/anthropic-cli/releases/download/v${VERSION}/ant_${VERSION}_${OS}_${ARCH}.tar.gz" \
          | sudo tar -xz -C /usr/local/bin ant
        ```

        Anda dapat menemukan semua rilis di [halaman rilis GitHub](https://github.com/anthropics/anthropic-cli/releases).
      </Tab>

      <Tab title="go install">
        Anda juga dapat menginstal CLI dari kode sumber menggunakan `go install`, yang memerlukan Go 1.26.11 atau yang lebih baru.

        ```bash
        go install github.com/anthropics/anthropic-cli/v2/cmd/ant@latest
        ```

        `go install` menempatkan biner di `$(go env GOPATH)/bin`. Tambahkan direktori tersebut ke `PATH` Anda jika belum ada:

        ```bash
        export PATH="$PATH:$(go env GOPATH)/bin"
        ```
      </Tab>
    </Tabs>

    Di Windows, Anda dapat menginstal CLI di dalam [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/windows/wsl/install) dengan langkah-langkah Linux. Jika Anda masuk melalui CLI di dalam WSL, jalankan juga kode Anda di sana agar kode tersebut dapat menemukan sesi masuk Anda.

    Periksa instalasinya:

    ```bash
    ant --version
    ```
  </Step>

  <Step title="Mulai worker">
    Buat direktori kerja, lalu mulai worker dengan `--workdir` diatur ke direktori tersebut. Tanpa flag ini, worker menggunakan direktori saat ini.

    <Tabs>
      <Tab title="Linux">
        Gunakan `/workspace`, tempat sandbox cloud Anthropic menyimpan skill dan repositori.

        ```bash
        sudo mkdir -p /workspace && sudo chown "$USER" /workspace
        ant beta:worker poll --workdir /workspace
        ```
      </Tab>

      <Tab title="macOS">
        Volume root bersifat read-only, sehingga `mkdir` tidak dapat membuat `/workspace`. Gunakan direktori di dalam direktori home Anda sebagai gantinya. Jika agen menggunakan skill, tambahkan path lengkap direktori ini (`echo ~/workspace` menampilkannya) ke prompt sistem agen, seperti yang dijelaskan di [Sistem file sandbox](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-reference#sandbox-filesystem).

        ```bash
        mkdir -p ~/workspace
        ant beta:worker poll --workdir ~/workspace
        ```
      </Tab>
    </Tabs>

    Worker membaca dua variabel yang Anda ekspor dan melakukan polling hingga Anda menghentikannya.
  </Step>

  <Step title="Verifikasi bahwa worker terhubung">
    Di mesin Anda sendiri, atur `ANTHROPIC_API_KEY` ke kunci API Claude Anda (bukan kunci lingkungan) dan `ANTHROPIC_ENVIRONMENT_ID` (python, ruby, rust: `environment_id`; typescript, java, csharp: `environmentId`; go: `environmentID`; php: `$environmentId`) ke ID lingkungan. Pastikan bahwa `workers_polling` (java, php: `workersPolling`; csharp, go: `WorkersPolling`) bernilai setidaknya 1:

    <CodeGroup>
      ```bash cURL
      curl -sS --fail-with-body "https://api.anthropic.com/v1/environments/$ANTHROPIC_ENVIRONMENT_ID/work/stats" \
        -H "x-api-key: $ANTHROPIC_API_KEY" \
        -H "anthropic-version: 2026-10-21" \
        -H "anthropic-beta: managed-agents-2026-04-01"
      ```

      ```bash CLI
      ant beta:environments:work stats --environment-id "$ANTHROPIC_ENVIRONMENT_ID"
      ```

      ```python Python
      client = anthropic.Anthropic()

      stats = client.beta.environments.work.stats(environment_id)
      print(f"workers_polling={stats.workers_polling}")
      ```

      ```typescript TypeScript
      const client = new Anthropic();

      const stats = await client.beta.environments.work.stats(environmentId);

      console.log(`workers_polling=${stats.workers_polling}`);
      ```

      ```csharp C#
      var client = new AnthropicClient();

      var stats = await client.Beta.Environments.Work.Stats(environmentId);

      Console.WriteLine($"workers_polling={stats.WorkersPolling}");
      ```

      ```go Go
      client := anthropic.NewClient()

      stats, err := client.Beta.Environments.Work.Stats(
      	context.Background(),
      	environmentID,
      	anthropic.BetaEnvironmentWorkStatsParams{},
      )
      if err != nil {
      	panic(err)
      }

      fmt.Printf("workers_polling=%d\n", stats.WorkersPolling)
      ```

      ```java Java
      var client = AnthropicOkHttpClient.fromEnv();

      var stats = client.beta().environments().work().stats(environmentId);

      IO.println("workers_polling=" + stats.workersPolling().orElse(null));
      ```

      ```php PHP
      $client = new Client();

      $stats = $client->beta->environments->work->stats($environmentId);

      printf("workers_polling=%d\n", $stats->workersPolling);
      ```

      ```ruby Ruby
      client = Anthropic::Client.new

      stats = client.beta.environments.work.stats(environment_id)

      puts "workers_polling=#{stats.workers_polling}"
      ```

      ```rust Rust
      let client = anthropic::Client::from_env()?;

      let work = client.beta().environments().work();
      let stats = work.stats(environment_id).await?;

      println!("workers_polling={}", stats.workers_polling.unwrap_or(0));
      ```
    </CodeGroup>

    Jika `workers_polling` (java, php: `workersPolling`; csharp, go: `WorkersPolling`) tetap bernilai 0, lihat [Pemecahan masalah](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-operations#troubleshooting).
  </Step>

  <Step title="Mulai sesi">
    Atur `AGENT_ID` (python, ruby, rust: `agent_id`; typescript, java, csharp: `agentId`; go: `agentID`; php: `$agentId`) ke ID agen Anda. Buat sesi yang menargetkan lingkungan tersebut, lalu kirimkan sebuah tugas:

    <CodeGroup>
      ```bash cURL
      # Buat sesi
      curl -sS --fail-with-body https://api.anthropic.com/v1/sessions \
        -H "x-api-key: $ANTHROPIC_API_KEY" \
        -H "anthropic-version: 2026-10-21" \
        -H "anthropic-beta: managed-agents-2026-04-01" \
        -H "content-type: application/json" \
        -d '{
          "agent": "'"$AGENT_ID"'",
          "environment_id": "'"$ANTHROPIC_ENVIRONMENT_ID"'"
        }'

      # Kirim tugas ke sesi: SESSION_ID adalah ID dari respons pembuatan
      curl -sS --fail-with-body "https://api.anthropic.com/v1/sessions/$SESSION_ID/events" \
        -H "x-api-key: $ANTHROPIC_API_KEY" \
        -H "anthropic-version: 2026-10-21" \
        -H "anthropic-beta: managed-agents-2026-04-01" \
        -H "content-type: application/json" \
        -d '{
          "events": [
            {
              "type": "user.message",
              "content": [
                {
                  "type": "text",
                  "text": "Write the output of \"uname -a\" to hello.txt in your working directory."
                }
              ]
            }
          ]
        }'
      ```

      ```bash CLI
      # Buat sesi
      ant beta:sessions create \
        --agent "$AGENT_ID" \
        --environment-id "$ANTHROPIC_ENVIRONMENT_ID"

      # Kirim tugas ke sesi: SESSION_ID adalah ID dari respons pembuatan
      ant beta:sessions:events send --session-id "$SESSION_ID" <<'YAML'
      events:
        - type: user.message
          content:
            - type: text
              text: Write the output of "uname -a" to hello.txt in your working directory.
      YAML
      ```

      ```python Python
      session = client.beta.sessions.create(
          agent=agent_id,
          environment_id=environment_id,
      )

      client.beta.sessions.events.send(
          session.id,
          events=[
              {
                  "type": "user.message",
                  "content": [
                      {
                          "type": "text",
                          "text": 'Write the output of "uname -a" to hello.txt in your working directory.',
                      },
                  ],
              },
          ],
      )
      ```

      ```typescript TypeScript
      const session = await client.beta.sessions.create({
        agent: agentId,
        environment_id: environmentId
      });

      await client.beta.sessions.events.send(session.id, {
        events: [
          {
            type: "user.message",
            content: [
              {
                type: "text",
                text: 'Write the output of "uname -a" to hello.txt in your working directory.'
              }
            ]
          }
        ]
      });
      ```

      ```csharp C#
      var session = await client.Beta.Sessions.Create(new()
      {
          Agent = agentId,
          EnvironmentID = environmentId,
      });

      await client.Beta.Sessions.Events.Send(session.ID, new()
      {
          Events =
          [
              new BetaManagedAgentsUserMessageEventParams
              {
                  Content =
                  [
                      new BetaManagedAgentsTextBlock
                      {
                          Text = "Write the output of \"uname -a\" to hello.txt in your working directory.",
                      },
                  ],
              },
          ],
      });
      ```

      ```go Go
      session, err := client.Beta.Sessions.New(context.Background(), anthropic.BetaSessionNewParams{
      	Agent:         anthropic.BetaSessionNewParamsAgentUnion{OfString: anthropic.String(agentID)},
      	EnvironmentID: environmentID,
      })
      if err != nil {
      	panic(err)
      }

      _, err = client.Beta.Sessions.Events.Send(context.Background(), session.ID, anthropic.BetaSessionEventSendParams{
      	Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
      		OfUserMessage: &anthropic.BetaManagedAgentsUserMessageEventParams{
      			Content: []anthropic.BetaManagedAgentsUserMessageEventParamsContentUnion{{
      				OfText: &anthropic.BetaManagedAgentsTextBlockParam{
      					Text: "Write the output of \"uname -a\" to hello.txt in your working directory.",
      				},
      			}},
      		},
      	}},
      })
      if err != nil {
      	panic(err)
      }
      ```

      ```java Java
      var session = client.beta().sessions().create(SessionCreateParams.builder()
          .agent(agentId)
          .environmentId(environmentId)
          .build());

      client.beta().sessions().events().send(
          session.id(),
          EventSendParams.builder()
              .addEvent(BetaManagedAgentsUserMessageEventParams.builder()
                  .addTextContent("Write the output of \"uname -a\" to hello.txt in your working directory.")
                  .build())
              .build());
      ```

      ```php PHP
      $session = $client->beta->sessions->create(
          agent: $agentId,
          environmentID: $environmentId,
      );

      $client->beta->sessions->events->send(
          $session->id,
          events: [
              [
                  'type' => 'user.message',
                  'content' => [['type' => 'text', 'text' => 'Write the output of "uname -a" to hello.txt in your working directory.']],
              ],
          ],
      );
      ```

      ```ruby Ruby
      session = client.beta.sessions.create(
        agent: agent_id,
        environment_id: environment_id
      )

      client.beta.sessions.events.send_(
        session.id,
        events: [
          {
            type: :"user.message",
            content: [{type: :text, text: 'Write the output of "uname -a" to hello.txt in your working directory.'}]
          }
        ]
      )
      ```

      ```rust Rust
      let params = SessionCreateParams::builder()
          .agent(agent_id)
          .environment_id(environment_id)
          .build();
      let session = client.beta().sessions().create(params).await?;

      let task = r#"Write the output of "uname -a" to hello.txt in your working directory."#;
      let params = EventSendParams::builder()
          .session_id(&session.id)
          .add_event(BetaManagedAgentsEventParams::user_message(task))
          .build();
      client.beta().sessions().events().send(params).await?;
      ```
    </CodeGroup>

    Sesi menunggu di antrean lingkungan hingga sebuah worker mengklaimnya. Jika tidak ada worker yang terhubung, sesi tetap berada dalam antrean alih-alih gagal.
  </Step>

  <Step title="Pastikan alat dijalankan di host Anda">
    Di host worker, baca file yang ditulis oleh agen:

    <Tabs>
      <Tab title="Linux">
        ```bash
        cat /workspace/hello.txt
        ```
      </Tab>

      <Tab title="macOS">
        ```bash
        cat ~/workspace/hello.txt
        ```
      </Tab>
    </Tabs>

    File tersebut mendeskripsikan kernel host Anda sendiri, sehingga panggilan alat agen dijalankan di sana. Untuk mengikuti pekerjaan agen secara real time, lihat [Aliran event sesi](https://platform.claude.com/docs/id/managed-agents/events-and-streaming).
  </Step>
</Steps>

## Autentikasi worker di platform cloud

Jika Anda menggunakan Managed Agents melalui salah satu platform cloud berikut, worker Anda melakukan autentikasi dengan kredensial platform tersebut. Kunci lingkungan yang dibuat di Claude Console tidak berfungsi di sana. Panggilan yang Anda lakukan dari mesin Anda sendiri juga menggunakan kredensial platform, bukan kunci API Claude. Untuk mengetahui bagaimana panggilan tersebut berubah, lihat [Melakukan permintaan di Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests) atau [Membuat permintaan di Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#making-requests).

### Claude Platform on AWS

Di [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), worker melakukan autentikasi dengan AWS IAM (SigV4) atau [kunci API yang dibuat di AWS Console](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#api-key-authentication).

Lampirkan kebijakan terkelola [`AnthropicSelfHostedEnvironmentAccess`](https://platform.claude.com/docs/id/api/claude-platform-on-aws-iam-actions#managed-policies) ke principal IAM yang digunakan untuk menjalankan worker Anda. Principal tersebut juga memerlukan dua tindakan AWS Security Token Service (AWS STS): `sts:GetWebIdentityToken` dan `sts:TagGetWebIdentityToken`. Berikan keduanya dalam kebijakan Anda sendiri, seperti yang ditunjukkan di [Kebijakan IAM](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#iam-policies).

### Claude Models on Google Cloud (Anthropic managed)

Di [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), Anda menulis worker Anda sendiri alih-alih menjalankan worker siap pakai. Worker Anda memanggil [endpoint Environments Work](https://platform.claude.com/docs/id/api/beta/environments/work) secara langsung dan melakukan autentikasi dengan [kredensial Google Cloud](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#authentication).

Berikan `roles/claude.user` pada proyek kepada identitas Google Cloud milik worker. Peran tersebut mencakup setiap izin yang dibutuhkan worker. Untuk izin yang dibutuhkan setiap panggilan, lihat [Izin IAM untuk lingkungan](https://platform.claude.com/docs/id/api/claude-models-on-google-cloud-anthropic-managed-iam-permissions#environments). Jauhkan kredensial worker dari jangkauan panggilan alat, seperti yang dijelaskan di [Kredensial worker di platform cloud](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-security#worker-credentials-on-cloud-platforms).

Untuk mengikuti [Jalankan sesi pertama Anda](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes#run-your-first-session) dengan worker Anda sendiri, lakukan perubahan berikut:

* Lewati “Buat kunci lingkungan”, “Instal CLI ant”, dan “Mulai worker”. Jalankan worker Anda sendiri sebagai gantinya, dan berikan ID lingkungan kepadanya.
* Berikan worker Anda ID yang tidak digunakan oleh worker lain. Pastikan worker mengirimkan ID yang sama tersebut di header `Anthropic-Worker-ID` setiap kali worker [melakukan polling untuk pekerjaan](https://platform.claude.com/docs/id/api/beta/environments/work/poll). Langkah “Verifikasi bahwa worker terhubung” hanya menghitung worker yang mengirimkan header ini.
* Pada langkah terakhir, cari file tersebut di direktori kerja worker Anda.

Anda tetap memerlukan CLI `ant` atau SDK di mesin Anda sendiri, seperti yang dijelaskan di [Prasyarat](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes#prerequisites).

## Sumber daya sesi

Sandbox yang di-host sendiri hanya mendukung sumber daya `memory_store`. Jika sesi pada lingkungan yang di-host sendiri menyertakan sumber daya `file` atau `github_repository`, API akan menolaknya dengan error 400. Pesan error tersebut merujuk ke `resources` secara umum dan tidak menyebutkan jenisnya:

```text wrap
Environment env_... is a self-hosted environment. `resources` are not supported with self-hosted environments.
```

[Deployment terjadwal](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments) yang menargetkan lingkungan yang di-host sendiri mengikuti aturan yang sama. Untuk memberikan file input tersendiri kepada sebuah sesi, lihat [Menyiapkan file untuk sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-per-session#stage-files-for-a-session).

## Sandbox yang di-host sendiri dan tunnel MCP

Self-hosting mengendalikan *di mana kode agen berjalan*. [Tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/overview) mengendalikan *bagaimana Anthropic menjangkau server MCP di jaringan Anda*. Keduanya independen:

* Sesi di sandbox cloud Anthropic dapat menjangkau server MCP privat melalui tunnel. Misalnya, server MCP privat mungkin berada di depan database atau API internal di balik firewall Anda.
* Sesi yang di-host sendiri dapat menggunakan server MCP melalui tunnel maupun server MCP publik.

Gunakan keduanya ketika Anda ingin eksekusi dan akses alat tetap berada di dalam batas Anda. Untuk melewati tunnel, [bungkus server MCP sebagai alat kustom](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-custom-tools#wrap-an-mcp-server-as-custom-tools) yang dilayani oleh worker Anda.

## Panduan platform

Halaman-halaman sandbox yang di-host sendiri menjelaskan cara membangun worker di platform sandboxing apa pun. Untuk Kubernetes, gunakan Helm chart di [Menjalankan sandbox di Kubernetes](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-per-session#run-sandboxes-on-kubernetes). Penyedia berikut juga menerbitkan panduan untuk platform mereka sendiri:

* [AWS Lambda MicroVMs](https://docs.aws.amazon.com/lambda/latest/dg/microvms-integrations-claude-managed-agents.html)
* [Blaxel](https://docs.blaxel.ai/Tutorials/Claude-Managed-Agents)
* [Cloudflare](https://developers.cloudflare.com/sandbox/claude-managed-agents/)
* [Daytona](https://www.daytona.io/docs/en/guides/claude/claude-managed-agents)
* [E2B](https://e2b.dev/docs/agents/claude-managed-agents)
* [Fly.io](https://docs.sprites.dev/integrations/claude-managed-agents/)
* [GKE Agent Sandbox](https://github.com/GoogleCloudPlatform/kubernetes-engine-samples/tree/main/ai-ml/anthropic-agent-sandbox)
* [Modal](https://github.com/modal-labs/claude-managed-agents-modal-sandbox)
* [Namespace](https://namespace.so/docs/integrations/claude)
* [Superserve](https://docs.superserve.ai/integrations/managed-agents/claude-managed-agents)
* [Vercel](https://vercel.com/kb/guide/run-claude-managed-agent-tools-with-vercel-sandbox)

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Menerapkan worker self-hosted" icon="play" href="https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-workers">
    Pilih pola deployment, jalankan worker always-on, atau picu worker dari webhook.
  </Card>

  <Card title="Menjalankan satu sandbox per sesi" icon="cube" href="https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-per-session">
    Luncurkan sandbox dengan Helm chart di Kubernetes, skrip spawn, atau poller SDK.
  </Card>

  <Card title="Memory store di sandbox self-hosted" icon="brain" href="https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-memory">
    Siapkan host, konfigurasikan sinkronisasi, dan tangani store hanya-baca serta konflik.
  </Card>

  <Card title="Alat kustom di sandbox self-hosted" icon="tool" href="https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-custom-tools">
    Layani alat Anda sendiri dari worker, termasuk alat dari server MCP di dalam jaringan Anda.
  </Card>

  <Card title="Memantau dan memecahkan masalah worker self-hosted" icon="lightning" href="https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-operations">
    Baca kedalaman antrean, hentikan sesi dan worker dengan bersih, dan perbaiki kegagalan umum.
  </Card>

  <Card title="Referensi worker self-hosted" icon="book" href="https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-reference">
    Flag CLI, variabel lingkungan, path sistem file, dan opsi helper SDK.
  </Card>

  <Card title="Model keamanan" icon="lock" href="https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-security">
    Model tanggung jawab bersama untuk lingkungan sandbox yang di-host sendiri.
  </Card>
</CardGroup>

## Ketersediaan

Sandbox yang di-host sendiri dalam versi beta di semua model.

### Dukungan API

#### [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)

* Ketersediaan: Tersedia

| Status | Platform cloud | Model |
| ----- | ----- | ----- |
| Beta | Claude API, [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws) | [Semua model](https://platform.claude.com/docs/id/models/overview) |
| Beta<sup>1</sup> | [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed) | [Semua model](https://platform.claude.com/docs/id/models/overview) |

1. Anda menulis worker Anda sendiri, yang memanggil endpoint Environments Work.

### Header beta yang diperlukan

[Ikhtisar header beta](https://platform.claude.com/docs/id/api/beta-headers)

Header beta memungkinkan Anda mengakses fitur eksperimental dan kemampuan model baru sebelum menjadi bagian dari API standar.

* `managed-agents-2026-04-01`

### Penanganan data

[Ikhtisar penanganan data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility)

| Item | Retensi data nol | HIPAA |
| ----- | ----- | ----- |
| Status | Tidak layak | Tidak layak |
| Detail | Tidak memiliki kelayakan ZDR, kecuali untuk Managed Agents yang di-host sendiri di bawah Legacy ZDR. Sesi adalah sumber daya stateful; transkrip tetap tersimpan hingga Anda menghapusnya. [Pelajari lebih lanjut](https://platform.claude.com/docs/id/managed-agents/self-hosted-data-and-access#how-long-data-is-kept) | Tidak memiliki kelayakan HIPAA. Berlaku untuk semua subfitur Managed Agents. |

Endpoint yang berlaku:

* `/v1/agents`
* `/v1/sessions`
* `/v1/environments`
