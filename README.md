# Skills Affiliate TikTok dan Shopee Indonesia

Paket skill orisinal berbahasa Indonesia untuk membantu agent AI dan kreator meriset produk, memeriksa komisi, menulis naskah video affiliate, membuat caption, menyusun kalender posting, dan menganalisa klik serta konversi di TikTok dan Shopee.

Nama repo yang disarankan: `affiliate-tiktok-shopee-skills`

## Tujuan

- Membantu kreator memilih produk yang relevan dengan audiens, bukan sekadar mengejar komisi terbesar.
- Membuat konten affiliate yang jujur, berguna, dan mudah dipahami penonton Indonesia.
- Menjaga keterbukaan affiliate, anti spam, hak cipta, dan label AI bila relevan.
- Memberi alur kerja yang bisa diulang: riset, cek syarat, produksi, posting, analisa, perbaikan.

## Isi Repo

- `SKILL.md` — skill utama siap tempel ke agent AI.
- `panduan/` — panduan langkah demi langkah dari riset sampai analisa.
- `template/` — templat isian untuk riset, naskah, kalender, dan analisa mingguan.
- `contoh/` — contoh paket produk lengkap dan tiga naskah siap adaptasi.
- `prompt/` — prompt siap tempel untuk berbagai kebutuhan.
- `qc/` — daftar periksa kualitas sebelum posting.
- `seo/` — lima teknik SEO: On-Page, Off-Page, Technical, Local, dan Content.

## Cara Pakai Cepat

1. Salin isi `SKILL.md` ke instruksi agent AI yang dipakai.
2. Isi `template/template-riset-produk.md` untuk 5 sampai 10 produk calon.
3. Pilih satu produk dengan skor terbaik dan komisi yang sudah dicek di dashboard resmi.
4. Buat naskah memakai `template/template-naskah-video.md`.
5. Periksa dengan `qc/qc-affiliate.md` sebelum merekam dan sebelum posting.
6. Catat hasil klik dan konversi, lalu evaluasi mingguan memakai templat analisa.

## Prinsip Wajib

- **Anti klaim penghasilan.** Dilarang menjanjikan penghasilan, omzet, atau hasil tertentu. Komisi dan penjualan selalu bergantung pada banyak faktor.
- **Keterbukaan affiliate.** Sampaikan bahwa tautan adalah tautan affiliate dan kreator dapat menerima komisi tanpa biaya tambahan bagi pembeli, bila memang begitu skemanya.
- **Anti spam.** Dilarang komentar spam, pesan massal, tautan berulang tanpa konteks, dan trik menyesatkan.
- **Hak cipta.** Gunakan video, foto, musik, dan teks milik sendiri atau yang berlisensi jelas. Jangan mengambil ulang konten kreator lain tanpa izin.
- **Label AI bila relevan.** Bila konten dibuat atau diubah signifikan oleh AI dan platform mewajibkan label, aktifkan label tersebut. Jangan menyamarkan konten AI sebagai rekaman asli.
- **Kejujuran produk.** Hanya klaim manfaat yang bisa dibuktikan dari pemakaian sendiri, spesifikasi resmi, atau sumber tepercaya. Sebutkan kekurangan yang relevan.
- **Harga dan komisi berubah.** Selalu cek ulang harga, stok, komisi, dan syarat di dashboard atau halaman resmi sebelum posting. Jangan mengandalkan tangkapan layar lama.

## Gerbang Persetujuan

Agent wajib berhenti dan meminta persetujuan pemilik akun sebelum:

- mengeluarkan biaya apa pun, termasuk membeli produk contoh, iklan, boost, atau langganan tool;
- mempublikasikan, menjadwalkan, menghapus, atau mengubah konten di akun mana pun;
- melakukan deploy, mengubah situs, DNS, hosting, atau pengaturan produksi;
- masuk ke akun, mengubah data akun, menautkan pembayaran, atau mengubah kata sandi;
- mengirim pesan promosi ke orang atau grup mana pun atas nama pemilik akun.

Tanpa persetujuan eksplisit, agent hanya boleh menyiapkan draf, riset, dan rekomendasi.

## Atribusi dan Lisensi Inspirasi

Paket ini ditulis orisinal dalam Bahasa Indonesia. Ide umum tentang tren konten affiliate dan alur kerja agent diadaptasi secara bebas, tanpa menyalin teks, kode, struktur kalimat, atau aset dari sumber mana pun.

Sumber inspirasi umum yang dicatat sebagai atribusi:

- `yikart/AiToEarn` — lisensi MIT.
- `Affitor/affiliate-skills` — lisensi MIT.

Atribusi ini bukan klaim afiliasi, dukungan, atau kemitraan dengan pemilik repo tersebut. Aturan resmi TikTok, TikTok Shop, dan Shopee selalu lebih utama daripada isi paket ini, dan aturan itu dapat berubah sewaktu-waktu.

## Catatan Platform

- Syarat affiliate TikTok dan Shopee berbeda dan berubah mengikuti kebijakan platform, negara, kategori produk, dan status akun.
- Produk tertentu dapat dibatasi, misalnya kesehatan, kecantikan dengan klaim medis, keuangan, dan produk anak. Periksa kategori terlarang dan klaim yang dilarang sebelum membuat konten.
- Jangan memakai klaim medis, klaim menyembuhkan, atau janji hasil untuk produk apa pun tanpa bukti dan izin yang sah.

## Status

Versi awal untuk pemakaian pribadi dan tim kecil. Perbarui catatan komisi dan syarat secara berkala dari sumber resmi.

## Pendukung animasi visual dan produksi video 3D

Repo ini sekarang punya `panduan/pendukung-animasi-visual-3d.md`.
Panduan itu adaptasi metode anime.js dan react-spring dan PixiJS dan p5.js dan D3 untuk showcase produk dan perbandingan harga yang jujur.
Panduan membantu agent memilih library untuk gerakan halus dan partikel dan simulasi dan visual data dan lapisan kedalaman pseudo 3D.
Kode repo asing tidak dijalankan dan tidak disalin.
Lisensi tiap library wajib dicek ulang sebelum dipakai.
