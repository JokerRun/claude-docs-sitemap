---
source: platform
url: https://platform.claude.com/docs/id/home
fetched_at: 2026-12-01T02:18:06.133953Z
sha256: dedcae7f5ee5b4ccdf216e21ab4e711c56a7cb87e9cfabbde445357e83463735
---

---
title: Dokumentasi
url: https://platform.claude.com/docs/id/home
description: Dokumentasi Claude API
---

<HomePage>
  <HomeHero
    eyebrow="Claude Platform"
    title="Mulai membangun
dengan Claude"
    subtitle="Semua yang Anda butuhkan untuk mengintegrasikan Claude ke dalam aplikasi Anda. Dari panggilan API pertama hingga produksi."
  >
    <HomeQuickChip icon="Play" href="https://platform.claude.com/docs/id/get-started">
      Mulai cepat
    </HomeQuickChip>

    <HomeQuickChip icon="Key" href="https://platform.claude.com/settings/keys">
      Dapatkan kunci API di Claude Console
    </HomeQuickChip>

    <HomeQuickChip icon="CodeBrackets" href="https://platform.claude.com/docs/id/api/overview">
      Referensi API
    </HomeQuickChip>

    ```python Python
    import anthropic

    client = anthropic.Anthropic()

    message = client.messages.create(
        model="claude-opus-5-5",
        max_tokens=1024,
        messages=[
            {
                "role": "user",
                "content": "Hello, Claude",
            }
        ],
    )
    for block in message.content:
        if block.type == "text":
            print(block.text)
    ```

    ```typescript TypeScript
    import Anthropic from "@anthropic-ai/sdk";

    const client = new Anthropic();

    const msg = await client.messages.create({
      model: "claude-opus-5-5",
      max_tokens: 1024,
      messages: [
        {
          role: "user",
          content: "Hello, Claude"
        }
      ]
    });
    for (const block of msg.content) {
      if (block.type === "text") {
        console.log(block.text);
      }
    }
    ```

    ```go Go
    import "github.com/anthropics/anthropic-sdk-go/v2"

    client := anthropic.NewClient()
    msg, _ := client.Messages.New(
      context.TODO(),
      anthropic.MessageNewParams{
        Model:     anthropic.ModelClaudeOpus5_5,
        MaxTokens: 1024,
        Messages: []anthropic.MessageParam{
          anthropic.NewUserMessage(
            anthropic.NewTextBlock("Hello, Claude"),
          ),
        },
      },
    )
    for _, block := range msg.Content {
      if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
        fmt.Println(textBlock.Text)
      }
    }
    ```

    ```java Java
    import com.anthropic.client.okhttp.AnthropicOkHttpClient;

    var client = AnthropicOkHttpClient
      .fromEnv();

    var msg = client.messages().create(
      MessageCreateParams.builder()
        .model(Model.CLAUDE_OPUS_5_5)
        .maxTokens(1024)
        .addUserMessage("Hello, Claude")
        .build()
    );
    for (var block : msg.content()) {
      block.text().ifPresent(
        textBlock -> System.out.println(textBlock.text()));
    }
    ```

    ```ruby Ruby
    require "anthropic"

    client = Anthropic::Client.new

    msg = client.messages.create(
      model: "claude-opus-5-5",
      max_tokens: 1024,
      messages: [{
        role: "user",
        content: "Hello, Claude"
      }]
    )
    msg.content.each do |block|
      puts block.text if block.type == :text
    end
    ```

    ```php PHP
    use Anthropic\Client;

    $client = new Client();

    $message = $client->messages->create(
      model: "claude-opus-5-5",
      maxTokens: 1024,
      messages: [['role' => 'user',
        'content' => 'Hello, Claude']],
    );
    foreach ($message->content as $block) {
      if ($block->type === 'text') {
        echo $block->text, PHP_EOL;
      }
    }
    ```

    ```csharp C#
    using Anthropic;

    var client = new AnthropicClient();

    var msg = await client.Messages
      .Create(new() {
        Model = Model.ClaudeOpus5_5,
        MaxTokens = 1024,
        Messages = [new UserMessageParam {
          Content = "Hello, Claude"
        }]
      });
    foreach (var block in msg.Content)
    {
      if (block.TryPickText(out var textBlock))
      {
        Console.WriteLine(textBlock.Text);
      }
    }
    ```

    ```bash cURL
    curl https://api.anthropic.com/v1/messages \
      -H "content-type: application/json" \
      -H "x-api-key: $ANTHROPIC_API_KEY" \
      -H "anthropic-version: 2026-10-21" \
      -d '{
        "model": "claude-opus-5-5",
        "max_tokens": 1024,
        "messages": [{
          "role": "user",
          "content": "Hello, Claude"
        }]
      }'
    ```

    ```bash CLI
    ant messages create \
      --model claude-opus-5-5 \
      --max-tokens 1024 \
      --message '{
        role: user,
        content: "Hello, Claude"
      }'
    ```
  </HomeHero>

  <HomeSection>
    <HomeSectionHeader label="Platform" title="Pilih cara Anda membangun" description="Pilih antarmuka developer yang sesuai dengan pendekatan Anda, dan infrastruktur yang cocok dengan stack Anda." />

    <HomePlatformCards>
      <HomePlatformCard title="Pesan" description="Akses model secara langsung. Anda menyusun setiap giliran, mengelola status percakapan, dan menulis loop alat Anda sendiri." pictogram="code-terminal">
        <HomeCardLink icon="play" href="https://platform.claude.com/docs/id/get-started">
          Mulai cepat
        </HomeCardLink>

        <HomeCardLink icon="book" href="https://platform.claude.com/docs/id/api/messages/create">
          Referensi API
        </HomeCardLink>

        <HomeCardLink icon="code-brackets" href="https://platform.claude.com/docs/id/cli-sdks-libraries/overview">
          SDK Klien
        </HomeCardLink>
      </HomePlatformCard>

      <HomePlatformCard title="Managed Agents" description="Infrastruktur agen yang dikelola sepenuhnya. Deploy dan kelola agen otonom dalam sesi stateful dengan riwayat event yang persisten." pictogram="clouds">
        <HomeCardLink icon="play" href="https://platform.claude.com/docs/id/managed-agents/quickstart">
          Mulai cepat
        </HomeCardLink>

        <HomeCardLink icon="book" href="https://platform.claude.com/docs/id/api/beta/sessions">
          Referensi API
        </HomeCardLink>

        <HomeCardLink icon="brain" href="https://platform.claude.com/docs/id/managed-agents/agent-setup">
          Definisikan agen Anda
        </HomeCardLink>
      </HomePlatformCard>
    </HomePlatformCards>

    <HomePartnerLinks label="Claude juga tersedia di platform cloud berikut:">
      <HomeCloudPartnerLink icon="cloud" href="https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock">
        Amazon Bedrock
      </HomeCloudPartnerLink>

      <HomeCloudPartnerLink icon="cloud" href="https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/overview">
        Google Cloud
      </HomeCloudPartnerLink>

      <HomeCloudPartnerLink icon="cloud" href="https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry">
        Microsoft Foundry
      </HomeCloudPartnerLink>
    </HomePartnerLinks>
  </HomeSection>

  <HomeSection>
    <HomeSectionHeader label="Perjalanan developer" title="Dari ide hingga produksi" description="Ikuti siklus hidupnya atau langsung menuju apa yang Anda butuhkan." />

    <HomeJourney>
      <HomeJourneyTab label="Pesan">
        <HomeJourneyStep title="Memulai">
          <HomeJourneyLink icon="play" href="https://platform.claude.com/docs/id/get-started">
            Mulai cepat
          </HomeJourneyLink>

          <HomeJourneyLink icon="lock" href="https://platform.claude.com/docs/id/manage-claude/authentication">
            Terhubung ke API
          </HomeJourneyLink>

          <HomeJourneyLink icon="settings" href="https://platform.claude.com/docs/id/models/overview">
            Pilih model
          </HomeJourneyLink>

          <HomeJourneyLink icon="code-brackets" href="https://platform.claude.com/docs/id/cli-sdks-libraries/overview">
            Instal SDK
          </HomeJourneyLink>

          <HomeJourneyLink icon="message" href="https://platform.claude.com/playground">
            Coba API di playground Console
          </HomeJourneyLink>
        </HomeJourneyStep>

        <HomeJourneyStep title="Membangun">
          <HomeJourneyLink icon="message" href="https://platform.claude.com/docs/id/api/messages/create">
            Messages API
          </HomeJourneyLink>

          <HomeJourneyLink icon="brain" href="https://platform.claude.com/docs/id/build-with-claude/thinking">
            Pemikiran
          </HomeJourneyLink>

          <HomeJourneyLink icon="image" href="https://platform.claude.com/docs/id/build-with-claude/vision">
            Vision
          </HomeJourneyLink>

          <HomeJourneyLink icon="tool" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/overview">
            Penggunaan alat
          </HomeJourneyLink>

          <HomeJourneyLink icon="compass" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/web-search-tool">
            Pencarian web
          </HomeJourneyLink>

          <HomeJourneyLink icon="code" href="https://platform.claude.com/docs/id/agents-and-tools/tool-use/code-execution-tool">
            Eksekusi kode
          </HomeJourneyLink>

          <HomeJourneyLink icon="database" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs">
            Output terstruktur
          </HomeJourneyLink>

          <HomeJourneyLink icon="lightning" href="https://platform.claude.com/docs/id/build-with-claude/prompt-caching">
            Caching prompt
          </HomeJourneyLink>

          <HomeJourneyLink icon="wifi-high" href="https://platform.claude.com/docs/id/build-with-claude/streaming">
            Streaming
          </HomeJourneyLink>
        </HomeJourneyStep>

        <HomeJourneyStep title="Evaluasi dan rilis">
          <HomeJourneyLink icon="lightbulb" href="https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/overview">
            Praktik terbaik prompting
          </HomeJourneyLink>

          <HomeJourneyLink icon="chart" href="https://platform.claude.com/docs/id/test-and-evaluate/develop-tests">
            Jalankan evaluasi
          </HomeJourneyLink>

          <HomeJourneyLink icon="stack" href="https://platform.claude.com/docs/id/build-with-claude/batch-processing">
            Pengujian batch
          </HomeJourneyLink>

          <HomeJourneyLink icon="verified" href="https://platform.claude.com/docs/id/test-and-evaluate/strengthen-guardrails/increase-consistency">
            Keamanan dan guardrail
          </HomeJourneyLink>

          <HomeJourneyLink icon="bolt" href="https://platform.claude.com/docs/id/api/rate-limits">
            Batas laju dan error
          </HomeJourneyLink>

          <HomeJourneyLink icon="calculator" href="https://platform.claude.com/docs/id/about-claude/pricing">
            Optimasi biaya
          </HomeJourneyLink>
        </HomeJourneyStep>

        <HomeJourneyStep title="Operasikan">
          <HomeJourneyLink icon="settings" href="https://platform.claude.com/docs/id/manage-claude/administering-claude">
            Mengelola Claude
          </HomeJourneyLink>

          <HomeJourneyLink icon="lock" href="https://platform.claude.com/settings/keys">
            Kunci API di Claude Console
          </HomeJourneyLink>

          <HomeJourneyLink icon="chart" href="https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api">
            Pemantauan penggunaan
          </HomeJourneyLink>

          <HomeJourneyLink icon="settings" href="https://platform.claude.com/docs/id/about-claude/models/migration-guide">
            Migrasi model
          </HomeJourneyLink>
        </HomeJourneyStep>
      </HomeJourneyTab>

      <HomeJourneyTab label="Managed Agents">
        <HomeJourneyStep title="Memulai">
          <HomeJourneyLink icon="play" href="https://platform.claude.com/docs/id/managed-agents/quickstart">
            Mulai cepat
          </HomeJourneyLink>

          <HomeJourneyLink icon="lock" href="https://platform.claude.com/docs/id/manage-claude/authentication">
            Terhubung ke API
          </HomeJourneyLink>

          <HomeJourneyLink icon="message" href="https://platform.claude.com/docs/id/managed-agents/onboarding">
            Bangun di Console
          </HomeJourneyLink>
        </HomeJourneyStep>

        <HomeJourneyStep title="Definisikan agen Anda">
          <HomeJourneyLink icon="brain" href="https://platform.claude.com/docs/id/managed-agents/agent-setup">
            Penyiapan agen
          </HomeJourneyLink>

          <HomeJourneyLink icon="tool" href="https://platform.claude.com/docs/id/managed-agents/tools">
            Alat
          </HomeJourneyLink>

          <HomeJourneyLink icon="lock" href="https://platform.claude.com/docs/id/managed-agents/permission-policies">
            Izin alat
          </HomeJourneyLink>
        </HomeJourneyStep>

        <HomeJourneyStep title="Jalankan sesi">
          <HomeJourneyLink icon="wifi-high" href="https://platform.claude.com/docs/id/managed-agents/events-and-streaming">
            Streaming dan event
          </HomeJourneyLink>

          <HomeJourneyLink icon="code-brackets" href="https://platform.claude.com/docs/id/api/beta/sessions">
            Referensi Sessions API
          </HomeJourneyLink>
        </HomeJourneyStep>

        <HomeJourneyStep title="Operasikan">
          <HomeJourneyLink icon="settings" href="https://platform.claude.com/docs/id/manage-claude/administering-claude">
            Mengelola Claude
          </HomeJourneyLink>

          <HomeJourneyLink icon="lock" href="https://platform.claude.com/settings/keys">
            Kunci API di Claude Console
          </HomeJourneyLink>

          <HomeJourneyLink icon="chart" href="https://platform.claude.com/docs/id/manage-claude/usage-cost-analytics-api">
            Pemantauan penggunaan
          </HomeJourneyLink>
        </HomeJourneyStep>
      </HomeJourneyTab>
    </HomeJourney>
  </HomeSection>

  <HomeSection>
    <HomeSectionHeader label="Model" title="Keluarga model Claude" description="Pilih model yang tepat untuk kasus penggunaan Anda." />

    * [Claude Fable 5.2](https://platform.claude.com/docs/id/models/fable-5-2/overview) (`claude-fable-5-2`) — New — *For demanding reasoning and long-horizon agentic work* — Most capable · Research · Multi-day tasks
    * [Claude Opus 5.5](https://platform.claude.com/docs/id/models/opus-5-5/overview) (`claude-opus-5-5`) — New — *For long-running agentic coding and knowledge work* — Complex projects · Agents · Coding
    * [Claude Sonnet 5.5](https://platform.claude.com/docs/id/models/sonnet-5-5/overview) (`claude-sonnet-5-5`) — New — *The best combination of speed and intelligence* — Everyday tasks · Writing · Cost-efficient
    * [Claude Haiku 5.5](https://platform.claude.com/docs/id/models/haiku-5-5/overview) (`claude-haiku-5-5`) — New — *For high-volume, latency-sensitive tasks such as classification, extraction, and routing* — Fastest · Lowest cost · High volume
  </HomeSection>

  <HomeSection last>
    <HomeSectionHeader label="Sumber daya" title="Terus belajar" />

    <CardGroup cols={3}>
      <Card icon="graduation-cap" title="Kursus" href="https://academy.claude.com/courses">
        Kursus interaktif untuk menguasai Claude.
      </Card>

      <Card icon="book" title="Claude Cookbook" href="https://platform.claude.com/cookbook">
        Contoh kode dan pola.
      </Card>

      <Card icon="play" title="Quickstart" href="https://github.com/anthropics/claude-quickstarts">
        Aplikasi awal yang siap di-deploy.
      </Card>

      <Card icon="star" title="Yang baru" href="https://platform.claude.com/docs/id/release-notes/overview">
        Fitur dan pembaruan terbaru.
      </Card>

      <Card icon="terminal" title="Claude Code" href="https://code.claude.com/docs">
        Asisten coding agentik di terminal Anda.
      </Card>
    </CardGroup>
  </HomeSection>
</HomePage>
