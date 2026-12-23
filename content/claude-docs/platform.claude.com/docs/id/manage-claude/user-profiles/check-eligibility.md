---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: b3ff6f4c0d40463aaf920f66ebd6ca0371f4f676140133e1c636967085f6812d
---

---
title: Memeriksa pelanggan akhir mana yang memenuhi syarat
url: https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility
description: Ketahui pelanggan akhir mana yang memenuhi kriteria kelayakan Anthropic untuk zero data retention, berdasarkan kriteria tertulis atau daftar kelayakan.
---

Sebelum Anda [menawarkan zero data retention (ZDR)](https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention) kepada pelanggan Anda (“pelanggan akhir”), periksa mana di antara mereka yang memenuhi syarat. Pelanggan akhir memenuhi syarat jika memiliki perjanjian langsung dengan Anda dan memenuhi kriteria kelayakan Anthropic. Pemeriksaan ini berlaku untuk [model tertentu](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Pada model yang dicakupnya, Anda harus menggunakan retensi data standar untuk pelanggan akhir yang tidak memenuhi syarat.

Jika Anthropic memberi tahu Anda bahwa pelanggan akhir Anda mengajukan permohonan langsung ke Anthropic, ikuti [Memungkinkan pelanggan akhir mengajukan permohonan zero data retention](https://platform.claude.com/docs/id/manage-claude/user-profiles/end-customer-applications) sebagai gantinya.

Pertama, periksa pelanggan akhir Anda berdasarkan kriteria Anthropic. Salah satu caranya adalah mencocokkan mereka dengan daftar kelayakan Anthropic di sistem Anda sendiri. Kemudian, [pisahkan lalu lintas yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic) dari lalu lintas lainnya. Setelah Anda membuat profil pengguna, Anda juga menandai pelanggan akhir yang memenuhi syarat.

Selesaikan langkah-langkah di halaman ini sebelum Anda menawarkan ZDR kepada pelanggan akhir pada model-model ini. Jika Anthropic telah memberi Anda tanggal yang lebih lambat untuk model tertentu, selesaikan langkah-langkah tersebut untuk model itu paling lambat pada tanggal tersebut. Anda mungkin perlu menyetujui ketentuan sebelum tanggal tersebut.

## Sebelum Anda memulai

Anda memerlukan hal berikut:

* **[Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope), jika Anda memisahkan lalu lintas berdasarkan workspace:** Jika Anda tidak memilikinya atau tidak yakin, lihat [Jika Anda tidak memiliki Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#without-legacy-zdr).
* **Ketentuan yang disetujui:** Anda mendapatkan daftar hanya setelah perusahaan Anda menyetujui **Platform Zero Data Retention terms**. Lihat [Setujui ketentuan](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#accept-the-terms).
* **Daftar pelanggan akhir Anda:** Sertakan nama resmi dan domain utama setiap perusahaan.
* **Profil pengguna untuk setiap pelanggan akhir yang Anda tandai:** Lihat [Membuat profil pengguna dan mengatribusikan permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests).
* **Kredensial:** Di mesin Anda sendiri, gunakan [masuk melalui CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication). Untuk workload, gunakan [token Workload Identity Federation](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#set-up-federation) dengan scope `workspace:developer`. Kredensial memerlukan [peran developer atau lebih tinggi](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#which-role-a-credential-needs).

Agar Claude Code menulis kode untuk pemeriksaan ini, jalankan `claude update`. Kemudian, jalankan prompt ini di repositori yang membangun permintaan Anda. Prompt ini tidak berfungsi saat Claude Code berjalan melalui platform cloud atau [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway), atau saat telemetri dinonaktifkan. Jangan tempelkan nama pelanggan akhir atau daftar ke Claude Code.

Biarkan Claude Code menulis kode untuk pemeriksaan kelayakan

```text
/claude-api customer-zdr-eligibility
```

### Setujui ketentuan

Menyetujui **Platform Zero Data Retention terms** terlalu dini dapat memberikan ZDR kepada pelanggan akhir yang tidak memenuhi syarat. Sebelum Anda menyetujui, baca [Pisahkan lalu lintas yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic).

Admin dari organisasi yang membuat profil pengguna Anda menyetujui ketentuan di bawah **Program** di Verification Portal. Cara membuka portal bergantung pada lokasi organisasi tersebut:

* **Claude API:** Masuk ke [Verification Portal](https://portal.anthropic.com/programs/platform-terms) dan pilih organisasi tersebut. Jika Anda menggunakan Amazon Bedrock, [mulailah di AWS](https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention?cloud=aws_bedrock#set-up-zdr) sebagai gantinya.
* **Claude Platform on AWS:** [Masuk ke Claude Console dari AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#signing-in) dengan peran **Admin**. Kemudian, di halaman [Hibah atau Program](https://platform.claude.com/settings/grants), klik **Buka Portal Verifikasi**.
* **Claude Models on Google Cloud (Anthropic managed):** [Buka Claude Console dari Google Cloud](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console). Kemudian, di halaman [Hibah atau Program](https://platform.claude.com/settings/grants), klik **Buka Portal Verifikasi**.

Jika Anda menawarkan ZDR dari lebih dari satu organisasi, pisahkan lalu lintas di semua organisasi tersebut sebelum Anda menyetujui. Menyetujui di satu organisasi yang ditautkan juga dapat mengaktifkan ZDR di organisasi lainnya. Setujui di setiap organisasi kecuali [organisasi Anda ditautkan](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#linked-organizations).

Tanyakan kepada tim akun Anda sebelum Anda melanjutkan dalam kasus-kasus berikut:

* Anda telah menyetujui ketentuan ZDR sebelumnya atau hanya memiliki [penawaran non-promptable](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#if-your-end-users-cant-prompt-the-model). Anda mungkin tidak memerlukan ketentuan ini.
* Portal tidak menampilkan ketentuan. Di Claude Models on Google Cloud (Google managed), Anda mungkin perlu terlebih dahulu [menautkan proyek](https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal#link-an-aws-account-or-google-cloud-project) untuk **Customer use**. Tanyakan proyek mana yang harus ditautkan dan lihat [Kecualikan proyek Google Cloud dari ZDR](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#keep-zdr-off-a-google-cloud-project).
* Portal menawarkan untuk menautkan organisasi Anda ke organisasi lain. Anda tidak dapat membatalkan tautan sendiri.

## Periksa berdasarkan kriteria

Jika Anthropic telah menyetujui kriteria kelayakan Anda secara tertulis, terapkan kriteria tersebut pada setiap pelanggan akhir. Jika tidak, [dapatkan daftar](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#download-the-list).

Catat kriteria, tanggal, dan hasilnya. Saat Anda [menandai pelanggan akhir yang memenuhi kriteria](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer), atur jenisnya ke `policy`. Untuk yang lainnya, [periksa daftarnya](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#download-the-list) juga.

Pelanggan akhir yang ada dalam daftar memenuhi syarat jika mereka memiliki perjanjian langsung dengan Anda. Demikian pula pelanggan lain yang memiliki perjanjian tersebut dan memenuhi kriteria yang disetujui Anthropic secara tertulis. Jangan mulai melayani siapa pun selain mereka dengan ZDR.

## Dapatkan daftar

Anthropic menerbitkan daftar sebagai serangkaian versi. Setiap versi adalah satu file CSV lengkap dengan ID sendiri, yang diawali dengan `elst_`. Daftar ini bersifat rahasia berdasarkan Perjanjian Anda dengan Anthropic: gunakan hanya untuk memeriksa kelayakan, dan bagikan hanya kepada orang-orang di organisasi Anda yang perlu melihatnya untuk melakukan pekerjaan tersebut.

[Unduh setiap versi dengan API](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#download-with-the-api). Jika Anda tidak dapat menggunakan API, tim akun Anda dapat mengirimkan daftar kepada Anda sebagai file. Mintalah juga ID versi tersebut kepada mereka.

### Unduh daftar dengan API

Permintaan daftar hanya berfungsi di Claude API. Di platform cloud, kirimkan permintaan tersebut dari organisasi Anda di Claude API.

Unduh daftar sekali untuk setiap versi, bukan sekali untuk setiap pelanggan akhir.

Mendapatkan daftar memerlukan dua permintaan. Keduanya memerlukan beta `platform-efs-attestation-2026-11-05`, yang dikirimkan oleh SDK dan CLI untuk Anda.

Pertama, [temukan versi terbaru](https://platform.claude.com/docs/id/api/beta/user_profiles/eligibility_lists/list) dari daftar untuk kebijakan `efs_edc_20261119`:

<CodeGroup>
  <CodeGroupItem>
    Contoh cURL di halaman ini mendapatkan token akses dari [masuk melalui CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication). Workload, seperti server, mengirimkan [token federasi](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#authenticate-from-your-workload) miliknya di header `Authorization` sebagai gantinya.

    ```bash cURL
    curl "https://api.anthropic.com/v1/user_profiles/eligibility_lists?policy=efs_edc_20261119&limit=1" \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -H "anthropic-beta: platform-efs-attestation-2026-11-05"
    ```
  </CodeGroupItem>

  ```bash CLI
  ant beta:user-profiles:eligibility-lists list \
    --policy efs_edc_20261119 \
    --limit 1 \
    --max-items 1
  ```

  ```python Python
  client = anthropic.Anthropic()

  page = client.beta.user_profiles.eligibility_lists.list(
      policy="efs_edc_20261119",
      limit=1,
  )

  for version in page.data:
      print(version.id, version.file.size_bytes, version.file.sha256)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const page = await client.beta.userProfiles.eligibilityLists.list({
    policy: "efs_edc_20261119",
    limit: 1
  });

  for (const version of page.data) {
    console.log(version.id, version.file.size_bytes, version.file.sha256);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.UserProfiles.EligibilityLists.List(
      new() { Policy = "efs_edc_20261119", Limit = 1 }
  );

  foreach (var version in page.Items)
  {
      Console.WriteLine($"{version.ID} {version.File.SizeBytes} {version.File.Sha256}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  page, err := client.Beta.UserProfiles.EligibilityLists.List(
  	context.Background(),
  	anthropic.BetaUserProfileEligibilityListListParams{
  		Policy: "efs_edc_20261119",
  		Limit:  anthropic.Int(1),
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for _, version := range page.Data {
  	fmt.Println(version.ID, version.File.SizeBytes, version.File.Sha256)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.userprofiles.eligibilitylists.EligibilityListListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = EligibilityListListParams.builder()
          .policy("efs_edc_20261119")
          .limit(1)
          .build();
      var page = client.beta().userProfiles().eligibilityLists().list(params);

      for (var version : page.data()) {
          IO.println(version.id() + " " + version.file().sizeBytes() + " " + version.file().sha256());
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $page = $client->beta->userProfiles->eligibilityLists->list(
      policy: 'efs_edc_20261119',
      limit: 1,
  );

  foreach ($page->getItems() as $version) {
      echo "{$version->id} {$version->file->sizeBytes} {$version->file->sha256}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  page = client.beta.user_profiles.eligibility_lists.list(
    policy: "efs_edc_20261119",
    limit: 1
  )

  page.data.each do |version|
    puts "#{version.id} #{version.file.size_bytes} #{version.file.sha256}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = EligibilityListListParams::new("efs_edc_20261119").limit(1);
  let lists = client.beta().user_profiles().eligibility_lists();
  let page = lists.list(params).await?;

  for version in page.data {
      let file = version.file;
      println!("{} {} {}", version.id, file.size_bytes, file.sha256);
  }
  ```
</CodeGroup>

Respons berisi versi terbaru:

```json
{
  "data": [
    {
      "type": "eligibility_list",
      "id": "elst_011CZkZEw1jJdr7oATSiWoB2",
      "policy": "efs_edc_20261119",
      "file": {
        "size_bytes": 8012345,
        "sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
      },
      "created_at": "2026-12-01T17:00:00Z"
    }
  ],
  "next_page": null
}
```

Jika permintaan ini mengembalikan error 404, periksa bahwa Anda telah menyetujui ketentuan. Periksa juga bahwa kredensial tersebut milik organisasi yang melayani pelanggan akhir Anda. Akses dapat memerlukan waktu beberapa menit. Jika error berlanjut, atau jika daftar `data` kosong, tanyakan kepada tim akun Anda.

Jika pelanggan akhir Anda [mengajukan permohonan langsung ke Anthropic](https://platform.claude.com/docs/id/manage-claude/user-profiles/end-customer-applications), Anda tidak mendapatkan daftar, sehingga error 404 memang sudah diperkirakan.

Kemudian, [unduh file versi tersebut](https://platform.claude.com/docs/id/api/beta/user_profiles/eligibility_lists/download) menggunakan `id` dari respons:

<CodeGroup>
  ```bash cURL
  curl -fsS https://api.anthropic.com/v1/user_profiles/eligibility_lists/elst_011CZkZEw1jJdr7oATSiWoB2/content \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: platform-efs-attestation-2026-11-05" \
    -o eligibility_list.csv
  ```

  ```bash CLI
  ant beta:user-profiles:eligibility-lists download \
    --eligibility-list-id elst_011CZkZEw1jJdr7oATSiWoB2 \
    --output eligibility_list.csv
  ```

  ```python Python
  client = anthropic.Anthropic()

  file = client.beta.user_profiles.eligibility_lists.download(
      "elst_011CZkZEw1jJdr7oATSiWoB2"
  )

  file.write_to_file("eligibility_list.csv")
  ```

  ```typescript TypeScript
  import { writeFile } from "node:fs/promises";

  const client = new Anthropic();

  const file = await client.beta.userProfiles.eligibilityLists.download(
    "elst_011CZkZEw1jJdr7oATSiWoB2"
  );

  await writeFile("eligibility_list.csv", file.body!);
  ```

  ```csharp C#
  AnthropicClient client = new();

  using var file = await client.Beta.UserProfiles.EligibilityLists.Download(
      "elst_011CZkZEw1jJdr7oATSiWoB2"
  );

  await using var source = await file.ReadAsStream();
  await using var destination = File.Create("eligibility_list.csv");
  await source.CopyToAsync(destination);
  ```

  ```go Go
  client := anthropic.NewClient()

  resp, err := client.Beta.UserProfiles.EligibilityLists.Download(
  	context.Background(),
  	"elst_011CZkZEw1jJdr7oATSiWoB2",
  	anthropic.BetaUserProfileEligibilityListDownloadParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }
  defer resp.Body.Close()

  out, err := os.Create("eligibility_list.csv")
  if err != nil {
  	log.Fatal(err)
  }
  defer out.Close()

  if _, err := io.Copy(out, resp.Body); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  try (var response = client.beta().userProfiles().eligibilityLists()
          .download("elst_011CZkZEw1jJdr7oATSiWoB2");
      var body = response.body()) {
      Files.copy(body, Path.of("eligibility_list.csv"), StandardCopyOption.REPLACE_EXISTING);
  }
  ```

  ```php PHP
  $client = new Client();

  $file = $client->beta->userProfiles->eligibilityLists->download(
      eligibilityListID: 'elst_011CZkZEw1jJdr7oATSiWoB2',
  );

  file_put_contents('eligibility_list.csv', $file);
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  file = client.beta.user_profiles.eligibility_lists.download("elst_011CZkZEw1jJdr7oATSiWoB2")

  IO.copy_stream(file, "eligibility_list.csv")
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let lists = client.beta().user_profiles().eligibility_lists();
  let file = lists.download("elst_011CZkZEw1jJdr7oATSiWoB2").await?;

  file.save_to("eligibility_list.csv").await?;
  ```
</CodeGroup>

Sebelum Anda menggunakan file, periksa bahwa ukuran dan hash SHA-256-nya cocok dengan `size_bytes` dan `sha256`. Jika salah satu nilai berbeda, unduh seluruh file lagi.

Jika unduhan mengembalikan error 404, cari versi terbaru lagi dan gunakan ID-nya. Organisasi Anda dapat mengunduh hingga lima kali per menit. Di luar batas itu, permintaan mengembalikan error 429, jadi tunggu 60 detik.

Pada kedua permintaan, error 403 berarti kredensial tidak memiliki [peran yang diperlukan oleh permintaan ini](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#before-you-begin). Setelah error 503, coba lagi.

## Cocokkan pelanggan akhir Anda

File ini memiliki baris header dan dua kolom: `legal_name` dan `domains`. Titik koma memisahkan domain-domain suatu perusahaan, dan beberapa perusahaan tidak memiliki domain.

Bandingkan domain dan nama resmi setiap pelanggan akhir dengan daftar di sistem Anda sendiri. Anda dapat menggunakan alat Anda sendiri atau skrip pencocokan dari tim akun Anda. Anda tidak mengirimkan nama pelanggan akhir Anda kepada Anthropic untuk pemeriksaan ini.

| Hasil | Kelayakan |
| ----- | ----- |
| Domain cocok. | Memenuhi syarat, jika nama resmi dalam daftar adalah perusahaan yang memiliki perjanjian dengan Anda. Jika tidak, tidak memenuhi syarat melalui daftar. |
| Hanya nama resmi yang cocok. | Memenuhi syarat setelah Anda memverifikasi bahwa itu adalah perusahaan yang memiliki perjanjian dengan Anda. |
| Tidak ada yang cocok. | Tidak memenuhi syarat melalui daftar. |

Saat Anda mencocokkan pelanggan akhir dengan daftar, ikuti aturan berikut:

* Gunakan domain utama perusahaan. Abaikan domain email pribadi, seperti `gmail.com`.
* Periksa setiap badan hukum secara terpisah, termasuk anak perusahaan dan lembaga pemerintah. Kecocokan pada induk perusahaan tidak mencakup entitas terkait kecuali Anthropic mengonfirmasinya secara tertulis.
* Catat ID versi daftar, tanggal, dan hasil untuk setiap pelanggan akhir. Anda memerlukan ID tersebut untuk [menandai setiap pelanggan akhir yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer).

Kecocokan saja tidak mengaktifkan ZDR. Untuk menawarkan ZDR kepada pelanggan akhir, Anda juga [menandai mereka sebagai memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer) dan [memisahkan lalu lintas mereka](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic). Pelanggan akhir tidak perlu melakukan apa pun.

Untuk pelanggan akhir yang tidak cocok, [terapkan kriteria apa pun yang disetujui Anthropic secara tertulis](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#if-you-check-without-the-list). Daftar ini berubah, jadi periksa mereka lagi [saat ada versi baru](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#when-theres-a-new-version).

## Pisahkan lalu lintas yang memenuhi syarat

Untuk model yang dicakup oleh ketentuan Anda, bagi lalu lintas menjadi dua kelompok:

* Kirimkan permintaan untuk **pelanggan akhir yang memenuhi syarat** melalui [workspace](https://platform.claude.com/docs/id/manage-claude/workspaces) dengan ZDR.
* Kirimkan permintaan untuk **pelanggan akhir yang tidak memenuhi syarat** melalui workspace terpisah dengan [retensi 30 hari](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#enable-30-day-retention-for-a-workspace).

Jika pelanggan akhir yang memenuhi syarat menyediakan Claude kepada pelanggan mereka sendiri, hanya penggunaan internal mereka yang dapat memperoleh ZDR. Kirimkan permintaan mereka yang lain melalui workspace dengan retensi 30 hari.

Cara Anda memisahkan kelompok-kelompok tersebut bergantung pada platform:

* **Claude API, Claude Platform on AWS, dan Claude Models on Google Cloud (Anthropic managed):** Gunakan workspace terpisah untuk setiap kelompok.
* **Amazon Bedrock:** Gunakan akun AWS terpisah untuk setiap kelompok, dan kirimkan ID akun setiap kelompok kepada tim akun Anthropic Anda.
* **Claude Models on Google Cloud (Google managed):** Gunakan proyek Google Cloud terpisah untuk setiap kelompok, dan kirimkan nomor proyek setiap kelompok kepada tim akun Anthropic Anda, dengan menyebutkan kelompok mana yang dilayani masing-masing.
* **Microsoft Foundry:** Gunakan langganan Azure terpisah untuk setiap kelompok, dengan pelanggan akhir yang memenuhi syarat berada di langganan yang [memiliki Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/microsoft-foundry-data-handling#legacy-zero-data-retention). Kirimkan ID langganan setiap kelompok kepada tim akun Anthropic Anda.

Tempatkan penggunaan Anda sendiri di workspace, akun, proyek, atau langganan ketiga. Jika Anda berencana mengadopsi [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview), gunakan [organisasi terpisah](https://support.claude.com/en/articles/9796807-create-and-manage-workspaces-in-the-claude-console#h_816b6c2559) untuk penggunaan Anda sendiri sebagai gantinya, sehingga Anda hanya memindahkan lalu lintas Anda satu kali. Rencanakan penyiapan organisasi tersebut bersama tim akun Anda sebelum Anda membuatnya, karena organisasi baru mungkin dimulai tanpa Legacy ZDR.

Dengan [Legacy ZDR](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope), menyetujui ketentuan di Verification Portal akan memberikan workspace Anda akses dengan ZDR ke model-model yang dicakup oleh ketentuan Anda.

<Warning>
  Saat akses aktif, akses tersebut mencakup setiap workspace tanpa retensi 30 hari di organisasi yang melayani pelanggan akhir Anda, termasuk Default Workspace. Jadi, siapkan workspace untuk pelanggan akhir yang tidak memenuhi syarat sebelum Anda mengirimkan permintaan mereka ke model-model ini.
</Warning>

Di platform cloud mana pun, hubungi tim akun Anthropic Anda sebelum Anda menyetujui ketentuan, karena mereka mungkin perlu menyiapkan akses terlebih dahulu. Sampai mereka mengonfirmasi bahwa ZDR sudah aktif di sana, jangan mengandalkannya atau memindahkan lalu lintas yang memenuhi syarat ke platform tersebut.

Di Amazon Bedrock, Claude Models on Google Cloud (Google managed), dan Microsoft Foundry, ZDR dapat mencakup seluruh akun, proyek, atau langganan. ZDR dapat aktif kapan saja setelah Anda menyetujui ketentuan. Jika pelanggan akhir yang tidak memenuhi syarat sudah menggunakan model-model ini di sana, pindahkan lalu lintas mereka sebelum Anda menyetujui atau segera jika Anda sudah menyetujui. Untuk model dengan tanggal yang lebih lambat dari Anthropic, Anda dapat memindahkan lalu lintas model tersebut paling lambat pada tanggal itu sebagai gantinya. Di Amazon Bedrock, Anda mungkin juga harus melakukan opt in di AWS setelah Anda menyetujui (lihat [Menyiapkan ZDR untuk pelanggan akhir Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles/offer-zero-data-retention?cloud=aws_bedrock#set-up-zdr)).

### Kecualikan proyek Google Cloud dari ZDR

Di Claude Models on Google Cloud (Google managed), ZDR dapat mencakup setiap proyek yang ditautkan ke perusahaan Anda, termasuk proyek yang Anda atau Anthropic tautkan setelah Anda menyetujui ketentuan. ZDR juga mungkin menjangkau model yang tidak dicakup oleh ketentuan Anda, dan pengaturan retensi data proyek di Google Cloud mungkin tidak mencegahnya. Anda tidak dapat membatalkan ZDR di sana, dan tim akun Anda mungkin juga tidak dapat melakukannya.

Jadi, gunakan proyek baru untuk permintaan yang seharusnya tidak mendapatkan ZDR, seperti saat pelanggan akhir yang tidak memenuhi syarat menggunakan model yang dicakup oleh ketentuan Anda. Siapkan proyek tersebut agar memenuhi [persyaratan retensi data 30 hari](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) dari model yang digunakannya. Minta tim akun Anthropic Anda untuk mengecualikan proyek tersebut dari ZDR, dan jangan [menautkannya di Verification Portal](https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal#link-an-aws-account-or-google-cloud-project) sampai mereka mengonfirmasi.

Sebelum Anda menyetujui ketentuan, Anda dapat meminta tim akun Anda untuk mengecualikan dari ZDR proyek tertaut yang digunakan oleh permintaan-permintaan ini sebagai gantinya. Seluruh proyek tersebut kemudian harus memenuhi persyaratan retensi yang sama. Tunggu konfirmasi mereka sebelum Anda menyetujui.

### Siapkan workspace

Untuk menyiapkan workspace di Claude API, Claude Platform on AWS, dan Claude Models on Google Cloud (Anthropic managed), ikuti langkah-langkah berikut:

<Steps>
  <Step title="Buat workspace">
    Minta admin organisasi untuk [membuat workspace](https://platform.claude.com/docs/id/manage-claude/workspaces#create-a-workspace) untuk setiap kelompok lalu lintas. Jangan gunakan Default Workspace untuk kelompok mana pun. Di Claude API, setiap pengguna yang peran organisasinya mengizinkan akses API dapat menggunakan Default Workspace.

    Workspace baru tidak menyalin pengaturan dari workspace lain. Sebelum Anda menggunakannya, periksa [batas pengeluaran dan batas laju](https://platform.claude.com/docs/id/manage-claude/workspaces#setting-workspace-limits) workspace tersebut dan, jika Anda menggunakan inferensi khusus AS, [pengaturan residensi data](https://platform.claude.com/docs/id/manage-claude/data-residency#workspace-level-restrictions) workspace tersebut. Jika Anda menandatangani ketentuan ZDR di luar portal, tanyakan kepada tim akun Anda sebelum Anda mengirimkan lalu lintas melalui workspace baru.
  </Step>

  <Step title="Aktifkan retensi 30 hari">
    <Warning>
      Jika [Business Associate Agreement (BAA)](https://support.claude.com/en/articles/15455031) Anda mencakup “protected health information” (informasi kesehatan yang dilindungi), atau PHI, hanya saat Anda menggunakan ZDR, jangan kirim PHI melalui workspace dengan retensi 30 hari.
    </Warning>

    Minta admin organisasi untuk [mengaktifkan retensi 30 hari](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#enable-30-day-retention-for-a-workspace) untuk workspace bagi pelanggan akhir yang tidak memenuhi syarat.

    Untuk menggunakan PHI dengan model yang [mewajibkan retensi 30 hari](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements), tanyakan kepada tim akun Anda tentang [organisasi yang siap HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness) yang terpisah. Jangan kirimkan PHI sampai mereka mengonfirmasi bahwa organisasi tersebut sudah siap.
  </Step>

  <Step title="Siapkan workload">
    Di Claude API, berikan workload Anda kredensial untuk setiap workspace yang digunakannya, seperti [token federasi akun layanan](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#service-accounts). Di Claude Models on Google Cloud (Anthropic managed) dan Claude Platform on AWS, [setiap permintaan menyebutkan workspace-nya](https://platform.claude.com/docs/id/manage-claude/workspaces#access-on-cloud-platforms) sebagai gantinya.

    Jika sebuah workload melayani lebih dari satu kelompok, minta workload tersebut memilih workspace untuk setiap permintaan berdasarkan hasil kelayakan Anda. Workload yang berganti workspace tidak dapat menjangkau beberapa sumber daya dari workspace lamanya, jadi periksa [sumber daya mana yang dicakup dalam workspace](https://platform.claude.com/docs/id/manage-claude/workspaces#api-keys-and-resource-scoping).
  </Step>

  <Step title="Uji setiap workspace">
    Di Claude API, kirimkan satu permintaan melalui setiap workspace. Sampai akses aktif, gunakan model yang tidak [mewajibkan retensi data](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Periksa bahwa [header respons `anthropic-workspace-id`](https://platform.claude.com/docs/id/manage-claude/workspaces#identify-the-workspace-behind-an-api-response) cocok dengan ID workspace tersebut.
  </Step>
</Steps>

### Periksa bahwa akses sudah aktif

Sebelum Anda memindahkan lalu lintas yang memenuhi syarat, periksa penyiapan Anda. Di Amazon Bedrock, Claude Models on Google Cloud (Google managed), dan Microsoft Foundry, tim akun Anthropic Anda yang mengonfirmasi bahwa akses sudah aktif. Di platform lainnya, pastikan pengaturan retensi dan kirimkan permintaan uji:

<Steps>
  <Step title="Pastikan pengaturan retensi">
    Minta admin organisasi untuk membuka halaman [Retensi data](https://platform.claude.com/data-controls/retention) di Claude Console. Jika halaman tersebut memiliki menu dropdown di bagian atas, pilih setiap workspace di sana.

    Pastikan bahwa workspace untuk pelanggan akhir yang tidak memenuhi syarat memiliki retensi data standar (30 hari) dan workspace untuk pelanggan akhir yang memenuhi syarat tidak. Pengaturan yang salah tidak mengembalikan error.
  </Step>

  <Step title="Kirimkan permintaan uji">
    Kirimkan satu permintaan melalui workspace untuk pelanggan akhir yang memenuhi syarat ke model yang dicakup oleh ketentuan Anda. Sampai akses aktif, permintaan tersebut mengembalikan error `404` atau error `400` yang dijelaskan di [Persyaratan retensi data khusus model](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Jangan aktifkan retensi 30 hari di workspace tersebut untuk menghilangkan error.
  </Step>
</Steps>

Jika error berlanjut atau workspace tersebut memiliki retensi data standar, hubungi tim akun Anda.

Saat akses aktif, [tandai pelanggan akhir yang memenuhi syarat](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer), lalu pindahkan lalu lintas mereka ke workspace dengan ZDR. Jangan memberi tahu pelanggan akhir bahwa ZDR berlaku sampai akses aktif dan Anda telah mencatat bahwa mereka memenuhi syarat, menandai mereka, dan memindahkan lalu lintas mereka.

## Tandai setiap pelanggan akhir yang memenuhi syarat

Untuk menawarkan ZDR kepada pelanggan akhir, tandai mereka sebagai memenuhi syarat pada profil pengguna mereka. Tanda hanya mencakup pelanggan akhir yang Anda periksa, jadi jangan gunakan ulang profil pengguna mereka untuk siapa pun lainnya.

Dengan menandai pelanggan akhir, Anda memberi tahu Anthropic bahwa Anda telah menetapkan kelayakan mereka sebagaimana diwajibkan oleh ketentuan Anda. Jika ketentuan Anda mewajibkan catatan, Anda juga memberi tahu Anthropic bahwa Anda menyimpannya, dan Anthropic mungkin mengaudit catatan tersebut.

[Perbarui profil pengguna](https://platform.claude.com/docs/id/api/beta/user_profiles/update) dengan `POST /v1/user_profiles/{id}`. Di `policy_attestations`, atur `efs_edc_20261119` ke `{"type": "list", "eligibility_list_id": "elst_..."}`, dengan ID versi yang Anda gunakan untuk pencocokan. Kunci lain di `policy_attestations` tetap seperti semula.

Untuk pelanggan akhir yang memenuhi kriteria yang disetujui Anthropic secara tertulis, atur `efs_edc_20261119` ke `{"type": "policy"}` sebagai gantinya.

Dalam contoh, ganti kedua ID dengan ID Anda sendiri. Di header `anthropic-beta`, kirimkan beta `platform-efs-attestation-2026-11-05` dan jangan kirimkan beta apa pun yang namanya diawali dengan `user-profiles-`. Di SDK dan CLI, panggil metode beta dan teruskan sendiri beta tersebut:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/user_profiles/uprof_011CZkZCu8hGbp5mYRQgUmz9 \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: platform-efs-attestation-2026-11-05" \
    -H "content-type: application/json" \
    -d '{
      "policy_attestations": {
        "efs_edc_20261119": {
          "type": "list",
          "eligibility_list_id": "elst_011CZkZEw1jJdr7oATSiWoB2"
        }
      }
    }'
  ```

  ```bash CLI
  ant beta:user-profiles update \
    --user-profile-id uprof_011CZkZCu8hGbp5mYRQgUmz9 \
    --beta platform-efs-attestation-2026-11-05 <<YAML
  policy_attestations:
    efs_edc_20261119:
      type: list
      eligibility_list_id: elst_011CZkZEw1jJdr7oATSiWoB2
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  profile = client.beta.user_profiles.update(
      "uprof_011CZkZCu8hGbp5mYRQgUmz9",
      policy_attestations={
          "efs_edc_20261119": {
              "type": "list",
              "eligibility_list_id": "elst_011CZkZEw1jJdr7oATSiWoB2",
          },
      },
      betas=["platform-efs-attestation-2026-11-05"],
  )

  print(profile.policy_attestations)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const profile = await client.beta.userProfiles.update("uprof_011CZkZCu8hGbp5mYRQgUmz9", {
    policy_attestations: {
      efs_edc_20261119: {
        type: "list",
        eligibility_list_id: "elst_011CZkZEw1jJdr7oATSiWoB2"
      }
    },
    betas: ["platform-efs-attestation-2026-11-05"]
  });

  console.log(profile.policy_attestations);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.UserProfiles;

  AnthropicClient client = new();

  var profile = await client.Beta.UserProfiles.Update(
      "uprof_011CZkZCu8hGbp5mYRQgUmz9",
      new()
      {
          PolicyAttestations = new Dictionary<string, BetaUserProfilePolicyAttestationParams?>
          {
              ["efs_edc_20261119"] = new BetaUserProfilePolicyAttestationListMatch(
                  "elst_011CZkZEw1jJdr7oATSiWoB2"
              ),
          },
          Betas = ["platform-efs-attestation-2026-11-05"],
      }
  );

  Console.WriteLine(profile.PolicyAttestations["efs_edc_20261119"]);
  ```

  ```go Go
  client := anthropic.NewClient()

  profile, err := client.Beta.UserProfiles.Update(
  	context.Background(),
  	"uprof_011CZkZCu8hGbp5mYRQgUmz9",
  	anthropic.BetaUserProfileUpdateParams{
  		PolicyAttestations: map[string]anthropic.BetaUserProfilePolicyAttestationParamsUnion{
  			"efs_edc_20261119": anthropic.BetaUserProfilePolicyAttestationParamsOfList(
  				"elst_011CZkZEw1jJdr7oATSiWoB2",
  			),
  		},
  		Betas: []anthropic.AnthropicBeta{"platform-efs-attestation-2026-11-05"},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(profile.PolicyAttestations["efs_edc_20261119"].RawJSON())
  ```

  ```java Java
  import com.anthropic.core.JsonValue;
  import com.anthropic.models.beta.userprofiles.UserProfileUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var attestations = UserProfileUpdateParams.PolicyAttestations.builder()
          .putAdditionalProperty("efs_edc_20261119", JsonValue.from(Map.of(
              "type", "list",
              "eligibility_list_id", "elst_011CZkZEw1jJdr7oATSiWoB2")))
          .build();
      var params = UserProfileUpdateParams.builder()
          .policyAttestations(attestations)
          .addBeta("platform-efs-attestation-2026-11-05")
          .build();
      var profile = client.beta().userProfiles().update("uprof_011CZkZCu8hGbp5mYRQgUmz9", params);

      IO.println(profile.policyAttestations());
  }
  ```

  ```php PHP
  use Anthropic\Beta\UserProfiles\BetaUserProfilePolicyAttestationListMatch;

  $client = new Client();

  $profile = $client->beta->userProfiles->update(
      userProfileID: 'uprof_011CZkZCu8hGbp5mYRQgUmz9',
      policyAttestations: [
          'efs_edc_20261119' => BetaUserProfilePolicyAttestationListMatch::with(
              eligibilityListID: 'elst_011CZkZEw1jJdr7oATSiWoB2',
          ),
      ],
      betas: ['platform-efs-attestation-2026-11-05'],
  );

  echo json_encode($profile->policyAttestations, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  profile = client.beta.user_profiles.update(
    "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    policy_attestations: {
      efs_edc_20261119: {
        type: :list,
        eligibility_list_id: "elst_011CZkZEw1jJdr7oATSiWoB2"
      }
    },
    betas: ["platform-efs-attestation-2026-11-05"]
  )

  puts profile.policy_attestations
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::{
          AnthropicBeta,
          user_profiles::{BetaUserProfilePolicyAttestationParams, UserProfileUpdateParams},
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let attestation = BetaUserProfilePolicyAttestationParams::list("elst_011CZkZEw1jJdr7oATSiWoB2");
      let params = UserProfileUpdateParams::new("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .policy_attestations([("efs_edc_20261119", attestation)])
          .add_beta(AnthropicBeta::PlatformEfsAttestation2026_11_05);
      let profile = client.beta().user_profiles().update(params).await?;

      println!("{:#?}", profile.policy_attestations);
      Ok(())
  }
  ```
</CodeGroup>

Respons menampilkan tanda di `policy_attestations`. Untuk membacanya nanti, ambil profil pengguna dengan header beta yang sama.

Kemudian, [kirimkan ID profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#attribute-each-request) pada setiap permintaan untuk pelanggan akhir ini.

Jika pembaruan gagal, periksa statusnya:

| Status | Artinya |
| ----- | ----- |
| `400` | Header beta tidak ada. |
| `400` | ID `elst_` bukan versi yang diterbitkan, atau merupakan [versi yang sudah dihentikan](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#when-theres-a-new-version). |
| `400` | Organisasi Anda tidak memiliki akses ke daftar. |
| `400` | Anda mengirimkan nilai `policy`, tetapi organisasi Anda harus menyebutkan versi daftar. |
| `403` | Kredensial tidak memiliki [peran yang diperlukannya](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests#which-role-a-credential-needs). |
| `403` | Organisasi Anda tidak dapat menandai pelanggan akhir. Periksa hal yang sama seperti untuk [error 404 pada daftar](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#download-with-the-api). |
| `503` | Anthropic tidak dapat memeriksa akses Anda. Coba lagi. |

## Aturan dan kasus khusus

### Jika Anda tidak memiliki Legacy ZDR

Untuk mengetahui apakah Anda memiliki Legacy ZDR, periksa pengaturan workspace baru di halaman [Retensi data](https://platform.claude.com/data-controls/retention). Tanpa Legacy ZDR, workspace Anda memiliki retensi data standar, dan menyetujui ketentuan saja tidak mengubah hal tersebut. Tanyakan kepada tim akun Anda tentang cara mendapatkan Legacy ZDR sebelum Anda memisahkan lalu lintas.

### Jika organisasi Anda ditautkan

Untuk organisasi yang ditautkan di portal, setujui ketentuan sekali di salah satu organisasi yang berada di Claude API. Hal itu mencakup setiap organisasi tertaut yang tidak [siap HIPAA](https://platform.claude.com/docs/id/manage-claude/api-and-data-retention#hipaa-readiness) dan diatur ke [**Customer use**](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps). Untuk organisasi di platform cloud, minta tim akun Anda memeriksa pengaturan tersebut.

Orang yang menyetujui harus merupakan admin dari setiap organisasi yang ditautkan, kecuali organisasi di Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), atau Microsoft Foundry.

### Jika pengguna akhir Anda tidak dapat mengarahkan atau memberikan prompt ke model

Pengguna akhir adalah orang-orang di luar perusahaan Anda yang menggunakan produk atau layanan Anda. Jika mereka tidak dapat mengarahkan atau memberikan prompt ke model, [klasifikasikan setiap penawaran](https://platform.claude.com/docs/id/manage-claude/user-profiles/promptable-offerings#classify-an-offering) dalam produk Anda. Jika tim akun Anda mengonfirmasi bahwa Anda hanya memiliki penawaran non-promptable, Anda tidak memerlukan Platform Zero Data Retention terms untuk penawaran tersebut. Selain itu, tanyakan kepada tim akun Anda bagaimana pemeriksaan ini berlaku, cara memisahkan lalu lintas, dan berapa banyak profil pengguna yang Anda perlukan.

### Saat ada versi baru

Anthropic dapat menambahkan perusahaan ke daftar dan menghapus perusahaan dari daftar, dan setiap perubahan merupakan versi baru. Untuk mengetahui apakah ada versi baru, ulangi permintaan pertama di [Unduh daftar dengan API](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#download-with-the-api). Kemudian, bandingkan ID dengan yang Anda miliki. Saat ID berubah, unduh file baru dan gunakan untuk pelanggan akhir yang belum Anda tandai.

Anthropic juga dapat menghentikan suatu versi. Jika Anda mengirimkan ID versi yang sudah dihentikan untuk menandai pelanggan akhir, permintaan mengembalikan error `400`. Cocokkan pelanggan akhir dengan versi terbaru dan tandai mereka dengan ID versi tersebut.

Versi baru atau versi yang sudah dihentikan tidak mengubah tanda yang telah Anda buat, jadi Anda tidak perlu mengirimkannya lagi. Pelanggan akhir yang memenuhi syarat saat Anda pertama kali melayani mereka dengan ZDR tetap memenuhi syarat, meskipun mereka dihapus dari daftar. Hal itu berlaku kecuali Anthropic memberi tahu Anda sebaliknya. Untuk Claude Opus 5.6, pelanggan akhir harus memenuhi syarat saat Anda pertama kali melayani mereka dengan ZDR pada atau setelah 1 Februari 2027.

Untuk mengakhiri ZDR bagi pelanggan akhir, hentikan pengiriman permintaan mereka dengan ZDR. [Hapus tanda mereka](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#remove-a-mark) hanya jika mereka tidak juga [memiliki Enterprise Frontier Safeguards melalui Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-with-zdr).

### Jika Anda mengganti profil pengguna

Profil pengguna pelanggan akhir seharusnya tidak berubah. Jika Anda perlu mengubahnya, jangan mengubahnya lebih dari sekali dalam periode 30 hari mana pun. [Tandai profil pengguna baru](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer) sebelum Anda mengirimkan ID-nya.

### Jika Anda perlu menghapus tanda

Pertama, hentikan pengiriman permintaan pelanggan akhir tersebut dengan ZDR. Menghapus tanda tidak melakukan hal ini untuk Anda. Kemudian, perbarui profil pengguna dengan beta yang sama yang Anda gunakan untuk [menandai pelanggan akhir](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer), dan atur `efs_edc_20261119` ke `null`:

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/user_profiles/uprof_011CZkZCu8hGbp5mYRQgUmz9 \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: platform-efs-attestation-2026-11-05" \
    -H "content-type: application/json" \
    -d '{
      "policy_attestations": {
        "efs_edc_20261119": null
      }
    }'
  ```

  ```bash CLI
  ant beta:user-profiles update \
    --user-profile-id uprof_011CZkZCu8hGbp5mYRQgUmz9 \
    --beta platform-efs-attestation-2026-11-05 <<YAML
  policy_attestations:
    efs_edc_20261119: null
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  profile = client.beta.user_profiles.update(
      "uprof_011CZkZCu8hGbp5mYRQgUmz9",
      policy_attestations={"efs_edc_20261119": None},
      betas=["platform-efs-attestation-2026-11-05"],
  )

  print(profile.policy_attestations)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const profile = await client.beta.userProfiles.update("uprof_011CZkZCu8hGbp5mYRQgUmz9", {
    policy_attestations: { efs_edc_20261119: null },
    betas: ["platform-efs-attestation-2026-11-05"]
  });

  console.log(profile.policy_attestations);
  ```

  ```csharp C#
  using System.Text.Json;
  using Anthropic.Models.Beta.UserProfiles;

  AnthropicClient client = new();

  var profile = await client.Beta.UserProfiles.Update(
      "uprof_011CZkZCu8hGbp5mYRQgUmz9",
      new()
      {
          PolicyAttestations = new Dictionary<string, BetaUserProfilePolicyAttestationParams?>
          {
              ["efs_edc_20261119"] = null,
          },
          Betas = ["platform-efs-attestation-2026-11-05"],
      }
  );

  Console.WriteLine(JsonSerializer.Serialize(profile.PolicyAttestations));
  ```

  ```go Go
  client := anthropic.NewClient()

  profile, err := client.Beta.UserProfiles.Update(
  	context.Background(),
  	"uprof_011CZkZCu8hGbp5mYRQgUmz9",
  	anthropic.BetaUserProfileUpdateParams{
  		PolicyAttestations: map[string]anthropic.BetaUserProfilePolicyAttestationParamsUnion{
  			"efs_edc_20261119": param.NullStruct[anthropic.BetaUserProfilePolicyAttestationParamsUnion](),
  		},
  		Betas: []anthropic.AnthropicBeta{"platform-efs-attestation-2026-11-05"},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(profile.JSON.PolicyAttestations.Raw())
  ```

  ```java Java
  import com.anthropic.core.JsonNull;
  import com.anthropic.models.beta.userprofiles.UserProfileUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var attestations = UserProfileUpdateParams.PolicyAttestations.builder()
          .putAdditionalProperty("efs_edc_20261119", JsonNull.of())
          .build();
      var params = UserProfileUpdateParams.builder()
          .policyAttestations(attestations)
          .addBeta("platform-efs-attestation-2026-11-05")
          .build();
      var profile = client.beta().userProfiles().update("uprof_011CZkZCu8hGbp5mYRQgUmz9", params);

      IO.println(profile.policyAttestations());
  }
  ```

  ```php PHP
  $client = new Client();

  $profile = $client->beta->userProfiles->update(
      userProfileID: 'uprof_011CZkZCu8hGbp5mYRQgUmz9',
      policyAttestations: ['efs_edc_20261119' => null],
      betas: ['platform-efs-attestation-2026-11-05'],
  );

  echo json_encode($profile->policyAttestations, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  profile = client.beta.user_profiles.update(
    "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    policy_attestations: {
      efs_edc_20261119: nil
    },
    betas: ["platform-efs-attestation-2026-11-05"]
  )

  puts profile.policy_attestations
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::{AnthropicBeta, user_profiles::UserProfileUpdateParams},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let params = UserProfileUpdateParams::new("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .policy_attestations([("efs_edc_20261119", None)])
          .add_beta(AnthropicBeta::PlatformEfsAttestation2026_11_05);
      let profile = client.beta().user_profiles().update(params).await?;

      println!("{:#?}", profile.policy_attestations);
      Ok(())
  }
  ```
</CodeGroup>

Respons tidak lagi menampilkan `efs_edc_20261119` di `policy_attestations`.
