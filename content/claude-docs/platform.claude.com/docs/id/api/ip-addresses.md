---
source: platform
url: https://platform.claude.com/docs/id/api/ip-addresses
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: 77a6fe7ffbaaf3b4a75bccbde5ed72760950a495eadded93e3c267bc081d7d03
---

---
title: Alamat IP
url: https://platform.claude.com/docs/id/api/ip-addresses
description: Layanan Anthropic menggunakan alamat IP tetap untuk koneksi keluar dan masuk. Alamat-alamat ini tidak berubah tanpa pemberitahuan. Sebagian lalu lintas menggunakan alamat lain.
---

Halaman ini mengelompokkan alamat IP Anthropic berdasarkan arah lalu lintas, dari sudut pandang Anthropic:

* **[Alamat IP keluar](https://platform.claude.com/docs/id/api/ip-addresses#outbound-ip-addresses):** Anthropic terhubung ke sistem Anda, seperti server MCP, dari alamat-alamat ini.
* **[Alamat IP masuk](https://platform.claude.com/docs/id/api/ip-addresses#inbound-ip-addresses):** Jaringan Anda terhubung ke alamat-alamat ini untuk menjangkau Claude API, Claude Console, dan claude.ai (termasuk paket Team dan Enterprise).

Jika Anda menggunakan Claude Models on Google Cloud (Anthropic managed) atau Claude Platform on AWS, permintaan API Anda dikirim ke endpoint penyedia cloud. Lihat [Platform cloud](https://platform.claude.com/docs/id/api/ip-addresses#cloud-platforms).

Halaman ini juga mencantumkan [alamat keluar yang sudah tidak digunakan](https://platform.claude.com/docs/id/api/ip-addresses#phased-out-ip-addresses) yang perlu dihapus dari firewall atau allowlist IP Anda.

## Alamat IP keluar

Anthropic mengirim permintaan ke sistem Anda dari alamat IP tetap ini (misalnya, panggilan alat ke server MCP Anda). Bagi jaringan Anda, permintaan ini merupakan lalu lintas masuk. Izinkan alamat-alamat ini hanya jika firewall atau allowlist IP Anda membatasi koneksi dari layanan Anthropic, seperti konektor MCP. Jika tidak, Anda tidak perlu mengubah apa pun.

Untuk mengizinkan koneksi dari jaringan Anda ke Claude API, Claude Console, atau claude.ai, lihat [Alamat IP masuk](https://platform.claude.com/docs/id/api/ip-addresses#inbound-ip-addresses) sebagai gantinya.

Semua pelanggan Anthropic menggunakan alamat keluar yang sama ini. Permintaan dari alamat-alamat ini menunjukkan bahwa permintaan tersebut datang melalui Anthropic, bukan pelanggan mana yang mengirimnya, jadi jangan gunakan alamat-alamat ini sebagai satu-satunya kontrol akses Anda.

Di Claude Platform on AWS, [pengiriman trace OpenTelemetry](https://platform.claude.com/docs/id/manage-claude/opentelemetry/api#delivery-and-health) berasal dari alamat lain, yang dapat berubah.

### IPv4

```text wrap
160.79.104.0/21
153.61.208.0/20
```

Jangan mengidentifikasi permintaan ini berdasarkan TLS fingerprint-nya, seperti JA3 atau JA4. Pembaruan perangkat lunak di pihak Anthropic dapat mengubah fingerprint tersebut kapan saja.

### Lalu lintas mana yang menggunakan rentang mana

`160.79.104.0/21` membawa campuran lalu lintas. `153.61.208.0/20` berisi dua rentang yang lebih kecil, `153.61.208.0/21` dan `153.61.216.0/21`. Aturan untuk `/20` mencakup keduanya. Aturan untuk `160.79.104.0/21` saja tidak mencakup rentang-rentang tersebut.

Setiap jenis lalu lintas dapat berasal dari rentang mana pun yang tercantum untuknya.

* **Dari `160.79.104.0/21` atau `153.61.216.0/21`:**

  * Host Git
  * Konektor
  * Webhook
  * Inference hooks
  * Layanan kunci enkripsi
  * Federasi identitas
  * Pengiriman trace OpenTelemetry
  * Layanan terhubung Claude Tag

* **Unduhan file:** `160.79.104.0/21` atau `153.61.208.0/21`.

Daftar ini tidak mencakup setiap jenis lalu lintas.

Browser Claude yang di-host menggunakan alamat yang tercantum di bawah `Claude-Agent` di [claude.com/.well-known/sail](https://claude.com/.well-known/sail), yang dapat berubah seiring waktu. Untuk detailnya, lihat [bagaimana browser yang di-host Anthropic mengidentifikasi dirinya](https://support.claude.com/en/articles/18234133-how-do-anthropic-hosted-browsers-identify-themselves-when-they-browse-the-web-on-a-user-s-behalf).

Di Claude Platform on AWS serta beberapa cloud dan region lainnya, sebagian panggilan berasal dari alamat yang tidak tercantum, yang dapat berubah.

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
