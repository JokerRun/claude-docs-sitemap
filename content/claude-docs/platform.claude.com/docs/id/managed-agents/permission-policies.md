---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/permission-policies
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 7de563894de9e2e4a45142cf9a31aeaa742de62f88ce6a300f1d7f6064d92770
---

---
title: Kebijakan izin
url: https://platform.claude.com/docs/id/managed-agents/permission-policies
description: Kendalikan panggilan alat agen, MCP, dan kustom mana yang dapat dijalankan.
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
    Amazon Bedrock:
      availability: beta
      note: Di Amazon Bedrock, toolset agen atau toolset MCP yang dikirim dalam permintaan tanpa kebijakan izin akan mendapatkan `auto`, atau `always_ask` jika `auto` tidak tersedia. Lihat [Default kebijakan izin](https://platform.claude.com/docs/id/managed-agents/amazon-bedrock#permission-policy-defaults).
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
---

“Permission policies” (kebijakan izin) mengontrol panggilan alat mana yang dapat dijalankan di seluruh toolset agen, toolset MCP, dan alat kustom. Aplikasi Anda menjalankan alat kustom sendiri, jadi periksa hasil setiap panggilan sebelum Anda menjalankannya.

Di Amazon Bedrock, sebagian dari apa yang dijelaskan di halaman ini bekerja secara berbeda: lihat [Claude Managed Agents untuk Amazon Bedrock](https://platform.claude.com/docs/id/managed-agents/amazon-bedrock).

## Jenis kebijakan izin

Gunakan `auto` untuk sebagian besar alat. Pada Claude Managed Agents yang di-hosting oleh Anthropic, pemeriksaannya tidak dikenai biaya.

| Kebijakan | Perilaku |
| ----- | ----- |
| `auto` | Server menentukan apakah akan mengizinkan panggilan, menolaknya, atau menanyakannya kepada Anda. |
| `always_ask` | Setiap panggilan menunggu persetujuan Anda. |
| `always_allow` | Panggilan dijalankan tanpa pemeriksaan. |

Di API, toolset agen dan alat kustom default-nya `always_allow`, dan toolset MCP default-nya `always_ask`.

Kebijakan izin mengontrol kapan alat yang diaktifkan berjalan. Untuk menghapus alat dari agen sepenuhnya, nonaktifkan alat tersebut. Lihat [Menonaktifkan alat tertentu](https://platform.claude.com/docs/id/managed-agents/tools#disabling-specific-tools).

## Menetapkan kebijakan untuk toolset

Anda menetapkan kebijakan izin dalam konfigurasi `tools` (csharp, go: `Tools`) agen saat Anda membuat agen, dan Anda dapat mengubahnya nanti dengan [memperbarui agen](https://platform.claude.com/docs/id/managed-agents/agent-setup#update-an-agent). Sesi yang sedang berjalan mempertahankan konfigurasi toolset yang digunakan saat sesi tersebut dibuat. Pembaruan berlaku untuk sesi yang dibuat setelahnya. Untuk mengubah kebijakan sesi yang sudah ada, [perbarui alat sesi tersebut](https://platform.claude.com/docs/id/managed-agents/session-operations#updating-the-agent-configuration).

### Izin toolset agen

Saat membuat agen, Anda dapat menerapkan kebijakan ke setiap alat dalam `agent_toolset_20260401` menggunakan `default_config.permission_policy` (java, php: `defaultConfig.permissionPolicy`; csharp, go: `DefaultConfig.PermissionPolicy`):

<CodeGroup defaultLanguage="CLI">
  ```bash cURL
  curl -fsSL https://api.anthropic.com/v1/agents \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01" \
    -H "content-type: application/json" \
    -d '{
      "name": "Coding Assistant",
      "model": "claude-opus-5-6",
      "tools": [
        {
          "type": "agent_toolset_20260401",
          "default_config": {
            "permission_policy": {"type": "always_ask"}
          }
        }
      ]
    }'
  ```

  <CodeGroupItem>
    ```bash CLI
    ant apply agent.md
    ```

    <File filename="agent.md">
      ```markdown
      ---
      name: Coding Assistant
      model: claude-opus-5-6
      tools:
        - type: agent_toolset_20260401
          default_config:
            permission_policy:
              type: always_ask
      ---
      ```
    </File>
  </CodeGroupItem>

  ```python Python
  agent = client.beta.agents.create(
      name="Coding Assistant",
      model="claude-opus-5-6",
      tools=[
          {
              "type": "agent_toolset_20260401",
              "default_config": {
                  "permission_policy": {"type": "always_ask"},
              },
          },
      ],
  )
  ```

  ```typescript TypeScript
  const agent = await client.beta.agents.create({
    name: "Coding Assistant",
    model: "claude-opus-5-6",
    tools: [
      {
        type: "agent_toolset_20260401",
        default_config: {
          permission_policy: { type: "always_ask" }
        }
      }
    ]
  });
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Agents;

  var agent = await client.Beta.Agents.Create(new()
  {
      Name = "Coding Assistant",
      Model = BetaManagedAgentsModel.ClaudeOpus5_6,
      Tools =
      [
          new BetaManagedAgentsAgentToolset20260401Params
          {
              DefaultConfig = new()
              {
                  PermissionPolicy = new BetaManagedAgentsAlwaysAskPolicy(),
              },
          },
      ],
  });
  ```

  ```go Go
  agent, err := client.Beta.Agents.New(ctx, anthropic.BetaAgentNewParams{
  	Name: "Coding Assistant",
  	Model: anthropic.BetaManagedAgentsModelConfigParams{
  		ID: anthropic.BetaManagedAgentsModelClaudeOpus5_6,
  	},
  	Tools: []anthropic.BetaAgentNewParamsToolUnion{{
  		OfAgentToolset20260401: &anthropic.BetaManagedAgentsAgentToolset20260401Params{
  			DefaultConfig: anthropic.BetaManagedAgentsAgentToolsetDefaultConfigParams{
  				PermissionPolicy: anthropic.BetaManagedAgentsAgentToolsetDefaultConfigParamsPermissionPolicyUnion{
  					OfAlwaysAsk: &anthropic.BetaManagedAgentsAlwaysAskPolicyParam{},
  				},
  			},
  		},
  	}},
  })
  if err != nil {
  	panic(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.agents.*;

  var agent = client.beta().agents().create(
      AgentCreateParams.builder()
          .name("Coding Assistant")
          .model(BetaManagedAgentsModel.CLAUDE_OPUS_5_6)
          .addTool(
              BetaManagedAgentsAgentToolset20260401Params.builder()
                  .defaultConfig(
                      BetaManagedAgentsAgentToolsetDefaultConfigParams.builder()
                          .permissionPolicy(BetaManagedAgentsAlwaysAskPolicy.builder().build())
                          .build()
                  )
                  .build()
          )
          .build()
  );
  ```

  ```php PHP
  use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolset20260401Params;
  use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolsetDefaultConfigParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsAlwaysAskPolicy;

  $agent = $client->beta->agents->create(
      name: 'Coding Assistant',
      model: 'claude-opus-5-6',
      tools: [
          BetaManagedAgentsAgentToolset20260401Params::with(
              defaultConfig: BetaManagedAgentsAgentToolsetDefaultConfigParams::with(
                  permissionPolicy: BetaManagedAgentsAlwaysAskPolicy::with(),
              ),
          ),
      ],
  );
  ```

  ```ruby Ruby
  agent = client.beta.agents.create(
    name: "Coding Assistant",
    model: "claude-opus-5-6",
    tools: [
      {
        type: "agent_toolset_20260401",
        default_config: {
          permission_policy: {type: "always_ask"}
        }
      }
    ]
  )
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::agents::{
          AgentCreateParams, BetaManagedAgentsAgentToolset20260401Params,
          BetaManagedAgentsAgentToolsetDefaultConfigParams, BetaManagedAgentsModel,
          BetaManagedAgentsPermissionPolicy,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let defaults = BetaManagedAgentsAgentToolsetDefaultConfigParams::new()
          .permission_policy(BetaManagedAgentsPermissionPolicy::always_ask());
      let params = AgentCreateParams::builder()
          .name("Coding Assistant")
          .model(BetaManagedAgentsModel::ClaudeOpus5_6)
          .add_tool(BetaManagedAgentsAgentToolset20260401Params::new().default_config(defaults))
          .build();
      let agent = client.beta().agents().create(params).await?;
      Ok(())
  }
  ```

  ```hcl Terraform
  resource "anthropic_beta_agent" "coding_assistant" {
    name  = "Coding Assistant"
    model = { id = "claude-opus-5-6" }
    tools = [
      {
        agent_toolset_20260401 = {
          default_config = {
            permission_policy = { always_ask = {} }
          }
        }
      },
    ]
  }
  ```
</CodeGroup>

`default_config` (java, php: `defaultConfig`; csharp, go: `DefaultConfig`) bersifat opsional. Jika Anda menghilangkannya, toolset agen diaktifkan dengan kebijakan izin default, yaitu `always_allow`.

### Izin toolset MCP

Kebijakan yang Anda tetapkan di `default_config.permission_policy` (java, php: `defaultConfig.permissionPolicy`; csharp, go: `DefaultConfig.PermissionPolicy`) pada entri `mcp_toolset` mencakup alat-alat server MCP, termasuk alat yang ditambahkannya di kemudian hari.

`mcp_server_name` (java, php: `mcpServerName`; csharp: `McpServerName`; go: `MCPServerName`) harus cocok dengan `name` (csharp, go: `Name`) dari sebuah server dalam array `mcp_servers` (java, php: `mcpServers`; csharp: `McpServers`; go: `MCPServers`).

Jika seseorang harus menyetujui setiap panggilan, gunakan `always_ask`, bukan [kebijakan `auto`](https://platform.claude.com/docs/id/managed-agents/permission-policies#let-the-server-evaluate-each-call-with-auto), yang dapat menjalankan panggilan tanpa persetujuan. Gunakan `always_allow` hanya untuk server MCP yang Anda percayai.

Contoh ini menghubungkan server MCP GitHub dan mengizinkan alat-alatnya berjalan tanpa konfirmasi:

<CodeGroup defaultLanguage="CLI">
  ```bash cURL
  curl -fsSL https://api.anthropic.com/v1/agents \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01" \
    -H "content-type: application/json" \
    -d '{
      "name": "Dev Assistant",
      "model": "claude-opus-5-6",
      "mcp_servers": [
        {"type": "url", "name": "github", "url": "https://mcp.example.com/github"}
      ],
      "tools": [
        {"type": "agent_toolset_20260401"},
        {
          "type": "mcp_toolset",
          "mcp_server_name": "github",
          "default_config": {
            "permission_policy": {"type": "always_allow"}
          }
        }
      ]
    }'
  ```

  <CodeGroupItem>
    ```bash CLI
    ant apply agent.md
    ```

    <File filename="agent.md">
      ```markdown
      ---
      name: Dev Assistant
      model: claude-opus-5-6
      mcp_servers:
        - type: url
          name: github
          url: https://mcp.example.com/github
      tools:
        - type: agent_toolset_20260401
        - type: mcp_toolset
          mcp_server_name: github
          default_config:
            permission_policy:
              type: always_allow
      ---
      ```
    </File>
  </CodeGroupItem>

  ```python Python
  agent = client.beta.agents.create(
      name="Dev Assistant",
      model="claude-opus-5-6",
      mcp_servers=[
          {"type": "url", "name": "github", "url": "https://mcp.example.com/github"},
      ],
      tools=[
          {"type": "agent_toolset_20260401"},
          {
              "type": "mcp_toolset",
              "mcp_server_name": "github",
              "default_config": {
                  "permission_policy": {"type": "always_allow"},
              },
          },
      ],
  )
  ```

  ```typescript TypeScript
  const agent = await client.beta.agents.create({
    name: "Dev Assistant",
    model: "claude-opus-5-6",
    mcp_servers: [{ type: "url", name: "github", url: "https://mcp.example.com/github" }],
    tools: [
      { type: "agent_toolset_20260401" },
      {
        type: "mcp_toolset",
        mcp_server_name: "github",
        default_config: {
          permission_policy: { type: "always_allow" }
        }
      }
    ]
  });
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Agents;

  var agent = await client.Beta.Agents.Create(new()
  {
      Name = "Dev Assistant",
      Model = BetaManagedAgentsModel.ClaudeOpus5_6,
      McpServers =
      [
          new()
          {
              Name = "github",
              Url = "https://mcp.example.com/github",
          },
      ],
      Tools =
      [
          new BetaManagedAgentsAgentToolset20260401Params(),
          new BetaManagedAgentsMcpToolsetParams
          {
              McpServerName = "github",
              DefaultConfig = new()
              {
                  PermissionPolicy = new BetaManagedAgentsAlwaysAllowPolicy(),
              },
          },
      ],
  });
  ```

  ```go Go
  agent, err := client.Beta.Agents.New(ctx, anthropic.BetaAgentNewParams{
  	Name: "Dev Assistant",
  	Model: anthropic.BetaManagedAgentsModelConfigParams{
  		ID: anthropic.BetaManagedAgentsModelClaudeOpus5_6,
  	},
  	MCPServers: []anthropic.BetaManagedAgentsURLMCPServerParams{{
  		Name: "github",
  		URL:  "https://mcp.example.com/github",
  	}},
  	Tools: []anthropic.BetaAgentNewParamsToolUnion{
  		{
  			OfAgentToolset20260401: &anthropic.BetaManagedAgentsAgentToolset20260401Params{},
  		},
  		{
  			OfMCPToolset: &anthropic.BetaManagedAgentsMCPToolsetParams{
  				MCPServerName: "github",
  				DefaultConfig: anthropic.BetaManagedAgentsMCPToolsetDefaultConfigParams{
  					PermissionPolicy: anthropic.BetaManagedAgentsMCPToolsetDefaultConfigParamsPermissionPolicyUnion{
  						OfAlwaysAllow: &anthropic.BetaManagedAgentsAlwaysAllowPolicyParam{},
  					},
  				},
  			},
  		},
  	},
  })
  if err != nil {
  	panic(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.agents.*;

  var agent = client.beta().agents().create(
      AgentCreateParams.builder()
          .name("Dev Assistant")
          .model(BetaManagedAgentsModel.CLAUDE_OPUS_5_6)
          .addMcpServer(
              BetaManagedAgentsUrlMcpServerParams.builder()
                  .name("github")
                  .url("https://mcp.example.com/github")
                  .build()
          )
          .addTool(BetaManagedAgentsAgentToolset20260401Params.builder().build())
          .addTool(
              BetaManagedAgentsMcpToolsetParams.builder()
                  .mcpServerName("github")
                  .defaultConfig(
                      BetaManagedAgentsMcpToolsetDefaultConfigParams.builder()
                          .permissionPolicy(BetaManagedAgentsAlwaysAllowPolicy.builder().build())
                          .build()
                  )
                  .build()
          )
          .build()
  );
  ```

  ```php PHP
  use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolset20260401Params;
  use Anthropic\Beta\Agents\BetaManagedAgentsAlwaysAllowPolicy;
  use Anthropic\Beta\Agents\BetaManagedAgentsMCPToolsetDefaultConfigParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsMCPToolsetParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsURLMCPServerParams;

  $agent = $client->beta->agents->create(
      name: 'Dev Assistant',
      model: 'claude-opus-5-6',
      mcpServers: [
          BetaManagedAgentsURLMCPServerParams::with(
              name: 'github',
              url: 'https://mcp.example.com/github',
          ),
      ],
      tools: [
          BetaManagedAgentsAgentToolset20260401Params::with(),
          BetaManagedAgentsMCPToolsetParams::with(
              mcpServerName: 'github',
              defaultConfig: BetaManagedAgentsMCPToolsetDefaultConfigParams::with(
                  permissionPolicy: BetaManagedAgentsAlwaysAllowPolicy::with(),
              ),
          ),
      ],
  );
  ```

  ```ruby Ruby
  agent = client.beta.agents.create(
    name: "Dev Assistant",
    model: "claude-opus-5-6",
    mcp_servers: [
      {type: "url", name: "github", url: "https://mcp.example.com/github"}
    ],
    tools: [
      {type: "agent_toolset_20260401"},
      {
        type: "mcp_toolset",
        mcp_server_name: "github",
        default_config: {
          permission_policy: {type: "always_allow"}
        }
      }
    ]
  )
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::agents::{
          AgentCreateParams, BetaManagedAgentsAgentToolset20260401Params,
          BetaManagedAgentsMcpToolsetDefaultConfigParams, BetaManagedAgentsMcpToolsetParams,
          BetaManagedAgentsModel, BetaManagedAgentsPermissionPolicy,
          BetaManagedAgentsUrlMcpServerParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let server = BetaManagedAgentsUrlMcpServerParams::builder()
          .name("github")
          .url("https://mcp.example.com/github")
          .build();
      let defaults = BetaManagedAgentsMcpToolsetDefaultConfigParams::new()
          .permission_policy(BetaManagedAgentsPermissionPolicy::always_allow());

      let params = AgentCreateParams::builder()
          .name("Dev Assistant")
          .model(BetaManagedAgentsModel::ClaudeOpus5_6)
          .add_mcp_server(server)
          .add_tool(BetaManagedAgentsAgentToolset20260401Params::new())
          .add_tool(BetaManagedAgentsMcpToolsetParams::new("github").default_config(defaults))
          .build();
      let agent = client.beta().agents().create(params).await?;
      Ok(())
  }
  ```

  ```hcl Terraform
  resource "anthropic_beta_agent" "dev_assistant" {
    name  = "Dev Assistant"
    model = { id = "claude-opus-5-6" }
    mcp_servers = [
      { url = { name = "github", url = "https://mcp.example.com/github" } },
    ]
    tools = [
      { agent_toolset_20260401 = {} },
      {
        mcp_toolset = {
          mcp_server_name = "github"
          default_config = {
            permission_policy = { always_allow = {} }
          }
        }
      },
    ]
  }
  ```
</CodeGroup>

## Mengganti kebijakan alat individual

Gunakan array `configs` (csharp, go: `Configs`) untuk mengganti default untuk alat individual. Nilai `name` (csharp, go: `Name`) untuk toolset agen tercantum di [Alat yang tersedia](https://platform.claude.com/docs/id/managed-agents/tools#available-tools). Contoh ini mengizinkan seluruh toolset agen secara default tetapi memerlukan konfirmasi sebelum perintah bash apa pun dijalankan:

<CodeGroup defaultLanguage="CLI">
  ```bash cURL
  curl -fsSL https://api.anthropic.com/v1/agents \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01" \
    -H "content-type: application/json" \
    -d '{
      "name": "Coding Assistant",
      "model": "claude-opus-5-6",
      "tools": [
        {
          "type": "agent_toolset_20260401",
          "default_config": {
            "permission_policy": {"type": "always_allow"}
          },
          "configs": [
            {
              "name": "bash",
              "permission_policy": {"type": "always_ask"}
            }
          ]
        }
      ]
    }'
  ```

  <CodeGroupItem>
    ```bash CLI
    ant apply agent.md
    ```

    <File filename="agent.md">
      ```markdown
      ---
      name: Coding Assistant
      model: claude-opus-5-6
      tools:
        - type: agent_toolset_20260401
          default_config:
            permission_policy:
              type: always_allow
          configs:
            - name: bash
              permission_policy:
                type: always_ask
      ---
      ```
    </File>
  </CodeGroupItem>

  ```python Python
  tools = [
      {
          "type": "agent_toolset_20260401",
          "default_config": {
              "permission_policy": {"type": "always_allow"},
          },
          "configs": [
              {
                  "name": "bash",
                  "permission_policy": {"type": "always_ask"},
              },
          ],
      },
  ]
  ```

  ```typescript TypeScript
  const tools = [
    {
      type: "agent_toolset_20260401",
      default_config: {
        permission_policy: { type: "always_allow" }
      },
      configs: [
        {
          name: "bash",
          permission_policy: { type: "always_ask" }
        }
      ]
    }
  ] satisfies Anthropic.Beta.AgentCreateParams["tools"];
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Agents;
  using Tool = Anthropic.Models.Beta.Agents.Tool;

  Tool[] tools =
  [
      new BetaManagedAgentsAgentToolset20260401Params
      {
          DefaultConfig = new()
          {
              PermissionPolicy = new BetaManagedAgentsAlwaysAllowPolicy(),
          },
          Configs =
          [
              new BetaManagedAgentsBashToolConfigParams
              {
                  PermissionPolicy = new BetaManagedAgentsAlwaysAskPolicy(),
              },
          ],
      },
  ];
  ```

  ```go Go
  tools := []anthropic.BetaAgentNewParamsToolUnion{{
  	OfAgentToolset20260401: &anthropic.BetaManagedAgentsAgentToolset20260401Params{
  		DefaultConfig: anthropic.BetaManagedAgentsAgentToolsetDefaultConfigParams{
  			PermissionPolicy: anthropic.BetaManagedAgentsAgentToolsetDefaultConfigParamsPermissionPolicyUnion{
  				OfAlwaysAllow: &anthropic.BetaManagedAgentsAlwaysAllowPolicyParam{},
  			},
  		},
  		Configs: []anthropic.BetaManagedAgentsAgentToolConfigParamsUnion{{
  			OfBash: &anthropic.BetaManagedAgentsBashToolConfigParams{
  				PermissionPolicy: anthropic.BetaManagedAgentsBashToolConfigParamsPermissionPolicyUnion{
  					OfAlwaysAsk: &anthropic.BetaManagedAgentsAlwaysAskPolicyParam{},
  				},
  			},
  		}},
  	},
  }}
  ```

  ```java Java
  import com.anthropic.models.beta.agents.*;
  import java.util.List;

  var tools = List.of(
      AgentCreateParams.Tool.ofAgentToolset20260401(
          BetaManagedAgentsAgentToolset20260401Params.builder()
              .defaultConfig(
                  BetaManagedAgentsAgentToolsetDefaultConfigParams.builder()
                      .permissionPolicy(BetaManagedAgentsAlwaysAllowPolicy.builder().build())
                      .build()
              )
              .addConfig(
                  BetaManagedAgentsBashToolConfigParams.builder()
                      .permissionPolicy(BetaManagedAgentsAlwaysAskPolicy.builder().build())
                      .build()
              )
              .build()
      )
  );
  ```

  ```php PHP
  use Anthropic\Beta\Agents\BetaManagedAgentsBashToolConfigParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolset20260401Params;
  use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolsetDefaultConfigParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsAlwaysAllowPolicy;
  use Anthropic\Beta\Agents\BetaManagedAgentsAlwaysAskPolicy;

  $tools = [
      BetaManagedAgentsAgentToolset20260401Params::with(
          defaultConfig: BetaManagedAgentsAgentToolsetDefaultConfigParams::with(
              permissionPolicy: BetaManagedAgentsAlwaysAllowPolicy::with(),
          ),
          configs: [
              BetaManagedAgentsBashToolConfigParams::with(
                  permissionPolicy: BetaManagedAgentsAlwaysAskPolicy::with(),
              ),
          ],
      ),
  ];
  ```

  ```ruby Ruby
  tools = [
    {
      type: "agent_toolset_20260401",
      default_config: {
        permission_policy: {type: "always_allow"}
      },
      configs: [
        {
          name: "bash",
          permission_policy: {type: "always_ask"}
        }
      ]
    }
  ]
  ```

  ```rust Rust
  use anthropic::types::beta::agents::{
      BetaManagedAgentsAgentToolset20260401Params, BetaManagedAgentsAgentToolsetDefaultConfigParams,
      BetaManagedAgentsBashToolConfigParams, BetaManagedAgentsPermissionPolicy,
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let defaults = BetaManagedAgentsAgentToolsetDefaultConfigParams::new()
          .permission_policy(BetaManagedAgentsPermissionPolicy::always_allow());
      let bash = BetaManagedAgentsBashToolConfigParams::new()
          .permission_policy(BetaManagedAgentsPermissionPolicy::always_ask());
      let toolset = BetaManagedAgentsAgentToolset20260401Params::new()
          .default_config(defaults)
          .add_config(bash);
      Ok(())
  }
  ```

  ```hcl Terraform
  resource "anthropic_beta_agent" "bash_review_assistant" {
    name  = "Coding Assistant"
    model = { id = "claude-opus-5-6" }
    tools = [
      {
        agent_toolset_20260401 = {
          default_config = {
            permission_policy = { always_allow = {} }
          }
          configs = [
            { bash = { permission_policy = { always_ask = {} } } },
          ]
        }
      },
    ]
  }
  ```
</CodeGroup>

Teruskan konfigurasi `tools` (csharp, go: `Tools`) ini saat Anda membuat agen. Toolset MCP mendukung penggantian per alat yang sama, dengan `name` (csharp, go: `Name`) diatur ke nama alat yang dilaporkan oleh server MCP. Lihat [Mengonfigurasi alat MCP mana yang tersedia](https://platform.claude.com/docs/id/managed-agents/mcp-connector#configure-which-mcp-tools-are-available).

## Biarkan server mengevaluasi setiap panggilan dengan `auto`

Dengan kebijakan izin `auto`, server mengevaluasi setiap panggilan sebelum dijalankan. Evaluasi mempertimbangkan konteks seperti alat, input panggilan, panggilan-panggilan agen sebelumnya, dan niat Anda, yaitu apa yang telah Anda minta. Akibatnya, server dapat memperlakukan dua panggilan ke alat yang sama secara berbeda. Setiap panggilan memiliki salah satu dari tiga hasil:

* **Panggilan diizinkan.** Ketika server menentukan bahwa panggilan aman, server mengizinkan panggilan tersebut seperti di bawah `always_allow`.
* **Panggilan ditolak.** Ketika server mengevaluasi panggilan sebagai berisiko tinggi, server menolak panggilan tersebut. Agen menerima hasil alat berupa error dengan konten `Permission to use {tool_name} has been denied.` dan `is_error` (java, php: `isError`; csharp, go: `IsError`) diatur ke `true`. Sesi tetap berjalan, dan klien Anda tidak dapat menimpa penolakan tersebut.
* **Panggilan dijeda untuk meminta persetujuan Anda.** Ketika server tidak mencapai keputusan, panggilan menunggu seperti di bawah `always_ask`. Lihat [Merespons permintaan konfirmasi](https://platform.claude.com/docs/id/managed-agents/permission-policies#respond-to-confirmation-requests).

Untuk mengaktifkan `auto`, atur `permission_policy` (java, php: `permissionPolicy`; csharp, go: `PermissionPolicy`) ke `{"type": "auto"}`. Pengaturan ini ditempatkan di tempat yang sama dengan kebijakan lainnya: [`default_config` (java, php: `defaultConfig`; csharp, go: `DefaultConfig`) sebuah toolset](https://platform.claude.com/docs/id/managed-agents/permission-policies#set-a-policy-for-a-toolset) untuk seluruh toolset atau [entri `configs` (csharp, go: `Configs`)](https://platform.claude.com/docs/id/managed-agents/permission-policies#override-an-individual-tool-policy) untuk satu alat. Toolset agen dan toolset MCP sama-sama menerimanya. Alat kustom menerimanya dalam definisinya: lihat [Alat kustom](https://platform.claude.com/docs/id/managed-agents/permission-policies#custom-tools). Tidak ada toolset yang menggunakan `auto` secara default di API.

Contoh berikut menetapkan `auto` sebagai default untuk toolset agen dan untuk toolset MCP `github`, serta menimpa `bash` menjadi `always_ask`:

<CodeGroup defaultLanguage="CLI">
  ```bash cURL
  curl -fsSL https://api.anthropic.com/v1/agents \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01" \
    -H "content-type: application/json" \
    -d '{
      "name": "Ops Agent",
      "model": "claude-opus-5-6",
      "mcp_servers": [
        {"type": "url", "name": "github", "url": "https://mcp.example.com/github"}
      ],
      "tools": [
        {
          "type": "agent_toolset_20260401",
          "default_config": {
            "permission_policy": {"type": "auto"}
          },
          "configs": [
            {"name": "bash", "permission_policy": {"type": "always_ask"}}
          ]
        },
        {
          "type": "mcp_toolset",
          "mcp_server_name": "github",
          "default_config": {
            "permission_policy": {"type": "auto"}
          }
        }
      ]
    }'
  ```

  <CodeGroupItem>
    ```bash CLI
    ant apply agent.md
    ```

    <File filename="agent.md">
      ```markdown
      ---
      name: Ops Agent
      model: claude-opus-5-6
      mcp_servers:
        - type: url
          name: github
          url: https://mcp.example.com/github
      tools:
        - type: agent_toolset_20260401
          default_config:
            permission_policy:
              type: auto
          configs:
            - name: bash
              permission_policy:
                type: always_ask
        - type: mcp_toolset
          mcp_server_name: github
          default_config:
            permission_policy:
              type: auto
      ---
      ```
    </File>
  </CodeGroupItem>

  ```python Python
  agent = client.beta.agents.create(
      name="Ops Agent",
      model="claude-opus-5-6",
      mcp_servers=[
          {"type": "url", "name": "github", "url": "https://mcp.example.com/github"},
      ],
      tools=[
          {
              "type": "agent_toolset_20260401",
              "default_config": {
                  "permission_policy": {"type": "auto"},
              },
              "configs": [
                  {"name": "bash", "permission_policy": {"type": "always_ask"}},
              ],
          },
          {
              "type": "mcp_toolset",
              "mcp_server_name": "github",
              "default_config": {
                  "permission_policy": {"type": "auto"},
              },
          },
      ],
  )
  ```

  ```typescript TypeScript
  const agent = await client.beta.agents.create({
    name: "Ops Agent",
    model: "claude-opus-5-6",
    mcp_servers: [{ type: "url", name: "github", url: "https://mcp.example.com/github" }],
    tools: [
      {
        type: "agent_toolset_20260401",
        default_config: {
          permission_policy: { type: "auto" }
        },
        configs: [{ name: "bash", permission_policy: { type: "always_ask" } }]
      },
      {
        type: "mcp_toolset",
        mcp_server_name: "github",
        default_config: {
          permission_policy: { type: "auto" }
        }
      }
    ]
  });
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Agents;

  var agent = await client.Beta.Agents.Create(new()
  {
      Name = "Ops Agent",
      Model = BetaManagedAgentsModel.ClaudeOpus5_6,
      McpServers =
      [
          new()
          {
              Name = "github",
              Url = "https://mcp.example.com/github",
          },
      ],
      Tools =
      [
          new BetaManagedAgentsAgentToolset20260401Params
          {
              DefaultConfig = new()
              {
                  PermissionPolicy = new BetaManagedAgentsAutoPolicy(),
              },
              Configs =
              [
                  new BetaManagedAgentsBashToolConfigParams
                  {
                      PermissionPolicy = new BetaManagedAgentsAlwaysAskPolicy(),
                  },
              ],
          },
          new BetaManagedAgentsMcpToolsetParams
          {
              McpServerName = "github",
              DefaultConfig = new()
              {
                  PermissionPolicy = new BetaManagedAgentsAutoPolicy(),
              },
          },
      ],
  });
  ```

  ```go Go
  agent, err := client.Beta.Agents.New(ctx, anthropic.BetaAgentNewParams{
  	Name: "Ops Agent",
  	Model: anthropic.BetaManagedAgentsModelConfigParams{
  		ID: anthropic.BetaManagedAgentsModelClaudeOpus5_6,
  	},
  	MCPServers: []anthropic.BetaManagedAgentsURLMCPServerParams{{
  		Name: "github",
  		URL:  "https://mcp.example.com/github",
  	}},
  	Tools: []anthropic.BetaAgentNewParamsToolUnion{
  		{
  			OfAgentToolset20260401: &anthropic.BetaManagedAgentsAgentToolset20260401Params{
  				DefaultConfig: anthropic.BetaManagedAgentsAgentToolsetDefaultConfigParams{
  					PermissionPolicy: anthropic.BetaManagedAgentsAgentToolsetDefaultConfigParamsPermissionPolicyUnion{
  						OfAuto: &anthropic.BetaManagedAgentsAutoPolicyParam{},
  					},
  				},
  				Configs: []anthropic.BetaManagedAgentsAgentToolConfigParamsUnion{{
  					OfBash: &anthropic.BetaManagedAgentsBashToolConfigParams{
  						PermissionPolicy: anthropic.BetaManagedAgentsBashToolConfigParamsPermissionPolicyUnion{
  							OfAlwaysAsk: &anthropic.BetaManagedAgentsAlwaysAskPolicyParam{},
  						},
  					},
  				}},
  			},
  		},
  		{
  			OfMCPToolset: &anthropic.BetaManagedAgentsMCPToolsetParams{
  				MCPServerName: "github",
  				DefaultConfig: anthropic.BetaManagedAgentsMCPToolsetDefaultConfigParams{
  					PermissionPolicy: anthropic.BetaManagedAgentsMCPToolsetDefaultConfigParamsPermissionPolicyUnion{
  						OfAuto: &anthropic.BetaManagedAgentsAutoPolicyParam{},
  					},
  				},
  			},
  		},
  	},
  })
  if err != nil {
  	panic(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.agents.*;

  var agent = client.beta().agents().create(
      AgentCreateParams.builder()
          .name("Ops Agent")
          .model(BetaManagedAgentsModel.CLAUDE_OPUS_5_6)
          .addMcpServer(
              BetaManagedAgentsUrlMcpServerParams.builder()
                  .name("github")
                  .url("https://mcp.example.com/github")
                  .build()
          )
          .addTool(
              BetaManagedAgentsAgentToolset20260401Params.builder()
                  .defaultConfig(
                      BetaManagedAgentsAgentToolsetDefaultConfigParams.builder()
                          .permissionPolicy(BetaManagedAgentsAutoPolicy.builder().build())
                          .build()
                  )
                  .addConfig(
                      BetaManagedAgentsBashToolConfigParams.builder()
                          .permissionPolicy(BetaManagedAgentsAlwaysAskPolicy.builder().build())
                          .build()
                  )
                  .build()
          )
          .addTool(
              BetaManagedAgentsMcpToolsetParams.builder()
                  .mcpServerName("github")
                  .defaultConfig(
                      BetaManagedAgentsMcpToolsetDefaultConfigParams.builder()
                          .permissionPolicy(BetaManagedAgentsAutoPolicy.builder().build())
                          .build()
                  )
                  .build()
          )
          .build()
  );
  ```

  ```php PHP
  use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolset20260401Params;
  use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolsetDefaultConfigParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsAlwaysAskPolicy;
  use Anthropic\Beta\Agents\BetaManagedAgentsAutoPolicy;
  use Anthropic\Beta\Agents\BetaManagedAgentsBashToolConfigParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsMCPToolsetDefaultConfigParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsMCPToolsetParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsURLMCPServerParams;

  $agent = $client->beta->agents->create(
      name: 'Ops Agent',
      model: 'claude-opus-5-6',
      mcpServers: [
          BetaManagedAgentsURLMCPServerParams::with(
              name: 'github',
              url: 'https://mcp.example.com/github',
          ),
      ],
      tools: [
          BetaManagedAgentsAgentToolset20260401Params::with(
              defaultConfig: BetaManagedAgentsAgentToolsetDefaultConfigParams::with(
                  permissionPolicy: BetaManagedAgentsAutoPolicy::with(),
              ),
              configs: [
                  BetaManagedAgentsBashToolConfigParams::with(
                      permissionPolicy: BetaManagedAgentsAlwaysAskPolicy::with(),
                  ),
              ],
          ),
          BetaManagedAgentsMCPToolsetParams::with(
              mcpServerName: 'github',
              defaultConfig: BetaManagedAgentsMCPToolsetDefaultConfigParams::with(
                  permissionPolicy: BetaManagedAgentsAutoPolicy::with(),
              ),
          ),
      ],
  );
  ```

  ```ruby Ruby
  agent = client.beta.agents.create(
    name: "Ops Agent",
    model: "claude-opus-5-6",
    mcp_servers: [
      {type: "url", name: "github", url: "https://mcp.example.com/github"}
    ],
    tools: [
      {
        type: "agent_toolset_20260401",
        default_config: {
          permission_policy: {type: "auto"}
        },
        configs: [
          {name: "bash", permission_policy: {type: "always_ask"}}
        ]
      },
      {
        type: "mcp_toolset",
        mcp_server_name: "github",
        default_config: {
          permission_policy: {type: "auto"}
        }
      }
    ]
  )
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::agents::{
          AgentCreateParams, BetaManagedAgentsAgentToolset20260401Params,
          BetaManagedAgentsAgentToolsetDefaultConfigParams, BetaManagedAgentsBashToolConfigParams,
          BetaManagedAgentsMcpToolsetDefaultConfigParams, BetaManagedAgentsMcpToolsetParams,
          BetaManagedAgentsModel, BetaManagedAgentsPermissionPolicy,
          BetaManagedAgentsUrlMcpServerParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let server = BetaManagedAgentsUrlMcpServerParams::builder()
          .name("github")
          .url("https://mcp.example.com/github")
          .build();

      let defaults = BetaManagedAgentsAgentToolsetDefaultConfigParams::new()
          .permission_policy(BetaManagedAgentsPermissionPolicy::auto());
      let bash = BetaManagedAgentsBashToolConfigParams::new()
          .permission_policy(BetaManagedAgentsPermissionPolicy::always_ask());
      let toolset = BetaManagedAgentsAgentToolset20260401Params::new()
          .default_config(defaults)
          .add_config(bash);

      let mcp_defaults = BetaManagedAgentsMcpToolsetDefaultConfigParams::new()
          .permission_policy(BetaManagedAgentsPermissionPolicy::auto());
      let mcp_toolset = BetaManagedAgentsMcpToolsetParams::new("github").default_config(mcp_defaults);

      let params = AgentCreateParams::builder()
          .name("Ops Agent")
          .model(BetaManagedAgentsModel::ClaudeOpus5_6)
          .add_mcp_server(server)
          .add_tool(toolset)
          .add_tool(mcp_toolset)
          .build();
      let agent = client.beta().agents().create(params).await?;
      Ok(())
  }
  ```

  ```hcl Terraform
  resource "anthropic_beta_agent" "ops_agent" {
    name  = "Ops Agent"
    model = { id = "claude-opus-5-6" }
    mcp_servers = [
      { url = { name = "github", url = "https://mcp.example.com/github" } },
    ]
    tools = [
      {
        agent_toolset_20260401 = {
          default_config = {
            permission_policy = { auto = {} }
          }
          configs = [
            { bash = { permission_policy = { always_ask = {} } } },
          ]
        }
      },
      {
        mcp_toolset = {
          mcp_server_name = "github"
          default_config = {
            permission_policy = { auto = {} }
          }
        }
      },
    ]
  }
  ```
</CodeGroup>

Apa yang Anda kirim dalam event `user.message` dihitung sebagai niat Anda, dan hal itu dapat membuat server mengizinkan panggilan yang tanpa itu akan ditolak. Server tidak menghitung hasil alat, halaman web yang diambil, respons server MCP, atau pesan antar-[thread sesi](https://platform.claude.com/docs/id/managed-agents/session-threads#tool-permissions-and-custom-tools) sebagai niat Anda. Server tetap dapat membacanya sebagai bagian dari sesi, dan isinya dapat memengaruhi keputusan selanjutnya. Server mengevaluasi beberapa panggilan sebagai berisiko tinggi terlepas dari siapa yang meminta.

Input pengguna akhir yang tidak tepercaya yang Anda teruskan dalam event `user.message` juga dihitung sebagai niat Anda, sehingga input tersebut dapat membuat server mengizinkan suatu panggilan. Konfigurasikan `always_ask` pada alat yang tidak akan Anda biarkan dijalankan oleh pengguna akhir tersebut tanpa peninjauan.

Jika event `user.message` menetapkan suatu syarat untuk sebuah panggilan, hasil alat tetap dapat dihitung sebagai bukti bahwa syarat tersebut terpenuhi. Hasil yang tidak benar dapat membuat server mengizinkan panggilan tersebut.

<Warning>
  `auto` bukanlah titik pemeriksaan manusia. Tidak ada orang yang meninjau panggilan yang diizinkan server, dan efeknya mungkin tidak dapat dibatalkan. Jika seseorang harus meninjau panggilan sebuah alat sebelum dijalankan, konfigurasikan `always_ask` pada alat tersebut. Lihat [Setujui tindakan berisiko](https://platform.claude.com/docs/id/managed-agents/secure-deployment#approve-risky-actions).
</Warning>

## Melihat bagaimana setiap panggilan dievaluasi

Di bawah kebijakan izin apa pun, setiap event `agent.tool_use`, `agent.mcp_tool_use`, dan `agent.custom_tool_use` mencatat pemeriksaan izin panggilan tersebut dalam dua field:

* **`evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`):** Hasilnya, yaitu `"allow"`, `"ask"`, atau `"deny"`.
* **`evaluation` (csharp, go: `Evaluation`):** Objek yang `type` (csharp, go: `Type`)-nya menyebutkan kebijakan yang menghasilkan hasil tersebut. Di bawah `auto`, objek ini juga mencatat keputusan server, ditambah `reason_code` (java, php: `reasonCode`; csharp, go: `ReasonCode`) ketika hasilnya adalah `ask` atau `deny`.

Misalnya, ketika `bash` berada di bawah `auto` dan server mengevaluasi suatu panggilan sebagai berisiko tinggi, panggilan yang ditolak muncul di aliran event sebagai berikut:

```json
{
  "type": "agent.tool_use",
  "id": "sevt_01pqr...",
  "name": "bash",
  "input": {
    "command": "rm -rf /workspace/reports"
  },
  "evaluated_permission": "deny",
  "evaluation": {
    "type": "auto",
    "evaluated_permission": {
      "type": "deny",
      "reason_code": "high_risk"
    }
  },
  "processed_at": "2026-03-25T14:05:12Z"
}
```

Objek `evaluation` mengambil salah satu bentuk dalam tabel berikut.

| `evaluation` | `evaluated_permission` tingkat atas | Arti |
| ----- | ----- | ----- |
| `{"type": "always_allow"}` | `"allow"` | Kebijakan yang berlaku adalah `always_allow`, sehingga kebijakan tersebut mengizinkan panggilan. |
| `{"type": "always_ask"}` | `"ask"` | Kebijakan yang berlaku adalah `always_ask`, sehingga panggilan dijeda untuk meminta persetujuan Anda. |
| `{"type": "auto", "evaluated_permission": {"type": "allow"}}` | `"allow"` | Di bawah `auto`, server mengizinkan panggilan tersebut. |
| `{"type": "auto", "evaluated_permission": {"type": "ask", "reason_code": "indeterminate"}}` | `"ask"` | Di bawah `auto`, server tidak mencapai keputusan, sehingga panggilan dijeda untuk meminta persetujuan Anda. |
| `{"type": "auto", "evaluated_permission": {"type": "deny", "reason_code": "high_risk"}}` | `"deny"` | Di bawah `auto`, server mengevaluasi panggilan sebagai berisiko tinggi dan menolaknya. |
| `{"type": "auto", "evaluated_permission": {"type": "deny", "reason_code": "indeterminate"}}` | `"deny"` | Di bawah `auto`, server menolak panggilan tanpa keputusan, misalnya ketika organisasi kehabisan kredit atau mencapai batas pengeluaran. |

Ketika `evaluation.type` adalah `"auto"`, `evaluated_permission.type` yang bersarang di dalamnya mengulang `evaluated_permission` tingkat atas milik event, sehingga Anda dapat membaca hasilnya dari salah satu field tersebut. `reason_code` adalah nilai yang dapat digunakan klien Anda untuk percabangan logika dan disimpan dalam catatan audit, bukan teks untuk ditampilkan kepada pengguna akhir.

`evaluation` tidak ada dalam dua kasus. Ketika agen menyebutkan alat yang tidak diaktifkan dalam sesi, server menolak panggilan tanpa mengevaluasi kebijakan: event membawa `evaluated_permission: "deny"` dan tanpa `evaluation`. Event yang dicatat sebelum `evaluation` diperkenalkan juga tidak menyertakannya: baca event tersebut sebagai `always_allow` ketika `evaluated_permission` adalah `"allow"` dan sebagai `always_ask` ketika nilainya `"ask"`. Dalam sesi dengan alat asinkron, lihat [Cara skrip berjalan](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#how-scripts-run) untuk mengetahui panggilan mana ke alat yang tidak diaktifkan yang memiliki event.

Di [Amazon Bedrock](https://platform.claude.com/docs/id/managed-agents/amazon-bedrock#permission-policy-defaults), event `agent.custom_tool_use` memiliki `evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`) hanya jika salah satu alat kustom agen menetapkan `permission_policy` (java, php: `permissionPolicy`; csharp, go: `PermissionPolicy`).

Tulis klien Anda agar dapat menoleransi `type` (csharp, go: `Type`) dalam `evaluation` (csharp, go: `Evaluation`) atau `reason_code` (java, php: `reasonCode`; csharp, go: `ReasonCode`) yang tidak dikenalinya.

## Merespons permintaan konfirmasi

Panggilan alat dievaluasi menjadi `ask` di bawah kebijakan `always_ask`, atau di bawah `auto` ketika server tidak mencapai keputusan. Ketika hal itu terjadi:

1. Sesi memancarkan event `agent.tool_use`, `agent.mcp_tool_use`, atau `agent.custom_tool_use`.
2. Kirim `user.tool_confirmation` untuk setiap panggilan yang `evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`)-nya adalah `"ask"`, dengan meneruskan ID event dalam parameter `tool_use_id` (java: `toolUseId`; php: `toolUseID`; csharp, go: `ToolUseID`). Atur `result` (csharp, go: `Result`) ke `"allow"` atau `"deny"`. Gunakan `deny_message` (java, php: `denyMessage`; csharp, go: `DenyMessage`) untuk menjelaskan penolakan. Anda dapat mengirim beberapa konfirmasi dalam satu permintaan `events`.
3. Alat yang diizinkan dijalankan, dan aplikasi Anda menjalankan alat kustom yang diizinkan serta mengirimkan hasilnya. Alat yang ditolak tidak dijalankan, dan agen menerima hasil alat yang menyatakan bahwa panggilan ditolak, termasuk `deny_message` (java, php: `denyMessage`; csharp, go: `DenyMessage`) Anda. Setelah Anda menyelesaikan semua panggilan yang memblokir, sesi berlanjut.

Jika sebuah panggilan masih menunggu ketika sesi tidak memiliki hal lain untuk dikerjakan, sesi memancarkan event `session.status_idle` yang `stop_reason.type`-nya adalah `requires_action`. `stop_reason.event_ids`-nya mencantumkan panggilan yang masih menunggu Anda, termasuk panggilan alat kustom yang memerlukan [hasil alat kustom](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#return-a-custom-tool-result).

Misalnya, panggilan `bash` yang dijeda di bawah kebijakan `always_ask` muncul di stream sebagai berikut:

```json
{
  "type": "agent.tool_use",
  "id": "sevt_01def...",
  "name": "bash",
  "input": {
    "command": "pip install -r requirements.txt"
  },
  "evaluated_permission": "ask",
  "evaluation": {
    "type": "always_ask"
  },
  "processed_at": "2026-03-25T14:01:45Z"
}
```

Jika Anda mengirim `user.tool_confirmation` untuk event yang `evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`)-nya bukan `ask`, API menolaknya dengan error 400. Ini termasuk panggilan yang ditolak server di bawah `auto`: klien Anda tidak dapat menimpanya.

Untuk menjawab secara interaktif sebagai gantinya, gunakan `ant beta:sessions connect`, yang menampilkan panggilan yang sedang menunggu dan mengirim event ini ketika Anda mengizinkan atau menolaknya. Lihat [Menghubungkan ke sesi Managed Agents dari terminal Anda](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/sessions-connect#follow-and-steer-the-session).

Dalam sesi dengan alat asinkron, pekerjaan lain agen dapat berlanjut selama sebuah panggilan menunggu konfirmasi. Panggilan yang Anda izinkan dapat dimulai selagi panggilan sebelumnya masih menunggu. Event `session.status_idle` mungkin tidak pernah datang. Ketika event penggunaan alat milik panggilan tersebut tiba, jawab panggilan tersebut dengan ID event itu. Lihat [cara kerja persetujuan dengan alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools-safety#approvals-hold-one-call).

Dalam contoh berikut, ID event penggunaan alat berasal dari array `stop_reason.event_ids` pada event `session.status_idle` untuk panggilan yang `evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`)-nya adalah `ask`. Pelajari lebih lanjut tentang [menerima event](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#stream-events) di panduan Aliran event sesi, atau [berlangganan webhook](https://platform.claude.com/docs/id/managed-agents/webhooks) untuk mendapatkan notifikasi ketika sesi dijeda untuk menunggu input.

<CodeGroup>
  ```bash cURL
  # Izinkan alat untuk berjalan
  curl -fsSL https://api.anthropic.com/v1/sessions/sesn_011CZkZAtmR3yMPDzynEDxu7/events \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01" \
    -H "content-type: application/json" \
    -d '{
      "events": [
        {
          "type": "user.tool_confirmation",
          "tool_use_id": "sevt_011CZkZbMpR8aS3Wtv5Yq2Ln",
          "result": "allow"
        }
      ]
    }'

  # Tolak panggilan lain disertai penjelasan
  curl -fsSL https://api.anthropic.com/v1/sessions/sesn_011CZkZAtmR3yMPDzynEDxu7/events \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01" \
    -H "content-type: application/json" \
    -d '{
      "events": [
        {
          "type": "user.tool_confirmation",
          "tool_use_id": "sevt_011CZkZcNqT9bT4Xuw6Zr3Mo",
          "result": "deny",
          "deny_message": "Do not create issues in the production project. Use the staging project."
        }
      ]
    }'
  ```

  ```bash CLI
  # Izinkan alat untuk berjalan
  ant beta:sessions:events send \
    --session-id sesn_011CZkZAtmR3yMPDzynEDxu7 \
    --event '{type: user.tool_confirmation, tool_use_id: sevt_011CZkZbMpR8aS3Wtv5Yq2Ln, result: allow}'

  # Tolak panggilan lain disertai penjelasan
  ant beta:sessions:events send \
    --session-id sesn_011CZkZAtmR3yMPDzynEDxu7 \
    --event '{type: user.tool_confirmation, tool_use_id: sevt_011CZkZcNqT9bT4Xuw6Zr3Mo, result: deny, deny_message: "Do not create issues in the production project. Use the staging project."}'
  ```

  ```python Python
  # Izinkan alat untuk berjalan
  client.beta.sessions.events.send(
      "sesn_011CZkZAtmR3yMPDzynEDxu7",
      events=[
          {
              "type": "user.tool_confirmation",
              "tool_use_id": "sevt_011CZkZbMpR8aS3Wtv5Yq2Ln",
              "result": "allow",
          },
      ],
  )

  # Tolak panggilan lain disertai penjelasan
  client.beta.sessions.events.send(
      "sesn_011CZkZAtmR3yMPDzynEDxu7",
      events=[
          {
              "type": "user.tool_confirmation",
              "tool_use_id": "sevt_011CZkZcNqT9bT4Xuw6Zr3Mo",
              "result": "deny",
              "deny_message": "Do not create issues in the production project. Use the staging project.",
          },
      ],
  )
  ```

  ```typescript TypeScript
  // Izinkan alat untuk dijalankan
  await client.beta.sessions.events.send("sesn_011CZkZAtmR3yMPDzynEDxu7", {
    events: [
      {
        type: "user.tool_confirmation",
        tool_use_id: "sevt_011CZkZbMpR8aS3Wtv5Yq2Ln",
        result: "allow"
      }
    ]
  });

  // Tolak panggilan lain dengan penjelasan
  await client.beta.sessions.events.send("sesn_011CZkZAtmR3yMPDzynEDxu7", {
    events: [
      {
        type: "user.tool_confirmation",
        tool_use_id: "sevt_011CZkZcNqT9bT4Xuw6Zr3Mo",
        result: "deny",
        deny_message: "Do not create issues in the production project. Use the staging project."
      }
    ]
  });
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Sessions.Events;

  // Izinkan alat untuk dijalankan
  await client.Beta.Sessions.Events.Send("sesn_011CZkZAtmR3yMPDzynEDxu7", new()
  {
      Events =
      [
          new BetaManagedAgentsUserToolConfirmationEventParams
          {
              ToolUseID = "sevt_011CZkZbMpR8aS3Wtv5Yq2Ln",
              Result = "allow",
          },
      ],
  });

  // Tolak panggilan lain disertai penjelasan
  await client.Beta.Sessions.Events.Send("sesn_011CZkZAtmR3yMPDzynEDxu7", new()
  {
      Events =
      [
          new BetaManagedAgentsUserToolConfirmationEventParams
          {
              ToolUseID = "sevt_011CZkZcNqT9bT4Xuw6Zr3Mo",
              Result = "deny",
              DenyMessage = "Do not create issues in the production project. Use the staging project.",
          },
      ],
  });
  ```

  ```go Go
  // Izinkan alat untuk berjalan
  _, err := client.Beta.Sessions.Events.Send(ctx, "sesn_011CZkZAtmR3yMPDzynEDxu7", anthropic.BetaSessionEventSendParams{
  	Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
  		OfUserToolConfirmation: &anthropic.BetaManagedAgentsUserToolConfirmationEventParams{
  			ToolUseID: "sevt_011CZkZbMpR8aS3Wtv5Yq2Ln",
  			Result:    anthropic.BetaManagedAgentsUserToolConfirmationEventParamsResultAllow,
  		},
  	}},
  })
  if err != nil {
  	panic(err)
  }

  // Tolak panggilan lain disertai penjelasan
  _, err = client.Beta.Sessions.Events.Send(ctx, "sesn_011CZkZAtmR3yMPDzynEDxu7", anthropic.BetaSessionEventSendParams{
  	Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
  		OfUserToolConfirmation: &anthropic.BetaManagedAgentsUserToolConfirmationEventParams{
  			ToolUseID:   "sevt_011CZkZcNqT9bT4Xuw6Zr3Mo",
  			Result:      anthropic.BetaManagedAgentsUserToolConfirmationEventParamsResultDeny,
  			DenyMessage: anthropic.String("Do not create issues in the production project. Use the staging project."),
  		},
  	}},
  })
  if err != nil {
  	panic(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.sessions.events.BetaManagedAgentsUserToolConfirmationEventParams;
  import com.anthropic.models.beta.sessions.events.EventSendParams;

  // Izinkan alat untuk dijalankan
  client.beta().sessions().events().send(
      "sesn_011CZkZAtmR3yMPDzynEDxu7",
      EventSendParams.builder()
          .addEvent(
              BetaManagedAgentsUserToolConfirmationEventParams.builder()
                  .toolUseId("sevt_011CZkZbMpR8aS3Wtv5Yq2Ln")
                  .result(BetaManagedAgentsUserToolConfirmationEventParams.Result.ALLOW)
                  .build()
          )
          .build()
  );

  // Tolak panggilan lain dengan disertai penjelasan
  client.beta().sessions().events().send(
      "sesn_011CZkZAtmR3yMPDzynEDxu7",
      EventSendParams.builder()
          .addEvent(
              BetaManagedAgentsUserToolConfirmationEventParams.builder()
                  .toolUseId("sevt_011CZkZcNqT9bT4Xuw6Zr3Mo")
                  .result(BetaManagedAgentsUserToolConfirmationEventParams.Result.DENY)
                  .denyMessage("Do not create issues in the production project. Use the staging project.")
                  .build()
          )
          .build()
  );
  ```

  ```php PHP
  use Anthropic\Beta\Sessions\Events\ManagedAgentsUserToolConfirmationEventParams;

  // Izinkan alat untuk dijalankan
  $client->beta->sessions->events->send(
      'sesn_011CZkZAtmR3yMPDzynEDxu7',
      events: [
          ManagedAgentsUserToolConfirmationEventParams::with(
              toolUseID: 'sevt_011CZkZbMpR8aS3Wtv5Yq2Ln',
              result: 'allow',
          ),
      ],
  );

  // Tolak panggilan lain disertai penjelasan
  $client->beta->sessions->events->send(
      'sesn_011CZkZAtmR3yMPDzynEDxu7',
      events: [
          ManagedAgentsUserToolConfirmationEventParams::with(
              toolUseID: 'sevt_011CZkZcNqT9bT4Xuw6Zr3Mo',
              result: 'deny',
              denyMessage: 'Do not create issues in the production project. Use the staging project.',
          ),
      ],
  );
  ```

  ```ruby Ruby
  # Izinkan alat untuk dijalankan
  client.beta.sessions.events.send_(
    "sesn_011CZkZAtmR3yMPDzynEDxu7",
    events: [
      {
        type: "user.tool_confirmation",
        tool_use_id: "sevt_011CZkZbMpR8aS3Wtv5Yq2Ln",
        result: "allow"
      }
    ]
  )

  # Tolak panggilan lain disertai penjelasan
  client.beta.sessions.events.send_(
    "sesn_011CZkZAtmR3yMPDzynEDxu7",
    events: [
      {
        type: "user.tool_confirmation",
        tool_use_id: "sevt_011CZkZcNqT9bT4Xuw6Zr3Mo",
        result: "deny",
        deny_message: "Do not create issues in the production project. Use the staging project."
      }
    ]
  )
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::sessions::events::{
          BetaManagedAgentsUserToolConfirmationEventParams,
          BetaManagedAgentsUserToolConfirmationResult, EventSendParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      // Izinkan alat untuk berjalan
      let allow = BetaManagedAgentsUserToolConfirmationEventParams::builder()
          .tool_use_id("sevt_011CZkZbMpR8aS3Wtv5Yq2Ln")
          .result(BetaManagedAgentsUserToolConfirmationResult::Allow)
          .build();
      let params = EventSendParams::builder()
          .session_id("sesn_011CZkZAtmR3yMPDzynEDxu7")
          .add_event(allow)
          .build();
      client.beta().sessions().events().send(params).await?;

      // Tolak panggilan lain disertai penjelasan
      let deny = BetaManagedAgentsUserToolConfirmationEventParams::builder()
          .tool_use_id("sevt_011CZkZcNqT9bT4Xuw6Zr3Mo")
          .result(BetaManagedAgentsUserToolConfirmationResult::Deny)
          .deny_message("Do not create issues in the production project. Use the staging project.")
          .build();
      let params = EventSendParams::builder()
          .session_id("sesn_011CZkZAtmR3yMPDzynEDxu7")
          .add_event(deny)
          .build();
      client.beta().sessions().events().send(params).await?;
      Ok(())
  }
  ```
</CodeGroup>

## Alat kustom

Sebelum Anda menetapkan kebijakan pada alat kustom, pastikan aplikasi Anda bertindak berdasarkan hasil setiap panggilan. Jika tidak, aplikasi dapat menjalankan panggilan yang ditolak atau panggilan yang sedang menunggu persetujuan. Tool runner dan worker lingkungan versi lama juga dapat menjalankan panggilan yang ditolak, jadi perbarui ke versi SDK terbaru terlebih dahulu.

Untuk menetapkan kebijakan, tambahkan `permission_policy` (java, php: `permissionPolicy`; csharp, go: `PermissionPolicy`) ke [definisi alat kustom](https://platform.claude.com/docs/id/managed-agents/tools#custom-tools). Dengan `auto`, server mengandalkan nama dan deskripsi alat, jadi jelaskan apa yang diubah oleh alat tersebut.

Contoh berikut menetapkan `auto` pada alat yang menambahkan catatan ke tiket dukungan:

<CodeGroup defaultLanguage="CLI">
  ```bash cURL
  curl -fsSL https://api.anthropic.com/v1/agents \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01" \
    -H "content-type: application/json" \
    -d '{
      "name": "Support Agent",
      "model": "claude-opus-5-6",
      "tools": [
        {
          "type": "custom",
          "name": "add_ticket_note",
          "description": "Add an internal note to one support ticket and return the note ID.",
          "input_schema": {
            "type": "object",
            "properties": {
              "ticket_id": {"type": "string", "description": "The ticket ID"},
              "note": {"type": "string", "description": "The text of the note"}
            },
            "required": ["ticket_id", "note"]
          },
          "permission_policy": {"type": "auto"}
        }
      ]
    }'
  ```

  <CodeGroupItem>
    ```bash CLI
    ant apply agent.md
    ```

    <File filename="agent.md">
      ```markdown
      ---
      name: Support Agent
      model: claude-opus-5-6
      tools:
        - type: custom
          name: add_ticket_note
          description: Add an internal note to one support ticket and return the note ID.
          input_schema:
            type: object
            properties:
              ticket_id:
                type: string
                description: The ticket ID
              note:
                type: string
                description: The text of the note
            required:
              - ticket_id
              - note
          permission_policy:
            type: auto
      ---
      ```
    </File>
  </CodeGroupItem>

  ```python Python
  agent = client.beta.agents.create(
      name="Support Agent",
      model="claude-opus-5-6",
      tools=[
          {
              "type": "custom",
              "name": "add_ticket_note",
              "description": "Add an internal note to one support ticket and return the note ID.",
              "input_schema": {
                  "type": "object",
                  "properties": {
                      "ticket_id": {"type": "string", "description": "The ticket ID"},
                      "note": {"type": "string", "description": "The text of the note"},
                  },
                  "required": ["ticket_id", "note"],
              },
              "permission_policy": {"type": "auto"},
          },
      ],
  )
  ```

  ```typescript TypeScript
  const agent = await client.beta.agents.create({
    name: "Support Agent",
    model: "claude-opus-5-6",
    tools: [
      {
        type: "custom",
        name: "add_ticket_note",
        description: "Add an internal note to one support ticket and return the note ID.",
        input_schema: {
          type: "object",
          properties: {
            ticket_id: { type: "string", description: "The ticket ID" },
            note: { type: "string", description: "The text of the note" }
          },
          required: ["ticket_id", "note"]
        },
        permission_policy: { type: "auto" }
      }
    ]
  });
  ```

  ```csharp C#
  using System.Collections.Generic;
  using System.Text.Json;
  using Anthropic.Models.Beta.Agents;

  var agent = await client.Beta.Agents.Create(new()
  {
      Name = "Support Agent",
      Model = BetaManagedAgentsModel.ClaudeOpus5_6,
      Tools =
      [
          new BetaManagedAgentsCustomToolParams
          {
              Name = "add_ticket_note",
              Description = "Add an internal note to one support ticket and return the note ID.",
              InputSchema = new()
              {
                  Properties = new Dictionary<string, JsonElement>
                  {
                      ["ticket_id"] = JsonSerializer.SerializeToElement(
                          new { type = "string", description = "The ticket ID" }
                      ),
                      ["note"] = JsonSerializer.SerializeToElement(
                          new { type = "string", description = "The text of the note" }
                      ),
                  },
                  Required = ["ticket_id", "note"],
              },
              PermissionPolicy = new BetaManagedAgentsAutoPolicy(),
          },
      ],
  });
  ```

  ```go Go
  agent, err := client.Beta.Agents.New(ctx, anthropic.BetaAgentNewParams{
  	Name: "Support Agent",
  	Model: anthropic.BetaManagedAgentsModelConfigParams{
  		ID: anthropic.BetaManagedAgentsModelClaudeOpus5_6,
  	},
  	Tools: []anthropic.BetaAgentNewParamsToolUnion{{
  		OfCustom: &anthropic.BetaManagedAgentsCustomToolParams{
  			Name:        "add_ticket_note",
  			Description: "Add an internal note to one support ticket and return the note ID.",
  			InputSchema: anthropic.BetaManagedAgentsCustomToolInputSchemaParam{
  				Properties: map[string]any{
  					"ticket_id": map[string]any{
  						"type":        "string",
  						"description": "The ticket ID",
  					},
  					"note": map[string]any{
  						"type":        "string",
  						"description": "The text of the note",
  					},
  				},
  				Required: []string{"ticket_id", "note"},
  			},
  			PermissionPolicy: anthropic.BetaManagedAgentsCustomToolParamsPermissionPolicyUnion{
  				OfAuto: &anthropic.BetaManagedAgentsAutoPolicyParam{},
  			},
  		},
  	}},
  })
  if err != nil {
  	panic(err)
  }
  ```

  ```java Java
  import com.anthropic.core.JsonValue;
  import com.anthropic.models.beta.agents.*;
  import java.util.Map;

  void main() {
      // ...
      var agent = client.beta().agents().create(
          AgentCreateParams.builder()
              .name("Support Agent")
              .model(BetaManagedAgentsModel.CLAUDE_OPUS_5_6)
              .addTool(
                  BetaManagedAgentsCustomToolParams.builder()
                      .name("add_ticket_note")
                      .description("Add an internal note to one support ticket and return the note ID.")
                      .inputSchema(
                          BetaManagedAgentsCustomToolInputSchema.builder()
                              .properties(
                                  BetaManagedAgentsCustomToolInputSchema.Properties.builder()
                                      .putAdditionalProperty(
                                          "ticket_id",
                                          JsonValue.from(Map.of("type", "string", "description", "The ticket ID"))
                                      )
                                      .putAdditionalProperty(
                                          "note",
                                          JsonValue.from(Map.of("type", "string", "description", "The text of the note"))
                                      )
                                      .build()
                              )
                              .addRequired("ticket_id")
                              .addRequired("note")
                              .build()
                      )
                      .permissionPolicy(BetaManagedAgentsAutoPolicy.builder().build())
                      .build()
              )
              .build()
      );
  }
  ```

  ```php PHP
  use Anthropic\Beta\Agents\BetaManagedAgentsAutoPolicy;
  use Anthropic\Beta\Agents\BetaManagedAgentsCustomToolInputSchema;
  use Anthropic\Beta\Agents\BetaManagedAgentsCustomToolParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsModel;

  $agent = $client->beta->agents->create(
      name: 'Support Agent',
      model: BetaManagedAgentsModel::CLAUDE_OPUS_5_6,
      tools: [
          BetaManagedAgentsCustomToolParams::with(
              name: 'add_ticket_note',
              description: 'Add an internal note to one support ticket and return the note ID.',
              inputSchema: BetaManagedAgentsCustomToolInputSchema::with(
                  properties: [
                      'ticket_id' => ['type' => 'string', 'description' => 'The ticket ID'],
                      'note' => ['type' => 'string', 'description' => 'The text of the note'],
                  ],
                  required: ['ticket_id', 'note'],
              ),
              permissionPolicy: BetaManagedAgentsAutoPolicy::with(),
          ),
      ],
  );
  ```

  ```ruby Ruby
  agent = client.beta.agents.create(
    name: "Support Agent",
    model: Anthropic::Beta::BetaManagedAgentsModel::CLAUDE_OPUS_5_6,
    tools: [
      {
        type: "custom",
        name: "add_ticket_note",
        description: "Add an internal note to one support ticket and return the note ID.",
        input_schema: {
          type: "object",
          properties: {
            ticket_id: { type: "string", description: "The ticket ID" },
            note: { type: "string", description: "The text of the note" }
          },
          required: ["ticket_id", "note"]
        },
        permission_policy: { type: "auto" }
      }
    ]
  )
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::agents::{
          AgentCreateParams, BetaManagedAgentsCustomToolInputSchema,
          BetaManagedAgentsCustomToolParams, BetaManagedAgentsModel,
          BetaManagedAgentsPermissionPolicy,
      },
  };
  use serde_json::json;

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let schema = BetaManagedAgentsCustomToolInputSchema::try_from(json!({
          "type": "object",
          "properties": {
              "ticket_id": { "type": "string", "description": "The ticket ID" },
              "note": { "type": "string", "description": "The text of the note" },
          },
          "required": ["ticket_id", "note"],
      }))?;
      let tool = BetaManagedAgentsCustomToolParams::builder()
          .name("add_ticket_note")
          .description("Add an internal note to one support ticket and return the note ID.")
          .input_schema(schema)
          .permission_policy(BetaManagedAgentsPermissionPolicy::auto())
          .build();

      let params = AgentCreateParams::builder()
          .name("Support Agent")
          .model(BetaManagedAgentsModel::ClaudeOpus5_6)
          .add_tool(tool)
          .build();
      let agent = client.beta().agents().create(params).await?;
      Ok(())
  }
  ```
</CodeGroup>

### Bertindak berdasarkan hasil setiap panggilan

Di aplikasi Anda, periksa [nilai `evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`)](https://platform.claude.com/docs/id/managed-agents/permission-policies#see-how-each-call-was-evaluated) pada setiap panggilan sebelum Anda menjalankannya:

* **`allow`:** Jalankan alat dan [kirim hasilnya](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#return-a-custom-tool-result).
* **`ask`:** [Setujui atau tolak panggilan](https://platform.claude.com/docs/id/managed-agents/permission-policies#respond-to-confirmation-requests) terlebih dahulu, dan jalankan hanya jika Anda menyetujuinya.
* **`deny`:** Lewati panggilan tersebut. Agen menerima hasil alat yang menyatakan bahwa panggilan ditolak.

Lewati panggilan apa pun yang telah ditutup sebelum Anda menjalankannya, misalnya setelah interupsi. Lihat [Mengembalikan hasil alat kustom](https://platform.claude.com/docs/id/managed-agents/events-and-streaming#return-a-custom-tool-result).

Anda dapat menggunakan [tool runner](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-reference#session-tool-runner) di Python SDK 2.16.0, TypeScript SDK 1.16.0, Go SDK 2.17.0, dan versi yang lebih baru untuk menangani logika ini bagi Anda. [Worker lingkungan](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-reference#sdk-helpers) dalam versi tersebut juga menanganinya. Aplikasi Anda tetap mengirimkan konfirmasi untuk panggilan `ask`.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Skills" icon="books" href="https://platform.claude.com/docs/id/managed-agents/skills">
    Lampirkan keahlian berbasis filesystem yang dapat digunakan kembali ke agen Anda untuk alur kerja khusus domain.
  </Card>

  <Card title="Aliran event sesi" icon="lightning" href="https://platform.claude.com/docs/id/managed-agents/events-and-streaming">
    Kirim event, lakukan streaming respons, dan interupsi atau arahkan ulang sesi Anda saat sedang berjalan.
  </Card>
</CardGroup>

## Ketersediaan

Kebijakan izin dalam versi beta di semua model.

### Dukungan API

* **[Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview)**: Selalu aktif.

#### Claude API, [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | Status | Model |
| ----- | ----- | ----- |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Beta | [Semua model](https://platform.claude.com/docs/id/models/overview) |

#### [Amazon Bedrock](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock)

| API | Status | Model |
| ----- | ----- | ----- |
| [Managed Agents](https://platform.claude.com/docs/id/managed-agents/overview) | Beta<sup>1</sup> | Semua model |

1. Di Amazon Bedrock, toolset agen atau toolset MCP yang dikirim dalam permintaan tanpa kebijakan izin akan mendapatkan `auto`, atau `always_ask` jika `auto` tidak tersedia. Lihat [Default kebijakan izin](https://platform.claude.com/docs/id/managed-agents/amazon-bedrock#permission-policy-defaults).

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
