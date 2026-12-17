---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/overview
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: f03cf32aeab6e2f0971ae06f2fdc92ad167d3d9cdeef2ac141755065c44069a1
---

---
title: Tunnel MCP
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/overview
description: Gunakan server MCP di dalam jaringan privat Anda dengan Claude Platform atau Claude Enterprise.
---

Bagaimana jika Anda ingin Claude menelusuri basis pengetahuan internal, tetapi server [Model Context Protocol (MCP)](https://modelcontextprotocol.io)-nya bersifat privat? Tunnel MCP memberi Claude jalur ke server tersebut. Koneksi tunnel dimulai dari dalam jaringan Anda, sehingga firewall Anda tidak memerlukan aturan masuk.

## Kapan menggunakan tunnel MCP

Gunakan tunnel MCP ketika Anda:

* Membutuhkan Claude untuk menggunakan server MCP yang tidak dapat memiliki endpoint publik
* Tidak dapat mengizinkan lalu lintas masuk dari [alamat IP](https://platform.claude.com/docs/id/api/ip-addresses) Anthropic

Jika server sudah dapat dijangkau dari internet, hubungkan langsung ke server tersebut. Gunakan [konektor MCP Messages API](https://platform.claude.com/docs/id/agents-and-tools/mcp-connector), [konektor MCP Claude Managed Agents](https://platform.claude.com/docs/id/managed-agents/mcp-connector), atau [konektor kustom di claude.ai](https://claude.com/docs/connectors/custom/add-unlisted#add-a-connector-by-url).

## Pilih Claude Platform atau Claude Enterprise

Pilih produk tempat Anda ingin menggunakan server. Untuk menggunakan server di keduanya, dapatkan akses dan siapkan tunnel untuk masing-masing.

Tunnel MCP tersedia di Claude Enterprise. Di Claude Platform, tunnel MCP berada dalam pratinjau riset.

<CardGroup cols={2}>
  <Card title="Claude Platform" icon="code" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-platform/overview">
    Untuk aplikasi dan agen yang Anda bangun dengan Messages API atau Managed Agents. Minta akses ke pratinjau riset.
  </Card>

  <Card title="Claude Enterprise" icon="building" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview">
    Untuk anggota organisasi Anda yang bekerja di claude.ai. Minta akses kepada tim akun Anthropic Anda.
  </Card>
</CardGroup>
