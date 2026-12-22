---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: b2cf7ae3463d04e2ef75b0f7ce4b8542ea6fed1b77c9beb9dd943b452ab5b2cf
---

---
title: API Safety Cases
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api
description: Cantumkan, baca, dan tanggapi Safety Cases melalui HTTP dengan Compliance API.
featureMetadata:
  status: beta
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-mythos-preview
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-haiku-4-5-20251001
    - claude-opus-4-8
    - claude-opus-4-7
    - claude-opus-4-6
    - claude-sonnet-4-6
    - claude-opus-4-5-20251101
  supportedPlatforms:
    Claude API: beta
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
---

Misalkan Anthropic mengirimkan Safety Case kepada Anda, dan tim Anda memiliki 7 hari kalender untuk mengetahuinya, menyelidikinya, dan menanggapinya. Dengan API Safety Cases, alat Anda sendiri dapat menemukan setiap Safety Case baru, membaca pesan yang ditandai di dalamnya, dan mengirimkan tanggapan tim Anda.

API ini sedang dalam beta dan merupakan bagian dari [Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api). Untuk mempelajari Safety Cases mana yang Anda dapatkan dan cara tim Anda meninjaunya, lihat [Tinjau Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases).

<Warning>
  Enterprise Frontier Safeguards berada dalam tahap beta. Fitur ini tersedia berdasarkan perjanjian Anda dengan Anthropic, seperti ketentuan Internal use only, [Ketentuan Layanan Komersial](https://www.anthropic.com/legal/commercial-terms), dan [Ketentuan Khusus Layanan](https://www.anthropic.com/legal/service-specific-terms).
</Warning>

## Dapatkan akses

Untuk mendapatkan akses ke API Safety Cases:

<Where cloud="claude" label="Claude Platform">

1. **Aktifkan Compliance API.** Jika nonaktif, lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api).
2. **Buat kunci Admin API Console.** Selama API Safety Cases tersedia untuk organisasi Anda, setiap kunci seperti itu yang Anda buat mendapatkan akses ke API tersebut. Karena itu, batasi siapa yang dapat membuat dan memegang kunci-kunci ini. Sebagai admin organisasi, ikuti [Membuat kunci untuk organisasi Claude Console](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#create-a-key-for-a-claude-console-organization). Tidak ada scope yang perlu dipilih.

Kunci mendapatkan akses ini hanya jika Anda membuatnya saat API tersebut tersedia untuk organisasi Anda. Kunci yang dibuat sebelumnya tidak akan pernah mendapatkannya.

Untuk menguji kunci tersebut, atur `ANTHROPIC_ADMIN_KEY` ke kunci tersebut dan [tampilkan daftar Safety Cases Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#poll):

| Respons | Artinya dan yang perlu dilakukan |
| ----- | ----- |
| 200, bahkan dengan daftar kosong | Kunci Anda dapat menampilkan daftar Safety Cases. |
| 401, 403, atau 404 | Kunci Anda tidak dapat menampilkan daftar Safety Cases. Periksa bahwa Anda mengirimkan kunci tersebut secara utuh, lalu buat kunci Admin API Console lain dan coba lagi. |
| 403 atau 404 dengan kunci baru | API tidak tersedia untuk organisasi Anda. |
| 403, setelah organisasi Anda bergabung dengan organisasi induk | Kunci yang Anda buat sebelum itu kehilangan akses. Buat kunci Admin API Console lain. |

Hapus kunci Admin API Console yang tidak Anda perlukan.

Kunci tersebut hanya menjangkau Safety Cases milik organisasinya sendiri, bahkan di bawah organisasi induk. Kunci ini juga melakukan [semua hal lain yang dilakukan kunci Admin API Console](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#what-a-console-admin-api-key-works-with), seperti mengelola anggota. Kunci ini mendapatkan scope berikut secara otomatis:

| Scope | Yang diizinkan |
| ----- | ----- |
| `read:compliance_review_cases` | Mencantumkan dan membaca Safety Cases serta Safety Notices, yang tidak pernah memuat prompt atau respons suatu pesan. |
| `write:compliance_review_cases` | Menanggapi Safety Case. |

Untuk [membaca pesan yang ditandai](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-a-message), dapatkan token akses.

Beberapa kunci lain dapat membaca Safety Cases, Safety Notices, atau pesan yang ditandai:

* **Safety Cases dan Safety Notices:** Di tempat API tersedia, kunci dengan [`read:org_audit`](https://platform.claude.com/docs/id/manage-claude/enterprise-admin-api-key-scopes#across-several-apis) hanya dapat membaca Safety Cases dan Safety Notices milik organisasinya sendiri. Kunci tersebut hanya dapat melakukannya jika organisasi tersebut memiliki organisasi induk.
* **Pesan yang ditandai:** Di beberapa organisasi, kunci dengan `read:org_audit` juga dapat membaca pesan yang ditandai, begitu pula kunci dengan `read:compliance_user_data`. Beberapa kunci ini menjangkau pesan yang ditandai dari setiap organisasi di bawah organisasi induknya.

</Where>

<Where cloud="aws" label="Claude Platform on AWS">

1. **Aktifkan Compliance API.** Jika nonaktif, lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api).
2. **Izinkan tindakan IAM.** Principal IAM yang memanggil memerlukan [tindakan IAM untuk Safety Cases](https://platform.claude.com/docs/id/api/claude-platform-on-aws-iam-actions#safety-cases) dan [dua tindakan AWS STS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#iam-policies) yang diperlukan setiap pemanggil. Tindakan Safety Case mencakup setiap workspace, jadi batasi siapa yang mendapatkannya.
3. **Pilih base URL.** Gunakan [base URL](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#making-requests) wilayah mana pun, karena masing-masing mengembalikan Safety Cases dari setiap wilayah.
4. **Lakukan autentikasi dengan [kredensial AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#authentication) Anda.** Anda tidak memerlukan header `anthropic-workspace-id`.
5. **Sesuaikan contoh.** Contoh di halaman ini mengirimkan kredensial Claude API ke `https://api.anthropic.com`. Gunakan kredensial dan base URL Anda sendiri di setiap contoh, seperti yang dilakukan contoh di [Membuat permintaan di Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#making-requests).

Untuk menguji akses Anda, [tampilkan daftar Safety Cases Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#poll). Respons 200 berarti Anda dapat menampilkan daftarnya, bahkan jika daftarnya kosong.

</Where>

<Where cloud="gcp" label="Claude Models on Google Cloud (Anthropic managed)">

1. **Aktifkan Compliance API.** Jika nonaktif, lihat [Menyiapkan Compliance API](https://platform.claude.com/docs/id/manage-claude/compliance-api-access#set-up-the-compliance-api).
2. **Berikan izin IAM.** Pemanggil memerlukan [izin untuk Safety Cases](https://platform.claude.com/docs/id/api/claude-models-on-google-cloud-anthropic-managed-iam-permissions#compliance), yang disertakan dalam `roles/claude.admin`. Izin tersebut mencakup setiap workspace, jadi batasi siapa yang mendapatkannya.
3. **Gunakan [base URL tanpa workspace](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests).** Tambahkan path API ke URL tersebut, seperti `/v1/compliance/review/cases`.
4. **Lakukan autentikasi dengan [kredensial Google Cloud](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#authentication) Anda.**
5. **Sesuaikan contoh.** Contoh di halaman ini mengirimkan kredensial Claude API ke `https://api.anthropic.com`. Gunakan kredensial dan base URL Anda sendiri di setiap contoh, seperti yang dilakukan contoh di [Melakukan permintaan di Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests).

Untuk menguji akses Anda, [tampilkan daftar Safety Cases Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#poll). Respons 200 berarti Anda dapat menampilkan daftarnya, bahkan jika daftarnya kosong.

</Where>

Kirimkan header [`anthropic-version`](https://platform.claude.com/docs/id/api/versioning) pada setiap permintaan. Jika permintaan gagal, lihat [Pemecahan masalah API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting).

## Polling untuk Safety Cases

Periksa API Safety Cases secara berkala untuk Safety Cases baru, agar Anda dapat menanggapinya dengan segera.

Pada eksekusi pertama Anda, jangan sertakan `updated_at[gte]`. Kemudian, simpan `updated_at` terbesar yang telah Anda baca, dan kirimkan sebagai `updated_at[gte]` pada eksekusi berikutnya:

<CodeGroup>
  ```bash cURL
  curl --fail-with-body -sS -G \
    "https://api.anthropic.com/v1/compliance/review/cases" \
    --data-urlencode "updated_at[gte]=2026-11-23T18:15:34Z" \
    -d "order_by=updated_at" \
    -d "order=asc" \
    -d "limit=100" \
    -H "x-api-key: $ANTHROPIC_ADMIN_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  # Mengambil halaman berikutnya sesuai kebutuhan, jadi `--limit` menentukan ukuran halaman, bukan total.
  ANTHROPIC_API_KEY="$ANTHROPIC_ADMIN_KEY" ant beta:compliance:review:cases list \
    --updated-at-gte 2026-11-23T18:15:34Z \
    --order-by updated_at \
    --order asc \
    --limit 100
  ```

  ```python Python
  client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_ADMIN_KEY"])

  cases = client.beta.compliance.review.cases.list(
      updated_at_gte="2026-11-23T18:15:34Z",
      order_by="updated_at",
      order="asc",
      limit=100,
  )

  # Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
  for case in cases:
      print(case.id, case.status.type, case.updated_at)
  ```

  ```typescript TypeScript
  const client = new Anthropic({ apiKey: process.env.ANTHROPIC_ADMIN_KEY });

  const cases = await client.beta.compliance.review.cases.list({
    "updated_at[gte]": "2026-11-23T18:15:34Z",
    order_by: "updated_at",
    order: "asc",
    limit: 100
  });

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
  for await (const reviewCase of cases) {
    console.log(reviewCase.id, reviewCase.status.type, reviewCase.updated_at);
  }
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Compliance.Review;
  using Anthropic.Models.Beta.Compliance.Review.Cases;

  AnthropicClient client = new() { ApiKey = Environment.GetEnvironmentVariable("ANTHROPIC_ADMIN_KEY") };

  var page = await client.Beta.Compliance.Review.Cases.List(
      new()
      {
          UpdatedAtGte = DateTimeOffset.Parse("2026-11-23T18:15:34Z"),
          OrderBy = BetaComplianceReviewCaseOrderBy.UpdatedAt,
          Order = BetaComplianceReviewOrder.Asc,
          Limit = 100,
      }
  );

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
  await foreach (var reviewCase in page.Paginate())
  {
      Console.WriteLine($"{reviewCase.ID} {reviewCase.Status.Type.Raw()} {reviewCase.UpdatedAt}");
  }
  ```

  ```go Go
  client := anthropic.NewClient(option.WithAPIKey(os.Getenv("ANTHROPIC_ADMIN_KEY")))

  cases := client.Beta.Compliance.Review.Cases.ListAutoPaging(
  	context.Background(),
  	anthropic.BetaComplianceReviewCaseListParams{
  		UpdatedAtGte: anthropic.Time(time.Date(2026, time.November, 23, 18, 15, 34, 0, time.UTC)),
  		OrderBy:      anthropic.BetaComplianceReviewCaseOrderByUpdatedAt,
  		Order:        anthropic.BetaComplianceReviewOrderAsc,
  		Limit:        anthropic.Int(100),
  	},
  )

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
  for cases.Next() {
  	reviewCase := cases.Current()
  	fmt.Println(reviewCase.ID, reviewCase.Status.Type, reviewCase.UpdatedAt)
  }
  if err := cases.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.compliance.review.BetaComplianceReviewOrder;
  import com.anthropic.models.beta.compliance.review.cases.BetaComplianceReviewCaseOrderBy;
  import com.anthropic.models.beta.compliance.review.cases.CaseListParams;
  import java.time.OffsetDateTime;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .apiKey(System.getenv("ANTHROPIC_ADMIN_KEY"))
          .build();

      var params = CaseListParams.builder()
          .updatedAtGte(OffsetDateTime.parse("2026-11-23T18:15:34Z"))
          .orderBy(BetaComplianceReviewCaseOrderBy.UPDATED_AT)
          .order(BetaComplianceReviewOrder.ASC)
          .limit(100)
          .build();
      var cases = client.beta().compliance().review().cases().list(params);

      // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
      for (var reviewCase : cases.autoPager()) {
          IO.println(reviewCase.id() + " " + reviewCase.status().type() + " " + reviewCase.updatedAt());
      }
  }
  ```

  ```php PHP
  $client = new Client(apiKey: getenv('ANTHROPIC_ADMIN_KEY') ?: null);

  $cases = $client->beta->compliance->review->cases->list(
      updatedAtGte: new \DateTimeImmutable('2026-11-23T18:15:34Z'),
      orderBy: 'updated_at',
      order: 'asc',
      limit: 100,
  );

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
  foreach ($cases->pagingEachItem() as $case) {
      echo $case->id, ' ', $case->status->type, ' ', $case->updatedAt->format(\DateTimeInterface::ATOM), PHP_EOL;
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new(api_key: ENV.fetch("ANTHROPIC_ADMIN_KEY"))

  cases = client.beta.compliance.review.cases.list(
    updated_at_gte: Time.utc(2026, 11, 23, 18, 15, 34),
    order_by: :updated_at,
    order: :asc,
    limit: 100
  )

  # Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
  cases.auto_paging_each do |review_case|
    puts "#{review_case.id} #{review_case.status.type} #{review_case.updated_at}"
  end
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  use anthropic::{
      ClientBuilder, Timestamp,
      types::beta::compliance::review::{
          BetaComplianceReviewOrder,
          cases::{BetaComplianceReviewCaseOrderBy, CaseListParams},
      },
  };

  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      let admin_key = std::env::var("ANTHROPIC_ADMIN_KEY")?;
      let client = ClientBuilder::from_env().api_key(admin_key).build()?;

      let review = client.beta().compliance().review();
      let params = CaseListParams::new()
          .updated_at_gte("2026-11-23T18:15:34Z".parse::<Timestamp>()?)
          .order_by(BetaComplianceReviewCaseOrderBy::UpdatedAt)
          .order(BetaComplianceReviewOrder::Asc)
          .limit(100);

      // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
      let mut cases = review.cases().list(params).auto_pager();
      while let Some(case) = cases.try_next().await? {
          println!("{} {} {}", case.id, case.status.kind(), case.updated_at);
      }
      Ok(())
  }
  ```
</CodeGroup>

```json Response
{
  "data": [
    {
      "type": "compliance_review_case",
      "id": "rvc_01Hq3Zt8KpWv5NcR2yLbXs7D",
      "organization_id": "abcdef01-2345-6789-abcd-ef0123456789",
      "status": { "type": "open" },
      "created_at": "2026-11-23T18:42:07.106255Z",
      "updated_at": "2026-11-23T18:42:07.106255Z",
      "workspace_id": "wrkspc_01AbCdEfGhJkLmNpQrStUvWx",
      "policy_categories": ["cyber"],
      "enforcement_action": null,
      "transcripts": [
        {
          "item_id": "msg_01XFDUDYJgAACzvnptvVoYEL",
          "user_profile_id": null
        }
      ]
    }
  ],
  "next_page": null
}
```

Permintaan ini mengembalikan Safety Cases yang dibuka, ditutup, atau mendapatkan Safety Notice sejak waktu tersebut. Untuk membaca satu Safety Case, kirimkan `GET /v1/compliance/review/cases/{case_id}`.

Ikuti rekomendasi berikut saat Anda membangun tugas polling:

* **Baca setiap halaman.** Untuk membaca halaman berikutnya, kirimkan `next_page` sebagai `page` hingga permintaan mengembalikan `next_page` sebagai `null`. Halaman dapat berisi sedikit item atau kosong meskipun `next_page` diatur.
* **Jangan simpan `next_page` di antara eksekusi.** Nilai ini hanya berfungsi dalam satu hasil daftar, dan API menolaknya dengan error 400 jika filter atau urutannya berbeda.
* **Perbarui salinan setiap Safety Case Anda berdasarkan `id`.** API juga mengembalikan Safety Cases yang sedikit lebih lama dari waktu yang Anda kirimkan, dan mengembalikannya lagi ketika Safety Case ditutup atau mendapatkan Safety Notice.
* **Filter berdasarkan `updated_at`, bukan `created_at`.** Filter berdasarkan `created_at` akan melewatkan Safety Case yang ditutup atau mendapatkan Safety Notice setelah Anda pertama kali membacanya, dan dapat melewatkan Safety Case baru.

Safety Case yang ditutup memiliki `status.type` yang diatur ke `closed`, dan `status.reason.type` menyebutkan alasannya:

| `status.reason.type` | Artinya |
| ----- | ----- |
| `responded` | Anthropic telah menerima tanggapan Anda. |
| `window_ended` | Anthropic tidak menerima tanggapan yang valid dalam 7 hari kalender sejak `created_at`. |
| `ended_by_anthropic` | Anthropic mengakhiri Safety Case sebelum itu. |

Anthropic dapat menambahkan field, nilai `policy_categories`, tipe `enforcement_action`, dan alasan penutupan, jadi terimalah field, nilai, tipe, dan alasan yang tidak Anda kenali.

### Polling untuk Safety Notices

Safety Notice adalah pesan dari Anthropic tentang satu atau beberapa Safety Cases Anda, atau tentang organisasi Anda secara keseluruhan. Safety Notice dapat meminta jawaban sebelum waktu tertentu. `kind.type`-nya menyebutkan jenis Safety Notice tersebut:

| `kind.type` | Artinya |
| ----- | ----- |
| `response_requested` | Permintaan untuk menanggapi. Untuk menjawab, [tanggapi Safety Case](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#respond). |
| `warning` | Peringatan. |
| `question` | Pertanyaan. Untuk menjawab, hubungi tim akun Anthropic Anda. |

Anthropic dapat menambahkan jenis lain, jadi terimalah jenis yang tidak Anda kenali. Jangan mengandalkan Safety Notice untuk mengingatkan Anda tentang Safety Case yang masih terbuka: Safety Case yang tidak memiliki file di bucket kasus Anda tidak mendapatkan pengingat otomatis.

Untuk membaca Safety Notices, lakukan polling ke `GET /v1/compliance/review/notices`:

* **Kirimkan `created_at[gte]` dan `order=asc`,** lalu simpan `created_at` terbesar yang telah Anda baca. Safety Notices tidak memiliki `updated_at` atau `order_by`, dan tidak pernah berubah.
* **Baca setiap halaman,** seperti yang Anda lakukan untuk Safety Cases.
* **Cocokkan Safety Notices berdasarkan `id`,** karena hasil dapat berulang.

Daftar Safety Notices terlihat seperti ini:

```json Response
{
  "data": [
    {
      "type": "compliance_review_notice",
      "id": "rvn_01Jt5Yw2MnQx8VbK4zRcHd6F",
      "organization_id": "abcdef01-2345-6789-abcd-ef0123456789",
      "case_ids": ["rvc_01Hq3Zt8KpWv5NcR2yLbXs7D"],
      "kind": { "type": "response_requested" },
      "created_at": "2026-11-27T18:00:00Z",
      "message": "Anthropic has found no valid response to the Case in case_ids. Review the Case and write your response file before the time in respond_by. If you wrote a valid response file in the last hour, ignore this notice.",
      "respond_by": "2026-11-30T18:42:07Z"
    }
  ],
  "next_page": null
}
```

`respond_by` bernilai `null` jika Safety Notice tidak memiliki tenggat waktu. [File Safety Notice](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-case-files#notice) memiliki field yang sama, tanpa `type` dan `organization_id`, dan dengan `schema_version`.

### Perbedaan field dengan file

Anthropic juga dapat menulis Safety Cases ke bucket di akun cloud Anda sendiri, sebagai [file Safety Case](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-case-files). File tersebut merupakan cara lain untuk membaca dan menanggapi Safety Cases. File menggunakan nama field API, dengan perbedaan berikut:

| Di API | Di [file Safety Case](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-case-files#safety-case-file) |
| ----- | ----- |
| `type`, `organization_id` | Tidak ada di file |
| `transcripts[].user_profile_id` bernilai `null` jika tidak ada, atau jika pesan berusia lebih dari 28 hari | Kunci tersebut tidak disertakan jika tidak ada |
| Tidak ada di API | `schema_version`, `transcripts[].object_key`, `derived_data_object_keys` |
| Safety Case yang ditutup selalu memiliki `status.reason` | `status.reason` dapat bernilai `null` |
| `updated_at` juga berubah ketika Safety Notice menyebutkan Safety Case tersebut | `updated_at` hanya berubah ketika Anthropic menulis file |
| Waktu dengan pecahan detik | Waktu dalam detik bulat. `created_at` dapat sedikit lebih awal. |

## Membaca pesan

Untuk menyelidiki Safety Case, baca pesan yang ditandai yang dicantumkannya di `transcripts`.

Pesan akan kedaluwarsa, jadi baca dan simpan setiap pesan segera setelah Safety Case tiba. Pembacaan mengembalikan waktu kedaluwarsa pesan di `content_expires_at`. Waktu tersebut paling lama 28 hari setelah `created_at` milik pesan itu sendiri, dan Safety Case yang masih terbuka tidak memperpanjangnya. Pesan dapat berhenti dapat dibaca sebelum waktu tersebut.

<Where cloud="claude" label="Claude Platform">

Untuk membaca pesan, dapatkan token akses dengan scope `flagged_messages:read`. Anda memerlukan [peran admin](https://platform.claude.com/docs/id/manage-claude/admin-api#organization-roles-and-permissions) di organisasi Claude Console Anda. Dapatkan token tersebut dengan salah satu cara berikut:

* **Masuk melalui CLI di komputer Anda sendiri:** Proses masuk menjadikan `flagged-messages` sebagai [profil aktif](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#interactive-login) untuk setiap klien di komputer Anda. Tokennya hanya membaca pesan yang ditandai, sehingga permintaan lain yang menggunakannya akan gagal. Untuk masuk, jalankan `ant auth login --profile flagged-messages --scope flagged_messages:read`.
* **Workload Identity Federation untuk sebuah workload:** Di Claude Console, [buat aturan federasi](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#set-up-federation) dengan scope tersebut. Cocokkan aturan tersebut dengan satu identitas workload yang persis. Akun layanan aturan tersebut juga memerlukan peran admin.

Token tersebut mencakup setiap workspace di organisasinya, bahkan jika Anda mendapatkannya untuk satu workspace.

CLI dan SDK mendapatkan token dari proses masuk Anda atau pengaturan federasi Anda. Hapus pengaturan `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, dan variabel lain apa pun yang [menimpa token tersebut](https://platform.claude.com/docs/id/manage-claude/wif-reference#credential-precedence).

</Where>

Untuk membaca pesan, kirimkan `item_id`-nya:

<CodeGroup>
  <CodeGroupItem>
    Di Claude API, permintaan ini mengirimkan token dari [masuk melalui CLI](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-a-message). Sebuah workload mengirimkan [token federasinya](https://platform.claude.com/docs/id/manage-claude/workload-identity-federation#authenticate-from-your-workload) setelah `Bearer` sebagai gantinya. Di platform cloud, kirimkan kredensial platform tersebut.

    ```bash cURL
    curl --fail-with-body -sS \
      "https://api.anthropic.com/v1/compliance/review/items/msg_01XFDUDYJgAACzvnptvVoYEL" \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21"
    ```
  </CodeGroupItem>

  ```bash CLI
  ant beta:compliance:review:items retrieve --item-id msg_01XFDUDYJgAACzvnptvVoYEL
  ```

  ```python Python
  client = anthropic.Anthropic()

  item = client.beta.compliance.review.items.retrieve("msg_01XFDUDYJgAACzvnptvVoYEL")

  print(item.to_json())
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const item = await client.beta.compliance.review.items.retrieve(
    "msg_01XFDUDYJgAACzvnptvVoYEL"
  );

  console.log(JSON.stringify(item, null, 2));
  ```

  ```csharp C#
  AnthropicClient client = new();

  var item = await client.Beta.Compliance.Review.Items.Retrieve("msg_01XFDUDYJgAACzvnptvVoYEL");

  Console.WriteLine(item);
  ```

  ```go Go
  client := anthropic.NewClient()

  item, err := client.Beta.Compliance.Review.Items.Get(
  	context.Background(),
  	"msg_01XFDUDYJgAACzvnptvVoYEL",
  	anthropic.BetaComplianceReviewItemGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(item.RawJSON())
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var item = client.beta().compliance().review().items().retrieve("msg_01XFDUDYJgAACzvnptvVoYEL");

  IO.println(item);
  ```

  ```php PHP
  $client = new Client();

  $item = $client->beta->compliance->review->items->retrieve('msg_01XFDUDYJgAACzvnptvVoYEL');

  echo json_encode($item, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  item = client.beta.compliance.review.items.retrieve("msg_01XFDUDYJgAACzvnptvVoYEL")

  puts item.to_json
  ```

  ```rust Rust
  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      let client = Client::from_env()?;

      let items = client.beta().compliance().review().items();
      let item = items.retrieve("msg_01XFDUDYJgAACzvnptvVoYEL").await?;

      println!("{}", serde_json::to_string_pretty(&item)?);
      Ok(())
  }
  ```
</CodeGroup>

Respons memuat pesan tersebut serta pengirim yang dicatat oleh Anthropic:

```json Response
{
  "type": "compliance_review_item",
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "organization_id": "abcdef01-2345-6789-abcd-ef0123456789",
  "created_at": "2026-11-23T17:58:12.482913Z",
  "content_expires_at": "2026-12-21T17:58:12.482913Z",
  "workspace_id": "wrkspc_01AbCdEfGhJkLmNpQrStUvWx",
  "actor": {
    "type": "user_actor",
    "user_id": "user_01JkWm4Rt7YpXc2NvBq9sZdH",
    "email_address": "user@example.com"
  },
  "user_profile_id": null,
  "read_reason": { "type": "safeguards_review" },
  "details": {
    "type": "message",
    "message_id": "msg_01XFDUDYJgAACzvnptvVoYEL",
    "model": "claude-opus-5-6",
    "content": {
      "type": "create_message",
      "request": {
        "model": "claude-opus-5-6",
        "max_tokens": 1024,
        "messages": [{ "role": "user", "content": "Hello, Claude" }]
      },
      "response": {
        "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
        "type": "message",
        "role": "assistant",
        "content": [{ "type": "text", "text": "Hello! How can I help you today?" }]
      }
    },
    "content_unavailable_reason": null
  }
}
```

`details.content` memuat permintaan dan respons yang disimpan. `response`-nya bernilai `null` jika tidak ada respons yang disimpan. Konten tersebut bukan salinan persis, karena Anthropic membuat perubahan berikut:

* Memotong beberapa URL menjadi host-nya
* Menyamarkan token server MCP
* Menghapus blok thinking
* Dapat mengganti gambar atau dokumen dengan gambar yang diubah ukurannya atau placeholder

Anthropic dapat menambahkan tipe `actor`, `read_reason`, dan `content_unavailable_reason` lain, jadi terimalah tipe yang tidak Anda kenali. Jika pembacaan mengembalikan error atau tidak ada konten, lihat [Pemecahan masalah API Safety Cases](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting).

<Where cloud="claude" label="Claude Platform">

Setelah Anda selesai menggunakan sesi masuk CLI, jalankan `ant auth logout --profile flagged-messages` dan [beralih kembali ke profil CLI Anda sebelumnya](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/authentication#switch-between-workspaces). Jika Anda tidak memiliki profil lain, jalankan `ant auth logout --all` sebagai gantinya.

</Where>

### Mengidentifikasi pengirim

Anthropic mencatat paling banyak satu pengirim untuk setiap pesan, di `actor`. Jika Anthropic tidak mencatat pengirim, `actor` bernilai `null`.

<Where cloud="claude" label="Claude Platform">

Tipe `actor` bergantung pada pengirimnya:

| Pengirim | `actor` |
| ----- | ----- |
| [Kunci pribadi](https://platform.claude.com/docs/id/manage-claude/api-keys#key-types) atau proses masuk pengguna | `user_actor`, dengan `user_id` dan `email_address` akun tersebut |
| Kunci workspace | `api_actor`, dengan `api_key_id` kunci tersebut |
| Akun layanan | `service_account_actor`, dengan `service_account_id`-nya |

`user_actor` mengidentifikasi akun tersebut, bukan orang yang menulis prompt. `email_address` selalu bernilai `null` di organisasi tanpa organisasi induk, dan dapat bernilai `null` di organisasi lainnya.

</Where>

<Where cloud="aws" label="Claude Platform on AWS">

Pengirimnya adalah `federated_actor`, yang menyebutkan pemanggil AWS:

| Field | Isinya |
| ----- | ----- |
| `provider.signed_principal` | ARN principal IAM, yang ditandatangani oleh AWS. |
| `subject` | Pengidentifikasi pemanggil. Jika berupa ARN sesi role, pemanggil mungkin telah memilih nama sesi tersebut. |

</Where>

<Where cloud="gcp" label="Claude Models on Google Cloud (Anthropic managed)">

Pengirimnya adalah `federated_actor`, yang menyebutkan pemanggil Google Cloud:

| Field | Isinya |
| ----- | ----- |
| `subject` | Pengidentifikasi pemanggil |
| `provider.project_number` | Nomor proyek |

</Where>

Untuk menemukan orang yang menulis prompt, gunakan log Anda sendiri (lihat [Catat ID pesan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases#log-message-ids)).

### Batasan pembacaan pesan

<Where cloud="claude" label="Claude Platform">

Token akses hanya dapat membaca pesan jika salah satu Safety Cases Anda mencantumkannya.

Apakah Anda dapat membaca pesan yang Anda kirim dengan [profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles) bergantung pada kredensialnya:

* **Token akses** tidak dapat membaca pesan seperti itu. Permintaan tersebut mengembalikan error 404. Anthropic menulis [file transkrip](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-case-files#transcript) pesan tersebut ke [bucket kasus](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq#glossary) workspace, jika workspace tersebut memilikinya.
* **Beberapa kunci Admin API Enterprise** dapat membaca pesan seperti itu di beberapa organisasi (lihat [Dapatkan akses](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access)).

Dengan kunci yang dapat membaca pesan seperti itu, apa yang Anda kirim di header `anthropic-user-profile-id` bergantung pada pesannya:

* **Pesan dengan profil pengguna:** Kirimkan ID profil pengguna. ID yang tidak disertakan atau ID profil pengguna lain akan mengembalikan error 404.
* **Pesan lainnya:** Jangan sertakan header tersebut. Pembacaan yang mengirimkan ID akan mengembalikan error 404.

</Where>

<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

Batasan berikut berlaku untuk setiap pembacaan:

* **Pesan yang dicantumkan:** Anda hanya dapat membaca pesan jika salah satu Safety Cases Anda mencantumkannya.
* **Profil pengguna:** Anda tidak dapat membaca pesan yang Anda kirim dengan profil pengguna. Jika workspace memiliki bucket kasus, gunakan [file transkrip](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/safety-case-files#transcript) pesan tersebut di bucket itu.
* **Batas laju:** Organisasi Anda dapat mengirimkan 40 pembacaan pesan per menit. Pembacaan yang melebihi batas tersebut mengembalikan error 429.

Jangan sertakan header `anthropic-user-profile-id` di setiap pembacaan pesan, karena pembacaan yang mengirimkannya akan gagal.

</Where>

## Menanggapi Safety Case

Setelah Anda menyelidiki Safety Case, kirimkan tanggapan untuk memberi tahu Anthropic apa yang Anda temukan. [Menanggapi Safety Case](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases#respond-to-a-case) menjelaskan apa yang dikonfirmasi oleh sebuah tanggapan, dan [Jika Anda tidak menanggapi](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/flagged-cases#if-you-dont-respond) menjelaskan apa yang terjadi tanpa tanggapan.

<Warning>
  Tanggapan akan menutup Safety Case, sehingga Anda tidak dapat mengubah tanggapan Anda nanti.
</Warning>

Kirimkan satu permintaan dalam 7 hari kalender sejak `created_at` Safety Case:

<CodeGroup>
  ```bash cURL
  curl --fail-with-body -sS \
    "https://api.anthropic.com/v1/compliance/review/cases/rvc_01Hq3Zt8KpWv5NcR2yLbXs7D/respond" \
    -H "x-api-key: $ANTHROPIC_ADMIN_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "determination": "violation",
      "policy_categories": ["cyber"]
    }'
  ```

  ```bash CLI
  ANTHROPIC_API_KEY="$ANTHROPIC_ADMIN_KEY" ant beta:compliance:review:cases respond \
    --case-id rvc_01Hq3Zt8KpWv5NcR2yLbXs7D \
    --determination violation \
    --policy-category cyber
  ```

  ```python Python
  client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_ADMIN_KEY"])

  case = client.beta.compliance.review.cases.respond(
      "rvc_01Hq3Zt8KpWv5NcR2yLbXs7D",
      determination="violation",
      policy_categories=["cyber"],
  )

  print(case.status.type)
  ```

  ```typescript TypeScript
  const client = new Anthropic({ apiKey: process.env.ANTHROPIC_ADMIN_KEY });

  const reviewCase = await client.beta.compliance.review.cases.respond(
    "rvc_01Hq3Zt8KpWv5NcR2yLbXs7D",
    { determination: "violation", policy_categories: ["cyber"] }
  );

  console.log(reviewCase.status.type);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Compliance.Review.Cases;

  AnthropicClient client = new() { ApiKey = Environment.GetEnvironmentVariable("ANTHROPIC_ADMIN_KEY") };

  var reviewCase = await client.Beta.Compliance.Review.Cases.Respond(
      "rvc_01Hq3Zt8KpWv5NcR2yLbXs7D",
      new()
      {
          Determination = BetaComplianceReviewDetermination.Violation,
          PolicyCategories = [BetaComplianceReviewViolatedPolicyCategory.Cyber],
      }
  );

  Console.WriteLine(reviewCase.Status.Type.Raw());
  ```

  ```go Go
  client := anthropic.NewClient(option.WithAPIKey(os.Getenv("ANTHROPIC_ADMIN_KEY")))

  reviewCase, err := client.Beta.Compliance.Review.Cases.Respond(
  	context.Background(),
  	"rvc_01Hq3Zt8KpWv5NcR2yLbXs7D",
  	anthropic.BetaComplianceReviewCaseRespondParams{
  		Determination: anthropic.BetaComplianceReviewDeterminationViolation,
  		PolicyCategories: []anthropic.BetaComplianceReviewViolatedPolicyCategory{
  			anthropic.BetaComplianceReviewViolatedPolicyCategoryCyber,
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(reviewCase.Status.Type)
  ```

  ```java Java
  import com.anthropic.models.beta.compliance.review.cases.BetaComplianceReviewDetermination;
  import com.anthropic.models.beta.compliance.review.cases.BetaComplianceReviewViolatedPolicyCategory;
  import com.anthropic.models.beta.compliance.review.cases.CaseRespondParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .apiKey(System.getenv("ANTHROPIC_ADMIN_KEY"))
          .build();

      var params = CaseRespondParams.builder()
          .caseId("rvc_01Hq3Zt8KpWv5NcR2yLbXs7D")
          .determination(BetaComplianceReviewDetermination.VIOLATION)
          .addPolicyCategory(BetaComplianceReviewViolatedPolicyCategory.CYBER)
          .build();
      var reviewCase = client.beta().compliance().review().cases().respond(params);

      IO.println(reviewCase.status().type());
  }
  ```

  ```php PHP
  $client = new Client(apiKey: getenv('ANTHROPIC_ADMIN_KEY') ?: null);

  $case = $client->beta->compliance->review->cases->respond(
      'rvc_01Hq3Zt8KpWv5NcR2yLbXs7D',
      determination: 'violation',
      policyCategories: ['cyber'],
  );

  echo $case->status->type, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new(api_key: ENV.fetch("ANTHROPIC_ADMIN_KEY"))

  review_case = client.beta.compliance.review.cases.respond(
    "rvc_01Hq3Zt8KpWv5NcR2yLbXs7D",
    determination: :violation,
    policy_categories: [:cyber]
  )

  puts review_case.status.type
  ```

  ```rust Rust
  use anthropic::{
      ClientBuilder,
      types::beta::compliance::review::cases::{
          BetaComplianceReviewDetermination, BetaComplianceReviewViolatedPolicyCategory,
          CaseRespondParams,
      },
  };

  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      let admin_key = std::env::var("ANTHROPIC_ADMIN_KEY")?;
      let client = ClientBuilder::from_env().api_key(admin_key).build()?;

      let review = client.beta().compliance().review();
      let params = CaseRespondParams::builder()
          .case_id("rvc_01Hq3Zt8KpWv5NcR2yLbXs7D")
          .determination(BetaComplianceReviewDetermination::Violation)
          .policy_categories([BetaComplianceReviewViolatedPolicyCategory::Cyber])
          .build();
      let case = review.cases().respond(params).await?;

      println!("{}", case.status.kind());
      Ok(())
  }
  ```
</CodeGroup>

`determination` wajib diisi, `policy_categories` wajib diisi bersama `violation`, dan `verdicts` bersifat opsional:

| Field | Yang perlu dikirim |
| ----- | ----- |
| `determination` | `violation` atau `no_violation`, untuk Safety Case secara keseluruhan |
| `policy_categories` | Dengan `violation`, satu hingga empat kategori yang Anda konfirmasi, seperti `cyber`, atau `other` jika tidak ada yang sesuai. `benign` dan `undetermined` mengembalikan error 400. Dengan `no_violation`, jangan sertakan field ini atau kirimkan daftar kosong. |
| `verdicts` | Untuk menilai pesan secara terpisah, daftar yang berisi `item_id`, `determination`, dan `policy_category` (sebuah kategori atau `null`, dan selalu `null` dengan `no_violation`) untuk masing-masing pesan. |

Respons 200 mengembalikan Safety Case yang telah ditutup, dengan `status.reason.type` yang diatur ke `responded`. Hal ini mengonfirmasi bahwa Anthropic telah menerima tanggapan Anda.

Anthropic menghitung tanggapan pertama, baik yang masuk melalui API maupun sebagai file:

| Yang Anda kirim berikutnya | Yang dikembalikan API |
| ----- | ----- |
| Tanggapan yang sama lagi | Respons 200. Tidak ada yang berubah, sehingga aman untuk mencoba ulang. |
| Tanggapan valid lainnya untuk Safety Case yang telah ditutup | Error 400 dengan `error.details.error_code` yang diatur ke `case_closed`. |

## Ketersediaan

API Safety Cases dalam versi beta di semua model.

### Dukungan API

#### Claude API, [Claude Platform on AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/id/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | Status | Model |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/id/build-with-claude/working-with-messages) | Beta | [Semua model](https://platform.claude.com/docs/id/models/overview) |
