---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/migration
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: a532bc80e45c42ec079b1253fa175b40637be65a623e06db8e5ffd77e578715e
---

---
title: Migrasi
url: https://platform.claude.com/docs/id/managed-agents/migration
description: Pindahkan agen yang sudah ada, yang dibangun di atas Messages API atau Claude Agent SDK, ke Claude Managed Agents.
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
    Claude API: beta
    Amazon Bedrock: beta
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
---

Claude Managed Agents menggantikan loop agen yang Anda tulis sendiri dengan infrastruktur terkelola. Halaman ini membahas apa yang berubah ketika Anda bermigrasi dari loop kustom yang dibangun di atas [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) atau dari [Claude Agent SDK](https://code.claude.com/docs/id/agent-sdk/overview). Halaman ini juga membahas [pemindahan agen ke model baru](https://platform.claude.com/docs/id/managed-agents/migration#migrating-between-model-versions).

Di Amazon Bedrock, sebagian halaman ini tidak berlaku sebagaimana tertulis, jadi baca [Claude Managed Agents untuk Amazon Bedrock](https://platform.claude.com/docs/id/managed-agents/amazon-bedrock#what-differs-from-the-other-guides) terlebih dahulu.

## Dari loop agen Messages API

Jika Anda membangun agen dengan memanggil `client.messages.create()` (csharp: `client.Messages.Create()`; go: `client.Messages.New()`; java, rust: `client.messages().create()`; php: `$client->messages->create()`; cli: `ant messages create`; curl: `POST /v1/messages`) dalam sebuah loop, menjalankan pemanggilan alat sendiri, dan menambahkan hasilnya ke riwayat percakapan, Claude Managed Agents menggantikan sebagian besar kode loop tersebut.

### Apa yang tidak perlu Anda kelola lagi

| Sebelum | Sesudah |
| ----- | ----- |
| Anda memelihara array riwayat percakapan dan mengirimkannya kembali pada setiap giliran. | Sesi menyimpan riwayat di sisi server. Anda mengirim event dan menerima event. |
| Anda mengiterasi blok konten `tool_use`, menjalankan setiap alat, dan kembali ke loop dengan pesan `tool_result`. | Alat bawaan berjalan di dalam sandbox secara otomatis. Anda hanya menangani alat kustom melalui event `agent.custom_tool_use`. |
| Anda menyediakan sandbox sendiri untuk menjalankan kode yang dihasilkan agen. | Sandbox sesi menangani eksekusi kode, operasi file, dan bash. |
| Anda memutuskan kapan loop selesai. | Sesi memancarkan `session.status_idle` ketika agen tidak memiliki hal lain untuk dilakukan. |

### Perbandingan kode

**Sebelum** (loop Messages API, disederhanakan):

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Loop ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Loop ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  messages = [{"role": "user", "content": task}]
  while True:
      response = client.messages.create(
          model="claude-opus-5-6",
          max_tokens=1024,
          messages=messages,
          tools=tools,
      )
      messages.append({"role": "assistant", "content": response.content})
      if response.stop_reason == "end_turn":
          break
      for block in response.content:
          if block.type == "tool_use":
              result = execute_tool(block.name, block.input)
              messages.append(
                  {
                      "role": "user",
                      "content": [
                          {
                              "type": "tool_result",
                              "tool_use_id": block.id,
                              "content": result,
                          }
                      ],
                  }
              )
  ```

  ```typescript TypeScript
  const messages: Anthropic.MessageParam[] = [{ role: "user", content: task }];
  while (true) {
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 1024,
      messages,
      tools
    });
    messages.push({ role: "assistant", content: response.content });
    if (response.stop_reason === "end_turn") {
      break;
    }
    for (const block of response.content) {
      if (block.type === "tool_use") {
        const result = executeTool(block.name, block.input);
        messages.push({
          role: "user",
          content: [
            {
              type: "tool_result",
              tool_use_id: block.id,
              content: result
            }
          ]
        });
      }
    }
  }
  ```

  ```csharp C#
  List<MessageParam> messages = [new UserMessageParam { Content = task }];
  while (true)
  {
      var response = await client.Messages.Create(new()
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 1024,
          Messages = messages,
          Tools = tools,
      });
      messages.Add(new AssistantMessageParam
      {
          Content = new([.. response.Content.Select(block => new ContentBlockParam(block.Json))]),
      });
      if (response.StopReason == StopReason.EndTurn)
      {
          break;
      }
      foreach (var block in response.Content)
      {
          if (block.Value is ToolUseBlock toolUse)
          {
              var result = ExecuteTool(toolUse.Name, toolUse.Input);
              messages.Add(new UserMessageParam
              {
                  Content = new([new ToolResultBlockParam { ToolUseID = toolUse.ID, Content = result }]),
              });
          }
      }
  }
  ```

  ```go Go
  messages := []anthropic.MessageParam{
  	anthropic.NewUserMessage(anthropic.NewTextBlock(task)),
  }
  for {
  	response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 1024,
  		Messages:  messages,
  		Tools:     tools,
  	})
  	if err != nil {
  		log.Fatal(err)
  	}
  	messages = append(messages, response.ToParam())
  	if response.StopReason == anthropic.StopReasonEndTurn {
  		break
  	}
  	for _, block := range response.Content {
  		if toolUse, ok := block.AsAny().(anthropic.ToolUseBlock); ok {
  			result := executeTool(toolUse.Name, toolUse.Input)
  			messages = append(messages, anthropic.NewUserMessage(
  				anthropic.NewToolResultBlock(toolUse.ID, result, false),
  			))
  		}
  	}
  }
  ```

  ```java Java
  var messages = new ArrayList<MessageParam>();
  messages.add(MessageParam.ofUser(task));
  while (true) {
      var response = client.messages().create(MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024)
          .messages(messages)
          .tools(tools)
          .build());
      messages.add(response.toParam());
      if (StopReason.END_TURN.equals(response.stopReason().orElse(null))) {
          break;
      }
      for (var block : response.content()) {
          block.toolUse().ifPresent(toolUse -> {
              var result = executeTool(toolUse.name(), toolUse._input());
              messages.add(MessageParam.ofUserOfContentBlockParams(List.of(
                  ContentBlockParam.ofToolResult(ToolResultBlockParam.builder()
                      .toolUseId(toolUse.id())
                      .content(result)
                      .build()))));
          });
      }
  }
  ```

  ```php PHP
  $messages = [['role' => 'user', 'content' => $task]];
  while (true) {
      $response = $client->messages->create(
          model: 'claude-opus-5-6',
          maxTokens: 1024,
          messages: $messages,
          tools: $tools,
      );
      $messages[] = ['role' => 'assistant', 'content' => $response->content];
      if ($response->stopReason === 'end_turn') {
          break;
      }
      foreach ($response->content as $block) {
          if ($block->type === 'tool_use') {
              $result = executeTool($block->name, $block->input);
              $messages[] = [
                  'role' => 'user',
                  'content' => [
                      [
                          'type' => 'tool_result',
                          'tool_use_id' => $block->id,
                          'content' => $result,
                      ],
                  ],
              ];
          }
      }
  }
  ```

  ```ruby Ruby
  messages = [{ role: "user", content: task }]
  loop do
    response = client.messages.create(
      model: "claude-opus-5-6",
      max_tokens: 1024,
      messages: messages,
      tools: tools
    )
    messages << { role: "assistant", content: response.content }
    break if response.stop_reason == :end_turn
    response.content.each do |block|
      next unless block.type == :tool_use
      result = execute_tool(block.name, block.input)
      messages << {
        role: "user",
        content: [
          {
            type: "tool_result",
            tool_use_id: block.id,
            content: result
          }
        ]
      }
    end
  end
  ```

  ```rust Rust
  let mut params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      .messages([MessageParam::user(task)])
      .tools(tools)
      .build();
  loop {
      let response = client.messages().create(&params).await?;
      if response.stop_reason != Some(StopReason::ToolUse) {
          break;
      }
      let results: Vec<_> = response
          .tool_uses()
          .map(|call| call.result(execute_tool(&call.name, &call.input)))
          .collect();
      params = params
          .add_message(response)
          .add_message(MessageParam::user(results));
  }
  ```
</CodeGroup>

**Sesudah** (Claude Managed Agents):

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Alur kerja ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Alur kerja ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  agent = client.beta.agents.create(
      name="Task Runner",
      model="claude-opus-5-6",
      tools=[{"type": "agent_toolset_20260401"}],
  )

  session = client.beta.sessions.create(
      agent={"type": "agent", "id": agent.id, "version": agent.version},
      environment_id=environment.id,
  )

  with client.beta.sessions.events.stream(session.id) as stream:
      client.beta.sessions.events.send(
          session.id,
          events=[{"type": "user.message", "content": [{"type": "text", "text": task}]}],
      )
      for event in stream:
          if event.type == "session.status_idle":
              break
  ```

  ```typescript TypeScript
  const agent = await client.beta.agents.create({
    name: "Task Runner",
    model: "claude-opus-5-6",
    tools: [{ type: "agent_toolset_20260401" }]
  });

  const session = await client.beta.sessions.create({
    agent: { type: "agent", id: agent.id, version: agent.version },
    environment_id: environment.id
  });

  const stream = await client.beta.sessions.events.stream(session.id);

  await client.beta.sessions.events.send(session.id, {
    events: [
      {
        type: "user.message",
        content: [{ type: "text", text: task }]
      }
    ]
  });

  for await (const event of stream) {
    if (event.type === "session.status_idle") {
      break;
    }
  }
  ```

  ```csharp C#
  var agent = await client.Beta.Agents.Create(new()
  {
      Name = "Task Runner",
      Model = BetaManagedAgentsModel.ClaudeOpus5_6,
      Tools = [new BetaManagedAgentsAgentToolset20260401Params()],
  });

  var session = await client.Beta.Sessions.Create(new()
  {
      Agent = new BetaManagedAgentsAgentParams
      {
          ID = agent.ID,
          Version = agent.Version,
      },
      EnvironmentID = environment.ID,
  });

  var stream = client.Beta.Sessions.Events.StreamStreaming(session.ID);

  await client.Beta.Sessions.Events.Send(session.ID, new()
  {
      Events =
      [
          new BetaManagedAgentsUserMessageEventParams
          {
              Content = [new BetaManagedAgentsTextBlock { Text = task }],
          },
      ],
  });

  await foreach (var streamEvent in stream)
  {
      if (streamEvent.Value is BetaManagedAgentsSessionStatusIdleEvent)
      {
          break;
      }
  }
  ```

  ```go Go
  	agent, err := client.Beta.Agents.New(ctx, anthropic.BetaAgentNewParams{
  		Name: "Task Runner",
  		Model: anthropic.BetaManagedAgentsModelConfigParams{
  			ID: anthropic.BetaManagedAgentsModelClaudeOpus5_6,
  		},
  		Tools: []anthropic.BetaAgentNewParamsToolUnion{{
  			OfAgentToolset20260401: &anthropic.BetaManagedAgentsAgentToolset20260401Params{},
  		}},
  	})
  	if err != nil {
  		log.Fatal(err)
  	}

  	session, err := client.Beta.Sessions.New(ctx, anthropic.BetaSessionNewParams{
  		Agent: anthropic.BetaSessionNewParamsAgentUnion{
  			OfBetaManagedAgentsAgent: &anthropic.BetaManagedAgentsAgentParams{
  				ID:      agent.ID,
  				Version: anthropic.Int(agent.Version),
  			},
  		},
  		EnvironmentID: environment.ID,
  	})
  	if err != nil {
  		log.Fatal(err)
  	}

  	stream := client.Beta.Sessions.Events.StreamEvents(ctx, session.ID, anthropic.BetaSessionEventStreamParams{})
  	defer stream.Close()

  	_, err = client.Beta.Sessions.Events.Send(ctx, session.ID, anthropic.BetaSessionEventSendParams{
  		Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
  			OfUserMessage: &anthropic.BetaManagedAgentsUserMessageEventParams{
  				Content: []anthropic.BetaManagedAgentsUserMessageEventParamsContentUnion{{
  					OfText: &anthropic.BetaManagedAgentsTextBlockParam{
  						Text: task,
  					},
  				}},
  			},
  		}},
  	})
  	if err != nil {
  		log.Fatal(err)
  	}

  	for stream.Next() {
  		event := stream.Current()
  		if event.Type == "session.status_idle" {
  			break
  		}
  	}
  	if err := stream.Err(); err != nil {
  		log.Fatal(err)
  	}
  ```

  ```java Java
      var agent = client.beta().agents().create(
          AgentCreateParams.builder()
              .name("Task Runner")
              .model(BetaManagedAgentsModel.CLAUDE_OPUS_5_6)
              .addTool(BetaManagedAgentsAgentToolset20260401Params.builder().build())
              .build()
      );

      var session = client.beta().sessions().create(
          SessionCreateParams.builder()
              .agent(
                  BetaManagedAgentsAgentParams.builder()
                      .id(agent.id())
                      .version(agent.version())
                      .build()
              )
              .environmentId(environment.id())
              .build()
      );

      try (var stream = client.beta().sessions().events().streamStreaming(session.id())) {
          client.beta().sessions().events().send(
              session.id(),
              EventSendParams.builder()
                  .addEvent(
                      BetaManagedAgentsUserMessageEventParams.builder()
                          .addTextContent(task)
                          .build()
                  )
                  .build()
          );
          stream.stream()
              .takeWhile(event -> !event.isSessionStatusIdle())
              .forEach(_ -> {});
      }
  ```

  ```php PHP
  $agent = $client->beta->agents->create(
      name: 'Task Runner',
      model: 'claude-opus-5-6',
      tools: [
          BetaManagedAgentsAgentToolset20260401Params::with(),
      ],
  );

  $session = $client->beta->sessions->create(
      agent: BetaManagedAgentsAgentParams::with(
          id: $agent->id,
          version: $agent->version,
      ),
      environmentID: $environment->id,
  );

  $stream = $client->beta->sessions->events->streamStream($session->id);

  $client->beta->sessions->events->send(
      $session->id,
      events: [
          [
              'type' => 'user.message',
              'content' => [['type' => 'text', 'text' => $task]],
          ],
      ],
  );

  foreach ($stream as $event) {
      if ($event->type === 'session.status_idle') {
          break;
      }
  }
  ```

  ```ruby Ruby
  agent = client.beta.agents.create(
    name: "Task Runner",
    model: "claude-opus-5-6",
    tools: [{type: "agent_toolset_20260401"}]
  )

  session = client.beta.sessions.create(
    agent: {type: "agent", id: agent.id, version: agent.version},
    environment_id: environment.id
  )

  stream = client.beta.sessions.events.stream_events(session.id)
  client.beta.sessions.events.send_(
    session.id,
    events: [{type: "user.message", content: [{type: "text", text: task}]}]
  )
  stream.each do
    break if it.type == :"session.status_idle"
  end
  ```

  ```rust Rust
  let params = AgentCreateParams::builder()
      .name("Task Runner")
      .model(BetaManagedAgentsModel::ClaudeOpus5_6)
      .add_tool(BetaManagedAgentsAgentToolParams::agent_toolset_20260401())
      .build();
  let agent = client.beta().agents().create(params).await?;

  let params = SessionCreateParams::builder()
      .agent(BetaManagedAgentsAgentParams::new(&agent.id).version(agent.version))
      .environment_id(&environment.id)
      .build();
  let session = client.beta().sessions().create(params).await?;

  let events = client.beta().sessions().events();
  let mut stream = events.stream(&session.id).await?;
  let params = EventSendParams::builder()
      .session_id(&session.id)
      .events([BetaManagedAgentsEventParams::user_message(task)])
      .build();
  events.send(params).await?;
  while let Some(event) = stream.try_next().await? {
      if let Event::SessionStatusIdle(_) = event {
          break;
      }
  }
  ```
</CodeGroup>

### Apa yang Anda kendalikan

* **Prompt sistem dan model:** Field yang sama, pada definisi agen.
* **Alat kustom:** Dideklarasikan dengan JSON Schema. Klien Anda menjalankannya ketika event `agent.custom_tool_use` tiba, bukan di dalam loop permintaan. Lihat [Aliran event sesi](https://platform.claude.com/docs/id/managed-agents/events-and-streaming).
* **Pengaturan pencarian web dan web fetch:** Field `allowed_domains` (java, php: `allowedDomains`; csharp, go: `AllowedDomains`), `blocked_domains` (java, php: `blockedDomains`; csharp, go: `BlockedDomains`), `max_content_tokens` (java, php: `maxContentTokens`; csharp, go: `MaxContentTokens`), dan `user_location` (java, php: `userLocation`; csharp, go: `UserLocation`) yang sama, diatur sekali pada entri `web_search` dan `web_fetch` di array `configs` (csharp, go: `Configs`) milik toolset agen, alih-alih di setiap permintaan. Field `max_uses` (java, php: `maxUses`; csharp, go: `MaxUses`), `citations` (csharp, go: `Citations`), dan `cache_control` (java, php: `cacheControl`; csharp, go: `CacheControl`) tidak tersedia. Lihat [Perbedaan dari alat Messages API](https://platform.claude.com/docs/id/managed-agents/tools-web-restrictions#differences-from-the-messages-api-tools).
* **Konteks:** Anda dapat menyuntikkan konteks melalui prompt sistem, [sumber daya file](https://platform.claude.com/docs/id/managed-agents/files), atau [skill](https://platform.claude.com/docs/id/managed-agents/skills).

## Dari Claude Agent SDK

Jika Anda membangun dengan [Claude Agent SDK](https://code.claude.com/docs/id/agent-sdk/overview), Anda sudah bekerja dengan agen, alat, dan sesi sebagai konsep. Perbedaannya terletak pada tempat semuanya berjalan: SDK berjalan dalam proses yang Anda operasikan, sedangkan Managed Agents berjalan di infrastruktur Anthropic. Sebagian besar migrasi adalah memetakan objek konfigurasi SDK ke padanannya di sisi API.

### Apa yang berubah

| Agent SDK | Managed Agents |
| ----- | ----- |
| `ClaudeAgentOptions(...)` (typescript: `options`) dibuat untuk setiap eksekusi | `client.beta.agents.create(...)` (csharp: `client.Beta.Agents.Create(...)`; go: `client.Beta.Agents.New(...)`; java, rust: `client.beta().agents().create(...)`; php: `$client->beta->agents->create(...)`; cli: `ant beta:agents create`; curl: `POST /v1/agents`) sekali saja. Server menyimpan dan memberi versi pada agen. Lihat [Definisikan agen Anda](https://platform.claude.com/docs/id/managed-agents/agent-setup). |
| `async with ClaudeSDKClient(...)` atau `query(...)` | `client.beta.sessions.create(...)` (csharp: `client.Beta.Sessions.Create(...)`; go: `client.Beta.Sessions.New(...)`; java, rust: `client.beta().sessions().create(...)`; php: `$client->beta->sessions->create(...)`; cli: `ant beta:sessions create`; curl: `POST /v1/sessions`) lalu kirim dan terima [event](https://platform.claude.com/docs/id/managed-agents/events-and-streaming). |
| Fungsi yang didefinisikan dengan `@tool` (typescript: `tool()`), yang dijalankan secara otomatis oleh SDK | Deklarasikan sebagai `{"type": "custom", ...}` pada agen; klien Anda menangani event `agent.custom_tool_use` dan membalas dengan `user.custom_tool_result`. Lihat [Alat](https://platform.claude.com/docs/id/managed-agents/tools). |
| Alat bawaan berjalan di proses Anda terhadap sistem file Anda | `{"type": "agent_toolset_20260401"}` menjalankan alat yang sama di dalam sandbox sesi terhadap `/workspace`. |
| `cwd`, `add_dirs` (typescript: `additionalDirectories`) menunjuk ke path lokal | Unggah atau mount [file](https://platform.claude.com/docs/id/managed-agents/files) sebagai sumber daya sesi. |
| `system_prompt` (typescript: `systemPrompt`) dan hierarki `CLAUDE.md` | Satu string `system` (csharp, go: `System`; ruby: `system_`) pada agen. Setiap pembaruan yang mengubah agen menghasilkan versi baru di sisi server; sematkan sesi ke versi tertentu untuk mempromosikan atau melakukan rollback tanpa deploy. Lihat [Definisikan agen Anda](https://platform.claude.com/docs/id/managed-agents/agent-setup). |
| `mcp_servers` (typescript: `mcpServers`) dikonfigurasi dan diautentikasi di satu tempat | Deklarasikan server pada agen; sediakan kredensial melalui [vault](https://platform.claude.com/docs/id/managed-agents/vaults) pada sesi. |
| `permission_mode` (typescript: `permissionMode`), `can_use_tool` (typescript: `canUseTool`) | [`permission_policy` (java, php: `permissionPolicy`; csharp, go: `PermissionPolicy`)](https://platform.claude.com/docs/id/managed-agents/permission-policies) per alat (`always_allow`, `always_ask`, atau `auto`). Kirim event `user.tool_confirmation` untuk pemanggilan yang dijeda menunggu persetujuan Anda. |

### Perbandingan kode

**Sebelum** (Agent SDK):

<CodeGroup exclude="shell, csharp, go, java, php, ruby">
  ```python Python
  from claude_agent_sdk import (
      ClaudeAgentOptions,
      ClaudeSDKClient,
      create_sdk_mcp_server,
      tool,
  )


  @tool("get_weather", "Get the current weather for a city.", {"city": str})
  async def get_weather(args: dict) -> dict:
      return {"content": [{"type": "text", "text": f"{args['city']}: 18°C, clear"}]}


  options = ClaudeAgentOptions(
      model="claude-opus-5-6",
      system_prompt="You are a concise weather assistant.",
      mcp_servers={
          "weather": create_sdk_mcp_server("weather", "1.0", tools=[get_weather])
      },
  )

  async with ClaudeSDKClient(options=options) as agent:
      await agent.query("What's the weather in Tokyo?")
      async for msg in agent.receive_response():
          print(msg)
  ```

  ```typescript TypeScript
  import { createSdkMcpServer, query, tool } from "@anthropic-ai/claude-agent-sdk";
  import { z } from "zod";

  const getWeather = tool(
    "get_weather",
    "Get the current weather for a city.",
    { city: z.string() },
    async (args) => ({
      content: [{ type: "text", text: `${args.city}: 18°C, clear` }]
    })
  );

  for await (const message of query({
    prompt: "What's the weather in Tokyo?",
    options: {
      model: "claude-opus-5-6",
      systemPrompt: "You are a concise weather assistant.",
      mcpServers: {
        weather: createSdkMcpServer({ name: "weather", version: "1.0", tools: [getWeather] })
      }
    }
  })) {
    console.log(message);
  }
  ```
</CodeGroup>

**Sesudah** (Managed Agents):

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Loop ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Loop ini memerlukan logika lebih dari sekadar satu perintah shell. Gunakan [Anthropic SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/overview) untuk menjalankannya.
  </CodeGroupItem>

  ```python Python
  from anthropic import Anthropic

  client = Anthropic()

  agent = client.beta.agents.create(
      name="weather-agent",
      model="claude-opus-5-6",
      system="You are a concise weather assistant.",
      tools=[
          {
              "type": "custom",
              "name": "get_weather",
              "description": "Get the current weather for a city.",
              "input_schema": {
                  "type": "object",
                  "properties": {"city": {"type": "string"}},
                  "required": ["city"],
              },
          }
      ],
  )
  environment = client.beta.environments.create(
      name="weather-env",
      config={
          "type": "cloud",
          "networking": {"type": "limited", "allow_package_managers": True},
      },
  )

  session = client.beta.sessions.create(
      agent={"type": "agent", "id": agent.id, "version": agent.version},
      environment_id=environment.id,
  )


  def get_weather(city: str) -> str:
      return f"{city}: 18°C, clear"


  with client.beta.sessions.events.stream(session.id) as stream:
      client.beta.sessions.events.send(
          session.id,
          events=[
              {
                  "type": "user.message",
                  "content": [{"type": "text", "text": "What's the weather in Tokyo?"}],
              }
          ],
      )
      for event in stream:
          match event.type:
              case "agent.message":
                  print(
                      "".join(
                          block.text for block in event.content if block.type == "text"
                      )
                  )
              case "agent.custom_tool_use":
                  result = get_weather(**event.input)
                  client.beta.sessions.events.send(
                      session.id,
                      events=[
                          {
                              "type": "user.custom_tool_result",
                              "custom_tool_use_id": event.id,
                              "content": [{"type": "text", "text": result}],
                          }
                      ],
                  )
              case "session.status_idle":
                  if event.stop_reason and event.stop_reason.type == "end_turn":
                      break
  ```

  ```typescript TypeScript
  import Anthropic from "@anthropic-ai/sdk";

  const client = new Anthropic();

  const agent = await client.beta.agents.create({
    name: "weather-agent",
    model: "claude-opus-5-6",
    system: "You are a concise weather assistant.",
    tools: [
      {
        type: "custom",
        name: "get_weather",
        description: "Get the current weather for a city.",
        input_schema: {
          type: "object",
          properties: { city: { type: "string" } },
          required: ["city"]
        }
      }
    ]
  });
  const environment = await client.beta.environments.create({
    name: "weather-env",
    config: {
      type: "cloud",
      networking: { type: "limited", allow_package_managers: true }
    }
  });

  const session = await client.beta.sessions.create({
    agent: { type: "agent", id: agent.id, version: agent.version },
    environment_id: environment.id
  });

  function getWeather({ city }: Record<string, unknown>): string {
    return `${city}: 18°C, clear`;
  }

  const stream = await client.beta.sessions.events.stream(session.id);

  await client.beta.sessions.events.send(session.id, {
    events: [
      {
        type: "user.message",
        content: [{ type: "text", text: "What's the weather in Tokyo?" }]
      }
    ]
  });

  loop: for await (const event of stream) {
    switch (event.type) {
      case "agent.message":
        for (const block of event.content) {
          if (block.type === "text") {
            console.log(block.text);
          }
        }
        break;
      case "agent.custom_tool_use": {
        const result = getWeather(event.input);
        await client.beta.sessions.events.send(session.id, {
          events: [
            {
              type: "user.custom_tool_result",
              custom_tool_use_id: event.id,
              content: [{ type: "text", text: result }]
            }
          ]
        });
        break;
      }
      case "session.status_idle":
        if (event.stop_reason?.type === "end_turn") {
          break loop;
        }
        break;
    }
  }
  ```

  ```csharp C#
  using System.Text.Json;

  using Anthropic.Models.Beta.Agents;
  using Anthropic.Models.Beta.Environments;
  using Anthropic.Models.Beta.Sessions;
  using Anthropic.Models.Beta.Sessions.Events;

  AnthropicClient client = new();

  var agent = await client.Beta.Agents.Create(new()
  {
      Name = "weather-agent",
      Model = BetaManagedAgentsModel.ClaudeOpus5_6,
      System = "You are a concise weather assistant.",
      Tools =
      [
          new BetaManagedAgentsCustomToolParams
          {
              Name = "get_weather",
              Description = "Get the current weather for a city.",
              InputSchema = new()
              {
                  Properties = new Dictionary<string, JsonElement>
                  {
                      ["city"] = JsonSerializer.SerializeToElement(new { type = "string" }),
                  },
                  Required = ["city"],
              },
          },
      ],
  });
  var environment = await client.Beta.Environments.Create(new()
  {
      Name = "weather-env",
      Config = new BetaCloudConfigParams
      {
          Networking = new BetaLimitedNetworkParams { AllowPackageManagers = true },
      },
  });

  var session = await client.Beta.Sessions.Create(new()
  {
      Agent = new BetaManagedAgentsAgentParams
      {
          ID = agent.ID,
          Version = agent.Version,
      },
      EnvironmentID = environment.ID,
  });

  static string GetWeather(string city) => $"{city}: 18°C, clear";

  using var stream = await client.Beta.Sessions.Events.WithRawResponse.StreamStreaming(session.ID);

  await client.Beta.Sessions.Events.Send(session.ID, new()
  {
      Events =
      [
          new BetaManagedAgentsUserMessageEventParams
          {
              Content = [new BetaManagedAgentsTextBlock { Text = "What's the weather in Tokyo?" }],
          },
      ],
  });

  await foreach (var streamEvent in stream.Enumerate())
  {
      if (streamEvent.Value is BetaManagedAgentsAgentMessageEvent message)
      {
          var text = string.Concat(message.Content.Select(block =>
              block.Value is BetaManagedAgentsTextBlock textBlock ? textBlock.Text : ""));
          Console.WriteLine(text);
      }
      else if (streamEvent.Value is BetaManagedAgentsAgentCustomToolUseEvent toolUse)
      {
          var result = GetWeather(toolUse.Input["city"].GetString()!);
          await client.Beta.Sessions.Events.Send(session.ID, new()
          {
              Events =
              [
                  new BetaManagedAgentsUserCustomToolResultEventParams
                  {
                      CustomToolUseID = toolUse.ID,
                      Content = [new BetaManagedAgentsTextBlock { Text = result }],
                  },
              ],
          });
      }
      else if (streamEvent.Value is BetaManagedAgentsSessionStatusIdleEvent idle
          && idle.StopReason?.Value is BetaManagedAgentsSessionEndTurn)
      {
          break;
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()
  ctx := context.Background()

  agent, err := client.Beta.Agents.New(ctx, anthropic.BetaAgentNewParams{
  	Name: "weather-agent",
  	Model: anthropic.BetaManagedAgentsModelConfigParams{
  		ID: anthropic.BetaManagedAgentsModelClaudeOpus5_6,
  	},
  	System: anthropic.String("You are a concise weather assistant."),
  	Tools: []anthropic.BetaAgentNewParamsToolUnion{{
  		OfCustom: &anthropic.BetaManagedAgentsCustomToolParams{
  			Name:        "get_weather",
  			Description: "Get the current weather for a city.",
  			InputSchema: anthropic.BetaManagedAgentsCustomToolInputSchemaParam{
  				Properties: map[string]any{
  					"city": map[string]any{"type": "string"},
  				},
  				Required: []string{"city"},
  			},
  		},
  	}},
  })
  if err != nil {
  	panic(err)
  }
  environment, err := client.Beta.Environments.New(ctx, anthropic.BetaEnvironmentNewParams{
  	Name: "weather-env",
  	Config: anthropic.BetaEnvironmentNewParamsConfigUnion{
  		OfCloud: &anthropic.BetaCloudConfigParams{
  			Networking: anthropic.BetaCloudConfigParamsNetworkingUnion{
  				OfLimited: &anthropic.BetaLimitedNetworkParams{
  					AllowPackageManagers: anthropic.Bool(true),
  				},
  			},
  		},
  	},
  })
  if err != nil {
  	panic(err)
  }

  session, err := client.Beta.Sessions.New(ctx, anthropic.BetaSessionNewParams{
  	Agent: anthropic.BetaSessionNewParamsAgentUnion{
  		OfBetaManagedAgentsAgent: &anthropic.BetaManagedAgentsAgentParams{
  			ID:      agent.ID,
  			Version: anthropic.Int(agent.Version),
  		},
  	},
  	EnvironmentID: environment.ID,
  })
  if err != nil {
  	panic(err)
  }

  getWeather := func(city string) string {
  	return fmt.Sprintf("%s: 18°C, clear", city)
  }

  stream := client.Beta.Sessions.Events.StreamEvents(ctx, session.ID, anthropic.BetaSessionEventStreamParams{})
  defer stream.Close()

  _, err = client.Beta.Sessions.Events.Send(ctx, session.ID, anthropic.BetaSessionEventSendParams{
  	Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
  		OfUserMessage: &anthropic.BetaManagedAgentsUserMessageEventParams{
  			Content: []anthropic.BetaManagedAgentsUserMessageEventParamsContentUnion{{
  				OfText: &anthropic.BetaManagedAgentsTextBlockParam{
  					Text: "What's the weather in Tokyo?",
  				},
  			}},
  		},
  	}},
  })
  if err != nil {
  	panic(err)
  }

  loop:
  for stream.Next() {
  	event := stream.Current()
  	switch event.Type {
  	case "agent.message":
  		for _, block := range event.AsAgentMessage().Content {
  			if block.Type == "text" {
  				fmt.Println(block.Text)
  			}
  		}
  	case "agent.custom_tool_use":
  		toolUse := event.AsAgentCustomToolUse()
  		result := getWeather(toolUse.Input["city"].(string))
  		if _, err := client.Beta.Sessions.Events.Send(ctx, session.ID, anthropic.BetaSessionEventSendParams{
  			Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
  				OfUserCustomToolResult: &anthropic.BetaManagedAgentsUserCustomToolResultEventParams{
  					CustomToolUseID: toolUse.ID,
  					Content: []anthropic.BetaManagedAgentsUserCustomToolResultEventParamsContentUnion{{
  						OfText: &anthropic.BetaManagedAgentsTextBlockParam{
  							Text: result,
  						},
  					}},
  				},
  			}},
  		}); err != nil {
  			panic(err)
  		}
  	case "session.status_idle":
  		idle := event.AsSessionStatusIdle()
  		if _, ok := idle.StopReason.AsAny().(anthropic.BetaManagedAgentsSessionEndTurn); ok {
  			break loop
  		}
  	}
  }
  if err := stream.Err(); err != nil {
  	panic(err)
  }
  ```

  ```java Java
  import java.util.Map;
  import java.util.function.Function;

  import com.anthropic.models.beta.agents.AgentCreateParams;
  import com.anthropic.models.beta.agents.BetaManagedAgentsCustomToolInputSchema;
  import com.anthropic.models.beta.agents.BetaManagedAgentsCustomToolParams;
  import com.anthropic.models.beta.agents.BetaManagedAgentsModel;
  import com.anthropic.models.beta.environments.BetaCloudConfigParams;
  import com.anthropic.models.beta.environments.BetaLimitedNetworkParams;
  import com.anthropic.models.beta.environments.EnvironmentCreateParams;
  import com.anthropic.models.beta.sessions.BetaManagedAgentsAgentParams;
  import com.anthropic.models.beta.sessions.SessionCreateParams;
  import com.anthropic.models.beta.sessions.events.BetaManagedAgentsUserCustomToolResultEventParams;
  import com.anthropic.models.beta.sessions.events.BetaManagedAgentsUserMessageEventParams;
  import com.anthropic.models.beta.sessions.events.EventSendParams;

  var client = AnthropicOkHttpClient.fromEnv();

  var agent = client.beta().agents().create(AgentCreateParams.builder()
      .name("weather-agent")
      .model(BetaManagedAgentsModel.CLAUDE_OPUS_5_6)
      .system("You are a concise weather assistant.")
      .addTool(BetaManagedAgentsCustomToolParams.builder()
          .name("get_weather")
          .description("Get the current weather for a city.")
          .inputSchema(BetaManagedAgentsCustomToolInputSchema.builder()
              .properties(BetaManagedAgentsCustomToolInputSchema.Properties.builder()
                  .putAdditionalProperty("city", JsonValue.from(Map.of("type", "string")))
                  .build())
              .addRequired("city")
              .build())
          .build())
      .build());
  var environment = client.beta().environments().create(EnvironmentCreateParams.builder()
      .name("weather-env")
      .config(BetaCloudConfigParams.builder()
          .networking(BetaLimitedNetworkParams.builder()
              .allowPackageManagers(true)
              .build())
          .build())
      .build());

  var session = client.beta().sessions().create(SessionCreateParams.builder()
      .agent(BetaManagedAgentsAgentParams.builder()
          .id(agent.id())
          .version(agent.version())
          .build())
      .environmentId(environment.id())
      .build());

  Function<String, String> getWeather = city -> city + ": 18°C, clear";

  try (var stream = client.beta().sessions().events().streamStreaming(session.id())) {
      client.beta().sessions().events().send(
          session.id(),
          EventSendParams.builder()
              .addEvent(BetaManagedAgentsUserMessageEventParams.builder()
                  .addTextContent("What's the weather in Tokyo?")
                  .build())
              .build());

      loop:
      for (var event : stream) {
          switch (event.type().value()) {
              case AGENT_MESSAGE -> {
                  for (var block : event.asAgentMessage().content()) {
                      block.text().ifPresent(textBlock -> IO.println(textBlock.text()));
                  }
              }
              case AGENT_CUSTOM_TOOL_USE -> {
                  var toolUse = event.asAgentCustomToolUse();
                  var city = toolUse.input()._additionalProperties().get("city").asStringOrThrow();
                  var result = getWeather.apply(city);
                  client.beta().sessions().events().send(
                      session.id(),
                      EventSendParams.builder()
                          .addEvent(BetaManagedAgentsUserCustomToolResultEventParams.builder()
                              .customToolUseId(toolUse.id())
                              .addTextContent(result)
                              .build())
                          .build());
              }
              case SESSION_STATUS_IDLE -> {
                  if (event.asSessionStatusIdle().stopReason().isEndTurn()) {
                      break loop;
                  }
              }
          }
      }
  }
  ```

  ```php PHP
  use Anthropic\Client;
  use Anthropic\Beta\Agents\BetaManagedAgentsCustomToolInputSchema;
  use Anthropic\Beta\Agents\BetaManagedAgentsCustomToolParams;
  use Anthropic\Beta\Sessions\BetaManagedAgentsAgentParams;
  use Anthropic\Beta\Sessions\Events\ManagedAgentsAgentCustomToolUseEvent;
  use Anthropic\Beta\Sessions\Events\ManagedAgentsAgentMessageEvent;
  use Anthropic\Beta\Sessions\Events\ManagedAgentsSessionEndTurn;
  use Anthropic\Beta\Sessions\Events\ManagedAgentsSessionStatusIdleEvent;
  use Anthropic\Beta\Sessions\Events\ManagedAgentsTextBlock;

  $client = new Client();

  $agent = $client->beta->agents->create(
      name: 'weather-agent',
      model: 'claude-opus-5-6',
      system: 'You are a concise weather assistant.',
      tools: [
          BetaManagedAgentsCustomToolParams::with(
              name: 'get_weather',
              description: 'Get the current weather for a city.',
              inputSchema: BetaManagedAgentsCustomToolInputSchema::with(
                  properties: ['city' => ['type' => 'string']],
                  required: ['city'],
              ),
          ),
      ],
  );
  $environment = $client->beta->environments->create(
      name: 'weather-env',
      config: [
          'type' => 'cloud',
          'networking' => ['type' => 'limited', 'allow_package_managers' => true],
      ],
  );

  $session = $client->beta->sessions->create(
      agent: BetaManagedAgentsAgentParams::with(
          id: $agent->id,
          version: $agent->version,
      ),
      environmentID: $environment->id,
  );

  function getWeather(string $city): string
  {
      return "{$city}: 18°C, clear";
  }

  $stream = $client->beta->sessions->events->streamStream($session->id);

  $client->beta->sessions->events->send(
      $session->id,
      events: [
          [
              'type' => 'user.message',
              'content' => [['type' => 'text', 'text' => "What's the weather in Tokyo?"]],
          ],
      ],
  );

  foreach ($stream as $event) {
      switch (true) {
          case $event instanceof ManagedAgentsAgentMessageEvent:
              foreach ($event->content as $block) {
                  if ($block instanceof ManagedAgentsTextBlock) {
                      echo $block->text . "\n";
                  }
              }
              break;
          case $event instanceof ManagedAgentsAgentCustomToolUseEvent:
              $result = getWeather($event->input['city']);
              $client->beta->sessions->events->send(
                  $session->id,
                  events: [
                      [
                          'type' => 'user.custom_tool_result',
                          'custom_tool_use_id' => $event->id,
                          'content' => [['type' => 'text', 'text' => $result]],
                      ],
                  ],
              );
              break;
          case $event instanceof ManagedAgentsSessionStatusIdleEvent:
              if ($event->stopReason instanceof ManagedAgentsSessionEndTurn) {
                  break 2; // Leave the foreach loop
              }
              break;
      }
  }
  $stream->close();
  ```

  ```ruby Ruby
  require "anthropic"

  client = Anthropic::Client.new

  agent = client.beta.agents.create(
    name: "weather-agent",
    model: Anthropic::Beta::BetaManagedAgentsModel::CLAUDE_OPUS_5_6,
    system_: "You are a concise weather assistant.",
    tools: [
      {
        type: "custom",
        name: "get_weather",
        description: "Get the current weather for a city.",
        input_schema: {
          type: "object",
          properties: {city: {type: "string"}},
          required: ["city"]
        }
      }
    ]
  )
  environment = client.beta.environments.create(
    name: "weather-env",
    config: {type: "cloud", networking: {type: "limited", allow_package_managers: true}}
  )

  session = client.beta.sessions.create(
    agent: {type: "agent", id: agent.id, version: agent.version},
    environment_id: environment.id
  )

  def get_weather(city)
    "#{city}: 18°C, clear"
  end

  stream = client.beta.sessions.events.stream_events(session.id)
  client.beta.sessions.events.send_(
    session.id,
    events: [{type: "user.message", content: [{type: "text", text: "What's the weather in Tokyo?"}]}]
  )

  stream.each do |event|
    case event
    when Anthropic::Beta::Sessions::BetaManagedAgentsAgentMessageEvent
      event.content.each do |block|
        puts block.text if block.is_a?(Anthropic::Beta::Sessions::BetaManagedAgentsTextBlock)
      end
    when Anthropic::Beta::Sessions::BetaManagedAgentsAgentCustomToolUseEvent
      result = get_weather(event.input[:city])
      client.beta.sessions.events.send_(
        session.id,
        events: [
          {
            type: "user.custom_tool_result",
            custom_tool_use_id: event.id,
            content: [{type: "text", text: result}]
          }
        ]
      )
    when Anthropic::Beta::Sessions::BetaManagedAgentsSessionStatusIdleEvent
      break if event.stop_reason.is_a?(Anthropic::Beta::Sessions::BetaManagedAgentsSessionEndTurn)
    end
  end
  ```

  ```rust Rust
  // cargo add serde --features derive
  use anthropic::{
      Client,
      types::beta::{
          agents::{
              AgentCreateParams, BetaManagedAgentsCustomToolInputSchema,
              BetaManagedAgentsCustomToolParams, BetaManagedAgentsModel,
          },
          environments::{BetaCloudConfigParams, BetaLimitedNetworkParams, EnvironmentCreateParams},
          sessions::{
              BetaManagedAgentsAgentParams, SessionCreateParams,
              events::{
                  BetaManagedAgentsAgentMessageContentBlock as Block, BetaManagedAgentsEventParams,
                  BetaManagedAgentsSessionStatusIdleEventStopReason as StopReason,
                  BetaManagedAgentsStreamSessionEvents as Event, EventSendParams,
              },
          },
      },
  };
  use serde_json::json;

  #[derive(serde::Deserialize)]
  struct GetWeather {
      city: String,
  }

  fn get_weather(city: &str) -> String {
      format!("{city}: 18°C, clear")
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let schema = BetaManagedAgentsCustomToolInputSchema::try_from(json!({
          "type": "object",
          "properties": { "city": { "type": "string" } },
          "required": ["city"],
      }))?;
      let tool = BetaManagedAgentsCustomToolParams::builder()
          .name("get_weather")
          .description("Get the current weather for a city.")
          .input_schema(schema)
          .build();
      let params = AgentCreateParams::builder()
          .name("weather-agent")
          .model(BetaManagedAgentsModel::ClaudeOpus5_6)
          .system("You are a concise weather assistant.")
          .add_tool(tool)
          .build();
      let agent = client.beta().agents().create(params).await?;

      let networking = BetaLimitedNetworkParams::new().allow_package_managers(true);
      let params = EnvironmentCreateParams::new("weather-env")
          .config(BetaCloudConfigParams::new().networking(networking));
      let environment = client.beta().environments().create(params).await?;

      let params = SessionCreateParams::builder()
          .agent(BetaManagedAgentsAgentParams::new(&agent.id).version(agent.version))
          .environment_id(&environment.id)
          .build();
      let session = client.beta().sessions().create(params).await?;

      let events = client.beta().sessions().events();
      let mut stream = events.stream(&session.id).await?;
      let message = BetaManagedAgentsEventParams::user_message("What's the weather in Tokyo?");
      let params = EventSendParams::builder()
          .session_id(&session.id)
          .events([message])
          .build();
      events.send(params).await?;

      while let Some(event) = stream.try_next().await? {
          match event {
              Event::AgentMessage(event) => {
                  for block in event.content {
                      if let Block::Text(block) = block {
                          print!("{}", block.text);
                      }
                  }
                  println!();
              }
              Event::AgentCustomToolUse(call) => {
                  let GetWeather { city } = serde_json::from_value(call.input)?;
                  let output = get_weather(&city);
                  let result = BetaManagedAgentsEventParams::user_custom_tool_result(call.id, output);
                  let params = EventSendParams::builder()
                      .session_id(&session.id)
                      .events([result])
                      .build();
                  events.send(params).await?;
              }
              Event::SessionStatusIdle(idle) if let StopReason::EndTurn(_) = idle.stop_reason => {
                  break;
              }
              _ => {}
          }
      }
      Ok(())
  }
  ```
</CodeGroup>

Anda membuat agen dan environment sekali dan menggunakannya kembali di berbagai sesi. Fungsi alat masih berjalan dalam proses Anda. Perbedaannya adalah Anda membaca event `agent.custom_tool_use` dan mengirim hasilnya secara eksplisit, bukan Agent SDK yang mendispatchnya untuk Anda.

### Fitur yang berpindah ke klien Anda

Konsekuensi dari Anthropic menjalankan loop agen adalah beberapa hal yang sebelumnya ditangani SDK secara otomatis kini menjadi tanggung jawab klien Anda.

| Fitur SDK | Pendekatan Managed Agents |
| ----- | ----- |
| Mode perencanaan | Jalankan sesi khusus perencanaan terlebih dahulu, lalu sesi kedua untuk menjalankan rencana tersebut. |
| Gaya output, perintah slash | Terapkan di klien Anda sebelum mengirim `user.message` atau setelah menerima `agent.message`. |
| Hook `PreToolUse` / `PostToolUse` | Klien Anda sudah melihat setiap event `agent.custom_tool_use` sebelum merespons; letakkan logikanya di sana. Untuk alat bawaan, gunakan `permission_policy: always_ask` untuk meninjau setiap pemanggilan. [`auto`](https://platform.claude.com/docs/id/managed-agents/permission-policies#let-the-server-evaluate-each-call-with-auto) memungkinkan server mengevaluasi setiap pemanggilan sebagai gantinya, tetapi jika server menilai suatu pemanggilan aman, pemanggilan tersebut berjalan tanpa mencapai klien Anda. |
| `max_turns` (typescript: `maxTurns`) | Hitung giliran di sisi klien. |

## Daftar periksa migrasi

1. [Buat environment](https://platform.claude.com/docs/id/managed-agents/environments) dengan jaringan dan runtime yang dibutuhkan agen Anda.
2. Pindahkan prompt sistem dan pilihan alat Anda ke [definisi agen](https://platform.claude.com/docs/id/managed-agents/agent-setup).
3. Ganti loop Anda: [buat sesi](https://platform.claude.com/docs/id/managed-agents/sessions) dengan `client.beta.sessions.create()` (go: `client.Beta.Sessions.New()`; csharp: `client.Beta.Sessions.Create()`; java, rust: `client.beta().sessions().create()`; php: `$client->beta->sessions->create()`; cli: `ant beta:sessions create`; curl: `POST /v1/sessions`) dan [stream event-nya](https://platform.claude.com/docs/id/managed-agents/events-and-streaming) dengan `client.beta.sessions.events.stream()` (ruby: `client.beta.sessions.events.stream_events()`; go: `client.Beta.Sessions.Events.StreamEvents()`; csharp: `client.Beta.Sessions.Events.StreamStreaming()`; java: `client.beta().sessions().events().streamStreaming()`; php: `$client->beta->sessions->events->streamStream()`; cli: `ant beta:sessions:events stream`; curl: `GET /v1/sessions/{session_id}/events/stream`; rust: `client.beta().sessions().events().stream()`).
4. Untuk file lokal apa pun yang dibaca agen, unggah melalui [Files API](https://platform.claude.com/docs/id/managed-agents/files) dan mount sebagai `resources` (csharp, go: `Resources`).
5. Untuk handler alat kustom apa pun, jalankan di dalam loop event Anda sebagai respons terhadap event `agent.custom_tool_use`.
6. Jalankan sesi uji sebelum Anda mengarahkan lalu lintas produksi ke alur yang telah dimigrasikan.

## Migrasi antar versi model

Ketika model Claude baru dirilis, perbarui `model` (csharp, go: `Model`) pada [definisi agen](https://platform.claude.com/docs/id/managed-agents/agent-setup) Anda. Perubahan tersebut berlaku pada sesi berikutnya yang Anda buat, kecuali dalam [kasus yang mempertahankan model lama](https://platform.claude.com/docs/id/managed-agents/migration#what-keeps-the-old-model).

### Bersiap untuk model baru

Selesaikan langkah-langkah berikut sebelum Anda memperbarui agen:

1. **Periksa akses Anda.** Pastikan workspace Anda dapat menggunakan model baru, memiliki “rate limit” (batas laju) yang cukup tinggi untuknya, dan memenuhi [persyaratan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) apa pun. Tanpa retensi yang diperlukan, pembaruan dapat berhasil, tetapi sesi melaporkan event `session.error` ketika memanggil model.
2. **Tinjau prompt Anda.** Gunakan [panduan prompting model baru](https://platform.claude.com/docs/id/build-with-claude/prompt-engineering/claude-prompting-best-practices#model-specific-guidance) untuk menyusun draf perubahan pada prompt sistem agen Anda, skill-nya, dan pesan yang Anda kirim.
3. **Tangani penolakan.** Pada event `session.status_idle`, anggap giliran tersebut ditolak jika `stop_details` (java, php: `stopDetails`; csharp, go: `StopDetails`) atau `stop_reason` (java, php: `stopReason`; csharp, go: `StopReason`) memiliki tipe `refusal`. Penolakan yang tidak memberikan detail dapat terlihat seperti akhir giliran biasa.
4. **Periksa pembaruan progres Anda.** Pada [beberapa model](https://platform.claude.com/docs/id/build-with-claude/thinking/progress-updates), seperti Claude Opus 5.5, teks yang lebih panjang yang ditulis agen di antara pemanggilan alat mungkin tidak sampai ke klien Anda. Anda menerima event `agent.thinking`, yang tidak memiliki teks, alih-alih event `agent.message`. Jika Anda menampilkan pembaruan ini kepada pengguna, berikan prompt kepada agen agar setiap pembaruan cukup berupa satu kalimat singkat.
5. **Uji pada salinan agen.** Berikan salinan tersebut model baru, draf prompt Anda, serta pengaturan dan advisor yang Anda pilih di dua bagian berikutnya. Jalankan tugas-tugas umum Anda pada kedua agen, lalu bandingkan hasil, biaya, dan latensinya.

Claude Managed Agents mengelola `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`), `thinking` (csharp, go: `Thinking`), dan riwayat percakapan, sehingga Anda tidak perlu mengubahnya untuk model baru. Untuk latar belakang tentang bagaimana model baru berperilaku secara berbeda, lihat [panduan migrasi](https://platform.claude.com/docs/id/about-claude/models/migration-guide)-nya.

### Pertahankan pengaturan model lainnya

Selain ID model, field `model` (csharp, go: `Model`) dapat menyimpan pengaturan, seperti “inference geo pin” (sematan geo inferensi). Pembaruan ke model baru menggantikan seluruh nilai `model` (csharp, go: `Model`), sehingga pembaruan tersebut mengatur ulang setiap pengaturan yang tidak disertakan:

| Pengaturan | Fungsinya | Jika tidak disertakan |
| ----- | ----- | ----- |
| `effort` (csharp, go: `Effort`) | Mengatur tingkat effort model. | Tingkat default untuk model baru berlaku jika model tersebut menerima tingkat effort. Tingkat tersebut mungkin berbeda dari default Messages API untuk model tersebut. |
| `speed` (csharp, go: `Speed`) | `"fast"` menjalankan model dalam [mode cepat](https://platform.claude.com/docs/id/build-with-claude/fast-mode), dengan harga premium. | Nilainya `"standard"`. |
| `inference_geo` (java, php: `inferenceGeo`; csharp, go: `InferenceGeo`) | Menyematkan [lokasi inferensi berjalan](https://platform.claude.com/docs/id/managed-agents/agent-setup#pin-the-inference-geo). | Agen kehilangan sematannya. Jika agen tersebut [mencantumkan agen lain](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#list-the-subagents) yang memiliki sematan yang sama, API justru mengembalikan error 400, jadi kirimkan sematan tersebut dalam pembaruan. |

[Ambil agen](https://platform.claude.com/docs/id/api/beta/agents/retrieve) untuk melihat pengaturannya saat ini, dan kirim pengaturan yang ingin Anda pertahankan. Pilih kembali tingkat effort, dimulai dari [tingkat yang direkomendasikan untuk model baru](https://platform.claude.com/docs/id/build-with-claude/effort#recommended-effort-levels). Jika model baru tidak mendukung suatu pengaturan, API mengembalikan error 400 dan membiarkan agen apa adanya.

### Jika agen Anda memiliki advisor

[Advisor agen](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#give-the-session-an-advisor) adalah model kedua yang dikonsultasikan oleh agen. Kedua model harus membentuk [pasangan yang valid](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool#model-compatibility) setelah pembaruan, atau API mengembalikan error 400.

Jika advisor saat ini tidak berpasangan dengan model baru, ubah model advisor dalam pembaruan yang sama. Apa yang Anda kirim bergantung pada tipe blok `multiagent` (csharp, go: `Multiagent`) milik agen yang diambil:

* **Tipe `multiagent_20261001`:** Kirim hanya `type` blok tersebut dan pengaturan `advisor` (csharp, go: `Advisor`)-nya. Agen mempertahankan pengaturan blok lainnya.
* **[Tipe `coordinator`](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#move-from-the-coordinator-type):** Kirim seluruh blok sebagaimana diambil, dengan model baru untuk advisor. Setiap pengaturan yang tidak Anda sertakan akan menggunakan nilai default-nya.

Dengan beberapa model advisor, agen membaca saran lengkapnya tetapi klien Anda hanya melihat placeholder (lihat [Varian hasil](https://platform.claude.com/docs/id/agents-and-tools/tool-use/advisor-tool#result-variants)). Model baru mungkin hanya berpasangan dengan advisor semacam itu. Jika kode Anda membaca saran tersebut, periksa [cara kerja konsultasi](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#how-consultations-work) sebelum Anda mengubah salah satu model.

### Kirim pembaruan

Kirim `model` (csharp, go: `Model`) sebagai objek yang menyimpan ID model baru dan setiap pengaturan yang Anda pilih. Sertakan perubahan prompt atau advisor apa pun dalam pembaruan yang sama.

Jika Anda mengelola agen dengan [`ant apply`](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/apply#edit-and-reapply), letakkan objek tersebut di file agen. Jika Anda memperbarui agen dengan cara lain, `ant apply` berikutnya akan menolak untuk berjalan. Dengan [provider Terraform](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/terraform), letakkan objek tersebut di resource agen, atau `terraform apply` berikutnya akan mengembalikan model ke semula.

Contoh berikut memperbarui agen yang Anda ambil, dengan tingkat effort dan sematan geo inferensi. Ubah atau hapus pengaturan tersebut sesuai pilihan Anda. Untuk mempertahankan mode cepat pada model yang mendukungnya, atur juga `speed` (csharp, go: `Speed`) ke `"fast"`.

<CodeGroup defaultLanguage="CLI">
  ```bash cURL
  curl -sS --fail-with-body "https://api.anthropic.com/v1/agents/$AGENT_ID" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01" \
    -H "content-type: application/json" \
    -d '{
      "version": '"$AGENT_VERSION"',
      "model": {
        "id": "claude-opus-5-6",
        "effort": "medium",
        "inference_geo": "us"
      }
    }'
  ```

  <CodeGroupItem>
    ```bash CLI
    ant apply agent.md
    ```

    <File filename="agent.md">
      ```markdown
      ---
      name: Task Runner
      model:
        id: claude-opus-5-6
        effort: medium
        inference_geo: us
      tools:
        - type: agent_toolset_20260401
      ---

      You are a task automation agent. Complete the task you are given end to end.
      ```
    </File>

    Lakukan perubahan ini di file tempat Anda membuat agen. Menerapkan file baru akan membuat agen kedua.
  </CodeGroupItem>

  ```python Python
  updated_agent = client.beta.agents.update(
      agent.id,
      version=agent.version,
      model={
          "id": "claude-opus-5-6",
          "effort": "medium",
          "inference_geo": "us",
      },
  )

  print(updated_agent.model)
  ```

  ```typescript TypeScript
  const updatedAgent = await client.beta.agents.update(agent.id, {
    version: agent.version,
    model: {
      id: "claude-opus-5-6",
      effort: "medium",
      inference_geo: "us"
    }
  });

  console.log(updatedAgent.model);
  ```

  ```csharp C#
  var updatedAgent = await client.Beta.Agents.Update(agent.ID, new()
  {
      Version = agent.Version,
      Model = new BetaManagedAgentsModelConfigParams
      {
          ID = BetaManagedAgentsModel.ClaudeOpus5_6,
          Effort = BetaManagedAgentsEffortLevel.Medium,
          InferenceGeo = "us",
      },
  });

  Console.WriteLine(updatedAgent.Model);
  ```

  ```go Go
  updatedAgent, err := client.Beta.Agents.Update(ctx, agent.ID, anthropic.BetaAgentUpdateParams{
  	Version: anthropic.Int(agent.Version),
  	Model: anthropic.BetaManagedAgentsModelConfigParams{
  		ID: anthropic.BetaManagedAgentsModelClaudeOpus5_6,
  		Effort: anthropic.BetaManagedAgentsModelConfigParamsEffortUnion{
  			OfBetaManagedAgentsEffortMedium: &anthropic.BetaManagedAgentsEffortMediumParam{},
  		},
  		InferenceGeo: anthropic.String("us"),
  	},
  })
  if err != nil {
  	panic(err)
  }

  fmt.Println(updatedAgent.Model.RawJSON())
  ```

  ```java Java
  var updatedAgent = client.beta().agents().update(
      agent.id(),
      AgentUpdateParams.builder()
          .version(agent.version())
          .model(
              BetaManagedAgentsModelConfigParams.builder()
                  .id(BetaManagedAgentsModel.CLAUDE_OPUS_5_6)
                  .effort(
                      BetaManagedAgentsModelConfigParams.Effort.BetaManagedAgentsEffortLevel.MEDIUM
                  )
                  .inferenceGeo("us")
                  .build()
          )
          .build()
  );

  IO.println(updatedAgent.model());
  ```

  ```php PHP
  $updatedAgent = $client->beta->agents->update(
      $agent->id,
      version: $agent->version,
      model: BetaManagedAgentsModelConfigParams::with(
          id: BetaManagedAgentsModel::CLAUDE_OPUS_5_6,
          effort: 'medium',
          inferenceGeo: 'us',
      ),
  );

  echo json_encode($updatedAgent->model), PHP_EOL;
  ```

  ```ruby Ruby
  updated_agent = client.beta.agents.update(
    agent.id,
    version: agent.version,
    model: {
      id: Anthropic::Beta::BetaManagedAgentsModel::CLAUDE_OPUS_5_6,
      effort: "medium",
      inference_geo: "us"
    }
  )

  puts updated_agent.model
  ```

  ```rust Rust
  let model = BetaManagedAgentsModelConfigParams::new(BetaManagedAgentsModel::ClaudeOpus5_6)
      .effort(BetaManagedAgentsEffortLevel::Medium)
      .inference_geo("us");
  let params = AgentUpdateParams::new(&agent.id)
      .version(agent.version)
      .model(model);
  let updated_agent = client.beta().agents().update(params).await?;

  println!("{:#?}", updated_agent.model);
  ```

  ```hcl Terraform
  model = {
    id            = "claude-opus-5-6"
    effort        = { medium = {} }
    inference_geo = "us"
  }
  ```
</CodeGroup>

### Apa yang mempertahankan model lama

Sematan versi, deployment terjadwal, dan agen yang mencantumkan agen ini mempertahankan versi agen lama. Pindahkan masing-masing ke versi baru, seperti yang dijelaskan di [Ketika model dipensiunkan](https://platform.claude.com/docs/id/managed-agents/migration#when-a-model-is-retired). Ulangi ini untuk setiap agen yang Anda perbarui dalam prosesnya, karena agen tersebut juga mendapatkan versi baru.

Jika kode Anda [meng-override model](https://platform.claude.com/docs/id/managed-agents/sessions#override-agent-configuration-for-a-session) saat membuat sesi, atur juga model baru beserta pengaturannya di sana.

### Ketika model dipensiunkan

Claude Managed Agents tidak memindahkan agen Anda ke model yang lebih baru. Lakukan perubahan berikut sebelum tanggal pensiun yang tercantum di [Penghentian model](https://platform.claude.com/docs/id/about-claude/model-deprecations).

| Apa yang menggunakan model | Setelah model dipensiunkan | Apa yang harus dilakukan |
| ----- | ----- | ----- |
| Agen, sebagai modelnya atau sebagai [model advisor](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#give-the-session-an-advisor)-nya | Membuat sesi dengan versi agen tersebut mengembalikan error 400. | Perbarui agen, dan [kirim ulang pengaturan model](https://platform.claude.com/docs/id/managed-agents/agent-setup#update-semantics) yang ingin Anda pertahankan. Jika Anda menyematkan versi saat membuat sesi, sematkan versi yang baru. |
| Agen yang dicantumkan oleh agen lain | Membuat sesi dengan agen yang mencantumkannya mengembalikan error 400. | Perbarui agen yang dicantumkan. Kemudian, perbarui agen yang mencantumkannya agar [daftarnya mereferensikan versi baru](https://platform.claude.com/docs/id/managed-agents/multiagent-orchestration#list-the-subagents). |
| Sesi yang sudah ada, sebagai model agennya | Setiap giliran baru gagal dengan event `session.error` bertipe `model_request_failed_error`. | Buat sesi baru dengan agen yang telah diperbarui. Sesi yang sudah ada [tidak dapat mengubah modelnya](https://platform.claude.com/docs/id/managed-agents/session-operations#updating-the-agent-configuration). |
| Deployment terjadwal | Eksekusi terjadwal berikutnya gagal, dan deployment berhenti memulai sesi. | [Pindahkan deployment](https://platform.claude.com/docs/id/managed-agents/scheduled-deployments#failure-behavior) ke versi agen yang baru. |

Permintaan yang menetapkan model yang sudah dipensiunkan pada agen atau dalam [override sesi](https://platform.claude.com/docs/id/managed-agents/sessions#override-agent-configuration-for-a-session) juga mengembalikan error 400. Override dengan model yang didukung menggantikan model agen yang sudah dipensiunkan untuk sesi tersebut.
