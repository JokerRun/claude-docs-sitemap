---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/academy-enrollments
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 3b689f7c9b24a80722854ef711db5ce64fc5af9d8e5ca533bffd6600749f9611
---

---
title: Membaca pendaftaran Claude Academy dengan Admin API
url: https://platform.claude.com/docs/id/manage-claude/academy-enrollments
description: Cantumkan anggota mana di organisasi Claude Enterprise Anda yang mengikuti kursus Claude Academy mana. Baca apa yang berubah sejak eksekusi terakhir Anda.
---

[Claude Academy](https://academy.claude.com) adalah situs kursus Anthropic tentang cara menggunakan Claude. Sebuah “enrollment” (pendaftaran) adalah catatan satu anggota dalam satu kursus. Admin API mencantumkan pendaftaran organisasi Anda, sehingga sistem Anda sendiri dapat menampilkan siapa yang mengikuti kursus mana dan siapa yang telah menyelesaikannya.

## Kapan menggunakan endpoint pendaftaran

Gunakan endpoint pendaftaran ketika Anda:

* Ingin “learning management system” (sistem manajemen pembelajaran) Anda menampilkan kursus Claude Academy yang telah diselesaikan anggota
* Ingin mencocokkan kursus yang telah diselesaikan dengan daftar tim atau departemen Anda sendiri
* Ingin memberikan pengakuan kepada anggota yang memperoleh lencana

Untuk melihat laporan organisasi Anda tanpa menulis kode, [buka **Org reports** di Claude Academy](https://academy.claude.com/help/faq#org-reports-access).

Endpoint pendaftaran hanya tersedia untuk organisasi Claude Enterprise. Endpoint ini tidak tersedia untuk organisasi yang mengaktifkan kesiapan HIPAA.

## Sebelum Anda memulai

Anda memerlukan:

* **Kunci Admin API Enterprise** dengan [scope `read:academy`](https://platform.claude.com/docs/id/manage-claude/enterprise-admin-api-key-scopes#admin-api-claude-academy-enrollments). Mintalah [pemilik utama](https://platform.claude.com/docs/id/manage-claude/user-management#organization-roles) organisasi Anda untuk [membuatnya di claude.ai](https://platform.claude.com/docs/id/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization). Anda tidak dapat menambahkan scope ke kunci yang sudah ada, dan kunci tersebut hanya dapat membaca organisasi tempat kunci itu dibuat.
* **Versi terbaru SDK atau CLI `ant`**, jika Anda menggunakannya. Lihat [SDK klien](https://platform.claude.com/docs/id/cli-sdks-libraries/overview#client-sdks) atau [instalasi CLI](https://platform.claude.com/docs/id/cli-sdks-libraries/cli/quickstart#installation).

Siapa pun yang memiliki kunci tersebut dapat membaca alamat email anggota dan catatan kursus mereka, jadi simpan kunci tersebut di pengelola rahasia. Contoh-contoh ini membaca kunci dari variabel lingkungan `ANTHROPIC_API_KEY`.

## Mencantumkan pendaftaran

Permintaan ini mencantumkan pendaftaran, dimulai dari yang paling lama tidak berubah. Dengan urutan ini, eksekusi Anda berikutnya dapat dimulai dari pendaftaran terakhir yang Anda baca, dan [membaca hanya yang berubah](https://platform.claude.com/docs/id/manage-claude/academy-enrollments#read-changes):

<CodeGroup>
  ```bash cURL
  # Mengembalikan satu halaman. Untuk halaman berikutnya, kirim permintaan yang sama dengan `page` diisi `next_page` dari respons. Pada halaman terakhir, `next_page` bernilai `null`.
  curl --fail-with-body -sS -G \
    "https://api.anthropic.com/v1/organizations/academy/enrollments" \
    -d "order_by=updated_at" \
    -d "order=asc" \
    -d "limit=1000" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  # Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `--limit` menentukan ukuran halaman, bukan total.
  ant organization:academy:enrollments list \
    --order-by updated_at \
    --order asc \
    --limit 1000
  ```

  ```python Python
  client = anthropic.Anthropic()

  enrollments = client.organization.academy.enrollments.list(
      order_by="updated_at", order="asc", limit=1000
  )

  # Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menetapkan ukuran halaman, bukan total.
  for enrollment in enrollments:
      if enrollment.actor.type == "user_actor":
          print(
              f"{enrollment.actor.user_id}: {enrollment.course_id} "
              f"({enrollment.status.type}, {enrollment.updated_at.isoformat()})"
          )
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const enrollments = await client.organization.academy.enrollments.list({
    order_by: "updated_at",
    order: "asc",
    limit: 1000
  });

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
  for await (const enrollment of enrollments) {
    if (enrollment.actor.type === "user_actor") {
      console.log(
        `${enrollment.actor.user_id}: ${enrollment.course_id} (${enrollment.status.type}, ${enrollment.updated_at})`
      );
    }
  }
  ```

  ```csharp C#
  using Anthropic.Models.Organization.Academy.Enrollments;

  AnthropicClient client = new();

  var page = await client.Organization.Academy.Enrollments.List(new()
  {
      OrderBy = AcademyEnrollmentListOrderBy.UpdatedAt,
      Order = AcademyEnrollmentListOrder.Asc,
      Limit = 1000,
  });

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `Limit` menentukan ukuran halaman, bukan total.
  await foreach (var enrollment in page.Paginate())
  {
      if (enrollment.Actor.TryPickUser(out var user))
      {
          Console.WriteLine($"{user.UserID}: {enrollment.CourseID} ({enrollment.Status.Type.Raw()}, {enrollment.UpdatedAt:O})");
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  enrollments := client.Organization.Academy.Enrollments.ListAutoPaging(
  	context.Background(),
  	anthropic.OrganizationAcademyEnrollmentListParams{
  		OrderBy: anthropic.OrganizationAcademyEnrollmentListParamsOrderByUpdatedAt,
  		Order:   anthropic.OrganizationAcademyEnrollmentListParamsOrderAsc,
  		Limit:   anthropic.Int(1000),
  	},
  )

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `Limit` menetapkan ukuran halaman, bukan total.
  for enrollments.Next() {
  	enrollment := enrollments.Current()
  	if enrollment.Actor.Type == "user_actor" {
  		fmt.Printf("%s: %s (%s, %s)\n", enrollment.Actor.UserID, enrollment.CourseID, enrollment.Status.Type, enrollment.UpdatedAt.Format(time.RFC3339Nano))
  	}
  }
  if err := enrollments.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.organization.academy.enrollments.EnrollmentListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = EnrollmentListParams.builder()
          .orderBy(EnrollmentListParams.OrderBy.UPDATED_AT)
          .order(EnrollmentListParams.Order.ASC)
          .limit(1000)
          .build();
      var enrollments = client.organization().academy().enrollments().list(params);

      // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menetapkan ukuran halaman, bukan total.
      for (var enrollment : enrollments.autoPager()) {
          enrollment.actor().user().ifPresent(user ->
              IO.println(user.userId() + ": " + enrollment.courseId() + " (" + enrollment.status().type().asString() + ", " + enrollment.updatedAt() + ")")
          );
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $enrollments = $client->organization->academy->enrollments->list(
      orderBy: 'updated_at',
      order: 'asc',
      limit: 1000,
  );

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menetapkan ukuran halaman, bukan total.
  foreach ($enrollments->pagingEachItem() as $enrollment) {
      if ($enrollment->actor->type === 'user_actor') {
          echo "{$enrollment->actor->userID}: {$enrollment->courseID} ({$enrollment->status->type}, {$enrollment->updatedAt->format(\DateTimeInterface::RFC3339_EXTENDED)})\n";
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  enrollments = client.organization.academy.enrollments.list(
    order_by: :updated_at,
    order: :asc,
    limit: 1000
  )

  # Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menetapkan ukuran halaman, bukan total.
  enrollments.auto_paging_each do |enrollment|
    if enrollment.actor.type == :user_actor
      puts "#{enrollment.actor.user_id}: #{enrollment.course_id} (#{enrollment.status.type}, #{enrollment.updated_at.iso8601(3)})"
    end
  end
  ```

  ```rust Rust
  use anthropic::types::organization::academy::enrollments::{
      AcademyEnrollmentActor, EnrollmentListOrder, EnrollmentListOrderBy, EnrollmentListParams,
  };

  // cargo add anthropic --features admin
  let client = anthropic::Client::from_env()?;

  let params = EnrollmentListParams::new()
      .order_by(EnrollmentListOrderBy::UpdatedAt)
      .order(EnrollmentListOrder::Asc)
      .limit(1000);
  let mut enrollments = client
      .organization()
      .academy()
      .enrollments()
      .list(params)
      .auto_pager();

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menetapkan ukuran halaman, bukan total.
  while let Some(enrollment) = enrollments.try_next().await? {
      if let AcademyEnrollmentActor::User(user) = &enrollment.actor {
          println!(
              "{}: {} ({}, {})",
              user.user_id,
              enrollment.course_id,
              enrollment.status.kind(),
              enrollment.updated_at
          );
      }
  }
  ```
</CodeGroup>

```json Response
{
  "data": [
    {
      "type": "academy_enrollment",
      "id": "acen_01HXYZABCDEFGH",
      "actor": {
        "type": "user_actor",
        "user_id": "user_01J3K4L5M6N7P8",
        "email_address": "sam@example.com"
      },
      "course_id": "acco_tk9do23ky8ac",
      "course_title": "Claude Code 101",
      "status": {
        "type": "completed",
        "completed_at": "2026-10-08T18:04:00Z"
      },
      "created_at": "2026-10-03T16:20:00Z",
      "updated_at": "2026-10-08T18:04:10.250000Z",
      "badge_issued_at": "2026-10-08T18:04:10Z"
    }
  ],
  "next_page": null
}
```

Untuk mengetahui isi setiap field, lihat [Field pendaftaran](https://platform.claude.com/docs/id/manage-claude/academy-enrollments/fields-and-rules#fields). Anthropic dapat menambahkan jenis actor, jadi periksa bahwa `actor.type` adalah `user_actor` sebelum Anda membaca field lain dari actor tersebut.

Jika `data` kosong, belum ada pendaftaran yang [terhitung untuk organisasi Anda](https://platform.claude.com/docs/id/manage-claude/academy-enrollments/fields-and-rules#listed-enrollments).

## Memeriksa penyelesaian dan lencana

Di setiap pendaftaran, periksa apa yang ingin Anda ketahui:

* **Apakah anggota telah menyelesaikan kursus:** Periksa bahwa `status.type` adalah `completed`. Jangan memeriksa lencana sebagai gantinya, karena beberapa kursus tidak memiliki lencana, dan lencana dapat dihapus atau dicabut.
* **Apakah dan kapan anggota memperoleh lencana kursus:** Baca `badge_issued_at` (csharp, go: `BadgeIssuedAt`; java: `badgeIssuedAt()`; php: `badgeIssuedAt`).

## Membaca hanya yang berubah

Pada setiap eksekusi berikutnya, filter berdasarkan `updated_at` (csharp, go: `UpdatedAt`; java: `updatedAt()`; php: `updatedAt`) terbesar yang telah Anda baca sejauh ini. Permintaan ini mencantumkan pendaftaran yang berubah sejak saat itu:

<CodeGroup>
  ```bash cURL
  # Mengembalikan satu halaman. Untuk halaman berikutnya, kirim permintaan yang sama dengan `page` diatur ke `next_page` dari respons. Di halaman terakhir, `next_page` bernilai `null`.
  curl --fail-with-body -sS -G \
    "https://api.anthropic.com/v1/organizations/academy/enrollments" \
    -d "updated_at[gte]=2026-10-08T18:04:10.250000Z" \
    -d "order_by=updated_at" \
    -d "order=asc" \
    -d "limit=1000" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  # Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `--limit` menetapkan ukuran halaman, bukan total.
  ant organization:academy:enrollments list \
    --updated-at-gte 2026-10-08T18:04:10.250000Z \
    --order-by updated_at \
    --order asc \
    --limit 1000
  ```

  ```python Python
  client = anthropic.Anthropic()

  last_updated_at = "2026-10-08T18:04:10.250000Z"

  enrollments = client.organization.academy.enrollments.list(
      updated_at_gte=last_updated_at,
      order_by="updated_at",
      order="asc",
      limit=1000,
  )

  # Secara otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menetapkan ukuran halaman, bukan total.
  for enrollment in enrollments:
      if enrollment.actor.type == "user_actor":
          print(
              f"{enrollment.actor.user_id}: {enrollment.course_id} "
              f"({enrollment.status.type}, {enrollment.updated_at.isoformat()})"
          )
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const lastUpdatedAt = "2026-10-08T18:04:10.250000Z";

  const enrollments = await client.organization.academy.enrollments.list({
    "updated_at[gte]": lastUpdatedAt,
    order_by: "updated_at",
    order: "asc",
    limit: 1000
  });

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
  for await (const enrollment of enrollments) {
    if (enrollment.actor.type === "user_actor") {
      console.log(
        `${enrollment.actor.user_id}: ${enrollment.course_id} (${enrollment.status.type}, ${enrollment.updated_at})`
      );
    }
  }
  ```

  ```csharp C#
  using Anthropic.Models.Organization.Academy.Enrollments;

  AnthropicClient client = new();

  var lastUpdatedAt = DateTimeOffset.Parse("2026-10-08T18:04:10.250000Z");

  var page = await client.Organization.Academy.Enrollments.List(new()
  {
      UpdatedAtGte = lastUpdatedAt,
      OrderBy = AcademyEnrollmentListOrderBy.UpdatedAt,
      Order = AcademyEnrollmentListOrder.Asc,
      Limit = 1000,
  });

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan, sehingga `Limit` menetapkan ukuran halaman, bukan jumlah total.
  await foreach (var enrollment in page.Paginate())
  {
      if (enrollment.Actor.TryPickUser(out var user))
      {
          Console.WriteLine($"{user.UserID}: {enrollment.CourseID} ({enrollment.Status.Type.Raw()}, {enrollment.UpdatedAt:O})");
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  lastUpdatedAt := time.Date(2026, 10, 8, 18, 4, 10, 250_000_000, time.UTC)

  enrollments := client.Organization.Academy.Enrollments.ListAutoPaging(
  	context.Background(),
  	anthropic.OrganizationAcademyEnrollmentListParams{
  		UpdatedAtGte: anthropic.Time(lastUpdatedAt),
  		OrderBy:      anthropic.OrganizationAcademyEnrollmentListParamsOrderByUpdatedAt,
  		Order:        anthropic.OrganizationAcademyEnrollmentListParamsOrderAsc,
  		Limit:        anthropic.Int(1000),
  	},
  )

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `Limit` menetapkan ukuran halaman, bukan total.
  for enrollments.Next() {
  	enrollment := enrollments.Current()
  	if enrollment.Actor.Type == "user_actor" {
  		fmt.Printf("%s: %s (%s, %s)\n", enrollment.Actor.UserID, enrollment.CourseID, enrollment.Status.Type, enrollment.UpdatedAt.Format(time.RFC3339Nano))
  	}
  }
  if err := enrollments.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.organization.academy.enrollments.EnrollmentListParams;
  import java.time.OffsetDateTime;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var lastUpdatedAt = OffsetDateTime.parse("2026-10-08T18:04:10.250000Z");

      var params = EnrollmentListParams.builder()
          .updatedAtGte(lastUpdatedAt)
          .orderBy(EnrollmentListParams.OrderBy.UPDATED_AT)
          .order(EnrollmentListParams.Order.ASC)
          .limit(1000)
          .build();
      var enrollments = client.organization().academy().enrollments().list(params);

      // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menentukan ukuran halaman, bukan total.
      for (var enrollment : enrollments.autoPager()) {
          enrollment.actor().user().ifPresent(user ->
              IO.println(user.userId() + ": " + enrollment.courseId() + " (" + enrollment.status().type().asString() + ", " + enrollment.updatedAt() + ")")
          );
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $lastUpdatedAt = new \DateTimeImmutable('2026-10-08T18:04:10.250000Z');

  $enrollments = $client->organization->academy->enrollments->list(
      updatedAtGte: $lastUpdatedAt,
      orderBy: 'updated_at',
      order: 'asc',
      limit: 1000,
  );

  // Secara otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menetapkan ukuran halaman, bukan total.
  foreach ($enrollments->pagingEachItem() as $enrollment) {
      if ($enrollment->actor->type === 'user_actor') {
          echo "{$enrollment->actor->userID}: {$enrollment->courseID} ({$enrollment->status->type}, {$enrollment->updatedAt->format(\DateTimeInterface::RFC3339_EXTENDED)})\n";
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  last_updated_at = Time.iso8601("2026-10-08T18:04:10.250000Z")

  enrollments = client.organization.academy.enrollments.list(
    updated_at_gte: last_updated_at,
    order_by: :updated_at,
    order: :asc,
    limit: 1000
  )

  # Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` menetapkan ukuran halaman, bukan total.
  enrollments.auto_paging_each do |enrollment|
    if enrollment.actor.type == :user_actor
      puts "#{enrollment.actor.user_id}: #{enrollment.course_id} (#{enrollment.status.type}, #{enrollment.updated_at.iso8601(3)})"
    end
  end
  ```

  ```rust Rust
  use anthropic::{
      Timestamp,
      types::organization::academy::enrollments::{
          AcademyEnrollmentActor, EnrollmentListOrder, EnrollmentListOrderBy,
          EnrollmentListParams,
      },
  };

  // cargo add anthropic --features admin
  let client = anthropic::Client::from_env()?;

  let last_updated_at = Timestamp::try_from("2026-10-08T18:04:10.250000Z")?;

  let params = EnrollmentListParams::new()
      .updated_at_gte(last_updated_at)
      .order_by(EnrollmentListOrderBy::UpdatedAt)
      .order(EnrollmentListOrder::Asc)
      .limit(1000);
  let mut enrollments = client
      .organization()
      .academy()
      .enrollments()
      .list(params)
      .auto_pager();

  // Otomatis mengambil halaman berikutnya sesuai kebutuhan, jadi `limit` mengatur ukuran halaman, bukan total.
  while let Some(enrollment) = enrollments.try_next().await? {
      if let AcademyEnrollmentActor::User(user) = &enrollment.actor {
          println!(
              "{}: {} ({}, {})",
              user.user_id,
              enrollment.course_id,
              enrollment.status.kind(),
              enrollment.updated_at
          );
      }
  }
  ```
</CodeGroup>

Sebuah pendaftaran tetap mempertahankan `id` (csharp, go: `ID`; java: `id()`)-nya saat berubah, sehingga Anda dapat mencocokkannya dengan apa yang telah Anda baca sebelumnya.

Filter ini memiliki batasan berikut:

* Filter juga dapat mengembalikan pendaftaran yang tidak berubah.
* Filter tidak melaporkan pendaftaran yang keluar dari daftar, misalnya ketika anggota meninggalkan organisasi Anda atau menghapus data Claude Academy mereka.
* Filter mungkin tidak mengembalikan pendaftaran ketika anggotanya bergabung kembali dengan organisasi Anda, atau ketika alamat email atau judul kursus berubah.
