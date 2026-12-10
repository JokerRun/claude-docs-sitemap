---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/async-tools-safety
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: 7049401c27178b14d9dc6397928751949e98133b097ae72b38ee4e86803debf7
---

---
title: Menggunakan alat asinkron dengan aman
url: https://platform.claude.com/docs/id/managed-agents/async-tools-safety
description: Cegah langkah berisiko berjalan sebelum persetujuannya dalam sesi dengan alat asinkron.
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

Misalkan agen Anda meminta seseorang untuk menyetujui pengembalian dana, dan agen terus bekerja selagi panggilan tersebut menunggu. Jika tidak ada hal lain yang menahan pengembalian dana tersebut, uang dapat terkirim sebelum ada yang menjawab.

Dengan [alat asinkron](https://platform.claude.com/docs/id/managed-agents/async-tools), agen memanggil alatnya dari skrip. Halaman ini menunjukkan apa lagi yang dapat berjalan selagi sebuah panggilan [menunggu Anda](https://platform.claude.com/docs/id/managed-agents/async-tools#terms) dan cara melindungi langkah yang berisiko.

## Persetujuan menahan satu panggilan

[Kebijakan izin](https://platform.claude.com/docs/id/managed-agents/permission-policies) berlaku untuk setiap panggilan yang dibuat skrip. Panggilan yang memerlukan konfirmasi tidak dimulai sampai Anda mengizinkannya, dan hanya kode yang memerlukan hasilnya yang harus menunggu. Untuk alat kustom, tahan panggilan di klien Anda sampai Anda mengizinkannya. Agen, skrip lainnya, dan panggilan lain dari skrip tersebut dapat berlanjut, meskipun server dapat menunda sebuah panggilan. Lihat [Cara skrip berjalan](https://platform.claude.com/docs/id/managed-agents/async-tools-rules#how-scripts-run).

Selagi sebuah panggilan menunggu konfirmasi Anda, bersiaplah untuk hal-hal berikut:

* **Antisipasi urutan apa pun:** Panggilan yang Anda izinkan dapat dimulai selagi panggilan sebelumnya masih menunggu.
* **Antisipasi perubahan file dan shell selagi panggilan menunggu:** Sementara itu, panggilan lain dapat mengubah file, direktori kerja shell, dan variabel lingkungannya. Konfirmasi mencakup input panggilan, bukan file atau status shell yang dibaca panggilan tersebut.
* **Antisipasi cara lain menuju tujuan yang sama:** Sebelum Anda menjawab, agen dapat mencapai tujuan panggilan yang sedang menunggu dengan cara lain.

## Terapkan persetujuan pada tindakan itu sendiri

Alat kustom yang meminta persetujuan seseorang tidak menghentikan pekerjaan lain agen. Atur `always_ask` pada alat yang melakukan tindakan tersebut, atau periksa persetujuan di kode Anda yang melakukan tindakan tersebut.

Jika alat kustom yang mengambil langkah berisiko tersebut, isi catatan persetujuan Anda dari pemberi persetujuan, bukan dari apa pun yang dikirim agen. Ambil juga nilai-nilai langkah tersebut dari catatan Anda sendiri. Misalnya, buat alat pengembalian dana hanya menerima ID pengembalian dana dan mencari penerima pembayarannya. Untuk contoh pemeriksaan seperti itu, lihat [Tegakkan langkah berisiko dalam kode Anda sendiri](https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-async-tool-output-safely#enforce-risky-steps-in-your-own-code) di dokumentasi Messages API.

Jangan perlakukan hasil alat kustom sebagai bukti persetujuan. Sebuah skrip dapat mengirim hasil tersebut sendiri. Di lingkungan apa pun, hal ini memerlukan panggilan yang dapat menggunakan kredensial yang diterima API untuk `user.custom_tool_result`. Dalam sandbox yang di-host sendiri, kode apa pun yang dapat menggunakan kredensial worker dapat melakukan hal yang sama.

## Jauhkan kredensial dari skrip

Skrip dapat bertindak dengan kredensial apa pun yang dapat digunakan oleh panggilannya. Ikuti panduan berikut:

* **Jangan berikan kunci API pengembang atau token akses Claude API kepada agen:** Skrip yang panggilannya dapat menggunakan salah satunya dapat mengonfirmasi panggilannya sendiri. Lihat [Simpan kredensial di vault](https://platform.claude.com/docs/id/managed-agents/secure-deployment#keep-credentials-in-vaults).
* **Jauhkan kredensial cloud worker dari jangkauan panggilan alat:** Skrip yang panggilannya dapat menggunakan kredensial AWS atau Google Cloud milik worker self-hosted juga dapat mengonfirmasi panggilannya sendiri. Jalankan panggilan alat di tempat yang tidak dapat menjangkau kredensial tersebut atau server metadata cloud. Lihat [Kredensial worker di platform cloud](https://platform.claude.com/docs/id/managed-agents/self-hosted-sandboxes-security#worker-credentials-on-cloud-platforms).

## Perlakukan output alat sebagai tidak tepercaya

Hasil sebuah alat dapat membawa teks dari luar kendali Anda, seperti tiket, email, atau halaman yang diambil, dan skrip dapat meneruskan teks tersebut ke agen. Penyerang yang dapat memengaruhi teks tersebut mungkin mencoba mengalihkan agen (“indirect prompt injection” (injeksi prompt tidak langsung)). Selagi sebuah panggilan terbuka, agen juga mungkin keliru menganggap teks seperti itu sebagai hasil panggilan tersebut.

Jangan mengandalkan pembacaan agen atas sebuah hasil untuk menahan langkah yang berisiko. Untuk pengamanan lebih lanjut, lihat [Jauhkan input tidak tepercaya dari alat yang kuat](https://platform.claude.com/docs/id/managed-agents/secure-deployment#keep-untrusted-input-away-from-powerful-tools).

## Periksa apa yang Anda kirim dalam pesan

Teks dari luar juga dapat mencapai agen dalam event `user.message`, seperti pesan yang diteruskan oleh aplikasi Anda. Saat Anda meneruskan teks seperti itu, sebutkan dari mana asalnya. Hal itu menurunkan risiko tetapi tidak menghilangkannya, dan kebijakan `auto` masih dapat [memperlakukan teks tersebut sebagai instruksi Anda](https://platform.claude.com/docs/id/managed-agents/secure-deployment#approve-risky-actions).
