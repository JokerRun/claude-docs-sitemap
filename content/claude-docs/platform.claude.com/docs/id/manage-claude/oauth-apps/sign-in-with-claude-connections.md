---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-connections
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: b6532ff19e41a0fd355a8c6dd5d453bc3d87c32816b4c549add7cb4629121546
---

---
title: Koneksi masuk
url: https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-connections
description: Temukan tautan pengguna ke aplikasi Anda, putuskan tautannya, dan tangani tautan yang berakhir.
---

<Warning>
  Masuk dengan Claude adalah Beta Service: perangkat lunak prarilis yang disediakan berdasarkan perjanjian Anda dengan Anthropic, seperti [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms). Endpoint, parameter, dan perilaku dapat berubah selama masa beta. Perangkat lunak ini mungkin tidak cocok untuk penggunaan produksi.
</Warning>

“Sign-in connection” (koneksi masuk) adalah catatan tautan yang bertahan antara aplikasi Anda dan akun Claude milik pengguna. Setelah pengguna [masuk dengan Claude](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude), koneksi ini memungkinkan aplikasi Anda mendapatkan ID token baru tanpa proses masuk lagi. Anda atau pengguna dapat mengakhirinya dengan memutuskan tautan aplikasi.

## Kapan koneksi masuk memengaruhi Anda

Koneksi masuk penting ketika Anda:

* Menyimpan “refresh token” (token penyegaran) untuk pengguna Anda
* Membantu pengguna yang bertanya apakah aplikasi Anda tertaut ke akun mereka
* Perlu mengakhiri akses aplikasi Anda untuk satu pengguna, misalnya setelah token bocor
* Mendapatkan error dari refresh yang sebelumnya berhasil

Ikuti [Cara memasukkan pengguna](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow) jika Anda hanya memerlukan detail pengguna saat masuk. Ikuti [Kelola pelanggan tertaut](https://platform.claude.com/docs/id/manage-claude/oauth-apps/linked-billing/manage-customers) jika sebuah organisasi menautkan aplikasi Anda untuk penagihan.

## Cara kerja koneksi masuk

Misalkan seorang pengguna masuk dan menyetujui [“offline access” (akses offline)](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#refresh-token), yang memungkinkan aplikasi Anda mempertahankan aksesnya. Anthropic membuat sebuah koneksi, dan token dari proses masuk tersebut serta setiap refresh menjadi milik koneksi itu. Proses masuk tanpa akses offline tidak membuat koneksi.

Halaman ini membahas proses masuk yang hanya meminta [scope masuk](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#scopes). Koneksi ini milik pengguna, bukan milik organisasi, dan setiap pengguna memiliki paling banyak satu koneksi masuk dengan aplikasi Anda. Proses masuk berikutnya bekerja seperti ini:

* **Dengan akses offline:** Koneksi mempertahankan ID-nya dan menerima scope yang baru. Proses masuk tersebut [mengakhiri token sebelumnya](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#refresh-rules), jadi simpan hanya refresh token terbaru milik pengguna.
* **Tanpa akses offline:** Koneksi dan tokennya tidak berubah.

## Lihat koneksi masuk

Dengan peran Admin, buka aplikasi Anda dari halaman [OAuth apps](https://platform.claude.com/customers/oauth-apps) di Claude Console. Dua tab menampilkan koneksi:

* **Overview:** Bagian **Linked customers** mencantumkan koneksi aktif dari semua jenis. Koneksi masuk memiliki jenis `individual`, dan barisnya tidak menyebutkan nama pengguna.
* **User events:** Setiap proses masuk dari 28 hari terakhir menampilkan **Connection ID**-nya jika ada. Dengan scope `openid`, **Identity** menampilkan `sub` dari [klaim ID token](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#id-token-claims) pengguna.

## Putuskan tautan pengguna

<Warning>
  Anda tidak dapat membatalkan pemutusan tautan. Untuk menautkan lagi, pengguna harus masuk dan menyetujui akses offline, yang membuat koneksi baru.
</Warning>

Siapa pun yang memutuskan tautan, inilah yang terjadi pada token pengguna:

| Token | Setelah koneksi berakhir |
| ----- | ----- |
| Refresh token | Langsung berhenti berfungsi |
| Token akses | Berhenti berfungsi dalam beberapa menit |
| ID token | Tetap valid hingga kedaluwarsa, 10 menit setelah diterbitkan |

Memutuskan tautan tidak memblokir pengguna atau mengubah `sub` mereka. Untuk mencegah mereka masuk lagi, blokir `sub` tersebut di aplikasi Anda.

### Dari aplikasi Anda

Kirim refresh token terbaru milik pengguna sebagai `token` ke endpoint pencabutan. Sertakan client ID dan autentikasi klien Anda. Untuk menyediakan client assertion atau menggunakan jenis klien lain, lihat [Sebelum Anda memulai](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#code-snippet-initialization) di Cara memasukkan pengguna.

<CodeGroup exclude="shell:CLI">
  ```bash cURL
  curl https://auth.claude.com/v1/oauth/revoke \
    -H "content-type: application/json" \
    -d @- <<'JSON'
  {
    "token": "YOUR_USERS_REFRESH_TOKEN",
    "client_id": "clid_01ABcDeFgHiJkLmNoPqRsTuV",
    "client_assertion_type": "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
    "client_assertion": "YOUR_CLIENT_ASSERTION_JWT"
  }
  JSON
  ```

  <CodeGroupItem language="CLI">
    CLI `ant` tidak memiliki perintah untuk `auth.claude.com`. Kirim permintaan dengan cURL atau dalam bahasa aplikasi Anda.
  </CodeGroupItem>

  ```python Python
  # Memerlukan httpx
  import os
  from pathlib import Path

  import httpx

  assertion_file = Path(os.environ["CLIENT_ASSERTION_FILE"])

  response = httpx.post(
      "https://auth.claude.com/v1/oauth/revoke",
      json={
          "token": os.environ["USER_REFRESH_TOKEN"],
          "client_id": "clid_01ABcDeFgHiJkLmNoPqRsTuV",
          "client_assertion_type": "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
          "client_assertion": assertion_file.read_text().strip(),
      },
      timeout=10,
  )
  if not response.is_success:
      # Laporkan kode error saja agar isi respons tidak masuk ke log
      try:
          error = response.json().get("error")
      except ValueError:
          error = None
      code = error if isinstance(error, str) else ""
      raise RuntimeError(f"Revoke failed: {response.status_code} {code}")

  print(response.json()["revoked_connection_ids"])
  ```

  ```typescript TypeScript
  import { readFile } from "node:fs/promises";

  const jwt = await readFile(process.env.CLIENT_ASSERTION_FILE!, "utf8");

  const response = await fetch("https://auth.claude.com/v1/oauth/revoke", {
    method: "POST",
    redirect: "error",
    signal: AbortSignal.timeout(10_000),
    headers: { "content-type": "application/json" },
    body: JSON.stringify({
      token: process.env.USER_REFRESH_TOKEN,
      client_id: "clid_01ABcDeFgHiJkLmNoPqRsTuV",
      client_assertion_type: "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
      client_assertion: jwt.trim()
    })
  });
  if (!response.ok) {
    // Laporkan kode error saja agar isi respons tidak masuk ke log
    const { error }: { error?: unknown } = await response
      .text()
      .then((body) => JSON.parse(body))
      .catch(() => ({}));
    const code = typeof error === "string" ? error : "";
    throw new Error(`Revoke failed: ${response.status} ${code}`);
  }

  const result: { revoked_connection_ids: string[] } = JSON.parse(await response.text());
  console.log(result.revoked_connection_ids);
  ```

  ```csharp C#
  using System.Net.Http.Json;
  using System.Text.Json;

  var assertionFile = Environment.GetEnvironmentVariable("CLIENT_ASSERTION_FILE")!;
  var jwt = await File.ReadAllTextAsync(assertionFile);

  // Jangan pernah meneruskan client assertion ke alamat lain
  using var http = new HttpClient(new HttpClientHandler { AllowAutoRedirect = false })
  {
      Timeout = TimeSpan.FromSeconds(10),
  };
  using var response = await http.PostAsJsonAsync(
      "https://auth.claude.com/v1/oauth/revoke",
      new Dictionary<string, string>
      {
          ["token"] = Environment.GetEnvironmentVariable("USER_REFRESH_TOKEN")!,
          ["client_id"] = "clid_01ABcDeFgHiJkLmNoPqRsTuV",
          ["client_assertion_type"] = "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
          ["client_assertion"] = jwt.Trim(),
      }
  );
  if (!response.IsSuccessStatusCode)
  {
      // Laporkan hanya kode error agar isi respons tidak masuk ke log
      string? code = null;
      try
      {
          code = (await response.Content.ReadFromJsonAsync<Refusal>())?.Error;
      }
      catch (JsonException) { }
      throw new HttpRequestException($"Revoke failed: {(int)response.StatusCode} {code}");
  }

  var result = await response.Content.ReadFromJsonAsync<JsonElement>();
  Console.WriteLine(result.GetProperty("revoked_connection_ids"));

  record Refusal(string? Error);
  ```

  ```go Go
  import (
  	"bytes"
  	"encoding/json"
  	"fmt"
  	"log"
  	"net/http"
  	"os"
  	"strings"
  	"time"
  )

  func main() {
  	jwt, err := os.ReadFile(os.Getenv("CLIENT_ASSERTION_FILE"))
  	if err != nil {
  		log.Fatal(err)
  	}

  	body, err := json.Marshal(map[string]string{
  		"token":                 os.Getenv("USER_REFRESH_TOKEN"),
  		"client_id":             "clid_01ABcDeFgHiJkLmNoPqRsTuV",
  		"client_assertion_type": "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
  		"client_assertion":      strings.TrimSpace(string(jwt)),
  	})
  	if err != nil {
  		log.Fatal(err)
  	}

  	httpClient := &http.Client{
  		Timeout: 10 * time.Second,
  		// Jangan pernah meneruskan client assertion ke alamat lain
  		CheckRedirect: func(*http.Request, []*http.Request) error {
  			return http.ErrUseLastResponse
  		},
  	}
  	endpoint := "https://auth.claude.com/v1/oauth/revoke"
  	response, err := httpClient.Post(endpoint, "application/json", bytes.NewReader(body))
  	if err != nil {
  		log.Fatal(err)
  	}
  	defer response.Body.Close()
  	if response.StatusCode/100 != 2 {
  		// Laporkan kode error saja agar isi respons tidak masuk ke log
  		var refusal struct{ Error string }
  		_ = json.NewDecoder(response.Body).Decode(&refusal)
  		log.Fatalf("revoke failed: %d %s", response.StatusCode, refusal.Error)
  	}

  	var result struct {
  		RevokedConnectionIDs []string `json:"revoked_connection_ids"`
  	}
  	if err := json.NewDecoder(response.Body).Decode(&result); err != nil {
  		log.Fatal(err)
  	}
  	fmt.Println(result.RevokedConnectionIDs)
  }
  ```

  ```java Java
  import module java.base;
  import module java.net.http;
  import com.fasterxml.jackson.databind.ObjectMapper; // Needs Jackson

  void main() throws Exception {
      var jwt = Files.readString(Path.of(System.getenv("CLIENT_ASSERTION_FILE")));

      var mapper = new ObjectMapper();
      var body = mapper.createObjectNode()
          .put("token", System.getenv("USER_REFRESH_TOKEN"))
          .put("client_id", "clid_01ABcDeFgHiJkLmNoPqRsTuV")
          .put("client_assertion_type", "urn:ietf:params:oauth:client-assertion-type:jwt-bearer")
          .put("client_assertion", jwt.strip());

      var request = HttpRequest.newBuilder(URI.create("https://auth.claude.com/v1/oauth/revoke"))
          .header("content-type", "application/json")
          .timeout(Duration.ofSeconds(10))
          .POST(HttpRequest.BodyPublishers.ofString(body.toString()))
          .build();
      var response = HttpClient.newHttpClient().send(request, HttpResponse.BodyHandlers.ofString());
      if (response.statusCode() / 100 != 2) {
          // Laporkan kode error saja, agar isi respons tidak masuk ke log
          String code;
          try {
              code = mapper.readTree(response.body()).path("error").asText();
          } catch (IOException notJson) {
              code = "";
          }
          throw new IOException("Revoke failed: " + response.statusCode() + " " + code);
      }

      IO.println(mapper.readTree(response.body()).get("revoked_connection_ids"));
  }
  ```

  ```php PHP
  $jwt = file_get_contents((string) getenv('CLIENT_ASSERTION_FILE'))
      ?: throw new \RuntimeException("Can't read the client assertion file");

  $body = json_encode([
      'token' => getenv('USER_REFRESH_TOKEN'),
      'client_id' => 'clid_01ABcDeFgHiJkLmNoPqRsTuV',
      'client_assertion_type' => 'urn:ietf:params:oauth:client-assertion-type:jwt-bearer',
      'client_assertion' => trim($jwt),
  ], JSON_THROW_ON_ERROR);

  $context = stream_context_create(['http' => [
      'method' => 'POST',
      'header' => 'content-type: application/json',
      'content' => $body,
      'timeout' => 10,
      'follow_location' => 0, // never send the client assertion on to another address
      'ignore_errors' => true, // keep the body of an error response
  ]]);
  $response = file_get_contents('https://auth.claude.com/v1/oauth/revoke', context: $context);
  $status = http_get_last_response_headers()[0] ?? '';
  if ($response === false || !preg_match('{^HTTP/\S+ 2}', $status)) {
      // Laporkan hanya kode error agar body respons tidak masuk ke log
      $refusal = json_decode((string) $response, associative: true);
      $error = is_array($refusal) ? ($refusal['error'] ?? null) : null;
      $code = is_string($error) ? $error : '';
      throw new \RuntimeException("Revoke failed: {$status} {$code}");
  }

  /** @var array{revoked_connection_ids: list<string>} $result */
  $result = json_decode($response, associative: true, flags: JSON_THROW_ON_ERROR);
  echo json_encode($result['revoked_connection_ids']), PHP_EOL;
  ```

  ```ruby Ruby
  require "json"
  require "net/http"

  jwt = File.read(ENV.fetch("CLIENT_ASSERTION_FILE"))

  body = {
    token: ENV.fetch("USER_REFRESH_TOKEN"),
    client_id: "clid_01ABcDeFgHiJkLmNoPqRsTuV",
    client_assertion_type: "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
    client_assertion: jwt.strip
  }
  response = Net::HTTP.start("auth.claude.com", 443, use_ssl: true, read_timeout: 10) do |http|
    http.post("/v1/oauth/revoke", body.to_json, "content-type" => "application/json")
  end
  unless response.is_a?(Net::HTTPSuccess)
    # Laporkan kode error saja agar isi respons tidak masuk ke log
    error = begin
      JSON.parse(response.body)["error"]
    rescue JSON::ParserError
      nil
    end
    raise "Revoke failed: #{response.code} #{error if error.is_a?(String)}"
  end

  puts(JSON.parse(response.body).fetch("revoked_connection_ids").to_json)
  ```

  ```rust Rust
  // cargo add reqwest --features json
  use std::{env, time::Duration};

  use anyhow::bail;
  use serde_json::{Value, json};
  use tokio::fs;

  let assertion = fs::read_to_string(env::var("CLIENT_ASSERTION_FILE")?).await?;

  let request = json!({
      "token": env::var("USER_REFRESH_TOKEN")?,
      "client_id": "clid_01ABcDeFgHiJkLmNoPqRsTuV",
      "client_assertion_type": "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
      "client_assertion": assertion.trim(),
  });
  let http = reqwest::Client::builder()
      .redirect(reqwest::redirect::Policy::none())
      .build()?;
  let response = http
      .post("https://auth.claude.com/v1/oauth/revoke")
      .json(&request)
      .timeout(Duration::from_secs(10))
      .send()
      .await?;
  let status = response.status();
  if !status.is_success() {
      // Laporkan kode error saja agar isi respons tidak masuk ke log
      let refusal: Value = response.json().await.unwrap_or_default();
      let code = refusal["error"].as_str().unwrap_or_default();
      bail!("Revoke failed: {status} {code}");
  }

  let body: Value = response.json().await?;
  println!("{}", body["revoked_connection_ids"]);
  ```
</CodeGroup>

Respons mencantumkan koneksi yang berakhir:

```json
{
  "revoked_connection_ids": ["ocon_01HV9Z"]
}
```

Daftar kosong berarti permintaan tidak memutuskan tautan apa pun. Koneksi mungkin sudah berakhir, atau token mungkin tidak memenuhi [aturan pencabutan masuk](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#revocation). Jika tautan mungkin masih aktif, [putuskan tautan di Console](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-connections#unlink-in-the-console) atau minta pengguna untuk [memutuskan tautan di claude.ai](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-connections#unlink-on-claude-ai).

### Di Console

Untuk memutuskan tautan pengguna berdasarkan ID koneksi, ikuti langkah-langkah berikut:

1. Di tab **User events**, temukan `sub` pengguna dan salin **Connection ID** terbaru mereka.
2. Di tab **Overview**, temukan baris dengan ID tersebut.
3. Pilih **Unlink** dari menu baris tersebut dan konfirmasikan.

Jika Anda tidak dapat menemukan ID-nya, minta pengguna untuk memutuskan tautan di claude.ai.

### Di claude.ai

Pengguna memutuskan tautan aplikasi Anda di **Settings > Account** pada bagian **External apps you signed in to with Claude**.

## Tangani koneksi masuk yang berakhir

Ketika refresh mendapatkan `invalid_grant`, anggap pengguna telah keluar dan arahkan mereka untuk masuk lagi dengan akses offline. Jika aplikasi Anda menyimpan token di setiap perangkat, biarkan pengguna yang memulai proses masuk tersebut, karena proses itu mengakhiri token mereka di perangkat lain. Anthropic tidak memberi tahu aplikasi Anda saat koneksi berakhir.

Pengguna mungkin telah memutuskan tautan aplikasi Anda atau mengklik **Log out of all devices** di claude.ai. Refresh token yang kedaluwarsa atau telah diganti mendapatkan error yang sama. Untuk error refresh lainnya, lihat [Error masuk](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#errors).

## Referensi

<CardGroup cols={2}>
  <Card title="Scope, token, dan klaim masuk" icon="book" href="https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims">
    Aturan refresh, pencabutan, dan error masuk
  </Card>

  <Card title="Endpoint dan parameter OAuth" icon="book" href="https://platform.claude.com/docs/id/manage-claude/oauth-apps/endpoints-and-parameters">
    Masa berlaku token, autentikasi klien, dan error pencabutan
  </Card>
</CardGroup>
