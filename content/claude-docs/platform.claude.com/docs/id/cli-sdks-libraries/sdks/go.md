---
source: platform
url: https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/go
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 466da438a78d1ca2e8d6ee35b39d7571e6b99cf69ee6fc4822b6aa8e24da33b7
---

---
title: Go SDK
url: https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/go
description: Instal dan konfigurasikan Anthropic Go SDK dengan pembatalan berbasis context dan functional options
---

Library Anthropic Go menyediakan akses yang mudah ke Claude API dari aplikasi yang ditulis dalam Go.

<Info>
  Halaman ini membahas hal-hal yang khusus untuk Go SDK. Untuk menggunakan fitur Claude, seperti alat dan output terstruktur, lihat panduan di [Ikhtisar fitur](https://platform.claude.com/docs/id/build-with-claude/overview). Untuk setiap metode dan parameter API, lihat [Referensi API Go](https://platform.claude.com/docs/id/api/go).
</Info>

## Instalasi

```go
import (
	"github.com/anthropics/anthropic-sdk-go/v2" // imported as anthropic
)
```

Instal dengan `go get`:

```bash
go get github.com/anthropics/anthropic-sdk-go/v2
```

## Persyaratan

Library ini memerlukan Go 1.25+.

## Penggunaan

```go
package main

import (
	"context"
	"fmt"

	"github.com/anthropics/anthropic-sdk-go/v2"
	"github.com/anthropics/anthropic-sdk-go/v2/option"
)

func main() {
	client := anthropic.NewClient(
		option.WithAPIKey("my-anthropic-api-key"), // defaults to os.LookupEnv("ANTHROPIC_API_KEY")
	)
	message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
		MaxTokens: 1024,
		Messages: []anthropic.MessageParam{
			anthropic.NewUserMessage(anthropic.NewTextBlock("What is a quaternion?")),
		},
		Model: anthropic.ModelClaudeOpus5_5,
	})
	if err != nil {
		panic(err.Error())
	}
	for _, block := range message.Content {
		if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
			fmt.Println(textBlock.Text)
		}
	}
}
```

Untuk opsi autentikasi, termasuk “Workload Identity Federation” (federasi identitas beban kerja), lihat [Autentikasi](https://platform.claude.com/docs/id/manage-claude/authentication). Jika kunci API Anda adalah [kunci akun pribadi atau akun layanan](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) yang dibatasi pada tingkat organisasi, atur ID workspace di header permintaan `anthropic-workspace-id`. Untuk opsi per permintaan pada SDK ini, lihat [Memilih workspace](https://platform.claude.com/docs/id/manage-claude/api-keys#select-a-workspace) di halaman kunci API pengembang.

<AccordionGroup>
  <Accordion title="Percakapan">
    ```go
    messages := []anthropic.MessageParam{
    	anthropic.NewUserMessage(anthropic.NewTextBlock("What is my first name?")),
    }

    message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
    	Model:     anthropic.ModelClaudeOpus5_5,
    	Messages:  messages,
    	MaxTokens: 1024,
    })
    if err != nil {
    	panic(err)
    }

    fmt.Printf("%+v\n", message.Content)

    messages = append(messages, message.ToParam())
    messages = append(messages, anthropic.NewUserMessage(
    	anthropic.NewTextBlock("My full name is John Doe"),
    ))

    message, err = client.Messages.New(context.TODO(), anthropic.MessageNewParams{
    	Model:     anthropic.ModelClaudeOpus5_5,
    	Messages:  messages,
    	MaxTokens: 1024,
    })
    if err != nil {
    	panic(err)
    }

    fmt.Printf("%+v\n", message.Content)
    ```
  </Accordion>

  <Accordion title="Prompt sistem">
    ```go
    message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
    	Model:     anthropic.ModelClaudeOpus5_5,
    	MaxTokens: 1024,
    	System: []anthropic.TextBlockParam{
    		{Text: "Be very serious at all times."},
    	},
    	Messages: messages,
    })
    if err != nil {
    	panic(err)
    }
    fmt.Printf("%+v\n", message.Content)
    ```
  </Accordion>

  <Accordion title="Streaming">
    ```go
    content := "What is a quaternion?"

    stream := client.Messages.NewStreaming(context.TODO(), anthropic.MessageNewParams{
    	Model:     anthropic.ModelClaudeOpus5_5,
    	MaxTokens: 1024,
    	Messages: []anthropic.MessageParam{
    		anthropic.NewUserMessage(anthropic.NewTextBlock(content)),
    	},
    })

    message := anthropic.Message{}
    for stream.Next() {
    	event := stream.Current()
    	err := message.Accumulate(event)
    	if err != nil {
    		panic(err)
    	}

    	switch eventVariant := event.AsAny().(type) {
    	case anthropic.ContentBlockDeltaEvent:
    		switch deltaVariant := eventVariant.Delta.AsAny().(type) {
    		case anthropic.TextDelta:
    			print(deltaVariant.Text)
    		}

    	}
    }

    if stream.Err() != nil {
    	panic(stream.Err())
    }
    ```
  </Accordion>

  <Accordion title="Pemanggilan alat">
    ```go
    package main

    import (
    	"context"
    	"encoding/json"
    	"fmt"

    	"github.com/anthropics/anthropic-sdk-go/v2"
    	"github.com/invopop/jsonschema"
    )

    func main() {
    	client := anthropic.NewClient()

    	content := "Where is San Francisco?"

    	println("[user]: " + content)

    	messages := []anthropic.MessageParam{
    		anthropic.NewUserMessage(anthropic.NewTextBlock(content)),
    	}

    	toolParams := []anthropic.ToolParam{
    		{
    			Name:        "get_coordinates",
    			Description: anthropic.String("Accepts a place as an address, then returns the latitude and longitude coordinates."),
    			InputSchema: GetCoordinatesInputSchema,
    		},
    	}
    	tools := make([]anthropic.ToolUnionParam, len(toolParams))
    	for i, toolParam := range toolParams {
    		tools[i] = anthropic.ToolUnionParam{OfTool: &toolParam}
    	}

    	for {
    		message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
    			Model:     anthropic.ModelClaudeOpus5_5,
    			MaxTokens: 1024,
    			Messages:  messages,
    			Tools:     tools,
    		})

    		if err != nil {
    			panic(err)
    		}

    		print(color("[assistant]: "))
    		for _, block := range message.Content {
    			switch block := block.AsAny().(type) {
    			case anthropic.TextBlock:
    				println(block.Text)
    				println()
    			case anthropic.ToolUseBlock:
    				inputJSON, _ := json.Marshal(block.Input)
    				println(block.Name + ": " + string(inputJSON))
    				println()
    			}
    		}

    		messages = append(messages, message.ToParam())
    		toolResults := []anthropic.ContentBlockParamUnion{}

    		for _, block := range message.Content {
    			switch variant := block.AsAny().(type) {
    			case anthropic.ToolUseBlock:
    				print(color("[user (" + block.Name + ")]: "))

    				var response interface{}
    				switch block.Name {
    				case "get_coordinates":
    					var input struct {
    						Location string `json:"location"`
    					}

    					err := json.Unmarshal([]byte(variant.JSON.Input.Raw()), &input)
    					if err != nil {
    						panic(err)
    					}

    					response = GetCoordinates(input.Location)
    				}

    				b, err := json.Marshal(response)
    				if err != nil {
    					panic(err)
    				}

    				println(string(b))

    				toolResults = append(toolResults, anthropic.NewToolResultBlock(block.ID, string(b), false))
    			}

    		}
    		if len(toolResults) == 0 {
    			break
    		}
    		messages = append(messages, anthropic.NewUserMessage(toolResults...))
    	}
    }

    type GetCoordinatesInput struct {
    	Location string `json:"location" jsonschema_description:"The location to look up."`
    }

    var GetCoordinatesInputSchema = GenerateSchema[GetCoordinatesInput]()

    type GetCoordinateResponse struct {
    	Long float64 `json:"long"`
    	Lat  float64 `json:"lat"`
    }

    func GetCoordinates(location string) GetCoordinateResponse {
    	return GetCoordinateResponse{
    		Long: -122.4194,
    		Lat:  37.7749,
    	}
    }

    func GenerateSchema[T any]() anthropic.ToolInputSchemaParam {
    	reflector := jsonschema.Reflector{
    		AllowAdditionalProperties: false,
    		DoNotReference:            true,
    	}
    	var v T

    	schema := reflector.Reflect(v)

    	return anthropic.ToolInputSchemaParam{
    		Properties: schema.Properties,
    		Required:   schema.Required,
    	}
    }

    func color(s string) string {
    	return fmt.Sprintf("\033[1;%sm%s\033[0m", "33", s)
    }
    ```
  </Accordion>
</AccordionGroup>

## Field permintaan

Library Anthropic menggunakan semantik [`omitzero`](https://tip.golang.org/doc/go1.24#encodingjsonpkgencodingjson) dari rilis `encoding/json` Go 1.24+ untuk field permintaan.

Apakah SDK mengirim nilai nol dalam body atau query bergantung pada field-nya:

| Field | Tag struct | Nilai nol |
| ----- | ----- | ----- |
| Primitif wajib, seperti `int64` atau `string`, atau `time.Time` wajib | `api:"required"` tanpa `omitzero` | Dikirim |
| `param.Opt[T]`, tipe dari sebagian besar primitif opsional | `omitzero` | Dikirim hanya jika Anda mengaturnya, seperti pada `anthropic.Int(0)` |
| Map, slice, enum string (seperti `Model`), atau struct selain `time.Time` | `omitzero` | Dihilangkan, bahkan ketika wajib |

SDK tidak memeriksa apakah Anda telah mengatur field body atau query yang wajib, sehingga SDK mengirim `MaxTokens` yang tidak diatur sebagai `0`. API dapat menerima nilai tersebut dan [tidak mengembalikan output](https://platform.claude.com/docs/id/build-with-claude/prompt-caching#pre-warming-the-cache). Untuk mengatur field `param.Opt[T]`, gunakan konstruktor, seperti `anthropic.String(string)` atau `anthropic.Int(int64)`.

Fungsi `param.IsOmitted(any)` dapat memastikan keberadaan field `omitzero` apa pun.

```go
p := anthropic.ExampleParams{
	ID:   "id_xxx",                // required property
	Name: anthropic.String("..."), // optional property

	Point: anthropic.Point{
		X: 0,                // required field will serialize as 0
		Y: anthropic.Int(1), // optional field will serialize as 1
		// ... field non-wajib yang dihilangkan tidak akan diserialisasi
	},

	Origin: anthropic.Origin{}, // the zero value of [Origin] is considered omitted
}
```

Untuk mengirim `null` alih-alih `param.Opt[T]`, gunakan `param.Null[T]()`. Untuk mengirim `null` alih-alih struct `T`, gunakan `param.NullStruct[T]()`.

```go
p.Name = param.Null[string]()       // 'null' instead of string
p.Point = param.NullStruct[Point]() // 'null' instead of struct

param.IsNull(p.Name)  // true
param.IsNull(p.Point) // true
```

Struct permintaan memiliki metode `.SetExtraFields(map[string]any)` yang dapat mengirim field yang tidak sesuai dalam body permintaan. Field tambahan menimpa field struct apa pun dengan kunci yang cocok.

<Warning>
  Demi alasan keamanan, hanya gunakan `SetExtraFields` dengan data tepercaya.
</Warning>

Untuk mengirim nilai kustom alih-alih struct, gunakan fungsi generik `param.Override` (misalnya, `param.Override[anthropic.FooParams](12)`).

```go
// Dalam kasus ketika API menetapkan tipe tertentu,
// tetapi Anda ingin mengirim sesuatu yang lain, gunakan [SetExtraFields]:
p.SetExtraFields(map[string]any{
	"x": 0.01, // send "x" as a float instead of int
})

// Kirim angka alih-alih objek
custom := param.Override[anthropic.FooParams](12)
```

### Union permintaan

Union direpresentasikan sebagai struct dengan field berawalan “Of” untuk setiap variannya. Hanya satu field yang boleh bernilai bukan nol. Field yang bukan nol tersebut yang diserialisasi.

Subproperti dari union dapat diakses melalui metode pada struct union. Metode ini mengembalikan pointer ke nilai tersebut, jika ada.

```go
// Hanya satu field yang boleh bernilai non-zero, gunakan param.IsOmitted() untuk memeriksa apakah field sudah diatur
type AnimalUnionParam struct {
	OfCat *Cat `json:",omitzero,inline"`
	OfDog *Dog `json:",omitzero,inline"`
}

animal := AnimalUnionParam{
	OfCat: &Cat{
		Name: "Whiskers",
		Owner: PersonParam{
			Address: AddressParam{Street: "3333 Coyote Hill Rd", ZipCode: 0},
		},
	},
}

// Mengubah nilai sebuah field
if address := animal.GetOwner().GetAddress(); address != nil {
	address.ZipCode = 94304
}
```

### Deserialisasi parameter

<Note>
  `param.SetJSON` memerlukan SDK v1.20.0 atau yang lebih baru.
</Note>

Tipe parameter (tipe yang namanya mengandung `Param`, seperti `MessageNewParams` atau `ToolUnionParam`) dirancang hanya untuk permintaan keluar. Tipe ini di-marshal dengan benar ke JSON tetapi tidak sepenuhnya mendukung deserialisasi bolak-balik (round-trip). Jika Anda melakukan unmarshal JSON ke dalam struct parameter lalu melakukan marshal kembali, SDK dapat kehilangan nilai tanpa error. Nilai tersebut mencakup kunci yang tidak didefinisikan oleh struct, varian tak dikenal dari sebagian besar union, dan null eksplisit pada field yang bukan `param.Opt[T]`.

Untuk membangun ulang parameter dari JSON mentah (misalnya, dari database, middleware, atau permintaan sebelumnya) tanpa kehilangan tersebut, lakukan dua panggilan:

1. Panggil `UnmarshalJSON` untuk mengisi field struct agar kode Anda dapat membacanya.
2. Panggil `param.SetJSON` untuk melampirkan JSON mentah. Untuk `MessageNewParams`, SDK kemudian mengirim JSON tersebut sebagai pengganti field body struct, bahkan jika Anda mengubah salah satunya.

```go
import (
	// ...
	"github.com/anthropics/anthropic-sdk-go/v2/packages/param"
)

func main() {
	original := anthropic.MessageNewParams{
		Model:     anthropic.ModelClaudeOpus5_5,
		MaxTokens: 1024,
		Messages: []anthropic.MessageParam{
			anthropic.NewUserMessage(anthropic.NewTextBlock("hello")),
		},
		Tools: []anthropic.ToolUnionParam{{
			OfBashTool20250124: &anthropic.ToolBash20250124Param{
				Type: "bash_20250124",
				Name: "bash",
			},
		}},
	}
	// Serialisasi params (misalnya, untuk penyimpanan atau penerusan)
	b, err := json.Marshal(original)
	if err != nil {
		panic(err)
	}

	// Kemudian, rekonstruksi params dari JSON yang disimpan
	var params anthropic.MessageNewParams
	if err := params.UnmarshalJSON(b); err != nil {
		panic(err)
	}
	param.SetJSON(b, &params)

	// params kini di-marshal menjadi JSON yang disimpan, bukan menjadi field-nya
	b2, _ := json.Marshal(params)
	fmt.Println(string(b) == string(b2)) // true
}
```

Untuk kasus penggunaan ini, `param.SetJSON` (tersedia sejak v1.20.0) lebih disarankan daripada `param.Override[T](any)` yang lebih umum karena tidak mengharuskan Anda menuliskan parameter tipe dan membuat maksud round-trip menjadi eksplisit.

Untuk membangun ulang nilai yang merupakan union itu sendiri, seperti satu `MessageParam` atau `ToolUnionParam`, lewati langkah 1. Jika `UnmarshalJSON` mengisi suatu varian, SDK mengirim varian tersebut alih-alih JSON mentah.

## Objek respons

Semua field dalam struct respons adalah tipe nilai biasa (bukan pointer atau wrapper). Struct respons juga menyertakan field khusus `JSON` yang berisi metadata tentang setiap properti.

```go
type Animal struct {
	Name   string `json:"name" api:"nullable"`
	Owners int    `json:"owners"`
	Age    int    `json:"age"`
	JSON   struct {
		Name        respjson.Field
		Owners      respjson.Field
		Age         respjson.Field
		ExtraFields map[string]respjson.Field
	} `json:"-"`
}
```

Untuk menangani data opsional, gunakan metode `.Valid()` pada field JSON. `.Valid()` mengembalikan true ketika field ada, bukan `null`, dan berhasil di-unmarshal.

Jika `.Valid()` bernilai false, field yang bersangkutan akan berisi nilai nolnya.

```go
raw := `{"owners": 1, "name": null}`

var res Animal
json.Unmarshal([]byte(raw), &res)

// Mengakses field biasa

res.Owners // 1
res.Name   // ""
res.Age    // 0

// Pemeriksaan field opsional

res.JSON.Owners.Valid() // true
res.JSON.Name.Valid()   // false
res.JSON.Age.Valid()    // false

// Nilai JSON mentah

res.JSON.Owners.Raw()                  // "1"
res.JSON.Name.Raw() == "null"          // true
res.JSON.Name.Raw() == respjson.Null   // true
res.JSON.Age.Raw() == ""               // true
res.JSON.Age.Raw() == respjson.Omitted // true
```

Struct `.JSON` ini juga menyertakan map `ExtraFields` yang berisi properti apa pun dalam respons JSON yang tidak ditentukan dalam struct. Ini dapat berguna untuk fitur API yang belum tersedia di SDK.

```go
body := res.JSON.ExtraFields["my_unexpected_field"].Raw()
```

### Union respons

Dalam respons, union direpresentasikan oleh struct yang diratakan (flattened) yang berisi semua field yang mungkin dari setiap varian objek. Untuk mengonversinya ke suatu varian, gunakan metode `.AsFooVariant()` atau metode `.AsAny()` jika tersedia.

Jika union nilai respons berisi nilai primitif, field primitif akan berada di samping properti tetapi berawalan `Of` dan memiliki tag `json:"...,inline"`.

```go
type AnimalUnion struct {
	// Dari varian [Dog], [Cat]
	Owner Person `json:"owner"`
	// Dari varian [Dog]
	DogBreed string `json:"dog_breed"`
	// Dari varian [Cat]
	CatBreed string `json:"cat_breed"`
	// ...

	JSON struct {
		Owner respjson.Field
		// ...
	} `json:"-"`
}

// Jika varian animal
if animal.Owner.Address.ZipCode == "" {
	panic("missing zip code")
}

// Switch berdasarkan varian
switch variant := animal.AsAny().(type) {
case Dog:
case Cat:
default:
	panic("unexpected type")
}
```

## Penanganan error

Ketika API mengembalikan kode status yang tidak sukses, SDK mengembalikan error dengan tipe `*anthropic.Error`. Error ini berisi nilai `StatusCode`, `*http.Request`, dan `*http.Response` dari permintaan, beserta JSON dari body error (mirip dengan objek respons lain di SDK). Error ini juga menyertakan `RequestID` dari header respons, yang berguna untuk pemecahan masalah bersama dukungan Anthropic.

Untuk menangani error, gunakan pola `errors.As`:

```go
_, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	MaxTokens: 1024,
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock("What is a quaternion?")),
	},
	Model: anthropic.ModelClaudeOpus5_5,
})
if err != nil {
	var apierr *anthropic.Error
	if errors.As(err, &apierr) {
		println("Request ID:", apierr.RequestID)
		println(string(apierr.DumpRequest(true)))  // Prints the serialized HTTP request
		println(string(apierr.DumpResponse(true))) // Prints the serialized HTTP response
	}
	panic(err.Error()) // For an error status, the text includes the status code and any request ID
}
```

Untuk membuat percabangan berdasarkan kode error dan status HTTP, lihat [Menangani error](https://platform.claude.com/docs/id/api/handle-errors).

Error yang tidak berasal dari API memiliki tipe lain. Misalnya, jika SDK tidak dapat terhubung, gunakan `errors.As` untuk menemukan `*url.Error`, yang mungkin membungkus `*net.OpError`.

## Percobaan ulang

Secara default, SDK mencoba ulang error tertentu hingga dua kali (total tiga percobaan). SDK mencoba ulang [beberapa metode create](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/go#retries-for-create-methods) dalam lebih sedikit kasus.

Untuk sebagian besar metode, seperti `client.Messages.New()`, SDK mencoba ulang error koneksi, timeout, 408 Request Timeout, 409 Conflict, 429 Too Many Requests, dan error server 5xx.

Untuk metode-metode ini, jika respons memiliki header `x-should-retry` (`true` atau `false`), SDK mengikuti header tersebut alih-alih status. Di antara percobaan, SDK menunggu selama yang ditentukan oleh header `retry-after`, atau SDK menggunakan exponential backoff yang singkat.

Gunakan `option.WithMaxRetries()` untuk mengonfigurasi atau menonaktifkan percobaan ulang:

```go
// Konfigurasikan default untuk semua permintaan:
client := anthropic.NewClient(
	option.WithMaxRetries(0), // default is 2
)

// Timpa per permintaan:
// ...
	client.Messages.New(
		context.TODO(),
		anthropic.MessageNewParams{
			MaxTokens: 1024,
			Messages: []anthropic.MessageParam{
				anthropic.NewUserMessage(anthropic.NewTextBlock("What is a quaternion?")),
			},
			Model: anthropic.ModelClaudeOpus5_5,
		},
		option.WithMaxRetries(5),
	)
```

### Percobaan ulang untuk metode create

Untuk menghindari sumber daya duplikat, SDK mencoba ulang beberapa metode create, seperti `client.Beta.Agents.New()`, hanya dalam dua kasus:

* API mengembalikan respons 429 Too Many Requests.
* SDK tidak dapat terhubung ke API, sehingga permintaan tidak pernah dikirim.

Dalam kedua kasus tersebut, API belum memproses permintaan, sehingga percobaan ulang tidak dapat membuat sumber daya kedua.

Metode-metode ini mengembalikan error lainnya tanpa percobaan ulang, bahkan jika respons memiliki `x-should-retry: true`. API mungkin telah membuat sumber daya jika terjadi error server atau jika koneksi terputus atau mengalami timeout setelah SDK mengirim permintaan. Periksa apakah sumber daya tersebut sudah ada sebelum Anda memanggil metode tersebut lagi.

## Timeout

Secara default, batas berikut berlaku untuk setiap percobaan permintaan:

* **Permintaan Messages non-streaming:** Percobaan akan timeout setelah 10 menit.
* **Semua permintaan ke Claude API:** Klien HTTP default menunggu header respons paling lama 10 menit.

Tidak satu pun dari batas ini membatasi total durasi stream. Untuk membatasi seluruh panggilan, berikan context yang memiliki timeout.

Perhatikan bahwa jika permintaan [dicoba ulang](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/go#retries), timeout context tidak dimulai dari awal. Untuk mengatur timeout per percobaan ulang, gunakan `option.WithRequestTimeout()`.

```go
// Ini mengatur batas waktu untuk permintaan, termasuk semua percobaan ulang.
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Minute)
defer cancel()
// ...
	client.Messages.New(
		ctx,
		anthropic.MessageNewParams{
			MaxTokens: 1024,
			Messages: []anthropic.MessageParam{
				anthropic.NewUserMessage(anthropic.NewTextBlock("What is a quaternion?")),
			},
			Model: anthropic.ModelClaudeOpus5_5,
		},
		// Ini mengatur batas waktu per percobaan ulang
		option.WithRequestTimeout(20*time.Second),
	)
```

Secara default, stream yang telah dimulai akan gagal setelah 5 menit tanpa data. Untuk mengubah batas tersebut, berikan `option.WithStreamIdleTimeout()` ke klien atau permintaan (`0` untuk tanpa batas).

## Permintaan panjang

<Warning>
  Pertimbangkan untuk menggunakan Messages API streaming untuk permintaan yang berjalan lebih lama.
</Warning>

Hindari mengatur nilai `MaxTokens` yang besar tanpa menggunakan streaming karena beberapa jaringan mungkin memutus koneksi idle setelah jangka waktu tertentu, yang dapat menyebabkan permintaan gagal atau [timeout](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/go#timeouts) tanpa menerima respons dari Anthropic.

SDK menggunakan `MaxTokens` untuk memperkirakan berapa lama permintaan Messages non-streaming dapat berlangsung. Jika perkiraannya lebih dari 10 menit, SDK tidak mengirim permintaan tersebut. SDK mengembalikan error `streaming is required for operations that may take longer than 10 minutes`. Untuk menghindari error ini, lakukan salah satu hal berikut:

* **Lakukan streaming respons (disarankan):** Panggil `client.Messages.NewStreaming()`.
* **Atur timeout permintaan:** Berikan [`option.WithRequestTimeout()`](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/go#timeouts) langsung ke klien atau permintaan. Nilai bukan nol apa pun akan mencegah error ini, jadi pilih nilai yang cukup lama untuk respons. Timeout pada context tidak mencegahnya. Koneksi idle tetap dapat terputus.

Jika Anda mengatur timeout, klien HTTP default tetap menunggu header respons paling lama 10 menit. Untuk menunggu lebih lama, berikan juga klien Anda sendiri, seperti `&http.Client{}`, dengan `option.WithHTTPClient()`.

## Unggahan file

Parameter permintaan yang berkaitan dengan unggahan file dalam permintaan multipart bertipe `io.Reader`. SDK mengirim isi reader sebagai bagian form multipart dengan nilai-nilai berikut:

* **Nama file:** Kosong, kecuali reader memiliki metode `Filename()` atau `Name()`. File yang dikembalikan oleh `os.Open()` memiliki `Name()`, dan SDK mengirim bagian path-nya setelah `/` terakhir.
* **Tipe konten:** `application/octet-stream`, kecuali reader memiliki metode `ContentType()`.

Untuk mengatur keduanya sendiri, bungkus reader dengan helper `anthropic.File()`, yang menerima reader, nama file, dan tipe konten:

```go
// Sebuah file dari sistem file
file, err := os.Open("/path/to/file.json")
if err != nil {
	panic(err)
}
defer file.Close()
fileMetadata, err := client.Files.Upload(context.TODO(), anthropic.FileUploadParams{
	File: anthropic.File(file, "custom-name.json", "application/json"),
})
if err != nil {
	panic(err)
}
fmt.Println(fileMetadata.ID)

// Sebuah file dari string
fileMetadata, err = client.Files.Upload(context.TODO(), anthropic.FileUploadParams{
	File: anthropic.File(strings.NewReader("my file contents"), "custom-name.json", "application/json"),
})
if err != nil {
	panic(err)
}
fmt.Println(fileMetadata.ID)
```

## Paginasi

Library ini menyediakan beberapa kemudahan untuk bekerja dengan endpoint daftar yang dipaginasi.

Anda dapat menggunakan metode `.ListAutoPaging()` untuk melakukan iterasi item di semua halaman:

```go
iter := client.Messages.Batches.ListAutoPaging(context.TODO(), anthropic.MessageBatchListParams{
	Limit: anthropic.Int(20),
})
// Secara otomatis mengambil halaman berikutnya sesuai kebutuhan.
for iter.Next() {
	messageBatch := iter.Current()
	fmt.Println(messageBatch.ID)
}
if err := iter.Err(); err != nil {
	panic(err.Error())
}
```

Atau Anda dapat menggunakan metode `.List()` sederhana untuk mengambil satu halaman dan menerima objek respons standar dengan metode helper tambahan seperti `.GetNextPage()`:

```go
page, err := client.Messages.Batches.List(context.TODO(), anthropic.MessageBatchListParams{
	Limit: anthropic.Int(20),
})
for page != nil {
	for _, batch := range page.Data {
		fmt.Println(batch.ID)
	}
	page, err = page.GetNextPage()
}
if err != nil {
	panic(err.Error())
}
```

## RequestOptions

Library ini menggunakan pola functional options. Fungsi yang didefinisikan dalam paket `option` mengembalikan `RequestOption`, yaitu closure yang memodifikasi `RequestConfig`. Opsi ini dapat diberikan ke klien atau pada permintaan individual. Contohnya:

```go
client := anthropic.NewClient(
	// Menambahkan header ke setiap permintaan yang dibuat oleh klien
	option.WithHeader("X-Some-Header", "custom_header_info"),
)

client.Messages.New(context.TODO(), // ...,
	// Timpa header
	option.WithHeader("X-Some-Header", "some_other_custom_header_info"),
	// Tambahkan field yang tidak terdokumentasi ke body permintaan, menggunakan sintaks sjson
	option.WithJSONSet("some.json.path", map[string]string{"my": "object"}),
)
```

Opsi permintaan `option.WithDebugLog(nil)` mungkin berguna saat melakukan debugging.

Lihat [daftar lengkap opsi permintaan](https://pkg.go.dev/github.com/anthropics/anthropic-sdk-go/v2/option).

## Kustomisasi klien HTTP

Untuk middleware permintaan (`option.WithMiddleware`) dan mengganti `http.Client` default (`option.WithHTTPClient`), lihat [middleware SDK](https://platform.claude.com/docs/id/cli-sdks-libraries/middleware).

## Integrasi platform

<Note>
  Untuk panduan penyiapan platform terperinci dengan contoh kode, lihat:

  * [Amazon Bedrock (`bedrock-mantle`)](https://platform.claude.com/docs/id/build-with-claude/claude-in-amazon-bedrock)
  * [Amazon Bedrock (`bedrock-runtime`)](https://platform.claude.com/docs/id/build-with-claude/claude-on-amazon-bedrock-legacy)
  * [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws)
  * [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/google-managed)
  * [Microsoft Foundry](https://platform.claude.com/docs/id/build-with-claude/claude-in-microsoft-foundry)

  Lihat juga [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed).
</Note>

Go SDK mendukung platform berikut:

* **Claude Models on Google Cloud (Google managed):** `import "github.com/anthropics/anthropic-sdk-go/v2/vertex"`. Gunakan `vertex.WithGoogleAuth(ctx, region, projectID)` atau `vertex.WithCredentials(ctx, region, projectID, creds)`.

* **Bedrock:** `import "github.com/anthropics/anthropic-sdk-go/v2/bedrock"`. Yang Anda gunakan bergantung pada endpoint:

  * **`bedrock-mantle`:** `bedrock.NewMantleClient`. Klien ini melakukan streaming melalui SSE.
  * **`bedrock-runtime`:** `bedrock.WithLoadDefaultConfig(ctx)` atau `bedrock.WithConfig(cfg)`, untuk API `InvokeModel`.

* **Claude Platform on AWS:** `import anthropicaws "github.com/anthropics/anthropic-sdk-go/v2/aws"`. Gunakan `anthropicaws.NewClient(ctx, cfg)` dengan nilai `anthropicaws.ClientConfig` untuk membuat klien; atur `WorkspaceID` pada konfigurasi atau variabel lingkungan `ANTHROPIC_AWS_WORKSPACE_ID`. Alias impor `anthropicaws` menghindari tabrakan nama dengan `github.com/aws/aws-sdk-go-v2/aws` ketika keduanya diimpor. Tersedia dalam beta.

* **Foundry:** `import "github.com/anthropics/anthropic-sdk-go/v2/foundry"`. Gunakan `foundry.NewClient(cfg)` dengan nilai `foundry.ClientConfig` untuk membuat klien; atur `APIKey` (atau `AzureADTokenProvider` untuk Microsoft Entra ID) dan `Resource` pada konfigurasi, atau variabel lingkungan `ANTHROPIC_FOUNDRY_API_KEY` dan `ANTHROPIC_FOUNDRY_RESOURCE`.

Go SDK juga mendukung Claude Models on Google Cloud (Anthropic managed) melalui paket `github.com/anthropics/anthropic-sdk-go/v2/googlecloud`. Untuk membuat klien, panggil `googlecloud.NewClient(ctx, cfg)` dengan nilai `googlecloud.ClientConfig`. Klien ini dalam status beta. Atur `WorkspaceID` pada konfigurasi atau atur variabel lingkungan `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID`. Lihat [Resolusi proyek, lokasi, dan workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#project-location-and-workspace-resolution) untuk cara klien menentukan ID workspace.

## Penggunaan lanjutan

### Mengakses data respons mentah (misalnya, header respons)

Anda dapat mengakses data respons HTTP mentah dengan menggunakan opsi permintaan `option.WithResponseInto()`. Ini berguna ketika Anda perlu memeriksa header respons, kode status, atau detail lainnya.

```go
// Buat variabel untuk menyimpan respons HTTP
var response *http.Response
message, err := client.Messages.New(
	context.TODO(),
	anthropic.MessageNewParams{
		MaxTokens: 1024,
		Messages: []anthropic.MessageParam{
			anthropic.NewUserMessage(anthropic.NewTextBlock("What is a quaternion?")),
		},
		Model: anthropic.ModelClaudeOpus5_5,
	},
	option.WithResponseInto(&response),
)
if err != nil {
	// tangani error
}
fmt.Printf("%+v\n", message.Content)

fmt.Printf("Status Code: %d\n", response.StatusCode)
fmt.Printf("Headers: %+#v\n", response.Header)
```

### Tracing OpenTelemetry

Saat aplikasi Anda mendaftarkan tracer provider OpenTelemetry, SDK memancarkan span untuk setiap permintaan yang dikirimnya. Untuk mengirim span ke platform observabilitas Anda, lihat [Menyiapkan OpenTelemetry dengan Anthropic SDK](https://platform.claude.com/docs/id/manage-claude/opentelemetry/sdk).

### Membuat permintaan kustom/tidak terdokumentasi

Library ini memiliki tipe untuk akses yang mudah ke API yang terdokumentasi. Jika Anda perlu mengakses endpoint, parameter, atau properti respons yang tidak terdokumentasi, library ini tetap dapat digunakan.

#### Endpoint tidak terdokumentasi

Untuk membuat permintaan ke endpoint yang tidak terdokumentasi, Anda dapat menggunakan `client.Get`, `client.Post`, dan verb HTTP lainnya. `RequestOptions` pada klien, seperti percobaan ulang, tetap diterapkan saat membuat permintaan ini.

```go
var (
	// params dapat berupa io.Reader, []byte, objek yang dapat diserialisasi encoding/json,
	// atau struct "...Params" yang didefinisikan dalam library ini.
	params map[string]any

	// result dapat berupa []byte, *http.Response, objek yang dapat dideserialisasi encoding/json,
	// atau model yang didefinisikan dalam library ini.
	result *http.Response
)
err := client.Post(context.Background(), "/unspecified", params, &result)
if err != nil {
	// ...
}
```

#### Parameter permintaan tidak terdokumentasi

Untuk mengirim parameter yang tidak terdokumentasi, gunakan `option.WithQuery()` untuk query string atau `option.WithJSONSet()` untuk body JSON. Untuk body, Anda juga dapat memanggil `SetExtraFields` pada struct params (lihat [Field permintaan](https://platform.claude.com/docs/id/cli-sdks-libraries/sdks/go#request-fields)). Contoh ini, yang menggunakan tipe `Foo` rekaan, mengatur field body bersarang dengan [path sjson](https://github.com/tidwall/sjson):

```go
params := FooNewParams{
	ID: "id_xxxx",
	Data: FooNewParamsData{
		FirstName: anthropic.String("John"),
	},
}
client.Foo.New(context.Background(), params, option.WithJSONSet("data.last_name", "Doe"))
```

#### Properti respons tidak terdokumentasi

Untuk mengakses properti respons yang tidak terdokumentasi, baca JSON mentah sebagai string. Dalam panggilan-panggilan ini, `message` adalah struct respons, seperti hasil dari `client.Messages.New()`:

* **Properti yang tidak didefinisikan oleh struct:** Panggil `message.JSON.ExtraFields["my_field"].Raw()`. `ExtraFields` adalah `map[string]respjson.Field`.
* **Properti yang didefinisikan oleh struct:** Panggil `Raw()` pada entri `JSON`-nya, seperti pada `message.JSON.ID.Raw()`.
* **Seluruh respons:** Panggil `message.RawJSON()`.

## Pembuatan versi semantik

Paket ini umumnya mengikuti konvensi [SemVer](https://semver.org/spec/v2.0.0.html), meskipun perubahan tertentu yang tidak kompatibel ke belakang mungkin dirilis sebagai versi minor:

1. Perubahan pada internal library yang secara teknis bersifat publik tetapi tidak dimaksudkan atau didokumentasikan untuk penggunaan eksternal.
2. Perubahan yang tidak diperkirakan berdampak pada sebagian besar pengguna dalam praktiknya.

Kompatibilitas ke belakang ditangani dengan serius untuk memastikan Anda dapat mengandalkan pengalaman upgrade yang lancar.

Setiap permintaan ke Claude API menggunakan versi API. Dengan SDK ini, permintaan Anda menggunakan versi API yang berlaku saat versi mayor SDK Anda dirilis, sehingga Anda beralih ke versi API baru dengan melakukan upgrade ke versi mayor baru. Versi 2.0.0 adalah yang pertama menggunakan `2026-10-21`. Path modulnya adalah `github.com/anthropics/anthropic-sdk-go/v2`. Lihat [Migrasi ke versi API 2026-10-21](https://platform.claude.com/docs/id/api/migration-2026-10-21#upgrade) untuk cara melakukan upgrade.

Masukan Anda sangat kami hargai; buka [issue](https://github.com/anthropics/anthropic-sdk-go/issues) untuk pertanyaan, bug, atau saran.

## Sumber daya tambahan

* [Repositori GitHub](https://github.com/anthropics/anthropic-sdk-go)
* [Dokumentasi paket Go](https://pkg.go.dev/github.com/anthropics/anthropic-sdk-go/v2)
* [Referensi API Go](https://platform.claude.com/docs/id/api/go)
* [Streaming pesan](https://platform.claude.com/docs/id/build-with-claude/streaming)
