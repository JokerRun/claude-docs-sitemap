---
source: platform
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples
fetched_at: 2026-12-23T02:12:19.958008Z
sha256: c188a9e1f07a7c645a2f77b73db9b5131b11d5ca3e8bfa2a4c19175ffeb302b2
---

---
title: Contoh penolakan dan fallback
url: https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples
description: Lihat penanganan penolakan dan fallback dalam praktik, dengan contoh beserta hasilnya.
---

<CardGroup cols={2}>
  <Card title="Mencoba ulang permintaan yang ditolak pada model lain" icon="arrows-clockwise" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model">
    Deteksi penolakan dalam kode Anda sendiri, kirim permintaan ke model kedua, dan lanjutkan percakapan di sana.
  </Card>

  <Card title="Streaming respons dengan fallback sisi server" icon="lightning" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/streaming-a-response-with-server-side-fallback">
    Tampilkan teks saat di-stream, tandai titik saat model lain mengambil alih, dan temukan model yang menjawab.
  </Card>

  <Card title="Memulihkan dari percobaan ulang kredit fallback yang ditolak" icon="scales" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/recovering-from-a-rejected-fallback-credit-retry">
    Turunkan secara bertahap ke percobaan ulang yang lebih sederhana saat API menolak token kredit, tanpa menjalankan alat server dua kali.
  </Card>

  <Card title="Mencoba ulang permintaan batch yang ditolak" icon="stack" href="https://platform.claude.com/docs/id/build-with-claude/refusals-and-fallback/examples/retrying-refused-batch-requests">
    Temukan permintaan yang ditolak dalam hasil batch dan kirimkan ke model lain dalam batch kedua.
  </Card>

  <Card title="Fallback pengklasifikasi dan penagihan untuk Claude Fable 5" icon="book" href="https://platform.claude.com/cookbook/fable-5-fallback-billing-guide">
    Deteksi permintaan yang ditolak dan lakukan fallback ke model lain, di server atau di SDK.
  </Card>
</CardGroup>
