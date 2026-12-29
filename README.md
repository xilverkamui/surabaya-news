# Surabaya News — Newsroom V2 POC

Repository khusus Info Surabaya Terkini: satu RSS editorial, LLM-agnostic, cloud-only. Status: **POC; tidak terhubung ke produksi.**

AI agent membaca konfigurasi di branch main, mengkurasi sumber, memvalidasi dan memperbarui XML. GitHub Raw hanya hosting; Publer native RSS akan menjadi publisher setelah uji. Tidak membutuhkan PHP, GitHub Actions, atau backend.

Feed percobaan: https://raw.githubusercontent.com/xilverkamui/surabaya-news/main/output/feed.xml

Mulai dari [AGENTS.md](AGENTS.md). Konfigurasi sumber, jadwal, aturan, prompt, dan status ada di folder masing-masing. Status kesehatan awal merupakan snapshot V1, bukan pengujian V2. Status aktivasi sumber dan status kesehatan terpisah.

## Isolasi POC
- Feed berisi fixture berlabel TEST/POC, bukan berita aktual. Jangan tautkan ke akun produksi. Mulai Publer dengan No Action. Publikasi hanya ke channel percobaan yang dikonfirmasi.
- Semua file publik termasuk riwayat Git; jangan simpan token, akun pribadi, ID internal, log mentah, atau data sensitif. Rolling feed tidak menghapus riwayat commit. Tidak ada arsip berita terpisah.
- Jadwal aktual dibuat di platform AI; config adalah kontrak portabel, bukan scheduler yang berjalan otomatis dengan sendirinya.

## P1 test
Simulasi format urgent, bukan peringatan nyata.

## P2 test
Simulasi format ringkasan, bukan berita nyata.

## P4 test
Contoh historis jadwal sholat untuk menguji caption lengkap. Bukan jadwal untuk digunakan saat ini.

## POC checklist
1. Validasi XML dan Raw URL.
2. Publer No Action; cek tiga item dan teks lengkap.
3. Jalankan task percobaan terpisah; ukur polling sejak commit.
4. Pertahankan GUID/pubDate item lama, tambahkan satu item; periksa tidak ada duplikasi.
5. Uji Auto-Post/Auto-Schedule, target jeda 90 detik (60–120 detik) dan format P4 pada channel test.
6. Review hasil dan minta persetujuan migrasi. Jangan ubah V1.
