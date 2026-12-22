---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal
fetched_at: 2026-12-22T02:12:03.361829Z
sha256: 9243c81c111d5767b8903145e241432c3eea5b1711b5761bd4c5899fbf39a25f
---

---
title: Kirim tautan ke Verification Portal kepada pelanggan akhir
url: https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal
description: Kirimkan tautan Verification Portal kepada pelanggan akhir agar program yang telah disetujui untuk mereka, seperti Cyber Verification Program, dapat berlaku melalui platform Anda.
---

Anthropic menjalankan program yang memberikan akses lebih luas kepada organisasi yang disetujui. Misalnya, [Cyber Verification Program](https://support.claude.com/en/articles/14604842) memungkinkan tim keamanan yang telah diverifikasi untuk bekerja dengan “cyber safeguards” (perlindungan siber) yang dilonggarkan. “End customer” (pelanggan akhir) dapat menggunakan program melalui platform Anda jika organisasi mereka sendiri telah disetujui. Anda membuat “enrollment link” (tautan pendaftaran) untuk “user profile” (profil pengguna) mereka dan memberikan tautan itu kepada mereka. Mereka kemudian menautkan profil pengguna tersebut ke organisasi Anthropic milik mereka sendiri di Verification Portal, tempat organisasi mengajukan permohonan ke program. Di beberapa platform cloud, Anda juga harus [menautkan akun cloud Anda](https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal#link-an-aws-account-or-google-cloud-project).

[Profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles) memungkinkan Anthropic membedakan lalu lintas setiap pelanggan akhir dari lalu lintas Anda sendiri dan dari lalu lintas pelanggan akhir Anda yang lain. Dengan demikian, pembatasan atau pemblokiran dapat diterapkan pada satu profil pengguna. Anda mengirimkan ID profil pengguna pada setiap permintaan yang Anda buat untuk pelanggan akhirnya. Profil pengguna harus sudah ada sebelum Anda dapat membuat tautan untuknya. Untuk membuatnya, lihat [Membuat profil pengguna dan mengatribusikan permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests).

Anda dapat melewati pembuatan tautan pendaftaran jika tidak ada pelanggan akhir Anda yang memerlukan program Anthropic melalui platform Anda. Anda juga dapat melewatinya jika pembuatan tautan pendaftaran tidak diaktifkan untuk organisasi Anda.

Jika Anthropic memberi tahu Anda bahwa pelanggan akhir Anda mengajukan permohonan zero data retention (ZDR) dari tautan ini, mulailah di [Memungkinkan pelanggan akhir mengajukan permohonan zero data retention](https://platform.claude.com/docs/id/manage-claude/user-profiles/end-customer-applications). ZDR memiliki syarat dan field status tersendiri.

## Membuat tautan

Untuk membuat tautan pendaftaran untuk sebuah profil pengguna, panggil [`POST /v1/user_profiles/{id}/action_urls`](https://platform.claude.com/docs/id/api/user_profiles/action_urls/create) dengan ID profil pengguna tersebut di path. Di badan permintaan, atur `action.type` ke `enroll_end_user`.

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/user_profiles/uprof_011CZkZCu8hGbp5mYRQgUmz9/action_urls \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{"action": {"type": "enroll_end_user"}}'
  ```

  ```bash CLI
  ant user-profiles:action-urls create \
    --user-profile-id uprof_011CZkZCu8hGbp5mYRQgUmz9 \
    --action '{type: enroll_end_user}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  action_url = client.user_profiles.action_urls.create(
      "uprof_011CZkZCu8hGbp5mYRQgUmz9",
      action={"type": "enroll_end_user"},
  )

  print(action_url.url)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const actionURL = await client.userProfiles.actionURLs.create(
    "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    { action: { type: "enroll_end_user" } }
  );

  console.log(actionURL.url);
  ```

  ```csharp C#
  using Anthropic.Models.UserProfiles.ActionUrls;

  AnthropicClient client = new();

  var actionUrl = await client.UserProfiles.ActionUrls.Create(
      "uprof_011CZkZCu8hGbp5mYRQgUmz9",
      new() { Action = new UserProfileEnrollEndUserAction() }
  );

  Console.WriteLine(actionUrl.Url);
  ```

  ```go Go
  client := anthropic.NewClient()

  actionURL, err := client.UserProfiles.ActionURLs.New(
  	context.Background(),
  	"uprof_011CZkZCu8hGbp5mYRQgUmz9",
  	anthropic.UserProfileActionURLNewParams{
  		Action: anthropic.UserProfileActionUnionParam{
  			OfEnrollEndUser: &anthropic.UserProfileEnrollEndUserActionParam{},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(actionURL.URL)
  ```

  ```java Java
  import com.anthropic.models.userprofiles.actionurls.ActionUrlCreateParams;
  import com.anthropic.models.userprofiles.actionurls.UserProfileEnrollEndUserAction;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = ActionUrlCreateParams.builder()
          .userProfileId("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .action(UserProfileEnrollEndUserAction.builder().build())
          .build();
      var actionUrl = client.userProfiles().actionUrls().create(params);

      IO.println(actionUrl.url());
  }
  ```

  ```php PHP
  $client = new Client();

  $actionURL = $client->userProfiles->actionURLs->create(
      'uprof_011CZkZCu8hGbp5mYRQgUmz9',
      action: ['type' => 'enroll_end_user'],
  );

  echo $actionURL->url, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  action_url = client.user_profiles.action_urls.create(
    "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    action: { type: :enroll_end_user }
  )

  puts action_url.url
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::user_profiles::action_urls::{ActionUrlCreateParams, UserProfileAction},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let params = ActionUrlCreateParams::builder()
          .user_profile_id("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .action(UserProfileAction::enroll_end_user())
          .build();
      let action_url = client.user_profiles().action_urls().create(params).await?;

      println!("{}", action_url.url);
      Ok(())
  }
  ```
</CodeGroup>

Respons berisi tautan dan waktu tautan tersebut berhenti berfungsi:

```json
{
  "type": "user_profile_action_url",
  "url": "https://portal.anthropic.com/enroll?enrollment_token=...",
  "expires_at": "2026-03-15T11:00:00Z"
}
```

Tautan berfungsi hingga waktu yang tercantum di `expires_at`, sekitar satu jam setelah Anda membuatnya. Buat tautan saat pelanggan akhir memintanya, misalnya saat mereka mengklik tombol di produk Anda. Jangan membuatnya lebih awal lalu mengirimkannya dalam email yang mungkin baru mereka baca nanti. Mereka dapat membuka tautan lebih dari sekali hingga tautan kedaluwarsa. Jika sudah kedaluwarsa, buat tautan baru: setiap panggilan mengembalikan tautan baru. Membuat tautan baru tidak membatalkan tautan sebelumnya.

Siapa pun yang memiliki tautan dapat menggunakannya hingga kedaluwarsa, jadi berikan hanya kepada pelanggan akhir yang dituju. Kirimkan kepada admin atau pemilik organisasi Anthropic pelanggan akhir, karena hanya admin atau pemilik yang dapat menautkan profil pengguna. Jangan mengurai URL atau membuatnya sendiri. Formatnya dapat berubah.

Panggilan ini mengembalikan `404` jika pembuatan tautan pendaftaran tidak diaktifkan untuk organisasi Anda. Status tersebut sama dengan status untuk ID profil pengguna yang tidak dapat ditemukan, jadi periksa ID terlebih dahulu.

Jika Anda menggunakan Claude Platform on AWS, buat tautan dengan `POST /v1/user_profiles/{id}/enrollment_url` sebagai gantinya, dan kirimkan header `anthropic-beta: user-profiles-2026-08-18`. Permintaan tersebut tidak menerima body, dan responsnya memiliki field `url` dan `expires_at` yang sama. Di SDK dan CLI, panggilan tersebut berada di namespace beta: `client.beta.user_profiles.create_enrollment_url()` (typescript: `client.beta.userProfiles.createEnrollmentURL()`; csharp: `client.Beta.UserProfiles.CreateEnrollmentUrl()`; go: `client.Beta.UserProfiles.NewEnrollmentURL()`; java: `client.beta().userProfiles().createEnrollmentUrl()`; php: `$client->beta->userProfiles->createEnrollmentURL()`; cli: `ant beta:user-profiles create-enrollment-url`; rust: `client.beta().user_profiles().create_enrollment_url()`).

Jika Anda menggunakan deployment Microsoft Foundry yang di-hosting di Anthropic, buat tautan dari organisasi Claude API yang membuat profil pengguna tersebut. `POST /v1/user_profiles/{id}/action_urls` tidak tersedia di Microsoft Foundry.

## Apa yang dilihat pelanggan akhir

Tautan membuka Verification Portal milik Anthropic di `portal.anthropic.com`. Setelah pelanggan akhir masuk, portal menampilkan nama organisasi Anthropic Anda dan ID profil pengguna.

<Steps>
  <Step title="Masuk">
    Pelanggan akhir masuk dengan akun Anthropic. Jika mereka belum memiliki akun untuk Claude Console atau claude.ai, mereka membuatnya pada langkah ini. Portal menyimpan sesi login-nya sendiri, terpisah dari Claude Console dan claude.ai. Jika mereka tergabung dalam lebih dari satu organisasi, mereka memilih organisasi yang akan ditautkan.

    <Frame caption="Sebelum masuk, pelanggan akhir melihat alasan mereka diarahkan ke portal.">
      ![Kartu Verification Portal berjudul Link your account to apply for trusted access, dengan tombol Continue to log in.](https://platform.claude.com/docs/images/user-profiles/portal-log-in.png)
    </Frame>
  </Step>

  <Step title="Menautkan profil pengguna">
    Portal menampilkan kartu berjudul **Link your partner profile**. Kartu ini menyebutkan platform Anda, ID profil pengguna, organisasi pelanggan akhir, dan kapan undangan kedaluwarsa. Pelanggan akhir memilih **Link profile** untuk menerima atau **Skip for now** untuk melanjutkan ke portal tanpa menautkan.

    <Frame caption="Pelanggan akhir mengonfirmasi ke organisasi mana profil pengguna tersebut ditautkan.">
      ![Kartu Verification Portal berjudul Link your partner profile, yang menampilkan mitra, ID profil, organisasi, dan waktu kedaluwarsa.](https://platform.claude.com/docs/images/user-profiles/portal-link-profile.png)
    </Frame>

    Hanya admin atau pemilik organisasi yang dapat menautkan profil pengguna. Orang lain akan melihat **Admin access needed (Akses admin diperlukan)** dan tidak dapat menautkannya. Mereka dapat beralih ke organisasi tempat mereka menjadi admin atau pemilik. Jika tidak, beri tahu pelanggan akhir bahwa admin atau pemilik organisasi Anthropic mereka harus membuka tautan tersebut.
  </Step>

  <Step title="Melihat konfirmasi">
    Portal mengonfirmasi dengan **Profile linked**. Pelanggan akhir tetap berada di portal, tempat mereka dapat melihat program yang tersedia untuk organisasi mereka dan mengajukan permohonan ke program tersebut.

    <Frame caption="Setelah penautan, pelanggan akhir tetap berada di portal.">
      ![Konfirmasi Verification Portal berjudul Profile linked, dengan tombol View programs dan View linked accounts.](https://platform.claude.com/docs/images/user-profiles/portal-profile-linked.png)
    </Frame>
  </Step>
</Steps>

Jika tautan kedaluwarsa sebelum admin atau pemilik membukanya dan masuk, portal menampilkan **This invitation has expired**. Portal juga meminta mereka untuk meminta tautan baru kepada Anda.

Sebuah profil pengguna ditautkan ke satu organisasi. Jika profil pengguna sudah ditautkan ke organisasi lain, portal menampilkan **This partner profile is already linked to a different organization** dan tidak menautkannya. Admin atau pemilik organisasi tempat profil pengguna tersebut ditautkan dapat membatalkan penautannya di bawah **Linked accounts (akun tertaut)** di portal. Setelah itu, buat tautan baru dan kirimkan kepada pelanggan akhir.

## Setelah pelanggan akhir menautkan profil pengguna

Portal tidak mengarahkan pelanggan akhir kembali ke produk Anda, dan Anthropic tidak memberi tahu Anda bahwa profil pengguna telah ditautkan. Beri tahu pelanggan akhir di antarmuka Anda sendiri untuk kembali setelah mereka selesai.

Penautan tidak menyetujui apa pun dengan sendirinya. Penautan menghubungkan profil pengguna ke organisasi pelanggan akhir. Program yang telah disetujui untuk organisasi tersebut kemudian berlaku untuk permintaan yang membawa ID profil pengguna. Pengecualiannya adalah tingkat akses Cyber Verification Program. Pelanggan akhir mengaktifkannya untuk setiap profil pengguna tertaut di halaman program di portal. Sebuah tingkat hanya berlaku jika Anthropic mengizinkannya untuk platform Anda. Profil pengguna tidak memiliki field yang menyatakan bahwa profil pengguna tersebut tertaut.

Untuk melihat program mana yang berlaku untuk sebuah profil pengguna, [ambil profil pengguna tersebut](https://platform.claude.com/docs/id/api/user_profiles/retrieve) dan baca `programs`. Field ini memiliki kunci untuk setiap program, seperti `cyber`, dan setiap profil pengguna memiliki semua kunci tersebut. Nilai setiap kunci adalah salah satu dari berikut ini:

* `null`: Anthropic tidak memiliki status untuk dilaporkan bagi program tersebut. Setiap kunci bernilai `null` jika Anthropic belum mengaktifkan program untuk organisasi Anda.
* Sebuah objek: `status`-nya adalah `active` ketika program berlaku untuk profil pengguna, jika tidak maka `pending` atau `rejected`.

Pelanggan akhir dapat melihat profil pengguna yang ditautkan di bawah **Linked accounts** di portal.

## Menautkan akun AWS atau proyek Google Cloud

Jika Anda mengirimkan ID profil pengguna ke Claude Models on Google Cloud (Google managed) atau Amazon Bedrock, Anda juga harus menautkan akun cloud Anda. Jika sebuah akun atau proyek tidak ditautkan, Anthropic tidak dapat mengaitkan ID profil pengguna pada permintaan dari akun atau proyek tersebut dengan profil pengguna Anda. [Program yang berlaku untuk sebuah profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles-verification-portal#after-the-end-customer-links-the-profile) tidak berlaku pada permintaan tersebut.

Tautkan setiap akun atau proyek yang mengirimkan permintaan dengan ID profil pengguna. Pisahkan penggunaan Anda sendiri di akun atau proyek terpisah, yang tidak perlu Anda tautkan.

<Warning>
  Anda tidak dapat membatalkan sendiri penautan akun atau proyek, dan penautan dapat mengubah aksesnya:

  * Penautan dapat mengakhiri akses yang telah diberikan Anthropic kepadanya, seperti pengecualian retensi data.
  * Di Claude Models on Google Cloud (Google managed), penautan dapat memberikan ZDR kepada setiap pelanggan akhir di proyek tersebut setelah perusahaan Anda menyetujui ketentuan ZDR: lihat [Kecualikan proyek Google Cloud dari ZDR](https://platform.claude.com/docs/id/manage-claude/user-profiles/check-eligibility#keep-zdr-off-a-google-cloud-project).
</Warning>

Tautkan hanya ke organisasi yang membuat profil pengguna Anda. Jika akun atau proyek tersebut sudah memiliki aksesnya sendiri, tanyakan kepada tim akun Anthropic Anda sebelum Anda menautkannya. Jika Anda menginginkan [Enterprise Frontier Safeguards](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/overview) atau ZDR untuk akun AWS, selalu mulai penautannya dari AWS, dan tanyakan caranya kepada tim akun Anda.

Menautkan akun atau proyek terdiri dari langkah-langkah berikut:

<Steps>
  <Step title="Mulai penautan">
    Minta admin atau pemilik organisasi tempat Anda membuat profil pengguna untuk membuka **Linked accounts** di Verification Portal milik Anthropic di `portal.anthropic.com`. Kemudian, mereka mulai menautkan akun atau proyek tersebut.

    Jika organisasi tersebut menggunakan Claude Platform on AWS, mereka membuka portal dari Claude Console sebagai gantinya. Mereka [masuk dari AWS](https://platform.claude.com/docs/id/build-with-claude/claude-platform-on-aws#signing-in) dengan peran **Admin** dan mengklik **Buka Portal Verifikasi** di halaman [Hibah atau Program](https://platform.claude.com/settings/grants).
  </Step>

  <Step title="Ikuti instruksi portal">
    Minta seseorang yang dapat mengelola IAM di akun AWS atau proyek Google Cloud untuk mengikuti instruksi yang diberikan portal.
  </Step>

  <Step title="Selesaikan verifikasi">
    Minta orang yang memulai penautan untuk kembali ke portal. Portal mungkin menanyakan untuk apa akun atau proyek tersebut digunakan. Mengubah jawabannya nanti mungkin memerlukan [dukungan Anthropic](https://support.claude.com/en/articles/9015913-how-to-get-support). Jika akun atau proyek tersebut melayani pelanggan akhir, mereka memilih **Customer use**.
  </Step>

  <Step title="Periksa penautan">
    Penautan selesai ketika portal menampilkan akun atau proyek tersebut sebagai **Linked**.
  </Step>
</Steps>

## Langkah selanjutnya

Untuk setiap field yang terdapat dalam profil pengguna yang diambil, lihat referensi [Mengambil profil pengguna](https://platform.claude.com/docs/id/api/user_profiles/retrieve).

Untuk membuat profil pengguna dan mengirimkan ID-nya pada permintaan Anda, lihat [Membuat profil pengguna dan mengatribusikan permintaan](https://platform.claude.com/docs/id/manage-claude/user-profiles/attribute-requests). Untuk menjaganya tetap terkini, lihat [Mengelola profil pengguna](https://platform.claude.com/docs/id/manage-claude/user-profiles/manage-profiles). Di platform cloud, lihat [Menggunakan profil pengguna di platform cloud](https://platform.claude.com/docs/id/manage-claude/user-profiles/platforms).
