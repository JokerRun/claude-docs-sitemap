---
source: platform
url: https://platform.claude.com/docs/id/api/ip-addresses
fetched_at: 2026-12-01T02:18:06.133953Z
sha256: 2b8d80ce2ad62e598c64efcc16897200a26a9042e0100c5f313f275085cabb88
---

---
title: Alamat IP
url: https://platform.claude.com/docs/id/api/ip-addresses
description: Layanan Anthropic menggunakan alamat IP tetap untuk koneksi masuk dan keluar. Anda dapat menggunakan alamat-alamat ini untuk mengonfigurasi aturan firewall Anda demi akses yang aman ke Claude API dan Claude Console. Alamat-alamat ini tidak akan berubah tanpa pemberitahuan.
---

## Alamat IP masuk

Ini adalah alamat IP tempat layanan Anthropic menerima koneksi masuk, seperti permintaan API Anda. Jika firewall Anda membatasi lalu lintas keluar, izinkan lalu lintas tersebut ke alamat-alamat ini.

Jika Anda menggunakan Claude Models on Google Cloud (Anthropic managed) atau Claude Platform on AWS, alamat-alamat ini tidak berlaku untuk permintaan API Anda. Lihat bagian [Platform cloud](https://platform.claude.com/docs/id/api/ip-addresses#cloud-platforms).

### IPv4

`160.79.104.0/23`

`153.61.224.0/22`

### IPv6

`2607:6bc0::/48`

## Alamat IP keluar

Ini adalah alamat IP stabil yang digunakan Anthropic untuk permintaan keluar (misalnya, saat melakukan panggilan alat MCP ke server eksternal).

### IPv4

`160.79.104.0/21`

`153.61.208.0/20`

### Alamat IP yang sudah tidak digunakan

Alamat IP berikut tidak lagi digunakan oleh Anthropic. Jika Anda sebelumnya telah memasukkan alamat-alamat ini ke dalam allowlist, hapus alamat-alamat tersebut dari aturan firewall Anda.

```text wrap
34.162.46.92/32
34.162.102.82/32
34.162.136.91/32
34.162.142.92/32
34.162.183.95/32
```

## Platform cloud

Pada platform berikut, permintaan API Anda dikirim ke endpoint penyedia cloud, bukan ke alamat IP masuk Anthropic:

* **[Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws):** Endpoint (`aws-external-anthropic.{region}.api.aws`) di-resolve ke [rentang alamat IP AWS](https://docs.aws.amazon.com/vpc/latest/userguide/aws-ip-ranges.html).
* **[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed):** Permintaan dikirim ke gateway Google Cloud di `claude.googleapis.com`, yang meneruskannya ke Anthropic.
