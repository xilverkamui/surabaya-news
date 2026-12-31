# Surabaya News — Newsroom

Repository Info Surabaya Terkini: satu RSS editorial berita riil, LLM-agnostic, cloud-only. AI agent membaca konfigurasi main, mencari dan mengkurasi sumber, memvalidasi dan memperbarui XML. GitHub Raw berfungsi sebagai hosting; Publer native RSS adalah lapisan distribusi terpisah. Tidak membutuhkan PHP, GitHub Actions atau backend.

Feed: https://raw.githubusercontent.com/xilverkamui/surabaya-news/main/output/feed.xml

Mulai dari [AGENTS.md](AGENTS.md). Konfigurasi sumber, jadwal, aturan, prompt dan status ada di folder masing-masing. Status kesehatan awal merupakan snapshot V1, bukan hasil verifikasi produksi terbaru. Status aktivasi sumber dan kesehatan terpisah.

## Operasi
- Satu agent Newsroom dijadwalkan setiap jam; pencarian topik lokal melengkapi polling sumber aktif, bukan scheduler tambahan. P1 dan P2 masuk RSS pada polling yang memenuhi jadwal sumber, segera setelah diverifikasi tanpa slot rilis atau kuota P2. P4 sholat 02:00 WIB; P4 prakiraan BMKG aktif pada 04:00/08:00/12:00/16:00/20:00 WIB.
- Feed rolling 72 jam sejak publikasi RSS awal; alert atau informasi bermasa berlaku yang jelas dikeluarkan lebih awal saat kedaluwarsa. GUID dan pubDate item yang dipertahankan tidak berubah. Metadata deduplikasi minimal tetap hingga 72 jam.
- Hanya berita nyata, tanpa konten pengisi. Semua file dan riwayat Git bersifat publik; jangan simpan token, akun pribadi, log mentah atau data sensitif. Tidak ada arsip berita terpisah.
- Setiap run wajib menyimpan heartbeat state dan menyelesaikan commit dan verifikasi ref/bytes GitHub main sebelum melaporkan sukses teknis. Upayakan pemeriksaan Raw independen setelah commit; mismatch atau akses tidak tersedia adalah status delivery unconfirmed, bukan alasan mengulang penulisan. Audit kandidat per sumber dan laporkan hasil editorial terpisah. Jika pencarian belum lengkap, simpan subset yang valid dan jangan majukan checkpoint yang belum lengkap. Laporan Scheduled Tasks mencatat status tiap tahap, SHA aktual, kode/pesan error yang benar-benar dikembalikan, dan tindakan korektif; log mentah tidak disimpan di repo publik.
- Jadwal aktual di platform AI; config merupakan kontrak portabel, bukan scheduler yang berjalan sendiri.
- V1/V2 lama, branch uji dan Update Surabaya Raya tetap terpisah; tidak diubah atau diaktifkan oleh workflow ini. Gunakan hanya main/output/feed.xml; satu writer aktif. Penulisan RSS produksi yang diotorisasi dapat diproses oleh importer native RSS yang sudah ada, tetapi tidak memberi izin mengubah pengaturan Publer, mengaktifkan autopublish atau memposting langsung. Status import/publikasi perlu bukti terpisah.
