---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 9f26528c2af519e4897c974a42900238f0dcfa14bad41a191e5d0c63416c4dc0
---

---
title: Menghentikan sandbox di server Anda
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox
description: Pelajari cara menghentikan sandbox secara manual di server Claude Managed Agents yang di-host sendiri ketika jeda tidak menghentikannya.
---

<Note>
  Untuk meminta akses ke Claude Managed Agents yang di-host sendiri, hubungi tim akun Anthropic Anda. Jika Anda tergabung dalam organisasi Claude Console yang sudah memiliki akses, [masuk ke Claude Console](https://platform.claude.com) dan beralih ke organisasi tersebut. Lalu muat ulang halaman ini.
</Note>

Kode yang disusupi dapat membekukan worker-nya dan terus berjalan dengan akses jaringan sandbox. Hentikan sendiri sebuah sandbox jika Anda mencurigai bahwa sandbox tersebut telah disusupi atau jika sesinya masih `pausing` setelah satu menit.

## Sebelum Anda memulai

Anda memerlukan kredensial administrator dan terminal, yang disiapkan seperti untuk [menjeda agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#before-you-begin).

## Menghentikan sandbox

Pertama, [jeda agen milik sesi tersebut](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#pause-the-agent), yang bisa berupa coordinator. Jika tidak, sandbox baru dapat mengulangi panggilan alat. Jika sesi telah berakhir, menghentikan sandbox-nya dapat menghapus file-filenya, jadi putuskan apakah akan [menyalin file sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#files-in-workspace) terlebih dahulu. Kodenya tetap berjalan saat Anda menyalin. Langkah-langkah ini menghilangkan suntingan memori yang belum diunggah oleh worker.

<Steps>
  <Step title="Hentikan sandbox">
    Hentikan sandbox dengan ID sesi Anda di dalam perintah. Jika tidak ada yang cocok, periksa ID serta host Docker atau namespace. Di Kubernetes, juga [hentikan pod `Terminating`](https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox#stop-a-terminating-pod) dari sesi tersebut.

    <Tabs>
      <Tab title="Docker Compose">
        ```bash
        docker kill $(docker ps -q \
          --filter label=cma-server.session=sesn_local_011CZkZAtmR3yMPDzynEDxu7)
        ```
      </Tab>

      <Tab title="GKE">
        Hapus hanya pod-nya, karena volume `/workspace` ikut hilang bersama objek `sandbox`. Perintah kedua menemukan nama pod jika berbeda dari nama sandbox:

        ```bash
        SANDBOX=$(kubectl -n cma get sandboxes \
          -l anthropic.com/session-id=sesn_local_011CZkZAtmR3yMPDzynEDxu7 \
          -o jsonpath='{.items[*].metadata.name}')
        POD=$(kubectl -n cma get sandbox "${SANDBOX:?}" \
          -o jsonpath='{.metadata.annotations.agents\.x-k8s\.io/pod-name}')
        kubectl -n cma delete pod "${POD:-${SANDBOX:?}}" --grace-period=1
        ```
      </Tab>

      <Tab title="Kubernetes lainnya">
        Hapus hanya pod-nya, karena volume `/workspace` ikut hilang bersama objek `sandboxclaim` dan `sandbox`. Perintah kedua menemukan nama pod jika berbeda dari nama sandbox:

        ```bash
        SANDBOX=$(kubectl -n cma get sandboxclaims \
          -l anthropic.com/session-id=sesn_local_011CZkZAtmR3yMPDzynEDxu7 \
          -o jsonpath='{.items[*].status.sandbox.name}')
        POD=$(kubectl -n cma get sandbox "${SANDBOX:?}" \
          -o jsonpath='{.metadata.annotations.agents\.x-k8s\.io/pod-name}')
        kubectl -n cma delete pod "${POD:-${SANDBOX:?}}" --grace-period=1
        ```
      </Tab>

      <Tab title="Worker Anda">
        Hentikan container atau VM yang menjalankan alat-alat sesi tersebut.
      </Tab>
    </Tabs>

    Di Kubernetes, pod pengganti dapat dimulai. `kubectl` mencetak `deleted` sebelum pod berhenti, sehingga pod lama dapat berjalan hingga perintah selesai. Jangan tambahkan `--force`, yang menyembunyikan pod dan tidak menghentikannya. Jika perintah macet setelah mencetak `deleted`, tekan Ctrl+C, yang membiarkan penghapusan tetap berlaku. Kemudian, mulai dari langkah 3 di [Menghentikan pod `Terminating`](https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox#stop-a-terminating-pod), dengan `${POD:-$SANDBOX}` sebagai nama pod.
  </Step>

  <Step title="Hentikan paksa work item">
    Sebagai administrator, hentikan paksa work item sesi tersebut, yaitu entri-nya dalam antrean environment. Ini mengakhiri token worker untuk sesi tersebut. Sesi yang telah dihapus mendapatkan error `404`. Gunakan ID sesi dan environment-nya, lalu periksa bahwa work item tersebut `stopped`:

    <CodeGroup>
      <CodeGroupItem>
        Dengan token, ubah header seperti yang dijelaskan di [Menjeda agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#pause-the-agent):

        ```bash cURL
        curl "$ANTHROPIC_BASE_URL/v1/environments/env_local_01595EKxaaTTGwwY3kyXdtbs/work/sesn_local_011CZkZAtmR3yMPDzynEDxu7/stop" \
          -sS \
          --fail-with-body \
          -H "x-api-key: $ANTHROPIC_API_KEY" \
          -H "anthropic-version: 2026-10-21" \
          -H "anthropic-beta: managed-agents-2026-04-01" \
          -H "content-type: application/json" \
          -d '{"force": true}'
        ```
      </CodeGroupItem>

      ```bash CLI
      ant beta:environments:work stop \
        --environment-id env_local_01595EKxaaTTGwwY3kyXdtbs \
        --work-id sesn_local_011CZkZAtmR3yMPDzynEDxu7 \
        --force
      ```

      ```python Python
      client = Anthropic()

      work = client.beta.environments.work.stop(
          "sesn_local_011CZkZAtmR3yMPDzynEDxu7",
          environment_id="env_local_01595EKxaaTTGwwY3kyXdtbs",
          force=True,
      )
      print(work.state)
      ```

      ```typescript TypeScript
      const client = new Anthropic();

      const work = await client.beta.environments.work.stop("sesn_local_011CZkZAtmR3yMPDzynEDxu7", {
        environment_id: "env_local_01595EKxaaTTGwwY3kyXdtbs",
        force: true
      });
      console.log(work.state);
      ```

      ```csharp C#
      AnthropicClient client = new();

      var work = await client.Beta.Environments.Work.Stop(
          "sesn_local_011CZkZAtmR3yMPDzynEDxu7",
          new() { EnvironmentID = "env_local_01595EKxaaTTGwwY3kyXdtbs", Force = true }
      );
      Console.WriteLine(work.State);
      ```

      ```go Go
      client := anthropic.NewClient()

      work, err := client.Beta.Environments.Work.Stop(
      	context.Background(),
      	"sesn_local_011CZkZAtmR3yMPDzynEDxu7",
      	anthropic.BetaEnvironmentWorkStopParams{
      		EnvironmentID: "env_local_01595EKxaaTTGwwY3kyXdtbs",
      		BetaSelfHostedWorkStopRequest: anthropic.BetaSelfHostedWorkStopRequestParam{
      			Force: anthropic.Bool(true),
      		},
      	},
      )
      if err != nil {
      	panic(err)
      }
      fmt.Println(work.State)
      ```

      ```java Java
      import com.anthropic.models.beta.environments.work.BetaSelfHostedWorkStopRequest;
      import com.anthropic.models.beta.environments.work.WorkStopParams;

      void main() {
          AnthropicClient client = AnthropicOkHttpClient.fromEnv();

          var work = client.beta().environments().work().stop(
              WorkStopParams.builder()
                  .environmentId("env_local_01595EKxaaTTGwwY3kyXdtbs")
                  .workId("sesn_local_011CZkZAtmR3yMPDzynEDxu7")
                  .betaSelfHostedWorkStopRequest(
                      BetaSelfHostedWorkStopRequest.builder().force(true).build()
                  )
                  .build()
          );
          IO.println(work.state());
      }
      ```

      ```php PHP
      $client = new Client();

      $work = $client->beta->environments->work->stop(
          'sesn_local_011CZkZAtmR3yMPDzynEDxu7',
          environmentID: 'env_local_01595EKxaaTTGwwY3kyXdtbs',
          force: true,
      );
      echo $work->state . "\n";
      ```

      ```ruby Ruby
      client = Anthropic::Client.new

      work = client.beta.environments.work.stop(
        "sesn_local_011CZkZAtmR3yMPDzynEDxu7",
        environment_id: "env_local_01595EKxaaTTGwwY3kyXdtbs",
        force: true
      )
      puts work.state
      ```

      ```rust Rust
      let client = anthropic::Client::from_env()?;

      let params = WorkStopParams::builder()
          .environment_id("env_local_01595EKxaaTTGwwY3kyXdtbs")
          .work_id("sesn_local_011CZkZAtmR3yMPDzynEDxu7")
          .force(true)
          .build();
      let work = client.beta().environments().work().stop(params).await?;
      println!("{}", work.state);
      ```
    </CodeGroup>
  </Step>

  <Step title="Cabut dan ganti kredensial">
    Cabut dan ganti setiap kredensial yang dapat dibaca oleh sandbox, seperti kunci environment dari worker yang melakukan polling untuk pekerjaan. Kode yang memiliki kunci API server dapat melanjutkan agen. Restart akan menghapus server yang tidak memiliki database. Namun, aliran event yang dibuka oleh kunci atau token worker yang bocor dapat tetap terbuka hingga Anda me-restart server. Aliran yang dibuka oleh token single sign-on berakhir satu menit setelah token tersebut kedaluwarsa.
  </Step>
</Steps>

## Menghentikan pod `Terminating`

Beberapa menit setelah sesi berakhir, dispatcher, yang memulai sandbox di Kubernetes, menghapus sandbox sesi tersebut, sehingga langkah 1 di [Menghentikan sandbox](https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox#stop-a-sandbox) tidak menemukan apa pun. Selama pod menampilkan `Terminating`, kodenya dapat terus berjalan hingga 6 menit di node yang `Ready`. Penghapusan lain tidak selalu mengakhirinya lebih cepat, dan `--force` hanya menyembunyikannya.

`/workspace` dapat ikut hilang bersama pod, jadi putuskan apakah akan [menyalin file sesi](https://platform.claude.com/docs/id/managed-agents/self-hosted/pause-an-agent#files-in-workspace) terlebih dahulu.

<Steps>
  <Step title="Cantumkan pod">
    Cantumkan pod sandbox dan node-nya:

    ```bash
    kubectl -n cma get pods -l anthropic.com/role=sandbox -o wide
    ```
  </Step>

  <Step title="Temukan sesi dari setiap pod">
    Cetak ID sesi dari setiap pod `Terminating`, dengan nama pod di dalam perintah. Jika tidak ada yang tercetak, tambahkan `--previous` setelah `fetch`. Anggap pod yang tetap tidak menampilkan ID sebagai milik sesi Anda:

    ```bash
    kubectl -n cma logs cma-sandbox-x7k2p -c fetch \
      | grep "assigned session"
    ```
  </Step>

  <Step title="Akhiri proses">
    Akhiri proses di setiap pod milik sesi Anda. Di pod milik sesi lain, perintah ini mengakhiri pekerjaan sesi tersebut:

    ```bash
    kubectl -n cma exec cma-sandbox-x7k2p -c worker -- \
      /bin/sh -c 'kill -KILL -1'
    ```
  </Step>

  <Step title="Periksa pod">
    Ulangi langkah 1 untuk memeriksa bahwa pod tidak lagi menampilkan `Terminating`. Pod baru dapat memiliki nama yang sama.
  </Step>

  <Step title="Hentikan paksa work item">
    Hentikan paksa work item, seperti pada langkah 2 di [Menghentikan sandbox](https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox#stop-a-sandbox).
  </Step>

  <Step title="Putuskan apakah akan mematikan node">
    Jika pod masih menampilkan `Terminating`, kodenya masih dapat berjalan, tanpa batas waktu jika node-nya tidak `Ready`. Mematikan mesin node akan menghentikannya, tetapi juga mengakhiri pod-pod lain di node tersebut. Perintah mereka dapat berjalan lagi, dan semua sesi di node tersebut menunggu hingga node diperbaiki atau dihapus. Jika Anda tidak dapat menunggu, matikan mesinnya, dan hapus node hanya setelah itu.
  </Step>

  <Step title="Cabut dan ganti kredensial">
    Cabut dan ganti kredensial, seperti pada langkah 3 di [Menghentikan sandbox](https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox#stop-a-sandbox).
  </Step>
</Steps>

Setelah langkah 7, lewati langkah 2 dan 3 di [Menghentikan sandbox](https://platform.claude.com/docs/id/managed-agents/self-hosted/stop-a-sandbox#stop-a-sandbox).
