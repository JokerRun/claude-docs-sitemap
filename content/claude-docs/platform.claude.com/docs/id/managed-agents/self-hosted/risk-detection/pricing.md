---
source: platform
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/pricing
fetched_at: 2026-12-10T02:17:19.859867Z
sha256: 1c38661df224d4db93873e71d413733b9a920166f61dd896bd3c3163edba4f6b
---

---
title: Harga deteksi risiko
url: https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/pricing
description: Lihat bagaimana deteksi risiko ditagih, sesi mana yang ditinjau oleh sebuah pemeriksaan, dan cara mengendalikan pengeluaran.
---

Halaman ini menjelaskan bagaimana [deteksi risiko](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection) ditagih dan apa yang membatasi pengeluarannya.

## Tarif

Setiap tinjauan memanggil Claude Haiku 5.5 melalui [penyedia inferensi](https://platform.claude.com/docs/id/managed-agents/self-hosted/inference-provider) server Anda, yang menagih Anda untuk panggilan tersebut. Untuk tarif model di Claude API, lihat [Harga model](https://platform.claude.com/docs/id/about-claude/pricing#model-pricing).

## Cara penggunaan dihitung

Pemeriksaan pertama meninjau [sesi dari 28 hari terakhir](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/settings-and-limits#what-a-check-covers). Kemudian, pemeriksaan harian meninjau sesi baru dan sesi yang berubah sejak pemeriksaan terakhir.

Administrator dapat melihat biaya pemeriksaan terakhir yang telah selesai di halaman **Risk detection**.

## Mengendalikan pengeluaran

* **Agen:** Administrator dapat [memilih lebih sedikit agen](https://platform.claude.com/docs/id/managed-agents/self-hosted/risk-detection/setup#turn-on-risk-detection) untuk ditinjau.
* **Batas harian:** Pemeriksaan berhenti pada batas pengeluaran harian sebesar $2.000 USD berdasarkan [harga daftar](https://platform.claude.com/docs/id/about-claude/pricing#model-pricing).
