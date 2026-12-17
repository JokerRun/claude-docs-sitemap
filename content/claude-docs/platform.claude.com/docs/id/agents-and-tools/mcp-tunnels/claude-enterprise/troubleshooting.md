---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: c5fa93de86021b29bc7dad714643453c46e11fefc7f0f3e1095bbd0ba22ce4ac
---

---
title: Pemecahan masalah tunnel MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting
description: "Perbaiki masalah tunnel MCP: error token dan setup, klien tunnel yang tidak mau terhubung, rollout yang macet, kegagalan perutean dan sertifikat, serta error OAuth."
---

Temukan gejala Anda, atau cari pesan di [Error di claude.ai](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#claude-ai-errors), [Error setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-errors), [Error klien tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#tunnel-client-connection), atau [Error proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#routes-and-certificates). Seorang Pemilik (Pemilik atau Pemilik utama) membuka halaman tunnel dari [**Pengaturan organisasi > Tunnels**](https://claude.ai/admin-settings/tunnels) di claude.ai.

Untuk tunnel pratinjau riset di claude.ai (halamannya menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi)), petunjuk ini hanya berlaku pada rilis 3.0.0 atau yang lebih baru. Pada rilis sebelumnya, ikuti [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview) atau hubungi tim akun Anthropic Anda.

Kecuali jika suatu langkah menyatakan lain, aturan berikut berlaku:

* **Helm:** Perintah menggunakan `values.yaml` dan nama `mcp-tunnel`.
* **Docker Compose:** Perintah dijalankan di direktori deployment instalasi.
* **Instalasi dengan [nama instalasi lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name):** Gunakan nama tersebut sebagai pengganti `mcp-tunnel` di setiap langkah dan perintahnya, termasuk di halaman yang ditautkan.
* **Argo CD atau `kubectl apply` (termasuk Kustomize):** Ikuti petunjuk Helm jika alat Anda tidak memiliki petunjuknya sendiri.

## Penambahan konektor gagal, atau tidak ada alat yang muncul

Untuk menemukan di mana permintaan konektor berhenti, periksa setiap titik di jalurnya secara berurutan:

<Steps>
  <Step title="Tunnel stack terhubung">
    Periksa koneksi klien tunnel, titik pertama di [Temukan di mana permintaan gagal](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#find-where-a-request-failed). Status **Siap** di halaman tunnel tidak menunjukkannya.
  </Step>

  <Step title="Tunnel berada di organisasi konektor">
    Periksa bahwa organisasi ini mencantumkannya di bawah **Tunnels** (Tunnel).
  </Step>

  <Step title="Tunnel memiliki sertifikat">
    Selama halaman tunnel menampilkan **Memerlukan sertifikat**, Claude tidak mengirimkan permintaan apa pun ke tunnel.
  </Step>

  <Step title="Subdomain URL konektor cocok dengan rute di setiap instalasi">
    Di Docker Compose, subdomain tersebut juga harus berada di bawah `servers` dalam `config/tunnel-client.yaml`. Jika tidak cocok, koreksi URL atau [tambahkan rute](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/add-a-server#add-the-route). Permintaan untuk nama yang tidak dikenal tidak mencapai proxy.
  </Step>

  <Step title="URL konektor memiliki path yang benar">
    Periksa bahwa URL konektor menyertakan path server MCP Anda, seperti `/mcp`.
  </Step>
</Steps>

## Klien tunnel tidak pernah terhubung

Jalankan perintah `doctor` milik klien tunnel, dan perbaiki pemeriksaan yang gagal.

<Tabs>
  <Tab title="Helm">
    Ganti `<pod>` dengan pod yang tidak Ready. Jika statusnya bukan `Running`, ikuti [Rollout tidak selesai](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#a-rollout-does-not-finish).

    ```bash
    kubectl -n mcp-tunnel exec <pod> -c tunnel-client -- \
      /tunnel-client doctor --config /etc/tunnel-client/config/tunnel-client-config.yaml
    ```
  </Tab>

  <Tab title="Docker Compose">
    Jika container tidak berjalan, cari error dari `docker compose logs tunnel-client` di [Error klien tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#tunnel-client-connection).

    ```bash
    docker compose exec tunnel-client /tunnel-client doctor --config /etc/tunnel-client/config.yaml
    ```
  </Tab>
</Tabs>

Cocokkan hasilnya:

| Hasil | Perbaikan |
| ----- | ----- |
| DNS atau TCP gagal | Bandingkan aturan firewall Anda dengan [koneksi keluar](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#outbound-connections) milik stack. |
| TLS gagal | Jika forward proxy mengintersepsi TLS, gunakan perbaikan untuk [`certificate signed by unknown authority`](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-client-logs-certificate-signed-by-unknown-authority). Jika tidak, periksa firewall. |
| `local proxy` gagal | Cari error dari log proxy di [Error proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#routes-and-certificates). Di Docker Compose, periksa juga bahwa `proxy.url` dalam `config/tunnel-client.yaml` adalah `http://mcp-proxy:8080`. |
| Output atau log klien tunnel berisi pesan error | Cari pesan tersebut di [Error klien tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#tunnel-client-connection). |
| Setiap pemeriksaan lolos | Periksa apakah [tunnel mencapai kapasitas](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-is-at-capacity) atau log menampilkan [`exceeds limit 100`](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-client-logs-exceeds-limit-100), karena `doctor` lolos dalam kedua kasus tersebut. |

## Instalasi Helm gagal dengan error hook

Jangan hapus Secret `mcp-tunnel` atau namespace-nya, karena Secret tersebut dapat menyimpan otoritas sertifikat (CA) yang sudah ada di tunnel.

<Steps>
  <Step title="Koreksi error">
    Cari error dari `kubectl -n mcp-tunnel logs job/mcp-tunnel-setup` di [Error setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-errors), lalu koreksi. Jika pod milik Job tidak pernah dimulai, koreksi apa yang disebutkan oleh `kubectl -n mcp-tunnel describe pod <pod>`.
  </Step>

  <Step title="Coba lagi">
    [Jalankan setup lagi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-again), yang menjelaskan kapan harus menggunakan `helm uninstall`.
  </Step>
</Steps>

## Rollout tidak selesai

Di Helm, segera koreksi rollout yang macet, karena pod lama hanya melayani sampai pod tersebut dimulai ulang. Cocokkan status pod baru:

| Status | Perbaikan |
| ----- | ----- |
| `Init:Error` atau `Init:CrashLoopBackOff` | Jalankan `kubectl -n mcp-tunnel logs <pod> -c check`. Untuk error sertifikat, periksa penyebab [`tls handshake failed`](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#proxy-logs-tls-handshake-failed). Untuk error lainnya, koreksi nilai yang disebutkan, lalu [terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change). |
| `CreateContainerConfigError` | Periksa bahwa `tunnel.connectTokenSecret` menyebutkan Secret dengan kunci `connect-token`. |
| `Init:0/1` | Jika Secret sertifikat server atau salah satu kuncinya tidak ada, [jalankan setup lagi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-again) atau [buat ulang `tunnel-tls`](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup#set-up-the-certificates). |
| `Pending` | Periksa bahwa klaster memiliki ruang untuk pod yang ditambahkan oleh rollout. |
| `CrashLoopBackOff` | Jalankan `kubectl -n mcp-tunnel logs <pod> -c tunnel-client --previous` dan perintah yang sama dengan `-c mcp-proxy`. Koreksi nilai yang disebutkan oleh error, lalu [terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change). |
| `Running` dan tidak Ready | Periksa [Klien tunnel tidak pernah terhubung](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-client-never-connects) dan [Tunnel mencapai kapasitas](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-is-at-capacity). |
| Status lainnya | Koreksi apa yang disebutkan oleh `kubectl -n mcp-tunnel describe pod <pod>`. Kemudian, [terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change). |

## Sinkronisasi Argo CD gagal saat setup

Kecuali Anda sudah melakukannya, gunakan perbaikan dari [Error setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-errors) untuk mengoreksi error yang ditampilkan oleh `kubectl -n mcp-tunnel logs job/mcp-tunnel-setup`. Jika perbaikan tersebut menjalankan setup lagi, ikuti perbaikan itu, dan perbaikan tersebut akan mengarahkan Anda kembali ke sini. Kemudian, bersihkan sinkronisasi yang gagal:

<Steps>
  <Step title="Hapus sisa sinkronisasi">
    Hapus Job setup (beserta log-nya) dan objek lain yang ditinggalkan oleh sinkronisasi.

    ```bash
    kubectl delete job,sa,role,rolebinding,netpol -n mcp-tunnel \
      --field-selector metadata.name=mcp-tunnel-setup
    ```

    Dengan Argo CD, jika sebuah objek tetap ada, hapus finalizer `argocd.argoproj.io/hook-finalizer` miliknya, misalnya dengan `kubectl edit`.
  </Step>

  <Step title="Mulai sinkronisasi baru">
    Sinkronkan lagi. Jika sinkronisasi baru langsung gagal dengan pesan dari sinkronisasi pertama, sinkronkan sekali lagi.
  </Step>
</Steps>

## Verifikasi gagal

Jangan instal atau jalankan chart atau image yang gagal saat Anda [memverifikasi rilis](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup#verify-the-release). Cocokkan error yang dicetak oleh cosign:

| Error | Perbaikan |
| ----- | ----- |
| `tuf refresh failed` | Izinkan koneksi ke `tuf-repo-cdn.sigstore.dev`, atau lakukan verifikasi dari mesin lain. |
| `no signatures found` | Periksa bahwa cosign adalah versi 3 atau lebih baru, alamatnya adalah alamat publik di `us-docker.pkg.dev`, dan digest cocok dengan [Rilis tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/releases). Kemudian, verifikasi lagi. |
| Error lain atau, setelah pemeriksaan tersebut, `no signatures found` | Hubungi tim akun Anthropic Anda. |

## Tunnel mencapai kapasitas

Klien tunnel yang ditolak pada batas akan menunggu dan mengulangi `relay authenticated`.

<Steps>
  <Step title="Cari baris kapasitas">
    [Baca log klien tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#find-where-a-request-failed) tanpa `--since`, dan cari `relay reports this tunnel at capacity`. Baris tersebut hanya muncul dalam kira-kira satu menit pertama masa tunggu. Di Helm, baris lama dari pod yang menampilkan `2/2` di bawah `READY` tidak memerlukan tindakan.
  </Step>

  <Step title="Sediakan ruang jika Anda menemukan baris tersebut">
    Jika Anda menemukannya, hentikan klien tunnel yang tidak Anda perlukan, dan tetaplah di bawah batas di [Batas maksimum tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits). Di Helm, Anda dapat menurunkan `gateway.replicaCount` dan [menerapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change).
  </Step>
</Steps>

Jika Anda harus beroperasi pada batas di Helm, ubah [strategi rollout](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#rollout-strategy).

## Sertifikat server kedaluwarsa atau tidak diperbarui

Jika seluruh `data/` hilang di Docker Compose (Docker dapat melaporkan `bind source path does not exist`), terlebih dahulu [buat ulang direktori data](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#if-data-was-lost).

Jika komponen setup yang menerbitkan sertifikat, ikuti langkah-langkah ini di klaster atau di [host pertama](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host) untuk memperbaruinya. Dua jenis instalasi melewatkan langkah-langkah ini:

* **Anda menerbitkan sertifikat:** [Perbarui sertifikat server Anda](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate).
* **Host Docker Compose tambahan menyalinnya dari host pertama:** Jangan perbarui di host tambahan. Jika sertifikat host pertama juga perlu diperbarui, perbarui di sana. Kemudian, [salin sertifikat baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate).

<Steps>
  <Step title="Selesaikan setup">
    Jika proses setup terakhir gagal, [jalankan setup lagi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-again).
  </Step>

  <Step title="Jalankan pembaruan">
    <Tabs>
      <Tab title="Helm">
        ```bash
        kubectl -n mcp-tunnel create job renew-now --from=cronjob/mcp-tunnel-cert-renew
        kubectl -n mcp-tunnel wait --for=condition=complete job/renew-now --timeout=120s
        kubectl -n mcp-tunnel logs job/renew-now
        kubectl -n mcp-tunnel delete job renew-now
        ```
      </Tab>

      <Tab title="Docker Compose">
        ```bash
        docker compose run --rm -T setup renew-cert --output=dir:/data --renew-before=720h
        ```
      </Tab>
    </Tabs>

    Jika berhasil, log menampilkan `certificate renewal completed successfully`. Jika masih tersisa lebih dari 30 hari, log menampilkan `not yet due for renewal; skipping`.
  </Step>

  <Step title="Jalankan setup jika pembaruan memintanya">
    Jika log menampilkan `setup did not finish the change to a new CA` atau `run init first`, perbaikannya bergantung pada siapa yang membuat CA:

    * **Komponen setup:** [Jalankan setup dengan token baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-with-a-new-token).
    * **Anda:** [Jalankan setup lagi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-again), yang tidak memerlukan token.

    Kemudian, jalankan pembaruan lagi. Pembaruan akan dilewati jika setup menerbitkan sertifikat baru.
  </Step>

  <Step title="Gunakan sertifikat baru">
    * **Helm:** Hapus setiap pod yang masih dalam `Init`, sehingga pod tersebut dimulai ulang.
    * **Docker Compose:** [Salin sertifikat baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate) ke setiap host tambahan, jika ada.
  </Step>

  <Step title="Koreksi pembaruan harian">
    Koreksi apa yang menghentikan pembaruan harian atau proses ini:

    * **Helm:** Baca log Job yang gagal milik CronJob, dan periksa aturan `cert-renew` di [Kebijakan egress](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#egress-policy).
    * **Docker Compose:** Periksa [jadwal pembaruan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#schedule-certificate-renewal).
  </Step>
</Steps>

## Proses masuk mengalihkan ke alamat tunnel yang tidak dapat dimuat

Berikan kepada browser anggota URL proses masuk yang dapat dijangkaunya. [Pilih cara Claude menemukan endpoint](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#choose-a-method), dan gunakan metode tersebut. Dengan Tunnel OAuth configuration (Konfigurasi OAuth tunnel), atur **Authorization endpoint** (Endpoint otorisasi) ke URL proses masuk.

## Proses masuk berhasil di browser tetapi konektor tidak pernah terhubung

Kirim pertukaran token melalui tunnel, karena penyebab umumnya adalah endpoint token yang tidak dapat dijangkau Claude. Anggota harus terhubung kembali setelah langkah-langkah ini:

<Steps>
  <Step title="Tambahkan rute">
    [Rutekan server otorisasi melalui tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#route-the-authorization-server-through-the-tunnel).
  </Step>

  <Step title="Arahkan endpoint ke tunnel">
    Bersama seorang Pemilik, [atur Tunnel OAuth configuration](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#set-the-tunnel-oauth-configuration) dengan hostname tunnel milik rute di **Token endpoint** (Endpoint token) dan di **Registration endpoint** (Endpoint pendaftaran) jika ada.
  </Step>

  <Step title="Pastikan pertukaran token">
    Selama proses masuk, pastikan di log proxy bahwa permintaan token tiba dan server otorisasi menjawabnya.
  </Step>
</Steps>

## Perubahan pada metadata OAuth tidak berlaku

Tunggu sampai Claude membaca metadata lagi saat proses masuk, karena Anda tidak dapat menghapus salinan tersimpannya. Salinan tersebut tidak memengaruhi penerbit dan endpoint dalam Tunnel OAuth configuration. Dengan metode tersebut atau metadata terpisah, Claude menyimpan metadata server MCP dan server otorisasi bersama-sama:

* **Kedua pembacaan berhasil:** Saat proses masuk, Claude membaca keduanya lagi jika salinan tersimpan berumur lebih dari 5 menit.
* **Salah satu pembacaan gagal:** Claude dapat terus menggunakan salinan tersimpan hingga 24 jam, sehingga koreksi pada salah satu dokumen, seperti pada `resource`, harus menunggu.

## Error di claude.ai

Seorang Pemilik melihat pesan dan status berikut.

| Yang Anda lihat | Perbaikan |
| ----- | ----- |
| **Creating tunnel tokens is turned off for this organization** (Pembuatan token tunnel dinonaktifkan untuk organisasi ini) | Tanyakan kepada tim akun Anthropic Anda cara mengizinkan kunci API baru, karena token koneksi dan token setup mengikuti pengaturan tersebut. Token yang sudah ada tetap berfungsi hingga kedaluwarsa, jadi tanyakan sebelum token koneksi kedaluwarsa. |
| Kolom **Token endpoint** menolak URL | Gunakan URL di bawah `tunnel.anthropic.com` atau pada origin **Authorization endpoint**, karena kolom tersebut tidak menerima URL lain. |
| Halaman **Tunnels** tidak ada di **Pengaturan organisasi**, atau tautannya membuka halaman pengaturan lain | Periksa bahwa Anda adalah Pemilik di organisasi dengan paket Enterprise dan tidak ada konfigurasi kepatuhan yang [melarang tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#availability). Jika keduanya terpenuhi, mintalah [akses ke tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#get-access) kepada tim akun Anthropic Anda. |
| Halaman tunnel tidak memiliki bagian **Connect tokens** (Token koneksi) | Ikuti [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview), karena tunnel tersebut berasal dari pratinjau riset. |
| Halaman **Tunnels** hanya mengizinkan pengarsipan dan pencabutan | Ini memang diharapkan ketika organisasi Anda kehilangan akses penggunaan tunnel. |

### Batas 10 tunnel tercapai

Menghapus tunnel berarti mengarsipkannya, yang bersifat permanen. Bersama orang yang menjalankan tunnel stack-nya, [hapus tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/remove-a-tunnel) yang tidak Anda gunakan, atau tanyakan kepada tim akun Anthropic Anda tentang batas tersebut. Pesan **This organization already has the maximum number of tunnels it may create** (Organisasi ini sudah memiliki jumlah maksimum tunnel yang dapat dibuatnya) memiliki perbaikan yang sama.

### Batas 2 sertifikat tercapai

Ketika CA dicabut, permintaan langsung gagal di instalasi mana pun yang masih menggunakannya, hingga seorang Pemilik menambahkannya kembali atau Anda menggantinya. Bersama orang yang menjalankan tunnel stack, [cabut sertifikat yang tidak digunakan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate).

## Error setup

Ketika komponen setup gagal, komponen tersebut mencatat log `init failed` beserta penyebabnya. Jika status seperti 401 mengikuti `registering certificate`, gunakan baris untuk status tersebut. Setelah Anda mengoreksi penyebabnya, [jalankan setup lagi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-again), kecuali entri tersebut memberikan langkah lain.

* **Helm:** Baca log dengan `kubectl -n mcp-tunnel logs job/mcp-tunnel-setup`.
* **Docker Compose:** Log menggunakan nama dari chart Helm. `tunnel.id` dan `tunnel.domain` adalah `TUNNEL_ID` dan `TUNNEL_DOMAIN` dalam `.env`, dan setiap kunci dari Secret `mcp-tunnel` adalah file di `data/`.

| Status atau pesan | Perbaikan |
| ----- | ----- |
| 400 dengan `maximum of 2 non-archived certificates` | [Sediakan ruang untuk CA baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-fails-with-a-maximum-of-2-certificates). |
| 400 untuk tunnel yang diarsipkan | Pengarsipan bersifat permanen, jadi siapkan tunnel baru. |
| 400 untuk kunci enkripsi yang dikelola pelanggan yang dinonaktifkan atau dicabut | Minta agar kunci tersebut diaktifkan kembali. |
| 400 untuk konfigurasi organisasi Anda, atau 403 dengan `Tunnel management API is not enabled` | Hubungi tim akun Anthropic Anda. |
| 401 | Periksa apakah forward proxy menghapus header `anthropic-beta`. Jika ya, buat forward proxy meneruskan header tersebut. Jika tidak, [jalankan setup dengan token baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-with-a-new-token). Token setup tidak lagi valid atau merupakan kredensial lain, seperti token koneksi atau kunci API pengembang. |
| 403 dengan `Permission denied` | [Jalankan setup dengan token baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-with-a-new-token). Anda menyimpan kunci API lain, atau paket atau konfigurasi kepatuhan Anda melarang tunnel. |
| 403 dengan pesan lain | Periksa setiap pembatasan yang digunakan organisasi Anda, karena token baru tidak membantu. Untuk daftar izin IP dan Tenant Restrictions, gunakan perbaikan untuk [`HTTP 403 Forbidden`](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-client-logs-http-403-forbidden). |
| 404 dengan `Tunnel not found` | Bandingkan ID tunnel Anda dengan halaman tunnel. Jika ID berbeda, koreksi ID Anda. Jika cocok, [jalankan setup dengan token baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-with-a-new-token). Token setup tersebut milik tunnel lain. |
| 404 dengan pesan lain | Gunakan image yang lolos [Verifikasi rilis](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup#verify-the-release), dan periksa bahwa forward proxy, jika ada, meneruskan header `anthropic-beta`. |
| 503 | Jalankan setup lagi nanti dengan token yang sama. |
| `certificate signed by unknown authority` | Ikuti halaman forward proxy mulai dari [Pilih apa yang diinspeksi forward proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#choose-what-it-inspects). Di **Lanjutkan deployment**, gunakan kasus untuk setup yang gagal. |
| `it has no credential` | [Jalankan setup dengan token baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-with-a-new-token). |
| `Each tunnel has its own domain` | Bandingkan ID dan domain tunnel Anda dengan halaman tunnel, lalu koreksi yang salah. Jika keduanya cocok, setup menyimpan nilai yang salah, jadi [koreksi domain atau ID tunnel yang salah](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#correct-a-wrong-tunnel-domain-or-id). |
| `this release runs chart 2.x, and this is chart 3.x` | Untuk chart 3 (`tunnel` di alamat chart), ikuti [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview) dengan `values.yaml` baru. Untuk tetap menggunakan chart 2, gunakan alamat dengan `mcp-tunnel`, apa pun nama instalasi Anda, dan jangan sertakan `tunnel.connectTokenSecret` dalam nilai Anda. |

### Helm berhenti dengan `chart reference digest mismatch`

Jangan ambil digest registry dari error tersebut, karena digest itu bisa milik chart yang telah diganti. Bandingkan versi chart dan digest dalam perintah Anda dengan catatan Anda atau dengan [Rilis tunnel MCP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/releases). Jika keduanya benar, hubungi tim akun Anthropic Anda. Untuk perubahan mendesak sementara itu, hapus `:<chart-version>` dari alamat chart dan pertahankan digest yang telah Anda verifikasi.

### Setup gagal dengan `the CA that you supply is not usable`

Penuhi persyaratan yang disebutkan di sisa pesan tersebut. Jika hal itu memerlukan CA baru dan tidak ada instalasi yang menggunakan CA yang ditolak setup, minta seorang Pemilik mencabut CA yang ditolak tersebut. Lakukan itu sebelum Anda menambahkan CA baru, karena sebuah tunnel menyimpan paling banyak dua CA.

Untuk CA baru, cocokkan kasus Anda:

* **CA Anda tidak dapat menerbitkan sertifikat server yang berlaku 90 hari penuh:** Jika itu adalah CA yang sedang digunakan, jangan cabut apa pun di sini. [Ganti CA Anda sendiri](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-your-own-ca).
* **Kasus lainnya:** [Tambahkan CA ke tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#add-a-ca-to-the-tunnel) sebelum Anda menyediakannya.

Pada proses instalasi pertama, ulangi **CA Anda sendiri** di [penyiapan sertifikat Helm](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup#set-up-the-certificates) atau [penyiapan sertifikat Docker Compose](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#set-up-the-certificates) dengan CA baru.

### Setup gagal dengan batas maksimum 2 sertifikat

Ketika CA dicabut, permintaan langsung gagal di instalasi mana pun yang masih menggunakannya, hingga seorang Pemilik menambahkannya kembali atau Anda menggantinya. Ketika log menampilkan `maximum of 2 non-archived certificates`, sediakan ruang untuk CA baru:

<Steps>
  <Step title="Sediakan ruang">
    Bersama seorang Pemilik, [cabut sertifikat yang tidak digunakan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate).
  </Step>

  <Step title="Lanjutkan setup">
    Jika Anda telah menghapus instalasi yang setup-nya gagal, [tambahkan klaster](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-cluster) atau [tambahkan host](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-host) lagi. Jika tidak, [jalankan setup lagi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-again).
  </Step>

  <Step title="Pastikan perbaikan">
    [Uji tunnel dengan panggilan alat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call).
  </Step>
</Steps>

## Error klien tunnel

Error ini muncul di [log klien tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#find-where-a-request-failed), yang menyebut endpoint tunnel Anthropic sebagai `relay`.

| Pesan | Perbaikan |
| ----- | ----- |
| `certificate signed by unknown authority` | Ikuti halaman forward proxy mulai dari [Pilih apa yang diinspeksi forward proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#choose-what-it-inspects). Di **Lanjutkan deployment**, gunakan kasus untuk stack yang berjalan. |
| `HTTP 403 Forbidden` | Periksa setiap pembatasan yang digunakan organisasi Anda, karena token baru tidak membantu. Minta seorang Pemilik menambahkan alamat egress yang belum tercantum ke [daftar izin IP](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#ip-allowlist). Di forward proxy, izinkan upgrade WebSocket, dan sertakan organisasi tunnel dalam daftar [Tenant Restrictions](https://support.claude.com/en/articles/13198485-enforce-network-level-access-control-with-tenant-restrictions), jika ada. |
| `HTTP 503 Service Unavailable` atau `authentication service unavailable` | Tunggu klien tunnel mencoba lagi. Token baru tidak membantu. |
| `exceeds limit 100` | Hapus rute, pindahkan sebagian ke tunnel lain, atau tanyakan kepada tim akun Anthropic Anda tentang [batas rute](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits). |
| `is below minimum supported version` | Untuk tunnel pratinjau riset pada rilis sebelum 3.0.0, ikuti [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview). Dalam kasus lain, [upgrade ke rilis terbaru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrade-to-a-new-release). |
| `relay disconnected, reconnecting` | Baris ini memang diharapkan, karena Anthropic dapat menutup koneksi kapan saja, seperti selama deployment-nya sendiri. Klien tunnel terhubung kembali dengan sendirinya, dan permintaan baru menggunakan koneksi terbuka lainnya. Jika nilai `attempt` terus naik, semua koneksi tetap terputus selama lebih dari 1 menit, atau pod tidak lagi Ready, ikuti [Klien tunnel tidak pernah terhubung](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-client-never-connects). |

### Klien tunnel mencatat log `HTTP 401 Unauthorized`

Periksa status token di halaman tunnel, lalu [ganti token koneksi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token). Jika Anda menyimpan token setup atau jenis kunci lain, kredensial tersebut tetap valid. Mencabutnya akan memutus semua hal lain yang menggunakannya, jadi periksa penggunaan lain, lalu cabut.

### Klien tunnel mencatat log `invalid credential`

Koreksi penyebab yang berlaku:

* **Token koneksi milik tunnel lain:** [Ganti token koneksi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token). Token lama ada di halaman tunnel lain; cabut hanya jika tidak ada instalasi di sana yang menggunakannya.
* **ID tunnel Anda berbeda dari halaman tunnel:** [Koreksi domain atau ID tunnel yang salah](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#correct-a-wrong-tunnel-domain-or-id).
* **Tunnel diarsipkan:** Pengarsipan bersifat permanen, jadi buat tunnel baru dengan [penyiapan dengan Helm](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup) atau [penyiapan dengan Docker Compose](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose).
* **Ini adalah tunnel pratinjau riset untuk chart 2 atau sebelumnya, yang bertanda “This is a beta tunnel” (Ini adalah tunnel beta):** Ikuti [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview).
* **Paket atau konfigurasi kepatuhan Anda melarang tunnel:** Hubungi tim akun Anthropic Anda.

## Error proxy

Error ini muncul di [log proxy](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#find-where-a-request-failed). Di Helm, pod baru mencatat error startup di container `check`-nya. Setelah Anda mengedit pengaturan, [terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change).

| Pesan | Perbaikan |
| ----- | ----- |
| `no route for host` | Di Docker Compose, tambahkan rute ke `config/mcp-proxy.yaml` untuk setiap nama di bawah `servers` dalam `config/tunnel-client.yaml`. |
| `refused inner TLS handshake` | Bandingkan `tunnel_domain` di baris log dengan halaman tunnel. Jika berbeda, [koreksi domain atau ID tunnel yang salah](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#correct-a-wrong-tunnel-domain-or-id). |
| `connection from a non-loopback address` | Di Helm, periksa bahwa `networkPolicy.ingress.enabled` bernilai `true` dan plugin jaringan klaster Anda memberlakukan NetworkPolicy. Sesuatu selain klien tunnel milik pod terhubung ke proxy. Di Docker Compose, peringatan ini muncul untuk setiap permintaan. Ini memang diharapkan ketika `peer_addr` adalah alamat container `tunnel-client`. |

### Proxy mencatat log `upstream connection failed` atau `DNS lookup failed`

Dari pod atau container proxy, periksa host dan port rute, DNS, serta firewall atau kebijakan jaringan jika ada.

Jika [kebijakan egress](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#egress-policy) chart Helm aktif, nilai tingkat atas `networkPolicy.egress.mcpServers` juga memerlukan server tersebut. Entri pertama mengakhiri aturan default yang mengizinkan semua pod di namespace rilis Helm, jadi jika daftar tersebut kosong, tambahkan juga server Anda yang lain.

### Proxy mencatat log `IP validation failed`

Periksa alamat yang menjadi hasil resolusi hostname server MCP, di host proxy atau, di Helm, dari pod di klaster.

```bash
dig +short docs-mcp.example.corp
```

Biarkan validasi IP tetap aktif. Hanya jika alamat tersebut sah, [izinkan rentang alamat lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#allowed-ips).

### Proxy mencatat log `request completed` dengan status 421 atau pengalihan

Koreksi pengaturan server atau URL konektor, karena proxy mengembalikan respons server tanpa perubahan:

* **Server mengembalikan 421:** Tambahkan host dan port dari URL internal rute, seperti `docs-mcp.example.corp:8080`, ke host yang diizinkan server. Server menolak header `Host`, yang berisi keduanya.
* **Server mengembalikan 301, 302, 307, atau 308:** Masukkan path akhir ke URL konektor, termasuk garis miring di akhir jika ada.

Jika server membangun URL publiknya dari `Host` atau header forwarding, atur hostname tunnel dalam konfigurasi server. Proxy menghapus `Cookie`, `Forwarded`, `X-Forwarded-*`, `X-Real-IP`, dan header permintaan serupa, dan proxy tidak menambahkan header forwarding.

### Proxy mencatat log `tls handshake failed`

Satu baris selama koneksi ulang memang diharapkan. Ketika baris tersebut berulang untuk setiap permintaan, Anthropic menolak sertifikat proxy, jadi periksa setiap penyebab berikut:

| Penyebab | Perbaikan |
| ----- | ----- |
| CA tidak aktif di tunnel | [Cetak sidik jari CA](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint), dan bandingkan dengan **Sertifikat** di halaman tunnel. Jika CA Anda sendiri tidak pernah ditambahkan, minta seorang Pemilik untuk [menambahkan CA ke tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#add-a-ca-to-the-tunnel). Jika CA dicabut atau telah kedaluwarsa, [ganti CA tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca). |
| Nama rute memiliki garis bawah | URL konektor berubah seiring dengan nama. Ganti nama rute agar menggunakan tanda hubung, karena sertifikat wildcard tidak mencakup garis bawah. Kemudian, [terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change), dan [tambahkan konektor](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/add-a-server#add-the-connector) dengan URL baru. |
| Sertifikat server kedaluwarsa | Ikuti [Sertifikat server kedaluwarsa atau tidak diperbarui](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-server-certificate-expired). |
| Sertifikat Anda sendiri tidak memenuhi suatu persyaratan | [Periksa sertifikat server](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#check-a-server-certificate), dan [perbarui sertifikat server Anda](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate) dengan sertifikat yang lolos. |

## Tips debugging

Jika suatu perbaikan tidak berhasil, tinjau terlebih dahulu baris log Anda, karena log dapat berisi data sensitif. Kemudian, kirimkan kepada tim akun Anthropic Anda ID dan domain tunnel, waktu kegagalan, [output `doctor`](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-client-never-connects), dan baris log tersebut.

## Selengkapnya tentang tunnel MCP

<CardGroup cols={2}>
  <Card title="Cara kerja tunnel MCP" icon="link" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview">
    Dapatkan akses dan ikuti jalur sebuah permintaan.
  </Card>

  <Card title="Siapkan dengan Helm" icon="rocket" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup">
    Deploy di Kubernetes dan uji panggilan alat.
  </Card>

  <Card title="Siapkan dengan Docker Compose" icon="rocket" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose">
    Deploy di host Linux dan uji panggilan alat.
  </Card>

  <Card title="Migrasi" icon="code" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration">
    Upgrade rilis atau tinggalkan pratinjau riset.
  </Card>
</CardGroup>

## Referensi

<CardGroup cols={2}>
  <Card title="Konfigurasi" icon="settings" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    Pengaturan proxy dan nilai chart.
  </Card>

  <Card title="Persyaratan jaringan" icon="link" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements">
    Hostname, port, dan pengaturan forward proxy.
  </Card>

  <Card title="Batas dan kredensial" icon="list" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits">
    Masa berlaku kredensial dan batas maksimum.
  </Card>

  <Card title="Model keamanan" icon="shield" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/security">
    Apa yang dilindungi tunnel dan apa yang tersisa.
  </Card>

  <Card title="Perbaikan setup" icon="tool" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/repairs">
    Jalankan setup lagi atau cabut CA yang tidak digunakan.
  </Card>

  <Card title="Rilis" icon="list" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/releases">
    Versi dan digest.
  </Card>

  <Card title="Domain atau ID yang salah" icon="tool" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id">
    Koreksi nilai yang disimpan oleh setup.
  </Card>

  <Card title="Persyaratan sertifikat" icon="lock" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements">
    Aturan untuk CA dan sertifikat server Anda.
  </Card>
</CardGroup>
