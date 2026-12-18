---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/thinking-steering-and-cost
fetched_at: 2026-12-18T02:11:50.851957Z
sha256: 80e504017e4eac8621589e577f3b80c38e27946c75030e51e71009acd7a68daa
---

---
title: Mengarahkan pemikiran
url: https://platform.claude.com/docs/id/build-with-claude/thinking-steering-and-cost
description: Arahkan seberapa sering dan seberapa dalam Claude berpikir dengan tingkat effort, panduan prompt sistem, dan pengarahan per pesan, serta pahami biaya dan harga pemikiran.
---

<Note>
  Untuk mempelajari bagaimana “zero data retention” (retensi data nol), atau ZDR, berlaku untuk fitur ini, lihat [API dan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention).
</Note>

Pemikiran Claude bersifat adaptif: model mengevaluasi setiap permintaan dan menentukan apakah perlu berpikir dan seberapa banyak. Anda menetapkan maksud, secara opsional menentukan effort, dan model mengalokasikan penalaran di tempat penalaran kemungkinan besar akan membantu.

Hal ini menjadikan pemikiran sangat cocok untuk beban kerja yang mencampurkan permintaan sepele dan kompleks, serta untuk alur kerja agentik jangka panjang di mana jumlah penalaran yang tepat bervariasi dari satu langkah ke langkah lainnya.

Untuk mempelajari cara mengaktifkan pemikiran dan cara membaca output pemikiran, lihat ikhtisar [Pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking). Halaman ini membahas bagaimana Claude menentukan kapan harus berpikir, cara mengarahkan pemikiran, serta mekanisme caching, biaya, dan harga yang mengikutinya.

## Bagaimana Claude menentukan kapan harus berpikir

Pemikiran bersifat opsional bagi model. Pada setiap permintaan, Claude mengevaluasi kompleksitas input dan menentukan apakah penalaran yang lebih dalam akan meningkatkan jawaban. Pertanyaan faktual sederhana mungkin mendapatkan respons langsung tanpa blok pemikiran sama sekali; soal matematika multilangkah atau tugas debugging yang rumit memicu penalaran yang lebih dalam.

Penentuan ini terjadi untuk setiap permintaan. Percakapan yang sama dapat berisi giliran dengan dan tanpa pemikiran, dan giliran di mana Claude melewatkan pemikiran tidak berisi blok pemikiran. Jangan membangun logika aplikasi yang mengasumsikan setiap giliran asisten dimulai dengan blok pemikiran.

Kontrol utama atas penentuan ini adalah parameter [effort](https://platform.claude.com/docs/id/build-with-claude/effort), yang berfungsi sebagai panduan lunak tentang seberapa sering dan seberapa dalam Claude menggunakan pemikiran; lihat [Tingkat effort](https://platform.claude.com/docs/id/build-with-claude/thinking-steering-and-cost#effort-levels) di halaman ini untuk mengetahui fungsi setiap tingkat.

Jika Anda ingin Claude lebih jarang berpikir, turunkan tingkat effort sebelum beralih ke pengarahan berbasis prompt.

Pemikiran juga berselang-seling dengan “tool use” (penggunaan alat) secara otomatis: Claude dapat berpikir di antara pemanggilan alat, mengevaluasi setiap hasil alat sebelum menentukan apa yang harus dilakukan selanjutnya ([pemikiran berselang-seling](https://platform.claude.com/docs/id/build-with-claude/thinking#interleaved-thinking)).

Untuk detail lengkap tentang bagaimana konfigurasi pemikiran dan parameter effort berinteraksi, lihat [Pemikiran dan effort](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-and-effort).

## Mengarahkan seberapa sering Claude berpikir

Apakah Claude berpikir pada giliran tertentu dapat diarahkan melalui prompt. Effort menetapkan sikap keseluruhan, tetapi Anda juga dapat membentuk perilaku tersebut secara langsung dengan panduan bahasa alami, baik secara global dalam “system prompt” (prompt sistem) maupun untuk pesan individual dalam giliran pengguna.

Gunakan kedua pengungkit ini bersama-sama dengan urutan berikut:

1. Tetapkan tingkat effort yang sesuai dengan keseimbangan default antara kualitas dan latensi pada beban kerja Anda.
2. Tambahkan panduan prompt hanya jika pemicuan Claude masih tidak sesuai dengan kebutuhan Anda pada tingkat tersebut.

<Note>
  Untuk mendapatkan pemikiran yang lebih sedikit pada Claude Sonnet 5.5 dan Claude Haiku 5.5, turunkan tingkat effort. Meminta Claude Sonnet 5.5 dalam prompt sistem untuk lebih sedikit berpikir tidak secara andal mengurangi pemikirannya. Dalam pengujian Anthropic, memberi tahu Claude Haiku 5.5 dalam prompt untuk menjawab secara langsung tidak menghentikannya dari berpikir. Lihat [Prompting untuk Claude Sonnet 5.5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5#calibrate-effort) dan [Menulis prompt untuk Claude Haiku 5.5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5#use-effort-to-control-thinking). Untuk mendapatkan pemikiran yang lebih sedikit pada Claude Fable 5.2, turunkan juga tingkat effort. Dalam pengujian Anthropic, instruksi untuk menjawab secara langsung tanpa menimbang-nimbang tidak menghentikan model dari berpikir pada effort `medium` dan di atasnya. Lihat [Prompting untuk Claude Fable 5.2](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5-2#calibrate-effort).
</Note>

Untuk panduan prompting yang lebih luas terkait pemikiran, lihat [memanfaatkan kemampuan pemikiran dan pemikiran berselang-seling](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices#leverage-thinking-and-interleaved-thinking-capabilities).

### Tingkat effort

Effort adalah pengungkit pengarahan utama untuk pemikiran. Setiap tingkat menetapkan default yang berbeda untuk seberapa sering dan seberapa dalam Claude berpikir:

| Tingkat effort | Perilaku pemikiran |
| ----- | ----- |
| `max` | Claude paling mudah berpikir dan dengan kedalaman terbesar, tanpa batasan pada panjang pemikiran. |
| `xhigh` | Claude lebih mudah berpikir dan dengan kedalaman lebih besar dibandingkan pada `high`, cocok untuk eksplorasi yang diperpanjang. |
| `high` (default pada sebagian besar model) | Claude berpikir pada sebagian besar permintaan yang mendapat manfaat darinya. Memberikan penalaran mendalam pada tugas-tugas kompleks. |
| `medium` (default pada Claude Opus 5.5 dan Claude Haiku 5.5) | Claude menggunakan pemikiran sedang. Mungkin melewatkan pemikiran untuk kueri sederhana. |
| `low` | Claude meminimalkan pemikiran. Melewatkan pemikiran untuk tugas sederhana di mana kecepatan paling penting. |

Pada setiap tingkat, Claude menentukan untuk setiap permintaan apakah akan berpikir. Dalam loop penggunaan alat, permintaan pertama setelah input pengguna baru biasanya membawa sebagian besar penalaran, dan permintaan lanjutan yang hanya memproses hasil alat dapat melewatkan pemikiran, termasuk pada `xhigh` dan `max`. Pemikiran per permintaan juga cenderung berkurang seiring percakapan menjadi lebih panjang. Tidak ada tingkat yang menjamin adanya blok pemikiran pada setiap permintaan.

Tabel ini menjelaskan bagaimana setiap tingkat mengubah perilaku pemikiran. Untuk panduan tentang tingkat mana yang harus dipilih untuk beban kerja tertentu, termasuk rekomendasi per model, lihat [Kapan menyesuaikan parameter effort](https://platform.claude.com/docs/id/build-with-claude/effort#when-to-adjust-the-effort-parameter) di halaman effort.

Effort ditetapkan pada `output_config.effort`, bukan di dalam objek `thinking`; untuk contoh lengkap per bahasa, lihat [Menetapkan tingkat effort](https://platform.claude.com/docs/id/build-with-claude/effort#basic-usage).

```json
{
  "model": "claude-opus-5-5",
  "max_tokens": 4096,
  "output_config": { "effort": "medium" },
  "messages": [{ "role": "user", "content": "..." }]
}
```

Ketersediaan tingkat bervariasi menurut model; [tabel ketersediaan effort](https://platform.claude.com/docs/id/build-with-claude/effort#effort-levels) di halaman effort adalah acuan resmi untuk tingkat mana yang didukung setiap model.

### Panduan prompt sistem

Panduan prompt sistem menggeser ambang pemikiran Claude untuk setiap permintaan dalam percakapan. Jika Claude berpikir lebih sering daripada yang dibutuhkan beban kerja Anda, tambahkan panduan seperti berikut ke prompt sistem Anda:

```text wrap
Extended thinking adds latency and should only be used when it
will meaningfully improve answer quality, typically for problems
that require multistep reasoning. When in doubt, respond directly.
```

Sebaliknya, untuk mendorong pemikiran, gunakan frasa seperti:

```text wrap
This task involves multistep reasoning. Think carefully before responding.
```

Efektivitas pengarahan dapat sensitif terhadap susunan kata yang tepat. Jika satu frasa tidak menghasilkan perilaku yang Anda inginkan, coba varian yang lebih langsung.

### Pengarahan per pesan

Anda juga dapat mengarahkan pemikiran per pesan dari giliran pengguna, terlepas dari prompt sistem. Menambahkan `"Please think hard before responding."` ke pesan pengguna mendorong Claude untuk berpikir pada giliran tersebut; `"Answer directly without deliberating."` mencegahnya.

Pengarahan per pesan berguna ketika hanya beberapa permintaan dalam percakapan yang memerlukan penalaran yang diperpanjang. Sebuah harness agen, misalnya, dapat menambahkan frasa pendorong pada langkah perencanaan dan frasa pencegah pada konfirmasi rutin, tanpa menyentuh prompt sistem atau mengubah parameter permintaan apa pun di antara giliran.

Pada Claude Haiku 5.5 dan Claude Fable 5.2, frasa pencegah tersebut tidak secara andal mengurangi pemikiran. Dalam pengujian Anthropic, frasa tersebut tidak menghentikan Claude Fable 5.2 dari berpikir pada effort `medium` dan di atasnya. Jika platform Anda mendukungnya, jalankan giliran rutin pada model-model tersebut dengan pemikiran yang lebih sedikit menggunakan perubahan [effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message) sebagai gantinya. Fitur beta ini juga mempertahankan cache prompt.

### Verifikasi pengarahan pada beban kerja Anda

Pengarahan berbasis prompt mengubah perilaku model, jadi perlakukan seperti perubahan prompt lainnya: ukur sebelum Anda merilisnya. Jalankan sampel representatif dari lalu lintas Anda dengan dan tanpa panduan tersebut, lalu bandingkan seberapa sering pemikiran terpicu (keberadaan blok pemikiran dalam respons), penggunaan token output, latensi, dan kualitas jawaban pada kasus-kasus yang penting bagi Anda.

<Warning>
  Mengarahkan Claude untuk lebih jarang berpikir mungkin menurunkan kualitas pada tugas yang mendapat manfaat dari penalaran. Menurunkan tingkat [effort](https://platform.claude.com/docs/id/build-with-claude/effort) biasanya merupakan pengungkit pertama yang lebih baik, karena ini adalah kontrol yang terkalibrasi, bukan instruksi yang sensitif terhadap susunan kata. Ukur dampaknya pada beban kerja spesifik Anda sebelum menerapkan penyetelan berbasis prompt ke produksi.
</Warning>

## Mekanisme

Tiga mekanisme mengikuti dari Claude yang mengelola pemikirannya sendiri: validasi giliran, caching prompt, dan cara Anda membatasi biaya.

### Validasi giliran

Giliran asisten tidak perlu dimulai dengan blok pemikiran. (Model yang menggunakan anggaran pemikiran manual lama mewajibkan giliran asisten terakhir dari permintaan dengan pemikiran aktif dimulai dengan blok pemikiran; lihat [Struktur giliran dalam mode manual](https://platform.claude.com/docs/id/build-with-claude/extended-thinking#turn-structure-in-manual-mode).)

Untuk aplikasi multi-giliran, ini berarti Anda dapat mengirimkan kembali riwayat percakapan dalam salah satu bentuk berikut:

* Giliran asisten yang dihasilkan Claude tanpa pemikiran adalah riwayat yang valid apa adanya.
* Anda dapat melanjutkan percakapan yang dimulai tanpa pemikiran, atau yang menggunakan konfigurasi pemikiran berbeda, tanpa menulis ulang riwayatnya.
* Riwayat yang disusun dari sumber campuran tidak perlu blok pemikiran disisipkan kembali di awal setiap giliran asisten agar lolos validasi.

Ini hanya berarti sebuah giliran dapat dimulai tanpa blok pemikiran. Ketika Anda memiliki blok pemikiran, kirimkan kembali tanpa dimodifikasi, terutama selama penggunaan alat, di mana blok tersebut membawa penalaran di balik pemanggilan alat Claude. Lihat ikhtisar [Pemikiran](https://platform.claude.com/docs/id/build-with-claude/thinking) untuk aturan lengkapnya.

### Caching prompt

Permintaan berturut-turut yang mempertahankan konfigurasi pemikiran dan tingkat effort yang sama akan mempertahankan “prompt caching” (caching prompt); lihat [Pemikiran dan caching prompt](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-and-prompt-caching) untuk aturan lengkapnya. Nilai effort yang ditetapkan dirender ke dalam prompt, sehingga mengubahnya di antara permintaan dapat membatalkan breakpoint cache. Begitu pula mengubah parameter lama [`budget_tokens`](https://platform.claude.com/docs/id/build-with-claude/extended-thinking#extended-thinking-with-prompt-caching), pada [model yang menggunakannya](https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting#supported-models). Menetapkan `effort` secara eksplisit ke nilai default model setara dengan menghilangkannya dan tidak merusak cache.

Konsekuensi praktisnya: pilih konfigurasi pemikiran dan tingkat effort tingkat atas untuk setiap percakapan dan pertahankan. Jika beberapa giliran memerlukan pemikiran lebih banyak atau lebih sedikit, gunakan perubahan [effort per pesan](https://platform.claude.com/docs/id/build-with-claude/effort-per-message), yang masih dalam tahap beta, pada [model yang mendukungnya](https://platform.claude.com/docs/id/build-with-claude/effort-per-message#feature-availability). Atau arahkan dengan [prompting per pesan](https://platform.claude.com/docs/id/build-with-claude/thinking-steering-and-cost#per-message-steering). Keduanya membiarkan breakpoint cache sebelumnya tetap utuh, sedangkan perubahan pada konfigurasi pemikiran atau tingkat effort tingkat atas mungkin tidak.

Contoh berikut mendemonstrasikan pembatalan tersebut dengan skrip multi-giliran yang dapat Anda jalankan sendiri:

<Accordion title="Perubahan effort dapat membatalkan cache prompt">
  <CodeGroup exclude="shell:cURL, shell:CLI">
    <CodeGroupItem language="cURL">
      Alur kerja ini memerlukan logika lebih dari satu perintah shell. Gunakan Anthropic SDK untuk menjalankannya; permintaan HTTP per giliran mengikuti contoh di halaman [Caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching).
    </CodeGroupItem>

    <CodeGroupItem language="CLI">
      Alur kerja ini memerlukan logika lebih dari satu perintah shell. Gunakan Anthropic SDK untuk menjalankannya; perintah CLI per giliran mengikuti contoh di halaman [Caching prompt](https://platform.claude.com/docs/id/build-with-claude/prompt-caching).
    </CodeGroupItem>

    ```python Python
    import requests

    client = Anthropic()


    def fetch_article_content(url):
        text = requests.get(url).text
        lines = (line.strip() for line in text.splitlines())
        return "\n".join(line for line in lines if line)


    # Ambil konten artikel
    book_url = "https://www.gutenberg.org/cache/epub/1342/pg1342.txt"
    book_content = fetch_article_content(book_url)
    # Gunakan teks secukupnya untuk caching (beberapa bab pertama)
    LARGE_TEXT = book_content[:10000]

    # Tanpa prompt sistem: caching dilakukan di pesan
    MESSAGES = [
        {
            "role": "user",
            "content": [
                {
                    "type": "text",
                    "text": LARGE_TEXT,
                    "cache_control": {"type": "ephemeral"},
                },
                {"type": "text", "text": "Analyze the tone of this passage."},
            ],
        }
    ]

    # Permintaan pertama: buat cache
    print("First request - establishing cache")
    response1 = client.messages.create(
        model="claude-opus-5-5",
        max_tokens=16000,
        thinking={"type": "adaptive"},
        messages=MESSAGES,
    )

    print(f"First response usage: {response1.usage}")

    MESSAGES.append({"role": "assistant", "content": response1.content})
    MESSAGES.append({"role": "user", "content": "Analyze the characters in this passage."})

    # Permintaan kedua: konfigurasi sama (diharapkan cache hit)
    print("\nSecond request - same configuration (cache hit expected)")
    response2 = client.messages.create(
        model="claude-opus-5-5",
        max_tokens=16000,
        thinking={"type": "adaptive"},
        messages=MESSAGES,
    )

    print(f"Second response usage: {response2.usage}")

    MESSAGES.append({"role": "assistant", "content": response2.content})
    MESSAGES.append({"role": "user", "content": "Analyze the setting in this passage."})

    # Permintaan ketiga: tingkat effort berbeda (diharapkan cache miss)
    print("\nThird request - different effort level (cache miss expected)")
    response3 = client.messages.create(
        model="claude-opus-5-5",
        max_tokens=16000,
        thinking={"type": "adaptive"},
        output_config={"effort": "low"},
        messages=MESSAGES,
    )

    print(f"Third response usage: {response3.usage}")
    ```

    ```typescript TypeScript

    const client = new Anthropic();

    async function fetchArticleContent(url: string): Promise<string> {
      const response = await fetch(url);
      const text = await response.text();
      const lines = text.split("\n").map((line) => line.trim());
      return lines.filter((line) => line).join("\n");
    }

    const bookUrl = "https://www.gutenberg.org/cache/epub/1342/pg1342.txt";
    const bookContent = await fetchArticleContent(bookUrl);
    const LARGE_TEXT = bookContent.substring(0, 10000);

    // Tanpa prompt sistem: caching dilakukan di messages
    const messages: Anthropic.MessageParam[] = [
      {
        role: "user",
        content: [
          {
            type: "text",
            text: LARGE_TEXT,
            cache_control: { type: "ephemeral" }
          },
          {
            type: "text",
            text: "Analyze the tone of this passage."
          }
        ]
      }
    ];

    // Permintaan pertama: membangun cache
    console.log("First request - establishing cache");
    const response1 = await client.messages.create({
      model: "claude-opus-5-5",
      max_tokens: 16000,
      thinking: { type: "adaptive" },
      messages
    });

    console.log("First response usage: ", response1.usage);

    messages.push(
      { role: "assistant", content: response1.content },
      { role: "user", content: "Analyze the characters in this passage." }
    );

    // Permintaan kedua: konfigurasi sama (diharapkan cache hit)
    console.log("\nSecond request - same configuration (cache hit expected)");
    const response2 = await client.messages.create({
      model: "claude-opus-5-5",
      max_tokens: 16000,
      thinking: { type: "adaptive" },
      messages
    });

    console.log("Second response usage: ", response2.usage);

    messages.push(
      { role: "assistant", content: response2.content },
      { role: "user", content: "Analyze the setting in this passage." }
    );

    // Permintaan ketiga: tingkat effort berbeda (diharapkan cache miss)
    console.log("\nThird request - different effort level (cache miss expected)");
    const response3 = await client.messages.create({
      model: "claude-opus-5-5",
      max_tokens: 16000,
      thinking: { type: "adaptive" },
      output_config: { effort: "low" },
      messages
    });

    console.log("Third response usage: ", response3.usage);
    ```

    ```csharp C#
    AnthropicClient client = new();

    string bookUrl = "https://www.gutenberg.org/cache/epub/1342/pg1342.txt";
    string bookContent = await FetchArticleContent(bookUrl);
    string largeText = bookContent.Substring(0, Math.Min(10000, bookContent.Length));

    Console.WriteLine("First request - establishing cache");
    var parameters1 = new MessageCreateParams
    {
        Model = Model.ClaudeOpus5_5,
        MaxTokens = 16000,
        Thinking = new ThinkingConfigAdaptive(),
        Messages =
        [
            new UserMessageParam
            {
                Content = new List<ContentBlockParam>
                {
                    new ContentBlockParam(new TextBlockParam()
                    {
                        Text = largeText,
                        CacheControl = new CacheControlEphemeral(),
                    }),
                    new ContentBlockParam(new TextBlockParam()
                    {
                        Text = "Analyze the tone of this passage."
                    }),
                }
            }
        ]
    };

    var response1 = await client.Messages.Create(parameters1);
    Console.WriteLine($"First response usage: {response1.Usage}");

    Console.WriteLine("\nSecond request - same configuration (cache hit expected)");
    var parameters2 = new MessageCreateParams
    {
        Model = Model.ClaudeOpus5_5,
        MaxTokens = 16000,
        Thinking = new ThinkingConfigAdaptive(),
        Messages =
        [
            new UserMessageParam
            {
                Content = new List<ContentBlockParam>
                {
                    new ContentBlockParam(new TextBlockParam()
                    {
                        Text = largeText,
                        CacheControl = new CacheControlEphemeral(),
                    }),
                    new ContentBlockParam(new TextBlockParam()
                    {
                        Text = "Analyze the tone of this passage."
                    }),
                }
            },
            new AssistantMessageParam
            {
                Content = response1.Content.Select(block => new ContentBlockParam(block.Json)).ToList()
            },
            new UserMessageParam { Content = "Analyze the characters in this passage." }
        ]
    };

    var response2 = await client.Messages.Create(parameters2);
    Console.WriteLine($"Second response usage: {response2.Usage}");

    Console.WriteLine("\nThird request - different effort level (cache miss expected)");
    var parameters3 = new MessageCreateParams
    {
        Model = Model.ClaudeOpus5_5,
        MaxTokens = 16000,
        Thinking = new ThinkingConfigAdaptive(),
        OutputConfig = new OutputConfig
        {
            Effort = Effort.Low
        },
        Messages =
        [
            new UserMessageParam
            {
                Content = new List<ContentBlockParam>
                {
                    new ContentBlockParam(new TextBlockParam()
                    {
                        Text = largeText,
                        CacheControl = new CacheControlEphemeral(),
                    }),
                    new ContentBlockParam(new TextBlockParam()
                    {
                        Text = "Analyze the tone of this passage."
                    }),
                }
            },
            new AssistantMessageParam
            {
                Content = response1.Content.Select(block => new ContentBlockParam(block.Json)).ToList()
            },
            new UserMessageParam { Content = "Analyze the characters in this passage." },
            new AssistantMessageParam
            {
                Content = response2.Content.Select(block => new ContentBlockParam(block.Json)).ToList()
            },
            new UserMessageParam { Content = "Analyze the setting in this passage." }
        ]
    };

    var response3 = await client.Messages.Create(parameters3);
    Console.WriteLine($"Third response usage: {response3.Usage}");

    static async Task<string> FetchArticleContent(string url)
    {
        using HttpClient httpClient = new();
        string content = await httpClient.GetStringAsync(url);
        return content;
    }
    ```

    ```go Go
    client := anthropic.NewClient()

    bookURL := "https://www.gutenberg.org/cache/epub/1342/pg1342.txt"
    bookContent, err := fetchArticleContent(bookURL)
    if err != nil {
    	log.Fatal(err)
    }

    largeText := bookContent
    if len(largeText) > 10000 {
    	largeText = largeText[:10000]
    }

    // Tanpa prompt sistem: caching dilakukan di messages
    messages := []anthropic.MessageParam{
    	anthropic.NewUserMessage(
    		anthropic.ContentBlockParamUnion{OfText: &anthropic.TextBlockParam{
    			Text:         largeText,
    			CacheControl: anthropic.NewCacheControlEphemeralParam(),
    		}},
    		anthropic.NewTextBlock("Analyze the tone of this passage."),
    	),
    }

    // Permintaan pertama: membuat cache
    fmt.Println("First request - establishing cache")
    response1, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
    	Model:     anthropic.ModelClaudeOpus5_5,
    	MaxTokens: 16000,
    	Thinking: anthropic.ThinkingConfigParamUnion{
    		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
    	},
    	Messages: messages,
    })
    if err != nil {
    	log.Fatal(err)
    }
    fmt.Printf("First response usage: %s\n", response1.Usage.RawJSON())

    messages = append(messages, response1.ToParam())
    messages = append(messages, anthropic.NewUserMessage(anthropic.NewTextBlock("Analyze the characters in this passage.")))

    // Permintaan kedua: konfigurasi sama (diharapkan cache hit)
    fmt.Println("\nSecond request - same configuration (cache hit expected)")
    response2, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
    	Model:     anthropic.ModelClaudeOpus5_5,
    	MaxTokens: 16000,
    	Thinking: anthropic.ThinkingConfigParamUnion{
    		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
    	},
    	Messages: messages,
    })
    if err != nil {
    	log.Fatal(err)
    }
    fmt.Printf("Second response usage: %s\n", response2.Usage.RawJSON())

    messages = append(messages, response2.ToParam())
    messages = append(messages, anthropic.NewUserMessage(anthropic.NewTextBlock("Analyze the setting in this passage.")))

    // Permintaan ketiga: tingkat effort berbeda (diharapkan cache miss)
    fmt.Println("\nThird request - different effort level (cache miss expected)")
    response3, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
    	Model:     anthropic.ModelClaudeOpus5_5,
    	MaxTokens: 16000,
    	Thinking: anthropic.ThinkingConfigParamUnion{
    		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
    	},
    	OutputConfig: anthropic.OutputConfigParam{
    		Effort: anthropic.OutputConfigEffortLow,
    	},
    	Messages: messages,
    })
    if err != nil {
    	log.Fatal(err)
    }
    fmt.Printf("Third response usage: %s\n", response3.Usage.RawJSON())
    ```

    ```java Java
    import com.anthropic.models.messages.CacheControlEphemeral;
    // ...
    void main() throws Exception {
        AnthropicClient client = AnthropicOkHttpClient.fromEnv();

        String bookUrl = "https://www.gutenberg.org/cache/epub/1342/pg1342.txt";
        String bookContent = fetchArticleContent(bookUrl);
        String largeText = bookContent.substring(0, Math.min(10000, bookContent.length()));

        // Permintaan pertama: membangun cache
        IO.println("First request - establishing cache");
        MessageCreateParams params1 = MessageCreateParams.builder()
            .model(Model.CLAUDE_OPUS_5_5)
            .maxTokens(16000L)
            .thinking(ThinkingConfigAdaptive.builder().build())
            .addUserMessageOfContentBlockParams(List.of(
                ContentBlockParam.ofText(TextBlockParam.builder()
                    .text(largeText)
                    .cacheControl(CacheControlEphemeral.builder().build())
                    .build()),
                ContentBlockParam.ofText(TextBlockParam.builder()
                    .text("Analyze the tone of this passage.")
                    .build())
            ))
            .build();

        Message response1 = client.messages().create(params1);
        IO.println("First response usage: " + response1.usage());

        // Permintaan kedua: konfigurasi sama (diharapkan cache hit)
        IO.println("\nSecond request - same configuration (cache hit expected)");
        MessageCreateParams params2 = MessageCreateParams.builder()
            .model(Model.CLAUDE_OPUS_5_5)
            .maxTokens(16000L)
            .thinking(ThinkingConfigAdaptive.builder().build())
            .addUserMessageOfContentBlockParams(List.of(
                ContentBlockParam.ofText(TextBlockParam.builder()
                    .text(largeText)
                    .cacheControl(CacheControlEphemeral.builder().build())
                    .build()),
                ContentBlockParam.ofText(TextBlockParam.builder()
                    .text("Analyze the tone of this passage.")
                    .build())
            ))
            .addAssistantMessageOfContentBlockParams(response1.content().stream()
                .map(block -> block.toParam())
                .collect(Collectors.toList()))
            .addUserMessage("Analyze the characters in this passage.")
            .build();

        Message response2 = client.messages().create(params2);
        IO.println("Second response usage: " + response2.usage());

        // Permintaan ketiga: tingkat effort berbeda (diharapkan cache miss)
        IO.println("\nThird request - different effort level (cache miss expected)");
        MessageCreateParams params3 = MessageCreateParams.builder()
            .model(Model.CLAUDE_OPUS_5_5)
            .maxTokens(16000L)
            .thinking(ThinkingConfigAdaptive.builder().build())
            .outputConfig(OutputConfig.builder()
                .effort(OutputConfig.Effort.LOW)
                .build())
            .addUserMessageOfContentBlockParams(List.of(
                ContentBlockParam.ofText(TextBlockParam.builder()
                    .text(largeText)
                    .cacheControl(CacheControlEphemeral.builder().build())
                    .build()),
                ContentBlockParam.ofText(TextBlockParam.builder()
                    .text("Analyze the tone of this passage.")
                    .build())
            ))
            .addAssistantMessageOfContentBlockParams(response1.content().stream()
                .map(block -> block.toParam())
                .collect(Collectors.toList()))
            .addUserMessage("Analyze the characters in this passage.")
            .addAssistantMessageOfContentBlockParams(response2.content().stream()
                .map(block -> block.toParam())
                .collect(Collectors.toList()))
            .addUserMessage("Analyze the setting in this passage.")
            .build();

        Message response3 = client.messages().create(params3);
        IO.println("Third response usage: " + response3.usage());
    }

    String fetchArticleContent(String url) throws Exception {
        HttpClient client = HttpClient.newHttpClient();
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create(url))
            .build();
        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        return response.body();
    }
    ```

    ```php PHP
    function fetchArticleContent($url)
    {
        $content = file_get_contents($url);
        $lines = explode("\n", $content);
        $cleanedLines = array_filter(array_map('trim', $lines));
        return implode("\n", $cleanedLines);
    }

    $client = new Client();

    $bookUrl = 'https://www.gutenberg.org/cache/epub/1342/pg1342.txt';
    $bookContent = fetchArticleContent($bookUrl);
    $largeText = substr($bookContent, 0, 10000);

    echo "First request - establishing cache\n";
    $response1 = $client->messages->create(
        maxTokens: 16000,
        messages: [[
            'role' => 'user',
            'content' => [
                [
                    'type' => 'text',
                    'text' => $largeText,
                    'cache_control' => ['type' => 'ephemeral']
                ],
                [
                    'type' => 'text',
                    'text' => 'Analyze the tone of this passage.'
                ]
            ]
        ]],
        model: Model::CLAUDE_OPUS_5_5,
        thinking: ['type' => 'adaptive'],
    );

    echo 'First response usage: ' . json_encode($response1->usage) . "\n";

    echo "\nSecond request - same configuration (cache hit expected)\n";
    $response2 = $client->messages->create(
        maxTokens: 16000,
        messages: [
            [
                'role' => 'user',
                'content' => [
                    [
                        'type' => 'text',
                        'text' => $largeText,
                        'cache_control' => ['type' => 'ephemeral']
                    ],
                    [
                        'type' => 'text',
                        'text' => 'Analyze the tone of this passage.'
                    ]
                ]
            ],
            [
                'role' => 'assistant',
                'content' => $response1->content
            ],
            [
                'role' => 'user',
                'content' => 'Analyze the characters in this passage.'
            ]
        ],
        model: Model::CLAUDE_OPUS_5_5,
        thinking: ['type' => 'adaptive'],
    );

    echo 'Second response usage: ' . json_encode($response2->usage) . "\n";

    echo "\nThird request - different effort level (cache miss expected)\n";
    $response3 = $client->messages->create(
        maxTokens: 16000,
        messages: [
            [
                'role' => 'user',
                'content' => [
                    [
                        'type' => 'text',
                        'text' => $largeText,
                        'cache_control' => ['type' => 'ephemeral']
                    ],
                    [
                        'type' => 'text',
                        'text' => 'Analyze the tone of this passage.'
                    ]
                ]
            ],
            [
                'role' => 'assistant',
                'content' => $response1->content
            ],
            [
                'role' => 'user',
                'content' => 'Analyze the characters in this passage.'
            ],
            [
                'role' => 'assistant',
                'content' => $response2->content
            ],
            [
                'role' => 'user',
                'content' => 'Analyze the setting in this passage.'
            ]
        ],
        model: Model::CLAUDE_OPUS_5_5,
        thinking: ['type' => 'adaptive'],
        outputConfig: ['effort' => 'low'],
    );

    echo 'Third response usage: ' . json_encode($response3->usage) . "\n";
    ```

    ```ruby Ruby
    require "net/http"
    require "uri"

    def fetch_article_content(url)
      uri = URI.parse(url)
      response = Net::HTTP.get_response(uri)
      text = response.body

      lines = text.split("\n").map(&:strip)
      lines.reject(&:empty?).join("\n")
    end

    client = Anthropic::Client.new

    book_url = "https://www.gutenberg.org/cache/epub/1342/pg1342.txt"
    book_content = fetch_article_content(book_url)
    large_text = book_content[0...10000]

    puts "First request - establishing cache"
    response1 = client.messages.create(
      model: Anthropic::Model::CLAUDE_OPUS_5_5,
      max_tokens: 16000,
      thinking: {
        type: "adaptive"
      },
      messages: [{
        role: "user",
        content: [
          {
            type: "text",
            text: large_text,
            cache_control: { type: "ephemeral" }
          },
          {
            type: "text",
            text: "Analyze the tone of this passage."
          }
        ]
      }]
    )

    puts "First response usage: #{response1.usage}"

    puts "\nSecond request - same configuration (cache hit expected)"
    response2 = client.messages.create(
      model: Anthropic::Model::CLAUDE_OPUS_5_5,
      max_tokens: 16000,
      thinking: {
        type: "adaptive"
      },
      messages: [
        {
          role: "user",
          content: [
            {
              type: "text",
              text: large_text,
              cache_control: { type: "ephemeral" }
            },
            {
              type: "text",
              text: "Analyze the tone of this passage."
            }
          ]
        },
        {
          role: "assistant",
          content: response1.content
        },
        {
          role: "user",
          content: "Analyze the characters in this passage."
        }
      ]
    )

    puts "Second response usage: #{response2.usage}"

    puts "\nThird request - different effort level (cache miss expected)"
    response3 = client.messages.create(
      model: Anthropic::Model::CLAUDE_OPUS_5_5,
      max_tokens: 16000,
      thinking: {
        type: "adaptive"
      },
      output_config: {
        effort: "low"
      },
      messages: [
        {
          role: "user",
          content: [
            {
              type: "text",
              text: large_text,
              cache_control: { type: "ephemeral" }
            },
            {
              type: "text",
              text: "Analyze the tone of this passage."
            }
          ]
        },
        {
          role: "assistant",
          content: response1.content
        },
        {
          role: "user",
          content: "Analyze the characters in this passage."
        },
        {
          role: "assistant",
          content: response2.content
        },
        {
          role: "user",
          content: "Analyze the setting in this passage."
        }
      ]
    )

    puts "Third response usage: #{response3.usage}"
    ```

    ```rust Rust
    #[tokio::main]
    async fn main() -> anyhow::Result<()> {
        let client = Client::from_env()?;

        // Ambil konten artikel
        let book_url = "https://www.gutenberg.org/cache/epub/1342/pg1342.txt";
        let book = reqwest::get(book_url).await?.text().await?;
        let lines: Vec<_> = book
            .lines()
            .map(str::trim)
            .filter(|line| !line.is_empty())
            .collect();
        // Gunakan teks secukupnya untuk caching (beberapa bab pertama)
        let large_text: String = lines.join("\n").chars().take(10_000).collect();

        // Tanpa prompt sistem: caching dilakukan di pesan
        let question = MessageParam::user([
            TextBlockParam::new(large_text).cache_control(CacheControl::ephemeral()),
            TextBlockParam::new("Analyze the tone of this passage."),
        ]);

        // Permintaan pertama: buat cache
        println!("First request - establishing cache");
        let params = MessageCreateParams::builder()
            .model(Model::ClaudeOpus5_5)
            .max_tokens(16_000)
            .messages([question])
            .thinking(ThinkingConfigAdaptive::new())
            .build();
        let response1 = client.messages().create(&params).await?;
        println!("First response usage: {:#?}", response1.usage);

        // Permintaan kedua: konfigurasi sama (diharapkan cache hit)
        println!("\nSecond request - same configuration (cache hit expected)");
        let question = MessageParam::user("Analyze the characters in this passage.");
        let params = params.add_message(response1).add_message(question);
        let response2 = client.messages().create(&params).await?;
        println!("Second response usage: {:#?}", response2.usage);

        // Permintaan ketiga: tingkat effort berbeda (diharapkan cache miss)
        println!("\nThird request - different effort level (cache miss expected)");
        let question = MessageParam::user("Analyze the setting in this passage.");
        let params = params
            .add_message(response2)
            .add_message(question)
            .output_config(OutputConfig::new().effort(EffortLevel::Low));
        let response3 = client.messages().create(params).await?;
        println!("Third response usage: {:#?}", response3.usage);
        Ok(())
    }
    ```
  </CodeGroup>

  Berikut adalah output dari skrip tersebut (Anda mungkin melihat angka yang sedikit berbeda):

  ```text Output wrap
  First request - establishing cache
  First response usage: { cache_creation_input_tokens: 3546, cache_read_input_tokens: 0, input_tokens: 15, output_tokens: 1033 }

  Second request - same configuration (cache hit expected)
  Second response usage: { cache_creation_input_tokens: 0, cache_read_input_tokens: 3546, input_tokens: 1062, output_tokens: 1630 }

  Third request - different effort level (cache miss expected)
  Third response usage: { cache_creation_input_tokens: 3546, cache_read_input_tokens: 0, input_tokens: 2706, output_tokens: 1468 }
  ```

  Dengan breakpoint cache di dalam array messages, mengubah effort dari `medium`, default pada Claude Opus 5.5, ke `low` akan membatalkannya: permintaan ketiga menunjukkan `cache_creation_input_tokens=3546` dan `cache_read_input_tokens=0`, sedangkan permintaan kedua menunjukkan pembacaan cache penuh.
</Accordion>

### Kontrol biaya

Anda tidak menetapkan anggaran token pemikiran. Dua kontrol membatasi biaya:

* `max_tokens` adalah batas keras untuk total output permintaan, gabungan pemikiran dan teks respons. Claude tidak pernah menghasilkan melebihi batas tersebut. Dalam loop penggunaan alat, setiap permintaan dalam giliran memiliki `max_tokens` sendiri, sehingga tidak membatasi pengeluaran seluruh giliran.
* `effort` adalah panduan lunak tentang berapa banyak dari output tersebut yang dialokasikan Claude untuk pemikiran. Ini membentuk perilaku tetapi tidak menjamin jumlah token.

Karena pemikiran dihitung dalam `max_tokens`, tetapkan nilainya cukup tinggi untuk memberi ruang bagi penalaran dan jawaban. `max_tokens` yang diukur untuk respons tanpa pemikiran sering kali terlalu kecil begitu Claude mulai berpikir pada permintaan yang sulit.

Pada effort `high` dan di atasnya, Claude mungkin berpikir secara ekstensif dan lebih mungkin menghabiskan anggaran. Jika Anda melihat [`stop_reason: "max_tokens"`](https://platform.claude.com/docs/id/build-with-claude/thinking-troubleshooting#stopped-at-max-tokens) dalam respons, Anda memiliki dua solusi:

* Naikkan `max_tokens` untuk memberi model lebih banyak ruang untuk pemikiran ditambah jawaban.
* Turunkan tingkat effort agar Claude lebih sedikit berpikir dan menyisakan lebih banyak anggaran untuk teks respons.

Mana yang tepat bergantung pada apakah respons yang terpotong tersebut membutuhkan penalaran. Jika kualitas pada permintaan tersebut penting, naikkan batasnya; jika permintaan tersebut terlalu banyak dipikirkan, turunkan effort.

## Harga

Pemikiran dikenakan biaya untuk:

* Token yang digunakan Claude saat berpikir (ditagih sebagai token output)
* Blok pemikiran dari giliran asisten sebelumnya yang tetap berada dalam konteks, sesuai dengan [default preservasi](https://platform.claude.com/docs/id/build-with-claude/thinking#thinking-block-preservation-by-model): semua giliran secara default pada model keep-all, hanya giliran terakhir pada model lainnya (ditagih sebagai token input)
* Token output teks standar

<Note>
  Ketika pemikiran aktif, API secara otomatis menyertakan prompt sistem khusus untuk mendukung fitur ini.
</Note>

Apa yang ditagihkan kepada Anda sama terlepas dari pengaturan `display`; hanya apa yang Anda lihat yang berubah:

|  | `display: "summarized"` | `display: "omitted"` |
| ----- | ----- | ----- |
| **Token input** | Token dalam permintaan asli Anda | Sama seperti summarized |
| **Token output (ditagih)** | Seluruh token pemikiran yang dihasilkan Claude secara internal | Sama seperti summarized |
| **Token output (terlihat)** | Teks pemikiran yang diringkas | Nol token pemikiran (bidang `thinking` kosong) |
| **Pembuatan ringkasan** | Tanpa biaya | Tidak berlaku |

<Warning>
  Jumlah token output yang ditagih **tidak** sama dengan jumlah token yang terlihat dalam respons. Anda ditagih untuk seluruh proses pemikiran, bukan konten pemikiran yang terlihat dalam respons.
</Warning>

Untuk melihat berapa banyak token output yang ditagih yang digunakan untuk penalaran internal, baca `usage.output_tokens_details.thinking_tokens` dalam respons. Nilai ini mencerminkan penalaran mentah yang dihasilkan model (bukan teks ringkasan yang dikembalikan dalam body) dan selalu kurang dari atau sama dengan `output_tokens`. Kurangkan nilai ini dari `output_tokens` untuk memperkirakan bagian output yang bukan penalaran. Saat streaming, rincian ini hanya muncul pada event `message_delta` terakhir.

```json
{
  "usage": {
    "input_tokens": 25,
    "output_tokens": 348,
    "output_tokens_details": {
      "thinking_tokens": 312
    }
  }
}
```

`output_tokens` tetap menjadi total inklusif dan resmi yang digunakan untuk penagihan. `output_tokens_details` adalah rincian hanya-baca untuk keperluan observabilitas. Untuk informasi harga lengkap termasuk tarif dasar, penulisan cache, cache hit, dan token output, lihat [Harga](https://platform.claude.com/docs/id/about-claude/pricing).

## Langkah selanjutnya

<CardGroup cols={3}>
  <Card title="Pemikiran" icon="brain" href="https://platform.claude.com/docs/id/build-with-claude/thinking">
    Aktifkan pemikiran, baca output pemikiran, dan periksa dukungan per model.
  </Card>

  <Card title="Pemikiran dalam alur kerja alat dan multi-giliran" icon="wrench" href="https://platform.claude.com/docs/id/build-with-claude/thinking-tool-workflows">
    Pertahankan blok pemikiran di seluruh pemanggilan alat dan kelola pemikiran dalam percakapan multi-giliran.
  </Card>

  <Card title="Effort" icon="sliders" href="https://platform.claude.com/docs/id/build-with-claude/effort">
    Kontrol berapa banyak pemikiran dan output yang dialokasikan Claude untuk setiap permintaan.
  </Card>
</CardGroup>
