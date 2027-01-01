# Surabaya News — Newsroom

Repository Info Surabaya Terkini: satu RSS editorial berita riil, LLM-agnostic, cloud-only. AI agent membaca konfigurasi main, mencari dan mengkurasi sumber, memvalidasi dan memperbarui XML. GitHub Raw berfungsi sebagai hosting; distribusi ke Telegram dilakukan terpisah oleh rss-publisher. Tidak membutuhkan PHP, GitHub Actions atau backend.

Feed: https://raw.githubusercontent.com/xilverkamui/surabaya-news/main/output/feed.xml

Mulai dari [AGENTS.md](AGENTS.md). Konfigurasi sumber, jadwal, aturan, prompt dan status ada di folder masing-masing. Status kesehatan awal merupakan snapshot V1, bukan hasil verifikasi produksi terbaru. Status aktivasi sumber dan kesehatan terpisah.

## Operasi
Ringkasan saja; nilai dan aturan yang berlaku ada di config/scheduler.json, guidelines/ dan prompts/master-scheduler.md.

- **Jadwal:** satu agent berjalan tiap jam, disarankan pada menit ke-50. Run menit 45–59 dihitung sebagai slot jam berikutnya, misalnya 03:50 menjadi slot 04:00. Jadwal sebenarnya diatur di platform AI.
- **Distribusi:** rss-publisher membaca feed pada menit ke-5 dan memposting ke Telegram. Dikelola di luar repo ini.
- **Isi:** berita P1 dan P2, jadwal sholat, prakiraan BMKG, dan Insight AI. Kejadian lokal dapat menggabungkan beberapa sumber dalam satu item.
- **Jam tenang (slot 23:00–03:00):** hanya peringatan BMKG, berita urgent dan jadwal sholat. Tanpa perubahan feed, tidak ada commit.
- **Batas run:** riset maksimal 2 menit, 12 halaman artikel dan 3 putaran. Run berhenti tanpa menulis bila melewati 10 menit sebelum penulisan dimulai.
- **Retensi:** feed 48 jam; item yang punya masa berlaku keluar lebih awal. GUID dan pubDate tidak berubah.
- **Keamanan:** semua file dan riwayat Git bersifat publik. Jangan simpan token, data pribadi atau log mentah.
- **Pemisahan:** V1/V2 lama, branch uji dan Update Surabaya Raya tidak diubah oleh workflow ini.

## Insight AI
Item berjudul "Insight AI" berisi 1–2 saran praktis yang dibuat otomatis oleh AI dari berita dan prakiraan yang sudah ada di feed ini. Isinya interpretasi, bukan berita atau pengumuman resmi, dan bisa keliru. Periksa informasi dari instansi terkait sebelum mengambil keputusan.
