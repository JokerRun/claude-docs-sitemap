---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs/extract-data
fetched_at: 2026-12-24T02:12:15.003987Z
sha256: 2fba72972d46d6ff884cb453a03d6a37f70e2416eca2780f9b3b7d746a5b017d
---

---
title: Mengekstrak data dengan output terstruktur
url: https://platform.claude.com/docs/id/build-with-claude/structured-outputs/extract-data
description: Ekstrak bidang faktur dari teks tidak terstruktur menjadi JSON yang sesuai dengan skema.
featureMetadata:
  status: stable
  zdr:
    eligibility: qualified
    note: "Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Prompt Anda dan output Claude tidak disimpan. Hanya JSON schema yang di-cache, hingga 24 jam sejak terakhir digunakan. Ini juga mencakup penggunaan alat ketat (`strict: true` pada alat), yang menggunakan pipeline grammar yang sama."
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
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

[Output terstruktur](https://platform.claude.com/docs/id/build-with-claude/structured-outputs) membuat respons Claude mengikuti skema JSON yang Anda kirim bersama permintaan. Gunakan fitur ini untuk mengubah teks tidak terstruktur, seperti faktur, menjadi bidang-bidang yang dapat dibaca oleh kode Anda.

## Mengekstrak bidang faktur

Permintaan ini mengekstrak nomor faktur, tanggal, nama pelanggan, item baris, dan total dari teks sebuah faktur:

<CodeGroup>
  <CodeGroupItem>
    Permintaan ini mengirimkan token akses dari [masuk melalui CLI](https://platform.claude.com/docs/id/manage-claude/authentication#sign-in-with-the-cli) Anda. Sebuah workload, seperti job CI, menggunakan token dari [Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#authenticate-from-your-workload) sebagai gantinya. Jika Anda memiliki kunci API pengembang, [kirim kunci tersebut sebagai pengganti token](https://platform.claude.com/docs/id/manage-claude/api-keys#run-the-docs-samples-with-a-key).

    ```bash cURL
    curl https://api.anthropic.com/v1/messages \
      -H "content-type: application/json" \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -d '{
        "model": "claude-opus-5-6",
        "max_tokens": 4096,
        "messages": [
          {
            "role": "user",
            "content": "Extract invoice data from: Invoice #12345, Date: 2024-01-15, Customer: Acme Corp, 2 widgets at $150.00 each, 1 setup fee at $200.00, Total: $500.00"
          }
        ],
        "output_config": {
          "format": {
            "type": "json_schema",
            "schema": {
              "type": "object",
              "properties": {
                "invoice_number": {"type": "string"},
                "date": {"type": "string"},
                "total_amount": {"type": "number"},
                "line_items": {
                  "type": "array",
                  "items": {
                    "type": "object",
                    "properties": {
                      "description": {"type": "string"},
                      "quantity": {"type": "number"},
                      "unit_price": {"type": "number"}
                    },
                    "required": ["description", "quantity", "unit_price"],
                    "additionalProperties": false
                  }
                },
                "customer_name": {"type": "string"}
              },
              "required": ["invoice_number", "date", "total_amount", "line_items", "customer_name"],
              "additionalProperties": false
            }
          }
        }
      }'
    ```
  </CodeGroupItem>

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 4096
  messages:
    - role: user
      content: |
        Extract invoice data from:
        Invoice #12345
        Date: 2024-01-15
        Customer: Acme Corp
        2 widgets at $150.00 each
        1 setup fee at $200.00
        Total: $500.00
  output_config:
    format:
      type: json_schema
      schema:
        type: object
        properties:
          invoice_number: {type: string}
          date: {type: string}
          total_amount: {type: number}
          line_items:
            type: array
            items:
              type: object
              properties:
                description: {type: string}
                quantity: {type: number}
                unit_price: {type: number}
              required: [description, quantity, unit_price]
              additionalProperties: false
          customer_name: {type: string}
        required: [invoice_number, date, total_amount, line_items, customer_name]
        additionalProperties: false
  YAML
  ```

  ```python Python
  from pydantic import BaseModel


  class LineItem(BaseModel):
      description: str
      quantity: float
      unit_price: float


  class Invoice(BaseModel):
      invoice_number: str
      date: str
      total_amount: float
      line_items: list[LineItem]
      customer_name: str


  client = anthropic.Anthropic()
  invoice_text = """
  Invoice #12345
  Date: 2024-01-15
  Customer: Acme Corp
  2 widgets at $150.00 each
  1 setup fee at $200.00
  Total: $500.00
  """

  response = client.messages.parse(
      model="claude-opus-5-6",
      max_tokens=4096,
      output_format=Invoice,
      messages=[
          {"role": "user", "content": f"Extract invoice data from: {invoice_text}"}
      ],
  )

  print(response.parsed_output)
  ```

  ```typescript TypeScript
  import { z } from "zod";
  import { zodOutputFormat } from "@anthropic-ai/sdk/helpers/zod";

  const client = new Anthropic();

  const LineItemSchema = z.object({
    description: z.string(),
    quantity: z.number(),
    unit_price: z.number()
  });

  const InvoiceSchema = z.object({
    invoice_number: z.string(),
    date: z.string(),
    total_amount: z.number(),
    line_items: z.array(LineItemSchema),
    customer_name: z.string()
  });

  const invoiceText = `
  Invoice #12345
  Date: 2024-01-15
  Customer: Acme Corp
  2 widgets at $150.00 each
  1 setup fee at $200.00
  Total: $500.00
  `;

  const response = await client.messages.parse({
    model: "claude-opus-5-6",
    max_tokens: 4096,
    output_config: { format: zodOutputFormat(InvoiceSchema) },
    messages: [{ role: "user", content: `Extract invoice data from: ${invoiceText}` }]
  });
  console.log(response.parsed_output);
  ```

  ```csharp C#
  AnthropicClient client = new();

  string invoiceText = """
      Invoice #12345
      Date: 2024-01-15
      Customer: Acme Corp
      2 widgets at $150.00 each
      1 setup fee at $200.00
      Total: $500.00
      """;

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 4096,
      OutputConfig = new OutputConfig
      {
          Format = new JsonOutputFormat
          {
              Schema = new Dictionary<string, JsonElement>
              {
                  ["type"] = JsonSerializer.SerializeToElement("object"),
                  ["properties"] = JsonSerializer.SerializeToElement(new
                  {
                      invoice_number = new { type = "string" },
                      date = new { type = "string" },
                      total_amount = new { type = "number" },
                      line_items = new
                      {
                          type = "array",
                          items = new
                          {
                              type = "object",
                              properties = new
                              {
                                  description = new { type = "string" },
                                  quantity = new { type = "number" },
                                  unit_price = new { type = "number" },
                              },
                              required = new[] { "description", "quantity", "unit_price" },
                              additionalProperties = false,
                          },
                      },
                      customer_name = new { type = "string" },
                  }),
                  ["required"] = JsonSerializer.SerializeToElement(new[] { "invoice_number", "date", "total_amount", "line_items", "customer_name" }),
                  ["additionalProperties"] = JsonSerializer.SerializeToElement(false),
              },
          },
      },
      Messages = [new UserMessageParam { Content = $"Extract invoice data from: {invoiceText}" }]
  };

  var message = await client.Messages.Create(parameters);
  Console.WriteLine(message);
  ```

  ```go Go
  client := anthropic.NewClient()

  invoiceText := `
  Invoice #12345
  Date: 2024-01-15
  Customer: Acme Corp
  2 widgets at $150.00 each
  1 setup fee at $200.00
  Total: $500.00
  `

  schema := map[string]any{
  	"type":                 "object",
  	"additionalProperties": false,
  	"properties": map[string]any{
  		"invoice_number": map[string]any{"type": "string"},
  		"date":           map[string]any{"type": "string"},
  		"total_amount":   map[string]any{"type": "number"},
  		"line_items": map[string]any{
  			"type": "array",
  			"items": map[string]any{
  				"type":                 "object",
  				"additionalProperties": false,
  				"properties": map[string]any{
  					"description": map[string]any{"type": "string"},
  					"quantity":    map[string]any{"type": "number"},
  					"unit_price":  map[string]any{"type": "number"},
  				},
  				"required": []string{"description", "quantity", "unit_price"},
  			},
  		},
  		"customer_name": map[string]any{"type": "string"},
  	},
  	"required": []string{"invoice_number", "date", "total_amount", "line_items", "customer_name"},
  }

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 4096,
  	OutputConfig: anthropic.OutputConfigParam{
  		Format: anthropic.JSONOutputFormatParam{
  			Schema: schema,
  		},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(fmt.Sprintf("Extract invoice data from: %s", invoiceText))),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  for _, block := range response.Content {
  	switch variant := block.AsAny().(type) {
  	case anthropic.TextBlock:
  		fmt.Println(variant.Text)
  	}
  }
  ```

  ```java Java
  import com.fasterxml.jackson.annotation.JsonProperty;

  static class LineItem {
      @JsonProperty("description")
      public String description;

      @JsonProperty("quantity")
      public double quantity;

      @JsonProperty("unit_price")
      public double unitPrice;
  }

  static class Invoice {
      @JsonProperty("invoice_number")
      public String invoiceNumber;

      @JsonProperty("date")
      public String date;

      @JsonProperty("total_amount")
      public double totalAmount;

      @JsonProperty("line_items")
      public List<LineItem> lineItems;

      @JsonProperty("customer_name")
      public String customerName;
  }

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      String invoiceText = """
          Invoice #12345
          Date: 2024-01-15
          Customer: Acme Corp
          2 widgets at $150.00 each
          1 setup fee at $200.00
          Total: $500.00
          """;

      StructuredMessageCreateParams<Invoice> params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(4096L)
          .outputConfig(Invoice.class)
          .addUserMessage("Extract invoice data from: " + invoiceText)
          .build();

      StructuredMessage<Invoice> response = client.messages().create(params);
      Invoice invoice = response.content().stream()
          .flatMap(block -> block.text().stream())
          .findFirst().orElseThrow().text();
      IO.println("Invoice " + invoice.invoiceNumber + ": $" + invoice.totalAmount);
      for (LineItem item : invoice.lineItems) {
          IO.println(item.quantity + " x " + item.description);
      }
  }
  ```

  ```php PHP
  use Anthropic\Lib\Attributes\Constrained;
  use Anthropic\Lib\Concerns\StructuredOutputModelTrait;
  use Anthropic\Lib\Contracts\StructuredOutputModel;

  $client = new Client();

  class LineItem implements StructuredOutputModel
  {
      use StructuredOutputModelTrait;

      public string $description;
      public float $quantity;
      public float $unit_price;
  }

  class Invoice implements StructuredOutputModel
  {
      use StructuredOutputModelTrait;

      public string $invoice_number;
      public string $date;
      public float $total_amount;
      #[Constrained(itemClass: LineItem::class)]
      public array $line_items;
      public string $customer_name;
  }

  $invoiceText = <<<'TEXT'
  Invoice #12345
  Date: 2024-01-15
  Customer: Acme Corp
  2 widgets at $150.00 each
  1 setup fee at $200.00
  Total: $500.00
  TEXT;

  $message = $client->messages->create(
      maxTokens: 4096,
      messages: [
          ['role' => 'user', 'content' => "Extract invoice data from: $invoiceText"]
      ],
      model: 'claude-opus-5-6',
      outputConfig: ['format' => Invoice::class],
  );

  $invoice = $message->parsedOutput();
  if ($invoice instanceof Invoice) {
      echo "Invoice {$invoice->invoice_number}: \${$invoice->total_amount}\n";
      foreach ($invoice->line_items as $item) {
          echo "{$item->quantity} x {$item->description}\n";
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  class LineItem < Anthropic::BaseModel
    required :description, String
    required :quantity, Float
    required :unit_price, Float
  end

  class Invoice < Anthropic::BaseModel
    required :invoice_number, String
    required :date, String
    required :total_amount, Float
    required :line_items, Anthropic::ArrayOf[LineItem]
    required :customer_name, String
  end

  invoice_text = <<~TEXT
    Invoice #12345
    Date: 2024-01-15
    Customer: Acme Corp
    2 widgets at $150.00 each
    1 setup fee at $200.00
    Total: $500.00
  TEXT

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 4096,
    output_config: { format: Invoice },
    messages: [
      { role: "user", content: "Extract invoice data from: #{invoice_text}" }
    ]
  )

  invoice = message.parsed_output
  puts "Invoice #{invoice.invoice_number}: $#{invoice.total_amount}"
  invoice.line_items.each { |item| puts "#{item.quantity} x #{item.description}" }
  ```

  ```rust Rust
  // cargo add anthropic schemars serde --features anthropic/schemars,serde/derive
  #[derive(Debug, Deserialize, JsonSchema)]
  struct LineItem {
      description: String,
      quantity: f64,
      unit_price: f64,
  }

  #[derive(Debug, Deserialize, JsonSchema)]
  struct Invoice {
      invoice_number: String,
      date: String,
      total_amount: f64,
      line_items: Vec<LineItem>,
      customer_name: String,
  }

  const INVOICE_TEXT: &str = "\
  Invoice #12345
  Date: 2024-01-15
  Customer: Acme Corp
  2 widgets at $150.00 each
  1 setup fee at $200.00
  Total: $500.00
  ";

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let question = MessageParam::user(format!("Extract invoice data from: {INVOICE_TEXT}"));
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(4096)
          .messages([question])
          .build();
      let response = client.messages().parse::<Invoice>(params).await?;
      println!("{:#?}", response.parsed_output?);
      Ok(())
  }
  ```
</CodeGroup>

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Aturan skema output terstruktur" icon="check" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/schema-rules">
    Fitur JSON Schema yang didukung, urutan properti, batas kompleksitas, dan kompilasi skema.
  </Card>

  <Card title="Pemecahan masalah output terstruktur" icon="wrench" href="https://platform.claude.com/docs/id/build-with-claude/structured-outputs/troubleshooting">
    Perbaiki JSON yang terpotong, kesalahan skema, dan nilai yang tidak terduga.
  </Card>
</CardGroup>
