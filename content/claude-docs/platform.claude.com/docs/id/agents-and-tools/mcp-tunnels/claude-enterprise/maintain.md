---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/maintain
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: fa2a5d725c8d2d489bfab15fdfa2ea084fde7ad840ea209a31d5140142e6515b
---

---
title: Kedaluwarsa dan pembaruan tunnel MCP di Claude Enterprise
url: https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/maintain
description: Lacak kapan token dan sertifikat tunnel kedaluwarsa, dan periksa bahwa sertifikat server diperbarui.
---

Permintaan melalui tunnel akan gagal ketika token koneksi, sertifikat server, atau otoritas sertifikat (CA) dari [tunnel stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works) kedaluwarsa.

Jika sebuah kredensial bocor, [lakukan respons terhadap kebocoran tersebut](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak) sebelum melakukan hal lain, bahkan pada tunnel pratinjau riset.

Jika Anda sudah memiliki tunnel pratinjau riset di claude.ai, baca terlebih dahulu [Upgrade dari pratinjau riset](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview). Halaman untuk tunnel tersebut menampilkan lencana **Beta** atau **Beta token** (Token beta), atau tidak memiliki bagian **Connect tokens** (Token koneksi).

## Lacak tanggal kedaluwarsa

Atur pengingat untuk setiap [kredensial tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials) berikut. Baris yang berlaku bagi Anda bergantung pada [opsi sertifikat](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/certificates#choose-who-creates-the-certificates) Anda.

Seorang Pemilik (Pemilik atau Pemilik utama) membuka halaman tunnel dari [**Pengaturan organisasi > Tunnels**](https://claude.ai/admin-settings/tunnels) di claude.ai. **Cabut** ada di menu tiga titik setiap token dan CA. Sebuah tunnel dapat memiliki lebih dari satu token koneksi dan CA, jadi deploy kredensial baru sebelum Pemilik mencabut kredensial lama.

| Kredensial | Opsi | Tanggal kedaluwarsa | Yang harus dilakukan sebelum tanggal tersebut |
| ----- | ----- | ----- | ----- |
| Token koneksi | Semua | Di halaman tunnel | [Ganti token koneksi](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token) |
| Sertifikat server | Token setup atau CA Anda sendiri | Di instalasi Anda | [Periksa bahwa pembaruan berjalan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#renew-the-server-certificate) |
| CA | Token setup | Di halaman tunnel | [Ganti CA yang dibuat setup](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-the-ca-that-setup-created) |
| CA | CA Anda sendiri | Di halaman tunnel | [Ganti CA Anda sendiri](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-your-own-ca) lebih dari 90 hari sebelumnya |
| Sertifikat server | Sertifikat server Anda sendiri | Ditetapkan oleh Anda | [Perbarui sertifikat server Anda](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate) |
| CA | Sertifikat server Anda sendiri | Ditetapkan oleh Anda | [Ganti CA sertifikat server Anda](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-the-ca-of-your-server-certificate) |

Halaman tunnel memberikan peringatan 30 hari sebelum token koneksi atau CA valid terakhir kedaluwarsa, tetapi peringatan tersebut memiliki celah:

* Peringatan ini tidak pernah mencakup sertifikat server.
* Peringatan ini tidak muncul selama token atau CA instalasi lain masih berlaku lebih lama.
* Peringatan ini terlambat untuk opsi **CA Anda sendiri**, sebagaimana dijelaskan dalam [Ganti CA Anda sendiri](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-your-own-ca).

## Periksa bahwa sertifikat server diperbarui

Periksa setiap [instalasi stack](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works). Ketika tersisa 30 hari atau kurang, pembaruan harian menandatangani sertifikat baru dengan CA instalasi tersebut. Pembaruan ini tidak memerlukan token atau panggilan API, dan proxy instalasi tersebut tidak perlu dimulai ulang.

Dengan sertifikat server Anda sendiri, yang digunakan oleh setiap instalasi `kubectl apply`, lewati bagian ini dan [perbarui sertifikat server Anda](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate) sendiri.

Kecuali jika suatu langkah menyatakan lain, aturan berikut berlaku:

* **Helm:** Perintah menggunakan `values.yaml` dan nama `mcp-tunnel`.
* **Docker Compose:** Perintah dijalankan di direktori deployment instalasi.
* **Instalasi dengan [nama instalasi lain](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name):** Gunakan nama tersebut sebagai pengganti `mcp-tunnel` di setiap langkah dan perintahnya, termasuk di halaman yang ditautkan.
* **Argo CD atau `kubectl apply` (termasuk Kustomize):** Ikuti petunjuk Helm jika alat Anda tidak memiliki petunjuknya sendiri.

<Tabs>
  <Tab title="Helm">
    CronJob `mcp-tunnel-cert-renew` menjalankan pembaruan, jadi buat peringatan untuk Job-nya yang gagal. Baca tanggal kedaluwarsa:

    ```bash
    kubectl -n mcp-tunnel get secret mcp-tunnel -o jsonpath='{.data.tls\.crt}' | base64 -d |
      openssl x509 -noout -enddate
    ```
  </Tab>

  <Tab title="Docker Compose">
    Hanya host pertama yang melakukan pembaruan. Host ini menggunakan [jadwal harian](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#schedule-certificate-renewal) dari penyiapan. [Salin setiap sertifikat baru](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate) ke setiap host tambahan. Baca tanggal kedaluwarsa di setiap host:

    ```bash
    sudo openssl x509 -in data/tls.crt -noout -enddate
    ```
  </Tab>
</Tabs>

Selama pembaruan berfungsi, tanggal tersebut tetap sekitar 30 hari lagi atau lebih. Jika tanggalnya lebih dekat atau sudah lewat, lihat [Sertifikat server kedaluwarsa atau tidak diperbarui](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-server-certificate-expired). Tanggal yang lebih jauh tidak membuktikan bahwa pembaruan berfungsi, jadi periksa lagi ketika tanggal tersebut kurang dari 30 hari lagi.

Pembaruan tidak memeriksa tanggal kedaluwarsa CA, jadi periksa juga tanggal tersebut di halaman tunnel.

## Pertimbangan

* **Perubahan:** Untuk men-deploy rute atau pengaturan baru, [terapkan perubahan](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change). Jika Anda harus beroperasi pada batas klien tunnel di Helm, ubah [strategi rollout](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#rollout-strategy).
* **Penghapusan:** [Hapus tunnel](https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/remove-a-tunnel) yang Anda hentikan penggunaannya.

## Referensi

<CardGroup cols={2}>
  <Card title="Konfigurasi" icon="settings" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    Pengaturan proxy dan nilai chart.
  </Card>

  <Card title="Batas dan kredensial" icon="list" href="https://platform.claude.com/docs/id/agents-and-tools/mcp-tunnels/claude-enterprise/limits">
    Masa berlaku kredensial dan batas maksimum.
  </Card>
</CardGroup>
