---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/cmek-google-cloud-kms
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 0a6709965c447f8eb622776ed2959104fe4ef94223cdd37b143741ecb35be2c0
---

---
title: Menyiapkan CMEK dengan Google Cloud KMS
url: https://platform.claude.com/docs/id/manage-claude/cmek-google-cloud-kms
description: Buat kunci Google Cloud KMS, berikan Anthropic akses ke kunci tersebut, dan gunakan kunci itu di Claude Platform, Claude Enterprise, atau Claude Models on Google Cloud (Anthropic managed).
---

Biarkan Claude Code menyiapkan fitur ini untuk Anda

```text
/claude-api bantu saya mengonfigurasi kunci enkripsi yang dikelola pelanggan dengan Google Cloud KMS
```

## Sebelum Anda mulai

Di Claude:

* Kunci enkripsi yang dikelola pelanggan (CMEK) telah [diaktifkan untuk organisasi Anda](https://platform.claude.com/docs/id/manage-claude/cmek#availability).
* Compliance API telah diaktifkan, dan Anthropic telah [menyetujui organisasi Anda untuk Access Transparency](https://platform.claude.com/docs/id/manage-claude/access-transparency#access-transparency-with-customer-managed-keys).
* Anda memiliki ID organisasi Anthropic Anda, yaitu UUID tanpa awalan `org_`. Salin ID tersebut dari [Organisasi](https://platform.claude.com/settings/organization) di Claude Console, atau dari halaman **Organisasi dan akses** di bawah **Pengaturan organisasi** di claude.ai. Siapa pun yang membuat kunci memerlukannya.
* Anda adalah Admin organisasi di Claude Platform, atau Pemilik atau Pemilik utama di Claude Enterprise.
* Di Claude Platform, Anda memiliki workspace yang [menyimpan data](https://platform.claude.com/docs/id/manage-claude/cmek-data-retention#data-retention), idealnya workspace baru, karena [data yang sudah ada tetap berada di bawah kunci milik Anthropic](https://platform.claude.com/docs/id/manage-claude/cmek-how-it-works#when-your-key-takes-effect).
* Di Claude Enterprise, Anda mengetahui [fitur mana yang dinonaktifkan atau berubah](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-enterprise#turned-off-or-changed).

Di Google Cloud:

* Cloud KMS API sudah diaktifkan.
* Anda dapat membuat key ring dan kunci, serta menetapkan kebijakan IAM pada keduanya (`roles/cloudkms.admin` atau yang setara).
* [Log audit Data Access](https://docs.cloud.google.com/logging/docs/audit/configure-data-access) Cloud KMS (Data Read dan Data Write) sudah diaktifkan, sehingga Cloud Logging mencatat penggunaan kunci Anda oleh Anthropic. Log ini nonaktif secara default.
* Jika organisasi Google Cloud Anda menerapkan berbagi terbatas domain (`constraints/iam.allowedPolicyMemberDomains`), hal ini memblokir pemberian akses ke akun layanan Anthropic. Tambahkan pengecualian di tingkat proyek, atau izinkan ID pelanggan Cloud Identity milik Anthropic. Hubungi Anthropic untuk mendapatkan ID tersebut.

Di [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed), item-item untuk Claude Platform berlaku, begitu pula item-item yang tidak menyebutkan produk apa pun. Anda memerlukan peran IAM `roles/claude.admin` sebagai pengganti Admin organisasi. Anda [membuka Claude Console dari Google Cloud](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console).

## Di Google Cloud: buat kunci

Setelah **Verifikasi** atau **Tambahkan** gagal, lihat [perbaikan untuk Google Cloud KMS](https://platform.claude.com/docs/id/manage-claude/cmek-troubleshooting#google-cloud-kms).

Langkah-langkah ini memberi kunci label berupa ID organisasi Anthropic Anda dalam huruf kecil (`<ORGANIZATION_UUID>`) dan memberikan akses ke akun layanan Anthropic:

```text wrap
anthropic-cmek-client-us@gcp-anthropic-cmek-clients.iam.gserviceaccount.com
```

Gunakan hanya alamat ini, jangan pernah alamat yang dikirim melalui email atau chat.

Anda dapat menggunakan lokasi Cloud KMS mana pun. Untuk latensi terendah, gunakan `us-east5` atau `us-central1`. Anthropic sangat menyarankan perlindungan HSM.

Untuk menggunakan kunci yang sudah Anda miliki, [tambahkan label organisasi](https://platform.claude.com/docs/id/manage-claude/cmek-google-cloud-kms#organization-label) terlebih dahulu.

<Tabs>
  <Tab title="Google Cloud Console">
    <Steps>
      <Step title="Buat atau pilih key ring">
        Di Google Cloud console, buka halaman [Manajemen kunci](https://console.cloud.google.com/security/kms). Buka sebuah key ring, atau buat key ring di lokasi seperti `us-east5`.
      </Step>

      <Step title="Konfigurasikan kunci">
        Klik **Create key** dan masukkan nama. Pilih opsi-opsi berikut:

        * **Protection level:** HSM
        * **Key material:** Generated key
        * **Purpose:** Symmetric encrypt/decrypt
        * **Algorithm:** Google symmetric key
      </Step>

      <Step title="Tambahkan label organisasi">
        Klik **Additional settings**, lalu **Add label**. Masukkan label organisasi:

        * **Key 1:** `anthropic-org-<ORGANIZATION_UUID>`
        * **Value 1:** `true`

        Klik **Create**.

        <Frame caption="Kunci enkripsi/dekripsi simetris yang dilindungi HSM dengan label organisasi.">
          ![Halaman Create key Google Cloud KMS dengan perlindungan HSM, enkripsi/dekripsi simetris, dan label anthropic-org yang disetel ke true.](https://platform.claude.com/docs/images/cmek/gcp-create-key-label.png)
        </Frame>
      </Step>

      <Step title="Buka izin kunci">
        Di halaman detail key ring, pilih kotak centang di sebelah kunci. Buka panel **Permissions** dan klik **Grant access**.
      </Step>

      <Step title="Berikan akun layanan Anthropic akses ke kunci">
        Periksa bahwa **Resource** menampilkan kunci, bukan key ring atau proyek. Masukkan nilai-nilai berikut:

        * **New principals:** `anthropic-cmek-client-us@gcp-anthropic-cmek-clients.iam.gserviceaccount.com`
        * **Role:** Cloud KMS CryptoKey Encrypter/Decrypter

        Klik **Add another role** dan pilih **Cloud KMS Viewer**. Klik **Save**.

        <Frame caption="Berikan kedua peran kepada akun layanan Anthropic, dengan cakupan pada kunci.">
          ![Dialog Grant access dengan akun layanan Anthropic yang diberi peran Cloud KMS CryptoKey Encrypter/Decrypter dan Viewer.](https://platform.claude.com/docs/images/cmek/gcp-grant-access.png)
        </Frame>
      </Step>

      <Step title="Salin nama resource lengkap kunci">
        Di halaman detail key ring, buka menu **Actions** milik kunci dan klik **Copy resource name**.

        <Frame caption="Salin nama resource lengkap kunci dari menu tindakan.">
          ![Detail key ring Google Cloud dengan tindakan Copy resource name disorot di menu tindakan milik kunci.](https://platform.claude.com/docs/images/cmek/gcp-copy-resource-name.png)
        </Frame>
      </Step>
    </Steps>
  </Tab>

  <Tab title="gcloud CLI">
    Di setiap perintah, ganti placeholder berikut:

    * **`<your-project-id>`:** ID proyek Google Cloud Anda
    * **`<region>`:** lokasi kunci, seperti `us-east5`
    * **`<your-keyring-name>`:** nama key ring
    * **`<your-key-name>`:** nama kunci
    * **`<ORGANIZATION_UUID>`:** ID organisasi Anthropic Anda dalam huruf kecil

    <Steps>
      <Step title="Buat atau pilih key ring">
        Lewati langkah ini jika Anda sudah memiliki key ring untuk digunakan kembali.

        ```bash
        gcloud kms keyrings create <your-keyring-name> \
          --project=<your-project-id> \
          --location=<region>
        ```
      </Step>

      <Step title="Buat kunci">
        ```bash
        gcloud kms keys create <your-key-name> \
          --project=<your-project-id> \
          --location=<region> \
          --keyring=<your-keyring-name> \
          --purpose=encryption \
          --protection-level=hsm \
          --labels=anthropic-org-<ORGANIZATION_UUID>=true
        ```

        Untuk perlindungan perangkat lunak, hilangkan `--protection-level=hsm`.
      </Step>

      <Step title="Berikan akun layanan Anthropic akses ke kunci">
        Jalankan kedua perintah:

        ```bash
        gcloud kms keys add-iam-policy-binding <your-key-name> \
          --project=<your-project-id> \
          --location=<region> \
          --keyring=<your-keyring-name> \
          --member="serviceAccount:anthropic-cmek-client-us@gcp-anthropic-cmek-clients.iam.gserviceaccount.com" \
          --role=roles/cloudkms.cryptoKeyEncrypterDecrypter
        ```

        ```bash
        gcloud kms keys add-iam-policy-binding <your-key-name> \
          --project=<your-project-id> \
          --location=<region> \
          --keyring=<your-keyring-name> \
          --member="serviceAccount:anthropic-cmek-client-us@gcp-anthropic-cmek-clients.iam.gserviceaccount.com" \
          --role=roles/cloudkms.viewer
        ```
      </Step>

      <Step title="Dapatkan nama resource lengkap kunci">
        ```bash
        gcloud kms keys describe <your-key-name> \
          --project=<your-project-id> \
          --location=<region> \
          --keyring=<your-keyring-name> \
          --format="value(name)"
        ```
      </Step>
    </Steps>
  </Tab>
</Tabs>

Siapa pun yang menambahkan kunci di Claude memerlukan nama resource lengkapnya, dalam format ini:

```text wrap
projects/<your-project-id>/locations/<region>/keyRings/<your-keyring-name>/cryptoKeys/<your-key-name>
```

### Tambahkan label organisasi ke kunci yang sudah Anda miliki

Verifikasi gagal kecuali kunci memiliki label `anthropic-org-<ORGANIZATION_UUID>` yang disetel ke `true`, dengan ID organisasi Anthropic Anda dalam huruf kecil. Untuk menambahkan label, jalankan:

```bash
gcloud kms keys update <your-key-name> \
  --project=<your-project-id> \
  --location=<region> \
  --keyring=<your-keyring-name> \
  --update-labels=anthropic-org-<ORGANIZATION_UUID>=true
```

Nilai-nilai lainnya ada di nama resource lengkap kunci, dan perintah ini mempertahankan label yang sudah ada. Kemudian lanjutkan ke [langkah-langkah yang memberikan akses](https://platform.claude.com/docs/id/manage-claude/cmek-google-cloud-kms#encryption-key-setup).

## Di Claude: tambahkan dan lampirkan kunci

Untuk membuat skrip bagian ini di Claude Platform, [gunakan Admin API](https://platform.claude.com/docs/id/manage-claude/cmek-admin-api) sebagai gantinya.

Di Claude Models on Google Cloud (Anthropic managed), ikuti langkah-langkah di tab **Claude Platform**.

<Tabs>
  <Tab title="Claude Platform">
    <Steps>
      <Step title="Buka pengaturan kunci enkripsi">
        Di Claude Console, buka [Kunci enkripsi](https://platform.claude.com/data-controls/retention#encryption-keys) di halaman Retensi data. Jika bagian tersebut tidak ada, pilih **Organisasi** dari menu dropdown di bagian atas.
      </Step>

      <Step title="Tambahkan kunci">
        Di bawah **Kunci enkripsi**, klik **Tambahkan kunci** dan masukkan **Nama tampilan**. Jika kotak dialog meminta penyedia, pilih **Google Cloud KMS** dan klik **Lanjutkan**.
      </Step>

      <Step title="Masukkan nama resource kunci">
        Periksa bahwa kunci Anda memiliki **Label organisasi** yang ditampilkan di kotak dialog. Tempelkan nama resource lengkap kunci ke **Nama resource kunci** dan klik **Tambahkan**.
      </Step>

      <Step title="Verifikasi kunci">
        Di daftar **Kunci enkripsi**, klik **Verifikasi** di samping kunci. **Terhubung** muncul saat pemeriksaan berhasil. Jika yang muncul justru **Koneksi gagal**, lihat [Memecahkan masalah CMEK](https://platform.claude.com/docs/id/manage-claude/cmek-troubleshooting).
      </Step>

      <Step title="Lampirkan kunci ke workspace">
        <Warning>
          Melampirkan kunci [tidak dapat dibatalkan](https://platform.claude.com/docs/id/manage-claude/cmek-key-lifecycle#what-each-action-does). Anda tidak dapat melepasnya dari workspace atau menggantinya. Jika kunci dihapus, Anthropic tidak dapat memulihkan data yang dilindunginya.
        </Warning>

        1. Di bagian atas halaman Retensi data, pilih workspace dari menu dropdown.
        2. Di bawah **Kunci enkripsi**, pilih kunci lalu klik **Simpan**.
        3. Centang kotak untuk mengonfirmasi bahwa Anda telah membaca dokumentasi CMEK, lalu klik **Konfirmasi**.

        Anda akan melihat **Pengaturan ruang kerja diperbarui.** Setelah kunci [mulai berlaku](https://platform.claude.com/docs/id/manage-claude/cmek-how-it-works#when-your-key-takes-effect), log audit penyedia cloud Anda menampilkan panggilan Anthropic ke kunci tersebut.

        Dalam organisasi dengan [legacy zero data retention (Legacy ZDR)](https://platform.claude.com/docs/id/manage-claude/cmek-data-retention#zdr-organizations), setelah Anda memilih workspace, pilih **Retensi data standar** agar **Kunci enkripsi** muncul. Setelah Anda mengklik **Simpan**, klik **Terima** pada ketentuan retensi data.
      </Step>
    </Steps>
  </Tab>

  <Tab title="Claude Enterprise">
    Di Claude Enterprise, CMEK berlaku untuk seluruh organisasi, dan Anda hanya dapat menambahkan satu kunci.

    <Warning>
      Menambahkan kunci [tidak dapat dibatalkan](https://platform.claude.com/docs/id/manage-claude/cmek-key-lifecycle#what-each-action-does). Anda tidak dapat melepasnya dari organisasi atau menggantinya. Jika kunci tersebut dihapus, Anthropic tidak dapat memulihkan data yang dilindunginya.
    </Warning>

    Menambahkan kunci tersebut [menonaktifkan atau mengubah beberapa fitur](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-enterprise#turned-off-or-changed) untuk setiap pengguna. Untuk mencoba CMEK terlebih dahulu, gunakan organisasi terpisah.

    <Steps>
      <Step title="Buka pengaturan kunci enkripsi">
        Buka halaman [Data dan privasi](https://claude.ai/admin-settings/data-privacy-controls) di bawah **Pengaturan organisasi** di claude.ai dan temukan **Kunci enkripsi**.
      </Step>

      <Step title="Tambahkan kunci">
        Klik **Tambah kunci**. Masukkan **Nama tampilan** dan pilih **Google Cloud KMS**. Pilih kotak centang untuk mengonfirmasi bahwa Anda telah membaca dokumentasi CMEK, lalu klik **Lanjutkan**.
      </Step>

      <Step title="Masukkan nama resource kunci">
        Periksa bahwa kunci Anda memiliki **Label organisasi** yang ditampilkan di kotak dialog. Tempelkan nama resource lengkap kunci ke **Nama sumber daya kunci** dan klik **Tambahkan**.
      </Step>

      <Step title="Konfirmasi bahwa kunci telah ditambahkan">
        Pemeriksaan dapat memakan waktu hingga 30 detik. Saat **Kunci enkripsi terkonfigurasi.** muncul, klik **Selesai**. Jika yang muncul justru **Kunci enkripsi tidak dapat ditambahkan.**, [temukan penyebabnya dan coba lagi](https://platform.claude.com/docs/id/manage-claude/cmek-troubleshooting#claude-ai-add-fails).

        Kunci Anda melindungi data yang ditulis sejak saat itu. Beri tahu pengguna Anda [fitur mana yang berubah](https://platform.claude.com/docs/id/manage-claude/cmek-coverage-claude-enterprise#turned-off-or-changed).
      </Step>
    </Steps>
  </Tab>
</Tabs>
