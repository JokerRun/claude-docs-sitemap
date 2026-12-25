---
source: platform
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files
fetched_at: 2026-12-25T02:12:23.857902Z
sha256: fdbc2eccb3f04119e6361c12d6bd3f5e7ea7558b5ce13b66774c4e2a70a36ef1
---

---
title: Pencarian bucket yang dipegang pelanggan, workspace yang ditautkan, dan file penyiapan
url: https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files
description: Cari bucket terdaftar milik pelanggan, aktifkan Enterprise Frontier Safeguards di workspace yang sudah ditautkan ke pelanggan, dan tinjau file penyiapan Amazon S3.
---

Halaman ini mencantumkan pencarian bucket, aturan workspace yang ditautkan, dan file penyiapan untuk [bucket dan kunci yang dipegang pelanggan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket) dengan [Enterprise Frontier Safeguards (EFS)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms).

## Bucket pelanggan

Untuk mencantumkan bucket terdaftar milik pelanggan, panggil `GET /v1/organizations/external_storage` dengan kredensial dari [Autentikasi permintaan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-authenticate). Admin API menyebut bucket ini External Storage. Filter berdasarkan hingga 10 ID dengan `user_profile_ids[]` (python, typescript, ruby: `user_profile_ids`; csharp: `UserProfileIds`; go: `UserProfileIDs`; java: `.addUserProfileId()`; php: `userProfileIDs`; cli: `--user-profile-id`; rust: `.user_profile_ids()`):

<CodeGroup>
  <CodeGroupItem>
    Permintaan ini mengirimkan kunci Admin API Console dari `$ANTHROPIC_ADMIN_KEY`.

    ```bash cURL
    # --globoff mencegah curl membaca tanda kurung siku sebagai pola.
    curl --globoff "https://api.anthropic.com/v1/organizations/external_storage?user_profile_ids[]=uprof_011CZkZCu8hGbp5mYRQgUmz9" \
      -H "x-api-key: $ANTHROPIC_ADMIN_KEY" \
      -H "anthropic-version: 2026-10-21" \
      -H "anthropic-beta: efs-2026-10-01"
    ```
  </CodeGroupItem>

  ```bash CLI
  ant beta:organization:external-storage list \
    --user-profile-id uprof_011CZkZCu8hGbp5mYRQgUmz9
  ```

  ```python Python
  client = anthropic.Anthropic()

  storages = client.beta.organization.external_storage.list(
      user_profile_ids=["uprof_011CZkZCu8hGbp5mYRQgUmz9"],
  )

  for storage in storages:
      print(storage.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const storages = await client.beta.organization.externalStorage.list({
    user_profile_ids: ["uprof_011CZkZCu8hGbp5mYRQgUmz9"]
  });

  for await (const storage of storages) {
    console.log(storage.id);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.Organization.ExternalStorage.List(new()
  {
      UserProfileIds = ["uprof_011CZkZCu8hGbp5mYRQgUmz9"],
  });

  await foreach (var storage in page.Paginate())
  {
      Console.WriteLine(storage.ID);
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  storages := client.Beta.Organization.ExternalStorage.ListAutoPaging(
  	context.Background(),
  	anthropic.BetaOrganizationExternalStorageListParams{
  		UserProfileIDs: []string{"uprof_011CZkZCu8hGbp5mYRQgUmz9"},
  	},
  )

  for storages.Next() {
  	fmt.Println(storages.Current().ID)
  }
  if err := storages.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.organization.externalstorage.ExternalStorageListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = ExternalStorageListParams.builder()
          .addUserProfileId("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .build();
      var storages = client.beta().organization().externalStorage().list(params);

      for (var storage : storages.autoPager()) {
          IO.println(storage.id());
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $storages = $client->beta->organization->externalStorage->list(
      userProfileIDs: ['uprof_011CZkZCu8hGbp5mYRQgUmz9'],
  );

  foreach ($storages->pagingEachItem() as $storage) {
      echo "{$storage->id}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  storages = client.beta.organization.external_storage.list(
    user_profile_ids: ["uprof_011CZkZCu8hGbp5mYRQgUmz9"]
  )

  storages.auto_paging_each do |storage|
    puts storage.id
  end
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  let client = Client::from_env()?;

  let params =
      ExternalStorageListParams::new().user_profile_ids(["uprof_011CZkZCu8hGbp5mYRQgUmz9"]);
  let external_storage = client.beta().organization().external_storage();
  let mut storages = external_storage.list(params).auto_pager();

  while let Some(storage) = storages.try_next().await? {
      println!("{}", storage.id);
  }
  ```
</CodeGroup>

Entri kosong dalam filter tersebut cocok dengan penyimpanan yang Anda pegang sendiri.

## Workspace yang sudah ditautkan ke pelanggan

[Workspace yang ditautkan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#link-a-workspace) terikat pada profil pengguna satu pelanggan.

<Warning>
  Jika pelanggan menggunakan kunci, jangan kirim permintaan apa pun melalui workspace tersebut, bahkan permintaan uji, hingga kunci tersebut dilampirkan.
</Warning>

Jika workspace tersebut menggunakan [Legacy zero data retention (Legacy ZDR)](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/faq#glossary), Anda tidak dapat mengaktifkan EFS untuknya. [Buat workspace baru yang ditautkan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#link-a-workspace) untuk pelanggan tersebut dan pindahkan lalu lintas mereka ke workspace itu.

Jika tidak, aktifkan EFS di workspace yang ditautkan dengan Admin API dan kredensial dari [Autentikasi permintaan Anda](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-authenticate) yang dapat melampirkan penyimpanan:

<Steps>
  <Step title="Periksa apa yang berubah">
    Baca [apa yang berubah saat EFS diaktifkan](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-set-up#set-up-key-and-bucket). Jika workspace tersebut membawa lalu lintas, baca juga [Kapan dan di mana Access Transparency aktif](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#when-it-turns-on).
  </Step>

  <Step title="Lampirkan bucket">
    Dalam satu permintaan, lampirkan bucket dan [nonaktifkan Anthropic Human Review](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review), seperti yang dijelaskan dalam [Lampirkan bucket Anda ke workspace](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-attach). Dalam permintaan tersebut, atur `transcripts_storage` (java, php: `transcriptsStorage`; csharp, go: `TranscriptsStorage`) ke bucket yang sama dengan `safeguards_storage` (java, php: `safeguardsStorage`; csharp, go: `SafeguardsStorage`). Jika permintaan tersebut mengembalikan `baa_confirmation_required`, [buat workspace baru yang ditautkan di Claude Console](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up?method=console#console-workspace) sebagai gantinya.
  </Step>

  <Step title="Lampirkan kunci, jika ada">
    Jika pelanggan menggunakan kunci, lampirkan kunci tersebut dalam permintaan itu atau permintaan berikutnya, seperti yang ditunjukkan pada langkah terakhir [Membuat, memvalidasi, dan melampirkan kunci](https://platform.claude.com/docs/id/manage-claude/cmek-admin-api#create-validate-attach).
  </Step>
</Steps>

## File penyiapan Amazon S3

Salinan template CloudFormation dan file Terraform tujuh peran ini hanya untuk ditinjau. Salinan ini menampilkan kebijakan lengkap setiap peran. Pelanggan Anda hanya menjalankan file dari langkah [Buat di AWS](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude#create-in-aws) di kotak dialog **Hubungkan penyimpanan**. Perintah pada langkah tersebut sudah memuat ID organisasi Anda dan ID profil pengguna pelanggan.

<Warning>
  Salinan ini menampilkan `o-xxxxxxxxxx` sebagai pengganti ID organisasi AWS Anthropic, dan penyiapan yang dibuat dari salinan ini akan gagal pada **Uji penyiapan**. Jangan men-deploy salinan ini atau menyalin kebijakan kepercayaan (trust policy) darinya, meskipun header kedua file menjelaskan cara men-deploy.
</Warning>

[Referensi template](https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude#template-reference) menyebutkan nilai yang dapat Anda atur dalam file dari kotak dialog tersebut.

<Tabs>
  <Tab title="Template CloudFormation">
    <File filename="customer-bucket-setup.yaml">
      ```yaml
      # A copy for reading, from Anthropic's documentation. Don't deploy it: o-xxxxxxxxxx stands in for Anthropic's AWS organization ID. Use the file that the Claude Console gives you.
      ---
      # Anthropic storage setup (CloudFormation): one bucket for retained data,
      # transcripts and review files.
      # Documentation:
      # https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/external-storage
      #
      # Deploy it as one stack in us-east-1. If the Console shows another region, use
      # that one in the command: a bucket in any region but the one entered in the
      # Console fails "Test setup". Deploy the file as it is. The lines below are one
      # command; join them to run it:
      #   aws cloudformation deploy --stack-name anthropic-storage-<RoleDigest value>
      #     --region us-east-1 --template-file <this file>
      #     --capabilities CAPABILITY_NAMED_IAM
      #     --parameter-overrides OrganizationId=... BucketName=... RoleDigest=...
      # The Console's command is this one with your values filled in, and it may add
      # options. If you have no command from the Console, put the organization id, a
      # new bucket name and the RoleDigest for that bucket in place of "...".
      # Then press "Test setup" in the Console.
      #
      # If another company gave you the OrganizationId, add to the end of the command
      # UserProfileId=<your user profile ID, which that company has>. Before you
      # deploy, give that company your AWS account's ID, the bucket's name and the AWS
      # region. Afterwards, tell it that you have deployed: it, not you, presses
      # "Test setup". Where this file speaks of the Console or sends you to Anthropic,
      # turn to that company.
      # If you deploy this for one of your own customers, add that customer's
      # UserProfileId in the same way. If your copy already has a UserProfileId
      # written in, pass that same value in the command.
      #
      # To get RoleDigest, fill in this bash or zsh command. With a UserProfileId,
      # you must. If you need none, leave out <UserProfileId> and the colon before
      # it. On a Mac with no sha256sum, use shasum -a 256.
      #   printf %s 'anthropic-efs:<OrganizationId>:<UserProfileId>/<BucketName>' |
      #     sha256sum | cut -c1-20
      #
      # "Test setup", and later checks, read the bucket's configuration, try the
      # roles (some tries are meant to be refused), and write, read and delete one
      # small test object under verify/ or safeguards-data/verify/.
      # The check for transcripts writes and deletes one under transcripts/test-setup/.
      #
      # TranscriptsExpiryDays and ReviewExpiryDays have defaults. To set the second,
      # see its Description and add ReviewExpiryDays=<days> to --parameter-overrides.
      # To update the stack, rerun your command with its --parameter-overrides part:
      # a parameter left out keeps its old value, even if this file has another.
      # An error about Fn::Select means that the stack is not named
      # anthropic-storage-<RoleDigest value>. Nothing changed: use the right value in
      # both places. A stack with another name cannot take this file: keep it as it
      # is and contact Anthropic.
      # To correct RoleDigest before "Test setup" has passed, delete the stack and its
      # unused bucket, then deploy again. Later, changing BucketName, OrganizationId
      # or UserProfileId cuts off Anthropic's access to that bucket.
      # To end Anthropic's access, first read "Stop using your bucket" in the
      # documentation, then delete the stack. The bucket, its policy, its lifecycle
      # rules and the key stay. Retained data stays until you delete it.
      #
      # The bucket policy refuses every IAM role whose name starts with
      # anthropic-efs-, except roles in this AWS account with no path whose names
      # start with anthropic-efs-<RoleDigest value>-. If a role of yours needs the
      # bucket, such as the role that deploys this file, keep anthropic-efs- out of
      # its name and path.
      #
      # Do not edit the bucket configuration, the bucket policy, the key's policy, the
      # roles or their policies after deploying, except to set ReviewExpiryDays. Keep
      # the lifecycle rules below as written: a bucket that lacks one of the required
      # rules, or adds an expiry rule, fails "Test setup" or a later check.
      #
      # The role descriptions below name the folders at the top of the bucket; each
      # grant and rule for retained data holds under safeguards-data/ too.
      # Transcripts are under transcripts/. Review files are under review-cases/,
      # review-responses/, review-summaries/ and review-notices/.
      #
      # Every stack has all seven roles, used or not, so that a later choice of what
      # to keep in this bucket needs no update to the stack.
      #
      # When this file was written, Anthropic did not use the statements
      # ListUnfinishedMultipartUploads, ReadInventoryManifests, ListInventoryReports,
      # ReadBucketTags, ReadIntelligentTieringConfiguration and DescribeBucketKey.
      # They are there so that a later use needs no update.
      #
      # To let your own users read transcripts and review files, allow them, in their
      # own IAM policies, s3:GetObject under transcripts/ and the review folders,
      # s3:ListBucket limited to those folders by an s3:prefix condition, and
      # kms:Decrypt on the key. The key also encrypts the files of retained data, so
      # give them no S3 grant on other folders. Nothing in this stack needs to change
      # for that. To read a file's earlier versions, they also need
      # s3:GetObjectVersion and s3:ListBucketVersions, with the same limits. To write
      # responses, they also need s3:PutObject on review-responses/* and
      # kms:GenerateDataKey and kms:Decrypt on the key. Write responses under
      # review-responses/ with the bucket's default encryption: Anthropic cannot read
      # one under another KMS key.
      #
      # Anyone in this AWS account who can create IAM roles, or has wide S3 and KMS
      # rights, can read transcripts, review files and file metadata, delete files and
      # cut off Anthropic's access. Weigh that before you share the account.
      #
      # To record each delete that a role makes, turn on CloudTrail data events for
      # this bucket: an event names the role and its source identity. Lifecycle
      # expiry is not in those events.

      AWSTemplateFormatVersion: "2010-09-09"
      Description: >-
        Customer-managed storage for retained data, transcripts and review files: the
        bucket, its KMS key, and the roles Anthropic assumes to write, read, maintain,
        purge and verify retained data, to write and delete transcripts, to write and
        delete review cases, summaries and notices, and to read cases and your
        responses. No role can write, change or delete your responses.

      Metadata:
        AWS::CloudFormation::Interface:
          ParameterGroups:
            - Label:
                default: Values you are given
              Parameters:
                - OrganizationId
                - UserProfileId
                - RoleDigest
            - Label:
                default: Your choices
              Parameters:
                - BucketName
            - Label:
                default: Values with a default
              Parameters:
                - TranscriptsExpiryDays
                - ReviewExpiryDays

      Parameters:
        OrganizationId:
          Type: String
          Description: >-
            The Anthropic organization id, not your AWS Organizations id, exactly as
            you were given it: 1 to 128 lower-case letters, digits, ".", "_" and "-",
            starting and ending with a letter or digit (a lower-case hyphenated UUID
            is one). The roles require an external id made from this value on every
            assume-role call, so with any other value Anthropic cannot use the roles.
          AllowedPattern: "^[a-z0-9]([a-z0-9._-]{0,126}[a-z0-9])?$"
          ConstraintDescription: >-
            1 to 128 lower-case letters, digits, ".", "_" and "-", starting and
            ending with a letter or digit
        UserProfileId:
          Type: String
          Default: ""
          Description: >-
            Leave this empty unless the bucket is for one customer of a company
            that offers Claude to its own customers. For such a bucket, enter that
            customer's user profile ID, which starts with "uprof_" and which that
            company has, and do not deploy without it. With a value, the roles
            accept only the calls that Anthropic makes for that customer. Left
            empty, they accept the calls that it makes for the whole organization
            that the OrganizationId names, which can include that company's other
            customers. That company registers the bucket and tests the setup:
            before the deploy it needs the AWS account's ID, the bucket's name and
            the AWS region, and afterwards it needs to be told that the deploy is
            done.
          AllowedPattern: "^(uprof_[A-Za-z0-9_]{1,58})?$"
          ConstraintDescription: >-
            empty, or "uprof_" followed by 1 to 58 letters, digits and "_"
        RoleDigest:
          Type: String
          Description: >-
            The 20 characters that make this stack's role names its own. The value
            belongs to one organization id, user profile ID and bucket name. Take it
            from the printf command at the top of this file or, with no user profile
            ID, the Console's. With any other value Anthropic cannot find the roles.
          AllowedPattern: "^[0-9a-f]{20}$"
          ConstraintDescription: 20 characters, each a digit or a lower-case letter from a to f
        BucketName:
          Type: String
          Description: >-
            The name of the bucket this template creates in your
            account: lower-case letters, digits and hyphens, no dots. If you got
            this file from the Claude Console, it is the name you entered there.
            If another company registers the bucket for you, it is the name that
            you gave that company.
          AllowedPattern: "^[a-z0-9][a-z0-9-]{1,61}[a-z0-9]$"
          ConstraintDescription: an S3 bucket name of lower-case letters, digits and hyphens
        TranscriptsExpiryDays:
          Type: String
          Default: "28"
          Description: >-
            The number of days after which a transcript expires. A review summary
            expires after the same number of days, or after ReviewExpiryDays if that
            is shorter. Keep the default unless Anthropic gives you another number.
            An expired file becomes a noncurrent version, which expires 3 days
            later. S3 rounds each step up to the next midnight UTC and removes what
            has expired in the background, so removal can lag.
          AllowedPattern: "^([1-9]|1[0-9]|2[0-8])$"
          ConstraintDescription: a whole number of days from 1 to 28
        ReviewExpiryDays:
          Type: String
          Default: "2555"
          Description: >-
            The number of days after which a review file expires, counted from the
            time it is written or replaced. Review files are cases, summaries,
            notices and your own responses. The default is about 7 years. You can
            set another number, up to 9999. Set it at least 8 days longer than
            the time to respond to a case (ask Anthropic for it): a file expires
            even if its review is not complete. A new number also applies to the
            files already in the bucket, so a lower number can expire older files
            and remove earlier versions.
            Every object whose name starts with review- expires; a summary expires
            after TranscriptsExpiryDays if that is shorter. An expired, replaced or
            deleted file stays as a noncurrent version for the same number of days
            again (at most 3 for a summary), so you can read a case's earlier
            versions. To remove a file at once, delete all its versions.
          AllowedPattern: "^[1-9][0-9]{0,3}$"
          ConstraintDescription: a whole number of days from 1 to 9999

      Conditions:
        HasUserProfileId:
          Fn::Not:
            - Fn::Equals:
                - Ref: UserProfileId
                - ""
        NamedAfterDigest: {"Fn::Equals": [{"Ref": "AWS::StackName"}, {"Fn::Sub": "anthropic-storage-${RoleDigest}"}]}

      Resources:

        # The KMS key that encrypts the bucket.
        RetentionKey:
          Type: AWS::KMS::Key
          DependsOn: StackNameCheck
          DeletionPolicy: RetainExceptOnCreate
          UpdateReplacePolicy: Retain
          Properties:
            Description:
              Fn::Sub: "Encryption key for the bucket ${BucketName}"
            Enabled: true
            EnableKeyRotation: true
            KeySpec: SYMMETRIC_DEFAULT
            KeyUsage: ENCRYPT_DECRYPT
            KeyPolicy:
              Version: "2012-10-17"
              Statement:
                - Sid: AccountRootAdministersTheKey
                  Effect: Allow
                  Principal:
                    AWS: {"Fn::Sub": "arn:${AWS::Partition}:iam::${AWS::AccountId}:root"}
                  Action: "kms:*"
                  Resource: "*"
                - Sid: S3InventoryEncryptsReportsWithTheKey
                  Effect: Allow
                  Principal:
                    Service: s3.amazonaws.com
                  Action: kms:GenerateDataKey
                  Resource: "*"
                  Condition:
                    StringEquals:
                      aws:SourceAccount:
                        Ref: AWS::AccountId
                    ArnLike:
                      aws:SourceArn: {"Fn::Sub": "arn:${AWS::Partition}:s3:::${BucketName}"}

        # The bucket.
        RetentionBucket:
          Type: AWS::S3::Bucket
          DeletionPolicy: RetainExceptOnCreate
          UpdateReplacePolicy: Retain
          Properties:
            BucketName:
              Ref: BucketName
            Tags:
              - Key: anthropic-efs-template-version
                Value: "2"
            VersioningConfiguration:
              Status: Enabled
            OwnershipControls:
              Rules:
                - ObjectOwnership: BucketOwnerEnforced
            PublicAccessBlockConfiguration:
              BlockPublicAcls: true
              BlockPublicPolicy: true
              IgnorePublicAcls: true
              RestrictPublicBuckets: true
            BucketEncryption:
              ServerSideEncryptionConfiguration:
                - BucketKeyEnabled: true
                  ServerSideEncryptionByDefault:
                    SSEAlgorithm: aws:kms
                    KMSMasterKeyID: {"Fn::GetAtt": [RetentionKey, Arn]}
            LifecycleConfiguration:
              Rules:
                - Id: anthropic-slab-noncurrent-expiry
                  Status: Enabled
                  Prefix: slab/
                  NoncurrentVersionExpiration:
                    NoncurrentDays: 3
                - Id: anthropic-media-noncurrent-expiry
                  Status: Enabled
                  Prefix: media/
                  NoncurrentVersionExpiration:
                    NoncurrentDays: 3
                - Id: anthropic-abort-incomplete-multipart
                  Status: Enabled
                  AbortIncompleteMultipartUpload:
                    DaysAfterInitiation: 7
                - Id: anthropic-inventory-report-expiry
                  Status: Enabled
                  Prefix: inventory/
                  ExpirationInDays: 14
                  NoncurrentVersionExpiration:
                    NoncurrentDays: 3
                - Id: anthropic-expire-delete-markers
                  Status: Enabled
                  ExpiredObjectDeleteMarker: true
                - Id: anthropic-efs-transcripts-expiry
                  Status: Enabled
                  Prefix: transcripts/
                  ExpirationInDays:
                    Ref: TranscriptsExpiryDays
                  NoncurrentVersionExpiration:
                    NoncurrentDays: 3
                - Id: anthropic-efs-review-expiry
                  Status: Enabled
                  Prefix: review-
                  ExpirationInDays:
                    Ref: ReviewExpiryDays
                  NoncurrentVersionExpiration:
                    NoncurrentDays:
                      Ref: ReviewExpiryDays
                - Id: anthropic-efs-review-summaries-expiry
                  Status: Enabled
                  Prefix: review-summaries/
                  ExpirationInDays:
                    Ref: TranscriptsExpiryDays
                  NoncurrentVersionExpiration:
                    NoncurrentDays: 3
                - Id: anthropic-safeguards-slab-noncurrent-expiry
                  Status: Enabled
                  Prefix: safeguards-data/slab/
                  NoncurrentVersionExpiration:
                    NoncurrentDays: 3
                - Id: anthropic-safeguards-media-noncurrent-expiry
                  Status: Enabled
                  Prefix: safeguards-data/media/
                  NoncurrentVersionExpiration:
                    NoncurrentDays: 3
                - Id: anthropic-safeguards-inventory-report-expiry
                  Status: Enabled
                  Prefix: safeguards-data/inventory/
                  ExpirationInDays: 14
                  NoncurrentVersionExpiration:
                    NoncurrentDays: 3
            InventoryConfigurations:
              - Id: anthropic-slab
                Enabled: true
                Prefix: slab/
                IncludedObjectVersions: All
                ScheduleFrequency: Daily
                OptionalFields: [Size, LastModifiedDate, ETag, StorageClass, IsMultipartUploaded, EncryptionStatus]
                Destination:
                  BucketAccountId:
                    Ref: AWS::AccountId
                  BucketArn: {"Fn::Sub": "arn:${AWS::Partition}:s3:::${BucketName}"}
                  Format: Parquet
                  Prefix: inventory
              - Id: anthropic-media
                Enabled: true
                Prefix: media/
                IncludedObjectVersions: All
                ScheduleFrequency: Daily
                OptionalFields: [Size, LastModifiedDate, ETag, StorageClass, IsMultipartUploaded, EncryptionStatus]
                Destination:
                  BucketAccountId:
                    Ref: AWS::AccountId
                  BucketArn: {"Fn::Sub": "arn:${AWS::Partition}:s3:::${BucketName}"}
                  Format: Parquet
                  Prefix: inventory
              - Id: anthropic-safeguards-slab
                Enabled: true
                Prefix: safeguards-data/slab/
                IncludedObjectVersions: All
                ScheduleFrequency: Daily
                OptionalFields: [Size, LastModifiedDate, ETag, StorageClass, IsMultipartUploaded, EncryptionStatus]
                Destination:
                  BucketAccountId:
                    Ref: AWS::AccountId
                  BucketArn: {"Fn::Sub": "arn:${AWS::Partition}:s3:::${BucketName}"}
                  Format: Parquet
                  Prefix: safeguards-data/inventory
              - Id: anthropic-safeguards-media
                Enabled: true
                Prefix: safeguards-data/media/
                IncludedObjectVersions: All
                ScheduleFrequency: Daily
                OptionalFields: [Size, LastModifiedDate, ETag, StorageClass, IsMultipartUploaded, EncryptionStatus]
                Destination:
                  BucketAccountId:
                    Ref: AWS::AccountId
                  BucketArn: {"Fn::Sub": "arn:${AWS::Partition}:s3:::${BucketName}"}
                  Format: Parquet
                  Prefix: safeguards-data/inventory

        # The bucket policy. While NobodyHardDeletesSlabVersions stands, no request can
        # permanently delete a version under slab/ or safeguards-data/slab/; the
        # lifecycle rules still remove versions. To empty the bucket, remove that
        # statement first.
        RetentionBucketPolicy:
          Type: AWS::S3::BucketPolicy
          DeletionPolicy: RetainExceptOnCreate
          UpdateReplacePolicy: Retain
          Properties:
            Bucket:
              Ref: RetentionBucket
            PolicyDocument:
              Version: "2012-10-17"
              Statement:
                - Sid: NobodyHardDeletesSlabVersions
                  Effect: Deny
                  Principal: "*"
                  Action: s3:DeleteObjectVersion
                  Resource:
                    - Fn::Sub: "${RetentionBucket.Arn}/slab/*"
                    - Fn::Sub: "${RetentionBucket.Arn}/safeguards-data/slab/*"
                # The next two statements refuse IAM roles named anthropic-efs-*, except roles
                # in this AWS account with no path that fit the pattern under ArnNotLike.
                - Sid: OnlyThisStacksAnthropicRoles
                  Effect: Deny
                  Principal: "*"
                  Action: "s3:*"
                  Resource:
                    - Fn::Sub: "${RetentionBucket.Arn}"
                    - Fn::Sub: "${RetentionBucket.Arn}/*"
                  Condition:
                    ArnLike:
                      aws:PrincipalArn: {"Fn::Sub": "arn:${AWS::Partition}:iam::*:role/anthropic-efs-*"}
                    ArnNotLike:
                      aws:PrincipalArn: {"Fn::Sub": "arn:${AWS::Partition}:iam::${AWS::AccountId}:role/anthropic-efs-${RoleDigest}-*"}
                - Sid: NoAnthropicRoleUnderAPath
                  Effect: Deny
                  Principal: "*"
                  Action: "s3:*"
                  Resource:
                    - Fn::Sub: "${RetentionBucket.Arn}"
                    - Fn::Sub: "${RetentionBucket.Arn}/*"
                  Condition:
                    ArnLike:
                      aws:PrincipalArn: {"Fn::Sub": "arn:${AWS::Partition}:iam::*:role/*/anthropic-efs-*"}
                - Sid: RequireTls
                  Effect: Deny
                  Principal: "*"
                  Action: "s3:*"
                  Resource:
                    - Fn::Sub: "${RetentionBucket.Arn}"
                    - Fn::Sub: "${RetentionBucket.Arn}/*"
                  Condition:
                    Bool:
                      aws:SecureTransport: "false"
                - Sid: S3DeliversInventoryReports
                  Effect: Allow
                  Principal:
                    Service: s3.amazonaws.com
                  Action: s3:PutObject
                  Resource:
                    - Fn::Sub: "${RetentionBucket.Arn}/inventory/*"
                    - Fn::Sub: "${RetentionBucket.Arn}/safeguards-data/inventory/*"
                  Condition:
                    StringEquals:
                      aws:SourceAccount:
                        Ref: AWS::AccountId
                      s3:x-amz-acl: bucket-owner-full-control
                    ArnLike:
                      aws:SourceArn: {"Fn::Sub": "${RetentionBucket.Arn}"}

        # The role for writing.
        IngestRole:
          Type: AWS::IAM::Role
          Properties:
            RoleName:
              Fn::Sub: "anthropic-efs-${RoleDigest}-ingest"
            Description: Anthropic writes retained data under slab/ and media/ through this role.
            AssumeRolePolicyDocument:
              Version: "2012-10-17"
              Statement:
                - Sid: AnthropicRolesAssumeWithExternalIdAndPurpose
                  Effect: Allow
                  Principal: {"AWS": "arn:aws:iam::804820989669:root"}
                  Action: sts:AssumeRole
                  Condition:
                    StringEquals:
                      aws:PrincipalOrgID: o-xxxxxxxxxx
                      sts:ExternalId: {"Fn::If": [HasUserProfileId, {"Fn::Sub": "anthropic-efs:${OrganizationId}:${UserProfileId}"}, {"Fn::Sub": "anthropic-efs:${OrganizationId}"}]}
                      sts:SourceIdentity: [anthropic-efs-ingest]
                    ArnLike: {"aws:PrincipalArn": "arn:aws:iam::804820989669:role/anthropic-storage-broker-*"}
                - Sid: AnthropicRolesNameTheirPurpose
                  Effect: Allow
                  Principal: {"AWS": "arn:aws:iam::804820989669:root"}
                  Action: sts:SetSourceIdentity
                  Condition:
                    StringEquals:
                      aws:PrincipalOrgID: o-xxxxxxxxxx
                      sts:SourceIdentity: [anthropic-efs-ingest]
                    ArnLike: {"aws:PrincipalArn": "arn:aws:iam::804820989669:role/anthropic-storage-broker-*"}
            Policies:
              - PolicyName: anthropic-ingest
                PolicyDocument:
                  Version: "2012-10-17"
                  Statement:
                    - Sid: WriteSlabAndMedia
                      Effect: Allow
                      Action: ["s3:PutObject", "s3:AbortMultipartUpload", "s3:ListMultipartUploadParts"]
                      Resource:
                        - Fn::Sub: "${RetentionBucket.Arn}/slab/*"
                        - Fn::Sub: "${RetentionBucket.Arn}/safeguards-data/slab/*"
                        - Fn::Sub: "${RetentionBucket.Arn}/media/*"
                        - Fn::Sub: "${RetentionBucket.Arn}/safeguards-data/media/*"
                    - Sid: EncryptThroughS3
                      Effect: Allow
                      Action: ["kms:GenerateDataKey", "kms:Decrypt"]
                      Resource: {"Fn::GetAtt": [RetentionKey, Arn]}
                      Condition:
                        StringEquals:
                          kms:ViaService: {"Fn::Sub": "s3.${AWS::Region}.${AWS::URLSuffix}"}

        # The role for reading.
        ReadRole:
          Type: AWS::IAM::Role
          Properties:
            RoleName:
              Fn::Sub: "anthropic-efs-${RoleDigest}-read"
            Description: Anthropic reads under slab/, media/ and slab-manifest/ through this role, and lists those three prefixes.
            AssumeRolePolicyDocument:
              Version: "2012-10-17"
              Statement:
                - Sid: AnthropicRolesAssumeWithExternalIdAndPurpose
                  Effect: Allow
                  Principal: {"AWS": "arn:aws:iam::804820989669:root"}
                  Action: sts:AssumeRole
                  Condition:
                    StringEquals:
                      aws:PrincipalOrgID: o-xxxxxxxxxx
                      sts:ExternalId: {"Fn::If": [HasUserProfileId, {"Fn::Sub": "anthropic-efs:${OrganizationId}:${UserProfileId}"}, {"Fn::Sub": "anthropic-efs:${OrganizationId}"}]}
                      sts:SourceIdentity: [anthropic-efs-read]
                    ArnLike: {"aws:PrincipalArn": "arn:aws:iam::804820989669:role/anthropic-storage-broker-*"}
                - Sid: AnthropicRolesNameTheirPurpose
                  Effect: Allow
                  Principal: {"AWS": "arn:aws:iam::804820989669:root"}
                  Action: sts:SetSourceIdentity
                  Condition:
                    StringEquals:
                      aws:PrincipalOrgID: o-xxxxxxxxxx
                      sts:SourceIdentity: [anthropic-efs-read]
                    ArnLike: {"aws:PrincipalArn": "arn:aws:iam::804820989669:role/anthropic-storage-broker-*"}
            Policies:
              - PolicyName: anthropic-read
                PolicyDocument:
                  Version: "2012-10-17"
                  Statement:
                    - Sid: ReadRetentionPrefixes
                      Effect: Allow
                      Action: ["s3:GetObject", "s3:GetObjectVersion"]
                      Resource:
                        - Fn::Sub: "${RetentionBucket.Arn}/slab/*"
                        - Fn::Sub: "${RetentionBucket.Arn}/safeguards-data/slab/*"
                        - Fn::Sub: "${RetentionBucket.Arn}/media/*"
                        - Fn::Sub: "${RetentionBucket.Arn}/safeguards-data/media/*"
                        - Fn::Sub: "${RetentionBucket.Arn}/slab-manifest/*"
                        - Fn::Sub: "${RetentionBucket.Arn}/safeguards-data/slab-manifest/*"
                    - Sid: ListRetentionPrefixes
                      Effect: Allow
                      Action: ["s3:ListBucket", "s3:ListBucketVersions"]
                      Resource: {"Fn::Sub": "${RetentionBucket.Arn}"}
                      Condition:
                        StringLike:
                          s3:prefix: ["slab/*", "safeguards-data/slab/*", "media/*", "safeguards-data/media/*", "slab-manifest/*", "safeguards-data/slab-manifest/*"]
                    - Sid: DecryptThroughS3
                      Effect: Allow
                      Action: ["kms:Decrypt"]
                      Resource: {"Fn::GetAtt": [RetentionKey, Arn]}
                      Condition:
                        StringEquals:
                          kms:ViaService: {"Fn::Sub": "s3.${AWS::Region}.${AWS::URLSuffix}"}

        # The role for maintenance.
        MaintenanceRole:
          Type: AWS::IAM::Role
          Properties:
            RoleName:
              Fn::Sub: "anthropic-efs-${RoleDigest}-maintenance"
            Description: Anthropic's maintenance reads, writes and soft-deletes objects under slab/, media/ and slab-manifest/ through this role, and reads the bucket's inventory reports under inventory/; it never removes an object version.
            AssumeRolePolicyDocument:
              Version: "2012-10-17"
              Statement:
                - Sid: AnthropicRolesAssumeWithExternalIdAndPurpose
                  Effect: Allow
                  Principal: {"AWS": "arn:aws:iam::804820989669:root"}
                  Action: sts:AssumeRole
                  Condition:
                    StringEquals:
                      aws:PrincipalOrgID: o-xxxxxxxxxx
                      sts:ExternalId: {"Fn::If": [HasUserProfileId, {"Fn::Sub": "anthropic-efs:${OrganizationId}:${UserProfileId}"}, {"Fn::Sub": "anthropic-efs:${OrganizationId}"}]}
                      sts:SourceIdentity: [anthropic-efs-maint-manifest, anthropic-efs-maint-rewrite, anthropic-efs-maint-reclaim, anthropic-efs-maint-backstop]
                    ArnLike: {"aws:PrincipalArn": "arn:aws:iam::804820989669:role/anthropic-storage-broker-*"}
                - Sid: AnthropicRolesNameTheirPurpose
                  Effect: Allow
                  Principal: {"AWS": "arn:aws:iam::804820989669:root"}
                  Action: sts:SetSourceIdentity
                  Condition:
                    StringEquals:
                      aws:PrincipalOrgID: o-xxxxxxxxxx
                      sts:SourceIdentity: [anthropic-efs-maint-manifest, anthropic-efs-maint-rewrite, anthropic-efs-maint-reclaim, anthropic-efs-maint-backstop]
                    ArnLike: {"aws:PrincipalArn": "arn:aws:iam::804820989669:role/anthropic-storage-broker-*"}
            Policies:
              - PolicyName: anthropic-maintenance
                PolicyDocument:
                  Version: "2012-10-17"
                  Statement:
                    - Sid: ReadWriteSoftDeleteRetentionPrefixes
                      Effect: Allow
                      Action: ["s3:GetObject", "s3:GetObjectVersion", "s3:PutObject", "s3:DeleteObject", "s3:AbortMultipartUpload", "s3:ListMultipartUploadParts"]
                      Resource:
                        - Fn::Sub: "${RetentionBucket.Arn}/slab/*"
                        - Fn::Sub: "${RetentionBucket.Arn}/safeguards-data/slab/*"
                        - Fn::Sub: "${RetentionBucket.Arn}/media/*"
                        - Fn::Sub: "${RetentionBucket.Arn}/safeguards-data/media/*"
                        - Fn::Sub: "${RetentionBucket.Arn}/slab-manifest/*"
                        - Fn::Sub: "${RetentionBucket.Arn}/safeguards-data/slab-manifest/*"
                    - Sid: ReadInventoryReports
                      Effect: Allow
                      Action: s3:GetObject
                      Resource:
                        - Fn::Sub: "${RetentionBucket.Arn}/inventory/*"
                        - Fn::Sub: "${RetentionBucket.Arn}/safeguards-data/inventory/*"
                    - Sid: ListRetentionPrefixes
                      Effect: Allow
                      Action: s3:ListBucket
                      Resource: {"Fn::Sub": "${RetentionBucket.Arn}"}
                      Condition:
                        StringLike:
                          s3:prefix: ["slab/*", "safeguards-data/slab/*", "media/*", "safeguards-data/media/*", "slab-manifest/*", "safeguards-data/slab-manifest/*", "inventory/*", "safeguards-data/inventory/*"]
                    - Sid: ReadBucketConfiguration
                      Effect: Allow
                      Action: ["s3:GetBucketLocation", "s3:GetBucketVersioning", "s3:GetLifecycleConfiguration", "s3:GetEncryptionConfiguration", "s3:GetBucketPublicAccessBlock", "s3:GetBucketOwnershipControls", "s3:GetBucketObjectLockConfiguration", "s3:GetBucketRequestPayment", "s3:GetReplicationConfiguration", "s3:GetMetricsConfiguration", "s3:GetInventoryConfiguration", "s3:GetBucketPolicy"]
                      Resource: {"Fn::Sub": "${RetentionBucket.Arn}"}
                    - Sid: ListUnfinishedMultipartUploads
                      Effect: Allow
                      Action: s3:ListBucketMultipartUploads
                      Resource: {"Fn::Sub": "${RetentionBucket.Arn}"}
                    - Sid: EncryptAndDecryptThroughS3
                      Effect: Allow
                      Action: ["kms:GenerateDataKey", "kms:Decrypt"]
                      Resource: {"Fn::GetAtt": [RetentionKey, Arn]}
                      Condition:
                        StringEquals:
                          kms:ViaService: {"Fn::Sub": "s3.${AWS::Region}.${AWS::URLSuffix}"}

        # The role for erasing media.
        MediaErasureRole:
          Type: AWS::IAM::Role
          Properties:
            RoleName:
              Fn::Sub: "anthropic-efs-${RoleDigest}-media-erasure"
            Description: Anthropic's media purge lists media/ and permanently deletes object versions under it through this role, and nothing else.
            AssumeRolePolicyDocument:
              Version: "2012-10-17"
              Statement:
                - Sid: AnthropicRolesAssumeWithExternalIdAndPurpose
                  Effect: Allow
                  Principal: {"AWS": "arn:aws:iam::804820989669:root"}
                  Action: sts:AssumeRole
                  Condition:
                    StringEquals:
                      aws:PrincipalOrgID: o-xxxxxxxxxx
                      sts:ExternalId: {"Fn::If": [HasUserProfileId, {"Fn::Sub": "anthropic-efs:${OrganizationId}:${UserProfileId}"}, {"Fn::Sub": "anthropic-efs:${OrganizationId}"}]}
                      sts:SourceIdentity: [anthropic-efs-purge]
                    ArnLike: {"aws:PrincipalArn": "arn:aws:iam::804820989669:role/anthropic-storage-broker-*"}
                - Sid: AnthropicRolesNameTheirPurpose
                  Effect: Allow
                  Principal: {"AWS": "arn:aws:iam::804820989669:root"}
                  Action: sts:SetSourceIdentity
                  Condition:
                    StringEquals:
                      aws:PrincipalOrgID: o-xxxxxxxxxx
                      sts:SourceIdentity: [anthropic-efs-purge]
                    ArnLike: {"aws:PrincipalArn": "arn:aws:iam::804820989669:role/anthropic-storage-broker-*"}
            Policies:
              - PolicyName: anthropic-media-erasure
                PolicyDocument:
                  Version: "2012-10-17"
                  Statement:
                    - Sid: ListMediaVersions
                      Effect: Allow
                      Action: s3:ListBucketVersions
                      Resource: {"Fn::Sub": "${RetentionBucket.Arn}"}
                      Condition:
                        StringLike:
                          s3:prefix: ["media/*", "safeguards-data/media/*"]
                    - Sid: HardDeleteMediaVersions
                      Effect: Allow
                      Action: s3:DeleteObjectVersion
                      Resource:
                        - Fn::Sub: "${RetentionBucket.Arn}/media/*"
                        - Fn::Sub: "${RetentionBucket.Arn}/safeguards-data/media/*"

        # The role for "Test setup" and later checks.
        VerifyRole:
          Type: AWS::IAM::Role
          Properties:
            RoleName:
              Fn::Sub: "anthropic-efs-${RoleDigest}-verify"
            Description: Anthropic's verifier writes, reads and deletes test objects under verify/ through this role, reads the bucket configuration, and may read the inventory report manifests under inventory/.
            AssumeRolePolicyDocument:
              Version: "2012-10-17"
              Statement:
                - Sid: AnthropicRolesAssumeWithExternalIdAndPurpose
                  Effect: Allow
                  Principal: {"AWS": "arn:aws:iam::804820989669:root"}
                  Action: sts:AssumeRole
                  Condition:
                    StringEquals:
                      aws:PrincipalOrgID: o-xxxxxxxxxx
                      sts:ExternalId: {"Fn::If": [HasUserProfileId, {"Fn::Sub": "anthropic-efs:${OrganizationId}:${UserProfileId}"}, {"Fn::Sub": "anthropic-efs:${OrganizationId}"}]}
                      sts:SourceIdentity: [anthropic-efs-verify]
                    ArnLike: {"aws:PrincipalArn": "arn:aws:iam::804820989669:role/anthropic-storage-broker-*"}
                - Sid: AnthropicRolesNameTheirPurpose
                  Effect: Allow
                  Principal: {"AWS": "arn:aws:iam::804820989669:root"}
                  Action: sts:SetSourceIdentity
                  Condition:
                    StringEquals:
                      aws:PrincipalOrgID: o-xxxxxxxxxx
                      sts:SourceIdentity: [anthropic-efs-verify]
                    ArnLike: {"aws:PrincipalArn": "arn:aws:iam::804820989669:role/anthropic-storage-broker-*"}
            Policies:
              - PolicyName: anthropic-verify
                PolicyDocument:
                  Version: "2012-10-17"
                  Statement:
                    - Sid: ProbeUnderVerifyPrefix
                      Effect: Allow
                      Action: ["s3:PutObject", "s3:GetObject", "s3:GetObjectVersion", "s3:DeleteObject", "s3:DeleteObjectVersion"]
                      Resource:
                        - Fn::Sub: "${RetentionBucket.Arn}/verify/*"
                        - Fn::Sub: "${RetentionBucket.Arn}/safeguards-data/verify/*"
                    - Sid: ListVerifyVersions
                      Effect: Allow
                      Action: s3:ListBucketVersions
                      Resource: {"Fn::Sub": "${RetentionBucket.Arn}"}
                      Condition:
                        StringLike:
                          s3:prefix: ["verify/*", "safeguards-data/verify/*"]
                    - Sid: ReadInventoryManifests
                      Effect: Allow
                      Action: s3:GetObject
                      Resource:
                        - Fn::Sub: "${RetentionBucket.Arn}/inventory/*/manifest.json"
                        - Fn::Sub: "${RetentionBucket.Arn}/safeguards-data/inventory/*/manifest.json"
                        - Fn::Sub: "${RetentionBucket.Arn}/inventory/*/manifest.checksum"
                        - Fn::Sub: "${RetentionBucket.Arn}/safeguards-data/inventory/*/manifest.checksum"
                    - Sid: ListInventoryReports
                      Effect: Allow
                      Action: s3:ListBucket
                      Resource: {"Fn::Sub": "${RetentionBucket.Arn}"}
                      Condition:
                        StringLike:
                          s3:prefix: ["inventory/*", "safeguards-data/inventory/*"]
                    - Sid: ReadBucketConfiguration
                      Effect: Allow
                      Action: ["s3:GetBucketLocation", "s3:GetBucketVersioning", "s3:GetLifecycleConfiguration", "s3:GetEncryptionConfiguration", "s3:GetBucketPublicAccessBlock", "s3:GetBucketOwnershipControls", "s3:GetBucketObjectLockConfiguration", "s3:GetBucketRequestPayment", "s3:GetReplicationConfiguration", "s3:GetMetricsConfiguration", "s3:GetInventoryConfiguration", "s3:GetBucketPolicy"]
                      Resource: {"Fn::Sub": "${RetentionBucket.Arn}"}
                    - Sid: ReadBucketTags
                      Effect: Allow
                      Action: s3:GetBucketTagging
                      Resource: {"Fn::Sub": "${RetentionBucket.Arn}"}
                    - Sid: ReadIntelligentTieringConfiguration
                      Effect: Allow
                      Action: s3:GetIntelligentTieringConfiguration
                      Resource: {"Fn::Sub": "${RetentionBucket.Arn}"}
                    - Sid: EncryptAndDecryptThroughS3
                      Effect: Allow
                      Action: ["kms:GenerateDataKey", "kms:Decrypt"]
                      Resource: {"Fn::GetAtt": [RetentionKey, Arn]}
                      Condition:
                        StringEquals:
                          kms:ViaService: {"Fn::Sub": "s3.${AWS::Region}.${AWS::URLSuffix}"}
                    - Sid: DescribeBucketKey
                      Effect: Allow
                      Action: kms:DescribeKey
                      Resource: {"Fn::GetAtt": [RetentionKey, Arn]}

        # The role for transcripts.
        TranscriptsRole:
          Type: AWS::IAM::Role
          Properties:
            RoleName:
              Fn::Sub: "anthropic-efs-${RoleDigest}-transcripts"
            Description: Anthropic writes transcripts under transcripts/ through this role, and lists and permanently deletes them there; it cannot read one.
            AssumeRolePolicyDocument:
              Version: "2012-10-17"
              Statement:
                - Sid: AnthropicRolesAssumeWithExternalIdAndPurpose
                  Effect: Allow
                  Principal: {"AWS": "arn:aws:iam::804820989669:root"}
                  Action: sts:AssumeRole
                  Condition:
                    StringEquals:
                      aws:PrincipalOrgID: o-xxxxxxxxxx
                      sts:ExternalId: {"Fn::If": [HasUserProfileId, {"Fn::Sub": "anthropic-efs:${OrganizationId}:${UserProfileId}"}, {"Fn::Sub": "anthropic-efs:${OrganizationId}"}]}
                      sts:SourceIdentity: [anthropic-efs-transcripts, anthropic-efs-transcripts-removal, anthropic-efs-transcripts-check]
                    ArnLike: {"aws:PrincipalArn": "arn:aws:iam::804820989669:role/anthropic-storage-broker-*"}
                    ArnNotLike: {"aws:PrincipalArn": "arn:aws:iam::804820989669:role/*/*"}
                - Sid: AnthropicRolesNameTheirPurpose
                  Effect: Allow
                  Principal: {"AWS": "arn:aws:iam::804820989669:root"}
                  Action: sts:SetSourceIdentity
                  Condition:
                    StringEquals:
                      aws:PrincipalOrgID: o-xxxxxxxxxx
                      sts:SourceIdentity: [anthropic-efs-transcripts, anthropic-efs-transcripts-removal, anthropic-efs-transcripts-check]
                    ArnLike: {"aws:PrincipalArn": "arn:aws:iam::804820989669:role/anthropic-storage-broker-*"}
                    ArnNotLike: {"aws:PrincipalArn": "arn:aws:iam::804820989669:role/*/*"}
                - Sid: OnlyNamedRolesMayRemove
                  Effect: Deny
                  Principal: {"AWS": "*"}
                  Action: sts:AssumeRole
                  Condition:
                    ArnNotEquals:
                      aws:PrincipalArn: ["arn:aws:iam::804820989669:role/anthropic-storage-broker-transcripts"]
                    StringEquals:
                      sts:SourceIdentity: anthropic-efs-transcripts-removal

        TranscriptsRolePolicy:
          Type: AWS::IAM::RolePolicy
          Properties:
            RoleName:
              Ref: TranscriptsRole
            PolicyName:
              Fn::Sub: "anthropic-efs-transcripts-${BucketName}"
            PolicyDocument:
              Version: "2012-10-17"
              Statement:
                # A write must ask for SSE-KMS and name this stack's key by its full
                # ARN, so every transcript is encrypted under that key, and must carry
                # If-None-Match, so S3 refuses a write onto a name that is taken.
                - Sid: TranscriptsWritesNamingTheKey
                  Effect: Allow
                  Action: s3:PutObject
                  Resource: {"Fn::Sub": "${RetentionBucket.Arn}/transcripts/*"}
                  Condition:
                    StringEquals:
                      aws:SourceIdentity: anthropic-efs-transcripts
                      s3:x-amz-server-side-encryption: aws:kms
                      s3:x-amz-server-side-encryption-aws-kms-key-id: {"Fn::GetAtt": [RetentionKey, Arn]}
                    "Null":
                      s3:if-none-match: "false"
                - Sid: TranscriptsRemovalListsVersions
                  Effect: Allow
                  Action: s3:ListBucketVersions
                  Resource: {"Fn::Sub": "${RetentionBucket.Arn}"}
                  Condition:
                    StringEquals:
                      aws:SourceIdentity: anthropic-efs-transcripts-removal
                    StringLike:
                      s3:prefix: "transcripts/*"
                - Sid: TranscriptsRemovalDeletesVersions
                  Effect: Allow
                  Action: s3:DeleteObjectVersion
                  Resource: {"Fn::Sub": "${RetentionBucket.Arn}/transcripts/*"}
                  Condition:
                    StringEquals:
                      aws:SourceIdentity: anthropic-efs-transcripts-removal
                - Sid: SetupCheckWritesItsProbe
                  Effect: Allow
                  Action: s3:PutObject
                  Resource: {"Fn::Sub": "${RetentionBucket.Arn}/transcripts/test-setup/*"}
                  Condition:
                    StringEquals:
                      aws:SourceIdentity: anthropic-efs-transcripts-check
                      s3:x-amz-server-side-encryption: aws:kms
                      s3:x-amz-server-side-encryption-aws-kms-key-id: {"Fn::GetAtt": [RetentionKey, Arn]}
                    "Null":
                      s3:if-none-match: "false"
                - Sid: SetupCheckListsItsProbe
                  Effect: Allow
                  Action: s3:ListBucketVersions
                  Resource: {"Fn::Sub": "${RetentionBucket.Arn}"}
                  Condition:
                    StringEquals:
                      aws:SourceIdentity: anthropic-efs-transcripts-check
                    StringLike:
                      s3:prefix: "transcripts/test-setup/*"
                - Sid: SetupCheckRemovesItsProbe
                  Effect: Allow
                  Action: ["s3:DeleteObject", "s3:DeleteObjectVersion"]
                  Resource: {"Fn::Sub": "${RetentionBucket.Arn}/transcripts/test-setup/*"}
                  Condition:
                    StringEquals:
                      aws:SourceIdentity: anthropic-efs-transcripts-check
                - Sid: EncryptAndDecryptThroughS3
                  Effect: Allow
                  Action: ["kms:GenerateDataKey", "kms:Decrypt"]
                  Resource: {"Fn::GetAtt": [RetentionKey, Arn]}
                  Condition:
                    StringEquals:
                      kms:ViaService: {"Fn::Sub": "s3.${AWS::Region}.${AWS::URLSuffix}"}

        # One role writes cases and reads your responses. Anthropic names each
        # session's job in its source identity, which CloudTrail records. Only the
        # identity anthropic-efs-review-removal can delete, and its only S3 actions
        # are to list versions and delete. The identities anthropic-efs-review-cases
        # and anthropic-efs-review-responses each hold all the role's other grants.
        ReviewRole:
          Type: AWS::IAM::Role
          Properties:
            RoleName:
              Fn::Sub: "anthropic-efs-${RoleDigest}-review"
            Description: Anthropic writes, reads and lists review cases, writes summaries and notices, and reads and lists your responses through this role. A session with source identity anthropic-efs-review-removal can only list and permanently delete review cases, summaries and notices. This role cannot read a transcript, or write, change or delete your responses.
            AssumeRolePolicyDocument:
              Version: "2012-10-17"
              Statement:
                - Sid: AnthropicRolesAssumeWithExternalIdAndPurpose
                  Effect: Allow
                  Principal: {"AWS": "arn:aws:iam::804820989669:root"}
                  Action: sts:AssumeRole
                  Condition:
                    StringEquals:
                      aws:PrincipalOrgID: o-xxxxxxxxxx
                      sts:ExternalId: {"Fn::If": [HasUserProfileId, {"Fn::Sub": "anthropic-efs:${OrganizationId}:${UserProfileId}"}, {"Fn::Sub": "anthropic-efs:${OrganizationId}"}]}
                      sts:SourceIdentity: [anthropic-efs-review-cases, anthropic-efs-review-responses, anthropic-efs-review-removal]
                    ArnLike: {"aws:PrincipalArn": "arn:aws:iam::804820989669:role/anthropic-review-broker-*"}
                    ArnNotLike: {"aws:PrincipalArn": "arn:aws:iam::804820989669:role/*/*"}
                - Sid: AnthropicRolesNameTheirPurpose
                  Effect: Allow
                  Principal: {"AWS": "arn:aws:iam::804820989669:root"}
                  Action: sts:SetSourceIdentity
                  Condition:
                    StringEquals:
                      aws:PrincipalOrgID: o-xxxxxxxxxx
                      sts:SourceIdentity: [anthropic-efs-review-cases, anthropic-efs-review-responses, anthropic-efs-review-removal]
                    ArnLike: {"aws:PrincipalArn": "arn:aws:iam::804820989669:role/anthropic-review-broker-*"}
                    ArnNotLike: {"aws:PrincipalArn": "arn:aws:iam::804820989669:role/*/*"}
                - Sid: OnlyNamedRolesMayRemove
                  Effect: Deny
                  Principal: {"AWS": "*"}
                  Action: sts:AssumeRole
                  Condition:
                    ArnNotEquals:
                      aws:PrincipalArn: ["arn:aws:iam::804820989669:role/anthropic-review-broker-cases", "arn:aws:iam::804820989669:role/anthropic-review-broker-aws"]
                    StringEquals:
                      sts:SourceIdentity: anthropic-efs-review-removal

        ReviewRolePolicy:
          Type: AWS::IAM::RolePolicy
          Properties:
            RoleName:
              Ref: ReviewRole
            PolicyName:
              Fn::Sub: "anthropic-efs-review-${BucketName}"
            PolicyDocument:
              Version: "2012-10-17"
              Statement:
                - Sid: ReviewWritesCasesNamingTheKey
                  Effect: Allow
                  Action: s3:PutObject
                  Resource: {"Fn::Sub": "${RetentionBucket.Arn}/review-cases/*"}
                  Condition:
                    StringEquals:
                      s3:x-amz-server-side-encryption: aws:kms
                      s3:x-amz-server-side-encryption-aws-kms-key-id: {"Fn::GetAtt": [RetentionKey, Arn]}
                    StringNotEquals:
                      aws:SourceIdentity: anthropic-efs-review-removal
                - Sid: ReviewReadsCasesAndResponses
                  Effect: Allow
                  Action: s3:GetObject
                  Resource:
                    - Fn::Sub: "${RetentionBucket.Arn}/review-cases/*"
                    - Fn::Sub: "${RetentionBucket.Arn}/review-responses/*"
                  Condition:
                    StringNotEquals:
                      aws:SourceIdentity: anthropic-efs-review-removal
                - Sid: ReviewListsCasesAndResponses
                  Effect: Allow
                  Action: s3:ListBucket
                  Resource: {"Fn::Sub": "${RetentionBucket.Arn}"}
                  Condition:
                    StringLike:
                      s3:prefix: ["review-cases/*", "review-responses/*"]
                    StringNotEquals:
                      aws:SourceIdentity: anthropic-efs-review-removal
                - Sid: ReviewCreatesSummariesAndNotices
                  Effect: Allow
                  Action: s3:PutObject
                  Resource:
                    - Fn::Sub: "${RetentionBucket.Arn}/review-summaries/*"
                    - Fn::Sub: "${RetentionBucket.Arn}/review-notices/*"
                  Condition:
                    StringEquals:
                      s3:x-amz-server-side-encryption: aws:kms
                      s3:x-amz-server-side-encryption-aws-kms-key-id: {"Fn::GetAtt": [RetentionKey, Arn]}
                    "Null":
                      s3:if-none-match: "false"
                    StringNotEquals:
                      aws:SourceIdentity: anthropic-efs-review-removal
                - Sid: ReviewRemovalListsVersions
                  Effect: Allow
                  Action: s3:ListBucketVersions
                  Resource: {"Fn::Sub": "${RetentionBucket.Arn}"}
                  Condition:
                    StringEquals:
                      aws:SourceIdentity: anthropic-efs-review-removal
                    StringLike:
                      s3:prefix: ["review-cases/*", "review-summaries/*", "review-notices/*"]
                - Sid: ReviewRemovalDeletesVersions
                  Effect: Allow
                  Action: s3:DeleteObjectVersion
                  Resource:
                    - Fn::Sub: "${RetentionBucket.Arn}/review-cases/*"
                    - Fn::Sub: "${RetentionBucket.Arn}/review-summaries/*"
                    - Fn::Sub: "${RetentionBucket.Arn}/review-notices/*"
                  Condition:
                    StringEquals:
                      aws:SourceIdentity: anthropic-efs-review-removal
                - Sid: EncryptAndDecryptThroughS3
                  Effect: Allow
                  Action: ["kms:GenerateDataKey", "kms:Decrypt"]
                  Resource: {"Fn::GetAtt": [RetentionKey, Arn]}
                  Condition:
                    StringEquals:
                      kms:ViaService: {"Fn::Sub": "s3.${AWS::Region}.${AWS::URLSuffix}"}

        StackNameCheck:
          Type: AWS::CloudFormation::WaitConditionHandle
          Metadata:
            Check: {"Fn::Select": [1, {"Fn::If": [NamedAfterDigest, [a, b], [a]]}]}

      Outputs:
        BucketName:
          Description: The bucket.
          Value:
            Ref: RetentionBucket
        BucketRegion:
          Description: The region of the bucket and key.
          Value:
            Ref: AWS::Region
        KeyArn:
          Description: The KMS key that encrypts the bucket.
          Value:
            Fn::GetAtt: [RetentionKey, Arn]
        IngestRoleArn:
          Description: The ingest role.
          Value:
            Fn::GetAtt: [IngestRole, Arn]
        ReadRoleArn:
          Description: The read role.
          Value:
            Fn::GetAtt: [ReadRole, Arn]
        MaintenanceRoleArn:
          Description: The maintenance role.
          Value:
            Fn::GetAtt: [MaintenanceRole, Arn]
        MediaErasureRoleArn:
          Description: The media-erasure role.
          Value:
            Fn::GetAtt: [MediaErasureRole, Arn]
        VerifyRoleArn:
          Description: The verifier role.
          Value:
            Fn::GetAtt: [VerifyRole, Arn]
        TemplateVersion:
          Description: The version of this file.
          Value: "2"
        TranscriptsRoleArn:
          Description: The transcripts role.
          Value:
            Fn::GetAtt: [TranscriptsRole, Arn]
        ReviewRoleArn:
          Description: The review role.
          Value:
            Fn::GetAtt: [ReviewRole, Arn]
      ```
    </File>
  </Tab>

  <Tab title="File Terraform">
    <File filename="customer-bucket-setup.tf">
      ```hcl
      # Salinan untuk dibaca, dari dokumentasi Anthropic. Jangan di-deploy: o-xxxxxxxxxx menggantikan ID organisasi AWS Anthropic. Gunakan file yang diberikan Claude Console kepada Anda.
      # Penyiapan penyimpanan Anthropic (Terraform): satu bucket untuk data yang disimpan, transkrip
      # dan file peninjauan.
      # Dokumentasi:
      # https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/external-storage
      #
      # Perintah di bawah ini untuk bash atau zsh. Di PowerShell, jalankan dulu
      # $env:AWS_REGION = "us-east-1", dengan region Anda menggantikan us-east-1, hapus
      # AWS_REGION=... dari setiap perintah terraform, dan ubah setiap backslash menjadi backtick.
      #
      # Terapkan dengan Terraform 1.5 atau lebih baru dan provider AWS 5.x atau 6.x, dengan
      # kredensial untuk akun AWS yang akan memiliki bucket, dari direktori
      # yang hanya berisi file ini, satu direktori untuk setiap bucket. Terapkan file apa
      # adanya. Bucket dan kunci dibuat di region yang ditetapkan AWS_REGION. Perintah
      # ini menetapkan us-east-1, yang direkomendasikan Anthropic; jika perintah Console
      # menyebut region lain, gunakan region tersebut:
      #   terraform init
      #   AWS_REGION=us-east-1 terraform apply -var "bucket_name=<bucket name>" \
      #     -var "organization_id=<organization id>" -var "region=us-east-1"
      # Terapkan di region AWS yang ditunjukkan dalam perintah Console. Bucket di region mana pun
      # selain yang dimasukkan di Console akan gagal pada "Test setup". Apply berhenti
      # tanpa membuat apa pun jika region Anda berada di AWS GovCloud (US), China, atau
      # bagian AWS terpisah lainnya, atau jika nama bucket sudah dipakai, di akun
      # AWS Anda atau milik orang lain.
      # Baca setiap plan sebelum Anda menerapkannya.
      # Setelah apply selesai, tekan "Test setup" di Console.
      #
      # Jika perusahaan lain memberi Anda ID organisasi, tambahkan
      # -var "user_profile_id=<ID profil pengguna Anda, yang dimiliki perusahaan itu>" setiap
      # kali, kecuali salinan Anda sudah berisi nilai tersebut. Apply berikutnya tanpa keduanya
      # berhenti sebelum mengubah apa pun.
      # Sebelum menerapkan, berikan kepada perusahaan itu ID akun AWS Anda, nama bucket
      # dan region AWS. Setelahnya, beri tahu bahwa Anda telah menerapkan: perusahaan itu, bukan Anda,
      # yang menekan "Test setup". Jika file ini menyebut Console atau mengarahkan Anda ke
      # Anthropic, hubungi perusahaan itu.
      # Jika Anda menerapkan ini untuk salah satu pelanggan Anda sendiri, teruskan user_profile_id
      # pelanggan tersebut dengan cara yang sama.
      #
      # "Test setup", dan pemeriksaan berikutnya, membaca konfigurasi bucket, mencoba
      # peran (sebagian percobaan memang dimaksudkan untuk ditolak), serta menulis, membaca, dan menghapus satu
      # objek uji kecil di bawah verify/ atau safeguards-data/verify/.
      # Pemeriksaan transkrip menulis dan menghapus satu objek di bawah transcripts/test-setup/.
      #
      # transcripts_expiry_days dan review_expiry_days memiliki nilai default. Untuk menetapkan
      # yang kedua, lihat deskripsinya dan tambahkan -var "review_expiry_days=<days>".
      # Saat menerapkan lagi, gunakan region yang sama dan nilai yang sama. Hanya
      # review_expiry_days yang boleh berubah, dan transcripts_expiry_days jika Anthropic memberi
      # Anda angka lain. Nama peran memuat 20 karakter yang dibentuk dari
      # organization_id, user_profile_id, dan bucket_name. Jika salah satu id berubah,
      # apply berhenti dan menjelaskan alasannya. Memaksakan perubahan akan mengganti peran: setelah "Test
      # setup" lolos, penggantian itu membuat Anthropic tidak dapat lagi menjangkau bucket Anda.
      # Jangan terapkan file ini di direktori tempat Anda menerapkan file lama. Jika
      # nama peran dalam output Terraform Anda tidak memiliki 20 karakter tersebut, seperti
      # anthropic-efs-ingest, apply akan menghapus peran tersebut dan memutus
      # akses Anthropic ke bucket itu. Biarkan peran tersebut apa adanya dan hubungi
      # Anthropic.
      # Jangan ubah konfigurasi bucket, kebijakan bucket, kebijakan kunci,
      # peran, atau kebijakannya setelah menerapkan, kecuali untuk menetapkan review_expiry_days.
      #
      # Agar pengguna Anda sendiri dapat membaca transkrip dan file peninjauan, izinkan, dalam
      # kebijakan IAM mereka sendiri, s3:GetObject di bawah transcripts/ dan folder peninjauan,
      # s3:ListBucket yang dibatasi ke folder tersebut dengan kondisi s3:prefix, dan
      # kms:Decrypt pada kunci. Kunci juga mengenkripsi file data yang disimpan, jadi
      # jangan beri mereka izin S3 pada folder lain. Tidak ada yang dibuat file ini yang perlu
      # diubah untuk itu. Untuk membaca versi lama suatu file, mereka juga memerlukan
      # s3:GetObjectVersion dan s3:ListBucketVersions, dengan batasan yang sama. Untuk menulis
      # respons, mereka juga memerlukan s3:PutObject pada review-responses/* serta
      # kms:GenerateDataKey dan kms:Decrypt pada kunci. Tulis respons di bawah
      # review-responses/ dengan enkripsi default bucket: Anthropic tidak dapat membaca
      # respons yang dienkripsi dengan kunci KMS lain.
      #
      # Siapa pun di akun AWS ini yang dapat membuat peran IAM, atau memiliki hak S3 dan KMS
      # yang luas, dapat membaca transkrip, file peninjauan, dan metadata file, menghapus file, dan
      # memutus akses Anthropic. Pertimbangkan hal itu sebelum Anda membagikan akun.
      #
      # Untuk mencatat setiap penghapusan yang dilakukan peran, aktifkan data event CloudTrail untuk
      # bucket ini: setiap event menyebut peran dan source identity-nya. Kedaluwarsa
      # siklus hidup tidak tercatat dalam event tersebut.
      #
      # Kebijakan bucket menolak setiap peran IAM yang namanya diawali
      # anthropic-efs-, kecuali peran di akun AWS ini yang tidak memiliki path dan yang namanya
      # diawali anthropic-efs-, 20 karakter tersebut, dan tanda hubung. Jika peran
      # Anda memerlukan bucket, misalnya peran yang menjalankan Terraform, jangan gunakan
      # anthropic-efs- pada nama dan path-nya.
      #
      # Kunci, bucket, pengaturannya, dan kebijakannya ditandai
      # prevent_destroy: Terraform menolak plan apa pun yang menghapus atau menggantinya,
      # termasuk terraform destroy, selama blok-bloknya ada di file ini. Jika
      # Anda menghapus salah satu blok tersebut, apply berikutnya akan menghancurkan apa yang dideskripsikannya.
      # Untuk berhenti mengelolanya dengan Terraform tetapi tetap mempertahankannya, jalankan dulu terraform
      # state rm pada masing-masing sumber daya tersebut.
      #
      # Untuk mengakhiri akses Anthropic ke bucket ini, baca dulu "Berhenti menggunakan bucket Anda"
      # di dokumentasi, lalu hapus hanya ketujuh peran dan kebijakannya.
      # Bucket, aturan siklus hidupnya, dan kunci tetap ada, sehingga transkrip dan file peninjauan
      # tetap kedaluwarsa. Data yang disimpan tetap ada hingga Anda menghapusnya. Gunakan nilai
      # yang sama dan region tempat Anda menerapkan (ubah us-east-1 di sini jika Anda menerapkan
      # di tempat lain):
      #   AWS_REGION=us-east-1 terraform destroy "-target=aws_iam_role.anthropic" \
      #     "-target=aws_iam_role.transcripts_and_review" \
      #     -var "bucket_name=<bucket name>" -var "organization_id=<organization id>" \
      #     -var "region=us-east-1"
      # Jika Anda menerapkan dengan user_profile_id, teruskan juga di sini.
      # Peringatan Terraform tentang -target memang diperkirakan di sini.
      # terraform apply berikutnya dengan nilai yang sama akan membuatnya lagi.
      #
      # Deskripsi peran di bawah menyebut folder di tingkat teratas bucket; setiap
      # izin dan aturan untuk data yang disimpan juga berlaku di bawah safeguards-data/.
      # Transkrip ada di bawah transcripts/. File peninjauan ada di bawah review-cases/,
      # review-responses/, review-summaries/, dan review-notices/.
      #
      # Setiap penyiapan memiliki ketujuh peran, digunakan atau tidak, sehingga pilihan berikutnya tentang apa
      # yang disimpan di bucket ini tidak memerlukan pembaruan penyiapan.

      terraform {
        required_version = ">= 1.5.0"
        required_providers {
          aws = {
            source = "hashicorp/aws"

            # Uji dulu versi provider apa pun di luar rentang ini.
            version = ">= 5.0, <= 6.75.0"
          }
        }
      }

      variable "bucket_name" {
        type        = string
        description = "The name of the bucket this file creates in your account. If you entered a name in the Claude Console, use that one. If another company registers the bucket for you, use the name that you gave that company."
        validation {
          condition     = can(regex("^[a-z0-9][a-z0-9-]{1,61}[a-z0-9]$", var.bucket_name))
          error_message = "bucket_name must be an S3 bucket name of 3 to 63 lower-case letters, digits and hyphens, starting and ending with a letter or digit."
        }
      }

      variable "organization_id" {
        type        = string
        description = "The Anthropic organization id, not your AWS Organizations id, copied exactly from the Claude Console or as you were given it. If it differs, Anthropic cannot use the roles."
        validation {
          condition     = can(regex("^[a-z0-9]([a-z0-9._-]{0,126}[a-z0-9])?$", var.organization_id))
          error_message = "organization_id must be 1 to 128 lower-case letters, digits, \".\", \"_\" and \"-\", starting and ending with a letter or digit."
        }
      }

      variable "region" {
        type        = string
        description = "The AWS region of the bucket, as the Console's command gives it. The apply stops if AWS_REGION or your AWS profile sets another region."
        validation {
          condition     = can(regex("^[a-z]{2}(-[a-z]+)+-[0-9]+$", var.region))
          error_message = "region must be the name of an AWS region, such as us-east-1."
        }
      }

      variable "user_profile_id" {
        type        = string
        default     = ""
        description = "Leave this empty unless the bucket is for one customer of a company that offers Claude to its own customers. For such a bucket, pass that customer's user profile ID, which starts with \"uprof_\" and which that company has, every time you apply, and do not apply without it. With a value, the roles accept only the calls that Anthropic makes for that customer. Left empty, they accept the calls that it makes for the whole organization that organization_id names, which can include that company's other customers. That company registers the bucket and tests the setup: before the apply it needs the AWS account's ID, the bucket's name and the AWS region, and afterwards it needs to be told that the apply is done."
        validation {
          condition     = can(regex("^(uprof_[A-Za-z0-9_]{1,58})?$", var.user_profile_id))
          error_message = "user_profile_id must be empty, or \"uprof_\" followed by 1 to 58 letters, digits and \"_\"."
        }
      }

      variable "transcripts_expiry_days" {
        type        = number
        default     = 28
        description = "The number of days after which a transcript expires. A review summary expires after the same number of days, or after review_expiry_days if that is shorter. Keep the default unless Anthropic gives you another number. An expired file becomes a noncurrent version, which expires 3 days later."
        validation {
          condition     = var.transcripts_expiry_days >= 1 && var.transcripts_expiry_days <= 28 && floor(var.transcripts_expiry_days) == var.transcripts_expiry_days
          error_message = "transcripts_expiry_days must be a whole number of days from 1 to 28."
        }
      }

      variable "review_expiry_days" {
        type        = number
        default     = 2555
        description = "The number of days after which a review file expires, counted from the time it is written or replaced. Review files are cases, summaries, notices and your own responses. The default is about 7 years. You can set another number, up to 9999. Set it at least 8 days longer than the time to respond to a case (ask Anthropic for it): a file expires even if its review is not complete. A new number also applies to the files already in the bucket, so a lower number can expire older files and remove earlier versions. Every object whose name starts with review- expires; a summary expires after transcripts_expiry_days if that is shorter. An expired, replaced or deleted file stays as a noncurrent version for the same number of days again (at most 3 for a summary), so you can read a case's earlier versions. To remove a file at once, delete all its versions."
        validation {
          condition     = var.review_expiry_days >= 1 && var.review_expiry_days <= 9999 && floor(var.review_expiry_days) == var.review_expiry_days
          error_message = "review_expiry_days must be a whole number of days from 1 to 9999."
        }
      }

      data "aws_caller_identity" "current" {}
      data "aws_partition" "current" {}
      data "aws_region" "current" {}

      locals {
        anthropic_account_id          = "804820989669"
        anthropic_aws_organization_id = "o-xxxxxxxxxx"

        template_version = "2"

        account_id = data.aws_caller_identity.current.account_id
        partition  = data.aws_partition.current.partition

        region     = aws_s3_bucket.retention.region
        url_suffix = data.aws_partition.current.dns_suffix

        provider_region = split(".", data.aws_region.current.endpoint)[1]

        bucket_arn  = "arn:${local.partition}:s3:::${var.bucket_name}"
        external_id = var.user_profile_id == "" ? "anthropic-efs:${var.organization_id}" : "anthropic-efs:${var.organization_id}:${var.user_profile_id}"
        # Menjadikan nama peran milik bucket ini sendiri. Jangan ubah baris ini.
        role_digest = substr(sha256("${local.external_id}/${var.bucket_name}"), 0, 20)

        anthropic_root  = "arn:aws:iam::${local.anthropic_account_id}:root"
        anthropic_role  = "arn:aws:iam::${local.anthropic_account_id}:role"
        storage_callers = "arn:aws:iam::${local.anthropic_account_id}:role/anthropic-storage-broker-*"
        review_callers  = "arn:aws:iam::${local.anthropic_account_id}:role/anthropic-review-broker-*"

        pathed_roles = "arn:aws:iam::${local.anthropic_account_id}:role/*/*"

        s3_via_service   = "s3.${local.region}.${local.url_suffix}"
        inventory_fields = ["Size", "LastModifiedDate", "ETag", "StorageClass", "IsMultipartUploaded", "EncryptionStatus"]

        roles = {
          "ingest" = {
            description       = "Anthropic writes retained data under slab/ and media/ through this role."
            source_identities = ["anthropic-efs-ingest"]
          }
          "read" = {
            description       = "Anthropic reads under slab/, media/ and slab-manifest/ through this role, and lists those three prefixes."
            source_identities = ["anthropic-efs-read"]
          }
          "maintenance" = {
            description       = "Anthropic's maintenance reads, writes and soft-deletes objects under slab/, media/ and slab-manifest/ through this role, and reads the bucket's inventory reports under inventory/; it never removes an object version."
            source_identities = ["anthropic-efs-maint-manifest", "anthropic-efs-maint-rewrite", "anthropic-efs-maint-reclaim", "anthropic-efs-maint-backstop"]
          }
          "media-erasure" = {
            description       = "Anthropic's media purge lists media/ and permanently deletes object versions under it through this role, and nothing else."
            source_identities = ["anthropic-efs-purge"]
          }
          "verify" = {
            description       = "Anthropic's verifier writes, reads and deletes test objects under verify/ through this role, reads the bucket configuration, and may read the inventory report manifests under inventory/."
            source_identities = ["anthropic-efs-verify"]
          }
        }

        transcripts_and_review_roles = {
          "transcripts" = {
            description       = "Anthropic writes transcripts under transcripts/ through this role, and lists and permanently deletes them there; it cannot read one."
            source_identities = ["anthropic-efs-transcripts", "anthropic-efs-transcripts-removal", "anthropic-efs-transcripts-check"]
            caller_pattern    = local.storage_callers
            removal_identity  = "anthropic-efs-transcripts-removal"
            removal_callers   = ["${local.anthropic_role}/anthropic-storage-broker-transcripts"]
          }
          # Satu peran menulis kasus dan membaca respons Anda. Anthropic menyebut pekerjaan setiap
          # sesi dalam source identity-nya, yang dicatat CloudTrail. Hanya
          # identity anthropic-efs-review-removal yang dapat menghapus, dan satu-satunya tindakan S3-nya
          # adalah mencantumkan versi dan menghapus. Masing-masing dari dua identity lainnya memegang
          # semua izin lain dari peran tersebut.
          "review" = {
            description       = "Anthropic writes, reads and lists review cases, writes summaries and notices, and reads and lists your responses through this role. A session with source identity anthropic-efs-review-removal can only list and permanently delete review cases, summaries and notices. This role cannot read a transcript, or write, change or delete your responses."
            source_identities = ["anthropic-efs-review-cases", "anthropic-efs-review-responses", "anthropic-efs-review-removal"]
            caller_pattern    = local.review_callers
            removal_identity  = "anthropic-efs-review-removal"
            removal_callers   = ["${local.anthropic_role}/anthropic-review-broker-cases", "${local.anthropic_role}/anthropic-review-broker-aws"]
          }
        }

        bucket_configuration_reads = [
          "s3:GetBucketLocation",
          "s3:GetBucketVersioning",
          "s3:GetLifecycleConfiguration",
          "s3:GetEncryptionConfiguration",
          "s3:GetBucketPublicAccessBlock",
          "s3:GetBucketOwnershipControls",
          "s3:GetBucketObjectLockConfiguration",
          "s3:GetBucketRequestPayment",
          "s3:GetReplicationConfiguration",
          "s3:GetMetricsConfiguration",
          "s3:GetInventoryConfiguration",
          "s3:GetBucketPolicy",
        ]
      }

      # Kunci KMS yang mengenkripsi bucket.
      resource "aws_kms_key" "retention" {
        depends_on = [aws_s3_bucket.retention]

        description              = "Encryption key for the bucket ${var.bucket_name}"
        is_enabled               = true
        enable_key_rotation      = true
        customer_master_key_spec = "SYMMETRIC_DEFAULT"
        key_usage                = "ENCRYPT_DECRYPT"
        deletion_window_in_days  = 30

        policy = jsonencode({
          Version = "2012-10-17"
          Statement = [
            {
              Sid       = "AccountRootAdministersTheKey"
              Effect    = "Allow"
              Principal = { AWS = "arn:${local.partition}:iam::${local.account_id}:root" }
              Action    = "kms:*"
              Resource  = "*"
            },
            {
              Sid       = "S3InventoryEncryptsReportsWithTheKey"
              Effect    = "Allow"
              Principal = { Service = "s3.amazonaws.com" }
              Action    = "kms:GenerateDataKey"
              Resource  = "*"
              Condition = {
                StringEquals = { "aws:SourceAccount" = local.account_id }
                ArnLike      = { "aws:SourceArn" = local.bucket_arn }
              }
            },
          ]
        })

        lifecycle {
          prevent_destroy = true
        }
      }

      # Bucket.
      resource "aws_s3_bucket" "retention" {
        bucket              = var.bucket_name
        force_destroy       = false
        object_lock_enabled = false
        tags                = { "anthropic-efs-template-version" = local.template_version }

        lifecycle {
          prevent_destroy = true

          precondition {
            condition     = data.aws_partition.current.partition == "aws"
            error_message = "Your AWS region is in AWS GovCloud (US), China or another separate part of AWS. This file works only in the standard AWS regions, because the Anthropic AWS account that its IAM roles trust exists only there. Nothing was changed. With credentials for a standard AWS account, run the command again with AWS_REGION set to the region you applied in before or, for a first apply, to the region in the Console's command. If you have no command from the Console, use AWS_REGION=us-east-1, which Anthropic recommends."
          }
          precondition {
            condition     = local.provider_region == var.region
            error_message = "Your AWS provider is set to the region ${local.provider_region}, but the region variable is ${var.region}. Nothing was changed. Set AWS_REGION and the region variable to the region you applied in before or, for a first apply, to the region in the Console's command. If you have no command from the Console, use us-east-1, which Anthropic recommends."
          }
        }
      }

      # Kepemilikan objek bucket.
      resource "aws_s3_bucket_ownership_controls" "retention" {
        bucket = aws_s3_bucket.retention.id
        rule {
          object_ownership = "BucketOwnerEnforced"
        }

        lifecycle {
          prevent_destroy = true
        }
      }

      # Pemblokiran akses publik bucket.
      resource "aws_s3_bucket_public_access_block" "retention" {
        bucket                  = aws_s3_bucket.retention.id
        block_public_acls       = true
        block_public_policy     = true
        ignore_public_acls      = true
        restrict_public_buckets = true

        depends_on = [aws_s3_bucket_ownership_controls.retention]

        lifecycle {
          prevent_destroy = true
        }
      }

      # Pembuatan versi bucket.
      resource "aws_s3_bucket_versioning" "retention" {
        bucket = aws_s3_bucket.retention.id
        versioning_configuration {
          status = "Enabled"
        }

        depends_on = [aws_s3_bucket_public_access_block.retention]

        lifecycle {
          prevent_destroy = true
        }
      }

      # Enkripsi default bucket.
      resource "aws_s3_bucket_server_side_encryption_configuration" "retention" {
        bucket = aws_s3_bucket.retention.id
        rule {
          bucket_key_enabled = true
          apply_server_side_encryption_by_default {
            sse_algorithm     = "aws:kms"
            kms_master_key_id = aws_kms_key.retention.arn
          }
        }

        depends_on = [aws_s3_bucket_versioning.retention]

        lifecycle {
          prevent_destroy = true
        }
      }

      # Aturan siklus hidup bucket. Pertahankan seperti yang tertulis: bucket yang tidak memiliki salah satu
      # aturan wajib, atau menambahkan aturan kedaluwarsa, gagal pada "Test setup" atau pemeriksaan berikutnya.
      resource "aws_s3_bucket_lifecycle_configuration" "retention" {
        bucket = aws_s3_bucket.retention.id

        rule {
          id     = "anthropic-slab-noncurrent-expiry"
          status = "Enabled"
          filter {
            prefix = "slab/"
          }
          noncurrent_version_expiration {
            noncurrent_days = 3
          }
        }

        rule {
          id     = "anthropic-media-noncurrent-expiry"
          status = "Enabled"
          filter {
            prefix = "media/"
          }
          noncurrent_version_expiration {
            noncurrent_days = 3
          }
        }

        rule {
          id     = "anthropic-abort-incomplete-multipart"
          status = "Enabled"
          filter {}
          abort_incomplete_multipart_upload {
            days_after_initiation = 7
          }
        }

        rule {
          id     = "anthropic-inventory-report-expiry"
          status = "Enabled"
          filter {
            prefix = "inventory/"
          }
          expiration {
            days = 14
          }
          noncurrent_version_expiration {
            noncurrent_days = 3
          }
        }

        rule {
          id     = "anthropic-safeguards-slab-noncurrent-expiry"
          status = "Enabled"
          filter {
            prefix = "safeguards-data/slab/"
          }
          noncurrent_version_expiration {
            noncurrent_days = 3
          }
        }

        rule {
          id     = "anthropic-safeguards-media-noncurrent-expiry"
          status = "Enabled"
          filter {
            prefix = "safeguards-data/media/"
          }
          noncurrent_version_expiration {
            noncurrent_days = 3
          }
        }

        rule {
          id     = "anthropic-safeguards-inventory-report-expiry"
          status = "Enabled"
          filter {
            prefix = "safeguards-data/inventory/"
          }
          expiration {
            days = 14
          }
          noncurrent_version_expiration {
            noncurrent_days = 3
          }
        }

        rule {
          id     = "anthropic-expire-delete-markers"
          status = "Enabled"
          filter {}
          expiration {
            expired_object_delete_marker = true
          }
        }

        rule {
          id     = "anthropic-efs-transcripts-expiry"
          status = "Enabled"
          filter {
            prefix = "transcripts/"
          }
          expiration {
            days = var.transcripts_expiry_days
          }
          noncurrent_version_expiration {
            noncurrent_days = 3
          }
        }

        rule {
          id     = "anthropic-efs-review-expiry"
          status = "Enabled"
          filter {
            prefix = "review-"
          }
          expiration {
            days = var.review_expiry_days
          }
          noncurrent_version_expiration {
            noncurrent_days = var.review_expiry_days
          }
        }

        rule {
          id     = "anthropic-efs-review-summaries-expiry"
          status = "Enabled"
          filter {
            prefix = "review-summaries/"
          }
          expiration {
            days = var.transcripts_expiry_days
          }
          noncurrent_version_expiration {
            noncurrent_days = 3
          }
        }

        depends_on = [aws_s3_bucket_server_side_encryption_configuration.retention]

        lifecycle {
          prevent_destroy = true
        }
      }

      # S3 Inventory untuk slab/.
      resource "aws_s3_bucket_inventory" "slab" {
        bucket                   = aws_s3_bucket.retention.id
        name                     = "anthropic-slab"
        enabled                  = true
        included_object_versions = "All"
        optional_fields          = local.inventory_fields
        schedule {
          frequency = "Daily"
        }
        filter {
          prefix = "slab/"
        }
        destination {
          bucket {
            account_id = local.account_id
            bucket_arn = local.bucket_arn
            format     = "Parquet"
            prefix     = "inventory"
          }
        }

        depends_on = [aws_s3_bucket_lifecycle_configuration.retention]

        lifecycle {
          prevent_destroy = true
        }
      }

      # S3 Inventory untuk media/.
      resource "aws_s3_bucket_inventory" "media" {
        bucket                   = aws_s3_bucket.retention.id
        name                     = "anthropic-media"
        enabled                  = true
        included_object_versions = "All"
        optional_fields          = local.inventory_fields
        schedule {
          frequency = "Daily"
        }
        filter {
          prefix = "media/"
        }
        destination {
          bucket {
            account_id = local.account_id
            bucket_arn = local.bucket_arn
            format     = "Parquet"
            prefix     = "inventory"
          }
        }

        depends_on = [aws_s3_bucket_inventory.slab]

        lifecycle {
          prevent_destroy = true
        }
      }

      # S3 Inventory untuk safeguards-data/slab/.
      resource "aws_s3_bucket_inventory" "safeguards_slab" {
        bucket                   = aws_s3_bucket.retention.id
        name                     = "anthropic-safeguards-slab"
        enabled                  = true
        included_object_versions = "All"
        optional_fields          = local.inventory_fields
        schedule {
          frequency = "Daily"
        }
        filter {
          prefix = "safeguards-data/slab/"
        }
        destination {
          bucket {
            account_id = local.account_id
            bucket_arn = local.bucket_arn
            format     = "Parquet"
            prefix     = "safeguards-data/inventory"
          }
        }

        depends_on = [aws_s3_bucket_inventory.media]

        lifecycle {
          prevent_destroy = true
        }
      }

      # S3 Inventory untuk safeguards-data/media/.
      resource "aws_s3_bucket_inventory" "safeguards_media" {
        bucket                   = aws_s3_bucket.retention.id
        name                     = "anthropic-safeguards-media"
        enabled                  = true
        included_object_versions = "All"
        optional_fields          = local.inventory_fields
        schedule {
          frequency = "Daily"
        }
        filter {
          prefix = "safeguards-data/media/"
        }
        destination {
          bucket {
            account_id = local.account_id
            bucket_arn = local.bucket_arn
            format     = "Parquet"
            prefix     = "safeguards-data/inventory"
          }
        }

        depends_on = [aws_s3_bucket_inventory.safeguards_slab]

        lifecycle {
          prevent_destroy = true
        }
      }

      # Tidak membuat apa pun di AWS. Menyimpan id dari apply pertama di state Terraform,
      # untuk pemeriksaan di akhir kebijakan bucket.
      resource "terraform_data" "first_external_id" {
        depends_on = [aws_s3_bucket.retention]

        input = local.external_id
        lifecycle {
          ignore_changes = [input]
        }
      }

      # Kebijakan bucket. Selama NobodyHardDeletesSlabVersions ada, tidak ada permintaan yang dapat
      # menghapus permanen versi di bawah slab/ atau safeguards-data/slab/;
      # aturan siklus hidup tetap menghapus versi. Untuk mengosongkan bucket, hapus
      # pernyataan tersebut terlebih dahulu.
      resource "aws_s3_bucket_policy" "retention" {
        bucket = aws_s3_bucket.retention.id
        policy = jsonencode({
          Version = "2012-10-17"
          Statement = [
            {
              Sid       = "NobodyHardDeletesSlabVersions"
              Effect    = "Deny"
              Principal = "*"
              Action    = "s3:DeleteObjectVersion"
              Resource  = ["${local.bucket_arn}/slab/*", "${local.bucket_arn}/safeguards-data/slab/*"]
            },
            # Dua pernyataan berikut menolak peran IAM bernama anthropic-efs-*, kecuali peran
            # di akun AWS ini yang tidak memiliki path dan cocok dengan pola di bawah ArnNotLike.
            {
              Sid       = "OnlyThisStacksAnthropicRoles"
              Effect    = "Deny"
              Principal = "*"
              Action    = "s3:*"
              Resource  = [local.bucket_arn, "${local.bucket_arn}/*"]
              Condition = {
                ArnLike    = { "aws:PrincipalArn" = "arn:${local.partition}:iam::*:role/anthropic-efs-*" }
                ArnNotLike = { "aws:PrincipalArn" = "arn:${local.partition}:iam::${local.account_id}:role/anthropic-efs-${local.role_digest}-*" }
              }
            },
            {
              Sid       = "NoAnthropicRoleUnderAPath"
              Effect    = "Deny"
              Principal = "*"
              Action    = "s3:*"
              Resource  = [local.bucket_arn, "${local.bucket_arn}/*"]
              Condition = {
                ArnLike = { "aws:PrincipalArn" = "arn:${local.partition}:iam::*:role/*/anthropic-efs-*" }
              }
            },
            {
              Sid       = "RequireTls"
              Effect    = "Deny"
              Principal = "*"
              Action    = "s3:*"
              Resource  = [local.bucket_arn, "${local.bucket_arn}/*"]
              Condition = {
                Bool = { "aws:SecureTransport" = "false" }
              }
            },
            {
              Sid       = "S3DeliversInventoryReports"
              Effect    = "Allow"
              Principal = { Service = "s3.amazonaws.com" }
              Action    = "s3:PutObject"
              Resource  = ["${local.bucket_arn}/inventory/*", "${local.bucket_arn}/safeguards-data/inventory/*"]
              Condition = {
                StringEquals = {
                  "aws:SourceAccount" = local.account_id
                  "s3:x-amz-acl"      = "bucket-owner-full-control"
                }
                ArnLike = { "aws:SourceArn" = local.bucket_arn }
              }
            },
          ]
        })

        depends_on = [aws_s3_bucket_inventory.safeguards_media]

        lifecycle {
          prevent_destroy = true

          precondition {
            condition     = terraform_data.first_external_id.output == local.external_id
            error_message = "organization_id or user_profile_id is not what this directory keeps from an earlier apply, so this apply would change the names of the roles and cut off Anthropic's access. Nothing was changed. The kept value is ${terraform_data.first_external_id.output} (the organization id follows the first colon, and the user profile ID, if any, follows the second). If that value is right, run the command again with those ids, and leave user_profile_id out if the value has no second colon. To change the value on purpose, pass the new values with -var and add \"-replace=terraform_data.first_external_id\" to the command."
          }
        }
      }

      # Lima peran untuk data yang disimpan.
      resource "aws_iam_role" "anthropic" {
        for_each   = local.roles
        depends_on = [aws_s3_bucket_policy.retention]

        name        = "anthropic-efs-${local.role_digest}-${each.key}"
        description = each.value.description
        assume_role_policy = jsonencode({
          Version = "2012-10-17"
          Statement = [
            {
              Sid       = "AnthropicRolesAssumeWithExternalIdAndPurpose"
              Effect    = "Allow"
              Principal = { AWS = local.anthropic_root }
              Action    = "sts:AssumeRole"
              Condition = {
                StringEquals = {
                  "aws:PrincipalOrgID" = local.anthropic_aws_organization_id
                  "sts:ExternalId"     = local.external_id
                  "sts:SourceIdentity" = each.value.source_identities
                }
                ArnLike = {
                  "aws:PrincipalArn" = local.storage_callers
                }
              }
            },
            {
              Sid       = "AnthropicRolesNameTheirPurpose"
              Effect    = "Allow"
              Principal = { AWS = local.anthropic_root }
              Action    = "sts:SetSourceIdentity"
              Condition = {
                StringEquals = {
                  "aws:PrincipalOrgID" = local.anthropic_aws_organization_id
                  "sts:SourceIdentity" = each.value.source_identities
                }
                ArnLike = {
                  "aws:PrincipalArn" = local.storage_callers
                }
              }
            },
          ]
        })
      }

      # Kebijakan peran untuk penulisan.
      resource "aws_iam_role_policy" "ingest" {
        name = "anthropic-ingest"
        role = aws_iam_role.anthropic["ingest"].id
        policy = jsonencode({
          Version = "2012-10-17"
          Statement = [
            {
              Sid      = "WriteSlabAndMedia"
              Effect   = "Allow"
              Action   = ["s3:PutObject", "s3:AbortMultipartUpload", "s3:ListMultipartUploadParts"]
              Resource = ["${local.bucket_arn}/slab/*", "${local.bucket_arn}/safeguards-data/slab/*", "${local.bucket_arn}/media/*", "${local.bucket_arn}/safeguards-data/media/*"]
            },
            {
              Sid       = "EncryptThroughS3"
              Effect    = "Allow"
              Action    = ["kms:GenerateDataKey", "kms:Decrypt"]
              Resource  = aws_kms_key.retention.arn
              Condition = { StringEquals = { "kms:ViaService" = local.s3_via_service } }
            },
          ]
        })
      }

      # Kebijakan peran untuk pembacaan.
      resource "aws_iam_role_policy" "read" {
        name = "anthropic-read"
        role = aws_iam_role.anthropic["read"].id
        policy = jsonencode({
          Version = "2012-10-17"
          Statement = [
            {
              Sid    = "ReadRetentionPrefixes"
              Effect = "Allow"
              Action = ["s3:GetObject", "s3:GetObjectVersion"]
              Resource = [
                "${local.bucket_arn}/slab/*",
                "${local.bucket_arn}/safeguards-data/slab/*",
                "${local.bucket_arn}/media/*",
                "${local.bucket_arn}/safeguards-data/media/*",
                "${local.bucket_arn}/slab-manifest/*",
                "${local.bucket_arn}/safeguards-data/slab-manifest/*",
              ]
            },
            {
              Sid       = "ListRetentionPrefixes"
              Effect    = "Allow"
              Action    = ["s3:ListBucket", "s3:ListBucketVersions"]
              Resource  = local.bucket_arn
              Condition = { StringLike = { "s3:prefix" = ["slab/*", "safeguards-data/slab/*", "media/*", "safeguards-data/media/*", "slab-manifest/*", "safeguards-data/slab-manifest/*"] } }
            },
            {
              Sid       = "DecryptThroughS3"
              Effect    = "Allow"
              Action    = ["kms:Decrypt"]
              Resource  = aws_kms_key.retention.arn
              Condition = { StringEquals = { "kms:ViaService" = local.s3_via_service } }
            },
          ]
        })
      }

      # Kebijakan peran untuk pemeliharaan.
      resource "aws_iam_role_policy" "maintenance" {
        name = "anthropic-maintenance"
        role = aws_iam_role.anthropic["maintenance"].id
        policy = jsonencode({
          Version = "2012-10-17"
          Statement = [
            {
              Sid    = "ReadWriteSoftDeleteRetentionPrefixes"
              Effect = "Allow"
              Action = [
                "s3:GetObject",
                "s3:GetObjectVersion",
                "s3:PutObject",
                "s3:DeleteObject",
                "s3:AbortMultipartUpload",
                "s3:ListMultipartUploadParts",
              ]
              Resource = [
                "${local.bucket_arn}/slab/*",
                "${local.bucket_arn}/safeguards-data/slab/*",
                "${local.bucket_arn}/media/*",
                "${local.bucket_arn}/safeguards-data/media/*",
                "${local.bucket_arn}/slab-manifest/*",
                "${local.bucket_arn}/safeguards-data/slab-manifest/*",
              ]
            },
            {
              Sid      = "ReadInventoryReports"
              Effect   = "Allow"
              Action   = "s3:GetObject"
              Resource = ["${local.bucket_arn}/inventory/*", "${local.bucket_arn}/safeguards-data/inventory/*"]
            },
            {
              Sid       = "ListRetentionPrefixes"
              Effect    = "Allow"
              Action    = "s3:ListBucket"
              Resource  = local.bucket_arn
              Condition = { StringLike = { "s3:prefix" = ["slab/*", "safeguards-data/slab/*", "media/*", "safeguards-data/media/*", "slab-manifest/*", "safeguards-data/slab-manifest/*", "inventory/*", "safeguards-data/inventory/*"] } }
            },
            {
              Sid      = "ReadBucketConfiguration"
              Effect   = "Allow"
              Action   = local.bucket_configuration_reads
              Resource = local.bucket_arn
            },
            # Saat file ini ditulis, Anthropic tidak melakukan panggilan ini. Izin ini
            # diberikan agar penggunaan berikutnya tidak memerlukan pembaruan.
            {
              Sid      = "ListUnfinishedMultipartUploads"
              Effect   = "Allow"
              Action   = "s3:ListBucketMultipartUploads"
              Resource = local.bucket_arn
            },
            {
              Sid       = "EncryptAndDecryptThroughS3"
              Effect    = "Allow"
              Action    = ["kms:GenerateDataKey", "kms:Decrypt"]
              Resource  = aws_kms_key.retention.arn
              Condition = { StringEquals = { "kms:ViaService" = local.s3_via_service } }
            },
          ]
        })
      }

      # Kebijakan peran untuk menghapus media.
      resource "aws_iam_role_policy" "media_erasure" {
        name = "anthropic-media-erasure"
        role = aws_iam_role.anthropic["media-erasure"].id
        policy = jsonencode({
          Version = "2012-10-17"
          Statement = [
            {
              Sid       = "ListMediaVersions"
              Effect    = "Allow"
              Action    = "s3:ListBucketVersions"
              Resource  = local.bucket_arn
              Condition = { StringLike = { "s3:prefix" = ["media/*", "safeguards-data/media/*"] } }
            },
            {
              Sid      = "HardDeleteMediaVersions"
              Effect   = "Allow"
              Action   = "s3:DeleteObjectVersion"
              Resource = ["${local.bucket_arn}/media/*", "${local.bucket_arn}/safeguards-data/media/*"]
            },
          ]
        })
      }

      # Kebijakan peran untuk "Test setup" dan pemeriksaan berikutnya.
      resource "aws_iam_role_policy" "verify" {
        name = "anthropic-verify"
        role = aws_iam_role.anthropic["verify"].id
        policy = jsonencode({
          Version = "2012-10-17"
          Statement = [
            {
              Sid    = "ProbeUnderVerifyPrefix"
              Effect = "Allow"
              Action = [
                "s3:PutObject",
                "s3:GetObject",
                "s3:GetObjectVersion",
                "s3:DeleteObject",
                "s3:DeleteObjectVersion",
              ]
              Resource = ["${local.bucket_arn}/verify/*", "${local.bucket_arn}/safeguards-data/verify/*"]
            },
            {
              Sid       = "ListVerifyVersions"
              Effect    = "Allow"
              Action    = "s3:ListBucketVersions"
              Resource  = local.bucket_arn
              Condition = { StringLike = { "s3:prefix" = ["verify/*", "safeguards-data/verify/*"] } }
            },
            # Saat file ini ditulis, Anthropic tidak melakukan panggilan ini. Izin ini
            # diberikan agar penggunaan berikutnya tidak memerlukan pembaruan.
            {
              Sid    = "ReadInventoryManifests"
              Effect = "Allow"
              Action = "s3:GetObject"
              Resource = [
                "${local.bucket_arn}/inventory/*/manifest.json",
                "${local.bucket_arn}/safeguards-data/inventory/*/manifest.json",
                "${local.bucket_arn}/inventory/*/manifest.checksum",
                "${local.bucket_arn}/safeguards-data/inventory/*/manifest.checksum",
              ]
            },
            # Saat file ini ditulis, Anthropic tidak melakukan panggilan ini. Izin ini
            # diberikan agar penggunaan berikutnya tidak memerlukan pembaruan.
            {
              Sid       = "ListInventoryReports"
              Effect    = "Allow"
              Action    = "s3:ListBucket"
              Resource  = local.bucket_arn
              Condition = { StringLike = { "s3:prefix" = ["inventory/*", "safeguards-data/inventory/*"] } }
            },
            {
              Sid      = "ReadBucketConfiguration"
              Effect   = "Allow"
              Action   = local.bucket_configuration_reads
              Resource = local.bucket_arn
            },
            # Saat file ini ditulis, Anthropic tidak melakukan panggilan ini. Izin ini
            # diberikan agar penggunaan berikutnya tidak memerlukan pembaruan.
            {
              Sid      = "ReadBucketTags"
              Effect   = "Allow"
              Action   = "s3:GetBucketTagging"
              Resource = local.bucket_arn
            },
            # Saat file ini ditulis, Anthropic tidak melakukan panggilan ini. Izin ini
            # diberikan agar penggunaan berikutnya tidak memerlukan pembaruan.
            {
              Sid      = "ReadIntelligentTieringConfiguration"
              Effect   = "Allow"
              Action   = "s3:GetIntelligentTieringConfiguration"
              Resource = local.bucket_arn
            },
            {
              Sid       = "EncryptAndDecryptThroughS3"
              Effect    = "Allow"
              Action    = ["kms:GenerateDataKey", "kms:Decrypt"]
              Resource  = aws_kms_key.retention.arn
              Condition = { StringEquals = { "kms:ViaService" = local.s3_via_service } }
            },
            # Saat file ini ditulis, Anthropic tidak melakukan panggilan ini. Izin ini
            # diberikan agar penggunaan berikutnya tidak memerlukan pembaruan.
            {
              Sid      = "DescribeBucketKey"
              Effect   = "Allow"
              Action   = "kms:DescribeKey"
              Resource = aws_kms_key.retention.arn
            },
          ]
        })
      }

      # Peran transkrip dan peninjauan. Destroy pada lima peran lainnya juga menghapusnya.
      resource "aws_iam_role" "transcripts_and_review" {
        for_each   = local.transcripts_and_review_roles
        depends_on = [aws_s3_bucket_policy.retention, aws_iam_role.anthropic]

        name        = "anthropic-efs-${local.role_digest}-${each.key}"
        description = each.value.description
        assume_role_policy = jsonencode({
          Version = "2012-10-17"
          Statement = [
            {
              Sid       = "AnthropicRolesAssumeWithExternalIdAndPurpose"
              Effect    = "Allow"
              Principal = { AWS = local.anthropic_root }
              Action    = "sts:AssumeRole"
              Condition = {
                StringEquals = {
                  "aws:PrincipalOrgID" = local.anthropic_aws_organization_id
                  "sts:ExternalId"     = local.external_id
                  "sts:SourceIdentity" = each.value.source_identities
                }
                ArnLike = {
                  "aws:PrincipalArn" = each.value.caller_pattern
                }
                ArnNotLike = {
                  "aws:PrincipalArn" = local.pathed_roles
                }
              }
            },
            {
              Sid       = "AnthropicRolesNameTheirPurpose"
              Effect    = "Allow"
              Principal = { AWS = local.anthropic_root }
              Action    = "sts:SetSourceIdentity"
              Condition = {
                StringEquals = {
                  "aws:PrincipalOrgID" = local.anthropic_aws_organization_id
                  "sts:SourceIdentity" = each.value.source_identities
                }
                ArnLike = {
                  "aws:PrincipalArn" = each.value.caller_pattern
                }
                ArnNotLike = {
                  "aws:PrincipalArn" = local.pathed_roles
                }
              }
            },
            {
              Sid       = "OnlyNamedRolesMayRemove"
              Effect    = "Deny"
              Principal = { AWS = "*" }
              Action    = "sts:AssumeRole"
              Condition = {
                ArnNotEquals = {
                  "aws:PrincipalArn" = each.value.removal_callers
                }
                StringEquals = {
                  "sts:SourceIdentity" = each.value.removal_identity
                }
              }
            },
          ]
        })
      }

      # Kebijakan peran untuk transkrip. Penulisan harus meminta SSE-KMS, menyebut kunci
      # bucket ini dengan ARN lengkapnya, dan menyertakan If-None-Match, sehingga S3 menolak penulisan
      # ke nama yang sudah dipakai.
      resource "aws_iam_role_policy" "transcripts" {
        name = "anthropic-efs-transcripts-${var.bucket_name}"
        role = aws_iam_role.transcripts_and_review["transcripts"].id
        policy = jsonencode({
          Version = "2012-10-17"
          Statement = [
            {
              Sid      = "TranscriptsWritesNamingTheKey"
              Effect   = "Allow"
              Action   = "s3:PutObject"
              Resource = "${local.bucket_arn}/transcripts/*"
              Condition = {
                StringEquals = {
                  "aws:SourceIdentity"                             = "anthropic-efs-transcripts"
                  "s3:x-amz-server-side-encryption"                = "aws:kms"
                  "s3:x-amz-server-side-encryption-aws-kms-key-id" = aws_kms_key.retention.arn
                }
                Null = { "s3:if-none-match" = "false" }
              }
            },
            {
              Sid      = "TranscriptsRemovalListsVersions"
              Effect   = "Allow"
              Action   = "s3:ListBucketVersions"
              Resource = local.bucket_arn
              Condition = {
                StringEquals = { "aws:SourceIdentity" = "anthropic-efs-transcripts-removal" }
                StringLike   = { "s3:prefix" = "transcripts/*" }
              }
            },
            {
              Sid       = "TranscriptsRemovalDeletesVersions"
              Effect    = "Allow"
              Action    = "s3:DeleteObjectVersion"
              Resource  = "${local.bucket_arn}/transcripts/*"
              Condition = { StringEquals = { "aws:SourceIdentity" = "anthropic-efs-transcripts-removal" } }
            },
            {
              Sid      = "SetupCheckWritesItsProbe"
              Effect   = "Allow"
              Action   = "s3:PutObject"
              Resource = "${local.bucket_arn}/transcripts/test-setup/*"
              Condition = {
                StringEquals = {
                  "aws:SourceIdentity"                             = "anthropic-efs-transcripts-check"
                  "s3:x-amz-server-side-encryption"                = "aws:kms"
                  "s3:x-amz-server-side-encryption-aws-kms-key-id" = aws_kms_key.retention.arn
                }
                Null = { "s3:if-none-match" = "false" }
              }
            },
            {
              Sid      = "SetupCheckListsItsProbe"
              Effect   = "Allow"
              Action   = "s3:ListBucketVersions"
              Resource = local.bucket_arn
              Condition = {
                StringEquals = { "aws:SourceIdentity" = "anthropic-efs-transcripts-check" }
                StringLike   = { "s3:prefix" = "transcripts/test-setup/*" }
              }
            },
            {
              Sid       = "SetupCheckRemovesItsProbe"
              Effect    = "Allow"
              Action    = ["s3:DeleteObject", "s3:DeleteObjectVersion"]
              Resource  = "${local.bucket_arn}/transcripts/test-setup/*"
              Condition = { StringEquals = { "aws:SourceIdentity" = "anthropic-efs-transcripts-check" } }
            },
            {
              Sid       = "EncryptAndDecryptThroughS3"
              Effect    = "Allow"
              Action    = ["kms:GenerateDataKey", "kms:Decrypt"]
              Resource  = aws_kms_key.retention.arn
              Condition = { StringEquals = { "kms:ViaService" = local.s3_via_service } }
            },
          ]
        })
      }

      # Kebijakan peran untuk file peninjauan.
      resource "aws_iam_role_policy" "review" {
        name = "anthropic-efs-review-${var.bucket_name}"
        role = aws_iam_role.transcripts_and_review["review"].id
        policy = jsonencode({
          Version = "2012-10-17"
          Statement = [
            {
              Sid      = "ReviewWritesCasesNamingTheKey"
              Effect   = "Allow"
              Action   = "s3:PutObject"
              Resource = "${local.bucket_arn}/review-cases/*"
              Condition = {
                StringEquals = {
                  "s3:x-amz-server-side-encryption"                = "aws:kms"
                  "s3:x-amz-server-side-encryption-aws-kms-key-id" = aws_kms_key.retention.arn
                }
                StringNotEquals = { "aws:SourceIdentity" = "anthropic-efs-review-removal" }
              }
            },
            {
              Sid       = "ReviewReadsCasesAndResponses"
              Effect    = "Allow"
              Action    = "s3:GetObject"
              Resource  = ["${local.bucket_arn}/review-cases/*", "${local.bucket_arn}/review-responses/*"]
              Condition = { StringNotEquals = { "aws:SourceIdentity" = "anthropic-efs-review-removal" } }
            },
            {
              Sid      = "ReviewListsCasesAndResponses"
              Effect   = "Allow"
              Action   = "s3:ListBucket"
              Resource = local.bucket_arn
              Condition = {
                StringLike      = { "s3:prefix" = ["review-cases/*", "review-responses/*"] }
                StringNotEquals = { "aws:SourceIdentity" = "anthropic-efs-review-removal" }
              }
            },
            {
              Sid      = "ReviewCreatesSummariesAndNotices"
              Effect   = "Allow"
              Action   = "s3:PutObject"
              Resource = ["${local.bucket_arn}/review-summaries/*", "${local.bucket_arn}/review-notices/*"]
              Condition = {
                StringEquals = {
                  "s3:x-amz-server-side-encryption"                = "aws:kms"
                  "s3:x-amz-server-side-encryption-aws-kms-key-id" = aws_kms_key.retention.arn
                }
                Null            = { "s3:if-none-match" = "false" }
                StringNotEquals = { "aws:SourceIdentity" = "anthropic-efs-review-removal" }
              }
            },
            {
              Sid      = "ReviewRemovalListsVersions"
              Effect   = "Allow"
              Action   = "s3:ListBucketVersions"
              Resource = local.bucket_arn
              Condition = {
                StringEquals = { "aws:SourceIdentity" = "anthropic-efs-review-removal" }
                StringLike   = { "s3:prefix" = ["review-cases/*", "review-summaries/*", "review-notices/*"] }
              }
            },
            {
              Sid    = "ReviewRemovalDeletesVersions"
              Effect = "Allow"
              Action = "s3:DeleteObjectVersion"
              Resource = [
                "${local.bucket_arn}/review-cases/*",
                "${local.bucket_arn}/review-summaries/*",
                "${local.bucket_arn}/review-notices/*",
              ]
              Condition = { StringEquals = { "aws:SourceIdentity" = "anthropic-efs-review-removal" } }
            },
            {
              Sid       = "EncryptAndDecryptThroughS3"
              Effect    = "Allow"
              Action    = ["kms:GenerateDataKey", "kms:Decrypt"]
              Resource  = aws_kms_key.retention.arn
              Condition = { StringEquals = { "kms:ViaService" = local.s3_via_service } }
            },
          ]
        })
      }

      output "BucketName" {
        description = "The bucket."
        value       = aws_s3_bucket.retention.id
      }

      output "BucketRegion" {
        description = "The region of the bucket and key."
        value       = local.region
      }

      output "KeyArn" {
        description = "The KMS key that encrypts the bucket."
        value       = aws_kms_key.retention.arn
      }

      output "IngestRoleArn" {
        description = "The ingest role."
        value       = aws_iam_role.anthropic["ingest"].arn
      }

      output "ReadRoleArn" {
        description = "The read role."
        value       = aws_iam_role.anthropic["read"].arn
      }

      output "MaintenanceRoleArn" {
        description = "The maintenance role."
        value       = aws_iam_role.anthropic["maintenance"].arn
      }

      output "MediaErasureRoleArn" {
        description = "The media-erasure role."
        value       = aws_iam_role.anthropic["media-erasure"].arn
      }

      output "VerifyRoleArn" {
        description = "The verifier role."
        value       = aws_iam_role.anthropic["verify"].arn
      }

      output "TranscriptsRoleArn" {
        description = "The transcripts role."
        value       = aws_iam_role.transcripts_and_review["transcripts"].arn
      }

      output "ReviewRoleArn" {
        description = "The review role."
        value       = aws_iam_role.transcripts_and_review["review"].arn
      }

      output "TemplateVersion" {
        description = "The version of this file."
        value       = local.template_version
      }
      ```
    </File>
  </Tab>
</Tabs>

## Selengkapnya tentang bucket yang dipegang pelanggan

<CardGroup cols={2}>
  <Card title="Menggunakan bucket dan kunci yang dipegang pelanggan" icon="database" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket">
    Kapan cocok digunakan, dan apa yang dapat dilihat pelanggan Anda.
  </Card>

  <Card title="Menyiapkan bucket dan kunci yang dipegang pelanggan" icon="settings" href="https://platform.claude.com/docs/id/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up">
    Bucket, kunci, dan workspace yang ditautkan.
  </Card>
</CardGroup>
