---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/ip-allowlist-api
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 06e822633aa8b2d1a54281758f7aa28af8aa67327e4d20860e0eadff2820c2c4
---

---
title: Mengelola allowlist IP dengan Admin API
url: https://platform.claude.com/docs/id/manage-claude/ip-allowlist-api
description: Baca dan ganti allowlist IP organisasi Anda dari sistem yang mengelola jaringan Anda.
featureMetadata:
  status: beta
  betaHeader: admin-ip-allowlist-2026-10-22
---

Misalkan [allowlist IP](https://platform.claude.com/docs/id/manage-claude/ip-allowlist) organisasi Anda aktif dan kantor Anda pindah ke alamat IP baru. Allowlist memblokir permintaan dari alamat tersebut sampai seseorang menambahkannya. Dengan Admin API, sistem Anda sendiri dapat melakukan perubahan tersebut atau perubahan lain apa pun pada daftar, seperti menghapus rentang yang tidak lagi Anda gunakan. Sistem tersebut juga dapat membaca daftar untuk mengauditnya.

API mengubah daftar yang sama dengan halaman pengaturan di Claude Console atau claude.ai. API tidak dapat mengaktifkan atau menonaktifkan allowlist. Seseorang yang mengelola allowlist, seperti admin atau pemilik, melakukannya di pengaturan: lihat [Mengaktifkan allowlist](https://platform.claude.com/docs/id/manage-claude/ip-allowlist#turn-on-the-allowlist).

## Sebelum Anda memulai

Dapatkan kredensial untuk organisasi yang daftarnya ingin Anda kelola. Kredensial tersebut bergantung pada jenis organisasi.

### Organisasi Claude Console

Jika Anda memiliki akun individu di Claude Console, terlebih dahulu [siapkan organisasi](https://platform.claude.com/docs/id/manage-claude/admin-api#availability). Kemudian, gunakan salah satu [kredensial Admin API](https://platform.claude.com/docs/id/manage-claude/admin-api#authentication) untuk membaca dan mengganti daftar:

* [Token akses dengan cakupan `org:admin`](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#get-a-token-with-the-org-admin-scope), yang digunakan oleh contoh di halaman ini
* [Kunci pribadi atau kunci akun layanan](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types)
* [Kunci Admin API Console](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#create-a-key-for-a-claude-console-organization)

Jika Anda menggunakan kunci pribadi atau kunci akun layanan, pilih kunci yang tidak dibatasi ke workspace dan yang akun tertautnya memiliki peran admin.

### Organisasi Claude Enterprise

Pemilik utama Anda [membuat kunci Admin API Enterprise](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization) di claude.ai, di organisasi yang daftarnya ingin Anda kelola. Kunci tersebut hanya menjangkau daftar organisasi itu dan memerlukan salah satu cakupan berikut:

| Cakupan | Apa yang diizinkan |
| ----- | ----- |
| `read:ip_allowlist` | Membaca daftar |
| `write:ip_allowlist` | Membaca dan mengganti daftar |
| `read:org_audit` | Membaca daftar dan [data organisasi lainnya](https://platform.claude.com/docs/id/manage-claude/enterprise-admin-api-key-scopes#across-several-apis) |

## Perbarui daftar

Operasi tulis mengganti seluruh daftar, jadi baca daftar terlebih dahulu, lalu kirim daftar lengkap yang Anda inginkan. Jika Anda mengganti rentang yang sedang digunakan, ikuti langkah-langkah di [Jika Anda memindahkan lalu lintas ke rentang baru](https://platform.claude.com/docs/id/manage-claude/ip-allowlist-api#if-you-move-traffic-to-a-new-range) sebagai gantinya.

Setiap permintaan harus menyertakan [header `anthropic-version`](https://platform.claude.com/docs/id/api/versioning) dan [header beta](https://platform.claude.com/docs/id/api/beta-headers) `anthropic-beta: admin-ip-allowlist-2026-10-22`. Selama allowlist aktif, kirim permintaan dari alamat yang ada di daftar. IPv4 dan IPv6 masing-masing memerlukan rentangnya sendiri. SDK dan CLI `ant` mengirim header beta untuk Anda. Keduanya membaca token dari `ANTHROPIC_AUTH_TOKEN` atau kunci dari `ANTHROPIC_API_KEY`. Jika keduanya diatur, keduanya mengirim kunci, jadi hapus pengaturan kunci tersebut untuk menggunakan token.

<Steps>
  <Step title="Baca daftar saat ini">
    Kirim `GET /v1/organizations/ip_allowlist`:

    <CodeGroup>
      <CodeGroupItem>
        Atur variabel lingkungan `ANTHROPIC_AUTH_TOKEN` ke [token akses](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#get-a-token-with-the-org-admin-scope) Anda. Untuk menggunakan kunci, seperti kunci Admin API Enterprise, kirimkan di header `x-api-key` sebagai pengganti `authorization`.

        ```bash cURL
        curl "https://api.anthropic.com/v1/organizations/ip_allowlist" \
          -H "authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
          -H "anthropic-version: 2026-10-21" \
          -H "anthropic-beta: admin-ip-allowlist-2026-10-22"
        ```
      </CodeGroupItem>

      ```bash CLI
      ant beta:organization:ip-allowlist retrieve
      ```

      ```python Python
      client = anthropic.Anthropic()

      allowlist = client.beta.organization.ip_allowlist.retrieve()

      print(f"ranges: {', '.join(allowlist.ip_ranges)}")
      print(f"version: {allowlist.ip_ranges_version}")
      ```

      ```typescript TypeScript
      const client = new Anthropic();

      const allowlist = await client.beta.organization.ipAllowlist.retrieve();

      console.log(`ranges: ${allowlist.ip_ranges.join(", ")}`);
      console.log(`version: ${allowlist.ip_ranges_version}`);
      ```

      ```csharp C#
      AnthropicClient client = new();

      var allowlist = await client.Beta.Organization.IPAllowlist.Retrieve();

      Console.WriteLine($"ranges: {string.Join(", ", allowlist.IPRanges)}");
      Console.WriteLine($"version: {allowlist.IPRangesVersion}");
      ```

      ```go Go
      client := anthropic.NewClient()

      allowlist, err := client.Beta.Organization.IPAllowlist.Get(context.Background(), anthropic.BetaOrganizationIPAllowlistGetParams{})
      if err != nil {
      	log.Fatal(err)
      }

      fmt.Printf("ranges: %s\n", strings.Join(allowlist.IPRanges, ", "))
      fmt.Printf("version: %s\n", allowlist.IPRangesVersion)
      ```

      ```java Java
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var allowlist = client.beta().organization().ipAllowlist().retrieve();

      IO.println("ranges: " + String.join(", ", allowlist.ipRanges()));
      IO.println("version: " + allowlist.ipRangesVersion());
      ```

      ```php PHP
      $client = new Client();

      $allowlist = $client->beta->organization->ipAllowlist->retrieve();

      echo 'ranges: ' . implode(', ', $allowlist->ipRanges) . "\n";
      echo "version: {$allowlist->ipRangesVersion}\n";
      ```

      ```ruby Ruby
      client = Anthropic::Client.new

      allowlist = client.beta.organization.ip_allowlist.retrieve

      puts "ranges: #{allowlist.ip_ranges.join(", ")}"
      puts "version: #{allowlist.ip_ranges_version}"
      ```

      ```rust Rust
      // cargo add anthropic --features admin
      let client = anthropic::Client::from_env()?;

      let params = IpAllowlistRetrieveParams::new();
      let allowlist = client
          .beta()
          .organization()
          .ip_allowlist()
          .retrieve(params)
          .await?;

      println!("ranges: {}", allowlist.ip_ranges.join(", "));
      println!("version: {}", allowlist.ip_ranges_version);
      ```
    </CodeGroup>

    Respons berisi rentang, versi yang mengidentifikasi daftar ini, dan status allowlist:

    ```json
    {
      "type": "ip_allowlist",
      "ip_ranges": ["198.51.100.0/24", "203.0.113.0/24"],
      "ip_ranges_version": "09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8",
      "enforcement": {
        "type": "enabled",
        "admin_access": { "type": "any_address" }
      }
    }
    ```

    `enforcement.type` bernilai `enabled` saat allowlist aktif. Saat allowlist nonaktif, `enforcement` bernilai `{ "type": "disabled" }`. Sebelum operasi tulis pertama Anda, gunakan `admin_access` untuk memeriksa bahwa Anda memiliki [jalan untuk masuk kembali](https://platform.claude.com/docs/id/manage-claude/ip-allowlist-api#keep-a-way-back-in).
  </Step>

  <Step title="Kirim daftar baru">
    <Warning>
      Setiap rentang yang tidak Anda sertakan akan dihapus, sehingga satu permintaan dapat memblokir pengguna Anda dan sistem Anda yang lain.
    </Warning>

    API hanya memeriksa bahwa daftar tetap memuat alamat tempat Anda mengirim permintaan, dan hanya selama allowlist aktif. Anda tidak dapat menambahkan kembali rentang yang telah dihapus yang melebihi [batas allowlist](https://platform.claude.com/docs/id/manage-claude/ip-allowlist-api#limits).

    Kirim `POST /v1/organizations/ip_allowlist` dengan setiap rentang yang harus dimuat daftar dan `ip_ranges_version` dari hasil pembacaan Anda. Kedua field wajib diisi. Tulis setiap rentang dalam [format entri](https://platform.claude.com/docs/id/manage-claude/ip-allowlist#entry-format) allowlist. Contoh ini mempertahankan kedua rentang dan menambahkan satu:

    <CodeGroup>
      ```bash cURL
      curl "https://api.anthropic.com/v1/organizations/ip_allowlist" \
        -H "authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
        -H "anthropic-version: 2026-10-21" \
        -H "anthropic-beta: admin-ip-allowlist-2026-10-22" \
        -H "content-type: application/json" \
        -d '{
          "ip_ranges": ["198.51.100.0/24", "203.0.113.0/24", "2001:db8::/48"],
          "ip_ranges_version": "09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8"
        }'
      ```

      ```bash CLI
      ant beta:organization:ip-allowlist update \
        --ip-range 198.51.100.0/24 \
        --ip-range 203.0.113.0/24 \
        --ip-range 2001:db8::/48 \
        --ip-ranges-version 09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8
      ```

      ```python Python
      client = anthropic.Anthropic()

      allowlist = client.beta.organization.ip_allowlist.update(
          ip_ranges=["198.51.100.0/24", "203.0.113.0/24", "2001:db8::/48"],
          ip_ranges_version="09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8",
      )

      print(f"ranges: {', '.join(allowlist.ip_ranges)}")
      print(f"version: {allowlist.ip_ranges_version}")
      ```

      ```typescript TypeScript
      const client = new Anthropic();

      const allowlist = await client.beta.organization.ipAllowlist.update({
        ip_ranges: ["198.51.100.0/24", "203.0.113.0/24", "2001:db8::/48"],
        ip_ranges_version: "09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8"
      });

      console.log(`ranges: ${allowlist.ip_ranges.join(", ")}`);
      console.log(`version: ${allowlist.ip_ranges_version}`);
      ```

      ```csharp C#
      AnthropicClient client = new();

      var allowlist = await client.Beta.Organization.IPAllowlist.Update(new()
      {
          IPRanges = ["198.51.100.0/24", "203.0.113.0/24", "2001:db8::/48"],
          IPRangesVersion = "09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8"
      });

      Console.WriteLine($"ranges: {string.Join(", ", allowlist.IPRanges)}");
      Console.WriteLine($"version: {allowlist.IPRangesVersion}");
      ```

      ```go Go
      client := anthropic.NewClient()

      allowlist, err := client.Beta.Organization.IPAllowlist.Update(context.Background(), anthropic.BetaOrganizationIPAllowlistUpdateParams{
      	IPRanges:        []string{"198.51.100.0/24", "203.0.113.0/24", "2001:db8::/48"},
      	IPRangesVersion: "09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8",
      })
      if err != nil {
      	log.Fatal(err)
      }

      fmt.Printf("ranges: %s\n", strings.Join(allowlist.IPRanges, ", "))
      fmt.Printf("version: %s\n", allowlist.IPRangesVersion)
      ```

      ```java Java
      import com.anthropic.models.beta.organization.ipallowlist.IpAllowlistUpdateParams;

      void main() {
          AnthropicClient client = AnthropicOkHttpClient.fromEnv();

          var params = IpAllowlistUpdateParams.builder()
              .addIpRange("198.51.100.0/24")
              .addIpRange("203.0.113.0/24")
              .addIpRange("2001:db8::/48")
              .ipRangesVersion("09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8")
              .build();
          var allowlist = client.beta().organization().ipAllowlist().update(params);

          IO.println("ranges: " + String.join(", ", allowlist.ipRanges()));
          IO.println("version: " + allowlist.ipRangesVersion());
      }
      ```

      ```php PHP
      $client = new Client();

      $allowlist = $client->beta->organization->ipAllowlist->update(
          ipRanges: ['198.51.100.0/24', '203.0.113.0/24', '2001:db8::/48'],
          ipRangesVersion: '09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8',
      );

      echo 'ranges: ' . implode(', ', $allowlist->ipRanges) . "\n";
      echo "version: {$allowlist->ipRangesVersion}\n";
      ```

      ```ruby Ruby
      client = Anthropic::Client.new

      allowlist = client.beta.organization.ip_allowlist.update(
        ip_ranges: ["198.51.100.0/24", "203.0.113.0/24", "2001:db8::/48"],
        ip_ranges_version: "09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8"
      )

      puts "ranges: #{allowlist.ip_ranges.join(", ")}"
      puts "version: #{allowlist.ip_ranges_version}"
      ```

      ```rust Rust
      let client = anthropic::Client::from_env()?;

      let params = IpAllowlistUpdateParams::builder()
          .ip_ranges(["198.51.100.0/24", "203.0.113.0/24", "2001:db8::/48"])
          .ip_ranges_version("09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8")
          .build();
      let allowlist = client
          .beta()
          .organization()
          .ip_allowlist()
          .update(params)
          .await?;

      println!("ranges: {}", allowlist.ip_ranges.join(", "));
      println!("version: {}", allowlist.ip_ranges_version);
      ```
    </CodeGroup>

    Permintaan menyimpan semua perubahannya atau tidak sama sekali. Respons berisi daftar baru, diurutkan sebagai teks, beserta versi barunya:

    ```json
    {
      "type": "ip_allowlist",
      "ip_ranges": ["198.51.100.0/24", "2001:db8::/48", "203.0.113.0/24"],
      "ip_ranges_version": "689c039da40902589d41bbc4bfddb1afce63a936dfdc53d9a5243dd68cab4c91",
      "enforcement": {
        "type": "enabled",
        "admin_access": { "type": "any_address" }
      }
    }
    ```

    Jika versi tidak lagi cocok dengan daftar yang tersimpan dan permintaan akan mengubahnya, permintaan mengembalikan 409 dan tidak menyimpan apa pun. Baca daftar lagi, terapkan perubahan Anda padanya, dan kirim hasilnya.
  </Step>

  <Step title="Tunggu hingga perubahan diterapkan">
    Perubahan, termasuk penghapusan, dapat memakan waktu hingga 15 menit untuk mencapai lalu lintas Anda. Di Claude Enterprise, beberapa koneksi memerlukan waktu lebih lama: lihat [Mengaktifkan allowlist](https://platform.claude.com/docs/id/manage-claude/ip-allowlist#turn-on-the-allowlist). Pantau aplikasi Anda untuk respons 403, dan tambahkan alamat apa pun yang terlewat.
  </Step>
</Steps>

## Pertahankan jalan untuk masuk kembali

Selama allowlist aktif, `enforcement.admin_access.type` menunjukkan dari mana orang yang mengelolanya, seperti admin atau pemilik, dapat membuka halaman pengaturan untuk memperbaiki operasi tulis yang salah. Untuk mengubah pengaturan ini, lihat [Hindari mengunci diri Anda sendiri](https://platform.claude.com/docs/id/manage-claude/ip-allowlist#avoid-locking-yourself-out).

| Nilai | Dari mana mereka dapat membuka halaman pengaturan |
| ----- | ----- |
| `any_address` | Dari alamat mana pun, jika halaman tersebut tersedia untuk organisasi Anda. Uji ini dari luar daftar sebelum Anda mengandalkannya. |
| `listed_addresses_only` | Hanya dari alamat yang ada di daftar |

Kredensial yang dapat mengganti daftar juga dapat memperbaiki daftar dari alamat yang masih ada di dalamnya. Jika keduanya tidak berhasil, hubungi [dukungan Anthropic](https://support.claude.com).

## Lindungi kredensial tulis

Kredensial yang dapat mengganti daftar dapat memperluasnya untuk mengizinkan setiap alamat IPv4. Kredensial tersebut juga dapat memblokir setiap sistem yang dicakup allowlist kecuali dirinya sendiri, termasuk lalu lintas API produksi Anda di organisasi Claude Console. Kunci Admin API Enterprise dengan `write:ip_allowlist` [tetap berfungsi setelah pembuatnya berganti peran atau keluar](https://platform.claude.com/docs/id/manage-claude/user-management#what-happens-to-an-admin-api-key-when-the-person-who-created-it-leaves). Untuk mengurangi risiko ini, ikuti praktik berikut:

* **Batasi siapa yang memegangnya:** Simpan kunci di pengelola rahasia, dan hapus saat Anda tidak lagi menggunakannya. Di organisasi Claude Console, tugas otomatis yang platformnya memiliki penyedia identitas dapat menggunakan token berumur pendek alih-alih kunci yang disimpan: lihat [Kelola WIF dengan Admin API](https://platform.claude.com/docs/id/manage-claude/wif-admin-api#workload-ci-and-automation). Di Claude Enterprise, berikan `read:ip_allowlist` kepada alat yang hanya membaca daftar. Setiap kunci Admin API Console dapat mengganti daftar, termasuk kunci yang Anda buat sebelum Anda menggunakan API ini.
* **Tinjau daftar sebelum Anda mengaktifkan allowlist:** Selama allowlist nonaktif, kredensial yang dicuri dapat mengubah daftar dari alamat mana pun, dan daftar tersebut berlaku saat seseorang mengaktifkan allowlist.
* **Pantau perubahan:** Jika Anda [menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access), [Activity Feed](https://platform.claude.com/docs/id/manage-claude/compliance-activity-feed)-nya mencatat setiap rentang yang ditambahkan atau dihapus oleh permintaan. Tanpanya, organisasi Claude Console tidak memiliki catatan tentang siapa yang mengubah daftar. Operasi tulis juga dapat memblokir sistem yang membaca feed tersebut, jadi buat peringatan saat sistem itu mendapat 403.

## Aturan dan kasus khusus

### Batas

Batas berikut berlaku untuk daftar dan permintaan Anda:

| Batas | Nilai |
| ----- | ----- |
| Rentang dalam daftar | 1.000 |
| Rentang yang ditambahkan ditambah rentang yang dihapus dalam satu permintaan | 450 |
| Rentang terluas yang dapat Anda tambahkan | `/8` untuk IPv4, `/32` untuk IPv6 |
| Operasi baca | 300 permintaan per menit untuk setiap organisasi |
| Operasi tulis | 60 permintaan per menit untuk setiap organisasi |

“Rate limit” (batas laju) ini terpisah dari batas laju endpoint Admin API lainnya. Operasi tulis yang tidak mengubah apa pun tetap dihitung. Rentang atau daftar yang sudah melebihi batas ini dapat tetap ada.

### Jika Anda memindahkan lalu lintas ke rentang baru

Pertahankan kedua rentang di daftar sampai pemindahan selesai:

1. Tambahkan rentang baru, dan pertahankan rentang lama.
2. Tunggu sekitar 15 menit, dan pastikan aplikasi dan lalu lintas yang Anda pindahkan berfungsi dari rentang baru. Endpoint ini mengikuti perubahan dalam hitungan detik, sehingga panggilan yang berhasil ke endpoint tersebut bukan bukti.
3. Pindahkan lalu lintas.
4. Hapus rentang lama dengan permintaan dari alamat yang tetap ada di daftar.

### Jika Anda memerlukan lebih dari 450 perubahan

Setiap rentang yang Anda tambahkan atau hapus adalah satu perubahan. Setiap daftar yang Anda simpan di sepanjang proses akan berlaku, jadi sertakan alamat Anda sendiri di setiap daftar.

1. Baca daftar, dan pilih hingga 450 perubahan menuju target Anda. Tambahkan rentang sebelum Anda menghapus rentang yang digantikannya.
2. Kirim daftar dengan perubahan tersebut.
3. Ulangi dari respons sampai daftar cocok dengan target Anda.

Daftar yang penuh tidak memiliki ruang untuk memuat rentang lama dan baru secara bersamaan. Pertama, hapus rentang yang tidak digunakan apa pun, atau gabungkan beberapa rentang menjadi satu rentang yang lebih luas.

### Jika Anda membandingkan daftar dengan salinan Anda sendiri

API menormalkan setiap rentang:

| Anda mengirim | Daftar memuat |
| ----- | ----- |
| `203.0.113.5/24` | `203.0.113.0/24` |
| `203.0.113.5` | `203.0.113.5/32` |
| `2001:DB8:0:0::/48` | `2001:db8::/48` |

`ip_ranges_version` hanya bergantung pada rentang, sehingga daftar yang identik memiliki versi yang sama, baik allowlist aktif maupun nonaktif.

### Jika permintaan gagal

Permintaan yang ditolak tidak menyimpan apa pun. Setelah timeout, 503, atau percobaan ulang otomatis, upaya sebelumnya mungkin telah tersimpan. Tunggu beberapa detik dan baca daftar sebelum Anda mencoba lagi. Jika tidak ada hal lain yang mengubah daftar, mengulangi operasi tulis yang telah tersimpan tidak mengubah apa pun.

Error mengikuti format di [Error Claude API](https://platform.claude.com/docs/id/api/errors). Kode berada di `error.details.error_code`, dan field lain yang disebutkan di sini berada di sampingnya dalam `error.details`.

| Status dan kode | Penyebab dan solusi |
| ----- | ----- |
| 400 | Body, rentang, parameter kueri, atau header `anthropic-version` tidak valid. Perbaiki field yang disebutkan dalam pesan. |
| 400 `ip_allowlist_would_lock_out` | Allowlist aktif, dan daftar baru tidak menyertakan alamat Anda. Tambahkan rentang yang mencakup alamat yang dikembalikan di `current_ip`. |
| 400 `ip_allowlist_cannot_remove_last_range` | Allowlist aktif, dan daftar baru kosong. Pertahankan satu rentang, atau nonaktifkan allowlist di pengaturan terlebih dahulu. |
| 400 `ip_allowlist_duplicate_range` | Dua entri merupakan jaringan yang sama. Pertahankan satu entri untuk jaringan yang dikembalikan di `ip_range`. |
| 400 `ip_allowlist_range_too_broad` | Rentang yang Anda tambahkan lebih luas dari [rentang terluas yang diizinkan](https://platform.claude.com/docs/id/manage-claude/ip-allowlist-api#limits). Pecah rentang yang dikembalikan di `ip_range` menjadi rentang yang lebih sempit. |
| 400 `ip_allowlist_too_many_ranges` | Daftar akan melampaui [batas ukuran daftar](https://platform.claude.com/docs/id/manage-claude/ip-allowlist-api#limits). Hapus atau gabungkan rentang. |
| 400 `ip_allowlist_too_many_changes` | Permintaan membuat terlalu banyak perubahan. [Gunakan beberapa permintaan](https://platform.claude.com/docs/id/manage-claude/ip-allowlist-api#if-you-need-more-than-450-changes). |
| 400 `organization_type_not_supported` | Endpoint ini tidak melayani jenis organisasi tersebut, seperti organisasi yang tidak lagi menggunakan Claude Enterprise. Gunakan kredensial dari organisasi Claude Console atau Claude Enterprise. |
| 401 | Kredensial tidak ada atau tidak valid, dibatasi ke workspace, atau dibuat untuk organisasi induk dan bukan di salah satu organisasinya. Gunakan kredensial untuk organisasi ini dari [Sebelum Anda memulai](https://platform.claude.com/docs/id/manage-claude/ip-allowlist-api#before-you-begin). |
| 403 | Kunci Admin API Enterprise tidak memiliki cakupan tersebut, atau peran akun tertaut tidak dapat mengelola allowlist. Gunakan kredensial yang memiliki akses. |
| 403 `sandbox_egress_restricted` | Permintaan berasal dari sandbox Claude dengan akses jaringan terbatas. Kirim permintaan dari luar sandbox. |
| 403 atau 404 | Platform cloud mengelola organisasi tersebut. Endpoint ini tidak tersedia di sana: lihat [Keterbatasan](https://platform.claude.com/docs/id/manage-claude/ip-allowlist#limitations). |
| 403 `ip_not_in_allowed_range` | Allowlist aktif, dan alamat Anda tidak ada di dalamnya. Kirim permintaan dari alamat yang terdaftar. Jika Anda baru saja menambahkan rentangnya, coba lagi nanti. |
| 403 `ip_allowlist_changes_disabled` | Anthropic menetapkan daftar organisasi ini, sehingga Anda dapat membacanya tetapi tidak dapat menggantinya. Hubungi [dukungan Anthropic](https://support.claude.com). |
| 404 | Header beta tidak ada, token OAuth tidak memiliki cakupan `org:admin`, kredensial tidak cocok dengan jenis organisasi Anda, akun tersebut adalah akun individu Claude Console, atau endpoint tidak tersedia untuk organisasi Anda. Kirim header dengan kredensial dari [Sebelum Anda memulai](https://platform.claude.com/docs/id/manage-claude/ip-allowlist-api#before-you-begin). Jika itu gagal, hubungi dukungan Anthropic. |
| 409 `ip_allowlist_version_mismatch` | Versi tidak cocok dengan daftar yang tersimpan. Baca daftar, terapkan perubahan Anda, dan kirim lagi. |
| 409 `ip_allowlist_busy` | Perubahan lain pada organisasi sedang berlangsung. Tunggu beberapa detik, dan kirim permintaan lagi. |
| 429 | Anda melebihi batas laju. Tunggu selama waktu yang tertera di header `retry-after`. |
| 503 | Daftar tidak dapat dibaca atau disimpan, atau penyimpanan tidak dapat dikonfirmasi. Baca daftar, lalu coba lagi. |
