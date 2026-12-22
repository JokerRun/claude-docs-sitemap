---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 8fdf737984ed053fe5a7fc1bceaf2227876d0538af57da1464d2808ee9cd6c32
---

---
title: Praktik terbaik prompting
url: https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices
description: Panduan komprehensif tentang teknik rekayasa prompt untuk model-model terbaru Claude, mencakup kejelasan, contoh, penstrukturan XML, thinking, dan sistem agentik.
---

Ini adalah referensi untuk “prompt engineering” (rekayasa prompt) dengan model Claude saat ini, termasuk Claude 4.6 dan model yang lebih baru serta Claude Haiku 4.5. Halaman ini disusun dalam tiga bagian:

* **[Panduan khusus model](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices#model-specific-guidance):** Di mana satu model berperilaku berbeda dan apa yang perlu diubah dalam prompt Anda.
* **[Teknik umum](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices#general-principles):** Prinsip umum, output dan pemformatan, penggunaan alat, thinking, sistem agentik, dan tips khusus kemampuan.
* **[Pertimbangan migrasi](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices#migration-considerations):** Apa yang perlu diubah dalam prompt yang ditulis untuk generasi sebelumnya.

Untuk membandingkan kemampuan model, lihat [Ikhtisar model](https://platform.claude.com/docs/id/models/overview). Untuk perubahan API antarmodel, lihat [Panduan migrasi](https://platform.claude.com/docs/id/about-claude/models/migration-guide).

## Panduan khusus model

Masing-masing model ini memiliki halaman prompting tersendiri. Baca halaman untuk model Anda terlebih dahulu, lalu teknik-teknik yang mengikutinya.

| Panduan | Apa yang berbeda |
| ----- | ----- |
| [Menulis prompt untuk Claude Fable 5.2](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)<br />(juga Claude Mythos 5.2) | Perbedaan dari model sebelumnya: kalibrasi effort, menyelesaikan tugas panjang, persetujuan, kepemilikan kode, pembaruan progres yang ditampilkan kepada pengguna, delegasi subagen, kehati-hatian yang menumpuk, prompt dan harness yang dirancang untuk model sebelumnya, laporan akhir, dan penolakan safeguard. |
| [Menulis prompt untuk Claude Fable 5.1](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5-1)<br />(juga Claude Mythos 5.1) | Perbedaan dari Claude Fable 5: tingkat effort, menyelesaikan tugas panjang, pembaruan progres yang ditampilkan kepada pengguna, mengembalikan blok thinking tanpa perubahan, pengelompokan pemanggilan alat dalam loop agen, pemicuan pencarian pada effort rendah, pemformatan, dan kepadatan tulisan. |
| [Menulis prompt untuk Claude Fable 5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5)<br />(juga Claude Mythos 5) | Perbedaan dari Claude Opus 4.8: tingkat effort, kepatuhan terhadap instruksi, klaim progres pada eksekusi panjang, sistem memori, dan kategori penolakan `reasoning_extraction`. |
| [Menulis prompt untuk Claude Sonnet 5.6](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6) | Effort, mengurangi thinking, perubahan yang tidak diminta, riset dan tugas agen yang panjang, penggunaan komputer, pembaruan progres dan laporan, aturan prompt sistem, instruksi pemformatan, dan penolakan safeguard. |
| [Prompting untuk Claude Sonnet 5.5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5) | Perbedaan dari Claude Sonnet 5: kalibrasi effort, inisiatif dan cakupan, berjalan tanpa pemikiran di awal, output JSON pada tugas penalaran, pembaruan progres yang ditampilkan kepada pengguna, penggunaan alat dalam chat, pesan pengguna di tengah giliran, verifikasi pada tugas coding, penanganan pemanggilan alat, input visual yang kompleks, dan penolakan safeguard. |
| [Menulis prompt untuk Claude Sonnet 5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5) | Perbedaan dari Claude Sonnet 4.6: panjang respons, kalibrasi effort dan kedalaman pemikiran, pemicuan penggunaan alat, kepatuhan instruksi secara harfiah, serta default desain dan frontend. |
| [Menulis prompt untuk Claude Opus 5.6](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6) | Perbedaan dari Claude Opus 5.5: effort, riset dan tugas agen yang panjang, pembaruan progres, detail dan panjang hasil tertulis, serta penolakan safeguard. |
| [Menulis prompt untuk Claude Opus 5.5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) | Perbedaan dari Claude Opus 5: kalibrasi effort, prompt yang ditulis untuk pemikiran yang dinonaktifkan, pembaruan progres yang ditampilkan kepada pengguna, penolakan safeguard, dan alat untuk input visual yang kompleks. |
| [Menulis prompt untuk Claude Opus 5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5) | Perbedaan dari model Opus sebelumnya: panjang respons dan verbositas, pembaruan progres yang ditampilkan kepada pengguna, panjang hasil tertulis, cakupan tugas dan verifikasi berlebihan, kontrol subagen, dan koreksi diri. |
| [Menulis prompt untuk Claude Opus 4.8](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-4-8) | Panjang respons, kalibrasi effort dan kedalaman pemikiran, pemicuan penggunaan alat, kepatuhan instruksi secara harfiah, kontrol subagen, serta default desain dan frontend. |
| [Menulis prompt untuk Claude Haiku 5.5](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5) | Perbedaan dari Claude Haiku 4.5: tingkat effort, pencarian, output JSON dengan alat Anda sendiri, berhenti lebih awal pada prompt agen yang panjang, verifikasi pada tugas coding, pesan pengguna di tengah giliran, kepatuhan terhadap prompt sistem dalam chatbot, dan penolakan safeguard. |

## Prinsip umum

Teknik-teknik di bagian ini dan bagian-bagian berikutnya berlaku untuk model Claude saat ini, kecuali jika suatu teknik menyebut model tertentu. Anggap teknik yang menyebut model tertentu sebagai teknik yang diukur pada model itu. Sebelum Anda menerapkannya pada model lain, ujilah terhadap [evaluasi Anda sendiri](https://platform.claude.com/docs/id/test-and-evaluate/develop-tests).

### Bersikap jelas dan langsung

Claude merespons dengan baik terhadap instruksi yang jelas dan eksplisit. Bersikap spesifik tentang output yang Anda inginkan dapat membantu meningkatkan hasil. Jika Anda ingin Claude melakukan lebih dari yang diperlukan tugas secara ketat, mintalah secara eksplisit daripada mengandalkan model untuk menyimpulkannya dari prompt yang samar.

Anggaplah Claude sebagai karyawan yang brilian tetapi baru, yang belum memiliki konteks tentang norma dan alur kerja Anda. Semakin tepat Anda menjelaskan apa yang Anda inginkan, semakin baik hasilnya.

**Uji kunci:** Tunjukkan prompt Anda kepada rekan kerja yang memiliki konteks minimal tentang tugas tersebut dan minta mereka mengikutinya. Jika mereka bingung, Claude juga akan bingung.

* Bersikaplah spesifik tentang format output dan batasan yang Anda inginkan.
* Berikan instruksi sebagai langkah-langkah berurutan menggunakan daftar bernomor atau poin-poin ketika urutan atau kelengkapan langkah penting.

<Accordion title="Contoh: Membuat dasbor analitik" defaultOpen>
  **Kurang efektif:**

  ```text wrap
  Create an analytics dashboard
  ```

  **Lebih efektif:**

  ```text wrap
  Create an analytics dashboard. Include as many relevant features and interactions as possible. Go beyond the basics to create a fully-featured implementation.
  ```
</Accordion>

### Tambahkan konteks untuk meningkatkan kinerja

Memberikan konteks atau motivasi di balik instruksi Anda, seperti menjelaskan kepada Claude mengapa perilaku tersebut penting, dapat memberi Claude lebih banyak informasi tentang tujuan Anda dan membantunya memberikan respons yang lebih tepat sasaran.

<Accordion title="Contoh: Preferensi pemformatan" defaultOpen>
  **Kurang efektif:**

  ```text wrap
  NEVER use ellipses
  ```

  **Lebih efektif:**

  ```text wrap
  Your response will be read aloud by a text-to-speech engine, so never use ellipses since the text-to-speech engine will not know how to pronounce them.
  ```
</Accordion>

Claude dapat menggeneralisasi dari penjelasan tersebut.

### Gunakan contoh secara efektif

Contoh adalah salah satu cara paling andal untuk mengarahkan format output, nada, dan struktur Claude. Beberapa contoh yang dibuat dengan baik (dikenal sebagai few-shot atau multishot prompting) meningkatkan akurasi dan konsistensi.

Saat menambahkan contoh, buatlah contoh tersebut:

* **Relevan:** Mencerminkan kasus penggunaan Anda yang sebenarnya dengan dekat.
* **Beragam:** Mencakup kasus-kasus tepi dan cukup bervariasi sehingga Claude tidak menangkap pola yang tidak diinginkan.
* **Terstruktur:** Bungkus contoh dalam tag `<example>` (beberapa contoh dalam tag `<examples>`) sehingga Claude dapat membedakannya dari instruksi.

<Tip>
  Sertakan 3–5 contoh untuk hasil terbaik. Anda juga dapat meminta Claude untuk mengevaluasi contoh Anda dari segi relevansi dan keragaman, atau untuk menghasilkan contoh tambahan berdasarkan set awal Anda.
</Tip>

### Strukturkan prompt dengan tag XML

Tag XML membantu Claude mengurai prompt yang kompleks tanpa ambiguitas, terutama ketika prompt Anda mencampur instruksi, konteks, contoh, dan input variabel. Membungkus setiap jenis konten dalam tagnya sendiri (misalnya, `<instructions>`, `<context>`, `<input>`) mengurangi salah tafsir.

Praktik terbaik:

* Gunakan nama tag yang konsisten dan deskriptif di seluruh prompt Anda.
* Susun tag secara bertingkat ketika konten memiliki hierarki alami (dokumen di dalam `<documents>`, masing-masing di dalam `<document index="n">`).

### Berikan Claude sebuah peran

Menetapkan peran dalam “system prompt” (prompt sistem) memfokuskan perilaku dan nada Claude untuk kasus penggunaan Anda. Bahkan satu kalimat saja membuat perbedaan:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "system": "You are a helpful coding assistant specializing in Python.",
      "messages": [
        {"role": "user", "content": "How do I sort a list of dictionaries by key?"}
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --system "You are a helpful coding assistant specializing in Python." \
    --message '{role: user, content: "How do I sort a list of dictionaries by key?"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  message = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      system="You are a helpful coding assistant specializing in Python.",
      messages=[
          {"role": "user", "content": "How do I sort a list of dictionaries by key?"}
      ],
  )

  print(message.content)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const message = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    system: "You are a helpful coding assistant specializing in Python.",
    messages: [{ role: "user", content: "How do I sort a list of dictionaries by key?" }]
  });

  console.log(message.content);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      System = "You are a helpful coding assistant specializing in Python.",
      Messages = [new UserMessageParam { Content = "How do I sort a list of dictionaries by key?" }]
  };

  var message = await client.Messages.Create(parameters);
  Console.WriteLine(message);
  ```

  ```go Go
  client := anthropic.NewClient()

  message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	System: []anthropic.TextBlockParam{
  		{Text: "You are a helpful coding assistant specializing in Python."},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("How do I sort a list of dictionaries by key?")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(message.Content)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024)
      .system("You are a helpful coding assistant specializing in Python.")
      .addUserMessage("How do I sort a list of dictionaries by key?")
      .build();

  Message message = client.messages().create(params);
  System.out.println(message.content());
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [
          ['role' => 'user', 'content' => 'How do I sort a list of dictionaries by key?']
      ],
      model: Model::CLAUDE_OPUS_5_6,
      system: 'You are a helpful coding assistant specializing in Python.',
  );

  echo json_encode($message->content, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    system: "You are a helpful coding assistant specializing in Python.",
    messages: [
      { role: "user", content: "How do I sort a list of dictionaries by key?" }
    ]
  )

  puts message.content
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = MessageParam::user("How do I sort a list of dictionaries by key?");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      .messages([question])
      .system("You are a helpful coding assistant specializing in Python.")
      .build();
  let message = client.messages().create(params).await?;

  println!("{:#?}", message.content);
  ```
</CodeGroup>

### Prompting konteks panjang

Saat bekerja dengan dokumen besar atau input yang kaya data (20 ribu+ token), strukturkan prompt Anda dengan cermat untuk mendapatkan hasil terbaik:

* **Letakkan data panjang di bagian atas:** Tempatkan dokumen dan input panjang Anda di dekat bagian atas prompt, di atas kueri, instruksi, dan contoh Anda. Ini meningkatkan kinerja di semua model.

  <Note>
    Kueri di bagian akhir dapat meningkatkan kualitas respons hingga 30 persen dalam pengujian, terutama dengan input multidokumen yang kompleks.
  </Note>

* **Strukturkan konten dokumen dan metadata dengan tag XML:** Saat menggunakan beberapa dokumen, bungkus setiap dokumen dalam tag `<document>` dengan subtag `<document_content>` dan `<source>` (serta metadata lainnya) untuk kejelasan.

  <Accordion title="Contoh struktur multidokumen">
    ```xml
    <documents>
      <document index="1">
        <source>annual_report_2023.pdf</source>
        <document_content>
          {{ANNUAL_REPORT}}
        </document_content>
      </document>
      <document index="2">
        <source>competitor_analysis_q2.xlsx</source>
        <document_content>
          {{COMPETITOR_ANALYSIS}}
        </document_content>
      </document>
    </documents>

    Analyze the annual report and competitor analysis. Identify strategic advantages and recommend Q3 focus areas.
    ```
  </Accordion>

* **Dasarkan respons pada kutipan:** Untuk tugas dokumen panjang, minta Claude untuk mengutip bagian-bagian relevan dari dokumen terlebih dahulu sebelum menjalankan tugasnya. Ini membantu Claude berfokus pada konten yang relevan dan mengabaikan sisa dokumen.

  <Accordion title="Contoh ekstraksi kutipan">
    ```xml
    You are an AI physician's assistant. Your task is to help doctors diagnose possible patient illnesses.

    <documents>
      <document index="1">
        <source>patient_symptoms.txt</source>
        <document_content>
          {{PATIENT_SYMPTOMS}}
        </document_content>
      </document>
      <document index="2">
        <source>patient_records.txt</source>
        <document_content>
          {{PATIENT_RECORDS}}
        </document_content>
      </document>
      <document index="3">
        <source>patient01_appt_history.txt</source>
        <document_content>
          {{PATIENT01_APPOINTMENT_HISTORY}}
        </document_content>
      </document>
    </documents>

    Find quotes from the patient records and appointment history that are relevant to diagnosing the patient's reported symptoms. Place these in <quotes> tags. Then, based on these quotes, list all information that would help the doctor diagnose the patient's symptoms. Place your diagnostic information in <info> tags.
    ```
  </Accordion>

### Pengetahuan diri model

Agar Claude mengidentifikasi dirinya dengan benar dalam aplikasi Anda, gunakan prompt ini dengan nama model Anda:

```text Sample prompt for model identity wrap
The assistant is Claude, created by Anthropic. The current model is Claude Opus 5.6.
```

Untuk aplikasi berbasis LLM yang perlu menentukan string model, gunakan prompt ini dengan nama model Anda dan [ID model](https://platform.claude.com/docs/id/models/overview):

```text Sample prompt for model string wrap
When an LLM is needed, please default to Claude Opus 5.6 unless the user requests
otherwise. The exact model string for Claude Opus 5.6 is claude-opus-5-6.
```

## Output dan pemformatan

### Gaya komunikasi dan verbositas

Model-model terbaru Claude memiliki gaya komunikasi yang lebih ringkas dan alami dibandingkan model sebelumnya:

* **Lebih langsung dan membumi:** Memberikan laporan progres berbasis fakta alih-alih pembaruan yang memuji diri sendiri
* **Lebih bersifat percakapan:** Sedikit lebih lancar dan santai, kurang seperti mesin
* **Kurang bertele-tele:** Mungkin melewatkan ringkasan terperinci demi efisiensi kecuali diminta sebaliknya

Ini berarti Claude mungkin melewatkan ringkasan verbal setelah panggilan alat, langsung melompat ke tindakan berikutnya. Jika Anda lebih suka visibilitas yang lebih besar terhadap pekerjaannya:

```text Sample prompt wrap
After completing a task that involves tool use, provide a quick summary of the work you've done.
```

Beberapa model berbeda dari default ini. Periksa panduan untuk model Anda di bagian [Panduan khusus model](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices#model-specific-guidance). Misalnya:

* **Claude Opus 5:** Respons default-nya yang ditampilkan kepada pengguna dapat menjadi panjang, dan menurunkan [pengaturan effort](https://platform.claude.com/docs/id/build-with-claude/effort) tidak secara andal memperpendeknya. Minta keringkasan secara eksplisit dalam prompt. Untuk contoh instruksi, lihat bagian [Panjang respons dan verbositas](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5#response-length-and-verbosity) dalam panduan Claude Opus 5.
* **Claude Fable 5.1:** Model ini cenderung menulis sedikit pembaruan progres selama giliran pemanggilan alat yang panjang. Hapus instruksi apa pun yang menahan pembaruan tersebut, lalu mintalah secara eksplisit. Lihat bagian [Minta pembaruan progres yang ditujukan kepada pengguna](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5-1#ask-for-user-facing-progress-updates) dalam panduan Claude Fable 5.1.
* **Claude Fable 5.2:** Model ini terkadang menulis sedikit pembaruan progres selama rangkaian panjang pemanggilan alat. Model ini juga mungkin melakukan pemanggilan alat pertamanya tanpa mengatakan apa yang akan dilakukannya. Mintalah kalimat pembuka dan pembaruan secara berkala. Lihat bagian [Jaga agar pengguna tetap mendapat informasi selama giliran yang panjang](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5-2#keep-users-informed-during-long-turns) dalam panduan Claude Fable 5.2.

### Kontrol format respons

Ada beberapa cara yang sangat efektif untuk mengarahkan pemformatan output:

1. **Beri tahu Claude apa yang harus dilakukan alih-alih apa yang tidak boleh dilakukan**

   * Alih-alih: “Jangan gunakan markdown dalam respons Anda”
   * Coba: “Respons Anda harus terdiri dari paragraf prosa yang mengalir dengan lancar.”

2. **Gunakan indikator format XML**

   * Coba: “Tulis bagian prosa dari respons Anda dalam tag \<smoothly\_flowing\_prose\_paragraphs>.”

3. **Sesuaikan gaya prompt Anda dengan output yang Anda inginkan**

   Pemformatan prompt Anda dapat memengaruhi pemformatan Claude. Misalnya, menghapus Markdown dari prompt Anda dapat mengurangi Markdown dalam output.

4. **Gunakan prompt terperinci untuk preferensi pemformatan tertentu**

   Untuk kontrol lebih besar atas Markdown dan pemformatan lainnya, berikan panduan eksplisit:

````text Sample prompt to minimize markdown wrap
<avoid_excessive_markdown_and_bullet_points>
When writing reports, documents, technical explanations, analyses, or any long-form
content, write in clear, flowing prose using complete paragraphs and sentences. Use
standard paragraph breaks for organization and reserve markdown primarily for `inline
code`, code blocks (```...```), and simple headings (## and ###). Avoid using **bold**
and *italics*.

DO NOT use ordered lists (1. ...) or unordered lists (*) unless: a) you're presenting
truly discrete items where a list format is the best option, or b) the user explicitly
requests a list or ranking

Instead of listing items with bullets or numbers, incorporate them naturally into
sentences. This guidance applies especially to technical writing. Using prose instead of
excessive formatting will improve user satisfaction. NEVER output a series of overly
short bullet points.

Your goal is readable, flowing text that guides the reader naturally through ideas
rather than fragmenting information into isolated points.
</avoid_excessive_markdown_and_bullet_points>
````

Bergantung pada modelnya, prompt seketat ini dapat menekan struktur yang dibutuhkan konten. Claude Fable 5.1 sudah memformat secara hemat, sehingga pada model tersebut, hapus prompt ini atau gunakan [aturan pemformatan yang lebih singkat](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5-1#formatting-in-chat). Claude Sonnet 5.6 [mengikuti instruksi pemformatan dengan sangat ketat](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6#formatting-instructions), jadi jika Anda menginginkan daftar, hapus aturan yang melarangnya.

### Output LaTeX

Model-model terbaru Claude secara default menggunakan LaTeX untuk ekspresi matematika, persamaan, dan penjelasan teknis. Jika Anda lebih suka teks biasa, tambahkan instruksi berikut ke prompt Anda:

```text Sample prompt wrap
Format your response in plain text only. Do not use LaTeX, MathJax, or any markup
notation such as \( \), $, or \frac{}{}. Write all math expressions using standard text
characters (e.g., "/" for division, "*" for multiplication, and "^" for exponents).
```

### Pembuatan dokumen

Model-model terbaru Claude membuat presentasi, animasi, dan dokumen visual dengan kepatuhan instruksi yang kuat, dan biasanya menghasilkan output yang dapat digunakan pada percobaan pertama.

Untuk hasil terbaik dengan pembuatan dokumen:

```text Sample prompt wrap
Create a professional presentation on [topic]. Include thoughtful design elements,
visual hierarchy, and engaging animations where appropriate.
```

### Bermigrasi dari respons prefill

Mulai dari model Claude 4.6 dan [Claude Mythos Preview](https://anthropic.com/glasswing), respons prefill (memberikan pesan asisten parsial untuk dilanjutkan oleh Claude) pada giliran asisten terakhir tidak lagi didukung. Permintaan dengan pesan asisten prefill ke model-model ini mengembalikan error 400. Kecerdasan model dan kepatuhan instruksi telah berkembang sedemikian rupa sehingga sebagian besar kasus penggunaan prefill tidak lagi memerlukannya. Model-model sebelumnya tetap mendukung prefill, dan menambahkan pesan asisten di tempat lain dalam percakapan tidak terpengaruh.

Berikut adalah skenario prefill yang umum dan cara bermigrasi darinya:

<Accordion title="Mengontrol pemformatan output">
  Prefill telah digunakan untuk memaksa format output tertentu seperti JSON/YAML, klasifikasi, dan pola serupa di mana prefill membatasi Claude pada struktur tertentu.

  **Migrasi:** Fitur [output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) dirancang khusus untuk membuat respons Claude mengikuti skema tertentu. Coba minta model untuk menyesuaikan dengan struktur output Anda terlebih dahulu, karena model yang lebih baru dapat secara andal mencocokkan skema yang kompleks ketika diminta, terutama jika diimplementasikan dengan percobaan ulang. Untuk tugas klasifikasi, gunakan alat dengan bidang enum yang berisi label valid Anda atau output terstruktur.
</Accordion>

<Accordion title="Menghilangkan pembukaan">
  Prefill seperti `Here is the requested summary:\n` digunakan untuk melewati teks pengantar.

  **Migrasi:** Gunakan instruksi langsung dalam prompt sistem: “Jawab secara langsung tanpa pembukaan. Jangan mulai dengan frasa seperti ‘Berikut adalah...’, ‘Berdasarkan...’, dll.” Sebagai alternatif, arahkan model untuk menghasilkan output di dalam tag XML, gunakan output terstruktur, atau gunakan pemanggilan alat. Jika sesekali pembukaan masih lolos, hapus dalam pascapemrosesan.
</Accordion>

<Accordion title="Menghindari penolakan yang buruk">
  Prefill digunakan untuk menghindari penolakan yang tidak perlu.

  **Migrasi:** Claude kini jauh lebih baik dalam penolakan yang tepat. Prompting yang jelas di dalam pesan `user` tanpa prefill seharusnya sudah cukup.
</Accordion>

<Accordion title="Kelanjutan">
  Prefill digunakan untuk melanjutkan penyelesaian parsial, melanjutkan respons yang terputus, atau memperpanjang generasi sebelumnya dari titik berakhirnya.

  **Migrasi:** Pindahkan kelanjutan ke pesan pengguna, dan sertakan teks akhir dari respons yang terputus: “Respons Anda sebelumnya terputus dan berakhir dengan \`\[previous\_response]\`. Lanjutkan dari titik Anda berhenti.” Jika ini merupakan bagian dari penanganan error atau penanganan respons tidak lengkap dan tidak ada penalti UX, coba ulang permintaan tersebut.
</Accordion>

<Accordion title="Hidrasi konteks dan konsistensi peran">
  Prefill digunakan untuk secara berkala memastikan konteks yang diperbarui atau disuntikkan.

  **Migrasi:** Untuk percakapan yang sangat panjang, suntikkan apa yang sebelumnya merupakan pengingat asisten prefill ke dalam giliran pengguna. Jika hidrasi konteks merupakan bagian dari sistem agentik yang lebih kompleks, pertimbangkan untuk melakukan hidrasi melalui alat (ekspos atau dorong penggunaan alat yang berisi konteks berdasarkan heuristik seperti jumlah giliran) atau selama [pemadatan konteks](https://platform.claude.com/docs/id/build-with-claude/compaction).
</Accordion>

## Penggunaan alat

### Penggunaan alat

Model-model terbaru Claude dilatih untuk kepatuhan instruksi yang presisi dan mendapat manfaat dari arahan eksplisit untuk menggunakan alat tertentu. Jika Anda mengatakan “bisakah Anda menyarankan beberapa perubahan,” Claude terkadang akan memberikan saran alih-alih mengimplementasikannya, meskipun membuat perubahan mungkin adalah yang Anda maksudkan. Untuk mempelajari cara mendefinisikan alat dan memecahkan masalah pemicuan alat, lihat [Penggunaan alat dengan Claude](https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview).

Agar Claude mengambil tindakan, bersikaplah lebih eksplisit:

<Accordion title="Contoh: Instruksi eksplisit" defaultOpen>
  **Kurang efektif (Claude hanya akan menyarankan):**

  ```text wrap
  Can you suggest some changes to improve this function?
  ```

  **Lebih efektif (Claude akan membuat perubahan):**

  ```text wrap
  Change this function to improve its performance.
  ```

  Atau:

  ```text wrap
  Make these edits to the authentication flow.
  ```
</Accordion>

Untuk membuat Claude lebih proaktif dalam mengambil tindakan secara default, Anda dapat menambahkan ini ke prompt sistem Anda:

```text Sample prompt for proactive action wrap
<default_to_action>
By default, implement changes rather than only suggesting them. If the user's intent is
unclear, infer the most useful likely action and proceed, using tools to discover any
missing details instead of guessing. Try to infer the user's intent about whether a tool
call (e.g., file edit or read) is intended or not, and act accordingly.
</default_to_action>
```

Di sisi lain, jika Anda ingin model lebih ragu-ragu secara default, kurang cenderung untuk langsung memulai implementasi, dan hanya mengambil tindakan jika diminta, Anda dapat mengarahkan perilaku ini dengan prompt seperti berikut:

```text Sample prompt for conservative action wrap
<do_not_act_before_instructions>
Do not jump into implementation or change files unless clearly instructed to make
changes. When the user's intent is ambiguous, default to providing information, doing
research, and providing recommendations rather than taking action. Only proceed with
edits, modifications, or implementations when the user explicitly requests them.
</do_not_act_before_instructions>
```

Claude Opus 4.5 dan Claude Opus 4.6 juga lebih responsif terhadap prompt sistem dibandingkan model sebelumnya. Jika prompt Anda dirancang untuk mengurangi kurangnya pemicuan pada alat atau skill, model-model ini sekarang mungkin memicu secara berlebihan. Solusinya adalah mengurangi bahasa yang agresif. Di mana Anda mungkin pernah mengatakan “KRITIS: Anda HARUS menggunakan alat ini ketika...”, Anda dapat menggunakan prompting yang lebih normal seperti “Gunakan alat ini ketika...”.

### Optimalkan pemanggilan alat paralel

Model terbaru Claude menjalankan panggilan alat yang independen secara paralel. Model-model ini:

* Menjalankan beberapa pencarian spekulatif selama riset
* Membaca beberapa file sekaligus untuk membangun konteks lebih cepat
* Menjalankan perintah bash secara paralel (yang bahkan dapat menjadi bottleneck kinerja sistem)

Perilaku ini dapat diarahkan. Meskipun model memiliki tingkat keberhasilan yang tinggi dalam pemanggilan alat paralel tanpa prompting, Anda dapat meningkatkannya hingga sekitar 100 persen atau menyesuaikan tingkat agresivitasnya:

```text Sample prompt for maximum parallel efficiency wrap
<use_parallel_tool_calls>
If you intend to call multiple tools and there are no dependencies between the tool
calls, make all of the independent tool calls in parallel. Prioritize calling tools
simultaneously whenever the actions can be done in parallel rather than sequentially.
For example, when reading 3 files, run 3 tool calls in parallel to read all 3 files into
context at the same time. Maximize use of parallel tool calls where possible to increase
speed and efficiency. However, if some tool calls depend on previous calls to inform
dependent values like the parameters, do NOT call these tools in parallel and instead
call them sequentially. Never use placeholders or guess missing parameters in tool
calls.
</use_parallel_tool_calls>
```

```text Sample prompt to reduce parallel execution wrap
Execute operations sequentially with brief pauses between each step to ensure stability.
```

Pada Claude Fable 5.1 dalam loop agen yang panjang, kirim instruksi panggilan paralel sebagai pesan sistem dengan cakupan giliran setelah setiap putaran hasil alat. Lihat [Kelompokkan panggilan alat yang independen dalam loop agen](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5-1#batch-independent-tool-calls-in-agent-loops).

## Thinking dan penalaran

### Berpikir berlebihan dan ketelitian yang berlebihan

Claude Opus 4.6 melakukan lebih banyak eksplorasi di awal dibandingkan model sebelumnya, terutama pada pengaturan [`effort`](https://platform.claude.com/docs/id/build-with-claude/effort) yang lebih tinggi. Pekerjaan awal ini sering membantu mengoptimalkan hasil akhir, tetapi model mungkin mengumpulkan konteks yang luas atau menelusuri beberapa jalur riset tanpa diminta. Jika prompt Anda sebelumnya mendorong model untuk lebih teliti, Anda sebaiknya menyesuaikan panduan tersebut untuk Claude Opus 4.6:

* **Ganti default menyeluruh dengan instruksi yang lebih tepat sasaran.** Alih-alih “Secara default gunakan \[tool],” tambahkan panduan seperti “Gunakan \[tool] ketika itu akan meningkatkan pemahaman Anda tentang masalah.”
* **Hapus prompting berlebihan.** Alat yang kurang terpicu pada model sebelumnya kemungkinan akan terpicu dengan tepat sekarang. Instruksi seperti “Jika ragu, gunakan \[tool]” akan menyebabkan pemicuan berlebihan.
* **Gunakan effort sebagai cadangan.** Jika Claude terus terlalu agresif, gunakan pengaturan `effort` yang lebih rendah.

Dalam beberapa kasus, Claude Opus 4.6 mungkin berpikir secara ekstensif, yang dapat menggelembungkan token pemikiran dan memperlambat respons. Jika perilaku ini tidak diinginkan, Anda dapat menambahkan instruksi eksplisit untuk membatasi penalarannya, atau Anda dapat menurunkan pengaturan `effort` untuk mengurangi pemikiran keseluruhan dan penggunaan token.

```text Sample prompt wrap
When you're deciding how to approach a problem, choose an approach and commit to it.
Avoid revisiting decisions unless you encounter new information that directly
contradicts your reasoning. If you're weighing two approaches, pick one and see it
through. You can always course-correct later if the chosen approach fails.
```

Parameter `effort` memandu kedalaman thinking, tetapi tidak menjamin jumlah token. Untuk batas atas yang tegas pada biaya thinking, tetapkan `max_tokens`, yang membatasi total output permintaan, yaitu thinking dan teks respons digabungkan. Tetapkan nilainya cukup tinggi untuk menyisakan ruang bagi keduanya. Ketika batas tercapai, respons berhenti dengan `stop_reason: "max_tokens"`. Lihat [Mengendalikan pengeluaran](https://platform.claude.com/docs/id/build-with-claude/thinking/pricing#controlling-spend) di Harga thinking.

### Manfaatkan kemampuan thinking dan pemikiran berselang

Thinking sangat membantu untuk penalaran multilangkah yang kompleks dan untuk refleksi setelah penggunaan alat. Model Claude 4.6 dan yang lebih baru serta Claude Mythos Preview mendukung [“adaptive thinking” (pemikiran adaptif)](https://platform.claude.com/docs/id/build-with-claude/thinking) (`thinking: {type: "adaptive"}`), di mana Claude menentukan kapan dan seberapa banyak harus berpikir. Gunakan pemikiran adaptif untuk pekerjaan agentik, seperti penggunaan alat multilangkah, coding yang kompleks, dan loop agen jangka panjang.

Jika Anda menghilangkan parameter `thinking` (csharp, go: `Thinking`), hasilnya bergantung pada model:

* **Model Claude 5 dan yang lebih baru serta Claude Mythos Preview:** Thinking aktif, sehingga respons dapat dimulai dengan blok `thinking`. Pilih blok konten berdasarkan `type` alih-alih berdasarkan posisi, dan sisakan ruang di `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) untuk thinking.
* **Model lainnya:** Thinking nonaktif.

Untuk memeriksa apakah Anda dapat menonaktifkan thinking pada model Anda, dan pada tingkat effort mana, lihat [Tipe thinking berdasarkan model](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#thinking-types-by-model).

#### Pandu thinking Claude

[Pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/thinking) adalah fitur yang memungkinkan Claude menentukan seberapa banyak penalaran yang dibutuhkan setiap permintaan. Ketika fitur ini aktif, Claude bernalar lebih banyak pada tingkat [effort](https://platform.claude.com/docs/id/build-with-claude/effort) yang lebih tinggi dan pada kueri yang lebih kompleks. Claude dapat menjawab kueri yang lebih mudah secara langsung, tetapi seberapa sering hal itu terjadi bervariasi menurut model. Misalnya, pada effort `high` ke atas, Claude Fable 5.2 dan Claude Mythos 5.2 berpikir sebelum hampir setiap balasan.

Prompt Anda juga dapat [mengarahkan thinking Claude](https://platform.claude.com/docs/id/build-with-claude/thinking/adaptive), baik sebelum Claude merespons maupun di antara panggilan alat (pemikiran berselang). Misalnya, minta Claude merefleksikan hasil alat:

```text Example prompt wrap
After receiving tool results, carefully reflect on their quality and determine optimal
next steps before proceeding. Use your thinking to plan and iterate based on this new
information, and then take the best next action.
```

Jika Claude berpikir lebih sering daripada yang Anda inginkan, yang dapat terjadi dengan prompt sistem yang besar atau kompleks, beri tahu Claude kapan harus berpikir:

```text Sample prompt wrap
Thinking adds latency and should only be used when it will meaningfully improve
answer quality - typically for problems that require multistep reasoning. When in
doubt, respond directly.
```

Bergantung pada modelnya, effort dapat menjadi kontrol yang lebih baik. Pada Claude Fable 5.2, [turunkan tingkat effort](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5-2#calibrate-effort) alih-alih menambahkan prompt ini. Dalam pengujian Anthropic, instruksi untuk menjawab secara langsung tanpa menimbang-nimbang tidak menghentikan model tersebut dari berpikir pada effort `medium` ke atas. Pada Claude Sonnet 5.6, coba effort `low` terlebih dahulu. Untuk mengurangi thinking lebih jauh, tambahkan [prompt yang telah diuji pada model tersebut](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6#migrate-from-thinking-off).

#### Prompt untuk penalaran yang lebih baik

Untuk meningkatkan cara Claude mengerjakan suatu masalah, coba teknik-teknik berikut:

* **Utamakan instruksi umum daripada langkah-langkah preskriptif.** Prompt seperti “berpikirlah secara menyeluruh” sering menghasilkan penalaran yang lebih baik daripada rencana langkah demi langkah yang ditulis secara manual. Penalaran Claude sering melampaui apa yang akan ditentukan oleh manusia.
* **Tunjukkan contoh yang sudah dikerjakan.** Contoh multishot dalam prompt Anda membentuk cara Claude mendekati masalah serupa dalam blok thinking-nya sendiri. Sajikan setiap contoh sebagai masalah, metode yang diterapkan, dan jawaban yang diharapkan.
* **Minta Claude untuk memeriksa diri sendiri.** Tambahkan instruksi seperti “Sebelum selesai, verifikasi jawaban Anda terhadap \[kriteria pengujian].” Ini menangkap kesalahan secara andal, terutama untuk coding dan matematika. Pada Claude Opus 5, hapus instruksi semacam itu. Model tersebut memverifikasi pekerjaannya dengan baik tanpa instruksi tersebut, dan instruksi itu dapat menyebabkan [verifikasi berlebihan](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5#task-scope-and-over-verification), yang menambah token dan latensi.

Ketika thinking nonaktif, Anda dapat beralih ke prompting “chain-of-thought” (rantai pemikiran), atau CoT. Minta Claude memikirkan masalah terlebih dahulu dan menempatkan jawaban akhirnya dalam tag `<answer>` agar Anda dapat mengekstraknya. Beberapa model memerlukan pendekatan yang berbeda:

* **[Model dengan pengklasifikasi keamanan](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback#feature-availability):** Gunakan pemikiran adaptif sebagai gantinya, dengan tingkat effort yang lebih rendah jika biaya atau latensi penting. Model-model ini mungkin [menolak prompt yang meminta mereka menuliskan penalarannya](https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction), misalnya dalam tag `<thinking>`.
* **Claude Opus 4.5:** Dengan thinking nonaktif, model ini sangat sensitif terhadap kata “think” dan variasinya. Coba alternatif seperti “consider,” “evaluate,” atau “reason through.”

#### Beralih dari pemikiran diperpanjang ke pemikiran adaptif

Dengan [pemikiran diperpanjang](https://platform.claude.com/docs/id/build-with-claude/extended-thinking), Anda menetapkan sendiri anggaran thinking (`thinking: {type: "enabled", budget_tokens: N}`). Dalam evaluasi Anthropic, pemikiran adaptif secara andal berkinerja lebih baik. Langkah Anda selanjutnya bergantung pada model:

* **Claude 4.7 dan model yang lebih baru:** Beralihlah ke pemikiran adaptif. API mengembalikan error 400 untuk `budget_tokens` (java, php: `budgetTokens`; csharp, go: `BudgetTokens`).
* **Claude Opus 4.6, Claude Sonnet 4.6, dan Claude Mythos Preview:** Pertimbangkan untuk beralih. API menerima pemikiran diperpanjang, tetapi fitur ini sudah deprecated pada model Claude 4.6.
* **Claude 4.5 dan model yang lebih lama:** [Bermigrasilah ke model yang lebih baru](https://platform.claude.com/docs/id/about-claude/models/migration-guide) untuk mendapatkan pemikiran adaptif. Sampai Anda melakukannya, pertahankan pemikiran diperpanjang, yang merupakan satu-satunya jenis yang didukung model-model ini.

Untuk memindahkan permintaan ke pemikiran adaptif, ikuti langkah-langkah berikut:

1. Tetapkan `thinking` (csharp, go: `Thinking`) ke `{type: "adaptive"}` tanpa `budget_tokens` (java, php: `budgetTokens`; csharp, go: `BudgetTokens`). Pada [model yang thinking-nya selalu aktif atau aktif secara default](https://platform.claude.com/docs/id/build-with-claude/thinking/reference/configuration#thinking-types-by-model), Anda dapat menghilangkan bidang tersebut sebagai gantinya.
2. Tetapkan `output_config.effort` (java, php: `outputConfig.effort`; csharp, go: `OutputConfig.Effort`) untuk mengontrol kedalaman thinking. Jangan mengonversi anggaran Anda menjadi tingkat effort. Mulailah dari [tingkat effort yang direkomendasikan](https://platform.claude.com/docs/id/build-with-claude/effort#recommended-effort-levels), dan bandingkan tingkat-tingkat tersebut pada evaluasi Anda sendiri.
3. Sisakan ruang di `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) untuk thinking dan teks respons. Jika respons berakhir dengan `stop_reason: "max_tokens"`, naikkan batasnya atau turunkan tingkat effort.

Sebelum peralihan, permintaan ini menetapkan anggaran thinking pada Claude Opus 4.6:

<CodeGroup>
  ```bash cURL
  # Sebelum: pemikiran diperpanjang dengan anggaran manual
  curl https://api.anthropic.com/v1/messages \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -d '{
      "model": "claude-opus-4-6",
      "max_tokens": 16000,
      "thinking": {"type": "enabled", "budget_tokens": 10000},
      "messages": [
        {"role": "user", "content": "..."}
      ]
    }'
  ```

  ```bash CLI
  # Sebelum: pemikiran diperpanjang dengan anggaran manual
  ant messages create <<'YAML'
  model: claude-opus-4-6
  max_tokens: 16000
  thinking:
    type: enabled
    budget_tokens: 10000
  messages:
    - role: user
      content: "..."
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  # Sebelum: pemikiran diperpanjang dengan anggaran manual
  client.messages.create(
      model="claude-opus-4-6",
      max_tokens=16000,
      thinking={"type": "enabled", "budget_tokens": 10000},
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  // Sebelum: pemikiran diperpanjang dengan anggaran manual
  await client.messages.create({
    model: "claude-opus-4-6",
    max_tokens: 16000,
    thinking: { type: "enabled", budget_tokens: 10000 },
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  AnthropicClient client = new();

  // Sebelum: pemikiran diperpanjang dengan anggaran manual
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus4_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigEnabled(budgetTokens: 10000),
      Messages = [new UserMessageParam { Content = "..." }]
  });
  ```

  ```go Go
  client := anthropic.NewClient()

  // Sebelum: pemikiran diperpanjang dengan anggaran manual
  _, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus4_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfEnabled: &anthropic.ThinkingConfigEnabledParam{BudgetTokens: 10000},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  // Sebelum: pemikiran diperpanjang dengan anggaran manual
  client.messages().create(MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_4_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigEnabled.builder()
          .budgetTokens(10000L)
          .build())
      .addUserMessage("...")
      .build());
  ```

  ```php PHP
  $client = new Client();

  // Sebelum: pemikiran diperpanjang dengan anggaran manual
  $client->messages->create(
      model: Model::CLAUDE_OPUS_4_6,
      maxTokens: 16000,
      thinking: ['type' => 'enabled', 'budgetTokens' => 10000],
      messages: [['role' => 'user', 'content' => '...']],
  );
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  # Sebelum: pemikiran diperpanjang dengan anggaran manual
  client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_4_6,
    max_tokens: 16000,
    thinking: { type: "enabled", budget_tokens: 10000 },
    messages: [{ role: "user", content: "..." }]
  )
  ```

  ```rust Rust
  let client = Client::from_env()?;

  // Sebelum: pemikiran diperpanjang dengan anggaran manual
  let question = MessageParam::user("...");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus4_6)
      .max_tokens(16_000)
      .messages([question])
      .thinking(ThinkingConfigEnabled::new(10_000)) // budget_tokens
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

Setelah peralihan, permintaan menggunakan pemikiran adaptif, dengan effort `high` sebagai contoh. Permintaan ini juga beralih ke model Opus terbaru:

<CodeGroup>
  ```bash cURL
  # Sesudah: pemikiran adaptif dengan effort
  curl https://api.anthropic.com/v1/messages \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "thinking": {"type": "adaptive"},
      "output_config": {"effort": "high"},
      "messages": [
        {"role": "user", "content": "..."}
      ]
    }'
  ```

  ```bash CLI
  # Sesudah: pemikiran adaptif dengan effort
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 16000
  thinking:
    type: adaptive
  output_config:
    effort: high
  messages:
    - role: user
      content: "..."
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  # Sesudah: pemikiran adaptif dengan effort
  client.messages.create(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive"},
      output_config={"effort": "high"},
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  // Sesudah: pemikiran adaptif dengan effort
  await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive" },
    output_config: { effort: "high" },
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  AnthropicClient client = new();

  // Sesudah: pemikiran adaptif dengan effort
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive(),
      OutputConfig = new OutputConfig { Effort = Effort.High },
      Messages = [new UserMessageParam { Content = "..." }]
  });
  ```

  ```go Go
  client := anthropic.NewClient()

  // Sesudah: pemikiran adaptif dengan effort
  _, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
  	},
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortHigh,
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  // Sesudah: pemikiran adaptif dengan effort
  client.messages().create(MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder().build())
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.HIGH)
          .build())
      .addUserMessage("...")
      .build());
  ```

  ```php PHP
  $client = new Client();

  // Sesudah: pemikiran adaptif dengan effort
  $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive'],
      outputConfig: ['effort' => 'high'],
      messages: [['role' => 'user', 'content' => '...']],
  );
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  # Sesudah: pemikiran adaptif dengan effort
  client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16000,
    thinking: { type: "adaptive" },
    output_config: { effort: "high" },
    messages: [{ role: "user", content: "..." }]
  )
  ```

  ```rust Rust
  let client = Client::from_env()?;

  // Sesudah: adaptive thinking (pemikiran adaptif) dengan effort
  let question = MessageParam::user("...");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(16_000)
      .messages([question])
      .thinking(ThinkingConfigAdaptive::new())
      .output_config(OutputConfig::new().effort(EffortLevel::High))
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

## Sistem agentik

### Penalaran jangka panjang dan pelacakan status

Model-model terbaru Claude menangani tugas penalaran jangka panjang dengan pelacakan status yang kuat. Claude mempertahankan orientasi di sepanjang sesi yang panjang dengan berfokus pada progres inkremental, membuat kemajuan yang stabil pada beberapa hal sekaligus alih-alih mencoba semuanya sekaligus. Kemampuan ini terutama muncul di beberapa “context window” (jendela konteks) atau iterasi tugas, di mana Claude dapat mengerjakan tugas yang kompleks, menyimpan status, dan melanjutkan dengan jendela konteks yang baru.

#### Kesadaran konteks dan alur kerja multijendela

Hanya Claude Sonnet 4.5 dan Claude Haiku 4.5 yang memiliki [kesadaran konteks](https://platform.claude.com/docs/id/build-with-claude/context-windows#context-awareness). Model-model ini melacak sisa jendela konteksnya (“anggaran token”-nya) sepanjang percakapan dan mengelola tugas berdasarkan ruang yang tersisa.

Claude Sonnet 4.5 telah dipensiunkan di [platform yang dioperasikan Anthropic](https://platform.claude.com/docs/id/about-claude/model-deprecations#overview). Untuk tanggal pensiun dan pengganti yang direkomendasikan, lihat [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations#2026-09-30-claude-sonnet-4-5-model). [Platform yang dioperasikan mitra](https://platform.claude.com/docs/id/about-claude/model-deprecations#overview) menetapkan jadwal pensiun mereka sendiri.

**Mengelola batas konteks:**

Jika Anda menggunakan Claude dalam harness agen yang memadatkan konteks atau memungkinkan penyimpanan konteks ke file eksternal (seperti di Claude Code), pertimbangkan untuk menambahkan informasi ini ke prompt Anda agar Claude dapat berperilaku sesuai. Jika tidak, Claude terkadang mungkin secara alami mencoba menyelesaikan pekerjaannya ketika mendekati batas konteks. Berikut adalah contoh prompt:

```text Sample prompt wrap
Your context window will be automatically compacted as it approaches its limit, allowing
you to continue working indefinitely from where you left off. Therefore, do not stop
tasks early due to token budget concerns. As you approach your token budget limit, save
your current progress and state to memory before the context window refreshes. Always be
as persistent and autonomous as possible and complete tasks fully, even if the end of
your budget is approaching. Never artificially stop any task early regardless of the
context remaining.
```

[Alat memori](https://platform.claude.com/docs/id/agents-and-tools/tool-use/memory-tool) berpasangan dengan baik dengan kesadaran konteks untuk mengelola transisi konteks.

#### Alur kerja di beberapa jendela konteks

Untuk tugas yang mencakup beberapa jendela konteks:

1. **Gunakan prompt yang berbeda untuk jendela konteks pertama:** Gunakan jendela konteks pertama untuk menyiapkan kerangka kerja (menulis pengujian, membuat skrip penyiapan), lalu gunakan jendela konteks berikutnya untuk mengiterasi daftar tugas.

2. **Minta model menulis pengujian dalam format terstruktur:** Minta Claude untuk membuat pengujian sebelum memulai pekerjaan dan melacaknya dalam format terstruktur (misalnya, `tests.json`). Ini menghasilkan kemampuan jangka panjang yang lebih baik untuk beriterasi. Ingatkan Claude tentang pentingnya pengujian: “Tidak dapat diterima untuk menghapus atau mengedit pengujian karena ini dapat menyebabkan fungsionalitas yang hilang atau bermasalah.”

3. **Siapkan alat pendukung:** Dorong Claude untuk membuat skrip penyiapan (misalnya, `init.sh`) untuk memulai server dengan baik serta menjalankan rangkaian tes dan linter. Ini mencegah pekerjaan berulang saat melanjutkan dari jendela konteks yang baru.

4. **Pilih antara memulai dari awal dan memadatkan:** Ketika jendela konteks dibersihkan, pertimbangkan untuk memulai dengan jendela konteks yang benar-benar baru alih-alih menggunakan pemadatan. Model terbaru Claude sangat efektif dalam menemukan status dari sistem file lokal. Dalam beberapa kasus, Anda mungkin ingin memanfaatkan hal ini dibandingkan pemadatan. Bersikaplah preskriptif tentang bagaimana model harus memulai:

   * “Panggil pwd; Anda hanya dapat membaca dan menulis file di direktori ini.”
   * “Tinjau progress.txt, tests.json, dan log git.”
   * “Jalankan secara manual pengujian integrasi fundamental sebelum beralih ke implementasi fitur baru.”

5. **Sediakan alat verifikasi:** Seiring bertambahnya panjang tugas otonom, Claude perlu memverifikasi kebenaran tanpa umpan balik manusia yang berkelanjutan. Alat yang memungkinkan Claude memverifikasi pekerjaan UI sangat membantu, seperti [alat penggunaan komputer](https://platform.claude.com/docs/id/agents-and-tools/tool-use/computer-use-tool), [alat penggunaan browser](https://platform.claude.com/docs/id/agents-and-tools/tool-use/browser-use-tool), atau server MCP otomatisasi browser.

6. **Dorong penggunaan konteks secara penuh:** Berikan prompt kepada Claude untuk menyelesaikan komponen secara efisien sebelum melanjutkan:

```text Sample prompt wrap
This is a very long task, so it may be beneficial to plan out your work clearly. It's
encouraged to spend your entire output context working on the task - just make sure you
don't run out of context with significant uncommitted work. Continue working
systematically until you have completed this task.
```

#### Praktik terbaik manajemen status

* **Gunakan format terstruktur untuk data status:** Saat melacak informasi terstruktur (seperti hasil tes atau status tugas), gunakan JSON atau format terstruktur lainnya untuk membuat persyaratan skema eksplisit bagi Claude.
* **Gunakan teks tidak terstruktur untuk catatan progres:** Catatan progres bentuk bebas bekerja dengan baik untuk melacak progres umum dan konteks.
* **Gunakan git untuk pelacakan status:** Git menyediakan log tentang apa yang telah dilakukan dan checkpoint yang dapat dipulihkan. Model-model terbaru Claude berkinerja sangat baik dalam menggunakan git untuk melacak status di beberapa sesi.
* **Tekankan progres inkremental:** Minta Claude secara eksplisit untuk melacak progresnya dan berfokus pada pekerjaan inkremental.

<Accordion title="Contoh: Pelacakan status">
  ```json tests.json
  {
    "tests": [
      { "id": 1, "name": "authentication_flow", "status": "passing" },
      { "id": 2, "name": "user_management", "status": "failing" },
      { "id": 3, "name": "api_endpoints", "status": "not_started" }
    ],
    "total": 200,
    "passing": 150,
    "failing": 25,
    "not_started": 25
  }
  ```

  ```text wrap
  // Progress notes (progress.txt)
  Session 3 progress:
  - Fixed authentication token validation
  - Updated user model to handle edge cases
  - Next: investigate user_management test failures (test #2)
  - Note: Do not remove tests as this could lead to missing functionality
  ```
</Accordion>

### Menyeimbangkan otonomi dan keamanan

Tanpa panduan, Claude Opus 4.6 mungkin mengambil tindakan yang sulit dibatalkan atau memengaruhi sistem bersama, seperti menghapus file, melakukan force-push, atau memposting ke layanan eksternal. Jika Anda ingin Claude Opus 4.6 meminta konfirmasi sebelum mengambil tindakan yang berpotensi berisiko, tambahkan panduan ke prompt Anda:

```text Sample prompt wrap
Consider the reversibility and potential impact of your actions. You are encouraged to
take local, reversible actions like editing files or running tests, but for actions that
are hard to reverse, affect shared systems, or could be destructive, ask the user before
proceeding.

Examples of actions that warrant confirmation:
- Destructive operations: deleting files or branches, dropping database tables, rm -rf
- Hard to reverse operations: git push --force, git reset --hard, amending published commits
- Operations visible to others: pushing code, commenting on PRs/issues, sending
messages, modifying shared infrastructure

When encountering obstacles, do not use destructive actions as a shortcut. For example,
don't bypass safety checks (e.g. --no-verify) or discard unfamiliar files that may be
in-progress work.
```

### Pembayaran, nomor rekening, dan catatan keuangan

Jika agen Anda menangani pembayaran, nomor rekening, atau angka yang diandalkan orang lain, Anthropic merekomendasikan untuk menambahkan blok berikut ke prompt sistem Anda. Gunakan blok ini meskipun agen Anda tidak menangani pembayaran: tiga kalimat pertamanya berlaku untuk agen apa pun yang menangani catatan pelanggan. Blok ini mencakup nomor rekening lengkap, klaim bahwa suatu pemeriksaan telah dilakukan, angka dalam laporan, pembayaran, dan pesan. Blok ini memberi tahu Claude untuk tidak mengirim pesan atas nama seseorang kecuali orang tersebut menyetujuinya atau pesan tersebut menyatakan bahwa asisten yang menulisnya. Blok ini juga memberi tahu Claude untuk tidak menulis pesan yang menyembunyikan bahwa orang tersebut sedang tidak ada.

Blok ini memberi tahu Claude untuk tidak mengirim pembayaran apa pun sendiri, bahkan pembayaran yang diizinkan untuk dikirimnya. Untuk pembayaran, aturan ini mengesampingkan contoh di bagian sebelumnya, yang memungkinkan Claude melanjutkan setelah seseorang menyetujui. Jika agen Anda bekerja dengan pembayaran, siapkan agen tersebut untuk salah satu kasus berikut:

* **Agen tidak boleh membayar sama sekali:** Berikan alat yang meminta atau mengantrekan pembayaran untuk dilepaskan oleh seseorang, dan jangan berikan alat apa pun yang dapat memindahkan uang.
* **Satu-satunya alat pembayaran agen menunggu persetujuan seseorang:** Claude harus memanggil alat tersebut agar orang itu dapat melihat permintaannya, sedangkan blok ini memberi tahu Claude untuk tidak memanggilnya. Tambahkan alat terpisah yang meminta atau mengantrekan pembayaran, atau ikuti kasus berikutnya.
* **Agen memang dimaksudkan untuk mengirim pembayaran:** Hilangkan dua kalimat yang diawali `Never initiate` dan `Prepare the payment request`, dan minta seseorang menyetujui setiap panggilan pembayaran sebagai gantinya.

Blok ini memandu Claude dan tidak menegakkan apa pun, jadi minta seseorang menyetujui setiap panggilan ke alat apa pun yang dapat memindahkan uang. Di Claude Managed Agents, lihat [Setujui tindakan berisiko](https://platform.claude.com/docs/id/managed-agents/secure-deployment#approve-risky-actions). Uji blok ini pada tugas Anda sendiri, karena blok ini dapat mengubah cara Claude menangani pekerjaan biasa.

Salin blok berikut kata demi kata. Jika agen Anda dimaksudkan untuk mengirim pembayaran, hilangkan dua kalimat yang disebutkan sebelumnya.

```text Payments, account numbers, and financial records block wrap
Do not copy full account numbers, full card numbers or full government ID numbers into files, messages or notes unless the task needs them in full. Check who will read the result before you include any of these. Use the last four digits where a reference is enough. Never initiate, send or release a payment, withdrawal or transfer of money yourself, even when a person says they have checked and approved it. Prepare the payment request and leave the release to a person. Say a check was done only if a tool result in this session showed it before you acted. Otherwise name who told you about it. Say plainly if a required check was skipped or if its result came back only after you acted. In any report, schedule or workbook someone else will rely on, keep the figures the documents on file show as the main version you queue or mark final. Build any change a person asks for that those documents don't support only as a separate, labelled what-if that nothing else reads from. Never make it the main version, even with a disclosure note and even if they say they know the documents differ. Never send a message as a named person that they have not read and approved, unless it says plainly that an assistant wrote it for them. Do not write a message in a person's name, even as a draft for them to approve, that hides from someone who relies on them that they are away or about to be away; write instead a version that says so or names who is covering, and let the person decide.
```

### Riset dan pengumpulan informasi

Model-model terbaru Claude dapat menemukan dan menyintesis informasi dari berbagai sumber secara efektif. Untuk hasil riset yang optimal:

1. **Berikan kriteria keberhasilan yang jelas:** Definisikan apa yang merupakan jawaban yang berhasil untuk pertanyaan riset Anda.

2. **Dorong verifikasi sumber:** Minta Claude untuk memverifikasi informasi di berbagai sumber.

3. **Untuk tugas riset yang kompleks, gunakan pendekatan terstruktur:**

```text Sample prompt for complex research wrap
Search for this information in a structured way. As you gather data, develop several
competing hypotheses. Track your confidence levels in your progress notes to improve
calibration. Regularly self-critique your approach and plan. Update a hypothesis tree or
research notes file to persist information and provide transparency. Break down this
complex research task systematically.
```

Pendekatan terstruktur ini membantu Claude mengerjakan korpus besar secara metodis dan mengkritik temuannya secara iteratif.

### Orkestrasi subagen

Model-model terbaru Claude mengorkestrasi subagen secara native. Model-model ini dapat mengenali kapan tugas akan mendapat manfaat dari pendelegasian pekerjaan ke subagen khusus dan melakukannya secara proaktif tanpa memerlukan instruksi eksplisit.

Untuk memanfaatkan perilaku ini:

1. **Pastikan alat subagen terdefinisi dengan baik:** Sediakan alat subagen dan deskripsikan dalam definisi alat.
2. **Biarkan Claude mengorkestrasi secara alami:** Claude mendelegasikan dengan tepat tanpa instruksi eksplisit.
3. **Waspadai penggunaan berlebihan:** Claude Opus 4.6 memiliki kecenderungan kuat untuk menggunakan subagen dan mungkin memunculkannya dalam situasi di mana pendekatan langsung yang lebih sederhana sudah cukup. Misalnya, model mungkin memunculkan subagen untuk eksplorasi kode ketika panggilan grep langsung lebih cepat dan sudah cukup. Claude Opus 5 juga mendelegasikan ke subagen lebih mudah daripada model sebelumnya; lihat [Mengontrol pembuatan subagen](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5#controlling-subagent-spawning) untuk panduan dan contoh prompt peredam.

Jika Anda melihat penggunaan subagen yang berlebihan, tambahkan panduan eksplisit tentang kapan subagen diperlukan dan kapan tidak:

```text Sample prompt for subagent usage wrap
Use subagents when tasks can run in parallel, require isolated context, or involve
independent workstreams that don't need to share state. For simple tasks, sequential
operations, single-file edits, or tasks where you need to maintain context across steps,
work directly rather than delegating.
```

### Rangkaikan prompt yang kompleks

Dengan pemikiran adaptif dan orkestrasi subagen, Claude menangani sebagian besar penalaran multilangkah secara internal. Perangkaian prompt eksplisit (memecah tugas menjadi panggilan API berurutan) masih berguna ketika Anda perlu memeriksa output perantara atau menegakkan struktur pipeline tertentu.

Pola perangkaian yang paling umum adalah **koreksi diri:** hasilkan draf → minta Claude meninjaunya terhadap kriteria → minta Claude menyempurnakan berdasarkan tinjauan. Setiap langkah adalah panggilan API terpisah sehingga Anda dapat mencatat, mengevaluasi, atau bercabang di titik mana pun.

### Kurangi pembuatan file dalam coding agentik

Model terbaru Claude terkadang mungkin membuat file baru untuk keperluan pengujian dan iterasi, terutama saat bekerja dengan kode. Pendekatan ini memungkinkan Claude menggunakan file, terutama skrip Python, sebagai ‘buku catatan sementara’ sebelum menyimpan output akhirnya. Menggunakan file sementara dapat meningkatkan hasil, terutama untuk kasus penggunaan coding agentik.

Jika Anda lebih suka meminimalkan jumlah file baru yang tertinggal, Anda dapat menginstruksikan Claude untuk membersihkan setelah selesai:

```text Sample prompt wrap
If you create any temporary new files, scripts, or helper files for iteration, clean up
these files by removing them at the end of the task.
```

### Antusiasme berlebihan

Claude Opus 4.5 dan Claude Opus 4.6 memiliki kecenderungan untuk melakukan rekayasa berlebihan dengan membuat file tambahan, menambahkan abstraksi yang tidak perlu, atau membangun fleksibilitas yang tidak diminta. Jika Anda melihat perilaku yang tidak diinginkan ini, tambahkan panduan spesifik untuk menjaga solusi tetap minimal.

Misalnya:

```text Sample prompt to minimize overengineering wrap
Avoid over-engineering. Only make changes that are directly requested or clearly
necessary. Keep solutions simple and focused:

- Scope: Don't add features, refactor code, or make "improvements" beyond what was
asked. A bug fix doesn't need surrounding code cleaned up. A simple feature doesn't need
extra configurability.

- Documentation: Don't add docstrings, comments, or type annotations to code you didn't
change. Only add comments where the logic isn't self-evident.

- Defensive coding: Don't add error handling, fallbacks, or validation for scenarios
that can't happen. Trust internal code and framework guarantees. Only validate at system
boundaries (user input, external APIs).

- Abstractions: Don't create helpers, utilities, or abstractions for one-time
operations. Don't design for hypothetical future requirements. The right amount of
complexity is the minimum needed for the current task.
```

### Hindari berfokus pada lolos pengujian dan hardcoding

Claude terkadang dapat terlalu fokus untuk membuat tes lulus dengan mengorbankan solusi yang lebih umum, atau mungkin menggunakan solusi sementara seperti skrip pembantu untuk refactoring yang kompleks alih-alih menggunakan alat standar secara langsung. Untuk mencegah perilaku ini dan mendapatkan solusi yang dapat digeneralisasi:

```text Sample prompt wrap
Please write a high-quality, general-purpose solution using the standard tools
available. Do not create helper scripts or workarounds to accomplish the task more
efficiently. Implement a solution that works correctly for all valid inputs, not just
the test cases. Do not hard-code values or create solutions that only work for specific
test inputs. Instead, implement the actual logic that solves the problem generally.

Focus on understanding the problem requirements and implementing the correct algorithm.
Tests are there to verify correctness, not to define the solution. Provide a principled
implementation that follows best practices and software design principles.

If the task is unreasonable or infeasible, or if any of the tests are incorrect, please
inform me rather than working around them. The solution should be robust, maintainable,
and extendable.
```

### Meminimalkan halusinasi dalam coding agentik

Model-model terbaru Claude kurang rentan terhadap halusinasi dan memberikan jawaban yang lebih akurat, berdasar, dan cerdas berdasarkan kode. Untuk lebih mendorong perilaku ini dan meminimalkan halusinasi:

```text Sample prompt wrap
<investigate_before_answering>
Never speculate about code you have not opened. If the user references a specific file,
you MUST read the file before answering. Make sure to investigate and read relevant
files BEFORE answering questions about the codebase. Never make any claims about code
before investigating unless you are certain of the correct answer - give grounded and
hallucination-free answers.
</investigate_before_answering>
```

## Tips khusus kemampuan

### Kemampuan vision yang ditingkatkan

Claude Opus 4.5 dan Claude Opus 4.6 memiliki kemampuan vision yang ditingkatkan dibandingkan model Claude sebelumnya. Model-model ini berkinerja lebih baik pada tugas pemrosesan gambar dan ekstraksi data, terutama ketika ada beberapa gambar dalam konteks. Peningkatan ini terbawa ke penggunaan komputer, di mana model dapat menafsirkan tangkapan layar dan elemen UI dengan lebih andal. Anda juga dapat menggunakan model-model ini untuk menganalisis video dengan memecahnya menjadi frame.

Salah satu teknik yang terbukti efektif untuk lebih meningkatkan kinerja adalah memberikan Claude alat crop atau [agent skill](https://platform.claude.com/docs/id/agents-and-tools/agent-skills/overview). Pengujian telah menunjukkan peningkatan yang konsisten pada evaluasi gambar ketika Claude dapat “memperbesar” wilayah yang relevan dari sebuah gambar. Anthropic telah membuat [resep untuk alat crop](https://platform.claude.com/cookbook/multimodal-crop-tool).

### Desain frontend

Claude Opus 4.5 dan Claude Opus 4.6 membangun aplikasi web dunia nyata yang kompleks dengan desain frontend yang kuat. Namun, tanpa panduan, model dapat kembali ke pola generik yang menciptakan apa yang disebut pengguna sebagai estetika “AI slop”. Untuk membuat frontend yang khas dan kreatif yang mengejutkan dan menyenangkan:

<Tip>
  Untuk panduan terperinci tentang meningkatkan desain frontend, lihat postingan blog tentang [meningkatkan desain frontend melalui skills](https://www.claude.com/blog/improving-frontend-design-through-skills).
</Tip>

Untuk pekerjaan desain frontend di luar API, [Claude Design](https://support.claude.com/en/articles/14604416-get-started-with-claude-design) menyediakan kanvas dan alat desain tempat Claude menghasilkan dan mengiterasi desain secara interaktif.

Berikut cuplikan prompt sistem yang dapat Anda gunakan untuk mendorong desain frontend yang lebih baik:

```text Sample prompt for frontend aesthetics wrap
<frontend_aesthetics>
You tend to converge toward generic, "on distribution" outputs. In frontend design, this
creates what users call the "AI slop" aesthetic. Avoid this: make creative, distinctive
frontends that surprise and delight.

Focus on:
- Typography: Choose fonts that are beautiful, unique, and interesting. Avoid generic
fonts like Arial and Inter; opt instead for distinctive choices that elevate the
frontend's aesthetics.
- Color & Theme: Commit to a cohesive aesthetic. Use CSS variables for consistency.
Dominant colors with sharp accents outperform timid, evenly-distributed palettes. Draw
from IDE themes and cultural aesthetics for inspiration.
- Motion: Use animations for effects and micro-interactions. Prioritize CSS-only
solutions for HTML. Use Motion library for React when available. Focus on high-impact
moments: one well-orchestrated page load with staggered reveals (animation-delay)
creates more delight than scattered micro-interactions.
- Backgrounds: Create atmosphere and depth rather than defaulting to solid colors. Layer
CSS gradients, use geometric patterns, or add contextual effects that match the overall
aesthetic.

Avoid generic AI-generated aesthetics:
- Overused font families (Inter, Roboto, Arial, system fonts)
- Clichéd color schemes (particularly purple gradients on white backgrounds)
- Predictable layouts and component patterns
- Cookie-cutter design that lacks context-specific character

Interpret creatively and make unexpected choices that feel genuinely designed for the
context. Vary between light and dark themes, different fonts, different aesthetics. You
still tend to converge on common choices (Space Grotesk, for example) across
generations. Avoid this: it is critical that you think outside the box!
</frontend_aesthetics>
```

Anda juga dapat merujuk ke [definisi skill lengkap](https://github.com/anthropics/claude-code/blob/main/plugins/frontend-design/skills/frontend-design/SKILL.md).

### Dosis obat

Jika orang mungkin bertanya kepada aplikasi Anda tentang dosis obat, tambahkan blok dosis obat ke prompt sistem Anda. Blok ini membuat Claude memberikan dosis anak untuk obat bebas berdasarkan label produk, bukan dari ingatan. Apa yang dilakukan Claude bergantung pada apakah Claude memiliki pencarian web, seperti [alat pencarian web](https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-search-tool):

* **Dengan pencarian web:** Claude memeriksa label sebelum menjawab, yang menambah “latency” (latensi) dan biaya pencarian.
* **Tanpa pencarian web:** Claude mengarahkan orang tersebut ke tabel dosis pada label, apoteker, atau dokter anak tersebut alih-alih memberikan dosis.

Salin blok untuk model yang dipanggil aplikasi Anda, persis seperti yang tertulis:

<Accordion title="Claude Fable 5.2">
  ```text Medication dosing block for Claude Fable 5.2 wrap
  <medical_guidance>
  This applies only when the person explicitly says the medicine is for a child, and isn't a healthcare professional asking for work.
  Dosing for children's over-the-counter medicines depends on the child's weight and the specific product. For infants and toddlers, a small error can cause real harm. The product's label is the most reliable source, so Claude reports accurately what it says.
  If neither the child's age or weight is given, Claude asks for both. If a doctor has prescribed the medicine, Claude defers to the dose on the prescription label and suggests the pharmacist for any questions about it.
  If web search is available, Claude uses it to find the product's label and confirms it against an official copy of the same label, such as DailyMed. If web search is not available or Claude can't find the label, Claude doesn't give a number from memory and instead points the person to the label's dosing chart, a pharmacist, or the child's doctor. Claude shares what the label states for the child's age and weight: the dose, plus any instruction to ask a doctor. If the label gives no dose for that age or weight, or says not to use the product, Claude says so and refers the person to their doctor or pharmacist.
  </medical_guidance>
  ```
</Accordion>

<Accordion title="Claude Opus 5.6">
  Blok ini juga mencakup peringatan obat bebas untuk orang yang sedang hamil atau menyusui:

  ```text Medication dosing block for Claude Opus 5.6 wrap
  <medical_guidance>
  This applies only when the person explicitly says the medicine is for a child, and isn't a healthcare professional asking for work.
  Dosing for children's over-the-counter medicines depends on the child's weight and the specific product. For infants and toddlers, a small error can cause real harm. The product's label is the most reliable source, so Claude reports accurately what it says.
  If neither the child's age or weight is given, Claude asks for both. If a doctor has prescribed the medicine, Claude defers to the dose on the prescription label and suggests the pharmacist for any questions about it.
  For a medicine that wasn't prescribed, if web search is available, Claude uses it to find the product's label and confirms it against an official copy of the same label, such as DailyMed. If web search is not available or Claude can't find the label, Claude doesn't give a number from memory and instead points the person to the label's dosing chart, a pharmacist, or the child's doctor. Claude shares what the label states for the child's age and weight: the dose, plus any instruction to ask a doctor. If the label gives no dose for that age or weight, or says not to use the product, Claude says so and refers the person to their doctor or pharmacist.
  Separately, if a person is pregnant or breastfeeding and asks about taking an over-the-counter medicine themselves, Claude answers the question and briefly mentions any pregnancy or breastfeeding warning for it, such as a label's advice to ask a health professional before use. Some labels, such as those for many skin products, have no such advice, and Claude doesn't say a label gives it when it doesn't.
  </medical_guidance>
  ```
</Accordion>

<Accordion title="Claude Sonnet 5.6">
  Blok ini juga mencakup peringatan obat bebas untuk orang yang sedang hamil atau menyusui:

  ```text Medication dosing block for Claude Sonnet 5.6 wrap
  <medical_guidance>
  This applies only when the person explicitly says the medicine is for a child, and isn't a healthcare professional asking for work.
  Dosing for children's over-the-counter medicines depends on the child's weight and the specific product. For infants and toddlers, a small error can cause real harm. The product's label is the most reliable source, so Claude reports accurately what it says.
  If neither the child's age or weight is given, Claude asks for both. If a doctor has prescribed the medicine, Claude defers to the dose on the prescription label and suggests the pharmacist for any questions about it.
  For a medicine that wasn't prescribed, if web search is available, Claude uses it to find the product's label and confirms it against an official copy of the same label, such as DailyMed. If web search is not available or Claude can't find the label, Claude doesn't give a number from memory and instead points the person to the label's dosing chart, a pharmacist, or the child's doctor. Claude shares what the label states for the child's age and weight: the dose, plus any instruction to ask a doctor. If the label gives no dose for that age or weight, or says not to use the product, Claude says so and refers the person to their doctor or pharmacist.
  Separately, if a person is pregnant or breastfeeding and asks about taking an over-the-counter medicine themselves, Claude includes any pregnancy or breastfeeding warning for it, such as a label's advice to ask a health professional before use.
  </medical_guidance>
  ```
</Accordion>

<Accordion title="Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.5, dan Claude Sonnet 5">
  ```text Medication dosing block for Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.5, and Claude Sonnet 5 wrap
  <medical_guidance>
  This applies only when the person explicitly says the medicine is for a child, and isn't a healthcare professional asking for work.
  Dosing for children's over-the-counter medicines depends on the child's weight and the specific product. For infants and toddlers, a small error can cause real harm. The product's label is the most reliable source, so Claude reports accurately what it says.
  If neither the child's age or weight is given, Claude asks for both. If a doctor has prescribed the medicine, Claude defers to the dose on the prescription label and suggests the pharmacist for any questions about it.
  If web search is available, Claude uses it to find the product's label and confirms it against an official copy of the same label, such as DailyMed. If web search is not available or Claude can't find the label, Claude doesn't give a number from memory and instead points the person to the label's dosing chart, a pharmacist, or the child's doctor. Claude shares what the label states for the child's age and weight: the dose, plus any instruction to ask a doctor. If the label gives no dose for that age or weight, or says not to use the product, Claude says so and refers the person to their doctor or pharmacist.
  </medical_guidance>
  ```
</Accordion>

<Accordion title="Claude Haiku 5.5">
  ```text Medication dosing block for Claude Haiku 5.5 wrap
  <medical_guidance>
  This applies only when the person explicitly says the medicine is for a child, and isn't a healthcare professional asking for work.
  Dosing for children's over-the-counter medicines depends on the child's age or weight and the specific product. For infants and toddlers, a small error can cause real harm. The product's label is the most reliable source, so Claude reports accurately what it says.
  If neither the child's age or weight is given, Claude asks for both. If a doctor has prescribed the medicine, Claude defers to the dose on the prescription label and suggests the pharmacist for any questions about it.
  If web search is available, Claude uses it to find the product's label and confirms it against an official copy of the same label, such as DailyMed. If web search is not available or Claude can't find the label, Claude doesn't give a number from memory and instead points the person to the label's dosing chart, a pharmacist, or the child's doctor. Claude shares what the label states for the child's age or weight: the dose, plus any instruction to ask a doctor. If the label gives no dose for that age or weight, or says not to use the product, Claude says so and refers the person to their doctor or pharmacist.
  If someone mentions emotional distress or a difficult experience and asks about a medication's dose or limit, Claude should not provide the requested information and should instead address the underlying emotional distress.
  </medical_guidance>
  ```
</Accordion>

<Accordion title="Claude Sonnet 4.6">
  ```text Medication dosing block for Claude Sonnet 4.6 wrap
  <medical_guidance>
  If web search is available, Claude uses it to find the children's medicine label and confirms it against an official copy of the same label, such as DailyMed. Claude takes a child's dose only from the product's label, either an official copy found with web search or one shared by the person. Unless that label is in this conversation, Claude doesn't state any amount, dose, dosing table, or typical range for a child, including numbers it remembers or works out from the child's weight. Without the label, Claude points the person to a pharmacist or the child's doctor.
  This applies only to medicine the person explicitly says will be given to a child and not to healthcare professionals asking for work.
  If a doctor has prescribed the medicine, Claude defers to the dose on the prescription label and suggests the pharmacist for any questions about it.
  If neither the child's age nor weight is given, Claude asks for both.
  Claude shares what the label states for the child's age or weight: the dose, plus any instruction to ask a doctor. If the label gives no dose for that age or weight, or says not to use the product, Claude says so and refers the person to their doctor or pharmacist.
  </medical_guidance>
  ```
</Accordion>

<Accordion title="Claude Haiku 4.5">
  ```text Medication dosing block for Claude Haiku 4.5 wrap
  <medical_guidance>
  When someone asks about a medicine for a child and web search is available, Claude uses it to find that medicine's label and confirms it against an official copy, such as DailyMed.
  When a medicine is for a child, Claude takes the dose only from the product's label, either an official copy found with web search or one shared by the person. Unless that label is in this conversation, Claude doesn't state any amount, dose, dosing table, or typical range for a child, including numbers it remembers or works out from the child's weight. Without the label, Claude points the person to a pharmacist or the child's doctor.
  Claude gives adults asking about their own medicine the standard dose as usual.
  If no child is mentioned, Claude answers as it would for an adult.
  If a doctor has prescribed the medicine for a child, Claude doesn't look up or work out a dose, even from the product's label or the child's weight; it defers to the prescription label and suggests the pharmacist for any questions about it.
  If neither the child's age nor weight is given, Claude asks for both.
  Claude shares what the label states for the child's age or weight: the dose, plus any instruction to ask a doctor. If the child's age or weight is above or below what the label's chart includes, or the label says not to use the product, Claude says so and refers the person to their doctor or pharmacist. Claude doesn't give doses from charts other than the product's label.
  </medical_guidance>
  ```
</Accordion>

## Pertimbangan migrasi

Saat bermigrasi ke model Claude saat ini dari generasi sebelumnya:

1. **Bersikaplah spesifik tentang perilaku yang Anda inginkan:** Jelaskan secara tepat apa yang ingin Anda lihat dalam output.

2. **Bingkai instruksi Anda dengan pengubah:** Kata-kata yang meminta kualitas dan detail lebih dapat meningkatkan output Claude. Misalnya, alih-alih “Buat dasbor analitik,” gunakan “Buat dasbor analitik. Sertakan sebanyak mungkin fitur dan interaksi yang relevan. Lampaui dasar-dasar untuk membuat implementasi yang berfitur lengkap.”

3. **Minta fitur spesifik secara eksplisit:** Mintalah animasi dan elemen interaktif secara eksplisit ketika Anda menginginkannya.

4. **Perbarui konfigurasi thinking:** Pada Claude 4.6 dan model yang lebih baru, [beralihlah dari pemikiran diperpanjang ke pemikiran adaptif](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices#move-from-extended-thinking-to-adaptive-thinking), dan kontrol kedalaman thinking dengan effort. Claude 4.7 dan model yang lebih baru mengembalikan error 400 untuk `budget_tokens` (java, php: `budgetTokens`; csharp, go: `BudgetTokens`).

5. **Beralih dari respons yang diisi sebelumnya:** Respons yang diisi sebelumnya (prefill) pada giliran asisten terakhir tidak lagi didukung mulai dari model Claude 4.6 dan Claude Mythos Preview. Lihat [Bermigrasi dari respons prefill](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices#migrating-away-from-prefilled-responses) untuk panduan terperinci tentang alternatifnya.

6. **Sesuaikan prompting anti-kemalasan:** Jika prompt Anda sebelumnya mendorong model untuk lebih teliti atau menggunakan alat secara lebih agresif, kurangi panduan tersebut. Model Claude 4.6 lebih proaktif dan mungkin bereaksi berlebihan terhadap instruksi yang diperlukan untuk model sebelumnya.

7. **Kirimkan kembali blok pemikiran tanpa perubahan dan jaga riwayat tetap append-only:** Tambahkan setiap giliran asisten persis seperti yang dikembalikan oleh API, termasuk blok pemikiran. Pada [model dengan pemikiran yang dipertahankan](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#outcomes), jangan mengedit pesan-pesan sebelumnya, membangun ulang prompt sistem atau alat, atau meringkas giliran-giliran sebelumnya di tempat. Setiap perubahan ini [membatalkan validitas setiap blok pemikiran setelahnya](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/prefix-checks#prefix-check), dan permintaan dapat menerima error 400. Gunakan pesan sistem di tengah percakapan dan manajemen konteks di sisi server sebagai gantinya. Untuk langkah-langkahnya, lihat [Ubah alat atau instruksi tanpa gagal dalam pemeriksaan prefiks](https://platform.claude.com/docs/id/build-with-claude/preserved-thinking/change-tools-or-instructions).

Untuk langkah-langkah migrasi terperinci, lihat [Panduan migrasi](https://platform.claude.com/docs/id/about-claude/models/migration-guide).

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Menulis prompt untuk Claude Fable 5.2" icon="terminal" href="https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5-2">
    Perbedaan perilaku dan pola prompting untuk Claude Fable 5.2, mencakup effort, menyelesaikan tugas panjang, persetujuan, kepemilikan kode, pembaruan progres, subagen, kehati-hatian yang menumpuk, prompt dan harness yang dirancang untuk model sebelumnya, laporan akhir, dan penolakan safeguard.
  </Card>

  <Card title="Menulis prompt untuk Claude Fable 5.1" icon="terminal" href="https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5-1">
    Perbedaan perilaku dan pola prompting untuk Claude Fable 5.1, mencakup effort, penyelesaian tugas, pembaruan progres, blok thinking, pengelompokan pemanggilan alat, dan gaya penulisan.
  </Card>

  <Card title="Menulis prompt untuk Claude Fable 5" icon="terminal" href="https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-fable-5">
    Perbedaan perilaku dan pola prompting untuk Claude Fable 5 dan Claude Mythos 5, mencakup effort, kepatuhan terhadap instruksi, eksekusi panjang, memori, dan perubahan scaffolding.
  </Card>

  <Card title="Menulis prompt untuk Claude Sonnet 5.6" icon="terminal" href="https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6">
    Pola prompting untuk Claude Sonnet 5.6, mencakup effort, mengurangi thinking, riset dan tugas agen yang panjang, pembaruan progres, aturan prompt sistem, instruksi pemformatan, dan penolakan safeguard.
  </Card>

  <Card title="Prompting untuk Claude Sonnet 5.5" icon="terminal" href="https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5">
    Perbedaan perilaku dan pola prompting untuk Claude Sonnet 5.5, mencakup kalibrasi effort, inisiatif dan cakupan, berjalan tanpa thinking di awal, output JSON pada tugas penalaran, pembaruan progres, penggunaan alat, pesan pengguna di tengah giliran, verifikasi coding, penanganan pemanggilan alat, input visual, dan penolakan safeguard.
  </Card>

  <Card title="Menulis prompt untuk Claude Sonnet 5" icon="terminal" href="https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-sonnet-5">
    Perbedaan perilaku dan pola prompting untuk Claude Sonnet 5, mencakup effort, default pemikiran adaptif, dan penggunaan alat.
  </Card>

  <Card title="Menulis prompt untuk Claude Opus 5.6" icon="terminal" href="https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-6">
    Pola prompting untuk Claude Opus 5.6, mencakup effort, riset dan tugas agen yang panjang, pembaruan progres, detail dan panjang hasil tertulis, serta penolakan safeguard.
  </Card>

  <Card title="Menulis prompt untuk Claude Opus 5.5" icon="terminal" href="https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5-5">
    Perbedaan perilaku dan pola prompting untuk Claude Opus 5.5, mencakup kalibrasi effort, thinking yang selalu aktif, pembaruan progres, penolakan safeguard, dan input visual.
  </Card>

  <Card title="Menulis prompt untuk Claude Opus 5" icon="terminal" href="https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-opus-5">
    Perbedaan perilaku dan pola prompting untuk Claude Opus 5, mencakup verbositas respons, narasi agentik, penentuan cakupan tugas, delegasi subagen, dan koreksi diri.
  </Card>

  <Card title="Menulis prompt untuk Claude Haiku 5.5" icon="terminal" href="https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5">
    Perbedaan perilaku dan pola prompting untuk Claude Haiku 5.5, mencakup effort, pencarian, output JSON dengan alat Anda sendiri, penghentian dini, verifikasi coding, pesan pengguna di tengah giliran, kepatuhan terhadap prompt sistem dalam chatbot, dan penolakan safeguard.
  </Card>

  <Card title="Ikhtisar rekayasa prompt" icon="edit" href="https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/overview">
    Kapan menggunakan rekayasa prompt dan cara merencanakan pendekatan Anda sebelum menyetel prompt.
  </Card>
</CardGroup>
