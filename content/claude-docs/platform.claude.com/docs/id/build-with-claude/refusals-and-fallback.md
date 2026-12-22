---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 350050274a489d71a15c43204666cab575c42b826095b1e9e3ac2b9edb66f684
---

---
title: Penolakan dan fallback
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback
description: Kenali penolakan dari pengklasifikasi keamanan Claude dan coba ulang permintaan tersebut pada model fallback.
featureMetadata:
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-haiku-5-5
  supportedPlatforms:
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

[Beberapa model Claude](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#feature-availability) menyertakan “safety classifier” (pengklasifikasi keamanan) yang dapat menolak sebuah permintaan. Ketika hal itu terjadi, Anda menerima respons normal, bukan error, dengan `stop_reason: "refusal"`. `stop_details.category` (java, php: `stopDetails.category`; csharp, go: `StopDetails.Category`) pada respons tersebut menyebutkan area kebijakannya (lihat [Seperti apa penolakan itu](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#refusal-response)). Anda biasanya masih bisa mendapatkan jawaban dengan mengirimkan permintaan yang sama ke model Claude lain.

Untuk mencoba ulang di dalam satu permintaan, gunakan [fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#server-side-fallback), yang tersedia dalam beta di Claude API dan di [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed). Atur `fallbacks` (csharp, go: `Fallbacks`) ke `"default"`, dan API akan mencoba ulang permintaan yang ditolak pada model yang direkomendasikan Anthropic untuk kategori penolakannya:

<CodeGroup>
  ```bash cURL
  curl --fail-with-body -sS https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: server-side-fallback-2026-07-01" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-fable-5",
      "max_tokens": 1024,
      "fallbacks": "default",
      "messages": [{"role": "user", "content": "Hello, Claude"}]
    }'
  ```

  ```bash CLI
  ant beta:messages create \
    --model claude-fable-5 \
    --max-tokens 1024 \
    --message '{"role":"user","content":"Hello, Claude"}' \
    --fallbacks default \
    --beta server-side-fallback-2026-07-01
  ```

  ```python Python
  client = Anthropic()

  response = client.beta.messages.create(
      model="claude-fable-5",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
      fallbacks="default",
      betas=["server-side-fallback-2026-07-01"],
  )
  print(response.model)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.beta.messages.create({
    model: "claude-fable-5",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    fallbacks: "default",
    betas: ["server-side-fallback-2026-07-01"]
  });
  console.log(response.model);
  ```

  ```csharp C#
  AnthropicClient client = new();

  BetaMessage response = await client.Beta.Messages.Create(
      new()
      {
          Model = Messages::Model.ClaudeFable5,
          MaxTokens = 1024,
          Messages = [new BetaUserMessageParam { Content = "Hello, Claude" }],
          Fallbacks = new Default(),
          Betas = [AnthropicBeta.ServerSideFallback2026_07_01],
      }
  );

  Console.WriteLine(response.Model.Raw());
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Beta.Messages.New(context.Background(), anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeFable5,
  	MaxTokens: 1024,
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Hello, Claude")),
  	},
  	Fallbacks: anthropic.BetaFallbacksParamOfDefault(),
  	Betas:     []anthropic.AnthropicBeta{anthropic.AnthropicBetaServerSideFallback2026_07_01},
  })
  if err != nil {
  	panic(err)
  }

  fmt.Println(response.Model)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  BetaMessage response = client.beta().messages().create(MessageCreateParams.builder()
      .model(Model.CLAUDE_FABLE_5)
      .maxTokens(1024L)
      .addUserMessage("Hello, Claude")
      .fallbacksDefault()
      .addBeta(AnthropicBeta.SERVER_SIDE_FALLBACK_2026_07_01)
      .build());

  IO.println(response.model().asString());
  ```

  ```php PHP
  $client = new Client();

  $response = $client->beta->messages->create(
      model: Model::CLAUDE_FABLE_5,
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello, Claude']],
      fallbacks: 'default',
      betas: ['server-side-fallback-2026-07-01'],
  );

  echo $response->model, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_FABLE_5,
    max_tokens: 1024,
    messages: [{role: "user", content: "Hello, Claude"}],
    fallbacks: :default,
    betas: ["server-side-fallback-2026-07-01"]
  )

  puts response.model
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = BetaMessageParam::user("Hello, Claude");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeFable5)
      .max_tokens(1024)
      .messages([question])
      .fallbacks(BetaFallbacksParam::Default)
      .add_beta(AnthropicBeta::ServerSideFallback2026_07_01)
      .build();
  let response = client.beta().messages().create(params).await?;
  println!("{}", response.model);
  ```
</CodeGroup>

Jika kategori tersebut tidak memiliki model yang direkomendasikan, penolakan tetap berlaku. Penolakan juga tetap berlaku jika Anda tidak memiliki akses ke model yang direkomendasikan. Untuk Claude Mythos 5 dan Claude Haiku 5.5, yang tidak memiliki fallback sisi server, gunakan [fallback sisi klien dengan middleware SDK](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#client-side-fallback) atau [tulis percobaan ulang sendiri](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#manual-retry).

Untuk contoh lengkap dari awal hingga akhir, lihat [Resep fallback dan penagihan](https://platform.claude.com/cookbook/fable-5-fallback-billing-guide).

## Seperti apa penolakan itu

Penolakan adalah respons HTTP 200 yang berhasil dengan `stop_reason: "refusal"`:

```json
{
  "id": "msg_01XFUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "model": "claude-fable-5",
  "content": [],
  "stop_reason": "refusal",
  "stop_details": {
    "type": "refusal",
    "category": "cyber",
    "explanation": "This request was declined because it could enable cyber harm."
  },
  "usage": {
    "input_tokens": 412,
    "output_tokens": 0
  }
}
```

Penolakan dapat tiba sebelum output apa pun atau di tengah stream. Perlakukan output parsial apa pun sebagai tidak lengkap, dan buang kecuali percobaan ulang melanjutkannya.

Objek `stop_details` menjelaskan penolakan tersebut:

* **`category`:** menyebutkan area kebijakan yang memicu classifier.
* **`explanation`:** deskripsi yang dapat dibaca manusia, atau `null`. Teksnya tidak stabil, jadi tampilkan saja alih-alih mem-parse-nya.
* **`recommended_model`:** hanya ada pada permintaan yang menggunakan [fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#server-side-fallback), yang masih dalam beta. Jika model fallback terkena batas laju atau kelebihan beban, field ini dapat menyebutkan model untuk dicoba ulang secara langsung. Jika tidak, nilainya `null`. Ini adalah petunjuk, bukan jaminan.

`stop_details` sendiri bernilai `null` untuk setiap alasan berhenti selain `refusal`.

Tabel berikut mencantumkan kategori-kategori bernama. Ketika penolakan tidak terpetakan ke salah satunya, `category` bernilai `null`. Nilai `null` itu adalah nilai normal dan permanen, bukan placeholder.

| `category` | Artinya | Ditagih sebelum ada output |
| ----- | ----- | ----- |
| `"cyber"` | Permintaan dapat memungkinkan bahaya siber, seperti pengembangan malware atau exploit. Pekerjaan keamanan siber yang tidak berbahaya juga dapat memicu kategori ini. | Tidak |
| `"cryptanalysis"` | Permintaan dapat membantu riset yang bertujuan membobol kriptografi yang digunakan secara luas dan diterapkan dalam sistem dunia nyata, termasuk skema lama atau yang tidak lagi direkomendasikan. Kategori ini juga mencakup riset yang bertujuan memecahkan masalah matematika yang menjadi dasar kriptografi tersebut. Pekerjaan matematika dan keamanan siber yang tidak berbahaya juga dapat memicu kategori ini. [Cyber Verification Program](https://support.claude.com/en/articles/14604842) tidak mencabut penolakan ini.<br /><br />Kategori ini berlaku untuk Claude Fable 5.2, Claude Mythos 5.2, Claude Opus 5.6, Claude Opus 5.5, dan Claude Sonnet 5.6. | Tidak |
| `"bio"` | Permintaan dapat memungkinkan bahaya biologis, seperti metode laboratorium yang berbahaya. Pekerjaan ilmu hayati yang bermanfaat juga dapat memicu kategori ini. | Ya |
| `"frontier_llm"` | Permintaan mungkin melibatkan pekerjaan yang dapat mempercepat pengembangan AI frontier. Pekerjaan riset AI yang berdekatan juga dapat memicu kategori ini. | Ya |
| `"reasoning_extraction"` | Permintaan meminta model untuk mereproduksi penalaran internalnya dalam teks respons. Untuk mendapatkan penalaran dalam bentuk terstruktur, gunakan [pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking). Lihat [Simpan penalaran di blok thinking](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#keep-reasoning-in-thinking-blocks). | Ya |
| `"general_harms"` | Permintaan termasuk dalam area kebijakan penggunaan di luar kategori bernama lainnya. Pekerjaan yang tidak berbahaya juga dapat memicu kategori ini. | Tidak |

### Penolakan riset matematika

Claude Opus 5.6 dan Claude Sonnet 5.6 dapat menolak riset dalam kriptografi, matematika, dan ilmu komputer teoretis yang mungkin secara tidak langsung membantu membobol kriptografi yang sedang digunakan. Ini mencakup sebagian riset tidak berbahaya yang tampak tidak berkaitan dengan kriptografi. Apa yang dapat Anda harapkan bergantung pada bidangnya:

* **Sering ditolak:** Riset dalam kriptografi, teori bilangan, teori kompleksitas, dan algoritma kuantum
* **Terkadang ditolak:** Riset dalam bidang seperti geometri aljabar dan kombinatorika, serta mungkin bidang lain yang menjadi landasan kriptografi modern
* **Seharusnya berfungsi seperti biasa:** Tugas kuliah matematika, matematika terapan, dan rekayasa kriptografi rutin

Penolakan riset matematika memiliki kategori `"cryptanalysis"`. Anda dapat [mencobanya kembali pada model lain](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#picking-a-fallback-approach). Claude Opus 5.5 dan Claude Sonnet 5.5 lebih jarang menolak riset semacam ini. Dengan [`fallbacks: "default"`](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/server-side-fallback/requests#default-routing), kategori ini dirutekan dari Claude Opus 5.6 ke Claude Opus 5.5 dan dari Claude Sonnet 5.6 ke Claude Sonnet 5.5.

### Simpan penalaran di blok thinking

Setiap [model dengan pengklasifikasi keamanan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#feature-availability) mungkin mengembalikan penolakan `reasoning_extraction`. Penyebab umumnya adalah prompt yang meminta model untuk menaruh pemikiran atau penalarannya di output, baik secara verbatim maupun dalam format tetap. Berikut contoh-contoh umum:

* Bagian `<thinking>`, `<reasoning>`, atau scratchpad yang diisi model sebelum menjawab
* Field `reasoning`, `thinking`, atau `trace` dalam output JSON atau dalam input alat
* Catatan pribadi model, atau log berjalan dari penalarannya
* Penalaran yang diminta secara verbatim atau secara lengkap

Kata-kata tersebut dapat berada di prompt sistem, skill, atau deskripsi alat, jadi periksa juga bagian-bagian itu. Giliran asisten sebelumnya dan contoh dalam prompt yang menampilkan penalaran dalam tag, seperti `<thinking>`, juga dapat memicu penolakan ini.

Kategori ini tidak memiliki model fallback yang direkomendasikan, jadi ubah prompt alih-alih mencoba ulang permintaan. Anda tetap dapat memperoleh penjelasan atau ringkasan:

* **Agar Claude menjelaskan jawabannya:** Mintalah penjelasan singkat, bukti di balik suatu hasil, atau ringkasan tindakan yang diambilnya.
* **Untuk melihat ringkasan penalaran Claude:** Atur `thinking: {"type": "adaptive", "display": "summarized"}` dan baca [blok `thinking`](https://platform.claude.com/docs/id/build-with-claude/thinking#summarized-thinking).

Jika permintaan yang sudah diubah kata-katanya masih ditolak, [hubungi dukungan](https://support.claude.com/en/articles/9015913-how-to-get-support) dan sertakan [ID permintaan](https://platform.claude.com/docs/id/api/errors#request-id).

## Cara penolakan ditagih

Aturan penagihan ini berlaku di setiap platform.

**Penolakan sebelum ada output:** Untuk mengganggu upaya menghindari perlindungan Anthropic dalam skala besar, penolakan yang tiba sebelum ada output ditagih ketika `stop_details.category`-nya adalah `"bio"`, `"frontier_llm"`, atau `"reasoning_extraction"`. Ini adalah kategori-kategori tempat Anthropic mengukur volume false positive yang rendah, per September 2026. Penolakan ini ditagih seperti permintaan lainnya, dengan tarif model yang menjalankannya. Penolakan sebelum ada output dalam kategori lain, atau dengan kategori `null`, tidak ditagih. Bagaimanapun juga, `content` kosong dan jumlah token muncul di `usage`. Permintaan tersebut tetap dihitung terhadap batas laju Anda.

**Penolakan di tengah stream:** Penolakan di tengah stream menagih token input dan output yang sudah di-stream dengan tarif normal.

**Fallback:** Saat Anda menggunakan fallback, penolakan yang memicunya ditagih, selain permintaan fallback itu sendiri, jika penolakan tersebut terjadi di tengah stream atau termasuk dalam salah satu kategori yang ditagih. [Kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) mengompensasi cache miss prompt pada permintaan fallback, sehingga Anda tidak membayar untuk meng-cache percakapan dua kali. Penolakan Claude Mythos 5 atau Claude Haiku 5.5 tidak membawa kredit fallback, sehingga fallback setelahnya membayar biaya penuh untuk menulis cache prompt model fallback. Untuk cara fallback sisi server melaporkan setiap percobaan, lihat [Penagihan dan batas laju](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#billing-and-rate-limits).

Kategori yang ditagih dapat berubah seiring Anthropic terus mengukur dan menyempurnakan tingkat positif palsu pengamanannya. Kolom **Ditagih sebelum ada output** dalam [tabel kategori penolakan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#refusal-response) mencantumkan kategori yang ditagih.

## Memilih pendekatan fallback

Ada tiga cara untuk mencoba ulang permintaan yang ditolak pada model lain. Cara yang tepat bergantung pada di mana Anda menjalankannya dan seberapa banyak kontrol yang Anda butuhkan.

| Situasi Anda | Gunakan | Mengapa |
| ----- | ----- | ----- |
| Claude API atau Claude Models on Google Cloud (Anthropic managed), pengaturan paling sederhana | [Fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#server-side-fallback) | Satu permintaan, satu respons. API menangani percobaan ulang. |
| Platform apa pun, menggunakan SDK Anthropic | [Fallback sisi klien dengan middleware SDK](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#client-side-fallback) | Konfigurasikan sekali pada klien. Percobaan ulang terjadi secara otomatis. |
| HTTP mentah atau logika percobaan ulang kustom | [Percobaan ulang manual](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#manual-retry) dengan [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) | Kontrol penuh. Kredit fallback menekan biaya. |

Fallback sisi server dan middleware SDK menerapkan kredit fallback untuk Anda. Anda hanya memerlukan halaman [Kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) ketika Anda membangun percobaan ulang sendiri. Claude Mythos 5 dan Claude Haiku 5.5 tidak memiliki fallback sisi server maupun kredit fallback, jadi gunakan middleware SDK atau percobaan ulang manual.

## Fallback sisi server

Fallback sisi server mencoba ulang permintaan yang ditolak di dalam satu panggilan API. Dalam mode default, ketika model utama menolak dan kategori penolakan memiliki fallback yang direkomendasikan yang dapat Anda akses, API menjalankan permintaan yang sama pada model yang direkomendasikan Anthropic untuk kategori tersebut. Sebagai gantinya, Anda dapat [menyebutkan hingga tiga model fallback Anda sendiri](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#naming-your-own-fallback-models). Dengan cara mana pun, Anda mendapatkan kembali satu respons yang menyebutkan model yang menjawab, sehingga pengguna Anda mendapatkan jawaban dalam satu perjalanan bolak-balik.

<Note>
  Fallback sisi server tersedia dalam beta di Claude API dan di [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed). Pada platform tanpa fallback sisi server, gunakan [fallback sisi klien dengan middleware SDK](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#client-side-fallback) sebagai gantinya.
</Note>

Parameter `fallbacks` tidak didukung di [Message Batches API](https://platform.claude.com/docs/id/build-with-claude/batch-processing). Claude Mythos 5 dan Claude Haiku 5.5 tidak memiliki fallback sisi server: dengan `fallbacks: "default"`, permintaan yang ditolak tetap ditolak, dan daftar model fallback mengembalikan error 400.

### Membuat permintaan

Atur parameter `fallbacks` (csharp, go: `Fallbacks`) ke string `"default"` dan kirim header beta `server-side-fallback-2026-07-01`. Perutean default ini memilih fallback yang direkomendasikan untuk model Anda dan kategori penolakannya. Anda tidak perlu memelihara daftar model saat rekomendasi berubah.

<CodeGroup>
  ```bash cURL
  curl --fail-with-body -sS https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: server-side-fallback-2026-07-01" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-fable-5",
      "max_tokens": 1024,
      "fallbacks": "default",
      "messages": [{"role": "user", "content": "Hello, Claude"}]
    }'
  ```

  ```bash CLI
  ant beta:messages create \
    --model claude-fable-5 \
    --max-tokens 1024 \
    --message '{"role":"user","content":"Hello, Claude"}' \
    --fallbacks default \
    --beta server-side-fallback-2026-07-01
  ```

  ```python Python
  client = Anthropic()

  response = client.beta.messages.create(
      model="claude-fable-5",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
      fallbacks="default",
      betas=["server-side-fallback-2026-07-01"],
  )

  # Entri fallback_message dalam usage.iterations berarti model fallback dijalankan;
  # pasangkan dengan stop_reason untuk memastikan fallback yang melayani respons.
  fallback_ran = any(
      iteration.type == "fallback_message"
      for iteration in response.usage.iterations or []
  )
  served_by_fallback = fallback_ran and response.stop_reason != "refusal"

  print(
      json.dumps(
          {
              "stop_reason": response.stop_reason,
              "model": response.model,
              "served_by_fallback": served_by_fallback,
          }
      )
  )
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.beta.messages.create({
    model: "claude-fable-5",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    fallbacks: "default",
    betas: ["server-side-fallback-2026-07-01"]
  });

  // Entri fallback_message di usage.iterations berarti model fallback telah dijalankan;
  // periksa bersama stop_reason untuk memastikan fallback yang melayani respons.
  const { stop_reason, model, usage } = response;
  const servedByFallback =
    (usage.iterations ?? []).some((entry) => entry.type === "fallback_message") &&
    stop_reason !== "refusal";

  console.log(
    JSON.stringify({
      stop_reason,
      model,
      served_by_fallback: servedByFallback
    })
  );
  ```

  ```csharp C#
  AnthropicClient client = new();

  var response = await client.Beta.Messages.Create(
      new()
      {
          Model = Messages::Model.ClaudeFable5,
          MaxTokens = 1024,
          Messages = [new BetaUserMessageParam { Content = "Hello, Claude" }],
          Fallbacks = new Default(),
          Betas = [AnthropicBeta.ServerSideFallback2026_07_01],
      }
  );

  // Entri fallback_message di usage.iterations berarti model fallback dijalankan;
  // pasangkan dengan stop_reason untuk memastikan fallback yang melayani respons.
  bool fallbackRan = (response.Usage.Iterations ?? []).Any(iteration =>
      iteration.TryPickBetaFallbackMessageIterationUsage(out _)
  );
  bool servedByFallback =
      fallbackRan && response.StopReason?.Value() != BetaStopReason.Refusal;

  Console.WriteLine(
      JsonSerializer.Serialize(
          new
          {
              stop_reason = response.StopReason?.Raw(),
              model = response.Model.Raw(),
              served_by_fallback = servedByFallback,
          }
      )
  );
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Beta.Messages.New(context.Background(), anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeFable5,
  	MaxTokens: 1024,
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Hello, Claude")),
  	},
  	Fallbacks: anthropic.BetaFallbacksParamOfDefault(),
  	Betas:     []anthropic.AnthropicBeta{anthropic.AnthropicBetaServerSideFallback2026_07_01},
  })
  if err != nil {
  	panic(err)
  }

  // Entri fallback_message di usage.iterations berarti model fallback dijalankan;
  // pasangkan dengan stop_reason untuk memastikan fallback yang melayani respons.
  fallbackRan := slices.ContainsFunc(
  	response.Usage.Iterations,
  	func(iteration anthropic.BetaIterationsUsageItemUnion) bool {
  		_, isFallback := iteration.AsAny().(anthropic.BetaFallbackMessageIterationUsage)
  		return isFallback
  	},
  )
  servedByFallback := fallbackRan && response.StopReason != anthropic.BetaStopReasonRefusal

  summary, err := json.Marshal(struct {
  	StopReason       anthropic.BetaStopReason `json:"stop_reason"`
  	Model            anthropic.Model          `json:"model"`
  	ServedByFallback bool                     `json:"served_by_fallback"`
  }{response.StopReason, response.Model, servedByFallback})
  if err != nil {
  	panic(err)
  }
  fmt.Println(string(summary))
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  BetaMessage response = client.beta().messages().create(
      MessageCreateParams.builder()
          .model(Model.CLAUDE_FABLE_5)
          .maxTokens(1024L)
          .addUserMessage("Hello, Claude")
          .fallbacksDefault()
          .addBeta(AnthropicBeta.SERVER_SIDE_FALLBACK_2026_07_01)
          .build()
  );

  // Entri usage fallback_message berarti model fallback yang menghasilkan
  // respons; alasan berhenti refusal berarti tidak ada model yang melayaninya.
  List<BetaUsage.Iteration> iterations =
      response.usage().iterations().orElse(List.of());
  boolean servedByFallback =
      iterations.stream().anyMatch(BetaUsage.Iteration::isFallbackMessage)
          && response.stopReason().filter(BetaStopReason.REFUSAL::equals).isEmpty();

  IO.println("""
      {"stop_reason":"%s","model":"%s","served_by_fallback":%b}\
      """.formatted(
      response.stopReason().map(BetaStopReason::asString).orElse("null"),
      response.model().asString(),
      servedByFallback));
  ```

  ```php PHP
  $client = new Client();

  $response = $client->beta->messages->create(
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello, Claude']],
      model: Model::CLAUDE_FABLE_5,
      fallbacks: 'default',
      betas: ['server-side-fallback-2026-07-01'],
  );

  // Entri fallback_message di usage.iterations berarti model fallback dijalankan;
  // pasangkan dengan stop_reason untuk memastikan fallback yang melayani respons.
  $iterations = $response->usage->iterations ?? [];
  $servedByFallback = array_any($iterations, fn($entry) => $entry->type === 'fallback_message')
      && $response->stopReason !== 'refusal';

  echo json_encode([
      'stop_reason' => $response->stopReason,
      'model' => $response->model,
      'served_by_fallback' => $servedByFallback,
  ]), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_FABLE_5,
    max_tokens: 1024,
    messages: [{role: "user", content: "Hello, Claude"}],
    fallbacks: :default,
    betas: ["server-side-fallback-2026-07-01"]
  )

  # Entri fallback_message di usage.iterations berarti model fallback dijalankan;
  # pasangkan dengan stop_reason untuk memastikan fallback yang melayani respons.
  iterations = response.usage.iterations || []
  served_by_fallback = iterations.any? { it.type == :fallback_message } &&
    response.stop_reason != :refusal

  stop_reason = response.stop_reason
  model = response.model
  puts JSON.generate({stop_reason:, model:, served_by_fallback:})
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = BetaMessageParam::user("Hello, Claude");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeFable5)
      .max_tokens(1024)
      .messages([question])
      .fallbacks(BetaFallbacksParam::Default)
      .add_beta(AnthropicBeta::ServerSideFallback2026_07_01)
      .build();
  let response = client.beta().messages().create(params).await?;

  // Entri fallback_message di usage.iterations berarti model fallback telah dijalankan;
  // padukan dengan stop_reason untuk memastikan fallback yang melayani respons.
  let iterations = response.usage.iterations.unwrap_or_default();
  let fallback_ran = iterations
      .iter()
      .any(|iteration| matches!(iteration, BetaIterationsUsageItem::FallbackMessage(_)));
  let served_by_fallback = fallback_ran && response.stop_reason != Some(BetaStopReason::Refusal);

  if let Some(stop_reason) = &response.stop_reason {
      println!("stop_reason: {stop_reason}");
  }
  println!("model: {}", response.model);
  println!("served_by_fallback: {served_by_fallback}");
  ```
</CodeGroup>

Anthropic menetapkan perlindungan untuk setiap model secara individual dan untuk setiap kategori kebijakan, sesuai dengan kemampuan model: tergantung kategorinya, permintaan yang ditandai mungkin dialihkan ke model yang kurang mampu atau ditolak. Mode `"default"` mengodekan rekomendasi per model dan per kategori ini untuk Anda, sehingga permintaan yang ditolak dicoba ulang pada model yang direkomendasikan Anthropic untuk kategori tersebut. Fallback terlihat dalam kedua cara: respons menyebutkan model yang melayaninya, dan blok konten `fallback` menandai peralihannya.

Perutean diterapkan di sisi server dan tidak dipublikasikan untuk setiap model di [Models API](https://platform.claude.com/docs/id/api/models/list). Untuk melihat model mana yang melayani permintaan yang ditolak, periksa field `model` tingkat atas respons dan cari entri `fallback_message` di `usage.iterations`, seperti yang dilakukan contoh-contoh di halaman ini.

Perhatikan batasan-batasan berikut:

* **Error:** Hanya penolakan pengklasifikasi keamanan yang memicu fallback. API mengembalikan error batas laju, error kelebihan beban, atau error server pada model yang diminta apa adanya.
* **Gambar berukuran berlebih:** Perutean default melewati model fallback yang akan mengubah ukuran gambar bertanda `"oversized_image": "error"`. Anda tidak mendapatkan [penolakan gambar berukuran berlebih](https://platform.claude.com/docs/id/build-with-claude/vision-coordinates#oversized-image-error) di awal untuk model yang tidak Anda pilih.
* **Thread pesan:** Pada sebuah thread, API [mungkin melewati model fallback](https://platform.claude.com/docs/id/build-with-claude/message-threads#fallbacks). Tool runner beta SDK [menggunakan thread secara default](https://platform.claude.com/docs/id/build-with-claude/message-threads#sdk-helper-handles).

<Note>
  Header beta harus membawa tepat tanggal `2026-07-01`, yang mendukung baik `"default"` maupun bentuk daftar eksplisit, atau `2026-06-01`, yang hanya menerima bentuk daftar eksplisit. Dengan nilai `server-side-fallback-*` lainnya, parameter `fallbacks` ditolak dengan error 400. Jika Anda membangun berdasarkan pratinjau fitur ini yang lebih awal, perbarui header beta serta bentuk permintaan dan respons secara bersamaan ke yang ada di halaman ini.
</Note>

### Menyebutkan model fallback Anda sendiri

Alih-alih perutean default, Anda dapat mengatur `fallbacks` (csharp, go: `Fallbacks`) ke daftar hingga tiga model. Ketika model yang diminta menolak, API menjalankan model berikutnya dalam rantai pada permintaan yang sama. Gunakan bentuk ini ketika Anda ingin mengontrol dengan tepat model mana yang melayani permintaan yang ditolak, seperti mengunci model yang telah dikualifikasi oleh aplikasi Anda. Penolakan `general_harms` atau `reasoning_extraction` dapat tetap berlaku bahkan ketika Anda menyebutkan model fallback. Untuk `reasoning_extraction`, [ubah prompt](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#keep-reasoning-in-thinking-blocks) sebagai gantinya.

Model fallback yang disebutkan dihitung dalam [pemeriksaan gambar berukuran terlalu besar](https://platform.claude.com/docs/id/build-with-claude/vision-coordinates#oversized-image-error). Permintaan yang blok gambarnya mengatur `"oversized_image": "error"` diperiksa di awal terhadap model yang diminta dan setiap fallback yang disebutkan. Permintaan ditolak jika salah satu dari mereka akan mengubah ukuran gambar tersebut, dan target penskalaan ulang yang dilaporkan dalam penolakan itu sesuai untuk semuanya.

Baris yang disorot adalah satu-satunya perbedaan dari permintaan perutean default.

<CodeGroup>
  ```bash cURL
  curl --fail-with-body -sS https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: server-side-fallback-2026-07-01" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-fable-5",
      "max_tokens": 1024,
      "fallbacks": [{"model": "claude-opus-4-8"}],
      "messages": [{"role": "user", "content": "Hello, Claude"}]
    }'
  ```

  ```bash CLI
  ant beta:messages create \
    --model claude-fable-5 \
    --max-tokens 1024 \
    --message '{"role":"user","content":"Hello, Claude"}' \
    --fallbacks '[{"model":"claude-opus-4-8"}]' \
    --beta server-side-fallback-2026-07-01
  ```

  ```python Python
  client = Anthropic()

  response = client.beta.messages.create(
      model="claude-fable-5",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
      fallbacks=[{"model": "claude-opus-4-8"}],
      betas=["server-side-fallback-2026-07-01"],
  )
  print(response.model)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.beta.messages.create({
    model: "claude-fable-5",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    fallbacks: [{ model: "claude-opus-4-8" }],
    betas: ["server-side-fallback-2026-07-01"]
  });
  console.log(response.model);
  ```

  ```csharp C#
  AnthropicClient client = new();

  BetaMessage response = await client.Beta.Messages.Create(
      new()
      {
          Model = Messages::Model.ClaudeFable5,
          MaxTokens = 1024,
          Messages = [new BetaUserMessageParam { Content = "Hello, Claude" }],
          Fallbacks = new([new(Messages::Model.ClaudeOpus4_8)]),
          Betas = [AnthropicBeta.ServerSideFallback2026_07_01],
      }
  );

  Console.WriteLine(response.Model.Raw());
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Beta.Messages.New(context.Background(), anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeFable5,
  	MaxTokens: 1024,
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Hello, Claude")),
  	},
  	Fallbacks: anthropic.BetaFallbacksParamUnion{
  		OfBetaFallbackArray: []anthropic.BetaFallbackParam{{Model: anthropic.ModelClaudeOpus4_8}},
  	},
  	Betas: []anthropic.AnthropicBeta{anthropic.AnthropicBetaServerSideFallback2026_07_01},
  })
  if err != nil {
  	panic(err)
  }

  fmt.Println(response.Model)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  BetaMessage response = client.beta().messages().create(MessageCreateParams.builder()
      .model(Model.CLAUDE_FABLE_5)
      .maxTokens(1024L)
      .addUserMessage("Hello, Claude")
      .fallbacksOfFallbackParams(List.of(BetaFallbackParam.builder()
          .model(Model.CLAUDE_OPUS_4_8)
          .build()))
      .addBeta(AnthropicBeta.SERVER_SIDE_FALLBACK_2026_07_01)
      .build());

  IO.println(response.model().asString());
  ```

  ```php PHP
  $client = new Client();

  $response = $client->beta->messages->create(
      model: Model::CLAUDE_FABLE_5,
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello, Claude']],
      fallbacks: [['model' => 'claude-opus-4-8']],
      betas: ['server-side-fallback-2026-07-01'],
  );

  echo $response->model, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_FABLE_5,
    max_tokens: 1024,
    messages: [{role: "user", content: "Hello, Claude"}],
    fallbacks: [{model: Anthropic::Model::CLAUDE_OPUS_4_8}],
    betas: ["server-side-fallback-2026-07-01"]
  )

  puts response.model
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = BetaMessageParam::user("Hello, Claude");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeFable5)
      .max_tokens(1024)
      .messages([question])
      .fallbacks([BetaFallbackParam::new(Model::ClaudeOpus4_8)])
      .add_beta(AnthropicBeta::ServerSideFallback2026_07_01)
      .build();
  let response = client.beta().messages().create(params).await?;
  println!("{}", response.model);
  ```
</CodeGroup>

Beberapa aturan berlaku untuk daftar `fallbacks`:

* Entri dicoba secara berurutan. Setiap entri harus berbeda dari entri lainnya dan dari model yang diminta.
* Setiap entri harus merupakan salah satu target yang diizinkan untuk model yang diminta. Dengan header beta diatur, daftar tersebut dipublikasikan sebagai `allowed_fallback_models` pada [entri model di Models API](https://platform.claude.com/docs/id/api/beta/models/list).
* Setiap entri menyebutkan `model` dan dapat menimpa `max_tokens`, `thinking`, `output_config`, dan `speed` hanya untuk percobaan tersebut.
* Permintaan harus valid sebagai permintaan langsung ke setiap model yang disebutkan, atau API menolaknya di awal. Dengan header `server-side-fallback-2026-07-01`, `speed`, `output_config.effort`, `output_config.task_budget`, dan tipe `thinking` pada permintaan adalah pengecualiannya. Jika model fallback tidak mendukung salah satu nilai tersebut, percobaannya menggunakan default model tersebut. API juga dapat menerima skema yang tidak dapat diberlakukannya pada model fallback. Dalam hal itu, tidak ada percobaan yang berjalan pada model tersebut atau pada entri berikutnya, dan Anda menerima penolakan. Lihat [Output terstruktur dan penggunaan alat ketat](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#structured-outputs-and-strict-tool-use).
* Ketika permintaan Claude Sonnet 5.5 dengan [`thinking: {"type": "between_tools"}`](https://platform.claude.com/docs/id/build-with-claude/thinking#turning-thinking-off) dialihkan ke Claude Sonnet 5 dengan header tersebut, percobaan berjalan dengan `thinking: {"type": "disabled"}` dan `display: "omitted"` sebagai gantinya.
* Dengan header `server-side-fallback-2026-06-01`, model fallback yang tidak mendukung `speed: "fast"` pada permintaan berjalan dengan kecepatan standar. Untuk nilai `thinking` atau `output_config` yang tidak didukung, atur seluruh field tersebut pada entri model.
* Sama seperti mode default, hanya penolakan oleh pengklasifikasi keamanan yang memicu fallback. Batas laju, kelebihan beban, atau error server pada model yang diminta dikembalikan kepada Anda apa adanya.
* Jika model fallback terkena batas laju atau kelebihan beban, API mengembalikan penolakan sebelumnya dan tidak mencoba entri berikutnya. Pada batas “fast mode” (mode cepat), percobaan dapat [berjalan dengan kecepatan standar](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#with-server-side-fallback) sebagai gantinya. Field `stop_details.recommended_model` pada penolakan tersebut menyebutkan model untuk dicoba ulang secara langsung. Sesuaikan batas laju model fallback dengan penolakan yang Anda perkirakan.

Respons memiliki bentuk yang sama di kedua mode: model yang melayani giliran muncul di field `model` tingkat atas, blok konten `fallback` menandai serah terima, dan `usage.iterations` mencatat setiap percobaan.

### Apa yang terkandung dalam respons

Respons terlihat seperti pesan lainnya, dengan dua tambahan:

* Field `model` tingkat atas melaporkan model yang menghasilkan pesan yang dikembalikan, baik itu model yang diminta maupun fallback.

* Blok konten `fallback` menandai setiap titik di `content` tempat output satu model beralih ke model berikutnya: `{"type": "fallback", "from": {"model": ...}, "to": {"model": ...}, "trigger": {"type": "refusal", "category": ...}}`.

  * `from.model` menggemakan string model yang Anda kirim ketika hop yang menolak adalah model yang diminta.
  * `to.model` selalu merupakan ID yang telah di-resolve dari model yang melanjutkan.
  * `trigger` mencatat alasan `from.model` menolak: `type` bernilai `"refusal"`, dan `category` adalah [`stop_details.category`](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#refusal-response) dari penolakan tersebut, yang dapat bernilai `null`.

Pada penolakan sebelum output apa pun, blok `fallback` adalah blok konten pertama. Misalnya, ketika Claude Fable 5 menolak permintaan yang daftar `fallbacks`-nya menyebutkan Claude Opus 4.8:

```json
{
  "id": "msg_01XFUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "model": "claude-opus-4-8",
  "content": [
    {
      "type": "fallback",
      "from": { "model": "claude-fable-5" },
      "to": { "model": "claude-opus-4-8" },
      "trigger": { "type": "refusal", "category": "cyber" }
    },
    { "type": "text", "text": "Hi! How can I help you today?" }
  ],
  "stop_reason": "end_turn",
  "stop_details": null,
  "usage": {
    "input_tokens": 412,
    "output_tokens": 264,
    "cache_read_input_tokens": 0,
    "cache_creation_input_tokens": 0,
    "iterations": [
      {
        "type": "message",
        "model": "claude-fable-5",
        "input_tokens": 535,
        "output_tokens": 0,
        "cache_read_input_tokens": 0,
        "cache_creation_input_tokens": 0
      },
      {
        "type": "fallback_message",
        "model": "claude-opus-4-8",
        "input_tokens": 412,
        "output_tokens": 264,
        "cache_read_input_tokens": 0,
        "cache_creation_input_tokens": 0
      }
    ]
  }
}
```

Array `usage.iterations` mencatat setiap percobaan. Model yang menolak muncul sebagai entri `message` biasa, dan model yang melayani giliran muncul sebagai entri `fallback_message`. Jika setiap model dalam rantai menolak, responsnya adalah penolakan model terakhir, dengan entri `message` untuk setiap hop sebelumnya dan entri `fallback_message` untuk yang terakhir.

[Perutean persisten](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#sticky-routing) dapat mengirim giliran berikutnya langsung ke model fallback. Giliran seperti itu tidak membawa blok konten `fallback`, karena tidak ada model yang menolak giliran tersebut. Identifikasi melalui entri `fallback_message` di `usage.iterations`, tidak adanya entri `message` untuk model yang diminta, dan field `model` pada respons.

### Melanjutkan percakapan

Pada giliran berikutnya, kirim kembali konten asisten sebagaimana Anda menerimanya. Setelah fallback di tengah output, `content` dapat menyertakan tipe blok yang dihasilkan model yang menolak sebelum serah terima. Tabel berikut membahas mana yang dipertahankan dan mana yang dibuang ketika Anda menggemakan giliran tersebut.

| Tipe blok | Pada giliran berikutnya |
| ----- | ----- |
| `fallback` | Pertahankan tepat di tempat ia muncul. API menggunakan posisinya untuk memvalidasi blok thinking di sekitarnya, sehingga permintaan yang menggemakan blok thinking dari kedua sisi batas ditolak jika blok ini dihilangkan atau dipindahkan. |
| `text` | Pertahankan. |
| Blok apa pun setelah blok `fallback` terakhir | Pertahankan. |
| `thinking`, `redacted_thinking`, atau `connector_text` sebelum blok `fallback` terakhir | Buang. |
| `tool_use` sisi klien sebelum blok `fallback` terakhir | Buang. |
| `server_tool_use` sebelum blok `fallback` terakhir | Pertahankan jika berpasangan dengan hasilnya. Buang jika tidak memiliki hasil yang cocok. |

<Note>
  Blok `connector_text` membawa teks narasi yang disertakan oleh beberapa respons yang menggunakan alat di antara panggilan alat.
</Note>

### Streaming

Pada permintaan streaming, percobaan ulang terjadi pada stream yang sama, dan tidak ada yang sudah Anda terima menjadi tidak valid. Apa yang Anda lihat bergantung pada kapan penolakan terjadi.

**Ketika penolakan terjadi sebelum ada output:**

* `message_start` menyebutkan model fallback, dan blok `fallback` adalah blok konten pertama.
* Karena `message_start` menunggu percobaan fallback dimulai, waktu hingga byte pertama mencakup percobaan yang ditolak.

**Ketika penolakan terjadi di tengah output:**

* Blok konten yang terbuka ditutup, dan blok `fallback` (pasangan `content_block_start` dan `content_block_stop` biasa tanpa delta) menandai batasnya.
* Model fallback melanjutkan dari output parsial. Hanya blok `text` dari output parsial yang diteruskan ke model fallback sebagai konteks. Tipe blok lain tetap berada di `content`. Permintaan dengan skema mungkin tidak mendapatkan fallback pada titik ini. Lihat [Output terstruktur dan penggunaan alat ketat](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#structured-outputs-and-strict-tool-use).
* `message_start` sudah menyebutkan model yang diminta, jadi baca model yang melayani dari `to.model` pada blok `fallback` dan dari entri `fallback_message` di `usage.iterations` pada `message_delta` terakhir.

### Respons non-streaming

Pada permintaan non-streaming, penolakan di tengah output berperilaku berbeda: respons menghilangkan output parsial model yang menolak, dan model fallback menjawab tanpa output tersebut sebagai konteks. Hasilnya terlihat seperti penolakan sebelum ada output, dengan blok `fallback` di urutan pertama. Percobaan yang ditolak dan token output-nya tetap muncul di `usage.iterations`.

### Penolakan selama penggunaan alat

Anda menerima penolakan, tanpa percobaan fallback lebih lanjut, dalam kasus-kasus berikut:

* Model memanggil alat server (misalnya, pencarian web atau eksekusi kode) atau alat MCP dan menolak setelah alat tersebut berjalan dalam permintaan yang sama. Ini berlaku dengan atau tanpa streaming.
* Pada stream, model menolak saat blok tool-use klien, server, atau MCP masih terbuka.

Penolakan tersebut biasanya membawa token [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) untuk percobaan ulang yang Anda kirim sendiri.

Panggilan alat dari permintaan sebelumnya tidak menghalangi fallback. Dalam kasus lain, permintaan non-streaming tanpa skema tetap melakukan fallback bahkan ketika penolakan memotong panggilan alat. API membersihkan pekerjaan parsial dan mencoba ulang sebelum merespons.

### Output terstruktur dan penggunaan alat ketat

Dengan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) atau [penggunaan alat ketat](https://platform.claude.com/docs/id/agents-and-tools/tool-use/strict-tool-use), Anda dapat menerima penolakan tanpa percobaan fallback lebih lanjut. Ini berlaku ketika model yang diminta atau model fallback lebih baru dari Claude 5.5.

Kasus-kasus berikut berlaku dengan atau tanpa streaming:

* Penolakan terjadi setelah output yang tidak cocok dengan skema Anda. Jika output tersebut adalah panggilan alat, penolakan tidak membawa token [kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit). Jika berupa output JSON, menukarkan token dapat mengembalikan error 400. Jika demikian, kirim permintaan tanpa token tersebut. Alat server kemudian berjalan lagi.
* Model yang diminta menerima skema Anda, tetapi API tidak dapat memberlakukannya pada model fallback. Misalnya, skema memiliki [kata kunci yang bukan bagian dari JSON Schema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/later-models#schema-keywords), atau permintaan melebihi [batas skema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#explicit-limits) model tersebut. API tidak menolak permintaan seperti itu di awal.

Kasus-kasus berikut hanya berlaku pada stream:

* Penolakan memotong panggilan alat ketat.
* Stream telah mengirimkan teks, dan permintaan memiliki format output JSON.

Jika permintaan memiliki skema dan model yang diminta adalah model Claude 5.5 atau yang lebih awal, aturan-aturan berikut juga berlaku:

* Permintaan melakukan fallback ke model yang lebih baru dari Claude 5.5 hanya jika Anda mencantumkan model tersebut di `fallbacks`. Percobaan tersebut mengikuti aturan model itu, sehingga dapat berhenti dengan [`schema_enforcement_failed`](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/output-that-never-matches).
* Dengan `fallbacks: "default"`, API melewati [model yang lebih baru dari Claude 5.5](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/later-models), sehingga penolakan dapat tetap berlaku.
* Jika Anda mencantumkan model yang lebih baru dari Claude 5.5 dan permintaan memiliki alat server ketat selain eksekusi kode, API mengembalikan error 400.

### Penagihan dan batas laju

Setiap percobaan mengikuti aturan di [Cara penolakan ditagih](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#how-refusals-are-billed), dengan tarif model yang menjalankannya. Percobaan yang menolak sebelum menghasilkan output apa pun hanya ditagih jika kategori penolakannya termasuk yang ditagih, dan tokennya tetap dilaporkan pada entri `usage.iterations`-nya. Setiap percobaan yang menghasilkan output, termasuk yang menolak di tengah responsnya, ditagih secara terpisah. Array `usage.iterations` adalah catatan per-percobaan dari apa yang ditagihkan kepada Anda. Jumlah `usage` tingkat atas hanya menggambarkan percobaan yang menghasilkan pesan yang dikembalikan. Token dari model yang berbeda tidak pernah dijumlahkan ke dalam satu field.

Setiap percobaan yang berjalan, termasuk yang menolak, dihitung terhadap batas laju modelnya sendiri.

### Perutean persisten

Setelah percakapan mengalami fallback, API mencatat model mana yang melayaninya. Permintaan berikutnya untuk percakapan tersebut yang menyertakan `fallbacks` langsung menuju model fallback itu, tanpa menjalankan model yang diminta. Ini menghindari pembayaran untuk percobaan yang dapat diprediksi akan ditolak lagi pada setiap giliran.

Beberapa sifat keputusan perutean:

* Disimpan selama kurang lebih 1 jam dan dicakup ke organisasi Anda.
* Disimpan sebagai hash konten dari prefiks percakapan ditambah model yang melayaninya. Konten pesan itu sendiri tidak disimpan.
* Bersifat best-effort, sehingga kode Anda harus menangani kemungkinan model yang diminta dicoba lagi kapan saja.

Perutean persisten berlaku untuk permintaan streaming maupun non-streaming. Pada permintaan streaming, keputusan perutean dibuat sebelum stream dibuka, sehingga field `model` pada event `message_start` sudah membawa ID model fallback.

## Fallback sisi klien dengan middleware SDK

SDK Python, TypeScript, C#, Go, Java, PHP, dan Ruby menyertakan middleware refusal-fallback. Anda mengonfigurasinya sekali pada klien dengan daftar model fallback Anda. Panggilan melalui `client.beta.messages` (csharp, go: `client.Beta.Messages`; java: `client.beta().messages()`; php: `$client->beta->messages`) kemudian mencoba ulang permintaan yang ditolak secara otomatis, di platform apa pun. Middleware juga mengirim header beta `fallback-credit-2026-07-01` pada setiap permintaan yang ditanganinya, sehingga percobaan ulang dihitung ulang harganya tanpa penyiapan per permintaan. Penolakan Claude Mythos 5 atau Claude Haiku 5.5 tidak membawa kredit fallback, sehingga percobaan ulang setelahnya membayar biaya penuh untuk menulis cache prompt model fallback.

### Menyiapkannya

Berikan `BetaRefusalFallbackMiddleware` (typescript: `betaRefusalFallbackMiddleware()`; go: `betafallback.BetaRefusalFallbackMiddleware()`; csharp: `BetaRefusalFallbackHandler`; java: `BetaRefusalFallbackInterceptor`; php: `RefusalFallbackMiddleware`) ke konstruktor klien, dan bagikan satu instance `BetaFallbackState` (go: `betafallback.BetaFallbackState`) di seluruh permintaan dalam satu percakapan.

<CodeGroup exclude="shell">
  <CodeGroupItem language="cURL">
    Middleware refusal-fallback adalah bagian dari Anthropic SDK, sehingga permintaan cURL tidak dapat menggunakannya. Untuk melakukan fallback dalam satu permintaan, gunakan [fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#server-side-fallback). Untuk menulis percobaan ulang sendiri, lihat [Kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit).
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    CLI `ant` tidak menyertakan middleware refusal-fallback. Untuk melakukan fallback dalam satu permintaan, gunakan [fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#server-side-fallback). Untuk menulis percobaan ulang sendiri, lihat [Kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit).
  </CodeGroupItem>

  ```python Python
  from anthropic import Anthropic, BetaFallbackState, BetaRefusalFallbackMiddleware

  # Saat terjadi penolakan, middleware mencoba ulang pada model fallback yang terdaftar dan
  # secara otomatis mengirim header beta fallback-credit pada setiap permintaan yang ditanganinya.
  client = Anthropic(
      middleware=[BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8"}])],
  )

  state = BetaFallbackState()  # pins follow-ups to the model that accepted

  # Streaming: saat terjadi penolakan, middleware mencoba ulang pada model fallback dan
  # menyambungkan event-nya ke stream yang sedang terbuka.
  with (
      state,
      client.beta.messages.stream(
          max_tokens=1024,
          model="claude-fable-5",
          messages=[{"role": "user", "content": "Hello, Claude"}],
      ) as stream,
  ):
      for text in stream.text_stream:
          print(text, end="", flush=True)
      final_message = stream.get_final_message()
  print(f"\nserved by: {final_message.model}")

  # Non-streaming: menggunakan kembali state menjaga percakapan tetap terpatok.
  with state:
      message = client.beta.messages.create(
          max_tokens=1024,
          model="claude-fable-5",
          messages=[{"role": "user", "content": "Hello, Claude"}],
      )
  print(f"served by: {message.model}")
  ```

  ```typescript TypeScript
  import { BetaFallbackState, betaRefusalFallbackMiddleware } from "@anthropic-ai/sdk";

  // Saat terjadi penolakan, middleware mencoba ulang pada model fallback yang tercantum dan
  // secara otomatis mengirim header beta fallback-credit pada setiap permintaan yang ditanganinya.
  const client = new Anthropic({
    middleware: [betaRefusalFallbackMiddleware([{ model: "claude-opus-4-8" }])]
  });

  // Bagikan satu state di seluruh percakapan agar permintaan lanjutan tetap
  // terikat pada model yang menerima.
  const fallbackState = new BetaFallbackState();

  // Streaming: saat terjadi penolakan, middleware mencoba ulang pada model fallback dan
  // menyambungkan event-nya ke stream yang terbuka.
  const stream = client.beta.messages
    .stream(
      {
        max_tokens: 1024,
        model: "claude-fable-5",
        messages: [{ role: "user", content: "Hello, Claude" }]
      },
      { fallbackState }
    )
    .on("text", (text) => process.stdout.write(text));

  const finalMessage = await stream.finalMessage();
  console.log("\nserved by:", finalMessage.model);

  // Non-streaming: menggunakan kembali state menjaga percakapan tetap terikat.
  const message = await client.beta.messages.create(
    {
      max_tokens: 1024,
      model: "claude-fable-5",
      messages: [{ role: "user", content: "Hello, Claude" }]
    },
    { fallbackState }
  );
  console.log("served by:", message.model);
  ```

  ```csharp C#
  using Anthropic;
  using Anthropic.Helpers;
  using Anthropic.Models.Beta.Messages;
  using Messages = Anthropic.Models.Messages;

  // Saat terjadi penolakan, handler mencoba ulang pada model fallback yang terdaftar dan
  // secara otomatis mengirim header beta fallback-credit pada setiap permintaan yang ditanganinya.
  AnthropicClient client = new()
  {
      Handlers =
      [
          new BetaRefusalFallbackHandler { Fallbacks = [new(Messages::Model.ClaudeOpus4_8)] },
      ],
  };

  // Menyematkan permintaan lanjutan yang berbagi state ini ke model yang menerima.
  BetaFallbackState fallbackState = BetaFallbackState.Create();

  MessageCreateParams parameters = new()
  {
      Model = Messages::Model.ClaudeFable5,
      MaxTokens = 1024,
      Messages = [new BetaUserMessageParam { Content = "Hello, Claude" }],
  };

  // Streaming: jika stream berakhir dengan penolakan, handler menyambungkan event
  // model fallback ke stream yang masih terbuka.
  BetaMessageContentAggregator aggregator = new();
  using (fallbackState.Use())
  {
      var responseUpdates = client.Beta.Messages.CreateStreaming(parameters);
      await foreach (BetaRawMessageStreamEvent rawEvent in responseUpdates.CollectAsync(aggregator))
      {
          if (
              rawEvent.TryPickContentBlockDelta(out var deltaEvent)
              && deltaEvent.Delta.TryPickText(out var textDelta)
          )
          {
              Console.Write(textDelta.Text);
          }
      }
  }
  BetaMessage streamedMessage = aggregator.Message();
  Console.WriteLine($"\nserved by: {streamedMessage.Model.Raw()}");

  // Non-streaming: menggunakan ulang state menjaga percakapan tetap tersemat pada model yang menerima.
  using (fallbackState.Use())
  {
      BetaMessage message = await client.Beta.Messages.Create(parameters);
      Console.WriteLine($"served by: {message.Model.Raw()}");
  }
  ```

  ```go Go
  import (
  	// ...
  	"github.com/anthropics/anthropic-sdk-go/v2/lib/betafallback"
  	// ...
  )

  func main() {
  	ctx := context.Background()

  	// Middleware mencoba ulang permintaan yang ditolak pada setiap model fallback secara
  	// bergiliran, dan otomatis mengikutsertakan permintaan ke beta fallback-credit.
  	client := anthropic.NewClient(
  		option.WithMiddleware(betafallback.BetaRefusalFallbackMiddleware(
  			[]anthropic.BetaFallbackParam{{Model: anthropic.ModelClaudeOpus4_8}},
  		)),
  	)

  	// Satu state per percakapan: permintaan yang berbagi state tetap terikat pada
  	// model yang menerima, sehingga tindak lanjut tak pernah menanyai ulang model yang menolak.
  	state := &betafallback.BetaFallbackState{}
  	conversation := betafallback.WithBetaFallbackState(state)

  	params := anthropic.BetaMessageNewParams{
  		MaxTokens: 1024,
  		Model:     anthropic.ModelClaudeFable5,
  		Messages: []anthropic.BetaMessageParam{
  			anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Hello, Claude")),
  		},
  	}

  	// Streaming: saat ada penolakan, middleware mencoba ulang di tempat, menyambungkan
  	// event model fallback ke stream yang terbuka sebagai satu pesan berkelanjutan.
  	stream := client.Beta.Messages.NewStreaming(ctx, params, conversation)
  	defer stream.Close()
  	var streamed anthropic.BetaMessage
  	for stream.Next() {
  		event := stream.Current()
  		if err := streamed.Accumulate(event); err != nil {
  			panic(err)
  		}
  		switch eventVariant := event.AsAny().(type) {
  		case anthropic.BetaRawContentBlockDeltaEvent:
  			if textDelta, ok := eventVariant.Delta.AsAny().(anthropic.BetaTextDelta); ok {
  				fmt.Print(textDelta.Text)
  			}
  		}
  	}
  	if err := stream.Err(); err != nil {
  		panic(err)
  	}
  	fmt.Println("\nserved by:", streamed.Model)

  	// Non-streaming: state bersama mengikat tindak lanjut ini ke model yang
  	// melayani giliran yang di-stream.
  	message, err := client.Beta.Messages.New(ctx, params, conversation)
  	if err != nil {
  		panic(err)
  	}
  	fmt.Println("served by:", message.Model)
  }
  ```

  ```java Java
  import com.anthropic.client.AnthropicClient;
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.core.RequestOptions;
  import com.anthropic.core.http.StreamResponse;
  import com.anthropic.helpers.BetaFallbackState;
  import com.anthropic.helpers.BetaMessageAccumulator;
  import com.anthropic.helpers.BetaRefusalFallbackInterceptor;
  import com.anthropic.models.beta.messages.BetaMessage;
  import com.anthropic.models.beta.messages.BetaRawMessageStreamEvent;
  import com.anthropic.models.beta.messages.MessageCreateParams;
  import com.anthropic.models.messages.Model;

  void main() {
      // Interceptor mencoba ulang permintaan yang ditolak pada model fallback. Secara otomatis
      // menambahkan header beta fallback-credit ke setiap permintaan yang ditanganinya.
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .fromEnv()
          .addInterceptor(BetaRefusalFallbackInterceptor.builder()
              .addFallback(Model.CLAUDE_OPUS_4_8)
              .build())
          .build();

      // Bagikan satu state di seluruh permintaan agar tindak lanjut tetap terikat pada model yang menerima.
      BetaFallbackState state = BetaFallbackState.create();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_FABLE_5)
          .maxTokens(1024)
          .addUserMessage("Hello, Claude")
          .build();

      // Streaming: saat penolakan, event model fallback disambungkan ke stream yang terbuka.
      BetaMessageAccumulator accumulator = BetaMessageAccumulator.create();
      try (StreamResponse<BetaRawMessageStreamEvent> streamResponse = client.beta()
              .messages()
              .createStreaming(params, RequestOptions.builder()
                  .fallbackState(state)
                  .build())) {
          streamResponse.stream()
              .peek(accumulator::accumulate)
              .forEach(event -> event.contentBlockDelta()
                  .flatMap(deltaEvent -> deltaEvent.delta().text())
                  .ifPresent(textDelta -> IO.print(textDelta.text())));
      }
      IO.println("\nserved by: " + accumulator.message().model().asString());

      // Non-streaming: menggunakan kembali state yang sama menjaga percakapan tetap terikat.
      BetaMessage message = client.beta()
          .messages()
          .create(params, RequestOptions.builder()
              .fallbackState(state)
              .build());
      IO.println("served by: " + message.model().asString());
  }
  ```

  ```php PHP
  use Anthropic\Beta\Messages\BetaRawContentBlockDeltaEvent;
  use Anthropic\Beta\Messages\BetaTextDelta;
  use Anthropic\Client;
  use Anthropic\Lib\Middleware\BetaFallbackState;
  use Anthropic\Lib\Middleware\RefusalFallbackMiddleware;
  use Anthropic\Lib\Streaming\MessageAccumulator;
  use Anthropic\Messages\Model;

  // Konfigurasikan rantai fallback sekali saja. Saat terjadi penolakan, middleware mencoba ulang
  // permintaan ke bawah rantai dan mengirim header beta fallback-credit untuk Anda.
  $client = new Client(
      requestOptions: [
          'middleware' => [new RefusalFallbackMiddleware([['model' => 'claude-opus-4-8']])],
      ],
  );

  // Bagikan satu state di seluruh percakapan agar permintaan lanjutan tetap terikat
  // pada model yang menerima.
  $state = new BetaFallbackState();

  // Streaming: saat terjadi penolakan, middleware menyambungkan event model fallback
  // ke stream yang masih terbuka. Model pada accumulator adalah model yang melayani.
  $stream = $client->beta->messages->createStream(
      model: Model::CLAUDE_FABLE_5,
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello, Claude']],
      requestOptions: ['fallbackState' => $state],
  );
  $accumulator = MessageAccumulator::forBetaMessages();
  foreach ($stream as $event) {
      $accumulator->accumulate($event);
      if ($event instanceof BetaRawContentBlockDeltaEvent
          && $event->delta instanceof BetaTextDelta) {
          echo $event->delta->text;
      }
  }
  echo "\nserved by: {$accumulator->message()->model}\n";

  // Non-streaming: middleware yang sama. Menggunakan ulang state menjaga percakapan
  // tetap terikat pada model yang menerima.
  $message = $client->beta->messages->create(
      model: Model::CLAUDE_FABLE_5,
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello, Claude']],
      requestOptions: ['fallbackState' => $state],
  );
  echo "served by: {$message->model}\n";
  ```

  ```ruby Ruby
  # Saat terjadi penolakan, middleware mencoba ulang permintaan dengan menyusuri rantai fallback.
  # Middleware mengirim header beta fallback-credit pada setiap permintaan yang ditanganinya.
  client = Anthropic::Client.new(
    middleware: [Anthropic::BetaRefusalFallbackMiddleware.new([{model: "claude-opus-4-8"}])]
  )

  # Bagikan satu state di seluruh percakapan agar permintaan lanjutan tetap
  # terikat pada model yang menerima.
  state = Anthropic::BetaFallbackState.new

  # Streaming: saat terjadi penolakan, middleware menyambungkan event dari model fallback
  # ke stream yang masih terbuka.
  stream = client.beta.messages.stream(
    model: Anthropic::Model::CLAUDE_FABLE_5,
    max_tokens: 1024,
    messages: [{role: "user", content: "Hello, Claude"}],
    request_options: {fallback_state: state}
  )
  stream.text.each { print it }
  puts "\nserved by: #{stream.accumulated_message.model}"

  # Non-streaming: menggunakan ulang state menjaga percakapan tetap terikat pada model yang menerima.
  message = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_FABLE_5,
    max_tokens: 1024,
    messages: [{role: "user", content: "Hello, Claude"}],
    request_options: {fallback_state: state}
  )
  puts "served by: #{message.model}"
  ```

  <CodeGroupItem language="Rust">
    SDK Rust tidak memiliki middleware refusal-fallback. Gunakan [fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#server-side-fallback) atau [percobaan ulang manual](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#manual-retry).
  </CodeGroupItem>
</CodeGroup>

Untuk permintaan mode cepat, gunakan `null` (python: `None`; go: `ExtraFields: map[string]any{"speed": nil}`; java: `Optional.empty()`; ruby: `nil`) untuk `speed` pada setiap entri fallback, seperti yang ditunjukkan di [Fallback untuk permintaan mode cepat](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#falling-back-from-fast-mode).

### Bagaimana perilakunya

* Percobaan ulang menelusuri daftar fallback Anda secara berurutan. Model fallback yang juga menolak akan meneruskan permintaan ke entri berikutnya.
* Ketika setiap model dalam daftar telah menolak, middleware mengembalikan penolakan model terakhir alih-alih memunculkan error.
* Setiap percobaan ulang mengirim blok thinking pada permintaan Anda tanpa perubahan. API membuang [blok apa pun yang tidak dapat dibaca oleh model fallback](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#switching-models).
* Respons menyertakan blok konten `fallback` di setiap batas model, sama seperti pada fallback sisi server. Pada permintaan berikutnya, middleware menghapus blok-blok tersebut dari riwayat percakapan untuk Anda.
* Model yang menerima dicatat di `BetaFallbackState` (go: `betafallback.BetaFallbackState`), sehingga permintaan lanjutan yang berbagi state tersebut tetap tersemat padanya alih-alih bertanya lagi ke model yang menolak.

<Note>
  Middleware dan parameter `fallbacks` sisi server melakukan pekerjaan yang sama. Konfigurasikan salah satunya, jangan pernah keduanya pada permintaan yang sama. Untuk mengirim permintaan `fallbacks` sisi server dari aplikasi yang memasang middleware, gunakan instance klien terpisah tanpanya.
</Note>

## Menulis percobaan ulang sendiri

Percobaan ulang manual menulis cache prompt model fallback secara penuh, yang biayanya lebih mahal daripada membaca cache yang sudah ada. [Kredit fallback](https://platform.claude.com/docs/id/build-with-claude/fallback-credit) mengembalikan biaya tersebut, jadi aktifkan fitur ini (opt in) pada permintaan asli Anda dan tukarkan kredit tersebut pada percobaan ulang.

Untuk mencoba ulang permintaan yang ditolak melalui HTTP mentah atau dengan logika kustom, ikuti langkah-langkah berikut:

<Steps>
  <Step title="Deteksi penolakan">
    Periksa respons untuk `stop_reason: "refusal"`.
  </Step>

  <Step title="Kirim ulang pada model fallback">
    Kirim permintaan yang sama dengan `model` diatur ke model fallback. Untuk menukarkan kredit, [tambahkan token kredit dari penolakan tersebut](https://platform.claude.com/docs/id/build-with-claude/fallback-credit#the-basic-flow) dan gunakan salah satu [target fallback yang diizinkan](https://platform.claude.com/docs/id/build-with-claude/fallback-credit#permitted-fallback-targets) untuk model yang menolak. Ubah hanya apa yang diizinkan oleh [aturan penukaran](https://platform.claude.com/docs/id/build-with-claude/fallback-credit#reference).

    Biarkan blok `thinking` dan `redacted_thinking` sebelumnya di tempatnya. API membuang [blok apa pun yang tidak dapat dibaca oleh model fallback](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking#switching-models) dan tidak menagihnya.
  </Step>

  <Step title="Tetap gunakan model fallback">
    Untuk percakapan multi-giliran, terus gunakan model fallback untuk giliran-giliran berikutnya alih-alih beralih kembali.
  </Step>
</Steps>

Percobaan ulang berbeda jika permintaan yang ditolak menggunakan salah satu dari berikut ini:

* **Mode cepat:** [Hapus `speed` untuk mencoba ulang dengan kecepatan standar](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#with-a-manual-retry). Anda tetap mempertahankan kredit.
* **Tipe thinking `between_tools`:** Hanya Claude Sonnet 5.5 yang menerima tipe ini, jadi hilangkan `thinking` atau atur nilai yang diterima model fallback. Perubahan tersebut dapat menyebabkan error 400 kecuali Anda [membuang token kredit](https://platform.claude.com/docs/id/build-with-claude/fallback-credit#when-a-retry-is-rejected).
* **Claude Mythos 5 atau Claude Haiku 5.5:** Penolakan mereka tidak membawa kredit, sehingga Anda membayar biaya penuh penulisan cache.

## Fallback untuk permintaan mode cepat

Kecepatan yang digunakan fallback, dan apa yang Anda atur untuk [`speed`](https://platform.claude.com/docs/id/api/beta/messages/create#create.speed), bergantung pada cara Anda melakukan fallback.

### Dengan fallback sisi server

Ketika permintaan mode cepat mengalami fallback, setiap percobaan berjalan, dan ditagih, dengan kecepatan cepat jika Anda memiliki [mode cepat pada modelnya](https://platform.claude.com/docs/id/build-with-claude/fast-mode#feature-availability). Jika tidak, atau jika batas laju mode cepatnya tercapai, percobaan tersebut dijalankan dengan kecepatan standar.

`speed` pada entri `fallbacks` percobaan tersebut menimpa perilaku ini, sehingga Anda mengetahui kecepatannya terlebih dahulu:

* `null` (python: `None`; go: `ExtraFields: map[string]any{"speed": nil}`; java: `Optional.empty()`; php: `BetaFallbackParam::with(model: $model)->withSpeed(null)`; ruby: `nil`; rust: `Nullable::Null`) menjalankan percobaan tersebut dengan kecepatan standar jika permintaan mengirim header `server-side-fallback-2026-07-01`.
* `"fast"` menjalankan percobaan tersebut hanya dengan kecepatan cepat. Jika model tidak memiliki mode cepat, API menolak seluruh permintaan di awal. Jika batas mode cepat Anda pada model tersebut adalah 0, atau Anda telah mencapainya, Anda mendapatkan penolakan dari percobaan sebelumnya.

Dengan `fallbacks: "default"`, tidak ada entri yang dapat mengatur `speed`, jadi sebutkan model Anda sendiri untuk mengontrolnya.

### Dengan middleware SDK

Gunakan `null` (python: `None`; go: `ExtraFields: map[string]any{"speed": nil}`; java: `Optional.empty()`; ruby: `nil`), bukan `"standard"`, untuk `speed` pada setiap entri dalam daftar fallback Anda. Entri yang tidak menyertakan `speed` akan mencoba ulang pada `"fast"`, yang dapat gagal dengan error 400.

Dengan klien ini, permintaan mode cepat pada Claude Opus 5.5 yang ditolak akan diteruskan ke Claude Opus 4.8 dengan kecepatan standar:

<CodeGroup exclude="shell">
  <CodeGroupItem language="cURL">
    Middleware refusal-fallback adalah bagian dari Anthropic SDK, sehingga permintaan cURL tidak dapat menggunakannya. Gunakan [fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#server-side-fallback) atau [percobaan ulang manual](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#manual-retry).
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    CLI `ant` tidak menyertakan middleware refusal-fallback. Gunakan [fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#server-side-fallback) atau [percobaan ulang manual](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#manual-retry).
  </CodeGroupItem>

  ```python Python
  from anthropic import Anthropic, BetaFallbackState, BetaRefusalFallbackMiddleware

  client = Anthropic(
      middleware=[
          # None menghapus speed dari percobaan ulang, yang kemudian berjalan pada kecepatan standar.
          BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8", "speed": None}]),
      ],
  )
  ```

  ```typescript TypeScript
  import { BetaFallbackState, betaRefusalFallbackMiddleware } from "@anthropic-ai/sdk";

  const client = new Anthropic({
    // null menghapus speed dari percobaan ulang, yang kemudian berjalan dengan kecepatan standar.
    middleware: [betaRefusalFallbackMiddleware([{ model: "claude-opus-4-8", speed: null }])]
  });
  ```

  ```csharp C#
  using Anthropic.Helpers;
  using Anthropic.Models.Beta.Messages;
  using Messages = Anthropic.Models.Messages;

  AnthropicClient client = new()
  {
      Handlers =
      [
          new BetaRefusalFallbackHandler
          {
              // Speed bernilai null akan menghapus speed dari percobaan ulang, yang kemudian berjalan dengan kecepatan standar.
              Fallbacks = [new(Messages::Model.ClaudeOpus4_8) { Speed = null }],
          },
      ],
  };
  ```

  ```go Go
  import (
  	// ...
  	"github.com/anthropics/anthropic-sdk-go/v2/lib/betafallback"
  	"github.com/anthropics/anthropic-sdk-go/v2/option"
  )

  func main() {
  	client := anthropic.NewClient(
  		option.WithMiddleware(betafallback.BetaRefusalFallbackMiddleware(
  			[]anthropic.BetaFallbackParam{{
  				Model: anthropic.ModelClaudeOpus4_8,
  				// Field Speed tidak dapat berisi nil, jadi atur di sini. Nil menghapus speed dari
  				// percobaan ulang, yang kemudian berjalan pada kecepatan standar.
  				ExtraFields: map[string]any{"speed": nil},
  			}},
  		)),
  	)
  	// ...
  }
  ```

  ```java Java
  import com.anthropic.helpers.BetaRefusalFallbackInterceptor;
  import com.anthropic.models.beta.messages.BetaFallbackParam;
  // ...
  import com.anthropic.models.messages.Model;
  import java.util.Optional;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .fromEnv()
          .addInterceptor(BetaRefusalFallbackInterceptor.builder()
              .addFallback(BetaFallbackParam.builder()
                  .model(Model.CLAUDE_OPUS_4_8)
                  // Nilai speed yang kosong menghapusnya dari percobaan ulang, yang kemudian berjalan dengan kecepatan standar.
                  .speed(Optional.empty())
                  .build())
              .build())
          .build();
      // ...
  }
  ```

  ```php PHP
  use Anthropic\Lib\Middleware\RefusalFallbackMiddleware;
  use Anthropic\Messages\Model;

  $client = new Client(
      requestOptions: [
          'middleware' => [
              // null menjalankan percobaan ulang dengan kecepatan standar.
              // BetaFallbackParam::with(speed: null) kehilangan null, sehingga percobaan ulang tetap cepat.
              new RefusalFallbackMiddleware(fallbacks: [['model' => Model::CLAUDE_OPUS_4_8, 'speed' => null]]),
          ],
      ],
  );
  ```

  ```ruby Ruby
  client = Anthropic::Client.new(
    middleware: [
      # nil menghapus speed dari percobaan ulang, yang kemudian berjalan pada kecepatan standar.
      Anthropic::BetaRefusalFallbackMiddleware.new([{model: Anthropic::Model::CLAUDE_OPUS_4_8, speed: nil}])
    ]
  )
  ```

  <CodeGroupItem language="Rust">
    SDK Rust tidak memiliki middleware refusal-fallback. Gunakan [fallback sisi server](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#server-side-fallback) atau [percobaan ulang manual](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#manual-retry).
  </CodeGroupItem>
</CodeGroup>

### Dengan percobaan ulang manual

Hapus `speed` untuk mencoba ulang dengan kecepatan standar. Pertahankan hanya jika mode cepat model fallback tersedia untuk Anda, beserta header beta apa pun yang dibutuhkannya.

### Claude Models on Google Cloud (Google managed) dan Microsoft Foundry

Untuk middleware SDK dan percobaan ulang manual:

* Di Claude Models on Google Cloud (Google managed), permintaan berkecepatan standar dengan header beta `fast-mode-2026-02-01` mengembalikan error 400. Jangan kirimkan header tersebut pada permintaan asli juga: mode cepat tidak memerlukannya di sana, dan percobaan ulang middleware akan mengirimkannya lagi.
* Di Microsoft Foundry, [mode cepat memiliki ID model sendiri](https://platform.claude.com/docs/id/build-with-claude/fast-mode#basic-usage). Untuk setiap fallback, sebutkan deployment dari model selain model yang menolak, tanpa `-fast`.

### Kecepatan yang digunakan

Baca `usage.speed`. Pada stream, field ini mempertahankan nilai dari event pertama. Tidak ada field yang menunjukkan kecepatan model fallback yang mengambil alih kemudian.

## Penolakan dalam Message Batches

Permintaan yang ditolak dalam [Message Batch](https://platform.claude.com/docs/id/build-with-claude/batch-processing) kembali sebagai `result.type: "succeeded"` dengan `stop_reason: "refusal"`. Hasil batch membawa objek `stop_details` yang sama dengan respons sinkron, sehingga Anda dapat mendeteksi penolakan melalui `stop_reason` atau `stop_details.type`. Satu perbedaan: penolakan batch tidak menerbitkan kredit fallback, sehingga `stop_details` pada hasil batch tidak pernah menyertakan `fallback_credit_token`.

Fallback sisi server tidak tersedia untuk batch. Untuk mencoba ulang item batch yang ditolak:

1. Kumpulkan item yang ditolak dari hasil.
2. Biarkan blok thinking dalam riwayat multi-giliran tetap di tempatnya, seperti pada [percobaan ulang manual](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#manual-retry).
3. Jika item yang ditolak mengirim `thinking: {"type": "between_tools"}`, hilangkan `thinking` atau atur nilai yang diterima model fallback. Hanya Claude Sonnet 5.5 yang menerima `between_tools`.
4. Kirim ulang item tersebut pada model fallback sebagai batch baru atau sebagai permintaan langsung.

## Kesalahan umum

* **Coba ulang pada model yang berbeda.** Mengirim ulang permintaan yang ditolak ke model yang sama biasanya menghasilkan penolakan lagi. Arahkan percobaan ulang ke model fallback.
* **Anggarkan percobaan ulang untuk setiap permintaan, bukan untuk setiap giliran atau sesi.** Satu giliran dapat menghasilkan beberapa penolakan, misalnya agen beserta subagennya.
* **Konfigurasikan fallback pada setiap jalur permintaan.** Handler percobaan ulang, cabang pemulihan error, dan worker latar belakang semuanya membutuhkannya. Handler yang menerbitkan ulang permintaan tanpa fallback kehilangan perlindungan tepat pada permintaan yang paling mungkin membutuhkannya.
* **Berikan panggilan subagen fallback-nya sendiri.** Parameter `fallbacks` tidak terbawa ke panggilan model yang dilakukan dari dalam eksekusi alat.
* **Jadikan fallback sebagai properti permintaan, bukan state ambien.** Flag bersama, nilai konfigurasi yang di-cache, atau toggle global dapat menjadi tidak sinkron dan diam-diam membiarkan permintaan tidak terlindungi. Ketika Anda tidak dapat memastikan fallback aktif, konfigurasikan alih-alih berasumsi bahwa ia aktif.
* **Instrumentasikan penolakan sebagai sinyal tersendiri.** Penolakan adalah HTTP 200, sehingga pemantauan yang dibangun berdasarkan tingkat error atau respons 5xx tidak pernah melihatnya. Keluarkan satu event untuk setiap penolakan dan satu untuk setiap respons yang dilayani fallback (entri `fallback_message` di `usage.iterations` menandai yang terakhir), lalu buat peringatan atas selisih antara kedua jumlah tersebut.
* **Bercabanglah berdasarkan `stop_reason` atau `stop_details.type`, bukan `content` atau field `stop_details` bagian dalam.** Objek `stop_details` selalu ada pada penolakan, tetapi field `category` dan `explanation`-nya bisa `null`. Periksa `stop_reason` sama dengan `"refusal"` secara langsung.

## Langkah selanjutnya

<CardGroup>
  <Card title="Kredit fallback" icon="scales" href="https://platform.claude.com/docs/id/build-with-claude/fallback-credit">
    Hindari membayar biaya prompt-cache dua kali ketika Anda membangun percobaan ulang sendiri.
  </Card>

  <Card title="Alasan berhenti dan fallback" icon="code" href="https://platform.claude.com/docs/id/build-with-claude/handling-stop-reasons">
    Setiap nilai `stop_reason` dan cara menanganinya.
  </Card>

  <Card title="Middleware SDK" icon="settings" href="https://platform.claude.com/docs/id/cli-sdks-libraries/middleware">
    Cara kerja middleware SDK, termasuk helper refusal-fallback.
  </Card>

  <Card title="Panduan migrasi Claude Fable 5.2 dan Claude Mythos 5.2" icon="arrow-right" href="https://platform.claude.com/docs/id/models/fable-5-2/migration-guide">
    Pindahkan aplikasi yang sudah ada ke Claude Fable 5.2.
  </Card>
</CardGroup>

## Ketersediaan

Penolakan pengklasifikasi tersedia atau dalam versi beta di model tertentu, tergantung pada API.

### Dukungan API

* **[Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages)**: Selalu aktif.
* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Selalu aktif.

#### Claude API

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/id/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/id/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/id/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/id/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/id/models/mythos-5/overview), [Claude Opus 5.6](https://platform.claude.com/docs/id/models/opus-5-6/overview), [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/id/models/opus-5/overview), [Claude Sonnet 5.6](https://platform.claude.com/docs/id/models/sonnet-5-6/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview) |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Beta | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Beta | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |
