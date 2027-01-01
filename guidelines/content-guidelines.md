# Content guidelines

**Status: Model visual Hybrid, rasio 1:1, tanpa hashtag, dan satu berita satu posting dikonfirmasi 28 Desember 2026. Desain brand dan implementasi masih menunggu review/uji.**
## Ketentuan yang disepakati
Bahasa Indonesia profesional, natural, ringkas. P1 urgent dan P2 Regular News masuk RSS segera setelah verifikasi pada polling sumber; setiap berita menjadi item terpisah berupa ringkasan. URL asli tiap berita wajib ada di `<link>`, bukan di isi item. Upayakan satu gambar relevan per posting. Model visual Hybrid, rasio 1:1, tanpa hashtag.
## Format teks
- P1 Urgent: judul spesifik; ringkasan fakta, area terdampak, waktu/perkembangan dan tindakan yang relevan bila terverifikasi; nama dan waktu sumber. URL asli di `<link>`.
- P2 Regular News: satu item per berita, judul spesifik, ringkasan singkat dan nama sumber, dengan URL artikel asli di `<link>`; terbitkan semua berita baru yang lolos kurasi dan deduplikasi, tanpa kuota minimum/maksimum atau batas total kata per run. Tidak diperlukan satu cover/digest gabungan. Panjang ringkasan per item sekitar 30–60 kata, fleksibel sesuai informasi penting; item gabungan beberapa sumber sekitar 40–90 kata.
- P4 Daily Essentials: jadwal sholat menampilkan kota, tanggal Masehi dan Hijriah sesuai feed, Imsak, Subuh, Zuhur, Asar, Magrib, Isya, dan atribusi; pastikan kedua tanggal serta angka cocok dengan sumber; jangan menghitung sendiri tanggal Hijriah bila tidak tersedia. Untuk prakiraan cuaca BMKG, gunakan slot P4 04/08/12/16/20 WIB, tuliskan hanya periode mendatang hingga slot berikutnya (termasuk lintas hari), wilayah, jam/rentang waktu, kondisi dan suhu sesuai sumber resmi, serta waktu pemutakhiran; URL di `<link>`. Jika prakiraan yang sesuai tidak tersedia, skip; jangan gunakan observasi lampau. Format P4 sholat wajib dapat dibaca langsung di Telegram tanpa membuka tautan: judul dan kota, tanggal Masehi, tanggal Hijriah, Imsak, Subuh, Zuhur, Asar, Magrib, Isya masing-masing di baris tersendiri dengan HH:MM WIB, dan atribusi sesuai lisensi. Link/preview GitHub bukan konten pengganti. Jika data tidak lengkap, tahan posting.
## Sistem visual
Gunakan model Hybrid: satu visual utama berbentuk 1:1 per posting. Untuk P1/P2, prioritaskan foto relevan dari artikel asli hanya jika hak penggunaan jelas dan boleh dipublikasikan ulang; jika tidak, gunakan template kategori orisinal atau link preview yang tersedia. Untuk jadwal sholat, kartu informasi dengan tanggal Masehi dan Hijriah serta waktu identik dengan caption, hanya bila dapat diverifikasi tepat. Untuk layanan publik, grafik/ikon kategori, bukan foto kejadian palsu. Hindari crop yang mengubah konteks foto.
## Aturan gambar
- Preferensi: gambar pendamping untuk setiap posting jika memungkinkan. Jika akses, izin, rendering, verifikasi angka, upload atau waktu menjadi kendala, fallback ke teks.
- Gambar dari artikel asli dapat digunakan jika izin penggunaan jelas; cantumkan kredit sesuai izin. URL artikel tidak dengan sendirinya memberikan izin penggunaan foto. Jika tidak jelas, gunakan alternatif yang sah (template atau preview tautan).
- Untuk efisiensi, rekomendasi sementara: template reusable; satu foto/ilustrasi tematik opsional. Jangan bergantung pada regenerasi AI tiap posting. Foto ilustrasi harus disebut sebagai ilustrasi jika ada risiko salah tafsir.
- Uji ukuran, caption, tautan, unggahan dan keterbacaan Telegram sebelum mengaktifkan otomatisasi. Pertahankan teks penting di caption, bukan hanya gambar; URL berasal dari `<link>`.
## Keputusan terbuka
Nama dan identitas brand, warna, tipografi, dan template detail.

Untuk RSS produksi, caption lengkap tanpa URL ditulis ke description serta content:encoded, termasuk nama dan waktu sumber. Untuk semua kategori, beri tepat satu baris kosong sebelum baris "Sumber:" (`<br/><br/>` di content:encoded); "Waktu sumber:" tepat di bawahnya tanpa baris kosong. URL hanya ditulis di `<link>`, karena distributor menambahkan tautan sendiri dari field itu. Aturan ini berlaku untuk item baru; item lama yang masih dipertahankan tidak ditulis ulang. Pilihan mapping Publer harus diuji. Semua publikasi melalui RSS; aturan publikasi langsung V1 tidak berlaku pada workflow RSS.

- Untuk gangguan lokal, sertakan waktu sumber (atau nyatakan jam tidak tercantum), area, dampak, status/masa berlaku dan alternatif/tindakan praktis bila terverifikasi. Jangan menyimpulkan kondisi normal dari tidak adanya laporan.

## Format item gabungan beberapa sumber
Berlaku untuk P1/P2 yang memakai lebih dari satu sumber. Tulis sebagai satu ringkasan utuh, bukan potongan per media. `<link>` berisi URL sumber utama; sumber lain hanya disebut nama dan waktunya, tanpa URL di teks. Urutkan dari sumber utama dan hanya sebut sumber yang faktanya dipakai. Jika jam tidak ada, tulis "jam tidak tercantum".

Contoh format (isi rekaan, bukan berita):

```
Jalan A ditutup dari arah B sejak 15.10 WIB karena pohon tumbang. Dishub mengalihkan kendaraan melalui Jalan C. Petugas masih membersihkan lokasi saat informasi diterbitkan.
Belum terkonfirmasi: laporan warga pukul 15.40 WIB menyebut antrean sampai simpang D.

Sumber: Media X; Dishub Kota Y; laporan warga (belum terkonfirmasi)
Waktu sumber: Media X 1 Januari 2027, 15.35 WIB; Dishub Kota Y 1 Januari 2027, jam tidak tercantum; laporan warga 1 Januari 2027, 15.40 WIB
```

Kalimat "Belum terkonfirmasi:" dan sebutan laporan warga dihilangkan bila tidak ada info warga.
