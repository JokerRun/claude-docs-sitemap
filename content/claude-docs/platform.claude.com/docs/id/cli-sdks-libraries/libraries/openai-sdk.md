---
source: platform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/libraries/openai-sdk
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: 4f85014505ba385295ab1932c23f8cf23f7f5fbba1a6e202514a9d8094a53d43
---

---
title: Kompatibilitas OpenAI SDK
url: https://platform.claude.com/docs/id/cli-sdks-libraries/libraries/openai-sdk
description: Anthropic menyediakan lapisan kompatibilitas yang memungkinkan Anda menggunakan OpenAI SDK untuk menguji Claude API. Dengan beberapa perubahan kode, Anda dapat mengevaluasi kemampuan model Anthropic.
featureMetadata:
  status: stable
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
---

<Note>
  Lapisan kompatibilitas ini terutama ditujukan untuk menguji dan membandingkan kemampuan model, dan tidak dianggap sebagai solusi jangka panjang atau siap produksi untuk sebagian besar kasus penggunaan. Meskipun lapisan ini dimaksudkan untuk tetap berfungsi sepenuhnya dan tidak memiliki perubahan yang merusak (breaking changes), prioritasnya adalah keandalan dan efektivitas [Claude API](https://platform.claude.com/docs/id/api/overview).

  Untuk informasi lebih lanjut tentang keterbatasan kompatibilitas yang diketahui, lihat [Keterbatasan penting kompatibilitas OpenAI](https://platform.claude.com/docs/id/cli-sdks-libraries/libraries/openai-sdk#important-openai-compatibility-limitations).

  Jika Anda mengalami masalah apa pun dengan fitur kompatibilitas OpenAI SDK, bagikan umpan balik Anda melalui [formulir umpan balik kompatibilitas](https://forms.gle/oQV4McQNiuuNbz9n8) ini.
</Note>

<Tip>
  Untuk pengalaman terbaik dan akses ke set fitur Claude API secara lengkap ([pemrosesan PDF](https://platform.claude.com/docs/id/build-with-claude/pdf-support), [kutipan](https://platform.claude.com/docs/id/build-with-claude/citations), [pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking), dan [caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching)), gunakan [Claude API](https://platform.claude.com/docs/id/api/overview) native.
</Tip>

## Memulai dengan OpenAI SDK

Untuk menggunakan fitur kompatibilitas OpenAI SDK, Anda perlu:

1. Menggunakan OpenAI SDK resmi.

2. Mengubah hal-hal berikut:

   * Perbarui base URL Anda agar mengarah ke Claude API.
   * Ganti kunci OpenAI Anda dengan [kunci API pengembang](https://platform.claude.com/keys/api-keys) dari Claude Console.
   * Jika kunci Anda adalah [kunci akun pribadi atau akun layanan](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) yang cakupannya adalah organisasi, kirimkan juga header `anthropic-workspace-id` pada setiap permintaan. Misalnya, tetapkan header tersebut sebagai header default pada klien. Lihat [Memilih workspace](https://platform.claude.com/docs/id/manage-claude/api-keys#select-a-workspace) di halaman kunci API pengembang.
   * Perbarui nama model Anda untuk menggunakan [model Claude](https://platform.claude.com/docs/id/models/overview).

3. Tinjau bagian-bagian berikut untuk mengetahui fitur apa saja yang didukung.

### Contoh mulai cepat

<CodeGroup exclude="shell, php">
  ```python Python
  import os

  from openai import OpenAI

  client = OpenAI(
      api_key=os.environ.get("ANTHROPIC_API_KEY"),  # Your Developer API key
      base_url="https://api.anthropic.com/v1/",  # the Claude API endpoint
  )

  response = client.chat.completions.create(
      model="claude-opus-5-6",  # Claude model name
      messages=[
          {"role": "system", "content": "You are a helpful assistant."},
          {"role": "user", "content": "Who are you?"},
      ],
  )

  print(response.choices[0].message.content)
  ```

  ```typescript TypeScript
  import OpenAI from "openai";

  const openai = new OpenAI({
    apiKey: process.env.ANTHROPIC_API_KEY, // Your Developer API key
    baseURL: "https://api.anthropic.com/v1/" // Claude API endpoint
  });

  const response = await openai.chat.completions.create({
    messages: [
      { role: "system", content: "You are a helpful assistant." },
      { role: "user", content: "Who are you?" }
    ],
    model: "claude-opus-5-6" // Claude model name
  });

  console.log(response.choices[0].message.content);
  ```

  ```csharp C#
  using System.ClientModel;
  using OpenAI;
  using OpenAI.Chat;

  ChatClient chatClient = new(
      model: "claude-opus-5-6", // Claude model name
      credential: new ApiKeyCredential(
          Environment.GetEnvironmentVariable("ANTHROPIC_API_KEY")), // Your Developer API key
      options: new OpenAIClientOptions()
      {
          Endpoint = new Uri("https://api.anthropic.com/v1/") // the Claude API endpoint
      });

  ChatCompletion completion = chatClient.CompleteChat(
      new SystemChatMessage("You are a helpful assistant."),
      new UserChatMessage("Who are you?"));

  Console.WriteLine(completion.Content[0].Text);
  ```

  ```go Go
  package main

  import (
  	"context"
  	"fmt"
  	"os"

  	"github.com/openai/openai-go/v3"
  	"github.com/openai/openai-go/v3/option"
  )

  func main() {
  	client := openai.NewClient(
  		option.WithAPIKey(os.Getenv("ANTHROPIC_API_KEY")),   // Your Developer API key
  		option.WithBaseURL("https://api.anthropic.com/v1/"), // the Claude API endpoint
  	)

  	response, err := client.Chat.Completions.New(context.Background(), openai.ChatCompletionNewParams{
  		Model: "claude-opus-5-6", // Claude model name
  		Messages: []openai.ChatCompletionMessageParamUnion{
  			openai.SystemMessage("You are a helpful assistant."),
  			openai.UserMessage("Who are you?"),
  		},
  	})
  	if err != nil {
  		panic(err)
  	}

  	fmt.Println(response.Choices[0].Message.Content)
  }
  ```

  ```java Java
  import com.openai.client.OpenAIClient;
  import com.openai.client.okhttp.OpenAIOkHttpClient;
  import com.openai.models.chat.completions.ChatCompletion;
  import com.openai.models.chat.completions.ChatCompletionCreateParams;

  void main() {
      OpenAIClient client = OpenAIOkHttpClient.builder()
          .apiKey(System.getenv("ANTHROPIC_API_KEY")) // Your Developer API key
          .baseUrl("https://api.anthropic.com/v1/") // the Claude API endpoint
          .build();

      ChatCompletionCreateParams params = ChatCompletionCreateParams.builder()
          .model("claude-opus-5-6") // Claude model name
          .addSystemMessage("You are a helpful assistant.")
          .addUserMessage("Who are you?")
          .build();

      ChatCompletion completion = client.chat().completions().create(params);
      IO.println(completion.choices().get(0).message().content().orElse(""));
  }
  ```

  <CodeGroupItem language="PHP">
    OpenAI tidak memiliki SDK PHP resmi. Untuk menggunakan Claude dari PHP, gunakan [PHP SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/php) Anthropic sebagai gantinya.
  </CodeGroupItem>

  ```ruby Ruby
  require "openai"

  openai = OpenAI::Client.new(
    api_key: ENV["ANTHROPIC_API_KEY"], # Your Developer API key
    base_url: "https://api.anthropic.com/v1/" # the Claude API endpoint
  )

  response = openai.chat.completions.create(
    model: "claude-opus-5-6", # Claude model name
    messages: [
      {role: "system", content: "You are a helpful assistant."},
      {role: "user", content: "Who are you?"}
    ]
  )

  puts response.choices.first.message.content
  ```
</CodeGroup>

## Keterbatasan penting kompatibilitas OpenAI

### Perilaku API

Berikut adalah perbedaan paling substansial dibandingkan menggunakan OpenAI:

* Responses API (`POST /v1/responses`) tidak didukung. Gunakan Chat Completions (`POST /v1/chat/completions`).
* Parameter `strict` untuk function calling diabaikan, yang berarti JSON penggunaan alat tidak dijamin mengikuti skema yang diberikan. Untuk penegakan skema, gunakan [Claude API native dengan output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs).
* `response_format` hanya menerima `json_schema` dengan `strict: true`. Permintaan yang menetapkan `json_object` atau `text` mengembalikan error 400.
* Jika permintaan dengan `response_format` berakhir dengan `finish_reason: "length"`, JSON dapat terpotong atau tidak ada. Buang JSON tersebut, dan kirim ulang permintaan dengan `max_tokens` atau `max_completion_tokens` yang lebih tinggi. Jika permintaan berakhir dengan cara yang sama, berhentilah mengirim ulang, dan periksa apakah prompt dan skema Anda meminta kunci dan nilai yang sama. Pada model yang lebih baru dari Claude 5.5, nilai ini juga dapat berarti bahwa respons tidak cocok dengan skema Anda. Untuk mempelajari lebih lanjut, lihat [Pemecahan masalah output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting#schema-enforcement-failed).
* Kecuali pada [model Claude 5.5 dan yang lebih lama](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/earlier-models#schema-rules), skema `response_format` tidak boleh memiliki [kata kunci yang bukan bagian dari JSON Schema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#schema-keywords), seperti `x-order` kustom. Permintaan seperti itu mengembalikan error 400. `nullable` adalah pengecualiannya: lapisan ini menerimanya pada string, angka, boolean, array, dan enum. `nullable` mengembalikan error 400 pada objek, di samping `anyOf`, `allOf`, atau `$ref`, dan di dalam `allOf`.
* Pada model Claude 4.7 dan yang lebih baru serta Claude Mythos Preview, `temperature` di bawah 1 atau `top_p` selain `0.99` mengembalikan error 400. Hilangkan kedua field tersebut.
* Pada [beberapa model](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools#forcing-tool-use), `tool_choice` yang memaksa pemanggilan alat (`"required"` atau fungsi bernama) mengembalikan error 400. Gunakan `"auto"` sebagai gantinya.
* `reasoning_effort` diabaikan. Untuk cara kerja pemikiran melalui lapisan kompatibilitas, lihat [Dukungan pemikiran](https://platform.claude.com/docs/id/cli-sdks-libraries/libraries/openai-sdk#thinking-support).
* Input audio dan file tidak didukung. Permintaan yang menyertakan bagian konten `input_audio` atau `file` mengembalikan error 400.
* Caching prompt tidak didukung. Untuk menggunakan caching prompt, gunakan [Claude API](https://platform.claude.com/docs/id/api/overview) native.
* Pesan sistem/developer diangkat (hoisted) dan digabungkan ke dalam field `system` tingkat atas, di mana pun pesan tersebut muncul dalam percakapan. Untuk menambahkan instruksi sistem di tengah percakapan, gunakan [pesan sistem di tengah percakapan](https://platform.claude.com/docs/id/build-with-claude/mid-conversation-system-messages) di Claude API native.
* Tergantung pada model, teks yang dihasilkan untuk permintaan yang menetapkan `temperature` atau `top_p` ke nilai selain default Claude API mungkin tidak membawa [watermark teks](https://platform.claude.com/docs/id/build-with-claude/text-watermark#sampling-settings). Jika Anda mengandalkan watermark, hilangkan kedua parameter tersebut.

Sebagian besar field lain yang tidak didukung diabaikan tanpa error. [Field permintaan](https://platform.claude.com/docs/id/cli-sdks-libraries/libraries/openai-sdk#request-fields) menjelaskan perilaku setiap field.

### Pertimbangan kualitas output

Jika Anda telah menyesuaikan prompt Anda secara ekstensif, kemungkinan besar prompt tersebut disetel khusus untuk OpenAI. Pertimbangkan untuk menyusunnya ulang untuk Claude menggunakan panduan [Praktik terbaik prompting](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices).

### Pengangkatan pesan sistem / developer

Sebagian besar input ke OpenAI SDK dipetakan secara jelas dan langsung ke parameter Claude API, tetapi satu perbedaan yang mencolok adalah penanganan prompt sistem / developer. Kedua prompt ini dapat ditempatkan di sepanjang percakapan chat di OpenAI API. Lapisan kompatibilitas mengambil semua pesan sistem/developer dan menggabungkannya dengan satu baris baru (`\n`) di antaranya. String lengkap ini kemudian diberikan sebagai field `system` tingkat atas, sebelum setiap pesan.

### Dukungan pemikiran

Cara Anda menggunakan [pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking) bergantung pada model:

* **Model Claude 5 dan yang lebih baru serta Claude Mythos Preview:** Hilangkan field `thinking`. Pemikiran aktif secara default.
* **Model lain:** Tetapkan `thinking` ke `{"type": "enabled", "budget_tokens": N}`. `N` harus minimal 1.024 dan kurang dari `max_tokens` atau `max_completion_tokens`, mana pun yang Anda tetapkan.

OpenAI SDK tidak memiliki parameter `thinking`, sehingga contoh Claude Sonnet 4.6 berikut mengirimkannya sebagai field tambahan pada body permintaan.

<CodeGroup exclude="shell, php">
  ```python Python
  response = client.chat.completions.create(
      model="claude-sonnet-4-6",
      messages=[{"role": "user", "content": "Who are you?"}],
      extra_body={"thinking": {"type": "enabled", "budget_tokens": 2000}},
  )
  ```

  ```typescript TypeScript
  const response = await openai.chat.completions.create({
    messages: [{ role: "user", content: "Who are you?" }],
    model: "claude-sonnet-4-6",
    // @ts-expect-error
    thinking: { type: "enabled", budget_tokens: 2000 }
  });
  ```

  ```csharp C#
  // SDK .NET tidak memiliki parameter untuk field body tambahan, jadi contoh ini
  // mengirim parameter thinking dengan metode protokol terdokumentasi milik SDK
  // (body permintaan JSON mentah).
  BinaryData input = BinaryData.FromString("""
      {
        "model": "claude-sonnet-4-6",
        "messages": [{ "role": "user", "content": "Who are you?" }],
        "thinking": { "type": "enabled", "budget_tokens": 2000 }
      }
      """);

  using BinaryContent content = BinaryContent.Create(input);
  ClientResult result = chatClient.CompleteChat(content);
  ```

  ```go Go
  response, err := client.Chat.Completions.New(
  	context.Background(),
  	openai.ChatCompletionNewParams{
  		Model: "claude-sonnet-4-6",
  		Messages: []openai.ChatCompletionMessageParamUnion{
  			openai.UserMessage("Who are you?"),
  		},
  	},
  	option.WithJSONSet("thinking", map[string]any{"type": "enabled", "budget_tokens": 2000}),
  )
  ```

  ```java Java
  ChatCompletionCreateParams params = ChatCompletionCreateParams.builder()
      .model("claude-sonnet-4-6")
      .addUserMessage("Who are you?")
      .putAdditionalBodyProperty("thinking",
          JsonValue.from(Map.of("type", "enabled", "budget_tokens", 2000)))
      .build();

  ChatCompletion completion = client.chat().completions().create(params);
  ```

  <CodeGroupItem language="PHP">
    OpenAI tidak memiliki SDK PHP resmi. Untuk menggunakan Claude dari PHP, gunakan [PHP SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/php) Anthropic sebagai gantinya.
  </CodeGroupItem>

  ```ruby Ruby
  response = openai.chat.completions.create(
    model: "claude-sonnet-4-6",
    messages: [{role: "user", content: "Who are you?"}],
    request_options: {extra_body: {thinking: {type: "enabled", budget_tokens: 2000}}}
  )
  ```
</CodeGroup>

Pemikiran bekerja secara berbeda di lapisan kompatibilitas dibandingkan di Claude API native:

* Respons tidak menyertakan pemikiran Claude. Claude API native dapat mengembalikan [pemikiran yang diringkas](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/blocks#summaries).
* Menetapkan `thinking` ke `{"type": "adaptive"}` mengembalikan error 400.
* Pada [model yang menolak `enabled`](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#thinking-types-by-model) di Claude API native, lapisan kompatibilitas mengonversi `enabled` menjadi pemikiran adaptif. Pada model-model tersebut, `budget_tokens` wajib diisi tetapi tidak berpengaruh.

## Batas laju

“Rate limit” (batas laju) mengikuti [batas standar](https://platform.claude.com/docs/id/api/rate-limits) Anthropic untuk endpoint `/v1/messages`.

## Dukungan API kompatibel OpenAI secara terperinci

### Field permintaan

#### Field sederhana

| Field | Status dukungan |
| ----- | ----- |
| `model` | Gunakan nama model Claude |
| `max_tokens` | Didukung penuh |
| `max_completion_tokens` | Didukung penuh |
| `stream` | Didukung penuh |
| `stream_options` | Didukung penuh |
| `top_p` | Diteruskan ke model. Model Claude 4.7 dan yang lebih baru serta Claude Mythos Preview mengembalikan error 400 untuk nilai apa pun selain `0.99`, yaitu nilai default, jadi hilangkan parameter ini. Permintaan yang menetapkan `temperature` dan `top_p` sekaligus juga mengembalikan error 400. Lihat [Menggunakan Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages). |
| `parallel_tool_calls` | Didukung penuh |
| `tool_choice` | Didukung dengan batasan. Pada [beberapa model](https://platform.claude.com/docs/id/agents-and-tools/tool-use/define-tools#forcing-tool-use), memaksa pemanggilan alat dengan `"required"` atau fungsi bernama mengembalikan error 400. Gunakan `"auto"` pada model-model tersebut. |
| `stop` | Semua stop sequence non-whitespace berfungsi |
| `temperature` | Antara 0 dan 1 (inklusif). Nilai lebih besar dari 1 dibatasi menjadi 1. Pada model Claude 4.7 dan yang lebih baru serta Claude Mythos Preview, nilai apa pun di bawah 1 mengembalikan error 400, jadi hilangkan parameter ini. Lihat [Menggunakan Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages). |
| `n` | Harus tepat 1. Nilai lain apa pun mengembalikan error 400. |
| `response_format` | Didukung dengan batasan. Hanya `json_schema` dengan `strict: true` yang diterima, dan [batasan JSON Schema](https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules#json-schema-limitations) output terstruktur berlaku. Nilai lain apa pun, termasuk `json_object` dan `text`, mengembalikan error 400. |
| `response_format.json_schema.description` | Diabaikan. Letakkan teks tersebut dalam `description` di dalam `schema` sebagai gantinya. |
| `logprobs` | Diabaikan |
| `metadata` | Diabaikan |
| `prediction` | Diabaikan |
| `presence_penalty` | Diabaikan |
| `frequency_penalty` | Diabaikan |
| `seed` | Diabaikan |
| `service_tier` | Diabaikan |
| `audio` | Diabaikan |
| `logit_bias` | Diabaikan |
| `store` | Diabaikan |
| `user` | Diabaikan |
| `modalities` | Diabaikan |
| `top_logprobs` | Diabaikan |
| `reasoning_effort` | Diabaikan |

#### Field `tools` / `functions`

<Accordion title="Tampilkan field">
  <Tabs>
    <Tab title="Tools">
      Field `tools[n].function`

      | Field | Status dukungan |
      | ----- | ----- |
      | `name` | Didukung penuh |
      | `description` | Didukung penuh |
      | `parameters` | Didukung penuh |
      | `strict` | Diabaikan. Gunakan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) dengan Claude API native untuk validasi skema yang ketat. |
    </Tab>

    <Tab title="Functions">
      Field `functions[n]`

      <Info>
        OpenAI telah menghentikan (deprecated) field `functions` dan merekomendasikan penggunaan `tools` sebagai gantinya.
      </Info>

      | Field | Status dukungan |
      | ----- | ----- |
      | `name` | Didukung penuh |
      | `description` | Didukung penuh |
      | `parameters` | Didukung penuh |
      | `strict` | Diabaikan. Gunakan [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) dengan Claude API native untuk validasi skema yang ketat. |
    </Tab>
  </Tabs>
</Accordion>

#### Field array `messages`

<Accordion title="Tampilkan field">
  <Tabs>
    <Tab title="Peran developer">
      Field untuk `messages[n].role == "developer"`

      <Info>
        Pesan developer diangkat ke awal percakapan sebagai bagian dari pesan sistem awal.
      </Info>

      | Field | Status dukungan |
      | ----- | ----- |
      | `content` | Didukung penuh, tetapi diangkat |
      | `name` | Diabaikan |
    </Tab>

    <Tab title="Peran system">
      Field untuk `messages[n].role == "system"`

      <Info>
        Pesan sistem diangkat ke awal percakapan sebagai bagian dari pesan sistem awal.
      </Info>

      | Field | Status dukungan |
      | ----- | ----- |
      | `content` | Didukung penuh, tetapi diangkat |
      | `name` | Diabaikan |
    </Tab>

    <Tab title="Peran user">
      Field untuk `messages[n].role == "user"`

      | Field | Varian | Sub-field | Status dukungan |
      | ----- | ----- | ----- | ----- |
      | `content` | `string` |  | Didukung penuh |
      |  | `array`, `type == "text"` |  | Didukung penuh |
      |  | `array`, `type == "image_url"` | `url` | Didukung penuh |
      |  |  | `detail` | Diabaikan |
      |  | `array`, `type == "input_audio"` |  | Mengembalikan error 400 |
      |  | `array`, `type == "file"` |  | Mengembalikan error 400 |
      | `name` |  |  | Diabaikan |
    </Tab>

    <Tab title="Peran assistant">
      Field untuk `messages[n].role == "assistant"`

      | Field | Varian | Status dukungan |
      | ----- | ----- | ----- |
      | `content` | `string` | Didukung penuh |
      |  | `array`, `type == "text"` | Didukung penuh |
      |  | `array`, `type == "refusal"` | Diabaikan |
      | `tool_calls` |  | Didukung penuh |
      | `function_call` |  | Didukung penuh |
      | `audio` |  | Diabaikan |
      | `refusal` |  | Diabaikan |
    </Tab>

    <Tab title="Peran tool">
      Field untuk `messages[n].role == "tool"`

      | Field | Varian | Status dukungan |
      | ----- | ----- | ----- |
      | `content` | `string` | Didukung penuh |
      |  | `array`, `type == "text"` | Didukung penuh |
      | `tool_call_id` |  | Didukung penuh |
      | `name` |  | Diabaikan |
    </Tab>

    <Tab title="Peran function">
      Field untuk `messages[n].role == "function"`

      | Field | Varian | Status dukungan |
      | ----- | ----- | ----- |
      | `content` | `string` | Didukung penuh |
      | `name` |  | Wajib, tetapi nilainya diabaikan |
    </Tab>
  </Tabs>
</Accordion>

### Field respons

| Field | Status dukungan |
| ----- | ----- |
| `id` | Didukung penuh |
| `choices[]` | Selalu memiliki panjang 1 |
| `choices[].finish_reason` | Didukung penuh |
| `choices[].index` | Didukung penuh |
| `choices[].message.role` | Didukung penuh |
| `choices[].message.content` | Didukung penuh |
| `choices[].message.tool_calls` | Didukung penuh |
| `object` | Didukung penuh |
| `created` | Didukung penuh |
| `model` | Didukung penuh |
| `usage.completion_tokens` | Didukung penuh |
| `usage.prompt_tokens` | Didukung penuh |
| `usage.total_tokens` | Didukung penuh |
| `usage.completion_tokens_details` | Selalu kosong |
| `usage.prompt_tokens_details` | Selalu kosong |
| `choices[].message.refusal` | Selalu kosong |
| `choices[].message.audio` | Selalu kosong |
| `logprobs` | Selalu kosong |
| `service_tier` | Selalu kosong |
| `system_fingerprint` | Selalu kosong |

### Kompatibilitas pesan error

Lapisan kompatibilitas mempertahankan format error yang konsisten dengan OpenAI API. Namun, pesan error yang detail tidak setara. Gunakan pesan error hanya untuk logging dan debugging.

### Kompatibilitas header

Jika kode Anda membaca atau menetapkan header secara langsung, tabel berikut menunjukkan bagaimana Claude API menangani header OpenAI.

| Header | Status dukungan |
| ----- | ----- |
| `x-ratelimit-limit-requests` | Tidak dikembalikan. Batas permintaan ada di `x-ratelimit-requests`. |
| `x-ratelimit-limit-tokens` | Tidak dikembalikan. Batas token ada di `x-ratelimit-tokens`. |
| `x-ratelimit-remaining-requests` | Didukung penuh |
| `x-ratelimit-remaining-tokens` | Didukung penuh |
| `x-ratelimit-reset-requests` | Didukung penuh |
| `x-ratelimit-reset-tokens` | Didukung penuh |
| `retry-after` | Didukung penuh |
| `x-request-id` | Didukung penuh. Berisi [ID permintaan](https://platform.claude.com/docs/id/api/errors#request-id) Claude API sebagai pengganti header `request-id`. |
| `openai-version` | Tidak dikembalikan |
| `openai-processing-ms` | Tidak dikembalikan |
| `authorization` | Didukung penuh |

## Ketersediaan

Kompatibilitas OpenAI SDK tersedia di semua model.

### Dukungan API

#### Claude API

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Tersedia | [Semua model](https://platform.claude.com/docs/id/models/overview) |
