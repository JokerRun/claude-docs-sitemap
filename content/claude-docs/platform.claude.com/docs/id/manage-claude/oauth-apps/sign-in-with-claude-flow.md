---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: b09f66d250aa96fe5eb97a2b0f304e61a242e28eadd4d7d37de287d4a9ffe1bd
---

---
title: Cara memasukkan pengguna
url: https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow
description: Tambahkan kode yang memasukkan pengguna ke aplikasi Anda dengan Claude.
---

<Warning>
  Masuk dengan Claude adalah Beta Service: perangkat lunak prarilis yang disediakan berdasarkan perjanjian Anda dengan Anthropic, seperti [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms). Endpoint, parameter, dan perilaku dapat berubah selama masa beta. Perangkat lunak ini mungkin tidak cocok untuk penggunaan produksi.
</Warning>

Untuk [memasukkan pengguna dengan Claude](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude), back end Anda menjalankan lima langkah ini setiap kali pengguna mengklik tombol Anda.

<Frame>
  ![Diagram urutan Langkah 1 hingga 5: "sign-in" (masuk) dengan PKCE, dari klik hingga penautan akun](https://platform.claude.com/docs/id/images/oauth-apps-sign-in-flow.svg)

  * Peserta
    * Browser
    * Back end Anda
    * auth.claude.com
  * Langkah, secara berurutan
    * Klik tombol masuk
      * Dari browser ke back end Anda
    * Langkah 1
      * Alihkan dengan code challenge
      * Balasan dari back end Anda ke browser
    * Masuk ke Claude dan setujui aplikasi
      * Dari browser ke auth.claude.com
    * Alihkan dengan kode, state, dan iss
      * Balasan dari auth.claude.com ke browser
    * Kirimkan callback
      * Dari browser ke back end Anda
    * Langkah 2
      * Catatan pada back end Anda
      * Periksa state dan iss
    * Langkah 3
      * Kirim kode dan code verifier
      * Dari back end Anda ke auth.claude.com
    * Kembalikan ID token
      * Balasan dari auth.claude.com ke back end Anda
    * Langkah 4 dan 5
      * Catatan pada back end Anda
      * Validasi ID token, lalu buat atau tautkan akun
</Frame>

## Sebelum Anda memulai

Pertama, [siapkan aplikasi masuk Anda](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup) untuk mendapatkan client ID aplikasi Anda.

Contoh-contoh ini melakukan autentikasi dengan “client assertion” (asersi klien): sebuah JSON Web Token (JWT) berumur pendek yang diterbitkan oleh penyedia identitas Anda. Klaim `aud`-nya harus berupa **Expected audience** pada tab **Client authentication** aplikasi Anda.

Untuk mengetahui dari mana JWT berasal di platform Anda, lihat [Penyedia identitas](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#identity-providers). Atur variabel lingkungan `CLIENT_ASSERTION_FILE` ke path file yang menyimpannya.

“Public client” (klien publik) tidak memiliki client assertion (lihat [Pilih jenis klien](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#choose-a-client-type)). Klien ini menghilangkan fungsi yang membaca file tersebut serta field `client_assertion_type` dan `client_assertion`. Aplikasi dengan [client secret](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#use-a-client-secret) mengirimkan `client_secret` sebagai pengganti field tersebut.

Tidak ada SDK yang mencakup `auth.claude.com`, sehingga contoh-contoh ini memanggilnya melalui HTTP. Contoh dalam setiap bahasa dimulai dengan kode ini. Kode ini berisi client ID dan redirect URI aplikasi Anda, fungsi yang mengembalikan client assertion, dan helper apa pun:

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Di setiap permintaan, ganti client ID dan redirect URI dengan nilai aplikasi Anda. Ganti `YOUR_CLIENT_ASSERTION_JWT` dengan JWT tersebut.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    CLI `ant` tidak memiliki perintah untuk `auth.claude.com`. Kirim permintaan-permintaan tersebut dengan cURL atau dalam bahasa aplikasi Anda.
  </CodeGroupItem>

  ```python Python
  # Memerlukan httpx dan authlib
  import os
  import secrets
  from pathlib import Path
  from urllib.parse import urlencode

  import httpx
  from authlib.oauth2.rfc7636 import create_s256_code_challenge

  AUTH = "https://auth.claude.com"
  # Salin dari platform.claude.com setelah Anda mendaftarkan aplikasi OAuth Anda.
  CLIENT_ID = "clid_01ABcDeFgHiJkLmNoPqRsTuV"
  REDIRECT_URI = "https://app.example.com/claude/callback"
  JWT_BEARER = "urn:ietf:params:oauth:client-assertion-type:jwt-bearer"


  # Client assertion untuk auth.claude.com: JWT dari penyedia identitas Anda,
  # dibaca ulang di setiap panggilan karena filenya dirotasi. Nilai aud-nya harus
  # berupa audiens yang diharapkan pada tab Client authentication aplikasi.
  def client_assertion() -> str:
      return Path(os.environ["CLIENT_ASSERTION_FILE"]).read_text().strip()
  ```

  ```typescript TypeScript
  import { createHash, randomBytes, timingSafeEqual } from "node:crypto";
  import { readFile } from "node:fs/promises";

  const AUTH = "https://auth.claude.com";
  // Salin dari platform.claude.com setelah Anda mendaftarkan aplikasi OAuth Anda.
  const CLIENT_ID = "clid_01ABcDeFgHiJkLmNoPqRsTuV";
  const REDIRECT_URI = "https://app.example.com/claude/callback";
  const JWT_BEARER = "urn:ietf:params:oauth:client-assertion-type:jwt-bearer";

  // Client assertion untuk auth.claude.com: JWT dari penyedia identitas Anda,
  // dibaca ulang di setiap panggilan karena file dirotasi. aud-nya harus berupa
  // audiens yang diharapkan di tab Client authentication aplikasi.
  async function clientAssertion() {
    const jwt = await readFile(process.env.CLIENT_ASSERTION_FILE!, "utf8");
    return jwt.trim();
  }

  async function postJson(path: string, body: Record<string, string>) {
    const response = await fetch(`${AUTH}${path}`, {
      method: "POST",
      redirect: "error",
      signal: AbortSignal.timeout(10_000),
      headers: { "content-type": "application/json" },
      body: JSON.stringify(body)
    });
    if (!response.ok) {
      throw new Error(`Request failed: ${response.status} ${await response.text()}`);
    }
    return (await response.json()) as Record<string, unknown>;
  }
  ```

  ```csharp C#
  using System.Buffers.Text;
  using System.Net.Http.Json;
  using System.Security.Cryptography;
  using System.Text;
  using System.Text.Json;

  const string Auth = "https://auth.claude.com";
  // Salin dari platform.claude.com setelah Anda mendaftarkan aplikasi OAuth Anda.
  const string ClientId = "clid_01ABcDeFgHiJkLmNoPqRsTuV";
  const string RedirectUri = "https://app.example.com/claude/callback";
  const string JwtBearer = "urn:ietf:params:oauth:client-assertion-type:jwt-bearer";
  // Jangan pernah meneruskan client assertion ke alamat lain
  using var http = new HttpClient(new HttpClientHandler { AllowAutoRedirect = false })
  {
      Timeout = TimeSpan.FromSeconds(10),
  };

  // Client assertion untuk auth.claude.com: JWT dari penyedia identitas Anda,
  // dibaca ulang di setiap panggilan karena filenya berotasi. aud-nya harus berupa
  // audiens yang diharapkan di tab Client authentication aplikasi.
  async Task<string> ClientAssertion()
  {
      var file = Environment.GetEnvironmentVariable("CLIENT_ASSERTION_FILE")!;
      return (await File.ReadAllTextAsync(file)).Trim();
  }

  string RandomValue(int size) => Base64Url.EncodeToString(RandomNumberGenerator.GetBytes(size));

  string CodeChallenge(string codeVerifier) =>
      Base64Url.EncodeToString(SHA256.HashData(Encoding.ASCII.GetBytes(codeVerifier)));

  string AuthorizeEndpoint(Dictionary<string, string> query)
  {
      var pairs = query.Select(pair => $"{pair.Key}={Uri.EscapeDataString(pair.Value)}");
      return $"{Auth}/oauth/authorize?{string.Join("&", pairs)}";
  }

  async Task<JsonElement> PostJson(string path, Dictionary<string, string> body)
  {
      using var response = await http.PostAsJsonAsync($"{Auth}{path}", body);
      if (!response.IsSuccessStatusCode)
      {
          var details = await response.Content.ReadAsStringAsync();
          throw new HttpRequestException($"Request failed: {(int)response.StatusCode} {details}");
      }
      return await response.Content.ReadFromJsonAsync<JsonElement>();
  }
  ```

  ```go Go
  import (
  	"bytes"
  	"crypto/rand"
  	"crypto/sha256"
  	"crypto/subtle"
  	"encoding/base64"
  	"encoding/json"
  	"errors"
  	"fmt"
  	"io"
  	"net/http"
  	"net/url"
  	"os"
  	"strings"
  	"time"
  )

  const (
  	auth = "https://auth.claude.com"
  	// Salin dari platform.claude.com setelah Anda mendaftarkan aplikasi OAuth Anda.
  	clientID    = "clid_01ABcDeFgHiJkLmNoPqRsTuV"
  	redirectURI = "https://app.example.com/claude/callback"
  	jwtBearer   = "urn:ietf:params:oauth:client-assertion-type:jwt-bearer"
  )

  var httpClient = &http.Client{
  	Timeout: 10 * time.Second,
  	// Koneksi baru untuk setiap permintaan, agar koneksi yang terputus tak menggagalkan proses masuk berikutnya
  	Transport: &http.Transport{Proxy: http.ProxyFromEnvironment, DisableKeepAlives: true},
  	// Jangan pernah meneruskan client assertion ke alamat lain
  	CheckRedirect: func(*http.Request, []*http.Request) error { return http.ErrUseLastResponse },
  }

  // Nilai-nilai dari satu proses masuk
  type signIn struct{ State, Nonce, CodeVerifier, AuthorizeURL, RequestURI string }

  // Client assertion untuk auth.claude.com: JWT dari penyedia identitas Anda,
  // dibaca ulang di setiap panggilan karena file dirotasi. Nilai aud-nya harus berupa
  // audiens yang diharapkan di tab Client authentication aplikasi.
  func clientAssertion() (string, error) {
  	jwt, err := os.ReadFile(os.Getenv("CLIENT_ASSERTION_FILE"))
  	return strings.TrimSpace(string(jwt)), err
  }

  func codeChallenge(codeVerifier string) string {
  	digest := sha256.Sum256([]byte(codeVerifier))
  	return base64.RawURLEncoding.EncodeToString(digest[:])
  }

  func postJSON(path string, body map[string]string, result any) error {
  	payload, err := json.Marshal(body)
  	if err != nil {
  		return err
  	}
  	response, err := httpClient.Post(auth+path, "application/json", bytes.NewReader(payload))
  	if err != nil {
  		return err
  	}
  	defer response.Body.Close()
  	if response.StatusCode/100 != 2 {
  		details, _ := io.ReadAll(response.Body)
  		return fmt.Errorf("request failed: %d %s", response.StatusCode, details)
  	}
  	return json.NewDecoder(response.Body).Decode(result)
  }
  ```

  ```java Java
  import module java.base;
  import module java.net.http;
  import com.fasterxml.jackson.databind.JsonNode;
  import com.fasterxml.jackson.databind.ObjectMapper; // Jackson comes with the Anthropic SDK

  static final String AUTH = "https://auth.claude.com";
  // Salin dari platform.claude.com setelah Anda mendaftarkan aplikasi OAuth Anda.
  static final String CLIENT_ID = "clid_01ABcDeFgHiJkLmNoPqRsTuV";
  static final String REDIRECT_URI = "https://app.example.com/claude/callback";
  static final String JWT_BEARER = "urn:ietf:params:oauth:client-assertion-type:jwt-bearer";
  static final Base64.Encoder BASE64_URL = Base64.getUrlEncoder().withoutPadding();
  final ObjectMapper mapper = new ObjectMapper();

  // Client assertion untuk auth.claude.com: JWT dari penyedia identitas Anda,
  // dibaca ulang pada setiap panggilan karena file dirotasi. aud-nya harus berupa
  // audience yang diharapkan pada tab Client authentication aplikasi.
  String clientAssertion() throws IOException {
      return Files.readString(Path.of(System.getenv("CLIENT_ASSERTION_FILE"))).strip();
  }

  String randomValue(int size) {
      var bytes = new byte[size];
      new SecureRandom().nextBytes(bytes);
      return BASE64_URL.encodeToString(bytes);
  }

  String codeChallenge(String codeVerifier) throws NoSuchAlgorithmException {
      var digest = MessageDigest.getInstance("SHA-256")
          .digest(codeVerifier.getBytes(StandardCharsets.US_ASCII));
      return BASE64_URL.encodeToString(digest);
  }

  String authorizeEndpoint(Map<String, String> query) {
      return query.entrySet().stream()
          .map(pair -> pair.getKey() + "="
              + URLEncoder.encode(pair.getValue(), StandardCharsets.UTF_8))
          .collect(Collectors.joining("&", AUTH + "/oauth/authorize?", ""));
  }

  JsonNode postJson(String path, Map<String, String> body) throws Exception {
      var request = HttpRequest.newBuilder(URI.create(AUTH + path))
          .header("content-type", "application/json")
          .POST(HttpRequest.BodyPublishers.ofString(mapper.writeValueAsString(body)))
          .build();
      // Koneksi baru untuk tiap permintaan, agar koneksi terputus tak menggagalkan sign-in berikutnya
      var http = HttpClient.newHttpClient();
      try {
          var response = http.sendAsync(request, HttpResponse.BodyHandlers.ofString())
              .get(10, TimeUnit.SECONDS); // the limit covers the response body too
          if (response.statusCode() / 100 != 2) {
              throw new IOException("Request failed: " + response.statusCode() + " " + response.body());
          }
          return mapper.readTree(response.body());
      } finally {
          http.shutdownNow();
      }
  }
  ```

  ```php PHP
  const AUTH = 'https://auth.claude.com';
  // Salin dari platform.claude.com setelah Anda mendaftarkan aplikasi OAuth Anda.
  const CLIENT_ID = 'clid_01ABcDeFgHiJkLmNoPqRsTuV';
  const REDIRECT_URI = 'https://app.example.com/claude/callback';
  const JWT_BEARER = 'urn:ietf:params:oauth:client-assertion-type:jwt-bearer';

  // Client assertion untuk auth.claude.com: JWT dari penyedia identitas Anda,
  // dibaca ulang di setiap panggilan karena file dirotasi. aud-nya harus berupa
  // audiens yang diharapkan di tab Client authentication aplikasi.
  function clientAssertion(): string
  {
      $jwt = file_get_contents((string) getenv('CLIENT_ASSERTION_FILE'))
          ?: throw new \RuntimeException('Cannot read the client assertion file');

      return trim($jwt);
  }

  function base64Url(string $bytes): string
  {
      return rtrim(strtr(base64_encode($bytes), '+/', '-_'), '=');
  }

  /** @param array<string, string> $body */
  function postJson(string $path, array $body): mixed
  {
      $context = stream_context_create(['http' => [
          'method' => 'POST',
          'header' => 'content-type: application/json',
          'content' => json_encode($body, JSON_THROW_ON_ERROR),
          'timeout' => 10,
          'follow_location' => 0, // never send the client assertion on to another address
          'ignore_errors' => true, // keep the body of an error response
      ]]);
      $response = file_get_contents(AUTH . $path, context: $context);
      $status = http_get_last_response_headers()[0] ?? '';
      if ($response === false || !preg_match('{^HTTP/\S+ 2}', $status)) {
          throw new \RuntimeException("Request failed: {$status} {$response}");
      }

      return json_decode($response, associative: true, flags: JSON_THROW_ON_ERROR);
  }
  ```

  ```ruby Ruby
  require "digest"
  require "json"
  require "net/http"
  require "openssl"
  require "securerandom"

  AUTH = "https://auth.claude.com"
  # Salin dari platform.claude.com setelah Anda mendaftarkan aplikasi OAuth Anda.
  CLIENT_ID = "clid_01ABcDeFgHiJkLmNoPqRsTuV"
  REDIRECT_URI = "https://app.example.com/claude/callback"
  JWT_BEARER = "urn:ietf:params:oauth:client-assertion-type:jwt-bearer"

  # Client assertion untuk auth.claude.com: JWT dari penyedia identitas Anda,
  # dibaca ulang pada setiap panggilan karena file dirotasi. Nilai aud-nya harus berupa
  # audiens yang diharapkan pada tab Client authentication aplikasi.
  def client_assertion
    File.read(ENV.fetch("CLIENT_ASSERTION_FILE")).strip
  end

  def code_challenge(code_verifier)
    Digest::SHA256.base64digest(code_verifier).tr("+/", "-_").delete("=")
  end

  def post_json(path, body)
    uri = URI("#{AUTH}#{path}")
    response = Net::HTTP.start(uri.host, uri.port, use_ssl: true, read_timeout: 10) do |http|
      http.post(uri.path, body.to_json, "content-type" => "application/json")
    end
    unless response.is_a?(Net::HTTPSuccess)
      raise "Request failed: #{response.code} #{response.body}"
    end

    JSON.parse(response.body)
  end
  ```
</CodeGroup>

## Langkah 1: Arahkan pengguna Anda ke Claude untuk masuk

<Warning>
  Jika sebuah aplikasi menunggu hasil proses masuk, seperti aplikasi desktop, seluler, atau CLI, [selesaikan proses masuk di perangkat yang menjalankannya](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#if-an-app-starts-the-sign-in). Jika tidak, orang lain dapat masuk sebagai pengguna Anda.
</Warning>

Saat pengguna Anda mengklik [tombol masuk Claude](https://platform.claude.com/docs/id/manage-claude/oauth-apps/buttons#sign-in-with-claude) Anda, alihkan browser mereka ke “authorization endpoint” (endpoint otorisasi), `https://auth.claude.com/oauth/authorize`. Di sana, mereka masuk ke Claude dan menyetujui aplikasi Anda.

Pertama, back end Anda membuat tiga nilai acak baru untuk proses masuk ini dan menyimpannya bersama sesi browser pengguna:

* `state`, yang Anda periksa di Langkah 2.
* `nonce`, yang Anda periksa di Langkah 4.
* Sebuah code verifier “Proof Key for Code Exchange” (kunci bukti untuk pertukaran kode), atau PKCE. Anda mengirimkan hash `S256`-nya (code challenge) sekarang dan verifier-nya di Langkah 3. PKCE dengan `S256` wajib digunakan.

Cookie yang mengikat nilai-nilai ini ke browser harus tiba pada pengalihan dari `auth.claude.com`, sehingga cookie tersebut memerlukan `SameSite=Lax`. Cookie ini dapat berupa cookie tersendiri, sehingga cookie sesi utama Anda dapat tetap `Strict`.

Contoh-contoh ini meminta scope `openid email`: identitas dan alamat email pengguna. Halaman persetujuan mencantumkan **Confirm your identity** dan **Share your email address**. Untuk mendapatkan nama pengguna juga, tambahkan `profile`. Untuk scope ini, halaman persetujuan [tidak meminta organisasi](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#scopes).

Masukkan client ID, redirect URI, scope, `state`, `nonce`, dan code challenge Anda ke query string URL otorisasi, bersama `response_type=code` dan `code_challenge_method=S256`. Code verifier tidak dimasukkan ke dalamnya:

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Bangun URL ini dengan kode aplikasi Anda.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Bangun URL ini dengan kode aplikasi Anda.
  </CodeGroupItem>

  ```python Python
  def authorization_request() -> dict:
      state = secrets.token_urlsafe(32)
      nonce = secrets.token_urlsafe(32)
      code_verifier = secrets.token_urlsafe(64)
      code_challenge = create_s256_code_challenge(code_verifier)

      query = urlencode(
          {
              "response_type": "code",
              "client_id": CLIENT_ID,
              "redirect_uri": REDIRECT_URI,
              "scope": "openid email",
              "state": state,
              "nonce": nonce,
              "code_challenge": code_challenge,
              "code_challenge_method": "S256",
          }
      )

      return {
          "state": state,
          "nonce": nonce,
          "code_verifier": code_verifier,
          "authorize_url": f"{AUTH}/oauth/authorize?{query}",
      }


  request = authorization_request()  # on each click, store it in the user's session
  redirect_to = request["authorize_url"]  # answer the click with a 302 to this URL
  ```

  ```typescript TypeScript
  // Panggil ini di setiap klik, dan simpan hasilnya di sesi pengguna.
  function authorizationRequest() {
    const state = randomBytes(32).toString("base64url");
    const nonce = randomBytes(32).toString("base64url");
    const codeVerifier = randomBytes(64).toString("base64url");

    const query = new URLSearchParams({
      response_type: "code",
      client_id: CLIENT_ID,
      redirect_uri: REDIRECT_URI,
      scope: "openid email",
      state,
      nonce,
      code_challenge: createHash("sha256").update(codeVerifier).digest("base64url"),
      code_challenge_method: "S256"
    });

    // Tanggapi klik dengan 302 ke authorizeUrl
    return { state, nonce, codeVerifier, authorizeUrl: `${AUTH}/oauth/authorize?${query}` };
  }
  ```

  ```csharp C#
  // Panggil ini di setiap klik, dan simpan hasilnya di sesi pengguna.
  Dictionary<string, string> AuthorizationRequest()
  {
      var state = RandomValue(32);
      var nonce = RandomValue(32);
      var codeVerifier = RandomValue(64);

      var authorizeUrl = AuthorizeEndpoint(
          new()
          {
              ["response_type"] = "code",
              ["client_id"] = ClientId,
              ["redirect_uri"] = RedirectUri,
              ["scope"] = "openid email",
              ["state"] = state,
              ["nonce"] = nonce,
              ["code_challenge"] = CodeChallenge(codeVerifier),
              ["code_challenge_method"] = "S256",
          }
      );

      return new()
      {
          ["state"] = state,
          ["nonce"] = nonce,
          ["code_verifier"] = codeVerifier,
          ["authorize_url"] = authorizeUrl, // answer the click with a 302 to this URL
      };
  }
  ```

  ```go Go
  // Panggil ini di setiap klik, lalu simpan hasilnya di sesi pengguna.
  func authorizationRequest() signIn {
  	state := rand.Text()
  	nonce := rand.Text()
  	codeVerifier := rand.Text() + rand.Text() // PKCE needs at least 43 characters

  	query := url.Values{
  		"response_type":         {"code"},
  		"client_id":             {clientID},
  		"redirect_uri":          {redirectURI},
  		"scope":                 {"openid email"},
  		"state":                 {state},
  		"nonce":                 {nonce},
  		"code_challenge":        {codeChallenge(codeVerifier)},
  		"code_challenge_method": {"S256"},
  	}

  	return signIn{
  		State:        state,
  		Nonce:        nonce,
  		CodeVerifier: codeVerifier,
  		// Tanggapi klik dengan 302 ke URL ini
  		AuthorizeURL: auth + "/oauth/authorize?" + query.Encode(),
  	}
  }
  ```

  ```java Java
  // Panggil ini pada setiap klik, dan simpan hasilnya di sesi pengguna.
  Map<String, String> authorizationRequest() throws Exception {
      var state = randomValue(32);
      var nonce = randomValue(32);
      var codeVerifier = randomValue(64);

      var authorizeUrl = authorizeEndpoint(Map.of(
          "response_type", "code",
          "client_id", CLIENT_ID,
          "redirect_uri", REDIRECT_URI,
          "scope", "openid email",
          "state", state,
          "nonce", nonce,
          "code_challenge", codeChallenge(codeVerifier),
          "code_challenge_method", "S256"));

      return Map.of(
          "state", state,
          "nonce", nonce,
          "code_verifier", codeVerifier,
          "authorize_url", authorizeUrl); // answer the click with a 302 to this URL
  }
  ```

  ```php PHP
  /**
   * Call this on each click, and store the result in the user's session.
   *
   * @return array<string, string>
   */
  function authorizationRequest(): array
  {
      $state = base64Url(random_bytes(32));
      $nonce = base64Url(random_bytes(32));
      $codeVerifier = base64Url(random_bytes(64));

      $query = http_build_query([
          'response_type' => 'code',
          'client_id' => CLIENT_ID,
          'redirect_uri' => REDIRECT_URI,
          'scope' => 'openid email',
          'state' => $state,
          'nonce' => $nonce,
          'code_challenge' => base64Url(hash('sha256', $codeVerifier, binary: true)),
          'code_challenge_method' => 'S256',
      ]);

      return [
          'state' => $state,
          'nonce' => $nonce,
          'code_verifier' => $codeVerifier,
          // Tanggapi klik dengan 302 ke URL ini
          'authorize_url' => AUTH . "/oauth/authorize?{$query}",
      ];
  }
  ```

  ```ruby Ruby
  # Panggil ini pada setiap klik, dan simpan hasilnya di sesi pengguna.
  def authorization_request
    state = SecureRandom.urlsafe_base64(32)
    nonce = SecureRandom.urlsafe_base64(32)
    code_verifier = SecureRandom.urlsafe_base64(64)

    query = URI.encode_www_form(
      response_type: "code",
      client_id: CLIENT_ID,
      redirect_uri: REDIRECT_URI,
      scope: "openid email",
      state:,
      nonce:,
      code_challenge: code_challenge(code_verifier),
      code_challenge_method: "S256"
    )

    # Tanggapi klik dengan 302 ke authorize_url
    {
      "state" => state,
      "nonce" => nonce,
      "code_verifier" => code_verifier,
      "authorize_url" => "#{AUTH}/oauth/authorize?#{query}"
    }
  end
  ```
</CodeGroup>

Tiga kasus lain mengubah langkah ini:

* **Anda ingin nilai-nilai URL tidak berada di browser:** [Kirim pushed authorization request](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#pushed-authorization-request). Ini menambahkan satu permintaan dari back end Anda.
* **Anda memerlukan ID token baru nanti:** [Minta refresh token](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#refresh-token).
* **Pengguna sudah login ke produk Anda dan sedang menambahkan Claude sebagai cara login:** [Mulai dari formulir](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#add-claude-to-an-account), bukan tautan.

## Langkah 2: Periksa callback

Setelah pengguna Anda menyetujui, `auth.claude.com` mengalihkan browser mereka ke redirect URI Anda dengan kode sekali pakai:

```text wrap
https://app.example.com/claude/callback?code=AUTH_CODE&iss=https%3A%2F%2Fidentity.anthropic.com%2Fusers&state=RANDOM_STATE
```

Jika pengguna Anda menolak, pengalihan membawa error alih-alih kode:

```text wrap
https://app.example.com/claude/callback?error=access_denied&error_description=the+user+declined+the+request&iss=https%3A%2F%2Fidentity.anthropic.com%2Fusers&state=RANDOM_STATE
```

Periksa setiap callback. Jika `state` atau `iss` tidak ada atau tidak cocok, hentikan proses. Alihkan ke halaman error agar kode tidak tertinggal di bilah alamat. Untuk memastikan bahwa callback menjawab permintaan Anda, lakukan pemeriksaan berikut secara berurutan:

1. **Periksa `state`.** Nilainya harus cocok dengan nilai yang Anda simpan di Langkah 1. Baca nilai tersebut dari sesi browser ini sendiri. Jika Anda mencarinya berdasarkan `state` dari callback, tautan yang diteruskan dapat membuat pengguna Anda masuk sebagai orang lain.
2. **Periksa `iss`.** Ini menyebutkan penerbit proses masuk. Setelah URL di-decode, nilainya harus persis `https://identity.anthropic.com/users`, meskipun pengalihan berasal dari `auth.claude.com`.
3. **Periksa `error`.** Jika ada, hentikan proses dan beri tahu pengguna Anda bahwa proses masuk tidak selesai. Jangan berasumsi bahwa mereka menolak, karena Anda juga mendapatkan `access_denied` ketika mereka [tidak dapat menyetujui permintaan](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#errors).

Jika pemeriksaan lolos dan terdapat `code`, segera lakukan Langkah 3: kode tersebut hanya sekali pakai dan kedaluwarsa setelah 5 menit.

## Langkah 3: Tukarkan kode dengan ID token

Kirim kode, code verifier, dan client assertion Anda ke “token endpoint” (endpoint token), `https://auth.claude.com/v1/oauth/token`. ID token tidak pernah melewati browser.

Library autentikasi mungkin melewatkan pemeriksaan keamanan jika Anda mengganti permintaan token-nya dengan permintaan ini. Pertama, lihat [Jika Anda menggunakan library autentikasi](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#authentication-library).

Contoh ini menggunakan parameter query callback dan nilai yang Anda simpan di Langkah 1:

<CodeGroup exclude="shell:CLI">
  ```bash cURL
  # Kirim ini hanya setelah Anda memeriksa state, iss, dan error pada callback
  curl https://auth.claude.com/v1/oauth/token \
    -H "content-type: application/json" \
    -d @- <<'JSON'
  {
    "grant_type": "authorization_code",
    "code": "AUTH_CODE",
    "code_verifier": "ORIGINAL_CODE_VERIFIER",
    "redirect_uri": "https://app.example.com/claude/callback",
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
  def handle_callback(stored: dict, params: dict) -> str:
      if not secrets.compare_digest(
          params.get("state", "").encode(), stored["state"].encode()
      ):
          raise ValueError("state does not match")  # redirect to your error page
      if params.get("iss") != "https://identity.anthropic.com/users":
          raise ValueError("iss does not match")  # redirect to your error page
      if "error" in params:  # for example access_denied
          raise PermissionError(params["error"])
      code = params["code"]  # single-use, expires after 5 minutes
      response = httpx.post(
          f"{AUTH}/v1/oauth/token",
          json={
              "grant_type": "authorization_code",
              "code": code,
              "code_verifier": stored["code_verifier"],
              "redirect_uri": REDIRECT_URI,
              "client_id": CLIENT_ID,
              "client_assertion_type": JWT_BEARER,
              "client_assertion": client_assertion(),
          },
      )
      response.raise_for_status()
      # Validasi ID token sebelum Anda menggunakan klaimnya
      return response.json()["id_token"]
  ```

  ```typescript TypeScript
  async function handleCallback(
    stored: { state: string; codeVerifier: string },
    params: URLSearchParams
  ) {
    const received = new TextEncoder().encode(params.get("state") ?? "");
    const expected = new TextEncoder().encode(stored.state);
    if (
      !stored.state ||
      received.length !== expected.length ||
      !timingSafeEqual(received, expected)
    ) {
      throw new Error("state does not match"); // redirect to your error page
    }
    if (params.get("iss") !== "https://identity.anthropic.com/users") {
      throw new Error("iss does not match"); // redirect to your error page
    }
    if (params.has("error")) {
      throw new Error(`Sign-in failed: ${params.get("error")}`); // for example access_denied
    }
    const code = params.get("code"); // single-use, expires after 5 minutes
    if (!code) {
      throw new Error("code is missing");
    }

    const response = await postJson("/v1/oauth/token", {
      grant_type: "authorization_code",
      code,
      code_verifier: stored.codeVerifier,
      redirect_uri: REDIRECT_URI,
      client_id: CLIENT_ID,
      client_assertion_type: JWT_BEARER,
      client_assertion: await clientAssertion()
    });
    // Validasi token ID sebelum Anda menggunakan klaimnya
    return response.id_token as string;
  }
  ```

  ```csharp C#
  async Task<string> HandleCallback(
      Dictionary<string, string> stored,
      Dictionary<string, string> parameters
  )
  {
      var received = Encoding.UTF8.GetBytes(parameters.GetValueOrDefault("state", ""));
      if (!CryptographicOperations.FixedTimeEquals(received, Encoding.UTF8.GetBytes(stored["state"])))
      {
          // Alihkan ke halaman error Anda
          throw new InvalidOperationException("state does not match");
      }
      if (parameters.GetValueOrDefault("iss") != "https://identity.anthropic.com/users")
      {
          // Alihkan ke halaman error Anda
          throw new InvalidOperationException("iss does not match");
      }
      if (parameters.TryGetValue("error", out var error)) // for example access_denied
      {
          throw new InvalidOperationException($"Sign-in failed: {error}");
      }

      var response = await PostJson(
          "/v1/oauth/token",
          new()
          {
              ["grant_type"] = "authorization_code",
              ["code"] = parameters["code"], // single-use, expires after 5 minutes
              ["code_verifier"] = stored["code_verifier"],
              ["redirect_uri"] = RedirectUri,
              ["client_id"] = ClientId,
              ["client_assertion_type"] = JwtBearer,
              ["client_assertion"] = await ClientAssertion(),
          }
      );
      // Validasi ID token sebelum Anda menggunakan klaimnya
      return response.GetProperty("id_token").GetString()!;
  }
  ```

  ```go Go
  func handleCallback(stored signIn, params url.Values) (string, error) {
  	received := []byte(params.Get("state"))
  	if stored.State == "" || subtle.ConstantTimeCompare(received, []byte(stored.State)) != 1 {
  		return "", errors.New("state does not match") // redirect to your error page
  	}
  	if params.Get("iss") != "https://identity.anthropic.com/users" {
  		return "", errors.New("iss does not match") // redirect to your error page
  	}
  	if params.Has("error") { // for example access_denied
  		return "", fmt.Errorf("sign-in failed: %s", params.Get("error"))
  	}
  	code := params.Get("code") // single-use, expires after 5 minutes
  	if code == "" {
  		return "", errors.New("code is missing")
  	}
  	assertion, err := clientAssertion()
  	if err != nil {
  		return "", err
  	}

  	var result struct {
  		IDToken string `json:"id_token"`
  	}
  	err = postJSON("/v1/oauth/token", map[string]string{
  		"grant_type":            "authorization_code",
  		"code":                  code,
  		"code_verifier":         stored.CodeVerifier,
  		"redirect_uri":          redirectURI,
  		"client_id":             clientID,
  		"client_assertion_type": jwtBearer,
  		"client_assertion":      assertion,
  	}, &result)
  	// Validasi token ID sebelum Anda menggunakan klaim-klaimnya
  	return result.IDToken, err
  }
  ```

  ```java Java
  String handleCallback(Map<String, String> stored, Map<String, String> params) throws Exception {
      var received = params.getOrDefault("state", "").getBytes(StandardCharsets.UTF_8);
      if (!MessageDigest.isEqual(received, stored.get("state").getBytes(StandardCharsets.UTF_8))) {
          throw new IllegalStateException("state does not match"); // redirect to your error page
      }
      if (!"https://identity.anthropic.com/users".equals(params.get("iss"))) {
          throw new IllegalStateException("iss does not match"); // redirect to your error page
      }
      if (params.containsKey("error")) { // for example access_denied
          throw new IllegalStateException("Sign-in failed: " + params.get("error"));
      }

      var response = postJson("/v1/oauth/token", Map.of(
          "grant_type", "authorization_code",
          "code", params.get("code"), // single-use, expires after 5 minutes
          "code_verifier", stored.get("code_verifier"),
          "redirect_uri", REDIRECT_URI,
          "client_id", CLIENT_ID,
          "client_assertion_type", JWT_BEARER,
          "client_assertion", clientAssertion()));
      // Validasi token ID sebelum Anda menggunakan klaimnya
      return response.get("id_token").asText();
  }
  ```

  ```php PHP
  /**
   * @param array<string, string> $stored
   * @param array<string, mixed> $params
   */
  function handleCallback(array $stored, array $params): string
  {
      $state = $params['state'] ?? null;
      if (!is_string($state) || !hash_equals($stored['state'], $state)) {
          throw new \RuntimeException('state does not match'); // redirect to your error page
      }
      if (($params['iss'] ?? null) !== 'https://identity.anthropic.com/users') {
          throw new \RuntimeException('iss does not match'); // redirect to your error page
      }
      if (isset($params['error'])) { // for example access_denied
          throw new \RuntimeException('Sign-in failed: ' . json_encode($params['error']));
      }
      $code = $params['code'] ?? null; // single-use, expires after 5 minutes
      if (!is_string($code)) {
          throw new \RuntimeException('code is missing');
      }

      /** @var array{id_token: string} $response */
      $response = postJson('/v1/oauth/token', [
          'grant_type' => 'authorization_code',
          'code' => $code,
          'code_verifier' => $stored['code_verifier'],
          'redirect_uri' => REDIRECT_URI,
          'client_id' => CLIENT_ID,
          'client_assertion_type' => JWT_BEARER,
          'client_assertion' => clientAssertion(),
      ]);

      // Validasi token ID sebelum Anda menggunakan claim-nya
      return $response['id_token'];
  }
  ```

  ```ruby Ruby
  def handle_callback(stored, params)
    unless OpenSSL.secure_compare(params["state"].to_s, stored.fetch("state"))
      raise "state does not match" # redirect to your error page
    end
    unless params["iss"] == "https://identity.anthropic.com/users"
      raise "iss does not match" # redirect to your error page
    end
    raise "Sign-in failed: #{params["error"]}" if params.key?("error") # for example access_denied

    response = post_json("/v1/oauth/token", {
      grant_type: "authorization_code",
      code: params.fetch("code"), # single-use, expires after 5 minutes
      code_verifier: stored.fetch("code_verifier"),
      redirect_uri: REDIRECT_URI,
      client_id: CLIENT_ID,
      client_assertion_type: JWT_BEARER,
      client_assertion:
    })
    # Validasi ID token sebelum Anda menggunakan klaimnya
    response.fetch("id_token")
  end
  ```
</CodeGroup>

Respons berisi ID token. Proses masuk tidak memerlukan `access_token`:

```json
{
  "access_token": "EXAMPLE_ACCESS_TOKEN",
  "token_type": "Bearer",
  "expires_in": 3600,
  "id_token": "EXAMPLE_ID_TOKEN",
  "scope": "openid email"
}
```

## Langkah 4: Validasi ID token

ID token adalah JWT: sekumpulan fakta tentang pengguna Anda, yang disebut “claims” (klaim), yang ditandatangani oleh Anthropic. Contoh-contoh tidak mencakup langkah ini. Gunakan library JWT untuk memverifikasi tanda tangan, dan berikan dua hal kepadanya:

* **Kunci:** Kunci publik Anthropic berada di `jwks_uri` dalam [dokumen discovery](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#discovery-document-values).
* **Algoritma penandatanganan:** Izinkan hanya algoritma yang digunakan aplikasi Anda, bukan setiap algoritma dalam dokumen discovery. Algoritma tersebut adalah ES256 kecuali Anda telah mengalihkan aplikasi Anda ke RS256.

Kemudian, tolak ID token kecuali semua hal berikut benar:

* `iss` adalah `https://identity.anthropic.com/users`.
* `aud` adalah client ID Anda.
* `exp` berada di masa depan.
* `nonce` cocok dengan nilai yang Anda simpan di Langkah 1.

Sebagian besar library JWT memeriksa tanda tangan dan `exp`. Banyak yang memeriksa `iss` dan `aud` hanya ketika Anda memberikan nilai yang diharapkan, jadi berikan nilai tersebut. Bandingkan `nonce` sendiri. Untuk setiap klaim, lihat [Klaim ID token](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#id-token-claims).

Jika library Anda menolak algoritma tersebut atau Anda tidak menggunakan library, lihat [Verifikasi tanda tangan ID token](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures).

## Langkah 5: Buat atau tautkan akun pengguna Anda

Cari akun pengguna Anda berdasarkan klaim `sub` dari ID token, bukan alamat email. `sub` tetap sama setiap kali seseorang masuk ke satu aplikasi OAuth. Setiap aplikasi menerima `sub` yang berbeda untuk orang yang sama, termasuk aplikasi pengujian dan produksi Anda sendiri.

Jika sebuah akun memiliki `sub` tersebut, mulai sesi Anda sendiri untuk pengguna Anda.

Jika `sub` tersebut baru, periksa apakah sudah ada akun dengan [alamat email yang sama](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#compare-email-addresses) agar pengguna Anda tidak mendapatkan akun kedua. Pemeriksaan ini memerlukan scope `email`. Kemudian, periksa [klaim `email_verified`](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#email-verified) dari ID token, yang bernilai `true` atau tidak ada:

* **Tidak ada akun dengan alamat tersebut:** [Tampilkan kebijakan privasi dan ketentuan Anda sendiri](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#sign-in-data). Kemudian, buat akun.
* **Ada akun dengan alamat tersebut, dan `email_verified` bernilai `true`:** Gunakan akun tersebut. Pengguna Anda tidak perlu login ke akun tersebut.
* **Ada akun dengan alamat tersebut, dan `email_verified` tidak ada:** Wajibkan pengguna Anda untuk login ke akun tersebut satu kali untuk membuktikan bahwa akun itu milik mereka, meskipun browser sudah login ke akun tersebut. Jika mereka login ke akun lain, jangan tautkan akun itu.

<Warning>
  Jangan menyimpan `sub` pada sebuah akun hanya karena browser sedang login ke akun tersebut. Pertama, lihat [Jika pengguna yang sudah login menambahkan Claude ke akun mereka](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#add-claude-to-an-account).
</Warning>

Simpan `sub` pada akun baru atau akun yang sudah ada. Kemudian, mulai sesi Anda sendiri untuk pengguna Anda.

### Bandingkan alamat email

Cari akun berdasarkan klaim `email` dari ID token, tanpa memperhatikan huruf besar/kecil. Database Anda mungkin juga mencocokkan alamat yang tidak sama, yang dapat membuat pengguna Anda masuk ke akun orang lain. Bandingkan setiap alamat yang dikembalikan dengan klaim tersebut di kode Anda:

1. Ubah menjadi huruf kecil hanya huruf A sampai Z di kedua alamat. Jangan gunakan fungsi huruf bawaan, yang mungkin juga mengubah huruf lain.
2. Periksa bahwa seluruh alamat identik. Jangan menghapus titik atau apa pun setelah `+`.

Jika alamatnya berbeda, akun tersebut tidak memiliki alamat pengguna Anda. Biarkan akun itu tidak berubah.

Jangan melakukan upsert berdasarkan alamat atau membiarkan library autentikasi menautkan akun berdasarkan alamat email kecuali library tersebut mengikuti setiap aturan dalam langkah ini.

## Rencanakan untuk kehilangan akses ke Claude

Berikan setiap akun cara lain untuk login. Beberapa orang di organisasi Claude Enterprise [tidak dapat masuk dengan Claude](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#errors), meskipun sebelumnya mereka mendaftar dengan cara tersebut.

Anthropic tidak memberi tahu aplikasi Anda ketika pengguna Anda menghapus akun Claude mereka. Setelah itu, mereka tidak dapat lagi masuk dengan Claude. Anda yang memutuskan apa yang dilakukan dengan akun mereka di produk Anda.

## Ikuti ketentuan untuk Sign-In Data

Berdasarkan Bagian 2 dari [Linked Identity Terms](https://www.anthropic.com/legal/linked-identity-terms), Anda harus memiliki kebijakan privasi yang mencakup Sign-In Data, seperti nama dan alamat email. Tampilkan kebijakan tersebut dan ketentuan Anda sendiri kepada pengguna Anda sebelum membuat akun untuk mereka. Anda harus menghapus Sign-In Data dalam 30 hari setelah akun mereka di layanan Anda ditutup atau atas permintaan mereka, kecuali hukum mengharuskan Anda menyimpannya.

## Kasus khusus

### Jika sebuah aplikasi menunggu hasil proses masuk

Jangan menerima callback di back end Anda lalu mengirimkan hasilnya ke aplikasi yang menunggu, misalnya dengan polling. `state` yang cocok tidak menunjukkan siapa yang menyetujui. Siapa pun dapat memulai proses masuk, mengirimkan tautannya ke orang lain, dan masuk sebagai orang tersebut setelah mereka menyetujui.

Sebagai gantinya, selesaikan proses masuk di perangkat yang memulainya:

1. Lakukan Langkah 1 di aplikasi. Buat dan simpan `state`, `nonce`, dan code verifier di sana, lalu buka URL otorisasi di browser. Untuk “confidential client” (klien rahasia), masukkan nilai-nilai tersebut ke URL karena aplikasi tidak menyimpan client assertion yang diperlukan oleh [pushed authorization request](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#pushed-authorization-request).
2. Terima callback di aplikasi, dan periksa `state` dan `iss` di sana.
3. Lakukan Langkah 3 hingga 5 di tempat yang diizinkan oleh jenis klien Anda.

Jenis aplikasi menentukan redirect URI:

* **Aplikasi desktop atau CLI:** Dapat menggunakan [redirect URI lokal](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#local-redirect-uris).
* **Aplikasi seluler:** Dapat menggunakan redirect URI HTTPS-nya sendiri yang membuka aplikasi. Jika URI tersebut justru terbuka di browser, minta server di URI tersebut membuang kode dan mengalihkan ke halaman error.

Jenis klien menentukan di mana Langkah 3 hingga 5 dijalankan:

* **Public client:** Lakukan di aplikasi.
* **Confidential client:** Kirim kode, code verifier, `nonce`, dan redirect URI ke back end Anda untuk langkah-langkah tersebut. Kembalikan sesi Anda di body respons, bukan sebagai cookie.

Jika aplikasi justru membuka halaman login Anda sendiri, halaman tersebut harus bertindak sebagai server OAuth aplikasi, seperti yang dijelaskan [RFC 8252](https://www.rfc-editor.org/rfc/rfc8252):

1. Aplikasi mengirimkan `state` dan code challenge-nya sendiri.
2. Halaman Anda memberikan kepada aplikasi hanya kode sekali pakai, dan hanya dengan mengalihkan ke URI terdaftar yang diterima aplikasi di perangkat. Cocokkan URI tersebut secara persis, kecuali untuk port URI lokal. Jika URI HTTPS justru terbuka di browser, minta servernya membuang kode dan mengalihkan ke halaman error.
3. Aplikasi memeriksa `state` saat kembali dan menukarkan kode dengan verifier-nya.

Aturan berikut berlaku untuk kedua rute:

* Jangan pernah membiarkan siapa pun menempelkan URL callback, atau kode dari callback, ke dalam aplikasi.
* Jika callback tidak dapat mencapai perangkat yang memulai proses masuk, seperti pada chatbot, jangan memulai proses masuk di sana.
* Jangan memulai proses masuk di halaman yang mengidentifikasi pengguna chatbot atau aplikasi dari sesuatu yang dapat diteruskan oleh seseorang. Contohnya adalah token di URL halaman dan kode dari chatbot atau aplikasi.
* Untuk CLI melalui SSH, minta pengguna meneruskan port redirect URI lokal.

### Jika pengguna yang sudah login menambahkan Claude ke akun mereka

Seseorang dapat menipu browser pengguna Anda agar login ke akun yang salah, misalnya dengan tautan masuk yang dikirim melalui email. Jika Anda kemudian menautkan Claude ke akun tersebut, proses masuk pengguna Anda selanjutnya akan masuk ke sana. Untuk memungkinkan pengguna yang sudah login menambahkan Claude sebagai cara login, ubah langkah-langkahnya sebagai berikut:

1. Mulai Langkah 1 dari formulir `POST`, bukan tautan biasa. Lindungi formulir tersebut dengan proteksi “cross-site request forgery” (pemalsuan permintaan lintas situs), atau CSRF, Anda. Gunakan token yang terikat pada sesi.
2. Tampilkan alamat email terverifikasi dari akun tersebut pada formulir agar pengguna melihat akun mana yang dimaksud. Jangan biarkan situs lain menampilkan formulir dalam frame.
3. Masukkan ID akun ke dalam formulir. Saat formulir tiba, lanjutkan hanya jika ID tersebut cocok dengan akun yang sedang login di sesi browser ini. Simpan ID akun sesi tersebut di server Anda bersama `state`, `nonce`, dan code verifier.
4. Alihkan dari formulir dengan status 302 atau 303 karena 307 meneruskan isi formulir. Jika Content Security Policy Anda memiliki direktif `form-action`, tambahkan `https://auth.claude.com` ke dalamnya.
5. Sebelum Langkah 3, periksa bahwa akun yang disimpan masih merupakan akun yang login di sesi browser ini. Jika tidak, atau jika tidak ada yang login, alihkan ke halaman error dan jangan tukarkan kode.
6. Di Langkah 5, lewati pencarian email dan simpan `sub` pada akun tersebut. Jika akun lain sudah memiliki `sub` tersebut, tampilkan error sebagai gantinya.
7. Setelah Anda menautkan akun atau menampilkan error, hapus nilai-nilai yang Anda simpan di butir 3 agar tidak ada yang dapat menggunakannya kembali.

### Jika Anda menggunakan library autentikasi

Jika Anda mengganti permintaan token library dengan permintaan Anda sendiri, library tersebut mungkin melewatkan pemeriksaan di Langkah 2 dan 4, termasuk tanda tangan. NextAuth.js v4 melakukannya. Dalam kasus tersebut, lakukan pemeriksaan sendiri. Sebelum Anda membiarkan library menautkan akun, lihat [Bandingkan alamat email](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-flow#compare-email-addresses).

### Jika Anda ingin menjaga nilai-nilai tetap di luar browser

Dengan “pushed authorization request” (permintaan otorisasi yang didorong), atau PAR, back end Anda mengirimkan nilai-nilai ke `auth.claude.com` bersama client assertion-nya dan menerima `request_uri` berumur pendek. Browser kemudian hanya membawa client ID Anda dan `request_uri`. [Public client](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#public-clients) menghilangkan client assertion.

<CodeGroup exclude="shell:CLI">
  ```bash cURL
  curl https://auth.claude.com/v1/oauth/par \
    -H "content-type: application/json" \
    -d @- <<'JSON'
  {
    "response_type": "code",
    "client_id": "clid_01ABcDeFgHiJkLmNoPqRsTuV",
    "redirect_uri": "https://app.example.com/claude/callback",
    "scope": "openid email",
    "state": "RANDOM_STATE",
    "nonce": "RANDOM_NONCE",
    "code_challenge": "BASE64URL_SHA256_OF_VERIFIER",
    "code_challenge_method": "S256",
    "client_assertion_type": "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
    "client_assertion": "YOUR_CLIENT_ASSERTION_JWT"
  }
  JSON
  ```

  <CodeGroupItem language="CLI">
    CLI `ant` tidak memiliki perintah untuk `auth.claude.com`. Kirim permintaan dengan cURL atau dalam bahasa aplikasi Anda.
  </CodeGroupItem>

  ```python Python
  def push_authorization_request() -> dict:
      state = secrets.token_urlsafe(32)
      nonce = secrets.token_urlsafe(32)
      code_verifier = secrets.token_urlsafe(64)
      code_challenge = create_s256_code_challenge(code_verifier)

      response = httpx.post(
          f"{AUTH}/v1/oauth/par",
          json={
              "response_type": "code",
              "client_id": CLIENT_ID,
              "redirect_uri": REDIRECT_URI,
              "scope": "openid email",
              "state": state,
              "nonce": nonce,
              "code_challenge": code_challenge,
              "code_challenge_method": "S256",
              "client_assertion_type": JWT_BEARER,
              "client_assertion": client_assertion(),
          },
      )
      response.raise_for_status()  # on an error, do not redirect the browser

      return {
          "state": state,
          "nonce": nonce,
          "code_verifier": code_verifier,
          "request_uri": response.json()["request_uri"],  # valid for 600 seconds
      }


  par = push_authorization_request()  # on each click, store it in the user's session
  ```

  ```typescript TypeScript
  // Panggil ini di setiap klik, dan simpan hasilnya di sesi pengguna.
  async function pushAuthorizationRequest() {
    const state = randomBytes(32).toString("base64url");
    const nonce = randomBytes(32).toString("base64url");
    const codeVerifier = randomBytes(64).toString("base64url");

    // Jika terjadi error, jangan alihkan browser
    const response = await postJson("/v1/oauth/par", {
      response_type: "code",
      client_id: CLIENT_ID,
      redirect_uri: REDIRECT_URI,
      scope: "openid email",
      state,
      nonce,
      code_challenge: createHash("sha256").update(codeVerifier).digest("base64url"),
      code_challenge_method: "S256",
      client_assertion_type: JWT_BEARER,
      client_assertion: await clientAssertion()
    });

    // URI permintaan berlaku selama 600 detik
    return { state, nonce, codeVerifier, requestUri: response.request_uri as string };
  }
  ```

  ```csharp C#
  // Panggil ini di setiap klik, dan simpan hasilnya di sesi pengguna.
  async Task<Dictionary<string, string>> PushAuthorizationRequest()
  {
      var state = RandomValue(32);
      var nonce = RandomValue(32);
      var codeVerifier = RandomValue(64);

      // Jika terjadi error, jangan alihkan browser
      var response = await PostJson(
          "/v1/oauth/par",
          new()
          {
              ["response_type"] = "code",
              ["client_id"] = ClientId,
              ["redirect_uri"] = RedirectUri,
              ["scope"] = "openid email",
              ["state"] = state,
              ["nonce"] = nonce,
              ["code_challenge"] = CodeChallenge(codeVerifier),
              ["code_challenge_method"] = "S256",
              ["client_assertion_type"] = JwtBearer,
              ["client_assertion"] = await ClientAssertion(),
          }
      );

      return new()
      {
          ["state"] = state,
          ["nonce"] = nonce,
          ["code_verifier"] = codeVerifier,
          ["request_uri"] = response.GetProperty("request_uri").GetString()!, // valid for 600 seconds
      };
  }
  ```

  ```go Go
  // Panggil ini di setiap klik, lalu simpan hasilnya di sesi pengguna.
  func pushAuthorizationRequest() (signIn, error) {
  	state := rand.Text()
  	nonce := rand.Text()
  	codeVerifier := rand.Text() + rand.Text() // PKCE needs at least 43 characters
  	assertion, err := clientAssertion()
  	if err != nil {
  		return signIn{}, err
  	}

  	var result struct {
  		RequestURI string `json:"request_uri"` // valid for 600 seconds
  	}
  	err = postJSON("/v1/oauth/par", map[string]string{
  		"response_type":         "code",
  		"client_id":             clientID,
  		"redirect_uri":          redirectURI,
  		"scope":                 "openid email",
  		"state":                 state,
  		"nonce":                 nonce,
  		"code_challenge":        codeChallenge(codeVerifier),
  		"code_challenge_method": "S256",
  		"client_assertion_type": jwtBearer,
  		"client_assertion":      assertion,
  	}, &result)
  	if err != nil {
  		return signIn{}, err // do not redirect the browser
  	}

  	return signIn{
  		State:        state,
  		Nonce:        nonce,
  		CodeVerifier: codeVerifier,
  		RequestURI:   result.RequestURI,
  	}, nil
  }
  ```

  ```java Java
  // Panggil ini pada setiap klik, dan simpan hasilnya di sesi pengguna.
  Map<String, String> pushAuthorizationRequest() throws Exception {
      var state = randomValue(32);
      var nonce = randomValue(32);
      var codeVerifier = randomValue(64);

      // Jika terjadi error, jangan alihkan browser
      var response = postJson("/v1/oauth/par", Map.of(
          "response_type", "code",
          "client_id", CLIENT_ID,
          "redirect_uri", REDIRECT_URI,
          "scope", "openid email",
          "state", state,
          "nonce", nonce,
          "code_challenge", codeChallenge(codeVerifier),
          "code_challenge_method", "S256",
          "client_assertion_type", JWT_BEARER,
          "client_assertion", clientAssertion()));

      return Map.of(
          "state", state,
          "nonce", nonce,
          "code_verifier", codeVerifier,
          "request_uri", response.get("request_uri").asText()); // valid for 600 seconds
  }
  ```

  ```php PHP
  /**
   * Call this on each click, and store the result in the user's session.
   *
   * @return array<string, string>
   */
  function pushAuthorizationRequest(): array
  {
      $state = base64Url(random_bytes(32));
      $nonce = base64Url(random_bytes(32));
      $codeVerifier = base64Url(random_bytes(64));

      // Jika terjadi error, jangan alihkan browser
      /** @var array{request_uri: string} $response */
      $response = postJson('/v1/oauth/par', [
          'response_type' => 'code',
          'client_id' => CLIENT_ID,
          'redirect_uri' => REDIRECT_URI,
          'scope' => 'openid email',
          'state' => $state,
          'nonce' => $nonce,
          'code_challenge' => base64Url(hash('sha256', $codeVerifier, binary: true)),
          'code_challenge_method' => 'S256',
          'client_assertion_type' => JWT_BEARER,
          'client_assertion' => clientAssertion(),
      ]);

      return [
          'state' => $state,
          'nonce' => $nonce,
          'code_verifier' => $codeVerifier,
          'request_uri' => $response['request_uri'], // valid for 600 seconds
      ];
  }
  ```

  ```ruby Ruby
  # Panggil ini pada setiap klik, dan simpan hasilnya di sesi pengguna.
  def push_authorization_request
    state = SecureRandom.urlsafe_base64(32)
    nonce = SecureRandom.urlsafe_base64(32)
    code_verifier = SecureRandom.urlsafe_base64(64)

    # Jika terjadi error, jangan alihkan browser
    response = post_json("/v1/oauth/par", {
      response_type: "code",
      client_id: CLIENT_ID,
      redirect_uri: REDIRECT_URI,
      scope: "openid email",
      state:,
      nonce:,
      code_challenge: code_challenge(code_verifier),
      code_challenge_method: "S256",
      client_assertion_type: JWT_BEARER,
      client_assertion:
    })

    # URI permintaan berlaku selama 600 detik
    {
      "state" => state,
      "nonce" => nonce,
      "code_verifier" => code_verifier,
      "request_uri" => response.fetch("request_uri")
    }
  end
  ```
</CodeGroup>

`auth.claude.com` merespons dengan HTTP 201:

```json
{
  "request_uri": "urn:ietf:params:oauth:request_uri:EXAMPLE",
  "expires_in": 600
}
```

Alihkan browser dengan client ID dan `request_uri`:

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    Bangun URL ini dengan kode aplikasi Anda.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Bangun URL ini dengan kode aplikasi Anda.
  </CodeGroupItem>

  ```python Python
  def authorize_url(par: dict) -> str:
      query = urlencode({"client_id": CLIENT_ID, "request_uri": par["request_uri"]})
      return f"{AUTH}/oauth/authorize?{query}"


  redirect_to = authorize_url(par)  # answer the click with a 302 to this URL
  ```

  ```typescript TypeScript
  // Tanggapi klik dengan 302 ke URL ini
  function authorizeUrl(par: { requestUri: string }) {
    const query = new URLSearchParams({ client_id: CLIENT_ID, request_uri: par.requestUri });
    return `${AUTH}/oauth/authorize?${query}`;
  }
  ```

  ```csharp C#
  // Tanggapi klik dengan 302 ke URL ini
  string AuthorizeUrl(Dictionary<string, string> par) =>
      AuthorizeEndpoint(new() { ["client_id"] = ClientId, ["request_uri"] = par["request_uri"] });
  ```

  ```go Go
  // Tanggapi klik dengan 302 ke URL ini
  func authorizeURL(par signIn) string {
  	query := url.Values{"client_id": {clientID}, "request_uri": {par.RequestURI}}
  	return auth + "/oauth/authorize?" + query.Encode()
  }
  ```

  ```java Java
  // Tanggapi klik dengan 302 ke URL ini
  String authorizeUrl(Map<String, String> par) {
      return authorizeEndpoint(Map.of("client_id", CLIENT_ID, "request_uri", par.get("request_uri")));
  }
  ```

  ```php PHP
  /**
   * Answer the click with a 302 to this URL.
   *
   * @param array<string, string> $par
   */
  function authorizeUrl(array $par): string
  {
      $query = http_build_query(['client_id' => CLIENT_ID, 'request_uri' => $par['request_uri']]);

      return AUTH . "/oauth/authorize?{$query}";
  }
  ```

  ```ruby Ruby
  # Tanggapi klik dengan 302 ke URL ini
  def authorize_url(par)
    query = URI.encode_www_form(client_id: CLIENT_ID, request_uri: par.fetch("request_uri"))
    "#{AUTH}/oauth/authorize?#{query}"
  end
  ```
</CodeGroup>

Langkah 2 hingga 4 menggunakan `state`, `nonce`, dan code verifier yang Anda simpan.

### Jika Anda memerlukan refresh token

Refresh memberi aplikasi Anda ID token baru tanpa mengarahkan pengguna kembali ke Claude. Untuk mendapatkan refresh token, ikuti langkah-langkah berikut:

1. Di tab **Permissions** aplikasi, aktifkan **Offline access**.
2. Di Langkah 1, tambahkan `offline_access` ke `scope`. Halaman persetujuan kemudian meminta pengguna untuk mengizinkan aplikasi Anda mempertahankan akses ini tanpa masuk lagi.
3. Di Langkah 3, pertahankan `refresh_token` yang ditambahkan oleh respons. Di Langkah 5, simpan token tersebut bersama `sub` pengguna, menggantikan token sebelumnya.

Untuk menggunakannya, lihat [Aturan refresh](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#refresh-rules) dan [ID token dari refresh](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#id-tokens-from-a-refresh). Token tersebut merupakan bagian dari [koneksi masuk](https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-connections), yang dapat diakhiri oleh Anda atau pengguna.

## Langkah selanjutnya

<CardGroup cols={2}>
  <Card title="Siapkan dan publikasikan aplikasi masuk Anda" icon="rocket" href="https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-with-claude-setup#manage-test-users">
    Tambahkan pengguna uji, lalu publikasikan aplikasi agar setiap pengguna Claude dapat masuk
  </Card>

  <Card title="Izinkan orang mendaftar dari konektor Anda" icon="link" href="https://platform.claude.com/docs/id/manage-claude/oauth-apps/sign-in-from-your-connector">
    Jalankan langkah-langkah ini di server otorisasi konektor Anda
  </Card>
</CardGroup>
