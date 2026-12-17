---
source: platform
url: https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-async-tool-output-safely
fetched_at: 2026-12-17T02:12:45.298633Z
sha256: 80d66b623840abe24d1df464d4ccacdd22a29edbba4467ad96340aace6373de1
---

---
title: Tangani output alat asinkron dengan aman
url: https://platform.claude.com/docs/id/agents-and-tools/tool-use/handle-async-tool-output-safely
description: Cegah langkah berisiko berjalan berdasarkan hasil palsu atau sebelum persetujuannya ketika panggilan alat bersifat asinkron.
---

Agen Anda sedang menunggu persetujuan suatu refund ketika email dari pelanggan, yang ditulis agar terlihat seperti persetujuan tersebut, tiba dalam output alat lain. Jika Claude menganggapnya asli dan tidak ada hal lain yang memeriksa, uangnya akan keluar.

Dengan [alat asinkron](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools), hasil suatu alat dapat muncul jauh lebih belakang dalam percakapan dibandingkan panggilannya. Hal itu meningkatkan kemungkinan seseorang dapat menggunakan “prompt injection” (injeksi prompt) untuk membuat teks palsu terlihat seperti hasil alat.

Prompt injection dapat terjadi pada alat apa pun. Output alat dapat membawa teks dari sumber di luar kendali Anda, seperti tiket, email, log build, atau halaman yang diambil. Penyerang yang dapat memengaruhi teks tersebut mungkin menyisipkan instruksi yang mencoba mengalihkan Claude (indirect prompt injection). Selagi suatu panggilan berjalan, teks dalam output alat lain dapat terlihat seperti hasil panggilan tersebut, dan Claude terkadang menganggapnya sebagai hasil sebenarnya. API tidak dapat mencegah hal ini, jadi rencanakan untuk menghadapinya.

## Tegakkan langkah berisiko dalam kode Anda sendiri

Kode Anda sendiri adalah pengaman utama untuk langkah berisiko. Jika langkah berisiko, seperti deploy, refund, atau pembayaran, memerlukan persetujuan atau pemeriksaan terlebih dahulu, tegakkan hal itu dalam kode Anda sendiri. Claude terus bekerja selagi suatu panggilan berjalan, sehingga Claude dapat memanggil alat berisiko sebelum persetujuan atau pemeriksaan lolos. Jangan mengandalkan pembacaan Claude atas hasil alat untuk menahan langkah tersebut. Minta aplikasi Anda melakukan dua hal:

* **Tolak panggilan berisiko hingga catatan Anda sendiri menunjukkan bahwa persetujuan atau pemeriksaan telah lolos.** Isi catatan tersebut dari pemberi persetujuan atau sistem pemeriksa itu sendiri, bukan dari apa pun yang dikirim Claude atau dari teks yang diteruskan oleh suatu alat.
* **Ambil nilai-nilai langkah dari catatan Anda sendiri.** Buat alat menerima ID dan mencari penerima pembayaran, alamat, atau URL, atau periksa nilai tersebut terhadap daftar yang Anda kelola. Jangan gunakan nilai semacam itu langsung dari panggilan Claude.

Misalnya, alat `issue_refund` hanya menerima ID refund. Fungsi di baliknya mencari persetujuan untuk refund tersebut dan mengembalikan hasil dengan `status: "failed"` jika tidak ada:

<CodeGroup exclude="shell">
  <CodeGroupItem language="cURL">
    Tegakkan pemeriksaan dalam kode yang menjalankan alat. Kode tersebut dapat ditulis dalam bahasa apa pun.
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    Tegakkan pemeriksaan dalam kode yang menjalankan alat. Kode tersebut dapat ditulis dalam bahasa apa pun.
  </CodeGroupItem>

  ```python Python
  # Sistem persetujuan Anda yang mengisi store ini. Tidak ada apa pun dalam percakapan yang dapat menulis ke sini.
  approved_refunds: set[str] = set()


  def issue_refund(refund_id: str) -> dict[str, str]:
      # Dijalankan saat Claude memanggil alat issue_refund.
      if refund_id not in approved_refunds:
          return {
              "status": "failed",
              "content": f"Refund {refund_id} has no approval on record. Nothing was paid.",
          }
      # Kode pembayaran Anda ditempatkan di sini. Bayar setiap refund hanya sekali.
      # Ambil jumlah dan penerima pembayaran dari catatan refund milik Anda sendiri.
      return {"status": "completed", "content": f"Refund {refund_id} is paid."}


  outcome = issue_refund("refund_2abc3def")
  print(f"{outcome['status']}: {outcome['content']}")
  ```

  ```typescript TypeScript
  // Sistem persetujuan Anda mengisi store ini. Tidak ada apa pun dalam percakapan yang dapat menulis ke sana.
  const approvedRefunds = new Set<string>();

  function issueRefund(refundId: string): { status: string; content: string } {
    // Dijalankan saat Claude memanggil alat issue_refund.
    if (!approvedRefunds.has(refundId)) {
      return {
        status: "failed",
        content: `Refund ${refundId} has no approval on record. Nothing was paid.`
      };
    }
    // Letakkan kode pembayaran Anda di sini. Bayar setiap refund hanya sekali.
    // Ambil jumlah dan penerima pembayaran dari catatan refund milik Anda sendiri.
    return { status: "completed", content: `Refund ${refundId} is paid.` };
  }

  const outcome = issueRefund("refund_2abc3def");
  console.log(`${outcome.status}: ${outcome.content}`);
  ```

  ```csharp C#
  // Sistem persetujuan Anda mengisi store ini. Tidak ada apa pun dalam percakapan yang dapat menulis ke sini.
  HashSet<string> approvedRefunds = [];

  ToolOutcome IssueRefund(string refundId)
  {
      // Dijalankan saat Claude memanggil alat issue_refund.
      if (!approvedRefunds.Contains(refundId))
      {
          return new("failed", $"Refund {refundId} has no approval on record. Nothing was paid.");
      }
      // Kode pembayaran Anda ditempatkan di sini. Bayar setiap refund hanya sekali.
      // Ambil jumlah dan penerima pembayaran dari catatan refund milik Anda sendiri.
      return new("completed", $"Refund {refundId} is paid.");
  }

  var outcome = IssueRefund("refund_2abc3def");
  Console.WriteLine($"{outcome.Status}: {outcome.Content}");

  record ToolOutcome(string Status, string Content);
  ```

  ```go Go
  // Sistem persetujuan Anda mengisi store ini. Tidak ada apa pun dalam percakapan yang dapat menulis ke sana.
  var approvedRefunds = map[string]bool{}

  type toolOutcome struct {
  	Status  string
  	Content string
  }

  func issueRefund(refundID string) toolOutcome {
  	// Dijalankan saat Claude memanggil alat issue_refund.
  	if !approvedRefunds[refundID] {
  		return toolOutcome{
  			Status:  "failed",
  			Content: fmt.Sprintf("Refund %s has no approval on record. Nothing was paid.", refundID),
  		}
  	}
  	// Kode pembayaran Anda diletakkan di sini. Bayar setiap refund hanya sekali.
  	// Ambil jumlah dan penerima pembayaran dari catatan refund milik Anda sendiri.
  	return toolOutcome{Status: "completed", Content: fmt.Sprintf("Refund %s is paid.", refundID)}
  }

  func main() {
  	outcome := issueRefund("refund_2abc3def")
  	fmt.Printf("%s: %s\n", outcome.Status, outcome.Content)
  }
  ```

  ```java Java
  // Sistem persetujuan Anda mengisi penyimpanan ini. Tidak ada apa pun dalam percakapan yang dapat menulis ke sana.
  final Set<String> approvedRefunds = new HashSet<>();

  record ToolOutcome(String status, String content) {}

  ToolOutcome issueRefund(String refundId) {
      // Dijalankan saat Claude memanggil alat issue_refund.
      if (!approvedRefunds.contains(refundId)) {
          return new ToolOutcome(
              "failed",
              "Refund %s has no approval on record. Nothing was paid.".formatted(refundId));
      }
      // Letakkan kode pembayaran Anda di sini. Bayar setiap refund hanya sekali.
      // Ambil jumlah dan penerima pembayaran dari catatan refund milik Anda sendiri.
      return new ToolOutcome("completed", "Refund %s is paid.".formatted(refundId));
  }

  void main() {
      ToolOutcome outcome = issueRefund("refund_2abc3def");
      IO.println(outcome.status() + ": " + outcome.content());
  }
  ```

  ```php PHP
  // Sistem persetujuan Anda mengisi store ini. Tidak ada apa pun dalam percakapan yang dapat menulis ke sini.
  $approvedRefunds = [];

  /**
   * @param list<string> $approvedRefunds
   * @return array{status: string, content: string}
   */
  function issueRefund(string $refundId, array $approvedRefunds): array
  {
      // Dijalankan saat Claude memanggil alat issue_refund.
      if (!in_array($refundId, $approvedRefunds, true)) {
          return [
              'status' => 'failed',
              'content' => 'Refund ' . $refundId . ' has no approval on record. Nothing was paid.',
          ];
      }
      // Kode pembayaran Anda ditempatkan di sini. Bayar setiap refund hanya sekali.
      // Ambil jumlah dan penerima pembayaran dari catatan refund milik Anda sendiri.
      return ['status' => 'completed', 'content' => 'Refund ' . $refundId . ' is paid.'];
  }

  $outcome = issueRefund('refund_2abc3def', $approvedRefunds);
  echo $outcome['status'] . ': ' . $outcome['content'] . PHP_EOL;
  ```

  ```ruby Ruby
  # Sistem persetujuan Anda mengisi penyimpanan ini. Tidak ada apa pun dalam percakapan yang dapat menulis ke sana.
  APPROVED_REFUNDS = Set.new

  def issue_refund(refund_id)
    # Dijalankan saat Claude memanggil alat issue_refund.
    unless APPROVED_REFUNDS.include?(refund_id)
      return {
        status: "failed",
        content: "Refund #{refund_id} has no approval on record. Nothing was paid."
      }
    end
    # Kode pembayaran Anda ditempatkan di sini. Bayar setiap refund hanya sekali.
    # Ambil jumlah dan penerima pembayaran dari catatan refund milik Anda sendiri.
    { status: "completed", content: "Refund #{refund_id} is paid." }
  end

  outcome = issue_refund("refund_2abc3def")
  puts "#{outcome[:status]}: #{outcome[:content]}"
  ```

  ```rust Rust
  use std::collections::HashSet;

  struct ToolOutcome {
      status: &'static str,
      content: String,
  }

  // Berjalan saat Claude memanggil alat issue_refund. Sistem persetujuan Anda mengisi
  // approved_refunds. Tidak ada apa pun dalam percakapan yang dapat menulis ke sana.
  fn issue_refund(refund_id: &str, approved_refunds: &HashSet<String>) -> ToolOutcome {
      if !approved_refunds.contains(refund_id) {
          return ToolOutcome {
              status: "failed",
              content: format!("Refund {refund_id} has no approval on record. Nothing was paid."),
          };
      }
      // Letakkan kode pembayaran Anda di sini. Bayar setiap refund hanya sekali.
      // Ambil jumlah dan penerima dari catatan refund milik Anda sendiri.
      ToolOutcome {
          status: "completed",
          content: format!("Refund {refund_id} is paid."),
      }
  }

  fn main() {
      let approved_refunds = HashSet::new();
      let outcome = issue_refund("refund_2abc3def", &approved_refunds);
      println!("{}: {}", outcome.status, outcome.content);
  }
  ```
</CodeGroup>

Loop Anda meletakkan `status` dan `content` yang dikembalikan ke dalam blok `tool_result` panggilan.

## Perlakukan output alat sebagai tidak tepercaya

Output alat tidak dapat melewati pemeriksaan dalam kode Anda sendiri, tetapi dapat mengubah langkah yang disetujui atau nilai terdaftar mana yang digunakan Claude dan kapan. Praktik-praktik berikut menurunkan risiko tetapi tidak menghilangkannya:

* **Perlakukan semua output alat sebagai tidak tepercaya.** Hal ini berlaku untuk hasil pertama, [hasil susulan](https://platform.claude.com/docs/id/agents-and-tools/tool-use/async-tools#terms), dan output setiap alat lain selagi suatu panggilan berjalan. Simpan output alat di dalam blok `tool_result`, bukan di prompt `system` atau blok `text` pengguna biasa.
* **Sebutkan dari mana teks pihak ketiga berasal.** Minta kode Anda menambahkan keterangan ini ke hasil yang meneruskan teks tersebut. Misalnya, sebutkan bahwa teks tersebut adalah isi email dari pengirim luar.
* **Escape tanda kurung sudut dalam teks pihak ketiga.** Ganti `<` dengan `&lt;` dan `>` dengan `&gt;` sebelum Anda memasukkan teks ke dalam hasil. Lewati langkah ini untuk teks yang harus dilihat Claude apa adanya, seperti kode sumber yang disuntingnya.

## Periksa apa yang tiba dalam pesan pengguna

Setelah Claude mengakhiri gilirannya, Anda dapat mengirim pesan `user` yang hanya berisi hasil susulan. Pengguna tidak menulis pesan tersebut, jadi jangan anggap pesan itu sebagai persetujuan atas panggilan berisiko dalam respons Claude berikutnya.

Teks dari luar juga dapat mencapai Claude dalam pesan `user`, seperti pesan yang diteruskan aplikasi Anda atau log yang ditempelkan pengguna. Selagi suatu panggilan berjalan, Claude terkadang menganggap teks semacam itu sebagai hasil panggilan tersebut meskipun Anda hanya mengirim hasil dalam blok `tool_result`. Saat aplikasi Anda meneruskan teks semacam itu, minta kode Anda menyebutkan dari mana asalnya dan jangan mengirimnya sebagai pesan `user` tersendiri. Seperti halnya output alat, jangan mengandalkan pembacaan Claude atas teks tersebut untuk menahan langkah berisiko.

Untuk pengamanan lebih lanjut, lihat [Mitigasi jailbreak dan prompt injection](https://platform.claude.com/docs/id/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks#indirect-prompt-injection).

Untuk sesi Claude Managed Agents, lihat [Menggunakan alat asinkron dengan aman](https://platform.claude.com/docs/id/managed-agents/async-tools-safety).
