---
source: platform
url: https://platform.claude.com/docs/id/api/ip-addresses
fetched_at: 2026-12-12T02:15:17.858909Z
sha256: ba329fc155fb0a1bfdee90a107b511590c371fc77a32c924aa1ff44694fa05f1
---

---
title: Alamat IP
url: https://platform.claude.com/docs/id/api/ip-addresses
description: Layanan Anthropic menggunakan alamat IP tetap untuk koneksi keluar dan masuk. Alamat-alamat ini tidak berubah tanpa pemberitahuan.
---

Halaman ini mengelompokkan alamat IP Anthropic berdasarkan arah lalu lintas, dari sudut pandang Anthropic:

* **[Alamat IP keluar](https://platform.claude.com/docs/id/api/ip-addresses#outbound-ip-addresses):** Anthropic terhubung ke sistem Anda, seperti server MCP, dari alamat-alamat ini.
* **[Alamat IP masuk](https://platform.claude.com/docs/id/api/ip-addresses#inbound-ip-addresses):** Jaringan Anda terhubung ke alamat-alamat ini untuk menjangkau Claude API, Claude Console, dan claude.ai (termasuk paket Team dan Enterprise).

Jika Anda menggunakan Claude Models on Google Cloud (Anthropic managed) atau Claude Platform on AWS, permintaan API Anda dikirim ke endpoint penyedia cloud. Lihat [Platform cloud](https://platform.claude.com/docs/id/api/ip-addresses#cloud-platforms).

Halaman ini juga mencantumkan [alamat keluar yang sudah tidak digunakan](https://platform.claude.com/docs/id/api/ip-addresses#phased-out-ip-addresses) yang perlu dihapus dari firewall atau allowlist IP Anda.

## Alamat IP keluar

Anthropic mengirim permintaan ke sistem Anda dari alamat IP tetap ini (misalnya, panggilan alat ke server MCP Anda). Bagi jaringan Anda, permintaan ini merupakan lalu lintas masuk. Izinkan alamat-alamat ini hanya jika firewall atau allowlist IP Anda membatasi koneksi dari layanan Anthropic, seperti konektor MCP. Jika tidak, Anda tidak perlu mengubah apa pun.

Semua pelanggan Anthropic menggunakan alamat keluar yang sama ini. Permintaan dari alamat-alamat ini menunjukkan bahwa permintaan tersebut datang melalui Anthropic, bukan pelanggan mana yang mengirimnya, jadi jangan gunakan alamat-alamat ini sebagai satu-satunya kontrol akses Anda.

Di Claude Platform on AWS, [pengiriman trace OpenTelemetry](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api#delivery-and-health) berasal dari alamat lain, yang dapat berubah.

### IPv4

```text wrap
160.79.104.0/21
153.61.208.0/20
```

## Alamat IP masuk

Untuk menjangkau Claude API, Claude Console, dan claude.ai (termasuk paket Team dan Enterprise), jaringan Anda terhubung ke alamat IP ini. Jika jaringan Anda membatasi lalu lintas keluar, izinkan koneksi ke alamat-alamat ini.

Claude Console dan claude.ai juga memuat sumber daya dari host lain yang tidak tercakup oleh alamat-alamat ini. Misalnya, proses masuk memuat pemeriksaan browser dari hCaptcha dan dapat gagal jika pemeriksaan tersebut diblokir. Agar pemeriksaan dapat dimuat, izinkan juga `hcaptcha.com` dan `*.hcaptcha.com`.

Jika Anda menggunakan Claude Models on Google Cloud (Anthropic managed) atau Claude Platform on AWS, alamat-alamat ini tidak berlaku untuk permintaan API Anda. Lihat bagian [Platform cloud](https://platform.claude.com/docs/id/api/ip-addresses#cloud-platforms).

### IPv4

```text wrap
160.79.104.0/23
153.61.224.0/22
```

Rentang masuk 160.79.104.0/23 merupakan bagian dari rentang keluar 160.79.104.0/21. Hal ini memang disengaja, dan aturan firewall untuk satu arah tidak mencakup arah lainnya.

### IPv6

```text wrap
2607:6bc0::/48
```

## Platform cloud

Pada platform berikut, permintaan API Anda dikirim ke endpoint penyedia cloud, bukan ke alamat IP masuk Anthropic:

* **[Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws):** Endpoint (`aws-external-anthropic.{region}.api.aws`) di-resolve ke [rentang alamat IP AWS](https://docs.aws.amazon.com/vpc/latest/userguide/aws-ip-ranges.html). Ganti `{region}` dengan region AWS workspace Anda (lihat [Cakupan workspace](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#workspace-scoping)).
* **[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed):** Permintaan dikirim ke gateway Google Cloud di `claude.googleapis.com`, yang meneruskannya ke Anthropic.

## Alamat IP yang sudah tidak digunakan

Anthropic tidak lagi menggunakan alamat IP keluar berikut. Jika Anda telah memasukkannya ke dalam allowlist, hapus alamat-alamat tersebut dari aturan firewall atau allowlist IP Anda.

```text wrap
34.162.46.92/32
34.162.102.82/32
34.162.136.91/32
34.162.142.92/32
34.162.183.95/32
```
