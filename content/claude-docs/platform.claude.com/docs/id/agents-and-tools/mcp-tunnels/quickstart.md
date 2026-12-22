---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/quickstart
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: dc1e45dab776acf8d81e4ccf0aadec593f082c4c33279d810f0eef94a7670db7
---

---
title: Mulai cepat tunnel MCP untuk Claude Platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/quickstart
description: Hubungkan Claude ke server MCP privat menggunakan deployment Docker Compose lokal.
---

<Note>
  Tunnel MCP di Claude Platform sedang dalam pratinjau riset. [Minta akses](https://claude.com/form/mcp-tunnels) untuk mencobanya. Untuk Claude Enterprise, lihat [Tunnel MCP di Claude Enterprise](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview).
</Note>

Panduan mulai cepat ini membawa Anda mulai dari membuat tunnel hingga Claude memanggil server MCP privat melaluinya. Panduan ini menggunakan Docker Compose dengan penyediaan kredensial [manual](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/concepts#credential-provisioning), yang merupakan jalur terpendek untuk pengujian lokal. Untuk deployment produksi, lihat [Deploy dengan Helm](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/deploy-helm) atau [Deploy dengan Docker Compose](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/deploy-compose).

## Apa yang akan Anda bangun

Sebuah [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/concepts#components) dua kontainer ([proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/concepts#components) dan [cloudflared](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/concepts#components)) ditambah server MCP contoh yang berjalan di sampingnya. Ketika semuanya berjalan, server contoh dapat dijangkau dari Claude di `https://echo.<your-tunnel-domain>/mcp` meskipun tidak ada yang mendengarkan di port publik.

## Apa yang Anda butuhkan

* [Docker dan Docker Compose](https://docs.docker.com/get-docker/) pada mesin dengan akses internet keluar.
* Peran di [Claude Console](https://platform.claude.com/) yang dapat mengelola tunnel MCP. Lihat [prasyarat panduan Console](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/console#prerequisites).
* [OpenSSL](https://openssl-library.org/source/) 1.1.1 atau lebih baru. Sudah terpasang di macOS dan sebagian besar distribusi Linux. Di Windows, instal secara terpisah (biner `openssl` harus ada di `PATH` Anda).

<Steps>
  <Step title="Buat tunnel">
    Di Claude Console, buka halaman [Tunnel MCP](https://platform.claude.com/workspaces/default/resources/mcp-tunnels) (`platform.claude.com/workspaces/default/resources/mcp-tunnels`). Setiap tunnel dimiliki oleh satu workspace. Pilih workspace yang Anda inginkan di pemilih workspace pada sidebar. Klik **Terowongan baru** dan beri nama. Biarkan **Siapkan akses programatik** nonaktif; panduan mulai cepat ini menggunakan penyediaan kredensial manual.

    Setelah dibuat, buka tunnel tersebut. Salin dua nilai dari bagian **Koneksi**:

    * **Domain** (terlihat seperti `abcd1234.tunnel.anthropic.com`)
    * **Token** (klik ikon mata, lalu salin)
  </Step>

  <Step title="Siapkan direktori deployment">
    <Tabs>
      <Tab title="macOS / Linux">
        ```bash
        mkdir -p mcp-tunnel/{config,data}
        cd mcp-tunnel
        export TUNNEL_DOMAIN=YOUR_TUNNEL_DOMAIN_HERE   # from step 1
        export TUNNEL_TOKEN='eyJ...'            # from step 1
        ```
      </Tab>

      <Tab title="Windows (PowerShell)">
        ```powershell
        New-Item -ItemType Directory -Force -Path mcp-tunnel/config, mcp-tunnel/data | Out-Null
        Set-Location mcp-tunnel
        $env:TUNNEL_DOMAIN = "YOUR_TUNNEL_DOMAIN_HERE"   # from step 1
        $env:TUNNEL_TOKEN  = "eyJ..."             # from step 1
        ```
      </Tab>
    </Tabs>
  </Step>

  <Step title="Buat CA dan sertifikat server">
    Proxy mengakhiri [TLS dalam](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/concepts#components) menggunakan sertifikat yang ditandatangani oleh CA yang Anda kendalikan. Buat keduanya:

    <Tabs>
      <Tab title="macOS / Linux">
        ```bash
        openssl req -x509 -newkey rsa:2048 -nodes \
          -keyout data/ca.key -out data/ca.crt \
          -days 3650 -subj "/CN=mcp-tunnel-ca" \
          -addext "basicConstraints=critical,CA:TRUE" \
          -addext "keyUsage=critical,keyCertSign,cRLSign" \
          -addext "subjectKeyIdentifier=hash"

        cat > data/tls.ext <<EOF
        subjectAltName = DNS:${TUNNEL_DOMAIN},DNS:*.${TUNNEL_DOMAIN}
        authorityKeyIdentifier = keyid,issuer
        extendedKeyUsage = serverAuth
        EOF

        openssl req -newkey rsa:2048 -nodes \
          -keyout data/tls.key -out /tmp/server.csr \
          -subj "/CN=${TUNNEL_DOMAIN}"
        openssl x509 -req -in /tmp/server.csr \
          -CA data/ca.crt -CAkey data/ca.key -CAcreateserial \
          -out data/tls.crt -days 90 -extfile data/tls.ext

        chmod 644 data/tls.key
        ```
      </Tab>

      <Tab title="Windows (PowerShell)">
        ```powershell
        openssl req -x509 -newkey rsa:2048 -nodes `
          -keyout data/ca.key -out data/ca.crt `
          -days 3650 -subj "/CN=mcp-tunnel-ca" `
          -addext "basicConstraints=critical,CA:TRUE" `
          -addext "keyUsage=critical,keyCertSign,cRLSign" `
          -addext "subjectKeyIdentifier=hash"

        @"
        subjectAltName = DNS:$env:TUNNEL_DOMAIN,DNS:*.$env:TUNNEL_DOMAIN
        authorityKeyIdentifier = keyid,issuer
        extendedKeyUsage = serverAuth
        "@ | Set-Content -NoNewline -Encoding ascii -Path data/tls.ext

        openssl req -newkey rsa:2048 -nodes `
          -keyout data/tls.key -out data/server.csr `
          -subj "/CN=$env:TUNNEL_DOMAIN"
        openssl x509 -req -in data/server.csr `
          -CA data/ca.crt -CAkey data/ca.key -CAcreateserial `
          -out data/tls.crt -days 90 -extfile data/tls.ext
        ```
      </Tab>
    </Tabs>

    Kembali ke Console, di halaman detail tunnel, klik **Tambahkan sertifikat** dan unggah `data/ca.crt` (atau tempel isinya). Lencana **Perlu sertifikat** di samping nama tunnel akan hilang.
  </Step>

  <Step title="Tulis server MCP contoh">
    <Tabs>
      <Tab title="macOS / Linux">
        ```bash
        cat > hello_server.py <<'EOF'
        from mcp.server import MCPServer

        mcp = MCPServer("hello-server")


        @mcp.tool()
        def hello(name: str = "world") -> str:
            """Say hello to someone."""
            return f"Hello, {name}!"


        if __name__ == "__main__":
            mcp.run(transport="streamable-http", host="0.0.0.0", port=9000, stateless_http=True)
        EOF
        ```
      </Tab>

      <Tab title="Windows (PowerShell)">
        ```powershell
        @'
        from mcp.server import MCPServer

        mcp = MCPServer("hello-server")


        @mcp.tool()
        def hello(name: str = "world") -> str:
            """Say hello to someone."""
            return f"Hello, {name}!"


        if __name__ == "__main__":
            mcp.run(transport="streamable-http", host="0.0.0.0", port=9000, stateless_http=True)
        '@ | Set-Content -NoNewline -Encoding ascii -Path hello_server.py
        ```
      </Tab>
    </Tabs>
  </Step>

  <Step title="Tulis konfigurasi proxy dan file compose">
    <Tabs>
      <Tab title="macOS / Linux">
        ```bash
        cat > config/mcp-proxy.yaml <<EOF
        listen_addr: ":8080"
        tunnel_domain: ${TUNNEL_DOMAIN}
        tls:
          cert_file: /data/tls.crt
          key_file: /data/tls.key
        routes:
          echo: http://hello-mcp:9000
        EOF

        cat > docker-compose.yaml <<'EOF'
        services:
          mcp-proxy:
            image: us-docker.pkg.dev/anthropic-public-registry/images/mcp-proxy@sha256:d243d30642d39857a0579e465cb3b9bf3ae7c1141e83143bb6856777a31467a5
            volumes:
              - ./config/mcp-proxy.yaml:/etc/mcp-gateway/config.yaml:ro
              - ./data:/data:ro
            restart: unless-stopped

          cloudflared:
            image: cloudflare/cloudflared@sha256:0e56c13c7058fcef9c4f0e7d83372f82330548dbf8f8b366f3d8b506526d93b2
            command: tunnel --no-autoupdate run --url http://localhost:8080
            environment:
              - TUNNEL_TOKEN
            network_mode: "service:mcp-proxy"
            restart: unless-stopped

          hello-mcp:
            image: python:3.13-slim
            working_dir: /app
            volumes:
              - ./hello_server.py:/app/hello_server.py:ro
            command: sh -c "pip install --quiet mcp && python hello_server.py"
            restart: unless-stopped
        EOF
        ```
      </Tab>

      <Tab title="Windows (PowerShell)">
        ```powershell
        @"
        listen_addr: ":8080"
        tunnel_domain: $env:TUNNEL_DOMAIN
        tls:
          cert_file: /data/tls.crt
          key_file: /data/tls.key
        routes:
          echo: http://hello-mcp:9000
        "@ | Set-Content -NoNewline -Encoding ascii -Path config/mcp-proxy.yaml

        @'
        services:
          mcp-proxy:
            image: us-docker.pkg.dev/anthropic-public-registry/images/mcp-proxy@sha256:d243d30642d39857a0579e465cb3b9bf3ae7c1141e83143bb6856777a31467a5
            volumes:
              - ./config/mcp-proxy.yaml:/etc/mcp-gateway/config.yaml:ro
              - ./data:/data:ro
            restart: unless-stopped

          cloudflared:
            image: cloudflare/cloudflared@sha256:0e56c13c7058fcef9c4f0e7d83372f82330548dbf8f8b366f3d8b506526d93b2
            command: tunnel --no-autoupdate run --url http://localhost:8080
            environment:
              - TUNNEL_TOKEN
            network_mode: "service:mcp-proxy"
            restart: unless-stopped

          hello-mcp:
            image: python:3.13-slim
            working_dir: /app
            volumes:
              - ./hello_server.py:/app/hello_server.py:ro
            command: sh -c "pip install --quiet mcp && python hello_server.py"
            restart: unless-stopped
        '@ | Set-Content -NoNewline -Encoding ascii -Path docker-compose.yaml
        ```
      </Tab>
    </Tabs>
  </Step>

  <Step title="Jalankan">
    <Tabs>
      <Tab title="macOS / Linux">
        ```bash
        docker compose up -d
        docker compose logs mcp-proxy | grep "route configured"
        docker compose logs cloudflared | grep "Registered tunnel connection"
        ```
      </Tab>

      <Tab title="Windows (PowerShell)">
        ```powershell
        docker compose up -d
        docker compose logs mcp-proxy | Select-String "route configured"
        docker compose logs cloudflared | Select-String "Registered tunnel connection"
        ```
      </Tab>
    </Tabs>

    Anda akan melihat satu baris `route configured` untuk `echo` dan empat baris `Registered tunnel connection`. Kontainer membutuhkan beberapa detik untuk mulai; jalankan ulang perintah log jika hasilnya kosong.
  </Step>

  <Step title="Panggil dari Claude">
    Di Console, buka halaman [Sesi](https://platform.claude.com/sessions) (`platform.claude.com/sessions`) dan klik **Buat sesi**. Dari menu dropdown **Agen**, pilih **Buat agen baru**, beri nama agen, dan pertahankan model yang sudah terisi. Di bawah **Server MCP**, klik **Server MCP**, pilih tunnel Anda, dan atur **Subdomain** ke `echo` dan **Jalur** ke `mcp`. Server contoh tidak memerlukan autentikasi, jadi abaikan **Hubungkan** atau **Perlu brankas** pada kartu. Pilih sebuah environment. Jika ada peringatan bahwa environment tersebut memblokir server MCP, lihat [Menggunakan tunnel dalam agen](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/console#use-the-tunnel-in-an-agent). Klik **Buat sesi**, lalu tanyakan:

    > Use the hello tool to greet tunnel.

    Anda akan melihat pemanggilan alat diikuti oleh hasilnya.
  </Step>
</Steps>

## Langkah selanjutnya

Tunnel telah diverifikasi secara menyeluruh. Untuk mengganti dengan server MCP Anda sendiri, tambahkan ke `docker-compose.yaml` (atau jalankan di jaringan Docker yang sama), tambahkan rute untuknya di `config/mcp-proxy.yaml`, lalu mulai ulang proxy (`docker compose restart mcp-proxy`).

Untuk deployment produksi:

<CardGroup cols={2}>
  <Card title="Deploy dengan Docker Compose" icon="cube" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/deploy-compose">
    Deployment host tunggal yang diperkuat, dengan atau tanpa akses programatik.
  </Card>

  <Card title="Deploy dengan Helm" icon="stack" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/deploy-helm">
    Deployment Kubernetes dengan manajemen kredensial otomatis.
  </Card>
</CardGroup>
