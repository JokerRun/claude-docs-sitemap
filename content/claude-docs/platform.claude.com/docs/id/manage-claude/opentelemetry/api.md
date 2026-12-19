---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/opentelemetry/api
fetched_at: 2026-12-19T02:10:55.234426Z
sha256: 6b6dd38bd38c55ea7c7923c4be0d52191ab730a4995549e6a4f4c7811708fa15
---

---
title: Menyiapkan OpenTelemetry dengan Claude API
url: https://platform.claude.com/docs/id/manage-claude/opentelemetry/api
description: Tambahkan tujuan untuk mengirim trace OpenTelemetry dari permintaan Messages API dan sesi Managed Agents Anda ke platform observabilitas Anda.
featureMetadata:
  topic:
    title: OpenTelemetry
    url: https://platform.claude.com/docs/en/manage-claude/opentelemetry
  status: stable
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Span memiliki kelayakan ZDR yang sama dengan fitur yang menghasilkannya. Organisasi HIPAA dapat mengekspor metadata. Span SDK dikirim langsung dari environment Anda ke exporter Anda. Setelah dikirim, data disimpan oleh layanan yang Anda pilih, di luar Anthropic, di bawah kontrol retensi dan akses layanan tersebut.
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
    Claude API: stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
---

Dengan OpenTelemetry, Claude API dapat memancarkan *Span* (rentang) untuk setiap permintaan model dan setiap penggunaan alat yang dijalankannya. Anda dapat melihat span ini di platform observabilitas Anda tanpa mengubah kode Anda.

Untuk menerima span ini, tambahkan *destination* (tujuan). Tujuan memberi tahu API endpoint OTLP dari platform observabilitas Anda dan cara melakukan autentikasi dengannya.

## Yang Anda butuhkan

* **Peran admin** di organisasi Claude Console, untuk menambahkan dan mengubah tujuan. Dengan peran developer, Anda dapat melihatnya.
* **Endpoint OTLP/HTTP** yang menerima encoding protobuf di URL HTTPS pada port 443. Receiver OTLP/HTTP dari [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) mendengarkan pada port 4318 secara default. Atur receiver tersebut untuk menerima HTTPS pada port 443, atau tempatkan load balancer atau reverse proxy di depannya.
* **Kredensial untuk endpoint**, seperti kunci API.

Di Claude Platform on AWS, masuk ke Console melalui AWS Console, seperti yang dijelaskan di [Masuk](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#signing-in). Di Claude Models on Google Cloud (Anthropic managed), [peran IAM](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles) Anda menentukan apa yang dapat Anda lakukan. `roles/claude.admin` memungkinkan Anda [membuka Console](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console) serta menambahkan dan mengubah tujuan. `roles/claude.user` memungkinkan Anda melihatnya melalui API.

## 1. Tambahkan tujuan

<Info>
  Saat Anda menambahkan tujuan telemetri, Anthropic akan mengirimkan trace aktivitas Claude Platform di organisasi Anda ke endpoint OTLP/HTTP penyedia pihak ketiga yang Anda tentukan, sesuai dengan ketentuan penyedia dan kontrol akses Anda. Setelah dikirimkan, data disimpan oleh layanan yang Anda pilih, di luar Anthropic, di bawah kontrol retensi dan akses layanan tersebut.
</Info>

1. Di Console, buka [halaman pengaturan OpenTelemetry](https://platform.claude.com/settings/opentelemetry) organisasi Anda dan klik **Tambahkan tujuan**.

2. Konfigurasikan tujuan:

   | Kolom | Yang dimasukkan |
   | ----- | ----- |
   | **Penyedia** | Platform observabilitas Anda, atau **Kustom** jika tidak tercantum. Jika Anda memilih platform yang tercantum, Console akan meminta detailnya, seperti kunci API, sebagai pengganti **URL endpoint OTLP**, **Header permintaan**, dan **URL endpoint trace**. |
   | **Nama** | Opsional. Misalnya, “Platform observabilitas Acme.” |
   | **URL endpoint OTLP** | URL HTTPS dasar dari endpoint OTLP/HTTP platform observabilitas Anda, dengan hostname, bukan alamat IP. URL ini dapat memiliki prefiks path, misalnya `https://gateway.example.com/otlp`. Jangan tambahkan `/v1/traces`, karena API akan menambahkannya. Jika Anda menetapkan **URL endpoint trace**, API akan menggunakan URL tersebut sebagai gantinya. |
   | **Header permintaan** | Header yang dikirim API bersama setiap permintaan, misalnya header kunci API dari platform observabilitas Anda. Letakkan kredensial hanya di nilai header. Setelah Anda menyimpan, Console tidak menampilkan nilai tersebut lagi. |
   | **Konten span** | Di bagian **Trace**. **Hanya metadata** atau **Konten lengkap**. Lihat [perbedaan mode konten](https://platform.claude.com/docs/id/manage-claude/opentelemetry#choose-a-content-mode). |
   | **Ruang kerja** | Workspace yang span-nya diterima oleh tujuan: **Semua**, **Yang dipilih**, atau **Semua kecuali**. Lihat [Pilih workspace untuk tujuan](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api#choose-workspaces-for-a-destination). |
   | **URL endpoint trace** | Opsional, di bawah **Lanjutan** di bagian **Trace**. URL lengkap endpoint trace platform observabilitas Anda, misalnya `https://gateway.example.com/custom/traces`. Tetapkan ini ketika platform tersebut menerima trace di URL selain URL endpoint OTLP ditambah `/v1/traces`. URL ini harus memiliki host yang sama dengan URL endpoint OTLP. |
   | **Ukuran konten maksimum dalam MB** | Opsional, di bawah **Lanjutan** di bagian **Trace** jika **Konten span** adalah **Konten lengkap**. Jumlah konten maksimum yang dikirim API di setiap span. Console mengisinya berdasarkan **Penyedia** yang Anda pilih. Ubah nilainya agar sesuai dengan yang diterima platform observabilitas Anda. Biarkan kosong untuk mengirim konten sebanyak yang diizinkan API. Lihat [Batas konten](https://platform.claude.com/docs/id/manage-claude/opentelemetry#content-limits). |

3. Klik **Tambahkan tujuan** untuk menyimpan.

4. Klik **Kirim pengujian** di halaman tujuan, yang terbuka setelah Anda menyimpan. Sebuah pesan menyatakan bahwa tujuan telah menerima span pengujian, atau bagaimana pengiriman gagal (lihat [Kesalahan pengiriman](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api#delivery-errors)).

5. Periksa apakah span `anthropic.test` telah sampai di platform observabilitas Anda.

### Admin API dan CLI

Untuk menambahkan tujuan dengan [Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api), gunakan kredensial admin untuk platform Anda:

* **Claude API:** Masuk ke CLI sebagai admin, atau gunakan [token `org:admin`](https://platform.claude.com/docs/id/manage-claude/wif-admin-api#workload-ci-and-automation) untuk akun layanan dengan peran admin. Kunci API dari Claude Console, termasuk kunci Admin API, hanya dapat melihat dan menguji tujuan. Pekerjaan yang menggunakan kunci tersebut untuk merotasi kredensial di header sebuah tujuan akan ditolak. Pengiriman tujuan tersebut kemudian gagal setelah platform observabilitas Anda mencabut kredensial lama.
* **Claude Platform on AWS:** Tandatangani permintaan dengan kredensial AWS Anda dan kirimkan ke `https://aws-external-anthropic.{region}.api.aws`, seperti di [Membuat permintaan](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#making-requests). [Kebijakan IAM](https://platform.claude.com/docs/id/api/claude-platform-on-aws-iam-actions) Anda menentukan siapa yang dapat mengelola tujuan.
* **Claude Models on Google Cloud (Anthropic managed):** Gunakan kredensial Google Cloud Anda dengan SDK, CLI, atau permintaan HTTP, seperti yang dijelaskan di [Melakukan permintaan di Google Cloud](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests). Dengan CLI, jangan masuk dengan `ant auth login`, dan hapus kredensial CLI yang tercantum di [Prioritas kredensial](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#credential-precedence), seperti `--profile` dan `ANTHROPIC_API_KEY`. Untuk permintaan HTTP, seperti dengan cURL, gunakan URL dasar untuk rute tingkat organisasi, yang diakhiri dengan `/claudeOrganization/invoke`.

<CodeGroup>
  ```bash cURL
  # Masuk sekali sebagai admin, yang akan membuka browser.
  ant auth login --admin --profile otel-setup

  curl --fail-with-body -sS "https://api.anthropic.com/v1/organizations/telemetry_destinations" \
    -H "authorization: Bearer $(ant auth print-credentials --profile otel-setup --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d @- <<'JSON'
  {
    "endpoint_url": "https://gateway.example.com/otlp",
    "headers": {"authorization": "Bearer YOUR_OBSERVABILITY_API_KEY"},
    "traces": {"content_mode": "metadata_only"},
    "workspaces": {"type": "all"}
  }
  JSON
  ```

  ```bash CLI
  # Masuk sekali sebagai admin; ini akan membuka browser.
  ant auth login --admin --profile otel-setup
  ant --profile otel-setup organization:telemetry-destinations create <<'YAML'
  endpoint_url: https://gateway.example.com/otlp
  headers:
    authorization: Bearer YOUR_OBSERVABILITY_API_KEY
  traces:
    content_mode: metadata_only
  workspaces:
    type: all
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  destination = client.organization.telemetry_destinations.create(
      endpoint_url="https://gateway.example.com/otlp",
      headers={"authorization": "Bearer YOUR_OBSERVABILITY_API_KEY"},
      traces={"content_mode": "metadata_only"},
      workspaces={"type": "all"},
  )

  print(destination.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const destination = await client.organization.telemetryDestinations.create({
    endpoint_url: "https://gateway.example.com/otlp",
    headers: { authorization: "Bearer YOUR_OBSERVABILITY_API_KEY" },
    traces: { content_mode: "metadata_only" },
    workspaces: { type: "all" }
  });

  console.log(destination.id);
  ```

  ```csharp C#
  using Anthropic.Models.Organization.TelemetryDestinations;

  AnthropicClient client = new();

  var destination = await client.Organization.TelemetryDestinations.Create(
      new()
      {
          EndpointUrl = "https://gateway.example.com/otlp",
          Headers = new Dictionary<string, string>
          {
              ["authorization"] = "Bearer YOUR_OBSERVABILITY_API_KEY",
          },
          Traces = new() { ContentMode = TelemetryDestinationContentMode.MetadataOnly },
          Workspaces = new TelemetryDestinationWorkspacesAllParams(),
      }
  );

  Console.WriteLine(destination.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  destination, err := client.Organization.TelemetryDestinations.New(
  	context.Background(),
  	anthropic.OrganizationTelemetryDestinationNewParams{
  		EndpointURL: "https://gateway.example.com/otlp",
  		Headers: map[string]string{
  			"authorization": "Bearer YOUR_OBSERVABILITY_API_KEY",
  		},
  		Traces: anthropic.TelemetryDestinationTracesParams{
  			ContentMode: anthropic.TelemetryDestinationContentModeMetadataOnly,
  		},
  		Workspaces: anthropic.TelemetryDestinationWorkspacesParamsUnion{
  			OfAll: &anthropic.TelemetryDestinationWorkspacesAllParams{},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(destination.ID)
  ```

  ```java Java
  import com.anthropic.core.JsonValue;
  import com.anthropic.models.organization.telemetrydestinations.TelemetryDestinationContentMode;
  import com.anthropic.models.organization.telemetrydestinations.TelemetryDestinationCreateParams;
  import com.anthropic.models.organization.telemetrydestinations.TelemetryDestinationTracesParams;
  import com.anthropic.models.organization.telemetrydestinations.TelemetryDestinationWorkspacesAllParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = TelemetryDestinationCreateParams.builder()
          .endpointUrl("https://gateway.example.com/otlp")
          .headers(TelemetryDestinationCreateParams.DestinationHeaders.builder()
              .putAdditionalProperty("authorization", JsonValue.from("Bearer YOUR_OBSERVABILITY_API_KEY"))
              .build())
          .traces(TelemetryDestinationTracesParams.builder()
              .contentMode(TelemetryDestinationContentMode.METADATA_ONLY)
              .build())
          .workspaces(TelemetryDestinationWorkspacesAllParams.builder().build())
          .build();
      var destination = client.organization().telemetryDestinations().create(params);

      IO.println(destination.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $destination = $client->organization->telemetryDestinations->create(
      endpointURL: 'https://gateway.example.com/otlp',
      headers: ['authorization' => 'Bearer YOUR_OBSERVABILITY_API_KEY'],
      traces: ['contentMode' => 'metadata_only'],
      workspaces: ['type' => 'all'],
  );

  echo "{$destination->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  destination = client.organization.telemetry_destinations.create(
    endpoint_url: "https://gateway.example.com/otlp",
    headers: {authorization: "Bearer YOUR_OBSERVABILITY_API_KEY"},
    traces: {content_mode: :metadata_only},
    workspaces: {type: :all}
  )

  puts destination.id
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  use anthropic::{
      Client,
      types::beta::organization::telemetry_destinations::{
          BetaTelemetryDestinationContentMode, BetaTelemetryDestinationTracesParams,
          BetaTelemetryDestinationWorkspacesParams, TelemetryDestinationCreateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let traces = BetaTelemetryDestinationTracesParams::new()
          .content_mode(BetaTelemetryDestinationContentMode::MetadataOnly);
      let params = TelemetryDestinationCreateParams::builder()
          .endpoint_url("https://gateway.example.com/otlp")
          .headers([("authorization", "Bearer YOUR_OBSERVABILITY_API_KEY")])
          .traces(traces)
          .workspaces(BetaTelemetryDestinationWorkspacesParams::all())
          .build();
      let destinations = client.beta().organization().telemetry_destinations();
      let destination = destinations.create(params).await?;

      println!("{}", destination.id);
      Ok(())
  }
  ```

  <CodeGroupItem>
    ```hcl Terraform
    variable "observability_api_key" {
      type      = string
      sensitive = true
      ephemeral = true
    }

    resource "anthropic_beta_telemetry_destination" "otel" {
      endpoint_url = "https://gateway.example.com/otlp"
      headers_wo = {
        authorization = "Bearer ${var.observability_api_key}"
      }
      # Naikkan nilainya untuk mengirim header yang berubah
      headers_wo_version = 1
      traces = {
        content_mode = "metadata_only"
      }
      workspaces = {
        all = {}
      }
    }
    ```
  </CodeGroupItem>
</CodeGroup>

Masuk dengan `--profile` menjadikan profil tersebut sebagai [profil aktif](https://platform.claude.com/docs/id/manage-claude/wif-reference#active-profile). Klien SDK dan perintah `ant` yang tidak menyebutkan profil kemudian menggunakannya, kecuali `ANTHROPIC_API_KEY` diatur. Untuk beralih kembali, jalankan `ant profile activate` dengan profil yang aktif sebelumnya. Proses masuk mencetak nama profil tersebut.

Dalam permintaan, masukkan URL endpoint dan header platform observabilitas Anda, dan atur `traces.max_content_bytes` (csharp, go: `Traces.MaxContentBytes`; java, php: `traces.maxContentBytes`) ke ukuran dalam byte yang diterima platform observabilitas Anda (lihat [Batas konten](https://platform.claude.com/docs/id/manage-claude/opentelemetry#content-limits)). Untuk mencantumkan, menguji, mengubah, atau menghapus tujuan, atau untuk menambahkan atau menghapus satu workspace, gunakan metode lain dari [API tujuan telemetri](https://platform.claude.com/docs/id/api/beta/organization/telemetry_destinations).

## 2. Pilih workspace untuk tujuan

Tujuan menerima span dari workspace yang dicakupnya. Pilih workspace tersebut saat Anda menambahkan tujuan. Untuk **Ruang kerja**, pilih salah satu dari berikut ini:

* **Semua:** Setiap workspace di organisasi, termasuk [workspace default](https://platform.claude.com/docs/id/manage-claude/workspaces#how-workspaces-work) dan workspace yang dibuat kemudian.
* **Yang dipilih:** Hanya workspace yang Anda pilih.
* **Semua kecuali:** Seperti **Semua**, tetapi tanpa workspace yang Anda pilih.

Untuk **Yang dipilih** atau **Semua kecuali**, pilih workspace di kotak pencarian yang muncul di bawah opsi. Untuk mengubah workspace suatu tujuan nanti, klik tujuan tersebut di [halaman pengaturan OpenTelemetry](https://platform.claude.com/settings/opentelemetry) di Console saat filter **Ruang kerja** menampilkan **Semua**, ubah bagian **Ruang kerja**-nya, lalu klik **Simpan**.

Jika Anda memiliki peran developer di organisasi dan peran Admin Ruang Kerja di sebuah workspace, Anda dapat menambahkan workspace tersebut ke tujuan **Yang dipilih** atau menghapusnya dari tujuan itu. Atur filter **Ruang kerja** ke workspace tersebut, lalu buka menu **Tindakan lainnya** di baris tujuan. Di Claude Platform on AWS, Console tidak memiliki peran Admin Ruang Kerja. Di sana, [kebijakan IAM](https://platform.claude.com/docs/id/api/claude-platform-on-aws-iam-actions) Anda yang menentukan siapa yang dapat menambahkan workspace ke tujuan atau menghapusnya dari tujuan itu. Permintaan Admin API di Claude Platform on AWS hanya dapat menyertakan workspace dari akun AWS Anda di region tujuan permintaan tersebut.

API mengirimkan span ke setiap tujuan aktif yang mencakup [workspace tempat permintaan atau sesi berjalan](https://platform.claude.com/docs/id/manage-claude/workspaces#api-keys-and-resource-scoping).

## 3. Periksa bahwa span tiba

1. Di Console, pilih workspace yang dicakup oleh tujuan tersebut dan kirim permintaan Messages API di [playground](https://platform.claude.com/playground). Anda juga dapat mengirim permintaan Messages API dari aplikasi Anda atau memulai sesi Managed Agents di workspace tersebut. Untuk memulai sesi, Anda dapat mengikuti langkah-langkah di [Memulai dengan Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/quickstart).
2. Di Console, pada [halaman pengaturan OpenTelemetry](https://platform.claude.com/settings/opentelemetry), periksa bahwa kolom **Pengiriman** dari tujuan menampilkan **Sehat**. Ini dapat memakan waktu sekitar satu menit.
3. Di platform observabilitas Anda, filter berdasarkan `service.name` = `claude-platform` untuk menemukan span dari permintaan tersebut.

Jika kolom menampilkan **Gagal**, arahkan penunjuk ke atasnya untuk melihat kesalahan terakhir. Untuk menemukan kemungkinan penyebabnya, lihat [Kesalahan pengiriman](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api#delivery-errors).

## 4. Hubungkan span API ke trace Anda sendiri

Secara default, span API berada di trace-nya sendiri. Hubungkan span tersebut ke trace aplikasi Anda, sehingga span tersebut bersarang di bawah span Anda sendiri.

API membaca konteks trace dari setiap permintaan dari [header `traceparent`](https://www.w3.org/TR/trace-context/) W3C. Jika flag sampled di header tersebut nonaktif, API tidak memancarkan span dari permintaan tersebut maupun span di bawahnya.

<Tabs>
  <Tab title="Dengan Anthropic SDK">
    Untuk menghubungkan span API, [siapkan tracing SDK](https://platform.claude.com/docs/id/manage-claude/opentelemetry/sdk) di aplikasi Anda dan panggil SDK dari dalam salah satu span Anda sendiri. Span Anda kemudian berisi span SDK, yang berisi span API. Kirim semua span ini ke platform observabilitas yang sama, sehingga platform tersebut dapat menampilkannya sebagai satu trace. Lihat contoh trace dari [permintaan Messages API](https://platform.claude.com/docs/id/manage-claude/opentelemetry#a-messages-api-request) dan [sesi Managed Agents](https://platform.claude.com/docs/id/manage-claude/opentelemetry#a-managed-agents-session).

    Contoh berikut mengirimkan pesan pengguna ke sebuah sesi di dalam span Anda sendiri:

    <CodeGroup exclude="shell">
      ```python Python
      from opentelemetry import trace

      tracer = trace.get_tracer("my-service")

      with tracer.start_as_current_span("summarize_issues"):
          client.beta.sessions.events.send(
              session.id,
              events=[
                  {
                      "type": "user.message",
                      "content": [{"type": "text", "text": "Summarize the open issues"}],
                  },
              ],
          )
      ```

      ```typescript TypeScript
      import { trace } from "@opentelemetry/api";

      const tracer = trace.getTracer("my-service");

      await tracer.startActiveSpan("summarize_issues", async (span) => {
        try {
          await client.beta.sessions.events.send(session.id, {
            events: [
              {
                type: "user.message",
                content: [{ type: "text", text: "Summarize the open issues" }]
              }
            ]
          });
        } finally {
          span.end();
        }
      });
      ```

      ```csharp C#
      using System.Diagnostics;
      // ...

      // Tambahkan sumber ini ke tracer provider Anda, di samping com.anthropic.sdk.csharp*.
      var source = new ActivitySource("MyService");

      using (source.StartActivity("summarize_issues"))
      {
          // parameters berisi event user.message.
          await client.Beta.Sessions.Events.Send(session.ID, parameters);
      }
      ```

      ```go Go
      // Teruskan context yang berisi span Anda.
      ctx, span := otel.Tracer("my-service").Start(ctx, "summarize_issues")
      defer span.End()

      // params berisi event user.message.
      _, err := client.Beta.Sessions.Events.Send(ctx, session.ID, params)
      ```

      ```java Java
      Tracer tracer = GlobalOpenTelemetry.getTracer("my-service");
      Span span = tracer.spanBuilder("summarize_issues").startSpan();

      try (Scope scope = span.makeCurrent()) {
          // params berisi event user.message.
          client.beta().sessions().events().send(session.id(), params);
      } finally {
          span.end();
      }
      ```

      ```php PHP
      use OpenTelemetry\API\Globals;

      $tracer = Globals::tracerProvider()->getTracer('my-service');
      $span = $tracer->spanBuilder('summarize_issues')->startSpan();
      $scope = $span->activate();

      try {
          $client->beta->sessions->events->send(
              $session->id,
              events: [
                  [
                      'type' => 'user.message',
                      'content' => [
                          ['type' => 'text', 'text' => 'Summarize the open issues'],
                      ],
                  ],
              ],
          );
      } finally {
          $scope->detach();
          $span->end();
      }
      ```

      ```ruby Ruby
      tracer = OpenTelemetry.tracer_provider.tracer("my-service")

      tracer.in_span("summarize_issues") do
        client.beta.sessions.events.send_(
          session.id,
          events: [
            {
              type: "user.message",
              content: [{type: "text", text: "Summarize the open issues"}]
            }
          ]
        )
      end
      ```

      ```rust Rust
      use anthropic::{
          Client,
          types::beta::sessions::events::{
              BetaManagedAgentsEventParams, BetaManagedAgentsTextBlock, EventSendParams,
          },
      };
      use opentelemetry::{
          Context, global,
          trace::{FutureExt, TraceContextExt, Tracer},
      };

      #[tokio::main]
      async fn main() -> anthropic::Result<()> {
          // ...
          let text = BetaManagedAgentsTextBlock::new("Summarize the open issues");
          let params = EventSendParams::builder()
              .session_id(&session.id)
              .events([BetaManagedAgentsEventParams::user_message([text])])
              .build();

          let span = global::tracer("my-service").start("summarize_issues");
          let send = async { client.beta().sessions().events().send(params).await };
          send.with_context(Context::current_with_span(span)).await?;
          Ok(())
      }
      ```
    </CodeGroup>

    SDK menulis header `traceparent` dengan propagator aplikasi Anda, dan flag sampled di dalamnya mengikuti sampler Anda. Jika aplikasi Anda menggunakan propagator selain W3C trace context, seperti B3, tambahkan juga propagator W3C trace context.
  </Tab>

  <Tab title="Dengan klien lain">
    Salin konteks trace dari span saat ini ke header permintaan, misalnya saat Anda membuat sesi Managed Agents atau mengirim pesan pengguna:

    <CodeGroup exclude="shell:CLI">
      ```bash cURL
      # TRACEPARENT adalah traceparent dari span aktif di layanan Anda sendiri,
      # misalnya 00-<trace-id>-<span-id>-01.
      curl -fsSL "https://api.anthropic.com/v1/sessions/$SESSION_ID/events" \
        -H "x-api-key: $ANTHROPIC_API_KEY" \
        -H "anthropic-version: 2026-10-21" \
        -H "anthropic-beta: managed-agents-2026-04-01" \
        -H "content-type: application/json" \
        -H "traceparent: $TRACEPARENT" \
        -d '{
          "events": [
            {
              "type": "user.message",
              "content": [{"type": "text", "text": "Summarize the open issues"}]
            }
          ]
        }'
      ```

      ```python Python
      import os
      import httpx2
      from opentelemetry.trace.propagation.tracecontext import TraceContextTextMapPropagator

      headers = {
          "x-api-key": os.environ["ANTHROPIC_API_KEY"],
          "anthropic-version": "2026-10-21",
          "anthropic-beta": "managed-agents-2026-04-01",
          "content-type": "application/json",
      }
      # Salin konteks trace dari span aktif ke dalam header permintaan.
      TraceContextTextMapPropagator().inject(headers)

      httpx2.post(
          f"https://api.anthropic.com/v1/sessions/{os.environ['SESSION_ID']}/events",
          headers=headers,
          json={
              "events": [
                  {
                      "type": "user.message",
                      "content": [{"type": "text", "text": "Summarize the open issues"}],
                  },
              ],
          },
      )
      ```

      ```typescript TypeScript
      import { context, defaultTextMapSetter } from "@opentelemetry/api";
      import { W3CTraceContextPropagator } from "@opentelemetry/core";

      const headers: Record<string, string> = {
        "x-api-key": process.env.ANTHROPIC_API_KEY!,
        "anthropic-version": "2026-10-21",
        "anthropic-beta": "managed-agents-2026-04-01",
        "content-type": "application/json"
      };
      // Salin konteks trace dari span aktif ke dalam header permintaan.
      new W3CTraceContextPropagator().inject(context.active(), headers, defaultTextMapSetter);

      await fetch(`https://api.anthropic.com/v1/sessions/${process.env.SESSION_ID}/events`, {
        method: "POST",
        headers,
        body: JSON.stringify({
          events: [
            {
              type: "user.message",
              content: [{ type: "text", text: "Summarize the open issues" }]
            }
          ]
        })
      });
      ```

      ```csharp C#
      using System.Diagnostics;
      using System.Net.Http.Json;
      using OpenTelemetry;
      using OpenTelemetry.Context.Propagation;

      using var httpClient = new HttpClient();
      using var request = new HttpRequestMessage(
          HttpMethod.Post,
          $"https://api.anthropic.com/v1/sessions/{Environment.GetEnvironmentVariable("SESSION_ID")}/events")
      {
          // JsonContent mengatur header content-type.
          Content = JsonContent.Create(new
          {
              events = new[]
              {
                  new
                  {
                      type = "user.message",
                      content = new[] { new { type = "text", text = "Summarize the open issues" } },
                  },
              },
          }),
      };
      request.Headers.Add("x-api-key", Environment.GetEnvironmentVariable("ANTHROPIC_API_KEY"));
      request.Headers.Add("anthropic-version", "2026-10-21");
      request.Headers.Add("anthropic-beta", "managed-agents-2026-04-01");

      // Salin konteks trace dari span aktif ke dalam header permintaan.
      new TraceContextPropagator().Inject(
          new PropagationContext(Activity.Current?.Context ?? default, Baggage.Current),
          request,
          (carrier, key, value) => carrier.Headers.Add(key, value));

      await httpClient.SendAsync(request);
      ```

      ```go Go
      import (
      	"context"
      	"net/http"
      	"os"
      	"strings"

      	"go.opentelemetry.io/otel/propagation"
      )

      func sendMessage(ctx context.Context) error {
      	body := strings.NewReader(`{
      		"events": [
      			{
      				"type": "user.message",
      				"content": [{"type": "text", "text": "Summarize the open issues"}]
      			}
      		]
      	}`)
      	req, err := http.NewRequestWithContext(ctx, http.MethodPost,
      		"https://api.anthropic.com/v1/sessions/"+os.Getenv("SESSION_ID")+"/events", body)
      	if err != nil {
      		return err
      	}
      	req.Header.Set("x-api-key", os.Getenv("ANTHROPIC_API_KEY"))
      	req.Header.Set("anthropic-version", "2026-10-21")
      	req.Header.Set("anthropic-beta", "managed-agents-2026-04-01")
      	req.Header.Set("content-type", "application/json")

      	// Salin konteks trace dari span aktif ke dalam header permintaan.
      	propagation.TraceContext{}.Inject(ctx, propagation.HeaderCarrier(req.Header))

      	resp, err := http.DefaultClient.Do(req)
      	if err != nil {
      		return err
      	}
      	return resp.Body.Close()
      }
      ```

      ```java Java
      import io.opentelemetry.api.trace.propagation.W3CTraceContextPropagator;
      import io.opentelemetry.context.Context;
      import java.net.URI;
      import java.net.http.HttpClient;
      import java.net.http.HttpRequest;
      import java.net.http.HttpResponse;

      void main() throws Exception {
          var request = HttpRequest.newBuilder(URI.create(
                  "https://api.anthropic.com/v1/sessions/" + System.getenv("SESSION_ID") + "/events"))
              .header("x-api-key", System.getenv("ANTHROPIC_API_KEY"))
              .header("anthropic-version", "2026-10-21")
              .header("anthropic-beta", "managed-agents-2026-04-01")
              .header("content-type", "application/json")
              .POST(HttpRequest.BodyPublishers.ofString("""
                  {
                    "events": [
                      {
                        "type": "user.message",
                        "content": [{"type": "text", "text": "Summarize the open issues"}]
                      }
                    ]
                  }
                  """));

          // Salin konteks trace dari span aktif ke dalam header permintaan.
          W3CTraceContextPropagator.getInstance()
              .inject(Context.current(), request, HttpRequest.Builder::header);

          HttpClient.newHttpClient().send(request.build(), HttpResponse.BodyHandlers.ofString());
      }
      ```

      ```php PHP
      use OpenTelemetry\API\Trace\Propagation\TraceContextPropagator;

      $headers = [
          'x-api-key' => getenv('ANTHROPIC_API_KEY'),
          'anthropic-version' => '2026-10-21',
          'anthropic-beta' => 'managed-agents-2026-04-01',
          'content-type' => 'application/json',
      ];
      // Salin konteks trace dari span aktif ke dalam header permintaan.
      TraceContextPropagator::getInstance()->inject($headers);

      $ch = curl_init('https://api.anthropic.com/v1/sessions/' . getenv('SESSION_ID') . '/events');
      curl_setopt_array($ch, [
          CURLOPT_RETURNTRANSFER => true,
          CURLOPT_HTTPHEADER => array_map(
              static fn ($name, $value) => "$name: $value",
              array_keys($headers),
              $headers,
          ),
          CURLOPT_POSTFIELDS => json_encode([
              'events' => [
                  [
                      'type' => 'user.message',
                      'content' => [
                          ['type' => 'text', 'text' => 'Summarize the open issues'],
                      ],
                  ],
              ],
          ]),
      ]);
      curl_exec($ch);
      ```

      ```ruby Ruby
      require "json"
      require "net/http"
      require "opentelemetry"

      headers = {
        "x-api-key" => ENV.fetch("ANTHROPIC_API_KEY"),
        "anthropic-version" => "2026-10-21",
        "anthropic-beta" => "managed-agents-2026-04-01",
        "content-type" => "application/json"
      }
      # Salin konteks trace dari span aktif ke dalam header permintaan.
      OpenTelemetry::Trace::Propagation::TraceContext.text_map_propagator.inject(headers)

      Net::HTTP.post(
        URI("https://api.anthropic.com/v1/sessions/#{ENV.fetch("SESSION_ID")}/events"),
        {
          events: [
            {
              type: "user.message",
              content: [{type: "text", text: "Summarize the open issues"}]
            }
          ]
        }.to_json,
        headers
      )
      ```

      ```rust Rust
      // cargo add reqwest --features json
      use std::{collections::HashMap, env};

      use opentelemetry::propagation::TextMapPropagator;
      use opentelemetry_sdk::propagation::TraceContextPropagator;
      use reqwest::header::HeaderMap;
      use serde_json::json;

      #[tokio::main]
      async fn main() -> anyhow::Result<()> {
          // Salin konteks trace dari span aktif ke dalam header permintaan.
          let mut trace_headers = HashMap::new();
          TraceContextPropagator::new().inject(&mut trace_headers);

          let session_id = env::var("SESSION_ID")?;
          let url = format!("https://api.anthropic.com/v1/sessions/{session_id}/events");
          let body = json!({
              "events": [
                  {
                      "type": "user.message",
                      "content": [{ "type": "text", "text": "Summarize the open issues" }],
                  },
              ],
          });
          reqwest::Client::new()
              .post(url)
              .header("x-api-key", env::var("ANTHROPIC_API_KEY")?)
              .header("anthropic-version", "2026-10-21")
              .header("anthropic-beta", "managed-agents-2026-04-01")
              .headers(HeaderMap::try_from(&trace_headers)?)
              .json(&body)
              .send()
              .await?;
          Ok(())
      }
      ```
    </CodeGroup>
  </Tab>
</Tabs>

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Siapkan tracing SDK" icon="code-brackets" href="https://platform.claude.com/docs/id/manage-claude/opentelemetry/sdk">
    Dapatkan observabilitas ke dalam klien Anda.
  </Card>

  <Card title="Lihat contoh trace" icon="sitemap" href="https://platform.claude.com/docs/id/manage-claude/opentelemetry#example-traces-and-how-to-read-them">
    Ikuti permintaan dari klien Anda hingga ke Claude API.
  </Card>
</CardGroup>

## Bermigrasi dari beta

Permintaan yang mengirimkan header `anthropic-beta: telemetry-destinations-2026-08-11` tetap berfungsi, termasuk permintaan dari versi SDK dan CLI yang dirilis selama masa beta. Responsnya tetap menggunakan nama field dari beta. Untuk bermigrasi, hapus header tersebut dan gunakan nama-nama baru:

| Di beta | Tanpa header |
| ----- | ----- |
| `delivery_health.last_error` | `delivery_health.traces.last_error` |
| `delivery_health.last_success_at` | `delivery_health.traces.last_success_at` |
| `delivery_health.last_error_at` | `delivery_health.traces.last_error_at` |
| `id` dalam respons terhadap permintaan hapus | `telemetry_destination_id` |

Jika Anda menggunakan SDK atau CLI, tingkatkan versinya dan pindahkan panggilan Anda keluar dari `beta`. Di versi yang telah ditingkatkan, metode di bawah `beta` tetap ada tetapi tidak mengirimkan header, sehingga metode tersebut juga hanya mengembalikan nama-nama baru.

Untuk memigrasikan kueri yang membaca model atau penggunaan token dari sebuah compaction dari span [`anthropic.compaction`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-compaction), gunakan span [`anthropic.model_request`](https://platform.claude.com/docs/id/api/opentelemetry/spans#anthropic-model-request) di bawahnya.

## Pengiriman dan kesehatan

Aturan berikut berlaku untuk span yang dikirim API ke tujuan Anda.

* **Setidaknya sekali:** Sebuah tujuan dapat menerima span yang sama lebih dari sekali. Untuk menghapus duplikat, gunakan trace ID dan span ID.
* **Upaya terbaik:** Sebuah span dapat hilang sebelum dikirimkan. API tidak dapat mengirim ulang span yang hilang.
* **Kompresi:** API mengompresi permintaan dengan gzip dan mengatur header `Content-Encoding: gzip`. Jika endpoint Anda menjawab permintaan yang dikompresi dengan respons `400`, `406`, `415`, atau `422`, API segera mengirim ulang span yang sama tanpa kompresi. Setelah itu, API biasanya mengirim permintaan berikutnya ke tujuan tersebut tanpa kompresi selama sekitar satu hari.
* **Percobaan ulang:** API mencoba pengiriman lagi nanti, dalam jumlah terbatas, setelah timeout, kegagalan koneksi, TLS, atau DNS, alamat tidak valid, atau respons `408`, `429`, atau `5xx`. API tidak mencoba ulang kegagalan lainnya.
* **Alamat sumber:** Di Claude Platform on AWS, alamat IP asal pengiriman dapat berubah. Autentikasi pengiriman dengan header permintaan, bukan dengan daftar IP yang diizinkan.
* **Timeout:** Untuk setiap permintaan, endpoint Anda harus menyelesaikan handshake TLS dalam 5 detik dan mengirim header respons dalam 5 detik. Setiap pengiriman mengalami timeout setelah total 10 detik, termasuk pengiriman ulang.
* **User agent:** Setiap permintaan memiliki header `User-Agent: Claude-Platform`.

Kolom **Pengiriman** menampilkan status setiap tujuan. Status dapat terlambat hingga satu menit.

| Status pengiriman | Arti |
| ----- | ----- |
| **Sehat** | Pengiriman terakhir berhasil. |
| **Gagal** | Pengiriman terakhir gagal. Untuk melihat kesalahannya, arahkan penunjuk ke atas **Gagal**. |
| **Tidak ada data** | API belum mencoba pengiriman. |
| **Dinonaktifkan** | Tujuan tidak menerima span. Untuk melihat alasannya, arahkan penunjuk ke atas **Dinonaktifkan**. |

API menonaktifkan tujuan ketika:

* Endpoint mengirimkan redirect `3xx`.
* Semua pengiriman gagal selama 24 jam.

Selama tujuan dinonaktifkan, API membuang span-nya, dan span tersebut tidak dikirim setelah Anda mengaktifkannya kembali. Untuk melanjutkan ekspor, perbaiki penyebabnya, lalu klik tujuan tersebut di [halaman pengaturan OpenTelemetry](https://platform.claude.com/settings/opentelemetry) di Console saat filter **Ruang kerja** menampilkan **Semua**. Periksa perbaikannya dengan **Kirim pengujian**, lalu klik **Aktifkan**. Ekspor dimulai lagi dalam sekitar satu menit. Hingga pengiriman berikutnya, kolom **Pengiriman** masih dapat menampilkan **Gagal** dengan error yang lama.

Untuk mengubah sebuah tujuan, buka halamannya dengan cara yang sama, ubah pengaturannya, lalu klik **Simpan**. Anda juga dapat mengklik **Nonaktifkan** atau **Aktifkan** di sana, atau **Hapus** di menu **Tindakan lainnya**. Pengiriman berhenti dalam waktu sekitar satu menit setelah Anda menonaktifkan atau menghapus sebuah tujuan. Jika Anda mengubah host dari **URL endpoint OTLP**, masukkan kembali nilai header. Jika tujuan memiliki **URL endpoint trace**, berikan host baru yang sama, atau kosongkan.

### Notifikasi email

Admin organisasi Anda dapat menerima email ketika seseorang menambahkan tujuan atau mengubah ke mana atau apa yang dikirimkannya. Mereka juga dapat menerimanya ketika pengiriman sebuah tujuan terus gagal atau API menonaktifkannya.

## Batas

| Batas | Nilai |
| ----- | ----- |
| Tujuan untuk setiap organisasi, termasuk yang dinonaktifkan | 10 |
| Workspace yang Anda pilih untuk sebuah tujuan | 1.000 |
| Header permintaan untuk setiap tujuan | 20 |
| Panjang nama header | 128 byte |
| Panjang nilai header | 4.096 byte |
| Panjang semua nama dan nilai header secara keseluruhan | 16.384 byte |
| Panjang URL endpoint | 2.048 karakter |

## Pemecahan masalah

| Masalah | Yang perlu diperiksa |
| ----- | ----- |
| Tidak ada span API | Workspace memerlukan tujuan aktif yang mencakupnya. Lihat [Pilih workspace untuk tujuan](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api#choose-workspaces-for-a-destination). Setelah tujuan mulai mencakup workspace, span dari workspace tersebut dapat memerlukan waktu hingga satu menit untuk tiba. API tidak memancarkan span untuk permintaan yang header `traceparent`-nya memiliki flag sampled dalam keadaan nonaktif. |
| Di Claude API, API menolak permintaan untuk menambahkan atau mengubah tujuan | Biarkan `ANTHROPIC_API_KEY` tidak diatur, karena SDK dan CLI mengirimkannya sebagai pengganti sesi masuk atau token Anda. |
| Kolom **Pengiriman** menampilkan **Gagal** | Arahkan pointer ke atasnya untuk melihat error terakhir. Untuk menemukan kemungkinan penyebabnya, lihat [Error pengiriman](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api#delivery-errors). |
| Kolom **Pengiriman** menampilkan **Dinonaktifkan** | Arahkan pointer ke atasnya untuk melihat alasannya. Untuk alasan-alasannya, lihat [kapan API menonaktifkan tujuan](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api#delivery-and-health). |
| Span tidak memiliki prompt atau respons, tetapi tujuan diatur ke **Konten lengkap** | Organisasi Anda mungkin memiliki pembatasan penanganan data HIPAA atau FERPA dengan Anthropic. Lihat [Mode konten](https://platform.claude.com/docs/id/manage-claude/opentelemetry#choose-a-content-mode). |

### Error pengiriman

Ketika pengiriman gagal, kolom **Pengiriman** menampilkan **Gagal**. Arahkan pointer ke atasnya untuk melihat error-nya, lalu temukan kemungkinan penyebabnya:

| Error | Kemungkinan penyebab |
| ----- | ----- |
| HTTP error (status 401) atau HTTP error (status 403) | Header autentikasi yang salah |
| HTTP error (status 404) | Path yang salah di **URL endpoint OTLP** atau **URL endpoint trace** |
| Invalid address | Hostname endpoint tidak ada atau tidak di-resolve ke alamat IP publik |
| Temporary DNS failure | Pencarian DNS untuk hostname endpoint gagal, misalnya karena server DNS-nya mengembalikan error |
| TLS failure | Masalah TLS, misalnya dengan sertifikat endpoint |
| Timeout | Endpoint tidak merespons tepat waktu. Lihat [batas waktu pengiriman](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api#delivery-and-health) |
| Connection failure | API tidak dapat terhubung ke endpoint |
| Redirect (status 3xx) | Endpoint me-redirect permintaan. API tidak mengikuti redirect, jadi gunakan URL tujuan redirect tersebut |
| HTTP error (status 408, 429, atau 5xx) | Endpoint kelebihan beban, membatasi laju permintaan, atau mengalami error |
| HTTP error (status 4xx lainnya) | Endpoint menolak permintaan, misalnya karena ukuran atau formatnya |

## Detail teknis

### Konteks trace untuk server MCP

Untuk menempatkan span server MCP Anda di bawah span API, gunakan `traceparent` W3C yang dikirim API di [`params._meta`](https://modelcontextprotocol.io/seps/414-request-meta) pada permintaan seperti `tools/call`. Dalam permintaan `tools/call`, `traceparent` tersebut mereferensikan [span klien MCP](https://platform.claude.com/docs/id/api/opentelemetry/spans#mcp-client-spans).

Ini berlaku untuk server yang Anda hubungkan dengan [konektor MCP Messages API](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector) atau [konektor MCP Managed Agents](https://platform.claude.com/docs/id/managed-agents/mcp-connector). API mengirimkan `traceparent` ketika permintaan Anda memiliki header `traceparent` atau ketika sebuah tujuan menerima span-nya. Jika flag sampled di header Anda nonaktif, API tetap mengirimkan `traceparent` dan mempertahankan flag tersebut. Server Anda kemudian dapat menentukan apakah akan merekam span-nya sendiri.

## Ketersediaan

Tracing API tersedia di semua model dan layak untuk retensi data nol.

### Dukungan API

#### [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages)

* Ketersediaan: Tersedia

| Status | Platform cloud |
| ----- | ----- |
| Tersedia | Claude API, [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed) |

#### [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)

* Ketersediaan: Tersedia

| Status | Platform cloud |
| ----- | ----- |
| Tersedia | Claude API, [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed) |

### Penanganan data

[Ikhtisar penanganan data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#feature-eligibility)

| Item | Retensi data nol | HIPAA |
| ----- | ----- | ----- |
| Status | Layak (pembatasan berlaku untuk [Model yang dicakup](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)) | Tidak layak |
| Detail | Span memiliki kelayakan ZDR yang sama dengan fitur yang menghasilkannya. Organisasi HIPAA dapat mengekspor metadata. Span SDK dikirim langsung dari environment Anda ke exporter Anda. Setelah dikirim, data disimpan oleh layanan yang Anda pilih, di luar Anthropic, di bawah kontrol retensi dan akses layanan tersebut. | Organisasi HIPAA dapat mengekspor metadata. |

Endpoint yang berlaku:

* `/v1/messages`

Claude Managed Agents tidak memenuhi syarat untuk “zero data retention” (retensi data nol).
